# Análisis de Evasión de Clientes (Churn) – TelecomX

## Descripción
Este proyecto analiza la evasión de clientes (Churn) en una empresa de telecomunicaciones. A partir de un conjunto de datos de clientes, se realizó un proceso de limpieza, análisis exploratorio y modelado predictivo para identificar factores asociados con la cancelación del servicio.

El análisis se desarrolló en Python utilizando un notebook en Google Colab.

## Proceso del proyecto

### 1. Extracción de datos
Los datos fueron cargados desde un archivo JSON utilizando la librería Pandas.

### 2. Limpieza y preparación de datos
Se realizaron las siguientes tareas:

- Normalización de la estructura del archivo JSON
- Conversión de variables a tipos de datos adecuados
- Eliminación de valores nulos e inconsistentes
- Preparación del dataset para análisis y modelado

El dataset final contiene 7032 registros de clientes.

### 3. Análisis exploratorio de datos
Se analizaron diferentes variables para identificar patrones de cancelación, incluyendo:

- Distribución de clientes que cancelan el servicio
- Evasión según tipo de contrato
- Evasión según tipo de servicio de internet
- Evasión según método de pago
- Comparación de variables numéricas entre clientes que permanecen y los que cancelan

### 4. Modelado predictivo
Se construyeron modelos de clasificación para predecir la cancelación de clientes:

- Regresión Logística
- Random Forest

Los modelos permitieron identificar variables importantes asociadas con el churn, como el tiempo de permanencia del cliente, los cargos mensuales y el tipo de contrato.

## Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Autor
Dilan Polo
