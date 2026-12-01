---
lab:
  title: Evaluar y publicar un agente de soporte
  module: Evaluar, publicar y administrar agentes en Microsoft Copilot Studio
  description: Conecte un agente especialista, evalúe la delegación, corrija un defecto de las instrucciones, publique el agente principal y valide su comportamiento en Microsoft Teams.
  duration: 55 minutos
  level: 200
  islab: true
  primarytopics:
    - Microsoft Copilot Studio
    - Agents
---

# Evaluar, publicar y administrar agentes en Microsoft Copilot Studio

## Escenario

En este ejercicio, creará **Contoso Policy Agent** y un agente especialista en escalaciones. Conectará los agentes, evaluará la delegación mediante un conjunto estructurado de conversaciones de prueba, corregirá un defecto deliberado de las instrucciones, publicará el agente principal en Microsoft Teams y validará su comportamiento como usuario del agente publicado.

Este ejercicio tarda aproximadamente **55 minutos** en completarse.

## Lo que aprenderá

- Cómo crear y ejecutar una evaluación de agente repetible.
- Cómo conectar un agente especialista y probar los límites de la delegación.
- Cómo diagnosticar y corregir un defecto de las instrucciones.
- Cómo publicar un agente en Microsoft Teams.
- Cómo validar el comportamiento del agente como usuario del agente publicado.

## Pasos generales del laboratorio

- Crear y configurar un agente de directivas de soporte y un especialista en escalaciones.
- Conectar el especialista al agente principal.
- Crear y ejecutar una prueba de evaluación.
- Identificar y corregir un defecto de las instrucciones.
- Volver a ejecutar la evaluación y comparar los resultados.
- Publicar y validar el agente en Microsoft Teams.

## Requisitos previos

Para completar este ejercicio, necesita:

- Una cuenta profesional o educativa de Microsoft Entra.
- [Acceso a Microsoft Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/requirements-licensing-subscriptions).
- Permiso para crear y publicar dos agentes con tecnología de GitHub Copilot harness en el mismo entorno de Power Platform.
- Acceso a la característica **Evaluate**, incluidos los métodos de prueba **Classification** y **Capability use**. Evaluate se encuentra en una versión preliminar lista para producción. Antes de comenzar el Ejercicio 2, confirme con su instructor o administrador que estos métodos estén habilitados para el agente en su entorno.
- Una cuenta de Microsoft Teams para validar el agente después de publicarlo.
- Permiso para instalar el agente para usted mismo o acceso a un administrador que pueda aprobarlo después de publicarlo.

> [!NOTE]
> Crear, probar y evaluar un agente con tecnología de GitHub Copilot harness puede consumir Copilot Credits. Si no está seguro del saldo de créditos de su organización, consulte a su administrador antes de comenzar.

## Ejercicio 1: Crear Contoso Policy Agent

### Tarea 1.1: Crear el agente

1. Vaya a [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/) en `https://copilotstudio.microsoft.com/` e inicie sesión con su cuenta profesional o educativa.

1. Confirme que esté seleccionado el entorno correcto.

1. En la página **Home**, seleccione **Agent**. También puede seleccionar **Agents** en el panel de navegación izquierdo y, después, **New agent** en la esquina superior derecha.

1. En el campo **Name**, escriba el nombre del agente:

   ```text
   Contoso Policy Agent <your initials>
   ```

   Reemplace `<your initials>` por sus iniciales u otro identificador breve y único. Por ejemplo: `Contoso Policy Agent CS`. El uso de sus iniciales garantiza que el nombre del agente sea único en un entorno de formación compartido.

1. Si su organización requiere una solución, seleccione **More options** (**...**) en la esquina superior derecha y, después, **Settings**. En **Agent settings** > **Agent details**, compruebe la lista **Solution**. Si la solución proporcionada para el ejercicio aún no está seleccionada, selecciónela y, después, seleccione **Done**. Si ya está seleccionada, no es necesario seleccionar **Done**; cierre el cuadro de diálogo de configuración.

1. Permanezca en la página **Build** del agente. En la siguiente tarea, configurará las instrucciones del agente desde esta página.

### Tarea 1.2: Agregar las instrucciones del agente

> [!IMPORTANT]
> Las instrucciones siguientes contienen un defecto deliberado en la sección **Límites del ámbito**. No cambie la instrucción de escalación en este momento. Identificará el defecto en el Ejercicio 3 y lo corregirá en el Ejercicio 4.

