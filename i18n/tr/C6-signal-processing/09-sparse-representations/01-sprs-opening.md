---
title: "Seyrek vektörler ve en iyi yaklaşım"
source: content/C6-signal-processing/09-sparse-representations/01-sprs-opening.md
source_hash: "b7c5862b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ton, Fourier tabanında bir tek terim, örneklerin tabanında ise bütün terimleri gerektirir. Bir tık için durum tersidir.

::: definition def:sprs-sparse (Seyrek vektör, en iyi yaklaşım)
$x \in \mathbb{K}^N$ olsun. $x$'in desteği $\operatorname{supp} x = \{ j : x_j \ne 0 \}$'dır ve $\lVert x \rVert_0$, desteğin eleman sayısıdır. $\lVert x \rVert_0 \le k$ ise $x$ vektörüne, sıfırdan farklı en çok $k$ elemanı olan bir **seyrek vektör** (sparse vector) ya da **k-seyrek** (k-sparse) denir. $\lVert x - z \rVert$ hatası en küçük olan bir $k$-seyrek $z$ vektörüne $x$'in bir **en iyi k terimli yaklaşım**ı (best k-term approximation) denir. Bu hata şudur:
$$ \sigma_k(x) = \min \{ \lVert x - z \rVert : \lVert z \rVert_0 \le k \} . $$ {#eq:sprs-sigma}
1-normundaki hata için $\sigma_k(x)_1 = \min \{ \lVert x - z \rVert_1 : \lVert z \rVert_0 \le k \}$ yazarız.
:::

::: lean def:sprs-sparse
:::

$\lVert x \rVert_0$ sayısı, bir norm gibi yazıldığı hâlde bir norm değildir: $\lVert 2x \rVert_0 = \lVert x \rVert_0$. Ama $\lVert x + z \rVert_0 \le \lVert x \rVert_0 + \lVert z \rVert_0$'dır.

En iyi bir yaklaşımı bulmak için önce onun desteğinin $S$ kümesini seçin. Desteği $S$ içinde olan en iyi $z$ için, $j \in S$ olduğunda $z_j = x_j$'dir ve hatanın karesi $\sum_{j \notin S} |x_j|^2$'dir. Demek ki büyüklüğü en büyük olan $k$ elemanı tutar, ötekilerin yerine $0$ koyarız. İki elemanın büyüklüğü aynı olduğunda birden çok en iyi yaklaşım bulunabilir. Aynı küme 1-normu için de en iyisidir.

$g_1, \dots, g_N$ bir ortonormal taban olmak üzere $f = \sum_j x_j g_j$ olsun. Parseval özdeşliği (@thm:hilb-parseval) gereğince $k$ terimli bir toplamın hatası, katsayılarının hatasıdır. Demek ki $\sigma_k(x)$, tabanın $k$ teriminin $f$ sinyaline ne kadar iyi yaklaştığını da söyler.

## 1-normundan bir sınır

Elemanlar azaldığında hata küçüktür. Büyüklüklerin toplamı bu azalışı ölçer.

::: theorem thm:sprs-stechkin (Stechkin sınırı) {lean="none: the bound needs the k largest entries of a vector and a comparison of their tail with the 1-norm, which has no short proof from Mathlib"}
$x \in \mathbb{K}^N$ ve $1 \le k \le N$ olsun. O zaman şu geçerlidir:
$$ \sigma_k(x) \le \frac{\lVert x \rVert_1}{2 \sqrt k} . $$ {#eq:sprs-stechkin}
:::

::: proof
Elemanların büyüklüklerini sıralayın: $c_1 \ge c_2 \ge \dots \ge c_N \ge 0$. $\alpha = \sum_{j \le k} c_j$ ve $\beta = \sum_{j > k} c_j$ olsun; o zaman $\alpha + \beta = \lVert x \rVert_1$ olur. $j > k$ için $c_j$ sayısı $c_1, \dots, c_k$'nin her birinden küçük ya da ona eşittir, dolayısıyla en çok onların $\frac\alpha k$ ortalamasıdır. Buradan şu çıkar:
$$ \sigma_k(x)^2 = \sum_{j > k} c_j^2 \le \frac\alpha k \sum_{j > k} c_j = \frac{\alpha\beta}{k} \le \frac{(\alpha + \beta)^2}{4k} . $$
Son adım $4\alpha\beta \le (\alpha + \beta)^2$'dir; bu, $(\alpha - \beta)^2 \ge 0$ olduğundan geçerlidir.
:::

@exr:sprs-equality alıştırmasına göre $\frac12$ sabiti küçültülemez. Sınırın neyi içermediğine dikkat edin: $N$ uzunluğunu. 1-normu küçük olan uzun bir vektör, az sayıda elemanı olan bir vektöre yakındır.

::: example ex:sprs-harmonic (1/j elemanları)
$j = 1, \dots, 1000$ için $x_j = \frac1j$ ve $k = 10$ olsun. En iyi yaklaşım $1, \frac12, \dots, \frac1{10}$'u tutar. Hatası $0.30687$'dir. 1-normu $7.48547$'dir, dolayısıyla sınır $\frac{7.48547}{2\sqrt{10}} = 1.18356$'dır. İkisi de yaklaşık olarak $k^{-1/2}$ gibi düşer (@fig:sprs-stechkin).
:::

::: figure fig:sprs-stechkin {fig=c6-sprs-stechkin width=0.62}
$(1, \frac12, \dots, \frac1{1000})$ vektörünün $k$ terimli en iyi yaklaşımının hatası ve @thm:sprs-stechkin teoreminin sınırı. İki eksen de logaritmiktir. Noktalar $k = 10$'u işaretler.
:::

Azalışın hızını bilirsek hatanın hızını elde ederiz. Azalan sıradaki büyüklükler $s > \frac12$ ile $c_j \le C j^{-s}$ koşulunu sağlasın. O zaman $\sigma_k(x)^2 \le C^2 \int_k^\infty t^{-2s} \, dt$'dir, dolayısıyla $\sigma_k(x) \le C (2s - 1)^{-1/2} k^{1/2 - s}$ olur. Sonraki kısım, sıçramaları olan fonksiyonlar için böyle hızlar bulur.

::: check chk:sprs-opening
1. $x = (0, 3, 0, -4)$ için $\lVert x \rVert_0$ ve $\sigma_1(x)$ nedir?
2. $x$'in elemanlarının sırasını değiştirdiğimizde $\sigma_k(x)$ neden değişmez?
3. $\lVert x \rVert_1 = 6$ olsun. @thm:sprs-stechkin teoremine göre en çok $0.5$'lik bir hata için kaç terim yeter?
:::
