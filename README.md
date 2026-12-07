# Site do ENCOMP 2025

[![CI](https://github.com/LucasTerrau/Site-Encomp/actions/workflows/ci.yml/badge.svg)](https://github.com/LucasTerrau/Site-Encomp/actions/workflows/ci.yml)

Site oficial do **ENCOMP 2025 (Encontro de Computação)**, evento do IFSULDEMINAS - Campus Passos realizado de 3 a 7 de novembro de 2025, com palestras, minicursos e campeonatos.

**No ar:** https://site-encomp.vercel.app

Desenvolvi o site sozinho e também fiz parte da equipe de planejamento do evento. As inscrições ficaram abertas por cerca de 6 semanas e o site recebeu **736 inscrições em 25 palestras e minicursos**, de aproximadamente 340 participantes.

## O que tem no site

- Apresentação do evento, programação dos 5 dias e lista de palestrantes
- Minicursos, com as gravações dos minicursos online disponibilizadas depois do evento
- **Formulário de inscrição próprio**, com a identidade visual do evento, que envia as respostas direto para uma planilha do Google Forms
- Galeria de fotos, patrocinadores e perguntas frequentes
- Botão flutuante de inscrição, sempre visível durante a navegação

## Tecnologias

React · TypeScript · Vite · Tailwind CSS · shadcn/ui · Lucide Icons · Google Forms · deploy na Vercel

## Como rodar localmente

```bash
git clone https://github.com/LucasTerrau/Site-Encomp.git
cd Site-Encomp
npm install
npm run dev
```

O site abre em http://localhost:5173.

## Integração contínua

A Vercel publica o site a cada push na `main`. Antes disso, o GitHub Actions roda o [`.github/workflows/ci.yml`](.github/workflows/ci.yml) em cada push e pull request:

1. instala as dependências com `npm ci`, a partir do `package-lock.json`;
2. roda o ESLint (`npm run lint`);
3. confere os tipos com o TypeScript (`npm run typecheck`);
4. monta o site com o Vite (`npm run build`) e guarda a pasta `dist/` por 7 dias.

O projeto usa só o npm. Os lockfiles antigos do pnpm e do bun foram removidos, porque tinham parado de acompanhar o `package.json`.

---

Lucas Terra Wachsmuth · lucasterrau@gmail.com · [LinkedIn](https://www.linkedin.com/in/lucasterrau)