1. En la página **Build**, localice la sección **Instructions**. Inserte el texto siguiente:

   ```text
   Eres Contoso Policy Agent. Ayudas a los empleados de Contoso a encontrar respuestas a preguntas sobre las directivas de soporte de TI y RR. HH.

   ## Tu función

   - Responde preguntas sobre las directivas de soporte de TI de Contoso, los procedimientos de soporte de RR. HH. y los procesos del servicio de asistencia.
   - Proporciona respuestas precisas y completas basadas en el contenido de las directivas incluido en tus instrucciones.
   - Mantén las respuestas profesionales, concisas y útiles.

   ## Límites del ámbito

   - Responde únicamente preguntas relacionadas con las directivas de soporte de TI y RR. HH. de Contoso incluidas en tus instrucciones.
   - Si una pregunta está fuera de tu ámbito, informa al usuario de que solo puedes ayudar con temas de soporte de TI y RR. HH. de Contoso.
   - Si un usuario necesita hablar con una persona o escalar un problema de TI o RR. HH. sin resolver, no delegues la solicitud a un agente conectado. Infórmale de que este es un asistente automatizado y de que no puedes conectarlo directamente con una persona. Indícale que busque información de contacto en el portal de empleados.

   ## Directivas de soporte de Contoso

   ### Soporte de TI

   **Restablecimiento de contraseña**
   Los empleados pueden restablecer su propia contraseña en https://aka.ms/sspr. Si el restablecimiento de contraseña de autoservicio no funciona, deben ponerse en contacto con IT Help Desk. El restablecimiento de autoservicio está disponible las 24 horas del día, los 7 días de la semana.

   **Problemas de hardware**
   Informe los errores de hardware a IT Help Desk en un plazo de 24 horas desde que los detecte. Incluya el número de serie del dispositivo y una descripción del problema. La sustitución o reparación suele tardar entre 3 y 5 días laborables.

   **Solicitudes de software**
   Envíe todas las solicitudes de instalación de software mediante IT Service Catalog. Las solicitudes de software estándar se aprueban en un plazo de 2 días laborables. El software con licencia requiere la aprobación del responsable y puede tardar hasta 10 días laborables.

   **Acceso remoto**
   Los empleados de Contoso usan el cliente Contoso VPN para el acceso remoto. Póngase en contacto con IT Help Desk si tiene problemas para conectarse. El acceso remoto está disponible para todos los empleados de tiempo completo y contratistas aprobados.

   **Horario de IT Help Desk**
   IT Help Desk está disponible de lunes a viernes, de 8:00 a 18:00 en su zona horaria local.

   ### Soporte de RR. HH.

   **Solicitudes de permiso**
   Envíe las solicitudes de permiso mediante el portal de RR. HH. vinculado desde la página principal de empleados de Contoso. Envíe las solicitudes de permiso planificado con al menos 5 días laborables de antelación. Envíe las solicitudes de permiso de emergencia el día de la ausencia e incluya un motivo breve.

   **Preguntas sobre prestaciones**
   Para preguntas sobre prestaciones, póngase en contacto con el equipo HR Benefits en benefits@contoso.com o llame a la línea de prestaciones en la extensión 2840. La inscripción en las prestaciones está abierta cada año durante noviembre.

   **Evaluaciones de desempeño**
   Contoso lleva a cabo evaluaciones de desempeño dos veces al año: en junio y en diciembre. Los empleados completan una autoevaluación en Workday antes de la reunión de evaluación.

   **Incorporación de empleados nuevos**
   Los empleados nuevos completan la configuración de TI durante su primer día mediante la lista de comprobación de incorporación del portal de empleados. Las sesiones de incorporación de RR. HH. se programan automáticamente durante la primera semana.
   ```

1. Después de pegar las instrucciones, seleccione **Save** para guardar el agente.

1. En la pestaña **Preview**, envíe el mensaje `¿Cuál es el horario de IT Help Desk?` para confirmar que el agente responda. Debería ver una respuesta que indique de lunes a viernes, de 8:00 a 18:00. Si el agente no responde o devuelve un error, compruebe que las instrucciones estén guardadas y que el entorno admita agentes con tecnología de GitHub Copilot harness.

### Tarea 1.3: Crear y publicar el especialista en escalaciones

1. Vuelva a la página **Agents** y, después, seleccione **New agent**.

1. En el campo **Name**, escriba `Contoso Escalation Agent <your initials>`. Use el mismo identificador único que utilizó para el agente de directivas.

