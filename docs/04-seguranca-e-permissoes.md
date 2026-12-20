# 04. Segurança e Permissões

## Visão Geral

O controle de acesso do Inventory Management foi estruturado utilizando diferentes recursos nativos do Salesforce, buscando separar as responsabilidades dos usuários e proteger as informações de estoque e solicitações.

A configuração considera acesso aos objetos, campos e registros, além das permissões necessárias para cada função.

## 1. Organização de Usuários

O projeto considera três principais funções:

| Função      | Responsabilidade                                                                            |
| ----------- | ------------------------------------------------------------------------------------------- |
| Solicitante | Criar e acompanhar solicitações internas.                                                   |
| Tesoureiro  | Gerenciar o atendimento das solicitações e informações de estoque conforme suas permissões. |
| Aprovador   | Analisar e decidir sobre solicitações encaminhadas para aprovação.                          |

## 2. Organization-Wide Defaults (OWD)

As configurações de compartilhamento padrão foram definidas da seguinte forma:

| Objeto       | Configuração         | Finalidade                                                                                            |
| ------------ | -------------------- | ----------------------------------------------------------------------------------------------------- |
| Item         | Public Read Only     | Permitir leitura dos registros de estoque, restringindo alterações conforme as permissões concedidas. |
| Request      | Private              | Restringir a visibilidade das solicitações aos usuários autorizados.                                  |
| Request Item | Controlled by Parent | Herdar o acesso da Request relacionada.                                                               |

## 3. Role Hierarchy

Uma hierarquia de funções personalizada foi utilizada para representar a estrutura organizacional dos usuários.
<img width="780" height="488" alt="image" src="https://github.com/user-attachments/assets/ac6eeee7-fcd1-45c0-b74a-4c3587869fc9" />

A estrutura contempla diretores, gerentes, supervisores e usuários de cada departamento, permitindo organizar a hierarquia de acesso aos registros de acordo com as responsabilidades de cada função.


## 4. Sharing Rules

As Sharing Rules foram utilizadas para permitir que usuários autorizados, como os tesoureiros, tenham acesso a solicitações de diferentes departamentos para poder atender a demanda.
<img width="1104" height="449" alt="image" src="https://github.com/user-attachments/assets/2649f00f-2c5e-4ee6-9e28-27e4fc405768" />


## 5. Profiles

Os Profiles foram utilizados para definir as permissões básicas de acesso dos usuários ao sistema, considerando as responsabilidades de cada função. Os três perfis criados: Standard Manager User, Standard Platform User e Standard Platform Manager User; foram clonados de perfis já existentes da organização prática.


## 6. Permission Sets

O projeto utiliza Permission Sets para complementar as permissões dos usuários de acordo com suas responsabilidades. Foram configurados tanto as Permissões de Objeto quanto às Permissões de Campo para todos os Permissions Sets criado abaixo:

| Permission Set           | Responsabilidade                                        |
| ------------------------ | ------------------------------------------------------- |
| Standard Access - Request          | Conceder aos solicitantes as permissões necessárias para utilizar o sistema e registrar solicitações internas.            |
| Approver Access - Request          | Conceder aos aprovadores as permissões necessárias para consultar e analisar solicitações encaminhadas para aprovação, permitindo a execução das ações relacionadas ao processo de aprovação.    |
| Inventory Manager Access | Conceder aos responsáveis pelo gerenciamento do estoque as permissões necessárias para administrar os itens cadastrados e acompanhar o atendimento das solicitações internas. |

### Matriz de Permissões

A tabela abaixo apresenta uma relação de acesso entre os três Permission Sets utilizados no projeto.

| Permissão | Standard Access | Approver Access | Inventory Manager Access |
|---|---|---|---|
| Item - Read | X | X | X |
| Item - Create |  |  | X |
| Item - Edit |  |  | X |
| Item - Delete |  |  | X |
| Request - Read | X | X | X |
| Request - Create | X |  |  |
| Request - Edit | X | X | X |
| Request - Delete |  |  | X |
| Request Item - Read | X | X | X |
| Request Item - Create | X |  | X |
| Request Item - Edit | X |  | X |
| Request Item - Delete |  |  | X |


## 7. Field-Level Security (FLS)

O acesso aos campos foi configurado de acordo com as responsabilidades dos usuários.

<img width="1113" height="499" alt="image" src="https://github.com/user-attachments/assets/bbe4def3-8c90-4022-8d57-8152daa10373" />

Como exemplo, os campos `Cost`, do objeto Request Item, e `Total Amount`, do objeto Request, tiveram seu acesso restringido para determinados usuários, com o objetivo de limitar a visualização de informações monetárias relacionadas às solicitações.
