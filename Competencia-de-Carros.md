# ****Tema: Competencia de Carros****

##  Objetivos:


•	Conocer el Funcionamiento de pilas-engine analizando detenidamente el manual que  proporciona, así  tendremos una idea de lo que vamos a realizar.


•	Utilizando las herramientas  de la biblioteca procedemos a crear tanto el arte de los personajes como el de los escenarios y de esta manera ir puliendo el juego  para lograr un trabajo practico.

•	Programar de forma adecuada empleando los conocimientos adquiridos durante clases, así mismo realizar un juego entendible y entretenido.


##  Marco Teórico


Un videojuego es una aplicación interactiva orientada al entretenimiento que, a través de ciertos mandos o controles, permite simular experiencias en la pantalla de un televisor, una computadora u otro dispositivo electrónico. 

Para la elaboración de mi videojuego utilice pilas-engine por lo que es una herramienta que  permite crear videojuegos y aprender a programar, está diseñada para todo tipo de usuarios  ya sean informáticos o no informáticos  y cuenta con el respaldo de docentes y profesionales especialistas en desarrollo de Software. Funciona sobre GNU/Linux y Windows.

Cabe recalcar que pilas-engine es una herramienta práctica y de fácil comprensión que cuenta con objetivos prediseñados para agilizar el desarrollo del programador y con una documentación completamente en español. Con la ayuda de esta herramienta, libros y fuentes de internet logre cumplir con los objetivos principales, obteniendo buenos resultados.

##  Desarrollo de la propuesta



Mi juego Competencia de carros lo realice valiéndome de consultas y ejemplos encontrados en la herramienta de “pilas-engine” y así mismo adecuándolo a mi gusto.
1.	Empecé llamando las librerías “import pilasengine”, “import random”, “pilas = pilasengine.iniciar ( )”, “pilas.fondos.Selva ( )”. La línea import pilasengine le dice a Python que use la librería pilas, La línea import random sirve para habilitar las funciones de generar objetos y valores aleatoriamente, La función pilas = pilasengine.iniciar ( ) prepara la ventana para empezar a usar pilas, la función pilas.fondos.Selva ( ) creamos el fondo para el menú principal. 

2.	Despues defini la funcion pilas.escenas.Normal() con esta linea quitamos el menú y empieza a correr el juego normalmente, seguidamente creamos variable globales para evitar problemas cuando  corra el juego.

3.	Luego defini al actor mono = pilas.actores.Mono(), esta linea construye al actor mono que tiene ya definido sus atributos y comportamientos este actor me sirve como plantilla para personalizar mis actores auto1 y auto2 que en mi juego cumplen como actores autos de carrera, despues use la linea  fondo = pilas.fondos.Fondo() esta funcion me permite cargar la imagen de fondo de mi juego.

4.	Despues cambie la posicion, escala de los actores mediante las propiedades x e y, obtendiendo auto_1 = pilas.actores.Nave(x=-250,y=-135) y auto_1.escala=0.15 esto lo hize con los dos actores que son auto 1 y auto 2.

5.	En el nivel uno defini la ubicación de los autos, ubicandolos de manera correcta e igual, seguidamente utilize dos variables que define la velocidad de cada uno de los autos.

6.	Luego utilice  pilas.utils.interpolar(auto_1,'x',x_1) esta interpolacion permite lograr movimientos de los actores de manera sencilla., Seguidamente utilice condiciones para poder definir cual es el ganador o a su vez si da un empate entre los dos autos.

7.	En el nivel dos se hace exactamente lo mismo , con la diferencia que los actores ya no saldran del punto de inicio de donde salieron en el nivel 1, sino volveran a competir volviendo al punto de inicio,ahí definimos si gana el auto 1, auto 2 o se da un empate entre ellos.

8.	Seguidamente utilice  la funcion def salir_ventana(): pilas.terminar() – esta linea nos permitirá salir del juego cuando querramos, después utilice un código que me permitira eliminar los objetos del juego y crear un menú con varias opciones (menú secundario).

9.	Finalmente  creamos el menú principal con los enlaces que nos llevan directo a la ejecución del juego o a su vez salir del juego.

##  Manual de Funcionamiento del juego


1.	El juego inicia presionando el boton nivel 1 

2.	En el nivel 1 los actores compiten y en la parte inferior esta un boton que dice regresar , esto nos permite regresar al menu y volver a jugar el nivel uno ya que puede ganar el auto rojo, el azul o a la vez se puede dar un empate entre los dos.

3.	Cuando se define el  ganador o si da un empate procedemos a jugar el nivel 2 .

4.	Para ir al siguiente nivel  presionamos el boton nivel 2.

5.	En el nivel 2 los actores retroceden al punto de inicio de donde partieron en el nivel uno. Es ahí donde se vuelve a dar una competencia por los dos actores.

6.	 El actor que llega primero al punto de inicio es el ganador o la vez puede dar un empate entre los actores,y de esta manera finaliza el juego.

##  Conclusiones


•	Con la realizacion de este juego en el Software pilas-engine he llegado a la conclusion que mediante la lectura e investigacion se puede realizar los programas de una forma mas facil y correcta.