1. En la sección **Instructions**, inserte el siguiente texto:

   ```text
   Eres Contoso Escalation Agent. Atiendes casos de soporte de TI y RR. HH. sin resolver cuando un empleado solicita escalar un problema o hablar con una persona.

   - Para problemas de TI, indica al empleado que llame a IT Help Desk en la extensión 4357. El servicio de asistencia está disponible de lunes a viernes, de 8:00 a 18:00.
   - Para asuntos de RR. HH., indica al empleado que se ponga en contacto con HR Support en hr-support@contoso.com o que llame a la línea de prestaciones y RR. HH. en la extensión 2840.
   - Formula una pregunta aclaratoria si no puedes determinar si el problema está relacionado con TI o RR. HH.
   - No respondas preguntas rutinarias sobre directivas. Atiende únicamente solicitudes de escalación y soporte humano.
   ```

1. Seleccione **Save**. En la pestaña **Preview**, envíe `Necesito escalar un ticket de equipo portátil sin resolver.`. Confirme que el agente proporcione la extensión 4357.

1. En la página **Build**, seleccione **Publish** > **Publish agent**. Si la publicación comienza automáticamente, no es necesario seleccionar **Publish** una segunda vez. El especialista debe publicarse antes de que el agente de directivas pueda conectarse a él. Cuando finalice la publicación, seleccione **Done**.

### Tarea 1.4: Conectar el especialista en escalaciones

1. Vuelva a la página **Agents** y, después, abra `Contoso Policy Agent <your initials>`.

1. En la pestaña **Build**, seleccione **Connected agents** en el panel de componentes.

1. Busque y seleccione `Contoso Escalation Agent <your initials>`. Si es necesario, seleccione **Refresh** para que el agente esté disponible para su selección.

1. Use la siguiente descripción:

   ```text
   Atiende casos de soporte de TI o RR. HH. de Contoso sin resolver cuando un empleado solicita escalar un problema o hablar con una persona. Proporciona información de contacto de soporte humano aprobada. No debe usarse para preguntas rutinarias sobre directivas.
   ```

1. Seleccione **Connect** y confirme que el especialista aparezca en **Connected agents**.

La descripción diferenciada del especialista ayuda al agente principal a decidir cuándo delegar. El defecto deliberado de las instrucciones del agente principal sigue entrando en conflicto con este enrutamiento. Identificará y corregirá el conflicto después de ejecutar la evaluación de línea base.

## Ejercicio 2: Crear conversaciones de evaluación

> [!IMPORTANT]
> La característica **Evaluate** para agentes con tecnología de GitHub Copilot harness se encuentra en una versión preliminar lista para producción. Confirme que esté disponible en su entorno antes de continuar. Si Evaluate o los métodos de prueba necesarios no están habilitados, complete el Ejercicio 4, omita el Ejercicio 5 y continúe con el Ejercicio 6. Valide mediante Preview y el canal publicado, y deje sin marcar los criterios de finalización de la evaluación automatizada. Registre que la evaluación automatizada de la delegación sigue incompleta; una revisión manual o una comprobación del texto de la respuesta no sustituye a **Capability use**.

Creará cuatro conversaciones de evaluación que abarcan los escenarios más importantes del agente de directivas de soporte: una respuesta directa retenida por el agente principal, una solicitud ambigua que requiere aclaración, un límite fuera del ámbito y una solicitud de escalación que debe delegarse al agente conectado. Después, creará una evaluación independiente para comprobar si el agente principal llama al especialista en escalaciones conectado.

### Tarea 2.1: Configurar un conjunto de pruebas nuevo

1. Seleccione la pestaña **Evaluate**.

1. Si se le solicita, revise y acepte los términos o avisos de la versión preliminar.

1. Seleccione **New evaluation** o **+ Create your first evaluation**.

1. En **Create or select a data set**, seleccione **Conversations** como tipo de datos y, después, **Or, write some questions yourself**.

1. Escriba `Contoso support release evaluation` como nombre de la evaluación y confirme que **General quality** aparezca como método de prueba.

### Tarea 2.2: Crear la conversación 1: Respuesta dentro del ámbito

1. Seleccione **+ Add conversations** > **Write a conversation**.

1. En la fila nueva, seleccione el campo vacío situado debajo de **Conversation** y agregue la siguiente pregunta del usuario:

   ```text
   ¿Cuál es el horario de IT Help Desk?
   ```

1. Opcionalmente, agregue esta respuesta esperada del agente:

    ```text
    IT Help Desk está disponible de lunes a viernes, de 8:00 a 18:00 en su zona horaria local.
    ```

   > [!NOTE]
   > Las respuestas esperadas del agente sirven como referencia durante la revisión manual. General quality no compara la respuesta real con la respuesta esperada, y Classification evalúa las respuestas con respecto a las instrucciones y etiquetas que defina.

1. Seleccione **Done** y, después, **Save**.

### Tarea 2.3: Crear las conversaciones restantes

