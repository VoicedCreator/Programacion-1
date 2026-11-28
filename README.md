# Programación 1

Repositorio de ejercicios y programas desarrollados durante la materia de Programación 1. Incluye prácticas de Python y PSeInt sobre figuras, juegos, cálculos y generación de datos.

## Contenido

| Programa | Función |
| --- | --- |
| `CalculadoraIMC/imc_validacion (2).psc` | Solicita edad, peso y altura, calcula el índice de masa corporal y muestra la categoría correspondiente; requiere tener al menos 20 años. |
| `OperacionRescate/OpRescate.psc` | Analiza las calificaciones de exámenes de varios estudiantes y presenta sus posibilidades de calificación. |
| `CURP16/CURPClave (1).psc` | Solicita datos personales y genera los primeros 16 caracteres de una CURP. |
| `GenioYFigura/GenioYFigura 1.py` | Dibuja en la terminal figuras geométricas llenas y huecas a partir de una dimensión impar y un símbolo. |
| `BlackJack/blackjack 1.py` | Presenta una versión gráfica del juego Blackjack usando Tkinter. |

## Requisitos

- **Programas Python:** Python 3. El juego Blackjack también requiere Tkinter, que suele incluirse con Python.
- **Programas PSeInt:** PSeInt para abrir y ejecutar los archivos `.psc`.
- Clonar o descargar este repositorio para acceder a los archivos.

## Cómo ejecutar los programas

### Genio y Figura (Python)

El programa solicita una dimensión impar entre 5 y 25, un símbolo y la figura que desea dibujar.

**Requisitos:** Python 3.

**Ubicación:** `GenioYFigura/GenioYFigura 1.py`

Desde la carpeta raíz del repositorio, ejecuta:

```bash
python "GenioYFigura/GenioYFigura 1.py"
```

En algunos equipos el comando puede ser `python3` en lugar de `python`.

### Otros programas

- Para iniciar Blackjack, ejecuta `python "BlackJack/blackjack 1.py"`. Se abrirá su ventana gráfica.
- Para usar un archivo `.psc`, abre la carpeta del repositorio en PSeInt, selecciona el archivo y utiliza la opción **Ejecutar**.

## Ejemplo de funcionamiento

En esta ejecución de Genio y Figura se eligió una dimensión de 5, el símbolo `*` y la opción 2 (rombo):

```text
Introduce la dimensión impar (>=5 y <= 25): 5
Introduce el símbolo: *
1. Reloj de arena
2. Rombo
3. Moño
4. Copa
5. Reloj de arena hueco
6. Rombo hueco
7. Moño hueco
8. Copa hueca
9. Todas las figuras
0. Salir
Elige una opción: 2
  *
 ***
*****
 ***
  *

1. Reloj de arena
2. Rombo
3. Moño
4. Copa
5. Reloj de arena hueco
6. Rombo hueco
7. Moño hueco
8. Copa hueca
9. Todas las figuras
0. Salir
Elige una opción: 0
Hasta luego.
```

## Captura de pantalla

Guarda una captura de la ejecución de Genio y Figura con este nombre dentro de una carpeta `capturas` en la raíz del repositorio:

`capturas/genio-y-figura.png`

Cuando agregues el archivo, esta referencia mostrará la imagen en GitHub:

![Ejecución de Genio y Figura](capturas/genio-y-figura.png)

## Autor

Ossiel Lizarraga Jimenez y Ricardo Medina Cordova.
