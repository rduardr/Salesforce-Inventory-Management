# 01. Modelo de Dados

## Visão Geral

A solução Inventory Management utiliza três objetos personalizados para estruturar o gerenciamento de estoque e as solicitações internas:

- Item
- Request
- Request Item

O modelo separa os registros dos materiais disponíveis no estoque das solicitações realizadas pelos colaboradores.

## 1. Objeto Item

Responsável pelo cadastro e gerenciamento dos materiais disponíveis no estoque.

O objeto possui dois Record Types: **Consumable** e **Asset**, cada um com seu próprio Page Layout e campos específicos.

### Record Type: Consumable

<img width="893" height="369" alt="image" src="https://github.com/user-attachments/assets/789a203a-9aa1-412e-a997-1f4d4bc20dbb" />


| Campo | Descrição |
|---|---|
| Stock Quantity | Quantidade atual disponível em estoque. |
| Minimum Stock | Quantidade mínima definida para o item. |

### Record Type: Asset

<img width="901" height="451" alt="image" src="https://github.com/user-attachments/assets/75226278-87f0-482f-b208-cdd431f78530" />


| Campo | Descrição |
|---|---|
| Serial Number | Código identificador do ativo imobilizado. |
| Asset Status | Situação atual do ativo, como Available, Assigned ou Inactive. |
| Assigned User | Usuário que está atualmente em posse do ativo. |

### Campos compartilhados

| Campo | Descrição |
|---|---|
| Record Type | Identifica se o registro representa um Consumable ou Asset. |
| Category | Categoria do material, como Hardware, Móveis ou Material de Escritório. |
| Storage Location | Local de armazenamento do item, quando aplicável. |


## 2. Objeto Request

<img width="869" height="484" alt="image" src="https://github.com/user-attachments/assets/5bce4df1-8710-4b61-a0a2-a5e909a1671d" />

Representa as solicitações internas realizadas pelos colaboradores. Centraliza as informações gerais da requisição, permitindo acompanhar seu andamento, processo de aprovação e atendimento.

### Campos relevantes

| Campo | Descrição |
|---|---|
| Department | Departamento responsável pela solicitação, como Finanças, TI, Recursos Humanos ou Operações. |
| Request Type | Identifica se a solicitação é predominantemente de materiais consumíveis ou ativos. |
| Status | Indica a situação atual da solicitação, como Enviado, Aprovado, Rejeitado ou Concluído. |
| Justification | Justificativa apresentada pelo solicitante. |
| Total Amount | Valor total da solicitação, calculado a partir dos valores dos Request Items relacionados. |


## 3. Objeto Request Item

<img width="894" height="431" alt="image" src="https://github.com/user-attachments/assets/c999c2c8-5e9f-4373-a9ce-6e17aa9563af" />

Representa cada item individual incluído em uma solicitação. Permite que uma mesma Request contenha diferentes materiais, com quantidades e status de atendimento independentes.

### Campos relevantes

| Campo | Descrição |
|---|---|
| Request | Relacionamento Master-Detail com Request. |
| Item | Relacionamento Lookup com Item. |
| Quantity | Quantidade solicitada. |
| Status | Situação individual do item, como Pendente, Aprovado, Estoque pendente, Entregue ou Cancelado. |
| Notes | Observações adicionais preenchidas pelo solicitante. |
| Cost | Valor associado ao item, preenchido pelo responsável pelo atendimento. |
| Internal Comment | Comentário interno preenchido pelo responsável pelo atendimento, quando necessário. |


## 4. Relacionamentos

| Objeto de origem | Objeto relacionado | Tipo de relacionamento |
|---|---|---|
| Request Item | Request | Master-Detail |
| Request Item | Item | Lookup |
