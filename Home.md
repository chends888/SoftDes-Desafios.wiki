# Bem vindo
Bem vindo ao repositório do programa de suporte à matéria Design de Software. Aqui você encontrará informações úteis sendo você usuário (aluno ou professor) ou desenvolvedor do projeto.

## Para alunos
### Instalação
#### Ambiente
* Windows: Insalar Anaconda Cloud (para execução de programas Python)
* Linux: Nada adicional

Para criar o database:
* Abra o **_Anaconda Prompt_** (ou terminal, no Linux)
* Navegue até o diretório do projeto
* Execute o comando `sqlite3 quiz.db`
* Copie o texto do arquivo **_quiz.sql_**, cole no **_Anaconda Prompt_** e execute-o


#### Executando o progama
* Abra o **_Anaconda Prompt_** (ou terminal, no Linux)
* Navegue até o diretório do projeto
* Execute o comando: `python softdes.py`
* Abra seu navegador e acesse **_localhost_**

### Funcionalidades
Este programa serve como canal de comunicação entre alunos e professoes de Design de Software em relação aos desfios da disciplina. Os alunos enviam os desafios e os professores os recebem integralmente na plataforma.

## Para professores
### Instalação
#### Ambiente
* Windows: Insalar Anaconda Cloud (para execução de programas Python)
* Linux: Nada adicional

Para criar o database:
* Abra o **_Anaconda Prompt_** (ou terminal, no Linux)
* Navegue até o diretório do projeto
* Execute o comando `sqlite3 quiz.db`
* Copie o texto do arquivo **_quiz.sql_**, cole no **_Anaconda Prompt_** e execute-o


#### Executando o progama
* Abra o **_Anaconda Prompt_** (ou terminal, no Linux)
* Navegue até o diretório do projeto
* Execute o comando: `python softdes.py`
* Abra seu navegador e acesse **_localhost_**

#### Criar usuários
Professores e alunos possuem usuários, para criar um, siga os passos:
* Edite o arquivo `users.csv` de acordo com o modelo:

`usuario1,senha1`

`usuario2,senha2`

* Abra o **_Anaconda Prompt_** (ou terminal, no Linux)
* Navegue até o diretório do projeto
* Execute o comando `python3 adduser.py`

Pronto! Usuários adicionados!

### Funcionalidades
Este programa serve como canal de comunicação entre alunos e professoes de Design de Software em relação aos desfios da disciplina. Os alunos enviam os desafios e os professores os recebem integralmente na plataforma. Adicionalmente, professores podem adicionar e remover usuários.

### Onde obter ajuda
Em caso de dúvidas, entrar em contato com: LCHENDS@GMAIL.COM