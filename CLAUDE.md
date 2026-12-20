# Memoria del proyecto: discover

## Propósito
Investigación de mercado y prospección B2B de servicios digitales: web, SEO, redes y Google Ads para empresas medianas de Miami-Dade y Broward.
Desde la v6 (decisión del usuario, 2026-09-26), Funnel 26 es también una puerta de «estudio de caso de embudo» por usuario, para B2B y B2C.
  - Todo el análisis es gratis. De cada lista se ven los 3 primeros resultados reales; la lista completa y la ejecución van en la «campaña completa», el CTA final, que capta el lead con un formulario de 3 campos. Con cuenta (equipo) se ve todo (decisión del usuario, 2026-09-28).
  - El tablero de prospección se mantiene como vista detallada.

## Reglas de datos
- Todas las cifras llevan su fuente (URL). Si no están verificadas en la fuente primaria, se marcan como "estimado".
- Nunca inventar empresas. Toda fila de prospecto necesita su `fuente_url`.
- Solo fuentes públicas y gratuitas: Census, Sunbiz, DBPR, tax collectors, municipios y directorios públicos.
- Las columnas normalizadas de estado web son: Sin sitio web · Sitio obsoleto · Presencia desordenada · Tiene web (auditar) · No verificado.
- Prioridad A = puntaje ≥ 6 **y** señal de tamaño (≥ 10 empleados/camiones o fundada ≤ 2000). Si la empresa está Inactive en Sunbiz, se marca Descartada.

## Estilo de entregables (Excel)
- Fuente Arial. Tinta `#1F2937`, acento `#0E7C86`, gris `#6B7280`, líneas `#E5E7EB`. Sin cuadrícula. Estilo minimalista.
- Los inputs editables van en texto azul `#0000FF`, y las columnas que hay que completar llevan fondo `#FFF9DB`.
- Las tablas dinámicas deben ser nativas (DataPilot vía LibreOffice UNO, en `research/scripts/pivot_uno.py`).

## Entorno
- En la sesión cloud, la red bloquea Census, Sunbiz y los portales de los condados, tanto en bash como en WebFetch. Solo funciona WebSearch.
- LibreOffice Calc se instala con: `apt-get install --no-install-recommends libreoffice-calc`.

