---
title: Alıştırmalar
source: content/N6-measure/01-riemann-not-enough/exercises.md
source_hash: "88f81ed6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:riem-step-sums {level=1}
$[0, 5]$ üzerinde $\varphi$, $[0, 1)$, $[1, 2)$, $[2, 3)$, $[3, 4)$, $[4, 5]$ parçalarında sırasıyla $3$, $1$, $4$, $1$, $2$ değerlerini alsın.

1. $\int_0^5 \varphi$ değerini bir Riemann toplamı olarak ve $0, 1, 2, 3, 4, 5$ düzeyleriyle bir Lebesgue toplamı olarak hesaplayın.
2. $0, 2.5, 5$ düzeyleri için alt ve üst Lebesgue toplamını hesaplayın ve @prop:riem-slicing-step sonucunu kontrol edin.
:::

::: exercise exr:riem-square-slices {level=1}
$[-1, 2]$ üzerinde $f(x) = x^2$ olsun. $t = -1$, $0$, $\frac14$, $1$ ve $4$ için $\{f > t\}$ kümesini ve uzunluğunu bulun.
:::

::: exercise exr:riem-dirichlet-double-limit {level=1}
$g_{m,n}(x) = (\cos(m! \, \pi x))^{2n}$ olsun.

1. Sabit bir $m$ için $\lim_{n \to \infty} g_{m,n}(x)$ değerini bulun.
2. Her $x \in [0, 1]$ için $\lim_{m \to \infty} \lim_{n \to \infty} g_{m,n}(x) = D(x)$ olduğunu gösterin. Burada $D$, Dirichlet fonksiyonudur.
:::

::: exercise exr:riem-monotone-limits {level=2}
$S$, N3'teki şişman Cantor kümesi (@prop:leb-fat-cantor) olsun ve $[0, 1]$ üzerinde $\psi_k(x) = \max(0, 1 - k \operatorname{dist}(x, S))$ alın. $\psi_k$ fonksiyonunun sürekli olduğunu, $\psi_k$ fonksiyonlarının $\mathbf{1}_S$ fonksiyonuna azalarak yakınsadığını ve $\mathbf{1}_S$ fonksiyonunun Riemann integrallenebilir olmadığını gösterin.
:::

::: exercise exr:riem-countable-null {level=2}
$x_1, x_2, \dots$ herhangi bir gerçek sayı dizisi ve $\varepsilon > 0$ olsun. Merkezleri $x_n$ olan ve uzunlukları $\varepsilon 2^{-n-1}$ olan aralıkların toplam uzunluğunun $\varepsilon / 2$ olduğunu gösterin ve sayılabilir bir kümenin sıfır ölçülü olduğu sonucuna varın. $\varepsilon = \frac1{10}$ için, @alg:riem-rationals içindeki $0, 1, \frac12, \frac13, \frac23$ sırası için ilk beş aralığı yazın.
:::

::: exercise exr:riem-thomae-slices {level=2}
$T$, $[0, 1]$ üzerinde Thomae fonksiyonu olsun: en sade biçimde $T(p/q) = 1/q$ ve irrasyonel $x$ için $T(x) = 0$. $t > 0$ için $\{T \ge t\}$ kümesinin sonlu olduğunu gösterin. $k = 0, \dots, m + 1$ olmak üzere $k/m$ düzeyleri için alt ve üst Lebesgue toplamını hesaplayın ve bunların $\int_0^1 T = 0$ değerine yakınsadığını gösterin.
:::

::: exercise exr:riem-finite-unions {level=2}
$\mathcal{E}$, sınırlı aralıkların sonlu birleşimlerinden oluşan topluluk olsun. $E \in \mathcal{E}$ kümesi, $I_1, \dots, I_n$ aralıklarının ayrık birleşimi olarak yazıldığında $|E| = \sum_j |I_j|$ alın.

1. $|E|$ değerinin aralıkların seçimine bağlı olmadığını gösterin. (İpucu: $|E| = \int \mathbf{1}_E$.)
2. $|\cdot|$ işleminin $\mathcal{E}$ üzerinde sonlu toplamsal ve öteleme altında değişmez olduğunu gösterin.
3. $\mathcal{E}$ topluluğunun sayılabilir birleşimler altında kapalı olmadığını gösterin.
:::

::: exercise exr:riem-compute {level=2 compute=true}
@alg:riem-lebesgue-sum içindeki `examples/N6/slices` paketini ya da kendi programınızı kullanın. $[0, 1]$ üzerinde $f(x) = x^2$ ve $k = 0, \dots, m + 1$ olmak üzere $k/m$ düzeyleri için:

1. $m = 10$, $100$, $1000$ için alt ve üst Lebesgue toplamını, ayrıca $m$ parçalı sol ve orta nokta Riemann toplamlarını hesaplayın.
2. Kesin alt Lebesgue toplamının $\frac1m \sum_{j=1}^{m-1} \left(1 - \sqrt{j/m}\right)$ olduğunu gösterin ve hatasını sol Riemann toplamının hatasıyla karşılaştırın.
:::

::: exercise exr:riem-lean {level=2 lean=true}
Mathlib'li Lean'de `volume`, `ℝ` üzerindeki Lebesgue ölçüsüdür. Şunları ispatlayın:

1. sayılabilir bir küme sıfır ölçülüdür;
2. her `s` kümesi ve her gerçek `a` için `volume ((fun x => x + a) ⁻¹' s) = volume s`;
3. rasyonel sayıların gösterge fonksiyonunun `Icc 0 1` üzerindeki integrali `0`'dır.
:::

::: exercise exr:riem-vitali-weaker {level=3}
@thm:riem-vitali sonucunu, L1 yerine daha zayıf olan $0 < m([0, 1)) < \infty$ koşuluyla ispatlayın. Sonra $m([0,1)) = 1$ iken L2 ve L3 koşullarının, uçları rasyonel olan aralıklar için $m(I) = |I|$ eşitliğini zaten gerektirdiğini gösterin.
:::

::: exercise exr:riem-not-complete-direct {level=3}
$S_k$, şişman Cantor kümesi $S$'nin adımları ve $\varphi_k = \mathbf{1}_{S_k}$ olsun.

1. $(\varphi_k)$ dizisinin $d_1$ için bir Cauchy dizisi olduğunu gösterin.
2. $g$, $d_1(\varphi_k, g) \to 0$ koşulunu sağlayan Riemann integrallenebilir bir fonksiyon olsun. $g$ fonksiyonunun sürekli olduğu her $x$ noktasında $g(x) = 0$ olduğunu gösterin. ($x \in S$ için, $x$ yakınında $S$ kümesinden çıkarılmış bir aralık kullanın.)
3. @thm:leb-criterion ve @prop:leb-ae-zero-integral ile böyle bir $g$ fonksiyonunun var olmadığı sonucuna varın.
:::

::: exercise exr:riem-vitali-inner {level=3}
$\mathcal{A}$, $\mathbb{R}$ alt kümelerinden oluşan, aralıkları içeren ve ötelemeler, farklar ve sayılabilir ayrık birleşimler altında kapalı olan bir topluluk olsun; $\mathcal{A}$ üzerinde $m$, L1'den L3'e kadar olan koşulları sağlasın. $V$ bir Vitali kümesi olsun. $A \subseteq V$ olan her $A \in \mathcal{A}$ için $m(A) = 0$ olduğunu ve $V \notin \mathcal{A}$ olduğunu gösterin.
:::

::: exercise exr:riem-lebesgue-sums-converge {level=3}
$f$, $[a, b]$ üzerinde sürekli olsun ve $y_0 \le f < y_m$ olacak biçimde $y_0 < \dots < y_m$ düzeyleri, her $E_k$ aralıkların sonlu birleşimi olacak biçimde seçilsin. Alt ve üst Lebesgue toplamının sırasıyla $\int_a^b f$ değerinin altında ve üstünde kaldığını ve en fazla $\max_k (y_k - y_{k-1}) (b - a)$ kadar farklı olduğunu gösterin. $[0, 1]$ üzerinde, $\{f = 0\}$ kümesi aralıkların sonlu birleşimi olmayan sürekli bir $f$ verin.
:::

::: exercise exr:riem-vitali-note {level=4 source=vitali1905}
Vitali'nin 1905 tarihli notu, teoremi bir doğru parçasının noktaları için, ötelemeleri doğru parçası bir çember gibi dolaşacak biçimde alarak ispatlar. Onun argümanını @fig:riem-vitali-circle içindeki gösterimle yeniden kurun ve L1 yerine @sec:riem-length içindeki hangi kuralı kullandığını söyleyin.
:::

::: exercise exr:riem-lebesgue-problem {level=4 source=lebesgue1902}
Lebesgue ölçü problemini şöyle koydu: her sınırlı $E \subseteq \mathbb{R}$ kümesine bir $m(E) \ge 0$ sayısı öyle verin ki eş kümelerin ölçüleri eşit olsun, sayılabilir bir ayrık birleşimin ölçüsü ölçülerin toplamı olsun ve $m([0, 1]) = 1$ olsun. Bu koşulların sınırlı aralıklar için L1'i gerektirdiğini gösterin: önce $[0, 1/n)$ için, sonra uçları rasyonel olan aralıklar için, sonra tüm aralıklar için. Sonra Lebesgue'in @thm:riem-vitali sonucundan kaçınmak için kümeleri nerede kısıtladığını söyleyin.
:::
