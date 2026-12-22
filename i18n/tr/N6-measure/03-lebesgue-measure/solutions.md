---
title: Çözümler
source: content/N6-measure/03-lebesgue-measure/solutions.md
source_hash: "6ab5b70b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:omeas-outer
1. Küme $[2, 5]$ aralığını içerir, bu yüzden @thm:omeas-interval gereğince dış ölçüsü en az $3$'tür. $1/n$ noktaları sayılabilir bir küme oluşturur ve @prop:omeas-countable-null gereğince dış ölçüsü $0$'dır. Bu yüzden alt toplamsallık en çok $0 + 3$ verir.
2. Zincir, $a$'yı içeren bir aralıkla başlar, sonra son aralığın sağ ucunu içeren bir aralık alır ve böyle sürer. $N$ aralıkla zincir her adımda yeni bir aralık kullanır, bu yüzden en çok $N$ adım sonra $b$'yi geçer. Sonsuz sayıda aralıkla sağ uçlar $c < b$ olan bir noktaya artarak yakınsayabilir ve zincir $b$'ye hiç ulaşmaz.
3. Hayır. Monotondur ve $\mu^*(\emptyset) = 0$'dır, ama $\mathbb{N}$, $\{n\}$ kümelerinin birleşimidir, bu yüzden sayılabilir alt toplamsallık $1 \le 0$ verirdi.
:::

::: answer chk:omeas-caratheodory
1. Her küme. $E = \emptyset$ ise test $0 = 0$ olur. $E \ne \emptyset$ ise $\mu^*(E) = \infty$ olur ve @eq:omeas-caratheodory-half eşitsizliği sağlanır.
2. $E$ bir test kümesi olsun. $E \cap B \subseteq (E \cap A) \cup (A \triangle B)$ ve $E \setminus B \subseteq (E \setminus A) \cup (A \triangle B)$ olduğundan alt toplamsallık $\mu^*(E \cap B) + \mu^*(E \setminus B) \le \mu^*(E \cap A) + \mu^*(E \setminus A) = \mu^*(E)$ verir.
3. $(E \cap B_n) \setminus A_n = E \cap B_{n-1}$ özdeşliğinde. Bu özdeşlik $A_n \cap B_{n-1} = \emptyset$ ister. Öbür özdeşlik $(E \cap B_n) \cap A_n = E \cap A_n$ her küme için geçerlidir.
:::

::: answer chk:omeas-lebesgue
1. Aralıklar en çok uç noktalarda kesişir ve sonlu bir kümenin ölçüsü $0$'dır. Bu yüzden ölçü $\sum_n 1/n^2 = \pi^2/6$'dır, tıpkı ayrık $(n, n + \frac1{n^2}]$ aralıklarında olduğu gibi.
2. Sayılamazdır: $0$ ve $9$ basamaklarından oluşan basamak dizileri farklı sayılar verir ve bu tür dizilerin sayısı $0$ ve $1$ dizilerinin sayısı kadardır. $k$. adımda küme, uzunluğu $10^{-k}$ olan $2^k$ aralığın içinde kalır ve toplam uzunluk $0.2^k$'dır. Bu yüzden ölçüsü $0$'dır.
3. $I_k \cap (-\infty, a]$ parçaları yarı açık $(c, a]$ aralıklarıdır. Bunların birleşiminin dış ölçüsünü uzunluklar toplamıyla sınırlamak için bu tür aralıklarda $m^*(I) = \ell(I)$ olması gerekir.
:::

::: answer chk:omeas-regularity
1. $U = (-0.004, 1.004)$ ve $K = [0.004, 0.996]$. Her iki farkın da ölçüsü $0.008$'dir.
2. $[0, 1]$ içindeki rasyonel sayıları $q_1, q_2, \dots$ diye sıralayın ve $U$, $(q_j - 0.001 \cdot 2^{-j}, q_j + 0.001 \cdot 2^{-j})$ aralıklarının birleşimi olsun. O zaman $m(U) \le 0.002$ olur ve $F = [0, 1] \setminus U$ kapalıdır, hiçbir rasyonel sayı içermez ve $m(F) \ge 0.998$'dir.
3. $m(U \setminus E) = m(U) - m(E)$ adımında. $m(E) = \infty$ ise sağ taraf $\infty - \infty$ olur, bu yüzden ispat $E$'yi ölçüsü sonlu parçalara böler.
:::

