---
title: Büyütmeler konidir
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/05-mnsr-cones.md
source_hash: "e664d21f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$E$, $U$'da bir en küçükleyen küme ve $x \in U \cap \partial E$ olsun. $E$'yi $x$'te büyütür ve $r \to 0$ için $E_{x,r} = \{ \frac{y - x}{r} : y \in E \}$ kümesine bakarız. $E_{x,r}$ kümesi, $\{ \frac{y - x}{r} : y \in U \}$ açık kümesinde bir en küçükleyen kümedir. Bu pencereler $\mathbb{R}^n$'ye büyür. @eq:fper-scaling gereğince şu geçerlidir:
$$ P(E_{x,r}; B(0, s)) = r^{1-n} P(E; B(x, rs)) \qquad \text{şu koşulda: } \overline{B}(x, rs) \subset U . $$ {#eq:mnsr-scaling}

::: definition def:mnsr-cone (En küçükleyen koniler) {lean="none: Mathlib has no sets of finite perimeter"}
$\mathbb{R}^n$'de $0 \in \partial C$ olan ve bütün $\lambda > 0$ için $|C \Delta \lambda C| = 0$ koşulunu sağlayan bir $C$ en küçükleyen kümesine **en küçükleyen koni** (minimizing cone) denir. $0 \in \operatorname{sing}(C)$ ise bu koniye *tekil* denir. Bir $r_j \to 0$ dizisi için $E_{x,r_j}$ kümelerinin $L^1_{\mathrm{loc}}(\mathbb{R}^n)$'deki bir limitine $E$'nin $x$'teki bir **büyütme konisi** (blow-up cone) denir.
:::

@eq:mnsr-boundary gereğince bir koninin sınırı $\lambda \, \partial C = \partial C$ eşitliğini tam olarak sağlar; $\operatorname{reg}(C)$ ve $\operatorname{sing}(C)$ için de aynısı geçerlidir. Sınırında $0$ bulunan bir yarı uzay bir en küçükleyen konidir ve tekil değildir. “Büyütme konisi” adı bir ispat gerektirir.

::: theorem thm:mnsr-cones (Monoton bölüm ve büyütmeler) {lean="none: Mathlib has no sets of finite perimeter"}
$E$, $U$'da bir en küçükleyen küme ve $x \in U \cap \partial E$ olsun.

1. $r^{1-n} P(E; B(x, r))$ bölümü, $B(x, r) \subset U$ olduğu sürece azalmaz. $0 < \rho < \sigma$ ve $\sigma < R$ olmak üzere $B(x, R) \subset U$ için bu bölümün $\rho$'dan $\sigma$'ya artışı şudur:
$$ \int_{B(x, \sigma) \setminus B(x, \rho)} \frac{\big( (y - x) \cdot \nu_E(y) \big)^2}{|y - x|^{n + 1}} \, d|D1_E|(y) . $$ {#eq:mnsr-increase}
Bölümün $r \to 0$ için limiti $\omega_{n-1} \Theta(E, x)$'tir. Burada $\Theta(E, x) = \Theta^{n-1}(|D1_E|, x)$, @def:hcov-density ile tanımlanan yoğunluktur ve $\Theta(E, x) \ge 1$ olur. Dolayısıyla $P(E; B(x, r)) \ge \omega_{n-1} r^{n-1}$ olur.
2. Her $r_j \to 0$ dizisinin, $E_{x,r_j}$ kümelerinin $L^1_{\mathrm{loc}}(\mathbb{R}^n)$'de yakınsadığı bir alt dizisi vardır. Her $C$ limiti bir en küçükleyen konidir ve bütün $r > 0$ için $P(C; B(0, r)) = \Theta(E, x) \, \omega_{n-1} r^{n-1}$ olur.
3. $U = \mathbb{R}^n$ olsun. O zaman $r^{1-n} P(E; B(x, r))$ bölümünün $r \to \infty$ için sonlu bir $\omega_{n-1} \Theta_\infty(E)$ limiti vardır. Her $r_j \to \infty$ dizisinin, $E_{x,r_j}$ kümelerinin $L^1_{\mathrm{loc}}(\mathbb{R}^n)$'de yakınsadığı bir alt dizisi vardır. Her $C$ limiti, $P(C; B(0, r)) = \Theta_\infty(E) \, \omega_{n-1} r^{n-1}$ eşitliğini sağlayan bir en küçükleyen konidir. $\Theta_\infty(E)$ sayısı ve verilen bir $r_j$ dizisi boyunca limit $x$'e bağlı değildir ve burada $x$, $\mathbb{R}^n$'nin herhangi bir noktası olabilir.
4. $U = \mathbb{R}^n$ ise ve bölüm bütün $r > 0$ için aynı değeri alıyorsa, $\{ y - x : y \in E \}$ bir en küçükleyen konidir. Tersine, bir en küçükleyen koni için $0$'daki bölüm sabittir.
:::

::: proof
*Madde 1.* @lem:mnsr-varifold gereğince $V_E$ durağandır ve ağırlığı $|D1_E|$'dir. $y$'deki düzlem $S = \nu_E(y)^\perp$'dir ve $P_{S^\perp}(y - x)$'in uzunluğu $|(y - x) \cdot \nu_E(y)|$'dir. Dolayısıyla $m = n - 1$ ile @thm:vrfd-monotonicity ilk iddiadır. @cor:vrfd-density gereğince yoğunluk destek üzerinde en az $1$'dir ve bu, son iddiayı verir.

*Madde 4.* $x = 0$ olsun. Bölüm sabitse @eq:mnsr-increase, $|D1_E|$'ye göre hemen her $y$ için $y \cdot \nu_E(y) = 0$ verir. $\varphi \in C_c^\infty(\mathbb{R}^n)$ ve $g(\lambda) = \int \varphi(y) \, 1_E(\lambda y) \, dy = \lambda^{-n} \int_E \varphi(\frac y\lambda) \, dy$ olsun. İntegral işareti altında türev alabiliriz ve şunu buluruz:
$$ g'(\lambda) = -\lambda^{-n-1} \int_E \Big( n \varphi\big( \tfrac y\lambda \big) + \tfrac y\lambda \cdot \nabla\varphi\big( \tfrac y\lambda \big) \Big) dy = -\lambda^{-n-1} \int_E \operatorname{div} \Big( \varphi\big( \tfrac y\lambda \big) \, y \Big) dy . $$ {#eq:mnsr-radial}
@eq:fper-normal gereğince son integral $\int \varphi(\frac y\lambda) \, y \cdot \nu_E \, d|D1_E| = 0$'dır. Dolayısıyla $g$ her $\varphi$ için sabittir ve hemen her $y$ için $1_E(\lambda y) = 1_E(y)$ olur. O hâlde $E$ bir konidir. Karşıtı için @eq:mnsr-scaling eşitliğini $E_{0,r} = E$ ile kullanın.

*Madde 2.* Her kompakt küme, bütün küçük $r$ değerleri için pencerenin içindedir. Dolayısıyla @thm:mnsr-compactness yakınsak bir alt dizi verir, $C$ limiti $\mathbb{R}^n$'de bir en küçükleyen kümedir ve o teoremin 4. maddesi gereğince $0 \in \partial C$ olur. Sayılabilir çokluktakiler dışında bütün $s > 0$ için $P(C; \partial B(0, s)) = 0$ olur ve o zaman şu geçerlidir:
$$ s^{1-n} P(C; B(0, s)) = \lim_{j \to \infty} (s r_j)^{1-n} P(E; B(x, s r_j)) = \omega_{n-1} \Theta(E, x) . $$ {#eq:mnsr-constant-quotient}
Her iki yan $s$'ye göre soldan süreklidir, bu yüzden bu eşitlik bütün $s$ için geçerlidir. Madde 4 gereğince $C$ bir konidir.

*Madde 3.* Bölüm azalmaz ve @prop:mnsr-density gereğince en çok $n \omega_n$'dir. Dolayısıyla $x \in \partial E$ için limit vardır ve madde 2'nin ispatı $r_j \to \infty$ için de işler. $x' \in \mathbb{R}^n$ başka bir nokta ve $p_j = \frac{x' - x}{r_j}$ olsun. O zaman $E_{x',r_j} = E_{x,r_j} - p_j$ ve $p_j \to 0$ olur. Küçük bir öteleme, $1_C$'nin kompakt bir küme üzerindeki integralini yalnızca az değiştirir; bu, $\int_K |1_C(y + p_j) - 1_C(y)| \, dy \to 0$ anlamındadır. Dolayısıyla her iki dizinin limiti aynı $C$'dir. $B(x', r)$ ve $B(x, r \pm |x' - x|)$ yuvarları iç içedir, bu yüzden bölümlerin limiti de aynıdır.
:::

$r \to \infty$ limiti için $C$'ye $E$'nin bir *küçültmesi* deriz. Farklı $r_j \to 0$ dizileri aynı koniyi mi verir? Bir sonraki sonucun gösterdiği gibi, regüler bir nokta için cevap evettir. Genel durumda yukarıdaki ispat bunu söylemez. Simon bunu, bir büyütme konisinin katlılığı $1$ olduğunda ve tepe noktası dışında tekil noktası bulunmadığında ispatladı [@simon1983b].

::: corollary cor:mnsr-regular-cone (Regüler noktalar ve yarı uzaylar) {lean="none: Mathlib has no sets of finite perimeter"}
$E$, $U$'da bir en küçükleyen küme ve $x \in U \cap \partial E$ olsun. Aşağıdakiler denktir.

1. $x$ noktası regülerdir.
2. $E$'nin $x$'teki büyütme konilerinden biri bir yarı uzaydır.
3. $\Theta(E, x) = 1$'dir, yani $r \to 0$ için $r^{1-n} P(E; B(x, r)) \to \omega_{n-1}$ olur.

Bu durumda $r \to 0$ için $E_{x,r} \to \{ y \cdot \nu_E(x) < 0 \}$ olur. $E$, $\mathbb{R}^n$'de bir en küçükleyen küme ise ve küçültmelerinden biri bir yarı uzaysa ya da $\Theta_\infty(E) = 1$ ise, $E$ bir yarı uzaydır.
:::

::: proof
*1'den 2'ye ve limit.* Regüler bir nokta $\partial^*E$'dedir ve @thm:fper-degiorgi teoreminin 1. maddesi limiti verir. *2'den 3'e.* Sınırında $0$ bulunan bir yarı uzayın $0$'daki bölümü $\omega_{n-1}$'dir ve @thm:mnsr-cones teoreminin 2. maddesi uygulanır.

*Son iddia.* Bir küçültme yarı uzaysa $\Theta_\infty(E) = 1$ olur. Bu geçerli olsun. O zaman $\partial E \ne \emptyset$ olur ve @cor:mnsr-reduced-regular gereğince $E$'nin regüler bir $x$ noktası vardır. Bu noktada bölüm, $r \to 0$ için $\omega_{n-1}$ limitiyle başlar, azalmaz ve $\omega_{n-1}$ limitiyle biter. Dolayısıyla sabittir ve @thm:mnsr-cones teoreminin 4. maddesi gereğince $\{ y - x : y \in E \}$ bir konidir. Bir koni, $0$'daki büyütmelerinin her birine eşittir ve regüler $x$ noktasında büyütme bir yarı uzaydır.

*3'ten 1'e.* $C$, $E$'nin $x$'teki bir büyütme konisi olsun. $0$'daki bölümü bütün yarıçaplar için $\omega_{n-1}$'dir, bu yüzden $\Theta_\infty(C) = 1$ olur ve son iddia gereğince $C$ bir $\{ y \cdot \nu < 0 \}$ yarı uzayıdır. Bu büyütmenin $r_j$ dizisi boyunca @eq:mnsr-excess-measure ve zayıf yıldız yakınsama $\mathbf{e}(E_{x,r_j}; 0, 1, \nu) \to 0$ verir. Dolayısıyla @thm:mnsr-epsilon teoreminin varsayımı en az bir $j$ için $B(x, r_j)$'de geçerlidir.
:::

::: lemma lem:mnsr-singular-limits (Tekil noktaların limitleri) {lean="none: Mathlib has no sets of finite perimeter"}
@thm:mnsr-compactness teoremindeki gibi $L^1_{\mathrm{loc}}(U)$'da $E_j \to E$ olsun. $x_j \in \operatorname{sing}(E_j)$ ve $x_j \to x \in U$ ise $x \in \operatorname{sing}(E)$ olur.
:::

::: proof
@thm:mnsr-compactness teoreminin 4. maddesi gereğince $x \in \partial E$ olur. $x$'in regüler olduğunu varsayalım ve $\nu = \nu_E(x)$ olsun. Normal, $x$'in yakınında süreklidir. Dolayısıyla öyle bir $r > 0$ vardır ki $B(x, 2r) \Subset U$ ve $(2r)^{1-n} \int_{B(x, 2r)} |\nu_E - \nu|^2 \, d|D1_E| < 2^{-n} \varepsilon(n)$ olur. $B(x, \frac{3r}{2})$ üzerinde $1$, başka yerlerde en çok $1$ olan bir $\varphi \in C_c(B(x, 2r))$ fonksiyonunu alalım. @eq:mnsr-excess-measure gereğince $E_j$ için bu fonksiyonla alınan integraller, $E$ için olan integrale yakınsar. Büyük $j$ için $B(x_j, r) \subset B(x, \frac{3r}{2})$ olur ve dolayısıyla şu geçerlidir:
$$ \mathbf{e}(E_j; x_j, r, \nu) \le 2^{n-1} (2r)^{1-n} \int \varphi \, |\nu_{E_j} - \nu|^2 \, d|D1_{E_j}| \le \varepsilon(n) . $$
O zaman @thm:mnsr-epsilon gereğince $x_j$, $E_j$'nin regüler bir noktasıdır; bu bir çelişkidir.
:::

Sözle: *tekil noktalar limitte yok olamaz.* $E_j = E_{x,r_j}$ ve $x_j = 0$ ile lemma, tekil bir noktadaki bir büyütme konisinin tekil bir koni olduğunu söyler.

::: example ex:mnsr-density-cone (Bir çift koninin yoğunluğu)
$C = \{ x \in \mathbb{R}^3 : |x_3| > |x| \cos\beta \}$, yarı açıklığı $\beta$ olan bir çift koni olsun. $B(0, r)$ içindeki iki yan yüzeyin toplam alanı $2\pi r^2 \sin\beta$'dır. Dolayısıyla $0$'daki bölüm sabittir ve oradaki yoğunluk $2\sin\beta$'dır. $\beta \le 30°$ için yoğunluk en çok $1$'dir ve @thm:mnsr-cones teoreminin 1. maddesi, hiçbir rakip kullanmadan, $\beta < 30°$ ise $C$'nin en küçükleyen küme olmadığını gösterir. $\beta = 30°$ için yoğunluk $1$'dir ve $0$ regüler bir nokta değildir. Dolayısıyla @cor:mnsr-regular-cone gereğince $C$ en küçükleyen küme değildir. Daha büyük $\beta$ için @ex:mnsr-double-cone örneğindeki disklere ihtiyacımız vardır. $0$'da sabit bir bölüm, bir koninin durağan olmasını gerektirmez.
:::

Hatta bir boşluk vardır: tekil bir noktadaki yoğunluk en az $1 + \varepsilon$'dur; burada $\varepsilon > 0$ yalnızca $n$'ye bağlıdır (@exr:mnsr-density-gap).

::: check chk:mnsr-cones
1. @eq:mnsr-increase, bir $E$ yarı uzayı ve sınırındaki bir $x$ noktası için ne söyler?
2. $E$, $Q \times \mathbb{R}$'de Scherk yüzeyinin altındaki bölge olsun. Büyütme konileri nelerdir?
3. $E$, $\mathbb{R}^n$'de $E \ne \emptyset$ ve $E \ne \mathbb{R}^n$ olan bir en küçükleyen küme olsun. $\Theta_\infty(E)$ hangi değerleri alamaz?
:::
