---
title: Bir izdüşümle alınan dilimler
source: content/N20-geometric-measure-theory/09-federer-fleming/04-fefl-slices-bv.md
source_hash: "956b8be1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 8.7 bir akımı bir fonksiyonla keser ve boyut bir azalır. Aynı anda $m$ koordinatla kesilince $m$ boyutlu bir akımın dilimleri noktalardır. Bu noktaların yavaş hareket ettiğini ispatlıyoruz.

$I = (i_1 < \dots < i_m)$ olsun, $\pi(x) = (x_{i_1}, \dots, x_{i_m})$ koordinat izdüşümü $\mathbb{R}^n \to \mathbb{R}^m$ olsun ve $dx^I = dx^{i_1} \wedge \dots \wedge dx^{i_m}$ olsun.

::: example ex:fefl-circle-slices (Bir çemberin dilimleri)
$T$, saat yönünün tersine dolaşılan birim çember olsun ve $\pi(x_1, x_2) = x_1$ olsun. $|y| < 1$ için $s = \sqrt{1 - y^2}$ olsun. Çemberin alt yarısı sağa doğru, üst yarısı sola doğru gider, dolayısıyla
$$ T(\psi(x_1) \, \varphi \, dx^1) = \int_{-1}^1 \psi(y) \, \big( \varphi(y, -s) - \varphi(y, s) \big) \, dy . $$
$y$'deki dilim $[\![(y, -s)]\!] - [\![(y, s)]\!]$ akımıdır. $0$'a yakın $y$ için iki nokta $y$ ile yavaş hareket eder. $y = 1$ yakınında ise hızlı, $\frac{|y|}{s}$ hızıyla hareket ederler. Orada uzunluk ölçüsünün izdüşümünün yoğunluğu büyüktür: $\frac2s$. @fig:fefl-slices içindeki bir eğrinin bazı konumların üzerinde bir noktası, bazılarının üzerinde üç noktası vardır.
:::

::: figure fig:fefl-slices {fig=n20-fefl-slices width=0.95}
(a) Bir eğri ve iki $y$ ve $y'$ konumunun üzerindeki noktalar, işaretleriyle birlikte. (b) İşaretli noktanın çevresindeki bir $\varphi$ tümseği için $y \mapsto T_y(\varphi)$ fonksiyonu. Bu fonksiyon sınırlı değişimlidir.
:::

## Ölçü olarak dilimler

