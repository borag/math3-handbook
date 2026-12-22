---
title: "Cauchy problemi"
source: content/N9-partial-differential-equations/05-heat-equation/02-pht-cauchy.md
source_hash: "7cf0b50b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Birçok damla

Şimdi başlangıç, $\mathbb{R}^n$ üzerinde verilmiş bir $g$ fonksiyonudur. $y$ noktasında $g(y) \, dy$ miktarında olan birçok damla düşünün. Her damla $K_t(x - y)$ gibi yayılır ve denklem doğrusaldır, dolayısıyla toplarız:
$$ u(x, t) = \int_{\mathbb{R}^n} K_t(x - y) g(y) \, dy = (K_t * g)(x) , \qquad t > 0 . $$ {#eq:pht-solution}
Cauchy problemi şunun bir çözümünü ister:
$$ u_t = \Delta u \ \text{ şunun için: } t > 0 , \qquad u(x, 0) = g(x) . $$ {#eq:pht-cauchy}
İntegral, sınırlı $g$ için ve, çekirdek daha hızlı düşüyorsa, büyüyen veriler için de anlamlıdır. $A, a \ge 0$ olsun ve şunu varsayalım:
$$ |g(x)| \le A e^{a|x|^2} \qquad (x \in \mathbb{R}^n) . $$ {#eq:pht-growth}
Çekirdek $e^{-|y|^2/(4t)}$ çarpanını içerir, dolayısıyla $\frac{1}{4t} > a$ olması gerekir. $a > 0$ için $T_a = \frac{1}{4a}$, $a = 0$ için $T_a = \infty$ olsun.

::: lemma lem:pht-gaussian-data (Gauss verileri) {lean="none: Mathlib has the Gaussian integrals, but the completion of the square for the heat kernel against e^(c|y|^2) in R^n is a long computation not done here"}
$c \in \mathbb{R}$ ve $4ct < 1$ olan bir $t > 0$ alalım. O zaman şu geçerlidir:
$$ \int_{\mathbb{R}^n} K_t(x - y) \, e^{c|y|^2} \, dy = (1 - 4ct)^{-n/2} \exp\Big( \frac{c|x|^2}{1 - 4ct} \Big) . $$ {#eq:pht-gaussian-data}
:::

::: proof
$q = 1 - 4ct > 0$ olsun. Kareye tamamlarız:
$$ -\frac{|x - y|^2}{4t} + c|y|^2 = -\frac{q}{4t} \Big| y - \frac xq \Big|^2 + \frac{|x|^2}{4t} \Big( \frac1q - 1 \Big) = -\frac{q}{4t} \Big| y - \frac xq \Big|^2 + \frac{c|x|^2}{q} . $$
$(4\pi t)^{-n/2} e^{-q|y - x/q|^2/(4t)}$'nin $y$ üzerinden integrali $q^{-n/2}$'dir, çünkü $K_{t/q}$'nun integrali $1$'dir.
:::

::: theorem thm:pht-cauchy (Cauchy probleminin çözümü) {lean="none: Mathlib has no differentiation under the integral for the convolution with the heat kernel and no boundary limits of it"}
$g$, $\mathbb{R}^n$ üzerinde her $x$ için $|g(x)| \le A e^{a|x|^2}$ olan ölçülebilir bir fonksiyon olsun ve $u$, $0 < t < T_a$ için @eq:pht-solution ile verilsin. Sınırlı bir $g$ için bu, $T_a = \infty$ olan $a = 0$ durumudur.

1. $u$'nun $\mathbb{R}^n \times (0, T_a)$ üzerinde her mertebeden sürekli kısmi türevleri vardır. Bunların her biri, $K_t(x - y)$'nin aynı türevinin $g(y) \, dy$'ye göre integralidir ve $u_t = \Delta u$'dur.
2. $g$, $x_0$'da sürekli ise, $t > 0$ olmak üzere $(x, t) \to (x_0, 0)$ iken $u(x, t) \to g(x_0)$ olur.
3. $g$, $\mathbb{R}^n$ üzerinde sürekli ise, $t \to 0$ iken her sınırlı küme üzerinde düzgün olarak $u(\cdot, t) \to g$ olur. $u(x, 0) = g(x)$ ile $u$, $\mathbb{R}^n \times [0, T_a)$ üzerinde süreklidir.
4. $m, M$ sabitleriyle $m \le g \le M$ ise $m \le u \le M$'dir. Genel olarak şu geçerlidir:
$$ |u(x, t)| \le A (1 - 4at)^{-n/2} \exp\Big( \frac{a|x|^2}{1 - 4at} \Big) . $$ {#eq:pht-solution-growth}
:::

::: proof
Plan. Adım 1, çekirdeğin türevlerini $y$'nin integrallenebilir, ortak bir fonksiyonuyla sınırlar; bu, 1. maddeyi verir. Adım 2, sınırlı $g$ için $t = 0$'daki limitleri ispatlar. Adım 3, Adım 2'yi büyüyen veriler için değiştirir. Adım 4, 4. maddeyi ispatlar.

Adım 1. Tümevarımla, $K_t(z)$'nin $z$ ve $t$'ye göre her kısmi türevi, bir $p$ polinomuyla $p(z, \frac1t) K_t(z)$'dir.

Önce $g$ sınırlı, $|g| \le A$ olsun. $|x| \le R$ ve $0 < \tau_0 \le t \le \tau_1$ olsun. $|y| \le |x - y| + R$'den $|y|^2 \le 2|x - y|^2 + 2R^2$ elde ederiz, dolayısıyla şu geçerlidir:
$$ K_t(x - y) \le \frac{1}{(4\pi\tau_0)^{n/2}} \, e^{-|x - y|^2/(4\tau_1)} \le \frac{e^{R^2/(4\tau_1)}}{(4\pi\tau_0)^{n/2}} \, e^{-|y|^2/(8\tau_1)} . $$ {#eq:pht-envelope}
Polinom bu $(x, t)$'ler için, $C$ ve $m$ sayılarıyla $|p(x - y, \frac1t)| \le C(1 + |y|)^m$ eşitsizliğini sağlar. Demek ki türevi alınmış integralin integrantı en çok bir sabit ile $(1 + |y|)^m e^{-|y|^2/(8\tau_1)}$'in çarpımıdır; bu fonksiyon integrallenebilirdir ve $(x, t)$'ye bağlı değildir. Her seferinde bir değişkene uygulanan @thm:mct-parameter-derivative gereğince $u$'nun her mertebeden kısmi türevleri vardır ve integral altında alınabilir. @thm:mct-parameter-continuity gereğince bunlar süreklidir. $R$, $\tau_0$ ve $\tau_1$ keyfî olduğundan bu, $\mathbb{R}^n \times (0, \infty)$ üzerinde geçerlidir. $K_t(x - y)$ çekirdeği her $y$ için denklemi $(x, t)$'ye göre çözer, dolayısıyla $u$ da çözer.

Şimdi $a > 0$ ve $\tau_1 < T_a$ olsun. O zaman $4a\tau_1 < 1$'dir ve $4a\tau_1(1 + \eta) < 1$ olan bir $\eta > 0$ seçeriz. $|x| \le R$ için $|y|^2 \le (1 + \eta)|x - y|^2 + (1 + \frac1\eta)R^2$'dir. $e^{-|y|^2/(8\tau_1)}$'in yerine şimdi, verilerin $e^{a|y|^2}$ çarpanıyla birlikte, $\gamma = \frac{1}{4\tau_1(1 + \eta)} - a > 0$ olmak üzere bir sabit ile $(1 + |y|)^m e^{-\gamma|y|^2}$'nin çarpımını elde ederiz. Bu yine integrallenebilirdir ve akıl yürütmenin geri kalanı aynıdır.

Adım 2. $|g| \le A$ olsun, $g$, $x_0$'da sürekli olsun ve $\varepsilon > 0$ olsun. $|y - x_0| \le 2\delta$ için $|g(y) - g(x_0)| \le \varepsilon$ olan bir $\delta > 0$ seçin. $|x - x_0| \le \delta$ olsun. $K_t$'nin integrali $1$ olduğundan şu geçerlidir:
$$ |u(x, t) - g(x_0)| \le \int_{\mathbb{R}^n} K_t(z) \, |g(x - z) - g(x_0)| \, dz \le \varepsilon + 2A \int_{|z| > \delta} K_t(z) \, dz . $$ {#eq:pht-near-far}
@prop:pht-kernel önermesinin 3. maddesi gereğince son terim $t \to 0$ iken $0$'a yakınsar. Bu, 2. maddeyi ispatlar.

$g$ her yerde sürekli ve $R > 0$ olsun. O zaman $g$, yarıçapı $R + 1$ olan kapalı yuvar üzerinde düzgün süreklidir. Demek ki bütün $|x| \le R$ ve $|z| \le \delta$ için $|g(x - z) - g(x)| \le \varepsilon$ olan ortak bir $\delta \le 1$ vardır. Önceki gibi, bütün $|x| \le R$ için $|u(x, t) - g(x)| \le \varepsilon + 2A \int_{|z| > \delta} K_t \, dz$'dir, dolayısıyla limit orada düzgündür. $u$'nun $(x_0, 0)$ noktalarındaki sürekliliği 2. maddeden ve $g$'nin sürekliliğinden çıkar; $t > 0$ için onu 1. madde verir.

Adım 3. $a > 0$ olsun. Yalnızca $|z| > \delta$ üzerindeki integral yeni bir sınır gerektirir. $R \ge |x_0| + \delta$ olmak üzere $|x| \le R$ için $|x - z|^2 \le 2R^2 + 2|z|^2$'dir. Demek ki $|g(x - z) - g(x_0)| \le 2A e^{2aR^2 + 2a|z|^2}$'dir ve $g(x_0)$ yerine $g(x)$ ile de aynı sınır geçerlidir. $t \le \frac{1}{16a}$ olsun. O zaman $2a|z|^2 \le \frac{|z|^2}{8t}$ ve $K_t(z) e^{2a|z|^2} \le (4\pi t)^{-n/2} e^{-|z|^2/(8t)} = 2^{n/2} K_{2t}(z)$'dir. $|z| > \delta$ üzerindeki integral en çok $2A e^{2aR^2} \, 2^{n/2} \int_{|z| > \delta} K_{2t}(z) \, dz$'dir ve bu, $t \to 0$ iken $|x| \le R$ için düzgün olarak $0$'a yakınsar. Geri kalanı Adım 2'deki gibidir.

Adım 4. $m \le g \le M$ ise $u - m = K_t * (g - m) \ge 0$ ve $M - u \ge 0$'dır, çünkü çekirdek pozitiftir ve integrali $1$'dir. @eq:pht-solution-growth sınırı, $c = a$ ile @lem:pht-gaussian-data lemmasıdır.
:::

Teorem $u$'nun biricik çözüm olduğunu söylemez. Bu soru @sec:pht-growth kısmına kadar bekler.

## Örnekler

::: example ex:pht-gaussian (Üç çözüm)
$n = 1$ olsun. $g(x) = e^{-x^2}$ için, $c = -1$ ile @lem:pht-gaussian-data şunu verir:
$$ u(x, t) = \frac{1}{\sqrt{1 + 4t}} \, e^{-x^2/(1 + 4t)} . $$ {#eq:pht-gaussian-solution}
$t = 2$ anında yükseklik $\frac13$'e düşmüştür.

$g(x) = \cos x$ için integral, $K_t$'nin $\xi = \frac{1}{2\pi}$ frekansındaki, $x$ kadar ötelenmiş Fourier dönüşümüdür. Dönüşüm $e^{-4\pi^2 t \xi^2} = e^{-t}$'dir, dolayısıyla $u(x, t) = e^{-t} \cos x$'tir. Aynı yolla $\cos \omega x$, $e^{-\omega^2 t} \cos \omega x$ olur: önce kısa dalgalar kaybolur.

$g(x) = x^2$ için, çekirdeğin simetrisi ve @prop:pht-kernel önermesinin 2. maddesi gereğince $u(x, t) = \int K_t(z) (x - z)^2 \, dz = x^2 + 2t$'dir. Bir parabol biçimini korur ve yükselir.
:::

::: pitfall pit:pht-blow-up (Pürüzsüz veriler ve sona eren bir çözüm)
$a > 0$ ile $g(x) = e^{ax^2}$ için @lem:pht-gaussian-data $u(0, t) = (1 - 4at)^{-1/2}$ verir. Bu, $t \to T_a = \frac{1}{4a}$ iken $\infty$'a ıraksar. Demek ki @thm:pht-cauchy teoreminde $t$ üzerindeki sınır gereklidir.
:::

Sonraki başlangıç sürekli değildir. Çözümü, hata fonksiyonunu kullanır:
$$ \operatorname{erf}(z) = \frac{2}{\sqrt\pi} \int_0^z e^{-s^2} \, ds . $$ {#eq:pht-erf}
Bu, tek fonksiyondur, artandır ve $z \to \infty$ iken $\operatorname{erf}(z) \to 1$ olur. Başka bir deyişle, $n = 1$ için $\int_{-r}^r K_t(x) \, dx = \operatorname{erf}\big( r/\sqrt{4t} \big)$'dir.

::: example ex:pht-layer (Sıcak bir tabaka)
Büyük bir cismin içindeki $|x| < 1$ tabakasının sıcaklığı başlangıçta $1$, geri kalanının sıcaklığı $0$'dır. Sıcaklık yalnızca $x$'e bağlıdır, dolayısıyla $n = 1$ ve $g = \mathbf{1}_{(-1, 1)}$'dir. O zaman şu geçerlidir:
$$ u(x, t) = \int_{-1}^1 K_t(x - y) \, dy = \frac12 \Big( \operatorname{erf}\Big( \frac{x + 1}{\sqrt{4t}} \Big) - \operatorname{erf}\Big( \frac{x - 1}{\sqrt{4t}} \Big) \Big) . $$ {#eq:pht-layer}
Merkezde $u(0, t) = \operatorname{erf}\big( \frac{1}{2\sqrt t} \big)$'dir. Bu, $t = 0.1$'de $0.9747$, $t = 1$'de $0.5205$ ve $t = 10$'da $0.1769$'dur. Büyük $t$ için $\frac{1}{\sqrt{\pi t}}$'ye, yani $2K_t(0)$'a yakındır: uzaktan bakıldığında tabaka, miktarı $2$ olan bir damlaya benzer. @fig:pht-layer üç eğriyi çiziyor.

@thm:pht-cauchy gereğince, $x = \pm 1$ dışında her noktada, $t \to 0$ iken $u(x, t) \to g(x)$ olur. Sıçramalarda $u(1, t) = \frac12 \operatorname{erf}\big( \frac{1}{\sqrt t} \big) \to \frac12$ olur.
:::

::: figure fig:pht-layer {fig=n9-pht-layer width=0.8}
@eq:pht-layer ile verilen sıcak tabaka, $t = 0.1$, $1$ ve $10$'da, başlangıçla (ince) birlikte. İşaretler merkezdeki $0.9747$, $0.5205$ ve $0.1769$ değerleridir.
:::

## Sonsuz hız

::: definition def:pht-infinite-speed (Sonsuz yayılma hızı) {lean="none: an informal name for the fact that the solution is positive everywhere for t > 0, not a definition to state"}
Bir evrim denklemi ve sınırlı bir kümenin dışında $0$ olan bir başlangıç alın. Çözüm, sonraki her anda, istediğimiz kadar uzaktaki noktalarda $0$'dan farklı olabiliyorsa denklemin **sonsuz yayılma hızı** (infinite speed of propagation) vardır.
:::

Isı denkleminin bu özelliği vardır. $g \ge 0$ sınırlı ve ölçülebilir, $\int g \, dx > 0$ olsun. O zaman bütün $x$'ler ve bütün $t > 0$ için $u(x, t) > 0$'dır, çünkü çekirdek her yerde pozitiftir. Taşıma denkleminin ve dalga denkleminin (Bölüm 6) hızı sonludur.

Hiçbir termometre bu etkiyi göremez. Sıcak tabakada $u(10, 1) = 9.8 \cdot 10^{-11}$'dir. $r \gg \sqrt t$ uzaklığındaki noktaların etkisi yaklaşık $e^{-r^2/(4t)}$'dir.

## Azalma

::: proposition prop:pht-decay (İntegrallenebilir veriler için azalma) {lean="none: needs the solution formula of the Cauchy problem for the heat equation, which Mathlib does not have"}
$g$, $\mathbb{R}^n$ üzerinde sınırlı ve integrallenebilir, $m = \int g \, dx$ ve $u = K_t * g$ olsun. Bütün $t > 0$ için:

1. bütün $x$'ler için $|u(x, t)| \le (4\pi t)^{-n/2} \int |g| \, dy$'dir;
2. $\int u(x, t) \, dx = m$'dir;
3. $t \to \infty$ iken $t^{n/2} \sup_x |u(x, t) - m K_t(x)| \to 0$ olur.
:::

@exr:pht-decay ispatı ister. 3\. madde gereğince, toplam miktarı aynı olan bütün başlangıçlar uzun bir süre sonra birbirine benzer.

## Program

$g$ bir aralığın dışında $0$ ise @eq:pht-solution integralini hesaplamak kolaydır.

::: algorithm alg:pht-convolve (Yamuk kuralıyla ısı çekirdeği)
Girdi: $[a, b]$ üzerinde bir $g$ fonksiyonu, bir $x$ noktası, bir $t > 0$ zamanı ve parçaların bir $m$ sayısı. Çıktı: $\int_a^b K_t(x - y) g(y) \, dy$'nin yaklaşık bir değeri.

1. $h = \frac{b - a}{m}$ olsun.
2. $0 < i < m$ için $y = a + ih$ noktalarındaki $K_t(x - y) g(y)$ değerlerini ve $a$ ile $b$'deki değerlerin yarısını toplayın.
3. $h$ ile toplamın çarpımını döndürün.
:::

```go file=examples/N9/heat/heat.go region=convolve
// Convolve returns the trapezoid rule with m panels for the integral of
// K_t(x-y) g(y) over the interval [a, b], for t > 0.
func Convolve(g func(float64) float64, a, b, x, t float64, m int) float64 {
    h := (b - a) / float64(m)
    sum := (Kernel(x-a, t)*g(a) + Kernel(x-b, t)*g(b)) / 2
    for i := 1; i < m; i++ {
        y := a + float64(i)*h
        sum += Kernel(x-y, t) * g(y)
    }
    return h * sum
}
```

Sıcak tabaka için $x = 0$ ve $t = 0.1$'de hata, $m = 100$ ile $2.4 \cdot 10^{-5}$, $m = 1000$ ile $2.4 \cdot 10^{-7}$'dir: $h$'ye göre mertebe $2$'dir. Küçük $t$ için çekirdek dar bir tepedir ve $h$, $\sqrt t$'nin yanında küçük olmalıdır.

::: check chk:pht-cauchy
1. $n = 1$ ve $g(x) = 3 + \cos 2x$ için Cauchy problemini çözün.
2. @thm:pht-cauchy, $\mathbb{R}$ üzerinde $g(x) = e^{x^2/8}$ verileriyle hangi zamanlar için bir çözüm verir?
3. İspatın 1. adımında neden $t \ge \tau_0 > 0$ olması gerekir?
4. $x > 0$ için $g = 1$, $x < 0$ için $g = 0$ olsun. $u(x, t)$'yi ve $x$ sabit tutulurken $t \to \infty$ için $u(x, t)$'nin limitini bulun.
:::
