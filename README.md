# gerenciador-gastos-deploy

Manifests Kubernetes do ambiente de **produção** do Fab.io (a central de apps, o gerenciador de gastos e os alongamentos), aplicados pelo **Argo CD** (GitOps).
Este repositório não é editado na mão no dia a dia: quem altera as tags das imagens é o workflow **Release** dos repositórios de código.

- Namespace: `fab-io-prod`
- Endereço: http://localhost:8082
- Perfil Spring: `prod`

O desenvolvimento roda na máquina local (run config da IDE + `npm start`), fora do Kubernetes.

## Fluxo

```
git tag X.Y.Z && git push origin X.Y.Z
Pipeline (manual, na tag X.Y.Z)  ->  testes + imagem ghcr.io/...:X.Y.Z
Release  (manual, na tag X.Y.Z)  ->  commit neste repositório + GitHub Release X.Y.Z
Argo CD                          ->  detecta o commit e atualiza o namespace
```

Rode a Pipeline e a Release separadamente em cada repositório (backends e frontend).
Rodar a Release em uma tag antiga faz rollback para aquela versão.

## Estrutura

```
base/              postgres (compartilhado), gastos-api e alongamentos-api (Spring Boot), web (nginx + Angular)
overlays/prod/     namespace, tags das imagens, perfil prod, porta 8082
argocd/            Application do Argo CD (aplicada uma única vez)
```

## Configuração inicial (uma vez)

### 1. GitHub

1. Crie um **fine-grained personal access token** com acesso apenas ao repositório `gerenciador-gastos-deploy` e a permissão **Contents** com acesso **Read and write**.
2. Nos repositórios `gerenciador-gastos`, `alongamentos-backend` e `fab-io-frontend-angular`, crie o secret `DEPLOY_TOKEN` com esse token (*Settings > Secrets and variables > Actions*).
3. Depois da primeira Pipeline de cada repositório, deixe os pacotes públicos no GHCR (*perfil > Packages > pacote > Package settings > Change visibility*), para o cluster baixar as imagens sem credencial.
4. (Opcional) Em *Settings > Environments > prod* do backend e do frontend, adicione você como *required reviewer* para exigir aprovação antes de cada release.

### 2. Cluster

Administrador do Postgres (fora do git):

```bash
kubectl create namespace fab-io-prod
kubectl -n fab-io-prod create secret generic postgres-admin \
  --from-literal=POSTGRES_USER=postgres --from-literal=POSTGRES_PASSWORD='<senha>'
```

> A senha só é gravada no Postgres na primeira inicialização do volume. Para trocá-la depois, altere-a no banco (`ALTER USER`) e no Secret.

Cada app tem o próprio database e o próprio usuário no Postgres compartilhado. Para o gastos:

```bash
kubectl -n fab-io-prod create secret generic gastos-api-db \
  --from-literal=DB_USERNAME=gastos --from-literal=DB_PASSWORD='<senha-do-gastos>'
kubectl -n fab-io-prod exec -it postgres-0 -- psql -U postgres \
  -c "CREATE ROLE gastos LOGIN PASSWORD '<senha-do-gastos>'" \
  -c "CREATE DATABASE gastos OWNER gastos"
```

> Um app novo segue o mesmo modelo: Secret `<app>-api-db`, `CREATE ROLE <app>` e `CREATE DATABASE <app> OWNER <app>`. Um app não enxerga o database do outro.

Identidade (fora do git, porque tem e-mails). O usuário vem do `tailscale serve`; `DONO_DADOS_LEGADOS` é o login que fica com os gastos criados antes da separação por usuário e `USUARIOS_PERMITIDOS` (opcional, separado por vírgula) limita quem entra:

```bash
kubectl -n fab-io-prod create secret generic gastos-api-identidade \
  --from-literal=DONO_DADOS_LEGADOS='<seu-login-do-tailscale>' \
  --from-literal=USUARIOS_PERMITIDOS='<seu-login>,<login-da-sua-mae>'
```

> Sem esse Secret o pod da API não sobe (fica em `CreateContainerConfigError`), de propósito: assim o primeiro login nunca acontece sem o dono dos dados antigos definido.

Alongamentos: database e usuário `alongamentos` no mesmo modelo (Secret `alongamentos-api-db`) e a identidade só com quem pode entrar:

```bash
kubectl -n fab-io-prod create secret generic alongamentos-api-identidade   --from-literal=USUARIOS_PERMITIDOS='<seu-login>'
```

As fotos dos alongamentos não ficam no git (licença do RepDB). Ficam no volume `alongamentos-imagens`; para enviar ou atualizar, com o pod no ar:

```bash
POD=$(kubectl -n fab-io-prod get pod -l app.kubernetes.io/name=alongamentos-api -o name | cut -d/ -f2)
kubectl -n fab-io-prod cp <alongamentos-backend>/fotos-locais/imagens/. $POD:/imagens
kubectl -n fab-io-prod rollout restart deployment alongamentos-api
```

> Trocar a foto de um alongamento que já existe não chega a quem já abriu o app (cache de 7 dias no navegador e 30 no service worker).

Aplicação do Argo CD:

```bash
kubectl apply -f argocd/
```

## Argo CD

- Interface: https://localhost:9443 (certificado autoassinado)
- Usuário `admin`; senha inicial:

  ```bash
  kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
  ```

- Logs: abra a aplicação, clique no pod e vá na aba **Logs**.
- O Argo CD consulta este repositório a cada ~3 minutos; para aplicar na hora, clique em **Refresh**.
- Rollback: rode a Release numa tag anterior. O **History and rollback** do Argo CD não funciona com o sync automático ligado.

## Acesso ao banco

```bash
kubectl -n fab-io-prod port-forward svc/postgres 5434:5432
```

Conecte em `localhost:5434` com o usuário do app (database `gastos`, usuário `gastos`) ou com o administrador do Secret `postgres-admin`.

Backup do gastos:

```bash
kubectl -n fab-io-prod exec postgres-0 -- pg_dump -U postgres -d gastos > gastos-AAAA-MM-DD.sql
```
