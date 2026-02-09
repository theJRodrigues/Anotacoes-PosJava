### O que são?
Um Generic type é uma classe ou interface que utiliza um ou mais parâmetros de tipos.
Classe sem utilizar generic type:

```
public class box{
	private Object object;
	public void set(Object object) { this.object = object};
	public void get(){return object};
}
```


Nesse caso vemos que o objeto é tipado com Object, onde você pode enviar qualquer tipo de parâmetro, tirando tipos primitivos, você pode enviar tanto um `Integer`, onde ele espera retornar esse `Integer`, mas em outra parte do código você cria uma var do tipo `String`  para receber esse valor, ocasionando em um runtime error.

### Para que serve?
Generic types foram criados para melhorar a segurança dos tipos, principalmente pensado para as coleções, onde antes as coleções utilizavam o tipo Object e casting para converter para o tipo necessário, acabando gerando muitos erros e enganos, onde agora podemos definir o tipo já na instanciação da coleção.
Antigamente era feito da seguinte forma:

```
List list = new Arryalist();
list.add("Teste") // o compilador não entende que é uma string;
String s = (String) list.get(0); // necessário realizar o casting para transformar em uma string
```

Atualmente podemos fazer da seguinte maneira:

```
List<String> list = new Arraylist();
list.add("Teste"); // aqui o compilador já entende que é uma string;
String s = list.get(0) // não sendo necessário o casting
```


Segue exemplos de como podemos utilizá-los em java.

- **Generic Type com Classes:**

```
  public class Name<T>{
		  private T object;
		  
		  public void set(T object){ this.object = object };
	  }
	  
	  // Para instanciar a classe basta apenas fazer isso
	  Name<String> name = new Name<String>("Teste");
	  Ou
	  Name<String> name = new Name("Teste");
```

Podemos também limitar os argumentos de tipos para que recebem um tipo específico, ou tipos que estendam esse tipo específico:

```
public class Name<T extends Number>{...}
```

Ou seja, a classe só recebe tipos Number, ou algum outro tipo que estenda Number, como Integer ou Float.

- **Generic Type com Métodos:**

```
private <T> void name(T param){...}
	
	/* Nos casos de metodos, não é necessário inserir o argument type, apenas em casos raros. */
	String name = class.name("Olá") // O próprio compilador infere o tipo String.
	Integer name = class.name(124) // Isso vale para qualquer tipo, menos os primitivos 
```

Podemos limitar os métodos da mesma maneira que as classes, apenas adicionando extends:

```
private <T extends Number> void name (T param){...}
```

- **Generic Type com Interfaces:**

```
public interface Name<T>{
		void method1(T param);
		<K> void method2(K param);
	}

```

Toda classe que implemente uma interface genérica deve ser genérica também.

```
class Teste<T> implements Name<T>
```

A não ser que já tenha um tipo predefinido para passar para a interface:

```
class Teste implementes Name<Integer>{...}
```

E como visto nos outros casos, esse caso também podemos limitar, dessa maneira:

```
public interface Interface<T extends Number>{...}
```

E então para implementar em uma classe:

```
public class Class<T Extends Number> implements Interface<T>{...}
```

> [!NOTE]
> **Obs: Não é possível utilizar tipos genéricos em membros static como ``static T var`` ou ``static T method(T param){...}``**

### Convenções de Nomes
Segundo a convenção, os tipos devem ser em letra maiúscula, e únicas, onde existem um bom motivo para ter essa conversão, pois sem essa convenção seria muito fácil confundir uma type variable com uma classe ou interface comum.

Os nomes mais usados são:
- E - Element
- K - Key
- N - Number
- T - Type
- V - Value
- S , U, V etc

**Vale ressaltar que podemos chamar esses  generic types tanto de type paramters  e argument type, porém tem significados diferentes, onde type parameters seria `Foo<T>` e argument type seria `Foo<String>`.**

### Extends
Você pode também entender superclasses para um tipo genérico, para limitar os argumentos de tipos que serão passados, como por exemplo:
``class Name<T extends Number>{...}``
Só serão aceitos tipos da superclasse ou das subclasses da superclasse, nesse caso seriam Integer, Double, Float, etc.

### Argumentos Curingas
Digamos que temos uma classe que utiliza tipo genérico, nela temos um método onde recebe como parâmetro uma outra instância da mesma classe, e esse método retorna um boolean, onde ele compara o valor absoluto do objeto atual, com o objeto recebido, retornando true se forem iguais:

```
class Name<T extends Number>{
	T number
	
	constructor(){...}
	
	boolean method (Name<T> number2){...}
}
```

E você quer utilizar dessa maneira:

```
Name<Double> n1 = ...
Name<Float> n2 = ...

if(n1.method(n2))...
```

Esse código não funcionará, pois o tipo do argumento no método deve ser o mesmo do tipo do objeto chamado, que no caso seria o ``Name<Float> n2``.
Para corrigirmos isso, podemos utilizar o argumento curinga:

```
boolean method(Name<?> number2){...}
```

Onde ``Name<?>`` equivale a qualquer tipo de objeto Name, não gerando erro na hora de utilizar.

### Curingas Limitados
Como visto anteriormente, podemos também limitar os tipos do argumentos curingas.
Digamos que temos 3 classes A (superclasse), B e C, onde a classe B estende a classe A, e a classe C não:

```
class A{...}

class B extends A {...}

class C {...}
```

E na classe Name colocamos o seguinte método:

```
void method (Name<? extends A> p){...}
```

E então, fazemos a seguinte chamada:
```
A a = new A();
B b = new B();
C c = new C();

Name<A> n1 = new Name<A>(a);
Name<B> n2 = new Name<B>(b);
Name<C> n3 = new Name<C>(c);

method(n1);
method(n2);
method(n3);
```

Apenas as chamados com n1 e n2 são validas, pois n1 é a classe A e n2 estende a classe B, porém n3 não estende a classe A, não sendo possível utilizar nesse método.


## Bibliografia
https://docs.oracle.com/javase/tutorial/java/generics/types.html
https://medium.com/@fabio.alvaro/java-generics-devo-ou-n%C3%A3o-usar-11fb54d9e00d