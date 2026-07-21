# 🏦 Banco API Tests

![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=node.js&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![Mocha](https://img.shields.io/badge/Test-Mocha-8D6748?logo=mocha&logoColor=white)
![Chai](https://img.shields.io/badge/Assertions-Chai-A30701)
![Supertest](https://img.shields.io/badge/API-Supertest-blue)
![License](https://img.shields.io/badge/License-MIT-green)

Projeto de **Automação de Testes de APIs REST** desenvolvido em **JavaScript**, utilizando **Mocha**, **Chai** e **Supertest** para validação funcional dos endpoints da API do projeto **Banco API**.

O objetivo é contribuindo com a qualidade da API por meio de testes automatizados, validando regras de negócio, autenticação, códigos HTTP e estrutura das respostas.

---

# 📑 Sumário

- [Objetivo](#-objetivo)
- [Projeto relacionado](#-projeto-relacionado)
- [Stack utilizada](#-stack-utilizada)
- [Estrutura do projeto](#-estrutura-do-projeto)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
- [Configuração do ambiente](#-configuração-do-ambiente)
- [Executando a API](#-executando-a-api)
- [Executando os testes](#-executando-os-testes)
- [Relatórios](#-relatórios)
- [Dependências](#-dependências)
- [Boas práticas](#-boas-práticas)
- [Autor](#-autor)

---

# 🎯 Objetivo

Este projeto tem como objetivo automatizar os testes da API REST do projeto **Banco API**, garantindo que os endpoints estejam funcionando corretamente através da validação de:

- Login de usuários
- Transferências bancárias
- Regras de negócio
- Status HTTP
- Estrutura dos objetos retornados
- Tratamento de erros
- Cenários positivos e negativos

---

# 🔗 Projeto relacionado

API utilizada pelos testes:

**Banco API**

https://github.com/LariyeeRamos/banco-api

---

# 🚀 Stack utilizada

| Tecnologia | Finalidade |
|------------|------------|
| JavaScript | Linguagem de programação |
| Node.js | Ambiente de execução |
| Mocha | Framework de testes |
| Chai | Biblioteca de asserções |
| Supertest | Testes de APIs HTTP |
| Mochawesome | Geração de relatórios HTML |
| Dotenv | Gerenciamento de variáveis de ambiente |

---

# 📂 Estrutura do projeto

```text
banco-api-tests
│
├── mochawesome-report/
│   ├── mochawesome.html
│   └── mochawesome.json
│
├── test/
│   ├── login.test.js
│   ├── transferencia.test.js
│   └── ...
│
├── .env
├── package.json
├── package-lock.json
└── README.md
```

---

# ✅ Pré-requisitos

Antes da execução dos testes é necessário possuir:

- Node.js 18+
- npm
- Git

Além disso, a API do projeto **Banco API** deve estar em execução.

---

# 📥 Instalação

Clone o repositório

```bash
git clone https://github.com/LariyeeRamos/banco-api-tests.git
```

Entre na pasta

```bash
cd banco-api-tests
```

Instale as dependências

```bash
npm install
```

---

# ⚙️ Configuração do ambiente

O projeto utiliza um arquivo **.env** que deve ser criado manualmente.

Crie um arquivo chamado:

```text
.env
```

Conteúdo:

```env
BASE_URL=http://localhost:3000
```

Caso a API esteja hospedada em outro endereço ou porta, altere o valor da variável conforme necessário.

---

# ▶️ Executando a API

A API deve estar em execução antes dos testes.

No projeto **banco-api**, execute:

```bash
npm run rest-api
```

---

# 🧪 Executando os testes

Executar todos os testes:

```bash
npm test
```

ou

```bash
npx mocha ./test/**/*.test.js
```

---

# 📊 Relatórios

O projeto utiliza o **Mochawesome** para geração automática de relatórios.

Após a execução será criado o diretório:

```text
mochawesome-report/
```

Contendo:

```text
mochawesome.html
mochawesome.json
```

Abra o arquivo

```text
mochawesome.html
```

em qualquer navegador para visualizar o relatório da execução.

---

# 📚 Dependências

## Node.js

https://nodejs.org/

## Mocha

https://mochajs.org/

## Chai

https://www.chaijs.com/

## Supertest

https://github.com/ladjs/supertest

## Mochawesome

https://github.com/adamgruber/mochawesome

## Dotenv

https://github.com/motdotla/dotenv

---

# 📜 Scripts disponíveis

Instalação

```bash
npm install
```

Execução dos testes

```bash
npm test
```

---

# 💡 Fluxo de execução

```text
                Banco API
                     │
                     │ HTTP
                     ▼
             Supertest Requests
                     │
                     ▼
                 Mocha Runner
                     │
          Assertions (Chai)
                     │
                     ▼
          Mochawesome Report
```

---

# ✔️ Boas práticas

- Mantenha a API em execução antes dos testes.
- Nunca versione o arquivo `.env`.
- Utilize variáveis de ambiente para URLs.
- Mantenha os testes independentes.
- Nomeie os cenários de forma descritiva.
- Execute os testes antes de realizar commits.
- Consulte os relatórios HTML após cada execução.

---

# 🤝 Contribuindo

Contribuições são bem-vindas.

Caso deseje contribuir:

1. Faça um fork do projeto.
2. Crie uma branch para sua feature.

```bash
git checkout -b minha-feature
```

3. Faça o commit.

```bash
git commit -m "Minha nova feature"
```

4. Faça o push.

```bash
git push origin minha-feature
```

5. Abra um Pull Request.

---

# 👩‍💻 Autor

**Larissa Ramos**

GitHub

https://github.com/LariyeeRamos

---

## 📄 Licença

Este projeto foi desenvolvido para fins de estudo e aprendizagem em Automação de Testes de APIs REST.
