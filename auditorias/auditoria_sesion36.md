# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jonathan Uriel Che Castillo]  
**Matrícula:** [No. 24531349]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones cmp, jmp y saltos condicionales  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al escribir `salto_para()` y `evaluar_salto()` a mano bajo `-std=c11 -Wall -Wextra -Werror`, el reto principal fue distinguir con precisión los saltos con signo (`jl`, `jle`, `jg`, `jge`) de los saltos sin signo (`jb`, `jbe`, `ja`, `jae`), manteniendo `je` y `jne` sin cambios para igualdad y desigualdad. Además, hubo que proteger contra `operador == NULL` al llamar a `strcmp()` para evitar *segmentation fault* y devolver `"nop"` o `0` ante operadores desconocidos.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Mapeo de banderas de estado de CPU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO]
Estoy implementando la traducción de operadores relacionales a instrucciones de salto x86-64 (AT&T) y la evaluación de comparaciones para la Sesión 36 de Lenguajes y Autómatas II en C11. El código debe incluir "api_sesion36.h", no debe incluir función main() y debe compilar sin advertencias con:
gcc -std=c11 -Wall -Wextra -Werror

[ROL]
Actúa como ingeniero de software de sistemas y compiladores especializado en generación de código x86-64, banderas de comparación (cmp) y saltos condicionales.

[ESPECIFICACIÓN]
Implementa exactamente estas dos funciones con las firmas declaradas en api_sesion36.h:
1. const char *salto_para(const char *operador, int con_signo):
   - Operadores válidos: "<", "<=", ">", ">=", "==", "!=".
   - Con signo (con_signo != 0): "<" -> "jl", "<=" -> "jle", ">" -> "jg", ">=" -> "jge".
   - Sin signo (con_signo == 0): "<" -> "jb", "<=" -> "jbe", ">" -> "ja", ">=" -> "jae".
   - Igualdad y diferencia: "==" -> "je", "!=" -> "jne" (independiente del signo).
   - Si operador es NULL o desconocido, devuelve "nop".
2. int evaluar_salto(const char *operador, long a, long b):
   - Evalúa a < b, a <= b, a > b, a >= b, a == b o a != b según operador, devolviendo 1 (verdadero) o 0 (falso).
   - Si operador es NULL o desconocido, devuelve 0.

[OUTPUT]
Devuelve únicamente el código C modular para ia_sesion36_c.c (sin main() ni explicaciones), cuidando punteros nulos, inclusión de cabeceras y advertencias de compilación.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion36_c.c - Fase 2: El Cientifico
 * Propuesta generada bajo contrato C-R-E-O con la misma firma que api_sesion36.h.
 */
#include "api_sesion36.h"
#include <stddef.h>
#include <string.h>

typedef struct {
    const char *op;
    const char *salt_con_signo;
    const char *salt_sin_signo;
} MapaSalto;

static const MapaSalto TABLA_SALTOS[] = {
    {"<",  "jl",  "jb"},
    {"<=", "jle", "jbe"},
    {">",  "jg",  "ja"},
    {">=", "jge", "jae"},
    {"==", "je",  "je"},
    {"!=", "jne", "jne"}
};

static const MapaSalto *buscar_entrada(const char *operador) {
    if (operador == NULL) {
        return NULL;
    }

    size_t total = sizeof(TABLA_SALTOS) / sizeof(TABLA_SALTOS[0]);
    for (size_t i = 0; i < total; i++) {
        if (strcmp(operador, TABLA_SALTOS[i].op) == 0) {
            return &TABLA_SALTOS[i];
        }
    }
    return NULL;
}

const char *salto_para(const char *operador, int con_signo) {
    const MapaSalto *entrada = buscar_entrada(operador);
    if (entrada == NULL) {
        return "nop";
    }
    return (con_signo != 0) ? entrada->salt_con_signo : entrada->salt_sin_signo;
}

int evaluar_salto(const char *operador, long a, long b) {
    if (operador == NULL) {
        return 0;
    }

    if (strcmp(operador, "<") == 0) {
        return (int)(a < b);
    }
    if (strcmp(operador, "<=") == 0) {
        return (int)(a <= b);
    }
    if (strcmp(operador, ">") == 0) {
        return (int)(a > b);
    }
    if (strcmp(operador, ">=") == 0) {
        return (int)(a >= b);
    }
    if (strcmp(operador, "==") == 0) {
        return (int)(a == b);
    }
    if (strcmp(operador, "!=") == 0) {
        return (int)(a != b);
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estructuras if y ciclos en ensamblador

### Salida del harness
```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> En implementaciones sin validación de bordes suele omitirse operador == NULL antes de invocar strcmp(), olvidar <stddef.h> / <string.h> bajo -Wall -Wextra -Werror, o confundir operadores de igualdad/desigualdad con comparaciones con/sin signo (</<=/>/>=). Se resolvió guardando explícitamente operador == NULL, incluyendo <stddef.h> y <string.h>, separando de forma explícita las tablas de salto con y sin signo y devolviendo "nop" o 0 ante operadores desconocidos. La complejidad temporal es O(1) (tabla fija de 6 operadores) y la espacial es O(1).

---
**Firma digital:** [984-uriel]
