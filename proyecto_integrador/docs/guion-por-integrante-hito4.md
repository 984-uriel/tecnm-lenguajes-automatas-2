# Guion por integrante · Hito 4 — backend, ELF y demo final

> **Nota:** documento de estudio para la defensa del Hito 4. Provisional: se
> ajusta o retira cuando el hito quede entregado y aceptado.

Guion de respaldo para la **demo final de 5 minutos** del Hito 4 (backend
x86-64, ELF y binario ejecutable). Cada integrante sabe **qué ejecutar** y
**qué responder** si el docente lo cuestiona. La demo pide tres programas: uno
anidado, uno con errores y uno con la optimización visible (sección 5).

Práctica previa en Windows (esperado): `python tests\run.py --hito4` → **16/16**,
`python tests\run.py` → **20/20**, `python pruebas\run.py` → **32/32**,
`.\verificar-windows.ps1` → **20/20**.

---

## 0. Preparar la PC de la demo

Desde PowerShell, dentro de `proyecto_integrador/`:

```powershell
gcc -std=c11 -Wall -Wextra -Werror -O2 -o lenguajito.exe src\*.c
python tests\run.py --hito4      # 16/16
python tests\run.py              # 20/20
python pruebas\run.py            # 32/32
.\verificar-windows.ps1          # 20/20
```

En Linux / GitHub Codespaces:

```bash
cd proyecto_integrador
make && make test-hito4   # 16/16
make test                 # 20/20 + propias + DCE
make demo-bin             # deja el ELF build/anidado
readelf -h build/anidado  # ELF64 x86-64, ejecutable
```

