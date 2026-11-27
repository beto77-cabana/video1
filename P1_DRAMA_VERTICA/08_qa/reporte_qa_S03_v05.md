# QA de P1_S03 — v05 vs v03/v04 · Conformidad de guion, hook y retención

**Proyecto:** HEREDERA · P1 «La limpiadora del piso 30» · Escena 3 «El sobre lacrado»
**Fecha:** 2026-11-27 · **Repo:** github.com/beto77-cabana/video1
**Clip evaluado:** `P1_S03_v05_raw.mp4` (720×1280, 243 frames, 24 fps, 10,125 s — mismo contenedor que v03/v04)
**Comparativas:** `P1_S03_v03_raw.mp4`, `P1_S03_v04_raw.mp4` · **Referencias:** guion §7.3 y §8, S01/S02, `reporte_qa_S03.md` (v02)

---

## BLOQUE A · CONFORMIDAD CON EL GUION (§7.3) — v05

| # | Beat del guion | Estado | Timecode |
|---|---|---|---|
| A1 | Elena arrodillada entre las hojas dispersas | ✅ PRESENTE | t=0-3,5 s (f0-f84) |
| A2 | Descubre el sobre crema con lacre rojo entre los papeles | ✅ PRESENTE | visible desde f0; foco de su atención desde t≈1 s; sobre "se enciende" t=2,0 s (f48) |
| A3 | **TOMA el sobre y lo VOLTEA despacio** | ✅ **PRESENTE** | alcance f72 (t=3,0 s) → toma f86-f90 (t=3,6-3,75 s) → volteo f102-f110 (t=4,25-4,58 s) |
| A4 | Se levanta con expresión serena y fría | ✅ PRESENTE | incorporación f112-f126 (t=4,7-5,25 s), de pie con el sobre en mano; expresión serena/fría confirmada f126-f162 |
| A5 | Se quita un guante amarillo | ❌ AUSENTE | 2 guantes puestos en todo el clip (confirmado a nivel píxel: guantes visibles hasta f190, luego fuera de cuadro). *Dijiste que lo sacaste del prompt a propósito — no se evalúa como defecto* |
| A6 | Ricardo se detiene a media marcha, gira la cabeza, se congela | ✅ PRESENTE | se detiene y gira entre f24-f36 (t=1,0-1,5 s — MÁS TEMPRANO que en v02), congelado y mirándola desde t≈1,5 s hasta el final |
| A7 | Media sonrisa segura + dije media luna captura la luz | ✅ PRESENTE | media sonrisa desde f216 (t=9,0 s), crece a sonrisa plena f224-f242; dije con destello cálido justo en f216 (t=9,0 s) y brillando hasta el final |
| A8 | Ella SOSTIENE LA MIRADA de él | ✅ PRESENTE | mirada fija a cámara/hacia él desde f192 (t=8,0 s) hasta el final, sin desvíos |
| A9 | Push-in lento de plano medio a primer plano | ✅ PRESENTE | progresión continua: medio-general f0 → medio f120 → medio-primer plano f168 → primer plano f192-f242 (rostro 35-45% del alto, centrado) |
| A10 | ¿Corte interno? Plano continuo | ✅ SIN CORTES | diff frame a frame: máx 11,1 vs mediana 5,4 — un solo plano continuo, igual que v03 (13,1/4,4) y v04 (10,2/4,7) |

**Score de beats (sin contar A5, retirado a propósito): v05 = 9/9.**

### Comparativa de beats v03 / v04 / v05

