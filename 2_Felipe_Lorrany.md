| Integrante                 | Matrícula  | Github                                  |
| -------------------------- | ---------- | --------------------------------------- |
| Felipe Campos de Almeida   | 16/0119553 | [fepas](https://github.com/fepas)       |
| Lorrany dos Santos Azevedo | 16/0132550 | [lorryaze](https://github.com/lorryaze) |

<br>

# eMails Notifications : add color and some formating

## Continuação

Após a sprint passada, continuamos tentando resolver a [#815 eMails Notifications : add color and some formating](https://github.com/containrrr/watchtower/issues/815), que consistia em realizar uma revisão na forma como os emails de notificação do [_Watchtower_](https://github.com/containrrr/watchtower) eram formatados. Decidimos entender um pouco mais sobre a issue perguntando para um dos _maintainers_ da comunidade sobre as nossas suspeitas em relação ao problema ser relacionado ao _shoutrrr_.

<div align="center">
<img src="https://i.imgur.com/wWIYaOm.png" alt="issue" />
  <br />
<sub>Nosso diálogo com o mantenedor. </sub>
</div>

A resposta nos fez perceber que, sim, os emails de notificação funcionam baseados no shoutrrr. Mas que não existiam limitações relacionadas ao formato HTML, mas que faltava um template no watchtower para enviar emails nesse formato. Após isso, tivemos alguns imprevistos.

## Container Watchtower

Ao executar o container do Watchtower, utilizando como base, a imagem buildada a partir dos arquivos locais da nossa branch, encontramos um comportamento indesejado. O Watchtower, além de atualizar as imagens dos outros containers, também atualizava a própria imagem, buscando a mais atual no _registry_ do dockerhub, sobrescrevendo a imagem gerada pelos arquivos locais. Neste momento, buscamos ajuda do nosso mentor [@victorcmoura](https://github.com/victorcmoura).

Com algumas instruções do nosso mentor, e com base no TCC previamente desenvolvido pelo mesmo, conseguimos desenvolver um docker-compose que facilitava a utilização do container do Watchtower, e do container de testes.

<div align="center">
<img src="https://i.imgur.com/BkbhoLX.png" alt="issue" />
  <br />
<sub>Docker-compose utilizado no TCC do Victor Moura. </sub>
</div>

<br>

A nossa adaptação adicionou nosso container de testes, além de utilizar as labels para fazer com que apenas o container sdi fosse monitorado pelo Watchtower.

<div align="center">
<img src="https://i.imgur.com/yKsYuHu.png" alt="issue" />
  <br />
<sub>Nossa adaptação do docker-compose. </sub>
</div>

## Replanejamento da Sprint

Por conta da dificuldade em entendermos a primeira issue que haviamos pego, resolvemos escolher outra issue que acreditamos que seria mais fácil por ser apenas no repositório do watchtower, já que o processo de enteder o código de dois projetos diferentes (shoutrrr/watchtower), assim para essa sprint decidimos que iremos resolver a issue de label (https://github.com/containrrr/watchtower/issues/842). 