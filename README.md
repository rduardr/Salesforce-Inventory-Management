# Inventory Management | Salesforce

Uma solução de gerenciamento de estoque e solicitações internas desenvolvida na plataforma Salesforce, com o objetivo de organizar o controle de materiais, automatizar atualizações de estoque e gerenciar solicitações por meio de processos de aprovação.

## Visão Geral

O projeto Inventory Management foi desenvolvido como um projeto prático de portfólio Salesforce, com foco na aplicação de recursos da plataforma em um cenário empresarial.

A solução centraliza o gerenciamento de itens e solicitações internas, utilizando automações, processos de aprovação, validações de dados e controle de acesso por perfil de usuário.

O principal objetivo é demonstrar como o Salesforce pode ser utilizado para estruturar processos de negócio e transformar necessidades operacionais em soluções funcionais.

## Problema de Negócio

O gerenciamento de estoque e de solicitações internas de materiais pode se tornar complexo quando as informações estão descentralizadas e os processos dependem de atualizações manuais.

Este projeto busca solucionar esses desafios por meio de uma solução centralizada que permite:

- Gerenciar itens do estoque.
- Criar e acompanhar solicitações internas.
- Encaminhar solicitações para aprovação.
- Atualizar automaticamente as quantidades em estoque.
- Impedir solicitações que ultrapassem a quantidade disponível.
- Acompanhar informações relacionadas ao estoque e às solicitações.

## Principais Funcionalidades

### Gerenciamento de Itens

- Cadastro e gerenciamento de itens.
- Tipos de registro separados para Consumíveis e Ativos.
- Prevenção de cadastros duplicados.
- Regras de validação de dados.

### Gerenciamento de Solicitações

- Criação de solicitações internas.
- Associação de múltiplos itens a uma única solicitação.
- Acompanhamento das solicitações.
- Processo de aprovação baseado no valor da solicitação.

### Processo de Aprovação

- Envio de solicitações para aprovação.
- Direcionamento das aprovações com base na hierarquia de gestores.
- Fluxos de aprovação e rejeição.
- Histórico de aprovações.

### Automações de Estoque

- Baixa automática do estoque quando um item solicitado é confirmado.
- Validação da disponibilidade de estoque.
- Bloqueio da confirmação quando a quantidade solicitada ultrapassa o estoque disponível.

### Gerenciamento de Acessos

- Separação de responsabilidades entre Solicitantes, Tesoureiros e Aprovadores.
- Configuração de Perfis e Permission Sets.
- Configuração de Field-Level Security (FLS).
- Controle de acesso a objetos e registros.

### Relatórios e Dashboards

- Acompanhamento do estoque.
- Monitoramento das solicitações.
- Visualização dos níveis de estoque.
- Indicadores operacionais.

## Modelo de Dados

A solução é estruturada em torno de três objetos personalizados:

| Objeto | Descrição |
|---|---|
| Item | Armazena as informações dos itens do estoque, incluindo consumíveis e ativos. |
| Request | Representa uma solicitação interna criada por um usuário. |
| Request Item | Relaciona os itens do estoque às solicitações e armazena as quantidades solicitadas e demais informações. |

O modelo de dados separa os registros de estoque das transações de solicitação, permitindo que uma única solicitação contenha múltiplos itens.

## Recursos e Tecnologias Salesforce

- Objetos Personalizados (Custom Objects)
- Campos e Relacionamentos Personalizados
- Tipos de Registro (Record Types)
- Layouts de Página (Page Layouts)
- Regras de Validação (Validation Rules)
- Gerenciamento de Duplicidade (Duplicate Management)
- Salesforce Flow
- Processos de Aprovação (Approval Processes)
- Perfis (Profiles)
- Permission Sets
- Field-Level Security (FLS)
- Relatórios e Dashboards

## Imagens do Projeto

Nesta seção serão adicionadas imagens das principais funcionalidades e configurações desenvolvidas no projeto.

## Melhorias Futuras

Possíveis melhorias planejadas para versões futuras:

- Gerenciamento de estoque por departamento.
- Controle de orçamento por departamento.
- Automação avançada do status das solicitações.
- Processos de compras externas e reposição de estoque.
- Integração com sistemas ERP.
- Análises avançadas de estoque.

## Escopo do Projeto

Este repositório documenta a primeira versão (V1) da solução Inventory Management.

A versão atual tem como foco o gerenciamento de estoque, solicitações internas, processos de aprovação e automação de movimentações de estoque.

Funcionalidades relacionadas a controle financeiro, compras externas e integração com sistemas ERP estão fora do escopo desta versão inicial.

## Autor

Desenvolvido como projeto pessoal de portfólio Salesforce, com o objetivo de aprofundar conhecimentos práticos em administração da plataforma, automação de processos e gerenciamento de processos de negócio.
