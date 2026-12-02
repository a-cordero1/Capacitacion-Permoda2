# Solicitud de accesos · Ruta Microsoft Foundry · Sesión 1 (Foundry IQ)

**Para:** Permoda (KOAJ) · **De:** GoToCloud
**Ambiente:** tenant GoToCloud · suscripción GoToCloudAI · grupo de recursos `rg-permoda-foundry-taller`
**Duración:** 4 horas.

> Las cuentas de esta ruta deben quedar activas **durante las 4 sesiones**, desde 3 días antes de la Sesión 1 hasta 15 días después de la Sesión 4.

## 1. Qué necesitamos de Permoda

La sesión usa **las mismas 6 cuentas del taller** (`permoda1@gotocloud.ai` a `permoda6@gotocloud.ai`), una por puesto de trabajo. Si asisten más de 6 personas, trabajan en parejas.

- **Lista de asistentes** y quién usa cada cuenta. Para cada uno: nombre y cargo/área, para ajustar los ejemplos.
- **Quién tiene el dispositivo de MFA** de cada cuenta el día de la sesión.

**Una sola vez, del área de TI de Permoda:**

- Confirmar que la red o el proxy de Permoda **no bloquean** estos dominios:
  - `portal.azure.com`, `ai.azure.com`, `login.microsoftonline.com`
  - `*.services.ai.azure.com`, `*.openai.azure.com`, `*.cognitiveservices.azure.com`
  - **Nuevos en esta sesión:** `*.search.windows.net` y `*.blob.core.windows.net`. El portal los usa para crear la base de conocimiento y para ver los documentos.
- **Equipos:** portátil con Edge o Chrome actualizado. No se necesita Python para esta sesión.

## 2. Lo que hace GoToCloud (no requiere acción de Permoda)

- Ya preparó los puestos de trabajo: `permoda1` usa `fdy-permoda-p01` / `proj-p01`, y así hasta `permoda6` con el p06. Cada puesto tiene los modelos, el agente de partida, los documentos y el dataset, y una guía con sus nombres reales.
- El administrador de GoToCloud asigna los permisos de la sesión a las 6 cuentas.
- Ya preparó el servicio compartido de Foundry IQ (`srch-permoda-taller-cus`) y el almacenamiento con los documentos ficticios (`stpermodataller`).
- Hace una prueba de ingreso con 1 o 2 participantes 2 días antes de la sesión.

## 3. Mensaje sugerido para enviar a Permoda

> Hola, equipo de Permoda:
>
> Para la Sesión 1 de la ruta de Microsoft Foundry (Foundry IQ: agentes con conocimiento empresarial, 4 horas) usaremos las mismas 6 cuentas del taller (permoda1 a permoda6@gotocloud.ai). Necesitamos la lista de asistentes, con nombre y cargo/área, quién usará cada cuenta y quién tiene el dispositivo de MFA de cada una.
>
> Además, pedimos al área de TI confirmar que su red no bloquea portal.azure.com, ai.azure.com, *.search.windows.net ni *.blob.core.windows.net.
>
> Antes de la sesión les enviaremos la guía de cada puesto y el material de apoyo.
