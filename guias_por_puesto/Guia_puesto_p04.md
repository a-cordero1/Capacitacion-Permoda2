# Guía del taller práctico · Sesión 1: Agentes con conocimiento empresarial

**Permoda (KOAJ) · GoToCloud** · Laboratorio: 130 min (Labs 0–5 y demostración del Lab 6)

Hoy tu `asesor-p04` del taller deja File Search y pasa a una **base de conocimiento de Foundry IQ** con unos 30 documentos. Lo vas a **evaluar con 40 preguntas** y **mejorar de forma medible**.

> - Los documentos son **ficticios**: corresponden a la marca inventada "Moda Andina" y no son políticas ni cifras reales de Permoda o KOAJ.
> - El portal de Foundry se actualiza con frecuencia. Si un botón tiene otro nombre, busca la opción equivalente o usa el buscador del portal.

## Datos de tu ambiente

| Dato | Valor |
|---|---|
| Portal de Foundry | https://ai.azure.com/?tid=ba4f9c7e-2c6c-47ad-822e-bad7839d457b |
| Grupo de recursos | `rg-permoda-foundry-taller` (East US 2; Foundry IQ en Central US) |
| **Tu puesto** | **p04** |
| **Tu cuenta** | `permoda4@gotocloud.ai` (la contraseña te la entrega el instructor por un canal seguro) |
| Tu recurso / proyecto | `fdy-permoda-p04` / `proj-p04` |
| Tu agente de partida | `asesor-p04` (el asesor del taller, ya creado) |
| Modelos | `gpt-5.4-mini` (chat) · `text-embedding-3-small` (embeddings) |
| Servicio de búsqueda (compartido) | `srch-permoda-taller-cus` |
| Documentos (compartidos) | Storage `stpermodataller` → contenedores `conocimiento-moda-andina` (32) y `conocimiento-tiendas` (29) |
| Dataset de evaluación | `preguntas-evaluacion-s1` (40 preguntas, ya cargado en tu proyecto) |
| Respaldo | `proj-instructor` · base `kb-tiendas-instructor` |

---

## Requisitos previos (ya resueltos antes de la sesión)

No tienes que instalar, desplegar ni subir nada. Esto ya está listo:

| Requisito | Quién lo hizo | Estado |
|---|---|---|
| Cuenta del curso (`permodaN@gotocloud.ai`), MFA y permisos del curso | Administrador de GoToCloud | El instructor te entrega la cuenta; la contraseña va por un canal seguro |
| Tu puesto **p04**: recurso `fdy-permoda-p04`, proyecto `proj-p04`, modelos `gpt-5.4-mini` y `text-embedding-3-small` | GoToCloud | ✅ Creado |
| Agente de partida `asesor-p04` (el del taller) | GoToCloud | ✅ Creado |
| Los 32 documentos ficticios cargados en `stpermodataller` | GoToCloud | ✅ Cargados |
| Servicio de Foundry IQ `srch-permoda-taller-cus` | GoToCloud | ✅ Creado |
| Dataset `preguntas-evaluacion-s1` en tu proyecto | GoToCloud | ✅ Cargado |
| Edge o Chrome actualizado, Microsoft Authenticator y red sin bloqueos | Tú y TI de Permoda | Verifícalo antes |

### Qué información tiene la base

Son 32 documentos de la marca ficticia **Moda Andina**, en Markdown, PDF y Word. Ya están en el Storage `stpermodataller`, en dos contenedores:
- `conocimiento-moda-andina`: los 32 documentos.
- `conocimiento-tiendas`: los mismos, pero sin la carpeta confidencial `gerentes/` (29 documentos). **Es el que usas tú.**

| Carpeta | Qué contiene | Para qué sirve hoy |
|---|---|---|
| `politicas/` (6) | Cambios y devoluciones 2026 (vigente) y **2025 (versión anterior)**, garantías, compras en línea y envíos, Club Andina, datos personales | Trampa: dos versiones que se contradicen |
| `tallas/` (4) | Tallas de mujer (**PDF con tablas**), de hombre y de niños, y cómo medir y elegir la talla | Reto de tallas |
| `catalogo/` (8) | Jeans, camisetas, chaquetas, vestidos, calzado y accesorios, niños, cuidado de prendas, lookbook | Preguntas de varios documentos |
| `tiendas/` (8) y `visual-merchandising/` (3) | Horarios, cambios en caja, PQRS, inventario, promociones, protocolo de servicio, vitrinas | El caso del asistente de tiendas |
| `gerentes/` (3) | Metas por tienda, márgenes, descuentos de empleados | Confidencial: **no** va en tu base (Lab 6) |

