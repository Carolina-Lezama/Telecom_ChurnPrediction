# Telecom Churn Prediction

## Descripción del Proyecto

Este proyecto tiene como objetivo predecir la cancelación de clientes (churn) en una empresa ficticia de telecomunicaciones llamada Interconnect.

La finalidad es identificar clientes con alta probabilidad de abandono para implementar estrategias de retención, como ofertas personalizadas o planes especiales.

## Contexto del Negocio

Interconnect ofrece dos servicios principales:

- Telefonía fija (con múltiples líneas)
- Internet:
  DSL (línea telefónica)
  Fibra óptica

Servicios adicionales:
- Seguridad en línea (antivirus y protección web)
- Soporte técnico
- Backup en la nube
- Streaming de TV y películas

Los clientes pueden:
- Pagar mensualmente o mediante contratos (1–2 años)
- Elegir distintos métodos de pago

## Datos

El dataset está compuesto por múltiples fuentes:

- contract.csv → información de contratos
- personal.csv → datos personales
- internet.csv → servicios de internet
- phone.csv → servicios telefónicos

### Clave común: customerID

## Objetivo

Predecir si un cliente cancelará su servicio (churn).

Variable objetivo:
- churn = 1 → cliente cancela
- churn = 0 → cliente activo

Construida a partir de la columna EndDate
## Métricas de Evaluación
- Principal: AUC-ROC
- Secundaria: Accuracy

## Metodología

1. Análisis Exploratorio (EDA)
- Identificación de patrones de churn
- Detección de inconsistencias y ruido
- Eliminación de variables con riesgo de data leakage

2. Ingeniería de Características
- One-Hot Encoding en variables categóricas
- Creación de nuevas variables:
- tenure_days (alta relevancia predictiva)
- Eliminación de variables redundantes

3. Preparación de Datos
- División:
- Train: 60%
- Validation: 20%
- Test: 20%

Transformaciones aplicadas solo en train (evitando leakage)

## Modelado

Se entrenaron múltiples modelos:

- Regresión Logística
- Random Forest
- Gradient Boosting
- XGBoost
- CatBoost
- LightGBM

## Evaluación
Comparación usando AUC-ROC y Accuracy

## Hallazgos Clave
Mayor churn en:
- contratos month-to-month
- pagos con electronic check
- clientes con fibra óptica
- cargos mensuales medios-altos
- baja antigüedad
- Problemas detectados:
- Data leakage por variables con información futura
- Variables inconsistentes eliminadas


## Dificultades y Soluciones
Problema	- Solución:
Data leakage   -	Eliminación de variables con información futura
Desbalance de clases	   -  Estratificación y ajuste de modelos
Ruido en datos	   -     Limpieza y eliminación de variables
Sobreajuste	   -     Evaluación en test y ajuste de hiperparámetros

# Modelo Final

## LightGBM

### Resultados:
- AUC-ROC (Validación): 0.88
- AUC-ROC (Test): 0.8530
- Accuracy (Test): 75.09%

✔ Buen balance entre rendimiento y generalización
✔ Alta capacidad para distinguir clientes que abandonan

##  Comparación de Modelos
- Modelo	AUC-ROC (Test)
- LightGBM	0.8530
- CatBoost	0.8526
- XGBoost	0.8507
- Gradient Boosting	0.8487
- Random Forest	0.8479
- Regresión Logística	0.8333

## Conclusiones
 - El rendimiento del modelo depende más de los datos que del algoritmo
 - El feature engineering fue el factor más importante
 - Se alcanzó un modelo robusto con buena capacidad de generalización
 - El proyecto demuestra cómo un pipeline bien estructurado permite obtener resultados confiables y aplicables a negocio.

## Mejoras Futuras
- Más datos para mejorar generalización
- Feature engineering avanzado
- Técnicas de balanceo (SMOTE, etc.)
- Validación cruzada
- Interpretabilidad (SHAP, feature importance)

## Insight Final
El modelo permite identificar clientes con alto riesgo de churn, lo que puede traducirse en:

- reducción de pérdida de clientes
- estrategias de marketing más efectivas
- aumento del valor del cliente
