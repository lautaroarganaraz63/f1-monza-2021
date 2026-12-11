# 0.006 segundos: análisis de telemetría de la clasificación del GP de Italia 2021

> *"Una pequeña diferencia puede cambiar algo más grande."*

En la clasificación del Gran Premio de Italia 2021 de Fórmula 1, en Monza,
Lando Norris superó a su compañero de McLaren, Daniel Ricciardo, por apenas
0.006 segundos. Esa diferencia fue la que separó al 4° del 5° en la grilla, y
la que definió quién largaba adelante en la carrera sprint posterior.

Este proyecto no pregunta *qué* cambió esa diferencia. Pregunta *por qué* existió.

---

## La pregunta

Gran parte del análisis de datos en el automovilismo se enfoca en los
resultados: quién fue más rápido, quién ganó, cómo queda el campeonato. Este
análisis parte de un único número, 0.006 s, y retrocede a través de los datos de
telemetría para entender dónde y cómo se construyó esa brecha a lo largo de
5.793 km de uno de los circuitos más rápidos del mundo.

---

## Herramientas

- **Python**: pandas, numpy, matplotlib
- **FastF1**: librería de código abierto para acceder a la telemetría oficial de la F1
- Fuente de datos: caché de FastF1 (tiempos y telemetría oficiales, temporada 2021)

---

## Cómo ejecutarlo

1. Instalá las dependencias:
   ```bash
   pip install fastf1 pandas numpy matplotlib
   ```
2. En la primera ejecución, FastF1 descarga y guarda en caché los datos de la
   sesión automáticamente. Puede tardar unos minutos según tu conexión.
3. Abrí el notebook y ejecutá todas las celdas en orden:
   - Versión en inglés: `F1_DR_Vs_LN_Monza2021.ipynb`
   - Versión en español: `F1_NOR_vs_RIC_Monza2021_ES.ipynb`

---

## Qué encontró el análisis

La investigación avanzó por capas:

- **Los tiempos por sector** mostraron que Norris fue más rápido en S1 y S2, y Ricciardo en S3
- **La velocidad promedio** mostró que Ricciardo fue más rápido en todas las rectas
- **El uso del acelerador** mostró que Norris pisó más el acelerador a lo largo de la vuelta
- **Los datos de freno** mostraron que Norris pasó más tiempo frenando en S1 y S2
- **La condición de los neumáticos** fue idéntica: mismo compuesto, misma edad, ambos nuevos

Al hacer zoom en cada una de las tres chicanas de Monza con superposiciones de
velocidad y freno, apareció algo específico: Norris cometió un error de frenada
visible en la Variante del Rettifilo, con un segundo frenado en plena curva.
Ricciardo, en cambio, tuvo una trazada más limpia en la Ascari y salió de esa
curva con claridad más rápido.

Aun así, Norris ganó la sesión por seis milésimas de segundo.

---

## Limitaciones

La telemetría disponible en FastF1 incluye velocidad, acelerador y un canal de
freno booleano (activado/desactivado, no presión de freno). Alcanza para
identificar *dónde* ocurrieron las diferencias, pero no siempre *por qué*. Las
ventajas de Norris en S1 y S2 no pudieron aislarse en una única curva o momento:
la brecha parece repartirse a lo largo de toda la distancia en lugar de
concentrarse en un solo lugar.

Esa es la conclusión honesta del análisis: a esta escala, 0.006 segundos pueden
ser simplemente el residuo de mil microdecisiones que la telemetría, con esta
resolución, no puede descomponer por completo.

---

## Por qué este proyecto

Lo hice para demostrar que el análisis de datos no está atado a un dominio. Las
mismas herramientas que se usan para analizar datos financieros o de negocio se
pueden aplicar a cualquier conjunto de datos estructurados, incluso uno generado
a 300 km/h. FastF1 era nueva para mí al empezar este proyecto; lo importante es
el análisis y las preguntas que plantea.