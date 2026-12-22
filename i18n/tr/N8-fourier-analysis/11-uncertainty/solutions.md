---
title: "Çözümler"
source: content/N8-fourier-analysis/11-uncertainty/solutions.md
source_hash: "14d38f2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:uncp-examples
1. Sonlu sayıda. $F$ genişlemesi tamdır ve $0$ değildir, dolayısıyla sıfırlarının yığılma noktası yoktur. Burada sıfırlar, sıfırdan farklı tam sayılardır.
2. $\frac2T = 2 \cdot 10^6$ Hz, yani $2$ MHz.
3. Hayır. $\hat f$'nin sıfırlarının yığılma noktaları olurdu, dolayısıyla @prop:uncp-compact-support önermesinin 2. maddesi $f = 0$ verir.
:::

::: answer chk:uncp-heisenberg
1. $\Delta(f)$ yarıya iner, $\Delta(\hat f)$ iki katına çıkar. Çarpım aynı kalır.
2. $a = 1$ ile @prop:uncp-equality gereğince ikisi de $\frac{1}{2\sqrt\pi} = 0.2821$'dir.
3. İki normun çarpımı en çok $\frac{1}{20} \lVert f \rVert^2$ olurdu, oysa $\frac{1}{20} < \frac{1}{4\pi}$'dir.
:::

::: answer chk:uncp-oscillator
1. $2\pi(2 \cdot 3 + 1) = 14\pi$.
2. $D h_0 = 0$ olduğundan $D C h_0 = C D h_0 + \frac1\pi h_0 = \frac1\pi h_0$'dır.
3. @prop:uncp-oscillator önermesinin 3. maddesi gereğince, $e^{-\pi x^2}$'nin katları için.
:::

::: answer chk:uncp-hardy
1. Hayır. Burada $a = b = \frac4\pi$'dir, dolayısıyla $ab = \frac{16}{\pi^2} > 1$ olur.
2. Orada $\theta = \pi$'dir, dolayısıyla $\rho < 1$ için uygulanır.
3. Negatif gerçek eksen üzerindeki $|G| \le K$ sınırını yitiririz. O zaman ispat ikinci ve üçüncü çeyrek düzlemlerde bozulur.
:::

::: answer chk:uncp-paley-wiener
1. $\cos^2 \pi z = \frac12(1 + \cos 2\pi z)$'nin tipi $2\pi$'dir ve sanal eksen üzerindeki büyümesi nedeniyle daha küçük bir tipi yoktur.
2. $e^{-\pi z^2}$ genişlemesinin $z = iy$'deki büyüklüğü $e^{\pi y^2}$'dir. Bu, her $\alpha$ için $e^{\alpha y}$'den daha hızlı büyür.
3. $L^2(\mathbb{R})$'de değildir. Dönüşümü iki deltanın bir toplamıdır (@prop:tdis-delta-transform) ve distribüsyonlar için olan biçim uygulanır.
:::

::: answer chk:uncp-finite
1. Yalnızca bir $j_0$ noktasında sıfırdan farklı olan fonksiyonlar. O zaman $\hat f(k) = \frac1N f(j_0) e^{-2\pi i j_0 k/N}$ hiçbir zaman $0$ değildir, dolayısıyla $\hat f$'nin desteği bütün gruptur.
2. Hayır, çünkü $3 \cdot 3 = 9 < 12$'dir.
3. $2 \cdot 10 \cdot m < 1000$ koşulu $m \le 49$'a izin verir.
:::

::: answer chk:uncp-gabor
1. $V_g f(x, \xi)$, $g(t - x)$'in $\xi - \nu$'deki dönüşümüdür, dolayısıyla her $x$ için $|V_g f(x, \xi)|^2 = \sqrt2 \, e^{-2\pi (\xi - \nu)^2}$ olur.
2. $t \to t + 5$ değişken değişikliği gereğince $|V_g u(x, \xi)| = |V_g f(x - 5, \xi)|$'dir.
3. Ortonormal bir taban değildirler. $m = 0$ için $\int_0^1 e^{\pi i t} \, dt = \frac{2i}{\pi} \ne 0$'dır, dolayısıyla $n = 0$ ve $n = 1$'in fonksiyonları ortogonal değildir. Ayrıca frekanslar $n$ değil $\frac n2$'dir, dolayısıyla kafes teoremin kafesi değildir.
:::

## Çözümler

