# Organización Computacional — Grupo 10

## Introducción

Este repositorio contiene el desarrollo de las prácticas del curso de **Organización Computacional**, correspondientes al período de vacaciones de diciembre de 2026 de la Universidad de San Carlos de Guatemala.

En él se presentan los diseños, simulaciones, documentación y evidencias de los circuitos digitales desarrollados durante el curso, aplicando conceptos de lógica combinacional, secuencial y sistemas digitales.

## Prácticas

### Práctica 1 — Visualizador de 7 segmentos con LEDs

Desarrollo de un visualizador de 7 segmentos capaz de representar los caracteres de la palabra **FLOR09**, utilizando cuatro entradas binarias, compuertas lógicas TTL y transistores 2N2222A. Se implementaron y simplificaron las funciones booleanas mediante mapas de Karnaugh.

### Práctica 2 — Contadores Síncronos y Unidad Aritmética (ALU)

Diseño e implementación de un módulo de control de inventario mediante lógica digital discreta. Incluye un contador síncrono de 4 bits con reloj 555, display de 7 segmentos y alarma, además de una unidad aritmético-lógica (ALU) simulada en Proteus para realizar operaciones aritméticas y comparar cantidades.

En la variante asignada al Grupo 10, el contador es descendente (9 → 0 → 9), está construido con flip-flops D (74LS74) y funciona con un reloj 555 de 1 Hz. Al llegar a 0 ("producto agotado") se activan un LED rojo y un buzzer, y un botón de reset regresa el conteo a 9. El diseño del contador se simuló en Proteus y se organizó por bloques (reloj, flip-flops, lógica de control, decodificador y alarma) para facilitar su montaje en protoboard.

## Participantes

| Nombre | Carné |
|---|---|
| Danya Nicolle Gómez Ruiz | 202503869 |
| Ixchel Panjoj García | 202504845 |
| Angel Emilio Ruiz Lopez | 202501915 |
| Gabriel Andres Sales Mejía | 202505058 |
| Jeimy Mariana González López | 202504807 |
| Gustavo Adolfo Hernandez Pérez | 202407756 |

## Auxiliar

**JosuCx**

---

Universidad de San Carlos de Guatemala   
Curso: Organización Computacional (964)  
