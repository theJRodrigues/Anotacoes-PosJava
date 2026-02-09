## 1. Introdução
Spring Framework é o framework mais famoso no Java, ele possuí uma larga variedades de funcionalidades, sendo uma das mais famosas a funcionalidade Web, chamado Spring MVC.
Uma característica marcante é a integração com bibliotecas, especificações Java e outros frameworks como Hibernate, Apache Struts, JasperReports, Dandelion, Direct Web Remoting (DWR), Java Server Faces (JSF2) entre outros.

Uma das características mais importante do Spring é a injeção de dependência e inversão de controle, onde cada classe gerenciada por ele é nomeada de *Bean*, a partir de beans você usa diversas classes e interfaces do framework, podendo também criar você mesmo novos *Beans* para serem gerenciados pelo Spring, com isso você não precisa se preocupar em criar instâncias dos objetos para utilizados.

## 1.1 Spring Data
Inicialmente as operações com o banco de dados eram realizadas através da API JDBC e com o tempo surgiu o  conceito de **ORM (Object-Relational Mapping)** e com isso vários frameworks foram criados, como o Eclipselink, Toplink, MyBatis, sendo o mais fomoso o *Hibernate*.

O Spring proporciona integração direta com esses framworks, facilitando a persistência dos dados, com isso elaboraram o Spring Data, baseado em conceitos de Design Pattern Repository, contendo vários subprojetos do mesemo, como SpringData JPA, Spring Data MongoDB, SpringData Rest, Spring Data Redis, etc.

Ele é baseado em um grupo principal de Interfaces, onde existem em todos os seus subprojetos, em alguns subprojetos pode ter interfaces com outros nomes como JPARepository ou MongoRepository, mas todas elas utilizam as interfaces principais que são **Repository, CrudRepository, PagingAndSortingRepository**.

## 1.2 Spring Data JPA
O foco será no Spring Data JPA que oferece acesso aos bancos de dados relacionais.
JPA é uma especificação Java (JSR-317) desenvolvida para padronizar o acesso, métodos de persistência e gerenciamento de dados entre Objetos Java e bancos de dados, fazendo com que uma camada de persistência de dados baseada nessa especificação possa ser usada por qualquer ORM que também seja especificado pela JSR, desta maneira possibilita que o código fonte dessa camada não seja alterado em casos onde o ORM seja alterado.

Um ORM não nada menos  que uma camada de acessos de dados que implemente a API JDBC, onde seu objetivo é fornecer um intercâmbio entre o banco de dados e objetos Java.

Aqui podemos ver um Repository com instruções JPA, criada para filtrar uma lista de pessoas pela idade:
![[JPAClass.png]]

Agora podemos ver um Repository com o mesmo intuito, porém utilizando Spring Data JPA
![[Faculdade/Banco de Dados/Aula 2/images/SpringDataJPA.png]]

Com diferença de ao invés de usar uma classe, usamos uma interface onde estendemos o JPARepository, passando como argumentos de tipo uma Entidade e o tipo do identificador dessa entidade, podemos dizer que a entidade é a classe Pessoa e o Long é tipo do ID da pessoa no banco de dados.

Como estamos tratando com interfaces não precisamos desenvolver os métodos, apenas nomeá-los, onde o Spring Data é responsável por criar o corpo no tempo de execução, porém precisamos utilizar as palavras chaves corretas para que funcione, como por exemplo o da imagem FindByIdade, o Spring Data análise o nome e consegue entender que FindBy é uma tipo de consulta com o critério de idade pela palavra Idade.

# Configuração Spring Data JPA
Spring Data JPA é um recurso que deve ser configurado juntamente com o Spring Framework, essa configuração é necessário pois nela constam as informações para a conexão do banco de dados.

## Spring boot
Para herdar as configurações do spring boot, devemos colocar no pom.xml usando maven.
![[Pom.xml.png]]Onde `<parent>` é a instrução para que o projeto atual herde as configurações do projeto parent, que nesse caso é o spring boot starter parent.

`<groupId>` é o ID do grupo (organização) do projeto pai.

`<artifactId>` é o ID do artefato (nome do projeto) do projeto pai.

`<version>` informa a versão do projeto pai que deve ser usada, lembrando que a versão informada deve ser compatível com a versão do JDK que está utilizando.

Herdando essas configurações o nosso projeto já tem várias configurações e dependências padrões do projeto pai.

O Spring Boot é um projeto do ecossistema Spring, permitindo definir qual projeto spring vamos utilizar, como por exemplo o Spring Data JPA, configurando automaticamente. e melhorando a organização do nosso pom.xml, pois não é necessário colocar várias dependências no arquivo.

