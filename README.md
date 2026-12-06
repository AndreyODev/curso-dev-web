# Curso Dev Web

Repositório de estudos de desenvolvimento web com JavaScript. Reúne, em um só lugar, o material de um curso em quatro áreas: JavaScript no navegador, servidor Node.js com Express, servidor simulado em Node.js e React.

## Conteúdo

| Pasta | Conteúdo |
|---|---|
| [`javascript/`](javascript) | Fundamentos da linguagem (variáveis, operadores, condicionais, laços, arrays, funções, objetos, classes, protótipos, datas, erros e temporizadores) e subpastas de DOM, eventos, POO, métodos de arrays e funções nativas |
| [`express/`](express) | API de exemplo com Express 5 (`src/index.mjs`) com rotas de usuários e produtos, parâmetros de rota e de consulta, e anotações em `definicoes.txt` e `tipos-status-code.txt` |
| [`nodejs/`](nodejs) | `mockserver/`: servidor simulado para praticar HTTP (servidor com `node:http`, serviço JSON na porta 3001 e página estática em `dist/`); `projetov18/` e `projetov22/` trazem apenas um `.nvmrc` (Node 18 e Node 22) |
| [`react/`](react) | Dois projetos de React: `vite/App1` (React 19 com Vite) e `cra/app01` (Create React App) |

Os temas dessas pastas correspondem aos dos repositórios `javascript`, `nodejs-express` e `react` desta conta, que têm cada um o seu README com mais detalhes.

## Como usar

Não há uma configuração única na raiz: cada projeto tem seu próprio `package.json` e é instalado e executado na própria pasta.

```bash
# API Express
cd express
npm install
npm start

# React com Vite
cd react/vite/App1
npm install
npm run dev
```

Os arquivos de `javascript/` podem ser abertos pelos `index.html` das subpastas ou executados com `node`, quando não dependem do DOM.

## Observação

A pasta `nodejs/mockserver/node_modules` está versionada neste repositório; para usar o projeto, basta executar `npm install` na pasta `nodejs/mockserver`.
