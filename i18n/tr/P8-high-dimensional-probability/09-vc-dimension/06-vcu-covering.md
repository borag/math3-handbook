---
title: Bir küme sınıfını örtmek
source: content/P8-high-dimensional-probability/09-vc-dimension/06-vcu-covering.md
source_hash: "4d118050"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:vcu-uniform içindeki $N$'nin logaritması, $\Pi(N)$ toplamın hepsi üzerinden alınan birleşimden gelir. Ama bu toplamların birçoğu neredeyse eşittir. Şimdi $\varepsilon$ ölçeğinde kaç kümenin farklı olduğunu ölçüyoruz.

$S$ üzerindeki bir $P$ dağılımı için iki ölçülebilir kümenin $L^2(P)$ içindeki uzaklığı şudur:
$$ d_P(A, A') = \lVert \mathbf{1}_A - \mathbf{1}_{A'} \rVert_{L^2(P)} = \sqrt{P(A \mathbin{\triangle} A')} . $$ {#eq:vcu-distance}
Yalnızca olasılığı $0$ olan bir küme üzerinde farklı olan iki kümenin uzaklığı $0$'dır. Böyle kümeleri bir nokta sayarız, böylece $\mathcal{A}$ bir metrik uzay olur. @def:rmn-covering içindeki $N(\mathcal{A}, d_P, \varepsilon)$ örtme sayılarını ve $P(\mathcal{A}, d_P, \varepsilon)$ paketleme sayılarını kullanırız. Yuvarlar açıktır ve merkezleri $\mathcal{A}$ içindedir. Üç girdili bir parantezin önündeki $P$ harfi paketleme sayısıdır, $d_P$ içindeki indis ise dağılımdır.

::: example ex:vcu-half-line-cover (Yarı doğrular)
$P$, $\mathbb{R}$ üzerinde yoğunluğu olan bir dağılım olsun ve $\mathcal{A}$, $(-\infty, t]$ yarı doğrularından oluşsun. O zaman $d_P$, dağılım fonksiyonunun iki değerinin farkının kareköküdür. Uzaklığı $\varepsilon$ olan bir paketlemenin $[0, 1]$ içindeki değerleri arasındaki farklar en az $\varepsilon^2$'dir, bu yüzden paketlemenin en çok $\varepsilon^{-2} + 1$ elemanı vardır. $\varepsilon = \frac1{10}$ için bu sayı $101$'dir, oysa sonsuz sayıda yarı doğru vardır. Bu durumda paketleme sayısı, $d = 1$ olmak üzere $\varepsilon^{-2d}$ gibi büyür.
:::

::: theorem thm:vcu-covering (Bir VC sınıfının örtme sayıları) {lean="none: Mathlib has covering numbers, but no VC dimension of an infinite class"}
$\mathcal{A}$, VC boyutu sonlu ve $d$ olan bir ölçülebilir kümeler sınıfı olsun. O zaman her $P$ dağılımı ve $0 < \varepsilon < 1$ için şu geçerlidir:
$$ N(\mathcal{A}, d_P, \varepsilon) \le P(\mathcal{A}, d_P, \varepsilon) \le \Big( \frac2\varepsilon \Big)^{7d} . $$ {#eq:vcu-covering}
:::

Üzerinde birçok farklı kümenin farklı kaldığı sonlu bir nokta kümesine ihtiyacımız var. Rastgele bir örneklem bunu sağlar ve örneklem üzerinde büyüme fonksiyonu kümelerin sayısını sınırlar.

::: proof
Birinci eşitsizlik @prop:rmn-packing ile verilir. İkincisi için $A_1, \ldots, A_k \in \mathcal{A}$ kümeleri $i \ne j$ için $P(A_i \mathbin{\triangle} A_j) \ge \varepsilon^2$ koşulunu sağlasın. $k \le (2/\varepsilon)^{7d}$ olduğunu gösteriyoruz. Bu, $k = 1$ için açıktır, o hâlde $k \ge 2$ olsun. O zaman $d \ge 1$ olur.

*Bütün kümeleri ayıran bir örneklem.* $m$, $m \ge 2 \varepsilon^{-2} \log k$ koşulunu sağlayan en küçük doğal sayı olsun ve dağılımı $P$ olan $m$ bağımsız nokta alalım. Bunlardan hiçbirinin $A_i \mathbin{\triangle} A_j$ içinde olmaması olasılığı en çok $(1 - \varepsilon^2)^m \le e^{-\varepsilon^2 m} \le k^{-2}$ olur. $k^2/2$'den az sayıda ikili vardır. Birleşim sınırı (@thm:union-bound) gereğince bütün ikililer en az $\frac12$ olasılıkla ayrılır. Demek ki $S$'nin öyle $m$ noktası vardır ki bu noktalarda $A_1, \ldots, A_k$ kümelerinin vektörlerinin hepsi birbirinden farklıdır ve $k \le \Pi(m)$ olur.

*$k$ için bir sınır.* $m < d$ ise $k \le 2^m < 2^d$ olur ve iddia geçerlidir. $m \ge d$ olsun. @eq:vcu-sauer gereğince $k \le (em/d)^d$ olur. $2 \varepsilon^{-2} \log k \ge 2 \log 2 > 1$ olduğundan $m \le 4 \varepsilon^{-2} \log k$ elde ederiz. $u = k^{1/d}$ koyalım, böylece $\log k = d \log u$ olur. O zaman şu geçerlidir:
$$ u \le \frac{em}{d} \le \frac{4e}{\varepsilon^2} \log u \le \frac{4e}{\varepsilon^2} \sqrt u , $$
çünkü $u \ge 1$ için $\log u \le \sqrt u$ olur. Demek ki $u \le (4e)^2 \varepsilon^{-4} \le 2^7 \varepsilon^{-7}$ olur; burada $16 e^2 = 118.2\ldots < 2^7$. Dolayısıyla $k = u^d \le (2/\varepsilon)^{7d}$ olur.
:::

Sınır, bir örneklemin $P_N$ ampirik ölçüsü için de geçerlidir. Supremumlar için bir kural gerekmez, çünkü ispat her seferinde yalnızca sonlu sayıda küme kullanır.

$7d$ üssü en iyisi değildir. David Haussler, $n$ nokta üzerindeki düzgün dağılım için keskin mertebeyi buldu. Bunu ispatsız ifade ediyoruz: @eq:vcu-distance içindeki uzaklıklarla paketleme sayısı en çok şu kadardır:
$$ e(d + 1) \Big( \frac{2e}{\varepsilon^2} \Big)^d $$ {#eq:vcu-haussler}
[@haussler1995]. @ex:vcu-half-line-cover gereğince $\varepsilon^{-2d}$ kuvveti $d = 1$ için doğrudur. @exr:vcu-haussler, $2(4e/\varepsilon^2)^d$ sınırını her dağılım için, yalnızca yaklaşık $4d/\varepsilon^2$ noktalık bir örneklemle ispatlar: $m$'nin seçimindeki $k$'nin logaritması gerekli değildir.

Demek ki $\log N(\mathcal{A}, d_P, \varepsilon)$ en çok $7d \log(2/\varepsilon)$ olur. Bölüm 10, bütün $1, \frac12, \frac14, \ldots$ ölçekleri için ağları birlikte kullanır ve $\log N$ çarpanını @thm:vcu-uniform içinden kaldırır.

::: check chk:vcu-covering
1. $P$, $[0, 1]$ üzerindeki düzgün dağılım olsun. Yarı doğruların sınıfı için $P(\mathcal{A}, d_P, \frac12)$ sayısını bulun.
2. $\{1, \ldots, n\}$ kümesinin bütün alt kümelerinin sınıfının VC boyutu $n$'dir. $P$, bu küme üzerindeki düzgün dağılım olsun. $\varepsilon \le 1/\sqrt n$ için $P(\mathcal{A}, d_P, \varepsilon)$ nedir? Bunu @eq:vcu-covering ile karşılaştırın.
3. İspat, $A_i$ kümelerinin sonlu sayıda olduğunu nerede kullanır?
:::
