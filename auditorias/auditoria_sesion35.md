# Bitácora de Requerimientos y Auditoría IA — Sesión 35
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Argumentos por Registro  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jonathan Uriel Che Castillo]  
**Matrícula:** [No.24531349]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8, R9  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al escribir `registro_argumento()` y `en_pila()` a mano bajo `-std=c11 -Wall -Wextra -Werror`, el principal cuidado fue separar los contadores de enteros (`'e'`, 6 registros: `%rdi` a `%r9`) y flotantes (`'f'`, 8 registros: `%xmm0` a `%xmm7`), devolviendo `"pila"` al exceder cada banco y `"ninguno"` ante índices negativos o tipos desconocidos. En `en_pila()` hubo que calcular los enteros como `total - flotantes` acotando `flotantes` en `[0, total]` para no contar argumentos negativos ni excesos irreales.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Alineación de pila a 16 bytes |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO]
Estoy implementando el mapeo de argumentos a registros y el cálculo de argumentos enviados a pila según System V AMD64 ABI para la Sesión 35 de Lenguajes y Autómatas II en C11. El código debe incluir "api_sesion35.h", no debe incluir función main() y debe compilar sin advertencias con:
gcc -std=c11 -Wall -Wextra -Werror

[ROL]
Actúa como ingeniero de software de sistemas y compiladores especializado en arquitectura x86-64 y la ABI System V AMD64.

[ESPECIFICACIÓN]
Implementa exactamente estas dos funciones con las firmas declaradas en api_sesion35.h:
1. const char *registro_argumento(int indice, char tipo):
   - Si tipo == 'e': devuelve en orden "%rdi", "%rsi", "%rdx", "%rcx", "%r8", "%r9" para índices 0..5, y "pila" si indice >= 6.
   - Si tipo == 'f': devuelve en orden "%xmm0" a "%xmm7" para índices 0..7, y "pila" si indice >= 8.
   - Si indice < 0 o tipo es distinto de 'e' y 'f', devuelve "ninguno".
2. int en_pila(int total, int flotantes):
   - Considera flotantes argumentos flotantes (hasta 8 en registro) y total - flotantes argumentos enteros (hasta 6 en registro).
   - Devuelve la suma de argumentos enteros que exceden 6 más flotantes que exceden 8 (nunca negativa).

[OUTPUT]
Devuelve únicamente el código C modular para ia_sesion35_c.c (sin main() ni explicaciones), cuidando límites de arreglos, valores negativos y advertencias de compilación.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion35_c.c - Fase 2: El Cientifico
 * Propuesta generada bajo contrato C-R-E-O con la misma firma que api_sesion35.h.
 */
#include "api_sesion35.h"

static const char *resolver_entero(int indice) {
    static const char *const REG_ENTEROS[] = {
        "%rdi", "%rsi", "%rdx", "%rcx", "%r8", "%r9"
    };
    if (indice < 0) {
        return "ninguno";
    }
    if (indice < 6) {
        return REG_ENTEROS[indice];
    }
    return "pila";
}

static const char *resolver_flotante(int indice) {
    static const char *const REG_FLOTANTES[] = {
        "%xmm0", "%xmm1", "%xmm2", "%xmm3",
        "%xmm4", "%xmm5", "%xmm6", "%xmm7"
    };
    if (indice < 0) {
        return "ninguno";
    }
    if (indice < 8) {
        return REG_FLOTANTES[indice];
    }
    return "pila";
}

const char *registro_argumento(int indice, char tipo) {
    if (tipo == 'e') {
        return resolver_entero(indice);
    }
    if (tipo == 'f') {
        return resolver_flotante(indice);
    }
    return "ninguno";
}

int en_pila(int total, int flotantes) {
    if (total <= 0) {
        return 0;
    }

    int f_validos = flotantes;
    if (f_validos < 0) {
        f_validos = 0;
    } else if (f_validos > total) {
        f_validos = total;
    }

    int e_validos = total - f_validos;
    int exceso_e = (e_validos > 6) ? (e_validos - 6) : 0;
    int exceso_f = (f_validos > 8) ? (f_validos - 8) : 0;

    return exceso_e + exceso_f;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Funciones con múltiples parámetros

### Salida del harness
```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> En implementaciones sin auditoría de casos borde suele omitirse el manejo de índices negativos (indice < 0), tipos de argumento inválidos (tipo distinto de 'e' o 'f'), valores negativos en total o flotantes, o flotantes > total (que dejaría un conteo negativo de argumentos enteros). Se resolvió validando indice < 0 con "ninguno", acotando flotantes al rango [0, total] antes de restar total - flotantes y sumando por separado el exceso sobre 6 enteros y 8 flotantes. La complejidad temporal es O(1) y la espacial es O(1).

---
**Firma digital:** [984-uriel]
