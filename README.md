# Handoff: Inscripción Ciudadana v2 (mobile-first)

> **Demo en vivo:** https://maxnodo.github.io/inscripcion-ciudadana-mobile/
> El prototipo original (`Inscripción Ciudadana v2.dc.html`) fue renombrado a `index.html` para servirlo con GitHub Pages.

## Overview
Prototipo web mobile-first de inscripción ciudadana para un partido político, pensado para abrirse tras escanear un QR. Flujo: **Bienvenida → Formulario (con asignación automática de referente por código postal) → Cierre de afiliación**. Sin backend: los datos son mock. El submit emite un **payload JSON mínimo** hacia un webhook externo (n8n) que resuelve el referente contra la tabla real y envía un único mensaje de bienvenida por WhatsApp (Evolution `sendText`). El front no maneja secuencias ni cuerpos de mensaje.

## About the Design Files
Los archivos de este paquete son **referencias de diseño creadas en HTML** (`Inscripción Ciudadana v2.dc.html` + `image-slot.js` + assets). Muestran el look y comportamiento previstos; **no son código de producción para copiar tal cual**. La tarea es **recrear estas pantallas en el entorno del codebase de destino** (React, Vue, etc.) con sus patrones y librerías — o, si no hay entorno aún, elegir el framework más apropiado (React + Vite o Next.js es razonable) e implementarlas ahí. La lógica vive en la clase `Component` dentro del `.dc.html` (JS plano, legible directamente).

## Fidelity
**High-fidelity (hifi).** Colores, tipografía, espaciados, copys y micro-interacciones son finales. Recrear pixel-perfect.

## Idioma
Todo el copy es **español peninsular con tuteo** ("Introduce", "Súmate", "Tráete"). Mantenerlo así; no pasar a voseo.

## Screens / Views

### 1. Bienvenida (post-escaneo QR) — `data-screen-label="Bienvenida"`
- **Purpose**: aterrizaje motivacional + CTA para empezar la inscripción.
- **Layout**: columna full-height sobre contenedor max-width 430px centrado (fondo exterior `#0F2A54`). Hero de imagen arriba (46vh, min 300px) con overlay degradado `rgba(23,53,107,.15) → #17356B`; el resto en azul `#17356B`.
- **Components**:
  - Emblema circular 96px (fondo blanco, padding 5px, sombra `0 8px 24px rgba(0,0,0,.3)`), solapado -52px sobre el hero. Imagen: `assets/emblema-partido.png` (placeholder — sustituir por el logo real).
  - Hero: `assets/hero-comunidad.png` (ilustración placeholder — sustituir por foto real de comunidad).
  - Overline nombre del partido: 12px/700, letter-spacing .14em, uppercase, `#9DB4DE`.
  - H1 "Únete a nuestro partido": Libre Franklin 800, 34px, line-height 1.12, blanco, `text-wrap: balance`.
  - Subtítulo: 16px/1.55, `#C5D3EC`, max-width 320px: "Tu voz cuenta. Súmate al movimiento que construye el futuro de tu barrio, con tu gente y desde tu plaza."
  - CTA "Comenzar inscripción": full-width, padding 18px, radius 12px, fondo **acento** (ver tokens), texto blanco 17px/800, sombra `0 6px 20px rgba(0,0,0,.3)`. Hover: `brightness(1.08)`; active: `scale(.98)`.
  - Microcopy: "Menos de 2 minutos · Tus datos están protegidos", 12px `#7E96C4`.
  - Entrada: emblema `popIn .5s`; textos y CTA `fadeUp .5s` escalonado (delays .1/.18/.26/.34/.4s).

### 2. Formulario — `data-screen-label="Formulario"`
- **Layout**: header azul `#17356B` (botón atrás 36px radius 10px `rgba(255,255,255,.12)`, título "Inscripción" Libre Franklin 700 18px, subtítulo "Paso único · {partido}" 12px `#9DB4DE`); cuerpo fondo `#F4F6FA`, padding 22px 20px 32px, columna gap 16px.
- **Campos** (patrón común): label 13px/700 `#334259`; input padding 14px, borde 1.5px `#D3DAE6` (error: `#C62828`), radius 10px, 15px, fondo blanco, texto `#1B2537`. Focus: borde `#17356B` + ring `0 0 0 3px rgba(23,53,107,.15)`. Error bajo el campo: 12px/600 `#C62828`.
  1. **Nombre completo** — placeholder "Ej.: Ana Martínez López".
  2. **Teléfono (WhatsApp)** — select de país (🇪🇸+34 default, +52, +54, +57, +56, +1) + input tel. Ver "Validación de teléfono".
  3. **Correo electrónico** — placeholder "ana@correo.com".
  4. **Código postal** — pin SVG 20px `#17356B` a la derecha del input; inputMode numeric, máx 5 dígitos; helper "Con tu código postal te asignamos automáticamente tu grupo local." (12px `#71809A`).
  5. **Dirección** — placeholder "Calle, número, piso".
  6. **Fecha de nacimiento** — input type date.
