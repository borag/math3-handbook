---
title: Alıştırmalar
source: content/N5-complex-analysis/05-laurent/exercises.md
source_hash: "8cf01696"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:laur-annuli {level=1}
1. $\frac{1}{(z - 1)(z - 2)}$ fonksiyonunun Laurent serisini $|z| < 1$ üzerinde, $1 < |z| < 2$ üzerinde ve $|z| > 2$ üzerinde bulun.
2. $\frac{1}{z^2 (1 - z)}$ fonksiyonunun Laurent serisini $0 < |z| < 1$ üzerinde bulun.
:::

::: exercise exr:laur-types {level=1}
Tekil noktayı sınıflandırın ve kaldırılabilir olduğunda genişlemenin değerini verin.

1. $\frac{z^2 - 1}{z - 1}$ fonksiyonunun $1$ noktasında, $\frac{\sin z}{z^2}$ fonksiyonunun $0$ noktasında.
2. $z^2 \sin \frac1z$ ve $\cos \frac1z$ fonksiyonlarının $0$ noktasında.
3. $\frac{1}{e^z - 1} - \frac{1}{z}$ fonksiyonunun $0$ noktasında.
:::

::: exercise exr:laur-pole-orders {level=1}
Her kutbun mertebesini bulun.

1. $\frac{1}{(z^2 + 1)^2}$ fonksiyonunun $i$ noktasında, $\frac{z}{\sin^2 z}$ fonksiyonunun $0$ noktasında.
2. $\frac{1}{z (e^z - 1)}$ fonksiyonunun $0$ noktasında, $\frac{z - \pi}{\sin^2 z}$ fonksiyonunun $\pi$ noktasında.
:::

::: exercise exr:laur-principal-parts {level=1}
$\frac{e^z}{(z - 1)^2}$ fonksiyonunun $1$ noktasındaki, $\frac{1}{z \sin z}$ fonksiyonunun $0$ noktasındaki ve $\cot z$ fonksiyonunun bir $k$ tam sayısı için $k\pi$ noktasındaki esas kısmını bulun.
:::

::: exercise exr:laur-integrals {level=1}
İntegralleri hesaplamak için Laurent serilerini ve $n = -1$ ile @eq:laur-coefficients eşitliğini kullanın.

1. Her $k$ tam sayısı için $\oint_{C(0, 1)} z^k e^{1/z} \, dz$.
2. $\oint_{C(0, 2)} \frac{dz}{z (z - 1)}$ ve $\oint_{C(0, 1)} \cot z \, dz$.
:::

::: exercise exr:laur-bessel {level=2}
1. $z \ne 0$ üzerinde $e^{z + 1/z} = \sum_{n \in \mathbb{Z}} c_n z^n$ olduğunu ve $n \ge 0$ için $c_{-n} = c_n = \sum_{k \ge 0} \frac{1}{k! \, (n + k)!}$ olduğunu gösterin.
2. $c_n = \frac{1}{\pi} \int_0^{\pi} e^{2 \cos t} \cos nt \, dt$ olduğunu gösterin.
3. $c_0$ ve $c_1$ değerlerini altı ondalık basamakla hesaplayın.
:::

::: exercise exr:laur-bernoulli-numbers {level=2}
1. @prop:laur-bernoulli önermesindeki madde 2'den $B_6$ ve $B_8$ değerlerini hesaplayın.
2. $\tan z = \cot z - 2 \cot 2z$ olduğunu gösterin ve $|z| < \pi/2$ için $\tan z = z + \frac{z^3}{3} + \frac{2 z^5}{15} + \cdots$ olduğunu çıkarın.
3. $\tan z$ serisinin $0$ çevresindeki yakınsaklık yarıçapı nedir?
:::

::: exercise exr:laur-tan-cot {level=2}
1. $\cot z$ fonksiyonunun tekil noktalarının $k\pi$ noktalarındaki basit kutuplar olduğunu ve $c_{-1} = 1$ olduğunu gösterin.
2. $\tan z$ fonksiyonunun tekil noktalarının $\frac{\pi}{2} + k\pi$ noktalarındaki basit kutuplar olduğunu ve $c_{-1} = -1$ olduğunu gösterin.
3. $\pi \cot \pi z$ fonksiyonunun her tam sayıda $c_{-1} = 1$ olan bir basit kutba sahip olduğunu ve $\pi/\sin \pi z$ fonksiyonunun $n$ noktasında $c_{-1} = (-1)^n$ olduğunu gösterin.
:::