::: answer chk:omeas-extension
1. Hayır. $(0, 1)$'in tümleyeni $(-\infty, 0] \cup [1, \infty)$'dur ve açık olmadığı için açık aralıkların sonlu birleşimi değildir.
2. $A_k$ kümeleri çakışabilir ve $A$'nın dışına taşabilir. Bir ön ölçünün yalnızca $\mathcal{A}$ içinde kalan ayrık birleşimlerde toplamsal olduğu bilinir. $B_k$ kümeleri ayrıktır, $\mathcal{A}$ içindedir ve birleşimleri $A$'dır, bu yüzden tanım onlara uygulanır.
3. $X$'in alt kümeleri üzerinde bir $\nu$ ölçüsü ancak ve ancak bir $t \in [0, 2]$ için $\nu(\{1\}) = 1$, $\nu(\{2\}) = t$ ve $\nu(\{3\}) = 2 - t$ ise $\mu_0$'ı genişletir. Üretilen dış ölçüde $\mu^*(\{2\}) = \mu^*(\{3\}) = 2$ olur, bu yüzden $\{2\}$ kümesi $E = \{2, 3\}$ ile testi geçemez. Böylece $\mathcal{M}_{\mu^*} = \mathcal{A} = \sigma(\mathcal{A})$ ve $\mu = \mu_0$ olur. Teklik $\sigma(\mathcal{A})$ üzerinde geçerlidir, bütün alt kümeler üzerinde değil.
:::

::: answer chk:omeas-stieltjes
1. $\mu_F(\{1\}) = 0.3$, yani sıçrama. $\mu_F([1, 2)) = F(2-) - F(1-) = 0.25 + 0.3 = 0.55$. $\mu_F((2, \infty)) = 1 - F(2) = 1 - 0.875 = 0.125$.
2. $(a, b + \frac1n]$ aralıkları $(a, b]$'ye azalarak yakınsar. Yukarıdan süreklilik $F(b + \frac1n) \to F(b)$ verir ve bu, $b$'de sağdan sürekliliktir.
3. $x < 0$ için $F(x) = 0$, $0 \le x < 1$ için $F(x) = 1 + x$ ve $x \ge 1$ için $F(x) = 3$. $0$'da ve $1$'de $1$ kadar sıçrar, aralarında eğimi $1$'dir.
:::

::: answer chk:omeas-rn
1. Üç kenarın içeriği sıfırdır: kenarı $\frac1n$ olan $n$ kare köşegen kenarı örter ve toplam alanları $\frac1n$'dir. Bu yüzden üçgen Jordan ölçülebilirdir ve @prop:omeas-jordan, alanı olan $m_2 = \frac12$ değerini verir. Aynı örtü, köşegen kenarın ölçüsünün $0$ olduğunu da gösterir.
2. $[-1, 1]^2$ içindeki kenarı $\frac12$ olan her karenin bir köşesi merkeze en çok $\sqrt{0.5^2 + 0.5^2} \approx 0.71 < 1$ uzaklıktadır.
3. Öteleme ölçüyü değiştirmez ve @eq:omeas-dilation, $|-2|^3 = 8$ çarpanını verir. Bu yüzden ölçü $40$'tır.
:::

