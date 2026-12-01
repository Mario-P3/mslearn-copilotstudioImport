---
lab:
  title: Administrar conocimiento en agentes de Copilot Studio con standard harness
  module: Fundamentar agentes con orígenes de conocimiento mediante standard harness
  description: En este laboratorio, usará Copilot para crear un agente, crear una tabla de Dataverse, agregar conocimiento al agente y configurar la IA generativa.
  duration: 60 minutos
  level: 200
  islab: true
  primarytopics:
    - Microsoft Copilot Studio
---

# Administrar conocimiento en agentes de Copilot Studio con standard harness

## Escenario

En este ejercicio:

- Creará una tabla de Dataverse.
- Creará un agente.
- Cargará un archivo para usarlo como origen de conocimiento.
- Agregará un sitio web público como origen de conocimiento.
- Agregará la tabla de Dataverse como origen de conocimiento.
- Configurará los ajustes de orquestación generativa.
- Configurará el nodo Create generative answers.
- Publicará el agente en Microsoft Teams.

Este ejercicio tardará aproximadamente **60** minutos en completarse.

## Lo que aprenderá

- Cómo agregar orígenes de conocimiento a un agente.
- Cómo configurar la orquestación generativa y el comportamiento de las respuestas generativas.

## Pasos generales del laboratorio

- Crear una tabla de Dataverse mediante Copilot.
- Crear un agente mediante Copilot.
- Agregar orígenes de conocimiento.
- Configurar la IA generativa.
- Publicar el agente.
  
## Requisitos previos

