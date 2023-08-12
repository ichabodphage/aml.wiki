outlined here are some basic functions defined in the lib header

```template <int N, typename... Ts>
    using indexInTemplate = typename std::tuple_element<N, std::tuple<Ts...>>::type;
```