## Funnel 26 (sitio web)
- Es la página `/funnel26/` de focoworking.com. Vive en el repo `focoworking/FOCO`, en `producto/funnel26/`, y sigue el mismo patrón que Online Consulting (`producto/nivel`).
- Flujo de datos: Excel → `research/scripts/export_funnel26.py <FOCO>/producto/funnel26/datos.js` → `npm run pages` lo empaqueta en `public/funnel26/`.
- Estilo (v9.4, archivado, pedido del usuario 2026-12-20): misma marca que focoworking.com (`src/styles/tokens.css` de FOCO). Índigo `#0F1744`, hondo `#0B1134`, medio `#1C3163`, índigo-700 `#2a4a8c`, oro `#D6B585`, blanco `#FEFFFF`, gris `#C6C7C9`, texto sobre índigo `#d9d4cb`. Sin negro ni amarillo. Esquinas rectas (radio 0). Helvena (texto) y Montvolca (titulares, siempre mayúsculas, un solo peso) autoalojadas en `/funnel26/fuentes/` (las copia `construir.mjs` desde `src/fonts/`); sin Google Fonts. El oro va en la acción principal y acentos; nunca texto oro sobre claro (1,8:1): en claro el acento es índigo. Eyebrow = cuadradito oro + versalitas. Logo de 3 barras en `currentColor`. Las rampas de datos (estados web, donas, mapa) NO se tocan: están validadas para daltonismo. Colores de estado web: sin web `#c44429` · deficiente `#aa8d0e` · no verificado `#9a66ff` · tiene web `#0fa383`. La serie simple va en azul `#588cff`. Donas: categórica `#3987e5 #d95926 #199e70 #c98500 #d55181 #008300 #9085e9`, «Otras» `#5b5d63`, antigüedad en rampa ordinal `#9ec5f4 #6da7ec #3987e5 #256abf #184f95`.
- Botón «Volver al sitio web» (`[data-volver]`) en la barra y el pie de la portada, la cabecera del estudio y la del tablero: ES → `/es/`, EN → `/`. En pantallas estrechas solo la flecha (texto oculto visualmente, no `display:none`).
- La página no lleva meta noindex, porque el workflow de producción aborta si lo encuentra. Desde v9.3, `index.php` manda `X-Robots-Tag: index, follow` solo en la portada pública (GET sin parámetros ni cookie `f26`) y `noindex` en todo lo demás. La portada lleva canonical y Open Graph, y está en el sitemap.
- Acceso con clave: `index.php` (plantilla `acceso.php`) valida contra el hash bcrypt de `acceso.json` o del secreto `FUNNEL26_HASH`. La app va incrustada en el PHP, así que no hay ningún archivo estático con datos. El workflow de producción falla si los datos salen sin sesión.
- Filtros: condado, ciudad (chips con conteo o clic en el mapa), nicho, industria, estado web, prioridad y búsqueda, más el filtrado cruzado desde las donas.
- Mapa: SVG propio con los condados de `mapa.js` (generado por `research/scripts/mapa_funnel26.mjs` con us-atlas, en el corredor urbano) y las ciudades de `data/coordenadas.py`. Debajo va la ficha de la ciudad elegida. Si se añade una ciudad nueva, hay que agregar sus coordenadas.
- Nicho comercial: `research/scripts/nichos.py` (40 nichos). Si la fila trae su nicho explícito se respeta; si no, se aplican las reglas en orden. Los lotes nuevos van en `data/amp_*.json`, con el campo `nicho`.
- Portada (estilo archivado, v9: opción B elegida por el usuario, 2026-09-29, inspirada en la estructura de lemarketinghub.com): landing editorial en ES/EN.
  - Estilo: ver «Estilo (v9.4)» arriba. Portada sobre índigo hondo, titulares Montvolca, oro en acción principal, subrayado del titular y franja de cifras.
  - Orden:
    1. Barra con logo, secciones, ES/EN, cuenta y CTA.
    2. Hero «Deja de adivinar quién te compra» con el buscador `#q` y una tarjeta de ejemplo del tablero (marcada como ilustrativa).
    3. Marquesina de fuentes.
    4. Recorrido «De desconocido a cliente» en 4 etapas.
    5. Cómo funciona, en 3 pasos.
    6. Gratis frente a campaña.
    7. Cifras reales del build (`__CIFRAS__`).
    8. Logos en blanco sobre marino.
    9. Preguntas frecuentes.
    10. Cierre marino con un segundo buscador.
  - Animaciones (todas se apagan con reduced-motion):
    - titular palabra a palabra y subrayado que se pinta;
    - contadores y apariciones escalonadas al bajar;
    - recorrido que se enciende en orden;
    - tarjeta con inclinación 3D y botones magnéticos;
    - marquesinas, preguntas con apertura suave y brillo en el cierre.
  - La portada anterior (amanecer amarillo sobre planeta) queda retirada.
  - Búsqueda sin sesión: cifras agregadas (`?buscar=`, sin nombres), luego acceso con clave y tablero `?app=1&q=`.
  - Búsqueda con sesión: va directo al tablero.
  - «Crear cuenta»: acceso con clave + «Pedir acceso» → https://focoworking.com/quote.html.
  - Una sola búsqueda gratis por IP (v9.1, pedido del usuario): sin sesión, `?estudio=1` guarda un hash sha256 con sal de la IP en `../f26-datos/gratis/` durante 365 días (`F26_GRATIS_DIAS`). Ajustar el mismo estudio no cuenta. Una consulta distinta recibe 402 y se abre el diálogo de clave con el aviso y el botón «Pedir acceso». En las pruebas locales hay que borrar `f26-datos/gratis`.
  - Endurecido en v9.2: `q` vacío → 400; como mucho 8 versiones por IP (`F26_GRATIS_AJUSTES`; los ajustes también cuentan); `zona=geo` anónimo solo en Florida y en rejilla de 0,05°; como mucho 4 estudios anónimos a la vez (503). `?buscar` sin sesión no compara con nombres de empresa.
