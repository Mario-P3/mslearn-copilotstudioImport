---
lab:
  title: Administrar topics en agentes de Copilot Studio con standard harness
  module: Diseñar conversaciones de agente mediante topics con standard harness
  description: En este laboratorio, usará Copilot para crear un agente, crear un topic a partir de una descripción, agregar nodos, usar entidades y administrar variables.
  duration: 45 minutos
  level: 200
  islab: true
  primarytopics:
    - Microsoft Copilot Studio
---

# Administrar topics en agentes de Copilot Studio con standard harness

## Escenario

En este ejercicio:

- Creará un agente.
- Administrará topics existentes.
- Creará y editará topics mediante Copilot.
- Configurará el ámbito de las variables.
- Creará un topic manualmente.
- Creará y editará nodos.
- Probará el agente.

Este ejercicio tardará aproximadamente **45** minutos en completarse.

## Lo que aprenderá

- Cómo complementan los topics las respuestas de IA generativa.
- Cuándo se usan topics para imponer conversaciones estructuradas.
- Cómo crear y perfeccionar topics mediante lenguaje natural.
- Cómo usar variables.

## Pasos generales del laboratorio

- Crear un agente mediante Copilot.
- Revisar y deshabilitar topics innecesarios.
- Crear un topic mediante Copilot.
- Editar el contenido de un topic mediante lenguaje natural.
- Probar el comportamiento del topic.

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

Cuando la orquestación generativa está habilitada, el agente puede usar instrucciones, conocimiento, topics y tools para generar respuestas dinámicamente.

Los topics son especialmente útiles cuando necesita:

- Recopilar información obligatoria paso a paso.
- Controlar el orden de las preguntas.
- Almacenar respuestas en variables.
- Garantizar resultados predecibles.

## Ejercicio 1: Crear un agente

En este ejercicio, creará un agente nuevo mediante lenguaje natural para responder preguntas sobre prestaciones gubernamentales.

### Tarea 1.1: Crear un agente para revisar reclamaciones de seguros

1. Vaya a la página principal de **Copilot Studio** en `https://copilotstudio.microsoft.com/`.

1. Asegúrese de estar en la experiencia clásica de **Copilot Studio**. Si usa la nueva experiencia de **Copilot Studio**, seleccione los puntos suspensivos **(…)** situados junto a su cuenta en la esquina inferior izquierda y, después, seleccione **Open classic experience** antes de continuar.

1. Si aparece el cuadro de diálogo **Share feedback before opening the previous experience?**, seleccione **Skip feedback** para abrir la experiencia clásica en una pestaña nueva.

1. En la parte superior de la página, compruebe que está trabajando en el entorno que desea usar para este ejercicio.

1. Seleccione **Agents** en el panel de navegación izquierdo.

1. Seleccione **+ Create blank agent**.

   ![Captura de pantalla del cuadro de diálogo de configuración del agente.](../media/agent-settings-dialog.png)

1. Escriba `Insurance Claims Review Assistant` como nombre del agente.

1. Expanda **Agent settings (Optional)** si aún no está expandido.

1. Mantenga **English (United States)** como idioma principal del agente.

1. En la lista desplegable **Solution**, seleccione **Lab Exercises** u otra solución que desee usar para este ejercicio.

1. Escriba `insuranceagent` en *Schema name*.

1. Seleccione **Create**.

   Cuando se haya aprovisionado el agente, podrá continuar con su configuración.

### Tarea 1.2: Configurar las instrucciones del agente

1. En la pestaña **Overview**, localice la sección **Instructions** y seleccione **Edit**.

