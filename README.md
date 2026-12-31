# Memory

Juego familiar, que desafía la memoria visual, donde encontrar pares de cartas coincidentes. Es el clásico juego de mesa "memorama", "memorice" o "memory", con tres niveles de dificultad.

El objetivo del proyecto es construir una base sólida, mantenible y fácilmente desplegable en Github Pages, priorizando una arquitectura clara y escalable frente a la complejidad funcional.


## 📈 Versión 1.0.0
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000) ![HTML](https://img.shields.io/badge/HTML-%23E34F26.svg?logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-639?logo=css&logoColor=fff)

Esta es una versión estable del proyecto, desarrollada únicamente con tecnologías Front-End nativas: JavaScript, HTML y CSS.

La aplicación está hecha sin *frameworks* ni dependencias externas y no necesita procesos de compilación ni conexión a Internet.

Actualmente el contenido de las cartas sólo muestra letras mayúsculas del alfabeto inglés, es decir, hay hasta 26 letras sin la eñe.

### Reglas de puntuación 📋

De momento, la puntuación sólo se basa en la relación de aciertos frente a intentos.

- Los errores no restan puntos.
- Las rachas no tienen bonus.
- El tiempo total no influye.

### Funcionalidades pendientes 🧾

Algunas mejoras futuras, para implementar en versiones posteriores, podrían ser:

- Persistencia de puntuaciones.
- Ranking histórico de jugadores.
- Variedad de temáticas de cartas.
- Incluir imágenes en el contenido.
- Confetti al completar las partidas.
- Partidas multijugador por turnos.
- Torneos entre varios jugadores.
- Sonidos en las transiciones.
- Animaciones avanzadas.
- Estadísticas detalladas.
- Medición del tiempo.
- Modo contrarreloj.


## 🎮 Jugar *online*
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-121013?logo=github&logoColor=white)

Gracias al despliegue en GitHub Pages, se puede jugar aquí:

👉 https://almagarinos.github.io/memory/ 👈


## 💻 Instalación local

![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=fff)

### Clonar repositorio ⬇️

Si se tiene instalado [Git](https://git-scm.com/), sólo hay que usar los siguientes comandos en un terminal, dentro de la ruta del directorio donde se quiera descargar el juego:
```bash
git clone https://github.com/almagarinos/memory   # Descarga el proyecto
memory\index.html                 # Ejecuta el juego en un navegador web
```

### Descargar fichero 🗂️
Se puede obtener todo el proyecto comprimido en [este ZIP](https://github.com/almagarinos/memory/archive/refs/heads/main.zip). Descomprímase su contenido dentro del directorio donde se quiera ubicar el juego, para luego abrir el archivo **index.html** en un navegador web.


## 📂 Estructura del proyecto

```bash
memory/
│
├── assets/
│   │
│   ├── css/                    # Estilos propios de la aplicación
│   │   └── styles.css
│   │
│   ├── icon/                   # Archivos de favicon, de https://favicon.io/
│   │   └── ...
│   │
│   ├── img/                    # Capturas de pantalla para documentación en README
│   │   └── ...
│   │
│   └── js/                     # Archivos de lógica separando responsabilidades
│       ├── app.js
│       ├── cards.js
│       ├── scoreboard.js
│       ├── state.js
│       └── ui.js
│
├── LICENSE.md                  # Archivo de licencia MIT en formato Markdown
│
├── README.md                   # Archivo "Léeme" del proyecto en Markdown
│
└── index.html                  # Punto de entrada de la aplicación
```


## 🕹️ Dinámica del juego

El flujo de la aplicación se repite cíclicamente y consiste en el siguiente:

```text
    ┌───────────────┐
    │ Elegir nivel  │
┌───┤ de dificultad ├─── ◄────────┐
▲   └───────┬───────┘        ┌────┴─────┐
│           ▼                │ Cancelar │
│   ┌───────────────┐        └────┬─────┘
│   │ Jugar partida ├────────► ───┘
▲   │ en ese nivel  ├─── ◄────────┐
│   └───────┬───────┘        ┌────┴─────┐
│           ▼                │ Repetir  │
│   ┌───────────────┐        └────┬─────┘
▲   │ Nivel ganado  ├────────► ───┘
│   └───────┬───────┘
│           ▼
│   ┌───────────────┐
└───┤ Volver a menú │
    └───────────────┘
```


### Niveles de dificultad 📊

En cualquier momento se puede cancelar la partida actual y elegir nuevamente el nivel.

| Dificultad | Pares | Cartas | Matriz |
|------------|-------|--------|--------|
| Fácil      |     6 |     12 |  4 x 3 |
| Media      |    12 |     24 |  6 x 4 |
| Difícil    |    20 |     40 |  8 x 5 |

### Sistema de puntuación 🏅

Se basa en la precisión y se calcula únicamente según el porcentaje de pares de cartas coincidentes frente a los pares de cartas volteadas.

```text
Puntuación = (aciertos / intentos) * 100 %
```

Por ejemplo, escogiendo el nivel fácil, se pueden obtener distintas puntuaciones, más elevadas cuanto menor sea el número de intentos:

- 6 aciertos / 15 intentos = 40 %
- 6 aciertos / 12 intentos = 50 %
- 6 aciertos / 10 intentos = 60 %


## ⛔ Evitar trampas

En el fichero **styles.css** es fundamental la siguiente declaración, que evita las trampas al seleccionar, copiar contenido o arrastrar pulsadas las cartas ocultas, es decir, las que aún están sin voltear:

```CSS
.card:not(.card-flipped) .card-front * {
    visibility: hidden;
}
```

Si faltase esa declaración, se podría identificar fácilmente el contenido oculto antes de voltear las cartas, aunque se viese de manera invertida antes del giro de 180º, debido a esta otra declaración anterior:

```CSS
.card-front {
    /* ... */
    transform: rotateY(180deg);
    /* ... */
}
```

A continuación se simula esa situación no deseada, paso a paso, donde se ve el efecto de arrastrar el texto seleccionado, incluyendo el contenido de un par ya encontrado, del menú superior y del botón inferior:

| ➕ Selección y arrastre en *desktop* 🖥️ |
|----------------------------------------|
| <img src="assets/img/D1.jpeg">         |
| <img src="assets/img/D2.jpeg">         |
| <img src="assets/img/D3.jpeg">         |

| 🖐 Ídem en *mobile* 📱          | 🖐 Ídem en *mobile* 📱          | 🖐 Ídem en *mobile* 📱          |
|--------------------------------|--------------------------------|--------------------------------|
| <img src="assets/img/M1.jpeg"> | <img src="assets/img/M2.jpeg"> | <img src="assets/img/M3.jpeg"> |