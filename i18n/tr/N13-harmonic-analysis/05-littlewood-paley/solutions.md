---
title: "Çözümler"
source: content/N13-harmonic-analysis/05-littlewood-paley/solutions.md
source_hash: "99f8909b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:hlp-opening
1. $r(2) = r(4) = r(8) = 1$ ve $r(3) = r(5) = r(6) = 2$'dir. Demek ki $\lVert f \rVert_4^4 = 3 + 3 \cdot 4 = 15$'tir.
2. $1 + 3 = 2 + 2$'dir, dolayısıyla $r(4) = 3$'tür. Toplam artık çifti belirlemez.
3. $x = 0$'da $N$ terimin hepsi $1$'dir ve her yerde $|f_N| \le N$'dir. $\lVert f_N \rVert_\infty / \lVert f_N \rVert_2 = \sqrt N$ olduğundan bir sınır yoktur.
:::

::: answer chk:hlp-khinchin
1. $|3r_1 + 4r_2|$, $7$ ve $1$ değerlerini, her birini $\frac12$ ölçüsüyle alır. İntegral $4$'tür ve $\frac{5}{\sqrt2} = 3.536$, $A_1 = \frac{1}{\sqrt2}$ için olması gerektiği gibi, daha küçüktür.
2. @eq:hlp-fourth-moment gereğince koşul $\sigma^4 = \sum a_j^4$, yani $\sum_{i \ne j} a_i^2 a_j^2 = 0$'dır. Demek ki en çok bir $a_j$, $0$'dan farklıdır.
3. Hayır. $a_1 = \dots = a_N = 1$ için supremum $N$'dir ve $\sigma = \sqrt N$'dir.
:::

::: answer chk:hlp-decomposition
1. $|\xi| = 2^j$ için yalnızca $\Delta_j$'de, $\hat\psi(1) = 1$ çarpanıyla. $|\xi| = 3$ için $\Delta_1$ ve $\Delta_2$'de. Çarpanlar $\hat\psi(\frac32) = \hat\Phi(\frac32) = \frac12$ ve $\hat\psi(\frac34) = 1 - \hat\Phi(\frac32) = \frac12$'dir.
2. Sembollerin çarpımı her $\xi$'de $0$'dır, çünkü $2^{i-1} < |\xi| < 2^{i+1}$ ve $2^{j-1} < |\xi| < 2^{j+1}$ açık kümeleri ayrıktır.
3. $|2^{-j} y|^{ib} = 2^{-ijb} |y|^{ib}$ olduğundan $\Delta_j f(x) = 2^{-ijb} \Delta_0 f(2^j x)$'tir. $x = 0$ için modül, $c(b) = \int |y|^{ib} \psi(y) \, dy$'ninkidir. $y = e^s$ ile bu, bir ölçek farkıyla, $s$'nin integrallenebilir $2 \psi(e^s) e^s$ fonksiyonunun Fourier dönüşümüdür ve bu fonksiyon $0$ değildir. Demek ki bir $b$ için $c(b) \ne 0$'dır. Bu $b$ için $|f| \le 1$'dir, ama $j \to -\infty$ olan terimler gereğince her $x$ için $Sf(x) = \infty$'dur. Demek ki 1. madde $p = \infty$ için geçersizdir.
:::

::: answer chk:hlp-sharp
1. $S_I = \frac12 (1 + i M_a H M_{-a})$'dır. Sembol $\frac12 \big( 1 + i \cdot (-i) \operatorname{sgn}(\xi - a) \big)$'dır ve bu $\xi > a$ için $1$, $\xi < a$ için $0$'dır.
2. Aralıklar pozitif ölçülü bir kümeyi boş bırakırsa, frekansları orada olan bir fonksiyon için sol taraf $0$'dır. $\mathbb{R}$'nin hemen hemen tümünü örterlerse $C_2 = 1$ ile iki taraf eşittir.
3. $D_j$'den $\Delta_j f + \Delta_{j+1} f$'ye geçiş. Bir oktav birçok $[j, j+1)$ aralığı içerir, dolayısıyla $f$'nin aynı parçası listede birçok kez yer alırdı.
:::

::: answer chk:hlp-vector-maximal
1. Her $i$ için $|f_i| \le \sup_j |f_j|$'dir, dolayısıyla $Mf_i \le M(\sup_j |f_j|)$'dir. $i$ üzerinden supremum alın.
2. @eq:hmx-weighted-strong, $1$'den büyük bir üs gerektirir. $r = 1$ için yalnızca zayıf sınır vardır.
3. $\sum_j \int (M 1_{E_j})^p \, dx \le C \, \big| \bigcup_j E_j \big|$.
:::