- **Consentimiento RGPD** (card clickeable, padding 14px, radius 12px, borde 1.5px `#D3DAE6`; error: borde `#C62828` + fondo `#FBEDEB`; checkbox 20px accent `#17356B`). **Copy exacto (obligatorio, declara el consentimiento de WhatsApp):**
  > "Al marcar esta casilla me afilio a {partido} y **doy mi consentimiento para recibir comunicaciones y mensajes por WhatsApp** sobre la actividad del partido. Puedo revocarlo en cualquier momento."
  (la parte en negrita va en `<strong>`, color `#1B2537`; resto 12.5px/1.5 `#4A5A75`)
- **Botón ENVIAR**: full-width, padding 18px, radius 12px, fondo acento, 17px/800, letter-spacing .08em.

### 3. Asignación automática (micro-interacción, misma pantalla del formulario)
- Al completar **5 dígitos** de CP: card "Buscando tu grupo local…" (fondo `#E9EEF8`, borde dashed `#A9BCDE`, spinner 20px) durante **900 ms**, luego la **card del referente** con `popIn .45s`:
  - Card: fondo blanco, borde 1.5px `#C9D6EC`, radius 14px, sombra `0 4px 16px rgba(23,53,107,.10)`.
  - Avatar 52px circular con iniciales (Libre Franklin 800 19px, color por referente), nombre 16px/800 `#1B2537`, zona 13.5px `#4A5A75` con mini-pin.
  - Badge pill: "ASIGNACIÓN AUTOMÁTICA POR ÁREA" — fondo `#E9F5EE`, texto `#1B7A45` 11.5px/700 uppercase, check SVG.
- Si el CP baja de 5 dígitos, la card desaparece. Limpiar el timeout si el CP cambia.

### 4. Cierre de afiliación — `data-screen-label="Cierre de afiliación"`
Onboarding propio del militante (NO modo kiosco). **En ningún punto de la app se explica el proceso de recepción de mensajes** — sin timeline, sin mockup de chat, sin mención a mensajes automáticos, WhatsApp (fuera del consentimiento) ni tiempos.
- Header azul `#17356B` centrado: círculo verde `#25D366` 68px con check blanco (`popIn .5s`, sombra `0 8px 24px rgba(37,211,102,.35)`); H2 "¡Ya formas parte de {partido}, {nombre de pila}!" (Libre Franklin 800, 26px); subcopy "Tu afiliación ha quedado registrada. Bienvenido/a a casa." (14.5px `#C5D3EC`).
- Cuerpo (padding 26px 22px 30px, columna gap 18px, fondo `#F4F6FA`):
  - Overline "TU REFERENTE" (12px/800 uppercase `#71809A`, `fadeUp` delay .3s).
  - **Card del referente** — mismo diseño que la del formulario (avatar iniciales, nombre, zona con pin, badge "Asignación automática por área"), más una línea "Tu referente en {zona} es {nombre}." (13.5px/1.5 `#4A5A75`). Entrada `popIn .45s` delay .4s.
  - **Bloque motivacional**: card fondo `#E9EEF8` radius 14px padding 18px — título "Tu voz cuenta desde hoy." (Libre Franklin 800 17px `#17356B`) + "Juntos construimos comunidad: en tu barrio, con tu gente y desde tu plaza." (13.5px/1.55 `#4A5A75`). `fadeUp` delay .55s.
  - Spacer flexible.
  - **Estado de cierre** (sin CTA de acción): banda fondo `#E9F5EE`, texto `#1B7A45` 14px/800 centrado con check — "Inscripción confirmada". `fadeUp` delay .7s.
  - Footer discreto: "Prototipo · el envío se conectará a un webhook en producción" (11.5px `#9AA8BF`, centrado).

## Interactions & Behavior
- Navegación: Bienvenida → (CTA) → Formulario → (ENVIAR válido) → Cierre. Botón atrás en formulario. `window.scrollTo(0,0)` en cada cambio de pantalla. La pantalla de cierre no tiene salida (estado final).
- **Validación de teléfono — EN TIEMPO REAL, dígito a dígito** (requisito duro):
  - Input solo acepta dígitos/espacios, se capa a la longitud del país y se auto-formatea en grupos de 3 ("612 345 678").
  - Si el primer dígito ya es imposible para el país → error inmediato. Número completo pero regex falla → error. Válido → **tilde verde** 22px (`#1B7A45`) dentro del input, `popIn .3s`, centrada con `top: calc(50% - 11px)` (NO translateY — la animación de scale pisa el transform).
  - **Sin** texto de ayuda/hint permanente bajo el campo.
  - Reglas por país (longitud sin código + regex):
    - `+34`: 9 dígitos, `/^[67]\d{8}$/`
    - `+52`: 10, `/^[1-9]\d{9}$/`
    - `+54`: 10, `/^[1-9]\d{9}$/` (sin 0 ni 15 inicial)
    - `+57`: 10, `/^3\d{9}$/`
    - `+56`: 9, `/^9\d{8}$/`
    - `+1`: 10, `/^[2-9]\d{2}[2-9]\d{6}$/`
  - Cambiar de país re-valida y re-formatea el número ya escrito.
