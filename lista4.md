# LISTA 4 - Concorrência, bloqueios e problemas clássicos em transações

---

**Pergunta 1**  
Qual é a finalidade de manter dados iniciais conhecidos antes dos testes de concorrência?  
R = Nos permite prever as respostas esperadas e observar melhor os resultados dos testes.

**Pergunta 2**  
Por que é importante que a tabela esteja em um estado consistente antes do início dos experimentos?  
R = Porque poderíamos não conseguir definir se erros são decorrentes dos testes ou dos estados iniciais inconsistentes.

---

**Pergunta 3**  
O que aconteceu com a operação realizada na Sessão 2?  
R = A operação ficou bloqueada e só foi executada após a Sessão 1 finalizar a transação com COMMIT.


**Pergunta 4**  
Por que a segunda sessão precisou aguardar?  
R = Porque a linha com id = 1 estava bloqueada pela Sessão 1 devido ao uso do FOR UPDATE, impedindo alterações concorrentes até o fim da transação.


**Pergunta 5**  
Qual é a função do comando FOR UPDATE nesse experimento?  
R = Ele bloqueia as linhas selecionadas para evitar que outras transações as modifiquem enquanto a transação atual não for finalizada, garantindo controle de concorrência e consistência dos dados.

---

**Pergunta 6**  
Por que, nesse caso, as duas transações tendem a coexistir sem espera significativa?\
R = Porque elas estão atuando em registros diferentes (id = 1 e id = 4), então não há conflito de bloqueio entre as linhas. Cada transação obtém lock apenas no seu próprio registro.


**Pergunta 7**  
O que esse comportamento revela sobre bloqueios em nível de linha?\
R = Ele mostra que o banco utiliza bloqueios em nível de linha (row-level locking), permitindo que transações diferentes executem simultaneamente desde que não estejam acessando o mesmo registro, o que aumenta a concorrência e reduz esperas desnecessárias.

---

**Pergunta 8**  
Qual era o objetivo de consultar o mesmo registro em outra sessão antes do COMMIT?  
R = Observar o comportamento da leitura de dados enquanto uma transação ainda não foi finalizada, verificando se a outra sessão consegue ver alterações não confirmadas.


**Pergunta 9**  
Como esse experimento se relaciona com o conceito de isolamento?  
R = Ele demonstra o isolamento das transações, pois mudanças feitas em uma transação não devem ser visíveis para outras sessões antes do COMMIT ou ROLLBACK, dependendo do nível de isolamento configurado.

---

**Pergunta 10**  
O valor lido na Sessão 1 permaneceu o mesmo ou mudou?  
R = O valor mudou, pois a Sessão 2 realizou uma atualização e fez COMMIT antes da segunda leitura da Sessão 1.

**Pergunta 11**  
Que tipo de fenômeno esse teste procura identificar?  
R = O fenômeno de leitura não repetível (non-repeatable read), onde a mesma consulta dentro de uma transação retorna resultados diferentes.

---

**Pergunta 12**  
Por que operações concorrentes sobre o mesmo registro exigem maior controle?  
R = Porque duas transações podem alterar o mesmo dado ao mesmo tempo, gerando resultados inconsistentes ou sobrescrita de valores.

**Pergunta 13**  
Que inconsistência pode surgir quando duas transações tentam atualizar o mesmo dado quase ao mesmo tempo?  
R = Pode ocorrer perda de atualização (lost update), onde uma transação sobrescreve a alteração da outra.

---

**Pergunta 14**  
Qual evidência mostra que havia um bloqueio ativo sobre o registro?  
R = A Sessão 2 ficou em espera ao tentar executar o UPDATE na mesma linha, indicando bloqueio ativo.

**Pergunta 15**  
Por que a liberação do lock depende do fim da transação?  
R = Porque o bloqueio é mantido até o COMMIT ou ROLLBACK, garantindo que a transação termine de forma consistente antes de liberar o acesso.

---

**Pergunta 16**  
Por que a segunda leitura com FOR UPDATE não pôde prosseguir imediatamente?  
R = Porque a primeira sessão já havia bloqueado a mesma linha, impedindo outra transação de obter lock de escrita.

**Pergunta 17**  
Em que essa situação difere de uma consulta SELECT comum?  
R = O SELECT com FOR UPDATE bloqueia a linha para escrita, enquanto o SELECT comum apenas lê os dados sem bloquear outras transações.

---

**Pergunta 18**  
Qual seria o saldo correto ao final, caso ambas as operações fossem consideradas corretamente?  
R = O saldo correto seria 700, pois as duas reduções (100 e 200) devem ser aplicadas ao saldo inicial de 1000.