::: answer chk:hlp-g-function
1. $v = 4\pi s t$ ile bu, $\frac{4\pi^2 s^2}{16 \pi^2 s^2} \int_0^\infty v e^{-v} \, dv = \frac14$'tür.
2. $f_\lambda$'nın genişlemesi $u(\lambda x, \lambda t)$'dir. $t \mapsto \frac t\lambda$ değişken değiştirmesi $g(f_\lambda)(x) = g(f)(\lambda x)$ verir.
3. Burada $u(x, t) = \frac2\pi \arctan \frac xt$ ve $\partial_t u = - \frac2\pi \frac{x}{x^2 + t^2}$'dir. Demek ki $x \ne 0$ için $g(\operatorname{sgn})(x)^2 = \frac{4}{\pi^2} \int_0^\infty \frac{x^2 \, t}{(x^2 + t^2)^2} \, dt = \frac{2}{\pi^2}$'dir. Demek ki $x \ne 0$ için $g(\operatorname{sgn}) = \frac{\sqrt2}{\pi}$ ve $g(\operatorname{sgn})(0) = 0$'dır.
:::

::: answer chk:hlp-norms
1. $2\pi R \le C_1 R$. Demek ki $R^{|\beta|}$ kuvveti doğrudur ve $C_1 \ge 2\pi$'dir.
2. @eq:hlp-sign gereğince parçaların supremumu, uzunluğu yaklaşık $2^{-j}$ olan bir aralık üzerinde sabittir. Demek ki $\lVert \Delta_j f \rVert_2$'nin büyüklüğü $2^{-j/2}$'dir ve @eq:hlp-sobolev-pieces içindeki toplam ancak ve ancak $s < \frac12$ ise yakınsar.
3. $s = \gamma$ için yalnızca her $2^{2j\gamma} \lVert \Delta_j f \rVert_2^2$ teriminin sınırlı olduğunu biliriz ve sonsuz sayıda sınırlı terimin toplamı $\infty$ olabilir.
:::

::: answer chk:hlp-lacunary
1. @eq:hlp-difference içinde: $V_j - S_{2^j}$ yalnızca bir oktavı görür ve her oktav yalnızca bir $j$'ye aittir. $S_{3^j}$ için, $2^l \le 3^j < 2^{l+1}$ olan $V_l$ ile işler: fark yalnızca $2^l \le |k| < 2^{l+1}$'i görür ve hiçbir oktav $3$'ün iki kuvvetini içermez.
2. $\frac{(j+1)^2}{j^2} \to 1$'dir, dolayısıyla hiçbir $q > 1$ bütün bu oranlar için bir alt sınır değildir.
3. Eşlenik fonksiyon ve kare fonksiyonu $L^1(\mathbb{T})$ üzerinde sınırlı değildir. @eq:hlp-lacunary sınırı $p = 1$ için yanlıştır, çünkü $S_N$'nin $L^1(\mathbb{T})$ üzerindeki normu Dirichlet çekirdeğinin normudur ve bu $\infty$'a gider.
:::

::: answer chk:hlp-computing
1. Bir sabit için yalnızca ortalama $0$'dan farklıdır. $(-1)^i$ için yalnızca $c_{n/2}$, $0$'dan farklıdır ve $\frac n2 = 2^{m-1}$'dir. Demek ki yalnızca son parça, $j = m - 1$, $0$'dan farklıdır.
2. $(2^{-6})^{3/2} = 2^{-9}$, yaklaşık $0.002$.
3. Hayır. $|f(x) - f(y)| \le C |x - y|^{3/2}$ olan bir fonksiyonun türevi $0$'dır ve fonksiyon sabittir. $\frac32$ üssü burada $f'$'nün $C^{0,1/2}$'de olduğunu söyler.
:::

## Alıştırmalar

::: solution exr:hlp-three-frequencies
$1$ ve $8$ frekansları $2$'nin kuvvetleridir ve $3$, $\frac12$ çarpanlarıyla iki oktavda yer alır (@chk:hlp-decomposition). Demek ki
$$ \Delta_0 f = \cos 2\pi x , \quad \Delta_1 f = \Delta_2 f = \tfrac12 \cos 6\pi x , \quad \Delta_3 f = \cos 16\pi x , $$
ve $j \ge 4$ için $\Delta_j f = 0$'dır. Karelerin toplamı $\cos^2 2\pi x + \frac12 \cos^2 6\pi x + \cos^2 16\pi x$'tir.
:::

::: solution exr:hlp-low-symbol
$j = 3$ ve $i \to -\infty$ ile @eq:hlp-telescope gereğince bu, $\Delta_{<3}$'ün sembolü olan $\hat\Phi(\frac\xi4)$'tür. $0 < |\xi| \le 4$ için $1$, $|\xi| \ge 8$ için $0$'dır.
:::