::: solution exr:uncp-moved
Ortalamalar $\mu(f) = 3$ ve $\mu(\hat f) = 5$'tir, iki yayılım da $\frac{1}{2\sqrt\pi}$'dir. Demek ki @eq:uncp-heisenberg-spread bir eşitliktir. Öbür biçim için $\lVert xf \rVert^2 = (9 + \frac{1}{4\pi}) \lVert f \rVert^2$ ve $\lVert \xi \hat f \rVert^2 = (25 + \frac{1}{4\pi}) \lVert f \rVert^2$'dir, çünkü ikinci moment, varyans ile ortalamanın karesinin toplamıdır. @eq:uncp-heisenberg eşitsizliğinin sağ tarafı $189.6 \, \lVert f \rVert^2$'dir.
:::

::: solution exr:uncp-box
$0$'daki değeri $2$ olmak üzere $\hat f(\xi) = \int_{-1}^1 e^{-2\pi i x \xi} \, dx = \frac{\sin 2\pi \xi}{\pi \xi}$'dir. $\sin$'in kuvvet serisi $\frac{\sin 2\pi z}{\pi z}$'nin tam olduğunu gösterir. $R = 1$ ile @prop:uncp-compact-support gereğince tipi $2\pi$'dir. Daha küçük hiçbir tip işe yaramaz, çünkü $iy$'deki değeri $\frac{\sinh 2\pi y}{\pi y}$'dir. Sıfırlar, $k \in \mathbb{Z}$, $k \ne 0$ olmak üzere $\frac k2$'dir.
:::

::: solution exr:uncp-evens
Çift sayılar $d = 2$ olan alt gruptur, dolayısıyla @prop:uncp-subgroups gereğince $\hat f \ne 0$ ancak ve ancak $4$'ün katları üzerinde, yani $\{0, 4\}$ üzerinde olur. Çarpım $4 \cdot 2 = 8$'dir. $\{0, 1\}$ için $\hat f(k) = \frac18 (1 + e^{-2\pi i k/8})$ yalnızca $k = 4$ için $0$'dır. Çarpım $2 \cdot 7 = 14$'tür.
:::

::: solution exr:uncp-triangle
$\lVert f \rVert^2 = 2 \int_0^1 (1 - x)^2 \, dx = \frac23$ ve $\lVert xf \rVert^2 = 2 \int_0^1 x^2 (1 - x)^2 \, dx = \frac{1}{15}$'tir. Burada $\hat f(\xi) = \big(\frac{\sin \pi\xi}{\pi\xi}\big)^2$'dir, dolayısıyla $\xi\hat f \in L^2(\mathbb{R})$'dir ve @lem:uncp-derivative uygulanır. Türev $(-1, 1)$ üzerinde $\pm 1$'dir, dolayısıyla $\lVert f' \rVert^2 = 2$ olur. $f$ çift fonksiyon olduğundan iki ortalama da $0$'dır. Demek ki şu geçerlidir:
$$ \Delta(f) \Delta(\hat f) = \frac32 \cdot \frac{1}{\sqrt{15}} \cdot \frac{\sqrt2}{2\pi} = \frac{1}{4\pi} \cdot 3 \sqrt{\frac{2}{15}} = \frac{1}{4\pi} \sqrt{\frac65} . $$
:::

::: solution exr:uncp-hermite-spread
@eq:uncp-ladder gereğince $x h_n = \frac12 (C + D) h_n$ ve $h_n' = \pi (D - C) h_n$'dir. $\lVert h_n \rVert^2 = 2^{n - 1/2} n!$ gereğince $\lVert h_{n+1} \rVert^2 = 2(n + 1) \lVert h_n \rVert^2$'dir. Demek ki
$$ \lVert C h_n \rVert^2 = \frac{1}{2\pi} \lVert h_{n+1} \rVert^2 = \frac{n + 1}{\pi} \lVert h_n \rVert^2 , \qquad \lVert D h_n \rVert^2 = \frac{4n^2}{2\pi} \lVert h_{n-1} \rVert^2 = \frac n\pi \lVert h_n \rVert^2 . $$
$C h_n$ ve $D h_n$, $h_{n+1}$ ve $h_{n-1}$'in katları olarak ortogonaldir. Demek ki $\lVert x h_n \rVert^2 = \frac{2n + 1}{4\pi} \lVert h_n \rVert^2$ ve $\lVert h_n' \rVert^2 = \pi (2n + 1) \lVert h_n \rVert^2$'dir; bu, $\lVert \xi \hat h_n \rVert^2 = \frac{2n+1}{4\pi} \lVert h_n \rVert^2$ verir. $|h_n|$ ve $|\hat h_n|$ çift fonksiyonlar olduğundan ortalamalar $0$'dır.
:::