| Beat | v03 | v04 | v05 |
|---|---|---|---|
| A1 arrodillada | ✅ | ✅ | ✅ |
| A2 descubre el sobre | ✅ t≈1 s | ✅ f0 | ✅ f0, glow t=2,0 s |
| A3 **toma + VOLTEA** | ⚠️ PARCIAL: toma f36-f48 (t=1,5-2,0 s) **pero nunca lo voltea** y **el sobre DESAPARECE al levantarse** (f126→f132, t≈5,3 s, pop-out sin transición) | ⚠️ PARCIAL: toma f42-f48 (t=1,75-2,0 s), **no hay volteo visible** (lo levanta ya de frente) | ✅ COMPLETO: toma f86-f90 + volteo f102-f110 + lo sostiene hasta f216 |
| A4 se levanta serena/fría | ⚠️ Se levanta SIN el sobre (manos vacías) t≈5,3-6,0 s | ⚠️ Ya está de pie desde f120 (t=5 s) — el levantamiento ocurre fuera de los frames muestreados o no se muestra claro | ✅ Se levanta CON el sobre, t=4,7-5,25 s |
| A5 se quita un guante | ❌ | ❌ | ❌ (retirado del prompt a propósito) |
| A6 Ricardo para/gira/congela | ✅ t≈1,5-3 s | ✅ t≈2,5-3 s | ✅ t≈1,0-1,5 s (el más temprano) |
| A7 media sonrisa + dije | ✅ sonrisa f216+, dije brilla f242 | ⚠️ sonrisa leve solo al final f240; dije mórfea entre frames | ✅ media sonrisa f216 + dije destella exactamente f216 |
| A8 sostiene la mirada | ⚠️ mirada neutral/flotante, menos confrontativa | ✅ mirada directa intensa desde f144 | ✅ mirada fija desde f192 |
| A9 push-in medio→PP | ✅ | ⚠️ push-in tardío; mucho tiempo en la misma escala | ✅ progresión clara y continua |
| A10 sin corte interno | ✅ | ✅ | ✅ |

### DEFECTOS detectados

**v05 (la evaluada):**
- **Glow del sobre (t=2,0-3,6 s, f48-f86):** el sobre se "enciende" con un halo dorado cálido antes de que ella lo toque (medido: luma de la región del sobre salta de 81,6 a 120,7 y los píxeles cálidos-brillantes de 8,2% a 24,4% entre f36 y f48). Vuelve a crema mate desde f86 en adelante y se mantiene crema mate con lacre rojo y borde dorado TODO el resto del clip (verificado f86-f242). **No es un bug de color: es un beat dramático añadido** (la luz revela el sobre). Decisión editorial: si querés el sobre 100% mate como pide P01, hay que regenerar; si aceptás el destello como "momento mágico", funciona a favor del hook (ver B2).
- Desaparición del sobre por reencuadre: el sobre sale de cuadro entre f208 y f216 (t≈8,7-9,0 s) cuando el push-in pasa a primer plano — ella no lo apoya visiblemente, pero la transición es suave y no se lee como pop-out (a diferencia de v03).
- Ricardo algo más nítido en f192 que en el resto del cierre ( inconsistencia menor de bokeh).
- Manos: 2 guantes, ~5 dedos por mano, **sin dedos fusionados ni mitten** en los 34 frames inspeccionados (toma, sostiene, cierre). Sin manos extra. Sin texto legible, logos, marcas de agua o personas extra.
- El lacre en f208 se lee como mancha oscura (tamaño en frame pequeño) — menor.

**v03:** pop-out grave del sobre (desaparece f126→f132 sin transición) + Ricardo "parpadea" en el fondo (aparece/desaparece entre f138-f156) + nunca voltea el sobre.

**v04:** dedos fusionados/"melted" recurrentes en ambos guantes (f120-f192), dije que cambia de forma entre frames, borde del sobre ondulado en varios frames, lacre ovalado (no redondo). Anatómicamente es la más sucia de las tres.

---

## BLOQUE B · HOOK (primeros 3 segundos) — v05

