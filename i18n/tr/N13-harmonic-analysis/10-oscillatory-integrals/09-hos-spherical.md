---
title: "Küreler üzerindeki ortalamalar"
source: content/N13-harmonic-analysis/10-oscillatory-integrals/09-hos-spherical.md
source_hash: "27e3d850"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Küreler üzerinde bir maksimal fonksiyon

$S$, $n \ge 2$ olmak üzere $\mathbb{R}^n$'deki birim küre ve $f$, $\mathbb{R}^n$ üzerinde bir Borel fonksiyonu olsun. $f$'nin, merkezi $x$ ve yarıçapı $r$ olan küre üzerindeki ortalaması şudur:
$$ A_r f(x) = \frac{1}{\sigma(S)} \int_S f(x - ru) \, d\sigma(u) , \qquad M_S f(x) = \sup_{r > 0} A_r |f|(x) . $$ {#eq:hos-spherical}
$M_S f$ fonksiyonu $f$'nin **küresel maksimal fonksiyon**udur (spherical maximal function). Kutupsal koordinatlar gereğince bir yuvar üzerindeki ortalama, küreler üzerindeki ortalamaların bir ortalamasıdır. Demek ki $Mf \le M_S f$'dir ve $M_S$ için bir sınır daha güçlüdür.

Bir küre sıfır ölçülü bir kümedir. Demek ki $f \in L^p$ için $M_S f$'nin sonlu olduğu ya da hemen her yerde eşit olan fonksiyonlar için aynı olduğu açık değildir. Küçük $p$ için sonlu değildir.

::: example ex:hos-spherical (Ortalamaları sonsuz olan bir fonksiyon)
$0 < |x| < \frac12$ için $f(x) = |x|^{1-n} \big( \log \frac{1}{|x|} \big)^{-1}$ ve öteki $x$'ler için $f(x) = 0$ olsun. Kutupsal koordinatlarda
$$ \int f^p \, dx = \sigma(S) \int_0^{1/2} s^{(n-1)(1-p)} \Big( \log\frac1s \Big)^{-p} \, ds . $$
$p = \frac{n}{n-1}$ için integrali alınan fonksiyon $\frac1s (\log\frac1s)^{-p}$'dir ve integral sonludur. Demek ki $1 \le p \le \frac{n}{n-1}$ için $f \in L^p$'dir. Şimdi $x \ne 0$ olsun. Merkezi $x$ ve yarıçapı $|x|$ olan küre $0$ noktasını içerir (@fig:hos-spherical). Bu, $n - 1$ boyutlu bir yüzeydir, dolayısıyla $|y| \le \varepsilon$ olan parçası en az şunu verir:
$$ c \int_0^\varepsilon s^{1-n} \Big( \log\frac1s \Big)^{-1} s^{n-2} \, ds = c \int_0^\varepsilon \frac{ds}{s \log\frac1s} = \infty . $$
$x = 0$'da ortalamalar $r \to 0$ için $\infty$'a ıraksar. Demek ki her yerde $M_S f = \infty$'dur.
:::

::: figure fig:hos-spherical {fig=n13-hos-spherical width=0.9}
Solda: farklı $x$ merkezli ve $|x|$ yarıçaplı çemberler. Hepsi $0$ tekil noktasından geçer. Sağda: $n = 2$ için @ex:hos-spherical örneğinin fonksiyonu, $0$'dan geçen bir doğru boyunca.
:::

::: theorem thm:hos-spherical (Küresel maksimal teorem) {lean="none: new; Mathlib has no spherical means"}
$n \ge 3$ ve $\frac{n}{n-1} < p < \infty$ olsun. Öyle bir $C = C(n, p)$ sabiti vardır ki her $f \in L^p(\mathbb{R}^n)$ Borel fonksiyonu için $M_S f$ fonksiyonu (Lebesgue kümelerine göre) ölçülebilirdir ve
$$ \lVert M_S f \rVert_p \le C \, \lVert f \rVert_p . $$ {#eq:hos-spherical-bound}
:::

Örnek gereğince $p$ üzerindeki koşul olabilecek en iyisidir. İspat $\sigma$ ölçüsünü frekans parçalarına ayırır. Büyüklüğü $2^j$ olan frekanslardaki parça, kalınlığı $2^{-j}$ olan bir kabuk üzerinde yüksekliği $2^j$ olan bir fonksiyondur. Demek ki maksimal fonksiyonunun $L^1$ üzerinde, sabiti $2^j$ mertebesinde olan bir zayıf sınırı vardır. $L^2$ üzerinde $\hat\sigma$'nın azalması küçük $2^{-j(n-2)/2}$ sabitini verir. İnterpolasyon yapar ve parçaları toplarız.

## Frekans parçaları

@eq:hlp-cutoff içindeki $\Phi$ ve $\psi$ ile şunlar tanımlansın:
$$ \sigma^0 = \sigma * \Phi , \qquad \sigma^j = \sigma * \psi_{2^{-j}} \quad (j \ge 1) , \qquad M_j f = \sup_{r > 0} |f * (\sigma^j)_r| . $$
$\sigma^j$ fonksiyonu pürüzsüzdür ve dönüşümü $j = 0$ için $m_0 = \hat\sigma \hat\Phi$, $j \ge 1$ için $m_j(\xi) = \hat\sigma(\xi) \, \hat\psi(2^{-j}\xi)$'dir. Bu fonksiyonlar $C_c^\infty(\mathbb{R}^n)$'dedir, dolayısıyla $\sigma^j$ bir Schwartz fonksiyonudur.

::: lemma lem:hos-pieces (Tek bir parça için sınırlar) {lean="none: new; Mathlib has no spherical means"}
Öyle bir $C = C(n)$ sabiti vardır ki bütün $j \ge 0$ için
$$ M_j f \le C 2^j \, Mf \quad (f \in L^1_{\mathrm{loc}}) , \qquad \lVert M_j f \rVert_2 \le C 2^{-j(n-2)/2} \, \lVert f \rVert_2 \quad (f \in L^2) . $$
:::

::: proof
*Birinci sınır.* $|\sigma^j(x)| \le C 2^j (1 + |x|)^{-n-1}$ olduğunu iddia ediyoruz. O zaman @thm:hmx-majorant sınırı verir. Yarıçapı $s$ olan bir yuvarın $\sigma$ ölçüsü en çok $C s^{n-1}$'dir; bu, küçük $s$ için @eq:hos-surface-measure eşitliğinden, ötekiler için $\sigma(S) < \infty$'dan çıkar. $|\psi(z)| \le C (1 + |z|)^{-n-1}$ eşitsizliğini kullanırız. $|x| \le 2$ için $S$'yi, $|x - u| \le 2^{-j}$ olan ve $i \ge 1$ için $2^{i-1-j} < |x - u| \le 2^{i-j}$ olan parçalara ayırırız:
$$ |\sigma^j(x)| \le \int_S 2^{jn} |\psi(2^j (x - u))| \, d\sigma(u) \le C 2^{jn} \sum_{i \ge 0} 2^{-i(n+1)} \, 2^{(i-j)(n-1)} = C 2^j \sum_{i \ge 0} 2^{-2i} . $$
$|x| > 2$ için bütün $u \in S$'lerde $|x - u| \ge \frac{|x|}{2}$'dir, dolayısıyla $|\sigma^j(x)| \le C 2^{jn} (2^j |x|)^{-n-1} \le C |x|^{-n-1}$'dir. $j = 0$ için aynı akıl yürütme $\Phi$ ile yapılır.

*$f \in C_c(\mathbb{R}^n)$ için ikinci sınır.* $M$, $L^2$ üzerinde sınırlı olduğundan bu, $j = 0$ için birinci sınırdan çıkar. $j \ge 1$ ve $F_r = f * (\sigma^j)_r$ olsun. O zaman $\hat F_r(\xi) = \hat f(\xi) \, m_j(r\xi)$'dir. $r$ üzerinden supremumu, $F_r$'nin ve türevinin $r$ üzerinden bir integraliyle sınırlarız. $G_r = r \, \partial_r F_r$ olsun. $m_j$ kompakt destekli olduğundan $F_r(x)$ için evirme formülünün türevini integral altında alabiliriz. Demek ki $\tilde m_j(\xi) = \xi \cdot \nabla m_j(\xi)$ ile $\hat G_r(\xi) = \hat f(\xi) \, \tilde m_j(r\xi)$'dir. $r \to 0$ için $F_r(x) \to f(x) \int \sigma^j \, dx = f(x) \, m_j(0) = 0$'dır. Demek ki
$$ |F_r(x)|^2 = \int_0^r \partial_\rho |F_\rho(x)|^2 \, d\rho \le 2 \int_0^\infty |F_\rho(x)| \, |G_\rho(x)| \, \frac{d\rho}{\rho} . $$
Sağ taraf $r$'ye bağlı değildir. $x$ üzerinden integral alır ve Cauchy-Schwarz eşitsizliğini kullanırız:
$$ \lVert M_j f \rVert_2^2 \le 2 \Big( \int_0^\infty \lVert F_\rho \rVert_2^2 \, \frac{d\rho}{\rho} \Big)^{1/2} \Big( \int_0^\infty \lVert G_\rho \rVert_2^2 \, \frac{d\rho}{\rho} \Big)^{1/2} . $$
Plancherel teoremi ve Tonelli teoremi gereğince birinci integral şudur:
$$ \int |\hat f(\xi)|^2 \int_0^\infty |m_j(\rho\xi)|^2 \, \frac{d\rho}{\rho} \, d\xi \le \log 4 \cdot \sup |m_j|^2 \cdot \lVert f \rVert_2^2 , $$
çünkü yalnızca $2^{j-1} \le \rho|\xi| \le 2^{j+1}$ için $m_j(\rho\xi) \ne 0$'dır. İkinci integralin, $\tilde m_j$ ile, aynı sınırı vardır. @thm:hos-surface-decay gereğince $\hat\sigma$ ve $\nabla\hat\sigma$ fonksiyonları $|\xi| \ge 2^{j-1}$ için en çok $C 2^{-j(n-1)/2}$'dir. $\hat\psi(2^{-j}\xi)$'nin gradyanı en çok $C 2^{-j}$'dir. Demek ki $\sup |m_j| \le C 2^{-j(n-1)/2}$ ve $\sup |\tilde m_j| \le C 2^j \, 2^{-j(n-1)/2}$'dir. İkisi birlikte $\lVert M_j f \rVert_2^2 \le C 2^{j - j(n-1)} \lVert f \rVert_2^2$ verir. Bu, ikinci sınırdır.

*Bütün $f \in L^2$'ler.* $L^2$'de $f_k \to f$ olan $f_k \in C_c(\mathbb{R}^n)$ alın. Sabit tutulan $x$ ve $r$ için $f_k * (\sigma^j)_r(x) \to f * (\sigma^j)_r(x)$'tir. Demek ki $M_j f \le \liminf_k M_j f_k$'dir ve Fatou lemması $f$ için sınırı verir.
:::

## Teoremin ispatı

::: proof (@thm:hos-spherical teoreminin ispatı)
*$f \ge 0$ olan $f \in C_c(\mathbb{R}^n)$ ve $p \le 2$ için sınır.* @eq:hlp-telescope gereğince $\sigma^0 + \dots + \sigma^J$ toplamı $\sigma * \Phi_{2^{-J}}$'dir. Demek ki
$$ \sum_{j=0}^J f * (\sigma^j)_r(x) = \sigma(S) \int A_r f(x - z) \, \Phi_{2^{-J} r}(z) \, dz \to \sigma(S) \, A_r f(x) \qquad (J \to \infty) , $$
çünkü $A_r f$ sınırlı ve süreklidir. Buradan $\sigma(S) \, M_S f \le \sum_{j \ge 0} M_j f$'dir. @lem:hos-pieces ve @thm:ldiff-maximal-inequality gereğince $M_j$ operatörü $C2^j$ sabitiyle zayıf $(1, 1)$ tiplidir. $L^2$ üzerindeki normu $C2^{-j(n-2)/2}$'dir. $1 < p < 2$ için $\frac1p = 1 - \frac\theta2$, yani $1 - \theta = \frac2p - 1$ ile @thm:hip-marcinkiewicz teoremini kullanırız. Sabit en çok $C2^{j\kappa}$'dır; burada
$$ \kappa = (1 - \theta) - \theta \, \frac{n-2}{2} = \frac2p - 1 - (n - 2) \Big( 1 - \frac1p \Big) = \frac np - (n - 1) . $$ {#eq:hos-exponent}
Bu, ancak ve ancak $p > \frac{n}{n-1}$ ise negatiftir. $p = 2$ için üs $-\frac{n-2}{2} < 0$'dır. Demek ki $j$ üzerinden toplam $\frac{n}{n-1} < p \le 2$ için yakınsar ve $\lVert M_S f \rVert_p \le C \lVert f \rVert_p$'dir.

*$p > 2$ için aynısı.* $A_r$ ortalamasının toplam ağırlığı $1$'dir. Demek ki Hölder eşitsizliği $(A_r f)^{p/2} \le A_r(f^{p/2})$ ve $(M_S f)^{p/2} \le M_S(f^{p/2})$ verir. $f^{p/2} \in C_c(\mathbb{R}^n)$ için $L^2$ üzerindeki sınır, iddianın kendisidir.

*Alttan yarı sürekli fonksiyonlar.* $g \ge 0$, $f_k \in C_c(\mathbb{R}^n)$, $f_k \ge 0$ fonksiyonlarının artan bir dizisinin limiti olsun. Monoton yakınsaklık gereğince bütün $x$ ve $r$ için $A_r f_k(x)$ artarak $A_r g(x)$'e yakınsar. Demek ki $M_S g = \sup_k M_S f_k$'dir. Her $M_S f_k$, $x$'in sürekli fonksiyonlarının bir supremumudur, dolayısıyla ölçülebilirdir. Monoton yakınsaklık $\lVert M_S g \rVert_p \le C \lVert g \rVert_p$ verir.

*Bütün Borel fonksiyonları.* $f \in L^p$ bir Borel fonksiyonu ve $\varepsilon > 0$ olsun. $c_i > 0$ ve $E_i$ Borel kümeleriyle $|f| = \sum_i c_i 1_{E_i}$ yazarız. $f \in L^p$ olduğundan bu kümelerin ölçüsü sonludur. Demek ki $c_i |G_i \setminus E_i|^{1/p} \le 2^{-i}\varepsilon$ olan açık $G_i \supseteq E_i$ kümeleri vardır. O zaman $g = \sum_i c_i 1_{G_i}$ her noktada $|f| \le g$'yi ve $\lVert g \rVert_p \le \lVert f \rVert_p + \varepsilon$'u sağlar. Her $1_{G_i}$, $C_c(\mathbb{R}^n)$'de artan bir dizinin limitidir, dolayısıyla $g$ de öyledir. $M_S f \le M_S g$ olduğundan, $M_S f$'nin ölçülebilir olduğunu bildiğimizde, bir önceki adım @eq:hos-spherical-bound eşitsizliğini verir.

*Ölçülebilirlik.* $\lVert f - f_k \rVert_p \le 2^{-k}$ olan $f_k \in C_c(\mathbb{R}^n)$ seçin ve $g_k$, $\varepsilon = 2^{-k}$ ile, bir önceki adımdaki $|f - f_k|$ majorantı olsun. $\lVert M_S g_k \rVert_p \le C2^{1-k}$ normlarının toplamı sonludur. Demek ki hemen her $x$ için $M_S g_k(x) \to 0$'dır. Böyle bir $x$ için, $r > 0$'a göre düzgün olarak, $| A_r |f|(x) - A_r |f_k|(x) | \le M_S g_k(x) \to 0$'dır. Buradan $r \mapsto A_r |f|(x)$, $(0, \infty)$ üzerinde sürekli fonksiyonların düzgün bir limitidir, dolayısıyla süreklidir. O hâlde hemen her $x$ için $r$ üzerinden supremum, rasyonel $r > 0$'lar üzerinden supremumdur ve bu, $x$'in ölçülebilir bir fonksiyonudur.
:::

Hemen her yerde $f = 0$ ise teorem hemen her yerde $M_S f = 0$ verir. Demek ki hemen her $x$ için, bütün $r > 0$'lardaki $A_r f(x)$ ortalamaları yalnızca $f$'nin $L^p$'deki sınıfına bağlıdır.

::: corollary cor:hos-spherical-limit (Küçük yarıçaplar için küresel ortalamalar) {lean="none: new; Mathlib has no spherical means"}
$n \ge 3$, $\frac{n}{n-1} < p < \infty$ ve $f \in L^p(\mathbb{R}^n)$ olsun. O zaman hemen her $x$'te $r \to 0$ için $A_r f(x) \to f(x)$'tir.
:::

::: proof
@thm:ldiff-lebesgue-differentiation teoreminin ispatındaki gibi $f$'yi bir önceki ispatın sürekli $f_k$ fonksiyonlarıyla karşılaştırırız. Her noktada $A_r f_k \to f_k$ olduğundan $\limsup_{r \to 0} |A_r f - f| \le M_S g_k + g_k$'dir. $\sum_k \lVert g_k \rVert_p < \infty$ da geçerli olduğundan bu, $k \to \infty$ için hemen her yerde $0$'a yakınsar.
:::

Düzlemde $M_j$'nin $L^2$ sınırı küçülmez ve toplam ıraksar. Ama $M_S$, Bourgain'in, burada ispatlamadığımız bir teoremi gereğince [@bourgain1986], bütün $p > 2$ için $L^p(\mathbb{R}^2)$ üzerinde sınırlıdır. @ex:hos-spherical gereğince bu $p = 2$ için geçersizdir.

::: check chk:hos-spherical
1. $n = 3$ olsun. @eq:hos-exponent içindeki $\kappa$ üssünü $p = 2$ ve $p = \frac32$ için hesaplayın.
2. İspat $n \ge 3$'ü nerede kullanır?
3. İspat neden yalnızca parçaların $L^2$ sınırlarını kullanmaz?
:::
