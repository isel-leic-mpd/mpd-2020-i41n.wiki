
## Instituto Superior de Engenharia de Lisboa
### Licenciatura em Engenharia Informática e de Computadores
### Modelação e Padrões de Desenho– Semestre de Verão – 2019/2020

### Época Especial

**Objectivos**: Prática com funções de primeira classe, expressões lambda,
funções de ordem superior,`Stream<T>`, `CompletableFuture<T>` e API assíncrona.

**Data limite de entrega**: ~~7 de Setembro de 2020~~ 27 de Setembro de 2020

**Data limite de inscrição** em época especial até dia **18 de Setembro de 2020** (serviços académicos)

**NOTA**:

1. A solução entregue deve incluir **todos os testes unitários necessários** para validar o correcto funcionamento das funcionalidades pedidas.
2. **Não** poderá criar ou usar explicitamente fios de execução (i.e. `Thread`), **nem **por diferimento de tarefas (i.e.` CompletableFuture.supplyAsync(...)`) nem através de qualquer outro meio.
3. **Não** poderá bloquear sobre o resultado das computações assíncronas (i.e.` .join()` ou `.get()`) com excepção aos testes unitários.

## Parte 1

Implemente a biblioteca `movasync `que disponibiliza informação detalhada sobre filmes. Os dados são obtidos a partir de uma API RESTful: [https://api.themoviedb.org](https://api.themoviedb.org). O modelo de domínio é formado pelas entidades: `SearchItem`, `Movie`, `Credit `e `Person `e obedece à especificação apresentada no diagrama de classes da Figura.


![alt_text](images/image1.png "image_tooltip")

As relações entre as entidades de domínio devem ser mantidas de forma assíncrona através de `CompletableFuture` ou `Observable` (RxJava).

As informações da fonte de dados são obtidas a partir dos seguintes _endpoints_ da API RESTful [https://api.themoviedb.org](https://api.themoviedb.org):



*   <code><em>[https://developers.themoviedb.org/3/search/search-movies](https://developers.themoviedb.org/3/search/search-movies)</em></code>
*   <code>[https://developers.themoviedb.org/3/movies](https://developers.themoviedb.org/3/movies)</code>
*   <code>[https://developers.themoviedb.org/3/movies/get-movie-credits](https://developers.themoviedb.org/3/movies/get-movie-credits)</code>
*   <code><em>[https://developers.themoviedb.org/3/people](https://developers.themoviedb.org/3/people)</em></code>

Implemente uma classe <code>MovWebApi </code>responsável por realizar os pedidos à Web API e converter os resultados automaticamente através biblioteca Gson para instâncias de classes pré-definidas (DTOs).

Deve ainda implementar uma classe MovService responsável por orquestrar os pedidos à Web API e relações entre entidades de domínio.

A entidade `SearchItem` representa um resultado da pesquisa de um filme e `Movie` tem informação detalhada do respectivo filme. A classe `Credit` tanto pode identificar uma personagem (“**_cast”_**) como também um realizador, produtor, ou outro, (a equipa “**_crew_**” que trabalhou nesse filme) usando neste caso os campos: `department` e `job.`

Os dois arrays obtidos de `MovWebApi`: `cast` e `crew`, devem ser juntos por `MovService` numa única sequência de `Credit` (i.e. `Observable<Credit>`). Repare que algumas pessoas aparecem simultaneamente nos dois _arrays_ (`cast` e `crew`) devendo ser “fundidas” num mesmo objecto `Credit`. Por exemplo, no filme Good Will Hunting (O Bom Rebelde) Matt Damon parece como actor (cast) e como argumentista (`crew` com `job: "Writer"`), devendo constar uma única vez na sequência numa instância de `Credit` com: `"id": 1892, "character": "Will Hunting", "department": "Writing", "job": "Writer", "name": "Matt Damon"`.

Assuma que a mesma pessoa não consta mais que uma vez em `cast` e `crew`.

## Parte 2

Implemente uma aplicação Web usando a tecnologia [VertX](https://vertx.io/docs/vertx-web/java/#_using_vert_x_web) ou [Javalin](https://javalin.io/) com _handlers_ assíncronos. A aplicação deve disponibilizar as seguintes páginas:



1. Listagem de filmes com um determinado nome recebido por _query-string_. Cada filme tem um _link_ para a sua página de detalhes. 
2. Detalhes de um filme incluindo um _link_ para a página de listagem de créditos desse filme.
3. Listagem dos créditos de um filme. Cada crédito tem um _link_ para os detalhes dessa pessoa.
4. Detalhes de uma pessoa incluindo um link para a página de listagem de filmes dessa pessoa.
5. Listagem de filmes de uma pessoa.

As páginas anteriores são acessíveis através dos seguintes caminhos (_paths_):

1. `/movies?name=… `
2. `/movies/:id`
3. `/movies/:id/credits`
4. `/person/id`
5. `/person/id/movies`

A aplicação web nunca poderá bloquear (não fazer `join()` e nem `get()`) na obtenção de um resultado de um `CompletableFuture` e nem de `Observable`.

As páginas de listagens devem ser retornadas no corpo da reposta HTTP em modo _chunked_ (`response.setChunked(true)`). 
