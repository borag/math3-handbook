---
title: "Kompakt bir frekans kümesinde bölme"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/04-taub-division.md
source_hash: "9c587162"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dönüşümleri kompakt destekli çekirdekler

Wiener teoremi bir $k * h$ ortalamasından yola çıkar ve başka $g * h$ ortalamalarını gerektirir; burada $h$ sınırlı ve ölçülebilir bir fonksiyon, $k, g \in L^1(\mathbb{R})$'dir. $u \in L^1(\mathbb{R})$ ile $g = k * u$ ise $g * h = u * (k * h)$'dir ve yeterince bilgimiz vardır. Demek ki soru şudur: $L^1(\mathbb{R})$'deki hangi $g$ fonksiyonları $k * u$ biçimindedir? Dönüşümler için denklem $\hat g = \hat k \hat u$'dur, dolayısıyla $\hat k$'ye bölmemiz ve $L^1(\mathbb{R})$'deki fonksiyonların dönüşümleri arasında kalmamız gerekir. Bu kısım, $\hat g$ kompakt bir aralığın dışında 0 iken bölmeyi yapar. Önce dönüşümleri üçgenler ve yamuklar olan fonksiyonlara ihtiyacımız vardır.

::: definition def:taub-fejer-kernel (Doğru üzerinde Fejér çekirdeği) {lean="none: Mathlib has no Fejér kernel"}
$\lambda > 0$ için şöyle tanımlayalım:
$$ F_\lambda(x) = \lambda \Big( \frac{\sin \pi \lambda x}{\pi \lambda x} \Big)^2 \quad (x \ne 0) , \qquad F_\lambda(0) = \lambda . $$
:::

