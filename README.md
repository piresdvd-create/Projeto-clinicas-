# Projeto-clinicas-
Trabalho de cadastro de clinicas 
Sistema de Agendamentos - Vue.js + Node.js
Descrição
Aplicação web full stack para cadastro, login e gerenciamento de agendamentos, desenvolvida com Vue.js no frontend e Node.js + Express no backend. O sistema utiliza autenticação JWT, integração com ViaCEP para preenchimento automático de endereço e com OpenWeatherMap para exibição de informações climáticas relacionadas ao local da consulta.
Funcionalidades
cadastro de usuários;
login com autenticação JWT;
proteção de rotas para usuários autenticados;
criação, listagem e exclusão de agendamentos;
painel administrativo para visualização geral;
consulta automática de endereço via CEP;
obtenção de clima por cidade;
estrutura pronta para deploy.
Tecnologias Utilizadas
Frontend
Vue 3
Vue Router
Pinia
Axios
Vite
Backend
Node.js
Express
MongoDB
Mongoose
JWT
bcryptjs
express-validator
Helmet
CORS
Morgan
APIs externas
ViaCEP
OpenWeatherMap
Estrutura do Projeto
```bash
agendamento-app/
├── backend/
├── frontend/
└── README.md
```
Requisitos
Node.js 18 ou superior
npm 9 ou superior
MongoDB local ou MongoDB Atlas
chave de API do OpenWeatherMap
Configuração do Backend
```bash
cd backend
npm install
cp .env.example .env
```
Preencha o arquivo `.env` com as variáveis:
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/agendamento_app
JWT_SECRET=troque_esta_chave_por_uma_chave_segura
OPENWEATHER_API_KEY=sua_chave_openweather
FRONTEND_URL=http://localhost:5173
```
Para iniciar o backend em modo de desenvolvimento:
```bash
npm run dev
```
Configuração do Frontend
```bash
cd frontend
npm install
cp .env.example .env
```
Preencha o arquivo `.env` com a URL da API:
```env
VITE_API_URL=http://localhost:5000/api
```
Para iniciar o frontend:
```bash
npm run dev
```
Endpoints principais da API
Autenticação
`POST /api/auth/register` - cadastra usuário
`POST /api/auth/login` - realiza login
`GET /api/auth/profile` - retorna perfil autenticado
Agendamentos
`POST /api/schedules` - cria agendamento
`GET /api/schedules` - lista agendamentos do usuário
`PUT /api/schedules/:id` - atualiza agendamento
`DELETE /api/schedules/:id` - remove agendamento
`GET /api/schedules/admin/all` - lista geral para administrador
Fluxo de Uso
O usuário cria uma conta.
Realiza login.
O sistema gera um token JWT.
O usuário acessa o painel e cria agendamentos.
Ao informar o CEP, o backend consulta a API ViaCEP.
O backend utiliza a cidade retornada para buscar clima na OpenWeatherMap.
O agendamento é salvo com endereço e clima associados.
Conta Administrativa
Para testar o painel administrativo, altere manualmente o campo `role` de um usuário no banco para `admin`.
Build para Produção
Frontend
```bash
cd frontend
npm run build
```
Backend
```bash
cd backend
npm start
```
Deploy
Sugestão de publicação do frontend
Vercel
Netlify
Sugestão de publicação do backend
Render
Railway
VPS com PM2 e Nginx
Banco de dados
MongoDB Atlas
