<div align="center">

<img src="assets/exophos_logo.png" alt="EXOPHOS · IA for everyone" width="260">

# Granja de agentes

### Una IA responde. Una granja se organiza.

**Metodología EXOPHOS** para enseñar sistemas multiagente con **Google ADK** y **Gemini**:
cuatro roles, contratos verificables, un crítico independiente y una persona con la última palabra.

<a href="https://colab.research.google.com/github/GDE-AppSheet/Granja-de-Agentes/blob/main/notebooks/granja_de_agentes_adk.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Abrir en Colab" height="28"></a>
&nbsp;
<a href="https://gde-appsheet.github.io/Granja-de-Agentes/"><img src="https://img.shields.io/badge/Demo_visual-en_vivo-0b9483?style=for-the-badge" alt="Demo visual en vivo" height="28"></a>

![Google ADK](https://img.shields.io/badge/Google_ADK-2.15.1-1a73e8?style=flat-square&logo=google&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-AI_Studio-8e75b2?style=flat-square&logo=googlegemini&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square&logo=python&logoColor=white)
![Sin GCP](https://img.shields.io/badge/Google_Cloud-no_requerido-0b9483?style=flat-square)
![Idioma](https://img.shields.io/badge/idioma-español-ed554b?style=flat-square)
[![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-f2b441?style=flat-square)](LICENSE)

<br>

<a href="https://gde-appsheet.github.io/Granja-de-Agentes/"><img src="assets/demo.gif" alt="La granja en movimiento: el Shadow detecta que el «100 %» no está medido, el Juez escala y una persona decide" width="900"></a>

<sub>El caso «Cero filas»: el <b>Shadow</b> detecta que el «100 %» no está medido, el <b>Juez</b> escala y una <b>persona</b> decide. <a href="https://gde-appsheet.github.io/Granja-de-Agentes/">Pruébalo tú</a>.</sub>

</div>

---

## Qué hay aquí

| | Para qué | Cómo se usa |
|---|---|---|
| 🧪 **[Colab con Google ADK](notebooks/granja_de_agentes_adk.ipynb)** | Construir la granja de verdad: cuatro agentes `Agent` en un `SequentialAgent`, con contratos Pydantic, puerta humana y un mini experimento con y sin Shadow. | Ábrelo en Colab y ejecútalo con **tu propia clave gratuita** de Google AI Studio. Ya trae salidas de ejemplo, así que también se puede mostrar sin ejecutarlo. |
| 🛰️ **[Demo visual interactivo](https://gde-appsheet.github.io/Granja-de-Agentes/)** | Ver el concepto en movimiento: grafo animado, contratos, trazas, contraste de evidencias y aprobación humana. | Se abre en el navegador. No llama a ningún modelo ni necesita clave. Código en [`docs/index.html`](docs/index.html). |

## La idea en 30 segundos

Un prompt no es un sistema. Cuando una IA tiene que **operar** y no solo contestar, necesita responsabilidades separadas, entregas que otro pueda validar, alguien que busque el error y un punto donde se detiene para que decida una persona.

```mermaid
flowchart LR
    U([👤 Misión]) --> O[🧭 Orquestador<br/><sub>PlanMision</sub>]
    O --> E[🔎 Explorador<br/><sub>Evidencias</sub>]
    E <-. MCP · solo lectura .-> D[(🗄️ Datos)]
    E --> S[🕶️ Shadow<br/><sub>ReporteShadow</sub>]
    S <-. verificación independiente .-> D
    S --> J{⚖️ Juez<br/><sub>Veredicto</sub>}
    O -. criterios .-> J
    J -- aprobar · bajo riesgo --> OK([✅ Cerrada])
    J -- riesgo alto o acción sensible --> H[🧑‍💼 Persona]
    H --> OK

    classDef shadow fill:#fde8e6,stroke:#e2483e,color:#10282a
    classDef human fill:#fbf0d9,stroke:#b7790a,color:#10282a
    classDef role fill:#dff3ef,stroke:#0b9483,color:#10282a
    class S shadow
    class H human
    class O,E,J role
```

## Los cuatro roles y sus contratos

| Rol | Qué hace | Entrega (`output_schema`) | Contexto que recibe |
|---|---|---|---|
| 🧭 **Orquestador** | Convierte la misión en un plan con límites. No responde la pregunta. | `PlanMision`: afirmación, preguntas, límites, criterios de éxito | La misión |
| 🔎 **Explorador** | Reúne evidencia y marca qué es **dato** y qué es **supuesto**. | `Evidencias` | `{plan}` + `{caso}` |
| 🕶️ **Shadow** | Su trabajo **no** es estar de acuerdo: busca generalizaciones, cifras sin medición y riesgos. | `ReporteShadow`: hallazgos con severidad y cómo verificarlos | `{plan}` + `{evidencias}` |
| ⚖️ **Juez** | Decide contra criterios explícitos, no por opinión. | `Veredicto`: aprobar, rechazar o escalar a humano | criterios + evidencias + hallazgos |
| 🧑‍💼 **Persona** | Tiene la autoridad real en lo sensible o irreversible. | La decisión queda en la traza | Todo lo anterior |

> **Cuatro roles no son cuatro modelos.** En el Colab los cuatro usan el mismo Gemini. Lo que cambia es la instrucción, el contexto (`include_contents="none"`: cada agente ve solo lo que necesita) y el contrato. El Juez incluso combina una **regla determinista** en Python con el modelo.

## Del concepto al código

```python
from google.adk.agents import Agent, SequentialAgent

shadow = Agent(
    name="shadow",
    model=MODELO,                                  # "gemini-flash-latest"
    instruction=("Eres el SHADOW, el crítico de la granja. Tu trabajo NO es estar de acuerdo.\n"
                 "Afirmación: {plan}\nEvidencias del explorador: {evidencias}\n..."),
    include_contents="none",                       # contexto mínimo, no el historial
    output_schema=ReporteShadow,                   # contrato validable
    output_key="hallazgos_shadow",                 # queda en el estado de la sesión
)

granja = SequentialAgent(
    name="granja_exophos",
    sub_agents=[orquestador, explorador, shadow, juez],
)
```

El cuaderno completo está en [`notebooks/granja_de_agentes_adk.ipynb`](notebooks/granja_de_agentes_adk.ipynb). Lo probamos con `google-adk==2.15.1`.

## Empezar en 3 minutos

1. Pulsa **[Abrir en Colab](https://colab.research.google.com/github/GDE-AppSheet/Granja-de-Agentes/blob/main/notebooks/granja_de_agentes_adk.ipynb)** y luego *Archivo → Guardar una copia en Drive*.
2. Crea una clave gratuita en **[Google AI Studio](https://aistudio.google.com/app/apikey)**.
3. En Colab, abre el panel 🔑 **Secretos**, crea `GOOGLE_API_KEY`, pega la clave y activa *Acceso al notebook*.
4. *Entorno de ejecución → Ejecutar todo*.

No necesitas proyecto de Google Cloud, tarjeta ni credenciales de GCP.

> [!CAUTION]
> **Nunca pegues tu clave en el código ni la subas a un repositorio.** El cuaderno la lee desde los Secretos de Colab o la pide con `getpass` sin mostrarla.

## El demo visual

<table>
<tr>
<td width="50%"><a href="https://gde-appsheet.github.io/Granja-de-Agentes/#comparar"><img src="assets/comparar.png" alt="Agente único vs. granja"></a><br><sub><b>Agente único vs. granja.</b> Mismo caso, tres diseños: llamadas, tokens, latencia, costo relativo y riesgos detectados.</sub></td>
<td width="50%"><a href="https://gde-appsheet.github.io/Granja-de-Agentes/#arquitectura"><img src="assets/arquitectura.png" alt="Ocho capas de arquitectura"></a><br><sub><b>Ocho capas.</b> Cada capa conectada con su pieza de Google ADK, MCP o A2A, y lo que pasa si falta.</sub></td>
</tr>
</table>

**Qué puedes hacer en el demo**

- Elegir entre tres escenarios: **«Cero filas»** (retail), **«Cobro duplicado»** (acción sensible de $1.200) y **«Resumen de inventario»** (bajo riesgo: a veces la mejor granja es ninguna).
- Comparar tres diseños: **agente único**, **granja sin Shadow** y **granja EXOPHOS**.
- Inyectar una alucinación en el Explorador y ver quién la detecta.
- Avanzar con **«Paso ›»**, un contrato a la vez, para presentarlo en vivo.
- Seguir la traza: spans, tokens, latencia y costo (simulados), estados de la misión y contraste de evidencias contra la fuente.

## Hipótesis falsable, no teorema

> Un diseño con **roles + contratos + contraste independiente + control humano** *puede* mejorar la trazabilidad y el control frente a un agente único, **pero hay que medirlo**.

Para refutarla: el mismo conjunto de tareas en dos variantes (agente único y equipo), con el mismo contexto y el mismo presupuesto. Se comparan **tasa de errores, falsa seguridad, tiempo de respuesta, costo, intervenciones humanas y reproducibilidad**. El cuaderno hace una versión mínima con un solo caso. Un caso no prueba nada: sirve para *ver* el mecanismo.

## MCP y A2A resuelven cosas distintas

| | **MCP** · Model Context Protocol | **A2A** · Agent2Agent |
|---|---|---|
| Conecta | Un agente con **herramientas y datos** | **Agentes independientes y remotos** entre sí |
| En ADK | `McpToolset` | `RemoteA2aAgent` y su Agent Card |
| En este proyecto | El Explorador lee la fuente; el Shadow la verifica | No se usa: los agentes viven en el mismo proceso ADK |
| Cuándo vale la pena | Siempre que el agente necesite datos reales con permisos mínimos | Cuando un rol (por ejemplo, un auditor) es un servicio de otro equipo u organización |

## Cinco reglas para una granja seria

1. **Empieza simple.** A veces la mejor granja es ninguna: una regla o un solo agente.
2. **Contratos, no texto libre.** Cada rol entrega una estructura que otro puede validar.
3. **Contraste independiente.** Otro modelo puede repetir la alucinación: verifica contra la fuente.
4. **Una persona con autoridad real.** Lo sensible o irreversible lo decide alguien con datos y permisos.
5. **Mide antes de escalar.** Costo, latencia, errores y falsa seguridad.

## Estructura

```text
Granja-de-Agentes/
├── notebooks/
│   └── granja_de_agentes_adk.ipynb   # Colab con Google ADK (salidas de ejemplo incluidas)
├── docs/
│   └── index.html                    # Demo visual interactivo (GitHub Pages)
├── assets/                           # Logo, GIF y capturas
├── LICENSE                           # MIT
└── README.md
```

## Avisos honestos

> [!IMPORTANT]
> - **Es una simulación educativa, no una garantía.** Separar roles puede ayudar a detectar errores, pero no asegura exactitud. Un segundo modelo puede repetir la alucinación del primero.
> - **«Granja de agentes» es una metodología de EXOPHOS.** No es un producto de Google ni implica validación o certificación por parte de Google. Usa herramientas oficiales de Google (ADK y Gemini) para enseñarla.
> - **Las salidas guardadas en el cuaderno son ilustrativas.** Con Gemini real las respuestas pueden variar, y eso es parte del experimento.
> - **Los casos son didácticos**, no empresas reales. En el demo visual, tiempos, tokens y costos son simulados y relativos.

## Licencia

Código y materiales bajo licencia [MIT](LICENSE) © 2026 EXOPHOS. Puedes usarlos, adaptarlos y compartirlos citando la fuente. El nombre y el logo de EXOPHOS identifican a sus autores y no se ceden con la licencia.

## Fuentes y lecturas

- Google ADK: [documentación oficial](https://adk.dev) · [quickstart de Python](https://adk.dev/get-started/python/) · [agentes secuenciales](https://google.github.io/adk-docs/agents/workflow-agents/sequential-agents/)
- Google Cloud: [Multi-agent AI system architecture](https://docs.cloud.google.com/architecture/multiagent-ai-system)
- Google Skills: [Introduction to Agents and Google's Agent Ecosystem](https://www.skills.google/paths/3546) · [Build High-Performance Multi-Agent Systems](https://www.skills.google/paths/4459)
- Google Codelabs, como lectura recomendada sobre patrones multiagente: [Building a Multi-Agent System](https://codelabs.developers.google.com/next26/multi-agent-system?hl=en)
- Google Cloud DevRel: [Our Favorite Codelabs](https://goo.gle/fav-codelabs)

<div align="center">
<br>
<img src="assets/exophos_logo.png" alt="EXOPHOS" width="140">
<br>
<sub>Hecho por <b>EXOPHOS</b> · IA for everyone. Google, Gemini y ADK son marcas de Google LLC.</sub>
</div>
