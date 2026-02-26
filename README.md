# ProfitControl

**ProfitControl** é um sistema web em **ASP.NET Core MVC** para controle de lucros e despesas, com dashboard, histórico e gráficos mensais.  

---

## 📝 Funcionalidades

- Login simples (usuário: **admin**, senha: **123**)  
- Dashboard com:
  - Lucro total
  - Histórico de lucros
  - Gráfico mensal de lucros
- Cadastro e exclusão de lucros  
- Cadastro e exclusão de despesas  
- Filtro por ano nos gráficos

---

## 💻 Tecnologias

- ASP.NET Core MVC  
- Entity Framework Core  
- SQL Server  
- Chart.js (para gráficos)  
- HTML, CSS moderno

---

## ⚙️ Como rodar

1. Clone este repositório:

```bash
git clone https://github.com/SEU-USERNAME/ProfitControl.git

Abra o projeto no Visual Studio 2022+

Certifique-se de ter o SQL Server rodando localmente

Atualize a connection string em appsettings.json se necessário:

"ConnectionStrings": {
  "ProfitControlContext": "Server=SEU-PC\\SQLEXPRESS;Database=ProfitControlDB;Trusted_Connection=True;"
}

Execute as migrations para criar o banco:

Add-Migration Inicial
Update-Database

Rode o projeto (F5)

Login:

Usuário: admin

Senha: 123

📂 Estrutura

Controllers/ – Controladores MVC (Dashboard, Account)

Models/ – Modelos de dados (Lucro, Despesa, Usuario)

Views/ – Telas do sistema (Dashboard, Login, Add)

Data/ – Contexto e migrations do Entity Framework

wwwroot/css/ – Estilos CSS

Program.cs – Configuração do ASP.NET Core

🔗 Observações

Projeto desenvolvido como exemplo de aprendizado e prática de C# e ASP.NET Core MVC

Permite expansão futura: exportação de relatórios, mais gráficos, autenticação avançada


