# Projeto OLX — Nintendo Switch

Projeto de landing page com checkout PIX e painel admin, pronto para deploy na **Render**.

---

## Tecnologias

- **Vite + React + TypeScript**
- **Tailwind CSS + shadcn/ui**
- **Supabase** (banco de dados, storage de imagens e realtime)
- **API HubPague** (geração de QR Code PIX)
- **API ViaCEP** (consulta de endereço por CEP)

---

## Estrutura de Páginas

| Rota | Descrição |
|------|-----------|
| `/` | Home — página do produto com galeria, frete e botão de compra |
| `/checkout` | Checkout — resumo do pedido e geração do PIX |
| `/admin` | Painel Admin — edição de produto, vendedor e configurações de checkout |

---

## Deploy na Render

### Passo 1 — Criar conta e conectar repositório

1. Acesse [render.com](https://render.com) e crie uma conta gratuita
2. Clique em **New +** → **Static Site**
3. Conecte seu repositório GitHub (faça o push deste projeto primeiro)

### Passo 2 — Configurar o serviço

Preencha os campos conforme abaixo:

| Campo | Valor |
|-------|-------|
| **Name** | `projeto-com-admin` (ou o nome que preferir) |
| **Build Command** | `npm install && npm run build` |
| **Publish Directory** | `dist` |

### Passo 3 — Configurar variáveis de ambiente

Na aba **Environment** do serviço, adicione as seguintes variáveis:

| Variável | Descrição | Onde encontrar |
|----------|-----------|----------------|
| `VITE_SUPABASE_URL` | URL do seu projeto Supabase | Supabase → Settings → API |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Chave pública anon do Supabase | Supabase → Settings → API |

> **Importante:** Nunca exponha a chave `service_role` do Supabase. Use apenas a chave `anon` (pública).

### Passo 4 — Deploy

Clique em **Create Static Site**. A Render irá:
1. Clonar o repositório
2. Executar `npm install && npm run build`
3. Servir os arquivos da pasta `dist/`
4. Redirecionar todas as rotas para `index.html` (necessário para SPA com React Router)

---

## Configuração do Supabase

Antes de fazer o deploy, certifique-se de que o banco de dados Supabase está configurado. Execute a migration SQL disponível em:

```
supabase/migrations/20260416205822_05916879-b3d6-44df-ac5e-7be713edf944.sql
```

Isso criará as tabelas `product_settings`, `seller_settings` e `checkout_settings`, além do bucket de storage `admin-images`.

---

## Painel Admin

Acesse `/admin` no seu domínio. A senha padrão é definida no arquivo `src/pages/Admin.tsx`:

```ts
const ADMIN_PASSWORD = "barroca";
```

Para alterar a senha, edite essa constante antes de fazer o deploy.

---

## Desenvolvimento Local

```bash
# Instalar dependências
npm install

# Criar arquivo de variáveis de ambiente
cp .env.example .env
# Edite o .env com suas credenciais do Supabase

# Iniciar servidor de desenvolvimento
npm run dev

# Build de produção
npm run build

# Pré-visualizar build local
npm run preview
```

---

## Arquivos Importantes

| Arquivo | Descrição |
|---------|-----------|
| `vite.config.ts` | Configuração do Vite (sem dependências do Lovable) |
| `render.yaml` | Configuração automática de deploy na Render |
| `public/_redirects` | Redirecionamento SPA para React Router |
| `.env.example` | Modelo das variáveis de ambiente necessárias |
| `package-lock.json` | Lockfile npm para builds reproduzíveis |
