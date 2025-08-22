# 🛒 Dycart Control API

## 📌 Visão Geral  
A **Dycart Control API** ou **Dynamic Cart Control** é uma aplicação **RESTful** desenvolvida para organizar compras de mercado, permitindo criar listas por data, adicionar itens necessários e registrar os itens comprados (com quantidade e preço unitário).  

O objetivo é oferecer uma solução simples, mas útil no dia a dia, permitindo acompanhar os gastos de cada lista de compras e manter um histórico por período.  

Este projeto é apenas o **backend (API)**, sendo o **frontend** um projeto separado.  

---

## 🎯 Objetivos do Projeto  

### Funcionais
- Facilitar a organização de compras mensais/semanais.  
- Permitir o registro de listas de compras por data.  
- Separar itens **pendentes** (a comprar) e **comprados**.  
- Calcular automaticamente o preço total de cada item com base em quantidade e preço unitário.  
- Manter histórico de listas anteriores para consultas futuras.  
- Servir como exemplo prático para **estudo e prática de TDD com Jest**.  

### Técnicos
- Desenvolver uma **API RESTful** robusta e testável usando **Express.js**.  
- Aplicar **TDD com Jest**, garantindo qualidade e cobertura de testes.  
- Implementar lógica de negócios clara, com funções de cálculo, validação de dados e manipulação de listas e itens.  
- Garantir endpoints claros e bem definidos, permitindo fácil integração com futuros frontends.  
- Integrar **Swagger** para documentação interativa e visualização dos endpoints.  

---

## 📐 Regras de Negócio  

### Listas
- Cada lista está associada a uma **data** (exemplo: `2025-08-01`).  
- Uma lista pode conter **0 ou mais itens**.  
- É possível criar múltiplas listas (exemplo: compras de julho, agosto, setembro...).  
- Uma lista só pode existir com uma data válida (ISO 8601: `YYYY-MM-DD`).  

### Itens
- Ao adicionar um item, é obrigatório informar **nome**.  
- Opcionalmente, pode ser informada uma **quantidade desejada** (exemplo: 2 pacotes de arroz).  
- O item começa sempre como **pendente** (não comprado).  

### Compras
- Quando um item é comprado, deve ser informado:  
  - **quantidadeComprada**  
  - **precoUnitario**  
- O sistema calcula automaticamente o **precoTotal = quantidadeComprada × precoUnitario**.  
- O status do item passa a ser **comprado**.  
- É possível atualizar um item comprado (por exemplo, corrigir quantidade ou preço informado).  

### Relatórios
- Deve ser possível listar:  
  - Itens pendentes.  
  - Itens comprados.  
  - Total gasto da lista.  

---

## 🛠️ Tecnologias Utilizadas 
- **TypeScript** 
- **Node.js**  
- **Express.js**  
- **Jest** (testes unitários e TDD)  
- **Supertest** (para testes de integração da API)  
- **Swagger** (documentação interativa da API)  
- **ESLint + Prettier** (boas práticas de código)  
- **SQLite ou PostgreSQL** (persistência de dados – a definir)  

---

## 📌 Endpoints da API  

### 🔹 Listas
- **POST /listas** → Criar nova lista (informar `data`).  
- **GET /listas** → Listar todas as listas.  
- **GET /listas/:data** → Buscar lista por data.  
- **DELETE /listas/:data** → Remover lista (com todos os itens).  

### 🔹 Itens
- **POST /listas/:data/itens** → Adicionar item (nome obrigatório, quantidadeDesejada opcional).  
- **GET /listas/:data/itens** → Listar todos os itens de uma lista.  
- **GET /listas/:data/itens/pendentes** → Listar apenas os pendentes.  
- **GET /listas/:data/itens/comprados** → Listar apenas os comprados.  
- **PUT /listas/:data/itens/:id/comprar** → Registrar compra do item (quantidadeComprada e precoUnitario).  
- **PUT /listas/:data/itens/:id** → Atualizar informações do item.  
- **DELETE /listas/:data/itens/:id** → Remover item de uma lista.  

### 🔹 Relatórios
- **GET /listas/:data/total** → Retornar total gasto da lista.  

---

## 🧪 Estratégia de Testes (TDD com Jest)
- Testes unitários:  
  - Funções de cálculo (`precoTotal`, somar gastos da lista).  
  - Validação de dados (nome obrigatório, preço ≥ 0, etc).  
- Testes de integração:  
  - Fluxo de criar lista → adicionar item → registrar compra → calcular total.  
- Cobertura mínima: **80%**.  

---