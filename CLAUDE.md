# Chiquilandia — web del cliente (tuweeb)

Dominio: **chiquilandia.tuweeb.com** · repo `turnoxok/chiquilandia` · cliente `chiquilandia` en la fábrica.
Salón de fiestas infantiles en Ciudad de Salta (Salta). Pasó de demo a cliente el 23/12/2026.

## Qué tiene
- Web 3D con su logo y sus colores (rojo #CF1518 dominante, blanco y acentos), copia del molde de demo al 23/12.
- Combos, reservas online, panel del dueño, galería, invitación (con invitaciones IA si se le cargan créditos) y mapa.

## Cómo se trabaja acá
- Este repo es **solo de este cliente**. Se trabaja solo lo que el cliente (o Ronaldo para él) pidió. Nada de pruebas ni ideas nuevas acá: eso va al chat máster y al repo `turnoxok/pruebas`.
- Hablarle a Ronaldo simple, corto y con voseo. Nada técnico.
- Antes de hacer algo, decir en una línea qué se entendió y qué no se va a tocar. Si algo no está claro, una sola pregunta. Nunca suponer.
- Si se habla de "lo de otro chat" u "otro repo", preguntar cuál.
- Decir que no cuando algo es riesgoso. Lo que anda no se toca.
- Palabras fijas: **apagar** = no se ve pero queda guardado; **sacar/borrar** = se elimina; **probar** = aparte, sin publicar; **publicar** = en vivo.
- Al terminar algo, actualizar esta hoja (sección "Estado") y avisarle a Ronaldo en una línea.

## Dónde vive cada cosa (para Claude)
- Se publica con GitHub Pages desde `main`, con el dominio del archivo `CNAME`. Todo lo que se sube a `main` queda en vivo para el cliente.
- `index.html` lo genera el editor: Ronaldo publica el 3D desde el admin de tuweeb → ficha del salón → editor → «Publicar en su web». **Eso reemplaza `index.html` entero.** Lo que tenga que quedar en la web va en el proyecto del editor o en archivos aparte (`tema.js`, páginas, `panel/`, `reservar/`), nunca solo a mano en `index.html`.
- **Armado automático** (`.github/workflows/armar-web.yml`): cuando el editor sube un `index.html` sin armar, GitHub lo arma solo en unos minutos con las herramientas de `turnoxok/demo` (`app.js` + piezas `bk-*`), desde cero y siempre con el paquete liviano. Si falla no sube nada y la web queda como estaba.
- El editor del cliente es `editor.html` de este repo; su 3D guardado va adentro (`embedded-project-b64`).
- Reservas y panel: usan la fábrica de tuweeb (`reservar/config.json` y `panel/config.json`, con `"cliente": "chiquilandia"`). Pagos, vencimientos y suspensión se manejan desde el admin de tuweeb (demo.tuweeb.com/admin).
- `tema-datos.json` y `planes-datos.json`: copias de su marca y sus combos para abrir al instante; las actualiza sola la fábrica (copias rápidas).
- Colores del 3D: en la ficha del admin («Demo original» → «Sitio web») la casilla «El 3D toma solo los colores de la marca». Prendida: el 3D se pinta solo con su marca. Apagada: se ve con los colores del editor.
- Ícono, imagen para compartir (`assets/marca/og.jpg`), títulos de las páginas, `robots.txt`, `sitemap.xml`, `llms.txt`, datos para Google en `planes.html` y el panel instalable los arma la fábrica. Para rehacerlos (por ejemplo si cambia el logo): ficha → «Sitio web» → «Rehacer ícono e imagen para compartir». Si se tocan a mano, esa opción los pisa.

## Estado
Revisado el 2026-12-23.

**Anda**
- 2026-12-23 · Sitio creado con «Pasar a cliente» en chiquilandia.tuweeb.com, con su 3D guardado, reservas conectadas a su planilla y acceso al panel para el dueño.
- 2026-12-23 · Títulos y vista al compartir de todas las páginas con su nombre, imagen para compartir (logo sobre su rojo), ícono del sitio y del panel, `robots.txt`, `sitemap.xml`, `llms.txt` y datos para Google. Link limpio (sin `?d=`).
- 2026-12-23 · Marca nueva, pedida por Ronaldo: rojo #CF1518 dominante, blanco para letras y acentos rosa #CF3780, naranja #EF9D16, azul #2A3F92 y verde #71A42E. Logo nuevo «Salón de eventos» en todo el sitio (`assets/marca/logo.svg`) y con volumen en el 3D (`logo-fondo.svg` silueta blanca + `logo-letras.svg` letras rojas). Páginas con fondo rojo y cada combo con su color. WhatsApp y mapa andando.
- **Ojo:** los colores y el logo de la web salen del bloque «CHIQUILANDIA: marca propia» de `tema.js` y mandan sobre la ficha del admin y el panel. Si cambian, se cambian ahí. Sigue valiendo aunque se vuelva a publicar el 3D desde el editor.
- 2026-12-23 · ChiquiCombo 1, 2 y 3 reales (precio, cantidades e invitados extra) cargados en el panel, sacados de su folleto (elsitiodelpelotero.com). La descripción del panel admite 400 letras: las listas de menú y de «qué incluye» están en `planes.html` (`LISTAS`, por número de combo). Los textos y preguntas de ejemplo se reemplazan por los reales desde `tema.js` (`TXT`, `REAL`); si se cambian en el panel, manda el panel. Ojo: su seña NO congela el precio.
- 2026-12-23 · Datos que pasó Lorena (el salón) por WhatsApp, cargados en el panel: turnos todos los días 12 a 14:30, 15 a 17:30 y 18 a 20:30, más viernes y sábado 21 a 23:30; ChiquiCombo 1 para 60 personas; seña fija de $100.000 y saldo al terminar el evento; media hora extra $70.000; se entra 5 minutos antes. Los turnos viejos del molde quedaron pausados.
- 2026-12-23 · Tótem del 3D: dice «MEDIA HORA EXTRA $70.000» (antes, la promo del molde «LUN A JUE 30 MIN EXTRA»). Está en `tema.js` (`TOT`), dibujado: si cambia el precio hay que rehacerlo. En los combos se avisa que de lunes a jueves el horario es flexible y se arregla por WhatsApp (texto fijo en `planes.html`). El horario especial se carga a mano: un turno que valga solo ese día y después la reserva.
- 2026-12-23 · Invitados extra al reservar, en los tres combos (precios confirmados por Ronaldo). Combo 1: $5.000 niño o adulto, precio del panel (Planes → Invitados extra), se suma solo al total de la reserva (`extrasSolo`). Combos 2 y 3: $6.300 niño / $7.000 adulto (el 2 cambió hoy, el folleto decía $5.300 / $6.100), en `reservar/config.json` → `extrasPlan`: la web muestra el total con extras, pero en el panel la reserva entra con el precio del combo y los extras van en la nota («INVITADOS EXTRA… Total con extras»); el salón corrige el total a mano. **Ojo:** van por nombre de combo; si cambia el nombre o el precio, cambiarlo ahí también (y el texto del combo en el panel).
- 2026-12-23 · Imagen para compartir (`assets/marca/og.jpg`) rehecha a mano con el logo nuevo. «Rehacer ícono e imagen» del admin la pisaría con el logo de la ficha (el viejo, si no se cambió).
- 2026-12-23 · 3D: los pastos y el piso no proyectan sombra (salía cuadrada, porque son planos cuadrados con puntas recortadas). Está en `tema.js`, en `aplicarObjetos`.
- 2026-12-23 · Reservas: el asistente va cumple → combo → invitados extra (con su costo y el total) → día → horario → resumen. Se prende con `"comboPrimero": true` en `reservar/config.json`; ya no pregunta cuántos van en total. Desde «Reservar este combo» entra con el combo ya elegido (`?plan=`). El cupo sale del combo (el 1, de «60 personas» en su descripción del panel: no sacar ese texto). El nombre y la edad del cumpleañero van en la nota.
- 2026-12-23 · Cambios de la dueña: barrio en la dirección («Los Tiatines 83, Tres Cerritos, Salta Capital», fijada en `tema.js`); etiquetas de combos con su lista real de juegos; se sacaron mini disco (con bola y luces), máquina de humo y tele: **no volver a ponerlos** aunque estén en el folleto; se sumaron zona blanda, coffee para grandes, frío/calor, baños, cambiador, galería techada, escenario y candy bar (`REAL` en `tema.js`, `LISTAS` en `planes.html`). A confirmar con ella: 21 a 23:30 todos los días en verano, consolas.
- 2026-12-23 · Segunda tanda de la dueña: etiquetas y lista del Combo 1 con su detalle nuevo (personal, pelotero de 2 pisos, casa de arte, zona blanda completa, trono, tarjeta de invitación, 70 adultos con coffee, galería techada); «primer pelotero de Salta» en combos, galería, pie del 3D, buscadores y `llms.txt`; capacidad 70 niños + 70 adultos. Menú de los combos 2 y 3: **sin arrollado de dulce de leche**; las cosas dulces van en una lista aparte (`LUNCH` en `planes.html`).
- 2026-12-23 · **Animación con premios y pintacaritas: solo de regalo de lunes a jueves** (confirmado), nunca como incluidos siempre. Está en las etiquetas, los horarios de cada combo, «Todo lo que incluye» y las preguntas. Falta saber hasta cuándo va la promo.
- 2026-12-23 · Panel → «Mi web»: buscador de dominios también para este cliente y nombre real de su plan (`"plan": "logo"` en `panel/config.json`, $149.000). Son cambios propios en `panel/app.js`: si se copia el panel de demo, se pierden. El dominio elegido se guarda en el pedido o, si la fábrica no lo acepta, se avisa por WhatsApp.
- 2026-12-23 · Reservas de enero de la agenda en papel, cargadas a mano en el panel (13 de 14, comprobadas como ocupadas en la web). Las que no tenían combo van con ChiquiCombo 1 y «COMBO A CONFIRMAR» en la nota: los papás definen combo y cantidades hasta 2 días antes. La seña figura en Caja con la fecha de carga; la real está en la nota. Los datos de los clientes viven solo en el panel: **no ponerlos acá, el repo es público**.

**A medias**
- Falta cargar la reserva del sábado 9/1 de 11:30 a 14:30 (el turno especial ya está creado, solo para ese día; se cortó la conexión al guardar: mirar primero si entró). Corregir un nombre en la del 9/1 a las 18 y borrar la reserva de prueba de Ronaldo (2/1 a las 15).
- Agenda: faltan páginas de enero (1, 6, 7, 10 a 13, 18 a 21, 24 a 27), el resto de diciembre y de febrero en adelante.
- «Mi web», saldo y alias: el saldo sale del «Monto total acordado» de la ficha en el admin (149000) y el alias para pagarle a tuweeb, de Ajustes del admin (vale para todos los clientes). Los carga Ronaldo. El comprobante de un cobro cargado en el admin no se muestra en el panel: es un cambio de la fábrica (chat máster).
- Editor del 3D: `tema.js` borra el `?d=` de la dirección también en `editor.html`, y por eso no aparecen «Guardar en la ficha» ni «Publicar en su web». Además el 3D guardado en `editor.html` es el de Planeta Niños. Ronaldo pidió dejarlo así por ahora (23/12). No usar «Traer el 3D de su web» hasta corregirlo.
- `index.html`, `app.js` e `invitacion.html` conservan datos ocultos de Planeta Niños (texto para buscadores, dirección y WhatsApp de respaldo). Pendiente de limpiar.
- Dirección: se muestra «Los Tiatines 83, Tres Cerritos, Salta Capital» (fijada en `tema.js`) mientras el panel tenga solo «Los Tiatines 83»; si en el panel (Ajustes) se carga otra, manda esa.
- Fotos: 12 reales de su folleto (`assets/galeria/chiqui-*.webp`), chicas de origen (370 px) y agrandadas; pedirles las originales. Si suben fotos propias en el panel, la galería muestra esas.
- Google Search Console y Bing: sin verificar todavía (se suman cuando Ronaldo tenga los códigos).
