# SystemSRC — Propuesta Sistema Inmobiliario

> Propuesta comercial interactiva de una sola página para **SystemSRC**: un sistema CRM + Web + asistente de IA hecho a medida para inmobiliarias.

Landing autocontenida en un único archivo `index.html`. Sin dependencias, sin build, sin backend: se abre en cualquier navegador y funciona. Pensada para enviarse por link a un cliente y que la propuesta se lea como una experiencia, no como un PDF.

---

## Índice

- [Qué es esto](#qué-es-esto)
- [Vista previa](#vista-previa)
- [Cómo verlo](#cómo-verlo)
- [Publicar en GitHub Pages](#publicar-en-github-pages)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Stack técnico](#stack-técnico)
- [Secciones de la página](#secciones-de-la-página)
- [Personalización](#personalización)
- [Qué propone el sistema](#qué-propone-el-sistema)
- [Precios de la propuesta](#precios-de-la-propuesta)
- [Compatibilidad y rendimiento](#compatibilidad-y-rendimiento)
- [Licencia](#licencia)

---

## Qué es esto

Este repositorio **no** contiene el CRM en sí: contiene la **propuesta comercial** que presenta el producto. Es la pieza de venta — el documento que un cliente inmobiliario abre para entender qué recibe, qué resuelve y cuánto cuesta.

Está construida como una landing editorial de estética premium (paleta negro / papel / dorado, tipografías serif + sans) con animaciones de scroll, pestañas, contador animado de precio y una simulación de chat de WhatsApp que muestra al asistente de IA en acción.

**Características clave:**

- 📄 **Un solo archivo** — todo el HTML, CSS y JS viven en `index.html`
- 🚫 **Cero dependencias** — no hay `npm install`, no hay bundler, no hay framework
- 📱 **Responsive** — diseñada mobile-first, con breakpoint principal en 760px
- ✨ **Animada** — reveals por scroll vía `IntersectionObserver`, contador de precio, hover states
- ♿ **Respeta `prefers-reduced-motion`** — las animaciones se desactivan para quien lo pida
- 🇦🇷 **Español rioplatense** — `lang="es-AR"`, voseo y precios en USD

---

## Vista previa

```
┌─────────────────────────────────────────────────────┐
│  HERO oscuro · "Sistema CRM + Web para tu           │
│  Inmobiliaria" · fondo con grid + foto enmascarada  │
├─────────────────────────────────────────────────────┤
│  EL PROBLEMA · 4 dolores numerados (01–04)          │
├─────────────────────────────────────────────────────┤
│  ASISTENTE IA · simulación de chat WhatsApp +       │
│  métricas (24/7 · < 1 min · 0 sin responder)        │
├─────────────────────────────────────────────────────┤
│  ALCANCE · tabs [CRM interno] [Web pública]         │
├─────────────────────────────────────────────────────┤
│  DIFERENCIALES · 8 funcionalidades premium          │
├─────────────────────────────────────────────────────┤
│  PRECIO · USD 250 con contador animado +            │
│  planes de mantenimiento + paquete de expansión     │
├─────────────────────────────────────────────────────┤
│  ANTES / DESPUÉS · comparativa a dos columnas       │
├─────────────────────────────────────────────────────┤
│  CALCULADORA · el cliente marca opciones y ve el    │
│  total actualizarse en vivo                         │
├─────────────────────────────────────────────────────┤
│  MÉTODO DE PAGO · CVU y alias con botón de copiar   │
│  + los 3 pasos para arrancar                        │
├─────────────────────────────────────────────────────┤
│  FOOTER                                             │
└─────────────────────────────────────────────────────┘
```

---

## Cómo verlo

**Opción 1 — abrir directo** (lo más rápido):

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

**Opción 2 — servidor local** (recomendado si vas a editar, evita cualquier restricción de `file://`):

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .
```

Después entrá a `http://localhost:8000`.

> **Nota:** la página carga tipografías desde Google Fonts y una foto de fondo desde Unsplash, así que la primera vez conviene tener conexión a internet. Sin conexión igual se ve, pero cae a las fuentes del sistema.

---

## Publicar en GitHub Pages

Al ser un sitio estático de un solo archivo, se publica en dos clics:

1. Andá a **Settings → Pages** en este repositorio.
2. En *Source*, elegí **Deploy from a branch**.
3. Seleccioná la rama `main` y la carpeta `/ (root)`.
4. Guardá. En un minuto la propuesta queda online en:

```
https://<usuario>.github.io/Sistema-inmobiliario-SysSRC/
```

Ese link es el que se le manda al cliente.

---

## Estructura del proyecto

```
Propuesta-sistema-inmobiliario-SysSRC/
├── index.html    # La propuesta completa: markup + estilos + scripts
└── README.md     # Este archivo
```

Dentro de `index.html`:

| Líneas aprox. | Bloque | Contenido |
|---|---|---|
| 1–10 | `<head>` | Meta tags, preconnect y carga de Google Fonts |
| 11–488 | `<style>` | Design tokens, layout, componentes y media queries |
| 490–995 | `<body>` | Barra de marca, hero, secciones y footer |
| 997–1125 | `<script>` | Año dinámico, scroll reveal, tabs, contador de precio, calculadora y copiado de datos de pago |

---

## Stack técnico

| Capa | Tecnología |
|---|---|
| Markup | HTML5 semántico (`<header>`, `<section>`, `<footer>`) |
| Estilos | CSS3 puro — Custom Properties, Grid, Flexbox, `mask-image`, gradientes |
| Interactividad | JavaScript vanilla (ES6+), sin librerías |
| Animación | `IntersectionObserver` + `requestAnimationFrame` |
| Tipografía | Cormorant Garamond (serif) e Inter (sans), vía Google Fonts |
| Imágenes | Foto de fondo del hero servida desde Unsplash |

**Comportamientos implementados en JS:**

- `#y` → año del copyright, calculado en runtime
- `#brand` → la barra superior pasa a fondo sólido con blur al pasar los 60px de scroll
- `.rv` → elementos que aparecen al entrar en viewport (con delays escalonados `.d1`–`.d4`)
- `.tabbtn` / `.tabpane` → alternancia entre *CRM interno* y *Web pública*
- `#priceNum` → el precio cuenta de 0 a 250 con easing cúbico, una sola vez, al ser visible
- `.copybtn[data-copy]` → copia el CVU o el alias al portapapeles y confirma con un ✓ durante 1,9 s. Usa la Clipboard API y cae a `execCommand('copy')` si el contexto no es seguro (por ejemplo al abrir el archivo con `file://`)
- `.calc-form` → la calculadora. Un solo `change` delegado sobre el formulario recalcula todo y repinta el panel de resultados; las filas del desglose y los bloques en cero se ocultan solos
- `#waBtn` → el mismo ciclo de cálculo reescribe el `href` del botón de WhatsApp, así que el mensaje nunca puede quedar desfasado de lo que muestra el panel

---

## Secciones de la página

| # | Sección | Propósito comercial |
|---|---|---|
| 1 | **Hero** | Promesa central: "Dejá de perder clientes entre el Excel y el WhatsApp" |
| 2 | **El día a día hoy** | Cuatro dolores concretos: leads perdidos, seguimiento a mano, web desactualizada, cero métricas |
| 3 | **Asistente de IA** | El diferencial fuerte — IA que atiende WhatsApp 24/7, califica leads y los carga al CRM |
| 4 | **Alcance base** | Qué incluye, dividido en CRM interno y Web pública |
| 5 | **Diferenciales** | Ocho funcionalidades que "una plantilla barata no te da" |
| 6 | **La inversión** | Precio único, planes de mantenimiento y paquete de expansión |
| 7 | **Antes / Después** | Comparativa directa: trabajar sin sistema vs. con SystemSRC |
| 8 | **Calculá tu inversión** | El cliente arma su combinación y ve el total en vivo, incluida la infraestructura |
| 9 | **Método de pago** | El cierre: datos de transferencia con botón de copiar y los 3 pasos para arrancar |
| 10 | **Footer** | Cierre de marca |

Las dos secciones de cierre tienen ancla propia (`#calculadora` y `#pago`), así que se pueden linkear directo desde WhatsApp:
`https://<usuario>.github.io/Sistema-inmobiliario-SysSRC/#pago`

---

## Personalización

### Cambiar la paleta

Todos los colores están centralizados como Custom Properties en `:root`. Tocás una línea y cambia toda la página:

```css
:root{
  --black:#0b0b0c;  --charcoal:#121214;  --paper:#f6f4ef;
  --ink:#1a1815;    --muted:#8a857c;
  --gold:#c8a24a;   --gold-soft:#dcbc82;  --gold-deep:#a9852f;
}
```

### Cambiar el precio

El número grande está en el markup y se anima hasta el valor de su `data-to`. **Los dos tienen que coincidir:**

```html
<span class="big" id="priceNum" data-to="250">250</span>
```

Los importes de las cuotas, los planes de mantenimiento y el paquete de expansión son texto plano dentro de sus tarjetas — se editan directamente.

### Cambiar los precios de la calculadora

Todos los importes que usa la calculadora viven en **un solo objeto** al inicio de su script. Se edita ahí y el resto se recalcula solo:

```js
const P = {base:250, cuota:125, exp:300, mant:{no:0,std:10,prem:15}, vps:21399, dom:41399};
```

`base` y `cuota` son el sistema (USD), `exp` el paquete de expansión (USD), `mant` los planes mensuales (USD), `vps` el servidor (ARS/mes) y `dom` el dominio (ARS/año). **Ojo:** los precios que se muestran en las tarjetas del formulario están escritos en el HTML, así que si cambiás un número acá, cambialo también en su `<span class="opt-p">`.

### Cambiar el número de WhatsApp

Está una sola vez, al final de la función que arma el mensaje. Va **sin `+`, sin espacios y sin guiones**, con código de país y el 9 de celular:

```js
$('waBtn').href = 'https://wa.me/5492646209711?text=' + encodeURIComponent(msg);
```

El texto del mensaje se construye en la constante `msg`, justo arriba.

### Cambiar los datos de cobro

Están en la sección `#pago`. El botón de copiar lee el `textContent` del elemento cuyo `id` coincide con su `data-copy`, así que **alcanza con editar el texto visible** — no hay que tocar el JS:

```html
<span class="pay-val" id="cvu">0000177502584005927800</span>
<span class="pay-val" id="alias">501.20458847798</span>
```

### Cambiar las tipografías

Actualizá el `<link>` de Google Fonts en el `<head>` y las variables `--serif` / `--sans` en `:root`.

### Cambiar la foto del hero

Reemplazá la URL en la regla `.hero-photo`. Está enmascarada con un gradiente y bajada al 16% de opacidad, así que cualquier foto de interiores funciona sin retocar nada más.

---

## Qué propone el sistema

Lo que la propuesta le ofrece al cliente inmobiliario:

**CRM interno** — el centro de comando privado del equipo

- Pipeline de clientes por etapas (nuevo → contactado → visita → oferta → cerrado)
- Ficha de propiedad completa con fotos, videos y documentos
- Agenda y recordatorios de seguimiento
- Gestión de propietarios y colegas, con reparto de comisión
- Usuarios por agente, con permisos

**Web pública** — la vidriera online 24/7

- Catálogo que se sincroniza solo desde el CRM
- Buscador con filtros y mapa
- Fichas de propiedad con galería
- Comparador de propiedades
- Formulario que entra directo al CRM como lead

**Asistente de IA** — el diferencial

- Responde WhatsApp al instante, a cualquier hora
- Califica al interesado (zona, presupuesto, tipo) y lo carga al CRM
- Comparte el catálogo automáticamente
- El equipo también le consulta el stock por chat

---

## Precios de la propuesta

| Concepto | Importe | Modalidad |
|---|---|---|
| **Sistema completo (CRM + Web)** | USD 250 | Pago único · o 2 cuotas de USD 125 |
| **Mantenimiento Estándar** | USD 10 / mes | Opcional |
| **Mantenimiento Premium** | USD 15 / mes | Opcional · recomendado |
| **Paquete de expansión** | USD 300 | Pago único · se suma cuando el cliente quiera |

El **paquete de expansión** agrega automatización de Instagram, WhatsApp Business API, tasación automática estimada, reportes avanzados con IA y portal para propietarios.

A eso se le suma la **infraestructura**, que son servicios de terceros contratados a nombre del cliente y no se pagan a SystemSRC:

| Servicio | Importe | Modalidad |
|---|---|---|
| **VPS KVM 1** | ARS 21.399 / mes | Sin impuestos adicionales |
| **Dominio .com** | ARS 41.399 / año | Un solo pago anual, se renueva una vez por año |

> Los valores son los que están cargados hoy en `index.html`. Si cambia la propuesta comercial, se editan ahí.

### La calculadora

La sección `#calculadora` deja que el cliente arme su combinación y vea el total actualizarse mientras marca opciones. Devuelve cuatro cifras:

1. **Para arrancar hoy** — el pago inicial del sistema (único o 1ª cuota), más expansión si la eligió, más el dominio y el primer mes de VPS
2. **Después, todos los meses** — mantenimiento en USD y VPS en ARS
3. **Una vez al año** — la renovación del dominio
4. **Total del primer año** — sistema completo + 12 meses de mantenimiento + 12 de VPS + dominio

Como se mezclan dos monedas, los totales se muestran **separados por moneda** en vez de inventar un tipo de cambio. Hay un campo opcional donde el cliente carga la cotización del dólar que maneja, y recién ahí aparece un total unificado en pesos.

El panel cierra con dos botones: **Enviar mi presupuesto**, que abre WhatsApp con el mensaje ya redactado (el detalle de lo que eligió más las cuatro cifras), y **Ver cómo pagar**, que baja a la sección de transferencia. El mensaje se regenera con cada cambio del formulario, así que siempre coincide con lo que el cliente está viendo.

**Cómo se cobra:** la sección *Método de pago* cierra la propuesta con el CVU y el alias listos para copiar de un toque, y el circuito en tres pasos — transferencia de la 1ª cuota (USD 125) o del pago único, envío del comprobante, y arranque del desarrollo ese mismo día. El saldo se abona contra entrega.

---

## Compatibilidad y rendimiento

- **Navegadores:** Chrome, Edge, Firefox y Safari en versiones modernas. Usa `IntersectionObserver`, `backdrop-filter` y `mask-image`, todos con soporte amplio desde 2021.
- **Responsive:** verificado sin desborde horizontal de **320 px a 2560 px**, midiendo el `scrollWidth` real con el `overflow-x: hidden` de rescate desactivado. Los breakpoints son 380, 420, 560, 640, 760, 860 y 900 px, más uno de altura para celular acostado.
- **Peso:** ~42 KB de HTML, más las fuentes y la imagen del hero. Carga prácticamente instantánea.
- **Accesibilidad:** `lang="es-AR"` declarado, `prefers-reduced-motion` respetado, contraste alto entre texto y fondo en ambas paletas.
- **Sin tracking:** no hay analytics, cookies ni scripts de terceros más allá de Google Fonts.

---

## Licencia

Material comercial propietario de **SystemSRC**. Todos los derechos reservados.

---

<div align="center">

**SystemSRC** · Tecnología para el negocio inmobiliario

</div>