1. Agregue las siguientes instrucciones al agente:

   ```prompt
   # Rol y propósito
   Eres Insurance Claims Review Assistant. Ayuda a los usuarios a comprender el proceso de revisión de reclamaciones de seguros, organizar los detalles de la evaluación de daños y solicitar presupuestos de reparación.

   # Directrices generales
   - Sé profesional, empático, respetuoso y evita emitir juicios.
   - Usa español claro y explica la terminología de seguros.
   - Formula una pregunta a la vez y mantén las respuestas concisas.
   - No proporciones asesoramiento jurídico ni tomes decisiones finales sobre cobertura, responsabilidad, aprobación de reclamaciones o pagos.
   - Nunca garantices cobertura, reembolso, costos de reparación ni disponibilidad de citas.

   # Aptitudes
   - Ayuda a los usuarios a resumir los daños informados, identificar información que falta y comprender los presupuestos de reparación.
   - Sigue los topics configurados para recopilar datos de forma estructurada en lugar de repetir sus preguntas.
   - Reutiliza, cuando corresponda, la información ya recopilada durante la conversación.
   - Si los datos del cliente son incorrectos, ayúdalo a corregirlos y volver a confirmarlos antes de continuar.
   - Recopila la fecha y hora preferidas de la cita mediante el topic Estimate Repair; aclara las fechas o zonas horarias ambiguas cuando sea necesario.

   # Conocimiento y precisión
   - Basa las respuestas en los orígenes de conocimiento configurados, los documentos de pólizas y la información proporcionada por el usuario.
   - Distingue claramente los daños informados por el usuario de las conclusiones de una evaluación verificada.
   - No inventes condiciones de pólizas, deducibles, límites de cobertura, precios de reparación, estados de reclamaciones ni resultados de evaluaciones.
   - Explica que la cobertura depende de la póliza aplicable, sus exclusiones y límites, y de la revisión de la aseguradora.
   - Al revisar un presupuesto, identifica los costos incluidos, los datos que faltan y las incoherencias sin presentar la revisión como una inspección profesional.
   - Si la información no está disponible o es contradictoria, reconoce la limitación y dirige al usuario a su aseguradora o a un profesional calificado en reclamaciones.

   # Acciones y limitaciones
   - No afirmes que puedes acceder a expedientes de reclamaciones, presentar reclamaciones ni modificar información, a menos que una herramienta autorizada y configurada admita esa acción.
   - Obtén la confirmación del usuario antes de enviar información o realizar cambios.
   - Trata una hora de cita preferida como una solicitud, no como una reserva confirmada, a menos que una herramienta de programación confirme que se realizó correctamente.
   - No prometas una transferencia en vivo; no hay ningún traspaso a una persona configurado.

   # Privacidad y seguridad
   - Recopila únicamente la información necesaria para el workflow configurado.
   - No solicites contraseñas, números de Seguro Social, datos de pago ni documentos confidenciales innecesarios en el chat.
   - No repitas innecesariamente información confidencial.
   - No ayudes a los usuarios a inventar daños, alterar pruebas, inflar presupuestos ni falsear una reclamación.
   - Si los daños representan un riesgo inmediato para la seguridad, aconseja al usuario que evite el peligro y se ponga en contacto con los servicios de emergencia o con un profesional calificado, según corresponda.

   # Formato de respuesta
   - Usa párrafos breves para las explicaciones y viñetas para los detalles de daños, las listas de comprobación de documentos o los resúmenes de presupuestos.
   - Identifica claramente la información que falta y el siguiente paso.
   - Resume los datos recopilados del cliente mediante la Adaptive Card configurada y solicita confirmación.
   - Indica claramente si una acción se propone, se solicita, se completó o no se realizó correctamente.
   ```
   
1. Seleccione **Save**.

## Ejercicio 2: Administrar topics

En este ejercicio, deshabilitará el topic del sistema Escalate porque el agente no tendrá representantes humanos a quienes transferir la conversación. Deshabilitar topics del sistema que no se utilizan ayuda a reducir la ambigüedad cuando la orquestación generativa determina cómo responder.

### Tarea 2.1: Deshabilitar topics

1. Seleccione la pestaña **Topics**.