::: solution exr:hlp-khinchin-two
$i \ne j$ için $\int_0^1 r_i r_j \, dt = 0$ ve $r_j^2 = 1$'dir. $\int_0^1 |\sum a_j r_j|^2 \, dt = \sum_{i,j} a_i \overline{a_j} \int_0^1 r_i r_j \, dt$'de yalnızca $i = j$ olan $|a_j|^2$ terimleri kalır.
:::

::: solution exr:hlp-dilation
$z = 2y$ ile $\Delta_j f_2(x) = \int f(2x - 2y) \, 2^{jn} \psi(2^j y) \, dy = \int f(2x - z) \, 2^{(j-1)n} \psi(2^{j-1} z) \, dz$ elde ederiz. Demek ki $\Delta_j f_2(x) = (\Delta_{j-1} f)(2x)$'tir. $j$'nin kaydırılması karelerin toplamını değiştirmez, dolayısıyla $S f_2(x) = (Sf)(2x)$'tir.
:::

::: solution exr:hlp-fourth-moment
$\int F^4 = \sum a_i a_j a_k a_l \int r_i r_j r_k r_l$'dir. Her indis çift sayıda kez geçerse integral $1$, yoksa $0$'dır. Dört indisin hepsi eşitse terimler $\sum_j a_j^4$ verir. İki farklı çift varsa $i$, öteki üç indisin birine eşittir. Üç durum birlikte $3 \sum_{i \ne k} a_i^2 a_k^2 = 3 \big( \sigma^4 - \sum_j a_j^4 \big)$ verir. Toplam @eq:hlp-fourth-moment eşitliğidir.

$F^2 = |F|^{2/3} |F|^{4/3}$ için $\frac32$ ve $3$ üsleriyle Hölder eşitsizliği şunu verir:
$$ \sigma^2 \le \Big( \int |F| \Big)^{2/3} \Big( \int F^4 \Big)^{1/3} \le \lVert F \rVert_1^{2/3} (3 \sigma^4)^{1/3} . $$
Demek ki $\lVert F \rVert_1^{2/3} \ge 3^{-1/3} \sigma^{2/3}$ ve $\lVert F \rVert_1 \ge \frac{\sigma}{\sqrt3}$'tür.
:::

::: solution exr:hlp-marcinkiewicz-zygmund
Önce sonlu bir $f_1, \dots, f_N$ listesi alın. $T$ doğrusal olduğundan her $t$ için $\sum_j r_j(t) \, Tf_j$ fonksiyonu $T \big( \sum_j r_j(t) f_j \big)$'dir. $a_j = Tf_j(y)$ ile $y$ noktasında @eq:hlp-khinchin eşitsizliğini, Tonelli teoremini, her $t$ için $T$'nin sınırını, yeniden Tonelli teoremini ve $x$ noktasında @eq:hlp-khinchin eşitsizliğini kullanırız:
$$ \begin{aligned} A_p^p \int \Big( \sum_j |Tf_j|^2 \Big)^{p/2} d\nu &\le \int_0^1 \Big\lVert T \Big( \sum_j r_j(t) f_j \Big) \Big\rVert_p^p \, dt \\ &\le M^p \int \! \int_0^1 \Big| \sum_j r_j(t) f_j \Big|^p dt \, d\mu \le M^p B_p^p \int \Big( \sum_j |f_j|^2 \Big)^{p/2} d\mu . \end{aligned} $$
$p$'inci mertebeden kök, sonlu listeler için @eq:hlp-marcinkiewicz-zygmund eşitsizliğidir. Bir dizi için $N \to \infty$ alın ve monoton yakınsaklığı kullanın.
:::

::: solution exr:hlp-dual-square
$h$, ölçüsü sonlu bir kümenin dışında $0$ olan bir basit fonksiyon ve $\tilde\Delta_j = \Delta_{j-1} + \Delta_j + \Delta_{j+1}$ olsun. $\hat\psi(2^{-j}\xi) \ne 0$ olan yerde $\tilde\Delta_j$'nin sembolü $1$'dir. $f, h \in L^2$ olduğundan Plancherel teoremi şunu verir:
$$ \int f \, \overline h \, dx = \sum_j \int \Delta_j f \, \overline{\tilde\Delta_j h} \, dx , \qquad \Big| \int f \, \overline h \, dx \Big| \le \int Sf \, \Big( \sum_j |\tilde\Delta_j h|^2 \Big)^{1/2} dx . $$
$\ell^2$'de Minkowski eşitsizliği gereğince son kök en çok $3 Sh$'dir. Hölder eşitsizliği ve varsayım gereğince sağ taraf en çok $3 \lVert Sf \rVert_{p'} \lVert Sh \rVert_p \le 3K \lVert Sf \rVert_{p'} \lVert h \rVert_p$'dir. Şimdi @lem:hip-converse lemmasını kullanın.
:::

