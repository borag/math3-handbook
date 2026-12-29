---
title: Operatör hesabı
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/07-lopc-operational.md
source_hash: "3caecbb3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Heaviside kuralları

Oliver Heaviside fiziğin diferansiyel denklemlerini $\frac{d}{dt}$ için bir $p$ sembolüyle çözdü. $p$ ile bir sayıyla hesaplar gibi hesapladı ve kurallarını sonuçlarına bakarak değerlendirdi. Dönüşüm böyle kurallardan önermeler yapar. Fonksiyonlar üzerindeki türev ve integral gibi işlemlerin yerine bir sembolün fonksiyonlarıyla çarpmayı koyan yönteme **operatör hesabı** (operational calculus) denir. Laplace dönüşümünde sembol $s$ değişkenidir:

- $f'$ türevi, @eq:lopc-derivative-rule gereğince, $s F(s) - f(0)$ olur;
- $\int_0^t f$ integrali $\frac{F(s)}{s}$ olur;
- bir $k$ fonksiyonuyla evrişim, $K(s)$ ile çarpım olur.

Heaviside'ın iki kuralı daha $p$'nin bir fonksiyonunu $t$'nin bir fonksiyonuna çevirir. Birincisi $\frac1p$'nin kuvvetlerine açar, ikincisi basit kesirleri kullanır.