## Starter Spring Data JPA
Para adicionar no nosso projeto basta apenas colocar o start no pom.xml, fornecendo classes e interfaces necessárias.
![[SpringDataJPA 1.png]]

## Starter Spring BootDevTools
Dependência que auxilia o desenvolvimento, oferecendo restart automático quando o código muda, porém ela não faz um restart completo do app, utilizando Classloarders, responsável por ler as estruturas de classes e armazenar na memória, dividida em duas:
- **ClassLoader base:** engloba tudo que não muda, como bibliotecas e frameworks.
- **Classloader restart:** engloba tudo que estamos desenvolvendo, sendo assim ao alterarmos uma classe ele, reiniciando apenas essa parte do projeto.
![[SpringBootDevTools.png]]

## HikariCP
É um pool de conexão de alto desempenho para java, fornecendo recursos avançados de gerenciamento de conexões com o banco de dados, sendo sua principal função gerenciar e reutilizar conexões com o banco de dados, reduzindo a sobrecarga de criação e destruição de conexões, melhorando o desempenho e escalabilidade do projeto.
![[HikariCP.png]]

## Driver JDBC
E por final precisamos de um driver JDBC para a conexão e interação com o banco de dados, como o driver do MariaDB
![[MariaDB Driver.png]]


Mas você pode utilizar vários outros drivers disponíveis.

Com essas dependências já é possível fazer com que o Spring Data JPA funcione.

## Configuração programática
Nas versões 3.0+ é possível fazer as configurações através de código, nas versões anteriores só era possível através de XML.

Essa configuração precisa de três métodos e precisamos utilizar as anotações para que o spring possa utilizar.

![[ConfigJPA.png]]

- **@Configuration:** marca como classe de configuração, sendo uma das primeiras a ser inicializada, liberando recursos que estão na classe.
- **@EnableJPARepositories:** tem dois objetivos, sendo o primeiro habilitar ou dizer que os recursos de JPA serão utilizados para o projeto, e o segundo informar onde está o pacote das interfaces, que vão representar os repositories.
- **@EnableTransictionManagement:** libera para que o spring realize o controle transacional com o banco de dados.
- **@Bean:** transforma o método de uma classe em um bean gerenciado pelo Spring, essencial para injeção de dependências.

### Métodos
#### Datasource
Configuração das informações básicas da conexão com o banco, como user, password e url e o driver, onde nesse caso utilizamos o Hikari.
![[Datasource.png]]

#### Entity Manager Factory
Método responsável por criar a fábrica de gerenciamento de entidades via JPA, utilizando o ORM Hibernate.
![[EntityManagerFactory.png]]

Através da instância de **LocalContainerEntityManagerFactoryBean** e  a partir de seus métodos configuramos os recursos necessários para o Spring Data lidar com JPA, sendo o primeiro deles o **setDataSource** para vincular o **DataSource** com a **EntityManagerFactory**.

Através do **setJpaVendorAdapter** informamos o provedor, que nesse caso é **HibernateJpaVendorAdapter** que fornece acesso aos métodos **setGenerateDdl** e **setShowSql**, onde o primeiro informa se é o hibernate que vai gerar os schemas do banco de dados, e o segundo escreve no log as instruções SQL geradas pelo hibernate.

Já o método **setPackagesToScan** recebe como parâmetro o pacote da aplicação onde contem o mapeamento dos tipos objeto-relacional, essencial para que o hibernate e jpa saibam ondem se eonctram as classes de entidades.

No método **afterPropertiesSet** faz com que **EntityManagerFactory** seja criada após todas as configurações terem sido carregadas.

E por fim o **factory** retorna um objeto do tipo **jakarta.persistence.EntityManagerFactory**  via método `getObject()`

Caso queira adicionar mais propriedades vinculadas ao hibernate utilize os métodos **setJpaProperties()** ou **setJpaPropertyMap()**.

#### Transaction Manager
Nele serão configurados duas instâncias da classe **JpaTransactionManager**.
No topo da classe SpringDataConfig utilizamos a anotação **@EnableTransactionManagement**, e nesse método informamos o que será gerenciado.
O objeto **JpaTransactionManager** é o retorno do recurso criado em **entityManagerFactory**, e adicionamos no **setEntityManagerFactory()**, da variável **manager**.
O **setJpaDialect()** acessível também através de **manager** indica ao controle transacional o dialeto do banco que vai utilizar. A instância de **HibernateJpaDialect** identifica automaticamente o dialeto a partir do banco de dados configurado.