::: solution exr:uncp-type
1. @eq:uncp-type sınırını $F$ ve $G$ için $\frac\varepsilon2$ ile kullanın ve çarpın. $F'$ için, $z$ çevresinde $1$ yarıçaplı çember üzerinde Cauchy kestirimi (@thm:cif-estimates) $|F'(z)| \le K_\varepsilon e^{(\sigma + \varepsilon)(|z| + 1)}$ verir.
2. $F(z) = \big( \frac{\sin \pi z}{\pi z} \big)^n$'nin tipi 1. madde gereğince $n\pi$'dir ve bu fonksiyon $L^2(\mathbb{R})$'dedir. Demek ki @thm:uncp-paley-wiener gereğince $M = \frac n2$ işe yarar. Daha küçük bir $M$, $n\pi$'den küçük bir tip verirdi. Ama $F(iy) = \big( \frac{\sinh \pi y}{\pi y} \big)^n$, $e^{n \pi y}$'nin $y$'nin bir kuvvetine bölümü gibi büyür.
:::

::: solution exr:uncp-dimension
@eq:uncp-parts içindeki gibi, $x_j$'ye göre kısmi integrasyon her $j$ için $\lVert f \rVert_2^2 \le 2 \lVert x_j f \rVert_2 \lVert \partial_j f \rVert_2$ verir. $n$ eşitsizliği toplayın ve toplam için Cauchy-Schwarz eşitsizliğini kullanın:
$$ n \lVert f \rVert_2^2 \le 2 \Big( \sum_j \lVert x_j f \rVert_2^2 \Big)^{1/2} \Big( \sum_j \lVert \partial_j f \rVert_2^2 \Big)^{1/2} = 2 \, \lVert |x| f \rVert_2 \cdot 2\pi \, \lVert |\xi| \hat f \rVert_2 . $$
$f = e^{-\pi |x|^2}$ için $\lVert x_j f \rVert_2^2 = \frac{1}{4\pi} \lVert f \rVert_2^2$'dir, dolayısıyla iddianın sağındaki iki norm da $\sqrt{\frac{n}{4\pi}} \, \lVert f \rVert_2$'dir.
:::

::: solution exr:uncp-recovery
1. Burada $2nm = 2 \cdot 2 \cdot 2 = 8 < 12$'dir, dolayısıyla Kısım 11.6'nın akıl yürütmesi uygulanır.
2. $f_1 = \mathbf{1}_{\{0, 3\}}$ ve $f_2 = -\mathbf{1}_{\{6, 9\}}$ alın. Fark, $\{0, 3, 6, 9\}$ alt grubunun gösterge fonksiyonudur ve dönüşümünün desteği $\{0, 4, 8\}$'dir. Demek ki $2nm = 12$ olan $m = 3$ yitirilmiş değerle sinyal belirli değildir.
:::

::: solution exr:uncp-window
@ex:uncp-chirp örneğindeki gibi, şimdi $z = a - ic$ ile. Burada $|z| = \sqrt{a^2 + c^2}$ ve $\operatorname{Re} \frac1z = \frac{a}{a^2 + c^2}$'dir, dolayısıyla şu geçerlidir:
$$ |V_g f(x, \xi)|^2 = \sqrt{\frac{2a}{a^2 + c^2}} \; \exp\!\Big( {-\frac{2\pi a (\xi - cx)^2}{a^2 + c^2}} \Big) . $$
Bandın genişliğinin karesi $\frac{a^2 + c^2}{a} = a + \frac{c^2}{a}$ ile orantılıdır. Bu, en küçük değerini $a = c$ için alır. Hızlı bir cıvıltı kısa bir pencere gerektirir.
:::

::: solution exr:uncp-heisenberg-hermite
$\lambda_n = 2\pi(2n + 1)$ olsun. $\langle e_n, A f \rangle = \langle A e_n, f \rangle = \lambda_n \langle e_n, f \rangle$ olduğundan $(e_n)$ tabanı için Parseval özdeşliği şunu verir:
$$ \langle f, A f \rangle = \sum_{n \ge m} \lambda_n |\langle e_n, f \rangle|^2 \ge \lambda_m \sum_{n \ge m} |\langle e_n, f \rangle|^2 = \lambda_m \lVert f \rVert^2 . $$
$4\pi^2$'ye bölün ve @eq:uncp-energy içindeki eşitliği kullanın. Eşitlik ancak ve ancak $n > m$ olan bütün katsayılar $0$ ise, yani $h_m$'nin katları için sağlanır. $m = 0$ ve Kısım 11.3'ün ölçeklemesi için bu, Schwartz fonksiyonları için @thm:uncp-heisenberg teoremidir.
:::

