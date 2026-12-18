# 03. Automações e Flows

## Visão Geral

O projeto utiliza Salesforce Flow para automatizar processos relacionados ao gerenciamento de estoque e atendimento das solicitações internas.

Esta documentação apresenta a finalidade, o funcionamento e as regras de negócio envolvidas em cada automação.

## 1. Automatic Stock Deduction

### Objetivo

Automatizar a atualização da quantidade disponível em estoque após a entrega de um item solicitado.

### Configuração

| Informação   | Descrição                                   |
| ------------ | ------------------------------------------- |
| Nome do Flow | Automatic Stock Deduction                   |
| Objeto       | Request Item                                |
| Tipo de Flow | \<!-- Preencher -->                         |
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

\<!-- Adicionar screenshot do Flow Builder e, se possível, um exemplo de execução. -->

## 2. Low Stock Alert

### Objetivo

Identificar itens consumíveis cujo estoque atingiu ou ficou abaixo da quantidade mínima definida.

### Configuração

| Informação   | Descrição                                                  |
| ------------ | ---------------------------------------------------------- |
| Nome do Flow | Low Stock Alert                                            |
| Objeto       | Item                                                       |
| Tipo de Flow | \<!-- Preencher -->                                        |
| Acionamento  | Criação ou atualização do registro, conforme configuração. |
| Objetivo     | Criar uma Task de alerta de estoque mínimo.                |

### Funcionamento

1. O Flow é acionado conforme suas condições de entrada.
2. Compara Stock Quantity com Minimum Stock.
3. Quando a quantidade disponível atinge ou fica abaixo do mínimo, cria uma Task de alerta.

### Resultado Esperado

Facilitar a identificação de materiais que necessitam de reposição, permitindo um acompanhamento preventivo do estoque.

### Imagens

\<!-- Adicionar screenshot do Flow Builder e exemplo da Task criada. -->

## 3. Considerações Técnicas

\<!-- Documentar: - Condições de entrada dos Flows. - Critérios de atualização. - Prevenção de execução repetida. - Tratamento de erros. - Limitações conhecidas. -->

## 4. Melhorias Futuras

\<!-- Adicionar possíveis melhorias nas automações. -->
