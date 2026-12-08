# 60 Projetos Prontos para Construir Galinheiro e Viveiro no Quintal

Página de vendas do e-book **60 Projetos Prontos para Construir Galinheiro e Viveiro no Quintal** — 60 projetos com planta medida, lista de material e custo estimado, + 5 bônus.

- **Preço:** R$ 27,00 (pagamento único, Pix e cartão em até 12x) — âncora de R$ 97,00 só na página
- **Checkout:** https://pay.wiapy.com/myi965Q-LJP
- **Produto:** 60 projetos (PDF) + 5 bônus (PDF), entregues pela Wiapy

## Estrutura

```
index.html      # página de vendas completa (mobile-first)
assets/         # imagens da página (mockups, projetos e bônus)
vercel.json     # configuração da Vercel (site estático, sem build)
```

Os botões de compra da página já apontam para o checkout da Wiapy. Os 2 scripts do pixel da UTMify já estão instalados no `<head>` da página (código ofuscado) — não remover.

## Deploy na Vercel (manual)

1. Acesse [vercel.com](https://vercel.com) e clique em **Add New → Project**.
2. Em **Import Git Repository**, escolha o repositório `mulderia23-alt/60-projetos-galinheiro` e clique em **Import**.
3. **Framework Preset:** `Other` (site estático — não há framework nem comando de build).
4. **Root Directory:** deixe em branco (a raiz do repositório).
5. **Build Command:** deixe vazio. **Output Directory:** deixe vazio.
6. Clique em **Deploy**.

A página fica no ar no domínio `*.vercel.app` gerado. Para usar domínio próprio, configure em **Settings → Domains** no projeto da Vercel.

## Observação

Não expor na página o custo de construção dos projetos demonstrados — só o preço do produto (R$ 27). Não incluir nenhuma menção à validação no TikTok.
