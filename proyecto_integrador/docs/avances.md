# Avances del proyecto

Equipo: Ingrid Paola Dzul Segovia, Jonathan Uriel Che Castillo y Josue Efrain Martin Pool.
Repositorio: https://github.com/josue6martin/tecnm-lenguajes-automatas-2

Registro técnico preparado el 2026-11-05 con asistencia de IA. No representa
avances ya presentados en clase. El equipo debe agregar fecha, commit y evidencia
de cada presentación real; los tags de los cuatro hitos se publicaron el
2026-12-10.

| Sesión | Comando que demuestra el avance | Estado / qué sigue |
| :--- | :--- | :--- |
| 05 | `make` | Estructura C11 lista; revisar gramática y reparto |
| 08 | `./lenguajito tests/validos/01_suma.lj --tokens` | Lexer listo; explicar posiciones y caracteres inválidos (revisado y verificado por Ingrid el 2026-11-09, commits `f3271b8` y `3a4eac9` — caso `prefijo_kw`) |
| 15 | `./lenguajito tests/validos/05_shadowing.lj --ast` | Parser y semántica listos; explicar ámbitos |
| 25 | `./lenguajito tests/validos/03_if.lj --tac` | TAC listo; explicar saltos y optimizaciones |
| 35 | `make demo-bin` | ELF x86-64 ejecutado en CI; preparar demo del equipo |
| 40 | `python tests\run.py --hito4` | Hito 4 verificado el 2026-12-10: 16/16 del hito, 20/20 completas, 32/32 propias y 11/11 del Hito 1 en Windows con gcc 16.2.0, sin advertencias; `--asm` con `.text`/`.globl main`/prólogo/epílogo y `--run` imprimiendo `1 2 4 3 6 9`. CI verde el 2026-12-01 en ambos repos. Etiquetas `v0.4-hito4` y `v1.0-hito4` publicadas el 2026-12-10. Sigue: ensayar la demo de 5 minutos |

Qué falla o falta: ver `validacion.md`; las presentaciones en clase siguen sin
registrar. Las cinco etiquetas (`v0.1-hito1`, `v0.2-hito2`, `v0.3-hito3`,
`v0.4-hito4`, `v1.0-hito4`) están publicadas en GitHub desde el 2026-12-10.
Commit de integración: `cd714e4` (implementación inicial con IA).
Commits individuales ya existentes en `main`: Ingrid `f3271b8`, `e346f39`,
`dccc14a`, `5c0d0c6`, `3a4eac9` (revisión del lexer, registro, alineación del
reporte, avances y caso de prueba `prefijo_kw`); Jonathan
`56b2f77`, `b95b1cf` (pruebas propias y registro); Josue `cd714e4`, `069a723`,
`bf172b7`, `aa315d1` (implementación, reporte y fixes). Fechas y evidencia de
cada presentación real en clase: pendientes de registrar por el equipo.

