# Inventory Management | Salesforce

Uma solução de gerenciamento de estoque e solicitações internas desenvolvida na plataforma Salesforce, com o objetivo de organizar o controle de materiais, automatizar atualizações de estoque e gerenciar solicitações por meio de processos de aprovação.

## Visão Geral

O projeto Inventory Management foi desenvolvido como um projeto prático de portfólio Salesforce, com foco na aplicação dos conhecimentos adquiridos por meio dos estudos e módulos do Trailhead em um cenário empresarial.

A solução centraliza o gerenciamento de itens e solicitações internas, utilizando automações, processos de aprovação, validações de dados e controle de acesso por perfil de usuário.

O principal objetivo é utilizar os conhecimentos que possuo atualmente sobre a plataforma Salesforce para transformar uma ideia em uma solução funcional, colocando em prática conceitos de administração, automação e gerenciamento de processos.

## Problema de Negócio

A ideia para este projeto surgiu a partir de um curso de Análise de Negócios que realizei em 2024. Durante o curso, foi apresentado um cenário de uma empresa que não possuía um gerenciamento de estoque de materiais internos e solicitações de materiais de consumo e ativos entre departamentos. 

Os processos eram bastante manuais, sem controle centralizado e com informações distribuídas entre diferentes ferramentas, como e-mail, Microsoft Teams e WhatsApp.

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
  <img width="902" height="458" alt="image" src="https://github.com/user-attachments/assets/5cec3eb6-fab8-42f3-aea6-5668ff36a5ee" />
- Tipos de registro separados para Consumíveis e Ativos.
  <img width="802" height="377" alt="image" src="https://github.com/user-attachments/assets/943d2e1d-6c13-435f-9a70-87eddd95b695" />
- Regras de validação de dados.
  <img width="808" height="570" alt="image" src="https://github.com/user-attachments/assets/a7c0ab4f-7df4-4ad0-a788-570fdf4d7465" />


### Gerenciamento de Solicitações

- Criação de solicitações internas.
  <img width="782" height="462" alt="image" src="https://github.com/user-attachments/assets/f33df627-b692-44e9-8fda-73bd4a74d8a6" />
- Associação de múltiplos itens a uma única solicitação.
  <img width="887" height="384" alt="image" src="https://github.com/user-attachments/assets/1ae01dfa-5bc6-4563-aa66-c12189c5801d" />
- Processo de aprovação baseado no valor da solicitação.
  <img width="870" height="484" alt="image" src="https://github.com/user-attachments/assets/d5ee91b9-3fb4-4ce2-aae6-1e9783e29a73" />


### Processo de Aprovação

- Envio de solicitações para aprovação.
  <img width="1326" height="371" alt="image" src="https://github.com/user-attachments/assets/a1298d2a-9116-448d-831d-3905a0beacb7" />
- Direcionamento das aprovações com base na hierarquia de gestores.
  <img width="888" height="412" alt="image" src="https://github.com/user-attachments/assets/0f8ae02d-f4be-4eb6-aa50-dae31cbddd67" />
- Fluxos de aprovação e rejeição.
  <img width="1125" height="497" alt="image" src="https://github.com/user-attachments/assets/f8f43400-e33c-44e3-8a06-c4b115dc85b9" />
- Histórico de aprovações.
  <img width="858" height="323" alt="image" src="https://github.com/user-attachments/assets/94759f44-e79d-420b-8d8b-9a3e5d4edf4c" />


### Automações de Estoque

- Baixa automática do estoque quando um item solicitado é confirmado.
  <img width="971" height="437" alt="image" src="https://github.com/user-attachments/assets/7a6d2f94-f30d-48b4-8621-0da9c94cbb42" />
- Validação da disponibilidade de estoque e bloqueio.
  <img width="877" height="480" alt="image" src="https://github.com/user-attachments/assets/6e2f8e44-dde6-4ac4-b670-a83a6ead04db" />
  

### Gerenciamento de Acessos

- Separação de responsabilidades entre Solicitantes, Tesoureiros e Aprovadores.
  <img width="1071" height="237" alt="image" src="https://github.com/user-attachments/assets/74499c96-f6b3-4daf-be65-d0acffc1cb59" />
- Configuração de Perfis e Permission Sets.
  <img width="1113" height="381" alt="image" src="https://github.com/user-attachments/assets/cf51a632-cea7-49c2-81c1-6c5c38d4f8c1" />
- Configuração de Field-Level Security (FLS).
  <img width="1087" height="477" alt="image" src="https://github.com/user-attachments/assets/e077ab85-b2ec-442d-b450-682c2ae824d1" />
- Controle de acesso a objetos e registros.
  <img width="877" height="483" alt="image" src="https://github.com/user-attachments/assets/8a4bf4d7-1309-44b6-ab64-94da9990c95b" />

### Relatórios e Dashboards

- Acompanhamento do estoque.
  <img width="1353" height="509" alt="image" src="https://github.com/user-attachments/assets/baaeea4d-3375-4793-aa49-e33658feb88f" />
- Monitoramento das solicitações.
  <img width="1346" height="512" alt="image" src="https://github.com/user-attachments/assets/242ac6a1-b520-418f-84e3-17c741eec433" />
- Visualização dos níveis de estoque.
  <img width="1350" height="508" alt="image" src="https://github.com/user-attachments/assets/f0f05244-59aa-4dcf-99ee-3c0318bd1436" />
- Indicadores operacionais.
  <img width="1353" height="548" alt="image" src="https://github.com/user-attachments/assets/d23e0d3c-89a8-4225-9b60-22c1ef21b5ad" />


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

## Melhorias Futuras

Conforme avanço nos estudos sobre a plataforma, pretendo realizar melhorias, reformulações e até mesmo desenvolver uma nova versão do projeto, buscando soluções mais eficientes, otimizadas e intuitivas, como:

- Gerenciamento de estoque por departamento.
- Controle de orçamento por departamento.
- Automação avançada do status das solicitações.
- Processos de compras externas e reposição de estoque.
- Integração com sistemas externos, como ERPs e bancos de dados.
- Análises avançadas de estoque.

## Escopo do Projeto

Este projeto tem como principal objetivo colocar em prática os conhecimentos adquiridos até o momento sobre a plataforma Salesforce. Reconheço que existem diferentes maneiras de implementar essa solução, incluindo recursos mais avançados e abordagens que poderiam otimizar sua estrutura.

A intenção é continuar evoluindo tecnicamente e, futuramente, revisitar este projeto para implementar melhorias e desenvolver novas funcionalidades.

Este repositório documenta a primeira versão (V1) da solução Inventory Management.
A versão atual tem como foco o gerenciamento de estoque, solicitações internas, processos de aprovação e automação simples de movimentações de estoque.
Funcionalidades relacionadas a controle financeiro, compras externas e integração com sistemas ERP estão fora do escopo desta versão inicial.

## Autor

_Carlos Eduardo Muniz_

_Desenvolvido como projeto pessoal de portfólio Salesforce, com o objetivo de aprofundar conhecimentos práticos em administração da plataforma, automação de processos e gerenciamento de processos de negócio._
