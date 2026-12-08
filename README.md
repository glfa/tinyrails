# Tiny Rails Tracker

Plataforma para registar as entregas do Tiny Rails por zona (região + secção) e cidade, com painel, recursos e histórico completo. Funciona em qualquer browser e sincroniza entre dispositivos através de um Gist privado no GitHub.

## Ficheiros

- `index.html`: a aplicação inteira
- `catalog.json`: as 904 cidades (zona, cidade, recurso, quantidade pedida) e onde se carrega cada recurso, retirados do Google Sheet (tabs C e PR)

## Publicar no GitHub Pages

1. Em github.com, clica em **New repository**. Nome: `tinyrails` (ou outro). Pode ser **Public** ou **Private** (Pages em repositório privado precisa de GitHub Pro). Cria o repositório.
2. Na página do repositório, clica em **uploading an existing file**, arrasta `index.html`, `catalog.json` e `README.md` e clica em **Commit changes**.
3. Vai a **Settings → Pages**. Em *Build and deployment*, escolhe **Source: Deploy from a branch**, **Branch: main** e pasta **/ (root)**. Clica em **Save**.
4. Ao fim de um ou dois minutos a página fica em `https://<o-teu-utilizador>.github.io/tinyrails/`.

O progresso não fica no repositório: fica num Gist privado (ver abaixo). Por isso o repositório pode ser público sem expor nada.

## Ligar a sincronização (uma vez por dispositivo)

1. Cria um token em **GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
   - Em *Permissions → Account permissions*, põe **Gists** em **Read and write**. Não precisa de mais nada.
2. Abre a plataforma, vai a **Sincronizar**, cola o token e clica em **Ligar e sincronizar**.
   - No primeiro dispositivo a página cria um Gist privado chamado `tinyrails-progress.json`.
   - Nos outros dispositivos usa o mesmo token: a página encontra o Gist sozinha.
3. Quando o token expirar, cria outro e cola-o de novo.

## Como os dados funcionam

- Cada entrega é um registo com data, hora, zona, cidade e quantidade. Nada é apagado: anular um registo deixa-o riscado no histórico e pode ser reposto.
- O progresso de cada cidade é a soma dos registos. "Corrigir total" cria um registo de correção.
- Dois dispositivos com alterações ao mesmo tempo juntam-se sem perder registos.
- Sem ligação, tudo fica guardado no browser e sincroniza quando a ligação voltar.
- Em **Sincronizar** podes exportar ou importar uma cópia JSON e recomeçar do zero (em todos os dispositivos).

## Adicionar cidades no futuro

Edita `catalog.json`: cada cidade é `["Zona_Id","Região","Secção","Cidade","Recurso",quantidade]`. A lista `produces` diz em que zona se carrega cada recurso.
