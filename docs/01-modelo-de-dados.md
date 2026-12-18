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

| Campo | Descrição |
|---|---|
| Stock Quantity | Quantidade atual disponível em estoque. |
| Minimum Stock | Quantidade mínima definida para o item. |

### Record Type: Asset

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

### Regras de validação

<!-- Adicionar nome, fórmula e finalidade de cada Validation Rule. -->

## 2. Objeto Request

Representa as solicitações internas realizadas pelos colaboradores. Centraliza as informações gerais da requisição, permitindo acompanhar seu andamento, processo de aprovação e atendimento.

### Campos relevantes

| Campo | Descrição |
|---|---|
| Department | Departamento responsável pela solicitação, como Finanças, TI, Recursos Humanos ou Operações. |
| Request Type | Identifica se a solicitação é predominantemente de materiais consumíveis ou ativos. |
| Status | Indica a situação atual da solicitação, como Enviado, Aprovado, Rejeitado ou Concluído. |
| Justification | Justificativa apresentada pelo solicitante. |
| Total Amount | Valor total da solicitação, calculado a partir dos valores dos Request Items relacionados. |

### Regras de validação

<!-- Adicionar nome, fórmula e finalidade de cada Validation Rule. -->

## 3. Objeto Request Item

Representa cada item individual incluído em uma solicitação. Permite que uma mesma Request contenha diferentes materiais, com quantidades e status de atendimento independentes.

### Campos relevantes

| Campo | Descrição |
|---|---|
| Request | Relacionamento Master-Detail com Request. |
| Item | Relacionamento Lookup com Item. |
| Quantity | Quantidade solicitada. |
| Status | Situação individual do item, como Pending, Approved, Stock Pending, Delivered ou Cancelled. |
| Notes | Observações adicionais preenchidas pelo solicitante. |
| Cost | Valor associado ao item, preenchido pelo responsável pelo atendimento. |
| Internal Comment | Comentário interno preenchido pelo responsável pelo atendimento, quando necessário. |

### Regras de validação

<!-- Adicionar nome, fórmula e finalidade de cada Validation Rule. -->

## 4. Relacionamentos

| Objeto de origem | Objeto relacionado | Tipo de relacionamento |
|---|---|---|
| Request Item | Request | Master-Detail |
| Request Item | Item | Lookup |

### Justificativas dos relacionamentos

**Request Item → Request**

<!-- Explicar a escolha do relacionamento Master-Detail e suas implicações. -->

**Request Item → Item**

<!-- Explicar a escolha do relacionamento Lookup e suas implicações. -->

## 5. Observações de Modelagem

<!-- Adicionar decisões de modelagem, campos adicionais relevantes e limitações conhecidas. -->
