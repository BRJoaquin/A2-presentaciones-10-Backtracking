---
theme: seriph
background: https://cdn.jsdelivr.net/gh/slidevjs/slidev-covers@main/static/d34DtRp1bqo.webp
title: Backtracking
info: |
  ## Presentación sobre Backtracking
  Explicación detallada de la técnica, ejemplos, casos de uso y template general.
class: text-center
highlighter: shiki
drawings:
  persist: false
transition: slide-left
lineNumbers: true
mdc: true
---

# Backtracking

Técnica de diseño de algoritmos para explorar soluciones mediante búsqueda sistemática y retroceso.

---

# ¿Qué es Backtracking?

Definición y características principales

**Backtracking** es una técnica que construye candidatos a la solución **paso a paso** de forma incremental. Explora únicamente aquellos caminos que puedan llevar a soluciones válidas o mejores, retrocediendo (_backtrack_) tan pronto como detecta que un camino no puede completarse a una solución.

**¿Qué tipos de problemas resuelve?**

- **Encontrar una solución** (problemas de decisión)
- **Encontrar todas las soluciones** (problemas de enumeración)
- **Encontrar la mejor solución** (problemas de optimización)
- **Encontrar todas las mejores** (problemas de optimización + enumeración)

> 💡 **Nota**: Backtracking es típico para problemas **NP** (problemas donde verificar una solución es rápido, pero encontrarla puede ser muy costoso).

---
layout: two-cols
---

# Tipos de Problemas
Clasificación según lo que buscamos

<v-click>

## 🎯 Problema de decisión
Buscar **una** solución factible.

**Ejemplo**: Quiero un camino de A a B

</v-click>

<v-click>

## 🏆 Problema de optimización
Buscar **la mejor** solución.

**Ejemplo**: Quiero el camino más corto de A a B

</v-click>

::right::

<v-click>

## 📋 Problema de enumeración
Encontrar **todas** las soluciones factibles.

**Ejemplo**: Quiero saber todas las formas de llegar de A a B

</v-click>

<v-click>

## 🎖️ Optimización + Enumeración
Buscar **todas las mejores** soluciones.

**Ejemplo**: Quiero todas las formas más cortas de llegar de A a B

</v-click>

---
layout: quote
---

# "El retroceso es la esencia del Backtracking"

Backtracking = retroceder/deshacer pasos para probar nuevas combinaciones

---

# Backtracking vs Fuerza Bruta

Comparación de estrategias de búsqueda

<v-click>

**Diferencias principales:**

- **Generación de soluciones**:
  - **BT**: Genera soluciones de forma **incremental**
  - **FB**: Genera una solución **completa** y luego la evalúa

</v-click>

<v-click>

- **Descarte de soluciones**:
  - **BT**: Descarta **apenas detecta** que no es solución
  - **FB**: Evalúa la solución completa antes de descartar

</v-click>

<v-click>

- **Eficiencia**:
  - **BT**: Más eficiente gracias al descarte temprano (poda)
  - **FB**: Explora todo el espacio de búsqueda

</v-click>

---

# Etapas del Backtracking

Proceso sistemático para construir soluciones

**5 pasos fundamentales:**

1. **Elección**: Seleccionar una opción/movimiento posible

2. **Validación**: Verificar si la opción es válida

3. **Acción**: Realizar la acción

4. **Recursión**: Llamar recursivamente para explorar el siguiente paso

5. **Deshacer**: Volver atrás (_backtrack_) para probar otras opciones

---

# Template General de Backtracking

Estructura base para implementar soluciones

<div class="overflow-y-auto max-h-96">

```cpp
// Funciones helper
bool esSolucion(/* parámetros de estado */) {
    // Verifica si llegamos a una solución
}

bool puedoAplicarMovimiento(/* estado, movimiento */) {
    // Valida si el movimiento es legal
}

void aplicarMovimiento(/* estado, movimiento */) {
    // Modifica el estado aplicando el movimiento
}

void deshacerMovimiento(/* estado, movimiento */) {
    // Revierte el movimiento (BACKTRACK!)
}

// Función principal de backtracking
void backtracking(/* estado actual, ... */) {
    if (esSolucion(/* estado */)) {
        // Procesar solución encontrada
    } else {
        // Para cada movimiento posible
        for (/* cada movimiento candidato */) {
            if (puedoAplicarMovimiento(/* estado, movimiento */)) {
                aplicarMovimiento(/* estado, movimiento */);
                backtracking(/* nuevo estado, ... */);
                deshacerMovimiento(/* estado, movimiento */);
            }
        }
    }
}
```

