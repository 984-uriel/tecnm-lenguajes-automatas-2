# Bitácora de Requerimientos y Auditoría IA — Sesión 39
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jonathan Uriel Che Castillo]  
**Matrícula:** [No.24531349]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inspección de tiempos y fugas de memoria  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al escribir `bloques_arena()` y `fugas_en_log()` a mano bajo `-std=c11 -Wall -Wextra -Werror`, el reto principal fue calcular correctamente la capacidad de objetos por bloque (`bloque / tamano`) y redondear hacia arriba `(objetos + cap - 1) / cap` devolviendo `0` cuando `objetos <= 0`, sin caer en división por cero o desbordamientos. En `fugas_en_log()` hubo que rechazar con `-1` cualquier liberación (`f`) sin reserva previa (`vivas == 0`), tokens de longitud distinta de 1 o caracteres distintos de `'m'` y `'f'`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Compilador sin memory leaks en Heap |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO]
Estoy implementando métricas de bloques de arena y conteo de fugas de memoria para la Sesión 39 de Lenguajes y Autómatas II en C11. El código debe incluir "api_sesion39.h", no debe incluir función main() y debe compilar sin advertencias con:
gcc -std=c11 -Wall -Wextra -Werror

[ROL]
Actúa como ingeniero de software de sistemas y compiladores especializado en gestión de memoria por arena, perfilado de rendimiento y detección de fugas.

[ESPECIFICACIÓN]
Implementa exactamente estas dos funciones con las firmas declaradas en api_sesion39.h:
1. int bloques_arena(int objetos, int tamano, int bloque):
   - Si objetos <= 0, devuelve 0.
   - Si tamano <= 0, bloque <= 0 o bloque < tamano, devuelve -1.
   - Calcula cuántos bloques de tamaño 'bloque' se necesitan para alojar 'objetos' de tamaño 'tamano' (cada bloque admite bloque / tamano objetos, redondeando hacia arriba).
2. int fugas_en_log(const char *log):
   - Lee tokens separados por espacios: 'm' incrementa reservas vivas, 'f' decrementa reservas vivas.
   - Si log es NULL, aparece un token inválido o se intenta liberar ('f') cuando no hay reservas vivas, devuelve -1.
   - Si la bitácora es válida, devuelve el número de reservas vivas restantes (>= 0).

[OUTPUT]
Devuelve únicamente el código C modular para ia_sesion39_c.c (sin main() ni explicaciones), cuidando límites, desbordamientos y advertencias de compilación.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion39_c.c - Fase 2: El Cientifico
 * Propuesta generada bajo contrato C-R-E-O con la misma firma que api_sesion39.h.
 */
#include "api_sesion39.h"
#include <ctype.h>
#include <limits.h>
#include <stddef.h>

static int calcular_bloques_necesarios(long objetos, long tamano, long bloque) {
    if (objetos <= 0L) {
        return 0;
    }
    if (tamano <= 0L || bloque <= 0L || bloque < tamano) {
        return -1;
    }

    long obj_por_bloque = bloque / tamano;
    if (obj_por_bloque <= 0L) {
        return -1;
    }

    if (objetos > (LONG_MAX - obj_por_bloque + 1L)) {
        return -1;
    }

    long necesarios = (objetos + obj_por_bloque - 1L) / obj_por_bloque;
    if (necesarios > (long)INT_MAX) {
        return -1;
    }

    return (int)necesarios;
}

static int procesar_token_log(char token, int *vivas) {
    if (vivas == NULL) {
        return -1;
    }
    if (token == 'm') {
        if (*vivas == INT_MAX) {
            return -1;
        }
        (*vivas)++;
        return 0;
    }
    if (token == 'f') {
        if (*vivas <= 0) {
            return -1;
        }
        (*vivas)--;
        return 0;
    }
    return -1;
}

int bloques_arena(int objetos, int tamano, int bloque) {
    return calcular_bloques_necesarios((long)objetos, (long)tamano, (long)bloque);
}

int fugas_en_log(const char *log) {
    if (log == NULL) {
        return -1;
    }

    int vivas = 0;
    size_t idx = 0;

    while (log[idx] != '\0') {
        while (log[idx] != '\0' && isspace((unsigned char)log[idx])) {
            idx++;
        }
        if (log[idx] == '\0') {
            break;
        }

        size_t inicio = idx;
        while (log[idx] != '\0' && !isspace((unsigned char)log[idx])) {
            idx++;
        }

        if ((idx - inicio) != 1) {
            return -1;
        }
        if (procesar_token_log(log[inicio], &vivas) != 0) {
            return -1;
        }
    }

    return vivas;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de programas largos

### Salida del harness
```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> En implementaciones sin auditoría de bordes suelen omitirse las liberaciones en exceso (f cuando vivas == 0, como en "f" -> -1), tokens inválidos o de más de un carácter (como "mm" o "x"), cadenas NULL o vacías, división entre cero si tamano == 0 o bloque < tamano, y posibles desbordamientos en el redondeo hacia arriba. Se resolvió validando vivas <= 0 antes de restar en 'f', exigiendo longitud exacta de 1 carácter válido ('m' o 'f'), comprobando tamano > 0, bloque > 0 y bloque >= tamano, y usando aritmética en long con control de límites. La complejidad temporal es $O(1)$ para bloques_arena y $O(k)$ en la longitud $k$ de log para fugas_en_log, con espacio auxiliar $O(1)$.

---
**Firma digital:** [984-uriel]