::: solution exr:uncp-donoho-equality
$S = \operatorname{supp} f$ ve $T = \operatorname{supp} \hat f$ olsun. $0 \in S$ ve $0 \in T$ olacak biçimde $f$'yi öteleyin ve modüle edin. @eq:uncp-donoho-stark içindeki eşitlik, ispatın iki sınırında da eşitliği zorunlu kılar, dolayısıyla şu geçerlidir:
$$ \max |f| = |T| \max |\hat f| , \qquad \max |\hat f| = \tfrac1N |S| \max |f| . $$
İkinci eşitlik bir $k$'de sağlanır, dolayısıyla $j \in S$ olan bütün $|f(j)|$ terimleri $\max |f|$'ye eşittir. O zaman her $j \in S$ için $|\sum_{k \in T} \hat f(k) e^{2\pi i jk/N}| = |T| \max |\hat f|$ olur. Demek ki her $j \in S$ için bu toplamın bütün terimleri eşittir. $j = 0$ için bu, $\hat f$'nin $T$ üzerinde bir $c$ sabiti olduğunu söyler. $j \in S$ için $k = 0$ ile karşılaştırma, her $k \in T$ için $e^{2\pi i jk/N} = 1$ verir. Demek ki $j \in S$ için $f(j) = c|T|$'dir ve $f$, $\mathbf{1}_S$'nin bir katıdır.

$H = \{0, d, \dots, N - d\}$, $S$'nin ürettiği alt grup olsun. O zaman her $k \in T$ için $dk$, $N$ ile bölünür, dolayısıyla $|T| \le d$'dir. $|S| \le |H| = \frac Nd$ ve $|S| |T| = N$ ile $S = H$ elde ederiz.
:::

::: solution exr:uncp-benedicks
$P = \{f \ne 0\}$ ve $Q = \{\hat f \ne 0\}$ olsun. 1\. madde için, büyük bir $s$ ile $f(x)$ yerine $f(sx)$ koyun. $P$'nin ölçüsü $s$'ye bölünür, $Q$'nunki ise sonlu kalır.

2\. madde için $\int_0^1 \sum_k \mathbf{1}_Q(\xi + k) \, d\xi = m(Q) < \infty$'dur. Demek ki hemen her $\xi$ için yalnızca sonlu sayıda $k$ için $\hat f(\xi + k) \ne 0$ olur. Böyle bir $\xi$ sabitleyin. $f(x) e^{-2\pi i x \xi}$ fonksiyonunun dönüşümü $\hat f(\cdot + \xi)$'dir. @prop:psum-periodization-coefficients gereğince bunun $p$ periyodikleştirmesi $[0, 1]$ üzerinde integrallenebilirdir ve Fourier katsayıları $\hat f(\xi + k)$'dir. Demek ki Fourier katsayılarının tekliği gereğince $p$, hemen her yerde bir trigonometrik polinomdur. Bir $k$ için $x + k \in P$ olan $x \in [0, 1)$'lerin kümesinin ölçüsü en çok $m(P) < 1$'dir ve bu kümenin dışında $p = 0$'dır. $0$ olmayan bir trigonometrik polinomun $[0, 1)$'de sonlu sayıda sıfırı vardır. Demek ki $p = 0$ ve her $k$ için $\hat f(\xi + k) = 0$'dır. Bu, hemen her $\xi$ için geçerlidir, dolayısıyla $\hat f = 0$ ve hemen her yerde $f = 0$'dır (@cor:ftr-injective).
:::

::: solution exr:uncp-bernstein
$[-M, M]$ dışında $\hat f = 0$ ise hemen her yerde $|\xi^k \hat f| \le M^k |\hat f|$'dir ve sınır çıkar. Tersine, $\delta > 0$ için şu geçerlidir:
$$ \int_{|\xi| \ge M + \delta} |\hat f(\xi)|^2 \, d\xi \le \frac{\lVert \xi^k \hat f \rVert^2}{(M + \delta)^{2k}} \le \Big( \frac{M}{M + \delta} \Big)^{2k} \lVert f \rVert^2 \to 0 \qquad (k \to \infty) . $$
Demek ki her $\delta > 0$ için, $|\xi| \ge M + \delta$ iken hemen her yerde $\hat f = 0$'dır. @lem:uncp-derivative lemmasını tekrar tekrar uygulayarak, koşulun $f$'nin $L^2(\mathbb{R})$'de her mertebeden türevleri olduğunu ve $\lVert f^{(k)} \rVert \le (2\pi M)^k \lVert f \rVert$ olduğunu söylediğini görürüz.
:::

