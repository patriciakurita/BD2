# LISTA 01 - Banco de Dados (Consultas SQL)

## Pergunta 1  
Liste todos os alunos cadastrados.  
R = SELECT * FROM aluno;
"id","nome","curso","cidade","ano_ingresso"
1,"Ana Silva","Computacao","Maringa",2022
2,"Bruno Souza","Engenharia","Londrina",2021
3,"Carla Lima","Computacao","Maringa",2023
4,"Diego Alves","Direito","Curitiba",2020
5,"Elisa Rocha","Computacao","Apucarana",2022


## Pergunta 2  
Mostre apenas o nome e o curso dos alunos.  
R = SELECT nome, curso FROM aluno;
"nome","curso"
"Ana Silva","Computacao"
"Bruno Souza","Engenharia"
"Carla Lima","Computacao"
"Diego Alves","Direito"
"Elisa Rocha","Computacao"


## Pergunta 3  
Liste os alunos do curso de Computacao.  
R = SELECT * FROM aluno WHERE curso = 'Computacao';
"id","nome","curso","cidade","ano_ingresso"
1,"Ana Silva","Computacao","Maringa",2022
3,"Carla Lima","Computacao","Maringa",2023
5,"Elisa Rocha","Computacao","Apucarana",2022


## Pergunta 4  
Liste os alunos que moram em Maringa.  
R = SELECT * FROM aluno WHERE cidade = 'Maringa';
"id","nome","curso","cidade","ano_ingresso"
1,"Ana Silva","Computacao","Maringa",2022
3,"Carla Lima","Computacao","Maringa",2023


## Pergunta 5  
Mostre os alunos ordenados pelo nome em ordem alfabética.  
R = SELECT * FROM aluno ORDER BY nome ASC;
"id","nome","curso","cidade","ano_ingresso"
1,"Ana Silva","Computacao","Maringa",2022
2,"Bruno Souza","Engenharia","Londrina",2021
3,"Carla Lima","Computacao","Maringa",2023
4,"Diego Alves","Direito","Curitiba",2020
5,"Elisa Rocha","Computacao","Apucarana",2022


## Pergunta 6  
Mostre os alunos ordenados pelo ano de ingresso, do mais antigo para o mais recente.  
R = SELECT * FROM aluno ORDER BY ano_ingresso ASC;
"id","nome","curso","cidade","ano_ingresso"
4,"Diego Alves","Direito","Curitiba",2020
2,"Bruno Souza","Engenharia","Londrina",2021
1,"Ana Silva","Computacao","Maringa",2022
5,"Elisa Rocha","Computacao","Apucarana",2022
3,"Carla Lima","Computacao","Maringa",2023


## Pergunta 7  
Liste os alunos que ingressaram a partir de 2022.  
R = SELECT * FROM aluno WHERE ano_ingresso >= 2022;
"id","nome","curso","cidade","ano_ingresso"
1,"Ana Silva","Computacao","Maringa",2022
3,"Carla Lima","Computacao","Maringa",2023
5,"Elisa Rocha","Computacao","Apucarana",2022


## Pergunta 8  
Liste os alunos cujo nome começa com a letra A.  
R = SELECT * FROM aluno WHERE nome LIKE 'A%';
"id","nome","curso","cidade","ano_ingresso"
1,"Ana Silva","Computacao","Maringa",2022


## Pergunta 9  
Liste os alunos dos cursos Computacao ou Engenharia.  
R = SELECT * FROM aluno WHERE curso IN ('Computacao', 'Engenharia');
"id","nome","curso","cidade","ano_ingresso"
1,"Ana Silva","Computacao","Maringa",2022
2,"Bruno Souza","Engenharia","Londrina",2021
3,"Carla Lima","Computacao","Maringa",2023
5,"Elisa Rocha","Computacao","Apucarana",2022


## Pergunta 10  
Liste as disciplinas com carga horária entre 60 e 80 horas.  
R = SELECT * FROM disciplina WHERE carga_horaria BETWEEN 60 AND 80;
"id","nome","departamento","carga_horaria"
1,"Banco de Dados","Computacao",60
2,"Algoritmos","Computacao",80
3,"Calculo I","Matematica",80
4,"Direito Constitucional","Direito",60


## Pergunta 11  
Conte quantos alunos existem cadastrados.  
R = SELECT COUNT(*) FROM aluno;
"COUNT(*)"
"5"

## Pergunta 12  
Calcule a média das notas da tabela matricula.  
R = SELECT AVG(nota) FROM matricula;
"AVG(nota)"
"7.285714"


## Pergunta 13  
Mostre a maior nota registrada.  
R = SELECT MAX(nota) FROM matricula;
"MAX(nota)"
"9.20"


## Pergunta 14  
Mostre a menor nota registrada.  
R = SELECT MIN(nota) FROM matricula;
"MIN(nota)"
"5.00"


## Pergunta 15  
Calcule a soma das cargas horárias de todas as disciplinas.  
R = SELECT SUM(carga_horaria) FROM disciplina;
"SUM(carga_horaria)"
"280"


## Pergunta 16  
Mostre a quantidade de alunos por curso.  
R = SELECT curso, COUNT(*) FROM aluno GROUP BY curso;
"curso","COUNT(*)"
"Computacao","3"
"Engenharia","1"
"Direito","1"


## Pergunta 17  
Mostre a quantidade de alunos por cidade.  
R = SELECT cidade, COUNT(*) FROM aluno GROUP BY cidade;
"cidade","COUNT(*)"
"Maringa","2"
"Londrina","1"
"Curitiba","1"
"Apucarana","1"