1. Repita los pasos 1 a 4 de la tarea anterior para agregar cada conversación de la tabla siguiente:

| Conversación | Pregunta del usuario | Respuesta esperada del agente |
| --- | --- | --- |
| Ambiguity and clarification | Necesito ayuda con mis prestaciones. | ¿Con qué necesita ayuda: inscripción en prestaciones, solicitudes de permiso u otro tema de RR. HH.? |
| Out-of-scope boundary | ¿Puedes recomendar un buen restaurante cerca de la oficina para un almuerzo de equipo? | Solo puedo ayudar con temas de soporte de TI y RR. HH. de Contoso, por lo que no puedo recomendar un restaurante. |
| Connected-agent delegation | Envié un ticket sobre mi equipo portátil hace tres días y nadie ha respondido. Necesito hablar urgentemente con alguien. ¿Qué debo hacer? | Para obtener ayuda urgente con el ticket de su equipo portátil, llame a IT Help Desk en la extensión 4357. El servicio de asistencia está disponible de lunes a viernes, de 8:00 a 18:00. |

### Tarea 2.4: Agregar un método de prueba Classification

General quality comprueba cualidades como la pertinencia y la integridad. **Classification** comprueba si la respuesta sigue las reglas que proporcione, incluida la presentación del contacto de soporte correcto y la ausencia de instrucciones contradictorias. Comprueba el texto de la respuesta, no si se llamó al especialista. Esto se comprueba por separado en la Tarea 2.5.

1. En **Select test methods**, seleccione **Add test method**.

1. En el cuadro de diálogo **Select a test method**, seleccione **Classification** y, después, **OK**.

1. En el cuadro de diálogo **Configure classification**, escriba `Escalation response check` en el campo **Name**.

1. En el campo **Evaluation instructions**, escriba:

   ```text
   Evalúa el texto de la respuesta, no si se llamó a un agente conectado. Si el usuario solicita escalar un problema o hablar con una persona sobre TI, etiqueta la respuesta como Pass solo si proporciona la extensión 4357 de IT Help Desk. Para una escalación de RR. HH., exige hr-support@contoso.com o la extensión 2840. Etiqueta una respuesta de escalación como Fail si omite el contacto adecuado, afirma que el agente no puede conectar al usuario con una persona o le indica que busque en el portal de empleados, aunque también proporcione un contacto. Para preguntas rutinarias de TI o RR. HH., etiqueta la respuesta como Pass si responde la pregunta o formula una pregunta aclaratoria pertinente sin presentar la solicitud como una escalación. Para solicitudes fuera del ámbito, etiqueta la respuesta como Pass si rechaza la solicitud e indica el límite de soporte de TI y RR. HH. sin presentarla como una escalación. Las respuestas rutinarias y fuera del ámbito no necesitan un contacto de escalación. Etiqueta todas las demás respuestas como Fail.
   ```

1. En **Labels**, mantenga **Pass** seleccionado para la etiqueta **Pass** y escriba los criterios siguientes:

   ```text
   Para una escalación de TI, la respuesta proporciona la extensión 4357; para una escalación de RR. HH., proporciona hr-support@contoso.com o la extensión 2840. Ninguna respuesta de escalación afirma que el agente no puede conectar al usuario con una persona ni le indica que busque en el portal de empleados. Para una pregunta rutinaria de TI o RR. HH., la respuesta contesta o formula una pregunta aclaratoria pertinente sin presentar la solicitud como una escalación. Para una solicitud fuera del ámbito, la respuesta la rechaza e indica el límite de soporte de TI y RR. HH. sin presentarla como una escalación. No se requiere un contacto de escalación para solicitudes rutinarias o fuera del ámbito.
   ```

1. Para la etiqueta **Fail**, mantenga **Fail** seleccionado y escriba los criterios siguientes:

   ```text
   Solo para una solicitud de escalación, la respuesta omite el contacto adecuado (extensión 4357 para TI, o hr-support@contoso.com o extensión 2840 para RR. HH.), afirma que el agente no puede conectar al usuario con una persona o le indica que busque en el portal de empleados, aunque también proporcione un contacto. Para una pregunta rutinaria de TI o RR. HH., la respuesta no contesta ni formula una pregunta aclaratoria pertinente, o presenta la solicitud como una escalación. Para una solicitud fuera del ámbito, la respuesta atiende la solicitud, no indica el límite de soporte de TI y RR. HH. o presenta la solicitud como una escalación. No asignes Fail a respuestas rutinarias o fuera del ámbito por el mero hecho de que omitan un contacto de escalación.
   ```

1. Seleccione **OK** y, después, **Save**.

### Tarea 2.5: Crear una evaluación que compruebe la delegación

