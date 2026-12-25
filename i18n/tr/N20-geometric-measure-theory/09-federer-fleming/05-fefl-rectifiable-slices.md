---
title: Dilimlerden doğrultulabilirlik
source: content/N20-geometric-measure-theory/09-federer-fleming/05-fefl-rectifiable-slices.md
source_hash: "093b4529"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:fefl-slices-whole gereğince doğrultulabilir bir akımın dilimleri, katlılıkları tam sayı olan noktaların sonlu toplamlarıdır. Bu kısım karşıtını ispatlar. Boyutu $m$ olan kümeler hakkındaki bir önermeyi noktalar hakkındaki bir önermeye dönüştürür.

::: theorem thm:fefl-rectifiable-slices (Dilimlerden doğrultulabilirlik) {lean="none: Mathlib has no currents and no rectifiable sets"}
$T$, $\mathbb{R}^n$ üzerinde boyutu $m \ge 1$ olan, kompakt destekli bir normal akım olsun. $m$ koordinata yapılan her $\pi$ koordinat izdüşümü ve hemen her $y \in \mathbb{R}^m$ için $T_y$ diliminin, katlılıkları tam sayı olan noktaların sonlu bir toplamı olduğunu varsayalım. O zaman $T$ doğrultulabilirdir.
:::

Bir izdüşüm yetmez. @ex:curr-spread örneğindeki bir kareden geçen akışın $x_2$ koordinatına göre dilimleri $0$'dır, ama $x_1$'e göre dilimleri doğru parçaları üzerine yayılmıştır. Sıfır dilimi boş toplam sayılır. $m = n$ için teorem, $u$ hemen her yerde tam sayı değerler alıyorsa $[\![\mathbb{R}^n]\!] \llcorner u$ akımının doğrultulabilir olduğunu söyler.

İspatın dört adımı vardır. Dilimlerin noktaları sayılabilir çoklukta Lipschitz grafiğin üzerindedir. Bu yüzden $\lVert T \rVert$ ölçüsü doğrultulabilir bir küme üzerinde yaşar. Sonra bir büyütme $\vec{T}$'nin yönünü verir, dilimler de katlılığı verir.

## Noktalar grafiklerin üzerindedir

::: lemma lem:fefl-graphs (Dilimlerin noktaları grafiklerin üzerindedir) {lean="none: Mathlib has no currents"}
$T$ ve $\pi$ teoremdeki gibi olsun. Öyle sayılabilir çoklukta $g_i \colon \mathbb{R}^m \to \mathbb{R}^n$ Lipschitz dönüşümü vardır ki hemen her $y$ için $T_y$ toplamının bütün noktaları $\bigcup_i g_i(\mathbb{R}^m)$ içindedir.
:::

::: proof
$N$, @thm:fefl-slices-bv içindeki 3. maddenin sıfır kümesi ile $T_y$'nin, katlılıkları tam sayı olan noktaların sonlu bir toplamı olmadığı $y$'lerin birleşimi olsun. $\lambda \ge 1$, $q \ge 1$ ve $z \ne 0$ tam sayılarını alalım ve $\rho = \frac1q$ koyalım. $X(\lambda, \rho, z)$, $y = \pi(x)$ noktası aşağıdakileri sağlayan $x \in \mathbb{R}^n$ noktalarının kümesi olsun:

- $y \notin N$ ve $M\nu(y) \le \lambda$;
- $T_y$'nin $x$ noktasındaki katlılığı $z$'dir ve $T_y$'nin bütün öbür noktalarının $x$'e uzaklığı en az $\rho$'dur.

@lem:fefl-maximal gereğince hemen her $y$ için $M\nu(y) < \infty$ olur. Bu yüzden hemen her $y$ için $T_y$'nin bütün noktaları bu sayılabilir çokluktaki kümelerin birleşimindedir.

