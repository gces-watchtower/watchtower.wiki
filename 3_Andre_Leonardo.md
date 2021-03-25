| Integrante                          | Matrícula  | Github                                        |
| ----------------------------------- | ---------- | --------------------------------------------- |
| Andre Hernandez Bargas              | 12/0110237 | [andrebargas](https://github.com/andrebargas) |
| Leonardo dos Santos Silva Barreiros | 15/0135521 | [leossb36](https://github.com/leossb36)       |

<br>

# Excesso de aliases recriando container

## Definição da Issue

A issue [#521 too many network aliases when recreating the container](https://github.com/containrrr/watchtower/issues/521) faz o apontamento para o excesso de network aliases que são mantidos pelo docker service no momento de recriação dos containers. Este problema é particularmente indesejado devido a inutilidade destes aliases e ao acumulo de informação sem funcionalidade.

<div align="center">
<img src="https://i.imgur.com/ej1coWx.png" alt="print" />
<img src="https://i.imgur.com/GRRONWG.png" alt="print" />
</div>

## Conclusão

<p align="justify"> A principio este bug não está mais sendo reproduzido, porém, para de fato não haver mais a ocorrência decidimos settar uma network fixa através do arquivo do docker-compose do repositório do watchtower e portanto apontando sempre pra esta mesma network, evitando a repetição de varias flags, apontando apenas para a que é fixa e também a do container.

<div align="center">
<img src="https://i.imgur.com/Mpc6dyG.png" alt="print" />