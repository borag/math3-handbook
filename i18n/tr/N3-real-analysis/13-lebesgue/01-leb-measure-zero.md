---
title: Sıfır ölçülü kümeler
source: content/N3-real-analysis/13-lebesgue/01-leb-measure-zero.md
source_hash: "3067cd14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu bir nokta kümesi, toplam uzunluğu istediğimiz kadar küçük olan aralıklarla örtülebilir. Aralıkların yeterince hızlı kısalmasına izin verirsek bazı sonsuz kümeler de örtülebilir. Bu kısım bu tür kümelere bir ad verir ve pozitif uzunluklu bir aralığın bunlardan biri olmadığını gösterir.

## Toplam uzunluğu küçük örtüler

$I$, uç noktaları $c < d$ olan bir aralık olsun. Uzunluğunu $|I| = d - c$ ile yazarız.

::: definition def:leb-measure-zero (Sıfır ölçülü küme)
Her $\varepsilon > 0$ için şu koşulları sağlayan $I_1, I_2, \dots$ açık aralıkları varsa, $A \subseteq \mathbb{R}$ kümesine **sıfır ölçülü** (measure zero) denir:
$$ A \subseteq \bigcup_{k \ge 1} I_k \qquad \text{ve} \qquad \sum_{k \ge 1} |I_k| < \varepsilon . $$
:::

::: lean def:leb-measure-zero
:::

Aralıkların listesi sonlu ya da sonsuz olabilir. Sıfır ölçülü bir kümenin her alt kümesi de sıfır ölçülüdür, çünkü aynı aralıklar onu da örter. Tek bir $c$ noktası sıfır ölçülüdür: $(c - \varepsilon/3, c + \varepsilon/3)$ aralığı onu örter. Kapalı aralıklar ya da yarı açık aralıklar da aynı kavramı verirdi (@exr:leb-interval-kinds).

::: proposition prop:leb-countable-union (Sayılabilir birleşimler)
$A_1, A_2, \dots$ kümelerinin her biri sıfır ölçülüyse, birleşimleri $A = \bigcup_n A_n$ de sıfır ölçülüdür. Özel olarak her sayılabilir küme sıfır ölçülüdür.
:::

::: proof
$\varepsilon > 0$ olsun. Her $n$ için $A_n$'yi örten ve toplam uzunluğu $\varepsilon / 2^{n}$'den küçük olan $I_{n, 1}, I_{n, 2}, \dots$ açık aralıklarını seçin. $\mathbb{N} \times \mathbb{N}$ sayılabilir olduğundan bu aralıklar birlikte sayılabilir bir aile oluşturur. Bu aralıklar $A$'yı örter ve bütün uzunluklarının toplamı $\sum_n \varepsilon / 2^n = \varepsilon$'dan küçüktür. Sayılabilir bir küme, noktaların sayılabilir bir birleşimidir ve her nokta sıfır ölçülüdür.
:::

::: lean prop:leb-countable-union
:::

Demek ki rasyonel sayılar $\mathbb{R}$ içinde yoğun olsalar da sıfır ölçülüdür. Bu, @fig:leb-opening içindeki örtüdür. Sayılamaz kümeler de sıfır ölçülü olabilir.

::: example ex:leb-cantor-null (Cantor kümesi)
Cantor kümesi $C$, $C_n$ kümelerinin kesişimidir. Burada $C_n$, uzunluğu $3^{-n}$ olan $2^n$ kapalı aralığın birleşimidir (@def:cpt-cantor-set). Yani $C \subseteq C_n$ ve $C_n$'nin toplam uzunluğu $(2/3)^n$'dir. $2^n$ aralığın her birini, uzunluğunun iki katı olan bir açık aralığa genişletin. Bu, $C$'yi toplam uzunluğu $2 (2/3)^n$ olan aralıklarla örter. Büyük $n$ için bu uzunluk $\varepsilon$'dan küçüktür. Böylece $C$ sıfır ölçülüdür, ama sayılamazdır (@thm:cpt-cantor-set).
:::

## Aralıklar sıfır ölçülü değildir

Yukarıdaki örtüler sayılabilir çoklukta aralık kullanır. $[a, b]$ aralığı için kompaktlık, açık aralıklarla yapılan her örtüyü sonlu bir örtüye indirger ve sonlu örtüler kısa olamaz.

::: theorem thm:leb-interval-not-null (Bir aralığın örtüleri)
$a < b$ olsun. $I_1, I_2, \dots$ açık aralıkları $[a, b]$'yi örtüyorsa $\sum_k |I_k| \ge b - a$ olur. Özel olarak $[a, b]$ sıfır ölçülü değildir.
:::

::: proof
Heine-Borel teoremine (@thm:cpt-heine-borel) göre $[a, b]$ aralığı kompakttır, bu yüzden $I_k$ aralıklarından sonlu çoklukta tanesi onu örter. Eşitsizliği bunlar için ispatlamak yeterlidir. $[a, b]$'yi örten $m$ açık aralığın toplam uzunluğunun en az $b - a$ olduğunu $m$ üzerinden tümevarımla ispatlarız. $m = 1$ için $(c, d)$ aralığı $[a, b]$'yi içerir, dolayısıyla $d - c > b - a$ olur.

$m \ge 2$ olsun. Örtünün bir $(c, d)$ aralığı $a$'yı içerir, yani $c < a < d$ olur. $d > b$ ise bu aralığın uzunluğu $b - a$'dan büyüktür. Değilse $a < d \le b$ olur ve $[d, b]$ içindeki noktalar $(c, d)$ içinde yer almaz. Bu durumda diğer $m - 1$ aralık $[d, b]$'yi örter ve tümevarımdan uzunlukları toplamı en az $b - d$ olur. Toplam en az $(d - c) + (b - d) > b - a$ eder.

$[a, b]$ sıfır ölçülü olsaydı, toplam uzunluğu $b - a$'dan küçük bir örtü bulunurdu. Eşitsizlik bunu dışlar.
:::

::: lean thm:leb-interval-not-null
:::

Sıfır ölçülü bir küme pozitif uzunluklu hiçbir aralık içermez, dolayısıyla iç noktası yoktur. Bunun karşıtı yanlıştır: $[0, 1]$ içindeki irrasyonel sayılar kümesinin iç noktası yoktur, ama sıfır ölçülü değildir. Sıfır ölçülü olsaydı, $[0, 1]$ içindeki rasyonel sayılarla birleşimi de sıfır ölçülü olurdu ve bu birleşim $[0, 1]$'dir.

İspat kompaktlığa ihtiyaç duyar. $[0, 1]$ içindeki rasyonel sayıları, toplam uzunluğu küçük olan sayılabilir çoklukta aralıkla örtmek mümkündür. Sonlu çoklukta aralıkla böyle örtüler yoktur: sonlu sayıda kapalı aralığın birleşimi kapalıdır, bu yüzden $[0, 1]$ içindeki rasyonel sayıları içeriyorsa $[0, 1]$'i de içerir.

::: check chk:leb-measure-zero
1. $\{1, \frac12, \frac13, \dots\}$ kümesini, sonlu çoklukta aralık kullanarak toplam uzunluğu $\varepsilon$'dan küçük olan aralıklarla örtün.
2. $\mathbb{Z}$'nin ve rasyonel $q > 0$ için $\sqrt{q}$ sayılarının kümesinin sıfır ölçülü olduğunu gösterin.
3. Bir $A$ kümesinin ancak ve ancak her $n$ için $A \cap [-n, n]$ sıfır ölçülü ise sıfır ölçülü olduğunu gösterin.
:::