Bu, çember üzerindeki [[fejer-kernel|Fejér çekirdeğinin]] $\mathbb{R}$ üzerindeki karşılığıdır. Şunları sağlar:
$$ F_\lambda \ge 0 , \qquad \int_{\mathbb{R}} F_\lambda \, dx = 1 , \qquad \hat F_\lambda(\xi) = \max \Big( 0, 1 - \frac{|\xi|}{\lambda} \Big) . $$ {#eq:taub-triangle}
İspat için $\Delta(x) = \max(0, 1 - |x|)$ olsun. Bu, $[-\frac12, \frac12]$'nin gösterge fonksiyonunun kendisiyle evrişimidir. Demek ki @ex:ftr-four ve @thm:ftr-convolution gereğince dönüşümü $\big( \frac{\sin \pi \xi}{\pi \xi} \big)^2 = F_1(\xi)$'dir. Hem $\Delta$ hem $F_1$ integrallenebilir, çift ve süreklidir ve ters çevirme (@thm:ftr-inversion) $\hat F_1 = \Delta$ verir. O zaman $F_\lambda(x) = \lambda F_1(\lambda x)$'in dönüşümü @prop:ftr-rules gereğince $\Delta(\xi/\lambda)$'dır. $F_\lambda$'nın integrali $\hat F_\lambda(0) = 1$'dir.

$g \in L^1(\mathbb{R})$ olsun. $F_\lambda * g$'nin dönüşümü $\hat F_\lambda \hat g$'dir ve $[-\lambda, \lambda]$ dışında 0'dır. Büyük $\lambda$ için bu fonksiyon $g$'ye yakındır:
$$ \lVert F_\lambda * g - g \rVert_1 \to 0 \qquad (\lambda \to \infty) . $$ {#eq:taub-fejer-approximation}
Gerçekten de $F_\lambda$'nın integrali 1'dir, dolayısıyla @thm:fub-tonelli gereğince norm en çok şudur:
$$ \int F_\lambda(y) \, \lVert g(\cdot - y) - g \rVert_1 \, dy = \int F_1(y) \, \Big\lVert g \Big( \cdot - \frac y\lambda \Big) - g \Big\rVert_1 \, dy . $$
İntegral altındaki norm en çok $2 \lVert g \rVert_1$'dir ve @prop:lsp-translation gereğince her $y$ için 0'a yakınsar. Baskın yakınsaklık (@thm:mct-dominated) ispatı bitirir.

$F_\lambda$'nın dönüşümü yalnızca bir noktada 1'dir. Bir bölme için, bütün bir aralıkta 1 olan bir dönüşüm gerekir. $r > 0$ için şöyle tanımlayalım:
$$ V_r = 2 F_{2r} - F_r , \qquad V_{r, \xi_0}(x) = e^{2\pi i x \xi_0} V_r(x) . $$ {#eq:taub-trapezoid}
Birincisi [[vallee-poussin-kernel|de la Vallée Poussin çekirdeğinin]] karşılığıdır. @eq:taub-triangle eşitliğinden, $|\xi| \le r$ için $\hat V_r(\xi) = 1$, $|\xi| \ge 2r$ için $\hat V_r(\xi) = 0$ olduğunu ve $\hat V_r$'nin arada doğrusal olduğunu görürüz (@fig:taub-trapezoid). $V_{r, \xi_0}$'ın dönüşümü $\hat V_r(\xi - \xi_0)$'dır, yani $\xi_0$ çevresinde aynı yamuktur. Ayrıca her $r$ için $\lVert V_{r, \xi_0} \rVert_1 = \lVert V_r \rVert_1 \le 3$ ve $V_r(x) = r V_1(rx)$'tir.

::: figure fig:taub-trapezoid {fig=n23-taub-trapezoid width=0.8}
$\hat F_r$ üçgeni (noktalı), $2 \hat F_{2r}$ üçgeni (kesikli) ve farkları $\hat V_r$ (düz çizgi). Yamuk, $[-r, r]$ üzerinde 1, $[-2r, 2r]$ dışında 0'dır.
:::

## Dönüşüm bir noktanın yakınında neredeyse sabittir

$\hat k$ fonksiyonu süreklidir, dolayısıyla $\xi_0$ çevresindeki kısa bir aralıkta $\hat k(\xi_0)$ sabitine yakındır. Buna daha güçlü bir anlamda, yalnızca dönüşümlerin değerleri için değil, $L^1$ normunda ihtiyacımız vardır.

::: lemma lem:taub-local (Dar bir yamuk) {lean="none: Mathlib has no kernels with trapezoids as Fourier transforms"}
$k \in L^1(\mathbb{R})$ ve $\xi_0 \in \mathbb{R}$ olsun. O zaman şu geçerlidir:
$$ \lVert k * V_{r, \xi_0} - \hat k(\xi_0) V_{r, \xi_0} \rVert_1 \to 0 \qquad (r \to 0+) . $$
:::

::: proof
$x \in \mathbb{R}$ için şu geçerlidir:
$$ (k * V_{r, \xi_0})(x) - \hat k(\xi_0) V_{r, \xi_0}(x) = \int k(y) \, e^{2\pi i (x - y) \xi_0} \big( V_r(x - y) - V_r(x) \big) \, dy . $$
$\omega(a) = \int |V_1(x - a) - V_1(x)| \, dx$ olsun. $V_r(x) = r V_1(rx)$ olduğundan $|V_r(x - y) - V_r(x)|$'in $x$ üzerinden integrali $\omega(ry)$'dir. @thm:fub-tonelli gereğince lemmadaki norm en çok $\int |k(y)| \, \omega(ry) \, dy$'dir. Burada $\omega \le 6$'dır ve @prop:lsp-translation gereğince her $y$ için $r \to 0+$ iken $\omega(ry) \to 0$ olur. Demek ki $6 |k|$ sınırıyla baskın yakınsaklık 0 limitini verir.
:::

İspat, $r \to 0$ iken $V_r$'nin geniş ve yassı olmasını kullanır. Geniş bir fonksiyon ötelendiğinde az değişir ve $k * V_r$, ötelenmiş kopyaların bir ortalamasıdır.

## Bölme

::: lemma lem:taub-division (Wiener bölme lemması) {lean="none: Mathlib has no division theorem for Fourier transforms of integrable functions"}
$A \ge 0$ olsun ve $g \in L^1(\mathbb{R})$, $|\xi| > A$ için $\hat g(\xi) = 0$ koşulunu sağlasın.

1. $k \in L^1(\mathbb{R})$ ve bütün $\xi \in [-A, A]$ için $\hat k(\xi) \ne 0$ olsun. O zaman $g = k * u$ olan bir $u \in L^1(\mathbb{R})$ vardır.
2. $\mathcal{K} \subseteq L^1(\mathbb{R})$ kümesi, her $\xi \in [-A, A]$ için $\hat k(\xi) \ne 0$ olan bir $k \in \mathcal{K}$ içersin. O zaman $g = k_1 * u_1 + \dots + k_J * u_J$ olan sonlu sayıda $k_1, \dots, k_J \in \mathcal{K}$ ve $u_1, \dots, u_J \in L^1(\mathbb{R})$ fonksiyonu vardır.
:::

::: proof
Madde 1, $u = u_1 + \dots + u_J$ ile, $\mathcal{K} = \{k\}$ kümesi için madde 2'dir. Madde 2'yi ispatlarız. Önce bir geometrik seriyle bir noktanın yakınında böleriz. Ardından $[-A, A]$'yı sonlu sayıda kısa aralıkla örter ve $g$'yi parçalara ayırırız.

*Adım 1. $\hat k(\xi_0) \ne 0$ olsun. Bir $r > 0$ vardır, öyle ki $[\xi_0 - r, \xi_0 + r]$ dışında $\hat G = 0$ olan her $G \in L^1(\mathbb{R})$, $u \in L^1(\mathbb{R})$ ile $G = k * u$ biçimindedir.* $V = V_{r, \xi_0}$ ve
$$ w = V - \frac{1}{\hat k(\xi_0)} \, k * V . $$
olsun. @lem:taub-local gereğince $q = \lVert w \rVert_1 < 1$ olacak biçimde $r$ seçebiliriz. $w^{*n}$, $w$'nin $n$ kopyasının evrişimi olsun ve şunu tanımlayalım:
$$ E = G + w * G + w^{*2} * G + w^{*3} * G + \cdots . $$
$w^{*n}$'li terimin normu en çok $q^n \lVert G \rVert_1$'dir (@prop:lsp-young-convolution). Demek ki seri $L^1(\mathbb{R})$'de yakınsar (@thm:lsp-riesz-fischer) ve $E = G + w * E$'dir. Dönüşümler için bu, $|\hat w| \le q < 1$ ile $(1 - \hat w) \hat E = \hat G$ demektir.

$|\xi - \xi_0| \le r$ için $\hat V(\xi) = 1$'dir, dolayısıyla $1 - \hat w(\xi) = \hat k(\xi) / \hat k(\xi_0)$ ve $\hat k(\xi) \hat E(\xi) = \hat k(\xi_0) \hat G(\xi)$'dir. $|\xi - \xi_0| > r$ için $\hat G(\xi) = 0$'dır, dolayısıyla $\hat E(\xi) = 0$'dır ve aynı eşitlik geçerlidir. $u = E / \hat k(\xi_0)$ olsun. O zaman $k * u$ ile $G$'nin dönüşümü aynıdır, dolayısıyla @cor:ftr-injective gereğince $k * u = G$'dir.

*Adım 2.* $A = 0$ ise $\hat g$ süreklidir ve belki bir nokta dışında 0'dır. Demek ki $\hat g = 0$ ve $g = 0$'dır; $J = 1$, $u_1 = 0$ alırız. $A > 0$ olsun. Her $c \in [-A, A]$ için $\hat k_c(c) \ne 0$ olan bir $k_c \in \mathcal{K}$ seçin ve $r_c$, $k_c$ ve $\xi_0 = c$ için 1. adımdaki $r$ sayısı olsun. Merkezleri $c$, yarı uzunlukları $\frac12 r_c$ olan açık aralıklar kompakt $[-A, A]$ kümesini örter. Demek ki bunların sonlu tanesi onu örter; merkezleri $c_1, \dots, c_J$ olsun. $\eta = \frac AN$, her $j$ için en çok $\frac12 r_{c_j}$ olacak biçimde bir $N \ge 1$ tam sayısı seçin.

$m = -N, \dots, N$ için $G_m = \big( e^{2\pi i x m \eta} F_\eta \big) * g$ olsun. Dönüşümü şudur:
$$ \hat G_m(\xi) = \max \Big( 0, 1 - \frac{|\xi - m \eta|}{\eta} \Big) \, \hat g(\xi) . $$ {#eq:taub-pieces}
$|\xi| \le A$ için $\xi$ noktası, komşu $m\eta$ ve $(m + 1)\eta$ noktaları arasındadır. Oradaki iki üçgenin toplamı 1'dir ve bütün öbürleri 0'dır (@fig:taub-division). Demek ki $\sum_m \hat G_m = \hat g$ ve @cor:ftr-injective gereğince $\sum_m G_m = g$'dir.

Her $m \eta$ noktası seçilen aralıklardan birindedir, dolayısıyla bir $j = j(m)$ için $|m \eta - c_j| < \frac12 r_{c_j}$'dir. O zaman $\hat G_m$, $[c_j - r_{c_j}, c_j + r_{c_j}]$ dışında 0'dır, çünkü $\eta \le \frac12 r_{c_j}$'dir. 1. adım gereğince $v_m \in L^1(\mathbb{R})$ ile $G_m = k_{c_j} * v_m$'dir. $m$ üzerinden toplar ve aynı $j$'li terimleri bir araya getiririz. Bu, $k_j = k_{c_j}$ ve $u_j = \sum_{j(m) = j} v_m$ ile iddiayı verir.
:::

::: figure fig:taub-division {fig=n23-taub-division width=0.85}
$\hat k(\xi) = \frac{2}{1 + 4\pi^2 \xi^2}$ (kalın) ve $A = \frac12$ ile $[-A, A]$ dışında 0 olan bir $\hat g$ dönüşümü (ince) için bölme. Alttaki üçgenlerin merkezleri $\eta = \frac A4$ ile $m\eta$'dır ve toplamları $[-A, A]$ üzerinde 1'dir. $\hat g$'nin bir üçgenle her çarpımı $\hat k$'ye ayrı ayrı bölünür.
:::

Bu lemma **Wiener bölme lemması**dır (Wiener's division lemma). N7'deki [[wiener-lemma|Wiener lemmasıyla]] ilişkilidir ve geometrik seri aynı fikirdir. Wiener lemması çember hakkındadır. $f$'nin mutlak yakınsak bir Fourier serisi varsa ve sıfırı yoksa $1/f$'nin de böyle bir serisi olduğunu, dolayısıyla her yerde birden bölünebileceğini söyler. Doğru üzerinde bu olanaksızdır. $\hat k$ dönüşümü @thm:ftr-riemann-lebesgue gereğince sonsuzda 0'a yakınsar, dolayısıyla $1/\hat k$ sınırlı değildir. $L^1(\mathbb{R})$ uzayının evrişim için birimi yoktur ve 1 sabiti bir dönüşüm değildir. Bu yüzden lemma, $\hat g$'nin kompakt bir aralığın dışında 0 olmasını ister.

::: example ex:taub-exponential ($e^{-|x|}$'in dönüşümüne bölme)
$k(x) = e^{-|x|}$ olsun. $\hat k(\xi) = \frac{2}{1 + 4 \pi^2 \xi^2}$ dönüşümünün sıfırı yoktur (@ex:ftr-four). $\hat k$'ye bölmek $\frac12 (1 + 4 \pi^2 \xi^2)$ ile çarpmaktır ve bu bir diferansiyel operatördür. $g$'nin iki sürekli türevi varsa ve $g, g', g''$ integrallenebilirse şu $u$ ile $g = k * u$'dur:
$$ u = \tfrac12 (g - g'') . $$
Demek ki burada $\hat g$'nin kompakt destekli olması gerekmez. Ama bir koşul gereklidir. $g(x) = e^{-2|x|}$ için $\hat g(\xi) = \frac{1}{1 + \pi^2 \xi^2}$'dir ve
$$ \frac{\hat g(\xi)}{\hat k(\xi)} = \frac{1 + 4 \pi^2 \xi^2}{2 (1 + \pi^2 \xi^2)} = 2 - \frac{3}{2 (1 + \pi^2 \xi^2)} \to 2 \qquad (|\xi| \to \infty) . $$
@thm:ftr-riemann-lebesgue gereğince hiçbir $u \in L^1(\mathbb{R})$'nin dönüşümü bu değildir. Düzleştirmeden sonra bölme yapılabilir: $u_\lambda = 2 F_\lambda - \frac32 F_\lambda * g$ ile $F_\lambda * g = k * u_\lambda$'dır. $\lambda \to \infty$ iken $L^1(\mathbb{R})$'de $F_\lambda * g \to g$ olur, $u_\lambda$ ise $L^1(\mathbb{R})$'de yakınsamaz.
:::

::: check chk:taub-division
1. $\hat V_r \big( \frac{3r}{2} \big)$ nedir?
2. $k$, $[0, 1]$'in gösterge fonksiyonu olsun. @lem:taub-division içindeki madde 1'i hangi $A$'lar için kullanabiliriz?
3. İspatın 1. adımı, $[\xi_0 - r, \xi_0 + r]$ dışında $\hat G = 0$ olmasını nerede kullanır?
:::
