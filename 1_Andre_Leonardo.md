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

## Conclusão

Para resolução desta issue é necessário acrescentar a rotina de criação de container uma função para remover o network name do container antigo, após ele ser recriado.