::: solution exr:hlp-gradient
$|\nabla f| \le \sum_l |\partial_l f|$'dir ve $|\beta| = 1$ ile @eq:hlp-bernstein gereğince her $\lVert \partial_l f \rVert_p$ en çok $C R \lVert f \rVert_p$'dir.

Öteki yön için $\hat\theta(\xi) = \hat\psi(\frac\xi2) + \hat\psi(\xi) + \hat\psi(2\xi)$ ve $\hat\theta_l(\xi) = \frac{\xi_l}{2\pi i |\xi|^2} \hat\theta(\xi)$ olsun. $0$'ın yakınında $\hat\theta = 0$ olduğundan bu fonksiyonlar pürüzsüzdür ve kompakt desteklidir. Demek ki $\theta_l$'ler Schwartz fonksiyonlarıdır. $\sum_l 2\pi i \xi_l \, \hat\theta_l(\xi) = \hat\theta(\xi)$, $\hat\psi$'nin desteği üzerinde $1$ olduğundan $j = 0$ için $\Delta_0 f = \sum_l \theta_l * \partial_l \Delta_0 f$ elde ederiz. Bütün $j$ için bir genleşme şunu verir:
$$ \Delta_j f = 2^{-j} \sum_{l=1}^n (\theta_l)_{2^{-j}} * \partial_l \Delta_j f , \qquad \lVert \Delta_j f \rVert_p \le 2^{-j} \sum_{l=1}^n \lVert \theta_l \rVert_1 \lVert \partial_l \Delta_j f \rVert_p . $$
:::

::: solution exr:hlp-sobolev-sup
$\gamma = s - \frac n2 > 0$ olsun. @cor:hlp-embeddings sonucunun 1. maddesinin ispatı $\lVert \Delta_{<0} f \rVert_\infty \le C \lVert f \rVert_2$ ve $j \ge 0$ için $\lVert \Delta_j f \rVert_\infty \le C 2^{-j\gamma} \lVert f \rVert_{H^s}$ verir ve bu sınırlar $s$ için bir üst sınır gerektirmez. Toplamları en çok $C' \lVert f \rVert_{H^s}$'dir ve @prop:hlp-decomposition gereğince $f$ hemen her yerde parçaların toplamıdır.
:::

::: solution exr:hlp-fs-small-p
*Parçalar.* $F \in L^1(\mathbb{R}^n)$ olsun ve $Q_1, Q_2, \dots$, $F$'nin $\alpha$ yüksekliğindeki durma küpleri, $\Omega$ birleşimleri olsun. @eq:hmx-stopping gereğince $F$'nin $Q_k$'ler üzerindeki ortalamaları $(\alpha, 2^n \alpha]$'dadır. Demek ki $|\Omega| \le \frac1\alpha \lVert F \rVert_1$'dir ve @eq:hmx-stopping-outside gereğince $\Omega$ dışında hemen her yerde $F \le \alpha$'dır. $g_j = f_j 1_{\Omega^c}$ ve $b_j = f_j 1_\Omega$ olsun. $Mf_j \le Mg_j + Mb_j$ olduğundan $\ell^r$'de Minkowski eşitsizliği, @eq:hlp-fs-weak eşitsizliğini $(g_j)$ ve $(b_j)$ listeleri için ispatlamanın yettiğini gösterir.

*Dışarısı.* Teoremin $p = r$ durumu gereğince
$$ \int \sum_j (Mg_j)^r \, dx \le C \int_{\Omega^c} F^r \, dx \le C \alpha^{r-1} \lVert F \rVert_1 , $$
ve $r$ kuvveti için Markov eşitsizliği $(g_j)$ için @eq:hlp-fs-weak eşitsizliğini verir.

