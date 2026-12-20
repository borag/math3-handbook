---
title: Alıştırmalar
source: content/N6-measure/03-lebesgue-measure/exercises.md
source_hash: "5048f452"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:omeas-rationals-cover {level=1}
$q_1, q_2, \dots$, $[0, 1]$ içindeki rasyonel sayıların bir listesi olsun.

1. Bunların ilk onunu, toplam uzunluğu en çok $0.01$ olan aralıklarla örtün ve bütün aralıkların toplam uzunluğunun en çok $0.01$ kalması için nasıl devam edileceğini söyleyin.
2. $[0, 1]$ içindeki irrasyonel sayıların dış ölçüsünün $1$ olduğunu gösterin.
:::

::: exercise exr:omeas-floor {level=1}
$F(x) = \lfloor x \rfloor$ olsun. $\mu_F((0, \frac52])$, $\mu_F([0, 1))$ ve $\mu_F(\{3\})$ değerlerini bulun. Her Borel kümesi $B$ için $\mu_F(B)$ değerinin $B$ içindeki tam sayıların sayısı olduğunu gösterin.
:::

::: exercise exr:omeas-simple-outer {level=2}
$X = \{1, 2, 3\}$ olsun. Aşağıdaki küme fonksiyonlarının her birinin bir dış ölçü olduğunu kontrol edin ve Carathéodory ölçülebilir kümelerinin hepsini bulun.

1. $\mu^*(\emptyset) = 0$ ve $E \ne \emptyset$ için $\mu^*(E) = 1$.
2. $\mu^*(\emptyset) = 0$, $E$ bir ya da iki noktalıysa $\mu^*(E) = 1$ ve $\mu^*(X) = 2$.
3. $1 \in E$ ise $\mu^*(E) = 1$, aksi hâlde $\mu^*(E) = 0$.
:::

::: exercise exr:omeas-stieltjes-points {level=2}
$F$ artan ve sağdan sürekli olsun. $F(a-)$, $x$ değeri $a$'ya artarak yakınsarken $F(x)$'in limitini göstersin.

1. $\mu_F(\{a\}) = F(a) - F(a-)$, $\mu_F((a, b)) = F(b-) - F(a)$ ve $\mu_F([a, b]) = F(b) - F(a-)$ olduğunu gösterin.
2. $\mu_F$'nin ancak ve ancak $F$ sürekliyse atomu olmadığını gösterin.
3. $\mu_F$'nin en çok sayılabilir çoklukta atomu olduğunu gösterin.
:::

::: exercise exr:omeas-left-continuous {level=2}
$x \le 0$ için $F(x) = 0$ ve $x > 0$ için $F(x) = 1$ olsun. Bu $F$ artandır ama sağdan sürekli değildir. @def:omeas-stieltjes içindeki gibi aralıklar üzerinde $\mu_0((a, b]) = F(b) - F(a)$ tanımlayın.

1. $(0, 1]$ kümesini, $\sum_j \mu_0((a_j, b_j]) \ne \mu_0((0, 1])$ olacak biçimde ayrık $(a_j, b_j]$ aralıklarının birleşimi olarak yazın. Demek ki $\mu_0$ bir ön ölçü değildir.
2. $\tilde F$, $0$ dışında $F$'ye eşit olan sağdan sürekli fonksiyon olsun. $\mu_{\tilde F}$ hangi ölçüdür?
:::

::: exercise exr:omeas-finite-union {level=2}
$E \subseteq \mathbb{R}$ Lebesgue ölçülebilir olsun, $m(E) < \infty$ olsun ve $\varepsilon > 0$ verilsin. $m(E \triangle J) < \varepsilon$ olacak biçimde açık aralıkların sonlu bir birleşimi $J$ bulunduğunu gösterin. @thm:omeas-regularity sonucunu ve $\mathbb{R}$'nin her açık alt kümesinin açık aralıkların sayılabilir ayrık birleşimi olduğu bilgisini kullanın.
:::

::: exercise exr:omeas-quantile-examples {level=2}
@prop:omeas-quantile içindeki kantil fonksiyonu $G$'yi bulun ve her durumda bir $B$ kümesi için @eq:omeas-quantile eşitliğini kontrol edin.

1. $F$, $1, 2, \dots, 6$ noktalarında $\frac16$ sıçramaları olan hilesiz bir zarın dağılım fonksiyonudur.
2. $F$, $[0, 1]$ üzerindeki Cantor fonksiyonudur; $x < 0$ için $F = 0$ ve $x > 1$ için $F = 1$. $G(\frac12)$ ve $G(\frac14)$ değerlerini bulun ve her $u \in (0, 1)$ için $G(u)$ değerinin Cantor kümesi içinde olduğunu gösterin.
:::

::: exercise exr:omeas-dyadic-counts {level=2 compute=true}
$A_k(K)$, @alg:omeas-dyadic içindeki gibi, $K \subseteq \mathbb{R}^2$ kümesinin dış dyadik alanı olsun.

1. Her kompakt küme $K$ için $A_k(K) \to m(K)$ olduğunu gösterin. İç sayımları da gerektiren @prop:omeas-jordan ile karşılaştırın.
2. `examples/N6/outer` içindeki `DyadicCounts` programını birim daire için çalıştırın. Dış ve iç alanlar arasındaki fark ilk kez hangi $k$ için $0.01$'in altına düşüyor?
3. Programı, @sec:omeas-rn içindeki şişman Cantor şeridi $S \times [0, 1]$ için $k \le 10$ olacak biçimde çalıştırın. $k$ değeri $2$ arttığında $A_k - \frac12$ hatası nasıl değişiyor? Daire ile karşılaştırın.
:::

