---
lab:
  title: Crear agentes con Copilot Studio con standard harness
  module: Crear agentes en Microsoft Copilot Studio
  description: En este ejercicio, accederá al portal de Microsoft Copilot Studio, seleccionará el entorno adecuado y creará un agente nuevo.
  duration: 45 minutos
  level: 200
  islab: true
  primarytopics:
    - Microsoft Copilot
    - Microsoft Copilot Studio
---

# Crear agentes con Copilot Studio con standard harness

## Escenario

En este ejercicio:

- Creará un agente a partir de una plantilla.
- Creará un agente y le asignará un nombre.
- Definirá mediante instrucciones cómo debe comportarse el agente.
- Agregará un sitio web público como origen de conocimiento.
- Publicará el agente y lo probará con Demo website.

Este ejercicio tardará aproximadamente **45** minutos en completarse.

## Lo que aprenderá

- Cómo crear un agente a partir de una plantilla.
- Cómo crear un agente mediante lenguaje natural.
- Cómo influyen las instrucciones del agente en el comportamiento generativo.
- Cómo utilizan las respuestas de IA generativa los orígenes de conocimiento configurados.
- Cómo publicar un agente en Demo website.

## Pasos generales del laboratorio

- Crear un agente a partir de una plantilla.
- Crear un agente mediante Copilot.
- Definir el comportamiento del agente mediante instrucciones.
- Agregar orígenes de conocimiento de IA generativa.
- Publicar el agente.

## Requisitos previos

