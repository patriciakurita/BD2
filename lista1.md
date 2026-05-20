## LISTA 1 – Ordenação e Seleção


## Exercício 1: Análise de Algoritmos de Seleção Simples

Considere a tabela FUNCIONARIO e a seguinte operação de seleção:  
`sCpf = '12345678966' (FUNCIONARIO)`. O SGBD possui diferentes métodos de pesquisa para localizar os registros no disco.

**1. Explique em quais cenários o otimizador escolheria usar o método S1 (Pesquisa linear ou força bruta) e o método S3a (Usando um índice primário).**  
R =  O método S1 (pesquisa linear) é usado quando a tabela é pequena, quando não existe índice sobre o atributo pesquisado ou quando a consulta retorna muitos registros, tornando o uso de índice pouco vantajoso.  

O método S3a (índice primário) é usado quando o atributo de busca é chave primária ou possui índice primário, permitindo acesso direto ao registro com baixo custo de I/O.



**2. Para que o otimizador consiga aplicar o método S2 (Pesquisa binária) na operação acima, qual é a condição física obrigatória que o arquivo da tabela FUNCIONARIO deve satisfazer?**  
R =  A tabela FUNCIONARIO deve estar fisicamente ordenada no disco pelo atributo utilizado na busca (CPF).  
Isso é necessário porque a pesquisa binária depende de um acesso sequencial ordenado, permitindo dividir o espaço de busca ao meio repetidamente.



## Exercício 2: Seleção Conjuntiva e Seletividade

Dada a condição de seleção:  
`sDnr = 5 AND Salario > 30.000 AND Sexo = 'F' (FUNCIONARIO)`

**1. Supondo que exista um índice separado para os atributos Dnr, Salario e Sexo, explique como o otimizador de consultas utiliza o conceito de seletividade da condição para escolher o caminho de acesso mais eficiente.**  
R =  O otimizador analisa a seletividade de cada condição (ou seja, quantos registros cada filtro elimina).  
Ele escolhe aplicar primeiro a condição mais seletiva, pois ela reduz mais rapidamente o conjunto de dados intermediário.  

Em seguida, utiliza o índice correspondente ao atributo mais eficiente para reduzir o número de acessos ao disco, combinando depois as demais condições.



**2. Descreva o funcionamento do método S7 (Seleção conjuntiva usando um índice individual) para recuperar os registros e como as demais condições da conjunção são verificadas na memória principal após a recuperação inicial.**  
R =  No método S7, o SGBD escolhe apenas um índice (geralmente o mais seletivo, como Dnr = 5) para localizar um subconjunto inicial de registros.  

Após essa recuperação inicial, os registros são carregados para a memória principal, onde as outras condições (Salario > 30.000 e Sexo = 'F') são avaliadas e filtradas.  


## Exercício 3: Algoritmos para Ordenação Externa

**1. Explique como funciona a estratégia de ordenação-intercalação (sort-merge) e detalhe o que ocorre na fase de ordenação e na fase de intercalação.**  
R =  Na fase de ordenação, o arquivo grande é dividido em blocos menores que cabem na memória principal, cada bloco é ordenado separadamente e armazenado no disco.  

Na fase de intercalação, esses blocos ordenados são combinados (merge) progressivamente até formar um único arquivo totalmente ordenado.



**2. Qual é a importância e a função do espaço de buffer na memória principal (cache do SGBD) durante a execução desse algoritmo?**  
R =  O buffer na memória principal é responsável por armazenar temporariamente os blocos de dados durante leitura e escrita.  
Ele reduz o número de acessos ao disco e melhora o desempenho da ordenação externa.



## Exercício 4: Otimização Heurística em Árvores de Consulta

**1. Qual é o racional (motivo) por trás da heurística principal que orienta os otimizadores a aplicarem as operações de SELEÇÃO e PROJEÇÃO o mais cedo possível na árvore, antes de operações binárias como a JUNÇÃO?**  
R =  O objetivo é reduzir o tamanho dos dados o mais cedo possível na execução da consulta, diminuindo o custo das operações seguintes, especialmente junções, que são caras.



**2. Explique como a aplicação prévia da operação de SELEÇÃO afeta o custo e o tamanho dos arquivos gerados nas etapas subsequentes da consulta.**  
R =  Ao aplicar seleção antecipadamente, menos registros passam para as próximas etapas.  
Isso reduz o tamanho dos arquivos intermediários e diminui significativamente o custo de processamento e I/O.



## Exercício 5: Funções de Custo para Seleção

**1. Descreva os principais componentes levados em conta no custo de execução de uma consulta, destacando por que a minimização do custo de acesso ao armazenamento secundário (transferências de blocos de disco) costuma ser o fator de maior ênfase para grandes bancos de dados.**  
R =  Os principais componentes de custo são:  
- Acesso a disco (leituras e gravações de blocos)  
- Uso de CPU para processamento de dados  
- Uso de memória (buffers)  

O acesso a disco é o mais crítico porque é muito mais lento do que memória e CPU, especialmente em grandes volumes de dados.



**2. Supondo o uso do método S4 (Usando um índice de ordenação para recuperar múltiplos registros) para a consulta sDnumero > 5 (DEPARTAMENTO), explique como o índice é empregado e de que maneira os registros que satisfazem a condição de intervalo são localizados fisicamente no arquivo ordenado.**  
R =  O índice ordenado permite localizar rapidamente o primeiro registro que satisfaz a condição `Dnumero > 5`.  

A partir desse ponto, o sistema percorre sequencialmente os registros seguintes no arquivo, pois eles estão fisicamente ordenados, até que a condição deixe de ser satisfeita.