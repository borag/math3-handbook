---
title: Alıştırmalar
source: content/N5-complex-analysis/07-argument-principle/exercises.md
source_hash: "61c7b5d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:argp-rouche-polynomials {level=1}
$z^4 - 5z + 1$ ve $z^6 + 4z^2 - 1$ için birim diskteki ve $1 < |z| < 2$ dairesel halkasındaki sıfırların sayısını bulun.
:::

::: exercise exr:argp-index-picture {level=1}
$f(z) = (z - 1/2)(z + 2i/5)(z - 9/5)$ olsun, yani @fig:argp-count içindeki fonksiyon. $f(z) = w$ denkleminin birim diskte kaç çözümü olduğunu $w = 2$, $w = -0.3$ ve $w = 4$ için şekilden okuyun.
:::

::: exercise exr:argp-residues {level=1}
$f(z) = \frac{(z - 1)^2 (z + i)}{(z^2 + 1)^3}$, $f(z) = \frac{\sin z}{z^3}$ ve $f(z) = \cos(\pi z)$ için $f'/f$ fonksiyonunun kutuplarını ve rezidülerini bulun.
:::

::: exercise exr:argp-quintic {level=2}
$z^5 + 15z + 1$ polinomunun $|z| < 1/2$ içinde bir, $3/2 < |z| < 2$ içinde dört sıfırı olduğunu gösterin.
:::

::: exercise exr:argp-exp-power {level=2}
$n \ge 1$ olsun. $e^{z} = 3 z^n$ denkleminin birim diskte $n$ çözümü olduğunu ve bunların basit olduğunu gösterin.
:::

::: exercise exr:argp-injective-entire {level=2}
$f$, birebir olan bir tam fonksiyon olsun.

1. @thm:argp-open-mapping teoremini kullanarak $f(1/z)$ fonksiyonunun $0$ noktasında esaslı tekil noktası olmadığını gösterin. İpucu: $\mathbb{D}$ ile $\{ |z| > 1 \}$ kümelerinin görüntülerini karşılaştırın ve @thm:laur-casorati-weierstrass teoremini kullanın.
2. $f$ fonksiyonunun bir polinom olduğunu, @prop:argp-univalent-derivative önermesiyle de $f(z) = az + b$ ve $a \ne 0$ olduğunu çıkarın.
:::

::: exercise exr:argp-open-z2 {level=2}
1. $z \mapsto z^2$ dönüşümünün $D(0, r)$ diskini $D(0, r^2)$ üzerine, $\{ |z| < 1, \operatorname{Re} z > 0 \}$ yarım diskini de birim diskten $(-1, 0]$ yarım doğrusu çıkarılarak elde edilen kümenin üzerine gönderdiğini doğrudan gösterin.
2. $a \ne 0$ ve $0 < r \le |a|$ olsun. $D(a, r)$ diskinin görüntüsünün $D(a^2, r(2|a| - r))$ diskini içerdiğini gösterin.
3. $x \mapsto x^2$ dönüşümünün $\mathbb{R}$'den $\mathbb{R}$'ye açık bir dönüşüm olmadığını gösterin. @thm:argp-open-mapping teoreminin ispatındaki hangi adımın gerçek sayılarda karşılığı yoktur?
:::

::: exercise exr:argp-stable-cubic {level=2}
@thm:argp-routh-hurwitz teoremiyle hangi polinomların kararlı olduğuna karar verin: $z^3 + 4z^2 + 5z + 2$, $z^3 + z^2 + 4z + 30$ ve $z^4 + 2z^3 + 3z^2 + 2z + 1$. İkincisi için @prop:argp-imaginary-axis önermesindeki $L$ ve $R$ değerlerini $p(iy)$ fonksiyonunun argümanındaki değişimden bulun.
:::

::: exercise exr:argp-one-root {level=2}
$\lambda > 1$ olsun. $z e^{\lambda - z} = 1$ denkleminin birim diskte tek bir çözümü olduğunu ve bu çözümün gerçek ve pozitif olduğunu gösterin.
:::

::: exercise exr:argp-principle-direct {level=3}
@eq:argp-inside eşitliğini, $\gamma = C(c, r)$ çemberi için rezidü teoremini kullanmadan ispatlayın. $r' > r$ olmak üzere $D(c, r')$ diskinde holomorf ve sıfırsız bir $g$ ile $f = g \prod_j (z - a_j) / \prod_k (z - b_k)$ yazın ve @eq:argp-log-rules ile @thm:cint-cauchy-disc teoremini kullanın.
:::

::: exercise exr:argp-rouche-symmetric {level=3}
$f$, $g$, $U$ ve $\Gamma$, @thm:argp-rouche teoremindeki gibi olsun, ancak yalnızca şunu varsayın:
$$ |f(z) - g(z)| < |f(z)| + |g(z)| \qquad \text{şu değerlerin her biri için: } z \in \Gamma^* . $$
@thm:argp-rouche teoreminin sonucunun yine geçerli olduğunu gösterin. İpucu: $g/f$ fonksiyonunun $\Gamma^*$ üzerinde $(-\infty, 0]$ içinden hiçbir değer almadığını gösterin ve logaritmanın esas dalını kullanın.
:::

