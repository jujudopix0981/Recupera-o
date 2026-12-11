# Sistema de Gerenciamento de Produtos e Estoque

**Estudante:** SEU NOME AQUI — Turma/Matrícula: XXXX

## Descrição
SPA para cadastrar, listar, buscar, editar, excluir e visualizar produtos, com indicadores de estoque. Consome uma API REST simulada com JSON Server.

## Tecnologias
React 18, TypeScript, Vite, React Router, Fetch API, JSON Server 0.17.4, CSS responsivo.

## Instalação e execução
```bash
npm install
cp .env.example .env     # (Windows: copy .env.example .env)
npm start                # sobe API (porta 3001) e frontend (porta 5173)
```
Ou em dois terminais: `npm run api` e `npm run dev`.

Acesse: http://localhost:5173

## Configuração da API
Defina em `.env`: `VITE_API_URL=http://localhost:3001`. Os dados ficam em `db.json` (coleção `produtos`).

## Estrutura
- `src/pages` – páginas (lista, cadastro, edição, detalhes)
- `src/components` – componentes reutilizáveis (form, tabela, indicadores, feedback)
- `src/services` – chamadas HTTP
- `src/hooks` – custom hooks (`useProdutos`, `useProduto`)
- `src/context` – estado compartilhado (Context API)
- `src/types` – interfaces TypeScript
