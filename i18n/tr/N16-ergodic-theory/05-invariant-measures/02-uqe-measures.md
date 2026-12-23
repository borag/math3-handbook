---
title: "Değişmez ölçüler kümesi"
source: content/N16-ergodic-theory/05-invariant-measures/02-uqe-measures.md
source_hash: "ce21312b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M(X, T)$, $X$ üzerindeki Borel olasılık ölçülerinden $T$'nin koruduğu, yani $T_*\mu = \mu$ olan $\mu$ ölçülerinin kümesi olsun. Bunlar N10'daki değişmez integrallerdir.

::: proposition prop:uqe-integrals (Ölçüler ve integraller)
$X$ kompakt bir metrik uzay ve $T : X \to X$ sürekli olsun. $\mu \in M(X, T)$ için, $f \in C(X)$ olmak üzere $J_\mu(f) = \int f \, d\mu$ olsun. $\mu \mapsto J_\mu$ dönüşümü, $M(X, T)$'den $T$'nin [[invariant-integral|değişmez integral]]leri kümesine birebir örten bir dönüşümdür. Dolayısıyla $T$, ancak ve ancak $M(X, T)$'nin tek bir elemanı varsa tek türlü ergodiktir.
:::

::: proof
Her $J_\mu$ bir değişmez integraldir. Tersine, $J$ bir değişmez integral olsun. @thm:rmk-riesz gereğince $J = J_\mu$ olan tek bir $\mu$ Radon ölçüsü vardır ve $\mu(X) = J(1) = 1$'dir. $X$ üzerindeki her Borel olasılık ölçüsü bir Radon ölçüsüdür (@thm:rmk-regular). @prop:mps-integral gereğince sürekli fonksiyonları test etmek yeter, dolayısıyla $T$, $\mu$'yü korur.
:::

Her $f \in C(X)$ için integraller $\int f \, d\mu$'ye yakınsıyorsa bir olasılık ölçüleri dizisi $\mu$'ye [[weak-convergence-of-measures|zayıf yakınsar]]. Bu, $J_\mu$ fonksiyonelleri üzerindeki zayıf-yıldız topolojisidir ve orada bir metrikle verilir (@prop:wtop-sequential).

::: proposition prop:uqe-set (Kümenin biçimi)
$X$ kompakt bir metrik uzay ve $T : X \to X$ sürekli olsun. $M(X, T)$ kümesi boş değildir, dışbükeydir ve zayıf yakınsama için kompakttır.
:::

::: proof
@prop:wtop-invariant-measure gereğince boş değildir ve $T_*$ doğrusal olduğundan dışbükeydir. $\mu_n \in M(X, T)$ olsun. $J_{\mu_n}$ fonksiyonellerinin normu $1$'dir, dolayısıyla bir alt dizi zayıf-yıldız anlamında bir $J$ fonksiyoneline yakınsar (@prop:wtop-sequential). Bu fonksiyonel pozitiftir, $J(1) = 1$'dir ve $J(f \circ T) = J(f)$ limitte de geçerlidir. Demek ki $J$ bir değişmez integraldir ve @prop:uqe-integrals gereğince ölçüsü $M(X, T)$'dedir.
:::

::: example ex:uqe-square (Bir aralığın bir dönüşümü)
$[0, 1]$ üzerinde $Tx = x^2$ olsun. $M(X, T) = \{ (1 - s) \delta_0 + s \delta_1 : 0 \le s \le 1 \}$ olduğunu ileri sürüyoruz. $0$ ve $1$ sabit noktalar olduğundan $T$ bu ölçüleri korur. $\mu \in M(X, T)$ ve $f \in C[0, 1]$ olsun. $x < 1$ için $T^n x = x^{2^n} \to 0$ olur. [[dominated-convergence-theorem|Baskın yakınsaklık]] gereğince $\int f \, d\mu = \int f \circ T^n \, d\mu$ ifadesi $f(0) \, \mu([0, 1)) + f(1) \, \mu(\{1\})$ değerine yakınsar. Demek ki $s = \mu(\{1\})$ olmak üzere $\mu = (1 - s)\delta_0 + s\delta_1$ olur. Bu doğru parçasının yalnızca iki ucu ergodiktir.
:::

@fig:uqe-simplex, doğru parçası yerine bir üçgen gösterir.

::: figure fig:uqe-simplex {fig=n16-uqe-simplex width=0.95}
İki sabit noktası $a, b$ ve bir döngüsü $\{c, d\}$ olan bir dönüşüm. Sol: dönüşüm. Sağ: değişmez ölçüleri, köşeleri $\delta_a$, $\delta_b$ ve $\frac12(\delta_c + \delta_d)$ olan bir üçgen oluşturur. Bir noktadaki çubuklar, onun $a$, $b$ ve döngü üzerindeki ağırlıklarını gösterir.
:::

Dışbükey bir kümenin köşesi bir [[extreme-point-convex|uç nokta]]dır: $0 < s < 1$ ve kümenin iki farklı $\nu_1, \nu_2$ noktası ile $s\nu_1 + (1 - s)\nu_2$ biçiminde yazılamaz. $\nu \ll \mu$ ise, $\mu$ için sıfır ölçülü olan her kümenin $\nu$ için de sıfır ölçülü olması demektir.

