# api_contatos_auth-28-08-25

Estrutura do projeto (e por quê)

api-mongo/
├── controllers/        # lógica/ação das rotas (separam a “camada HTTP” da regra de negócio)
├── middleware/         # funções que interceptam a requisição (auth, upload, validações)
├── models/             # schemas/coleções (Mongoose)
├── routes/             # endpoints (organização por domínio)
├── .env
├── app.js              # configuração da app Express
├── server.js           # sobe o servidor HTTP