- Medición GA4 (v9.2): misma propiedad y mismo consentimiento que el sitio (`focow:analitica`, nada de Google antes de aceptar). Aviso `#f26-consent` en la esquina derecha (ancho completo en móvil), marino `#0b1d3a`. Eventos `f26_*` + `login` + `generate_lead`; nunca el texto que escribe la persona ni `?q=`. Tabla de eventos en `producto/funnel26/README.md`. En GA4 hay que marcar `generate_lead` como evento clave.
- Búsqueda (v5.1): `producto/funnel26/tesauro.js` (conceptos por nicho con sinónimos ES/EN y similares; sectores NAICS; palabras vacías) y `busqueda.js` (motor), portado a PHP en `acceso.php` (`f26_buscar`); si cambia uno, cambia el otro y hay que volver a comprobar la paridad.
  - «Miami» a secas = condado Miami-Dade.
  - Un concepto concreto manda sobre el sector.
  - Radio de 40 mi desde el dispositivo, con límite propio de espera y sin guardarse en el servidor.
  - Misma estructura para todos; solo cambia el contenido.
  - Para añadir un nicho nuevo hay que darlo de alta también en el tesauro.
- Ayuda a la escritura (v8.4, pedido del usuario):
  - Autocompletar en `#q`, `#e-q` y `#e-cli` con el vocabulario `VOCAB` (nichos, lugares y términos del tesauro).
  - «¿Quisiste decir …?» con Damerau-Levenshtein (≤1 hasta 6 letras, ≤2 desde 7) y reducción de letras repetidas. Nunca se corrige sin que el usuario acepte («Sí, corregir»).
  - Los sinónimos y similares NO se muestran en el caso: solo «Entendimos: <concepto>».
- Estudio guiado (v6):
  - La búsqueda de la portada abre una guía de 4 pasos (qué vendes / a quién / dónde / objetivo + ticket y presupuesto).
  - El motor es `producto/funnel26/estudio.php` (`?estudio=1`). Las referencias de conversión están en `F26_REF`, con fuente, y el método en `research/metodos_funnel.md`.
  - El estudio cubre: mercado bottom-up, embudo pagado y directo, clientes o competencia, canales, plan 30-60-90, legal y fuentes.
  - Al iniciar sesión se vuelve al estudio (`?ver=1`).
  - Estilo: índigo `#0b1134`→`#1c3163`, con acento oro y tarjetas translúcidas; el PDF sale en claro (Arial, `#1F2937`, acento `#0E7C86`).
