# Suposiciones sobre datos y modelos

> El enunciado pide hacer **explícitas las suposiciones** sobre datos y modelos para que puedan considerarse en una eventual aplicación de la propuesta. Aquí se consolidan las más relevantes.

---

## Suposiciones sobre los datos

| # | Suposición | Si resulta falsa... |
|---|---|---|
| 1 | Existen acuerdos con varios hospitales que aportan datos clínicos anonimizados | Sin datos diversos no hay modelo confiable; el proyecto se detiene |
| 2 | Los datos siguen (o se pueden estandarizar a) el estándar `FHIR / HL7` | Hay que construir conectores específicos por fuente, lo que multiplica el esfuerzo de ingesta |
| 3 | Los datasets públicos de enfermedades huérfanas (Orphanet, etc.) son útiles combinados con los casos locales | El modelo de huérfanas no alcanza utilidad práctica; se necesita recolectar más casos |
| 4 | Las distribuciones de los datos históricos representan a la población objetivo | El modelo se desempeña mal al desplegarse en otra región o centro |
| 5 | Los datos llegan en español de Colombia de forma consistente | El procesamiento de texto debe manejar variaciones dialectales y errores de escritura |
| 6 | Los timestamps de los registros clínicos son confiables | Riesgo de *data leakage* temporal (el modelo "ve el futuro") |
| 7 | Existe diagnóstico confirmado (*ground truth*) para una parte de las predicciones en un plazo razonable | El monitoreo de performance real se vuelve difícil; hay que confiar más en métricas de drift |

---

## Suposiciones sobre los modelos

| # | Suposición | Si resulta falsa... |
|---|---|---|
| 8 | Hay suficientes casos de enfermedades comunes (~10.000 por clase) para entrenar `XGBoost` | Habría que aplicar Transfer Learning también para las comunes |
| 9 | Las enfermedades huérfanas a detectar forman un catálogo conocido y cerrado | Habría que plantear detección de anomalías (open-set) en lugar de clasificación |
| 10 | Los embeddings clínicos preentrenados (`BioBERT`, `ClinicalBERT`) funcionan razonablemente en español | Habría que hacer fine-tuning con un corpus en español o usar un modelo multilingüe |
| 11 | Los datos sintéticos (`CTGAN`) son representativos y solo se usan para entrenamiento | Si se usan para validación, las métricas quedan infladas y el modelo aparenta una calidad que no tiene |
| 12 | Los médicos pueden interpretar las explicaciones (`SHAP`) del modelo | Se necesita una interfaz que traduzca las explicaciones a lenguaje natural |
| 13 | El modelo de enfermedades comunes cabe en ~300 MB para el despliegue local | Habría que comprimirlo más o reducir el número de features |

---

## Suposiciones de contexto (organizativas y legales)

| # | Suposición | Si resulta falsa... |
|---|---|---|
| 14 | Existe un Comité de Ética Médica que aprueba el uso del sistema | Sin aprobación, el sistema no puede operar en entorno clínico |
| 15 | Los pacientes firmaron consentimiento informado para el uso de sus datos | No se pueden usar sus datos hasta obtener el consentimiento |
| 16 | El sistema se usa como apoyo a la decisión, no como reemplazo del médico | Si se usa como reemplazo, hay riesgo legal grave y violación de la ética médica |

---

## Lectura clave

La mayoría de las suposiciones más críticas del proyecto **no son sobre el modelo**, sino sobre su contexto: disponibilidad de datos, consentimiento, aprobación ética y cumplimiento legal. Un proyecto de Machine Learning en salud es, en buena medida, un problema de datos y de gobernanza tanto como un problema de modelado.

Estas suposiciones deben revisarse al incorporar un nuevo hospital, cuando cambia la regulación, o al iniciar un ciclo mayor de re-entrenamiento.

---

[← Volver al README](../README.md)
