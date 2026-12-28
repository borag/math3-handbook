---
title: "Alan ve sinüs teoremi"
source: content/S19-trigonometry/04-sine-cosine-laws/02-law-sines.md
source_hash: "66f85df5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$ABC$ üçgeninde $A$, $B$ ve $C$ açılarının karşısındaki kenarlara $a$, $b$ ve $c$ diyoruz. Yani $a = BC$, $b = CA$ ve $c = AB$. Bu gösterimle bu bölümün formülleri okunması ve akılda tutulması kolay hâle gelir: her kenar, karşısındaki açıyla aynı harfi taşır.

## İki kenar ve bir açıdan alan

Üçgenin alanı, bir kenar ile o kenara ait yüksekliğin çarpımının yarısıdır (@thm:ara-triangle). Sinüs ile yükseklik, bir kenardan ve bir açıdan bulunur.

::: proposition prop:law-area (Sinüs ile alan)
$ABC$ üçgeninin alanı şudur:
$$ \frac12 ab \sin C = \frac12 bc \sin A = \frac12 ca \sin B . $$
:::

::: proof
$H$, $A$ noktasından $BC$ doğrusuna indirilen $h$ yüksekliğinin ayağı olsun. $h = b \sin C$ olduğunu gösterelim. @fig:law-area içindeki resme bakın. $C$ dar açıysa $AHC$ üçgeninin $H$ köşesinde dik açısı, $CA = b$ hipotenüsü ve $C$ köşesinde $C$ açısı vardır, bu yüzden $h = b \sin C$ olur. $C = 90^\circ$ ise $H = C$ ve $h = b = b \sin 90^\circ$ olur. $C$ geniş açıysa $H$, $BC$ doğrusunun $C$ noktasından ötesindeki uzantısı üzerinde bulunur. $AHC$ üçgeninin $C$ köşesindeki açısı $180^\circ - C$ olur, bu yüzden @prop:law-supplement uyarınca $h = b \sin(180^\circ - C) = b \sin C$ olur. Her durumda alan $\frac12 a h = \frac12 ab \sin C$ olur. Diğer iki biçim, $B$ ve $C$ köşelerinden inen yüksekliklerle aynı şekilde bulunur.
:::

::: figure fig:law-area {fig=s19-law-area width=1}
$A$ köşesinden inen $h$ yüksekliği. (a) $C$ dar açıysa $H$ ayağı $CB$ kenarı üzerindedir ve $h = b \sin C$ olur. (b) $C$ geniş açıysa $H$, $BC$ doğrusunun uzantısı üzerindedir ve $h = b \sin(180^\circ - C) = b \sin C$ olur.
:::

Sözle söylersek: alan, iki kenarın ve bu kenarlar arasındaki açının sinüsünün çarpımının yarısıdır.

::: example ex:law-area (İki kenar ve aralarındaki açı)
Bir üçgenin kenarları 7 ve 10, aralarındaki açı $120^\circ$'dir. Alanı şudur:
$$ \frac12 \cdot 7 \cdot 10 \cdot \sin 120^\circ = 35 \cdot \frac{\sqrt3}{2} = \frac{35\sqrt3}{2} \approx 30.31 . $$
:::

::: example ex:law-octagon (Düzgün bir sekizgen)
Düzgün bir sekizgenin sekiz köşesi yarıçapı 1 olan bir çember üzerindedir. Merkezden köşelere çizilen doğrular onu sekiz üçgene böler. Her üçgenin iki kenarı 1'dir ve aralarındaki açı $\frac{360^\circ}{8} = 45^\circ$'dir. Böylece sekizgenin alanı $8 \cdot \frac12 \sin 45^\circ = 4 \cdot \frac{\sqrt2}{2} = 2\sqrt2 \approx 2.83$ olur. Dairenin alanı $\pi \approx 3.14$'tür, biraz daha büyüktür.
:::

## Sinüs teoremi

Alanın üç biçimi birbirine eşittir. Bu basit sonuç ilk teoremi verir.

