---
title: Bir küme üzerinde rastgele matris
source: content/P8-high-dimensional-probability/12-generic-chaining/07-gnc-deviation.md
source_hash: "5145f103"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele bir matris, bir $T$ kümesinin bütün vektörlerinin uzunluklarını ne kadar iyi korur? Bir $m \times n$ matrisi $A$'nın satırları izotropsa $\mathbb{E} \lvert Ax \rvert^2 = m \lvert x \rvert^2$ olur. Bu yüzden şu süreci inceleriz:
$$ R_x = \lvert Ax \rvert - \sqrt m \, \lvert x \rvert \qquad (x \in \mathbb{R}^n) . $$ {#eq:gnc-deviation-process}
Bu süreç ne $x$'e göre doğrusaldır ne de merkezlenmiştir. Ama artışları alt Gauss'tur ve jenerik zincirlemenin bütün ihtiyacı budur. Teorem [@liaw2017] kaynağındandır.

::: example ex:gnc-deviation ($\mathbb{R}^{100}$ uzayının iki kümesi)
$m = 400$ olsun ve $A$'nın elemanları bağımsız standart Gauss değişkenleri olsun. Birim küre üzerinde bir örneklem $\mathbb{E} \sup_x \lvert R_x \rvert \approx 9.9$ verir ve $\mathbb{E} \sup_x \lvert \langle g, x \rangle \rvert = \mathbb{E} \lvert g \rvert = 9.98$ olur. $\{e_1, \ldots, e_n\}$ kümesi üzerinde iki ortalama $1.9$ ve $2.7$'dir. Elemanlar $\pm 1$ olduğunda küre üzerindeki ortalama $9.8$, koordinat vektörleri üzerindeki ortalama $0$'dır.
:::

@fig:gnc-deviation, süreci bir eğri üzerinde, iki farklı satır sayısı için gösteriyor.

::: figure fig:gnc-deviation {fig=p8-gnc-deviation width=1.0 panels=2}
Elemanları $\pm 1$ olan dört rastgele matris için $x = \cos(\theta) \, e_1 + \sin(\theta) \, e_2$ çemberi üzerindeki $R_x$ süreci, $\theta$ açısına göre çizilmiştir. (a) $m = 20$ satır. (b) $m = 2000$ satır. Eğrilerin büyüklüğü iki panelde de aynıdır. Eğriler $\pi/2$'nin katlarında $0$'dır, çünkü orada $x$, işaret farkıyla bir koordinat vektörüdür.
:::

::: lemma lem:gnc-increments (Sapmanın artışları) {lean="none: the sub-Gaussian norm is not in Mathlib"}
$A$, satırları $A_1, \ldots, A_m$ bağımsız ve izotrop olan bir $m \times n$ matrisi olsun ve bütün $i$ ve $x$ için $\lVert \langle A_i, x \rangle \rVert_{\psi_2} \le K \lvert x \rvert$ olsun. O zaman şu geçerlidir:
$$ \lVert R_x - R_y \rVert_{\psi_2} \le 50 \, K^2 \, \lvert x - y \rvert \qquad (x, y \in \mathbb{R}^n) . $$ {#eq:gnc-increments}
:::

Fikir şudur: iki birim vektör için karelerin farkı $\lvert Ax \rvert^2 - \lvert Ay \rvert^2$, ortalaması $0$ olan bağımsız değişkenlerin bir toplamıdır ve onu, büyüklüğü $\sqrt m$ olan $\lvert Ax \rvert + \lvert Ay \rvert$ toplamına böleriz.

::: proof
Bir $x$ birim vektörü için $\mathbb{E} \langle A_i, x \rangle^2 = 1$ olduğundan @prop:sgv-norm, $K \ge 1$ verir. Bağımsız $\langle A_i, x \rangle$ değişkenleri için @thm:rvd-norm gereğince ve @thm:sgv-equivalence gereğince şunu buluruz:
$$ \mathbb{P}( \lvert R_x \rvert \ge t ) \le 2 \exp\Big( - \frac{t^2}{25 K^4} \Big) , \qquad \lVert R_x \rVert_{\psi_2} \le 5 \sqrt3 \, K^2 \qquad (\lvert x \rvert = 1) . $$ {#eq:gnc-one-vector}

*İki birim vektör.* $\lvert x \rvert = \lvert y \rvert = 1$, $\delta = \lvert x - y \rvert > 0$, $z = (x - y)/\delta$ ve $v = x + y$ olsun. Her $s \ge 0$ için şunu gösteririz:
$$ \mathbb{P}( \lvert R_x - R_y \rvert \ge s \delta ) \le 4 \exp\Big( - \frac{s^2}{400 K^4} \Big) . $$ {#eq:gnc-unit-tail}
Önce $s \ge 2 \sqrt m$ olsun. Üçgen eşitsizliği gereğince $\lvert R_x - R_y \rvert = \big\lvert \lvert Ax \rvert - \lvert Ay \rvert \big\rvert \le \delta \lvert Az \rvert$ olur. $\lvert Az \rvert \ge s$ ise $\lvert Az \rvert - \sqrt m \ge s/2$ olur. @eq:gnc-one-vector gereğince bunun olasılığı en çok $2 \exp(-s^2/(100 K^4))$'tür.

Şimdi $s < 2 \sqrt m$ olsun. @eq:gnc-one-vector gereğince $\lvert Ax \rvert < \frac12 \sqrt m$ olayının olasılığı en çok $2 \exp(-m/(100 K^4)) \le 2 \exp(-s^2/(400 K^4))$'tür. $\lvert Ax \rvert \ge \frac12 \sqrt m$ ise şu geçerlidir:
$$ \lvert R_x - R_y \rvert = \frac{\big\lvert \lvert Ax \rvert^2 - \lvert Ay \rvert^2 \big\rvert}{\lvert Ax \rvert + \lvert Ay \rvert} \le \frac{2 \delta}{\sqrt m} \Big\lvert \sum_{i=1}^m \xi_i \Big\rvert , \qquad \xi_i = \langle A_i, z \rangle \langle A_i, v \rangle . $$
$\xi_i$ değişkenleri bağımsızdır ve $\mathbb{E} \xi_i = \langle z, v \rangle = ( \lvert x \rvert^2 - \lvert y \rvert^2 )/\delta = 0$ olur. $\lvert v \rvert \le 2$ olduğundan @lem:sgv-product, $\lVert \xi_i \rVert_{\psi_1} \le 2K^2$ verir. $\lvert R_x - R_y \rvert \ge s\delta$ ise $\lvert \sum_i \xi_i \rvert \ge \frac12 s \sqrt m$ olur. Normlar $2K^2$ ve ağırlıklar $1$ alınırsa, @eq:sgv-bernstein-weights gereğince bunun olasılığı en çok şudur:
$$ 2 \exp\Big( - \min\Big( \frac{s^2 m / 4}{16 K^4 m} , \, \frac{s \sqrt m / 2}{4 K^2} \Big) \Big) \le 2 \exp\Big( - \frac{s^2}{64 K^4} \Big) , $$
çünkü $\sqrt m > s/2$ ve $K \ge 1$'dir. İki olasılığın toplamı en çok @eq:gnc-unit-tail eşitsizliğinin sağ tarafı kadardır.

$q \ge 0$ için $\min(1, 4e^{-q}) \le 2 e^{-q/2}$ olur: $4e^{-q}$ sayısı $2e^{-q/2}$ sayısının karesidir. Bu yüzden @eq:gnc-unit-tail, $2 \exp(-s^2/(800 K^4))$ kuyruğunu verir ve @thm:sgv-equivalence gereğince şunu buluruz:
$$ \lVert R_x - R_y \rVert_{\psi_2} \le \sqrt{2400} \, K^2 \delta \le 49 \, K^2 \lvert x - y \rvert . $$ {#eq:gnc-unit-vectors}

*Farklı uzunluklar.* $y = 0$ ise $R_y = 0$ olur ve @eq:gnc-one-vector iddiayı verir, çünkü $\lambda \ge 0$ için $R_{\lambda x} = \lambda R_x$ olur. Aynı nedenle artık $1 = \lvert x \rvert \le \lvert y \rvert$ olduğunu varsayabiliriz. $\hat y = y / \lvert y \rvert$ ve $\lambda = \lvert y \rvert - 1 \ge 0$ olsun. O zaman $R_x - R_y = (R_x - R_{\hat y}) - \lambda R_{\hat y}$ olur. $\lvert x - y \rvert^2 = \lambda^2 + \lvert y \rvert \, \lvert x - \hat y \rvert^2 \ge \lambda^2 + \lvert x - \hat y \rvert^2$ olduğunu görmek için kareleri açın. @eq:gnc-unit-vectors, @eq:gnc-one-vector ve Cauchy ile Schwarz'ın eşitsizliği gereğince şunu buluruz:
$$ \lVert R_x - R_y \rVert_{\psi_2} \le 49 K^2 \lvert x - \hat y \rvert + 5 \sqrt3 \, K^2 \lambda \le \sqrt{49^2 + 75} \, K^2 \lvert x - y \rvert \le 50 K^2 \lvert x - y \rvert . $$
:::

::: theorem thm:gnc-deviation (Matris sapma eşitsizliği) {lean="none: it rests on thm:gnc-majorizing"}
$A$, @lem:gnc-increments içindeki gibi bir matris olsun, $T \subseteq \mathbb{R}^n$ sınırlı ve boş olmayan bir küme olsun ve $g$, $\mathbb{R}^n$ içinde bir standart Gauss vektörü olsun. O zaman şu geçerlidir:
$$ \mathbb{E} \sup_{x \in T} \big\lvert \lvert Ax \rvert - \sqrt m \, \lvert x \rvert \big\rvert \le C K^2 \, \mathbb{E} \sup_{x \in T} \lvert \langle g, x \rangle \rvert . $$ {#eq:gnc-deviation}
Buna **matris sapma eşitsizliği** (matrix deviation inequality) denir. Sağ taraftaki ortalama $W$ olsun. Her $u \ge 0$ için, olasılığı en çok $2e^{-u^2}$ olan bir istisna dışında, şu geçerlidir:
$$ \sup_{x \in T} \big\lvert \lvert Ax \rvert - \sqrt m \, \lvert x \rvert \big\rvert \le C K^2 \big( W + u \, r(T) \big) . $$ {#eq:gnc-deviation-tail}
Ayrıca $\mathbb{E} \sup_{x \in T} \lvert R_x \rvert^2 \le C K^4 W^2$ olur.
:::

::: proof
$T_* = T \cup \{0\}$ olsun ve uzaklık $d(x, y) = \lvert x - y \rvert$ olsun. $R$'nin yolları süreklidir, bu yüzden süreç ayrılabilirdir. @lem:gnc-increments gereğince sürecin artışları $50 K^2$ sabitiyle alt Gauss'tur. $R_0 = 0$ olduğundan $\sup_{x \in T} \lvert R_x \rvert \le \sup_{x, y \in T_*} \lvert R_x - R_y \rvert$ olur.

$\langle g, x \rangle$ sayıları, kanonik metriği $\lvert x - y \rvert$ olan bir Gauss süreci oluşturur. @thm:gnc-majorizing gereğince şu geçerlidir:
$$ c \, \gamma_2(T_*, d) \le \mathbb{E} \sup_{x \in T_*} \langle g, x \rangle \le \mathbb{E} \sup_{x \in T} \lvert \langle g, x \rangle \rvert = W . $$
Böylece @eq:gnc-upper-pairs, birinci iddiayı $C = 350/c$ ile verir. $T_*$ kümesinin çapı en çok $2 r(T)$'dir. Bu nedenle @cor:gnc-tail öbür iki iddiayı verir.
:::

Sağ tarafta mutlak değer içeridedir. Bu gereklidir: tek bir $x$ noktasından oluşan bir küme için $w(T) = 0$ olur, ama $R_x$, $0$ değildir. Genel olarak her $x_0 \in T$ için $W \le 2 w(T) + \lvert x_0 \rvert$ olur, çünkü $\sup_x \lvert \langle g, x - x_0 \rangle \rvert \le \sup_{x, y} \langle g, x - y \rangle$ geçerlidir.

Olasılığı en çok $2e^{-u^2}$ olan bir istisna dışında, @eq:gnc-deviation-tail üç küme için önceki bölümlerin sonuçlarını sabitler farkıyla verir.

- $T = S^{n-1}$ için $A$'nın bütün tekil değerleri, en çok $CK^2(\sqrt n + u)$ kadar bir farkla $\sqrt m$'dir.
- $p \ne q$, $N$ noktadan herhangi ikisi olmak üzere $T = \{ (p - q)/\lvert p - q \rvert \}$ için $W \le C\sqrt{\log N}$ olur. Bu, alt Gauss matrisler için @cor:cms-few-dimensions sonucunu verir.
- $T \subseteq S^{n-1}$ ve $\sqrt m > CK^2(W + u)$ ise hiçbir $x \in T$ için $Ax = 0$ olmaz (@exr:gnc-escape).

## Kovaryans ve etkin rank

Artık Kısım 11.4'teki sınırı $r(\Sigma) = \operatorname{tr} \Sigma / \lVert \Sigma \rVert$ etkin rankıyla ispatlayabiliriz. $T$ kümesi bir elipsoittir.

::: theorem thm:gnc-effective-rank (Etkin rank ile kovaryans) {lean="none: it rests on thm:gnc-deviation"}
$X$, $\mathbb{R}^n$ içinde $\Sigma = \mathbb{E} XX^{\mathsf T} \ne 0$ koşulunu ve şu koşulu sağlayan bir rastgele vektör olsun:
$$ \lVert \langle X, x \rangle \rVert_{\psi_2} \le K \, \langle \Sigma x, x \rangle^{1/2} \qquad (x \in \mathbb{R}^n) , $$ {#eq:gnc-relative}
$X_1, \ldots, X_N$, $X$'in bağımsız kopyaları ve $\Sigma_N = \frac1N \sum_{i \le N} X_i X_i^{\mathsf T}$ olsun. O zaman şu geçerlidir:
$$ \mathbb{E} \lVert \Sigma_N - \Sigma \rVert \le C K^4 \Big( \sqrt{\frac{r(\Sigma)}{N}} + \frac{r(\Sigma)}{N} \Big) \lVert \Sigma \rVert . $$ {#eq:gnc-effective-rank}
:::

::: proof
*İzotrop satırlar.* $p$, $\Sigma$'nın rankı olsun. $\Sigma = U \Lambda U^{\mathsf T}$ yazalım. Burada $\Lambda$, köşegen elemanları pozitif olan bir $p \times p$ köşegen matristir ve $U$, $U^{\mathsf T} U = I$ koşulunu sağlayan bir $n \times p$ matrisidir. $x \perp U\mathbb{R}^p$ için $\mathbb{E} \langle X, x \rangle^2 = 0$ olur. Bu yüzden hemen hemen kesin olarak $X \in U \mathbb{R}^p$ olur ve $Z_i = \Lambda^{-1/2} U^{\mathsf T} X_i \in \mathbb{R}^p$ olmak üzere $X_i = U \Lambda^{1/2} Z_i$ olur. Burada $\mathbb{E} Z_i Z_i^{\mathsf T} = I$'dır. $z \in \mathbb{R}^p$ için $x = U \Lambda^{-1/2} z$ koyalım. O zaman $\langle Z_i, z \rangle = \langle X_i, x \rangle$ ve $\langle \Sigma x, x \rangle = \lvert z \rvert^2$ olur. Böylece @eq:gnc-relative, satırları $Z_i$ olan $N \times p$ matrisi $A$ için @lem:gnc-increments lemmasının varsayımıdır.

*Küme.* Bir $x \in \mathbb{R}^n$ birim vektörü için $z = \Lambda^{1/2} U^{\mathsf T} x$ olsun. O zaman $\langle \Sigma_N x, x \rangle = \frac1N \lvert Az \rvert^2$ ve $\langle \Sigma x, x \rangle = \lvert z \rvert^2 \le \lVert \Sigma \rVert$ olur. $T$, bu $z$ vektörlerinin kümesi olsun ve $D = \sup_{z \in T} \big\lvert \lvert Az \rvert - \sqrt N \lvert z \rvert \big\rvert$ olsun. $\alpha^2 - \beta^2 = (\alpha - \beta)(\alpha - \beta + 2 \beta)$ özdeşliğinde $\alpha = \lvert Az \rvert$ ve $\beta = \sqrt N \lvert z \rvert$ alarak şunu elde ederiz:
$$ \lVert \Sigma_N - \Sigma \rVert = \sup_{\lvert x \rvert = 1} \big\lvert \langle (\Sigma_N - \Sigma) x, x \rangle \big\rvert \le \frac1N \big( D^2 + 2 \sqrt N \, \lVert \Sigma \rVert^{1/2} D \big) . $$

*Genişlik.* $r = r(\Sigma)$ yazalım ve $g$, $\mathbb{R}^p$ içinde bir standart Gauss vektörü olsun. O zaman $W = \mathbb{E} \lvert U \Lambda^{1/2} g \rvert \le ( \operatorname{tr} \Sigma )^{1/2} = ( r \, \lVert \Sigma \rVert )^{1/2}$ olur. @thm:gnc-deviation gereğince $\mathbb{E} D^2 \le CK^4 r \lVert \Sigma \rVert$ ve $\mathbb{E} D \le C K^2 (r \lVert \Sigma \rVert)^{1/2}$ olur. Bunu norm için bulunan sınırda yerine koyalım. İki terim en çok $CK^4 \frac rN \lVert \Sigma \rVert$ ve $CK^2 \sqrt{\frac rN} \, \lVert \Sigma \rVert$'dir ve $K \ge 1$'dir.
:::

::: check chk:gnc-deviation
1. @lem:gnc-increments ispatı, $x$ ve $y$'nin aynı uzunlukta olduğunu nerede kullanır?
2. @thm:gnc-effective-rank içinde $\Sigma = I$ olsun. $r(\Sigma)$ nedir ve kaç örnekle hata en çok $\frac{1}{10}$ olur?
:::
