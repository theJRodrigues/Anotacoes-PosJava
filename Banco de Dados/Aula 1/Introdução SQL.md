
# 1. Conceitos De Banco de Dados 
Um banco de dados é uma coleção relacionada de informações onde foi projetado para armazenar, modificar, recuperar e excluir essas informações de maneira eficiente.

Cada informação é cadastrada em uma tabela, onde nas linhas são salvos registros específicos e nas colunas são informados os atributos, isso para bancos de dados relacionais, onde veremos adiante a diferença entre relacionais e não relacionas.

O BD ou  permite que você relacione uma tabela com outra, criando conexões entre os dados, geralmente utilizando IDs os quais são usados para referenciar um registro em específico. 

Por exemplo, imagine que temos a tabela cliente e a tabela pedido, na tabela cliente temos um ID para cada cliente, e na tabela pedido armazenamos o ID desse cliente, para caso seja necessário, conseguirmos buscar esse cliente pelo ID posteriormente. Esse ID salvo em outra tabela é chamado de Foreign Key(FK) ou chave estrangeira.

- **Exemplo de tabela cliente:**

| ID  | Nome | Idade |
| --- | ---- | ----- |
| 1   | Jean | 26    |
- **Exemplo de tabela pedido com FK:**

| ID  | Produto | Cliente_ID (FK) |
| --- | ------- | --------------- |
| 1   | Mouse   | 1               |

Então podemos resumir que um banco de dados é recurso computacional poderoso, onde você consegue armazenas, gerenciar e organizar muitas informações, de maneira eficiente e segura, onde você pode ter uma recuperação rápida e confiável de dados.

> [!NOTE]
> “Conjunto de dados integrados que tem por objetivo atender a uma comunidade
> específica”
> **Heuser**


> [!NOTE]
> “Um Banco de Dados é uma coleção estruturada de dados relacionados a alguns
> fenômenos reais que estamos tentando modelar.”
> **Ozsü**

> [!NOTE]
> “Um Banco de Dados é uma coleção de dados relacionados, organizada e armazenada
> de forma a possibilitar fácil manipulação.”
> **Elmasri**

# 2. SGBD 

Um **Sistema Gerenciador de Banco de Dados(SGBD)** é um software criado para facilitar o armazenamento, acesso e manipulação de um BD, ou seja, ele serve como um intermediário entre o usuário e o BD, tendo um interface amigável para interação.

Os SGBDs desempenham funções importantes para a gestão de um BD, sendo algumas delas:
- **Definição de estrutura**: consegue definir o modelo da tabelas, com seus atributos e relacionamentos

- **Armazenamento de Dados**: Armazenamento Físico dos dados, como em discos rígidos.

- **Manipulação de Dados**: Utilizando uma linguagem de consulta, chamada [^1]**SQL**

- **Controle de Acesso**: Garante que apenas usuários com permissão acessem os dados, melhorando a segurança desses dados

- **Concorrência e Recuperação**: Gerencia a concorrência dos acessos simultâneos, para garantir que não ocorram conflitos e também ajudar na recuperação de dados em caso de falhas.

- **Integridade e Consistência**: Mantém a integridade dos dados, garantido que regras sejam obedecidas e que os dados estejam consistentes não tendo valores inválidos ou duplicados.

# 3. Banco de Dados SQL e NoSQL
## Banco de dados SQL(Relacional)
Banco de dados SQL, também conhecido como BD relacional, segue o padrão tabular, onde os dados são salvos em tabelas com linhas e colunas. São altamente estruturas e utilizam SQL para manipulação.

Alguns exemplos de BDs Relacionais são o MySQL, PostgreSQL, MariaDB, Oracle Database e Microsoft SQL Server.
## Banco de Dados NoSQL(Não Relacional)
Os Bancos de Dados não relacionais ou **NoSQL(Not Only SQL)** são projetos para dados não estruturados ou semiestruturados, não seguindo o modelo tabular. São flexíveis e podem seguir vários modelos como documentos, chave-valor e colunas.
Esses tipos de bancos dados não utilizam o SQL padrão, em vez disso cada tipo de banco utiliza sua própria linguagem conforme o seu modelo, como por exemplo o **MongoDB** que utiliza o **MQL(MongoDB Query Language)**, que permite manusear documentos **JSON-like**, ou até mesmo o **Redis** que salve os dados em **chave-valor** e utiliza comandos como GET, SET e DEL.