::: exercise exr:omeas-lean {level=2 lean=true}
Mathlib ile Lean'de `volume`, `ℝ` üzerindeki Lebesgue ölçüsüdür. Şunları ispatlayın:

1. `volume (Set.Icc (1 : ℝ) 3) = 2`;
2. her `a : ℝ` için `volume ({a} : Set ℝ) = 0`;
3. `volume (Set.Ioc (0 : ℝ) 1 ∪ Set.Ioc 2 4) = 3`.

`Real.volume_Icc`, `Real.volume_Ioc`, `MeasureTheory.measure_singleton` ve `MeasureTheory.measure_union` ifadelerini kullanın.
:::

::: exercise exr:omeas-lebesgue-original {level=3}
$A \subseteq [a, b]$ olsun. $A$ kümesinin ancak ve ancak @eq:omeas-lebesgue-original eşitliği sağlanırsa Lebesgue ölçülebilir olduğunu gösterin. Zor yön için, $[a, b]$ içinde $G \supseteq A$ ve $H \supseteq [a, b] \setminus A$ olan, $m(G) = m^*(A)$ ve $m(H) = m^*([a, b] \setminus A)$ sağlayan Borel kümeleri alın ve $G \cap H$ kümesine bakın.
:::

::: exercise exr:omeas-completion {level=3}
$\mu_0$, $X$ kümesinin alt kümelerinden oluşan bir $\mathcal{A}$ küme cebiri üzerinde $\sigma$-sonlu bir ön ölçü olsun, $\mu^*$ onun @eq:omeas-induced-outer dış ölçüsü olsun ve $\mu$, @thm:omeas-extension içindeki $\mathcal{M}_{\mu^*}$ üzerindeki ölçü olsun.

1. $E \in \mathcal{M}_{\mu^*}$ ve $\mu(E) < \infty$ olsun. $E \subseteq B$ ve $\mu(B \setminus E) = 0$ olacak biçimde bir $B \in \sigma(\mathcal{A})$ bulunduğunu gösterin.
2. Her $E \in \mathcal{M}_{\mu^*}$ kümesinin $B \setminus N$ biçiminde olduğunu gösterin; burada $B \in \sigma(\mathcal{A})$ ve $N$, $\mu(Z) = 0$ olan bir $Z \in \sigma(\mathcal{A})$ kümesinin alt kümesidir.
3. Bu, $\mathcal{L}$ ve Borel kümeleri için ne söylüyor?
:::

::: exercise exr:omeas-non-borel {level=3}
$c$ Cantor fonksiyonu olsun ve $x \in [0, 1]$ için $\varphi(x) = x + c(x)$ olsun.

1. $\varphi$ fonksiyonunun $[0, 1]$ kümesini $[0, 2]$ üzerine gönderen sürekli ve kesin artan bir dönüşüm olduğunu ve Cantor kümesi $C$ için $m(\varphi(C)) = 1$ olduğunu gösterin.
2. $m^*(P) > 0$ olan her $P$ kümesinin Lebesgue ölçülebilir olmayan bir küme içerdiğini gösterin. Bir Vitali kümesi $V$ ve $P \cap (V + q)$ kümelerini kullanın.
3. $W \subseteq \varphi(C)$ ölçülebilir olmayan bir küme olsun ve $A = \varphi^{-1}(W)$ olsun. $A$ kümesinin Lebesgue ölçülebilir olduğunu ama bir Borel kümesi olmadığını gösterin.
:::

::: exercise exr:omeas-steinhaus {level=3}
$E \subseteq \mathbb{R}$ Lebesgue ölçülebilir olsun ve $m(E) > 0$ olsun. $E - E = \{ x - y : x, y \in E \}$ kümesinin bir $(-\delta, \delta)$ aralığı içerdiğini gösterin. $0 < m(K)$ ve $m(U) < 2 m(K)$ olacak biçimde kompakt bir $K \subseteq E$ ve açık bir $U \supseteq K$ ile başlayın.
:::

::: exercise exr:omeas-metric-outer {level=4}
$\mathbb{R}^n$ üzerinde bir $\mu^*$ dış ölçüsü, $A$ ile $B$ arasındaki uzaklık pozitif olduğunda her zaman $\mu^*(A \cup B) = \mu^*(A) + \mu^*(B)$ sağlıyorsa bir *metrik dış ölçü*dür. Bir metrik dış ölçü için her kapalı kümenin, dolayısıyla her Borel kümesinin Carathéodory ölçülebilir olduğunu gösterin. Bir $F$ kapalı kümesi ve bir $E$ test kümesi için $R_j = \{ x \in E \setminus F : \frac{1}{j+1} \le d(x, F) < \frac1j \}$ kümelerini kullanın.
:::

::: exercise exr:omeas-caratheodory-linear {level=4}
$E \subseteq \mathbb{R}^2$ ve $\delta > 0$ için $\Lambda_\delta(E)$, $E$ kümesinin çapı $\delta$'dan küçük $U_j$ kümeleriyle yapılan bütün sayılabilir örtülerinde $\sum_j \operatorname{diam} U_j$ toplamlarının infimumu olsun ve $\Lambda(E) = \lim_{\delta \to 0} \Lambda_\delta(E)$ olsun. Bu, Carathéodory'nin doğrusal ölçüsüdür [@caratheodory1914].

1. $\Lambda$ fonksiyonunun bir metrik dış ölçü olduğunu gösterin; böylece @exr:omeas-metric-outer gereğince ölçülebilir kümeleri Borel kümelerini içerir.
2. $[0, 1] \times \{0\}$ doğru parçası için $\Lambda$ değerinin $1$ olduğunu gösterin.
3. Birim kare için $\Lambda$ değerinin $\infty$ olduğunu gösterin.
:::