::: proposition prop:lopc-heaviside (İki açılım) {lean="none: Mathlib has no operational rules for the Laplace transform"}
1. $C, R \ge 0$ sabitleriyle, $n = 0, 1, 2, \dots$ için $|a_n| \le C R^n$ olsun. O zaman $f(t) = \sum_{n \ge 0} a_n \frac{t^n}{n!}$ her $t \ge 0$ için yakınsar ve
$$ F(s) = \sum_{n=0}^\infty \frac{a_n}{s^{n+1}} \qquad (\operatorname{Re} s > R) . $$ {#eq:lopc-heaviside-series}
2. $P$ ve $Q$, $\deg P < \deg Q$ olan polinomlar olsun ve $Q$'nun yalnızca basit $\alpha_1, \dots, \alpha_m$ sıfırları olsun. O zaman $\frac{P(s)}{Q(s)}$, $\operatorname{Re} s > \max_k \operatorname{Re} \alpha_k$ için şu fonksiyonun dönüşümüdür:
$$ f(t) = \sum_{k=1}^m \frac{P(\alpha_k)}{Q'(\alpha_k)} \, e^{\alpha_k t} . $$ {#eq:lopc-heaviside-expansion}
:::

::: proof
*Madde 1.* $\sum_n |a_n| \frac{t^n}{n!} \le C e^{Rt}$'dir ve $\operatorname{Re} s > R$ için $\int_0^\infty e^{-t \operatorname{Re} s} \, C e^{Rt} \, dt < \infty$'dur. Kısmi toplamlar için baskın yakınsaklık (@thm:mct-dominated) gereğince terim terim integral alabiliriz ve $\mathcal{L}\{t^n\} = n! \, s^{-n-1}$'dir.

*Madde 2.* $\frac PQ - \sum_k \frac{P(\alpha_k)}{Q'(\alpha_k)} \frac{1}{s - \alpha_k}$ fonksiyonunun yalnızca kaldırılabilir tekillikleri vardır, çünkü $\frac PQ$'nun, $Q$'nun basit bir $\alpha_k$ sıfırındaki rezidüsü $\frac{P(\alpha_k)}{Q'(\alpha_k)}$'dır. Demek ki bir tam fonksiyona genişler. $|s| \to \infty$ iken 0'a yakınsar ve Liouville teoremi (@thm:cif-liouville) gereğince 0'dır. Her $\frac{1}{s - \alpha_k}$ terimi $e^{\alpha_k t}$'nin dönüşümüdür.
:::

Birinci kural, @ex:lopc-bessel örneğinin $\operatorname{Re} s > 1$ için olan hesabını bir satırda verir. Öteki yönde de işler. $|s| > R$ için holomorf olan ve $\infty$'daki değeri 0 olan bir fonksiyon, bir tam fonksiyonun dönüşümüdür. Tekilliklerin $|s| \le 1$'de bulunduğu @ex:lopc-bessel-loop ile karşılaştırın.

::: pitfall pit:lopc-order ($p$ ile $p^{-1}$'in sırası)
$D$ türev ve $I$ 0'dan başlayan integral olsun. O zaman sürekli bir $f$ için $D I f = f$'dir, ama türevi sürekli olan bir $f$ fonksiyonu için $I D f = f - f(0)$'dır. Demek ki $p \, p^{-1} = 1$ ve $p^{-1} p \ne 1$'dir ve bunları yanlış sırada sadeleştiren bir hesap başlangıç değerlerini kaybeder. Dönüşüm hesabı tutar: $\frac1s \big( s F(s) - f(0) \big) = F(s) - \frac{f(0)}{s}$.
:::

## Her mertebeden integraller

$\frac1s$'li kural yeniden kullanılabilir. $s^{-n} F(s)$ fonksiyonu $n$ kez alınan ardışık integrale aittir. $s^{-1/2} F(s)$'ye ne aittir? Dönüşümü $s^{-\alpha}$ olan bir fonksiyon gerekir. $\alpha > 0$ ve $s > 0$ için $w = st$ değişken değiştirmesi şunu verir:
$$ \frac{1}{\Gamma(\alpha)} \int_0^\infty t^{\alpha - 1} e^{-st} \, dt = s^{-\alpha} . $$ {#eq:lopc-power}
Sol taraf $\operatorname{Re} s > 0$ için mutlak yakınsar ve orada holomorftur (@thm:lopc-abscissa). Aynısı, esas dal ile alınan $s^{-\alpha}$ için de doğrudur: $s^{-\alpha} = e^{-\alpha \operatorname{Log} s}$. Özdeşlik teoremi gereğince @eq:lopc-power $\operatorname{Re} s > 0$ için geçerlidir. Bu, sonraki tanıma götürür.

::: definition def:lopc-fractional (Kesirli mertebeden integral) {lean="none: Mathlib has no integral of fractional order"}
$\alpha > 0$ ve $T > 0$ olsun ve $f \in L^1[0, T]$ olsun. $f$'nin $\alpha$ mertebesi için **kesirli mertebeden integral**i (fractional integral), integralin mutlak yakınsadığı her $t \in [0, T]$ için
$$ I^\alpha f(t) = \frac{1}{\Gamma(\alpha)} \int_0^t (t - u)^{\alpha - 1} f(u) \, du $$ {#eq:lopc-fractional}
ile verilir.
:::

$\alpha = 1$ için bu, $\int_0^t f$ integralidir. $t$'deki değer yalnızca $[0, t]$ üzerindeki $f$'ye bağlıdır. Demek ki tanım $[0, \infty)$ üzerinde yerel integrallenebilir bir fonksiyona da uygulanır ve $T$'nin etkisi yoktur.

::: proposition prop:lopc-fractional (Kesirli mertebeden integrallerin kuralları) {lean="none: Mathlib has no integral of fractional order"}
$\alpha, \beta > 0$ ve $f \in L^1[0, T]$ olsun.

1. $I^\alpha f(t)$ hemen hemen her $t \in [0, T]$ için vardır ve
$$ \lVert I^\alpha f \rVert_1 \le \frac{T^\alpha}{\Gamma(\alpha + 1)} \, \lVert f \rVert_1 \qquad \text{uzay: } L^1[0, T] . $$ {#eq:lopc-fractional-bound}
2. $[0, T]$ üzerinde hemen hemen her yerde $I^\alpha I^\beta f = I^{\alpha + \beta} f$'dir.
3. $f$, $[0, \infty)$ üzerinde yerel integrallenebilir olsun ve dönüşümü $\operatorname{Re} s > 0$ olan bir $s$ noktasında mutlak yakınsasın. O zaman $I^\alpha f$'nin dönüşümü $s$'de mutlak yakınsar ve esas dal ile $s^{-\alpha} F(s)$'dir.
:::

::: proof
*Madde 1.* Tonelli teoremi (@thm:fub-tonelli) gereğince
$$ \int_0^T \int_0^t (t - u)^{\alpha - 1} |f(u)| \, du \, dt = \int_0^T |f(u)| \, \frac{(T - u)^\alpha}{\alpha} \, du \le \frac{T^\alpha}{\alpha} \, \lVert f \rVert_1 . $$
Demek ki içteki integral hemen hemen her $t$ için sonludur. $\alpha \Gamma(\alpha) = \Gamma(\alpha + 1)$ olduğundan $\Gamma(\alpha)$'ya bölmek sınırı verir.

*Madde 2.* Önce $f \ge 0$ olsun. Tonelli teoremi her $t$ için şunu verir:
$$ I^\alpha I^\beta f(t) = \frac{1}{\Gamma(\alpha) \Gamma(\beta)} \int_0^t f(u) \int_u^t (t - v)^{\alpha - 1} (v - u)^{\beta - 1} \, dv \, du . $$
İçteki integralde $v = u + (t - u) w$ koyarız. Bu integral $(t - u)^{\alpha + \beta - 1} \int_0^1 (1 - w)^{\alpha - 1} w^{\beta - 1} \, dw$'dir ve son çarpan, [[beta-function]] için formül (@prop:gz-beta-gamma) gereğince $\frac{\Gamma(\alpha) \Gamma(\beta)}{\Gamma(\alpha + \beta)}$'dır. Demek ki her $t$ için $I^\alpha I^\beta f(t) = I^{\alpha + \beta} f(t)$'dir; burada iki taraf da $\infty$ olabilir. Genel bir $f$ için, $|f|$'ye ait değerler birinci madde gereğince hemen hemen her $t$ için sonludur. Böyle $t$'lerde Fubini teoremi aynı hesaba $f$ için izin verir.

*Madde 3.* $I^\alpha f$ fonksiyonu, $f$ ile $\frac{t^{\alpha - 1}}{\Gamma(\alpha)}$'nın evrişimidir. İkinci fonksiyonun dönüşümü $\operatorname{Re} s > 0$ için mutlak yakınsar ve @eq:lopc-power gereğince $s^{-\alpha}$'dır. Demek ki iddia @thm:lopc-convolution teoremidir.
:::

$f$ sürekliyse ikinci madde her $t$'de geçerlidir, çünkü $|f|$'ye ait değerler her yerde sonludur. İkinci madde, $f$ 0 ile $[0, \infty)$'a genişletildikten sonra, üçüncü maddeden ve @cor:lopc-unique sonucundan da çıkardı.

## Abel denklemi

Bilinmeyen bir $f$ için, $0 < \alpha < 1$ ile
$$ \frac{1}{\Gamma(\alpha)} \int_0^t (t - u)^{\alpha - 1} f(u) \, du = g(t) \qquad (0 \le t \le T) $$ {#eq:lopc-abel}
denklemine **Abel integral denklemi** (Abel's integral equation) denir. Dönüşüm, çözümün ne olması gerektiğini gösterir. Dönüşümler cinsinden denklem $s^{-\alpha} F = G$'dir. Demek ki
$$ F = s^\alpha G = s^{\alpha - 1} \cdot s G = s^{-(1 - \alpha)} \big( g(0) + \mathcal{L}\{g'\} \big) , $$
ve bu, $g(0) \frac{t^{-\alpha}}{\Gamma(1 - \alpha)} + I^{1 - \alpha} g'$'nün dönüşümüdür. Teorem, bunun hiçbir dönüşümün gerekmediği sonlu bir aralıkta da doğru olduğunu söyler.

::: theorem thm:lopc-abel-equation (Abel denkleminin çözümü) {lean="none: Mathlib has no theorem on Abel's integral equation"}
$0 < \alpha < 1$ ve $T > 0$ olsun ve $g$, $[0, T]$ üzerinde mutlak sürekli olsun. O zaman $[0, T]$ üzerinde hemen hemen her yerde $I^\alpha f = g$ olan, ölçüsü 0 olan bir küme üzerindeki değerler dışında, tam olarak bir $f \in L^1[0, T]$ vardır. Bu fonksiyon şudur:
$$ f(t) = \frac{1}{\Gamma(1 - \alpha)} \Big( g(0) \, t^{-\alpha} + \int_0^t (t - u)^{-\alpha} g'(u) \, du \Big) . $$ {#eq:lopc-abel-solution}
Hemen hemen her yerde $I^{1 - \alpha} g$'nin türevidir de.
:::

::: proof
*Biriciklik.* $f \in L^1[0, T]$ olsun ve hemen hemen her yerde $I^\alpha f = g$ olsun. İki tarafa $I^{1 - \alpha}$ uygularız. @prop:lopc-fractional gereğince hemen hemen her $t$ için
$$ \int_0^t f(u) \, du = I^1 f(t) = I^{1 - \alpha} I^\alpha f(t) = I^{1 - \alpha} g(t) $$ {#eq:lopc-abel-step}
eşitliği vardır. Sol taraf $t$'ye göre süreklidir ve türevi hemen hemen her $t$ için $f(t)$'dir (@thm:ldiff-ftc). $g$ sürekli ve $I^{1 - \alpha} g(t) = \frac{1}{\Gamma(1 - \alpha)} \int_0^t w^{-\alpha} g(t - w) \, dw$ olduğundan sağ taraf da süreklidir. Demek ki @eq:lopc-abel-step her $t$ için geçerlidir ve $g$, $f$'yi hemen hemen her yerde, $I^{1 - \alpha} g$'nin türevi olarak, belirler.

*Varlık.* $f$, @eq:lopc-abel-solution içindeki fonksiyon olsun. $g' \in L^1[0, T]$ olduğundan ikinci terim $I^{1 - \alpha} g'$'dür ve @prop:lopc-fractional gereğince $L^1[0, T]$'dedir. $\alpha < 1$ olduğundan birinci terim integrallenebilirdir. $t > 0$ için $u = tw$ değişken değiştirmesi şunu verir:
$$ I^\alpha \Big\{ \frac{u^{-\alpha}}{\Gamma(1 - \alpha)} \Big\}(t) = \frac{1}{\Gamma(\alpha) \Gamma(1 - \alpha)} \int_0^1 (1 - w)^{\alpha - 1} w^{-\alpha} \, dw = 1 , $$ {#eq:lopc-abel-one}
çünkü integral @prop:gz-beta-gamma gereğince $\Gamma(\alpha) \Gamma(1 - \alpha)$'dır. @prop:lopc-fractional önermesinin ikinci maddesi gereğince hemen hemen her yerde $I^\alpha I^{1 - \alpha} g' = I^1 g'$'dür. Birlikte
$$ I^\alpha f(t) = g(0) + \int_0^t g'(u) \, du = g(t) $$
eşitliği, $g$ mutlak sürekli olduğundan (@thm:ldiff-ftc), hemen hemen her $t \in [0, T]$ için geçerlidir.
:::

::: example ex:lopc-abel (Abel problemi)
Bir boncuk düşey bir düzlemdeki bir eğri boyunca, durgun hâlde $h$ yüksekliğinden 0 yüksekliğindeki en alçak noktaya sürtünmesiz kayıyor. Her $h$ için $T(h)$ iniş süresini bildiğimizi varsayalım. Eğriyi bulabilir miyiz?

$S(y)$, eğrinin en alçak noktadan $y$ yüksekliğine kadar uzunluğu olsun ve $\kappa$ yer çekimi ivmesi olsun. $y$ yüksekliğinde boncuğun sürati $\sqrt{2\kappa (h - y)}$'dir. Demek ki
$$ T(h) = \int_0^h \frac{S'(y)}{\sqrt{2\kappa (h - y)}} \, dy , \qquad \text{yani} \qquad I^{1/2} S' = \sqrt{\frac{2\kappa}{\pi}} \; T , $$
çünkü $\Gamma(\frac12) = \sqrt\pi$'dir. Bu, $\alpha = \frac12$ ile Abel denklemidir. Mutlak sürekli bir $T$ için @thm:lopc-abel-equation şunu verir:
$$ S'(y) = \frac{\sqrt{2\kappa}}{\pi} \Big( \frac{T(0)}{\sqrt y} + \int_0^y \frac{T'(h)}{\sqrt{y - h}} \, dh \Big) . $$ {#eq:lopc-abel-curve}
Örneğin $T(h) = T_0 + bh$ için $S'(y) = \frac{\sqrt{2\kappa}}{\pi} \big( T_0 y^{-1/2} + 2b \, y^{1/2} \big)$'dir.

İniş süresi eşit olan eğri nedir? Şimdi her $h$ için $T(h) = T_0$'dır ve $a = \frac{\kappa T_0^2}{\pi^2}$ ile $S'(y) = \sqrt{2a/y}$'dir. Demek ki $S(y)^2 = 8ay$'dir. Yatay bir $x$ koordinatı $S'(y) \ge 1$ olduğu sürece, yani $y \le 2a$ için vardır. Eğri şudur:
$$ x = a (\varphi + \sin\varphi) , \qquad y = a (1 - \cos\varphi) \qquad (0 \le \varphi \le \pi) , $$
bir sikloidin bir kemerinin yarısı. Bunu kontrol etmek için $dx^2 + dy^2 = 2a^2 (1 + \cos\varphi) \, d\varphi^2 = 4a^2 \cos^2\frac\varphi2 \, d\varphi^2$ olduğuna dikkat edin. Demek ki $S = 4a \sin\frac\varphi2$ ve $S^2 = 16a^2 \sin^2\frac\varphi2 = 8ay$'dir.

Bölümün başındaki @fig:lopc-abel bu eğri üzerinde dört boncuk gösteriyor. Eğri boyunca ivme $-\kappa \frac{dy}{dS} = -\frac{\kappa}{4a} S$'dir. Demek ki $\omega = \sqrt{\kappa/(4a)}$ ile $S(t) = S_0 \cos\omega t$'dir ve her boncuk $\frac{\pi}{2\omega} = \pi \sqrt{a/\kappa} = T_0$ süresi sonra ulaşır.
:::

Ölçülmüş verilerle $g'$ üzerindeki integral iyi bir yol değildir, çünkü $g'$ bilinmez. Program denklemin kendisini çözer. $f$'yi, uzunluğu $h = \frac Tn$ olan $n$ aralığın her birinde sabit alır ve $t_i = ih$ noktalarında eşitlik ister. Çekirdeğin bir aralık üzerindeki integrali bilinmektedir, dolayısıyla
$$ \frac{h^\alpha}{\Gamma(\alpha + 1)} \sum_{j=1}^{i} \big( (i - j + 1)^\alpha - (i - j)^\alpha \big) f_j = g(t_i) \qquad (i = 1, \dots, n) . $$ {#eq:lopc-abel-steps}
$j = i$ olan terimin çarpanı 1'dir, dolayısıyla $f_1, f_2, \dots$'yi sırayla buluruz.

```go file=examples/N23/laplace/abel.go region=abel
w := math.Gamma(alpha+1) / math.Pow(h, alpha)
for i := range f {
    s := w * g(float64(i+1)*h)
    for j := 0; j < i; j++ {
        k := float64(i - j)
        s -= (math.Pow(k+1, alpha) - math.Pow(k, alpha)) * f[j]
    }
    f[i] = s
}
```

$\alpha = \frac12$ ve $g = 1$ sabiti için çözüm $\frac{1}{\sqrt{\pi t}}$'dir. $[0, 1]$ üzerinde $n = 100$ aralıkla son değer $0.567028$'dir ve çözümün son aralığın ortasındaki değeri $0.565605$'tir. Fark $0.0014$'tür ve $n = 200$ ile $0.0007$'dir.

N24 cildi böyle denklemleri başka çekirdeklerle ve mutlak sürekli olmayan verilerle daha ileri inceler. Ayrıca eğimi sürekli olan ve iniş süreleri eşit olan bir kaydırağın bir sikloidin bir yayı olduğunu ispatlar.

## Titchmarsh teoremi

::: remark rem:lopc-titchmarsh (Sıfır böleni olmayan bir çarpım)
İspatsız ifade ettiğimiz ve bu bölümde hiçbir şeyin bağlı olmadığı teorem **Titchmarsh evrişim teoremi** (Titchmarsh convolution theorem) adını taşır [@titchmarsh1926]. $T > 0$ ve $f, g \in L^1[0, T]$ olsun ve
$$ \int_0^t f(t - u) \, g(u) \, du = 0 \qquad \text{hemen hemen her noktada, } t \in [0, T] . $$
O zaman $\lambda + \mu \ge T$ olan öyle $\lambda, \mu \in [0, T]$ vardır ki $[0, \lambda]$ üzerinde hemen hemen her yerde $f = 0$ ve $[0, \mu]$ üzerinde hemen hemen her yerde $g = 0$'dır.
:::

Demek ki $f$ ve $g$, $[0, \infty)$ üzerinde yerel integrallenebilirse ve $f * g = 0$ ise bunlardan biri hemen hemen her yerde 0'dır. İkisinin de bir yerde mutlak yakınsayan bir dönüşümü varsa bu kolaydır: bir yarı düzlemde $F G = 0$'dır, dolayısıyla orada $F = 0$ ya da $G = 0$'dır. Teorem büyüme üzerine hiçbir koşul gerektirmez. $[0, \infty)$ üzerindeki sürekli fonksiyonların, çarpım olarak evrişimle, sıfır böleni olmayan bir halka oluşturduğunu söyler. Böyle bir halkanın bir kesirler cismi vardır. Bu cisimde integrasyon operatörüne bölünebilir ve $p$ sembolünün hiçbir dönüşüm olmadan bir anlamı vardır.

::: check chk:lopc-operational
1. $f = 1$ için $I^{1/2} I^{1/2} f$'yi, $I^{1/2} f$'yi hesaplamadan bulun.
2. $[0, 1]$ üzerinde $I^{1/2} f(t) = t$ denklemini çözün.
3. Hangi fonksiyonun dönüşümü $\frac{s + 3}{s^2 + 3s + 2}$'dir?
:::
