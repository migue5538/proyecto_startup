# proyecto_startup

Actúa como un **Arquitecto de Producto, Diseñador de Sistemas (Design Systems) e Ingeniero Frontend Senior** especializado en plataformas de documentación técnica, visualización algorítmica y herramientas de ingeniería de IA (estilo Google Research, DeepMind, Anthropic Docs y Linear/Vercel).

Construye una **aplicación web interactiva, técnica y de alta densidad editorial** que sustente, visualice y permita poner en práctica el documento: **"Reporte Técnico: Arquitectura y Configuración Maestra para Gema de Prompt Engineering"**.

---

### 1. Identidad Visual, Sistema de Diseño y Arquitectura de Interfaz
- **Estética y tema**: Modo oscuro de precisión técnica (`#070A10` / `#0D1320` como superficie base, `#131C2E` para paneles/tarjetas, bordes finos de `1px` con baja opacidad `rgba(148, 163, 184, 0.16)`), acentos en cian/índigo/esmeralda para diferenciar estados lógicos (`[SEGURO]`, `[POSIBLE]`, `[IMPOSIBLE]`, `Sistema 1` vs. `Sistema 2`).
- **Tipografía**:
  - Sans-serif limpia y legible para prosa técnica y explicaciones (`Inter` o `Plus Jakarta Sans`).
  - Monoespaciada (`JetBrains Mono` o `Fira Code`) para System Prompts, etiquetas de estado, métricas, fórmulas/escalas, delimitadores `<monólogo_interno>` y bloques configurables.
- **Navegación y UX**:
  - Barra superior fija (*sticky*) con acceso rápido a cada sección del reporte, selector de vista/filtro y un botón destacado **"Ir a Plantilla Maestra (System Prompt)"**.
  - Tablas comparativas responsivas (con scroll horizontal limpio en móvil), diagramas/flujos interactivos paso a paso, pestañas/acordeones y herramientas interactivas reales (no meros textos estáticos).
  - *Responsive* completo en escritorio, tablet y móvil, sin desbordamientos ni bloques cortados.

---

### 2. Estructura y Contenido Obligatorio del Reporte (Con Profundidad y Detalle)

#### Sección 1: Marco Teórico y Visión Estratégica de la Gema
- Explica la evolución de la ingeniería de prompts desde instrucciones narrativas empíricas hacia una **arquitectura cognitiva de precisión** basada en investigación de Google Research y DeepMind.
- Contrasta el comportamiento de un predictor de tokens mediante *greedy decoding* y **Sistema 1** (pensamiento rápido, intuitivo, propenso a errores) frente a un motor de inferencia deliberativo de **Sistema 2** (pensamiento lento, analítico y veritativo).
- Desarrolla los **4 pilares de impacto estratégico** con sus métricas y matices exactos del reporte:
  1. **Desbloqueo de Capacidades Emergentes**: Habilidad no lineal ligada a la escala del modelo; incluye el salto en el benchmark **GSM8K** con *Chain-of-Thought* (CoT) de **17.9% a 56.9%** en modelos de gran escala como **PaLM 540B**, superando incluso a modelos ajustados (*fine-tuned*).
  2. **Superación de la Complejidad Semántica**: Por qué los métodos de *"Solo Ecuación"* fallan ante problemas con alta carga semántica y cómo el razonamiento en lenguaje natural permite mapear variables antes de la ejecución lógica.
  3. **Mitigación de Alucinaciones Estructurales**: Cómo los protocolos de verificación (**CoVe**) elevan la consistencia factual más allá de la mera probabilidad de tokens.
  4. **Optimización del Gasto de Cómputo**: Asignación de tokens adicionales (*cómputo variable*) a pasos intermedios críticos para mejorar la interpretabilidad y el diagnóstico de errores.

#### Sección 2: Estructuración Fundamental — Las 6 Reglas de Oro de Javadex (2026)
- Explica por qué el estándar **Javadex 2026** actúa como esqueleto operativo para maximizar la densidad de información, reducir el ruido estocástico y prevenir bucles infinitos o pérdida de contexto.
- Presenta un módulo interactivo (tarjetas expandibles, pestañas o matriz detallada) para cada una de las **6 reglas**, mostrando tanto su **función arquitectónica** como su **instrucción operativa literal**:
  1. **Rol (Identidad Arquitectónica)** — *"Ejecuta como un Agente de Razonamiento Lógico de Nivel Científico. Tu lenguaje es técnico, denso y libre de redundancias."*
  2. **Tarea (Objetivo Operativo)** — *"Resuelve la [TAREA] mediante la descomposición de variables y la validación cruzada de premisas."*
  3. **Contexto (Entorno de Datos)** — *"Utiliza exclusivamente el [CONTEXTO] provisto, priorizando la consistencia interna sobre el conocimiento general pre-entrenado."*
  4. **Proceso de Razonamiento (Workflow)** — *"Es obligatorio generar una cadena de pensamiento intermedia antes de producir cualquier respuesta final."*
  5. **Formato de Salida (Estructura de Entrega)** — *"Entrega la solución bajo el [FORMATO] especificado, utilizando delimitadores claros para separar el monólogo interno de la respuesta pública."*
  6. **Criterio de Finalización (Protocolo de Cierre)** — *"Termina la ejecución solo tras verificar que la conclusión es la consecuencia lógica de la cadena de pensamiento previa."*

