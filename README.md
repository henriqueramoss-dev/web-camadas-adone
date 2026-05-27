# web-camadas-adone

Sobre o Projeto

Este projeto tem como objetivo demonstrar a configuração de um banco de dados local e a migração para um banco remoto utilizando Prisma ORM e Aiven.

O projeto foi desenvolvido utilizando:

Node.js
Prisma ORM
MySQL
Aiven Cloud

1- Banco de Dados Local
Configuração do DATABASE_URL no .env

A configuração utilizada localmente foi:

DATABASE_URL="mysql://root@localhost:3306/barbearia_local"

Schema Prisma

O projeto utiliza Prisma ORM para gerenciamento do banco de dados.

O schema contém:

Usuários
Clientes
Barbeiros
Serviços
Agendamentos

Exemplo de configuração:

<img width="571" height="971" alt="Captura de tela 2026-05-26 203400" src="https://github.com/user-attachments/assets/ad0f2ae1-de30-41d3-b7a9-26329d17f32d" />

Segue o Exemplo do banco rodando localmente

<img width="767" height="297" alt="Captura de tela 2026-05-26 203927" src="https://github.com/user-attachments/assets/45a22cb7-ea07-407b-8e65-c81f1c382995" />


2- Opções de Hospedagem Gratuita Pesquisadas
Aiven
Plano Gratuito
1 GB Storage
1 GB RAM
1 vCPU
Backup incluso
MySQL/PostgreSQL gerenciado
Sem cartão em alguns casos
Apenas 1 serviço grátis por tecnologia
Sem VPC, IP fixo e integrações avançadas
Sleep

Algumas instâncias gratuitas podem ser desligadas após inatividade.

Compatibilidade com Prisma

Compatível com Prisma ORM

Motivo da escolha

Foi a opção escolhida por ser a mais familiar e a que já havia sido utilizada anteriormente.

Supabase
Plano Gratuito
Banco PostgreSQL
Auth integrado
Storage integrado
API automática
Projeto pausa após 7 dias sem uso
Compatibilidade com Prisma

Compatível com Prisma ORM

Motivo de não utilizar

Não foi escolhido por preferência pessoal e por nunca ter sido utilizado anteriormente


Clever Cloud
Características
Hospeda aplicações Node.js, Java, PHP e Python
Autoscaling
Banco e add-ons pagos
Estilo Heroku/Render
Compatibilidade com Prisma

Compatível com Prisma ORM

Motivo de não utilizar

Não possui um plano gratuito tão vantajoso quanto os outros serviços.


3️- Hospedagem em Banco Remoto
Criação da Conta

A conta na Aiven foi criada utilizando login via GitHub.

Onde encontrar a Connection String:

Na Aiven, a connection string fica localizada na aba:

Overview - onde irá conter todas as informações para a conexão do banco de dados

Atualizando o DATABASE_URL

O .env foi atualizado para apontar para o banco remoto:

DATABASE_URL="mysql://USER:SENHA@HOST:PORT/defaultdb?ssl-mode=REQUIRED"

Substituindo:

USER
SENHA
HOST
PORT

pelas informações fornecidas pela Aiven.

Executando as Migrations

Após atualizar o .env, foi executado:

o comando npx prisma migrate deploy assim gerando a migração

Segue o exemplo do banco remoto já com as tabelas criadas

<img width="1042" height="327" alt="Captura de tela 2026-05-26 212300" src="https://github.com/user-attachments/assets/df1e8006-34e6-4268-8348-226699726496" />

E segue também o exemplo da requisição funcionado em um banco remoto

<img width="906" height="60" alt="Captura de tela 2026-05-26 212854" src="https://github.com/user-attachments/assets/4bfe6dcb-7c67-430b-b387-ffad6b8ac9c3" />

4- O que muda para o Banco Remoto
O que é uma Connection String?

A connection string é uma URL contendo todas as informações necessárias para conectar um sistema ao banco de dados.

Estrutura:

PROVIDER://USUARIO:SENHA@HOST:PORTA/BANCO?PARAMETROS

Significado de cada parte

Provider	=  Tipo do banco utilizado
Usuário	 =  Usuário do banco
Senha	 =  Senha do usuário
Host	= Endereço do servidor
Porta	 =  Porta utilizada pelo banco
Banco	 =   Database utilizado
Query Params =  Configurações extras


Por que o .env não vai para o GitHub?

O arquivo .env não deve ser enviado para o GitHub porque contém:

Senhas
Tokens
Chaves secretas
Connection strings

Por questões de segurança, assim evitando vazamento dessas informações confidenciais

o que acontece com os dados que estavam no banco local (eles vão junto? por quê?)

Por ser bancos separados os dados nao vao juntos.

Pois os comandos usados no .env são diferentes para fazer a conexão, assim cada um tem sua tabela pois nao tem como copiar dados

5- Problemas Encontrados

Houve dificuldade na conexão do banco local utilizando MySQL Workbench.

Solução:

A aplicação foi executada diretamente pelo terminal utilizando Prisma e Node.js.














