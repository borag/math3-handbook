---
title: Alıştırmalar
source: content/N5-complex-analysis/06-residues/exercises.md
source_hash: "150e4e83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:res-compute-residues {level=1}
1. $\frac{z}{z^2 + 3z + 2}$ fonksiyonunun iki kutbundaki rezidülerini bulun.
2. $\frac{e^z}{(z - 1)^2}$ fonksiyonunun $1$ noktasındaki rezidüsünü bulun.
3. $\frac{1}{z \sin z}$ fonksiyonunun $0$ noktasındaki rezidüsünü bulun.
4. $\frac{z^2 + 1}{z^3}$ fonksiyonunun $\infty$ noktasındaki rezidüsünü bulun.
:::

::: exercise exr:res-trig-a {level=1}
$a > 1$ olsun.

1. $\int_0^{2\pi} \frac{d\theta}{a + \cos \theta} = \frac{2\pi}{\sqrt{a^2 - 1}}$ olduğunu gösterin.
2. @prop:res-trigonometric içindeki $F$ fonksiyonunun kutuplarından neden tam olarak birinin birim diskin içinde olduğunu açıklayın.
3. $a$'ya göre türev alarak $\int_0^{2\pi} \frac{d\theta}{(a + \cos \theta)^2}$ integralini bulun.
:::

::: exercise exr:res-rational-integrals {level=1}
@prop:res-rational sonucunu kullanın.

1. $\int_{-\infty}^{\infty} \frac{dx}{(1 + x^2)^2} = \frac{\pi}{2}$ olduğunu gösterin.
2. $\int_{-\infty}^{\infty} \frac{x^2 \, dx}{1 + x^4} = \frac{\pi}{\sqrt2}$ olduğunu gösterin.
3. $\int_0^{\infty} \frac{dx}{1 + x^6} = \frac{\pi}{3}$ olduğunu gösterin.
:::

::: exercise exr:res-principal-values {level=1}
1. $\operatorname{PV} \int_{-\infty}^{\infty} \frac{x^3 \, dx}{1 + x^4} = 0$ olduğunu ve has olmayan integralin ıraksadığını gösterin.
2. $\operatorname{PV} \int_{-1}^{2} \frac{dx}{x}$ değerini hesaplayın.
3. $\operatorname{PV} \int_{0}^{3} \frac{dx}{x - 1}$ değerini hesaplayın.
:::

::: exercise exr:res-x-sin-x {level=2}
1. $\int_{-\infty}^{\infty} \frac{x \sin x}{x^2 + 1} \, dx = \frac{\pi}{e}$ olduğunu gösterin.
2. @prop:res-arc-estimate içindeki yay kestiriminin burada neden yetmediğini ve Jordan lemmasının neden yettiğini açıklayın.
3. $\int_{-\infty}^{\infty} \frac{\cos x}{x^2 + 4} \, dx$ integralini hesaplayın.
:::

::: exercise exr:res-cube-root {level=2}
1. $\int_0^\infty \frac{x^{1/3}}{1 + x^2} \, dx$ integralini $t = x^2$ değişken değiştirmesiyle @prop:res-keyhole sonucuna indirgeyin ve değerinin $\frac{\pi}{\sqrt3}$ olduğunu gösterin.
2. Aynı integrali bir anahtar deliği konturu ve $\frac{z^{1/3}}{1 + z^2}$ fonksiyonuyla, @eq:res-two-edges içindeki dalı kullanarak hesaplayın.
:::

::: exercise exr:res-sum-n2-plus-1 {level=2}
1. $\sum_{n=1}^{\infty} \frac{1}{n^2 + 1} = \frac{\pi \coth \pi - 1}{2} \approx 1.0767$ olduğunu gösterin.
2. @eq:res-sum-b içinde $n = 0$ terimlerini çıkararak $b \to 0$ alın ve @prop:res-basel sonucunu yeniden elde edin.
3. @thm:res-series-sum sonucunu kullanarak $\sum_{n=1}^{\infty} \frac{1}{4n^2 - 1} = \frac12$ olduğunu gösterin ve değeri basit kesirlere ayırarak kontrol edin.
:::

::: exercise exr:res-rational-sum-zero {level=2}
$P$, baş katsayısı $c$ ve basit sıfırları $z_1, \dots, z_n$ olan, derecesi $n \ge 2$ olan bir polinom olsun.