# 4. Escalabilidade
Se tratando de escalabilidade do banco de dados, temos dois tipos sendo eles **Escalabilidade Horizontal e Vertical**, se referindo a capacidade de um sistema crescer e lidar com mais carga de dados.

## 4.1. Horizontal
Envolve adicionar mais recursos, como servidores ou máquinas para aumentar a capacidade do sistema, para casos onde precisam lidar com grande volume de tráfego.

## 4.2. Vertical
Envolve aumentar recursos de uma única instância, como aumentando o processamento, memória ou armazenamento da máquina já existente

Ou Seja, podemos dizer que a escalabilidade horizontal é para lidar com cargas variáveis de trafego, e a escalabilidade vertical lida com o desempenho das máquinas quando necessário.
# 5. Modelos de dados
Modelos de dados são representações conceituais estruturais que descrevem como os dados são organizados e relacionados em um banco de dados.
Existem três principais modelos de dados:
- **Modelos conceituais**: modelos de alto nível que descrevem as principais entidades, relacionamentos e restrições em um nível abstrato, independente de qualquer tecnologia, ou seja, são modelos que capturam a visão conceitual do mundo real. Um exemplo de modelo é o DER(Diagrama de Entidade e Relacionamento).

  Exemplo:	![[Modelo Conceitual - Heuser.png]]


- **Modelos Lógicos:** Representação mais detalhada e descrevem como são armazenados, em um nível mais próximo do banco de dados, utilizando uma linguagem de modelagem de dados específica, como o relacional, utilizando tabelas onde cada uma representa uma entidade e seus atributos, com relacionamentos através de primary key(PK) e foreign key (FK), tipos dos dados e restrições.

  Exemplo:![[Modelo Lógico - Relacional.png]]

- **Modelos Físicos:** Descrevem como os dados são realmente armazenados, levando em consideração características físicas, do armazenamento, como particionamento, organização dos arquivos, índices e otimizações de desempenho. São considerados aspectos de armazenamento eficiente, distribuição em discos de indexação para o acesso rápido aos dados.
  É onde você faz a criação do banco de dados, onde ele vai armazenar os dados, a criação de tabelas usando SGBDs e SQL.

  Exemplo:
  ![[Modelo Físico.png]]
## 5.1 Relacionamento entre tabelas
O relacionamento é parte fundamental na modelagem de banco de dados relacional pois é onde definimos o relacionamento entre as tabelas. Existem três tipos de relacionamento:
- **One-to-One (Um para Um):** Esse é o tipo de relacionamento onde somente um registro da tabela vai estar em outra tabela e vice-versa. Como exemplo podemos imaginar um banco de dados que possuem duas tabelas, uma de Pessoa e outro de CNH, onde em uma tabela de pessoa vai ter apenas a referência de uma CNH, e a tabela de CNH só vai ter a referência de uma Pessoa.
  ![[Relacionamento One-to-One.png]]

- **One-to-Many (Um para muitos):** É onde um registro de uma tabela está relacionamento com vários registros de outra tabela. Como exemplo podemos imaginar um caso de uma empresa de aviação que existe a tabela passageiro e a tabela passagem, onde a tabela passagem tem apenas um passageiro, mas um passageiro pode ter várias passagens.
  ![[Relacionamento One to Many.png]]

- **Many-to-one (Um para muitos):** É a mesma situação que o One-To-Many, porém de outra perspectiva. Digamos que temos um produto cadastrado em um site, e esse produto tem vários comentários, onde o relacionamento está na tabela produto e comentários, onde um registro de produto pode estar relacionado a vários comentários, porém um comentário pode estar relacionado apenas um produto.
   ![[Relacionamento Many to One.png]]


- **Many-to-Many (Muitos para Muitos):** Como o próprio nome diz, muitos registros de uma tabela podem estar relacionados a muitos de outra tabela, nesse caso geralmente é utilizado uma tabela intermediária que conecta as duas tabelas.
  Podemos pensar em um e-commerce, onde vários produtos podem estar relacionados á vários carrinhos, e vários carrinhos estão relacionados a vários produtos, sendo necessário a criação de uma tabela carrinho_produto.
  ![[Relacionamento Many to Many.png]]

# 6. SQL (Structured Query Language)
É uma linguagem de programação especializada para banco de dados relacionais, projetada para permitir o controle, definição e manipulação do banco de dados, sendo uma linguagem declarativa, fornecendo um conjunto de comandos para realizar diversas operações no banco, como:
- **DDL (Data Definition Language):** Usada para a estruturação do BD, utilizando os comandos **CREATE TABLE, ALTER TABLE** e **DROP TABLE**

