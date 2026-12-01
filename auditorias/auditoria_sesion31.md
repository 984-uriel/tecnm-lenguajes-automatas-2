# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jonathan Uriel Che Castillo]  
**Matrícula:** [No.24531349]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo de TAC a instrucciones mov/add/sub  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al programar a mano en C bajo compilación estricta (`-std=c11 -Wall -Wextra -Werror`), el principal reto fue validar correctamente el formato de cuádruplo `tN = A op B` sin dejar variables o parámetros sin usar ni provocar advertencias de conversión o signos (`long` vs `int` / `size_t`). También hubo que cuidar la longitud máxima del buffer al leer el identificador temporal (`%63s`) para evitar desbordamientos de pila y asegurar que entradas mal formadas o punteros `NULL` regresen `0` de forma segura.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Sintaxis estándar de ensamblador GNU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO]
Estoy desarrollando un módulo en C11 para la materia de Lenguajes y Autómatas II en el entorno del harness de la Sesión 31. El código debe incluir "api_sesion31.h", no debe incluir función main() y debe compilar sin una sola advertencia usando:
gcc -std=c11 -Wall -Wextra -Werror

[ROL]
Actúa como ingeniero de software de sistemas y compiladores especializado en traducción de código de tres direcciones (TAC) y arquitectura x86-64 con sintaxis AT&T.

[ESPECIFICACIÓN]
Implementa exactamente estas dos funciones con las firmas declaradas en api_sesion31.h:
1. const char *mnemonico(char op):
   - Devuelve "addq" para '+', "subq" para '-', "imulq" para '*', y "nop" para cualquier otro operador.
2. long ejecutar_tac(const char *tac):
   - Recibe una cadena con formato de cuádruplo "tN = A op B", donde N es un índice temporal y A, B son literales decimales con signo en rango long.
   - Calcula y devuelve el resultado de A + B, A - B o A * B según op.
   - Si tac es NULL, está mal formado o el operador no es válido, devuelve 0.

[OUTPUT]
Devuelve únicamente el código C modular y bien estructurado para ia_sesion31_c.c (sin main() ni explicaciones extensas), cuidando límites de búfer y tipos para pasar -Wall -Wextra -Werror.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion31_c.c - Fase 2: El Cientifico
 * Propuesta generada bajo contrato C-R-E-O con la misma firma que api_sesion31.h.
 */
#include "api_sesion31.h"
#include <ctype.h>
#include <stdio.h>

static int es_temporal_valido(const char *tok) {
    if (tok == NULL || tok[0] != 't' || !isdigit((unsigned char)tok[1])) {
        return 0;
    }
    for (size_t i = 2; tok[i] != '\0'; i++) {
        if (!isdigit((unsigned char)tok[i])) {
            return 0;
        }
    }
    return 1;
}

static long aplicar_operacion(long a, char op, long b) {
    if (op == '+') {
        return a + b;
    }
    if (op == '-') {
        return a - b;
    }
    if (op == '*') {
        return a * b;
    }
    return 0;
}

const char *mnemonico(char op) {
    if (op == '+') {
        return "addq";
    }
    if (op == '-') {
        return "subq";
    }
    if (op == '*') {
        return "imulq";
    }
    return "nop";
}

long ejecutar_tac(const char *tac) {
    if (tac == NULL) {
        return 0;
    }

    char temp[64];
    char op = '\0';
    char trailing = '\0';
    long lhs = 0;
    long rhs = 0;

    int campos = sscanf(tac, " %63s = %ld %c %ld %c", temp, &lhs, &op, &rhs, &trailing);
    if (campos != 4 || !es_temporal_valido(temp)) {
        return 0;
    }

    return aplicar_operacion(lhs, op, rhs);
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Ejecución de operaciones aritméticas en CPU

### Salida del harness
```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> En una primera revisión, al parsear cadenas TAC con sscanf, si no se controla un posible carácter sobrante al final o se pasa NULL / cadenas sin = o con un identificador destino mal formado (como "x0 = 4 + 5" o "t = 4 + 5"), una lectura parcial podría aceptar entradas inválidas o provocar NULL dereference / advertencias con -Wall -Wextra -Werror. Se resolvió validando explícitamente tac != NULL, exigiendo exactamente campos == 4 (rechazando basura extra al final vía trailing), verificando que el temporal empiece con 't' seguido de al menos un dígito y castear a unsigned char en isdigit() para evitar comportamiento indefinido con valores negativos. La complejidad temporal es $O(n)$ en la longitud de la cadena de entrada y la espacial es O(1).

---
**Firma digital:** [984-uriel]
