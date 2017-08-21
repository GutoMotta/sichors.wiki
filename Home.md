# Diário de bordo

## 21 de agosto de 2017
Apresentação técnica para o grupo de computação musical sobre o trabalho feito até então.

Vimos que podemos descartar o alinhamento de letra e música, pela proximidade do fim do prazo e gama de possibilidades de avanço no reconhecimento.

Os principais pontos levantados foram:
- notas mais graves tem mais energia no cromagrama, isso pode ser útil pra identificar notas adicionadas?
- justificativa de porque a CQT é melhor do que a STFT nessa task
- falsos negativos talvez tenham a ver com meu frame ser reconhecido sem nenhum acorde
- usar Boxplot nos gráficos

Pontos a pesquisar:
- dar uma olhada no trabalho do Marcelo na AUDIOMOSTLY de 2005, fala sobre croma e recohecimento de acordes
- modelo do "Ter Hard" (não sei o nome certo): fenomenos psicoacústicos
- classificador ingênuo de Bayes, distribuição gaussiana para cada acorde
- SciKit: avaliação

Para a monografia:
- ler monografia do Vitor Samoura e da Shayenne

Próximos passos para melhorar o reconhecimento:
- avaliação k-fold cross validation
- enhancement vai corrigir alguns outliers

## 17 de agosto de 2017
Renomeei o nome do projeto para **SiChoRS**: **Si**mple **Cho**rd **R**ecognition **S**ystem.

Fiz uma reestruturação de código. Apenas o extrator de acordes será feito em Python. O avaliador foi refeito em Ruby - não tem porque eu gastar tempo aprendendo tanto Python sendo que já sei Ruby bem.

**ATUALIZAÇÃO**: tinha um porquê. Rodar toda a avaliação no novo sistema demora 17 segundos na minha máquina - talvez em Python fosse mais rápido. Talvez se eu não estivesse usando arquivos YML também fosse mais rápido, mas 17 segundos não é crítico para eu gastar mais tempo nisso.

O mais importante é que: conseguir fazer uma avaliação completa! A média de F-measure foi de **35%**.

Próximo passo é fazer uma rotina pra gerar reconhecimentos automaticamente. Tendo isso, conseguirei gerar novas avaliações de forma automatizada, e poderei testar as mudanças e documentá-las.

Mas antes (e mais importante): tenho que preparar a apresentação técnica para segunda-feira.

## 15 de agosto de 2017
Ontem coloquei pra rodar o reconhecimento em toda a base do Beatles.

Hoje baixei todos os resultados pra minha máquina e escrevi um script python que avalia o reconhecimento comparando-o com uma Ground Truth Annotation.

Depois, fiz um script em Ruby para rodar o avaliador em todas os resultados. Tem alguns bugs nesse meio de caminho, preciso debuggar. :(

Além disso, depois que conseguir rodar o avaliador na base inteira, preciso fazer uma rotina para analisar os resultados do analisador (tirar médio, desvio padrão etc; talvez plotar num gráfico?).

## 14 de agosto de 2017
Trabalhei na avaliação do reconhecimento.

Para simplificar o problema, estou, neste primeiro momento, assumindo que dois acordes são iguais se possuem as mesmas notas, considerando como equivalentes tons enarmônicos e oitavados (ou seja, `C# == Db` e `C:(2) == C:(9)`).

Consegui fazer um método `chords_match` capaz de reconhecer dois acordes iguais. Porém, esse método considera todas as notas acrescentadas de um determinado shorthand (ver Chris Harte para entender a notação).

Acredito que valeria a pena fazer de um jeito que eu seja capaz de testar a avaliação considerando um set reduzido de acordes (por exemplo, no momento estou gerando apenas tríades maiores e menores - será que consigo considerar mais alguns acordes como iguais a essas tríades? Como, por exemplo `C == C:maj7`).

**ATUALIZAÇÃO**

Consegui colocar pra rodar as extrações de acordes num server no Google Cloude Platform. Agora é só esperar e amanhã terei dados pra fazer a avaliação.

## 13 de agosto de 2017
Hoje vi um pouco sobre Lyrics-to-audio alignment. O Marcelo me mandou [a chamada do MIREX para esse tema](http://www.music-ir.org/mirex/wiki/2017:Automatic_Lyrics-to-Audio_Alignment), além de [uma tese](http://mtg.upf.edu/node/3751) bastante recente sobre o assunto.

Sobre a chamada, é oferecida uma base de dados para treinamento, com mais de 301 músicas pop coletadas através do app Sing! Karaoke. Porém, não oferecem anotações de alinhamento (o que achei estranho), apenas as letras das músicas. Não parece muito útil.

Para avaliação, usarão a Hansen's Dataset, com 9 músicas populares e anotações de alinhamento a nível de palavras. Além do áudio polifônico, têm também o áudio acapella. Não tenho acesso a essa base :(

Aproveitei pra avançar na avaliação do reconhecimento de acordes. Estou salvando os arquivos com o resultado do reconhecimento. Falta fazer um script pra comparar o ground truth com eles.

Pra abrir MP3 no Librosa, precisei fazer essa instalação:

`sudo apt-get install libav-tools`

## 30 de julho de 2017
Estou lendo os templates dos acordes de um arquivo de configuração **.yml**. Também trabalhei no sentido de avançar com a questão de avaliação.

A ideia era encontrar no Müller alguma forma de avaliar um algoritmo de reconhecimento de acordes (o que descobri que está na seção **5.2.2**) e implementá-la. O problema é que isso depende de uma base de dados de acordes anotados.

Havia encontrado uma BD que seria útil no site [Isophonics](http://www.isophonics.net). Entrando no site hoje, estava fora do ar (não sei como lidar).

Mas, em linhas gerais, tenho que "arredondar" a forma de chamar o Choracle, para conseguir rodar um script e sair reconhecendo acordes em uma base.

Também tenho que escrever o **EvaluateChR**, um script para avaliar um reconhecimento comparando o output com um arquivo de anotações de acorde gerado manualmente.

Com isso pronto, posso começar a experimentar valores diferentes de threshold para saber como ele impacta na qualidade do reconhecimento.
