# Verso Streetwear

Loja online (landing + e-commerce) de uma marca de streetwear com fé de forma sutil, voltada a jovens de 16 a 28 anos. Todo o conteúdo está em português do Brasil.

**Site:** https://verso-five-psi.vercel.app

> **Status:** em preparação para o lançamento. O checkout, o frete e o webhook de pagamento estão implementados e testados, mas ainda faltam itens do checklist de go-live em [`DEPLOY.md`](DEPLOY.md), como a persistência completa de pedidos e o teste de ponta a ponta no sandbox do Mercado Pago.

## O que tem

- **Loja e produto:** catálogo, páginas de produto, favoritos e carrinho (`src/routes`, `src/components/store`).
- **Checkout com Mercado Pago:** cria a preferência de pagamento no servidor, com páginas de retorno de sucesso, pendente e recusado.
- **Webhook:** `/api/webhook/mercadopago` recebe as notificações de pagamento.
- **Frete:** cálculo por região do CEP, com consulta ao ViaCEP e frete grátis acima de R$ 299,00.
- **Tema claro e escuro**, rolagem suave e animações.
- **Páginas legais:** privacidade, termos, trocas e contato.
- **SEO:** `sitemap.xml` e `robots.txt` gerados pelas rotas.

## Tecnologias

React 19, TypeScript, [TanStack Start](https://tanstack.com/start) (rotas e funções de servidor), Vite, Tailwind CSS v4, shadcn/ui (Radix), Framer Motion, React Hook Form + Zod, Mercado Pago SDK e Supabase (pedidos). Deploy na Vercel.

## Como rodar

Requer uma versão recente do Node.js (os testes foram rodados no Node 26).

```bash
npm install
cp .env.example .env     # preencha as variáveis (veja abaixo)
npm run dev              # http://localhost:5173
```

### Variáveis de ambiente

| Variável                                                | Para quê                                                                           |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `MP_ACCESS_TOKEN`, `MP_PUBLIC_KEY`, `MP_WEBHOOK_SECRET` | Mercado Pago (necessárias em produção)                                             |
| `PUBLIC_SITE_URL`                                       | Origem pública HTTPS da loja (em desenvolvimento pode ser `http://localhost:5173`) |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`             | Banco de pedidos, somente no servidor                                              |
| `FREIGHT_API_TOKEN`                                     | Opcional, para um provedor real de frete                                           |

Segredos nunca devem usar o prefixo `VITE_`, porque iriam para o navegador.

## Scripts

| Comando          | O que faz                                   |
| ---------------- | ------------------------------------------- |
| `npm run dev`    | Servidor de desenvolvimento                 |
| `npm run build`  | Build de produção                           |
| `npm test`       | Testes (Vitest)                             |
| `npm run lint`   | ESLint + Prettier                           |
| `npm run format` | Formata o código com Prettier               |
| `npm run smoke`  | Teste de fumaça de renderização no servidor |

## Estrutura

```
src/
  routes/       páginas e rotas de API (loja, produto, pagamento, webhook)
  components/   componentes da loja e de interface (ui)
  server/       checkout, frete e pedidos (funções de servidor)
  data/         catálogo de produtos
  lib/          validação, ViaCEP, ambiente, utilitários
docs/migrations/  SQL do banco de pedidos
```

## Implantação e segurança

Veja [`DEPLOY.md`](DEPLOY.md) para as variáveis na Vercel, o webhook do Mercado Pago, a política de segurança de conteúdo (CSP) e o checklist de go-live.
