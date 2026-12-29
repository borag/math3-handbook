---
title: Alıştırmalar
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/exercises.md
source_hash: "cdffa8fb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lopc-power {level=1}
1. $a > -1$ ve $b \in \mathbb{C}$ olsun. $t^a e^{bt}$'nin dönüşümünü bulun ve formülün hangi $s$'ler için geçerli olduğunu söyleyin.
2. $t^a$'nın dönüşümünün $a$'ya göre türevini alın ve gerçek $s > 0$ için $\ln t$'nin dönüşümünü bulun. İntegral altında türev almaya bir gerekçe verin.
:::

::: exercise exr:lopc-periodic {level=1}
$f$, $[0, \infty)$ üzerinde yerel integrallenebilir olsun ve $P > 0$ ile her $t \ge 0$ için $f(t + P) = f(t)$ olsun.

1. Dönüşümün $\operatorname{Re} s > 0$ için mutlak yakınsadığını ve şunun geçerli olduğunu gösterin:
$$ F(s) = \frac{1}{1 - e^{-Ps}} \int_0^P e^{-st} f(t) \, dt . $$
2. $[0, 1)$ üzerinde $f = 1$, $[1, 2)$ üzerinde $f = -1$ ve $P = 2$ olan kare dalga için $F$'yi bulun. $s F(s)$'nin $0$'daki ve $\infty$'daki limitleri nedir?
:::

::: exercise exr:lopc-damped {level=1}
Dönüşümü $\frac{1}{s^2 + 2s + 5}$ olan fonksiyonu iki yolla bulun: @sec:lopc-rules kısmının kurallarıyla ve @prop:lopc-residues ile.
:::

::: exercise exr:lopc-half-integral {level=1}
1. Sabit bir $f = c$ fonksiyonu için $I^{1/2} f$'yi tanımdan hesaplayın.
2. $t > 0$ için $I^{1/2} \{ t^{-1/2} \}$'yi hesaplayın.
3. Hangi $f$, $(0, T]$ üzerinde $I^{1/2} f = 1$'i sağlar? Birinci maddeyle karşılaştırın: bir sabitin $I^{1/2}$'si hiç sabit olur mu?
:::

::: exercise exr:lopc-bessel-more {level=2}
1. $\operatorname{Re} s > 0$ için $J_1(t)$ ve $t J_0(t)$'nin dönüşümlerini bulun.
2. $\int_0^\infty e^{-t} \, t J_0(t) \, dt$ ve $\int_0^\infty e^{-t} J_1(t) \, dt$ integrallerini hesaplayın.
3. $\int_0^t J_0(t - u) \, J_1(u) \, du$'yu bulun.
:::

::: exercise exr:lopc-beta {level=2}
$a, b > -1$ olsun. $t^a$ ve $t^b$'nin evrişimini dönüşümle bulun. Ondan beta fonksiyonu için formülü çıkarın ve ispatınızın önceki hangi sonuçları kullandığını söyleyin.
:::

::: exercise exr:lopc-delay {level=2}
Bir duş geç tepki verir. $y(t)$ sıcaklığın hatası olsun:
$$ y'(t) = -y(t - 1) \quad (t > 0) , \qquad y(t) = 1 \quad (-1 \le t \le 0) , $$
burada $y$, $[-1, \infty)$ üzerinde süreklidir.

1. Tam olarak bir çözüm bulunduğunu ve $t \ge 0$ için $|y(t)| \le 2^{t + 1}$ olduğunu gösterin.
2. $Y(s)$ dönüşümünü bulun ve büyük gerçek $s$ için $Y(s) = \frac1s - \sum_{n \ge 0} (-1)^n \frac{e^{-ns}}{s^{n+2}}$ olduğunu gösterin.
3. Her $t$ için $y(t)$'yi sonlu bir toplam olarak bulun. $y(2)$ ve $y(3)$ nedir?
:::

::: exercise exr:lopc-monotone-product {level=2}
1. Tümüyle monoton iki fonksiyonun toplamının ve çarpımının tümüyle monoton olduğunu gösterin.
2. $F_1, F_2, \dots$ tümüyle monoton olsun ve $\sum_k F_k(s)$ her $s > 0$ için yakınsasın. Bernstein teoremiyle toplamın tümüyle monoton olduğunu gösterin.
3. $e^{1/s}$'nin tümüyle monoton olduğunu gösterin ve ölçüsünü bulun.
:::

::: exercise exr:lopc-stable {level=3}
1. $F$ tümüyle monoton olsun ve $\varphi : (0, \infty) \to (0, \infty)$'un türevi tümüyle monoton olsun. $F \circ \varphi$'nin tümüyle monoton olduğunu gösterin.
2. $0 < a \le 1$ için $e^{-s^a}$'nın tümüyle monoton olduğunu gösterin. $a = \frac12$ için ölçüsü nedir?
3. $a > 1$ için $e^{-s^a}$'nın tümüyle monoton olmadığını gösterin.
:::

::: exercise exr:lopc-widder-power {level=2}
1. $k = 0, 1, 2, \dots$ ve $f(t) = t^k$ için $L_n f(t) = \frac{(n + k)!}{n! \, n^k} \, t^k$ olduğunu gösterin.
2. $k = 3$ ve $n = 10$ için çarpanı hesaplayın.
3. Çarpanı @eq:lopc-widder-error ile karşılaştırın. $k = 3$ ise %1'lik bir bağıl hata için yaklaşık hangi $n$ gerekir?
:::

