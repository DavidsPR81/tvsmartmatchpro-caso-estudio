# TVSmartMatchPRO · Caso de estudio de la web

En este caso de estudio cuento cómo pasé la web oficial de **TVSmartMatchPRO**, [tvsmartmatch.com](https://tvsmartmatch.com), de una SPA en React a un sitio estático en Astro, qué decisiones tomé sobre rendimiento, SEO, accesibilidad, privacidad y emails transaccionales, y cómo he ido cambiando el contenido y el diseño hasta diciembre de 2026.

> **El código fuente es privado.** Este repositorio solo reúne la documentación del proyecto y capturas. Las cifras que aparecen se pueden contrastar con el código y los informes del repositorio privado; donde un dato tiene limitaciones, lo indico.

![Portada de tvsmartmatch.com en escritorio](assets/portada.png)

---

## Contenido

1. [El producto](#el-producto)
2. [Punto de partida](#punto-de-partida)
3. [Por qué elegí Astro](#por-qué-elegí-astro)
4. [Cronología](#cronología)
5. [Decisiones técnicas](#decisiones-técnicas)
6. [Stack](#stack)
7. [Estado actual de la web](#estado-actual-de-la-web)
8. [Resultados verificables](#resultados-verificables)
9. [Capturas](#capturas)
10. [Lo que me llevo de este proyecto](#lo-que-me-llevo-de-este-proyecto)
11. [Contacto](#contacto)

---

## El producto

TVSmartMatchPRO es una app móvil para iPhone y Android que ayuda a elegir televisor: recomienda modelos según la estancia, el uso y el presupuesto, los compara, muestra fichas técnicas claras y enlaza a la oferta en la tienda online. La app está en fase de pruebas y todavía no se ha publicado en las tiendas.

La web cumple estas funciones:

- presentar el producto y su funcionamiento;
- contar el origen del proyecto (página Sobre y mensaje del fundador);
- publicar guías de compra;
- recoger solicitudes para las versiones de prueba;
- alojar las páginas legales, de soporte y de gestión de cuenta que exigen Google Play y App Store.

---

## Punto de partida

Desde septiembre de 2025 hasta el 1 de octubre de 2026 mantuve la web como una SPA construida con:

- React 19.1 y React Router 7
- Vite 7
- Tailwind CSS 3.4
- Framer Motion 12
- Netlify Functions para los formularios

Funcionaba, pero arrastraba limitaciones propias de una SPA aplicada a un sitio de contenido:

- el HTML de cada ruta dependía de JavaScript en el navegador;
- el bundle cargaba un framework completo para páginas casi estáticas;
- los metadatos se inyectaban desde un componente React en el cliente y yo mantenía el `sitemap.xml` a mano;
- los textos legales vivían dentro de componentes TSX, lo que me dificultaba revisarlos.

Además, el producto había cambiado: la web debía dejar de anunciar una beta y pasar a presentar la app y gestionar testers.

---

## Por qué elegí Astro

- **HTML generado en la compilación.** Cada ruta se sirve como un archivo HTML completo, sin depender de JavaScript para mostrarse.
- **Sin framework en el navegador.** El JavaScript de cliente se reduce a pequeños scripts propios: menú, formularios, consentimiento y animaciones de aparición.
- **Contenido como datos.** Escribo las guías como archivos Markdown validados con un esquema, así que puedo añadir nuevas sin tocar componentes.
- **Encaje con la infraestructura existente.** Mantuve Netlify y sus funciones, así que el cambio afectó al front y no a la operativa.

---

## Cronología

Saqué las fechas del historial de Git y del estado publicado (hora peninsular española).

| Fecha | Hito |
|---|---|
| 1 oct 2026 (noche) | Guardé la versión React en una rama de copia y migré el proyecto a Astro. Primera versión de la web nueva con marca, páginas legales, guías y formularios, y primera ronda de ajustes. |
| 2 oct 2026 (mañana) | Varias rondas de revisión seguidas. En cada una corregí diseño, textos y accesibilidad, hice capturas en varios anchos de pantalla y pasé Lighthouse. |
| 2 oct 2026 (tarde) | Añadí el doble opt-in de Brevo para testers y plantillas nuevas para los emails de contacto, y publiqué la web nueva en producción. |
| 2 oct 2026 (noche) | Añadí los datos estructurados, la redirección del sitemap antiguo, el ajuste de la política de seguridad para Analytics, los favicons definitivos y el consentimiento denegado por defecto. |
| 3 oct 2026 | Añadí la página de confirmación de cuenta para la app. |
| 23–24 dic 2026 | Rediseño visual alineado con la app (sistema «Cristal PRO»), mejoras de SEO, nuevas guías de compra y página `/sobre`. |

Llevé a producción los cambios de octubre en tres pull requests, y antes los revisé en una vista previa de despliegue.

---

## Decisiones técnicas

### Rendimiento

- Salida 100 % estática y CSS incrustado en el HTML para evitar peticiones bloqueantes.
- Alojo la tipografía Inter en el propio dominio (woff2), con *preload* de los pesos principales; no uso ningún servicio externo de fuentes.
- Logos en WebP con `srcset` y dimensiones explícitas.
- Caché de un año para logos y fuentes.
- Las animaciones de aparición respetan `prefers-reduced-motion` y el contenido es visible aunque el JavaScript no se ejecute.

### SEO

- Título, descripción y URL canónica por página; Open Graph y Twitter Card con imagen propia.
- Datos estructurados JSON-LD: `Organization` y `WebSite` en todo el sitio, `BlogPosting` y `BreadcrumbList` en las guías, `FAQPage` en las preguntas frecuentes.
- Sitemap generado automáticamente; las páginas de confirmación llevan `noindex` y quedan fuera de él.
- Redirecciones 301 desde las URLs de la web anterior (alias legales en español, `/beta`, `/sitemap.xml`) para no perder enlaces.
- Sitemap publicado en `sitemap-index.xml` / `sitemap-0.xml` y dado de alta en Google Search Console.
- El 24 de diciembre de 2026 hice una auditoría SEO en móvil y Lighthouse midió **100 en SEO** y **99 en Rendimiento**. Di a cada guía un título SEO propio (60 caracteres o menos) para Google, sin alterar el encabezado visible; quité del sitemap las fechas de modificación artificiales; y aligeré la imagen del hero en móvil de 27,6 a 11,7 KB.

### Accesibilidad

- Enlace «Saltar al contenido» y estructura semántica (`header`, `main`, `nav`, `article`).
- Menú móvil con `aria-expanded`, etiqueta que cambia entre abrir y cerrar, cierre con Escape y retorno del foco al botón.
- Formularios con etiquetas visibles y mensajes de estado anunciados por lectores de pantalla (`aria-live`).
- Barras de puntuación accesibles, acompañadas de una leyenda que explica cada nivel.

### Privacidad y consentimiento

- Banner por capas siguiendo la guía de la AEPD: aceptar, rechazar o configurar desde el primer nivel.
- Google Analytics 4 no se carga hasta que el usuario acepta la analítica. El consentimiento parte denegado y nunca concedo los permisos publicitarios.
- Al retirar el consentimiento se eliminan las cookies de Analytics, también en los dominios padre, y se recarga la página.
- La elección caduca a los 12 meses y se vuelve a preguntar.
- Los eventos de conversión no llevan datos personales (solo el nombre del formulario y, en el de testers, la plataforma).
- Retiré Microsoft Clarity, que estaba en la versión anterior: Google Analytics queda como única herramienta de medición.

### Emails transaccionales

- **Testers:** doble opt-in con Brevo. El usuario confirma desde su correo y solo entonces queda en la lista; después aterriza en una página de confirmación propia.
- **Soporte:** cada mensaje genera una referencia única, un acuse de recibo para el usuario y un aviso interno, con las direcciones de respuesta cruzadas para contestar directamente.
- **App:** el enlace de confirmación de cuenta de la app abre una página de la web que distingue entre cuenta activada y enlace caducado, y limpia los parámetros de la URL.
- Las claves de Brevo solo existen en el servidor (funciones), nunca en el navegador.

### Seguridad de los formularios

- Política de seguridad de contenidos (CSP) restrictiva y cabeceras `X-Frame-Options`, `nosniff`, `Referrer-Policy` y `Permissions-Policy`.
- Las funciones solo aceptan peticiones desde los dominios del proyecto.
- Filtro antibots sin captcha: campo trampa oculto y tiempo mínimo de 3 segundos antes de enviar.
- Validación y límites de longitud en el servidor; los registros guardan códigos de estado, no datos de los usuarios.

---

## Stack

### Web (este caso de estudio)

| Área | Tecnología |
|---|---|
| Generador | Astro 5 (salida estática) |
| Estilos | CSS propio con *design tokens* |
| Contenido | Astro Content Collections (Markdown + esquema Zod) |
| Backend | Netlify Functions (Node) |
| Email | Brevo |
| Analítica | Google Analytics 4 con consentimiento previo |
| SEO | `@astrojs/sitemap`, JSON-LD, Google Search Console |
| Calidad | TypeScript, Playwright, Lighthouse |
| Hosting | Netlify |

### App (contexto)

| Área | Tecnología |
|---|---|
| Móvil | Expo y React Native con TypeScript, Expo Router |
| Datos y autenticación | Supabase (PostgreSQL y Auth) |
| Estado y formularios | TanStack Query, Zustand, React Hook Form + Zod |
| Calidad | Pruebas automatizadas con Jest e integración continua en GitHub Actions |
| Catálogo | Proceso automatizado que mantiene actualizados modelos y precios |

---

## Estado actual de la web

Lo comprobé el **24 de diciembre de 2026** en [tvsmartmatch.com](https://tvsmartmatch.com).

### Alcance publicado

- **Compilación:** 21 páginas en el build de Astro.
- **Sitemap:** 18 URLs indexables = **11 páginas** + **7 guías**.
- Las páginas de confirmación (cuenta, testers, etc.) llevan `noindex` y no entran en el sitemap.

### Páginas

| Ruta | Contenido |
|---|---|
| `/` | Portada: propuesta de valor, bloques de producto, marcas, mensaje del fundador y formulario de testers |
| `/como-funciona` | Recorrido por recomendación, comparador, catálogo, precios y favoritos |
| `/sobre` | Origen del proyecto e independencia (creada el 23 de diciembre de 2026) |
| `/guias` | Índice de guías de compra |
| `/faq` | Preguntas frecuentes |
| `/soporte` | Contacto y formulario de soporte |
| `/privacy` | Política de privacidad |
| `/terms` | Términos de uso |
| `/cookies` | Política de cookies |
| `/aviso-legal` | Aviso legal |
| `/eliminar-cuenta` | Instrucciones para eliminar la cuenta (requisito de las tiendas) |

### Guías de compra (7)

Títulos tal como aparecen en [tvsmartmatch.com/guias](https://tvsmartmatch.com/guias):

1. [Micro RGB y RGB Mini LED: qué es esta tecnología de televisores y en qué se diferencia](https://tvsmartmatch.com/guias/micro-rgb-y-rgb-mini-led)
2. [Qué televisor comprar: guía paso a paso para acertar sin volverte loco](https://tvsmartmatch.com/guias/que-televisor-comprar-guia-paso-a-paso)
3. [QLED, OLED, Mini LED y LED: diferencias reales explicadas sin rodeos](https://tvsmartmatch.com/guias/qled-oled-mini-led-y-led-diferencias)
4. [Qué tamaño de televisor elegir según la distancia al sofá](https://tvsmartmatch.com/guias/tamano-segun-distancia)
5. [Televisor para gaming: 120 Hz nativos, HDMI 2.1, VRR y ALLM](https://tvsmartmatch.com/guias/televisor-para-gaming)
6. [Hz reales frente a Hz de marketing: cómo leer la ficha sin caer en trampas](https://tvsmartmatch.com/guias/hz-reales-frente-a-hz-de-marketing)
7. [OLED o Mini LED: cómo elegir según tu salón y tu uso](https://tvsmartmatch.com/guias/oled-o-mini-led)

### Contenido destacado de la portada

- Titular: «Acierta con tu próximo televisor.»
- Etiqueta «Próximamente en Google Play y App Store».
- Bloques de producto: recomendación personalizada, comparador, catálogo con fichas y enlace a tienda.
- Panel de notas por uso (gaming, cine, deportes, salón luminoso, calidad‑precio) y vitrina de las ocho marcas.
- Mensaje del fundador «Por qué creé TVSmartMatchPRO» (David Pérez; más de 17 años vendiendo y asesorando sobre televisores).
- Formulario «Prueba la app antes que nadie» para solicitar acceso a las versiones de prueba (doble opt-in por email).

### Rediseño visual (23–24 dic 2026)

Lo alineé con la app: sistema de cristal «Cristal PRO» con reflejos en azul y cian, cabecera de cristal con enlace «Inicio», panel de anillos de puntuación, vitrina de marcas, guía destacada y rejilla 3×2 de guías, cabeceras de cristal en páginas interiores, acordeones unificados y pie de página en cuatro columnas en escritorio.

El 24 de diciembre hice unos últimos ajustes: el hero muestra solo el icono oficial de la app con un resplandor azul suave (sin caja de cristal ni anillos luminosos detrás) y un tamaño algo menor en escritorio; quité la línea repetida «Para iPhone y Android» del hero y mantuve la etiqueta «Próximamente en Google Play y App Store»; y reorganicé el pie en anchos medios para que los enlaces largos no se partan.

El 25 de diciembre pulí el aspecto: saqué los enlaces del menú superior de la cápsula (con el mismo hover y el marcado activo), suavicé el resplandor detrás del icono del hero, hice que la tarjeta «Respaldo profesional» encajara con las demás, unifiqué las tarjetas de las guías con el «Leer guía» debajo del texto a la derecha, igualé el ancho de varios bloques (mensaje del fundador, FAQ, pasos para eliminar la cuenta, Sobre y Cómo funciona) y, en móvil, las tablas de las guías muestran cada fila como un bloque legible. Buscaba coherencia, un aspecto más limpio y que se lea mejor en el teléfono.

---

## Resultados verificables

- **Hice la migración entre el 1 y el 3 de octubre de 2026**, en tres pull requests, y guardé la versión anterior en una rama de copia.
- **Lighthouse** (móvil, mediana de 3 pasadas, medido el 2 de octubre de 2026 en la vista previa de despliegue, antes de los cambios de SEO de esa noche):

  | Página | Rendimiento | Accesibilidad |
  |---|---|---|
  | Portada | 91 | 100 |
  | Guía «tamaño según distancia» | 99 | 100 |

  Solo medí esas dos categorías. No tengo una medición equivalente de la versión React, así que no lo presento como comparativa. Después del rediseño de diciembre todavía no he repetido la medición en producción; también tengo pendiente reducir el desplazamiento de diseño de la portada (CLS de 0,106 en la pasada mediana de octubre, ligeramente por encima del umbral recomendado de 0,1).
- **Consentimiento probado** con navegador limpio: sin aceptar no se carga Analytics; al rechazar no queda ninguna cookie `_ga`; las preferencias de la versión anterior se descartan y se vuelve a preguntar.

---

## Capturas

| Archivo | Contenido |
|---|---|
| [`assets/portada.png`](assets/portada.png) | Portada en escritorio |
| [`assets/portada-movil.png`](assets/portada-movil.png) | Portada en móvil |
| [`assets/banner-cookies.png`](assets/banner-cookies.png) | Banner de consentimiento por capas |
| [`assets/preferencias-cookies.png`](assets/preferencias-cookies.png) | Diálogo de preferencias de cookies |
| [`assets/guia.png`](assets/guia.png) | Guía «Qué tamaño de televisor elegir según la distancia al sofá» |
| [`assets/formulario-testers.png`](assets/formulario-testers.png) | Formulario de solicitud para las versiones de prueba |

![Portada de tvsmartmatch.com en móvil](assets/portada-movil.png)

![Banner de cookies «Tu privacidad» con las opciones aceptar, rechazar y configurar](assets/banner-cookies.png)

![Diálogo de preferencias de cookies, con la analítica desactivada por defecto](assets/preferencias-cookies.png)

![Guía de compra «Qué tamaño de televisor elegir según la distancia al sofá»](assets/guia.png)

![Formulario «Prueba la app antes que nadie» para solicitar acceso a las versiones de prueba](assets/formulario-testers.png)

---

## Lo que me llevo de este proyecto

- Al terminar cada ronda de revisión hacía capturas y pasaba Lighthouse. Así encontré a tiempo desbordes horizontales en móvil y botones del banner que no respondían.
- Probé el consentimiento en un navegador limpio en lugar de darlo por bueno: las cookies de Analytics pueden quedar en el dominio padre, y borrarlas solo en el host actual no basta.
- Con el doble opt-in de Brevo aprendí que el contacto no existe hasta que confirma, así que guardo algunos atributos en un paso posterior.
- Revisé cada texto de la web contra lo que la app hace hoy, para que la web solo prometa lo que la app cumple.
- Cuando migré a Astro, la documentación de la etapa React dejó de describir el código. Por eso en este caso de estudio solo cito datos que se pueden comprobar.

---

## Contacto

- Web: [tvsmartmatch.com](https://tvsmartmatch.com)
- Email: [info@tvsmartmatch.com](mailto:info@tvsmartmatch.com)
- Autor: David Pérez · [LinkedIn](https://www.linkedin.com/in/perezrodriguezdavid)

© TVSmartMatchPRO. Documentación publicada con fines de portfolio; el código y los datos del proyecto no se distribuyen.
