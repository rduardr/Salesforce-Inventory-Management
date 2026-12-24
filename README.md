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

### 1. Gerenciamento de Itens

- Cadastro e gerenciamento de itens.
- Tipos de registro separados para Consumíveis e Ativos.
- Layouts de página específicos para cada tipo de registro.
- Regras de validação de dados.

### 2. Gerenciamento de Solicitações

- Criação de solicitações internas.
- Associação de múltiplos itens a uma única solicitação.
- Acompanhamento das solicitações.
- Processo de aprovação baseado no valor da solicitação.

### 3. Processo de Aprovação

- Envio de solicitações para aprovação.
- Direcionamento das aprovações com base na hierarquia de gestores.
- Fluxos de aprovação e rejeição.
- Histórico de aprovações.

### 4. Automações de Estoque

- Baixa automática do estoque quando um item solicitado é confirmado/entregue.
- Validação da disponibilidade de estoque.
- Bloqueio da entrega quando a quantidade solicitada ultrapassa o estoque disponível.
- Alertas de estoque mínimo para materiais de consumo.

### 5. Gerenciamento de Acessos

- Separação de responsabilidades entre Solicitantes, Tesoureiros e Aprovadores.
- Configuração de Perfis e Permission Sets.
- Configuração de Field-Level Security (FLS).
- Controle de acesso a objetos e registros.

### 6. Relatórios e Dashboards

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

Para mais detalhes sobre os objetos, campos e relacionamentos, consulte a [documentação do modelo de dados](docs/01-modelo-de-dados.md).

## Documentação Técnica

O projeto também possui documentação técnica detalhando as configurações e decisões de implementação realizadas na plataforma Salesforce.

| Documentação | Conteúdo |
|---|---|
| [Modelo de Dados](docs/01-modelo-de-dados.md) | Objetos, campos, Record Types e relacionamentos. |
| [Processo de Aprovação](docs/02-processo-de-aprovacao.md) | Critérios, direcionamento, participantes e etapas de aprovação. |
| [Automações e Flows](docs/03-automacoes-flows.md) | Lógica e funcionamento das automações desenvolvidas. |
| [Segurança e Permissões](docs/04-seguranca-e-permissoes.md) | OWD, Role Hierarchy, Sharing Rules, Profiles e Permission Sets. |
| [Validações e Duplicidade](docs/05-validacoes-e-duplicidade.md) | Validation Rules, Matching Rules e Duplicate Rules. |
| [Relatórios e Dashboards](docs/06-relatorios-e-dashboards.md) | Relatórios, indicadores e visualizações desenvolvidas. |

## Recursos e Tecnologias Salesforce

- Objetos Personalizados (Custom Objects).
- Campos e Relacionamentos Personalizados.
- Tipos de Registro (Record Types).
- Layouts de Página (Page Layouts).
- Regras de Validação (Validation Rules).
- Gerenciamento de Duplicidade (Duplicate Management).
- Salesforce Flow.
- Processos de Aprovação (Approval Processes).
- Perfis (Profiles).
- Permission Sets.
- Field-Level Security (FLS).
- Organization-Wide Defaults (OWD).
- Role Hierarchy e Sharing Rules.
- Relatórios e Dashboards.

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

A versão atual tem como foco o gerenciamento de estoque, solicitações internas, processos de aprovação e automação de movimentações de estoque.

Funcionalidades relacionadas a controle financeiro, compras externas e integração com sistemas ERP estão fora do escopo desta versão inicial.

## Fluxo do processo

Abaixo segue uma instrução simples para exemplificar o comportamento padrão do sistema:

1. O usuário solicitante acessa o objeto Request para criar uma nova solicitação.
2. Preenche os campos necessários da Request e adiciona os Request Items, informando os dados de acordo com a demanda.
3. Os itens disponíveis para seleção são previamente cadastrados pelo responsável pelo gerenciamento do estoque.
4. O tesoureiro acessa a Request criada e realiza a conferência dos itens solicitados.
5. O tesoureiro calcula os valores dos itens e preenche o campo Cost de cada Request Item.
6. Solicitações cujo valor total ultrapassa o limite definido pela área de negócio (R$ 3.000,00) são encaminhadas para aprovação do gerente do setor.
7. Quando necessária, a aprovação é recebida pelo gerente responsável, que analisa a solicitação e decide por sua aprovação ou recusa.
8. Após a aprovação, quando aplicável, o tesoureiro fica responsável pela entrega física dos itens ao setor solicitante. Em seguida, atualiza o status de cada Request Item para Delivered, acionando automaticamente o Flow responsável pelo desconto da quantidade correspondente no estoque.
9. O tesoureiro acompanha e atualiza os status individuais dos itens e, após o atendimento da solicitação, atualiza também o status da Request, conforme a situação final do atendimento.


# Considerações e Limitações Conhecidas

# Solicitação de Assets

Uma das limitações identificadas está relacionada à solicitação de múltiplos Assets em uma mesma Request.

Existe um cenário em que ativos do mesmo modelo podem ser solicitados diversas vezes, seja em uma mesma solicitação ou em solicitações diferentes. Por exemplo, notebooks de um mesmo modelo e fabricante podem ser requisitados para diferentes usuários.

Nesses casos, embora o Item Name seja o mesmo, cada ativo possui um Serial Number próprio. A estrutura atual torna a identificação e a seleção desses registros pouco intuitivas, dificultando a criação e o acompanhamento das solicitações.

# Consistência dos Status

Outra limitação identificada está relacionada à atualização do status da Request.

Atualmente, não existe uma validação que garanta a consistência entre o status geral da solicitação e os status individuais dos Request Items relacionados.

Dessa forma, é possível alterar o status de uma Request para Delivered, Partially Fulfilled ou Cancelled sem que todos os itens estejam em situações compatíveis com o status definido. Isso permite, por exemplo, que uma solicitação seja marcada como concluída mesmo contendo itens ainda pendentes.


## Escopo e Melhorias Futuras

Além dos pontos mencionados, outras oportunidades de melhoria foram identificadas durante o desenvolvimento e os testes.

Esses ajustes não foram implementados nesta versão, pois a decisão foi priorizar a conclusão e a entrega das funcionalidades inicialmente definidas, evitando a expansão contínua do escopo do projeto.

O objetivo foi consolidar uma primeira versão funcional, documentando as limitações conhecidas e mantendo as melhorias identificadas como possibilidades de evolução futura.

Essa abordagem permite encerrar a versão atual com um escopo definido, sem deixar de reconhecer os pontos que podem ser aprimorados em versões posteriores.


## Autor

**Carlos Eduardo Muniz**

_Desenvolvido como projeto pessoal de portfólio Salesforce, com o objetivo de aprofundar conhecimentos práticos em administração da plataforma, automação de processos e gerenciamento de processos de negócio._