::: solution exr:uncp-half-plane
$\varepsilon > 0$ ve üst yarı düzlemde $G(z) = F(z) e^{i(\tau + \varepsilon) z}$ olsun. $\mathbb{R}$ üzerinde $|G| \le 1$'dir. $y \ge 0$ olmak üzere $iy$'de @eq:uncp-type, $|G(iy)| \le K_\varepsilon e^{(\tau + \varepsilon) y} e^{-(\tau + \varepsilon) y} = K_\varepsilon$ verir. Ayrıca $|G(z)| \le K_\varepsilon e^{(\tau + \varepsilon)|z|}$'dir ve $1 < 2$'dir. Demek ki $\theta = \frac\pi2$ ile @prop:uncp-phragmen-lindelof, $G$'nin birinci çeyrek düzlemde, aynı biçimde ikincide de, sınırlı olduğunu gösterir. Şimdi onu $\theta = \pi$ ve $\rho = 0$ ile yarı düzlemde uygulayın. Bu $|G| \le 1$ verir, dolayısıyla $y \ge 0$ için $|F(x + iy)| \le e^{(\tau + \varepsilon) y}$ olur. $\varepsilon \to 0$ alın. $y < 0$ için $\overline{F(\bar z)}$'yi kullanın.
:::

::: hint exr:uncp-hardy-polynomial
@eq:uncp-hardy-entire içindeki gibi $|F(\xi + i\eta)| \le K' (1 + |\eta|)^m e^{\pi \eta^2}$'dir. Birinci çeyrek düzlemde $|z + i| \ge \frac{1 + |z|}{\sqrt2}$'dir. @thm:uncp-hardy teoreminin akıl yürütmesini orada $e^{\pi z^2} F(z) (z + i)^{-m}$'ye, öbür çeyrek düzlemlerde ise benzer bölümlere uygulayın. Demek ki $e^{\pi z^2} F(z)$, polinom hızıyla büyüyen bir tam fonksiyon, yani derecesi en çok $m$ olan bir polinomdur (@prop:cif-polynomial-growth). Sonra dönüşümü ters çevirin.
:::

::: hint exr:uncp-half-line
$(-\infty, 0)$ üzerinde $\hat f = 0$ ise $F(z) = \int_0^\infty \hat f(\xi) e^{2\pi i z \xi} \, d\xi$ alın ve her $\operatorname{Im} z = y$ doğrusu üzerinde Plancherel teoremini kullanın. Tersine, $F_y(x) = F(x + iy)$ olsun. $F(z) e^{-2\pi i z \xi}$'nin, kenarları $y$ ve $y'$ olan bir dikdörtgenin çevresi boyunca integralini alın. $|F|^2$, bunların arasındaki şerit üzerinde integrallenebilir olduğundan, düşey kenarlar bir dikdörtgenler dizisi boyunca $0$'a yakınsar. Bu, hemen her $\xi$ için $\hat F_{y'}(\xi) = e^{-2\pi (y' - y)\xi} \hat F_y(\xi)$ verir. $y \to 0$, sonra $y' \to \infty$ alın. $\lVert F_{y'} \rVert$ üzerindeki sınır, $(-\infty, 0)$ üzerinde $\hat f$ hakkında ne söyler?
:::

::: solution exr:uncp-compute
$R = 20$ ve $N = 10^5$ ile çarpımlar $0.0795775$, $0.1125395$, $0.087173$ ve $0.238732$'dir. Sınıra oranları $1$, $\sqrt2$, $\sqrt{6/5} = 1.0954$ ve $3$'tür. Sonuncusu @exr:uncp-hermite-spread alıştırmasının $n = 1$ durumudur.
:::

::: solution exr:uncp-lean
Mathlib'de bu, `fourier_gaussian_pi` olarak vardır. `0 < b.re` koşulu fonksiyonu integrallenebilir yapar ve $b^{1/2}$ esas köktür.

```lean
import Mathlib.Analysis.SpecialFunctions.Gaussian.FourierTransform

open Complex Real FourierTransform

example {b : ℂ} (hb : 0 < b.re) :
    (𝓕 fun x : ℝ => cexp (-π * b * x ^ 2)) =
      fun ξ : ℝ => 1 / b ^ (1 / 2 : ℂ) * cexp (-π / b * ξ ^ 2) :=
  fourier_gaussian_pi hb
```
:::