- Resto de validaciones (al enviar; el error de cada campo se limpia al editarlo):
  - Nombre: mínimo 2 palabras → "Introduce tu nombre y apellidos."
  - Email: `/^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/` → "Introduce un correo válido."
  - CP: 5 dígitos exactos → "El código postal debe tener 5 dígitos."
  - Dirección no vacía; fecha de nacimiento requerida; consentimiento obligatorio → "Necesitamos tu consentimiento para continuar."
- CP → referente: mapeo dummy **client-side, solo como preview visual** (card en formulario y cierre). Por 2 primeros dígitos: 28 Madrid Centro/María González, 08 Barcelona–Eixample/Jordi Ferrer, 41 Sevilla–Triana/Carmen Ruiz, 46 València–Russafa/Vicent Soler, 48 Bilbao–Abando/Ane Etxebarria; fallback Lucía Herrero/Coordinación general. **En producción la resolución la hace el backend a partir de `codigo_postal`; la tabla NO viaja en el payload.**

## State Management
- `screen`: 'bienvenida' | 'formulario' | 'exito'.
- `f`: { nombre, codigo ('+34' default), telefono, email, cp, direccion, nacimiento, consent }.
- `e`: mapa campo → mensaje de error (el de teléfono se setea en vivo al teclear).
- `jefe` (objeto o null) y `buscandoJefe` (bool) — timer 900 ms simula la búsqueda.

## Webhook (nota técnica clave)
El submit construye un **payload mínimo** (ver `buildPayload()`; en el proto se loguea en consola con el `fetch` comentado). El backend (n8n: Webhook → resolución CP→referente contra tabla real → `sendText` por Evolution con plantilla de bienvenida interpolada; un solo hop, sin scheduling) hace todo lo demás.

```json
{
  "evento": "inscripcion_ciudadana",
  "nombre": "Ana Martínez López",
  "telefono_jid": "34612345678",
  "codigo_postal": "28001"
}
```

- `telefono_jid`: dígitos pelados de `codigo + telefono`, sin `+` ni espacios.
- **Caso especial `+54` (Argentina): insertar un `9` tras el código de país** → `549…`.
- No enviar email, dirección, fecha de nacimiento ni datos del referente (quedan en el front por ahora; el contrato del webhook es exactamente estos 4 campos).

## Design Tokens
- **Colores**: primario `#17356B` (variante clara `#2B5AA8`, fondo exterior `#0F2A54`); **acento CTA `#0E8A5F`** (verde — mantenerlo fácilmente sustituible por los colores definitivos del partido); fondo app `#F4F6FA`; superficies `#fff`; bordes `#D3DAE6` / `#C9D6EC`; texto `#1B2537` / `#334259` / `#4A5A75` / `#71809A` / `#9AA8BF`; azules claros `#9DB4DE` `#C5D3EC` `#E9EEF8`; error `#C62828` (fondo `#FBEDEB`); éxito `#1B7A45` (fondo `#E9F5EE`); check de confirmación `#25D366`.
- **Tipografía**: títulos **Libre Franklin** 700–900; cuerpo/UI **Public Sans** 400–800 (Google Fonts). Tamaños: H1 34, H2 26, título card 17–18, botón 17, input/nombre 16, cuerpo 15, secundario 13–13.5, caption 12, micro 11.5.
- **Espaciado**: padding de pantalla 20–22px; gap entre campos 16px (cierre 18px); padding inputs/botones 14–18px.
- **Radius**: inputs/botones 10–12px; cards 12–14px; pills 999px.
- **Animaciones** (keyframes): `fadeUp` (opacity + translateY 14px, .5s ease), `popIn` (scale .7→1.06→1), `pulseDot` (box-shadow 2s infinite), `spin` (.8s linear).

## Assets
- `assets/hero-comunidad.png` — ilustración placeholder de multitud (duotono azul, banderas verdes). **Sustituir por foto real.**
- `assets/emblema-partido.png` — emblema placeholder. **Sustituir por el logo real del partido.**
- Iconos: SVG inline (pin, check) — recrear con la librería del codebase (p. ej. lucide: `map-pin`, `check`).

## Files
- `index.html` (antes `Inscripción Ciudadana v2.dc.html`) — prototipo completo: template HTML (estilos inline) + clase `Component` con toda la lógica (validaciones, mapeo CP→referente, payload).
- `image-slot.js` / `support.js` — runtime del prototipo (solo relevante para abrir el proto; en producción usar `<img>` normales).
- `assets/hero-comunidad.png`, `assets/emblema-partido.png`.

## Tweaks expuestos en el prototipo
- `nombrePartido` (texto, default "Movimiento Avanza") — usado en headline, header, consentimiento y cierre.
- `colorAcento` (color, default `#0E8A5F`) — color de los CTA. Modelarlo como token/variable en producción.