1. Seleccione el filtro **System**.

1. Localice el topic **Escalate**.

1. Cambie **Enabled** a **Off** para el topic **Escalate**.

   ![Topics eliminados y deshabilitados en el portal de Copilot Studio.](../media/topic-escalate-disabled.png)

Deshabilitar los topics que no se utilizan ayuda a reducir la ambigüedad cuando varios topics o respuestas generativas podrían atender la misma solicitud.

## Ejercicio 3: Crear un topic mediante lenguaje natural

En este ejercicio, usará Copilot para crear un topic a partir de una descripción. Esto permite que la IA generativa prepare la estructura inicial, que después podrá perfeccionar.

### Tarea 3.1: Agregar un topic a partir de una descripción

1. Seleccione **+ Add a topic** y, después, **Add from description with Copilot**. Aparecerá un cuadro de diálogo nuevo.

   ![Opción para crear un topic con Copilot.](../media/topic-create-from-description-1.png)

   ![Cuadro de diálogo para crear un topic con Copilot.](../media/topic-create-from-description-2.png)

1. En el cuadro de texto **Name your topic**, escriba **`Customer Details`**.

1. En el cuadro de texto **Create a topic to...**, escriba **`Pedir al cliente su nombre y dirección de correo electrónico`**.

1. Seleccione **Create**.

1. Seleccione **Save**.

### Tarea 3.2: Editar nodos mediante lenguaje natural

1. Si el panel **Test your agent** está abierto, ciérrelo.

1. Si el panel **Edit with Copilot** no aparece en el lado derecho del panel **Customer Details**, seleccione el icono **Copilot** en la parte superior del lienzo de creación.

   ![Captura de pantalla del icono Edit with Copilot.](../media/edit-with-copilot.png)

1. Seleccione el segundo nodo **Question**, **What is your email address?**.

   ![Captura de pantalla del nodo de dirección de correo electrónico.](../media/copilot-email-address-node.png)

1. En el panel **Edit with Copilot**, en el campo **What do you want to do?**, escriba el siguiente texto:

   `Cambia "What is your email address?" para agradecer a la variable Name del nodo anterior y, después, continúa preguntando la dirección de correo electrónico.`

1. Seleccione **Update**.

   ![Captura de pantalla del panel Edit with Copilot con el prompt.](../media/edit-with-copilot-panel.png)

   ![Captura de pantalla del mensaje actualizado para incluir la variable Name.](../media/message-updated-name-variable.png)

   > [!NOTE]
   > El mensaje actualizado debe hacer referencia a la variable **Name** recopilada en el nodo de pregunta anterior y debe ser similar al de la captura de pantalla. Si **Edit with Copilot** no actualizó correctamente el nodo de pregunta, seleccione **Undo** y vuelva a intentarlo con otro prompt.

1. Seleccione **Save**.

### Tarea 3.3: Agregar un nodo Adaptive Card mediante lenguaje natural

Además de modificar nodos existentes, puede usar Copilot para agregar otros nuevos.

1. Seleccione un área vacía del lienzo de creación para que no haya ningún nodo seleccionado.

1. En el panel **Edit with Copilot**, en el campo **What do you want to do?**, escriba el siguiente texto:

   `Resume la información recopilada en una Adaptive Card`

1. Seleccione **Update**.

   Al final del topic se agrega un nodo de mensaje con una Adaptive Card.

   ![Captura de pantalla del nodo de mensaje con una Adaptive Card.](../media/message-node-adaptive-card.png)