::: answer chk:omeas-link-p1
1. İkisi de $0$'dır: birinci küme sayılabilirdir ve Cantor kümesinin ölçüsü @prop:omeas-cantor gereğince $0$'dır.
2. $G(u) = -\ln(1 - u)$. $u = \frac12$ için $G(\frac12) = \ln 2$ olur ve $\ln 2 \le x$ eşitsizliği ancak ve ancak $1 - e^{-x} \ge \frac12$ ise geçerlidir.
3. @eq:omeas-switch gereğince $G(u) > 1$, $u > F(1) = \frac34$ demektir ve $G(u) < 2$, bir $x < 2$ için $u \le F(x)$ demektir, yani $u \le \frac34$. Bu yüzden küme boştur ve ölçüsü $0 = \mu_F((1, 2))$'dir: $F$, $[1, 2)$ üzerinde sabittir.
:::

::: solution exr:omeas-rationals-cover
1. $q_j$'yi, merkezi $q_j$ olan ve uzunluğu $0.01 \cdot 2^{-j}$ olan bir aralıkla örtün. İlk onunun toplam uzunluğu $0.01 (1 - 2^{-10})$'dur ve hepsinin birlikte toplam uzunluğu $0.01$'dir.
2. $[0, 1]$, rasyonel sayılarının ve irrasyonel sayılarının $I$ kümesinin birleşimidir. Bu yüzden $1 \le 0 + m^*(I)$ olur ve $m^*(I) \le m^*([0, 1]) = 1$'dir.
:::

::: solution exr:omeas-floor
$\mu_F((0, \frac52]) = F(\frac52) - F(0) = 2$. $(n - \frac1k, n]$ aralıkları $\{n\}$'ye azalarak yakınsar, bu yüzden $\mu_F(\{n\}) = n - (n - 1) = 1$. $(n, n + 1 - \frac1k]$ aralıkları $(n, n + 1)$'e artarak yakınsar ve ölçüleri $0$'dır, bu yüzden $\mu_F((n, n+1)) = 0$. Dolayısıyla $\mu_F([0, 1)) = 1$ ve $\mu_F(\{3\}) = 1$. $\mathbb{Z}$'nin tümleyeni, ölçüsü $0$ olan kümelerin sayılabilir bir birleşimidir, bu yüzden $\mu_F(B) = \mu_F(B \cap \mathbb{Z}) = \sum_{n \in B \cap \mathbb{Z}} 1$.
:::

::: solution exr:omeas-simple-outer
Üçü de monotondur ve $\mu^*(\emptyset) = 0$'dır. 1'deki alt toplamsallık için: bir birleşim boş değilse kümelerden biri boş değildir, bu yüzden toplam en az $1$'dir. 2'de: bir birleşim $X$ ise kümelerden biri $X$'tir ya da kümelerden en az ikisi boş değildir, bu yüzden toplam en az $2$'dir. 3'te $\mu^*$, bütün alt kümeler üzerinde $1$'deki Dirac ölçüsüdür.

1. Yalnızca $\emptyset$ ve $X$. Başka her $A$ için $E = X$ ile test edin: $1 + 1 > 1$.
2. Yalnızca $\emptyset$ ve $X$. $A$ tek noktalıysa, örneğin $A = \{1\}$, $E = \{1, 2\}$ ile test edin: $\mu^*(\{1\}) + \mu^*(\{2\}) = 2 > 1$. İki noktalı bir kümenin tümleyeni tek noktalıdır ve test $A$ ile tümleyeninde simetriktir.
3. Sekiz alt kümenin hepsi. $E \cap A$ ve $E \setminus A$ kümelerinden en çok biri $1$'i içerir ve biri ancak ve ancak $1 \in E$ ise içerir.
:::

::: solution exr:omeas-stieltjes-points
1. $(a - \frac1n, a]$ kümelerinin ölçüsü sonludur ve $\{a\}$'ya azalarak yakınsar, bu yüzden $\mu_F(\{a\}) = \lim_n (F(a) - F(a - \frac1n)) = F(a) - F(a-)$. $(a, b - \frac1n]$ kümeleri $(a, b)$'ye artarak yakınsar, bu yüzden $\mu_F((a, b)) = F(b-) - F(a)$. Son olarak $[a, b] = \{a\} \cup (a, b]$.
2. $F$ sağdan süreklidir, bu yüzden $a$'da sürekli olması ancak ve ancak $F(a-) = F(a)$ olmasına, yani $\mu_F(\{a\}) = 0$ olmasına bağlıdır.
3. $a < a'$ atomları için $F(a) \le F(a'-)$ olur, bu yüzden $(F(a-), F(a))$ aralıkları ikişer ikişer ayrıktır. Her biri bir rasyonel sayı içerir, bu yüzden en çok sayılabilir çoklukta atom vardır.
:::