1. @thm:res-sphere-sum ile $\sum_{k=1}^{n} \frac{1}{P'(z_k)} = 0$ olduğunu gösterin.
2. $\sum_{k=1}^{n} \frac{z_k^{n-1}}{P'(z_k)} = \frac{1}{c}$ olduğunu gösterin.
3. Her iki özdeşliği $P(z) = z^2 - 1$ ve $P(z) = z^3 - 1$ için kontrol edin.
:::

::: exercise exr:res-sector-cubic {level=2}
1. $\frac{1}{1 + z^3}$ fonksiyonunun, kenarları $[0, R]$ ve $[0, R e^{2\pi i/3}]$ olan daire diliminin çevresi boyunca integralini alın ve yay integralinin $0$'a yakınsadığını gösterin.
2. $\int_0^\infty \frac{dx}{1 + x^3} = \frac{2\pi}{3\sqrt3}$ olduğunu çıkarın.
3. $\int_{-\infty}^{\infty} \frac{dx}{1 + |x|^3}$ integralinin değerini bulun.
:::

::: exercise exr:res-prove-residue-theorem {level=3}
Bu alıştırma, @thm:res-residue-theorem için küçük çemberlerle ikinci bir ispat verir. Oradaki gösterimi koruyun.

1. $\bar D(a_j, r)$ kapalı disklerinin $U$ içinde kalacağı, $\Gamma^*$ ile kesişmeyeceği ve birbirleriyle kesişmeyeceği şekilde bir $r > 0$ seçin. $\Gamma_0 = \Gamma - \sum_j n(\Gamma, a_j) \, C(a_j, r)$ olsun. Her $w \notin U \setminus S$ için $n(\Gamma_0, w) = 0$ olduğunu gösterin.
2. @thm:cint-general sonucunu $U \setminus S$ üzerinde $f$ fonksiyonuna ve $\Gamma_0$ döngüsüne uygulayın.
3. @eq:res-residue-integral ifadesinden @eq:res-residue-theorem ifadesini çıkarın.
:::

::: exercise exr:res-prove-jordan {level=3}
1. @eq:res-sine-chord ifadesini sinüsün $[0, \frac{\pi}{2}]$ üzerindeki içbükeyliğinden ispatlayın.
2. $R > 0$ için $\int_0^\pi e^{-R \sin \theta} \, d\theta < \frac{\pi}{R}$ olduğunu ispatlayın.
3. @thm:res-jordan-lemma sonucunun $a < 0$ için olan biçimini, $C(0, R)$ çemberinin alt yarısıyla ifade edin ve ispatlayın.
:::

::: exercise exr:res-prove-keyhole {level=3}
$0 < a < 1$ olsun ve $R$, $[0, \infty)$ üzerinde kutbu olmayan ve büyük $|z|$ için $|R(z)| \le K/|z|$ olan bir rasyonel fonksiyon olsun.

1. Şunu ispatlayın:
$$ \int_0^\infty x^{a-1} R(x) \, dx = \frac{2\pi i}{1 - e^{2\pi i a}} \sum_{b} \operatorname{Res}\big( z^{a-1} R(z), b \big) , $$
burada $b$, $R$ fonksiyonunun kutupları üzerinden değişir ve $z^{a-1}$, @eq:res-two-edges içindeki daldır.
2. @fig:res-keyhole içindeki $\delta \to 0$ limitini açıklayın: iki kenar boyunca alınan integraller neden yakınsar?
3. Madde 1'i $R(z) = \frac{1}{(1 + z)^2}$ için uygulayın ve değerin $\frac{(1 - a)\pi}{\sin \pi a}$ olduğunu gösterin.
:::

::: exercise exr:res-zeta-four {level=3}
1. @eq:res-cot-series ifadesini $\sin$ ve $\cos$ serilerinden türetin.
2. $\frac{\pi \cot \pi z}{z^4}$ fonksiyonunun $0$ noktasındaki rezidüsünü bulun.
3. $\sum_{n=1}^{\infty} \frac{1}{n^4} = \frac{\pi^4}{90}$ olduğunu çıkarın.
:::

::: exercise exr:res-small-arc {level=3}
1. $f$'nin $c$ noktasında rezidüsü $b$ olan basit bir kutbu olsun ve $\theta_0 \le t \le \theta_0 + \alpha$ için $A_\varepsilon(t) = c + \varepsilon e^{it}$ olsun. $\varepsilon \to 0$ iken $\int_{A_\varepsilon} f \, dz \to i \alpha b$ olduğunu gösterin.
2. $P/Q$ için $\deg Q \ge \deg P + 2$ olsun ve $Q$'nun gerçek sıfırları basit olsun. Şunu gösterin:
$$ \operatorname{PV} \int_{-\infty}^{\infty} \frac{P(x)}{Q(x)} \, dx = 2\pi i \sum_{\operatorname{Im} a > 0} \operatorname{Res}\Big( \frac{P}{Q}, a \Big) + \pi i \sum_{a \in \mathbb{R}} \operatorname{Res}\Big( \frac{P}{Q}, a \Big) , $$
burada esas değer her gerçek sıfırda alınır.
3. $\operatorname{PV} \int_{-\infty}^{\infty} \frac{dx}{(x - 1)(x^2 + 1)} = -\frac{\pi}{2}$ olduğunu gösterin ve değeri basit kesirlere ayırarak kontrol edin.
:::

::: exercise exr:res-gamma-reflection {level=4 source=steinshakarchi2003}
$0 < a < 1$ olsun ve $\Gamma$, [[gamma-function|gama fonksiyonu]] olsun.

1. $\Gamma(a) \Gamma(1 - a)$ çarpımını $(0, \infty)^2$ üzerinde bir çift katlı integral olarak yazın ve iç integralde $s = tx$ değişken değiştirmesini yapın.
2. $\Gamma(a) \Gamma(1 - a) = \int_0^\infty \frac{x^{a-1}}{1 + x} \, dx$ olduğunu gösterin ve @prop:res-keyhole sonucundan $\Gamma(a) \Gamma(1 - a) = \frac{\pi}{\sin \pi a}$ eşitliğini çıkarın.
3. $\Gamma(\frac12) = \sqrt\pi$ olduğunu çıkarın ve @thm:gaussian-integral ile karşılaştırın.
:::

::: exercise exr:res-mitrinovic {level=4 source=mitrinovic1984}
Bu alıştırma [@mitrinovic1984] içindeki iki yöntemi izler.

1. @sec:res-sums içindeki $C_N$ kareleri üzerinde $|\frac{1}{\sin \pi z}| \le 1$ olduğunu gösterin. Tam sayılarda kutbu olmayan ve @thm:res-series-sum içindeki gibi olan $f$ için $\sum_{n \in \mathbb{Z}} (-1)^n f(n) = -\sum_j \operatorname{Res}\big( \frac{\pi f(z)}{\sin \pi z}, a_j \big)$ olduğunu ispatlayın.
2. $\sum_{n \in \mathbb{Z}} \frac{(-1)^n}{n^2 + 1} = \frac{\pi}{\sinh \pi}$ olduğunu çıkarın.
3. $\frac{(\log z)^2}{(z + 1)(z + 2)}$ fonksiyonunun, $0 < \arg z < 2\pi$ olacak şekilde bir anahtar deliği konturu boyunca integralini alın. $\int_0^\infty \frac{dx}{(x + 1)(x + 2)} = \ln 2$ ve $\int_0^\infty \frac{\ln x \, dx}{(x + 1)(x + 2)} = \frac{(\ln 2)^2}{2}$ olduğunu gösterin.
:::

::: exercise exr:res-quadrature-compute {level=2 compute=true}
@alg:res-numeric içindeki programı kullanın.

1. $\frac{1}{1 + z^4}$ fonksiyonunun $e^{i\pi/4}$ noktasındaki rezidüsünü $\rho = \frac12$ ve $N = 4, 8, 16, 32$ ile hesaplayın ve hataları kaydedin.
2. $\int_{-L}^{L} \frac{\cos x}{1 + x^2} \, dx$ integralini $L = 10, 100, 1000$ için Simpson kuralıyla hesaplayın ve $\frac{\pi}{e}$ ile karşılaştırın. Hatanın büyüklüğünü $\int_L^\infty \frac{\cos x}{x^2} \, dx$ ile açıklayın.
3. @eq:res-sum-b ifadesini $b = \frac12, 1, 2$ için serinin kısmi toplamlarıyla kontrol edin ve bir kısmi toplamın hatası için bir kestirim verin.
:::

::: exercise exr:res-lean {level=2 lean=true}
Mathlib, @prop:res-basel sonucunu `hasSum_zeta_two : HasSum (fun n : ℕ => 1 / (n : ℝ) ^ 2) (π ^ 2 / 6)` olarak ifade eder.

1. Bu ifadede $n = 0$ terimi toplamı neden değiştirmez?
2. Lemmayı kullanarak `∑' n : ℕ, 1 / (n : ℝ) ^ 2 = π ^ 2 / 6` eşitliğini ispatlayın.
3. Toplamı $1$'den başlatan, $n$ yerine $n + 1$ içeren biçimi ispatlayın.
:::

::: lean exr:res-lean
:::
