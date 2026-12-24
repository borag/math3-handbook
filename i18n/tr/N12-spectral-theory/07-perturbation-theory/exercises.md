---
title: "Alıştırmalar"
source: content/N12-spectral-theory/07-perturbation-theory/exercises.md
source_hash: "f767a35b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:krel-bounded {level=1}
$\mathcal{H}$ üzerinde sınırlı bir $B$ operatörünün, yoğun tanımlı her $A$ için, göreli sınırı $0$ olacak biçimde $A$-sınırlı olduğunu gösterin. $A$ sınırlı ve $D(A) = \mathcal{H}$ ise $A$-sınırlı her $B$'nin sınırlı olduğunu gösterin.
:::

::: exercise exr:krel-derivative {level=1}
$H^2(\mathbb{R})$ üzerinde $A = -\frac{d^2}{dx^2}$ olsun. Fourier dönüşümüyle, her $\varepsilon > 0$ için $\lVert u' \rVert \le \varepsilon \lVert u'' \rVert + \frac{1}{4\varepsilon} \lVert u \rVert$ olduğunu, dolayısıyla $\frac{d}{dx}$'in göreli sınırının $0$ olduğunu gösterin. $u_\lambda(x) = u(\lambda x)$ ile, $b = 0$ olan hiçbir $\lVert u' \rVert \le a \lVert u'' \rVert$ sınırının geçerli olmadığını gösterin.
:::

::: exercise exr:krel-riesz-matrix {level=1}
$A = \begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}$ ve $\Gamma$, $|z - 1| = \frac12$ çemberi olsun. $P_\Gamma$'yı @eq:krel-riesz formülünden hesaplayın. $P_\Gamma^2 = P_\Gamma$ olduğunu, $P_\Gamma$'nın ortogonal bir izdüşüm olmadığını ve görüntüsü ile çekirdeğinin $1$ ve $2$'nin özuzayları olduğunu kontrol edin.
:::

::: exercise exr:krel-linear-series {level=1}
$H_0 = H_{osc}$ ve @ex:krel-oscillator-x gereğince $H_0$-sınırlı olan $B = x$ olsun. $\langle g_{n-1}, x g_n \rangle = \sqrt{n/2}$ ile, $H_0 + \beta x$'in temel durumu için @prop:krel-rayleigh-schrodinger önermesindeki $E_1$ ve $E_2$'yi bulun.
:::

::: exercise exr:krel-relative-resolvent {level=2}
@prop:krel-relative-resolvent önermesinin 3. maddesini ispatlayın. Önce $|\mu'| \ge |\mu|$ için $\lVert (A - i\mu) (A - i\mu')^{-1} \rVert \le 1$ olduğunu gösterin ve $|\mu|$ büyürken $c(\mu)$'nün artmadığı sonucunu çıkarın. Sonra 1. ve 2. maddeleri kullanın.
:::

::: exercise exr:krel-sobolev-infinity {level=2}
@lem:krel-sobolev-infinity lemmasını ispatlayın. $\int_{\mathbb{R}^3} (4\pi^2 |\xi|^2 + \gamma^2)^{-2} \, d\xi = \frac{1}{8\pi\gamma}$ olduğunu gösterin, $\lVert \hat u \rVert_1$'i Cauchy-Schwarz eşitsizliğiyle sınırlayın, @thm:ftr-inversion teoremini kullanın ve $\gamma$'yı $a$'nın bir fonksiyonu olarak seçin.
:::

::: exercise exr:krel-delta {level=2}
@prop:krel-delta önermesini ispatlayın. Form için @prop:krel-delta önermesinden önceki $|u(0)|^2$ sınırını ve @thm:krel-klmn teoremini kullanın, sonra operatörü bulmak için her yarı doğru üzerinde kısmi integrasyon uygulayın. Ardından $\alpha < 0$ için $H_\alpha$'nın biricik negatif özdeğerinin $-\frac{\alpha^2}{4}$ olduğunu gösterin (@ex:krel-delta-bound-state onun bir özdeğer olduğunu gösterir).
:::

