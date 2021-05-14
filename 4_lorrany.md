Nessa sprint eu escrevi um filtro para a flag --poll-time, o filtro tem o objetivo de filtrar os containers com esta flag. Como aprendemos os conceitos de Clean-Code e Solid apliquei esses conceitos no código tentado nomear as váriaveis e funções com nomes significativos, o filtro em questão também tem apenas uma responsabilidade.

#Refatorações

Como resolvi continuar implementado o código da issue de poll-time não realizei nenhuma refatoração porém identifiquei trechos de códigos que podem ser refatorados como por exemplo na função Run do root.go, onde se tem muitos if's que poderiam ser funções independentes.