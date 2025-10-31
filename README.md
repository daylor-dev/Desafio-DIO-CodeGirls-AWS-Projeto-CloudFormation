# Desafio DIO| CodeGirls AWS| Projeto CloudFormation

Conceitos desenvolvidos:

- html 


A ideia:

Criar um sistema web básico composto por:

- Um bucket S3 para hospedar um site estático (frontend).

- Uma instância EC2 (backend simulado).

- Um Security Group para controlar o acesso à EC2.

- Um par de chaves EC2 (opcional, para acesso SSH).

- Uma Role + Instance Profile (para a EC2 acessar o S3).


Composição:

- Um bucket S3 para hospedar um site estático (frontend).

- Uma instância EC2 (backend simulado).

- Um Security Group para controlar o acesso à EC2.

- Um par de chaves EC2 (opcional, para acesso SSH).

- Uma Role + Instance Profile (para a EC2 acessar o S3).


Passo 1: Desenvolver um site estático com html


        <!DOCTYPE html>

        <html>

        <head> 
	    <meta charset="UTF-8"/>
        <title> Meu Projeto CloudFormation para a DIO </title>
        </head>
        <body>

        <h1>Entendendo a ideia</h1>
        <p>Nesse site estático, estou desenvolvendo um projeto que visa utilizar o CloudFormation</p>

        <h2>Ninguém perguntou mas...</h2>
        <p>Estou Aprendendo a usar o html ainda, então esse site vai ficar extremamente simples. O importante é atingir a meta principal que é</p>

        <img src="Não_surtar.png" alt="Sei lá" title="sei lá"/>


        </body>
        </html>

Passo 2: Criar um template no json 


Passo 3: Criar uma pilha no AWS CLI

    aws cloudformation create-stack --stack-name meu-stack --template-body file://sampletemplate.json --parameters     ParameterKey=KeyPairName,ParameterValue=TestKey ParameterKey=SubnetIDs,ParameterValue=SubnetID1\\,SubnetID2
    
1. Desenvolver e entender template json
2. Fazer upload do arquivo Json

# Links:

- [html](https://www.devmedia.com.br/html-basico-codigos-html/16596)

- [Criando um par de chaves para EC2](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/create-key-pairs.html)