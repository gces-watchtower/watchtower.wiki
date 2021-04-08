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


Após implementar as refatorações solicitadas, notificamos o matenedor e estamos aguardando o retorno das correções.

<div align="center">
<img src="https://imgur.com/qLhcRoR.png" alt="maintainer" />
  <br />
</div>


[Link Para o Pull Request](https://github.com/containrrr/shoutrrr/pull/149)


## Clean Code e Solid

## Bruno

### Antes


<div align="center">
<img src="https://imgur.com/wQ3Rxpt.png" alt="publish_before" />
  <br />
</div>
<br>


### Depois
<div align="center">

<img src="https://imgur.com/vxmc92r.png" alt="publish_before" />
  <br />
</div>
<br>

* Nomes Significtivos



### Antes
<div align="center">
<img src="https://imgur.com/3gyWGpS.png" alt="publish_before" />
  <br />
</div>

<br>

### Depois
<div align="center">
<img src="https://imgur.com/om6DhnQ.png" alt="publish_before" />
  <br />
</div>
<br>

<div align="center">

<img src="https://imgur.com/EC855m9.png" alt="publish_before" />
  <br />
</div>



<br>

* Princípio de Responsabilidade Única

<br><br>


## Eugênio
### Antes
<div align="center">
<img src="https://i.imgur.com/5Qqn6Vi.png" alt="publish_before" />
  <br />
</div>

### Depois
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


* Nomes Significativos
* Princípio de Responsabilidade Única



## Conclusão
Aguardar o feedback do mantenedor para dar continuidade na issue
