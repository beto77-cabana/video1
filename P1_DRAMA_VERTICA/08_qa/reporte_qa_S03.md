# QA de P1_S03 — v02 vs v01

**Proyecto:** HEREDERA · P1 «La limpiadora del piso 30» · Escena 3 «El sobre lacrado»
**Fecha:** 2026-11-27 · **Repo:** github.com/beto77-cabana/video1
**Archivos:** `P1_S03_v02_raw.mp4.mp4` (v02, a validar) vs `P1_S03_v01_raw.mp4` (v01, con defectos conocidos)
**Referencias cruzadas:** `P1_S01_v01_raw.mp4`, `P1_S02_v01_raw.mp4`, `Guion_HEREDERA_P1 (1).pdf`

---

## VEREDICTO: ⚠️ UN FIX MÁS

**El fix del guante extra funcionó perfecto. El clip es casi-apto, pero queda un defecto bloqueante de continuidad con el guion que v02 tampoco resuelve: Elena nunca toma el sobre ni se quita el guante (la revelación queda muda en lo visual), y el lunar sigue apareciendo en el lado DERECHO de la imagen en vez del IZQUIERDO que pide el requisito (aunque es consistente con S01).**

| # | Check | Estado |
|---|---|---|
| 1 | Guante/mano extra (t≈3,33 s, f72-90) | ✅ RESUELTO — v01 tenía 3 guantes, v02 tiene 2 en todo el clip |
| 2 | Guantes amarillos visibles y color correcto | ✅ OK (visibles 0-8 s; en el close-up final las manos salen de cuadro) |
| 3 | Sobre crema mate + bordes dorados + lacre rojo | ✅ OK todo el clip (nunca naranja ni plateado) — ⚠️ pero nunca lo levanta |
| 4 | Luz vs encuadre (caída 69→43,7) | ✅ ACEPTABLE — caída global ≈ encuadre; piel estable 114-116 hasta t≈3,5 s |
| 5 | Lunar bajo ojo lado IZQUIERDO | ❌ NO CUMPLE — está bajo el ojo DERECHO de la imagen (consistente con S01) |
| 6 | Se levanta con manos vacías y relajadas | ✅ SÍ — pero el guion pide que se quite un guante y eso no ocurre |
| 7 | Ricardo desenfocado al fondo, se detiene y gira | ✅ SÍ (para ≈t6,1 s, gira ≈t7,0 s, bokeh creciente hasta el final) |
| 8 | Manos con 5 dedos, sin extras | ✅/⚠️ Sin extras ni terceros; dedos a veces fusionados/mitten (f108-f140, f162) por blur de movimiento |

---

## 1. GUANTE EXTRA — ✅ RESUELTO (el fix principal funcionó)

**v01 (confirmación del defecto):** en el rango f72-f90 (t=3,00-3,75 s) hay **3 guantes amarillos**: dos sujetando el sobre y un tercero colgando flácido por debajo de la mano derecha, con ~4-5 dedos caídos, visible en TODOS los frames del rango, más conspicuo en f78-f90. El conteo de píxeles amarillos de v01 muestra un pico anómalo de 13.963 px en f113 (t=4,71 s) — consistente con masa de guante extra.

**v02 (verificación del fix):** revisé el rango crítico f68-f96 (sheet denso de 8 frames) y TODO el clip (overview de 12 frames + tramos f100-140 y f144-190):

- En f68-f96 hay **exactamente 2 guantes**, ambos apoyados en las rodillas/muslos. Ninguna mano, guante o miembro colgante en ninguna parte: revisadas las sombras junto a las piernas, entre los papeles y bajo la mano del sobre — limpio.
- En el resto del clip tampoco aparece ningún tercer miembro: 2 guantes (0-7,5 s), manos fuera de cuadro (8-10 s), brazos de Ricardo correctos (2) todo el clip.
- **Conteo de dedos:** ~5 dedos por mano (4 dedos + pulgar) en la mayoría de frames; en f108-f140 y f162 los dedos se leen parcialmente fusionados o "mitten" (típico de modelo de video con manos en movimiento y baja resolución), sin llegar a ser un defecto de anatomía (no hay dedos extra).
- Píxeles amarillos v02: 3.400-4.100 px promedio por frame de 0 a 5 s — sin el pico anómalo de v01. La diferencia 4x que mediste antes corresponde al guante fantasma eliminado (v01 llegaba a ~14.000 px en su pico).

