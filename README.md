# Sistema Bancário com Python - POO 🏦

Bem-vindo à versão 2.0 do Sistema Bancário! Este repositório contém a refatoração do desafio de projeto do Bootcamp de Back-End com Python (DIO / LuizaLabs), migrando a lógica de um script estruturado para um modelo totalmente Orientado a Objetos.

## 🎯 Objetivo do Desafio

O foco desta etapa foi deixar de usar dicionários para armazenar dados e passar a utilizar classes e objetos, aplicando os pilares da Programação Orientada a Objetos (Herança, Polimorfismo e Encapsulamento).

### Critérios de Sucesso Atendidos:
- [x] **Modelagem POO:** Criação de classes para `Cliente` e operações bancárias (`Depósito` e `Saque`).
- [x] **Persistência em Objetos:** Substituição do armazenamento em dicionários por instâncias de classes.
- [x] **Atualização de Métodos:** Refatoração das funções de menu para interagir com os novos objetos modelados.

---

## ⚙️ Modelagem de Classes (UML)

Abaixo, o diagrama das classes implementadas seguindo a estrutura proposta no desafio:

```mermaid
classDiagram
    class Historico {
        +adicionar_transacao(transacao : Transacao)
    }

    class Transacao {
        <<interface>>
        +registrar(conta : Conta)
    }

    class Deposito {
        -valor : float
    }

    class Saque {
        -valor : float
    }

    class Conta {
        -saldo : float
        -numero : int
        -agencia : str
        -cliente : Cliente
        -historico : Historico
        +saldo() : float
        +nova_conta(cliente : Cliente, numero : int) : Conta
        +sacar(valor : float) : bool
        +depositar(valor : float) : bool
    }

    class ContaCorrente {
        -limite : float
        -limite_saques : int
    }

    class Cliente {
        -endereco : str
        -contas : list
        +realizar_transacao(conta : Conta, transacao : Transacao)
        +adicionar_conta(conta : Conta)
    }

    class PessoaFisica {
        -cpf : str
        -nome : str
        -data_nascimento : date
    }

    %% Relacionamentos
    Cliente "1" --> "*" Conta
    Conta *-- "1" Historico
    Historico o-- "*" Transacao
    Transacao <|.. Deposito
    Transacao <|.. Saque
    Conta <|-- ContaCorrente
    Cliente <|-- PessoaFisica
