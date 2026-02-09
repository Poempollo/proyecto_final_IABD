# 🐧 Guía de Proyecto: Fraudes con Hadoop y PySpark (Versión Ubuntu VM)

Esta guía explica cómo configurar un entorno de Big Data nativo dentro de una Máquina Virtual (o servidor) Ubuntu. A diferencia de Docker, aquí instalamos y gestionamos los servicios directamente en el sistema operativo, lo que ofrece mayor control y se asemeja más a una administración de clúster real.

Trabajar "on-premise" en una VM implica configurar manualmente las comunicaciones de red (SSH) y las variables de entorno, lo cual es fundamental para entender cómo funciona Hadoop por debajo. El flujo de datos será: Sistema de Archivos Local -> HDFS (Pseudo-distribuido) -> PySpark -> Pandas.

## 1. Configuración del Entorno (Terminal Ubuntu)

Asumimos que ya estás dentro de tu máquina virtual Ubuntu.

### Paso A: Prerrequisitos del Sistema (Java + SSH)
Hadoop requiere Java y una conexión SSH a sí mismo (localhost) para gestionar sus nodos.

```bash
# 1. Actualizar e instalar Java 8/11 y servidor SSH
sudo apt update
sudo apt install default-jdk ssh pdsh -y

# 2. Configurar SSH sin contraseña para localhost
ssh-keygen -t rsa -P "" -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
ssh localhost
# (Escribe 'yes' si pregunta y luego 'exit' para salir del ssh anidado)
```

### Paso B: Instalación y Configuración Básica de Hadoop
Descargaremos una versión estable de Hadoop.

```bash
# 1. Descargar Hadoop (ejemplo versión 3.3.6)
wget https://dlcdn.apache.org/hadoop/common/hadoop-3.3.6/hadoop-3.3.6.tar.gz

# 2. Descomprimir y mover
tar -xzvf hadoop-3.3.6.tar.gz
sudo mv hadoop-3.3.6 /usr/local/hadoop

# 3. Configurar variables de entorno (añadir al final de ~/.bashrc)
echo 'export JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::")' >> ~/.bashrc
echo 'export HADOOP_HOME=/usr/local/hadoop' >> ~/.bashrc
echo 'export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin' >> ~/.bashrc
source ~/.bashrc
```

**Configuración mínima XML (Pseudo-distribuido):**
Edita `/usr/local/hadoop/etc/hadoop/core-site.xml`:
```xml
<configuration>
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://localhost:9000</value>
    </property>
</configuration>
```

Edita `/usr/local/hadoop/etc/hadoop/hdfs-site.xml`:
```xml
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>1</value>
    </property>
</configuration>
```

### Paso C: Arrancar el Cluster e Ingestar Datos
Ahora iniciamos el sistema de archivos distribuido y subimos el dataset.

```bash
# 1. Formatear el sistema de archivos (Solo la primera vez)
hdfs namenode -format

# 2. Iniciar HDFS (NameNode y DataNode)
start-dfs.sh

# 3. Crear carpetas de usuario en HDFS
hdfs dfs -mkdir -p /user/datos/proyecto

# 4. Subir el archivo local a HDFS
# Asumimos que fraudes.csv está en tu carpeta actual
hdfs dfs -put fraudes.csv /user/datos/proyecto/

# 5. Verificar carga
hdfs dfs -ls /user/datos/proyecto/
```

---

## 2. Procesamiento con PySpark

Para ejecutar este código, debes tener Spark instalado en la VM o instalar `pyspark` vía pip si solo vas a usar el modo local.

```bash
# Instalación rápida de entorno Python
sudo apt install python3-pip
pip install pyspark pandas
```

### 📌 Bloque 1: Script de Lectura y Procesamiento
Crea un archivo `procesar_fraudes.py` o úsalo en un Jupyter Notebook dentro de la VM.

```python
from pyspark.sql import SparkSession

# Inicializar sesión conectando al Hadoop local
# Al estar en la misma VM, detectará las configs de HADOOP_HOME automáticamente si están bien seteadas
spark = SparkSession.builder \
    .appName("Fraudes_VM_Ubuntu") \
    .master("local[*]") \
    .getOrCreate()

print("✅ Sesión Spark iniciada en Ubuntu.")

# Ruta HDFS (apunta al servicio que levantamos en el puerto 9000)
ruta_hdfs = "hdfs://localhost:9000/user/datos/proyecto/fraudes.csv"

try:
    # Lectura del dataset
    df_spark = spark.read.csv(ruta_hdfs, header=True, inferSchema=True)
    
    print("✅ Datos cargados desde HDFS Local.")
    df_spark.show(5)

    # ... Aquí irían tus transformaciones de Spark ...

    # Conversión final a Pandas
    df_pandas = df_spark.toPandas()
    print(f"✅ Conversión a Pandas lista. Filas: {len(df_pandas)}")
    
except Exception as e:
    print("❌ Error. Verifica que HDFS esté corriendo (jps) y la ruta sea correcta.")
    print(e)
```
