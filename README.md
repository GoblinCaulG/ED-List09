![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github)
![Status](https://img.shields.io/badge/status-Completo-brightgreen?style=for-the-badge)
![Estrutura de Dados](https://img.shields.io/badge/Estrutura%20de%20Dados-TAD-blue?style=for-the-badge)

# 📚 ED09 — Gerenciador de Lista de Livros em Java

Este projeto apresenta a implementação de uma **Lista Sequencial (Array)** aplicada a um **sistema de gerenciamento de livros**, desenvolvido manualmente em **Java**, sem o uso de bibliotecas prontas.

Cada livro é representado por um **ID inteiro**, permitindo realizar operações completas de manipulação da estrutura, simulando um sistema simples de cadastro.

---

# 🧠 Estrutura do Projeto

## 📌 Interface (TAD)
Arquivo: `BookListTAD.java`

Define todas as operações disponíveis na lista de livros, seguindo o conceito de **Tipo Abstrato de Dados (TAD)**:

- Inserção
- Remoção
- Busca
- Atualização
- Consulta
- Verificação de estado

---

## ⚙️ Implementação
Arquivo: `BookList.java`

Responsável pela lógica da lista, utilizando um **array estático**.

### 🔹 Atributos:
- `int[] listaBook` → Armazena os IDs dos livros
- `int contador` → Controla a quantidade de livros

---

## 🚀 Funcionalidades

### ➕ Inserção
- `addBook(int ID)` → Adiciona um livro ao final da lista

---

### ➖ Remoção
- `removerBook(int ID)` → Remove um livro pelo ID
- `removerPorPosicao(int posicao)` → Remove um livro pela posição
- `limparListaBook()` → Remove todos os livros

---

### 🔄 Atualização
- `atualizarID(int antigoID, int novoID)` → Atualiza o ID de um livro existente

---

### 🔍 Busca e Consulta
- `verificarExistencia(int ID)` → Verifica se o livro existe
- `obterBookPorPosicao(int ID)` → Retorna a posição do livro
- `totalBook()` → Retorna a quantidade de livros

---

### 📊 Estado da Lista
- `estaCheia()` → Verifica se a lista está cheia

---

## 🧪 Programa Principal
Arquivo: `main.java`

Sistema com **menu interativo via terminal**, permitindo:

- Adicionar livros
- Remover livros por ID ou posição
- Buscar livros
- Atualizar IDs
- Verificar status da lista
- Limpar lista

---

# 🧠 Conceitos Aplicados

- Estrutura de Dados (Lista Sequencial)
- Tipo Abstrato de Dados (TAD)
- Arrays
- Manipulação de índices
- Laços de repetição (`for`, `while`)
- Estruturas condicionais
- Encapsulamento
- Separação entre interface e implementação

---

# ⚙️ Tecnologias

- Java
- JDK 17+
- IntelliJ IDEA
- Git
- GitHub

---

# ▶️ Como Executar

1. Clonar o repositório:
```
git clone https://github.com/SEU-USUARIO/ED09.git
```

2. Entrar na pasta:
```
cd ED09
```

3. Compilar:
```
javac service/*.java ED09/*.java
```

4. Executar:
```
java ED09.main
```

---

# 🎯 Objetivo

Projeto desenvolvido para fins acadêmicos com o objetivo de **compreender na prática o funcionamento interno de listas sequenciais**, sem utilizar estruturas prontas da linguagem.

A proposta reforça o domínio de:

- Lógica de programação
- Manipulação de memória
- Organização de código

---

# 💡 Diferenciais do Projeto

- Implementação manual de lista usando array
- Separação clara entre **TAD (interface)** e **implementação**
- Menu interativo funcional
- Tratamento de erros (lista cheia, posição inválida, etc.)
- Código simples e didático para aprendizado

---

# 👨‍💻 Autor

Carlos Sales