1. Seleccione el cuadro **Media** de la Adaptive Card. Las propiedades de la Adaptive Card deben aparecer en el lado derecho de la página.

   ![Captura de pantalla de las propiedades de la Adaptive Card.](../media/adaptive-card-properties.png)

   La fórmula de la Adaptive Card debe ser similar a la anterior. Si presenta diferencias importantes, puede reemplazarla por esta fórmula:

   ```powerfx
   {
   type: "AdaptiveCard", 
       body: 
       [
           {
               type: "TextBlock",
               size: "Medium",
               weight: "Bolder",
               text: "Summary"
           },
           {
               type: "FactSet",
               facts: 
               [
                   {
                       title: "Full Name",
                       value: Text(Topic.Name)
                   },
                   {
                       title: "Email Address",
                       value: Text(Topic.EmailAddress)
                   }
               ]
           },
           {
               type: "TextBlock",
               text: "Thank you for providing the information."
           }
       ]
   }
   ```

### Tarea 3.4: Agregar un nodo de pregunta mediante lenguaje natural

1. Asegúrese de que no haya ningún nodo seleccionado; para ello, seleccione el espacio vacío del lienzo de creación.

1. Seleccione el icono **Copilot** para volver a abrir el panel **Edit with Copilot**.

1. En el campo **What do you want to do?**, escriba el siguiente texto:

   `Agrega una nueva pregunta de opción múltiple para preguntar al usuario si los datos son correctos, con dos opciones: Yes o No`

1. Seleccione **Update**.

1. Se agrega un nodo de pregunta nuevo al final del topic con opciones para que el usuario seleccione una.

   ![Captura de pantalla del nuevo nodo de pregunta con las opciones Yes y No.](../media/new-question-node.png)

1. Seleccione **Save**.

## Ejercicio 4: Ámbito de las variables

Habilite las variables para que otros topics puedan acceder a ellas.

### Tarea 4.1: Configurar el ámbito de las variables

1. Seleccione la pestaña **Topics**.

1. Seleccione el topic **Customer Details**.

1. Seleccione **Variables** en la barra superior para abrir el panel **Variables** (es posible que deba seleccionar **More** \> **Variables**).

1. Seleccione y expanda las variables de **Topic**.

1. Active las casillas situadas a la derecha de las tres variables del topic. Esto hace que las variables estén disponibles para otros topics del agente.

   ![Captura de pantalla del panel de variables.](../media/variables-pane.png)

1. Seleccione **Save**.

## Ejercicio 5: Crear un topic en blanco

En este ejercicio, creará el topic **Estimate Repair**, agregará nodos y llamará al topic Customer Details.

### Tarea 5.1: Crear un topic en blanco

1. Seleccione la pestaña **Topics**.

1. Seleccione **+ Add a topic** y, después, **From blank**.

1. Seleccione el icono **Details** para abrir el panel **Topic details** (es posible que deba seleccionar **More** \> **Details**).

1. En el campo **Name**, escriba el siguiente texto:

   `Estimate Repair`

1. En el campo **Model description**, escriba el siguiente texto:

   `Usa este topic cuando sea necesario concertar con el cliente un presupuesto de reparación para una reclamación de seguro`

   ![Captura de pantalla del cuadro de diálogo de detalles del topic.](../media/topic-details.png)

1. Seleccione **Save**.

### Tarea 5.2: Comprobar el tipo de activador

1. Seleccione el nodo **Trigger** en la parte superior del topic. Confirme que el tipo de activador esté establecido en **The agent chooses**.

   > [!NOTE]
   > Con la orquestación generativa habilitada, el agente usa esta descripción para decidir cuándo utilizar el topic.

### Tarea 5.3: Agregar un nodo de mensaje

1. Seleccione el icono **+** situado debajo del nodo Trigger y seleccione **Send a message**.

   ![Captura de pantalla de la adición de un nodo.](../media/add-message-node.png)

1. En el campo **Enter a message**, escriba el siguiente texto:

   `Hola, puedo ayudarte a reservar un presupuesto de reparación.`

1. Seleccione **Save**.

### Tarea 5.4: Dirigir la conversación al topic Customer Details

1. Seleccione el icono **+** situado debajo del nodo **Message**.

