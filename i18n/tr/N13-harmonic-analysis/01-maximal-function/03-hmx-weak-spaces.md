---
title: "Bir fonksiyon ne kadar büyüktür?"
source: content/N13-harmonic-analysis/01-maximal-function/03-hmx-weak-spaces.md
source_hash: "0e939a34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $Mf$'nin bir yüksekliğin üstünde olduğu kümenin ölçüsünü, yüksekliğin bir fonksiyonu olarak ele alıyoruz.

::: definition def:hmx-distribution (Dağılım fonksiyonu)
$\mu$, $X$ üzerinde bir ölçü ve $f$, $X$ üzerinde gerçek, sonsuz ya da karmaşık değerli ölçülebilir bir fonksiyon olsun. Şu fonksiyona, $f$ gibi **ölçülebilir bir fonksiyonun dağılım fonksiyonu** (distribution function of a measurable function) denir:
$$ d_f(\alpha) = \mu\{x \in X : |f(x)| > \alpha\} , \qquad \alpha > 0 . $$ {#eq:hmx-distribution}
:::

::: lean def:hmx-distribution
:::

$d_f$ fonksiyonunun değerleri $[0, \infty]$'dadır. Azalandır ve $\{|f| > \alpha + \frac1i\}$ kümeleri büyüyerek $\{|f| > \alpha\}$'yı doldurduğundan sağdan süreklidir. $d_f$ cinsinden, σ-sonlu bir ölçü için @eq:hmx-layer-cake formülü şudur:
$$ \int |f|^p \, d\mu = p \int_0^\infty \alpha^{p-1} d_f(\alpha) \, d\alpha \qquad (0 < p < \infty) . $$ {#eq:hmx-power}
Demek ki $d_f$ her $\lVert f \rVert_p$ normunu belirler. $p = 1$ için bu, $|f|$'nin grafiğinin altındaki alanın $d_f$'nin grafiğinin altındaki alan olduğunu söyler. @fig:hmx-distribution bunu bir basamak fonksiyonu için gösterir.

::: figure fig:hmx-distribution {fig=n13-hmx-distribution width=0.95}
Sol: doğru üzerinde, değerleri $1$, $3$, $2$ ve basamaklarının uzunlukları $2$, $1$, $1.5$ olan bir $f$ basamak fonksiyonu. Sağ: değerleri $4.5$, $2.5$ ve $1$ olan dağılım fonksiyonu. İki alan da $8$'dir. Koyu parça $1$'den $2$'ye kadar olan yüksekliklere aittir ve alanı iki resimde de $2.5$'tir.
:::

$|f| \le |g|$ ise $d_f \le d_g$'dir. Toplamlar için, $|f + g| > \alpha + \beta$ yalnızca $|f| > \alpha$ ya da $|g| > \beta$ olan yerde olanaklıdır, dolayısıyla
$$ d_{f + g}(\alpha + \beta) \le d_f(\alpha) + d_g(\beta) . $$ {#eq:hmx-distribution-sum}
[[markov-inequality-measure|Markov eşitsizliği]] gereğince $d_f(\alpha) \le \alpha^{-p} \lVert f \rVert_p^p$'dir. Sağda herhangi bir sabitle böyle bir eşitsizliği sağlayan fonksiyonlar bir uzay oluşturur.

::: definition def:hmx-weak-lp (Zayıf $L^p$)
$0 < p < \infty$ olsun. $L^{p,\infty}(\mu)$ ile gösterilen **zayıf $L^p$ uzayı** (weak $L^p$ space), hemen her yerde eşitlik farkıyla, şunu sağlayan ölçülebilir $f$ fonksiyonlarının kümesidir:
$$ \lVert f \rVert_{p,\infty} = \sup_{\alpha > 0} \alpha \, d_f(\alpha)^{1/p} < \infty . $$ {#eq:hmx-weak-norm}
$L^{\infty,\infty} = L^\infty$ koyarız.
:::

::: lean def:hmx-weak-lp
:::

Demek ki $\lVert f \rVert_{p,\infty} \le \lVert f \rVert_p$'dir ve $L^p$, zayıf $L^p$'nin bir alt uzayıdır. Hardy ve Littlewood eşitsizliği $\lVert Mf \rVert_{1,\infty} \le 3^n \lVert f \rVert_1$ olduğunu söyler.

$\mathbb{R}^n$ üzerinde $f(x) = |x|^{-n}$ olsun. O zaman $|f| > \alpha$ olması, tam olarak merkezi çıkarılmış $\alpha^{-1/n}$ yarıçaplı yuvar üzerinde geçerlidir, dolayısıyla $d_f(\alpha) = \omega_n / \alpha$ ve $\lVert f \rVert_{1,\infty} = \omega_n$'dir. Ama $f$ hiçbir $L^p$'de değildir: $|x|^{-np}$'nin integrali $p \ge 1$ için $0$'ın yakınında, $p \le 1$ için $0$'dan uzakta sonsuzdur (@prop:cvar-power-integrable). Aynı biçimde $|x|^{-n/p}$, $\lVert \, |x|^{-n/p} \rVert_{p,\infty} = \omega_n^{1/p}$ ile zayıf $L^p$'dedir ve hiçbir $L^q$'da değildir.

::: pitfall
$\lVert f \rVert_{p,\infty}$ sayısı, onu bir norm gibi yazsak da, bir norm değildir. $(0, 1)$ üzerinde $f(x) = \frac1x$ ve $g(x) = \frac{1}{1 - x}$ olsun. İkisinin de zayıf $L^1$ sayısı $1$'dir. Ama bütün aralık üzerinde $f + g = \frac{1}{x(1 - x)} \ge 4$'tür, dolayısıyla $\lVert f + g \rVert_{1,\infty} \ge 4 > 1 + 1$'dir.
:::

$p \ge 1$ için, $\beta = \alpha$ ile @eq:hmx-distribution-sum gereğince, $2$ çarpanlı bir üçgen eşitsizliği vardır. $p > 1$ için, @exr:hmx-weak-complete gereğince, büyüklüğü bununla karşılaştırılabilir olan bir norm da vardır.

## Zayıf bir sınır, daha aşağıda güçlü sınırlar verir

::: proposition prop:hmx-kolmogorov (Kolmogorov eşitsizliği) {lean="none: this library has the weak Lp spaces, but not this inequality"}
$0 < q < p < \infty$ olsun, $f \in L^{p,\infty}(\mu)$ olsun ve $E$, $\mu(E) < \infty$ olan ölçülebilir bir küme olsun. O zaman
$$ \int_E |f|^q \, d\mu \le \frac{p}{p - q} \, \mu(E)^{1 - q/p} \, \lVert f \rVert_{p,\infty}^q . $$ {#eq:hmx-kolmogorov}
:::

İspat @exr:hmx-kolmogorov alıştırmasıdır. @eq:hmx-power eşitliğinde $E \cap \{|f| > \alpha\}$'nın ölçüsü için iki sınır, yani $\mu(E)$ ve $\lVert f \rVert_{p,\infty}^p \alpha^{-p}$ kullanır ve eşit oldukları yerde birinden ötekine geçer. Sabit, olabilecek en iyisidir: $f = |x|^{-n/p}$ ve $E = B_1(0)$ için iki taraf da $\frac{p}{p - q} \omega_n$'dir.

$f \in L^1(\mathbb{R}^n)$ ve $0 < q < 1$ için $\int_E (Mf)^q \, dx \le \frac{1}{1 - q} |E|^{1-q} (3^n \lVert f \rVert_1)^q$ olduğu çıkar. Demek ki $Mf$ genel olarak integrallenebilir değildir, ama bu sınır gereğince $q < 1$ olan her $(Mf)^q$ kuvveti her sınırlı küme üzerinde integrallenebilirdir. Bölüm 9 bu kuvvetlerden ağırlıklar yapar.

## Operatörler

$T$, $L^p(\mu)$'nün fonksiyonlarını, $\nu$ ölçülü bir ölçü uzayı üzerindeki ölçülebilir fonksiyonlara götüren bir operatör olsun. Bütün $f \in L^p(\mu)$'ler için $\lVert Tf \rVert_{L^q(\nu)} \le C \lVert f \rVert_{L^p(\mu)}$ olan bir $C$ sabiti varsa $T$, $(p, q)$ üsleriyle **güçlü tip**lidir (strong type); bu, solda $\lVert Tf \rVert_{q,\infty}$ ile geçerliyse $T$ zayıf $(p, q)$ tiplidir. Güçlü $(p, q)$ tipi, aynı sabitle zayıf $(p, q)$ tipini gerektirir. Bu sözlerle söylersek, $M$ ve her $M_d^\mu$, $1 < p \le \infty$ için güçlü $(p, p)$ tipli ve zayıf $(1, 1)$ tiplidir; $M$ ise güçlü $(1, 1)$ tipli değildir.

@thm:hmx-dyadic teoreminin 2. maddesi, zayıf sınırın $\{M_d^\mu f > \alpha\}$ üzerindeki integralle olan keskin biçiminden geldi. N6 yalnızca $p = 1$'deki zayıf sınırı ve $p = \infty$'daki aşikâr sınırı kullandı ve $f$'yi bir yükseklikte kesti. Bölüm 2 bunu herhangi iki üs için yapar.

::: check chk:hmx-weak-spaces
1. $(0, \infty)$ üzerinde $f(x) = e^{-x}$ için $d_f$'yi bulun ve $p = 1$ için @eq:hmx-power eşitliğini kontrol edin.
2. $c > 0$ ve $0 < \mu(E) < \infty$ ile $f = c \, 1_E$ olsun. $\lVert f \rVert_{p,\infty}$'yi $\lVert f \rVert_p$ ile karşılaştırın.
3. $(0, \frac12)$ üzerinde $\frac{1}{x \, |\log x|}$ fonksiyonu zayıf $L^1$'de midir? $L^1$'de midir?
:::
