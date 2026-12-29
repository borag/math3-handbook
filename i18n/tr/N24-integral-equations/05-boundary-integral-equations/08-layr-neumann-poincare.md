---
title: Çift tabaka operatörünün spektrumu
source: content/N24-integral-equations/05-boundary-integral-equations/08-layr-neumann-poincare.md
source_hash: "5cfaeb01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$ ve $K'$ operatörleri, $\Gamma$'nın **Neumann-Poincaré operatörü**nün (Neumann-Poincaré operator) iki biçimidir. Özdeğerleri bize $K - \lambda$ operatörünün hangi $\lambda$ için tersinir olduğunu ve $\varphi \mapsto 2K\varphi - 2f$ yinelemesinin, eğer yakınsıyorsa, ne kadar hızlı yakınsadığını söyler. Çoğu eğri için $k(x, y) \ne k(y, x)$'tir, dolayısıyla $K$, $L^2(\Gamma)$'da öz-eşlenik değildir. İkinci bir iç çarpım bunu onarır.

::: theorem thm:layr-symmetrization (Plemelj simetrileştirmesi) {lean="none: the library has no layer potentials and no operator that is symmetric only for a second scalar product"}
1. $C(\Gamma)$ üzerinde $S_0 K' = K S_0$'dır.
2. $\psi \in C(\Gamma)$ ve $\int_\Gamma \psi \, ds = 0$ olsun. O zaman
$$ \int_\Gamma \psi \; \overline{S_0\psi} \, ds = \int_{\mathbb{R}^2} |\nabla S_0\psi|^2 \, dx , $$ {#eq:layr-energy}
ve $\psi \ne 0$ ise bu sayı pozitiftir.
3. $X_0' = \{ \psi \in C(\Gamma) : \int_\Gamma \psi \, ds = 0 \}$ uzayı üzerinde $\langle \varphi, \psi \rangle = \int_\Gamma \varphi \; \overline{S_0\psi} \, ds$ formülü bir iç çarpımdır. $K'$ operatörü $X_0'$'ı kendi içine gönderir ve $\varphi, \psi \in X_0'$ için $\langle K'\varphi, \psi \rangle = \langle \varphi, K'\psi \rangle$'dir.
:::

::: proof
*Madde 1.* $\psi \in C(\Gamma)$ ve $v = S_0\psi$ olsun. $v$ fonksiyonu $\Omega$'da harmoniktir ve $\partial_n^{\mathrm{in}} v = K'\psi + \frac12 \psi$'dir. @thm:layr-representation gereğince
$$ v(x) = S_0 \big( K'\psi + \tfrac12 \psi \big)(x) - D(v|_\Gamma)(x) , \qquad x \in \Omega . $$
$x$, $\Gamma$'nın bir noktasına yakınsasın. @thm:layr-single-jump ve @thm:layr-double-jump gereğince $\Gamma$ üzerinde
$$ S_0\psi = S_0K'\psi + \tfrac12 S_0\psi - \big( K S_0\psi - \tfrac12 S_0\psi \big) , $$
elde ederiz ve bu, $S_0K'\psi = KS_0\psi$'dir.

*Madde 2.* @eq:layr-energy-single içindeki iki özdeşliği toplayın. $K'\psi$'li terimler birbirini götürür ve $\Gamma$'nın alanı 0 olduğundan toplam $\int_{\mathbb{R}^2} |\nabla v|^2 \, dx = \int_\Gamma \bar v \, \psi \, ds$'dir. Bu 0 ise $\Gamma$ üzerinde olmayan noktalarda $\nabla v = 0$'dır. Demek ki $v$'nin iki normal türevi de 0'dır ve farkları $\psi$ 0'dır.

*Madde 3.* $\Phi(x - y)$ çekirdeği gerçek ve simetriktir, dolayısıyla $\langle \varphi, \psi \rangle = \overline{\langle \psi, \varphi \rangle}$'dir ve madde 2, $\psi \ne 0$ için $\langle \psi, \psi \rangle > 0$ olduğunu söyler. $\int_\Gamma \psi \, ds = 0$ ise @eq:layr-adjoint-charge gereğince $\int_\Gamma K'\psi \, ds = 0$'dır. $K$'nin çekirdeği gerçektir, dolayısıyla @eq:layr-pairing ve madde 1 gereğince
$$ \langle K'\varphi, \psi \rangle = \int_\Gamma \varphi \; K \overline{S_0\psi} \, ds = \int_\Gamma \varphi \; \overline{K S_0\psi} \, ds = \int_\Gamma \varphi \; \overline{S_0 K'\psi} \, ds = \langle \varphi, K'\psi \rangle .$$
:::

Bu yönteme **Plemelj simetrileştirmesi** (Plemelj's symmetrization) denir. İç çarpım, bir yük yoğunluğunun alanının enerjisini ölçer. $X_0'$ uzayı bu iç çarpım için tam değildir, dolayısıyla kompakt öz-eşlenik operatörler için spektral teoremi hemen kullanamayız. Ona gereksinimimiz de yok. Kompakt operatörlerin $C(\Gamma)$'daki spektral teorisi özdeğerleri, iç çarpım ise onların yerini verir.

::: theorem thm:layr-spectrum ($K$'nin spektrumu) {lean="none: the library has no layer potentials"}
$C(\Gamma)$ üzerindeki $K$ ve $K'$ operatörlerinin $\lambda \ne 0$ özdeğerleri aynıdır ve özuzaylarının sonlu boyutları da aynıdır.

1. $K$'nin ve $K'$'nin bütün özdeğerleri gerçektir ve $[-\frac12, \frac12)$ aralığındadır.
2. $-\frac12$ özdeğeri basittir: $K + \frac12$'nin sıfır uzayının boyutu 1'dir ve $(K + \frac12)^2$'nin sıfır uzayı aynıdır. Aynısı $K'$ için de doğrudur.
3. $\lambda \ne 0$ başka bir özdeğerse $(K - \lambda)^2$ ile $K - \lambda$'nın sıfır uzayı aynıdır. Aynısı $K'$ için de doğrudur.
:::

::: proof
İlk ifade, $\frac{1}{\lambda} k$ çekirdeği için @thm:fdet-alternative içindeki madde 1'dir.

*Madde 1.* $\psi \ne 0$ ve $\lambda \ne -\frac12$ ile $K'\psi = \lambda\psi$ olsun. $\Gamma$ üzerinde integral alır ve @eq:layr-adjoint-charge eşitliğini kullanırız. Bu $(\lambda + \frac12) \int_\Gamma \psi \, ds = 0$ verir, dolayısıyla toplam yük 0'dır. $v = S_0\psi$ ve $E = \int_\Gamma \bar v \, \psi \, ds$ olsun. @eq:layr-energy-single gereğince
$$ \int_\Omega |\nabla v|^2 \, dx = \big( \lambda + \tfrac12 \big) E , \qquad \int_{\Omega'} |\nabla v|^2 \, dx = \big( \tfrac12 - \lambda \big) E , $$ {#eq:layr-two-energies}
ve @eq:layr-energy gereğince $E > 0$'dır. Demek ki $\lambda + \frac12$ ve $\frac12 - \lambda$ gerçektir ve negatif değildir. @thm:layr-dirichlet teoreminin ispatındaki 3. adım gereğince $\frac12$ bir özdeğer değildir. Demek ki $-\frac12 < \lambda < \frac12$'dir. Bu, iddiayı $K'$ için ve $K$'nin her $\lambda \ne 0$ özdeğeri için ispatlar; 0 ise aralığın içindedir.

*$K'$ için madde 2.* @thm:layr-neumann gereğince $K' + \frac12$'nin sıfır uzayının boyutu 1'dir. $(K' + \frac12)^2 \psi = 0$ ve $\eta = (K' + \frac12)\psi$ olsun. O zaman bir $a$ sayısı için $\eta = a\psi_0$'dır. @eq:layr-adjoint-charge gereğince $\int_\Gamma \eta \, ds = 0$'dır. Demek ki $a = 0$ ve $\eta = 0$'dır.

*$K'$ için madde 3.* $(K' - \lambda)^2 \psi = 0$ olsun. İntegral alır ve $(-\frac12 - \lambda)^2 \int_\Gamma \psi \, ds = 0$ elde ederiz, dolayısıyla $\psi \in X_0'$'dır. O zaman $\eta = (K' - \lambda)\psi$ de $X_0'$'ın içindedir. $\lambda$ gerçek olduğundan @thm:layr-symmetrization içindeki madde 3, $\langle \eta, \eta \rangle = \langle (K' - \lambda)^2 \psi, \psi \rangle = 0$ verir. Demek ki $\eta = 0$'dır.

*$K'$'den $K$'ye.* $L = \frac2\lambda K - \frac{1}{\lambda^2} K^2$ ile $(K - \lambda)^2 = \lambda^2 (I - L)$'dir. $L$ operatörünün çekirdeği süreklidir. Devrik çekirdek $\frac2\lambda K' - \frac{1}{\lambda^2} K'^2$'ye aittir. Demek ki @thm:fdet-alternative gereğince $(K - \lambda)^2$ ile $(K' - \lambda)^2$'nin sıfır uzaylarının boyutu aynıdır; $K - \lambda$ ile $K' - \lambda$'nınkiler de öyledir. $K'$ için iki boyut eşittir, dolayısıyla $K$ için iki boyut da eşittir. $K - \lambda$'nın sıfır uzayı $(K - \lambda)^2$'ninkinin içindedir, dolayısıyla ikisi aynı uzaydır.
:::

İspat, $\lambda$ sayısını da açıklar. @eq:layr-two-energies gereğince $\lambda + \frac12$, $v$'nin enerjisinin $\Gamma$'nın içinde kalan payıdır. Enerji iki tarafta eşitse $\lambda = 0$'dır. Bir çemberde bu her zaman böyledir (@exr:layr-circle-spectrum).

## Elips

::: proposition prop:layr-ellipse (Bir elips için özdeğerler) {lean="none: the library has no layer potentials"}
$\Gamma$, $a \ge b > 0$ olmak üzere $\gamma(t) = (a \cos t, b \sin t)$ elipsi olsun ve $q = \frac{a - b}{a + b}$ olsun. $t$'nin fonksiyonları olarak
$$ K 1 = - \tfrac12 , \qquad K \cos nt = - \tfrac12 q^n \cos nt , \qquad K \sin nt = \tfrac12 q^n \sin nt , \qquad n \ge 1 . $$ {#eq:layr-ellipse-spectrum}
Başka $\lambda \ne 0$ özdeğeri yoktur.
:::

::: proof
$c = \frac{a + b}{2}$ ile $a = (1 + q) c$ ve $b = (1 - q) c$ koyun. O zaman $ab = (1 - q^2) c^2$, $a^2 + b^2 = 2(1 + q^2) c^2$ ve $a^2 - b^2 = 4q c^2$'dir. Demek ki @eq:layr-ellipse-kernel çekirdeği $p(t + \tau)$'dur; burada
$$ p(\theta) = - \frac{1}{4\pi} \cdot \frac{1 - q^2}{1 - 2q \cos\theta + q^2} = - \frac{1}{4\pi} \Big( 1 + 2 \sum_{n \ge 1} q^n \cos n\theta \Big) . $$ {#eq:layr-ellipse-fourier}
İkinci biçim, $z = q e^{i\theta}$ için $1 + 2\sum_{n \ge 1} z^n = \frac{1 + z}{1 - z}$ geometrik serisinin gerçek kısmıdır ve $0 \le q < 1$ olduğundan düzgün yakınsar. Onu $\int_0^{2\pi} p(t + \tau) \, \varphi(\tau) \, d\tau$'ya koyarız. $\varphi = \cos n\tau$ için yalnızca $n$'si aynı olan terim 0'dan farklıdır ve
$$ \int_0^{2\pi} \cos n(t + \tau) \, \cos n\tau \, d\tau = \pi \cos nt , \qquad \int_0^{2\pi} \cos n(t + \tau) \, \sin n\tau \, d\tau = - \pi \sin nt . $$
Bu, @eq:layr-ellipse-spectrum eşitliklerini verir.

$\lambda \ne 0$ listede yokken $K\varphi = \lambda\varphi$ olsun. $p(t + \tau)$ çekirdeği $t$ ve $\tau$'ya göre simetriktir. Demek ki özdeğeri $\mu$ olan $e = \cos nt$ ya da $\sin nt$ için $\lambda \int \varphi e \, dt = \int (K\varphi) e \, dt = \int \varphi (Ke) \, dt = \mu \int \varphi e \, dt$'dir. Buradan $\varphi$'nin bütün Fourier katsayıları 0'dır ve $\varphi = 0$'dır.
:::

::: example ex:layr-ellipse-eigenvalues (Yarı eksenleri 2 ve 1 olan elips)
Burada $q = \frac13$'tür ve özdeğerler $-\frac12$, $\pm\frac16$, $\pm\frac{1}{18}$, $\pm\frac{1}{54}$ diye sürer. Negatif özdeğerler için $K'$'nin bir özfonksiyonunun alanının içerideki enerjisi dışarıdakinden azdır, pozitif olanlar için fazladır. Bir çember için $q = 0$'dır ve yalnızca $-\frac12$ ile 0 kalır. $b \to 0$ iken bütün özdeğerler $\pm\frac12$'ye yakınsar ve limit artık bir kapalı eğri değildir (@fig:layr-spectrum).
:::

::: figure fig:layr-spectrum {fig=n24-layr-spectrum width=0.8}
$a = 1$ olan elipsler için, $b$'nin fonksiyonları olarak, $n = 1, \dots, 8$ için $\pm\frac12 q^n$ özdeğerleri ve $-\frac12$ özdeğeri. $b = 1$'de ötekilerin hepsi 0'dır. Noktalar $b = \frac12$'dedir; orada özdeğerler $\pm\frac16$, $\pm\frac1{18}$ ve $\pm\frac1{54}$'tür.
:::

Başka eğriler için özdeğerleri program hesaplar. Simetrileştirmeyi matris biçiminde kullanır. $c(\Gamma) < 1$ ise $S_0$ operatörü pozitiftir (@exr:layr-positive). Demek ki büyük $N$ için onun $M$ matrisi pozitif tanımlıdır ve üçgensel bir $L$ matrisiyle $M = LL^{\mathsf T}$'dir. $L^{-1}(MK')L^{-\mathsf T}$ matrisinin özdeğerleri, $K'$ matrisininkilerdir. Bu matris, kuralın hatası farkıyla simetriktir ve program onun simetrik kısmını alır. Kapasite üzerindeki koşulun bir bedeli yoktur, çünkü eğri küçültüldüğünde $K$ değişmez.

```go file=examples/N24/layers/spectrum.go region=spectrum
// Spectrum returns the eigenvalues of the discretized Neumann-Poincare
// operator, in rising order. The capacity of the curve must be less than 1.
// Then for many nodes the matrix m of S_0 is positive definite, m = l l^T. The
// matrix l^{-1} (S_0 K') l^{-T} has the eigenvalues of K'. It is symmetric up
// to the error of the rule, and jacobi takes its symmetric part.
func (q Nodes) Spectrum() []float64 {
    m := q.LogMatrix()
    n := len(m)
    b := make([][]float64, n)
    for i := range b {
        b[i] = make([]float64, n)
        for j := range b[i] {
            for k := range n {
                b[i][j] += m[i][k] * q.Speed[k] * q.Kernel(j, k) * q.W[j] / q.Speed[j]
            }
        }
    }
    l := cholesky(m)
    forward(l, b)
    b = transpose(b)
    forward(l, b)
    return jacobi(b)
}
```

$r = 1 + .3 \cos 5\theta$ olan yıldız için program $-\frac12$'yi, çift katlı $\pm .2863$ ve çift katlı $\pm .2433$ özdeğerlerini, sonra çift katlı $\pm .0749$, basit $\pm .0693$ ve çift katlı $\pm .0644$ özdeğerlerini bulur. Sayılar, elipste olduğu gibi, $\pm\lambda$ çiftleri hâlinde gelir.

## Neumann serisi

$\Omega$ dışbükeyse, $x, y \in \Gamma$ için $x - y$ vektörü $y$'deki teğet doğrunun iç tarafına yönelir, dolayısıyla $k(x, y) \le 0$'dır. $-2k(x, y)$ çekirdeği negatif değildir ve $y$ üzerinden integrali 1'dir. Demek ki $-2K\varphi$, $\varphi$'nin değerlerinin bir ortalamasıdır. Carl Neumann bunu gördü ve Dirichlet problemini ortalamaların ortalamalarıyla çözdü. $\varphi = 2K\varphi - 2f$ denklemi $\varphi = -2 \sum_j (2K)^j f$ serisini akla getirir. Ama $2K$'nin, özfonksiyonları sabitler olan $-1$ özdeğeri vardır ve $f = 1$ için terimler $-2, +2, -2, \dots$'dir. Bu yüzden önce $f$'den bir sabit çıkarırız. Doğru sabit şudur:
$$ m(f) = \int_\Gamma f \psi_0 \, ds , $$ {#eq:layr-mean}
bu, dışarıdaki sınırlı çözümün sonsuzdaki değeridir (@thm:layr-exterior).

::: theorem thm:layr-neumann-series (Neumann serisi) {lean="none: the library has no layer potentials"}
$q_\Gamma$, $K$'nin $\lambda \ne -\frac12$ özdeğerleri üzerinden $2|\lambda|$'nın en büyük değeri olsun; böyle bir $\lambda$ yoksa 0 olsun. O zaman $q_\Gamma < 1$'dir. $f \in C(\Gamma)$ için $(K - \frac12)\varphi = f$'nin çözümü şudur:
$$ \varphi = - m(f) - 2 \sum_{j = 0}^\infty (2K)^j \big( f - m(f) \big) . $$ {#eq:layr-neumann-series}
$q_\Gamma < \rho < 1$ olan her $\rho$ için öyle bir $A$ sayısı vardır ki, bütün $f$ ve $J$ için, $j = J$'ye kadar olan toplamın $\Gamma$ üzerindeki hatası en çok $A \rho^J \lVert f \rVert$'dir.
:::

::: proof
@thm:layr-spectrum içindeki madde 1 gereğince bütün $\lambda \ne -\frac12$ özdeğerleri $2|\lambda| < 1$'i sağlar. @thm:fred-spectrum gereğince, verilen bir $\varepsilon > 0$ için bunlardan yalnızca sonlu sayıda özdeğer $2|\lambda| \ge \varepsilon$'u sağlar. Demek ki en büyük bir $q_\Gamma$ değeri vardır ve 1'den küçüktür.

$X_0 = \{ h \in C(\Gamma) : m(h) = 0 \}$ olsun. Bu, $C(\Gamma)$'nın kapalı bir alt uzayıdır. @eq:layr-pairing gereğince
$$ m(Kh) = \int_\Gamma (Kh) \, \psi_0 \, ds = \int_\Gamma h \, K'\psi_0 \, ds = - \tfrac12 \, m(h) , $$
dolayısıyla $K$, $X_0$'ı kendi içine gönderir. $T$, $2K$'nin $X_0$'a kısıtlaması olsun. $T$, $X_0$ Banach uzayı üzerinde kompakt bir operatördür. @thm:fred-spectrum gereğince spektrumundaki her $z \ne 0$, $T$'nin bir özdeğeridir, dolayısıyla $\frac z2$, $X_0$'da bir özfonksiyonu olan bir $K$ özdeğeridir. Bu özdeğer $-\frac12$ değildir, çünkü $-\frac12$'nin özfonksiyonları sabitlerdir ve $m(1) = 1$'dir. Demek ki $T$'nin spektral yarıçapı en çok $q_\Gamma$'dır. Gelfand formülü (@thm:sptr-gelfand) gereğince bir $A_1$ sayısıyla, bütün $j$'ler için $\lVert T^j \rVert \le A_1 \rho^j$'dir.

Şimdi $h = f - m(f)$ olsun. O zaman $h \in X_0$'dır ve $\varphi_0 = -2 \sum_{j \ge 0} T^j h$ serisi $X_0$'da yakınsar. $\varphi_0 - T\varphi_0 = -2h$'yi sağlar, dolayısıyla $(K - \frac12)\varphi_0 = h$'dir. Ayrıca $(K - \frac12)(-m(f)) = m(f)$'dir. Demek ki $\varphi = \varphi_0 - m(f)$, $(K - \frac12)\varphi = f$'yi çözer. Serinin $j = J$'den sonraki kalanı en çok $2 A_1 \sum_{j > J} \rho^j \lVert h \rVert$'dir ve $\lVert h \rVert \le (1 + \int_\Gamma \psi_0 \, ds) \lVert f \rVert = 2 \lVert f \rVert$'dir.
:::

::: example ex:layr-neumann-series (Elips üzerinde Neumann serisi)
Yarı eksenleri 2 ve 1 olan elips üzerinde $f = e^{x_1} \cos x_2$ olsun. Denge yoğunluğu için $\psi_0 \, ds = \frac{dt}{2\pi}$'dir, dolayısıyla $m(f)$, $f(\gamma(t))$'nin bir periyot üzerindeki ortalamasıdır ve $m(f) = 1.902910$'dur. Tabloda, $j = J$'ye kadar olan toplamın düğümlerdeki en büyük hatası vardır.

| $J$ | 0 | 1 | 2 | 3 | 4 | 5 | 10 | 20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| hata | 1.80 | .512 | .162 | .0532 | .0176 | .00587 | $2.4 \cdot 10^{-5}$ | $4.1 \cdot 10^{-10}$ |

Her adım hatayı yaklaşık 3'e böler. Bu, $q_\Gamma = 2 \cdot \frac16 = \frac13$ ile uyuşur. $m(f)$'yi çıkarmazsak, $\varphi_0 = 0$'dan başlayan $\varphi_{j+1} = 2K\varphi_j - 2f$ yinelemesinin hataları $j = 1, \dots, 6$ için 3.70, 2.42, 2.07, 1.96, 1.92, 1.91'dir. Bunlar 0'a değil, $m(f)$'ye yakınsar, çünkü yineleme $\varphi + m(f)$ ile $\varphi - m(f)$ arasında gidip gelir.
:::

$m(f)$ sabiti @sec:layr-neumann kısmında ortaya çıkmıştı. Toplam yükü 0 olan bir $\psi$ yoğunluğu için $m(S_0\psi) = \int_\Gamma (S_0\psi) \, \psi_0 \, ds = \int_\Gamma \psi \, (S_0\psi_0) \, ds = V \int_\Gamma \psi \, ds = 0$'dır. Demek ki iç Neumann probleminin bütün çözümlerinden $S_0\psi$, $m = 0$ olanıdır. Program orada $e^{x_1} \cos x_2 - 1.90291$'i bu yüzden buldu.

::: check chk:layr-neumann-poincare
1. Bir elipsin yarı eksenleri 3 ve 1'dir. $K$'nin mutlak değerce en büyük üç özdeğeri hangileridir? Neumann serisindeki hata her adımda hangi çarpanla çarpılır?
2. $\Gamma$ bir çember olsun. @eq:layr-neumann-series serisinin kaç terimi 0'dan farklıdır? @ex:layr-disc-poisson ile karşılaştırın.
3. @thm:layr-spectrum içindeki madde 1'in ispatı, $\psi$'nin toplam yükünün 0 olmasını nerede kullanır?
:::
