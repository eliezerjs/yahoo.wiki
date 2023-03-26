Este desafio consiste em consultar a variação do preço de um ativo a sua escolha nos últimos 30 pregões. Você deverá apresentar o percentual de variação de preço de um dia para o outro e o percentual desde o primeiro pregão apresentado.

Dia	Data	Valor	Variação em relação a D-1	Variação em relação a primeira data
2	01/01/2021	R$ 1,00	-	-
3	02/01/2021	R$ 1,10	10%	10%
4	03/01/2021	R$ 1,05	-4,54%	5%
5	04/01/2021	R$ 1,90	80,95%	90%

Não existe grande complexidade no projeto, aproveitei para implementar a gravação de dados com SQL Server usando Entity Framework Code First, onde quando da consulta na api do yahoo, eu aproveito para pegar o que de fato eu quero apresentar e já gravo da base de dados e deixo os dados prontamente disponíveis para consulta através de um método com verbo GET.

