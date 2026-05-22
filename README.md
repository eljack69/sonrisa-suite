# Sonrisa Suite — Cinematic Concierge

Landing dental con estética **hotelera de bienestar premium** (referencia: Aman, Six Senses, Soho House).
Ángulo comercial pareado: **anti-miedo vía lujo wellness**. No el típico "tranquilízate, no duele" — sino "esto es un hotel, no una clínica".

## Por qué no es genérica

- Hero **full-bleed cinematic** con parallax y darken progresivo. Cero foto clínica.
- Lenguaje **hotelero** sistemático: "Suite" en vez de "consultorio", "Itinerario" en vez de "plan", "Estancia" en vez de "cita", "Concierge" en vez de "recepción".
- Tipografía **small caps Cormorant** (font-variant: small-caps + text-transform: lowercase) — efecto de carta de hotel.
- **Booking concierge inline** funcional: calendario de la semana clickeable + slots de hora con estado taken/free, abre WhatsApp al confirmar.
- **Timeline horizontal de 4 etapas** con puntos sobre línea bronze.
- **Galería estancias** asimétrica 12-col tipo revista de arquitectura.
- Sección "El miedo no entra a la suite" — anti-miedo directo, pero con tono de hotel.
- Microcopy de cierre en footer: "sin sala de espera · sólo lounge".

## Sistema visual

| Token | Valor |
|---|---|
| Carbón cálido | `#1C1A15` (no negro frío) |
| Moss profundo | `#3E4B36` |
| Bronze primario | `#9C7B4F` |
| Bronze claro | `#B89668` |
| Cream / Paper | `#F4ECD8`, `#FDFAF0` |
| Display serif | Cormorant Garamond small caps |
| Body sans | Inter |

## Stack técnico

- 1 HTML + 1 CSS + 1 bloque JS inline (~50 líneas)
- Parallax suave del hero con scroll listener
- IntersectionObserver para reveal
- Calendario interactivo en vanilla JS (sin libs)
- `font-variant: small-caps` para todos los titulares
- Hero darken con doble gradient + brightness 0.7 sobre img
- Sin frameworks, sin build

## Secciones

1. **Nav fixed** (transparente → glass al scroll)
2. **Hero full-bleed** parallax + meta superior + lede + sidebar "la estancia incluye"
3. **Bienvenida** — split foto/texto, "El miedo no entra a la suite"
4. **Itinerario** — timeline horizontal 4 pasos (Llegada · Diagnóstico · Suite · Seguimiento) sobre fondo carbón
5. **Tratamientos** — 6 servicios con nombres poéticos ("La curaduría de sonrisa", "La alineación discreta")
6. **Estancias** — galería 6 fotos en grid 12-col
7. **Concierge** — booking calendar funcional (días + horas + WhatsApp confirm)
8. **Testimonio** — pull-quote centrado sobre carbón
9. **Footer** — 4 columnas

## Personalizar antes de entregar

1. **Nombre** → reemplazar "Sonrisa Suite" en HTML + favicon + JSON-LD.
2. **Foto hero** → reemplazar Unsplash hotlink por foto de tu lounge real (16:9 mínimo 1800px).
3. **6 fotos galería** → suites/lounge reales.
4. **Bio testimonio** → testimonio real anti-miedo (revisa Google Reviews por "tenía miedo / ansiedad").
5. **Calendario fechas** → poner próxima semana real.
6. **Contacto** → `+51 900 000 000`, dirección, email concierge.
7. **Horario** → ajustar Lu–Vi 09:00–20:00 / Sá 09:00–14:00.
8. **Robots** → quitar `Disallow: /` al desplegar real.

## Cuando usarla

- Ticket promedio premium-medio (US$ 800–2.500).
- Clínica con verdadero diferencial de espacio (lounge real, no sala de espera con tele).
- Posicionamiento anti-miedo: público adulto con dental anxiety, ingreso medio-alto.
- Ideal en distritos premium (San Isidro, Miraflores, Barranco en Lima; Polanco, Roma en CDMX).
- **No** para una franquicia o consultorio compartido sin diferencial de experiencia.