**Evidencia:** `evidencia/comparativa_guante_extra_f80.jpg` (v01 vs v02 en t=3,33 s), `evidencia/v01_rango_72-90_guante_extra.jpg`, `evidencia/v02_rango_68-96_guantes.jpg`.

## 2. GUANTES AMARILLOS — ✅ OK

- **Visibles y del color correcto** de t=0 a t≈7,9 s (f0-f190): tono medio medido rgb(182-210, 134-165, 48-80) — amarillo guante de goma apagado por la luz teal/ámbar, coherente con S01/S02.
- La caída de píxeles amarillos a ~0 en los últimos 2 s **no es un fix fallido**: es el push-in del dolly que pasa a primer plano del rostro y deja las manos fuera de cuadro (transición gradual f184→f190: 2.081→46 px, sin salto brusco). Nada de "guantes apagados".
- Única reserva: el guion pide que **se quite un guante** al levantarse; en v02 lleva los 2 guantes puestos en todos los frames donde las manos son visibles (f0-f190). El quitado nunca se muestra (ver §6).

## 3. SOBRE — ✅ ESTABLE (pero nunca lo toma)

Verificado frame a frame en f24-f96 (visible en suelo) y f100 (borde inferior):

- **Color:** crema mate → crema cálido bajo la luz ámbar del techo (f48-f96). **Nunca se enciende naranja, nunca se vuelve plateado, nunca "glow"**: el VLM lo describe como "crema iluminada, no emisión propia". Sin timecode de cambio de color porque no hay cambio.
- **Lacre:** rojo, presente siempre que el sobre es visible.
- **Bordes dorados:** visibles (tenues a 720p, más claros en los acercamientos).
- ⚠️ **Desviación del guion:** ella **no toma el sobre ni lo voltea** en ningún frame. El sobre queda en el suelo, sale de cuadro en f100-104 (t≈4,2-4,3 s) cuando el dolly sube con el levantamiento, y no reaparece. La acción "lo voltea despacio" del guion no está en el clip.

**Evidencia:** `evidencia/v02_sobre_f24-120.jpg`, `evidencia/v02_sobre_f132-192.jpg`.

## 4. LUZ vs ENCUADRE — ✅ ACEPTABLE (caída ≈ encuadre, con matiz)

Medición por bandas y por máscara de piel:

- **Luma global** v02: 64-68 hasta t≈3 s, mínimo 45,7 en 5-6 s, recuperación a 56. La caída 69→43,7 ocurre entre t=2,5 y 5,08 s.
- **Causa principal — ENCUADRE:** la banda inferior del frame (suelo iluminado, luma 91-106) es lo que cae de cuadro durante el push-in/levantamiento; la banda superior (ventana/ciudad, luma 44-56) se mantiene estable todo el clip. El "oscurecimiento" es en gran parte el suelo brillante saliendo de plano.
- **Matiz real:** la luma de la **piel** (solo píxeles de piel) es estable en 114-116 de t=0 a 3,5 s (sin el flicker de v01), baja a 79-85 entre t=4,5-6 s y se estabiliza ahí. O sea: la luz sobre su cara sí baja ~30% cuando ella gira/se incorpora hacia la zona de sombra, pero de forma **continua y dramáticamente plausible** (ella pasa de mirar el suelo iluminado a contraluz de la ventana), sin el oscurecimiento brusco tipo flicker de v01 en t≈3,5 s.
- Conclusión: **estable de principio a fin en lo que a iluminación se refiere**; la caída del histograma es composicional.

**Evidencia:** `evidencia/luma_v02_vs_piel.png` (gráfico luma global v01/v02 + luma piel v02).

## 5. LUNAR — ❌ NO ESTÁ DEL LADO PEDIDO (consistente con S01, inconsistente con el requisito)

Tres métodos independientes convergen:

