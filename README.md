# REMIXE — Frontend (React + Vite)

Interface web da plataforma corporativa de educação multimodal **REMIXE**, preparada para deploy direto na **Vercel** com proxy HTTPS integrado (`vercel.json`) apontando para o backend na AWS EC2.

## Desenvolvimento Local
```bash
npm install
npm run dev
```

## Deploy na Vercel
1. Importe este repositório na Vercel (`Add New Project`).
2. Framework Preset: **Vite** (`npm run build`, saída `dist`).
3. O arquivo `vercel.json` já roteia automaticamente `/api/*` para o backend na AWS EC2 e resolve todas as rotas SPA (`/catalogo`, `/aula`, `/gestao`, `/estudio-ia`).
