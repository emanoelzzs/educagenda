
# EduAgenda 📚

Sistema de gerenciamento de aulas desenvolvido com **Node.js e Express**, permitindo cadastrar, listar, consultar, alterar e excluir aulas.

O projeto possui duas formas de utilização: uma API REST e uma interface interativa via terminal (CLI).

## 🚀 Funcionalidades

- Cadastro de aulas.
- Listagem de aulas.
- Consulta de aulas por ID.
- Alteração de aulas pelo terminal.
- Exclusão de aulas.
- Armazenamento de dados em arquivo JSON.

## 🛠️ Tecnologias utilizadas

- Node.js
- JavaScript
- Express
- JSON
- @inquirer/prompts
- prompt-sync

## 📁 Estrutura do projeto

```text
educagenda/
│
├── data/
│   └── aulas.json
│
├── models/
│   └── Aula.js
│
├── routes/
│   └── aulas.js
│
├── services/
│   └── aulaService.js
│
├── index.js
├── servidor.js
├── terminal.js
├── package.json
└── package-lock.json
```

## ⚙️ Instalação

**1. Clone o repositório:**

```bash
git clone https://github.com/emanoelzzs/educagenda.git
```

**2. Entre na pasta do projeto:**

```bash
cd educagenda
```

**3. Instale as dependências:**

```bash
npm install
```

## ▶️ Como executar

**Iniciar o servidor:**

```bash
npm start
```

**Executar em modo desenvolvimento:**

```bash
npm run dev
```

**Iniciar a interface de terminal:**

```bash
npm run terminal
```

A API estará disponível em:

```text
http://localhost:3000
```

## 🌐 Rotas da API

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/aulas` | Lista todas as aulas |
| GET | `/aulas/:id` | Consulta uma aula |
| POST | `/aulas` | Cadastra uma aula |
| DELETE | `/aulas/:id` | Exclui uma aula |

### Exemplo de cadastro

**POST** `/aulas`

```json
{
  "materia": "Matemática",
  "titulo": "Introdução à Álgebra",
  "descricao": "Aula sobre conceitos básicos de álgebra."
}
```

Os campos `materia` e `titulo` são obrigatórios.

## 💾 Armazenamento

Os dados são armazenados localmente no arquivo `data/aulas.json`, utilizando o formato JSON.

Cada aula possui:

- ID
- Matéria
- Título
- Data
- Descrição

---

<p align="center">
  Desenvolvido com Node.js e Express.
  <br>
  <strong>EduAgenda — Organização e gerenciamento de aulas.</strong>
</p>
