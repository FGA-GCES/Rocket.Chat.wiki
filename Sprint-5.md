# Rocket Chat

**Data de início:**  23/09/2021<br>
**Data de término:** 07/10/2021

Essa sprint é destinado a aplicação de técnicas do Clean Code sobre o Rocket.Chat.

## Planning

| Número da Issue  | Issue | Plataforma | Responsável | Status |
| -------- | -------- | -------- | ------- | ------- |
| -- | Adding new stories to document and test components | Web | Damaso | [PR Aberto](https://github.com/RocketChat/Rocket.Chat/pull/23348)|
| -- | Removing unused comments | Web | Nathalia | [PR Aberto](https://github.com/RocketChat/Rocket.Chat/pull/23409)|


## Review

- Dâmaso:
  Foi desenvolvido um série de testes para componentes, na plataforma Storybook integrada ao Rocket.Chat web, para que fosse possível complementar a documentação de código de produção e também os testes presentes dentro do código. Atentando às técnicas presentes no Capitulo 9 do livro Clean Code.

- Nathalia
  Foi utilizada a ferramenta Code Climate com intuito de filtrar de maneira mais ágil possíveis problemas no código do Rocket Chat, no entanto, a ferramenta trouxe muitos resultados de sugestão de refatoração com alto índice de complexidade cognitiva, exigindo um tempo maior de entendimento e refatoração. Foi feita também uma navegação livre por vários componentes do código em busca de comentários que não seguem os padrões apresentados no Capítulo 4 do livro Clean Code. 

- Rhuan: 
  Trabalhou em identificar e remover duplicatas de código de uma seção do backend do Rocket Chat, mas não chegou a abrir PR apenas issue: [#23407](https://github.com/RocketChat/Rocket.Chat/issues/23407)