::: solution exr:omeas-left-continuous
1. $(0, 1] = \bigcup_{n \ge 1} (\frac1{n+1}, \frac1n]$. Her parçanın $\mu_0$ değeri $1 - 1 = 0$'dır, ama $\mu_0((0, 1]) = F(1) - F(0) = 1$.
2. $x \ge 0$ için $\tilde F(x) = 1$ ve $x < 0$ için $0$'dır, bu yüzden $\mu_{\tilde F} = \delta_0$ olur ve $\mu_{\tilde F}((0, 1]) = 0$'dır. $\mu_0$'ın $(0, 1]$'e verdiği kütle $0$'dadır ve $(0, 1]$ bu noktayı içermez.
:::

::: solution exr:omeas-finite-union
@thm:omeas-regularity gereğince $m(U \setminus E) < \varepsilon / 2$ olan açık bir $U \supseteq E$ vardır. $U$'yu açık $I_1, I_2, \dots$ aralıklarının ayrık birleşimi olarak yazın. O zaman $\sum_j m(I_j) = m(U) < \infty$ olur, bu yüzden $\sum_{j > N} m(I_j) < \varepsilon / 2$ olan bir $N$ vardır. $J = I_1 \cup \dots \cup I_N$ olsun. O zaman $E \triangle J \subseteq (U \setminus E) \cup (U \setminus J)$ olur ve bu kümenin ölçüsü $\varepsilon$'dan küçüktür.
:::

::: solution exr:omeas-quantile-examples
1. $\frac{k-1}{6} < u \le \frac k6$ için $G(u) = k$, yani $G(u) = \lceil 6u \rceil$. $B = \{k\}$ için $m(G^{-1}(B)) = \frac16 = \mu_F(\{k\})$.
2. $[\frac13, \frac23]$ üzerinde $c = \frac12$ ve solunda $c < \frac12$, bu yüzden $G(\frac12) = \frac13$. Aynı biçimde $G(\frac14) = \frac19$. $c$ sürekli olduğundan $c(G(u)) = u$ ve $x < G(u)$ için $c(x) < u$. $G(u)$ çıkarılmış açık bir aralıkta olsaydı $c$, $G(u)$ yakınında sabit olurdu, yani bir $x < G(u)$ için $c(x) = u$ olurdu. Dolayısıyla $G(u) \in C$. $B = C$ ile @eq:omeas-quantile, @prop:omeas-cantor-measure önermesindeki gibi $\mu_c(C) = m((0, 1)) = 1$ verir.
:::

::: solution exr:omeas-dyadic-counts
1. $k$. düzeyin kareleri yalnızca kenarlarda kesişir ve kenarların alanı $0$'dır, bu yüzden $A_k(K)$ onların birleşiminin ölçüsüdür. Bu birleşim $K$'yı içerir ve $\delta = \sqrt2 \cdot 2^{-k}$ olmak üzere $K_\delta = \{ x : d(x, K) \le \delta \}$ içinde kalır. $K_\delta$ kümeleri kompakttır ve $K$ kapalı olduğundan $K$'ya azalarak yakınsar. Yukarıdan süreklilik gereğince $m(K) \le A_k(K) \le m(K_\delta) \to m(K)$. İç sayıma gerek yoktur.
2. Program, $k = 9$ için $3.149094 - 3.133484 \approx 0.0156$ ve $k = 10$ için $3.145397 - 3.137589 \approx 0.0078$ farkını verir. Yani $k = 10$.
3. $k = 4, 6, 8, 10$ için dış alanlar $0.8750$, $0.7188$, $0.6172$, $0.5605$'tir ve hatalar $0.375$, $0.219$, $0.117$, $0.061$'dir. $k$, $2$ arttığında hata yaklaşık yarıya iner, yani $2^{-k/2}$ gibi azalır. Disk için fark, $k$ $1$ arttığında yarıya iner. $S$'nin $j$. adımındaki boşlukların uzunluğu $4^{-j}$'dir, bu yüzden kenarı $2^{-k}$ olan bir kare bunlara yalnızca $j \le k/2$ için sığar.
:::

