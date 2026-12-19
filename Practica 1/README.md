# P1_ORGA_G10 — Práctica 1: Visualizador de 7 segmentos con LEDs

## Descripción

Visualizador de 7 segmentos (un LED por segmento) que muestra uno por uno los caracteres de la palabra asignada al grupo, "FLOR09", con ayuda de la combinación de 4 entradas (W, X, Y, Z)

El circuito utiliza lógica combinacional con 2 tipos de componentes:
- Compuertas transistorizadas (NPN 2N2222A) en los segmentos a, b, c, d y f
- Compuertas lógicas TTL (74LS08, 74LS32, 74LS04) en los segmentos e y g

Las funciones booleanas se simplificaron con ayuda de los mapas de Karnaugh, usando como casillas "don't care" aquellas combinaciones de entrada a las que no se les asignó ningún carácter

## Entradas

| W X Y Z | Carácter |
|---|---|
| 0 0 0 0 | F |
| 0 0 0 1 | L |
| 0 0 1 0 | O |
| 0 0 1 1 | R |
| 0 1 0 0 | 0 |
| 0 1 0 1 | 9 |

- La O y el 0 se muestran igual en el display y se distinguen solo por su combinación de entrada.

## Componentes

| Componente | Código / especificación |
|---|---|
| Compuerta AND | 74LS08 |
| Compuerta OR | 74LS32 |
| Compuerta NOT | 74LS04 |
| Transistor NPN | 2N2222A |
| Resistencias | 330 Ω, 1 kΩ, 10 kΩ |
| LEDs | 1 por segmento (a–g) |
| Entradas | DIP switch / pulsadores |
| Alimentación | Fuente de 5 V |

## Uso

1. Conectar la fuente de 5 V
2. Dejar los 4 interruptores en 0 para iniciar
3. Poner una combinación válida de W, X, Y, Z de la tabla y leer el carácter en los LEDs (W no influye en los caracteres)

## Simulación

Abrir el archivo `.pdsprj` con Proteus 8 Professional y cambiar los interruptores de entrada para ver cada carácter deseado según las combinaciones válidas de la tabla.

## Montaje físico

El circuito se armó en protoboard siguiendo el diseño de Proteus. Cada segmento (a–g) se probó por separado antes de conectar el display completo.

### Problemas encontrados y solución

| Problema | Causa | Solución |
|---|---|---|
| Un segmento no enciende | Cable flojo en la protoboard | Revisar y presionar bien cada conexión |
| El segmento enciende con la combinación equivocada | Cable conectado en la fila o pin incorrecto | Comparar el montaje con el diagrama de Proteus y corregir la conexión |
| El LED no enciende aunque la lógica es correcta | LED conectado al revés | Verificar la polaridad (pata larga = ánodo) |

### Recomendaciones

- Armar y probar un segmento a la vez.
- Usar cables cortos y de colores distintos para entradas, VCC y GND.
- Verificar que todos los integrados (74LS08, 74LS32, 74LS04) tengan VCC en el pin 14 y GND en el pin 7.

## Integrantes / Colaboradores

| Nombre | Carné |
|---|---|
| Danya Nicolle Gómez Ruiz | 202503869 |
| Ixchel Panjoj García | 202504845 |
| Angel Emilio Ruiz Lopez | 202501915 |
| Gabriel Andres Sales Mejía | 202505058 |
| Jeimy Mariana González López | 202504807 |
| Gustavo Adolfo Hernandez Pérez | 202407756 |

## Auxiliar

JosuCx
