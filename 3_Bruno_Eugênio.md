| Integrante                  | Matrícula  | Github                                          |
| --------------------------- | ---------- | ----------------------------------------------- |
| Bruno Henrique Sousa Duarte | 17/0138551 | [Mexazonic](https://github.com/Mexazonic)       |
| Eugênio Sales Siqueira      | 17/0033112 | [Eugeniosales](https://github.com/Eugeniosales) |

<br>

# Add MQTT as Notification Options

## Continuidade da Issue 710

Continuação da issue [Add MQTT and WebHook as notification options](https://github.com/containrrr/watchtower/issues/710) que tenta adicionar mecanismos de monitoramento no MQTT ou Webhooks como opções de notificação. Com a possibilidade de poder monitorar o status das atualizações do contêiner usando o Home Assistant. Segundo o autor da issue, no momento, isso é muito complicado de fazer.

## Progresso

No início da sprint, o nosso foco era iniciar a implementação do webhook customizado. No entanto, um dos mantenedores principais do repositório abriu um pull request para essa feature. Com isso, desviamos o foco para a segunda feature da issue que era a notificação via MQTT.

<div align="center">
<img src="https://i.imgur.com/oJGxlsk.png" alt="maintainer" />
  <br />
</div>

<br>


Submissão do PR pelo Piksel:

<div align="center">
<img src="https://i.imgur.com/8jvmXA8.png" alt="maintainer" />
  <br />
</div>

<br>


Após implementar os pacotes referentes ao MQTT e executar o shotrrr, decidimos então abrir um Pull Request para obter um primeiro contato com os mantenedores e receber um feedback da solução proposta e dar continuidade a issue 

<div align="center">
<img src="https://i.imgur.com/wouuFNm.png" alt="maintainer" />
  <br />
</div>


[Link Para o Pull Request](https://github.com/containrrr/shoutrrr/pull/149)


## Conclusão
Nessa Sprint, submetemos um PR com uma primeira versão da implementação de notificações do shoutrr via MQTT. Com isso, conseguimos obter alguns feedbacks para dar continuidade a issue. Por fim, como próximos passos para conclusão dessa issue restam:

1) Implementar TLS
2) Refatoração do PR (Obs do Piksel)
3) Testes
4) Documentação