**B1. Qué se ve literalmente en f0-f72 (t=0-3 s):**
- **f0-f18 (t=0-0,75 s):** plano medio-general. Elena arrodillada al centro, uniforme gris, guantes amarillos sobre los muslos, cabeza baja mirando el suelo. Papeles blancos dispersos en la alfombra. El sobre crema con lacre rojo YA visible en el suelo, delante de ella. Al fondo, Ricardo de espaldas caminando hacia el ventanal; skyline nocturno azul. Iluminación teal fría.
- **f24-f36 (t=1,0-1,5 s):** primer cambio de fondo: Ricardo **se detiene y gira** — su perfil aparece por primera vez; para f36 está de frente al room, quieto, mirándola. Elena sigue inmóvil, cabizbaja. El sobre sigue pasivo en el suelo.
- **f48-f60 (t=2,0-2,5 s):** **el sobre se enciende**: luz dorada cálida emana de él e ilumina desde abajo sus guantes, rodillas y pecho. Contraste fuerte azul frío vs dorado. Ella sigue mirándolo, el resplandor le sube por la cara.
- **f66-f72 (t=2,75-3,0 s):** el encuadre se acerca un poco; Elena se inclina hacia el sobre con la boca entreabierta y extiende una mano enguantada — primer movimiento físico significativo, a punto de tocarlo. Ricardo observando.

**B2. ¿Elemento que genera pregunta/tensión inmediata? SÍ, tres:**
1. **El sobre encendido (t=2,0 s):** ¿por qué brilla? ¿qué hay adentro? — el gancho principal, visualmente inequívoco.
2. **La detención de Ricardo (t=1,0-1,5 s):** iba a salir y da media vuelta — ¿por qué no se va? ¿qué sabe él?
3. **Contraste de poder en el bloqueo:** limpiadora arrodillada con guantes de goma vs ejecutivo de traje de pie — desigualdad de clase servida en la propia composición.

**B3. ¿El sobre visible y reconocible en los primeros 3 s? SÍ — desde el frame 0 (t=0,00 s)**, nítido y centrado en primer término (aunque en la franja inferior del frame, ver C4). El lacre rojo se distingue desde f0 en pantalla grande; en móvil pequeño cuesta hasta t≈1 s.

**B4. ¿Cuánto tarda en pasar "algo"?**
- Primer micro-cambio: t≈1,0 s (giro de Ricardo).
- Primer evento fuerte: t=2,0 s (el sobre se enciende).
- Primera acción física de Elena: t=2,75-3,0 s (se inclina y extiende la mano).
- **Para el estándar de drama vertical (algo cada 1-1,5 s), el arranque 0-1 s es el tramo más flojo**: un segundo entero de mujer inmóvil + hombre de espaldas.

**B5. Puntuación del gancho visual: 7/10.**
Justificación: el sobre visible desde f0 + destello a t=2 s + giro de Ricardo a t=1 s construyen pregunta rápida; el contraste de poder es inmediato. Le falta el punto completo porque el primer segundo es estático (ningún movimiento de cámara o sujeto) y porque la revelación central (el sobre) ocurre en la zona baja del frame, donde el pulgar del usuario y la UI de la app compiten (C4). Con un arranque en t=1 s (ver B6) sería 8-8,5.

**B6. Si el hook se quiere más fuerte — 2 opciones de reordenamiento:**
- **Opción 1 — Entrada en el destello (IN t=1,75 s):** arrancar el montaje en f42 (t=1,75 s), justo antes de que el sobre se encienda. El clip queda t=1,75→10,1 s (8,35 s). Se pierde el plano general de contexto (ya lo dio S02) y se gana que el primer frame ya tenga a Ricardo girado + sobre a punto de encenderse. El primer segundo se vuelve puro gancho.
- **Opción 2 — Arranque en el alcance (IN t=2,75 s):** entrar en f66 con la mano ya extendiéndose hacia el sobre encendido (t=2,75→10,1 s, 7,35 s). Es la versión más agresiva: acción desde el frame 1, ideal si el caption del tramo entra con fuerza ("El testamento de su padre…"). Riesgo: se pierde el arco del descubrimiento (mirada → luz) que explica por qué importa.
- *Mi recomendación: Opción 1* — conserva el beat completo A2→A3 y elimina exactamente el segundo muerto.

---

## BLOQUE C · RETENCIÓN Y ATENCIÓN — v05

**C1. Golpes visuales con timecode (eventos con cambio significativo):**

