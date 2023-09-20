Para iniciar esta guía, imaginemos la siguiente situación:
Nos encontramos días previos al inicio de la **Semana Espiritual 2023**, es una campaña que se lleva a cabo anualmente en cada primavera en Perú.
La División Sudamericana ha puesto a disposición materiales multimedia para que puedan ser empleados por las iglesias.
En ese sentido contaremos con dos escenas preexistentes:
1. Inicio — Esta escena estará precargada con una imagen de fondo respecto a la campaña
2. Himnario Adventista — Estará vacía y es la escena que usaremos para configurar la GUI

![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/773f23d1-dd19-40ee-ab52-fd22753496e1)

Empezaremos por importar a modo de panel el GUI al OBS Studio haciendo clic en el menú Paneles > Paneles de navegador personalizados:
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/86021c3b-6733-45ba-86e9-32b7bdc8aec8)
En la siguiente ventana colocaremos de nombre Himnario Adventista Broadcast y la siguiente URL https://himnario-adventista-broadcast.vercel.app/ finalizando dando clic en Cerrar.
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/39465004-d961-4549-8cd3-e10afc584ccb)

Se abrirá una nueva ventana y esta la podrás arrastrar a la sección que más te guste en OBS Studio.
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/b502360c-a80e-4fdc-b5a1-da350392c26f)

Luego procederemos a crear [las 4 fuentes necesarias](https://github.com/jhormanrus/himnario-adventista-broadcast?tab=readme-ov-file#configuraci%C3%B3n-b%C3%A1sica) para el funcionamiento correcto de la GUI, todas ellas de tipo **Texto (GDI+)**.
Aún no es necesario personalizar las fuentes, lo haremos más adelante.
1. himno_numero — Esta fuente mostrará el número del himno
2. himno_titulo — Esta fuente mostrará el título del himno
3. verso_numero — Esta fuente mostrará el número del verso
4. verso_contenido — Esta fuente mostrará el contenido del verso
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/dd00f47f-d4f5-4907-a855-3aae99a5e4fe)

> Nota: Es necesario que se respete el nombre de las fuentes tal y como se indica en la guía

Como paso siguiente, te invito a leer la guía de cómo [Activar el servidor WebSocket de OBS Studio](https://github.com/jhormanrus/himnario-adventista-broadcast?tab=readme-ov-file#configuraci%C3%B3n-b%C3%A1sica). Esto es un requerimiento importante para poder conectar OBS Studio con la GUI.

Hasta este punto ya podremos conectar la GUI con OBS Studio simplemente dando clic en el botón Desconectado.
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/9135ea25-5b75-4fd2-9d5b-80e75c9662de)
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/3d49a9dc-cbc2-4782-8820-387c4f5d915e)
Si todo salió bien, el botón Desconectado cambiará a Conectado.

Lo que haremos ahora es configurar la GUI este caso específico, que será que cuando busquemos un himno se reproducirá la música automáticamente y se cambiará a la escena Himnario Adventista, además los versos se autoconducirán y cuando la música finalice entonces se cambiará a la escena Inicio.
Para ello daremos clic al botón con el ícono de tuerca que nos abrirá una pequeña ventana dentro de la GUI que principalmente estará totalmente desmarcada.
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/5a29db3a-3aad-49b5-b2b6-e1d434e09f72)

Lo que haremos será modificar las siguientes opciones:
1. Al buscar > Autoreproducir música — Esto permitirá que la música se autoreproduzca al buscar un himno
2. Al buscar > Autoconducir versos — Esto permitirá que los versos vayan mostrandose a medida que avance la música del himno
3. Al buscar > Cambiar a escena de himno — Esto permitirá que automáticamente se cambie a la escena del himno al buscar un himno
4. Escena de himno — Por defecto viene seleccionado la escena llamada Himnario, pero en este caso la escena del himno se llama Himnario Adventista por lo que seleccionaremos Himnario Adventista
5. Al terminar la música > Cambiar a escena — Esto permitirá que automáticamente se cambie a la escena que deseemos al terminar la música del himno por lo que en este caso seleccionaremos la escena Inicio
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/47c64a60-fa96-4684-84bd-842492851e86)

Finalizaremos esta parte yendo al final de la ventana y dándole clic al botón Guardar y cerrar
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/a520daa8-a26e-4837-beb7-ed13ef2043f2)

Ahora para que las fuentes que creamos en la escena Himnario Adventista empiecen a tener forma, buscaremos un himno poniendo un número y dándole clic al botón Buscar.
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/ef823557-f851-4303-ac36-f812745f7076)

Cuando lo hagas, los signos de que la configuración aplicada ha hecho efecto harán que la escena se cambie automáticamente, se reproducirá la música y verás que las fuentes de la escena Himnario Adventista se han llenado de contenido y que algunas fuentes están visibles y otras no.
> Nota: Cuando Autoconducir está activado, la GUI se encargará automáticamente de ocultar y mostrar las fuentes dependiendo del progreso del himno
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/00b43e1c-a341-413f-8139-2b22b0391720)
Ahora mismo la escena no se ve tan bonito, pero ahora nos pondremos manos a la obra en ello. Lo primero que haremos será colocar una imagen de fondo tal que quedaría así.
![image](https://github.com/jhormanrus/himnario-adventista-broadcast/assets/27701073/70a7f2dc-5a06-4cf9-ac9a-d15debd62555)
Ahora te mostraré unos ajustes para que el contenido de las fuentes s