::: exercise exr:laur-infinity-types {level=2}
1. $\sin z$, $\frac{z}{z^2 + 1}$ ve bir $P$ polinomu için $P(1/z)$ fonksiyonlarının $\infty$ noktasındaki tekil noktasını sınıflandırın.
2. $f$, $\mathbb{C} \setminus \{0\}$ üzerinde holomorf olsun ve $0$ ile $\infty$ noktalarında kaldırılabilir tekil noktalara sahip olsun. $f$ fonksiyonunun sabit olduğunu gösterin.
3. $f$, $\mathbb{C} \setminus \{0\}$ üzerinde holomorf olsun ve $0$ ile $\infty$ noktalarında kutuplara sahip olsun. Bir $m$ ve $M$ için $f(z) = \sum_{n = -m}^{M} c_n z^n$ olduğunu gösterin.
:::

::: exercise exr:laur-laurent-proof {level=3}
Bu alıştırma, $f$ fonksiyonunu iki parçaya ayırarak @thm:laur-laurent teoremini ispatlar. $f$, $A(a; r, R)$ üzerinde holomorf olsun.

1. $|z - a| < \rho < R$ için $f_1(z) = \frac{1}{2\pi i} \oint_{C(a, \rho)} \frac{f(\zeta)}{\zeta - z} \, d\zeta$ alın. Değerin $\rho$'ya bağlı olmadığını ve $f_1$ fonksiyonunun $D(a, R)$ üzerinde holomorf olduğunu gösterin.
2. $r < \rho < |z - a|$ için $f_2(z) = -\frac{1}{2\pi i} \oint_{C(a, \rho)} \frac{f(\zeta)}{\zeta - z} \, d\zeta$ alın. $f_2$ fonksiyonunun $|z - a| > r$ üzerinde holomorf olduğunu ve $z \to \infty$ iken $0$'a yakınsadığını gösterin.
3. Dairesel halka üzerinde $f = f_1 + f_2$ olduğunu ve böyle bir fonksiyon çiftinin yalnızca bir tane olduğunu gösterin.
4. $f_1$ fonksiyonunu $z - a$ kuvvetlerine, $f_2$ fonksiyonunu $1/(z - a)$ kuvvetlerine açın.
:::

::: exercise exr:laur-riemann-proof {level=3}
$a$, $f$ fonksiyonunun bir yalıtılmış tekil noktası olsun ve $z \to a$ iken $(z - a) f(z) \to 0$ olsun.

1. $z \ne a$ için $h(z) = (z - a)^2 f(z)$ ve $h(a) = 0$ alın. $h$ fonksiyonunun $a$ noktasında karmaşık türevlenebilir olduğunu ve $h'(a) = 0$ olduğunu gösterin.
2. @thm:laur-riemann-removable teoremini Laurent serilerini kullanmadan, $h$ fonksiyonunun Taylor serisinden çıkarın.
3. Varsayımın “$(z - a) f(z)$, $a$ yakınında sınırlıdır” biçimine zayıflatılamayacağını bir örnekle gösterin.
:::

::: exercise exr:laur-cw-proof {level=3}
$f$ fonksiyonunun $a$ noktasında bir esaslı tekil noktası olsun.

1. Her $w \in \mathbb{C}$ için $z_n \to a$ ve $f(z_n) \to w$ olan noktaların bulunduğunu gösterin.
2. $f$ tam fonksiyon olsun ve polinom olmasın. Her $w \in \mathbb{C}$ için $|z_n| \to \infty$ ve $f(z_n) \to w$ olan $z_n$ noktalarının bulunduğunu gösterin.
3. $f^2$ fonksiyonunun $a$ noktasında bir esaslı tekil noktası olduğunu gösterin. Üç türün $|f|$ fonksiyonunun davranışıyla tanımını kullanın.
:::

