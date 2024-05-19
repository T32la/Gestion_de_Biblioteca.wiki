# Estructura y Descripción de `main.cpp`

## Librerías

```cpp
#include <iostream>
#include <string>
#include <vector>
#include "libros.h"

using namespace std;
```
 
## Variables Globales

```cpp
// Variables Globales
string h = "\t";  // Tabulador horizontal
string v = "\v";  // Tabulador Vertical
```

## Funciones

### `mostrar`

La función `mostrar` no retorna algún valor. Su función es recorre con un `for` el `vector<libro> libros`. Al recorrer, muestre los datos de los libros.
```cpp
void mostrar(const vector<Libro>& libros) {
    for (int i = 0; i < libros.size(); i++) {
        cout << endl << h << i << ". " << libros[i].titulo << h
             << libros[i].autor << h << libros[i].genero << h << libros[i].anio_publicacion << h << libros[i].estatus << endl;
    }
}
```

### `ingresarLibros`
La función `ingresarLibors` no retorna datos, es el formulario para ingresar los libros al Sistema de Gestión de Biblioteca. Al principio, pregunta por el número de libros a ingresar. Con un `for` recorremos el formulario. Obtenemos los datos con `getline(cin, libro.titulo)` para ingresar la información que se requiere. Con `push_back();` enviamos los datos al `vector<Libro> libros`.

```cpp
  void ingresarLibros(vector<Libro>& libros) {
    int num;
    cout << h << "Ingresar libros" << endl;
    cout << h << "¿Cuantos libros deseas ingresar?: ";
    cin >> num;
    cin.ignore();
    for (int i = 1; i <= num; i++) {
        Libro libro;
        cout << h << "Ingresa el Titulo del Libro: ";
        getline(cin, libro.titulo);
        cout << h << "Ingresa el Nombre del Autor: ";
        getline(cin, libro.autor);
        cout << h << "Ingresa el Genero del Libro: ";
        getline(cin, libro.genero);
        cout << h << "Ingresa el Anio de Publicacion del Libro: ";
        cin >> libro.anio_publicacion;
        cin.ignore();
        cout << h << "Ingresa el estatus del Libro: ";
        getline(cin, libro.estatus);
        libros.push_back(libro);
    }
    pausa();
}
```

### `buscarLibro` 

La función `buscarLibro()` se encarga de buscar los libros por `titulo` y `genero`. Cuenta con un validador, cuando se ingresa por teclado un dato diferente nuestra el mensaje `Opcion no valida`. Además, cuenta con un formulario de retorno, continuar con la búsqueda `si/no`. Según, la opción que seleccionada se ejecutara.

```cpp
void buscarLibro(const vector<Libro>& libros) {
    string buscar, op_buscar;
    cout << "Buscar libro: " << endl;
    while (true) {
        cout << endl << h << "¿Buscar por titulo o por genero? (titulo | genero): " << endl;
        cout << h; cin >> op_buscar;
        cin.ignore();
        if (op_buscar == "titulo") {
            cout << h << "Ingrese el titulo del libro: ";
            cout << h; getline(cin, buscar);
            for (const auto& libro : libros) {
                if (libro.titulo == buscar) {
                    cout << h << libro.titulo << h << libro.autor << h << libro.genero << h << libro.anio_publicacion << h << libro.estatus << endl;
                }
            }
        }
        else {
            cout << h << "Opcion no valida." << endl;
        }
        
		if (op_buscar == "genero") {
            cout << h << "Ingrese el genero del libro: ";
            cout << h; getline(cin, buscar);
            for (const auto& libro : libros) {
                if (libro.genero == buscar) {
                    cout << h << libro.titulo << h << libro.autor << h << libro.genero << h << libro.anio_publicacion << h << libro.estatus << endl;
                }
            }
        } else {
            cout << h << "Opcion no valida." << endl;
        }
        cout << endl << "¿Deseas realizar otra busqueda? (si/no): ";
        string respuesta;
        cout << h; cin >> respuesta;
        cin.ignore();
        if (respuesta != "si") {
            break;
        }
    }
    pausa();
}
```

#### 1. Iteración Tradicional con Índices

```cpp
for (int i = 0; i < libros.size(); i++) {
    cout << libros[i].titulo << endl;
}
```

#### 2. Iteración con Rango Basado en For
```cpp
Copy code
for (const auto& libro : libros) {
    cout << libro.titulo << endl;
}
```

#### Diferencias y Recomendaciones

**Iteración Tradicional con Índices**

- **Control total:** Puedes acceder al índice y usarlo para otras operaciones.
- **Compatible con cualquier contenedor:** Funciona con cualquier tipo de contenedor, incluyendo aquellos que no son estándar.
- **Más verboso:** Requiere más código y es más propenso a errores fuera de rango si no se maneja correctamente.

**Iteración con Rango Basado en `For`**

- **Simplicidad:** Menos código y más legible.
- **Seguridad:** Menos propenso a errores de índice fuera de rango.
- **Automática:** El tipo de elemento se deduce automáticamente con auto.
- **Const-correctness:** Usar `const auto&` asegura que los elementos no se modificarán dentro del bucle.

###### ¿Cuál es recomendable y por qué?

**Iteración con Rango Basado en `For`** es más recomendable en la mayoría de los casos debido a su simplicidad y seguridad. Es especialmente útil cuando solo necesitas leer o procesar cada elemento del contenedor sin modificarlo.

**Iteración Tradicional con Índices** es útil cuando necesitas el índice por alguna razón, como acceder a elementos en posiciones específicas o realizar operaciones adicionales con el índice.
