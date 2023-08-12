outlined here are some basic functions defined in the lib header


***
## indexInTemplate

```cpp
template <int N, typename... Ts>
 using indexInTemplate = typename std::tuple_element<N, std::tuple<Ts...>>::type;
```

***
## packSize
```cpp
packSize
template <typename... T>
    constexpr size_t packSize()
```
***
