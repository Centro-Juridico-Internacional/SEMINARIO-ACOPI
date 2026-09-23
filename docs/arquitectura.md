# Arquitectura

Qué hay montado y, sobre todo, **por qué tan poco**.

---

## La decisión de fondo: no hay backend

Esta página hace tres cosas: informar de un evento, contar los días que faltan y
recoger inscripciones. Solo la tercera necesitaría un servidor — y esa se delega
a Google Forms.

El resultado es un sitio **completamente estático**:

- No hay base de datos que respaldar.
- No hay servidor que se caiga la mañana del seminario.
- No hay claves ni secretos que rotar.
- Se puede alojar en cualquier sitio, incluso gratis.
- Si el repositorio se archiva, la página sigue funcionando.

Para un evento que dura una mañana, cualquier cosa más sería infraestructura que
alguien tendría que vigilar sin necesidad.

---

## Cómo se arma la página

Una sola ruta, `/`, que compone diez componentes en orden:

```
Layout.astro                 <head>, fuentes, metadatos
└── index.astro              define eventData y ordena la página
    ├── Background           fondo decorativo, detrás de todo
    ├── Hero                 título, fecha, lugar, hora
    ├── RegistrationForm     iframe del formulario de Google
    │   └── Footer           (por slot) correo y redes
    ├── Countdown            cuenta atrás — ojo: fecha propia
    ├── Highlights           temas del seminario
    ├── Map                  iframe de Google Maps
    ├── Banner               imagen oficial
    ├── ScrollIndicator      pista para bajar
    └── WhatsAppButton       botón flotante
```

Astro genera HTML en el momento de compilar. Lo que llega al navegador es HTML y
CSS, más dos fragmentos pequeños de JavaScript: la cuenta atrás y el indicador
de desplazamiento.

---

## De dónde salen los datos

`eventData`, en `index.astro`, es **la única fuente** de lo que dice la página…
con una excepción que conviene tener presente.

```
eventData ──┬──> Hero              (title, date, location, time)
            ├──> RegistrationForm  (formUrl)
            ├──> Map               (location)
            ├──> Banner            (bannerImg)
            ├──> WhatsAppButton    (contactPhone)
            └──> Footer            (contactEmail, year, socialLinks)

Countdown ──> tiene su PROPIA fecha, no recibe nada
```

### Por qué eso es un problema

Quien reutilice la página para otro evento va a editar `eventData` —es lo lógico—
y la cuenta atrás seguirá apuntando al seminario anterior. La página anunciaría
una fecha mientras el contador va hacia otra.

**Cómo se arreglaría de raíz:** pasarle la fecha por propiedad, igual que a los
demás componentes.

```astro
<!-- en index.astro -->
<Countdown targetDate="2026-02-18T08:00:00" />
```

```astro
<!-- en Countdown.astro -->
interface Props { targetDate: string; }
const { targetDate } = Astro.props;
```

Y de paso añadir `targetDate` al propio `eventData`, para que todo quede en el
mismo sitio. Mientras eso no se haga, la advertencia del README y de
[operacion.md](operacion.md) es la red de seguridad.

---

## Estilos

Tailwind 4 a través del complemento de Vite, sin archivo `tailwind.config`: la
versión 4 se configura desde CSS. Lo poco que hay de estilos propios está en
`src/styles/global.css`.

Las clases van escritas en el marcado de cada componente. Para una página de
este tamaño es lo más directo: se ve el estilo junto al elemento y no hay que
saltar entre archivos.

---

## Lo que esta arquitectura NO soporta

Conviene saber dónde está el límite, para no forzar la herramienta:

- **Inscripciones dentro de la propia página.** Hoy se delegan a Google Forms.
  Guardarlas aquí exigiría backend y base de datos.
- **Varios eventos a la vez.** Hay una sola ruta con un solo `eventData`. Para
  un calendario habría que pasar a rutas dinámicas (`src/pages/[evento].astro`)
  y sacar los datos a archivos aparte.
- **Cambios sin tocar el repositorio.** Cada modificación pasa por editar código
  y volver a publicar. Si el equipo de comunicaciones necesitara autonomía,
  tocaría conectar un gestor de contenidos.

Ninguna de las tres hace falta hoy. Si alguna se pide, ya no es un retoque: es
un cambio de forma del proyecto.
