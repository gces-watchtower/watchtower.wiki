| Integrante                          | Matrícula  | Github                                        |
| ----------------------------------- | ---------- | --------------------------------------------- |
| Andre Hernandez Bargas              | 12/0110237 | [andrebargas](https://github.com/andrebargas) |
| Leonardo dos Santos Silva Barreiros | 15/0135521 | [leossb36](https://github.com/leossb36)       |

<br>

# Excesso de aliases recriando container

## Definição da Issue

<p align="justify">A issue [#521 too many network aliases when recreating the container](https://github.com/containrrr/watchtower/issues/521) faz o apontamento para o excesso de network aliases que são mantidos pelo docker service no momento de recriação dos containers. Este problema é particularmente indesejado devido a inutilidade destes aliases e ao acumulo de informação sem funcionalidade.

<div align="center">
<img src="https://i.imgur.com/ej1coWx.png" alt="print" />
<img src="https://i.imgur.com/GRRONWG.png" alt="print" />
</div>

## Conclusão

<p align="justify">Observamos que o container não faz o apontamento para um alias específico, criando sempre um novo. É mapeado os fluxos de execução do container em arquivos de formato json. Mas uma possível solução seria o apontamento para um alias fixo, para que sempre seja feito a atualização de apenas um e assim mantendo somente este.

<div align="center">
<img src="https://imgur.com/82ZQFFZ.png" alt="print" />
</div>

Ainda estamos tentando avançar com a atividade, porém não obtivemos sucesso ainda.

<p align="justify"><strong>Motivação</strong>: Mesmo que seja uma atividade de baixo nível, há uma grande complicação com a documentação, dificultando o aprendizado com as regras de negócios, não havendo segurança com as possíveis alterações.
