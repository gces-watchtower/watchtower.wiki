| Integrante | Matrícula | Github |
|------------|---------|------|
| Julio Cesar Litwin Lima  | 16/0129443 | [juliolitwin](https://github.com/juliolitwin) |
| Lucas Gomes Silva  | 16/0133505 | [lucasgomesgs0](https://github.com/lucasgomesgs0) |

<br>

# Rolling restart delay

## Continuação

Continuação da issue [#675 Rolling restart delay](https://github.com/containrrr/watchtower/issues/675), pois tendo uma enorme curva de aprendizado, além da linguagem GO e também para poder compreender o projeto em sí. Sendo assim, foi persistido o desenvolvimento ainda da issue.

## Progresso
Como dito pelo o *maintainers* anteriormente:

<div align="center">
<img src="https://image.prntscr.com/image/sv3OqFHgRy_fv4dhhLVbcg.png" alt="maintainer" />
  <br />
</div>

Foi mostrado onde se encontra o possível solução, pois atualmente é utilizado um valor pré definido diretamente ao código, logo para resolvermos, é necessário passarmos como um parâmetro do minuto informado pela a configuração. 

Primeiramente adicionamos um novo parâmetro para ser lido o novo delay de minutos a ser passado, ao invés de usarmos sempre 1 minuto.

<div align="center">
<img src="https://image.prntscr.com/image/Ltm3_b4ZQ5a4R2lodbMirA.png" alt="updateparams" />
  <br />
</div>

Como é mostrado na foto, na linha 16 é adicionado a nova variável *RollingRestartTimeout*, na qual será chamado para a leitura do novo minuto.

<div align="center">
<img src="https://image.prntscr.com/image/Uo-iAzvNTUOmwiEbbtr5_Q.png" alt="postchecks" />
  <br />
</div>

Logo após, foi realizado a busca da função na qual é chamada a função na qual o *maintainers* referênciou a razão do hardcoded. Como visto, a função *ExecutePostChecks* já tem como parâmetros a struct de UpdateParams, logo facilitou bastante para a chamada, sendo assim, apenas sendo necessário em obter o valor da variável do delay e atualizar a chamada da função em *ExecutePostcheckCommand*, onde foi adicionado o *timeout*.

<div align="center">
<img src="https://image.prntscr.com/image/bmY0AySSRb6kWFVKf5F2aw.png" alt="checkcommand" />
  <br />
</div>

Agora vendo por perto da função, temos o delay passando por chamada na função, com o valor de configuração, sendo assim, retirando o valor fixo de 1 minuto para ser utilizado o valor desejável.

## Replanejamento da Sprint