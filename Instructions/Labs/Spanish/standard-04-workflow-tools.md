---
lab:
  title: Usar workflows como tools con standard harness
  module: Incorporar workflows para mejorar el comportamiento del agente con standard harness
  description: En este laboratorio, usará Copilot para crear un agente, crear workflows y agregar workflows como tools al agente y a un topic.
  duration: 60 minutos
  level: 200
  islab: true
  primarytopics:
    - Microsoft Copilot Studio
---

# Usar workflows como tools con standard harness

## Escenario

En este ejercicio:

- Creará un agente.
- Creará workflows.
- Agregará workflows como tools.
- Usará tools en el agente y en topics.
- Probará el agente.

Este ejercicio tardará aproximadamente **60** minutos en completarse.

## Lo que aprenderá

- Cómo permiten los workflows que los agentes realicen acciones deterministas.
- Cómo configurar workflows como tools.
- Cómo usar workflows en un topic.

## Pasos generales del laboratorio

- Crear un agente mediante Copilot.
- Crear un workflow para enviar un mensaje a Microsoft Teams.
- Agregar el workflow como tool al agente.
- Crear un workflow y agregarlo a un topic.
  
## Requisitos previos

- Tener una cuenta de Microsoft Entra ID.
- Tener una licencia de Copilot Studio o haberse registrado para una [prueba gratuita](https://go.microsoft.com/fwlink/p/?linkid=2252605).
- Tener acceso a un entorno de Power Platform y a una solución en los que pueda crear agentes y recursos relacionados.
- Tener acceso a Microsoft Teams y permiso para publicar mensajes en un canal de Teams.
- Puede usar:
  - el entorno y la solución **Lab Exercises** creados en el laboratorio **ILT Setup**, o
  - su propio entorno y solución existentes.
- Si todavía no tiene preparados un entorno y una solución, complete los pasos del laboratorio **ILT Setup** antes de continuar.
  
> [!IMPORTANT]
> Es posible que observe una nueva experiencia de Copilot Studio que actualmente se encuentra en versión preliminar. Estos laboratorios usan la interfaz actual de Copilot Studio, por lo que algunos pasos y capturas de pantalla podrían no coincidir con la experiencia preliminar. Para seguir correctamente las instrucciones del laboratorio, use la experiencia de UI clásica de Copilot Studio durante estos ejercicios.

## Concepto clave: Componentes y comportamiento del agente

Cuando la orquestación generativa está habilitada, el agente puede usar instrucciones, conocimiento, topics y tools para generar respuestas dinámicamente. El agente puede usar tools para realizar acciones en sistemas externos, recuperar datos y enviar mensajes. Las tools suelen usarse para realizar acciones o recuperar datos externos, mientras que los topics guían flujos de conversación estructurados.

## Ejercicio 1: Crear un agente

En este ejercicio, creará un agente nuevo mediante lenguaje natural para analizar, clasificar y priorizar tareas.

### Tarea 1.1: Crear un agente para analizar tareas

1. Vaya a la página principal de **Copilot Studio** en `https://copilotstudio.microsoft.com/`.

1. Asegúrese de estar en la experiencia clásica de **Copilot Studio**. Si usa la nueva experiencia de **Copilot Studio**, seleccione los puntos suspensivos **(…)** situados junto a su cuenta en la esquina inferior izquierda y, después, seleccione **Open classic experience** antes de continuar.

1. Si aparece el cuadro de diálogo **Share feedback before opening the previous experience?**, seleccione **Skip feedback** para abrir la experiencia clásica en una pestaña nueva.

1. En la parte superior de la página, compruebe que está trabajando en el entorno que desea usar para este ejercicio.

1. Seleccione **Agents** en el panel de navegación izquierdo.

1. Seleccione **+ Create blank agent**.

   ![Captura de pantalla del cuadro de diálogo de configuración del agente.](../media/agent-settings-dialog.png)

1. Escriba `Analyze Task Agent` como nombre del agente.

1. Expanda **Agent settings (Optional)** si aún no está expandido.

1. Mantenga **English (United States)** como idioma principal del agente.

1. En la lista desplegable **Solution**, seleccione **Lab Exercises** u otra solución que desee usar para este ejercicio.

1. Escriba `analyzetaskagent` en *Schema name*.

1. Seleccione **Create**.

   Cuando se haya aprovisionado el agente, podrá continuar con su configuración.

## Ejercicio 2: Crear una tool de workflow

En este ejercicio, creará un workflow que envíe un mensaje a Microsoft Teams. Agregará este workflow al agente.

> [!NOTE]
> Las respuestas del agente, el comportamiento de orquestación y el uso de tools pueden variar ligeramente con respecto a las capturas de pantalla de este laboratorio, según la configuración del inquilino y el comportamiento del modelo.

### Tarea 2.1: Crear el workflow Send Message to Teams

1. En Copilot Studio, seleccione **Tools** en el panel de navegación izquierdo.

   ![Captura de pantalla de la página de registro de Tools.](../media/copilot-studio-tools-registry.png)

1. Seleccione **+ Add a tool** o **+ New tool**.

1. En el cuadro de diálogo **Add Tool**, seleccione el mosaico **Agent flow**.

1. Compruebe que el activador **When an agent calls the flow** y la acción **Respond to the agent** se hayan agregado al workflow.

   ![Captura de pantalla de un workflow nuevo.](../media/workflow-new.png)

1. Seleccione el paso del activador **When an agent calls the flow** y, después, **+ Add an input**.

1. Seleccione **Text**.

1. Escriba `Task Summary` en *Input* y `Tareas analizadas` en *Please enter your input*.

   ![Captura de pantalla de las propiedades del activador del flujo.](../media/workflow-trigger-step.png)

1. Seleccione **Save draft** cerca de la esquina superior derecha de la página.

1. Seleccione la pestaña **Overview**.

1. En la sección **Details**, seleccione **Edit**.

   ![Captura de pantalla de las propiedades de detalles del flujo.](../media/workflow-details.png)

1. En el panel **Details**, cambie **Flow name** a `Send Summary to Teams`.

1. En **Description**, escriba `Publica en Teams un mensaje con el resumen del análisis de tareas`.

1. Seleccione **Save**.

### Tarea 2.2: Acción para publicar en Teams

1. Seleccione la pestaña **Designer**.

1. Seleccione el icono **+** situado entre los dos pasos del workflow para insertar una acción nueva.

1. Escriba `Teams` en el campo **Search** y seleccione **See more** para el conector **Microsoft Teams**.

   ![Captura de pantalla de la búsqueda del conector en el workflow.](../media/workflow-teams-connector.png)

1. Seleccione la acción **Post message in a chat or channel**.

1. Seleccione **Sign in**.

   > [!NOTE]
   > Si recibe el error "Failed to create OAuth connection: ClientWarning: The browser has blocked the connection authentication popup window", seleccione el icono de **pop-up blocked** en la barra de direcciones del explorador y, después, seleccione **Always allow pop-ups and redirects from `https://copilotstudio.microsoft.com`**.

1. Seleccione su cuenta.

1. Si aparece el cuadro de diálogo **Confirmation required**, active la casilla **I have verified this request and trust the source** y seleccione **Allow access**.

1. En **Post as**, seleccione **Flow bot**.

1. En **Post in**, seleccione **Channel**.

1. En **Team**, seleccione un equipo de la lista, por ejemplo, **Contoso**.

1. En **Channel**, seleccione un canal de la lista, por ejemplo, **General**.

1. En *Message* (o *Adaptive Card*, si aparece), use **Dynamic Content** para seleccionar **Task Summary**.

   ![Captura de pantalla de la acción de Teams en el workflow.](../media/workflow-teams-action.png)

### Tarea 2.3: Acción de respuesta

1. Seleccione el nodo **Respond to the agent** en el lienzo de creación y, después, **+ Add an output**.

1. Seleccione **Text**.

1. En *Enter a name*, escriba `Message`.

1. En *Enter a value to respond with*, use **Dynamic Content** y seleccione el **Message link** de la acción de Teams.

   ![Captura de pantalla de la acción de respuesta del workflow.](../media/workflow-response-action.png)

1. Seleccione **Save draft** cerca de la esquina superior derecha de la página.

1. Seleccione **Publish** cerca de la esquina superior derecha de la página.

1. En Copilot Studio, seleccione **Tools** en el panel de navegación izquierdo para comprobar que el estado del workflow sea **Ready**.

### Tarea 2.4: Agregar el workflow como tool al agente

1. Seleccione **Agents** en el panel de navegación izquierdo.

1. Abra el agente **Task Analysis**.

1. Seleccione la pestaña **Tools**.

1. Seleccione **+ Add a tool**. En algunas experiencias, esta opción aparece como **+ New tool**.

1. En el cuadro de diálogo **Add tool**, seleccione el filtro **Flow**.

   ![Captura de pantalla de la adición de un workflow como tool.](../media/workflow-add-tool.png)

1. Seleccione el workflow **Send Summary to Teams**.

1. Seleccione **Add and configure**.

1. En la sección **Details**, en **Description**, escriba `Envía un resumen del análisis de tareas completado a un canal de Microsoft Teams`.

1. Expanda **Additional details** y, después, seleccione o escriba lo siguiente:

   - **When this tool may be used**: Agent may use this tool at any time
   - **Ask the end user before running**: No
   - **Credentials to use**: End user credentials
   - **Description**: `Inicia sesión para notificar a Teams`

1. En la sección **Inputs**, en *Fill using*, seleccione **Dynamically fill with AI**.
  
   Esto permite que el agente determine dinámicamente el valor de entrada adecuado a partir del contexto de la conversación.

1. En la sección **Completion**, en **After running**, seleccione **Write the response with generative AI**.

   ![Captura de pantalla de la configuración del workflow como tool.](../media/workflow-tool-configuration.png)

1. Seleccione **Save**.

### Tarea 2.5: Agregar instrucciones al agente

1. Seleccione la pestaña **Overview**.

1. En la sección **Instructions**, seleccione **Edit**.

1. Escriba las siguientes instrucciones. Cuando el texto muestre un marcador de posición como `<Send Summary to Teams>`, no escriba el marcador. En su lugar, escriba `/` y seleccione la tool **Send Summary to Teams** en la lista para insertarla como referencia:

  ```prompt
   # Propósito
   El propósito de este agente es analizar, clasificar y priorizar tareas, y enviar un resumen del análisis a un canal de Microsoft Teams.

   # Directrices generales
   - Mantén un tono profesional y comprensivo.
   - Usa siempre los topics y tools que se indican a continuación. No respondas basándote en tu propio conocimiento.

   # Aptitudes
   - Usa la tool <Send Summary to Teams> para publicar un resumen del análisis de tareas en Microsoft Teams.

   # Instrucciones paso a paso
   1. Analizar tareas
      - Clasifica y prioriza las tareas que proporciona el usuario.
   2. Enviar los resultados
      - Usa la tool <Send Summary to Teams> cuando finalice el análisis de tareas.
   ```

   ![Captura de pantalla de la referencia a la tool de workflow en las instrucciones del agente.](../media/workflow-add-tool-to-instructions.png)

5. Seleccione **Save**.

### Tarea 2.6: Probar la tool de workflow en el agente

1. Seleccione el icono **Test** en la esquina superior derecha de la página para abrir el panel de pruebas.

1. En el panel **Test**, seleccione los puntos suspensivos (**...**) situados junto al icono de variables **{x}**, cambie **Show activity map when testing** a **On** y **Track between topics** a **Off**.

   ![Show activity map.](../media/show-activity-map.png)

1. En la parte superior del panel **Test**, seleccione el icono **Start new test session** **+**.

1. Cuando aparezca el mensaje **Conversation Start**, el agente iniciará una conversación. Como respuesta, intente activar el topic que creó:

   `Analiza esta lista de tareas: 1. Crear un agente, 2. Probar un agente, 3. Implementar un agente`

1. Si se le solicita conectarse a Microsoft Teams, seleccione **Allow**.

   ![Captura de pantalla de la tool de workflow usada al probar el agente.](../media/workflow-test-agent-tool.png)

1. En una pestaña nueva del explorador, vaya a `https://teams.cloud.microsoft/` e inicie sesión si se le solicita.

1. Vaya al equipo y al canal que seleccionó anteriormente en el workflow y compruebe que el resumen del análisis de tareas se haya publicado en el canal de Teams.

   ![Captura de pantalla del mensaje en Teams.](../media/workflow-test-agent-teams.png)

## Ejercicio 3: Crear una tool de workflow que analice un archivo de Excel en un topic

En este ejercicio, usará Copilot para crear un topic a partir de una descripción, creará una tool de workflow que analice las tareas de un archivo de Excel y llamará a la tool desde un topic.

### Tarea 3.1: Crear un archivo de Excel

> [!NOTE]
> Si tiene problemas para crear esta hoja de cálculo, puede descargar una copia desde este enlace: [Descargar el archivo](../../Allfiles/Operations%20tasks.xlsx).

1. En Copilot Studio, seleccione el icono **App launcher** en la esquina superior izquierda y, después, **OneDrive**.

   ![Captura de pantalla de App Launcher.](../media/copilot-studio-app-launcher.png)

1. Si se le solicita, omita los mensajes de bienvenida.

1. Seleccione **+ Create or upload**.

1. Seleccione **Excel workbook**.

   ![Captura de pantalla de la creación de un archivo en OneDrive.](../media/onedrive-create.png)

1. En la esquina superior izquierda del **Excel workbook**, cambie el nombre del archivo seleccionando **Book** y escribiendo `Operations tasks`.

   ![Captura de pantalla del cambio de nombre de un archivo en OneDrive.](../media/onedrive-rename.png)

1. Cree las siguientes columnas en la primera fila:

   - `Reference`
   - `Title`
   - `Description`
   - `Requested by`
   - `Priority`
   - `Status`

1. En la segunda fila, escriba los datos de la primera tarea:

   - `OPS-001`
   - `Actualización de parches del servidor`
   - `Aplicar los parches de seguridad mensuales a los servidores de producción`
   - `IT Operations`
   - `High`
   - `Open`

1. En la tercera fila, escriba los datos de la segunda tarea:

   - `OPS-002`
   - `Validación de copias de seguridad`
   - `Comprobar que las copias de seguridad nocturnas finalizaron correctamente`
   - `Infrastructure Team`
   - `Medium`
   - `In Progress`

1. En la cuarta fila, escriba los datos de la tercera tarea:

   - `OPS-003`
   - `Revisión de acceso`
   - `Revisar y eliminar las cuentas de usuario inactivas`
   - `Security Team`
   - `High`
   - `Open`

1. En la quinta fila, escriba los datos de la cuarta tarea:

   - `OPS-004`
   - `Informe de incidente`
   - `Documentar la causa raíz de la reciente interrupción del servicio`
   - `Service Desk`
   - `Medium`
   - `Completed`

   ![Captura de pantalla de las tareas en un archivo de OneDrive.](../media/onedrive-tasks.png)

1. Seleccione las filas y columnas que contienen datos (A1:F5); en la barra de herramientas, seleccione la pestaña **Insert** y, después, **Table**; active la casilla **My table has headers** y seleccione **OK**.

1. Seleccione la pestaña **Table Design** y, en la esquina superior izquierda, cambie el nombre de la tabla de *Table1* a **`Tasks`**.

   ![Captura de pantalla de las tareas como tabla en un archivo de OneDrive.](../media/onedrive-tasks-table.png)

1. Cierre la pestaña del explorador que contiene el libro de Excel.

1. En OneDrive, seleccione **My files** y compruebe que el libro de Excel Operations tasks aparezca en la lista.

1. Cierre la pestaña de OneDrive del explorador.

### Tarea 3.2: Crear el workflow Analyze Excel tasks

1. En Copilot Studio, seleccione **Tools** en el panel de navegación izquierdo.

1. Seleccione **+ Add a tool**. En algunas experiencias, esta opción aparece como **+ New tool**.

1. En el cuadro de diálogo **Add tool**, seleccione el mosaico **Agent flow**.

1. Compruebe que el activador **When an agent calls the flow** y la acción **Respond to the agent** se hayan agregado al workflow.

1. Seleccione el paso del activador **When an agent calls the flow** y, después, **+ Add an input**.

1. Seleccione **Text**.

1. Escriba `Priority` en *Input* y `Prioridad de las tareas` en *Please enter your input*.

1. Seleccione **Save draft** cerca de la esquina superior derecha de la página.

1. Seleccione la pestaña **Overview**.

1. En la sección **Details**, seleccione **Edit**.

1. En el panel **Details**, cambie **Flow name** a `Get Task List`.

1. En **Description**, escriba `Recupera una lista de tareas con una prioridad coincidente`.

1. Seleccione **Save**.

1. Seleccione la pestaña **Designer**.

1. Seleccione el icono **+** situado entre los dos pasos del workflow para insertar una acción nueva.

1. Escriba `Excel` en el campo **Search** y seleccione **See more** para el conector **Excel Online (Business)**.

1. Seleccione la acción **List rows present in a table**.

1. Seleccione **Sign in** para crear una conexión.

1. En el cuadro de diálogo **Sign into your account**, seleccione la cuenta que usa para este entorno de laboratorio (por ejemplo, **MOD Administrator**). Si se le solicita, active la casilla **I have verified this request and trust the source** y seleccione **Allow access**.

1. En **Location**, seleccione **OneDrive for Business**.

1. En **Document library**, seleccione **OneDrive**.

1. En **File**, busque y seleccione el libro **Operations tasks**.

1. En **Table**, seleccione **Tasks**.

   ![Captura de pantalla de la acción de Excel en el workflow.](../media/onedrive-action.png)

1. Seleccione **Show all**.

1. En **Filter query**, escriba `Priority eq ''`.

1. Coloque el cursor entre las dos comillas simples y use **Dynamic content** para insertar el parámetro de entrada **Priority**.

   ![Captura de pantalla del filtro de Excel en el workflow.](../media/onedrive-action-filter.png)

1. Seleccione el nodo **Respond to the agent** en el lienzo de creación y, después, **+ Add an output**.

1. Seleccione **Text**.

1. En *Enter a name*, escriba `Task list`.

1. En *Enter a value to respond with*, seleccione el campo y, después, la opción **Expression** (**fx**). Escriba la siguiente expresión para convertir las filas devueltas en texto que coincida con el tipo de salida **Text** y seleccione **Add**:

   `string(outputs('List_rows_present_in_a_table')?['body/value'])`

1. Seleccione **Save draft** cerca de la esquina superior derecha de la página.

1. Seleccione **Publish** cerca de la esquina superior derecha de la página.

1. Seleccione **Tools** en el panel de navegación izquierdo para comprobar que el estado del workflow sea **Ready**.

### Tarea 3.3: Agregar un topic al agente

1. Seleccione **Agents** en el panel de navegación izquierdo.

1. Abra el agente **Task Analysis**.

1. Seleccione la pestaña **Topics**.

1. Seleccione **+ Add a topic** y, después, **Add from description with Copilot**. Aparecerá una ventana de diálogo nueva.

1. En el cuadro de texto **Name your topic**, escriba **`Priority Tasks`**.

1. En el cuadro de texto **Create a topic to...**, escriba `Pedir al usuario que elija una prioridad de una lista que contenga High, Medium y Low`.

1. Seleccione **Create**.

   ![Captura de pantalla del topic con un nodo de pregunta.](../media/topic-question-node.png)

1. Seleccione la variable **Priority** en la parte inferior del nodo de pregunta para abrir **Variables properties**.

1. En **Usage**, seleccione **Global (any topic can access)**.

   ![Captura de pantalla de la variable global de un nodo de pregunta.](../media/variable-global.png)

1. Seleccione **Save**.

### Tarea 3.4: Agregar el workflow como tool

1. Seleccione **Agents** en el panel de navegación izquierdo.

1. Abra el agente **Task Analysis**.

1. Seleccione la pestaña **Tools**.

1. Seleccione **+ Add a tool**.

1. En el cuadro de diálogo **Add tool**, seleccione el filtro **Flow**.

1. Seleccione el workflow **Get Task List**.

1. Seleccione **Add and configure**.

1. En la sección **Details**, en **Description**, escriba `Recupera una lista de tareas para una prioridad especificada`.

1. Expanda **Additional details** y seleccione o escriba lo siguiente:

   - **When this tool may be used**: Only when referenced by topics or agents
   - **Ask the end user before running**: No
   - **Credentials to use**: End user credentials
   - **Description**: *`Inicia sesión para recuperar tareas`*

1. En la sección **Inputs**, en **Fill using**, seleccione **Custom value** y elija la variable global **Priority**.

   ![Captura de pantalla de las entradas del workflow como tool.](../media/workflow-tool-inputs.png)

1. Seleccione los puntos suspensivos (**...**) situados junto al valor **Global.Priority**, seleccione **Formula** (**fx**), escriba `Text(Global.Priority)` y, después, seleccione **Insert**. La pregunta **Priority** almacena un valor de opción y el workflow requiere texto, por lo que esta fórmula convierte el valor y evita un error de incompatibilidad de tipos.

1. En la sección **Completion**, en **After running**, seleccione **Write the response with generative AI**.

1. Seleccione **Save**.

### Tarea 3.5: Agregar la tool de workflow al topic

1. Seleccione la pestaña **Topics**.

1. Seleccione el topic **Priority Tasks**.

1. Debajo del nodo **Question**, seleccione el icono **+**, seleccione **Add a tool**, seleccione la pestaña **Tool** y, después, la tool **Get Task List**.

   ![Captura de pantalla de la adición de una tool de workflow a un topic.](../media/topic-add-tool.png)

1. Seleccione **Save**.

### Tarea 3.6: Actualizar las instrucciones del agente con el topic

1. Seleccione la pestaña **Overview**.

1. En la sección **Instructions**, seleccione **Edit**.

1. En la sección *# Aptitudes*, agregue una línea nueva, escriba `- Usa el `, escriba `/`, seleccione el topic **Priority Tasks** y, después, escriba ` para obtener la lista de tareas.`.

1. En la sección *# Instrucciones paso a paso*, debajo de **1. Analizar tareas**, agregue una línea nueva, escriba `- Usa el `, escriba `/`, seleccione el topic **Priority Tasks** y, después, escriba ` para obtener la lista de tareas.`.

1. Seleccione **Save**.

### Tarea 3.7: Probar las tools de workflow

1. Seleccione el icono **Test** en la esquina superior derecha de la página para abrir el panel de pruebas.

1. En el panel **Test**, seleccione los puntos suspensivos (**...**) situados junto al icono de variables **{x}**, cambie **Show activity map when testing** a **Off** y **Track between topics** a **On**.

1. En la parte superior del panel **Test**, seleccione el icono **Start new test session** **+**.

1. Cuando aparezca el mensaje **Conversation Start**, el agente iniciará una conversación. Como respuesta, intente activar el topic que creó:

   `Analiza la lista de tareas`

1. Se mostrará el topic **Priority Tasks**.

   > [!NOTE]
   > Si el agente responde sin abrir el topic **Priority Tasks**, compruebe en la pestaña **Overview** que las instrucciones del agente hagan referencia al topic **Priority Tasks** y a la tool **Send Summary to Teams** como referencias insertadas y, después, inicie una sesión de prueba nueva.

1. Seleccione **Medium**.

1. Si se le solicita conectarse a **Excel Online (Business)**, seleccione **Allow**.

1. El panel **test** debe contener dos tareas.

   ![Captura de pantalla de la tool de workflow usada al probar el agente.](../media/workflow-test-topic-tool.png)

1. En una pestaña nueva del explorador, vaya a `https://teams.cloud.microsoft/` e inicie sesión si se le solicita.

1. Vaya al equipo y al canal que seleccionó anteriormente y revise las dos tareas publicadas en el canal.

   ![Captura de pantalla del mensaje en Teams.](../media/workflow-test-topic-teams.png)

## Resumen

En este laboratorio, creó tools de workflow a las que el agente llama mediante IA generativa y desde un topic.