**Plan B si la PC falla:** el CI verde en GitHub Actions desde el celular
([equipo](https://github.com/josue6martin/tecnm-lenguajes-automatas-2/actions) /
[individual](https://github.com/984-uriel/tecnm-lenguajes-automatas-2/actions)),
y las cinco etiquetas visibles en la pestaña *Tags*.

**Dato clave si preguntan por Windows:** en Windows `--run` interpreta el AST
(opción permitida desde el Hito 2) porque el ensamblador generado usa
`printf@PLT`, que es de Linux; el ELF nativo se produce en Linux con
`make demo-bin`. La salida de ambos es idéntica.

---

## 1. Ingrid — el ensamblador `--asm` (estructura AT&T) · 1 minuto

**Comando:**

```powershell
.\lenguajito.exe tests\validos\01_suma.lj --asm
```

Entrada: `print(1 + 2 * 3);`

**Salida real:**

```asm
.text
.globl main
main:
    pushq %rbp
    movq %rsp, %rbp
    subq $0, %rsp
    movl $7, %esi
    leaq .Lformato(%rip), %rdi
    xorl %eax, %eax
    call printf@PLT
    xorl %eax, %eax
    leave
    ret
.section .rodata
.Lformato:
    .asciz "%d\n"
.section .note.GNU-stack,"",@progbits
```

**Qué decir:**

- Es **AT&T**: destino a la derecha (`movl $7, %esi`), operandos con `%` para
  registros y `$` para literales — no el Intel que suelen ver en otros cursos.
- **`.text`** es la sección de código y **`.globl main`** exporta el punto de
  entrada; sin eso el enlazador no encuentra `main`.
- **Prólogo:** `pushq %rbp` guarda el marco anterior y `movq %rsp, %rbp`
  ancla la pila. **Epílogo:** `leave` restaura y `ret` regresa. Todo lo que
  está en medio es el cuerpo.
- El `7` viene del plegado: `1 + 2 * 3` ya se resolvió en el TAC (Hito 3), así
  que el backend solo emite un literal. Aquí se ve **la optimización llegando
  hasta el binario**.
- `.section .rodata` guarda el formato `"%d\n"` que usa `printf`.

**Preguntas típicas:**

- *¿Quién genera esto?* → `src/codegen.c`, desde el TAC que emite `src/tac.c`.
- *¿Por qué no hay `add`?* → porque `1 + 2 * 3` se plegó a `7` en el TAC; el
  backend no repite trabajo ya resuelto.
- *¿Qué es `%rip`?* → la dirección base para llegar a `.Lformato` en modo
  posicion independiente (PIC), como exige Linux x86-64.
- *¿Se puede ensamblar en Windows?* → `as` lo **acepta** (probado: el único
  escollo es `.note.GNU-stack` y el enlace con `printf@PLT`, ambos de Linux).
  El binario oficial se arma en Linux.

---

## 2. Jonathan — el binario ELF y `--run` real · 1.5 minutos

**Comandos:**

```powershell
.\lenguajito.exe tests\validos\08_anidado.lj --run
```

Salida:

```text
1
2
4
3
6
9
```

En Linux (o en el artefacto del CI):

```bash
make demo-bin
readelf -h build/anidado | head -5
./build/anidado          # misma salida: 1 2 4 3 6 9
```

**Qué decir:**

- `08_anidado.lj` tiene **dos `while` anidados** que imprimen la tabla de
  multiplicar: el programa anidado que pide la demo.
- `--run` en Linux ejecuta **el binario generado**, no un intérprete: el
  compilador bajó TAC → ensamblador → `as` → `ld` → ELF.
- `readelf -h` confirma `ELF64` / `x86-64` / `EXEC (Executable file)`; el
  workflow lo corre en **cada** corrida del CI y sube el ELF como artefacto.
- La salida es **idéntica** a la del intérprete de Windows: mismo programa,
  mismo resultado, dos caminos distintos hasta él.
- El `--tac` de este mismo programa muestra el flujo que ya vimos en el
  Hito 3 (`L1:`…`L4:`, `_t0`…`_t4`), o sea que el backend consume exactamente
  ese código intermedio.

**Preguntas típicas:**

- *¿Qué pasos hay entre el TAC y el binario?* → `codegen.c` emite AT&T, el
  workflow invoca `as` (ensambla) y `ld`/`gcc` (enlaza) y queda el ELF.
- *¿Y en Windows?* → `--run` interpreta el AST, opción permitida desde el
  Hito 2; la salida documentada es la misma. Un PE de Windows **no** sustituye
  al ELF que exige el hito.
- *¿Por qué `printf@PLT`?* → llamada a la librería C vía la tabla de
  enlace dinámico, el mecanismo estándar en Linux.
- *¿Dónde quedó el binario?* → `build/anidado`, junto a `build/anidado.s`.

---

## 3. Josue — pruebas, verificación y CI · 1.5 minutos

**Comandos:**

```powershell
python tests\run.py --hito4      # → Hito 4: 16/16
python tests\run.py              # → todos: 20/20
python pruebas\run.py            # → Propias: 32/32
python pruebas\run_hito1.py      # → Hito 1 propias: 11/11
.\verificar-windows.ps1          # → Windows: 20/20
```

**Qué decir:**

- `test-hito4` = los válidos con `--run`, los inválidos con `--check`, la
  revisión de TAC sin operaciones entre constantes y la revisión de `--asm`
  (exige `.globl` y `ret`): **16/16**.
- `make test` completo = **20/20** doradas más **32/32** propias, el harness
  `pruebas/dce.c` (elimina temporales muertos y conserva los vivos) y las
  **11/11** del Hito 1.
- El workflow de GitHub Actions corre en Linux: `make clean && make`, los
  cuatro `make test-hitoN`, `make test`, `make demo-bin`, `readelf -h
  build/anidado`, `bash practicar-linux.sh` y después una corrida con
  `-fsanitize=address,undefined`.
- Corrida verde del **2026-12-01**: [equipo](https://github.com/josue6martin/tecnm-lenguajes-automatas-2/actions/runs/46603270820)
  e [individual](https://github.com/984-uriel/tecnm-lenguajes-automatas-2/actions/runs/46607898162).
- **No se tocó `tests/`**: las doradas son el contrato del curso.
- Etiquetas publicadas el **2026-12-10**: `v0.4-hito4` y `v1.0-hito4`.

**Preguntas típicas:**

- *¿Qué mide `--hito4` exactamente?* → `tests/run.py`, funciones
  `revisar_validos()`, `revisar_invalidos()`, `revisar_tac()` y `revisar_asm()`.
- *¿Qué pasaría si modificara `tests/`?* → 0 en el criterio "Pruebas": las
  doradas son el contrato y no se cambian.
- *¿Cómo sabes que no hay fugas de memoria?* → la corrida con AddressSanitizer
  y UndefinedBehaviorSanitizer del workflow termina en verde.
- *¿Cuánto tarda la CI?* → minutos; si falla, se ve el log paso a paso.

---

## 4. Preguntas generales (cualquiera de los tres debe responder)

- **¿Cuál es el pipeline completo del compilador?**
  > "Lexer → parser → AST → semántica → TAC con plegado y DCE → ensamblador
  > AT&T → `as`/`ld` → ELF. Cada etapa tiene su archivo en `src/`."

- **¿Qué hizo el Hito 4 respecto al 3?**
  > "Bajamos de código intermedio a máquina: `codegen.c` emite AT&T y el
  > workflow enlaza el ELF. El TAC, el parser y la semántica no cambiaron."

- **¿Cuántas líneas o funciones hay?**
  > "`src/` son 10 archivos `.c` y 2 `.h`, alrededor de 640 líneas; el
  > backend (`codegen.c`) es el más nuevo."

- **¿Por qué el plegado se nota en el ensamblador?**
  > "Porque `1 + 2 * 3` se resuelve en el TAC: el ensamblador solo carga el
  > literal `7`. Si no hubiera plegado, veríamos `imul` y `add`."

- **¿Qué pasa si el docente pide un programa nuevo en vivo?**
  > "Se escribe un `.lj` y se pasa por `--tokens`, `--ast`, `--check`, `--tac`,
  > `--asm` y `--run`: los seis modos del mismo binario."

- **¿Quién hizo qué?** → Ver la tabla de `docs/entrega_hito4.md` y el README;
  cada integrante explica cualquier parte que aparezca ahí.

---

## 5. Los tres programas de la demo (los pide el DoD)

| # | Qué mostrar | Comando | Salida esperada |
| :--- | :--- | :--- | :--- |
| 1 | **Programa anidado** | `.\lenguajito.exe tests\validos\08_anidado.lj --run` | `1 2 4 3 6 9` (una línea por valor) |
| 2 | **Uno con errores** | `.\lenguajito.exe tests\invalidos\02_redeclaracion.lj --check` | `error E02` en `2:5`, código de salida `1` |
| 3 | **Optimización visible** | `.\lenguajito.exe tests\tac\01_folding.lj --tac` | `print 10` (sin `_t0 = 2 * 3`) |

Complementos por si sobra tiempo:

- Segundo error: `.\lenguajito.exe tests\invalidos\01_no_declarada.lj --check`
  → `error E01` en `1:7` (variable no declarada).
- El mismo `08_anidado.lj` con `--tac` muestra `L1:`…`L4:` y `_t0`…`_t4`.
- `--asm` de `01_suma.lj` (sección 1) para cerrar con el ensamblador real.

---

## 6. Antes de presentar (checklist del equipo)

1. `python tests\run.py --hito4` en **16/16** y `python tests\run.py` en
   **20/20** en la PC de la demo.
2. `python pruebas\run.py` en **32/32** y `.\verificar-windows.ps1` en
   **20/20**.
3. Los tres ensayaron su minuto en voz alta (5 minutos en total).
4. Cada quien sabe responder **todas** las preguntas de la sección 4.
5. Actions verde a la mano en el celular (plan B).
6. Tags: `v0.4-hito4` y `v1.0-hito4` ya están publicados (2026-12-10); se
   muestran en la pestaña *Tags* del repositorio.