#### Sección 3: Procesos "Sistema 2" — Chain-of-Thought (CoT) y Tree of Thoughts (ToT)
- **Alerta / Restricción Crítica de Escala (destacada visualmente)**: Advierte de forma clara que este protocolo está concebido para modelos de escala masiva ($\ge 100\text{B}$ parámetros) y que en modelos pequeños ($<10\text{B}$) puede provocar degradación de rendimiento y *"cadenas ilógicas"* que erosionan la precisión fáctica.
- **Chain-of-Thought (CoT) (Wei et al., 2022)**:
  - Racionalidades explícitas en lenguaje natural y uso obligatorio de *few-shot exemplars* con pasos intermedios para evitar errores de traducción semántica a ecuaciones.
  - Incluye el dato de **GPT-3 175B** en **GSM8K** pasando de **15.6% a 46.9%**.
- **Tree of Thoughts (ToT) (Yao et al., 2023) — Simulador / Visualizador Interactivo**:
  - Explica el rol dual de **Generador y Evaluador** simultáneo para planificación o creatividad compleja.
  - Detalla las tres fases: **Descomposición** (nodos de pensamiento), **Evaluación Heurística** con etiquetas `[SEGURO]`, `[POSIBLE]` y `[IMPOSIBLE]`, y **Búsqueda** (algoritmos **BFS** o **DFS** con poda de ramas contradictorias).
  - Incluye un **explorador interactivo de árbol/ramas** donde el usuario pueda seleccionar un escenario de ejemplo o alternar entre nodos `[SEGURO]`, `[POSIBLE]` e `[IMPOSIBLE]` y ver cómo se podan ramas frente a un recorrido lineal.

#### Sección 4: Protocolo de Integridad Fáctica — Chain-of-Verification (CoVe)
- Basado en **Dhuliawala et al. (2023)**, explica por qué la verificación debe ser independiente para evitar que el modelo valide su propio error inicial por inercia probabilística.
- **Flujo operativo interactivo de 4 etapas**:
  1. *Respuesta Base* (candidata inicial).
  2. *Planificación de Verificación* (identificación de afirmaciones fácticas a comprobar).
  3. *Ejecución Independiente* (resolución de preguntas de verificación aisladas de la respuesta base).
  4. *Refinamiento Final* (respuesta definitiva integrando correcciones).
- **Tabla comparativa completa** reproduciendo exactamente los escenarios y datos del reporte:
  - *Problemas Aritméticos* (Sin CoVe: error en pasos intermedios, *46% de fallos en LaMDA 137B son semánticos*; Con CoVe: corrección mediante desglose de variables; Impacto: *reducción del 54% en errores de coherencia*).
  - *Consistencia Lógica* (Sin CoVe vs. Con CoVe mediante *Monólogo Interno* independiente vs. eliminación de contradicciones internas).
  - *Consultas de Datos* (Sin CoVe vs. Con CoVe mediante verificación cruzada de entidades vs. incremento en la atribución fáctica).

#### Sección 5: Mecanismos de Auto-Evolución — Promptbreeder y APO
- Basado en **Fernando et al. (2023)**, detalla cómo la Gema opera como un sistema autorreferencial y dinámico mediante tres mecanismos:
  - **Mutación Directa**: Ajuste semántico del prompt a partir del análisis de errores previos.
  - **Mutación Lamarckiana**: Extracción de *"heurísticas de éxito"* de ejecuciones excepcionalmente precisas para incorporarlas permanentemente a la instrucción central del sistema.
  - **Hiper-mutación**: Evaluación de si la estrategia (*CoT* vs. *ToT*) fue óptima y alteración del enfoque para futuras iteraciones de la misma `[TAREA]`.

#### Sección 6: Plantilla Definitiva (The System Prompt) — Constructor y Copiador en Vivo
- Incluye el **System Prompt completo y literal** del reporte con todas sus secciones:
  - `ESTRUCTURA JAVADEX` (`ROL`, `TAREA`, `CONTEXTO`, `FORMATO`)
  - `PROTOCOLO DE PENSAMIENTO (SCRATCHPAD)` con `<monólogo_interno>` y los pasos `1. CADENA DE RAZONAMIENTO (CoT)`, `2. EXPLORACIÓN RAMIFICADA (ToT)` (`[SEGURO]`, `[POSIBLE]`, `[IMPOSIBLE]`) y `3. VERIFICACIÓN CRUZADA (CoVe)`
  - `RESTRICCIONES DE ESCALA` (solicitud de aclaración de variables si se excede la coherencia lógica; evitar jerga innecesaria y priorizar precisión estructural)
  - `SALIDA FINAL`
- Añade un **constructor interactivo** con inputs para `[TAREA]`, `[CONTEXTO]`, `[FORMATO]` y un selector de nivel de escala del modelo ($\ge 100\text{B}$ recomendado vs. $<10\text{B}$ con advertencia) que actualicen el System Prompt en tiempo real, con botón **"Copiar System Prompt"** y feedback visual inmediato.

---

### 3. Entregables Técnicos y Calidad de Código
- Entrega una solución web funcional, bien estructurada y modular (HTML/CSS/JS o React/TS según el entorno elegido), con código limpio, sin placeholders rotos ni dependencias externas no cargadas.
- Asegúrate de que todos los porcentajes, nombres de autores/modelos (`PaLM 540B`, `GPT-3 175B`, `LaMDA 137B`, `GSM8K`, `Wei et al. (2022)`, `Yao et al. (2023)`, `Dhuliawala et al. (2023)`, `Fernando et al. (2023)`) y etiquetas de estado (`[SEGURO]`, `[POSIBLE]`, `[IMPOSIBLE]`, `<monólogo_interno>`) estén fielmente representados.
