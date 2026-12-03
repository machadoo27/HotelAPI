# 🏨 API de Gestão de Hotéis em Python

- Este projeto consiste numa API desenvolvida em Python com Flask, que permite gerir hotéis e utilizadores. Os dados ficam guardados numa base de dados SQLite e as operações protegidas exigem autenticação com token JWT.

## 🔧 Funcionalidades

- A API oferece as seguintes operações:
- Listar hotéis (GET /hoteis): Devolve todos os hotéis registados.
- Consultar hotel (GET /hoteis/id_hotel): Devolve os dados de um hotel específico. Caso não exista, o sistema avisa o utilizador.
- Inserir hotel (POST /hoteis/id_hotel): Permite adicionar um novo hotel com nome, estrelas, diária e cidade. Caso o id já exista, o sistema avisa o utilizador. Requer login.
- Atualizar hotel (PUT /hoteis/id_hotel): Permite alterar os dados de um hotel existente. Requer login.
- Eliminar hotel (DELETE /hoteis/id_hotel): Remove um hotel da base de dados. Requer login.
- Registar utilizador (POST /registar): Permite criar um novo utilizador com username e password.
- Consultar e eliminar utilizador (GET e DELETE /users/username): Permite ver ou remover um utilizador. A eliminação requer login.
- Login (POST /login): Valida o username e a password e devolve um token de acesso.
- Logout (POST /logout): Invalida o token atual, que deixa de dar acesso à API.

## 🧠 Funcionamento

- A aplicação é iniciada no ficheiro app.py, que configura a base de dados, o sistema de tokens JWT e liga todas as rotas.
- As rotas estão organizadas na pasta resources: hotel.py (hotéis) e user.py (utilizadores, login e logout).
- Os modelos da base de dados estão na pasta models:
- hotel.py: tabela hoteis, com id, nome, estrelas, diária e cidade.
- user.py: tabela utilizadores, com id, username e password.
- O ficheiro con_sql.py cria a ligação à base de dados e o ficheiro blocklist.py guarda os tokens que já fizeram logout.
- A base de dados fica no ficheiro instance/hoteis.db e é criada automaticamente quando a aplicação arranca.
- A pasta collections contém pedidos de exemplo para testar a API no Bruno (listar, inserir, atualizar e eliminar hotéis, registar utilizador e login).

## ▶️ Como executar

- Certifica-te de que tens o Python instalado.
- Instala as bibliotecas: pip install flask flask-restful flask-sqlalchemy flask-jwt-extended
- Arranca o servidor: python app.py
- A API fica disponível em http://127.0.0.1:5000
- Faz login em /login, copia o token e usa-o nos pedidos que exigem autenticação (Bearer Token).
