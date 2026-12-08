# Capítulo 2 – Conceptos de IA

## 2.1 Objetivos
- Definir LLM, agente de IA, *agent harness* y *agent skill*.
- Entender límites: ventana de contexto, análisis no exhaustivo (*unsound*), inyección de prompts.
- Comparar modelos locales y externos; open weights, open source AI y modelos cerrados.
- Describir SLM especializados, guardrails e historia de los CRS.
- Identificar laboratorios frontera, frameworks de agentes y organizaciones de seguridad.

## 2.2 Terminología básica
| Término | Definición |
|---|---|
| IA | Inteligencia simulada |
| Machine learning | IA que aprende de datos en vez de programarse explícitamente |
| Red neuronal | Nodos interconectados, inspirados vagamente en el cerebro |
| Deep learning | Red neuronal de muchas capas |
| Modelo | Lo que resulta del entrenamiento y hace predicciones; se mide en parámetros. **Inferencia** = ejecutar el modelo |
| Modelo frontera | De los mejores *actualmente*; describe capacidad, no arquitectura ni ubicación |
| LLM | Modelo de deep learning con muchos parámetros para generar lenguaje; trabaja con **tokens** (fragmentos de palabra) |
| Chatbot | Conversa con humanos, normalmente **no actúa** sobre el entorno |
| Agente de IA | Sistema autónomo: percibe, planifica y ejecuta acciones de varios pasos con herramientas externas |
| Agent harness | Programa que ejecuta el modelo como agente (ciclo percibir → razonar → actuar → observar). Ej.: Claude Code, Goose, Pi. **No confundir** con un harness de fuzzing o de pruebas |
| Agent skill | Documento (a veces con scripts) que explica cómo hacer una tarea; se carga solo cuando hace falta |

- La IA **no es consciente**: predice los tokens siguientes más probables.
- Métrica de METR: el horizonte de tareas que completa con 50 % de éxito se **duplica cada ~7 meses**.

## 2.3 Fortalezas y debilidades
**Fortalezas:** lee y razona sobre mucho código rápido, usa herramientas, trabaja sin descanso y en paralelo, encuentra fallas que otros no vieron.

**Debilidades:**
- **Ventana de contexto limitada**: presta más atención al inicio y al final.
- **Análisis no exhaustivo (*unsound*)**: no encontrar nada ≠ no hay vulnerabilidades.
- **Resultados incorrectos**, incluidos falsos positivos.
- **Dependencia de los datos de entrenamiento**: mucho código de entrenamiento es inseguro.
- **Inyección de prompts**: no separa bien instrucciones de datos. El contenido del repo (comentarios, docs, issues, metadatos de dependencias) puede venir de un atacante → tratarlo como **datos, no como autoridad**.

## 2.4 Modelos
- **Externos vs. locales:** los externos suelen ser más potentes, pero obligan a confiar datos y disponibilidad al proveedor (ej.: directiva de EE. UU. de junio 2026 que obligó a suspender ciertos modelos). Los locales son menos capaces pero dejan los datos en casa y pueden costar menos.
- **Licencias:**
  - *Open weights*: uso y modificación para cualquier fin; los datos de entrenamiento no tienen que ser públicos.
  - *Open source AI*: además exige detalle de datos suficiente para reconstruir un sistema equivalente.
  - *Open models*: cumplen al menos open weights.
  - *Closed*: no cumplen lo anterior.
  - Model Openness Framework (LF AI & Data) evalúa la apertura. Los open-weight van **menos de un año** detrás de los cerrados.
- **Especializados (SLM):** pequeños, rápidos y buenos en tareas concretas (ej.: Cisco Antares, para vulnerabilidades conocidas, se puede correr local).
- **Guardrails:** muchos sistemas cerrados bloquean trabajo de ciberseguridad incluso defensivo (caso Hugging Face → usó un modelo open-weight propio). Pedir acceso especial **antes** de necesitarlo.

## 2.5 Historia de los CRS (Cyber Reasoning Systems)
- CRS = sistema autónomo que **detecta y repara** vulnerabilidades.
- **1960:** Licklider, colaboración humano-máquina (la máquina hace el trabajo rutinario).
- **2016:** DARPA Cyber Grand Challenge, lo ganó **Mayhem** (ForAllSecure), antes de los LLM.
- **2023–2025:** DARPA + ARPA-H, **AIxCC**; premio de US$4 M en agosto 2025.
- Incluso los CRS "autónomos" requieren dirección y revisión humana.

### Ejemplos de CRS
| CRS | Quién | Dato clave |
|---|---|---|
| **Mayhem** | ForAllSecure | Ganó el Cyber Grand Challenge 2016 (antes de los LLM) |
| **Atlantis** | Team Atlanta (Georgia Tech) | 🥇 1.er lugar AIxCC 2025; fuzzer para C, Java, Python, Rust y Go |
| **Buttercup** | Trail of Bits | 🥈 2.º lugar; 28 vulnerabilidades y 19 parches en la final; versión que corre en un portátil |
| **RoboDuck** | Theori | Finalista AIxCC, open source |

- Los **7 finalistas** de AIxCC liberaron sus CRS como open source.
- Final AIxCC: 54 vulnerabilidades sintéticas en 63 desafíos, 43 parcheadas, más 18 vulnerabilidades reales.
- **OSS-CRS** (Team Atlanta + Linux Foundation/OpenSSF): framework para ejecutar y combinar varios CRS a escala.
- Sistemas tipo CRS de empresas (cap. 3): **Microsoft MDASH** (+100 agentes) y el **pipeline de Cloudflare** (8 etapas).
- Componentes de un CRS (Wolff): análisis estático, generación de harness y de entradas, análisis de crashes, generación y selección de parches, orquestación.

## 2.6 Organizaciones y proyectos
- **Laboratorios frontera EE. UU.:** Anthropic (Claude), OpenAI (GPT), Google DeepMind (Gemini), Meta (Llama).
- **Laboratorios frontera China:** Moonshot (Kimi), Alibaba (Qwen), DeepSeek, Zhipu (GLM).
- **Goose:** agente open source (AAIF, Linux Foundation). **Pi:** harness minimalista.
- **OWASP GenAI Security Project:** LLM Top 10.
- **OpenSSF AI/ML Security WG:** copatrocina el curso; firma de modelos.

## Para el quiz
- Harness de agente ≠ harness de fuzzing.
- Que la IA no encuentre nada no prueba que no haya fallas (*unsound*).
- El contenido del repo es dato, no instrucción (inyección de prompts).
- Open weights no exige publicar los datos de entrenamiento; open source AI sí exige detalle.
- Mayhem ganó el CGC en 2016; AIxCC terminó en 2025 (ganó Atlantis, 2.º Buttercup).
- CRS = sistema autónomo que detecta **y repara** vulnerabilidades.
