# README.md

# Projeto: [Dynamic] DemoQA ccenture API

Este projeto automatiza testes de API utilizando Postman e Newman, gerando relatórios em HTML.

## Estrutura do Projeto

- `dynamic_Demo_QA_action.json`: Coleção Postman com os testes automatizados.
- `bookStore_Variables_postman_environment.json`: Ambiente Postman com variáveis utilizadas nos testes.
- `newman/`: Pasta onde são gerados os relatórios HTML após execução dos testes.

## Pré-requisitos

- Node.js instalado
- Postman (opcional, para edição dos testes)

## Passo a Passo

- Clone o repositório
  ```sh
  git clone https://github.com/ingrid0702/teste-api-accenture.git
  ```
  ou
  ```sh
  git clone git@github.com:ingrid0702/teste-api-accenture.git
  ````

- Execute o comando abaixo na raiz do projeto:
  ```sh
  npm install
  ```


## Execução dos Testes

1. Execute os testes utilizando o script já configurado no projeto:
   ```sh
   npm run start
   ```
   Isso irá rodar o Newman com a coleção e ambiente definidos, gerando o relatório HTML automaticamente.

2. O relatório será gerado na pasta `newman/` com o nome `relatorio.html`.

## Visualização dos Relatórios

Abra o arquivo HTML gerado na pasta `newman/` em seu navegador para visualizar os resultados dos testes.

## Observações

- Para executar outros testes, altere o arquivo de coleção ou ambiente conforme necessário.
- Caso queira rodar o Newman manualmente, utilize:
  ```sh
  npx newman run dynamic_Demo_QA_action.json -e bookStore_Variables_postman_environment.json -r html --reporter-html-export
  ```

## Links úteis

- Documentação Postman: https://documenter.getpostman.com/view/15386299/2sB3HkpfL3