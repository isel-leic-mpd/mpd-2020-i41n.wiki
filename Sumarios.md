**Aulas**:
* _26-02-2020_ - [Aula 01 - Apresentação](#aula-01)
* _02-03-2020_ - [Aula 02 - _Domain_](#aula-02)
* _04-03-2020_ - [Aula 03 - PD Strategy e Injecção de Dependências](#aula-03)
* _04-03-2020_ - [Aula 04 - PD Template Method; Queries naif; _Behavior Parameterization_ (Cap 2 -- Modern Java in Action)](#aula-04)
* _09-03-2020_ - [Aula 05 - Lambdas; Genéricos; Queries Lazy (Cap 3 -- Modern Java in Action)](#aula-05)
* _11-03-2020_ - [Aula 06 - Sequências; Implementações Lazy de `Iterable<T>`</a>](#aula-06)
* _11-03-2020_ - [Aula 07 - Method References (secção 3.6)</a>](#aula-07)
* _18-03-2020_ - [Aula 08 - Modelo de Domínio versus DTOs](#aula-08)
* _18-03-2020_ - [Aula 09 - Json e Restful API](#aula-09)
* _23-03-2020_ - [Aula 10 - `Optional<T>` (capítulo 11)](#aula-10)
* _25-03-2020_ - Aula 11 - Trabalho 1 (capítulo 11)
* _25-03-2020_ - Aula 12 - Trabalho 1
* _30-03-2020_ - [Aula 13 - Composição de Funções (Cap 3.8 -- Java 8 in Action)](#aula-13)
* _01-04-2020_ - Aula 14 e 15 - Trabalho 1
* _15-04-2020_ - [Aula 16 - java.util.stream - (Cap 4 e 5 -- Java 8 in Action)](#aula-16)
* _15-04-2020_ - [Aula 17 - Spliterator e AbstractSpliterator](#aula-17)
* _20-04-2020_ - [Aula 18 - Streams primitivos, `reduce()` e `collect()`](#aula-18)
* _01-04-2020_ - Aula 19 e 20 - Trabalho 2
* _20-04-2020_ - [Aula 21 - `Sequence` function](#aula-21)
* _22-04-2020_ - Aula 22 e 23 - Trabalho 2
* _04-05-2020_ - Aula 24 - Trabalho 2
* _06-05-2020_ - [Aula 25 - Asycnhronous Programming (Cap 15.2 -- Java 8 in Action)](#aula-25)
* _06-05-2020_ - [Aula 26 - CompletableFuture (Cap 15.4 -- Java 8 in Action)](#aula-26)
* _11-05-2020_ - [Aula 27 - Composing CompletableFuture (Cap 16)](#aula-27)
* _13-05-2020_ - [Aula 28 - Modelo de domínio assíncrono](#aula-28)
* _13-05-2020_ - [Aula 29 - Reactive Streams Intro (Cap 17.1)](#aula-29)
* _18-05-2020_ - [Aula 30 -Modelo de domínio Reactivo](#aula-30)
* _20-05-2020_ - Aula 31 e 33 - Trabalho 3
* _25-05-2020_ - [Aula 33 - Reactive Web App](#aula-33)
* _27-05-2020_ - Aula 34 e 35 - Trabalho 3
* _01-06-2020_ - [Aula 36 - Reactive Streams (Cap 17.1, 17.2.1 e 17.2.2)](#aula-36)
* _03-06-2020_ - Aula 37 e 38 - Trabalho 3
* _01-06-2020_ - [Aula 39 - Exercícios](#aula-39)


## <a name="aula-01">Aula 01 - Apresentação</a>

* Página no Github
* Regras de Avaliação 
* Bibliografia recomendada
* Âmbito da disciplina de Modelação e Padrões de Desenho
* Evolução das linguagens OO que passam a incluir construções do paradigma funcional (e.g. lambdas)
* Relativizar a importância dos padrões de desenho OO em linguagens "híbridas" (linguagens OO com construções funcionais, tais como lambdas).
* Existem 23 padrões de desenho OO catalogados no livro do **Eric Gamma et al**.
* Conceito de **aplicação empresarial** (referência a **Martin Fowler**)
* Padrões de Desenho para aplicações empresariais
* Introdução à Programação Assíncrona.
* Atenção ao **Número crescente de bibliotecas com APIs assíncronas**.
* Promover a **concorrência** sem a programação explícita com _threads_ (aspectos internos tratados em Programação Concorrente)

## <a name="aula-02">Aula 02 - _Domain_</a>

* Comandos git para sincronização com repo das aulas:
  * `git init`
  * `git remote add origin https://github.com/isel-leic-mpd/mpd-2020-i41n.git` 
  * `git pull origin master` -- puxar conteúdo do repositório `github --> local`
* Ferrametas de build para JVM: _Ant_, _Maven_, _Gradle_.
* Setup do repo das aulas com _Gradle wrapper_
* Estrutura de pastas Gradle:
  * Projecto multi-modulo com `settings.gradle`
  * Cada _módulo_ corresponde a uma _subdirectoria_ que contém `build.gradle`
  * `settings.gradle` faz referencia a cada módulo, e.g. `include 'aula02'`
***
* Organização de aplicações em 3 camadas (_layers_):
  * UI (user-interface): Web, Mobile, etc.
  * _Domain_ = Services + Model (Entities)
  * _Data Source_ dados complexos: ER, documental, etc.
* _Domain_ e.g. School (Student, Classroom, Lectures, etc); Home-Banking (Account, Transaction, Client, etc);
* _Data Source_ e.g. Base de Dados, ficheiros, Web API, ou outra.
* Exemplo de utilização da Web API https://www.worldweatheronline.com/developer/api/historical-weather-api.aspx
* Pedidos HTTP numa aplicação Java com classe `URL`.
* Ler o corpo da resposta HTTP com `InputStream`.
* Cuidados na libertação de recursos nativos -- `close()`
* _try-with-resources_ e interface `AutoCloseable` `<=>` `IDisposable` no .net
* Processamento do `InputStream` com: `new BufferedReader(new InputStreamReader(inputStream)))`
* Encadeamento baseado no padrão de desenho **Decorator**:
  * `BufferedReader` e `InputStreamReader` com o mesmo tipo base `Reader`
  * `BufferedReader` encapsula qualquer subtipo de `Reader`
  * `BufferedReader(Reader)` 
  * Semelhanças estruturais com o padrão de desenho **Composite**.
***
* Desenho da classe `WeatherWebApi`
* Desenho da classe `WeatherInfo`
* Implementação do método `pastWeather(lat, log, from, to)`
* Criação de teste unitário baseado em `Junit`


## <a name="aula-03">Aula 03 - PD Strategy e Injecção de Dependências</a>

* Testes unitários indenpotentes.
* Não ter testes unitários dependentes dependentes de um serviço de terceiros.
* Refactor da classe `WeatherWebApi` colocando em `HttpRequest` a concretização do pedido HTTP.
* Implementação de um `MockRequest` que simula o pedido HTTP lendo de um ficheiro.
* Interface `Request` como base de `MockRequest` e `HttpRequest`.
* Padrão de Desenho **Strategy** -- Cada estratégia concreta fornece uma implementação de `Request`.
* **Injecção de Dependência** via construtor.
* _Code Coverage_
* Divisão entre Domínio e código utilitário: `org.isel.mpd.weather` e `org.isel.mpd.util`.

## <a name="aula-04">Aula 04 - PD Template Method; Queries naif; _Behavior Parameterization_ (Cap 2 -- Modern Java in Action)</a>

* Eliminação de código repetido entre os métodos `getLines()` de `HttpRequest` e `MockRequest`
* _Refactoring_ com aplicação do padrão de desenho **Template Method**:
  * Nova classe `AbstractRequest` com método `getLines()` -- **método template** com o esqueleto do algoritmo comum a todas as políticas de obtenção de `InputStream`;
  * Duas especializações que implementam o método abstracto `openStream()` com a parte variável do algoritmo -- **método gancho** -- obtendo o `InputStream` a partir de um `URL` ou de um ficheiro.
***
* Execução de queries sobre o histórico do tempo em Fevereiro de 2019:
   1.	Filtrar os dias em que esteve sol (`desc` igual a `”Sunny”` ): `List<WeatherInfo> filterSunnyDays (List <WeatherInfo> src)`
   2.	**Parametrizar o valor** da descrição a comparar com `desc`: ` List<WeatherInfo> filterByDesc(List<WeatherInfo> src, String desc)`
   3.	Abstracção sobre o critério de pesquisa através de uma interface -- `WeatherPredicate`: `List<WeatherInfo> filter(List<WeatherInfo> src, WeatherPredicate pred)`
* 3 versões:
   1. versao 1: `if(info.desc.toLowerCase().contains("sun"))`
   2. versao 2: `if(info.desc.toLowerCase().contains(desc))`
   3. versao 3: `if(pred.test(info))`
* Distinção entre parametrização de **valor** vs **comportamento**
* Introdução à técnica de **Behavior Parameterization** (Cap 2 -- Modern Java in Action)
* **Comportamento** parametrizado através de uma função.
* Um **Tipo Função** = Interface com 1 método (_Interface Funcional_)
* Introdução às **Expressões Lambda** como representação de **métodos anónimos** (Cap 3 -- Modern Java in Action):
   * Tal como uma _inner classe anónima_ resulta na criação de uma nova classe com um nome atribuído pelo compilador.
   * Uma **expressão lambda** resulta na criação de um novo método com um nome atribuído pelo compilador (**método anónimo**)
* A utilização de **expressões lambda** evidencia a **parametrização de comportamento** onde é visível a passagem explícita de **código por parâmetro**.


## <a name="aula-05">Aula 05 - Lambdas; Genéricos; Queries Lazy (Cap 3 -- Modern Java in Action)</a>

* `EagerQueries` **versão 4** - eliminar a dependência do **Modelo de Domínio**
* Distinção entre **parâmetros formais** vs **parâmetros (argumentos) actuais**
* Noção de **parâmetro de tipo** e **tipo parametrizado** (genérico)
* **Métodos Genericos**: Métodos com parâmetros de tipo
* **Inferência** dos parâmetros de tipo da Expressão Lambda
* Implementação de métodos utilitários **parametrizados**: `filter`, `map`, `max` e `count`.
* **Operações Terminais** – produzem resultados que NÃO são sequências. E.g. `count()`.
* **Operações Intermédias** - produzem novas sequências. E.g. `map()` e `filter()`.
* _Pipeline_ -- conjunto de operações intermédias encadeadas que terminam com uma operação terminal.
  * e.g. ` max(map(filter(jan, ...)...))`
* Introdução das operações de `EagerQueries` no parsing em `WeatherWebApi`
***
* `LazyQueries` **versão 5** - implementação _Lazy_.
* Noção de **Sequência**
* Exemplos de tipos sequência: `Iterable`, `IEnumerable` (em .Net), `Sequence` (em Kotlin).
* Implementação das operações _Lazy_ com `Iterable`.
* Actualização das assinaturas de `filter()`, `map()`, etc para trabalharem com `Iterable<T>` em vez de `List<T>`
* Implementação lazy de `map()`: `return () -> new IteratorMap();`
* Características de uma **Sequência**:
  1. _Lazy_ – elementos computados _on demand_ -- na chamada às operações intermédias não são executadas as funções passadas por parâmetro.
  2. [Deforestation](https://en.wikipedia.org/wiki/Deforestation_(computer_science))
     – eliminar estruturas auxiliares (e.g. listas) em operações intermédias
     (e.g. `filter()`, `map()`, `limit()`, etc).
  3. Podem ser infinitas (e.g. `iterate()`)
* “_You can see a sequence as a set of values spread out in time. In contrast, a collection is a set of values spread out in space (here, computer memory)._” (cited in _Modern Java in Action_)
* Comparação entre [Sequencias versus Colecções](collections-versus-sequences.pdf).


## <a name="aula-06">Aula 06 - Sequências; Implementações Lazy de `Iterable<T>`</a>

* Sequências infinitas – sequências baseadas no resultado de uma função -- e.g. aplicar ao `Math::random`.
* Sequências infinitas são obrigatoriamente _Lazy_ `=>` não é possível manter uma lista auxiliar com os elementos.
* Implementar `Iterable<T> generate(Supplier<T> s)`
   * Implementação _lazy_ com um iterador auxiliar.
* Operações de _short-circuit_ - computação finita sobre uma sequência infinita. E.g. `limit()`, `first()`.
   * E.g. `limit(generate(() -> rand.nextInt()), 7);`
* Categorias de operações sobre sequências:
  * _intermédias_ -- e.g. `map()`, `filter()`, `limit()`: `Seq -> Seq`
  * _factory_ -- e.g. `generate()`, `iterate()`: `... -> Seq` 
  * _terminais_ -- e.g. `first()`, `max()`: `Seq -> R`
  * _short-circuiting_ -- e.g. `first()`, `limit()`

## <a name="aula-07">Aula 07 - Method References (secção 3.6)</a>

* Tornar `WeatherWebApi` totalmente _Lazy_ adiando IO até os seus resultados serem iterados;
* Como testar se `WeatherWebApi` é lazy?
  1. Implementação de `RequestMediator` que contabiliza o número de pedidos IO
  2. `AbstractRequest` `<|------` `RequestMediator` `------->` `HttpRequest`
* Implementação _lazy_ de `IteratorInputStream` e sua utilização em `AbstractRequest`.
* Impossibilidade de usar _try-with-resources_ sobre o `InputStream` passado a `IteratorInputStream`
***
* Papel da Anotação `@FunctionalInterface`
* Análise de funções do `java.util.function` e respectivos **descritores de
  funções**: `Predicate<T>`, `Function<T,R>`,  `Supplier<T>` e `Consumer<T>`.
***
* Um **Tipo Função** = Interface com 1 método (_Interface Funcional_)
* **Descritor** de uma Função versus **Assinatura**
* **Descritor** de uma Função: `Tipos de Parâmetros` `=>` `Tipo de Retorno`
* Sintaxe de **Method References** e conceito de **target reference**
* As 3 formas de **target reference** em Java -- exemplos:
   * métodos estáticos e.g. `Math::random`;
   * métodos de instância para um objecto existente --e.g. `out::println`
   * método de instância para objecto, que corresponderá ao **primeiro argumento da lambda** -- e.g. `WeatherInfo::getTempC`
* Preferência pela utilização de **Method Reference** no lugar de lambda, sempre que a lamba apenas faça o reencaminhamento para um método => **Evita uma indirecção adicional**

## <a name="aula-08">Aula 08 - Modelo de Domínio versus DTOs</a>

* Resolução do TPC
* Domínio  !=  Util
* Domínio (Weather, Location, Student, Point etc) vs Util (Queries, Request, etc...)
* Domínio = Modelo (Entidades) <---- Serviços (Acções)
* !!!! O **Modelo** NÃO deve depender dos Serviços.
* `LocationInfo` e `WeatherInfo` **NÃO** se comportam como um Modelo de Domínio.
* O que falta ? 
  * Resposta: Relação entre eles.**NÃO** consigo navegar de `LocationInfo` ---> `WeatherInfo`
* Exemplo: Quais as informações do tempo em Janeiro em Faro?
  1. `WeatherWebApi::search()` `->` `LocationInfo`
  2. `WeatherWebApi::pastWeather(lat, log, init, end)` `->` `WeatherInfo`
* Objectivo:
  1. `WeatherService::search()` `->` `Location`
  2. `Location::pastWeather(from, to)` -> `Weather`
* ??? Entao os `...Infos` são o quê ??? Resposta: DTO `--->` **Data Transfer Objects**
* **DTOs**: 
    * imutáveis e **sem** relações entre entidades.
    * Intanciados pelo _Data Source_, e.g. `WeatherWebApi`
    * Conceito de **DTO** ([Data transfer object](https://en.wikipedia.org/wiki/Data_transfer_object))
* **Model**: 
    * Associação entre **Entidades de Domínio**: e.g. `Location` `--->*` `Weather`
    * **Independente** do _Data Source_, e.g. `WeatherWebApi`
    * Instanciados por serviços, e.g. `WeatherService`
* `WeatherService` `------>` `WeatherWebApi` `------>` `Request`

## <a name="aula-09">Aula 09 - Json e Restful API</a>

* Introdução à notação [**JSON**](http://json.org/)
* Análise da estrutura da resposta JSON de `api.worldweatheronline.com` para `/search` e `/pastWeather`
* Implementação das classes DTO de suporte à API Rest de World Weather Online.
* Implementação de `WeatherRestful` como implementação da interface `WeatherApi`

## <a name="aula-10">Aula 10 - `Optional<T>` (capítulo 11)</a>

* Correcção do TPC.
***
* O que retornar numa operação terminal para uma sequência vazia?
  * O que retorna o max() para uma sequencia vazia?
  * O que retorna o first() para uma sequencia vaiza?
* Resposta: Não deve ser `null`
* `Optional<T>`:
  * Contentor de um Valor 
  * pode estar Vazio ou conter um Valor.
  * Imutável
API Optional:
 * métodos estático `of(T)` `=>` `isPresent() = true` e `get() => T`
 * métodos estático `empty()` `=>` `Optional<T>` `isPresent() = false` e `get() => Exception`
* `Optional<T>`
   * `isPresent()` – retorna `true` se contiver um valor
   * `get()`: `T` – retorna o valor presente, caso contrário lança `NoSuchElementException`
***
* Esclarecimento de dúvidas do Trabalho 1.

## <a name="aula-13">Aula 13 - Composição de Funções (Cap 3.8 -- Java 8 in Action)</a>

* Conceito de [_Higher-order function_](https://en.wikipedia.org/wiki/Higher-order_function)
* `max(Iterable<T> src, Comparator<T> cmp)`
* `Cmp.by(Function<T, Comparable<R>> getter)`
* Composição de funções `andThen`: `<T, R extends Comparable<R>> Comparator<T> andThen(Function<T, R> getter)`
* Encadeamento de chamadas  sucessivas com `andThen()`
* Evidenciar o efeito numa [API Fluente](https://en.wikipedia.org/wiki/Fluent_interface) como por exemplo:
```java
Comparator<Weather> cmp = Cmp.by(WeatherInfo::getDesc)
                             .andThen(WeatherInfo::getTempC)
                             .andThen(WeatherInfo::getPrecipMM)
                             .andThen(WeatherInfo::getDate);
```
* Observação do Padrão de desenho _Decorator_ em `Cmp`:

<img src="Cmp.jpg" width="400px">


* Revisitar o exemplo de `RequestMediator` -- padrão de desenho _Decorator_:
  * `AbstractRequest` é o tipo base de `RequestMediator` que tem um outro `AbstractRequest` (campo `req`).
  * `AbstractRequest` `<|------` `RequestMediator` `------->` `AbstractRequest`
  * `RequestMediator` pode encapsular qualquer subtipo de `AbstractRequest`.
  *  e.g. `new RequestMediator(new HttpRequest())` ou `new RequestMediator(new MockRequest())` 
***
* Métodos `default` e interfaces -- **Capítulo 13**
* Implemenetação alternativa a `Cmp` com métodos default (e.g. `Comparer`)
* Composição de funções.

## <a name="aula-16">Aula 16 - java.util.stream - (Cap 4 e 5 -- Java 8 in Action)</a>

* Substituição de `LazyQueries` e `Iterable` no package `weather` por `java.util.stream`.
* **Streams API do Java 8** NÃO é só a disponibilização de um conjunto de
  funções (e.g. `map`, `filter`, `limit`, etc) utilitárias mas também: 
   1. Linguagem fluente => Maior expressividade
   2. Processamento on demand/lazy (`<=>` `Queries` com `Iterable`)
   3. Internal vs. external iteration (`spliterator()` vs `iterator`)
   4. ~Capacidade de Processamento paralelo~ (**!!!! Cuidado !!!!**).
* Exemplo API fluente:

```java
Integer maxTemp = data
    .filter(s -> !s.startsWith("#")) // Filter comments
    .skip(1)                         // Skip line: Not Available
    .filter(isEvenLine)              // Filter even lines
    .map(WeatherInfoDto::valueOf)
    .map(WeatherInfoDto::getTempC)
    .max(Integer::compare)
    .get();
```

* Formas de iterar sobre `Stream`: 
    * **Iterador Externo** – Obtém (**ASK**) os elementos do iterador: `iter = data.iterator(); T item = iter.next(); item.…` 
    * **Iterador Interno** – Diz (**TELL**) ao iterador o que fazer: `iter = data.spliterator(); iter.tryAdvance(item -> … )` 
* **Operações Terminais** – produzem resultados que NÃO são Streams. E.g. void, `List`, Array, etc.
* **Operações Intermédias** - produzem novos Streams.
* !!!! **Streams NÃO podem ser iterados mais que 1 vez**!!!! => Excepção: `stream has already been operated upon or closed”`
* "_you can see a stream as a set of values spread out
in time. In contrast, a collection is a set of values spread out in space (here, computer memory)_"
* Opções para iterar um `Stream` mais que 1x:
   * `Supplier<Stream<...>>` -- mas pode implicações em IO.
   * Guardar o resultado do `Stream` em memória e.g. `arr = str.toArray(...)` e posteriormente usar `Stream.of(arr)`.

## <a name="aula-17">Aula 17 - Spliterator e AbstractSpliterator</a>

* Como implementar uma operação sobre `Stream` que retorna um novo `Stream`?
   1. Implementar um iterador `=>` preferencialmente `Spliterator`
   2. Criar um stream a partir do iterador anterior com
      `StreamSupport.stream(…)`;
* Vantagens de `Spliterator`: 
   1. “_lower per-element access costs_”, Bryan Goetz
   2. `Stream` trabalha intrinsecamente com `Spliterator`, logo se usar
      `Iterator` implica ser convertido.
* Novo método em `Request`: `Stream<String> stream(String path)`
* Implementação de um iterador auxiliar `SpliteratorInputStream`
* **Exercício**: implementação de uma operação `collapse()` que junta elementos adjacentes iguais:
  * `static <T> Stream<T> collapse(Stream<T> src)`
* Implementação de um iterador auxiliar `SpliteratorCollapse`.
* `AbstractSpliterator` -- base para iteradores sem capacidade de processamento paralelo.


## <a name="aula-18">Aula 18 - Streams primitivos, `reduce()` e `collect()`</a>

* **Criação de Streams**:
    * método estático de `Stream`:  `<T> Stream<T> of(T... values)` -- stream de valores
    * método estático de `Stream`:  `<T> Stream<T> empty()`
    * método estático de `Arrays`:   `<T> Stream<T> stream(T[] array)`
    * método estático de `Arrays`:   sobrecarga para cada tipo primitivo e.g. ` IntStream stream(int[] array)`
* Streams infinitas – streams de funções: 
   * `Stream<T> generate(Supplier<T> s)` -- e.g. aplicar ao MathRandom.
   * Existem versões que **evitam boxing** como: `IntStream::generate(IntSupplier)` 
   * ` Stream<T> iterate(T seed, final UnaryOperator<T> f)`
* _Numeric Streams_ (Cap. 5.6 Java 8 in Action)
   * **Cuidados na utilização de tipos primitivos e operações de boxing**
   * Especializações de `java.util.function` para tipos primitivos, e.g. `IntFunction`, `IntConsumer`, `IntPredicate`, etc.
   * Sobrecarga do método `map` para o tipo primitivo `int` -- `mapToInt()`
   * Streams de tipos primitivos: `IntStream`, `DoubleStream`, `LongStream`,
   * `mapToInt()` e `mapToObj()`

***

* Método `reduce()`
* Testar o `reduce()` para fazer `sum`
* `reduce(U, BiFunction<U, T, U>, BinaryOperator<U>)`
* papel do `combiner` na paralelização
* Análise de um caso de um `reduce()` com estado mutável patilhado.
* Realização de um `toList` através de um `reduce`:
  * `parallel().reduce(new LinkedList<Integer>(), (lst, curr) -> {...`
  * **resultados inconsistentes** !!!!
* `collect` -- _mutable reduction operation_
* Detalhe de `<R> R collect(Supplier<R>, BiConsumer<R,? super T>, BiConsumer<R,R>)`
* Evidenciar o facto de `collect` receber `Consumers` que retornam `void` e como tal pressupõem que actuam sobre os parâmetros recebidos.
* Utilização de `collect` com _method handles_ `.collect(ArrayList::new, List::add, List::addAll);`
* Método `<R,A> R collect(Collector<? super T,A,R> collector)`
* Interface `interface Collector<T, A, R>`
* Collectors de `java.util.stream.Collectors`:
   * `toList()`;
   * `counting()`
   * `maxBy()`
   * ` joining(CharSequence delimiter)`

## <a name="aula-21">Aula 21 - `Sequence` function</a>

* Implementação de uma nova interface `Sequence<T>` com métodos utilitários (`map`, `filter`, etc) sobre sequências de elementos:
   1. método de iteração abstracto: ` boolean tryAdvance(Consumer< T> action)`
   2. métodos estáticos: `of(T...values)`, `generate(Supplier<T>)` e `of(Stream<T> values)`, 
   3. métodos default: `map()` e `limit()`
* _To DO_: 
  * Conversão de `Stream` `---->` `Sequence` com `src.spliterator()::tryAdvance`
  * Implementar em `Sequence` `reduce(T seed, BinaryOperator<T> acc)`
  * Implementar em `Sequence` `reduce(U seed, BiFunction<U, T, U> acc)`

## <a name="aula-25">Aula 25 - Asycnhronous Programming</a>

* **Código da aula**: https://github.com/javasync/idioms
* Distinção entre Concorrência `!=` Paralelismo
* Programação assíncrona `=>` objectivo: **NÃO Bloquear**
* **Partilha de estado mutável** => sincronização (FORA do âmbito de MPD)
* Evitar **Partilha de estado mutável**
*** 
* Exercício: contar o número de total de linhas de uma sequência de ficheiros.
* `java.io`
* `java.nio.Files` -- **Atenção** tem API bloqueante
* `Files.lines(path).count()` -- bloqueante
* Modelo de chamada síncrono
* **Versão 0**: execução sequencial da contabilização do número de linhas de vários ficheiros.
* **Versão 1**: paralelização através da criação explícita de instâncias de `Thread`
* API de `Thread`: `Thread(Runnable)`, `start()` e `join()`.
* **Versão 1**: !!! _Overhead_ na manipulação explícita de _Threads_ !!!
* **Versão 2**: Utilização de um _Thread Pool_ (e.g. `ExecutorService`).
* Distinção entre _Thread_ `!=` _Task_ (processamento `!=` trabalho)
* API de `ExecutorService`: `Future<T> submit(Callable<T>)`; `T get()` de `Future<T>`

## <a name="aula-26">Aula 26 - CompletableFuture (Cap 15.4 -- Java 8 in Action)</a>

* **Código da aula**: https://github.com/javasync/idioms
* **Versão 3**: Utilização de uma API de IO Assíncrona, e.g. `AsyncFiles` (https://github.com/javasync/AsyncFileRw)
* API de `AsyncFiles`: `readAll(String,  BiConsumer<Throwable, String>)`
* Usar API Assíncrona `=>` implementar API Assíncrona
* !!!! **NÃO bloquear** !!!! `=>` evitar `.get()` ou `.join()`
* Desenho de uma API assíncrona para o `countLines`: 
  * `void countLines(BiConsumer<Throwable, Integer> callback, String...paths)`
* **Modelo de chamada Assíncrono**
* Abordagens de chamada assíncrona:
   1. [Callback](https://en.wikipedia.org/wiki/Callback_(computer_programming)) e.g. node.js
   2. [Promises](https://en.wikipedia.org/wiki/Futures_and_promises), e.g. .net `<=> Task`, Java `<=> CompletableFuture`
   3. [`async`, `await`](https://en.wikipedia.org/wiki/Await)
***
* ` CompletableFuture<T>` implementação em Java do conceito de promise.
* !!!ALERTA!!!! NÃO bloquear na obtenção da resposta : `Response resp = whenResponse.join()`
* _Tell don’t Ask_
* _Promise_:
   * Contentor de um resultado
   * **Continuações** permitem especificar _”o que fazer”_ quando o resultado está completo
* Utilização de continuações para manipular subsequentes transformações do resultado do `CompletableFuture<T>`
* Correspondência entre as operações de `Stream` e de `CompletableFuture`:
  * `map(T --> R)` --- `thenApply(T --> R)`
  * `flatMap(T --> Stream<R>)` --- `thenCompose(T --> CF<R>)`
  * `peek(T --> void)` --- `whenComplete((T, Exception) --> void)`
  * `zip(Stream<R>, (T, R) -> U)` --- `thenCombine(CF<R>, (T,R) -> U)`
  * `forEach(T --> void)` --- `thenAccept(T --> void)`

## <a name="aula-27">Aula 27 - CompletableFuture (Cap 16)</a>

* Utilização do `.thenAccept(n -> assertEquals(...))` no teste unitário para avaliar o resultado do CF
* !!!! **ALERTA** necessidade do `join()` a seguir ao `thenAccept()` no teste unitario.
* Analogia do `thenAccept(Consumer<T>)` com o `forEach(Consumer<T>)` de `Stream`
* Alternativa: `countLines(String...paths)` por via do `allOf()`:
  * `allOf​(CompletableFuture<?>... cfs): CompletableFuture<Void>`
  * !!!! Limitação: `CompletableFuture<Void>`
  * necessidade de fazer `join()`
  * Utilização de `thenApply` para transformar `CF<void> --> CF<Integer>`
***
* Pedido HTTP assíncrono em Java com a biblioteca `AsyncHttpClient`:
```java
    CompletableFuture<Response> whenResponse = asyncHttpClient
            .prepareGet(path)
            .addHeader("...", "...")
            .execute()
            .toCompletableFuture();
```
* Implementação de `countLinesFromUrls(String...urls)`
* Implementação de `fetchAndCountLines(String url)`
  * `AsyncHttpClient` como `AutoCloseable` `=>` libertar recursos (i.e. `close()`)
  * !!! **Problema** da impossibilidade de utilização de `try` _with resources_:
     * Execução assíncrona da continuação `.thenApply(Response::getResponseBody)`
  * `.thenApply(body -> { close(ahc); return body; })` `<=>` `whenComplete(... -> close(ahc))`
  * Analogia com o `peek` de `Stream`.

## <a name="aula-28">Aula 28 - Modelo de domínio assíncrono</a>

* Pedido HTTP para o URL dado por cada ficheiro presente numa pasta:
  * `countLinesFromUrlsInFiles(folder)`
* Composição de resultados obtidos de `AsyncFiles` com `HttpAsyncClient`
* `thenCompose(Function<T, CF<R>): CF<R>`
* Analogia entre o `thenCompose()` e o `flatMap()`
***
* Implementação de `WeatherWebApi` com API Assíncrona usando `AsyncHttpClient`.
* Passagem de _return type_ de `Stream<WeatherInfo>` para `CompletableFuture<Stream<WeatherInfo>>`.
* !!! **Problema** na reutilização do `Stream<WeatherInfo>`
* Alteração de _return type_ para `CompletableFuture<List<WeatherInfo>>`

## <a name="aula-29">Aula 29 - Reactive Streams Intro (Cap 17.1)</a>

* _Reactive Streams_:
  1. _Streams_
  2. _potentially unbounded_
  3. Assíncronas
  4. _Nonblocking  backpressure_
* _composing asynchronous and event-based programs using observable collections_
* História:
  1. 2009 [.Net Reactive Extensions](https://github.com/dotnet/reactive). Um dos autores [Erik Meijer](https://en.wikipedia.org/wiki/Erik_Meijer_(computer_scientist)).
  2. 2013 [ReactiveX](http://reactivex.io/) suporte para Java, Js, Scala, etc
  3. 2013 envolvimento da Netflix, Pivotal, Lightbend, entre outras.
  4. 2013 Bibliotecas alternativas: Akka, Play, Reactor, Vert.X, etc.
  5. 2015 Standard integrante do JDK 9 `java.util.concurrent.Flow`.
* Baseado no padrão _publish-subscribe_ (_observer_ ou _listener_ no Android ).
* Revisão do padrão de desenho `Observer`
* Exemplo do `OnClickListener`
***
* `AsyncHttpRx.countLinesFromUrlsInFiles(folder)` - usando um `Publisher<String>` com as linhas de cada ficheiro.

## <a name="aula-30">Aula 30 - Modelo de domínio Reactivo</a>

* **worldweatheronline**: _the enddate parameter must have the same month and
  year as the date parameter._
* **Exercício**: 
  * dado um intervalo de datas que inclui vários meses, repartir em
    sub-intervalos distintos para cada um dos meses.
  * juntar num único `Observable<WeatherInfo>` o histórico de informações
    climatéricas de todos os sub-intervalos anteriores.
  * Implementar em `WeatherService` num método `Observable<WeatherInfo> pastWeather(...)`
* `CompletableFuture<List<WeatherInfo>>`
  * Resultado **assíncrono** de uma **sequência** de objectos `WeatherInfo`
  * _asynchronous stream_ `<=>` `Publisher` ou `Observable`
* **!!! ATENÇÃO !!!!**: `fromFuture()` de `Observable` é bloqueante.
* Passagem de `CompletableFuture<List<WeatherInfo>>` para: `Observable<WeatherInfo>`

```java
Observable.create(subscriber -> cf
    .thenAccept(item -> {
        subscriber.onNext(item);
        subscriber.onComplete();
    })
    .exceptionally(err -> {
        subscriber.onError(err);
        return null;
    }));
```

## <a name="aula-33">Aula 33 - Reactive Web App</a>

* Aplicação Web:
  * **Rota**: Associação  entre _path_ e _handler_
  * _handler_:
    1. Extrai parametros do pedido HTTP e passa-os ao serviço.
    2. Transforma o retorno do serviço em HTML e envia resposta HTTP.
* Passagem de parâmetros/dados por:
   1. _query-string_ 
   3. _path parameters_
   3. corpo do pedido
***
* Utilização do [Javalin](https://javalin.io/) para construção de uma aplicação Web com handlers assíncronos.


## <a name="aula-36">Aula 36 - Reactive Streams (Cap 17.1, 17.2.1 e 17.2.2)</a>

* **_Backpressure_** - possibilidade de o _subscriber_ dizer ao _publisher_
  (produtor de eventos) quantos eventos quer receber.
* Objectivo: o _publisher_ não "esmagar" o _subscriber_ (_observer_ ou _listener_)
* Detalhes das interfaces incluidas em `java.util.concurrent.Flow`:
  * `Publisher<T>`
  * `Subscription`
  * `Subscriber<T>`
* Implementação de um exemplo de geração aleatóra de temperaturas para uma cidade.
* _Adding an Executor to the TempSubscription_

## <a name="aula-39">Aula 39 - Exercícios</a>

### Exercicio 1

Considere a utilização da função `attempt()` do exemplo da coluna 2 equivalente à utilização da coluna 1:

<table>
<tr>
<td>

```java
try {
  int val = 3 / 0;
  System.out.println("Result is: " + val);
} catch(Exception e) {
  System.out.println("Don't do it!!!!");
}
```

</td>
<td>

```java
attempt(() -> 3 / 0, (err, val) -> {
  if(err != null)
    System.out.println("Don't do it!!!!");
  else
    System.out.println("Result is: " + val);
});
```

</td>
</tr>
</table>

Responda as questões seguintes sem estar comprometido com a expressão `3 / 0`, que
é apenas um exemplo. Ou seja, `attempt()` deve receber qualquer tipo de lambda sem
parâmetros e um valor de retorno.

1. [1] Escreva a assinatura completa da função `attempt()` incluindo tipo de retorno.
2. [1] Implemente a função `attempt()` de acordo com os requisitos apresentados.


### Exercicio 2

<table>
<tr>
<td>

```java
public interface Query<T>{
    boolean tryAdvance(Consumer<T> action);

    public static <T> Query<T> of(T...src) {
        int[] idx = {0};
        return cons -> {
            if(idx[0] >= src.length) return false;
            cons.accept(src[idx[0]]);
            return idx[0]++ < src.length;
        };
    }
    public default void forEach(Consumer<T> cons) {
        while(tryAdvance(cons)){}
    }
}
```

</td>
<td>

```
// Exemplo de utilização:
 
Query
  .of(23, 43, 47, 12, 2)
  .forEach(out::println);
 
// Exemplo de output:

// 23
// 43
// 47
// 12
// 2
```

</td>
</tr>
</table>

Dada a definição da interface `Query` implemente:
1. o método default  `repeat` que retorna uma nova sequência onde cada elemento é repetido 
   o número de vezes passado a `repeat`. Exemplo: 
```java
Query
  .of("g", "a", "p")
  .repeat(4)
  .forEach(c -> out.print(c + ", "));

> g, g, g, g, a, a, a, a, p, p, p, p,
```
2. o método default  `window` que retorna uma nova sequência de subsequências de
   dimensão igual ou menor a size.  Exemplo: 
```java
Query
  .of("g", "a", "p", "o", "f", "f", "m", "a")
  .window(3)
  .forEach(q -> {
    q.forEach(l -> out.print(l));
	out.println();
  });
  
> gap
> off
> ma
```

### Exercicio 3

Na implementação dos métodos seguintes não pode bloquear, não pode usar
`join()`, `get()` e nem `allOf()` de `CompletableFuture`.

1. Implemente o método `all` que retorna um novo `CompletableFuture` que é
   completado com true se todos os resultados dos `CompletableFuture` de `cfs`
   satisfizerem o predicado `p`.
```java
static <T> CompletableFuture<Boolean> all(Stream<CompletableFuture<T>> cfs, Predicate<T> p)
```
2. Complete o método `first` que retorna um novo `CompletableFuture` com
   o resultado do primeiro `CompletableFuture` que satisfaça o predicado `p`.
```java
static <T> CompletableFuture<T> first(Stream<CompletableFuture<T>> cfs, Predicate<T> p)
```