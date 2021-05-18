| Integrante                          | Matrícula  | Github                                        |
| ----------------------------------- | ---------- | --------------------------------------------- |
| Leonardo dos Santos Silva Barreiros | 15/0135521 | [leossb36](https://github.com/leossb36)       |

<br>

# Refatoração do compose file

## Branch de desenvolvimento

[refactoring-task](https://github.com/gces-watchtower/watchtower/tree/refactoring-task)

## Definição

<p align="justify"> A principio observa-se que o arquivo docker-compose.yml havia mais de um container sendo criado, portanto havendo uma quantidade elevada de informações, fazendo com que tornasse dificil o acompanhamento dos logs de cada um dos containers.

Antes da alteração:
<div align="center">
  <img src="https://i.imgur.com/FNTynwY.png" alt="print" />
</div>
<div align="center">
  <img src="https://i.imgur.com/lVGv6xF.png" alt="print" />
</div>

## Solução

Como proposta de ajuste foi decidido que deveria ser separado em mais de um arquivo a fim de facilitar a vizualização do log de cada container.
A fim de facilitar a execução dos containers também foi criando um makefile para simplificar a execução.

<div align="center">
<img src="https://i.imgur.com/E8nqnHD.png" alt="print" />

<div align="center">
<img src="https://i.imgur.com/iOKAfb2.png" alt="print" />

<div align="center">
<img src="https://i.imgur.com/RNEaS0b.png" alt="print" />

<div align="center">
<img src="https://i.imgur.com/C7f33BR.png" alt="print" />