**Pergunta 19**  
Por que o resultado 800 caracteriza uma atualização perdida?  
R = Porque uma das transações sobrescreve a outra sem considerar sua atualização, resultando na perda de uma das alterações.

---

**Pergunta 20**  
Por que inserções em linhas diferentes nem sempre geram conflito direto?  
R = Porque cada transação atua em registros distintos, não havendo disputa pelo mesmo recurso ou bloqueio.

**Pergunta 21**  
O que esse experimento mostra sobre concorrência quando não há disputa pelo mesmo registro?  
R = Mostra que o banco permite execução simultânea de transações quando não há conflito de dados, aumentando a eficiência.

---

**Pergunta 22**  
Quais impactos um bloqueio mantido por muito tempo pode causar em um sistema real?  
R = Pode causar lentidão, filas de espera e até travamento de outras transações.

**Pergunta 23**  
Por que transações longas tendem a ser indesejáveis em ambientes concorrentes?  
R = Porque aumentam o tempo de bloqueio dos dados, reduzindo a concorrência e o desempenho do sistema.

---

**Pergunta 24**  
Como verificar se o banco permaneceu consistente após todos os cenários executados?  
R = Comparando os valores finais com os resultados esperados e verificando se não houve perda ou duplicação de atualizações.

**Pergunta 25**  
Por que a análise final dos dados é importante após testes de concorrência?  
R = Para validar se o sistema manteve a integridade dos dados mesmo sob execução simultânea de transações.

---

## 7. Atividade dissertativa

### Questão 26  
Explique o que é concorrência em banco de dados.  
R = Concorrência em banco de dados é quando várias transações são executadas ao mesmo tempo, acessando e possivelmente modificando os mesmos dados.

### Questão 27  
Descreva o papel dos bloqueios no controle de concorrência.  
R = Os bloqueios servem para controlar o acesso simultâneo aos dados, evitando alterações conflitantes e garantindo consistência.

### Questão 28  
Explique a diferença entre acessar registros iguais e registros diferentes em transações simultâneas.  
R = Quando acessam o mesmo registro há risco de conflito e necessidade de bloqueio, enquanto registros diferentes podem ser manipulados simultaneamente sem interferência.

### Questão 29  
Por que FOR UPDATE é importante em determinadas operações críticas?  
R = Porque ele garante bloqueio da linha durante a transação, evitando que outras transações alterem o dado ao mesmo tempo.

### Questão 30  
O que significa dizer que uma transação ficou esperando outra liberar um recurso?  
R = Significa que a transação não pode prosseguir porque o dado que ela precisa está bloqueado por outra transação ainda ativa.

### Questão 31  
Explique o conceito de atualização perdida.  
R = Atualização perdida ocorre quando uma transação sobrescreve a alteração de outra, fazendo com que parte do trabalho seja ignorado.

### Questão 32  
Descreva por que o isolamento é essencial em sistemas multiusuário.  
R = O isolamento garante que cada transação ocorra como se fosse independente, evitando interferência entre operações simultâneas.

### Questão 33  
Explique como uma leitura pode ser afetada por outra transação ainda não concluída.  
R = Uma leitura pode ver dados não confirmados ou mudar entre execuções se outra transação alterar o valor antes do COMMIT.

### Questão 34  
Por que transações longas podem prejudicar o desempenho de sistemas concorrentes?  
R = Porque mantêm bloqueios por mais tempo, aumentando esperas e reduzindo a capacidade de concorrência do sistema.

### Questão 35  
Qual é a relação entre concorrência e consistência dos dados?  
R = A concorrência aumenta o risco de inconsistência, e os mecanismos de controle garantem que os dados permaneçam corretos mesmo com acessos simultâneos.

### Questão 36  
Descreva um exemplo real em que duas transações possam disputar o mesmo dado.  
R = Duas transferências bancárias tentando alterar o saldo da mesma conta ao mesmo tempo.

### Questão 37  
Explique por que nem toda operação simultânea gera conflito.  
R = Porque se as operações atuam em registros diferentes, não há interferência entre elas.

### Questão 38  
Como o banco de dados contribui para impedir que alterações simultâneas corrompam os dados?  
R = Usando bloqueios, isolamento de transações e controle de concorrência para coordenar o acesso aos dados.

### Questão 39  
Explique o que aconteceria em um sistema bancário sem mecanismos de lock.  
R = Poderiam ocorrer inconsistências graves como saldos incorretos, perdas de atualização e corrupção de dados.

### Questão 40  
Qual a importância de observar a ordem de execução das transações em testes práticos?  
R = Porque a ordem pode alterar completamente o resultado final, permitindo identificar problemas de concorrência.

