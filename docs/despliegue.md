# Despliegue

> **Estado actual: no hay despliegue automatizado.** El repositorio no tiene
> configuración de Vercel, Netlify, Firebase Hosting ni GitHub Actions. Hoy la
> publicación es manual.

---

## Qué se publica

```bash
npm run build
```

Deja el sitio compilado en **`dist/`**: HTML, CSS, JavaScript y las imágenes de
`public/`. Esa carpeta es todo lo que hay que subir. No necesita Node en el
servidor — vale cualquier alojamiento de archivos estáticos.

Compruébalo antes de subir:

```bash
npm run preview
```

---

## Opciones, de más a menos recomendable

### Firebase Hosting

Es la que tiene más sentido aquí: la firma ya usa Firebase en otros proyectos,
así que la cuenta, la facturación y el acceso ya existen.

```bash
npm install -g firebase-tools      # una sola vez
firebase login                     # una sola vez
firebase init hosting              # elegir 'dist' como carpeta publica
npm run build && firebase deploy --only hosting
```

Da HTTPS y dominio propio sin coste añadido para un sitio de este tamaño.

### Vercel o Netlify

Detectan Astro solos. Se conecta el repositorio y cada `push` a `main` publica.

- Comando de compilación: `npm run build`
- Carpeta de salida: `dist`

Es la opción más cómoda si se quiere que publicar sea automático.

### Subida manual por FTP

Si hay que dejarlo en el hosting donde vive la web corporativa: compila y sube
el **contenido** de `dist/` a la carpeta pública. Cuidado con subir la carpeta
`dist` en lugar de lo que hay dentro — es el error clásico y deja la página en
`/dist/`.

---

## Antes de publicar

- [ ] `npm run build` termina sin errores
- [ ] Revisado con `npm run preview`, no solo con `npm run dev`
- [ ] La fecha del encabezado y la de la cuenta atrás coinciden
      (ver [operacion.md](operacion.md))
- [ ] El formulario de Google acepta respuestas — si está cerrado, la página
      carga bien pero nadie puede inscribirse
- [ ] Probado en móvil

---

## Después del evento

La página queda anunciando algo que ya pasó y el contador en cero. Conviene
decidir una de tres:

1. **Reutilizarla** para el siguiente seminario — ver [operacion.md](operacion.md)
2. **Sustituirla** por un aviso de "el evento ya se realizó", con el material o
   la grabación si la hay
3. **Bajarla**, si no aporta nada

Lo que no conviene es dejarla viva tal cual: una página que invita a un evento
pasado da mala impresión y el formulario cerrado genera consultas al correo de
comunicaciones.
