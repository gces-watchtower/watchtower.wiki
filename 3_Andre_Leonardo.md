| Integrante                          | Matrícula  | Github                                        |
| ----------------------------------- | ---------- | --------------------------------------------- |
| Leonardo dos Santos Silva Barreiros | 15/0135521 | [leossb36](https://github.com/leossb36)       |

<br>

# Excesso de aliases recriando container

## Branch de desenvolvimento

[network-aliase](https://github.com/gces-watchtower/watchtower/tree/network-aliase)

## Definição da Issue

A issue [#521 too many network aliases when recreating the container](https://github.com/containrrr/watchtower/issues/521) faz o apontamento para o excesso de network aliases que são mantidos pelo docker service no momento de recriação dos containers. Este problema é particularmente indesejado devido a inutilidade destes aliases e ao acumulo de informação sem funcionalidade.

<div align="center">
<img src="https://i.imgur.com/ej1coWx.png" alt="print" />
<img src="https://i.imgur.com/GRRONWG.png" alt="print" />
</div>

## Conclusão

<p align="justify"> Decidimos definir uma network fixo através do arquivo do docker-compose do repositório do watchtower e portanto apontando sempre pra esta mesma network, evitando a repetição de varias flags, apontando apenas para a que é fixa e também a do container.

<p align="justify"> Os links permitem definir apelidos extras pelos quais um serviço pode ser acessado de outro serviço. Eles não são necessários para permitir que os serviços se comuniquem - por padrão, qualquer serviço pode alcançar qualquer outro serviço com o nome desse serviço.

<p align="justify"> No fim das contas apesar da definição do network, o problema é solucionado de forma mais simples que imaginado, bastando apenas o usuário recriar o container que isso será filtrado, no caso estes networks são acumulos de ID's do mesmo container no passado.

<p align="justify"> Embora a issue permaneça aberta ainda no watchtower ouve a descrição de um mantenedor explicando este comportamento.

<div align="center">
<img src="https://i.imgur.com/Mpc6dyG.png" alt="print" />