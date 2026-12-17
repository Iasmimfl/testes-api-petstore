# Testes Automatizados de API — Swagger Petstore (Módulo Store)

Atividade prática de testes automatizados de API REST utilizando **Postman** e **Newman**, com foco no módulo `store` da API pública Swagger Petstore.

## Autores

- **Iasmim Ferreira de Lima**
- **Daniel Souza Crisostomo**
- **Fernanda Vogado Alves**

## 1. Visão Geral

Este projeto tem como objetivo planejar, implementar, executar e documentar testes automatizados de API REST para o módulo `store` da **Swagger Petstore**.

Foram desenvolvidas validações (asserções) para verificar o comportamento da API em diferentes situações, contemplando cenários de sucesso e de erro.

Os testes de sucesso abrangem o fluxo completo de gerenciamento de pedidos, incluindo consulta do inventário, criação de um pedido, busca por ID e exclusão.

Já os testes de erro verificam o comportamento da API diante de situações como identificadores inexistentes, formatos inválidos, requisições sem corpo e utilização de métodos HTTP não permitidos.

A automação foi realizada utilizando o **Postman**, enquanto a execução pelo terminal e a geração do relatório de resultados foram realizadas com o **Newman** e o reporter `newman-reporter-htmlextra`.

## 2. Informações Gerais

| Informação | Descrição |
|---|---|
| API | Swagger Petstore |
| URL Base | `https://petstore.swagger.io/v2` |
| Módulo testado | `store` |
| Ferramenta de criação dos testes | Postman |
| Ferramenta de execução automatizada | Newman |
| Gerador de relatório | newman-reporter-htmlextra |

## 3. Cobertura e Cenários Testados

A collection foi organizada em dois grupos: cenários de sucesso e cenários de erro.

### 3.1. Cenários de Sucesso (`1 - Sucesso`)

| Nº | Método | Endpoint | Cenário | Status Esperado | Asserções |
|---|---|---|---|---|---|
| 1 | `GET` | `/store/inventory` | Consultar inventário por status | `200 OK` | Verifica o status 200, a validade do JSON, o retorno de um objeto e a presença de chaves de status. |
| 2 | `POST` | `/store/order` | Criar pedido com ID 5 | `200 OK` | Verifica o status 200 e os campos `id`, `petId`, `quantity`, `status` e `complete`. |
| 3 | `GET` | `/store/order/5` | Buscar pedido criado pelo ID 5 | `200 OK` | Verifica o status 200, se o ID retornado é igual a 5 e a presença do campo `status`. |
| 4 | `DELETE` | `/store/order/5` | Excluir pedido de ID 5 | `200 OK` | Verifica o status 200 e a confirmação da exclusão por meio da mensagem `"5"`. |

### 3.2. Cenários de Erro (`2 - Erro`)

| Nº | Método | Endpoint | Cenário | Status Esperado | Asserções |
|---|---|---|---|---|---|
| 5 | `DELETE` | `/store/order/5` | Excluir pedido já deletado | `404 Not Found` | Verifica se a API retorna status 404. |
| 6 | `GET` | `/store/order/abc` | Buscar pedido utilizando ID não numérico | `400` ou `404` | Verifica se a API retorna um dos status esperados. |
| 7 | `POST` | `/store/order` | Criar pedido sem corpo (body vazio) | `400` ou `415` | Verifica se a API retorna status 400 ou 415. |
| 8 | `POST` | `/store/inventory` | Utilizar método HTTP não permitido | `405 Method Not Allowed` | Verifica se a API retorna status 405. |
| 9 | `GET` | `/store/order/99999999` | Buscar pedido inexistente | `404 Not Found` | Verifica o status 404 e a mensagem `"Order not found"`. |

## 4. Resultados da Execução (Newman)

Após a execução automatizada da collection, foram obtidos os seguintes resultados:

| Métrica | Resultado |
|---|---:|
| Requisições executadas | 9 |
| Asserções executadas | 15 |
| Falhas | 0 |
| Testes ignorados (skipped) | 0 |
| Duração total | 3,4 segundos |
| Tempo médio de resposta | 286 ms |

Todos os testes foram executados sem falhas, indicando que os resultados obtidos atenderam às validações implementadas na collection.

## 5. Pré-requisitos

Para executar o projeto, é necessário ter instalado:

- **Node.js:** ambiente de execução JavaScript.
- **Newman:** ferramenta utilizada para executar collections do Postman pelo terminal.
- **newman-reporter-htmlextra:** pacote responsável pela geração do relatório visual em HTML.
- **Postman (opcional):** utilizado para importar, visualizar e editar a collection manualmente.

## 6. Como Executar os Testes

### 6.1. Instalação das ferramentas

Após instalar o Node.js, abra o terminal (CMD ou PowerShell) e execute:

```bash
npm install -g newman newman-reporter-htmlextra
```

Esse comando instala globalmente o Newman e o gerador de relatórios HTML.

### 6.2. Execução da collection

Com os pacotes instalados, acesse a pasta onde está localizado o arquivo da collection e execute:

```bash
newman run "Swagger Petstore.postman_collection.json" -r cli,htmlextra
```

O comando executa todas as requisições e as asserções definidas na collection, exibindo os resultados no terminal e gerando um relatório em HTML.

### 6.3. Visualização do relatório

Após a execução, o Newman gera uma pasta chamada `newman`, contendo o relatório HTML.

Abra o arquivo `.html` gerado no navegador para visualizar os detalhes da execução, incluindo:

- Requisições realizadas;
- Status HTTP retornados;
- Asserções executadas;
- Resultados dos testes;
- Tempo de resposta;
- Possíveis falhas.

## 7. Arquivos do Repositório

| Arquivo | Descrição |
|---|---|
| `Swagger Petstore.postman_collection.json` | Collection exportada do Postman no formato v2.1, contendo as requisições e os testes automatizados. |
| Relatório `.html` | Relatório visual gerado pelo Newman utilizando o reporter `htmlextra`. |
| `README.md` | Documentação do projeto, apresentando os objetivos, cenários testados, resultados e instruções de execução. |

## 8. Considerações Finais

A atividade possibilitou aplicar conceitos de testes automatizados em APIs REST, utilizando o Postman para estruturar requisições e implementar asserções, e o Newman para executar os testes diretamente pelo terminal.

A implementação contemplou cenários positivos e negativos, permitindo verificar diferentes comportamentos da API diante de requisições válidas e inválidas.

A geração do relatório em HTML também possibilitou documentar e visualizar os resultados da execução de maneira organizada, facilitando a análise da cobertura dos testes e a identificação de possíveis falhas.