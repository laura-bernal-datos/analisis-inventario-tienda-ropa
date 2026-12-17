# Análisis de inventarios en una tienda de ropa de barrio

Proyecto de grado de la **Especialización en Ciencia de Datos y Analítica** (UNAD, 2026).
Análisis diagnóstico y descriptivo de ventas e inventario de una tienda de ropa de barrio en Madrid, Cundinamarca, que no tenía un sistema formal de inventarios.

## El problema

En las tiendas pequeñas las compras se deciden por experiencia o intuición. Eso deja plata quieta en productos que no se venden y genera faltantes en los que sí se venden. La pregunta del proyecto fue: **¿cómo puede el análisis de datos ayudar a reducir costos y mejorar el inventario de una tienda de barrio?**

## Qué hice

1. **Limpieza de datos (Python, Pandas):** la base original venía en Excel como varias tablas pegadas, una por categoría, con títulos, totales y celdas vacías. Detecté dónde empezaba cada tabla, las uní en una sola, normalicé nombres y categorías, convertí los tipos de datos y traté los valores faltantes.
2. **Análisis descriptivo:** estadísticas de unidades vendidas, inventario final, precios y valor vendido, y resumen por categoría.
3. **Clasificación ABC** por unidades vendidas y por valor de ventas.
4. **Matriz de rotación y valor:** cada producto clasificado como alta o baja rotación y alto o bajo valor.
5. **Productos críticos:** los que se venden mucho y tienen poco inventario (riesgo de faltante), y los que se venden poco y tienen mucho inventario (sobrestock).

## Resultados principales

| Hallazgo | Resultado |
| --- | --- |
| Productos analizados después de la limpieza | 185 en 12 categorías |
| Productos sin ninguna venta | 53 (29 %), sobre todo pijamas y sacos de hilo |
| Clasificación ABC por valor | El grupo A (59 productos) genera cerca del 80 % del valor vendido |
| Riesgo de faltante (alta venta, inventario ≤ 2) | 27 productos |
| Sobrestock (baja venta, inventario alto) | 23 productos |

Con esto propuse recomendaciones concretas: priorizar la reposición del grupo A, liquidar o dejar de comprar los productos sin rotación y llevar un conteo periódico del inventario.

## Archivos

| Carpeta | Contenido |
| --- | --- |
| [`notebook/`](notebook/) | Notebook de Google Colab con todo el proceso de limpieza y análisis |
| [`datos/`](datos/) | Base de datos original en Excel |
| [`documento/`](documento/) | Documento final del trabajo de grado (PDF) |

## Cómo ejecutarlo

Abre el notebook en [Google Colab](https://colab.research.google.com/), ejecuta la primera celda y sube el archivo `datos/Base_de_datos_original.xlsx` cuando lo pida.

## Herramientas

Python · Pandas · NumPy · Matplotlib · Seaborn · Google Colab · Excel

---
**Laura Stefania Bernal Castillo** · [Portafolio](https://laura-bernal-datos.github.io) · [LinkedIn](https://www.linkedin.com/in/laura-bernal-se/)
