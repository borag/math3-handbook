---
title: Kaç tane Liouville sayısı vardır
source: content/T8-diophantine-approximation/03-liouville-e-pi/02-dliu-set.md
source_hash: "a8d6ae87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Liouville sabiti bir sayıdır. Bu kısımda $\mathcal{L}$, bütün Liouville sayılarının kümesidir. Bu küme büyük müdür, küçük müdür? Baire teoremi ile Lebesgue ölçüsü zıt cevaplar verir.

$n \geq 1$ için şu kümeyi tanımlayalım:
$$ U_n = \bigcup_{q \geq 2}\ \bigcup_{p \in \mathbb{Z}}\Bigl(\frac pq - \frac1{q^n}, \frac pq + \frac1{q^n}\Bigr) \setminus \Bigl\{\frac pq\Bigr\} . $$ {#eq:dliu-open-sets}
Tanım gereğince $\mathcal{L} = \bigcap_{n \geq 1}U_n$ olur. $n$ büyüdükçe kümeler küçülür: $U_{n+1} \subseteq U_n$. @fig:dliu-covering aralıkların ne kadar hızlı küçüldüğünü gösterir.

::: figure fig:dliu-covering {fig=t8-dliu-covering width=0.95}
$2 \leq q \leq 8$ olmak üzere $[0, 1]$ içindeki $p/q$ kesirlerinin çevresindeki $q^{-n}$ yarıçaplı aralıklar; $n = 3$ ve $n = 4$ için. Birlikte $0.792$ ve $0.338$ uzunluklarını örterler.
:::

::: theorem thm:dliu-residual-null (Baire için büyük, Lebesgue için küçük) {lean="none: Mathlib has both halves, as eventually_residual_liouville and volume_setOfPred_liouville"}
$\mathcal{L}$ kümesi $\mathbb{R}$ içinde rezidüeldir ve Lebesgue ölçüsü sıfırdır.
:::

Bir [[residual-set]], yoğun açık kümelerin sayılabilir bir kesişimini içerir. Bu yüzden $\mathcal{L}$ kümesinin tümleyeni birinci kategoridendir, ama hemen hemen her sayı bu tümleyenin içindedir.

::: proof
Her $U_n$ açıktır. Her kesir, bir $q \geq 2$ paydasıyla yazılabilir, çünkü $p/1 = 2p/2$. Dolayısıyla verilen bir kesrin yakınındaki bütün noktalar, kesrin kendisi dışında, $U_n$ kümesindedir. Kesirler yoğundur, bu yüzden $U_n$ yoğundur. @prop:baire-residual-dense-open gereğince $\bigcap U_n = \mathcal{L}$ kümesi rezidüeldir.

Ölçü için $n \geq 4$ ve $x \in \mathcal{L} \cap [0, 1]$ olsun. Öyle $q \geq 2$ ve $p$ vardır ki $\lvert x - p/q\rvert < q^{-n} \leq 1/q$ olur. O zaman $-1 < p < q + 1$ olur, yani $p$, $q + 1$ tane olan $0, \dots, q$ sayılarından biridir. Bu aralıkların uzunluğu $2q^{-n}$'dir. Dolayısıyla $\mathcal{L} \cap [0, 1]$ kümesini örterler ve toplam uzunlukları şunu sağlar:
$$ \sum_{q=2}^{\infty}2(q+1)q^{-n} \leq 3\sum_{q=2}^{\infty}q^{1-n} \leq 3 \cdot 2^{2-n} . $$ {#eq:dliu-cover-sum}
Burada $q + 1 \leq \frac32q$ eşitsizliğini ve $t \geq 3$ için şu sınırı kullandık:
$$ \sum_{q=2}^{\infty}q^{-t} \leq 2^{-t} + \int_2^{\infty}\frac{dx}{x^t} = 2^{-t} + \frac{2^{1-t}}{t-1} \leq 2^{1-t} . $$ {#eq:dliu-tail}
@eq:dliu-cover-sum eşitsizliğinin sağ tarafı, $0$ sayısına yakınsar ($n \to \infty$). Dolayısıyla $\mathcal{L} \cap [0, 1]$ kümesinin ölçüsü sıfırdır. $x \in \mathcal{L}$ ve $k \in \mathbb{Z}$ ise, $p/q + k$ kesirleriyle $x + k \in \mathcal{L}$ olur. Dolayısıyla $\mathcal{L}$, $\mathcal{L} \cap [0, 1]$ kümesinin ötelemelerinin sayılabilir bir birleşimidir ve ölçüsü sıfırdır.
:::

@fig:dliu-baire içinde uzunluk küçülür, ama her $U_n$ her noktanın yakınına gelir. Aynı örtüler daha fazlasını verir. N6'daki Hausdorff boyutu, ölçüsü sıfır olan bir kümeyi daha ince bir ölçekte ölçer (@def:haus-dimension).

::: figure fig:dliu-baire {fig=t8-dliu-baire width=0.95}
$U_3$, $U_4$ ve $U_6$ kümelerinin $[0, 1]$ içinde $q \leq 30$ paydalarından gelen parçaları. Her tam $U_n$ kümesi açık ve yoğundur, ama çizilen parçaların uzunlukları $0.821$, $0.344$ ve $0.070$'tir.
:::

::: theorem thm:dliu-dimension-zero (Boyut sıfır) {lean="none: Mathlib has dimH, but not this statement"}
$\mathcal{L}$ kümesinin Hausdorff boyutu sıfırdır.
:::

::: proof
$s > 0$ olsun. $ns \geq 4$ koşulunu sağlayan $n$ için son ispattaki aralıkları kullanalım. Bu aralıklar $\mathcal{L} \cap [0, 1]$ kümesini örter ve çapları en çok $2 \cdot 2^{-n}$'dir; bu da $0$'a yakınsar. @eq:dliu-tail içinde $t = ns - 1$ alınırsa şu elde edilir:
$$ \sum_{q=2}^{\infty}(q+1)\bigl(2q^{-n}\bigr)^s \leq \tfrac32 \cdot 2^s\sum_{q=2}^{\infty}q^{1-ns} \leq \tfrac32 \cdot 2^s \cdot 2^{2-ns} \longrightarrow 0 \qquad (n \to \infty) . $$
@def:haus-measure gereğince $\mathcal{H}^s(\mathcal{L} \cap [0, 1]) = 0$ olur. Bu, her $s > 0$ için geçerlidir, dolayısıyla $\mathcal{L} \cap [0, 1]$ kümesinin boyutu $0$'dır. $\mathcal{L}$ kümesini oluşturan sayılabilir sayıdaki ötelemenin boyutu aynıdır ve @prop:haus-countable-stability, $\dim_H\mathcal{L} = 0$ sonucunu verir.
:::

Demek ki örtülerle bakıldığında $\mathcal{L}$, sayılabilir bir küme kadar küçüktür. Ama sayılabilir değildir, çünkü rezidüeldir ve sayılabilir bir küme birinci kategoridendir. @exr:dliu-tree doğrudan bir ispat verir.

## İki Liouville sayısının toplamları

Baire için büyük olan bir küme, ayna görüntülerinin her biriyle kesişir. Bunun, boyutu sıfır olan bir küme için imkânsız gibi görünen bir sonucu vardır.

::: theorem thm:dliu-erdos (Erdős) {lean="none: not in Mathlib"}
Her gerçek sayı iki Liouville sayısının toplamıdır.
:::

::: proof
$x \in \mathbb{R}$ olsun. $t \mapsto x - t$ dönüşümü $\mathbb{R}$'nin bir homeomorfizmasıdır. Yoğun açık kümeleri yoğun açık kümelere gönderir, dolayısıyla $\mathcal{L}$ kümesini rezidüel bir $x - \mathcal{L}$ kümesine gönderir. İki rezidüel kümenin kesişimi rezidüeldir ve @cor:baire-category gereğince boş değildir. Bir $u \in \mathcal{L} \cap (x - \mathcal{L})$ alalım. O zaman $u$ ve $v = x - u$ Liouville sayılarıdır ve $u + v = x$ olur.
:::

$x$ sayısı rasyonel olabilir. İspat hiçbir ikili bulmaz. Ondalık açılımı bilinen bir sayı için çoğu zaman bir ikili yazabiliriz.

::: example ex:dliu-third (Bir toplam olarak üçte bir)
$\frac13 = 0.333\dots$ sayısının rakamlarını bloklara ayıralım. $i$ numaralı basamaktaki rakam, en az bir $k \geq 1$ için $(2k-1)! \leq i < (2k)!$ ise $u$ sayısına gider. En az bir $k \geq 1$ için $(2k)! \leq i < (2k+1)!$ ise $v$ sayısına gider. $u$ ve $v$ sayılarının diğer bütün rakamları $0$'dır:
$$ u = 0.30000333333333333333333000\dots, \qquad v = 0.03333000000000000000000333\dots $$
Her basamak yalnız bir bloğa aittir, dolayısıyla $u + v = \frac13$ olur.

$u$'nun bir Liouville sayısı olduğunu görmek için onu $N = (2k)! - 1$ numaralı basamaktan sonra keselim ve $q = 10^N$ olsun. Sonraki $3$ rakamı $(2k+1)!$ numaralı basamaktadır, dolayısıyla şu geçerlidir:
$$ 0 < u - \frac pq < 10^{1 - (2k+1)!} \leq q^{-2k}, \qquad\text{çünkü}\quad (2k+1)! - 1 \geq 2k\bigl((2k)! - 1\bigr) . $$
Burada $k$ istediğimiz kadar büyüktür. $v$ için $(2k+1)! - 1$ numaralı basamaktan sonra keselim. Sonraki $3$ rakamı $(2k+2)!$ numaralı basamaktadır ve hata $q^{-(2k+1)}$ değerinin altındadır.
:::

::: pitfall pit:dliu-generic
“Hemen hemen her sayı” ile “rezidüel bir kümedeki her sayı” farklı önermelerdir. Hemen hemen her sayı, Liouville sayısı olmayan bir sayıdır, ama sayıların rezidüel bir kümesi Liouville sayılarından oluşur.
:::

::: check chk:dliu-set
1. $U_n$ kümesinin tanımı neden her aralıktan $p/q$ merkezini çıkarır?
2. $\mathcal{L}$ kümesinin hiçbir aralık içermediğini gösterin. İki gerekçe verin.
3. Her gerçek sayı üç Liouville sayısının toplamı mıdır? Her gerçek sayı iki Liouville sayısının farkı mıdır?
:::
