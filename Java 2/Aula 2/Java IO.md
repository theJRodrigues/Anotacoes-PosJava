Java IO (Input / Output) é um conjunto de APIs e classes no pacote java.io, usado para ler (inputs) e gravar (outputs) dados de várias fontes, como arquivos, redes, console e buffers de memória, gerenciando bytes e caracteres, permitindo a manipulação de dados externos e serialização de Objetos.

## Fluxos de bytes e caracteres
Fluxos de bytes fornecem um meio de tratamento para entrada e saída de bytes, usados na leitura e gravação de dados binários, úteis para trabalhar com arquivos.
Fluxos de caracteres fornecem um meio de tratamento para entrada e saída de caracteres,  usando Unicode, podendo ser internacionalizados e em alguns casos são mais eficientes que o fluxo de bytes.
No nível mais baixo todo I/O continua sendo orientado a bytes.

## Classes de fluxos de Bytes
Existem duas hierarquias de classes, onde no topo delas estão duas classes abstratas:
- InputStream: Define características de fluxo de entrada de bytes
- OutputStream: Define características de fluxo de saída de bytes
A partir dessas classes são criadas outras subclasses fornecendo funcionalidades variadas.
![[Classes de Fluxo de bytes.png]]

## Classes de Fluxo de Caracteres 
Como as classes de fluxo de bytes, a de fluxo de caracteres matem o padrão de existir duas classes abstratas principais, operando com fluxo de caracteres Unicode
- Reader: Para entrada de dados
- Writer: Para saída de dados
Com elas são geradas novas subclasses com funcionalidades variadas.
![[Classes de Fluxo de Caracteres.png]]

## Fluxos predefinidos
Todos os programas java importam automaticamente o pacote java.lang, que defina a classe chamado System, que encapsula vários aspectos do ambiente de tempo de execução, ela contem três variáveis de fluxo, chamadas **in, out e err** que são public final static, não sendo necessário instanciar um objeto de System para poder utilizar.
São fluxos de bytes, mesmo que sejam utilizados para leitura e gravação de caracteres no console, mas veremos que é possível encapsulá-los em fluxos baseados em caracteres.
- **System.out (Objeto tipo PrintStream):** responsável pela saída de dados, por padrão utiliza o console.
- **System.in(Objeto tipo InputStream):** responsável pela entrada de dados, por padrão é o teclado
- **System.err (Objeto tipo PrintStream)**: fluxo de erro básico que utiliza por padrão também o console.
No entanto os fluxos podem ser redirecionados para qualquer dispositivo de I/O compatível.

## Usando fluxo de bytes
Como explicado anteriormente sobre a hierarquia de classes, onde as classe InputStream e OutputStream estão no topo, e como mostrado nas tabelas anteriormente existem os métodos InputStream e OutputStream que podem lançar uma exceção chamado IOException em caso de erro.
### Lendo a Entrada do console
Originalmente eram usados fluxos de bytes para ler entradas do console, porém atualmente você pode usar ambos, tanto o de bytes quanto o de caracteres, onde comercialmente o método preferido é o de caracteres, facilitando a internacionalização e manutenção do programa, sendo mais conveniente operar diretamente do que fazer conversões com os bytes
Métodos de InputStream:
![[InputStream Métodos.png]]

Métodos OutputStream
![[OutputStream Métodos.png]]

System.in é uma instância de InputStream, onde tem acesso a todos os métodos definidos por InputStream, porém somente um desses métodos serve para entrada, que é o **read()**, que lê bytes e possui 3 versões:

```
int read( ) throws IOException 
int read(byte dados[ ]) throws IOException 
int read(byte dados[ ], int início, int max) throws IOExceptio
```

A primeira versão lê 1 caractere a partir do teclado, retornando -1 no final do fluxo. A segunda versão lê bytes no fluxo de entrada e insere no array até ficar cheio, o fim do fluxo ou ocorrer erro, retornando o número de bytes ou -1. A terceira versão lê a entrada em *dados* começando no local especificado por *início* e até *max* bytes podem ser armazenados, retornando o número de bytes lidos, -1 no fim do fluxo ou a exceção.
No System.in a tecla *Enter* gera a condição de fim de fluxo.

