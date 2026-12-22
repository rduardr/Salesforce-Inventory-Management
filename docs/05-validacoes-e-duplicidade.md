# 05. Validações e Gerenciamento de Duplicidade

## Visão Geral

O projeto utiliza Validation Rules, Matching Rules e Duplicate Rules para proteger a integridade dos dados e impedir operações inconsistentes no gerenciamento de estoque e solicitações.

## 1. Validation Rules

As regras de validação foram utilizadas para impedir o preenchimento de informações inválidas e proteger as regras de negócio.

### Objeto Item

| Regra                   | Objetivo             | Fórmula                     |
| ----------------------- | -------------------- | --------------------------- |
| Assigned_user | Impedir que o campo de Assigned User fique vazio ao colocar o status Assigned em um item | AND( ISPICKVAL( Asset_Status__c , "Assigned"), ISBLANK( Assigned_User__c ) ) |
| Date_required_if_Assigned | Tornar obrigatório o registro da data de atribuição ao atribuir um item a um usuário | AND(ISPICKVAL( Asset_Status__c , "Assigned"), ISBLANK( Assigned_Date__c )) |
| Minimum_stock_cannot_be_negative | Impedir número negativo no campo de estoque mínimo | Minimum_Stock__c < 0 |
| Stock_quantity_cannot_be_negative | Impedir número negativo no campo de quantidade em estoque | Stock_Quantity__c < 0 |

### Objeto Request

| Regra                   | Objetivo             | Fórmula                     |
| ----------------------- | -------------------- | --------------------------- |
| Total_Amount_required | Impedir que uma Request tenha o status de "Entregue" com o campo de custo total zerado | AND(ISPICKVAL( Status__c , "Fulfilled"), Total_Amount__c <= 0) |

### Objeto Request Item

| Regra                   | Objetivo             | Fórmula                     |
| ----------------------- | -------------------- | --------------------------- |
| Check_stock_before_delivery | Verificar se o item tem quantidade suficiente para atender a demanda | AND(ISPICKVAL(Status__c, "Delivered"),Item__r.Stock_Quantity__c < Quantity__c) |
| Cost_required | Impedir que um item seja dado como entregue sem ter registrado seu custo | AND( ISPICKVAL( Status__c , "Delivered") , Cost__c <= 0) |
| Quantity_check | Impedir a quantidade negativa ou igual a zero em um item da solicitação  | Quantity__c <= 0 |
| Unique_record_Asset | Impedir o registo de grandes quantidades de um mesmo imobilizado; como Asset possuém n° de série, são itens únicos que precisam ser criados diferentes registros | AND( Item__r.RecordType.Name = "Asset" , Quantity__c >= 2) |

## 2. Matching Rules*

As Matching Rules foram utilizadas para definir os critérios de comparação entre registros e identificar possíveis duplicidades.

### Configuração

<img width="957" height="252" alt="image" src="https://github.com/user-attachments/assets/d59e1a52-800e-41fc-8c7a-f67de892b721" />


## 3. Duplicate Rules*

As Duplicate Rules foram configuradas para aplicar as regras de prevenção de duplicidade.

### Regras de Negócio

A prevenção de duplicidade considera as diferenças entre materiais consumíveis e ativos imobilizados.

**Consumables**

Evitar cadastros duplicados de materiais consumíveis, utilizando os critérios de comparação definidos na Matching Rule.

**Assets**

Permitir ativos do mesmo modelo, desde que possuam números de série diferentes.

Essa diferenciação considera a natureza dos registros e evita impedir o cadastro de ativos distintos que compartilham o mesmo modelo.

### Configuração

<img width="963" height="371" alt="image" src="https://github.com/user-attachments/assets/53bd8332-6949-463d-bfe4-76e32d90e065" />


## 4. Considerações Técnicas

A Matching Rule e Duplicate Rule foram destivadas por conta de conflito no funcionamento do sistema. No início, pensei que não deveria ser possível duplicar a descrição de Itens no sistema, mas isso foi descontinuado por conta da limitação em ter vários ativos de mesmo nome mas números de série diferentes.

Para materiais do tipo Consumível, a regra segue inativa para evitar conflitos nos testes. A mesma pode ser ativada ou adaptada no futuro.
