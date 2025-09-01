# 📝 TODO List - Spring Boot + Angular

Este projeto é uma aplicação **TODO List** com **backend em Spring Boot** e **frontend em Angular**.  
O objetivo é gerenciar tarefas de forma simples, servindo como exemplo de integração entre Java + Angular.  

---

## 🚀 Tecnologias

- **Backend:** Java 24.0.1, Spring Boot, Maven  
- **Frontend:** Angular 16+, TypeScript  
- **Banco de dados:** Em memória

---

## 🔧 Como rodar em desenvolvimento

O projeto roda em **duas partes (backend e frontend separados)** durante o desenvolvimento.

### 📌 1. Backend (Spring Boot)

1. Vá para a pasta do backend:
   ```bash
   cd backend
   ```
2. Execute:
   ```bash
   ./mvnw spring-boot:run
   ```
   O backend ficará disponível em:  
   `http://localhost:8080/api/tarefas`

---

### 📌 2. Frontend (Angular)

1. Vá para a pasta do frontend:

2. Instale as dependências:
   ```bash
   npm install
   ```
3. Rode a aplicação:
   ```bash
   ng serve --proxy-config ".\proxy.conf.json"
   ```
   O frontend ficará disponível em:  
   👉 `http://localhost:4200`

⚡ O arquivo `proxy.conf.json` redireciona as chamadas de API para o backend, evitando problemas de **CORS**:
```json
{
  "/api": {
    "target": "http://localhost:8080",
    "secure": false
  }
}
```
---

## ✅ Funcionalidades

- Criar uma nova tarefa  
- Marcar tarefa como concluída  
- Excluir tarefa  

---

## 🗂 Estrutura do Projeto

```
todo-list/
│
├── backend/        # Projeto Spring Boot (API REST)
│   ├── src/main/java/... 
│   ├── src/main/resources/static (onde o Angular será copiado na produção)
│   └── pom.xml
│
└── frontend/       # Projeto Angular
    ├── src/
    ├── angular.json
    └── package.json
```

---

## 🤝 Contribuição

Sinta-se à vontade para abrir **issues** e enviar **pull requests** 🚀  

---

## 📜 Licença

Este projeto está sob a licença MIT.  
