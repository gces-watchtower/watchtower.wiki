Nessa sprint eu removi o código de filtro de poll time que eu havia criado e refatorei os trechos de código afetados pelo filtro, além disso escrevi os testes para a flag que criei. Infelizmente não consegui implementar toda a feature da issue.

o código dos testes é o seguinte:

func TestPollTimeFlag(t *testing.T) {
	cmd := new(cobra.Command)
	SetDefaults()
	RegisterDockerFlags(cmd)
	RegisterSystemFlags(cmd)

	time := (time.Hour * 24).Seconds()
	day := int(time)
	err := cmd.ParseFlags([]string{"--poll-time"})

	pollTime, err := cmd.PersistentFlags().GetInt("poll-time")
	require.NoError(t, err)

	assert.Equal(t, day, pollTime)
}

