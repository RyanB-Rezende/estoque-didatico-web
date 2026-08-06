<div align="center">

# 📦 Sistema de Estoque Didático

Aplicação web para gerenciamento de materiais, usuários, cursos, turmas e movimentações de estoque em um ambiente educacional.

![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=000)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3FCF8E?style=for-the-badge&logo=supabase&logoColor=fff)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=fff)

</div>

---

## 📖 Sobre o projeto

O **Sistema de Estoque Didático** foi desenvolvido para organizar o controle de materiais utilizados em cursos e turmas.

A aplicação reúne autenticação, controle de acesso por perfil, cadastro de produtos, movimentações de estoque, usuários, cursos, turmas, solicitações e notificações.

O projeto possui finalidade acadêmica e demonstrativa, sendo mantido como parte do meu portfólio profissional.

---

## ✨ Principais funcionalidades

### 🔐 Autenticação e permissões

- Login e encerramento de sessão;
- proteção das páginas internas;
- diferenciação entre perfis administrativos e instrutores;
- restrição de rotas conforme a permissão do usuário.

### 📦 Produtos e estoque

- Cadastro, edição e listagem de produtos;
- controle de quantidade e saldo;
- registro de entradas e saídas;
- consulta ao histórico de movimentações;
- organização por código, medida e local de armazenamento.

### 👥 Usuários

- Cadastro de usuários;
- listagem e edição de dados;
- controle de acesso administrativo.

### 📚 Cursos e turmas

- Cadastro e edição de cursos;
- gerenciamento de turmas;
- organização dos materiais utilizados no ambiente educacional.

### 👨‍🏫 Área do instrutor

- Consulta de progresso;
- envio e acompanhamento de solicitações;
- acesso às funcionalidades permitidas para o perfil.

### 🔔 Notificações

- Central de notificações;
- contador de avisos não lidos;
- atualização periódica das notificações.

### 🧪 Testes

- Testes de componentes e serviços;
- validação dos principais fluxos de autenticação e produtos;
- uso de mocks para isolar integrações externas.

---

## 🛠️ Tecnologias utilizadas

- **React 19**
- **JavaScript**
- **React Router**
- **Supabase**
- **Bootstrap 5**
- **Bootstrap Icons**
- **React Icons**
- **Jest**
- **React Testing Library**
- **Git e GitHub**

---

## 🗂️ Estrutura principal

```text
src/
├── components/
│   ├── common/
│   ├── cursos/
│   ├── home/
│   ├── instrutor/
│   ├── login/
│   ├── movimentacao/
│   ├── notify/
│   ├── produtos/
│   ├── turma/
│   └── usuario/
├── routes/
├── services/
├── tests/
├── App.js
└── index.js
```

---

## 🚀 Executando o projeto

### Pré-requisitos

- Node.js 18 ou superior;
- npm;
- Git.

### Instalação

```bash
git clone https://github.com/RyanB-Rezende/estoque-didatico-web.git
cd estoque-didatico-web
npm install
npm start
```

A aplicação será iniciada em:

```text
http://localhost:3000
```

### Testes

```bash
npm test -- --watchAll=false
```

### Build de produção

```bash
npm run build
```

---

## ⚠️ Configuração do Supabase

Este projeto depende de uma estrutura de banco de dados criada no Supabase durante o desenvolvimento acadêmico.

Para executar uma cópia independente, é necessário criar uma instância própria e adaptar as tabelas, políticas de acesso e credenciais utilizadas pela aplicação.

A inclusão de variáveis de ambiente, scripts SQL e dados demonstrativos está planejada como melhoria futura.

---

## 📌 Status

**Projeto acadêmico concluído e mantido para demonstração de portfólio.**

O repositório apresenta conceitos como:

- autenticação;
- controle de acesso por perfil;
- operações CRUD;
- integração com banco de dados;
- componentização;
- roteamento;
- organização por serviços;
- testes automatizados;
- feedback visual e tratamento de ações do usuário.

---

## 🔮 Melhorias planejadas

- Externalizar a configuração do Supabase para variáveis de ambiente;
- adicionar scripts de criação do banco de dados;
- incluir dados fictícios para demonstração;
- publicar uma versão acessível para testes;
- adicionar imagens e GIFs das principais telas;
- ampliar os testes automatizados;
- melhorar a responsividade em dispositivos móveis.

---

## 👨‍💻 Autor

Desenvolvido por **Ryan Belchior Rezende**.

- [GitHub](https://github.com/RyanB-Rezende)
- [LinkedIn](https://www.linkedin.com/in/ryan-belchior-rezende/)
- E-mail: `ryan.b.rezende@gmail.com`

---

<div align="center">

Desenvolvido com React, Supabase e bastante café. ☕💻

</div>
