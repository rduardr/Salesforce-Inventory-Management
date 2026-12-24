# 02. Processo de Aprovação

## Visão Geral
<img width="1105" height="487" alt="image" src="https://github.com/user-attachments/assets/e237c9bd-3122-4ea7-82cb-72383823cc2e" />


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


## 3. Direcionamento e Autorização

A submissão para aprovação foi restringida aos usuários autorizados da área de Operations, utilizando a configuração Initial Submitters do Approval Process.


## 4. Etapas do Processo

1. O solicitante cria uma Request.
2. O tesoureiro analisa as informações da solicitação.
3. Quando necessário, a solicitação é submetida para aprovação.
4. O processo direciona a solicitação ao Manager do proprietário da Request.
5. O aprovador analisa e aprova ou rejeita a solicitação.


## 5. Ações do Processo

| Situação | Ação |
|---|---|
| Aprovação | O status da Request é alterado para "Aprovado". |
| Rejeição | O status da Request é alterado para "Reprovado". |
| Envio | Uma notificação é enviada ao Manager do proprietário da Request e um processo de aprovação é criado. |

## 6. Histórico de Aprovação

O histórico de aprovação permite acompanhar as decisões realizadas durante o processo.

<img width="878" height="492" alt="image" src="https://github.com/user-attachments/assets/0e0cb562-152b-4cc5-b1c1-ec6d923fa6fe" />


## 7. Observações

Alertas de e-mail não foram configurados nesta versão por escolha de escopo.