---

## 8. Atividade prática com enunciado formal

### Enunciado
Um sistema bancário multiusuário precisa permitir operações simultâneas sem comprometer a integridade dos dados. Para isso, implemente testes em SQL que demonstrem:

- bloqueio explícito de registros com `FOR UPDATE`
- espera de uma transação por outra
- diferença entre concorrência em registros iguais e em registros diferentes
- risco de atualização perdida
- análise da consistência final dos dados após execuções concorrentes

### Objetivos
Ao final da atividade, o estudante deve ser capaz de:

- compreender o conceito de concorrência
- identificar situações de bloqueio
- analisar o efeito de locks em duas sessões simultâneas
- perceber quando há disputa por recursos
- discutir riscos de inconsistência em operações concorrentes
- relacionar concorrência com integridade e desempenho

### Tarefa final
Com base nos testes realizados, produza um texto explicando:

- o que é concorrência em banco de dados
- como funcionam os locks
- por que algumas transações precisam esperar
- o que é atualização perdida
- por que o isolamento é importante
- como o banco preserva a consistência em acessos simultâneos


R = Concorrência em banco de dados ocorre quando duas ou mais transações são executadas ao mesmo tempo, podendo acessar ou modificar os mesmos dados. Isso pode gerar conflitos se não houver controle adequado.

Os locks (bloqueios) são mecanismos usados pelo banco para controlar o acesso simultâneo aos dados. Eles impedem que duas transações modifiquem o mesmo registro ao mesmo tempo, garantindo integridade.

Algumas transações precisam esperar porque o registro que desejam acessar está bloqueado por outra transação ainda não finalizada com COMMIT ou ROLLBACK. Isso garante que não ocorram alterações conflitantes.

A atualização perdida ocorre quando duas transações leem o mesmo valor e fazem alterações baseadas nele, mas uma sobrescreve a outra sem considerar a modificação anterior.

O isolamento é importante porque garante que cada transação funcione como se estivesse sozinha no sistema, evitando interferência de outras operações simultâneas.

O banco preserva a consistência através de bloqueios, isolamento e controle de concorrência, garantindo que mesmo com múltiplas execuções simultâneas, o resultado final seja correto.

---

## 9. Questão integradora

### Questão 41  
Considerando todos os experimentos realizados, explique de forma integrada como concorrência, bloqueios e isolamento atuam juntos para evitar inconsistências no banco de dados.  
R = Concorrência permite que várias transações sejam executadas ao mesmo tempo, aumentando a eficiência do sistema. Os bloqueios controlam o acesso aos dados, impedindo que duas transações alterem o mesmo registro simultaneamente. O isolamento garante que cada transação execute de forma independente, sem interferência de outras. Juntos, esses três mecanismos evitam inconsistências como leitura de dados intermediários, atualizações perdidas e conflitos de escrita.

---

## 10. Desafio adicional

### Questão 42  
Adapte os testes realizados para um sistema de estoque em que dois usuários tentam vender o mesmo produto simultaneamente. Explique quais riscos existem e como o banco pode evitá-los.  
R = O risco principal é vender mais unidades do que existem em estoque, causando inconsistência. Isso acontece se duas transações reduzirem o estoque ao mesmo tempo. O banco evita esse problema usando bloqueios e isolamento, garantindo que uma transação atualize o estoque antes da outra continuar.

---

### Questão 43  
Adapte os testes para um sistema de matrícula acadêmica, em que duas pessoas tentam ocupar a última vaga da mesma disciplina ao mesmo tempo.  
R = O risco é duas matrículas serem confirmadas para a mesma vaga, ultrapassando o limite da disciplina. O banco evita isso bloqueando o registro da disciplina ou controlando a operação dentro de uma transação isolada.

---

### Questão 44  
Explique como você organizaria um experimento prático no VS Code com duas sessões para demonstrar espera por lock a outros estudantes.  
R = Eu abriria duas conexões independentes no VS Code ou dois terminais conectados ao banco. Na Sessão 1, iniciaria uma transação e usaria FOR UPDATE em um registro. Na Sessão 2, tentaria atualizar o mesmo registro para mostrar que ela fica em espera até a Sessão 1 executar COMMIT.

---

### Questão 45  
Compare um cenário com controle de concorrência e outro sem controle de concorrência, destacando os impactos sobre a confiabilidade dos dados.  
R = Com controle de concorrência, o banco garante consistência, isolamento e evita conflitos entre transações. Sem controle de concorrência, podem ocorrer problemas como atualização perdida, leituras incorretas e inconsistência nos dados, tornando o sistema pouco confiável.