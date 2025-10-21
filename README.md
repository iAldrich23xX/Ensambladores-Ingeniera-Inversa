# Ensambladores en Ingeniería Inversa

Este documento recopila las instrucciones más comunes utilizadas en procesos de **ingeniería inversa**, **análisis de binarios**, o **desensamblado de código ejecutable**.  
El objetivo es ofrecer una referencia rápida y clara del propósito de cada instrucción del lenguaje ensamblador (x86/x64).

---

## Instrucciones Aritméticas

| Instrucción | Descripción |
|--------------|--------------|
| `ADD` | Suma dos valores. |
| `SUB` | Resta dos valores. |
| `MUL` | Multiplica dos valores. |
| `DIV` | Divide dos valores. |
| `INC` | Incrementa un valor en 1. |
| `DEC` | Decrementa un valor en 1. |

---

## Instrucciones Lógicas y de Bits

| Instrucción | Descripción |
|--------------|--------------|
| `AND` | Operación AND bit a bit. |
| `OR` | Operación OR bit a bit. |
| `XOR` | Operación XOR bit a bit. |
| `TEST` | Operación AND sin guardar el resultado (solo modifica los flags). |
| `SHL` | Desplaza bits a la izquierda. |
| `SHR` | Desplaza bits a la derecha. |
| `ROL` | Rota bits a la izquierda. |
| `ROR` | Rota bits a la derecha. |

---

## Control de Flujo

| Instrucción | Descripción |
|--------------|--------------|
| `JMP` | Salta a otra dirección de código (incondicional). |
| `CALL` | Llama a una subrutina (función). |
| `RET` | Retorna de una subrutina. |
| `INT` | Invoca una rutina de interrupción. |
| `CLI` | Deshabilita interrupciones. |
| `NOP` | No realiza ninguna acción (usada para alineación o relleno). |

---

## Instrucciones de Comparación y Saltos Condicionales

| Instrucción | Descripción |
|--------------|--------------|
| `CMP` | Compara dos valores y ajusta los flags. |
| `JE` | Salta si los valores son iguales. |
| `JNE` | Salta si los valores **no** son iguales. |
| `JA` | Salta si el valor es mayor. |
| `JAE` | Salta si es mayor o igual. |
| `JB` | Salta si es menor. |
| `JBE` | Salta si es menor o igual. |
| `JG` | Salta si es mayor. |
| `JGE` | Salta si es mayor o igual. |
| `JL` | Salta si es menor. |
| `JLE` | Salta si es menor o igual. |

---

## Manejo de Registros y Memoria

| Instrucción | Descripción |
|--------------|--------------|
| `MOV` | Mueve (copia) un valor de un lugar a otro. |
| `LEA` | Carga la dirección efectiva de una variable. |
| `PUSH` | Coloca un valor en la pila. |
| `POP` | Saca un valor de la pila. |

---

- Todas las instrucciones afectan uno o más **flags del CPU**, los cuales determinan el resultado de operaciones y los comportamientos de salto.  
- Las variantes de salto (`Jxx`) dependen del estado de estos flags (Zero Flag, Carry Flag, Sign Flag, etc.).  
- Este documento se centra en la arquitectura **x86/x64** (Intel/AMD).  
- Ideal para análisis con herramientas como **IDA Pro**, **Ghidra**, **Radare2** o **x64dbg**.
