# Entrega técnica · Hito 4

Equipo: Ingrid Paola Dzul Segovia, Jonathan Uriel Che Castillo y Josue Efrain Martin Pool.
Repositorio: https://github.com/josue6martin/tecnm-lenguajes-automatas-2
Fecha de preparación: 2026-11-05. Última verificación: 2026-12-10.
Etiquetas publicadas: `v0.4-hito4` (exigida por el docente) y `v1.0-hito4`
(definida en `PROYECTO.md`), ambas subidas el 2026-12-10.

## Alcance y pruebas

Backend x86-64 y ejecución de binarios. Consultar README, diseno.md y validacion.md.
Comando oficial: `make test-hito4`. Pruebas propias: `make test-propias`.
Evidencia Linux: 16/16 en [CI](https://github.com/josue6martin/tecnm-lenguajes-automatas-2/actions/runs/42097233258),
commit cd714e459c4cb5c1ba07984c115cc17d89f23bef. El workflow completo
(`make test-hito1` a `test-hito4`, `make test`, `make demo-bin`, `readelf` y
sanitizers) corrió en verde el 2026-12-01 en el
[repo del equipo](https://github.com/josue6martin/tecnm-lenguajes-automatas-2/actions/runs/46603270820)
y en el
[repo individual](https://github.com/984-uriel/tecnm-lenguajes-automatas-2/actions/runs/46607898162).
No se atribuye a una sesión anterior ni se declara una presentación realizada.

## Verificación local del 2026-12-10 (Windows, gcc 16.2.0, Python 3.14.7)

Compilación limpia con `-std=c11 -Wall -Wextra -Werror -O2`, sin advertencias.

| Comando | Resultado |
| :--- | :--- |
| `python tests\run.py --hito4` | 16/16 |
| `python tests\run.py` (completo) | 20/20 |
| `python pruebas\run.py` (propias) | 32/32 |
| `python pruebas\run_hito1.py` | 11/11 |
| harness `pruebas/dce.c` | OK (elimina muertos, conserva vivos) |
| `--asm` de `tests/validos/01_suma.lj` | `.text`, `.globl main`, `main:`, prólogo `pushq %rbp` / `movq %rsp,%rbp`, epílogo `leave` / `ret` |
| `--run` de `tests/validos/08_anidado.lj` | `1 2 4 3 6 9`, una línea por valor |
| `--check` de `tests/invalidos/02_redeclaracion.lj` | `error E02` en `2:5`, salida 1 |
| `--check` de `tests/invalidos/01_no_declarada.lj` | `error E01` en `1:7`, salida 1 |

## DoD del Hito 4

- `--asm` genera AT&T con `.text`, `.globl main`, prólogo, cuerpo y epílogo:
  verificado con la salida de `01_suma.lj` arriba.
- `--run` ejecuta el binario generado en Linux (en Windows interpreta el AST,
  opción permitida desde el Hito 2; la salida documentada de ambos es idéntica).
  El ELF de la demo se produce con `make demo-bin` y se sube como artefacto del
  workflow de GitHub Actions.
- `file` o `readelf` muestran un ELF ejecutable: el workflow ejecuta
  `readelf -h build/anidado` en cada corrida.
- `make test` completo en verde: 20/20 doradas más 32/32 propias y 11/11 del
  Hito 1, sin sanitizers activos.
- Tag `v0.4-hito4` / `v1.0-hito4`: publicados el 2026-12-10.
- Demo final de 5 minutos: guion en `guion-por-integrante-hito4.md`; el ensayo
  y la presentación en clase siguen pendientes del equipo.

## Reparto

La tabla de README propone áreas de revisión para los tres integrantes.
La implementación inicial fue generada con IA a solicitud de Josue.
Revisión humana, commits individuales y aceptación: pendientes del equipo.

## Bitácora C-R-E-O

| Contexto | Rol | Especificación | Output y auditoría |
| :--- | :--- | :--- | :--- |
| Solicitud de completar el proyecto integrador del fork | Asistente de programación | C11, libc, parser manual, gramática original, pruebas sin cambios | Código modular, pruebas y documentación; revisión humana pendiente |
| Backend x86-64 y ejecución de binarios | Implementador y verificador automático | Respetar interfaces, modos y códigos del curso | Compilación sin warnings y pruebas Windows descritas en validacion.md; verificar CI Linux |

Correcciones detectadas durante la implementación asistida: el modo exclusivo
`fopen("wx")` no funciona en el CRT antiguo de MinGW; se aisló una compatibilidad
local. Se corrigió la validación de literales positivos fuera de 32 bits.
Se preservó el contenido exacto de las pruebas descargadas. Se agregó análisis
conservador de asignación definida y una prueba específica de dependencias DCE.
Estas son correcciones del asistente; no una auditoría atribuida a los alumnos.

## Cierre por el equipo

- [ ] Leer y aceptar o corregir la implementación, anotando decisiones propias.
- [x] Ejecutar el comando oficial en CI y adjuntar el enlace a su salida.
- [x] Verificar el DoD en Windows (2026-12-10): 16/16 hito 4, 20/20 completo,
      32/32 propias, 11/11 hito 1 y harness DCE en verde.
- [x] Publicar la etiqueta del hito (`v0.4-hito4` y `v1.0-hito4`, 2026-12-10).
- [ ] Añadir aportaciones individuales verificables.
- [ ] Registrar avance real, commit y fecha.
- [ ] Ensayar la demo de 5 minutos (guion en `guion-por-integrante-hito4.md`).
