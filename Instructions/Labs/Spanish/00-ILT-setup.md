---
lab:
  title: Configuración de ILT
  module: Introducción
  description: En este ejercicio, accederá al portal de Microsoft Copilot Studio y creará un entorno y una solución que utilizará durante el resto de los laboratorios.
  duration: 10 minutos
  level: 200
  islab: true
  primarytopics:
    - Microsoft Copilot
    - Microsoft Copilot Studio
---
# Configuración de ILT

## Ejercicio 1: Crear un entorno de Power Platform

### Tarea 1.1: Power Platform Admin Center

Antes de comenzar los ejercicios de laboratorio, debe crear un entorno de desarrollo en el que pueda trabajar.

1. Abra un explorador web, vaya a `https://admin.powerplatform.microsoft.com/manage/environments` e inicie sesión con las credenciales correspondientes a este ejercicio.

1. Si se le solicita, elija la opción para mantener la sesión iniciada.

1. Cierre todos los mensajes emergentes que aparezcan.

### Tarea 1.2: Agregar Dataverse al entorno predeterminado

1. Seleccione los puntos suspensivos (**...**) del entorno **default** (por ejemplo, **Contoso (default)**) y seleccione **Add Dataverse**.

   ![Agregar Dataverse al entorno predeterminado en Power Platform Admin Center.](../media/add-dataverse.png)

1. Mantenga toda la configuración predeterminada y seleccione **Add**.

### Tarea 1.3: Crear un entorno nuevo

1. En la página **Environments**, seleccione **+ New** para crear un entorno nuevo con la siguiente configuración:
   - **Type**: Trial
   - **Macro Region Geography**: North America
   - **Name**: *Su nombre*

   ![Crear un entorno en Power Platform Admin Center.](../media/create-environment.png)

1. Expanda **Change default settings** y configure lo siguiente:
   - **Environment group**: None
   - **Make this a Managed Environment**: No
   - **Get new features early**: No
   - **Add a Dataverse data store?**: Yes
   
1. Seleccione **Next** y, en la sección **Add Dataverse**:
   - **Language**: English (United States)
   - **Currency**: USD ($)
   - **Security group**: None
   - **Deploy sample apps and data?**: No

1. Seleccione **Save** y espere hasta que el estado de su entorno sea **Ready** (puede usar el botón **Refresh** para actualizar la pantalla).

   > [!NOTE]
   > El aprovisionamiento del entorno puede tardar varios minutos, según la configuración del inquilino.

   ![Entorno creado en Power Platform Admin Center.](../media/environment-created.png)

1. En una pestaña nueva del explorador, vaya a `https://copilotstudio.microsoft.com/` e inicie sesión si se le solicita.

   > [!NOTE]  
   > Si tiene problemas para cargar Copilot Studio en su entorno:
   > - Primero, obtenga el identificador del entorno (GUID) en Power Platform Admin Center:
   >   1. Abra el entorno que creó en `https://admin.powerplatform.microsoft.com/manage/environments`.
   >   2. Localice el identificador del entorno en la dirección URL (una cadena larga como `12345678-90ab-cdef-1234-567890abcdef`).
   >   3. Copie y guarde este valor.
   > - Después, intente acceder directamente a su entorno pegando el identificador en la siguiente dirección URL:
   >   ```
   >   https://copilotstudio.microsoft.com/environments/<your-environment-id>/home
   >   ```

1. Si aparece una pantalla **Get Started**, acepte el país o la región predeterminados y continúe. Omita los mensajes de bienvenida.

1. En la esquina inferior izquierda, seleccione el **environment selector** que muestra el nombre del entorno seleccionado actualmente y, después, elija el entorno que creó.

   ![Seleccionar su entorno en Copilot Studio.](../media/select-environment.png)

### Tarea 1.4: Crear una solución

1. En el panel de navegación izquierdo, seleccione los puntos suspensivos (**...**) situados junto al nombre de su cuenta y, después, seleccione **Solutions**.

   > [!NOTE]
   > Al seleccionar **Solutions**, es posible que se le redirija a la experiencia clásica. Si esto ocurre, cierre la experiencia clásica. Después, vuelva a seleccionar los puntos suspensivos (**...**) situados junto al nombre de su cuenta y seleccione **Solutions** por segunda vez para abrir la lista de soluciones.

1. Si aparece una pantalla **Get Started**, seleccione **Get Started** y omita los mensajes de bienvenida.

1. Debería ver varias soluciones, incluidas *Default Solution* y *Common Data Services Default Solution*.

   ![Lista de soluciones en Maker portal.](../media/solutions-list.png)

1. Seleccione **+ New solution**.

1. En el cuadro de texto **Display name**, escriba **`Lab Exercises`**.

1. Compruebe que **Name** se rellene automáticamente.

1. Seleccione **+ New publisher** debajo de la lista desplegable **Publisher**.

1. En **Display name**, escriba `Fabrikam`.

1. En **Name**, escriba `fabrikam`.

1. En **Prefix**, escriba `fab`.

1. Seleccione **Save** para crear el publicador.

   > [!NOTE]
   > Si **Save** no está disponible, cree la solución en [Power Apps](https://make.powerapps.com/) en `https://make.powerapps.com`.

1. Compruebe que **Fabrikam (fabrikam)** esté seleccionado en la lista desplegable **Publisher**.

1. Active la casilla **Set as your preferred solution**.

   > [!NOTE]
   > Establecerla como solución preferida garantiza que los nuevos recursos creados durante laboratorios posteriores se agreguen de manera predeterminada a la solución Lab Exercises.

   ![Solución nueva.](../media/new-solution.png)

1. Seleccione **Create**.

1. Cierre la pestaña **Solutions** del explorador.

1. Actualice la página **Copilot Studio**.

Ahora dispone de un entorno y una solución de Power Platform en los que trabajar.