::: exercise exr:krel-hellmann-feynman {level=2}
@prop:krel-hellmann-feynman önermesini ispatlayın. $(A + \beta B) \psi(\beta) = E(\beta) \psi(\beta)$'nın $\psi(\beta_0)$ ile iç çarpımını alın, $A + \beta_0 B$'nin öz-eşlenik olduğunu kullanın, $\beta - \beta_0$'a bölün ve $\beta \to \beta_0$ alın.
:::

::: exercise exr:krel-strong-functions {level=2}
@prop:krel-strong-functions önermesini ispatlayın. Önce $f(t) = (z - t)^{-1}$'i ve bunların çarpımlarını alın. Sonsuzda sıfır olan sürekli $f$'ler için, $\mathbb{R}$'nin tek noktayla kompaktlaştırılması üzerinde karmaşık Stone-Weierstrass teoremini (@thm:sw-complex) kullanın. Sınırlı sürekli $f$ için $g_k(t) = g(t/k)$ ile kesin; burada $g$, sürekli, kompakt destekli ve $[-1, 1]$ üzerinde $g = 1$ olan bir fonksiyondur.
:::

::: exercise exr:krel-bender-wu {level=3}
@eq:krel-bender-wu-recursion bağıntısından önceki özdeşliği kontrol edin ve @eq:krel-anharmonic-series serisinin $E_1$, $E_2$ ve $E_3$ katsayılarını elle hesaplayın. $P_1$'i bulun.
:::

::: exercise exr:krel-linear-exact {level=3}
$H_{osc} + \beta x$'in $H_{osc} - \frac{\beta^2}{4}$'e üniter olarak denk olduğunu, dolayısıyla özdeğerlerinin $2n + 1 - \frac{\beta^2}{4}$ olduğunu gösterin. @exr:krel-linear-series ile karşılaştırın: Rayleigh-Schrödinger serisi $\beta^2$ teriminden sonra durur.
:::

::: exercise exr:krel-power {level=3}
Hangi $p > 0$ için $|x|^{-p}$, $L^2(\mathbb{R}^3) + L^\infty(\mathbb{R}^3)$'dadır? Bu $p$'ler ve bütün gerçek $c$'ler için @thm:krel-kato, $-\Delta + c|x|^{-p}$ hakkında ne söyler? $p = 2$ durumunu @ex:krel-inverse-square ile karşılaştırın.
:::

::: exercise exr:krel-half-line {level=3}
$u \in C_c^\infty(0, \infty)$ için $\int_0^\infty |u|^2 x^{-2} \, dx \le 4 \int_0^\infty |u'|^2 \, dx$'i, @thm:krel-hardy teoreminin ispatındaki gibi ispatlayın. $C_c^\infty(0, \infty)$ üzerindeki $-\frac{d^2}{dx^2} - \frac{c}{x^2}$'nin $c \le \frac14$ için alttan sınırlı olduğu sonucunu çıkarın ve $c > \frac14$ için alttan sınırlı olmadığını gösterin. $\frac14$'ü, $q = -c/x^2$ ile @prop:sadj-inverse-square önermesinin @eq:sadj-inverse-square-exponents üsleriyle ilişkilendirin.
:::

::: exercise exr:krel-strong-not-spectrum {level=3}
$L^2(\mathbb{R})$ üzerinde $A_n = \frac1n M_x$ ve $A = 0$ olsun. Güçlü rezolvent anlamında $A_n \to A$ olduğunu, ama bütün $n$ için $\sigma(A_n) = \mathbb{R}$ ve $\sigma(A) = \{ 0 \}$ olduğunu gösterin. @thm:krel-spectral-continuity teoreminin hangi maddesi güçlü yakınsama için geçersizdir?
:::