::: theorem thm:law-sines (Sinüs teoremi)
Her $ABC$ üçgeninde şu eşitlik geçerlidir:
$$ \frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} . $$ {#eq:law-sines}
:::

::: proof
@prop:law-area uyarınca $\frac12 bc \sin A = \frac12 ca \sin B = \frac12 ab \sin C$ olur. Her terimi $\frac12 abc$ ile bölün. Bu, $\frac{\sin A}{a} = \frac{\sin B}{b} = \frac{\sin C}{c}$ eşitliğini verir. Bu sayıların hepsi pozitiftir, bu yüzden tersleri alabiliriz.
:::

**Sinüs teoremi**, bir üçgenin kenarlarının, karşılarındaki açıların sinüsleriyle orantılı olduğunu söyler. Daha büyük bir açının karşısındaki kenar da daha büyüktür, S16 bunu ispatlamıştı (@thm:iso-larger-side), ama kenarlar açılarla değil, açıların sinüsleriyle orantılıdır.

::: example ex:law-asa (İki açı ve bir kenar)
Bir üçgende $A = 40^\circ$, $B = 65^\circ$ ve $c = 12$'dir. Diğer kenarları bulun.

Üçüncü açı $C = 180^\circ - 40^\circ - 65^\circ = 75^\circ$'dir. Sinüs teoremine göre şunlar bulunur:
$$ a = \frac{c \sin A}{\sin C} = \frac{12 \sin 40^\circ}{\sin 75^\circ} \approx 7.99, \qquad b = \frac{c \sin B}{\sin C} = \frac{12 \sin 65^\circ}{\sin 75^\circ} \approx 11.26 . $$
:::

::: example ex:law-river (Bir nehrin genişliği)
Bir nehrin bir kıyısındaki $A$ ve $B$ noktaları birbirinden 200 m uzaktadır. Karşı kıyıda bir $T$ ağacı durmaktadır. Yakın kıyıda $TAB = 52^\circ$ ve $TBA = 71^\circ$ açıları ölçülür. Nehir ne kadar geniştir?

$T$ köşesindeki açı $180^\circ - 52^\circ - 71^\circ = 57^\circ$'dir. $ABT$ üçgeninde sinüs teoremine göre $AT = \frac{200 \sin 71^\circ}{\sin 57^\circ} \approx 225.48$ m olur. Genişlik, $T$ noktasından kıyıya inen yüksekliktir. Bölüm 3'teki gibi, bu $AT \sin 52^\circ \approx 177.68$ m olur.
:::

## Ortak oran ve çevrel çember

$\frac{a}{\sin A}$ ortak oranının bir anlamı vardır. Her üçgenin bir çevrel çemberi, yani üç köşesinden geçen çemberi vardır (@def:ctr-circumcentre). Yarıçapı $R$ olsun.

::: theorem thm:law-sines-circle (Ortak oran çapa eşittir)
Çevrel çemberinin yarıçapı $R$ olan her $ABC$ üçgeninde şu eşitlik geçerlidir:
$$ \frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} = 2R . $$
:::

::: proof
@thm:law-sines uyarınca $a = 2R \sin A$ olduğunu göstermek yeterlidir. $O$ çevrel çemberin merkezi, $BD$ de $B$ noktasından geçen çap olsun; böylece $BD = 2R$ olur (@fig:law-circum).

$A = 90^\circ$ ise $BC$ bir çaptır (@cor:cir-semicircle) ve $a = 2R = 2R \sin 90^\circ$ olur.

$A \ne 90^\circ$ ise $D \ne C$ olur ve $BCD$ açısı $BD$ çapına dayanır, bu yüzden dik açıdır (@cor:cir-semicircle). $BCD$ dik üçgeninde $a = BC = BD \sin \angle BDC = 2R \sin \angle BDC$ olur.

$A$ ve $D$ noktaları $BC$ doğrusunun aynı tarafındaysa $BAC$ ve $BDC$ açıları aynı yaya dayanır, bu yüzden $\angle BDC = A$ olur (@cor:cir-same-arc). Zıt taraflardaysa $ABDC$ bir kirişler dörtgenidir, bu yüzden $\angle BDC = 180^\circ - A$ olur (@thm:cir-cyclic). İki durumda da @prop:law-supplement uyarınca $\sin \angle BDC = \sin A$ olur ve $a = 2R \sin A$ bulunur.
:::

::: figure fig:law-circum {fig=s19-law-circum width=0.5}
Çevrel çemberin $BD$ çapı. $BCD$ açısı dik açıdır ve $D$ köşesindeki açı $A$ köşesindeki açıya eşittir. Böylece $a = 2R \sin A$ olur.
:::

::: example ex:law-radius (Çevrel çemberin yarıçapı)
Bir üçgende $a = 6$ ve $A = 30^\circ$'dir. Diğer elemanları ne olursa olsun, çevrel çemberinin yarıçapı $R = \frac{a}{2 \sin A} = \frac{6}{2 \cdot \frac12} = 6$ olur. Bu üçgenlerin hepsi yarıçapı 6 olan tek bir çembere sığar ve $a$ kenarı bu çemberin sabit bir kirişidir.
:::

::: check chk:law-sines
1. $b = 6$, $c = 9$ ve $A = 150^\circ$ olan bir üçgenin alanını bulun.
2. Bir üçgende $A = 35^\circ$, $C = 100^\circ$ ve $a = 10$'dur. $b$'yi bulun.
3. Açıları $30^\circ$, $60^\circ$ ve $90^\circ$ olan ve çevrel çemberinin yarıçapı 5 olan bir üçgenin kenarlarını bulun.
:::
