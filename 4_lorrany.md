Nessa quarta sprint continuei trabalhando na issue de poll_time tentando aplicar os princípios de clean code e solid, como o código do watchtower já é um código bem conciso e que tem funções autoexplicativas, váriaveis com nomes signficativos e um código relativamente de fácil leitura, tentei apenas seguir o padrão de código que já é utilizado.

# Criação do Filtro de Poll Time

Como nessa issue é necessário filtrar os containers pelo tempo de pull time o seguinte filtro foi criado por mim para que ocorra essa filtragem.

// FilterByPoll returns all containers that has the poll time label set
func FilterByPollTime(polls []int, baseFilter t.Filter) t.Filter {

	if len(polls) == 0 {
		return baseFilter
	}

	return func(c t.FilterableContainer) bool {
		for _, pollTime := range polls {
			if (pollTime == c.PollTime()) {
				return baseFilter(c)
			}
		}
		return false
	}

}

Além disso a flag foi testada e retorna o valor esperado. Não consegui fazer grandes evoluções devido há alguns problemas pessoais porém sigo trabalhando, vou me reunir com o Victor Moura pra validar se  meu filtro faz sentido e pra tirar dúvidas sobre a possível implementação da lista de execuções via Cron utilizando o filtro do poll time, acredito que essa é a parte mais difícil da issue e eu ainda não compreendi muito bem o código da função que chama as crons e como os filtros são utilizados nessa função em específico.

# Refatoração

Uma possível refatoração para o código do watchtower seria criar uma função que faz o tratamento da flag enable, atualmente esse trecho de código é feito na função PreRun.

