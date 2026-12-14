# Análisis de un salto vertical

[![Tecnologías](https://skillicons.dev/icons?i=py)](https://skillicons.dev)

Calcula la altura, la fuerza, la velocidad y la potencia de un salto vertical a partir de los datos del acelerómetro de un móvil.

![Análisis de un salto vertical](docs/preview.jpg)

## Qué hace

- Lee las medidas del acelerómetro desde un Excel y suaviza la señal con un filtro de Savitzky-Golay.
- Localiza los puntos de interés del salto: impulso, aceleración máxima e impacto.
- Integra la aceleración para obtener velocidad, fuerza, potencia y altura, y guarda cada gráfica como imagen.

## Resultados

Con el salto de `quique.xlsx` y una masa de 60 kg, el script imprime la velocidad de despegue y la altura. La fuerza y la potencia máximas son los picos de sus curvas:

| Medida | Valor |
|---|---|
| Velocidad de despegue | 3,13 m/s |
| Altura del salto | 0,50 m |
| Fuerza máxima de las piernas | 1.498 N, unas 2,5 veces el peso |
| Potencia máxima | 4.224 W, unos 70 W por kilo |

La altura sale de la velocidad de despegue (h = v² / 2g), así que depende de que la integración de la aceleración no acumule error.

## Cómo ejecutarlo

```bash
pip install numpy pandas matplotlib openpyxl "scipy<1.14"
python física.py
```

El fichero de datos y la masa del saltador se cambian al principio del script (`fichero` y `masa`).

## Contenido

| Fichero | Qué es |
|---|---|
| `física.py` | Análisis completo y generación de gráficas |
| `quique.xlsx` | Medidas de un salto (tiempo y aceleración en los tres ejes) |
| `*.png` | Gráficas generadas: aceleración, señal suavizada, fuerza, velocidad y potencia |
| `docs/` | Imagen de cabecera, montada con las gráficas del script |

---

Proyecto multidisciplinar de Programación, Matemáticas y Física del Grado en Tecnología Digital y Multimedia (UPV). Forma parte de mi [portfolio](https://quique-such.github.io/portafolio/).