</div>

---

# Explicación del template

Componentes clave del algoritmo

- **esSolucion**: Verifica si el estado actual representa una solución completa

- **puedoAplicarMovimiento**: Valida si un movimiento es legal según las reglas del problema

- **aplicarMovimiento**: Modifica el estado aplicando el movimiento elegido (marca, actualiza, etc.)

- **deshacerMovimiento**: Revierte el estado al punto anterior - **esta es la esencia del backtracking**

- **for loop**: Itera sobre todos los movimientos/opciones posibles desde el estado actual

- **Recursión**: La llamada recursiva explora el siguiente nivel del árbol de búsqueda

> 💡 **Nota**: En problemas de optimización se agrega `puedoPodar()` para evitar explorar ramas que no pueden mejorar la solución

---

# ¿Dónde se usa Backtracking?

Aplicaciones prácticas de la técnica

**Problemas típicos:**

<v-clicks>

- 🏰 **N-Reinas** - Colocación sin conflictos (enumeración)
- 🐴 **Caballo** - Caminos óptimos en tablero (optimización)
- 🧩 **Sudoku** - Completar con restricciones (decisión)
- 🧭 **Laberintos** - Encontrar salidas y caminos (decisión/optimización)
- 🎒 **Mochila 0-1** - Maximizar valor con restricción de peso (optimización)

</v-clicks>

<v-click>

## 💡 Nota importante:
Backtracking se usa típicamente en **problemas NP**, donde no hay soluciones eficientes conocidas.

</v-click>

---

# Antes de arrancar cualquier ejercicio de BT

Análisis previo del problema

**Preguntas clave:**

<v-click>

1. **¿Qué tipo de ejercicio es?**
   - Decisión, optimización, enumeración o optimización-enumeración

</v-click>

<v-click>

2. **¿Cómo voy a representar la solución?**
   - Array, matriz, lista, conjunto, etc.

</v-click>

<v-click>

3. **De ser optimización: ¿existe alguna poda?**
   - ¿Puedo descartar ramas temprano?

</v-click>

<v-click>

4. **¿Existen restricciones ajenas a las reglas?**
   - Hacerlo en al menos K pasos, no pasar por ciertas celdas, etc.

</v-click>

---
layout: section
---

# Ejemplo: N-Reinas
El "Hola Mundo" del Backtracking

---

# N-Reinas

Problema clásico de enumeración

**Objetivo:**

Colocar **N reinas** en un tablero de **NxN** sin que se ataquen entre sí.

<v-click>

**Una reina amenaza a otra si está en:**

- ✅ La misma fila
- ✅ La misma columna
- ✅ La misma diagonal

</v-click>

<v-click>

**Estrategia:**

- Colocar una reina por **columna**
- Verificar que no haya conflictos con reinas anteriores
- Backtrack si no se puede colocar en ninguna fila

</v-click>

---

# Historia del Problema de las N-Reinas

Un problema con más de 175 años de historia

<v-click>

**1848**: Max Bezzel propone el problema de las 8 reinas

</v-click>

<v-click>

**1850**: Carl Friedrich Gauss se interesa en el problema y postula que existen **76 soluciones**

</v-click>

<v-click>

**1850**: Nauck encuentra que en realidad son **92 soluciones**

> 😅 _¡Hasta los grandes genios se equivocan!_

</v-click>

<v-click>

**1874**: Glaisher demuestra formalmente la existencia de las 92 soluciones

</v-click>

<v-click>

**Dato curioso**: Para n=1 existe Q(1)=1 solución, para n=2 y n=3 no hay soluciones, para n=4 hay 2 soluciones.

</v-click>

<v-click>

