---
title: Örnekler
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/06-spub-examples.md
source_hash: "df11adcf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün uzayda Laplasyen

::: proposition prop:spub-laplacian (Laplasyen)
$H^2(\mathbb{R}^n)$ üzerinde $A = -\Delta$ olsun. $[0, \infty)$ üzerindeki her $f$ Borel fonksiyonu için
$$ E_A(\Omega) = \mathcal{F}^{-1} M_{\chi_\Omega(4\pi^2 |\xi|^2)} \mathcal{F} , \qquad f(A) = \mathcal{F}^{-1} M_{f(4\pi^2 |\xi|^2)} \mathcal{F} , $$ {#eq:spub-laplacian-calculus}
olur, $u$'nun spektral ölçüsü $\mu_u(\Omega) = \int_{\{ 4\pi^2 |\xi|^2 \in \Omega \}} |\hat u(\xi)|^2 \, d\xi$'dir ve $[0, \infty)$ spektrumu saf mutlak süreklidir: $\mathcal{H}_{ac} = L^2(\mathbb{R}^n)$.
:::

::: proof
@prop:sadj-laplacian önermesinin ispatı gereğince $g(\xi) = 4\pi^2 |\xi|^2$ ile $A = \mathcal{F}^{-1} M_g \mathcal{F}$'dir ve @eq:spub-laplacian-calculus, @ex:spub-multiplication-pvm ile @eq:spub-unitary-invariance eşitliğinden çıkar. $\mu_u$'nun formülü Plancherel teoremidir. $N \subseteq [0, \infty)$, Lebesgue ölçüsü sıfır olan bir küme olsun. Kutupsal koordinatlarda (@thm:cvar-polar) $\{ \xi : 4\pi^2 |\xi|^2 \in N \}$'nin ölçüsü, bir sabit ile $\int_0^\infty \chi_N(4\pi^2 r^2) r^{n-1} \, dr$'nin çarpımıdır ve $(0, \infty)$'un birebir örten pürüzsüz bir dönüşümü olan $s = 4\pi^2 r^2$ değişken değişimi bunu sıfır ölçülü $N$ kümesi üzerinde bir integrale çevirir. Demek ki $E_A(N) = 0$'dır ve her $\mu_u$ mutlak süreklidir.
:::

$f(\lambda) = e^{-t\lambda}$, $e^{-it\lambda}$ ve $(\lambda + 1)^{-1}$ ile @eq:spub-laplacian-calculus, @thm:fpde-heat teoremindeki $e^{t\Delta}$ ısı yarı grubunu, @thm:fpde-schrodinger teoremindeki $e^{it\Delta}$ Schrödinger grubunu ve $(1 - \Delta)^{-1}$ rezolventini verir; çarpanları sırasıyla $e^{-4\pi^2 t |\xi|^2}$, $e^{-4\pi^2 i t |\xi|^2}$ ve $(1 + 4\pi^2 |\xi|^2)^{-1}$'dir.

::: example ex:spub-gaussian (Bir Gauss fonksiyonunun spektral ölçüsü)
$n = 1$ ve $u(x) = e^{-\pi x^2}$ olsun, dolayısıyla @thm:ftr-gaussian gereğince $\hat u(\xi) = e^{-\pi \xi^2}$ olur. $0 \le a < b$ için $\{ \xi : a < 4\pi^2 \xi^2 < b \}$ kümesi, $0$'a göre simetrik iki aralıktan oluşur ve $\xi > 0$ üzerinde $\lambda = 4\pi^2 \xi^2$, $d\xi = d\lambda / (4\pi \sqrt \lambda)$ değişken değişimi şunu verir:
$$ \mu_u((a, b)) = 2 \int_{\sqrt a / 2\pi}^{\sqrt b / 2\pi} e^{-2\pi \xi^2} \, d\xi = \int_a^b \frac{e^{-\lambda / 2\pi}}{2\pi \sqrt \lambda} \, d\lambda . $$ {#eq:spub-gaussian-density}
Demek ki $\mu_u$'nun $(0, \infty)$ üzerindeki yoğunluğu $e^{-\lambda/2\pi} / (2\pi \sqrt\lambda)$'dır (@fig:spub-gaussian). $\lambda = 2\pi s$ ile toplam kütlesi $(2\pi)^{-1/2} \int_0^\infty s^{-1/2} e^{-s} \, ds = (2\pi)^{-1/2} \sqrt\pi = 1/\sqrt 2$'dir; bu, $\lVert u \rVert^2 = \int e^{-2\pi x^2} \, dx$'tir. Momentleri $\int \lambda^k \, d\mu_u = (2\pi)^{k - 1/2} \, \Gamma(k + \frac12)$'dir; hepsi sonludur, dolayısıyla her $k$ için $u \in D(A^k)$ olur. Yoğunluk $0$'da $\lambda^{-1/2}$ gibi patlar: bir boyutta düşük enerjiler çok ağırlık taşır.
:::

::: figure fig:spub-gaussian {fig=n12-spub-gaussian width=0.95}
$-\frac{d^2}{dx^2}$ için $u = e^{-\pi x^2}$'nin spektral ölçüsü. (a) $e^{-\lambda/2\pi}/(2\pi\sqrt\lambda)$ yoğunluğu ve aynı ölçünün, $u$'nun $[-20, 20)$ üzerinde $512$ noktalı ayrık Fourier dönüşümünden hesaplanan histogramı. (b) $1/\sqrt 2$'ye yükselen $\mu_u([0, \lambda])$ dağılım fonksiyonu.
:::

## Yarı doğru

$L^2(0, \infty)$ üzerinde $-\frac{d^2}{dx^2}$ operatörü $0$'da bir sınır koşulu gerektirir. $(J u)(x) = 2^{-1/2} \operatorname{sgn}(x) \, u(|x|)$ tek genişlemesi, $L^2(0, \infty)$'dan $L^2(\mathbb{R})$ içindeki tek fonksiyonlar üzerine üniter bir dönüşümdür. $4\pi^2 \xi^2$ çarpanı çift fonksiyondur, dolayısıyla $H^2(\mathbb{R})$ üzerindeki $-\frac{d^2}{dx^2}$ tek fonksiyonları tek fonksiyonlara götürür ve tek fonksiyonlardaki kısmı öz-eşleniktir. $D(A_D^{+}) = J^{-1} (H^2(\mathbb{R}) \cap \{ \text{tek} \})$ üzerinde $A_D^{+} = J^{-1} (-\frac{d^2}{dx^2}) J$ olsun; bu, $u(0) = 0$ Dirichlet koşuluyla $-u''$ operatörüdür, çünkü $H^2(\mathbb{R})$ içindeki tek olan bir fonksiyon süreklidir ve $0$'da sıfırdır. Tek olan $v = J u$ için $\hat v(\xi) = -2^{1/2} i \int_0^\infty u(x) \sin(2\pi x \xi) \, dx$'tir, dolayısıyla $k = 2\pi \xi$ ile dönüşüm, sinüs dönüşümüdür:
$$ (S u)(k) = \sqrt{\frac{2}{\pi}} \int_0^\infty u(x) \sin(k x) \, dx , \qquad k > 0 . $$ {#eq:spub-sine-transform}
$v$ için Plancherel teoremi $S$'yi $L^2(0, \infty)$ üzerinde üniter yapar ve @eq:spub-unitary-invariance, $A_D^{+} = S^{-1} M_{k^2} S$ ve $f(A_D^{+}) = S^{-1} M_{f(k^2)} S$ verir. Demek ki $\sigma(A_D^{+}) = [0, \infty)$ saf mutlak süreklidir ve $\sin(k x)$ fonksiyonları özfonksiyonların rolünü oynar (@fig:spub-halfline): $u(0) = 0$ ile $-u'' = k^2 u$ denklemini çözerler ama $L^2(0, \infty)$ içinde değildirler.

::: figure fig:spub-halfline {fig=n12-spub-halfline width=0.95}
Dirichlet koşuluyla yarı doğru. (a) $k = \frac12, 1, 2$ için $\sin(kx)$ fonksiyonları: her biri $0$'da sıfırdır ve $-u'' = k^2 u$ denklemini çözer, ama hiçbiri karesi integrallenebilir değildir. (b) $u(x) = x e^{-x^2/2}$ ve sinüs dönüşümü $(S u)(k) = k e^{-k^2/2}$; aynı fonksiyondur.
:::

Her $u \in L^2(0, \infty)$ bu fonksiyonların bir süperpozisyonudur, $u(x) = \sqrt{2/\pi} \int_0^\infty (S u)(k) \sin(k x) \, dk$; $e^{-tA_D^{+}} u$ ise $e^{-t k^2}$ çarpanlarıyla aynı süperpozisyondur. Örneğin $u(x) = x e^{-x^2/2}$ için $S u = u$'dur: $\int_0^\infty e^{-x^2/2} \cos(k x) \, dx = \sqrt{\pi/2} \, e^{-k^2/2}$'nin $k$'ye göre türevini alın. $u'(0) = 0$ Neumann koşulu, çift fonksiyonlardan ve kosinüs dönüşümünden gelir (@exr:spub-neumann).

## Salınıcı

::: proposition prop:spub-oscillator (Salınıcı)
$\mathcal{S}(\mathbb{R})$ üzerinde $H = -\frac{d^2}{dx^2} + 4\pi^2 x^2$ olsun ve $e_n$'ler @thm:plch-hermite-basis teoremindeki normalleştirilmiş Hermite fonksiyonları olsun. O zaman $H$ esasen öz-eşleniktir ve $\bar H$ kapanışının, $\lambda_n = 2\pi(2n + 1)$ özdeğerleriyle $e_n$ özvektörleri vardır. $\sigma(\bar H) = \{ 2\pi(2n + 1) : n \ge 0 \}$ spektrumu saf noktadır ve $D(f(\bar H)) = \{ u : \sum |f(\lambda_n)|^2 |\langle e_n, u \rangle|^2 < \infty \}$ üzerinde $f(\bar H) u = \sum_{n \ge 0} f(\lambda_n) \langle e_n, u \rangle e_n$ olur.
:::

::: proof
$H$, iki kısmi integrasyonla, $\mathcal{S}(\mathbb{R})$ üzerinde simetriktir ve @prop:uncp-oscillator gereğince $H e_n = \lambda_n e_n$'dir. $U u = (\langle e_n, u \rangle)_{n \ge 0}$ olsun; bu, @thm:plch-hermite-basis gereğince $L^2(\mathbb{R})$'den $\ell^2$ üzerine üniter bir dönüşümdür. $M$, $\ell^2$ içindeki maksimal tanım kümesi üzerinde $\lambda_n$ ile çarpan operatör olmak üzere $T = U^{-1} M U$ olsun. $T$ öz-eşleniktir. $u \in \mathcal{S}(\mathbb{R})$ için $\langle e_n, H u \rangle = \langle H e_n, u \rangle = \lambda_n \langle e_n, u \rangle$'dir, dolayısıyla $U u \in D(M)$ ve $U H u = M U u$ olur. Buradan $\bar H \subset T$ çıkar. Tersine, $u \in D(T)$ ve $u_N = \sum_{n < N} \langle e_n, u \rangle e_n \in \mathcal{S}(\mathbb{R})$ olsun. O zaman $u_N \to u$ ve $H u_N = \sum_{n < N} \lambda_n \langle e_n, u \rangle e_n \to T u$ olur, dolayısıyla $u \in D(\bar H)$ ve $\bar H u = T u$'dur. Demek ki $\bar H = T$ öz-eşleniktir. @ex:spub-diagonal ve @eq:spub-unitary-invariance gereğince $E_{\bar H}(\Omega) u = \sum_{\lambda_n \in \Omega} \langle e_n, u \rangle e_n$'dir; bu, $f(\bar H)$'nin formülünü verir. Bu ölçünün desteği kapalı $\{ \lambda_n \}$ kümesidir ve @prop:spub-spectrum-support gereğince her $\lambda_n$ bir özdeğerdir.
:::

$u$'nun spektral ölçüsü $\sum_n |\langle e_n, u \rangle|^2 \delta_{\lambda_n}$'dir. $u = e^{-\pi x^2} = 2^{-1/4} e_0$ Gauss fonksiyonu için bu, yalnız bir atomdan, $2^{-1/2} \delta_{2\pi}$'den oluşur; oysa $-\frac{d^2}{dx^2}$ için aynı $u$'nun, @eq:spub-gaussian-density içindeki yayılmış ölçüsü vardır. @fig:spub-oscillator düzeyleri gösteriyor. @ex:sadj-oscillator örneğindeki $-\frac{d^2}{dx^2} + x^2$ operatörü, $x \mapsto x / \sqrt{2\pi}$ ölçek değişikliğinden sonra $(2\pi)^{-1}$ ile $\bar H$'nin çarpımıdır ve özdeğerleri $2n + 1$'dir.

::: figure fig:spub-oscillator {fig=n12-spub-oscillator width=0.8}
$-\frac{d^2}{dx^2} + 4\pi^2 x^2$ salınıcısı. $4\pi^2 x^2$ potansiyeli, $n = 0, \dots, 4$ için $2\pi(2n + 1)$ düzeyleri ve her düzeyin üzerinde, genliği dört katına büyütülmüş $e_n$ Hermite fonksiyonu. Düzeyler, $4\pi$ arayla, eşit aralıklıdır.
:::

::: check chk:spub-examples
1. Yarı doğru üzerindeki Dirichlet operatörü için $e^{-tA_D^{+}}$'yı, $\sin a \sin b = \frac12 (\cos(a - b) - \cos(a + b))$ ve $\int_0^\infty e^{-tk^2} \cos(k y) \, dk = \frac12 \sqrt{\pi / t} \, e^{-y^2/4t}$ eşitliklerini kullanarak bir integral operatörü olarak yazın.
2. Salınıcı için $e^{-t \bar H} u$'yu ve $\lVert e^{-t \bar H} \rVert$'yi, ayrıca $t \to \infty$ iken $e^{2\pi t} e^{-t \bar H} u$'nun limitini bulun.
:::