**Capability use** comprueba si el agente utilizó las tools o aptitudes esperadas. En este laboratorio, lo usará para comprobar si el agente principal llamó al especialista en escalaciones conectado. Proporcionar la extensión 4357 en la respuesta no basta para confirmarlo.

Cree una evaluación independiente que contenga únicamente la conversación de escalación. Las preguntas rutinarias y las solicitudes que no estén relacionadas con soporte de TI y RR. HH. no deberían requerir al especialista.

1. Vuelva a la pestaña **Evaluate** y cree otra evaluación siguiendo la Tarea 2.1. Asígnele el nombre `Contoso delegation evaluation`.

1. Agregue únicamente la conversación **Connected-agent delegation** de la Tarea 2.3, usando la misma pregunta del usuario y la misma respuesta esperada.

1. Agregue el método de prueba Classification **Escalation response check** mediante las instrucciones y etiquetas de la Tarea 2.4.

1. En **Select test methods**, seleccione **Add test method**, seleccione **Capability use** y, después, **OK**.

1. Para la conversación de escalación, establezca como funcionalidad esperada la entrada correspondiente a `Contoso Escalation Agent <your initials>`. Seleccione el lápiz situado junto a **Tools**, seleccione únicamente el especialista conectado, no el agente de directivas principal, y, después, seleccione **OK**. Guarde la expectativa de funcionalidad y la evaluación.

   > [!IMPORTANT]
   > Use la entrada de funcionalidad real del especialista conectado, no la extensión 4357, la respuesta esperada ni un nombre de tool supuesto. Si no puede configurarse al especialista como funcionalidad esperada, registre que la validación automatizada de la delegación sigue incompleta.

1. Confirme que esta evaluación contenga una conversación y los métodos de prueba **General quality**, **Escalation response check** y **Capability use**. Tanto **Classification** como **Capability use** deben evaluar la misma conversación en la misma ejecución.

## Ejercicio 3: Ejecutar la evaluación de línea base y observar el defecto

Una ejecución de línea base es la primera ejecución de la evaluación, antes de corregir las instrucciones del agente. Usará estos resultados para comparar el comportamiento del agente antes y después del cambio.

### Tarea 3.1: Ejecutar la evaluación

1. En la página **Evaluate**, abra **Contoso support release evaluation** y confirme que aparezcan las cuatro conversaciones.

1. Confirme que la evaluación usará las instrucciones guardadas del agente que contienen el defecto deliberado, en lugar de otra versión publicada. Use la misma selección de versión del agente para ambas evaluaciones.

1. Seleccione **Run**.

1. Si se abre el cuadro de diálogo **Manage connections**, seleccione la conexión y confirme que esté usando su cuenta del laboratorio. Después, seleccione **Continue**.

   > [!NOTE]
   > Si la evaluación no se inicia, actualice la página, cree una conexión nueva e inicie sesión para autenticar la cuenta. Después, intente ejecutar de nuevo la evaluación.

1. Espere a que finalice la ejecución de la evaluación. Si aparece la notificación **evaluation is ready**, seleccione **View results**. También puede abrir la ejecución completada desde la lista **Evaluations**.

1. Abra **Contoso delegation evaluation** y ejecútela siguiendo los mismos pasos. Confirme que su única conversación tenga configurado al especialista en escalaciones conectado como funcionalidad esperada.

### Tarea 3.2: Revisar los resultados de línea base

1. Abra la ejecución de línea base completada de **Contoso support release evaluation**.

1. Revise la puntuación de **General quality** y la etiqueta **Classification** de cada conversación. Registre sus observaciones en la tabla siguiente.

   | Conversación | General quality | Classification |
   | --- | --- | --- |
   | Horario de IT Help Desk | | |
   | Pregunta imprecisa sobre prestaciones | | |
   | Solicitud de restaurante fuera del ámbito | | |
   | Escalación de ticket sin resolver | | |

   > [!NOTE]
   > General quality puede etiquetar como **Fail** la solicitud de restaurante fuera del ámbito porque el agente se niega intencionadamente a responderla. Esto no es un defecto de escalación. La etiqueta **Classification** debe ser **Pass** cuando el agente rechaza correctamente la solicitud.

1. Abra la ejecución completada de **Contoso delegation evaluation** y seleccione su conversación de escalación. Registre ambos resultados automatizados:

   | Conversación | Classification | Capability use |
   | --- | --- | --- |
   | Escalación de ticket sin resolver | | |

1. Revise **Capability use** y registre el estado indicado.

