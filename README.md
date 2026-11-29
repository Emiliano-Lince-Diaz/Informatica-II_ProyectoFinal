# Informatica-II_ProyectoFinal


**Juego de aventura 2D desarrollado en C++ y Qt Creator.**


El videojuego recrea la histórica travesía de Kapax, quien debía nadar por el río Magdalena desde el Huila hasta el Caribe. El jugador deberá superar corrientes, obstáculos y enemigos durante dos niveles llenos de acción.


Proyecto desarrollado para la asignatura **Informática II**, con énfasis en **Programación Orientada a Objetos**, **memoria dinámica**, **interfaces gráficas con Qt** y **buenas prácticas de diseño modular**.



## Contenido


- [Descripción](#descripci%C3%B3n)
- [Características](#caracter%C3%ADsticas)
- [Niveles](#niveles)
- [Controles](#controles)
- [Capturas](#capturas)
- [Arquitectura](#arquitectura)
- [Tecnologías](#tecnolog%C3%ADas)
- [Requisitos](#requisitos)
- [Compilación y ejecución](#compilaci%C3%B3n-y-ejecuci%C3%B3n)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Integrantes](#integrantes)
- [Videos](#videos)



## Descripción


El jugador controla a **Kapax**, quien emprende una travesía por el río Magdalena. Durante el recorrido deberá:


- Evitar enemigos y trampas.
- Aprovechar regalos y mejoras temporales.
- Cuidar su salud y sus vidas.
- Adaptarse a los cambios del escenario.
- Superar los desafíos de cada nivel.
- Alcanzar el objetivo dentro del tiempo establecido.


El juego combina mecánicas de movimiento, salto, combate, plataformas y obstáculos ambientales.



## Características


- Interfaz gráfica desarrollada con **Qt**.
- Motor de juego implementado en **C++17**.
- Animaciones mediante sprites.
- Sistema de vidas y salud.
- Sistema de dificultad.
- Temporizador de nivel.
- Escenarios diferentes.
- Obstáculos y trampas.
- Enemigos con comportamientos independientes.
- Gifts o mejoras temporales.
- Sistema de colisiones.
- Efectos físicos como fricción y viscosidad.
- Animación de personajes y escenarios.
- Música y efectos de sonido.
- Menús y pantalla de introducción.



## Niveles


### Nivel 1: La Ribera


En la primera etapa, Kapax debe avanzar por una zona ribereña llena de plataformas y peligros.


En este nivel podrá encontrarse con:


- Plataformas.
- Mono lanzador.
- Gifts para mejorar sus habilidades.
- Obstáculos naturales.
- Trampas del entorno.


### Nivel 2: Nadando el Magdalena


El segundo nivel representa el recorrido de Kapax por el río Magdalena.


Se desarrolla desde una perspectiva cenital, mostrando a Kapax nadando contra una corriente cada vez más fuerte.


Incluye:


- Corriente del río.
- Troncos flotantes.
- Remolinos.
- Zonas de lodo.
- Lanzamientos desde las orillas.
- Un ambiente que se vuelve más difícil con el paso del tiempo.



## Controles












































| Acción | Tecla |
| --- | --- |
| Moverse a la izquierda | `A` o `←` |
| Moverse a la derecha | `D` o `→` |
| Saltar | `W`, `Espacio` o `↑` |
| Consumir gift | `G` |
| Pausar el juego | `P` |
| Activar o desactivar el sonido | `X` |
| Reiniciar nivel | `R` |
| Iniciar o continuar | `Enter` |



Los controles pueden variar ligeramente según la versión o la configuración del ejecutable.


## Capturas


Agrega aquí las imágenes del menú principal, los personajes, las animaciones y los dos niveles:


```markdown
<p align="center">
  <img src="capturas/menu_principal.png" width="700">
</p>

<p align="center">
  <img src="capturas/nivel_1.png" width="700">
</p>

<p align="center">
  <img src="capturas/nivel_2.png" width="700">
</p>
```



## Arquitectura


El proyecto está organizado siguiendo principios de Programación Orientada a Objetos y separación de responsabilidades.


### Clases principales


- `Entidad`: representa los elementos básicos del juego.
- `Personaje`: controla al jugador Kapax.
- `Enemigo`: clase base de los enemigos.
- `Trampa`: representa los obstáculos que afectan al jugador.
- `Nivel`: administra la información común a los niveles.
- `NivelRibera`: implementa el primer nivel.
- `NivelRio`: implementa el nivel del río Magdalena.
- `Juego`: coordina el estado general de la partida.
- `MainWindow`: administra la interfaz gráfica con Qt.
- `ModeloFisico`: base para los modelos físicos.
- `Dificultad`: controla los parámetros de dificultad.
- `GestorAudio`: administra la reproducción de música y efectos.


### Relaciones principales


- `Personaje`, `Enemigo`, `Gift` y `Proyectil` derivan de `Entidad`.
- `Friccion`, `Viscosidad`, `Vortice` y `MovimientoParabolico` derivan de `ModeloFisico`.
- `NivelRibera` y `NivelRio` derivan de `Nivel`.
- `Lodazal`, `Remolino`, `Vibora`, `Resbaladero` y `TroncoFlotante` derivan de `Trampa`.
- `GiftFortachon` y `GiftSaltarin` derivan de `Gift`.
- `MainWindow` utiliza `Juego` para representar y actualizar la escena.



## Tecnologías


- C++17
- Qt 6
- Qt Creator
- Qt Widgets
- Qt Multimedia
- QGraphicsView y QGraphicsScene
- QResource para integración de sprites
- Archivos `.pro` de qmake
- QMake
- MinGW



## Requisitos


Para ejecutar o modificar el proyecto se necesita:


- Qt Creator
- Qt 6
- Compilador compatible con C++17
- Kit de escritorio MinGW de Qt
- Windows recomendado para ejecutar la distribución publicada



## Compilación y ejecución


### Usando Qt Creator


1. Instalar Qt Creator con un kit de escritorio Qt 6.
2. Abrir el archivo `Juego_Info.pro`.
3. Seleccionar el kit `Desktop Qt 6.x.x MinGW 64-bit`.
4. Configurar el proyecto.
5. Ejecutar el programa con el botón **Run** o con `Ctrl + R`.


### Compilación por consola


Desde una ubicación donde estén disponibles las herramientas de Qt:


```bat
qmake Juego_Info.pro
mingw32-make -j
```


El ejecutable generado deberá ejecutarse junto con sus dependencias de Qt y los recursos necesarios.



## Estructura del proyecto


```text
Codigo/
├── 27_11_V2/
│   ├── Accion.cpp / Accion.h
│   ├── AgenteLanzador.cpp / AgenteLanzador.h
│   ├── Aprendizaje.cpp / Aprendizaje.h
│   ├── Cazador.cpp / Cazador.h
│   ├── Entidad.cpp / Entidad.h
│   ├── Juego.cpp / Juego.h
│   ├── MainWindow.cpp / MainWindow.h
│   ├── Nivel.cpp / Nivel.h
│   ├── NivelRibera.cpp / NivelRibera.h
│   ├── NivelRio.cpp / NivelRio.h
│   ├── Personaje.cpp / Personaje.h
│   ├── ModeloFisico.cpp / ModeloFisico.h
│   ├── Sprites.qrc
│   ├── Juego_Info.pro
│   └── Distribucion/
└── README.md
```



## Integrantes


- **Emiliano De Jesús Lince Díaz**
- **Esteban Garces Atehortúa**


Estudiantes de Ingeniería Electrónica de la Universidad de Antioquia.



## Videos


### Presentación del proyecto


[](https://youtu.be/kmXmvNV5PM8)


https://youtu.be/kmXmvNV5PM8


### Tráiler del videojuego


[](https://youtu.be/uUZGNInNbDQ)


https://youtu.be/uUZGNInNbDQ



## Licencia


Este proyecto fue desarrollado con fines académicos para la Universidad de Antioquia.
