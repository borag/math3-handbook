---
title: Noktasal ve düzgün sınırlar
source: content/N3-real-analysis/10-arzela-ascoli/02-asc-bounded.md
source_hash: "ea00633e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bundan sonra $K$ kompakt bir metrik uzaydır ve $C(K)$, $K$ üzerindeki sürekli gerçek fonksiyonların max normu $\lVert f \rVert_\infty = \max_{x \in K} |f(x)|$ olan Banach uzayıdır (@thm:nsp-ck-banach). $C(K)$'nin sınırlı bir kümesi, bütün fonksiyonlarının bütün değerleri için ortak bir sınırı olan bir ailedir. Daha zayıf bir koşul, her noktada bir sınır ister.

::: definition def:asc-pointwise-bounded (Noktasal sınırlı aile)
Bir $X$ kümesi üzerindeki gerçek fonksiyonlardan oluşan bir $\mathcal{F}$ ailesinde her $x \in X$ için $\sup_{f \in \mathcal{F}} |f(x)| < \infty$ ise bu aileye **noktasal sınırlı** (pointwise bounded) denir. $\sup_{f \in \mathcal{F}} \sup_{x \in X} |f(x)| < \infty$ ise aileye **düzgün sınırlı** (uniformly bounded) denir.
:::

::: lean def:asc-pointwise-bounded
:::

$C(K)$'nin bir alt kümesi, ancak ve ancak $C(K)$ normlu uzayının sınırlı bir kümesi ise düzgün sınırlıdır. Düzgün sınırlı bir aile noktasal sınırlıdır. Tersi $[0, 1]$ üzerinde bile geçersizdir.

::: example ex:asc-pointwise-not-uniform (Düzgün sınırı olmayan noktasal sınırlar)
$n \ge 1$ için $f_n$, $[0, 1]$ üzerinde $(\tfrac1{2n}, \tfrac1n)$ dışında $0$ olan ve orta noktası $\tfrac{3}{4n}$'de $n$ değerini alan çadır fonksiyonu olsun. $x = 0$ noktasında bütün değerler $0$'dır. $x > 0$ için yalnızca $\tfrac{1}{2n} < x$ ve $x < \tfrac1n$ koşullarını sağlayan $n$ değerleri $0$'dan farklı bir değer verir ve bu tür $n$ sayıları en çok sonlu tanedir. Demek ki aile noktasal sınırlıdır. Ama $\lVert f_n \rVert_\infty = n$ olduğundan aile düzgün sınırlı değildir. Aile $0$'da eş sürekli de değildir: her $\delta > 0$ ve her $n > 1/\delta$ için $\tfrac{3}{4n}$ noktasının $0$'a uzaklığı $\delta$'dan küçüktür ve $f_n$ bu iki nokta arasında $n \ge 1$ kadar değişir.
:::

Çadırlar yükseldikçe daha dikleşir. Kompakt bir uzayda eş süreklilik buna izin vermez ve noktasal sınırlar ortak bir sınıra dönüşür.

::: proposition prop:asc-uniform-bound (Eş sürekli aileler sınırlıdır)
$\mathcal{F} \subseteq C(K)$ eş sürekli ve noktasal sınırlı bir aile olsun. O zaman $\mathcal{F}$ düzgün sınırlıdır.
:::

::: proof
@thm:asc-uniform-equicontinuity gereğince aile düzgün eş süreklidir. @eq:asc-uniformly-equicontinuous içinde $\varepsilon = 1$ için $\delta$ seçin. Kompakt $K$ uzayı tümüyle sınırlıdır, bu yüzden sonlu bir $\delta$-ağı $x_1, \dots, x_m$ vardır (@def:cpt-epsilon-net). $M_i = \sup_{f \in \mathcal{F}} |f(x_i)|$ olsun. Aile noktasal sınırlı olduğundan bu sayı sonludur. $x \in K$ için $d(x, x_i) < \delta$ olacak şekilde bir $i$ seçin. O zaman her $f \in \mathcal{F}$ için
$$ |f(x)| \le |f(x_i)| + |f(x) - f(x_i)| < \max(M_1, \dots, M_m) + 1 . $$
:::

::: lean prop:asc-uniform-bound
:::

