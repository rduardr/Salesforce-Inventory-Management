# 02. Processo de Aprovação

## Visão Geral

O processo de aprovação foi implementado no objeto Request, utilizando a funcionalidade nativa Approval Process do Salesforce.

Seu objetivo é garantir que determinadas solicitações internas sejam analisadas e autorizadas antes de prosseguirem para o atendimento.

## 1. Participantes

O processo envolve três participantes:

| Participante | Responsabilidade |
|---|---|
| Solicitante | Cria a Request e adiciona os materiais desejados. |
| Tesoureiro | Analisa as solicitações e as encaminha para aprovação quando necessário. |
| Aprovador | Avalia e aprova ou rejeita as solicitações encaminhadas. |

## 2. Critérios de Envio para Aprovação

Uma Request poderá ser encaminhada ao processo de aprovação quando seu valor total for igual ou superior a R$ 3.000,00.

O direcionamento é realizado para o Manager do proprietário da Request.

<!-- Adicionar os critérios de entrada configurados no Approval Process. -->

## 3. Direcionamento e Autorização

A submissão para aprovação foi restringida aos usuários autorizados da área de Operations, utilizando a configuração Initial Submitters do Approval Process.

<!-- Documentar configurações adicionais de direcionamento, aprovadores e hierarquia. -->

## 4. Etapas do Processo

1. O solicitante cria uma Request.
2. O tesoureiro analisa as informações da solicitação.
3. Quando necessário, a solicitação é submetida para aprovação.
4. O processo direciona a solicitação ao Manager do proprietário da Request.
5. O aprovador analisa e aprova ou rejeita a solicitação.

<!-- Ajustar a sequência caso o processo configurado tenha etapas adicionais. -->

## 5. Ações do Processo

| Situação | Ação |
|---|---|
| Aprovação | <!-- Descrever atualizações de campos e ações. --> |
| Rejeição | <!-- Descrever atualizações de campos e ações. --> |
| Envio | <!-- Descrever ações executadas na submissão. --> |

## 6. Histórico de Aprovação

O histórico de aprovação permite acompanhar as decisões realizadas durante o processo.

<!-- Adicionar imagem e descrever informações disponíveis no Approval History. -->

## 7. Observações

Alertas de e-mail não foram configurados nesta versão por escolha de escopo.

<!-- Adicionar limitações conhecidas e possíveis melhorias futuras. -->
