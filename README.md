# API Checkout Rest e GraphQL

Se você é aluno da Pós-Graduação em Automação de Testes de Software (Turma 2), faça um fork desse repositório e boa sorte em seu trabalho de conclusão da disciplina.

## Instalação

```bash
npm install express jsonwebtoken swagger-ui-express apollo-server-express graphql
```

## Exemplos de chamadas

### REST

#### Registro de usuário
```bash
curl -X POST http://localhost:3000/api/users/register \
	-H "Content-Type: application/json" \
	-d '{"name":"Novo Usuário","email":"novo@email.com","password":"senha123"}'
```

#### Login
```bash
curl -X POST http://localhost:3000/api/users/login \
	-H "Content-Type: application/json" \
	-d '{"email":"novo@email.com","password":"senha123"}'
```

#### Checkout (boleto)
```bash
curl -X POST http://localhost:3000/api/checkout \
	-H "Content-Type: application/json" \
	-H "Authorization: Bearer <TOKEN_JWT>" \
	-d '{
		"items": [{"productId":1,"quantity":2}],
		"freight": 20,
		"paymentMethod": "boleto"
	}'
```

#### Checkout (cartão de crédito)
```bash
curl -X POST http://localhost:3000/api/checkout \
	-H "Content-Type: application/json" \
	-H "Authorization: Bearer <TOKEN_JWT>" \
	-d '{
		"items": [{"productId":2,"quantity":1}],
		"freight": 15,
		"paymentMethod": "credit_card",
		"cardData": {
			"number": "4111111111111111",
			"name": "Nome do Titular",
			"expiry": "12/30",
			"cvv": "123"
		}
	}'
```

### GraphQL

#### Registro de usuário
Mutation:
```graphql
mutation Register($name: String!, $email: String!, $password: String!) {
  register(name: $name, email: $email, password: $password) {
    email
    name
  }
}

Variables:
{
  "name": "Julio",
  "email": "julio@abc.com",
  "password": "123456"
}
```

#### Login
Mutation:
```graphql
mutation Login($email: String!, $password: String!) {
  login(email: $email, password: $password) {
    token
  }
}

Variables:
{
  "email": "alice@email.com",
  "password": "123456"
}
```


#### Checkout (boleto)
Mutation (envie o token JWT no header Authorization: Bearer <TOKEN_JWT>):
```graphql
mutation Checkout($items: [CheckoutItemInput!]!, $freight: Float!, $paymentMethod: String!, $cardData: CardDataInput) {
  checkout(items: $items, freight: $freight, paymentMethod: $paymentMethod, cardData: $cardData) {
    freight
    items {
      productId
      quantity
    }
    paymentMethod
    userId
    valorFinal
  }
}

Variables:
{
  "items": [
    {
      "productId": 1,
      "quantity": 2
    },
    {
      "productId": 2,
      "quantity": 1
    }
  ],
  "freight": 10,
  "paymentMethod": "boleto"
}
```

#### Checkout (cartão de crédito)
Mutation (envie o token JWT no header Authorization: Bearer <TOKEN_JWT>):
```graphql
mutation {
	checkout(
		items: [{productId: 2, quantity: 1}],
		freight: 15,
		paymentMethod: "credit_card",
		cardData: {
			number: "4111111111111111",
			name: "Nome do Titular",
			expiry: "12/30",
			cvv: "123"
		}
	) {
		valorFinal
		paymentMethod
		freight
		items { productId quantity }
	}
}

Variables:
{
  "items": [
    {
      "productId": 1,
      "quantity": 2
    },
    {
      "productId": 2,
      "quantity": 1
    }
  ],
  "freight": 10,
  "paymentMethod": "credit_card",
  "cardData": {
    "cvv": "123",
    "expiry": "10/04",
    "name": "Julio Costa",
    "number": "1234432112344321"
  }
}
```

#### Consulta de usuários
Query:
```graphql
query Users {
  users {
    email
    name
  }
}
```

## Como rodar