$x, x' \in X(\lambda, \rho, z)$ ve $|x - x'| < \frac \rho2$ olsun; $y = \pi(x)$ ve $y' = \pi(x')$ diyelim. Dilimleri $\varphi(w) = \max \big( 0, \frac \rho2 - |w - x| \big)$ ile test edelim. Bu fonksiyonun Lipschitz sabiti $1$'dir ve değerleri $[0, 1]$ içindedir. $T_y$'de yalnızca $x$ noktası katkı verir, bu yüzden $T_y(\varphi) = z \frac \rho2$ olur. $T_{y'}$'nün $x'$ dışındaki noktalarının $x'$ noktasına uzaklığı en az $\rho$'dur, bu yüzden $\varphi$'nin desteğinin dışındadırlar. Bu yüzden $T_{y'}(\varphi) = z \big( \frac \rho2 - |x - x'| \big)$ olur. Şimdi @eq:fefl-slices-lipschitz şunu verir:
$$ |x - x'| \le |z| \, |x - x'| = |T_y(\varphi) - T_{y'}(\varphi)| \le 2 c \lambda \, |\pi(x) - \pi(x')| . $$ {#eq:fefl-graph}
$X(\lambda, \rho, z)$ kümesini, çapı $\frac \rho2$'den küçük olan sayılabilir çoklukta parçaya bölelim. Her parça üzerinde $\pi$ birebirdir ve tersi $\mathbb{R}^m$'nin bir alt kümesi üzerinde Lipschitz'dir. @thm:lipf-kirszbraun gereğince bu ters, $\mathbb{R}^m$ üzerinde bir $g_i$ Lipschitz dönüşümüne genişler.
:::

İspat, $X(\lambda, \rho, z)$ kümelerinin ölçülebilir olup olmadığını sormaz. $g_i(\mathbb{R}^m)$ görüntüleri kompakt kümelerin sayılabilir birleşimleridir ve aşağıda yalnızca bu görüntüler kullanılır.

## Grafiklerin üzerindeki akım

::: proof {of=thm:fefl-rectifiable-slices}
*Adım 1: küme.* Bir $I$ çoklu indisi için $W_I = \bigcup_i g_i(\mathbb{R}^m)$, $I$ içindeki koordinatlara izdüşüm için @lem:fefl-graphs ile verilen küme olsun. $A$, $W_I$ ile kesişmeyen bir Borel kümesi olsun. O zaman hemen her $y$ için $T_y(A) = 0$ olur ve @eq:fefl-slice-measure $T_I(A) = 0$ verir. $W$ bütün $W_I$'lerin birleşimi olsun. $W$'nin dışında bütün $T_I = \langle dx^I, \vec{T} \rangle \, \lVert T \rVert$ ölçüleri $0$'dır. Hemen her yerde $\vec{T} \ne 0$ olduğundan $\lVert T \rVert(\mathbb{R}^n \setminus W) = 0$ olur.

$W$ kümesi, $\mathcal{H}^m$ ölçüsü sonlu olan kümelerin sayılabilir bir birleşimidir. @thm:curr-absolute gereğince $\lVert T \rVert$, $\mathcal{H}^m = 0$ olan kümeler üzerinde $0$'dır. Bu yüzden Radon ve Nikodym teoremi (@thm:radn-radon-nikodym), $\lVert T \rVert = \theta \, \mathcal{H}^m \llcorner W$ olan bir $\theta \ge 0$ Borel fonksiyonu verir. $E$, $W$'nin $0 < \theta < \infty$ olan parçası olsun. Bu küme $m$-doğrultulabilirdir ve $\lVert T \rVert = \theta \, \mathcal{H}^m \llcorner E$ olur. $E_k = \{ x \in E : \theta(x) > \frac1k \}$ kümelerinin ölçüsü sonludur ve birleşimleri $E$'dir.

*Adım 2: yön.* $k$'yi sabit tutalım. İddiamız şudur: $\mathcal{H}^m$'ye göre hemen her $x \in E_k$ noktasında $\vec{T}(x)$, $V = T_xE_k$ yaklaşık teğet düzleminin bir yönlendirmesidir. Böyle hemen her $x$ noktasında $V$ düzlemi vardır (@thm:rcfb-tangent) ve üç olgu daha geçerlidir:

- $x$, $\mathcal{H}^m \llcorner E_k$ ölçüsü için $\theta \, \vec{T}$'nin bir Lebesgue noktasıdır (@cor:hcov-lebesgue-points);
- $\lVert T \rVert \llcorner (\mathbb{R}^n \setminus E_k)$ ölçüsünün $x$ noktasındaki $m$ boyutlu yoğunluğu $0$'dır; bu, @thm:hcov-density-comparison içindeki 1. maddeden çıkar, çünkü $E_k$'nin bu ölçüsü $0$'dır;
- $\lVert \partial T \rVert$'nin $x$ noktasındaki $m$ boyutlu üst yoğunluğu sonludur. Aynı teorem gereğince bu yoğunluğun en az $t$ olduğu kümenin ölçüsü en çok $\frac1t \mathbf{M}(\partial T)$'dir.

$v \perp V$, dual kovektörü $v^\flat$ olan bir birim vektör, $\alpha$ da sabit bir $(m-1)$-kovektör olsun. $\int_V \zeta \, d\mathcal{H}^m = 1$ olacak şekilde bir $\zeta \in C_c^\infty(B(0, 1))$ alalım. $r > 0$ için $w = \frac{z - x}{r}$ ve $f_r(z) = r \, \zeta(w) \, \langle v, w \rangle$ olsun. O zaman $df_r = \zeta(w) \, v^\flat + \langle v, w \rangle \, d\zeta(w)$ olur. Üçüncü olgu gereğince
$$ r^{-m} \, |T(df_r \wedge \alpha)| = r^{-m} \, |\partial T(f_r \alpha)| \le c \, r \cdot r^{-m} \, \lVert \partial T \rVert( B(x, r) ) \to 0 \qquad (r \to 0) . $$
İlk iki olgu ve @eq:rcfb-tangent gereğince sol tarafın limiti, $\theta(x)$ ile şu ifadenin mutlak değerinin çarpımıdır:
$$ \int_V \big\langle \big( \zeta \, v^\flat + \langle v, w \rangle \, d\zeta \big) \wedge \alpha , \, \vec{T}(x) \big\rangle \, d\mathcal{H}^m(w) = \langle v^\flat \wedge \alpha, \, \vec{T}(x) \rangle , $$ {#eq:fefl-direction}
çünkü $V$ üzerinde $\langle v, w \rangle = 0$ olur. Bu yüzden bu sayı bütün $v \perp V$ ve bütün $\alpha$ için $0$'dır. $e_1, \dots, e_m \in V$ olan bir $e_1, \dots, e_n$ ortonormal tabanı alalım. O zaman $K$, $m$'den büyük bir indis içeriyorsa $\vec{T}(x)$'in $e_K$'deki katsayısı $0$'dır. Bu yüzden $\vec{T}(x)$, $e_1 \wedge \dots \wedge e_m$'nin bir katıdır ve $\lVert \vec{T}(x) \rVert = 1$ olması çarpanı $\pm 1$ yapar.

@cor:rcfb-locality gereğince bu düzlemler farklı $k$'ler için uyuşur. Bu yüzden $\tau = \vec{T}$, $E$'nin bir yönlendirmesidir.

*Adım 3: katlılık.* $k$ ve $I$'yı, $\pi$ izdüşümüyle birlikte, sabit tutalım. @prop:fefl-slices-whole ispatındaki gibi, $E_k$ üzerindeki koalan formülü her $A \subset E_k$ Borel kümesi ve her $C \subset \mathbb{R}^m$ Borel kümesi için şunu verir:
$$ \int_C T_y(A) \, dy = T_I(A \cap \pi^{-1}(C)) = \int_C \, \sum_{x \in A, \, \pi(x) = y} \operatorname{sgn} \langle dx^I, \tau(x) \rangle \, \theta(x) \, dy . $$
Bunu sayılabilir çokluktaki $A = E_k \cap Q$ kümeleri için kullanalım; burada $Q$, merkezleri ve yarıçapları rasyonel olan yuvarların sonlu bir birleşimidir. Hemen her $y$ için $T_y \llcorner E_k$ ve $\sum \pm \theta(x) [\![x]\!]$ ölçüleri bütün bu kümeler üzerinde uyuşur, bu yüzden eşittirler. Bu yüzden $\langle dx^I, \tau(x) \rangle \ne 0$ olan her $x \in E_k \cap \pi^{-1}(y)$ için $\theta(x)$ bir tam sayıdır.

$Z \subset E_k$, $\theta$'nın tam sayı olmadığı küme olsun. Koalan formülü gereğince $\int_Z |\langle dx^I, \tau \rangle| \, d\mathcal{H}^m$, $Z$'nin $y$ üzerindeki noktalarının sayısının $y$'ye göre integralidir. $\langle dx^I, \tau \rangle = 0$ olan noktalar, aynı formül gereğince, yalnızca $y$'lerin bir sıfır kümesi üzerinde ortaya çıkar. Bu yüzden integral $0$'dır. Bu her $I$ için geçerlidir ve $\sum_I \langle dx^I, \tau \rangle^2 = |\tau|^2 = 1$ olur. Bu yüzden $\mathcal{H}^m(Z) = 0$ olur. Dolayısıyla $\theta$, $E$ üzerinde hemen her yerde $\{1, 2, 3, \dots\}$ içinde değerler alır ve $T$; $E$, $\theta$ ve $\tau$ ile verilen doğrultulabilir akımdır.
:::

Adım 2 tam sayıları kullanmadı. Bu adım, doğrultulabilir bir küme üzerinde yaşayan bir normal akımın her zaman bu kümeye teğet olduğunu gösterir. Tam sayılara iki yerde ihtiyaç duyuldu: bir dilimin noktaları gereğinden çok olamaz ve @eq:fefl-graph içinde bir katlılık $0$'a yakın olamaz.

::: check chk:fefl-rectifiable-slices
1. $T$, $[\![(0, y), (1, y)]\!]$ akımlarının $0 \le y \le 1$ üzerindeki ortalaması olsun. İspatın hangi adımı başarısız olur?
2. $S$ birim çemberi için $T = \frac12 [\![S]\!]$ olsun. Üç adımın sonuçlarından hangileri hâlâ doğrudur?
3. @lem:fefl-graphs ispatında, iki noktayı karşılaştırmadan önce $z$ katlılığını neden sabit tutarız?
:::