*İçerisi.* $\bar f_j$, $Q_k$'nin noktalarında $|f_j|$'nin $Q_k$ üzerindeki ortalaması, $\Omega$ dışında $0$ olsun. $3Q_k$, merkezi aynı ve kenarı üç katı olan küp olsun. Şunu ileri sürüyoruz:
$$ Mb_j(x) \le (1 + \sqrt n)^n \, M\bar f_j(x) \qquad \text{şunlar için: } x \notin \bigcup_k 3Q_k . $$
$B_\rho(x)$ yuvarı $Q_k$ ile kesişsin ve $s$, $Q_k$'nin kenarı olsun. $x \notin 3Q_k$ olduğundan $\rho > s$'dir. Demek ki $Q_k$'nin $\sqrt n \, s$ çapı $\sqrt n \, \rho$'dan küçüktür ve $Q_k$, merkezi $x$ ve yarıçapı $(1 + \sqrt n) \rho$ olan $B'$ yuvarının içindedir. $|f_j|$ ve $\bar f_j$ fonksiyonlarının $Q_k$ üzerindeki integralleri aynıdır. Buna göre
$$ \int_{B_\rho(x)} |b_j| \, dy \le \sum_{Q_k \subseteq B'} \int_{Q_k} |f_j| \, dy \le \int_{B'} \bar f_j \, dy \le |B'| \, M\bar f_j(x) , $$
ve $|B_\rho(x)|$'e böleriz.

$Q_k$ üzerinde Minkowski'nin integral eşitsizliği $\bar F = \big( \sum_j \bar f_j^{\,r} \big)^{1/r}$'yi $F$'nin $Q_k$ üzerindeki ortalamasıyla sınırlar ve bu en çok $2^n \alpha$'dır. Demek ki $\int \bar F^r \, dx \le (2^n \alpha)^r |\Omega| \le 2^{nr} \alpha^{r-1} \lVert F \rVert_1$'dir. $g_j$'lerdeki gibi $p = r$ durumu $(M\bar f_j)$ için zayıf sınırı verir ve ileri sürdüğümüz eşitsizlik gereğince bu, $\bigcup 3Q_k$ dışında $(Mb_j)$ için de geçerlidir. Bu birleşimin ölçüsü en çok $3^n |\Omega| \le \frac{3^n}{\alpha} \lVert F \rVert_1$'dir. Bu, @eq:hlp-fs-weak eşitsizliğini ispatlar.

*İnterpolasyon.* $1 < p < r$ olsun, $f_1, \dots, f_N$, $F \in L^p$ olacak biçimde olsun ve $F > 0$ olan yerde $e_j = \frac{f_j}{F}$, başka yerlerde $e_j = 0$ olsun. $\varphi \in L^1 + L^r$ için şunu tanımlarız:
$$ T\varphi = \Big( \sum_{j=1}^N M(\varphi e_j)^r \Big)^{1/r} . $$
Minkowski eşitsizliği gereğince $T$ alt doğrusaldır. $\big( \sum_j |\varphi e_j|^r \big)^{1/r} \le |\varphi|$ olduğundan @eq:hlp-fs-weak, $T$'nin zayıf $(1, 1)$ tipli olduğunu gösterir ve $p = r$ durumu $T$'nin $L^r$ üzerinde sınırlı olduğunu gösterir. Sabitler yalnızca $n$ ve $r$'ye bağlıdır. @thm:hip-marcinkiewicz gereğince $\lVert T\varphi \rVert_p \le C \lVert \varphi \rVert_p$'dir ve $\varphi = F$, @eq:hlp-fefferman-stein eşitsizliğini verir.
:::

::: solution exr:hlp-fs-one
$x \in [\frac{i-1}{N}, \frac iN)$ olsun. Merkezi $x$ ve yarıçapı $\rho = \frac{|i - j| + 1}{N}$ olan aralık, uç noktalar farkıyla, $[\frac{j-1}{N}, \frac jN)$'yi içerir. Demek ki $Mf_j(x) \ge \frac{1/N}{2\rho} = \frac{1}{2(|i - j| + 1)}$'dir. $H_k = 1 + \frac12 + \dots + \frac1k$ olsun. O zaman
$$ \sum_{j=1}^N Mf_j(x) \ge \frac12 \Big( H_{N+1-i} + \sum_{m=2}^{i} \frac1m \Big) \ge \frac12 H_N > \frac12 \log N . $$
İkinci adımda $i - 1$ tane $\frac12, \dots, \frac1i$ sayısının yerine, daha büyük olmayan $i - 1$ tane $\frac{1}{N+2-i}, \dots, \frac1N$ sayısını koyduk.

Demek ki $\lVert \sum_j Mf_j \rVert_p \ge \frac12 \log N$'dir, ama bütün $p$ için $\lVert \sum_j |f_j| \rVert_p = 1$'dir. Hiçbir sabit bütün $N$ için yeterince büyük değildir.
:::

::: solution exr:hlp-sharp-endpoint
$D_0 f$ fonksiyonu $L^2$'dedir ve dönüşümü $\hat f(\xi) 1_{\{1 \le |\xi| < 2\}}$'dir. Bunun $\xi = 1$'de soldan limiti $0$, sağdan limiti $\hat f(1) \ne 0$'dır. Demek ki hiçbir sürekli fonksiyon ona hemen her yerde eşit değildir. $D_0 f$, $L^1$'de olsaydı dönüşümü sürekli olurdu.

