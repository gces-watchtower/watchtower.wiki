| Integrante                  | Matrícula  | Github                                          |
| --------------------------- | ---------- | ----------------------------------------------- |
| Bruno Henrique Sousa Duarte | 17/0138551 | [Mexazonic](https://github.com/Mexazonic)       |
| Eugênio Sales Siqueira      | 17/0033112 | [Eugeniosales](https://github.com/Eugeniosales) |

<br>

# Add MQTT and WebHook as Notification Options

## Continuidade da Issue 710

Continuação da issue [Add MQTT and WebHook as notification options](https://github.com/containrrr/watchtower/issues/710) que tenta aprimorar mecanismos de monitoramento no MQTT ou Webhooks como opções de notificação. Com a possibilidade de poder monitorar o status das atualizações do contêiner usando o Home Assistant. Segundo o autor da issue, no momento, isso é muito complicado de fazer.

## Progresso

Como base de testes para podermos avaliar o monitoromento do watchtower, criou-se uma imagem dockerizada e disponível no dockerhub para efetuar as análises.

<div align="center">
<img src="https://i.imgur.com/H55wZct.png" alt="maintainer" />
  <br />
</div>

<br>

Com a finalidade de compreender melhor os mecanismos de comunicação do Watchtower, criamos um canal/bot no telegram para visualizar como as informações eram transportadas para o usuário 

<div align="center">
<img src="https://i.imgur.com/7X5YeyP.png" alt="maintainer" />
  <br />
</div>


No docker-compose, há dois serviços disponíveis, a imagem do dockerhub e o watchtower. O watchtower monitora se há atualizações a cada 30 segundos e caso haja, seremos notificados no canal do Telegram. 

<div align="center">
<img src="https://imgur.com/s99qJI4.png" alt="updateparams" />
  <br />
</div>

Além do teste com o watchtower, está em progresso um cliente para testar as modificações que foram feitas no shoutrrr localmente

<div align="center">
<img src="https://imgur.com/ArgU7TA.png" alt="updateparams" />
  <br />
</div>


## Conclusão
Nessa Sprint, buscamos fazer um setup para melhor compreender os mecanismos de comunicação no ***shoutrrr*** através do telegram. A partir disso seguiremos tentando implementar o webhook utilizando o canal de notificação no Telegram como base. 

