# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jonathan Uriel Che Castillo]  
**Matrícula:** [No.24531349]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Manejo de pila ante agotamiento de registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al codificar `ranuras_derrame()` y `victima_desalojo()` a mano bajo `-std=c11 -Wall -Wextra -Werror`, el reto principal fue validar `proximos == NULL || n <= 0` antes de leer `proximos[0]` para evitar accesos fuera de rango o *segmentation fault*, además de mantener la comparación estricta (`>`) para respetar el desempate hacia el índice menor y regresar `0` en `ranuras_derrame()` cuando los valores vivos caben en los registros (`vivas <= registros`).

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Instrucciones push/pop hacia stack frame |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO]
Estoy desarrollando la lógica de derramamiento a memoria (register spilling) para la Sesión 33 de Lenguajes y Autómatas II en C11. El código debe incluir "api_sesion33.h", no debe incluir función main() y debe compilar sin advertencias con:
gcc -std=c11 -Wall -Wextra -Werror

[ROL]
Actúa como ingeniero de software de sistemas y compiladores enfocado en asignación de registros, *spilling* hacia el *stack frame* y heurística de próximo uso más lejano.

[ESPECIFICACIÓN]
Implementa exactamente estas dos funciones con las firmas de api_sesion33.h:
1. int ranuras_derrame(int vivas, int registros):
   - Devuelve vivas - registros si vivas > registros; en caso contrario (o si no hay valores vivos / registros válidos), devuelve 0.
2. int victima_desalojo(const int *proximos, int n):
   - Si proximos es NULL o n <= 0, devuelve -1.
   - Si n > 0, devuelve el índice del elemento con el próximo uso más lejano (valor máximo); en caso de empate, gana el índice menor.

[OUTPUT]
Devuelve únicamente el código C modular para ia_sesion33_c.c (sin main() ni explicaciones), cuidando punteros nulos, límites del arreglo y advertencias de compilación.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion33_c.c - Fase 2: El Cientifico
 * Propuesta generada bajo contrato C-R-E-O con la misma firma que api_sesion33.h.
 */
#include "api_sesion33.h"
#include <stddef.h>

static int calcular_exceso_registros(int vivas, int registros) {
    if (registros < 0) {
        registros = 0;
    }
    if (vivas <= registros) {
        return 0;
    }
    return vivas - registros;
}

static int buscar_indice_uso_mas_lejano(const int *proximos, int n) {
    int mejor_idx = 0;
    int mayor_distancia = proximos[0];

    for (int i = 1; i < n; i++) {
        /* Solo se actualiza si el uso es estrictamente mayor: empates conservan el indice menor */
        if (proximos[i] > mayor_distancia) {
            mayor_distancia = proximos[i];
            mejor_idx = i;
        }
    }

    return mejor_idx;
}

int ranuras_derrame(int vivas, int registros) {
    return calcular_exceso_registros(vivas, registros);
}

int victima_desalojo(const int *proximos, int n) {
    if (proximos == NULL || n <= 0) {
        return -1;
    }
    return buscar_indice_uso_mas_lejano(proximos, n);
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estrés con más de 10 variables activas

### Salida del harness
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Ante escenarios de estrés con más de 10 variables activas, arreglos vacíos o nulos (proximos == NULL, n <= 0), empates en el próximo uso más lejano o casos sin derrame (vivas <= registros o registros < 0), una implementación sin validaciones puede desbordar índices, olvidar #include <stddef.h> para NULL o romper el desempate por índice menor si usa >= en lugar de >. Se solucionó incluyendo <stddef.h>, comprobando proximos == NULL || n <= 0 antes de indexar, usando > estrictamente y acotando a 0 las ranuras cuando no hay exceso. La complejidad temporal es $O(1)$ para ranuras_derrame y $O(n)$ para victima_desalojo, con espacio auxiliar $O(1)$.

---
**Firma digital:** [984-uriel]
