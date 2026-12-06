# Práctica II · Regresión

## Ejecutar los ejercicios

Desde la carpeta del repositorio, instalar una vez las dependencias:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

También se puede abrir el notebook con VS Code, seleccionando el mismo entorno de Python en el que se han instalado las dependencias.

Abrir `PW2_E1_GROUP3B1.ipynb` o `PW2_E2_GROUP3B1.ipynb`, reiniciar el kernel y ejecutar todas las celdas en orden. Los cuadernos son independientes. El CSV incluido debe estar junto al notebook. Tiempos aproximados: E1, unos segundos; E2, unos 3 minutos.

Las figuras se muestran en el notebook y se guardan además en `figuras/` como SVG (vectorial), para insertarlas en la memoria con nitidez a cualquier zoom.

## Contenido

**Ejercicio 1 (regresión simple).** EDA, siete regresiones simples (una por atributo candidato), selección por validación cruzada repetida en entrenamiento, intervalos de confianza de los coeficientes calculados a mano, comparación en prueba (MAE, RMSE, MSE) frente a una referencia de media, y las dos preguntas del enunciado con sus visualizaciones.

**Ejercicio 2 (regresión múltiple).** EDA y relaciones entre atributos, dos conjuntos candidatos generados con métodos de selección distintos que solo comparten 2 atributos (A: selección hacia delante; B: filtro por información mutua con la regla de un error estándar), 6 configuraciones de SGD y 6 de Random Forest por conjunto (24 experimentos), comparación con MAE, RMSE, MSE, R² y MAPE, y las tres preguntas del enunciado, incluida una evaluación cronológica para la Pregunta 3.

Entorno comprobado: Python 3.13 con pandas 2.3.3 / scikit-learn 1.7.2 y con pandas 3.0.5 / scikit-learn 1.9.1. Los resultados de Random Forest coinciden entre versiones; los de SGD pueden variar en los decimales, por lo que todo el grupo debería usar el mismo entorno para generar las cifras de la memoria.

## Entrega

La memoria se elabora aparte, siguiendo las normas del enunciado. Las referencias deben incluir los enlaces a las conversaciones de IA utilizadas para desarrollar el código. Todas las cifras, tablas y figuras de la memoria deben salir de una ejecución completa de los notebooks.