::: solution exr:omeas-lean
Birinci ve üçüncü madde bir aralığın uzunluk formülünü kullanır, ikincisi ise Lebesgue ölçüsünün atomu olmadığını kullanır. Birleşim için iki aralık ayrıktır ve ikincisi ölçülebilirdir.

```lean
import Mathlib

open MeasureTheory Set

theorem vol_Icc_one_three : volume (Icc (1 : ℝ) 3) = 2 := by
  rw [Real.volume_Icc]; norm_num

theorem vol_singleton (a : ℝ) : volume ({a} : Set ℝ) = 0 :=
  measure_singleton a

theorem vol_union : volume (Ioc (0 : ℝ) 1 ∪ Ioc 2 4) = 3 := by
  have hd : Disjoint (Ioc (0 : ℝ) 1) (Ioc 2 4) := by
    rw [Set.disjoint_left]
    intro x hx hx'
    linarith [hx.2, hx'.1]
  rw [measure_union hd measurableSet_Ioc, Real.volume_Ioc, Real.volume_Ioc,
    ← ENNReal.ofReal_add (by norm_num) (by norm_num)]
  norm_num
```

Kod, Lean 4.36.0 ve Mathlib ile denetlendi.
:::

::: solution exr:omeas-lebesgue-original
$A$ ölçülebilirse onu $E = [a, b]$ ile test edin. Tersine, @eq:omeas-lebesgue-original olsun. @lem:omeas-outer-regular gereğince $m(U_k) < m^*(A) + \frac1k$ olan açık $U_k \supseteq A$ kümeleri vardır. O zaman $G = [a, b] \cap \bigcap_k U_k$, $A \subseteq G \subseteq [a, b]$ ve $m(G) = m^*(A)$ olan bir Borel kümesidir. Aynı biçimde $[a, b] \setminus A$ için $H$'yi alın. O zaman $G \cup H = [a, b]$ olur, bu yüzden şunu buluruz:
$$ m(G \cap H) = m(G) + m(H) - (b - a) = 0. $$
$G$'nin $A$'da olmayan bir noktası $[a, b] \setminus A \subseteq H$ içinde yer alır, bu yüzden $G \setminus A \subseteq G \cap H$ kümesinin dış ölçüsü $0$'dır. @prop:omeas-null-measurable gereğince ölçülebilirdir ve $A = G \setminus (G \setminus A)$ da öyledir.
:::

