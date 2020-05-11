## <a name="tpc-01">TPC 01 - Realizar um teste unitário para o método `search()`</a> ##

Adicionar a [WeatherWebApiTest.java](https://github.com/isel-leic-mpd/mpd-2020-i41n/blob/master/aula02/src/test/java/pt/isel/mpd/WeatherWebApiTest.java)
um teste unitário para `search()`.

## <a name="tpc-02">TPC 04 - Teste unitário para o `search`</a> ##

Realize um teste unitário para validar o funcionamento do método `search()` de `WeatherWebApi`.

## <a name="tpc-03">TPC 03 - Completar a implementação de `LazyQueries`</a> ##

Implementar o método `filter()` de `LazyQueries` de forma _lazy_ e fazer um teste unitário para essa operação.

## <a name="tpc-04">TPC 04 - Implemente `distinct`, `concat` e `interleave` em `LazyQueries`</a> ##

Implemente os seguintes métodos lazy e respectivos testes unitários:

1. `public static <T> Iterable<T> distinct(Iterable<T> src)` -- retorna uma nova sequência com os elementos de `src` sem repetições (segundo o `equals`)
1. `public static <T> Iterable<T> concat(Iterable<T> src, Iterable<T> other)` -- retorna uma nova sequência com os elementos de `src` seguidos dos elementos de `other`
1. `public static <T> Iterable<T> interleave(Iterable<T> src, Iterable<T> other)` -- retorna uma nova sequência com os elementos de `src` intercalados com os elementos de `other`

## <a name="tpc-05">TPC 05 - Corrigir o `pastWeather` de WeatherRestful</a> ##

1. Corrigir o método `pastWeather` de `WeatherRestful` para que passe a aceder à Web API Restful
em vez de obter os dados em CSV.
2. Criar os `resources` necessários para que o teste unitário `WeatherServiceTest` `testPastWeatherOfFaroCity`
passe a funcionar com o `MockRequest`.

## <a name="tpc-06">TPC 06 - Implementar a operação `collapse()` para `Stream` por via de `Spliterator`</a> ##

Concluir a implementação da operação `Stream<T> collapse(Stream<T> src)` através do
iterador auxiliar `SpliteratorCollapse`.
Realizar um teste unitário que valide o método `collapse()`.

## <a name="tpc-07">TPC 07 - CompletableFuture</a> ##

Completar a implementação de `countLinesFromUrlsInFiles`:

```java
/**
 * folder --->* file ---->* urls
 * Each file has a Url per line.
 */
public static CompletableFuture<Integer> countLinesFromUrlsInFiles(String folder) {
    return Files
        .walk(Paths.get(folder))  // Stream<String>
        .map(AsyncFiles::readAll) // Stream<CF<String>>
        .map(cf -> cf.then....(body -> 0 /* split per lines ---> countLinesFromUrls */))
        .reduce((p, c) -> p.thenCombine(c, Integer::sum))
        .get();
}
```