1. **Grilla fina 12×16 sobre frames completos:** v02 f242 → celda 07-08; f228 → 07-08; f72 → 08-08. En los tres casos: mitad DERECHA de la imagen, bajo el ojo derecho del espectador (mejilla izquierda de Elena).
2. **Test A/B de mitades faciales (4x-5x zoom):** v02 → lunar en mitad DERECHA (f242, f228, f072). S01 f200 y f242 → lunar en mitad DERECHA. Comparación directa lado a lado S01 vs v02: mismo lado (derecha de la imagen), misma zona (mejilla junto a la comisura).
3. **Detección determinista de blobs oscuros redondos:** v02 f242 → blob único 46 px @x=0,75; f228 → 39 px @x=0,74 (lado derecho). S01 f242 → blobs derechos x=0,65-0,81.
4. **Test 2×2 de zonas bajo-ojo:** MOLE solo en las celdas del ojo DERECHO de la imagen, tanto en S01 (arriba) como en v02 (abajo). Celdas del ojo izquierdo: sin lunar.

- **En v02 el lunar está bajo el ojo del lado DERECHO de la imagen**, no del izquierdo que pide el check. El guion define "pequeño lunar bajo el ojo derecho [del personaje]" — si Elena mira a cámara, el ojo derecho del personaje aparece a la izquierda del espectador, así que el requisito de imagen-izquierda equivale a pedir coherencia con esa definición… pero S01 y S02 lo muestran del mismo lado que v02 (derecha de imagen). En S02 el rostro es muy pequeño/escorado para confirmar (sin lectura fiable).
- **Posición vertical:** el lunar cae más cerca de la comisura de los labios (mejilla media-baja) que directamente bajo el ojo — tanto en S01 como en v02, otra constante entre escenas.
- **Consistencia S01↔S02↔S03:** S01 y v02 coinciden entre sí (misma cara, mismo lado). No es una regresión introducida por v02: es el canon que dejó la referencia R01. Si el requisito "lado izquierdo de la imagen" es vinculante, el fix debe aplicarse en la referencia/regeneración de las tres escenas, no solo en S03.

**Evidencia:** `evidencia/lunar_2x2_S01_vs_v02.jpg`, `evidencia/lunar_comparacion_S01_vs_v02.jpg`.

## 6. LEVANTAMIENTO Y CIERRE — ✅ POSE / ❌ ACCIÓN DEL GUION

- **Manos vacías y relajadas: SÍ.** De f104 a f190 las manos cuelgan abiertas a los costados, sin sobre, sin papeles, dedos relajados. El levantamiento (f104-f132) es suave, sin extremidades duplicadas.
- **Media sonrisa final: SÍ.** f216-f242: sonrisa cerrada sutil y segura ("half-smile"), ojos a cámara, expresión fría/confiada coherente con el cliffhanger. Coincide con el guion.
- ❌ **No se quita el guante:** 2 guantes puestos en todos los frames con manos visibles (f0-f190); el close-up final (f190-f242) deja las manos fuera de cuadro, así que el "se quita un guante amarillo" del guion nunca ocurre en pantalla. Junto con la no-toma del sobre (§3), la secuencia de revelación del guion queda incompleta: el sobre nunca está en sus manos.

## 7. RICARDO AL FONDO — ✅ OK

- **Desenfocado al fondo junto a la puerta:** sí, con bokeh creciente conforme el foco se queda en Elena: razonablemente nítido f144-f150 (t=6-6,25 s, aún en zona media), progresivamente soft f168+, bokeh completo f192-f242.
- **Se detiene:** sí — deja de caminar entre f144-f150 (t≈6,0-6,3 s).
- **Gira la cabeza:** sí — giro visible en f168 (t=7,0 s), completado en f180; queda mirándola de frente, congelado, hasta el final.
- Coincide con "se detiene a media marcha, gira la cabeza y se congela" del guion.

**Evidencia:** `evidencia/v02_ricardo_f144-242.jpg`.

## 8. DEDOS Y ANATOMÍA — ✅/⚠️ SIN EXTRAS, CON ARTEFACTOS MENORES

