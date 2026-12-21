# P2_ORGA_G10 — Práctica 2: Contadores Síncronos y Unidad Aritmética (ALU)

## Descripción
Módulo de control de inventario para bodegas pequeñas implementado con lógica digital discreta TTL (sin computadora ni microcontrolador). El proyecto se divide en dos secciones:

- **Sección A — Contador síncrono descendente (9 a 0):** construido con flip-flops tipo D (`74LS74`), lógica combinacional (`74LS08` y `74LS32`), señal de reloj de ~1 Hz generada por un temporizador `NE555` en configuración astable y un decodificador `74LS47` con display de 7 segmentos. Cuando el conteo llega a `0`, activa una alarma de LED rojo y buzzer mediante un transistor NPN (`2N2222A`) para avisar que el producto se agotó.
- **Sección B — Unidad Aritmético-Lógica (ALU):** simulada en Proteus; opera dos cantidades de `0` a `9`, indica cuál es mayor y muestra el resultado en formato decimal en displays de 7 segmentos.

Las funciones lógicas del contador se obtuvieron a partir de la tabla de estados y la tabla de excitación del flip-flop D, y se simplificaron mediante mapas de Karnaugh tomando las combinaciones de `10` a `15` como casillas *don't care* (`X`).

## Estados y ecuaciones del contador (Sección A)

| Estado (`Q3 Q2 Q1 Q0`) | No. | Siguiente estado (`Q3+ Q2+ Q1+ Q0+`) | No. | `D3 D2 D1 D0` | Alarma (`A`) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 0 0 1 | 9 | 1 0 0 0 | 8 | 1 0 0 0 | 0 |
| 1 0 0 0 | 8 | 0 1 1 1 | 7 | 0 1 1 1 | 0 |
| 0 1 1 1 | 7 | 0 1 1 0 | 6 | 0 1 1 0 | 0 |
| 0 1 1 0 | 6 | 0 1 0 1 | 5 | 0 1 0 1 | 0 |
| 0 1 0 1 | 5 | 0 1 0 0 | 4 | 0 1 0 0 | 0 |
| 0 1 0 0 | 4 | 0 0 1 1 | 3 | 0 0 1 1 | 0 |
| 0 0 1 1 | 3 | 0 0 1 0 | 2 | 0 0 1 0 | 0 |
| 0 0 1 0 | 2 | 0 0 0 1 | 1 | 0 0 0 1 | 0 |
| 0 0 0 1 | 1 | 0 0 0 0 | 0 | 0 0 0 0 | 0 |
| 0 0 0 0 | 0 | 1 0 0 1 | 9 | 1 0 0 1 | 1 |

- Los estados `10` a `15` (`1010`–`1111`) no se utilizan y se tratan como *don't care* (`X`) en los mapas de Karnaugh.
- La alarma `A` únicamente se activa en el estado `0` (`0000`) y se apaga al volver a `9` en el siguiente pulso.

**Ecuaciones simplificadas:**
- `D3 = Q3'·Q2'·Q1'·Q0' + Q3·Q0`
- `D2 = Q2·Q0 + Q2·Q1 + Q3·Q0'`
- `D1 = Q1·Q0 + Q3·Q0' + Q2·Q1'·Q0'`
- `D0 = Q0'`
- `A  = Q3'·Q2'·Q1'·Q0'`

**Tabla de excitación del flip-flop D:**

| `Q` | `Q+` | `D` |
| :---: | :---: | :---: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## Reloj 555 (configuración astable)
- **Fórmula:** `f = 1.44 / ((R1 + 2·R2) · C)`
- **Valores utilizados:** `C = 10 µF` (electrolítico), `R1 = 10 kΩ`, `R2 = 68 kΩ` (teórica: `67 kΩ`, se tomó el valor comercial más cercano)
- **Frecuencia obtenida:** `≈ 0.986 Hz` (error relativo de `1.37 %` respecto a `1 Hz`)
- **Tiempos:** en alto `≈ 0.54 s`, en bajo `≈ 0.47 s`, periodo `≈ 1.01 s`, ciclo de trabajo `≈ 53.4 %`

## Componentes (Contador — Sección A)

| Componente | Código / especificación |
| :--- | :--- |
| Flip-flop tipo D | `74LS74` (2 integrados) |
| Compuerta AND | `74LS08` |
| Compuerta OR | `74LS32` |
| Decodificador BCD a 7 segmentos | `74LS47` |
| Temporizador (reloj astable) | `NE555` |
| Transistor NPN (alarma) | `2N2222A` |
| Resistencias | `330 Ω`, `1 kΩ`, `10 kΩ`, `68 kΩ` |
| Capacitores | `10 µF` (electrolítico), `10 nF` (pin CV del 555) |
| Display de 7 segmentos | 1 unidad (contador físico) |
| Alarma visual y sonora | LED indicador (rojo; `LED-YELLOW` en Proteus) y buzzer |
| Control de reinicio | Pulsador (reset a `9`) |
| Alimentación | Fuente estable de `5 V` |
| Prototipado | Protoboard y placa PCB (módulo de reloj 555) |

