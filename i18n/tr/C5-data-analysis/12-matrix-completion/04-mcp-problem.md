---
title: "Tamamlama problemi"
source: content/C5-data-analysis/12-matrix-completion/04-mcp-problem.md
source_hash: "68c7bb5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım problemi ifade eder, düşük rankın yetmediğini gösterir ve nükleer normun gizli elemanları ne zaman tam olarak bulduğunu belirtir.

## Örnekleme

::: definition def:mcp-sampling (Örnekleme operatörü)
$\Omega \subseteq \{1, \dots, m\} \times \{1, \dots, n\}$ bir konum kümesi olsun. $P_\Omega$ **örnekleme operatörü** (sampling operator), $\Omega$ içindeki elemanları tutar, ötekileri sıfır yapar: $(i, j) \in \Omega$ için $P_\Omega(A)_{ij} = A_{ij}$, değilse $0$'dır. Tümleyeni $P_{\Omega^\perp} = I - P_\Omega$'dır. Bernoulli modelinde her konum, ötekilerden bağımsız olarak, $q$ olasılığıyla $\Omega$ içindedir.
:::

::: lean def:mcp-sampling
:::

$P_\Omega$, $\mathbb{R}^{m \times n}$'nin, $\Omega$ dışında sıfır olan matrisler üzerine ortogonal izdüşümüdür: $P_\Omega^2 = P_\Omega$ ve $\langle P_\Omega(A), B \rangle = \langle A, P_\Omega(B) \rangle$. @sec:mcp-opening kısmındaki maskeler, $q = f$ ile Bernoulli modeline uyar.