::: lemma lem:uqe-continuous (Ergodik bir ölçünün altında hiçbir şey yoktur)
$\mu, \nu$, ölçülebilir bir uzay üzerinde olasılık ölçüleri olsun ve ölçülebilir bir $T$ dönüşümü ikisini de korusun. $\mu$ ergodikse ve $\nu \ll \mu$ ise $\nu = \mu$ olur.
:::

::: proof
$B$ ölçülebilir olsun. @thm:bkh-birkhoff gereğince $\mu$ için, dolayısıyla $\nu$ için de, hemen her yerde $A_N 1_B \to \mu(B)$ olur. $T$, $\nu$'yü koruduğundan $A_N 1_B$'nin $\nu$'ye göre integrali $\nu(B)$'dir. Baskın yakınsaklık gereğince $\nu(B) = \mu(B)$ olur.
:::

::: theorem thm:uqe-extreme (Uç noktalar ergodik ölçülerdir)
$X$ kompakt bir metrik uzay ve $T : X \to X$, tersinir olsun ya da olmasın, sürekli olsun.

1. Bir $\mu \in M(X, T)$ ölçüsü, ancak ve ancak $M(X, T)$'nin bir uç noktası ise ergodiktir.
2. İki farklı $\mu, \nu \in M(X, T)$ ergodik ölçüsü [[mutually-singular-measures|karşılıklı tekil]]dir.
:::

::: proof
1. $\mu$'nün ergodik olmadığını varsayalım. O zaman $T^{-1}A = A$ ve $0 < \mu(A) < 1$ olan bir $A$ Borel kümesi vardır. $s = \mu(A)$ olsun. $\nu_1(B) = \frac1s \mu(A \cap B)$ ve $\nu_2(B) = \frac{1}{1 - s} \mu(B \setminus A)$ olsun. $A \cap T^{-1}B = T^{-1}(A \cap B)$ olduğundan $T$ dönüşümü $\nu_1$'i, aynı biçimde $\nu_2$'yi de korur. Bunlar $A$ üzerinde farklıdır ve $\mu = s\nu_1 + (1 - s)\nu_2$'dir, dolayısıyla $\mu$ uç nokta değildir.
Şimdi $\mu$ ergodik olsun ve $0 < s < 1$ ile $\nu_1, \nu_2 \in M(X, T)$ için $\mu = s\nu_1 + (1 - s)\nu_2$ olsun. O zaman $\nu_1 \ll \mu$ ve $\nu_2 \ll \mu$ olur, @lem:uqe-continuous gereğince de $\nu_1 = \mu = \nu_2$ olur. Demek ki $\mu$ bir uç noktadır.
2. $\mu(B) \ne \nu(B)$ olan bir $B$ Borel kümesi vardır. $E$, $A_N 1_B(x) \to \mu(B)$ olan $x$ noktalarının Borel kümesi olsun. @thm:bkh-birkhoff gereğince $\mu(E) = 1$'dir. $\nu$'ye göre hemen hemen her $x$ için limit $\nu(B)$'dir, dolayısıyla $\nu(E) = 0$ olur.
:::

::: corollary cor:uqe-one-ergodic (Ergodik ölçünün yalnız bir tane olması yeter)
$X$ kompakt bir metrik uzay ve $T : X \to X$ sürekli olsun. O zaman $T$'nin $M(X, T)$'de bir ergodik ölçüsü vardır. Yalnız bir tane varsa $M(X, T)$'nin yalnız bir elemanı vardır.
:::

::: proof
@prop:uqe-set gereğince $\mu \in M(X, T)$ olan $J_\mu$ fonksiyonelleri, $C(X)^*$ içinde zayıf-yıldız topolojisi için kompakt olan, boş olmayan dışbükey bir küme oluşturur. Krein ve Milman teoremi (@thm:wtop-krein-milman) gereğince bu küme, uç noktalarının dışbükey zarfının kapanışıdır. @thm:uqe-extreme gereğince bunlar ergodik ölçülerdir. Yalnız bir tane varsa zarfı tek bir noktadır.
:::

Demek ki tek türlü ergodik bir dönüşüm, biricik ölçüsü için ergodiktir ve bu, adı açıklar.

::: check chk:uqe-measures
1. $[0, 1]$ üzerindeki $Tx = \frac x2$ için ve üç noktalı bir kümenin birim dönüşümü için $M(X, T)$'yi bulun.
2. $\mu, \nu$, $T$'nin iki farklı ergodik ölçüsü olsun. $\frac12(\mu + \nu)$ ergodik midir? Buna karar verdiren bir değişmez küme söyleyin.
3. İkiye katlama dönüşümü $m$'yi ve $\delta_0$'ı korur. @thm:uqe-extreme teoreminin 2. maddesindeki gibi, $m(E) = 1$ ve $\delta_0(E) = 0$ olan bir $E$ kümesi verin.
:::