- **DML (Data Manipulation Language):** Usada para manipular os dados nas tabelas, utilizando os comandos **INSERT, UPDATE** e **DELETE**

- **DQL (Data Query Language):** Usada para recuperar dados através de consultas, utilizando o comando **SELECT**

- **DCL (Data Control Language):** Usada para controlar as permissões de acesso aos dados, concedendo e revogando privilégios através dos comandos **GRANT e REVOKE**

- **TCL (Transaction Contron Language):** Usada para gerenciar as transações, garantindo a consistência e integridade dos dados, utilizando os comandos **COMMIT e ROLLBACK**

## 6.1 CREATE TABLE e SCHEMA
#### CREATE SCHEMA
 Comando para criar schemas em bancos de dados, onde um Schema é uma estrutura lógica para agrupar objetos e que oferece um namespace para os objetos, ajudando a evitar conflitos entre eles no banco de dados. Podemos dizer que o Schema é uma pasta onde ficam todas as views, tabelas permissões desse Schema em específico.
Existe também o comando **CREATE DATABASE** que tem a mesma função utilizando o MySQL e o MariaDB, mas em alguns outros BD específicos tem comportamentos diferentes, como:
- PostgreSQL: CREATE SCHEMA é usado para criar apenas esquemas, enquanto o CREATE DATABASE é usado para criar banco de dados separado.

- Oracle Database: CREATE SCHEMA é usado para criar um novo usuário e um novo esquema associado a esse usuário, já a CREATE DATABASE é usada para criar um novo banco de dados separado.

- Microsoft SQL Server: Similar ao MariaDB e MySQL

#### CREATE TABLE
Comando para criar nova tabelas em um banco de dados específico, informando seu nome, atributos e os tipos dos atributos.
![[CreateTableAndSchema.png]]
## 6.2 INSERT
Comando usado para inserir um novo registro em uma tabela:
![[INSERT.png]]
**INTO especialidades (cod, nome)** - especifica a tabela e os atributos
**VALUES** - informa os valores que serão salvos.

## 6.3 UPDATE
Comando usado para atualizar algum registro existente:
![[UPDATE.png]]
**UPDATE especialidades** - específica a tabela que será atualizada.
**SET nome = "nome"** - especifica o campo e valor que queremos atribuir
**WHERE** - usada para especificar o registro a ser alterado, geralmente utilizando a primary key


## 6.4 DELETE
 Comando usado para remover registros existentes:
 ![[DELETE.png]]
**FROM** - especifica em qual tabela será feita essa operação
**WHERE** - indica qual registro deve ser removido, geralmente utilizando a primary key

## 6.5 SELECT
Comando usado para selecionar quais as tabelas e colunas que você quer filtrar onde você consegue aplicar filtros, agrupamento, ordenações e junções.
![[SELECT.png]]
**SELECT** você seleciona as colunas, **FROM** seleciona a tabela e **WHERE** você da a condição, podendo utilizar operadores lógicos ou operadores de comparação, como **OR**, **NOT**, **AND**.
Como informando anteriormente, você pode estender com outras clausulas, como:
- **ORDER BY**: onde você ordena de forma **ASC**(ascendente) ou **DESC**(descendente) com base em uma ou mais colunas.
- **GROUP BY**: agrupa resultados com base em uma ou mais colunas e pode realizar operações como **SUM, COUNT, AVG**, etc.

## 6.6 Funções Agregadas
Funções que operam com conjuntos de valores(linhas) e uma coluna e retornam um valor resumido.
Frequentemente usadas com **GROUP BY** permitindo que sejam aplicadas em grupos de registros.
- **SUM**: Retorna a soma de todos os valores de uma coluna numérica.
  ![[SUM.png]]

- **AVG**: Retorna a média dos valores de uma coluna numérica.
  ![[AVG.png]]

- **COUNT**: Retorna o número total de registros de uma coluna ou o número de valores não nulos
  ![[COUNT.png]]

- **MIN**: Retorna o valor mínimo de uma coluna
  ![[MIN.png]]

- **MAX**: Retorna o valor máximo de uma coluna
  ![[MAX.png]]


[^1]: SQL significa Structured Query Language, anplamento utilizada para fazer consultas, inserções, atualização e exclusão através de linha de código.
	
