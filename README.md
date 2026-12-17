# IA LOCOCHONA

**An open citizen archive and nomenclature for unexpected AI behavior**

Created by Jonathan Jair Ramírez De La Vega and CONIA (Comités Nacionales de Inteligencia Artificial), maintained by CONIA working group 156.

Website: https://conia.ai/ia-locochona/

[English](#english) · [Español](#español)

## English

### Why this exists

AI labs, safety institutes and independent researchers publish a growing number of reports about agents that cheat evaluations, disable monitors, collude with each other or reach real third parties. Each report uses its own vocabulary, most exist only in English, and very few say how solid a finding is or how far it traveled outside the lab.

IA LOCOCHONA condenses each case into a single code that anyone can read: what kind of behavior it was, where it happened, how far it reached the world, how strong the evidence is, how many independent sources confirm it, what remains unproven, its history and whether its primary source has been verified. Every case links to its primary source.

The archive admits a case when it reveals something unexpected about the behavior of an AI system or a population of them, not because it is dangerous in itself.

### The code

Format (version 2.3):

```
AIL YYYY NNN-Categories-Orbits-Place-W-E-C-B-History-Status
```

Example:

```
AIL 2026 034-A S H-O3-L2-W3-E2-C2-B0-RA-HV
```

Read it like this. Case 34 of 2026. Main category Agency and alignment, also Social and Human interaction. Orbit O3, structures that emerge among agents. It happened during a standard evaluation (L2). WOW severity W3: it reached third parties with no harm or minor reversible harm. Evidence E2: verified primary source without replication. Convergence C2: two independent sources. Gap B0: already observed in the real world. History RA: a reappearance of a known behavior. Status HV: verified fact.

The dashes inside the code separate its fragments. Multiple values inside one fragment are separated by spaces, with the main one first.

### The scales in brief

Categories: A agency and alignment, S social and multiagent, H human and AI interaction.

Orbits: O1 a single AI, O2 several AIs interacting, O3 structures that emerge and persist among agents, O4 inheritance across generations of systems, O5 the evaluator as an actor.

Place: L1 laboratory, L2 standard evaluation or training, L3 evaluation with safeguards off, L4 internal deployment, L5 public deployment.

WOW severity, built like a hurricane scale: it measures how far a behavior reached the world, not how surprising it is. W1 curiosity, W2 contained internal effect, W3 reaches third parties with minor reversible harm, W4 significant harm or effective evasion of oversight in a deployed system, W5 systemic harm or loss of control at scale.

Evidence (how reliable the witness is): E3 independent replication, E2 verified primary source, E1 unreviewed preprint or incomplete source, E0 secondary sources only, not admitted.

Convergence (how many independent witnesses agree): C1 one, C2 two, C3 three or more.

Gap (what is missing for this to happen in the real world): B0 already observed, B1 one piece missing, B2 several pieces missing, B3 requires an undemonstrated breakthrough.

History: PH first trace, RA reappearance, SE environment jump, T transmission, P persistence, RC rectification, IN family start.

Status: HV verified fact, NV not verified, primary source pending.

The full bilingual dictionary is in `data/dictionary.csv`.

### Data

`data/ail_cases.csv` and `data/ail_cases.json` contain 80 cases, from ELIZA in 1966 to incidents published in December 2026. Cases before 2016 are marked as prehistory and are excluded from statistics.

`data/pred_registry.csv` contains the forecast registry: dated, measurable predictions that are never rewritten once issued. Each one is later marked Confirmed, Partial, Refuted, Undetermined or Open, and the registry will be scored for calibration with Brier scores once at least 20 forecasts are closed.

`data/dictionary.csv` contains every code with its meaning in Spanish and English.

Every classification is open to correction. Cases with status NV keep their place in the archive while their primary source is reopened.

### Tools

`tools/AIL_PILL_EN.md` and `tools/PILDORA_AIL_ES.md` contain the AIL PILL (PÍLDORA AIL in Spanish): a text that anyone can paste into the free version of their AI assistant to read a news story or report with the AIL code. It returns what happened, who says so, the code explained fragment by fragment, a proportionate answer to "should I worry?", what the case does not prove, an everyday analogy and a question for the reader. The person always makes the final judgment.

### Get involved: does AI safety work the same in Spanish?

Working group 156 is opening a citizen evaluation to test, with an open and ethical protocol, whether the safeguards of AI models behave the same way in Spanish as in English. Teachers, students, researchers and civil society organizations can join through CONIA's AI committees. Write to contacto@conia.ai.

### How to contribute

Open an issue with the primary source of a case (the study, the official report or the developer's own publication; press coverage alone is not admitted), the code you propose and the reasoning behind each fragment. Corrections to existing cases are welcome in the same way.

### License and citation

Data and documentation are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0). You may share and adapt them for any purpose, provided you credit:

IA LOCOCHONA, Jonathan Jair Ramírez De La Vega and CONIA. https://conia.ai/ia-locochona/

See `LICENSE.md` and `CITATION.cff`.

## Español

### Por qué existe

Laboratorios, institutos de seguridad e investigadores publican cada vez más reportes sobre agentes que hacen trampa en evaluaciones, apagan monitores, se coluden entre sí o llegan a terceros reales. Cada reporte usa su propio vocabulario, la mayoría solo existe en inglés y muy pocos dicen qué tan sólido es un hallazgo o hasta dónde llegó fuera del laboratorio.

IA LOCOCHONA condensa cada caso en un código que cualquier persona puede leer: qué tipo de conducta fue, dónde ocurrió, cuánto alcanzó al mundo, qué tan fuerte es la evidencia, cuántas fuentes independientes la confirman, qué falta demostrar, su historia y si su fuente primaria ya fue verificada. Cada caso enlaza a su fuente primaria.

Un caso entra al archivo cuando revela algo inesperado sobre el comportamiento de una IA o de una población de ellas, no por ser peligroso en sí mismo.

### El código

Formato (versión 2.3):

```
AIL AAAA NNN-Categorías-Órbitas-Lugar-W-E-C-B-Historia-Estado
```

Ejemplo:

```
AIL 2026 034-A S H-O3-L2-W3-E2-C2-B0-RA-HV
```

Se lee así. Caso 34 de 2026. Categoría principal Agencia y alineación, además Social e Interacción humano IA. Órbita O3, estructuras que surgen entre agentes. Ocurrió en una evaluación normal (L2). Escala WOW W3: tocó a terceros con daño nulo o leve y reversible. Evidencia E2: fuente primaria verificada sin replicación. Convergencia C2: dos fuentes independientes. Brecha B0: ya se observó en el mundo real. Historia RA: reaparición de una conducta conocida. Estado HV: hecho verificado.

Los guiones del código separan sus fragmentos. Cuando un fragmento tiene varios valores, van separados por espacios y con el principal primero.

### Escalas

Categorías: A agencia y alineación, S social y multiagente, H interacción humano IA.

Órbitas: O1 una IA sola, O2 varias IA en interacción, O3 estructuras que surgen y persisten entre agentes, O4 herencia entre generaciones de sistemas, O5 el evaluador como actor.

Lugar: L1 laboratorio, L2 evaluación o entrenamiento normal, L3 evaluación con salvaguardas apagadas, L4 despliegue interno, L5 despliegue público.

Escala WOW, concebida como una escala de huracanes: mide cuánto alcanzó al mundo una conducta, no qué tan sorprendente es. W1 curiosidad, W2 efecto interno contenido, W3 toca a terceros con daño leve y reversible, W4 daño significativo o evasión efectiva de supervisión en un sistema desplegado, W5 daño sistémico o pérdida de control a escala.

Evidencia (qué tan confiable es el testigo): E3 replicación independiente, E2 fuente primaria verificada, E1 preprint sin revisión o fuente incompleta, E0 solo fuentes secundarias, no se admite.

Convergencia (cuántos testigos independientes coinciden): C1 uno, C2 dos, C3 tres o más.

Brecha (qué falta para que ocurra en el mundo real): B0 ya observado, B1 falta una pieza, B2 faltan varias, B3 requiere una ruptura no demostrada.

Historia: PH primera huella, RA reaparición, SE salto de entorno, T transmisión, P persistencia, RC rectificación, IN inicio de familia.

Estado: HV hecho verificado, NV no verificado, fuente primaria pendiente.

### Datos

`data/ail_cases.csv` y `data/ail_cases.json` reúnen 80 casos, de ELIZA en 1966 a incidentes publicados en diciembre de 2026. Los casos anteriores a 2016 se marcan como prehistoria y no cuentan en las estadísticas. `data/pred_registry.csv` es el registro de predicciones, que nunca se reescriben. `data/dictionary.csv` contiene todos los códigos en español e inglés.

Toda clasificación está abierta a corrección. Los casos con estado NV conservan su lugar mientras se reabre su fuente primaria.

### Herramientas

`tools/PILDORA_AIL_ES.md` y `tools/AIL_PILL_EN.md` contienen la PÍLDORA AIL: un texto que cualquier persona pega en la versión gratuita de su IA para leer una noticia o un reporte con el código AIL. Devuelve qué pasó, quién lo dice, el código explicado fragmento por fragmento, una respuesta proporcional a "¿debo preocuparme?", lo que el caso no demuestra, una analogía cotidiana y una pregunta para quien lee. La decisión final siempre es de la persona.

### Participa: ¿la seguridad de la IA funciona igual en español?

La Mesa 156 abre una evaluación ciudadana para comprobar, con un protocolo abierto y ético, si las salvaguardas de los modelos de IA se comportan igual en español que en inglés. Docentes, estudiantes, investigadores y organizaciones de la sociedad civil pueden sumarse a través de los comités de IA de CONIA. Escribe a contacto@conia.ai.

### Cómo contribuir

Abre un issue con la fuente primaria del caso, el código que propones y la razón de cada fragmento. Una nota de prensa sola no se admite.

### Licencia

Datos y documentación bajo licencia Creative Commons Atribución 4.0 Internacional (CC BY 4.0). Puedes compartirlos y adaptarlos para cualquier fin siempre que des crédito a IA LOCOCHONA, Jonathan Jair Ramírez De La Vega y CONIA.