- **Ningún dedo extra ni mano tercera en todo el clip** (ver §1). Brazos y piernas de Elena y Ricardo: correctos y consistentes en los 243 frames muestreados (24+ frames revisados visualmente, 12 contact sheets).
- ⚠️ Artefactos menores de dedos fusionados/aspecto "mitten" en la mano derecha durante el levantamiento (f108-f140) y f162, y dedos alargados/colgantes en f128/f136. A 720p con movimiento y desenfoque, no se lee como defecto grave, pero si el clip se re-genera por el fix del lunar, conviene reforzar "five distinct fingers" en el prompt.

---

## QUÉ FIX FUNCIONÓ Y CUÁL NO

| Fix pedido en v02 | Resultado |
|---|---|
| Eliminar el guante/mano extra de t≈3,33 s | ✅ **FUNCIONÓ** — de 3 guantes a 2, en el rango crítico y en todo el clip, sin regresiones |
| Exposición estable (adiós oscurecimiento t≈3,5 s de v01) | ✅ **FUNCIONÓ** — sin flicker; la caída restante es encuadre + giro a contraluz, continua y plausible |
| Sobre crema/naranja/plateado | ✅ **ESTABLE** — crema todo el clip (esto ya estaba bien en v01; se mantiene) |
| Lunar bajo el ojo izquierdo de la imagen | ❌ **NO FUNCIONÓ** — sigue en el lado derecho (igual que S01/S02; problema de la referencia, no de esta generación) |
| (Del guion, implícito) tomar/volcar el sobre y quitarse un guante | ❌ **NO APARECE** — ella nunca toma el sobre ni se quita el guante |

## RECOMENDACIÓN PARA EL PRÓXIMO INTENTO (v03)

1. **Regenerar desde la referencia R01 con el lunar explícito en la mejilla correcta** (o aceptar el canon actual lado-derecho para las tres escenas y cerrar el requisito como "consistente entre escenas"). El fix a nivel de prompt de S03 solo no lo va a mover: S01/S02 arrastran el mismo lunar.
2. En el prompt de acción, hacer explícita la toma del sobre ("she picks up the envelope, turns it over slowly, holds it in one hand") y el quitado del guante ("removes her right yellow glove while standing") — v02 no ejecuta ninguno de los dos beats.
3. Mantener el resto del prompt tal cual (regla de oro 2 del guion): cámara, Ricardo, sonrisa final y exposición están bien y no conviene arriesgarlos.
4. Si se quiere pulir: "five distinct fingers on each hand, natural hand anatomy" para reducir los dedos mitten del levantamiento.

---

### Ficheros de evidencia (en `frames_qa_S03/`)

- `evidencia/comparativa_guante_extra_f80.jpg` — v01 vs v02 en t=3,33 s (el fix, lado a lado)
- `evidencia/luma_v02_vs_piel.png` — gráfico luma global v01/v02 + luma de piel v02
- `evidencia/lunar_2x2_S01_vs_v02.jpg` — test 2×2 bajo-ojo (el lunar, celda por celda)
- `evidencia/lunar_comparacion_S01_vs_v02.jpg` — S01 vs v02, misma escala
- `evidencia/v02_overview_12frames.jpg` · `v02_rango_68-96_guantes.jpg` · `v01_rango_72-90_guante_extra.jpg` · `v02_levantamiento_f100-140.jpg` · `v02_depie_f144-190.jpg` · `v02_ricardo_f144-242.jpg` · `v02_sobre_f24-120.jpg` · `v02_sobre_f132-192.jpg` · `v01_comparacion_general.jpg`
- Frames individuales PNG: `v02/` (28 frames), `v01/` (9), `s01/` (5), `s02/` (5)

*Nota metodológica: verificación visual por inspección asistida (VLM sobre contact sheets, grillas 6×8 y 12×16, crops 4x-5x) + medición determinista por píxeles (máscaras HSV de guante/sobre/lacre, luma por bandas, máscara de piel, detección de blobs). Las medidas técnicas de v02 (720×1280, 243 f, 24 fps, H.264 High, 2,649 Mbps por suma de packets, BPP 0,1197, audio AAC 32 kHz +19 ms, sin cortes internos) fueron provistas en el encargo y no se repiten aquí.*
