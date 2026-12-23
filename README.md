# Reconquista TD 3D

**Defensa de torres en la península ibérica medieval · Windows x64 · En español · Gratis**

[**Descargar para Windows (ZIP, 163 MiB)**](https://github.com/javieratomic/reconquista-3d/releases/download/v0.1.0-alpha.1/ReconquistaTD-3D-Windows-x64.zip) · [Notas de la primera alfa](https://github.com/javieratomic/reconquista-3d/releases/tag/v0.1.0-alpha.1) · [Comunicar un problema](https://github.com/javieratomic/reconquista-3d/issues/new)

![Un elefante de guerra y su escolta avanzan bajo el fuego de las defensas de Granada](media/asedio-de-granada.jpg)

Una columna se acerca a la puerta de Granada. Los escuderos protegen al abanderado y, detrás, avanza un elefante de guerra. ¿Ordenas a las ballestas que apunten al mando, concentras el fuego en el elefante o esperas a que se agrupen en la curva para lanzar fuego griego?

**Reconquista TD 3D** es la edición para PC de [Reconquista TD](https://github.com/javieratomic/reconquista). Recorre **52 ciudades en cinco eras**, desde Oviedo hasta Granada. Elige a uno de cinco héroes, coloca tus defensas y especializa siete tipos de torre. Cuando termines una ciudad, vuelve con un decreto distinto o prueba cuánto aguantas en supervivencia sin fin.

## Cómo jugar

1. Descarga [`ReconquistaTD-3D-Windows-x64.zip`](https://github.com/javieratomic/reconquista-3d/releases/download/v0.1.0-alpha.1/ReconquistaTD-3D-Windows-x64.zip) y extrae **todo el ZIP** en una carpeta.
2. Abre `ReconquistaTD-3D.exe`. Deja `ReconquistaTD-3D.pck` a su lado: contiene los datos que necesita el juego. No hace falta instalar Godot ni crear una cuenta.
3. En **Iniciar campaña**, elige a tu héroe y colócalo gratis en un círculo libre. Construye tus primeras torres y pulsa **Intro** para dar paso a la oleada.

Esta primera versión alfa para Windows de 64 bits **no tiene firma digital**. El ZIP incluye la guía `PC3D.md`, las condiciones de uso y los créditos. El progreso se guarda por separado en `%APPDATA%\ReconquistaTD-3D\`. No se importan las partidas de móvil ni las de la edición 2D de Windows.

> **Para jugar, descarga el ZIP de Windows.** Los archivos «Source code» que genera GitHub y la opción «Code → Download ZIP» contienen únicamente este README y las capturas. El código del juego es privado.

## Qué cambia respecto al móvil

La campaña conserva su recorrido y las decisiones de defensa. En PC puedes pasar de dirigir toda la batalla sobre el mapa a ver cómo una dotación carga el siguiente disparo.

| | Edición móvil | Edición 3D para PC |
| :--- | :--- | :--- |
| Campo de batalla | Tablero 2D y control táctil. | Cámara libre con giro, inclinación y zoom. Salta del minimapa a la puerta de la ciudad. |
| Mando | Botones y paneles adaptados a la pantalla táctil. | Teclado, ratón y vista táctica en pausa para comparar coberturas, revisar rutas y cambiar prioridades de tiro. |
| Torres | Sprites y mejoras por ramas. | Modelos giratorios en el taller, piezas que cambian al mejorar y dotaciones que recargan las máquinas. |
| Combate | Animaciones y efectos sobre el tablero. | Munición distinta para las 14 especializaciones, flechas que se clavan en los escudos y armaduras que pierden placas. |
| Entorno | Mapas ilustrados por bioma. | Relieve, puertos, campos de cultivo, aldeanos que buscan refugio y ciudades iluminadas con antorchas. |
| Rendimiento | Ajustes para dispositivos móviles. | Perfiles Rendimiento, Equilibrado y Ultra. El modo automático mide el equipo y ajusta la calidad según el objetivo de FPS elegido. |

## De la campaña a la batalla

| Mapa de campaña | Selección de héroe |
| :---: | :---: |
| [![Sevilla en el mapa de campaña y su maqueta](media/campana.jpg)](media/campana.jpg) | [![Don Pelayo y los otros cuatro héroes de la campaña](media/heroes.jpg)](media/heroes.jpg) |
| **Defensa de Granada** | **Vista táctica** |
| [![Primera oleada de Granada con el minimapa y los accesos a las torres](media/defensa.jpg)](media/defensa.jpg) | [![Cobertura de las cinco rutas y prioridades de las defensas](media/tactica.jpg)](media/tactica.jpg) |

**¿Dónde colocarías la próxima torre?** Pulsa **Tab** para detener la batalla. Consulta qué tramo queda sin cubrir y selecciona una defensa para ver a quién dispararía. Si la escolta bloquea el tiro al abanderado, busca un flanco o especializa una ballesta en munición perforante.

## El taller de asedio

Al mejorar una catapulta puedes ganar alcance o elegir fuego griego para quemar al grupo que acaba de entrar en la curva. La elección es permanente para esa torre. La dotación también gana experiencia al dar el golpe final, pero su veteranía no se traslada a la siguiente batalla.

![El taller compara el alcance del trebuchet ligero y el daño por fuego de la catapulta](media/taller.jpg)

| Fuego griego en vuelo | Impacto de artillería incendiaria |
| :---: | :---: |
| [![Carga de arcilla en vuelo sobre el valle](media/fuego-griego.jpg)](media/fuego-griego.jpg) | [![Llamas y fragmentos en el camino tras un disparo de artillería](media/impacto.jpg)](media/impacto.jpg) |

## Tres lugares, tres defensas

| Santander · La costa | Jaca · Invierno | Granada · Anochecer |
| :---: | :---: | :---: |
| [![Puerto y barcos junto a la costa de Santander](media/santander.jpg)](media/santander.jpg) | [![Casas y fortaleza de Jaca bajo la nieve](media/jaca.jpg)](media/jaca.jpg) | [![Recinto amurallado de Granada al caer la noche](media/granada.jpg)](media/granada.jpg) |

*Capturas del juego en PC. La portada y los primeros planos de munición se prepararon dentro del motor con la interfaz oculta. Pulsa en las miniaturas para ampliarlas.*

<details>
<summary><strong>Controles de PC</strong></summary>

| Acción | Control |
| :--- | :--- |
| Mover la cámara | **W A S D** o arrastrar con el botón central |
| Girar e inclinar | **Q / E** o arrastrar con el botón derecho |
| Acercar o alejar | Rueda del ratón |
| Ver la ciudadela / volver al tablero | **C** / **R** |
| Elegir y colocar una torre | **1** a **7** y clic izquierdo |
| Iniciar el asedio / activar la habilidad del héroe | **Intro** / **H** |
| Abrir el taller / cambiar prioridad de tiro | **T** / **P** |
| Vista táctica / próxima oleada / inteligencia enemiga | **Tab** / **V** / **I** |
| Pausar / cambiar la velocidad | **Espacio** / **F** |
| Practicar las órdenes de combate | **F1** |
| Pantalla completa | **F11** |

</details>

## Comunidad y permisos

Si encuentras un fallo, [abre una incidencia](https://github.com/javieratomic/reconquista-3d/issues/new) e indica la versión, la ciudad, la oleada y cómo reproducirlo. Una captura y el modelo de tu gráfica ayudan si se trata de un problema visual.

© 2026 javieratomic. Puedes jugar gratis para uso personal y no comercial y compartir el paquete oficial sin modificar, con sus avisos. Para modificar o monetizar el juego, solicita autorización previa por escrito a [@jatomic007](https://twitter.com/jatomic007) o mediante una [issue](https://github.com/javieratomic/reconquista-3d/issues/new). Consulta las condiciones completas en `LICENSE.txt` y los créditos en `THIRD_PARTY_NOTICES.md` dentro del ZIP.