•	Es importante destacar que pilas-engine es una herramienta que facilita a los usuarios aprender a programar facilitando el aprendizaje para desarrollar los programas que yo desee con la ayuda de ejemplos que nos brinda esta herramienta y dandole un toque personal.

## Anexos


![](https://lh3.googleusercontent.com/2DhZ6ZqYPTv-_08t9NMJGtOBOrf7kmf6JrH843x0F2_v1dpfLzH5kM0T5fcRdMQzsOjGGX3KxCPKc85S5Pq5dnD3vavlRdOCqKD9EDf_--C0dVHlSJCWIeFLvJzbOicM7fIKlWpXjDiI72674CYQsIA19Gxkj-uYXoKvlu50wFr0W2yNVgIUD222EABk6dWq6Etkf93RtFSbSD200G8MVGiVsquo3fS0wKcSibrUt2baUgJ2rOkYC3ZlSkzCGxkf4SfCx5rIfzAYIgbBl-0za-gXWP5jCyKE39LZEgzY-QraPy2lxmcfbYlHUw8l9vt-TVasHR85zsgS9UaxpQlnnh0mC78SIbq6YngXJHPjwzH5GQZjRJO0bXOdlniDCak9u7uyLBqdXzYsTFrsOQX1rghNM1kD-whMgzzXtzT8xy3072outQFxhxQHgCncCmkoq3Ewzvzys7WJuqft1oXMj17WgO2lPKAtE0oKwOqMexDWjx2e0SVFTFv9zzinQD16SEcLRV6aQsbEA6pazA2eGId8t_4YajfskqNvw8a_PsNnlNMW7DWRH70oNVQTNQ6JR2uNq32fiyDjJ7LJq1Mbrk1ktvGBPqXRoQi4Sv-gKYRxqpDiP8ri=w827-h529-no)
![](https://lh3.googleusercontent.com/ArF4Xo0u4XC0jb17tKgkz4jhsl3y2g2mnKNL8KDVO7P7poxH9uCQ9xs9XkqXAwe61KwLp7XdUVSX7aVRjwbcWCDUNhIVpgQCaz8zJlEmId72YdA6uRKRM7jYsAgASQMorZpnWItrpaMgp7wgTMsIGoXsjkn7SygFuo-pWJHx0UoXjPZ1X_VqY3PR-MYWMRROwC8GYbbYejZjK7wfC8rv-ilATwz82COiSWv8g6PGcB9Lk5xWwTSL1c15Jz5lazpSseLcHb1_6K7woEqIQKDitcyi4TrvKwkQu1k_qGvhXZgjX4hcuRyQ1vGNs3NKpw7s-ICLxvir4W1ZAkMpDiIggXuClkjjbbMhSkRxaZp7uOpUS-zlmaPEsTN0D1csPTxWpJKe8b2KjPu8ZKxsSyr42FQE-4uS1J-r5j4cNsJyRV_7e4ajuoUpv4306pzrOtyybPJA1Xo5WZtUg9ViX2VdNtORX7GldOz7izJSgu2xDPCCSUuvI9JqE8G5UeuLsO_UN12COv8vXbjy5dgyLXQ9NgimUS0B1KPUYfmYPROgR3Dkh-Isq9gB_ZN2YcAsR5Mbg_xyu5AsjVxWUgYD9mHpBoBl1dUGS2oDErixDub8393JJPREsDudT0tm=w812-h523-no)
![](https://lh3.googleusercontent.com/Znx7yGkNB2ejqqJUtlQV1D9KGMDhpkUuAoMFiVFDihT1-XmVZDhAseey4CQnwse6n8kacxayx-QYMrHhn7uK-Y5mA69hw3WiHIzKQvUB6zcA_NMFARho8ZUUClssQ6OVjNfdRrRyqQTL5bcz7CGqhflG7JCJW01l5genGHeSPePxFaK6d7cDN5hAeY4PZ0E-WQOaabW5iePC1ZO3l0aSlB75VTJqTmyEfC7WxyEEI86bAs9YUwHsNBPLc_z0ewzOYEz7cz7IKVJ3rW71JDswzqXBAtiZIKQSnmNfjq02tVS8gc_f7sTOnrj-niZyxuTyqSdNrrjOE3BS3KSTwN9bSdd46bqPgPeRaLFu4mSoQlDPMsPhrLUUKDpo-uHNxYlpKAetP4CfDxlYtigrAoFNOQHNl3UYNy5ER6LoFj2M-TaxMwWxDz0wDFVW1sFaN7NI05Mvq_ODS5oi1Ihubah2b97tOloT1gJ5o2Rn9jStPLTupE3cx1XMnP-riVzmFWJ5e3kAL8PeWrpNjoXkTs_4QIIlcH53t33fGdqhQXIh_Wvy8_1bk2kU7TU4Ap4t1sxiyq77K76_ecx3chjtmbB-tqZWNCCyWW2BBjYeHa6cqeLer6HhIo6EgnTO=w374-h288-no)
