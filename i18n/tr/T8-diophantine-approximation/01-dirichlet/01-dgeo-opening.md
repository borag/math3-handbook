---
title: İki sayı için bir payda
source: content/T8-diophantine-approximation/01-dirichlet/01-dgeo-opening.md
source_hash: "98df80ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Öyle bir pozitif $q$ tam sayısı arıyoruz ki $q\sqrt2$ ve $q\sqrt3$ sayılarının her ikisi de tam sayılara yakın olsun.

## En iyi paydaların tablosu

Bir $x$ gerçek sayısı için $\lVert x \rVert$, $x$'in en yakın tam sayıya uzaklığı olsun. $q$ paydasının hatası şudur:
$$ E(q) = \max\bigl(\lVert q\sqrt2 \rVert, \lVert q\sqrt3 \rVert\bigr) . $$ {#eq:dgeo-error}
$q$ sayısına, $E(q) < E(q')$ eşitsizliği $1 \leq q' < q$ olan bütün $q'$ sayıları için sağlanıyorsa, *en iyi payda* deriz. $5000$'e kadar yapılan bir arama bunlardan on tane bulur.

| $q$ | $1$ | $3$ | $7$ | $22$ | $34$ | $41$ | $1183$ | $1463$ | $2646$ | $4109$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $E(q)$ | $0.4142$ | $0.2426$ | $0.1244$ | $0.1127$ | $0.1103$ | $0.0172$ | $0.0161$ | $0.0097$ | $0.0091$ | $0.0035$ |

::: example ex:dgeo-41 ($41$ ve $4109$ paydaları)
$41\sqrt2 = 57.9827\ldots$ ve $41\sqrt3 = 71.0140\ldots$ olur. Demek ki $\frac{58}{41}$ ve $\frac{71}{41}$ kesirlerinin bu iki sayıdan farkı $\frac{0.018}{41} < 0.0005$ değerinden küçüktür. $q = 4109$ için en yakın tam sayılar $5811$ ve $7117$'dir.
:::

Bir tane $\alpha$ sayısı için en iyi paydalar sürekli kesirden gelir: her [[best-approximation]], $\alpha$ için bir [[cf-convergent]] olur (T1, @thm:cfr-best-approximation). $\sqrt2$'nin yakınsayanlarının paydaları $1, 2, 5, 12, 29, \dots$, $\sqrt3$'ün yakınsayanlarınınki ise $1, 3, 4, 11, 15, 41, \dots$ sayılarıdır. $7$ sayısı iki listede de yoktur. Demek ki iki sürekli kesir tabloyu vermez.

## Hatanın büyüklüğü

$E(q)$ ne kadar küçük olabilir? $q \leq Q$ için $q(\sqrt2, \sqrt3)$ noktaları, $1$ modülüne göre, alanı $1$ olan bir karede $Q$ noktadır. Bu noktalar düzgün yayılmışsa en küçük hatanın $1/\sqrt Q$ büyüklüğünde olması beklenir. @fig:dgeo-error-plot, $\sqrt q\,E(q)$ çarpımını gösteriyor.

::: figure fig:dgeo-error-plot {fig=t8-dgeo-error-plot width=0.95}
$q \leq 5000$ için $\sqrt q\,E(q)$ çarpımı, $2$'nin altında kaldığı yerlerde, $q$ için logaritmik bir eksenle. En iyi paydalar işaretlenmiştir. Dirichlet teoremi gereğince sonsuz sayıda nokta, yüksekliği $1$ olan doğrunun altındadır.
:::

T2 bu üst sınırı $n$ sayı için ispatlar (T2, @cor:geon-dirichlet), T1 ise bir sayı için ispatlar (T1, @prop:cfr-dirichlet). Her $N \geq 1$ tam sayısı için $E(q) < \frac1N$ olan bir $q \leq N^2$ vardır. Bu bölüm üç soruyu cevaplar.

1. İki sayı için en iyi üs $\frac12$ midir? @sec:dgeo-transference kısmı bunu ispatlar.
2. $\sqrt2$ ve $\sqrt3$ sayılarının küçük bileşimleri de vardır: $5\sqrt2 + 4\sqrt3 = 14 - 0.00072\ldots$. Bunun iyi bir ortak paydayla ilişkisi var mıdır? İki dual kafes üzerine bir teorem evet der.
3. Arama her $q$ sayısını denedi. $4109$ sayısını $4109$ deneme yapmadan nasıl bulabiliriz? @sec:dgeo-lll kısmındaki yöntem birkaç düzine adım ister.

## Bu cildin sözcükleri ve harfleri

Aşağıdaki anlaşmalar bütün bölümlerde geçerlidir.

- $x \in \mathbb{R}^n$ için $|x|_\infty = \max|x_i|$ ve $|x|_2 = (x_1^2 + \dots + x_n^2)^{1/2}$ yazarız. $x \cdot y$ çarpımı $x_1y_1 + \dots + x_ny_n$ toplamıdır. $\lVert \cdot \rVert$ çizgileri her zaman bir gerçek sayının en yakın tam sayıya uzaklığı anlamına gelir.
- $\mathbb{R}^n$ içindeki bir $\Lambda$ kafesi tam ranklıdır: tersinir bir $B$ matrisi için $B\mathbb{Z}^n$ kümesidir. Eş hacmi $\operatorname{covol}(\Lambda) = |\det B|$ sayısıdır (T2, @def:geon-covolume).
- $\mathbb{R}^n$ içindeki bir *dışbükey cisim*; kompakt, dışbükey, $0$'a göre simetrik olan ve bir iç noktası bulunan bir $K$ kümesidir. Hacmi $\operatorname{vol} K$ ile gösterilir. $V_n$ sayısı $|x|_2 \leq 1$ birim yuvarının hacmidir, yani $V_1 = 2$, $V_2 = \pi$ ve $V_3 = \frac{4\pi}{3}$ olur (N2, @thm:volume-ball).
- $\log$ fonksiyonu doğal logaritmadır.
- Bu bölümde $\alpha$ ve $\beta$, cebirsel olsun ya da olmasın, gerçek sayılar ya da $\mathbb{R}^n$ uzayının noktalarıdır.

::: check chk:dgeo-opening
1. $E(12)$ değerini hesaplayın. $12$ neden bir en iyi payda değildir?
2. $(\frac12, \frac13)$ ikilisi için en iyi paydalar nelerdir?
3. $\lVert x + y \rVert \leq \lVert x \rVert + \lVert y \rVert$ olduğunu ve $\lVert kx \rVert \leq |k| \, \lVert x \rVert$ eşitsizliğinin her $k$ tam sayısı için sağlandığını gösterin.
:::
