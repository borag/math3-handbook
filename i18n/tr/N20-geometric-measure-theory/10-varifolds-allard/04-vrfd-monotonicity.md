---
title: Monotonluk formülü
source: content/N20-geometric-measure-theory/10-varifolds-allard/04-vrfd-monotonicity.md
source_hash: "5b82a803"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V$ durağan olsun ve bir $x$ noktasının çevresindeki yuvarların içindeki kütleye bakalım. $x$'ten geçen bir düzlem için bu kütle $\omega_m r^m$'dir. Durağan bir varifold için kütlenin $r^m$'ye oranı, $r$ büyürken azalmaz. Bu tek olgu yoğunlukları, alanın alt sınırlarını ve limitleri denetler. İspat, uzayı $x$'ten çıkan ışınlar boyunca hareket ettirir.

::: theorem thm:vrfd-monotonicity (Monotonluk formülü) {lean="none: Mathlib has no varifolds"}
$V$, $U$ içinde ortalama eğriliği $\Lambda$ ile sınırlı bir varifold olsun; $x \in U$ ve $B(x, R) \subset U$ olsun. O zaman
$$ r \mapsto e^{\Lambda r} \, r^{-m} \, \lVert V \rVert(B(x, r)) $$ {#eq:vrfd-quotient}
fonksiyonu $(0, R)$ üzerinde azalmaz. $0 < \rho < \sigma < R$ için bu fonksiyonun $\rho$'dan $\sigma$'ya artışı en az şu kadardır:
$$ \int_{(B(x, \sigma) \setminus B(x, \rho)) \times \mathbf{G}(n, m)} \frac{|P_{S^\perp}(y - x)|^2}{|y - x|^{m + 2}} \, dV(y, S) . $$ {#eq:vrfd-increase}
$V$ durağansa $r^{-m} \lVert V \rVert(B(x, r))$ ifadesinin artışı @eq:vrfd-increase ifadesine eşittir.
:::

Buna **alan için monotonluk formülü** (monotonicity formula for area) deriz. İntegrali alınan ifade, teğet düzlemin $x$'e giden yönü içerdiği yerlerde $0$'dır. Bu yüzden yüzey $x$'ten çıkan ışınlardan oluştuğunda oran sabittir.

::: proof
$x = 0$ ve $\mu = \lVert V \rVert$ olsun. $\gamma \colon \mathbb{R} \to [0, 1]$, $C^1$ sınıfından ve artmayan bir fonksiyon olsun; $(-\infty, \frac12]$ üzerinde $\gamma = 1$ ve $[1, \infty)$ üzerinde $\gamma = 0$ olsun. $0 < r < R$ için $X(y) = \gamma(\frac{|y|}{r}) y$ vektör alanını alalım. Bu alan $C^1$ sınıfındandır ve desteği $\overline{B}(0, r) \subset U$ içindedir. Şöyle yazalım:
$$ q(y, S) = \frac{|P_{S^\perp} y|^2}{|y|^2} \quad (q = 0 \text{ eğer } y = 0) , \qquad I(r) = \int \gamma \Big( \frac{|y|}{r} \Big) d\mu , \qquad J(r) = \int \gamma \Big( \frac{|y|}{r} \Big) q \, dV . $$

*Diverjans.* $\operatorname{div}_S y = m$ ve $y \cdot P_S y = |P_S y|^2 = |y|^2(1 - q)$ eşitlikleri geçerlidir. Buna göre
$$ \operatorname{div}_S X = m \gamma \Big( \frac{|y|}{r} \Big) + \gamma' \Big( \frac{|y|}{r} \Big) \frac{|y|}{r} (1 - q) = m \gamma \Big( \frac{|y|}{r} \Big) - (1 - q) \, r \, \frac{\partial}{\partial r} \gamma \Big( \frac{|y|}{r} \Big) . $$
$r$'ye göre türev, $r$ kompakt bir aralıktayken sınırlıdır, bu yüzden integral alabiliriz:
$$ \delta V(X) = m I(r) - r I'(r) + r J'(r) . $$ {#eq:vrfd-derivative-identity}

*Eşitsizlik.* @eq:vrfd-derivative-identity eşitliğinden $(r^{-m} I)' = r^{-m} J' - r^{-m-1} \delta V(X)$ elde ederiz. @eq:vrfd-bounded-curvature gereğince $|\delta V(X)| \le \Lambda \int \gamma(\frac{|y|}{r}) |y| \, d\mu \le \Lambda r I(r)$ olur. Dolayısıyla
$$ \big( e^{\Lambda r} r^{-m} I(r) \big)' \ge e^{\Lambda r} r^{-m} J'(r) \ge r^{-m} J'(r) \ge 0 , $$ {#eq:vrfd-smooth-monotone}
çünkü $\gamma(\frac{|y|}{r})$, $r$'ye göre azalmaz. $\delta V = 0$ ise $(r^{-m} I)' = r^{-m} J'$ olur.

*İntegral alma.* @eq:vrfd-smooth-monotone eşitsizliğinin $\rho$'dan $\sigma$'ya integralini alalım. Sağ taraf $\int g \, q \, dV$ olur; burada
$$ g(y) = \int_\rho^\sigma r^{-m} \frac{\partial}{\partial r} \gamma \Big( \frac{|y|}{r} \Big) dr = \Big[ r^{-m} \gamma \Big( \frac{|y|}{r} \Big) \Big]_{r = \rho}^{r = \sigma} + m \int_\rho^\sigma r^{-m-1} \gamma \Big( \frac{|y|}{r} \Big) dr . $$

*Limit.* $(-\infty, 1)$ aralığının gösterge fonksiyonuna artarak yaklaşan bir $\gamma$ fonksiyonları dizisi alalım. Yalnızca $0$ yakınında $\gamma = 1$ olması özelliği kullanıldı, bu yüzden geçiş $1$'e yakın olabilir. O zaman *her* $r \in (0, R)$ için $I(r) \to \mu(B(0, r))$ olur. $g$ fonksiyonları $3 \rho^{-m}$ ile sınırlıdır ve $B(0, \sigma)$ dışında sıfırdır. Limitleri $|y| < \rho$ için ve $|y| \ge \sigma$ için $0$'dır. $\rho \le |y| < \sigma$ için limit $\sigma^{-m} + (|y|^{-m} - \sigma^{-m}) = |y|^{-m}$ olur. Böylece $\int g q \, dV$, baskın yakınsaklık gereğince @eq:vrfd-increase ifadesine yakınsar.
:::

@fig:vrfd-monotonicity oranı üç yüzey için gösteriyor.

::: figure fig:vrfd-monotonicity {fig=n20-vrfd-monotonicity width=0.95}
Uzaydaki üç durağan yüzey için $\frac{\lVert V \rVert(B(x, r))}{\pi r^2}$ oranı. Bir düzlem için oran $1$'dir. Katenoit ve boynunun bir noktası için oran $1$'den $2$'ye yükselir. Üç yarı düzlem ve ayrıta uzaklığı $1$ olan bir nokta için oran $r = 1$'e kadar $1$'dir, sonra $\frac32$'ye yükselir.
:::

::: corollary cor:vrfd-density (Yoğunluk ve destek) {lean="none: Mathlib has no varifolds"}
$V$'nin $U$ içindeki ortalama eğriliği $\Lambda$ ile sınırlı olsun.

1. Her $x \in U$ noktasında $\Theta^m(\lVert V \rVert, x)$ yoğunluğu vardır ve sonludur. $B(x, r) \subset U$ ise $\lVert V \rVert(B(x, r)) \ge e^{-\Lambda r} \, \Theta^m(\lVert V \rVert, x) \, \omega_m r^m$ olur.
2. Yoğunluk üstten yarı süreklidir: $U$ içinde $x_j \to x$ olması $\limsup_j \Theta^m(\lVert V \rVert, x_j) \le \Theta^m(\lVert V \rVert, x)$ olmasını gerektirir.
3. $\Theta^m(\lVert V \rVert, x) \ge 1$ eşitsizliğinin $\lVert V \rVert$-hemen her $x$ için geçerli olduğunu varsayalım; örneğin $V$ bir integral varifold olsun. O zaman bu eşitsizlik $\lVert V \rVert$ ölçüsünün desteğinin her $x$ noktasında geçerlidir ve
$$ \lVert V \rVert(B(x, r)) \ge e^{-\Lambda r} \omega_m r^m \qquad \text{eğer } B(x, r) \subset U . $$ {#eq:vrfd-lower-mass}
$M$ desteğinin $\mathcal{H}^m$ ölçüsü $U$'nun kompakt alt kümeleri üzerinde sonludur ve integral bir $V$, $\mathbf{v}(M, \Theta^m(\lVert V \rVert, \cdot))$ varifolduna eşittir.
:::

::: proof
$\mu = \lVert V \rVert$ olsun. *Madde 1.* @eq:vrfd-quotient oranının $r \to 0$ için bir limiti vardır ve $e^{\Lambda r} \to 1$ olur. Bu yüzden $\frac{\mu(B(x, r))}{\omega_m r^m}$, $\omega_m$ çarpanı farkıyla aynı limite sahiptir. Kapalı yuvarlar aynı limiti verir, çünkü her $\varepsilon > 0$ için $B(x, r) \subset \overline{B}(x, r) \subset B(x, (1 + \varepsilon) r)$ olur. Limit, en çok $r$'deki oran kadardır. $B(x, r) \subset U$ için $r$'ye artarak yaklaşan yarıçaplar kullanın.

*Madde 2.* $B(x, 2r) \subset U$ ve $|x_j - x| < r$ olsun. Madde 1 gereğince
$$ \Theta^m(\mu, x_j) \, \omega_m r^m \le e^{\Lambda r} \mu(B(x_j, r)) \le e^{\Lambda r} \mu \big( B(x, r + |x_j - x|) \big) . $$
$j \to \infty$ için sağ tarafın limiti en çok $e^{\Lambda r} \mu(\overline{B}(x, r))$ olur. $\omega_m r^m$ ile bölün ve $r \to 0$ alın.

*Madde 3.* Yoğunluğu en az $1$ olan noktalar destek içinde yoğundur, çünkü desteğin bir noktasının çevresindeki her yuvarın ağırlığı pozitiftir. Madde 2 gereğince desteğin bütün noktalarının yoğunluğu en az $1$'dir ve madde 1, @eq:vrfd-lower-mass eşitsizliğini verir. @thm:hcov-density-comparison gereğince kompakt $K$ için $\mathcal{H}^m(M \cap K) \le \mu(K) < \infty$ olur. $V = \mathbf{v}(M', \theta)$ integral olsun. $M'$, bir sıfır kümesi farkıyla, yoğunluğu pozitif olan noktaların kümesidir. Bu yüzden $M'$, bir sıfır kümesi farkıyla $M$'nin bir alt kümesidir ve $M$'nin bütün noktalarının yoğunluğu pozitiftir.
:::

Doğrultulabilir bir varifold, @ex:rcfb-dense örneğindeki gibi, hiçbir şeyi doldurmadan yoğun olabilir. Madde 3, ortalama eğriliği sınırlı olan bir integral varifold için bunu dışlar: böyle bir varifold, alanı yerel olarak sonlu olan kapalı bir küme üzerinde yaşar. Madde 3 şunu da gösterir: katlılığı tam sayı olan, bir yuvarın merkezinden geçen ve yuvarın içinde sınırı olmayan durağan bir yüzeyin alanı en az düz bir diskin alanı kadardır.

::: example ex:vrfd-three-halves (Üç yarı düzlem)
$V$, $\mathbb{R}^3$ içinde ortak bir ayrıtı olan ve aralarındaki açılar $120°$ olan üç yarı düzlemden oluşsun. @ex:vrfd-rays gereğince $V$ durağandır. Ayrıtın bir noktasının çevresindeki bir yuvar üç yarım disk içerir, bu yüzden oradaki yoğunluk $\frac32$'dir. Ayrıttan uzakta, yapraklar üzerinde yoğunluk $1$'dir.

Bu bir doğal sayı değildir, yine de $V$ integraldir. Tanım, hemen her noktada doğal sayılar ister ve ayrıtın $\mathcal{H}^2$ ölçüsü sıfırdır. Ayrıttaki $\frac32$ yoğunluğu, yakındaki $1$ yoğunluklarının limitinden küçük değildir. Böylece örnek, @cor:vrfd-density içindeki madde 2'nin izin verdiği yönde bir sıçrama gösterir.
:::

::: example ex:vrfd-catenoid (Bir katenoit için oran)
$x_1^2 + x_2^2 = \cosh^2 x_3$ katenoidi için $\vec H = 0$ olur. Boynun $p = (1, 0, 0)$ noktasını alalım. Silindirik koordinatlarda alan elemanı $\cosh^2 z \, d\omega \, dz$'dir. $(\cosh z \cos \omega, \cosh z \sin \omega, z)$ noktası, $\cosh^2 z - 2 \cosh z \cos \omega + 1 + z^2 < r^2$ ise $B(p, r)$ içindedir. `varifolds` paketinin `CatenoidRatio` programı bunu $\omega$ için çözer ve $z$ üzerinden integral alır:

| $r$ | $0.1$ | $1$ | $2$ | $5$ | $10$ | $20$ |
| --- | --- | --- | --- | --- | --- | --- |
| oran | $1.001$ | $1.113$ | $1.455$ | $1.749$ | $1.875$ | $1.948$ |

$r \to 0$ için yüzey, teğet düzlemi gibi görünür. $r \to \infty$ için iki yarı, $r$ ile bölündükten sonra birbirine yaklaşan iki paralel düzlem gibi görünür: yükseklik yalnızca $\log r$ gibi büyür. Bu yüzden limit $2$'dir.
:::

::: check chk:vrfd-monotonicity
1. İspatta $\gamma$'nın hangi özelliği $J' \ge 0$ olmasını sağlar?
2. $B(0, 1)$ içindeki durağan bir integral varifoldun kütlesi $1.9 \, \omega_m$'dir. $0$ noktasının yoğunluğu hangi değerleri alabilir?
3. Bir $D \subset \mathbb{R}^2$ diski ve bir $S$ doğrusu için $V = \mathcal{H}^2 \llcorner D \otimes \delta_S$ olsun; burada $n = 2$ ve $m = 1$'dir. $V$'nin $D$'nin noktalarındaki yoğunluğu nedir? $V$, $D$'nin içinde durağan mıdır?
:::
