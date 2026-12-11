SindiCD
Sistema desenvolvido para a disciplina Projeto Integrador Extensionista II (PIE II), em continuidade ao projeto para o Sindipetro.

Sobre o projeto
O SindiCD é uma aplicação voltada ao gerenciamento de associados e carteirinhas digitais. O objetivo é reduzir atendimentos presenciais, facilitar a atualização cadastral dos trabalhadores e promover mais autonomia na comunicação dos mesmos com o Sindicato

Tecnologias Utilizadas
Vite+
JavaScript
Node.js
Express

Instalação

Clone o repositório
git clone https://github.com/xpcbruna/PIE2.git

Entre na pasta do projeto:
cd PIE2

Instale as dependências:
pnpm install

Banco de Dados
Criar a estrutura do banco:
SOURCE database/schema.sql;
Popular o banco com dados iniciais:
SOURCE database/seed.sql;

Executar a API
pnpm run api
A API ficará disponível em:
http://localhost:3000/api/health

Executar o Frontend
pnpm dev
A aplicação ficará disponível em:
http://localhost:5173

Endpoint disponível
GET /api/health
Resposta Esperada

{
"status": "ok"
}

Repositório GitHub
https://github.com/xpcbruna/PIE2

Estrutura Atual do Projeto
O projeto atualmente possui:
-Frontend desenvolvido com Vite+
-API Express com endpoint de verificação (/api/health)
-Estrutura de banco de dados modelada em schema.sql
-Controle de versão utilizando Git e GitHub
