# Ágil Sistemas - Políticas de Privacidade e Termos de Serviço

Repositório central publicado via GitHub Pages com as Políticas de Privacidade e os Termos de Serviço dos aplicativos da Ágil Sistemas / EAS Automação, com rotas dedicadas por app.

## Estrutura

- `index.html`: página índice listando todos os aplicativos publicados com links para Política de Privacidade e Termos de Serviço.
- `flex-estoque/index.html`: política de privacidade do **Flex Estoque** (`br.inf.agilsistemas.flex_estoque`).
- `flex-estoque/termos/index.html`: termos de serviço do **Flex Estoque**.
- `.nojekyll`: desabilita o processamento Jekyll no GitHub Pages para servir os arquivos estáticos diretamente.

Para adicionar um novo aplicativo, crie `<slug-do-app>/index.html` e `<slug-do-app>/termos/index.html` e adicione o card correspondente em `index.html`.