### REST
```bash
node rest/server.js
```
Acesse a documentação Swagger em [http://localhost:3000/api-docs](http://localhost:3000/api-docs)

### GraphQL
```bash
node graphql/app.js
```
Acesse o playground GraphQL em [http://localhost:4000/graphql](http://localhost:4000/graphql)

## Endpoints REST
- POST `/api/users/register` — Registro de usuário
- POST `/api/users/login` — Login (retorna token JWT)
- POST `/api/checkout` — Checkout (requer token JWT)

## Regras de Checkout
- Só pode fazer checkout com token JWT válido
- Informe lista de produtos, quantidades, valor do frete, método de pagamento e dados do cartão se necessário
- 5% de desconto no valor total se pagar com cartão
- Resposta do checkout contém valor final

## Banco de dados
- Usuários e produtos em memória (veja arquivos em `src/models`)

## Testes
- Para testes automatizados, importe o `app` de `rest/app.js` ou `graphql/app.js` sem o método `listen()`

## Testes de Performance K6

O projeto inclui testes de performance com K6 localizados em `test/k6/`. Abaixo estão os conceitos K6 utilizados e suas localizações no código:

### Conceitos K6 Utilizados

1. **Thresholds** - `test/k6/checkout.test.js` (linhas 75-78)
   - Definição de limites de desempenho: `http_req_duration` p(95) < 2000ms e `checkout_duration` p(95) < 2000ms
   - Localização: `export const options`

2. **Checks** - `test/k6/checkout.test.js` (linhas 40-42, 56-58, 121-123)
   - Validações de status HTTP nas funções `registerUser()`, `loginUser()` e no grupo "Checkout Process"
   - Verificam se as respostas retornam os status esperados (201, 200, 200)

3. **Helpers** - `test/k6/checkout.test.js` (linhas 13-67) e `test/k6/helpers/`
   - `getBaseUrl()` (linhas 13-16): Obtém URL base do ambiente ou usa localhost:3000
   - `generateRandomEmail()` (linhas 18-22): Gera emails aleatórios com timestamp
   - `registerUser()` (linhas 24-42): Auxiliar para registrar usuários com validação de status 201
   - `loginUser()` (linhas 44-60): Auxiliar para fazer login e obter token JWT
   - Arquivos adicionais em `test/k6/helpers/`: `authHelper.js`, `generateRandomEmail.js`, `getBaseUrl.js`

4. **Trends** - `test/k6/checkout.test.js` (linhas 81-82)
   - `checkoutDuration`: Rastreia a duração da requisição de checkout (linha 120)
   - `serverWaitingTimeOnLogin`: Rastreia o tempo de espera do servidor no login (linha 59)
   - Métricas customizadas que capturam `response.timings.duration` e `response.timings.waiting`

5. **Faker** - `test/k6/checkout.test.js` (linha 5 e 29)
   - Importação: `import faker from 'k6/x/faker'`
   - Uso: `faker.internet.password()` na função `registerUser()` para gerar senhas aleatórias

6. **Environment Variables** - `test/k6/checkout.test.js` (linhas 14, 132)
   - `__ENV.BASE_URL`: Variável de ambiente para configurar a URL base do servidor (padrão: localhost:3000)
   - `__ENV.REPORT_PATH`: Variável de ambiente para configurar o caminho do relatório HTML (padrão: /tmp/reports)

7. **Stages** - `test/k6/checkout.test.js` (linhas 70-77)
   - Implementação de stress testing com 4 fases de carga:
     - **Fase 1 (30s)**: Ramp-up para 10 VUs (aquecimento do sistema)
     - **Fase 2 (1m)**: Aumento para 25 VUs (carga moderada)
     - **Fase 3 (1m)**: Aumento para 50 VUs (stress test - encontrar limite)
     - **Fase 4 (30s)**: Ramp-down para 0 VUs (desligamento gradual)
   - Total de duração: 3 minutos
   - Localização: `export const options` com propriedade `stages`

8. **Reusing de Responses** - `test/k6/checkout.test.js` (linhas 57, 118)
   - Token JWT retornado do login é reutilizado: `const token = response.json('token')` (linha 57)
   - Token é usado no header de autorização do checkout: `'Authorization': \`Bearer ${token}\`` (linha 118)

9. **JWT Authentication Token** - `test/k6/checkout.test.js` (linhas 57, 118)
   - Captura do token na função `loginUser()`: `const token = response.json('token')`
   - Uso no checkout: `'Authorization': \`Bearer ${token}\`` no header da requisição
   - Integração com autenticação REST API

10. **Data-Driven Testing** - `test/k6/checkout.test.js` (linhas 9-10, 88-96)
    - Arquivo de dados: `test/k6/testData.json`
    - Importação com SharedArray: `const usernames = new SharedArray('usernames', function () { return JSON.parse(open('./testData.json')); })`
    - Reutilização de dados: Cada VU obtém um email base do arquivo testData.json
    - Unicidade garantida: Adiciona timestamp e número de iteração ao email base
    - Exemplo: `user1_1765133953000_42@test.com`, `user1_1765133953001_43@test.com`

11. **Groups** - `test/k6/checkout.test.js` (linhas 99-107, 109-127)
    - Grupo 1: `group('User Registration and Authentication', function () { ... })` - Agrupa registro e login
    - Grupo 2: `group('Checkout Process', function () { ... })` - Agrupa o processo de checkout
    - Groups organizam cenários e facilitam análise de resultados por fases do teste

7. **Stages** - `test/k6/checkout.test.js` (linhas 70-77)
   - Implementação de stress testing com 4 fases de carga:
     - **Fase 1 (30s)**: Ramp-up para 10 VUs (aquecimento do sistema)
     - **Fase 2 (1m)**: Aumento para 25 VUs (carga moderada)
     - **Fase 3 (1m)**: Aumento para 50 VUs (stress test - encontrar limite)
     - **Fase 4 (30s)**: Ramp-down para 0 VUs (desligamento gradual)
   - Total de duração: 3 minutos
   - Localização: `export const options` com propriedade `stages`

8. **Reusing de Responses** - `test/k6/checkout.test.js` (linhas 57, 118)
   - Token JWT retornado do login é reutilizado: `const token = response.json('token')` (linha 57)
   - Token é usado no header de autorização do checkout: `'Authorization': \`Bearer ${token}\`` (linha 118)

9. **JWT Authentication Token** - `test/k6/checkout.test.js` (linhas 57, 118)
   - Captura do token na função `loginUser()`: `const token = response.json('token')`
   - Uso no checkout: `'Authorization': \`Bearer ${token}\`` no header da requisição
   - Integração com autenticação REST API

10. **Data-Driven Testing** - `test/k6/checkout.test.js` (linhas 9-10, 88-96)
    - Arquivo de dados: `test/k6/testData.json`
    - Importação com SharedArray: `const usernames = new SharedArray('usernames', function () { return JSON.parse(open('./testData.json')); })`
    - Reutilização de dados: Cada VU obtém um email base do arquivo testData.json
    - Unicidade garantida: Adiciona timestamp e número de iteração ao email base
    - Exemplo: `user1_1765133953000_42@test.com`, `user1_1765133953001_43@test.com`

11. **Groups** - `test/k6/checkout.test.js` (linhas 99-107, 109-127)
    - Grupo 1: `group('User Registration and Authentication', function () { ... })` - Agrupa registro e login
    - Grupo 2: `group('Checkout Process', function () { ... })` - Agrupa o processo de checkout
    - Groups organizam cenários e facilitam análise de resultados por fases do teste

### Como rodar os testes de performance

```bash
# Navegar até o diretório do teste
cd test/k6

# Executar com configuração padrão (50 VUs por 3 minutos com stages)
k6 run checkout.test.js

# Executar com URL customizada
k6 run checkout.test.js --env BASE_URL=http://localhost:3000

# Executar com caminho customizado para o relatório
k6 run checkout.test.js --env REPORT_PATH=/caminho/para/reports

# Executar com ambas as variáveis de ambiente
k6 run checkout.test.js --env BASE_URL=http://localhost:3000 --env REPORT_PATH=./reports
```

### Relatório HTML
Os testes geram um relatório HTML detalhado em `reports/summary.html` que inclui:
- Resumo de performance com estatísticas completas
- Gráficos de requisições, latência e taxa de erro
- Métricas customizadas (Trends): checkout_duration e serverWaitingTimeOnLogin
- Status dos checks (registro, login, checkout)
- Tempo de execução por stage (aquecimento, carga moderada, stress, desligamento)
- Análise de thresholds com indicadores de passou/falhou
- Distribuição de Virtual Users (VUs) ao longo do tempo

## Documentação
- Swagger disponível em `/api-docs`
- Playground GraphQL disponível em `/graphql`
