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

* O sistema deve manter imóveis com os seguintes dados: área, bairro, CEP, cidade,
descrição, endereço, situação, valor.
* O sistema deve manter filiais com os seguintes dados: nome, endereço, estado,
município, contato.
* O sistema deve manter usuários com os seguintes dados: bairro, CEP, cidade,
email, endereço, nome, UF.
* O sistema deve manter corretores com os seguintes dados: bairro, CEP, CPF, email,
endereço, nome.
* O sistema deve permitir o preenchimento de contrato.
* O sistema deve permitir os usuários realizarem login no sistema.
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
cliente, data, hora
* O sistema deve permitir visitas virtuais
* O sistema deve ter um chatbot para realizar o atendimento inicial
* O sistema deve ter um chat para realizar um atendimento de suporte

## Requisitos de Desempenho
Os requisitos de desempenho referem-se a como o sistema vai se comportar sobre
determinadas cargas ou sobre diferentes situações para que o seu desempenho não seja
comprometido ou que exista uma margem de aceitação.

* O sistema deve suportar cinco mil usuários simultaneos.
* O sistema deve processar as requisições em menos de dois segundos.
* As requisições do sistema devem ser feitas de modo assíncrono.
* O sistema deve conseguir processar quinhentas requisições por minuto em um
período de pico.
* O sistema deve funcionar em todas as filiais de modo igual.

## Requisitos de Usabilidade
Os requisitos de usabilidade descrevem como o sistema deverá se comportar em
relação a interação com o usuário, acessibilidade, etc.

* O sistema deve ser de fácil uso.
* O sistema deve ser de fácil aprendizado para novos usuários.
* O sistema deve suportar usuários com deficiência visual ou auditiva.
* O sistema deve possuir imagens com textos alternativos explicativos.
* O sistema deve suportar usuários mobile e desktop.
* O usuário deve conseguir realizar a ação desejada em menos de três minutos.
* A informação deve estar a mostra para o usuário no menor número de cliques.


## Requisitos de Interface
Os requisitos de interface ditam como a interface propriamente dita vai ser
construída, como será o posicionamento de itens, cores, agrupamento, etc.

* O sistema deve possuir uma interface interativa, não poluída visualmente e de fácil
entendimento,
* As cores dos sistemas devem ser agrupadas por funcionalidades e serem
representativas.
* O posicionamento dos elementos deve ser alinhado e com tamanhos adequados.
* O sistema deve ajustar o conteúdo da interface para celulares.
* As funcionalidades semelhantes deverão estar agrupadas.
* A interface do sistema deve permitir ao usuário navegar por todo o sistema apenas
utilizando a interface.

## Requisitos Lógicos de Banco de dados
Os requisitos lógicos de banco de dados demonstram como o banco de dados
deverá se comportar, no caso deste sistema utilizando a arquitetura “microservices”.

* Cada filial deverá possuir um banco de dados independente.
* As tabelas do banco de dados devem possuir nomes adequados e de fácil
entendimento
* Todas as tabelas devem possuir uma chave primária.
* O banco de dados deve conseguir processar várias requisições simultâneas.
* O banco de dados deve encriptar dados de grande importância como senhas ou
informações pessoais.
* Um banco de dados de uma filial pode se comunicar com o banco de dados de
outra filial.


## Restrições de Design
O presente sistema não possui limitações de design, temas, posicionamento de
componentes, palheta de cores, etc., nenhum padrão externo de design é imposto sendo
as únicas restrições os requisitos de interface e de usabilidade

## Atributos do Sistema de Software
Os atributos do sistema de software devem suprir necessidades implícitas, e
importantes para a experiência do usuário.

* Disponibilidade: o sistema deve estar sempre no ar, para que os clientes possam
acessar a qualquer momento em qualquer ocasião, até mesmo em fins de semana
e feriados.
* Manutenibilidade: o sistema deve ser implementado de uma maneira que permita
novas atualizações e correções, sendo de fácil entendimento pelo programador.
* Segurança: o sistema deve ser preventivo a ataques de qualquer magnitude, deve
prevenir que erros de utilizadores se tornem reais problemas para a estrutura do
software como um todo.
* Confidencialidade: as informações cruciais do sistema, sejam senhas, valores etc.
devem ser devidamente criptografadas.
* Operacionalidade: todas as funcionalidades do sistema devem estar disponíveis a
todo momento durante a experiência do usuário, permitindo-lhe navegar para onde
ele bem desejar desde que seja permitido.


## Informações Adicionais
O sistema como um todo visa resolver os problemas relacionados a implementação
de um sistema para imobiliárias, possuindo imóveis espalhados por todo o país, sempre
mantendo a integridade de seus dados, a organização e a disponibilidade. O sistema
possui também correlações com softwares externos.

# Verificação
Como ainda não temos um software para verificar se os requisitos foram aplicados
de maneira correta, e nenhum teste pode ser aplicado esta seção continua em aberto.

# Apêndices

## Suposições e Dependências

* Linux é o sistema operacional utilizado na implementação do servidor.
* O programa não ocupará mais de 500 megabytes no disco.
* O programa não ocupará mais de 1 gigabyte de memória RAM.
* O sistema da receita federal estará disponível pelo menos durante o dia.
* O sistema do SPC estará disponível pelo menos durante o dia.

## Acrônimos e abreviações
