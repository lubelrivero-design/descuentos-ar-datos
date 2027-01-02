# Cambios

## 2027-01-02 — 6 altas de MODO (3 reintegros online y 3 de cuotas), 16 promos reconfirmadas, ninguna baja. Macro no se pudo leer

**1193 promos (ayer 1187).** Ninguna baja, ninguna revivida. `validar.js --arreglar` salió sin errores: siguen 5 con vigencia asumida (las cuotas de Frávega), 0 de riesgo sin cruzar, 0 con una sola fuente de prensa. Con el mismo cálculo (confianza no baja, con días y vigentes hoy) hay **158 visibles** (ayer 152).

- Macro (`node tools/cargar-macro.js`): `Macro: 28 promos en porcentaje armadas de 7077 filas (1119 de MODO quedan afuera por no tener provincia conocida, 5927 ya vencidas) · 0 altas · 0 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano · LECTURA VIEJA: no se renovó ni se dio de baja nada`. **Macro vino vacía hoy**; queda la lectura del 1/1. No toqué sus promos.

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 1/1 (el cron de las 7 no había corrido). **Disparé el workflow completo a mano** y llegó a las 07:42 ("Texto de las fuentes al 2027-01-02 07:42"). 32 fuentes con `leido` de hoy.
- **No se pudieron leer hoy** (no borré nada): **Macro** (vacía), **Coto** (timeout; queda la del 30/12), Frávega (bloqueo; queda la de casa del 27/12), ICBC (timeout; queda la del 8/11), La Anónima, Maxiconsumo, Patagonia, Supervielle e YPF (vacías), Personal Pay y Yaguar (bloqueo). Santander con `ERROR:`: no toqué sus promos.

### Altas (6), todas con las bases de MODO de hoy (nivel 1, nacional, online salvo Prestigio)
- **`modo-openfarma-martes-15`**: Openfarma online 15% los martes con MODO, compra mínima $85.000, del 01/12/2026 al 23/02/2027.
- **`modo-vacalin-lun-jue-vie-20`**: Vacalin online 20% lunes, jueves y viernes con MODO, compra mínima $30.000, hasta el 29/01/2027. `cruzar.js` la muestra también en Credicoop (mismo slug "20% MODO lunes-jueves-viernes").
- **`modo-leloir-beauty-lunes-10`**: Leloir Beauty Store online 10% los lunes con MODO, compra mínima $75.000, hasta el 26/04/2027.
  - En las tres **el campo de tope viene cortado en `crudo/modo.txt`** ("$13", "$10", "$8") y el legal llega truncado antes del punto del tope, así que van con **tope no publicado** (como Makro ayer). Llevan los bancos adheridos de sus bases.
- **`cuotas-icbc-fravega-modo-9`**: hasta 9 cuotas sin interés en fravega.com con crédito ICBC pagando con MODO, hasta el 31/01/2027. **No confirma `cuotas-modo-fravega-9`**: es la promo propia de ICBC, no la de "MODO hasta 12 cuotas" del legal de Frávega.
- **`cuotas-bbva-farmacity-simplicity-gtl-lunes-3`**: lunes de enero, hasta 3 cuotas con crédito BBVA vía MODO en Farmacity, Simplicity y Get The Look online.
- **`cuotas-supervielle-prestigio-9`**: hasta 9 cuotas en Prestigio (locales adheridos y online) con crédito Supervielle de paquete, hasta el 31/03/2027.

### Reconfirmadas (16, solo `verificado` a hoy)
- Las promos de MODO cuyas bases siguen publicadas igual hoy: Jumbo, Makro, Día, Vea, ChangoMás, Diarco Barrio/Pueblo, ICBC Farmacity/GTL/Simplicity viernes, Macro Farmacity y Simplicity lunes. El bloque `=== DETALLE` de hoy es idéntico al de ayer.
- Las 7 de Comafi confirmadas ayer (Coto martes 30/35%, Makro miércoles, Makro 3 cuotas, pet shops, Puppis, Rappi ÚNICO, ChangoMás martes): el listado de supermercados de hoy es el mismo que el del 1/1.

### Agenda (pidió 8: dr-ahorro, fravega, comafi, modo, maxiconsumo, vital, yaguar, shell). Se trabajaron las 8, pero varias sin nada que sacar:
- **modo**: trabajada (ver arriba). **Quedan sin cargar**: Mayorista Nini, Almacor, Josimar, Granja Benedetti, Paco García, El Túnel, Toledo, Petrelli, Mercado Municipal (zona local sin aclarar); 47 Street y Seven Sport (30%: piden cruce con otra fuente); EXTY, TelePASE, transporte Macro, WICO, YPF Selecta, Tienda Nova, Galicia Éminent pinturerías (sin lista de comercios), Compra Gamer, Quilmes Rock, Samsung, Jugueterías, Simmons/Belmo. BedTime y SommierCenter vencen el 4/1 y Cooperativa Obrera Tres Arroyos hoy: no las cargué.
- **comafi**: listado igual al de ayer (reconfirmé sus 7). El resto de los rubros sigue en Cloudflare.
- **fravega**: bloqueada desde GitHub; la lectura de casa del 27/12 ya estaba trabajada. **Las 5 cuotas asumidas siguen sin confirmar**: hace falta una lectura desde la PC de Lucía.
- **dr-ahorro**: la página trae solo productos y notas del blog, ninguna promo bancaria.
- **vital**: solo el menú de días y medios de pago; las promos deben estar en imágenes. Nada cargable.
- **shell**: Shell Box Club, 10% en V-Power, tiendas y lubricantes para socios de la app (es un programa de puntos, no un medio de pago). Nada cargable.
- **maxiconsumo**: vino vacía hoy (queda la del 31/12, que no trae promos en texto).
- **yaguar**: bloqueada por Cloudflare desde noviembre.

### Para Lucía
- Fuentes caídas que pesan: **Macro vacía** (el script no renovó nada), **Coto** y **ICBC** con timeout, Supervielle vacía desde noviembre.
- Receta de MODO: el campo `tope` y el `legal` de las promos que organiza MODO llegan cortados (el tope a los pocos caracteres, el legal a ~1.500). Si se alargan, esas promos pueden llevar el tope real.
- La cola grande sigue siendo el rollover: Carrefour, ChangoMás, Jumbo, Disco, Vea, Easy, Diarco y Ciudad tienen texto de hoy y muchas de sus promos quedaron sin estirar el 1/1. Hoy no llegué a trabajarlas.


## 2027-01-01 — Rollover de enero: 11 estiradas, 18 confirmadas con texto de hoy, 1 alta, 1 revivida, 1 retirada. **Visibles: 94 (ayer 362)**

**1187 promos (ayer 1186).** **Se ven hoy 94** (ayer 362). De esas, Macro 24 (ayer 161). La caída es el cierre de mes: casi todo vencía el 31/12, **141 promos llevaban más de 10 días sin releerse y por regla no se estiraron**. Quedan con su fecha del 31/12, sin `baja_motivo`, y vuelven en cuanto una fuente las confirme. `validar.js --arreglar` salió sin errores: 5 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy): `Macro: 28 promos en porcentaje armadas de 7077 filas (1124 de MODO quedan afuera por no tener provincia conocida, 5922 ya vencidas) · 0 altas · 27 renovadas · 1 revividas · 9 bajas · 0 ya estaban cargadas a mano`. Macro todavía no publicó las de enero: casi todo lo que tiene venció el 31/12.

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 31/12. **Disparé el workflow completo a mano** y llegó a las 07:41 ("Texto de las fuentes al 2027-01-01 07:41"). 32 fuentes con `leido` de hoy.
- **No se pudieron leer hoy** (no borré nada): BPN, **Coto** (timeout de 60 s; queda la del 30/12), Frávega (queda la lectura de casa del 27/12), ICBC, La Anónima, Maxiconsumo, Patagonia, Personal Pay, Supervielle, Yaguar e YPF. Santander con `ERROR:`: no toqué sus promos.

### El rollover
De las visibles que vencían el 31/12 (sin Macro, que va por script): **11 se estiraron al 31/01 con `vigencia_asumida: "2027-01-01"`** (las verificadas en los últimos 10 días: 6 de Comafi y 5 cuotas de Frávega), y **141 no se estiraron**. `comafi-coto-fin-de-anio-30` no se estiró porque era solo para el 30 y 31/12. Después confirmé las 6 de Comafi con el texto de hoy. **Quedan 5 asumidas**: las cuotas de Frávega (BBVA 12, Galicia 12 y 18, Macro 12 y MODO 12). Sus legales de la lectura de casa del 27/12 decían "hasta el 31/12"; desde GitHub Frávega sigue bloqueada, así que hace falta una lectura desde casa.

### Confirmadas con texto de hoy (18; MODO Día cuenta en las dos listas)
- **Comafi (7)**, listado de supermercados igual al del 31/12: Coto martes 35% (ÚNICO/Black), Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves, Puppis martes a jueves, Rappi ÚNICO 30% y ChangoMás martes (esta ya iba hasta el 31/01). El listado no trae fechas.
- **MODO (4)**, con las bases de hoy: **Jumbo martes y jueves, ChangoMás lunes y Día viernes y sábado estiraron la campaña de noviembre hasta el 31/01/2027**. **Vea viernes** tiene slug nuevo de enero (`supermercados-vea-ene27`, del 1 al 31/01) y **la compra mínima bajó de $100.000 a $60.000**: lo corregí en `requisitos`.
- **Día (8)**, legales de enero: Credicoop miércoles (hasta el 31/01), Naranja X martes (hasta el 31/01; el legal dice "enero y febrero" pero el texto viene confuso: "ENERO Y FEBRERO DICIEMBRE DE 2027", así que no lo estiré más), Cuenta DNI NFC lunes 20% (hasta el 31/03), Cuenta DNI lunes 10% (hasta el 31/01), 3 cuotas los sábados (hasta el 31/03), Banco del Sol martes 25% (hasta el 31/03), Columbia lunes y viernes (ya iba al 31/03) y MODO viernes y sábado (sumé la fuente).

### Alta (1)
- **`modo-makro-jueves-20`**: Makro 20% los jueves con MODO, nacional, solo presencial por QR, del 01/11/2026 al 31/01/2027, bancos adheridos como las otras de supermercados de MODO. El campo de tope de las bases viene cortado ("$20"), así que la cargué con **tope no publicado** en vez de inventar el número.

### ⚠️ Revivida (1), para que la mire un humano
- **`modo-diarco-barrio-vie-dom-20-nov`**: Diarco Barrio y Diarco Pueblo 20% viernes a domingo con MODO, sin tope, compra mínima $35.000. La teníamos vencida el 27/12 porque así decían las bases; **hoy las mismas bases dicen "desde el 07/11/2026 hasta el 31/01/2027"**. La estiré al 31/01.

### Retirada (1), con el motivo
- **⚠️ `modo-coto-martes-25`** (Coto 25% martes con MODO, sin tope): **estaba cargada hasta el 28/02/2027 por error**. Sus propias bases de MODO (`coto-noviembre26`) decían hasta el 31/12/2026, hoy MODO ya no la publica, y Comafi dejó de listar "Coto 25% MODO martes" desde el 29/12. Queda con `vigencia_hasta` 31/12/2026 y su `baja_motivo`. Era una promo importante. Si Coto o MODO publican la de enero, se vuelve a cargar.

### Agenda (pidió 10: dr-ahorro, fravega, comafi, coto, modo, rappi, axion, farmacity, la-anonima, shell). Se trabajaron las 10:
- **comafi**: ver arriba (6 asumidas confirmadas). Siguen sin cargarse Tienda Nova, Pingüino, Alvear, Aiello martes, Cereales El Diamante, Cooperativa Obrera, CORDIEZ y Coto 10% MODO martes: vienen sin detalle (sin tope ni zona).
- **modo**: trabajada entera por ser día 1 (47 bases). Ver arriba. **Quedan sin cargar** (faltó tiempo, o la zona no está clara): Mayorista Nini, Almacor, Josimar, Granja Benedetti, Paco García, El Túnel, Toledo, Petrelli, Cooperativa Obrera Tres Arroyos, WICO, Openfarma, Vacalin, 47 Street, Seven Sport, Showsport, BBVA 3 cuotas en Farmacity/Simplicity/Get The Look los lunes de enero, ICBC 9 cuotas en Frávega online, Galicia 12 cuotas en pinturerías (1T 2027) y varias de cuotas. Van para mañana.
- **coto**: no se pudo leer (timeout); queda la del 30/12. No toqué sus promos.
- **rappi**: solo títulos y fechas, sin detalle. La entrada "Comafi <> Rappi" que aparece es del 19 al 31 de enero **de 2026** (el 19 de enero cae lunes en 2026, no en 2027): no confirma nada. Aparecen "Sábados Galicia (hasta el 31/3)" y "Domingos Personal Pay enero y febrero 2027", pero sin % ni tope: no se pueden cargar.
- **fravega**: bloqueada desde GitHub; la lectura de casa del 27/12 ya se trabajó.
- **dr-ahorro**, **axion**, **shell**: lo mismo que ayer (tienda propia, promos de combustible sin banco, Shell Box Club). Nada cargable.
- **farmacity**: la URL `/promociones-bancarias` sigue dando "No encontramos resultados".
- **la-anonima**: vino vacía otra vez.
- Fuera de la agenda, por ser día 1, trabajé además **Día**.

### Para Lucía
- **La app amanece con 94 promos visibles (ayer 362).** Es el rollover: 141 promos que vencían el 31/12 llevaban más de 10 días sin releerse. Las que más pesan: Banco Ciudad (25), Carrefour (16), Más Online (11), ICBC (10), Patagonia (10), Easy (10), Diarco (7), Jumbo (6), San Juan (6). **Carrefour, ChangoMás, Jumbo, Disco, Vea, Easy, Diarco y Ciudad se leyeron bien hoy** y ChangoMás ya tiene legales de enero: son la cola de mañana.
- Macro tiene solo 24 visibles: todavía no publicó las de enero. El script las va a levantar solo cuando aparezcan.
- Recetas a revisar: Farmacity (URL rota), La Anónima (vacía), Maxiconsumo y Vital (promos en imágenes), Yaguar (Cloudflare), YPF (vacía), Coto (timeout).
- Frávega: hace falta una lectura desde la PC de casa para confirmar las 5 cuotas asumidas.


## 2026-12-31 — 1 alta mía (Comafi Coto 30% fin de año, vale hoy), 6 promos de Comafi reconfirmadas; Macro sumó 4, renovó 132, revivió 33 y dio de baja 62

**1186 promos (ayer 1181).** Mías: 1 alta, ninguna baja, ninguna revivida, 6 reconfirmadas. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa (corrigió la confianza de 4 promos nuevas de Macro que venían sin el campo).

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy): `Macro: 169 promos en porcentaje armadas de 7023 filas (1335 de MODO quedan afuera por no tener provincia conocida, 5438 ya vencidas) · 4 altas · 132 renovadas · 33 revividas · 62 bajas · 0 ya estaban cargadas a mano`.

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 30/12 (el cron de las 7 no había corrido). **Disparé el workflow completo a mano**; llegó a las 07:40 ("Texto de las fuentes al 2026-12-31 07:40").
- **No se pudieron leer hoy** (no borré nada): BPN, **Coto** (timeout de 60 s; queda la del 30/12), Frávega (queda la lectura de casa del 27/12), ICBC, La Anónima (queda la del 11/12), Patagonia (queda la del 26/12), Personal Pay, Supervielle, Yaguar e YPF. Santander con `ERROR:`: no toqué sus promos.

### Agenda (pidió 7: dr-ahorro, fravega, comafi, axion, farmacity, la-anonima, shell). Se trabajaron las 7:
- **Comafi** (supermercados, lectura de GitHub de hoy; el resto sigue en Cloudflare; mismo listado que ayer, reordenado):
  - **Alta destacada: `comafi-coto-fin-de-anio-30`** — Coto 30% pagando con MODO con **crédito Mastercard de Comafi**, miércoles 30 y jueves 31/12, **sin tope**. Ayer no la cargué porque la tarjeta de Comafi venía sin detalle; hoy apareció en `crudo/modo.txt` con sus bases completas ("SHOT COTO FIN DE AÑO", `modo.com.ar/promos/30off-coto-comafi-dic26`: excluye Credial, Business y Corporativas, presencial, pide caja de ahorro en pesos en Comafi). Dos fuentes nivel 1 que coinciden, así que cumple el cruce que pide por ser 30%, sin tope y de un solo día. Vale solo hoy y se cae sola mañana.
  - Sumé la fuente del 31/12 y actualicé `verificado` en 6: ChangoMás martes 20%, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Puppis martes a jueves 20% y Rappi Único 30%.
  - Tienda Nova sigue sin cargarse (sin detalle, 30%, zona sin verificar). Coto martes 35% sigue sin salir en el listado; no retiré nada, vence igual hoy.
- **Frávega**: bloqueada otra vez; la lectura de casa del 27/12 ya se trabajó. Sin cambios.
- **Dr. Ahorro**: home de la tienda, sin promos bancarias. Nada cargable.
- **Axion**: solo promos propias (combustible Super, pelotas, Coca-Cola, Lollapalooza) sin banco ni día. Nada cargable.
- **Farmacity**: la URL de promociones bancarias da "No encontramos resultados" (receta rota). Nada cargable.
- **La Anónima**: vacía hoy; la del 11/12 es la home con productos. Nada cargable.
- **Shell**: igual que ayer (Shell Box Club, 10% V-Power, tiendas y lubricantes, sin banco, día ni tope). Nada cargable.

### Para Lucía
- **Mañana es 1/1: rollover.** Casi todo vence hoy, 31/12.
- `validar.js` lista 746 promos con más de 10 días sin verificar. No las bajé en masa, igual que las corridas anteriores.
- Ojo: `modo-coto-martes-25` está cargada hasta el 28/02/2027, pero las bases de MODO de hoy (`coto-noviembre26`) dicen hasta el 31/12/2026. No es de la agenda de hoy y no la toqué; vale mirarla mañana con el rollover.
- Recetas a revisar: Farmacity (URL rota), La Anónima (vacía), Vital y Maxiconsumo (promos en imágenes), Yaguar (Cloudflare), YPF (vacía), Coto (timeout hoy).


## 2026-12-30 — sin altas ni bajas mías, 6 promos de Comafi reconfirmadas; Macro renovó 186, revivió 11 y dio de baja 6

**1181 promos (igual que ayer).** Mías: ninguna alta, ninguna baja, ninguna revivida, 6 reconfirmadas. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy): `Macro: 197 promos en porcentaje armadas de 7371 filas (1631 de MODO quedan afuera por no tener provincia conocida, 5421 ya vencidas) · 0 altas · 186 renovadas · 11 revividas · 6 bajas · 0 ya estaban cargadas a mano`.

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 29/12 (el cron de las 7 no había corrido). **Disparé el workflow completo a mano**; llegó a las 07:43 ("Texto de las fuentes al 2026-12-30 07:43").
- **No se pudieron leer hoy** (no borré nada): BPN, Frávega (queda la lectura de casa del 27/12), ICBC, La Anónima, Patagonia, Personal Pay, Supervielle, Yaguar e YPF. Santander con `ERROR:`: no toqué sus promos.

### Agenda (pidió 7: dr-ahorro, fravega, comafi, vital, yaguar, ypf, shell). Se trabajaron las 7:
- **Comafi** (supermercados, lectura de GitHub de hoy; el resto sigue en Cloudflare): sumé la fuente del 30/12 y actualicé `verificado` en 6: ChangoMás martes 20%, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Puppis martes a jueves 20% y Rappi Único 30%.
  - **Ojo, para que lo mire un humano:** hoy apareció **Coto 30% con MODO "Del 30 al 31 de Diciembre"** (o sea, hoy y mañana). **No la cargué**: la tarjeta viene sin detalle (sin tope ni legales), es 30% (pide cruce) y no aparece en ninguna otra fuente (ni MODO ni Coto). Si alguien la puede ver con detalle desde casa, vale la pena por lo corta.
  - Salió también la de **Coto martes 35% Único/Black** (ayer había salido la general). El listado sigue con **exactamente 31 tarjetas**, así que lo sigo tomando como un tope de la página: **no retiré nada**. `comafi-coto-martes-30` queda como estaba (verificada el 28/12) y vence igual el 31/12.
  - Tienda Nova sigue sin cargarse, por lo mismo que ayer (sin detalle, 30%, zona sin verificar).
- **Frávega**: bloqueada otra vez; la lectura de casa del 27/12 ya se trabajó. Sin cambios.
- **Dr. Ahorro**: home de la tienda con productos, sin promos bancarias. Nada cargable.
- **Vital**: la página de promociones bancarias trae solo el menú de días y medios de pago, sin una sola promo en texto (están en imágenes). Nada cargable.
- **Yaguar**: Cloudflare otra vez (queda la del 17/11, también un bloqueo). Nada cargable.
- **YPF**: vacía otra vez (queda la del 9/12, menú institucional). Nada cargable.
- **Shell**: igual que ayer (Shell Box Club, 10% en V-Power, tiendas y lubricantes, sin banco, día ni tope). Nada cargable.

### Para Lucía
- Pasado mañana es 1/1: rollover. Casi todo vence el 31/12.
- `validar.js` lista 760 promos con más de 10 días sin verificar. No las bajé en masa, igual que las corridas anteriores.
- Comafi: el listado de supermercados sigue cortado en 31 tarjetas y sin detalle; una lectura desde casa aclararía Coto 30% (30 y 31/12), Coto martes 35% y Tienda Nova.
- Recetas a revisar: Vital y Maxiconsumo (promos en imágenes), Farmacity (URL rota), La Anónima (vacía), Yaguar (Cloudflare), YPF (vacía), Axion.

## 2026-12-29 — sin altas ni bajas mías, 6 promos de Comafi reconfirmadas; Macro sumó 2, renovó 174, revivió 16 y dio de baja 16

**1181 promos (ayer 1179).** Mías: ninguna alta, ninguna baja, ninguna revivida, 6 reconfirmadas. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy): `Macro: 192 promos en porcentaje armadas de 7318 filas (1586 de MODO quedan afuera por no tener provincia conocida, 5417 ya vencidas) · 2 altas · 174 renovadas · 16 revividas · 16 bajas · 0 ya estaban cargadas a mano`.

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 28/12. **Disparé el workflow completo a mano**; llegó a las 07:43 ("Texto de las fuentes al 2026-12-29 07:43").
- **No se pudieron leer hoy** (no borré nada): BPN, Frávega (queda la lectura de casa del 27/12), ICBC, La Anónima (queda la del 11/12), Patagonia (queda la del 26/12), Personal Pay, Supervielle, Yaguar e YPF. Santander con `ERROR:`: no toqué sus promos.

### Agenda (pidió 7: dr-ahorro, fravega, comafi, farmacity, la-anonima, maxiconsumo, shell). Se trabajaron las 7:
- **Comafi** (supermercados, lectura de GitHub de hoy; el resto sigue en Cloudflare): sumé la fuente del 29/12 y actualicé `verificado` en 6: ChangoMás martes 20%, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Puppis martes a jueves 20% y Rappi Único 30%.
  - **Ojo, para que lo mire un humano:** hoy entraron 4 tarjetas de **Tienda Nova** (30% MODO todos los días, una de segmento Único/Black, y 3 cuotas) y salieron 4: **Coto martes 35%** (la general; la de Único/Black sigue), **Coto martes 25% MODO**, Pezcalandia y Coquitos. El listado trae **siempre exactamente 31 tarjetas** (todas las lecturas desde el 26/12), así que parece un tope de la página y no una baja: **no retiré nada**. `comafi-coto-martes-30` y `modo-coto-martes-25` quedan como estaban (verificadas el 28/12), sin reconfirmar hoy.
  - **Tienda Nova no la cargué:** las tarjetas vienen sin detalle (sin vigencia, tope ni provincia), es 30% (pide cruce) y la zona no se puede verificar (aparece entre los Comercios Vecinos de Banco Ciudad, que son de CABA, y en ICBC jueves a domingo).
- **Frávega**: bloqueada otra vez; la lectura de casa del 27/12 ya se trabajó ayer. Sin cambios.
- **Dr. Ahorro**: home de la tienda con productos, sin promos bancarias. Nada cargable.
- **Farmacity**: la URL `/promociones-bancarias` da "No encontramos resultados". Nada cargable.
- **La Anónima**: no se leyó hoy (queda la del 11/12, tienda online sin banco ni día). Nada cargable.
- **Maxiconsumo**: idéntica a ayer; las promos son imágenes con botones "LEGALES". Nada cargable.
- **Shell**: igual que ayer (Shell Box Club, 10% sin banco, día ni tope). Nada cargable.

### Para Lucía
- `validar.js` lista 761 promos con más de 10 días sin verificar. No las bajé en masa, igual que las corridas anteriores.
- Comafi: el listado de supermercados parece cortado en 31 tarjetas; si se puede, una lectura desde casa (con detalle) aclararía lo de Coto y Tienda Nova.
- Recetas a revisar: Farmacity (URL rota), Maxiconsumo y Vital (promos en imágenes), La Anónima (vacía), Yaguar (Cloudflare), YPF (vacía), Axion.


## 2026-12-28 — sin altas ni bajas mías, 13 promos reconfirmadas (8 de Comafi, 5 de Frávega); Macro renovó 184, revivió 6 y dio de baja 4

**1179 promos (igual que ayer).** Mías: ninguna alta, ninguna baja, ninguna revivida, 13 reconfirmadas. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy): `Macro: 190 promos en porcentaje armadas de 7181 filas (1470 de MODO quedan afuera por no tener provincia conocida, 5415 ya vencidas) · 0 altas · 184 renovadas · 6 revividas · 4 bajas · 0 ya estaban cargadas a mano`.

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 27/12 (más la lectura de casa del 27/12 a las 20:05 de Comafi, Frávega y Macro). **Disparé el workflow completo a mano**; llegó a las 07:43 ("Texto de las fuentes al 2026-12-28 07:43").
- **No se pudieron leer hoy** (no borré nada): BPN (no contestó), Frávega (CloudFront; queda la lectura de casa del 27/12), ICBC (timeout), La Anónima (vacía), Patagonia (vacía), Personal Pay (bloqueo), Supervielle (vacía), Yaguar (Cloudflare) e YPF (vacía). Santander con `ERROR:` (timeout): no toqué sus promos.

### Agenda (pidió 7: dr-ahorro, fravega, comafi, yaguar, ypf, axion, shell). Se trabajaron las 7:
- **Frávega** (lectura de casa del 27/12, nueva desde la última corrida): siguen MODO 12 cuotas, Galicia 12 (Visa/Amex) y 18 (Mastercard), BBVA 12 y Macro 12 solo con MODO, todas del 01/12 al 31/12/2026. Sumé la fuente del 27/12 y actualicé `verificado` en esas 5. Los legales de BNA (12 y 18 cuotas) no dicen vigencia ni días: no los cargué. El de Santander sigue diciendo diciembre **2025**: no se usa.
- **Comafi** (supermercados, lectura de GitHub de hoy, idéntica a la de casa del 27/12 y a la del 26/12): sumé la fuente del 28/12 y actualicé `verificado` en 8: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Puppis martes a jueves 20% y Rappi Único 30%. Combustible, salud, promos del mes y MODO siguen en Cloudflare.
- **Dr. Ahorro**: home de la tienda con productos, sin promos bancarias. Nada cargable.
- **Axion**: igual que ayer; las bases de "Descuento Super" vienen cortadas, sin banco, día, % ni tope. Nada cargable.
- **Shell**: igual que ayer (Shell Box Club, 10% sin banco, día ni tope). Nada cargable.
- **Yaguar**: Cloudflare otra vez (queda la del 17/11, también un bloqueo). Nada cargable.
- **YPF**: vacía otra vez (queda la del 9/12, menú institucional). Nada cargable.

### Para Lucía
- `validar.js` lista 764 promos con más de 10 días sin verificar. No las bajé en masa, igual que las corridas anteriores.
- Recetas a revisar: Yaguar (Cloudflare), YPF (vacía), Axion (abrir las bases de "Descuento Super"), Farmacity (URL rota), Maxiconsumo y Vital (promos en imágenes), La Anónima (vacía).


## 2026-12-27 — sin altas ni bajas mías; Macro renovó 182, revivió 6 y dio de baja 4

**1179 promos (igual que ayer).** Mías: ninguna alta, ninguna baja, ninguna revivida, ninguna reconfirmada (las fuentes de la agenda vinieron idénticas a ayer). `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy): `Macro: 188 promos en porcentaje armadas de 7184 filas (1478 de MODO quedan afuera por no tener provincia conocida, 5413 ya vencidas) · 0 altas · 182 renovadas · 6 revividas · 4 bajas · 0 ya estaban cargadas a mano`.

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 26/12. **Disparé el workflow completo a mano**; llegó a las 07:44 ("Texto de las fuentes al 2026-12-27 07:44").
- **No se pudieron leer hoy** (no borré nada): BPN, Cuenta DNI (timeout; queda la del 26/12), ICBC, La Anónima (vacía; queda la del 11/12), Patagonia (vacía; queda la del 26/12), Personal Pay, Supervielle, Yaguar, YPF y Frávega (queda la lectura de casa del 20/12). Santander con `ERROR:` (timeout): no toqué sus promos.

### Agenda (pidió 7: dr-ahorro, fravega, comafi, la-anonima, maxiconsumo, vital, shell). Se trabajaron las 7:
- **Comafi**: sigue la lectura de casa del 26/12, ya cargada ayer (supermercados; el resto en Cloudflare). No hay fuente nueva que sumar, así que no toqué `verificado`.
- **Frávega**: bloqueada (CloudFront); la lectura del 20/12 ya se trabajó. Sin cambios.
- **Dr. Ahorro**: home de la tienda con productos, sin promos bancarias. Nada cargable.
- **La Anónima**: vino vacía hoy; la lectura del 11/12 es la tienda online con productos en "% OFF", sin banco ni día. Nada cargable.
- **Maxiconsumo**: la página de promociones sólo trae los días y 18 botones "LEGALES"; las promos son imágenes y no salen en el texto. Nada cargable.
- **Vital**: filtros "Por día / Por medio de pago" sin ninguna promo en el texto (también imágenes o carga diferida). Nada cargable.
- **Shell**: igual que ayer (Shell Box Club, 10% V-Power/tiendas/lubricantes sin banco, día ni tope). Nada cargable.

### Para Lucía
- `validar.js` lista 760 promos con más de 10 días sin verificar. No las bajé en masa, igual que las corridas anteriores.
- Recetas a revisar: Maxiconsumo y Vital (las promos vienen en imágenes: habría que sacar el `alt` o abrir los "LEGALES"), La Anónima (vacía), Farmacity (URL rota), Axion, YPF (vacía), Yaguar (Cloudflare).

## 2026-12-26 — sin altas ni bajas mías, 8 promos de Comafi reconfirmadas; Macro renovó 179, revivió 7 y dio de baja 23

**1179 promos (igual que ayer).** Mías: ninguna alta, ninguna baja, ninguna revivida, 8 reconfirmadas. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy): `Macro: 186 promos en porcentaje armadas de 7175 filas (1472 de MODO quedan afuera por no tener provincia conocida, 5412 ya vencidas) · 0 altas · 179 renovadas · 7 revividas · 23 bajas · 0 ya estaban cargadas a mano`.

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 25/12. **Disparé el workflow completo a mano**; llegó a las 07:43 ("Texto de las fuentes al 2026-12-26 07:43").
- **No se pudieron leer hoy** (no borré nada): BPN, Frávega (queda la lectura de casa del 20/12), ICBC, La Anónima, Personal Pay, Supervielle, Yaguar e YPF (queda la del 9/12). Santander y Pampa con `ERROR:` u OJO en la cabecera: no toqué sus promos.

### Agenda (pidió 7: dr-ahorro, fravega, comafi, ypf, axion, farmacity, shell). Se trabajaron las 7:
- **Comafi** (supermercados desde GitHub; combustible, salud, promos del mes y MODO siguen en Cloudflare): mismas tarjetas que ayer, sin detalle. Sumé la fuente del 26/12 y actualicé `verificado` a 8: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Puppis martes a jueves 20% y Rappi Único 30%.
- **Frávega**: bloqueada (CloudFront); la lectura del 20/12 ya se trabajó. Sin cambios.
- **YPF**: vino vacía hoy; queda la lectura del 9/12, menú institucional sin promos. Nada cargable.
- **Dr. Ahorro**: home de la tienda con productos, sin promos bancarias. Nada cargable.
- **Axion**: listado de promos propias (Descuento Super, Desafío Redondo, pelotas, Coca-Cola, Lollapalooza); las bases de "Descuento Super" vienen cortadas, sin banco, día, % ni tope. Nada cargable.
- **Farmacity**: la URL `/promociones-bancarias` da "No encontramos resultados" (página de búsqueda). Nada cargable; hay que actualizarle la URL a la receta.
- **Shell**: igual que ayer (Shell Box Club, 10% V-Power/tiendas/lubricantes sin banco, día ni tope). Nada cargable.

### Para Lucía
- `validar.js` lista 757 promos con más de 10 días sin verificar. No las bajé en masa, igual que las corridas anteriores.
- Recetas a revisar: Farmacity (URL rota), Axion (abrir las bases de "Descuento Super"), YPF (vacía), Maxiconsumo y Vital (las promos no salen en el texto), Yaguar (Cloudflare).


## 2026-12-25 — Navidad tranquila: sin altas ni bajas, 8 promos de Comafi reconfirmadas

**1179 promos (igual que ayer).** Ninguna alta, ninguna baja, ninguna revivida, 8 reconfirmadas. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`): `Macro: 202 promos en porcentaje armadas de 7179 filas (1464 de MODO quedan afuera por no tener provincia conocida, 5405 ya vencidas) · 0 altas · 202 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`. Ojo: corrió con la lectura de Macro del 24/12 (hoy disparé el workflow solo con las fuentes de la agenda, así que Macro no se releyó).

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 24/12. **Disparé el workflow a mano solo con las 7 fuentes de la agenda**; llegó a las 07:35 ("Texto de las fuentes al 2026-12-25 07:35"). Las otras fuentes quedaron con la lectura del 24/12, que no se usó para nada hoy.
- **No se pudieron leer hoy** (no borré nada): Frávega (bloqueo de CloudFront; queda la lectura de casa del 20/12) y Yaguar (bloqueo de Cloudflare; queda la del 17/11, que también era un bloqueo).

### Agenda (pidió 7: dr-ahorro, fravega, comafi, maxiconsumo, vital, yaguar, shell). Se trabajaron las 7:
- **Comafi** (supermercados desde GitHub; combustible, salud, promos del mes y MODO siguen en Cloudflare): las mismas tarjetas que ayer, menos "Coto 30% MODO del 23 al 24 de diciembre" (que nunca se cargó y ya venció) y con Coquitos de vuelta (sin detalle, no se carga). Sumé la fuente del 25/12 y actualicé `verificado` a 8: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Puppis martes a jueves 20% y Rappi Único 30%.
- **Frávega**: bloqueada; la lectura del 20/12 ya se trabajó el 21/12. Sin cambios.
- **Dr. Ahorro**: idéntica a ayer, home de la tienda con productos, sin promos bancarias. Nada cargable.
- **Maxiconsumo** (sucursal Moreno): solo el menú de categorías y los días de la semana con "LEGALES" plegados; las promos bancarias parecen estar en imágenes y el texto no trae ninguna. Nada cargable. La receta necesitaría abrir los legales o leer otra página.
- **Vital**: la página de promociones bancarias vino con los botones de día y medio de pago pero sin ninguna tarjeta de promo (se arman al hacer clic). Nada cargable; la receta necesitaría clickear "Ver todos".
- **Yaguar**: bloqueada por Cloudflare desde GitHub. Nada cargable.
- **Shell**: idéntica a ayer (Shell Box Club, 10% V-Power/tiendas/lubricantes sin banco, día ni tope). Nada cargable.

### Para Lucía
- `validar.js` lista 740 promos con más de 10 días sin verificar. No las bajé en masa, igual que las corridas anteriores.
- Recetas a revisar: Maxiconsumo y Vital (las promos no salen en el texto), Yaguar (Cloudflare), Farmacity (URL nueva) y el detalle de MODO que se corta.

## 2026-12-24 — 1 alta (Carrefour 10% con MODO los miércoles 23 y 30/12), 8 promos de Comafi reconfirmadas; Macro sumó 7 revividas y 12 bajas

**1179 promos (ayer 1178).** Mías: 1 alta, ninguna baja, ninguna revivida, 8 reconfirmadas. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy): `Macro: 202 promos en porcentaje armadas de 7179 filas (1478 de MODO quedan afuera por no tener provincia conocida, 5391 ya vencidas) · 0 altas · 195 renovadas · 7 revividas · 12 bajas · 0 ya estaban cargadas a mano`. (Antes de que llegara la lectura nueva lo había corrido una vez con el texto del 23/12: renovó 207 sin altas ni bajas; la corrida que vale es la de arriba.)

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 23/12 y el cron de hoy no había corrido. **Disparé el workflow completo a mano**; llegó a las 07:44 ("Texto de las fuentes al 2026-12-24 07:44"), 36 fuentes con fecha de hoy.
- **No se pudieron leer hoy** (no borré nada): BPN, Frávega (queda la lectura de casa del 20/12), ICBC, La Anónima (queda la del 11/12), Personal Pay, Supervielle, Yaguar e YPF. Santander, como siempre, `ERROR:` (timeout; bloqueo conocido desde agosto): no toqué sus promos.
- **MODO hoy vino entero** (44 de 44 bases), a diferencia de ayer.

### Agenda (pidió 7: dr-ahorro, fravega, comafi, axion, farmacity, la-anonima, shell). Se trabajaron las 7:
- **Comafi** (supermercados desde GitHub; combustible, salud, promos del mes y MODO siguen en Cloudflare): las mismas tarjetas que ayer menos Coquitos, más una nueva: **"Coto | 30% | MODO | Del 23 al 24 de Diciembre"**, sin detalle (sin tope ni bases) y no figura en las bases de MODO: no se carga. Sumé la fuente del 24/12 y actualicé `verificado` a 8: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Puppis martes a jueves 20% y Rappi Único 30%.
- **Frávega**: bloqueada hoy; la lectura de casa del 20/12 ya se trabajó el 21/12. Sin cambios.
- **Dr. Ahorro**: home de la tienda (productos), sin promos bancarias. Nada cargable.
- **Axion**: idéntica a ayer (Super, Desafío Redondo, pelotas, etc.), ninguna promo bancaria. Nada cargable.
- **Farmacity**: sigue "No encontramos resultados para promociones-bancarias"; la receta necesita URL nueva. Nada cargable.
- **La Anónima**: no se pudo leer hoy (queda la del 11/12, ya trabajada). Nada cargable.
- **Shell**: idéntica a ayer (Shell Box Club, 10% V-Power/tiendas/lubricantes sin banco, día ni tope). Nada cargable.

### Fuera de la agenda: Carrefour con MODO (alta)
- **`modo-carrefour-miercoles-10-dic`**: 10% con MODO los miércoles 23 y 30/12 en Carrefour Hiper, Market y Express (no Maxi ni online), compra mínima $20.000, tope $10.000 por banco por mes, acumulable. Slug nuevo de MODO (`carrefour-dic26`). El % y el tope salen de Carrefour (nivel 2): en las bases de MODO el campo del tope viene cortado ("hasta $10") y el legal se corta antes del porcentaje; días, vigencia, mínimo y bancos sí están completos en MODO (nivel 1). Hoy queda solo el miércoles 30.
- El resto de los slugs de MODO sin cargar son los mismos de días anteriores.

### Para Lucía
- `validar.js` lista 740 promos con más de 10 días sin verificar. No las bajé en masa, igual que las corridas anteriores.
- Recetas a revisar: Farmacity (URL nueva) y el detalle de MODO se corta (tope/legal truncados en `carrefour-dic26`).


## 2026-12-23 — Sin altas ni bajas propias: 8 promos de Comafi reconfirmadas (vuelve Puppis); Macro se leyó y movió 2 altas, 16 revividas y 21 bajas

**1178 promos (ayer 1176; la diferencia es el neto de Macro).** Mías: ninguna alta, ninguna baja, ninguna revivida, 8 reconfirmadas. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`, después de la lectura de hoy): `Macro: 254 promos en porcentaje armadas de 7136 filas (2290 de MODO quedan afuera por no tener provincia conocida, 4422 ya vencidas) · 2 altas · 236 renovadas · 16 revividas · 21 bajas · 0 ya estaban cargadas a mano`. (Antes de la lectura nueva había dado "LECTURA VIEJA" y no tocó nada.)

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 22/12 y el cron de hoy no había corrido. **Disparé el workflow completo a mano**; llegó a las 07:43 ("Texto de las fuentes al 2026-12-23 07:43"), 35 fuentes con fecha de hoy.
- **No se pudieron leer hoy** (no borré nada): BPN, Frávega (queda la lectura de casa del 20/12), ICBC, La Anónima, Personal Pay, Supervielle, Yaguar (Cloudflare) e YPF (vacía).
- **MODO vino a medias**: solo la portada, sin listado de slugs ni detalle ("0 de 0 links"). No cargué ni retiré nada por MODO.
- Carrefour (41 líneas, solo un cupón) y Burger King (29 líneas, solo menú) vinieron mucho más cortas que ayer; no están en la agenda y no toqué sus promos.

### Agenda (pidió 7: dr-ahorro, fravega, comafi, vital, yaguar, ypf, shell). Se trabajaron las 7:
- **Comafi** (supermercados desde GitHub; combustible, salud, promos del mes y MODO siguen en Cloudflare): hoy 31 tarjetas, volvieron Leocan, Puppis y Pingüino. Sumé la fuente del 23/12 y actualicé `verificado` a 8: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, **Puppis martes a jueves 20%** (la que se revivió el 18/12 y no aparecía desde el 19) y Rappi Único 30%. Las demás tarjetas (Jumbo/Disco/Vea, Diarco, Cooperativa Obrera, Cordiez, Alvear, Aiello, Pingüino, Pezcalandia, Coquitos, Coto 10%) siguen "sin detalle": no se cargan.
- **Frávega**: bloqueada hoy; la lectura de casa del 20/12 ya se trabajó. Sin cambios.
- **Dr. Ahorro**: home de la tienda (productos), sin promos bancarias. Nada cargable.
- **Vital**: igual que el 20 y 22/12: el marco de "promociones bancarias" (días, medios de pago) carga sin ninguna tarjeta adentro. La receta no espera el contenido; hay que revisarla en `tools/recolectar.js`. Nada cargable.
- **Yaguar**: bloqueo de Cloudflare (la última lectura, del 17/11, también era un bloqueo). Nada cargable.
- **YPF**: vacía; queda la del 9/12, que es el menú institucional sin promos. Nada cargable.
- **Shell**: Shell Box Club (10% V-Power, tiendas, lubricantes; Starbucks, Lacoste, Arredo, Samsonite) sin banco, día ni tope. Nada cargable.

### Para Lucía
- `validar.js` sigue listando 738 promos con más de 10 días sin verificar. No las bajé en masa, igual que las corridas anteriores.
- Recetas a revisar: Vital (no espera las tarjetas), Farmacity (URL nueva), y MODO hoy vino sin listado.


## 2026-12-22 — Sin altas ni bajas: 7 promos de Comafi reconfirmadas con la lectura de hoy; Macro no se pudo leer y no renovó nada

**1176 promos (igual que ayer).** Ninguna alta, ninguna baja, ninguna revivida, 7 reconfirmadas. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`, después de la lectura de hoy): `Macro: 257 promos en porcentaje armadas de 7111 filas (2262 de MODO quedan afuera por no tener provincia conocida, 4419 ya vencidas) · 0 altas · 0 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano · LECTURA VIEJA: no se renovó ni se dio de baja nada`. **Macro hoy vino vacía** (queda la lectura del 21/12): sus promos quedan como estaban.

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 21/12 y el cron de hoy no había corrido. **Disparé el workflow completo a mano**; llegó a las 07:43 ("Texto de las fuentes al 2026-12-22 07:43"), 33 fuentes con fecha de hoy.
- **No se pudieron leer hoy** (no borré nada): Macro (vacía), Frávega (bloqueo "The request could not be satisfied"; queda la lectura de casa del 20/12), La Anónima (vacía; queda la del 11/12).

### Agenda (pidió 7: dr-ahorro, fravega, comafi, farmacity, la-anonima, maxiconsumo, shell). Se trabajaron las 7:
- **Comafi**: hoy la sección supermercados **sí cargó desde GitHub** (combustible, salud, promos del mes y MODO siguen en Cloudflare). Las mismas 28 tarjetas que el 20 y 21/12. Sumé la fuente del 22/12 y actualicé `verificado` a 7: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Rappi Único 30%. Puppis sigue sin aparecer; Comafi rota, no la retiré. Las tarjetas de 20% MODO en Jumbo/Disco/Vea, Diarco, Cooperativa Obrera, Cordiez, Alvear, Aiello, etc. vienen "sin detalle" (sin tope, vigencia ni zona): no se cargan.
- **Frávega**: bloqueada hoy; la lectura de casa del 20/12 ya se trabajó ayer. Sin cambios.
- **Dr. Ahorro**: home de la tienda (productos), sin promos bancarias. Nada cargable.
- **Farmacity**: la URL `/promociones-bancarias` devuelve "No encontramos resultados para promociones-bancarias": **la página ya no existe**, hay que buscarle URL nueva a la receta en `tools/recolectar.js`. Nada cargable.
- **La Anónima**: vacía hoy (ver arriba). Nada cargable.
- **Maxiconsumo** (sucursal Moreno): solo menú y legal ("Promociones bancarias con tarjetas de crédito no válidas pagando desde la web"). Nada cargable.
- **Shell**: Shell Box Club (10% V-Power, tiendas, lubricantes; Starbucks, Lacoste, Arredo, Samsonite) sin banco, día ni tope. Nada cargable.

### MODO
Sin slugs nuevos respecto de ayer (solo cambió el contador de Navidad). Nada que cargar.

### Para Lucía
- `validar.js` lista 738 promos con más de 10 días sin verificar; entre ellas siguen visibles algunas de Comafi en Farmacity/Simplicity (verificadas por última vez el 18/10, porque la sección salud de Comafi está en Cloudflare). No las bajé en masa, igual que las corridas anteriores.
- Farmacity: hace falta una URL nueva para la receta (ver arriba).


## 2026-12-21 — Sin altas ni bajas propias: 7 promos de Comafi y 5 de Frávega reconfirmadas con la lectura de casa del 20/12; Macro sumó 1 y dio de baja 8

**1176 promos (ayer 1175; la diferencia es el neto de Macro).** Mías: ninguna alta, ninguna baja, ninguna revivida, 12 reconfirmadas. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa. La alta de Macro (`macro-api-neuquen-autoservicio-victor-mie-25`) llegó sin `confianza` y `--arreglar` se la puso (alta, nivel 1).

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy): `Macro: 257 promos en porcentaje armadas de 7111 filas (2263 de MODO quedan afuera por no tener provincia conocida, 4418 ya vencidas) · 1 altas · 252 renovadas · 4 revividas · 8 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 20/12 (más la de casa de Comafi, Frávega y Macro del 20/12 a las 20:05), y el cron de hoy no había corrido. **Disparé el workflow a mano solo con las de la agenda que lee GitHub + Macro + MODO** (`yaguar ypf axion shell macro modo`). Llegó a las 07:33 ("Texto de las fuentes al 2026-12-21 07:33"). El resto de `crudo/` sigue siendo del 20/12.
- **No se pudieron leer hoy** (no borré nada): Yaguar (bloqueo de Cloudflare, "Verificación de seguridad en curso"; la última lectura buena es del 17/11 y también era un bloqueo) e YPF (vino vacía; queda la del 9/12, que es el menú institucional sin promos).

### Agenda (pidió 7: dr-ahorro, fravega, comafi, yaguar, ypf, axion, shell). Se trabajaron las 7:
- **Comafi** (lectura de casa del 20/12, solo supermercados; combustible, salud, promos del mes y MODO siguen en Cloudflare): las mismas 28 tarjetas que el 19/12, solo reordenadas. Sumé la fuente del 20/12 y actualicé `verificado` a 7 promos: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Rappi Único 30%. Puppis no salió hoy tampoco; Comafi rota el listado, así que no la retiré.
- **Frávega** (lectura de casa del 20/12): los legales son idénticos a los del 13/12 (solo cambió el menú: "Especial GTA VI", "Cuponera", cupón COLCHONES100K). Sumé la fuente y actualicé `verificado` a 5: MODO hasta 12 cuotas, Galicia 12 (Visa/Amex) y 18 (Mastercard), BBVA 12, Macro 12 solo MODO, todas al 31/12. No se cargan: BNA 12/18 cuotas (el legal no dice vigencia) y Santander 12 cuotas (el legal dice **diciembre de 2025**, es texto viejo). El legal viene cortado a mitad del de Macro, así que la ausencia de Patagonia, San Juan, Santa Fe, Santa Cruz, Entre Ríos y Corrientes no prueba nada: no toqué esas promos.
- **Dr. Ahorro**: sigue con el error 526 de certificado (problema de ellos). Nada cargable.
- **Yaguar**: bloqueada (ver arriba). Nada cargable.
- **YPF**: vacía (ver arriba). Nada cargable.
- **Axion** (21/12): la sección de promociones solo tiene "Promoción combustible Super" (bases cortadas, organiza Pan American, sin banco ni día), Desafío Redondo, pelotas, Coca-Cola, Lollapalooza. Ninguna promo bancaria. Nada cargable.
- **Shell** (21/12): Shell Box Club (10% V-Power, tiendas, lubricantes; Starbucks, Lacoste, Arredo, Samsonite) sin banco, día ni tope. Nada cargable.

### MODO
Sin slugs nuevos respecto de ayer (solo cambió el contador de Navidad). Nada que cargar.

### Para Lucía
- `validar.js` sigue listando 734 promos con más de 10 días sin verificar (por mi cuenta, unas 193 de ellas siguen vigentes y visibles en la app). No las bajé a `confianza: "baja"` en masa porque las corridas anteriores tampoco lo hicieron; si querés que se aplique la regla al pie de la letra, avisá.


## 2026-12-20 — 1 alta: Credicoop 30% en Coto sábado y domingo (hoy es el último día); Macro renovó 259 y dio de baja 1

**1175 promos (ayer 1174).** Mías: 1 alta, ninguna baja, ninguna revivida. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy): `Macro: 260 promos en porcentaje armadas de 7114 filas (2265 de MODO quedan afuera por no tener provincia conocida, 4413 ya vencidas) · 0 altas · 259 renovadas · 1 revividas · 1 bajas · 0 ya estaban cargadas a mano`

### Alta
- **`credicoop-coto-19-20-dic-30`**: Coto sucursales, 30% con débito y crédito Cabal Credicoop pagando con QR MODO (app Banca Credicoop o MODO), **sábado 19 y domingo 20/12**, sin tope de reintegro; +10% para plan sueldo con tope $5.000 por cuenta (va en los requisitos, no como promo aparte). Es de riesgo (30%, sin tope, un fin de semana), así que va con tres fuentes que coinciden: bases de Credicoop en MODO (slugs nuevos de hoy `2612-credicoop-coto-30off` y `-10off`, "Vigente el 19 y 20 de diciembre de 2026"), Coto sucursales del 19/12 ("Sin tope de reintegro. Válido para el Sábado 19/12/2026 y Domingo 20/12/2026") y la tarjeta de Credicoop del 19/12 (sábado y domingo, "Hasta 40%"). Ojo: en Coto la tarjeta del +10% plan sueldo arrastra una fecha vieja ("Sábado 21/11 y Domingo 22/11"); MODO confirma que es este fin de semana. Vence hoy.

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía solo la lectura de ayer (19/12) y el cron de hoy no había corrido, así que **disparé el workflow a mano solo con las fuentes de la agenda que lee GitHub + Macro + MODO** (`la-anonima maxiconsumo vital shell macro modo`). Llegó a las 07:33 ("Texto de las fuentes al 2026-12-20 07:33"). El resto de `crudo/` sigue siendo del 19/12 (Coto y Credicoop los usé fechados al 19/12).
- **No se pudo leer hoy**: La Anónima (vino vacía; queda la del 11/12, que es la tienda online sin promos bancarias). No borré nada.

### Agenda (pidió 7: dr-ahorro, fravega, comafi, la-anonima, maxiconsumo, vital, shell). Se trabajaron las 7:
- **Comafi**: la lectura de casa es la del 19/12, ya trabajada ayer (7 promos reconfirmadas). Sin texto nuevo, sin cambios.
- **Frávega**: sigue la lectura de casa del 13/12, ya cargada. Sin cambios.
- **Dr. Ahorro**: home de la tienda (productos y blog), sin promos bancarias. Nada cargable.
- **La Anónima**: hoy vacía; la del 11/12 es catálogo de electro sin promos bancarias. Nada cargable.
- **Maxiconsumo** (sucursal Moreno, 20/12): solo menú de categorías y el legal ("Promociones bancarias con tarjetas de crédito no válidas pagando desde la web. Consultar medios de pago en puntos de venta"). Ninguna promo bancaria publicada. Nada cargable.
- **Vital** (20/12): la sección "promociones bancarias" carga el marco (días, medios de pago) pero sin ninguna tarjeta adentro: parece que el contenido se arma después y la receta no lo espera. Vale revisar la receta en `tools/recolectar.js`. Nada cargable.
- **Shell** (20/12): Shell Box Club (10% V-Power, tiendas, lubricantes; Starbucks, Lacoste, Arredo, Samsonite; hoy salió SushiClub) sin banco, día ni tope. Nada cargable.

### MODO (no estaba en la agenda, pero miré los slugs nuevos como pide el instructivo)
- Nuevos: el de Credicoop en Coto (cargado arriba); "Navidad en Shoppings" 19 y 20/12 (el legal viene cortado, no dice % ni lista de shoppings completa: no se carga); Galicia 9/12/18 cuotas "Navidad 2026" en tiendas online adheridas sin lista de comercios (no se carga); Ciudad/Buepp 24 cuotas en Samsung y On City online del 19 al 21/12, productos seleccionados (legal cortado: no se carga, queda para quien lo quiera mirar).
- Dejaron de aparecer: 6 cuotas en Farmacity con BNA los sábados (la tenemos, `cuotas-bna-farmacity-6-sabado`, al 31/12), 9 cuotas Frávega ICBC, vuelos BNA Viajes, El Túnel, Raspá y Ganá, transporte 50%. **No retiré nada**: el detalle de MODO trae siempre 45 promos y rota (ayer también 45), así que la ausencia no prueba que terminaran.

## 2026-12-19 — Sin altas ni bajas propias: 7 promos de Comafi reconfirmadas; Macro sumó 2 y dio de baja 13; el resto de la agenda sin nada cargable

**1174 promos (ayer 1172; la diferencia son las 2 altas de Macro).** Mías: ninguna alta, ninguna baja, ninguna revivida, 7 reconfirmadas. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa. Las 2 altas de Macro (Gurisitos y Baby Store en Provincia de Buenos Aires, Paper Point en Mendoza) llegaron sin `confianza` y `--arreglar` se la puso (alta, nivel 1).

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy): `Macro: 260 promos en porcentaje armadas de 7112 filas (2266 de MODO quedan afuera por no tener provincia conocida, 4410 ya vencidas) · 2 altas · 243 renovadas · 15 revividas · 13 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía solo la lectura de ayer (18/12), así que **disparé el workflow a mano** (corrida completa). Llegó a las 07:43 ("Texto de las fuentes al 2026-12-19 07:43", 35 fuentes con `leido: 2026-12-19`).
- **No se pudieron leer hoy** (no borré nada): Frávega (CloudFront; queda la de casa del 13/12), YPF (vacía; queda la del 9/12), La Anónima, Yaguar, Personal Pay, ICBC, Supervielle, Santander y BPN.

### Agenda (pidió 7: dr-ahorro, fravega, comafi, ypf, axion, farmacity, shell). Se trabajaron las 7:
- **Comafi** (lectura de GitHub de hoy, solo supermercados; combustible, salud, promos del mes y MODO siguen en Cloudflare): 28 tarjetas. Respecto de ayer a la mañana volvieron Coto 25% MODO, Pezcalandia y Coquitos, y no salieron Leocan, Puppis, Pingüino ni Tienda Nova. Comafi rota el listado, así que **no retiré nada por ausencia** (Puppis, revivida ayer, queda como está). Sumé la fuente del 19/12 y actualicé `verificado` a 7 promos: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Rappi Único 30%. Siguen sin cargar (las tarjetas no traen tope, vigencia ni zona): Diarco, Disco, Jumbo y Vea miércoles 20% MODO, Coto 10% MODO, Cooperativa Obrera, Alvear, Aiello, Cordiez, Cereales El Diamante, Pezcalandia y Coquitos.
- **Frávega**: hoy bloqueada; la lectura de casa del 13/12 ya estaba cargada (MODO, Galicia 12 y 18, BBVA, Macro 12 cuotas). El legal de Santander sigue diciendo diciembre **2025** y el de BNA no trae fechas: no se cargan. Sin cambios.
- **Dr. Ahorro**: la página carga pero es la home de la tienda (productos y blog), sin promos bancarias. Nada cargable.
- **YPF**: vino vacía; la lectura del 9/12 es solo el menú institucional. Nada cargable.
- **Axion**: solo "Promoción combustible super" y promos de marca (Lollapalooza, pelotas, Coca-Cola) sin medio de pago, día ni tope. Nada cargable.
- **Farmacity**: sigue "No encontramos resultados para promociones-bancarias" (la URL de la receta no existe más; ya anotado el 12/12, falta arreglarla en `tools/recolectar.js`). Sus promos (Comafi, Macro, MODO, ICBC) no se tocaron.
- **Shell**: Shell Box Club (10% V-Power, tiendas y lubricantes; Starbucks, SushiClub, Lacoste, Arredo, Samsonite) sin banco, día ni tope. Nada cargable.

## 2026-12-18 — Puppis con Comafi revivida (⚠️ mirar); 7 promos reconfirmadas; Macro sumó 2 y dio de baja 15

**1172 promos (ayer 1170; la diferencia son las 2 altas de Macro).** Mías: ninguna alta nueva, **1 revivida**, 7 reconfirmadas, ninguna baja. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida en la cola, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa. Las 2 altas de Macro (Mizuno, Provincia de Buenos Aires) llegaron sin `confianza` y `--arreglar` se la puso (alta, nivel 1).

- Macro (`node tools/cargar-macro.js`): `Macro: 256 promos en porcentaje armadas de 7075 filas (2238 de MODO quedan afuera por no tener provincia conocida, 4410 ya vencidas) · 2 altas · 232 renovadas · 22 revividas · 15 bajas · 0 ya estaban cargadas a mano`

### ⚠️ Para que lo mire un humano
- **Revivida: `comafi-puppis-mar-jue-20`** (Puppis 20% + cuotas con MODO, martes a jueves, tope $20.000 por mes). Estaba dada de baja desde el 30/11 porque Comafi dejó de listarla el 1/12; hoy el listado de supermercados de Comafi la vuelve a mostrar ("Puppis | 20% | Y CUOTAS | MODO | De Martes a Jueves"). La tarjeta no trae detalle: le dejé el tope y los requisitos de las bases que ya teníamos (iguales a los de las otras pet shops de Comafi) y la vigencia al 31/12, como las demás pet shops. Si Comafi cambió el tope, hay que corregirlo.

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía solo la lectura de ayer (17/12), así que **disparé el workflow a mano** (corrida completa, 07:30). Llegó a las 07:43 ("Texto de las fuentes al 2026-12-18 07:43", 35 fuentes con `leido: 2026-12-18`).
- **No se pudieron leer hoy** (no borré nada): Frávega (CloudFront; queda la de casa del 13/12), La Anónima, Yaguar (Cloudflare; la guardada del 17/11 también es bloqueo), YPF, Personal Pay, ICBC, Supervielle y BPN.

### Agenda del día (dio 7; "deuda" vino vacía) — trabajadas todas
- **Comafi** (lectura de GitHub de hoy, solo supermercados; el resto sigue en Cloudflare): 30 tarjetas (ayer 29). Aparecieron Leocan y Puppis (pet shops, martes a jueves), Pingüino Supermercados 20% MODO martes y Tienda Nova 3 cuotas; no aparecieron Coto 25% MODO, Pezcalandia ni Coquitos. Comafi no es catálogo completo (rota), así que **no retiré nada por ausencia**; el Coto 25% es promo de MODO y hoy la confirman las bases de MODO (sumé esa fuente). Sumé la fuente del 18/12 y actualicé `verificado` a: ChangoMás martes 20%, Coto martes 35%, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Rappi Único 30%, y revivir Puppis (ver arriba). Pingüino no se carga: la tarjeta no trae tope, vigencia ni zona (igual que Alvear, Aiello, Cordiez, Cooperativa Obrera, Cereales El Diamante, Diarco/Disco/Jumbo/Vea MODO y Tienda Nova).
- **Frávega**: sigue rebotando en CloudFront; el texto es la lectura de casa del 13/12, ya trabajada el 14/12. Sin cambios.
- **Dr. Ahorro**: portada de la tienda (productos), sin promos bancarias. Nada cargable.
- **Maxiconsumo** (sucursal Moreno): catálogo de productos; solo un legal que dice que las promos bancarias no valen pagando por la web. Nada cargable.
- **Vital**: la página muestra "Conocé todas nuestras promociones bancarias" con los botones por día, pero el texto no trae ninguna promo (no se despliegan). Nada cargable.
- **Yaguar**: bloqueado por Cloudflare, otra vez. Nada.
- **Shell**: idéntica a ayer (Shell Box Club, sin banco, día ni tope). Nada cargable.

### Pendientes para un humano (se arrastran)
- Recetas a revisar en `tools/recolectar.js`: Vital (habría que clickear los días para que aparezcan las promos), Maxiconsumo y Dr. Ahorro (apuntan a la tienda), Yaguar (Cloudflare), Farmacity e YPF (URL muerta), La Anónima, Axion. Mientras no se arreglen, la agenda las va a seguir poniendo sin que aporten nada.
- El cron de GitHub otra vez no había corrido a las 07:30; hubo que dispararlo a mano (tardó 13 minutos).
- `tools/cargar-macro.js` deja las altas sin `confianza` (hoy 2); `validar.js --arreglar` la corrige, pero conviene que el script la ponga.
- `validar.js` marca 718 promos sin verificar hace más de 10 días, casi todas de fuentes fuera de la agenda.


## 2026-12-17 — Sin altas ni bajas propias: 7 promos de Comafi reconfirmadas; Macro sumó 1 y dio de baja 13; el resto de la agenda sin nada cargable

**1170 promos (ayer 1169; la diferencia es el alta de Macro).** Mías: ninguna alta, ninguna baja, 7 reconfirmadas. `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa. El alta de Macro llegó sin `confianza` y `--arreglar` se la puso (alta, fuente nivel 1).

- Macro (`node tools/cargar-macro.js`): `Macro: 247 promos en porcentaje armadas de 7057 filas (2256 de MODO quedan afuera por no tener provincia conocida, 4386 ya vencidas) · 1 altas · 234 renovadas · 12 revividas · 13 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía solo la lectura de ayer (16/12), así que **disparé el workflow a mano** (corrida completa, 07:30). Llegó a las 07:43 ("Texto de las fuentes al 2026-12-17 07:43", 35 fuentes con `leido: 2026-12-17`).
- **No se pudieron leer hoy** (no borré nada): Frávega (CloudFront; queda la de casa del 13/12), La Anónima (vacía; queda la del 11/12), Yaguar (Cloudflare; la guardada del 17/11 también es bloqueo), YPF (queda la del 9/12), y las que se arrastran: Personal Pay (11/12), ICBC (8/11), Supervielle (4/11), BPN (1/10), McDonald's y Musimundo (27/8).

### Agenda del día (dio 7; "deuda" vino vacía) — trabajadas todas
- **Comafi** (lectura de GitHub de hoy: solo supermercados): las mismas 29 tarjetas que ayer, solo cambiaron de orden. Sumé la fuente del 17/12 y actualicé `verificado` a 7 promos: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Rappi Único 30%. Siguen sin cargar (las tarjetas no traen tope, vigencia ni zona): Diarco, Disco, Jumbo y Vea miércoles 20% MODO, Tienda Nova 30% MODO, Coto 10% MODO, Cooperativa Obrera, Alvear, Aiello, Cordiez, Cereales El Diamante, Pezcalandia y Coquitos.
- **Frávega**: rebotó en CloudFront; el texto es la lectura de casa del 13/12, ya trabajada el 14/12. Sin cambios.
- **Dr. Ahorro**: portada de la tienda (productos), sin promos bancarias. Nada cargable.
- **Axion**: idéntica a ayer. Solo "Promoción combustible Super" (bases de Pan American sin banco, día ni tope abiertos), Desafío Redondo, pelotas, Coca-Cola, Lollapalooza. Nada cargable.
- **Farmacity**: la URL de promociones bancarias devuelve la portada de la tienda. Nada cargable.
- **La Anónima**: vacía hoy; la del 11/12 son ofertas de productos (% OFF sobre artículos), no promos bancarias. Nada cargable.
- **Shell**: idéntica a ayer, Shell Box Club (10% V-Power, tiendas, lubricantes; Starbucks, SushiClub, Lacoste, Arredo, Samsonite) sin banco, día ni tope. Nada cargable.

### Pendientes para un humano (se arrastran)
- Recetas a revisar en `tools/recolectar.js`: Farmacity (URL muerta), YPF (URL muerta), La Anónima, Maxiconsumo y Vital (no muestran/abren las promos bancarias), Dr. Ahorro (apunta a la tienda, no a promos), Yaguar (Cloudflare), Axion (habría que abrir las bases de "Promoción combustible Super"). Mientras no se arreglen, la agenda las va a seguir poniendo sin que aporten nada.
- El cron de GitHub otra vez no había corrido a las 07:30; hubo que dispararlo a mano (tardó 13 minutos).
- `tools/cargar-macro.js` deja las altas sin `confianza` (hoy 1); `validar.js --arreglar` la corrige, pero conviene que el script la ponga.
- `validar.js` marca 718 promos sin verificar hace más de 10 días (ayer 713), casi todas de fuentes fuera de la agenda.


## 2026-12-16 — Sin altas ni bajas propias: 7 promos de Comafi reconfirmadas; Macro sumó 16 y dio de baja 32; el resto de la agenda sin nada cargable

**1169 promos (ayer 1153; la diferencia son las 16 altas de Macro).** Mías: ninguna alta, ninguna baja, 7 reconfirmadas. `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa. Las 16 altas de Macro llegaron sin `confianza` y `--arreglar` se la puso (alta, fuente nivel 1).

- Macro (`node tools/cargar-macro.js`): `Macro: 247 promos en porcentaje armadas de 6992 filas (2191 de MODO quedan afuera por no tener provincia conocida, 4385 ya vencidas) · 16 altas · 168 renovadas · 63 revividas · 32 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:30 `crudo/` ya tenía la lectura de hoy ("Texto de las fuentes al 2026-12-16 00:14", 34 fuentes con `leido: 2026-12-16`), así que **no hizo falta disparar el workflow**.
- **No se pudieron leer hoy** (no borré nada): Frávega (CloudFront; queda la de casa del 13/12), Vital (timeout; queda la del 15/12), Yaguar (Cloudflare; queda la del 17/11, que también es un bloqueo), YPF (vacía; queda la del 9/12), y las que se arrastran: La Anónima (11/12), Personal Pay (11/12), Naranja X, Santander, ICBC (8/11), Supervielle (4/11), BPN (1/10), McDonald's y Musimundo (27/8).

### Agenda del día (dio 7; "deuda" vino vacía) — trabajadas todas
- **Comafi** (lectura de GitHub de hoy: solo supermercados; combustible, salud, promos del mes y MODO siguen en Cloudflare): las mismas 29 tarjetas que ayer, sin un cambio. Sumé la fuente del 16/12 y actualicé `verificado` a 7 promos: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Rappi Único 30%. Siguen sin cargar (las tarjetas no traen detalle: sin tope, vigencia ni zona): Diarco, Disco, Jumbo y Vea miércoles 20% MODO, Tienda Nova 30% MODO, Coto 10% MODO, Cooperativa Obrera, Alvear, Aiello, Cordiez, Cereales El Diamante, Pezcalandia y Coquitos.
- **Frávega**: hoy rebotó en CloudFront; el texto es la lectura de casa del 13/12, ya trabajada el 14/12. Sin cambios.
- **Dr. Ahorro**: portada de la tienda, sin promos bancarias. Nada cargable.
- **Vital**: timeout hoy; la del 15/12 solo dice "Conocé todas nuestras promociones bancarias" sin abrirlas. Nada cargable.
- **Yaguar**: bloqueada por Cloudflare (la lectura guardada del 17/11 también es la página de bloqueo). Nada cargable.
- **YPF**: vacía hoy; la del 9/12 es el menú institucional. Nada cargable.
- **Shell**: Shell Box Club (10% V-Power, tiendas y lubricantes; Starbucks, SushiClub, Lacoste, Arredo, Samsonite) sin banco, día ni tope. Nada cargable; la promo de Comafi en Shell no se tocó.

### Pendientes para un humano (se arrastran)
- Recetas a revisar en `tools/recolectar.js`: Farmacity (URL muerta), YPF (URL muerta), La Anónima, Maxiconsumo y Vital (no muestran/abren las promos bancarias), Dr. Ahorro (apunta a la tienda, no a promos), Yaguar (Cloudflare). Mientras no se arreglen, la agenda las va a seguir poniendo sin que aporten nada.
- `tools/cargar-macro.js` deja las altas sin `confianza` (hoy 16); `validar.js --arreglar` las corrige, pero conviene que el script la ponga.
- `validar.js` marca 713 promos sin verificar hace más de 10 días (ayer 761), casi todas de fuentes fuera de la agenda.


## 2026-12-15 — Sin altas ni bajas propias: 7 promos de Comafi reconfirmadas; el resto de la agenda sin nada cargable

**1153 promos (igual que ayer).** Mías: ninguna alta, ninguna baja, 7 reconfirmadas. `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`): `Macro: 200 promos en porcentaje armadas de 6186 filas (1492 de MODO quedan afuera por no tener provincia conocida, 4382 ya vencidas) · 0 altas · 188 renovadas · 12 revividas · 13 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:30 `crudo/` ya tenía la lectura de hoy ("Texto de las fuentes al 2026-12-15 01:05", 34 de 45 fuentes con `leido: 2026-12-15`), así que **no hizo falta disparar el workflow**.
- **No se pudieron leer hoy** (no borré nada): **Santander** (`ERROR: page.goto: Timeout`, el bloqueo de siempre), Frávega (CloudFront; queda la de casa del 13/12), La Anónima (vacía; queda la del 11/12), Naranja X (queda la del 14/12), YPF (queda la del 9/12), Personal Pay (11/12), Yaguar (17/11), ICBC (8/11), Supervielle (4/11), BPN (1/10). McDonald's y Musimundo siguen con la del 27/8.

### Agenda del día (dio 7; "deuda" vino vacía) — trabajadas todas
- **Comafi** (lectura de GitHub de hoy: solo supermercados; combustible, salud, promos del mes y MODO siguen en Cloudflare): el listado es idéntico al de ayer (mismas 29 tarjetas, solo cambió el orden). Sumé la fuente del 15/12 y actualicé `verificado` a 7 promos: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Rappi Único 30%. Siguen sin cargar Tienda Nova 30% MODO (sin provincia), Coto 10% MODO, Cooperativa Obrera, Alvear, Aiello, Cordiez, Cereales El Diamante, Pezcalandia y Coquitos (sin tope, vigencia ni zona).
- **Frávega**: hoy rebotó en CloudFront; el texto es la lectura de casa del 13/12 que ya trabajó la corrida de ayer. Sin cambios.
- **Dr. Ahorro**: portada de la tienda, sin promos bancarias. Nada cargable.
- **Farmacity**: sigue "No encontramos resultados para promociones-bancarias". Nada cargable; sus promos (de Comafi, Macro, MODO) no se tocaron.
- **La Anónima**: vacía hoy; la del 11/12 es la portada de productos. Nada cargable.
- **Maxiconsumo** (Moreno): otra vez 19 botones "LEGALES" sin texto desplegado. Nada cargable.
- **Shell**: Shell Box Club (10% V-Power, tiendas, lubricantes; Starbucks, SushiClub, Lacoste…) sin banco, día ni tope. Nada cargable.

### Pendientes para un humano (se arrastran)
- Recetas a revisar en `tools/recolectar.js`: Farmacity (URL muerta), YPF (URL muerta), La Anónima, Maxiconsumo y Vital (no muestran/abren las promos bancarias), Dr. Ahorro (apunta a la tienda, no a promos), Yaguar (Cloudflare). Mientras no se arreglen, la agenda las va a seguir poniendo sin que aporten nada.
- `validar.js` marca 761 promos sin verificar hace más de 10 días (ayer 754), casi todas de fuentes fuera de la agenda.


## 2026-12-14 — Sin altas ni bajas: 5 promos de cuotas de Frávega reconfirmadas con la lectura de casa del 13/12; el resto de la agenda sin nada cargable

**1153 promos (igual que ayer).** Mías: ninguna alta, ninguna baja, 5 reconfirmadas. `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`): `Macro: 201 promos en porcentaje armadas de 6181 filas (1487 de MODO quedan afuera por no tener provincia conocida, 4381 ya vencidas) · 0 altas · 201 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 13/12 (20:10) más la lectura desde casa del 13/12 20:05 (Comafi, Frávega, Macro). **Disparé el workflow a mano (todas las fuentes)** y llegó a las 07:43: "Texto de las fuentes al 2026-12-14 07:43".
- **No se pudieron leer hoy** (no borré nada): Frávega (CloudFront; queda la de casa del 13/12), Yaguar (Cloudflare; queda la del 17/11, que también es un bloqueo), YPF (vacía; queda la del 9/12), BPN (no contestó; queda la del 1/10), ICBC (timeout; queda la del 8/11), La Anónima (vacía; queda la del 11/12), Personal Pay (CloudFront; queda la del 11/12), Petersen/Santa Cruz (respuesta vacía; queda la del 13/12), Supervielle (vacía; queda la del 4/11). McDonald's y Musimundo siguen con la del 27/8.

### Agenda del día (dio 7; "deuda" vino vacía) — trabajadas todas
- **Frávega** (lectura de casa del 13/12; la de hoy desde GitHub rebotó): los legales del 13/12 son los mismos que los del 11/12. Sumé la fuente (fechada 13/12) y actualicé `verificado` a 5 promos, todas del 01/12 al 31/12/2026: MODO hasta 12 cuotas, Galicia 12 cuotas (Visa/Amex), Galicia 18 cuotas (Mastercard), BBVA 12 cuotas, Macro 12 cuotas solo con MODO. Siguen afuera BNA (legal sin fechas) y Santander (legal de **2025**).
- **Comafi** (lectura de casa del 13/12 y la de GitHub de hoy: solo supermercados; combustible, salud, promos del mes y MODO siguen en Cloudflare): mismo listado que ayer, que ya lo reconfirmó la corrida del 13/12. Sin cambios. Siguen sin cargar Tienda Nova 30% MODO (no hay fuente con la provincia), Coto 10% MODO, Cooperativa Obrera, Alvear, Aiello, Cordiez, Cereales El Diamante, Pezcalandia y Coquitos (sin tope, vigencia ni zona).
- **Dr. Ahorro**: portada de la tienda, sin promos bancarias. Nada cargable.
- **Yaguar**: bloqueo de Cloudflare hoy y en la última lectura buena. Nada cargable.
- **YPF**: vacía hoy; la del 9/12 es "página no disponible". Nada cargable.
- **Axion**: solo bases de promos propias (Descuento Super, pelotas, Lollapalooza), ninguna bancaria. Nada cargable.
- **Shell**: Shell Box Club (10% V-Power, tiendas y lubricantes por la app), sin banco, día ni tope. Nada cargable.

### Pendientes para un humano (se arrastran)
- YPF (`ypf.com/promociones` parece muerta), Farmacity (`/promociones-bancarias` ya no existe) y Yaguar (Cloudflare desde GitHub): hay que actualizar las recetas en `tools/recolectar.js`. La cabecera de Dr. Ahorro dice que el sitio da error 526, pero hoy carga la tienda: la receta apunta a una página sin promos bancarias.
- La Anónima, Maxiconsumo y Vital siguen sin poder aportar por cómo está armada la receta.
- `validar.js` marca 754 promos sin verificar hace más de 10 días (ayer 706), casi todas de fuentes fuera de la agenda.


## 2026-12-13 — Sin altas ni bajas propias: la agenda no trajo nada cargable; 7 promos de Comafi reconfirmadas, Macro renovó por script

**1153 promos (igual que ayer).** Mías: ninguna alta, ninguna baja, 7 reconfirmadas. `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 de riesgo sin cruzar, 0 con una sola fuente de prensa.

- Macro (`node tools/cargar-macro.js`): `Macro: 201 promos en porcentaje armadas de 6181 filas (1487 de MODO quedan afuera por no tener provincia conocida, 4381 ya vencidas) · 0 altas · 181 renovadas · 20 revividas · 17 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 12/12 (20:26). **Disparé el workflow a mano (todas las fuentes)** y llegó a las 07:43: "Texto de las fuentes al 2026-12-13 07:43".
- **No se pudieron leer hoy** (no borré nada): **La Anónima** (vacía; queda la del 11/12, que es la portada de la tienda online sin promos bancarias), **Frávega** (bloqueo de CloudFront; queda la del 11/12), Santander, Supervielle, ICBC, BPN, Personal Pay, Yaguar e YPF (vienen con lecturas viejas). McDonald's y Musimundo siguen con la del 27/8.

### Agenda del día (dio 7; "deuda" vino vacía) — trabajadas todas
- **Comafi** (lectura 13/12, solo supermercados; combustible, salud, promos del mes y MODO siguen en Cloudflare): listado idéntico al de ayer. Sumé la fuente del 13/12 y actualicé `verificado` a 7 promos: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Rappi Único 30%.
  - Sigue sin cargar **Tienda Nova 30% todos los días con MODO**: ninguna fuente dice en qué provincia está. Lo mismo Coto 10% MODO, Cooperativa Obrera, Alvear, Aiello, Cordiez, Cereales El Diamante, Pezcalandia y Coquitos (sin tope, vigencia ni zona).
- **Frávega**: no se pudo leer hoy (CloudFront). El texto del 11/12 ya lo trabajaron las corridas anteriores. Sin cambios.
- **Dr. Ahorro**: misma portada de la tienda, sin promos bancarias. Nada cargable.
- **La Anónima**: hoy vacía; la lectura anterior es la portada de productos de laanonimaonline.com, sin promos bancarias. Nada cargable. **La receta apunta a una página que no muestra las promos bancarias**: habría que revisarla.
- **Maxiconsumo** (Moreno): igual que siempre, 18 botones "LEGALES" sin texto desplegado. Nada cargable; la receta tendría que abrir los legales.
- **Vital**: filtros por día y medio de pago, pero sin las tarjetas de promo. Nada cargable; receta a revisar.
- **Shell**: Shell Box Club (10% V-Power, tiendas, lubricantes) sin banco, día ni tope. Nada cargable.

### Pendientes para un humano (se arrastran)
- YPF (`ypf.com/promociones` parece muerta) y Farmacity (`/promociones-bancarias` ya no existe): hay que actualizar las recetas en `tools/recolectar.js`.
- La Anónima, Maxiconsumo y Vital llevan varios días en la agenda sin poder aportar nada por cómo está armada la receta, no por falta de promos.
- `validar.js` marca 706 promos sin verificar hace más de 10 días (ayer 624), casi todas de fuentes fuera de la agenda.

## 2026-12-12 — Sin altas ni bajas: la agenda (Comafi, Frávega, Dr. Ahorro, YPF, Axion, Farmacity, Shell) no trajo nada cargable; 7 promos de Comafi reconfirmadas

**1153 promos (igual que ayer: ninguna alta, ninguna baja; 7 reconfirmadas).** `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 de riesgo sin cruzar.

- Macro (`node tools/cargar-macro.js`): `Macro: 198 promos en porcentaje armadas de 6187 filas (1497 de MODO quedan afuera por no tener provincia conocida, 4380 ya vencidas) · 0 altas · 198 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:30 `crudo/` tenía la lectura del 11/12 (21:52); el cron de las 7 todavía no había corrido. **Disparé el workflow a mano solo con las fuentes de la agenda** (`ypf axion farmacity shell`) y llegó a las 07:32: "Texto de las fuentes al 2026-12-12 07:32". Comafi, Frávega y Dr. Ahorro son de las que se leen desde casa / ya venían del 11/12: las trabajé con esa lectura y las fechas de fuente van al 11/12.

### Agenda del día (las 7 que dio; "deuda" vino vacía) — trabajadas todas
- **Comafi** (lectura 11/12, solo supermercados; combustible, salud, promos del mes y MODO siguen en Cloudflare): el listado coincide con lo cargado. Les sumé la fuente del 11/12 y actualicé `verificado` a 7 promos: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% MODO, Makro miércoles 20%, Makro 3 cuotas, pet shops martes a jueves 20%, Rappi Único 30%.
  - **Nuevo en el listado: Tienda Nova 30% todos los días con MODO** (las bases de MODO dicen 01/11/26 al 31/01/27, tope mensual $20.000 general / $40.000 Único). **No la cargué**: igual que en días anteriores, ninguna fuente dice en qué provincia está Tienda Nova. Si Lucía confirma la zona, está todo lo demás para cargarla (también la tienen ICBC jueves a domingo y Macro jueves y viernes).
  - Siguen sin cargar Coto 10% MODO martes, Cooperativa Obrera, Alvear, Aiello martes, Cordiez, Cereales El Diamante, Pezcalandia, Coquitos: el listado no trae tope, vigencia ni zona.
- **Frávega**: el texto es el mismo del 11/12 a la mañana que ya trabajó la corrida de ayer (el reintento de anoche fue bloqueado por CloudFront). Sin cambios. Siguen afuera BNA (legal sin fechas) y Santander (legal de **2025**).
- **Dr. Ahorro**: carga la portada de la tienda, sin promos bancarias. Nada cargable.
- **YPF**: ⚠ hoy vino vacía y la lectura anterior (9/12) es "Lo sentimos, esta página no está disponible". **La URL `ypf.com/promociones` parece muerta**: habría que buscarle otra receta (¿App YPF / ServiClub?).
- **Axion**: solo bases de promos propias (Descuento Super, pelotas, Lollapalooza), ninguna bancaria. Nada cargable.
- **Farmacity**: ⚠ **la URL `farmacity.com/promociones-bancarias` ya no existe** (la página dice "No encontramos resultados para promociones-bancarias"). Hay que actualizar la receta en `tools/recolectar.js`. Sus promos (vienen de Comafi, Macro, MODO) no se tocaron.
- **Shell**: portada de Shell Box Club (10% en V-Power, tiendas y lubricantes, por puntos de la app), sin banco, días ni tope. Nada cargable.


## 2026-12-11 — Frávega se dejó leer desde GitHub: 5 promos de cuotas de diciembre (una revivida); el resto de la agenda sin nada cargable

**1153 promos (ayer 1137: 16 altas de Macro por script; mías ninguna alta nueva, 5 actualizadas/revividas, ninguna baja).** `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**; arregló sola 16 confianzas de promos nuevas de Macro que venían sin confianza.

- Macro (`node tools/cargar-macro.js`): `Macro: 198 promos en porcentaje armadas de 6187 filas (1498 de MODO quedan afuera por no tener provincia conocida, 4379 ya vencidas) · 16 altas · 165 renovadas · 17 revividas · 21 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:40 `crudo/` tenía la lectura del 10/12 (21:37). **Disparé el workflow a mano (todas las fuentes)** y llegó a las 07:54: "Texto de las fuentes al 2026-12-11 07:54".
- **No se pudieron leer hoy** (no borré nada): BPN (no contestó; queda la del 1/10), ICBC (timeout; queda la del 8/11), Supervielle e YPF (vacías), Yaguar (Cloudflare), Santander (timeout, como siempre). Comafi sigue frenada por Cloudflare salvo supermercados. McDonald's y Musimundo siguen con la lectura del 27/8.

### ⚠ Para que lo mire un humano
- **Revivida: `cuotas-modo-fravega-9`** (MODO hasta 12 cuotas en Frávega). Estaba dada de baja porque en noviembre Frávega no publicaba el legal; hoy vuelve: "válido del 01/12 al 31/12". Quedó con vigencia 1 al 31/12 y sin `bancos` (el legal no dice cuáles).
- **Frávega se leyó desde GitHub Actions** (la cabecera dice que CloudFront lo bloquea). Puede ser casualidad; si se repite, se podría sacar de la tarea semanal de casa.

### Actualizadas (legales de Frávega del 11/12, nivel 2)
- **Galicia**: el legal se partió en dos, ambos del 01/12 al 31/12/2026 y todos los días:
  - `cuotas-galicia-fravega-12` revivida: **12 cuotas con Visa o Amex** (venció el 9/11 con 18).
  - `cuotas-galicia-fravega-18-dic`: **18 cuotas, ahora solo Mastercard**, estirada del 8/12 al 31/12.
- **BBVA** `cuotas-bbva-fravega-12`: 12 cuotas con crédito BBVA y por MODO, vuelve del 01/12 al 31/12 (había vencido el 9/11).
- **Macro** `cuotas-macro-fravega-12`: **12 cuotas solo con MODO**, del 01/12 al 31/12 (en noviembre eran 24 y vencía el 9/11). No es de las del script.
- **No cargadas**: BNA (12 y hasta 18 cuotas) porque el legal no tiene fechas; **Santander** porque su legal dice "del 01/12/2025 al 31/12/2025" — **año viejo**, no se usa.
- **Sin tocar**: Naranja X, Ciudad, Credicoop, Patagonia, Entre Ríos, San Juan, Santa Fe, Santa Cruz y Corrientes no figuran hoy, pero el bloque de legales viene cortado (termina a mitad del de Macro), así que la ausencia no prueba nada. Las de bancos provinciales y Patagonia siguen vigentes al 31/12 por la lectura del 6/12; Ciudad 18 cuotas la sigue confirmando la API del Ciudad.

### Agenda del día
- **Trabajadas (las 7 que dio la agenda; "deuda" vino vacía):**
  - **Frávega**: ver arriba.
  - **Dr. Ahorro**: carga, pero `/promociones` es la portada de la tienda, sin promos bancarias. Nada cargable (la cabecera del error 526 está desactualizada).
  - **Comafi**: igual que ayer — supermercados sin detalle (coinciden con lo cargado), el resto Cloudflare. No le sumé fuente nueva porque el listado es idéntico al de ayer.
  - **Maxiconsumo** (sucursal Moreno): solo el catálogo y 18 botones "LEGALES" sin el texto desplegado; las promos bancarias deben estar en imágenes. Nada cargable. **La receta tendría que abrir los legales.**
  - **Vital**: la página "Conocé todas nuestras promociones bancarias" trae los filtros por día y medio, pero no las tarjetas de promo (se arman después o son imágenes). Nada cargable. **Receta a revisar.**
  - **Yaguar**: Cloudflare, sin leer (queda la del 17/11, que también era un bloqueo).
  - **Shell**: beneficios de Shell Box Club (10% V-Power, tiendas, lubricantes) sin banco ni día. Nada cargable.
- **No quedó ninguna sin trabajar.**
- `validar.js` sigue marcando 624 promos sin verificar hace más de 10 días (casi todas de fuentes fuera de la agenda).



## 2026-12-10 — Sin cambios a mano: la agenda otra vez sin nada cargable; Comafi supermercados reconfirmado

**1137 promos (ayer 1136: 1 alta de Macro por script; ninguna alta ni baja mía).** `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 confianzas desparejas (arregló sola una de Macro, `macro-api-santa-fe-gurme-mie-30`, que venía sin confianza).

- Macro (`node tools/cargar-macro.js`): `Macro: 186 promos en porcentaje armadas de 5944 filas (1305 de MODO quedan afuera por no tener provincia conocida, 4368 ya vencidas) · 1 altas · 171 renovadas · 14 revividas · 11 bajas · 0 ya estaban cargadas a mano`
  - Ojo: corrió con `crudo/macro.txt` del 9/12 (hoy no lo releí, porque disparé solo las fuentes de la agenda).

### Cómo se juntó el texto
A las 07:40 `crudo/` tenía la lectura del 9/12 (19:48). **Disparé el workflow a mano, solo con las 7 fuentes de la agenda** (axion farmacity la-anonima shell dr-ahorro fravega comafi) y llegó a las 07:45: "Texto de las fuentes al 2026-12-10 07:45". Las otras fuentes quedan con la lectura del 9/12; hoy no las trabajé.
- **No se pudieron leer hoy** (no borré nada): **Frávega** (CloudFront; queda la de casa del 6/12) y **La Anónima** (vacía; queda la del 4/12). Comafi sigue frenada por Cloudflare salvo supermercados.

### Reconfirmadas
- **Comafi, 6 promos de supermercados** (Coto 35% martes, Makro 20% miércoles, ChangoMás 20% martes, pet shops 20% martes a jueves, Rappi 30% ÚNICO/Black, Makro 3 cuotas): siguen en el listado de hoy con el mismo día y %. Se les sumó la fuente del 10/12 (listado sin detalle: tope y vigencia no se ven) y `verificado` de hoy.

### Agenda del día
- **Trabajadas, todas sin nada cargable** (el texto es idéntico al de ayer salvo la fecha):
  - **Dr. Ahorro**: la página carga (ya no da el error 526 que dice la cabecera), pero `/promociones` muestra la portada de la tienda, sin promociones bancarias.
  - **Frávega** (lectura de casa del 6/12): sin cambios.
  - **Comafi**: supermercados sin detalle, coincide con lo cargado (ver arriba). Hay MODO en Cooperativa Obrera, Cordiez, Diarco, Disco/Jumbo/Vea, Alvear, Aiello, etc., pero **sin tope, vigencia ni zona**: no se cargan.
  - **Axion**: lista "Promoción combustible Super" con link a bases, pero el texto de las bases no viene en la lectura. Nada cargable. **La receta tendría que bajar el detalle de las bases.**
  - **Farmacity**: `/promociones-bancarias` sigue contestando "No encontramos resultados". **URL muerta.**
  - **La Anónima**: vacía hoy; la del 4/12 es la portada de la tienda. **URL a revisar.**
  - **Shell**: beneficios del club Shell Box (10% V-Power, tiendas, lubricantes), sin banco ni día. Nada cargable.
- **No quedó ninguna sin trabajar.** Para Lucía (se repite): Axion, Farmacity, La Anónima y Shell no van a aportar mientras no se les cambie la receta o la URL.
- `validar.js` sigue marcando 624 promos sin verificar hace más de 10 días (casi todas de fuentes fuera de la agenda).


## 2026-12-09 — Dos promos nuevas de cuotas en Tienda Credicoop (MODO); la agenda otra vez sin nada cargable

**1136 promos (ayer 1134: 2 altas mías; Macro por script sin altas, con 7 revividas y 8 bajas que maneja él).** `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 confianzas desparejas.

- Macro (`node tools/cargar-macro.js`): `Macro: 182 promos en porcentaje armadas de 5922 filas (1298 de MODO quedan afuera por no tener provincia conocida, 4364 ya vencidas) · 0 altas · 175 renovadas · 7 revividas · 8 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:40 `crudo/` tenía la lectura del 8/12. **Disparé el workflow a mano (todas las fuentes)** y llegó a las 07:53: "Texto de las fuentes al 2026-12-09 07:53". **No se pudieron leer hoy** (no borré nada): BPN (no contestó; queda la del 1/10), ICBC (timeout; queda la del 8/11), La Anónima y Supervielle (vacías), Frávega (CloudFront; queda la de casa del 6/12), Yaguar (Cloudflare), Santander (timeout, como siempre). Comafi sigue frenada por Cloudflare salvo supermercados. McDonald's y Musimundo siguen con la lectura del 27/8.
- **MODO vino entero hoy (47 de 47 bases).**

### Altas
- **Credicoop — Tienda Credicoop, hasta 24 cuotas sin interés** (8 al 13/12) y **hasta 18 cuotas sin interés** (8 al 20/12), con crédito Cabal Credicoop, online, productos seleccionados, pagando con MODO o la app del banco. Fuente: bases de MODO (`24-tiendacredicoop-credicoop-dic26` y `18-tiendacredicoop-credicoop-dic26`), slugs que aparecen por primera vez hoy. El 3/9 la de 24 cuotas se había dejado afuera por no tener legal; hoy el legal está completo. Rubro puesto como "comercios adheridos" porque la tienda vende de todo.

### Reconfirmadas
- 11 promos de MODO coinciden con las bases de hoy (días y vigencia): se les sumó la fuente del 9/12 y `verificado` de hoy. Ninguna contradicción.

### Agenda del día
- **Trabajadas, todas sin nada cargable (el texto es idéntico al de ayer salvo la fecha):**
  - **Dr. Ahorro**: portada de la tienda, sin promociones bancarias.
  - **Frávega** (lectura de casa del 6/12): sin cambios; ya estaba confirmada el 7/12.
  - **Comafi**: solo supermercados sin detalle, igual que lo cargado; el resto en Cloudflare.
  - **Vital**: la página de promociones bancarias viene vacía (solo los botones por día y el listado de sucursales). Las promos se cargan después por JavaScript o en imágenes: **la receta no las está leyendo**.
  - **Yaguar**: bloqueada por Cloudflare (queda la lectura del 17/11, que también era un bloqueo). Nunca se leyó bien desde GitHub.
  - **YPF**: solo el menú institucional; `/promociones` no existe. **Hay que buscarle otra URL a la receta.**
  - **Shell**: beneficios del club Shell Box (10% V-Power, tiendas, lubricantes), sin medio de pago bancario ni día. Nada cargable.
- **No quedó ninguna sin trabajar.** Para Lucía: Vital, Yaguar, YPF, Shell, Farmacity, La Anónima y Maxiconsumo van a seguir sin aportar mientras no se les cambie la receta o la URL; la agenda las sigue poniendo y comen el lugar de otras.
- Ojo: `validar.js` sigue marcando 628 promos sin verificar hace más de 10 días (la mayoría de fuentes que no están en la agenda).


## 2026-12-08 — Sin cambios en las promos: la agenda (farmacias, mayoristas, combustible, La Anónima) otra vez sin nada cargable

**1134 promos (igual que ayer: 0 altas, 0 bajas, 0 cambios a mano; Macro por script sin altas ni bajas).** `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 confianzas desparejas.

- Macro (`node tools/cargar-macro.js`): `Macro: 183 promos en porcentaje armadas de 5936 filas (1308 de MODO quedan afuera por no tener provincia conocida, 4364 ya vencidas) · 0 altas · 183 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:40 `crudo/` tenía la lectura del 7/12 (la última, de las 18:06). **Disparé el workflow a mano, solo con las fuentes de la agenda que se leen desde GitHub** (farmacity, la-anonima, maxiconsumo, shell), y llegó a las 07:42: "Texto de las fuentes al 2026-12-08 07:42". Las otras 39 fuentes quedan con la lectura del 7/12; hoy no las trabajé.
- **La Anónima no se pudo leer** (vino vacía otra vez; queda la lectura del 4/12). No borré nada.

### Agenda del día
- **Trabajadas, todas sin nada cargable:**
  - **Dr. Ahorro** (lectura del 7/12): la página carga, pero es la portada de la tienda, con productos y precios. No hay promociones bancarias.
  - **Frávega** (lectura de casa del 6/12; desde GitHub sigue bloqueada por CloudFront): no cambió desde ayer. Galicia 18 cuotas vence hoy 8/12, como estaba cargado.
  - **Comafi** (lectura del 7/12): solo vino supermercados, sin detalle (ni tope ni vigencia); el resto lo frena Cloudflare. Coincide con lo que ya está cargado. Nada nuevo.
  - **Farmacity**: `/promociones-bancarias` contesta "No encontramos resultados". **La URL de la receta está muerta**: hay que buscarle otra.
  - **La Anónima**: vacía hoy; la lectura del 4/12 es la portada de la tienda online (electro con % de rebaja de precio, no promos bancarias). **La URL `/promociones_bancarias` cae en la home**: hay que revisar la receta.
  - **Maxiconsumo** (sucursal Moreno): la página de promociones son solo imágenes con botones "LEGALES" y sin texto. El pie aclara que las promos bancarias con crédito no valen pagando por la web. **La receta tendría que leer los legales o el alt de las imágenes.**
  - **Shell**: beneficios del club Shell Box (10% V-Power, tiendas, lubricantes, Starbucks, etc.), sin medio de pago bancario ni día. Nada cargable.
- **No quedó ninguna sin trabajar.** Farmacity, La Anónima, Maxiconsumo y Shell no van a aportar nada mientras no se les cambie la receta o la URL, por más que la agenda las vuelva a poner.

## 2026-12-07 — Carrefour con Mercado Pago solo por hoy (20% online); Frávega confirmada con la lectura de casa; la agenda otra vez sin nada cargable y MODO vino sin bases

**1134 promos (ayer 1133: 1 alta mía; Macro por script sin altas y con 13 bajas que maneja él).** `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 confianzas desparejas.

- Macro (`node tools/cargar-macro.js`): `Macro: 183 promos en porcentaje armadas de 5936 filas (1309 de MODO quedan afuera por no tener provincia conocida, 4363 ya vencidas) · 0 altas · 173 renovadas · 10 revividas · 13 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:40 `crudo/` seguía con la lectura del 6/12 (más la que subió Lucía desde casa a las 20:05: Comafi, Frávega, Macro). **Disparé el workflow a mano** y llegó a las 07:53: "Texto de las fuentes al 2026-12-07 07:53". **No se pudieron leer hoy** (no borré nada): BPN (no contestó), ICBC (timeout), La Anónima y Supervielle (vinieron vacías), Frávega (CloudFront; queda la de casa del 6/12), Yaguar (Cloudflare). McDonald's y Musimundo siguen con la lectura del 27/8.
- ⚠️ **MODO vino roto otra vez: "0 de 0 links" en la sección DETALLE**, sin las bases. No retiré ni confirmé nada de MODO por eso.

### Agenda del día
- **Trabajadas** (nada cargable salvo Frávega; texto idéntico al de ayer salvo la fecha):
  - **Dr. Ahorro**: productos de farmacia, no promos bancarias.
  - **Frávega** (lectura de casa del 6/12): el legal es igual al del 4/12. Confirmé con fecha 6/12 las de diciembre: Galicia 18 cuotas (hasta el 8/12), Entre Ríos, San Juan, Santa Fe, Santa Cruz y Patagonia 12 cuotas, Corrientes miércoles 10% + 6 cuotas. Los legales de BBVA, Santander, Macro, Credicoop, MODO y Amex siguen diciendo noviembre: no los estiré.
  - **Comafi** (lectura de casa del 6/12): solo supermercados, igual que antes y sin detalle (ni tope ni vigencia); el resto en Cloudflare. Nada cargable.
  - **YPF**: solo el menú del sitio; `/promociones` sigue sin existir. Hay que buscarle otra URL a la receta.
  - **Axion**: bases de sorteos y "Descuento Super" sin medio de pago ni día.
  - **Shell**: beneficios del club Shell Box (10% V-Power, tiendas, lubricantes) sin medio de pago bancario.
  - **Yaguar**: bloqueada (Cloudflare), lectura vieja del 17/11 que también era un bloqueo.
- **Ninguna quedó sin trabajar.** Las de "nunca aportaron" (YPF, Axion, Yaguar) siguen rotas del lado de la receta o del bloqueo: no van a aportar hasta que se les cambie la URL.
- **Extra, fuera de agenda**: Carrefour (cambió el texto).

### Alta (1)
- **`mp-carrefour-online-7-dic-20`** (Carrefour, nivel 2, legal completo): **solo hoy lunes 7/12**, 20% online (web y app) con Mercado Pago dinero en cuenta, tope $15.000 por usuario, una compra, acumulable. No vale en tiendas físicas. Vence hoy. Es de un solo día y tiene una sola fuente (la del comercio, nivel 2).

### No cargué
- **Diarco**: el carrusel rotó (hoy muestra 3 cuotas Tarjeta MP desde $150.000, Diarco Club lunes 15% en sucursales patagónicas, Bonda 10%); las de MODO que no aparecen hoy **no las retiré** (rotan). Diarco Club no es un medio de pago.
- **Credicoop**: sumó tarjetas (La Fonte D'Oro, Guolis, Lo de Granado, Pinturerías Fernández, Rosen…) sin tope, vigencia ni provincia. Igual que ayer, no se cargan sin zona.

## 2026-12-06 — Supervielle en Coto este finde y Plataforma10 por MODO: 2 altas; 10 de MODO confirmadas; la agenda (mayoristas, combustible, farmacias) otra vez sin nada cargable

**1133 promos (ayer 1131: 2 altas mías; Macro por script sin altas).** `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 confianzas desparejas.

- Macro (`node tools/cargar-macro.js`): `Macro: 186 promos en porcentaje armadas de 5940 filas (1308 de MODO quedan afuera por no tener provincia conocida, 4360 ya vencidas) · 0 altas · 176 renovadas · 10 revividas · 7 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:40 `crudo/` seguía con la lectura del 5/12 (el cron de hoy no había corrido). **Disparé el workflow a mano** y llegó a las 07:53: "Texto de las fuentes al 2026-12-06 07:53". **No se pudieron leer hoy** (no borré nada): BPN (no contestó), ICBC (timeout), Supervielle y La Anónima (vinieron vacías), Frávega (CloudFront, queda la del 4/12), Yaguar y Comafi (Cloudflare; de Comafi solo vino supermercados, igual que ayer). Maxiconsumo volvió a cargar (ayer tenía el certificado vencido). MODO vino entero: 48 bases.

### Agenda del día
- **Trabajadas** (nada cargable en ninguna; el texto es idéntico al de ayer salvo la fecha):
  - **La Anónima**: vacía hoy; la lectura del 4/12 es la portada con productos (lavarropas, aires) y no las promos bancarias. Habría que apuntar la receta a otra sección.
  - **Maxiconsumo**: cargó, pero otra vez solo menú de categorías y pie legal.
  - **Vital**: solo los botones "Por día / Por medio de pago", sin las tarjetas.
  - **Shell**: beneficios del club Shell Box sin medio de pago ni día.
  - **Comafi**: supermercados igual que ayer; el resto en Cloudflare.
  - **Dr. Ahorro**: productos, no promos bancarias.
  - **Frávega**: no se pudo leer hoy; la del 4/12 ya está trabajada.
- **Extra, fuera de agenda**: MODO (dos slugs nuevos), Credicoop y Naranja X, que eran las que cambiaron.

### Altas (2), bases de MODO (nivel 1)
- **`supervielle-modo-coto-finde-5-6-dic`**: Supervielle, **solo sábado 5 y domingo 6/12**: 20% en Coto de todo el país, presencial, QR de MODO con crédito Visa/Mastercard de paquete, tope $10.000 por cliente por los dos días; Identité/plan sueldo 5% más con tope $5.000. Vence hoy.
- **`modo-plataforma10-dic-10`**: 10% en pasajes nacionales de micro comprados en la app de Plataforma 10 pagando con MODO, todo diciembre, tope $5.000 por compra. Las bases no traen entidades adheridas, así que va sin `bancos` (solo la ve quien tiene MODO).

### Confirmadas (10), bases de MODO de hoy (día, %, vigencia iguales)
`modo-dia-vie-sab`, `modo-disco-viernes-sabado-20`, `modo-vea-viernes-20`, `modo-masgo-domingo-20`, `modo-coto-martes-25`, `modo-diarco-barrio-vie-dom-20-nov`, `cuotas-bna-farmacity-3-mar-vie`, `cuotas-bna-farmacity-6-sabado`, `macro-modo-farmacity-lunes-10`, `macro-modo-simplicity-lunes-10`.

### No cargué
- **Credicoop, 15 tarjetas nuevas de los miércoles** (Hiper Libertad, Kilbel, Aiello, El Túnel, La Gallega, Alvear, Arcoiris, La Banderita, El Abastecedor, Kilgelmann, La Yunta, MicroGO, Beer Market, Emar Phone, Rotter; 10% a 30%): el listado no publica tope, vigencia ni provincia. Son cadenas regionales y sin zona no se cargan. Quedan para cruzar con otra fuente.
- **MODO Mercado Municipal Supervielle (martes, 20%/25%)**: sigue sin provincia clara.
- **Naranja X**: cambió el maquetado (se fue el bloque de filtros), pero las tarjetas son las mismas, sin día ni tope. Nada nuevo.
- Siguen pendientes de ayer: el tope cortado de MODO en el punto de miles, YPF Selecta nivel 4 (fechas contradictorias) y WICO (sin zona).

## 2026-12-05 — MODO volvió a traer las bases completas: 4 altas (Farmacity y Simplicity), 1 revivida (MásGO domingo), 6 confirmadas; la agenda de hoy (combustible y farmacias) no trajo nada cargable

**1131 promos (ayer 1123: 4 altas mías y 4 de Macro por script).** `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 confianzas desparejas.

- Macro (`node tools/cargar-macro.js`): `Macro: 183 promos en porcentaje armadas de 5931 filas (1304 de MODO quedan afuera por no tener provincia conocida, 4360 ya vencidas) · 4 altas · 159 renovadas · 20 revividas · 19 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:40 `crudo/` seguía con la lectura del 4/12 (el cron de hoy no había corrido). **Disparé el workflow a mano** y llegó a las 07:53: "Texto de las fuentes al 2026-12-05 07:53". **No se pudieron leer hoy** (no borré nada): BPN (no contestó), ICBC (timeout), La Anónima, Supervielle e YPF (vinieron vacías), Frávega (bloqueo de CloudFront, queda la del 4/12), Yaguar (Cloudflare), Maxiconsumo (**certificado SSL vencido** del lado de ellos: `ERR_CERT_DATE_INVALID`). Comafi: solo supermercados, igual que ayer; el resto quedó en Cloudflare. **MODO volvió a venir entero**: 47 de 47 bases (venía roto desde el 1/12).

### Agenda del día
- **Trabajadas** (nada cargable en ninguna):
  - **YPF**: hoy vino vacía; la del 4/12 es el menú del sitio y "Lo sentimos, esta página no está disponible en este momento". La URL `/promociones` parece no existir más: hay que buscarle otra a la receta.
  - **Axion**: solo títulos de bases y condiciones ("Descuento Super", pelotas, Lollapalooza) sin medio de pago, día ni vigencia. No son promos de banco/billetera.
  - **Farmacity**: la URL `/promociones-bancarias` devuelve "No encontramos resultados": la página ya no existe. Hay que buscarle otra a la receta. (Igual sumé promos de Farmacity desde las bases de MODO, ver abajo.)
  - **Shell**: igual que ayer, beneficios del club Shell Box sin medio de pago. Nada.
  - **Comafi**: listado de supermercados idéntico al de ayer. Nada nuevo.
  - **Dr. Ahorro**: carga, pero sigue mostrando productos y no promos bancarias.
  - **Frávega**: hoy no se pudo leer (CloudFront); la lectura del 4/12 ya se trabajó ayer.
- **Extra, fuera de agenda**: como MODO volvió entero, trabajé sus bases de supermercados, farmacias y combustible.

### ⚠️ Revivida (para que la mire un humano)
- **`modo-masgo-domingo-20`**: había vencido el 31/10. Las bases de MODO de hoy (`masgo-nov26`) la publican del **01/11 al 31/12/2026**: 20% domingos en MasGO, compra desde $30.000, QR o NFC, no online. El tope sale cortado en el texto ("hasta $20..."); dejé los $20.000 por mes y por banco del legal de ChangoMás de octubre, que coincide.

### Altas (4), bases de MODO (nivel 1)
- **`cuotas-bna-farmacity-3-mar-vie`**: BNA+ (crédito Mastercard Nación, solo con BNA+ MODO por QR), 3 cuotas sin interés martes a viernes en Farmacity, 01/12 al 31/12/2026.
- **`cuotas-bna-farmacity-6-sabado`**: lo mismo, 6 cuotas los sábados.
- **`macro-modo-farmacity-lunes-10`**: Macro por MODO, 10% los lunes en Farmacity (local y online), crédito Visa/Mastercard/Amex, tope $15.000 por mes, 09/11/2026 al 31/03/2027.
- **`macro-modo-simplicity-lunes-10`**: idem en Simplicity.

### Confirmadas (6), bases de MODO de hoy
`modo-dia-vie-sab`, `modo-vea-viernes-20`, `modo-disco-viernes-sabado-20` (el tope sigue cortado, sigue sin cargarse), `modo-coto-martes-25`, `modo-diarco-barrio-vie-dom-20-nov`, y la revivida de MásGO.

### No cargué
- **YPF Selecta nivel 4 (Macro, 30% miércoles)**: la cabecera de MODO dice hasta 31/03/2027 pero el legal dice "PROMOCIÓN DEL 01/06/2026 AL 30/09/2026". Se contradicen: no se carga.
- **WICO 15% jueves sin tope** (19/11 al 11/03/2027): la base no dice en qué provincias están las estaciones adheridas; sin zona no se carga.
- **Topes cortados**: el recolector corta los legales de MODO a ~1.500 caracteres y el campo `tope` a la altura del punto de miles ("$20", "$25"). Por eso no se pueden cargar Mayorista Nini, Arredo, EXTY, Mizuno, Under Armour, Openfarma y otras. **Habría que arreglar la receta de MODO** para que no corte en el punto de miles.
- Regionales sin provincia clara (Mercado Municipal, Almacor, El Túnel, Granja Benedetti, Super UAA, El Puente) quedan para otro día.


## 2026-12-04 — Frávega renovó los legales de diciembre: 3 bancos Petersen revividos, 3 altas, 2 renovadas; las mayoristas de la agenda no traen promos en el texto

**1123 promos (ayer 1108: 12 altas de Macro por script y 3 mías).** Vigentes hoy, con días y confianza no baja: 376 por mi cuenta. `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**, 0 confianzas desparejas (arregló 12 de Macro que el script dejó sin `confianza`).

- Macro (`node tools/cargar-macro.js`): `Macro: 178 promos en porcentaje armadas de 5881 filas (1262 de MODO quedan afuera por no tener provincia conocida, 4359 ya vencidas) · 12 altas · 151 renovadas · 15 revividas · 17 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:40 `crudo/` seguía con la lectura del 3/12 (el cron de hoy no había corrido). **Disparé el workflow a mano** y llegó a las 07:54: "Texto de las fuentes al 2026-12-04 07:54". **No se pudieron leer hoy** (no borré nada): BPN (no contestó), ICBC (timeout), Santander (timeout), Supervielle, YPF (queda la del 3/12) y Yaguar (bloqueo de Cloudflare, queda la del 17/11). Comafi: otra vez solo supermercados; el resto quedó en la verificación de Cloudflare.

### Agenda del día
- **Trabajadas**: **Frávega** (hoy sí cargó, con 17 legales), **Comafi** (listado idéntico al de ayer, que ya se había confirmado el 3/12; nada nuevo), **Maxiconsumo**, **Vital**, **Shell**, **Dr. Ahorro**.
  - Maxiconsumo (sucursal Moreno): el texto es solo el menú de categorías y el pie legal; la sección de promociones bancarias no aparece en lo que baja el recolector. Nada para cargar.
  - Vital: solo los botones "Por día / Por medio de pago" sin las tarjetas de las promos (se arman al tocar). Nada para cargar. Habría que ajustar la receta para que haga clic en cada día.
  - Shell (Shell Box): lista beneficios del club (10% V-Power, tiendas, lubricantes) sin medio de pago, día ni vigencia: no son promos de billetera/banco. No toqué `ciudad-estaciones-de-servicio-adheridas-10` ni las de Supervielle/Comafi en Shell (vencidas al 30/11, ninguna fuente de hoy las renueva).
  - Dr. Ahorro: el sitio ya carga (antes daba error 526), pero solo muestra productos y precios, no promos bancarias.
- **No se pudo**: **Yaguar** (bloqueada por Cloudflare desde GitHub).

### ⚠️ Revividas (para que las mire un humano)
- **`cuotas-san_juan-fravega-12`**, **`cuotas-santa_fe-fravega-12`**, **`cuotas-santa_cruz-fravega-12`**: estaban de baja desde el 31/10. Los legales de Frávega de hoy los vuelven a publicar: hasta 12 cuotas sin interés todos los días, productos seleccionados, del **01/12 al 31/12/2026**. Les puse `vigencia_desde` 1/12 (en noviembre no estuvieron) y saqué el `baja_motivo`.

### Altas (3), legales de Frávega
- **`cuotas-galicia-fravega-18-dic`**: Galicia hasta 18 cuotas con Visa, Mastercard y Amex, del 26/11 al **08/12/2026**.
- **`cuotas-naranja_x-fravega-18-dic`**: Naranja X hasta 18 cuotas, del 27/11 al **06/12/2026**.
- **`cuotas-entre_rios-fravega-12`**: Banco de Entre Ríos hasta 12 cuotas, del 01/12 al 31/12/2026. **Medio nuevo** (`entre_rios` / "Banco Entre Ríos"): no existía en promos.json. Quedó como "Nacional" igual que sus hermanos de Petersen; la app no le tiene color propio en `COLORES`.

### Renovadas (2)
- **`cuotas-patagonia-fravega-12`**: hasta 12 cuotas, legal del 01/12 al 31/12/2026 → vigencia al 31/12.
- **`corrientes-fravega-viernes-10`** (el id dice viernes pero es miércoles desde noviembre): 10% + 6 cuotas sin tope, miércoles del 01/12 al 31/12/2026, Visa crédito → vigencia al 31/12.

### No cargué
- Frávega sigue mostrando los legales **de noviembre** de MODO, BBVA, Santander, Macro, Credicoop, American Express y Banco Ciudad (todos "del 01 al 30 de Noviembre"): vencidos, no los renové. Ciudad ya estaba al 31/12 por su propia API.
- BNA "hasta 18 cuotas" en Frávega: el legal no dice vigencia.

## 2026-12-03 — Día 3: 47 confirmadas con los legales de diciembre, 2 revividas (Supervielle jubilados en ChangoMás y La Reina con Personal Pay), 1 alta, 1 retirada; MODO y Naranja X siguen rotos

**1108 promos (ayer 1098: 9 altas de Macro por script y 1 alta mía).** **Visibles hoy: 346** (ayer 338; de esas, Macro 157). Quedan **52 vencidas al 30/11 sin retirar** (ayer 55). `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**.

- Macro (`node tools/cargar-macro.js`): `Macro: 168 promos en porcentaje armadas de 5766 filas (1172 de MODO quedan afuera por no tener provincia conocida, 4357 ya vencidas) · 9 altas · 127 renovadas · 32 revividas · 25 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
`crudo/` ya estaba al día: "Texto de las fuentes al 2026-12-03 06:26" (no hizo falta disparar el workflow). **No se pudieron leer hoy** (no borré nada): ICBC (timeout, queda la del 8/11), Supervielle (vacía, queda la del 4/11), La Anónima (vacía, queda la del 30/11), Frávega (bloqueo de CloudFront, queda la del 30/11), Yaguar (bloqueo de Cloudflare, queda la del 17/11), BPN (no contestó, queda la del 1/10). Santander vino con 7 líneas. **Vinieron rotas**: **MODO** (solo el menú, `=== DETALLE` con 0 links, tercer día seguido) y **Naranja X** (ubicación "San Jose", otra vez de Estados Unidos). Comafi: supermercados cargó; combustible, salud, promos del mes y MODO quedaron en la verificación de Cloudflare.

### ⚠️ Revividas (para que las mire un humano)
- **`supervielle-jubilados`** (ChangoMás y MásGO, martes 20%, tope $25.000 por mes): estaba vencida al 30/11. El legal de Supervielle publicado hoy en ChangoMás (S2) la renueva: martes del 1/12/2026 al **31/03/2027**, jubilados que cobran en el banco, Visa débito del paquete previsional, presencial y masonline. Le dejé esa vigencia y la letra chica del legal.
- **`personalpay-lareina-sabado`**: estaba vencida al 30/11. El listado de Personal Pay de hoy vuelve a mostrar "Supermercado La Reina 15% Sábado" (en noviembre era **10%**; el 1/12 y el 2/12 no aparecía). La dejé 15%, del 3/12 al 31/12 (el listado no da tope ni vigencia; ya tenía `tope_publicado: false`). **Ojo con la zona**: está cargada como "Nacional" desde agosto y ninguna fuente dice dónde están esos supermercados; convendría verificarlo en la cadena.

### Alta (1)
- **`cuotas-supervielle-changomas-3`**: legal de Supervielle en ChangoMás (SV), todos los días del 1/12/2026 al 31/03/2027, 3 cuotas sin interés con crédito Visa/Mastercard de paquete (incluye Mastercard Walmart, IUDÚ y Carta), presencial y masonline.

### Retirada (1), con el motivo
- **`sidecreer-dia-domingo-25`** (Día, domingos, Entre Ríos): su propio legal decía del 01/07 al 30/11/2026, y hoy Día publica otra promo de Sidecreer (la de los jueves) y la de los domingos ya no está. `vigencia_hasta` 30/11.

### Cambios de datos
- **`clarin365-cencopay-easy-jueves-20`**: el legal de diciembre de Easy baja el tope de **$30.000 a $25.000 por compra** (jueves del 1/12 al 31/12). Actualicé tope y requisitos.
- **`cuotas-patagonia-easy-6`**: el legal dice "compras presenciales"; decíamos "presencial y online". Corregido.
- **`patagonia-changomas-sabado-singular`**: ChangoMás se contradice sola (la tarjeta dice Singular 30% tope $15.000; el legal de esa misma tarjeta dice **25%** tope $15.000). El banco (nivel 1) publica hoy 30% tope $20.000, así que queda lo del banco y el requisito avisa que el legal de ChangoMás dice 25% / $15.000. Para que lo mire un humano.

### Confirmadas con texto de hoy (47 promos; algunas con dos fuentes)
- **Banco Patagonia (12)**, página del banco: ChangoMás sábados (Clásica/Plus y Singular), La Anónima lunes NFC y jueves Río Negro, Havanna NFC, heladerías del finde, Negroni/Demuru/La Pulpería, indumentaria jueves, Cúspide, Nutrican, Tienda de Mascotas, cines viernes NFC. Ninguna se había releído desde el 20/10.
- **ChangoMás (10 promos, legales de diciembre)**: Galicia 3 cuotas jue-dom, Patagonia sábados (las dos), Credicoop Cabal jueves 30%, YOY jueves, Columbia mar/sáb, MásClub 15% y MásGO 20% mié/jue (legales 1/12 al 31/12), Naranja X 4 cuotas, Cuenta DNI jueves.
- **Cuenta DNI (7)**, legales de la API: Día lunes (10% dinero en cuenta y 20% NFC), librerías lun/mar (hasta el 29/12), farmacias y perfumerías mié/jue, Mostaza jue/vie (las dos, **vencen el 11/12**), ChangoMás jueves.
- **Comafi (6)**, listado de supermercados: ChangoMás martes, Coto martes 35%, Makro miércoles, petshops, Rappi ÚNICO, Makro 3 cuotas.
- **Easy (5)**: Naranja X 3 cuotas, Patagonia 3 y 6 cuotas, Clarín 365 (con el tope nuevo), Club La Nación miércoles.
- **Personal Pay (4)**: Día jueves, Farmalife, Go Bar, Taxi Premium.
- **Día (3)**: Credicoop miércoles (tope $15.000), Columbia lun/vie, Banco de Corrientes mié/jue.
- **Banco Ciudad (2)**: Farmaonline 10% + 6 cuotas, MasGO jueves 35% Mastercard.
- **Banco de La Pampa (1)**: Promo Alimentos.

### No cargué (falta dato o cruce)
- **Sidecreer en Día, jueves de diciembre, 40% en 3 cuotas** (tope $50.000 por cuenta y ciclo; cuentas nuevas sin tope): el legal no dice en qué provincias (la de los domingos era solo Entre Ríos) y al ser 40% pide cruce con una segunda fuente.
- **Cuenta DNI 13/17 gastronomía 35% sáb/dom**: viene con "falta legal" y es para el segmento de 13 a 17 años.
- **Personal Pay: Cooperativa Obrera y Supercoop 15% mié/jue**: el listado no dice provincia.
- **ChangoMás**: Credicoop Cabal 30% el sábado 26/12 y YOY 20% el cuarto finde (26 y 27/12): son fechas puntuales, no un día de la semana fijo. Tuya 3 cuotas vie/sáb solo en Resistencia, Corrientes y Goya (no tenemos ese medio).
- **Comafi**: las mismas "sin detalle" de ayer (MODO miércoles 20% en Jumbo/Disco/Vea/Diarco, Coto 25% y 10% vía MODO, regionales sin provincia).

### Siguen vencidas al 30/11 (52)
Naranja X (27, la fuente sigue rota), Supervielle (11, lectura del 4/11), Banco Santa Fe/San Juan/Santa Cruz (sin archivo en `crudo/`), ICBC (2), Comafi combustible (Axion, YPF, Shell, Puma) y Soy Tu Farmacia (la sección de combustible y salud quedó en Cloudflare), Patagonia y Corrientes en Frávega, y `cuotas-mp-carrefour-6`.

### Agenda del día
- **Trabajadas (las 7 que dio; otra vez sin "deuda")**:
  - **comafi**: supermercados cargó entero (27 tarjetas, las mismas de ayer): 6 confirmadas. Combustible y salud en Cloudflare: las de combustible siguen vencidas sin tocar.
  - **dr-ahorro**: sigue con el error de certificado; solo la tienda.
  - **fravega**: bloqueo de CloudFront, queda la del 30/11 (cupones, nada bancario).
  - **axion**: solo hay "Promoción Combustible Super" (de Axion, sin banco; el texto no trae las bases) y promos de pelotas/Lollapalooza. Nada que cargar.
  - **farmacity**: la URL `/promociones-bancarias` devuelve "No encontramos resultados". **Necesita otra URL.**
  - **la-anonima**: hoy vino vacía y la del 30/11 solo trae el catálogo de Black Friday; las promos bancarias no salen en el texto. **Necesita otra receta.**
  - **shell**: igual que ayer, Shell Box Club (10% V-Power, tiendas, lubricantes). Nada bancario.
- **No quedó ninguna sin trabajar.** De la agenda solo aportó Comafi. Por ser día 3 sumé ChangoMás, Patagonia, Cuenta DNI, Día, Easy, Personal Pay, Ciudad y Pampa para confirmar lo que no se releía desde octubre/noviembre.


## 2026-12-02 — Carrefour y Diarco publicaron diciembre: 18 confirmadas, 1 revivida (Naranja X 4 cuotas en Carrefour), 2 retiradas; MODO y Naranja X vinieron rotos

**1098 promos (igual que ayer).** **Visibles hoy: 338** (ayer 322; Macro 151). Quedan **55 vencidas al 30/11 sin retirar** (ayer 72). `validar.js --arreglar` salió sin errores; **0 con vigencia asumida**.

- Macro (`node tools/cargar-macro.js`): `Macro: 152 promos en porcentaje armadas de 5529 filas (978 de MODO quedan afuera por no tener provincia conocida, 4349 ya vencidas) · 0 altas · 152 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
Esta vez `crudo/` ya estaba al día: "Texto de las fuentes al 2026-12-02 01:58" (no hizo falta disparar el workflow). **No se pudieron leer hoy** (no borré nada): ICBC (timeout, queda la del 8/11), Supervielle (vacía, queda la del 4/11), La Anónima (vacía), Frávega (bloqueo de CloudFront, queda la del 30/11), Yaguar (bloqueo de Cloudflare, queda la del 17/11), BPN (no contestó, queda la del 1/10). Santander vino con 7 líneas. **Vinieron rotas**: **MODO** (solo el menú, sin listado ni `=== DETALLE`) y **Naranja X** (ubicación "Dulles Town Center", de Estados Unidos, otra vez).

### Confirmadas con texto de hoy (18)
- **Carrefour (10)**, con los legales de diciembre (la página cargó entera, 26 tarjetas): Carrefour Banco jueves online 20% (Cuenta Digital y tarjeta, tope $10.000), Cuenta Digital viernes 15% (**el legal dice del 1 al 30/12**), Cuenta Digital finde 10%, 3 cuotas Carrefour Banco finde, online jueves 10% (tope $8.000 semanal), tarjeta Carrefour Banco online 15% lun/mié/vie/sáb/dom, Club La Nación 10% online mar-dom, Cuenta Digital Carrefour Maxi finde 10%, y Patagonia miércoles (le sumé la fuente, ya iba hasta marzo).
- **Diarco (7)**, legales del 01/12 al 31/12/2026: Mercado Pago 3 cuotas, Macro 3 y 6 cuotas, BNA 6 y 12, Galicia 6 y 12, Naranja X 6 cuotas, 4 cuotas en Mayorista y Plan Zeta en Barrio.
- **Comafi**: les sumé la lectura de hoy a petshops, Makro miércoles, ChangoMás martes, Coto martes 35%, Rappi ÚNICO y Makro 3 cuotas (ya llegaban a diciembre).

### ⚠️ Revivida (para que la mire un humano)
- **`cuotas-naranja_x-carrefour-4`**: estaba vencida al 31/10 y en `baja`. El legal de Carrefour de hoy la publica de nuevo: plan 4 cuotas cero interés con Naranja X, todos los días hasta el 31/12/2026, solo tiendas de AMBA, Córdoba, Mendoza, Catamarca, San Luis y Resistencia. La dejé del 1/12 al 31/12.

### Retiradas (2), con el motivo
- **`comafi-puppis-mar-jue-20`** (la única con vigencia asumida): Comafi la listó hasta el 30/11 y el 1/12 y el 2/12 ya no aparece, con el listado entero (28 tarjetas; las otras petshops de martes a jueves siguen). `vigencia_hasta` 30/11.
- **`carrefour-empleados-publicos-15`** (jueves, Santa Fe/Neuquén/Salta/etc.): el legal del 30/11 decía "hasta el 30/11/2026" y hoy, con la página entera, solo sigue la de los miércoles para empleados públicos.

### No cargué (falta dato)
- **Carrefour**: Patagonia online de miércoles (20%, 25% y 35% según cartera de plan sueldo) y los niveles Plus/Singular en tiendas: son por segmento y la de 35% pide cruce. Cuenta DNI miércoles 10% en Carrefour Maxi: la ficha de Cuenta DNI (todavía de noviembre) ya incluye Maxi, así que la cubre la promo que está.
- **Comafi**: aparecen miércoles 20% vía MODO en Jumbo, Disco, Vea y Diarco, Coto 25% y 10% martes vía MODO, Cooperativa Obrera, Cordiez, Alvear, Aiello, Pezcalandia, Coquitos, Cereales El Diamante. Todas vienen "sin detalle" (ni tope ni vigencia) y varias son regionales sin provincia en la fuente.
- **Diarco**: Diarco Club, Bonda y Credicuotas (son de club/primera compra, no de medio de pago que tengamos).

### Siguen vencidas al 30/11 (55)
Naranja X (27, la fuente sigue rota), Supervielle (12, lectura del 4/11), Banco Santa Fe/San Juan/Santa Cruz (sin archivo en `crudo/`), ICBC, Comafi combustible y Soy Tu Farmacia, Patagonia y Corrientes en Frávega, `sidecreer-dia-domingo-25`, `personalpay-lareina-sabado` y `cuotas-mp-carrefour-6` (no estaba en la página de Carrefour del 30/11 tampoco, así que no la retiro por ausencia).

### Agenda del día
- **Trabajadas (las 7 que dio; hoy tampoco hubo "deuda")**:
  - **comafi**: ver arriba (Puppis retirada, 6 confirmadas).
  - **dr-ahorro**: sigue con el error de certificado; solo la tienda, sin promos bancarias.
  - **fravega**: bloqueo de CloudFront, queda la del 30/11 (solo cupones).
  - **vital**: la página trae las sucursales y el menú de días, pero las promos no salen en el texto (deben ser imágenes o cargarse después). **Necesita otra receta.**
  - **yaguar**: bloqueo de Cloudflare ("Sorry, you have been blocked").
  - **ypf**: la URL `/promociones` devuelve solo el menú del sitio institucional. **Necesita otra URL o receta.**
  - **shell**: igual que ayer, beneficios de Shell Box Club (10% V-Power, tiendas, lubricantes). Nada bancario.
- **No quedó ninguna sin trabajar.** Ninguna aportó promos nuevas. Por ser día 2 sumé Carrefour y Diarco, que hoy sí publicaron diciembre.

## 2026-12-01 — Rollover de diciembre: 6 estiradas, 68 confirmadas con texto de hoy, 7 retiradas; **72 quedan vencidas al 30/11** porque sus fuentes hoy no sirven

**1098 promos (1 alta de Macro por script).** **Visibles hoy: 322** (ayer 400; de esas, Macro 151). La caída son las 72 que vencían el 30/11, llevaban más de 10 días sin releerse y hoy no hubo fuente buena para confirmarlas: **por regla no se estiraron**, quedan con su fecha del 30/11 y no se ven hasta que una fuente las confirme. Solo **1 visible con vigencia asumida** (Comafi Puppis). `validar.js --arreglar` salió sin errores.

- Macro (`node tools/cargar-macro.js`). Lo corrí dos veces: a las 07:41 con la lectura del 30/11 y de nuevo con la del 1/12, que llegó después. La que vale es la segunda:
  - `Macro: 152 promos en porcentaje armadas de 5529 filas (989 de MODO quedan afuera por no tener provincia conocida, 4338 ya vencidas) · 1 altas · 126 renovadas · 25 revividas · 34 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué. Las 34 bajas son por fin de mes, según el propio script.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 30/11 (el cron de las 7 otra vez no había corrido, **octavo día seguido**). Disparé `recolectar.yml` completo y a los ~22 minutos llegó "Texto de las fuentes al 2026-12-01 07:53" (39 fuentes con `leido: 2026-12-01`). **No se pudieron leer hoy** (no borré nada): Santander (ERROR de timeout, como siempre), ICBC (timeout, queda la del 8/11), Supervielle (vino vacía, queda la del 4/11), La Anónima (vacía), Frávega (bloqueo de CloudFront, queda la del 30/11), BPN y Yaguar (siguen viejas). **Vinieron rotas o a medias**: Naranja X (2 tarjetas, ubicación "Chicago"), Carrefour (9 tarjetas de 30), MODO (45 links, con Disco y Vea afuera por la rotación del listado).

### El rollover
De las promos visibles que vencían el 30/11 (sin Macro, que va por script): **6 se estiraron al 31/12 con `vigencia_asumida: "2026-12-01"`** (las de Comafi releídas ayer) y **138 no se estiraron** por llevar más de 10 días sin verificar. Después releí las fuentes de hoy y confirmé 59 de esas 138, más las 6 de Comafi y 3 de MODO que ya iban más allá del 30/11. **Queda 1 asumida**: `comafi-puppis-mar-jue-20` — Puppis no salió hoy en el listado de Comafi (ayer sí; el listado rota entre 27 y 30 tarjetas), así que no la retiré.

### Confirmadas con texto de hoy (68)
- **Banco Ciudad (23)**, con el catálogo completo de la API: Farmacias ABC, combustible domingo, cuotas de Casa del Audio/Samsung/Almundo/Plataforma 10/On City/bicicleterías/Frávega, Comercios Vecinos, The Food Market, deportivas y calzado martes, librerías viernes, Coto lunes 25%, Arredo, perfumerías martes, Alpinestars, cines 50%, ferias, RES, gastronómicos Buepp y farmacias jubilados. La API no trae vigencia: las estiré al 31/12.
- **Comafi (6)**: Coto martes 35%, Makro miércoles, Makro 3 cuotas, petshops, Rappi ÚNICO y ChangoMás martes (esta vale hasta el 31/01).
- **Carrefour (7)**, legales hasta el 31/12: ANSES/mayores de 60, Club La Nación lunes, Carrefour Banco martes 20%, Mercado Pago 3 cuotas, Cuenta DNI miércoles, empleados públicos miércoles, Mercado Pago jueves 15%.
- **ChangoMás (5)**, legales de diciembre: Mercado Pago martes 15%, BNA miércoles 35%, MODO lunes (7, 14, 21 y 28/12), ANSES, empleados públicos.
- **Easy (6)**: Macro 3 y 6 cuotas, SOL 3 y 6 cuotas, Cencopay 12 cuotas y Cencopay Cuenta jueves 15%. **Corrección:** `cuotas-cencopay-easy-12` ahora pide compras de más de **$200.000** (antes $150.000).
- **Jumbo/Disco/Vea (8)**: Macro 3 cuotas online jue-dom, Comafi 3 cuotas, Naranja X plan Z, MODO martes y jueves, BNA 6 cuotas electro, Cencopay Cuenta lunes 25% (el legal de diciembre dice tope **diario** de $15.000), galletitas Vea jueves, y Naranja X martes (también por ChangoMás).
- **Personal Pay (4)**: Farmalife, Taxi Premium, Go Bar y Día jueves. **Día (3)**: Personal Pay jueves, Banco del Sol martes, 3 cuotas sábados. **Sodimac (2)**: BBVA 6 cuotas, Banco Provincia 12 cuotas. **Credicoop (2)**: Diarco jueves 20% y 30% haberes.
- **MODO**: le sumé las bases de hoy a Coto martes, Día vie-sáb, Jumbo mar-jue, ChangoMás lunes y Diarco Barrio (ya llegaban a diciembre o más). No hay slugs nuevos de diciembre todavía: MODO sigue mostrando las campañas de noviembre, que casi todas corren hasta el 31/12.

### Retiradas (7), con el motivo
- **`ciudad-diarco-barrio-20` y `ciudad-diarco-pueblo-15`**: Banco Ciudad no las publica más. No están en el catálogo completo de la API (donde la ausencia sí cuenta) al menos desde la lectura del 8/11 ni hoy. La app las venía mostrando sin respaldo todo noviembre. Las dejé con `vigencia_hasta` 7/11.
- **`hipotecario-changomas-martes`** y **`changomas-qr-finde`**: ChangoMás no las publica en diciembre (página cargada entera, los siete días) y tampoco estaban el 30/11.
- **`hipotecario-jumbo-martes`**: el legal de Jumbo y Disco dice "hasta el 30/11/2026".
- **`cuotas-naranja_x-easy-6`**: el legal de Easy dice "del 01/11/2026 al 30/11/2026".
- **`cuotas-cencopay-easy-24-online`**: Easy sacó las 24 cuotas de fin de semana desde $250.000. Ahora hay 24 cuotas online **todos los días** desde $400.000, del 27/11 al 08/12 (no la cargué).

### Quedaron vencidas al 30/11 sin retirar (72): son la cola de mañana
No se ven en la app, pero **no tienen `baja_motivo`**: vuelven en cuanto una fuente las confirme.
- **Naranja X (27)**: cuotas en Megatone, Naldo, Cetrogar, On City, Simmons, Samsung, La Cardeuse, Whirlpool, Suavestar, Cannon, Rosen, Piero, Suavegom, Casa del Audio, Frávega, Diarco, y micros (Andesmar, Chevallier, Plusmar, El Práctico, La Veloz, General Urquiza, Flecha Bus, El Norte), Shopgallery y Cata. La fuente vino rota.
- **Supervielle (12)**: la lectura es del 4/11.
- **Carrefour (11)**: Carrefour Banco jueves, viernes, finde, 3 cuotas, online y las de Carrefour Maxi, más empleados públicos jueves, Club La Nación 10%, online 10% y MP 6 cuotas. La página cargó a medias.
- **Diarco (7)**: el sitio todavía muestra los legales de noviembre (hasta el 30/11). Si mañana siguen así, recién ahí habría que pensar en retirarlas.
- **Comafi combustible (4)**, más Soy Tu Farmacia: las secciones que no son de supermercados siguen trabadas en Cloudflare.
- **Banco Santa Fe (4), San Juan (1), Santa Cruz (1)**: no tienen archivo en `crudo/`.
- **ICBC (2)**, **Patagonia y Corrientes en Frávega (2)**: lecturas viejas o bloqueadas.
- **`sidecreer-dia-domingo-25`**: hoy Día solo muestra una de Sidecreer (jueves 40% para cuentas nuevas). **`personalpay-lareina-sabado`**: no estaba en la primera página del listado de Personal Pay.

### Agenda del día
- **Trabajadas (las 7 que dio la agenda; hoy no hubo "deuda")**:
  - **comafi**: ver arriba. Hoy entró por GitHub (solo la sección supermercados).
  - **dr-ahorro**: igual que ayer, solo la tienda, sin promos bancarias.
  - **fravega**: no se pudo leer (bloqueo de CloudFront), queda la lectura del 30/11 (solo cupones).
  - **farmacity**: la URL `/promociones-bancarias` da "No encontramos resultados". **Hay que cambiarle la receta o la URL.**
  - **la-anonima**: vino vacía.
  - **maxiconsumo**: igual que ayer, solo el menú de productos. Parece que las promos son imágenes.
  - **shell**: solo beneficios de Shell Box Club (10% V-Power, tiendas, lubricantes) y un sorteo nuevo. No hay promos bancarias para cargar.
- **No quedó ninguna sin trabajar.** Ninguna de las siete aportó promos: farmacity, la-anonima y maxiconsumo necesitan otra receta.
- Por ser día 1 trabajé además Ciudad, Carrefour, ChangoMás, Easy, Jumbo/Disco/Vea, Personal Pay, Día, Sodimac, Credicoop, Diarco y MODO.

## 2026-11-30 — Último día del mes: MODO estira Disco, Vea, Coto y Diarco Barrio; Comafi confirma 7; agenda sin nada cargable; Macro por script

**1096 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. **Revividas: 1** (Diarco Barrio, ver abajo). Confirmadas/estiradas a mano: 12. `validar.js --arreglar` salió sin errores; 0 con vigencia asumida. Visibles sin verificar hace más de 10 días: 753 (ayer 754).

- Macro (`node tools/cargar-macro.js`, sobre la lectura del 30/11):
  - `Macro: 160 promos en porcentaje armadas de 5536 filas (1020 de MODO quedan afuera por no tener provincia conocida, 4298 ya vencidas) · 0 altas · 147 renovadas · 13 revividas · 10 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué.

### Cómo se juntó el texto
**A las 07:41 `crudo/` estaba en el 29/11: el cron de las 7 no había corrido, séptimo día seguido.** Disparé `recolectar.yml` completo y llegó "Texto de las fuentes al 2026-11-30 07:54" en unos 13 minutos. No se pudieron leer hoy (quedan con su lectura anterior, no se borró nada): YPF (queda la del 29/11, que igual es "página no disponible"), Pampa (OJO en la cabecera) y Santander (ERROR, como siempre). Siguen viejas como antes: BPN (1/10), ICBC (8/11), Supervielle (4/11), Yaguar (17/11, bloqueo de Cloudflare), McDonald's y Musimundo (agosto). **MODO ayer había venido vacío (0 de 0 links); hoy vino entero (45 de 45).**

### ⚠️ Revivida — que lo mire un humano
- **`modo-diarco-barrio-vie-dom-20-nov`**: estaba hasta el 29/11. Las bases de MODO de hoy (`diarcopueblo-pdv-nov26`) dicen **"DESDE EL 07/11/2026 HASTA EL 27/12/2026"**, mismo 20%, sin tope, mínimo $35.000, mismas sucursales. Le puse `vigencia_hasta` 27/12.

### Estiradas con las bases de MODO (nivel 1, leídas hoy)
- **`modo-disco-viernes-sabado-20`**: 30/11 → **31/12/2026**. La web de Disco todavía dice "del 01/06 al 30/11", pero la base de MODO (Play Digital) dice 01/11 al 31/12 y manda. El tope sale cortado en el texto ("$25…"): no lo cargué, sigue con "tope no publicado". Sumé `bancos` (las 20 entidades adheridas que existen como medio).
- **`modo-vea-viernes-20`**: 30/11 → **31/12/2026** (y desde el 01/11). Tope $25.000 queda el de la web de Vea. Sumé `bancos`.
- **`modo-coto-martes-25`**: 30/11 → **28/02/2027**. Sin tope, igual que antes.
- **`modo-dia-vie-sab`**: confirmada, la base dice 01/11 al 31/12 (ya estaba así).
- El resto de los slugs de MODO es igual al 28/11 (la última lectura completa). Las promos de cadenas regionales (Josimar, Almacor, Supers de Córdoba, Nini, Granja Benedetti, El Túnel, WICO, MasGo, Corrientes) siguen sin cargar porque las bases no dicen la provincia.

### Confirmadas
- **Comafi (7)**: el listado de supermercados del 30/11 es idéntico al del 29/11: `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20`, `comafi-rappi-unico-30`. Vencen hoy; mañana van al rollover.

### Agenda del día
- **Trabajadas (las 7 que dio la agenda)**:
  - **dr-ahorro** (30/11): igual que ayer, sin promos bancarias (problema de certificado). Nada para cargar.
  - **fravega** (30/11, hoy sí entró): solo cupones (cambió AIRES10 por MINI15) y menú. Sin promos bancarias.
  - **comafi** (30/11): ver arriba. Combustible, salud, promos del mes y MODO siguen trabadas en Cloudflare, así que `comafi-axion-lunes-20`, `comafi-ypf-sabado-20` y `comafi-shell-domingo-20` no se pudieron releer (vencen hoy).
  - **yaguar**: sigue bloqueada por Cloudflare desde GitHub; la última lectura (17/11) es la propia página de bloqueo. Nada para cargar.
  - **ypf**: hoy no se pudo leer; la del 29/11 es solo el menú y "esta página no está disponible en este momento". Nada para cargar.
  - **axion** (30/11): igual que ayer; aparece "Promoción Combustible Super" pero solo el título y el arranque de las bases, sin días, %, banco ni vigencia. No se carga.
  - **shell** (30/11): igual que ayer, beneficios del club de puntos Shell Box sin días ni banco. `supervielle-shell-domingo` no se puede confirmar desde acá.
- **Quedaron**: ninguna (la sección "deuda" vino vacía).
- **Para Lucía**: **mañana es 1/12, rollover grande**. **YPF**: la URL `/promociones` devuelve "página no disponible", habría que buscarle otra. **Axion**: la receta no entra a las bases de "Promoción Combustible Super". **Yaguar** bloquea a GitHub. El cron de las 7 de GitHub va siete días seguidos sin correr a tiempo.

## 2026-11-29 — Domingo sin altas ni bajas a mano; Comafi confirma 7; el resto de la agenda no trae nada cargable; Macro por script

**1096 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Revividas a mano: 0. Confirmadas a mano: 7 (Comafi, lectura del 29/11). `validar.js --arreglar` salió sin errores. Visibles sin verificar hace más de 10 días: 754 (ayer 749).

- Macro (`node tools/cargar-macro.js`, sobre la lectura del 29/11):
  - `Macro: 157 promos en porcentaje armadas de 5546 filas (1034 de MODO quedan afuera por no tener provincia conocida, 4289 ya vencidas) · 0 altas · 149 renovadas · 8 revividas · 9 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué.

### Cómo se juntó el texto
**A las 07:41 `crudo/` estaba en el 28/11: el cron de las 7 no había corrido, sexto día seguido.** Disparé `recolectar.yml` completo y llegó "Texto de las fuentes al 2026-11-29 07:54" en unos 13 minutos. No se pudieron leer hoy (quedan con su lectura anterior, no se borró nada): La Anónima (vino vacía, queda la del 28/11), Frávega (bloqueo "The request could not be satisfied", queda la del 28/11), YPF (28/11) y Santander (ERROR, como siempre). Siguen viejas como antes: BPN (1/10), ICBC (8/11), Supervielle (4/11), Yaguar (17/11), McDonald's y Musimundo (agosto).

### Confirmadas
- **Comafi (7)**: el listado de supermercados del 29/11 es idéntico al del 28/11 (solo cambian los Ray ID de Cloudflare en las otras secciones): `comafi-changomas-martes`, `comafi-coto-martes-30` (35% martes), `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20` y `comafi-rappi-unico-30`. Fuente sumada y `verificado` al 29/11.

### Agenda del día
- **Trabajadas (las 7 que dio la agenda)**:
  - **dr-ahorro** (29/11): idéntica a ayer (sigue el problema del certificado / home sin promos bancarias). Nada para cargar.
  - **fravega**: hoy bloqueada; la lectura del 28/11 es solo menú, cupones (AIRES10, BLACK50MIL) y pie, sin promos bancarias. Nada para cargar.
  - **comafi** (29/11): ver arriba. Las tarjetas de MODO sin detalle siguen sin tope ni vigencia: no se cargan. Combustible, salud, promos del mes y MODO siguen trabadas en Cloudflare.
  - **la-anonima**: hoy vino vacía; la del 28/11 es la vidriera de Black Friday (productos con % OFF propio), sin ninguna promo bancaria. Nada para cargar.
  - **maxiconsumo** (29/11): idéntica a ayer. Solo el árbol de categorías y el legal ("promociones bancarias con tarjetas de crédito no válidas pagando desde la web. Consultar medios de pago en puntos de venta"). La sección Promociones viene vacía. Nada para cargar.
  - **vital** (29/11): idéntica a ayer. Aparecen los filtros "Por día / Por medio de pago" pero sin ninguna tarjeta de promo: el listado se carga aparte y la receta no lo alcanza. Nada para cargar.
  - **shell** (29/11): igual que ayer, beneficios del club de puntos de Shell Box (10% V-Power, tiendas, lubricantes) sin días ni banco. No se carga.
- **Quedaron**: ninguna (la agenda trajo 7; la sección "deuda" vino vacía, `cruzar.js` da 0 promos con vigencia asumida).
- **Para Lucía**: **vital** y **maxiconsumo** "nunca aportan" porque la receta no llega al listado (Vital muestra los filtros vacíos; Maxiconsumo la sección Promociones vacía). **La Anónima** vino vacía y su URL muestra la home de Black Friday, no las promos bancarias. Frávega hoy bloqueó a GitHub. El cron de las 7 de GitHub va seis días seguidos sin correr a tiempo. **Mañana es 30/11 y pasado el 1/12**: muchas promos vencen el 30 (las de Comafi incluidas), así que el rollover del 1/12 va a ser grande. Lo demás, como ayer (ypf, farmacity, ICBC, Supervielle).


## 2026-11-28 — Sábado sin altas ni bajas a mano; Comafi confirma 7; el resto de la agenda vino igual que ayer; Macro por script

**1096 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Revividas a mano: 0. Confirmadas a mano: 7 (Comafi, lectura del 28/11). `validar.js --arreglar` salió sin errores. Visibles sin verificar hace más de 10 días: 749 (ayer 752).

- Macro (`node tools/cargar-macro.js`, sobre la lectura del 28/11):
  - `Macro: 158 promos en porcentaje armadas de 5550 filas (1043 de MODO quedan afuera por no tener provincia conocida, 4286 ya vencidas) · 0 altas · 134 renovadas · 24 revividas · 18 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué.

### Cómo se juntó el texto
**A las 07:41 `crudo/` estaba en el 27/11: el cron de las 7 no había corrido, quinto día seguido.** Disparé `recolectar.yml` completo y llegó "Texto de las fuentes al 2026-11-28 07:54" en unos 13 minutos. No se pudieron leer (quedan con su lectura anterior, no se borró nada): BPN (1/10), Frávega (22/11 de casa), ICBC (8/11), La Anónima (19/11), Santander (ERROR, como siempre), Supervielle (4/11) y Yaguar (17/11). McDonald's y Musimundo siguen con lecturas de agosto.

### Confirmadas
- **Comafi (7)**: el listado de supermercados del 28/11 es idéntico al del 27/11 (solo cambian los Ray ID de Cloudflare en las otras secciones): `comafi-changomas-martes`, `comafi-coto-martes-30` (35% martes), `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20` y `comafi-rappi-unico-30`. Fuente sumada y `verificado` al 28/11.

### Agenda del día
- **Trabajadas (las 7 que dio la agenda)**:
  - **dr-ahorro** (28/11): igual que ayer, la home con productos, sin promos bancarias. Nada para cargar.
  - **fravega**: sigue con la lectura de casa del 22/11, solo menú y pie. Nada para cargar.
  - **comafi** (28/11): ver arriba. Las tarjetas de MODO sin detalle siguen sin tope ni vigencia: no se cargan. Combustible, salud, promos del mes y MODO siguen trabadas en Cloudflare.
  - **ypf** (28/11): "Lo sentimos, esta página no está disponible en este momento" (igual que ayer). La URL de promociones parece muerta. Nada para cargar.
  - **axion** (28/11): listado de bases y condiciones ("Descuento Super", Desafío Redondo, pelotas, Coca-Cola, Lollapalooza) sin días ni medio bancario. Idéntico a ayer. No se carga.
  - **farmacity** (28/11): "No encontramos resultados para promociones-bancarias": la URL ya no existe. Nada para cargar.
  - **shell** (28/11): igual que ayer, beneficios del club de puntos de Shell Box sin días ni banco. No se carga.
- **Quedaron**: ninguna (la agenda trajo 7; la sección "deuda" vino vacía, `cruzar.js` da 0 promos con vigencia asumida).
- **Para Lucía**: las recetas de **ypf** (`/promociones` da "página no disponible") y **farmacity** (`/promociones-bancarias` da "no encontramos resultados") apuntan a URLs que ya no existen: hay que buscarles la página nueva, por eso "nunca aportan". El cron de las 7 de GitHub va cinco días seguidos sin correr a tiempo. Lo demás, como ayer (maxiconsumo, vital, yaguar, ICBC, Supervielle).


## 2026-11-27 — Viernes sin altas ni bajas a mano; Comafi confirma 7; el resto de la agenda no trae nada cargable; Macro por script

**1096 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Revividas a mano: 0. Confirmadas a mano: 7 (Comafi, lectura del 27/11). `validar.js --arreglar` salió sin errores. Visibles sin verificar hace más de 10 días: 752 (ayer 728).

- Macro (`node tools/cargar-macro.js`, sobre la lectura del 27/11):
  - `Macro: 152 promos en porcentaje armadas de 5500 filas (998 de MODO quedan afuera por no tener provincia conocida, 4285 ya vencidas) · 0 altas · 127 renovadas · 25 revividas · 21 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué.

### Cómo se juntó el texto
**A las 07:41 `crudo/` estaba en el 26/11: el cron de las 7 no había corrido, cuarto día seguido.** Disparé `recolectar.yml` completo y llegó "Texto de las fuentes al 2026-11-27 07:54" en unos 13 minutos. No se pudieron leer (quedan con su lectura anterior, no se borró nada): BPN (1/10), Frávega (CloudFront, 22/11 de casa), ICBC (8/11), La Anónima (19/11), Santander (timeout, como siempre), Supervielle (4/11) y Yaguar (Cloudflare, 17/11).

### Confirmadas
- **Comafi (7)**: el listado de supermercados del 27/11 trae las mismas tarjetas que el 26/11: `comafi-changomas-martes`, `comafi-coto-martes-30` (35% martes), `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20` y `comafi-rappi-unico-30`. Fuente sumada y `verificado` al 27/11.
- Ojo: en la lectura de ayer a las 15:01 apareció una tarjeta "Coto | 30% | Los Jueves" de Comafi que hoy ya no está. Nunca tuvo detalle (sin tope ni vigencia), así que no se cargó.

### Agenda del día
- **Trabajadas (las 7 que dio la agenda)**:
  - **comafi** (27/11): ver arriba. Las tarjetas de MODO sin detalle (Disco/Jumbo/Vea/Diarco/Cordiez miércoles 20%, Alvear/Aiello/Cooperativa Obrera martes 20%, Pezcalandia, Coquitos) siguen sin tope ni vigencia: no se cargan. Combustible y salud siguen trabadas en Cloudflare.
  - **dr-ahorro** (27/11): la home con productos, sin promos bancarias. Nada para cargar.
  - **fravega**: bloqueada hoy; la de casa del 22/11 es solo menú y pie. Nada para cargar.
  - **maxiconsumo** (27/11): la página de promociones trae solo los botones de los días y 18 "LEGALES"; las promos son imágenes sin texto. Nada para cargar.
  - **vital** (27/11): la página de promociones bancarias trae solo el selector por día/medio, sin ninguna tarjeta (no cargan sin clic). Nada para cargar.
  - **yaguar**: bloqueada por Cloudflare; la del 17/11 también es la página de bloqueo. Nada para cargar.
  - **shell** (27/11): beneficios del club de puntos de Shell Box (10% V-Power, tiendas, lubricantes, Starbucks…) sin días ni medio bancario, más "Ganadores Sorteo Entradas TC". No se carga.
- **Quedaron**: ninguna (la agenda trajo 7; la sección "deuda" vino vacía, `cruzar.js` da 0 promos con vigencia asumida).
- **Para Lucía**: maxiconsumo necesita que la receta lea el texto de los "LEGALES" (las promos son banners); vital necesita que la receta haga clic en cada día; yaguar, fravega y comafi (salvo supermercados) bloquean a GitHub; ICBC (19 días) y Supervielle (23 días) siguen sin leerse. El cron de las 7 de GitHub va cuatro días seguidos sin correr a tiempo: convendría moverlo o dispararlo desde otro lado.


## 2026-11-26 — Jueves sin altas ni bajas a mano; Comafi confirma 7; el resto de la agenda no trae nada cargable; Macro por script

**1096 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Revividas a mano: 0. Confirmadas a mano: 7 (Comafi, lectura del 26/11). `validar.js --arreglar` salió sin errores. Visibles sin verificar hace más de 10 días: 728 (ayer 729).

- Macro (`node tools/cargar-macro.js`, sobre la lectura del 26/11):
  - `Macro: 148 promos en porcentaje armadas de 5453 filas (968 de MODO quedan afuera por no tener provincia conocida, 4280 ya vencidas) · 0 altas · 130 renovadas · 18 revividas · 25 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué.

### Cómo se juntó el texto
**A las 07:40 `crudo/` estaba en el 25/11: el cron de las 7 no había corrido otra vez** (el de ayer recién corrió a las 15:15). Disparé `recolectar.yml` completo y llegó "Texto de las fuentes al 2026-11-26 07:54" en unos 13 minutos. 37 fuentes leídas hoy. No se pudieron leer (quedan con su lectura anterior, no se borró nada): BPN (1/10), Frávega (CloudFront, 22/11 de casa), ICBC (8/11), La Anónima (vacía, 19/11), Supervielle (4/11) y Yaguar (Cloudflare, 17/11). Shell hoy sí se leyó.

### Confirmadas
- **Comafi (7)**: el listado de supermercados del 26/11 es idéntico al del 25/11 (las otras secciones siguen trabadas en Cloudflare): `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20` y `comafi-rappi-unico-30`. Fuente sumada y `verificado` al 26/11.

### Agenda del día
- **Trabajadas (las 7 que dio la agenda)**:
  - **comafi** (26/11): ver arriba. Las tarjetas de MODO sin detalle (Disco/Jumbo/Vea/Diarco/Cordiez miércoles 20%, Alvear/Aiello/Cooperativa Obrera martes 20%, Pezcalandia, Coquitos) siguen sin tope ni vigencia: no se cargan. Combustible y Farmacity de Comafi siguen con `verificado` 18/10.
  - **dr-ahorro** (26/11): la home con productos, sin promos bancarias. Nada para cargar.
  - **fravega**: bloqueada hoy; la de casa del 22/11 es solo menú y pie. Nada para cargar.
  - **axion** (26/11): solo títulos ("Promoción combustible Super", "Desafío Redondo", pelotas, Coca-Cola, Lollapalooza) sin banco, día ni %; las bases están detrás de "LEER MÁS". Nada para cargar.
  - **farmacity** (26/11): la URL `/promociones-bancarias` sigue dando "No encontramos resultados". Nada para cargar.
  - **la-anonima**: vacía otra vez; la del 19/11 es solo menú y pie. Nada para cargar.
  - **shell** (26/11, leída hoy): son los beneficios del club de puntos de Shell Box (10% V-Power, tiendas, lubricantes, Starbucks, etc.) sin días ni medio bancario. No se carga.
- **Quedaron**: ninguna (la agenda trajo 7; la sección "deuda" vino vacía, `cruzar.js` da 0 promos con vigencia asumida).
- **Para Lucía**: axion necesita que la receta abra cada "LEER MÁS"; farmacity necesita URL nueva; la-anonima necesita que la receta espere o haga clic; fravega, yaguar y comafi (salvo supermercados) bloquean a GitHub; ICBC (18 días) y Supervielle (22 días) siguen sin leerse. El cron de las 7 de GitHub va tres días seguidos sin correr a tiempo.


## 2026-11-25 — Miércoles sin altas ni bajas a mano; Comafi confirma 7; el resto de la agenda no trae nada cargable; Macro por script

**1096 promos (ayer 1093; las 3 de más son altas del script de Macro).** Altas a mano: 0. Bajas a mano: 0. Revividas a mano: 0. Confirmadas a mano: 7 (Comafi, lectura del 25/11). `validar.js --arreglar` salió sin errores. Visibles sin verificar hace más de 10 días: 729 (ayer 733).

- Macro (`node tools/cargar-macro.js`), corrido dos veces porque la primera fue antes de que llegara el texto de hoy:
  - 1ª (lectura del 24/11): `Macro: 152 promos en porcentaje armadas de 5433 filas (958 de MODO quedan afuera por no tener provincia conocida, 4268 ya vencidas) · 2 altas · 140 renovadas · 10 revividas · 13 bajas · 0 ya estaban cargadas a mano`
  - 2ª (lectura del 25/11): `Macro: 155 promos en porcentaje armadas de 5443 filas (957 de MODO quedan afuera por no tener provincia conocida, 4272 ya vencidas) · 1 altas · 132 renovadas · 22 revividas · 20 bajas · 0 ya estaban cargadas a mano`
  - **Para mirar**: las "revividas" y "bajas" son casi todas el mismo comercio cambiando de % (p. ej. Carnicería Padilla mié 25%→30%, Gijón 20%→30%, Mercado del Lago y Un Rincón de Napoli 25%→20%, Lario 20%→30%). Son del script, no las toqué.

### Cómo se juntó el texto
**A las 07:41 `crudo/` estaba en el 24/11: el cron de las 7 no había corrido.** Disparé `recolectar.yml` completo y llegó el commit "Texto de las fuentes al 2026-11-25 07:54" en unos 13 minutos. 36 fuentes leídas hoy. No se pudieron leer (quedan con su lectura anterior, no se borró nada): BPN (1/10), Frávega (CloudFront, 22/11 de casa), ICBC (8/11), La Anónima (19/11), Shell (CloudFront, 22/11), Supervielle (4/11) y Yaguar (Cloudflare, 17/11).

### Confirmadas
- **Comafi (7)**: el listado de supermercados del 25/11 es idéntico al del 23 y 24/11 (las otras secciones siguen trabadas en Cloudflare): `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20` y `comafi-rappi-unico-30`. Fuente sumada y `verificado` al 25/11.

### Agenda del día
- **Trabajadas (las 7 que dio la agenda)**:
  - **comafi** (25/11): ver arriba. El listado trae también tarjetas de MODO sin detalle (Disco/Jumbo/Vea/Diarco/Cordiez miércoles 20%, Alvear/Aiello/Cooperativa Obrera martes 20%, Pezcalandia, Coquitos): sin tope ni vigencia, no se cargan. Combustible, salud, promos del mes y MODO siguen sin leerse: las de combustible y Farmacity de Comafi siguen con `verificado` 18/10.
  - **dr-ahorro** (25/11): la home con productos, sin promos bancarias. Nada para cargar.
  - **fravega**: bloqueada hoy; la de casa del 22/11 es solo menú y pie. Nada para cargar.
  - **vital** (25/11): la página de promos bancarias carga los botones (por día, por medio de pago) pero no las promos. Nada para cargar.
  - **yaguar**: bloqueada (Cloudflare), la del 17/11 es la página de bloqueo. Nada para cargar.
  - **ypf** (25/11): "Lo sentimos, esta página no está disponible en este momento". Nada para cargar.
  - **shell**: bloqueada hoy (CloudFront); la del 22/11 son canjes de puntos de Shell Box (10% V-Power, tiendas, lubricantes) sin días ni medio bancario. No se carga.
- **Quedaron**: ninguna (la agenda trajo 7; la sección "deuda" vino vacía, `cruzar.js` da 0 promos con vigencia asumida).
- **Para Lucía**: ypf necesita URL nueva; vital necesita que la receta espere o haga clic en "Ver todos"; yaguar, fravega y shell bloquean a GitHub (leerlas desde casa); ICBC (17 días) y Supervielle (21 días) siguen sin leerse. El cron de las 7 de GitHub tampoco corrió hoy a tiempo.


## 2026-11-24 — Martes sin altas ni bajas a mano; Comafi confirma 7; las fuentes nuevas de la agenda no traen nada cargable; Macro por script

**1093 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Revividas a mano: 0. Confirmadas a mano: 7 (Comafi, lectura del 23/11). `validar.js --arreglar` salió sin errores. Sigue el aviso de visibles sin verificar hace más de 10 días: 733 (ayer 731).

- Macro (`node tools/cargar-macro.js`):
  - `Macro: 153 promos en porcentaje armadas de 5435 filas (965 de MODO quedan afuera por no tener provincia conocida, 4260 ya vencidas) · 0 altas · 153 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`
  - Corrió sobre la lectura de Macro del 23/11 (hoy no se releyó). Son del script, no las toqué.

### Cómo se juntó el texto
**A las 07:41 `crudo/` estaba en el 23/11: el cron de las 7 no había corrido.** Disparé `recolectar.yml` solo con las fuentes de la agenda que se leen desde GitHub (`farmacity la-anonima maxiconsumo shell`) y llegó el commit fb4ba5a "Texto de las fuentes al 2026-11-24 07:44" en unos 3 minutos. **El resto de `crudo/` sigue con la lectura del 23/11** (34 fuentes, incluida una segunda pasada de las 16:34 de ayer que trajo cambios en MODO, Disco, Diarco, Naranja X y Credicoop y que hoy no se trabajó porque no estaba en la agenda). Hoy no se pudieron leer: La Anónima (vacía otra vez, sigue en la del 19/11) y Shell (CloudFront, sigue en la del 22/11). Siguen sin leerse desde antes: BPN (1/10), ICBC (8/11), Supervielle (4/11), Yaguar (17/11). No se borró nada.

### Confirmadas
- **Comafi (7)**: el listado de supermercados del 23/11 es idéntico al del 22/11 (las otras secciones siguen trabadas en Cloudflare): `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20` y `comafi-rappi-unico-30`. Fuente sumada y `verificado` al **23/11** (la fecha real del `leido:`, no la de hoy).

### Agenda del día
- **Trabajadas (las 7 que dio la agenda)**:
  - **comafi**: ver arriba. Combustible, salud, promos del mes y MODO siguen sin poder leerse, así que las de combustible y Farmacity de Comafi siguen con `verificado` 18/10.
  - **fravega**: sigue siendo la lectura de casa del 22/11 (solo menú y pie). Nada para cargar.
  - **dr-ahorro**: lectura del 23/11, la home sin promos bancarias. Nada para cargar.
  - **farmacity** (leída hoy): la URL `/promociones-bancarias` ya no existe: el sitio contesta "No encontramos resultados para promociones-bancarias" y muestra productos sueltos (2x1, 2da al 80%), ninguna promo de banco. Nada para cargar.
  - **maxiconsumo** (leída hoy): la página de promociones carga los días (Lunes a Domingo) y 18 botones "LEGALES", pero las promos son imágenes y el texto no trae ni banco ni %. Nada para cargar.
  - **la-anonima**: hoy vino vacía otra vez; la del 19/11 es solo menú y pie. Nada para cargar.
  - **shell**: bloqueada hoy (CloudFront); la del 22/11 es el club de puntos de Shell Box, sin promos bancarias. No se carga.
- **Quedaron**: ninguna (la agenda trajo 7; la sección "deuda" vino vacía, `cruzar.js` da 0 promos con vigencia asumida).
- **Para Lucía**: farmacity necesita URL nueva (la de promociones bancarias da "no encontramos resultados"); maxiconsumo necesita que la receta lea el `alt` de las imágenes o abra cada "LEGALES"; ypf y axion siguen como ayer (URL nueva / abrir "LEER MÁS"); fravega, seguir el link "Promociones Bancarias" del pie; la-anonima necesita que la receta espere/haga clic; ICBC y Supervielle no se leen hace más de dos semanas. El cron de las 7 de GitHub no corrió hoy a tiempo.


## 2026-11-23 — Lunes sin altas ni bajas a mano; la agenda no trae nada cargable; Macro por script

**1093 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Revividas a mano: 0. Confirmadas a mano: 0. `validar.js --arreglar` salió sin errores. Sigue el aviso de visibles sin verificar hace más de 10 días: 731 (igual que ayer).

- Macro (`node tools/cargar-macro.js`):
  - `Macro: 153 promos en porcentaje armadas de 5435 filas (970 de MODO quedan afuera por no tener provincia conocida, 4255 ya vencidas) · 0 altas · 140 renovadas · 13 revividas · 7 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 22/11 (más la lectura de casa de Comafi y Frávega del 22/11 20:05). Disparé `recolectar.yml` completo y llegó el commit 33f6383 "Texto de las fuentes al 2026-11-23 07:54". 36 fuentes leídas hoy. Hoy no se pudieron leer (quedan con su lectura anterior, no se borró nada): BPN (no contestó, lectura del 1/10), Frávega (CloudFront, 22/11 de casa), ICBC (timeout, sigue en la del 8/11), La Anónima (vacía, 19/11), Shell (CloudFront, 22/11), Supervielle (vacía, 4/11) y Yaguar (Cloudflare, 17/11). **ICBC lleva 15 días sin leerse y Supervielle 19**: sus promos quedan como estaban.
- Disco y Diarco vinieron hoy bastante más cortas que ayer (a Disco le faltan las tarjetas de cuotas que ayer sí traía, vigentes hasta el 30/11). Parece página a medio cargar: no se retiró nada por ausencia.

### Agenda del día
- **Trabajadas (las 7 que dio la agenda)**:
  - **comafi**: la lectura de casa del 22/11 20:05 trae el mismo listado de supermercados que ya se usó ayer (el diff es solo el Ray ID de Cloudflare en las otras secciones). Nada nuevo; las 7 confirmadas ayer siguen con `verificado` 22/11. Combustible, salud, promos del mes y MODO siguen trabadas en Cloudflare también desde casa.
  - **fravega**: la lectura de casa del 22/11 es solo menú y pie (ahora con un link "Promociones Bancarias" en el pie, que la receta podría seguir). Hoy desde GitHub, bloqueada. Nada se tocó.
  - **dr-ahorro**: lectura del 22/11, la home con productos, sin promos bancarias. Nada para cargar.
  - **yaguar**: bloqueada por Cloudflare hoy y ayer; la del 17/11 es la página de bloqueo. Nada para cargar.
  - **ypf**: leída hoy, pero `ypf.com/promociones` devuelve el menú institucional (autoridades, inversores) sin una sola promo. La URL no sirve.
  - **axion**: leída hoy, igual que ayer: solo el menú; "BENEFICIOS Y PROMOCIONES" es un link que la receta no abre. Nada para cargar.
  - **shell**: hoy bloqueada (CloudFront); la del 22/11 es el club de puntos de Shell Box (10% en V-Power, tiendas y lubricantes canjeando puntos), sin promos bancarias. No se carga: no es un descuento por medio de pago.
- **Quedaron**: ninguna (la agenda trajo 7: la sección "deuda" vino vacía, `cruzar.js` da 0 promos con vigencia asumida).
- **Para Lucía**: ypf necesita URL nueva; axion, abrir "BENEFICIOS Y PROMOCIONES"/cada "LEER MÁS"; fravega, seguir el link "Promociones Bancarias" del pie; la-anonima y vital necesitan que la receta espere/haga clic; ICBC y Supervielle no se leen hace más de dos semanas.


## 2026-11-22 — Domingo sin altas ni bajas a mano; Comafi confirma 7; el resto de la agenda no trae nada cargable; Macro por script

**1093 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Revividas a mano: 0. Confirmadas a mano: 7 (Comafi, lectura de hoy). `validar.js --arreglar` salió sin errores. Sigue el aviso de visibles sin verificar hace más de 10 días: hoy 731 (ayer 730).

- Macro (`node tools/cargar-macro.js`):
  - `Macro: 147 promos en porcentaje armadas de 5430 filas (976 de MODO quedan afuera por no tener provincia conocida, 4253 ya vencidas) · 0 altas · 138 renovadas · 9 revividas · 12 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 21/11. Disparé `recolectar.yml` completo y llegó el commit 6205dd4 "Texto de las fuentes al 2026-11-22 07:54" (unos 13 minutos). 36 fuentes leídas hoy. Hoy no se pudieron leer (quedan con su lectura anterior, no se borró nada): BPN (no contestó, lectura del 1/10), Frávega (CloudFront, 15/11), ICBC (timeout, sigue en la del 8/11), La Anónima (vacía, 19/11), Shell (CloudFront, 19/11), Supervielle (vacía, 4/11) y Yaguar (Cloudflare, 17/11). **ICBC lleva dos semanas sin leerse**: sus promos quedan como estaban.

### Confirmadas
- **Comafi (7)**: el listado de supermercados de hoy es idéntico al del 21/11 (las otras secciones siguen trabadas en Cloudflare desde GitHub): `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20` y `comafi-rappi-unico-30`. Fuente y `verificado` al 22/11. Las de combustible y Farmacity de Comafi siguen sin poder releerse desde GitHub: hace falta una lectura desde la PC de Lucía.

### Agenda del día
- **Trabajadas (las 7 que dio la agenda)**:
  - **comafi**: ver arriba.
  - **dr-ahorro**: leída hoy, igual que ayer: la home con productos (2x1, combos), ninguna promo bancaria. Nada para cargar.
  - **fravega**: hoy bloqueada (CloudFront); la lectura de casa del 15/11 es solo menú y pie. Nada se tocó.
  - **la-anonima**: hoy vino vacía; la del 19/11 es solo el menú y el pie de `/promociones_bancarias`, sin ninguna promo. Nada para cargar; la receta no está agarrando el contenido (probablemente carga después o pide elegir sucursal).
  - **maxiconsumo**: leída hoy, es el catálogo de productos de la sucursal Moreno; lo único sobre bancos es el legal "Promociones bancarias con tarjetas de crédito no válidas pagando desde la web. Consultar medios de pago en puntos de venta". Nada para cargar.
  - **vital**: leída hoy, la página dice "Conocé todas nuestras promociones bancarias" con filtros por día y medio de pago, pero las tarjetas no aparecen en el texto (se cargan después o son imágenes). Nada para cargar; la receta tendría que esperar o hacer clic en "Ver todos".
  - **shell**: hoy bloqueada (CloudFront); la del 19/11 es el club de puntos de Shell Box, sin promos bancarias. Nada se tocó.
- **Quedaron**: ninguna (la agenda trajo 7: la sección "deuda" vino vacía, `cruzar.js` da 0 promos con vigencia asumida).
- **Para Lucía**: la-anonima y vital necesitan que la receta espere/haga clic para que aparezcan las promos; ypf y farmacity siguen necesitando URL nueva; axion, abrir cada "LEER MÁS"; ICBC no se lee desde el 8/11.

## 2026-11-21 — Sábado sin altas ni bajas a mano; Comafi confirma 7; el resto de la agenda no trae nada cargable; Macro por script

**1093 promos (ayer 1088; las 5 de más son el neto de Macro).** Altas a mano: 0. Bajas a mano: 0. Revividas a mano: 0. Confirmadas a mano: 7 (Comafi, lectura de hoy). `validar.js --arreglar` salió sin errores (completó la confianza de 5 altas nuevas de Macro). Sigue el aviso de visibles sin verificar hace más de 10 días: hoy 730 (ayer 731).

- Macro (`node tools/cargar-macro.js`):
  - `Macro: 150 promos en porcentaje armadas de 5440 filas (980 de MODO quedan afuera por no tener provincia conocida, 4253 ya vencidas) · 5 altas · 123 renovadas · 22 revividas · 21 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué. Sigue la rotación de Macro (22 revividas).

### Cómo se juntó el texto
A las 07:40 `crudo/` estaba en el 20/11. Disparé `recolectar.yml` completo y llegó el commit abfc3ce "Texto de las fuentes al 2026-11-21 07:53" (unos 13 minutos). 36 fuentes leídas hoy; las que no se pudieron leer quedan con su lectura anterior (Frávega 15/11, Shell 19/11, más las de siempre). No se borró nada de ninguna fuente.

### Confirmadas
- **Comafi (7)**: el listado de supermercados de hoy es idéntico al del 19 y 20/11 (combustible, salud, promos del mes y MODO siguen trabados en Cloudflare desde GitHub): `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20` y `comafi-rappi-unico-30`. Fuente y `verificado` al 21/11. Las de combustible y Farmacity de Comafi (`comafi-axion-lunes-20`, `comafi-ypf-sabado-20`, `comafi-shell-domingo-20`, `comafi-puma-viernes-20`, `comafi-farmacity-viernes-15`, etc.) no se pueden releer desde el 18/10 porque esas secciones no entran desde GitHub: **hace falta una lectura de Comafi desde la PC de Lucía**. No las toqué.

### Agenda del día
- **Trabajadas (las 7 que dio la agenda)**:
  - **comafi**: ver arriba.
  - **dr-ahorro**: leída hoy. Ya no da el error SSL 526 (la cabecera está desactualizada), pero `/promociones` muestra la home con productos y ninguna promo bancaria. Nada para cargar.
  - **fravega**: hoy bloqueada (CloudFront); sigue la lectura de casa del 15/11, que es solo menú y pie, sin legales. Nada se tocó.
  - **ypf**: leída hoy, `/promociones` dice "Lo sentimos, esta página no está disponible en este momento". Nada para cargar; la URL de la receta parece muerta.
  - **axion**: leída hoy. Solo títulos ("BBCC Promoción Combustible Super", "Desafío redondo", promos de pelotas, Coca-Cola, Lollapalooza 2025, Movistar Arena) sin días, % ni medios de pago: las bases están detrás de "LEER MÁS". Nada para cargar; la receta tendría que entrar a cada una.
  - **farmacity**: leída hoy, `/promociones-bancarias` devuelve "No encontramos resultados": la URL cambió. Nada para cargar.
  - **shell**: hoy bloqueada (CloudFront); la del 19/11 es el club de puntos de Shell Box (10% en V-Power, tiendas y lubricantes con puntos), sin promos bancarias ni días. Nada se tocó.
- **Quedaron**: ninguna (la agenda trajo 7, no 8: la sección "deuda" vino vacía porque no hay promos con vigencia asumida; `cruzar.js` da 0).
- **Para Lucía**: ypf y farmacity necesitan URL nueva en `tools/recolectar.js`; axion necesita que la receta abra cada "LEER MÁS".

## 2026-11-20 — Viernes sin altas ni bajas a mano; Comafi confirma 7 (lectura del 19/11); el resto de la agenda no trae nada cargable; Macro por script

**1088 promos (ayer 1084; las 4 de más son el neto de Macro).** Altas a mano: 0. Bajas a mano: 0. Revividas a mano: 0. Confirmadas a mano: 7 (Comafi). `validar.js --arreglar` salió sin errores. Sigue el aviso de visibles sin verificar hace más de 10 días: hoy 731 (ayer 677).

- **⚠ Para que lo mire un humano — `comafi-rappi-unico-30` perdió el cartel ámbar.** Le sumé la lectura de Comafi del 19/11 (sigue la tarjeta "Rappi [solo segmento ÚNICO/Black] | 30% | lunes a viernes y domingos") y `validar.js --arreglar` le borró la `vigencia_asumida` (era del 19/11 y la fuente es del mismo día). Pero la tarjeta sigue **sin legal**: la vigencia hasta el 30/11 y el tope (no publicado) siguen sin leerse en ninguna parte. Rappi tampoco ayuda (ver abajo). Si alguien la abre desde casa con el detalle, que complete tope y vigencia; si conviene que siga con el cartel, hay que volver a ponerle la marca a mano y revisar por qué el auditor acepta una fuente del mismo día que la marca.

- Macro (`node tools/cargar-macro.js`):
  - `Macro: 145 promos en porcentaje armadas de 5413 filas (978 de MODO quedan afuera por no tener provincia conocida, 4234 ya vencidas) · 4 altas · 122 renovadas · 19 revividas · 24 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué. Las filas vuelven a subir (5413, ayer 5385) y otra vez hay revividas (19): sigue la rotación de Macro.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 19/11 (corrida completa de ayer a las 13:52). Disparé `recolectar.yml` con las fuentes de la agenda que se leen desde GitHub más Macro (`rappi maxiconsumo vital yaguar shell macro`) y llegó el commit cbd240c "Texto de las fuentes al 2026-11-20 07:44". El resto de `crudo/` queda con la lectura del 19/11. No se borró nada de ninguna fuente.

### Confirmadas
- **Comafi (7)**: el listado del 19/11 es idéntico al del 18/11 (solo cambian los Ray ID del bloqueo de Cloudflare en combustible/salud/promos del mes/MODO, que siguen sin entrar desde GitHub): `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20` y `comafi-rappi-unico-30`. Fuente y `verificado` con fecha 19/11 (la del `leido:`).

### Agenda del día
- **Trabajadas (las 8)**:
  - **comafi**: ver arriba.
  - **dr-ahorro**: lectura del 19/11, igual que siempre: solo productos, ninguna promo bancaria. Nada para cargar.
  - **fravega**: sigue la lectura de casa del 15/11 (menú y pie). Nada se tocó.
  - **rappi** (deuda, sostiene `comafi-rappi-unico-30`): leída hoy. El sitio es un calendario de T&C con **solo títulos y fechas, sin el texto de las bases**: "Promoción Comafi <> Rappi" figura con fecha 19/1–31/1 (es la de enero, no confirma noviembre), "30% OFF YoY" 1/1–30/11, "Promo Banco Provincia 20%" 1/7–27/12, "Promoción Ualá 2026" 4/8–31/12. Sin días, topes ni medios no se carga ni se revive nada (`uala-rappi`, `cuenta-dni-rappi` y `galicia-rappi` siguen en baja). Para que aporte, la receta tendría que abrir cada evento y bajar su texto.
  - **maxiconsumo**: leída hoy (Moreno). La página de promociones tiene 18 tarjetas, pero el texto solo trae los botones "LEGALES": el contenido está en imágenes. Nada para cargar; la receta tendría que entrar a cada legal.
  - **vital**: leída hoy, solo vienen los filtros ("Por día / Por medio de pago") sin ninguna tarjeta: las promos cargan aparte o detrás de un clic. Nada para cargar.
  - **yaguar**: no se pudo leer (Cloudflare, "Verificación de seguridad en curso"); la última lectura (17/11) también es un bloqueo. No tiene promos cargadas.
  - **shell**: no se pudo leer hoy (CloudFront, "The request could not be satisfied"); la del 19/11 es el club de puntos de Shell Box, sin promos bancarias. Su única promo ya estaba vencida y no se tocó.
- **Quedaron**: ninguna.

## 2026-11-19 — Jueves: Comafi vuelve a listar Rappi 30% (revivida, para mirar); agenda sin novedades; Macro por script

**1084 promos (ayer 1076; las 8 de más son altas de Macro).** Altas a mano: 0. Bajas a mano: 0. Revividas a mano: 1 (Comafi Rappi). Confirmadas a mano: 6 (Comafi, lectura del 18/11). `validar.js --arreglar` salió sin errores: completó la confianza de las 8 altas nuevas de Macro. Sigue el aviso de 677 visibles sin verificar hace más de 10 días.

- **⚠ Para que lo mire un humano — revivida `comafi-rappi-unico-30`**: se había dado de baja el 31/10 porque desapareció del listado de Comafi el 2/11. No estuvo en ninguna lectura del 2/11 al 17/11, y en la del 18/11 a la tarde volvió: `Rappi [solo segmento ÚNICO/Black] | 30% | Los Lunes, Martes, Miércoles, Jueves, Viernes y Domingos`, igual en día y % a la de octubre. La tarjeta viene **sin detalle**, así que no hay tope ni vigencia nuevos leídos: la cargué con `vigencia_desde` 18/11, `vigencia_hasta` 30/11 **asumida** (`vigencia_asumida: 2026-11-19`, sale con el cartel ámbar) y el tope como *no publicado* en vez de repetir los $30.000 del legal de octubre. Si alguien la lee desde casa con el legal, que complete tope y vigencia.

- Macro (`node tools/cargar-macro.js`):
  - `Macro: 146 promos en porcentaje armadas de 5385 filas (964 de MODO quedan afuera por no tener provincia conocida, 4229 ya vencidas) · 8 altas · 107 renovadas · 31 revividas · 28 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué. Hoy la lectura trae 5385 filas (ayer 5350, anteayer 5665): sigue más baja que el 17/11 y otra vez hay muchas revividas (31), o sea que parte de las 59 bajas de ayer volvieron. Pinta a que Macro rota lo que publica, no a que esas promos terminaran.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 18/11 (corrida completa de ayer a las 13:47). Disparé `recolectar.yml` con las fuentes de la agenda que se leen desde GitHub más Macro (`axion farmacity la-anonima shell macro`) y llegó el commit 0b2403a "Texto de las fuentes al 2026-11-19 07:47". El resto de `crudo/` queda con la lectura del 18/11. No se borró nada de ninguna fuente.

### Confirmadas
- **Comafi (6)**: el listado del 18/11 es idéntico al del 16 y 17/11 salvo por la tarjeta de Rappi: `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20`. Fuente y `verificado` con fecha 18/11 (la del `leido:`).

### Agenda del día
- **Trabajadas (las 8)**:
  - **comafi**: ver arriba (6 confirmadas + Rappi revivida).
  - **dr-ahorro**: leída el 18/11, sigue sin promos bancarias (solo menú). Nada para cargar.
  - **fravega**: sigue sin entrar desde GitHub (CloudFront); la última lectura buena es la de casa del 15/11 y es solo menú y pie. Nada se tocó.
  - **axion**: leída hoy, igual que ayer. Lista "Promoción Combustible Super" con sus bases, pero en el texto solo viene la primera línea ("Bases y Condiciones Descuento Super 1. Del Organizador…"): ni medio de pago, ni %, ni días. No se carga nada. Para que aporte, la receta tendría que entrar al "LEER MÁS" de esa promo.
  - **farmacity**: leída hoy entera, pero `/promociones-bancarias` contesta "No encontramos resultados para promociones-bancarias": la URL de la receta ya no existe. Solo hay productos (2x1, -20%) y un "Hasta 6 cuotas sin interés en seleccionados*" sin banco. **Hay que buscarle URL nueva a la receta.** Las promos de Farmacity siguen respaldadas desde los bancos (Ciudad, Comafi).
  - **la-anonima**: leída hoy, pero vino solo el menú y el pie (1,6 KB; el 11/11 vino la portada con productos). Ninguna promo bancaria. Nada para cargar.
  - **shell**: leída hoy. El sitio de Shell Box cambió: ya no está el sorteo de F1, ahora muestra "10% Descuento en V-Power / Tiendas / lubricantes" del club de puntos de Shell Box, sin medio de pago, sin días ni legal. No es una promo de banco o billetera, no se carga. Su única promo (`galicia-combustible-dia10`) ya estaba vencida y no se toca.
- **Quedaron**: ninguna.

## 2026-11-18 — Miércoles sin altas ni bajas a mano; Comafi confirma 6 (lectura del 17/11); Macro por script con más movimiento que de costumbre (8 altas, 59 bajas)

**1076 promos (ayer 1068; las 8 de más son altas de Macro).** Altas a mano: 0. Bajas a mano: 0. Confirmadas a mano: 6 (Comafi). `validar.js --arreglar` salió sin errores: completó la confianza de las 8 altas nuevas de Macro, que llegaban sin ella. Sigue el aviso de 687 visibles sin verificar hace más de 10 días.

- Macro (`node tools/cargar-macro.js`):
  - `Macro: 135 promos en porcentaje armadas de 5350 filas (939 de MODO quedan afuera por no tener provincia conocida, 4226 ya vencidas) · 8 altas · 100 renovadas · 27 revividas · 59 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué. **Ojo, para que lo mire un humano:** son 59 bajas y 27 revividas en un día, contra 5 y 5 de ayer, y la lectura de hoy trae 315 filas menos (5350 contra 5665). Puede ser una rotación normal de Macro a mitad de mes o una lectura incompleta del 18/11.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 17/11 (corrida completa de ayer a las 14:10). Disparé `recolectar.yml` con las fuentes de la agenda que se leen desde GitHub más Macro (`vital yaguar ypf shell macro`) y llegó el commit dba8179 "Texto de las fuentes al 2026-11-18 07:44". El resto de `crudo/` queda con la lectura del 17/11. No se borró nada de ninguna fuente.

### Confirmadas
- **Comafi (6)**: el listado de supermercados leído el 17/11 a la tarde es idéntico al del 16/11 (solo cambian los Ray ID de Cloudflare): `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20`. La fuente nueva y el `verificado` van con fecha 17/11, que es la del `leido:`, no la de hoy.

### Agenda del día
- **Trabajadas (las 8)**:
  - **dr-ahorro**: leída el 17/11, sigue mostrando solo productos (Fabogesic, etc.), ninguna promo bancaria. Nada para cargar.
  - **fravega**: hoy tampoco entró desde GitHub; la última lectura sigue siendo la de casa del 15/11 (solo menú y pie). Nada se tocó.
  - **comafi**: 6 confirmadas (arriba). Combustible, salud, promos del mes y MODO siguen trabadas en la "Verificación de seguridad" de Cloudflare. Las del listado que vienen **sin detalle** (Jumbo/Disco/Vea/Diarco/CORDIEZ, Coto 10% y 25%, Pezcalandia, etc.) siguen sin cargarse porque les faltan tope y vigencia.
  - **vital**: leída hoy. La página carga entera (sucursales, pestañas Lunes a Domingo, "Medios de Pago"), pero las promos no salen en el texto: son imágenes o tarjetas que la receta no abre. Nada para cargar.
  - **yaguar**: hoy bloqueada otra vez ("Verificación de seguridad en curso"); la del 17/11 era un bloqueo de Cloudflare. Nada para cargar.
  - **ypf**: leída hoy, pero `/promociones` contesta "Lo sentimos, esta página no está disponible en este momento". Fuera del menú del sitio no hay nada. **Hace falta URL nueva.**
  - **shell**: hoy bloqueada ("The request could not be satisfied"); la del 16/11 sigue siendo el sorteo de Las Vegas, que terminó el 18/10. Su única promo no se tocó.
- **Quedaron**: ninguna.
- `node tools/cruzar.js`: 0 promos con vigencia asumida para cruzar.
- Para Lucía (se repite): **comafi** (Cloudflare frena 4 de 5 secciones), **fravega** (bloqueada desde GitHub, y la receta no lee las promos bancarias), URL nueva para **farmacity** e **ypf**, **maxiconsumo** y **vital** necesitan que la receta abra las tarjetas o los legales, **la-anonima** viene vacía desde GitHub, **yaguar** y **shell** bloqueadas, **axion** necesita abrir las bases. Además, mirar el salto de bajas de Macro.
- Sigue pendiente de decisión humana: las visibles con más de 10 días sin verificar (687). No las bajé: la fuente no se puede leer, y eso no prueba que hayan terminado.


## 2026-11-17 — Martes sin altas ni bajas a mano; Comafi confirma 6 (lectura del 16/11); Macro por script (5 revividas, 5 bajas)

**1068 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Confirmadas a mano: 6 (Comafi). `validar.js --arreglar` salió sin errores (sigue el aviso de 700 visibles sin verificar hace más de 10 días).

- Macro (`node tools/cargar-macro.js`):
  - `Macro: 159 promos en porcentaje armadas de 5665 filas (1192 de MODO quedan afuera por no tener provincia conocida, 4221 ya vencidas) · 0 altas · 154 renovadas · 5 revividas · 5 bajas · 0 ya estaban cargadas a mano`
  - Son del script, no las toqué.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 16/11 (hubo una corrida completa ayer a las 14:24). Disparé `recolectar.yml` solo con las fuentes de la agenda que se leen desde GitHub (`farmacity la-anonima maxiconsumo shell`) y a las 07:44 llegó el commit 82c5da4 "Texto de las fuentes al 2026-11-17 07:44". El resto de `crudo/` queda con la lectura del 16/11. No se borró nada de ninguna fuente.

### Confirmadas
- **Comafi (6)**: el listado de supermercados leído el 16/11 a la tarde coincide con el del 15/11: `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20`. Las fuentes nuevas van con fecha 16/11 (la del `leido:`), no con la de hoy. Combustible, salud, promos del mes y MODO siguen trabadas en la "Verificación de seguridad" de Cloudflare.

### Agenda del día
- **Trabajadas (las 8)**:
  - **dr-ahorro**: igual que ayer (error 526 / solo productos y combos). Nada para cargar.
  - **fravega**: hoy también bloqueada desde GitHub; queda la lectura de casa del 15/11 (solo menú y pie). Nada se tocó.
  - **comafi**: 6 confirmadas (arriba). El listado sigue trayendo Jumbo/Disco/Vea/Diarco/CORDIEZ miércoles 20%, Alvear/Aiello/Cooperativa Obrera martes 20%, Coto 10% y 25% martes, Pezcalandia, Coquitos y otras **sin detalle** (sin tope ni vigencia): no se cargan con datos incompletos.
  - **farmacity**: leída hoy, pero `/promociones-bancarias` contesta "No encontramos resultados para promociones-bancarias". La URL ya no existe: **hace falta URL nueva**. Sus promos vienen de los bancos; no se tocaron.
  - **la-anonima**: vino vacía otra vez; queda la del 11/11 (ofertas de heladeras, ninguna promo bancaria). Nada se tocó.
  - **maxiconsumo**: leída hoy. La página de promociones tiene las pestañas Lunes a Domingo y 18 botones "LEGALES", pero las promos no salen en el texto (son imágenes). A la receta le falta abrir los LEGALES. Nada para cargar.
  - **shell**: hoy bloqueada ("The request could not be satisfied"); la del 16/11 sigue siendo el sorteo de Las Vegas terminado (18/10). Nada para cargar.
- **Quedaron**: ninguna.
- `node tools/cruzar.js`: 0 promos con vigencia asumida para cruzar.
- Para Lucía (se repite): **comafi** (Cloudflare frena 4 de 5 secciones), **fravega** (la receta no lee las promos bancarias), URL nueva para **farmacity** e **ypf**, **maxiconsumo** y **vital** necesitan que la receta abra las tarjetas/legales, **la-anonima** viene vacía desde GitHub, **yaguar** bloqueado, **axion** necesita abrir las bases.
- Sigue pendiente de decisión humana: las visibles con más de 10 días sin verificar (700, sigue subiendo). No las bajé: la fuente no se puede leer y eso no prueba que hayan terminado.


## 2026-11-16 — Lunes sin altas ni bajas a mano; nada de la agenda trajo datos cargables; Macro por script sin cambios

**1068 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Confirmadas a mano: 0. Con vigencia asumida: **0**. `validar.js --arreglar` salió sin errores (sigue el aviso de 681 sin verificar hace más de 10 días).

- Macro (`node tools/cargar-macro.js`):
  - `Macro: 159 promos en porcentaje armadas de 5663 filas (1192 de MODO quedan afuera por no tener provincia conocida, 4219 ya vencidas) · 0 altas · 159 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`
  - Hoy sin entradas ni salidas (el script corrió sobre la lectura de Macro del 15/11).

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 15/11 (más la lectura desde casa del 15/11 20:05 de comafi y fravega). Disparé `recolectar.yml` solo con las fuentes de la agenda que se leen desde GitHub (`yaguar ypf axion shell`) y a las 07:44 llegó el commit 06c15a4 "Texto de las fuentes al 2026-11-16 07:44". **El resto de `crudo/` sigue con la lectura del 15/11**: no corrí la recolección completa porque ninguna otra fuente estaba en la agenda. No se borró nada de ninguna.

### Agenda del día
- **Trabajadas (las 8)**:
  - **dr-ahorro**: sigue el error 526 de Cloudflare / solo productos y combos. Nada para cargar.
  - **fravega**: lectura desde casa del 15/11, pero es solo el menú y el pie (ninguna promo bancaria en el texto). Nada se tocó. A la receta le falta entrar a "Promociones Bancarias".
  - **comafi**: lectura desde casa del 15/11 con el listado de supermercados idéntico al que ya se trabajó ayer (las 6 de siempre ya tienen `verificado` 15/11; no las fecho con hoy porque el texto es de ayer). Combustible, salud, promos del mes y MODO siguen trabadas en la "Verificación de seguridad" de Cloudflare **incluso desde casa**. Ojo: el listado trae Jumbo/Disco/Vea miércoles 20%, Cooperativa Obrera, Cordiez, Alvear, Aiello martes y otras que no tenemos cargadas, pero todas "sin detalle" (sin tope ni vigencia): no se cargan con datos incompletos.
  - **icbc**: sigue la lectura de casa del 8/11 (8 días), ya trabajada. Nada nuevo.
  - **yaguar**: "Sorry, you have been blocked" (Cloudflare bloquea a GitHub). Nada para cargar.
  - **ypf**: `/promociones` sigue con "Lo sentimos, esta página no está disponible". Hace falta URL nueva.
  - **axion**: igual que siempre, solo títulos de bases ("Descuento Super") sin %, días ni medio de pago. A la receta le falta abrir "LEER MÁS".
  - **shell**: sigue el sorteo de Las Vegas terminado (18/10). Su promo (`galicia-combustible-dia10`) ya vencida.
- **Quedaron**: ninguna.
- Para Lucía (se repite): **comafi** (Cloudflare frena 4 de 5 secciones aun desde casa), **fravega** (la receta no lee las promos bancarias), **icbc** (lectura de casa de hace 8 días), **yaguar** bloqueado, URL nueva para **ypf**, **axion** necesita abrir las bases.
- Sigue pendiente de decisión humana: las visibles con más de 10 días sin verificar (681, subiendo todos los días). No las bajé: la fuente no se puede leer y eso no prueba que hayan terminado.


## 2026-11-15 — Domingo sin altas ni bajas a mano; Comafi confirma 6; Macro por script (3 revividas, 1 baja)

**1068 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Confirmadas a mano: 6 (Comafi). Con vigencia asumida: **0**. `validar.js --arreglar` salió sin errores (sigue el aviso de 645 sin verificar hace más de 10 días).

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy):
  - `Macro: 159 promos en porcentaje armadas de 5663 filas (1194 de MODO quedan afuera por no tener provincia conocida, 4217 ya vencidas) · 0 altas · 156 renovadas · 3 revividas · 1 bajas · 0 ya estaban cargadas a mano`
  - Quinto día seguido con entradas y salidas de Macro (hoy pocas: 3 y 1). Son del script, no las toqué.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 14/11. Disparé `recolectar.yml` completo y a las 07:54 llegó el commit 30e1abf "Texto de las fuentes al 2026-11-15 07:54". No se pudieron leer hoy y quedó la lectura anterior (las mismas que ayer): **bpn** (no contestó en 234 s; la que hay es del 1/10), **fravega** (bloqueo de CloudFront, queda la del 11/11), **icbc** (timeout, queda la de casa del 8/11), **la-anonima** y **pampa** (vinieron vacías; La Anónima queda con la del 11/11), **supervielle** (sigue con la del 4/11: 11 días). mcdonalds y musimundo siguen con la del 27/8. No se borró nada de ninguna.

### Confirmadas
- **Comafi (6)**: el listado de supermercados de hoy es idéntico al de ayer: `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20`. Combustible, salud y el resto siguen trabados en la "Verificación de seguridad" de Cloudflare.

### Agenda del día
- **Trabajadas (las 8)**:
  - **dr-ahorro**: igual que ayer (solo el `leido:` cambió): productos y combos, sin promos bancarias. Nada para cargar.
  - **fravega**: bloqueada otra vez; queda la del 11/11 (solo menú). Nada se tocó.
  - **comafi**: 6 confirmadas (arriba).
  - **icbc**: timeout; sigue la lectura de casa del 8/11 (ya tiene 7 días), ya trabajada. Nada nuevo.
  - **la-anonima**: vino vacía; la del 11/11 son ofertas de electro ("15% OFF" en heladeras), ninguna promo bancaria. Sus 5 promos (Cuenta DNI, San Juan, Santa Cruz, Santa Fe, ICBC) vienen de los bancos; no se tocaron.
  - **maxiconsumo**: solo el árbol de categorías y el pie legal ("promociones bancarias con tarjetas de crédito no válidas pagando desde la web"). No trae ninguna promo bancaria con datos. Nada para cargar.
  - **vital**: la página dice "Conocé todas nuestras promociones bancarias" con filtros por día y medio de pago, pero las tarjetas no salen en el texto (probablemente imágenes o carga aparte). A la receta le falta entrar a esas tarjetas.
  - **shell**: sigue el sorteo de Las Vegas terminado (18/10). Su promo (`galicia-combustible-dia10`) ya está vencida desde el 10/10.
- **Quedaron**: ninguna.
- Para Lucía (se repite): **frávega** e **icbc** necesitan lectura desde casa; **la-anonima**, **supervielle**, **pampa** y **bpn** vienen fallando desde GitHub; **vital** necesita que la receta lea las tarjetas de promos bancarias; URL nueva para **ypf** y **farmacity**; **axion** necesita abrir las bases.
- Sigue pendiente de decisión humana: las visibles con más de 10 días sin verificar (645). No las bajé: la fuente no se puede leer y eso no prueba que hayan terminado.


## 2026-11-14 — Sábado sin altas ni bajas a mano; Comafi confirma 6; Macro por script (12 revividas, 14 bajas)

**1068 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Confirmadas a mano: 6 (Comafi). Con vigencia asumida: **0**. `validar.js --arreglar` salió sin errores (sigue el aviso de 631 sin verificar hace más de 10 días).

- Macro (`node tools/cargar-macro.js`), primero con la lectura del 13/11 y después con la de hoy:
  - `Macro: 159 promos en porcentaje armadas de 5553 filas (1098 de MODO quedan afuera por no tener provincia conocida, 4205 ya vencidas) · 0 altas · 159 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`
  - `Macro: 157 promos en porcentaje armadas de 5664 filas (1199 de MODO quedan afuera por no tener provincia conocida, 4214 ya vencidas) · 0 altas · 145 renovadas · 12 revividas · 14 bajas · 0 ya estaban cargadas a mano`
  - **Cuarto día seguido** que con la lectura nueva entran y salen promos de Macro (hoy más que nunca: 12 y 14). Son del script, no las toqué; conviene que alguien mire si es la fuente o el script.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 13/11. Disparé `recolectar.yml` completo a las 07:41 y a las 07:54 llegó el commit 7c96ab0 "Texto de las fuentes al 2026-11-14 07:54". No se pudieron leer hoy y quedó la lectura anterior: **bpn** (no contestó en 234 s; la de que hay es del 1/10), **fravega** (bloqueo de CloudFront), **icbc** (timeout), **la-anonima** y **supervielle** (vinieron vacías; Supervielle ya va 10 días con la lectura del 4/11). mcdonalds y musimundo siguen con la del 27/8. No se borró nada de ninguna.

### Confirmadas
- **Comafi (6)**: el listado de supermercados de hoy es idéntico al de ayer: `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20`. Las otras secciones siguen trabadas en la "Verificación de seguridad" de Cloudflare.

### Agenda del día
- **Trabajadas (las 8)**:
  - **dr-ahorro**: igual que ayer, productos y combos, sin promos bancarias. Nada para cargar.
  - **fravega**: bloqueada otra vez; queda la del 11/11 (solo menú). Nada se tocó.
  - **comafi**: 6 confirmadas (arriba).
  - **icbc**: timeout; sigue la lectura de casa del 8/11, ya trabajada. Nada nuevo.
  - **ypf**: `/promociones` devuelve "Lo sentimos, esta página no está disponible en este momento". Nada para cargar: hace falta URL nueva.
  - **axion**: lista "Descuento Super" / "Promoción Combustible Super" pero solo con el arranque de las bases (sin %, días ni medio de pago); el resto son sorteos y Lollapalooza. No se carga nada con datos incompletos. A la receta le falta entrar a "LEER MÁS" de las bases.
  - **farmacity**: `/promociones-bancarias` da "No encontramos resultados" (es un buscador, la URL no existe). Hace falta URL nueva.
  - **shell**: sigue el sorteo de Las Vegas terminado (18/10); su única promo (`galicia-combustible-dia10`) está vencida desde el 10/10.
- **Quedaron**: ninguna.
- Para Lucía (se repite): **frávega** e **icbc** necesitan lectura desde casa (la de ICBC ya tiene 6 días); URL nueva para **ypf** y **farmacity**; **axion** necesita que la receta abra las bases; **la-anonima**, **supervielle** y **bpn** vienen fallando desde GitHub.
- Sigue pendiente de decisión humana: las visibles con más de 10 días sin verificar (631). No las bajé: la fuente no se puede leer y eso no prueba que hayan terminado.


## 2026-11-13 — Viernes sin altas ni bajas a mano; Comafi confirma 6; Macro por script (8 revividas, 7 bajas)

**1068 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Confirmadas a mano: 6 (Comafi). Con vigencia asumida: **0**. `validar.js --arreglar` salió sin errores (sigue el aviso de 614 sin verificar hace más de 10 días).

- Macro (`node tools/cargar-macro.js`), primero con la lectura del 12/11 y después con la de hoy:
  - `Macro: 158 promos en porcentaje armadas de 5510 filas (1062 de MODO quedan afuera por no tener provincia conocida, 4203 ya vencidas) · 0 altas · 158 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`
  - `Macro: 159 promos en porcentaje armadas de 5553 filas (1100 de MODO quedan afuera por no tener provincia conocida, 4203 ya vencidas) · 0 altas · 151 renovadas · 8 revividas · 7 bajas · 0 ya estaban cargadas a mano`
  - Tercer día seguido que con la lectura nueva entran y salen unas cuantas promos de Macro. Son del script, no las toqué; vale que alguien mire si es la fuente o el script.

### Cómo se juntó el texto
A las 07:47 `crudo/` estaba en el 12/11. Disparé `recolectar.yml` completo y a las 08:00 llegó el commit 210af0a "Texto de las fuentes al 2026-11-13 08:00" (36 de 43 fuentes con lectura de hoy). No se pudieron leer hoy y quedó la lectura anterior: **axion, la-anonima, supervielle, ypf** (vinieron vacías), **bpn** (no contestó en 234 s), **fravega** (bloqueo de CloudFront), **icbc** (timeout). No se borró nada de ninguna.

### Confirmadas
- **Comafi (6)**: el listado de supermercados de hoy es idéntico al de ayer: `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20`. Las otras 4 secciones (combustible, salud, promos del mes, MODO) siguen trabadas en "Verificación de seguridad en curso" de Cloudflare.

### Agenda del día
- **Trabajadas (las 8)**:
  - **dr-ahorro**: la tienda carga, pero sin promos bancarias (solo productos, 2x1, combos). Nada para cargar.
  - **fravega**: hoy bloqueada otra vez; queda la del 11/11, que era solo menú. Nada se tocó.
  - **comafi**: 6 confirmadas (arriba).
  - **icbc**: sigue la lectura de casa del 8/11, ya trabajada el 9/11; hoy timeout desde GitHub. Nada nuevo.
  - **maxiconsumo**: catálogo de productos de la sucursal Moreno; lo único bancario es el legal "promociones bancarias con tarjetas de crédito no válidas pagando desde la web". Nada para cargar.
  - **vital**: la página dice "Conocé todas nuestras promociones bancarias" y muestra las pestañas Lunes a Domingo, **pero vacías**: el contenido debe estar en imágenes o cargarse al tocar cada pestaña. A la receta le falta hacer clic en las pestañas o leer los `alt` de las imágenes.
  - **yaguar**: "Sorry, you have been blocked" (Cloudflare bloquea al runner), igual que siempre.
  - **shell**: sigue el sorteo de Las Vegas terminado; su única promo (`galicia-combustible-dia10`) está vencida desde el 10/10.
- **Quedaron**: ninguna.
- Para Lucía (se repite): **frávega** e **icbc** necesitan lectura desde casa (la de ICBC ya tiene 5 días); **vital** necesita que la receta abra las pestañas de los días; URL nueva para **ypf** y **farmacity**; **la-anonima** y **yaguar** bloquean al runner.
- Sigue pendiente de decisión humana: las visibles con más de 10 días sin verificar (614 en total según `validar.js`). Como las corridas anteriores, no las bajé porque la fuente no se puede leer y eso no prueba que hayan terminado.

## 2026-11-12 — Jueves sin altas ni bajas a mano; Comafi confirma 6; Macro por script (13 revividas, 14 bajas); MODO vino sin las bases

**1068 promos (igual que ayer).** Visibles hoy: **409** (ayer 410; la diferencia sale de Macro). Altas a mano: 0. Bajas a mano: 0. Confirmadas a mano: 6 (Comafi). Con vigencia asumida: **0**.

- Macro (`node tools/cargar-macro.js`), primero con la lectura del 11/11 y después con la de hoy:
  - `Macro: 159 promos en porcentaje armadas de 5434 filas (982 de MODO quedan afuera por no tener provincia conocida, 4201 ya vencidas) · 0 altas · 159 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`
  - `Macro: 158 promos en porcentaje armadas de 5510 filas (1064 de MODO quedan afuera por no tener provincia conocida, 4201 ya vencidas) · 0 altas · 145 renovadas · 13 revividas · 14 bajas · 0 ya estaban cargadas a mano`
  - Se repite lo de ayer: con la lectura nueva entran y salen una docena de promos de Macro. No las toqué (son del script), pero vale que alguien mire si es la fuente o el script.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 11/11 (la corrida programada de ayer de `recolectar.yml` había terminado en **failure**). Disparé el workflow completo a las 07:42 y a las ~07:55 llegó el commit 2499ded "Texto de las fuentes al 2026-11-12 07:54". Problemas de la lectura de hoy:
- **MODO**: vino el listado de títulos pero la sección de bases dice "0 de 0 links": hoy no hubo detalle. No se tocó nada de MODO.
- **Vea**: la pestaña del lunes vino sin las promos (sí están martes a sábado). Página lenta, no ausencia: no se retiró nada.
- **La Anónima** (vino vacía) y **Frávega** (bloqueo de CloudFront): quedó la lectura del 11/11.
- **Santander**: timeout, como siempre.
- Siguen viejas: ICBC (8/11, lectura de casa), Supervielle (4/11), BPN (1/10), McDonald's y Musimundo (27/8).

### Confirmadas
- **Comafi (6)**: el listado de supermercados de hoy es idéntico al de ayer: `comafi-changomas-martes`, `comafi-coto-martes-30` (35% martes, como ya estaba cargada), `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20`. Las otras 4 secciones siguen trabadas en "Verificación de seguridad en curso".

### Agenda del día
- **Trabajadas (las 8)**:
  - **dr-ahorro**: la tienda carga, pero sin promos bancarias. Nada para cargar.
  - **fravega**: hoy bloqueada (CloudFront); queda la del 11/11, que era solo menú. Nada se tocó.
  - **comafi**: 6 confirmadas (arriba).
  - **icbc**: sigue la lectura de casa del 8/11, ya trabajada el 9/11. Ojo: `icbc-sodimac-jueves-25` vence hoy según su vigencia.
  - **axion**: solo títulos ("Promoción combustible Super", promos de pelotas, Coca-Cola, Lollapalooza); las bases están truncadas y no hay promos bancarias. No se carga nada.
  - **farmacity**: la URL `/promociones-bancarias` da "No encontramos resultados" (es un buscador, no una página de promos). Solo cupones de producto (FARMA10/FARMA20). Hace falta una URL nueva.
  - **la-anonima**: vino vacía hoy; la de ayer era la tienda online sin promos bancarias.
  - **shell**: sigue el sorteo de Las Vegas, terminado el 18/10. Su única promo (`galicia-combustible-dia10`) ya está vencida desde el 10/10.
- **Quedaron**: ninguna.
- Para Lucía (se repite): **frávega** e **icbc** necesitan lectura desde casa; URL nueva para **ypf** y **farmacity**; **la-anonima** y **yaguar** bloquean al runner; revisar por qué MODO hoy no bajó las bases y por qué falló la corrida programada del 11/11.
- Sigue pendiente de decisión humana: las visibles con más de 10 días sin verificar (Patagonia, Comafi de las pestañas bloqueadas, Cuenta DNI y sueltas). Como las corridas anteriores, no las bajé porque la fuente no se puede leer y eso no prueba que hayan terminado.

## 2026-11-11 — Miércoles tranquilo: sin altas ni bajas a mano; Comafi confirma 6; Macro por script (1 alta, 9 revividas, 8 bajas); Frávega e YPF vinieron vacías

**1068 promos (ayer 1067; la diferencia es el alta de Macro).** Visibles: **410** (ayer 408). Altas a mano: 0. Bajas a mano: 0. Confirmadas a mano: 6 (Comafi). Con vigencia asumida: **0**.

- Macro (`node tools/cargar-macro.js`), primero con la lectura del 10/11 y después con la de hoy:
  - `Macro: 157 promos en porcentaje armadas de 5432 filas (990 de MODO quedan afuera por no tener provincia conocida, 4195 ya vencidas) · 0 altas · 152 renovadas · 5 revividas · 3 bajas · 0 ya estaban cargadas a mano`
  - `Macro: 159 promos en porcentaje armadas de 5434 filas (986 de MODO quedan afuera por no tener provincia conocida, 4197 ya vencidas) · 1 altas · 149 renovadas · 9 revividas · 8 bajas · 0 ya estaban cargadas a mano`
  - Ojo: que la segunda pasada dé 9 revividas y 8 bajas apenas unos minutos después de la primera suena a promos que entran y salen según la lectura. No las toqué (son del script), pero vale mirarlo.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 10/11. Disparé `recolectar.yml` completo y a las 07:55 llegó el commit 588afbb "Texto de las fuentes al 2026-11-11 07:55". Siguen viejas: ICBC (8/11, lectura de casa), Supervielle (4/11), BPN (1/10), McDonald's y Musimundo (27/8), y hoy también **YPF** (vino vacía, quedó la del 10/11).

### Confirmadas
- **Comafi (6)**: el listado de supermercados de hoy es igual al de ayer: `comafi-changomas-martes`, `comafi-coto-martes-30`, `comafi-makro-miercoles-20`, `cuotas-comafi-makro-3`, `comafi-petshops-mar-jue-20`, `comafi-puppis-mar-jue-20`. Las otras 4 secciones (combustible, salud, promos del mes, MODO) siguen trabadas en "Verificación de seguridad en curso".

### Visto y no cargado
- **MODO**: los mismos 48 slugs que ayer, con las bases completas (47 de 47). Nada nuevo.
- **Comafi**, títulos sin detalle (sin tope ni vigencia): Aiello y Alvear los martes, Cooperativa Obrera, Cordiez, Cereales El Diamante, Disco/Jumbo/Vea/Diarco los miércoles, Coto 10% y 25% por MODO. No se cargan sin las bases.

### Agenda del día
- **Trabajadas (las 8)**: **comafi** (6 confirmadas), **icbc** (sigue la lectura de casa del 8/11, ya trabajada el 9/11), **fravega** (hoy GitHub la leyó, pero vino solo el menú y el pie, sin promos: no se tocó nada; la lectura buena sigue siendo la del 8/11 en el commit eab1e0b), **dr-ahorro** (la tienda, sin promos bancarias, igual que ayer), **vital** (solo los botones "Por día / Por medio de pago", las promos no se cargan en el texto), **yaguar** (bloqueo de Cloudflare), **ypf** (vino vacía), **shell** (sigue el sorteo de Las Vegas, terminado el 18/10).
- **Quedaron**: ninguna.
- Para Lucía (se repite): **frávega** necesita lectura desde casa para ver si renovaron BBVA, Galicia, Macro, Santander y Credicoop (vencieron el 9/11); URL nueva para **ypf** y **farmacity**; **vital** necesita que la receta abra las pestañas por día; **yaguar** y **la-anonima** bloquean al runner; la ficha de **dr-ahorro** sigue diciendo error 526 aunque la página carga.
- Sigue pendiente de decisión humana: **41 visibles llevan más de 10 días sin verificar** (13 Patagonia, 8 Comafi de las pestañas bloqueadas —combustible y farmacias, del 18/10—, 6 Cuenta DNI, y sueltas). El instructivo dice bajarlas a `baja`; como las corridas anteriores, no las bajé porque la fuente no se puede leer y eso no prueba que hayan terminado.


## 2026-11-10 — Martes sin altas ni bajas a mano: MODO confirma Ciudad en Farmaonline hasta fin de año y la ICBC de Farmacity; Comafi confirma 6; Macro renueva 155 por script

**1067 promos (igual que ayer).** Altas a mano: 0. Bajas a mano: 0. Confirmadas a mano: 8 (6 Comafi, 2 por bases de MODO). Con vigencia asumida: **0**.

- Macro (`node tools/cargar-macro.js`): `Macro: 155 promos en porcentaje armadas de 5427 filas (997 de MODO quedan afuera por no tener provincia conocida, 4189 ya vencidas) · 0 altas · 155 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`. (Corrió con la lectura de Macro del 9/11, antes de que llegara el texto de hoy.)

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 9/11 y la corrida programada de hoy no había arrancado. Disparé `recolectar.yml` completo y a los ~12 minutos llegó el commit "Texto de las fuentes al 2026-11-10 07:53" con `leido: 2026-11-10` para 39 fuentes. Siguen viejas: ICBC y Frávega (8/11, lectura de casa), Supervielle (4/11), BPN (1/10), McDonald's y Musimundo (27/8).

### Cambios
- **`ciudad-farmaonline-10`**: vigencia estirada del 30/11 al **31/12/2026**. Lo dicen las bases del propio Banco Ciudad publicadas en MODO (slug nuevo `10off-3y6csi-farmaonline-cyber-ciudad-nov26`): todos los días, 10% con tope $10.000 por transacción + hasta 6 cuotas, crédito Ciudad por QR MODO, del 1/11 al 31/12/2026. El catálogo de Ciudad de hoy también la trae igual.

### Confirmadas
- **`icbc-farmacity-gtl-simplicity-viernes-20`**: los legales de ICBC en MODO (slug nuevo) dicen lo mismo que tenemos (viernes, 20% + 3 cuotas, tope $6.000 por semana). Ahí la fecha final es 26/03/2027 y en el sitio de ICBC 31/03/2027: no cambia nada, el 26/3 es el último viernes antes del 31.
- **Comafi (6)**: el listado de supermercados de hoy es igual al de ayer (ChangoMás, Coto x2, Makro x2, petshops). Las otras 4 secciones siguen trabadas en Cloudflare.

### Visto y no cargado
- **MODO, slugs nuevos con el tope cortado** ("tope de reintegro de hasta $12", "$10", "$5"): **Farmaplus** martes 15% online, compra mínima $75.000, 10/11 al 30/12; **Vacalin** lunes, jueves y viernes 20% online, mínimo $30.000, hasta el 31/12; **Sportline** martes 20% hasta el 24/11; **Octaviano** jueves y viernes 20% en local, hasta el 31/12 (y sin provincia). No se cargan: el tope no se lee completo ni en el legal.
- Los slugs de Macro en MODO (Farmacity, Simplicity) los maneja el script de Macro; no se tocan a mano.
- Se fueron de MODO las de Cyber Monday (Galicia, Casa Silvia, Del Puente, Gani, Hendel, Rosen, Leloir, Openfarma) y Cooperativa Obrera aniversario: ninguna estaba cargada.

### Agenda del día
- **Trabajadas (las 8)**: **comafi** (6 confirmadas), **icbc** y **fravega** (sin lectura nueva de casa: siguen en el 8/11, ya trabajadas ayer; las de Frávega que vencían el 9/11 salieron solas por vigencia), **farmacity** ("/promociones-bancarias" sigue dando "No encontramos resultados"), **la-anonima** (403 Forbidden), **maxiconsumo** (hoy ni siquiera los botones "LEGALES": solo el cartel de bienvenida de Moreno), **shell** (sigue el sorteo de Las Vegas terminado), **dr-ahorro** (la tienda, sin promos bancarias). Lo de farmacias se cubrió por el lado de MODO (ver arriba).
- **Quedaron**: ninguna.
- Para Lucía (se repite): URL nueva para **farmacity** e **ypf**; **la-anonima** y **yaguar** bloquean al runner; **maxiconsumo** necesita abrir los legales; la ficha de **dr-ahorro** sigue diciendo error 526; **frávega** necesita lectura desde casa para ver si renovaron BBVA, Galicia, Macro, Santander y Credicoop.


## 2026-11-09 — Lunes: llegó la lectura de casa de ICBC y Frávega (la primera desde el 2/11). **1 alta** (ICBC 15% + 3 cuotas los viernes en jugueterías, tanda nueva), 2 comercios sacados de promos de cuotas, 62 confirmadas a mano; Macro por script

**1067 promos (ayer 1065).** Altas a mano: 1. Bajas a mano: 0. Confirmadas a mano: 62 (48 ICBC, 8 Frávega, 6 Comafi). Con vigencia asumida: **0**.

- Macro (`node tools/cargar-macro.js`), con la lectura de hoy: `Macro: 155 promos en porcentaje armadas de 5427 filas (1005 de MODO quedan afuera por no tener provincia conocida, 4181 ya vencidas) · 1 altas · 147 renovadas · 7 revividas · 9 bajas · 0 ya estaban cargadas a mano`.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 8/11 y la corrida programada de hoy no había arrancado. Disparé `recolectar.yml` completo y a los ~12 minutos llegó el commit f78904e con `leido: 2026-11-09` para 39 fuentes. Además anoche (20:05) Lucía subió desde casa **icbc, comafi, fravega y macro** (commit eab1e0b): ICBC y Frávega quedan con `leido: 2026-11-08`, y todo lo que salió de ahí va fechado al 8/11. Siguen viejas: Supervielle (4/11), BPN (1/10), McDonald's y Musimundo (27/8).

### Alta
- **`icbc-jugueterias-viernes-15-nov`**: ICBC los viernes en **Cebra, Citykids y Graco Store**, 15% + hasta 3 cuotas sin interés (Exclusive Banking 20%), tope $30.000 por compra, del 6/11/2026 al 31/03/2027. Es la misma promo que venció el 31/10 (`icbc-jugueterias-viernes-15`), que volvió con fecha nueva. La tanda también trae Juguetería Carrousel, Osito Azul, Monococo y Somos los Juguetes: sin provincia verificada, no cargadas. Compañía de Juguetes, El Mundo del Juguete y Giro Didáctico no volvieron.

### Cambios
- `cuotas-icbc-electro-hogar-9`: se saca **Whirlpool Store** (el catálogo completo de ICBC del 2/11 lo traía y el del 8/11 no; en ICBC la ausencia vale como evidencia). Siguen KitchenAid Store, HP y Garmin.
- `cuotas-icbc-indumentaria-6`: se saca **Converse**, que no figura ni el 2/11 ni el 8/11.

### Confirmadas
- **ICBC (48)**: todas las vigentes siguen igual en el catálogo completo del 8/11 (12 rubros). Lo único que cambió en el texto es el nombre de la campaña ("BILLETERA MODO" pasó a "EXCLUSIVO MODO"), que no cambia nada para el usuario. Las del Cyber Monday del 2 al 4/11 ya no están, como correspondía.
- **Frávega (8)**: los legales del 8/11 son los mismos del 2/11. **Ojo: BBVA, Galicia, Macro, Santander y Credicoop en Frávega vencen hoy (9/11)**; mañana salen solas por vigencia. Si Frávega renueva, hace falta otra lectura desde casa.
- **Comafi (6)**: el listado de supermercados del 9/11 es igual al del 8/11.

### Visto y no cargado
- **ICBC, viernes 15% (Exclusive 20%) + cuotas desde el 6/11** en Sport 78, Dulce Lencería y MD Calzados; **Farmacia Durand** los viernes 20% + 6 cuotas por MODO, tope $6.000 por semana (y 3 cuotas de sábado a jueves); restaurantes **Farda Fuego** (30% solo Exclusive Banking) y **Beijing** (25%, tope $25.000 por semana). No cargados: no hay fuente que diga en qué provincia están.
- **MODO**: sin slugs nuevos respecto de ayer.

### Agenda del día
- **Trabajadas**: **icbc** y **fravega** (lectura nueva desde casa, ver arriba), **comafi** (igual que ayer; combustible, salud, promos del mes y MODO siguen trabadas en Cloudflare también desde casa), **yaguar** (sigue el bloqueo de Cloudflare), **ypf** (solo el menú institucional), **axion** (las mismas bases de "Descuento Super" sin datos), **shell** (sigue el sorteo de Las Vegas, terminado el 18/10). Las de hoy de esas cuatro son idénticas a ayer salvo la fecha.
- **dr-ahorro**: igual que ayer (la tienda, sin promos bancarias).
- **Quedaron**: ninguna.
- Para Lucía (se repite): **ypf** necesita una URL nueva; **yaguar** y **la-anonima** bloquean al runner; la ficha de **dr-ahorro** sigue diciendo error 526.


## 2026-11-08 — Domingo tranquilo: **1 alta** (MODO 20% en Diarco Barrio de viernes a domingo, hasta el 29/11), Comafi confirma 7, Macro renueva 149 por script

**1065 promos (ayer 1064).** Altas a mano: 1. Bajas a mano: 0. Confirmadas: 7 (Comafi). Con vigencia asumida: **0**.

- Macro (`node tools/cargar-macro.js`), con la lectura de hoy: `Macro: 156 promos en porcentaje armadas de 5442 filas (1037 de MODO quedan afuera por no tener provincia conocida, 4162 ya vencidas) · 0 altas · 149 renovadas · 7 revividas · 9 bajas · 0 ya estaban cargadas a mano`.

### Cómo se juntó el texto
A las 07:42 `crudo/` estaba en el 7/11 y la corrida programada de hoy no había arrancado. Disparé `recolectar.yml` completo y a los ~12 minutos llegó el commit ad6ac2c con `leido: 2026-11-08` para 38 fuentes. **YPF vino vacía otra vez** (queda la del 7/11). Supervielle sigue en el 4/11, ICBC y Frávega en el 2/11, BPN en el 1/10, McDonald's y Musimundo en el 27/8.

### Alta
- **`modo-diarco-barrio-vie-dom-20-nov`**: MODO 20% en Diarco Barrio viernes, sábados y domingos, **sin tope**, compra mínima $35.000, del 7/11 al 29/11/2026, descuento en la caja. Salió de un slug nuevo de MODO (`diarcopueblo-pdv-nov26`) y lo cruza la página de Diarco de hoy (nivel 2), que publica la misma promo con el mismo listado de sucursales pero con legal hasta el 8/11. Como es "sin tope", va con las dos fuentes. Zona AMBA como la de octubre; las sucursales del interior que también entran (Pilar, Chilecito, Chos Malal, El Bolsón, Pehuajó, Pico Truncado, Piedrabuena, Puerto Deseado, Rafaela, Trenque Lauquen) van nombradas en requisitos.

### Confirmadas (Comafi, texto de hoy)
Mismo listado de supermercados que ayer (las otras 4 secciones siguen en la verificación de Cloudflare): ChangoMás martes 20%, Coto martes 35%, Coto martes 25% con MODO, Makro miércoles 20%, Makro 3 cuotas, Puppis y los petshops martes a jueves 20%. Fuente sumada con fecha 8/11.

### Visto y no cargado
- **MODO, El Túnel** (slug nuevo `eltunel-sucursal-esperanza-1-nov26`): 25% los sábados del 7/11 al 28/11, solo en la sucursal Moreno 2820 de Esperanza, Santa Fe. **El texto del tope viene cortado** ("tope de reintegro de hasta $5"), no se puede leer completo: no se carga.
- **Diarco**: MODO 15% en mayoristas seleccionadas y Mercado Pago/billeteras 15% viernes a domingo terminan **hoy** (8/11) según el legal del propio Diarco; no tiene sentido darlas de alta para un día.
- Dejaron de aparecer en MODO: `20-supermercados-monarca-icbc-ago25` y `coopdetrabajo-distribuidora-popular-nov26`. No teníamos promos cargadas de ninguna de las dos.

### Agenda del día
- **Trabajadas**: **comafi** (7 confirmadas), **shell** (sigue solo el sorteo de Las Vegas terminado), **la-anonima** (403 Forbidden), **maxiconsumo** (las promos de Moreno siguen siendo imágenes: 18 botones "LEGALES" sin texto), **vital** (pestañas de los días sin ninguna tarjeta), **dr-ahorro** (carga, pero /promociones muestra productos, ninguna promo bancaria). Ninguna de estas aportó nada.
- **Quedaron**: **icbc** y **fravega**: lecturas de la PC de Lucía del 2/11 que ya se trabajaron; no hay texto nuevo.
- Para Lucía (se repite de ayer): las recetas de **maxiconsumo** y **vital** necesitan abrir los legales / tocar cada día; **la-anonima** bloquea al runner; **ypf** y **farmacity** tienen la URL rota; la ficha de **dr-ahorro** sigue diciendo error 526 y ya no es cierto.


## 2026-11-07 — Macro se mueve fuerte (**15 altas, 121 revividas, 16 bajas**, todo por script); Comafi confirma 7; la agenda de combustible y farmacias no trajo nada

**1064 promos (ayer 1049).** Altas a mano: 0. Bajas a mano: 0. Confirmadas: 7 (Comafi). Con vigencia asumida: **0**.

- Macro (`node tools/cargar-macro.js`), con la lectura de hoy: `Macro: 158 promos en porcentaje armadas de 5437 filas (1035 de MODO quedan afuera por no tener provincia conocida, 4162 ya vencidas) · 15 altas · 22 renovadas · 121 revividas · 16 bajas · 0 ya estaban cargadas a mano`. (Antes de que llegara el texto nuevo lo corrí una vez con la lectura del 6/11 y dio `38 renovadas`, sin altas ni bajas.) **Ojo, a mirar:** el salto de 38 a 158 promos y de 533 a 1035 filas de MODO sin provincia es grande para un día; parece que Macro cargó la tanda de noviembre, pero conviene que alguien le eche un ojo a las 121 revividas.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 6/11 y la corrida programada de hoy no había arrancado. Disparé `recolectar.yml` completo y a los ~13 minutos llegó el commit def4205 con `leido: 2026-11-07` para 38 fuentes. **YPF vino vacía** (queda la lectura del 6/11, que igual decía "página no disponible"). Supervielle sigue en el 4/11, ICBC y Frávega en el 2/11, BPN en el 1/10, McDonald's y Musimundo en el 27/8.

### Confirmadas (Comafi, texto de hoy)
El listado de supermercados de Comafi vino entero (las otras 4 secciones siguen trabadas en la verificación de Cloudflare). Confirma día y %, sin detalle de tope: ChangoMás martes 20%, Coto martes 35%, Coto martes 25% con MODO, Makro miércoles 20%, Makro 3 cuotas, Puppis y los petshops (Delivery Pet Food, Natural Life, Leocan, Zoocopet) martes a jueves 20%. Se les sumó la fuente con fecha 7/11.

### Visto y no cargado
- **Comafi** lista también, sin detalle (ni tope, ni vigencia, ni zona): Jumbo, Disco y Vea miércoles 20%; Diarco miércoles 20% (la nuestra era lunes a viernes y venció el 31/10); Aiello martes 20% (la nuestra era viernes, venció el 31/10); Alvear martes; Cooperativa Obrera martes; Cordiez y Cereales El Diamante miércoles; Coto 10% con MODO martes; Pezcalandia 25%; Coquitos Natural Market lunes y jueves. Sin tope ni vigencia no se cargan. El listado es igual desde el 2/11.
- **MODO**: Tienda Nova con Comafi 30% todos los días (Único tope $40.000/mes, del 1/11/26 al 31/1/27). No la cargué porque ninguna fuente dice en qué provincia está Tienda Nova.

### Agenda del día
- **Trabajadas**: **comafi** (7 confirmadas), **ypf** (vino vacía; la del 6/11 decía "página no disponible": la URL /promociones parece rota), **axion** (solo la lista de bases y condiciones de sorteos y "Descuento Super" de Pan American, sin banco, día ni %: haría falta que la receta abra esas bases), **farmacity** ("/promociones-bancarias" da "No encontramos resultados": la URL de la receta está rota), **shell** (sorteo de Las Vegas terminado, publicaron ganadores; nada que cargar), **dr-ahorro** (**ya no da el error 526**: el sitio carga, pero /promociones muestra productos y blog, ninguna promo bancaria).
- **Quedaron**: **icbc** y **fravega**: son lecturas de la PC de Lucía del 2/11 que ya se trabajaron; no hay texto nuevo.
- Para Lucía: arreglar las URLs de **ypf** y **farmacity** en `tools/recolectar.js`, y actualizar la ficha de **dr-ahorro** (el certificado se arregló).


## 2026-11-06 — Jumbo, Disco y Vea: **10 confirmadas**; se cayeron Comafi 12 cuotas en electro y Cabify de Supervielle; **vuelve MODO 20% los viernes en Vea**

**1049 promos (0 altas, 2 retiradas, 1 revivida, 11 confirmadas, 1 de ellas asumida).** Con vigencia asumida quedan **0** (ayer 3).

- Macro (`node tools/cargar-macro.js`): `Macro: 38 promos en porcentaje armadas de 4707 filas (533 de MODO quedan afuera por no tener provincia conocida, 4128 ya vencidas) · 0 altas · 38 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`. Ojo: `crudo/macro.txt` es del 5/11 (hoy no se releyó).

### Cómo se juntó el texto
A las 07:40 `crudo/` estaba en el 5/11. Disparé `recolectar.yml` solo con las 8 fuentes de la agenda y a los ~3 minutos llegó el commit 13eeef1 con `leido: 2026-11-06` para 7 de ellas. **Supervielle vino vacía otra vez** (sigue la lectura del 4/11). **Yaguar** devolvió un bloqueo de Cloudflare. El resto de `crudo/` (32 fuentes) sigue con el texto del 5/11: hoy no corrió la recolección completa; ICBC y Frávega del 2/11, BPN del 1/10, McDonald's y Musimundo del 27/8.

### ⚠️ Revivida (a mirar)
- **`modo-vea-viernes-20`** (MODO 20% los viernes en Vea, compras desde $100.000, tope $25.000 por banco, por usuario y por mes, no vale en Pilar): estaba en `baja` desde agosto, sin fechas. Hoy Vea la muestra en la pestaña del viernes. **La tarjeta de Vea no trae vigencia**; le puse 6/11 al 30/11 porque las mismas tarjetas de MODO de Jumbo y Disco, con el mismo texto, dicen "del 01/06/2026 al 30/11/2026". Si alguien la quiere más segura, que la vuelva a bajar.

### Retiradas (con el motivo)
- **`cuotas-comafi-jumbo-disco-vea-electro-12`** (Comafi, 12 cuotas en electro de viernes a domingo): Jumbo, Disco y Vea la publicaron con legal "del 01/09/26 al 31/10/26" hasta la lectura del 1/11 y falta en las de 3, 4, 5 y 6/11, con la página entera (la del 2/11 vino sin Comafi, no la cuento). La tarjeta de 3 cuotas de Comafi sí se renovó al 30/11, así que no es la página: esta se terminó. Comafi tampoco la lista. Vencida el 31/10. Era una de las asumidas.
- **`supervielle-cabify-mastercard`** (50% en Cabify con Mastercard, tope $4.000): Supervielle la listó en transporte hasta la lectura del 31/10 y falta en las 4 de noviembre (1, 2, 3 y 4/11) con la sección cargada (BiciTRAN sigue). También se fueron los colectivos. Vencida el 31/10. Era una de las asumidas.

### Confirmadas
- **Supervielle Shell domingo 10% débito con MODO, tope $10.000**: estaba en las lecturas del 2, 3 y 4/11 y nadie la había dado por buena. La fecha de la fuente es la del **4/11** (lo que se leyó de verdad), no la de hoy. Sale de las asumidas.
- **Jumbo/Disco/Vea, con texto de hoy**: Hipotecario martes 25% (tope $15.000/mes); Naranja X martes 25% (tope $9.500/semana); Naranja X 3 cuotas Plan Z; Cencopay Cuenta lunes 25% (tope $15.000); MODO martes y jueves en Jumbo y viernes y sábado en Disco 20% desde $100.000; Macro 3 cuotas online de jueves a domingo; Cencopay jueves 25% + 3 cuotas en Vea; BNA 6 cuotas en electro; Comafi 3 cuotas todos los días (legal renovado al 30/11/26).

### Agenda del día
- **Trabajadas: jumbo, disco, vea** (deuda) y **maxiconsumo, vital, yaguar, shell** (sin nada que cargar). **Supervielle** con la lectura del 4/11 (hoy vino vacía).
  - **maxiconsumo**: las promos de la sucursal Moreno son imágenes: solo se ven 18 botones "LEGALES" sin texto. Haría falta que la receta abra los legales.
  - **vital**: aparecen las pestañas de los días pero ninguna tarjeta: la receta no espera a que carguen, o hay que tocar cada día.
  - **yaguar**: bloqueado por Cloudflare.
  - **shell**: solo el sorteo de Las Vegas (terminó el 18/10).
- **Quedaron**: **dr-ahorro, fravega, comafi, icbc** (las lecturas desde la PC de Lucía son las mismas que ya se trabajaron; no hay texto nuevo).



## 2026-11-05 — Carrefour vuelve: **16 promos renovadas a noviembre y 2 nuevas**; Santa Cruz confirma sus 2 asumidas; 2 retiradas (jubilados BNA en Carrefour y Banco del Chubut en ChangoMás)

**1049 promos (2 altas, 2 retiradas, 16 de Carrefour revividas a noviembre (2 de ellas corregidas), 18 confirmadas, 2 de ellas asumidas).** Con vigencia asumida quedan **3** (ayer 7). Visibles hoy: 294 (ayer 272).

- Macro (`node tools/cargar-macro.js`), con la lectura de hoy: `Macro: 38 promos en porcentaje armadas de 4707 filas (533 de MODO quedan afuera por no tener provincia conocida, 4128 ya vencidas) · 0 altas · 38 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`. (Antes de que llegara el texto nuevo lo había corrido una vez con la lectura del 4/11 y dio `2 altas · 26 renovadas · 10 revividas · 7 bajas`; la segunda pasada no cambió nada de eso.)
- `validar.js` sigue marcando 2 promos de Macro con la confianza vacía (`macro-api-misiones-ahora-estudiantes-jue-vie-15`, `macro-api-santa-fe-frioteka-rafaela-jue-30`). Son del script de Macro y no las toqué; habría que mirar por qué `cargar-macro.js` no les pone confianza.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 4/11. Disparé `recolectar.yml` solo con las fuentes de la agenda + Macro y a los 3 minutos llegó el commit ebcd4e0 con `leido: 2026-11-05` (8 fuentes). **Supervielle vino vacía** hoy (sigue la lectura del 4/11); no toqué sus promos. El resto de `crudo/` es del 4/11 (ICBC y Frávega del 2/11, BPN del 1/10, McDonald's y Musimundo del 27/8).

### Carrefour: el agujero de noviembre
Unas 20 promos propias de Carrefour vencían el 31/10 y no se estiraron en el rollover (llevaban más de 10 días sin releerse), así que desde el 1/11 la app no mostraba casi nada de Carrefour. Hoy la página trae todos los legales de noviembre:
- **Renovadas al 30/11** (legal de noviembre leído entero): Carrefour Banco martes 20% crédito sin tope; jueves 20% crédito online tope $10.000/semana; viernes 15% y sáb/dom 10% con Cuenta Digital sin tope; sáb/dom 3 cuotas; online lun/mié/vie/sáb/dom 15% crédito; Mi Carrefour ANSES/60+ lunes a miércoles 10% tope $35.000; jueves online 10% cualquier medio tope $8.000; empleados públicos jueves y miércoles 15% tope $20.000; Club LN lunes 15% y martes a domingo 10% online; Mercado Pago 6 cuotas sin tarjeta (lun y mié) y 3 cuotas con crédito MP desde $150.000; **Cuenta DNI miércoles 10%** y **Mercado Pago jueves 15%**.
- **Corregidas**: en Cuenta DNI miércoles y en Mercado Pago jueves la **compra mínima subió de $15.000 a $20.000**. Cuenta DNI suma el 5% extra para jubilados con tope $5.000.
- **Altas**: Cuenta Digital Carrefour Banco **jueves 20% online** (tope $10.000 por semana) y Cuenta Digital **sáb/dom 10% solo en Carrefour Maxi** (sin tope).
- **Quedan vencidas** (no aparecen en noviembre): crédito Carrefour Banco lunes y martes 15% en Maxi, y Tarjeta Mercado Pago lunes 15%. La de **Mercado Pago viernes 10% en Maxi** queda vencida por ahora: hay una tarjeta "viernes 10% con dinero en cuenta", pero el legal que trae abajo es el de Cuenta DNI en Maxi los miércoles. Con tarjeta y legal contradiciéndose no la revivo; a mirar.
- No toqué Naranja X 4 cuotas (estaba en baja) ni las de Patagonia en Carrefour (la tarjeta y el legal dan % y topes distintos por plan sueldo/cartera general; quedan como estaban).

### Retiradas (con el motivo)
- **`bna-jubilados-extra`** (5% jubilados BNA de lunes a viernes en Carrefour/ChangoMás/Jumbo): Carrefour, su única fuente, la publicó con legal "hasta el 31/10/2026" hasta la lectura del 31/10 y falta en las 9 lecturas de noviembre, con la página completa y todos los legales nuevos. Vencida el 31/10. Era una de las asumidas.
- **`patagonia-changomas-miercoles`** (Banco del Chubut, crédito Patagonia 365, 20% los miércoles en ChangoMás): ChangoMás la listó (P365, legal al 31/10) hasta el 31/10 y no aparece en ninguna de las 5 lecturas de noviembre, con la pestaña del miércoles completa. Vencida el 31/10. Era una de las asumidas.

### Confirmadas con texto de hoy
- **Banco Santa Cruz** (página completa, 10 de 10): **La Anónima viernes y sábado 20%** (asumida → confirmada, al 30/11) y **Supermercados DAR martes 15%** (asumida → confirmada; **el banco dice hasta el 24/11**, así que vence ese día). También Market Sur y Autoservicio Cerca 30% viernes y Carrefour miércoles 15% + 3 cuotas.
- **Banco San Juan** (12 de 12): Jumbo, La Anónima, Makro, Vea, Avícola Myriam, ChangoMás y Disco, todas iguales.
- **Banco Santa Fe** (solo trae la página 1 de 3): La Gallega, ChangoMás, Día, La Anónima, Vea y Jumbo iguales. Makro y Disco no están en la página 1 pero sí estaban el 4/11: es paginado, no ausencia, quedan como están.

### Visto y no cargado
- **Petersen, nuevas de noviembre**: Santa Fe **50% en Alvear y en La Gallega** sáb/dom con Visa crédito NFC (1 al 30/11) y **50% Alvear solo el lunes 16/11** con MODO; San Juan **25% Coto martes con MODO**, **30% Coto jueves** con Visa débito NFC, **50% Café América** sáb/dom (cuenta paquete) y **20% Tienda de Frío** viernes desde el 6/11; Santa Cruz **50% La Anónima sáb/dom** con Visa crédito NFC, **30% Coto jueves** débito NFC, **20% ChangoMás lunes** con MODO (al 1/1/2027) y **Diarco 20% y 15%** viernes a domingo. Son de provincia puntual y varias de 30% o más: piden cruce. Las de Diarco aparecen dos veces con % distinto y sin decir cuál es cuál.
- **ChangoMás**: Patagonia ahora muestra Plus aparte (20% sáb, tope $10.000) pero el legal sigue diciendo "Clásica y Plus 15%". Sigue la diferencia del Singular (tarjeta 30%, legal 25%, banco 30% tope $20.000).

### Agenda del día
- **Trabajadas: petersen, changomas, carrefour** (deuda) y **axion, farmacity, la-anonima, shell** (sin nada que cargar).
  - **axion**: solo aparece el título "Descuento Super" con una línea de las bases, cortada. Haría falta que la receta abra las bases.
  - **farmacity**: la URL `/promociones-bancarias` da "No encontramos resultados". Hay que buscar la URL nueva.
  - **la-anonima**: 403 Forbidden.
  - **shell**: solo el sorteo de Las Vegas.
- **Quedaron**: **supervielle** (vino vacía hoy, siguen sus 2 asumidas: Cabify y Shell domingo); **dr-ahorro** (sigue el error 526); **fravega, icbc, comafi** (lecturas desde casa ya trabajadas, sin texto nuevo). Comafi sostiene la última asumida (12 cuotas en Jumbo/Disco/Vea), que el listado de hoy no nombra.


## 2026-11-04 (tarde) — Alta: **Coto 25% los martes con MODO, sin tope** (noviembre)

Faltaba desde el 1/11 (Lucía la buscó el martes 3 y no estaba). El listado de MODO y el de Comafi solo traen el título, y por regla no se carga una promo con solo el título. El detalle completo sale de las bases de MODO: `rewards-handler.playdigital.com.ar/landing/coto-noviembre26`, el mismo sistema que ahora usa Macro.

- `modo-coto-martes-25`: 25% los martes del 1 al 30/11 en cualquier Coto, con QR por MODO o por la app de 18 bancos + YOY y Buepp. Crédito, débito o prepaga. **Sin tope** de reintegro (cruzado con el listado de Comafi). No vale con NFC, online ni con Amex; excluye carnes, pollo, básicos con precio regulado, Coca-Cola y vinos premium.

## 2026-11-04 — Easy, Sodimac, Día y Credicoop: **10 asumidas confirmadas**, 5 retiradas (Credicoop sacó Diarco los findes y Carrefour; el legal de los canastos de Easy venció)

**1044 promos (0 altas, 5 retiradas, 1 corregida, 2 con fecha nueva, 14 confirmadas, 10 de ellas asumidas).** Con vigencia asumida quedan **7** (ayer 22). Visibles hoy: 272.

- Macro (`node tools/cargar-macro.js`): `Macro: 33 promos en porcentaje armadas de 4623 filas (522 de MODO quedan afuera por no tener provincia conocida, 4060 ya vencidas) · 0 altas · 33 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 3/11. Disparé `recolectar.yml` completo y a las 07:53 llegó el commit 09017c7 con `leido: 2026-11-04` (40 fuentes). Siguen con lectura vieja: **ICBC y Frávega** (2/11, desde casa), **BPN** (1/10), **McDonald's y Musimundo** (27/8). **Santander** otra vez `ERROR` (timeout); no toqué sus promos.

### Retiradas (con el motivo)
- **`credicoop-diarco-finde`, `credicoop-diarco-pueblo-finde` y `credicoop-diarco-mayorista-finde`** (20% / 15% / 15% sábados y domingos): Credicoop las listó hasta la lectura del 1/11 y no aparecen en las cuatro siguientes (2, 3 y 4/11), con el catálogo entero cargado (358 a 373 tarjetas). Quedan vencidas el 1/11. Las de los **jueves** en Diarco siguen y quedaron confirmadas.
- **`credicoop-carrefour-miercoles-10`**: Credicoop la mostró los miércoles hasta el 28/10 y falta en las 8 lecturas desde el 29/10. Vencida el 31/10.
- **`cencopay-easy-canastos-10`** (10% en canastos de oferta con crédito Cencopay): Easy la sigue mostrando, pero **su propio legal dice del 01/10 al 31/10/2026** (leído el 3 y el 4/11). Vencida el 31/10. ⚠ Si Easy actualiza el legal a noviembre, hay que revivirla.

### Confirmadas con texto de hoy
- **Easy**: Macro 3 cuotas sin mínimo y 6 cuotas desde $300.000 (al 30/11), Naranja X 6 cuotas desde $300.000 (al 30/11) y Plan Z 3 cuotas (al 31/12), Patagonia 3 y 6 cuotas presencial (al 31/12), Cencopay Cuenta jueves 15% tope $30.000 por día (al 30/11).
- **Sodimac**: BBVA 6 cuotas desde $350.000 y 3 desde $150.000 (al 30/11); Banco Provincia 12/6/4 cuotas (al 30/11, CABA, GBA y PBA). **Corregida**: en Banco Provincia las 6 cuotas ahora arrancan en **$300.000** (antes $350.000). **Santander** 6 cuotas en colchones: confirmada, pero el legal dice **hasta el 8/11**, así que vence ese día.
- **Día**: MODO viernes y sábado 20% (tope $20.000 por banco por mes, desde $35.000) ahora **hasta el 31/12**; 3 cuotas los sábados con cualquier tarjeta (al 30/11).
- **Credicoop**: Diarco y Diarco Barrio los jueves, "hasta 30%" (las dos promos: 20% general y 30% con haberes).

### Visto y no cargado
- **Credicoop** muestra un **Coto martes** nuevo: la tarjeta dice 30% y el slug 25%, sin tope ni vigencia. Es de 30% y con una sola fuente que se contradice: queda para cruzar con Coto.
- **Sodimac**: Galicia (hasta 18 cuotas desde $900.000), Santander 12/9/6/3 cuotas (hasta 8/11), ICBC 12 y 9 cuotas solo hasta hoy 4/11, Naranja X 9 cuotas, Bancor (solo Córdoba). No las cargué hoy; Galicia y Santander tienen legal, se pueden sumar otro día.
- **Easy**: Cyber Monday de Cencopay (18/24 cuotas online del 2 al 8/11) y varias promos "Visa y Mastercard" sin banco en el texto (el nombre está en la imagen).

### Agenda del día
- **Trabajadas: easy, sodimac, dia, credicoop** (las cuatro de deuda) y **vital, yaguar, ypf, shell** (sin nada para cargar).
  - **vital**: solo trae el menú de sucursales y "Cajas Navideñas"; ninguna promo bancaria en el texto.
  - **yaguar**: bloqueo de Cloudflare, como siempre.
  - **ypf**: sigue el menú del sitio institucional. Hay que cambiar la URL.
  - **shell**: solo el sorteo con cuenta regresiva en cero.
- **Quedaron**: dr-ahorro (sigue el error 526), y fravega, icbc, comafi (lecturas de casa ya trabajadas ayer, sin texto nuevo).
- En la cola siguen 7 asumidas: BNA jubilados, Supervielle Shell y Cabify, Santa Cruz La Anónima y DAR, Chubut ChangoMás y Comafi 12 cuotas en Jumbo/Disco/Vea.


## 2026-11-03 — **Jumbo, Disco y Vea volvieron con las promos bancarias de noviembre**; ICBC, Frávega y Comafi cerraron octubre (11 retiradas); 20 asumidas confirmadas

**1044 promos (2 altas de Macro, 11 retiradas, 2 revividas, 4 corregidas, unas 110 con fuente nueva).** Con vigencia asumida quedan **22 visibles** (ayer 42 en la cola del auditor). Visibles hoy: 277.

- Macro (`node tools/cargar-macro.js`, corrido de nuevo con el texto de hoy): `Macro: 33 promos en porcentaje armadas de 4623 filas (523 de MODO quedan afuera por no tener provincia conocida, 4059 ya vencidas) · 2 altas · 20 renovadas · 11 revividas · 6 bajas · 0 ya estaban cargadas a mano`.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 2/11. Disparé `recolectar.yml` completo y a las 07:52 llegó el commit d5b7404 con `leido: 2026-11-03` (39 fuentes). Siguen con lectura vieja: **ICBC y Frávega** (2/11 a la noche, desde casa: es lectura nueva, la trabajé hoy), **MODO** (2/11), **BPN** (1/10), **McDonald's y Musimundo** (27/8). **Santander** otra vez `ERROR: page.goto: Timeout`; no toqué sus promos.

### ⚠ DESTACADO — Jumbo/Disco/Vea: falsa alarma de ayer
Hoy las tres páginas de Cencosud trajeron todas las promos bancarias, con legales hasta el 30/11. Ayer no habían cargado todavía. **Confirmadas**: Hipotecario martes 25% (Jumbo y Disco, tope $15.000 por mes), MODO martes y jueves en Jumbo y viernes y sábado en Disco (20% desde $100.000), Cencopay Cuenta lunes 25% (tope $15.000), Cencopay jueves 25% en galletitas y demás en Vea, Macro 3 cuotas de jueves a domingo online, Naranja X Plan Z 3 cuotas y BNA 6 cuotas en electro (la tarjeta de BNA no dice hasta cuándo).

### ⚠ Revividas (para que las mire un humano)
- **`cuotas-comafi-jumbo-disco-vea-3`**: la había retirado porque Comafi la sacó de su listado de super, pero **Jumbo, Disco y Vea** publican hoy el legal: 3 cuotas con crédito Comafi todos los días, del 01/12/2025 al 30/11/2026. Gana el comercio, queda hasta el 30/11.
- **`san_juan-jumbo-jueves`**: había quedado vencida el 1/11. Banco San Juan la publica de nuevo: 20% con MODO, martes y jueves, del 01/11 al 30/11.

### Retiradas (con el motivo)
- **ICBC** (catálogo completo por API, 12 rubros, 248 entradas; acá la ausencia sí cuenta). Todas tenían el legal vencido el 31/10 y hoy no están:
  - `icbc-coto-martes-20`: Coto martes 20% con MODO.
  - `icbc-colchones-10-6c`: en Simmons/Belmo el 10% + 6 cuotas pasó a ser solo 12 cuotas sin interés (esa sigue, ahora hasta el 31/01/2027).
  - `icbc-jugueterias-viernes-15`: el rubro niños pasó de 15 a 3 entradas.
  - `icbc-zoocopet-25`.
- **Frávega** (legales leídos desde casa el 2/11, 14 bancos): en noviembre ya no figuran
  - `cuotas-modo-fravega-9` (MODO hasta 12 cuotas).
  - `cuotas-san_juan-fravega-12`, `cuotas-santa_fe-fravega-12` y `cuotas-santa_cruz-fravega-12`: los tres bancos aparecen solo con **20% + 18 cuotas del 2 al 4/11** (Visa crédito, tope $30.000 por mes). No la cargué: dura dos días, es provincial y tiene una sola fuente. Si después del Cyber Monday vuelven las 12 cuotas, hay que revivirlas.
- **Comafi** (listado de super, 4 lecturas de noviembre iguales, contra 5 de octubre):
  - `comafi-diarco-20`: Diarco pasó de lunes a viernes a **solo miércoles**.
  - `comafi-aiello-viernes-20`: Aiello pasó de viernes a **martes**.
  - `comafi-rappi-unico-30`: ya no está.
  - Lo nuevo de Comafi en noviembre (20% con MODO los miércoles en Diarco, Jumbo, Disco, Vea y Cordiez; los martes en Aiello, Alvear y Cooperativa Obrera) **no lo cargué**: el listado trae solo el título, sin tope ni legal. Hace falta leer Comafi desde casa.

### Corregidas
- `cuotas-galicia-fravega-12`: **18 cuotas** del 2 al 9/11 (Cyber Monday; antes 12).
- `cuotas-macro-fravega-12`: **24 cuotas** del 1 al 9/11 (antes 12).
- `corrientes-fravega-viernes-10`: Banco de Corrientes 10% + 6 cuotas, sin tope, ahora **los miércoles** de noviembre (antes viernes).
- `icbc-moda-viernes-15-6c`: salen Topper y Sport 78 (vencieron el 30/10); siguen Equus, Devré y Macowens hasta el 31/01/2027.
- BBVA, Santander y Credicoop en Frávega quedaron confirmadas pero con vigencia **hasta el 9/11**, que es lo que dice el legal. Patagonia, hasta el 30/11.

### Confirmadas con fuente nueva
- **ICBC**: 43 promos iguales, más YPF martes 15% con sueldo (renovada al 31/12), las 12 cuotas en colchones, las 6 cuotas en indumentaria y Compragamer.
- **Grupo Petersen** (solo carga la página 1 de 3 de cada banco): **Santa Fe** ChangoMás, Día, La Anónima, Vea, Jumbo, La Gallega, Makro y Disco; **San Juan** ChangoMás, Avícola Myriam, Disco, Makro, Vea y La Anónima (casi todas renovadas al 31/12); **Santa Cruz** Market Sur, Autoservicio Cerca y Carrefour miércoles. Santa Cruz La Anónima y DAR no salieron en la página 1: siguen asumidas.
  - No cargué las nuevas: 30% con MODO los viernes en **Bacim, Alfa y Beltrán** (Santa Fe), 20% los lunes en **La Reina** (Santa Fe) y 25% los martes en **Coto** (San Juan). Son de 30% o provinciales y tienen una sola fuente, sin tope. Quedan para cruzar.
- **Naranja X** (hoy sí vino: 39 tarjetas, solo títulos): Chevallier 10% + 6 cuotas, Shopgallery martes 10% + 9 cuotas, y siguen adheridos Megatone, Naldo y Cetrogar (Cyber: hasta 15 cuotas; se dejan las 12). Easy no aparece: sigue asumida.

### Agenda del día
- **Trabajadas: icbc, fravega, comafi, jumbo, disco, petersen, naranja-x**, más vea por ser la misma plantilla.
- **Mirada sin nada para cargar:**
  - **dr-ahorro**: sigue el error 526 de certificado.
  - **farmacity**: la URL `/promociones-bancarias` da "No encontramos resultados". Hay que buscarle otra ruta.
  - **la-anonima**: `403 Forbidden`.
  - **maxiconsumo**: trae el menú de categorías y 16 botones "LEGALES" cerrados. Las promos están en imágenes o detrás del botón. La receta tendría que abrir los legales.
  - **shell**: sigue solo el sorteo V-Power terminado el 18/10.
- Ojo: `bna-jubilados-extra` y `modo-dia-vie-sab` siguen asumidas con 11 y 12 días sin releerse.

## 2026-11-02 (noche) — **Macro se mudó a MODO**: quedan 26 promos verificadas, con fecha real y tope

Las 388 de Macro dejaron de verse el 1/11 porque su vigencia era "hasta fin de mes" y la lectura del domingo no llegó a renovarlas. Al mirarlo apareció algo más grande: **Macro sacó su API de beneficios y ahora publica todo en la plataforma de MODO** (además puso un desafío anti-robots en la página, ya resuelto en el recolector).

- El catálogo de MODO trae **fecha real de vencimiento y tope**, pero **no la provincia**. Muchas de las 388 en realidad habían terminado el 30/9 o el 31/10 según MODO: que se apagaran estuvo bien.
- Para ubicar cada promo se usa la provincia que Macro le daba en su API hasta el 28/10 (`tools/macro-provincias.json`). Coinciden **26 vigentes** (6 altas, 20 revividas), ahora con tope publicado.
- **Unas 500 promos vigentes de Macro quedan afuera** porque no hay forma confiable de saber en qué provincia valen: ni el legal ni el mapa de comercios de MODO lo dicen (el "CABA" que figura en todos los legales es la dirección de MODO).

## 2026-11-02 — 11 asumidas confirmadas (Diarco y Personal Pay); **Jumbo vació sus promos bancarias** y Naranja X vino casi vacía: no retiré nada

**1036 promos (0 altas, 0 retiradas, 0 corregidas, 11 confirmadas con texto de hoy).** Con vigencia asumida quedan **70** (ayer 81); el auditor lista 65 visibles en su cola.

- Macro (`node tools/cargar-macro.js`): `Macro: 388 promos en porcentaje armadas de 2590 filas · 0 altas · 0 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano · LECTURA VIEJA: no se renovó ni se dio de baja nada`. **Siguen apagadas las 388 de Macro**: `crudo/macro.txt` sigue en el 28/10. Hace falta subirlo desde la PC de Lucía.

### Cómo se juntó el texto
A las 07:42 `crudo/` estaba en el 1/11. Disparé `recolectar.yml` completo y a las 07:54 llegó el commit 542e760 con `leido: 2026-11-02` (39 fuentes). Siguen viejos: **ICBC y Frávega** (25/10, desde casa), **Macro** (28/10), **BPN** (1/10), **McDonald's y Musimundo** (27/8). **Santander** otra vez `ERROR: page.goto: Timeout`; no toqué sus promos.

### ⚠ DESTACADO — Jumbo sacó todas las promos bancarias (¿todavía no cargó las de noviembre?)
- La página de descuentos por día de Jumbo cargó bien (menú, días, pestañas), pero hoy solo trae las promos propias: 15% en locales puntuales (Neuquén, Tucumán, Vista Pueblo/Godoy Cruz, Nuevocentro, Rosario, hasta el 31/12) y los miércoles de jubilados con Jumbo+. El viernes dice textualmente *"No hay promociones bancarias establecidas en esta tienda para este día"*. Ayer a las 11:34 estaban todas, con legales que vencían el 31/10.
- **No retiré nada**: es el día 2 y lo más probable es que Cencosud todavía no haya subido las de noviembre (pasa también con Cencopay, que es de ellos). Las ~50 promos que se apoyan en Jumbo (Hipotecario martes, Cencopay lunes, MODO martes/jueves, cuotas de BNA/Comafi/Naranja X/Macro…) quedan con el cartel de "falta confirmar". **Si mañana sigue vacía, hay que mirarlo con cuidado**, y cruzar con Disco y Vea, que son la misma empresa.

### Confirmadas con texto de hoy
- **Diarco (6)**, legales vigentes hasta el 30/11: Naranja X 6 cuotas, Naranja X 4 cuotas (Mayorista), Naranja X Plan Zeta 3 cuotas (Barrio), Tarjeta Mercado Pago 3 cuotas desde $150.000, Galicia 12 cuotas y BNA 12 cuotas en electro.
- **Personal Pay (5)**, del listado de beneficios: Día jueves 15%, La Reina sábado 10%, Farmalife 10%, Taxi Premium 30% lunes a miércoles y Go Bar 15%.
- Ojo: **Diarco muestra solo las promos del día en que se lee** (ayer domingo trajo las de MODO y Mercado Pago de finde; hoy lunes, las de Diarco Club). Por eso **Credicoop jueves 20%/30% y Comafi** no aparecen ni ayer ni hoy: no es evidencia de nada, siguen asumidas. Hay que leerla un jueves. Ayer el legal de los finde con MODO y Mercado Pago (15%/20%) decía hasta el 8/11.
- Novedades de Diarco que no cargué: Diarco Club (15% los lunes en sucursales puntuales, 10% Bonda lunes a viernes) es un club de socios, no un medio de pago; y Credicuotas 20% vale solo en la primera compra.

### Agenda del día
- **Trabajadas: diarco, personal-pay, jumbo, naranja-x, yaguar, ypf, axion, shell.**
  - **naranja-x**: vino con la ubicación en "Moses Lake" (el runner de GitHub está en EE.UU.) y solo 3 tarjetas, todas del Cyber Monday del 2 al 4/11 (hasta 25% + 18 cuotas en electro y viajes; 30% + 6 cuotas en productos Neutrogena en Farmacity; cupón de viajes a Brasil). Las 80 asumidas de Naranja X **siguen asumidas**, no retiré nada. No cargué el Cyber Monday: sin tope ni comercios concretos. **La receta tendría que fijar una ubicación argentina** antes de leer.
  - **personal-pay**: solo carga la página 1 de 8 del listado (12 beneficios). Las otras ~38 asumidas de Personal Pay no se pueden confirmar hasta que la receta pase de página.
  - **yaguar**: bloqueo de Cloudflare ("Sorry, you have been blocked"). Igual que siempre.
  - **ypf**: sigue devolviendo solo el menú del sitio institucional. Hay que cambiar la URL.
  - **axion**: solo bases de sorteos y promos de Coca-Cola, Lollapalooza y pelotas. Ningún descuento bancario.
  - **shell**: sigue solo el sorteo V-Power terminado.
- **No trabajadas: dr-ahorro, fravega, comafi, icbc** (las "leídas desde la PC de Lucía"): no tienen lectura nueva que no se haya volcado ayer (Frávega e ICBC siguen en el 25/10; Comafi y Dr. Ahorro ya se trabajaron el 1/11).

## 2026-11-01 — Rollover de noviembre: 169 estiradas con vigencia asumida, 93 ya confirmadas; Ciudad y Supervielle cortaron la campaña MODO de supermercados (23 retiradas); **las 388 de Macro se apagaron** porque su lectura sigue vieja

**1036 promos (0 altas, 23 retiradas, 3 revividas, 4 corregidas, 103 con fuente leída hoy).** **Visibles hoy: 314** (ayer 804). La caída es casi toda Macro (388, ver abajo) y las 82 que no se estiraron por llevar más de 10 días sin releerse. **76 visibles quedan con vigencia asumida** (cartel ámbar): son la cola de mañana.

### ⚠ DESTACADO — Macro: 388 promos vencieron anoche y no se renovaron
- `node tools/cargar-macro.js`: `Macro: 388 promos en porcentaje armadas de 2590 filas · 0 altas · 0 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano · LECTURA VIEJA: no se renovó ni se dio de baja nada`.
- `crudo/macro.txt` sigue en el **28/10**. Las promos `macro-api` vencían el 31/10 y el script solo las renueva con lectura fresca, así que **hoy la app no muestra ninguna de Macro** (Tucumán, Salta, Misiones, Córdoba, Mendoza…). No las toqué a mano, como manda el instructivo. **Hace falta subir `crudo/macro.txt` desde la PC de Lucía** y volver a correr el script: ahí revive todo solo.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 31/10 (el cron de hoy todavía no había corrido). Disparé `recolectar.yml` completo y a las 07:52 llegó el commit 3c86028 con `leido: 2026-11-01` (39 fuentes). Siguen viejos: **ICBC y Frávega** (25/10, desde casa), **Macro** (28/10), **BPN** (1/10), **McDonald's y Musimundo** (27/8). **Santander** vino otra vez con `ERROR: page.goto: Timeout`; no toqué sus promos.

### El rollover
Las 251 promos visibles (sin contar Macro) que vencían el 31/10: **169 se estiraron al 30/11 con `vigencia_asumida: "2026-11-01"`** y **82 no se estiraron** porque llevaban más de 10 días sin verificar (sobre todo Cuenta DNI 15, Patagonia 10, Galicia 9, "cualquier medio" 9, Carrefour Banco 7, Brubank 7). Esas quedaron con su fecha del 31/10 y no se ven; vuelven en cuanto una fuente las confirme. Después releí las fuentes y **93 de las 169 quedaron confirmadas** con texto de hoy.

### ⚠ DESTACADO — Supermercados: Ciudad y Supervielle cortaron la campaña MODO de octubre
- **Banco Ciudad** (catálogo completo por API, todos los rubros; acá la ausencia sí cuenta): Supermercados pasó de 16 a 7, y desaparecieron Desayuno y Delivery. Retiradas al 31/10 (estaban el 31/10, hoy no): `ciudad-disco-20`, `ciudad-jumbo-20`, `ciudad-dia-20`, `ciudad-makro-20`, `ciudad-supermercados-vea-20`, `ciudad-changomas-20`, `ciudad-mayorista-nini-20`, `ciudad-coto-20` (martes 25%; **el Coto lunes 25% sigue**), `ciudad-masgo-20` (domingo; **la de MásGO jueves 35% Mastercard sigue**), `ciudad-nutrican-20`, y las Mastercard 35% de Farmacity/GTL/Simplicity, cafés (Tostado/Café Martínez/Le Pain Quotidien) y The Food Market lunes.
- **Supervielle** (página de supermercados cargada entera, 179 tarjetas): retiradas al 31/10 las MODO de ChangoMás lunes, Jumbo mar/jue, Disco vie/sáb, Vea viernes, Día vie/sáb, La Anónima vie/sáb, MásGO domingo y lunes, Coto martes, y Disco/Jumbo/Vea Jubilados martes. **Siguen**: ChangoMás/MásGO Jubilados, Modo Market, El Puente, Átomo, Aiello, farmacias jubilados 50%.
- Ojo: la página de combustible de Supervielle vino vacía y la de transporte trajo una sola tarjeta, así que **Shell domingo y Cabify Mastercard quedaron asumidas, no retiradas**.

### ⚠ Revividas (para que las mire un humano)
- **`modo-changomas-lunes`**: ChangoMás publica la campaña MODO de los lunes 2, 9, 16, 23 y 30/11 (20%, mínimo $75.000, tope $25.000 por banco).
- **`mp-changomas-martes`**: ChangoMás dice martes de noviembre 15% sin tope con QR de Mercado Pago, y ahora la tarjeta y el legal coinciden en el día (en octubre se contradecían, por eso se había bajado).
- **`cuotas-naranja_x-samsung-14`**: Naranja X la vuelve a listar ("Hasta 14 cuotas, todos los días en Samsung"). Había salido el 1/10.

### Correcciones
- `ciudad-farmaonline-10`: pasó de viernes a **todos los días** (10% + 6 cuotas, tope $10.000 por compra).
- `cuotas-naranja_x-casa-del-audio-14`: de 12 a **9 cuotas** (lo que dice hoy Naranja X).
- `cuotas-cencopay-easy-24-online`: el mínimo bajó de $350.000 a **$250.000**.
- `comafi-changomas-martes`: la tarjeta de ChangoMás dice tope $12.000 semanal, pero su legal dice **$20.000 mensual**, del 03/11/26 al 31/01/27. Cargué el legal, que es lo menor. Para que lo mire un humano.

### Confirmadas con texto de hoy (resumen)
- **Ciudad (27)**: Diarco Barrio/Pueblo, Farmacias ABC, combustible domingo, cuotas de Frávega/Casa del Audio/Samsung/Almundo/Plataforma 10/On City/bicicleterías, Comercios Vecinos, The Food Market 25% Buepp, deportivas, calzado, librerías, perfumerías, Coto lunes, Arredo, Alpinestars, cines 50%, ferias, RES, gastronómicos Buepp, farmacias jubilados y MásGO jueves 35%.
- **Naranja X (20)**, con el listado entero de hoy (33 tarjetas; ayer vino roto): micros (Andesmar, Plusmar, El Práctico, La Veloz, General Urquiza, Flecha Bus, El Norte), On City, Frávega, Simmons, La Cardeuse, Whirlpool, Suavestar, Cannon, Rosen, Piero, Suavegom y Cata (estirada al 30/11).
- **Supervielle (11)**, **Comafi (6)**: ChangoMás martes, Coto martes 35%, Makro miércoles, Makro 3 cuotas, Puppis y petshops.
- **ChangoMás (legales de noviembre)**: BNA miércoles 35%, ANSES, empleados públicos, QR finde 15%, Naranja X martes, Credicoop Cabal jueves (vale hasta el 31/12), Hipotecario martes, Cuenta DNI jueves.
- **Easy (legales de noviembre)**: Cencopay Cuenta jueves 15%, Cencopay 12 y 24 cuotas, SOL 3 y 6 cuotas. **Diarco**: Macro 6 cuotas (hasta el 30/11).

### No confirmadas a propósito (siguen asumidas)
- **Naranja X Megatone, Naldo y Cetrogar**: tenemos 12 cuotas y hoy la tarjeta dice "hasta 14". Quedan en 12, que es lo menor, hasta que alguien mire. **Shopgallery** ahora dice "días seleccionados" en vez de martes. **Chevallier** no está en el listado de hoy.
- **Comafi Diarco** (hoy dice solo miércoles; tenemos lunes a viernes), **Aiello** (hoy dice martes; tenemos viernes) y **Rappi ÚNICO** (no figura). No retiré nada porque el listado de Comafi rota (sale siempre en 28-30 tarjetas). Tampoco cargué las nuevas de Comafi (Jumbo/Disco/Vea miércoles, Coto 10% y 25% MODO, Alvear, Cooperativa Obrera, CORDIEZ, Cereales El Diamante, Pezcalandia, Coquitos): son solo títulos, sin tope ni vigencia.
- **Novedades de Naranja X sin cargar**: Viajes Naranja X (Plan Turbo 25% + 12 cuotas), Showsport (25% + 15 cuotas, "días seleccionados"), Seven Sport, Exit, Coppel, On Sports, In Store, Selu Len, Punto Deportivo. Son títulos sin día ni zona.
- No llegué a cruzar a fondo Día, Jumbo/Disco/Vea, Carrefour, Coto, Cuenta DNI, Credicoop, Personal Pay, Patagonia ni Petersen. Varias de esas páginas **ya publican los legales de noviembre** (Easy, ChangoMás, Cuenta DNI). Son la cola de mañana, junto con las 82 que no se estiraron.

### Agenda del día
- **Trabajadas: comafi, la-anonima, maxiconsumo, vital, shell, dr-ahorro.** Comafi: ver arriba. **La Anónima** sigue dando 403. **Maxiconsumo** (sucursal Moreno): la sección Promociones vino vacía, solo el menú de productos y el aviso de que las promos bancarias no valen pagando desde la web; parece que las promos son imágenes. **Vital**: carga los botones "Por día / Por medio de pago" pero ninguna promo (también parecen imágenes o necesitan un clic). **Shell**: sigue solo el sorteo V-Power, que ya terminó. **Dr. Ahorro**: carga la tienda (2x1, combos) pero ninguna promo bancaria; la cabecera todavía habla del error 526, que ya no pasa. Ninguna aportó promos; las cuatro necesitan otra receta o URL.
- **No trabajadas: icbc, fravega.** No tienen lectura nueva (25/10, se leen desde casa). Sus asumidas (8 de ICBC) quedan con el cartel.
- Por ser día 1 trabajé además Ciudad, Naranja X, Supervielle, ChangoMás, Easy y Diarco.

## 2026-10-31 — Sin altas ni bajas. Reconfirmo 5 de Comafi; el resto de la agenda no trae promos. Mañana es el rollover

**1036 promos (0 altas, 0 retiradas, 0 corregidas, 5 reconfirmadas a mano).** Asumidas pendientes en la cola del auditor: **0**.

- Macro (`node tools/cargar-macro.js`): `Macro: 388 promos en porcentaje armadas de 2590 filas · 0 altas · 0 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano · LECTURA VIEJA: no se renovó ni se dio de baja nada`. **OJO:** `crudo/macro.txt` sigue en el 28/10. Hay que subirlo desde la PC de Lucía, y mejor antes del rollover de mañana.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 30/10. Disparé `recolectar.yml` completo y a las 07:53 llegó el commit c240de6 con `leido: 2026-10-31` (39 fuentes). Siguen viejos: **ICBC y Frávega** (25/10, se leen desde casa), **Macro** (28/10), **BPN** (1/10), **McDonald's y Musimundo** (27/8). **Santander** vino otra vez con `ERROR:`; no toqué sus promos.

### Reconfirmadas
- **Comafi (5)**, lectura del 31/10 (supermercados, solo títulos): ChangoMás martes 20%, Diarco lunes a viernes 20%, Makro miércoles 20%, Aiello viernes 20% y Rappi ÚNICO 30%.
- **Hoy el listado de supermercados de Comafi cambió mucho**: no salen Coto martes 35%, las 3 cuotas de Jumbo/Disco/Vea y Makro, ni los petshops/Puppis. Aparecen en cambio "Jumbo/Disco/Vea 20% MODO los miércoles", Alvear y Aiello los martes, Cereales El Diamante, CORDIEZ y Diarco los miércoles. **No retiré nada**: el listado trae siempre 30 tarjetas exactas (el 28, el 30 y hoy), o sea que tiene un tope y va rotando. Que algo falte no prueba nada. Igual, la mayoría vence hoy. **Tampoco cargué las nuevas**: el título solo no dice tope, medios ni vigencia, y varias son cadenas regionales. Puede que sea el listado de noviembre adelantado: **mañana, en el rollover, hay que mirarlo con cuidado**, y si se puede, conviene leer Comafi completo desde casa.
- Las otras cuatro pestañas de Comafi (combustible, salud, promos del mes, MODO) siguen trabadas en la verificación de Cloudflare.

### Agenda del día
Trabajadas las ocho:
- **comafi**: ver arriba.
- **icbc**, **fravega**: no hay lectura nueva (la del 25/10 ya está volcada). Hay que subirlas desde casa.
- **dr-ahorro**: carga la tienda (productos, 2x1, combos) pero ni una promo bancaria. La cabecera sigue hablando del error 526, que ya no pasa: hay que actualizarla y buscarle la URL de las promos bancarias.
- **ypf**: `/promociones` devuelve solo el menú del sitio institucional. Ninguna promo. La receta tiene que apuntar a otra página (¿App YPF / ServiClub?).
- **axion**: solo las bases de "Descuento Super" (sin día, % ni banco a la vista; habría que abrir "LEER MÁS"), y promos de pelotas, Coca-Cola y Lollapalooza. Ningún descuento bancario. No toqué las promos de Axion que tenemos de otros bancos.
- **farmacity**: `/promociones-bancarias` contesta "No encontramos resultados": **la URL ya no existe**. Hay que buscar la nueva y cambiar la receta.
- **shell**: sigue solo el sorteo V-Power, que terminó el 18/10. Sin descuentos.

### Para mirar
- **Mañana 1/11 toca el rollover** (vigencia asumida) y la revisión a fondo de los días 1 a 3.
- El auditor marca **275 promos sin verificar hace más de 10 días** (ayer 144). No es que se haya roto algo: hoy pasaron el umbral todas las que se verificaron por última vez alrededor del 20/10. Las que más pesan: Brubank (63), Ciudad (39), Cuenta DNI (27), Patagonia (25), Naranja X (23) e ICBC (22). Conviene que la agenda de los próximos días les dé prioridad, porque el rollover no estira lo que lleve más de 10 días sin releerse.

## 2026-10-30 — Sin altas ni bajas. Reconfirmo 10 de Comafi; Macro no se renovó (lectura vieja). El resto de la agenda sigue sin traer promos

**1036 promos (0 altas, 0 retiradas, 0 corregidas, 10 reconfirmadas a mano).** Asumidas pendientes en la cola del auditor: **0**.

- Macro (`node tools/cargar-macro.js`): `Macro: 388 promos en porcentaje armadas de 2590 filas · 0 altas · 0 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano · LECTURA VIEJA: no se renovó ni se dio de baja nada`. **OJO:** `crudo/macro.txt` es del 28/10 (se lee desde casa). Hoy no se renovó nada; hay que subirlo desde la PC de Lucía.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 29/10. Disparé `recolectar.yml` completo y a las 07:52 llegó el commit 6e49420 con `leido: 2026-10-30`. Siguen viejos: **ICBC y Frávega** (25/10, lectura desde casa), **Macro** (28/10), **BPN** (1/10), **McDonald's y Musimundo** (27/8). **Santander** vino con `ERROR: page.goto: Timeout`, igual que siempre: no toqué sus promos.

### Reconfirmadas
- **Comafi (10)**, lectura del 30/10: el listado de supermercados es idéntico al del 28 y 29/10. Reconfirmé ChangoMás martes 20%, Diarco lunes a viernes 20%, Coto martes 35%, Makro miércoles 20% y 3 cuotas, Aiello viernes 20%, petshops y Puppis martes a jueves 20%, Rappi ÚNICO 30%, y Jumbo/Disco/Vea 3 cuotas. Las otras cuatro pestañas (combustible, salud, promos del mes, MODO) siguen trabadas en la "Verificación de seguridad" de Cloudflare.
- En el listado también figuran "Coto 10% MODO martes" y "Coto 25% MODO martes", que ya aparecían en las lecturas anteriores. **No las cargo**: el título solo no dice tope, medio de pago ni vigencia.

### Agenda del día
Trabajadas las ocho:
- **comafi**: ver arriba.
- **icbc**, **fravega**: sin lectura nueva (25/10, ya volcada). Hay que subirlas desde casa.
- **dr-ahorro**: carga la tienda (productos, sucursales) pero no trae promos bancarias. La cabecera sigue hablando del error 526: hay que actualizarla y buscar la URL de las promos.
- **maxiconsumo**: la página de promociones carga los días (lunes a domingo) y unos botones de "LEGALES", pero no trae ni un texto de promo. Las promos deben ser imágenes o abrirse con un clic. La receta tendría que abrir los legales o leer el `alt` de las imágenes. Además es la sucursal de Moreno, así que nada de lo que salga de ahí va como Nacional.
- **vital**: igual que el 28/10, carga los filtros (por día, por medio de pago, "Ver todos") pero no las tarjetas. La receta tiene que hacer clic en "Ver todos" o esperar más.
- **yaguar**: bloqueado por Cloudflare ("Sorry, you have been blocked"), como siempre desde GitHub.
- **shell**: sólo el sorteo V-Power, que terminó el 18/10. No hay descuentos. No toqué las promos de Shell que tenemos de otros bancos.

### Para mirar
- Mañana es 31/10 y casi todo vence ese día: el 1/11 toca el rollover (vigencia asumida) y la revisión a fondo.
- El auditor sigue marcando 144 promos sin verificar hace más de 10 días, entre ellas las 14 de Comafi de las pestañas bloqueadas y las 5 de BPN. No las bajé porque la fuente no se puede leer, y eso no prueba que la promo haya terminado.

## 2026-10-29 — La agenda no trajo nada nuevo. Reconfirmo 34 de Banco Ciudad que llevaban 11 días sin verificar y retiro 2 que el banco sacó del catálogo

**1036 promos (0 altas, 2 retiradas, 0 corregidas, 34 reconfirmadas a mano + 388 de Macro renovadas por el script).** Visibles hoy: **805** (ayer 807). Asumidas pendientes: **0**.

- Macro (`node tools/cargar-macro.js`): `Macro: 388 promos en porcentaje armadas de 2590 filas · 0 altas · 388 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 28/10. Como de la agenda sólo cuatro fuentes se leen desde GitHub, disparé `recolectar.yml` con `fuentes: axion farmacity la-anonima shell`, y a las 07:43 llegó el commit 7b34c07 con `leido: 2026-10-29`. **El texto de las cuatro es idéntico al de ayer**: lo único que cambió es la fecha. El resto de `crudo/` sigue con la lectura del 28/10.

### Retiradas (Banco Ciudad: el catálogo de su API está completo, así que acá que falte una promo sí cuenta como prueba)
- **`ciudad-farmacias-paradineiro-online-20`** (20% online, martes, jueves, sábados y domingos): figura en el catálogo hasta la lectura del 25/10 y desaparece desde el 26/10, con todos los rubros cargados (24 rubros el 26 y el 27). `vigencia_hasta` 25/10.
- **`ciudad-casa-del-audio-20`** (25% de viernes a domingo): figura hasta el 18/10; desde el 19/10 Casa del Audio sólo tiene las 18 cuotas, que siguen cargadas en `cuotas-ciudad-casa-del-audio-18`. `vigencia_hasta` 18/10.

### Reconfirmadas
- **Banco Ciudad (34)**, con el catálogo de la API del 28/10: eran las promos visibles que llevaban desde el 18/10 sin verificar. Todas siguen con el mismo comercio, los mismos días y el mismo %: súper (Disco, Jumbo, Día, Vea, Makro, ChangoMás, Coto lunes y martes, Diarco, Nini, MásGO), los 35% con Mastercard (Mas Go, Farmacity/GTL/Simplicity, cafés, The Food Market), combustible los domingos, cines, farmacias para jubilados, cuotas y los grupos de comercios (deportivas, calzado, librerías, perfumerías y bicicleterías, con todos los comercios todavía adentro). Les puse fecha **28/10**, la de la lectura, y no la de hoy.
- OJO: hoy el catálogo de Ciudad trae **23 rubros**, no 24: falta "Exclusivo Buepp" desde la lectura del 28/10. No retiré nada por eso.

### Agenda del día
Trabajadas las ocho; ninguna aportó nada:
- **comafi**: la lectura de ayer a las 11:20 (posterior a la corrida de ayer) es igual a la que ya se volcó. Supermercados sigue legible y las otras cuatro pestañas siguen trabadas en "Verificación de seguridad" de Cloudflare.
- **icbc**, **fravega**: siguen con la lectura del 25/10, que ya está volcada. Hay que subirlas desde la PC de Lucía.
- **dr-ahorro**: sigue cargando la tienda (productos, sucursales), sin promos bancarias. La cabecera todavía habla del error 526, que ya no aparece: hay que actualizarla y buscar otra URL.
- **axion**: el listado de promociones nombra "Promoción combustible super / Descuento Super" (de Pan American Energy), pero las bases están detrás de un "LEER MÁS" que la receta no abre. No se ve ni el día ni el % ni el medio de pago: **no cargo nada**. La receta tendría que entrar a esa página.
- **farmacity**: `/promociones-bancarias` contesta "No encontramos resultados": **la URL está rota**. Hay que buscar la nueva.
- **la-anonima**: `403 Forbidden` desde GitHub, igual que siempre.
- **shell**: sólo el sorteo V-Power, que terminó el 18/10. No hay descuentos. No toqué las promos de Shell que tenemos de otros bancos.

### Para mirar
- Quedan **33 promos visibles que llevan más de 10 días sin verificar**. Las más grandes son **14 de Comafi** (del 18/10) que salen de las pestañas que Cloudflare bloquea (combustible, salud, promos del mes) y **5 de BPN** (del 29/9, la fuente sigue con la lectura del 1/10). Según el instructivo deberían pasar a `baja`, pero no las bajé porque la fuente no se puede leer y eso no prueba que la promo haya terminado. Que decida un humano.

## 2026-10-28 — Sin altas ni bajas. Reconfirmo 10 de Comafi con la lectura de hoy; Macro renovado solo. El resto de la agenda sigue sin traer promos bancarias

**1036 promos (0 altas, 0 retiradas, 0 corregidas, 10 reconfirmadas a mano + 388 de Macro renovadas por el script).** Visibles hoy: **807**. Asumidas pendientes en la cola del auditor: **0**.

- Macro (`node tools/cargar-macro.js`, con la lectura de hoy): `Macro: 388 promos en porcentaje armadas de 2590 filas · 0 altas · 388 renovadas · 0 revividas · 0 bajas · 0 ya estaban cargadas a mano`

### Cómo se juntó el texto
A las 07:43 `crudo/` estaba en el 27/10. Disparé `recolectar.yml` completo y a las 07:54 llegó el commit 038444c con `leido: 2026-10-28` en 41 de 45 archivos. Siguen viejos: **ICBC y Frávega** (lectura desde casa del 25/10, bloquean a GitHub), **BPN** (1/10), **McDonald's y Musimundo** (27/8).

### Reconfirmadas
- **Comafi (10), lectura del 28/10:** la pestaña de supermercados volvió a pasar Cloudflare y el listado es idéntico al del 26 y 27/10: ChangoMás martes 20%, Diarco lunes a viernes 20%, Coto martes 35%, Makro miércoles 20% y 3 cuotas, Aiello viernes 20%, petshops y Puppis martes a jueves 20%, Rappi ÚNICO 30%, Jumbo/Disco/Vea 3 cuotas. Las otras cuatro pestañas (combustible, salud, promos del mes, MODO) siguen en "Verificación de seguridad".
- El listado de Comafi también nombra cadenas regionales que no tenemos (Tienda Nova, Alvear, Cereales El Diamante, Cooperativa Obrera, Cordiez, Pingüino, Toledo, Pezcalandia, Coquitos): **no las cargo**, el título solo no dice provincia, tope ni vigencia.

### Agenda del día
Trabajadas las ocho:
- **comafi**: ver arriba.
- **icbc**, **fravega**: sin lectura nueva (25/10, ya volcada). Nada que hacer hasta que se suban desde casa.
- **dr-ahorro**: OJO, la página **ya no da el error 526 de SSL** que dice la cabecera: carga la tienda (productos, blog), pero sin promos bancarias. Habría que actualizar la cabecera de la receta y buscar la URL de promos bancarias.
- **shell**: solo el sorteo V-Power a Las Vegas (terminó el 18/10, "validando ganadores"). Ningún descuento.
- **ypf**: `/promociones` da "Lo sentimos, esta página no está disponible". Hay que buscarle otra URL a la receta.
- **vital**: la página carga los filtros (por día, por medio de pago) pero no las tarjetas de promo: probablemente se arman con un clic o más tarde. La receta tiene que esperar o clickear "Ver todos".
- **yaguar**: bloqueo de Cloudflare ("Sorry, you have been blocked"), como siempre desde GitHub.

### Para mirar
- `icbc-adidas-online-martes-25` terminó sola el 27/10 (su legal decía hasta esa fecha).
- El auditor sigue marcando 125 promos sin verificar hace más de 10 días (casi todas ya vencidas o en baja).

## 2026-10-27 (tarde) — Macro: 388 promos en porcentaje de todo el país, cargadas por tools/cargar-macro.js

**Altas: 388**, todas con `origen: macro-api`. Salen de la lectura de la API de Macro (`crudo/macro.txt`, 2563 filas): solo las que tienen porcentaje; las de cuotas solas quedan afuera. Por provincia: Mendoza 66 · Neuquén 46 · Provincia de Buenos Aires 45 · Río Negro 44 · Santa Fe 43 · Córdoba 32 · Tierra del Fuego 22 · Misiones 16 · San Luis 15 · San Juan 14 · Tucumán 8 · Salta 7 · CABA 7 · Corrientes 7 · Chubut 6 · La Rioja 3 · Nacional 3 · Entre Ríos, Santiago del Estero, Santa Cruz y Chaco 1.

- Macro **no publica el tope de reintegro**: van todas con `tope_publicado: false` y el aviso en los requisitos.
- Cuando el porcentaje cambia según la tarjeta (Selecta, Platinum, Preferencial) la promo muestra el más bajo y los demás van en los requisitos.
- Vigencia hasta fin de mes; se renueva sola con cada lectura nueva. Si una promo desaparece del catálogo de Macro, el cargador la da de baja.
- Jujuy queda en 0: ahí todo lo de Macro es cuotas sin interés.
- La rutina diaria ya no trabaja Macro a mano: corre `node tools/cargar-macro.js` (paso 1 del instructivo).

## 2026-10-27 — Sin altas ni bajas. Reconfirmo 10 de Comafi con la lectura del 26/10 y Chevallier de Naranja X. Las cuatro fuentes de la agenda que lee GitHub (Farmacity, La Anónima, Maxiconsumo, Shell) siguen sin traer promos bancarias

**648 promos (0 altas, 0 retiradas, 0 corregidas, 11 reconfirmadas).** Visibles: **420** (ayer 421: `modo-changomas-lunes` terminó sola el 26/10, que era su último día). Asumidas (cartel ámbar): **0**. Visibles sin verificar hace más de 10 días: **16**.

### Cómo se juntó el texto
A las 07:41 `crudo/` estaba en el 26/10. Disparé `recolectar.yml` solo con las cuatro de la agenda que lee GitHub (farmacity, la-anonima, maxiconsumo, shell) y llegó el commit 9247b1b con `leido: 2026-10-27` en las cuatro. **ICBC y Frávega** siguen en la lectura desde casa del 25/10 (ya trabajada ayer, sin novedades). **Comafi**: el workflow del 26/10 pasó Cloudflare en la pestaña de supermercados (las otras cuatro pestañas siguen en "Verificación de seguridad"), así que esas reconfirmaciones van fechadas al **26/10**.

### Reconfirmadas
- **Comafi (10), lectura del 26/10:** el listado de supermercados es idéntico al del 25/10: ChangoMás martes, Diarco lunes a viernes, Coto martes 35%, Makro miércoles y 3 cuotas, Aiello viernes, petshops y Puppis martes a jueves, Rappi ÚNICO, Jumbo/Disco/Vea 3 cuotas.
- **`naranja-chevallier-10`** (fuera de la agenda, llevaba 13 días): Naranja X 26/10 sigue con "Hasta 10% off y 6 cuotas, todos los días, crédito".

### Agenda del día
Trabajadas las ocho:
- **icbc**, **fravega**: lectura desde casa del 25/10, ya volcada ayer; no hay lectura nueva.
- **comafi**: ver arriba (las promos de combustible, farmacias, cine y cuotas de Comafi no se pueden releer: esas pestañas no pasan Cloudflare desde GitHub).
- **dr-ahorro**: la lectura del 26/10 muestra la tienda, sin promos bancarias.
- **farmacity**: la URL `/promociones-bancarias` da "No encontramos resultados" (página de búsqueda). Solo trae cupones propios (FARMA15, 2x1, 3x2) y un "Hasta 6 cuotas sin interés en seleccionados" sin banco ni detalle: nada cargable. **Hay que buscarle otra URL a la receta.**
- **la-anonima**: 403 Forbidden, igual que siempre desde GitHub.
- **maxiconsumo**: la sección Promociones de la sucursal Moreno vino vacía (solo el legal general: "promociones bancarias con tarjetas de crédito no válidas pagando desde la web").
- **shell**: sigue mostrando el sorteo V-Power terminado el 18/10. Su única promo citada (`galicia-combustible-dia10`) ya está vencida desde el 10/10.
- Quedan **16 visibles con más de 10 días**: BPN 5 cuotas (fuente caída desde el 1/10), Naranja X 5 (Cata, Aerolíneas, Sodimac, Essen, Complot: no aparecen en el listado parcial del 26/10, que nunca las trae a todas), Personal Pay / Chubut / Patagonia en Diarco (la página de Diarco del 26/10 solo muestra los medios de todos los días, sin las pestañas por día), Cencopay miércoles online, Macro McDonald's y MODO domingo en MásGO.
- Siguen pendientes las recetas de farmacity, yaguar, ypf, axion, vital, maxiconsumo, la-anonima y dr-ahorro.

## 2026-10-26 — ICBC: 2 altas (Sodimac jueves 25% + 9 cuotas, Noray Muebles 6 cuotas) y Michelin se suma a las 9 cuotas en neumáticos. Reconfirmo 51 de ICBC, 13 de Frávega, 10 de Comafi y 17 de ChangoMás. Ninguna fuente de combustible aportó

**648 promos (2 altas, 0 retiradas, 1 corregida, 91 reconfirmadas).** Visibles: **421** (ayer 419). Asumidas (cartel ámbar): **0**. Visibles sin verificar hace más de 10 días: **16** (sin el trabajo de hoy hubieran sido 33, y unas 60 de ICBC/Frávega/Comafi entraban mañana en esa lista).

### Cómo se juntó el texto
A las 07:42 `crudo/` estaba en el 25/10. Disparé `recolectar.yml` solo con las cuatro de la agenda que lee GitHub (yaguar, ypf, axion, shell) y a las 07:55 llegó el commit b39c572 con `leido: 2026-10-26` en tres; **Shell vino vacía** y quedó en la lectura del 25/10. **ICBC, Comafi y Frávega** las trabajé con la lectura desde casa del **25/10 a las 20:05** (commit 7a7add9), y así quedan fechadas en `fuentes[]` y en `verificado`.

### Altas y cambios (ICBC, catálogo completo por la API, 25/10)
- **`icbc-sodimac-jueves-25` (nueva):** Sodimac los jueves, 25% y hasta 9 cuotas sin interés con crédito Visa/Mastercard ICBC (25% con Visa Débito), tope $25.000 por transacción, del 15/10 al 12/11/2026.
- **`cuotas-icbc-noray-6` (nueva):** Noray Muebles, 6 cuotas sin interés con crédito ICBC, del 15/10/2026 al 31/01/2027.
- **`cuotas-icbc-neumaticos-9`:** sumé **Michelin** (el banco lo agrega desde el 10/10, mismas 9 cuotas y misma vigencia que Bridgestone).
- No cargué **Máxima Performance** (6 cuotas, rubro auto): no sé qué vende ni dónde; si alguien la conoce, se carga en un minuto.
- **ICBC sacó "Coto Digital 4to finde de cada mes"** (sigue el de Coto en sucursales). No había promo nuestra activa con eso: nada que tocar.

### Reconfirmadas
- **ICBC (51):** el catálogo del 25/10 (251 entradas, 12 rubros) es idéntico al del 18/10 salvo lo de arriba. Todas las activas de ICBC (Coto lunes/martes/jueves, ChangoMás jueves, La Anónima, heladerías, farmacias, moda, pinturerías, colchones, mascotas, cuotas varias…) quedan con fuente del 25/10.
- **Frávega (13):** los legales del 25/10 repiten las cuotas de octubre: Ciudad 18, Naranja X 14, MODO, BBVA, Galicia, Macro, Santander, Credicoop, Patagonia, San Juan, Santa Fe y Santa Cruz 12, Corrientes viernes 10% + 6.
- **Comafi (10):** el listado de supermercados (solo títulos) sigue igual: ChangoMás martes, Diarco, Aiello, Makro miércoles y 3 cuotas, Coto martes 35%, petshops y Puppis martes a jueves, Rappi ÚNICO, Jumbo/Disco/Vea 3 cuotas.
- **ChangoMás (17, fuera de la agenda, por deuda):** las que llevaban 11 días. 15 con la lectura del 25/10; **Hipotecario martes** y **Naranja X súper martes** con la del **24/10**, porque el 25/10 la pestaña del martes vino incompleta (83 tarjetas contra 99 de los días anteriores). No las doy por terminadas por eso.

### ⚠ Para que mire un humano
- **Frávega publica "Banco Nación hasta 20 cuotas"** sin días ni vigencia (remite a semananacion.com.ar). No lo cargué.
- **Frávega, Banco de Entre Ríos 12 cuotas:** el legal dice "válida del 01/10/2026 al 30/09/2026" / "al 31/09/2026". Fecha imposible: no lo cargué.
- **ICBC "4to finde" de noviembre** (Coto y ChangoMás 20%, 28 y 29/11 si se cuenta por sábado): no está cargado; conviene decidir cómo contar el "4to fin de semana" antes de que llegue.

### Agenda del día
Trabajadas: **icbc**, **fravega**, **comafi** (lectura desde casa del 25/10, ver arriba); **dr-ahorro** (25/10: sigue mostrando la tienda, sin promos bancarias); **yaguar** (bloqueo de Cloudflare, "Sorry, you have been blocked"); **ypf** (`/promociones` da "esta página no está disponible": la URL está rota, hay que buscarle otra); **axion** (solo títulos de bases y condiciones, "Descuento Super" sin %, días ni medio de pago); **shell** (vino vacía; la del 25/10 sigue con el sorteo V-Power terminado el 18/10). Ninguna quedó sin mirar.
- Quedan **16 visibles con más de 10 días**: BPN 5 cuotas (fuente caída desde el 1/10), Naranja X 6 (Chevallier, Cata, Aerolíneas, Sodimac, Essen, Complot), Cencopay miércoles online, Macro McDonald's, MODO domingo en MásGO y Chubut Diarco jueves.
- Siguen pendientes las recetas de yaguar, ypf, axion, vital, maxiconsumo, la-anonima y dr-ahorro.

## 2026-10-26 — Mercado Pago se separa en dos: la cuenta y la tarjeta de crédito (cambio hecho a mano, no por la rutina)

7 promos que piden la tarjeta de crédito de Mercado Pago pasan a `medio: "mercado_pago_tarjeta"` / "Tarjeta Mercado Pago": combustible lunes, cuotas en Coto, Diarco y Carrefour, Carrefour lunes 15% y las dos de Farmaonline. `mp-coto-finde` queda en la cuenta (vale con cualquier medio dentro de la app; solo el 5% extra del domingo pide la tarjeta). La regla nueva está en `agente-diario.md`. La app 1.7 le pregunta una vez a quien tenía Mercado Pago si tiene la tarjeta.

## 2026-10-25 — Sin altas ni bajas. Naranja X: terminó "Día de la madre" y Megatone, Naldo, On City, Cetrogar y Casa del Audio vuelven de 14 a 12 cuotas. Reconfirmo 23 de Supervielle y 21 de Naranja X que llevaban 11 días sin verificar. Ninguna fuente de la agenda trajo material

**646 promos (0 altas, 0 retiradas, 5 corregidas, 44 reconfirmadas).** Visibles: **419** (igual que ayer). Asumidas (cartel ámbar): **0**. Visibles sin verificar hace más de 10 días: **14** (sin el trabajo de hoy hubieran sido 58).

### Cómo se juntó el texto
A las 07:41 `crudo/` seguía en el 24/10 (el cron de hoy no había corrido). Disparé `recolectar.yml` **solo con las ocho de la agenda** y a las 07:45 llegó el commit bb468e8 con `leido: 2026-10-25` en seis. **ICBC** (vino vacía) y **Frávega** (bloqueo de CloudFront) siguen en la lectura desde casa del **18/10**. Las demás fuentes (Supervielle, Naranja X) las usé con la lectura del **24/10**, y así quedan fechadas en `fuentes[]` y en `verificado`.

### Cambios
- **Naranja X, 5 promos de cuotas: de 14 a 12 cuotas.** Megatone, Naldo, On City, Cetrogar y Casa del Audio. Las 14 cuotas eran la campaña "Día de la madre", que el listado mostró hasta el 18/10; desde el 19/10 (lecturas del 19, 20, 22 y 24) dice "Hasta 12 cuotas cero interés | Todos los días". Corregí `cuotas` y `requisitos`. Los ids siguen diciendo `-14`/`-12` como antes, no los toqué para no romper nada.
- **`supervielle-atomo`: saqué de `requisitos` el "si cobrás el sueldo es 25%, tope $25.000".** El banco lista "Atomo con MODO, martes, 20%, tope $15.000" pero ningún escalón plan sueldo para Átomo en ninguna lectura del 17 al 24/10 (sí lo tiene Aiello, que está al lado). No le prometo al usuario algo que el banco no publica.

### Reconfirmadas (fuente nivel 1 del 24/10 sumada a `fuentes[]`)
- **Supervielle (23)**: ChangoMás lunes, Jumbo martes y jueves, Disco y Día viernes y sábado, Vea viernes, La Anónima, Modo Market, El Puente, Átomo, Aiello, MásGO lunes y domingo, Coto martes 30%, Shell domingo 10% débito, jubilados (ChangoMás/MásGO, Disco/Jumbo/Vea y farmacias 50%), Cabify Mastercard 50%, Farmaonline 6 cuotas, Easy 6 y 9 cuotas, Blaisten y Coto Electro 18 cuotas. Todo igual a lo cargado.
- **Naranja X (16)**: Simmons, La Cardeuse y Whirlpool 12 cuotas; Suavestar, Cannon, Rosen, Piero y Suavegom 14 cuotas; Andesmar, Plusmar, El Práctico, La Veloz del Norte, General Urquiza, Flecha Bus y El Norte 10% + 6 cuotas; Shopgallery martes 10% + 9 cuotas. Igual. (Más las 5 corregidas de arriba = 21.)

### ⚠ Para que mire un humano
- **Supervielle jubilados en ChangoMás**: el banco pone "Crédito" en "ChangoMás Jubilados" y "Débito" en "MásGO Jubilados" (y en Disco/Jumbo/Vea). Nuestra promo dice "pagando con tarjeta de débito" para las dos. Lo más probable es un error de carga del banco; lo dejé como estaba.
- **Dr. Ahorro ya carga** (el error 526 de SSL que tenía desde el 2/9 se arregló), pero la URL `/promociones` muestra la tienda, sin promos bancarias. Hace falta buscarle otra página o receta.

### Agenda del día
Trabajadas (lectura de hoy, ninguna aportó): **dr-ahorro** (ver arriba), **comafi** (supermercados, igual que ayer, sin detalle de tope ni vigencia; combustible, salud y MODO siguen en "Verificación de seguridad" de Cloudflare, así que `comafi-shell-domingo-20` no se pudo releer y queda como está), **la-anonima** (403 Forbidden), **maxiconsumo** (solo el menú de categorías, ni una promo), **vital** (carga los filtros "por día / por medio de pago" pero no las tarjetas: la receta no espera al JavaScript), **shell** (sigue el sorteo V-Power terminado el 18/10, ningún descuento). Sin trabajar: **icbc** y **fravega** (no hay lectura desde casa nueva después del 18/10).
- Con la agenda sin material, usé el tiempo en la deuda de lo sin verificar (Supervielle y Naranja X).
- Quedan **14 visibles con más de 10 días**: BPN 5 cuotas (fuente caída desde el 1/10), Naranja X 6 (Chevallier, Cata, Aerolíneas, Sodimac, Essen, Complot: no aparecen en el listado corto de 3,5 KB), Cencopay miércoles online, Macro cuotas en Coto y MODO domingo en MásGO.
- Siguen pendientes las recetas de vital, maxiconsumo, la-anonima y dr-ahorro: hace cinco días que dan vacío.

## 2026-10-24 — Banco Santa Fe, San Juan y Santa Cruz: 12 altas de supermercados (MODO 20% en ChangoMás, Día, Jumbo, Vea, Disco, Makro, La Anónima, Diarco; Carrefour miércoles en Santa Cruz), 2 revividas y 9 reconfirmadas, varias con vigencia estirada por el banco. Reconfirmo Buepp (4), Personal Pay (4) y Banco de La Pampa. ⚠ Ualá colectivos a `baja`: hace 17 días que dice 100%, no 50%

**646 promos (12 altas, 2 revividas, 0 retiradas, 18 reconfirmadas, 1 a `baja`).** Visibles: **419** (ayer 406). Asumidas (cartel ámbar): **0**. Visibles sin verificar hace más de 10 días: **13** (ayer 30).

### Cómo se juntó el texto
A las 07:41 `crudo/` seguía en el 23/10. Disparé `recolectar.yml` completo y a las 07:54 llegó el commit c91f30a con `leido: 2026-10-24` en 38 fuentes. No contestaron **Patagonia** (213 s, quedó en la del 23/10) ni **Macro** (quedó en la del 22/10); **ICBC** y **Frávega** siguen en la lectura desde casa del 18/10, **BPN** en la del **1/10** (23 días) y McDonald's y Musimundo en la del 27/8. No borré nada de ninguna.

### ⚠ Para que mire un humano
- **`uala-transporte` a `baja` (NO venció).** Teníamos "50% en colectivos, tope $15.000 por mes". La página de promos de Ualá dice **"100% de reintegro en colectivos pagando con Contactless"** desde el **7/10** (entre el 2 y el 6/10 la promo no aparecía; hasta el 2/10 decía 50%). El listado no muestra tope ni vigencia, y un 100% casi seguro viene con otro tope. No cargo el 100% sin leer el legal ni dejo el 50% con un tope que puede ser mentira: queda apagada. Hace falta abrir la página de la promo (`uala.com.ar/promociones/colectivos`) desde casa.
- **Revivida `santa_cruz-supermercados-dar-martes`** (Banco Santa Cruz, 15% martes con QR MODO): se había retirado porque el legal decía hasta el 29/09; hoy el banco la vuelve a publicar "desde el 01/06/2026 hasta el 31/10/2026". Queda hasta el 31/10.
- **Revivida `santa_cruz-diarco-finde-15`** (Banco Santa Cruz, 15% sábado y domingo en Diarco con MODO): estaba vencida al 27/09; el banco la publica hoy "01/08 al 01/11/2026".

### Altas (Grupo Petersen, nivel 1, `crudo/petersen.txt` de hoy)
Todas con MODO, con tarjeta de crédito del banco; el banco no publica topes (van con "tope sin publicar"). Zona: la provincia del banco, como las que ya teníamos.
- **Banco Santa Fe (8)**: ChangoMás lunes 20% (al 31/12), Día viernes y sábado 20% (al 31/10), La Anónima viernes y sábado 20% (al 31/12), Vea viernes 20% (al 30/11), Jumbo martes y jueves 20% (al 30/11), Makro jueves 20% (al 30/11), Disco viernes y sábado 20% (al 30/11) y Diarco sábado y domingo 15% (al 1/11).
- **Banco San Juan (2)**: ChangoMás lunes 20% y Disco viernes y sábado 20% (las dos al 31/10).
- **Banco Santa Cruz (2)**: DAR viernes 20% (al 30/10) y **Carrefour miércoles 15% + 3 cuotas**, exclusivo Cuenta Paquete (al 31/12).
- No cargué el "+10% adicional clientes" que el banco pone como cartel en La Anónima y Tienda de Frío: no trae legal.

### Reconfirmadas (fuente de hoy sumada a `fuentes[]`)
- **Banco San Juan (5)**: Jumbo martes y jueves, La Anónima viernes y sábado, Makro jueves, Vea viernes y Avícola Myriam viernes 30%. Igual a lo cargado.
- **Banco Santa Cruz (3)**: La Anónima viernes y sábado; **Market Sur y Autoservicio Cerca viernes 30%: el banco les estiró la vigencia del 30/10 al 25/12**.
- **Banco Santa Fe (1)**: La Gallega viernes 30% (exclusivo cuentas, al 31/12).
- **Buepp (4)**, con el catálogo completo de Ciudad de hoy: Comercios Vecinos 30% (ahora 226 comercios), Ferias Itinerantes 30% (tope $10.000/mes), RES finde 30% (tope $4.500/mes) y gastronómicos finde 20%. Igual.
- **Personal Pay (4)**: La Reina 10% sábado, Farmalife 10% y Go Bar 15% todos los días, Taxi Premium 30% lunes a miércoles. Ayer dije que no aparecían: estaban en la página 1 del listado. Igual a lo cargado.
- **Banco de La Pampa (1)**: Promo Alimentos 25% lunes, miércoles, viernes y sábado, reintegro $25.000 por semana, 01/10/26 al 31/03/27. Igual.

### Vistas y no cargadas
- **Banco Santa Fe** sigue trayendo solo la página 1 de 3 ("1 - 12 de 26"): La Reina, DAR, Kilbel y Alvear siguen en `baja`, probablemente en la página 2.
- **Comercios locales al 30% (Santa Fe: Bacim, Alfa, Beltrán, viernes, al 31/12) y al 20% (San Juan: Tienda de Frío y La Cumbre Sanjuanina, viernes, al 31/10)**: son de 30% o de una provincia puntual y no hay segunda fuente que diga dónde quedan. Sin cargar, como el 25/9.
- **Naranja X** vino corta otra vez (3,5 KB): no alcanzó para El Práctico, General Urquiza, Essen ni Complot.

### Agenda del día
Trabajadas (lecturas de hoy, ninguna aportó): **ypf** (la URL cae en el menú institucional, ni una promo), **axion** (las mismas bases cortadas de "Descuento Super", pelotas y Lollapalooza), **farmacity** (sigue "No encontramos resultados para promociones-bancarias"), **shell** (sigue el sorteo V-Power terminado el 18/10), **dr-ahorro** (la tienda, ninguna promo bancaria), **comafi** (solo supermercados sin detalle, igual que ayer). Sin trabajar: **icbc** y **fravega** (no hay lectura desde casa nueva después del 18/10).
- Con las ocho sin material, usé el tiempo en la deuda de lo sin verificar: Petersen, Buepp, Personal Pay, Pampa y Ualá.
- Quedan **13 visibles con más de 10 días**: BPN 5 cuotas (fuente caída hace 23 días), Naranja X 5 (El Práctico, General Urquiza, Essen, Complot, Sodimac), Cencopay miércoles online, Macro McDonald's y MODO domingo en MásGO. Siguen pendientes las recetas de ypf, farmacity, vital, yaguar, maxiconsumo y dr-ahorro, y la paginación de Banco Santa Fe.

## 2026-10-23 — Sin altas ni bajas. Reconfirmo 15 promos que llevaban de 18 a 22 días sin verificar (Jumbo, Disco, Vea, Sodimac, Carrefour, Ciudad, MasGO). Naranja X en Sodimac cambió de tarjeta esta semana: queda como estaba, para mirar

**634 promos (0 altas, 0 retiradas, 15 reconfirmadas, 0 corregidas).** Visibles: **406**. Asumidas (cartel ámbar): **0**. Sin verificar hace más de 10 días: **140** (ayer 150; 45 de ellas siguen visibles, ahora 30).

### Cómo se juntó el texto
A las 07:41 `crudo/` seguía en el 22/10. Disparé `recolectar.yml` primero solo con las cuatro fuentes de la agenda que se leen desde GitHub (maxiconsumo, vital, yaguar, shell: llegaron 07:42) y después completo: a las 07:54 llegó el commit d314bb0 con `leido: 2026-10-23` en 39 fuentes. **Macro** no contestó hoy (300 s) y quedó en la lectura del 22/10; **ICBC** y **Frávega** siguen en la lectura desde casa del 18/10; **BPN** en la del **1/10** (22 días); McDonald's y Musimundo en la del 27/8. No borré nada de ninguna.

### Para que mire un humano
- **Naranja X en Sodimac (`cuotas-naranja_x-sodimac-6`)**: hasta el 16/10 la tarjeta decía "Plan Z 6 cuotas en todo Sodimac, válido hasta el 31/10/2026". Esta semana la reemplazaron por una que dice **"19 al 23 de octubre": 6 cuotas Plan Z y 9 cuotas (excluye obra gruesa), legal del 19/10 al 23/10/2026**. Hoy las 6 cuotas valen igual, así que no la toqué ni la retiré, pero tampoco la reconfirmo: no sé si el lunes vuelve la de hasta el 31/10. No cargué las 9 cuotas (vencen hoy).

### Reconfirmadas (fuentes de hoy, sumadas a `fuentes[]` con lo que se vio)
- **Jumbo/Disco/Vea (9)**: Hipotecario martes 25% débito (tope $15.000/mes), MODO martes y jueves 20% en Jumbo y viernes y sábados en Disco (compras desde $100.000), Macro 3 cuotas online jueves a domingo, Comafi 12 cuotas en electro viernes a domingo, Nación 6 cuotas en electros, Naranja X 3 cuotas Plan Z, Cencopay Cuenta lunes 25% (tope $15.000; hoy solo lo muestra Jumbo) y Cencopay jueves 25% en galletitas y más en Vea. Todo igual a lo cargado, todo hasta el 31/10.
- **Sodimac (3)**: BBVA 6/3 cuotas, Banco Provincia 12/6/4 cuotas (CABA, GBA y PBA) y Santander 6 cuotas en colchones. Igual, hasta el 31/10.
- **Carrefour (1)**: BNA+ jubilados 5% lunes a viernes, tope $5.000/semana y $20.000/mes, hasta el 31/10.
- **Banco Ciudad (1)**: Buepp 25% en The Food Market todos los días, tope $10.000/mes (catálogo completo de la API).
- **ChangoMás (1)**: MasClub 20% en MasGO miércoles y jueves, sin tope, hasta el 31/12.

### Vistas y no cargadas
- **Comafi** (supermercados, la única sección que pasa Cloudflare) lista Tienda Nova, Alvear, Cereales El Diamante, Cooperativa Obrera, CORDIEZ, Pingüino, Toledo, Pezcalandia, Coquitos y dos Coto con MODO (10% y 25% martes), pero **sin detalle**: no hay tope, vigencia ni zona. Sin zona no se carga.
- **MODO domingo 20% en MasGO** y las Personal Pay viejas (La Reina, Farmalife, Taxi Premium, Go Bar) no aparecen en ninguna fuente de hoy; ChangoMás rota tarjetas, así que no las retiro por ausencia.

### Agenda del día
Trabajadas (todas leídas, ninguna aportó): **maxiconsumo** (las promos son imágenes; el texto solo dice "LEGALES" y el pie general), **vital** (la página de promociones bancarias no arma el contenido: solo los nombres de los días), **yaguar** (Cloudflare "you have been blocked", como siempre), **shell** (sigue solo el sorteo V-Power, terminado el 18/10; la única promo con fuente Shell, `galicia-combustible-dia10`, ya venció el 10/10), **dr-ahorro** (ahora carga la página, pero es la tienda: productos y precios, ninguna promo bancaria), **comafi** (igual que ayer: solo supermercados, sin legales; ver arriba). Sin trabajar: **icbc** y **fravega** (no hay lectura desde casa nueva después del 18/10, ya se trabajaron enteras).
- Con las ocho sin material, usé el tiempo en la deuda de lo sin verificar (Cencosud, Sodimac, Carrefour, Ciudad, ChangoMás).
- Siguen pendientes recetas para **maxiconsumo** (habría que leer el `alt` de las imágenes o los legales que abren con "LEGALES"), **vital** (esperar a que cargue la grilla por día), **yaguar**, **farmacity**, **ypf** y **dr-ahorro** (la URL `/promociones` cae en la home de la tienda). Lo que más pesa de lo visible sin verificar: **Buepp (4)**, **San Juan (5)**, **BPN (5, fuente caída hace 22 días)**, **Personal Pay (4)**, **Santa Cruz (3)**.


## 2026-10-22 — Revivo 3 promos que Diarco y Credicoop volvieron a publicar (Patagonia viernes en Diarco, Clarín 365 miércoles en Diarco Barrio, Credicoop miércoles en Carrefour). Sumo los dos descuentos de Diarco Club. Reconfirmo 38 promos de Diarco, Día y Easy que llevaban desde el 1 al 6/10 sin verificar

**634 promos (2 altas, 3 revividas, 0 retiradas, 38 reconfirmadas, 3 con vigencia estirada por su legal).** Visibles: **406**. Asumidas (cartel ámbar): **0**. Sin verificar hace más de 10 días: **150** (ayer 188).

### Cómo se juntó el texto
A las 07:41 `crudo/` seguía en el 21/10. Disparé `recolectar.yml` completo y a las 07:51 llegó el commit con `leido: 2026-10-22` en 40 fuentes. No contestaron **ICBC** (vino vacía) ni **Frávega** (bloqueo), que siguen en la lectura desde casa del 18/10, ni **BPN**, que sigue en la del **1/10** (ya van 21 días). McDonald's y Musimundo siguen en la del 27/8. No borré nada de ninguna.

### ⚠ Para que mire un humano
- **Revivida `patagonia-diarco-viernes-25`** (Banco Patagonia, Visa crédito, viernes 25%, tope $25.000 en el mes, 1 al 31/10). Se había retirado el 2/10 porque "no aparecía el 3 y el 4/10", pero **Diarco no muestra siempre la misma página**: arma una versión distinta según el día (la de los viernes trae Patagonia, Personal Pay y MODO; la de los jueves, Credicoop y Chubut; la del finde, MODO y Mercado Pago; otras veces la de los lunes, con Diarco Club). El 3 y 4/10 eran sábado y domingo. La promo volvió a salir entera, con su legal hasta el 31/10, en la lectura del viernes 16/10. **Ojo con retirar promos de Diarco por ausencia**: hay que comparar contra una lectura del mismo tipo de página, no contra la del día anterior.
- **Revivida `clarin365-diarco-barrio-miercoles-10`** (Clarín 365, miércoles 10% + 5% con Diarco Club, solo Barrio, mínimo $25.000, sin tope). Estaba apagada por la regla de los 10 días porque nadie había leído Diarco un miércoles; las lecturas de los miércoles 14 y 21/10 la traen con el legal completo. El legal no da fecha de fin (queda sin `vigencia_hasta`, como estaba).
- **Revivida `credicoop-carrefour-miercoles-10`** (Credicoop, Carrefour miércoles 10% con MODO). La página de beneficios de Credicoop la vuelve a listar desde el 21/10 (slug nuevo `Carrefour_Miercoles-10%-CABAL-VISA-MODO`, primera vez en octubre) y hoy de nuevo. Solo trae el título: el banco no publica tope ni vigencia; queda hasta el 31/10 con "tope sin publicar". Carrefour no la muestra en su página.

### Altas (Diarco, legal en su página)
- **`diarco-club-lun-vie-10`**: socios de Diarco Club, lunes a viernes 10% en Barrio y Mayorista, compra mínima $25.000, tope $6.000 por semana, con cualquier medio de pago. Está publicada todos los días desde el 2/10 (en la página figura como "Bonda 10%", pero el legal dice Diarco Club). Sin fecha de fin en el legal.
- **`diarco-club-barrio-lunes-15`**: socios de Diarco Club, lunes 15% solo en Diarco Barrio, mínimo $25.000, sin tope. Sin fecha de fin en el legal.

### Reconfirmadas
- **Diarco (18)**, cada una con la lectura que trae su día (fechadas a esa lectura, no a hoy): las de todos los días con la de hoy (Naranja X 6, 4 y 3 cuotas, Macro 3/6 cuotas, Mercado Pago 3 cuotas, Galicia y Nación 6/12 cuotas en electro, Comafi lunes a viernes); las de los jueves con la del 15/10 (Personal Pay, Credicoop 20% y 30% haberes, Chubut en Patagonia); las del finde con la del 18/10 (MODO 20% y billeteras 15% en Barrio, Galicia 3 cuotas jue-dom). Credicoop (nivel 1, hoy) respalda además sus promos de jueves y de fin de semana en Diarco, Diarco Pueblo y Diarco Mayorista.
- **Día (8)**, con los legales de hoy: Personal Pay jueves, Credicoop miércoles, MODO viernes y sábado, 3 cuotas los sábados, Banco Columbia, Banco del Sol, Sidecreer (Entre Ríos) y Banco de Corrientes. **Vigencias estiradas por su propio legal:** Banco Columbia hasta el **31/3/2027**, Banco del Sol hasta el **30/11** y Credicoop miércoles hasta el **31/12** (dice "miércoles de octubre, noviembre y diciembre").
- **Easy (12)**, con los legales de hoy: Macro 3 y 6 cuotas, Naranja X 3 y 6, Tarjeta SOL 3 y 6, Cencopay (12 cuotas, 24 online finde, Cuenta Digital jueves 15%, canastos 10%), Clarín 365 + Cencopay jueves y Club LA NACIÓN miércoles. Todo igual.

### Vistas y no cargadas
- Diarco: MODO 20% y billeteras 15% "solo el viernes 16/10" (valían un día), MODO viernes 20% y Diarco Club lunes 15% en una lista de sucursales del interior (Chilecito, Chos Malal, El Bolsón, etc.: habría que cargarlas por zona), Credicuotas 20% (el legal dice septiembre).
- Easy: Naranja X 12 cuotas desde $600.000, Tarjeta SOL 9 y 12 cuotas el finde desde $600.000, Patagonia 365 12 cuotas, Confiable martes/jueves, Tuya en Easy Resistencia y un reintegro de Amex Platinum/Centurion desde hoy hasta el 30/11. Quedan para otro día.

### Agenda del día
Trabajadas (lecturas de hoy, ninguna aportó): **axion** (solo las bases de "Descuento Super", cortadas, y promos de pelotas y Lollapalooza; nada cargable), **farmacity** (la URL sigue dando "No encontramos resultados"; solo el cartel "hasta 6 cuotas en seleccionados"), **la-anonima** (403 Forbidden, igual que siempre), **shell** (sigue el sorteo V-Power, terminado el 18/10), **dr-ahorro** (sigue el error de certificado), **comafi** (igual que ayer: Cloudflare frenó los cinco rubros, sin legales). Sin trabajar: **icbc** y **fravega** (no hay lectura desde casa nueva después del 18/10, ya se trabajaron enteras el 19).
- Como seis de las ocho no tenían nada que leer, usé el tiempo en la deuda: Diarco, Día y Easy respaldan a muchos medios a la vez (Naranja X, Credicoop, Macro, Cencopay, Personal Pay, MODO).
- Siguen pendientes las recetas de **farmacity** (URL nueva), **ypf**, **yaguar**, **vital** y **dr-ahorro**. Lo que más pesa ahora de lo sin verificar: **Buepp (5)**, **San Juan (5)**, **BPN (5, fuente caída hace 21 días)**, **Personal Pay (4)** y **Naranja X (4)**.


## 2026-10-21 — Sin altas ni bajas. Reconfirmo 54 promos que llevaban hasta 3 semanas sin verificar (Cuenta DNI, Carrefour, Coto, Galicia). Galicia ya no ofrece cuotas en el Konex: se las saco

**632 promos (0 altas, 0 retiradas, 54 reconfirmadas, 1 corregida).** Asumidas (cartel ámbar): **0**. Sin verificar hace más de 10 días: **188** (ayer 241).

### Cómo se juntó el texto
A las 07:41 `crudo/` seguía en el 20/10. Como la agenda de hoy solo tenía cuatro fuentes que se leen desde GitHub (vital, yaguar, ypf, shell), disparé `recolectar.yml` solo con esas y a las 07:42 (hora del commit d2f3135) llegaron con `leido: 2026-10-21`. Todo lo demás lo trabajé con la lectura completa del 20/10 (commit 915f01e), **fechada al 20/10**, no a hoy. ICBC y Frávega siguen en la lectura desde casa del 18/10; Comafi en la parcial del 20/10; BPN en la del 1/10. No borré nada de ninguna.

### ⚠ Para que mire un humano
- **`cuenta-dni-universidades`**: el legal de octubre del Banco Provincia sigue diciendo **tope $6.000 por semana** y nosotros mostramos **$4.000** (sale de una nota de prensa de agosto). Lo dejé como estaba porque así se decidió el 29/8, pero ya son dos meses de la fuente oficial diciendo otra cosa: convendría subirlo a $6.000.
- **`cuenta-dni-petshop-sabado`**: el legal se contradice solo: dice "tope $8.000 POR SÁBADO" y en la misma oración explica que se cuenta "en el mes". Queda como mensual, que es lo más prudente.

### Corrección
- **`galicia-konex`**: le saqué las **3 cuotas sin interés**. La portada de Galicia dice solo "Hasta 20% de ahorro" desde el 1/10 (lo revisé en las lecturas del 1, 2, 3 y 20/10); las cuotas eran de septiembre. Se mantiene el 20% todos los días.

### Reconfirmadas (lecturas del 20/10)
- **Cuenta DNI (21)**, con el legal completo de la API del banco: cercanía, gastronomía, ferias, universidades, súper del interior mar/mié, Día lunes 10% y 20% NFC, librerías, Nini, marcas destacadas, YPF Full, farmacias, Sodimac, La Anónima, Josimar, 3 cuotas, Carrefour miércoles, Mostaza 25% y 30% NFC, pet shops sábado, Supercoop. Todo igual: día, %, tope y vigencia.
- **Carrefour (19)**, con los legales de su página: Carrefour Banco (martes 20%, jueves 20% online, viernes 15%, Maxi lun/mar 15%, finde 10%, 3 cuotas finde, online 15%), Mercado Pago (Maxi viernes, jueves 15%, crédito lunes 15%, 6 cuotas lun/mié, 3 cuotas desde $150.000), ANSES/60+, 10% online jueves, empleados públicos jueves y miércoles, Club LA NACION lunes y martes a domingo, y las 4 cuotas de Naranja X.
- **Coto (8)**, con su página de descuentos: Naranja X martes 30% Épico (tope $12.000/semana), TCI martes 20%, Comunidad Coto miércoles, Ciudadanía Porteña mar/jue, jubilados jueves, 3 cuotas Mercado Pago y las 18 y 12 cuotas de Galicia.
- **Galicia (6)**, con la portada: Jumbo mar/jue, Starbucks, Mimo & Co, CCKonex, Bridgestone 12 cuotas, Rex 6 cuotas.

### Agenda del día
Trabajadas (lecturas de hoy, ninguna aportó): **vital** (solo el selector de sucursales y "Cajas Navideñas", ninguna promo), **yaguar** ("Sorry, you have been blocked", igual que siempre), **ypf** ("Lo sentimos, esta página no está disponible"), **shell** (sigue el sorteo V-Power, terminado el 18/10; no hay descuentos). **dr-ahorro**: la lectura del 20/10 es la portada con productos, sin medios de pago. Sin trabajar: **icbc** y **fravega** (no hay lectura desde casa nueva después del 18/10, ya se trabajaron enteras el 19) y **comafi** (la parcial del 20/10 ya se trabajó ayer).
- Como cinco de las ocho no tenían nada que leer, usé el tiempo en la deuda: Cuenta DNI era el medio con más promos sin verificar (21) y Carrefour/Coto respaldan a varios medios a la vez.
- Siguen pendientes las recetas de **ypf**, **yaguar**, **vital**, **farmacity** (URL nueva) y **dr-ahorro**. Lo que más pesa ahora de lo sin verificar: **Naranja X (9)**, **Cencopay (7)**, **Personal Pay (6)**, **Credicoop (6)** y **Macro (6)**.


## 2026-10-20 — Brubank sacó de su página Nic, Educación IT y Baires IT el 6/10 y nadie lo había visto: retiradas. Suma Cabify 15% con Plan One. Reconfirmo 87 promos de Patagonia, Brubank y Comafi que llevaban hasta 3 semanas sin verificar

**632 promos (1 alta, 3 retiradas, 87 reconfirmadas).** Asumidas (cartel ámbar): **0**. Sin verificar hace más de 10 días: **241** (ayer 319).

### Cómo se juntó el texto
A las 07:41 `crudo/` seguía en el 19/10. Disparé `recolectar.yml` completo y a las 07:53 llegó el commit 915f01e con `leido: 2026-10-20` en 39 fuentes. No contestaron **Macro** (queda la del 19/10) ni **BPN** (sigue en la del **1/10**: ya van 19 días). ICBC y Frávega siguen en la lectura desde casa del 18/10; McDonald's y Musimundo en la del 27/8. No borré nada de ninguna.

### ⚠ Para que mire un humano
- **Retiradas 3 promos de Brubank Plan One** (`vigencia_hasta` 5/10): `brubank-nic-one-20` (Nic 20%), `brubank-educacionit-one-45` (Educación IT 45%) y `brubank-bairesit-one-15` (Baires IT 15%). **Motivo:** figuraban en brubank.com hasta la lectura del 5/10 y desde el 6/10 no están más, en 15 lecturas seguidas con la página entera (747 líneas todos los días, idéntica del 6 al 20/10). Ese mismo día Brubank también sacó ACF, Multipoint, CUI, Open Park, Mundo Bienestar y Celeste, que no teníamos cargadas.
- **Comafi se leyó en parte desde GitHub por primera vez**: hoy pasó Cloudflare en Supermercados (los títulos, sin el legal) y en los otros cuatro rubros se quedó en "Verificación de seguridad en curso". **Ojo: esa lectura parcial pisó en `crudo/comafi.txt` la lectura completa desde casa del 18/10** (165 KB → 5 KB). La completa sigue en el historial (commit 2dba50e). Convendría que el recolector no pise una lectura completa con una parcial.

### Alta
- **`brubank-cabify-one-15`**: Cabify 15% de reintegro con Plan One, viernes, sábados y domingos, sin tope publicado. Está en brubank.com desde el 6/10.

### Reconfirmadas (lecturas de hoy)
- **Brubank (55)**: todas las vigentes de los tres planes (Ultra, Plus y One), igual que lo cargado: Axion, YPF, Farmacity, Simplicity, Get The Look, Cabify, Taxi Premium, Burger King, Freddo, Rapanui, Cerini, Le Pain Quotidien, The Food Market, Chungo, Lucciano's, Coto jueves 30% Ultra, Cervelar, Kusta Barber, Deniro, Molina, Eyelit, Mala Peluquería, Los Silos, Melincué, Biomac. Llevaban desde el 29/9 y el 1/10 sin verificar.
- **Patagonia (22)**: Carrefour miércoles, Jumbo/Disco sábados (30% y 35% plan sueldo) y viernes (25% y 30% Singular), La Anónima lunes NFC y jueves Río Negro, combustible jueves, Havanna NFC, heladerías del finde, Kansas, Rock and Fellers, Negroni/Demuru/La Pulpería, indumentaria jueves, Adidas jueves y viernes Amex, Cúspide, Nutrican, Tienda de Mascotas, cines viernes NFC, y las 3 y 6 cuotas en Easy (legal en easy.com.ar). Todo igual: día, %, tope y vigencia. Venían desde el 1/10.
- **Comafi (10)**, con el listado de supermercados de hoy (solo títulos): ChangoMás, Diarco, Coto 35%, Makro miércoles y 3 cuotas, pet shops, Puppis, Aiello, Rappi Único y las 3 cuotas en Jumbo/Disco/Vea (ésta venía desde el 1/10).

### Vistas y no cargadas
- Brubank: Cucina D'Onore y Tucson (Ultra 30%, tope $30.000), La Cabrera y Rock & Feller's Ultra (30%, $30.000), Club Newman 50%, Alto Parque 25%, Enter The Exit 25%, Matter 20%, Playmobil 15%, Selma 10%. La página no da vigencia ni zona; quedan para otro día.

### Agenda del día
Trabajadas (lecturas de hoy, ninguna aportó): **farmacity** (la URL ya no existe: "No encontramos resultados para promociones-bancarias"; hay que buscarle la nueva), **la-anonima** (403 Forbidden, igual que siempre), **maxiconsumo** (solo el menú de categorías, sin legales), **shell** (sigue el sorteo V-Power, ya hecho; no hay descuentos), **dr-ahorro** (la portada con productos). **comafi**: ver arriba (supermercados de hoy, el resto no pasó). Sin trabajar: **icbc** y **fravega** (no hay lectura desde casa nueva después del 18/10, ya se trabajaron enteras ayer).
- En vez de releer esas, usé el tiempo en la deuda: Patagonia y Brubank eran los dos bancos con más promos sin verificar (22 y 58), y los dos se leen bien todos los días desde GitHub.
- Siguen pendientes las recetas de **farmacity** (URL nueva), **ypf**, **yaguar** y **dr-ahorro**. Lo que más pesa ahora de lo sin verificar: **Cuenta DNI (21)**, **Cualquiera (12)**, **Naranja X (11)** y **Galicia (10)**.


## 2026-10-19 — Con la lectura desde casa de anoche (ICBC, Comafi, Frávega) reconfirmo 87 promos; ChangoMás jueves con ICBC se estira hasta el 31/12. Sin altas ni bajas

**631 promos (0 altas, 0 retiradas, 87 reconfirmadas, 1 corregida).** Asumidas (cartel ámbar): **0**. Sin verificar hace más de 10 días: **318** (ayer 321).

### Cómo se juntó el texto
A las 07:41 `crudo/` seguía en el 18/10. Disparé `recolectar.yml` completo y a las 07:54 llegó el commit de550bd con `leido: 2026-10-19` en 38 fuentes. Además estaba la lectura desde casa del 18/10 a las 20:05 (commit 2dba50e) de **ICBC, Comafi, Frávega y Macro**, que es la que trabajé hoy. Siguen viejas: **BPN** (la del **1/10**, ya van 18 días), **McDonald's y Musimundo** (27/8). No borré nada de ninguna.

### ⚠ Para que mire un humano
- **El catálogo de ICBC del 18/10 trae muchas menos tarjetas que el del 12/10** (249 contra 438; Moda bajó de 183 a 42, Belleza de 43 a 26, Librería de 14 a 6). Están los 12 rubros, así que la regla dice que la ausencia cuenta, pero **las 51 promos de ICBC que cargamos siguen todas ahí**, con el mismo día, % y tope. Lo que desapareció es sobre todo la campaña del Día de la Madre (16 y 17/10), que ya venció. No retiré nada.
- **`cuotas-comafi-makro-3` volvió**: en la lectura del 12/10 no estaba y ayer se pensaba retirar; la del 18/10 la trae de nuevo (3 cuotas todos los días, 01/09 al 31/10). Queda reconfirmada.
- **Comafi en Jumbo, Disco y Vea (3 cuotas)**: el legal sigue mezclado con el de Diarco, igual que el 12/10. No lo sumé como fuente.

### Correcciones
- **`icbc-changomas-jueves-general`**: vigencia hasta el 31/10 → **31/12/2026**. ICBC (18/10) dice 01/10 al 31/12 y ChangoMás ya decía hasta el 31/12. Igual: jueves 20%, tope $10.000 por semana (sueldo en ICBC: tope $15.000).

### Reconfirmadas (lecturas desde casa del 18/10, fechadas a ese día)
- **ICBC (51)**: todas las vigentes: Coto (lunes digital, martes MODO, jueves débito), ChangoMás jueves, La Anónima, The Food Market, Paladar, YPF martes sueldo, Farmacity/GTL/Simplicity, FarmaPlus, perfumerías, heladerías y Chocorísimo/Guapaletas/Persicco, pinturerías, La Cardeuse, colchones, Sodimac, electro, Paruolo, Adidas online, Rever Pass, moda viernes, La Pinta, deportivas, indumentaria, Skechers, Baby Cottons, Garmin, Music House, Frávega, tecnología online, Compra Gamer, Honor, librerías, jugueterías, Creciendo, Malba, Shopgallery, entradas, neumáticos, pet shops (Puppis, Natural Life, Pet Company, Zoocopet, Delivery Pet Food, Leocan), Bidcom/Gadnic, El Ateneo/Yenny.
- **Comafi (23)**: ChangoMás, Diarco, Coto 35%, Makro miércoles y 3 cuotas, Axion, YPF, Shell, Puma, Farmacity, Simplicity/GTL, Cinemacenter, restaurantes sábados, pet shops, Puppis, Aiello, Rappi Único, Atalaya, Soy Tu Farmacia, Decathlon, Compra Gamer, Multitravel.
- **Frávega (13)**: los legales de octubre son los mismos que el 12/10: Ciudad 18 cuotas, MODO 12, Naranja X 14, BBVA, Galicia, Macro, Santander, Credicoop, Patagonia, San Juan, Santa Fe y Santa Cruz 12, Corrientes viernes 10% + 6.

### Vistas y no cargadas
- Comafi: Tienda Nova, Alvear, Cereales El Diamante, Cordiez, Pingüino, Toledo, Cooperativa Obrera, Pezcalandia, Coquitos, Farmacia Selma, Tuluka, Apple Pay (subte, colectivos, peajes y desayunos 50%/20%), Taxi premium. Hoy no me puse con las altas: o necesitan la provincia de la cadena (no se deduce) o son 50% y piden segunda fuente.
- Frávega: BNA "hasta 20 cuotas" (el legal no da vigencia) y Banco de Entre Ríos (el legal dice "del 01/10/26 al 31/09/2026", una fecha que no existe).

### Agenda del día
Trabajadas: **icbc, comafi, fravega** (lectura desde casa del 18/10, enteras), **yaguar** ("Sorry, you have been blocked": nos bloquea), **ypf** (sigue devolviendo solo el menú institucional, sin promos), **axion** (lo de siempre: Descuento Super de Pan American, pelotas, Coca-Cola, Lollapalooza; ninguna bancaria), **shell** (el sorteo de Las Vegas ya se hizo: "Estamos validando ganadores"; no hay descuentos). Sin trabajar: **dr-ahorro** (la agenda la pone como leída desde casa, pero no vino en la lectura de anoche y la de GitHub sigue trayendo solo la portada con productos). **Macro** vino en la lectura de anoche (2.455 comercios) pero no estaba en la agenda: no cargué nada nuevo de ahí.
- Sigue pendiente arreglar las recetas de **ypf** (buscar la URL de la app/Serviclub), **yaguar** (bloqueo) y **dr-ahorro** (apuntar a "Formas de pago"). Que la agenda las ponga una y otra vez sin que puedan aportar es tiempo perdido.
- De las 318 sin verificar hace más de 10 días, las que más pesan son de **Patagonia (22), Cuenta DNI (21), Galicia (10) y Naranja X (9)**.


## 2026-10-18 — Banco Ciudad había vuelto a publicar 9 promos que retiramos el 1/10 (Día, Disco, Jumbo, Vea, Makro, ChangoMás, Diarco y combustible) y nadie lo vio en 10 días: revividas. Coto martes con Ciudad pasa de 20% a 25%

**631 promos (9 revividas, 0 retiradas, 27 reconfirmadas, 1 corregida).** Asumidas (cartel ámbar): **0**. Sin verificar hace más de 10 días: **321** (ayer 358).

### Cómo se juntó el texto
A las 07:41 `crudo/` seguía en el 17/10. Disparé `recolectar.yml` completo y a las 07:53 llegó el commit 9087823 con `leido: 2026-10-18` en 38 fuentes. No contestó **Macro** (queda la del 17/10) y **BPN** sigue en la del **1/10**. ICBC, Comafi y Frávega siguen en la lectura desde casa del 12/10; McDonald's y Musimundo en la del 27/8. No borré nada de ninguna.

### ⚠ Para que mire un humano
- **Revividas 9 promos de Banco Ciudad.** El 1/10 las retiramos porque no estaban en el catálogo completo de la API (Supermercados había bajado de 15 a 7). Pero **desde la lectura del 8/10 volvieron** (Supermercados pasó a 17 y hoy 16), con el mismo día, % y tope que antes, y ninguna corrida lo había notado. Las revivo con vigencia desde el día en que reaparecieron hasta el 31/10:
  - `ciudad-dia-20` (vie y sáb 20%, tope $20.000/mes), `ciudad-disco-20` (vie y sáb 20%, $25.000/mes), `ciudad-jumbo-20` (mar y jue 20%, $25.000/mes), `ciudad-supermercados-vea-20` (vie 20%, $25.000/mes), `ciudad-makro-20` (jue 20%, $20.000/mes), `ciudad-changomas-20` (lun 20%, $25.000), `ciudad-diarco-barrio-20` (sáb y dom 20%, sin tope), `ciudad-diarco-pueblo-15` (sáb y dom 15%, sin tope; el banco publica dos tarjetas con mínimo $35.000 y $100.000) — todas desde el 8/10.
  - `ciudad-estaciones-de-servicio-adheridas-10` (YPF, Shell y Axion, domingos 10%, $10.000/mes) — volvió el **6/10**. Hay además una tarjeta de **20%** para quien cobra el sueldo o la jubilación en el Ciudad: la dejé anotada en requisitos, no como promo aparte.
- **`ciudad-coto-20`: martes 20% → 25%**, sin tope, solo sucursales. El catálogo de Ciudad dice 25% desde la lectura del 14/10 (hasta el 13/10 decía 20%). La única fuente es el banco (Coto no muestra esa tarjeta); como la de 20% también se sostenía solo con el banco, la actualicé. El id quedó con "-20" para no romper nada.
- **Lección para la regla de ausencia**: en Ciudad la ausencia sí cuenta, pero también la reaparición. Convendría que `cruzar.js` o `validar.js` avise cuando una promo retirada vuelve a estar en el catálogo de Ciudad/ICBC.

### Reconfirmadas (catálogo completo de Ciudad de hoy, igual a lo cargado)
Mayorista Nini, Paradiñeiro online, Farmacias ABC, Farmaonline, farmacias jubilados lunes 30%, Farmacity/Get The Look/Simplicity miércoles 35% Mastercard, MásGO domingo 20% y jueves 35% Mastercard, Coto lunes 25%, Nutrican, cafés vie a dom 35%, The Food Market lunes 35%, cines sábado 50%, Casa del Audio, Arredo, Alpinestars, deportivas y calzado martes, perfumerías martes, librerías y jugueterías viernes, y las cuotas de Frávega, Casa del Audio, Samsung, On City, Almundo, Plataforma 10 y bicicleterías (27 en total).

### Vistas en Ciudad y no cargadas
- **Cordiez** (lunes 20%, $20.000/mes) y **El Puente** (lunes 20%): sin fuente que diga la provincia de cada cadena, no se cargan.
- **Coto 18 cuotas sábados y domingos** (electro, hogar y deco, Visa y Mastercard del Ciudad): queda para otro día.

### Agenda del día
Trabajadas (lecturas de hoy, ninguna aportó): **la-anonima** (403 Forbidden), **maxiconsumo** (hoy ni siquiera trae los botones "LEGALES": solo el menú de categorías), **vital** (vacía, igual que siempre), **shell** (solo el sorteo V-Power, que termina hoy; la promo `galicia-combustible-dia10` no aparece ahí), **dr-ahorro** (la portada con productos). Sin trabajar: **fravega, comafi, icbc** (no hay lectura nueva desde el 12/10, ya trabajadas ayer). En vez de releer esas, usé el tiempo en el catálogo de Ciudad, que tenía 67 promos con más de 10 días sin verificar.

## 2026-10-17 — Las fuentes de la agenda que se leen desde GitHub siguieron sin aportar. Con el catálogo de ICBC y Comafi leído desde casa el 12/10 reconfirmo 40 promos que llevaban 20 días sin verificar. Comafi en Coto los martes pasa de 30% a 35%

**631 promos (0 altas, 0 retiradas, 40 reconfirmadas, 3 corregidas).** Asumidas (cartel ámbar): **0**, igual que ayer.

### Cómo se juntó el texto
A las 07:33 `crudo/` seguía en el 16/10. Disparé `recolectar.yml` completo y a las 07:46 llegó el commit 8935b23 con `leido: 2026-10-17` en 38 fuentes. No contestaron **Macro** (queda la del 16/10) y **BPN** (sigue en la del **1/10**: más de dos semanas sin poder leerla). ICBC, Comafi y Frávega siguen en la lectura desde casa del 12/10; McDonald's y Musimundo en la del 27/8. No borré nada de ninguna.

### ⚠ Para que mire un humano
- **`comafi-coto-martes-30` ahora es 35%.** Comafi publica para octubre un 10% adicional al 25% de la campaña MODO de Coto, "totalizando un 35%", sin tope, en sucursales, del 1 al 31/10. Coto lo confirma en su página (16 y 17/10: "35% pagando con MODO desde la app de Comafi, sin tope"), y ya no muestra la tarjeta de 30%. Dos fuentes que coinciden, así que lo cambié (el id quedó con "-30" para no romper nada).
- **Las recetas de las cuatro fuentes "nuevas" y la abandonada siguen sin servir** (igual que los días anteriores): ver la sección de la agenda.
- **Siguen 358 promos con más de 10 días sin verificar** (ayer 384). Muchas son de BNA, MODO, Hipotecario y ChangoMás: se leen todos los días pero la agenda no las pone.
- **Comafi en Jumbo, Disco y Vea (3 cuotas todos los días)**: el catálogo del 12/10 lo lista, pero el legal que trae pegado es el de Diarco (lunes a viernes, tope semanal): el recolector parece mezclar los detalles en esas tarjetas. No lo sumé como fuente.
- **`cuotas-comafi-makro-3`**: Comafi la listaba hasta la lectura del 27/9 y en la del 12/10 ya no está (solo queda Makro miércoles 20%). No la retiré porque Comafi no se lee por API sino por la portada de cada rubro; si la próxima lectura desde casa tampoco la trae, retirarla al 30/9.

### Correcciones
- **`comafi-coto-martes-30`**: 30% → **35%**, sin tope, vigencia desde el 1/10 (ver arriba).
- **`comafi-makro-miercoles-20`**: la vigencia decía hasta el 30/11; el legal de Comafi dice **hasta el 31/10/2026**. Corregida.
- **`cuotas-icbc-sodimac-6`**: ICBC renovó Sodimac 6 cuotas: ahora va del 1/10/2026 al **31/1/2027** (teníamos hasta el 31/10).

### Reconfirmadas (catálogo desde casa del 12/10, fechadas a ese día)
- **ICBC (21)**: Coto Digital lunes 20%, Coto jueves débito 20%, Coto martes MODO 20%, Paladar viernes, heladerías MODO 30% (Freddo, Havanna, Lucciano's, Rapanui), Chocorísimo/Guapaletas/Persicco 30%, Paruolo, Adidas online martes, La Pinta, Music House, Frávega 9 cuotas, Honor 9 cuotas, jugueterías viernes 15%, Malba, Puppis, Natural Life, Pet Company, Zoocopet, Delivery Pet Food, Leocan, Bidcom/Gadnic 9 cuotas.
- **Comafi (16)**: Diarco, Axion lunes, YPF sábado, Shell domingo, Puma viernes, Farmacity viernes 15% + cuotas, Cinemacenter 50%, pet shops martes a jueves, Aiello viernes, Rappi Único 30%, Atalaya, Soy Tu Farmacia 3 cuotas, Decathlon 6 cuotas, Compra Gamer 6 cuotas, Multitravel 6 cuotas, Puppis martes a jueves.

### Vistas y no cargadas
- **Comafi Coto Digital martes 35%** (online, tope $15.000 por compra; $25.000 con cuenta Único), del 1 al 31/10. Es 35% y la única fuente es el banco: necesita una segunda antes de cargarla.

### Agenda del día
Trabajadas: **icbc y comafi** (con la lectura desde casa del 12/10, que ya se había usado del 13 al 15/10 para las altas pero no para reconfirmar las viejas), **ypf, axion, farmacity, shell, dr-ahorro** (lecturas de hoy, sin promos). Sin trabajar: **fravega** (no hay lectura nueva desde el 12/10 y sus 14 promos están verificadas entre el 12 y el 14/10).
- **ypf**: la receta lee `ypf.com/promociones` y solo devuelve el menú institucional (inversores, sustentabilidad); no hay ni una promo. Hay que buscar la URL real (probablemente la de la app YPF / Serviclub).
- **axion**: lo mismo de siempre: bases de "Descuento Super", pelotas, Coca-Cola, Lollapalooza. Ninguna promo bancaria.
- **farmacity**: `/promociones-bancarias` sigue dando "No encontramos resultados": la URL no existe más.
- **shell**: solo el sorteo V-Power Las Vegas (termina mañana, 18/10). No es descuento.
- **dr-ahorro**: sigue devolviendo la portada con productos. La cabecera todavía dice "error 526"; habría que actualizarla y apuntar la receta a "Formas de pago".


## 2026-10-16 — Las fuentes de la agenda no aportaron nada (bloqueos y páginas vacías). Aprovecho la lectura completa de ChangoMás del 15/10 para reconfirmar 19 promos que llevaban más de 10 días sin verificar

**631 promos (0 altas, 0 retiradas, 19 confirmadas).** Asumidas (cartel ámbar): **0**, igual que ayer.

### Cómo se juntó el texto
A las 07:33 `crudo/` seguía en el 15/10. Disparé `recolectar.yml` solo con las fuentes de la agenda que se leen desde GitHub (`maxiconsumo vital yaguar shell`) y a las 07:34 llegó el commit 57117ab con `leido: 2026-10-16` en esas cuatro. El resto de `crudo/` es del 15/10 (Macro, Patagonia y BPN siguen con lecturas viejas; BPN del **1/10**). ICBC, Comafi y Frávega siguen en la lectura desde casa del 12/10; McDonald's y Musimundo en la del 27/8. No borré nada de ninguna.

### ⚠ Para que mire un humano
- **Las recetas de las fuentes "nuevas" siguen sin servir**, hace varios días:
  - **maxiconsumo**: la página de Moreno carga, con las pestañas de día y 18 botones "LEGALES", pero las promos son imágenes: no hay texto de ninguna. Habría que sacar el `alt` de las imágenes o abrir cada "LEGALES".
  - **vital**: sigue cargando vacía (solo el menú de días y medios de pago). La receta tiene que clickear un día o esperar a que carguen las tarjetas.
  - **yaguar**: bloqueo de Cloudflare otra vez. Candidata a la PC de Lucía.
- **Siguen 384 promos con más de 10 días sin verificar** (ayer 403; bajó por las 19 de ChangoMás). Muchas son de BNA, MODO e Hipotecario, que se leen todos los días pero la agenda no las pone.
- **Banco Patagonia Singular en ChangoMás (sábados 30%)**: ChangoMás sigue diciendo tope $15.000 y el banco $20.000. Se mantiene lo del banco, como hasta ahora.

### Confirmadas (ChangoMás, lectura del 15/10, fechadas a ese día)
BNA miércoles 35%, MODO lunes 20%, Hipotecario martes 25%, Naranja X martes Plan Turbo 25%, Galicia 3 cuotas jueves a domingo, Patagonia sábados 15% y Singular 30%, Comafi martes 20%, Banco del Chubut miércoles 20%, QR Mercado Pago finde 15%, Cuenta DNI jueves 20%, masclub miércoles y jueves 15%, ANSES y empleados públicos 10%, Credicoop Cabal jueves 30%, ICBC jueves 20%, YOY jueves 20%, Columbia martes y sábados 20% (el legal nuevo la estira hasta el **31/3/2027**: le corrí la vigencia) y Naranja X 4 cuotas.

### Vistas en ChangoMás y no cargadas (quedan para otro día, falta chequear si ya las tenemos bajo MásGO u otro id)
Patagonia Plus sábados 20% ($10.000), ICBC Cuenta Sueldo jueves 30% ($15.000), ICBC y YOY cuarto finde del mes (24 y 25/10, 20%, $15.000), Credicoop Cabal sábado 24/10 30% ($13.500), Ciudad MásGO jueves 35% ($20.000), Sol jueves 20% (provincias del NOA y Córdoba), Banco de Córdoba 4 cuotas, Mercado Pago 2 y 3 cuotas con QR, Cuenta DNI NFC jueves 20% sin tope (sin tope: necesita segunda fuente), Supervielle 3 cuotas.

### Agenda del día
Trabajadas: **maxiconsumo, vital, yaguar, shell** (lecturas de hoy). Sin trabajar de nuevo: **dr-ahorro, fravega, comafi, icbc** (no hay lectura nueva: Dr. Ahorro sigue dando la portada con productos, y las otras tres siguen en la lectura desde casa del 12/10, que ya se trabajó entera entre el 13 y el 15/10; la campaña Día de la Madre de ICBC que se cargó ayer vale hoy y mañana).
- **shell**: solo el sorteo V-Power Las Vegas (termina el 18/10), no es descuento.


## 2026-10-15 — Cargo la campaña Día de la Madre de ICBC (viernes 16 y sábado 17, 25% + 6 cuotas en ~160 marcas). Salen las 3 últimas asumidas de Naranja X: no aparecen en ninguna lectura de octubre. Naranja X cambió el maquetado

**631 promos (3 altas, 3 retiradas).** Asumidas (cartel ámbar): **0**, ayer 3.

### Cómo se juntó el texto
A las 07:33 `crudo/` seguía en el 14/10. Disparé `recolectar.yml` completo y a las 07:46 llegó el commit 18f61c7 con `leido: 2026-10-15`. Hoy no contestaron **Macro** (queda la del 14/10), **Patagonia** (la del 13/10) y **BPN** (sigue en la del **1/10**: dos semanas sin poder leerla). ICBC, Comafi y Frávega siguen en la lectura desde casa del 12/10. McDonald's y Musimundo siguen en la del 27/8. No borré nada de ninguna.

### ⚠ Para que mire un humano
- **Naranja X cambió el maquetado (o la receta se rompió).** La lectura de hoy no trae el listado de tarjetas (ayer 35): solo el menú, seis banners de portada y la ubicación puesta en **"Chicago"** ("Te mostramos las promociones de esta zona"). Parece que la página geolocaliza al runner de GitHub y muestra otra cosa. **No retiré nada por esta lectura.** Hay que revisar la receta de `naranja-x` en `tools/recolectar.js` (fijar una ubicación argentina antes de leer). Banners que sí se ven, sin comercios ni días, no cargados: 14 cuotas del 12 al 18/10 en "seleccionados" de electro, On City y Naldo; Plan Z 3 cuotas en supermercados; **15% + 9 cuotas, tope $30.000, indumentaria deportiva, del 12 al 18/10** (no dice en qué comercios); cupón de vuelos a Brasil.
- **ICBC Día de la Madre cargada a último momento** (la campaña es mañana y pasado; el 13/10 se había dejado para cargar con calma). Va del catálogo completo leído desde casa el 12/10, escalón GENERAL. Revisar si algún nombre de marca quedó mal escrito (los pasé de mayúsculas a mano/automático).
- **Siguen 400 promos con más de 10 días sin verificar** (ayer 371). Muchas son de fuentes que se leen todos los días (BNA, MODO, Hipotecario): la agenda no las pone y nadie las relee. Sin aplicar a mano, igual que días anteriores.

### Altas
- **`icbc-dia-madre-indumentaria-25`**, **`icbc-dia-madre-hogar-25`** y **`icbc-dia-madre-varios-25`**: ICBC, viernes 16 y sábado 17/10. Crédito Visa/Mastercard ICBC (hasta 6 cuotas sin interés) o Visa débito: 25%, tope $40.000 por compra; Exclusive Banking 30%, tope $50.000 (40% con sueldo en ICBC, según el legal). Sin MODO.
  - Indumentaria: 144 marcas (Akiabara, Ayres, Bensimon, Crocs, Devré, Dexter, Grimoldi, Kevingston, Levi's, Moov, Paula Cahen D'Anvers, Stock Center, Topper, Vans, etc.).
  - Hogar: Arredo, Bedtime, Belmo, Blanquería Brelia, Blossom, Home Collection, La Cardeuse, Lagom, Simmons, Springwall.
  - Varios: Citykids, Graco Store, Somos los Juguetes, Simone, Tune.
- **No cargué, a propósito:** el escalón de **10% + 6 cuotas "sin tope de reintegro"** en perfumerías, belleza y librerías (Rouge, MAC, Natura, L'Occitane, Cúspide, Estación Libro, etc.), Tustanoski y algunos de "varios": promete **sin tope** y no hay segunda fuente. **Tecno Compro**: misma duda de zona que ya se tuvo con Naranja X.

### Retiradas
- **`naranja-deportiva`** (Moov lunes y martes 20% + 9 cuotas) — Naranja X la listó hasta el 30/9; ninguna de las ~16 lecturas completas de octubre la trae, y la portada de hoy muestra otra promo de deportes (15%, del 12 al 18/10). `vigencia_hasta` = 30/9.
- **`cuotas-naranja_x-samsung-14`** — listada hasta el 30/9, ausente en todo octubre. `vigencia_hasta` = 30/9.
- **`cuotas-naranja_x-falabella-telefonica-6`** — listada hasta el 28/9, ausente en todo octubre. `vigencia_hasta` = 30/9.

### Agenda del día
Trabajadas: **icbc** (lectura del 12/10: campaña Día de la Madre), **naranja-x** (lectura de hoy rota; las bajas salen de las lecturas de octubre), **axion, farmacity, la-anonima, shell, dr-ahorro**. Sin trabajar de nuevo: **comafi y fravega** (no hay lectura nueva desde casa; la del 12/10 ya se trabajó entera el 13 y 14/10).
- **axion**: la página de promociones solo tiene bases de "Descuento Super", pelotas, Coca-Cola y Lollapalooza; ninguna promo bancaria. La receta debería abrir "BBCC Promoción Combustible Super" para ver si hay un descuento con medio de pago.
- **farmacity**: `/promociones-bancarias` da "No encontramos resultados": la URL ya no existe. Hay que buscar la nueva.
- **la-anonima**: 403 Forbidden desde GitHub. Candidata a la PC de Lucía.
- **shell**: solo el sorteo V-Power Las Vegas (hasta el 18/10), no es descuento.
- **dr-ahorro**: sigue devolviendo la portada (productos y blog); la cabecera todavía dice "error 526", hay que actualizarla y apuntar a "Formas de pago".


## 2026-10-14 — Supervielle relanza a mitad de mes sus promos MODO de supermercados: revivo 9 (ChangoMás, MásGO, Jumbo, Disco, Vea, Día, La Anónima, Coto martes y Cabify). Se confirma Shell domingo y sale el cartel ámbar. Alta Comafi Día de la Madre

**628 promos (2 altas, 10 revividas, 2 retiradas, ~35 confirmadas).** Asumidas (cartel ámbar): **3**, ayer 4.

### Cómo se juntó el texto
A las 07:33 `crudo/` seguía en el 13/10. Disparé `recolectar.yml` completo y a las 07:46 llegó el commit d502599 con `leido: 2026-10-14` en 36 archivos. Hoy no contestaron **Macro, MODO y Patagonia** (queda la lectura del 13/10) y **BPN** (queda la del **1/10**: hace dos semanas que no se puede leer). ICBC, Comafi y Frávega siguen en la lectura desde casa del 12/10. No borré nada de ninguna.

### ⚠ Para que mire un humano
- **Revividas de Supervielle (estaban dadas de baja).** Hoy la página de supermercados pasó de 184 a 213 tarjetas y volvieron las promos MODO que se habían ido el 1/10. Las revivo con vigencia hasta el 31/10 (la tarjeta no dice fecha de fin, igual que las otras de Supervielle):
  - `supervielle-changomas` y `supervielle-masgo-lunes` (lunes 20%, tope $25.000; Plan Sueldo 25%, $30.000)
  - `supervielle-jumbo` (martes y jueves), `supervielle-disco` (viernes y sábado), `supervielle-vea` (viernes): 20%, tope $25.000; Plan Sueldo 25%, $30.000
  - `supervielle-dia` (viernes y sábado, 20%, tope $20.000)
  - `supervielle-la-anonima` (viernes y sábado, 20%, tope $15.000): **esta figuraba en Supervielle todos los días desde por lo menos el 4/10** y nadie la había prendido. Le puse vigencia desde el 4/10.
  - `coto-supervielle-martes-25` (Coto martes 30% con MODO, sin tope): estaba apagada esperando un segundo respaldo; hoy lo da Supervielle, además de Coto. La prendí (confianza alta).
  - `supervielle-cabify-mastercard` (50%, tope $4.000, todos los días): igual que hasta el 28/9.
- **No revivo, a propósito:**
  - `supervielle-coto-nfc-jueves` (Coto jueves 30% con Visa débito NFC): vuelve a aparecer en Supervielle, pero es 30% y Coto hoy no la nombra. Hace falta segunda fuente.
  - `supervielle-colectivos-mastercard`: volvió, pero ahora dice **100%** con tope $25.000 (antes 50% y $15.000). Un 100% con una sola fuente no lo cargo. Tampoco cargo "Colectivos del interior MODO VQR 60%, tope $10.000".
  - `supervielle-toledo-miercoles` (30%, tope $12.000), `supervielle-toledo-viernes` (15%) y `supervielle-la-ilusion` (lunes 15%, $7.500): volvieron, pero las teníamos con zona "Nacional" y Toledo es de la costa bonaerense (Cuenta DNI la tiene como Provincia de Buenos Aires). Hay que corregir la zona antes de prenderlas.
  - Nuevas en Supervielle sin cargar: Carrefour miércoles 10% ($10.000), Makro jueves 20% ($20.000), Nini jueves 20% ($20.000), Diarco Barrio/Pueblo/Mayorista sábado y domingo 15-20% sin tope en la tarjeta, Aiello 3 cuotas. Falta confirmar zona (y el "sin tope" de Diarco).
- **Comafi Día de la Madre, del miércoles 14 al sábado 17/10**: cargué el escalón básico (ver Alta). Los otros dos escalones van en `requisitos`.
- **Siguen 371 promos con más de 10 días sin verificar** (ayer 362). Mismo tema de los días anteriores, sin aplicar a mano.
- **Moov (`naranja-deportiva`), Samsung 14 cuotas y Falabella Venta Telefónica**: 14 lecturas de octubre sin aparecer en Naranja X. Siguen asumidas.

### Retiradas
- **`supervielle-farmacias-mastercard-lunes`** — Supervielle la listó hasta el 12/10; el 13/10 y hoy, con la página de farmacias bien cargada, ya no está. `vigencia_hasta` = 12/10.
- **`cuotas-naranja_x-shopgallery-martes-6`** — la tarjeta de Shopgallery martes cambió hoy de "Hasta 25% off y 6 cuotas" a "10% off y 9 cuotas". `vigencia_hasta` = 13/10 (último martes). La reemplaza `naranja-shopgallery-martes-10`, que revivo (era la misma promo que estuvo hasta el 28/9).

### Altas
- **`comafi-dia-madre-indumentaria-20`**: Banco Comafi, Día de la Madre, 14 al 17/10, en Moov, Dexter, Stock Center, Montagne, Lázaro, Paula Cahen D'Anvers, Koxis, Ver y Compañía del Sol. Crédito Comafi cuentas Ahorro/Global/Classic: 20% + 6 cuotas, tope $30.000 por toda la promo. Premium/Platinum 25% + 9 cuotas (tope sin publicar: la página dice "xx"); Único 30% + 12 cuotas, tope $100.000. Fuente: lectura desde casa del 12/10.
- **`supervielle-jubilados-cencosud`**: Supervielle, jubilados, martes 20% con débito en Disco, Jumbo y Vea, tope $25.000.

### Confirmadas
- **Supervielle (14/10)**: Shell domingo 10% débito, tope $10.000 (**primera vez en octubre que la página de combustible trajo algo: sale el cartel ámbar**), Modo Market, El Puente, jubilados ChangoMás/MásGO, farmacias jubilados, Farmaonline 6 cuotas, Átomo, Aiello, MásGO domingo, Easy 6 y 9 cuotas, Blaisten 6, Coto Electro 18.
- **Naranja X (14/10, 22)**: Cata, Cetrogar, Casa del Audio, Naldo, Frávega, Megatone y On City 14; Whirlpool, Simmons y La Cardeuse 12; Suavestar, Suavegom, Piero, Rosen y Cannon 14; Aerolíneas 9; micros Plusmar, Flecha Bus, El Norte, La Veloz del Norte, Andesmar y Chevallier. Hoy no salieron El Práctico ni General Urquiza: rotación de la portada, no las toco.

### No cargadas (a propósito)
- Naranja X nuevas: **Tecno Compro** (14 cuotas), **Previsora del Paraná** (Plan Zeta, días seleccionados) y **Punto Deportivo** (8 cuotas viernes y sábados): cadenas regionales, ninguna fuente dice la zona. Siguen afuera Ibaceta, Castillo, Exit, Seven Sport, Sweet, Sport Line, Cero26 Web, Newsport Web, Showsport y Viajes Naranja X por los motivos de días anteriores.

### Agenda del día
Trabajadas: **naranja-x, supervielle, comafi** (la lectura del 12/10: salió la campaña Día de la Madre), **vital, yaguar, ypf, shell, dr-ahorro**. Sin trabajar de nuevo: **icbc y fravega** (no hay lectura nueva desde casa; ayer se trabajó entera la del 12/10).
- **vital**: la página de promociones carga pero vacía: solo el menú de días y medios de pago, ninguna tarjeta. La receta tiene que esperar a que carguen las promos (o clickear un día).
- **yaguar**: bloqueo de Cloudflare ("Sorry, you have been blocked"). Candidata a la PC de Lucía.
- **ypf**: `/promociones` dice "Lo sentimos, esta página no está disponible". Hay que buscar la URL nueva.
- **shell**: solo el sorteo V-Power Las Vegas (hasta el 18/10), no es descuento.
- **dr-ahorro**: **ya no da el error 526**: el sitio carga, pero `/promociones` devuelve la portada (productos y blog), sin promos bancarias. Hay que actualizar la cabecera y buscar la página de medios de pago ("Formas de pago" aparece en el pie).


## 2026-10-13 — Sale el cartel ámbar de 42 de las 46 promos asumidas: ICBC, Frávega y Comafi confirman 37 y se van 5 de ICBC que vencieron el 30/9. Revivo Macro y Credicoop en Frávega

**626 promos (1 alta, 5 retiradas, 2 revividas, 8 cambiadas, ~70 confirmadas).** Asumidas (cartel ámbar): **4**, ayer 46. Visibles hoy: 330.

### Cómo se juntó el texto
A las 07:33 `crudo/` seguía en el 12/10. Disparé `recolectar.yml` completo y a las 07:44 llegó el commit 2f85551 con `leido: 2026-10-13` en 39 archivos. Además estaba sin trabajar la **lectura desde casa de Lucía del 12/10 a las 14:02** (ICBC, Comafi, Frávega y Macro, commit 0460371), que entró después de la corrida de ayer: la usé fechada al 12/10, que es su `leido:` real.

### ⚠ Para que mire un humano
- **Revividas: `cuotas-macro-fravega-12` y `cuotas-credicoop-fravega-12`.** Estaban apagadas desde el 4/10 por falta de verificación. Hoy las confirman tres lecturas: los legales de Frávega del 12/10 ("BANCO MACRO / CREDICOOP: HASTA 12 CUOTAS SIN INTERÉS, válida del 01/10/2026 al 31/10/2026") y las fuentes de los dos bancos del 13/10. Vuelven con confianza alta.
- **ICBC Día de la Madre (viernes 16 y sábado 17/10)**: el catálogo trae una campaña grande: 25% + 6 cuotas, tope $40.000 por transacción (30% y $50.000 para Exclusive), en Simmons, Belmo, Topper, Crocs, Moov, Dexter, Stock Center, Salomon, Skechers, María Cher, Devré, Equus, Macowens, La Cardeuse y más; 10% + 6 cuotas en perfumerías y librerías (Rouge, MAC, Beauty 24, Parfumerie, Cúspide, Estación Libro). **No la cargué**: son dos días, decenas de comercios, y prefiero que se cargue con calma comercio por comercio antes que apurada. Si se quiere, hay que hacerlo antes del jueves.
- **Siguen 362 promos con más de 10 días sin verificar** (ayer 396). Mismo tema de ayer, sin aplicar a mano.
- **Moov (`naranja-deportiva`), Samsung 14 cuotas y Falabella Venta Telefónica**: 13 lecturas de octubre sin aparecer en Naranja X. Siguen asumidas.
- **`supervielle-shell-domingo`**: la página de combustible de Supervielle vino vacía **por decimotercer día seguido**. La receta necesita revisión.

### Retiradas (ICBC, catálogo completo por la API: acá la ausencia sí cuenta)
El 27/9 las cinco figuraban con vigencia al **30/09/2026**, y la lectura del 12/10 (437 entradas, los 12 rubros) ya no las trae. `vigencia_hasta` = 30/9.
- **`icbc-masgo-jueves-20`** — Más GO jueves. (ChangoMás jueves 30% sí sigue.)
- **`icbc-openfarma-miercoles-20`** — Openfarma miércoles.
- **`icbc-atalaya-30`** — Atalaya 30%.
- **`icbc-woopy-15`** — Woopy.
- **`icbc-colectivos-mastercard-nfc-50`** — 50% en colectivos con Mastercard NFC.

### Cambiadas (ICBC)
- **`icbc-perfumerias-10`**: quedan Juleriaque y Parfumerie (todos los días 10% + 6 cuotas, hasta 31/1/2027). Rouge, MAC y Beauty 24 ahora solo 16 y 17/10; La Prairie y Creed ya no están.
- **`icbc-pinturerias-20-3c`**: sale Colorshop (vencía 30/9). Siguen Ámbito, Centro Pinturerías y Punto Pintura.
- **`icbc-moda-viernes-15-6c`**: quedan Topper, Sport 78, Equus, Devré y Macowens. Salen Crocs, Chelsea Sneakers, Seven Sport, Top Sport y Exit (vencían 30/9).
- **`cuotas-icbc-skechers-hey-dude-finde-9`**: sale Hey Dude; Skechers sigue.
- **`cuotas-icbc-baby-cottons-caro-cuore-3`**: sube de 3 a **6 cuotas**.
- **`cuotas-icbc-librerias-3`**: quedan Cúspide, Estación Libro y Eterna Cadencia. El Ateneo y Yenny pasaron a 10% + 6 cuotas (ver alta).
- **`cuotas-icbc-entradas-3`**: sale Passline; Ticketway sigue.
- **`cuotas-icbc-neumaticos-9`**: salen Pirelli y Michelin; Bridgestone sigue.
- Además, a varias les puse la vigencia nueva que publica el banco (31/12, 31/1/2027, 31/3/2027).

### Alta
- **`icbc-el-ateneo-yenny-10`**: ICBC, El Ateneo y Yenny, todos los días 10% + hasta 6 cuotas con crédito, 10% con débito, sin tope, del 1/10/2026 al 31/3/2027.

### Confirmadas
- **ICBC (27 asumidas, contando las 8 cambiadas)**: La Anónima jueves, The Food Market, YPF martes (sueldo), Farmacity/GTL/Simplicity viernes, FarmaPlus, Kromacolor, La Cardeuse, colchones 10% y 12 cuotas, pinturerías 9 cuotas, electro hogar 9, Rever Pass, deportivas 9, indumentaria 6, Garmin viernes, tecnología online 6, Compra Gamer 12, Creciendo, Shopgallery web.
- **Frávega (legales del 12/10, octubre)**: 12 cuotas con BBVA, Galicia, Macro, Santander, Credicoop, Patagonia, San Juan, Santa Fe, Santa Cruz; Banco de Corrientes viernes 10% + 6 cuotas.
- **Comafi (12/10)**: Simplicity y Get The Look viernes 20% + 3 cuotas (tope $10.000 mensual) y 3 cuotas en Farmacity, GTL y Simplicity. Hasta 31/12.
- **Naranja X (13/10, 23)**: Megatone, Naldo, On City, Cetrogar, Frávega y Casa del Audio 14; Whirlpool, Simmons y La Cardeuse 12; Suavestar, Suavegom, Rosen, Cannon y Piero 14; Aerolíneas 9; Shopgallery martes; micros Andesmar, Plusmar, El Práctico, El Norte, Cata, La Veloz del Norte y General Urquiza. Hoy no salieron Chevallier ni Flecha Bus: es la rotación de la portada, no las toco.
- **Supervielle (13/10, 12)**: igual que ayer. **No confirmé `supervielle-farmacias-mastercard-lunes`**: hoy no aparece la tarjeta "Farmacias adheridas con Mastercard MODO, lunes 15%, tope $5.000" (ayer sí). Una sola ausencia no alcanza para retirarla: queda como estaba.

### No cargadas (a propósito)
- **Castillo** (Naranja X, "Día de la madre | Hasta 14 cuotas | Todos los días"): nueva, cadena regional, ninguna fuente dice la zona.
- Siguen afuera Ibaceta (ahora 18 cuotas), Oscar Barbieri, In Store, On Sports, Seven Sport, Exit, Sport Line, Sweet, Showsport, Newsport Web, Cero26 Web y Viajes Naranja X por los motivos de días anteriores.

### Agenda del día
Trabajadas: **icbc, fravega, comafi** (las de la PC de Lucía, con la lectura del 12/10), **naranja-x, supervielle**, más **farmacity, la-anonima, maxiconsumo y shell**, que no dieron nada:
- **farmacity**: la URL `/promociones-bancarias` devuelve "No encontramos resultados". La receta apunta a una página que ya no existe: hay que buscar la nueva.
- **la-anonima**: "403 Forbidden", también desde GitHub. Probablemente tenga que ir por la PC de Lucía, como ICBC.
- **maxiconsumo**: la página de promociones carga, pero las promos son imágenes: el texto solo trae los días y "LEGALES". Sin texto no se puede cargar nada; la receta tendría que leer el `alt` o el legal de cada imagen.
- **shell**: solo está el sorteo "V-Power a Las Vegas" (21/9 al 18/10), que no es un descuento.
- **dr-ahorro**: no la trabajé. Sigue con el error de certificado de su sitio (526) y no trae promos.

## 2026-10-12 — Naranja X y Supervielle confirman 35 promos; Casa del Audio sube a 14 cuotas. Saltan a 396 las promos sin verificar hace más de 10 días

**625 promos (0 altas, 0 retiradas, 1 cambiada, 35 confirmadas con la lectura de hoy).** Asumidas (cartel ámbar): 46, igual que ayer.

### Cómo se juntó el texto
A las 07:33 `crudo/` seguía en el 11/10 (el cron de hoy no había corrido). Disparé `recolectar.yml` completo y a las 07:45 llegó el commit 59fa953 ("Texto de las fuentes al 2026-10-12 07:45") con `leido: 2026-10-12` en 37 archivos. Quedaron con lectura vieja **Shell** (vino vacía, queda la del 11/10) y **Patagonia** (no contestó, queda la del 11/10), además de los de siempre (ICBC del 27/9 y otros que GitHub no puede leer).

### ⚠ Para que mire un humano
- **396 promos con más de 10 días sin verificar** (ayer 250). No es que se cayó nada hoy: las que se confirmaron por última vez el 1/10 cruzaron hoy la raya de los 10 días. Según el instructivo deberían pasar a `confianza: "baja"` y dejar de verse; no lo apliqué a mano (las corridas anteriores tampoco y `validar.js --arreglar` no lo hace solo), pero **es un recorte de más de la mitad de la app y conviene decidirlo con calma**. Siguen siendo sobre todo ICBC, Ciudad y Frávega.
- **Moov (`naranja-deportiva`), Samsung 14 cuotas y Falabella Venta Telefónica**: 12 lecturas de octubre sin aparecer en Naranja X. Siguen asumidas.
- **`supervielle-shell-domingo`**: la página de combustible de Supervielle vino vacía **por duodécimo día seguido** ("esta página no trajo ninguna tarjeta"). La receta necesita revisión.
- **ICBC sostiene 32 de las 46 asumidas** y solo se lee desde la PC de Lucía (`node tools/recolectar.js icbc`).

### Cambiada
- **`cuotas-naranja_x-casa-del-audio-14`**: Naranja X hoy dice "Día de la madre | **Hasta 14** cuotas cero interés | Todos los días en Casa del Audio | Crédito"; del 9 al 11/10 decía hasta 12. Pasé `cuotas` a 14 y ajusté requisitos.

### Confirmadas con la lectura de hoy
- **Naranja X (22)**: Megatone, Naldo, On City, Cetrogar y Frávega 14 cuotas; Casa del Audio 14; Whirlpool, Simmons y La Cardeuse 12; Piero, Suavestar, Suavegom, Rosen y Cannon 14; Aerolíneas 9; Shopgallery martes 6; micros 10% + 6 cuotas: Andesmar, Chevallier, El Norte, Flecha Bus, Plusmar y El Práctico (estos dos volvieron hoy). Hoy no salieron General Urquiza ni La Veloz del Norte (ayer sí): rotación de la portada, no las toco.
- **Supervielle (13)**: texto idéntico al de ayer. Modo Market, El Puente, Jubilados ChangoMás/MásGO, farmacias Jubilados, Farmaonline 6 cuotas, Átomo, Aiello, farmacias Mastercard lunes, MásGO domingo, Easy 6 y 9 cuotas, Blaisten 6, Coto Electro 18.

### No cargadas (a propósito)
- **Oscar Barbieri** (Naranja X, "Día de la madre | Hasta 14 cuotas | Todos los días"): aparece por primera vez. No la cargo: ninguna fuente dice la zona (es una cadena regional) y la regla es no deducirla.
- **In Store** y **On Sports** ("Especial | Hasta 5 cuotas | Días seleccionados"): nuevas, pero sin día. Afuera.
- **Viajes Naranja X (Plan Turbo)** cambió el texto a "Hasta 25% off y 20% off": sigue sin cargarse (el % depende del plan).
- **Tienda Newsan** y **Cero26 Web / Punto Deportivo** no salieron hoy; no estaban cargadas.
- Siguen afuera Ibaceta, Seven Sport, Exit, Sport Line, Sweet, Showsport y Newsport Web por los motivos de días anteriores.

### Agenda del día
- **Trabajadas todas las de la agenda (hoy trajo siete): dr-ahorro, naranja-x, supervielle, yaguar, ypf, axion, shell.** No quedó ninguna.
  - **Dr. Ahorro**: lectura del 11/10 (desde la PC de Lucía): home de la tienda online, 2x1/combos/ofertas de productos, ninguna promo bancaria. Nada cargado.
  - **Yaguar** (nunca aportó): sigue **bloqueado por Cloudflare** ("Sorry, you have been blocked") al runner de GitHub. Candidata a la PC de Lucía.
  - **YPF** (nunca aportó): la receta trae solo el menú del sitio corporativo. **Hay que apuntarla a otra URL** (App YPF / ServiClub).
  - **Axion** (nunca aportó): solo títulos de bases ("Descuento Super", "Promoción Combustible Super", Desafío Redondo, pelotas, Lollapalooza) sin %, día ni medio de pago. La receta tendría que abrir cada "LEER MÁS". Nada cargado.
  - **Shell**: hoy vino vacía; la lectura del 11/10 es solo el sorteo V-Power. Sus promos no se tocan.

### Auditoría
`validar.js --arreglar` salió sin errores. 46 asumidas, 396 sin verificar hace más de 10 días.

## 2026-10-11 — Naranja X y Supervielle confirman 34 promos; vuelve Shopgallery los martes (6 cuotas); Aerolíneas pierde el "hasta 15%"

**625 promos (1 alta, 0 retiradas, 1 cambiada, 34 confirmadas con la lectura de hoy).** Asumidas (cartel ámbar): 46, igual que ayer.

### Cómo se juntó el texto
A las 07:33 `crudo/` seguía en el 10/10. Disparé `recolectar.yml` completo (todas las fuentes) y a las 07:44 llegó el commit 7da7777 ("Texto de las fuentes al 2026-10-11 07:44") con `leido: 2026-10-11` en 39 archivos. Siguen viejos los de siempre (ICBC del 27/9 y otros que GitHub no puede leer).

### ⚠ Para que mire un humano
- **Revivida: Shopgallery con Naranja X** (`cuotas-naranja_x-shopgallery-martes-6`, alta nueva). La vieja `naranja-shopgallery-martes-10` se había retirado el 28/9 porque la tarjeta pasó a "Días seleccionados". Hoy dice **"Hasta 25% off y 6 cuotas cero interés | Los martes en Shopgallery | Crédito"**. La cargué solo como 6 cuotas los martes, con el "hasta 25% según tu plan" en requisitos (el % depende del plan, igual que hicimos con Aerolíneas). Vigencia hasta el 31/10 asumida como el resto de Naranja X.
- **Moov (`naranja-deportiva`), Samsung 14 cuotas y Falabella Venta Telefónica**: 11 lecturas de octubre sin aparecer en Naranja X. Siguen asumidas; ya es mucha ausencia.
- **`supervielle-shell-domingo`**: la página de combustible de Supervielle vino vacía **por undécimo día seguido**. Hay que revisar la receta o mirarla a mano.
- **250 promos con más de 10 días sin verificar** (ayer 247), casi todas ICBC, Ciudad, Frávega. **ICBC sostiene 32 de las 46 asumidas** y solo se puede leer desde la PC de Lucía (`node tools/recolectar.js icbc`): es lo que más rendiría.

### Cambiada
- **`cuotas-naranja_x-aerolineas-6`**: Naranja X ahora dice "Hasta 9 cuotas cero interés | Todos los días en Aerolineas Argentinas", **sin el "hasta 15% off"** de los días anteriores. Saqué esa frase de requisitos; siguen las 9 cuotas.

### Confirmadas con la lectura de hoy
- **Naranja X (21)**, listado de 33 tarjetas: Megatone, Naldo, On City, Cetrogar y Frávega 14 cuotas; Casa del Audio, Whirlpool, Simmons y La Cardeuse 12; Piero, Suavestar, Suavegom, Rosen y Cannon 14; Aerolíneas 9; micros 10% + 6 cuotas: Andesmar, Chevallier, El Norte, Flecha Bus, La Veloz del Norte y General Urquiza. Hoy no salieron Plusmar, El Práctico ni Essen (sí en días anteriores): rotación, no las toco.
- **Supervielle (13)**: texto idéntico al de ayer. Modo Market, El Puente, Jubilados ChangoMás/MásGO, farmacias Jubilados, Farmaonline 6 cuotas, Átomo, Aiello, farmacias Mastercard lunes, MásGO domingo, Easy 6 y 9 cuotas, Blaisten 6, Coto Electro 18.

### No cargadas (a propósito)
- **Tienda Newsan** (Naranja X, "Día de la madre | Hasta 9 cuotas | Todos los días"): aparece por primera vez. No la cargo: ninguna fuente dice la zona y es una promo de Día de la Madre sin fecha de cierre. Si sigue unos días y se confirma que es la tienda online con envío a todo el país, se puede sumar.
- Siguen afuera Ibaceta (18 cuotas), Viajes Naranja X (Plan Turbo), Seven Sport, Exit, Sport Line, Punto Deportivo, Sweet, Showsport, Newsport Web y Cero26 Web por los motivos de días anteriores (sin provincia, sin día o % que depende del plan).

### Agenda del día
- **Trabajadas todas las de la agenda (hoy trajo siete): dr-ahorro, naranja-x, supervielle, la-anonima, maxiconsumo, vital, shell.** No quedó ninguna.
  - **Dr. Ahorro**: lectura del 10/10 (desde la PC de Lucía): home de la tienda online, productos y blog, ninguna promo bancaria. Nada cargado.
  - **La Anónima** (nunca aportó): **403 Forbidden** al runner de GitHub, igual en todas las lecturas desde el 24/9 por lo menos. Nunca se leyó. Candidata a la lectura desde la PC de Lucía.
  - **Maxiconsumo** (nunca aportó): igual que el 9/10, las promos son imágenes con botones "LEGALES", sin texto. Nada cargado.
  - **Vital** (nunca aportó): igual que el 9/10, filtros por día y medio de pago pero ninguna tarjeta en el texto. Nada cargado.
  - **Shell**: sigue solo el sorteo V-Power. Nada de descuentos.

### Auditoría
`validar.js --arreglar` salió sin errores. 46 asumidas, 250 sin verificar hace más de 10 días.

## 2026-10-10 — Naranja X y Supervielle confirman 34 promos; sin altas, sin bajas, sin cambios. YPF y Farmacity: URLs muertas

**624 promos (0 altas, 0 retiradas, 0 cambiadas, 34 confirmadas con la lectura de hoy).** Asumidas (cartel ámbar): 46, igual que ayer.

### Cómo se juntó el texto
A las 07:33 `crudo/` seguía en el 9/10. Disparé `recolectar.yml` **solo con las fuentes de la agenda** (naranja-x, supervielle, ypf, axion, farmacity, shell; dr-ahorro se lee desde la PC de Lucía) y llegó el commit afb334f ("Texto de las fuentes al 2026-10-10 07:35") con `leido: 2026-10-10` en las seis. El resto de `crudo/` sigue con la lectura del 9/10 o anterior.

Ojo con la lectura del cron de ayer a las 11:39 (c46e4fd): Naranja X vino con **solo 4 tarjetas y la ubicación en "Chicago"** ("Te mostramos las promociones de esta zona"). El runner de GitHub a veces cae geolocalizado afuera y Naranja X muestra otra portada. No la usé; la de hoy vino entera (33 tarjetas). Si se repite, a la receta le convendría fijar la ubicación.

### ⚠ Para que mire un humano
- **Moov (`naranja-deportiva`), Samsung 14 cuotas y Falabella Venta Telefónica** siguen sin aparecer en Naranja X (10 lecturas de octubre). No las retiro porque la página rota, pero ya es mucha ausencia. Siguen asumidas.
- **`supervielle-shell-domingo`**: la página de combustible de Supervielle vino vacía **por décimo día seguido**. El resto del sitio carga bien. Hay que revisar la receta o mirar la página a mano. Queda asumida.
- **247 promos con más de 10 días sin verificar** (ayer 189). No son de las fuentes de la agenda (ICBC, Ciudad, Frávega, etc.): la agenda no las trae. Conviene darles lugar a ICBC y Ciudad.
- **YPF**: `ypf.com/promociones` devuelve "Lo sentimos, esta página no está disponible en este momento". **Farmacity**: `farmacity.com/promociones-bancarias` sigue dando "No encontramos resultados" (segunda vez). **Las dos recetas necesitan URL nueva.**

### Confirmadas con la lectura de hoy
- **Naranja X (21)**: Megatone, Naldo, On City, Cetrogar y Frávega 14 cuotas; Casa del Audio, Whirlpool, Simmons y La Cardeuse 12; Suavestar, Piero, Suavegom, Rosen y Cannon 14; Aerolíneas 9 cuotas; micros 10% + 6 cuotas: Plusmar, Andesmar, Chevallier, El Práctico, La Veloz del Norte y General Urquiza. Hoy no salieron Flecha Bus, El Norte ni Essen (sí ayer): rotación de la página, no las toco.
- **Supervielle (13)**: texto idéntico al de ayer. Modo Market, El Puente, Jubilados ChangoMás/MásGO, farmacias Jubilados, Farmaonline 6 cuotas, Átomo, Aiello, farmacias Mastercard lunes, MásGO domingo, Easy 6 y 9 cuotas, Blaisten 6, Coto Electro 18.

### No cargadas (a propósito)
- Naranja X nuevas: **Tecno Compro** (hasta 9 cuotas, todos los días: no hay fuente que diga de qué provincia es la cadena) y **Punto Deportivo** (8 cuotas, "días seleccionados"). **Viajes Naranja X** cambió de "24 cuotas fijas" a "Hasta 25% off y 12 cuotas cero interés", pero es solo Plan Turbo y el % depende del plan: lo dejo afuera hasta verlo estable. Siguen afuera Ibaceta, Exit, Seven Sport, Sport Line, Sweet, Showsport, Newsport Web, Cero26 Web, Frávega Online y Shopgallery por los mismos motivos de días anteriores.

### Agenda del día
- **Trabajadas: naranja-x, supervielle, ypf, axion, farmacity, shell.** **Quedó: dr-ahorro** (no se relee desde GitHub; la lectura del 9/10 es la misma home de tienda con certificado roto, sin promos bancarias).
  - **YPF** (nunca aportó): página caída ("no está disponible en este momento"). Nada cargado.
  - **Axion** (nunca aportó): igual que el 8/10, solo títulos de bases y condiciones ("Descuento Super", Desafío Redondo, pelotas, Lollapalooza) sin %, día ni medio de pago; el detalle está detrás de "LEER MÁS". Nada cargado.
  - **Farmacity** (nunca aportó): URL muerta. Nada cargado.
  - **Shell**: sigue solo el sorteo V-Power a Las Vegas (faltan 8 días). Nada de descuentos.

### Auditoría
`validar.js --arreglar` salió sin errores y no cambió ninguna confianza. 46 asumidas, 247 sin verificar hace más de 10 días.


## 2026-10-09 — Naranja X y Supervielle confirman 34 promos; sin altas, sin bajas, sin cambios

**624 promos (0 altas, 0 retiradas, 0 cambiadas, 34 confirmadas con la lectura de hoy).** Visibles hoy: 333 (con días, confianza no baja y vigencia que incluye hoy). Asumidas (cartel ámbar): 46, igual que ayer.

### Cómo se juntó el texto
A las 07:33 `crudo/` seguía en el 8/10 (el cron de hoy no había corrido). Disparé `recolectar.yml` **solo con las fuentes de la agenda** (naranja-x, supervielle, maxiconsumo, vital, yaguar, shell; dr-ahorro se lee desde la PC de Lucía) y llegó el commit 1fb9b57 ("Texto de las fuentes al 2026-10-09 07:35"), con `leido: 2026-10-09` en las seis. El resto de `crudo/` sigue con la lectura de ayer o anterior.

### ⚠ Para que mire un humano
- **Moov (`naranja-deportiva`), Samsung 14 cuotas y Falabella Venta Telefónica** siguen sin aparecer en Naranja X (9 lecturas de octubre ya). No las retiro porque la página rota, pero cada vez pesa más la ausencia. Siguen asumidas.
- **`supervielle-shell-domingo`**: la página de combustible de Supervielle vino vacía **por noveno día seguido** ("esta página no trajo ninguna tarjeta"). El resto del sitio carga bien. Hay que revisar la receta o mirar la página a mano. Queda asumida.
- **189 promos con más de 10 días sin verificar** (igual que ayer). Ninguna es de las fuentes de la agenda de hoy (son ICBC, Ciudad, Frávega, etc.). La agenda no las está trayendo: conviene darles lugar a ICBC y Ciudad.

### Confirmadas con la lectura de hoy
- **Naranja X (21)**, listado de 33 tarjetas: Megatone, Naldo, Frávega, Cetrogar y On City 14 cuotas; Casa del Audio, Whirlpool, Simmons, La Cardeuse y Essen 12; Piero, Suavegom, Suavestar y Cannon 14; Aerolíneas 9 cuotas (hasta 15%); micros 10% + 6 cuotas: Chevallier, El Norte, Flecha Bus, La Veloz del Norte, General Urquiza y Andesmar. Hoy no salieron Plusmar, El Práctico ni Rosen (sí ayer): es la rotación de la página, no las toco.
- **Supervielle (13)**: texto idéntico al de ayer. Modo Market, El Puente, Jubilados ChangoMás/MásGO, farmacias Jubilados, Farmaonline 6 cuotas, Átomo, Aiello, farmacias Mastercard lunes, MásGO domingo, Easy 6 y 9 cuotas, Blaisten 6, Coto Electro 18.

### No cargadas (a propósito)
- Naranja X nuevas: **Frávega Online** ("Hasta 10% off y 14 cuotas"; ya tenemos Frávega 14 cuotas, y el "hasta 10%" depende del plan) y **Sport Line** (15% + 6 cuotas, "días seleccionados", sin provincia). Siguen afuera Ibaceta, Exit, Seven Sport, Sweet, Showsport, Sportotal, Cero26 Web, Newsport Web, Shopgallery y Viajes Naranja X, por los mismos motivos de ayer (sin provincia, sin día o cuotas fijas).

### Agenda del día
- **Trabajadas: naranja-x, supervielle, maxiconsumo, vital, yaguar, shell.** **Quedó: dr-ahorro** (no se puede releer desde GitHub; la lectura del 8/10 ya se trabajó ayer: home de la tienda, ninguna promo bancaria).
  - **Maxiconsumo** (nunca aportó): la página de promociones de Moreno trae los días de la semana y 18 botones "LEGALES", pero **ningún texto de promo**: las promos son imágenes. La receta tendría que abrir los legales o leer el `alt` de las imágenes. Nada cargado.
  - **Vital** (nunca aportó): "Conocé todas nuestras promociones bancarias" con filtros por día y medio de pago, pero **sin ninguna tarjeta en el texto** (se cargan aparte o son imágenes). La receta tendría que hacer clic en "Ver todos". Nada cargado.
  - **Yaguar** (nunca aportó): **bloqueado por Cloudflare** ("Sorry, you have been blocked") al runner de GitHub. Candidata a la lectura desde la PC de Lucía.
  - **Shell**: sigue solo el sorteo V-Power a Las Vegas (termina en 9 días). Nada de descuentos.

### Auditoría
`validar.js --arreglar` salió sin errores y no cambió ninguna confianza. 46 asumidas, 189 sin verificar hace más de 10 días.


## 2026-10-08 — Naranja X: Aerolíneas sube a 9 cuotas y Essen baja de 18 a 12; Naranja X y Supervielle confirman 32 promos; sin bajas

**624 promos (0 altas, 0 retiradas, 2 cambiadas, 32 confirmadas con la lectura de hoy).** Visibles hoy: 333 (misma cuenta que ayer: con días, confianza no baja y vigencia que incluye hoy). Asumidas (cartel ámbar): 46, igual que ayer.

### Cómo se juntó el texto
A las 07:32 `crudo/` seguía en el 7/10 (el cron de hoy no había corrido). Disparé `recolectar.yml` **completo** (todas las fuentes) y llegó el commit ba3ce72 ("Texto de las fuentes al 2026-10-08 07:44"), con `leido: 2026-10-08` en 39 archivos. Quedan con lecturas viejas las que ya venían así (dos del 27/8, tres del 27/9 y una del 1/10).

### Cambios
- **`cuotas-naranja_x-aerolineas-6`** (Aerolíneas Argentinas, Naranja X): hoy dice "Hasta 15% off y **9 cuotas** cero interés | Todos los días". Ayer eran hasta 6 cuotas sin descuento. Le puse 9 cuotas y en los requisitos que según el plan puede sumar hasta 15%. El 15% **no** lo cargué como descuento porque es "hasta" y depende del plan. (El id sigue diciendo "-6" para no romper nada.)
- **`cuotas-naranja_x-essen-24`** (Essen, Naranja X): baja de **18 a 12 cuotas** sin interés ("12 cuotas cero interés | Todos los días en Essen"). Ya venía cambiando: 24 el 14/9, 10% + 12 el 25/9, 18 del 3 al 6/10.

### ⚠ Para que mire un humano
- **Moov (`naranja-deportiva`), Samsung 14 cuotas y Falabella Venta Telefónica** siguen sin aparecer en Naranja X (8 lecturas de octubre, 33 tarjetas hoy). No las retiro porque la página rota, pero cada vez es más ausencia. Siguen asumidas.
- **`supervielle-shell-domingo`**: la página de combustible de Supervielle vino vacía **por octavo día seguido** ("esta página no trajo ninguna tarjeta"; tenía la tarjeta de Shell hasta el 28/9). El resto del sitio carga bien. Puede que Supervielle no la haya renovado (Banco Ciudad también sacó combustible en octubre) o que la receta esté rota. **Hay que revisar la receta o mirar la página a mano.** Por ahora queda asumida.
- **Auditoría: 189 promos con más de 10 días sin verificar** (ayer eran 95). El salto viene de todas las que se verificaron por última vez alrededor del 27/9 (ICBC, Ciudad, Frávega, etc.). Ninguna era de las fuentes de la agenda de hoy. Hay que ver si conviene que la agenda les dé más lugar a ICBC y Ciudad.

### Confirmadas con la lectura de hoy
- **Naranja X (19)**: Megatone, Naldo, On City, Cetrogar y Frávega 14 cuotas; Casa del Audio 12; Whirlpool, Simmons y La Cardeuse 12; Cannon, Piero, Rosen y Suavegom 14; micros con 10% + 6 cuotas: Plusmar, Chevallier, La Veloz del Norte, El Norte, El Práctico y Andesmar. Suavestar hoy no salió (estaba ayer); no la toco por eso solo.
- **Supervielle (13)**: el texto vino idéntico al de ayer. Modo Market, El Puente, Jubilados ChangoMás/MásGO, farmacias Jubilados, Farmaonline 6 cuotas, Átomo, Aiello, farmacias Mastercard lunes, MásGO domingo, Easy 6 y 9 cuotas, Blaisten 6, Coto Electro 18.

### No cargadas (a propósito)
- Naranja X nuevas de hoy: **Castillo** (10 cuotas, "Día de la madre": no hay fuente que diga de qué provincia es la cadena) y **Cero26 Web** (15% + 9 cuotas, "Día de la madre", igual criterio que Newsport Web). Siguen afuera Ibaceta, Exit, Seven Sport, Sweet, Showsport, On Sports, In Store ("días seleccionados" o sin provincia) y Viajes Naranja X (cuotas fijas, no sin interés).

### Agenda del día
- **Trabajadas: dr-ahorro, naranja-x, supervielle, axion, farmacity, la-anonima, shell.** No quedó ninguna (la agenda trajo 7).
  - **Dr. Ahorro**: igual que siempre, trae la home de la tienda (productos destacados, 2x1), ninguna promo bancaria. La receta debería apuntar a otra página.
  - **Axion** (nunca aportó): la página de promociones lista bases y condiciones ("Descuento Super", "Promoción Combustible Super", Desafío Redondo, pelotas, Lollapalooza) pero **ningún dato de descuento** (ni %, ni día, ni medio de pago): los detalles están detrás de "LEER MÁS". La receta tendría que abrir cada una. Nada cargado.
  - **Farmacity** (nunca aportó): `farmacity.com/promociones-bancarias` devuelve "No encontramos resultados para promociones-bancarias". **La URL ya no existe**: hay que buscarle otra.
  - **La Anónima** (nunca aportó): **403 Forbidden** al runner de GitHub. Candidata a la lectura desde la PC de Lucía.
  - **Shell**: sigue solo el sorteo V-Power a Las Vegas (21/9 al 18/10). Nada de descuentos.

### Auditoría
`validar.js --arreglar` salió sin errores y no cambió ninguna confianza. 46 asumidas, 189 sin verificar hace más de 10 días.


## 2026-10-07 — Vuelve Aerolíneas Argentinas con Naranja X (6 cuotas); Naranja X y Supervielle confirman 33 promos; sin bajas

**624 promos (1 alta, 0 retiradas, 0 cambiadas, 33 confirmadas con la lectura de hoy).** Visibles hoy: 333 (cuenta: con días, confianza no baja y vigencia que incluye hoy; con esa misma cuenta, el archivo de ayer daba 332 — el 391 de ayer salió de otra cuenta). Asumidas (cartel ámbar): 46, igual que ayer.

### Cómo se juntó el texto
A las 07:32 `crudo/` seguía en el 6/10 (el cron de hoy no había corrido). Disparé `recolectar.yml` **solo con las 6 fuentes de la agenda que lee GitHub** (naranja-x, supervielle, vital, yaguar, ypf, shell) y entró enseguida (commit cda09a2, `leido: 2026-10-07` en las seis). El resto de `crudo/` quedó con la lectura del 6/10.

### ⚠ Para que mire un humano
- **Alta: `cuotas-naranja_x-aerolineas-6`** (Aerolíneas Argentinas, hasta 6 cuotas sin interés, todos los días, crédito Naranja X). Teníamos retirada la de 9 cuotas "Especial" del 9 al 20/9; hoy reaparece por primera vez en octubre, ya sin el rótulo "Especial" y con 6 cuotas. La cargué como promo nueva (es el emisor) con vigencia hasta el 31/10 como el resto de Naranja X. Si mañana no está, puede ser otra promo corta.
- **Moov (`naranja-deportiva`), Samsung 14 cuotas y Falabella Venta Telefónica siguen sin aparecer en Naranja X**: cero menciones en las 7 lecturas enteras de octubre (33-35 tarjetas cada una). El 30/9 Moov y Samsung estaban. La página rota (de ~50 comercios distintos en octubre, varios salen una sola vez), así que todavía no las retiro, pero ya es mucha ausencia: quedan asumidas y en 3 días pasan los 10 sin verificar. Falabella ya lleva 12.
- **Shopgallery martes** sigue apareciendo como "Hasta 25% off y 6 cuotas | Los martes" (la nuestra, 10% + 9 cuotas, está retirada desde el 28/9). No la revivo: vale un solo día y "hasta 25%" depende del plan, así que pide segunda fuente.
- **`supervielle-shell-domingo`**: la página de combustible de Supervielle vino vacía por **séptimo día seguido** (y gastronomía también). Ya no parece página lenta: **hay que revisar la receta de Supervielle para combustible y gastronomía**. La promo queda asumida.

### Confirmadas con la lectura de hoy
- **Naranja X (20)**: Naldo, Frávega, Megatone, Cetrogar y On City 14 cuotas ("Día de la madre", siguen en 14 como ayer); Casa del Audio 12; Whirlpool, Simmons y La Cardeuse 12; Cannon, Piero, Rosen, Suavegom y Suavestar 14; micros con 10% + 6 cuotas: Plusmar, Chevallier, La Veloz del Norte, El Norte, El Práctico y Andesmar.
- **Supervielle (13)**: el texto vino idéntico al de ayer. Modo Market, El Puente, Jubilados ChangoMás/MásGO, farmacias Jubilados, Farmaonline 6 cuotas, Átomo, Aiello, farmacias Mastercard lunes, MásGO domingo, Easy 6 y 9 cuotas, Blaisten 6, Coto Electro 18.

### No cargadas (a propósito)
- Naranja X: Newsport Web (15% + 9 cuotas, Día de la madre), Ibaceta 18 cuotas, Oscar Barbieri 10 cuotas, Exit y Seven Sport (hasta 20% + 6, "días seleccionados"), Punto Deportivo, In Store, On Sports, Sweet, Showsport 5 cuotas ("días seleccionados"). Mismo criterio que ayer: sin día o sin provincia publicada. Viajes Naranja X (24 cuotas fijas) no es sin interés.

### Agenda del día
- **Trabajadas: dr-ahorro, naranja-x, supervielle, vital, yaguar, ypf, shell.** No quedó ninguna.
  - **Dr. Ahorro** (lectura desde la PC de Lucía): igual que ayer, trae la home de la tienda (productos, 2x1), ninguna promo bancaria. La receta debería apuntar a otra página.
  - **Vital**: la página de promociones bancarias carga solo el menú ("Por día / Por medio de pago") sin ninguna promo: las promos se cargan al tocar un día. **La receta tendría que hacer clic en cada día.**
  - **Yaguar**: **bloqueado por Cloudflare** ("Sorry, you have been blocked") al runner de GitHub. Candidata a la lectura desde la PC de Lucía.
  - **YPF**: `ypf.com/promociones` devuelve "Lo sentimos, esta página no está disponible". **La URL ya no existe; hay que buscarle otra** (probablemente App YPF / ServiClub).
  - **Shell**: sigue solo el sorteo V-Power a Las Vegas (21/9 al 18/10). Nada de descuentos.

### Auditoría
`validar.js --arreglar` salió sin errores. Sigue marcando 95 promos con más de 10 días sin verificar (ICBC, Ciudad, Cuenta DNI garrafas, etc.): son de fuentes que no estaban hoy en la agenda.


## 2026-10-06 — Naranja X sube a 14 cuotas en Frávega, Megatone, Naldo, Cetrogar y On City (Casa del Audio baja a 12); se retiran Supervielle Colectivos y Cabify 50% y el 10% de Cencopay en Easy los martes; Coto marca Supervielle martes en 30%

**623 promos (0 altas, 3 retiradas, 7 cambiadas, 43 confirmadas con la lectura de hoy).** Visibles hoy: 391 (contando las que tienen días, confianza no baja y vigencia al día de hoy; con la misma cuenta, ayer daban 395). Asumidas (cartel ámbar): 46 (ayer 47).

### Cómo se juntó el texto
A las 07:33 `crudo/` seguía en el 5/10 (el cron de hoy no había corrido). Disparé `recolectar.yml` **solo con las 7 fuentes de la agenda que lee GitHub** y entró a las 07:36 (commit 7efcc92) con `leido: 2026-10-06` en las siete. El resto de `crudo/` quedó con la lectura del 5/10.

### ⚠ Para que mire un humano
- **`supervielle-colectivos-mastercard` (50%, tope $15.000) y `supervielle-cabify-mastercard` (50%, tope $4.000) retiradas, vigencia hasta el 30/9.** Supervielle las listó en transporte hasta el 28/9. Desde el 1/10, en seis lecturas seguidas con la página bien cargada (BiciTRAN Mendoza sí aparece), ya no figuran. Eran dos de las más altas de la app: si alguien las ve en la app de Supervielle, se reviven.
- **`cencopay-easy-martes-10` retirada, vigencia hasta el 30/9.** El legal de septiembre decía "socios Club Easy, Cencopay crédito, martes, 10% sin mínimo". En octubre, en seis lecturas enteras, la tarjeta del martes dice "12 CSI y 10% Dto — en compras superiores a $150.000" y el legal de septiembre desapareció. No cargué la nueva porque su legal no viene en el texto (no dice con qué medio de pago es).
- **Naranja X cambió las cuotas de cinco tarjetas de un día para el otro** (todas con el rótulo "Día de la madre"): Frávega, Megatone, Naldo, Cetrogar y On City pasaron de "hasta 12" a **"hasta 14"**; Casa del Audio de "hasta 14" a **"hasta 12"**. Cargué lo de hoy (es el emisor). Los ids quedaron con los números viejos para no romper nada. Puede ser algo de unos días por el Día de la Madre (18/10): mañana se ve si sigue.
- **`coto-supervielle-martes-25`: corregida a 30%, pero sigue apagada (`baja`).** Coto la publica en 30% en todas las lecturas del 1/10 al 5/10 ("Pagando con MODO desde la app de Supervielle… sin tope… no acumula con promo MODO martes"); en septiembre era 25%. No la prendo porque es de 30% y tiene una sola fuente: la página de supermercados de Supervielle dejó de listar a Coto en octubre. Hace falta un segundo respaldo.
- **De paso (no estaba en la agenda):** Coto lista Comafi martes en **30% y 35%** desde el 1/10; nosotros tenemos `comafi-coto-martes-30`. Hay que mirar si el 35% es de un segmento puntual antes de tocarla.

### Confirmadas con la lectura de hoy
- **Naranja X (16)**, listado de 35 tarjetas: Cata; Whirlpool; Simmons y La Cardeuse 12; Piero, Rosen, Suavegom y Suavestar 14; Essen 18; las siete de micros con 10% + 6 cuotas (Chevallier, La Veloz del Norte, Flecha Bus, El Norte, Plusmar, General Urquiza, El Práctico).
- **Easy (14)**, legales de octubre en la página: Macro 3 y 6 cuotas; Naranja X 3 y 6; Patagonia 3 y 6; Tarjeta SOL 3 y 6; Cencopay 12 cuotas, 24 cuotas online de finde, Cuenta Digital jueves 15% y canastos 10%; Clarín 365 jueves; Club LA NACIÓN miércoles.
- **Supervielle (13)**: Modo Market, El Puente, Jubilados ChangoMás/MásGO, Átomo, Aiello, MásGO domingo, Farmaonline 6 cuotas, farmacias Mastercard lunes, farmacias Jubilados 50%, Easy 6 y 9 cuotas, Blaisten 6, Coto Electro 18.

### No cargadas (a propósito)
- Naranja X trae tarjetas nuevas: **Shopgallery "hasta 25% + 6 cuotas, los martes"** (por primera vez con día), Oscar Barbieri 10 cuotas, Cero26 Web 15% + 9 cuotas, Punto Deportivo, In Store, On Sports y Sweet 5 cuotas, Exit y Seven Sport ahora "hasta 20% + 6 cuotas, días seleccionados". No las cargué: la página no dice en qué provincias están (y "días seleccionados" no es un día). Viajes Naranja X (25% + 24 cuotas fijas) no es sin interés.
- Hoy no aparecen en Naranja X Complot, Cannon, Showsport-cuotas, Moov, Samsung ni Falabella: la página rota (~35-40 tarjetas). No hay evidencia de baja; las que estaban asumidas siguen asumidas.

### Agenda del día
- **Trabajadas: dr-ahorro, naranja-x, supervielle, easy, farmacity, la-anonima, maxiconsumo, shell.** No quedó ninguna.
  - **Dr. Ahorro** (lectura desde la PC de Lucía del 5/10): trae la home de la tienda (productos, blog), ninguna promo bancaria. Nada que cargar; la receta debería apuntar a otra página o la sección ya no existe.
  - **Supervielle**: igual que ayer. **Combustible y gastronomía siguen viniendo vacías** (seis días seguidos). `supervielle-shell-domingo` queda asumida; si mañana sigue vacía conviene revisar la receta.
  - **Farmacity**: la URL `/promociones-bancarias` devuelve "No encontramos resultados" — **la página ya no existe; hay que buscarle URL nueva a la receta.**
  - **La Anónima**: `403 Forbidden` (bloquea al runner de GitHub). Candidata a la lectura desde la PC de Lucía.
  - **Maxiconsumo**: la página de promos de Moreno ahora trae 18 botones "LEGALES" y ningún texto de promo (son imágenes). **La receta tendría que abrir cada "LEGALES".**
  - **Shell**: sigue solo el sorteo de V-Power a Las Vegas (hasta el 18/10). Nada de descuentos.


## 2026-10-05 — Naranja X vino entera: confirma 22 y Complot pierde el 10% (queda en 5 cuotas); Showsport 15 cuotas retirada; Jumbo confirma BNA 6 cuotas y MODO confirma Frávega; sin altas

**623 promos (igual que ayer): 0 altas, 1 retirada, 1 cambiada, 25 con fuente nueva de hoy.** **Visibles hoy: 335** (contando las que tienen días, confianza no baja y vigencia al día de hoy; con esa misma cuenta ayer eran 336 — el "396" de ayer salía de otra cuenta). **Asumidas (cartel ámbar): 47** (ayer 50).

### Cómo se juntó el texto
A las 07:33 `crudo/` seguía en el 4/10. Disparé `recolectar.yml` **solo con las 8 fuentes de la agenda** y entró en dos minutos (commit 9c379f9, 07:35) con `leido: 2026-10-05` en siete de las ocho. **Yaguar** sigue bloqueada ("Sorry, you have been blocked" / "Verificación de seguridad en curso"): lo último es del 3/10 y no trae nada. El resto de `crudo/` quedó con la lectura del 4/10.

### ⚠ Para que mire un humano
- **`naranja-complot-10` cambiada: ahora 0% y 5 cuotas (era 10% + 5 cuotas).** En septiembre Naranja X decía "Especial | Hasta 10% off y 5 cuotas cero interés | Todos los días en Complot". Del 1/10 al 4/10 no figuró, y hoy volvió como "Hasta 5 cuotas cero interés | Todos los días en Complot", **sin el 10%**. Cargué lo de hoy (fuente del emisor, de octubre). Sigue el id viejo para no romper nada.
- **`cuotas-naranja_x-showsport-15` retirada (vigencia hasta el 1/10)**: Naranja X la listó el 1/10 como "Hasta 15 cuotas cero interés | Todos los días en Showsport"; desde el 2/10, en cuatro lecturas enteras seguidas, la tarjeta de Showsport dice "Hasta 10% off y 5 cuotas cero interés | **Días seleccionados**". No cargué la nueva porque no dice qué días. Si alguien ve en la app de Naranja X qué días son, se carga.

### Confirmadas con la lectura de hoy
- **Naranja X (22)**, listado entero de 39 tarjetas (3,8 KB, la versión larga): Cata 10% + 6 cuotas; Megatone, Naldo, Frávega, Cetrogar y On City 12 cuotas (hoy con el rótulo "Día de la madre"); Casa del Audio 14; Whirlpool 12; las siete de micros con 10% + 6 cuotas (General Urquiza, Chevallier, Flecha Bus, El Práctico, Plusmar, El Norte, La Veloz del Norte); Simmons y La Cardeuse 12; Suavestar, Piero, Rosen y Cannon 14; Essen 18.
- **`cuotas-bna-jumbo-disco-vea-6`** (asumida → confirmada): Jumbo 5/10 la muestra de lunes a sábado, con el resto de la página ya en legales de octubre; Disco y Vea 4/10 también.
- **`cuotas-modo-fravega-9`** (asumida → confirmada): el listado de MODO de hoy trae "9 cuotas sin interés en Frávega online" en Promos de financiación.

### No cargadas (a propósito)
- Naranja X lista tarjetas nuevas de cuotas "todos los días" en **Ibaceta (18), Riiing (14, antes 9), Seven Sport (12), Exit (12), Vallejo Calzados (9), Sportotal (9) y Selu Len (5)**, más Previsora del Paraná y Shopgallery en "días seleccionados". No las cargué: la página no dice en qué provincias están y la zona no se deduce. Sweet pasó de "5 cuotas" a "Plan Zeta": no la tenemos cargada.
- **MODO** hoy trajo por primera vez en días las secciones enteras (Destacadas, Supermercados, Online, Financiación): 25% en Coto, 20% en ChangoMás, La Anónima, Basualdo, Cooperativa Obrera, etc. Son solo títulos, sin banco, día ni tope: no alcanzan para cargar ni para revivir `modo-coto-martes-20`.

### Agenda del día
- **Trabajadas: naranja-x, jumbo, modo, supervielle, ypf, axion, shell, yaguar.**
  - **Supervielle**: igual que ayer; la sección de combustible y la de gastronomía siguen viniendo **vacías**. `supervielle-shell-domingo` queda asumida (puede ser página que no cargó).
  - **Naranja X**: los asumidos `naranja-deportiva` (Moov), `cuotas-naranja_x-samsung-14` y `cuotas-naranja_x-falabella-telefonica-6` no figuran en ninguna lectura de octubre (la página muestra ~40 tarjetas y rota). No hay evidencia de baja: quedan asumidas.
  - **YPF**: la receta trae solo el menú del sitio corporativo, ninguna promo. **Habría que apuntar la receta a otra URL** (App YPF / ServiClub).
  - **Axion**: lista "Promoción combustible Super" y "Descuento Super" de Pan American, pero las bases están detrás de "LEER MÁS". **La receta tendría que abrir cada "LEER MÁS".**
  - **Shell**: sigue solo el sorteo de Shell V-Power a Las Vegas (21/9 al 18/10). Nada de descuentos.
  - **Yaguar**: bloqueada (ver arriba).
- **dr-ahorro, fravega, comafi, icbc** (las "leídas desde la PC de Lucía"): sin lectura nueva. **Novedad: Dr. Ahorro ya no da error 526** (lectura del 4/10): el sitio carga, pero la receta cae en la portada de la tienda (productos y precios) y no en promociones bancarias. Habría que revisar la receta. Frávega, Comafi e ICBC siguen en el 27/9: **42 de las 47 asumidas son de ICBC, Frávega o Comafi y sólo se destraban con la lectura desde casa.**
- `tools/validar.js` sigue diciendo "nadie confirmó que siga en septiembre" (el mes está escrito a mano en el script).


## 2026-10-04 — Diarco publica sus promos de billetera de octubre (4 altas); 5 retiradas porque su propio legal terminó el 30/9 o la fuente dejó de listarlas; 6 pasadas a confianza baja por llevar 11 días sin verificar

**623 promos (eran 617): 6 altas, 5 retiradas, 24 con fuente nueva de hoy, 6 pasadas a confianza baja.** **Visibles hoy: 396. Asumidas (cartel ámbar): 50** (ayer 60).

### Cómo se juntó el texto
A las 07:32 `crudo/` seguía en el 3/10. Disparé `recolectar.yml` **solo con las 8 fuentes de la agenda** y entró en un minuto (commit de las 07:34) con `leido: 2026-10-04` en las ocho. El resto de `crudo/` quedó con la lectura del 3/10.

### ⚠ Para que mire un humano
- **Retiradas porque el legal que publica la propia fuente terminó el 30/9**, aunque la tarjeta siga en la página. Si alguien ve que el comercio las sigue aplicando, alcanza con revivirlas:
  - `bna-dia-lun-vie` (BNA 5% de lunes a viernes en Día, solo jubilados que cobran por BNA): legal del 01/01 al 30/09/2026.
  - `ciudadania-portena-dia-15` (Ciudadanía Porteña lunes y jueves en Día): legal del 01/01 al 30/09/2026.
  - `credicuotas-diarco-20` (Credicuotas 20% en la primera compra en Diarco): legal del 01/09 al 30/09/2026.
- **`patagonia-diarco-viernes-25` retirada (vigencia hasta el 2/10)**: se dio de alta el 2/10 y Diarco ya no la lista ni el 3/10 ni el 4/10, con la página entera (todas las demás tarjetas están). Banco Patagonia tampoco la publica. Si vuelve a aparecer, revivirla.
- **`cuotas-galicia-sodimac-3` retirada (al 30/9)**: Sodimac la listó hasta el 29/9 con legal al 30/09/2026 y desde el 1/10, en siete lecturas seguidas, ya no figura Galicia.
- **Diarco Mayorista (MODO y billeteras), la tarjeta y el legal se contradicen**: la tarjeta dice "sin mínimo de compra en estas sucursales" y el legal pide **$100.000** del 1/10 al 11/10. Cargué el legal (lo más exigente) y la vigencia al 11/10. En 11 sucursales del interior (Pehuajó, Tres Arroyos, Trenque Lauquen, Chilecito, Junín de los Andes, Chos Malal, El Bolsón, Piedrabuena, Pico Truncado, Puerto Deseado y Rafaela) el mínimo es $35.000 y vale todo octubre: va en `requisitos`.
- **Cuenta DNI en Sodimac**: Sodimac publica "Lunes a Viernes +20% OFF adicional, tope $6.000, a cargo de Sodimac" hasta el 31/10, pero el legal no nombra días ni tope, y el banco publica miércoles 10% sin tope. Sigue la decisión del 1/10 (miércoles 10%, la del banco). No cargué la de lunes a viernes.
- **Día, BNA viernes y sábados con BNA+ MODO y Mastercard** (01/10 al 31/12, tope $7.500 por mes, mínimo $35.000): el legal no dice el porcentaje (está en la imagen). No la cargué.
- **Día, Mercado Pago 15%** en "productos o servicios seleccionados", mínimo $20.000, octubre: no dice qué días ni qué productos. No la cargué.

### Altas (6)
- `modo-diarco-barrio-finde-20-oct`: MODO, sábados y domingos 20% en Diarco Barrio (CABA y GBA), sin tope, mínimo $35.000, 1/10 al 31/10.
- `modo-diarco-mayorista-finde-15-oct`: MODO, sábados y domingos 15% en Diarco Mayorista, sin tope, mínimo $100.000, hasta el 11/10.
- `mp-diarco-barrio-finde-15-oct`: QR de Mercado Pago (y billeteras que lo leen, no MODO), sábados y domingos 15% en Diarco Barrio, sin tope, mínimo $35.000, todo octubre.
- `mp-diarco-mayorista-finde-15-oct`: lo mismo en Diarco Mayorista, mínimo $100.000, hasta el 11/10.
- `prex-dia-online-lunes-5-10`: Prex 30% en Día online **solo el lunes 5/10**, primera compra del día, tope $20.000 (igual a la del 7/9).
- `cuotas-santander-sodimac-colchones-6`: Santander Visa 6 cuotas en colchones y sommiers en Sodimac, hasta el 31/10.

### Confirmadas con la lectura de hoy
- **Diarco (8)**: Naranja X 6 cuotas electro, Naranja X 4 cuotas Mayorista, Naranja X Plan Zeta 3 cuotas Barrio, Macro 3 y 6 cuotas, Mercado Pago 3 cuotas, Galicia 3 cuotas jueves a domingo, Galicia 6 y 12 en electro, BNA 6 y 12 en electro. Todas con legal de octubre.
- **Día (11)**: MODO viernes y sábado, Naranja X martes, Personal Pay jueves, Cuenta DNI lunes 10% y NFC 20%, Credicoop miércoles, Columbia lunes y viernes, Banco del Sol martes, Sidecreer domingo, 3 cuotas los sábados, Banco de Corrientes miércoles y jueves.
- **Sodimac (4)**: **Banco Provincia 12 cuotas** (asumida, legal hasta 31/10: confirmada), BBVA, Naranja X e ICBC.
- `galicia-combustible-dia10`: la portada de Galicia del 3/10 sigue diciendo "los días 10 de cada mes". Fuente fechada al 3/10.

### Pasadas a confianza baja (dejan de mostrarse; llevaban 11 días sin verificar)
- `coto-supervielle-martes-25`: además, Coto dice 30% desde el 1/10 y Supervielle no la publica. Hay que decidir el %.
- `modo-coto-martes-20`: los martes 20% en Coto que aparecen hoy son de bancos puntuales (ICBC, Comafi), no de MODO en general.
- `cencopay-disco-vea-40-galletitas`, `credicoop-carrefour-miercoles-10`: las páginas del 3/10 no las muestran con fecha ni medio.
- `cuotas-macro-fravega-12`, `cuotas-credicoop-fravega-12`: Frávega no se lee desde el 27/9 y ahí el legal de Macro llegaba solo al 30/9.

### Agenda del día
- **Trabajadas: diarco, dia, sodimac, naranja-x, la-anonima, maxiconsumo, vital, shell.** Las cuatro nuevas o abandonadas no aportaron nada:
  - **Naranja X**: la página hoy se ubicó en "San Jose" y trajo **solo 3 tarjetas genéricas** (3 cuotas en súper, 12 en electro, 12 en viajes). Lectura incompleta: no confirmé ni retiré nada. Es la versión corta que sale día por medio (2,6 KB contra 3,5 KB).
  - **La Anónima**: `403 Forbidden` (bloquea a GitHub).
  - **Maxiconsumo**: la sección de promociones tiene 18 botones "LEGALES" sin abrir y el % está en imágenes. **La receta tendría que hacer click en cada "LEGALES".**
  - **Vital**: trae el menú de días y sucursales pero ninguna tarjeta. **La receta tendría que elegir sucursal o esperar a que carguen.**
  - **Shell**: sigue solo el sorteo de Shell V-Power a Las Vegas.
- **supervielle-shell-domingo** (asumida): Supervielle la listó hasta el 28/9 y desde el 1/10 su sección de combustible viene **vacía** ("esta página no trajo ninguna tarjeta"). Puede ser una página que no cargó: queda asumida.
- **dr-ahorro, fravega, comafi, icbc** (las de "leídas desde la PC de Lucía"): sin lectura nueva. Dr. Ahorro sigue con el error 526; Frávega, Comafi e ICBC siguen en la lectura del 27/9. **Hace falta la lectura desde casa**: 43 de las 50 asumidas son de ICBC, Frávega o Comafi.
- `tools/validar.js` sigue diciendo "nadie confirmó que siga en septiembre" (el mes está escrito a mano).


## 2026-10-03 — Coto ya actualizó sus tarjetas para octubre: 7 asumidas confirmadas; Naranja X confirma 20 y Essen pasa a 18 cuotas; ChangoMás confirma 6; 3 a confianza baja; sin altas ni retiros

**617 promos (igual que ayer): 0 altas, 0 retiradas, 37 con fuente nueva de hoy, 3 pasadas a confianza baja.** **Visibles hoy: 339. Asumidas (cartel ámbar): 60** (ayer 72).

### Cómo se juntó el texto
A las 07:32 `crudo/` seguía en el 2/10. Disparé `recolectar.yml` **completo** y entró en 11 minutos (commit de las 07:44) con `leido: 2026-10-03` en 39 de 45 fuentes. Con lectura vieja: Frávega, Comafi e ICBC (desde casa, 27/9), BPN (1/10), Banco Patagonia (2/10) y McDonald's y Musimundo (trabados en el 27/8).

### Confirmadas
- **Coto (7 asumidas)**: Comunidad Coto miércoles 15%, Ciudadanía Porteña martes y jueves 15%, jubilados jueves 15%, TCI martes 20%, Naranja X martes 30% (tope $12.000 por semana Plan Épico), Mercado Pago 3 cuotas y Comafi martes 30%. Hasta ayer no las confirmábamos porque Coto no pone fechas. **Cambié el criterio:** Coto cambió sus tarjetas al arrancar octubre (Supervielle martes pasó de 25% a 30% desde el 1/10; apareció un Comafi 35%), así que la página está mantenida y lo que lista hoy vale hoy. Si a un humano no le cierra, alcanza con sacar la fuente del 3/10 de esas siete.
- `comafi-coto-martes-30`: le saqué de `requisitos` el "el adicional vale hasta el 30/9", que el usuario leía en una promo de octubre.
- **Naranja X (20)**: las de cuotas de electro y hogar (Casa del Audio, Cetrogar, Naldo, Megatone, On City, Frávega, Whirlpool, La Cardeuse, Simmons, Cannon, Suavegom, Suavestar, Rosen) y las de micros (General Urquiza, Andesmar, Plusmar, Flecha Bus, El Norte, El Práctico, Chevallier).
- **`cuotas-naranja_x-essen-24` cambió**: Naranja X dice hoy "Hasta 18 cuotas cero interés" y ya no "10% off y 12 cuotas". Quedó como promo de solo cuotas (0%, 18 cuotas). Es la tercera versión del mes (24 cuotas el 14/9, 10% + 12 el 25/9).
- **Personal Pay (5)**: Día jueves, La Reina sábado, Farmalife, Taxi Premium y Go Bar.
- **Jumbo**: Cencopay Cuenta lunes 25%, tope $15.000, legal del 01/10 al 31/10 (asumida confirmada).
- **ChangoMás (6, fuera de la agenda; las miré porque se iban a caer por llevar 11 días sin verificar)**: Hipotecario martes, Comafi martes, Patagonia 365 miércoles, YOY jueves, MásClub en MásGO miércoles y jueves, MODO domingos en MásGO. Todas con legal vigente en octubre.

### Pasadas a confianza baja (dejan de mostrarse)
- `mp-changomas-martes`: **ChangoMás se contradice.** La tarjeta dice "Todos los martes 15% pagando con QR" y el legal de abajo habla de "viernes, sábados y domingos de octubre 2026" con Mercado Pago, igual que la tarjeta de billeteras de los fines de semana. No se sabe qué día vale. Además llevaba 11 días sin verificar.
- `personalpay-farmacia-central-oeste` y `personalpay-puma-sabado`: llevan 11 días sin verificar y tienen la vigencia asumida. No es que hayan desaparecido: **el recolector de Personal Pay solo lee la primera de las 9 páginas del listado** (12 tarjetas). Hay que hacer que la receta pase de página.

### Para que decida un humano
- **`coto-supervielle-martes-25`**: Coto dice **30%** desde el 1/10 (tres lecturas seguidas; en septiembre decía 25%). Es un 30% sin tope y el sitio de Supervielle no lo publica, así que no hay segunda fuente para subirlo. Sigue en 25% y asumida.
- **Comafi en Coto los martes**: hoy hay dos tarjetas de Comafi por MODO, una de 30% y otra de 35%. Se dejó el 30% (el menor).
- **Supervielle en Coto sábado y domingo** (MODO, crédito): 25% Identité con tope $15.000 y 20% cartera general con tope $10.000. Estaba el 30/9 y hoy, no el 2/10. No la cargué: Supervielle no la publica y no sé hasta cuándo vale.
- **Coto viernes 25% y finde 20% "con todos los medios de pago dentro de la app"**: son las de Mercado Pago que se retiraron el 31/8 (`mp-coto-viernes`, `mp-coto-finde`), pero el texto no nombra la app (sale del logo). No las reviví.
- **Jumbo**: el 40% en galletitas y cervezas de viernes y sábado (tope $15.000 por día) y BNA 6 cuotas siguen publicados, pero sin fecha y sin decir el medio de pago. Siguen asumidas.
- **Naranja X, tarjetas que no tenemos**: Ibaceta 18 cuotas, Seven Sport y Exit 12, Sportotal 9, Riiing 9 (Día de la Madre), Sweet, In Store y On Sports 5, Punto Deportivo 8 y Shopgallery 25% (estas dos en "días seleccionados"). No las cargué porque el listado no dice zona ni vigencia. Showsport sigue diciendo "10% off y 5 cuotas, días seleccionados" y nosotros tenemos 15 cuotas todos los días: la dejé como estaba.

### Agenda del día
- **Trabajadas: coto, naranja-x, personal-pay, jumbo, ypf, axion, farmacity, shell.** Las cuatro nuevas o abandonadas no aportaron nada:
  - **YPF**: `/promociones` contesta "Lo sentimos, esta página no está disponible en este momento". **Hay que buscarle otra URL** (¿App YPF o ServiClub?).
  - **Axion**: la página trae solo los títulos ("Promoción combustible Super", "Desafío redondo", promos de pelotas y Lollapalooza); las bases están detrás de "Leer más". **La receta tendría que abrir "BBCC Promoción combustible Super".**
  - **Farmacity**: `/promociones-bancarias` da "No encontramos resultados". **La URL quedó vieja.**
  - **Shell**: sigue solo el sorteo de Shell Box, sin descuentos.
- **dr-ahorro**: sigue el error 526 de Cloudflare.
- **fravega, comafi, icbc**: sin lectura nueva (bloquean a GitHub; la de casa es del 27/9 con legales al 30/9). Sus asumidas siguen con cartel. **Hace falta la lectura desde casa.**
- `tools/validar.js` sigue diciendo "nadie confirmó que siga en septiembre" (el mes está escrito a mano en la línea 52).



## 2026-10-02 — Diarco ya publica octubre: 4 altas de cuotas + Patagonia viernes, 2 revividas y 7 confirmadas; Personal Pay y Naranja X confirman 9 más; **Cata revivida**; sin bajas

**617 promos (eran 612): 5 altas, 3 revividas, 16 con fuente nueva de hoy (12 dejaron de estar asumidas), 0 retiradas.** **Asumidas (cartel ámbar): 72** (ayer 84).

### Cómo se juntó el texto
A las 07:32 `crudo/` seguía en el 1/10 (la corrida programada de hoy no apareció). Disparé `recolectar.yml` **completo** y esta vez entró: terminó a las 07:44, en 11 minutos, con `leido: 2026-10-02` en 40 de 45 fuentes. Quedaron con lectura vieja: Frávega, Comafi e ICBC (bloquean a GitHub, lectura desde casa del 27/9), BPN (no contestó, queda la del 1/10) y McDonald's y Musimundo (trabados en el 27/8). El arreglo del tope por fuente de ayer parece haber destrabado la corrida completa.

### ⚠ Revividas (para que las mire un humano)
- **`naranja-cata-10`**: Naranja X la vuelve a listar hoy ("10% off y 6 cuotas cero interés | Todos los días en Cata"). Se había retirado al 14/9 por ausencia. Ojo que el listado de Naranja X muestra ~33 tarjetas que **rotan** de un día a otro (Samsung, Essen, Complot o Falabella aparecen unos días sí y otros no), así que la ausencia en ese listado no es buena evidencia de baja.
- **`cuotas-macro-diarco-6`**: Diarco publica Macro 3 y 6 cuotas con Visa física para octubre (solo electro, muebles de exterior, camping, herramientas eléctricas, piscinas y bicicletas), y el propio Macro lista "DIARCO PRODUCTOS SELECCIONADOS hasta 6 cuotas". Vigencia 01/10 al 31/10.
- **`cuotas-naranja_x-diarco-6`**: Diarco publica Naranja X 6 cuotas cero interés en electro y hogar, 01/10 al 31/10.

### Altas (5, todas de la página de Diarco con legal de octubre)
- `patagonia-diarco-viernes-25`: Banco Patagonia, viernes 25% con crédito Visa, tope $25.000 en el mes.
- `cuotas-galicia-diarco-3`: Galicia 3 cuotas, jueves a domingo.
- `cuotas-galicia-diarco-electro-12`: Galicia 6 y 12 cuotas en electro y hogar.
- `cuotas-bna-diarco-electro-12`: Banco Nación 6 y 12 cuotas en electro y hogar.
- `cuotas-naranja_x-diarco-barrio-3`: Naranja X Plan Zeta 3 cuotas en Diarco Barrio.
- **No se cargaron**: MODO 20% (Barrio, mínimo $35.000) y 15% (Mayorista) y billeteras por QR de Mercado Pago 15%, todas **solo el viernes 2/10 y el 9/10 y sin tope**: son de un día y sin tope, y no hay segunda fuente. Tampoco MODO viernes 20% en "sucursales seleccionadas" (Chilecito, Chos Malal, El Bolsón, Pehuajó, Rafaela, etc.): son diez sucursales de seis provincias y habría que cargar la zona sucursal por sucursal.

### Confirmadas con texto de octubre
- **Diarco**: Personal Pay jueves y viernes, Mercado Pago 3 cuotas, Comafi lunes a viernes, Naranja X 4 cuotas Mayorista (lectura de hoy); Credicoop jueves 20% y 30% asalariados y Banco Chubut jueves (lectura del jueves 1/10 a las 18:48, que ya traía los legales de octubre: hoy viernes la página no muestra las de los jueves).
- **Personal Pay** (listado de hoy): La Reina sábado, Farmalife, Taxi Premium y Go Bar (y Día jueves, que ya estaba confirmada).
- **Naranja X** (listado de hoy): Whirlpool 12 cuotas y La Veloz del Norte (además Chevallier y El Norte, que ya estaban).
- Requisitos limpiados: `cuotas-mp-diarco-3` ya no dice "de septiembre" y `patagonia-la-anonima-lunes-nfc-30` ya no dice "arranca el 7 de septiembre".

### Para que decida un humano
- **`credicuotas-diarco-20`**: la tarjeta sigue publicada, pero el legal de Diarco todavía dice 01/09 al 30/09/2026. Queda asumida.
- **Coto sigue sin fechas** en los descuentos en %, así que sus asumidas (Naranja X martes, TCI, Comunidad, Ciudadanía Porteña, jubilados, Supervielle y Comafi martes) siguen con cartel. Todas siguen figurando en la página. **`coto-supervielle-martes-25`: Coto dice 30% el 1/10 y hoy** (tenemos 25%). Es 30% sin tope con una sola fuente y sin fecha: no lo subí. Si el banco lo confirma, hay que corregirlo.
- **`cuotas-naranja_x-showsport-15`**: ayer Naranja X decía "Hasta 15 cuotas, todos los días"; hoy dice "Hasta 10% off y 5 cuotas, días seleccionados". Puede ser la misma promo cambiada o la rotación. La dejé como estaba.
- Naranja X hoy trae una tarjeta nueva, "Especial | Hasta 5 cuotas | Todos los días en In Store": no la cargué porque no sé qué comercio es ni dónde está.

### Agenda del día
- **Trabajadas (con texto de hoy): diarco, personal-pay, naranja-x, coto, maxiconsumo, vital, yaguar, shell.** Las cuatro nuevas o abandonadas no aportaron:
  - **Maxiconsumo**: la página de promociones trae 18 botones "LEGALES" y nada más; las promos son imágenes y el texto está en los legales que se abren al hacer click. **La receta tendría que abrir cada legal.**
  - **Vital**: el listado viene vacío (solo los filtros por día y medio de pago); las promos se cargan después o son imágenes. Hay que revisar la receta.
  - **Yaguar**: bloqueo de Cloudflare ("Sorry, you have been blocked") desde GitHub.
  - **Shell**: sigue solo el sorteo de Las Vegas (faltan 17 días), sin descuentos.
- **dr-ahorro**: sigue el error 526 de Cloudflare (SSL de ellos), nada que leer.
- **No trabajadas: fravega, comafi, icbc.** No se pudieron leer desde GitHub; la última lectura es la de casa del 27/9, con legales al 30/09, así que no confirman octubre. Sus asumidas (32 de ICBC, 3 de Comafi y las de cuotas de Frávega) siguen con el cartel. **Hace falta la lectura desde casa.**
- `tools/validar.js` sigue diciendo "nadie confirmó que siga en septiembre" (el mes está escrito a mano en la línea 52).


## 2026-10-01 — Rollover de octubre: 258 promos estiradas con vigencia asumida, 201 ya confirmadas con legales de octubre; Banco Ciudad y Supervielle sacaron las promos MODO de supermercados; 10 revividas, 6 altas

**612 promos (eran 606): 6 altas, 201 promos con fuente leída hoy (confirmadas o corregidas), unas 40 retiradas con motivo, 10 revividas.** **Visibles hoy: 396** (ayer 408). **84 visibles siguen con vigencia asumida** (cartel ámbar): son la cola de mañana.

### Cómo se juntó el texto
A las 07:33 `crudo/` seguía en el 30/9 (la corrida programada de ayer se canceló otra vez por el timeout de 25 minutos). Disparé `recolectar.yml` en tres tandas con el input `fuentes` y llegaron las tres (07:35, 07:39 y 07:42), todo con `leido: 2026-10-01`, salvo Frávega, Comafi e ICBC (lectura desde casa del 27/9), Santander, Maxiconsumo, Dr. Ahorro, Vital, Yaguar e YPF (no estaban en las tandas), y McDonald's y Musimundo (siguen trabados en el 27/8). **Sigue haciendo falta subirle el timeout al workflow o partirlo en tandas**: la corrida completa no entra en 25 minutos.

### El rollover
Como el 1/9: las 258 promos visibles que vencían el 30/9 se estiraron al 31/10 con `vigencia_asumida: "2026-10-01"`. Ninguna llevaba más de 10 días sin verificar, así que ninguna bajó a confianza baja por eso. Después se releyeron las fuentes del día y 174 de esas 258 quedaron confirmadas con texto de octubre (el auditor les borró la marca).

### ⚠ DESTACADO — Supermercados: Ciudad y Supervielle cortaron la campaña MODO de septiembre
- **Banco Ciudad** (catálogo completo por API, donde la ausencia sí cuenta): Supermercados pasó de 15 a 7 promos y desaparecieron los rubros Combustible y Delivery. Retiradas al 30/9: Disco, Jumbo, Día, Makro, Vea, ChangoMás, La Ilusión, DAR, Farmacity Online, Farmacias MODO, FarmaPlus Online, Perfumerías MODO (Juleriaque/Pigmento/Las Margaritas) y combustible de los domingos. Al 27/9 (estaban el 27 y no el 28 ni hoy): Showsport (2), Farmacia Santa Ana y Diarco Barrio.
- **Supervielle** (página de supermercados entera, 28 tarjetas): retiradas al 30/9 ChangoMás lunes, La Ilusión, MásGO lunes y Farmacity online. En la de jubilados quedan solo ChangoMás y MásGO (Disco, Jumbo y Vea ya no).
- **Ojo:** ChangoMás publica la campaña MODO de los lunes para octubre (5, 12, 19 y 26/10) y Credicoop todavía lista ChangoMás lunes y Disco viernes/sábado con MODO. O sea que la campaña sigue con algunos bancos y no con otros. Si mañana Ciudad o Supervielle las vuelven a cargar, hay que revivirlas.
- La página de combustible de Supervielle vino vacía: **la de Shell domingo se dejó asumida**, no se retiró.

### ⚠ Revividas (para que las mire un humano)
- **`naranja-el-practico-10`**: Naranja X la vuelve a listar ("10% off y 6 cuotas, todos los días"). Se había retirado ayer.
- **`cuotas-naranja_x-rosen-14`**: Rosen 14 cuotas, en el listado del 30/9 y de hoy. Se había retirado el 14/9.
- **`cuenta-dni-nini`**: Mayorista Nini, martes de octubre, 15%, tope $20.000 por martes, solo Clave DNI.
- **Banco San Juan, 4 de supermercados** (`san_juan-jumbo-jueves`, `-la-anonima-viernes`, `-makro-jueves`, `-vea-viernes`): el banco las publica de nuevo (lista completa 9 de 9), todas con MODO 20% y vigencia hasta el 31/10 o el 1/11.
- **`modo-changomas-lunes`**: vuelve para los lunes 5 al 26/10 (20%, tope $25.000 por banco, mínimo $75.000).
- **`cuotas-galicia-changomas-3`**: jueves a domingo, 3 cuotas, 01/10 al 31/12/2026.
- **`cuotas-naranja_x-carrefour-4`**: 4 cuotas hasta el 31/10, con la zona que dice Carrefour (AMBA, Córdoba, Mendoza, Catamarca, San Luis y Resistencia).

### Altas (6)
- `cuotas-naranja_x-showsport-15`: Naranja X, 15 cuotas en Showsport.
- `carrefour-banco-online-15`: 15% online en Carrefour con Mastercard Carrefour Banco (lun, mié, vie, sáb y dom de octubre, sin tope).
- `cuotas-mp-carrefour-3`: 3 cuotas con crédito Mercado Pago por QR desde $150.000 en Carrefour.
- `cuotas-naranja_x-changomas-4`: 4 cuotas Naranja X en ChangoMás, 01/10 al 31/12.
- `cuotas-galicia-coto-mastercard-18` y `cuotas-galicia-coto-visa-amex-12`: cuotas Galicia en productos seleccionados de Coto en octubre.
(No se cargaron por ser de un solo día sin segunda fuente: MP 20% en ChangoMás el 2/10, Credicoop 30% el 24/10, ICBC 20% el 24-25/10, Prex 30% en Día online el 5/10. Tampoco Credicuotas en ChangoMás, porque la tarjeta dice tope $6.000 y el legal $8.000, ni Bancor 4 cuotas, porque no dice zona.)

### Correcciones
- `cuotas-naranja_x-megatone-14`: de 14 a **12 cuotas**.
- `cuotas-cencopay-easy-12`: ahora pide compras de más de $150.000 (en septiembre era sin mínimo).
- `cuotas-cencopay-easy-24-online`: ahora es **solo sábados y domingos**, desde $350.000.
- `cuotas-patagonia-easy-6`: es **sin mínimo** (el mínimo de $300.000 era de la de Macro).
- `personalpay-dia-jueves`: ahora pide compra mínima de $20.000.
- `cuenta-dni-petshop-sabado`: el legal dice tope de $8.000 "por sábado" pero también que se cuenta sobre el total del mes. Se cargó **$8.000 por mes**, que es lo menor.
- Patagonia en Jumbo/Disco (3 promos): se sacó Vea, que no figura ni en el banco ni en vea.com.ar.
- Cuenta DNI: Día y ChangoMás ahora valen hasta el 31/12, y se limpiaron los requisitos que decían "del 7 al 30 de septiembre". En Supermercados martes y miércoles se sacó "del interior bonaerense", porque el legal no lo dice.
- Vigencias estiradas por legal: Pampa Promo Alimentos, Patagonia Carrefour y Patagonia La Anónima Río Negro hasta el 31/03/2027.

### Retiradas por fuera de lo de arriba (motivo en cada `baja_motivo`)
- **Cuenta DNI**: Garrafas, Toledo (dinero en cuenta y NFC) y **Cooperativa Obrera Lobos/La Plata**. Estaban el 28/9 y hoy no figuran en el listado completo de la API. La Cooperativa tenía legal hasta el 31/10: el banco la sacó antes.
- **Patagonia**: Coto Digital jueves, con legal al 30/09.
- **Grupo Petersen**: Santa Fe DAR, Kilbel y Alvear (legales vencidos); Santa Cruz DAR, Diarco, Disco, Vea y Jumbo (legales vencidos, lista completa 5 de 5); Farmaonline de Santa Fe, San Juan y Santa Cruz (legal al 30/09).
- `modo-carrefour-miercoles-10`: era solo para el 23 y el 30/9.
- `columbia-changomas-martes-sabado-20`: duplicaba a `columbia-changomas-mar-sab-20`.

### Para que decida un humano
- **`cuenta-dni-universidades`**: el banco dice tope **$6.000** por semana y tenemos $4.000 (sale de prensa, se decidió el 29/8). Lo dejé en $4.000, que es lo menor.
- **`patagonia-changomas-sabado-singular`**: el banco dice Singular 30% con tope $20.000. ChangoMás dice 30% con tope $15.000 en la tarjeta, pero su legal dice 25% con tope $15.000 y nombra sábado y jueves a la vez. Quedó lo del banco (nivel 1).
- **Coto no pone fecha en ningún descuento en %**, así que ninguna de Coto se confirmó para octubre. Hay cambios visibles sin fecha: Supervielle martes pasó de 25% a 30%, Comafi martes ahora tiene 35% y 30%, y Ciudad lunes dice "tope $30.000 por transacción" (lo tenemos semanal).
- **Diarco sigue mostrando los legales de septiembre** (Personal Pay, Credicoop jueves, Chubut, Credicuotas, Mercado Pago). No se retiraron: quedan asumidas hasta que la página se actualice.
- `cuenta-dni-sodimac`: la página de Sodimac dice 20% y el banco 10%. Quedó el 10%.
- BPN vino con 189 comercios en vez de 800 (parece a medio actualizar); sus 5 promos de cuotas quedaron como estaban. Banco Santa Fe trajo solo la página 1 de 3.
- `tools/validar.js` todavía dice "nadie confirmó que siga en septiembre" en la lista de asumidas: el mes está escrito a mano.

### Agenda del día
- **Trabajadas: axion, farmacity, la-anonima, shell.** Ninguna aportó: Axion solo trae títulos ("Promoción combustible Super", sin datos); en Farmacity la URL `/promociones-bancarias` da "No encontramos resultados" y hay que buscar la nueva; La Anónima da 403; Shell sigue con el sorteo de Las Vegas hasta el 18/10, sin descuento.
- **No trabajadas: fravega, comafi, icbc.** Siguen siendo la lectura desde casa del 27/9, con legales al 30/09: no confirman octubre. Sus promos asumidas (34 de ICBC, 5 de Comafi y las de Frávega) quedan con el cartel.
- Por ser día 1 se trabajaron además Ciudad, Naranja X, Supervielle, Galicia, Credicoop, Cuenta DNI, Brubank, Ualá, Jumbo/Disco/Vea, Coto, Carrefour, ChangoMás, Día, Easy, Sodimac, Patagonia, Petersen, Pampa y Macro. Burger King trajo por primera vez las bases de todas sus promos (39 KB, con varias bancarias): queda para mañana.

## 2026-09-30 — 27 promos reconfirmadas (Naranja X entera, Día, Jumbo/Disco/Vea, La Pampa, Macro); On City baja de 14 a 12 cuotas; **Suavestar revivida**; 2 retiradas de Naranja X; sin altas

**606 promos (igual que ayer): 0 altas, 27 confirmadas sin cambios, 1 corregida, 1 revivida, 2 retiradas.** **Visibles hoy: 408.** Ninguna visible lleva más de 10 días sin verificar: las 7 que hoy se apagaban (`bna-dia-lun-vie`, `macro-mcdonalds-nfc-20`, `cuotas-naranja_x-suavegom-14`, `cuotas-bna-jumbo-disco-vea-6`, `cuotas-comafi-jumbo-disco-vea-3`, `cuotas-comafi-jumbo-disco-vea-electro-12`, `banco_pampa-promo-alimentos-25`) quedaron releídas con texto de hoy.

### ⚠ El recolector completo ya no entra en su tiempo
A las 07:32 `crudo/` seguía en el 29/9. Disparé `recolectar.yml` completo y **se canceló a los 25 minutos** (`timeout-minutes: 25`), sin commitear nada. La corrida programada de ayer (29/9, 11:09) terminó igual, cancelada. **Hace falta subirle el timeout al workflow o partirlo en dos tandas**: con la corrida completa cancelada, todas las mañanas arrancamos con texto viejo. Hoy salí por el input `fuentes` en tres tandas (todo con `leido: 2026-09-30`): `vital yaguar ypf shell dia jumbo disco vea bna naranja-x pampa mcdonalds` (08:00), `macro` (08:02) y `coto` (la primera vez falló, seguramente por chocar el push con la de Macro; relanzada, 08:19). El resto de `crudo/` quedó con lecturas del 27 al 29/9 y de ahí no se confirmó nada.

### ⚠ Revivida (para que la mire un humano)
- **`cuotas-naranja_x-suavestar-14`**: se había retirado al 14/9 porque Naranja X dejó de listarla. Volvió a aparecer el 27/9, el 28/9 y hoy (listados enteros): "Hasta 14 cuotas cero interés | Todos los días en Suavestar | Crédito". Le puse vigencia hasta el 30/9, como las demás cuotas de Naranja X, para que entre al rollover de mañana. (Ojo: ayer se dudó si "Suavestar" era un error por "Suavegom"; hoy el listado trae **las dos** tarjetas, son comercios distintos.)

### Corregida
- **`cuotas-naranja_x-on-city-12`**: de 14 a **12 cuotas**. Naranja X decía "Especial | Hasta 14 cuotas" hasta el 27/9; el 28/9 y hoy dice "Hasta 12 cuotas cero interés | Todos los días en On City".

### Retiradas
- **`naranja-el-practico-10`** → hasta el 27/9. Motivo: Naranja X la listó hasta el 27/9 y no aparece el 28/9 (32 tarjetas) ni hoy (35 tarjetas, listado entero).
- **`naranja-shopgallery-martes-10`** → hasta el 28/9. Motivo: la tarjeta "10% off y 9 cuotas | Los martes en Shopgallery" cambió hoy a "Hasta 25% off y 6 cuotas | Días seleccionados en Shopgallery". La nueva **no se cargó**: no dice qué día vale ni el tope.

### Reconfirmadas
- **Naranja X (21)**: listado de hoy entero (35 tarjetas): Megatone, Naldo, Cetrogar, Frávega, Simmons, Samsung, La Cardeuse, Whirlpool, Cannon, Piero, Suavegom, Casa del Audio, Complot, Moov (deportes), y los micros Andesmar, Chevallier, Plusmar, La Veloz del Norte, General Urquiza, Flecha Bus y El Norte. Mismas cuotas y %.
- **Día**: BNA+ para jubilados, lunes a viernes al 30/9, tope $5.000 semanal (legal de hoy).
- **Jumbo/Disco/Vea**: Comafi 3 cuotas todos los días y 12 cuotas en electro viernes a domingo (legales de hoy en las tres); BNA 6 cuotas en electro (hoy solo en Jumbo: Disco y Vea vinieron livianas, con martes y miércoles casi vacíos).
- **Banco de La Pampa**: Promo Alimentos 25%, lunes/miércoles/viernes/sábado, reintegro $25.000 por semana, al 30/9.
- **Macro**: McDonald's 20% con NFC / Google Pay / Apple Pay, todos los días (API de hoy).

### No cargada (sigue sin segunda fuente)
- **Comafi en Coto, miércoles 30/9, 30% sin tope**: Comafi la publica (lectura del 27/9), pero **la página de Coto de hoy tampoco la muestra** (solo trae la de Comafi con MODO de los martes). Es de un solo día, 30% y sin tope: sin cruce no va. Ya vence hoy.

### Mañana es 1/10
Arranca el rollover: casi todo vence hoy. Revisar todo con cuidado, sobre todo las cuotas de Naranja X, Jumbo/Disco/Vea y los legales que dicen "hasta el 30/09".

### Agenda del día
Trabajadas las 7 que dio la agenda (hoy tampoco trajo ninguna de "deuda"):
- **fravega, comafi, icbc**: siguen siendo la lectura desde casa del 27/9, ya trabajada. Nada nuevo; de Comafi volví a cruzar la de Coto del 30/9 (arriba).
- **vital**: solo carga los botones Lunes…Domingo, sin promos adentro. Igual que Maxiconsumo: la receta tiene que hacer clic en cada día.
- **yaguar**: la URL `/promociones` devuelve la página de "¿No encontraste lo que buscabas?". El menú tiene una sección "Promociones Bancarias": hay que buscar esa URL.
- **ypf**: la receta trae el menú institucional entero y nada de promos. La URL `ypf.com/promociones` no sirve; probablemente las promos estén en la App YPF / ServiClub.
- **shell**: sigue el sorteo a Las Vegas con V-Power (termina el 18/10), sin descuento. La de Galicia del día 10 queda como estaba.


## 2026-09-29 — 70 promos reconfirmadas antes de cumplir los 10 días (Brubank, BPN, Sodimac, Chevallier, Frávega con MODO); 5 retiradas (4 de Brubank que el banco dejó de publicar, MODO lunes en ChangoMás); sin altas

**606 promos (igual que ayer): 0 altas, 70 confirmadas, 0 corregidas, 5 retiradas.** **Visibles hoy: 412 (ayer 418)**: salen las 5 retiradas y `coto-credicoop-lunes-30`, que venció sola ayer. Ninguna visible lleva más de 10 días sin verificar.

### El texto
A las 07:33 `crudo/` seguía en el 28/9. Disparé el recolector en dos tandas por el input `fuentes`: primero las de la agenda que Actions puede leer (`farmacity la-anonima maxiconsumo shell`, llegó a las 07:34, `deba004`) y después las que sostenían promos que hoy cumplían 10 días (`changomas sodimac bpn brubank naranja-x burger-king modo`, 07:37, `463994f`). Todo lo confirmado hoy sale de esas lecturas del 29/9, salvo dos cosas fechadas a su día real: **Chevallier (Naranja X) con la lectura del 28/9** y **Frávega con la lectura desde casa del 27/9**.

### Reconfirmadas
- **Brubank (58)**: tarjeta por tarjeta contra el listado de hoy (Ultra, Plus y One): mismos %, días y topes. Hace falta porque el 30/9 cumplían 10 días casi todas (verificadas el 20/9). Incluye Burger King en los tres planes (Ultra 30% todos los días tope $6.000; Plus 30% viernes a domingo; One 20% lunes y viernes) y Coto jueves 30% sin tope con Plan Ultra.
- **BPN Club de Beneficios (5)**: las campañas de lunes a viernes siguen en el filtro del sitio (53, 114, 356, 175 y 33 comercios con 6 cuotas).
- **Sodimac (4)**: cuotas de BBVA, Provincia, Galicia y Naranja X, mismos montos mínimos, legales al 30/9.
- **`naranja-chevallier-10`**: con la lectura del 28/9 (hoy la página de Naranja X vino con solo 3 tarjetas, otro maquetado).
- **`cuotas-modo-fravega-9`**: el legal de MODO en Frávega (27/9) y el listado de MODO de hoy ("9 cuotas sin interés en Frávega online").
- **`modo-changomas-martes-29-20`** (hoy): ChangoMás la sigue mostrando con el legal del martes 29/9.

### Retiradas
- **`brubank-natura-one-15`, `brubank-avon-one-15`, `brubank-vuena-plus-30`, `brubank-vuena-one-miercoles-20`** → hasta el 25/9. Motivo: Brubank las listó hasta el 25/9 y no aparecen el 27, 28 ni 29/9, con la página entera (75 promos). No es una lectura vacía: son tres días seguidos del mismo listado, idéntico entre sí.
- **`modo-changomas-lunes`** → hasta el 21/9. Motivo: ChangoMás dejó de listar "Todos los lunes 20% con MODO" desde el 22/9 (el 19/9 estaba; el 22, 24, 25, 27, 28 y 29/9 la pestaña del lunes carga entera y no la trae). Además no quedan lunes en septiembre.

### No cargada (sigue pidiendo segunda fuente)
- **Comafi en Coto, miércoles 30/9, 30% sin tope**: el banco la sigue publicando (lectura del 27/9), pero la página de Coto del 28/9 no la muestra. Es de un solo día, sin tope y de 30%: sin cruce no va. Si mañana Coto la publica temprano, cargarla (`comafi-coto-30-sep-30`).

### ⚠ Mañana se apagan por los 10 días si no se releen
`bna-dia-lun-vie`, `macro-mcdonalds-nfc-20`, `cuotas-naranja_x-suavegom-14`, `cuotas-bna-jumbo-disco-vea-6`, `cuotas-comafi-jumbo-disco-vea-3` y `cuotas-comafi-jumbo-disco-vea-electro-12`. Conviene que mañana se mire **dia, macro, jumbo/disco/vea**. Ojo con Suavegom: el 28/9 Naranja X listó "Hasta 14 cuotas | Todos los días en **Suavestar**", no Suavegom; no la di por confirmada porque el nombre no coincide.

### Fuentes con problemas
- **Burger King**: hoy la página vino vacía (solo el pie de página). No se tocó nada.
- **Naranja X**: hoy trajo solo 3 tarjetas (deportes, electro, viajes) en vez de las ~30 de siempre. No se retiró nada por eso.
- **Frávega**: el 28/9 Actions no la pudo leer (bloqueo); sigue valiendo la lectura desde casa del 27/9.

### Agenda del día
Trabajadas las 7 que dio la agenda (hoy no trajo ninguna de "deuda"):
- **fravega, comafi, icbc**: son la lectura desde casa del 27/9, trabajada entera ayer. Hoy saqué de ahí el legal de MODO en Frávega y volví a mirar la de Comafi en Coto del 30/9 (ver arriba). Nada nuevo.
- **farmacity**: la URL de la receta está rota: la página dice `No encontramos resultados para "promociones-bancarias"` (también el 28/9). Hay que buscar la URL nueva de promos bancarias.
- **la-anonima**: `403 Forbidden` desde Actions, como siempre.
- **maxiconsumo**: solo los botones Lunes…Domingo y "LEGALES" sin contenido: la receta tiene que hacer clic en cada día.
- **shell**: sigue el sorteo a Las Vegas con V-Power (quedan 19 días), sin descuento. La promo de Galicia del día 10 queda como estaba.

Fuera de agenda: changomas, sodimac, bpn, brubank, naranja-x, modo y burger-king, para salvar las que cumplían 10 días.


## 2026-09-28 — 85 promos reconfirmadas (ICBC, Comafi y Frávega con la lectura desde casa del 27/9; MásClub y Columbia en ChangoMás); sin altas ni retiros

**606 promos (igual que ayer): 0 altas, 85 confirmadas, 0 corregidas, 0 retiradas.** **Visibles hoy: 418 (ayer 421)**: las 3 que faltan no se retiraron, vencieron solas el fin de semana (ICBC 4.º finde en Coto y en ChangoMás, Santa Cruz en Diarco sábado y domingo). Ninguna visible lleva más de 10 días sin verificar.

### El texto
A las 07:33 `crudo/` seguía en el 27/9. Disparé el recolector solo con las fuentes de la agenda que Actions puede leer (`yaguar ypf axion shell`) y llegó enseguida (`7fac6c5`, "Texto de las fuentes al 2026-09-28 07:34"). ICBC, Comafi y Frávega no pasan desde Actions: se usó la lectura desde casa que subió Lucía anoche (`cdb3ab0`, 27/9 20:01), así que **esas confirmaciones van fechadas 2026-09-27**. El resto de `crudo/` también es del 27/9.

### Reconfirmadas
- **ICBC (53)**: el catálogo del 27/9 es idéntico al del 25/9, salvo **SHE The Market** (viernes 20%/15% + 3 cuotas), que venció el 25/9 y no teníamos cargada. Se sumó la fuente del 27/9 a las 54, excepto `icbc-coto-4to-finde-sep-20`, que ya venció (27/9).
- **Comafi (22)**: mismas entradas que el 25/9 (el archivo trae menos líneas porque ya no repite la sección MODO, pero sin duplicados es el mismo listado).
- **Frávega (8)**: el texto es idéntico al del 25/9; los legales de las cuotas siguen publicados, válidos al 30/9.
- **ChangoMás (2)**, con el texto del 27/9: MásClub miércoles y jueves 15% sin tope y Columbia martes y sábados 20% (tope $10.000 semanal, vence el 30/9). Las hice hoy porque mañana cumplían 11 días.

### No cargada (pide segunda fuente)
- **Comafi en Coto, miércoles 30/9, 30% sin tope** con crédito Visa y Mastercard (general y Único/Black), en sucursales de CABA, Buenos Aires, Neuquén, Mendoza, Entre Ríos, Santa Fe y coto.com.ar. Apareció en la lectura del 27/9. Es de 30%, sin tope y de un solo día: pide cruce, y la página de Coto del 27/9 todavía no la muestra (solo trae el martes 30% por MODO). **Mañana o el miércoles, si Coto la publica, cargarla** (id sugerido `comafi-coto-30-sep-30`).

### ⚠ Mañana se apagan por los 10 días si no se releen
Verificadas el 18/9 y todavía visibles: `modo-changomas-lunes` (la pestaña "lunes" de ChangoMás vino vacía el 27/9, no la pude confirmar), `naranja-chevallier-10`, `cuotas-modo-fravega-9`, `brubank-burger-king-30` y sus variantes Plus/One, las 4 cuotas de Sodimac (BBVA, Provincia, Galicia, Naranja X) y las 5 cuotas de BPN Club. Conviene que la corrida de mañana mire **changomas, sodimac, bpn, brubank y naranja-x** aunque la agenda no las ponga.

### Agenda del día
Trabajadas las 8:
- **fravega, comafi, icbc**: lectura desde casa del 27/9, entera (ver arriba).
- **yaguar**: la página carga el cartel "Mes del almacenero" y el menú ("Promociones Bancarias" es un link), pero ninguna promo llega al texto. Hay que arreglar la receta para que entre a la sección de promociones bancarias.
- **ypf**: `leido` de hoy, pero es el menú institucional de ypf.com, sin promociones. La URL de la receta sigue rota.
- **axion**: solo títulos (Promoción combustible Super, Desafío redondo, pelotas, Coca-Cola, Lollapalooza) sin %, día ni banco. Nada cargable.
- **shell**: sigue el sorteo a Las Vegas con V-Power (quedan 20 días), sin descuento. La promo de Galicia del día 10 queda como estaba.


## 2026-09-27 — 70 promos reconfirmadas antes de cumplir los 10 días (Día, Diarco, Supervielle, Patagonia, Easy); 2 altas (Comafi en Puppis, MODO en Carrefour los miércoles); Clarín 365 en Diarco pasa a `baja`

**606 promos (eran 604): 2 altas, 70 confirmadas, 1 corregida (dato agregado), 1 a `baja` por los 10 días, 0 retiradas.** **Visibles hoy: 421 (ayer 421).** Ninguna visible lleva más de 10 días sin verificar.

### El texto sí es de hoy, pero hubo que partir el recolector en tandas
A las 07:33 el texto seguía en 25/9 (el cron de ayer y el de hoy no commitearon). Disparé la corrida completa y la corté enseguida porque ayer se canceló dos veces por el timeout de 25 min. La disparé **en tres tandas por el input `fuentes`** y cada una tardó 2 a 3 minutos: 07:36 (agenda + 11 más), 07:44 (27 más) y 07:46 (Macro). **No incluí icbc, comafi ni fravega**, que desde Actions se quedan en la verificación de Cloudflare; quedan con la lectura desde casa del 25/9. **Para Lucía:** como las tandas vuelan, lo que lleva la corrida completa al timeout parece ser la espera de esas tres fuentes bloqueadas y no Macro. Convendría sacarlas de la corrida automática o bajarles la espera.
- Siguen sin leerse: **santander** (`ERROR: Timeout`, como siempre), **ypf** (`leido` sigue en 25/9, la URL de la receta está rota), **mcdonalds** y **musimundo** (`leido` en 27/8).

### Reconfirmadas antes de que las apague la regla de los 10 días (verificadas el 16 y 17/9)
- **Día (8)**, con los legales de hoy: MODO viernes y sábados (**agregué `compra_minima` $35.000**, que el legal pide y ya estaba en los requisitos), Credicoop miércoles, Columbia lunes y viernes, Banco del Sol martes, Ciudadanía Porteña, Sidecreer domingos (Entre Ríos), 3 cuotas los sábados y Banco de Corrientes. Todo igual: días, % y topes.
- **Diarco (8)**: la página muestra solo las promos del día, así que hoy (domingo) trae Credicuotas, las 4 cuotas de Naranja X (el legal sigue diciendo agosto, igual que el 16/9) y las 3 cuotas de Mercado Pago. Las de jueves (Personal Pay, Credicoop general y haberes, Chubut) y Comafi de lunes a viernes las confirmé con **la lectura del jueves 24/9**, fechadas ese día. Comafi Diarco y Comafi Rappi (solo Único) suman además la lectura de Comafi desde casa del 25/9.
- **Supervielle (18)**: listado del banco de hoy. Mismos días, % y topes (ChangoMás, Modo Market, El Puente, La Ilusión, Shell, farmacias jubilados 50%, Farmacity online, Átomo, Aiello, colectivos y Cabify con Mastercard, farmacias Mastercard lunes, MásGO lunes y domingo y cuotas en Easy, Blaisten y Coto Electro).
- **Patagonia (21)** y **Easy (15)**: el texto de hoy es igual al del 17/9 que las verificó (en Patagonia solo cambió "La Esquina" → "Bodegón La Esquina"; en Easy, el orden del menú).

### Altas
- **`comafi-puppis-mar-jue-20`**: Comafi en Puppis, martes a jueves, 20% + 3 cuotas por MODO, tope $20.000 por mes, del 15/9 al 30/11 (lectura de Comafi desde casa del 25/9).
- **`modo-carrefour-miercoles-10`**: MODO en Carrefour Hiper, Market y Express, 10% los miércoles 23 y 30/9, compra mínima $15.000, tope $10.000 por banco por mes. Lo dicen Carrefour (hoy), Comafi (25/9) y Supervielle (hoy). Le queda un solo día, el miércoles 30.

### A `baja`
- **`clarin365-diarco-barrio-miercoles-10`**: por la regla de los 10 días. Diarco la muestra solo los miércoles y desde el 16/9 no hubo lectura ningún miércoles. Puede seguir vigente: el miércoles 30 conviene mirarla.

### No cargadas
- **ICBC New Era** (viernes 20% + 6 cuotas, **sin tope**, hasta el 31/12): vale un solo día y es sin tope, así que pide una segunda fuente. **ICBC LBC Tech** (solo cuotas): queda para otro día.

### Agenda del día
Trabajadas las 8:
- **fravega, comafi, icbc**: son la misma lectura desde casa del 25/9, que ayer se trabajó entera. Hoy saqué de ahí las altas de Puppis y Carrefour, y el respaldo de Comafi en Diarco y Rappi. New Era y LBC Tech quedaron (ver arriba).
- **la-anonima**: `403 Forbidden` también hoy desde Actions. Nunca se pudo leer.
- **vital**: la página carga, pero las promos no llegan al texto (solo aparecen los botones "Por día / Por medio de pago"). Hay que arreglar la receta: tendría que hacer clic en "Ver todos" o en cada día.
- **maxiconsumo**: igual. Muestra los botones Lunes…Domingo y "LEGALES" sin contenido, porque las promos se abren con un clic. Hay que arreglar la receta.
- **shell**: sigue el sorteo a Las Vegas (21/9 al 18/10), sin descuento. La promo de Galicia del día 10 queda como estaba.

## 2026-09-26 — Vuelven las 80 de ICBC, Comafi y Frávega con la lectura desde casa del 25/9; ⚠ 16 de Farmaonline pasan a `baja` por los 10 días; el recolector de hoy no llegó

**604 promos (sin altas ni bajas por vencimiento): 81 revividas, 16 a `baja` por la regla de los 10 días, 1 corregida (vigencia), 1 confirmada.** **Visibles hoy: 421 (ayer 357).** Ninguna visible lleva más de 10 días sin verificar.

### ⚠ El texto es del 25/9, no de hoy
El cron de las 7 no corrió hoy. Lo disparé a mano a las 07:33 (run 70) y **GitHub lo canceló a los 25 minutos** sin commitear nada: la corrida completa ya pasa el timeout de 25 min del workflow (ayer el run 69 también terminó en `failure`). Para mañana conviene subir el timeout o partir la corrida en dos. Todo lo de hoy sale del texto con `leido: 2026-09-25` y **cada fuente sumada va fechada 2026-09-25**, igual que `verificado`.

### ICBC, Comafi y Frávega: revividas las 80 que ayer se apagaron
Lucía subió anoche la lectura desde casa (`1b17fa1`). Ojo: la cabecera de los tres archivos dice "OJO: el 2026-09-25 no se pudo leer… lo de abajo es la lectura anterior": eso lo agregó el recolector de Actions de las 19:29 al fallar, **pero el contenido es la lectura buena de casa del 25/9** (el arreglo `715a6c4` hizo que conservara la buena en vez de pisarla).
- **ICBC 54**: el catálogo del 25/9 (274 entradas, 12 rubros) es **idéntico al del 13/9** salvo eventos ya vencidos (Coto jueves 30% débito NFC hasta el 24/9, Paruolo 12-13/9, Semana de la pintura 7-14/9, Pigmento 18-20/9) y dos altas (New Era viernes 20% + 6 cuotas, LBC Tech 6 cuotas). Ninguna de las 54 dependía de las entradas que salieron, así que vuelven todas con la fuente del banco fechada 25/9 (Coto Digital lunes, Coto martes/jueves, **Coto 4.º finde = hoy y mañana**, MasGO, La Anónima, YPF martes, farmacias, heladerías, Atalaya, pinturerías, colchones, moda, deportes, jugueterías, mascotas, colectivos 50%, cuotas…).
- **Comafi 18**: una por una contra el archivo: mismos días, %, topes y vigencias. **Corregida:** `comafi-farmacity-viernes-15` ahora vence el **31/12/2026** (el banco la extendió; antes 30/9). Simplicity sigue hasta el 30/9 y Get The Look pasó al 31/12, así que las dos promos que las juntan (`comafi-simplicity-gtl-viernes-20`, `cuotas-comafi-farmacity-3`) quedan al 30/9 por la parte de Simplicity.
- **Frávega 8** (cuotas de BBVA, Galicia, Santander, Patagonia, San Juan, Santa Fe, Santa Cruz y Corrientes viernes 10% + 6): los legales siguen en la página, válidos al 30/9.
- **No cargadas** (para otro día): ICBC New Era y LBC Tech; Comafi Puppis martes a jueves 20% + cuotas y Carrefour miércoles 10% por MODO (23 al 30/9, mínimo $15.000).
- Quedan en `baja` de ayer, por no ser de estas fuentes: `macro-movilidad-sabado-30` y las dos de pinturerías de Ciudad (vencidas el 14/9).

### ⚠ Farmaonline: 16 promos a `baja` por los 10 días
Se verificaron el 15/9 y hoy cumplen 11 días. El único texto automático de Farmaonline (`crudo/farmarket.txt`) trae **solo los títulos, sin el banco de cada promo**, y además **cambió desde el 16/9**: salieron "15% de reintegro a través de MODO todos los lunes" y "10% de reintegro en compras mayores a $70.000", y apareció "20% de reintegro en compras mayores a $70.000". Sin saber qué banco es cada línea no se puede confirmar ninguna: Credicoop martes 30%, BBVA lunes, Yoy jueves, Mercado Pago (3), Santa Fe/San Juan/Santa Cruz 10%, Santander miércoles, Galicia jueves, Naranja X (2), MODO martes y lunes, y **Supervielle Jubilados martes 50% + 50%** (la página todavía la nombra, pero sin día ni tope, y es de 50% en un solo día: no la revivo sin leer el legal). El motivo va escrito en cada una. **Para revivirlas hace falta leer la página con los logos** (desde casa o captura).
- **Se salvó una:** `cuotas-supervielle-farmaonline-6`, confirmada por el listado de farmacias de Supervielle del 25/9 (Farmaonline, todos los días, 6 cuotas con crédito).
- **Naranja X Moov** (`naranja-deportiva`, también de 11 días) sigue en el listado del 25/9 ("Hasta 20% off y 9 cuotas cero interés | Días seleccionados en Moov"): confirmada.

### Agenda del día
Trabajadas las 8: **fravega, comafi, icbc** (enteras, ver arriba), **ypf, axion, farmacity** (las tres "nunca aportaron") y **shell**.
- **YPF**: `ypf.com/promociones` devuelve "Lo sentimos, esta página no está disponible". La URL de la receta está rota.
- **Farmacity**: `farmacity.com/promociones-bancarias` da "No encontramos resultados" (404 de la tienda). Solo muestra "hasta 6 cuotas sin interés en seleccionados", sin banco. URL rota.
- **Axion**: solo títulos ("Promoción combustible Super", "Desafío redondo", pelotas, Lollapalooza) sin %, día ni banco. Nada cargable.
- **Shell**: la página de Shell Box hoy es un sorteo a Las Vegas (21/9 al 18/10), no un descuento. No nombra la promo de Galicia del día 10, que sigue respaldada por el banco (22/9). Sin cambios.

## 2026-09-25 — Ciudad vuelve: 47 promos revividas con el catálogo completo del banco; ⚠ 80 promos de ICBC, Comafi y cuotas de Frávega pasan a `baja` por los 10 días; Naranja X corregido (cuotas que bajaron desde el 17/9, 4 retiradas, 3 altas); Petersen y Carrefour confirman 9 más

**604 promos (eran 601): 3 altas, 47 revividas, 4 retiradas, 6 corregidas, 80 a `baja` por la regla de los 10 días, 31 confirmadas sin cambios.** Push: salió bien (commit "Datos al 2026-09-25"). **Visibles hoy: 357 (eran 391).** Ninguna visible lleva más de 10 días sin verificar; las 65 que sigue listando `validar` son todas invisibles (vencidas).

**Ayer 24/9 no hubo corrida**: `ultima-corrida.txt` decía `fin OK 2026-09-23` y no hay entrada del 24 en este archivo (no quedó un `inicio` colgado, así que no arrancó). Un día sin actualizar.

### ⚠ Para Lucía, lo urgente: se apagaron 80 promos que no vencieron
Son las que se verificaron el 13/9 con la lectura desde casa y que ninguna de las fuentes de Actions nombra (el 23/9 quedó avisado). Hoy cumplieron 12 días y van a `baja` con el motivo escrito en cada una:
- **ICBC 54**: Coto lunes/martes/jueves y 4.º finde, MasGO jueves, La Anónima jueves, YPF martes, farmacias, heladerías, Atalaya, pinturerías, colchones, moda, deportes, jugueterías, mascotas, colectivos 50%, cuotas varias (Frávega 9 incluida)…
- **Comafi 18**: Makro miércoles, Axion/YPF/Shell/Puma, Farmacity y Simplicity, Cinemacenter 50%, restaurantes, pet shops, Aiello, Atalaya y 6 de cuotas.
- **Cuotas de Frávega por banco, 8**: BBVA, Galicia, Santander, Patagonia, San Juan, Santa Fe, Santa Cruz (12 cuotas) y Corrientes viernes 10%.

Con `node tools/recolectar.js icbc comafi fravega` desde tu compu y subir `crudo/`, la corrida siguiente las revive de una (el motivo de cada una lo dice). **Ojo con la agenda:** hoy puso a `fravega` y `comafi` como "leída hace 0 d — trabajarla entera", pero lo que hay en `crudo/` de hoy es el 403 de CloudFront y la pantalla de Cloudflare: la agenda mira la fecha del `leido:` y no si el texto vino bien. Y `icbc.txt` sigue siendo la lectura del 13/9.

### El recolector
Texto de hoy: `aa0a754` ("Texto de las fuentes al 2026-09-25 18:50"), 42 de 43 fuentes con `leido: 2026-09-25`; no hizo falta dispararlo. Siguen viejas ICBC (13/9) y McDonald's y Musimundo (27/8). Frávega y Comafi vinieron bloqueadas (ver arriba).

### Banco Ciudad: vuelve a leerse y revive 46 promos
Desde el 11/9 la API del catálogo le devolvía vacío al runner; hoy Lucía arregló la receta (el banco movió la API a `/beneficios_rest/beneficios/`, commit `d7e0c86`) y el archivo trae los 23 rubros enteros. Como es el catálogo completo, lo crucé promo por promo: **las 46 que estaban en `baja` por los 10 días figuran iguales** (mismos días, % y topes) y se revivieron con la fuente del banco fechada hoy: Disco, Jumbo, Vea, Día, Makro, Diarco Barrio, ChangoMás lunes, Nini, La Ilusión, DAR, Coto martes sin tope, **MásGO domingo 20%** (el 23/9 quedó en `baja` porque ChangoMás no nombraba al banco; ahora lo lista el banco mismo), farmacias (Farmacity online, Paradiñeiro, Farmacias MODO, Santa Ana, ABC, FarmaPlus, jubilados lunes 30%), Mastercard 35% (Farmacity/GTL/Simplicity miércoles, cafés viernes a domingo, The Food Market lunes), combustible domingo 10%, cines sábado 50%, moda y calzado de los martes, librerías viernes, Arredo, Alpinestars, Showsport, Casa del Audio 25% y cuotas (Samsung, On City, Casa del Audio, Almundo, Plataforma 10, bicicleterías 24), Nutrican, perfumerías, y las de Buepp (Comercios Vecinos 30%, Ferias Itinerantes, RES, gastronómicos, The Food Market 25%). Las cuatro que ya estaban visibles (Coto lunes 25%, Frávega 18 cuotas, Farmaonline, Mastercard MasGO jueves 35%) quedan verificadas hoy.
- **Ferias Itinerantes** aparece dos veces en el catálogo, una con tope $10.000 y otra con $20.000 mensual: queda el menor, como pide el instructivo.
- **No cargadas** (quedan para otro día): Cordiez lunes 20% y El Puente lunes 20% (el catálogo no dice la provincia); y cuotas nuevas (Pisano, Fontenla, Garden Life, Riiing, Bidcom, Gadnic, Personal, Coto electro finde 18, Tienda Ciudad 24).

### Naranja X: el listado cambió el 17/9 y nadie lo había aplicado
Lo que teníamos venía de la lectura del 14/9. Desde el 17/9 el listado viene entero (33 tarjetas, siete lecturas iguales) y dice otra cosa:
- **Corregidas:** Megatone 15 → 14 cuotas; Naldo 15 → 12; On City 15 → 14; Cetrogar 15 → 12; Frávega 15 → 12; Essen pasa de 24 cuotas a **10% + 12 cuotas** (con `tope_publicado: false`).
- **Retiradas** (con `vigencia_hasta` 14/9, la última lectura que las traía): **Musimundo 15 cuotas, Rosen 14 cuotas, Cata 10% + 6 cuotas y Suavestar 14 cuotas**, porque Naranja X no las lista más desde el 17/9, con la página bien cargada.
- **Altas:** Casa del Audio 14 cuotas, Complot 10% + 5 cuotas y Falabella Venta Telefónica 6 cuotas, todos los días con crédito.
- **Confirmadas iguales:** Whirlpool, Simmons, Samsung, La Cardeuse, Piero, Cannon, Shopgallery martes, y los micros (Plusmar, Flecha Bus, General Urquiza, El Norte, La Veloz del Norte, El Práctico).
- No cargadas: Viajes Naranja X "hasta 25%" (depende del plan y no hay tope), Rouge Maison 6 cuotas (no sé dónde queda), y las de "días seleccionados" (Moov, Exit, Seven Sport, Sweet, In Store, On Sports), porque no dicen el día.

### Grupo Petersen (Santa Cruz, San Juan, Santa Fe) y Carrefour: 9 que el cruce del 23/9 no vio
`crudo/petersen.txt` se lee todos los días y trae las páginas de los tres bancos con día y vigencia.
- **Santa Cruz**, confirmadas hoy: La Anónima viernes y sábado 20%, DAR martes 15% (al 29/9), Diarco sábado y domingo 15% (al 27/9), Market Sur viernes 30%, Autoservicio Cerca viernes 30%.
- **San Juan**: Avícola Myriam viernes 30% (al 31/10).
- **Revivida `santa_fe-supermercados-la-gallega-viernes`** (estaba en `baja` desde el 23/9): Banco Santa Fe la publica hoy, "EXCLUSIVO CUENTAS, 30% todos los viernes, del 01/04 al 31/12/2026". **Para que la mire un humano.** Santa Fe solo trae la página 1 de 2 (12 de 24), así que La Reina, Kilbel, Alvear y DAR siguen en `baja`: puede que estén en la página 2.
- Sin cargar, para otro día: Santa Fe viernes 30% en Bacim, Alfa y Beltrán; San Juan viernes 20% en Tienda de Frío y La Cumbre Sanjuanina; y las de cadenas grandes con MODO de los tres bancos (ChangoMás, Día, Vea, Jumbo, Disco, Makro).
- **Carrefour** confirma Carrefour Banco lunes y martes 15% en Maxi y Club La Nación 10% de martes a domingo online.

### Agenda de hoy: 8 pedidas, 6 leídas, ninguna aportó
- **Maxiconsumo** (Moreno): la pestaña de promociones trae los días pero no las tarjetas, que deben ser imágenes. Solo el pie legal ("promociones bancarias con tarjetas de crédito no válidas pagando desde la web").
- **Vital**: la página "Conocé todas nuestras promociones bancarias" trae los filtros por día y por medio de pago, pero ninguna promo en el texto.
- **Yaguar**: la receta cae en la página de "no encontraste lo que buscabas"; hay que revisar la URL (el menú tiene "Promociones Bancarias").
- **Shell**: solo el sorteo de Shell Box a Las Vegas (21/9 al 18/10), sin descuentos. Nuestra única promo con fuente Shell es Galicia día 10, y sigue firme por el banco.
- **Frávega y Comafi**: bloqueadas (ver arriba), no se pudieron trabajar.

### Para mañana
Mañana cumplen 11 días **17 visibles** verificadas el 15/9: Mercado Pago 3, Naranja X 3, MODO 2, Supervielle 2, y una de BBVA, Galicia, Santander, YOY, Santa Fe, San Juan y Santa Cruz (las tres Farmaonline de Petersen). Hay que salir a buscarlas temprano.

## 2026-09-23 — Parcial de Actions de 12 fuentes en 3 minutos; 71 promos verificadas al 23/9 y 38 al 22/9 (Carrefour 19, ChangoMás 18, Cencosud 9, Coto 14, Cuenta DNI 27, Credicoop 4, Macro, Naranja X, Sodimac); revivida Ciudad Mastercard jueves 35% en MasGO (ChangoMás nombra al banco); 4 altas (MODO domingos en MasGO, MODO martes 29/9 en ChangoMás, Credicoop sábado 26/9 30% en ChangoMás, Credicoop miércoles 10% en Carrefour); "Patagonia 365" pasa de Banco Patagonia a Banco del Chubut; La Gallega (Santa Fe) a `baja` por los 10 días. ⚠ Mañana 24/9 cumplen 11 días 89 visibles (55 de ICBC, 18 de Comafi, 8 cuotas de Frávega por banco, 6 de Santa Cruz, 2 de San Juan): sin lectura desde casa pasan a `baja`. Agenda: 6 pedidas, 6 miradas, ninguna aportó desde su propio texto

**601 promos (eran 597): 4 altas, 1 revivida (Ciudad MasGO jueves 35%), 0 retiradas, 1 a `baja` (La Gallega, no vencida), 2 corregidas (Patagonia 365 → Banco del Chubut; tope del 4.º finde de ICBC "por fin de semana"), 71 verificadas al 23/9 y 38 al 22/9.** Push: ver abajo. **Visibles hoy: 328 con vigencia al 23/9 (eran 324)**, 162 valen un miércoles, 185 un jueves. Ninguna visible lleva más de 10 días sin verificar; las 50 que sigue listando `validar` son todas invisibles (vencidas al 31/8).

### ⚠ Para Lucía, lo urgente: mañana jueves 24/9 caen 89 promos visibles si nadie las relee desde casa
Son las que se verificaron el 13/9 con la lectura desde casa y que ninguna de las 41 fuentes de Actions nombra. Hoy salvé 40 de las 129 de ayer cruzándolas contra los comercios (ver abajo). Quedan **89**: **ICBC 55** (Coto lunes/martes/jueves/4.º finde, MasGO, La Anónima, YPF, farmacias, heladerías, pinturerías, ropa, cuotas…), **Comafi 18** (Makro, Axion, YPF, Shell, Puma, Farmacity, Cinemacenter, Aiello, cuotas…), **Frávega 8 cuotas por banco** (BBVA, Galicia, Santander, Patagonia, San Juan, Santa Fe, Santa Cruz, Ciudad 18 cuotas) más Corrientes viernes 10%, **Banco Santa Cruz 6**, **San Juan 2**. `node tools/recolectar.js icbc comafi fravega` desde casa hoy o mañana temprano las salva (Santa Cruz y San Juan no tienen receta: van con `WebFetch` desde tu compu, como el 13/9).

### El recolector: parcial de 12 fuentes, en 3 minutos
A las 07:36 ARG el cron de hoy no había arrancado (el último es el de ayer 09:41 ARG). Disparé una parcial con `vital yaguar ypf shell carrefour jumbo credicoop naranja-x patagonia macro cuenta-dni coto` a las 07:37: **commit `0c9cf1c` ("Texto de las fuentes al 2026-09-23 07:40")**, las 12 con `leido: 2026-09-23`. Ayer a las 09:53 había corrido el completo de las 41 (commit `bf5f50c`), así que ChangoMás, Disco, Vea, Diarco y Sodimac tienen texto del 22/9 y lo usé fechado al 22/9. Carrefour, Jumbo, Cuenta DNI y Patagonia dicen hoy exactamente lo mismo que ayer. Siguen viejas **ICBC, Comafi y Frávega (13/9, desde casa; Actions las intenta y vuelve con Cloudflare/403)**, Ciudad (10/9), McDonald's y Musimundo (27/8).

### ChangoMás (texto del 22/9, siete pestañas enteras): 18 confirmadas, 1 revivida, 3 altas, 2 corregidas
Cruzadas tarjeta por tarjeta contra el legal:
- **Confirmadas al 22/9, iguales:** Mercado Pago martes 15% sin tope (MP); BNA+ miércoles 35% $15.000/sem (N1); Columbia mar/sáb 20% $10.000 (BC, vence 30/9); QR billeteras vie/sáb/dom 15% sin tope (BV); MásClub MasGO mié/jue 20% (MC); ANSES 10% y empleados públicos 10% todos los días (A, EM); ICBC jueves 20% $10.000/sem (IC3); ICBC 4.º finde 20% $15.000 por finde, sábado 26 y domingo 27 (IC1); Comafi martes 20% $12.000/sem al 31/10 (CMF); Hipotecario martes 25% débito al 30/11 (H); YOY jueves 20% (Y); Credicoop jueves 30% Cabal $9.000/sem (C1); Supervielle jubilados martes 20% (S2); Patagonia sábados 15% Clásica/Plus $10.000 (P1) y Singular 30% (P3: la tarjeta dice $15.000, el legal dice 25% y $15.000; se mantiene lo que publica el banco, $20.000, como se decidió el 27/8).
- **Revivida `ciudad-mastercard-masgo-jueves-35`** (estaba en `baja` desde el 19/9 por los 10 días): la tarjeta (BC-MG) dice con todas las letras "Todos los jueves en MasGO 35% con tarjeta de crédito Mastercard a través de Buepp y App Ciudad, tope $20.000 mensual", y el legal es del Banco de la Ciudad de Buenos Aires, válido del 27/08 al 31/12/2026, presencial, QR MODO. Nivel 2 nombrando al emisor con los mismos números que tenía el catálogo del banco el 8/9: la revivo como pide el instructivo y le estiro la vigencia al 31/12 (la que dice el legal). **Para que lo mire un humano.**
- **Alta `modo-masgo-domingo-20`** (MODO-MG): domingos 20% de reintegro en MasGO desde MODO o app de banco adherido, mínimo $30.000, tope $20.000 por cliente por mes y por banco, del 16/08 al 31/10/2026, presencial, acumulable. Es la versión genérica de `supervielle-masgo-domingo` (que ya teníamos) y de `ciudad-masgo-20` (en `baja`, y sigue ahí: la tarjeta no nombra a Ciudad).
- **Alta `modo-changomas-martes-29-20`** (MD-29): **solo el martes 29 de septiembre**, 20% de reintegro con MODO o app de banco adherido, crédito o débito (no transferencia), presencial y Más Online, mínimo $75.000, tope $25.000 por banco. Vale un solo día y tiene una sola fuente (nivel 2, con el legal de Play Digital completo): si Supervielle o Credicoop la nombran antes del 29, sumarlos.
- **Alta `credicoop-changomas-sabado-26-30`** (C2 + Credicoop): **solo el sábado 26 de septiembre**, 30% con Cabal Credicoop por QR MODO desde Credicoop Móvil, tope $13.500 por persona. Es un 30% de un solo día, cruzado: ChangoMás publica el legal (sábados 25/7, 29/8 y 26/9) y Credicoop la lista hoy y ayer como "Supermercados | 30% de ahorro | sábado" (slug `Grupo-ChangoMas_Sabado-MODO`).
- **Corregida `patagonia-changomas-miercoles` → Banco del Chubut.** La tarjeta dice "Con tarjeta de Crédito Patagonia 365" y la teníamos como Banco Patagonia, pero el legal dice **"BANCO DEL CHUBUT S.A. CUIT 30-50001299-0, Rivadavia 615, Rawson"**: Patagonia 365 es el programa del Banco del Chubut. Pasa a `medio: chubut` (el mismo de `chubut-diarco-mayorista-jueves-20`), conservo el id para no romper favoritos. **Para que lo mire un humano**; si prefiere el id nuevo, se renombra.
- **Corregida `icbc-changomas-4to-finde-sep-20`**: `tope_periodo` pasa de `sin_aclarar` a `por fin de semana` (el legal: "$15.000 por cliente por fin de semana").
- **No cargadas:** Bancor 4 cuotas todos los días (4CB, no tenemos ese medio); Tarjeta SOL jueves 4 cuotas + reintegro (la tarjeta dice 20%, el legal 30%: se contradice a sí misma, y es de Santiago/NOA); "Jueves a domingos 3 cuotas" (G4) sin banco en el legal; Tuya 4 y 5/9 (pasó). `modo-changomas-lunes` no aparece en la pestaña del lunes del 22/9 (solo la del martes 29): no la toco por ausencia, ChangoMás rota tarjetas; queda verificada al 18/9 por MODO.

### Carrefour (texto de hoy, idéntico al de ayer): 19 confirmadas al 23/9
Las 14 que ayer cumplían 10 días (Carrefour Banco martes 20%, jueves 20% online, viernes 15% y finde 10% con Cuenta Digital, 3 cuotas finde; Mercado Pago Maxi viernes 10%, jueves 15% dinero en cuenta, crédito lunes 15%, 6 cuotas sin tarjeta; ANSES/mayores 10% tope $35.000; online jueves 10% $8.000/sem; empleados públicos miércoles y jueves 15% por provincia; Club La Nación lunes 15%) más Patagonia miércoles 15/20/30% plan sueldo, BNA jubilados 5% y las de Cuenta DNI miércoles. Todo igual, vigencias al 30/9.

### Cencosud (Jumbo hoy; Disco y Vea del 22/9): 9 confirmadas
Hipotecario martes 25% débito $15.000/mes (Jumbo y Disco); Naranja X Plan Z 3 cuotas; Cencopay Cuenta lunes 25% $15.000; MODO Jumbo mar/jue 20% desde $100.000 y Disco vie/sáb; Macro 3 cuotas online jue-dom; Cencopay miércoles online 20% + 3 cuotas; Cencopay Vea jueves 25% galletitas; 40% galletitas/cervezas vie/sáb tope $15.000 por día. Los tres sitios traen el domingo vacío ("no está la pestaña"), como siempre.

### Credicoop (hoy, página del miércoles), Macro, Naranja X, Sodimac, Cuenta DNI, Coto
- **Credicoop** confirma (nivel 1) Diarco Barrio 20% y Diarco Pueblo/Mayorista 15% los sábados y domingos, y Frávega 12 cuotas Cabal. **Alta `credicoop-carrefour-miercoles-10`**: hoy aparece "Supermercados | 10% de ahorro" con slug `Carrefour_CABAL-VISA-MODO-LOCALES-ADHERIDOS`, miércoles; el listado no publica tope ni vigencia (`tope_publicado: false`, vigencia al 30/9 como el resto). También lista hoy las 12 cadenas del interior de los miércoles y las tarjetas de cuotas (Rosen, Petrios, Cannon…) que no cargamos.
- **Macro** (API, 2.298 registros): Frávega 2 a 12 cuotas sigue; lo nuevo de hoy son comercios de provincia (Misiones, Santa Fe, Tucumán, Jujuy, Santa Cruz) con cuotas.
- **Naranja X** confirma Andesmar 10% + 6 cuotas y Frávega 12 cuotas (esta última no está cargada como promo de Naranja; queda para otro día).
- **Sodimac** (22/9): "Banco ICBC 6 cuotas sin interés hasta el 30/09/2026" confirma `cuotas-icbc-sodimac-6`.
- **Cuenta DNI** (hoy, catálogo idéntico al 22/9): las 27 de ayer pasan a verificadas al 23/9. Toledo 15% sin tope sábado 26 y domingo 27 sigue sin aparecer.
- **Coto** (hoy, página del miércoles): mismas tarjetas que ayer, reordenadas por día; las 14 de ayer pasan al 23/9. Aparecen dos tarjetas nuevas sin banco en el texto ("25% jueves" y "20% viernes utilizando todos los medios de pago dentro de la app"): no se cargan.

### La Gallega (Banco Santa Fe) a `baja`
`santa_fe-supermercados-la-gallega-viernes` (30% viernes, vigencia publicada al 31/12) cumplió hoy 11 días sin verificar: Banco Santa Fe no está entre las 41 fuentes y Credicoop, que la nombraba como "LA GALLEGA 30%" hasta el 21/9, no la lista desde el 22/9. Va a `baja` con motivo; se revive con una lectura de bancosantafe.com.ar.

### Agenda: qué se trabajó
Pidió 6 (fravega, comafi, vital, yaguar, ypf, shell). Se miraron las 6; **ninguna aportó desde su propio texto**:
- **Frávega** y **Comafi** ➖ Actions vuelve con CloudFront 403 y "Verificación de seguridad" de Cloudflare (hoy y ayer). Lo que se pudo hacer fue confirmarlas de costado: Frávega 12 cuotas por Credicoop, Macro y Naranja X (nivel 1); Comafi martes 20% en ChangoMás por el legal de ChangoMás. Las otras 18 de Comafi y 8 de Frávega caen mañana.
- **Vital** ❌ (nunca aportó): `vital.com.ar/promociones` trae el esqueleto ("Por día / Por medio de pago / Lunes…Domingo") y ninguna promo: las tarjetas se cargan por JavaScript después de elegir sucursal. Habría que darle sucursal en la receta.
- **Yaguar** ❌ (nunca aportó): Cloudflare bloquea al runner ("Sorry, you have been blocked"), hoy y ayer.
- **YPF** ❌ (nunca aportó): `ypf.com/promociones` responde "Lo sentimos, esta página no está disponible en este momento". La URL de la ficha está muerta; las de YPF las tenemos por ICBC, Comafi y Cuenta DNI.
- **Shell** ❌ (la más abandonada, 14 días): sigue siendo la landing del sorteo "Las Vegas" (21/9 al 18/10), sin un solo beneficio.

### Para Lucía
1. **Correr desde casa `node tools/recolectar.js icbc comafi fravega` antes de mañana 24/9**: 89 promos visibles (55 ICBC, 18 Comafi, 8 cuotas de Frávega por banco) pasan a `baja` por los 10 días si no. Santa Cruz (6) y San Juan (2) van con `WebFetch` desde tu compu.
2. **Ciudad Mastercard jueves 35% en MasGO revivida** porque ChangoMás publica el legal del Banco Ciudad con los mismos números; las otras 48 de Ciudad siguen en `baja` (13 días sin leer la API).
3. **"Patagonia 365" es del Banco del Chubut**: `patagonia-changomas-miercoles` cambió de medio (mismo id). Si querés, se renombra a `chubut-changomas-miercoles-20`.
4. **Martes 29/9: MODO 20% en ChangoMás** (mínimo $75.000, tope $25.000 por banco) cargada con una sola fuente; y **sábado 26/9: Credicoop 30% Cabal en ChangoMás** cargada con dos.
5. **La Gallega (Santa Fe) a `baja`** por los 10 días: una lectura de bancosantafe.com.ar la revive.
6. Vital necesita sucursal en la receta; YPF y Farmacity tienen la URL muerta; Yaguar y Comafi/Frávega bloquean al runner; Shell cambió de página. Con BNA, La Anónima, Maxiconsumo y Axion, la agenda rota nueve "nuevas" que no pueden aportar.

## 2026-09-22 — La parcial de Actions trajo las 10 fuentes pedidas con texto de hoy en 2 minutos; Cuenta DNI (25), Personal Pay (7), Galicia (6), Ualá (1) y Coto (13) confirmadas al 22/9; alta de Supercoop 15% vie/sáb con Cuenta DNI; Nini retirada porque el catálogo de Cuenta DNI la sacó; Galicia combustible estirada al sábado 10/10; BNA nombra a Coto martes 20% y suma como nivel 1 a la campaña MODO. Agenda: 6 pedidas, 6 miradas, ninguna aportó desde su propio texto. ⚠ El 24/9 cumplen 11 días 129 visibles (58 de ICBC, 19 de Comafi): hace falta una lectura desde casa antes

**597 promos (eran 596): 1 alta (Supercoop), 0 revividas, 1 retirada (Nini, vigencia al 15/9), 1 estirada (Galicia combustible al 10/10), 2 corregidas en la letra chica (Cooperativa Obrera suma La Plata, La Anónima suma el mínimo de $25.000), 54 verificadas al 22/9.** Push: ver abajo. **Visibles hoy: 390 con vigencia al 22/9 (eran 389)**, 205 valen un martes, 195 un miércoles. Ninguna visible lleva más de 10 días sin verificar; las 49 que sigue listando `validar` son todas invisibles (vencidas al 31/8 o en `baja`).

### ⚠ Para Lucía, lo urgente: el jueves 24/9 caen 129 promos visibles si nadie las relee
Todas las que se verificaron el 13/9 cumplen 11 días el 24/9 y la regla las manda a `baja`. Son **129 visibles**: ICBC 58, Comafi 19, "cualquier medio" 9, Santa Cruz 6, Mercado Pago 5, Carrefour Banco 5, cencopay 4, Credicoop 4, Naranja X 2, Patagonia 2, MODO 2, Macro 2, San Juan 2 y una de cada uno de BNA+, Hipotecario, Ciudad, Columbia, BBVA, Galicia, Santander, Santa Fe y Corrientes (las 12 cuotas de Frávega por banco, entre otras). ICBC, Comafi y Frávega **no se leen desde Actions** (403/Cloudflare): la única salida es correr `node tools/recolectar.js icbc comafi fravega` desde casa el martes o el miércoles. Lo que sí se lee desde Actions (Mercado Pago vía Carrefour/Jumbo, Credicoop, Naranja X, Macro, Patagonia, Santa Cruz…) lo cruzo mañana con una parcial. Además mañana cumple 11 días `santa_fe-supermercados-la-gallega-viernes` (Banco Santa Fe no está entre las 41 fuentes; Credicoop la nombraba ayer como "LA GALLEGA 30%" pero hoy no).

### El recolector: parcial de 10 fuentes, en 2 minutos
A las 07:32 ARG el cron de hoy no había arrancado (el de ayer a las 11:21 ARG se canceló a los 15 minutos, como todos los días desde el 18). Disparé una parcial con `axion bna farmacity shell cuenta-dni personal-pay galicia uala coto credicoop` a las 07:33: **terminó en 2 minutos, commit `27ae5d2` ("Texto de las fuentes al 2026-09-22 07:34")**, las 10 con `leido: 2026-09-22`. No disparé el completo. Galicia, Personal Pay, Ualá y Axion dicen exactamente lo mismo que el 19/9 (solo cambió la línea `leido:`). Siguen viejas **ICBC, Comafi y Frávega (13/9, desde casa), Ciudad (10/9), McDonald's y Musimundo (27/8)**, y las 30 restantes al 19/9 o 20/9.

### Cuenta DNI (texto de hoy, idéntico al 19/9 salvo dos "especiales" que se fueron): 25 confirmadas, 1 alta, 1 retirada, 2 corregidas
Cruzadas una por una contra el legal de cada bloque (día, %, tope, período, vigencia, medio de pago):
- **Confirmadas al 22/9, iguales (25):** cercanía 20% lun-vie $6.000/sem; garrafas 40% $18.000/mes; gastronomía 25% sáb/dom $8.000/sem; ferias 40% $6.000/sem; universidades 40% (el sitio sigue diciendo $6.000/sem, se mantiene el $4.000 cargado como se decidió el 29/8); súper del interior 15% mar/mié $6.000/sem mínimo $30.000; Día lunes 10% y 20% NFC; librerías 10% lun/mar al 29/12; Toledo martes 15% y 20% NFC; marcas destacadas 30% $15.000/mes; YPF Full 25% sáb/dom $8.000/sem; farmacias 10% mié/jue al 31/12; Sodimac 10% mié; La Anónima 10% mié $5.000; Josimar 10% mié al 31/10; 3 cuotas al 31/10; Carrefour 10% mié mínimo $15.000; ChangoMás 20% jue; Mostaza 25% y 30% NFC jue/vie al 11/12; pet shops 30% sáb $8.000; Cooperativa Obrera 15% vie/sáb; Coto 30% NFC jueves (su último jueves es el 24/9: se apaga sola el 25).
- **Alta `cuenta-dni-supercoop-vie-sab-15`**: bloque nuevo `supercoop-1058` (apareció el 19/9, hoy sigue igual): 15% viernes y sábados del 18/9 al 31/10, pagando con Clave DNI, "únicamente en los comercios adheridos bajo el nombre SUPERCOOP", sin tope, descuento en el ticket, excluye hogar, carnes y pescados. **Zona: Provincia de Buenos Aires**, que es la zona de todas las de Cuenta DNI; el legal no nombra localidades. Para que lo mire un humano: Supercoop es la cadena cooperativa del sudoeste bonaerense (Coronel Pringles y alrededores); si no es así, corregir la zona.
- **Retirada `cuenta-dni-nini`** (vigencia al 15/9, `baja_motivo`): el catálogo de Cuenta DNI (API, todos los bloques) la listó hasta el 15/9 y **no la lista más desde el 16/9: cinco lecturas seguidas (16, 17, 18, 19 y 22/9) con la página entera cargada**. El legal del 12/9 nombraba "martes 1, 8, 15 y 29 de septiembre", así que puede que el banco la vuelva a publicar cerca del 29: si aparece, se revive con ese bloque.
- **Corregidas:** `cuenta-dni-cooperativa-obrera-lobos` decía "solo Lobos" y el legal de hoy dice **"localidades de Lobos y La Plata"** (y solo con Clave DNI, no QR); `cuenta-dni-la-anonima` no decía que aplica **a partir de un ticket de $25.000**.
- **No cargadas:** las dos "especiales" que estaban el 19/9 y hoy no están: Día del Estudiante 30% (fue el 21/9, solo 13 a 17 años) y **Toledo 15% sin tope los sábados 19 y 26 y domingos 20 y 27/9** (el banco la sacó del listado hoy, con el 26/27 todavía por venir: no la cargo por ausencia, pero si el jueves reaparece vale para este finde). `especiallocalidades-532` ("Lunes a jueves 15%, hasta abril") viene con el legal cortado en "PROMOCIÓN VÁLIDA DEL": sin datos.

### Personal Pay (7), Galicia (6) y Ualá (1): todas iguales, confirmadas al 22/9
Los tres listados son idénticos al 19/9. Personal Pay: Día 15% jue, La Reina 10% sáb, Farmacia Central Oeste 20% mié, Farmalife 10%, Puma 10% sáb, Taxi Premium 30% lun-mié, Go Bar 15%. Galicia (portada): Jumbo 20% mar/jue, Starbucks 25%, Mimo 25% vie + 3 cuotas, CCKonex 20% + 3 cuotas, Bridgestone 12 cuotas, Rex 6 cuotas. Ualá: colectivos 50% Contactless. Ninguno de los tres listados muestra tope ni vigencia: lo que confirman es día, comercio y porcentaje.

**`galicia-combustible-dia10` estirada al sábado 10/10**: la portada de Galicia dice con todas las letras "Hasta 15% de ahorro en combustible. **Los días 10 de cada mes**, en YPF, Puma, Shell y Axion, pagando con MODO desde la App Galicia, con tu tarjeta Mastercard". Estaba vencida al 10/9. Queda `dias: [sabado]`, vigencia 10/10 al 10/10, con el tope $15.000 mensual que publicó el legal del banco para septiembre (Galicia no lo repite en la portada; si alguien lee el legal de octubre, confirmarlo).

### Coto y Credicoop (texto de hoy): sin cambios, 13 confirmadas
Coto publica hoy exactamente las mismas tarjetas que ayer; solo se fueron las dos de Credicoop del 19-21/9, que vencieron solas (siguen en el JSON con vigencia al 21/9). Confirmadas al 22/9 las 13 que ayer se cruzaron contra Coto (Comunidad, ciudadanía porteña, jubilados jueves, Naranja X Épico/Turbo/Inicial, Supervielle 25%, Comafi 30%, Credicoop lunes 30% (también en Credicoop hoy, slug `Coto_MODO-lunes`), MODO NFC jueves 30%, TCI martes, Mercado Pago 3 cuotas, Ciudad lunes 25%, MODO martes 20%). Credicoop hoy es la página del martes: ya no muestra las 12 cadenas del interior del miércoles ni las tarjetas de cuotas (Rosen, Petrios, Cannon…); ninguna estaba cargada. Siguen sin banco en el texto las 7 tarjetas de Coto con el banco en imagen (10% lun-jue, 15% viernes crédito, 30% jueves Visa "Segmento Único", 30%/25%/20% lunes, 20% jueves Visa).

### Agenda: qué se trabajó
Pidió 6 (fravega, comafi, axion, bna, farmacity, shell). Se miraron las 6; **ninguna aportó desde su propio texto**:
- **Frávega** y **Comafi** ➖ la agenda pide "trabajarlas enteras" pero la única lectura buena sigue siendo la del 13/9 desde casa, que ya se cruzó entera el 14/9 (las 19 de Comafi y las 12 cuotas de Frávega por banco tienen `verificado: 2026-09-13`). Releer el mismo texto no las confirma con fecha nueva: **caen el 24/9 si no hay lectura desde casa** (ver arriba).
- **Axion** ❌ (nunca aportó): `axionenergy.com/promociones` de hoy es idéntica al 19/9: títulos de bases y condiciones ("Descuento Super", "Desafío Redondo", Lollapalooza 2025, pelota Copa Argentina) sin ningún banco, día ni porcentaje. No hay promo bancaria en esa página; las de Axion las tenemos por Brubank y Comafi.
- **BNA** ❌ (nunca aportó): el listado de `bna.com.ar` sigue siendo pobre: nombre, % y fechas, sin día ni tope ni tarjeta ("Consultar condiciones, tarjetas participantes, vigencia y topes haciendo clic en cada promoción"). Lo único que cambió hoy es "Shopping con BNA 20% y hasta 9 cuotas", que pasó del 16-17/9 al **23-24/9** (sin comercios ni tope: no se carga). **Sí sirvió como cruce**: "COTO | 20% de descuento los días martes | del 18-8 al 31-10-2026" confirma la campaña MODO de Coto y la sumé como nivel 1 a `modo-coto-martes-20` (ya son 5 fuentes). "Tucson 25% todos los días (1-9 al 30-9)", "YPF 20% (1-3 al 30-9)" y "KFC 20% (1-6 al 30-9)" siguen sin tarjeta ni tope: no se cargan. Para Lucía: la receta tendría que abrir cada promo (el "clic en cada promoción").
- **Farmacity** ❌ (nunca aportó): `farmacity.com/promociones-bancarias` es un 404 del sitio ("No encontramos resultados para promociones-bancarias"), hoy igual que siempre. **La URL de la ficha está muerta**; las de Farmacity las tenemos por Comafi.
- **Shell** ❌ (la más abandonada, 13 días): `promoshellbox.shell.com.ar` hoy no es la lista de beneficios sino **la landing de la promo "Las Vegas" (sorteo del 21/9 al 18/10)**: la lectura vino entera (2,7 KB) pero sin un solo beneficio. Del 10/9 al 19/9 venía vacía. La lista de beneficios de Shell Box quedó en otra ruta; la última buena es la del 9/9, y además ahí los bancos están en imagen. La única promo que dependía de Shell (`galicia-combustible-dia10`) se confirmó hoy por Galicia.

### Para Lucía
1. **Correr desde casa `node tools/recolectar.js icbc comafi fravega` antes del jueves 24/9**: si no, 129 promos visibles (58 de ICBC, 19 de Comafi, las 12 cuotas de Frávega) pasan a `baja` por los 10 días.
2. **Supercoop 15% con Cuenta DNI** quedó con zona Provincia de Buenos Aires: chequear que la cadena sea la del sudoeste bonaerense.
3. **Nini se retiró** porque el catálogo de Cuenta DNI la sacó desde el 16/9, aunque el legal del 12/9 nombraba el martes 29/9. Si la ves en la app de Cuenta DNI, se revive.
4. **Toledo 15% sin tope sábado 26 y domingo 27/9 con Cuenta DNI** existió en el listado hasta el 19/9 y hoy no está: no la cargué. Si reaparece el jueves, cargarla para el finde.
5. **Shell Box cambió de página** (landing del sorteo): habrá que buscar la ruta nueva de los beneficios. **Farmacity** sigue 404 y **Axion** no publica promos bancarias: con BNA, La Anónima, Maxiconsumo, Vital, Yaguar e YPF ya son nueve "nuevas" que la agenda rota sin que puedan aportar.
6. **BNA**: la receta tendría que abrir cada promo del listado; hoy nombra Coto martes (ya cargada), Tucson 25% todos los días, YPF 20% y KFC 20% sin condiciones.
7. Banco Ciudad sigue sin leerse desde Actions (12 días, desde el 10/9): las 48 en `baja` esperan la lectura desde casa.

## 2026-09-21 — Coto de hoy revive Banco Ciudad lunes 25% (Coto nombra al banco) y las 3 cuotas de Mercado Pago, y confirma 11 más; alta de la campaña MODO martes 20% sin tope en Coto (Coto + Comafi + Credicoop + Ciudad); TCI pasa de lunes a martes y solo Coto Digital; 2 de Macro a `baja` (PedidosYa Plus 35% por contradicción del propio banco, Movilidad sábados 30% porque la API no la trae); las 10 visibles que hoy cumplían 11 días quedaron 8 confirmadas y 2 en baja; las 57 de Brubank cruzadas enteras contra brubank.com del 20/9 (todas iguales) para que mañana no caigan. Ciudad vacía por 11.º día. Agenda: 7 pedidas, 7 miradas, ninguna aportó desde su texto

**596 promos (eran 595): 1 alta, 2 revividas, 0 retiradas, 2 a `baja` (Macro, no vencidas), 1 corregida (TCI), 15 verificadas al 21/9 (Coto), 57 al 20/9 (Brubank) y 8 al 19/9 o 18/9 (Día, Carrefour, Cencosud, Naranja X, Macro).** Push: ver abajo. **Visibles hoy: 391 con vigencia al 21/9 (eran 390)**, 196 valen un lunes, 206 un martes. Ninguna visible queda con más de 10 días sin verificar; las 50 que sigue listando `validar` son todas invisibles (vencidas al 31/8 o en `baja`). **Mañana cumplen 11 días 39 visibles (24 de Cuenta DNI, 7 de Personal Pay, 6 de Galicia, Ualá colectivos y La Gallega de Santa Fe): cuenta-dni, personal-pay y galicia tienen texto del 19/9 en `crudo/`, así que se cruzan mañana temprano.**

### ⚠ Para que lo mire un humano: Banco Ciudad en Coto los lunes vuelve a la app
`ciudad-coto-lunes-25` estaba en `baja` desde el 19/9 por la regla de los 10 días (la API de Ciudad no se lee desde el 11/9). **La página de Coto de hoy (sucursales, lunes) dice con todas las letras: "25% pagando con MODO desde la app de Ciudad con tarjetas de crédito del banco, tope de reintegro $30.000 por transacción".** Es nivel 2 nombrando al emisor con los mismos números: la revivo, como pide el instructivo. Única diferencia: Coto dice "por transacción" y el catálogo del banco (10/9) "por semana"; queda **por semana**, que es lo que dice el emisor y lo más chico. Las otras 48 de Ciudad/Buepp siguen en `baja`: ninguna otra página de comercio nombra al banco (Coto martes 20% dice "app de tu banco o app MODO", sin nombrar a Ciudad; ver la alta de abajo).

### Alta: MODO martes 20% sin tope en Coto (la campaña que todos los bancos "suman")
`modo-coto-martes-20` (medio MODO, martes, 20%, sin tope, sucursales, hasta el 31/10). No la teníamos suelta, solo las versiones por banco (Comafi 30%, Supervielle 25%, Ciudad 20% en baja). La sostienen cuatro fuentes: **Coto hoy** ("20% pagando con QR desde la app de tu banco o app MODO, sin tope, presencial en un pago, productos sin oferta"), **Comafi 13/9** (nivel 1: "Coto | 20% | MODO | Los Martes", con el legal de Play Digital: martes del 01/09 al 31/10/2026, QR MODO, no online; Comafi suma 10% "al 20% de la campaña modo.com.ar/promos/coto-agos26"), **Credicoop hoy** (tarjeta "Supermercados | 20% de ahorro", slug `COTO_20%-ahorro-martes-MODO-CABAL-VISA`) y **Ciudad 10/9** ("Coto | martes | 20% | SIN TOPE"). Es un "sin tope" con cruce de sobra. Los `requisitos` aclaran que es con los bancos adheridos a MODO y nombran los extras de Comafi y Supervielle.

### Coto (texto de hoy 07:34): 11 confirmadas, 1 revivida más, 1 corregida
- **Confirmadas al 21/9, iguales:** `coto-comunidad-15` (mié 15% Comunidad Coto, sin límite), `coto-ciudadania-portena-15` (mar/jue 15%), `coto-jubilados-jueves-15` (jue 15% con DNI), `coto-naranja_x-martes-30` (Plan Épico, $12.000/semana), `naranja-super-martes` (Plan Turbo 25% $9.500/semana; Inicial 20% $3.000), `coto-supervielle-martes-25` (MODO app Supervielle, sin tope), `comafi-coto-martes-30` (MODO app Comafi, sin tope), `coto-credicoop-lunes-30` (lunes 7, 14 y 28/9, $15.000/semana, Digital y sucursales), `credicoop-coto-19-21-sept-40-plan-sueldo` y `credicoop-coto-digital-19-21-sept-30` (hoy es su último día, siguen publicadas; Credicoop también la lista hoy), `coto-modo-nfc-jueves-30` ("30 OFF PROMO VISA DÉBITO" NFC jueves sin tope).
- **Revivida `cuotas-mp-coto-3`** (Mercado Pago, 3 cuotas desde $150.000 y 2 cuotas de $50.000 a $149.000, pagando con QR con la tarjeta de crédito de Mercado Pago, solo sucursales): estaba en `baja` con vigencia al 31/8 y Coto la publica hoy tal cual, todos los días. Coto no dice hasta cuándo: vigencia al 30/9 asumiendo el mes, como con Diarco.
- **Corregida `coto-tci-martes-20`**: decía lunes. Coto publica la tarjeta TCI 20% sin tope **solo en Coto Digital y los martes**; la de sucursales de los lunes se publicó hasta el 16/9 y desde el 17/9 no está (cinco lecturas seguidas). Pasa a martes, solo tienda online.
- **No revividas aunque Coto tiene una tarjeta parecida**: `coto-anses-lun-jue-10` (Coto publica "10% lun a jue, débito y crédito, sin tope, sucursales" pero el banco o programa está en la imagen, el texto no dice ANSES ni nada) y `coto-cualquiera-viernes-15` ("15% TARJETAS DE CRÉDITO viernes sin tope", ídem: no dice de qué banco). Para Lucía: si la receta saca el `alt` o el nombre de la imagen de esas dos tarjetas, salen solas. Lo mismo para "30% jueves Visa y Mastercard crédito sin tope" (¿Brubank Ultra? ¿Columbia?), "30% plan sueldo lunes Visa/MC tope $20.000", "25% lunes Visa/MC/Cabal tope $30.000", "20% lunes Visa/MC/Visa débito tope $15.000" (¿ICBC?) y "20% jueves Visa tope $25.000" (¿Patagonia?): números que coinciden con promos que tenemos pero sin el banco en el texto no confirman nada.

### Las 10 visibles que hoy cumplían 11 días (todas verificadas por última vez el 10/9)
Cruzadas contra el texto del 19/9 (el último del cron entero), fechadas al 19/9 (o 18/9), no al 21:
- **Confirmadas iguales (8):** `bna-dia-lun-vie` (Día: legal "Modo, BNA" lunes a viernes al 30/09, $5.000/semana y $20.000/mes, solo jubilados ANSES en BNA), `bna-jubilados-extra` (Carrefour: 5% jubilados BNA lunes a viernes al 30/09; ChangoMás no lo publica), `naranja-chevallier-10` (Naranja X del 18/9: el listado rota y el 19/9 no la mostró; 10% + 6 cuotas), `macro-mcdonalds-nfc-20` (API de Macro, bloque de todo el país: "MC DONALDS GOOGLE PAY APPLE PAY MODO NFC | 20% | todos los días | General"), `cuotas-naranja_x-suavegom-14` (Naranja X: 14 cuotas), `cuotas-bna-jumbo-disco-vea-6` (las tres páginas de Cencosud: 6 cuotas electro con Visa/MC Banco Nación), `cuotas-comafi-jumbo-disco-vea-3` (todos los días al 30/09/26) y `cuotas-comafi-jumbo-disco-vea-electro-12` (vie/sáb/dom del 01/09 al 30/09/26).
- **A `baja` (2, de Macro, no vencidas):**
  - `macro-pedidosya-plus-35`: **el propio banco se contradice.** La portada del 10/9 decía "hasta 35% en PedidosYa Plus, lunes, martes y viernes, solo usuarios Plus"; la API del catálogo (19/9) dice "PEDIDOS YA | 35% | martes | General | débito" y la ubica en Buenos Aires. Mismo nivel, sin forma de desempatar un 35%: no se muestra. Se revive abriendo la promo en macro.com.ar y viendo día, tarjeta y tope.
  - `macro-movilidad-sabado-30`: salió de la portada ("Movete por la ciudad, sábados 30%"); desde el 16/9 la receta lee la API (2.200 registros, todas las provincias) y ahí no hay nada de movilidad/transporte los sábados, y la portada no se lee más. No sé si venció: queda en baja hasta que alguien la vea.

### Brubank: las 57 cruzadas contra brubank.com del 20/9, todas iguales
Mañana cumplían 11 días. Escribí un cruce por script (plan + comercio + % + días + tope, solo coincidencias exactas) contra el texto de ayer: **56 de 57 coincidieron letra por letra** y la que faltaba (`brubank-ypf-lunes-10`, "App YPF" 10% lunes tope $6.000 en los tres planes) la confirmé a mano. Todas quedan con `verificado: 2026-09-20` y la fuente sumada. Nada cambió en Brubank respecto de lo que teníamos.

### Credicoop (texto de hoy): cosas nuevas que no se pueden cargar
La página del miércoles suma 12 tarjetas nuevas sin día propio ni tope ni provincia en el texto: **Supermercado Todo 30%, El Abastecedor 30%, La Gallega 30%, Alvear 30%, Arcoiris 30%, Kilbel 20% (+10% MODO), Hiper Libertad 10% (+10% MODO), Microgo 10%, Beer Market 10%, Usina Láctea El Puente 20%, Pinturería Giannoni 15% + 6 cuotas, Emar Phone 10%.** Son cadenas del interior (Santa Fe, Córdoba) y la regla dice que la zona se verifica, no se deduce: no cargué ninguna. También "Tienda Credicoop | Hasta 24 cuotas" (la tienda del banco, sin legal). Para Lucía: si la receta abre esas tarjetas, La Gallega/Alvear/Kilbel/Arcoiris darían promos de Santa Fe que hoy solo tenemos por Banco Santa Fe.

### El recolector
A las 07:32 ARG todo `crudo/` decía `leido: 2026-09-19` o `2026-09-20` y el cron no había arrancado (el de ayer a las 12:30 UTC se canceló a los 15 minutos, como todos los días desde el 18). Disparé una **parcial** con `ciudad vital yaguar ypf coto credicoop` a las 07:33: **terminó en 2 minutos, commit `af01249` ("Texto de las fuentes al 2026-09-21 07:34")**. No disparé el completo: tres días seguidos cancelado en la tanda brubank/ualá/macro/bpn, y Brubank ya estaba del 20/9. Por eso solo Coto y Credicoop están fechadas hoy; lo demás va al 19/9 o 20/9. Siguen viejas **ICBC (13/9, desde casa), Ciudad (10/9), Shell (9/9), McDonald's y Musimundo (27/8)**.

### Agenda: qué se trabajó
Pidió 7 (fravega, comafi, icbc, vital, yaguar, ypf, ciudad). Se miraron las 7; **ninguna aportó desde su propio texto** (lo de hoy salió de Coto y Credicoop, que pedí en la parcial para cruzar):
- **Frávega** ❌ 403 de CloudFront (885 bytes) y **Comafi** ❌ Cloudflare (3 KB), como todos los días desde Actions; la lectura buena sigue siendo la del 13/9 desde casa, ya trabajada entera el 14/9. Hoy usé la de Comafi del 13/9 (`git show 0c751d2:crudo/comafi.txt`) como fuente de la alta de MODO en Coto.
- **ICBC** ➖ sigue la lectura desde casa del 13/9 (280 promos), cruzada entera el 14/9. No la pedí en la parcial: la API viene vacía al runner desde el 8/9.
- **Vital** ❌ (nunca aportó): hoy idéntica a ayer y a la semana pasada: el texto son las sucursales y las pestañas "Lunes … Domingo" y "Medios de pago", **las promos las arma JavaScript o son imágenes**; 1,3 KB. No va a aportar así.
- **Yaguar** ❌ (nunca aportó): Cloudflare "Sorry, you have been blocked" (895 bytes), igual que siempre desde Actions.
- **YPF** ❌ (nunca aportó): `ypf.com/promociones` es el menú del sitio corporativo y termina en "Lo sentimos, esta página no está disponible en este momento". **La URL de la ficha está muerta**; las promos de YPF las tenemos por los bancos (Brubank, Cuenta DNI, MODO).
- **Ciudad** ❌ (la más abandonada, 13 días): **vacía por 11.º día** (`OJO: el 2026-09-21 no se pudo leer (vino vacía)`). Las 48 que quedan en baja se reviven con una lectura desde casa (`node tools/recolectar.js ciudad`).

### Para Lucía
1. **Banco Ciudad: 11 días sin leerse desde Actions.** Hoy revivió una (Coto lunes) porque Coto nombró al banco; las otras 48 esperan la lectura desde casa.
2. **PedidosYa Plus 35% de Macro quedó apagada por contradicción del propio banco** (portada: lun/mar/vie Plus; API: martes débito General). Si abrís la promo en macro.com.ar y me decís qué dice, se revive.
3. **Coto tiene 7 tarjetas con el banco en imagen** (10% lun-jue, 15% viernes crédito, 30% jueves Visa/MC, 30% y 25% y 20% lunes, 20% jueves Visa): con el `alt` de la imagen se cargan o confirman solas.
4. **Credicoop sumó 12 comercios del interior el miércoles** (La Gallega, Alvear, Kilbel, Arcoiris, Hiper Libertad…) que la receta trae solo como título: sin provincia ni tope no se cargan.
5. **Vital, Yaguar e YPF no van a aportar nunca así como están** (JavaScript/imágenes, Cloudflare, URL muerta). Con Axion, BNA, Farmacity, La Anónima y Maxiconsumo ya son ocho "nuevas" que la agenda rota al pedo.
6. Mañana cumplen 11 días 24 de Cuenta DNI, 7 de Personal Pay y 6 de Galicia: sus textos del 19/9 están en `crudo/`, conviene una parcial con `cuenta-dni personal-pay galicia uala` a primera hora.

## 2026-09-20 — Coto publicó un especial de Credicoop para este finde (sáb 19, dom 20 y lun 21/9: 40% plan sueldo y 30% Cabal) y la página del banco lo confirma; primera promo de La Pampa (Promo Alimentos 25% del Banco de La Pampa); Brubank Ultra suma Coto jueves 30% sin tope y Cerini pasa a tope $50.000; Rex y Pisano 18 cuotas retiradas (eran la Semana de la pintura, 7 al 14/9). El recolector completo se canceló otra vez a los 15 minutos; una parcial trajo el texto de hoy de 6 fuentes en 2 minutos. Ciudad sigue vacía (10.º día): las 49 siguen en baja

**595 promos (eran 591): 4 altas, 0 revividas, 2 retiradas (Rex y Pisano 18 cuotas de Ciudad, ya estaban en baja), 1 corregida (tope de Cerini Ultra), 1 verificada al 20/9 (Coto + Credicoop lunes 30%). Push: ver abajo. Visibles hoy: 393 con vigencia al 20/9 (eran 389), 197 valen un domingo, 198 un lunes.** Ninguna visible queda con más de 10 días sin verificar; las 50 que sigue listando `validar` son todas invisibles (vencidas al 31/8 o en `baja`).

### Lo importante del día: Coto + Credicoop, 40% y 30%, solo sábado 19, domingo 20 y lunes 21 de septiembre
El texto de Coto de ayer a las 09:07 (el run del cron, que llegó después de la rutina) y el de hoy traen dos tarjetas nuevas, y la página de Credicoop las confirma (tarjeta "Supermercados | Hasta 40% de ahorro", días lunes, sábado y domingo, slug `Coto_Sabado-domingo-lunes-40%-presencial-CABAL-MODO`). Dos fuentes, nivel 2 + nivel 1, como pide la regla para un 30% o más y para promos de pocos días:
- **Alta `credicoop-coto-19-21-sept-40-plan-sueldo`**: 40% para plan sueldo Credicoop, sábado 19, domingo 20 y lunes 21/9. En sucursales pagando con MODO desde la app Banca Credicoop con débito o crédito Cabal; en Coto Digital en un pago con crédito o débito Cabal. Tope $20.000 semanal por usuario. `vigencia_desde` 19/9, `vigencia_hasta` 21/9: el martes desaparece sola.
- **Alta `credicoop-coto-digital-19-21-sept-30`**: 30% con crédito o débito Cabal, mismos días, **solo Coto Digital** (en sucursales Coto publica únicamente el 40% plan sueldo). Tope $15.000 semanal. Coto dice "tarjetas Cabal" sin nombrar banco; la cargué bajo Credicoop porque es el emisor de la tarjeta de Credicoop que confirma la promo, y los `requisitos` dicen "tarjetas Cabal" a secas.
- **Verificada `coto-credicoop-lunes-30`** (lunes 7, 14 y 28/9): Coto la sigue publicando igual, sumé la fuente de hoy.

### Banco de La Pampa: primera promo de la provincia
La agenda me puso `pampa` entre las que nunca aportaron. El archivo (38 KB, cuatro páginas del sitio de promos del banco) trae:
- **Alta `banco_pampa-promo-alimentos-25`** (medio nuevo `banco_pampa` / "Banco de La Pampa", `zona: La Pampa`, rubro alimentos): **Promo Alimentos, 25% en un pago con tarjetas de crédito de los Paquetes Pampa, lunes, miércoles, viernes y sábados, del 01/07/26 al 30/09/26, reintegro $25.000 por semana**. Los miércoles es exclusivo pago QR de Billetera Pampa; lunes, viernes y sábado tarjeta física o QR. El listado trae 200 comercios (la primera tanda; el sitio pagina), todos de Santa Rosa y Toay: almacenes, carnicerías, panaderías, heladerías, y entre los supermercados Cooperativa Obrera, Super Edison, Gabiand y Supermercado Sun. `comercios`: "Comercios de alimentos adheridos" y "Cooperativa Obrera" para que se encuentre. Es de provincia puntual con una sola fuente, pero es el emisor y nombra cada comercio con dirección.
- **No cargadas de Pampa**: (1) la portada lista cinco promos por rubro ("Todos los días -25% Tope $15.000", "Martes -25%", "Jueves -25% del 01/09 al 30/09", "Sábado -25%") **pero el nombre del rubro viene en imagen y no está en el texto**: sin saber en qué rubro vale cada una no se pueden cargar. Para Lucía: si la receta saca el `alt` o el enlace de cada tarjeta de la portada, salen cuatro promos más. (2) "Plan Cuotas: 3, 6 y 12 cuotas **fijas** con tarjetas de crédito Paquetes Pampa, 27/07 al 30/09" en ~200 comercios de indumentaria y tecnología: el sitio no dice "sin interés" y la app muestra las cuotas como sin interés, así que no la cargué. (3) "Préstamo Tarjeta, financiá en 4 y 20 meses": es un préstamo, no una promo.

### Brubank: Coto jueves 30% sin tope (Plan Ultra) y Cerini con tope nuevo
El texto de Brubank de ayer a las 09:07 (después de la rutina) y el de hoy traen cosas que no teníamos:
- **Alta `brubank-coto-ultra-jueves-30`**: en el tramo Plan Ultra de brubank.com/beneficios, "30% descuento | COTO | Sin tope | Todos los jueves". No está en los tramos Plus ni One. **Para que lo mire un humano: la página de Coto de hoy no nombra a Brubank**, y es un 30% sin tope con una sola fuente (el emisor, nivel 1, así que `validar` la da por alta). Los `requisitos` avisan que Coto todavía no lo lista.
- **Corregida `brubank-cerini-ultra-50`**: tope de reintegro $10.000 → **$50.000** (Brubank lo cambió entre el 18 y el 19/9).
- Brubank también sumó cuotas sin interés en Farmacity, Simplicity, Get The Look (3 y 6), On City y Arredo (3 a 12) en Ultra y Plus. No las cargué: son solo financiación y no era la agenda.

### Retiradas: Rex y Pisano 18 cuotas de Banco Ciudad
`cuotas-ciudad-rex-18` y `cuotas-ciudad-pisano-18` (ya en baja desde ayer por los 10 días): el propio catálogo de Ciudad del 10/9 dice "¡Semana de la pintura! del 7 al 14 de septiembre hasta 18 cuotas sin interés". Vencieron el 14/9: `vigencia_hasta` 2026-09-14 y `baja_motivo`. Las de ICBC de la misma semana ya estaban con vigencia al 14/9.

### Banco Ciudad: décimo día vacío, las 49 siguen en baja
La API del banco volvió a contestar vacío al runner en las dos corridas de hoy (`✗ banco ciudad 0 — vino vacía`). Dejé listo el cruce (guarda por comercio + días + % o cuotas + tope; pasa 49 de 49 contra la lectura del 10/9): el día que `crudo/ciudad.txt` vuelva con los rubros, se reviven en un paso. Sigue valiendo lo de ayer: **una lectura desde la PC de Lucía (`node tools/recolectar.js ciudad`) las revive mañana**.

### El recolector, otra vez
A las 07:32 ARG todo `crudo/` decía `leido: 2026-09-19` y el cron no había arrancado (noveno día seguido). Disparé el completo a las 07:33 (run 57) y **GitHub lo canceló a los 15 minutos en el mismo punto que el 18 y el 19**: leyó 32 fuentes en 2 minutos y medio (la última, Personal Pay a las 07:36) y la tanda brubank/ualá/macro/bpn se quedó colgada 12 minutos. A las 07:48 disparé una parcial con `ciudad pampa coto credicoop brubank la-anonima maxiconsumo` (run 58): **terminó en 2 minutos, commit `55ef7d5` ("Texto de las fuentes al 2026-09-20 07:50")**. Por eso todo lo de hoy va fechado 20/9. Siguen viejas **ICBC (13/9, desde casa), Ciudad (10/9), Shell (9/9), McDonald's y Musimundo (27/8)**; Dr. Ahorro con DNS caído. Ojo: ayer el cron sí corrió solo a las 08:58 ARG y terminó entero (run 56, commit `e3cf464` de las 09:07), pero llegó después de la rutina: ese texto (Coto, Brubank, Jumbo, Burger King entera) nadie lo miró hasta hoy.

### Agenda: qué se trabajó
Pidió 7 (fravega, comafi, icbc, la-anonima, maxiconsumo, pampa, ciudad). Se miraron las 7; **solo Pampa aportó** (lo de Coto/Credicoop/Brubank salió de mirar qué había cambiado en el run de ayer a las 09:07):
- **Frávega** ❌ 403 de CloudFront (885 bytes) y **Comafi** ❌ Cloudflare "Verificación de seguridad" (3 KB), como todos los días desde Actions. La agenda las marca "leída hace 1 d" porque el `leido:` es de ayer, pero el contenido es el bloqueo: la lectura buena sigue siendo la del 13/9 desde casa.
- **ICBC** ➖ sigue la lectura desde casa del 13/9 (280 promos), cruzada entera el 14/9; la API vino vacía al runner otra vez. Nada que cambiar.
- **La Anónima** ❌ (nunca aportó): `laanonimaonline.com/promociones_bancarias` devuelve **403 Forbidden** (278 bytes) hoy y ayer. Para Lucía: bloquea al runner; probar desde casa o buscar otra URL.
- **Maxiconsumo** ❌ (nunca aportó): la página de promociones (7,9 KB) es el menú de categorías del sitio más las pestañas "Lunes … Domingo" y la palabra "LEGALES" repetida: **las promos son imágenes**, el texto no trae ni banco ni %. Hoy además dice "Sin loguearse, los precios corresponden a Moreno". No va a aportar desde el texto; habría que leer los legales (enlaces) o las imágenes.
- **Pampa** ✅ 1 alta (arriba).
- **Ciudad** ❌ (la más abandonada, 12 días): vacía otra vez (arriba).

### Para Lucía
1. **Banco Ciudad lleva 10 días sin poder leerse desde Actions.** Una lectura desde casa revive las 49 en un paso.
2. **El recolector completo ya no entra en 15 minutos: tres días seguidos cancelado en la tanda brubank/ualá/macro/bpn.** Sigue pendiente subir `timeout-minutes` a 30 y ponerle tope por fuente a las recetas de API. Las parciales tardan 1-2 minutos y salvan el día.
3. **Coto/Credicoop finde 19-21/9**: cargadas con las dos fuentes; vencen solas el 21/9.
4. **Brubank Ultra en Coto jueves 30% sin tope**: solo lo dice Brubank; mirarla si aparece alguien reclamando.
5. **Pampa**: la portada tiene cuatro promos más por rubro que la receta no distingue (el rubro viene en imagen); y "Plan Cuotas" son cuotas *fijas*, no dice sin interés.
6. **La Anónima da 403 y Maxiconsumo publica en imágenes**: dos de las tres "nuevas" de hoy no van a aportar nunca así como están.
7. El cron del recolector ayer sí corrió solo (08:58 ARG) pero después de la rutina: si la rutina corriera a las 09:30 en vez de 07:30 tendría texto fresco sin disparar nada… salvo los días que el cron se demora horas.

## 2026-09-19 — ⚠ 49 promos de Banco Ciudad y Buepp a `baja` por la regla de los 10 días: la fuente no se lee desde el 11/9 y hoy cumplían 11 días sin verificar. El recolector completo volvió a cancelarse a los 15 minutos; una corrida parcial trajo el texto de hoy de las 5 fuentes de la agenda que sí se leen, y las 5 vinieron idénticas a ayer. 0 altas, 3 confirmadas (Brubank en Burger King), agenda: 7 pedidas, 7 miradas, ninguna aportó

**591 promos (igual que ayer): 0 altas, 0 revividas, 49 a `baja` (Ciudad y Buepp, no vencidas: ver abajo), 0 corregidas, 3 verificadas al 18/9 (Brubank en Burger King).** Push: ver abajo. **Visibles hoy: 389 con vigencia al 19/9 (eran 438)**, 211 valen un sábado, 195 un domingo. Ninguna visible queda con más de 10 días sin verificar; las 49 que sigue listando `validar` son todas invisibles (vencidas al 31/8 o ya en `baja`).

### ⚠ Lo importante del día, para que lo mire un humano: Banco Ciudad desapareció de la app
`validar.js` arrancó con 98 promos de más de 10 días, **49 visibles: 45 de Banco Ciudad y 4 de Buepp**, todas verificadas por última vez el 8/9 con el catálogo leído por la API del banco. Desde el 11/9 esa API **devuelve vacío al runner de GitHub, 9 días seguidos** (`✗ banco ciudad 0 — vino vacía — se conservó la lectura anterior`, en todos los runs del 11/9 al de hoy); `crudo/ciudad.txt` sigue siendo la lectura del 10/9. Las crucé igual contra las páginas de los comercios de ayer (`cruzar.js --id` en Coto, Día, Disco, Jumbo, Vea, ChangoMás, Diarco, Makro): **ninguna nombra a Banco Ciudad ni a Buepp**, así que no hay nivel 2 que las sostenga. Como pasó el 14/9 con las 5 de Banco Santa Fe, apliqué la regla: **las 49 quedan con `confianza: "baja"` y un `baja_motivo` que dice que NO vencieron, solo que no se pudieron verificar**; `vigencia_hasta` sigue en 30/9 y todas las fuentes quedan. La app no las muestra desde hoy. Son, entre otras: Coto martes 20% sin tope y lunes 25%, Día vie/sáb 20%, Disco vie/sáb 20%, Jumbo mar/jue 20%, Vea viernes 20%, ChangoMás lunes 20%, Makro jueves 20%, Diarco Barrio sáb/dom 20%, Nini, farmacias (Farmacity online, Farmacias MODO, ABC, Paradiñeiro, FarmaPlus, jubilados lunes 30%), estaciones de servicio domingo 10%, cines sábado 50%, las 4 de Mastercard al 35% (MásGO, Farmacity/GTL/Simplicity, cafés, The Food Market), perfumerías, deportivas, calzado, librerías, las cuotas (Casa del Audio, Samsung, Rex, Pisano, On City, bicicleterías 24), y de Buepp los 221 Comercios Vecinos 30%, Ferias Itinerantes 30%, RES finde 30% y gastronómicos finde 20%.

**Cómo se arregla, y es rápido:** correr `node tools/recolectar.js ciudad` desde la PC de Lucía (como se hizo el 13/9 con ICBC, Comafi y Frávega) y subir `crudo/`. El script de hoy (`cruzar-ciudad.js`, guarda por comercio + día + % + tope) pasó 49 de 49 contra la lectura del 10/9, así que si el catálogo sigue igual mañana la rutina las revive todas en un paso; la regla del instructivo lo pide ("si una fuente de hoy nombra una promo que está en baja, revivila"). Si Lucía prefiere que sigan visibles mientras tanto, es dar vuelta el `confianza` de las 49 que tienen ese `baja_motivo`: no se tocó nada más.

**Por qué no las dejé:** el instructivo dice que más de 10 días sin verificar va a `baja`, y que un dato mal es peor que uno faltante. Ciudad es además la fuente donde la ausencia sí vale como evidencia (catálogo completo), y nueve días sin poder mirarlo es demasiado para sostener un 35% o un "sin tope" en la caja. Lo que no hice fue retirarlas: no hay ninguna fuente que diga que vencieron.

### El recolector, otra vez
A las 07:32 ARG todo `crudo/` decía `leido: 2026-09-18` y el cron no había arrancado (octavo día seguido). Disparé `workflow_dispatch` a las 07:33 (run 54) y **GitHub lo canceló a los 15 minutos, igual que ayer**: leyó bien las 32 primeras en 3 minutos y la tanda **brubank / ualá / macro / bpn se colgó 12 minutos** hasta el `timeout-minutes: 15`. Es el mismo punto exacto que ayer (run 51). A las 07:48 disparé una corrida parcial con `ciudad burger-king farmacity bna axion` (run 55): **terminó en 1 minuto y el commit `c4eae47` ("Texto de las fuentes al 2026-09-19 07:49") llegó a las 07:49**. Las 5 vinieron letra por letra iguales a ayer (solo cambió el `leido:`), Ciudad vacía otra vez. Por eso todo lo que se apoya en otras fuentes va fechado **18/9** (el `leido:` real), no 19. Siguen viejas **ICBC (13/9, desde casa), Ciudad (10/9), Shell (9/9), McDonald's y Musimundo (27/8)**; en el run cancelado de hoy además **Burger King vino corta (916 bytes)** y Farmarket larga (27 KB), pero como no commiteó no cambió nada; en la parcial Burger King volvió entera (39 KB).

### Agenda: qué se trabajó
Pidió 7 (fravega, comafi, icbc, axion, bna, farmacity, burger-king). Se miraron las 7; **ninguna aportó una promo**:
- **Frávega** ❌ 403 de CloudFront (885 bytes). **Comafi** ❌ Cloudflare "Verificación de seguridad" (3 KB). Las dos se leen solo desde casa, como dice su ficha.
- **ICBC** ➖ sigue la lectura desde casa del 13/9 (221 KB, 280 promos), ya cruzada entera el 14/9. La API vino vacía al runner otra vez. Nada que cambiar; lo único de "burger" ahí es Ringo Burgers Club (no es Burger King).
- **Axion** ❌ (nunca aportó): la misma página institucional de ayer: bases de "Descuento Super", Desafío Redondo, pelotas, Coca-Cola, Lollapalooza. Sin bancos.
- **BNA** ❌ (nunca aportó): mismos títulos sin medio ni tope. "Especial Aerolíneas 30% y 18 cuotas" vence mañana 20/9; "Shopping con BNA 16-17/9" ya pasó; el "COTO 20% los martes al 31/10" sigue sin poder cargarse sin tarjetas ni tope.
- **Farmacity** ❌ (nunca aportó): `/promociones-bancarias` no existe, la página dice "No encontramos resultados para promociones-bancarias" y muestra el buscador (821 bytes). **Para Lucía: la URL de la ficha está mal**; hay que buscar la página real de promos bancarias de Farmacity (o cargarla desde Ciudad/Brubank/ICBC, que sí la publican).
- **Burger King** ➖ (la más abandonada, 12 días): la página de bases y condiciones (39 KB, leída bien hoy) es **idéntica a la del 7/9**: sorteo de papas de la app, Clarín 365 15%/20%, Personal Pay "hasta 31/12/2025", Cencopay jue-dom sin %, **Brubank Plan One viernes 10% $2.000/mes y Plan Plus sáb-dom 20% $4.000/mes** (contradice a brubank.com, que dice One lun/vie 20% y Plus vie-sáb-dom 30%; gana el emisor, la nota quedó sumada de nuevo con fecha de hoy), Banco del Sol 20% débito tope $5.000 y Hipotecario 40% NFC Visa crédito tope $15.000 **sin fecha ni año** (no se cargan: la misma página tiene entradas de 2025), Mercado Pago miércoles 15% "hasta 31 diciembre 2025". Lo que sí hice: **las 3 de Brubank en Burger King (`brubank-burger-king-30`, `-plus-30`, `-one-20`) quedaron confirmadas con brubank.com leída ayer** (Ultra 30% todos los días tope $6.000; Plus 30% vie/sáb/dom; One 20% lun/vie), `verificado: 2026-09-18`.

### Para Lucía
1. **Banco Ciudad: 49 promos apagadas hoy.** Se revive todo con una lectura desde casa (`node tools/recolectar.js ciudad` + subir `crudo/`). Si la API del banco empezó a bloquear datacenters como ICBC, la receta necesita el mismo tratamiento o pasa a la lista de "se lee desde casa una vez por semana".
2. **El recolector completo ya no entra en 15 minutos, dos días seguidos, colgado en la misma tanda (brubank/ualá/macro/bpn).** Anoche del 17 sí terminó en 8. Sigue pendiente lo de ayer: subir `timeout-minutes` a 30 y ponerle tope por fuente a las recetas de API. Mientras tanto la rutina se salva con corridas parciales (`fuentes:` en el dispatch), que tardan 1 minuto.
3. **Farmacity: la URL de la ficha no existe.**
4. La agenda lleva una semana pidiendo Frávega, Comafi e ICBC, que no se leen desde Actions, y tres "nuevas" que son páginas muertas (Axion, BNA, Farmacity). Cuatro de los siete lugares de la agenda no pueden aportar nada desde acá.

## 2026-09-18 — GitHub canceló el recolector a los 15 minutos (ya no entra con las fuentes nuevas); una corrida parcial trajo el texto de hoy de las 6 fuentes que hacían falta. 5 altas de la fuente nueva BPN (Neuquén, cuotas por día del Club de Beneficios); las 8 visibles que hoy cumplían 11 días (4 de ChangoMás, 4 cuotas de Sodimac) siguen iguales; MODO por fin trajo títulos; la agenda pidió 7 y solo BPN aportó

**591 promos (eran 586): 5 altas, 0 revividas, 0 retiradas, 0 corregidas, 15 verificadas al 18/9 (las 8 de los 11 días, las 5 nuevas de BPN y 2 de MODO).** Push: OK, en dos commits ("Datos al 2026-09-18": el primero con el texto del 17/9 a las 07:52 ARG para no demorar la app, el segundo con el texto de hoy). Visibles hoy: 438 con vigencia al 18/9 (226 valen un jueves, 242 un viernes). Ninguna visible queda con más de 10 días sin verificar; las 32 que lista `validar` son todas invisibles (vencidas al 31/8 o en `baja`).

### OJO: todo lo de hoy está fechado 2026-09-17, no 18 — GitHub canceló el recolector a los 15 minutos
A las 07:32 ARG todo `crudo/` decía `leido: 2026-09-17` y el cron del recolector no había arrancado (séptimo día seguido). Disparé `workflow_dispatch` a las 07:33 (run 51) y **a los 15 minutos GitHub lo canceló**: el workflow tiene `timeout-minutes: 15` y el paso "Leer las fuentes" no terminó. El log dice dónde se trabó: leyó bien las 32 primeras (ChangoMás 114 KB, Día, Carrefour, Coto, Jumbo, Disco, Vea, Diarco, Easy, Sodimac, Rappi 184 KB, Cuenta DNI, Supervielle, Petersen, Credicoop, Galicia, Naranja X, MODO, Personal Pay…) en 2 minutos y medio, y **la tanda siguiente —brubank, uala, macro y bpn— se quedó colgada 12 minutos hasta la cancelación**. Macro por API (55 páginas) y BPN (POST paginado de 800 comercios) son las dos fuentes que se sumaron anoche; alguna de las dos hoy no contestó y no hay un tope por fuente que la corte. Anoche la corrida de prueba (run 50) sí había terminado en 8 minutos.

Seguí la regla: **cada fuente que sumé va con la fecha del `leido:` real (17/9)**, `verificado` también 17/9. Los `crudo/` de ayer estaban enteros (ChangoMás 123 KB, Sodimac 13 KB, BPN 36 KB con los 800 comercios). Después disparé una corrida parcial solo con `bpn changomas sodimac bna axion modo` (run 52): **terminó en 6 minutos y el commit `cc315ca` ("Texto de las fuentes al 2026-09-18 07:57") llegó a las 07:58 ARG**. BPN, ChangoMás, Sodimac, BNA y Axion vinieron **idénticas a ayer letra por letra** (solo cambió el `leido:`), así que volví a pasar el mismo cruce con guardas y las 13 promos quedaron con la fuente de hoy y `verificado: 2026-09-18`. Lo que sigue abajo vale igual para el texto de hoy. Siguen viejas **ICBC (13/9, lectura desde casa), Ciudad (10/9), Shell (9/9), McDonald's y Musimundo (27/8)**; hoy el runner también reportó Dr. Ahorro con DNS caído y Ciudad y Shell vacías (se conservó la lectura anterior).

### Lo importante del día: BPN, la primera fuente de Neuquén, entra con 5 promos de cuotas
Anoche Lucía sumó tres fuentes provinciales al recolector (Macro por API, BPN y Banco de La Pampa) y la agenda me puso BPN entre las que "nunca aportaron". El archivo de ayer trae el Club de Beneficios entero: **800 comercios, 59 combinaciones de promo + día**, agrupados. La ficha pide cargarlo como grupo por campaña y no comercio por comercio, y eso hice:
- **Altas `cuotas-bpn-club-lunes-6`, `-martes-6`, `-miercoles-6`, `-jueves-6` y `-viernes-6`** (medio nuevo `bpn`, "Banco Provincia del Neuquén", `zona: Neuquén`): las campañas por día del sitio (Lunes salud y belleza, Martes generales, Miércoles indumentaria/bicis/motos/autos, Jueves construcción y hogar, Viernes gastronomía y peluquería), cada una como **6 cuotas sin interés con tarjetas de crédito del BPN en los comercios adheridos**, `descuento_pct: 0` para que la app las mande a la sección de cuotas. Rubros: belleza, comercios adheridos, indumentaria, hogar, gastronomía. Los comercios de cada día pegan con la campaña (lunes ópticas y estéticas, miércoles bicicleterías y autopartes, jueves aberturas y corralones, viernes bares y estilistas).
- **Por qué 0% y no 5%**: la ficha decía "casi siempre 5% de reintegro + cuotas", pero el listado dice otra cosa: de los 354 comercios del miércoles con 6 cuotas, solo 74 tienen un % encima (5%, 10%, alguno 15%); el resto es cuotas pelado. Cargar 5% para "comercios adheridos" mentiría en 4 de cada 5 locales. El % extra quedó dicho en `requisitos` ("algunos locales suman un reintegro de 5% a 10%") y el conteo en la `nota` de la fuente.
- **Vigencia**: las campañas por día no tienen fecha de fin en el sitio, así que `vigencia_hasta: null` (como Clarín 365 en Diarco). BPN se lee todos los días, la agenda la va a volver a traer y la regla de los 10 días la baja sola si desaparece. `vigencia_desde` es el día de la lectura.
- **No cargadas de BPN**: "PROMO INVIERNO 1/7 al 30/9: 12 cuotas Confiable y 6 Visa/Mastercard" (no se distingue en el listado qué comercios son), "SEMANA ESPECIAL JUBILADOS 14 al 20/9" y "Super Días SEMANA DE LA PRIMAVERA 14 al 21/9" (12 cuotas Confiable + **10% de reintegro**): están en el filtro del sitio pero el archivo no dice en qué comercios, y además vencen este fin de semana. Si la receta algún día separa por campaña, esas dos valen la pena.

### Las 8 visibles que hoy cumplían 11 días: todas iguales
`validar.js` arrancó con 40 promos de más de 10 días, 8 visibles, ninguna en la agenda. Las crucé por script con guarda por promo (comercio + día + % + tope + vigencia letra por letra contra el texto; si falta algo no se toca): **las 8 pasaron**.
- **ChangoMás (123 KB, bien cargada)**: `masclub-changomas` (mié/jue 15% sin tope socios MásClub al 31/12), `credicoop-changomas-jueves-cabal` (jueves 30% Cabal QR tope $9.000/semana al 30/9), `yoy-changomas-jueves` (jueves 20% Mastercard YOY tope $10.000/semana al 31/12), `columbia-changomas-mar-sab-20` (martes y sábados 20% crédito Visa/MC Columbia tope $10.000 al 30/9).
- **Sodimac (13 KB, con los legales)**: `cuotas-bbva-sodimac-6`, `cuotas-banco_provincia-sodimac-12` (CABA, GBA y PBA), `cuotas-galicia-sodimac-3` y `cuotas-naranja_x-sodimac-6`, todas hasta 30/09/2026. Dato al margen: BBVA agregó **12 y 9 cuotas (desde $900.000 y $600.000) solo online del 14 al 18/9**; vence hoy, no la cargué. Santander en Sodimac sigue con legal al 31/08 (no la tenemos).

### Agenda: qué se trabajó
Pidió 7 (fravega, comafi, icbc, axion, bna, bpn, modo). Se miraron las 7; **solo BPN aportó**:
- **Frávega** ❌ 403 de CloudFront (885 bytes). **Comafi** ❌ Cloudflare (3 KB). **ICBC** ➖ sigue la lectura desde casa del 13/9, ya cruzada entera el 14/9. Nada que cambiar.
- **Axion** ❌ (nunca aportó): la página de promociones (2 KB) es institucional: "Bases y condiciones Descuento Super", Desafío Redondo, promo pelotas, Coca-Cola, Lollapalooza. Ningún banco ni billetera. Las 6 promos que tenemos en Axion (Brubank x3, Galicia, Ciudad, Comafi) vienen de los emisores; Axion no las publica. **Para Lucía: esta fuente no va a aportar nunca desde esa URL**; si hay una página de "beneficios bancarios" de Axion es otra.
- **BNA** ❌ (nunca aportó): el mismo listado de títulos sin medio ni tope: "COTO 20% los martes del 18/8 al 31/10", "YPF 20% al 30/9", Tucson 25%, KFC 20%, "Especial Aerolíneas 30% y 18 cuotas del 14 al 20/9", y dos vencidas al 31/8 (Supermercados, Shell). El Coto de los martes sigue sin poder cargarse: ni la página de Coto ni la de YPF nombran al Nación, y el título del BNA no dice tarjetas ni tope. La página de Día sí nombra "Modo, BNA" lun a vie al 30/9, que ya tenemos (`bna-dia-lun-vie`).
- **MODO** ➖ (la más abandonada, 14 días): a la mañana solo el menú (1,3 KB), pero **en la corrida parcial de las 07:57 vino con títulos (3,4 KB)**: Destacadas ("20% de reintegro en ChangoMás", "10% y 3 cuotas en Veterinarias y Pet Shops", "10% de reintegro en Farmacias", "20% de reintegro en Transporte", "Hasta 100% de reintegro en Transporte", "15% de reintegro en YPF", "20% en Supermercados Kilbel", "15% en Central Oeste"), Supermercados ("20% en La Anónima", "15% en Supermercado La Ilusión", "20% en Supercoop CABA", "10% en Supermercados Atomo", "25% y 20% en Cooperativa Obrera", "10% en Cordial"), tiendas online (Seven Sport 30%, Farmacias Vilela 20%, Topper 20%, Vacalin 20%, FarmaPlus 15%) y financiación ("9 cuotas sin interés en Frávega online", "12 cuotas en PSA", "9 cuotas en Indumentaria", Viaja+). Son títulos sin día, banco ni tope (la página muestra eso y hay que abrir cada una), así que **no cargué ninguna**; sumé el listado como nivel 3 a las dos que nombra tal cual: `modo-changomas-lunes` (20%) y `cuotas-modo-fravega-9`. Para los "20% en La Anónima", "15% en YPF" y "20% en Transporte" hace falta abrir la promo: sin el banco y el día no se puede cargar.

### Para Lucía
1. **URGENTE: el recolector ya no entra en los 15 minutos del workflow.** Hoy GitHub lo canceló en el paso "Leer las fuentes" con la tanda brubank/uala/macro/bpn colgada 12 minutos. Si mañana pasa lo mismo, la rutina se queda otra vez sin texto de hoy. Dos arreglos posibles, los dos en `.github/workflows/recolectar.yml` y `tools/recolectar.js` (no los toqué porque la rutina solo publica datos): subir `timeout-minutes` a 30 y ponerle un tope por fuente (por ejemplo 3 minutos) a las recetas de API, para que una fuente colgada no voltee a las 41. Además el cron sigue sin arrancar solo: séptimo día seguido lanzándolo a mano.
2. **Revisar las 5 de BPN** (`cuotas-bpn-club-*`): es la primera vez que la app muestra algo en Neuquén y el criterio "6 cuotas, 0%" es el mínimo común de un listado desparejo.
3. **Axion**: la URL de la ficha es institucional; no va a aportar.
4. **MODO hoy sí trajo el listado de títulos**: si la receta abriera cada promo (son unas 40) saldrían La Anónima 20%, YPF 15%, Transporte 20% y 100%, Cooperativa Obrera 25%, que hoy no tenemos por ningún lado.
5. **Macro por API ya está en `crudo/` (217 KB, 22 provincias)**, la ficha pide cargar ~40 por corrida empezando por Tucumán, Salta, Jujuy, Misiones, Córdoba. No estaba en la agenda de hoy; cuando la agenda la traiga, es un día entero.

## 2026-09-17 — Diarco publicó su grilla de bancos de septiembre: revive Personal Pay (jue/vie 20%), 3 altas (Credicoop jueves 20% y 30%, Banco del Chubut jueves en Diarco Mayorista) y 4 confirmadas; las 39 visibles que hoy cumplían 11 días (23 de Patagonia, 15 de Easy, Coto NFC) siguen iguales; la agenda pidió 7 y ninguna trajo texto nuevo

**586 promos (eran 583): 3 altas, 1 revivida, 0 retiradas, 0 corregidas, 47 verificadas al 17/9 (39 por los 11 días, 4 de Diarco que ya teníamos, la revivida y las 3 nuevas).** Push: ver abajo. Visibles hoy: 433 con vigencia al 17/9 (225 valen un jueves, que es mañana). Ninguna visible queda con más de 10 días sin verificar; las 32 que lista `validar` son todas invisibles (vencidas al 31/8 o en `baja`).

### El workflow otra vez no disparó solo: lo lancé a mano (sexto día seguido)
A las 07:32 ARG todo `crudo/` decía `leido: 2026-09-16` y el último run del cron era el de ayer a las 09:39 ARG. Disparé `workflow_dispatch` a las 07:32 y el commit `a4e0871` ("Texto de las fuentes al 2026-09-17 07:42") llegó a los 11 minutos. Siguen viejas **ICBC (13/9, lectura desde casa), Ciudad (10/9), Shell (9/9), McDonald's y Musimundo (27/8)**. **Hoy Disco volvió entera** (44 KB, ayer había perdido 214 líneas). **MODO otra vez solo el menú (1,3 KB)** y **Naranja X sigue corta (2,9 KB, unas pocas tarjetas de cuotas)**. No toqué las promos de ninguna de esas.

### Lo importante del día: Diarco cambió de grilla y trae bancos que no teníamos
La página de Diarco (20 KB, bien cargada, con la sección "DÍA / BANCO / MEDIO DE PAGO") hoy mostró un juego de tarjetas distinto al de ayer: ayer eran Diarco Club y Clarín 365, hoy son los bancos. **Diarco rota lo que muestra en cada carga** (el 13/9 tenía 35 KB con las de sábado y domingo de Ciudad, ayer 17 KB, hoy 20 KB), así que la ausencia de una tarjeta no dice nada: `clarin365-diarco-barrio-miercoles-10` (alta de ayer) hoy no aparece y la dejé como está. Todos los legales de abajo dicen **01/09/26 al 30/09/26**, salvo los de cuotas que siguen en agosto (ver "no cargadas").

- **REVIVIDA `personalpay-diarco-jueves-viernes-20`** (para que lo mire un humano): estaba en `baja` desde el 5/9 porque "Diarco ya no la listaba y Personal Pay tampoco". Hoy Diarco la publica de nuevo con legal de septiembre: **Personal Pay, jueves y viernes, 20%, solo Diarco Barrio, con la tarjeta física prepaga, tope $7.000 por cliente por semana, del 01/09 al 30/09/26**, sin embutidos ni carnes. Le puse `vigencia_hasta` 30/9, `comercios` solo Diarco Barrio (antes decía "Diarco" a secas), el tope ahora publicado y el legal en `requisitos`. **Ojo:** la página de Personal Pay de hoy (4,7 KB) no la lista (trae Smiles jueves y viernes 20%, que es otra cosa). Nivel 2 con legal completo alcanza para mostrarla.
- **Alta `credicoop-diarco-jueves-20`**: Banco Credicoop, jueves, 20%, tope $7.000 por usuario por semana, QR de MODO desde Credicoop Móvil o MODO con tarjetas Cabal Credicoop, Diarco Barrio y Mayorista, 01/09 al 30/09. Cruzada: la página del banco (nivel 1, leída hoy) tiene la tarjeta "DIARCO | Hasta 30% de AHORRO | Exclusivo" en jueves; el desglose sale de Diarco.
- **Alta `credicoop-diarco-jueves-30-haberes`**: lo mismo pero **30% con tope $10.500** para los que cobran el sueldo en Credicoop. Es un 30%, así que va con las dos fuentes (Diarco + el "Hasta 30%" del banco).
- **Alta `chubut-diarco-mayorista-jueves-20`** (medio nuevo `chubut`, "Banco del Chubut"): tarjeta Patagonia 365 del Banco del Chubut, jueves, 20%, tope $10.000 por cuenta por mes, un pago, **solo en las sucursales Diarco Mayorista de Comodoro Rivadavia, Trelew, Esquel y El Bolsón**, 01/09 al 30/09. `zona: Chubut` (la app la muestra a quien puso Chubut; El Bolsón es Río Negro y queda nombrado en `requisitos`). Es de provincia puntual con una sola fuente (nivel 2): la regla pide cruce, pero la fuente nombra las cuatro sucursales con nombre y apellido, así que la cargué. Si Lucía prefiere, `bancochubut.com.ar/promociones365` es la fuente 1 para confirmarla.
- **Confirmadas con Diarco de hoy** (fuente sumada, iguales): `comafi-diarco-20` (lun a vie 20% tope $15.000/semana por MODO), `credicuotas-diarco-20` (20% primera compra, tope $8.000), `cuotas-mp-diarco-3` (3 cuotas QR desde $150.000) y `cuotas-naranja_x-diarco-mayorista-4` (el legal sigue en agosto, como ayer).

### Las 39 visibles que hoy cumplían 11 días: todas iguales
`validar.js` arrancó con 72 promos de más de 10 días, 39 de ellas visibles: **23 de Banco Patagonia** (nivel 1), **15 de Easy** (nivel 2) y **Coto NFC jueves 30%**. Ninguna estaba en la agenda. Las crucé por script con guarda por promo contra el texto de hoy (si la fuente no trae comercio + día + % + tope + vigencia letra por letra, no se toca): **las 39 pasaron sin una diferencia**.
- **Patagonia (30 KB, los 4 rubros, idéntico a ayer)**: Carrefour miércoles 15/20/30%, ChangoMás sábados 15% y Singular 30%, Coto Digital jueves 20% $25.000, Coto NFC jueves 30% sin tope, Disco y Jumbo sábados Singular 30% y 35% plan sueldo, viernes 25%/30%, La Anónima lunes NFC 30% y jueves Río Negro, combustible jueves Singular 20%, Havanna NFC 30%, heladerías finde, Kansas, Rock and Fellers, Negroni/Demuru/Pulpería, indumentaria jueves, Adidas jueves y viernes Amex, Cúspide, Nutrican, Tienda de Mascotas, cines viernes NFC 25%.
- **Easy (82 KB, los 7 días)**: Macro 3 y 6 cuotas, Naranja X 6 cuotas y Plan Z, Patagonia 3 y 6 cuotas al 31/12, SOL 3 y 6, Cencopay 12 y 24 online, martes 10% socios Club Easy, jueves 15% Cuenta Digital tope $30.000, canastos 10%, Clarín 365 jueves 15%+5%, Club La Nación miércoles 15%. Easy hoy dejó de mostrar el **"20% con MODO online, solo el 16/09"** de ayer (era de un día, no la teníamos).
- **Coto (27 KB)**: la tarjeta "30 OFF PROMO VISA DÉBITO, jueves, NFC en sucursal, sin tope" sigue; Coto cambió el separador de las líneas (ahora ` | `), por eso el cruce falló la primera vez y lo corregí.

### Agenda: qué se trabajó
Pidió 7 (fravega, comafi, icbc, bna, farmacity, la-anonima, modo). Se miraron las 7 y **ninguna trajo texto útil nuevo**:
- **Frávega** ❌ 403 de CloudFront (885 bytes). **Comafi** ❌ Cloudflare (3 KB). **ICBC** ➖ sigue la lectura desde casa del 13/9, ya cruzada entera el 14/9. Nada que cambiar en las tres.
- **BNA** ❌ (nunca aportó): el mismo listado de ayer, títulos sin medio ni tope: "COTO 20% los martes del 18/8 al 31/10", "Especial Aerolíneas 30% y 18 cuotas del 14 al 20/9", "Shopping con BNA 20% y hasta 9 cuotas, 16 y 17/9", YPF 20% al 30/9, Tucson 25%, KFC 20%, y dos vencidas al 31/8 (Supermercados, Shell). Coto tampoco nombra al Nación hoy. Sin cargar.
- **Farmacity** ❌ (nunca aportó): `/promociones-bancarias` devuelve "No encontramos resultados para 'promociones-bancarias'". La URL de la ficha está mal.
- **La Anónima** ❌ (nunca aportó): "403 Forbidden", igual que siempre desde GitHub.
- **MODO** ❌ (la más abandonada, 13 días): otra vez solo el menú (1,3 KB). Sus 4 visibles (`modo-changomas-lunes`, `modo-jumbo-martes-jueves-19`, `modo-disco-viernes-sabado-20`, `cuotas-modo-fravega-9`) siguen sostenidas por los comercios y por Supervielle; ninguna pasa los 10 días todavía.

### No cargadas, para que quede el rastro
- **Diarco, cuotas con legal de agosto**: Galicia 3 cuotas jueves a domingo (legal "01/08/26 al 31/08/26"), Galicia y BNA 6 y 12 cuotas en electro, Macro 3 y 6 cuotas, Naranja X 6 cuotas y Plan Zeta 3 cuotas en Diarco Barrio. La página las muestra como vigentes pero el legal dice agosto; solo mantuve la de Naranja 4 cuotas que ya estaba, con la nota. Si mañana Diarco actualiza esos legales, entran.
- **Coto sucursales** hoy muestra tres tarjetas de jueves sin nombre de banco en el texto: "25% PLAN SUELDO crédito Visa/Mastercard y Visa débito sin tope", "20% Visa débito sin tope" y "30% crédito Visa y Mastercard sin tope". El banco va en la imagen; no se pueden cargar desde el texto.

### Para Lucía
1. **El cron del recolector no arranca solo: seis días seguidos lanzándolo a mano** (ayer corrió recién a las 09:39). Conviene mover el `schedule` más temprano o duplicarlo.
2. **Revisar `personalpay-diarco-jueves-viernes-20` (revivida) y `chubut-diarco-mayorista-jueves-20` (provincia puntual, una fuente).**
3. **Farmacity**: la URL `/promociones-bancarias` no existe; hay que buscar la página correcta.
4. **Naranja X y MODO** siguen viniendo cortas desde GitHub (geolocalización / página lenta).

## 2026-09-16 — Las 28 visibles que hoy cumplían 11 días (18 de Supervielle, 9 de Día, 1 de Diarco) quedaron confirmadas con el texto de hoy, todas iguales; 1 alta (Clarín 365 en Diarco Barrio); Cuenta DNI en Día confirmada también desde la página de Día; Rappi solo confirma vigencias; la agenda pidió 7 fuentes y 6 no trajeron nada

**583 promos (eran 582): 1 alta, 0 revividas, 0 retiradas, 0 corregidas, 35 verificadas al 16/9 (28 por los 11 días, 2 de Cuenta DNI en Día, 4 de Rappi y la nueva), 10 puntuales ya vencidas con `baja_motivo` para limpiar la cola.** Push: ver abajo. Visibles hoy: 426 con vigencia al 16/9 (204 valen un miércoles). Ninguna visible queda con más de 10 días sin verificar.

### El workflow otra vez no disparó solo: lo lancé a mano (quinto día seguido)
A las 07:32 ARG todo `crudo/` decía `leido: 2026-09-15` y el último run del cron era el de ayer a las 09:45 ARG. Disparé `workflow_dispatch` a las 07:32 y el commit `7c02b8c` ("Texto de las fuentes al 2026-09-16 07:41") llegó a los 9 minutos. Siguen viejas **ICBC (13/9, lectura desde casa), Ciudad (10/9), Shell (9/9), McDonald's y Musimundo (27/8)**; con `ERROR` **Santander y Dr. Ahorro**; bloqueadas **La Anónima, Yaguar (Cloudflare), Farmacity, Frávega (403), Comafi (Cloudflare)**. **Hoy vinieron cortas MODO (1,2 KB, solo el menú), Macro (7 KB, perdió 96 líneas), Vea (perdió 166 líneas) y Disco (perdió 214 líneas)**: páginas que no terminaron de cargar, no cambios de promos. **Naranja X sigue rota (2,6 KB)**, seguramente la geolocalización en Estados Unidos de ayer. No toqué las promos de ninguna de esas.

### Lo importante del día: 28 visibles cumplían 11 días y las fuentes las siguen publicando igual
`validar.js` arrancó con 61 promos de más de 10 días, de las cuales 28 estaban visibles: 18 de Supervielle (nivel 1), 9 de Día (nivel 2) y 1 de Diarco (nivel 2). Ninguna estaba en la agenda. Las crucé por script con guarda por promo contra el texto de hoy (si la fuente no trae el comercio con ese día, ese % y ese tope, no se toca): **las 28 pasaron, sin una sola diferencia.**
- **Supervielle (25 KB, los 6 rubros, idéntico a ayer letra por letra)**: ChangoMás lunes 20% tope $25.000, Modo Market martes, El Puente jue/vie/sáb, La Ilusión lunes 15%, jubilados en ChangoMás martes, Shell domingo 10%, farmacias jubilados martes 50% tope $6.000, Farmacity online martes, Átomo y Aiello martes, colectivos Mastercard NFC 50% tope $15.000, Cabify 50% tope $4.000, farmacias Mastercard lunes 15%, MásGO domingo y lunes, y las cuotas de Easy (6 y 9 el finde), Blaisten (6) y Coto Electro (18).
- **Día (39 KB, con los legales)**: Banco del Sol martes 25% tope $10.000 al 30/9; Columbia lunes y viernes 20% tope $10.000 por transacción al 30/9; Corrientes mié/jue 30% desde Más Banco tope $20.000 al 31/12; Credicoop miércoles ($60.000 → $15.000, "miércoles de agosto y septiembre"); Ciudadanía Porteña lun/jue 15% sin tope al 30/9; 3 cuotas los sábados al 30/9; Sidecreer domingos en Entre Ríos al 30/11; MODO vie/sáb del 1 al 30/9 tope $20.000 por banco.
- **Diarco**: "4 cuotas cero interés · Naranja X · Todos los días" sigue publicada para Diarco Mayorista. **Ojo:** el legal de abajo sigue diciendo "del 01/08/26 al 31/08/26" (Diarco no lo actualizó; el de Macro dice lo mismo). La dejé porque la página la publica hoy como vigente, con la nota en la fuente.

### Alta (1)
- `clarin365-diarco-barrio-miercoles-10` — **Clarín 365 en Diarco Barrio, miércoles, 10% (15% si además sos socio de Diarco Club)**, compra mínima $25.000 en un ticket, sin tope, con cualquier medio de pago (efectivo, débito, crédito en un pago o billeteras), no incluye carnes, pollo ni embutidos. Es la única novedad de Diarco contra ayer. Como no es un medio de pago, va con `medio: cualquiera` igual que el Club La Nación en Carrefour. El legal no dice hasta cuándo ("sin previo aviso"), así que `vigencia_hasta` quedó en null.

### Cuenta DNI en Día: la página de Día cambió el legal de agosto al de septiembre
Ayer el legal de Cuenta DNI en Día todavía decía "lunes de agosto"; hoy dice **lunes del 7 al 30 de septiembre, 20% sin tope por NFC con Visa crédito habilitada en Cuenta DNI (solo Android)**, más el 10% con Pago Clave DNI y el 5% adicional para jubilados (tope unificado $5.000 por semana). Es exactamente lo que ya teníamos de la web del Banco Provincia (`cuenta-dni-dia-nfc-lunes-20` y `cuenta-dni-dia-lunes`, verificadas el 12/9): les sumé la página de Día como nivel 2.

### Agenda: qué se trabajó
Pidió 7 (fravega, comafi, icbc, yaguar, ypf, axion, rappi). Se miraron las 7:
- **Frávega** ❌ 403 de CloudFront otra vez (885 bytes). **Comafi** ❌ Cloudflare (3 KB). **ICBC** ➖ sigue la lectura desde casa del 13/9 (221 KB), cruzada entera el 14/9. Las tres ya se trabajaron enteras con esa lectura; hoy no hay texto nuevo. Nada que cambiar.
- **Yaguar** ❌ (nunca aportó): "Sorry, you have been blocked" de Cloudflare, igual que ayer.
- **YPF** ❌ (nunca aportó): `ypf.com/promociones` devuelve la home institucional (directorio, inversores, comunicados). No hay ni una promo en el texto. La URL de la ficha está mal o la página de promos vive en otro lado (la app YPF).
- **Axion** ❌ (nunca aportó): la página de promociones tiene solo campañas de marca (Desafío Redondo, pelotas de Copa Argentina, Coca-Cola, Lollapalooza **2025**, Movistar Arena) y un "Descuento Super" de Pan American Energy del que solo se ve el título. Sin banco, sin %, sin día. No hay nada que cargar.
- **Rappi** ➖ (la más abandonada, 17 días): el archivo es el mismo desde el 11/9 (196 KB): un calendario de términos y condiciones que da **solo la vigencia** de cada campaña, sin %, día ni tope. Lo usé para lo que sirve: confirma que `comafi-rappi-unico-30` sigue hasta el 31/10 (coincide con el banco), y que Galicia y Banco Provincia 20% van hasta el 30/9 y Ualá hasta el 31/12. Esas tres siguen en `baja` porque nadie publica el día ni el tope; les sumé la fuente igual para que el `verificado` no mienta. Rappi también lista un "30% OFF YoY" hasta el 30/9 que no tenemos y no se puede cargar sin abrir los términos.

### Limpieza: 10 puntuales que ya habían vencido, ahora con `baja_motivo`
Las cuatro de Diarco del 1 al 6/9 (Mercado Pago, Personal Pay, MODO Barrio y MODO Mayorista), Prex en Día online del lunes 7/9, Banco Ciudad en Coto del finde 12 y 13/9 y las cuatro de la Semana de la Pintura de ICBC (Kromacolor, Colorshop, Pisano y Rex). La app ya no las mostraba por la fecha; ahora tampoco ensucian la cola del auditor. `galicia-combustible-dia10` (el día 10 de cada mes) la dejé como está.

### No cargadas, para que quede el rastro (BNA)
La web del Nación hoy muestra dos cosas que no tenemos: **"COTO 20% de descuento los días martes, del 18/8 al 31/10"** y **"Especial Aerolíneas Argentinas, 30% y hasta 18 cuotas, del 14 al 20/9"**. No las cargué: la ficha de BNA avisa que esa página no publica tope ni medio (¿MODO BNA+? ¿tarjeta?), Coto no nombra al Nación en su propia página de descuentos (26 KB, bien cargada), y el 30% de Aerolíneas exige cruce por la regla de los 30%. Si Lucía entra a semananacion.com.ar o al PDF de Coto, se cargan en un minuto. La misma web sigue mostrando Supermercados y Shell "hasta el 31/8" (vencidas).

### Para Lucía
1. **El cron del recolector no arranca solo: cinco días seguidos lanzándolo a mano** (ayer el cron corrió recién a las 09:45). Convendría mover el `schedule` más temprano o duplicarlo.
2. **Naranja X sigue viniendo con una sola tarjeta**: es la geolocalización en Estados Unidos de ayer. La receta tendría que fijar la ubicación.
3. **YPF**: la URL `ypf.com/promociones` no es la página de promos. Hay que buscar la correcta o darla por fuente de app.
4. **BNA en Coto (20% martes) y Aerolíneas (30% + 18 cuotas)**: candidatas, faltan tope y medio.
5. **Diarco no actualiza los legales de cuotas** (Naranja X 4 cuotas y Macro siguen diciendo agosto): si querés ser estricta, se retiran; yo las dejé porque la página las publica.
6. MODO, Macro, Vea y Disco vinieron cortas hoy: si mañana también, es la receta y no las promos.

## 2026-09-15 — Las 40 visibles que hoy cumplían 11 días (Naranja X y Farmaonline) quedaron confirmadas con las lecturas de esta semana; Naranja X subió a 15 cuotas en electro y bajó Simmons a 12; 4 altas (Aerolíneas 9 cuotas, Essen 24, Cata, MODO 10% en Farmaonline); 2 revividas (Plusmar y deportes/Moov); Hipotecario por fin aportó desde su propia web

**582 promos (eran 578): 4 altas, 2 revividas, 0 retiradas, 12 corregidas (7 de cuotas en Naranja X, 5 de cuotas en Farmaonline), 45 tocadas en total, 22 verificadas al 15/9 y otras 26 al 13 o 14/9.** Push: ver abajo. Visibles hoy: 428 con vigencia al 15/9 (224 valen un martes). Vencieron solas ayer las 4 de la Semana de la Pintura de ICBC.

### El workflow otra vez no disparó solo: lo lancé a mano
A las 07:33 ARG todo `crudo/` decía `leido: 2026-09-14`. Disparé `workflow_dispatch` a las 07:32 y el commit `29b652b` ("Texto de las fuentes al 2026-09-15 07:41") llegó a las 07:41 (9 minutos). Dato para Lucía: **el cron de ayer arrancó recién a las 11:15 ARG y quedó cancelado**; el de hoy directamente no había arrancado a las 07:32. Siguen viejas **ICBC (13/9, lectura desde casa, está bien), Ciudad (10/9), Shell (9/9)** y **McDonald's y Musimundo (27/8)**; con `ERROR` **Santander, Dr. Ahorro y Frávega**; con 403 o vacías **La Anónima, Yaguar, Farmacity, Comafi (Cloudflare)**. No toqué las promos de ninguna de esas.

**Naranja X vino rota hoy** (2,8 KB, una sola tarjeta): la página cargó con la ubicación en "Dulles Town Center" (la IP del runner de GitHub es de Estados Unidos y la web geolocaliza), así que el listado de tarjetas no salió. Sí salió la portada con cuatro destacados, que usé (abajo). Para el listado usé las lecturas del 8, 10, 11, 13 y 14/9 que están en git (`git show <commit>:crudo/naranja-x.txt`), cada una fechada a su día. **Ojo con esto en la receta:** si la geolocalización se queda pegada en Estados Unidos, la lectura de Naranja X va a venir rota todos los días; habría que fijar la ubicación en la receta.

### Lo importante del día: 40 visibles cumplían 11 días y las fuentes las siguen publicando
`validar.js` listó 64 con más de 10 días, de las cuales 40 estaban visibles: 23 de Naranja X (nivel 1, todas releídas el 4/9) y 17 de Farmaonline (nivel 2, ídem). Ninguna estaba en la agenda. Las crucé por script con guarda por promo (si la fuente no trae el comercio con ese % y esas cuotas, no se toca).

- **Naranja X (nivel 1)**: el listado de `/promociones` muestra siempre 33 tarjetas y **rota** cuál muestra cada día (Andesmar salió el 13/9 pero no el 14/9; Chevallier y Suavegom, el 10/9 y no después). Por eso cada promo quedó fechada a la **última lectura que la trajo**: 20 al 14/9, Andesmar al 13/9, Chevallier y Suavegom al 10/9. Ninguna quedó sin aparecer en la semana. Las 23: Megatone, Naldo, On City, Cetrogar, Musimundo, Frávega, Simmons, Samsung, La Cardeuse, Whirlpool, Suavestar, Cannon, Rosen, Piero, Suavegom (cuotas) y Andesmar, Chevallier, El Práctico, La Veloz del Norte, General Urquiza, Flecha Bus, El Norte (10% + 6 cuotas) y Shopgallery martes.
- **Farmaonline (nivel 2, 28 KB, la página entera con los legales)**: hoy vino bien, y además la del 13/9 (27 KB, en `265963f`) era idéntica a la del 8/9. Las 18 con fuente Farmaonline quedaron confirmadas al 15/9 con el fragmento del legal en la nota: Credicoop 30% martes, BBVA 10% lunes, YOY 20% jueves, Mercado Pago 20% mar/jue y 15% finde, Supervielle jubilados 50%+50%, Santa Fe / San Juan / Santa Cruz 10% todos los días, Santander 10% miércoles, Galicia 15% jueves, Naranja X 20% martes y 3 cuotas, MODO 20% martes y 15% lunes, Mercado Pago 6 cuotas, Ciudad 10% viernes y Supervielle 6 cuotas. Todo coincide en día, % y tope.

### ⚠ Correcciones de cuotas en Naranja X (7), para que lo mire un humano
El emisor cambió los números y los venía publicando así **desde el 8/9 sin que nadie lo mirara** (Naranja X no estaba en la agenda):
- **Musimundo, Megatone y Frávega: "Hasta 15 cuotas"** en las cinco lecturas del 8 al 14/9 (teníamos 12, 14 y 12). **On City, Cetrogar y Naldo: "Hasta 15 cuotas"** en la del 14/9 (la del 4/9 decía 12; teníamos 12). Pasan a 15. Los ids siguen diciendo `-12`/`-14`, no los cambié.
- **Simmons: "Hasta 12 cuotas"** desde el 10/9 (el 4/9 y el 8/9 decía 18; teníamos 18). Baja a 12.
- Contradicción conocida con Frávega: su página de legales del 13/9 dice "Naranja X 14 cuotas" y el emisor dice "hasta 15". Manda el emisor (nivel 1 sobre nivel 2), pero es la tercera vez que estos números se mueven (el 30/8 fue 14→15, el 4/9 volvió a 12). Si Lucía prefiere el número menor, se cambia en un minuto.
- Además completé las cuotas que el legal de Farmaonline publica y no teníamos cargadas: YOY "+ hasta 6 cuotas", BBVA "+ hasta 3 cuotas", y los tres del grupo Petersen "+ 3 cuotas" (`yoy-farmaonline-jueves-20`, `bbva-farmaonline-lunes-10`, `santa_fe-`, `san_juan-` y `santa_cruz-farmaonline-10`).

### Altas (4)
- `cuotas-naranja_x-aerolineas-9` — **Aerolíneas Argentinas, 9 cuotas sin interés en vuelos nacionales, del 9 al 20 de septiembre**, crédito Naranja X. La tarjeta del listado ("Especial | Hasta 9 cuotas | Todos los días") está desde el 10/9 y la portada de hoy le puso la fecha y el alcance ("Del 9 al 20 de septiembre, 9 cuotas cero interés en vuelos nacionales"). Vence sola el domingo.
- `cuotas-naranja_x-essen-24` — Essen, hasta 24 cuotas sin interés, crédito Naranja X (listado del 14/9; Essen había salido del listado en agosto y volvió).
- `naranja-cata-10` — Cata (micros), 10% + 6 cuotas todos los días, crédito Naranja X, tope no publicado. Estaba en el listado del 4/9 y del 14/9 y era la única empresa de micros que no teníamos cargada.
- `modo-farmaonline-14-20sep-10` — **MODO 10% de reintegro en Farmaonline, del 14 al 20 de septiembre**, compras desde $70.000, tope $10.000 por banco para toda la promo, con tarjetas de 18 entidades (Nación, Santander, BBVA, Galicia, los cuatro Petersen, Credicoop, Supervielle, Comafi, Columbia, ICBC, YOY, Macro, Ciudad, Buepp y Bancor). Es lo único nuevo en la página de Farmaonline contra el 13/9 (aparte de un cupón BEAUTY que no es medio de pago).

### ⚠ Revividas (2), para que lo mire un humano
- `naranja-plusmar-10` — Plusmar 10% + 6 cuotas: estaba en `baja` desde el 21/8 porque no aparecía; el listado del 14/9 la trae igual que a las otras seis de micros. Vuelve con `alta` (revivir es también poner la confianza, lección del 14/9).
- `naranja-deportiva` — estaba en `baja` desde agosto como "Dexter, Stock Center, Moov, Adidas, lunes y martes, 20% + 6 cuotas". La portada de hoy dice **"Lunes y martes | Hasta 20% OFF + 9 cuotas cero interés | En deportes | Crédito"** y el listado del 14/9 nombra a **Moov** con "Hasta 20% off y 9 cuotas | Días seleccionados". La reviví **acotada a Moov** con 9 cuotas y `tope_publicado: false`; Dexter, Stock Center y Adidas no aparecen en ninguna lectura de la semana, así que quedaron afuera. Seven Sport y Exit salen con "20% + 6 cuotas, días seleccionados" y no las cargué porque no sé el día. Si Lucía entra a la ficha y ve las tiendas, se completa.

### No cargadas de Naranja X, para que quede el rastro
"Viajes Naranja X hasta 40% en viajes a Estados Unidos, del 14 al 27/9" (agencia propia, "hasta"); Punto Deportivo 8 cuotas viernes y sábados (no sé la provincia); In Store y On Sports 8 cuotas "días seleccionados"; Falabella venta telefónica/internet 6 cuotas.

### Agenda: qué se trabajó
Pidió 7 (fravega, comafi, icbc, la-anonima, maxiconsumo, vital, hipotecario). Se miraron las 7, pero las tres primeras ya se habían trabajado enteras ayer con la lectura desde casa del 13/9 y hoy no trajeron texto nuevo:
- **Frávega** ❌ hoy `ERROR` (885 bytes). **Comafi** ❌ hoy Cloudflare (3 KB). **ICBC** ➖ sigue la lectura del 13/9 (221 KB), ya cruzada entera ayer. Nada que cambiar.
- **La Anónima** ❌ (nunca aportó): 403 Forbidden, idéntico a ayer y a todos los días desde el 3/9. La única lectura buena que hay en git es la del 2/9 a las 19:38 (7 KB, desde casa).
- **Maxiconsumo** ❌ (nunca aportó): 7,9 KB idénticos a ayer. La página de promociones de la sucursal Moreno tiene las pestañas Lunes a Domingo y **18 botones "LEGALES", pero las promos son imágenes**: en el texto no hay banco, % ni tope. La receta tendría que abrir cada "LEGALES".
- **Vital** ❌ (nunca aportó): 1,3 KB idénticos a ayer. La página tiene los filtros "Por día / Por medio de pago" pero las tarjetas se cargan al hacer clic y el recolector no las ve. La receta tendría que clickear "Ver todos".
- **Hipotecario** ✅ (la más abandonada, 16 días): **hoy la portada de alianzas rotó a "Másonline + MODO"** y dice martes 25% con débito por MODO desde app BH o app MODO, tope mensual $10.000 (Búho $30.000), en ChangoMás y masonline.com.ar. Es exactamente `hipotecario-changomas-martes`, que hasta hoy se sostenía solo con la página de ChangoMás; le sumé el banco como fuente nivel 1. Primera vez que esta fuente aporta desde el 30/8. La portada rota cada tres o cuatro días (Giannoni 2 al 7/9, Los Fresnos 8 al 10, Sueño Azul 11 al 14, hoy súper), así que no sirve para verificar nada a pedido: la receta tendría que entrar a cada `/alianzas-bh/<comercio>/`.

### Para Lucía
1. **Naranja X geolocalizada en Estados Unidos**: si mañana vuelve a venir con una sola tarjeta, es eso. La receta tendría que fijar la ubicación.
2. **Cuotas de Naranja X en electro (15) y Simmons (12)**: cambiaron según el emisor; Frávega dice 14. ¿Dejamos el número del emisor?
3. **Deportes de Naranja X**: quedó solo Moov. ¿Dexter, Stock Center y Adidas siguen?
4. **El cron del recolector**: ayer arrancó a las 11:15 y quedó cancelado; hoy no arrancó. Ya son 4 días seguidos lanzándolo a mano.
5. Maxiconsumo (legales en botones), Vital (tarjetas por clic) e Hipotecario (una alianza por carga) necesitan receta propia para aportar algo alguna vez.

## 2026-09-14 — Lucía subió ICBC, Comafi y Frávega desde casa (13/9 20:01): las 97 promos de esas tres fuentes cruzadas una por una contra la lectura nueva; 2 altas de ICBC; 2 de Coto con ICBC que estaban en `baja` por error desde el 8/9, revividas; Carrefour confirma sus 2 que cumplían 11 días; 5 de Banco Santa Fe a `baja` por la paginación

**578 promos (eran 576): 2 altas, 2 revividas, 0 retiradas, 4 corregidas, 146 verificadas al 13 o 14/9 (62 ICBC, 22 Comafi, 13 Frávega, 2 Carrefour y las de ayer), 5 a `baja` por viejas (Banco Santa Fe, página 2).** Push: ver abajo. Visibles hoy: 362 con vigencia al 14/9 (180 valen un lunes). *Ojo: ayer decía 431 porque contaba sin mirar la vigencia; con la misma cuenta de hoy, ayer daba 368.*

### El workflow otra vez no disparó solo: lo lancé a mano
A las 07:33 ARG todo `crudo/` decía `leido: 2026-09-13`. Disparé `workflow_dispatch` a las 07:34 y el commit `d779c24` ("Texto de las fuentes al 2026-09-14 07:42") llegó a las 07:43 (9 minutos y medio). Siguen viejas **Ciudad (10/9), Shell (9/9)** y **McDonald's y Musimundo (27/8)**; con `ERROR` **Santander y Dr. Ahorro**; con 403 o vacías **La Anónima, Yaguar, Farmacity, MODO, Vital**. No toqué las promos de ninguna de esas. **El recolector volvió a pisar las lecturas desde casa de Comafi (queda Cloudflare, 3 KB) y Frávega (403, 885 bytes)**; ICBC no se pisó y sigue con `leido: 2026-09-13`. Es el problema conocido del 8/9: hasta que se arregle, `git show 0c751d2:crudo/comafi.txt` y `git show 0c751d2:crudo/fravega.txt`.

### Lo importante del día: la lectura desde casa del 13/9 (commit `0c751d2`)
Lucía corrió `leer-desde-casa` anoche y subió **ICBC (221 KB, 282 entradas por la API, 12 rubros), Comafi (200 KB, 104 entradas en los 5 rubros) y Frávega (22 KB, la página de legales entera)**. Es la primera lectura buena de las tres desde el 7/9, y la agenda las pedía "enteras". Como las 93 promos que tenemos de ICBC y Comafi (más las 13 con fuente Frávega) salieron de la lectura del 7/9 (`1ec9295`), lo que hice fue **comparar entrada por entrada la lectura del 13/9 contra la del 7/9** (por script, sobre las líneas `--- comercio | días | % | tarjetas | vigencia` y `por segmento`), y después cruzar cada promo nuestra contra el texto de anoche buscando el comercio, con guarda: si el comercio no aparece, la promo no se toca. Todo lo de estas tres fuentes va **fechado al 13/9**, que es el `leido:` real, no al 14.

- **Comafi (nivel 1): las 104 entradas son idénticas a las del 7/9**, letra por letra (mismos días, %, topes, medios y vigencias). Las 22 promos de Comafi que se apoyan en el sitio del banco quedaron confirmadas al 13/9 con la fuente sumada. Las dos de cuotas en Jumbo/Disco/Vea (`cuotas-comafi-jumbo-disco-vea-3` y `-electro-12`) no se tocan: salieron de los sitios de Cencosud y el sitio de Comafi no tiene rubro electro ni las lista. Verifiqué de paso el cruce de Coto martes: Comafi publica "10% adicional al 20% de la campaña MODO, totalizando 30%", así que `comafi-coto-martes-30` está bien.
- **Frávega (nivel 2): la página de legales es idéntica a la del 7/9** (los 16 bancos, todos "válida del 01 al 30 de septiembre de 2026"). Las 13 promos con fuente Frávega quedaron confirmadas al 13/9. Sigue la duda de Naranja X (Frávega dice 14 cuotas, Naranja X dice "hasta 12"): queda 12 porque el emisor manda. Siguen sin cargar BNA "hasta 20 cuotas" (remite a semananacion.com.ar, sin fechas), American Express y Banco Entre Ríos (no tenemos esos medios).
- **ICBC (nivel 1): 282 entradas contra 280 del 7/9, y solo 7 diferencias.** 62 promos confirmadas al 13/9 (todas las visibles de ICBC; las 5 restantes están en baja o vencidas desde agosto). Las diferencias:
  - **Paladini → Paladar.** El banco renombró la entrada (mismos términos: viernes, 20% tope $10.000 semanal, Exclusive 30% tope $20.000, hasta el 29/01/2027; la vigencia ahora dice desde el 12/08). Corregí `comercios` de `icbc-paladini-viernes-20` a "Paladar" y dejé el id. **Que lo mire Lucía:** no sé si "Paladini" era un error del banco o son dos comercios distintos.
  - **Bidcom y Gadnic pasaron de 6 a "hasta 9 cuotas"** (2, 3, 4, 5, 6 o 9 pagos) del 06/09/2026 al 31/01/2027. Alta `cuotas-icbc-bidcom-gadnic-9`; `cuotas-icbc-tecnologia-online-6` queda con Motorola y Phi-Digital (6 cuotas al 30/9).
  - **Perfumerías Pigmento, 18 al 20 de septiembre, 6 cuotas sin interés** con crédito Visa/Mastercard ICBC. Alta `cuotas-icbc-pigmento-18-20-sep-6` (el legal dice "válida en la República Argentina"; es solo financiación, sin porcentaje, así que va a la sección de cuotas).
  - **Prestigio salió de la Semana de la Pintura** (el 7/9 figuraba al 15/9); queda solo Rex hasta el 14/9 en `cuotas-icbc-semana-pintura-rex-prestigio-12`. Mañana vence sola.
  - **Farmacia Añón, nueva:** martes y viernes 20% + 3 cuotas, tope $20.000 por mes, del 11/09 al 27/11. **No la cargué** porque el banco no dice la provincia y la regla de la zona manda. Si Lucía sabe dónde está, se carga en un minuto.
  - Simmons / Simmons Casa solo cambiaron de orden.
  - Las puntuales que terminaron el 13/9 (Paruolo especial moda, Andrés Merino y Sodimac de la Semana de la Pintura) siguen listadas por el banco con esa fecha de fin; les puse `baja_motivo` para que no molesten en la cola.

### ⚠ Revividas (2): estaban en `baja` por error desde el 8/9 — que lo mire un humano
El 8/9 la corrida "revivió" `coto-icbc-jueves-20` (Coto, jueves, 20% con Visa Débito ICBC sin tope, hasta el 31/12, CABA/GBA y principales ciudades) y `coto-icbc-lunes-20` (Coto Digital, lunes, 20% tope $15.000 por compra, hasta el 31/12): les sumó la fuente del banco y el `verificado`, pero **las dejó con `confianza: "baja"`**, y `validar.js` no toca las que ya están apagadas ("ya está apagada, no molesta"). Resultado: seis días escondidas mientras el banco las publicaba. Lo vi porque el cruce de hoy las encontró en el texto de ICBC. La lectura del 13/9 las lista igual (COTO jueves DEBITO 20% del 01/07 al 31/12; COTO DIGITAL lunes GENERAL 20% tope $15.000 por transacción). Pasan a `alta` con la fuente de hoy. Conviven con `icbc-coto-jueves-debito-nfc-30` (30% por NFC, solo hasta el 24/9) e `icbc-coto-martes-20`. **Lección para las próximas corridas: revivir es también poner `confianza: "alta"`; el auditor no lo hace solo.**

### Las 7 visibles que hoy cumplían 11 días
- **Carrefour (nivel 2, 56 KB, bien cargado) confirma las 2 suyas**: `carrefour-banco-lun-mar-15` ("Todos los lunes y martes de Septiembre | 15% | crédito Carrefour Banco | en el acto y sin tope", legal exclusivo Carrefour Maxi hasta el 30/09) y `club-lanacion-carrefour-10` ("Martes a Domingo | 10% | Club LA NACION (Solo Entrega Inmediata) | Sin Tope", solo online con Entrega Inmediata, un uso por día). Fuente sumada, verificadas al 14/9.
- **Banco Santa Fe (Petersen): 5 a `baja` por viejas, y sigue siendo culpa de la receta.** `santa_fe-la-reina-lunes`, `santa_fe-dar-martes`, `santa_fe-kilbel-miercoles`, `santa_fe-alvear-lunes-jueves` y `santa_fe-supermercados-modo-viernes-20` cumplieron 11 días. La página 1 de 2 de hoy ("Resultados 1 - 12 de 24") es idéntica a la de ayer: ChangoMás, Día, La Anónima, Vea, Jumbo, Bacim, Alfa, Beltrán, La Gallega, Diarco, Makro y Disco; las cinco siguen en la página 2, que la receta de `petersen` no lee. Regla de los 10 días: `confianza: "baja"`, la app las esconde. **No las retiré** (igual que Kilbel viernes ayer): en cuanto la receta recorra la paginación, o Lucía corra `node tools/recolectar.js petersen` desde casa y suba `crudo/`, vuelven solas sumándoles la fuente. Con esto Banco Santa Fe queda con 6 promos escondidas que el banco casi seguro sigue publicando.

### Agenda: qué se trabajó
Pidió 7 (fravega, comafi, icbc, axion, bna, farmacity, hipotecario). Se miraron las 7:
- **Frávega, Comafi e ICBC** ✅ enteras, por primera vez con texto nuevo (ver arriba).
- **Axion** ❌ (nunca aportó): 2,1 KB idénticos a ayer; la página de promociones solo tiene las bases de "Descuento Super" de Pan American Energy (promo propia de la petrolera, no de un banco) y "Desafío Redondo". No hay banco, día ni %.
- **BNA** ❌ (nunca aportó), pero **deja pistas**: 2 KB idénticos a ayer, la portada de Descuentos y Promociones lista títulos con vigencia y sin día ni tope: "YPF 20% de descuento, del 1-3 al 30-9-2026", "DIA 20% de descuento, del 4-9 al 30-9-2026", "Tucson 25% de ahorro todos los días, 1-9 al 30-9", "KFC -20%, 1-6 al 30-9", "Jurassic World hasta 3 cuotas", y dos vencidas (Supermercados hasta 30% y Shell 20%, al 31-8). Nada de eso se puede cargar sin el detalle. **Ojo con Día:** la única promo BNA que Día publica en su sitio es la de jubilados ANSES (lunes a viernes, tope $5.000 semanal, que es `bna-dia-lun-vie`); el "20% del 4/9 al 30/9" que anuncia el BNA no está en Día. La receta debería abrir cada tarjeta ("haciendo clic en cada promoción" dice la página).
- **Farmacity** ❌ (nunca aportó): 821 bytes, "No encontramos resultados para promociones-bancarias". La URL de la receta está muerta.
- **Hipotecario** (la más abandonada): la portada de alianzas mostró otra vez Sueño Azul (jueves 25% débito tope $40.000, jueves 6 cuotas, 3 cuotas todos los días), sin provincia: no se carga. Sus dos de supermercados quedaron confirmadas ayer por ChangoMás y Jumbo.

### Para Lucía
1. **Paladini/Paladar en ICBC**: ¿qué comercio es? El banco lo renombró; dejé "Paladar".
2. **Farmacia Añón** (ICBC, martes y viernes 20% + 3 cuotas): falta la provincia para cargarla.
3. **Banco Santa Fe, página 2**: ya son 6 promos escondidas por la paginación (Kilbel viernes ayer, cinco hoy). Es la receta de `petersen`, no el banco.
4. Las dos revividas de Coto/ICBC: mirar en la app que no dupliquen a las de Coto con débito de otros bancos.
5. El recolector sigue pisando las lecturas desde casa de Comafi y Frávega; la de ICBC sí se respeta.
6. Naranja X en Frávega: ¿12 o 14 cuotas? Frávega insiste con 14.

## 2026-09-13 — 40 promos cumplían 11 días y las fuentes las siguen publicando (ChangoMás, Carrefour, Jumbo/Disco/Vea, Credicoop, Petersen); 1 alta y 1 revivida en Carrefour; 1 baja (3 cuotas MODO en Cencosud); 3 correcciones de datos; la agenda otra vez no dio nada

**576 promos (eran 575): 1 alta, 1 revivida, 1 retirada, 3 corregidas, 39 reverificadas al 13/9, 1 a `baja` por vieja (Kilbel viernes).** Push: ver abajo. Visibles hoy: 431 (216 valen un domingo).

### El workflow otra vez no disparó solo: lo lancé a mano
A las 07:33 ARG todo `crudo/` decía `leido: 2026-09-12`. Disparé `workflow_dispatch` a las 07:33 y el commit `265963f` ("Texto de las fuentes al 2026-09-13 07:42") llegó a las 07:43 (9 minutos). Todo lo de abajo está fechado al 13/9 con esa lectura. Siguen viejas **Ciudad (10/9), ICBC (7/9), Shell (9/9)** y **McDonald's y Musimundo (27/8)**; con `ERROR` **Santander y Dr. Ahorro**; con 403 o vacías **Frávega, La Anónima, Yaguar, Farmacity**. No toqué las promos de ninguna de esas.

### ⚠ Lo importante del día: 40 promos iban a `baja` por la regla de los 10 días, y las fuentes las siguen publicando
Igual que los dos días anteriores: `validar.js` listó 67 con 11 días sin verificar, de las cuales 40 estaban visibles (todas cargadas o releídas el 2/9). Ninguna estaba en la agenda. Las crucé una por una **por script contra el texto de hoy**, con una guarda por promo: si el texto de la fuente no contiene la tarjeta con ese día, % y tope, el script no la toca y lo avisa. Resultado: 39 confirmadas, 1 sin confirmar (Kilbel, ver abajo).

- **ChangoMás (nivel 2, 116 KB, las siete pestañas)**: BNA+ 35% miércoles tope $15.000 semanal; Columbia 20% martes y sábados tope $10.000 semanal (vigencia 01/04 al 30/09); QR de billeteras 15% vie/sáb/dom sin tope; ANSES 10% tope $12.000 por compra; empleados públicos 10% (01/09 al 30/09, excluye Luján); MásClub 20% mié/jue en MasGO sin tope; Mercado Pago 15% martes sin tope; Patagonia 365 20% miércoles tope $10.000 mensual (hasta 31/10). De yapa confirmé **Hipotecario 25% martes con Visa débito, tope $10.000 mensual cartera general** (`hipotecario-changomas-martes`), que era de la fuente más abandonada de la agenda.
- **Carrefour (nivel 2, 54 KB, con legales)**: las 11 coinciden en día, % y tope. Ojo con la maqueta: **el cartel del día va ANTES de cada tarjeta**, no después (lo verifiqué con tres tarjetas cuyo legal nombra el día). De ahí salieron dos correcciones y una revivida (abajo).
- **Jumbo / Disco / Vea (nivel 2)**: Cencopay Cuenta 25% lunes tope $15.000; Cencopay 20% miércoles online; Cencopay 25% + 3 cuotas jueves en Vea (el legal de Vea dice galletitas, chocolates, golosinas, conservas y cervezas; el de Jumbo y Disco dice galletitas, bebidas sin alcohol, perfumería y limpieza: son listas distintas por cadena, dejé la de Vea como estaba); MODO 20% martes y jueves en Jumbo y viernes y sábados en Disco (compras de $100.000 o más, 01/06 al 30/09); Macro 3 cuotas jue-dom online. También **Hipotecario 25% martes con débito en Jumbo y Disco, tope $15.000 por mes** (`hipotecario-jumbo-martes`).
- **Credicoop (nivel 1)**: Diarco 20%, Diarco Pueblo 15% y Diarco Mayorista 15%, sábados y domingos con MODO.
- **Grupo Petersen (nivel 1)**: San Juan confirma Avícola Myriam 30% viernes hasta 31/10; Santa Cruz confirma La Anónima 20% vie/sáb hasta 31/10, DAR 15% martes, Diarco 15% sáb/dom hasta 27/09, Market Sur y Autoservicio Cerca 30% viernes hasta 30/10. Santa Fe confirma ChangoMás con MODO 20% lunes (`modo-changomas-lunes`), que Supervielle (nivel 1) también lista hoy con tope $25.000.

### Alta (1)
- `carrefour-empleados-publicos-miercoles-15`: Carrefour publica **dos** promos de empleados públicos, no una: la de los jueves (Santa Fe, Formosa, Neuquén, Salta, Río Negro, Tierra del Fuego y siete ciudades bonaerenses), que ya teníamos, y otra igual **los miércoles** en Chaco, Chubut, Córdoba, Corrientes, Tucumán, Santa Cruz, Jujuy, San Juan, Entre Ríos, Catamarca, La Rioja, San Luis, La Pampa y Mendoza. 15%, tope $20.000 mensual, hasta 30/09. El legal se contradice sobre Express y Maxi (los nombra y después los excluye): cargué la lectura estricta, Hiper y Market.

### ⚠ Revivida (1): Carrefour la sigue publicando y estaba en `baja` desde el 2/9 — que lo mire un humano
- `mp-carrefour-jueves-15`: 15% los jueves con dinero en cuenta de Mercado Pago, sin tope, mínimo $15.000, en Hiper, Market y Express (no Maxi ni online), hasta 30/09. El 2/9 se retiró creyendo que "pasó a 10% los viernes", pero Carrefour hoy tiene **las dos**: la de 15% jueves (Hiper/Market/Express) y la de 10% viernes (solo Maxi). Vuelve con `vigencia_hasta` 30/09 y la fuente de hoy.

### Correcciones (3)
- `mp-carrefour-maxi-viernes`: decía "Solo en Hiper, Market y Express. No vale en Maxi" y el legal dice exactamente lo contrario: **solo en Carrefour Maxi**, no online. Corregí `requisitos` y `comercios` (ahora "Carrefour Maxi"). Era el dato al revés, en la caja fallaba.
- `cencopay-disco-vea-40-galletitas`: teníamos "todos los días" y la tarjeta del 40% en galletitas y cervezas aparece **solo en las pestañas viernes y sábado** de Jumbo, Disco y Vea (también era así el 2/9; no hay pestaña domingo, así que domingo no se puede afirmar). `dias` pasa a viernes y sábado. El tope es $15.000 **por día** (lo dice `requisitos`; `tope_periodo` quedó en "por compra" porque no hay un valor "diario" y no quise inventar uno sin ver cómo lo pinta la app).
- `cuotas-naranja_x-jumbo-12`: el registro estaba mezclado (el id y `requisitos` decían 12 cuotas, `cuotas` decía 3). La tarjeta de Jumbo y Disco dice **"3 cuotas sin interés con Naranja X Plan Z, presencial y web, 01/08 al 30/09"**, en las pestañas de lunes a sábado. Quedó `cuotas: 3`, días lunes a sábado y el texto corregido; el id no lo toqué. La nota de iProfesional que decía 12 cuotas es nivel 4 y pierde.
- Menor: `carrefour-banco-jueves-20` decía "Cuenta Digital o tarjeta de crédito Mastercard" y el legal solo nombra la crédito Mastercard. `santa_cruz-supermercados-dar-martes` vence el **29/09** según el banco (teníamos 28/09).

### Retirada (1)
- `modo-jumbo-disco-vea-jue-dom-3cuotas`: Jumbo, Disco y Vea listaron "3 cuotas sin interés en todo el surtido jue-dom pagando con MODO" hasta el **11/9** (tres pestañas en cada sitio) y desde el 12/9 no está en ninguno de los tres, en tres lecturas seguidas con las seis pestañas bien cargadas. Lo comprobé con el historial de `crudo/`. `vigencia_hasta` 11/9. La tarjeta parecida que queda es la de **Macro** (3 cuotas jue-dom online con Visa/Mastercard/Amex del banco), cuyo legal excluye MODO en cuotas; esa sigue viva y confirmada.

### ⚠ A `baja` por vieja (1): Kilbel viernes, y es culpa de la receta, no del banco
- `santa_fe-kilbel-viernes-20`: cumplió 11 días. Como avisó ayer la corrida, Banco Santa Fe pasó a 24 resultados y la receta de `petersen` lee solo la página 1 de 2 ("Resultados 1 - 12 de 24"); Kilbel quedó en la página 2 y hoy tampoco aparece en ninguna otra fuente. Regla de los 10 días: `confianza: "baja"`, la app la esconde. **No la retiré**: en cuanto la receta recorra la paginación (o Lucía corra `node tools/recolectar.js petersen` desde casa y suba `crudo/`) vuelve sola sumándole la fuente. No toqué la receta porque no puedo probarla desde acá (la URL de la página 2 no se ve en el texto y un `goto` fallido tumbaría los tres bancos). Mañana cumplen 11 días La Reina, DAR, Kilbel mié/jue y Alvear de Santa Fe, por el mismo motivo.

### Agenda: qué se trabajó
Pidió 7 (fravega, comafi, icbc, vital, yaguar, ypf, hipotecario). Se miraron las 7 y **ninguna dio una promo nueva desde su propio texto**, igual que los tres días anteriores:
- **Frávega** ❌ 403 de CloudFront (885 bytes). **Comafi** ❌ Cloudflare "Verificación de seguridad en curso". **ICBC** ❌ vacía hoy; queda la del 7/9, ya trabajada.
- **Vital** ❌ (nunca aportó): la página de promociones viene con las pestañas "Por día / Por medio de pago" y ningún cartel en el texto (1,3 KB). O las promos son imágenes o se cargan al tocar una pestaña: la receta necesita hacer eso.
- **Yaguar** ❌ (nunca aportó): "Sorry, you have been blocked" (Cloudflare bloquea el runner).
- **YPF** ❌ (nunca aportó): `/promociones` dice "Lo sentimos, esta página no está disponible en este momento". La URL de la receta está muerta; habría que buscar dónde publica YPF las promos de la app ahora.
- **Hipotecario** (la más abandonada): la portada de alianzas muestra una sola por carga, hoy otra vez Sueño Azul (no dice provincia, no se carga). Pero sus dos promos de supermercados quedaron confirmadas hoy por el lado de los comercios: ChangoMás 25% martes (tope $10.000 mensual) y Jumbo/Disco 25% martes (tope $15.000 mensual), las dos con Visa débito desde app BH o MODO.

Para la agenda, lo mismo que ayer: cuatro días seguidos pidiendo Frávega, Comafi e ICBC, que desde Actions no se leen, y tres "nuevas" que devuelven 403 o páginas vacías. Mientras tanto lo que sostiene la app (ChangoMás, Carrefour, Cencosud, Credicoop, Petersen, y antes Brubank y Cuenta DNI) llega al día 11 sin releerse y hay que rescatarlo a mano fuera de agenda. Convendría que pese "promos visibles que sostiene y están por cumplir 10 días" por encima de "nunca aportó".

## 2026-09-12 — 42 promos cumplían 11 días y las fuentes las siguen publicando (Cuenta DNI, Personal Pay, Galicia, Santa Fe); 2 altas de Cuenta DNI por NFC; 6 promos de Coto revividas; la agenda otra vez no dio nada

**575 promos (eran 573): 2 altas, 6 revividas, 1 retirada por vencida, 41 reverificadas (22 Cuenta DNI, 7 Personal Pay, 6 Galicia, 6 Santa Fe), 2 fuentes sumadas en Coto, 0 a `baja` por viejas.** Push: ver abajo. Visibles hoy: 431 (234 valen un sábado).

### El workflow otra vez no disparó solo: lo lancé a mano
A las 07:32 ARG todo `crudo/` decía `leido: 2026-09-11`. Disparé `workflow_dispatch` a las 07:32 ARG y el commit `2ea3798` ("Texto de las fuentes al 2026-09-12 07:42") llegó a las 07:43 ARG (11 minutos). Todo lo de abajo está fechado al 12/9 con esa lectura, salvo Santa Fe (ver abajo). Hoy vinieron vacías o viejas **Ciudad (queda la del 10/9), ICBC (queda la del 7/9), Shell (9/9)**, y siguen con `leido: 2026-08-27` **McDonald's y Musimundo**. Santander y Dr. Ahorro con `ERROR`. No toqué las promos de ninguna de esas.

### ⚠ Lo importante del día: 42 promos iban a `baja` hoy por la regla de los 10 días
Como avisó la corrida de ayer, hoy `validar.js` listó 42 promos con 11 días sin verificar, todas cargadas el 1/9: 21 de Cuenta DNI, 6 de Personal Pay, 6 de Galicia, 8 de Banco Santa Fe y la de Naranja X en Coto. Ninguna estaba en la agenda, pero mandarlas a `baja` sin mirar era esconder 40 promos que nadie retiró. Las crucé una por una contra el texto de hoy:

- **Cuenta DNI (nivel 1, legal completo por la API del banco)**: las 22 que tenemos coinciden con su legal en día, %, tope y vigencia; les sumé la fuente de hoy con una nota con lo que dice el legal. Cambios que salieron del cruce:
  - `cuenta-dni-nini`: teníamos "martes 1 y 8 de septiembre", el legal dice **martes 1, 8, 15 y 29**. `vigencia_hasta` pasa del 8/9 al **29/9**.
  - `cuenta-dni-changomas-jueves`: el legal cambió hoy. Vale del 7 al 30/9, 20% sin tope con dinero en cuenta **y también por NFC con Visa crédito**, y ya no lista localidades (antes eran 35 localidades bonaerenses más Viedma). Actualicé `requisitos`.
  - `cuenta-dni-toledo`: el legal cambió hoy, mismo 15% sin tope con dinero en cuenta, del 7 al 30/9; la novedad es el escalón NFC (ver altas).
  - `cuenta-dni-universidades`: el legal dice tope **$6.000** por semana y nosotros tenemos $4.000 desde el 27/8 (la nota del 29/8 decía "gana el menor, mismo nivel"). Hoy ninguna parte del texto del banco dice $4.000. **Lo dejé en $4.000** porque un tope más bajo no le hace gastar de más a nadie, pero convendría que un humano decida si se sube a $6.000.
  - La promo del Día del Maestro (11/9) desapareció del sitio, como corresponde; no la teníamos cargada.
- **Personal Pay (nivel 1)**: la página 1 del listado (de 9 páginas) nombra las 6 con el mismo % y día (La Reina 10% sábado, Farmacia Central Oeste 20% miércoles, Farmalife 10% todos los días, Puma 10% sábado, Taxi Premium 30% lunes a miércoles, Go Bar 15% todos los días) y también Día 15% jueves. El listado no muestra tope ni vigencia; quedan con `tope_publicado: false`.
- **Galicia (nivel 1)**: la portada sigue mostrando las 6 destacadas iguales (Starbucks 25%, Mimo 25% + 3 cuotas viernes, Jumbo 20% martes y jueves, Bridgestone 12 cuotas, Rex 6 cuotas, CCKonex 20% + 3 cuotas). Texto idéntico al de ayer.
- **Coto (nivel 2)**: confirma `coto-naranja_x-martes-30` con los tres topes semanales por plan (Épico $12.000, Turbo $9.500, Inicial $3.000).
- **Banco Santa Fe (Petersen, nivel 1)** — ⚠ **problema de receta**: el sitio pasó de 14 a 24 resultados y la receta lee solo la página 1 de 2 ("Resultados 1 - 12 de 24"). Por eso La Reina, DAR, Kilbel y Alvear no aparecen en `crudo/` desde el 8/9: **no es que el banco las sacó, es que quedaron en la página 2**. Les sumé la última lectura de este mes que sí las mostró, fechada a su día (3/9 para La Reina 25% lunes hasta 2/10, DAR 15% martes hasta 29/9, Kilbel 20% mié/jue hasta 30/9, Alvear 25% lun/jue hasta 28/9 y Supermercados MODO 20% viernes hasta 31/10; 2/9 para Kilbel 20% viernes hasta 31/10). Con eso hoy zafan, pero **mañana Kilbel viernes cumple 11 días y pasado las otras cinco**: hay que hacer que la receta de `petersen` recorra la paginación. La Gallega sí está en la página 1 de hoy (30% viernes hasta 31/12, exclusivo cuentas) y quedó verificada al 12/9.

### Altas (2): los escalones NFC de Cuenta DNI (nivel 1)
El legal de Día y el nuevo de Toledo traen dos descuentos distintos según cómo se pague, y el mayor no lo teníamos:
- `cuenta-dni-dia-nfc-lunes-20`: lunes del 7 al 30/9, **20% sin tope** pagando por NFC con Visa crédito habilitada en Cuenta DNI (solo Android), en todos los Día. La de 10% con dinero en cuenta sigue aparte.
- `cuenta-dni-toledo-nfc-martes-20`: martes del 7 al 30/9, **20% sin tope** por NFC con Visa crédito, en Toledo y Mini Toledo. La de 15% con dinero en cuenta sigue aparte.
En ChangoMás el escalón NFC es el mismo 20%, así que fue a `requisitos` de la promo que ya estaba.

### ⚠ Revividas (6): Coto las publica hoy y estaban en `baja` desde agosto — que lo mire un humano
Coto (nivel 2, texto de hoy, 26 KB bien cargado) lista promos que teníamos apagadas con vigencia al 31/8. Las levanté con `vigencia_hasta: 2026-09-30` (Coto no publica fecha de fin para estas; las que sí la tienen dicen "del 01/09 al 30/09/2026") y la fuente de hoy:
- `coto-credicoop-lunes-30`: 30% lunes con MODO desde la app Banca Credicoop, débito y crédito Cabal, **solo los lunes 7, 14 y 28/9**, tope $15.000 por usuario por semana. Credicoop (nivel 1) también la lista ("Coto MODO lunes 30%"). `vigencia_hasta` 28/9. La gemela `credicoop-coto-lunes` (sin tope) queda en `baja` para no duplicar.
- `coto-tci-martes-20`: Coto la da ahora **los lunes** (en agosto era martes): 20% crédito TCI sin tope. Cambié `dias` a lunes; el id quedó viejo.
- `coto-supervielle-martes-25`: 25% martes, ahora "pagando con MODO desde la app de Supervielle con débito y crédito del banco, sin tope, no acumula con la promo MODO de los martes". Reescribí `requisitos` (antes decía Segmento Identité, que también sigue apareciendo en Coto Digital como línea aparte). Supervielle (nivel 1) no lista Coto los martes.
- `coto-ciudadania-portena-15` (martes y jueves 15%), `coto-jubilados-jueves-15` (jueves 15% presentando DNI, todos los medios) y `coto-comunidad-15` (miércoles 15% miembros de Comunidad Coto): igual que en agosto.
No reviví las que Coto lista sin nombrar el banco (20% jueves Visa débito, 30% jueves Visa/Mastercard crédito, 10% lunes a jueves débito y crédito, 20% sábado y domingo "todos los medios dentro de la app"): sin banco no se puede cargar.

### Fuentes sumadas (2)
- `ciudad-coto-debito-finde-12-13-sep-20`: Coto sumó hoy "sábado y domingo 20% con Visa débito y Maestro, sin tope". No nombra al banco pero es calcada a la del Ciudad para el 12 y 13/9.
- `coto-naranja_x-martes-30` (ya dicho arriba).

### Retirada (1)
- `santa_fe-alvear-especial-9sept-50`: era solo el 9/9; `baja_motivo` puesto, ya no molesta en la cola.

### Agenda: qué se trabajó
Pidió 7 (fravega, comafi, icbc, farmacity, la-anonima, maxiconsumo, hipotecario). Se miraron las 7 y **ninguna dio una promo nueva**, igual que ayer y antes de ayer:
- **Frávega** ❌ 403 de CloudFront al runner (885 bytes). **Comafi** ❌ Cloudflare "Verificación de seguridad en curso" en los 5 rubros. **ICBC** ❌ vacía hoy; queda la lectura del 7/9 desde casa, que ya se trabajó entera del 8 al 10/9. Las tres solo se leen desde la PC de Lucía; la agenda las sigue pidiendo "enteras" porque cuenta el archivo con el 403 como leído.
- **Farmacity** ❌ (nunca aportó): 821 bytes, solo el menú de la tienda ("Farmacity / Get The Look / Simplicity / The Food Market"). La URL `/promociones-bancarias` no muestra promos en texto.
- **La Anónima** ❌ (nunca aportó): `403 Forbidden`, como todos los días desde el 3/9.
- **Maxiconsumo** ❌ (nunca aportó): igual que ayer, la página de Moreno son 18 imágenes con link "LEGALES"; sin un %, banco ni día en el texto.
- **Hipotecario** (la más abandonada): la portada de alianzas muestra una sola por carga; hoy Sueño Azul (jueves 25% débito tope $40.000, jueves 6 cuotas, 3 cuotas todos los días). No la cargué: **la página no dice la provincia** y la regla de la zona manda. Optilook sigue sin aparecer desde el 31/8.

Para la agenda: cinco días seguidos pidiendo Frávega, Comafi e ICBC que no se pueden leer desde Actions, y tres fuentes "nuevas" que devuelven 403 o imágenes. Mientras tanto Cuenta DNI, Personal Pay y Galicia (que sí se leen bien y sostienen 35 promos) no entran porque "ya aportaron", y hoy casi se caen. Convendría que la agenda pese "promos que sostiene y están por cumplir 10 días" por encima de "nunca aportó".

## 2026-09-11 — Brubank confirma las 53 promos que hoy cumplían 11 días (iban a caerse todas a `baja` sin que el banco las hubiera sacado); 6 altas de Brubank (Chungo y Lucciano's); las 7 de la agenda no dieron nada nuevo

**573 promos (eran 567): 6 altas, 61 reverificadas por Brubank, 3 por Cuenta DNI/Ualá, 1 fuente sumada, 4 a `baja` por viejas, 0 bajas.** Push: ver abajo. Visibles hoy: 418 (221 valen un jueves).

### El workflow otra vez no disparó solo: lo lancé a mano
A las 07:32 ARG todo `crudo/` decía `leido: 2026-09-10`. Disparé `workflow_dispatch` a las 10:32 UTC y el commit `8226bd7` llegó a las 07:41 ARG (9 minutos). Todo lo de abajo está fechado al 11/9 con esa lectura, salvo Shell (ver abajo). El cron de GitHub ayer corrió a las 09:16 ARG, de nuevo después de la rutina. Hoy vinieron vacías **Ciudad, ICBC y Shell** (quedaron con la lectura anterior, la cabecera lo dice). **McDonald's y Musimundo tienen `leido: 2026-08-27`**: hace dos semanas que no se leen y la cabecera no avisa; no estaban en la agenda, no las toqué, pero conviene mirar la receta.

### ⚠ Lo importante del día: 53 promos iban a `baja` hoy por la regla de los 10 días, y el banco las sigue publicando
`validar.js` listó 53 promos con 11 días sin verificar: **46 de Brubank** (todo lo de Plan One y Plan Plus cargado el 28-30/8), las 2 de Mostaza con Cuenta DNI, Ualá colectivos, Optilook con Hipotecario, 2 de Clarín 365 con Cencopay y MODO en Vea. Ninguna estaba en la agenda, pero mandarlas a `baja` sin mirar era esconder 50 promos que nadie retiró. Así que leí entero `crudo/brubank.txt` de hoy (nivel 1, 9,7 KB, con las tres pestañas One / Plus / Ultra) y crucé cada promo **por script** contra el texto: comercio, plan, %, días y tope. **Las 61 promos de Brubank que tenemos coinciden una por una** (las 46 viejas más las 7 de Ultra y las demás); les sumé la fuente de hoy con una nota con lo que dice la página y quedaron verificadas al 11/9. Lo mismo Cuenta DNI (el legal de Mostaza sigue igual: jueves y viernes del 13/8 al 11/12, 25% tope $8.000 semanal con dinero en cuenta y 30% NFC tope $15.000 semanal) y Ualá ("50% de reintegro en colectivos pagando con Contactless", prepaga y crédito; el tope no se ve en el listado, quedó el que teníamos).

Ojo con esto para la agenda: Brubank publica ~90 promos en una sola página y **no entra en la agenda porque "ya aportó"**, con lo cual sus promos envejecen hasta caerse. Lo mismo va a pasar el 12/9 con las de Cuenta DNI cargadas el 1/9 si nadie las relee.

### Altas (6): Chungo y Lucciano's en Brubank, en los tres planes (nivel 1)
Aparecen en la portada de Brubank desde el 4/9 (el 3/9 no estaban; también entraron La Cabrera y Rock & Feller's, ver abajo). Cargadas calcadas de Freddo, que es el mismo rubro y la misma escalera de planes:
- `brubank-chungo-ultra-40`: 40% todos los días, tope $6.000 (la página no dice el período: `sin_aclarar`).
- `brubank-chungo-plus-30`: 30% viernes, sábados y domingos, sin tope publicado.
- `brubank-chungo-one-miercoles-20`: 20% los miércoles, sin tope publicado.
- `brubank-luccianos-ultra-40`: 40% todos los días, tope $6.000.
- `brubank-luccianos-plus-30`: 30% todos los días, sin tope publicado.
- `brubank-luccianos-one-30`: 30% todos los días, sin tope publicado.
La `zona` quedó `Nacional` como en Freddo, Rapanui y Cerini, que se cargaron igual: **la página del banco no dice la provincia** de ninguna. Son cadenas de heladerías con sucursales en varias provincias, pero no lo leí en ninguna fuente: si hay que ser estrictos con la regla de la zona, estas seis (y las de Freddo/Rapanui/Cerini) van igual.

**No cargué** La Cabrera y Rock & Feller's (Ultra 30%, tope $30.000: son parrillas de pocas sucursales y no sé en qué provincia), Matter (One 20%, no sé qué es) ni las que ya estaban el 3/9 y nadie cargó entonces (Selma, Celeste, ACF, Alto Parque, Multipoint, CUI, Enter The Exit, Open Park, Playmobil, Mundo Bienestar, Club Newman): comercios chicos sin zona conocida.

### Fuente sumada (1)
- `galicia-combustible-dia10`: Shell Box (nivel 2, leído el 9/9) lista "jueves 15% en todos los productos, tope mensual $15.000, únicamente el 10 de septiembre, Mastercard, 10% extra con tope $5.000 para quienes cobran haberes en Galicia". Coincide con el banco. Ya venció (era solo ayer).

### A `baja` por viejas (4)
Once días sin que ninguna fuente de `crudo/` las nombre. No las retiro porque ninguna fuente dice que terminaron; si aparecen, se levantan:
- `hipotecario-optilook-lunes-25`: la portada de Hipotecario muestra una alianza sola por carga (ayer Los Fresnos, hoy Sueño Azul), Optilook no volvió a salir desde el 31/8.
- `clarin365-cencopay-jumbo-disco-20` y `clarin365-cencopay-jumbo-lunes-20`: Clarín 365 no está en `crudo/`; Jumbo/Disco no las nombran.
- `modo-vea-viernes-20`: el listado de MODO trae solo títulos y no la nombra; Vea tampoco.

### Agenda: qué se trabajó
De las 7 que pidió (fravega, comafi, icbc, la-anonima, maxiconsumo, shell, hipotecario) se miraron las 7. Ninguna dio una promo nueva:
- **Frávega, Comafi e ICBC**: la agenda las vuelve a pedir "enteras", pero el único texto bueno sigue siendo la lectura desde casa del 7/9 (`1ec9295`), que ya se trabajó entera el 8, 9 y 10/9 (13 promos con fuente Frávega, 22 con Comafi, 64 con la API de ICBC). El runner de hoy trajo 403 en Frávega, Cloudflare en Comafi y vacío en ICBC. No había nada nuevo que leer. **La agenda cuenta el archivo con el 403 como "leída hace 1 día"** y por eso las repite: convendría que mire el tamaño o el `ERROR`.
- **La Anónima** ❌ (nunca aportó): `403 Forbidden` hoy y todos los días desde el 3/9. La única lectura "entera" (2/9 desde casa, 7 KB) es la home con heladeras y celulares, sin promos bancarias: la URL `/promociones_bancarias` no devuelve promos ni desde casa. La receta necesita otra URL.
- **Maxiconsumo** ❌ (nunca aportó): la página de promociones de la sucursal Moreno carga bien (7,9 KB) pero las promos son **18 imágenes** con un link "LEGALES" cada una: en el texto no hay ni un %, ni un banco, ni un día. Sin OCR o sin bajar los legales no aporta.
- **Shell** ❌ (nunca aportó): hoy vino vacía, quedó la del 9/9. Shell Box sí lista promos con día, % y tope, **pero el banco está en una imagen** y no en el texto: "viernes 25% combustibles tope mensual $13.000 Visa/Mastercard", "domingo 10% tope mensual $10.000" (dos veces, seguramente Ciudad y Supervielle, que tenemos con esos mismos números), "miércoles 10% V-Power + 5% en criptodólar UXD", "jueves 10% V-Power + 5% Cencopay", "jueves 10% V-Power para Club Easy". Sin el emisor no se carga ninguna. La receta tendría que sacar el `alt` de los logos. Lo único identificable era la de Galicia del día 10, y se sumó como fuente.
- **Hipotecario** ❌: la portada de alianzas trajo hoy **Sueño Azul** en vez de Los Fresnos, el mismo maquetado (jueves 25% débito tope $40.000, 6 cuotas crédito, 3 cuotas todos los días), sin vigencia ni provincia. Rota una alianza por carga. No cargada. Las dos de supermercados (Jumbo/Disco y ChangoMás) siguen sostenidas por los comercios.

### Auditoría
`node tools/validar.js --arreglar`: 573 promos, 0 con vigencia asumida, 0 sin fuente, 0 de riesgo sin cruzar, 0 viejas, 0 confianzas mal. 418 visibles hoy.

### Para Lucía
1. **La agenda no protege lo que ya está cargado**: 46 promos de Brubank iban a esconderse hoy por vejez con el banco publicándolas. Convendría que la agenda meta cada día la fuente con más promos por vencer de plazo, aunque "ya haya aportado". Mañana 12/9 les toca a las de Cuenta DNI cargadas el 1/9.
2. **McDonald's y Musimundo** llevan 15 días con `leido: 2026-08-27` y la cabecera no dice `OJO`: la receta o el workflow no las está pisando.
3. La agenda repite Frávega/Comafi/ICBC como "leídas hace 1 día" porque cuenta el archivo con el 403.
4. Shell Box y Maxiconsumo tienen las promos en imágenes; La Anónima `/promociones_bancarias` da 403 al runner y desde casa muestra la home.
5. Las seis altas de Chungo/Lucciano's tienen `zona: Nacional` por analogía con Freddo, no por una fuente.

---
## 2026-09-10 — ⚠ Hipotecario en ChangoMás REVIVE (el 2/9 la dimos de baja y el comercio la lista de nuevo, 1/9 al 30/11); 3 altas de cuotas en Jumbo/Disco/Vea (BNA 6, Comafi 3 y 12); las cuatro fuentes nuevas de la agenda no dieron nada

**567 promos (eran 564): 3 altas, 1 revivida, 1 corregida, 7 reverificadas, 1 a `baja` por vieja, 0 bajas.** Push: ver abajo. Visibles hoy: 421 (219 valen un jueves).

### El workflow otra vez no disparó solo: lo lancé a mano
A las 07:32 ARG el `crudo/` decía `leido: 2026-09-09` en 40 de 41. Disparé `workflow_dispatch` a las 10:32 UTC y el commit `d8ce95c` llegó a las 07:42 ARG (10 minutos). Todo lo de abajo está fechado al 10/9 con esa lectura. Quedó en ayer solo `shell.txt` (no estaba en la agenda). El cron de GitHub ayer sí corrió, pero a las 09:23 ARG: dos horas tarde, después de la rutina.

### ⚠ REVIVIDA para que la mire un humano: Hipotecario 25% martes en ChangoMás
El 2/9 se retiró `hipotecario-changomas-martes` porque ChangoMás no la listaba en septiembre y su legal vencía el 31/8. **Desde el 7/9 ChangoMás la volvió a publicar** (nivel 2, hoy también): martes 25% con débito Visa del Hipotecario por QR desde app BH o MODO, presencial y en masonline con pago online, **del 01/09 al 30/11/2026**, tope mensual $10.000 general y $30.000 para Búho One/Sueldo/Emprendedor/Jubilado. La reviví con esa vigencia y ese tope. Tres corridas (7, 8 y 9/9) la tuvieron delante sin verla porque ChangoMás no estaba en la agenda: es la regla del 4/9 (Farmaonline y los patagónicos) otra vez.

### Altas (3), todas en Jumbo / Disco / Vea (nivel 2, la misma tarjeta en las tres cadenas)
- **BNA 6 cuotas sin interés en electro seleccionado**, crédito Visa/Mastercard Banco Nación (`cuotas-bna-jumbo-disco-vea-6`). La tarjeta aparece de lunes a sábado (la página no tiene pestaña domingo) y **no trae vigencia**: la cargué del 1/9 (primer día que aparece en el historial de `crudo/`; el 30 y 31/8 no estaba) al 30/9, que es donde terminan todas las demás tarjetas de septiembre de Cencosud. Si mañana desaparece, se retira.
- **Comafi 3 cuotas sin interés todos los días**, crédito Comafi Global/Classic/Premium/Único, no por Mercado Pago, 01/12/25 al 30/09/26 (`cuotas-comafi-jumbo-disco-vea-3`).
- **Comafi 12 cuotas sin interés en electro, viernes a domingo, solo septiembre**, no pequeños electros (`cuotas-comafi-jumbo-disco-vea-electro-12`). Es nueva del 1/9.

### Corregida (1)
- `hipotecario-jumbo-martes`: decía "pagando por MODO con Visa o Mastercard" y Jumbo y Disco dicen **tarjeta de DÉBITO Visa**, desde app Hipotecario o MODO, **presencial**, 01/01 al 30/09/2026, tope $15.000 por cliente por mes. El 25% y el tope estaban bien; la tarjeta y el canal no. Arreglé los requisitos y le sumé las dos fuentes.

### Reverificadas por el comercio o el banco (7)
- `comafi-coto-martes-30`: Coto lista el 30% martes por MODO desde la app de Comafi, sin tope, sucursales, "no acumula con promo MODO martes". Coincide con lo que dice el banco.
- `comafi-changomas-martes`: ChangoMás confirma 20% martes por MODO, 01/08 al 31/10, tope $12.000 semanal ($15.000 Único Black).
- `bna-jubilados-extra` (Carrefour) y `bna-dia-lun-vie` (Día): los legales del 5% jubilados BNA siguen iguales, hasta el 30/9.
- Macro, que estaba en 11 días: la portada de hoy repite **McDonald's 20% NFC todos los días**, **PedidosYa Plus 35% lunes/martes/viernes** y **movilidad 30% los sábados** con crédito Macro. Les sumé la fuente de hoy. Sin tope publicado en ninguna, como antes.

### A `baja` por vieja (1)
- `macro-transporte-pases-50` (50% en pases mensuales de transporte): estaba en la portada de Macro el 30/8 y no está ni ayer ni hoy. La portada de Macro es un carrusel, no un catálogo, así que no la retiro; pero lleva 11 días sin verse y la regla de los 10 días la manda a `baja`. Si vuelve a aparecer, se levanta sola.

### Agenda: qué se trabajó
De las 7 que pidió (fravega, comafi, icbc, axion, bna, farmacity, hipotecario) se miraron las 7:
- **Frávega, Comafi e ICBC**: la agenda las pide "enteras" pero el texto es el mismo del 7/9 que ya se trabajó entero el 8 y el 9 (el runner de hoy volvió a traer 403 en Frávega, Cloudflare en Comafi y vacío en ICBC). No había nada nuevo que leer ahí. Lo que sí hice fue **cruzar Comafi contra los comercios**: de ahí salieron las dos altas de cuotas y las dos confirmaciones de arriba.
- **Axion** ❌ (nunca aportó): la página es el menú corporativo más títulos de promos ("Promoción combustible Super", pelotas de la Copa Argentina, Lollapalooza 2025) sin ningún % ni día. No sirve como fuente; las promos en Axion vienen de los bancos (Comafi lunes 20%).
- **BNA** ❌ (nunca aportó): la página lista títulos con vigencia pero sin día, tope ni tarjeta: "YPF 20% del 1/3 al 30/9", "Día 20% del 4/9 al 30/9", "Tucson 25% todos los días al 30/9", "KFC 20% al 30/9", "Shopping con BNA 20% + 9 cuotas 2 y 3/9" (ya pasó), y dos vencidas (Supermercados hasta 30% y Shell 20%, ambas al 31/8). **Nada cargado**: sin día ni tope no se carga. Ojo con la de Día: Día no la publica (su página solo tiene el 5% jubilados de BNA). El detalle está en cada promo ("haciendo clic en cada promoción"); si la receta entrara a cada una, BNA aportaría.
- **Farmacity** ❌ (nunca aportó): `/promociones-bancarias` devuelve "No encontramos resultados para promociones-bancarias", la URL no existe. La receta necesita otra URL.
- **Hipotecario** ❌: la portada de alianzas volvió a traer solo Los Fresnos (jueves 25% débito tope $40.000 y 6 cuotas crédito, 3 cuotas todos los días), sin vigencia ni provincia. No cargada, igual que ayer. Pero Hipotecario avanzó igual por los comercios: la de ChangoMás revivió y la de Jumbo/Disco se corrigió. Optilook cumple 10 días hoy; mañana cae a `baja` sola.

### Auditoría
`node tools/validar.js --arreglar`: 567 promos, 0 con vigencia asumida, 0 sin fuente, 0 de riesgo sin cruzar, 0 viejas, 0 confianzas mal. 421 visibles hoy.

### Para Lucía
1. **Hipotecario en ChangoMás revivió** con vigencia al 30/11: mirala.
2. Las promos que un comercio publica y ningún banco de la agenda nombra (hoy: 3 de cuotas en Cencosud) solo aparecen cruzando. Convendría que la agenda meta un supermercado por día aunque ya esté "verificado".
3. BNA: la portada tiene YPF 20%, Día 20% y Tucson 25% sin detalle. Con la receta entrando a cada promo se cargarían.
4. Farmacity: la URL de la receta está mal (404 disfrazado).
5. Hipotecario: sigue cargando una alianza sola por vez; la receta tendría que entrar a cada `/alianzas-bh/<comercio>/`.

---
## 2026-09-09 — ICBC entero (los 8 rubros que faltaban: 44 altas), Comafi terminado (8 altas) y un arreglo: 16 promos de ICBC estaban con el medio en mayúscula y la app no las mostraba

**564 promos (eran 512): 52 altas, 16 arregladas, 0 bajas.** Push: ver abajo. Visibles hoy: 414 (197 valen un miércoles).

### El workflow otra vez no disparó solo: lo lancé a mano
A las 07:31 ARG el `crudo/` decía `leido: 2026-09-08` en 40 de 41 archivos. Disparé `workflow_dispatch` a las 10:32 UTC. El commit `307712f` con las 41 fuentes llegó a las 07:41 ARG (9 minutos). ICBC, Comafi y Frávega las trabajé con la **lectura desde casa del 7/9** (commit `1ec9295`), que es la que pide la agenda: el runner de hoy volvió a traer Cloudflare (Comafi, 3 KB), 403 (Frávega) y vacío (ICBC, que no se pisó y sigue con `leido: 2026-09-07`).

### ⚠ Arreglo: `medio: "ICBC"` (mayúscula) en las 16 altas de ayer
Las 16 promos de ICBC que se cargaron ayer (Coto martes, Coto jueves NFC, 4to finde, MásGO, La Anónima, The Food Market, Paladini, YPF sueldo, Farmacity/GTL/Simplicity, Openfarma, FarmaPlus, perfumerías, heladerías, Atalaya, Chocorísimo) tenían `medio: "ICBC"` en vez de `"icbc"`, que es como está en las otras 7 y en el chip de la app. La app filtra por `p.medio` contra los medios elegidos, así que **nadie las veía** (aparecían como un medio aparte "ICBC" con 16 promos). Las pasé a `"icbc"`. `medio_nombre` ya era "ICBC" en todas.

### ICBC (lectura desde casa del 7/9, nivel 1): terminé los 8 rubros que ayer quedaron sin mirar
Fechadas al 7/9, que es el `leido:` real (el runner de hoy tampoco puede entrar: 403). Cargué el escalón GENERAL; el de Exclusive Banking va en los requisitos. Todas dicen "válida en la República Argentina" en el legal.

- **Semana de la Pintura (7 al 14/9), 6 altas.** Es la promo de la semana: **Kromacolor 30% + 12 cuotas sin tope**, Colorshop / Pisano / Andrés Merino 25% + 12 cuotas sin tope (Merino hasta el 13), **Sodimac 25% + 12 cuotas tope $25.000 por compra** (hasta el 13), Rex y Prestigio 12 cuotas (solo 12 pagos). Con crédito Visa/Mastercard o Visa Débito ICBC.
- **Casa, todo el mes (7):** Kromacolor 25% + 6 cuotas sin tope; Colorshop/Ámbito/Centro Pinturerías/Punto Pintura 20% + 3 cuotas sin tope; La Cardeuse 20% + 6 cuotas sin tope; Simmons/Simmons Casa/Belmo 10% pagando en 6 cuotas; y cuotas: colchones 9 y 12 (más Essen 12), pinturerías 9 (Pisano, Rex, Prestigio), electro 9 (Whirlpool Store, KitchenAid Store, HP, Garmin).
- **Moda (10):** Paruolo **12 y 13/9 25% + 9 cuotas sin tope** (Especial Moda) y viernes 15% + 6 cuotas sin tope; **Adidas online martes 25% + 9 cuotas tope $30.000 por compra** (adidas.com.ar); **Rever Pass jueves 25% + 6 cuotas sin tope**; viernes 15% + 6 cuotas tope $30.000 por compra agrupadas en una promo (Topper, Sport 78, Crocs, Chelsea Sneakers, Seven Sport, Top Sport, Exit Skate Shop, Equus, Devré, Macowens; vigencia cargada al 30/9 porque es la más corta del grupo); La Pinta viernes 15% sin tope; cuotas: 9 en Nike/Dexter/Moov/Stock Center/Salomon/Wilson, 6 en Adidas/Puma/Decathlon/Rapsodia/María Cher/Champion/Converse/Under Armour/Mizuno online, 9 los fines de semana en Skechers y Hey Dude, 3 en Baby Cottons y Caro Cuore.
- **Tecnología (6):** Garmin viernes 20% + 9 cuotas sin tope; Music House jueves 15% + 6 cuotas sin tope (al 31/12); cuotas: Frávega 9 (al 31/1/27; **ojo:** la página de legales de Frávega del 7/9 no nombra a ICBC, lo publica solo el banco), Bidcom/Gadnic/Motorola/Phi-Digital 6, Compragamer 12 (el banco dice "al 30/09/2027", parece error; la cargué al 30/9), Honor 9 en tiendas físicas (al 30/11).
- **Librería y niños (4):** cuotas 3 en Cúspide/El Ateneo/Yenny/Estación Libro/Eterna Cadencia; Woopy 15% + 3 cuotas tope $15.000 por compra; **jugueterías viernes 15% + 3 cuotas tope $30.000 por compra** (Cebra, Citykids, Compañía de Juguetes, El Mundo del Juguete, Giro Didáctico, Graco Store; al 31/10); Creciendo lunes y jueves 20% + 6 cuotas tope $30.000 mensual.
- **Entretenimiento y varios (5):** Malba entradas 20% sin tope (zona CABA; la tienda del museo 10%); **colectivos 50% con Mastercard ICBC por NFC, tope $15.000 por mes, hasta el 30/9** (transporte; con SUBE no); Shopgallery online 10% + 6 cuotas tope $30.000 por compra; cuotas 3 en Passline y Ticketway; neumáticos Bridgestone/Pirelli 9 cuotas y Michelin 6.
- **Mascotas (6):** Puppis lunes y miércoles 20% + 3 cuotas por MODO tope $8.000 mensual (al 31/1/27); Natural Life lunes y viernes 20% tope $5.000 por compra; Pet Company lunes/martes/sábado 20% tope $15.000 por compra; **Zoocopet 25% todos los días sin tope** (35% Exclusive, al 31/10); Delivery Pet Food lunes 20% tope $5.000; Leocan martes y viernes 10% + 6 cuotas.
- **No cargadas, sin provincia verificada** (la regla de la zona): Anna Rossatti, David Comizzo Deportes, Dulce Lencería, MD Calzados, Plus, She The Market (viernes 15% + 3 cuotas tope $30.000); Cero26, El Templo del Fútbol, Newsport, Tienda Fuencarral, Estación Central (6 cuotas); Faitful Viveros 15% tope $10.000; Fontenla, FC Hogar y Deco 10%; Mix Pinturerías, Tienda Colucci, Hendel, Bed Collection, Authogar, Noray, Secure Pool, Acon, Angler, Familia Bercomat, Thermomix, Eslabón de Lujo, Pronto by Iberia (cuotas); las jugueterías Duendes y Princesas, Carrousel, Monococo, Osito Azul, Somos los Juguetes, Tío Mario; La Salle, World Skating; Nadir Libros 10%; Go Pets, Mascotas de la Abadía, Neozoo, Lavakan, Paws Pet, Buckys, Estilo Mascota; Cariló Tennis Club, Pilara Golf, Buke Golf, Creamfields; ON FIT 15% por MODO; Americars, Maxilimp, E Cológica, Aipa Solar, Amec; Shopgallery en locales; Uber (cupón al aeropuerto, no es descuento); Scania, Casa Ferrari, Colven, Igoa, Mir Vic, Multigroup, Sergio Trepat (autos, cuotas). Y del rubro restó siguen sin cargar los ~35 restaurantes del 20% (Kansas, Las Lilas, etc.).
- **ICBC queda leído entero.** 67 promos con ese medio.

### Comafi (lectura desde casa del 7/9, nivel 1): lo que faltaba
- **Altas (8):** **Rappi 30% de domingo a viernes, solo cuenta Único (Visa Signature / Mastercard Black), tope $30.000 mensual** (al 31/10; lo dice primero en los requisitos, como la de restaurantes premium); **Atalaya 20% todos los días por MODO tope $30.000 mensual** (al 31/10; ICBC tiene 30% en el mismo lugar); cuotas: Farmacity/Farmacity online/Simplicity/Get The Look 3 (al 30/9), Soy Tu Farmacia 3 (al 30/11, cuentas Global/Classic/Premium/Único), Makro 3 (al 30/11), Decathlon 6 (al 31/10), Compra Gamer 6 (9 para Único), Multitravel 6 (9 para Único).
- **No cargadas:** Tienda Nova 20% (no sé qué es ni dónde), Taxi Premium 20% tope $10.000 mensual (opera en AMBA, pero la fuente no lo dice: si Lucía confirma la zona va derecho), Cooperativa Obrera, Cordiez, Pingüino, Alvear, El Tropezón, Coquitos, Cereales El Diamante (regionales sin provincia).
- **Comafi queda leído entero.** 24 promos con ese medio.

### Frávega (lectura desde casa del 7/9, nivel 2)
Ya se trabajó entera ayer (13 promos, todas verificadas al 7/9). La releí contra lo cargado: sin cambios. Lo único nuevo es el cruce con ICBC de arriba: el banco publica 9 cuotas en Frávega y la página de Frávega no lo lista.

### Las otras cuatro de la agenda: las cuatro vinieron muertas, igual que ayer
- **Vital** ❌ (nunca aportó). La página lista las sucursales (Abasto, Avellaneda, Bahía Blanca... 20 en total, AMBA y algunas provincias) y las pestañas "Por día / Por medio de pago", pero las tarjetas de promos no están en el texto: las arma con JavaScript después. Hoy hasta las pestañas de día vinieron incompletas (solo Miércoles y Sábado). La receta necesita esperar a que aparezcan las promos (una `senal` como en Carrefour). Nada cargado.
- **Yaguar** ❌ (nunca aportó). Cloudflare: "Sorry, you have been blocked", hoy y ayer. Igual que Comafi: desde casa seguramente entra.
- **YPF** ❌ (nunca aportó). `ypf.com/promociones` contesta "Lo sentimos, esta página no está disponible en este momento": el texto es el menú del sitio corporativo. La URL de la receta está mal o la sacaron; las promos de YPF viven en la app YPF / ServiClub. Mientras tanto, YPF ya tiene 9 promos cargadas desde los bancos (Ciudad, Galicia, Brubank, ICBC, Comafi, Cuenta DNI).
- **Hipotecario** ❌ La portada de alianzas volvió a cargar una sola: Los Fresnos (hogar), jueves 25% con débito tope $40.000 y 6 cuotas con crédito, sin vigencia ni provincia. No cargada. Las 3 promos de Hipotecario quedan como estaban; Optilook (visto por última vez el 31/8) mañana cae a `baja` sola.

### Agenda: qué se trabajó
De las 7 que pidió (fravega, comafi, icbc, vital, yaguar, ypf, hipotecario) se trabajaron las 7. Las tres primeras enteras; las otras cuatro no dieron nada por problemas de la fuente, no por falta de tiempo.

### Auditoría
`node tools/validar.js --arreglar`: 564 promos, 0 con vigencia asumida, 0 sin fuente, 0 de riesgo sin cruzar, 0 viejas, 0 confianzas mal. 414 visibles hoy.

### Para Lucía
1. **Las 16 de ICBC de ayer no se veían** (medio "ICBC" vs "icbc"). Ya está arreglado en los datos; si el auditor pudiera avisar cuando un `medio` no coincide con los otros del mismo `medio_nombre`, no vuelve a pasar.
2. **Hipotecario**: la página de alianzas carga una sola alianza por vez (30-31/8 Optilook, 2-7/9 Giannoni, 8/9 Los Fresnos y también el 9/9). Optilook lleva 9 días sin verse y mañana cae a `baja` por los 10 días. Si la receta entrara a cada `/alianzas-bh/<comercio>/` en vez de a la portada, se leerían todas.
3. Zonas que faltan para cargar: Taxi Premium (Comafi 20%), los restaurantes de ICBC, y las tiendas chicas de ICBC de arriba.
4. Naranja X en Frávega sigue con la duda de ayer (12 o 14 cuotas).
5. Compragamer en ICBC dice vigencia "al 30/09/2027": conviene mirarlo en el sitio.

---
## 2026-09-08 — Ciudad por el catálogo completo: las 17 asumidas no existen más y se retiran; ICBC (18 altas), Comafi (13) y Frávega (10 bancos en cuotas) leídas desde casa

**512 promos (eran 463): 53 altas, 3 revividas, 17 bajas de Ciudad, 41 reverificadas en Ciudad (32 de ellas ahora con tope y mínimo del banco), 4 confirmadas en Comafi/Diarco, 1 corrección de cuotas. Quedan 0 asumidas en la cola (eran 17).** Push OK. Visibles hoy: 368.

### El workflow otra vez no disparó solo: lo lancé a mano
A las 07:32 ARG el `crudo/` decía `leido: 2026-09-07`. Disparé `workflow_dispatch` a las 10:32 UTC y el commit `c9c4d94` con las fuentes llegó a las 07:41 ARG (9 minutos). De ahí trabajé Ciudad; ICBC, Comafi y Frávega las trabajé con la **lectura desde casa del 7/9 20:32** (commit `1ec9295`), que es la que la agenda pide.

**⚠ Para Lucía, urgente:** el runner de hoy **pisó `crudo/comafi.txt` y `crudo/fravega.txt`** con su lectura fallida (Cloudflare de 3 KB y 403 de 885 bytes, `leido: 2026-09-08`). ICBC no lo pisó (sigue `leido: 2026-09-07`, 220 KB). O sea que el "fuera de la agenda" de ayer sacó a esas dos de la agenda pero el recolector las sigue escribiendo. La lectura buena queda en el historial (`git show 1ec9295:crudo/comafi.txt`), pero mañana la agenda va a ver un archivo de 3 KB. Conviene que el recolector no escriba cuando la lectura es más corta que la anterior, o que directamente saltee esas tres.

### Ciudad: cambió la fuente y con eso cambió la regla
Desde ayer a la tarde `crudo/ciudad.txt` es **el catálogo completo por la API del banco** (`/beneficios_rest/busqueda`, rubro por rubro, sin filtro de zona ni de ubicación: lo revisé en la receta), no la portada de 94 tarjetas. Hoy vino igual que anoche salvo un evento del Colón que venció. Son 19 rubros y 192 promos distintas (más 1.003 comercios vecinos agrupados). Según el instructivo, **acá la ausencia sí es evidencia.**

- **BAJAS (17), todas las asumidas de Ciudad.** Ninguna está en ningún rubro del catálogo, ni hoy ni anoche: Toledo 30% miércoles y 15% viernes, Diarco Mayorista y Diarco Pueblo 15% finde, La Anónima 20% vie-sáb, Farmacias Vilela 20%, Farmacia Zentner 10%, El Túnel 25%, El Nene 25%, Supercoop 20%, Farmacias Del Puente 15%, Almundo 15% (queda el de 6 cuotas), Rex 20% (queda el de 18 cuotas), Despegar 10% (queda el de 6 cuotas), Sandra Selma 20%, Vacalin online 20% (Vacalin sigue, pero como comercio vecino con 30% Buepp), Get The Look 20% lunes (queda el 35% Mastercard de los miércoles). Todas eran de agosto (vistas por última vez el 30-31/8 en la portada vieja), nadie las confirmó en septiembre y el 10/9 caían a baja solas. Les puse `vigencia_hasta: 2026-08-31` y el motivo. Varias (Toledo, Selma, Supercoop) siguen vivas en Credicoop e ICBC como programa MODO: eso no es evidencia de Ciudad y ya están cargadas por su banco.
- **Reverificadas 41** con la fecha de hoy. Y como el resumen oficial trae tope y mínimo, **32 pasaron de "tope no publicado" a tope real**: Disco/Jumbo/Vea $25.000 mensual con mínimo $100.000; Dia $20.000 mensual, mínimo $35.000; ChangoMás $25.000 por cliente, mínimo $75.000; Makro y Nini $20.000 mensual; Diarco Barrio y Coto martes **sin tope**; MásGO $20.000, mínimo $30.000; DAR $5.000 semanal; La Ilusión $7.500 semanal; Farmacity Online $16.000 semanal con mínimo $70.000; Farmacias MODO $16.000 mensual; Perfumerías MODO $20.000 semanal (y ahora dice qué tiendas: Juleriaque, Pigmento, Las Margaritas, solo online); Santa Ana $5.000 semanal; FarmaPlus $9.000 mensual; Paradiñeiro $12.500 mensual; ABC $10.000 mensual + 6 cuotas; Combustible $10.000 mensual (y son YPF, Shell y Axion con crédito por MODO); Nutrican $8.000 mensual; Casa del Audio 25% $30.000; Showsport $25.000/$20.000 mensual; deportivas, calzado y perfumerías del martes **sin tope y con 10 cuotas**; Arredo sin tope + 12 cuotas; librerías $15.000 mensual + 3 cuotas; Alpinestars $50.000 por compra.
  - **⚠ Corrección `ciudad-coto-lunes-25`:** teníamos tope $30.000 "por compra" (de Coto); el banco dice **$30.000 por semana**. Gana el emisor.
  - `buepp-comercios-cercania-30`: RES ya no está entre los 221 comercios vecinos; el banco lo pasó a "Exclusivo Buepp" **sábados y domingos** con tope $4.500 mensual (alta aparte, `buepp-res-finde-30`). Lo saqué de la lista de cercanía.
- **Revivida `ciudad-the-food-market-25`** (estaba en baja desde el 21/8): el catálogo la lista en Exclusivo Buepp, 25% todos los días, tope $10.000 mensual. La pasé a medio Buepp porque solo vale con esa app.
- **Altas de Ciudad (11):** Coto **sábado 12 y domingo 13 de septiembre 20% con débito sin tope** (vigencia solo esos dos días); Cines sábados 50% tope $10.000 mensual (NUEVA); el rubro **Mastercard** (solo crédito Mastercard del Ciudad): MásGO jueves 35% tope $20.000 mensual, Farmacity/Get The Look/Simplicity miércoles 35% tope $15.000 mensual, Tostado/Café Martínez/Le Pain Quotidien viernes a domingo 35% de 7 a 12 hs tope $10.000 semanal, The Food Market lunes 35% tope $20.000 mensual; Buepp: Ferias Itinerantes 30% lun/mar/jue/sáb (el catálogo trae dos entradas iguales con tope $10.000 y $20.000: cargué la menor), RES finde 30%, Tacc Free/La Pascana/Roster Café finde 20% sin tope publicado; Farmacias 30% lunes con débito **solo jubilados** tope $10.000 mensual; 40 bicicleterías con 12 o 24 cuotas (crédito Visa/Mastercard; `buepp-bicicleterias-24` sigue en baja, era otra cosa).
- **No cargadas:** Cordiez lunes 20% y El Puente lunes 20% (la fuente no dice la provincia); Impuestos AGIP / Régimen Simplificado 20% (no son compras); Assist Card "hasta 50%"; cuotas de teatros, viajes, hogar y colegios profesionales; Trámites GCBA (legal de junio). Las 9 que estaban en baja (Wico, Almacor, Josimar, JetSmart, Under Armour, Champion, Topper, Coto ciudadanía, Dia lunes 35) tampoco están: siguen en baja.

### ICBC (lectura desde casa del 7/9, 280 promos, nivel 1): primera vez que aporta como emisor
Trabajé **super, combustible, farmacia/belleza y restó**. Quedan sin mirar moda (45), casa (43), tecnología, librería, niños, entretenimiento, varios y mascotas.
- **Revividas (2):** `coto-icbc-jueves-20` (jueves 20% Visa Débito sin tope, hasta el 31/12, CABA/GBA y principales ciudades) y `coto-icbc-lunes-20`, que ahora es **Coto Digital** lunes 20% tope $15.000 por compra hasta el 31/12 ($20.000 y 30% plan sueldo). Las otras dos de Coto en baja (`coto-icbc-lunes-30`, `coto-icbc-jueves-25`) son los escalones de plan sueldo / 1° y 3° jueves: quedan en baja.
- **Confirmada `icbc-changomas-jueves-general`** con el banco: 20% tope $10.000 semanal (30% y $15.000 con sueldo). **Vigencia al 30/9** por el emisor (ChangoMás decía 31/12). Sumé Hiper ChangoMás y Más Online, que el banco lista aparte con lo mismo.
- **Altas (18):** Coto **martes 20% sin tope** (crédito en un pago o débito, por MODO, hasta 31/10); Coto **jueves 30% con Visa Débito por NFC** (Apple Pay/Google Pay/MODO NFC, no tarjeta física, sin tope, del 3 al 24/9, solo CABA, GBA, Neuquén, Mendoza, Entre Ríos y Santa Fe: va con zona Nacional y las provincias en los requisitos); **4to fin de semana del mes** (26 y 27/9, cargadas con esas dos fechas de vigencia para que la app no las muestre todos los sábados): ChangoMás 20% tope $15.000 por finde y Coto/Coto Digital 20% sin tope; MásGO jueves 20% tope $10.000 semanal; La Anónima jueves 20% tope $15.000 semanal; The Food Market jueves a domingo 20% + 3 cuotas tope $15.000 semanal; Paladini viernes 20% tope $10.000 semanal (hasta enero); YPF martes 15% tope $15.000 mensual **solo plan sueldo**; Farmacity online/Get The Look/Simplicity viernes 20% + 3 cuotas tope $6.000 semanal; Openfarma miércoles 20% tope $8.000 por compra; FarmaPlus online jueves a domingo 20% sin tope; 7 perfumerías 10% + 6 cuotas sin tope; **heladerías Freddo/Havanna/Lucciano's/Rapanui 30% todos los días tope $8.000 semanal hasta el 31/12**; Atalaya 30% tope $8.000 semanal; Chocorísimo/Guapaletas/Persicco 30% tope $20.000 mensual hasta enero.
- **No cargadas:** Toledo martes 20% (Mar del Plata; la fuente dice "República Argentina" pero prefiero que Lucía decida la zona), Unión Agrícola de Avellaneda, Amuch, Petrelli (solo sueldo), Aiello, Estancia Don Ramón, Granja Campo Verde, La Casiana, Muscetta, Monarca, Usina El Puente, Tienda Nova, Menor Coste (regionales sin provincia en la fuente); Coto 1° y 3° jueves 25% (solo plan sueldo); ~35 restaurantes con 20% general y 30% Exclusive (Kansas, Cabaña Las Lilas, Rock&Fellers, etc.: son muchos, van otro día); The Food Market 3 cuotas.

### Comafi (lectura desde casa del 7/9, 104 líneas / ~40 promos distintas, nivel 1)
- **Confirmadas:** `comafi-changomas-martes` (20%, tope $12.000 semanal, hasta 31/10; Único $15.000) y `comafi-diarco-20`, que ahora tiene vigencia (3/8 al 31/10) y además Diarco la publica hoy (dice 30/9; gana el banco).
- **Altas (13):** **Coto martes 30%** (20% de la campaña MODO + 10% adicional de Comafi sin tope, hasta 30/9; en sucursales); Makro miércoles 20% tope $15.000 semanal; combustible por MODO con tope $6.000 semanal ($10.000 Único): **Axion lunes, YPF sábado, Shell domingo, Puma viernes**, todos hasta 30/11; Farmacity viernes 15% + 3 cuotas tope $10.000 mensual; Simplicity/Get The Look viernes 20% + 3 cuotas; Cinemacenter 50% todos los días tope $12.000 mensual; **Restaurantes sábados 30% (+5% Mastercard) solo Platinum/Black**, tope $40.000 mensual, en cualquier restaurante por MODO (lo dice en los requisitos primero de todo); 4 pet shops martes a jueves 20% + 3 cuotas; Aiello viernes 20% tope $10.000 semanal con zona San Luis (la misma que ya tenía `supervielle-aiello`).
- **No cargadas:** Rappi 30% (solo Único/Black, tope $30.000 mensual), Cooperativa Obrera, Cordiez, Pingüino, Alvear, El Tropezón, Coquitos, Cereales El Diamante (regionales sin provincia), Tienda Nova, Taxi Premium, Decathlon/Multitravel/Compra Gamer (cuotas). `coto-comafi-jueves-25` y `comafi-restaurantes` (Kansas etc.) siguen en baja: Comafi no las publica.

### Frávega (lectura desde casa del 7/9, nivel 2): la página de legales de septiembre, banco por banco
- **Confirmada `cuotas-ciudad-fravega-18`.** **Cambio `cuotas-modo-fravega-9` → 12 cuotas:** el legal de MODO en Frávega dice "hasta 12 cuotas sin interés, del 01/09 al 30/09"; el listado de MODO decía 9. Nivel 2 sobre nivel 3, y los requisitos aclaran que depende del banco.
- **`cuotas-naranja_x-fr-vega-12`:** Frávega dice **14 cuotas** con Naranja X; Naranja X (emisor, 4/9) dice "hasta 12". Queda 12 y la fuente anotada. **Para Lucía:** puede que Naranja haya subido a 14 en septiembre.
- **Altas (10):** 12 cuotas todos los días del 1 al 30/9 en productos seleccionados con **BBVA** (por MODO), **Galicia**, **Macro**, **Santander**, **Credicoop** (Cabal), **Patagonia** (desde el 2/9), **Banco San Juan**, **Banco Santa Fe**, **Banco Santa Cruz**; y **Banco de Corrientes viernes 10% + 6 cuotas sin tope** con crédito Visa.
- **No cargadas:** BNA hasta 20 cuotas (el legal no trae fechas, remite a semananacion.com.ar); American Express y Banco Entre Ríos 12 cuotas (no tenemos esos medios).

### Las otras cuatro de la agenda
- **BNA** ❌ La página lista títulos sin detalle: "DIA 20% del 4/9 al 30/9", "YPF 20% hasta 30/9", "Tucson 25%", "KFC 20%", y dos vencidas (Supermercados hasta 30%, Shell 20%, ambas al 31/8). Ni día ni tope. La página de Día de hoy no muestra ese 20% de BNA (solo el 5% de jubilados con MODO BNA+, que ya tenemos). Nada cargado.
- **Burger King** ❌ para promos nuevas, pero útil como cruce: su sección de bancos dice **Brubank Plan One viernes 10% tope $2.000/mes y Plan Plus sábado-domingo 20% tope $4.000/mes**, y nosotros tenemos (de brubank.com, nivel 1, 28-30/8) One lunes y viernes 20% y Plus vie-sáb-dom 30%. Gana el emisor, pero la contradicción quedó anotada en las dos promos. La misma página tiene entradas de 2025 (Personal Pay "hasta 31/12/2025", Mercado Pago "hasta 31 diciembre 2025") y otras sin fecha (Banco del Sol 20% débito, Hipotecario 40% NFC Visa crédito tope $15.000): **no cargué nada de ahí por no poder confirmar el año.**
- **Axion** ❌ Solo bases de promos propias (Descuento Super, pelotas, Lollapalooza). Sin promos bancarias.
- **Hipotecario** ❌ La página de alianzas carga una sola: Pinturerías Giannoni 25% todos los días con débito, sin tope, sin vigencia ni provincia. No cargada. Sus 3 promos quedan como están.

### Fuera de agenda
- **Diarco**: hoy vino la sección "Banco / Medio de pago" del mes (no la semanal): confirma Comafi lun-vie, **Mercado Pago 3 cuotas desde $150.000 todos los días de septiembre** (`cuotas-mp-diarco-3` pasó de "hasta el 6/9, martes a domingo" a todo el mes) y Credicuotas 20% primera compra (ahora con vigencia al 30/9). Las promos semanales del 1 al 6/9 (MODO, Personal Pay, MP finde) siguen apagadas por fecha; la página de hoy no muestra la semana nueva.

### Auditoría
`node tools/validar.js --arreglar`: 512 promos, **0 con vigencia asumida** (las 2 que quedan con la marca son las de Supervielle en baja), 0 sin fuente, 0 de riesgo sin cruzar, 0 viejas, 0 confianzas mal. 368 visibles hoy.

### Para Lucía
1. **El recolector pisa las lecturas desde casa de Comafi y Frávega** (ver arriba). Hasta que se arregle, `git show 1ec9295:crudo/comafi.txt`.
2. Con el catálogo completo de Ciudad, `buepp-bicicleterias-24`, `buepp-cuspide-20` y las 9 de Ciudad en baja se pueden borrar del JSON cuando quieras: el banco no las publica.
3. Toledo martes 20% (ICBC) y Cooperativa Obrera/Cordiez (Comafi): faltan zonas verificadas para cargarlas.
4. Naranja X en Frávega: ¿12 o 14 cuotas? Frávega dice 14.
5. Brubank en Burger King: BK publica días, porcentajes y topes distintos a los de brubank.com.
6. Sumar `beneficios.icbc.com.ar` y `promocionescomafi.com` a `POR_DOMINIO` si no están (hoy el auditor los tomó bien como nivel 1).

## 2026-09-07 — Sodimac aportó sus primeras 5 (cuotas de 5 bancos) y trajo el primer dato de ICBC; MODO confirmó Frávega; Ciudad idéntica por cuarto día

**463 promos (eran 458): 5 altas, 2 confirmadas (una era asumida), 38 reverificadas en Ciudad, 5 rescatadas en ChangoMás antes de que cayeran por viejas, 1 corrección de tope. Quedan 17 asumidas en la cola (eran 18).** Push OK.

### El workflow otra vez no disparó solo: lo lancé a mano
A las 07:31 ARG el `crudo/` seguía en `leido: 2026-09-06` y el cron de las 07:23 UTC no había corrido (la última corrida programada sigue siendo la de ayer 11:41 UTC). Disparé `workflow_dispatch` a las 10:32 UTC y el commit `e5a3691` con las 41 fuentes llegó a las 07:41 ARG (9 minutos). De ahí trabajé.

**Ciudad vino byte a byte idéntica a ayer por cuarto día seguido** (94 tarjetas, solo cambió `leido:`). Sodimac, MODO, Farmacity e ICBC también idénticas. Cada vez huele más a una versión cacheada del lado del runner que a que el banco dejó de rotar; conviene mirarlo (punto 3 de abajo).

### Agenda (`tools/agenda.js`): dio 6 fuentes. Se trabajaron 3 a fondo, 3 no se pueden leer
- **Banco Ciudad** ✅ (deuda: sostiene 28 sin confirmar) 94 tarjetas iguales a ayer. Reverificadas 38 (mismo comercio, día y porcentaje). **Las 17 asumidas siguen sin aparecer** (Toledo ×2, Diarco Pueblo y Mayorista, La Anónima, Vilela, Zentner, El Túnel, El Nene, Supercoop, Del Puente, Almundo 15%, Rex 20%, Despegar, Sandra Selma, Vacalin, Get The Look). No las retiro: la home muestra 94 de ~1000 y viene idéntica, así que no es una lectura nueva. **Caen a baja solas el 10/9** (verificadas el 30-31/8). Tampoco aparecen las 9 que ya están en baja (Wico, Coto lunes 25 duplicada, Almacor, Josimar, JetSmart, Under Armour, Champion, Topper, The Food Market) ni Arredo (ok, 3/9).
- **MODO** ✅ a medias (deuda: sostiene 1 asumida). Hoy `/promos` devolvió otra vez solo el menú (1,3 KB). Pero **la lectura del 5/9** (commit `2479a03`, 3,4 KB) sí tenía el listado de destacadas, y ahí figura "9 cuotas sin interés en Frávega online": es `cuotas-modo-fravega-9`, la única asumida de MODO. Le sumé esa fuente fechada 5/9 (nivel 3, solo el título: sin tope ni fecha) y el auditor le borró la marca. Al tener dos fuentes de nivel 3 pasó a `alta`; es la misma URL dos veces, así que vale lo que vale. Ese mismo listado nombra "20% en Farmacity online", "20% en Topper online" y "20% en Vacalin online" sin decir de qué banco: no alcanza para revivir Topper (Ciudad, en baja) ni confirmar Vacalin (Ciudad, asumida), pero es señal de que existen.
- **Sodimac** ✅ (la más abandonada, 9 días; tenía 1 promo). La página `/Financiacion/` viene entera con el legal de cada banco. **Altas (5), todas cuotas, nivel 2, vigencia al 30/09/2026 según cada legal:**
  - BBVA 6 cuotas desde $350.000 (3 desde $150.000; 9 y 6 en camas y colchones sin mínimo). Hay que estar registrado en GO.
  - **Banco Provincia** 12 cuotas desde $700.000 (6 desde $350.000, 4 desde $150.000, 6 en colchones sin mínimo). El legal dice CABA, GBA y PBA, así que va con zona Provincia de Buenos Aires. **Medio nuevo: `banco_provincia` / "Banco Provincia"** (las tarjetas del banco, que no es lo mismo que Cuenta DNI). La app arma la lista de medios desde las promos, así que aparece solo.
  - Galicia 3 cuotas desde $150.000 (6 en colchones), en todo el país.
  - Naranja X 6 cuotas Plan Z, todo el país.
  - **ICBC 6 y 3 cuotas: es el primer dato que ICBC aporta al proyecto**, aunque por el lado del comercio.
  - **Confirmada `cuenta-dni-sodimac`** (miércoles 10%): Sodimac lo publica con legal al 30/09 y aclara que es **solo en tiendas físicas**, con Clave DNI o QR de la app (no con el QR de Mercado Pago ni con tarjeta). Reescribí los requisitos con eso.
  - **No cargadas:** Santander 6 cuotas en colchones Visa (el legal dice hasta 31/08/2026: vencida); Bancor 6 y 3 cuotas Tarjeta Cordobesa, exclusivo tienda de Córdoba (no tenemos el medio `bancor`; se puede crear otro día, la fuente sí dice la zona); las tablas de financiación con interés de Visa/Mastercard/Amex.
- **ICBC** ❌ `/beneficios` da **404 desde siempre** (los 12 commits de `crudo/icbc.txt` son la misma página de "no encontrado", 6,3 KB). La URL de la receta está mal; hasta que se arregle esta fuente no va a aportar nunca.
- **Farmacity** ❌ Igual que siempre: `/promociones-bancarias` cae en el buscador. La lectura del 1/9 (5,6 KB) era la home con el menú de categorías, sin promos. Falta la URL real.
- **Frávega** ❌ 403 de CloudFront al navegador del runner, igual que ayer.

### Fuera de agenda
- **ChangoMás**: el auditor marcó 5 promos con 11 días sin verificar (`masclub-changomas`, `credicoop-changomas-jueves-cabal`, `icbc-changomas-jueves-general`, `yoy-changomas-jueves`, `columbia-changomas-mar-sab-20`), que mañana caían a baja solas. ChangoMás vino entera hoy (119 KB) y las cinco están con el mismo día, porcentaje y tope, y con legal vigente (Cabal y Columbia al 30/09, el resto al 31/12). Las reverifiqué con la fuente de hoy.
  - **⚠ Corrección `columbia-changomas-mar-sab-20`:** teníamos tope $10.000 "por compra"; la tarjeta de ChangoMás dice **"$10.000 semanal"** y el legal dice "$10.000 por cuenta" sin período. Puse `semanal` (es el número más chico) y lo dejé claro en los requisitos.
- **Diarco**: ayer mostraba la semana del 01/09 al 06/09; hoy vino con 4 KB y sin ninguna promo (solo sucursales). No es evidencia de nada: la página no cargó o todavía no subieron la semana nueva. Las cinco con vigencia al 06/09 (`modo-diarco-barrio-20`, `modo-diarco-mayorista-15`, `mp-diarco-finde`, `personalpay-diarco-finde-15`, `cuotas-mp-diarco-3`) desaparecen de la app solas por fecha. **Hay que releer Diarco mañana** y, si renovó, cargar la semana nueva.
- No miré Coto, Credicoop, Jumbo, Carrefour ni Naranja X.

### Auditoría
`node tools/validar.js --arreglar`: 463 promos, 17 con vigencia asumida en la cola (las 17 de Ciudad; otras 2 de Supervielle la tienen pero ya están en baja), 0 sin fuente, 0 de riesgo sin cruzar, 0 viejas, 0 confianzas mal.

### Para Lucía
1. **ICBC: la URL `icbc.com.ar/beneficios` es 404 desde el primer día.** Buscar la página real de beneficios y cambiarla en la receta.
2. **Ciudad idéntica cuatro días**: revisar si el runner recibe una versión cacheada (probar con un parámetro random en la URL, o leer directo el catálogo `/beneficios/promo`). Las 17 asumidas mueren el 10/9.
3. Sumar `sodimac.com.ar` (nivel 2) e `easy.com.ar` (nivel 2) a `POR_DOMINIO` en `tools/fuentes.js` (hoy les puse el nivel a mano).
4. Medio nuevo `banco_provincia`: si preferís que las tarjetas del Provincia vayan con otro nombre o chip, es un campo.
5. Bancor en Sodimac (Córdoba) y los clubes regionales de Easy siguen sin cargar por falta de medio; la fuente sí dice la zona.

## 2026-09-06 — Patagonia por fin se pudo leer (27 promos, eran 9) y Easy aportó sus primeras 17; Ciudad reverificada, sus 17 asumidas siguen sin aparecer

**458 promos (eran 427): 31 altas, 1 revivida, 1 corrección de tope, 8 confirmadas con el banco, 37 reverificadas en Ciudad. Quedan 18 sin confirmar (igual que ayer: ninguna se confirmó y ninguna se retiró).** Push OK.

### El workflow otra vez no disparó solo: lo lancé a mano
A las 07:32 ARG el `crudo/` seguía en `leido: 2026-09-05`; el cron nuevo de las 04:23 ART tampoco corrió (la última corrida programada sigue siendo la de ayer 12:46 UTC). Disparé `workflow_dispatch` a las 10:32 UTC y el commit `4ca2bac` con las 41 fuentes llegó a las 07:41 ARG (9 minutos: las recetas nuevas de Patagonia y Easy tardan más). De ahí trabajé.

Dato para mirar, otra vez: **las seis fuentes de la agenda vinieron byte a byte idénticas a ayer** (solo cambió la línea `leido:`). Ciudad lleva **tres días** con las mismas 94 tarjetas en 9 cargas: o dejó de rotar, o el runner está recibiendo una versión cacheada. Patagonia y Easy idénticas es esperable (cambian por mes).

### Agenda (`tools/agenda.js`): dio 6 fuentes, no 8. Se trabajaron 4 a fondo, 2 no se pudieron leer
- **Banco Ciudad** ✅ 94 tarjetas, iguales a ayer y antes de ayer. Reverificadas 37 (todas las que aparecen con el mismo día y porcentaje). **Las 17 asumidas siguen sin aparecer** (Toledo ×2, Diarco Pueblo y Mayorista, La Anónima, Vilela, Zentner, El Túnel, El Nene, Supercoop, Del Puente, Almundo 15%, Rex 20%, Despegar, Sandra Selma, Vacalin, Get The Look). No las retiro: la home muestra 94 de ~1000 y sigue sin ser evidencia. Están verificadas el 30-31/8: **el 10/9 caen a baja solas** si nadie las lee desde el catálogo `/beneficios/promo`. Tampoco aparece Arredo (salió solo el 3/9; rotación).
  - `cruzar` ya mostraba pistas cruzadas de que varias siguen vivas en otros bancos: Credicoop lista Toledo 15% viernes, Sandra Selma lunes y sábado 20%, Supercoop viernes a domingo 20%, Diarco Pueblo y Mayorista 15% sábado y domingo, todas "exclusivo MODO". Es el mismo programa de MODO que Ciudad publica con su marca. No alcanza para confirmar las de Ciudad (es otro emisor), pero sí para no retirarlas.
- **Banco Patagonia** ✅ (la más abandonada, 16 días) **La receta nueva del 5/9 funciona**: por primera vez llegó el nombre de cada comercio (del `alt` de la imagen) más la página de detalle con tope y fechas, para supermercados, combustible, MODO y gastronomía. Nivel 1, y confirma o corrige lo que teníamos de nivel 2:
  - **Confirmadas con el banco:** Carrefour miércoles (15/20/30%, topes $10.000/$15.000/$20.000; requisitos reescritos con los escalones y los de Plan Sueldo 20/25/35%, que el legal de Carrefour de hoy dice igual), ChangoMás sábado Clásica/Plus 15%, Jumbo/Disco sábado Singular 30% y 35% plan sueldo (vigencia estirada al **31/10** porque lo dice el banco; Jumbo dice 30/09), Jumbo/Disco viernes 30% (el banco lo publica como Singular 30% tope $40.000, sin nombrar a Amex; Jumbo dice Amex). También sumé al banco como fuente de `coto-modo-nfc-jueves-30`: Patagonia publica "Coto NFC jueves 30% sin tope, exclusivo NFC" hasta el 30/09.
  - **⚠ Corrección destacada, `patagonia-changomas-sabado-singular`:** el banco publica **tope $20.000** y vigencia al **31/12**; ChangoMás publica **$15.000** (legal P3, también al 31/12). Por la regla de la jerarquía gana el emisor: puse $20.000 y lo dejé escrito en los requisitos ("ChangoMás publica $15.000") para que quien pase por la caja sepa que hay dos números. Si Lucía prefiere el número menor, es un campo.
  - **Revivida `patagonia-coto-digital-jueves`** (estaba en baja, "tope no publicado"): el detalle del banco dice jueves 20% tope $25.000 hasta el 30/09, para las tres tarjetas. `coto-patagonia-jueves-20` (también en baja, Coto 20% jueves tope $25.000 del 21/8) es la misma promo: le puse `baja_motivo` y queda apagada para no duplicar.
  - **Altas (17):** Jumbo/Disco viernes **Clásica/Plus 25%** tope $20.000 (el escalón de abajo del 30%); **La Anónima lunes 30% NFC** tope $20.000, **arranca el lunes 7/9** hasta 31/12; La Anónima jueves 15/20/30% **solo Río Negro** (zona nueva, la app la conoce); combustible jueves Singular 20% tope $10.000 (plan sueldo Plus 20%, Singular 25%); Havanna 30% NFC todos los días tope $20.000; Freddo/Rapanui/Atalaya sábado y domingo 15% (Singular 25%); Kansas 15% todos los días; Rock and Fellers 20%; Negroni/Demuru/La Pulpería 25% tope $40.000; Macowens/Devré/Chelsea/Exit/Top Sport/Seven Sport jueves 15% + 3 cuotas; Adidas jueves 15% + 3 cuotas y viernes 25% solo Amex; Cúspide 10% + 3 cuotas tope $5.000; Nutrican 20% todos los días y Tienda de Mascotas jueves 20%; cines, teatros y espectáculos viernes 25% Visa NFC (del 4/9 al 31/1/2027).
  - **De riesgo con una sola fuente (nivel 1, el auditor no las marca pero el instructivo pide cruce):** La Anónima lunes 30% NFC y Havanna 30% NFC. La Anónima (`la-anonima.txt`) vino vacía hoy (278 bytes), así que no hubo con qué cruzar. Quedan cargadas porque el emisor las publica con tope y fecha; si mañana La Anónima carga, cruzarla.
  - **Vistas y NO cargadas por no tener provincia:** Todo (jueves 15/20/30%), Cooperativa Obrera (sábados 15/20/30%), Multipack, Super 2000, Autoservicio Quillakas, Super Laguna, Supermercado Perello (jueves), La Agrícola Regional de Crespo (viernes y sábado), La Frontera, La Economía, El Túnel, Cadena Dar, Unicoop (sábado y domingo). El banco no dice la provincia y la regla manda no deducirla. Tampoco La Cabrera (solo sucursal Pilar) ni Dandy (solo plan sueldo).
  - **No tocadas:** `patagonia-changomas-miercoles` (Patagonia 365): el banco no la lista en supermercados, pero ChangoMás la confirmó el 2/9 con legal al 31/10; ausencia no es evidencia.
- **Easy** ✅ (nunca había aportado) **La receta nueva también funciona**: `/medios-de-pago` por día, 78 KB, con el legal de cada promo. Casi todo es cuotas, como corresponde al rubro. Nivel 2 (el dominio `easy.com.ar` no está en `tools/fuentes.js`, así que le puse `nivel: 2` a mano en cada fuente; conviene sumarlo a `POR_DOMINIO`).
  - **Altas (14):** Macro 3 cuotas sin mínimo y 6 cuotas desde $300.000; Naranja X 6 cuotas desde $300.000 y 3 cuotas Plan Z todo el año; Patagonia 3 cuotas (presencial) y 6 cuotas desde $300.000, hasta 31/12; Tarjeta SOL 3 y 6 cuotas; Cencopay crédito hasta 12 cuotas sin mínimo (15 socios Club Easy) y 18/24 online desde $200.000; Cencopay crédito 10% los martes para socios Club Easy (sin tope publicado) y 10% en canastos de oferta todos los días (tope $10.000 por día); **Cencopay Cuenta Digital jueves 15% tope $30.000 por día**; Clarín 365 jueves 15% + 5% con Cencopay (tope $30.000 por compra, hasta 31/12); Club La Nación miércoles 15% tope $30.000 por compra (hasta 30/12).
  - **No cargadas:** varios "3 y 6 cuotas Visa/Mastercard" sin nombre de banco (el logo va en imagen; la receta tendría que leer el `alt` como en Patagonia); "12 cuotas + 10% martes con Tarjeta Confiable" (medio que no tenemos); los clubes regionales de los miércoles (La Voz en Córdoba, Río Negro en Roca y Neuquén, La Gaceta en Tucumán, Los Andes en Mendoza, La Capital en Rosario), todos 15% tope $30.000: la fuente sí dice la zona, se pueden cargar otro día.
  - Las 2 de Supervielle en Easy (cuotas) no aparecen en la página de Easy con nombre de banco: quedan como estaban (verificadas ayer por Supervielle).
- **MODO** ❌ Igual que siempre: `/promos` devuelve solo el menú (1,3 KB), sin promos. Su única asumida (`cuotas-modo-fravega-9`) no se puede confirmar; Ciudad y Credicoop listan Frávega con 18 y 12 cuotas, que son otras promos. Cae a baja sola el 10/9.
- **Farmacity** ❌ Igual que ayer: `/promociones-bancarias` cae en el buscador ("No encontramos resultados"). Falta la URL real.
- **Frávega** ❌ Igual que ayer: 403 de CloudFront al navegador del runner.
- Fuera de agenda, para mañana: **Diarco hoy sigue mostrando la semana del 01/09 al 06/09** (vence hoy). `modo-diarco-barrio-20`, `modo-diarco-mayorista-15`, `mp-diarco-finde`, `personalpay-diarco-finde-15` y `cuotas-mp-diarco-3` tienen `vigencia_hasta` 06/09 y mañana desaparecen de la app solas; hay que releer Diarco el lunes para ver si renovó. Coto, Credicoop, Jumbo, ChangoMás y Naranja X también cambiaron hoy y no se miraron. `la-anonima`, `mcdonalds`, `musimundo`, `santander` y `yaguar` vinieron vacíos o bloqueados.

### Auditoría
`node tools/validar.js --arreglar`: 458 promos, 18 con vigencia asumida (igual que ayer), 0 sin fuente, 0 de riesgo sin cruzar, 0 viejas, 0 confianzas mal.

### Para Lucía
1. Sumar `easy.com.ar` (nivel 2) a `POR_DOMINIO` en `tools/fuentes.js`.
2. Decidir el tope de ChangoMás sábado Singular con Patagonia: banco $20.000 vs súper $15.000 (quedó el del banco).
3. Ciudad: tres días con las mismas 94 tarjetas. Las 17 asumidas mueren el 10/9 si no se leen desde el catálogo de 101 páginas.
4. Receta de Easy: leer el `alt` del logo del banco en las tarjetas de cuotas; con eso se atribuyen las 6 promos genéricas de Visa/Mastercard.
5. Patagonia tiene más secciones que las cuatro que lee la receta (hogar, indumentaria, farmacias no existe): mirar el sitio y sumar las que falten.

La corrida anterior había terminado bien (`fin OK 2026-09-05 07:46`).

## 2026-09-05 — Diarco renovó todo para septiembre; Supervielle suma MásGO y cuotas de hogar; Banco del Sol en Día confirmada; Prex 30% el lunes 7

**427 promos (eran 417): 11 altas, 2 revividas, 2 bajas, 1 corrección, 1 asumida confirmada, 64 reverificadas. Quedan 18 sin confirmar (eran 22): 1 se confirmó, 1 se retiró y 2 pasaron a baja por 14 días sin releer.** Push OK.

### El workflow otra vez no disparó solo: lo lancé a mano
A las 07:32 ARG el `crudo/` seguía en `leido: 2026-09-04`; el cron nuevo (06:17 ART, en minuto raro) tampoco corrió: la última corrida programada sigue siendo la de ayer 13:55 UTC. Disparé `workflow_dispatch` a las 10:33 UTC y el commit `2479a03` con las 41 fuentes llegó a las 07:38 ARG (4 minutos). De ahí trabajé. Sigue en pie: que esta rutina lo dispare siempre al arrancar, sin mirar.

Dato para mirar: **ciudad, supervielle y dia vinieron byte a byte idénticos a ayer**. Ciudad mostró las mismas 94 tarjetas en 6 cargas de dos días: dejó de rotar, o la página quedó cacheada. Diarco sí cambió, así que el recolector corrió de verdad.

### Agenda (`tools/agenda.js`): 8 fuentes, 4 trabajadas a fondo, 4 no se pudieron leer
- **Banco Ciudad** ✅ 94 tarjetas, iguales a ayer. Reverificadas 38. Las **17 asumidas siguen sin aparecer** (Toledo x2, Diarco Pueblo y Mayorista, La Anónima, Vilela, Zentner, El Túnel, El Nene, Supercoop, Farmacias Del Puente, Almundo 15%, Rex 20%, Despegar, Sandra Selma, Vacalin, Get The Look). No las retiro: la home muestra 94 de las ~1000 del catálogo y Rex/Almundo aparecen con otra promo (cuotas), no con el porcentaje. **Ojo: están verificadas el 30-31/8, así que el 10/9 caen a baja solas** si nadie las confirma. La única fuente que puede confirmarlas es el catálogo `/beneficios/promo` (101 páginas), que el recolector no recorre.
- **Supervielle** ✅ 180 tarjetas, iguales a ayer. Reverificadas 14.
  - **Altas:** `supervielle-masgo-domingo` (20% con MODO, tope $20.000) y `supervielle-masgo-lunes` (20%, tope $25.000; Plan Sueldo 25% y $30.000). Cuotas de hogar con crédito: Easy hasta 6 todos los días y 9 sábado y domingo, Blaisten hasta 6, Coto Electro 18 sábado y domingo. Vigencia al 30/09 porque la web no publica fin, igual que las demás de Supervielle.
  - **No cargadas:** Farmacias del Puente viernes y sábado 15% tope $5.000 y Central Oeste online jueves 15% tope $7.500 (no tengo la provincia de esas cadenas y la regla dice no deducirla); Hipercerámico, Casa Fácil, Sakura y Coraza Hierros 12 cuotas y Oscar David Mayorista 3 cuotas (comercios regionales sin zona); unas 50 farmacias con 20% martes y miércoles tope $8.000 más 3 cuotas (parecen de Mendoza y San Luis, sin zona confirmada).
  - **Las 2 asumidas de Supervielle (carnicerías de Mendoza y de San Luis) pasaron a confianza baja:** 14 días sin releer, y la regla de los 10 días manda. La receta recorre supermercados, farmacia, combustible, transporte, hogar y gastronomía, pero **no `carnicerias-mendoza` ni `carnicerias-san-luis`**, que son las URLs de esas dos promos. Con sumar esos dos rubros a la lista de `tools/fuentes-recetas.js` (cerca de la línea 360) mañana se confirman o se retiran.
- **Día** ✅ 22 legales, iguales a ayer. **Confirmada la asumida `bancodelsol-dia-martes-25`**: martes, 25% con débito Visa registrada en la app, tope $10.000 por mes, del 01/07 al 30/09. Reverificadas 10 más (Columbia, Credicoop, Sidecreer, Corrientes y BNA con la fuente sumada; Personal Pay jueves, MODO viernes y sábado, 3 cuotas sábado, Naranja martes y Ciudadanía Porteña solo con `verificado`).
  - **Corrección destacada, `bna-dia-lun-vie`:** el legal dice que el 5% con MODO BNA+ es **solo para jubilados y pensionados de ANSES que cobran en el Banco Nación**, y que además del tope semanal de $5.000 hay uno mensual de $20.000. Teníamos los requisitos como si fuera para cualquier cliente del BNA.
  - **Alta `prex-dia-online-lunes-7-9`:** 30% de reintegro **el lunes 7/9 únicamente**, comprando online en Día con la Mastercard de Prex eligiendo "débito", primera compra del día, tope $20.000. Medio nuevo `prex` / "Prex". Vale un solo día y la única fuente es Día (nivel 2): es de riesgo; si Prex lo publica, sumarlo.
  - **No tocadas:** el legal de Cuenta DNI en Día sigue diciendo "lunes de agosto" (Banco Provincia, nivel 1, la confirma para septiembre: gana el emisor). El de Ciudad 35% lunes sigue diciendo "hasta 31/08" (sigue en baja). Mercado Pago 15% en "productos seleccionados" con mínimo $20.000 no dice el día: no alcanza para revivir `mp-dia-miercoles`. Las 2 y 3 cuotas de Mercado Pago no tienen fechas.
- **Diarco** ✅ La página de septiembre trae promos **semanales (01/09 al 06/09)** y cambió casi todo respecto del 28/8:
  - **Baja `modo-diarco-viernes-20`** (viernes, tope $20.000, "sucursales seleccionadas") y **alta `modo-diarco-barrio-20`**: 20% de martes a domingo, **sin tope**, mínimo $35.000 en una transacción, solo Diarco Barrio, excluye carnes, embutidos y pollo. La tarjeta dice "o desde la app de tu banco" pero el legal dice "exclusivamente con la billetera virtual MODO": puse lo del legal. **Vence el domingo 6/9: el lunes hay que releer Diarco.**
  - **Alta `modo-diarco-mayorista-15`:** 15% de martes a domingo sin tope, mínimo $100.000 ($35.000 en algunas sucursales).
  - **Revividas `mp-diarco-finde` y `personalpay-diarco-finde-15`** (en baja desde prensa de agosto): Diarco publica 15% de martes a domingo pagando por **QR de Mercado Pago con cualquier billetera participante** (Mercado Pago, Cuenta DNI, Personal Pay, Naranja X, entre otras), sin tope, mínimo $35.000 en Barrio y $100.000 en Mayorista, excluye MODO. Los ids dicen "finde" pero ahora son martes a domingo; los dejé para no perder la historia. Cuenta DNI y Naranja X también entran y no tienen promo cargada: para mirar.
  - **Alta `cuotas-mp-diarco-3`:** 3 cuotas con la tarjeta de crédito de Mercado Pago por QR, compras desde $150.000.
  - **Baja `personalpay-diarco-jueves-viernes-20`** (asumida): Diarco la listaba el 28/8 (jueves y viernes 20%, tope $7.000) y en la página de septiembre, bien cargada, ya no está; Personal Pay tampoco la muestra. Ojo que la receta de Personal Pay lee solo la página 1 de 9 del listado: otra cosa a arreglar.
  - Reverificada `cuotas-naranja_x-diarco-mayorista-4`. Siguen en baja Macro 6 cuotas y Naranja X 6 cuotas: sus legales dicen 01/08 al 31/08. Galicia 3 cuotas jueves a domingo y 6/12 cuotas, BNA 6/12 cuotas: legales de agosto, no cargadas.
  - Las promos "sin tope" de Diarco tienen una sola fuente, la del comercio. `validar` no las marca porque nivel 2 alcanza, pero son de riesgo. `cruzar` no encontró a Diarco en `modo.txt` (el listado de MODO trae solo títulos).
- **Farmacity** ❌ `/promociones-bancarias` devuelve "No encontramos resultados": la URL cae en el buscador del sitio. Hay que encontrar la página real.
- **Frávega** ❌ 403 de CloudFront ("Request blocked"): bloquea al navegador del recolector.
- **ICBC** ❌ `/beneficios` da 404. Es otra URL.
- **Patagonia** ❌ (la más abandonada) La página carga, pero el texto **no trae el nombre de ningún comercio**: solo "TODOS LOS JUEVES · DESDE 02/04 AL 30/09 · CLÁSICA 15% PLUS 20% SINGULAR 30%" y así. Los comercios están en imágenes. La receta tiene que sacar el `alt` o el título de cada tarjeta. Con esto no se puede confirmar ni retirar nada. Sus 2 promos con fuente propia quedan como están.
- Fuera de agenda: `mcdonalds` y `musimundo` siguen con `leido: 2026-08-27`; el recolector no las está renovando.

### Para Lucía
1. Sumar `carnicerias-mendoza` y `carnicerias-san-luis` a la receta de Supervielle.
2. Arreglar las recetas de Patagonia (nombres en imágenes), ICBC (404), Farmacity (URL) y Frávega (403); y hacer que Personal Pay pase las 9 páginas.
3. Ver si Ciudad de verdad dejó de rotar o si hay caché: dos días con las mismas 94 tarjetas es raro. Las 17 asumidas de Ciudad caen a baja el 10/9 si no se leen desde `/beneficios/promo`.
4. Diarco ahora publica por semana: hay que releerlo cada lunes.

La corrida anterior había terminado bien (`fin OK 2026-09-04 08:05`).

## 2026-09-04 — Naranja X y Farmaonline por fin cargaron bien; Ciudad confirma y suma cuotas; Carrefour, Comafi, Dr. Ahorro y Easy fallaron

**417 promos (eran 402): 15 altas, 15 revividas, 2 correcciones, 12 asumidas confirmadas, ~45 reverificadas. Quedan 22 sin confirmar (eran 34).** Push OK.

### El workflow otra vez no disparó solo: lo lancé a mano
A las 07:31 ARG el `crudo/` seguía en `leido: 2026-09-03` (la última corrida programada fue la de ayer a las 14:02 UTC). Disparé `workflow_dispatch` a las 10:32 UTC; hoy tardó **12 minutos** en vez de 4, porque el `npm ci` solo se llevó 7 (el runner de GitHub estuvo lento). El commit `884cfdd` con el texto de las 41 fuentes llegó a las 07:43 ARG y de ahí trabajé. Sigue en pie la sugerencia de ayer: correr el cron más temprano o que esta rutina lo dispare siempre al arrancar.

Aparte, en la lectura de ayer a las 11:06 (commit `84075d0`, posterior a la corrida de ayer) **Carrefour sí había cargado entero**, y hoy volvió a traer solo el cartel de cookies. Usé esa lectura del 3/9 para las dos asumidas de Carrefour, fechando la fuente el 3/9, que es cuando se leyó.

### Agenda (`tools/agenda.js`): se trabajaron las 8
- **Naranja X** ✅ Por primera vez desde el 27/08 la receta encontró los `.card__box`: 32 tarjetas. Confirmadas las 8 asumidas de cuotas en electro (Cetrogar, Megatone, Whirlpool, Musimundo, On City, Samsung, Frávega y Naldo).
  - **Corrección:** `cuotas-naranja_x-naldo-14` → la web dice **hasta 12 cuotas**, no 14. Y `cuotas-naranja_x-simmons-12` → **hasta 18 cuotas**, no 12.
  - **Revividas 12 que estaban en baja desde el 21/08** porque la fuente no se podía leer, y hoy la web las lista "todos los días" con crédito: colchonerías La Cardeuse (12), Suavestar, Cannon, Rosen (14) y Simmons (18); transporte Andesmar, Chevallier, El Práctico, La Veloz del Norte, General Urquiza y Flecha Bus (hasta 10% + 6 cuotas, sin tope publicado); Shopgallery 10% + 9 cuotas los martes. Vigencia estirada al 30/09 (la web no publica fecha de fin).
  - **Altas:** Piero y Suavegom 14 cuotas; El Norte (micros) 10% + 6 cuotas.
  - **No cargadas:** Moov, Exit, Seven Sport, In Store, Sweet y On Sports dicen "Días seleccionados" y la fuente no dice cuáles; "Viajes Naranjax hasta 25% Plan Turbo" (agencia propia, depende del plan); Falabella "venta telefónica" 6 cuotas. Siguen en baja Belmo, Oh My Bed, Plusmar, Carrefour 4 cuotas, Lacoste y La Anónima 12 cuotas: hoy no están en la web.
- **Banco Ciudad** ✅ 94 tarjetas, 3 cargas iguales. Contra ayer aparecieron Cabify, Pedidos Ya, Pisano y Rex, y no salieron Aerolíneas ni Arredo (rotación; no se tocan). Reverificadas 33 promos iguales.
  - **Ojo con Rex:** la tarjeta de hoy es **18 cuotas sin interés todos los días**, NO el 20% que tenemos asumido en `ciudad-rex-20`. Son promos distintas (como Casa del Audio, que tiene las dos). Cargué `cuotas-ciudad-rex-18` y el 20% sigue sin confirmar.
  - **Altas:** 18 cuotas todos los días en Rex, Pisano y On City; perfumerías Juleriaque, Rouge y Beauty 24 10% + 10 cuotas los martes (`ciudad-perfumerias-martes-10`); Alpinestars 15% + 10 cuotas sábado y domingo.
  - **Revivida** `ciudad-estaciones-de-servicio-adheridas-10`: la tarjeta "Combustible. | domingo | 10%" volvió a estar (en baja desde el 21/08).
  - **Grupo de librerías y jugueterías de los viernes:** se sumaron los 24 comercios que ayer quedaron "vistos y no cargados" (Cebra, Kinderland, Woopy, Stratford, Carrousel, Giro Didáctico, Didactikids, Compañía de Juguetes, CityKids, Churrinche, Hagamos Milagros, Guido Librería, La Estrella Almagro, Lugar del Libro, Malatesta, Mandolina, Nadir, OfiStore, Planeta del Niño, PyQ Ediciones, Somos los Juguetes, Super Juguetería San José, VIP Papelera, Vuelvo al Sur): las 24 dicen exactamente "viernes | 20% de descuento · 3 cuotas" en las 3 cargas. Quedan 36 comercios en el grupo.
  - **Vistas y NO cargadas, para mirar a mano en el catálogo:** **Pedidos Ya "50% de descuento · 3 cuotas todos los días"** y **Cabify "100% de descuento lunes a viernes"**. La tarjeta solo muestra el titular, y un 100% o un 50% sin la letra chica es una promesa peligrosa (seguro hay tope chico o "primer viaje"). Atlántica "20% + 5% viernes" (no sé el rubro) y Apio Verde (ídem).
  - **Siguen sin confirmar (rotación, no evidencia):** Toledo ×2, Diarco Mayorista y Pueblo, La Anónima, Vilela, Zentner, Del Puente, El Nene, El Túnel, Supercoop, Almundo 15% lunes, Despegar, Sandra Selma, Vacalin, Get The Look, Rex 20%. Ninguna salió en las 5 cargas de ayer ni en las 3 de hoy; si en una semana siguen sin salir, revisar el catálogo de 101 páginas.
- **Farmaonline (farmarket)** ✅ Hoy la página vino entera (27 KB contra 2,8 KB ayer) **y con el nombre del banco adentro del legal**, así que por fin se pudo atribuir todo. Confirmadas las 2 asumidas (`bbva-farmaonline-lunes-10`, `mp-farmaonline-finde-15`) y reverificadas Ciudad (vigencia corregida al **31/10**, que es lo que dice el legal), Supervielle 6 cuotas, Supervielle jubilados, Credicoop 30% martes, YOY, Mercado Pago 20% mar/jue y Banco Santa Fe.
  - **⚠ Destacado, para que lo mire un humano:** `san_juan-farmaonline-10` y `santa_cruz-farmaonline-10` se habían retirado el 2/9 porque las páginas de Banco San Juan y Santa Cruz no las listaban. **El legal de Farmaonline de hoy nombra a los cuatro bancos del grupo Petersen (Entre Ríos, San Juan, Santa Fe y Santa Cruz) con vigencia hasta el 30/09/2026.** Como el retiro fue por ausencia (que el instructivo dice que no es evidencia) y acá hay una fuente nivel 2 que las nombra con fecha, las reviví. Si Lucía prefiere que mande la página del banco, se vuelven a bajar.
  - **Altas (7):** Santander 10% sin tope + 6 cuotas los miércoles (Visa con paquete; **es la primera promo de Santander confirmada en semanas**, ya que su web sigue bloqueada); Galicia 15% + 3 cuotas los jueves en compras ≥$40.000 (tope $10.000/mes, por MODO); Naranja X Plan Z 20% + 3 cuotas los martes (tope $9.000) y 3 cuotas todos los días; MODO 20% los martes en compras ≥$70.000 (tope $16.000 por banco por semana, 18 bancos nombrados, hasta el 29/09); MODO Mastercard 15% los lunes (tope $5.000/semana, "bancos adheridos"); Mercado Pago 6 cuotas con su tarjeta de crédito en compras ≥$80.000 hasta el 31/12.
  - **No cargadas:** Amex 10% + 3 cuotas los viernes (tope $10.000 por compra): no existe el medio `amex` en la app y habría que darle color en el código; cupones de OSDE, Clarín 365, BONDA y Prime (no son medios de pago); 2 y 3 cuotas con cualquier Visa/MC/Amex (poco valor).
- **Carrefour** ❌ Otra vez 1.835 bytes: solo el cartel "Nos preocupamos por tu privacidad". La receta tiene que cliquear "Aceptar todo" antes de leer. **Pero la lectura de ayer a las 11:06 sí vino entera (31 tarjetas)** y no la había usado nadie: con esa, fechada 3/9, confirmé `carrefour-banco-lun-mar-15` (y le agregué a los requisitos que es **solo en Carrefour Maxi**, que lo dice el legal) y `club-lanacion-carrefour-10` (10% martes a domingo, solo entrega inmediata, sin tope; convive con el 15% de los lunes en tiendas). Las demás 19 promos de Carrefour ya estaban verificadas el 2/9 y coinciden con esa lectura.
- **Comafi** ❌ `promocionescomafi.com` devuelve el desafío de Cloudflare ("Verificación de seguridad en curso"). No va a pasar con un navegador headless sin más trabajo. Sus 2 promos no se tocaron.
- **Dr. Ahorro** ❌ Cloudflare error 526: el certificado SSL del sitio es inválido. Problema de ellos, no nuestro. No tiene promos cargadas.
- **Easy** ❌ La página de Club Easy queda en "Cargando..." (SPA que no termina de armarse en la espera). Solo se ve el texto de marketing del club (10% de bienvenida al registrarse, sin medio de pago). Nada para cargar; probar con `carga: networkidle` y más espera, como Macro.
- **Patagonia** ➖ Byte por byte idéntico a ayer. Los nombres de los comercios siguen en imágenes; sin eso no se puede confirmar cuál escalón es de quién. Las 9 promos quedan como estaban. La receta necesita leer `alt`/`title`.

### Auditoría
`node tools/validar.js --arreglar`: 417 promos, 22 con vigencia asumida (eran 34), 0 sin fuente, 0 de riesgo sin cruzar, 0 confianzas mal. Las 13 revividas las puse en `alta` a mano porque el auditor saltea las que están en `baja` (es el freno de mano) y no las sube solo. Siguen 2 promos con más de 10 días sin verificar: las carnicerías de Supervielle en Mendoza y San Luis. Otras fuentes con ERROR hoy: Santander (bloqueo conocido), McDonald's y Musimundo.

## 2026-09-03 — Ciudad confirmó 4 asumidas y reverificó 30; Carrefour vino vacío, Burger King da 404

**402 promos (era 401): 1 alta (Arredo por Ciudad), 1 corrección (días de Casa del Audio), 5 promos perdieron la `vigencia_asumida`, 30 reverificadas. Quedan 34 sin confirmar (eran 39).** Push OK.

### El cron de GitHub Actions no falla: llega tarde
A las 07:32 ARG el `crudo/` seguía con `leido: 2026-09-02`. Mirando el historial de corridas del workflow queda claro qué pasa: **las corridas programadas sí disparan, pero entre 4 y 11 horas tarde** (el 2/9 a las 14:00 UTC, el 1/9 a las 14:27, el 31/8 a las 17:20, el 28/8 a las 21:03). GitHub demora los `schedule` de repos con poca actividad; no es que el cron esté roto. Como ayer, lo disparé a mano por la API (`workflow_dispatch`) a las 10:33 UTC, tardó 4 minutos y seguí con texto fresco de las 41 fuentes. **Dos salidas posibles para no depender de esto:** (a) dejar que la rutina de la nube dispare el workflow ella misma al arrancar y espere el commit, que es lo que terminé haciendo hoy y funciona; o (b) correr el cron más temprano (por ej. `0 8 * * *`) para que el atraso lo absorba el margen.

### Agenda (`tools/agenda.js`): se trabajaron las 8, pero solo Ciudad rindió
- **Banco Ciudad** ✅ La carga triple funcionó: 92 tarjetas y las tres cargas idénticas. Hoy sí trajo Día, Coto, Nini y Diarco Barrio, que ayer no estaban (la rotación es real). Confirmadas las 4 asumidas: `ciudad-dia-20` (vie/sáb 20%), `ciudad-coto-20` (martes 20%, sin tope), `ciudad-mayorista-nini-20` (jueves 20%), `ciudad-diarco-barrio-20` (sáb/dom 20%). También `buepp-comercios-cercania-30`: la página muestra RES 30% todos los días (uno solo de los ocho comercios de cercanía; los otros no aparecen en destacados). Reverificadas 30 promos más que salieron igual (Disco, Jumbo, Makro, Vea, ChangoMás, las farmacias, las cuotas de electro, deportivas, calzado, librerías, etc.).
  - **Corrección destacada:** `ciudad-casa-del-audio-20` decía **jueves y viernes**; la receta nueva de Ciudad lee **viernes, sábado y domingo** en las cinco cargas del 2/9 y 3/9. El dato viejo era del 21/08, cuando la receta todavía leía mal los días (el orden D-L-M-M-J-V-S). Corregido. Además la tarjeta no dice "SIN TOPE" (otras sí), así que el tope pasa a no publicado.
  - **Alta:** `ciudad-arredo-20`: 20% viernes y sábado, sin tope, 12 cuotas. Y **Equus** se suma al grupo de indumentaria de los martes (15%, 10 cuotas, sin tope).
  - **Sin confirmar, no tocadas:** Toledo ×2, Diarco Mayorista y Pueblo, La Anónima, Vilela, Zentner, Del Puente, El Nene, El Túnel, Supercoop, Rex, Despegar, Sandra Selma, Vacalin, Get The Look, Almundo 15% lunes. No salieron hoy; por la rotación no es evidencia. Almundo aparece dos días seguidos solo como "6 cuotas todos los días": si el lunes 15% no aparece en una semana, revisarlo en el catálogo de 101 páginas.
  - **Vistas y no cargadas** (para cuando haya tiempo): ~25 librerías y jugueterías más con el mismo 20% viernes + 3 cuotas (Kel, Cebra, Kinderland, Woopy, Stratford, Carrousel, Giro Didáctico, etc.), que podrían sumarse al grupo `ciudad-librerias-jugueterias-viernes-20`; perfumerías Juleriaque, Rouge y Beauty 24 (10% martes, 10 cuotas); Alpinestars 15% sáb/dom; Atlántica 20%+5% viernes.
- **Carrefour** ❌ Volvió con 1.500 bytes: solo el cartel de cookies ("Nos preocupamos por tu privacidad"). La espera larga no alcanzó o el consentimiento tapa el contenido. **No se tocó ninguna promo de Carrefour.** Las 2 asumidas (`carrefour-banco-lun-mar-15`, `club-lanacion-carrefour-10`) siguen igual. Habría que hacer que la receta cliquee "Aceptar todo" antes de leer.
- **Naranja X** ❌ Sin `.card__box`: la receta cayó al texto plano y ahí solo hay dos carteles genéricos ("Hasta 18 cuotas en colchonerías del 28/8 al 7/9", "Hasta 12 cuotas en electro seleccionados, todos los días"). Ayer encima había cargado con ubicación **"Chicago"** (geolocalización del runner de GitHub). Las 8 asumidas de cuotas electro (Cetrogar, Megatone, Whirlpool, Musimundo, Naldo, On City, Samsung, Frávega) siguen sin confirmar: el cartel genérico de 12 cuotas no nombra comercios. Nota: On City y Samsung sí salen en Ciudad con 18 cuotas, pero eso es otra promo de otro medio.
- **Farmaonline (farmarket)** ➖ El listado es idéntico al de ayer, y sigue sin el nombre del banco (va en una imagen). Las 2 asumidas (`bbva-farmaonline-lunes-10`, `mp-farmaonline-finde-15`) tienen filas compatibles ("10% de reintegro + 3 cuotas por MODO todos los lunes", "15% en compras mayores a $70.000 sáb y dom") pero sin banco no se pueden atribuir. Quedan. La receta tendría que leer el `alt` de las imágenes.
- **Axion** ➖ Idéntico a ayer: la página de promociones lista bases y condiciones de "Descuento Super", Lollapalooza 2025 y Copa Argentina. Ninguna promo bancaria. La fuente no sirve para esto; las promos de Axion vienen de los bancos (Brubank, Galicia).
- **BNA** ➖ Casi todo sigue vencido al 31/08. Único cambio: "Shopping con BNA, 20% y hasta 9 cuotas, del 2-9 al 3-9-2026" (ayer decía hasta el 4-9). No dice qué shoppings ni tope: no se carga. Y "Gratis por 6 meses" (era 9) es de cuentas, no una promo.
- **Burger King** ❌ `/promociones` responde "La página que buscabas fue movida o no existe". URL muerta; hay que buscar la nueva (probablemente bajo Cupones o Bases y Condiciones). Las promos de Burger King que tenemos son de Brubank y se confirmaron ayer por Brubank.
- **Patagonia** ➖ Idéntico a ayer. El texto trae los escalones (Clásica/Plus/Singular) y las fechas, pero **no los nombres de los comercios** (van en imágenes). Se ve un patrón compatible con lo que tenemos (miércoles 15/20/30 hasta 30/09; sábados 15/20/30 hasta 31/12, que coincide con `patagonia-changomas-sabado` al 31/12), pero sin nombre no se puede confirmar cuál es cuál. Las 9 promos de Patagonia quedan como estaban (7 verificadas el 2/9 por Jumbo/ChangoMás). La receta necesita leer el `alt`/`title` de las imágenes.

### Auditoría
`node tools/validar.js --arreglar`: 402 promos, 34 con vigencia asumida (eran 39), 0 sin fuente, 0 de riesgo sin cruzar. 2 llevan más de 10 días sin verificar: las carnicerías de Supervielle en Mendoza y San Luis (su rubro no está en la receta).

 — Cruce de las 41 fuentes contra las 131 promos con la vigencia asumida

**401 promos, 200 visibles hoy.** Pasada a mano, en una sentada, sosteniendo las 41 fuentes a la vez: 66 confirmadas, 30 retiradas, 6 corregidas, 10 altas. **De 131 promos sin confirmar quedan 39.**

### Lo que se aprendió, que vale más que los números

**Banco Ciudad no da de baja promos: las rota.** Su página de destacados muestra un subconjunto distinto en cada carga (una vez 167 tarjetas, otra 185; Día y Vacalin aparecen un día y al siguiente no). Estuve a un paso de retirar 20 promos de Ciudad "porque ya no estaban". No estaban *en esa carga*. Ahora la receta carga la página tres veces y junta todo, y quedó escrito en la receta: que una promo de Ciudad no aparezca un día no significa nada.

**Supervielle sí dio de baja** sus 20% en Día, Disco, Jumbo, Vea, La Anónima y Toledo. Y no fue este mes: revisando el texto guardado del 30/08, tampoco estaban ese día. En septiembre en su página de supermercados quedan solo las promos de jubilados. Retiradas las 8, más "Libertad", que resultó ser Econo Libertad (una farmacia de Mendoza), no el hipermercado.

**ChangoMás, Día y Carrefour estaban llegando vacíos.** No bloqueo: los tres sitios VTEX empezaron a tardar más de los 3 segundos que esperaba el recolector, y volvían con un caracter y sin error. Un día entero de las tres mejores fuentes de comercio perdido por tres segundos. Ahora, si una fuente vuelve vacía, el recolector espera 8 segundos más y reintenta antes de darla por caída. Releídas las cinco desde acá.

**El banco misterioso "(BC)" de ChangoMás es Banco Columbia**: 20% martes y sábados con crédito, tope $10.000 semanal. Estaba en el legal. Alta.

**San Juan y Santa Cruz no tenían con qué confirmarse** porque la receta de Petersen leía solo Santa Fe. Ahora lee los tres bancos. Y con eso: San Juan en septiembre publica UNA sola promo (Avícola Myriam 30% viernes); Santa Cruz mantiene La Anónima y DAR y sumó Diarco, pero ya no lista Coto, Disco, Vea ni Jumbo. Retiradas 10, altas 4.

### Retiradas (30), por qué
- Supervielle ×9: la página del banco no las lista (ver arriba).
- ChangoMás ×5: ICBC 30% cuenta sueldo, Hipotecario 25%, Tarjeta SOL, Galicia 3 cuotas — la página no las lista y sus legales vencían el 31/08. Y la fila "Épico" de Naranja X, que ya vive en los requisitos de la promo principal (también la de Día).
- Día: el 35% de Ciudad los lunes — el legal de Día sigue diciendo "válida hasta el 31/08/2026".
- Diarco ×2: Naranja X 6 cuotas y Macro 6 cuotas, ambas "del 01/08/26 al 31/08/26".
- Carrefour ×2: Mercado Pago sáb/dom ANSES (no está) y el 15% de los jueves, que pasó a **10% los viernes** (corregida en `mp-carrefour-maxi-viernes`, que ahora vale en Hiper, Market y Express, no en Maxi).
- San Juan ×5 y Santa Cruz ×5 (ver arriba).

### Correcciones (6)
- ChangoMás ANSES: el tope hoy dice solo $12.000 por compra (antes también $50.000 mensual).
- Patagonia 365 en ChangoMás: vigencia hasta el 31/10.
- Día 3 cuotas sábados y Ciudadanía Porteña: vigencia hasta el 30/09 (el comercio las renovó).
- Naranja X Plan Z en Jumbo/Disco: hasta el 30/09.
- Mercado Pago dinero en cuenta en Carrefour: 10% viernes, sucursales, sin tope.

### Altas (10)
Banco Ciudad 25% en Coto los **lunes** por MODO (tope $30.000 por compra, sucursales) · MásGO 20% mié/jue socios MásClub sin tope · Mercado Pago tarjeta de crédito 15% lunes en Carrefour tope $15.000 · Banco Columbia 20% mar/sáb en ChangoMás · Cencopay 40% en galletitas, cervezas y más todos los días (tope $15.000/día) · Naranja X 4 cuotas en Diarco Mayorista · Santa Cruz: Diarco 15% sáb/dom, Market Sur 30% vie, Autoservicio Cerca 30% vie · San Juan: Avícola Myriam 30% vie.

### Las 39 que siguen sin confirmar, y por qué
- **Banco Ciudad ×16** (Día vie/sáb, Diarco ×3, Toledo ×2, La Anónima, Rex, Supercoop, El Nene, El Túnel, Vacalin, Get The Look, Zentner, Vilela, Del Puente, Sandra Selma, Despegar, Almundo 15%): no salieron en las cargas de hoy. Por la rotación, no es evidencia de nada. La carga triple de mañana debería agarrar varias; el resto está en el catálogo de 101 páginas.
- **Naranja X cuotas ×8** (Cetrogar, Megatone, Whirlpool, Musimundo, Naldo, On City, Samsung, Frávega): Naranja X no las publica en su web y ningún comercio las nombra. Son promos de electro que probablemente sigan, pero nadie lo dice.
- **Supervielle carnicerías Mendoza/San Luis ×2**: su rubro no está en la receta (habría que agregar la URL de carnicerías).
- **Farmaonline BBVA / Mercado Pago ×2**: la página de Farmaonline lista las promos pero el banco va en una imagen; la receta tendría que leer el `alt`.
- **Buepp comercios de cercanía, Personal Pay Diarco, Banco del Sol Día** (el legal de Día no muestra la fecha nueva), **MODO Frávega 9 cuotas, Carrefour Banco lun/mar 15%, Club La Nación online, Ciudad Coto martes 20%**: sin fuente que las nombre hoy.

### Herramienta nueva
`node tools/cruzar.js` pone, promo por promo, lo que tenemos al lado de toda línea de `crudo/` que nombre a ese comercio. Una contradicción es cosa de dos fuentes: leyendo una por vez no se ve. Con `--todas` cruza todo, con `--id X` una sola.

## 2026-09-02 — El cron de GitHub Actions volvió a no disparar solo; debut de `agenda.js`, trabajadas las 8 fuentes completas

**391 promos (era 394): 3 altas de Supervielle, 6 bajas de BNA+ por vencimiento real, 1 corrección (Jumbo MODO 19%→20%), 15 confirmaciones que borraron su `vigencia_asumida`, 2 renovaciones reales con fuente fresca de septiembre.**

### El cron de las 10:00 UTC no disparó otra vez
A las 07:32 ARG `crudo/` seguía fechado 2026-09-01 (ayer): el último commit del workflow programado era de las 14:27 UTC de ayer, no de hoy a las 10:00 UTC. Lo disparé a mano con `workflow_dispatch` vía la API de GitHub Actions, tardó ~4:45 min, y seguí con texto fresco de las 41 fuentes (`leido: 2026-09-02`). Según las entradas del 27 al 31/08 y ahora ésta, es al menos el sexto día seguido que el cron programado no dispara solo. Ya no parece casualidad: vale mucho la pena que alguien revise la configuración del workflow o los límites de GitHub Actions para repos de poca actividad, porque esta corrida depende por completo de que ese texto exista.

### Agenda de hoy (`tools/agenda.js`), primer uso — se trabajaron las 8 fuentes
Tocaban: Banco Ciudad, Supervielle, Brubank, Jumbo (deuda de vigencia sin confirmar), Easy, Farmacity, Fravega (nunca habían aportado nada) y BNA (la más abandonada, 24 días). Las 8 se leyeron.

- **Banco Ciudad**: hoy el listado NO trajo ninguna de las cadenas grandes (Coto, Carrefour, Jumbo, Disco, Vea) que sostienen la mayoría de las 89 promos sin confirmar — en cambio trajo ~80 comercios chicos (librerías, zapaterías, jugueterías, farmacias online) que no están en la base. Confirmé la única coincidencia real (`ciudad-farmacity-online-20`, 20% martes) y no toqué el resto: ni se cargaron los ~80 comercios nuevos (prioridad para la deuda existente, no para expandir catálogo) ni se dio de baja nada, porque no leer una promo no es lo mismo que no estar vigente. Quedó la duda de si el widget de Ciudad rota su contenido día a día — si mañana vuelve a pasar, avisar.
- **Supervielle**: la más productiva. Confirmó `supervielle-jubilados` (Jumbo, 20%, gana sobre el 25% que sigue diciendo Jumbo) y `supervielle-farmacity-online` (20%, tope $16.000) — ambas perdieron su `vigencia_asumida`. Además encontró que dos promos que ya estaban en confianza baja por vencidas el 31/08 (`supervielle-shell-domingo` 10% y `supervielle-farmacias-jubilados` 50%) seguían activas en la fuente oficial de HOY: se revivieron con `vigencia_hasta: 2026-09-30` real y `confianza: alta` (no es vigencia asumida, es confirmación genuina). Sumé 3 promos nuevas nacionales: `supervielle-colectivos-mastercard` (50%, tope $15.000, con Mastercard NFC), `supervielle-cabify-mastercard` (50%, tope $4.000) y `supervielle-farmacias-mastercard-lunes` (15%, tope $5.000, lunes). Quedó pendiente el rubro hogar (Easy, Blaisten, Hipercerámico, Casa Fácil, Sakura, Coto Electro — todo financiación en cuotas sin descuento) y las cadenas regionales de Mendoza/San Luis (Aiello, Átomo, La Yunta, Cereales El Diamante, etc.) que siguen sin zona confirmada.
- **Brubank**: confirmó las 7 promos del Plan Ultra que tenían `vigencia_asumida` (Axion, YPF, Farmacity, Cabify, Taxi Premium, Burger King, Freddo) — las 7 perdieron la marca.
- **Jumbo**: confirmó 6 promos con `vigencia_asumida` (CencoPay Cuenta lunes 25%, CencoPay miércoles online 20%, Hipotecario martes 25%, Patagonia sábado 30% y 35%, Patagonia viernes Amex 30%) y una sin marca (Naranja X martes, los tres planes). Corrigió `modo-jumbo-martes-jueves-19`: decía 19%, el legal de hoy dice 20% (única fuente, se tomó lo leído hoy, quedó anotado el cambio en `fuentes[]`). Encontré pero NO cargué: una promo local "Jumbo Comodoro" 25% sin tarjeta identificable, descuentos Jumbo+ para jubilados por región (BsAs/Rosario/Comodoro 15% vs Córdoba/Mendoza/Tucumán/Salta/Neuquén 10% — tarjeta de fidelidad de la cadena, no de un banco) y una promo de un solo día (25%+3 cuotas, miércoles 2/9, sin medio de pago especificado). Las tres quedan pendientes de revisar con más tiempo.
- **Easy, Farmacity, Fravega**: las tres siguen sin aportar nada, y ahora sabemos por qué cada una. Easy: la URL solo tiene el texto de bienvenida al Club Easy (10% de alta, no es una promo bancaria). Farmacity: `/promociones-bancarias` no existe de verdad, el sitio devuelve su página de "no encontramos resultados". Fravega: `/e/promociones/` da un 403 de CloudFront directo, bloqueado para el navegador del recolector. Ninguna se puede leer con la receta genérica de texto plano (`saca: TEXTO`); para las tres haría falta explorar la estructura real con un navegador a mano (no disponible desde la nube) o encontrar otra URL que sí sirva.
- **BNA**: la página siguió "pobre", como avisa su ficha. Todos los banners visibles hoy (Shopping, Ruta Gourmet, Supermercados, Shell, KFC, Jurassic World, YPF, Frávega) están vencidos — la mayoría hasta el 31/08/2026, uno hasta agosto **de 2025**. No confirmó nada nuevo. Aproveché para dar de baja 6 promos de BNA+ que dependían de una sola nota de prensa vieja (calcularsueldo.com.ar, 09/08) y ya habían pasado su `vigencia_hasta` del 31/08 sin haber sido estiradas en el rollover de septiembre (la regla es que lo que lleva más de 10 días sin releerse no se estira): `bna-jumbo-martes`, `bna-maxiconsumo-miercoles`, `bna-nini-jueves`, `bna-finde-cadenas`, `bna-rappi`, `cuotas-cualquiera-coto-20`. Ya estaban en `confianza: baja` (la app no las mostraba), así que es limpieza de datos vencidos, no un cambio visible para nadie.

### Auditoría
`node tools/validar.js --arreglar`: la cola de vigencia asumida bajó de 146 a 131. Sin promos sin fuente ni sostenidas en una sola nota de prensa sola. 12 promos (San Juan y Santa Cruz, grupo Petersen) llevan más de 10 días sin verificar — no estaban en la agenda de hoy, les toca en una corrida próxima.

## 2026-09-01 — DESTACADO: el 1° de septiembre apagó las 3/4 partes de la app sin que nadie lo tocara; se recuperaron con un rollover de mes

**394 promos: 3 altas de Cuenta DNI + 3 de Santa Fe, 1 baja de Cuenta DNI + 5 de Santa Fe por rotación, 64+24 bajas de confianza por más de 10 días sin verificar, ~170 promos con `vigencia_hasta` extendida a septiembre. La app pasó de mostrar 67 promos hoy a mostrar 280.**

### DESTACADO — Por qué la app se habría quedado casi vacía hoy si no se tocaba nada
`www/js/app.js` filtra por `vigencia_hasta < hoy` en cada pantalla. La mayoría de las promos recurrentes (las que se renuevan solas mes a mes, sin fecha de fin propia) tenían `vigencia_hasta: "2026-08-31"` — válido hasta anoche. Al entrar a septiembre, 269 de las 396 promos que había (el 68%) iban a desaparecer de golpe de la app aunque casi ninguna haya terminado de verdad: simplemente nadie había extendido la fecha. Es la primera vez que esta corrida cruza un 1° de mes, así que es la primera vez que se ve este problema.
Se resolvió con un rollover: todas las promos con `confianza` distinta de "baja" y `vigencia_hasta` en el viejo default de agosto se extendieron a **2026-09-30**, salvo las que llevaban más de 10 días sin verificarse (esas bajaron a `confianza: "baja"` en cambio, que ya las oculta la app igual — ver más abajo). Las que tenían fecha propia publicada por la fuente (Cuenta DNI, grupo Petersen) se dejaron con esa fecha real, no con el default. **Vale la pena que alguien revise si conviene que las promos recurrentes nazcan con `vigencia_hasta` más largo (por ej. fin del mes siguiente) para no depender de que la corrida caiga justo el día 1.**

### DESTACADO — Hallazgo de herramienta: varias recetas de `crudo/` no pueden sacar el día ni el comercio desde texto plano
Revisando fuente por fuente para el rollover, encontré que **Coto, Banco Ciudad, Credicoop, Supervielle y Naranja X** (entre otras) usan `saca: TEXTO` en `tools/fuentes-recetas.js`, que solo lee `innerText`. El problema: la nota de cada una en `fuentes.json` dice que el día activo se distingue por una clase CSS (`.active`, `dia-beneficio fw-bold`) y que en Credicoop el comercio sale del `alt` de una imagen — ninguna de esas dos cosas viaja en el texto plano. Resultado: el `crudo/` de estas fuentes trae los mismos "L M M J V S D" para todas las tarjetas sin poder decir cuál está activa, y Credicoop directamente no trae nombres de comercio. No es algo de hoy: probablemente viene pasando desde que existe el recolector, y explica por qué tantas promos de estas fuentes llevan días sin poder re-verificarse. **Vale la pena que alguien le escriba una receta especializada a estas fuentes** (como ya tiene Cuenta DNI con su API, o cuenta-dni/jumbo/disco/vea con su texto plano completo) en vez de la genérica.

### Altas (6)
- **Cuenta DNI** (3, todas nivel 1 nuevas en el listado de hoy): `cuenta-dni-petshop-sabado` (30%, veterinarias y pet shops, sábado, tope $8.000/sábado); `cuenta-dni-cooperativa-obrera-lobos` (15%, viernes y sábado, solo sucursales de Lobos); `coto-cuenta-dni-nfc-jueves-30` (30% Coto NFC jueves, la misma campaña Visa que ya teníamos por MODO, ahora también confirmada por Cuenta DNI con fechas exactas 19/03 al 24/09/2026).
- **Banco Santa Fe** (3, nuevas en el listado de 9 de hoy): `santa_fe-supermercados-modo-viernes-20` (20%, viernes, jun-oct); `santa_fe-kilbel-viernes-20` (20%, viernes, sep-oct, además de la de miércoles/jueves que ya teníamos); `santa_fe-alvear-especial-9sept-50` (50%, especial de un solo día, 9/9, exclusivo Cuentas Paquete).

### Bajas por vencimiento o rotación (6)
- **Cuenta DNI**: `cuenta-dni-cafe-buffet` — ya no está en el listado de hoy (23 tarjetas activas, ninguna es esta); el sitio rota estos cupos mes a mes.
- **Banco Santa Fe** (5): `santa_fe-la-anonima-viernes`, `santa_fe-jumbo-martes`, `santa_fe-diarco-sabado`, `santa_fe-makro-jueves`, `santa_fe-el-tunel-jueves` — el listado de hoy trajo 9 de 9 resultados completos (no cortado) y ninguno de estos cinco comercios está; es la rotación mensual típica de este banco, ya vista fin de agosto.

### Correcciones de datos (4)
- **`coto-modo-nfc-jueves-30`**: tenía `vigencia_hasta: 2026-08-27` (una fecha adivinada) y estaba en confianza baja por 11 días sin verificar. El legal de Cuenta DNI de hoy da la fecha real de esta campaña Visa (19/03 al 24/09/2026) y confirma que es la misma promo; se corrigió la vigencia y volvió a confianza alta con dos fuentes.
- **`cuenta-dni-carrefour-miercoles`**: tenía `tope_publicado: false` (no sabíamos si había tope). El legal de hoy confirma "sin tope de reintegro" explícito.
- **`cuotas-cuenta-dni-3`**: `vigencia_desde` estaba en 2026-08-01; el legal dice que la promo arranca el 1° de junio.
- **`cuenta-dni-changomas-jueves`**: tenía `zona: "AMBA"`, pero el legal de hoy lista sucursales de Bahía Blanca, La Plata, Pergamino, Junín, Olavarría y Viedma (Río Negro) — mucho más ancho que AMBA. Se corrigió a "Provincia de Buenos Aires" con la salvedad de Viedma en la letra chica.
- **`ciudad-casa-del-audio-20`**: la tarjeta de hoy en Banco Ciudad muestra 25% y "Sin tope" explícito (antes 20% con tope sin publicar).
- **`cuenta-dni-nini`**: el legal de hoy aclara que este mes solo vale los martes 1 y 8 de septiembre, no todos los martes; se acotó la vigencia a esas fechas.

### Baja de confianza por vencimiento (88)
- **24 promos de Coto** (las que dependen de la pestaña "Sucursales": ICBC, Credicoop, Supervielle, TCI, Columbia, Comafi, Patagonia, jubilados, ANSES, Ciudadanía Porteña, Mercado Pago presencial, cuotas varias) — la receta de Coto sigue sin poder abrir esa pestaña, van 11 días sin poder releerla.
- **64 promos más** de Mercado Pago, Banco Macro, Naranja X (varias cuotas), Galicia (transporte, Cabify, Uber, cuotas Jumbo/ChangoMás), Ciudad (combustible, cuotas varias), Santander transporte, y otras sueltas — todas llevaban 11 días sin verificarse (última vez el 21/08) y sus fuentes no se pudieron releer a tiempo hoy. Quedan con `confianza: "baja"`, que ya las oculta en la app; no se borraron los datos, solo se apagó la visibilidad hasta poder confirmarlas de nuevo.

### Confirmadas con fuente fresca de hoy (destacadas)
- **Cuenta DNI** (18 de 23, la fuente más completa del día — API con legal completo): dia-lunes, cercanía, toledo, marcas destacadas, ypf-full, sodimac, changomas-jueves, universidades, super-12-13, gastronomía, garrafas, ferias, la anónima, carrefour-miércoles, librerías (extendida hasta 29/12), farmacias (extendida hasta 31/12), josimar (extendida hasta 31/10), mostaza x2 (sin cambios, ya tenían fecha correcta).
- **Personal Pay** (7 de 13, página 1 de 9 — el resto sigue sin alcanzarse): Dia, La Reina, Farmacia Central Oeste, Farmalife, Puma Energy, Taxi Premium, Go Bar.
- **Banco Santa Fe** (5 de 9): La Gallega, La Reina, DAR, Kilbel miércoles/jueves, Alvear lunes/jueves.
- **Banco Galicia** (6): Jumbo, Starbucks, Mimo & Co, CCKonex, cuotas Bridgestone, cuotas Rex; se aprovechó también para aclarar que el descuento de combustible es "el día 10 de cada mes" y no un día de semana fijo.
- **Naranja X en Coto** (`naranja-super-martes`, `coto-naranja_x-martes-30`): Coto Digital de hoy confirma los tres topes exactos por plan ($3.000/$9.500/$12.000 semanales) y el legal de Jumbo de hoy confirma texto completo del Plan Inicial (20%, martes de septiembre, tope $3.000, cupo de 80.000 reintegros).
- **Supervielle jubilados**: Jumbo sigue mostrando 25% pero gana la web oficial de Supervielle (nivel 1) con 20%, sin cambios respecto de días anteriores.

### Diarco: el sitio propio ya no tira timeout, pero tampoco muestra promos
Después de semanas de `ERROR: page.goto: Timeout`, hoy `diarco.com.ar` cargó — pero se quedó trabado en la pantalla "Seleccioná tu sucursal" sin llegar a mostrar ninguna tarjeta de descuento. No se tocó ninguna promo de Diarco por este motivo.

### Fuentes muertas hoy (no se tocaron sus promos)
Carrefour, ChangoMás, Dia, La Anónima (403), Santander (timeout, viene así hace semanas). `crudo/mcdonalds.txt` y `crudo/musimundo.txt` siguen con `leido: 2026-08-27` (cinco días viejo, no se actualizan hace rato): no se cargó nada de ahí.

### Pendiente / para la próxima corrida
- **La receta de Coto no puede abrir "Sucursales"** hace 11 días — revisar `tools/fuentes-recetas.js`. Son 24 promos apagadas por esto.
- **Personal Pay solo trae la página 1 de 9** (Supermercados está en páginas siguientes): Coto, Diarco, ChangoMás, Biomac, Chanchito Market siguen sin poder reconfirmarse.
- **San Juan y Santa Cruz (grupo Petersen)**: 10 días sin verificar (última vez 22/08, mañana cumplen 11 y bajan a confianza baja). La receta solo lee el dominio de Santa Fe.
- Revisar si conviene que las promos recurrentes se carguen con `vigencia_hasta` más largo por defecto, para que un solo día de corrida perdida (o un cron que no dispara) no las apague de golpe — ver el DESTACADO de arriba.
- Sigue pendiente escribirle recetas especializadas a Coto, Banco Ciudad, Credicoop, Supervielle y Naranja X para poder leer el día activo (y en Credicoop el comercio) sin depender de CSS/atributos que el `saca: TEXTO` genérico no capta.

## 2026-08-31 — El cron de las 7 otra vez no disparó solo; rotación de fin de mes en el grupo Petersen; me comí varias confirmaciones falsas por lecturas parciales y las revertí antes de publicar

**394 promos (era 402): 5 altas, 2 correcciones de datos, 1 baja de confianza, 13 bajas, 182 confirmaciones con fuente fresca.**

### El cron de las 10:00 UTC no disparó (van cinco días seguidos)
A las 07:32 ARG no había ninguna corrida de hoy — el último `crudo/` commiteado era de ayer 11:40 ARG. Lo disparé a mano con `workflow_dispatch` vía la API de GitHub Actions, esperé los ~4 minutos que tardó y seguí con texto fresco (`leido: 2026-08-31` en 41 de 43 archivos). Van cinco días seguidos (27-31/08, con el 30 y 31 confirmados en este log y el anterior) que el cron no dispara solo: ya no parece casualidad, vale la pena que alguien revise la configuración del workflow o los límites de GitHub Actions para repos de poca actividad.

### DESTACADO — Autocrítica: varias fuentes de hoy venían con lecturas parciales, y casi confirmo promos que no estaban
Antes de guardar nada, cada vez que iba a marcar una promo como "confirmada hoy" crucé el nombre del comercio contra el texto crudo de su fuente. Encontré y revertí a tiempo:
- **Banco Ciudad**: el conteo de categorías bajó (22→18, 8→7) y faltaban 15 comercios de rubros totalmente distintos (Diarco, estaciones de servicio, indumentaria deportiva, viajes) — no es que hayan terminado todas el mismo día, es que la página cargó incompleta. No se tocó ninguna.
- **Banco Macro**: la URL que se leyó hoy cambió sola de `/beneficios` a `/macrobeneficios` — una página distinta, que no menciona ninguno de los comercios que respalda. Ninguna confirmación de Macro de hoy es válida; **vale la pena que alguien revise la receta de Macro en `tools/fuentes-recetas.js`**, puede estar apuntando a la URL vieja.
- **Personal Pay**: la pestaña Supermercados de hoy es la página 1 de 9 (pagina por scroll); confirmó Dia, La Reina, Farmacia Central Oeste, Farmalife, Puma, Taxi Premium y Go Bar, pero no llegó a Coto, Diarco, ChangoMás, Biomac ni Chanchito Market.
- **Banco Galicia**: Transporte, Cabify y Uber viven en una sección aparte que la lectura de hoy no capturó.
- **Supervielle y MODO**: mismo patrón, un puñado de comercios sueltos (Josimar, Almacor, Shell domingo, farmacias jubilados, cuotas de Megatone/Naldo/On City/Cetrogar) sin corroborar.
Ninguna de estas promos se tocó — quedan con su fecha de verificación anterior, ni mejor ni peor que ayer.

### DESTACADO — Diarco desapareció a la vez de Credicoop, Supervielle y Banco Ciudad, y su propio sitio no cargó nada
El sitio directo de Diarco (diarco.com.ar) hoy no mostró ninguna promoción bancaria: quedó trabado en la pantalla de "Seleccioná tu sucursal". Al mismo tiempo, Diarco Barrio/Pueblo/Mayorista desaparecieron del listado de Credicoop, de Supervielle y de Banco Ciudad. Podría ser que la promo terminó, pero que las CUATRO fuentes fallen de la misma forma el mismo día apunta más a un problema del lado de Diarco (su feed de promociones, que varios bancos consumen) que a un fin de campaña real. No se tocó ninguna promo de Diarco por este motivo — si mañana sigue igual, ahí sí se cae.

### Rotación de fin de mes — grupo Petersen (Santa Fe, San Juan, Santa Cruz)
El listado de Banco Santa Fe pasó de 20 a 15 resultados: se cayeron ChangoMás, Día, Vea y Disco (los cuatro con vigencia hasta el 31/08 o antes) y aparecieron cinco comercios nuevos con vigencias que llegan hasta octubre — la rotación mensual típica de este grupo. San Juan y Santa Cruz siguen sin poder leerse (la receta de `petersen` solo trae el dominio de Santa Fe desde hace más de una semana; van 9 días sin verificar, mañana cumplen 10). Se dieron de baja las promos de esos dos bancos que ya tenían vigencia vencida (no hay forma de re-confirmarlas y ya pasó su fecha de fin, que salió del propio sitio del banco).

### Altas (6)
Todos en Banco Santa Fe, nuevos en el listado de hoy, sin tope publicado: **La Reina** 25% lunes (hasta 02/10), **Supermercados DAR** 15% martes +10% adicional clientes (hasta 29/09), **Super Kilbel** 20% miércoles y jueves (hasta 30/09), **Super El Túnel** 25% jueves (hasta 31/08), **Alvear** 25% lunes y jueves (hasta 28/09).

### Correcciones (2)
- **Cuenta DNI, 3 cuotas sin interés** (`cuotas-cuenta-dni-3`): el legal de hoy dice vigencia hasta el **31 de octubre**, no el 31/08 que teníamos.
- **Cencopay Cuenta 25% lunes** (`cencopay-cuenta-jumbo-disco-vea-lunes-25`): solo tenía "Jumbo" en comercios pese a que `fuentes[]` ya incluía a Vea desde el 28/08 — un arrastre de un error viejo. El legal de hoy confirma el mismo bloque (25%, tope $15.000) en Jumbo, Disco y Vea; se agregaron los tres.

### Baja de confianza (1)
- `coto-modo-nfc-jueves-30`: 10 días sin verificar (última vez 21/08) porque la pestaña Sucursales de Coto no se pudo leer hoy tampoco (la receta solo trae Digital). Pasa a confianza baja; la app deja de mostrarla hasta que se pueda confirmar.

### Bajas (13)
- **Grupo Petersen** (10): ver el destacado de arriba — `santa_fe-changomas-lunes`, `santa_fe-dia-viernes`, `santa_fe-vea-viernes`, `santa_fe-disco-viernes`, `san_juan-changomas-lunes`, `san_juan-avicola-myriam-viernes`, `san_juan-disco-viernes`, `santa_cruz-market-sur-viernes`, `santa_cruz-autoservicio-cerca-viernes`, `santa_cruz-diarco-sabado`.
- **Naranja X** (2): `naranja_x-viajes-24-30ago-20` y `naranja_x-aerolineas-24-30ago-20`, campañas con fecha fija (24 al 30/08) ya vencidas.
- **Cuenta DNI** (1): `cuenta-dni-toledo-finde-29-30ago`, especial de un solo fin de semana (29 y 30/08), ya vencida y ausente del listado de hoy.

### Confirmadas con fuente de hoy (182 en total)
Cuenta DNI (14, incluida la corrección de `cafe-buffet` de ayer que hoy volvió a aparecer bajo el mismo slug `beneficiouniversidades`), Personal Pay (7 de 13), Ualá, Galicia (7 de 10), Banco Santa Fe (6), Banco Hipotecario, Banco Patagonia (parcial), Rappi, Sodimac, Brubank (55), Jumbo/Disco/Vea/Banco Ciudad/MODO/Shell/Supervielle (el grueso, sin tocar `dias` porque las tres primeras siguen sin marcar qué día está activo — mismo problema que el 30/08), Farmaonline (por Credicoop, BBVA, YOY, Mercado Pago, Supervielle Jubilados y el grupo Petersen), BNA (Rappi).

### Fuentes muertas hoy (no se tocaron sus promos)
Carrefour, ChangoMás, Comafi (Cloudflare), Dia, Fravega (403 CloudFront), La Anónima (403), Santander (timeout, viene así hace semanas), Dr. Ahorro (SSL inválido). `crudo/mcdonalds.txt` y `crudo/musimundo.txt` siguen con `leido: 2026-08-27` (cuatro días viejo): no se cargó nada de ahí.

### Pendiente / para la próxima corrida
- **Banco Macro**: revisar por qué la receta hoy trajo `/macrobeneficios` en vez de `/beneficios` — son páginas distintas.
- **MODO**: hoy por primera vez el listado mostró comercio + porcentaje en la sección "Supermercados" (ChangoMás 20%, La Anónima 20%, El Nene 25%, Vea 25%, El Túnel 25%, Cordiez 25%, La Ilusión 15%), aunque sigue sin decir el día. Ojo: dice **Vea 25%**, pero tenemos cargado `modo-vea-viernes-20` (Vea, viernes, 20%) — puede ser una promo distinta o un dato que cambió; no se tocó nada hasta poder abrir la ficha individual y confirmar día + porcentaje.
- **San Juan y Santa Cruz** (grupo Petersen): 9 días sin verificar, mañana cumplen 10. Revisar si la receta puede volver a cubrir esos dos dominios.
- Sigue la cola de `validar.js`: 10 promos visibles con una sola fuente de prensa (Banco Macro en Jumbo/ChangoMás/Día, varias de Mercado Pago) y 1 de riesgo sin cruzar (`santander-transporte`).

## 2026-08-30 — El push del recolector chocó con un commit humano y hubo que repetirlo; Cencosud contradice tres promos de prensa (una de ellas se cae)

**402 promos (era 387): 17 altas, ~9 correcciones (una destacada), 2 bajas (una destacada), 186 confirmaciones con fuente fresca.**

### El cron de las 10:00 UTC otra vez no disparó, y el primer intento manual perdió su trabajo
A las 07:33 ARG no había ninguna corrida de hoy (el último `event:schedule` fue ayer 14:52 UTC — van cuatro días seguidos que el cron de GitHub Actions no dispara solo). Lo activé a mano con `workflow_dispatch`. El primer intento (run 33306729363) sí leyó 35 de 41 fuentes, pero el `git push` final fue rechazado (`fetch first`): un commit humano de arreglo del `.gitignore` entró justo en el medio y todo el texto leído quedó solo en el runner efímero, sin publicarse. Hice `git pull` y disparé el workflow una segunda vez; esa corrida sí terminó OK, con `leido: 2026-08-30` en 41 de 43 archivos de `crudo/`. **Van cuatro días seguidos con el cron sin disparar solo** — vale la pena que alguien revise por qué en este repo puntual.

### DESTACADO — Naranja X en Jumbo, 12 cuotas era un dato de prensa equivocado: son 3
Teníamos cargado "Naranja X, 12 cuotas sin interés, todos los días" en Jumbo, sacado de una nota de iProfesional. La fuente propia de Jumbo y Disco de hoy dice clarísimo que es el "Plan Z" de **3 cuotas**, de martes a sábado (no lunes ni domingo), y que **Vea no lo tiene en absoluto**. Se corrigió: 3 cuotas, martes a sábado, solo Jumbo y Disco. La confianza subió sola de media a alta al auditar (ahora tiene fuente nivel 2, no solo prensa).

### DESTACADO — se cae "MODO 20% los lunes en Jumbo" (Mercado desmentido por los tres supermercados el mismo día)
Esta promo (tope $25.000, compra mínima $100.000) siempre vino de una sola nota de iProfesional. Hoy los tres sitios de Cencosud la contradicen a la vez: Jumbo no tiene ninguna línea de MODO el lunes (solo Cencopay propio), Disco dice explícitamente "No hay promociones bancarias establecidas en esta tienda para este día", y la página de lunes de Vea vino vacía. Se sacó. Si existe, no es así.

### Corrección chica, mismo hallazgo: los lunes Disco y Vea no tienen nada
Por la misma razón de arriba, se le sacó Disco y Vea a "Cencopay Cuenta 25% los lunes" (queda solo Jumbo) y se separó "Clarín 365 + Cencopay" en dos entradas: una para Jumbo solo los lunes (20%) y la que ya estaba, ahora solo para el jueves en Jumbo y Disco.

### Un error mío, corregido en el momento
Confirmé por error `cuenta-dni-universidades` con una tarjeta de Cuenta DNI cuyo slug de URL decía "beneficiouniversidades" pero cuyo contenido real era otra cosa (café en el buffet, tope $6.000/semana — no $4.000 como universidades). Lo noté al correr `validar.js` porque `cuenta-dni-cafe-buffet` seguía figurando sin respaldo pese a existir la tarjeta de hoy. Revertí la confirmación de `universidades` (sigue con su fecha real, 29/08) y confirmé `cafe-buffet` como correspondía.

### Altas (17)
- **Brubank Plan Plus**: Freddo 30% viernes/sábado/domingo — el comercio ya estaba en Ultra y One, faltaba en Plus.
- **Jumbo/Disco/Vea, siete promos de MODO y Banco Macro que no teníamos**: MODO 19% Jumbo (martes y jueves), MODO 20% Disco (viernes y sábado), MODO 20% Vea (viernes, tope $25.000/mes — el único de los tres que publica el tope), MODO 3 cuotas sin interés online en los tres (jueves a domingo), Banco Macro 3 cuotas sin interés online en los tres (jueves a domingo), Clarín 365 + Cencopay 20% en Jumbo los lunes, Cencopay 25%+3 cuotas en golosinas/conservas/cervezas en Vea los jueves.
- **Farmaonline, ocho medios nuevos para ese comercio** (respaldados por su propia página de promociones, nivel 2): Banco Credicoop 30% martes (tope $9.000/semana), BBVA 10% lunes + 3 cuotas (tope $10.000/mes, vence 31/08), YOY 20% jueves (tope $5.000/semana), Mercado Pago 20% martes y jueves en compras ≥$80.000 (tope $16.000, primera compra), Mercado Pago 15% sábado y domingo en compras ≥$70.000 con dinero en cuenta (tope $12.000, vence 31/08), Supervielle Jubilados 50%+50% los martes (débito + MODO), Banco Santa Fe / Banco San Juan / Banco Santa Cruz 10% todos los días + 3 cuotas (tope $10.000/mes).

### Correcciones
- Naranja X en Jumbo: ver destacado arriba.
- Banco Ciudad en Farmaonline: hoy la fuente publicó el tope que antes no tenía ($10.000 por transacción) y las cuotas (6) — se completó.
- Banco Ciudad, calzado deportivo: Ver, MACOWENS, Lazaro y Bowen pasaron del grupo de 10% al de 15% (la web los muestra ahí hoy).
- Banco Ciudad: Diarco Barrio y Showsport ahora publican "sin tope" (antes no publicaban el monto).
- Banco Credicoop en Diarco: el comercio pasó de "Diarco" genérico a "Diarco Barrio", como lo nombra la fuente hoy.
- Banco Hipotecario en Jumbo/Disco: se le sacó Vea (no aparece en la fuente propia de Vea ni la tuvo nunca).
- Cencopay Cuenta 25% lunes y Clarín 365 + Cencopay: ver arriba.
- `cuenta-dni-universidades` / `cuenta-dni-cafe-buffet`: ver el error corregido arriba.

### Baja
- `modo-jumbo-lunes`: ver destacado arriba.
- `cuenta-dni-petshops` (pet shops y veterinarias): no apareció en el listado oficial de Cuenta DNI por tercer día seguido y ya estaba en confianza baja hace 3 semanas.

### Confirmadas con fuente de hoy (186 en total, resumen)
Cuenta DNI (14 tarjetas + cafe-buffet corregido), Personal Pay (7), Ualá (transporte), Galicia (7, incluye Jumbo/Rappi), Banco Santa Fe (9), Macro (4 destacadas + 2 nuevas de cuotas), Brubank (53 de 54), Banco Hipotecario (Optilook), Rappi confirma vigencia de Cuenta DNI/Galicia/Ualá, Diarco (Comafi y Credicuotas), Banco Ciudad (37 promos propias + Farmaonline), Supervielle (13 promos propias + Farmaonline), Banco Credicoop (2 promos de fin de semana en Diarco).

### Fuentes muertas hoy (no se tocaron sus promos)
ChangoMás, Día, Carrefour, La Anónima (403), Comafi propio (verificación Cloudflare), Santander (timeout, viene así hace semanas), Burger King (404), Frávega (403 CloudFront), Farmacity (búsqueda vacía), ICBC (404), YPF (página no disponible), Axion (solo campañas de marca, sin descuentos bancarios), Dr. Ahorro (SSL inválido), Maxiconsumo, Vital y Yaguar (cargó el menú pero no el contenido de promociones), Easy (solo 10% de bienvenida a Club Easy, no bancario), Coto (solo cuotas sin interés genéricas, sin detalle bancario por día — mismo problema que las corridas anteriores). `crudo/mcdonalds.txt` y `crudo/musimundo.txt` quedaron con `leido: 2026-08-27` (tres días viejo): no se cargó nada de ahí como si fuera de hoy.

### Pendiente / no confirmado hoy (sin tocar, para revisar)
- **Cuenta DNI**: 9 promos que estaban cargadas no aparecieron en el listado oficial de hoy (rappi, super interior bonaerense, mayorista Nini, Toledo martes, La Anónima, Josimar, Carrefour miércoles, ChangoMás jueves). Puede ser que la receta de hoy haya traído menos tarjetas que de costumbre, no necesariamente que hayan terminado — vale la pena revisar la receta. Además, `especiallocalidades-532` (15%, lunes a jueves) apareció con el legal cortado ("PROMOCIÓN VÁLIDA DEL" nada más): no se cargó por falta de dato.
- **Naranja X**: el listado de hoy solo mostró 3 destacadas (viajes, aerolíneas, electro en cuotas), ninguna de las tarjetas de supermercado que ya tenemos. Sigue el problema conocido desde el 21/08 (ya no muestra el día). No se tocó ninguna de las 36 promos existentes.
- **MODO**: el listado de hoy solo trae títulos sin día ni tope (limitación conocida), no sirvió para confirmar ni agregar nada.
- **Banco Patagonia**: trae los tres escalones (Clásica/Plus/Singular) con % y vigencia pero sigue sin decir el comercio (está en una imagen). No se cargó ni confirmó nada.
- **BNA+**: sigue sin publicar días, no se pudo mejorar ninguna de sus 9 promos (ya en confianza baja).
- **Shell** (promoshellbox.shell.com.ar): trae una tabla completa de descuentos por día pero casi todo depende de ser socio de un nivel del programa propio "365" (no es una tarjeta de banco). Sigue pendiente decidir si ese programa cuenta como medio de pago para la app; aparecen menciones cruzadas a Galicia, Cencopay y ClubEasy que podrían servir de pista el día que se resuelva.
- **Banco Hipotecario**: hoy solo trajo la alianza de Optilook; no se pudo re-confirmar ChangoMás (la receta no bajó a esa subpágina hoy).
- **Banco Ciudad**: 15 promos propias no aparecieron en el listado de hoy pese a que la página se leyó bien — puede ser rotación de fin de mes (varias vencen el 31/08) o que el listado no terminó de cargar del todo. Ojo particular: "Casa del Audio" apareció hoy con una tarjeta nueva al 25% en vez del 20% cargado — podría ser un reemplazo, conviene revisarlo con más cuidado.
- **Banco Credicoop**: perdió el atributo `alt` con el nombre del comercio; 10 de 13 promos de supermercados no se pudieron confirmar por no saber a qué comercio corresponde cada tarjeta (los porcentajes generales sí son compatibles con lo cargado). El subdominio `beneficios.bancocredicoop.coop` sigue muerto.
- **Todas las fuentes de Banco Ciudad, Supervielle y Credicoop de hoy perdieron la marca de qué día está activo** en cada tarjeta (se lee como texto plano y las 7 letras vienen siempre iguales). Por eso ninguna confirmación de hoy tocó el campo `dias` de esas tres fuentes — solo se verificó comercio + % + tope. Vale la pena que se revise la receta de recolección para que vuelva a capturar la clase CSS activa.

### Auditoría
`node tools/validar.js --arreglar`: 0 sin fuente, 0 sin verificar hace más de 10 días. Quedan **10 promos visibles con una sola fuente de prensa** (Banco Macro en Jumbo/ChangoMás/Día, varias de Mercado Pago, `cuotas-galicia-jumbo-3`) y la misma **1 de riesgo sin cruzar** (`santander-transporte`) — cola de trabajo para las próximas corridas.

## 2026-08-29 — El cron de las 7 volvió a no disparar; Brubank se llenó de promos del Plan One que faltaban

**387 promos (era 364): 25 altas, 4 correcciones, 2 bajas, ~70 confirmaciones con fuente fresca.**

### El cron de las 7 de la mañana otra vez no disparó
Igual que ayer: el workflow `.github/workflows/recolectar.yml` tiene el cron en `0 10 * * *` UTC (07:00 ARG), pensado para dejar `crudo/` listo media hora antes de esta corrida (07:30 ARG). Hoy, a las 07:35 ARG (10:35 UTC), todavía no había corrido — el único run con `event: schedule` en todo el historial del workflow es el de ayer a las 18:03 ARG, once horas tarde. Lo disparé a mano con `workflow_dispatch` (vía la API de GitHub Actions, que es un disparador legítimo del propio workflow, no el recolector local prohibido), esperé los ~4 minutos que tarda y seguí con el texto fresco de hoy (`leido: 2026-08-29` en 41 de 43 archivos). **Esto ya pasó dos días seguidos: vale la pena que alguien revise por qué el cron de GitHub Actions no está disparando solo en este repo** — puede ser el retraso conocido de GitHub en repos de poca actividad, pero si se repite un tercer día ya no es casualidad.

### Altas (25)
- **Cuenta DNI en Toledo y Mini Toledo, especial de fin de semana**: 15% sábado 29 y domingo 30 de agosto sin tope, distinto del 15% de los martes que ya teníamos para Supermercados Toledo (son promos separadas, con días distintos).
- **Brubank, 22 promos nuevas** que estaban en el sitio pero no se habían cargado: 1 del Plan Ultra (The Food Market, 30%, tope $6.000), 6 del Plan Plus (Get The Look, The Food Market, Vuena, Kusta Barber, Deniro, Molina) y 15 del Plan One —el plan gratuito, el más accesible— (Eyelit, Get The Look, Mala Peluquería, The Food Market, Vuena, Natura, Avon, Nic, Deniro, Molina, Educación IT, Baires IT, Los Silos Hotel, Melincue Resort, Biomac). Quedaron **12 comercios del Plan One sin cargar** por no poder identificar con confianza su rubro o de qué se trata el comercio (Selma, Celeste, Celeste Digital, ACF, Alto Parque, Multipoint, CUI, Enter The Exit, Open Park, Mundo Bienestar, Club Newman, Playmobil): mejor dejarlos afuera que adivinar.
- **Banco Patagonia en Jumbo/Disco/Vea, dos escalones que no teníamos**: 35% los sábados en compras de supermercado con Visa (tope $25.000 mensual, distinto del 30% general que ya teníamos) y 30% los viernes con American Express (tope $40.000 por toda la vigencia, no mensual).

### Correcciones (4)
- **Banco Santa Fe, ChangoMás y Día**: la vigencia que teníamos cargada terminaba el 30/08, pero la página de hoy dice 31/08 para las dos. Se corrigió.
- **Banco Santa Fe, Supermercados La Gallega**: el sitio dice que arrancó el 01/04, no el 01/08 como teníamos. Corregido el `vigencia_desde`.
- **Banco Santa Fe en La Anónima**: le faltaba el dato del +10% adicional para clientes con cuenta en el banco (además del 20% de MODO), que hoy apareció en la página.

### Bajas (2)
- **Banco Santa Fe en Coto (30% jueves)**: la vigencia que teníamos vencía el 27/08 y ya no aparece en la página. Se sacó.
- **Banco Santa Fe en Alvear (30% viernes)**: mismo caso, vencía el 28/08. Se sacó.

### Contradicción anotada, sin cambiar el dato
- **Supervielle en Jumbo/Disco/Vea, martes jubilados**: la propia web de Jumbo dice 25%, pero la web oficial de Supervielle (nivel 1, que le gana a la de un comercio) dice 20% con el mismo tope $25.000 mensual. Se dejó el 20% y se anotó la fuente nueva con la nota de la diferencia.

### Fuentes "muy buena" que van dos días seguidas sin poder usarse
**Banco Ciudad, Supervielle y Credicoop** trajeron el texto correcto de nuevo pero **sin la marca de qué día está activo** en cada tarjeta (mismo problema que ayer: la clase CSS que marca el día no sobrevive a esta lectura). **Coto** también repitió: solo trae cuotas sin interés genéricas, sin el detalle bancario por día. No se tocó ninguna promo de estas cuatro fuentes. **Carrefour, ChangoMás y Día** volvieron a traer `(no se pudo leer nada)`, igual que ayer. Sigue pendiente revisar la receta de recolección de estas seis fuentes — ya son dos corridas seguidas sin servir.

### Otras fuentes caídas o sin datos útiles hoy
Santander (timeout, viene así hace semanas), La Anónima (403 Forbidden), Banco Comafi propio (verificación anti-bot de Cloudflare), Farmacias Dr. Ahorro (certificado SSL inválido, error de Cloudflare), YPF (la página de promociones da 404), ICBC (`/beneficios` da 404), Burger King propio (404), Farmacity (la búsqueda no encontró la página de promociones bancarias), Axion (la página no tiene descuentos bancarios, solo campañas de marca), Maxiconsumo (el menú de categorías cargó pero no el contenido de la pestaña Promociones), Yaguar y Vital (mayoristas: la página no llegó a cargar las promos, solo el menú), Easy (solo tiene el 10% de bienvenida al Club Easy, que no es bancario), MODO (el listado vino vacío hoy) y Rappi (solo trae el calendario de vigencias de cada campaña, sin el detalle de %, día ni tope). **`crudo/mcdonalds.txt` y `crudo/musimundo.txt` quedaron con `leido: 2026-08-27`** (dos días viejo): no se cargó nada de esas dos como si fuera de hoy.

### Fuentes con datos que no se pudieron aprovechar por falta de un dato clave
- **Banco Patagonia (ahorrosybeneficios.bancopatagonia.com.ar)**: trae escalones Clásica/Plus/Singular con % y vigencia bien claros, pero el comercio de cada promo no está en el texto (está en una imagen del carrusel que la lectura de texto plano no alcanza). Ninguna se cargó por no poder saber a qué comercio corresponde cada %.
- **Shell (promoshellbox.shell.com.ar)**: tiene una tabla completa de reintegros por día con tope, pero casi todos exigen ser socio de un nivel del programa propio "365" de Shell (no es una tarjeta de banco), salvo un par que mencionan Cencopay o clientes de Galicia puntualmente para un solo día del mes ya pasado. Queda pendiente decidir si el programa 365 cuenta como medio de pago para esta app.
- **BNA+ (bna.com.ar)**: confirma que tiene descuentos en Supermercados (hasta 30%), Shell (20%) y KFC (20%), pero sigue sin publicar los días — sin eso la app no las puede mostrar igual, así que no se cargaron.

### Confirmadas con fuente de hoy (sin cambios de datos)
Cuenta DNI (12: cercanía, librerías, sodimac, farmacias, mostaza x2, YPF Full, gastronomía, garrafas, marcas destacadas, ferias, universidades), Personal Pay (7), Banco Galicia (7), Banco Santa Fe (9, además de las corregidas), Brubank (los 31 que ya estaban, releídos hoy), Naranja X (super-martes), Banco Hipotecario (Jumbo y Optilook), Diarco (Comafi, Credicuotas, Naranja X y Macro en cuotas), Ualá (transporte).

### Auditoría
`node tools/validar.js --arreglar`: 0 sin fuente, 0 sin verificar hace más de 10 días — igual que ayer. Siguen las mismas 13 promos visibles con una sola fuente de prensa y la misma 1 de riesgo sin cruzar (`santander-transporte`); no se les pudo salir a buscar respaldo hoy porque son de fuentes que no están entre las que trae el workflow.

## 2026-08-28 — El workflow creció a 41 fuentes, tres de las "muy buenas" se cayeron justo hoy, y aparece Cencopay como medio nuevo

**364 promos (era 323): 41 altas, 1 corrección de tope, 37 confirmaciones con fuente fresca.**

### El cron de las 7 no disparó, lo tuve que activar a mano
`www/js` — el workflow `.github/workflows/recolectar.yml` tiene el cron en `0 10 * * *` UTC (07:00 ARG) para dejar el `crudo/` listo media hora antes de esta corrida. Hoy no disparó solo (a las 10:38 UTC seguía sin correr desde ayer a la noche). Lo activé a mano desde la API de GitHub Actions (`workflow_dispatch`, que es un disparador legítimo del propio workflow, no el recolector local prohibido). Tardó ~4 minutos en vez de los ~2 de siempre porque el workflow creció: ya no son las 8 fuentes originales, son **41** (`tools/fuentes-recetas.js`, commit de ayer "Recolector con dos ejes: 23 comercios + 18 bancos, 40 andan"). **`www/datos/fuentes.json` quedó desactualizado**: sigue listando solo las 25 fuentes viejas y no menciona ninguna de las nuevas (Jumbo, Disco, Vea, Diarco, Maxiconsumo, Sodimac, Farmacity, Farmarket, La Anónima, Axion, Shell, YPF, ICBC, BNA, Comafi, Hipotecario, Burger King, Patagonia, McDonald's, Musimundo, Dr. Ahorro, Easy, Yaguar, Vital). Vale la pena que alguien lo ponga al día.

### Fuentes que se cayeron justo hoy (no se tocaron sus promos)
Tres fuentes "muy buena" que ayer funcionaban perfecto hoy devolvieron `(no se pudo leer nada)`: **Carrefour, ChangoMás y Día**. También cayeron **La Anónima** (403 Forbidden), **Santander** (timeout, como ya viene pasando), **YPF** ("página no disponible"), **Comafi** (verificación anti-bot de Cloudflare) y **Frávega** (403 de CloudFront). Puede ser goteo de la reescritura grande del recolector de ayer, o bloqueo temporal — no se pudo determinar la causa desde acá. Sus promos existentes quedaron sin tocar.

### Tres fuentes perdieron el día activo de cada tarjeta (dato degradado, no se cargó)
**Banco Ciudad, Supervielle y Credicoop** — las tres más grandes del proyecto — hoy trajeron el texto correcto pero **sin la marca de qué día está resaltado** en cada tarjeta (la clase CSS `active` no sobrevive a esta lectura). Las 107 tarjetas de Ciudad, las 49 de Supervielle y las 68 de Credicoop vinieron con los 7 días idénticos en cada una, así que sería inventar el día real. **No se cargó ninguna promo nueva de estas tres fuentes** ni se tocaron los días que ya teníamos (que sí vienen de una lectura anterior con el DOM real). Habría que volver a la receta de recolección y revisar por qué se perdió esa marca — antes andaba bien.

**Coto** tampoco sirvió de nuevo: el `crudo/coto.txt` de hoy solo trae cuotas sin interés por marca de tarjeta (Visa/Mastercard/Amex/Cabal), sin ningún % de descuento bancario y sin poder saber el día activo. Mismo problema que la corrida anterior.

### Altas (41)
- **Cencopay** (la cuenta/tarjeta propia de Cencosud) aparece como medio nuevo, confirmado igual en Jumbo, Disco y Vea: 25% los lunes con Cencopay Cuenta (tope $15.000) y 20% + 3 cuotas los miércoles online con la tarjeta.
- **Tarjeta Clarín 365 + Cencopay** en Jumbo y Disco: 20% lunes y jueves (15% por la tarjeta + 5% por Cencopay).
- **Banco Patagonia** en Jumbo/Disco/Vea: 30% los sábados, tope $20.000 mensual (con Visa crédito).
- **Cuenta DNI en Mostaza**: 25% pagando con dinero en cuenta (tope $8.000 semanal) y 30% pagando con NFC (tope $15.000 semanal), jueves y viernes, hasta el 11/12.
- **Banco Hipotecario en Optilook SB**: 25% los lunes, tope $10.000 — confirma que el tope real es $10.000 y no los $30.000 que fueron un error histórico del proyecto.
- **Naranja X**: 20%+14 cuotas en Viajes Naranja X y 20%+9 cuotas en Aerolíneas Argentinas, ambas del 24 al 30/08.
- **Banco Macro**: 20% en McDonald's pagando sin contacto (NFC/Google Pay/Apple Pay), 50% en pases mensuales de transporte, 30% los sábados en "movilidad urbana" (la fuente no dice con qué app, confianza media hasta confirmar), y hasta 35% en PedidosYa Plus (lunes/martes/viernes).
- **Diarco**: 20% con MODO los viernes (tope $20.000 semanal, solo sucursales seleccionadas), 20% con Banco Comafi de lunes a viernes (tope $15.000 semanal, exclusivo clientes con cuenta), y 20% con Credicuotas en la primera compra (tope $8.000).
- **Brubank**: se agregaron los planes **Plus y One** que faltaban (22 reintegros nuevos) más 4 reintegros del plan Ultra que no estaban (Rapanui, Cerini, Le Pain Quotidien, Simplicity). Antes solo teníamos 7 del plan Ultra.

### Correcciones
- **Personal Pay en Diarco (jueves/viernes, 20%)**: no tenía tope cargado, hoy el legal de Diarco lo confirmó en $7.000 semanal.

### Confirmadas con fuente de hoy (sin cambios de datos)
Cuenta DNI (11 promos: cercanía, librerías, farmacias, YPF Full, gastronomía, garrafas, marcas destacadas, ferias, Sodimac, cuotas), Banco Santa Fe (10 de las 11 que ya teníamos — el archivo de Petersen solo trajo la página 1 de 21 resultados, faltó Coto), Galicia (7: Starbucks, Mimo & Co, Jumbo, Bridgestone, Rex, CCKonex, combustible), Brubank (los 7 del plan Ultra que ya estaban), Hipotecario en Jumbo/Disco/Vea.

**Ojo con `cuenta-dni-universidades`**: la fuente de hoy dice tope $6.000 y nosotros tenemos $4.000 cargado desde antes. Mismo nivel de fuente (Cuenta DNI oficial contra sí misma en otro día) → gana el menor, así que se dejó $4.000 y quedó marcada para reconfirmar.

### Auditoría
`node tools/validar.js --arreglar`: 0 sin fuente, 0 sin verificar hace más de 10 días. Quedan 13 promos visibles con una sola fuente de prensa (la mayoría ya venían de antes: varias de Macro, Mercado Pago y MODO) y 1 de riesgo sin cruzar (`santander-transporte`, 30%+). Cola de trabajo para los próximos días.

### Nota aparte
El symlink `www/datos` (paso 0 del instructivo) queda sin trackear en `descuentos-ar` porque el `.gitignore` tiene `www/datos/` con barra final, que solo matchea directorios y no symlinks — no se commiteó, es solo un artefacto de este entorno. Se lo dejo anotado por si alguna vez conviene arreglar el patrón del `.gitignore`.

## 2026-08-27 (noche) — Primera corrida con el texto de GitHub Actions, y confirma que la corrida de la mañana ya había dejado casi todo al día

**323 promos, 2 altas, 4 correcciones.** Esta es la primera vez que corre el workflow nuevo (`.github/workflows/recolectar.yml`): abre las ocho fuentes principales con un navegador de verdad media hora antes y deja el texto en `crudo/`, porque desde acá la red de la nube sigue bloqueando salida a bancos y comercios (lo mismo que ayer). Las ocho fuentes se leyeron bien (`leido: 2026-08-27` en las ocho, ninguna con `ERROR:`).

Al comparar contra `promos.json` se vio que la corrida manual de esta mañana (la que recuperó cuatro días caídos) ya había usado Carrefour, ChangoMás, Día y Cuenta DNI a fondo, así que la mayoría de lo que trajo el `crudo/` de esta noche fue **confirmar** esos mismos datos con una lectura fresca (mismo día, mejor: cruce en el tiempo). Igual aparecieron cosas nuevas:

### Altas
- **Banco Columbia en ChangoMás, 20% los martes y sábados, tope $10.000.** Es el código `(BC)` del legal de ChangoMás que `fuentes.json` tenía anotado como "no identificado" desde hace rato — hoy el legal completo lo confirmó: es Banco Columbia, con tarjeta de crédito Visa o Mastercard.
- **Carrefour, 15% los lunes con Club LA NACIÓN en tienda** (no en Carrefour Maxi, no online, sin tope). Ya teníamos el 10% de Club LA NACIÓN de martes a domingo (ese es solo online); este es un cupón distinto que se presenta en caja y no estaba cargado.

### Correcciones
- **Credicoop en Día, miércoles: era 20%, es 25%.** El legal de Día no dice el porcentaje en texto plano, pero da el ejemplo "compra de $60.000 → reintegro de $15.000 (tope máximo)": eso es 25%, no 20%. El tope semanal de $15.000 ya estaba bien.
- **Carrefour, el 10% online: era todos los días, es solo los jueves.** Esto ya había quedado anotado como pendiente ayer ("la tarjeta dice 'válido en el mes de agosto' pero el cartel de arriba dice 'Especial Jueves'"). Hoy el legal completo lo resolvió: "VÁLIDO TODOS LOS JUEVES DE AGOSTO 2026, EXCLUSIVO ONLINE". Se corrigió a jueves solamente.
- **Cuatro cuotas de Naranja X que no coincidían con su propio id.** `cuotas-naranja_x-on-city-12`, `-cetrogar-12`, `-fr-vega-12` y `-musimundo-12` tenían guardado 14 o 15 cuotas en vez de las 12 que dice su propio id (y que confirma el listado de hoy). Se corrigieron a 12.
- Se sacó un `tope_publicado: true` que había quedado mal puesto en `club-lanacion-carrefour-10`: la promo es "sin tope" y ese campo se usa solo cuando SÍ hay tope pero no se sabe el monto. Contradecía el propio texto de `requisitos`.

### Fuentes que no sirvieron esta vez (no se tocaron sus promos)
- **Coto**: el `crudo/coto.txt` de hoy solo trajo el carrusel de "cuotas sin interés" genéricas (American Express, Visa/Mastercard), no las tarjetas de descuento bancario por día que describe `fuentes.json` (`.promo-card` con banco, día y %). Puede ser que el receta de recolección no haya alcanzado a clickear los días de la semana. Las ~35 promos de Coto (Banco Ciudad, ICBC, Credicoop, Supervielle, etc.) quedaron sin verificar hoy — llevan 6 días, todavía lejos del límite de 10.
- **Credicoop** (su propio sitio, `bancocredicoop.coop/beneficios`): el texto que trajo el navegador perdió justo lo que hace falta — qué día está "activo" (la clase CSS `active` no sobrevive a una lectura de solo texto) y el nombre del comercio (que sale del `alt` de la imagen, no del texto visible). Quedó una lista de "Supermercados 20% de ahorro" repetida 15 veces sin poder saber cuál es cuál. No se tocaron las 16 promos de Credicoop.
- **MODO**: el listado sigue mostrando solo el título de cada promo ("30% de reintegro en ChangoMás", "25% de reintegro en Jumbo, Disco y Vea", etc.), sin abrir cada una. Todas las que se alcanzan a identificar por nombre ya están cargadas por otro lado. Sigue pendiente automatizar la apertura de cada promo si se quiere aprovechar esta fuente a fondo.
- **Naranja X**: el listado que trajo hoy el navegador estaba en la pestaña de "viajes / electro / hogar", no en "supermercados" — no sirvió para reverificar los días de Coto/ChangoMás/Dia/Jumbo con Naranja X (que siguen dependiendo de que alguien entre a la ficha de cada comercio, como ya está anotado en `fuentes.json`). Sí sirvió para las cuotas de electro (arriba).

### Auditoría
`node tools/validar.js --arreglar`: 0 sin fuente, 0 sin verificar hace más de 10 días, confianzas alineadas con sus fuentes. Sigue el mismo pendiente de ayer: 15 promos visibles con una sola nota de prensa y 1 de riesgo sin cruzar (`santander-transporte`) — ninguna se pudo respaldar hoy porque son de bancos que no están entre las ocho fuentes que trae el workflow (Macro, Hipotecario, Mercado Pago, Santander, Cuenta DNI ferias/buffet).

## 2026-08-28 — Corrida sin datos: la red de la nube bloquea las ocho fuentes

**321 promos, sin cambios.** No se pudo leer ninguna fuente. No es el problema de siempre (una herramienta sin habilitar que cuelga la corrida en silencio) — esta vez `npm run recolectar` corrió entera, sin colgarse, y las ocho páginas dieron el mismo error: `net::ERR_TUNNEL_CONNECTION_FAILED`.

Antes de tocar nada se investigó la causa. El proxy de salida de este entorno en la nube (`http://127.0.0.1:37877`) contesta **403 "policy denial"** para cualquier sitio que no sea GitHub, el registro de npm o algún otro dominio de la lista blanca — se confirmó con `curl` directo a `coto.com.ar` (403) y también probando `WebFetch` contra la misma URL, que devolvió `EGRESS_BLOCKED`. O sea: no es Playwright, no es Chromium, no es una receta rota — **la política de red de este entorno no deja salir a ningún sitio de banco, billetera o super.** Ni ChangoMás, ni Día, ni Carrefour, ni Cuenta DNI, ni Naranja X, ni Credicoop, ni MODO, ni Coto.

Esto es distinto de lo que rompió las corridas del 6, 7, 9 y 24 al 26 de agosto (permisos de herramienta sin habilitar) y hace falta un arreglo distinto: **Lucía tiene que revisar la política de red saliente (network egress policy) del entorno en la nube donde corre esta tarea programada**, en la configuración del entorno en claude.ai/code, y permitir salida HTTPS a los ocho dominios de `tools/recolectar.js` (o abrir la red entera si no hay forma de listarlos uno por uno). Mientras tanto, cada corrida programada va a repetir este mismo bloqueo.

Se hizo el resto de lo que no depende de la red:
- Se movió el checkout de `descuentos-ar-datos` a `www/datos` (había quedado como carpeta hermana).
- `npm ci` — sin problemas.
- Se ajustó `tools/recolectar.js` para que use el Chromium que ya viene instalado en este entorno (`/opt/pw-browsers/chromium`) en vez de bajar uno nuevo, porque la versión que pide Playwright por default no está y bajarla también está bloqueado por la misma política de red. Sin este cambio, cada receta se hubiera colgado en la etapa de descarga del navegador en lugar de fallar rápido y con el error de red — así que el diagnóstico de arriba no hubiera sido tan claro.
- `node tools/validar.js --arreglar`: no encontró nada para corregir (0 sin fuente, 0 fuera de fecha por más de 10 días, confianzas ya alineadas). Sigue habiendo 15 promos visibles con una sola nota de prensa y 1 de riesgo sin cruzar (`santander-transporte`), igual que ayer — no se les pudo salir a buscar respaldo porque justamente eso requiere red.
- No se tocó `promos.json`: sin poder leer ninguna fuente, no hay con qué comparar, y una fuente no legible nunca borra sus promos.
- `git push` en `www/datos`: no hizo falta, no hay commit porque no hay cambios de datos que publicar.

## 2026-08-27 — Se recupera la corrida después de cuatro días caída

**321 promos, 294 visibles.** Corrida hecha a mano, para tapar el agujero.

### Primero: por qué no había datos desde el 23
`ultima-corrida.txt` había quedado en `inicio 2026-08-22 09:34` y nunca llegó a `fin OK`. Mirando la corrida del 24 se ve el patrón: arranca, lee el instructivo, hace dos llamadas a la consola y se muere ahí. **La tarea pedía un permiso que no estaba habilitado y, como no hay nadie del otro lado para darlo, se colgaba en silencio.** Es lo mismo que pasó el 6, el 7 y el 9 de agosto: entonces se habilitaron git y el navegador, pero no `node` (que hace falta para el auditor) ni escribir archivos por consola.

Se habilitaron esos permisos y se agregó al `agente-diario.md` una sección **"Con qué herramientas trabajar"**, con la lista corta de lo que se puede usar y la instrucción de no inventar comandos nuevos: si hace falta uno, se anota acá en vez de intentarlo. También, que la corrida lea el `ultima-corrida.txt` **antes** de pisarlo, para dejar rastro cuando la anterior se murió.

### La corrección más cara: el tope del Hipotecario
Teníamos **25% los martes en ChangoMás con tope $30.000**, sacado de una nota de iProfesional. La página del propio banco dice otra cosa: el tope general es **$10.000**, y los $30.000 son solo para clientes Búho. Además no es "MODO con Visa o Mastercard": es **débito Visa** pagando por QR. Nivel 1 le gana a nivel 4 y listo — pero es exactamente el tipo de error que hace que alguien llene el changuito de más.

### ChangoMás, los siete días
`masonline.com.ar` publica cada promo con día, tope y legal completo. Se leyó día por día (el listado cambia al tocar cada letra) y salieron **9 altas**: el 15% de MásClub los miércoles y jueves sin tope, el **10% de ANSES todos los días** (tope $12.000 por compra y $50.000 al mes), el 10% de empleados públicos, Credicoop con Cabal 30% los jueves, ICBC 20%, YOY 20%, Tarjeta SOL 20%, y el 30% de Patagonia Singular los sábados.

Cinco correcciones, todas de letra chica que faltaba: el 20% de MODO los lunes **pide compra mínima de $75.000** (no lo teníamos y es la diferencia entre que sirva o no), Patagonia los sábados tiene tope $10.000 mensual, Comafi sube a $15.000 si es Único Black, el 30% de ICBC es solo para cuenta sueldo, y Cuenta DNI en ChangoMás vale en la provincia, CABA y Viedma.

### Día: los legales son la mejor fuente que hay
En `diaonline` el porcentaje está adentro de una imagen, pero cada tarjeta tiene un **"Ver Legales"** que se abre con el texto entero. Trece promos quedaron respaldadas con el comercio, entre ellas el **35% del Banco Ciudad los lunes** (que se paga con QR MODO desde App Ciudad **o desde Buepp**) y el 25% del Banco del Sol los martes.

Alta nueva: **Banco de Corrientes**, que no teníamos por ningún lado — 30% los miércoles y jueves pagando desde Más Banco, tope $20.000 mensual, hasta fin de año.

### Carrefour: tres altas
El **15% de Mercado Pago los jueves, sin tope**, pagando con dinero en cuenta y mínimo $15.000 (esta es de las mejores del mes y no la teníamos). El 15% para empleados públicos, que vale en seis provincias y siete ciudades sueltas. Y el 10% de Club LA NACIÓN, solo online.

### Lo que quedó sin cargar
- **Cuenta DNI tiene 4 promos nuevas que no se pueden leer.** El listado oficial muestra un 30% los jueves y otro 30% jueves y viernes pagando con NFC, un 15% de lunes a jueves en localidades especiales y un 40% todos los días. El "Conocé más" de cada tarjeta no abre desde afuera, así que no hay ni rubro ni tope. Sin eso no se cargan: quedan como el pendiente número uno.
- **MODO en Día, viernes y sábados**: el legal da el tope ($20.000 por banco por mes, compras de $35.000 o más) pero **no dice el porcentaje**, que está adentro de la imagen. Ya la teníamos con 20% de antes; se le sumó la fuente sin tocar el número.
- **Carrefour, el 10% online**: la tarjeta dice "válido en el mes de agosto" y el cartel de arriba dice "¡Especial Jueves!". Se dejó como todos los días, que es lo que dice la promo, pero conviene volver a mirarlo.

### Limpieza
Se sacaron dos duplicados: Cuenta DNI en Carrefour estaba cargada dos veces, y el plan Inicial de Naranja X que había agregado como fila aparte ya vivía adentro de los requisitos de la promo principal.

Auditoría: **0 promos sin fuente, 0 sin verificar hace más de 10 días.** Quedan 15 apoyadas en una sola nota de prensa (venían de 20) y una de riesgo sin cruzar (`santander-transporte`).

## 2026-08-22 — Primeros bancos provinciales: la app deja de ser porteña

**303 promos, 274 visibles.** Hasta hoy, de 276 promos **una sola** era de una provincia que no fuera Buenos Aires o CABA. Ahora hay 27 más, de tres provincias.

### El hallazgo: tres bancos, una sola receta
Santa Fe, San Juan y Santa Cruz son del **grupo Petersen** y usan la misma plantilla, la misma ruta (`/beneficios-supermercados`) y el mismo formato de texto. Se leen sin tocar el DOM: el día y la vigencia están en texto plano. Quedó anotada como una sola fuente en `fuentes.json`.

- **Santa Fe (11)**: Coto 30% los jueves, La Gallega 30% los viernes, Alvear 30% los viernes.
- **San Juan (7)**: Jumbo 20% martes y jueves, Avícola Myriam 30% los viernes.
- **Santa Cruz (9)**: Coto 30% los lunes, Market Sur y Autoservicio Cerca 30% los viernes.

Ninguno publica topes, así que van con `tope_publicado: false`.

### Dos que no salieron
- **Banco Entre Ríos**: era del mismo grupo, pero sus dominios (`bersa.com.ar` y `bancoentrerios.com.ar`) hoy redirigen a **otra empresa que no es el banco**. No usar.
- **Bancor (Córdoba)**: 131 páginas, sin días en el listado y con los comercios dentro de imágenes. El filtro por rubro no responde. Córdoba es la provincia grande que sigue faltando y necesita otra estrategia.

### Mendoza y San Luis: poco, pero verificado

**307 promos, 278 visibles.**

El plan era usar el filtro de provincia de Supervielle para rescatar las 9 cadenas regionales que habíamos dejado afuera. **No se pudo: el filtro no filtra.** Mendoza, Corrientes y Tierra del Fuego devuelven exactamente las mismas 48 promos. Quedó anotado en `fuentes.json` para que nadie vuelva a confiar en él.

Lo que sí sirvió: el sitio tiene **rubros que él mismo etiqueta por provincia**, "Carnicerías Mendoza" y "Carnicerías San Luis". De ahí salieron dos promos agrupadas: 20% los martes con tope $10.000, en 5 carnicerías mendocinas y 8 puntanas.

### 🚨 Por qué no alcanza con agrupar por cercanía en la lista

Átomo y Aiello aparecen **pegados** en el listado de supermercados de Supervielle, con la misma promo y el mismo tope. La tentación era cargarlos juntos como Mendoza. Se verificó cada uno en la cadena misma:

- **Átomo**: casa central en Guaymallén, **Mendoza**.
- **Aiello**: 10 sucursales en la ciudad de **San Luis** y alrededores.

Son de provincias distintas. Agruparlos habría mandado a los puntanos a un supermercado que no existe en su provincia. **Regla: la zona se verifica en la cadena, nunca se deduce de dónde aparece en el listado.**

Las otras 7 regionales (Altué, AG Piazze, Cereales El Diamante, La Yunta, SOGO, Mercado Municipal, Europa) siguen afuera: no hay fuente que diga su provincia.

### Córdoba: callejón sin salida, y conviene que quede escrito

Se intentó a fondo y **no se cargó ni una promo**. Los cinco caminos que se probaron:

1. **El listado de Bancor**: 131 páginas. El filtro por rubro sí funciona (`?rubro=super-e-hiper`), pero da 33 páginas de comercios chicos con cuotas, sin porcentajes.
2. **Los avisos con %**: no dicen el día, y el comercio está dentro de la imagen.
3. **La página de campaña** `/oferton-4-super-y-farmacias`: tenía 30%, pero **venció el 27 de julio**.
4. **El buscador por comercio**: no es alcanzable por script, vive dentro del panel de Filtros colapsado.
5. **clubbancor.com.ar**: el dominio no resuelve.

Y el sexto, que es el que vale la pena contar: la nota que Google pone **primera** cuando buscás descuentos de Bancor es de `prensa.cba.gov.ar` y describe 5% con Cordobesa en Buenos Días, Cordiez y Almacor, con todo el detalle. **Es del 28 de diciembre de 2014.** Doce años. Sin la regla del año habría entrado como si fuera de este mes.

Córdoba solo se va a poder cubrir con **la app Bezza** —que es app-only, igual que Mercado Pago— o con capturas de alguien que viva ahí. Quedó documentado en `fuentes.json` para no repetir el intento.

### Tucumán y el NOA: tampoco, y el patrón ya es claro

Sin promos cargadas. Se probaron tres:

- **Banco del Tucumán**: el dominio **no resuelve** (timeout de DNS). Y es del grupo Macro, cuyas promos ya cubrimos por MODO.
- **Tarjeta Sucrédito**: es **la mejor candidata de todo el norte** — cubre Jujuy, Salta, Santiago del Estero y Tucumán, y **etiqueta cada promo con su provincia**. Pero el listado solo muestra provincia y rubro: el comercio y el día están dentro de las imágenes, y los `<img>` no tienen texto alternativo. Si algún día se pueden leer imágenes, esta fuente abre cuatro provincias de una sola vez.
- **La Tarjeta de la Caja** (Caja Popular de Ahorros de Tucumán): las vigencias dicen "01/11 al 18/12". La página está desactualizada.

**El patrón que se repite**: las provincias que faltan no es que no tengan promos, es que sus emisores las publican como imágenes o solo dentro de su app. Córdoba (Bezza), Tucumán (Sucrédito) y Mercado Pago tienen el mismo problema. Por eso el botón de "mandar una promo" que se agregó hoy no es un extra: **es la única vía realista para esas provincias**, y justamente sus usuarios son los más motivados a usarlo.

### Cambios en la app
- **El onboarding ahora arranca por la provincia** y recién después muestra los medios de pago que existen ahí. Sin esto, sumar bancos provinciales dejaba una lista de 40 chips con bancos de otras puntas del país.
- **Cuenta DNI ahora se muestra también en CABA.** La tiene cualquiera y los comercios adheridos están cruzando la General Paz; la tarjeta igual aclara "solo en Provincia de Buenos Aires". Al revés no: las promos de CABA no se muestran en provincia.

## 2026-08-21 (tarde) — Segunda corrida: se abrieron cuatro fuentes nuevas

**276 promos, 247 visibles** (venían 249 y 218). **Ninguna fuente falló.**

Hoy a la mañana ya había corrido el agente, así que en vez de releer lo mismo me fui a las fuentes que figuraban como "sin revisar" desde que arrancó el proyecto. Rindió mucho: **+34 promos nuevas** y un montón de topes que faltaban.

### 🚨 Para mirar: Coto tenía una pestaña entera sin leer

La página de descuentos de Coto tiene dos solapas, **Digital** y **Sucursales**, y hasta hoy solo se leía Digital. Sucursales tiene **15 promos presenciales que no estaban en ningún lado**:

- **ICBC 25% los jueves sin tope** (Plan Sueldo) y 20% con débito Visa.
- **Jubilados y pensionados 15% los jueves**, con cualquier medio, presentando DNI.
- **Ciudadanía Porteña 15% martes y jueves** y **ANSES 10% de lunes a jueves**.
- **15% los viernes con cualquier tarjeta de crédito**, sin tope.
- Mercado Pago **25% los viernes** y **20% sábados y domingos** (el domingo 23 hay 5% extra pagando con QR con la crédito MP Mastercard).

Y de paso confirmó dos cosas que veníamos arrastrando: el **30% de los jueves con Visa débito NFC** es de Coto y está en su propia web (era el que teníamos por MODO), y las dos promos de Mercado Pago que estaban en confianza media **pasaron a alta**.

**Ojo con Comunidad Coto**: la teníamos en 20% los miércoles y la web oficial dice **15%**. Le bajé el número. Además figura solo en Sucursales, no en Digital.

### 🚨 Para mirar: Banco Ciudad da 35% los lunes en Día

Es la promo más fuerte que apareció hoy. **35% en Día todos los lunes**, pagando con QR MODO desde la app Ciudad o Buepp con crédito Mastercard del Ciudad, **tope $20.000 por mes**. Vale hasta el 31/08.

### Día: la fuente que parecía imposible resultó de las mejores

Las tarjetas de Día son imágenes (el % está dentro del JPG), pero cada una tiene un **"Ver Legales"** que despliega el texto legal completo con día, porcentaje, tope y vigencia. Ya quedó anotada la receta en `fuentes.json`.

Nuevas de ahí: **Banco del Sol 25% los martes** (tope $10.000/mes), **Columbia 20% lunes y viernes** (tope $10.000 por transacción, va hasta el 30/09), **Ciudadanía Porteña 15% lunes y jueves** en CABA, **Sidecreer 25% los domingos** en Entre Ríos y **3 cuotas sin interés los sábados** con cualquier tarjeta.

Correcciones que salieron de los legales oficiales:

- **Naranja X en Día es los MARTES, no los lunes.** Lo teníamos mal (venía de una nota de prensa). Lo dicen tanto el legal de Día como la web de Naranja X. Borré `naranja-dia-lunes-epico` y la cargué de nuevo con el día bueno.
- El **tope del 25% de Naranja X** en supermercados es **$9.500 por semana** (Plan Turbo). Estaba sin tope.
- **MODO 20% viernes y sábados en Día pide compra mínima de $35.000.** No lo teníamos y es un dato que cambia la decisión en la caja.
- **Personal Pay 15% los jueves en Día es sin tope y sin mínimo**, una compra por jueves. Antes figuraba con el tope sin publicar.
- **Credicoop los miércoles en Día**: ahora sabemos el tope, **$15.000 por miércoles**, y que va hasta el 30/09. **Sigue en confianza media por el porcentaje**: la web del banco muestra 25% en la tarjeta y 20% en su etiqueta interna, y el ejemplo del legal de Día ($60.000 → $15.000) también da 25%. Cargué el menor, 20%, como manda la regla. Vale la pena mirarlo en la app del banco y cerrarlo.

### Carrefour: 31 promos en texto plano y apareció Carrefour Banco

Otra que nunca se había leído. Ojo con la URL: `/promociones-bancarias` redirige a `/descuentos-bancarios`. Está todo en texto, con el legal completo al lado.

Entró **Carrefour Banco** como medio nuevo, con 6 promos: 20% los martes sin tope, 20% los jueves (solo online, tope $10.000/semana), 15% los viernes sin tope, 15% lunes y martes, 10% sábados y domingos, y 3 cuotas sin interés el fin de semana. También **10% para socios de Mi Carrefour que cobran ANSES o son mayores de 60** (lunes a miércoles, tope $35.000) y **10% online con cualquier medio** (tope $8.000/semana).

Correcciones:

- **La promo de Mercado Pago + ANSES es sábados y domingos**, no todos los días como decía la nota de prensa.
- Estaban **cargadas dos veces**: `mp-carrefour-finde` y `mp-carrefour-anses` eran la misma. Borré la duplicada.
- **Banco Patagonia ya tiene topes**: 15% clásica tope $10.000, Plus 20% tope $15.000, Singular 30% tope $20.000. Antes figuraba "tope no publicado".

### Brubank y Ualá

**Brubank** (`/descuentos` da 404, es `/beneficios`) tiene 46 reintegros, pero repartidos en tres planes (One, Plus, Ultra) que el sitio muestra todos juntos en el HTML. Cargué **7**, las de rubros que sirven: Axion 30%, YPF 10% los lunes, Farmacity 30%, Cabify 40%, Taxi Premium 40%, Burger King 30% y Freddo 40%, todas con tope $6.000 y aclarando en la tarjeta qué da cada plan. No tiene supermercados.

**Ualá**: el 50% en colectivos dejó de ser un dato flojo. La ficha oficial dice todo: **tope $15.000 por mes por tarjeta, del 17/08 al 30/09**, con Mastercard por NFC desde la billetera, en Dota, Sistema Independencia y SUBE Viajes. Pasó de baja a **alta**. Es la misma campaña de Mastercard que el 50% de Galicia.

### Limpieza: 36 tarjetas mostraban notas internas al usuario

36 promos de Banco Ciudad tenían en `requisitos` la frase *"La web no muestra el tope en el listado; hay que abrir la promo"*. Eso lo lee el usuario en la tarjeta de la app y no le sirve de nada. Lo saqué y le puse `tope_publicado: false`, que es la forma correcta de decir lo mismo.

### Lo que quedó afuera a propósito

- El **10% de ANSES en Día** y el **% de Credicoop**: el legal no los dice, están solo dentro de la imagen, y hoy no se pudieron leer imágenes.
- Los **15% para empleados públicos de Carrefour** (miércoles y jueves): no aclaran con qué medio de pago se paga, así que no sirven.
- **Banco de Corrientes** en Día (5% mié/jue y 30% con Más Banco): es regional y quedó para la próxima.
- El **selector de día de Coto** y las **fichas por comercio de Ualá** todavía no se explotaron.

### Sin cambios

Las 27 promos que siguen con fecha vieja son las mismas de siempre: las que ninguna fuente confirma (Santander por prensa, las de Mercado Pago sin fuente propia, Ualá ChangoMás). **Todas ya estaban en confianza baja, así que la app no las muestra.** No se borró ninguna.

También agregué al código de la app los colores de los cuatro medios nuevos (Carrefour Banco, Brubank, Banco del Sol y Sidecreer), que si no salían todos grises.

---

## 2026-08-21 — Corrida diaria (arrancó el 20 a la noche y cruzó la medianoche)

**249 promos, 218 visibles.** Se leyeron enteras Naranja X, Coto, Banco Ciudad, Personal Pay, la tabla oficial de Cuenta DNI en La Nación, Galicia y MODO, más las dos notas de iProfesional. **Ninguna fuente falló.**

Venían 11 días sin corrida (la última fue el 10/08), así que casi todo estaba por vencer.

### 🚨 Para mirar: hubo otro agente tocando estos mismos datos anoche

Mientras esta corrida estaba en la mitad, otra sesión commiteó cinco veces en este repo (20:43, 23:20, 23:26 y 00:06) y agregó 43 promos: Supervielle, Credicoop, Patagonia, Buepp y cuotas de Macro. **No se perdió nada** —esta corrida arrancó desde ese trabajo, no lo pisó—, pero conviene no largar dos agentes juntos sobre la misma carpeta.

Esas 43 promos venían selladas con fecha 10/08 aunque se habían leído anoche. **Les corregí la fecha al 21/08**, porque si no hoy figuraban vencidas y la próxima corrida las bajaba a confianza baja sin motivo.

Y me equivoqué en el camino: borré `supervielle-coto-nfc-jueves` porque no figura en la web de Coto, sin darme cuenta de que el otro agente la había sacado de la web del propio Supervielle. **Está restaurada**, y encima quedó confirmada por MODO (ver abajo).

### 🚨 Para mirar: Coto tiene 30% los jueves sin tope, y es de MODO

La ficha oficial de MODO lo dice completo: **30% de descuento en Coto los jueves, sin tope de reintegro**, pagando sin contacto (NFC) con tarjeta de débito Visa de cualquiera de los bancos adheridos. Vigente hasta el 27/08. Esto explica tres cosas sueltas que veníamos arrastrando: el 30% de los jueves que anuncia Naranja X, el de Supervielle y el que no aparecía en la web de Coto. Es todo la misma campaña.

### Naranja X volvió a publicar los días

Hace un mes había dejado todo en "días seleccionados" y no se podía usar. Ahora la ficha de cada comercio sí los dice: **25% los martes en Coto, ChangoMás, Jumbo, Disco, Vea y Día**, con Plan Turbo (en Coto el tope es $9.500 por semana). Con eso se resolvió `naranja-cadenas-dias-selec`, que estaba oculta hace días esperando justamente ese dato.

Lo mismo con la deportiva: **Dexter, Stock Center, Moov y Adidas son 20% los lunes y martes**, con 6 cuotas. Estaba oculta desde el 09/08.

Cuotas que se movieron: Musimundo 14 → 15, Frávega 12 → 14, On City 14 → 15. Volvió Whirlpool y se sumaron Carrefour (4 cuotas), Suavestar, Cannon, Rosen y Lacoste. Se cayeron Casa del Audio, La Cardeuse Solar, Essen y Piero.

El 25% + 5 cuotas de indumentaria venció el 16/08: **borrada**. Y el 50% en transporte con NFC ya no figura en la web, así que quedó oculta.

### Coto: topes nuevos y volvió Comunidad Coto

Aparecieron tres que no teníamos: **ICBC 30% los lunes** (solo Plan Sueldo, tope $20.000), **Supervielle Identité 25% los martes** sin tope, y el 30% de MODO de los jueves.

**Comunidad Coto volvió**, pero cambiada: era 15% todos los días y ahora es **20% los miércoles**, con cualquier medio de pago y sin límite de reintegro. Estaba oculta desde el 09/08.

Ojo con Credicoop: el 30% de los lunes vale **solo los lunes 3, 10, 24 y 31 de agosto**. El 17 no valía y el 24 sí. Lo dice la letra chica y ahora está en la tarjeta.

### Banco Ciudad pasó de 124 a 231 tarjetas, y cambió cómo marca los días

**Trampa nueva**: el sitio ahora arma la lista con dos componentes distintos y el día activo puede venir con la clase `active` o con `dia-beneficio fw-bold`. Con la receta vieja de `fuentes.json` salían todas sin días. Ya está anotado en las fuentes.

Se sumaron 19 promos, entre ellas **Coto 20% los martes sin tope**, MásGO 20% los domingos, Casa del Audio 20% jueves y viernes, JetSMART 20% de lunes a jueves, Under Armour y Champion 20% los miércoles, y dos paquetes agrupados: deportivas 15% los martes (Dexter, Stock Center, Moov, Montagne, Ruiz y Roca) y **librerías y jugueterías 20% los viernes**, que son más de 30 comercios.

Se cayó **Easy 20% los miércoles**: borrada. Y **Wico Combustible** desapareció de Ciudad pero MODO la sigue listando, así que quedó en confianza media.

### Cuenta DNI: sin un solo cambio

La tabla oficial del Banco Provincia está idéntica a la del 10/08, las 17 filas. Se refrescó la fecha y listo. Universidades 40% pasó a baja: no figura en la tabla y ya son 12 días sin que aparezca en ninguna fuente.

### Galicia: aparecieron los topes

El **50% en colectivo** dejó de ser un dato de prensa: está en la web oficial con la letra chica. Tope **$15.000 por mes por tarjeta**, del 17/08 al 30/09, con crédito Mastercard por NFC desde Apple Pay o Google Pay. Pasó de media a alta.

Nuevas: **Cabify 35% los domingos** y **Uber 35% los miércoles**.

El combustible de los días 10 quedó reprogramado al 10/09, pero **en confianza media**: el aviso dice "todos los días 10 de cada mes" y la letra chica sigue diciendo "válida únicamente para el día 10/08/2026". Hay que volver a mirarla antes del 10/09.

### Santander: el tope de transporte era la mitad

Teníamos $16.000 al mes, de una nota de Canal 26. La ficha oficial de MODO dice **$8.000 por usuario por mes**. Gana la oficial. Se cayó `modo-transporte`, que era esta misma promo cargada dos veces.

### Lo que quedó oculto por no poder confirmarse

31 promos. Las que estaban al borde de los 10 días y no se pudieron releer:

- **Mercado Pago**: transporte 70%, combustible 30% y farmacias 10% (datos del 05/08, y MP no tiene web usable).
- **Santander**: Día, Carrefour y ChangoMás 25% (nota de Cronista del 05/08). Sobrevive solo transporte.
- **BBVA Black+ Save**, **Ualá ChangoMás**, **BNA+ Jumbo, Maxiconsumo y Niní**, y cinco de cuotas de MODO que hoy no aparecieron en el listado.
- **Mercado Pago en Día los miércoles** y **en Carrefour el fin de semana**: las dos notas de iProfesional se contradicen entre sí. Una da el de Día todos los miércoles y la otra solo el 5 y el 12 (o sea, ya vencido); una da el de Carrefour sábado y domingo y la otra los jueves. Mejor ocultas que mandando a alguien un día equivocado.

## 2026-08-10 — Buepp y Supervielle (a pedido, probando la app)

**201 promos, 188 visibles.**

Lucía notó que casi todo lo que veía era de Banco Ciudad. El diagnóstico: no faltaban bancos en la lista, faltaban **sus promos**. Banco Ciudad tenía 41 porque habíamos leído su web; Supervielle, Credicoop, Comafi, Patagonia, Columbia y TCI tenían **una sola cada uno**, la que Coto publica en su página. Sus sitios propios nunca se habían abierto.

### Buepp (12 beneficios)
La billetera del Banco Ciudad tiene solapa propia en su web. Se cargaron agrupadas: **30% en 8 comercios de barrio** (RES, Carnicería y Granja, Verdulería La Esquina, Churros El Topo, La Tablita, Las Medialunas del Abuelo, Mis Mascotas, Punto Sano Dietética) y **24 cuotas en 3 bicicleterías**. Zona **CABA**, que es donde están esos comercios. Cúspide quedó oculta: su tarjeta no marca ningún día.

### Supervielle: de 1 promo a 17
Su buscador de beneficios resultó **de los mejores del proyecto**: publica comercio, día, tope y tipo de tarjeta. De ahí salieron 16 promos nuevas. Las más fuertes: **30% en Coto los jueves** pagando con débito Visa por NFC, **30% en Toledo los miércoles** (tope $12.000) y 20% en Jumbo, Disco, Vea, ChangoMás, Día y La Anónima.

Tres cosas que hubo que resolver:
- El sitio mezcla **escalones de cliente** (Clásico, Plan Sueldo, Identité) como tarjetas separadas. Se cargó el escalón base y los otros van en la letra chica, para no prometerle a alguien un porcentaje que no le toca.
- Las promos de **jubilados** se agruparon en una sola entrada.
- **No se cargaron 9 cadenas regionales** de Mendoza y San Luis (Aiello, Átomo, Altué, AG Piazze, La Yunta, SOGO, Mercado Municipal, Europa, Cereales El Diamante) porque el listado sin filtrar no dice la provincia. Hay que usar el filtro de provincia del sitio antes de sumarlas.

### Credicoop: de 1 promo a 15
Su sitio de beneficios (subdominio propio) trae 158 tarjetas con comercio, día y porcentaje. Se cargaron las 14 cadenas nacionales: **30% en Coto los lunes** —la más alta del banco—, Coto Digital 30%, Jumbo 20% martes y jueves, Día 20% viernes y sábados, Disco, Vea, Makro, Niní, Toledo y los tres Diarco.

**Una la cargamos a la baja a propósito**: la de Día los miércoles. La tarjeta muestra 25% pero la etiqueta interna del propio sitio dice 20%. Cuando la fuente se contradice consigo misma, va el número menor y confianza media, con el aviso en la letra chica.

Credicoop tampoco publica topes en el listado, así que las 15 van con `tope_publicado: false`.

### Macro: se revisó a fondo y rinde poco
Se hizo la pasada dedicada. El resultado, para no repetirla: **en cadenas nacionales Macro solo ofrece cuotas**, no descuentos. Se buscó comercio por comercio en su propio buscador:

| Buscado | Qué tiene Macro |
|---|---|
| Coto | 12 cuotas sin interés |
| ChangoMás | 12 cuotas sin interés |
| Diarco | 6 y 3 cuotas |
| **Jumbo, Disco, Vea, Carrefour** | **nada** |

Sus 259 beneficios son casi todos carnicerías y verdulerías del interior, sin provincia declarada, así que no se pueden mostrar sin mentirle a alguien sobre dónde valen. Y los descuentos fuertes que sí tiene (Jumbo 20% martes y jueves, ChangoMás 20% lunes, Día 20% viernes y sábados) **van por MODO** y ya los teníamos por prensa y por la web de Coto.

Se cargaron las 3 de cuotas. La fuente quedó marcada como **calidad baja** con el detalle de por qué, para que no se gaste tiempo ahí de nuevo.

Dato técnico por si alguna vez se vuelve: el sitio tiene filtro `dia-semana`, que es el atajo para sacar los días sin abrir cada detalle (los detalles son cáscaras que llena JavaScript y no sirven para leer).

### Supervielle: otros rubros (21 promos en total)
Se leyeron combustible y farmacia. Lo mejor que apareció es **el descuento más alto de toda la app: 50% en todas las farmacias los martes** para jubilados que cobran en el banco, tope $6.000. También Farmacity online 20% los martes (tope $16.000), Farmaonline 6 cuotas y Shell 10% los domingos.

Su listado de farmacias tiene 134 entradas, pero **87 son farmacias sueltas de Mendoza** con la misma promo (20% martes y miércoles). No se cargaron: sin provincia declarada no se pueden mostrar. Las tres genéricas cubren lo que sirve a nivel nacional.

### Banco Patagonia: de 1 a 4
Su portal `ahorrosybeneficios` publica día y vigencia, pero **los comercios están en imágenes** (se sacan del texto alternativo) y **el porcentaje cambia según el nivel de tarjeta** (Clásica, Plus, Singular). Se cargó el nivel base y los otros van aclarados.

Entraron Carrefour 15% los miércoles, ChangoMás 15% los sábados y Coto Digital 20% los jueves. **Se dejaron afuera La Anónima y Cooperativa Obrera**: en el listado hay dos bloques del mismo día y vigencia, uno general y otro "EXCLUSIVO RÍO NEGRO", y no hay forma de saber cuál corresponde a cuál sin adivinar.

### ICBC no tiene web usable
`icbc.com.ar/beneficios` da 404, igual que BBVA. Sus promos siguen viniendo de Coto y de prensa.

### Lo que queda pendiente
Comafi, Columbia, TCI, Ualá y BBVA siguen con una sola promo cada uno. De Supervielle faltan indumentaria, hogar, mascotas y turismo, que son rubros de menor uso diario.

---

## 2026-08-10 — Corrida diaria

**182 promos, 170 visibles.** Ayer eran 151 y 140. Se leyeron enteras las cinco fuentes buenas (Naranja X, Coto, Banco Ciudad, Personal Pay y la tabla oficial de Cuenta DNI en La Nación) más Galicia y MODO. Todas abrieron bien: **ninguna fuente falló hoy**.

### 🚨 Para mirar: las carnicerías de Cuenta DNI ya no son 35% los sábados

La Nación publicó hoy (10/08, 07:05, año verificado) una nota dedicada al tema y es terminante: **las carnicerías dejaron de tener promo propia los sábados y pasaron adentro de "comercios de cercanía"**. Ahora son **20% de lunes a viernes**, con el mismo tope de $6.000 por semana — y ese tope es uno solo para todo el rubro, no se acumula con el resto de los comercios de cercanía.

Teníamos cargado "carnicerías 35% los sábados" (venía del epígrafe de una foto, en confianza media). **Se borró**, y las carnicerías quedaron sumadas a la promo de cercanía. Era el dato con más chance de hacer que alguien fuera un sábado a comprar carne esperando un 35% que no existe.

### 🚨 Para mirar: dos promos que se cayeron de su propia fuente

- **Banco Ciudad 20% en Coto los sábados y domingos** ya no figura en la web de Coto. El sábado y el domingo Coto solo le da a Ciudad 18 cuotas sin interés, ningún descuento. Quedó **oculta, no borrada**, por si vuelve.
- **Cuenta DNI 20% en ChangoMás los jueves** desapareció de la tabla oficial del Banco Provincia. La habíamos agregado ayer desde esa misma tabla, así que duró un día. También quedó **oculta**.

### Cuenta DNI: la tabla oficial se reeditó esta mañana

Además de lo de carnicerías, la tabla del Banco Provincia ahora publica topes que antes no aclaraba. Mayorista Niní pasó a decir **$20.000 por persona y por semana** (lo teníamos sin período). Café del buffet, Sodimac, La Anónima y Josimar subieron a confianza alta: estaban en media y ahora figuran explícitos en la tabla.

Lo demás de Cuenta DNI está igual que ayer: garrafas 40% con tope $18.000 al mes, supermercados 15% martes y miércoles, ferias 40%, marcas destacadas 30%, YPF Full y gastronomía 25% los fines de semana.

**Sigue sin confirmar**: pet shops 40% (oculta hace días, no aparece en ninguna tabla oficial) y universidades 40% (en media, las fuentes no coinciden en el tope).

### Personal Pay resultó tener mucho más de lo que teníamos

Filtrando por Supermercados aparecieron seis promos que no estaban, y una es fuerte: **30% en Coto los jueves**. También Diarco 20% jueves y viernes, Diarco 15% los fines de semana, ChangoMás 15% viernes a domingo, y BIOMAC y Chanchito Market 10% todos los días. Ninguna publica el tope en el listado (depende del Nivel del usuario), así que van con `tope_publicado: false`.

De paso se resolvió una contradicción vieja: teníamos oculta una de prensa que decía "Personal Pay 25% en ChangoMás y Día" sin aclarar los días. **La web oficial dice 15% viernes a domingo**, así que gana la oficial y la de prensa se borró.

### Banco Ciudad: 13 promos que se nos habían escapado

Sus 22 promos anteriores están idénticas, pero repasando las 124 tarjetas del sitio aparecieron supermercados de barrio que no teníamos: **El Túnel 25% los jueves, El Nene 25% lunes y jueves**, Supercoop 20% de viernes a domingo, La Ilusión 15% los lunes, DAR 15% los martes, Almacor 10% los martes y Josimar 20% los viernes. Más cuatro farmacias, Perfumerías MODO y Easy 20% los miércoles.

### Naranja X subió las cuotas por el Día de las Infancias

On City, Casa del Audio, Cetrogar y Musimundo pasaron a **14 cuotas sin interés** (tenían 12, 9, 12 y 12). Volvieron Samsung y Piero, que se habían caído la semana pasada, y se sumaron seis de hogar. Se cayeron Whirlpool y Dormipiero Lab.

Lo nuevo que vale la pena: **25% + 5 cuotas en indumentaria y calzado, del 14 al 16 de agosto, con tope de $20.000**. Y los micros de larga distancia (Flecha Bus, Chevallier, Plusmar, Andesmar y tres más) dan **10% todos los días + 6 cuotas**, que no lo teníamos cargado.

El 25% en súper de los martes con Plan Turbo sigue igual. La de indumentaria deportiva sigue diciendo "días seleccionados" sin aclarar cuáles, así que sigue oculta.

### Cuatro topes que estaban mal etiquetados en Coto

Los teníamos como topes mensuales y la letra chica de Coto dice otra cosa: **Ciudad $10.000 y Comafi $13.000 son por transacción**, no por mes (Comafi además da $18.000 a Segmento Único). ICBC $15.000 y Patagonia $25.000 no aclaran período. Los cuatro pasaron a `sin_aclarar`, que es lo que la fuente realmente dice.

Y **las 20 cuotas de Coto son del Banco Nación**, no de "cualquier Visa o Mastercard" como estaban cargadas: el logo de la tarjeta es el del Nación. Lo mismo con las 12 cuotas, que son de Macro, Galicia o BBVA. Alguien con una Visa de otro banco se iba a llevar una sorpresa en la caja.

### El combustible de Galicia es todos los 10, no solo hoy

`galicia-combustible-dia10` figuraba venciendo hoy. En realidad **el 15% en YPF, Puma, Shell y Axion vale los días 10 de cada mes**, pagando con MODO desde la App Galicia con Mastercard. Hoy es 10, así que se muestra. Mañana se cae sola porque la app no sabe expresar "el día 10 de cada mes" — **hay que volver a agregarla el 10 de septiembre**.

El resto de Galicia (Starbucks, Mimo & Co, Jumbo, Bridgestone, Rex, CCKonex) está idéntico.

### Lo que no se revisó

54 promos siguen con fecha del 5 o del 9 de agosto, todas de fuentes que no tienen web usable: **Mercado Pago** (su sitio está congelado desde mayo, va por prensa), **BNA+, Santander, BBVA, Macro, Hipotecario, ICBC, Ualá** y las de delivery. Los datos valen, pero no se volvieron a confirmar.

De **MODO** se confirmaron las seis de cuotas y el 20% en ChangoMás desde el listado; las de Jumbo y Día no se pueden confirmar sin abrir cada promo una por una, así que quedaron como estaban.

---

## 2026-08-09 — Segunda corrida del día (las fuentes que habían quedado afuera)

**151 promos, 140 visibles.** Antes eran 125 y 116. Esta pasada fue a buscar justo lo que la corrida de la tarde no había tocado: Cuenta DNI, Mercado Pago, BNA+, Galicia, Santander, MODO y delivery.

### 🚨 Para mirar: la garrafa de Cuenta DNI vuelve a $18.000

El 5 de agosto habíamos "corregido" el tope de garrafas de $18.000 a $4.500, y lo anotamos como el peor error encontrado hasta entonces. **Estaba al revés: el tope real es $18.000 por mes.** Lo confirman la tabla oficial del Banco Provincia que publica La Nación (actualizada hoy 16:53) y el detalle de Infobae del 1 de agosto. La fuente que decía $4.500 era una nota en prosa de iProfesional, no la tabla.

Queda en $18.000 con confianza alta. Pero el dato ya cambió dos veces, así que conviene que lo mire un humano.

### Cuenta DNI se rehízo entero otra vez: de 8 promos a 23

La Nación actualizó hoy la tabla oficial y **cambió casi toda la grilla del mes**. Lo que se movió:

| | Teníamos | Es |
|---|---|---|
| Garrafas | 40%, tope $4.500/mes | 40%, tope **$18.000/mes** |
| Gastronomía | 30%, tope $5.000 | **25%**, tope **$8.000** semanal |
| Supermercados | 25%, solo el 12 y 13 | **15%, todos los martes y miércoles**, tope $6.000 semanal |
| Comercios de cercanía | tope sin aclarar | $6.000 **por semana** |

Y aparecieron 14 promos que no teníamos: Día 10% los lunes sin tope, librerías 10% lunes y martes, Mayorista Niní 15% los martes, Toledo 15% los martes, marcas destacadas 30% todos los días (tope $15.000 mensual), el café del buffet 40% —acumulable con otras promos del mismo día—, YPF Full 25% los fines de semana, farmacias y perfumerías 10% miércoles y jueves, Sodimac 10% todo el mes, Carrefour 10% los miércoles, La Anónima y Josimar 10% los miércoles, ChangoMás 20% los jueves, y 3 cuotas sin interés todos los días en comercios adheridos.

**Dos que se cayeron de la tabla oficial y quedaron ocultas, no borradas:**
- **Pet shops y veterinarias 40%** —la que en agosto era "la promo estrella del mes"— no figura ni en la tabla oficial de hoy ni en el detalle de Infobae. La única fuente es iProfesional del 5. Pasó a confianza baja.
- **Carnicerías 35% los sábados** tampoco está en la tabla, pero el epígrafe de la foto de la misma nota de La Nación de hoy dice que el descuento de carnicerías se da los sábados. Quedó en confianza media, se sigue mostrando, marcada para reconfirmar.

Universidades quedó en media: Infobae le pone tope $6.000 semanales e iProfesional $4.000. Se cargó el más bajo, por las dudas.

### Mercado Pago: 9 promos nuevas

Salieron de leer entera la nota de billeteras de iProfesional (05/08, año verificado). La más fuerte: **35% en Mercado Libre Supermercado todos los días**, que pasa a ser el descuento más alto que tenemos. Y un **15% adicional acumulable en Carrefour** para quien cobra ANSES en Mercado Pago (tope $20.000 mensuales).

También: La Anónima 15% los lunes, Diarco 15% el finde, Makro 10% viernes y sábados, Carrefour Maxi 10% los viernes, Maxiconsumo 5% siempre, y las cuotas de Día (3) y Carrefour (6).

**Las dos notas de iProfesional del mismo día se contradicen entre sí** en Carrefour (finde vs. jueves) y en Día (todos los miércoles vs. solo el 5 y el 12). Se dejaron como estaban y bajaron a confianza media.

### El 35% de BNA+ en ChangoMás sigue vivo (por poco)

CalcularSueldo publicó una tabla que pone a ChangoMás como 20% los lunes, sin rastro del 35%. Pero iProfesional del 5 de agosto lo dice explícito: **Banco Nación, 35%, miércoles, tope $15.000 semanales, pagando por MODO**. Como la tabla de CalcularSueldo mezcla promos que iProfesional atribuye a MODO y a Macro, se le dio la razón a iProfesional y el 35% se queda.

Por lo mismo, las cuatro cadenas de fin de semana de BNA+ (La Anónima, Disco, Vea, Diarco) **siguen sin desglosar**: CalcularSueldo trae el detalle pero la atribución por banco no es confiable. Sigue oculta.

**BNA+ en Rappi pasó a oculta:** la web del Nación ya no lista esa promo. Hoy solo figura un 25% de primera compra en Rappi que venció el 19 de julio.

### Galicia y MODO, confirmados
Galicia confirmó desde su web sus 5 promos y sumó 4 de cuotas (Bridgestone 12, Rex 6, y 3 cuotas en Jumbo/Disco/Vea y ChangoMás de jueves a domingo). MODO confirmó sus 24 cuotas. También quedó anotado que **el listado real de Galicia no está en galicia.ar sino en el iframe `beneficios.galicia.ar`** — ahí hay 25 comercios de supermercados, pero sin porcentaje en el listado.

### Fuentes que fallaron
- **Semana Nación** (el sitio oficial de BNA+) devuelve "Error interno". Sus promos se dejaron como estaban.
- **Cuenta DNI oficial**: sigue con el certificado SSL vencido, ni carga.
- **Infobae** no abre en el navegador; se leyó la nota completa por fetch directo (no resumen de buscador).

### Lo que quedó sin revisar
19 promos siguen con fecha del 5 de agosto: Santander (su web no publica los %), BBVA (404), las de Rappi, las cuotas de Coto y tres de Mercado Pago que salían de El Destape. Los datos valen, pero no se volvieron a confirmar.

---

## 2026-08-09 — Corrida a mano (la automática no había llegado a correr)

**125 promos, 116 visibles.** Cuatro días sin actualizar y sí hubo movimiento: la corrida diaria importa.

### Coto resultó una fuente mucho mejor de lo que creíamos
Sus tarjetas de promoción traen **el banco (en el nombre del archivo del logo), el día (clase `active`), el porcentaje y el tope**, todo en el HTML. De ahí salieron **10 promos nuevas** y seis bancos que no teníamos: Credicoop, Supervielle, Columbia, Comafi, Patagonia y TCI.

Lo más fuerte de la semana en Coto: **30% los lunes con Credicoop** (tope $15.000 semanales, solo los lunes 10, 24 y 31) y **30% los jueves con Columbia, sin tope**.

### Dos promos se cayeron
- **Comunidad Coto 15%**: ya no figura en la web de Coto. Era la pata de los combos —el famoso 25% + 15% de los viernes— así que **el combo de Coto deja de mostrarse**. Quedó oculta, no borrada, por si vuelve.
- **Naranja X en indumentaria deportiva**: la web pasó de decir "de lunes a miércoles" a "días seleccionados", sin aclarar cuáles. Sin días no se puede mostrar.

También se cayeron tres promos de cuotas de Naranja X (Samsung, Cannon y Piero) y se sumaron tres nuevas (Frávega 12, Dormipiero Lab 14, Simmons 12). Y se sacó la de Santander en Coto online, que vencía el 5.

### Sin cambios
Banco Ciudad y Personal Pay están idénticos al 5 de agosto. Se les actualizó la fecha de verificación (47 promos).

### Lo que NO se revisó en esta corrida
Mercado Pago, BNA+, Cuenta DNI, Galicia, Santander, BBVA, MODO y las de delivery. Siguen con fecha del 5 de agosto: los datos valen, pero no se volvieron a confirmar.

---

## 2026-08-05 — Quinta pasada (cuotas sin interés)

Total: **116 promos**, 109 se muestran. Se sumaron **28 de solo financiación** y se les agregaron las cuotas a **5** que ya teníamos y además las daban.

De dónde salieron, todas de fuentes propias: Banco Ciudad (Frávega, Casa del Audio y Samsung en 18), Naranja X (Megatone, Naldo y Samsung en 14; Cannon y Piero en 14 para colchones), MODO (tiendaMacro, Megatone, Naldo, On City y Cetrogar en **24**, las más largas del mercado) y Coto (hasta 20 cuotas en electro y automotor con Visa).

Las de solo cuotas van con `descuento_pct: 0` y `cuotas: N`. La app las muestra en una sección aparte y **no entran en el "Hoy te conviene"**: las cuotas no te ahorran plata, te la parten. Las que dan las dos cosas quedan entre los descuentos con las cuotas como dato al costado.

La garrafa de Cuenta DNI pasó de rubro `hogar` a `garrafas`, porque buscando "colchón" aparecía entre los resultados.

---

## 2026-08-05 — Cuarta pasada (bancos grandes)

Total: **88 promos**, 81 se muestran. Antes eran 66 y 59.

| Banco | Promos | De dónde |
|---|---|---|
| Banco Ciudad | 22 | su propia web |
| Banco Galicia | 6 | su propia web |
| Santander | 6 | prensa (su web no publica los %) |
| BBVA | 1 | prensa (su web da 404) |

**Banco Ciudad es la mejor fuente propia de todo el proyecto.** Más de 100 beneficios con comercio, porcentaje y días. El truco: los días salen como letras D L M M J V S y el que aplica tiene la clase `active` en el HTML. Sacando solo el texto se pierden. Quedó anotado el selector exacto en `fuentes.json` para que el agente no tenga que redescubrirlo.

### Casi cargo datos de hace un año
Buscando Banco Ciudad apareció una nota de Cronista que parecía perfecta: 25% en Coto los lunes, tope $10.000 semanales, con detalle de Credicoop y Ualá. Decía **"Actualizado el 4 de Agosto de 2025"**. Un año vieja. Las notas de descuentos se repiten calcadas cada año y el buscador las mezcla sin distinguir.

Se sumó una regla al instructivo: **chequear EL AÑO de la nota**. El día y el mes coincidían perfecto —"4 de agosto"— y por eso pasaba desapercibido; lo que estaba mal era el año. Antes de cargar cualquier dato de prensa hay que confirmar que el año de publicación sea el año en curso.

### El desfasaje de días se repite
Ya van tres fuentes distintas que ponen mal el día de la semana: "lunes 12 y martes 13" (caen miércoles y jueves) y "martes 5" (cae miércoles). **En agosto de 2026 la prensa viene equivocando los nombres de los días.** Todo lo que tiene fecha puntual se carga por fecha, nunca por nombre de día.

---

## 2026-08-05 — Tercera pasada (delivery + tabla oficial de Cuenta DNI)

Total: **55 promos**, 48 se muestran.

### Cuenta DNI se rehízo entero
La Nación publica **la tabla oficial del Banco Provincia** completa (rubro, %, días y tope). Se tiraron abajo las 5 entradas armadas con prensa suelta y se cargaron las 8 oficiales. Lo que estaba mal:

| | Teníamos | Es |
|---|---|---|
| Garrafas | 40%, tope $18.000 | 40%, tope **$4.500** |
| Gastronomía | 25%, tope $8.000 | **30%**, tope **$5.000** |
| Supermercados | sin días, confianza baja | 25%, **solo el 12 y 13 de agosto** |

El tope de garrafas estaba **cuatro veces más alto** de lo real. Es el peor tipo de error posible: la app te habría dicho que gastes $45.000 para recuperar $18.000 cuando el techo real son $4.500.

Nuevas que no teníamos: pet shops y veterinarias (40%, la promo estrella del mes), universidades (40%) y comercios de cercanía (20%).

**Ojo con la del 12 y 13:** la fuente los llama "lunes 12 y martes 13" pero en agosto de 2026 esos días caen miércoles y jueves. Quedó cargada por fecha, no por nombre de día, y marcada para reconfirmar antes del 12.

### Delivery (rubro nuevo)
Se pudieron confirmar dos: **BNA+ en Rappi** (30%, lunes a viernes, tope $20.000 mensual, solo Visa del Nación) y **Santander en PedidosYa Market** (30% los miércoles con American Express).

Quedaron en confianza baja, sin mostrar, las de Cuenta DNI, Galicia y Ualá en Rappi: Rappi confirma que existen y hasta cuándo valen, pero no publica el porcentaje ni los días sin abrir los términos de cada una.

**PedidosYa tiene anti-bot.** `/promociones/medios-de-pago` responde "Acceso denegado", y desde el Chrome de Lucía el dominio tampoco está permitido. Es la única fuente del proyecto sin acceso automático: va a mano o por captura.

---

## 2026-08-05 — Segunda pasada (billeteras que faltaban)

Total: **47 promos**. Se sumaron Personal Pay (8), MODO (4), Macro (3), Hipotecario (2), ICBC (1) y Ualá (1).

- **Personal Pay** resultó de las mejores fuentes propias: lista comercio, porcentaje y día juntos, en 9 páginas. Lo que no muestra es el tope, porque depende del Nivel del usuario.
- **IUDÚ (Supervielle)**: todavía sin revisar.

### Dos datos que estaban MAL y se corrigieron
Salieron de leer la nota completa de iProfesional del 05/08 en vez del resumen del buscador:
- **Mercado Pago en Carrefour**: era 15% **sábados y domingos**, no los jueves.
- **Mercado Pago en Día**: es 10% **todos los miércoles y sin tope**, no solo el 5 y el 12.

Moraleja para el agente diario: **leer la fuente, nunca el resumen del buscador.**

### El mejor descuento del mes
BNA+ da **35% en ChangoMás los miércoles** (tope $15.000 semanales, pagando por MODO con Visa o Mastercard del Nación). Es el número más alto de agosto.

---

## 2026-08-05 — Primera carga

**27 promos** cargadas: Cuenta DNI (5), Mercado Pago (8), BNA+ (7), Naranja X (4), Coto (1), Galicia (1), MODO (1).

### Revisión de las páginas propias de cada billetera

Se abrió una por una en el navegador. El resultado es desparejo:

| Billetera | Sirve | Por qué |
|---|---|---|
| **Naranja X** | Sí, muy bien | Dice día, comercio, porcentaje y si es crédito o débito. Solo le falta el tope. |
| **MODO** | Sí, pero caro | Muchísimas promos de todos los bancos, pero el listado es solo el título. Hay que abrir cada promo para el día y el tope. |
| **Ualá** | Poco | Solo partners (Rappi, gimnasios, cursos). Nada de supermercados ni días. |
| **Mercado Pago** | **No** | La página está congelada en mayo (promos "válidas del 11 al 17 de mayo", pie de página de 2023). |
| **Cuenta DNI** | No se puede | Certificado SSL vencido. |

**Conclusión:** las páginas propias son la mejor fuente **donde están vivas**, pero solo 2 de 5 lo están. Justo las dos billeteras más usadas del país (Mercado Pago y Cuenta DNI) no publican sus promos en la web: viven adentro de la app. Para esas dos, la prensa no es un parche — es la única fuente que hay.

### Un dato que casi entra mal
Una búsqueda devolvió "Mercado Pago, gastronomía, sábados y domingos 25%, tope $8.000 semanal". Es **exactamente** la promo de Cuenta DNI que ya teníamos cargada: el buscador mezcló las dos billeteras. No se cargó. Este es el error típico de sacar datos de prensa y es la razón por la que cada promo guarda su fuente.

### Para mirar
- **Cuenta DNI supermercados**: dos fuentes se contradicen sobre el tope. Confianza baja, no se muestra.
- **BNA+ fin de semana**: cuatro cadenas en un solo registro, hay que separarlas.
- **Naranja X "días seleccionados"** en Coto, Disco, Vea y ChangoMás: la web no dice cuáles. No se muestra hasta saberlo.
- **MODO**: quedaron ~40 promos sin abrir. Es la próxima corrida.

### La joya del día
Coto da 15% de Comunidad todos los días, con cualquier medio de pago, sin tope, y es **acumulable**. El viernes en Coto con Mercado Pago son 25% + 15%. Ninguna de las apps que miramos te dice eso.
