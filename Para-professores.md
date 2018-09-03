## Para professores
### Funcionalidades
Este programa serve como canal de comunicação entre alunos e professoes de Design de Software em relação aos desfios da disciplina. Os alunos enviam os desafios e os professores os recebem integralmente na plataforma. Adicionalmente, professores podem adicionar e remover usuários.

### Criar usuários
Professores e alunos possuem usuários, para criar um, siga os passos:
* Edite o arquivo `users.csv` de acordo com o modelo:

`usuario1,senha1`

`usuario2,senha2`

* Abra o **_Anaconda Prompt_** (ou terminal, no Linux)
* Navegue até o diretório do projeto
* Execute o comando `python3 adduser.py`

Pronto! Usuários adicionados!
Nota: Senhas dos usuários são geradas como sendo o próprio nome de usuário

### Criar desafios
Professores também estão habilitados a adicionar desafios para os alunos:
* Abra o **_Anaconda Prompt_** (ou terminal, no Linux)
* Navegue até o diretório do projeto
* Execute: `sqlite3 quiz.db` para acessar o database
* Execute:

`Insert into QUIZ(numb, release, expire, problem, tests, results, diagnosis) values (1, '2018-08-01','2018-12-31 23:59:59','Exemplo de problema','[[1],[2],[3]]','[0, 0, 0]','["a","b","c"]');` com os valores escolhidos

Pronto! Desafio adicionado