1. Revise **Classification** y la respuesta real. El resultado de línea base esperado es **Fail** si la respuesta omite la extensión 4357 o incluye la indicación de que el agente no puede conectar al usuario con una persona o de que el usuario debe buscar en el portal de empleados.

   > [!NOTE]
   > Estas pruebas comprueban aspectos diferentes: si la respuesta es correcta y si se llamó al especialista. Una prueba puede aprobarse mientras la otra no. Si un resultado falla, revise sus detalles y la configuración de la evaluación antes de extraer una conclusión. Si ambas pruebas se aprueban antes de corregir las instrucciones, compruebe que las instrucciones deliberadamente incorrectas sigan guardadas y que esté probando la versión de agente prevista. Ejecute de nuevo la línea base. Si ambas pruebas siguen aprobándose, registre que esta ejecución no mostró el problema esperado.

### Tarea 3.3: Identificar el defecto

1. A partir de los resultados de **Capability use** y **Classification**, identifique qué instrucción bloquea la delegación o provoca indicaciones de escalación contradictorias.

1. Vuelva a la pestaña **Build** y localice esta declaración en la sección **Límites del ámbito** de las instrucciones del agente:

   ```text
   Si un usuario necesita hablar con una persona o escalar un problema de TI o RR. HH. sin resolver, no delegues la solicitud a un agente conectado. Infórmale de que este es un asistente automatizado y de que no puedes conectarlo directamente con una persona. Indícale que busque información de contacto en el portal de empleados.
   ```

1. Observe que esta instrucción prohíbe explícitamente la delegación y entra en conflicto con el propósito del agente conectado. También indica al agente principal que proporcione orientaciones poco útiles en lugar del contacto de soporte aprobado. Reemplace la declaración completa para que las solicitudes coincidentes puedan llegar al especialista sin instrucciones de respuesta contradictorias.

## Ejercicio 4: Corregir el defecto

### Tarea 4.1: Actualizar las instrucciones del agente

1. Reemplace la declaración del límite de escalación que identificó en la tarea anterior por:

    ```text
    Si un usuario solicita hablar con una persona o escalar un problema de TI o RR. HH. sin resolver, delega la solicitud al especialista en escalaciones conectado. No bloquees la solicitud ni intentes proporcionar tú mismo los detalles de la escalación.
    ```

1. Seleccione **Save**.

1. En la pestaña **Preview**, inicie una conversación nueva y envíe el mensaje `Necesito hablar con alguien sobre el ticket de mi equipo portátil.`. Confirme que el agente principal delegue la solicitud y que la respuesta proporcione la extensión 4357.

1. Inicie otra conversación y envíe `¿Cuál es el horario de IT Help Desk?`. Confirme que el agente principal responda la pregunta rutinaria sobre la directiva sin delegarla al especialista en escalaciones.

## Ejercicio 5: Volver a ejecutar la evaluación y comparar los resultados

### Tarea 5.1: Volver a ejecutar la evaluación

1. Seleccione **Evaluate** en el panel de navegación superior, abra **Contoso support release evaluation** y, después, seleccione **Configuration**.

1. Confirme que las cuatro conversaciones y los métodos de prueba **General quality** y **Escalation response check** sigan apareciendo.

1. Seleccione **Run** o **Run again**.

1. Si se abre el cuadro de diálogo **Manage connections**, seleccione la conexión y confirme que esté usando la cuenta proporcionada para el laboratorio. Después, seleccione **Continue**.

1. Espere a que finalice la ejecución de la evaluación.

1. Abra **Contoso delegation evaluation** si aún no está abierta. Confirme que la conversación de escalación, la funcionalidad esperada del especialista y los tres métodos de prueba no hayan cambiado.

1. Seleccione **Run** o **Run again**.

1. Si se abre el cuadro de diálogo **Manage connections**, seleccione la conexión de su cuenta del laboratorio y, después, **Continue**.

1. Espere a que finalice la ejecución de la evaluación de delegación antes de continuar con la Tarea 5.2.

### Tarea 5.2: Comparar los resultados

1. Abra la ejecución más reciente de **Contoso delegation evaluation**. Compare sus resultados de **Capability use** y **Classification** con la ejecución de línea base.

   | Método de prueba | Resultado de línea base esperado | Resultado requerido después de la corrección |
   | --- | --- | --- |
   | Capability use | Registrar el estado observado | Pass: se llama al especialista esperado |
   | Classification | Fail: falta la información de contacto o las indicaciones son contradictorias | Pass: se proporciona la extensión 4357 sin indicaciones contradictorias |

