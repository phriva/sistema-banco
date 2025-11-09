# 🏦 Sistema Bancário em Python

Este projeto foi desenvolvido durante um curso da **Digital Innovation One (DIO)**, com o objetivo de praticar **Programação Orientada a Objetos (POO)** em Python e aplicar conceitos de **boas práticas de código**, **abstração**, **herança**, **encapsulamento** e **polimorfismo**.  

O sistema simula um **banco digital**, permitindo criar clientes, contas, realizar depósitos, saques, consultar extratos e registrar logs de todas as operações.

---

## 🚀 Funcionalidades

- ✅ Criar novo cliente (usuário)
- ✅ Criar nova conta corrente
- ✅ Listar contas cadastradas
- ✅ Realizar depósitos
- ✅ Realizar saques com limite de valor e quantidade
- ✅ Consultar extrato completo da conta
- ✅ Registrar todas as ações em um arquivo de log (`log.txt`)
- ✅ Controlar o número de transações diárias (máx. 2 por dia)

---

## 🧩 Estrutura do Projeto

### 🧱 Classes Principais

| Classe | Função |
|--------|--------|
| **Cliente** | Representa o cliente do banco (possui endereço e contas associadas). |
| **PessoaFisica** | Subclasse de `Cliente` com informações pessoais (nome, CPF, data de nascimento). |
| **Conta** | Classe base para contas bancárias, com saldo, número e histórico. |
| **ContaCorrente** | Especialização de `Conta` com limite e controle de número de saques. |
| **Historico** | Armazena todas as transações realizadas e permite gerar relatórios. |
| **Transacao** | Classe abstrata para representar uma operação bancária. |
| **Deposito** e **Saque** | Implementações concretas de transações. |
| **ContasIterador** | Permite percorrer e exibir contas formatadas. |

---

## ⚙️ Decorador de Log

Cada função principal é envolvida pelo decorador `@log_transacao`, que registra todas as ações realizadas no sistema dentro de um arquivo chamado **`log.txt`**, contendo:

- Data e hora da execução  
- Nome da função executada  
- Argumentos utilizados  
- Valor retornado  

Esse recurso é útil para auditoria e acompanhamento das operações do sistema.

---

## 💡 Conceitos Aprendidos Durante o Curso

Durante o desenvolvimento deste projeto, foi possível praticar e compreender diversos conceitos fundamentais da **Programação Orientada a Objetos (POO)** e da **linguagem Python**, como:

- 🧠 **Abstração**: separar a definição do comportamento (classe abstrata `Transacao`).
- 🏗️ **Herança**: compartilhamento e especialização de classes (`ContaCorrente` herda de `Conta`).
- 🔒 **Encapsulamento**: uso de propriedades privadas e getters (`@property`).
- 🔁 **Polimorfismo**: redefinição de métodos herdados, como o `sacar()` em `ContaCorrente`.
- 🧾 **Iteradores e Geradores**: implementação de classes que podem ser percorridas com `for` (`ContasIterador`).
- 🧩 **Funções Decoradoras**: adicionar comportamento extra sem modificar o código original (`log_transacao`).
- 📆 **Manipulação de datas**: registrar e filtrar transações do dia com `datetime`.
- 💬 **Interação com o usuário**: criação de menus e leitura de entradas pelo terminal.

---

## 🧠 Fluxo do Sistema

```text
[1] Criar Cliente  →  [2] Criar Conta  →  [3] Depositar / Sacar  →  [4] Extrato / Listagem
