# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jonathan Uriel Che Castillo]  
**Matrícula:** [No.24531349]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Compilador Modular Funcional Completo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al implementar `ejecutar_programa()` a mano sobre los ayudantes léxicos y de evaluación bajo `-std=c11 -Wall -Wextra -Werror`, el reto principal fue separar cada sentencia por `;`, distinguir limpiamente la palabra reservada `return` de identificadores que comienzan con `"return"` (`!es_alnum(s[6])`), extraer el nombre antes de `=` ignorando espacios y actualizar variables existentes en la tabla de hasta 16 entradas sin duplicarlas ni dejar advertencias de compilación.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reporte Final de Arquitectura y Pruebas |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO]
Estoy implementando la función ejecutar_programa(const char *fuente) para la Sesión 40 (Hito 4: Demostración Final del Compilador End-to-End) de Lenguajes y Autómatas II en C11. El código debe incluir "api_sesion40.h", no debe incluir función main() y debe compilar sin advertencias con:
gcc -std=c11 -Wall -Wextra -Werror

[ROL]
Actúa como ingeniero de software de sistemas y compiladores especializado en integración de frontend, entorno de variables, evaluación de expresiones y ejecución end-to-end.

[ESPECIFICACIÓN]
Implementa exactamente la función declarada en api_sesion40.h:
long ejecutar_programa(const char *fuente);
- Si fuente es NULL o está vacío, devuelve 0.
- Recorre sentencias separadas por ';'.
- Si encuentra una asignación "<ident> = <expr>", evalúa <expr> (con literales enteros y variables previas, y a lo sumo un operador +, - o *) y guarda/actualiza <ident> en una tabla de hasta 16 variables.
- Las variables no asignadas valen 0.
- Si encuentra "return <expr>", evalúa <expr> y devuelve ese resultado (si no hay return, devuelve 0).

[OUTPUT]
Devuelve únicamente el código C modular para ia_sesion40_c.c (sin main() ni explicaciones), cuidando límites de búfer, variables sin usar y advertencias de compilación.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion40_c.c - Fase 2: El Cientifico
 * Propuesta generada bajo contrato C-R-E-O con la misma firma que api_sesion40.h.
 * No puede traer main().
 */
#include "api_sesion40.h"
#include <ctype.h>
#include <stdio.h>
#include <string.h>

static const char *saltar_ws(const char *p) {
    while (*p == ' ' || *p == '\t' || *p == '\n' || *p == '\r') {
        p++;
    }
    return p;
}

static int es_id_char(char c) {
    return isalnum((unsigned char)c) || c == '_';
}

static long buscar_var(const Variable *vars, int n, const char *nombre) {
    for (int i = 0; i < n; i++) {
        if (strcmp(vars[i].nombre, nombre) == 0) {
            return vars[i].valor;
        }
    }
    return 0;
}

static void guardar_var(Variable *vars, int *n, const char *nombre, long val) {
    for (int i = 0; i < *n; i++) {
        if (strcmp(vars[i].nombre, nombre) == 0) {
            vars[i].valor = val;
            return;
        }
    }
    if (*n < 16) {
        snprintf(vars[*n].nombre, sizeof(vars[*n].nombre), "%s", nombre);
        vars[*n].valor = val;
        (*n)++;
    }
}

static const char *leer_valor(const char *p, const Variable *vars, int n, long *out) {
    p = saltar_ws(p);
    long signo = 1L;
    if (*p == '+' || *p == '-') {
        if (*p == '-') {
            signo = -1L;
        }
        p = saltar_ws(p + 1);
    }

    if (*p >= '0' && *p <= '9') {
        long num = 0;
        while (*p >= '0' && *p <= '9') {
            num = num * 10L + (long)(*p - '0');
            p++;
        }
        *out = signo * num;
        return p;
    }

    if (isalpha((unsigned char)*p) || *p == '_') {
        char id[16];
        int len = 0;
        while (es_id_char(*p)) {
            if (len < 15) {
                id[len++] = *p;
            }
            p++;
        }
        id[len] = '\0';
        *out = signo * buscar_var(vars, n, id);
        return p;
    }

    *out = 0;
    return p;
}

static long eval_expr(const char *p, const Variable *vars, int n) {
    long a = 0;
    long b = 0;
    p = leer_valor(p, vars, n, &a);
    p = saltar_ws(p);

    if (*p == '+' || *p == '-' || *p == '*') {
        char op = *p;
        leer_valor(p + 1, vars, n, &b);
        if (op == '+') {
            a += b;
        } else if (op == '-') {
            a -= b;
        } else {
            a *= b;
        }
    }

    return a;
}

long ejecutar_programa(const char *fuente) {
    if (fuente == NULL) {
        return 0;
    }

    Variable vars[16];
    int n_vars = 0;
    const char *p = fuente;

    while (*p != '\0') {
        p = saltar_ws(p);
        if (*p == '\0') {
            break;
        }
        if (*p == ';') {
            p++;
            continue;
        }

        const char *fin = strchr(p, ';');
        size_t len = fin ? (size_t)(fin - p) : strlen(p);

        char stmt[256];
        if (len >= sizeof(stmt)) {
            len = sizeof(stmt) - 1;
        }
        memcpy(stmt, p, len);
        stmt[len] = '\0';

        const char *s = saltar_ws(stmt);
        if (strncmp(s, "return", 6) == 0 && !es_id_char(s[6])) {
            return eval_expr(s + 6, vars, n_vars);
        }

        const char *eq = strchr(s, '=');
        if (eq != NULL && eq > s) {
            char nombre[16];
            int idx = 0;
            const char *cur = s;
            while (cur < eq && idx < 15) {
                if (!isspace((unsigned char)*cur)) {
                    nombre[idx++] = *cur;
                }
                cur++;
            }
            nombre[idx] = '\0';

            if (idx > 0) {
                long val = eval_expr(eq + 1, vars, n_vars);
                guardar_var(vars, &n_vars, nombre, val);
            }
        }

        p = fin ? (fin + 1) : (p + len);
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Seis programas representativos (la batería de 10 va en el proyecto)

### Salida del harness
```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la auditoría inicial se detectó que una evaluación de sentencias que no aísle bien cada instrucción delimitada por ; o no separe correctamente return <expr> de asignaciones <var> = <expr> puede devolver 0 en casos con expresiones (return x + 3, return y - 1, return b, return 7). Además, se cuidaron casos borde como fuente == NULL, variables no inicializadas (return z -> 0), reasignaciones de una misma variable sin duplicarla en la tabla de 16 elementos y sentencias vacías entre ;. Se resolvió segmentando cada sentencia hasta ;, comprobando strncmp(s, "return", 6) == 0 && !es_id_char(s[6]), evaluando la expresión derecha tras = y actualizando la tabla de variables. La complejidad temporal es $O(S \cdot V)$ (con $S$ sentencias y $V \le 16$ variables) y la espacial es $O(1)$ acotada por Variable[16].

---
**Firma digital:** [984-uriel]
