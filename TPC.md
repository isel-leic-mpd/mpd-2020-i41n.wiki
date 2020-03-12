## <a name="tpc-01">TPC 01 - Realizar um teste unitário para o método `search()`</a> ##

Adicionar a [WeatherWebApiTest.java](https://github.com/isel-leic-mpd/mpd-2020-i41n/blob/master/aula02/src/test/java/pt/isel/mpd/WeatherWebApiTest.java)
um teste unitário para `search()`.

## <a name="tpc-02">TPC 02 - Completar a implementação de `LazyQueries`</a> ##

Implementar o método `filter()` de `LazyQueries` de forma _lazy_ e fazer um teste unitário para essa operação.

## <a name="tpc-02">TPC 03 - Implemente `distinct`, `concat` e `interleave` em `LazyQueries`</a> ##

Implemente os seguintes métodos lazy e respectivos testes unitários:

1. `public static <T> Iterable<T> distinct(Iterable<T> src)` -- retorna uma nova sequência com os elementos de `src` sem repetições (segundo o `equals`)
1. `public static <T> Iterable<T> concat(Iterable<T> src, Iterable<T> other)` -- retorna uma nova sequência com os elementos de `src` seguidos dos elementos de `other`

1. `public static <T> Iterable<T> interleave(Iterable<T> src, Iterable<T> other)` -- retorna uma nova sequência com os elementos de `src` intercalados com os elementos de `other`
