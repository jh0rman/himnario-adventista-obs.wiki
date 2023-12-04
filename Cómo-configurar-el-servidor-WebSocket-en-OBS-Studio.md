El **Himnario Adventista Broadcast** es una interfaz gráfica de usuario (GUI) que te permite interactuar con **OBS Studio** utilizando sus controles. Esta interacción es posible gracias al servidor WebSocket de **OBS Studio**.

> [!WARNING]
> Para seguir esta guía, asegúrate de tener la versión más reciente de [OBS Studio](https://obsproject.com/es/download) instalada y el [Himnario Adventista Broadcast](https://himnario-adventista-broadcast.vercel.app/) abierto.

## Activar el servidor WebSocket en OBS Studio

1. En **OBS Studio**, accede a la ventana de configuración. Puedes hacerlo desde el menú **Herramientas** > **Ajustes del servidor WebSocket**.

![Configuración de OBS Studio](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/3260e580-9e18-4dd1-8d69-a4810d043c62)

2. En la ventana de configuración, asegúrate de lo siguiente:
   - **Habilitar servidor WebSocket** esté marcado.
   - **Habilitar autenticación** debe estar desmarcado.
   
   Puedes personalizar el puerto del servidor si lo deseas, pero el valor por defecto (4455) es adecuado. Luego, haz clic en **Aceptar** para guardar la configuración.

![Configuración de WebSocket](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/4b94d604-c862-447e-a9b0-ead52fd1282e)

Con esta simple configuración ya puedes conectar el **Himnario Adventista Broadcast** con el servidor WebSocket.

## Usar un Puerto WebSocket Personalizado

Si deseas utilizar un puerto WebSocket personalizado, sigue estos pasos:

1. En la GUI, cambia el valor de **URL de OBS WebSocket** en la configuración.

![Configuración de Puerto Personalizado](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/d3cdd0f9-e415-4dbd-9dcf-40361ffc7dbc)

2. Por ejemplo, si deseas usar el puerto personalizado 4321, configura el valor de la siguiente manera:

![Valor de Puerto Personalizado](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/a62b262b-aad1-4201-9415-b5591d263254)