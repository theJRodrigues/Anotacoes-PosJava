## 1. O que é?
Lambda Expression nada mais é que uma forma de escrever uma função curta sem nome, onde pode ser enviada como parâmetro para outro método.
Em Java só é possível porque lambdas implementam automaticamente interfaces funcionais, com apenas um método abstrato.

## 2. Por que existem e para que servem?
Elas existem para simplificar o código e não precisar escrever **classes anônimas**, onde anteriormente (Java 7) era feito da seguinte maneira:

```
button.addActionListener(new ActionListener() {
    @Override
    public void actionPerformed(ActionEvent e) {
        System.out.println("Clicou");
    }
});
```

E com lambda podemos apenas fazer dessa maneira:

```
button.addActionListener(e -> System.out.println("Clicou"));
```

Você fica com um código mais limpo, legível onde a ideia principal da Lambda é servir para passar um comportamento como argumento.

A estrutura de uma lambda é:

```
(parametro) -> corpo
```

Uma lambda sempre **necessita de uma interface funcional,** sendo elas já existentes ou criar manualmente, como:

```
@FunctionalInterface
interface Exemplo{
	int exemplo(int a);
}

Exemplo teste = a -> System.out.print(a)
```

Você quase nunca vai precisar fazer isso manualmente, pois o pacote **java.util.function** já disponibiliza algumas interfaces, como por exemplo:

```
Predicate<Integer> maiorDeIdade = idade -> idade >= 18; // Usado para testar algo, onde o retorno é boolean

Consumer<String> imprimir = mensagem -> System.out.print(mensagem); // Executar alguma ação, onde não retorno nada (void)

Function<String, Integer> tamanhoDaString = string -> string.length(); // Transformar, onde recebe um tipo e retorna outro
```

Porém a lambda é mais utiliza com **[Streams](https://www.oracle.com/br/technical-resources/articles/java/processing-streams-java-se-8.html)**, como:

```
carros.stream()
	.filter(c -> p.getModelo == "Ferrari") // recebe um Predicate
	.map(c -> p.getAno()) // Recebe um Function
	.forEach(ano -> System.out.print(ano)) // Recebe um Consumer
```

## 3. Escopos e Variáveis
As expressões lambdas podem acessar as variáveis de classe e método(desde que seja final ou efetivamente final):

```
int x = 10
x = 20 

p -> System.out.print(x) // !!! Não funciona

int y = 10
p -> System.out.print(y) // Funciona

int z = 10
p -> System.out.print(z) // !!! Não funciona
z = 20 
```

Ou seja, em casos de variáveis locais, a lambda não aceito uma variável local que é alterada em qualquer parte do escopo, mas você pode usar atributos de classes:

```
public class Teste{
	int x = 10;
	
	public void executar(){
		Runnable r = () -> System.out.println(x); // Funciona
		x = 20 
	}
}

```

## 4. Lambda como Argumento
Você pode passar uma expressão lambda como argumento em casos específicos.
Imagine que temos uma função que tenha um método, onde esse método recebe como parâmetro um tipo de interface funcional e no outro um tipo String:

```
public interface MyInterface{
	String methodInterface(String n);
}


public class MyFunc{
	static String method(MyInterface str, String str2){...}
}
```

Nesse caso ao invés de criar uma variável do tipo da interface e atribuir uma expressão lambda para ela, você pode simplesmente mandar a lambda direto como argumento:

```
\\ Ao invés de 
MyInterface i = l -> {...}
String test = MyFunc.method(i, "string");

\\ Você pode fazer dessa maneira
String test = MyFunc.metho( l -> "código da lambda", "string");
```