| t | Golpe |
|---|---|
| 1,0-1,5 s | Ricardo se detiene y gira la cabeza |
| 2,0 s | **El sobre se enciende** (luz dorada) — el golpe más fuerte del clip |
| 2,75-3,0 s | Elena se inclina y extiende la mano |
| 3,6-3,75 s | **Toma el sobre** (A3 parte 1) |
| 4,25-4,58 s | **Lo voltea** — el lacre queda de frente a cámara (A3 parte 2) |
| 4,7-5,25 s | Se incorpora/levanta con el sobre |
| ≈6,0 s | El push-in la enmarca de pie con el sobre al pecho |
| 8,0 s | Mirada directa a cámara (corte de actitud: de mirar el sobre a mirar "a él/nosotros") |
| 9,0 s | **Media sonrisa + destello del dije** (golpe de cierre) |

**Densidad medida** (picos de actividad frame a frame, umbral fijo diff>7, re-enfriamiento 0,5 s): v05 = 4 picos duros (t=3,08 / 4,04 / 4,54 / 5,04) concentrados en el minuto de la toma; el resto del ritmo lo dan los eventos narrativos de arriba. **Estructura real: 2 golpes fuertes en los primeros 3 s (giro + destello), 4 en el tramo medio 3-5,5 s, y 2 de cierre (8 y 9 s).** Cumple el "uno cada 3-5 s" del guion en 0-5,5 s y en 8-10 s.

**C2. Tramo MÁS LENTO / menos información nueva: t=6,0-8,0 s (f144-f192).** Ella ya está de pie con el sobre al pecho; lo único que pasa es el push-in lento: pose, expresión y sobre congelados ~2 s. Es el candidato natural a recorte para el montaje de 28 s (el guion usa de S03 el tramo 0:24-0:28 → tiene que recortar de todos modos ~6 s del clip).

**C3. ¿Momento que invite a abandonar?** El mismo t=6,0-8,0 s si se usa el clip íntegro: 2 segundos sin información nueva tras 5,5 s de continua progresión es donde la retención vertical sufre. No hay movimiento repetitivo molesto (la cámara siempre avanza), pero el ritmo decae. Con el recorte del montaje (ver D4) desaparece.

**C4. Zona segura vertical (15% sup / 20% inf):**
- **Rostro de Elena: SIEMPRE SEGURO** (35-45% del alto, centrado) en todos los planos.
- **El sobre en el suelo (f0-f72): CAE DENTRO de la franja inferior tapada** (≈75-85% del alto) — en móvil, el primer plano del sobre queda parcialmente bajo el pulgar/UI.
- El sobre al pecho (f120-f144): mayormente seguro; en f168 y f192 el sobre grande roza/entra en la franja inferior.
- Implicación práctica: los beats de revelación del sobre (glow, toma) se apoyan mucho en la mitad baja del frame. En el montaje conviene que el caption del tramo NO baje de ~70% del alto para no sumarse a la UI (ver C5).

**C5. Dónde poner las captions (sin tapar acción):**
- Caption del tramo — «El testamento de su padre. El sobre que todos buscaban.»: **entrar t≈4,6-5,0 s** (cuando ella termina de voltear el sobre y arranca a levantarse), **anclada a y≈62-70% del alto** (sobre el pecho/bajo el rostro, dentro de la zona segura pero por encima del sobre al pecho que baja hasta ~80%). Duración 2,5-3 s, saliendo antes de t=8 s para dejar limpia la mirada a cámara. Alternativa más agresiva: t=2,0-4,5 s (durante el glow + toma) a y≈68% — funciona porque entre 2 y 4,5 s el centro-bajo está ocupado por el sobre PERO el texto reforzaría justo la revelación; en ese caso tamaño de fuente moderado.
- Caption de cierre — «La heredera volvió. Esta vez no viene a limpiar.»: **t≈9,0-10,1 s** (entra con la media sonrisa y el destello del dije), **y≈68-72%** — el close-up final solo tiene rostro (35-55%) y pecho liso, así que la franja 65-75% está despejada; sale con el corte a negro. La sonrisa + caption simultáneos cierran el episodio con el doble golpe que pide el guion.

