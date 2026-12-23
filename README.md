# 🐾 Detallito

**Detallito** es una pequeña experiencia web interactiva tipo cuento o tarjeta animada protagonizada por gatitos. Combina ilustraciones con efecto de trazo tembloroso (estilo *Yoshi's Island*), animaciones suaves, música de fondo con entrada progresiva (*fade-in*) y efectos de sonido sintetizados en tiempo real.

---

## 🚀 Cómo ejecutar el proyecto

El proyecto utiliza módulos ES (`type="module"`) y carga recursos locales, por lo que necesita un servidor HTTP local para funcionar correctamente.

### Opción 1: Script de inicio rápido (Windows)
Haz doble clic en `iniciar.bat` para levantar el servidor local automáticamente.

### Opción 2: Con Node.js desde la terminal
```bash
node server.js
```
Luego abre tu navegador en:
```text
http://localhost:3000
```

> **Nota:** `server.js` usa únicamente módulos nativos de Node.js (`http`, `fs`, `path`, `url`), por lo que no requiere `npm install`.

---

## 📁 Estructura del proyecto

```text
Detallito/
├── index.html          # Estructura principal, filtro SVG y carga de módulos
├── server.js           # Servidor HTTP estático local en el puerto 3000
├── iniciar.bat         # Lanzador rápido para Windows
├── css/
│   ├── theme.css       # Variables de color, tipografías y tema visual
│   ├── animations.css  # Animaciones (squash-in, pencil-shake, partículas, etc.)
│   └── style.css       # Maquetación de la tarjeta, escenario, botones y overlay
├── js/
│   ├── main.js         # Punto de entrada: inicializa motores y eventos de UI/teclado
│   ├── scenes.js       # Configuración de escenas y pantalla de bienvenida
│   ├── storyEngine.js  # Motor que renderiza escenas, progreso y celebraciones
│   └── audioManager.js # Música de fondo (BGM) y sintetizador de efectos (SFX)
├── img/                # Ilustraciones de los gatitos (PNG)
└── sounds/             # Pistas de música de fondo (MP3)
```

---

## 🏗️ Arquitectura

El proyecto sigue una arquitectura modular sencilla sin dependencias externas:

1. **`index.html`**:
   - Carga las fuentes de Google Fonts (`Gaegu` y `Quicksand`) y las hojas de estilo (`theme.css`, `animations.css`, `style.css`).
   - Define el filtro SVG `#yoshi-boil` (`feTurbulence` + `feDisplacementMap`) que da el efecto de trazo animado a las ilustraciones.
   - Contiene la pantalla de bienvenida (`#welcome-overlay`), la tarjeta de la historia (`.story-card`) y el botón flotante de música (`#music-toggle`).

2. **`js/main.js`** *(Orquestador)*:
   - Instancia `AudioManager` y `StoryEngine`.
   - Aplica `welcomeConfig` a la pantalla inicial.
   - Desbloquea el audio tras el primer clic del usuario y gestiona la navegación por botones (`#btn-next`, `#btn-prev`) y teclado (`ArrowRight`, `Space`, `ArrowLeft`).

3. **`js/storyEngine.js`** *(Motor de escenas)*:
   - Mantiene el índice de la escena actual (`currentIndex`).
   - Actualiza la imagen, textos, barra de progreso (`.progress-dot`) y botones.
   - Dispara efectos de sonido (`audio.playSfx`), animaciones CSS (`squash-in`, `text-appear`) y lluvia de corazones cuando `celebration: true`.

4. **`js/audioManager.js`** *(Audio)*:
   - Reproduce la música de fondo en bucle con *fade-in* suave usando `<audio>`.
   - Genera efectos de sonido (`pop`, `boing`, `meow`, `sparkle`) con **Web Audio API** (sin latencia ni archivos extra).

5. **`js/scenes.js`** *(Datos/Contenido)*:
   - Separa el contenido de la lógica. Aquí viven `storyScenes` y `welcomeConfig`.

---

## ✍️ Cómo agregar o editar escenas

Abre `js/scenes.js` y edita el arreglo `storyScenes`. Cada objeto representa una escena:

```js
{
  id: 7,
  image: "img/cat-05.png",
  text: "¡Texto principal del gatito!",
  subtext: "Texto secundario opcional (o \"\" si no quieres mostrarlo)",
  buttonText: "Siguiente 🐾",
  sfx: "sparkle",
  celebration: false,
  yoshiWobble: true
}
```

### Propiedades disponibles
| Propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `number` | Identificador numérico de la escena. |
| `image` | `string` | Ruta relativa de la imagen dentro de `img/`. |
| `text` | `string` | Diálogo o mensaje principal. |
| `subtext` | `string \| null` | Texto secundario debajo del principal. Si es `""` o `null`, se oculta. |
| `buttonText` | `string` | Texto del botón para avanzar (por defecto `"Continuar 🐾"`). |
| `sfx` | `string` | Efecto de sonido al entrar a la escena: `'pop'`, `'boing'`, `'meow'`, `'sparkle'`. |
| `celebration` | `boolean` | Si es `true`, lanza una lluvia de corazones (ideal para la última escena). |
| `yoshiWobble` | `boolean` | Si es `true` (o no se define), aplica el filtro de trazo tembloroso. Pon `false` para desactivarlo. |

### Pantalla de bienvenida
En el mismo archivo `js/scenes.js`, puedes personalizar `welcomeConfig`:
```js
export const welcomeConfig = {
  title: "Tengo un detallito para ti",
  hint: "Sube el volumen y toca la pantalla para empezar",
  buttonText: "Abrir mensaje",
  welcomeImage: "img/cat-glasses.png"
};
```

---

## 🖼️ Cómo agregar imágenes

1. Coloca tus archivos de imagen (`.png`, `.jpg`, `.gif`, `.svg`) dentro de la carpeta `img/`.
2. Úsalos en `js/scenes.js` indicando la ruta, por ejemplo: `"img/mi-gatito.png"`.

---

## 🎵 Cómo agregar o cambiar audios

### 1. Cambiar la música de fondo (BGM)
1. Copia tu archivo `.mp3` (o `.wav`) dentro de la carpeta `sounds/`.
2. Abre `js/audioManager.js` y actualiza la propiedad `this.bgmSource` en el constructor:
   ```js
   this.bgmSource = "sounds/tu-nueva-cancion.mp3";
   ```
   *(El volumen objetivo se controla con `this.targetVolume = 0.5;` en el mismo constructor).*

### 2. Usar o agregar efectos de sonido (SFX)
Los efectos actuales (`pop`, `boing`, `meow`, `sparkle`) se generan por síntesis en `js/audioManager.js` dentro de `playSfx(type)`.

- **Para usar uno existente:** asigna `sfx: "meow"` (por ejemplo) en tu escena de `js/scenes.js`.
- **Para agregar un nuevo efecto sintetizado:** añade un nuevo `case` en `playSfx(type)` y su método `synthTuEfecto(t)` en `js/audioManager.js`.
- **Para usar un archivo de audio como SFX:** puedes instanciar `new Audio("sounds/tu-efecto.mp3").play()` dentro de un nuevo `case` en `playSfx(type)`.

---

## 🎨 Personalización visual

- **Colores y tipografías:** edita las variables CSS en `css/theme.css`.
- **Animaciones:** ajusta tiempos o keyframes en `css/animations.css`.
- **Diseño de la tarjeta y botones:** modifica `css/style.css`.
