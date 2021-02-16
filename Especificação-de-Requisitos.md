# Introdução
## Propósito
Sistema de imobiliárias com alcance nacional, versão 1.0. Este documento de
especificação de requisitos busca englobar todos ou a maioria dos requisitos presentes no
sistema como um todo, não separando em partes ou subsistemas.

## Escopo do Produto
O produto sendo desenvolvido tem como objetivo facilitar a administração de
imobiliárias, em especial aquelas com alcance nacional, onde a base de clientes é muito
grande e os problemas mais complexos. Alguns dos benefícios do sistema são: aumento
da eficiência da realização das atividades do domínio, reduzindo o trabalho manual
através da organização de dados e automação de tarefas e aumento da cativação dos
clientes da imobiliária através de um website interativo que facilita a vida do usuário.

## Descrição Geral do Produto
### Perspectiva do Produto
O produto descrito neste SRS é auto-contido, não possuindo outras
versões/produtos anteriores em quais poderia vir a ser construído em cima.

O programa se comunicará com interfaces externas, outros sistemas, como a
receita federal, informando os ganhos dos locadores e consultar o SPC para restringir a
locação e venda de imóveis para pessoas com o nome sujo.

O programa proporcionará um ambiente online para que os usuários, através de
seus computadores pessoais ou dispositivos móveis, possam interagir com os
componentes do sistema.

Sobre o hardware, o programa deve operar de modo online com um banco de
dados, em cima de uma arquitetura microservices. O programa será um website centralizado, com cada filial utilizando um navegador para acessá-lo.

Quanto às interfaces de software, o programa utilizará Linux para rodar os
servidores, além de utilizar para a persistência de dados, bancos de dados relacionais
através de postgresql.

O programa se comunicará com o cliente e com outros servidores (filiais) que
estejam online.

O programa não será instalado na máquina do usuário, portanto, não precisará de
espaço em disco. 500 megabytes é mais que o suficiente para o armazenamento do
servidor. Em relação à memória secundária, ele não utilizará mais de 1 gigabyte por
Servidor.

Sobre as operações, o usuário poderá realizar o cadastro, a busca por imóveis, a
visitação virtual, e a listagem do catálogo. A única operação que será realizada sem a
entrada do usuário será o backup diário.

O programa não deverá precisar de mais adaptações físicas locais além de um
servidor para rodar e um servidor para agir como firewall.

A única interação com outros serviços será o consumo da API de outro nodo da
rede e a comunicação com os serviços da receita federal e do SPC.

### Funcionalidades do Produto
* Aluguel de imóveis
* Venda de imóveis
* Organizar contas a pagar
* Gerar folha de pagamentos
* Controlar gastos empresariais
* Proteger o locador
* Gerir ofertas de imóveis
* Cadastrar preferências por imóveis
* Verificar pagamentos atrasados
* Registrar visitas presenciais
* Realizar visitas virtuais
* Cadastrar usuários
* Chatbot
* Suporte por chat

### Características de Usuário
O sistema possui três principais perfis de usuário que são eles: o locador, que vai
disponibilizar o seu imovel para ser alugado por alguém, o vendedor que semelhante ao
locador irá disponibilizar o seu imovel a venda, o locatário que realizará a ação de
locação, o comprador que irá adquirir um imovel, o fiador que se responsabilizará no caso
de um possível não pagamento do aluguel, se encarregar a realizá-lo no lugar do
locatário, e por fim o pesquisador que apenas só está de passagem no site buscando se
informar sobre imóveis na área e que possivelmente possa se tornar outro perfil no
sistema.
Os locatários, locadores, compradores e fiadores que utilizarem o sistema devem
possuir mais que dezoito anos de idade, ter conhecimento básico em interfaces para a
utilização do software, juntamente com toda a documentação necessária. Já o
pesquisador basta apenas possuir o acesso ao sistema.

### Limitações
Uma da limitações é a falha do serviço de autenticação de usuários, pois sem ele a maior parte dos outros micros serviços ficariam inutilizáveis.

## Definições
* Arquitetura Microsserviços: Uma arquitetura que estrutura o software em uma coleção de pequenos serviços que são fáceis de testar e manter.

# Referências

# Requisitos

Nesta seção são listados os variados tipos de requisitos que o sistema possui, que
são eles funcionais, desempenho, usabilidade, interface, banco de dados e design,
juntamente com alguns atributos do sistema de software e restrições de design.

## Requisitos Funcionais
Os requisitos funcionais representam literalmente o que o sistema deve fazer, são
eles:

* O sistema deve manter imóveis com os seguintes dados: area, bairro, cep, cidade,
descricao, endereco, situacao, valor.
* O sistema deve manter filiais com os seguintes dados: nome, endereço, estado,
município, contato.
* O sistema deve manter usuários com os seguintes dados: bairro, cep, cidade,
email, endereco, nome, uf.
* O sistema deve manter corretores com os seguintes dados: bairro, cep, cpf, email,
endereco, nome.
* O sistema deve permitir o preenchimento de contrato.
* O sistema deve permitir os usuarios realizarem login no sistema.
* O sistema deve permitir e manter o pagamento de aluguel pelo usuário com os
seguintes dados: cortelImobiliaria, data de pagamento, data de vencimento, juros
pagos, valor pago.
* O sistema deve permitir ao usuário alugar imóveis.
* O sistema deve permitir ao usuário vender imóveis.
* O sistema deve possuir um sistema integrado organizador de contas a pagar.
* O sistema deve gerar folha de pagamentos com os seguintes dados: nome do
funcionário, salário bruto, salário líquido, vales, valores adicionais, décimo terceiro.
* O sistema deve ter um controlador de gastos empresariais.
* O sistema deve gerir ofertas de imóveis
* O sistema deve manter preferências por imóveis com os seguintes dados: cliente,
imóvel.
* O sistema deve manter visitas presenciais com os seguintes dados: local, corretor,
cliente, data , hora
* O sistema deve permitir visitas virtuais