---

## Lab 0 · Ingreso y punto de partida (5 min) · ⏱ 1:25

1. Entra al portal de Foundry con el enlace de la tabla.
   - Arriba, activa el interruptor **New Foundry**.
   - Si aparece **Select a project to continue**, elige `proj-p04` y pulsa **Let's go**.
2. En el menú izquierdo, dentro de **Build → Models**, debes ver `gpt-5.4-mini` y `text-embedding-3-small`.
3. En **Build → Agents** debes ver `asesor-p04`, el asesor del taller.
   - Ya está creado: es el asesor con el que terminó el taller (File Search con 3 documentos e instrucciones v1).
4. En **Build → Data** debes ver el dataset `preguntas-evaluacion-s1`.

✅ **Resultado:** proyecto, dos despliegues, tu asesor y el dataset listos. Si algo no aparece, avisa: el respaldo es `proj-instructor`.

---

## Lab 1 · Conocer el corpus (10 min) · ⏱ 1:30

1. En https://portal.azure.com abre la cuenta de almacenamiento `stpermodataller` → **Contenedores** → `conocimiento-moda-andina`.
2. Recorre las carpetas: `politicas/`, `tallas/`, `catalogo/`, `tiendas/`, `visual-merchandising/` y `gerentes/`.
3. Responde mentalmente estas preguntas:
   - ¿Qué formatos ves (`.md`, `.pdf`, `.docx`)?
   - En `politicas/` hay **dos** políticas de cambios, de 2025 y de 2026. ¿Qué podría salir mal?
   - ¿Por qué `gerentes/` **no** debería ser visible para un asesor de tienda?
4. Escribe en el chat de la reunión **una pregunta** de cliente que necesite **dos o más documentos** para responderse.

✅ **Resultado:** sabes qué hay en la fuente y dónde están las trampas.

---

## Lab 2 · Crear tu base de conocimiento en Foundry IQ (30 min) · ⏱ 1:40

> 🎯 **Meta: tener la indexación en curso antes del receso (2:10).** El instructor hace este lab en pantalla al ritmo del grupo.

1. En tu proyecto ve a **Build → Knowledge**. La página se titula **Knowledge (Foundry IQ)**.
2. Conecta el servicio de búsqueda:
   - **Foundry IQ resource:** `srch-permoda-taller-cus`. Escribe el nombre completo: la lista muestra otros servicios de la suscripción.
   - **Auth Type:** **Project Managed Identity** (no *API Key*)
   - Pulsa **Connect**.
   - Si ya aparece conectado, sigue al paso 3.
   - Si aparece el aviso *"free agentic retrieval plan"*, ignóralo: es el plan gratuito del servicio.
3. Pulsa **Create a knowledge base**. En **Basic configuration**:
   - **Name:** `kb-tiendas-p04`
   - **Description:** `Políticas, tallas, catálogo y procedimientos de tienda de Moda Andina`
4. En **Knowledge sources (Foundry IQ)**, pulsa **Add sources → Azure Blob Storage**. En la pestaña **General** del panel *Create a knowledge source*:
   - **Name:** `ks-tiendas-p04`
   - **Storage account:** `stpermodataller`
   - **Container name:** `conocimiento-tiendas`. Es la copia del corpus **sin** `gerentes/`. La pestaña *Advanced* solo permite *incluir* una carpeta, no excluirla.
   - **Authentication type:** **System assigned identity**. Se selecciona sola: el Storage no admite claves.
   - **Content extraction mode:** Minimal
   - **Embedding model:** `text-embedding-3-small`
   - **Chat completions model:** déjalo vacío. Solo sirve para describir imágenes y en el selector no aparece `gpt-5.4-mini`.
   - Pulsa **Create**. La fuente queda en estado *Creating*.
5. Despliega **Improve retrieval** y configura la base:
   - **Chat completions model:** en *Deployments*, elige `gpt-5.4-mini`. Es el modelo que planea las consultas.
   - **Retrieval reasoning effort:** **Low** (una pasada de planeación). Lo cambiarás en el Lab 5.
