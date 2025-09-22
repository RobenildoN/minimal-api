# Minimal API

API mínima para fins de estudo, criada no curso de .NET da [Digital Innovation One](https://www.dio.me/).

## Descrição

Esta é uma API simples para gerenciamento de veículos e administradores. Ela permite:

- Cadastrar, listar, buscar, atualizar e deletar veículos.
- Cadastrar e listar administradores.
- Sistema de login com autenticação baseada em JWT.
- Controle de acesso baseado em perfis (Administrador, Editor).

## Tecnologias Utilizadas

- [.NET 6](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
- [Entity Framework Core](https://docs.microsoft.com/en-us/ef/)
- [MySQL](https://www.mysql.com/)
- [Swagger/OpenAPI](https://swagger.io/)

## Estrutura do Projeto

O projeto está dividido nas seguintes camadas:

-   `Api`: Camada de apresentação, responsável por expor os endpoints da API.
-   `Dominio`: Camada de domínio, contendo as entidades, DTOs, serviços e interfaces.
-   `Infraestrutura`: Camada de infraestrutura, responsável pela comunicação com o banco de dados.
-   `Test`: Projeto de testes unitários.

## Como Executar

1.  **Clone o repositório:**
    ```bash
    git clone https://github.com/RobenildoN/minimal-api.git
    ```
2.  **Configure a string de conexão:**
    - Abra o arquivo `Api/appsettings.json` e altere a string de conexão do MySQL.
3.  **Execute as migrations:**
    ```bash
    cd Api
    dotnet ef database update
    ```
4.  **Execute o projeto:**
    ```bash
    dotnet run
    ```
5.  **Acesse a documentação do Swagger:**
    - `http://localhost:5000/swagger`

## Endpoints da API

### Home

-   `GET /`: Retorna uma mensagem de boas-vindas.

### Administradores

-   `POST /administradores/login`: Realiza o login de um administrador e retorna um token JWT.
-   `GET /administradores`: Retorna uma lista de administradores (requer perfil "Adm").
-   `GET /administradores/{id}`: Retorna um administrador específico (requer perfil "Adm").
-   `POST /administradores`: Cria um novo administrador (requer perfil "Adm").

### Veículos

-   `POST /veiculos`: Cria um novo veículo (requer perfil "Adm" ou "Editor").
-   `GET /veiculos`: Retorna uma lista de veículos (requer autenticação).
-   `GET /veiculos/{id}`: Retorna um veículo específico (requer perfil "Adm" ou "Editor").
-   `PUT /veiculos/{id}`: Atualiza um veículo (requer perfil "Adm").
-   `DELETE /veiculos/{id}`: Deleta um veículo (requer perfil "Adm").