::: solution exr:omeas-completion
1. @eq:omeas-induced-outer gereğince her $k$ için $E$'yi örten ve $\sum_j \mu_0(A_{k,j}) < \mu(E) + \frac1k$ olan $A_{k, j} \in \mathcal{A}$ kümeleri vardır. $B_k = \bigcup_j A_{k, j}$ ve $B = \bigcap_k B_k$ olsun. O zaman $B \in \sigma(\mathcal{A})$, $E \subseteq B$ olur ve alt toplamsallık ile @thm:omeas-extension teoreminin 1. maddesi gereğince $\mu(B) \le \mu(B_k) < \mu(E) + \frac1k$. Yani $\mu(B) = \mu(E)$ ve $\mu(E)$ sonlu olduğundan $\mu(B \setminus E) = \mu(B) - \mu(E) = 0$.
2. $X = \bigcup_n X_n$ olsun, burada $X_n \in \mathcal{A}$ ve $\mu_0(X_n) < \infty$. Madde 1, $\sigma(\mathcal{A})$ içinde $\mu(B_n \setminus (E \cap X_n)) = 0$ olan $B_n \supseteq E \cap X_n$ kümelerini verir. $B = \bigcup_n B_n$ ve $N = B \setminus E$ olsun. O zaman $N \subseteq \bigcup_n (B_n \setminus (E \cap X_n))$ olur, bu yüzden $\mu(N) = 0$ ve madde 1'i $N$'ye uygulamak, $\sigma(\mathcal{A})$ içinde $\mu(Z) = 0$ olan bir $Z \supseteq N$ verir. Son olarak $E = B \setminus N$.
3. Her Lebesgue ölçülebilir küme, bir Borel kümesinden, ölçüsü sıfır olan bir Borel kümesinin bir alt kümesinin çıkarılmasıyla elde edilir. Bu, şimdi herhangi bir $\sigma$-sonlu ön ölçü için @cor:omeas-borel-modulo-null sonucunun yeniden ifadesidir. Sözle: $\mathcal{M}_{\mu^*}$, $\sigma(\mathcal{A})$'nın tamlamasıdır.
:::

::: solution exr:omeas-non-borel
1. $c$ sürekli ve artandır, $x$ kesin artandır, bu yüzden $\varphi$ sürekli ve kesin artandır, $\varphi(0) = 0$ ve $\varphi(1) = 2$ olur. Ara değer teoremi gereğince $[0, 2]$ üzerine örtendir. Tümleyen $[0, 1] \setminus C$, toplam uzunluğu $1$ olan açık aralıkların ayrık birleşimidir ve $c$ her birinde sabittir, bu yüzden $\varphi$ her birini aynı uzunlukta bir aralığa taşır. Bu görüntüler ayrıktır, bu yüzden $m(\varphi([0, 1] \setminus C)) = 1$ ve $m(\varphi(C)) = 2 - 1 = 1$.
2. $V + q$, $q \in \mathbb{Q}$ kümeleri $\mathbb{R}$'yi örter, bu yüzden bir $q$ için $m^*(P \cap (V + q)) > 0$ olur. $M \subseteq V + q$ ölçülebilir olsun. $[-1, 1]$ içindeki rasyonel $r$ için $M - q + r$ kümeleri ikişer ikişer ayrıktır, ölçülebilirdir, ölçüleri $m(M)$'dir ve $[-1, 2)$ içinde yer alır. Toplamı en çok $3$ olan sonsuz sayıda eşit ölçü $0$'dır. Yani $m(M) = 0$ olur ve dış ölçüsü pozitif olan $P \cap (V + q)$ ölçülebilir değildir.
3. $A \subseteq C$ kümesinin dış ölçüsü $0$'dır, bu yüzden $A \in \mathcal{L}$. Ters $\psi = \varphi^{-1}$ süreklidir. $\psi^{-1}(B)$ Borel olan $B$ kümeleri, açık kümeleri içeren bir $\sigma$-cebir oluşturur, bu yüzden Borel kümelerini içerir. $A$ Borel olsaydı $W = \varphi(A) = \psi^{-1}(A)$ Borel ve dolayısıyla ölçülebilir olurdu, ama öyle değildir.
:::

::: solution exr:omeas-steinhaus
İçten düzenlilik gereğince $0 < m(K) < \infty$ olan kompakt bir $K \subseteq E$ vardır ve @lem:omeas-outer-regular gereğince $m(U) < 2 m(K)$ olan açık bir $U \supseteq K$ vardır. O zaman $U \ne \mathbb{R}$ olur ve kompakt $K$ kümesinin kapalı $\mathbb{R} \setminus U$ kümesine uzaklığı olan $\delta$ pozitiftir. $|t| < \delta$ olsun. O zaman $K + t \subseteq U$. $K$ ve $K + t$ ayrık olsaydı $m(U) \ge m(K) + m(K + t) = 2 m(K)$ olurdu. Bu yüzden bir $x \in K$ için $x = y + t$ olur, burada $y \in K$, ve $t = x - y \in E - E$.
:::

