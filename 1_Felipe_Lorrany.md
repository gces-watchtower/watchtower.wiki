| Integrante | Matrícula | Github |
|------------|---------|------|
| Felipe Campos de Almeida  | 16/0119553 | [fepas](https://github.com/fepas) |
| Lorrany dos Santos Azevedo  | 16/0132550 | [lorryaze](https://github.com/lorryaze) |

<br>

# eMails Notifications : add color and some formating

## Definição da Issue

A issue [#815 eMails Notifications : add color and some formating](https://github.com/containrrr/watchtower/issues/815) consistia em realizar uma revisão na forma como os emails de notificação do [*Watchtower*](https://github.com/containrrr/watchtower) eram formatados. Essa issue foi aberta a partir da necessidade de um usuário que apontou uma falta de enfase nas partes importantes do texto de notificação:

<div align="center">
<img src="https://user-images.githubusercontent.com/29298312/107187141-d1031700-69e5-11eb-8f66-b7ce92016a15.png" alt="email" />
  <br />
<sub>Como pode ser visto, o texto parece muito condensado e pouco informativo. </sub>
</div>

<br>
A dificuldade na leitura dos logs vinham basicamente de:

- Ausência de distinção de cores;
- Ausência de formatação;

Na discussão da issue, um dos *maintainers* da comunidade também comentou sobre o fato:

<div align="center">
<img src="https://i.imgur.com/ZDN5Poa.png" alt="maintainer" />
  <br />
<sub>Como pode ser visto, o texto parece muito condensado e pouco informativo. </sub>
</div>

<br>

Sendo assim, ficou claro que os planos futuros na implementação dos emails se baseavam na utilização de fazer com que os emails fossem enviados em HTML ao invés de texto puro, como é atualmente. Porém, foi informado também que da forma atual que as notificações eram enviadas, seria impossível realizar essa mudança. Dessa forma, fomos investigar para descobrir o por que.

<br>

## Resultados 

O sistema de notificações se baseava em uma pasta [*notifications*](https://github.com/containrrr/watchtower/tree/main/pkg/notifications), onde estão todas os tipos de notificações do sistema: 

<div align="center">
<img src="https://i.imgur.com/CmUiyju.png" alt="notifications" />
  <br />
<sub>Pasta contendo todas as notificações do sistema. </sub>
</div>

<br>

Os arquivos relacionados as notificações por email são: [*email.go*](https://github.com/containrrr/watchtower/blob/main/pkg/notifications/email.go) e [*notifier.go*](https://github.com/containrrr/watchtower/blob/main/pkg/notifications/notifier.go).

O arquivo *notifier.go* executa as notificações toda vez em que o *watchtower* faz um novo pull, executando o método *SendNotification* de cada tipo de notificação(email, slack, msteams etc).


<div align="center">
<img src="https://i.imgur.com/731tSyh.png" alt="SendNotification" />
  <br />
<sub> </sub>
</div>

<br>

Porém, no arquivo [*email.go*](https://github.com/containrrr/watchtower/blob/main/pkg/notifications/email.go), encontramos apenas uma função vazia: 

<div align="center">
<img src="https://i.imgur.com/e85UQJQ.png" alt="SendNotification" />
  <br />
<sub> </sub>
</div>
<br>

Concluímos então, que o o responsável pelo execução das notificações é um outro software especializado em notificações dos mesmos maintainers do *Watchtower*, chamado [*Shoutrrr*](https://github.com/containrrr/shoutrrr), e por isso não conseguimos prosseguir evoluindo nessa issue. Provavelmente a forma como o *Shoutrrr* realiza os envios de email está limitada a não enviar documentos HTML no momento.