📚 **Referencias**: [PDF BUAP](https://www.cs.buap.mx/~zacarias/FZF/nreinas3.pdf) | [Simulador Interactivo](http://eightqueen.becher-sundstroem.de/) | [GeeksForGeeks](https://www.geeksforgeeks.org/n-queen-problem/) | [Visualizador USF](https://www.cs.usfca.edu/~galles/visualization/RecQueens.html)

</v-click>

--- 

# Código de N-Reinas

Implementación completa en C++

<div class="overflow-y-auto max-h-80 text-xs">

```cpp
#include "ListAdy.cpp"
#include <cassert>
#include <iostream>
#include <limits>
#include <string>
using namespace std;

bool esSolucion(int c, int n) { return c == n; }
void imprimirSolucion(int n, bool **reinas) {
  for (int f = 0; f < n; f++) {
    for (int c = 0; c < n; c++) {
      cout << "[";
      if (reinas[f][c]) {
        cout << "R";
      } else {
        cout << " ";
      }
      cout << "] ";
    }
    cout << endl;
  }
  cout << endl << endl;
}

bool esCoordenadaValida(int f, int c, int n) {
  return f >= 0 && c >= 0 && f < n && c < n;
}

bool puedoAplicarMovimiento(int filaCand, int colCand, int n,
                            bool **candidata) {
  // chequeo la horizontal
  int f = filaCand;
  int c = colCand;
  while (esCoordenadaValida(f, c, n)) {
    if (candidata[f][c]) {
      return false;
    }
    c--;
  }
  // chequea arriba - izquierda
  f = filaCand;
  c = colCand;
  while (esCoordenadaValida(f, c, n)) {
    if (candidata[f][c]) {
      return false;
    }
    c--;
    f--;
  }
  // chequea abajo - izquierda
  f = filaCand;
  c = colCand;
  while (esCoordenadaValida(f, c, n)) {
    if (candidata[f][c]) {
      return false;
    }
    c--;
    f++;
  }
  return true;
}

void aplicarMovimiento(int f, int c, bool **candidata) {
  candidata[f][c] = true;

}
void deshacerMovimiento(int f, int c, bool **candidata) {
  candidata[f][c] = false;
}

void n_reinas_bt(int colAc, int n, bool **candidata, int &cantSoluciones) {
  if (esSolucion(colAc, n)) {
    cantSoluciones++;
    // imprimirSolucion(n, candidata);
  } else {
    for (int filaAc = 0; filaAc < n; filaAc++) {
      if (puedoAplicarMovimiento(filaAc, colAc, n, candidata)) {
        aplicarMovimiento(filaAc, colAc, candidata);
        n_reinas_bt(colAc + 1, n, candidata, cantSoluciones);
        deshacerMovimiento(filaAc, colAc, candidata);
      }
    }
  }
}

void n_reinas_una_bt(int colAc, int n, bool **candidata, bool &exito) {
  if (!exito) {
    if (esSolucion(colAc, n)) {
      exito = true;
      imprimirSolucion(n, candidata);
    } else {
      for (int filaAc = 0; filaAc < n; filaAc++) {
        if (puedoAplicarMovimiento(filaAc, colAc, n, candidata)) {
          aplicarMovimiento(filaAc, colAc, candidata);
          n_reinas_una_bt(colAc + 1, n, candidata, exito);
          deshacerMovimiento(filaAc, colAc, candidata);
        }
      }
    }
  }
}

int n_reinas(int n) {
  bool **candidata = new bool *[n]();
  int cantSol = 0;
  for (int i = 0; i < n; i++) {
    candidata[i] = new bool[n]();
  }
  n_reinas_bt(0, n, candidata, cantSol);
  return cantSol;
}

void n_reinas_una(int n) {
  bool **candidata = new bool *[n]();
  for (int i = 0; i < n; i++) {
    candidata[i] = new bool[n]();
  }
  bool exito = false;
  n_reinas_una_bt(0, n, candidata, exito);
}
```

</div>

---
layout: section
---

# Ejemplo: Caballo
Problema de optimización en tablero de ajedrez

---

# Movimiento del Caballo

Reglas y estrategia de solución

**Objetivo:**

Encontrar el **camino más corto** para que un caballo de ajedrez llegue de una casilla inicial a una destino.

<v-click>

**Movimiento del caballo:**

- En forma de **"L"**: 2 casillas en una dirección y 1 en perpendicular
- Total: **8 movimientos posibles**

</v-click>

<v-click>

**Estrategia:**

- Explorar los 8 movimientos posibles
- **Poda**: Evitar caminos más largos que el mejor encontrado
- No repetir casillas visitadas

</v-click>

--- 

# Código de Caballo

Implementación con poda de optimización

<div class="overflow-y-auto max-h-80 text-xs">

```cpp
#include "ListImp.cpp"
#include <cassert>
#include <iostream>
#include <limits>
#include <string>
using namespace std;

#define N 8

bool esSolucion(int fAc, int cAc, int fDe, int cDes) {
  return fAc == fDe && cAc == cDes;
}

void imprimirSolucion(int **camino) {
  for (int f = 0; f < N; f++) {
    for (int c = 0; c < N; c++) {
      cout << "[";
      if (camino[f][c] == -1) {
        cout << "  ";
      } else if (camino[f][c] < 10) {
        cout << " " << camino[f][c];
      } else {
        cout << camino[f][c];
      }
      cout << "] ";
    }
    cout << endl;
  }
}

bool esCoordenadaValida(int f, int c) {
  return f < N && c < N && f >= 0 && c >= 0;
}

bool puedoAplicarMovimiento(int f, int c, int **candidata) {
  return esCoordenadaValida(f, c) &&
         candidata[f][c] == -1; // si es una cordenada valida y no pase
}

void aplicarMovimiento(int fCand, int cCand, int pasoActual,
                       int **caminoCandidato) {
  caminoCandidato[fCand][cCand] = pasoActual;
}

void deshacerMovimiento(int fCand, int cCand, int **caminoCandidato) {
  caminoCandidato[fCand][cCand] = -1;
}

bool esMejorSolucion(int pasosActual, int mejoresPasos) {
  return pasosActual < mejoresPasos;
}

bool esMejorOIgualSolucion(int pasosActual, int mejoresPasos) {
  return pasosActual <= mejoresPasos;
}

bool puedoPodar(int actual, int mejor) { return actual > mejor; }

int **clonarSolucion(int **origen) {
  int **duplicado = new int *[N]();
  for (int f = 0; f < N; f++) {
    duplicado[f] = new int[N]();
    for (int c = 0; c < N; c++) {
      duplicado[f][c] = origen[f][c];
    }
  }
  return duplicado;
}

void caballo_bt(int fAc, int cAc, int fDe, int cDe, int **caminoCandidato,
                int &mejorPasos, ListImp<int **> *&mejoresCaminos) {
  if (!puedoPodar(caminoCandidato[fAc][cAc], mejorPasos)) {
    if (esSolucion(fAc, cAc, fDe, cDe) &&
        esMejorOIgualSolucion(caminoCandidato[fAc][cAc], mejorPasos)) {
      if (esMejorSolucion(caminoCandidato[fAc][cAc], mejorPasos)) {
        mejoresCaminos->clear();
      }
      mejoresCaminos->insert(clonarSolucion(caminoCandidato));
      mejorPasos = caminoCandidato[fAc][cAc];
    } else {
      int dFila[8] = {2, 1, -1, -2, -2, -1, 2, 1};
      int dCol[8] = {1, 2, -2, -1, 1, 2, -1, -2};
      int pasoActual = caminoCandidato[fAc][cAc];
      for (int mov = 0; mov < 8; mov++) {
        int fCand = fAc + dFila[mov];
        int cCand = cAc + dCol[mov];

        if (puedoAplicarMovimiento(fCand, cCand, caminoCandidato)) {
          aplicarMovimiento(fCand, cCand, pasoActual + 1, caminoCandidato);
          caballo_bt(fCand, cCand, fDe, cDe, caminoCandidato, mejorPasos,
                     mejoresCaminos);
          deshacerMovimiento(fCand, cCand, caminoCandidato);
        }
      }
    }
  }
}

void caballo(int fAc, int cAc, int fDe, int cDe) {
  int **candidata = new int *[N]();
  ListImp<int **> *mejoresSoluciones = new ListImp<int **>();
  for (int f = 0; f < N; f++) {
    candidata[f] = new int[N]();
    for (int c = 0; c < N; c++) {
      candidata[f][c] = -1;
    }
  }

  candidata[fAc][cAc] = 1;
  int mejoresPasos = INT_MAX;
  caballo_bt(fAc, cAc, fDe, cDe, candidata, mejoresPasos, mejoresSoluciones);
  for (int i = 0; i < mejoresSoluciones->getSize(); i++) {
    int **unaMejorSol = mejoresSoluciones->get(i);
    cout << "una nueva solucion a todos tus problemas llego:" << endl;
    imprimirSolucion(unaMejorSol);
    cout << endl << endl;
  }
  cout << "en total se han encontrado " << mejoresSoluciones->getSize()
       << " soluciones" << endl;
}
```

</div>

---
layout: section
---

# Frameworks específicos
Código para cada tipo de problema

---

# Framework: Problema de Enumeración

```cpp
void BT_Enumeracion(/* estado actual */, &cantSoluciones) {
    if (esSolucion(/* estado */)) {
        // Procesar/contar solución
        cantSoluciones++;
        // mostrarSolucion() o guardarSolucion()
    } else {
        // Para cada movimiento posible
        for (/* cada movimiento candidato */) {
            if (puedoAplicarMovimiento(/* movimiento */)) {
                aplicarMovimiento(/* movimiento */);
                BT_Enumeracion(/* nuevo estado */, cantSoluciones);
                deshacerMovimiento(/* movimiento */);
            }
        }
    }
}
```

<v-click>

> 💡 **Nota**: Este es el framework más simple. No hay poda porque queremos **todas** las soluciones.

</v-click>

---

# Framework: Problema de Decisión

````md magic-move
```cpp
// Enumeración: Buscar TODAS las soluciones
void BT_Enumeracion(/* estado actual */, &cantSoluciones) {
    if (esSolucion(/* estado */)) {
        // Procesar/contar solución
        cantSoluciones++;
    } else {
        // Para cada movimiento posible
        for (/* cada movimiento candidato */) {
            if (puedoAplicarMovimiento(/* movimiento */)) {
                aplicarMovimiento(/* movimiento */);
                BT_Enumeracion(/* nuevo estado */, cantSoluciones);
                deshacerMovimiento(/* movimiento */);
            }
        }
    }
}
```
```cpp
// Decisión: Buscar UNA solución
void BT_Decision(/* estado actual */, &exito) {
    if (!exito) {  // Solo continuar si no encontramos solución
        if (esSolucion(/* estado */)) {
            // Procesar/mostrar solución
            exito = true;  // ¡Encontramos una solución!
        } else {
            // Para cada movimiento posible
            for (/* cada movimiento candidato */) {
                if (puedoAplicarMovimiento(/* movimiento */)) {
                    aplicarMovimiento(/* movimiento */);
                    BT_Decision(/* nuevo estado */, exito);
                    deshacerMovimiento(/* movimiento */);
                }
            }
        }
    }
}
```
````

<v-click>

> ⚠️ **Diferencia clave**: Agregamos `&exito` y verificamos `!exito` para terminar al encontrar la primera solución.

</v-click>

---

# Framework: Problema de Optimización

````md magic-move
```cpp
// Enumeración: Buscar TODAS las soluciones
void BT_Enumeracion(/* estado actual */, &cantSoluciones) {
    if (esSolucion(/* estado */)) {
        cantSoluciones++;
    } else {
        for (/* cada movimiento candidato */) {
            if (puedoAplicarMovimiento(/* movimiento */)) {
                aplicarMovimiento(/* movimiento */);
                BT_Enumeracion(/* nuevo estado */, cantSoluciones);
                deshacerMovimiento(/* movimiento */);
            }
        }
    }
}
```
```cpp
// Optimización: Buscar LA MEJOR solución
void BT_Optimizacion(/* estado actual */, metricaActual,
                     &mejorMetrica, &mejorSolucion) {
    if (!puedoPodar(metricaActual, mejorMetrica)) {  // PODA!
        if (esSolucion(/* estado */)) {
            if (esMejorSolucion(metricaActual, mejorMetrica)) {
                clonarSolucion(/* estado */, mejorSolucion);
                mejorMetrica = metricaActual;  // Actualizar mejor
            }
        } else {
            for (/* cada movimiento candidato */) {
                if (puedoAplicarMovimiento(/* movimiento */)) {
                    aplicarMovimiento(/* movimiento */);
                    BT_Optimizacion(/* nuevo estado */, metricaActual + 1,
                                    mejorMetrica, mejorSolucion);
                    deshacerMovimiento(/* movimiento */);
                }
            }
        }
    }
}
```
````

<v-click>

> 🎯 **Diferencias clave**: Agregamos `metricaActual`, `&mejorMetrica`, `&mejorSolucion`, comparación con `esMejorSolucion()`, y **poda**!

</v-click>

---

# Framework: Optimización + Enumeración

````md magic-move
```cpp
// Optimización: Buscar LA MEJOR solución
void BT_Optimizacion(/* estado actual */, metricaActual,
                     &mejorMetrica, &mejorSolucion) {
    if (!puedoPodar(metricaActual, mejorMetrica)) {
        if (esSolucion(/* estado */)) {
            if (esMejorSolucion(metricaActual, mejorMetrica)) {
                clonarSolucion(/* estado */, mejorSolucion);
                mejorMetrica = metricaActual;
            }
        } else {
            for (/* cada movimiento candidato */) {
                if (puedoAplicarMovimiento(/* movimiento */)) {
                    aplicarMovimiento(/* movimiento */);
                    BT_Optimizacion(/* nuevo estado */, metricaActual + 1,
                                    mejorMetrica, mejorSolucion);
                    deshacerMovimiento(/* movimiento */);
                }
            }
        }
    }
}
```
```cpp
// Optimización + Enumeración: Buscar TODAS las mejores
void BT_OptEnum(/* estado */, metricaActual, &mejorMetrica, &listaMejoresSoluciones) {
    if (!puedoPodar(metricaActual, mejorMetrica)) {
        if (esSolucion(/* estado */)) {
            if (esMejorSolucion(metricaActual, mejorMetrica)) {
                listaMejoresSoluciones.clear();  // Limpiar anteriores
                listaMejoresSoluciones.insert(clonarSolucion(/* estado */));
                mejorMetrica = metricaActual;
            } else if (esIgualSolucion(metricaActual, mejorMetrica)) {
                listaMejoresSoluciones.insert(clonarSolucion(/* estado */));
            }
        } else {
            for (/* cada movimiento candidato */) {
                if (puedoAplicarMovimiento(/* movimiento */)) {
                    aplicarMovimiento(/* movimiento */);
                    BT_OptEnum(/* nuevo estado */, metricaActual + 1,
                               mejorMetrica, listaMejoresSoluciones);
                    deshacerMovimiento(/* movimiento */);
                }
            }
        }
    }
}
```
````

<v-click>

> 🏆 **Diferencias clave**: Usamos una **lista** de soluciones. Si encontramos una mejor, limpiamos la lista. Si es igual de buena, la agregamos.

</v-click>

---
layout: section
---

# Ejemplo: Problema de la Mochila
Optimización con restricciones

---
layout: two-cols
---

# Problema de la Mochila 0-1

Optimización con restricción de capacidad

**Objetivo:**

Buscar el **máximo valor posible** sin exceder la capacidad de la mochila.

<v-click>

**Restricción:**

Cada objeto puede ser tomado **0 o 1 vez** (no se pueden repetir)

</v-click>

<v-click>

**Estrategia:**

- Para cada objeto: decidir si incluirlo o no
- Explorar ambas opciones recursivamente
- Mantener el mejor valor encontrado

</v-click>

::right::

<v-click>

```mermaid
graph TD
    A["Objeto 1"] --> B["✅ Incluir"]
    A --> C["❌ No incluir"]
    B --> D["Objeto 2"]
    C --> E["Objeto 2"]
    D --> F["..."]
    E --> G["..."]
    style A fill:#4A90E2
    style B fill:#90EE90
    style C fill:#FFB6C1
```

</v-click>

--- 

# Código de la Mochila 0-1

Implementación de optimización hacia arriba

<div class="overflow-y-auto max-h-80 text-xs">

```cpp
#include <cassert>
#include <climits>
#include <iostream>
#include <limits>
#include <string>
using namespace std;

int cantObjetos = 4;
string nombres[4] = {"ruby", "lingote", "moneda", "diamante"};
int valores[4] = {10, 7, 5, 20};
int pesos[4] = {5, 6, 2, 3};

bool puedoPodar() {
  return false; // claro que no esto es una optimizacion hacia arriba
}

bool esSolucion(int objIndex) {
  return objIndex == cantObjetos; // termine de evaluar todos los objetos
}

bool esMejorSolucion(int actual, int mejor) { return actual > mejor; }

void clonarSolucion(bool *origen, bool *destino) {
  for (int i = 0; i < cantObjetos; i++) {
    destino[i] = origen[i];
  }
}

bool puedoUsarObjeto(int capacidad, int objIndex) {
  return capacidad >= pesos[objIndex];
}

void aplicarMovimiento(int &capacidad, bool *&objetosUsados, int &valorMochila,
                       int objIndex) {
  capacidad -= pesos[objIndex];
  objetosUsados[objIndex] = true;
  valorMochila += valores[objIndex];
}

void deshacerMovimiento(int &capacidad, bool *&objetosUsados, int &valorMochila,
                        int objIndex) {
  capacidad += pesos[objIndex];
  objetosUsados[objIndex] = false;
  valorMochila -= valores[objIndex];
}

void mochila_bt(int capacidad, int objIndex, bool *objetosUsados,
                int valorActualMochila, bool *&mejorObjetosUsados,
                int &mejorValorMochila) {
  if (!puedoPodar()) {
    if (esSolucion(objIndex)) {
      if (esMejorSolucion(valorActualMochila, mejorValorMochila)) {
        mejorValorMochila = valorActualMochila;
        clonarSolucion(objetosUsados, mejorObjetosUsados);
      }
    } else {
      for (int uso = 0; uso <= 1; uso++) {
        if (uso) {
          if (puedoUsarObjeto(capacidad, objIndex)) {
            aplicarMovimiento(capacidad, objetosUsados, valorActualMochila,
                              objIndex);
            mochila_bt(capacidad, objIndex + 1, objetosUsados,
                       valorActualMochila, mejorObjetosUsados,
                       mejorValorMochila);
            deshacerMovimiento(capacidad, objetosUsados, valorActualMochila,
                               objIndex);
          }
        } else {
          mochila_bt(capacidad, objIndex + 1, objetosUsados, valorActualMochila,
                     mejorObjetosUsados, mejorValorMochila);
        }
      }
    }
  }
}

void mochila_01(int capacidad) {
  bool *usados = new bool[cantObjetos]();
  bool *mejorUsados = new bool[cantObjetos]();
  int mejorValorMochila = -1;
  mochila_bt(capacidad, 0, usados, 0, mejorUsados, mejorValorMochila);
  cout << mejorValorMochila << endl;
}
```

</div>

---

# Poda en Backtracking

Evita explorar ramas que **no pueden llevar** a una solución válida o mejor.

**Diferencia clave:**

<div class="grid grid-cols-2 gap-4">

<v-click>

<div>

### ✅ Validación de movimiento
¿Es **permitida por las reglas**?

**Ejemplo**: ¿Puedo mover el caballo a esta casilla?

</div>

</v-click>

<v-click>

<div>

### ✂️ Poda real
¿Puede **mejorar** la solución actual?

**Ejemplo**: Si encontré camino de 5 pasos y llevo 6, podo.

</div>

</v-click>

</div>

<v-click>

**💡 Ejemplo:**

En un laberinto (A→B, máx N pasos), podamos cuando:
- Movimientos restantes < distancia mínima a B
- Movimientos actuales > mejor solución encontrada

</v-click>

---

# Eficiencia y Complejidad en Backtracking

Análisis de rendimiento y factores críticos

<v-click>

**Complejidad típica:**

Los problemas resueltos con backtracking suelen tener complejidad **factorial O(N!)** o **exponencial O(2^N)**.

</v-click>

**Factores que afectan el rendimiento:**

<div class="grid grid-cols-3 gap-4">

<v-click>

<div class="text-center">

### 📏 Tamaño del espacio
Cantidad de combinaciones posibles

**N-Reinas**: O(N!)

</div>

</v-click>

<v-click>

<div class="text-center">

### ✂️ Calidad de podas
Cuántas ramas descartamos

**Con poda buena**: Puede reducir exponencialmente

</div>

</v-click>

<v-click>

<div class="text-center">

### 🎯 Orden de opciones
En qué orden probamos

**Heurística**: Probar primero las más prometedoras

</div>

</v-click>

</div>

<v-click>

> **🔑 Clave**: Backtracking no "vence" la complejidad exponencial, pero permite resolver problemas de **tamaño moderado** de forma práctica gracias a la poda.

</v-click>

---

# Poda Avanzada y Heurísticas

Técnicas para optimizar la búsqueda

**Estrategias clásicas de poda:**
- Verificar restricciones antes de avanzar
- Abortar ramas que no pueden mejorar la solución

**Heurísticas comunes:**
- **Sudoku**: elegir primero la celda con menos opciones posibles
- **Caballo**: priorizar movimientos que lleven a casillas con menos salidas

---

# Cuándo NO usar Backtracking

Alternativas más eficientes

### ❌ Cuando existe una solución más eficiente:

<div class="grid grid-cols-2 gap-4">

<v-click>

<div>

<br>

#### 💎 Programación Dinámica
Si hay **subestructura óptima** y **subproblemas superpuestos**

**Ejemplo**: Mochila con DP es O(nW) vs BT exponencial

</div>

</v-click>

<v-click>

<div>

<br>

#### 🎯 Algoritmos Greedy
Si la elección local siempre lleva al óptimo global

**Ejemplo**: Dijkstra para camino más corto

</div>

</v-click>

</div>
<br>
<v-click>
⚠️ En otros casos problemáticos:

- **Espacios de búsqueda muy grandes** sin buenas podas → Exponencial sin poda = **impracticable**
- **Cuando solo se necesita una aproximación** → Usar heurísticas o algoritmos aproximados
- **Cuando hay algoritmos específicos del dominio** → Ejemplo: Ordenamiento (QuickSort, no generar permutaciones)

</v-click>

---
layout: section
---

# Resumen

---

# Resumen

Conceptos fundamentales de la técnica

**Backtracking** es una técnica algorítmica sistemática para:

<div class="grid grid-cols-3 gap-4">

<v-click>

<div class="text-center p-4">

### 🔍 Explorar
Todos los caminos posibles en un espacio de búsqueda

</div>

</v-click>

<v-click>

<div class="text-center p-4">

### ✂️ Descartar
Ramas que no llevan a soluciones (poda)

</div>

</v-click>

<v-click>

<div class="text-center p-4">

### ⬅️ Retroceder
Cuando no se puede continuar en un camino

</div>

</v-click>

</div>

**Características clave:**

- ✅ La **poda** es fundamental para la eficiencia
- ✅ Se usa para encontrar **una, todas, o la mejor** solución
- ✅ Típico para problemas **NP**
- ✅ Complejidad exponencial o factorial, pero **practicable con buenas podas**

---

# Más Ejercicios para Practicar

Problemas adicionales para profundizar

**Problemas clásicos:**

<v-click>

- 🐭 **Rat in a Maze** - Encontrar salida en laberinto
  - [Visualizador](https://www.geeksforgeeks.org/rat-in-a-maze-backtracking-2/)

</v-click>

<v-click>

- 🔢 **Sudoku** - Completar tablero con restricciones
  - [Visualizador](https://www.geeksforgeeks.org/sudoku-backtracking-7/)

</v-click>

<v-click>

- 🎨 **m-Coloring Problem** - Colorear grafo sin colores adyacentes
  - [Explicación](https://www.geeksforgeeks.org/m-coloring-problem-backtracking-5/)

</v-click>

<v-click>

- 🧩 **Subconjuntos y Permutaciones** - Generar todas las combinaciones

</v-click>

<v-click>

- 💰 **Problema del Cambio** - Devolver cambio con menor cantidad de monedas

</v-click>

<v-click>

- 🗺️ **Longest Possible Route in a Matrix** - Camino más largo con obstáculos
  - [Link](https://www.geeksforgeeks.org/longest-possible-route-in-a-matrix-with-hurdles/)

</v-click>

---
layout: section
---

# Tips para la Práctica

---

# Algunos Tips 💡

Consejos para implementar y debuggear

**Debugging:**

- Es casi **imposible debuggear** o hacer pruebas a mano debido a las ramificaciones
- Usa **prints** estratégicos para ver el flujo de ejecución
- Implementa visualización de la solución parcial

**Estructura del código:**

- **Seguir un esquema** dependiendo del tipo de problema
- Trabajar con **funciones específicas** de BT, por ejemplo:
  - `poda()`, `esSolucion()`, `movimientoValido()`
  - Por más que estas sean triviales, ayudan a la claridad

**Testing:**

- Empieza con **casos pequeños** (N=3, N=4)
- Verifica casos base y bordes
- Si falla, reduce aún más el problema

---

# Preguntas y discusión

Temas para debatir en clase

**Para reflexionar:**

- ¿Qué problemas de la materia se pueden resolver con backtracking?
- ¿Cómo identificar oportunidades de poda?
- ¿Cuándo conviene usar backtracking vs. otras técnicas (DP, Greedy, etc.)?
- ¿Cómo se relaciona backtracking con la recursión?

---
layout: center
class: text-center
---

<div class="flex flex-col items-center justify-center h-full">
  <h1 class="text-6xl font-bold mb-4">¡Gracias! 🎉</h1>
  <p class="text-2xl mb-8"><b>Backtracking:</b> Una técnica poderosa para resolver problemas de búsqueda sistemática</p>
  <p class="text-xl"><i>¿Preguntas?</i></p>
  <br>
  <div class="text-sm opacity-70">
    <p>📚 Bibliografia recomendada:</p>
    <p>Cap 10, Estructuras de datos y algoritmos, Mark Allen Weiss</p>
    <p><a href="https://www.geeksforgeeks.org/backtracking-introduction/" target="_blank" class="text-blue-500 underline">GeeksforGeeks - Backtracking</a></p>
  </div>
</div>
