# Descripción y Estructura de la librería `libros.h`

La directiva `#ifndef` junto con `#define` y `#endif` se utiliza para evitar la inclusión múltiple de un archivo de encabezado en C++. 
Esto se conoce como guardas de inclusión.

```cpp
#ifndef LIBROS_H
#define LIBROS_H

#endif 
```

## ¿Cómo funcionan las guardas de inclusión?
`#ifndef LIBROS_H`: Verifica si `LIBROS_H` no está definido. Si no está definido, el compilador procede a la siguiente línea. 
Si ya está definido, el compilador salta todo el contenido hasta el `#endif`.

`#define LIBROS_H`: Define `LIBROS_H` para indicar que este archivo de encabezado ya ha sido incluido.
Contenido del encabezado: Contiene las declaraciones de las funciones, estructuras,
y cualquier otro contenido que se quiera incluir solo una vez.

`#endif`: Marca el final del bloque condicional iniciado por `#ifndef`.

### Beneficios

Evita definiciones múltiples: Si un archivo de encabezado es incluido más de una vez en diferentes partes del programa, 
las guardas de inclusión aseguran que su contenido solo se incluya una vez, evitando errores de redefinición.

Mejora la eficiencia: Reduce la cantidad de código que el compilador debe procesar, lo que puede hacer que la compilación sea más rápida.

## Librerías 

`using namespace std` se declara para utilizar `cout` y `cin`.

```cpp
#include <string>
#include <vector>

using namespace std;
```

## `Struct` de Libros para el formulario

```cpp
struct Libro {
    string titulo;
    string autor;
    string genero;
    int anio_publicacion;
    string estatus;
};
```
## Declaración de Funciones 

```cpp
void mostrar(const vector<Libro>& libros);
void ingresarLibros(vector<Libro>& libros);
void buscarLibro(const vector<Libro>& libros);
void actualizarInformacion(vector<Libro>& libros);
void descripcion();
void pausa();
void menu(vector<Libro>& libros);
```

La expresión `const vector<Libro>& libros` es una declaración de un parámetro de una función en C++. Desglose para entender cada parte:

`const`: Esto indica que los objetos en el vector no pueden ser modificados. La función no tiene permitido cambiar los elementos del `vector`.

`vector<Libro>`: Esto declara un vector que almacena objetos de tipo Libro. Un vector es una colección dinámica en C++ que puede cambiar de tamaño automáticamente y proporciona acceso secuencial a sus elementos.

`&`: Esto significa que el vector es pasado por referencia. Pasar por referencia permite que la función acceda directamente al vector original, sin crear una copia del mismo. Esto es más eficiente en términos de memoria y tiempo, especialmente para colecciones grandes.

`libros`: Este es el nombre del parámetro, que será utilizado dentro de la función para referirse al vector de Libro que se le pasa a la función.

En conjunto, `const vector<Libro>& libros` declara un parámetro que es una referencia constante a un vector de objetos Libro. Esto significa que la función que recibe este parámetro puede leer los elementos del vector, pero no puede modificar ni los elementos del vector ni el vector mismo.

## Librería `libros.h`
El código es se encuentra en el archivo de librería `libros.h`

```cpp
#ifndef LIBROS_H
#define LIBROS_H

#include <string>
#include <vector>

using namespace std;

struct Libro {
    string titulo;
    string autor;
    string genero;
    int anio_publicacion;
    string estatus;
};

void mostrar(const vector<Libro>& libros);
void ingresarLibros(vector<Libro>& libros);
void buscarLibro(const vector<Libro>& libros);
void actualizarInformacion(vector<Libro>& libros);
void descripcion();
void pausa();
void menu(vector<Libro>& libros);

#endif // LIBROS_H
```