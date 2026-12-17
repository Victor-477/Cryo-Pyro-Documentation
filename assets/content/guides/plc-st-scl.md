# PLC Target — IEC 61131-3 Structured Text (CODESYS ST & Siemens TIA Portal SCL)

> [!NOTE]
> The Burnout ST/SCL backend (`--backend st` / `--backend scl`) emits deterministic, shape-verified IEC 61131-3 source files. Generated `.st` and `.scl` outputs have **not** been compiled inside a physical PLC vendor IDE on the development machine — always run the vendor syntax check and simulate before downloading to hardware.

## Supported Deterministic Subset

- Types: `int` → `DINT`, `number` → `LREAL`, `bool` → `BOOL`, `struct` → `TYPE ... STRUCT ... END_STRUCT; END_TYPE`, payload-less `enum` → `TYPE ... DINT` / constants.
- Control flow: `if`/`else if`/`else`, `while`, `do`/`while` (`REPEAT ... UNTIL`), counted `for` (`FOR ... TO ... BY 1 DO`), `switch` and `match` over enums (`CASE ... OF ... END_CASE`).
- Units: returning functions compile to `FUNCTION`; `void` functions and module-state programs compile to `FUNCTION_BLOCK` (`FB_CryoMain`).
- Refused by class with explicit diagnostics: dynamic strings, maps, closures/lambdas, HTTP, file/OS I/O, concurrency (`spawn`/`await`), and LLM/agent builtins.

## Compiling Examples

```bash
# CODESYS ST (.st)
python Burnout/cryoc.py Cryo/examples/plc/conveyor.cryo --backend st -o build/conveyor.st
python Burnout/cryoc.py Cryo/examples/plc/part_counter.cryo --backend st -o build/part_counter.st
python Burnout/cryoc.py Cryo/examples/plc/state_machine.cryo --backend st -o build/state_machine.st

# Siemens TIA Portal SCL (.scl)
python Burnout/cryoc.py Cryo/examples/plc/conveyor.cryo --backend scl -o build/conveyor.scl
```

## Importing into Siemens TIA Portal (SCL)

1. Open your S7-1200 / S7-1500 project in **TIA Portal**.
2. In the project tree, expand **PLC → External source files** and double-click **Add new external file**.
3. Select the generated `.scl` file (`conveyor.scl`, `part_counter.scl`, or `state_machine.scl`).
4. Right-click the imported `.scl` file and choose **Generate blocks from source**.
5. Compile the generated `UDT`, `FC`, and `FB` blocks and verify in **PLCSIM** before deploying to hardware.

## Importing into CODESYS (Structured Text)

1. Open your **CODESYS V3** project.
2. Create a **DUT** for each `TYPE ... END_TYPE` block and a **POU** (`FUNCTION` or `FUNCTION_BLOCK`, Language: **Structured Text (ST)**) for each function/FB — or import via **Project → Import PLCopenXML / Text**.
3. Paste the `VAR_INPUT` / `VAR` declarations into the declaration pane and the body into the implementation pane.
4. Run **Build → Generate Code** (F11) and validate with **Online → Simulation**.