Segue um código de exemplo:

```
// Lê um array de bytes a partir do teclado.
import java.io.*;
class ReadBytes { 
	public static void main(String args[])
		throws IOException { 
			byte data[] = new byte[10];
			System.out.println("Enter some characters.");
			System.in.read(data); 
			System.out.print("You entered: "); 
			for(int i=0; i < data.length; i++){
				System.out.print((char) data[i]);
			}
		}
	}

```

A saída será a seguinte:
Enter some characters. 
Read Bytes
You entered: Read Bytes


### Gravando a saída do console
Como System.out é um fluxo de bytes, a saída no console basead  em bytes ainda é amplamente usada, onde você consegue obter a saída mais facilmente utilizando os métodos `print()` ou `println`. Esses métodos são definidos pela classe *PrintStream* (que é o tipo do objeto referênciado por System.out).
Como PrintStream é um fluxo de saída derivado de OutputStream, ele também implemente os métodos de baixo nivel `write()`. 
PrintStream fornece mais dois métodos adicionais o `printf()` e `format()` proporcionando um controle minucioso sobre o formato dos dados.

## Lendo e gravando arquivos usando fluxos de bytes
Em java todos os arquivos são orientados a bytes,  fornecendo métodos para leitura e gravação de bytes em arquivos. No entanto java permite encapsular o fluxo dentro de um objeto baseado em caracteres.
Utilizamos *FileInputStream e FileOutputStream* para criar um fluxo, informando o nome do arquivo para o construtor.

### Gerando entradas em um arquivo
Para gerar entradas usamos o *FileInputStream*, se o arquivo informando pelo nome do arquivo no construtor não existir a exceção *FIleNotFoundException*, que é uma subclasse de *IOException*.
Para ler o arquivo você pode usar o método `read()`, sempre que ele é chamado lê um byte do arquivo e retorna um inteiro, retorna -1 quando chega no fim do fluxo e lança uma IOException no caso de erro.

`int read( ) throws IOException`

Quando terminar de usar o arquivo você deve fechá-lo chamado o método `close()`, liberando os recursos do sistema não resultando em vazamentos de memória.

`void close( ) throws IOException`

A seguir podemos ver um código de exemplo.

```
Exibe um arquivo de texto.
Para usar este programa, especifique o nome do arquivo que deseja ver. Por exemplo, para ver um arquivo chamado TEST.TXT, use a linha de comando abaixo.

java ShowFile TEST.TXT
import java.io.*;

class ShowFile { 
	public static void main(String args[]) {
		int i; FileInputStream fin;
		// Primeiro verifica se um arquivo foi especificado. 
		if(args.length != 1) {
			System.out.println("Usage: ShowFile File"); return;
		}
		try { 
			fin = new FileInputStream(args[0]);	Abre o arquivo.
		} catch(FileNotFoundException exc) { 
			System.out.println("File Not Found"); 
			return;
		}
		try { 
			// lê bytes até o EOF ser alcançado 
			do {
				i = fin.read();	Lê o arquivo.
				if(i != -1) System.out.print((char) i);
			} while(i != -1);	Quando i for igual a –1, o fim do arquivo foi                                      alcançado.
		} catch(IOException exc) {	
			 System.out.println("Error reading file.");
		}
		
		 try {
			fin.close();	Fecha o arquivo. 
		} catch(IOException exc) {
			System.out.println("Error closing file.")	
		}
	}
}
```

Porém essa outra variação de escrever o código é mais útil.

```
try { 
	do {
		i = fin.read();
		if(i != -1) System.out.print((char) i); 
	} while(i != -1);
} catch(IOException exc) { 
	System.out.println("Error Reading File");
} finally { Usa uma cláusula finally para fechar o arquivo.
	// Fecha o arquivo quando está para sair do bloco try. 
	try {
		fin.close(); 
	} catch(IOException exc) {
		System.out.println("Error Closing File");
	}
}
```

A vantagem é que se o código que acesso o arquivo for encerrado devido a alguma exceção não relacionada com IOExceptio, o finally vai garantir que o arquivo seja fechado 