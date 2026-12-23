# Chiquilandia — web del cliente (tuweeb)

Dominio: **chiquilandia.tuweeb.com** · repo `turnoxok/chiquilandia` · cliente `chiquilandia` en la fábrica.
Salón de fiestas infantiles en Ciudad de Salta (Salta). Pasó de demo a cliente el 23/12/2026.

## Qué tiene
- Web 3D con su logo y sus colores (rojo #d01317 y blanco), copia del molde de demo al 23/12.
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

**A medias**
- Dirección: en reservas aparece «Tu dirección, tu ciudad» hasta que se cargue la dirección real en el panel (Ajustes).
- Combos, horarios y fotos: son los del molde; hay que cargar los reales en el panel.
- Google Search Console y Bing: sin verificar todavía (se suman cuando Ronaldo tenga los códigos).