- Motor maestro (v7): el estudio no se centra en la web. Tiene tres capas, que se consultan desde el servidor (`producto/funnel26/fuentes.php` → `_fuentes.php`):
  - OSM Overpass: la competencia y, en B2B, los clientes objetivo. La web, el teléfono y el horario son solo atributos.
  - Census: CBP 2022 (NAICS) y ACS 5 años. El Geocoder da el condado.
  - Estudio verificado FOCOw.
  - Cada concepto y sector del tesauro lleva `osm` y `cbp`; un nicho nuevo necesita ambos.
  - El paso 2 B2B pregunta «¿A qué tipo de empresas?» (`clientes`).
  - Caché en `../f26-datos/cache`: 30 días para el Census, 1 para OSM y 90 para el geocoder.
  - `?diag=fuentes` hace el diagnóstico en el deploy (solo avisa). `F26_MOCK_FUENTES` sirve para probar sin red.
  - Se atribuye a OSM (ODbL) y al Census.
  - Census: la API exige clave. Sin ella responde 302 hacia `missing_key.html`, tanto desde GoDaddy como desde GitHub Actions. Hace falta el secreto `CENSUS_API_KEY` en FOCO, que es gratis (api.census.gov/data/key_signup.html). Con él, `censo.mjs` genera en el deploy la instantánea de Florida (`_censo.php`) y el motor consulta en vivo fuera de FL (focoworking/FOCO#34).
  - Overpass: overpass-api.de a veces da 504; `f26_osm` pasa entonces a kumi.systems.
- Guía conversacional (v7.1):
  - Cada concepto del tesauro trae `publico` (b2b/b2c/ambos) y `compradores`, que preseleccionan el paso 2 y sugieren clientes en chips.
  - Encima de cada paso va un resumen vivo y clicable.
  - Con ratón o dedo, al elegir zona o B2C se avanza solo (evento click, con guarda de puntero); con teclado no.
  - «Ajusta tu estudio» regenera el resultado sin rehacer la guía. Su botón es secundario, porque el oro es solo para la acción principal.
  - Todo nicho nuevo debe llevar `publico` y `compradores`.
- Estudio en 6 pasos (v8, pedido por el usuario tomando como modelo el artículo de ENyD «Cómo hacer un estudio de mercado en 6 sencillos pasos»):
  - Los pasos son: Objetivos · Áreas a investigar · Fuentes (secundarias + primarias: campo y encuesta) · Competencia · Análisis (DAFO + embudo) · Conclusiones (veredicto 0–100 + decisiones + plan + legal).
  - El objetivo por defecto es «viabilidad».
  - Mapa de oportunidad por ZIP: Leaflet de cdnjs con teselas de OSM invertidas a oscuro. OSM exige Referer y la página envía no-referrer, así que la capa usa `referrerPolicy: 'strict-origin-when-cross-origin'`; tras 3 errores pasa a CARTO `dark_all` (focoworking/FOCO#40). burbujas en rampa azul y top 5 numerado. Con sesión, puntos de la competencia `#d95926` y de los clientes `#199e70`.
  - Veredicto: alta `#0fa383` ≥65, media `#e0b43a` 45–64, baja `#ff8a70`.
  - Cifras grandes en formato compacto: «$4,8 mil M» / «$4.8B».
  - La cabecera clara del tablero también va en la guía y el estudio (88 px; 72 px en móvil), con el menú por pasos (tecla M).
  - Pedidos del usuario: Google Business solo con enlace a Google Maps (sin Places API, de pago); entrega por fases.
- Tablero de decisión (v8.1, estilo archivado):
  - 6 mosaicos en rejilla de 3 columnas (2 en tablet y móvil), con borde superior de semáforo, y cada uno lleva a su panel.
  - Cada panel lleva código `1.1–6.4` (chip `#9ec5f4` sobre `#06142a`), icono de línea, título, «Para decidir: …» y una lectura rápida.
  - Semáforo: ok `#0fa383` · a vigilar `#e0b43a` · alerta `#ff8a70` · neutro `#9ec5f4`.
  - Los paneles se generan con marcadores `§pan:clave§` y `cab()`.
- Campaña completa (v8.3, estilo archivado):
  - Sección final con degradado oro-índigo y borde oro translúcido.
  - Portada de documento clara, girada −2,5°, con las cifras del estudio; al lado, la lista con ✓ verdes y el formulario oscuro.
  - Barra fija índigo con el botón oro (ancho completo en móvil).
  - Los leads se guardan en `../f26-datos/leads.jsonl` y se reenvían a FORM_ENDPOINT o, si no hay, por `mail()` a hello@focoworking.com.
- Barra superior del tablero (estilo archivado): bloque claro `#f3f1ec`, tinta índigo `#0b1134`, sobre cuerpo índigo. Lleva isotipo (3 barras índigo), FUNNEL’26 (Helvena 800) con el subtítulo «Estudio de Mercado» (versalitas), «Volver al sitio web», Menú, Mi cuenta (Perfil, Consultas PDF · historial, Suscripciones, Salir) y «Obtén tu potencial» → focoworking.com/discover (índigo con texto oro). Sin pestañas. Cabecera alta (132 px) con la marca centrada y grande (isotipo ≤76 px, título ≤62 px); Menú a la izquierda; Mi cuenta y CTA a la derecha. Se compacta a 76 px al bajar. Línea oro de progreso.
- Navegación: Menú a pantalla completa (botón magnético o tecla M) que se abre en círculo desde el botón, con secciones numeradas en tipografía grande (Montvolca, tracking −0.035em), letras que ruedan al hover, las demás atenuadas a .28 y vista previa con cifra viva y número en contorno. Curva `cubic-bezier(.76,0,.24,1)`. Respeta reduced-motion. Referencia pedida: zalak-patel.com (no accesible desde el sandbox).
- **Regla GoDaddy:** el hosting inyecta en cada HTML su script `img1.wsimg.com/traffic-assets/js/tccl.min.js` antes del primer `</body>`. Nunca poner `</body>`, `</html>`, `</head>`, `</script>` ni `<!--` dentro de un `<script>`: se escriben `<\/body>`. Si no, parte el script en dos («Unexpected end of input»). `construir.mjs` lo impide, y el deploy comprueba con `?diag=app` que la app llega intacta hasta `<!--f26-fin-app-->`. El servidor es LiteSpeed, con PHP 8.3.
- Publicar: PR a `main` de FOCO → deploy FTP automático. Tras un squash merge, la rama se rehace desde `origin/main` antes de seguir.

## Estado
- v1 (2026-09): 95 prospectos, 4 tablas dinámicas, matriz de oportunidad. Rama `claude/miami-market-research-pun0i6`.
- v1.2 (2026-09): contactos de 92/95 empresas (`data/contactos.json`), reclasificación de estado web, 6 analizadores tipo dona y registro BTR de Miami-Dade en vivo (sin probar desde el sandbox).
- Estilo de respuesta en el chat: el usuario pidió hablar «cavernícola» (frases mínimas, sin relleno) el 2026-12-19.
- Regla de privacidad: solo datos comerciales públicos; se omiten direcciones residenciales, celulares y correos personales.
- v2 (2026-09-24): PUBLICADO en focoworking.com/funnel26/ (focoworking/FOCO#16 fusionado, deploy verde). 192 prospectos, 15 industrias, 22 ciudades. Acceso con clave vía PHP (hash en producto/funnel26/acceso.json; la clave en claro NO se versiona, se entregó por chat).
- v2.1 (2026-09-24): filtro por ciudad publicado (focoworking/FOCO#17).
- v3 (2026-09-26): mapa con ficha por ciudad, nichos y 285 prospectos en 29 ciudades (focoworking/FOCO#18). Nota: el tope de 200 WebSearch por sesión se comparte entre todos los subagentes.
- v3 (2026-09-25): mapa del Sur de Florida con ficha por ciudad, 40 nichos (`nichos.py`) y 285 prospectos (focoworking/FOCO#18).
- v4 (2026-09-26): asistente virtual. Es `producto/funnel26/asistente.php`, que se publica como `api.php`, sobre el SDK PHP de Anthropic (claude-opus-5, con web_search/web_fetch).
  - Herramientas: consultar_prospectos, resumen_mercado, agregar_prospecto, actualizar_prospecto y aplicar_filtros.
  - Toda escritura exige una fuente vista en la misma consulta. Las altas se marcan con `origen: asistente` y `sunbiz: Pendiente`, y hay registro y deshacer.
  - Los datos vivos van en `vivos.php`, fuera de la carpeta pública (`../f26-datos`), y el tablero los suma a `datos.js` al cargar.
  - Acceso: exige sesión, un token CSRF (meta `f26-csrf`) y un tope de 40 preguntas/hora. Todo `_*` está bloqueado.
  - Despliegue: `composer install -d producto/funnel26` → `empaquetar-sdk.php` → `_lib.phar` (un solo archivo: el FTP de GoDaddy cortó la conexión subiendo ~2.800 archivos). `_config.php` se genera desde el secreto **ANTHROPIC_API_KEY** (entorno production); sin él, el asistente queda desactivado.
  - `export_funnel26.py` exporta ahora `parametros` (pesos del puntaje) para que el asistente puntúe igual que el Excel.
  - Prueba local: `php -S` + un mock de la API con `ANTHROPIC_BASE_URL`.
- v4.1 (2026-09-26): menú dinámico (focoworking/FOCO#21).
- v4.2 (2026-09-26): barra superior clara + Mi cuenta. Las consultas al asistente se guardan en `vivos.php` (`consultas`, las últimas 200) y se exportan a PDF (focoworking/FOCO#22).
- v4.3 (2026-09-26): pestañas de sección recuperadas en la barra (focoworking/FOCO#23).
- v4.4 (2026-09-26): el tablero arranca sin esperar a `api.php` (antes un `await` de módulo lo dejaba vacío si el servidor tardaba). Los datos vivos se suman con un límite de 8 s, `flock` tiene un límite de 3 s y hay un aviso visible de errores JS (focoworking/FOCO#24). Regla: nunca bloquear el arranque del tablero con red.
- v4.5 (2026-09-26): arreglado el tablero roto en producción por la inyección de GoDaddy dentro de la plantilla PDF (focoworking/FOCO#25–#27).
- v4.6 (2026-09-26): cabecera alta centrada, sin pestañas (focoworking/FOCO#28).
- v5 (2026-09-26): portada bilingüe con búsqueda gratuita agregada (focoworking/FOCO#29). Solo la portada está traducida; traducir el tablero al inglés queda pendiente.
- v5.1 (2026-09-26): búsqueda inteligente + radio de 40 mi (focoworking/FOCO#31).
- Investigación de métodos (2026-09-26): `research/metodos_funnel.md`. Conclusión: mantener la raíz (B2B, brecha digital) y añadir intención, auditoría por prospecto, SAM/SOM, outreach personalizado, velocidad de respuesta y flywheel.
- v6 (2026-09-26): estudio de caso guiado por usuario (focoworking/FOCO#32).
- v7 (2026-09-26): motor maestro de búsqueda con OSM, Census y el estudio verificado (focoworking/FOCO#33). En el sandbox está probado solo con mocks; la conexión real se comprueba con `?diag=fuentes` en el deploy.
- v7.1 (2026-09-26): guía conversacional con perfil, chips, resumen y ajuste en el resultado (focoworking/FOCO#35).
- Census activo (2026-09-28): el secreto `CENSUS_API_KEY` está en FOCO, la instantánea de Florida cubre 67 condados y 63/63 NAICS, y CBP/ACS en vivo responden 200 desde GoDaddy. Overpass principal a veces falla (504); el motor pasa a kumi.systems.
- v8 (2026-09-28): estudio de mercado en 6 pasos, mapa de oportunidad por ZIP, ventas y tendencia (QCEW + Economic Census), negocios con Google Maps y CSV, y cabecera con menú en el estudio (focoworking/FOCO#36).
- v8.1 (2026-09-28): tablero de decisión, paneles identificados y vista gratuita con el top 3 (focoworking/FOCO#37).
- v8.2 (2026-09-28): introducción comercial en la portada (focoworking/FOCO#38).
- v8.3 (2026-09-28): campaña completa como CTA final con captación de leads (focoworking/FOCO#39).
- v8.4 (2026-09-29): autocompletar y corrección con permiso, sin sinónimos en pantalla (focoworking/FOCO#41).
- v9 (2026-09-29): portada nueva, opción B (focoworking/FOCO#42).
- v9.1 (2026-09-29): una búsqueda gratis por IP y «Pedir acceso» → quote.html (focoworking/FOCO#43).
- v9.3 (2026-12-19): leads en Mi cuenta con respuesta rápida, acuse por email al lead y portada indexable (focoworking/FOCO#48).
  - El panel lleva reloj (verde ≤5 min · ámbar ≤1 h · rojo), WhatsApp o email prellenado en el idioma del lead y estado (nuevo/contactado/propuesta/ganado/perdido) en `leads-estado.json`.
  - El endpoint es `?leads=1`: exige sesión y, para el POST, CSRF en `X-F26-CSRF`.
- v9.4 (2026-12-20): marca FOCOw (índigo/oro, Helvena/Montvolca, esquinas rectas) y «Volver al sitio web» en portada, estudio y tablero (focoworking/FOCO#49). Pendiente menor: GoDaddy sirve los .woff2 con `no-cache` pese al `.htaccess`.
- v9.2 (2026-12-19): medición del embudo en GA4 y cinco arreglos de la auditoría de seguridad: 2 medios (estudio anónimo sin límite y amplificación de DoS) y 3 bajos (fuerza bruta en paralelo, nombres por `?buscar`, fórmulas en el CSV). La privacidad declara la cookie `f26` (focoworking/FOCO#47).
- Pendiente (orden recomendado tras v9.3): auditoría web por prospecto; estudio de pago con Stripe; aviso legal TCPA/CAN-SPAM para el contacto. Además: la segunda fase podría sumar las ventas gravables del Florida DOR (Form 9/10) si se confirma su formato; guardar los estudios por usuario (historial en Mi cuenta); cuentas reales; ampliar la muestra por nicho con el asistente; el estudio solo cubre Miami-Dade/Broward, así que fuera de ahí el radio avisa y muestra todo; ampliar la cobertura; tablero en inglés; cuentas individuales y suscripciones reales si el tablero se vende a clientes; validar en Sunbiz los 38 prospectos A; cubrir Design District, Downtown, Little Haiti y fábricas de confección; verificar los 18 "No verificado"; reducir el peso de Hialeah (48/285) y cubrir Miami Lakes, Cutler Bay, Lauderhill y Deerfield, además de limpieza, concesionarios y limusinas; guardar las etapas del pipeline en el servidor; confirmar en producción la consulta BTR en vivo; buscar la capa BTR de Broward.
