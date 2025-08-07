
# Visualización Estática – TP1 Visualización de la Información

Trabajo práctico grupal correspondiente al **primer entregable** de la materia **Visualización de la Información** (2025).  
El objetivo fue aplicar las primeras seis etapas del modelo de Ben Fry a un dataset real, y representar los resultados mediante visualizaciones estáticas claras y efectivas.

## 🔎 Pregunta de análisis

**¿Cómo se comportaron los ingresos semanales durante 2010–2011 y qué información aporta la media móvil de 8 semanas?**

## Enlace al notebook

Podés ver el trabajo completo en Google Colab acá:  
[🔗 Ver notebook en Google Colab](https://colab.research.google.com/drive/1MrguHXKN3oBX6NnUkr2r4DOx2wIihFOm#scrollTo=HLM-0yEKom-6)


## 📊 Dataset utilizado

- Dataset: **Online Retail II (UCI)**
- Hoja utilizada: **Year 2010–2011**
- Fuente: [UCI Repository](https://archive.ics.uci.edu/ml/machine-learning-databases/00502/online_retail_II.xlsx)

## Modelo de Ben Fry aplicado

**1. Acquire**  
Se descargan los datos desde el repositorio de UCI. Se utiliza solo la hoja correspondiente al año 2010–2011.

**2. Parse**  
Se renombran columnas (`Invoice` a `InvoiceNo`, `UnitPrice` a `Price`) y se transforma `InvoiceDate` a datetime.

**3. Filter**  
Se eliminan devoluciones, valores nulos y transacciones negativas. Se generan nuevas columnas (`Revenue`, `WeekOfYear`).

**4. Mine**  
Se calculan ingresos semanales usando `resample` y se aplican estadísticas descriptivas.

**5. Represent**  
Se construye un gráfico de ingresos semanales, que revela una alta variabilidad.

**6. Refine**  
Se mejora la visualización agregando una media móvil de 8 semanas, línea de media general y destacado del pico máximo.

## ⚙️ Técnicas de Data Wrangling utilizadas

- **Structuring:** renombrado de columnas, transformación de fechas, resample semanal.
- **Cleaning:** eliminación de devoluciones, valores nulos y cantidades negativas.
- **Enriching:** creación de variables `Revenue` y `WeekOfYear`.
- **Verifying:** uso de `.info()` para comprobar estructura y tipos de datos.
- **Publishing:** exclusión de semanas con ingresos cero para evitar distorsiones en la visualización.

## 📈 Visualizaciones generadas

![Ingresos Semanales](ingresos_semanales.png)
![Media Móvil](media_movil_8s.png)

## 📌 Conclusiones

Tras limpiar y estructurar los datos, se evidenció una **tendencia creciente** en los ingresos a lo largo del año.  
El análisis con media móvil permite identificar mejor los momentos de mayor facturación, especialmente hacia fin de año.  
Esta información es clave para la planificación comercial y toma de decisiones estratégicas.

## 👥 Integrantes del grupo

- Yasmin Ohana (GitHub: [@yasohana123](https://github.com/yasohana123))
- Serena Cervio (GitHub: [@serenacervio](https://github.com/serenacervio))
- Dante Tosoratti (GitHub: [@DTosoratti](https://github.com/DTosoratti))
