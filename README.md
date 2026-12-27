# Mastering databases with Python

[![natorsc - databases-with-python](https://img.shields.io/static/v1?label=natorsc&message=databases-with-python&color=blue&logo=github)](https://github.com/natorsc/databases-with-python)
&emsp;
[![stars - databases-with-python](https://img.shields.io/github/stars/natorsc/databases-with-python?style=social)](https://github.com/natorsc/databases-with-python)
&emsp;
[![forks - databases-with-python](https://img.shields.io/github/forks/natorsc/databases-with-python?style=social)](https://github.com/natorsc/databases-with-python)

[![License MIT](https://img.shields.io/static/v1?label=License&message=MIT&color=blue)](./LICENSE)

[![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv)

## ✨ About this project

Learn how to work with various databases using the Python programming language through practical examples, tips, and best practices.

---

## 👨‍💻 Author

Crafted with 💙 by Renato Cruz. Got questions or feedback? Reach out anytime!

[![Email](https://img.shields.io/badge/-Email-blueviolet?logo=gmail&logoColor=white)](mailto:natorsc@gmail.com)

What I'm listening to while I code or study 😎🎵:

[![Spotify](https://img.shields.io/badge/-Spotify-darkgreen?logo=spotify&logoColor=white)](https://open.spotify.com/playlist/1xf3u29puXlnrWO7MsaHL5)

## 💝 Support this project

Your donation keeps this project alive and helps me continue creating and sharing useful content.

### GitHub Sponsors

[https://github.com/sponsors/natorsc/](https://github.com/sponsors/natorsc/)

### Pix (Brazil)

`b1839493-2afe-484d-9272-82a3e402b36f`

---

## Uv

[Site oficial](https://github.com/astral-sh/uv).

### Verificar atualizações:

```bash
uv tree --outdated --depth=1
uv lock --upgrade-package nome_do_pacote
uv sync
```

---

## Ruff

[Site oficial](https://github.com/astral-sh/ruff).

### Formatar código

```bash
uvx ruff check . --fix && uvx ruff format .
```

---

## Databases

### MariaDB

- [Docker-compose](src/mariadb/docker-compose.yml).
- [MariaDB Connector](src/mariadb/main.py).
- [MariaDB Connector + SQLAlchemy](src/mariadb/main_sqlalchemy.py).
- [MySQL Connector](src/mariadb/mysql_connector.py).
- [MySQL Connector + SQLAlchemy](src/mariadb/mysql_connector_sqlalchemy.py).

### MongoDB

- [Docker-compose](src/mongodb/docker-compose.yml).
- [PyMongo](src/mongodb/main.py).
- [MongoEngine](src/mongodb/main_mongoengine.py).

### Microsoft Access

- [Pyodbc Connector](src/ms-access/main.py).

### Microsoft SQL Server

- [Docker-compose](src/mssql-server/docker-compose.yml).
- [Pyodbc Connector](src/mssql-server/main.py).
- [Pyodbc Connector + SQLAlchemy](src/mssql-server/main_sqlalchemy.py).

### MySQL

- [Docker-compose](src/mysql/docker-compose.yml).
- [MySQL Connector](src/mysql/main.py).
- [MySQL Connector + SQLAlchemy](src/mysql/main_sqlalchemy.py).

### Oracle

- [Docker-compose](src/oracle/docker-compose.yml).
- [python-oracledb](src/oracle/main.py).
- [python-oracledb + SQLAlchemy](src/oracle/main_sqlalchemy.py).

### PostgreSQL

- [Docker-compose](src/postgresql/docker-compose.yml).
- [Psycopg](src/postgresql/main.py).
- [Psycopg + SQLAlchemy](src/postgresql/main_sqlalchemy.py).

### Redis

- [Docker-compose](src/redis/docker-compose.yml).
- [Redis Connector](src/redis/main.py).

### SQLite

- [SQLite3](src/sqlite-3/main.py).
- [SQLite3 + SQLAlchemy](src/sqlite-3/main_sqlalchemy.py).

---

## Links

- [SQLAlchemy](https://www.sqlalchemy.org/).

### Official websites

- [MariaDB](https://mariadb.org/).
- [MongoDB](https://www.mongodb.com/).
- [Microsoft Access](https://www.microsoft.com/pt-br/microsoft-365/access).
- [Microsoft SQL Server](https://www.microsoft.com/pt-br/sql-server/sql-server-downloads).
- [MySQL](https://www.mysql.com/).
- [Oracle](https://www.oracle.com/database/).
- [PostgreSQL](https://www.postgresql.org/).
- [Redis](https://redis.io/).
- [SQLite](https://www.sqlite.org/).

### Connectors

- [MariaDB Connector](https://pypi.org/project/mariadb/).
- [PyMongo](https://pypi.org/project/pymongo/).
- [Pyodbc](https://pypi.org/project/pymongo/).
- [MySQL Connector](https://pypi.org/project/mysql-connector-python/).
- [python-oracledb](https://pypi.org/project/oracledb/).
- [Redis Connector](https://pypi.org/project/redis/).

---
