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

A hierarquia de funções foi utilizada para representar a estrutura organizacional dos usuários.

\<!-- Adicionar imagem da Role Hierarchy e explicar como ela influencia a visibilidade dos registros e o direcionamento das aprovações. -->

## 4. Sharing Rules

As Sharing Rules foram utilizadas para permitir que usuários autorizados, como os tesoureiros, tenham acesso a solicitações de diferentes departamentos.

\<!-- Documentar: - Nome das Sharing Rules. - Critérios de compartilhamento. - Registros compartilhados. - Usuários ou grupos beneficiados. -->

## 5. Profiles

\<!-- Documentar os Profiles utilizados, suas permissões de objeto, sistema e acesso a campos. -->

## 6. Permission Sets

O projeto utiliza Permission Sets para complementar as permissões dos usuários de acordo com suas responsabilidades.

| Permission Set           | Responsabilidade                                        |
| ------------------------ | ------------------------------------------------------- |
| Employee Access          | Permissões necessárias para os solicitantes.            |
| Approver Access          | Permissões necessárias para os aprovadores.             |
| Inventory Manager Access | Permissões necessárias para o gerenciamento do estoque. |

### Detalhamento das Permissões

Para cada Permission Set, documentar:

- Object Permissions.
- Field Permissions.
- System Permissions, quando aplicável.
- Acesso de leitura, criação, edição e exclusão.
- Outras permissões relevantes.

\<!-- Adicionar matriz comparativa das permissões dos três Permission Sets. -->

## 7. Field-Level Security (FLS)

O acesso aos campos foi configurado de acordo com as responsabilidades dos usuários.

\<!-- Documentar quais campos são somente leitura, editáveis ou ocultos para cada função. -->

## 8. Considerações de Segurança

A configuração de segurança considera que as permissões efetivas de um usuário resultam da combinação entre Profile, Permission Sets, acesso aos registros e demais mecanismos de compartilhamento.

\<!-- Adicionar decisões de segurança, testes realizados e limitações conhecidas. -->
