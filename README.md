# Proyectos de Scratch del Grupo B

En este repositorio se recopilan los proyectos individuales realizados en **Scratch** por los integrantes del Grupo B para la actividad del Bloque P2. 

En los siguientes apartados encontrarás cada uno de los juegos con su información correspondiente: una breve explicación de qué es y para qué sirve, los controles del programa, posibles mejoras futuras y el enlace directo al proyecto en la plataforma online de Scratch.

## Integrantes del grupo

* Patricia Rueda
* Fabio Rodríguez
* Sandra Vaquerizo

---

## Juego 1: Supervivencia en la UVa (Fabio Rodríguez)

* **Autor:** Fabio Rodríguez
* **Enlace al proyecto:** [Supervivencia en la UVa en Scratch](https://scratch.mit.edu/projects/1447524186)

### Capturas del juego

| Portada | Pantalla de juego | Game Over |
| :---: | :---: | :---: |
| ![Portada](imagenes_fabio/01_portada.png) | ![Juego](imagenes_fabio/02_juego.png) | ![Game Over](imagenes_fabio/03_gameover.png) |

### Descripción y objetivo

**Supervivencia en la UVa** es un videojuego arcade de habilidad y reflejos ambientado en el hall del Campus María Zambrano de la Universidad de Valladolid. Sirve como herramienta lúdica y temática sobre la vida universitaria, donde el objetivo del jugador es acumular la mayor cantidad posible de créditos **ECTS** antes de agotar sus tres convocatorias disponibles.

### Controles y reglas básicas

* **Iniciar / Reiniciar partida:** Haz clic con el ratón sobre el botón **JUGAR** en la pantalla de inicio o tras finalizar una partida.
* **Mover la mochila:** Usa las teclas **Flecha izquierda (`←`)** y **Flecha derecha (`→`)** para desplazarte horizontalmente por la parte inferior de la pantalla.
* **Reglas:**
  * Empiezas cada partida con **0 ECTS** y **3 Convocatorias**.
  * Recoger objetos académicos suma puntos en el marcador de **ECTS**.
  * Tocar un suspenso resta **1 convocatoria**; al llegar a **0 convocatorias**, termina la partida.

### Elementos del juego

| Nombre | Imagen | Función |
| :--- | :---: | :--- |
| **Mochila** | <img src="imagenes_fabio/mochila.png" width="55" alt="Mochila"> | Personaje controlado por el jugador para recoger los recursos académicos y esquivar los suspensos. |
| **Crédito ECTS** | <img src="imagenes_fabio/credito.png" width="55" alt="Crédito ECTS"> | Objeto principal que cae de forma continua; suma **+1 ECTS** al recogerlo. |
| **Café** | <img src="imagenes_fabio/cafe.png" width="55" alt="Café"> | Objeto de aparición poco frecuente y caída rápida; suma **+2 ECTS** al recogerlo. |
| **Matrícula de Honor** | <img src="imagenes_fabio/birrete.png" width="55" alt="Matrícula de Honor"> | Bonus especial de aparición muy poco frecuente y caída muy rápida; suma **+5 ECTS** al recogerlo. |
| **Suspenso** | <img src="imagenes_fabio/suspenso.png" width="55" alt="Suspenso"> | Obstáculo que cae desde la parte superior; resta **1 convocatoria** al entrar en contacto con la mochila. |

### Posibles mejoras futuras
* **Sistema de niveles por cursos académicos:** Incorporar diferentes fondos que indiquen el nivel y curso del grado (a razón de 60 créditos por curso). Al alcanzar los 60 ECTS se cambiaría al fondo de 2.º curso (Nivel 2), aumentando la dificultad con mayor velocidad de caída y una mayor cantidad o frecuencia de suspensos.
* **Marcador de récord histórico:** Añadir una clasificación mediante variables en la nube (*Cloud Variables*) para registrar la máxima puntuación alcanzada y competir por el mejor expediente.