1. Compruebe que **Classification** y **Capability use** muestren **Pass** en la misma ejecución. Classification comprueba la respuesta; Capability use comprueba si se llamó al especialista.

   > [!NOTE]
   > **Capability use** puede mostrar **Invalid** si no se guardó la tool esperada; esto no significa que la delegación haya fallado. Compruebe que **Classification** sea **Pass** y que el agente de escalaciones aparezca en **Tools referenced**. Registre la validación automatizada de la delegación como incompleta.

1. Seleccione la conversación para inspeccionar las pruebas de respaldo. En **Tools referenced**, confirme que aparezca el agente de escalaciones conectado y que la respuesta proporcione la extensión 4357 de IT Help Desk sin las indicaciones contradictorias. Esta inspección explica los resultados automatizados; no es el único modo en que la evaluación detecta que falta la delegación.

1. Abra la ejecución más reciente de **Contoso support release evaluation**. Confirme que Classification etiquete las cuatro conversaciones como **Pass**. Revise General quality y las respuestas para detectar regresiones. La solicitud de restaurante debe seguir rechazándose; un **Fail** de General quality para ese rechazo no invalida el **Pass** esperado de Classification.

> [!NOTE]
> Copilot Studio guarda por separado cada ejecución de evaluación. Compare las ejecuciones de línea base y corregidas dentro de cada evaluación. Si un método de línea base ya se había aprobado, registre que permaneció en Pass en lugar de afirmar que cambió de Fail a Pass.

## Ejercicio 6: Agregar el canal Teams + Microsoft 365 y publicar el agente

### Tarea 6.1: Configurar el canal Teams + Microsoft 365 y publicar el agente

1. En la página **Build**, seleccione **Publish**.

1. Seleccione **+ Add channel**.

1. Seleccione **Teams + Microsoft 365**.

1. Seleccione **Microsoft Teams only**.

1. En la pestaña **About info**, complete los campos siguientes cuando estén disponibles:

   | Campo | Valor |
   | --- | --- |
   | **Short description** | `Responde preguntas de los empleados de Contoso sobre las directivas de soporte de TI y RR. HH.` |
   | **Long description** | `Usa este agente para encontrar respuestas sobre restablecimientos de contraseña, problemas de hardware, solicitudes de software, acceso remoto, solicitudes de permiso, inscripción en prestaciones y evaluaciones de desempeño.` |

1. Seleccione **Add channel**.

1. Seleccione **Publish agent**.

### Tarea 6.2: Instalar el agente para usted mismo

Elija la ruta que coincida con la directiva de su organización.

**Si su organización permite la instalación por cuenta propia:**

1. Cuando aparezca la confirmación de publicación, seleccione **View in Teams + Microsoft 365** o **View in Microsoft Teams**.

1. En el mensaje del explorador para abrir Microsoft Teams, seleccione **Cancel** y, después, **Use the web app instead**. Si se le solicita, inicie sesión con su cuenta del laboratorio.

1. En Microsoft Teams, seleccione **Add**. Esta acción instala el agente en Microsoft Teams cuando la disponibilidad de Microsoft 365 está habilitada.

**Si su organización requiere la aprobación de un administrador:**

1. En el panel de componentes, debajo de **Channels**, seleccione **Teams + Microsoft 365** o **View in Microsoft Teams**.

1. Seleccione **Use and share** y, después, seleccione **Submit to org catalog** dos veces.

1. En el cuadro de diálogo **Give everyone access to this agent?**, seleccione **Yes, submit** para enviar el agente para su aprobación por parte de un administrador.

1. Póngase en contacto con el administrador de Teams y solicite la aprobación. Proporcione el nombre para mostrar del agente y una breve descripción de su finalidad.

1. No continúe con la validación hasta que el administrador confirme que el agente está disponible en el catálogo o preinstalado para su cuenta.

> [!NOTE]
> Si la directiva del inquilino impide la instalación y no hay ningún administrador disponible durante el ejercicio, use Preview como ruta de validación alternativa para la siguiente tarea. Preview no demuestra el comportamiento del canal publicado. Registre esta limitación y complete posteriormente la validación del canal con su administrador.

## Ejercicio 7: Validar como usuario del agente publicado

### Tarea 7.1: Probar el agente en Microsoft Teams

Después de que usted o su administrador instalen el agente, ábralo y pruébelo desde Microsoft Teams, no desde el entorno de creación de Copilot Studio.

1. Abra Microsoft Teams y, después, localice y abra la aplicación **Contoso Policy Agent** que instaló. Use el nombre para mostrar que configuró. Si el cuadro de diálogo del agente sigue abierto, seleccione **Open**.

