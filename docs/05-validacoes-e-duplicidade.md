# 05. Validações e Gerenciamento de Duplicidade

## Visão Geral

O projeto utiliza Validation Rules, Matching Rules e Duplicate Rules para proteger a integridade dos dados e impedir operações inconsistentes no gerenciamento de estoque e solicitações.

## 1. Validation Rules

As regras de validação foram utilizadas para impedir o preenchimento de informações inválidas e proteger as regras de negócio.

### Objeto Item

| Regra                   | Objetivo             | Fórmula                     |
| ----------------------- | -------------------- | --------------------------- |
| \<!-- Nome da regra --> | \<!-- Finalidade --> | \<!-- Adicionar fórmula --> |
| \<!-- Nome da regra --> | \<!-- Finalidade --> | \<!-- Adicionar fórmula --> |

### Objeto Request

| Regra                   | Objetivo             | Fórmula                     |
| ----------------------- | -------------------- | --------------------------- |
| \<!-- Nome da regra --> | \<!-- Finalidade --> | \<!-- Adicionar fórmula --> |

### Objeto Request Item

| Regra                   | Objetivo             | Fórmula                     |
| ----------------------- | -------------------- | --------------------------- |
| \<!-- Nome da regra --> | \<!-- Finalidade --> | \<!-- Adicionar fórmula --> |
| \<!-- Nome da regra --> | \<!-- Finalidade --> | \<!-- Adicionar fórmula --> |

## 2. Matching Rules

As Matching Rules foram utilizadas para definir os critérios de comparação entre registros e identificar possíveis duplicidades.

### Configuração

\<!-- Documentar: - Nome da Matching Rule. - Objeto relacionado. - Campos utilizados na comparação. - Critérios de correspondência. -->

## 3. Duplicate Rules

As Duplicate Rules foram configuradas para aplicar as regras de prevenção de duplicidade.

### Regras de Negócio

A prevenção de duplicidade considera as diferenças entre materiais consumíveis e ativos imobilizados.

**Consumables**

Evitar cadastros duplicados de materiais consumíveis, utilizando os critérios de comparação definidos na Matching Rule.

**Assets**

Permitir ativos do mesmo modelo, desde que possuam números de série diferentes.

Essa diferenciação considera a natureza dos registros e evita impedir o cadastro de ativos distintos que compartilham o mesmo modelo.

### Configuração

\<!-- Documentar: - Nome da Duplicate Rule. - Matching Rule associada. - Ação configurada ao encontrar duplicidade. - Comportamento para criação e edição. -->

## 4. Considerações Técnicas

\<!-- Adicionar limitações, decisões de implementação e possíveis melhorias. -->