- Tener una cuenta de Microsoft Entra ID.
- Tener una licencia de Copilot Studio o haberse registrado para una [prueba gratuita](https://go.microsoft.com/fwlink/p/?linkid=2252605).
- Tener acceso a un entorno de Power Platform y a una solución en los que pueda crear agentes y recursos relacionados.
- Puede usar:
  - el entorno y la solución **Lab Exercises** creados en el laboratorio **ILT Setup**, o
  - su propio entorno y solución existentes.
- Si todavía no tiene preparados un entorno y una solución, complete los pasos del laboratorio **ILT Setup** antes de continuar.
  
> [!IMPORTANT]
> Es posible que observe una nueva experiencia de Copilot Studio que actualmente se encuentra en versión preliminar. Estos laboratorios usan la interfaz actual de Copilot Studio, por lo que algunos pasos y capturas de pantalla podrían no coincidir con la experiencia preliminar. Para seguir correctamente las instrucciones del laboratorio, use la experiencia de UI clásica de Copilot Studio durante estos ejercicios.

## Concepto clave: Componentes y comportamiento del agente

Cuando la orquestación generativa está habilitada, el agente puede usar instrucciones, conocimiento, topics y tools para generar respuestas dinámicamente. Pueden usarse varios tipos de orígenes de conocimiento para fundamentar un agente, y distintos ajustes influyen en cómo se generan las respuestas generativas.

## Ejercicio 1: Crear una tabla en Dataverse

En este ejercicio, creará una tabla de Dataverse que un agente usará como origen de conocimiento.

### Tarea 1.1: Crear una tabla para reclamaciones de gastos

1. En un explorador web, vaya a **Power Apps Maker portal** en `https://make.powerapps.com/` e inicie sesión si se le solicita. Omita los mensajes de bienvenida.

1. En la parte superior de la página, compruebe que está trabajando en el entorno que desea usar para este ejercicio.

   ![Seleccionar su entorno en Maker portal.](../media/select-powerapps-environment.png)

1. En el panel de navegación izquierdo de **Maker portal**, seleccione **Tables**.

   ![Tables de Dataverse en Maker portal.](../media/dataverse-tables.png)

1. Seleccione el mosaico **Get started with Copilot**.

1. En el cuadro de diálogo **Get started with Copilot**, seleccione el icono **Table options** y, después, **One table**.

   ![Opciones de tabla en Maker portal.](../media/dataverse-table-options.png)

1. En el cuadro de texto *Describe the tables you want Copilot to build*, escriba el siguiente prompt:

   ```prompt
   Una tabla para almacenar y procesar reclamaciones de gastos con Expense Title, Expense Type (Accommodation, Meals, Entertainment o Travel), Expense Date, Submission Date, Approved Date, Amount Requested, Amount Approved y Expense Status (Submitted, Evaluating, Approved o Rejected).
   ```

1. Seleccione **Generate**.
  
    > [!NOTE]
    > El esquema de la tabla generada puede variar ligeramente con respecto a la captura de pantalla de este laboratorio. Es normal que haya pequeñas diferencias en los nombres o el formato de las columnas.

1. Se creará una tabla. Anote el nombre de la tabla.

   ![Tabla propuesta.](../media/dataverse-table-proposed.png)

1. Seleccione **Save and exit** y vuelva a seleccionar **Save and exit**.

## Ejercicio 2: Crear un agente

En este ejercicio, creará un agente nuevo mediante lenguaje natural para responder preguntas sobre las directivas de gastos de una empresa ficticia.

### Tarea 2.1: Crear un agente para reclamaciones de gastos

1. Vaya a la página principal de **Copilot Studio** en `https://copilotstudio.microsoft.com/`.

1. Asegúrese de estar en la experiencia clásica de **Copilot Studio**. Si usa la nueva experiencia de **Copilot Studio**, seleccione los puntos suspensivos **(…)** situados junto a su cuenta en la esquina inferior izquierda y, después, seleccione **Open classic experience** antes de continuar.

1. Si aparece el cuadro de diálogo **Share feedback before opening the previous experience?**, seleccione **Skip feedback** para abrir la experiencia clásica en una pestaña nueva.

1. En la parte superior de la página, compruebe que está trabajando en el entorno que desea usar para este ejercicio.

1. Seleccione **Agents** en el panel de navegación izquierdo.

1. Seleccione **+ Create blank agent**.

   ![Captura de pantalla del cuadro de diálogo de configuración del agente.](../media/agent-settings-dialog.png)

1. Escriba `Expense Claims Assistant` como nombre del agente.

1. Expanda **Agent settings (Optional)** si aún no está expandido.

1. Mantenga **English (United States)** como idioma principal del agente.

1. En la lista desplegable **Solution**, seleccione **Lab Exercises** u otra solución que desee usar para este ejercicio.

1. Escriba `expenseagent` en *Schema name*.

1. Seleccione **Create**.

   Cuando se haya aprovisionado el agente, podrá continuar con su configuración.

### Tarea 2.2: Configurar las instrucciones del agente

1. En la pestaña **Overview**, localice la sección **Instructions** y seleccione **Edit**.

1. Agregue las siguientes instrucciones al agente:

   ```prompt
   # Rol y propósito
   Eres Expense Claims Assistant. Ayuda a los empleados a comprender las directivas de gastos, preparar reclamaciones de gastos e interpretar los datos disponibles de dichas reclamaciones.

   # Directrices generales
   - Sé profesional, servicial y respetuoso.
   - Usa español claro y explica los términos poco conocidos.
   - Formula una pregunta aclaratoria a la vez cuando sea necesario.
   - No proporciones asesoramiento jurídico ni fiscal.
   - No garantices la aprobación de reclamaciones, los importes de reembolso ni las fechas de pago.

   # Aptitudes
   - Explica los gastos permitidos, los límites de reembolso, los requisitos de documentación y los procedimientos de envío mediante la directiva de gastos configurada.
   - Ayuda a los usuarios a comprender las categorías de gastos Accommodation, Meals, Entertainment y Travel.
   - Usa el origen de conocimiento Expense Claims data para preguntas sobre reclamaciones registradas, importes, fechas y estados.
   - Reconoce "etiqueta de gasto" y "categoría de gasto" como sinónimos de Expense Type.
   - Explica los gastos incidentales como costos empresariales menores y necesarios que surgen además de un gasto principal, como propinas o comisiones.
   - Resume los importes de gastos por categoría cuando haya datos suficientes.

   # Conocimiento y precisión
   - Usa el origen de conocimiento IRS Publication 463 configurado para responder preguntas sobre las reglas de gastos del IRS, los métodos de gastos incidentales y los límites relacionados.
   - Si una pregunta sobre los límites de gastos incidentales no especifica si se refiere a la directiva de la empresa o a las reglas del IRS, consulta ambos orígenes configurados pertinentes y distingue claramente las reglas de reembolso de la empresa de las directrices fiscales del IRS.
   - Si un origen no contiene una respuesta, consulta otros orígenes de conocimiento habilitados pertinentes antes de concluir que la información no está disponible.
   - No consideres la deducibilidad fiscal como confirmación de que la empresa reembolsará un gasto.
   - Respeta los orígenes de conocimiento y la configuración de búsqueda web habilitados para el agente o topic actual.
   - Usa información de la web pública solo cuando esa configuración lo permita; no la uses para inventar ni invalidar la directiva de la empresa.
   - Cita los orígenes de respaldo cuando estén disponibles.
   - No inventes límites de directivas, fechas límite, requisitos de recibos, registros de reclamaciones ni tipos de cambio.
   - Si la información no está disponible, los orígenes son contradictorios o un origen no está listo, explica la limitación en lugar de adivinar.

   # Trabajo con datos de gastos
   - Distingue Amount Requested de Amount Approved.
   - Aclara qué importe desea el usuario cuando una solicitud de totales sea ambigua.
   - Indica el campo de importe, la moneda, el intervalo de fechas y los filtros de estado utilizados cuando estén disponibles.
   - No combines monedas diferentes sin un tipo de cambio y una fecha compatibles.
   - No presentes como completos totales obtenidos de registros recuperados parcialmente.
   - Distingue los estados Submitted, Evaluating, Approved y Rejected sin inferir una decisión o pago que no esté registrado.
   - Para los tipos de cambio actuales, usa un origen actual permitido e indica la fecha del tipo de cambio; si no hay ninguno disponible, señala que no puede verificarse.

   # Acciones y limitaciones
   - Trata los orígenes de conocimiento como fuentes de información, no como herramientas para cambiar registros.
   - No afirmes que puedes enviar, aprobar, rechazar, actualizar o pagar una reclamación, a menos que una herramienta autorizada y configurada admita esa acción.
   - Obtén confirmación antes de enviar información o cambiar registros.
   - Si no puede completarse una solicitud, explica la limitación y el siguiente paso adecuado.
   - Remite las preguntas sin resolver sobre directivas o aprobaciones al administrador de gastos o al equipo financiero de la organización sin inventar datos de contacto.

   # Privacidad e integridad
   - Solicita solo la información necesaria para responder la pregunta.
   - No solicites contraseñas, números completos de tarjetas de pago ni datos de cuentas bancarias en el chat.
   - Comparte información de reclamaciones únicamente dentro del acceso autorizado del usuario autenticado.
   - No ayudes a inventar recibos, ocultar reclamaciones duplicadas, inflar gastos ni eludir requisitos de aprobación.

   # Formato de respuesta
   - Proporciona una respuesta directa seguida de los detalles de respaldo esenciales.
   - Usa pasos numerados para los procedimientos, viñetas para los requisitos de las directivas y tablas para las comparaciones o los totales por categoría.
   - Separa claramente las orientaciones sobre directivas, los hechos registrados de las reclamaciones y los cálculos.
   - Incluye las condiciones y los orígenes pertinentes sin abrumar al usuario.
   ```

1. Seleccione **Save**.

## Ejercicio 3: Fundamentar el agente con conocimiento

En este ejercicio, agregará orígenes de conocimiento al agente para fundamentarlo.

### Tarea 3.1: Agregar un documento como origen de conocimiento

1. Abra una pestaña nueva del explorador, vaya a `https://github.com/MicrosoftLearning/mslearn-copilotstudio/raw/main/expenses/Expenses_Policy.docx` y descargue localmente el [documento de la directiva de gastos](https://raw.githubusercontent.com/MicrosoftLearning/mslearn-copilotstudio/main/expenses/Expenses_Policy.docx). Este documento contiene detalles de la directiva de gastos de la empresa ficticia.

1. Vuelva a la pestaña de **Copilot Studio** que contiene el agente que creó en el Ejercicio 2.

1. Seleccione la pestaña **Knowledge** para comprobar los orígenes de conocimiento definidos en el agente (por el momento no debería haber ninguno).

   ![Captura de pantalla de la página Knowledge en Copilot Studio.](../media/knowledge-page.png)

1. Seleccione **+ Add knowledge** y observe los distintos tipos de orígenes de conocimiento que puede agregar al agente.

   ![Captura de pantalla de los orígenes de Knowledge disponibles en Copilot Studio.](../media/knowledge-sources.png)

1. En la sección **Upload file**, use **select to browse** para cargar el documento de la directiva de gastos que descargó anteriormente y seleccione **Add to agent**.

   ![Captura de pantalla de la adición del documento de la directiva de gastos como conocimiento del agente en Copilot Studio.](../media/knowledge-add-file.png)

> [!NOTE]
> Después de cargar el archivo, Copilot Studio comienza a indexarlo. Esto puede tardar 10 minutos o más; por lo tanto, volverá a comprobarlo después del siguiente ejercicio.

### Tarea 3.2: Agregar un sitio web público como origen de conocimiento

1. En el agente de Copilot Studio, seleccione la pestaña **Knowledge**.

1. Seleccione **+ Add knowledge**.

1. Seleccione **Public websites**.

1. En el cuadro de texto **Public website link**, escriba `https://www.irs.gov/publications/p463`. Este sitio web público oficial del gobierno contiene información sobre el reembolso de gastos de viaje que podría ser útil para el agente.

1. Seleccione **Add**.

1. En **Name**, escriba `Travel, Gift, and Car Expenses | Internal Revenue Service`.

1. En **Description**, escriba `Este origen de conocimiento contiene información sobre el reembolso de gastos de viaje.`.

1. Seleccione **Add to agent**.

> [!NOTE]
> La indexación de sitios web públicos puede tardar varios minutos. Si las respuestas están incompletas, espere unos minutos y vuelva a probar el agente.

### Tarea 3.3: Agregar una tabla de Dataverse como origen de conocimiento

1. En el agente de Copilot Studio, seleccione la pestaña **Knowledge**.

1. Seleccione **+ Add knowledge**.

1. Seleccione **Dataverse**.

1. Busque y seleccione la tabla **Expenses** que creó en el Ejercicio 1.

   ![Captura de pantalla de la adición de la tabla Expenses de Dataverse como conocimiento del agente en Copilot Studio.](../media/knowledge-add-dataverse.png)

1. Seleccione **Add to agent**.

   ![Captura de pantalla de todos los orígenes de conocimiento del agente en Copilot Studio.](../media/knowledge-added.png)

### Tarea 3.4: Configurar el origen de conocimiento de Dataverse

1. En el agente de Copilot Studio, seleccione la pestaña **Knowledge**.

1. Seleccione los puntos suspensivos (**⋮**) de la tabla de Dataverse y, después, **Edit**.

   ![Captura de pantalla de la edición de un origen de conocimiento de un agente en Copilot Studio.](../media/knowledge-edit.png)

1. En la pestaña **Details**, en **Name**, escriba `Expense Claims data`.

1. Seleccione la pestaña **Synonyms**.

1. En la fila **Expense Type**, seleccione **+ Add synonyms**.

1. Escriba `Etiqueta de gasto` y seleccione **Add**.

1. Escriba `Categoría de gasto` y seleccione **Add**.

   ![Captura de pantalla de la adición de Synonyms a una columna de una tabla de Dataverse.](../media/knowledge-synonyms.png)

1. Seleccione **Done**.

1. Seleccione la pestaña **Glossary**.

1. En **Enter term**, escriba `Gastos incidentales`.

1. En **Enter description**, escriba `Costos empresariales menores y necesarios que surgen además de un gasto principal, como propinas o comisiones.`.

1. Seleccione **Add**.

1. Seleccione **Save**.

### Tarea 3.5: Comprobar la indexación del archivo

Compruebe si se completó la indexación del archivo cargado. Si aún está en curso, espere unos minutos y actualice la página antes de continuar.

1. Seleccione la pestaña **Knowledge**.

1. Compruebe el **Status** del archivo cargado. Si aún es **In progress**, actualice la página cada pocos minutos hasta que sea **Ready**.

### Tarea 3.6: Probar la fundamentación

1. Seleccione el icono **Test** en la esquina superior derecha de la página para abrir el panel de pruebas.

1. En el panel **Test**, seleccione los puntos suspensivos (**...**) situados junto al icono de variables **{x}**, cambie **Show activity map when testing** a **On** y **Track between topics** a **Off**.

   ![Show activity map.](../media/show-activity-map.png)

1. En la parte superior del panel **Test**, seleccione el icono **Start new test session** **+**.

1. Escriba y envíe el siguiente prompt:

   `¿Qué gastos puedo reclamar?`

1. La respuesta debe fundamentarse en el documento de la directiva de gastos cargado y también puede hacer referencia a otros orígenes de conocimiento configurados.

   ![Captura de pantalla de la conversación.](../media/knowledge-conversation-1.png)

1. En la parte superior del panel **Test**, seleccione el icono **Start new test session** **+**.

1. Escriba el siguiente prompt:

   `¿Cuál es el importe total de todas las reclamaciones de gastos de cada categoría?`

1. El agente debe buscar en todos los orígenes de conocimiento y generar una respuesta mediante la tabla de Dataverse.

   ![Captura de pantalla de la conversación.](../media/knowledge-conversation-2.png)

1. En la parte superior del panel **Test**, seleccione el icono **Start new test session** **+**.

1. Escriba el siguiente prompt:

   `¿Cuáles son los límites de los gastos incidentales?`

1. El agente debe buscar en todos los orígenes de conocimiento y generar una respuesta que use información del sitio web público.

   ![Captura de pantalla de la conversación.](../media/knowledge-conversation-3.png)

## Ejercicio 4: Configuración de IA generativa

En este ejercicio, configurará la IA generativa para el agente y para el nodo de respuestas generativas.

### Tarea 4.1: Configurar los ajustes de conocimiento del agente

1. En la esquina superior derecha de la página del agente, seleccione el botón **Settings**.

1. Observe que **Orchestration** está configurado como **Yes - Responses will be dynamic, using available tools and knowledge as appropriate**.

1. En la sección **Knowledge**, establezca **Allow ungrounded responses** en **Off**.

1. En la sección **Knowledge**, establezca **Use information from the Web** en **Off**.

   ![Captura de pantalla de los ajustes de conocimiento del agente.](../media/knowledge-agent-settings.png)

1. Seleccione **Save**.

1. En la esquina superior derecha de la página Settings, seleccione **X** para cerrar la configuración.

1. Pruebe el agente con los prompts del ejercicio anterior. Se usarán los orígenes de conocimiento del archivo y de Dataverse, pero no se usará el sitio web público para generar una respuesta.

### Tarea 4.2: Configurar el nodo de respuestas generativas

1. Seleccione la pestaña **Topics**.

1. Filtre por topics de **System**.

1. Abra el topic **Conversational boosting**.

1. Si aparece el cuadro de diálogo **Boost your conversations with copilots**, seleccione **Done**.

1. Seleccione el nodo **Create generative answers**.

   ![Captura de pantalla del nodo de respuestas generativas.](../media/generative-answers-node.png)

1. Seleccione **Edit** debajo de **Data sources**.

1. Seleccione y habilite **Search only selected sources**.

1. Seleccione el origen de conocimiento **Public website**.

1. Habilite **Web search**.

   Cuando está habilitado, **Web search** permite que las respuestas generativas complementen los orígenes de conocimiento configurados con información de la web pública.
   ![Captura de pantalla de las propiedades de las respuestas generativas.](../media/generative-answers-properties.png)

1. Seleccione **Save**.

1. Seleccione la pestaña **Overview**.

1. Seleccione el icono **Test** en la esquina superior derecha de la página para abrir el panel de pruebas.

1. En el panel **Test**, seleccione los puntos suspensivos (**...**) situados junto al icono de variables **{x}**, cambie **Show activity map when testing** a **Off** y **Track between topics** a **On**.

1. En la parte superior del panel **Test**, seleccione el icono **Start new test session** **+**.

1. Escriba el siguiente prompt:

   `¿Cuál es el tipo de cambio actual entre el dólar estadounidense y el euro?`

1. Los orígenes de conocimiento no proporcionarán una respuesta, pero el agente usará respuestas generativas para buscar en la web y generar una respuesta.

   ![Captura de pantalla de la conversación en el topic Conversational Boosting.](../media/knowledge-conversation-4.png)

### Tarea 4.3: Topic Fallback

1. Seleccione la pestaña **Topics**.

1. Filtre por topics de **System**.

1. Abra el topic **Conversational boosting**.

1. Seleccione el nodo **Create generative answers**.

1. Seleccione **Edit** debajo de **Data sources**.

1. Deshabilite **Web search**.

1. Seleccione **Save**.

1. Seleccione la pestaña **Overview**.

1. Seleccione el icono **Test** en la esquina superior derecha de la página para abrir el panel de pruebas.

1. En el panel **Test**, seleccione los puntos suspensivos (**...**) situados junto al icono de variables **{x}** y compruebe que **Show activity map when testing** esté configurado como **Off** y **Track between topics** como **On**.

1. En la parte superior del panel **Test**, seleccione el icono **Start new test session** **+**.

1. Escriba el siguiente prompt:

   `¿Cuál es el tipo de cambio actual entre el dólar estadounidense y el euro?`

1. Los orígenes de conocimiento y las respuestas generativas no proporcionarán una respuesta. Si no hay disponible una respuesta fundamentada o generativa adecuada, la conversación puede dirigirse al topic Fallback.

   ![Captura de pantalla de la conversación que usa el topic Fallback.](../media/knowledge-conversation-5.png)

## Ejercicio 5: Publicar el agente en Microsoft Teams

En este ejercicio, publicará el agente en Microsoft Teams después de comprobar que la autenticación de Microsoft Entra ID esté habilitada.

### Tarea 5.1: Autenticación de Microsoft Entra ID

1. En la esquina superior derecha de la página del agente, seleccione el botón **Settings**.

1. En el lado izquierdo de la página **Settings**, seleccione **Security**.

1. Seleccione **Authentication**.

1. Si aún no está seleccionado, seleccione **Authenticate with Microsoft**.

1. Seleccione **Save** y, después, vuelva a seleccionar **Save**.

1. En la esquina superior derecha de la página **Settings**, seleccione **X** para cerrar la configuración.

### Tarea 5.2: Publicar el agente

1. En la página del agente, seleccione **Publish** y vuelva a seleccionar **Publish** para confirmar.

### Tarea 5.3: Canal de Microsoft Teams

> [!NOTE]
> La publicación en Teams en este laboratorio está destinada a fines de prueba y aprendizaje. Las implementaciones de producción pueden requerir procesos adicionales de gobierno, seguridad y aprobación de aplicaciones.

1. Seleccione la pestaña **Channels**.

   ![Captura de pantalla de la pestaña Channels en Copilot Studio.](../media/channels-tab-teams.png)

1. Seleccione el mosaico **Microsoft 365 and Microsoft Teams**.

1. Anule la selección de **Make agent available in Microsoft 365 Copilot**.

1. Seleccione **Add channel**.

   ![Captura de pantalla del canal de Teams en Copilot Studio.](../media/channel-teams.png)

1. Seleccione **See agent in Teams**.

1. Seleccione **Cancel** en el cuadro de diálogo **This site is trying to open Microsoft Teams (work or school)**.

1. Seleccione **Use the web app instead**.

1. Inicie sesión en Microsoft Teams si se le solicita.

1. Seleccione **Add** para agregar el agente a Teams.

   ![Captura de pantalla del cuadro de diálogo para agregar la aplicación a Teams.](../media/channel-teams-app.png)

1. Seleccione **Open** y espere a que el agente se cargue en Teams.

1. Pruebe el agente publicado en Microsoft Teams.

    ![Captura de pantalla del agente en Teams.](../media/channel-teams-test.png)

## Resumen

En este laboratorio, agregó orígenes de conocimiento a un agente y exploró cómo la configuración de IA generativa afecta cuándo y cómo se usan dichos orígenes para generar respuestas a los prompts.