::: exercise exr:argp-open-minimum {level=3}
@thm:argp-open-mapping teoremini argüman ilkesini kullanmadan ispatlayın. $f$, $\bar D(a, r)$ çevresinde holomorf ve sabit olmayan bir fonksiyon olsun, $C(a, r)$ üzerinde $f(z) \ne f(a)$ olsun ve $\delta = \frac12 \min_{C(a, r)} |f - f(a)|$ alın. $|w - f(a)| < \delta$ için @cor:cif-minimum-modulus sonucunu $D(a, r)$ üzerinde $f - w$ fonksiyonuna uygulayarak $f - w$ fonksiyonunun $D(a, r)$ içinde bir sıfırı olduğunu gösterin.
:::

::: exercise exr:argp-hurwitz-integral {level=3}
@thm:argp-hurwitz teoreminin 1. maddesini Rouché teoremini kullanmadan ispatlayın. @thm:cif-weierstrass teoremiyle $C(a, r)$ üzerinde $f_n'/f_n \to f'/f$ yakınsamasının düzgün olduğunu gösterin ve $\frac{1}{2\pi i} \oint_{C(a, r)} f_n'/f_n \, dz$ tam sayılarının $f$ fonksiyonunun sıfırlarının sayısına yakınsadığını çıkarın.
:::

::: exercise exr:argp-szego {level=4 source=szego1924}
$s_n(w) = \sum_{k = 0}^{n} w^k/k!$ olsun.

1. $|z| > 1$ olsun. $n \to \infty$ iken $|z| > 1$ içinde yerel düzgün olarak $\frac{n!}{(nz)^n} s_n(nz) \to \frac{1}{1 - 1/z}$ olduğunu gösterin. İpucu: toplamı son terimden başlayarak yazın ve baskın yakınsaklık teoremini kullanın.
2. $|z| < 1$ olsun. $|z| < 1$ içinde yerel düzgün olarak $\frac{n!}{(nz)^n} \big( e^{nz} - s_n(nz) \big) \to \frac{z}{1 - z}$ olduğunu gösterin.
3. Stirling formülünü kullanarak $\big| (nz)^n / (n! \, e^{nz}) \big|^{1/n} \to |z e^{1 - z}|$ olduğunu gösterin.
4. $K$, $|z| = 1$ çemberini ve $|z e^{1 - z}| = 1$, $|z| \le 1$ eğrisini kesmeyen kompakt bir küme olsun. Yeterince büyük $n$ için $s_n(nz)$ fonksiyonunun $K$ içinde sıfırı olmadığını çıkarın.
:::

::: exercise exr:argp-delves-lyness {level=4 source=delveslyness1967}
$f$, $D(0, R)$ üzerinde holomorf olsun. $D(0, r)$ içinde $a_1, \dots, a_m$ sıfırları bulunsun, $C(0, r)$ üzerinde sıfırı olmasın ve $r < \rho \le R$ olmak üzere $D(0, \rho)$ içinde başka sıfırı olmasın.

1. $\omega = e^{2\pi i/N}$ ve $|a| < r$ olsun. $0 \le p < N$ için $\frac{1}{N} \sum_{k = 0}^{N - 1} \frac{(r\omega^k)^{p + 1}}{r\omega^k - a} = \frac{a^p}{1 - (a/r)^N}$ olduğunu gösterin.
2. $z^{p} f'/f = \sum_j z^p/(z - a_j) + z^p h(z)$ yazın; burada $h$, $D(0, \rho)$ üzerinde holomorftur. 1. maddeyi ve @prop:cif-trapezoid-error önermesini kullanarak @eq:argp-trapezoid hatasının, her $\rho' < \rho$ için en çok bir sabit çarpı $\max_j (|a_j|/r)^{N} + (r/\rho')^{N}$ olduğunu gösterin.
3. $s_0$ birkaç birimden büyük olduğunda Delves ve Lyness'in diski neden böldüğünü ve çemberi neden bütün sıfırlardan uzak tuttuğunu açıklayın.
:::

::: exercise exr:argp-count-compute {level=2 compute=true}
$f(z) = e^{z} - 5z^2$ olsun. Modülü $20$'nin altında olan sıfırları $-0.3714$, $0.6053$, $4.7079$, $6.2633 \pm 8.1095 i$ ve $7.2119 \pm 14.8012 i$'dir.

1. @alg:argp-count algoritmasının Go fonksiyonunu kullanarak $f$ fonksiyonunun $|\operatorname{Re} z|, |\operatorname{Im} z| < h$ karelerindeki sıfırlarını $h = 1$, $5$, $8$ ve $9$ için sayın. Her kenarda başlangıç adımı olarak $n = 1$ ve $n = 4$ alın.
2. Fonksiyondan ikiye bölmeyi çıkarın ve $n = 1$, $2$, $4$ ve $8$ ile tekrarlayın.
3. Sonuçları @sec:argp-counting içindeki ikiye bölme kuralı üzerine yapılan açıklamayla yorumlayın.
:::

::: exercise exr:argp-lean {level=2 lean=true}
Sabit olmayan bir $f \colon \mathbb{C} \to \mathbb{C}$ tam fonksiyonunun görüntü kümesinin açık olduğunu Lean ve Mathlib ile ispatlayın. `Set.univ` üzerinde `AnalyticOnNhd.is_constant_or_isOpen` kullanın.
:::

::: lean exr:argp-lean
:::
