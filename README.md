# Material para participantes · Sesión 1: Agentes con conocimiento empresarial

**Permoda (KOAJ) · GoToCloud** · Ruta de capacitación en Microsoft Foundry · Sesión 1 de 4 · Duración: 4 horas

Hoy el asesor virtual del taller pasa de File Search (3 documentos) a una **base de conocimiento de Foundry IQ** con 29 documentos. La van a **evaluar con 40 preguntas** y a **mejorar de forma medible**.

> ⚠️ Todos los documentos son **ficticios**: corresponden a la marca inventada "Moda Andina" y no son políticas, precios ni cifras reales de Permoda o KOAJ.

## Contenido de esta carpeta

| Archivo / carpeta | Para qué |
|---|---|
| `guias_por_puesto/Guia_puesto_p01.md` … `p06.md` | La guía paso a paso de los Labs 0 a 6, **con los nombres reales de tu puesto**. Abre solo la de tu cuenta: `permoda1` → p01, `permoda2` → p02, y así hasta `permoda6` → p06. **Es lo único que necesitas durante la sesión** |
| `Presentacion_Sesion1_Foundry_IQ.pdf` | La presentación de la sesión |
| `instrucciones/instrucciones_v1.txt` y `instrucciones_v2.txt` | Las instrucciones del asesor para copiar y pegar (Anexos A y B de la guía) |
| `datos/preguntas_evaluacion_s1.jsonl` | Dataset de evaluación del Lab 4: 40 preguntas con su respuesta esperada. **Ya está cargado en tu proyecto**; este archivo es de consulta o respaldo |
| `datos/conocimiento-moda-andina/` | Los 32 documentos ficticios. Ya están cargados en Azure; aquí son solo de consulta |
| `01_Solicitud_de_accesos_Sesion1.md` | Lo que Permoda debe enviar y verificar antes de la sesión (para coordinación y TI) |

## Antes de la sesión

No tienes que instalar, desplegar ni subir nada. Tu puesto ya tiene su proyecto, los modelos, tu agente de partida (`asesor-pNN`), los documentos y el dataset de evaluación.

1. El instructor te asigna una de las 6 cuentas del curso: `permoda1@gotocloud.ai` usa el puesto **p01**, `permoda2` el **p02**… hasta `permoda6` el **p06**. La contraseña se entrega por un canal seguro, nunca en este material.
2. Confirma con el instructor cómo se hace el MFA de tu cuenta.
3. Abre https://ai.azure.com/?tid=ba4f9c7e-2c6c-47ad-822e-bad7839d457b y verifica que ves tu proyecto `proj-pNN`. Si no lo ves, avisa al instructor.
4. Abre la guía de tu puesto: `guias_por_puesto/Guia_puesto_pNN.md`. Antes del Lab 0 tiene una sección de **requisitos previos** y **qué información tiene la base**.

## Ejercicios de la sesión

| Lab | Qué haces | Resultado |
|---|---|---|
| 0 | Ingresas a tu proyecto | Proyecto y modelos listos |
| 1 | Recorres el corpus en Azure Storage | Identificas las trampas: 2 versiones de una política y una carpeta confidencial |
| 2 | Creas la base `kb-tiendas-pNN` en Foundry IQ | 29 documentos indexados |
| 3 | Conectas la base a tu asesor y lo pruebas | Respuestas con citas |
| 4 | Evalúas la v1 con 40 preguntas | Línea base y diagnóstico de fallas (R · G · I) |
| 5 | Haces **un** cambio y comparas v1 vs. v2 | Decisión justificada con números |
| 6 | Demostración del instructor | Conocimiento por audiencia y conexión por código |

## Tarea para la Sesión 2

Trae **10 preguntas reales** que reciban hoy en tiendas o en servicio al cliente. Serán la semilla del dataset del piloto real.