**C6. ¿El cliffhanger funciona? SÍ.** La secuencia f192-f242 — mirada fija, media sonrisa que crece, dije brillando, Ricardo congelado y desenfocado al fondo — lee inequívocamente como "acaba de cambiar quien manda". El último frame (f242) es casi idéntico a f240 (mínimo movimiento): **sirve perfecto como freeze-frame para corte a negro** o para encadenar con el plano 1 de P2. La inversión de poder está sellada por la composición: él pequeño, borroso y pegado al borde; ella nítida, centrada y sonriendo.

**C7. ¿Se entiende la relación de poder (ella abajo → él arriba → inversión)? SÍ, en tres actos visuales:**
1. **t=0-1,5 s:** ella arrodillada en el suelo recogiendo, él de pie camino a la salida — jerarquía original.
2. **t=1,5-4,5 s:** él detenido, girado, *observando*; ella concentrada en el sobre — el poder empieza a moverse hacia el objeto.
3. **t=5,25-10,1 s:** ella DE PIE, con el sobre al pecho, mirada y media sonrisa; él congelado y desenfocado — inversión completa, rematada por el push-in que la agranda y lo disuelve en bokeh. La verticalidad del formato 9:16 refuerza el eje arriba/abajo de la inversión.

---

## BLOQUE D · COMPARATIVA Y DECISIÓN

**D1. Tabla comparativa:**

| Criterio | v03 | v04 | **v05** |
|---|---|---|---|
| Beats presentes (A1-A10, sin A5) | 6/9 | 6,5/9 | **9/9** |
| A3 toma+voltea | PARCIAL (toma sí, volteo no, sobre desaparece) | PARCIAL (toma sí, volteo no claro) | **COMPLETO** |
| A4 se levanta con el sobre | ❌ (se levanta sin él) | ⚠️ (de pie con él, levantamiento no mostrado) | ✅ |
| Cortes internos | 0 | 0 | 0 |
| Defectos anatómicos | ninguno grave | **dedos fusionados recurrentes, dije mórfea** | ninguno (5 dedos consistentes) |
| Defectos de prop | **sobre desaparece (pop-out f126→132)**; Ricardo parpadea en fondo | borde del sobre ondulado, lacre ovalado | glow dorado t=2-3,6 s (¿feature o bug?); sobre sale por reencuadre f208-216 |
| Hook (B5) | 6,5/10 (toma a t=1,5 s pero sin destello, sin confrontación temprana) | 7/10 (toma a t=1,75 s, giro de Ricardo a t≈2,5 s) | **7/10 (destello a t=2 s, giro a t=1 s, pero 1er segundo estático)** |
| Ritmo (picos de actividad / golpes narrativos) | 10 picos dif / 7 golpes | 5 picos dif / 5 golpes | 4 picos dif / **9 golpes narrativos** |
| Sonrisa final | ✅ leve | ⚠️ apenas insinuada al final | ✅ media sonrisa → sonrisa plena + dije |
| Aptitud para montaje | CORREGIR (pop-out del sobre) | CORREGIR (manos sucias) | **APTA (con recorte y decisión sobre el glow)** |

**D2. ¿Cuál gana y por qué? Gana v05, y los datos la respaldan — no es solo tu ojo.** v05 es la única que ejecuta el arco completo del guion (descubre → toma → voltea → se levanta CON el sobre → sonrisa + dije + mirada), con la anatomía más limpia de las tres (v04 tiene dedos fusionados en casi todos sus close-ups de manos; v03 tiene un pop-out de prop descalificante y al hombre del fondo apareciendo/desapareciendo). El trade-off real es uno solo: **v05 tiene menos "movimiento" crudo que v03** (4 picos de diff vs 10) porque su energía está puesta en los eventos narrativos (destello, toma, volteo, sonrisa) y no en movimiento de cámara/sujeto constante. Para este drama, eso es exactamente lo que conviene: los picos de v03 son en gran parte el artefacto del sobre y del fondo parpadeando, no contenido. Segundo trade-off menor: el glow dorado t=2-3,6 s de v05 se aparta del "crema mate estricto" de P01 — decisión editorial, no defecto técnico (ver D4).

