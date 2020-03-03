**Aulas**:
* _26-02-2020_ - [Aula 01 - Apresentação](#aula-01)
* _02-03-2020_ - [Aula 02 - _Domain_](#aula-02)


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