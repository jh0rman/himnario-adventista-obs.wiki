## Contexto

En esta guía, aprenderemos a configurar OBS Studio para utilizar el **Himnario Adventista Broadcast**.

Para empezar, tomaremos el siguiente caso de ejemplo: La **Iglesia X** se está preparando para la **Semana Espiritual 2023** titulado **La Última Batalla**. Para ello ya cuentan con una escena llamada **Portada**, donde se muestra una imagen relacionada con la campaña y desean usar el **Himnario Adventista Broadcast**.

En este caso, la **Iglesia X** ya tiene dos escenas:

1. **Portada**: Contiene la imagen de portada de la campaña.

![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/666b2c31-1ef7-4ad0-a0de-2492af23c2a4)

2. **Himnario**: Contiene una imagen de fondo y es la escena donde se mostrarán las letras del himnario.

![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/8ee3a737-ab3a-4a31-b409-9e9c8480c8c6)

## Paso 1: Importar el GUI

Comenzaremos por importar el GUI como un panel en **OBS Studio**.

1. Abre OBS Studio y haz clic en **Paneles > Paneles de Navegador Personalizados**.

![Importar GUI](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/86021c3b-6733-45ba-86e9-32b7bdc8aec8)

2. En la ventana emergente, nombra el panel como **Himnario Adventista Broadcast** y utiliza la URL https://himnario-adventista-broadcast.vercel.app/. Luego, haz clic en el botón **Cerrar**.

![Ventana de Configuración](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/39465004-d961-4549-8cd3-e10afc584ccb)

3. Se abrirá una nueva ventana; arrástrala a la ubicación deseada en OBS Studio.

https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/1bdf2cfc-8927-4ea3-aa35-d5853d116256

## Paso 2: Configurar el Servidor WebSocket

Antes de continuar, sigue la guía para [Activar el servidor WebSocket de OBS Studio](https://github.com/jhormanrus/himnario-adventista-broadcast?tab=readme-ov-file#configuraci%C3%B3n-b%C3%A1sica) para conectar OBS Studio con el GUI.

## Paso 3: Crear Fuentes

Ahora, con la ayuda del GUI, crearemos [las 4 fuentes necesarias](https://github.com/jhormanrus/himnario-adventista-broadcast?tab=readme-ov-file#configuraci%C3%B3n-b%C3%A1sica) para el correcto funcionamiento del GUI.

1. Conecta el GUI con **OBS Studio** haciendo clic en el botón **Desconectado**.

![Conectar GUI](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/9135ea25-5b75-4fd2-9d5b-80e75c9662de)
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/3d49a9dc-cbc2-4782-8820-387c4f5d915e)

2. Si la conexión es exitosa, el botón cambiará a **Conectado**, y aparecerá una ventana en el GUI con los recursos faltantes.

![Recursos Faltantes](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/1a7d9b96-4e13-4933-9266-e214ae77d68c)

3. Haz clic en el botón **Crear Recursos** para crear los recursos faltantes. Cuando lo hagas, notarás que se han creado nuevas fuentes en la escena **Himnario**.

![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/bb043332-4021-45f9-a182-c39afbe4a1df)

> ❕ Si ves un mensaje que dice **Este nombre ya está en uso**, significa que la fuente ya existe en otra escena.

## Paso 4: Configurar la GUI

Lo que haremos ahora es configurar la GUI, en este caso necesitamos que, al buscar un himno, se reproduzca la música automáticamente y se cambie a la escena **Himnario**, además de que los versos se auto conduzcan y, cuando la música finalice, se cambie a la escena **Portada**.

1. Abre la GUI y haz clic en el icono de la tuerca para abrir la ventana de configuración.

![Configurar GUI](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/fcd67ab5-7e8d-4863-93df-27e94363032e)

2. Modifica las siguientes opciones:
   - **Al buscar > Autoreproducir música:** Activa esta opción para reproducir la música automáticamente al buscar un himno.
   - **Al buscar > Autoconducir versos:** Activa esta opción para mostrar los versos a medida que avanza la música del himno.
   - **Al buscar > Cambiar a escena de himno:** Activa esta opción para cambiar automáticamente a la escena del himno al buscar un himno.
   - **Escena de himno:** La escena **Himnario** ya viene seleccionada por defecto.
   - **Al terminar la música > Cambiar a escena:** Selecciona la escena **Portada** para cambiar automáticamente después de que termine la música del himno.

![Configuración de GUI](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/c868cc6e-05b4-4825-9a0f-0b442f229216)

3. En la parte inferior de la ventana, haz clic en **Guardar y Cerrar**.

![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/f7ada860-da6a-4dbc-b448-030befe1f536)

## Paso 5: Personalizar las Fuentes

Para personalizar las fuentes en la escena **Himnario**, busca un himno ingresando su número y haz clic en el botón **Buscar** (ícono de lupa).

![Buscar Himno](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/365b5f46-2cd0-41e7-9b9b-9d15abd5baf2)

La configuración aplicada hará que la escena cambie automáticamente, se reproduzca la música y las fuentes en la escena **Himnario** se llenen de contenido.

> ❕Ten en cuenta que algunas fuentes estarán visibles y otras no debido a la función de **Autoconducir**.

¡Ahora puedes personalizar la apariencia de las fuentes para que se vean a tu gusto! Aquí te dejo un corto video de ejemplo para que puedas guiarte.

https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/5c4fa49e-aac2-48cf-9dd6-60331cace4e4

## Paso 6: Probar con distintos himnos

Finalmente, te recomendamos probar con distintos himnos para asegurarte de que la configuración de las fuentes quede perfecta.

https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/9ec9990e-d90b-409a-8abd-22e5a2288092