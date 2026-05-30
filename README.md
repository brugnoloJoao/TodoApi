---

# TodoApi - API REST com Minimal API

Este projeto consiste na implementação de uma API REST para gerenciamento de tarefas (To-do list) desenvolvida como Situação de Aprendizagem para a disciplina de **Tecnologias de Informação e Conectividade** do curso superior de **Tecnologia em Análise e Desenvolvimento de Sistemas (CST em ADS)** no **SENAI Ribeirão Preto**.

* **Professor:** Gustavo Avellar (gustavo.avellar@sp.senai.br)
* **Aluno:** João Brugnolo

---

## 🚀 Tecnologias Utilizadas

* **Linguagem:** C#
* **Framework Web:** ASP.NET Core (Minimal APIs)
* **Versão do SDK:** .NET 9.0 (ou superior)
* **ORM:** Entity Framework Core
* **Banco de Dados:** SQL Server (instância LocalDB)
* **IDE:** Visual Studio Community 2026

---

## 📁 Estrutura do Projeto

A arquitetura de arquivos da aplicação segue a organização abaixo:

```text
TodoApi/
│
├── Data/
│   └── TodoDb.cs           # Contexto do Entity Framework Core
│
├── Dtos/
│   ├── TodoItemDto.cs      # DTO para exibição e criação de tarefas
│   └── TodoPatchDto.cs     # DTO para atualizações parciais (PATCH)
│
├── Models/
│   └── Todo.cs             # Modelo de domínio (Entidade do Banco de Dados)
│
├── appsettings.json        # Configurações de conexão e logs
├── Program.cs              # Inicialização da aplicação e endpoints (Minimal API)
└── TodoApi.http            # Arquivo de testes de requisições HTTP

```

---

## ⚙️ Instruções de Configuração e Instalação

### 1. Criação do Projeto

No Visual Studio Community 2026, crie um novo projeto escolhendo o template **ASP.NET Core Empty**, configurando os seguintes dados:

* **Nome:** `TodoApi`
* **Framework:** `.NET 9.0` (ou `.NET 10.0` conforme a necessidade)

### 2. Instalação dos Pacotes NuGet

Abra o **Package Manager Console** (*Console do Gerenciador de Pacotes*) no Visual Studio e execute os seguintes comandos para instalar as dependências necessárias:

```powershell
Install-Package Microsoft.EntityFrameworkCore.SqlServer -Version 9.0.0
Install-Package Microsoft.EntityFrameworkCore.Design -Version 9.0.0
Install-Package Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore -Version 9.0.0
Install-Package Microsoft.EntityFrameworkCore.Tools -Version 9.0.0

```

*Nota: Caso o projeto seja configurado utilizando o .NET 10.0, remova o sufixo `-Version 9.0.0` dos comandos acima.*

### 3. Configuração do Banco de Dados

Certifique-se de que a string de conexão no arquivo `appsettings.json` está apontando corretamente para o seu LocalDB local:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=TodoApiDb;Trusted_Connection=True;TrustServerCertificate=True;"
}

```

### 4. Criação e Execução das Migrations (Banco de Dados)

Para gerar a estrutura das tabelas no SQL Server através do Entity Framework Core, execute os comandos abaixo no **Package Manager Console**:

```powershell
Add-Migration InitialCreate
Update-Database

```

---

## 🛠️ Endpoints da API

A API expõe as seguintes rotas a partir do prefixo `/todoitems`:

| Método | Endpoint | Descrição |
| --- | --- | --- |
| **GET** | `/todoitems` | Retorna todas as tarefas (Suporta o filtro opcional `?isComplete=true/false`). |
| **GET** | `/todoitems/{id}` | Busca uma tarefa específica baseada no identificador numérico. |
| **POST** | `/todoitems` | Cria uma nova tarefa (O campo `name` é obrigatório). |
| **PUT** | `/todoitems/{id}` | Substitui completamente os dados de uma tarefa existente. |
| **PATCH** | `/todoitems/{id}` | Atualiza parcialmente os campos (`name` ou `isComplete`) de uma tarefa. |
| **DELETE** | `/todoitems/{id}` | Remove permanentemente uma tarefa do banco de dados. |

---

## 🧪 Testando as Requisições

Você pode testar todos os endpoints listados acima diretamente pelo Visual Studio utilizando o arquivo integrado `TodoApi.http` presente na raiz do projeto.

Exemplo de requisição para **criar uma nova tarefa**:

```http
POST https://localhost:7093/todoitems
Content-Type: application/json

{
  "name": "Fazer trabalho de TINCO",
  "isComplete": false
}

```
