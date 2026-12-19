# 03. Automações e Flows

## Visão Geral

O projeto utiliza Salesforce Flow para automatizar processos relacionados ao gerenciamento de estoque e atendimento das solicitações internas.

Esta documentação apresenta a finalidade, o funcionamento e as regras de negócio envolvidas em cada automação.

## 1. Request Item Update Stock

<img width="986" height="471" alt="image" src="https://github.com/user-attachments/assets/d9613aad-fe84-4d3f-800d-c6e623629ac0" />

### Objetivo

Automatizar a atualização da quantidade disponível em estoque após a entrega de um item solicitado.

### Configuração

| Informação   | Descrição                                   |
| ------------ | ------------------------------------------- |
| Nome do Flow | Request Item Update Stock                   |
| Objeto       | Request Item                                |
| Tipo de Flow | Record-Triggered After Save Flow                         |
| Acionamento  | Alteração do Status para Delivered.         |
| Objetivo     | Descontar do estoque a quantidade entregue. |

### Funcionamento

1. O Flow identifica a alteração do Status do Request Item para Delivered.
2. Recupera o Item relacionado à solicitação.
3. Obtém a quantidade solicitada.
4. Atualiza o Stock Quantity do Item, descontando a quantidade entregue.

### Regras de Negócio

A entrega não deve ser concluída quando a quantidade solicitada ultrapassar o estoque disponível.

Essa condição é protegida por uma Validation Rule, impedindo a entrega sem saldo suficiente.

### Resultado Esperado

A quantidade disponível do Item é atualizada automaticamente após a entrega, mantendo o controle de estoque consistente.

### Imagens
1. Item de exemplo:
<img width="906" height="378" alt="image" src="https://github.com/user-attachments/assets/cc3bf229-bcc1-48d5-81a5-44d7f4a73e01" />

2. Alterando um Request Item do material de exemplo para "Delivered":
<img width="893" height="420" alt="image" src="https://github.com/user-attachments/assets/2253c84b-8670-46e0-ae13-8b61aec281bd" />

3. Verificando a atualização de estoque:
<img width="904" height="377" alt="image" src="https://github.com/user-attachments/assets/a46caad9-d189-4a55-be54-f9cbd45a3ab4" />


## 2. Low Stock Task

<img width="856" height="460" alt="image" src="https://github.com/user-attachments/assets/f83ba94d-ca8e-4a2a-83c2-653a9bb8f991" />

### Objetivo

Identificar itens consumíveis cujo estoque atingiu ou ficou abaixo da quantidade mínima definida.

### Configuração

| Informação   | Descrição                                                  |
| ------------ | ---------------------------------------------------------- |
| Nome do Flow | Low Stock Task                                            |
| Objeto       | Item                                                       |
| Tipo de Flow | Record-Triggered After Save Flow.                                      |
| Acionamento  | Criação ou atualização do registro, conforme configuração. |
| Objetivo     | Criar uma Task de alerta de estoque mínimo.                |

### Funcionamento

1. O Flow é acionado conforme suas condições de entrada.
2. Compara Stock Quantity com Minimum Stock.
3. Quando a quantidade disponível atinge ou fica abaixo do mínimo, cria uma Task de alerta.

### Resultado Esperado

Facilitar a identificação de materiais que necessitam de reposição, permitindo um acompanhamento preventivo do estoque.

### Imagens
1. Item de exemplo:
<img width="910" height="367" alt="image" src="https://github.com/user-attachments/assets/fb2c83a7-857f-40d7-8c23-a494e405fb6f" />

2. Alterando estoque para abaixo do mínimo:
<img width="897" height="381" alt="image" src="https://github.com/user-attachments/assets/7120e2b5-4510-4be9-a142-ae14eec30d33" />

3. Verificando Task criada:
<img width="1006" height="470" alt="image" src="https://github.com/user-attachments/assets/7341154a-1f2e-4d6c-9959-1908409187a4" />


## 3. Melhorias Futuras e Considerações

### Fluxo Inativo

Vale evidenciar um fluxo que foi testado e não implementado, chamado **Update Request Status**, ao qual atualizaria automaticamente o status da Request com base nos status dos Request Itens da solicitação.

### Funcionamento do Flow Update Request Status
<img width="864" height="511" alt="image" src="https://github.com/user-attachments/assets/73ff6f39-d0b8-4599-8d97-cf79a53d1f90" />
<img width="1035" height="461" alt="image" src="https://github.com/user-attachments/assets/97cb2761-ea20-4050-acfd-d5f21e0af938" />

1. O Flow é acionado sempre que o Status de um Request Item é alterado.
2. Busca a Request relacionada ao registro que ativou o fluxo e analisa os status de todos os Request Items daquela solicitação.
3. Com base na quantidade de itens em cada status, define o Status da Request.

A lógica foi construída utilizando contagens dos Request Items de acordo com seus respectivos status.

### Por exemplo:
Quando a quantidade de Request Items com status Delivered é igual à quantidade total de itens da Request, o status da Request é definido como Delivered.

A mesma lógica é aplicada para o status Cancelled.

Havia lógia para o status Partially Fulfilled também:
<img width="769" height="507" alt="image" src="https://github.com/user-attachments/assets/92c13b62-1a76-48ad-94b8-4ad9d9a32c0e" />

Outras combinações de status também foram consideradas na lógica de contagem.

### Resultado e Limitações

O Flow foi testado, mas não apresentou o comportamento esperado em sua execução.

Apesar das tentativas de implementação e ajustes na lógica, não foi possível encontrar uma solução funcional para a automação dentro do escopo atual do projeto.

Por esse motivo, o Flow permanece inativo.

### Flow de Reprovação

Também foi identificada a possibilidade de implementar uma automação para atualizar automaticamente todos os Request Items relacionados a uma Request quando esta for recusada.

A proposta consiste em identificar a alteração do status da Request para Rejected e, a partir disso, atualizar o status de todos os seus Request Items para Rejected.

Entretanto, essa automação não chegou a ser construída ou implementada nesta versão, tanto pela falta de conhecimento técnico necessário para desenvolver o fluxo quanto pela decisão de manter o escopo do projeto controlado.
