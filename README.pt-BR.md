# Dominando bancos de dados com Python

[![natorsc - databases-with-python](https://img.shields.io/static/v1?label=natorsc&message=databases-with-python&color=blue&logo=github)](https://github.com/natorsc/databases-with-python)
&emsp;
[![stars - databases-with-python](https://img.shields.io/github/stars/natorsc/databases-with-python?style=social)](https://github.com/natorsc/databases-with-python)
&emsp;
[![forks - databases-with-python](https://img.shields.io/github/forks/natorsc/databases-with-python?style=social)](https://github.com/natorsc/databases-with-python)

[![License MIT](https://img.shields.io/static/v1?label=License&message=MIT&color=blue)](./LICENSE)
[![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv)

> 🇺🇸 [English Version](./README.md)

## ✨ Sobre este projeto

Aprenda a trabalhar com diversos bancos de dados utilizando a linguagem Python através de exemplos práticos de CRUD, configurações com Docker Compose e boas práticas.

---

## 👨‍💻 Autor

Criado com 💙 por Renato Cruz. Tem dúvidas ou sugestões? Entre em contato!

[![Email](https://img.shields.io/badge/-Email-blueviolet?logo=gmail&logoColor=white)](mailto:natorsc@gmail.com)

O que estou ouvindo enquanto programo ou estudo 😎🎵:

[![Spotify](https://img.shields.io/badge/-Spotify-darkgreen?logo=spotify&logoColor=white)](https://open.spotify.com/playlist/1xf3u29puXlnrWO7MsaHL5)

## 💝 Apoie este projeto

Sua doação mantém este projeto ativo e me ajuda a continuar criando e compartilhando conteúdo útil.

### GitHub Sponsors

[https://github.com/sponsors/natorsc/](https://github.com/sponsors/natorsc/)

### Pix (Brasil)

`b1839493-2afe-484d-9272-82a3e402b36f`

---

## 🚀 Como começar

### Instalar dependências com uv

[Site oficial](https://github.com/astral-sh/uv).

```bash
uv sync
```

Verificar e atualizar dependências:

```bash
uv tree --outdated --depth=1
uv lock --upgrade-package nome_do_pacote
uv sync
```

### Verificar e formatar código com Ruff

[Site oficial](https://github.com/astral-sh/ruff).

```bash
uvx ruff check . --fix && uvx ruff format .
```

### Subir um banco de dados com Docker Compose

Cada pasta de banco de dados possui um `docker-compose.yml` configurado com *healthcheck*, rotação de logs e sem volumes persistentes (ideal para estudos rápidos e testes de conexão):

```bash
docker compose -f src/postgresql/docker-compose.yml up -d --wait
uv run python src/postgresql/main.py
docker compose -f src/postgresql/docker-compose.yml down
```

---

## 🗄️ Bancos de dados

### MariaDB

- [Docker Compose](src/mariadb/docker-compose.yml)
- [MariaDB Connector](src/mariadb/main.py)
- [MariaDB Connector + SQLAlchemy](src/mariadb/main_sqlalchemy.py)
- [MySQL Connector](src/mariadb/mysql_connector.py)
- [MySQL Connector + SQLAlchemy](src/mariadb/mysql_connector_sqlalchemy.py)

### MongoDB

- [Docker Compose](src/mongodb/docker-compose.yml)
- [PyMongo](src/mongodb/main.py)
- [MongoEngine](src/mongodb/main_mongoengine.py)

### Microsoft Access

- [Pyodbc Connector](src/ms-access/main.py)

### Microsoft SQL Server

- [Docker Compose](src/mssql-server/docker-compose.yml)
- [Pyodbc Connector](src/mssql-server/main.py)
- [Pyodbc Connector + SQLAlchemy](src/mssql-server/main_sqlalchemy.py)

### MySQL

- [Docker Compose](src/mysql/docker-compose.yml)
- [MySQL Connector](src/mysql/main.py)
- [MySQL Connector + SQLAlchemy](src/mysql/main_sqlalchemy.py)

### Oracle

- [Docker Compose](src/oracle/docker-compose.yml)
- [python-oracledb](src/oracle/main.py)
- [python-oracledb + SQLAlchemy](src/oracle/main_sqlalchemy.py)

### PostgreSQL

- [Docker Compose](src/postgresql/docker-compose.yml)
- [Psycopg](src/postgresql/main.py)
- [Psycopg + SQLAlchemy](src/postgresql/main_sqlalchemy.py)

### Redis

- [Docker Compose](src/redis/docker-compose.yml)
- [Redis Connector](src/redis/main.py)

### SQLite

- [SQLite3](src/sqlite-3/main.py)
- [SQLite3 + SQLAlchemy](src/sqlite-3/main_sqlalchemy.py)

---

## 🔗 Links

### Sites oficiais

- [MariaDB](https://mariadb.org/)
- [MongoDB](https://www.mongodb.com/)
- [Microsoft Access](https://www.microsoft.com/pt-br/microsoft-365/access)
- [Microsoft SQL Server](https://www.microsoft.com/pt-br/sql-server/sql-server-downloads)
- [MySQL](https://www.mysql.com/)
- [Oracle Database](https://www.oracle.com/database/)
- [PostgreSQL](https://www.postgresql.org/)
- [Redis](https://redis.io/)
- [SQLite](https://www.sqlite.org/)

### Conectores e ORMs

- [SQLAlchemy](https://www.sqlalchemy.org/)
- [MariaDB Connector](https://pypi.org/project/mariadb/)
- [MongoEngine](https://pypi.org/project/mongoengine/)
- [MySQL Connector](https://pypi.org/project/mysql-connector-python/)
- [Psycopg](https://pypi.org/project/psycopg/)
- [PyMongo](https://pypi.org/project/pymongo/)
- [Pyodbc](https://pypi.org/project/pyodbc/)
- [python-oracledb](https://pypi.org/project/oracledb/)
- [Redis Connector](https://pypi.org/project/redis/)
