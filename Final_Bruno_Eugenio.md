| Integrante                  | Matrícula  | Github                                          |
| --------------------------- | ---------- | ----------------------------------------------- |
| Bruno Henrique Sousa Duarte | 17/0138551 | [Mexazonic](https://github.com/Mexazonic)       |
| Eugênio Sales Siqueira      | 17/0033112 | [Eugeniosales](https://github.com/Eugeniosales) |

<br>

# Add MQTT as Notification Options

## Issue 710

Apresentação da issue [Add MQTT and WebHook as notification options](https://github.com/containrrr/watchtower/issues/710) que tenta adicionar mecanismos de monitoramento no MQTT ou Webhooks como opções de notificação. Com a possibilidade de poder monitorar o status das atualizações do contêiner usando o Home Assistant. Segundo o autor da issue, no momento, isso é muito complicado de fazer.

## MQTT

<div align="center">
<img src="https://i.imgur.com/oJGxlsk.png" alt="maintainer" />
  <br />
</div>

<br>

# Progresso


# Add MQTT and WebHook as Notification Options

## Continuidade da Issue 710

Continuação da issue [Add MQTT and WebHook as notification options](https://github.com/containrrr/watchtower/issues/710) que tenta aprimorar mecanismos de monitoramento no MQTT ou Webhooks como opções de notificação. Com a possibilidade de poder monitorar o status das atualizações do contêiner usando o Home Assistant. Segundo o autor da issue, no momento, isso é muito complicado de fazer.


## Progresso

## Sprint 1

Primeiro passo foi subir as imagens para monitorar utilizando o watchtower e compreender melhor a aplicação.

<div align="center">
<img src="https://i.imgur.com/H55wZct.png" alt="maintainer" />
  <br />
</div>

<br>

## Sprint 2

Com a finalidade de compreender melhor os mecanismos de comunicação do Watchtower, criamos um canal/bot no telegram para visualizar como as informações eram transportadas para o usuário 

<div align="center">
<img src="https://i.imgur.com/7X5YeyP.png" alt="maintainer" />
  <br />
</div>
<br>


Após analisar a aplicação utilizando outras ferramentas começamos a desenvolver o serviço mqtt em nosso repositório


<br>

<div align="center">
<img src="https://imgur.com/ArgU7TA.png" alt="updateparams" />
  <br />
</div>


## Sprint 3




### Submissão do PR

Criamos um repositório para testarmos os serviços que o watchtower oferecia 

<div align="center">
<img src="https://i.imgur.com/6egqIji.png" alt="maintainer" />
  <br />
</div>

<br>


Após implementar os pacotes referentes ao MQTT e executar o shotrrr, decidimos então abrir um Pull Request para obter um primeiro contato com os mantenedores e receber um feedback da solução proposta e dar continuidade a issue 

<div align="center">
<img src="https://i.imgur.com/wouuFNm.png" alt="maintainer" />
  <br />
</div>


[Link Para o Pull Request](https://github.com/containrrr/shoutrrr/pull/149)

## Feedback

<div align="center">
<img src="https://imgur.com/IaZ4fau.png" alt="publish_before" />
  <br />
</div>
<br>

## Sprint 4

* Clean Code e c


## Send
<div align="center">

<img src="https://imgur.com/vxmc92r.png" alt="publish_before" />
  <br />
</div>
<br>


#### publish
<div align="center">
<img src="https://i.imgur.com/9yel2du.png" alt="publish_after" />
  <br />
</div>

#### GetClientConfig
<div align="center">
<img src="https://i.imgur.com/B2FzfFK.png" alt="publish_after" />
  <br />
</div>


#### MqttURL
<div align="center">
<img src="https://i.imgur.com/mPwPFEs.png" alt="publish_after" />
  <br />
</div>


## Sprint 5 e 6
### Testes

<div align="center">
<img src="https://imgur.com/jhSHjcs.png" alt="maintainer" />
  <br />
</div>
<br>

Os Testes foram desenvolvidos, contamos com 19 testes unitários referentes as funções e configurações existentes no serviço MQTT.
<br>

<div align="center">
<img src="https://imgur.com/bdNOhmg.png" alt="maintainer" />
  <br />
</div>


## Sprint Final

E após todo esse processo, ao submetermos os testes. Finalmente tivemos um feedback promissor

<div align="center">
<img src="https://imgur.com/fRt2fPK.png" alt="maintainer" />
  <br />
</div>

