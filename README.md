# Pipeline de preprocesamiento robusto: Titanic

Pre-entrega del módulo de Machine Learning (Data Scientist 2). El objetivo es construir
un **pipeline de scikit-learn** que limpie, transforme y modele los datos en un único
objeto, evitando la fuga de datos (*data leakage*) y siendo reutilizable en producción.

## Dataset

- **Archivo:** `data/titanic.csv` (891 filas, 12 columnas).
- **Fuente:** [datasciencedojo/datasets](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv).
- **Problema:** clasificación binaria. Predecir si un pasajero sobrevivió (`Survived`: 1 = sí, 0 = no).
  El 38,4 % de los pasajeros sobrevivió (342 de 891).

| Columna | Descripción | Tipo | Nulos |
| --- | --- | --- | --- |
| `PassengerId` | Identificador del pasajero | entero | 0 |
| `Survived` | **Objetivo**: 1 sobrevivió, 0 no | entero | 0 |
| `Pclass` | Clase del pasaje (1, 2 o 3) | categórica ordinal | 0 |
| `Name` | Nombre del pasajero | texto | 0 |
| `Sex` | Sexo (`male` / `female`) | categórica | 0 |
| `Age` | Edad en años | numérica | 177 (19,9 %) |
| `SibSp` | Hermanos o cónyuges a bordo | numérica | 0 |
| `Parch` | Padres o hijos a bordo | numérica | 0 |
| `Ticket` | Número de ticket | texto | 0 |
| `Fare` | Tarifa pagada | numérica | 0 |
| `Cabin` | Número de cabina | texto | 687 (77,1 %) |
| `Embarked` | Puerto de embarque (C = Cherbourg, Q = Queenstown, S = Southampton) | categórica | 2 (0,2 %) |

Los nulos de `Age` **no son aleatorios**: faltan más en tercera clase (28 %) que en
primera (14 %).

> Este README es una versión inicial. Las secciones de decisiones de diseño, cómo ejecutar
> el proyecto y resultados se completan a medida que se agregan los archivos.