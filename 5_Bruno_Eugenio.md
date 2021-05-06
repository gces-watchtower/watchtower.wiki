| Integrante                  | Matrícula  | Github                                          |
| --------------------------- | ---------- | ----------------------------------------------- |
| Bruno Henrique Sousa Duarte | 17/0138551 | [Mexazonic](https://github.com/Mexazonic)       |
| Eugênio Sales Siqueira      | 17/0033112 | [Eugeniosales](https://github.com/Eugeniosales) |

<br>

# Add MQTT as Notification Options

## Issue 710

Continuação da issue [Add MQTT and WebHook as notification options](https://github.com/containrrr/watchtower/issues/710) que tenta adicionar mecanismos de monitoramento no MQTT ou Webhooks como opções de notificação. Com a possibilidade de poder monitorar o status das atualizações do contêiner usando o Home Assistant. Segundo o autor da issue, no momento, isso é muito complicado de fazer.

## Progresso

<div align="center">
<img src="https://i.imgur.com/oJGxlsk.png" alt="maintainer" />
  <br />
</div>

<br>


Após implementar as refatorações solicitadas, notificamos o matenedor e aguardamos o retorno das correções.

<div align="center">
<img src="https://imgur.com/qLhcRoR.png" alt="maintainer" />
  <br />
</div>
<br>

[Link Para o Pull Request](https://github.com/containrrr/shoutrrr/pull/149)



Houve uma demora por parte dos mantenedores em fornecer um feedback do que foi entregue. Após um período considerável de tempo, foi requisitado testes para o serviço no PR proposto

<div align="center">
<img src="https://imgur.com/jhSHjcs.png" alt="maintainer" />
  <br />
</div>
<br>

Foi necessário um período de aprendizagem para entender como efetuar os testes em Go e sua manutenção. Os Testes estão em desenvolvimento, atualmente contamos com 19 testes unitários referentes as funções e configurações existentes no serviço MQTT.
<br>

<div align="center">
<img src="https://imgur.com/bdNOhmg.png" alt="maintainer" />
  <br />
</div>

## Conclusão
Por fim, como próximos passos para conclusão dessa issue restam:
* Cobrir o maior número de testes do serviço
* Submeter os testes para os mantenedores


