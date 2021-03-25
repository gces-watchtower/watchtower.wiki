| Integrante                 | Matrícula  | Github                                  |
| -------------------------- | ---------- | --------------------------------------- |
| Felipe Campos de Almeida   | 16/0119553 | [fepas](https://github.com/fepas)       |
| Lorrany dos Santos Azevedo | 16/0132550 | [lorryaze](https://github.com/lorryaze) |

<br>

# Poll Time via Label #842

## Mudanças realizadas

Na sprint dos devido ao problemas relacionados a issue passada decidimos trocar de issue para tentarmos resolver a issue #842, iniciamos alterações no código crinda uma flag chamada poll time, essa flag será responsável por definir a várivel de ambiente "WATCHTOWER_POLL_TIME", que irá dizer aos containers que tiverem a label com.centurylinklabs.watchtower.poll_time, qual o intervalo de pulls que aquele container deve fazer. O código básico é o abaixo. Além disse é necessário declarar o valor default da flag, que é 24h.
 
<div align="center">
<img src="https://imgur.com/tldG43D" alt="issue" /> 
  <br />
<sub>Código de criação da flag </sub>
</div>

Além disso devido a dificuldade de entender bem o código do repositório e a falta de conhecimento em go, não conseguimos entender bem a complexidade da issue o que nos levou a ir para um caminho que não era muito produtivo. Sendo assim entramos em contato com o nosso mentor (Victor Moura) e ele nos falou um caminho melhor para a resolução do problema, e além disso nos explicou que a complexidade da issue era maior que o que acreditavamos ser, porém ela é uma issue que pode ser resolvida.

A imagem abaixo apesar de não estar muito legível, temos uma breve explicação do problema que iremos enfrentar na implementação dessa issue, atualmente no watchtowe já existe uma flag chamada --interval que faz com que seja possóvel alterar o tempo defalut dos pulls (5 min), para qualquer outro tempo, porém essa mudança vale para todos os containers monitorados pelo watchtower, aqui como queremos que cada container tenha um tempo de pull, teremos que fazer uma lista dos containers em execução e aplicar uma chamada do Cron olhando o parametro setado pela flag --poll-time e dai chamarmos a função para cada componente da lista, além disso precisamos testar e documentar todas as aterações já que essa issue é de criação de feature.

Para conseguirmos implementar essa feature precisamos entender bem os comandos de Pre-Run, Run, Build Filter, e como funcina a criação de labels/uso das labels do docker dentro do código do watchtower, a issue já está em andamento e o ideal é que um pr seja aberto o quanto antes para que possamos receber o feedback dos mantenedores, porém devido a complexidade ainda estou estudando e tentando formas de implementação.

Além disso uma coisa que dificulta um pouco o melhor entendimento do código é a dificuldade de testar as alterações feitas já que a forma de debug que está sendo utilizada é printando os valores de váriaveis e retornos de funções, e sempre que fazemos alguma alteração no código é necessário ou buildar e rodar novamente a imagem do watchtower baseda nas nossas alterações locais, ou rebuildar o projeto em go e rodá-lo fora do container.

<div align="center">
<img src="https://imgur.com/a/vWd5mgx" alt="issue" /> 
  <br />
<sub>Explicação do fluxo do problema </sub>
</div>