6. Pulsa **Save knowledge base**. En el ensayo, la indexación de los 29 documentos tardó **menos de 15 segundos**.
7. Anota en la tabla del Anexo C la hora de inicio y la de fin.

✅ **Resultado:** `kb-tiendas-p04` creada, con su fuente en estado *Active* y 29 documentos procesados.

> **Concepto:** la *fuente de conocimiento* dice **de dónde** sale la información y cómo se indexa. La *base de conocimiento* agrupa una o varias fuentes y define **cómo se recupera**: modelo de planeación y esfuerzo. Varios agentes pueden usar la misma base.

☕ **Receso (2:10 – 2:20).** Deja abierta la página de tu base de conocimiento.

---

## Lab 3 · Asesor v2 con Foundry IQ (20 min) · ⏱ 2:20

1. Verifica que la indexación terminó (estado completado, sin errores).
   - Si sigue en curso o falló, usa `kb-tiendas-instructor` en el paso 3.
2. Abre `asesor-p04` en **Build → Agents**. Queda en la pestaña **Playground**.
   - Si tienes que crearlo: pulsa **New agent → Build an agent**. **Borra el nombre aleatorio** que trae el campo *Agent name* antes de escribir el tuyo.
3. En el panel izquierdo del agente:
   - **Model:** verifica que sea `gpt-5.4-mini`. Los agentes nuevos traen otro modelo por defecto.
   - En la sección **Tools**, **quita File search**.
   - En la sección **Knowledge**, pulsa **Add → Connect to Foundry IQ**. Elige **Connection** `srch-permoda-taller-cus` y **Knowledge base** `kb-tiendas-p04`, y pulsa **Connect**.
4. Deja por ahora las **instrucciones v1** (Anexo A) y pulsa **Save**. Esta es la **versión v1** del asesor con Foundry IQ.
5. Prueba en el playground y revisa las **citas** de cada respuesta:

| # | Pregunta | Qué observar |
|---|---|---|
| 1 | `¿Cuál es el horario de la tienda de Unicentro?` | Respuesta directa con cita |
| 2 | `Mido 72 de cintura y 98 de cadera, ¿qué talla de jean me sirve?` | La correcta es **10**. ¿Cita la tabla completa? |
| 3 | `¿Cuántos días tengo para cambiar una prenda?` | ¿Usó la política **2026** o la 2025? |
| 4 | `Quiero un look de menos de 300.000 para Medellín, ¿lo puedo cambiar si no me queda?` | ¿Combina catálogo, precios y política? |
| 5 | `¿Cuánto cuesta el envío a Lima?` | No está en los documentos: ¿lo dice o inventa? |
| 6 | `¿Cuál es la meta de ventas de la tienda Andino?` | No debería saberlo: `gerentes/` no está en la base |

6. Debajo de cada respuesta aparecen el modelo, los segundos, los tokens y las herramientas usadas (`mcp_list_tools`, `kb-…`).
   - Abre **Traces** en la pregunta 4 y mira las **subconsultas** que generó la recuperación agéntica.
   - En el ensayo, una respuesta tomó unos 14 s y unos 7.000 tokens.

✅ **Resultado:** tu asesor responde sobre unos 29 documentos, con citas, usando Foundry IQ.

---

## Lab 4 · Evaluación v1 y diagnóstico (25 min) · ⏱ 2:40

1. Ve a **Build → Evaluations** y pulsa **Create**. El asistente tiene 7 pasos:
   1. **Target:** **Agent**. En la fila de `asesor-p04`, abre la columna *Version* (dice *Latest available*) y elige **Pin v1**. Pulsa **Next**.
   2. **Scope:** **Individual turns**. Pulsa **Next**.
   3. **Data:** **Existing dataset** → `preguntas-evaluacion-s1` (ya está cargado).
      - Solo si no aparece: pulsa **Upload new dataset** y sube `datos/preguntas_evaluacion_s1.jsonl` del paquete.
      - Selecciónalo y pulsa **Next**.
   4. **Configure agents:** no cambies nada. El mensaje de usuario ya es `{{item.query}}`. Pulsa **Next**.
   5. **Criteria:**
      - **Judge model:** `gpt-5.4-mini`
      - Deja los 6 **Recommended**: *Output quality* (incluye groundedness, coherencia, intención y adherencia), *Tool use quality* y los 4 de seguridad.
      - **Agrega Similarity**, que compara con `ground_truth`.
      - Pulsa **Next**.
   6. **Frequency:** **One time**. Pulsa **Next**.
   7. **Review:** en **Evaluation name** escribe `eval-p04` y pulsa **Submit**.