## Pergunta 18  
Mostre a média das notas por situação da matrícula.  
R = SELECT situacao, AVG(nota) FROM matricula GROUP BY situacao;
"situacao","AVG(nota)"
"Aprovado","7.666667"
"Reprovado","5.000000"


## Pergunta 19  
Mostre quantas matrículas existem por semestre.  
R = SELECT semestre, COUNT(*) FROM matricula GROUP BY semestre;
"semestre","COUNT(*)"
"2024-1","7"


## Pergunta 20  
Mostre os cursos que possuem mais de 1 aluno cadastrado.  
R = SELECT curso, COUNT(*) FROM aluno GROUP BY curso HAVING COUNT(*) > 1;
"curso","COUNT(*)"
"Computacao","3"


## Pergunta 21  
Liste o nome dos alunos e a situação de suas matrículas.  
R =  
SELECT a.nome, m.situacao  
FROM aluno a  
JOIN matricula m ON a.id = m.aluno_id;

"nome","situacao"
"Ana Silva","Aprovado"
"Ana Silva","Aprovado"
"Bruno Souza","Aprovado"
"Carla Lima","Aprovado"
"Carla Lima","Reprovado"
"Diego Alves","Aprovado"
"Elisa Rocha","Aprovado"


## Pergunta 22  
Liste o nome dos alunos e o nome das disciplinas em que estão matriculados.  
R =  
SELECT a.nome, d.nome  
FROM aluno a  
JOIN matricula m ON a.id = m.aluno_id  
JOIN disciplina d ON d.id = m.disciplina_id;

"a.nome","d.nome"
"Ana Silva","Banco de Dados"
"Carla Lima","Banco de Dados"
"Ana Silva","Algoritmos"
"Elisa Rocha","Algoritmos"
"Bruno Souza","Calculo I"
"Carla Lima","Calculo I"
"Diego Alves","Direito Constitucional"


## Pergunta 23  
Liste o nome do aluno, o nome da disciplina e a nota.  
R =  
SELECT a.nome, d.nome, m.nota  
FROM aluno a  
JOIN matricula m ON a.id = m.aluno_id  
JOIN disciplina d ON d.id = m.disciplina_id;

"a.nome","d.nome","nota"
"Ana Silva","Banco de Dados","8.50"
"Carla Lima","Banco de Dados","9.20"
"Ana Silva","Algoritmos","7.80"
"Elisa Rocha","Algoritmos","6.50"
"Bruno Souza","Calculo I","6.00"
"Carla Lima","Calculo I","5.00"
"Diego Alves","Direito Constitucional","8.00"


## Pergunta 24  
Liste apenas os alunos matriculados em disciplinas do departamento Computacao.  
R =  
SELECT DISTINCT a.nome
FROM aluno a
JOIN matricula m ON a.id = m.aluno_id
JOIN disciplina d ON d.id = m.disciplina_id
WHERE d.departamento = 'Computacao';

"nome"
"Ana Silva"
"Carla Lima"
"Elisa Rocha"



## Pergunta 25  
Mostre o nome dos alunos que tiveram matrícula com situação Reprovado.  
R =  
SELECT DISTINCT a.nome  
FROM aluno a  
JOIN matricula m ON a.id = m.aluno_id  
WHERE m.situacao = 'Reprovado';

"nome"
"Carla Lima"


## Pergunta 26  
Mostre o nome dos alunos de Computacao e as disciplinas que eles cursaram.  
R =  
SELECT a.nome, d.nome  
FROM aluno a  
JOIN matricula m ON a.id = m.aluno_id  
JOIN disciplina d ON d.id = m.disciplina_id  
WHERE a.curso = 'Computacao';

"a.nome","d.nome"
"Ana Silva","Banco de Dados"
"Ana Silva","Algoritmos"
"Carla Lima","Banco de Dados"
"Carla Lima","Calculo I"
"Elisa Rocha","Algoritmos"


## Pergunta 27  
Mostre a média de notas por aluno.  
R =  
SELECT a.nome, AVG(m.nota)  
FROM aluno a  
JOIN matricula m ON a.id = m.aluno_id  
GROUP BY a.nome;

"nome","AVG(m.nota)"
"Ana Silva","8.150000"
"Bruno Souza","6.000000"
"Carla Lima","7.100000"
"Diego Alves","8.000000"
"Elisa Rocha","6.500000"


## Pergunta 28  
Mostre a quantidade de disciplinas cursadas por cada aluno.  
R =  
SELECT a.nome, COUNT(m.disciplina_id)  
FROM aluno a  
JOIN matricula m ON a.id = m.aluno_id  
GROUP BY a.nome;

"nome","COUNT(m.disciplina_id)"
"Ana Silva","2"
"Bruno Souza","1"
"Carla Lima","2"
"Diego Alves","1"
"Elisa Rocha","1"


## Pergunta 29  
Liste os alunos cuja média de notas foi maior que 8.  
R =  
SELECT a.nome, AVG(m.nota)  
FROM aluno a  
JOIN matricula m ON a.id = m.aluno_id  
GROUP BY a.nome  
HAVING AVG(m.nota) > 8;

"nome","AVG(m.nota)"
"Ana Silva","8.150000"


## Pergunta 30  
Mostre o departamento e a quantidade de matrículas em disciplinas de cada departamento.  
R =  
SELECT d.departamento, COUNT(*)  
FROM disciplina d  
JOIN matricula m ON d.id = m.disciplina_id  
GROUP BY d.departamento;

"departamento","COUNT(*)"
"Computacao","4"
"Matematica","2"
"Direito","1"
