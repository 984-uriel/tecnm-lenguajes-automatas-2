# Bitácora de Requerimientos y Auditoría IA — Sesión 38
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace y Creación de Binarios ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jonathan Uriel Che Castillo]  
**Matrícula:** [No.24531349]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Llamada a ensamblador as y enlazador gcc  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al escribir `codigo_salida()` y `simbolos_sin_resolver()` a mano bajo `-std=c11 -Wall -Wextra -Werror`, el reto principal fue recortar correctamente el retorno de `main` a 8 bits (`retorno_main & 0xFF`) para que valores negativos (como `-1 -> 255`) o mayores a 255 (`256 -> 0`) coincidan con el comportamiento del shell, y recorrer la cadena de símbolos token por token verificando `fin - inicio >= 2` antes de inspeccionar `tabla[fin - 2]` y `tabla[fin - 1]`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Generación de binario ejecutable nativo |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO]
Estoy implementando funciones de enlace y creación de binarios ELF para la Sesión 38 de Lenguajes y Autómatas II en C11. El código debe incluir "api_sesion38.h", no debe incluir función main() y debe compilar sin advertencias con:
gcc -std=c11 -Wall -Wextra -Werror

[ROL]
Actúa como ingeniero de software de sistemas y compiladores especializado en formato ELF, tablas de símbolos y proceso de enlazado en Linux.

[ESPECIFICACIÓN]
Implementa exactamente estas dos funciones con las firmas declaradas en api_sesion38.h:
1. int codigo_salida(int retorno_main):
   - Devuelve el recorte a 8 bits del valor de retorno (retorno_main & 0xFF).
2. int simbolos_sin_resolver(const char *tabla):
   - Recorre tokens separados por espacios en tabla.
   - Cuenta cuántos tokens terminan exactamente en ":U".
   - Los tokens con otra marca (como ":T") o cadenas vacías/NULL devuelven 0.

[OUTPUT]
Devuelve únicamente el código C modular para ia_sesion38_c.c (sin main() ni explicaciones), cuidando límites de cadena, casts sin signo y advertencias de compilación.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion38_c.c - Fase 2: El Cientifico
 * Propuesta generada bajo contrato C-R-E-O con la misma firma que api_sesion38.h.
 */
#include "api_sesion38.h"
#include <ctype.h>
#include <stddef.h>

static int token_termina_en_u(const char *s, size_t inicio, size_t fin) {
    if (s == NULL || fin <= inicio || (fin - inicio) < 2) {
        return 0;
    }
    return (s[fin - 2] == ':' && s[fin - 1] == 'U') ? 1 : 0;
}

int codigo_salida(int retorno_main) {
    unsigned int byte_bajo = (unsigned int)retorno_main & 0xFFU;
    return (int)byte_bajo;
}

int simbolos_sin_resolver(const char *tabla) {
    if (tabla == NULL) {
        return 0;
    }

    int total_u = 0;
    size_t pos = 0;

    while (tabla[pos] != '\0') {
        while (tabla[pos] != '\0' && isspace((unsigned char)tabla[pos])) {
            pos++;
        }
        if (tabla[pos] == '\0') {
            break;
        }

        size_t inicio = pos;
        while (tabla[pos] != '\0' && !isspace((unsigned char)tabla[pos])) {
            pos++;
        }

        if (token_termina_en_u(tabla, inicio, pos)) {
            total_u++;
        }
    }

    return total_u;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Comprobación de código de salida ($?)

### Salida del harness
```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> En el análisis de cadenas de símbolos y códigos de retorno suelen omitirse casos borde como cadenas vacías ("") o nulas (NULL), múltiples espacios consecutivos, tokens cortos de menos de 2 caracteres (que provocarían lectura fuera de límite al revisar fin - 2 y fin - 1), o la conversión con signo al enmascarar retorno_main & 0xFF con -Wall -Wextra -Werror. Se resolvió verificando tabla == NULL, manejando delimitadores con isspace((unsigned char)...), exigiendo longitud mínima de 2 en cada token y usando (unsigned int)retorno_main & 0xFFU. La complejidad temporal es $O(1)$ para codigo_salida y $O(m)$ en la longitud $m$ de tabla para simbolos_sin_resolver, con espacio auxiliar $O(1)$.

---
**Firma digital:** [984-uriel]
