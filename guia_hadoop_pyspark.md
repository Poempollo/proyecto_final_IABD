# 🚀 Preparación del Proyecto: Detección de Fraudes (Hadoop + PySpark)

## 1. Objetivo del Flujo de Datos
El objetivo es simular un entorno de Big Data real donde los datos crudos residen en un sistema de archivos distribuido (Hadoop HDFS), los extraemos y procesamos con Spark, y finalmente los convertimos a Pandas para el modelado de IA.

## 2. Levantar una instancia de Hadoop (Pre-requisito)
Si no tenéis un servidor de Hadoop en la universidad, la forma más rápida de tener uno en tu máquina local o servidor es usando **Docker**.

### Paso A: Ejecutar Hadoop con Docker
Ejecuta esto en tu terminal (PowerShell o CMD) teniendo Docker instalado:

```bash
# Descargar y correr una imagen simple de Hadoop (ejemplo: harisekhon/hadoop)
docker run -d --name hadoop-instancia -p 8088:8088 -p 9870:9870 -p 9000:9000 harisekhon/hadoop
```

### Paso B: Subir el CSV a Hadoop
Una vez el contenedor esté corriendo, copia tu archivo de fraudes (ej. `fraudes.csv`) dentro del sistema de archivos de Hadoop (HDFS).

```bash
# 1. Copiar el archivo local al contenedor
docker cp ruta/local/fraudes.csv hadoop-instancia:/tmp/fraudes.csv

# 2. Entrar al contenedor
docker exec -it hadoop-instancia bash

# 3. Mover el archivo al sistema HDFS (dentro del contenedor)
# Crear carpeta en HDFS
hdfs dfs -mkdir -p /user/datos/proyecto
# Subir archivo
hdfs dfs -put /tmp/fraudes.csv /user/datos/proyecto/
# Verificar que está ahí
hdfs dfs -ls /user/datos/proyecto/
```

---

## 3. Código para el Cuaderno (Google Colab / Jupyter)

Este código configura el entorno, conecta con Hadoop (o simula la carga si no hay conexión directa) y transforma los datos a Pandas.

### 📌 Bloque 1: Instalación de Dependencias (Solo necesario en Colab)
```python
# Instalar Java (necesario para Spark) y PySpark
!apt-get install openjdk-8-jdk-headless -qq > /dev/null
!pip install -q pyspark
```

### 📌 Bloque 2: Iniciar Sesión de Spark
Configuramos la sesión para que sepa leer archivos.

```python
import os
from pyspark.sql import SparkSession

# Configurar variable de entorno para Java
# (Ajustar ruta si es entorno local, en Colab suele ser esta)
os.environ["JAVA_HOME"] = "/usr/lib/jvm/java-8-openjdk-amd64"

# Crear sesión de Spark
spark = SparkSession.builder \
    .appName("DeteccionFraudes_CargaDatos") \
    .master("local[*]") \
    .getOrCreate()

print("✅ Sesión de Spark iniciada correctamente.")
```

### 📌 Bloque 3: Leer datos desde Hadoop (HDFS)
Aquí es donde conectamos con la instancia de Hadoop que levantamos.

> **Nota:** Si estás en Colab y tu Hadoop está en tu PC local, necesitarás exponer tu IP pública o usar herramientas como `ngrok`. Si es un proyecto académico simple y se complica la red, a veces es válido cargar el CSV en el entorno local de Colab y decir que Spark lo lee "como si fuera" un sistema distribuido.

**Opción A: Leyendo desde HDFS Real (Ruta hdfs://)**
```python
# La ruta depende de la IP de tu contenedor/servidor Hadoop
# Puerto 9000 es el estándar para HDFS
ruta_hdfs = "hdfs://<IP_DE_TU_SERVIDOR>:9000/user/datos/proyecto/fraudes.csv"

try:
    df_spark = spark.read.csv(ruta_hdfs, header=True, inferSchema=True)
    print("✅ Datos cargados desde HDFS.")
    df_spark.show(5) # Mostrar primeras 5 filas
except Exception as e:
    print("⚠️ Error conectando a HDFS. Asegúrate de que el servidor está accesible.")
    print(e)
```

**Opción B: Simulación Local (Si no hay conexión de red a Hadoop)**
```python
# Subimos el archivo a Colab y lo leemos con Spark localmente
df_spark = spark.read.csv("fraudes.csv", header=True, inferSchema=True)
df_spark.show(5)
```

### 📌 Bloque 4: Conversión a Pandas
Una vez tengas los datos en `df_spark` y hayas hecho limpiezas iniciales (opcional), lo pasamos a Pandas para trabajar el modelo de IA.

```python
import pandas as pd

# Convertir DataFrame de Spark a Pandas
# CUIDADO: Solo haz esto si el dataset filtrado cabe en la memoria RAM
df_pandas = df_spark.toPandas()

print(f"✅ Conversión completada. Dimensiones en Pandas: {df_pandas.shape}")

# Visualizar primeras filas estilo Pandas
display(df_pandas.head())
```

---

## 4. Siguientes Pasos (Sugerencia)
1.  **Análisis Exploratorio (EDA):** Usa `df_pandas.describe()`, `df_pandas.info()` y haz gráficos con `matplotlib` o `seaborn` para ver la distribución de los fraudes.
2.  **Ingeniería de Características:** Identifica columnas relevantes para predecir fraude.
3.  **Modelado:** Usa `scikit-learn` (Random Forest, Regresión Logística, etc.) con los datos en formato Pandas.
