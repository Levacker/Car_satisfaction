# Car Satisfaction - Clasificación de Aceptabilidad de Vehículos

Laboratorio de **Técnicas de Inteligencia Artificial** sobre clasificación de aceptabilidad de vehículos usando Árboles de Decisión y Random Forest.

## 📋 Descripción

Este proyecto implementa modelos de aprendizaje automático para clasificar automáticamente la aceptabilidad de un vehículo basándose en seis características técnicas y económicas (precio, mantenimiento, seguridad, número de puertas, capacidad de personas y tamaño del maletero).

**Tipo de problema:** Clasificación Supervisada Multicategoría (4 clases: `unacc`, `acc`, `good`, `vgood`)

## 🎯 Objetivos

- Implementar y comparar modelos de clasificación (Árbol de Decisión y Random Forest)
- Realizar análisis exploratorio de datos (EDA)
- Preprocesar datos categóricos ordinales
- Evaluar el rendimiento de los modelos mediante métricas de clasificación
- Analizar el desbalance de clases y aplicar técnicas de estratificación

## 📊 Dataset

- **Fuente:** [Dataset Car Satisfaction](https://raw.githubusercontent.com/oscar-unir/TIA/main/datasets/car/Laboratorio_dataset_car.csv)
- **Instancias:** 1,750
- **Atributos:** 6 variables categóricas ordinales
- **Clases:** 4 niveles de aceptabilidad

### Variables de Entrada
- `Buying`: Precio de compra (vhigh, high, med, low)
- `Maintenance`: Coste de mantenimiento (vhigh, high, med, low)
- `Doors`: Número de puertas (2, 3, 4, 5more)
- `Person`: Capacidad de personas (2, 4, more)
- `lug_boot`: Tamaño del maletero (small, med, big)
- `Safety`: Nivel de seguridad (low, med, high)

## 🛠️ Tecnologías Utilizadas

- **Python 3.x**
- **Pandas** - Manipulación de datos
- **NumPy** - Operaciones numéricas
- **Scikit-learn** - Machine Learning
  - `DecisionTreeClassifier`
  - `RandomForestClassifier`
- **Matplotlib & Seaborn** - Visualización de datos

## 📈 Resultados

Ambos modelos alcanzaron una **precisión del 98%**:

- **Árbol de Decisión:** Accuracy 98%, con indicios de sobreajuste en clases minoritarias
- **Random Forest:** Accuracy 98%, mejor generalización y robustez

### Métricas por Clase

| Clase | Árbol de Decisión (Recall) | Random Forest (Recall) |
|-------|---------------------------|----------------------|
| unacc (0) | 99.45% | 99.45% |
| acc (1) | 95.73% | 97.44% |
| good (2) | 100% | 91.30% |
| vgood (3) | 90.48% | 90.48% |

## 🚀 Cómo Ejecutar

1. Clonar el repositorio:
```bash
git clone https://github.com/Levacker/Car_satisfaction.git
cd Car_satisfaction
```

2. Instalar dependencias:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

3. Abrir el notebook:
```bash
jupyter notebook car_satisfaction.ipynb
```

4. Ejecutar todas las celdas del notebook

## 📝 Estructura del Proyecto

```
Car_satisfaction/
├── car_satisfaction.ipynb  # Notebook principal con el análisis completo
└── README.md               # Este archivo
```

## 📚 Contenido del Notebook

1. **Caracterización del Dataset** - Análisis exploratorio de datos
2. **Preprocesamiento** - Transformación de variables categóricas a numéricas
3. **División de Datos** - Train/Test split estratificado (70/30)
4. **Modelado**
   - Árbol de Decisión (max_depth=10)
   - Random Forest (n_estimators=75, max_depth=10)
5. **Evaluación** - Matrices de confusión, métricas de clasificación
6. **Comparación** - Análisis comparativo de ambos modelos

## 👤 Autor

**Jesus del Moral Gómez**

Actividad realizada para el curso de Técnicas de Inteligencia Artificial - UNIR

---

## 📄 Licencia

Este proyecto es parte de una actividad académica.

