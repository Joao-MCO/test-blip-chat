# test-blip-chat

Página estática que abre o **Blip Chat** em tela cheia, passando a identidade do contato via query string:

```
https://SEU-PROJETO.vercel.app/?identity=5511999999999
```

## Rodar na Vercel

O projeto é um site estático (apenas `index.html`) — **não precisa de build**.

### Opção 1 — Via GitHub (recomendado)

1. Faça push deste repositório para o GitHub.
2. Acesse [vercel.com/new](https://vercel.com/new) e importe o repositório.
3. O Vercel detecta como **Other** (estático): não configure Build Command nem Output Directory.
4. Clique em **Deploy**.

A cada push na branch padrão, o site é atualizado automaticamente.

### Opção 2 — Via CLI

```bash
npm i -g vercel   # ou use: npx vercel
vercel            # primeiro deploy (linka o projeto)
vercel --prod     # deploy em produção
```

## Desenvolvimento local

Abra o `index.html` direto no navegador ou sirva a pasta:

```bash
npx serve .
```
