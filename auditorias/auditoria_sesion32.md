# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jonathan Uriel Che Castillo]  
**Matrícula:** [No.24531349]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Asignador directo de temporales a registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al escribir `slot_temporal()` y `registro_de_trabajo()` a mano bajo `-std=c11 -Wall -Wextra -Werror`, el reto principal fue validar correctamente el nombre del temporal (`tN` con al menos un dígito y sin caracteres inválidos ni `NULL`, devolviendo `0` si no cumple) y calcular el desplazamiento `-8 * (N + 1)` evitando desbordamientos o advertencias de tipos. En `registro_de_trabajo()` fue necesario acotar los índices válidos del pool (`0` a `3`) y devolver `"ninguno"` ante cualquier índice fuera de rango.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Uso de registros de propósito general |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO]
Estoy implementando el asignador directo de temporales a ranuras de pila y registros de trabajo para la Sesión 32 de Lenguajes y Autómatas II en C11. El archivo debe incluir "api_sesion32.h", no debe incluir main() y debe compilar sin advertencias con:
gcc -std=c11 -Wall -Wextra -Werror

[ROL]
Actúa como ingeniero de software de sistemas y compiladores especializado en generación de código x86-64 (sintaxis AT&T) y asignación ingenua de registros.

[ESPECIFICACIÓN]
Implementa exactamente las dos funciones declaradas en api_sesion32.h:
1. int slot_temporal(const char *temporal):
   - Si temporal es "tN" (donde N es un entero no negativo formado solo por dígitos tras 't'), devuelve -8 * (N + 1).
   - Si temporal es NULL, no empieza con 't', no tiene dígitos o contiene caracteres no numéricos, devuelve 0.
2. const char *registro_de_trabajo(int indice):
   - Devuelve "%rax" para 0, "%rbx" para 1, "%r10" para 2, "%r11" para 3, y "ninguno" para cualquier otro índice (incluidos negativos o >= 4).

[OUTPUT]
Devuelve únicamente el código C modular para ia_sesion32_c.c (sin main() ni texto adicional), cuidando desbordamientos enteros y tipos para -Wall -Wextra -Werror.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion32_c.c - Fase 2: El Cientifico
 * Propuesta generada bajo contrato C-R-E-O con la misma firma que api_sesion32.h.
 */
#include "api_sesion32.h"
#include <ctype.h>
#include <limits.h>
#include <stddef.h>

static int parsear_indice_temporal(const char *s, int *out_n) {
    if (s == NULL || out_n == NULL || s[0] != 't' || !isdigit((unsigned char)s[1])) {
        return 0;
    }

    long acum = 0;
    for (size_t i = 1; s[i] != '\0'; i++) {
        if (!isdigit((unsigned char)s[i])) {
            return 0;
        }
        int digito = s[i] - '0';
        if (acum > (LONG_MAX - digito) / 10L) {
            return 0;
        }
        acum = acum * 10L + (long)digito;
    }

    if (acum > (long)(INT_MAX / 8) - 1L) {
        return 0;
    }

    *out_n = (int)acum;
    return 1;
}

int slot_temporal(const char *temporal) {
    int n = 0;
    if (!parsear_indice_temporal(temporal, &n)) {
        return 0;
    }
    return -8 * (n + 1);
}

const char *registro_de_trabajo(int indice) {
    static const char *const POOL[] = {"%rax", "%rbx", "%r10", "%r11"};
    if (indice < 0 || indice >= 4) {
        return "ninguno";
    }
    return POOL[indice];
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Mapeo eficiente de registros RAX, RBX

### Salida del harness
```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al compilar la primera propuesta de la IA con gcc -std=c11 -Wall -Wextra -Werror, falló por omitir #include <stddef.h>, lo que dejó NULL y size_t sin declarar en parsear_indice_temporal. Además, en entradas límite o inválidas como temporal == NULL, cadenas sin dígitos ("t"), índices negativos en registro_de_trabajo(-1) o índices N muy grandes que causen overflow al calcular -8 * (N + 1), es indispensable validar antes de operar. Se corrigió agregando #include <stddef.h>, verificando punteros y dígitos con (unsigned char), controlando desbordamientos antes de retornar int y acotando el índice del pool a [0, 3]. La complejidad temporal es $O(k)$ en la longitud del nombre del temporal (y $O(1)$ en registro_de_trabajo), con espacio auxiliar $O(1)$.

---
**Firma digital:** [984-uriel]
