# Práctica II · Regresión

## Ejecutar los ejercicios

Desde la carpeta del repositorio, instalar una vez las dependencias:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

También se puede abrir el notebook con VS Code, seleccionando el mismo entorno de Python en el que se han instalado las dependencias.

Abrir `PW2_E1_GROUP3B1.ipynb` o `PW2_E2_GROUP3B1.ipynb`, reiniciar el kernel y ejecutar todas las celdas en orden. Los cuadernos son independientes. El CSV incluido debe estar junto al notebook. La instalación de librerías se hace fuera de las celdas de análisis.

El ejercicio 1 sigue los tres pasos del enunciado: preparación y EDA completos, partición/entrenamiento y evaluación. Compara siete regresiones simples, una referencia de media y alternativas univariantes codificadas. La selección usa entrenamiento; se incluyen validación repetida y una comprobación anidada. Las tablas y figuras se generan dentro del notebook, con salidas SVG y PNG.

El ejercicio 2 compara dos grupos de atributos mediante SGD y Random Forest: seis configuraciones por técnica y grupo (24 experimentos), con MAE, MSE, RMSE, R² y MAPE. Incluye una exploración de 44 grupos, una auditoría anidada, sensibilidad a otras particiones y una comprobación cronológica. La búsqueda completa es costosa: en la comprobación realizada tardó unos 29 minutos; el tiempo depende del equipo.

Entorno comprobado: Python 3.13, NumPy 2.3.3, pandas 2.3.3 y scikit-learn 1.7.2. Las dependencias expresan rangos para no fijar todos los paquetes internos a una única máquina.

## Entrega

La memoria se elabora aparte, siguiendo las normas del enunciado. Las referencias deben incluir los enlaces a las conversaciones de IA utilizadas para desarrollar código. Los resultados se interpretan como evaluación interna sobre la muestra; no garantizan predicción de años futuros.
