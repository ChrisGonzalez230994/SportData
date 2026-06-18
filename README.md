# SportData

Página web que muestra estadísticas deportivas en vivo (ligas, partidos, posiciones, equipos) utilizando los **widgets oficiales de [API-SPORTS](https://api-sports.io/)**. Soporta múltiples deportes: fútbol, baseball, basketball, handball, hockey, rugby y volleyball.

## 🌐 Demo

Una vez publicado en GitHub Pages, la página estará disponible en:

```
https://<tu-usuario>.github.io/SportData/
```

## ✨ Características

- Selector de deporte desde la barra de navegación (fútbol, baseball, basketball, handball, hockey, rugby, volleyball).
- Listado de ligas, partidos, posiciones (standings) y detalle de equipo/partido.
- Diseño responsive con Bootstrap 5 (tema oscuro).
- Datos en tiempo real: los widgets se refrescan automáticamente cada 20 segundos.
- 100% frontend — no requiere backend ni build step.

## 🛠️ Tecnologías

- HTML5 / CSS3
- [Bootstrap 5.3.6](https://getbootstrap.com/)
- [API-SPORTS Widgets](https://api-sports.io/documentation/widgets) (`widgets.js` v3.1.0)

## 🚀 Cómo usarlo

### 1. Obtené tu propia API Key

Este proyecto usa los widgets de API-SPORTS, que requieren una key para funcionar. Cada persona que clone o use este proyecto **debe generar su propia key** (no reutilizar la que viene en el código de ejemplo):

1. Creá una cuenta gratuita en [api-sports.io](https://api-sports.io/) o [RapidAPI - API-Football](https://rapidapi.com/api-sports/api/api-football).
2. Copiá tu API Key desde el panel de tu cuenta.

> ⚠️ **Importante:** la key de los widgets queda visible en el código fuente (se ejecuta del lado del cliente), así que es esperado que sea pública. Aun así, **no uses la key de otra persona** ni la dejes hardcodeada si vas a subir el repo a un proyecto compartido — reemplazala por la tuya.

### 2. Configurá la key en el proyecto

Abrí `index.html` y reemplazá el valor de `data-key` en el widget de configuración por tu propia key:

```html
<api-sports-widget
  data-type="config"
  data-sport="football"
  data-key="TU_API_KEY_AQUI"
  data-lang="en"
  data-theme="grey"
  ...
></api-sports-widget>
```

### 3. Corré el proyecto localmente

Como es HTML/CSS estático, no necesitás instalar nada. Alcanza con:

- Abrir `index.html` directamente en el navegador, o
- Servirlo con una extensión como **Live Server** (VS Code), o
- Levantar un servidor simple:

```bash
python3 -m http.server 8080
```

Y luego visitar `http://localhost:8080`.

## 📦 Publicar en GitHub Pages

1. Subí el repositorio a GitHub.
2. Ingresá a **Settings → Pages**.
3. En **Source**, elegí la rama (`main`) y la carpeta raíz (`/`).
4. Guardá los cambios — GitHub te va a dar la URL pública en unos minutos.

> ℹ️ No es necesario configurar GitHub Actions ni ningún workflow de actualización: los widgets se conectan a la API directamente desde el navegador de cada visitante (`data-refresh="20"`), así que los datos se actualizan solos sin intervención del servidor.

## 📁 Estructura del proyecto

```
SportData/
├── index.html      # Estructura principal y configuración de los widgets
├── style.css        # Estilos personalizados (layout, sticky sidebars)
└── README.md
```

## 📝 Notas

- El selector de deporte en la navbar actualiza dinámicamente el atributo `data-sport` de cada widget y los vuelve a renderizar.
- Los contenedores `#standings-content`, `#team-content` y `#game-content` reciben contenido dinámico según la interacción del usuario con los widgets de ligas y partidos (targeting dinámico de API-SPORTS).
- Revisá la [documentación oficial de los widgets](https://api-sports.io/documentation/widgets) para ver todos los atributos `data-*` disponibles y personalizar el comportamiento.

## 📄 Licencia

Proyecto personal de [Christian González](https://github.com/ChrisGonzalez230994) — uso libre con fines de aprendizaje y portfolio.