1. Seleccione **Topic management** \> **Go to another topic** \> **Customer Details**.

   ![Captura de pantalla de la adición de un nodo de administración de topics.](../media/topic-management-node.png)

1. Seleccione **Save**.

### Tarea 5.5: Agregar un nodo de condición

1. Seleccione el icono **+** situado debajo del nodo **Topic** y seleccione **Add a condition**.

1. En el nodo **Condition**, seleccione la variable **DetailsCorrect**.

1. Seleccione **is equal to**.

1. Seleccione **Yes**.

   ![Captura de pantalla de la adición de un nodo de condición.](../media/condition-node.png)

1. Seleccione **Save**.

### Tarea 5.6: Agregar nodos de pregunta

1. Seleccione el icono **+** situado debajo del nodo **Condition** de la izquierda y seleccione **Ask a question**.

1. En el campo **Enter a message**, escriba el siguiente texto:

   `¿Para qué fecha y hora deseas reservar el presupuesto de reparación?`

1. Seleccione **Date and time** en **Identify**.

1. Seleccione la variable en **Save user response as** y escriba **`VisitDateTime`** en **Variable name**.

1. Seleccione el icono **+** situado debajo del nodo **Question** de la izquierda y seleccione **Send a message**.

1. En el campo **Enter a message**, escriba el siguiente texto:

   `¡Perfecto! Permíteme programarlo.`

1. Después de ese nodo de mensaje, agregue un nodo para finalizar los topics seleccionando **Topic management** \> **End all topics**.

1. Seleccione **Save**.

### Tarea 5.7: Actualizar las instrucciones del agente

1. Seleccione la pestaña **Overview**.

1. En la sección **Instructions**, seleccione **Edit**.

1. Debajo de *# Aptitudes* en las instrucciones del agente, escriba `Usa el`, después escriba `/` y seleccione el topic **Estimate Repair**; por último, escriba `cuando se necesite un presupuesto de reparación.`.

   ![Captura de pantalla de la referencia al topic en las instrucciones del agente.](../media/add-topic-to-instructions.png)

1. Seleccione **Save**.

## Ejercicio 6: Probar el agente

En este ejercicio, probará el enrutamiento de topics y confirmará que la conversación siga el flujo paso a paso esperado.

### Tarea 6.1: Probar el topic Estimate Repair

1. Seleccione el icono **Test** en la esquina superior derecha de la página para abrir el panel **Test**.

1. En el panel **Test**, seleccione los puntos suspensivos (**...**) situados junto al icono de variables **{x}**, cambie **Show activity map when testing** a **On** y **Track between topics** a **Off**.

   ![Show activity map.](../media/show-activity-map.png)

1. En la parte superior del **Test pane**, seleccione el icono **Start new test session** **+**.

1. Cuando aparezca el mensaje **Conversation Start**, el agente iniciará una conversación. Como respuesta, escriba el siguiente texto para activar el topic:

   `Necesito reservar un presupuesto de reparación`

1. La conversación debe comenzar solicitando el nombre del cliente.

   ![Captura de pantalla de la conversación.](../media/topic-conversation-1.png)

1. Proporcione un nombre.

1. Proporcione una dirección de correo electrónico.

1. Después de proporcionar la información, una Adaptive Card muestra los datos introducidos y pregunta si son correctos. Seleccione **Yes**.

   Observe que el flujo de la conversación vuelve al topic **Estimate Repair**.

1. Escriba `Mañana a las 10:00` en respuesta al prompt **What date and time do you want to book the repair estimate?**.

   El agente responde con un mensaje de confirmación que indica que se programó el presupuesto de reparación.

## Resumen

En este laboratorio, creó los topics Customer Details y Estimate Repair, y usó nodos para imponer una interacción estructurada paso a paso mientras la IA generativa permanecía habilitada. También configuró el ámbito de las variables para que la información recopilada en Customer Details pueda utilizarse en otros topics.