### Casos de prueba de la ALU (Sección B)
 
| Caso | `A` | `B` | Control `A` | Control `B` | `S` | Resultado esperado | LED esperado |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 9 | 9 | 0 | 0 | 0 | 18 (suma) | `A = B` |
| 2 | 7 | 3 | 1 | 0 | 0 | 4 (resta) | `A > B` |
| 3 | 9 | 9 | 0 | 1 | 0 | 81 (producto) | `A = B` |
| 4 | 2 | 9 | 0 | 1 | 0 | 18 (producto) | `A < B` |
| 5 | 8 | 6 | 0 | 1 | 0 | 48 (producto) | `A > B` |
| 6 | 8 | 6 | 0 | 1 | 1 | 8 (mayor) | `A > B` |
| 7 | 4 | 4 | 0 | 1 | 1 | 4 (mayor) | `A = B` |

## Archivos de Proteus

| Archivo | Descripción |
| :--- | :--- |
| `Seccion A.pdsprj` | Circuito contador síncrono descendente (`9` a `0`) con reloj 555 y alarma |
| `Seccion B.pdsprj` | Circuito de Unidad Aritmético-Lógica (ALU) |

## Uso
1. Conectar la fuente estable de `5 V`.
2. Presionar el pulsador de reset para iniciar el contador en `9` (si se requiere).
3. El reloj `555` enviará pulsos de `≈ 0.986 Hz` para decrementar automáticamente la cuenta de `9` hasta `0` en el display.
4. Al llegar a `0`, se encenderá el LED y sonará el buzzer para indicar que el inventario se agotó; en el siguiente pulso volverá a `9`.

## Simulación
Abrir los archivos `.pdsprj` en Proteus:
- En `Seccion A.pdsprj`, se excluyó el `555` de la simulación y se colocó un reloj digital (`U11:B(CLK)`) junto con un `LOGICSTATE` en lugar del pulsador para comprobar sin errores la secuencia `9 → 0 → 9` y el reset.
- En `Seccion B.pdsprj`, variar los estados lógicos de entrada (`LOGICSTATE`) para probar dos números de `0` a `9`, la comparación entre ambos y el resultado decimal en los dos displays.

## Montaje físico
El contador síncrono descendente (`Sección A`) se armó en protoboard siguiendo el diseño de Proteus, mientras que el reloj astable con el `NE555` se montó en una placa PCB independiente conectada al protoboard mediante bornera. La `Sección B` (ALU) se implementó únicamente en simulación.

## Problemas encontrados y solución

| Problema | Causa | Solución |
| :--- | :--- | :--- |
| El contador se saltaba estados o fallaba al simular | Conexiones erróneas en las entradas lógicas de los flip-flops | Revisar los estados lógicos de cada pin en Proteus y corregir el cableado |
| Conflictos en la simulación con el reloj 555 | Comportamiento propio del simulador con el temporizador astable | Excluir el `555` en la simulación y usar una señal de reloj digital para probar la secuencia |
| Dificultad para probar el reset en simulación | Interacción con el pulsador en el entorno simulado | Reemplazar temporalmente el pulsador por un `LOGICSTATE` para validar el reinicio a `9` |

## Recomendaciones
- Verificar la alimentación estable de `5 V` y la polarización de todos los integrados (`74LS74`, `74LS08`, `74LS32`: VCC en pin 14 y GND en pin 7; `74LS47`: VCC en pin 16 y GND en pin 8).
- Usar cables cortos y colores diferenciados para VCC, GND, señal de reloj y líneas lógicas.
- Armar y probar el circuito por bloques: primero el reloj `555`, luego flip-flops y compuertas, después el decodificador `74LS47` con el display y finalmente la alarma (`2N2222A`, LED y buzzer).
- Revisar la polaridad del capacitor electrolítico (`10 µF`), del LED y del buzzer, además de la orientación del transistor `2N2222A`, antes de energizar.

## Integrantes / Colaboradores

| Nombre | Carné |
| :--- | :--- |
| Danya Nicolle Gómez Ruiz | 202503869 |
| Ixchel Panjoj García | 202504845 |
| Angel Emilio Ruiz Lopez | 202501915 |
| Gabriel Andres Sales Mejía | 202505058 |
| Jeimy Mariana González López | 202504807 |
| Gustavo Adolfo Hernandez Pérez | 202407756 |

## Auxiliar
Josué Antonio Cux Barrientos (JosuCx)