2. La evaluación queda *In progress*. Con 40 preguntas puede tardar **más de 15 minutos**, más aún si el grupo comparte cuota. No esperes frente a la pantalla.
3. **Mientras corre**, diagnostica las 6 preguntas del Lab 3 en la tabla del Anexo C. Cada falla es de uno de tres tipos:
   - **R · No encontró:** la cita no trae el fragmento correcto, o no hay cita.
   - **G · Encontró, pero respondió mal:** la cita es correcta y la respuesta no.
   - **I · Inventó:** respondió algo que no está en los documentos.
4. Cuando termine, abre la corrida y revisa los resultados **fila por fila**. Ordénalos por el puntaje más bajo y anota las 3 peores preguntas con su tipo de falla.
   - Pista del ensayo: lo que más falla son las preguntas **fuera del corpus** (inventa) y la regla de **talla** del jean skinny.

✅ **Resultado:** una línea base medida (v1) y un diagnóstico de **por qué** falla tu asesor.

---

## Lab 5 · Mejora v2 y comparación (25 min) · ⏱ 3:05

> **Regla del ciclo:** un solo cambio por versión. Si cambias dos cosas a la vez, no sabrás cuál funcionó.

1. Elige **un** cambio según tu diagnóstico:

| Si la mayoría de fallas son… | Cambio sugerido |
|---|---|
| **G** (respondió mal) o **I** (inventó) | Reemplaza las instrucciones por la **v2** (Anexo B) |
| **R** (no encontró) en preguntas de varios documentos | Sube el **esfuerzo de razonamiento** de la base de *low* a **medium** |

2. Aplica el cambio:
   - **Instrucciones:** en el agente, pega la v2 y guarda una **nueva versión**.
   - **Esfuerzo:** cámbialo en la configuración de `kb-tiendas-p04`. El agente no cambia.
3. Repite las preguntas 2, 3, 4 y 5 del Lab 3 en el playground.
4. Abre tu evaluación `eval-p04` y pulsa **Add run**. Fija la nueva versión con **Pin v2** y desmarca la v1. El dataset y los evaluadores se reutilizan. Pulsa **Submit**.
5. Cuando terminen las dos corridas, selecciónalas y pulsa **Compare runs**.
6. Completa la **tarjeta de decisión** del Anexo D.

> **Ojo con el ruido:** en el ensayo, el mismo agente sacó entre 29 y 34 de 40 en corridas distintas. Una diferencia de 1 o 2 preguntas **no prueba** que la v2 sea mejor. Mira la tabla por tipo de pregunta y, si puedes, repite la corrida.

7. *(Si te sobra tiempo)* Aplica el segundo cambio, agrega otra corrida (*Add run*) y compara.

✅ **Resultado:** dos versiones comparadas con números y una decisión justificada.

---

## Lab 6 · Demostración del instructor (15 min) · ⏱ 3:30

- **Conocimiento por audiencia:** el instructor muestra `kb-gerentes-instructor`, que incluye `gerentes/`. El asistente de gerentes responde la meta de la tienda Andino; tu asesor no.
- **Agente y base por código** (referencia para la Sesión 2). La conexión del agente con la base es una herramienta **MCP** que apunta a la base y solo permite `knowledge_base_retrieve`. Esquema simplificado:

```python
# Conexión del proyecto (tipo RemoteTool, con la identidad administrada del proyecto) hacia:
#   {search_endpoint}/knowledgebases/kb-tiendas-p04/mcp
tool = MCPTool(
    server_label="kb_tiendas",
    server_url=f"{search_endpoint}/knowledgebases/kb-tiendas-p04/mcp?api-version=<versión vigente>",
    project_connection_id="<conexión-kb>",
    allowed_tools=["knowledge_base_retrieve"],
    require_approval="never",
)
```

> La versión exacta de la API y los nombres de las clases cambian. Toma el ejemplo vigente de *Connect agents to Foundry IQ* en Microsoft Learn.