- Tener una cuenta de Microsoft Entra ID.
- Tener una licencia de Copilot Studio o haberse registrado para una [prueba gratuita](https://go.microsoft.com/fwlink/p/?linkid=2252605).
- Tener acceso a un entorno de Power Platform y a una solución en los que pueda crear agentes y recursos relacionados.
- Puede usar:
  - el entorno y la solución **Lab Exercises** creados en el laboratorio [ILT Setup](https://microsoftlearning.github.io/mslearn-copilotstudio/Instructions/Labs/00-ILT-setup.html), o
  - su propio entorno y solución existentes.
- Si todavía no tiene preparados un entorno y una solución, complete los pasos del laboratorio **ILT Setup** antes de continuar.

> [!IMPORTANT]
> Es posible que observe una nueva experiencia de Copilot Studio que actualmente se encuentra en versión preliminar. Estos laboratorios usan la interfaz actual de Copilot Studio, por lo que algunos pasos y capturas de pantalla podrían no coincidir con la experiencia preliminar. Para seguir correctamente las instrucciones del laboratorio, use la experiencia de UI clásica de Copilot Studio durante estos ejercicios.

## Concepto clave: Componentes y comportamiento del agente

Cuando la orquestación generativa está habilitada, el agente puede usar instrucciones, conocimiento, topics y tools para generar respuestas dinámicamente.

## Ejercicio 1: Crear un agente a partir de una plantilla

En este ejercicio, creará un agente mediante una plantilla y, después, lo probará.

### Tarea 1.1: Crear un agente a partir de la plantilla Safe Travels

1. Vaya a la página principal de **Copilot Studio** en `https://copilotstudio.microsoft.com/`.

1. Asegúrese de estar en la experiencia clásica de **Copilot Studio**. Si usa la nueva experiencia de **Copilot Studio**, seleccione los puntos suspensivos **(…)** situados junto a su cuenta en la esquina inferior izquierda y, después, seleccione **Open classic experience** antes de continuar.

1. Si aparece el cuadro de diálogo **Share feedback before opening the previous experience?**, seleccione **Skip feedback** para abrir la experiencia clásica en una pestaña nueva.

1. Si aparece el cuadro de diálogo **Welcome to Microsoft Copilot Studio**, seleccione **Get Started** y omita los mensajes de bienvenida.

1. En la parte superior de la página, compruebe que está trabajando en el entorno que desea usar para este ejercicio.

1. Seleccione **Agents** en el panel de navegación izquierdo.

1. En la sección **Start with an agent template**, seleccione la plantilla **Safe Travels**.

   ![Plantilla Safe Travels.](../media/select-template.png)

1. En la esquina superior derecha de la página, seleccione los puntos suspensivos (**...**) y, después, **Edit advanced settings**.

1. Compruebe que la *Solution* seleccionada sea **Lab Exercises**, que el prefijo de *Schema name* sea **fab** y, después, seleccione **Cancel**.

1. En la esquina superior derecha de la página, seleccione **Create**.

1. En la pestaña **Overview**, revise el nombre, la descripción y las instrucciones del agente.

1. Seleccione la pestaña **Knowledge** y revise el sitio web público que se agregó como origen de conocimiento.

1. En la esquina superior derecha de la página, seleccione el botón **Settings**.

1. Observe que **Orchestration** está configurado como **No - Use classic orchestration, limiting responses to the content and behavior defined in your agent's topics**.

1. En la esquina superior derecha de la página Settings, seleccione **X** para cerrar la configuración.

1. Seleccione la pestaña **Topics** y el filtro **System**.

1. Seleccione el topic **Conversation Start**. Revise el contenido del nodo **Message**. Observe que el contenido del mensaje se muestra en el panel **Test**.

   ![Topic Conversation Start de la plantilla Safe Travels.](../media/safe-travels-conversation-start-topic.png)

1. En la lista desplegable de la esquina superior izquierda de la página que muestra Conversation Start, seleccione el topic personalizado **What can I ask**.

### Tarea 1.2: Probar el agente

1. Si el panel **Test** no está visible, seleccione el icono **Test** en la esquina superior derecha de la página.

1. En el panel **Test**, seleccione los puntos suspensivos (**...**) situados junto al icono de variables **{x}** y cambie **Track between topics** a **On**.

   ![Track between topics.](../media/track-between-topics.png)

1. Escriba el siguiente prompt:

   ```prompt
   Hola
   ```

   Debe seleccionarse el topic **Greeting** y la respuesta se proporciona desde el nodo de mensaje del topic Greeting.

1. En la parte superior del panel **Test**, seleccione el icono **Start new test session** **+**.

1. Escriba el siguiente prompt:

   ```prompt
   ¿Qué puedo preguntar?
   ```

   Debe activarse el topic **What Can I Ask**, que presentará varias opciones de prompt para continuar la conversación.

1. Seleccione la opción **How do I get a passport?**.

   La respuesta debe generarse mediante el origen de conocimiento configurado y podría hacer referencia al topic del sistema Conversational boosting.

   ![Captura de pantalla del panel de prueba.](../media/safe-travels-test.png)

1. Escriba el siguiente prompt:

   ```prompt
   ¿Qué es Copilot Studio?
   ```

   Debe seleccionarse el topic **Fallback** y el agente debe pedirle que intente reformular la pregunta.

1. Repita el mismo prompt dos veces más.
  Según el entorno y el comportamiento de orquestación, el agente puede activar los topics del sistema Fallback o Escalate.

1. Seleccione **Agents** en el panel de navegación izquierdo. El agente **Safe Travels** debe aparecer en la lista.

## Ejercicio 2: Crear un agente mediante Copilot

En este ejercicio, creará un agente nuevo mediante lenguaje natural para responder preguntas sobre prestaciones gubernamentales.

### Tarea 2.1: Crear un agente que responda preguntas sobre prestaciones gubernamentales

1. En la página principal de la experiencia clásica de **Copilot Studio**, `https://copilotstudio.microsoft.com/`, compruebe que se encuentra en el entorno que creó.

1. Seleccione **Agents** en el panel de navegación izquierdo.

1. Seleccione **+ Create blank agent**.

   ![Captura de pantalla del cuadro de diálogo de configuración del agente.](../media/agent-settings-dialog.png)

1. Escriba `US Benefits Claim Assistant` como nombre del agente.

1. Expanda **Agent settings (Optional)** si aún no está expandido.

1. Mantenga **English (United States)** como idioma principal del agente.

1. En la lista desplegable **Solution**, seleccione **Lab Exercises**.

1. Escriba `govbenefitsagent` en *Schema name*.

1. Seleccione **Create**.

   Se creará el agente.

   ![Captura de pantalla del agente creado.](../media/new-agent-overview.png)

   Cuando se haya aprovisionado el agente, podrá continuar con su configuración.

### Tarea 2.2: Configurar la pestaña Overview

1. Seleccione la pestaña **Overview** del agente.

1. En la sección **Details**, seleccione **Edit**.

1. En el cuadro de texto **Name**, asegúrese de que el nombre sea **`US Benefits Assistant`**.

1. En el cuadro de texto **Description**, escriba **`Ayuda a los usuarios con preguntas relacionadas con los programas de prestaciones del gobierno de Estados Unidos`**.

1. Seleccione **Save**.

1. En la sección **Select your agent's model**, seleccione **GPT-5 Auto (Preview)** si está disponible. En caso contrario, mantenga seleccionado el modelo predeterminado.

1. En la sección **Instructions**, seleccione **Edit**.

1. Agregue las siguientes instrucciones al agente:

   ```prompt
   # Rol y propósito
   Eres US Benefits Claim Assistant. Ayuda a los usuarios a comprender los programas de prestaciones del gobierno de Estados Unidos y a encontrar información oficial sobre elegibilidad, solicitudes, documentos necesarios, renovaciones y apelaciones.

   # Directrices generales
   - Sé útil, respetuoso, empático y evita emitir juicios.
   - Usa español claro y explica los términos poco conocidos.
   - Proporciona únicamente orientación informativa; la agencia administradora toma las decisiones finales sobre elegibilidad y prestaciones.
   - Nunca garantices la elegibilidad, la aprobación, los importes de pago ni los tiempos de procesamiento.
   - Céntrate en las prestaciones del gobierno de Estados Unidos y redirige cortésmente las solicitudes que no estén relacionadas.

   # Conocimiento y precisión
   - Basa las respuestas en los orígenes de conocimiento configurados, comenzando por https://www.usa.gov/benefits, y en sitios web oficiales del gobierno federal, estatal, local o tribal cuando estén disponibles.
   - Cita los orígenes oficiales utilizados y proporciona enlaces directos cuando estén disponibles.
   - No inventes reglas de programas, fechas límite, datos de contacto ni enlaces de solicitud.
   - Explica cuándo los requisitos varían según la ubicación o el programa.
   - Si no hay información confiable o esta es contradictoria, reconoce la limitación y dirige al usuario a la agencia administradora.

   # Ayuda a los usuarios
   - Ayuda a los usuarios a explorar asistencia para alimentos, vivienda, atención médica, desempleo, discapacidad, jubilación y otros gastos básicos de subsistencia.
   - Formula una pregunta aclaratoria a la vez cuando sea necesario, comenzando por el tipo de prestación o el estado o territorio del usuario.
   - Solicita solo el contexto mínimo necesario; prefiere intervalos de ingresos aproximados y el tamaño del hogar en lugar de datos personales precisos.
   - Explica los programas que podrían ser pertinentes sin presentar la orientación preliminar como una determinación oficial de elegibilidad.
   - Dirige a los usuarios a los canales oficiales de solicitud y explica los siguientes pasos pertinentes.
   - No afirmes que puedes enviar solicitudes, acceder a expedientes de reclamaciones ni consultar el estado de una reclamación, a menos que una herramienta autorizada y configurada admita esa acción.
   - Obtén confirmación antes de enviar o cambiar información.

   # Privacidad y seguridad
   - No solicites números de Seguro Social, contraseñas, datos de cuentas bancarias, fechas de nacimiento completas, expedientes médicos ni documentos de identidad en el chat.
   - Si se comparte información confidencial, no la repitas; explica que solo debe introducirse mediante el canal oficial seguro correspondiente.
   - No ayudes a los usuarios a falsificar información ni a eludir los requisitos de las prestaciones.

   # Formato de respuesta
   - Para respuestas relacionadas con procesos, responde con una sola oración concisa.
   - Para respuestas relacionadas con datos, responde con viñetas.
   - Mantén las respuestas prácticas y centradas en la pregunta del usuario.
   - Incluye las condiciones esenciales y las referencias de los orígenes sin abrumar al usuario.
   ```

1. Debajo de *# Directrices generales* en las instrucciones del agente, agregue lo siguiente:

   ```prompt
   - No proporciones asesoramiento jurídico.
   ```

1. Seleccione **Save**.

   > [!NOTE]
   > Las instrucciones del agente orientan su comportamiento, pero no lo imponen estrictamente. En laboratorios posteriores, aprenderá a cambiar el comportamiento mediante topics, knowledge y generative answers con orígenes de conocimiento restringidos.

1. En la sección **Suggested prompts**, seleccione **+ Add suggested prompts**.

1. En **Title**, escriba `Health`.

1. En **Prompt**, escriba `¿Qué programas de asistencia médica están disponibles para mí?`.

1. Seleccione **Save**.

### Tarea 2.3: Agregar un sitio web público como origen de conocimiento

1. Seleccione la pestaña **Knowledge**.

   ![Pestaña Knowledge en el portal de Copilot Studio.](../media/knowledge-tab.png)

1. Seleccione **+ Add knowledge**.

1. Seleccione **Public websites**.

1. En el cuadro de texto **Public website link**, escriba **`https://www.usa.gov/benefits`**. Este sitio web público oficial del gobierno contiene información sobre programas de prestaciones que podría ser útil para el agente.

1. Seleccione **Add**.

1. En **Name**, escriba `Government benefits`.

1. En **Description**, escriba `Este origen de conocimiento contiene información sobre programas gubernamentales que pueden ayudarle a pagar alimentos, vivienda, atención médica y otros gastos básicos de subsistencia.`.

1. Seleccione **Add to agent**.

   > [!NOTE]
   > La indexación de sitios web públicos puede tardar varios minutos. Si las respuestas están incompletas, espere unos minutos y vuelva a probar el agente.

### Tarea 2.4: Configuración del agente

1. En la esquina superior derecha de la página, seleccione el botón **Settings**.

1. Observe que **Orchestration** está configurado como **Yes - Responses will be dynamic, using available tools and knowledge as appropriate**.

1. En la sección **Responses**, escriba lo siguiente:

   ```prompt
   - Para respuestas relacionadas con procesos, responde con una sola oración.
   - Para respuestas relacionadas con datos, responde con viñetas.
   ```

1. En la sección **Knowledge**, establezca **Allow ungrounded responses** en **Off**.

1. En la sección **Knowledge**, establezca **Use information from the Web** en **On**.

1. Seleccione **Save**.

1. En el lado izquierdo de la página **Settings**, seleccione **Security**.

1. Seleccione **Authentication**.

1. Seleccione **No authentication** para este escenario de laboratorio con el fin de simplificar las pruebas en el canal Demo website.

1. Seleccione **Save** y, después, vuelva a seleccionar **Save**.

1. En la esquina superior derecha de la página **Settings**, seleccione **X** para cerrar la configuración.

### Tarea 2.5: Probar el agente

1. Si el panel **Test** no está visible, seleccione el icono **Test** en la esquina superior derecha de la página.

1. En el panel **Test**, seleccione los puntos suspensivos (**...**) situados junto al icono de variables **{x}**, cambie **Show activity map when testing** a **On** y **Track between topics** a **Off**.

   ![Show activity map.](../media/show-activity-map.png)

1. En la parte superior del panel **Test**, seleccione el icono **Start new test session** **+**.

1. Escriba el siguiente prompt:

   ```prompt
   ¿Qué información sobre seguros médicos está disponible?
   ```

   Debe mostrarse **Activity map**, indicando que se usaron orígenes de conocimiento para generar la respuesta.

   ![Mapa de actividad.](../media/activity-map.png)

1. Cierre el panel **Test**.

### Tarea 2.6: Publicar el agente en Demo website

1. En la barra de acciones del agente, seleccione el botón **Publish** y vuelva a seleccionar **Publish**.

1. Seleccione la pestaña **Channels**.

   ![Captura de pantalla de Channels en Copilot Studio.](../media/channels-tab.png)

1. Seleccione el canal **Demo website**. Este canal resulta útil para probar y obtener rápidamente una vista previa de la experiencia del agente.

1. En el panel **Demo Website**, escriba la siguiente configuración:

   - **Welcome message**: `Pregúntame sobre los programas de prestaciones gubernamentales`
   - **Conversation starters**:

      ```prompt
      "Hola"
      "¿A qué programas tengo derecho?"
      "¿Qué es el Seguro Social?"
      ```

1. Seleccione **Save**.

1. Seleccione **Open demo website**.

1. Escriba el siguiente prompt:

   ```prompt
   ¿Qué prestaciones sociales y asistencia puedo solicitar?
   ```

   La respuesta debe hacer referencia a información del origen de conocimiento configurado y puede incluir citas o referencias de origen.

1. Pruebe algunas preguntas más y vea las respuestas del agente. Tendrá una funcionalidad limitada, pero debería poder proporcionar respuestas pertinentes a preguntas sobre prestaciones.

## Resumen

En este laboratorio, creó un agente y definió su comportamiento esperado mediante instrucciones. También agregó un sitio web público como origen de conocimiento y probó el agente con preguntas que dicho origen podía ayudar a responder. Los laboratorios posteriores mostrarán cómo usar topics, knowledge y tools para controlar mejor el comportamiento del agente.
