**Aulas**:
* _26-02-2020_ - [Aula 01 - Apresentação](#aula-01)
* _02-03-2020_ - [Aula 02 - _Domain_](#aula-02)
* _04-03-2020_ - [Aula 03 - PD Strategy e Injecção de Dependências](#aula-03)
* _04-03-2020_ - [Aula 04 - PD Template Method; Queries naif; _Behavior Parameterization_ (Cap 2 -- Modern Java in Action)](#aula-04)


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


