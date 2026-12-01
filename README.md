# IA para Business Analytics: app de decisión y caso de retención de clientes

Repositorio de la asignatura de IA para Business Analytics (UNIE Universidad). Contiene la app de clase y **mi ampliación: un análisis de bajas de clientes (*churn*) en `notebooks/churn_retencion.ipynb`**.

> **Origen y créditos.** La app (`app.py`, `src/`), el caso docente (`CASE_HARVARD_STYLE.md`) y los datos sintéticos (`data/`) son material del profesor **José Fernández Tamames** ([jftmames/ialab](https://github.com/jftmames/ialab)), trabajado en clase. Mis aportaciones están detalladas abajo.

## Mis aportaciones

### 1. Caso de retención de clientes (`notebooks/churn_retencion.ipynb`)
**Pregunta:** si el equipo de retención solo puede llamar a una parte de los clientes, ¿a quién debería llamar primero?

- Análisis descriptivo de la tasa de baja por antigüedad, incidencias de soporte, domiciliación y tipo de contrato.
- Comparación de modelos (base, regresión logística, logística balanceada y random forest) con precision, recall, F1 y ROC-AUC, más validación cruzada de 5 folds.
- Importancia de variables por permutación y signo de los coeficientes.
- Traducción a negocio: qué parte de las bajas encuentra el equipo si llama al 10, 20, 30 o 50 % de clientes con más riesgo.

**Resultados principales**
- Se van más los clientes nuevos, los que acumulan incidencias y los que no tienen el pago domiciliado.
- La regresión logística (ROC-AUC 0,78 en prueba; 0,74 ± 0,04 en validación cruzada) supera al random forest: con pocos datos y relaciones sencillas, el modelo complejo no aporta.
- Llamando al 20 % de clientes con más riesgo se encontraría el 41 % de las bajas, unas 2 veces más que llamando al azar.
- Limitaciones: datos sintéticos, conjunto de prueba pequeño (240 clientes) y sin datos de coste para decidir cuántas llamadas compensan.

### 2. Correcciones para que la app funcione
- **Carpeta de datos:** se llamaba `DATA/` pero la app lee `data/`. En Windows funcionaba porque no distingue mayúsculas, pero en Linux (y en Streamlit Cloud) la app no encontraba los datos. Renombrada a `data/`.
- **Error con scikit-learn reciente:** el módulo de regresión usaba `mean_squared_error(..., squared=False)`, un parámetro eliminado en scikit-learn 1.6, y fallaba al entrenar. Ahora calcula el RMSE como la raíz del MSE.

## Qué contiene la app de clase
App Streamlit con el recorrido de la asignatura: formulación de problemas (estados, acciones, transición, objetivo, coste y restricciones), búsqueda (BFS, DFS, UCS, A*), metaheurísticas, aprendizaje supervisado, evaluación y ajuste de modelos, interpretabilidad y monitorización de *drift*.

## Estructura
```
├── app.py                         # app Streamlit (material de clase)
├── src/                           # lógica de la app (material de clase)
├── data/                          # churn.csv, demand.csv, fraud.csv (sintéticos)
├── notebooks/
│   └── churn_retencion.ipynb      # mi análisis de retención de clientes
├── CASE_HARVARD_STYLE.md          # caso docente
└── requirements.txt
```

## Cómo ejecutarlo
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install jupyter
streamlit run app.py               # la app
jupyter notebook notebooks/        # el notebook de churn
```

Autor de la ampliación: Tirso Patón Suárez · [GitHub](https://github.com/TirsoPaton) · [LinkedIn](https://www.linkedin.com/in/tirsopaton)
