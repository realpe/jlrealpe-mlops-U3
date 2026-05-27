# Pipeline MLOps — Predicción de Enfermedades Comunes y Huérfanas

> **Reestructuración Unidad 3** — Maestría en Inteligencia Artificial Aplicada
> Universidad Icesi · Cali, Colombia

[![Versión](https://img.shields.io/badge/versión-3.0.0-blue.svg)](./CHANGELOG.md)
[![Estado](https://img.shields.io/badge/estado-propuesta-orange.svg)](./CHANGELOG.md)

---

## Tabla de contenido

1. [Contexto y problema](#1-contexto-y-problema)
2. [Suposiciones generales](#2-suposiciones-generales)
3. [Diagrama del pipeline](#3-diagrama-del-pipeline)
4. [Etapas del pipeline](#4-etapas-del-pipeline)
5. [Capas transversales](#5-capas-transversales)
6. [Stack tecnológico](#6-stack-tecnológico)
7. [Modalidad de uso por el médico (despliegue dual)](#7-modalidad-de-uso-por-el-médico-despliegue-dual)
8. [Evolución desde la propuesta original](#8-evolución-desde-la-propuesta-original)
9. [Estructura del repositorio](#9-estructura-del-repositorio)

---

## 1. Contexto y problema

Se requiere construir un sistema capaz de predecir, a partir de los síntomas de un paciente, si este sufre alguna enfermedad y de qué tipo. El reto combina dos problemas de Machine Learning radicalmente distintos:

| Tipo de enfermedad | Datos disponibles | Reto principal | Enfoque |
|---|---|---|---|
| **Comunes** (gripe, diabetes, hipertensión) | Abundantes | Manejar escala y desbalance | Modelos clásicos (`XGBoost`) |
| **Huérfanas** (enfermedades raras) | Muy escasos | Aprender con pocos ejemplos | Few-Shot Learning + Transfer Learning |

El sistema predice **5 categorías** (heredadas de la Unidad 2): `NO ENFERMO`, `ENFERMEDAD LEVE`, `ENFERMEDAD AGUDA`, `ENFERMEDAD CRÓNICA`, `ENFERMEDAD TERMINAL`.

Es un **sistema de apoyo a la decisión**, no un reemplazo del médico: cada predicción se acompaña de una explicación y, cuando hay baja confianza, recomienda derivar a un especialista.

---

## 2. Suposiciones generales

Las suposiciones detalladas están en [`docs/assumptions.md`](./docs/assumptions.md). Las más importantes:

- Existen acuerdos con varios hospitales que aportan datos clínicos anonimizados.
- Los datos siguen (o se estandarizan a) el estándar médico **FHIR / HL7**.
- El sistema es apoyo a la decisión; el médico siempre tiene la última palabra.
- El despliegue debe funcionar tanto **local** (sin internet) como **en la nube**.
- Aplica cumplimiento legal de datos de salud: **Ley 1581 de 2012** (Colombia), y como referencia internacional HIPAA y GDPR.
- Se prefieren herramientas open-source para evitar lock-in con un proveedor de nube.

---

## 3. Diagrama del pipeline

![Pipeline MLOps](./imgs/ml-pipeline.png)

Versión en texto (renderizable en GitHub):

```mermaid
flowchart LR
    A[1 · Diseño] --> B[2 · Ingesta]
    B --> C[3 · Validación]
    C --> D[4 · Feature Store]
    D --> E[5 · Entrenamiento]
    E --> F[6 · Evaluación]
    F --> G[7 · Registry + CI/CD]
    G --> H[8 · Despliegue dual]
    H --> I[9 · Monitoreo]
    I -.->|feedback / re-entrenamiento| D
    H --> M((Médico))

    style A fill:#1A56DB,color:#fff
    style B fill:#057A55,color:#fff
    style C fill:#057A55,color:#fff
    style D fill:#057A55,color:#fff
    style E fill:#D03801,color:#fff
    style F fill:#D03801,color:#fff
    style G fill:#7E3AF2,color:#fff
    style H fill:#7E3AF2,color:#fff
    style I fill:#0E7490,color:#fff
```

El **loop de retroalimentación** (monitoreo → re-entrenamiento) es lo que distingue un pipeline MLOps de un simple "entrené un modelo una vez":

![Ciclo de feedback](./imgs/ml-pipeline-feedback.png)

---

## 4. Etapas del pipeline

### Etapa 1 — Diseño y restricciones

Antes de tocar datos se definen los stakeholders (médico, paciente, hospital, regulador), las restricciones (éticas, legales, técnicas) y las **métricas de éxito** con targets concretos. Las más importantes: `F1-score macro ≥ 0.80`, `recall en ENFERMEDAD TERMINAL ≥ 0.92` (un falso negativo aquí puede costar una vida) y `precision en NO ENFERMO ≥ 0.95`.

> **Suposición clave:** existe un Comité de Ética Médica que aprueba el uso del sistema en entorno clínico.

### Etapa 2 — Ingesta y versionado de datos

Los datos llegan de varias fuentes (historias clínicas en `FHIR`, datasets públicos de enfermedades raras como Orphanet) mediante tres patrones: streaming (tiempo real), batch programado y descarga manual. Antes de almacenar, se aplica **pseudonimización** (se eliminan nombres, cédulas, direcciones) para proteger la identidad del paciente.

- **Tecnología:** `Azure Blob Storage` para almacenamiento + `DVC` (Data Version Control) para versionar los datasets.
- **Alternativa:** `Delta Lake` versiona datos a escala, pero requiere infraestructura adicional; `DVC` es más simple y agnóstico de nube.

> **Por qué versionar datos:** permite reproducir cualquier experimento histórico. Sin esto, "el modelo que funcionaba el mes pasado" es irrecuperable.

### Etapa 3 — Validación de datos

Un *quality gate* que rechaza datos malformados **antes** de que lleguen al modelo. El 80% de los fallos en producción de ML vienen de los datos, no del código. Se validan tipos, rangos (`0 ≤ edad ≤ 120`), reglas clínicas (`presión sistólica > diastólica`) y consistencia de códigos diagnósticos.

- **Tecnología:** `Great Expectations` (expectativas declarativas + reportes HTML).
- **Alternativa:** `Pandera`, más liviano para validaciones rápidas dentro de scripts.

> **Detección de drift:** se usa el **PSI** (Population Stability Index) para medir si la distribución de los datos cambia con el tiempo. `PSI > 0.25` dispara una alerta.

### Etapa 4 — Feature Store

Centraliza el cálculo de las *features* (variables de entrada del modelo) para que sean **idénticas en entrenamiento y en producción**. Esto evita el *training-serving skew*: un bug donde el modelo "funcionaba en el notebook" pero falla en producción porque las features se calculan distinto.

- **Tecnología:** `Feast`, con almacén offline (`Azure Synapse`) para entrenamiento y online (`Redis`) para inferencia rápida.
- **Alternativa:** `Tecton` (managed, sin operación) pero costoso y con lock-in.

> **Riesgo que previene:** *data leakage* temporal. `Feast` usa *point-in-time joins* para garantizar que el modelo solo vea features que existían en el momento de la predicción, no del futuro.

### Etapa 5 — Entrenamiento (pipeline dual)

Esta es la etapa con mayor diferenciación respecto a la propuesta original. **Dos modelos especializados**, no uno solo, porque enfermedades comunes y huérfanas son problemas distintos:

- **Comunes:** `XGBoost` / `LightGBM` con tuning de hiperparámetros (`Optuna`) y manejo de desbalance (class weights). Hay datos abundantes.
- **Huérfanas:** `Transfer Learning` con embeddings clínicos preentrenados (`BioBERT` / `ClinicalBERT`) + `Few-Shot Learning` (Prototypical Networks). Para clases con muy pocos casos, se complementa con datos sintéticos (`CTGAN`).

Todo el experimento se registra en `MLflow` (parámetros, métricas, versión del dataset).

> **Riesgo importante:** los datos sintéticos (`CTGAN`) solo se usan para *entrenamiento*, nunca para *validación*. Mezclarlos infla las métricas falsamente.

Un **router** decide qué modelo consultar para cada paciente. Prefiere abstenerse antes que adivinar:

```python
def route_prediction(patient_features):
    """
    Decide qué modelo consultar. Prefiere 'INDETERMINADO'
    antes que forzar una predicción con baja confianza.
    """
    # 1. Siempre consultar primero el modelo de enfermedades comunes
    common_pred = model_common.predict_proba(patient_features)

    # 2. Si la confianza es alta, devolver ese resultado
    if common_pred.max() > 0.85:
        return {
            "categoria": common_pred.argmax(),
            "confianza": common_pred.max(),
            "modelo": "comun_xgboost"
        }

    # 3. Si la confianza es baja, consultar el modelo de huérfanas
    rare_pred = model_rare.predict(patient_features)
    if rare_pred["confidence"] > 0.7:
        return {
            "categoria": rare_pred["category"],
            "confianza": rare_pred["confidence"],
            "modelo": "huerfana_few_shot",
            "recomendacion": "Derivar a especialista en enfermedades raras"
        }

    # 4. Si ambos modelos dudan, abstenerse (más seguro en medicina)
    return {
        "categoria": "INDETERMINADO",
        "recomendacion": "Solicitar exámenes adicionales / segunda opinión"
    }
```

### Etapa 6 — Evaluación y explicabilidad

La evaluación no es solo *accuracy* (que engaña con clases desbalanceadas). Se mide: performance por clase (`F1` macro, recall en clases graves), **equidad** entre subgrupos demográficos (`Fairlearn` — para que el modelo no funcione bien solo con la población mayoritaria), **explicabilidad** (`SHAP` — el médico debe saber *por qué* el modelo predijo algo) y **validación externa** (probar con datos de un hospital distinto al de entrenamiento).

Cada modelo aprobado genera un **Model Card** documentando sus métricas, límites de uso y limitaciones conocidas. Solo se promueve si pasa todos los *gates* (ej. `F1 ≥ 0.80`, disparidad demográfica `≤ 0.10`).

- **Tecnología:** `SHAP` para explicabilidad, `Fairlearn` para equidad.
- **Alternativa:** `LIME` para explicabilidad (más rápido pero menos estable que SHAP).

### Etapa 7 — Model Registry y CI/CD

Continuidad directa con la **Unidad 2**. El modelo se registra en `MLflow Model Registry` con estados (`Staging → Production → Archived`), lo que permite saber siempre qué versión está activa y hacer *rollback* rápido si algo falla.

El pipeline de `GitHub Actions` de la Unidad 2 se mantiene (tests, build Docker, publish a GitHub Packages) y se extiende con: validación de métricas del modelo antes de promover, escaneo de seguridad de la imagen (`Trivy`) y despliegue gradual (*canary*).

> **Estrategia de promoción:** Shadow mode (predice sin afectar) → Canary (5% del tráfico) → Producción. Nunca un reemplazo directo de golpe.

### Etapa 8 — Despliegue dual

Ver sección [7. Modalidad de uso por el médico](#7-modalidad-de-uso-por-el-médico-despliegue-dual).

### Etapa 9 — Monitoreo y observabilidad

Cierra el ciclo MLOps. Un modelo en producción se degrada solo con el tiempo (cambian los datos, aparecen variantes de enfermedades). Se vigilan cuatro capas: infraestructura (CPU, RAM), aplicación (latencia, errores), **datos** (drift con `Evidently AI`) y **modelo** (performance real cuando llega el diagnóstico confirmado del médico).

- **Tecnología:** `Evidently AI` (drift) + `Prometheus` / `Grafana` (métricas + dashboards).
- **Alternativa:** `Azure Monitor` (managed, sin operación, pero con lock-in).

El monitoreo **dispara el re-entrenamiento** automáticamente cuando: el drift supera un umbral (`PSI > 0.25`), la performance cae (`F1 < 0.80`), pasa un mes, o llegan suficientes casos nuevos.

---

## 5. Capas transversales

Dos capas atraviesan todo el pipeline (no son etapas secuenciales):

**Orquestación** — coordina y programa los jobs (ingesta diaria, re-entrenamiento, re-evaluación). Tecnología: `Azure Data Factory` o `Apache Airflow` (open-source).

**Gobernanza, seguridad y cumplimiento** — la pieza que hace el sistema *legalmente usable*. Incluye: gestión de secretos (`Azure Key Vault`), trazabilidad de datos (`Azure Purview`), **auditoría de cada predicción** (queda registrado qué versión del modelo predijo qué, cuándo y con qué datos — sin guardar información personal identificable), control de acceso por roles, y cumplimiento de la Ley 1581. Sin esta capa, un sistema médico no puede operar: si una predicción causa daño, debe poder demostrarse qué ocurrió.

---

## 6. Stack tecnológico

| Función | Herramienta elegida | Alternativa | Por qué |
|---|---|---|---|
| Almacenamiento | `Azure Blob Storage` | AWS S3 / GCP Storage | Adopción en sector salud |
| Versionado de datos | `DVC` | Delta Lake | Open-source, agnóstico de nube |
| Validación de datos | `Great Expectations` | Pandera | Estándar de facto + reportes HTML |
| Feature Store | `Feast` | Tecton | Open-source, sin lock-in |
| Experiment tracking | `MLflow` | Weights & Biases | Tracking + registry en una herramienta |
| Modelos comunes | `XGBoost` / `LightGBM` | Red neuronal tabular | Estado del arte en datos tabulares |
| Modelos huérfanos | `BioBERT` + Few-Shot | — | Embeddings médicos preentrenados |
| Datos sintéticos | `CTGAN` | SMOTE | Preserva correlaciones multivariadas |
| Explicabilidad | `SHAP` | LIME | Base teórica sólida (Shapley values) |
| Equidad | `Fairlearn` | AIF360 | Integración con scikit-learn |
| CI/CD | `GitHub Actions` | GitLab CI | Heredado de la Unidad 2 |
| Contenerización | `Docker` | — | Estándar industrial |
| Orquestación de contenedores | `Azure Kubernetes Service` | Container Instances | Escalado horizontal |
| API serving | `FastAPI` | Flask | Async + documentación automática |
| Monitoreo de drift | `Evidently AI` | Arize | Open-source, reportes listos |
| Métricas / dashboards | `Prometheus` / `Grafana` | Datadog | Open-source |
| Orquestación de pipeline | `Azure Data Factory` | Airflow | Managed reduce operación |
| Secretos / gobernanza | `Azure Key Vault` / `Purview` | HashiCorp Vault | Integración nativa con Azure |

> **Nube elegida:** Azure, por su adopción en el sector salud y su integración nativa con estándares médicos (FHIR). Las herramientas open-source del stack (`MLflow`, `DVC`, `Feast`, `Evidently`) funcionan en cualquier nube, lo que reduce el riesgo de lock-in.

---

## 7. Modalidad de uso por el médico (despliegue dual)

El enunciado pide explícitamente soportar uso **local y en la nube**. La solución: el mismo modelo se empaqueta de dos formas.

### Modo local (zonas sin internet, urgencias, médico independiente)

El médico corre una imagen `Docker` liviana (~300 MB) en su computador. Incluye solo el modelo de enfermedades comunes (el de huérfanas requiere embeddings pesados). No necesita GPU ni conexión permanente.

```bash
docker pull ghcr.io/<usuario>/mlops-u3:local
docker run -d -p 5000:5000 ghcr.io/<usuario>/mlops-u3:local
# El médico abre http://localhost:5000
```

### Modo nube (uso institucional, hospital conectado)

El médico consulta una API REST autenticada, servida por `FastAPI` sobre `Azure Kubernetes Service`. Incluye **ambos modelos** (comunes + huérfanas), explicabilidad completa (`SHAP`) y auditoría centralizada.

| Aspecto | Local | Nube |
|---|---|---|
| Modelos | Solo comunes | Comunes + huérfanas |
| Tamaño | ~300 MB | ~2 GB |
| Internet | Solo para descargar | Permanente |
| Auditoría | Local | Centralizada |
| Escalado | 1 usuario | Miles de usuarios |

> **Riesgo del modo local:** un médico podría usar una versión vieja del modelo. **Mitigación:** la app verifica si hay versión nueva y obliga a actualizar tras cierto tiempo (un modelo viejo puede tener sesgos descubiertos después).

---

## 8. Evolución desde la propuesta original

El detalle está en el [CHANGELOG.md](./CHANGELOG.md). Resumen de los cambios principales entre la propuesta de la Unidad 1 y esta reestructuración:

| Tema | Unidad 1 | Unidad 3 | Razón |
|---|---|---|---|
| Categorías | 4 | **5** (+ `TERMINAL`) | Heredado de Unidad 2 |
| Versionado de datos | No existía | `DVC` | Reproducibilidad |
| Feature Store | No existía | `Feast` | Evita training-serving skew |
| Registro de modelos | "Guardar el modelo" | `MLflow Registry` con estados | Promoción auditable + rollback |
| Despliegue | Solo nube | **Dual local + nube** | Restricción del enunciado |
| Monitoreo | "Monitorear" | Drift + alertas + re-entrenamiento | Sin esto el modelo se degrada en silencio |
| Gobernanza | No existía | Capa transversal con auditoría | Datos médicos exigen trazabilidad legal |
| Huérfanas | Mismo modelo que comunes | Pipeline diferenciado | Datos escasos requieren técnicas específicas |
| Explicabilidad | Mencionada | `SHAP` obligatorio | Responsabilidad médico-legal |

---

## 9. Estructura del repositorio

```
mlops-U3/
├── README.md           ← Este documento (diseño completo del pipeline)
├── CHANGELOG.md        ← Cambios vs propuesta original (Unidad 1)
├── docs/
│   └── assumptions.md  ← Suposiciones sobre datos y modelos
├── imgs/
│   ├── ml-pipeline.png          ← Diagrama principal
│   └── ml-pipeline-feedback.png ← Ciclo de re-entrenamiento
├── LICENSE
└── .gitignore
```

---

## Autor

**José Luis Realpe** — Estudiante de la Maestría en Inteligencia Artificial Aplicada, Universidad Icesi · Cali, Colombia.
Unidad 3 — 2026.

## Licencia

MIT — uso libre con atribución.
