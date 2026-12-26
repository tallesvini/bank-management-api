<h1 align="center">🏦 Bank Management API</h1>

<p align="center">
  API para cadastro de bancos e emissão de boletos, com cálculo de juros por atraso.
</p>

<p align="center">
  <img alt=".NET 6" src="https://img.shields.io/badge/.NET-6-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img alt="C#" src="https://img.shields.io/badge/C%23-10-239120?style=for-the-badge&logo=csharp&logoColor=white"/>
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img alt="Clean Architecture" src="https://img.shields.io/badge/Clean-Architecture-DC2626?style=for-the-badge"/>
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-16A34A?style=for-the-badge"/>
</p>

---

## 📖 Sobre

API REST que gerencia **bancos** e **boletos bancários**. Cada boleto pertence a um banco, e o banco define o percentual de juros aplicado quando o boleto é consultado depois do vencimento.

O projeto aplica **Clean Architecture** com **CQRS**: o domínio fica isolado, os casos de uso são commands e queries tratados pelo MediatR, e a infraestrutura é registrada em um projeto próprio de injeção de dependência.

## ✨ Funcionalidades

- 🏦 **Bancos:** cadastro, listagem e consulta pelo código do banco
- 🧾 **Boletos:** emissão e consulta por id, vinculados a um banco
- 📈 **Juros por atraso:** ao consultar um boleto vencido, o valor é recalculado com o percentual de juros do banco
- ✅ **Validação de domínio:** regras de bancos e boletos com FluentValidation

## 🧩 Modelo de domínio

| Entidade | Campos principais |
|---|---|
| `Banco` | Nome, código do banco, percentual de juros |
| `Boleto` | Pagador (nome e CPF/CNPJ), beneficiário (nome e CPF/CNPJ), valor, data de vencimento, observação, banco |

## 🏗️ Arquitetura

```text
BoletoProject.Domain        Entidades, validações e contratos de repositório
BoletoProject.Application   Casos de uso (CQRS com MediatR), DTOs, serviços e mapeamentos
BoletoProject.Infra.Data    EF Core, configurações das entidades e migrations
BoletoProject.Infra.IoC     Registro de dependências
BoletoProject.WebApi        Controllers e configuração da API
```

As dependências apontam para o domínio: `WebApi → Application → Domain`, com `Infra.Data` implementando os contratos definidos no domínio.

## 📡 Endpoints

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/Banco` | Lista os bancos |
| `GET` | `/api/Banco/{codigoBanco}` | Consulta um banco pelo código |
| `POST` | `/api/Banco` | Cadastra um banco |
| `GET` | `/Boleto/{id}` | Consulta um boleto (com juros, se vencido) |
| `POST` | `/Boleto` | Emite um boleto |

A documentação interativa fica disponível no Swagger ao executar a API.

## 🛠️ Tecnologias

| Camada | Tecnologias |
|---|---|
| Linguagem e runtime | C# · .NET 6 |
| API | ASP.NET Core · Swagger |
| Aplicação | MediatR · AutoMapper · FluentValidation |
| Persistência | Entity Framework Core · PostgreSQL (Npgsql) |

## 🚀 Como executar

**Pré-requisitos:** .NET 6 SDK e PostgreSQL.

```bash
# 1. Clone o repositório
git clone https://github.com/tallesvini/bank-management-api.git
cd bank-management-api

# 2. Configure a connection string (projeto WebApi)
cd BoletoProject.WebApi
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=bank;User ID=<usuario>;Password=<senha>"
cd ..

# 3. Aplique as migrations
dotnet ef database update --project BoletoProject.Infra.Data --startup-project BoletoProject.WebApi

# 4. Execute a API
dotnet run --project BoletoProject.WebApi
```

> 🔒 Não versione credenciais. Use `dotnet user-secrets` ou variáveis de ambiente.

## 🗺️ Próximos passos

- [ ] Testes unitários e de integração
- [ ] Padronizar as rotas de boleto com o prefixo `/api`
- [ ] Atualização e cancelamento de boletos
- [ ] Docker Compose com a API e o banco

## 📄 Licença

Distribuído sob a licença [MIT](LICENSE).

## 👤 Autor

**Talles Vinicius** · [GitHub](https://github.com/tallesvini) · [LinkedIn](https://www.linkedin.com/in/tallesvinicius/)