::: exercise exr:laur-rational-proof {level=3}
1. @thm:laur-rational teoreminin ikinci bir ispatını verin. $a_j$, $f$ fonksiyonunun $\mathbb{C}$ içindeki kutupları olsun, mertebeleri $m_j$ olsun ve $Q(z) = \prod_j (z - a_j)^{m_j}$ alın. @thm:laur-entire-polynomial ile $Qf$ fonksiyonunun bir polinom olduğunu gösterin.
2. $f(1/w)$ fonksiyonunun $0$ noktasında mertebesi $m$ olan bir sıfırı varsa, $f$ fonksiyonunun $\infty$ noktasında mertebesi $m$ olan bir sıfırı olduğunu söyleyelim. $f$ rasyonel olsun ve sabit olmasın. $f$ fonksiyonunun $\hat{\mathbb{C}}$ üzerinde mertebeleriyle sayıldığında kutupları kadar sıfırı olduğunu gösterin.
3. $f$ fonksiyonunun her $w \in \hat{\mathbb{C}}$ değerini mertebeyle sayıldığında aynı sayıda kez aldığını çıkarın.
:::

::: exercise exr:laur-little-picard {level=4 source=picard1879}
Bölüm 11 şu olguyu ispatlar: sıfırı olmayan sonlu mertebeli bir tam fonksiyon, bir $p$ polinomu için $e^{p(z)}$ biçimindedir. Bunu, sonlu mertebeli $f$ tam fonksiyonları için Picard'ın küçük teoremini ispatlamakta kullanın. $f$, $a$ ve $b$ gibi iki farklı değeri almıyorsa $f$ sabittir.
:::

::: exercise exr:laur-largest-annulus {level=4 source=laurent1843}
$f$, $A(a; r, R)$ üzerinde holomorf olsun ve Laurent katsayıları $c_n$ olsun. $A(a; r^*, R^*)$, $f$ fonksiyonunun holomorf olarak genişlediği, $a$ merkezli en büyük dairesel halka olsun.

1. $1/R^* = \limsup_{n \to \infty} |c_n|^{1/n}$ ve $r^* = \limsup_{n \to \infty} |c_{-n}|^{1/n}$ olduğunu gösterin.
2. $r^* < \rho_1 < \rho_2 < R^*$ olan her $\rho_1$ ve $\rho_2$ için, $n \ge 0$ iken $|c_n| \le C \rho_2^{-n}$ ve $|c_{-n}| \le C \rho_1^{n}$ olacak şekilde bir $C$ bulunduğunu çıkarın.
3. $1/\sin z$ fonksiyonu için $0 < |z| < \pi$ üzerinde $r^*$ ve $R^*$ değerlerini bulun.
:::

::: exercise exr:laur-compute {level=2 compute=true}
1. `examples/N5/laurent` ile ya da kendi programınızla, $e^{z + 1/z}$ fonksiyonu için $|z| = 1$ çemberi üzerinde $N = 32$ alarak $c_{-3}, \dots, c_3$ değerlerini hesaplayın. Sonucu @exr:laur-bessel ile karşılaştırın.
2. $f(z) = 1/(z(z - 1))$ fonksiyonu için $|z| = 0.9$ çemberi üzerinde $N = 8$, $16$ ve $32$ ile $\tilde c_0$ değerini hesaplayın. Hataları @eq:laur-aliasing ile açıklayın.
:::

::: exercise exr:laur-lean {level=2 lean=true}
Mathlib'de `Complex.differentiableOn_update_limUnder_of_bddAbove`, Riemann teoremidir. $f$, $s \setminus \{c\}$ üzerinde karmaşık türevlenebilir ise, $s$, $c$ noktasının bir komşuluğu ise ve $\|f\|$ orada sınırlı ise, $c$ noktasındaki değer olarak limiti verilen $f$ fonksiyonu $s$ üzerinde karmaşık türevlenebilirdir. Bunu, `Complex.sin_bound` sınırıyla birlikte kullanarak, $0$ noktasında bu değeri alan $\sin z / z$ fonksiyonunun birim disk üzerinde karmaşık türevlenebilir olduğunu gösterin.
:::

::: lean exr:laur-lean
:::