**D3. ¿Alguna versión tiene el beat A3 (toma + volteo)?** Sí: **v05 es la primera** en tenerlo completo. v03 y v04 toman el sobre (t≈1,5-2,0 s ambas) pero ninguna muestra el volteo, y v03 además lo pierde al levantarse. v02 (reporte anterior) no lo tomaba nunca.

**D4. Recomendación: USAR v05 RECORTADA (IN/OUT), sin regenerar.**
- **IN t=1,75 s (f42)** — arranca con Ricardo ya girado y el sobre a punto de encenderse (Opción 1 de B6); elimina el primer segundo estático.
- **OUT t=10,1 s (f242)** — hasta el final: el freeze-frame con la sonrisa + dije es el cliffhanger.
- Eso da **8,35 s netos** de S03; si el montaje de 28 s necesita menos, el recorte sale del tramo lento t=6,0-8,0 s (C2) — por ejemplo saltar de t≈6,2 s a t≈8,0 s con un match en el push-in (el encuadre es continuo y el salto de escala es pequeño; con el sub-bass del audio del guion encima, se disimula perfecto).
- **Sobre el glow:** si el "crema mate" es innegociable, ese tramo (t=2,0-3,6 s) es el único que habría que regenerar o matar en color en post (bajar los realces cálidos del sobre); pero el destello está bien ejecutado, es coherente con "a warm amber highlight on the wax seal" del prompt P01 llevado al extremo, y yo lo dejaría: es el mejor golpe visual del clip y sostiene el hook.
- No hace falta regenerar por A5 (guante): dijiste que lo sacaste del prompt a propósito.

**D5. ¿Y si ninguna tomara el sobre — se resuelve con inserto?** En este caso no aplica (v05 lo toma), pero para futuras referencias: sí, es viable y es la solución más barata. Receta con el material ya existente: (1) usar el tramo f0-f84 de **cualquier** versión como inserto de "el sobre en el suelo iluminado" (en v05, f48-f84 ya ES ese inserto); (2) para "su mano lo toma", un inserto de 0,8-1,2 s cortado del tramo f86-f110 de v05 (toma + volteo, que funciona como plano detalle independiente); (3) volver al plano general de la actriz. Al ser plano único continuo, cualquier corte de v05 se reutiliza como inserto sin salto de eje ni problema de dirección de luz. La regla: el inserto nunca dura más de 1,2 s o delata que es otro "plano".

---

## Evidencia — `08_qa/evidencia_v05/`

| Archivo | Qué muestra |
|---|---|
| `comparativa_A3_toma_sobre.jpg` | El beat A3 en las 3 versiones lado a lado (arriba v03, medio v04, abajo v05 con volteo) |
| `defecto_v03_sobre_desaparece.jpg` | El pop-out de v03 (f126→132) vs v05 sosteniendo el sobre |
| `hook_v05_3beats.jpg` | Hook de v05: f0 sobre visible → f48 destello → f72 alcance |
| `ritmo_v03_v04_v05.png` | Gráfico de actividad frame a frame (ritmo comparado) |
| `v05_overview.jpg` · `v05_hook_0-3s.jpg` · `v05_toma_sobre_f78-110.jpg` · `v05_sobre_alto_f126-162.jpg` · `v05_cierre_f192-242.jpg` | Sheets de inspección de v05 por tramo |
| `v05_zona_segura.jpg` | Zonas tapadas por UI (15% sup / 20% inf) sobre 10 frames clave |
| `v03_overview.jpg` · `v04_overview.jpg` | Sheets de las versiones perdedoras |
| `frames_v05/` | 11 frames clave en resolución completa |

*Metodología: inspección VLM sobre contact sheets (34+ frames de v05, 24 de v03/v04) + medición determinista: diff frame a frame para cortes/ritmo, máscaras HSV para sobre/guantes/lacre, luma por región para el glow, zona segura geométrica. Specs idénticas en las tres versiones (720×1280, 243 f, 24 fps, H.264, AAC 32 kHz), 0 cortes internos en las tres.*
