# DDD Full Cycle — Order Repository

Implementação da camada de infraestrutura de uma aplicação de vendas utilizando **Domain Driven Design (DDD)** e **Test Driven Development (TDD)** com TypeScript.

## Pré-requisitos

- [Node.js](https://nodejs.org/) v16 ou superior
- npm v8 ou superior

## Instalação

Clone o repositório e instale as dependências:

```bash
git clone https://github.com/Bansuk/ddd-fullcycle.git
cd ddd-fullcycle
npm install
```

## Rodando os testes

```bash
npm test
```

O comando executa a verificação de tipos do TypeScript e, em seguida, todos os testes automatizados com Jest.

## Estrutura do projeto

```
src/
├── domain/                  # Regras de negócio (entidades, value objects, eventos)
│   ├── @shared/             # Interfaces e contratos compartilhados
│   ├── checkout/            # Domínio de pedidos (Order)
│   ├── customer/            # Domínio de clientes (Customer)
│   └── product/             # Domínio de produtos (Product)
└── infrastructure/          # Implementações de repositórios com Sequelize + SQLite
    ├── customer/
    ├── order/
    └── product/
```

## Tecnologias

- **TypeScript** — linguagem principal
- **Jest** — framework de testes
- **Sequelize + SQLite** — persistência de dados nos testes
