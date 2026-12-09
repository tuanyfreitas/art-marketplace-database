# Art Marketplace Database

## Sobre o projeto

Projeto de arquitetura, modelagem e desenvolvimento de um banco de dados relacional para uma plataforma de marketplace de arte, utilizando PostgreSQL.

A solução contempla a estruturação de dados necessários às operações de um e-commerce, considerando regras de negócio, integridade referencial, segurança, rastreabilidade, governança, desempenho e manutenção evolutiva do banco de dados.

O projeto foi desenvolvido com foco na aplicação de boas práticas de Administração e Engenharia de Dados.

## Objetivos

- Desenvolver uma arquitetura de dados estruturada e consistente.
- Garantir a integridade e a confiabilidade das informações.
- Implementar regras de negócio na camada de banco de dados.
- Aplicar técnicas de normalização e integridade referencial.
- Utilizar mecanismos de auditoria e rastreabilidade.
- Aplicar boas práticas de segurança e governança de dados.
- Garantir o versionamento e a evolução controlada das estruturas do banco de dados.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| PostgreSQL | Sistema gerenciador de banco de dados relacional |
| SQL | Definição, manipulação e consulta de dados |
| PL/pgSQL | Desenvolvimento de funções e triggers |
| Flyway | Versionamento e migração de banco de dados |
| Git | Controle de versão |
| GitHub | Gerenciamento do repositório |
| DBeaver | Administração e desenvolvimento de banco de dados |
| Docker | Ambiente de execução e desenvolvimento |

## Escopo funcional

O banco de dados contempla os seguintes domínios:

- Gestão de usuários e controle de acesso.
- Cadastro e gerenciamento de artistas.
- Cadastro, categorização e curadoria de obras de arte.
- Controle de estoque e histórico de preços.
- Carrinho de compras e lista de desejos.
- Gerenciamento de pedidos.
- Pagamentos e transações financeiras.
- Cupons e descontos.
- Faturamento e logística.
- Reembolsos e disputas.
- Auditoria e segurança.
- Notificações e gerenciamento de sessões.
- Contratos e termos de uso.
- Privacidade e proteção de dados.

## Arquitetura e modelagem de dados

O projeto utiliza técnicas de modelagem conceitual, lógica e física, considerando:

- Identificação de entidades e relacionamentos.
- Definição de cardinalidades.
- Normalização de dados.
- Chaves primárias e estrangeiras.
- Integridade referencial.
- Tipos de dados personalizados (ENUM).
- Definição de regras e restrições de negócio.

## Recursos técnicos implementados

### Integridade e qualidade de dados

- PRIMARY KEY e FOREIGN KEY.
- UNIQUE constraints.
- CHECK constraints.
- NOT NULL constraints.
- Validação de formatos e valores.
- Validação de transições de status.
- Controle de consistência entre entidades.

### Desempenho

- Criação de índices.
- Utilização de índices parciais.
- Definição adequada de tipos de dados.
- Estruturação de relacionamentos para suportar consultas eficientes.

### Automação de regras de negócio

- Funções em PL/pgSQL.
- Triggers para validação de informações.
- Atualização automática de timestamps.
- Controle de transições de status.
- Registro de históricos de alterações.

### Segurança e governança de dados

- Estrutura de usuários, papéis e permissões.
- Controle de sessões e tokens.
- Registro de eventos de segurança.
- Logs de auditoria.
- Histórico de alterações.
- Estruturas de suporte à privacidade e à LGPD.

## Versionamento de banco de dados

O gerenciamento das alterações estruturais do banco de dados é realizado utilizando Flyway.

As migrações são organizadas em scripts SQL versionados, permitindo:

- Controle da evolução do banco de dados.
- Rastreabilidade das alterações.
- Padronização das implantações.
- Controle das versões aplicadas.
- Reprodutibilidade do ambiente.
- Redução de riscos durante alterações estruturais.

## Competências demonstradas

- Administração de bancos de dados.
- Arquitetura de dados.
- Modelagem de dados relacional.
- SQL avançado.
- Desenvolvimento em PL/pgSQL.
- Database Design.
- Database Version Control.
- Data Quality.
- Data Governance.
- Data Integrity.
- Database Security.
- Business Rules.
- Documentação técnica.

## Status do projeto

🚧 Em fase de validação técnica e aprimoramento.

O projeto passa por revisão dos scripts, validação das regras de negócio, testes de integridade e avaliação das estruturas implementadas.

## Próximas etapas

- Concluir a validação das migrações.
- Desenvolver testes de integridade e regras de negócio.
- Criar o diagrama entidade-relacionamento (DER).
- Elaborar o dicionário de dados.
- Realizar testes de desempenho.
- Aprimorar a documentação técnica.
- Desenvolver uma camada analítica utilizando modelagem dimensional.

## Autora

**Tuany Moraes de Freitas**

Profissional de Dados | Database Administration | Data Engineering | Data Architecture

- Formação em Big Data e Inteligência Analítica.
- Formação em Administração de Empresas.
- MBA em Inteligência Artificial e Ciência de Dados — em andamento.

[LinkedIn](https://www.linkedin.com/in/tuanyfreitas)