::: exercise exr:krel-atoms {level=4 source=kato1951}
Şu operatörü alın:
$$ H = \sum_{j=1}^N \Big( -\Delta_j - \frac{Z}{|x_j|} \Big) + \sum_{j < k} \frac{1}{|x_j - x_k|} \quad \text{uzay: } L^2(\mathbb{R}^{3N}) , $$
burada $x_j \in \mathbb{R}^3$ ve $Z > 0$'dır. Potansiyelin her teriminin, $H^2(\mathbb{R}^{3N})$ üzerindeki $-\Delta$'ya göre göreli sınırının $0$ olduğunu gösterin: @eq:krel-kato-bound eşitsizliğini $x_j$ değişkeninde uygulayın, $\lVert \Delta_j u \rVert \le \lVert \Delta u \rVert$'yu kullanın ve $|x_j - x_k|^{-1}$ için önce değişken değiştirin. $H$'nin $H^2(\mathbb{R}^{3N})$ üzerinde öz-eşlenik ve alttan sınırlı olduğu sonucunu çıkarın.
:::

::: exercise exr:krel-divergence {level=4 source=benderwu1969}
Bender ve Wu [@benderwu1969] @eq:krel-bender-wu büyümesini buldular.

1. @alg:krel-bender-wu ile $k \le 30$ için $E_k$'yi hesaplayın ve $E_{k+1}/E_k$'yi $-\frac32 (k + \frac12)$ ile karşılaştırın.
2. @eq:krel-bender-wu bağıntısını varsayın ve serinin yakınsaklık yarıçapının $0$ olduğunu gösterin.
3. $u_t(x) = g_0(x - t)$ olsun. $\langle u_t, H_{osc} u_t \rangle + \beta \lVert x^2 u_t \rVert^2 = 1 + t^2 + \beta (t^4 + 3t^2 + \frac34)$ olduğunu, dolayısıyla $\beta < 0$ için formun alttan sınırlı olmadığını gösterin.
:::

::: exercise exr:krel-ground-states {level=2 compute=true}
`examples/N12/perturbation` içindeki `GroundState` fonksiyonuyla, $\beta = 0.02, 0.04, \ldots, 1$ için $60$ fonksiyonla $E(\beta)$'yı hesaplayın. @eq:krel-anharmonic-series serisinin $1$, $2$ ve $3$ mertebelerinden kısmi toplamlarıyla karşılaştırın. Her mertebe için, ızgaranın, kendisine kadar hatanın $10^{-3}$'ün altında kaldığı en büyük $\beta$ noktasını bulun.
:::

::: exercise exr:krel-lean-step {level=2 lean=true}
@prop:krel-relative-resolvent önermesinin 1. maddesindeki gerçek sayılar adımını Lean'de Mathlib ile, `Real.le_sqrt` ve `nlinarith` kullanarak ispatlayın: $a, b, x, y \ge 0$ ve $\mu > 0$ için
$$ a x + b y \le \Big( a + \frac{b}{\mu} \Big) \sqrt{x^2 + \mu^2 y^2} , $$
geçerlidir. $x = \lVert A u \rVert$ ve $y = \lVert u \rVert$ ile bunun neden $\lVert B u \rVert \le (a + b/\mu) \lVert (A - i\mu) u \rVert$ verdiğini açıklayın.
:::

## Konuşalım

- Kato-Rellich $1$'den küçük bir göreli sınır, KLMN $1$'den küçük bir form sınırı ister. Hangisi daha çok potansiyeli kapsar ve her biri tanım kümesi için ne verir?
- Yakınsaklık yarıçapı $0$ olan bir seri Schrödinger'e doğru Stark kaymalarını verdi. Seri hangi anlamda doğruydu?
- Proje: `GroundState` ile $-\frac{d^2}{dx^2} + x^4$'ün ilk beş özdeğerini hesaplayın ve bunları WKB yönteminin $\big( \frac{\pi}{2K} (n + \frac12) \big)^{4/3}$ değerleriyle karşılaştırın; burada $K = \int_0^1 (1 - t^4)^{1/2} \, dt$'dir.
