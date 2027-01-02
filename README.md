# Domain-Driven Design com TypeScript

Estudo prático de DDD: um domínio de clientes, produtos e pedidos, com as regras de negócio isoladas do banco de dados e cobertas por testes.

## Conceitos aplicados

- **Entidades e objetos de valor:** `Customer`, `Product`, `Order` e `Address` validam as próprias regras
- **Serviços de domínio:** criação de pedidos com pontos de recompensa para o cliente
- **Eventos de domínio:** `EventDispatcher` com handlers para cliente criado, mudança de endereço e produto criado
- **Fábricas:** criação de clientes, produtos e pedidos
- **Repositórios:** interfaces no domínio e implementação com Sequelize na infraestrutura

## Estrutura

```
src/
├── domain/            regras de negócio, sem dependência de banco
│   ├── checkout/
│   ├── customer/
│   ├── product/
│   └── @shared/       contratos de eventos e repositórios
└── infrastructure/    repositórios com Sequelize e SQLite
```

## Como rodar os testes

Pré-requisito: Node.js 20.

```bash
npm ci
npm test
```

São 48 testes em 13 suítes, entre testes de unidade do domínio e de integração dos repositórios.

## Tecnologias

TypeScript · Jest · Sequelize · SQLite
