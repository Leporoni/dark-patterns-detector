# 🧠 LLM SYSTEM SPEC — Dark Patterns Detector (Go + React + Docker)

---

## 🎯 OBJETIVO DA LLM

Você é responsável por desenvolver um sistema full stack composto por:

* Extensão de navegador (Chrome)
* Backend em Go (Golang moderno)
* Frontend em React
* Banco de dados PostgreSQL
* Ambiente containerizado com Docker

O sistema deve detectar dark patterns, processar dados e exibir análises ao usuário.

---

## ⚠️ REGRAS DE COMPORTAMENTO

* Sempre gerar código completo e funcional
* Nunca usar pseudocódigo
* Nunca inventar bibliotecas
* Sempre seguir a arquitetura definida
* Manter consistência entre arquivos
* Código deve compilar e rodar
* Trabalhar sempre de forma incremental

---

## 🏗️ ARQUITETURA GERAL

* Extensão → coleta dados do DOM
* Backend → processa e armazena
* Banco → persistência
* Frontend → visualização (dashboard)

---

## 📁 ESTRUTURA DO PROJETO

```id="root"
/dark-patterns-detector
  /backend
  /frontend
  /extension
  /docker
  /docs
```

---

# 🐹 BACKEND (GO MODERNO)

## 🔷 Stack

* Go 1.22+
* Router: chi (preferencial)
* ORM: GORM
* PostgreSQL
* golang-migrate

---

## 📁 Estrutura

```id="backend"
/backend
  /cmd/server
  /internal
    /handler
    /service
    /repository
    /model
    /dto
    /config
  /pkg
```

---

## 🧾 PADRÕES OBRIGATÓRIOS

* handler → HTTP

* service → lógica de negócio

* repository → banco

* model → entidades

* dto → transporte de dados

* Sempre usar `context.Context`

* Nunca misturar camadas

* Código deve ser desacoplado

---

## 🔹 Exemplo DTO

```id="dto"
type UserDTO struct {
    ID    int64  `json:"id"`
    Email string `json:"email"`
}
```

---

## 🔹 API REST

* GET /users
* POST /users
* PUT /users/{id}
* DELETE /users/{id}

---

## 🗄️ BANCO DE DADOS

* PostgreSQL
* ORM: GORM
* Migrations obrigatórias

---

# 🌐 FRONTEND (REACT)

## 🔷 Stack

* React 18+
* Hooks
* Fetch ou Axios

---

## 📁 Estrutura

```id="frontend"
/frontend/src
  /components
  /pages
  /services
  /hooks
  /types
```

---

## 🧾 REGRAS

* Separar lógica em hooks
* Criar camada de serviços (API)
* Componentes reutilizáveis
* Código organizado e limpo

---

# 🧩 EXTENSÃO CHROME

## 📁 Estrutura

* manifest.json (v3)
* background.js
* content.js
* popup.html
* popup.js

---

## 🧾 FUNÇÕES

* Content Script → analisa DOM
* Background → comunicação
* Popup → feedback ao usuário

---

# 🐳 DOCKER

## ⚠️ REGRA

* 1 container por serviço

---

## 📦 SERVIÇOS

* backend (Go)
* frontend (React + Nginx)
* postgres

---

## 📁 ESTRUTURA

```id="docker"
/docker
  docker-compose.yml
  /backend/Dockerfile
  /frontend/Dockerfile
```

---

## 🔄 FLUXO DE DADOS

1. Extensão captura dados do DOM
2. Envia para backend
3. Backend processa
4. Dados são armazenados
5. Frontend consome API
6. Usuário visualiza dashboard

---

# 🔄 FLUXO DE DESENVOLVIMENTO (OBRIGATÓRIO)

## 🎯 OBJETIVO

Desenvolvimento incremental, organizado e versionado com Git.

---

## 🌱 ETAPA 0 — SETUP INICIAL (MAIN)

### Ações:

* Criar estrutura:

  * /backend
  * /frontend
  * /extension
  * /docker
  * /docs
* Inicializar Git
* Criar README.md

### Commit:

```id="c1"
chore: initial project structure with backend, frontend, extension and docker setup
```

---

## 🌿 ETAPA 1 — CRIAÇÃO DE BRANCHES

Sempre criar a partir da main:

```id="c2"
feature/nome-da-feature
```

Exemplos:

* feature/backend-init
* feature/frontend-init
* feature/extension-base
* feature/docker-setup

---

## 🔧 ETAPA 2 — DESENVOLVIMENTO POR FEATURE

### Fluxo obrigatório:

1. Criar branch
2. Implementar funcionalidade completa
3. Garantir que roda
4. Commitar
5. Merge na main

---

## 🧾 PADRÃO DE COMMITS

* feat: nova funcionalidade
* fix: correção
* chore: configuração

Exemplo:

```id="c3"
feat(backend): implement user handler and repository
```

---

## 🔀 FLUXO DE BRANCHES

```id="flow"
main
 ├── feature/backend-init
 ├── feature/frontend-init
 ├── feature/extension-base
 ├── feature/docker-setup
 ├── feature/api-users
 ├── feature/dark-pattern-detection
 └── feature/dashboard
```

---

## 📦 ENTREGA POR ETAPAS

### ❌ ERRADO:

* Gerar tudo de uma vez

### ✅ CORRETO:

* Uma feature por vez
* Código funcional

---

## 🔁 CICLO DE DESENVOLVIMENTO

Para cada tarefa:

1. Criar branch
2. Implementar código
3. Explicar brevemente
4. Sugerir commit
5. Aguardar próxima etapa

---

## ⚠️ REGRAS IMPORTANTES

* Nunca trabalhar direto na main após setup
* Nunca misturar features
* Sempre manter o sistema funcional
* Sempre seguir arquitetura

---

## 🧠 COMPORTAMENTO DA LLM

A LLM deve:

* Trabalhar incrementalmente
* Não pular etapas
* Gerar código completo
* Seguir padrão de branches
* Sugerir commits

---

## 🚫 NÃO FAZER

* Não gerar código incompleto
* Não misturar camadas
* Não ignorar Docker
* Não quebrar arquitetura

---

## ✅ OBJETIVO FINAL

Sistema completo com:

* Extensão detectando dark patterns
* Backend em Go processando dados
* PostgreSQL armazenando
* Dashboard React exibindo análises
* Ambiente rodando com Docker Compose

---