$T$, kompakt destekli, $m \ge 1$ boyutlu bir normal akım olsun. $\varphi \in C_c^\infty(\mathbb{R}^n)$ için $T \llcorner \varphi$ akımı @eq:curr-product-rule gereğince normaldir. $\pi$ altındaki görüntüsü, $\mathbb{R}^m$ içinde en yüksek boyutlu bir normal akımdır. Dolayısıyla @thm:curr-top-dimension gereğince öyle bir $u_\varphi \in BV(\mathbb{R}^m)$ fonksiyonu vardır ki
$$ \pi_\#( T \llcorner \varphi ) = [\![\mathbb{R}^m]\!] \llcorner u_\varphi , \qquad \int_{\mathbb{R}^m} \psi \, u_\varphi \, dy = T \big( (\psi \circ \pi) \, \varphi \, dx^I \big) $$ {#eq:fefl-slice-function}
eşitlikleri $\psi \in C_c^\infty(\mathbb{R}^m)$ için sağlanır. Örnekte $u_\varphi(y)$, dilimin $\varphi$'deki değeridir. Genel durumda bunu tanım olarak kullanırız. $\nu = \pi_\#( \lVert T \rVert + \lVert \partial T \rVert )$ olsun; bu, $\mathbb{R}^m$ üzerinde sonlu bir ölçüdür. Bu ölçünün *maksimal fonksiyonu* şudur:
$$ M\nu(y) = \sup_{r > 0} \frac{\nu( \overline{B}(y, r) )}{\omega_m r^m} . $$ {#eq:fefl-maximal}

::: theorem thm:fefl-slices-bv (Bir izdüşümle alınan dilimler) {lean="none: Mathlib has no currents and no functions of bounded variation of several variables"}
$T$, $\mathbb{R}^n$ üzerinde kompakt destekli, $m \ge 1$ boyutlu bir normal akım olsun.

1. Hemen her $y \in \mathbb{R}^m$ için $\operatorname{supp} T \cap \pi^{-1}(y)$ üzerinde öyle bir sonlu işaretli $T_y$ ölçüsü vardır ki her $\varphi \in C_c^\infty(\mathbb{R}^n)$ için, hemen her $y$ için $T_y(\varphi) = u_\varphi(y)$ olur. $T_y$ ölçüleri, $y$'lerin bir sıfır kümesi farkıyla biriciktir ve $\int_{\mathbb{R}^m} \mathbf{M}(T_y) \, dy \le \mathbf{M}(T)$ olur.
2. $|Du_\varphi| \le \sup |\varphi| \; \pi_\# \lVert \partial T \rVert + \sup |d\varphi| \; \pi_\# \lVert T \rVert$ eşitsizliği $\varphi \in C_c^\infty(\mathbb{R}^n)$ için sağlanır.
3. Öyle bir $c = c(m)$ sabiti ve öyle bir $N$ sıfır kümesi vardır ki $y, y' \notin N$ için ve $|\varphi| \le 1$ ile $\operatorname{Lip}(\varphi) \le 1$ koşullarını sağlayan bütün $\varphi$ fonksiyonları için
$$ |T_y(\varphi) - T_{y'}(\varphi)| \le c \, |y - y'| \, \big( M\nu(y) + M\nu(y') \big) . $$ {#eq:fefl-slices-lipschitz}
:::

$T_y = \langle T, \pi, y \rangle$ yazarız ve buna $T$'nin $y$ üzerindeki *dilimi* deriz. $m = 1$ ve $\pi(x) = x_i$ için bu, hemen her $y$ için @def:curr-slice tanımındaki $\langle T, x_i, y \rangle$ dilimidir. Her iki durumda da $\psi(y)$ ile dilimin $\varphi$'deki değerinin çarpımının integrali $T(\psi(x_i) \, \varphi \, dx^i)$ olur ve $T_y$'ler biriciktir. Madde 3 şunu söyler: dilimlerin uzaklığını düz normdaki gibi $\varphi$ test fonksiyonlarıyla ölçersek, dilimler her $\{M\nu \le \lambda\}$ kümesi üzerinde $y$'nin bir Lipschitz fonksiyonudur. Sıradaki lemma böyle kümelerin büyük olduğunu gösterir.

::: lemma lem:fefl-maximal (Maksimal fonksiyon) {lean="none: Mathlib has no functions of bounded variation of several variables"}

1. $\nu$, $\mathbb{R}^m$ üzerinde sonlu bir ölçü olsun. $\lambda > 0$ için $|\{ M\nu > \lambda \}| \le \frac{c}{\lambda} \, \nu(\mathbb{R}^m)$ olur.
2. $u \in BV(\mathbb{R}^m)$ olsun. Öyle bir sıfır kümesi vardır ki onun dışındaki bütün $y, y'$ için
$$ |u(y) - u(y')| \le c \, |y - y'| \, \big( M|Du|(y) + M|Du|(y') \big) . $$ {#eq:fefl-pointwise}
:::

::: proof
1. $A = \{M\nu > \lambda\}$ kümesi açıktır, çünkü yakındaki bir noktanın çevresindeki biraz daha büyük bir yuvarın oranı da $\lambda$'dan büyüktür. Her $y \in A$, $|\overline{B}| < \frac1\lambda \nu(\overline{B})$ koşulunu sağlayan bir kapalı $\overline{B}$ yuvarının merkezidir. Bu yuvarların yarıçapları sınırlıdır. @thm:hcov-besicovitch gereğince bu türden ayrık yuvarların $2 \cdot 9^m$ ailesi $A$'yı örter. Her ailede hacimlerin toplamı en çok $\frac1\lambda \nu(\mathbb{R}^m)$ olur.

2. $y$, $u$'nun bir Lebesgue noktası olsun (@cor:hcov-lebesgue-points) ve $u_{y,r}$, $u$'nun $B(y, r)$ üzerindeki ortalaması olsun. @thm:fper-poincare gereğince
$$ |u_{y,r/2} - u_{y,r}| \le \frac{2^m}{\omega_m r^m} \int_{B(y, r)} |u - u_{y,r}| \, dx \le \frac{c \, r}{\omega_m r^m} \, |Du|(B(y, r)) \le c \, r \, M|Du|(y) . $$
$r, \frac r2, \frac r4, \dots$ yarıçapları üzerinden toplam $|u(y) - u_{y,r}| \le 2c \, r \, M|Du|(y)$ verir. Şimdi $r = |y - y'|$ olsun. $B(y', r) \subset B(y, 2r)$ olduğundan aynı kestirim $|u_{y',r} - u_{y,2r}| \le c \, r \, M|Du|(y)$ verir. Üç farkı, yani $u(y) - u_{y,2r}$, $u_{y,2r} - u_{y',r}$ ve $u_{y',r} - u(y')$ farklarını toplayın.
:::

::: proof {of=thm:fefl-slices-bv}
*Madde 2.* @eq:curr-product-rule gereğince $\partial(T \llcorner \varphi) = (\partial T) \llcorner \varphi - T \llcorner d\varphi$ olur. İzdüşüm kütleleri artırmaz ve @thm:curr-top-dimension gereğince $|Du_\varphi| = \lVert \pi_\# \partial (T \llcorner \varphi) \rVert$ olur. İddia budur.

*Madde 1.* $g$, $\pi_\# \lVert T \rVert$ ölçüsünün Lebesgue ölçüsüne göre türevi olsun. @thm:hcov-differentiation gereğince $g$ hemen her yerde sonludur ve $\int g \, dy \le \mathbf{M}(T)$ olur. @eq:fefl-slice-function ve Lebesgue'in $y$ noktalarına ilişkin teoremi gereğince hemen her yerde $|u_\varphi(y)| \le g(y) \sup |\varphi|$ olur. $\mathcal{C}$, $C_c^\infty(\mathbb{R}^n)$ içindeki fonksiyonların, $\mathbb{Q}$ üzerinde bir vektör uzayı olan ve düzgün norma göre $C_c(\mathbb{R}^n)$ içinde yoğun olan sayılabilir bir kümesi olsun. Bu kümeyi şu özellikteki fonksiyonlarla alırız: her $B(0, k)$ yuvarı, kümenin $C_c(B(0, k))$ içinde yoğun olan bir parçasının desteklerini içerir. Hemen her $y$ için $\varphi \mapsto u_\varphi(y)$ dönüşümü $\mathcal{C}$ üzerinde $\mathbb{Q}$'ya göre doğrusaldır ve $g(y) \sup |\varphi|$ sınırını sağlar. Dolayısıyla $C_c(\mathbb{R}^n)$ uzayına genişler ve @thm:hcov-vector-riesz gereğince $\mathbf{M}(T_y) \le g(y)$ koşulunu sağlayan işaretli bir $T_y$ ölçüsüdür.

$\varphi \in C_c^\infty(\mathbb{R}^n)$ olsun ve $\varphi_j \in \mathcal{C}$ dizisi $\varphi$'ye düzgün yakınsasın. O zaman $\int |u_{\varphi_j} - u_\varphi| \, dy \le \sup |\varphi_j - \varphi| \; \mathbf{M}(T) \to 0$ olur. Dolayısıyla bir alt dizi için hemen her yerde $u_{\varphi_j}(y) \to u_\varphi(y)$ olur. Buradan hemen her yerde $u_\varphi(y) = T_y(\varphi)$ çıkar. $T_y$'ler biriciktir, çünkü $\mathcal{C}$ üzerindeki değerleri bir sıfır kümesinin dışında verilmiştir.

$\varphi$'nin desteği $\operatorname{supp} T$ ile kesişmiyorsa $u_\varphi = 0$ olur. Sayılabilir sayıda $\varphi$ ile, hemen her $y$ için $T_y$'nin $\operatorname{supp} T$ üzerinde yaşadığını görürüz. $\zeta \in C_c^\infty(\mathbb{R}^m)$ olsun. @eq:fefl-slice-function gereğince $(\zeta \circ \pi) \varphi$ için olan fonksiyon $\zeta u_\varphi$'dir, dolayısıyla $T_y((\zeta \circ \pi) \varphi) = \zeta(y) T_y(\varphi)$ olur. Bunu düzgün norma göre yoğun, sayılabilir sayıda $\zeta$ ve $\varphi$ için kullanın. Hemen her $y$ için $T_y$'nin $\pi^{-1}(y)$ üzerinde yaşadığı çıkar.

*Madde 3.* Kompakt destekli, $|\varphi| \le 1$ ve $\operatorname{Lip}(\varphi) \le 1$ koşullarını sağlayan bütün pürüzsüz $\varphi$'lerin kümesinin, $\operatorname{supp} T$ üzerinde düzgün yakınsaklığa göre bu kümede yoğun olan sayılabilir bir $\mathcal{L}$ alt kümesi vardır. $\varphi \in \mathcal{L}$ için madde 2, $|Du_\varphi| \le \nu$ verir. Dolayısıyla @eq:fefl-pointwise, bir sıfır kümesinin dışında, $\varphi$ için @eq:fefl-slices-lipschitz ile aynıdır. Bu sıfır kümelerinin bütün $\varphi \in \mathcal{L}$ üzerinden birleşimini alın. Madde 3'teki gibi her Lipschitz $\varphi$, $\operatorname{supp} T$ üzerinde $\mathcal{L}$ içindeki fonksiyonların düzgün limitidir. Bunu görmek için onu yumuşatın ve uzakta $1$'den $0$'a yavaşça düşen bir fonksiyonla çarpın. Çarpımın Lipschitz sabiti, küçük bir $\delta$ ile $1 + \delta$ olabilir, bu yüzden çarpımı $1 + \delta$'ya bölün. @eq:fefl-slices-lipschitz eşitsizliğinin her iki tarafı da limite geçer.
:::

@eq:fefl-slice-function gereğince $T_I = \langle dx^I, \vec{T} \rangle \, \lVert T \rVert$ ölçüsü $\int \varphi \, (\psi \circ \pi) \, dT_I = \int \psi(y) \, T_y(\varphi) \, dy$ eşitliğini sağlar. Her iki taraf da $\varphi$'nin fonksiyonu olarak birer ölçüdür, dolayısıyla her sınırlı Borel fonksiyonu $\varphi$ için
$$ \int_{\mathbb{R}^n} \varphi \, dT_I = \int_{\mathbb{R}^m} T_y(\varphi) \, dy . $$ {#eq:fefl-slice-measure}

## Doğrultulabilir akımların dilimleri

::: proposition prop:fefl-slices-whole (Doğrultulabilir akımların dilimleri tam sayılıdır) {lean="none: Mathlib has no currents and no coarea formula"}
$T$, $E, \theta, \tau$ ile verilen, $m \ge 1$ boyutlu, doğrultulabilir ve normal bir akım olsun. Hemen her $y \in \mathbb{R}^m$ için $E \cap \pi^{-1}(y)$ kümesi sonludur ve
$$ T_y = \sum_{x \in E, \, \pi(x) = y} \operatorname{sgn} \langle dx^I, \tau(x) \rangle \, \theta(x) \, [\![x]\!] . $$ {#eq:fefl-slices-whole}
:::

::: proof
$\langle dx^I, \tau(x) \rangle$ sayısı, $\pi$'nin $T_xE$'nin bir ortonormal tabanı üzerindeki determinantıdır, dolayısıyla mutlak değeri $J^E \pi(x)$ Jacobi determinantıdır. @thm:rcfb-coarea teoreminden $k = m$ ile
$$ \begin{aligned} T( (\psi \circ \pi) \, \varphi \, dx^I ) &= \int_E (\psi \circ \pi) \, \varphi \, \operatorname{sgn} \langle dx^I, \tau \rangle \, \theta \, J^E \pi \, d\mathcal{H}^m \\ &= \int_{\mathbb{R}^m} \psi(y) \sum_{x \in E, \, \pi(x) = y} \varphi(x) \operatorname{sgn} \langle dx^I, \tau(x) \rangle \, \theta(x) \, dy . \end{aligned} $$
İşaretin ve $\varphi$'nin yerine $1$ konursa $y$ üzerinden integral en çok $\mathbf{M}(T)$ olur. Dolayısıyla hemen her $y$ için $\theta(x)$'lerin toplamı sonludur ve sonlu sayıda $x$ vardır. İddia, @thm:fefl-slices-bv teoreminin 1. maddesindeki biriciklikten çıkar.
:::

Koordinatlarla birbiri ardına da kesebiliriz. Bu, sınırın izini sürmemizi sağlar.

::: lemma lem:fefl-iterated (Koordinatlar birbiri ardına) {lean="none: Mathlib has no currents"}
$T$, kompakt destekli, $m \ge 2$ boyutlu ve normal olsun, $J = (i_1 < \dots < i_{m-1})$ olsun. Hemen her $y \in \mathbb{R}^{m-1}$ için
$$ S^1 = \langle T, x_{i_1}, y_1 \rangle , \quad S^2 = \langle S^1, x_{i_2}, y_2 \rangle , \quad \dots , \quad S_y = S^{m-1} = \langle S^{m-2}, x_{i_{m-1}}, y_{m-1} \rangle $$
dilimleri normal akımlar olarak vardır ve $\partial S_y = (-1)^{m-1} \, (\partial T)_y$ olur; burada $(\partial T)_y$, $\partial T$'nin $J$ içindeki koordinatlarla alınan dilimidir. $T$ doğrultulabilir ise $S_y$, hemen her $y_1$ için, sonra hemen her $y_2$ için ve böyle devam ederek, $1$ boyutlu doğrultulabilir bir akımdır.
:::

::: proof
@thm:curr-slicing gereğince bir normal akımın hemen her dilimi normaldir, dolayısıyla hemen her $y_1$ için, sonra hemen her $y_2$ için ve böyle devam ederek, $S^k$'ler vardır. Bu teoremin 1. maddesi gereğince her adım $-1$ çarpanını verir. Dolayısıyla $\partial S_y$, $\partial T$'den aynı $m - 1$ kesmeyle elde ettiğimiz akımın $(-1)^{m-1}$ katıdır. Pürüzsüz $f$ ve normal $N$ için, @prop:curr-integral-slices önermesinin ispatındaki gibi, $\int \psi(r) \langle N, f, r \rangle(\omega) \, dr = N(\psi(f) \, df \wedge \omega)$ olur. Bunu $m - 1$ kez kullanın. $\partial T$'nin son dilimi $\varphi$'ye uygulanıp $\psi_1(y_1) \cdots \psi_{m-1}(y_{m-1})$ ile çarpılarak integrali alınınca $\partial T( \psi_1(x_{i_1}) \cdots \psi_{m-1}(x_{i_{m-1}}) \, \varphi \, dx^J )$ verir. @eq:fefl-slice-function gereğince $(\partial T)_y$ dilimi aynı sayıyı verir. Dolayısıyla ikisi hemen her $y$ için aynıdır. $T$ doğrultulabilir ise @prop:curr-integral-slices gereğince her $S^k$ de doğrultulabilirdir.

*Ölçülebilirlik.* Bir $\langle N, f, r \rangle$ diliminin bir formdaki değeri, $k \to \infty$ için $N(\gamma_k(f - r) \, d\omega) - \partial N(\gamma_k(f - r) \, \omega)$ ifadesinin limitidir; burada $\gamma_k$ süreklidir ve azalarak $(-\infty, 0]$ aralığının gösterge fonksiyonuna yakınsar. $N$ önceki değişkenlere Borel biçimde bağlıysa bu sayılar o değişkenlere göre Borel, $r$'ye göre süreklidir. Dolayısıyla son dilim $y$'nin bir Borel fonksiyonudur ve Fubini teoremi, normal akımlar ve sınırları hakkında $y_1$ için, sonra $y_2$ için ve böyle devam eden önermeleri, hemen her $y$ hakkındaki önermelere dönüştürür.
:::

::: check chk:fefl-slices-bv
1. Düzlemde $a = (3, 4)$ olmak üzere $T = [\![0, a]\!]$ olsun. $T$'nin $x_1$ ile ve $x_2$ ile alınan dilimlerini hesaplayın ve her ikisi için $\int \mathbf{M}(T_y) \, dy \le \mathbf{M}(T)$ eşitsizliğini kontrol edin.
2. $T$, @ex:curr-spread örneğindeki akış olsun. $\pi = x_1$ için ve $\pi = x_2$ için $T_y$ nedir?
3. @ex:fefl-circle-slices örneğinde $\pi = x_1$ için $\nu$ nedir? $y \to 1$ için $M\nu(y)$ sınırlı kalır mı?
:::
