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

## 5.2 Identificar hallazgos
- Apuntar un agente genérico a un repo y pedirle "encuentra vulnerabilidades" **puede funcionar** (sobre todo si el código nunca se analizó con IA o el modelo es muy bueno), pero suele dar **poca cobertura** en código grande y hallazgos poco valiosos.
- Mejor: un **proceso más amplio alrededor de la IA** que la mantenga enfocada (muchas herramientas especializadas lo hacen), sobre todo con modelos menos capaces.
- **Contexto:** la ventana de un solo agente se llena si intenta hacer demasiado; además, el exceso de información irrelevante lo confunde → mejor **seleccionar y enfocarse repetidamente en un tema concreto**.
- **Rendimiento (throughput):** en vez de un solo agente a tope, **varios agentes en paralelo**; si no, tarda más y no profundiza en cada posible problema.
- Cobertura: **muchos agentes con preguntas acotadas + deduplicar después**, en vez de pedirle a un solo agente que sea exhaustivo (Bourzikas, Cloudflare).
