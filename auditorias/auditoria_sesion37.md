# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jonathan Uriel Che Castillo]  
**Matrícula:** [No.24531349]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión de Frontend, TAC y Backend  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al escribir `emitir_funcion()` a mano bajo `-std=c11 -Wall -Wextra -Werror`, el cuidado principal fue validar `nombre == NULL`, `salida == NULL` y `cap <= 0` (como en el buffer de 16 bytes) para devolver `-1` sin escribir datos parciales en `salida`, además de escapar correctamente los `%` en las cadenas de formato de `snprintf` (`%%rbp`, `%%rsp`, `%%rax`) y comprobar que la cadena completa más el terminador nulo quepan dentro de `cap`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Flujo modular completo sin fisuras |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO]
Estoy implementando la emisión de funciones en ensamblador x86-64 (sintaxis AT&T) para la Sesión 37 de Lenguajes y Autómatas II en C11. El código debe incluir "api_sesion37.h", no debe incluir función main() y debe compilar sin advertencias con:
gcc -std=c11 -Wall -Wextra -Werror

[ROL]
Actúa como ingeniero de software de sistemas y compiladores especializado en generación de archivos ensamblador (.s) para x86-64.

[ESPECIFICACIÓN]
Implementa exactamente esta función con la firma declarada en api_sesion37.h:
int emitir_funcion(const char *nombre, int retorno, char *salida, int cap);
- Si nombre es NULL, nombre está vacío, salida es NULL o cap <= 0, devuelve -1 sin escribir nada útil en salida.
- Formatea en líneas terminadas con '\n':
  .text
  .globl <nombre>
  <nombre>:
  pushq %rbp
  movq %rsp, %rbp
  movq $<retorno>, %rax
  leave
  ret
- Si la cadena formateada (incluyendo '\0') no cabe en cap bytes, no deja contenido parcial en salida y devuelve -1.
- Si cabe y se escribe correctamente, devuelve 0.

[OUTPUT]
Devuelve únicamente el código C modular para ia_sesion37_c.c (sin main() ni explicaciones), cuidando desbordamientos de búfer y advertencias de compilación.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion37_c.c - Fase 2: El Cientifico
 * Propuesta generada bajo contrato C-R-E-O con la misma firma que api_sesion37.h.
 */
#include "api_sesion37.h"
#include <stddef.h>
#include <stdio.h>
#include <string.h>

static int entradas_validas(const char *nombre, const char *salida, int cap) {
    if (nombre == NULL || nombre[0] == '\0' || salida == NULL || cap <= 0) {
        return 0;
    }
    return 1;
}

static int formatear_ensamblador(char *dst, size_t tam, const char *nombre, int retorno) {
    int escritos = snprintf(
        dst,
        tam,
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "pushq %%rbp\n"
        "movq %%rsp, %%rbp\n"
        "movq $%d, %%rax\n"
        "leave\n"
        "ret\n",
        nombre,
        nombre,
        retorno
    );

    if (escritos < 0 || (size_t)escritos >= tam) {
        return -1;
    }
    return escritos;
}

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {
    if (!entradas_validas(nombre, salida, cap)) {
        return -1;
    }

    salida[0] = '\0';

    char temporal[1024];
    int total = formatear_ensamblador(temporal, sizeof(temporal), nombre, retorno);
    if (total < 0 || total >= cap) {
        salida[0] = '\0';
        return -1;
    }

    memcpy(salida, temporal, (size_t)total + 1U);
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de código fuente a ASM

### Salida del harness
```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> En implementaciones sin auditoría de bordes suele omitirse la comprobación total >= cap (es decir, total + 1 > cap al contar el terminador nulo), dejar texto truncado escrito en salida cuando el búfer es demasiado pequeño (como en el caso de 16 bytes), olvidar escapar %% en snprintf o no verificar nombre == NULL / salida == NULL / cap <= 0. Se resolvió validando primero punteros y capacidad, formateando en un búfer auxiliar antes de copiar y limpiando salida[0] = '\0' si no alcanza el espacio o falla el formato. La complejidad temporal es O(L) (donde L es la longitud del ensamblador emitido, proporcional al nombre y dígitos de retorno) y la espacial es O(1) acotada.

---
**Firma digital:** [984-uriel]