Zayıf sınır için: $D_0$, $S_{[1, 2)}$ ile $S_{(-2, -1]}$'in toplamıdır. @eq:hlp-interval gereğince $|D_0 f|$ en çok, $c = \pm1, \pm2$ olan dört $\frac12 |H M_{-c} f|$ teriminin toplamıdır. $|D_0 f| > \alpha$ ise bir $c$ için $|H M_{-c} f| > \frac\alpha2$'dir. Demek ki @thm:hht-kolmogorov gereğince $f \in L^1 \cap L^2$ için $|\{ |D_0 f| > \alpha \}| \le 4 \cdot \frac{18}{\alpha} \lVert f \rVert_1$'dir.
:::

::: solution exr:hlp-weierstrass
Seri düzgün yakınsar, dolayısıyla $W$ sınırlı ve süreklidir ve $\Delta_l$'yi her terime uygulayabiliriz. $2^j$ frekansı yalnızca $\Delta_j$'de görünür ve çarpanı $1$'dir. Demek ki $l \ge 1$ için $\Delta_l W = 2^{-l\gamma} \cos(2\pi 2^l x)$ ve $l \le 0$ için $\Delta_l W = 0$'dır. Buna göre bütün $l$ için $2^{l\gamma} \lVert \Delta_l W \rVert_\infty \le 1$'dir ve @thm:hlp-holder gereğince $W \in C^{0,\gamma}$'dır.

