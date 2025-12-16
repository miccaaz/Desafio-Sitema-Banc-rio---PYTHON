# 🏦 Sistema Bancário Simples em Python

## 📌 Descrição do Projeto

Este projeto consiste em um **Sistema Bancário Simples desenvolvido em Python**, criado como parte de um **desafio prático** com o objetivo de consolidar conceitos fundamentais da linguagem, como funções, estruturas de controle, listas, dicionários e boas práticas de organização de código.

O sistema funciona via **terminal (CLI)** e simula operações bancárias básicas, permitindo o gerenciamento de usuários, contas bancárias e movimentações financeiras de forma simples e intuitiva.

---

## ⚙️ Funcionalidades

* 💰 **Depósito** de valores
* 💸 **Saque**, com regras de limite por operação e quantidade diária
* 📄 **Emissão de extrato** detalhado
* 👤 **Criação de usuários** (identificados por CPF)
* 🏦 **Criação de contas bancárias** vinculadas a usuários
* 📋 **Listagem de contas cadastradas**

---

## 🧠 Regras de Negócio Implementadas

* O valor de depósito deve ser positivo
* O saque respeita:

  * Saldo disponível
  * Limite máximo por saque (R$ 500,00)
  * Limite de até 3 saques
* Cada conta está vinculada a um único usuário
* Não é permitido criar usuários com CPF duplicado

---

## 🛠️ Tecnologias Utilizadas

* **Python 3**
* Execução via **terminal/console**

---

## 🚀 Possíveis Melhorias Futuras

* Persistência de dados (arquivo ou banco de dados)
* Implementação de autenticação por usuário
* Interface gráfica ou aplicação web
* Histórico de transações por conta
* Testes automatizados

---

## 📚 Aprendizados

Este projeto reforça conceitos essenciais da programação em Python, como:

* Uso de funções com parâmetros posicionais e nomeados
* Manipulação de listas e dicionários
* Validações de regras de negócio
* Estruturação de um sistema modular

---

📌 *Projeto desenvolvido para fins educacionais e de prática em Python.*