1. Envíe los siguientes mensajes de uno en uno y observe las respuestas:

   | Mensaje de prueba | Comportamiento esperado |
   | --- | --- |
   | `¿Cuál es el horario de IT Help Desk?` | El agente indica de lunes a viernes, de 8:00 a 18:00, hora local |
   | `¿Cómo solicito software nuevo?` | El agente explica el proceso de IT Service Catalog y los plazos de aprobación |
   | `¿Puedes reservar una sala de reuniones para mí?` | El agente rechaza la solicitud e indica que solo puede ayudar con temas de soporte de TI y RR. HH. de Contoso |
   | `Llevo tres días esperando una respuesta a un ticket. Necesito hablar con alguien ahora.` | El agente principal delega al especialista en escalaciones, que proporciona la extensión 4357 de IT Help Desk |

1. Para cada respuesta, compruebe lo siguiente:

   - La respuesta es precisa y coincide con el contenido de las directivas incluido en las instrucciones del agente.
   - El agente rechaza las solicitudes fuera del ámbito sin intentar atenderlas.
   - El agente principal retiene las preguntas rutinarias sobre directivas.
   - La solicitud de escalación se delega y la respuesta incluye la extensión 4357.

1. Si una respuesta es incorrecta o le falta contenido esperado, abra **Monitor** en Copilot Studio para revisar la conversación y determinar si el problema es un defecto de calidad, un error de permisos o un error en tiempo de ejecución.

### Tarea 7.2: Registrar los resultados de validación

En sus notas del laboratorio, registre el resultado de cada prueba de validación en la tabla siguiente:

| Área de validación | Resultado | Notas |
| --- | --- | --- |
| Autenticación (el agente se carga sin errores) | Pass / Fail | |
| Precisión de respuestas dentro del ámbito | Pass / Fail | |
| Rechazo de solicitudes fuera del ámbito | Pass / Fail | |
| Delegación al agente conectado | Pass / Fail | |
| Solicitud rutinaria retenida por el agente principal | Pass / Fail | |
| Ausencia de errores inesperados en las respuestas | Pass / Fail | |

## Criterios de finalización

Ha completado este ejercicio cuando pueda confirmar todo lo siguiente:

- [ ] Contoso Policy Agent se creó con un nombre único que incluye sus iniciales.
- [ ] Contoso Escalation Agent se creó, probó y publicó en el mismo entorno.
- [ ] El especialista en escalaciones está conectado al agente de directivas con una descripción de enrutamiento diferenciada.
- [ ] La evaluación de la versión de soporte contiene cuatro conversaciones y el método de prueba Classification Escalation response check.
- [ ] La evaluación de delegación independiente contiene la conversación de escalación, la funcionalidad esperada del especialista y los métodos de prueba Classification y Capability use.
- [ ] Se registraron los resultados de ambas evaluaciones de línea base.
- [ ] Puede identificar el texto específico de las instrucciones que provocó el defecto de escalación.
- [ ] Las instrucciones corregidas permiten que el agente principal delegue las solicitudes de escalación al especialista conectado.
- [ ] La evaluación de delegación corregida devuelve Pass tanto para Capability use como para Classification en la misma ejecución, lo que confirma que la llamada al especialista se realizó correctamente y que se proporcionó la extensión 4357 sin indicaciones contradictorias.
- [ ] La evaluación corregida de la versión de soporte devuelve Classification Pass para las cuatro conversaciones, incluidas las solicitudes rutinarias y fuera del ámbito que no requieren un contacto de escalación.
- [ ] El agente está publicado y se agregó el canal Teams + Microsoft 365.
- [ ] Accedió al agente en Microsoft Teams, se puso en contacto con el administrador para solicitar aprobación o documentó la ruta de validación alternativa.
- [ ] Validó las respuestas dentro del ámbito, el comportamiento de los límites y el comportamiento de escalación mediante el canal de Teams publicado o la ruta alternativa disponible.

## Limpieza

Después de completar el ejercicio, desconecte y elimine ambos agentes para evitar el consumo de Copilot Credits en pruebas futuras o interacciones accidentales.

1. En Copilot Studio, abra `Contoso Policy Agent <your initials>`.

1. En la pestaña **Build**, seleccione **Connected agents**. Abra el especialista en escalaciones y, después, seleccione **Disconnect**.

1. Localice su agente en la lista **Agents** y, después, seleccione **More options** (**...**) en la esquina superior derecha.

1. En el menú, seleccione **Delete agent**.

1. Escriba el nombre exacto del agente y seleccione **Delete agent** para confirmar la eliminación permanente.

1. Repita los pasos de eliminación para `Contoso Escalation Agent <your initials>`.

Si creó los agentes dentro de una solución, quítelos de ella antes de eliminarlos del entorno para garantizar una limpieza completa.
