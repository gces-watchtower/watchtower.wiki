| Integrante | Matrícula | Github |
|------------|---------|------|
| Julio Cesar Litwin Lima  | 16/0129443 | [juliolitwin](https://github.com/juliolitwin) |
| Lucas Gomes Silva  | 16/0133505 | [lucasgomesgs0](https://github.com/lucasgomesgs0) |

<br>

# Rolling restart delay

## Definição da Issue

A issue [#675 Rolling restart delay](https://github.com/containrrr/watchtower/issues/675) consiste em realizar uma adição de uma feature para ser introduzido um, timer/delay para reinicialização quando se usa a flag --roling-restart, ou adição de um timeout para atualização dos próximos contêiners.

Na issue, um dos *maintainers* relatou sobre como possa ser alterado, dizendo que atualmente a solução é hardcoded, visto que está habilitado apenas o tempo de 1 minuto:

<div align="center">
<img src="https://image.prntscr.com/image/sv3OqFHgRy_fv4dhhLVbcg.png" alt="maintainer" />
  <br />
</div>

<br>

Portanto, talvez possam ter sido uma futura implementação, visto que apenas implementaram em hardcoded apenas um timeout de 1 minuto, não se tornando genérico ou aberto para configurações dos usuários.