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
## contains
```cpp
template <typename T, typename... Ts>
    constexpr bool contains()
```
***
## checkForGLErrors
```cpp
void checkForGLErrors(const char *file, int line);
```
***
## makeVertexArr
```cpp
std::vector<aml::Vert3> makeVertexArr(std::vector<glm::vec3> &posArray, std::vector<glm::vec3> &colorArray);

```
***
## stopAml
```cpp
void stopAml();
```
***
## makeGLWindow
```cpp
GLFWwindow *makeGLWindow(size_t width, size_t height, const char *name);
```
***
## systemTime
```cpp
double systemTime();
```
