# CHANGELOG — Pipeline MLOps

Registro de cambios entre la propuesta original (Unidad 1) y la reestructuración (Unidad 3).
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). Versionado [SemVer](https://semver.org/lang/es/).

---

## [3.0.0] — 2026 — Reestructuración completa (Unidad 3)

El pipeline pasa de un esquema lineal simple a un sistema MLOps completo, con loop de retroalimentación, despliegue dual y gobernanza.

### Añadido

- **Versionado de datos con `DVC`.** No existía en V1; permite reproducir cualquier experimento histórico.
- **Validación de datos como *quality gate*** (`Great Expectations`). Rechaza datos malformados antes del entrenamiento.
- **Feature Store** (`Feast`). Evita el *training-serving skew* (features distintas en entrenamiento vs producción).
- **Model Registry con estados** (`MLflow`: Staging → Production → Archived). Antes el modelo "se guardaba" sin formalismo.
- **Capa de gobernanza** (auditoría de predicciones, `Key Vault`, cumplimiento Ley 1581). Completamente ausente en V1.
- **Capa de orquestación** (`Airflow` / `Azure Data Factory`).
- **Loop de feedback y re-entrenamiento automático** con triggers concretos (`PSI > 0.25`, `F1 < 0.80`, calendario mensual).
- **Despliegue dual local + nube.** Restricción explícita del enunciado de la Unidad 3.
- **Explicabilidad obligatoria** (`SHAP`) en cada predicción.
- **Pipeline diferenciado para enfermedades huérfanas** (Few-Shot Learning, `BioBERT`, `CTGAN`).
- **Análisis de equidad** (`Fairlearn`) por subgrupos demográficos.
- **Validación externa** contra datos de otro hospital.
- **Quinta categoría `ENFERMEDAD TERMINAL`** y funcionalidad de estadísticas (heredadas de la Unidad 2).
- **CI/CD funcional con `GitHub Actions`** (heredado de la Unidad 2).
- **Suposiciones explícitas** consolidadas en `docs/assumptions.md`.

### Cambiado

- Categorías: de 4 a **5**.
- Diagrama: de 3 etapas grandes a **9 etapas + 2 capas transversales** con loop de feedback.
- Stack: de menciones genéricas ("una base de datos") a **tecnologías específicas justificadas con alternativas**.
- Nube de referencia: **Azure** (por adopción en salud e integración con FHIR).
- Despliegue: de solo nube a **dual** (local + nube).
- Monitoreo: de "monitorear" a un plan con métricas, umbrales y triggers automáticos.

### Eliminado

- La suposición de que **un solo modelo** serviría para enfermedades comunes y huérfanas.
- El despliegue **solo en nube**.
- El **reentrenamiento manual** sin criterios definidos.

### Riesgos identificados (nuevos en V3)

- Responsabilidad médico-legal → mitigado con auditoría + explicabilidad.
- Sesgo demográfico → mitigado con `Fairlearn` y validación por subgrupos.
- Data drift silencioso → mitigado con `Evidently AI` + alertas.
- Caso de borde (huérfana no vista en entrenamiento) → el router devuelve `INDETERMINADO` en lugar de adivinar.

---

## [2.0.0] — Unidad 2 — Implementación parcial con CI/CD

### Añadido
- Repositorio GitHub con aplicación Flask + Docker (5 categorías).
- Funcionalidad de estadísticas (total por categoría, últimas 5, fecha de la última).
- Pipeline CI/CD con `GitHub Actions` (tests + build + publish a GitHub Packages).
- Protección de la rama `main` (cambios solo vía Pull Request).

### Cambiado
- De 4 a 5 categorías (agregada `ENFERMEDAD TERMINAL`).

---

## [1.0.0] — Unidad 1 — Propuesta conceptual original

### Añadido
- Propuesta inicial del pipeline (3 etapas: Diseño / Desarrollo / Producción).
- Tecnologías candidatas descritas de forma genérica.
- 4 categorías de predicción.

### Limitaciones de V1
- Sin tratamiento diferenciado para enfermedades huérfanas.
- Sin versionado de datos, feature store, ni model registry formal.
- Sin loop de feedback ni capa de gobernanza.
- Sin despliegue dual.
