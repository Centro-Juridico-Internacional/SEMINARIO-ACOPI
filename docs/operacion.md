# Operación

Tareas que hay que hacer de verdad sobre esta página, en orden de frecuencia.

---

## Reutilizar la página para otro evento

Es el caso más común: ya pasó el seminario y hay que montar el siguiente. Son
cinco pasos y ninguno toca la lógica.

### 1. Los datos del evento

En [`src/pages/index.astro`](../src/pages/index.astro), edita el objeto
`eventData`:

| Campo | Qué es | Ejemplo |
|---|---|---|
| `title` | Título grande. Va en mayúsculas | `"CONTRATACIÓN LABORAL 2026..."` |
| `date` | Fecha **como texto**, tal cual se lee | `"18 de Febrero, 2026"` |
| `subtitle` | Frase de enganche bajo el título | `"¿CÓMO ESTAR LISTOS? ..."` |
| `location` | Lugar. **También alimenta el mapa** | `"Fedarroz Restrepo Meta"` |
| `time` | Horario | `"08:00 AM - 12:00 PM"` |
| `formUrl` | Formulario de Google (ver paso 3) | `https://docs.google.com/forms/...` |
| `contactEmail` | Correo del pie | `comunicaciones@...` |
| `contactPhone` | WhatsApp, con indicativo y sin `+` | `"573002187347"` |
| `year` | Año que sale en el pie | `"2026"` |
| `bannerImg` | Ruta dentro de `public/` | `"/fondo.webp"` |

### 2. La fecha de la cuenta atrás

**Este paso se olvida siempre.** El contador no lee `eventData`: tiene su propia
fecha en [`src/components/Countdown.astro`](../src/components/Countdown.astro):

```js
const targetDate = new Date('2026-02-18T08:00:00').getTime();
```

Usa el formato `AAAA-MM-DDTHH:MM:SS`, hora local de Colombia. Si `eventData.date`
dice una cosa y esto dice otra, la página se contradice a sí misma.

### 3. El formulario de inscripción

1. Crea el formulario en Google Forms
2. Botón **Enviar** → pestaña **`< >`** (incrustar)
3. Copia el valor del atributo `src` del `<iframe>`, que termina en
   `?embedded=true`
4. Pégalo en `eventData.formUrl`

Tiene que ser la URL **de incrustar**, no la de compartir. La de compartir
(`/viewform?usp=sf_link`) se ve rota dentro del marco.

> Las respuestas quedan en Google Forms, no en este repositorio. Quien organice
> el evento debe tener acceso al formulario para descargarlas.

### 4. La imagen

Sustituye `public/fondo.webp` por la pieza del evento nuevo, o añade otra y
cambia `eventData.bannerImg`.

Usa **WebP** y procura que no pase de ~300 KB: es lo primero que ve el visitante
y condiciona lo que tarda en cargar la página.

### 5. Los temas del seminario

Los bloques de "qué vas a aprender" están escritos directamente en
[`src/components/Highlights.astro`](../src/components/Highlights.astro). Edítalos
ahí.

---

## Cambiar el lugar y el mapa

El mapa se arma solo a partir de `eventData.location`: se incrusta una búsqueda
de Google Maps con ese texto. No hace falta clave de API ni coordenadas.

Si el sitio es poco conocido y el mapa no lo encuentra, pon una dirección más
explícita en `location` (por ejemplo `"Fedarroz, Cra 7 #10-20, Restrepo, Meta"`).
Ese texto también sale en el encabezado, así que busca uno que sirva para las
dos cosas.

---

## Cambiar el WhatsApp

`eventData.contactPhone`, con indicativo de país y **sin** `+` ni espacios:

```js
contactPhone: "573002187347"   // +57 300 218 7347
```

---

## Revisar antes de publicar

```bash
npm run build && npm run preview
```

Lista de comprobación:

- [ ] La fecha del encabezado y la de la cuenta atrás **coinciden**
- [ ] El contador baja (si marca cero, la fecha ya pasó)
- [ ] El formulario carga dentro de la página y deja enviar
- [ ] El mapa muestra el sitio correcto
- [ ] El botón de WhatsApp abre el chat con el número correcto
- [ ] Se ve bien en móvil — la mayoría entra desde el teléfono
- [ ] Los enlaces de redes del pie funcionan
