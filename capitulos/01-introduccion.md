# Capítulo 1 – Introducción

## 1.1 Alcance
- Público: desarrolladores que mantienen su propio software e investigadores de seguridad que los apoyan.
- Independiente de herramientas: principios generales que deberían durar.
- Fuera de alcance: construir modelos/sistemas de IA, particularidades del software que incluye IA, programación segura general (ver **LFD121**) y análisis de malware.
- Solo vulnerabilidades **no intencionales**.

## 1.2 Resultados de aprendizaje
1. **Preparar:** IA y sandbox, modelos de amenazas, código, documentación y CI/CD.
2. **Encontrar y corregir con IA:**
   - Separar la identificación de hallazgos de su validación.
   - Identificar posibles fallas (también usando reportes de vulnerabilidades pasadas).
   - Deduplicar, validar y priorizar (triage).
   - Corregir y verificar que el defecto quedó resuelto del todo.
   - Reportar, publicar y desplegar.
   - Repetir análisis: la IA **no es determinista**.
3. **Prevenir a largo plazo:** revisar merge/pull requests, seguro por diseño y por defecto, endurecimiento a escala.

## 1.3 Sin respaldo comercial
Se nombran modelos y herramientas, pero no se recomienda ninguno.

## 1.4 Por qué importa
- **La IA acelera el descubrimiento:** la IA agéntica encuentra más fallas que las herramientas tradicionales, encadena defectos menores y halla fallas con décadas de antigüedad.
- **Los ataques van más rápido:** de la divulgación a la explotación, 63 días (2018) → 5 días (2023); en 2025 se explotaba ~7 días *antes* del parche.
- **Lo manual y cerrado falla:** ~20 días para desplegar un parche frente a minutos para que la IA genere un exploit; ocultar el código no ayuda.
- **Siguen haciendo falta humanos**, que sepan usar la IA.

## 1.5 Lo que no cambió
Mínimo privilegio, superficie de ataque mínima, divulgación coordinada, ingeniería proactiva. La IA encuentra sobre todo los **mismos tipos de fallas de siempre**.

## 1.6 Buena noticia
Camino hacia casi cero vulnerabilidades: los defectos son finitos. Los proyectos ya endurecidos (p. ej., curl) tienen pocos hallazgos nuevos. Requiere un esfuerzo sostenido.

## 1.7 Términos clave
| Término | Definición |
|---|---|
| Atacante | Quien ataca sin autorización para violar requisitos de seguridad |
| Vulnerabilidad | Defecto explotable para violar un requisito de seguridad |
| Hallazgo (finding) | Reporte de algo que *podría* ser vulnerabilidad; no confirmado hasta validarse |
| Exploit | Uso de una vulnerabilidad, o la entrada o el programa que lo hace |
| PoC / PoV | Demostración reproducible de que existe la vulnerabilidad; no es un exploit completo |
| Encadenamiento (chaining) | Combinar defectos aparentemente inofensivos en un ataque |

## 1.8 Visión general
Conceptos de IA → Enfoques → **Preparar** → **Encontrar y corregir** (identificar, hallazgos externos, deduplicar, validar, triage, corregir, verificar, reportar, publicar, repetir) → **Prevenir** (limitar vibe coding, revisar PR, seguro por diseño/defecto, endurecer).

## Para el quiz
- *Finding* ≠ vulnerabilidad hasta que se valida.
- Se repite el análisis porque la IA no es determinista.
- Foco en fallas no intencionales; la programación segura general está en LFD121.
