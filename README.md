# Seminario ACOPI — Página de inscripción

Página de aterrizaje de un solo evento del **Centro Jurídico Internacional**.
Presenta el seminario, cuenta atrás hasta la fecha, incrusta el formulario de
inscripción y deja a mano el contacto por WhatsApp.

**Evento actual:** *Contratación laboral 2026 y visitas del Ministerio*
18 de febrero de 2026 · 08:00–12:00 · Fedarroz, Restrepo (Meta)

Es un sitio **estático**: no tiene servidor, ni base de datos, ni sesión. Las
inscripciones no se guardan aquí — las recoge un formulario de Google que va
incrustado en la página.

---

## Arranque rápido

```bash
npm install
npm run dev      # http://localhost:4321
```

| Comando | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo con recarga en caliente |
| `npm run build` | Genera el sitio estático en `dist/` |
| `npm run preview` | Sirve `dist/` para revisarlo antes de publicar |

No hace falta ninguna clave ni variable de entorno.

---

## Lo único que necesitas saber para cambiar el evento

Casi todo el contenido vive en **un solo objeto**, `eventData`, al principio de
[`src/pages/index.astro`](src/pages/index.astro):

```js
const eventData = {
  title:        "CONTRATACIÓN LABORAL 2026 Y VISITAS DEL MINISTERIO",
  date:         "18 de Febrero, 2026",
  subtitle:     "¿CÓMO ESTAR LISTOS? ...",
  location:     "Fedarroz Restrepo Meta",
  time:         "08:00 AM - 12:00 PM",
  formUrl:      "https://docs.google.com/forms/d/e/.../viewform?embedded=true",
  contactEmail: "comunicaciones@centrojuridicointernacional.com",
  contactPhone: "573002187347",
  year:         "2026",
  bannerImg:    "/fondo.webp",
  socialLinks:  [ ... ],
};
```

> ### ⚠️ Cuidado: la cuenta atrás NO lee de ahí
>
> La fecha del contador está escrita aparte, en
> [`src/components/Countdown.astro`](src/components/Countdown.astro):
>
> ```js
> const targetDate = new Date('2026-02-18T08:00:00').getTime();
> ```
>
> Si cambias `eventData.date` y te olvidas de esta línea, la página anunciará
> una fecha y el contador irá hacia otra. **Hay que cambiar las dos.**

El paso a paso completo para reutilizar la página está en
[docs/operacion.md](docs/operacion.md).

---

## Estructura

```
src/
├── pages/
│   └── index.astro          Única página. Aquí vive eventData.
├── layouts/
│   └── Layout.astro         Envoltorio HTML: <head>, fuentes, metadatos
├── components/
│   ├── Hero.astro           Título, fecha, lugar y hora
│   ├── RegistrationForm.astro   Incrusta el formulario de Google en un iframe
│   ├── Countdown.astro      Cuenta atrás (fecha propia, ver aviso de arriba)
│   ├── Highlights.astro     Temas que cubre el seminario
│   ├── Map.astro            Mapa del lugar
│   ├── Banner.astro         Imagen oficial del evento
│   ├── Background.astro     Fondo decorativo
│   ├── ScrollIndicator.astro    Pista para invitar a bajar
│   ├── WhatsAppButton.astro Botón flotante de contacto
│   └── Footer.astro         Correo y redes sociales
├── styles/
│   └── global.css           Estilos base y capa de Tailwind
└── public/
    └── fondo.webp           Pieza gráfica del evento
```

---

## Stack

| Pieza | Versión | Por qué |
|---|---|---|
| [Astro](https://astro.build) | 5.x | Genera HTML estático: la página carga rápido y se puede alojar en cualquier sitio |
| [Tailwind CSS](https://tailwindcss.com) | 4.x | Estilos sin archivos CSS sueltos por componente |

Sin React, sin base de datos y sin backend: para una página de un evento no
hacen falta, y así no hay nada que mantener corriendo.

---

## Documentación

| Documento | Para qué |
|---|---|
| [docs/arquitectura.md](docs/arquitectura.md) | Cómo está armado y por qué se decidió así |
| [docs/operacion.md](docs/operacion.md) | Reutilizar la página para otro evento, cambiar el formulario, el mapa o el contacto |
| [docs/despliegue.md](docs/despliegue.md) | Cómo publicarlo |

---

## Detalles conocidos

- **El nombre del paquete es `sleepy-solstice`**, el que puso Astro al crear el
  proyecto. No afecta a nada, pero conviene cambiarlo en `package.json`.
- **`Map.astro` tiene código muerto.** Define un `mapUrl` con
  `key=REPLACE_WITH_YOUR_API_KEY` que nunca se usa: el mapa que se pinta es
  `searchMapUrl`, que no necesita clave. Se puede borrar la variable sobrante.
- **No hay despliegue automatizado.** Ver [docs/despliegue.md](docs/despliegue.md).
