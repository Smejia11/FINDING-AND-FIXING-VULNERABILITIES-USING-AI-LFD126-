# Capítulo 6 – Prevenir vulnerabilidades futuras

## 6.1 Visión general
- Encontrar y corregir vulnerabilidades concretas **no basta**: hay que **prevenirlas de forma sistemática**.
- Analogía: encontrar y corregir rápido es como **detener la hemorragia** de un paciente grave; importante, pero también hay que prevenir a largo plazo. La IA también ayuda en eso.

### Objetivos de aprendizaje
1. Explicar los riesgos del código de IA **sin revisar ("vibe coding")** y por qué el código relevante para la seguridad necesita **revisión humana**.
2. Describir la seguridad de los **merge/pull requests** y reconocer la **inyección de prompts en flujos de CI/CD**.
3. Identificar los principios de **seguro por diseño** y **seguro por defecto** para minimizar la superficie de ataque.
4. Distinguir mecanismos de **hardening confiables y no confiables** y su eficacia frente al **encadenamiento de exploits con IA**.
5. Resumir por qué evaluar el software **con el hardening desactivado** y probar los controles de defensa en profundidad.
6. Describir estrategias para **endurecer entornos desplegados e infraestructura** y mantener la **resiliencia operativa**.

## 6.2 Limitar el vibe coding
- **Vibe coding** = usar IA para generar código **sin que un humano revise** el resultado. Si importa para la seguridad, **no hacerlo**.
- La IA genera mucho mejor código que antes, pero **a menudo inseguro**. Si el código no puede tener impacto de seguridad (ej.: no procesa entradas no confiables), el vibe coding puede estar bien; si sus fallas pueden causar problemas graves, **no aceptar código IA sin revisión**.
- **Vibe Security Radar** (Georgia Tech): CVE atribuibles directamente a herramientas de IA → **solo marzo de 2026 superó a todo 2025**.
- **Mantener el escepticismo:** en un estudio controlado, quienes tenían asistente IA escribieron código **significativamente menos seguro** y **creían más** haber escrito código seguro (Perry et al., 2023). Quienes **confiaban menos** en la IA y trabajaban más sus prompts tuvieron menos vulnerabilidades.
- Reducir vulnerabilidades desde el origen con **instrucciones enfocadas en seguridad** → OpenSSF: *Security-Focused Guide for AI Code Assistant Instructions*.
- Donde importa la seguridad: **IA busca vulnerabilidades + humano revisa** el código generado. Usar IA para generar código **sí ahorra tiempo** (sobre todo sin entradas no confiables ni requisitos de rendimiento); el problema es **creer que nunca tiene defectos**.
- Quizá algún día la revisión no haga falta o se automatice del todo, pero **a noviembre de 2026 la revisión humana es necesaria** si las fallas pueden causar problemas graves.

### Quiz (vibe coding)
**6.1** — ¿Qué riesgos tiene el código generado por IA sin revisar ("vibe coding")?
- a) Es intrínsecamente más seguro que cualquier código escrito por humanos.
- b) Ninguna herramienta automática puede revisarlo.
- c) A menudo introduce vulnerabilidades, así que necesita escaneo más revisión humana.
- d) La mayoría de los grandes proyectos open source prohibieron todo resultado de IA en todos los casos.

<details><summary>Respuesta</summary>c)</details>
