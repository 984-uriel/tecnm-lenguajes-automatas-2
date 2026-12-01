# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jonathan Uriel Che Castillo]  
**Matrícula:** [No. de Control]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de punteros RBP y RSP  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al escribir `marco_alineado()` y `epilogo()` a mano bajo `-std=c11 -Wall -Wextra -Werror`, el principal cuidado fue combinar correctamente el espacio de variables locales (`locales`) con los 8 bytes por cada registro `callee_saved` ya empujado, asegurando que el ajuste `N` deje `%rsp` alineado a 16 bytes sin alterar el caso `(0, 0) -> 0` ni dejar de rechazar valores negativos con `-1`. En `epilogo()` se verificó devolver literalmente `"leave; ret"` sin espacios sobrantes ni saltos de línea.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de llamada ABI System V |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO]
Estoy implementando el cálculo del marco de pila alineado y el epílogo para la Sesión 34 de Lenguajes y Autómatas II en C11. El código debe incluir "api_sesion34.h", no debe incluir función main() y debe compilar sin advertencias con:
gcc -std=c11 -Wall -Wextra -Werror

[ROL]
Actúa como ingeniero de software de sistemas y compiladores especializado en arquitectura x86-64, alineación de pila a 16 bytes y prólogos/epílogos de funciones.

[ESPECIFICACIÓN]
Implementa exactamente estas dos funciones con las firmas declaradas en api_sesion34.h:
1. int marco_alineado(int locales, int callee_saved):
   - Si locales < 0 o callee_saved < 0, devuelve -1.
   - Si locales == 0 y callee_saved == 0, devuelve 0.
   - En otro caso, calcula la menor N >= locales tal que (8 * callee_saved + N) sea múltiplo de 16.
2. const char *epilogo(void):
   - Devuelve exactamente "leave; ret".

[OUTPUT]
Devuelve únicamente el código C modular para ia_sesion34_c.c (sin main() ni explicaciones adicionales), cuidando desbordamientos enteros y advertencias de compilación.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion34_c.c - Fase 2: El Cientifico
 * Propuesta generada bajo contrato C-R-E-O con la misma firma que api_sesion34.h.
 */
#include "api_sesion34.h"
#include <limits.h>

static long redondear_multiplo_16(long valor) {
    return ((valor + 15L) / 16L) * 16L;
}

int marco_alineado(int locales, int callee_saved) {
    if (locales < 0 || callee_saved < 0) {
        return -1;
    }
    if (locales == 0 && callee_saved == 0) {
        return 0;
    }
    if (callee_saved > (INT_MAX - 16) / 8 || locales > INT_MAX - 16) {
        return -1;
    }

    long bytes_guardados = (long)callee_saved * 8L;
    long min_requerido = bytes_guardados + (long)locales;
    long objetivo = redondear_multiplo_16(min_requerido);
    long ajuste_rsp = objetivo - bytes_guardados;

    if (ajuste_rsp < 0L || ajuste_rsp > (long)INT_MAX) {
        return -1;
    }

    return (int)ajuste_rsp;
}

const char *epilogo(void) {
    return "leave; ret";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Preservación de registros Callee-Saved

### Salida del harness
```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> En cálculos de alineación de marco suele omitirse el caso (0, 0) (que debe devolver 0 y no 16), el impacto de restar los 8 * callee_saved bytes ya empujados antes de redondear a múltiplo de 16 (como en marco_alineado(8, 1) -> 8), entradas negativas (locales < 0 o callee_saved < 0) o posibles desbordamientos en int al sumar y redondear. Se resolvió manejando explícitamente (0, 0), descontando 8 * callee_saved tras alinear el total requerido, validando argumentos negativos con -1 y verificando rangos con <limits.h>. La complejidad temporal es O(1) y la espacial es O(1).

---
**Firma digital:** [984-uriel]
