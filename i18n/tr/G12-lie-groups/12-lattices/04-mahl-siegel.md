---
title: "Siegel kümeleri"
source: content/G12-lie-groups/12-lattices/04-mahl-siegel.md
source_hash: "0f79b6b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n = 2$ için, işaret farkıyla, hemen hemen her yörüngeyle bir kez kesişen bir küme biliyoruz. Daha büyük $n$ için böyle bir küme karmaşıktır. Sonlu bir hacim için daha azı gerekir: ölçüsü sonlu olan ve her yörüngeyle en az bir kez kesişen bir küme. @lem:mahl-count gereğince bu yeter.

::: definition def:mahl-siegel-set (Siegel kümesi)
$SL(n, \mathbb{R})$'nin [[siegel-set|**Siegel kümesi**]] (Siegel set), $k \in K$, $a \in A$, $n \in N$ olan ve şunu sağlayan $g = kan$ çarpımlarının $\mathfrak{S}$ kümesidir:
$$ \frac{a_i}{a_{i + 1}} \le \frac{2}{\sqrt3} \quad (1 \le i < n) , \qquad |n_{ij}| \le \frac12 \quad (i < j) . $$ {#eq:mahl-siegel-set}
:::

::: lean def:mahl-siegel-set
:::

Koşullar birbirinden bağımsızdır. Bu, $\mathfrak{S}$ üzerinde integral almayı kolaylaştırır. $g$'nin sütunlarındaki $v_1, \dots, v_n$ tabanı cinsinden $a_i$ sayısı, $v_i$'nin $v_1, \dots, v_{i - 1}$'in gerdiği uzaya uzaklığıdır. Birinci koşul, bu uzaklıkların fazla hızlı azalmadığını söyler.

::: theorem thm:mahl-siegel (Tabanların indirgenmesi) {lean="none: Siegel sets are not in Mathlib"}
$SL(n, \mathbb{R}) = \mathfrak{S} \cdot SL(n, \mathbb{Z})$'dir. Başka bir deyişle, $\mathbb{R}^n$'de eş hacmi $1$ olan her kafesin, @eq:mahl-siegel-set koşullarını sağlayan pozitif yönlü bir tabanı vardır.
:::

::: proof
$\Lambda$, $n$ boyutlu bir $E$ Öklid uzayında, eş hacmi herhangi bir sayı olan bir kafes olsun. $n$ üzerinde tümevarımla, $\Lambda$'nın, @eq:mahl-siegel-set koşullarını sağlayan ve birinci vektörü sıfırdan farklı en kısa vektörlerden biri olan bir tabanı olduğunu gösteriyoruz. Burada $a_i$, $n_{ij}$, @eq:mahl-gram içindeki sayılardır. $n = 1$ için gösterilecek bir şey yoktur.

$n \ge 2$ olsun ve $v_1$, $a_1 = |v_1|$ ile, sıfırdan farklı en kısa vektörlerden biri olsun. $p$, $E$'den $E' = v_1^\perp$'e ortogonal izdüşüm olsun. $w \in \Lambda$ ve $p(w) \ne 0$ olsun. $w$'ye, $|x| \le \frac12$ ile $w = xv_1 + p(w)$ olacak biçimde $v_1$'in bir katını ekliyoruz. $|w| \ge |v_1|$ olduğundan
$$ |p(w)|^2 = |w|^2 - x^2|v_1|^2 \ge \tfrac34|v_1|^2 . $$ {#eq:mahl-projection}
Demek ki $\Lambda' = p(\Lambda)$'nın sıfırdan farklı elemanlarının uzunluğu en az $\frac{\sqrt3}{2}a_1$'dir. Dolayısıyla $\Lambda'$ ayrıktır ve $E'$'yi gerer; bu yüzden @lem:gexp-discrete gereğince $E'$'de bir kafestir. Tümevarım gereğince @eq:mahl-siegel-set koşullarını sağlayan bir $v_2', \dots, v_n'$ tabanı vardır ve $a_2 = |v_2'| \ge \frac{\sqrt3}{2}a_1$'dir.

$j \ge 2$ için $p(v_j) = v_j'$ olan $v_j \in \Lambda$ seçin. $\Lambda$'nın, $p$'nin çekirdeğindeki elemanları $v_1$'in katlarıdır, çünkü $v_1$ en kısa vektörlerden biridir. Demek ki $v_1, \dots, v_n$, $\Lambda$'nın bir tabanıdır. $v_j$'ye hâlâ $v_1$'in katlarını ekleyebiliriz ve bunu $|n_{1j}| \le \frac12$ olacak biçimde yapıyoruz. $i \ge 2$ olan öteki $a_i$, $n_{ij}$ sayıları $v_2', \dots, v_n'$ tabanınınkilerdir. Tümevarım böylece biter.

Tabanın yönlendirmesi yanlışsa $v_n$'nin yerine $-v_n$ koyun. O zaman yalnızca $k_n$ ve $n_{in}$'lerin işaretleri değişir. Eş hacim $1$ ise sütunları bunlar olan $g$ matrisi $SL(n, \mathbb{R})$'de ve $\mathfrak{S}$'dedir.
:::

::: corollary cor:mahl-hermite (Hermite sınırı) {lean="none: the proof needs the reduction to a Siegel set, which this library has not stated yet"}
$\mathbb{R}^n$'de eş hacmi $1$ olan her kafesin, uzunluğu en çok $(4/3)^{(n - 1)/4}$ olan sıfırdan farklı bir vektörü vardır.
:::

::: proof
Son ispatın tabanını alın. $a_i \ge (\frac{\sqrt3}{2})^{i - 1}a_1$ ve $\prod a_i = 1$'den $1 \ge a_1^n(\frac{\sqrt3}{2})^{n(n - 1)/2}$ elde ederiz. Demek ki $a_1 \le (\frac{2}{\sqrt3})^{(n - 1)/2}$'dir.
:::

Hermite bu sınırı, Kısım 12.7'nin diliyle, kuadratik formlar için kullandı [@hermite1851]. Her $n \ge 3$ için daha iyi sınırlar bilinir, ama burada bu yeter.

::: theorem thm:mahl-finite-volume ($SL(n, \mathbb{Z})$ bir kafestir) {lean="none: not in Mathlib"}
$n \ge 2$ için $SL(n, \mathbb{Z})$ grubu $SL(n, \mathbb{R})$'de bir kafestir. $K$'nin kütlesi $1$ ve $da = \prod dt_i/t_i$ olmak üzere @eq:mahl-kan ölçüsüyle eş hacmi en çok şudur:
$$ \mu_G(\mathfrak{S}) = \prod_{i = 1}^{n - 1} \frac{1}{i(n - i)} \Big( \frac{2}{\sqrt3} \Big)^{i(n - i)} . $$ {#eq:mahl-siegel-volume}
:::

::: proof
@lem:mahl-kan lemmasının koordinatlarında $\mathfrak{S}$ üzerindeki integral bir çarpımdır. $K$ üzerindeki integral $1$'dir ve her $n_{ij}$, $1$ verir. $t_i$ sayısı $\int_0^{2/\sqrt3} t^{i(n - i)} \, dt/t$ verir; bu, $i(n - i) > 0$ olduğundan sonludur. @thm:mahl-siegel gereğince $\mathfrak{S}$ kümesi her yan kümeyle kesişir. Demek ki @lem:mahl-count, $\operatorname{covol}(\Gamma) \le \mu_G(\mathfrak{S}) < \infty$ verir.
:::

$i(n - i)$ üsleri $\rho(a)$'dan gelir. $t_1 \cdots t_{n - 1} = a_1/a_n$ olduğundan, büyük bir $a_n$'nin yanındaki küçük bir $a_1$ en az bir $t_i$'yi küçük yapar ve orada $SL(n, \mathbb{R})$'nin Haar ölçüsünün kütlesi azdır. $X_n$ kompakt olmadığı hâlde hacmin sonlu olmasının nedeni budur.

::: example ex:mahl-siegel-overlap ($n = 2$ için örtüşme)
$n = 2$ için koşullar $|x| \le \frac12$ ve $y \ge \frac{\sqrt3}{2}$ olduğunu söyler. Bu şerit $\mathcal{F}$'yi içerir (@fig:mahl-siegel) ve alanı $\frac{2}{\sqrt3} \approx 1.1547$'dir. $\mathcal{F}$'nin alanı $\frac\pi3 \approx 1.0472$'dir. Şeridin $|\tau| < 1$ olan noktalarının, $\tau \mapsto -1/\tau$ ile, $\mathcal{F}$'de ikinci bir kopyası vardır. Demek ki şerit, bütün kafeslerin $(1.1547 - 1.0472)/1.0472 \approx \%10.3$ kadarlık bir kısmını iki kez sayar.

$n = 3$ için @eq:mahl-siegel-volume sınırı $(\frac12 \cdot \frac43)^2 = \frac49$'dur.
:::

::: figure fig:mahl-siegel {fig=g12-mahl-siegel width=0.8}
Solda: $n = 2$ için Siegel kümesi, içinde $\mathcal{F}$ olan bir şerittir. Yayın altındaki açık renkli kısımlar iki kez sayılır. Sağda: bu kısımların $\tau \mapsto -1/\tau$ altındaki görüntüleri $\mathcal{F}$'nin içindedir.
:::

::: check chk:mahl-siegel
1. $(1, 0)$, $(\frac12, \frac{\sqrt3}{2})$ tabanının Siegel koşullarını sağladığını ve eşitliğin iki kez geçerli olduğunu gösterin.
2. İspat neden $v_1$ olarak en kısa bir vektör alır? Neyi kullanır?
3. $n = 4$ için @eq:mahl-siegel-volume sınırını hesaplayın.
:::