İspat, değerlerin bilindiği sonlu sayıda nokta kullanır ve eş süreklilik sınırı bu noktalardan $K$'nin tamamına taşır. @sec:asc-theorem kısmındaki Arzelà ve Ascoli teoremi, sınırlar yerine yakınsaklık için aynı fikri kullanır.

$K$ üzerindeki ve $\mathcal{F}$ üzerindeki iki varsayım da önemlidir. $[0, \infty)$ üzerindeki $f_n(x) = \min(x, n)$ fonksiyonlarının eğimleri en çok $1$'dir, bu yüzden düzgün eş sürekli bir aile oluştururlar. Her $x$ noktasında $x$ ile sınırlıdırlar. Ama $\sup_x f_n(x) = n$ olduğundan hepsini birden sınırlayan tek bir sayı yoktur. Burada $[0, \infty)$ uzayı kompakt değildir.

## Yine Osgood teoremi

@prop:baire-osgood, tam bir uzay üzerinde her noktada sınırlı olan sürekli fonksiyonlardan oluşan herhangi bir aile için bir yuvar üzerinde bir sınır verdi. Bu sınır Baire kategori teoreminden geldi ve o yuvarın dışında hiçbir kontrol sağlamaz. @prop:asc-uniform-bound sınırı $K$'nin tamamında verir ve ispatı daha kısadır, ama eş süreklilik ister. İki sonuç farklı soruları yanıtlar. Baire teoremi her aile için işler. Eş süreklilik ise bir diferansiyel denklemin çözümleri gibi özel ailelerde bulunan güçlü bir varsayımdır.

## Eş sürekli ailelerin kapanışları

Bir sonraki kısmın teoremi $C(K)$'nin kapalı kümelerinden söz eder. Eş sürekli bir ailenin fonksiyonlarının limiti aynı $\delta$'yı korur.

::: lemma lem:asc-closure (Kapanış eş sürekliliği korur)
$\mathcal{F}$, bir $X$ metrik uzayı üzerinde gerçek fonksiyonlardan oluşan bir aile olsun. $\overline{\mathcal{F}}$, $\mathcal{F}$ içindeki dizilerin noktasal limitleri olan $g \colon X \to \mathbb{R}$ fonksiyonlarının kümesi olsun. $\mathcal{F}$, $x_0$ noktasında eş sürekli ya da düzgün eş sürekli ise $\overline{\mathcal{F}}$ de öyledir ve her $\varepsilon$ için aynı $\delta$ kullanılır. $\mathcal{F}$ noktasal sınırlı ise $\overline{\mathcal{F}}$ de noktasal sınırlıdır. Özel olarak, eş sürekli ve noktasal sınırlı bir kümenin $C(K)$ içindeki kapanışı eş sürekli ve noktasal sınırlıdır.
:::

::: proof
$f_n \in \mathcal{F}$ olmak üzere $g = \lim f_n$ noktasal olarak olsun. $\varepsilon > 0$ alın ve $\mathcal{F}$ ailesi için $x_0$ noktasında $\varepsilon/2$'ye yeten bir $\delta$ alın. $d(x, x_0) < \delta$ ise bütün $n$ için $|f_n(x) - f_n(x_0)| < \varepsilon/2$ olur ve limitte $|g(x) - g(x_0)| \le \varepsilon/2 < \varepsilon$ elde edilir. Aynı akıl yürütme düzgün koşul için de işler. $|f_n(x)| \le \sup_{f \in \mathcal{F}} |f(x)|$ sınırı da limite geçer. Düzgün yakınsaklık noktasal yakınsaklığı gerektirir, bu yüzden $C(K)$ içindeki kapanış $\overline{\mathcal{F}}$ içinde kalır.
:::

::: check chk:asc-bounded
1. $[0, \pi]$ üzerindeki $\{ f_n(x) = \sin(nx) \}$ ailesi noktasal sınırlı mıdır? Düzgün sınırlı mıdır?
2. $[0, 1]$ üzerindeki $\{ f_n(x) = n x \}$ ailesi noktasal sınırlı mıdır? $0$'da eş sürekli midir?
3. @prop:asc-uniform-bound ispatında, $K$'nin her noktasındaki noktasal sınırı neden doğrudan kullanamayız?
:::