Bilinmeyen düşük ranklı bir $M$ için $P_\Omega(M)$ verildiğinde doğal problem, örneklerle uyuşan en küçük ranklı matrisi sorar. Rank dışbükey değildir ve bu problem genel olarak zordur. Dışbükey gevşetmesi şudur:
$$ \text{minimize edin: } \lVert Z \rVert_* \quad \text{kısıtlar:} \quad P_\Omega(Z) = P_\Omega(M) . $$ {#eq:mcp-nuclear-min}

## Tamamlanamayan matrisler

::: proposition prop:mcp-unrecoverable (Geri kazanılamayan matrisler)
$\Omega$, $\mathbb{R}^{m \times n}$ içinde $q < 1$ ile Bernoulli modeline uysun.

1. $M = e_1 e_1^{\mathsf T}$ için $1 - q$ olasılıkla $P_\Omega(M) = P_\Omega(0)$ olur. Bu olay gerçekleştiğinde, örnekleri bir matrise gönderen hiçbir kural hem $M$ için $M$'yi hem de $0$ için $0$'ı döndürmez.
2. $\Omega$'nın $i$ satırında hiçbir konumu yoksa ve $M$'nin $i$ satırı sıfır değilse, $M$'nin $i$ satırını iki katına çıkaran $M'$ matrisi için $M' \ne M$, $\operatorname{rank} M' = \operatorname{rank} M$ ve $P_\Omega(M') = P_\Omega(M)$ olur. $i$ satırı $(1 - q)^n$ olasılıkla boştur.
:::

::: lean prop:mcp-unrecoverable
:::

İspat @exr:mcp-unrecoverable alıştırmasıdır. Madde 1, kütlesi birkaç elemanda toplanan bir matrisin hemen hemen bütün elemanları gerektirdiğini söyler. Madde 2, her satırın ve her sütunun bir örnek içermesi gerektiğini söyler. Birleşim sınırı gereğince $m$ satırın hepsi en az $1 - m (1 - q)^n \ge 1 - m e^{-q n}$ olasılıkla bir örnek içerir ve bu, $q n$'nin $\log m$ mertebesinde olmasını ister. Demek ki, kupon toplama problemindeki gibi, rankı bir olan matrisler için bile yaklaşık $n \log n$ örnek gerekir.

@fig:mcp-coherent içindeki resim, 12 tohumlu, $f = \frac12$ oranlı $10 \times 10$ maske üzerinde, rankı bir olan iki tür matrisi gösterir. Maske 47 elemanı gözler, $(1, 1)$ elemanını gözlemez. $e_1 e_1^{\mathsf T}$ matrisi sıfır gibi görünür. Elemanları $\pm 1$ olan $x y^{\mathsf T}$ matrisinin her satırında ve sütununda bir örnek vardır. Örnekleri $x_i y_j$ çarpımlarını belirler; bir örnekler zinciri boyunca da $x$ ve $y$'nin her işaretini, $x y^{\mathsf T}$'yi değiştirmeyen ortak bir işaret farkıyla belirler.

::: figure fig:mcp-coherent {fig=c5-mcp-coherent width=0.9}
Rankı bir olan iki $10 \times 10$ matris; gözlenen 47 elemanın üzerinde noktalar vardır. (a) Sıfırdan farklı tek elemanı gizli olan $e_1 e_1^{\mathsf T}$. (b) Elemanları $+1$ (mavi) ve $-1$ (turuncu) olan, işaretleri 7 tohumuyla çekilmiş $x y^{\mathsf T}$.
:::

## Eşevresizlik

İki matrisin farkı, satır ve sütun uzaylarının koordinat vektörlerinden ne kadar uzak olduğudur.

::: definition def:mcp-incoherence (Eşevrelilik)
$\mathcal{U}$, $\mathbb{R}^n$'nin, boyutu $r \ge 1$ ve ortogonal izdüşümü $P_{\mathcal U}$ olan bir alt uzayı olsun. Eşevreliliği şudur:
$$ \mu(\mathcal{U}) = \frac{n}{r} \max_{1 \le i \le n} \lVert P_{\mathcal U} e_i \rVert^2 . $$
Bu sayı $1 \le \mu(\mathcal{U}) \le n / r$ eşitsizliğini sağlar. Eşevreliliği küçük olan bir alt uzaya **eşevresiz** (incoherent), bir matrisin satır ve sütun uzaylarının eşevreliliğinin küçük olmasına ise **eşevresizlik** (incoherence) denir.
:::

::: lean def:mcp-incoherence
:::

$\sum_i \lVert P_{\mathcal U} e_i \rVert^2 = \operatorname{tr} P_{\mathcal U} = r$ olduğundan en büyük terim en az $r / n$'dir; ayrıca $\lVert P_{\mathcal U} e_i \rVert \le 1$'dir; sınırlar bu yüzden geçerlidir. $e_1$'in gerdiği uzayın eşevreliliği en büyüktür: $n$. $x y^{\mathsf T}$'nin sütunlarını içeren, $(1, \dots, 1)$'in gerdiği uzayın eşevreliliği ise en küçüktür: 1.

## Geri kazanma teoremi

Sıradaki teorem, Candès ve Recht'in sonucunun Recht'in verdiği biçimidir. Onu ispatsız veriyoruz. Teoremde $M$'nin indirgenmiş tekil değer ayrışımı $U \Sigma V^{\mathsf T}$'dir ve $\lVert A \rVert_\infty$ en büyük $|A_{ij}|$'dir.

::: theorem thm:mcp-recovery (Tam geri kazanma) {lean="none: the proof uses the noncommutative Bernstein inequality and the golfing scheme, and Mathlib has no concentration inequalities for random matrices"}
$n_1 \le n_2$ olmak üzere $M \in \mathbb{R}^{n_1 \times n_2}$'nin rankı $r$ olsun. Sütun uzayının ve satır uzayının eşevreliliğinin en çok $\mu_0$ olduğunu ve $\lVert U V^{\mathsf T} \rVert_\infty \le \mu_1 \sqrt{r / (n_1 n_2)}$ olduğunu varsayalım. $\Omega$, düzgün dağılımla rastgele seçilen $m$ konum içersin. Bir $\beta > 1$ için
$$ m \ge 32 \max(\mu_1^2, \mu_0) \, r (n_1 + n_2) \, \beta \log^2 (2 n_2) , $$
ise en az $1 - 6 \log(n_2) (n_1 + n_2)^{2 - 2\beta} - n_2^{2 - 2\sqrt\beta}$ olasılıkla $M$, @eq:mcp-nuclear-min probleminin tek çözümüdür [@recht2011].
:::

Örnek sayısı, serbestlik derecesinin mertebesi olan $r (n_1 + n_2)$ ile $\log^2 n_2$'nin ve eşevreliliklerin çarpımıdır. @prop:mcp-unrecoverable önermesinin 2. maddesi, bir $\log n_2$ çarpanının kaldırılamayacağını gösterir. Candès ve Tao, $n_1 = n_2 = n$ için $\mu_0 n r \log n$ mertebesinde örneğin gerekli olduğunu gösterdi, dolayısıyla teorem olabilecek en iyiye yakındır [@candes2010]. Teorem $m$ konumu düzgün dağılımla örnekler, bizim maskelerimiz ise her konumu bağımsız olarak $q$ olasılığıyla tutar. $q$, $m / (n_1 n_2)$'nin biraz üstündeyse, örneğin $q n_1 n_2 \ge 2 m$ ise, maskeler yüksek olasılıkla en az $m$ konum içerir. O zaman teorem onlar için biraz daha küçük bir olasılıkla geçerlidir [@candes2010].

@fig:mcp-phase içindeki resim teoremi, rankı $r$ olan simüle edilmiş $30 \times 30$ boyutlu $A B^{\mathsf T}$ matrisleri üzerinde test eder; $t = 0, \dots, 4$ denemeleri için $A$ ve $B$'nin standart normal elemanları $1000 r + t$ tohumuyla çekilir, maskelerin tohumu $2000 r + t$'dir. Son cezası küçük olan @sec:mcp-soft-impute kısmındaki soft-impute, @eq:mcp-nuclear-min problemine yaklaşır. Rankı 1 olan bir matris $f = 0.5$'ten başlayarak beş denemenin hepsinde geri kazanılır. Rankı 6 olan bir matris beş denemenin hepsinde yalnızca $f = 0.9$'da geri kazanılır. Sınır, teoremin söylediği gibi, serbestlik derecesi sayımının sağındadır.

::: figure fig:mcp-phase {fig=c5-mcp-phase width=0.95}
Rankı $r$ olan $30 \times 30$ matrislerin, gözlenen $f$ oranında simüle edilmiş geri kazanılması: beş denemeden, bağıl hatası $10^{-3}$'ün altında olanların sayısı. Kesikli eğri $r (2n - r) / n^2$'dir, yani serbestlik derecesinin oranıdır.
:::

::: check chk:mcp-problem
1. $\mathbb{R}^4$ içinde $e_1 + e_2$'nin gerdiği uzayın eşevreliliğini bulun.
2. $100 \times 100$ boyutlu bir maskede $q = 0.05$'tir. En az bir satırın boş olma olasılığını sınırlayın.
3. Teorem neden hem satır uzayı hem de sütun uzayı üzerinde bir koşul gerektirir?
:::
