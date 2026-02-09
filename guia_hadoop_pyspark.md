# � Guía de Proyecto: Fraudes con Hadoop y PySpark (Versión Docker)

Esta guía detalla paso a paso cómo desplegar un entorno de Big Data utilizando contenedores Docker. El objetivo es simular una arquitectura empresarial donde los datos residen en un clúster Hadoop distribuido, separando el almacenamiento del procesamiento.

Utilizaremos **Docker** para levantar un contenedor que actúe como nuestro nodo de Hadoop (HDFS). Desde nuestro entorno local (donde ejecutamos Python/Jupyter), nos conectaremos a este contenedor para extraer y procesar los datos con **PySpark**. Esta arquitectura permite trabajar con Big Data de forma aislada y replicable, sin "ensuciar" el sistema operativo anfitrión.

## 1. Despliegue de Infraestructura (Docker)

El primer paso es levantar el servicio de Hadoop. Usaremos una imagen preconfigurada que incluye todo lo necesario.

### Paso A: Ejecutar el Contenedor
Abre tu terminal (PowerShell o CMD) y ejecuta el siguiente comando. Esto descargará la imagen y arrancará el servidor exponiendo los puertos necesarios (9870 para la UI web, 9000 para operaciones de archivos HDFS).

```bash
# Ejecutar Hadoop en segundo plano (-d) llamando al contenedor 'hadoop-instancia'
docker run -d --name hadoop-instancia -p 8088:8088 -p 9870:9870 -p 9000:9000 harisekhon/hadoop
```

### Paso B: Ingesta de Datos (Carga en HDFS)
Ahora debemos mover nuestro dataset (`fraudes.csv`) desde tu PC al sistema de archivos distribuido del contenedor.

```bash
# 1. Copiar el archivo desde tu PC al contenedor
# Reemplaza 'ruta/local/fraudes.csv' con la ubicación real de tu archivo
docker cp ruta/local/fraudes.csv hadoop-instancia:/tmp/fraudes.csv

# 2. Conectarse a la terminal del contenedor
docker exec -it hadoop-instancia bash

# 3. Crear el directorio en HDFS donde vivirán los datos
hdfs dfs -mkdir -p /user/datos/proyecto

# 4. Mover el archivo de la carpeta temporal Linux al sistema HDFS
hdfs dfs -put /tmp/fraudes.csv /user/datos/proyecto/

# 5. Confirmar que el archivo existe en HDFS
hdfs dfs -ls /user/datos/proyecto/
exit
```

---

## 2. Procesamiento con PySpark (Jupyter Notebook)

A continuación, crearemos el script de Python para leer estos datos. Este código debe ejecutarse en tu entorno local (donde tengas Jupyter y PySpark instalados).

### 📌 Bloque 1: Configuración de la Sesión
Iniciamos Spark indicándole dónde encontrar el driver de Hadoop si es necesario.

```python
import os
from pyspark.sql import SparkSession

# Crear sesión de Spark
# 'local[*]' usa todos los núcleos de tu CPU para procesar
spark = SparkSession.builder \
    .appName("DeteccionFraudes_Docker") \
    .master("local[*]") \
    .getOrCreate()

print("✅ Sesión de Spark iniciada correctamente.")
```

### 📌 Bloque 2: Lectura desde HDFS (Docker)
Conectamos directamente al puerto `9000` del contenedor (localhost).

```python
# Ruta HDFS apuntando a localhost, ya que expusimos el puerto 9000 en docker run
ruta_hdfs = "hdfs://localhost:9000/user/datos/proyecto/fraudes.csv"

try:
    # Leemos el CSV inferyendo tipos de datos y usando la primera fila como cabecera
    df_spark = spark.read.csv(ruta_hdfs, header=True, inferSchema=True)
    
    print("✅ Datos cargados exitosamente desde Docker HDFS.")
    print(f"Total de registros: {df_spark.count()}")
    df_spark.show(5)
    
except Exception as e:
    print("⚠️ Error conectando a HDFS.")
    print("Asegúrate de que el contenedor Docker esté corriendo y el puerto 9000 expuesto.")
    print(str(e))
```

### 📌 Bloque 3: Transformación a Pandas para IA
Una vez filtrados o agregados los datos con la potencia de Spark, convertimos el resultado a Pandas para entrenar modelos.

```python
import pandas as pd

# Convertir a Pandas (solo si los datos caben en memoria RAM)
df_pandas = df_spark.toPandas()

print(f"✅ DataFrame de Pandas creado. Dimensiones: {df_pandas.shape}")
display(df_pandas.head())
```