::: solution exr:omeas-metric-outer
$F$ kapalı olsun ve $E$, $\mu^*(E) < \infty$ olan bir test kümesi olsun. $E_k = \{ x \in E : d(x, F) \ge \frac1k \}$ olsun. Bunun $E \cap F$'ye uzaklığı en az $\frac1k$'dır, bu yüzden şunu buluruz:
$$ \mu^*(E \cap F) + \mu^*(E_k) = \mu^*((E \cap F) \cup E_k) \le \mu^*(E). $$
$F$ kapalı olduğundan $F$'nin dışında $d(x, F) > 0$ olur, bu yüzden $E \setminus F = E_k \cup \bigcup_{j \ge k} R_j$. $j \ge i + 2$, $x \in R_i$ ve $y \in R_j$ ise $d(x, y) \ge d(x, F) - d(y, F) \ge \frac1{i+1} - \frac1{i+2} > 0$. Bu yüzden tümevarımla $\sum_{i \le N} \mu^*(R_{2i}) = \mu^*(\bigcup_{i \le N} R_{2i}) \le \mu^*(E)$ ve tek sayı olan indisler için de aynısı geçerlidir. Böylece $\sum_j \mu^*(R_j) \le 2 \mu^*(E) < \infty$ olur ve şunu buluruz:
$$ \mu^*(E \cap F) + \mu^*(E \setminus F) \le \mu^*(E) + \sum_{j \ge k} \mu^*(R_j). $$
Kuyruk $0$'a yakınsar. Yani $F$ ölçülebilirdir. @thm:omeas-caratheodory gereğince ölçülebilir kümeler bir $\sigma$-cebir oluşturur ve bu σ-cebir açık kümeleri içerir, bu yüzden Borel kümelerini içerir.
:::

::: solution exr:omeas-caratheodory-linear
1. Her $\Lambda_\delta$, @prop:omeas-outer-properties ispatında uzunluk yerine $\operatorname{diam}$ alınarak bir dış ölçüdür. $\delta$ azaldıkça daha az örtü kalır, bu yüzden $\Lambda_\delta$ artar ve $\Lambda = \sup_\delta \Lambda_\delta$ olur. O zaman $\Lambda_\delta(\bigcup_j E_j) \le \sum_j \Lambda_\delta(E_j) \le \sum_j \Lambda(E_j)$, yani $\Lambda$ sayılabilir alt toplamsaldır. $d(A, B) > \delta$ ise çapı $\delta$'dan küçük bir küme $A$ ve $B$'den en çok biriyle kesişir, bu yüzden $A \cup B$'nin bir örtüsü, $A$'nın bir örtüsüne ve $B$'nin bir örtüsüne ayrılır ve $\Lambda_\delta(A \cup B) \ge \Lambda_\delta(A) + \Lambda_\delta(B)$ olur. $\delta \to 0$ alın.
2. $\frac1n < \delta$ için doğru parçası, uzunluğu $\frac1n$ olan $n$ doğru parçasıyla örtülür, bu yüzden $\Lambda_\delta \le 1$. Tersine $p(x, y) = x$ olsun. Bir $U$ kümesinin $p(U)$ görüntüsü, uzunluğu en çok $\operatorname{diam} U$ olan kapalı bir aralığın içinde kalır. Bu yüzden doğru parçasının bir örtüsü, $[0, 1]$'in toplam uzunluğu en çok $\sum_j \operatorname{diam} U_j$ olan aralıklarla bir örtüsünü verir ve bu toplam @thm:omeas-interval gereğince en az $1$'dir.
3. Kare, birbirinden $\frac1n$ uzaklıkta olan ve $i = 0, \dots, n$ için $[0, 1] \times \{ \frac in \}$ doğru parçalarını içerir. Madde 1 ve 2 gereğince karenin $\Lambda$ değeri her $n$ için en az $n + 1$'dir.
:::