::: exercise exr:lopc-never-absolute {level=3}
$t \ge 0$ için $f(t) = 2t \, e^{t^2/2} \cos\big( e^{t^2} \big)$ olsun.

1. $f$'nin dönüşümünün her $s \in \mathbb{C}$ için yakınsadığını gösterin. Demek ki $F$ bir tam fonksiyondur.
2. Her gerçek $c$ için $\int_0^\infty |f(t)| \, e^{-ct} \, dt = \infty$ olduğunu gösterin.
:::

::: exercise exr:lopc-no-converse {level=2}
1. $s \to 0+$ iken $s F(s)$'nin bir limiti olduğu, ama $t \to \infty$ iken $f(t)$'nin limitinin olmadığı sınırlı bir $f$ fonksiyonu verin.
2. Bu özelliği taşıyan sınırsız bir fonksiyon verin.
3. $s \to 0+$ iken $s F(s) \to L$ olsun ve $f$ gerçek ve azalmayan olsun. $f(t) \to L$ olduğunu doğrudan gösterin.
:::

::: exercise exr:lopc-abel-square {level=2}
$t \ge 0$ için $\displaystyle \int_0^t \frac{f(u)}{\sqrt{t - u}} \, du = t^2$ denklemini bir kez dönüşümle, bir kez @thm:lopc-abel-equation ile çözün. Sonucu integral alarak kontrol edin.
:::

::: exercise exr:lopc-mittag-leffler {level=3}
$0 < \alpha < 1$ olsun. $[0, \infty)$ üzerinde, hemen hemen her yerde $f + I^\alpha f = 1$ olan yerel integrallenebilir bir $f$ arıyoruz.

1. $f(t) = \sum_{n \ge 0} (-1)^n \frac{t^{\alpha n}}{\Gamma(\alpha n + 1)}$'in bir çözüm olduğunu ve ölçüsü 0 olan bir küme üzerindeki değerler dışında başka çözüm bulunmadığını gösterin.
2. $\operatorname{Re} s > 0$ için $F(s) = \frac{s^{\alpha - 1}}{1 + s^\alpha}$ olduğunu ve bu fonksiyonun $|\operatorname{Arg} s| < \pi$ için holomorf olduğunu gösterin.
3. $t \to \infty$ iken $f(t) \sim \frac{t^{-\alpha}}{\Gamma(1 - \alpha)}$ olduğunu gösterin ve açılımın tamamını verin.
4. $\alpha = \frac12$ için $f$ nedir?
:::

::: exercise exr:lopc-square-zero {level=2}
$f$, $[0, \infty)$ üzerinde yerel integrallenebilir olsun ve $\int_0^\infty |f(t)| \, e^{-ct} \, dt < \infty$ olan gerçek bir $c$ bulunsun.

1. Titchmarsh teoremi olmadan şunu gösterin: hemen hemen her yerde $f * f = 0$ ise hemen hemen her yerde $f = 0$'dır.
2. $[0, \infty)$'da kompakt destekli bütün sürekli $g$'ler için $f * g = g$'yi sağlayan böyle hiçbir $f$ fonksiyonunun bulunmadığını gösterin.
:::

::: exercise exr:lopc-hausdorff {level=4 source=hausdorff1921}
$c_0, c_1, c_2, \dots$ gerçek sayılar olsun. $k \ge 0$ için $d_{n,k} = \sum_{j=0}^k (-1)^j \binom kj c_{n+j}$ olsun. Hausdorff teoremini ispatlayın: $[0, 1]$ üzerinde
$$ c_n = \int_{[0, 1]} x^n \, d\mu(x) \qquad (n = 0, 1, 2, \dots) $$ {#eq:lopc-hausdorff}
eşitliğini sağlayan pozitif bir $\mu$ Borel ölçüsü, ancak ve ancak bütün $n, k \ge 0$ için $d_{n,k} \ge 0$ ise vardır. $\mu$'nün biricik olduğunu gösterin.

*İpucu.* $0 \le k \le N$ için $\frac kN$ noktalarındaki $\binom Nk d_{k,N-k}$ kütlelerini düşünün.
:::

::: exercise exr:lopc-compute {level=2 compute=true}
$f$, dönüşümü $F(s) = \frac{e^{-\sqrt s}}{1 + \sqrt s}$ olan sürekli fonksiyon olsun. $f(1)$ ve $f(100)$'ü, ortak hiçbir yanı olmayan iki yöntemle 10 basamağa kadar hesaplayın. $f(100)$'ü @thm:lopc-large-time teoreminin 0 olmayan ilk iki terimiyle karşılaştırın.
:::

::: exercise exr:lopc-lean {level=2 lean=true}
Sürekli bir $f : \mathbb{R} \to \mathbb{R}$ ve gerçek $t$ için @prop:lopc-fractional önermesinin $\alpha = \beta = 1$ durumunu Lean'de ispatlayın:
$$ \int_0^t \int_0^v f(u) \, du \, dv = \int_0^t (t - u) \, f(u) \, du . $$
:::

## Konuşalım

- Heaviside ispatlamadığı kurallar kullandı ve onları cevabı bilinen problemlerde test etti. Böyle çalışmak ne zaman doğrudur? Bu bölüm onun kurallarına ne ekledi?
- Aynı dönüşüm için doğru, rezidüler, Post-Widder formülü, büyük zamanlar için ilmek ve Talbot konturu elimizde. Bunların her birini hangi soru için kullanırdınız?
- Bir bilgisayar size bir ters dönüşümün bir değerini 15 basamakla veriyor. Ona inanmadan önce $F$ hakkında hangi soruları sorarsınız?
