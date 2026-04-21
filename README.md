# API de Filmes

Este projeto consiste em uma API REST para gerenciamento de filmes, desenvolvida em Python com FastAPI, utilizando SQLite para persistência de dados e Docker para execução em container.

## Funcionalidades

A API permite:

- Listar todos os filmes cadastrados
- Cadastrar um novo filme
- Buscar um filme por ID
- Atualizar um filme existente
- Remover um filme

## Tecnologias utilizadas

- Python
- FastAPI
- SQLAlchemy
- SQLite
- Docker
- Docker Compose

## Estrutura do projeto

```bash
wattio-filmes/
├── app/
│   ├── database/
│   │   └── connection.py
│   ├── models/
│   │   └── filme.py
│   ├── routes/
│   │   └── filmes.py
│   ├── schemas/
│   │   └── filme.py
│   ├── services/
│   │   └── filme_service.py
│   └── main.py
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## Como subir a aplicação com Docker

Com o Docker instalado, execute o comando abaixo na raiz do projeto:

```bash
docker compose up --build
```

Após a execução, a aplicação estará disponível em:
```bash
http://127.0.0.1:8000
```

A documentação interativa da API pode ser acessada em:
```bash
http://127.0.0.1:8000/docs
```
## Exemplos de uso da API

### Criar um filme

Requisição:

```bash
POST /filmes
```
Corpo da requisição (JSON):
```bash
{
  "titulo": "Interestelar",
  "diretor": "Christopher Nolan",
  "ano": 2014,
  "genero": "Ficção científica"
}
```
Resposta esperada:
```bash
{
  
  "titulo": "Interestelar",
  "diretor": "Christopher Nolan",
  "ano": 2014,
  "genero": "Ficção científica",
  "id": 1
}
```
### Listar filmes
```bash
GET /filmes
```

### Buscar filme por ID
```bash
GET /filmes/{id}
```

### Atualizar filme
```bash
PUT /filmes/{id}
```

### Remover filme
```bash
DELETE /filmes/{id}
```