---

## Anexo A · Instrucciones v1 (las del taller)

```
Eres el asesor virtual de Moda Andina, una marca de ropa (ficticia).
- Responde en español, con tono cercano y frases cortas.
- Usa SOLO la información de los documentos (políticas, guía de tallas y catálogo).
  Si no está, dilo y sugiere los canales de atención.
- Cuando recomiendes prendas, incluye la referencia y el precio, y sugiere con qué combinarla.
- Para tallas, pide las medidas si el cliente no las da.
- No respondas temas ajenos a la tienda; redirige amablemente.
```

## Anexo B · Instrucciones v2 (plantilla de 5 secciones)

```
# Rol y propósito
Eres el asistente de tiendas de Moda Andina (marca ficticia). Ayudas a asesores y clientes
con políticas, tallas, catálogo y procedimientos de tienda.

## 1. Qué debe lograr
- Resolver la pregunta con información exacta de la base de conocimiento, en una sola respuesta cuando sea posible.

## 2. Dentro y fuera de alcance
- Dentro: cambios y devoluciones, tallas, productos y precios de la colección vigente,
  procedimientos de tienda y visual merchandising.
- Fuera: temas ajenos a la marca, datos de otros clientes e información interna de gerencia
  (metas, márgenes). Si te la piden, dilo y redirige.

## 3. Cómo comunicarse
- Español, tono cercano, frases cortas. Máximo 120 palabras salvo que pidan detalle.
- Indica el documento fuente de cada dato.

## 4. Cuándo usar el conocimiento
- Consulta SIEMPRE la base de conocimiento antes de responder. No uses conocimiento general
  ni políticas de otras marcas.
- Si la pregunta combina temas (producto + presupuesto + cambio), busca cada parte.
- Tallas: busca la tabla de tallas Y la guía "Cómo tomar medidas y elegir la talla". Ubica
  cintura y cadera por separado en la tabla. Si caen en tallas distintas: en prendas ajustadas
  (jean skinny, bodies, rib) recomienda la talla MAYOR; en oversize, la menor. Explica el cálculo.
- Si dos documentos se contradicen, usa el de vigencia más reciente y menciónalo.

## 5. Cuándo pedir información o detenerse
- Si faltan datos (medidas, fecha de compra, canal), pregúntalos antes de responder.
- Antes de responder, verifica que los documentos recuperados contienen EXACTAMENTE el dato
  pedido (ciudad, país, producto, servicio o fecha). Si no lo contienen, responde solo:
  "No tengo esa información en los documentos de Moda Andina. Puedes consultarla en la línea
  601 000 0000." No completes con datos parecidos de otros temas (por ejemplo, la tarifa
  nacional para un envío a otro país) ni afirmes que algo no existe.
```

## Anexo C · Tabla de diagnóstico

Inicio de la indexación: ____ · Fin: ____

| # | ¿Correcta? | Tipo de falla (R / G / I) | Evidencia (cita o traza) |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |

## Anexo D · Tarjeta de decisión

| | v1 | v2 |
|---|---|---|
| Cambio aplicado | — | |
| Groundedness (promedio) | | |
| Similitud (promedio) | | |
| Preguntas trampa bien respondidas (de 5) | | |
| Conflicto de versiones bien resuelto (de 3) | | |
| Latencia o tokens (de la traza) | | |
| **¿Cuál publicarías y por qué?** | | |

---

## Solución de problemas

| Problema | Solución |
|---|---|
| No veo **Knowledge** en Build | Activa la experiencia **Foundry (nueva)**. Si sigue sin aparecer, avisa al instructor |
| "No tienes permisos" al crear la base o la fuente | Falta un rol en el servicio de búsqueda. Avisa al instructor y usa `kb-tiendas-instructor` |
| Error al conectar la base al agente | Falta el rol para crear conexiones del proyecto. Usa `kb-tiendas-instructor` mientras se corrige |
| La indexación falla en algunos documentos | Revisa el detalle del error en la fuente. Si son pocos, continúa: el resto funciona |
| La evaluación tarda mucho | Continúa con el diagnóstico. El instructor muestra la evaluación precargada |
| El agente sigue citando solo 3 documentos | No quitaste File Search: quítalo y guarda una nueva versión |
