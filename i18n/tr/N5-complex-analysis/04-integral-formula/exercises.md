---
title: Alıştırmalar
source: content/N5-complex-analysis/04-integral-formula/exercises.md
source_hash: "d56c2c65"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cif-integrals {level=1}
Çemberler saat yönünün tersine dolanılarak her integrali hesaplayın.

1. $\oint_{|\zeta| = 2} \frac{\zeta e^\zeta}{\zeta - 1} \, d\zeta$.
2. $\oint_{|\zeta| = 1} \frac{\sin \zeta}{\zeta^4} \, d\zeta$.
3. $\oint_{|\zeta| = 3} \frac{d\zeta}{(\zeta - 1)(\zeta - 2)}$ ve $\oint_{|\zeta| = 3/2} \frac{d\zeta}{(\zeta - 1)(\zeta - 2)}$.
:::

::: exercise exr:cif-radii {level=1}
Katsayıları hesaplamadan, her fonksiyonun verilen nokta çevresindeki Taylor serisinin yakınsaklık yarıçapını bulun.

1. $\tan z$, $0$ noktası çevresinde.
2. $1/(1 + z + z^2)$, $1$ noktası çevresinde.
3. $1/(z^2 + 4)$, $1 + i$ noktası çevresinde.
:::

::: exercise exr:cif-estimates-examples {level=1}
1. $f$ tam fonksiyon olsun ve $|z| = 2$ çemberi üzerinde $|f(z)| \le 10$ olsun. $|f'''(0)|$ için bir sınır bulun.
2. $f$ tam fonksiyon olsun ve her $z$ için $|f(z)| \le e^{|z|}$ olsun. Her $n \ge 1$ için $|f^{(n)}(0)| \le n! \, e^n / n^n$ olduğunu gösterin.
:::

::: exercise exr:cif-growth {level=2}
$f$ tam fonksiyon olsun ve her $z$ için $|f(z)| \le 1 + |z|^{3/2}$ olsun. Bazı $a$ ve $b$ sabitleri için $f(z) = a + bz$ olduğunu ve $|a| \le 1$ olduğunu gösterin.
:::

::: exercise exr:cif-uniqueness {level=2}
Aşağıdaki özelliğe sahip, $\mathbb{D}$ üzerinde holomorf bir $f$ fonksiyonunun olup olmadığına karar verin ve böyle bütün fonksiyonları bulun.

1. Her $n \ge 2$ için $f(1/n) = 1/n^2$.
2. Her $n \ge 2$ için $f(1/(2n)) = f(1/(2n - 1)) = 1/n$.
3. Her $n \ge 2$ için $|f(1/n)| \le e^{-n}$.
:::

::: exercise exr:cif-max-disc {level=2}
$f(z) = z^2 - 1$ ve $f(z) = e^{z^2}$ için, kapalı birim disk üzerinde $|f|$ fonksiyonunun maksimumunu ve minimumunu, ayrıca bunların alındığı noktaları bulun.
:::

::: exercise exr:cif-series {level=2}
$S = \{ z : |\operatorname{Im} z| < \ln 2 \}$ olsun. $F(z) = \sum_{n = 1}^{\infty} 2^{-n} \sin(nz)$ fonksiyonunun $S$ üzerinde holomorf olduğunu gösterin ve $F'$ fonksiyonunu bir seri olarak yazın. İpucu: $|\sin(x + iy)| \le \cosh y \le e^{|y|}$.
:::

::: exercise exr:cif-zeta-series {level=2}
$n \ge 1$ ve $z \in \mathbb{C}$ için $n^{-z} = e^{-z \ln n}$ olsun. $\zeta(z) = \sum_{n \ge 1} n^{-z}$ fonksiyonunun $\operatorname{Re} z > 1$ yarı düzleminde holomorf olduğunu ve orada $\zeta'(z) = -\sum_{n \ge 2} (\ln n) \, n^{-z}$ olduğunu gösterin.
:::

::: exercise exr:cif-real-part-bounded {level=2}
1. $f$ tam fonksiyon olsun ve her $z$ için $\operatorname{Re} f(z) \le 0$ olsun. $f$'nin sabit olduğunu gösterin.
2. $f$ tam fonksiyon olsun ve bir $D(w, \delta)$ diski $f$'nin hiçbir değerini içermesin. $f$'nin sabit olduğunu gösterin.
:::

::: exercise exr:cif-periodic {level=2}
$f$ tam fonksiyon olsun ve her $z$ için $f(z + 1) = f(z)$ ve $f(z + i) = f(z)$ olsun. $f$'nin sabit olduğunu gösterin. Bölüm 13, kutupları olabilen ve iki periyodu bulunan fonksiyonları inceler.
:::

::: exercise exr:cif-coefficients-compute {level=2 compute=true}
$f(z) = 1/(1 - z - z^2)$ fonksiyonunun Taylor katsayıları $a_n = F_{n + 1}$ ile verilir. Bunlar $1, 1, 2, 3, 5, \dots$ Fibonacci sayılarıdır. Kutupları $(-1 \pm \sqrt 5)/2$ noktalarıdır.

1. @alg:cif-coefficients içindeki Go fonksiyonunu $a = 0$ ile kullanarak $r = 0.3$, $0.5$ ve $0.6$ için, $N = 32$, $64$ ve $128$ ile $a_{10}$ ve $a_{20}$ değerlerini hesaplayın. Sonuçları $F_{11} = 89$ ve $F_{21} = 10946$ ile karşılaştırın.
2. @eq:cif-aliasing eşitliğinden yararlanarak, bağıl hatanın $a_{10}$ ve $a_{20}$ için neden hemen hemen aynı olduğunu ve neden $\varphi = (1 + \sqrt 5)/2$ olmak üzere yaklaşık $(r \varphi)^N$ olduğunu açıklayın.
:::

::: exercise exr:cif-lean {level=2 lean=true}
Liouville teoremini Lean'de Mathlib ile ispatlayın: her $z$ için $\|f(z)\| \le M$ olan bir $f \colon \mathbb{C} \to \mathbb{C}$ tam fonksiyonu sabittir. Sonra, derecesi pozitif olan karmaşık bir polinom için cebirin temel teoremini yazın ve onu Mathlib'deki `Complex.exists_root` lemmasıyla ispatlayın.
:::

::: lean exr:cif-lean
:::

::: exercise exr:cif-mean-square {level=3}
$f(z) = \sum_n a_n z^n$, $D(0, R)$ üzerinde holomorf olsun ve $0 < r < R$ olsun.

1. Gutzmer formülünü ispatlayın: $\frac{1}{2\pi} \int_0^{2\pi} |f(r e^{it})|^2 \, dt = \sum_{n = 0}^{\infty} |a_n|^2 r^{2n}$.
2. Buradan $|a_n| r^n \le \max_{C(0, r)} |f|$ eşitsizliğini çıkarın. Bu, @thm:cif-estimates için ikinci bir ispattır.
3. Buradan maksimum modül ilkesini çıkarın: her $|z| < R$ için $|f(0)| \ge |f(z)|$ ise $f$ sabittir.
:::

::: exercise exr:cif-poisson {level=3}
$f$, kapalı birim diskin bir komşuluğunda holomorf olsun ve $|z| < 1$ olsun. Şu eşitliği gösterin:
$$ f(z) = \frac{1}{2\pi} \int_0^{2\pi} f(e^{it}) \, \frac{1 - |z|^2}{|e^{it} - z|^2} \, dt . $$
İpucu: Cauchy formülüne $f(\zeta) \bar z/(1 - \bar z \zeta)$ fonksiyonunun değeri $0$ olan integralini ekleyin. Bölüm 8 bu formülü harmonik fonksiyonlar için kullanır.
:::

::: exercise exr:cif-real-on-real {level=3}
$f$ tam fonksiyon olsun ve gerçek eksen üzerinde gerçek değerler alsın. Her $z$ için $f(\bar z) = \overline{f(z)}$ olduğunu ve $f$'nin her gerçek noktadaki Taylor katsayılarının gerçek olduğunu gösterin.
:::

::: exercise exr:cif-polynomial-bound {level=3}
$p$, derecesi $n$ olan bir polinom olsun ve $|z| = 1$ çemberi üzerinde $|p(z)| \le M$ olsun. $|z| \ge 1$ için $|p(z)| \le M |z|^n$ olduğunu gösterin. İpucu: maksimum modül ilkesini $z^n p(1/z)$ fonksiyonuna uygulayın.
:::

::: exercise exr:cif-general-derivatives {level=3}
$U$ ve $\Gamma$, @thm:cif-general-formula içindeki gibi olsun ve $f$, $U$ üzerinde holomorf olsun. $z \in U \setminus \Gamma^*$ ve $k \ge 0$ için şu eşitliği gösterin:
$$ n(\Gamma, z) f^{(k)}(z) = \frac{k!}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{(\zeta - z)^{k + 1}} \, d\zeta . $$
:::

::: exercise exr:cif-dixon-lemma {level=4 source=dixon1971}
$U$, $\Gamma$, $f$ ve $g$, @thm:cif-general-formula ispatındaki gibi olsun ve $h(z) = \frac{1}{2\pi i} \oint_\Gamma g(\zeta, z) \, d\zeta$ olsun.

1. $U$ içindeki her kompakt $K$ için $g$'nin $\Gamma^* \times K$ üzerinde düzgün sürekli olduğunu gösterin ve $h$'nin sürekli olduğunu çıkarın.
2. $\Gamma$ üzerindeki integrallerle $U$ içindeki bir üçgenin sınırı üzerindeki integrallerin sırasını değiştirin ve @prop:cif-integral-holomorphic kullanmadan $h$'nin holomorf olduğunu çıkarın.
3. @thm:cif-general-formula teoreminin karşıtını gösterin: $U$ üzerinde holomorf her $f$ için $\oint_\Gamma f = 0$ ise, $a \notin U$ olan her $a$ için $n(\Gamma, a) = 0$ olur.
:::
