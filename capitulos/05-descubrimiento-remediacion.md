# Capítulo 5 – Del descubrimiento a la remediación

## 5.1 Visión general
Con la preparación lista, toca encontrar y corregir vulnerabilidades.

### Objetivos de aprendizaje
- **Identificar y manejar hallazgos** con IA y herramientas tradicionales, manteniendo el **descubrimiento separado de la validación**.
- **Deduplicar** hallazgos según la **causa raíz** y los **puntos de llamada** (call sites).
- **Validar** hallazgos con confirmación empírica, **PoC** y **revisión adversarial**.
- **Priorizar (triage)** de forma sistemática, evaluando **probabilidad e impacto**.
- **Corregir** con flujos guiados por pruebas (**test-driven**) y **análisis de causa raíz**.
- **Verificar** las correcciones con pruebas automatizadas, sondeo adversarial y revisión humana.
- **Reportar** responsablemente a proyectos externos, autoridades y usuarios.
- **Publicar y desplegar** rápido para mitigar el riesgo de **patch-diffing**.
- **Repetir** todo el ciclo de forma iterativa, porque el código cambia.

### Ciclo
Identificar → Hallazgos externos → Deduplicar → Validar → Triage → Corregir → Verificar → Reportar → Publicar y desplegar → Repetir
