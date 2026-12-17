# Projeto Linktree

Aplicação web acadêmica para criação e personalização de uma página de links, com interface em React e TypeScript.

## Recursos

- Rotas de início, login, registro, edição e bio.
- Componentes de edição e pré-visualização do perfil.
- Contexto de perfil com React Context.
- Estilos com Tailwind CSS e navegação com TanStack Router.

## Tecnologias

React 19 · TypeScript · Vite 7 · Tailwind CSS 4 · TanStack Router · ESLint.

## Executar localmente

Requisitos: Node.js compatível com Vite 7 e npm.

```bash
git clone https://github.com/Lschanhi/Projeto-Linktree.git
cd Projeto-Linktree
npm ci
npm run dev
```

Use `npm run build` para compilar e `npm run lint` para análise estática.

## Estrutura

- `src/routes/`: páginas e navegação.
- `src/components/`: componentes reutilizáveis e editor.
- `src/contexts/`: estado compartilhado do perfil.
- `public/`: recursos estáticos.

Projeto de estudos; a presença de telas de login e cadastro não implica autenticação de produção.