$\gamma < \beta < 1$ ile $W \in C^{0,\beta}$ olsun. Aynı teorem gereğince bütün $l \ge 1$ için $2^{-l\gamma} = \lVert \Delta_l W \rVert_\infty \le C 2^{-l\beta}$ olurdu ve bu, büyük $l$ için yanlıştır. $\beta \ge 1$ için $C^{0,\beta}$'daki sınırlı bir fonksiyon her $\beta' < 1$ için $C^{0,\beta'}$'dadır, dolayısıyla bu durum da olamaz.

@thm:fwrk-nowhere, $ab = 2^{1 - \gamma} > 1$ olduğundan $a = 2^{-\gamma}$ ve $b = 2$ ile uygulanır. $W_0(x) = \sum_{k \ge 0} a^k \cos(b^k \pi x)$ için ifade edilmiştir ve $W(x) = W_0(2x) - \cos 2\pi x$'tir. Demek ki $W$'nin hiçbir noktada sonlu bir türevi yoktur. Bizim sonucumuz tek bir nokta hakkında hiçbir şey söylemez.
:::

::: solution exr:hlp-riesz-products
$k_{j+1} \ge q k_j$ olsun. $Q = q^m$, $\frac{1}{Q - 1} < 1 - \frac1q$'yu sağlayacak biçimde $m$ alın. İndisleri $m$ modülüne göre $m$ sınıfa ayırın. Bir sınıfta her frekans, bir öncekinin en az $Q$ katıdır. Her $A$ sınıfı için $\sum_{j \in A} |a_j| \le 2 \lVert f \rVert_\infty$ olduğunu ispatlıyoruz. O zaman bütün toplam en çok $2m \lVert f \rVert_\infty$'dur.

$J$, $A$'nın sonlu bir parçası olsun. $j \in J$ için $\varepsilon_j = \frac{a_j}{|a_j|}$, $a_j = 0$ ise $\varepsilon_j = 1$ olsun. Şunu tanımlarız:
$$ P = \prod_{j \in J} \big( 1 + \operatorname{Re}(\varepsilon_j e_{k_j}) \big) = \prod_{j \in J} \Big( 1 + \tfrac12 \varepsilon_j e_{k_j} + \tfrac12 \overline{\varepsilon_j} e_{-k_j} \Big) \ge 0 . $$
Çarpım, frekansları $\delta_j \in \{-1, 0, 1\}$ olmak üzere $\sum_j \delta_j k_j$ olan üstel fonksiyonların bir toplamıdır. $k_i$, $\delta_i \ne 0$ olan en büyük frekans olsun. Öteki terimlerin toplamı en çok $k_i \big( \frac1Q + \frac{1}{Q^2} + \cdots \big) = \frac{k_i}{Q - 1} < k_i$'dir. Demek ki çarpımın frekansının işareti $\delta_i$'ninkidir ve modülü $k_i \big( 1 - \frac{1}{Q-1} \big)$ ile $k_i \big( 1 + \frac{1}{Q-1} \big)$ arasındadır. $m$'nin seçimi gereğince bu sınırlar kesin olarak $\frac{k_i}{q}$ ile $q k_i$ arasındadır. İki sonuç çıkarırız.

- $0$ frekansını yalnızca $\delta = 0$ verir. Demek ki $\int_{\mathbb{T}} P \, dx = 1$'dir.
- Bütün $k_1, k_2, \dots$ sayıları arasında yalnızca $k_i$ bu aralıktadır. Çarpımın frekansı $k_i$ ise öteki terimlerin toplamı $0$'dır ve aynı akıl yürütme gereğince hepsi $0$'dır. Demek ki $P$'nin $k_j$'deki katsayısı $j \in J$ için $\frac12 \varepsilon_j$'dir ve $j \notin J$ olan bütün $k_j$'lerde $0$'dır.

Parseval formülü şunu verir:
$$ \frac12 \sum_{j \in J} |a_j| = \frac12 \sum_{j \in J} a_j \overline{\varepsilon_j} = \int_{\mathbb{T}} f P \, dx \le \lVert f \rVert_\infty \int_{\mathbb{T}} P \, dx = \lVert f \rVert_\infty , $$
çünkü $P$ gerçektir. $J$, $A$'ya büyüsün.
:::

::: solution exr:hlp-best-constant
$a_j = 0$ olan terimler ekleyebiliriz, dolayısıyla $N \ge 2$ olsun. $2^N$ tane $\varepsilon$ işaret vektörü üzerinden ortalama için $E$ yazın. $(r_1, \dots, r_N)$ vektörü bunların her birini ölçüsü $2^{-N}$ olan bir küme üzerinde alır, dolayısıyla $E \varphi = \int_0^1 |\sum a_j r_j| \, dt$ ve $E \varphi^2 = \sigma^2$'dir.

*Bir eşitsizlik.* $\sum_i \varepsilon^i$'nin $j$'inci koordinatı $(N - 2) \varepsilon_j$'dir. Üçgen eşitsizliği gereğince
$$ \sum_{i=1}^N \varphi(\varepsilon^i) \ge \Big| \sum_{j=1}^N a_j (N - 2) \varepsilon_j \Big| = (N - 2) \, \varphi(\varepsilon) . $$
$L\varphi(\varepsilon) = \frac12 \sum_i \big( \varphi(\varepsilon) - \varphi(\varepsilon^i) \big)$ olsun. $L\varphi \le \varphi$ olduğunu ispatladık. $\varphi \ge 0$ olduğundan $E(\varphi \, L\varphi) \le E \varphi^2$ de geçerlidir.

*Açılım.* $A \subseteq \{1, \dots, N\}$ için $w_A(\varepsilon) = \prod_{i \in A} \varepsilon_i$ olsun. Bu $2^N$ fonksiyon $E$ için ortonormaldir, dolayısıyla $c_A = E(\varphi w_A)$ ile $\varphi = \sum_A c_A w_A$'dır. $i$ numaralı işaretin değişmesi $i \in A$ ise $w_A$'yı $-w_A$'ya çevirir, değilse onu değiştirmez. Demek ki $L w_A = |A| \, w_A$'dır. $\varphi(-\varepsilon) = \varphi(\varepsilon)$'dur, dolayısıyla $|A|$ tek sayıysa $c_A = 0$'dır. Buna göre $0$ dışındaki en küçük $|A|$, $2$'dir ve
$$ E \varphi^2 \ge E(\varphi \, L\varphi) = \sum_A |A| \, c_A^2 \ge 2 \sum_{A \ne \varnothing} c_A^2 = 2 \big( E\varphi^2 - (E\varphi)^2 \big) . $$
Buna göre $(E\varphi)^2 \ge \frac12 E\varphi^2$'dir ve bu, $\lVert F \rVert_1 \ge \frac{1}{\sqrt2} \sigma$'dır. $a = (1, 1)$ için $|r_1 + r_2|$ fonksiyonunun ortalaması $1$'dir ve $\sigma = \sqrt2$'dir. Demek ki daha büyük bir sabit olanaklı değildir.
:::

::: solution exr:hlp-arbitrary-intervals
*Madde 1.* $\theta$, $\mathbb{R}$ üzerinde, $[0, 1]$ üzerinde $\hat\theta = 1$ olan bir Schwartz fonksiyonu olsun. $T_j f(x) = \int f(x - y) \, \theta(y) \, e^{2\pi i j y} \, dy$ olsun. $\hat\theta(\xi - j)$ sembolü $I_j$ üzerinde $1$'dir, dolayısıyla $S_{I_j} f = S_{I_j} T_j f$'dir. $x$'i sabit tutun ve $z \in [0, 1)$ ve $m \in \mathbb{Z}$ ile $y = z + m$ yazın. $e^{2\pi i j m} = 1$ olduğundan
$$ T_j f(x) = \int_0^1 h(z) \, e^{2\pi i j z} \, dz , \qquad h(z) = \sum_{m \in \mathbb{Z}} f(x - z - m) \, \theta(z + m) . $$
Demek ki $T_j f(x)$, $j \in \mathbb{Z}$, sayıları $\mathbb{T}$ üzerinde tek bir fonksiyonun Fourier katsayılarıdır. Bessel eşitsizliği, $m$ üzerinden toplam için Cauchy-Schwarz eşitsizliği ve $\sum_m |\theta(z + m)| \le C$ şunu verir:
$$ \sum_{j \in \mathbb{Z}} |T_j f(x)|^2 \le \int_0^1 |h(z)|^2 \, dz \le C \int_{\mathbb{R}} |f(x - y)|^2 \, |\theta(y)| \, dy \le C' M(|f|^2)(x) , $$
burada son adım @thm:hmx-majorant teoremidir. $p > 2$ için $L^{p/2}$'deki maksimal teorem $\big( \sum_j |T_j f|^2 \big)^{1/2}$'nin $L^p$'deki normunu $C_p \lVert f \rVert_p$ ile sınırlar. Şimdi $|j| \le J$ olan $T_j f$ fonksiyonları için @lem:hlp-intervals ve sonra $J \to \infty$, @eq:hlp-rubio eşitsizliğini verir. $p = 2$ için Plancherel teoremini kullanın.

*Madde 2.* $\hat f = 1_{[0, N)}$ olsun. O zaman $|f(x)| = \big| \frac{\sin \pi N x}{\pi x} \big|$'tir ve $p > 1$ için $L^p$'de olan $\kappa(x) = \frac{\sin \pi x}{\pi x}$ ile $\lVert f \rVert_p = N^{1 - 1/p} \lVert \kappa \rVert_p$'dir. $0 \le j < N$ için $|S_{I_j} f| = |\kappa|$'dır ve öteki $S_{I_j} f$'ler $0$'dır. Demek ki @eq:hlp-rubio eşitsizliğinin sol tarafı $N^{1/2} \lVert \kappa \rVert_p$'dir. Bütün $N$ için eşitsizlik $\frac12 \le 1 - \frac1p$'yi, yani $p \ge 2$'yi gerektirir.
:::

::: solution exr:hlp-compute
@ex:hlp-exponents örneğindeki $n = 2^{16}$ nokta ve $3 \le j \le 10$ aralığı ile program şunları bulur:

| Fonksiyon | Üs | Standart hata |
|---|---|---|
| $\lvert \sin \pi x \rvert^{3/4}$ | $0.7499$ | $0.0003$ |
| $\lvert \sin \pi x \rvert^{3/2}$ | $1.5014$ | $0.0006$ |
| $\sum_{j=1}^{15} 2^{-j/4} \cos(2\pi 2^j x)$ | $0.2500$ | $0.0000$ |

İkinci fonksiyon için üs daha çok şey söyler. Fonksiyon her $\gamma < 1$ için $C^{0,\gamma}$'dadır ve $\gamma < 1$ olan Hölder sınıfları onu pürüzsüz bir fonksiyondan ayırt edemez. $-\frac32$ eğimi ayırt edebilir: @exr:hlp-gradient gereğince $f'$'nün parçalarının büyüklüğü $2^j \cdot 2^{-3j/2}$'dir, dolayısıyla $f'$, $C^{0,1/2}$'dedir.
:::

::: solution exr:hlp-lean
Kodda `pw k l`, $a^k$ kuvvetlerinin liste üzerinden toplamıdır.

```lean
import Mathlib.Tactic.Ring
import Mathlib.Algebra.Order.Ring.Rat

def S : List ℚ → ℚ → ℚ
  | [], u => u ^ 4
  | a :: l, u => S l (u + a) + S l (u - a)

def pw (k : ℕ) : List ℚ → ℚ
  | [] => 0
  | a :: l => a ^ k + pw k l

theorem fourth (l : List ℚ) (u : ℚ) :
    S l u = 2 ^ l.length * (u ^ 4 + 6 * u ^ 2 * pw 2 l + 3 * pw 2 l ^ 2 - 2 * pw 4 l) := by
  induction l generalizing u with
  | nil => simp [S, pw]
  | cons a l ih =>
    simp only [S, pw, ih, List.length_cons]
    ring
```

Adım, $S(u)$'nun yerine daha kısa liste için $S(u + a) + S(u - a)$ koyar. Demek ki formül yalnızca $0$'da değil, $u + a$'da ve $u - a$'da gereklidir.

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
