# Proyecto de Ciencia de Datos

Este proyecto contiene la estructura básica para un flujo de trabajo de ciencia de datos.

- `app/`: código de aplicación y scripts.
- `data/`: datos de entrada y salida.
- `docs/`: documentación del proyecto.
- `models/`: modelos entrenados y artefactos.
- `notebooks/`: notebooks exploratorios y experimentos.

## Cómo usar

1. Coloca los datos en `data/`.
2. Añade tus notebooks en `notebooks/`.
3. Guarda modelos en `models/`.
4. Documenta el proyecto en `docs/`.

## Entorno de Conda

Para crear el entorno de Conda recomendado, usa:

```bash
conda env create -f environment.yml
```

Esto crea el entorno `Forecasting` con Python 3.11 e instala:

- `pandas`
- `numpy`
- `jupyter`
- `streamlit`
- `holidays`
- `matplotlib`
- `seaborn`
- `scikit-learn`

Si necesitas agregar paquetes adicionales o corregir nombres de librerías, dímelo y ajusto el archivo.
