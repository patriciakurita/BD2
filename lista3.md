# LISTA 3 - Aplicando conceitos de transações em banco de dados sequencial

**Pergunta 1**  
Qual é o objetivo da tabela `contas` neste cenário prático?  
R = Simular um sistema bancário simples para testar transações, concorrência e controle de saldo entre contas.

**Pergunta 2**  
Quais são os saldos iniciais de cada titular antes da execução das transações?  
R =  
"id","titular","saldo"  
1,"Ana","1000.00"  
2,"Bruno","500.00"  
3,"Carlos","300.00"  
4,"Daniela","800.00"  

**Pergunta 3**  
O que aconteceu com os saldos após o `COMMIT`?  
R = O saldo de uma conta foi debitado e outra foi creditada corretamente, e a alteração foi confirmada permanentemente no banco de dados.

**Pergunta 4**  
Por que as duas instruções devem fazer parte da mesma transação?  
R = Para garantir atomicidade, evitando que apenas parte da transferência seja aplicada.

**Pergunta 5**  
Por que os valores não foram alterados ao final?  
R = Porque o ROLLBACK cancelou todas as alterações da transação.

**Pergunta 6**  
Em quais situações reais o uso de `ROLLBACK` seria essencial?  
R = Em falhas durante operações financeiras, erros de validação ou inconsistências detectadas antes da confirmação.

**Pergunta 7**  
Por que a transação foi desfeita neste caso?  
R = Porque foi identificado um erro lógico na operação antes da confirmação.

**Pergunta 8**  
Qual problema de integridade poderia ocorrer se essa transação fosse confirmada?  
R = O sistema poderia aceitar valores inválidos, como saldo negativo ou inconsistência entre contas.

**Pergunta 9**  
Qual conta foi debitada e quais contas foram creditadas?  
R = A conta de Daniela foi debitada, e as contas de Ana e Bruno foram creditadas.

**Pergunta 10**  
Por que esse conjunto de operações deve ser tratado como uma única transação?  
R = Para garantir que todas as alterações ocorram juntas ou nenhuma ocorra, mantendo consistência.

**Pergunta 11**  
Qual era o objetivo de observar o valor da conta em outra sessão antes da confirmação?  
R = Testar o isolamento das transações e verificar leitura de dados não confirmados.

**Pergunta 12**  
Como esse teste se relaciona com o conceito de isolamento?  
R = Mostra que uma transação não deve interferir nem ser vista por outra antes do `COMMIT`.

**Pergunta 13**  
O que aconteceu com a segunda transação?  
R = Ela ficou bloqueada até a primeira transação ser finalizada.

**Pergunta 14**  
Por que ela precisou esperar?  
R = Porque a linha estava bloqueada por outra transação em execução.

**Pergunta 15**  
Qual a função do `FOR UPDATE`?  
R = Bloquear linhas selecionadas para evitar alterações concorrentes até o fim da transação.

**Pergunta 16**  
Por que nesse caso as transações não disputam o mesmo recurso?  
R = Porque operam em registros diferentes da tabela.

**Pergunta 17**  
O que esse teste mostra sobre concorrência em linhas diferentes?  
R = Que o banco permite execução simultânea de transações sem conflito quando não há sobreposição de dados.

**Pergunta 18**  
Qual é a importância de registrar movimentações além de atualizar saldos?  
R = Permite auditoria, rastreabilidade e histórico completo das operações.

**Pergunta 19**  
Por que o registro de movimentação deve estar na mesma transação dos updates?  
R = Para garantir consistência entre o saldo atualizado e o histórico da operação.

**Pergunta 20**  
O que pode acontecer se histórico e saldo não forem atualizados juntos?  
R = O sistema pode ficar inconsistente, com histórico divergente dos saldos reais.

**Pergunta 21**  
O que o `ROLLBACK` garantiu nesse cenário?  
R = Garantiu que nenhuma alteração parcial fosse aplicada ao banco.

**Pergunta 22**  
Como esse teste demonstra atomicidade?  
R = Mostra que a transação ocorre por completo ou não ocorre, sem estados intermediários válidos.

**Pergunta 23**  
Como verificar se o banco permaneceu consistente após as operações?  
R = Comparando os saldos finais com os valores esperados e verificando o histórico de movimentações.

**Pergunta 24**  
Por que a consistência depende também da forma como comandos são agrupados?  
R = Porque operações isoladas podem gerar estados inválidos se não forem executadas como uma unidade.

**Pergunta 25**  
O que é uma transação em banco de dados?  
R = É um conjunto de operações executadas como uma única unidade lógica.

**Pergunta 26**  
Diferença entre `COMMIT` e `ROLLBACK`?  
R = COMMIT confirma as alterações; ROLLBACK desfaz todas as alterações da transação.

**Pergunta 27**  
Por que transferências bancárias são transações?  
R = Porque envolvem múltiplas operações que precisam ocorrer juntas para manter consistência.

**Pergunta 28**  
O que ocorre se duas transações alterarem o mesmo dado simultaneamente?  
R = Pode ocorrer inconsistência, perda de atualização ou sobrescrita de valores.

**Pergunta 29**  
Qual a relação com ACID?  
R = Transações seguem as propriedades ACID: Atomicidade, Consistência, Isolamento e Durabilidade.

**Pergunta 30**  
O que é atomicidade?  
R = Ou todas as operações de uma transação são executadas ou nenhuma é aplicada.

**Pergunta 31**  
O que significa consistência?  
R = O banco sempre permanece em um estado válido antes e depois da transação.

**Pergunta 32**  
O que é isolamento?  
R = Transações não interferem umas nas outras durante a execução.

**Pergunta 33**  
O que é durabilidade?  
R = Uma vez confirmada, a alteração permanece mesmo após falhas no sistema.

**Pergunta 34**  
O que é controle de concorrência?  
R = Mecanismo que gerencia o acesso simultâneo ao banco para evitar conflitos.

**Pergunta 35**  
Função do lock em transações?  
R = Impedir que múltiplas transações alterem o mesmo dado ao mesmo tempo.

**Pergunta 36**  
Exemplo de uso de `FOR UPDATE`?  
R = Transferência bancária onde o saldo não pode ser alterado simultaneamente por outra transação.

**Pergunta 37**  
O que é *lost update*?  
R = Quando uma atualização é sobrescrita por outra sem controle de concorrência.

**Pergunta 38**  
Por que nem toda leitura concorrente é problemática?  
R = Porque apenas alterações simultâneas no mesmo dado causam conflitos.

**Pergunta 39**  
Importância do histórico em transações?  
R = Permite auditoria, rastreamento e controle das operações realizadas.

**Pergunta 40**  
Exemplo de transação em sistema acadêmico?  
R = Matrícula de aluno com verificação de vagas e registro simultâneo.

**Pergunta 41**  
Exemplo de falha que exige rollback em estoque?  
R = Venda realizada sem estoque suficiente.

**Pergunta 42**  
Como transações aumentam confiabilidade?  
R = Garantem integridade, consistência e segurança dos dados.

**Pergunta 43**  
Como ACID atua em conjunto?  
R = Garante execução completa, consistente, isolada e durável das operações.

**Pergunta 44**  
Sistema de matrícula: por que operações devem ser transacionais?  
R = Para evitar matrícula sem vaga ou inconsistência na contagem de vagas.

**Pergunta 45**  
Sistema de estoque: quais operações devem ser agrupadas?  
R = Verificação de estoque, redução de quantidade e registro da venda para evitar inconsistências.