---
title: Bir çubukta ısı ve büyük zamanlar
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/08-lopc-heat.md
source_hash: "893a2795"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sıcak bir uç

Uzun bir çubuğun sıcaklığı 0'dır. 0 zamanında $x = 0$ ucu 1 sıcaklığına getirilir ve orada tutulur. $t$ zamanı sonra $x$ uzaklığındaki $u(x, t)$ sıcaklığı nedir? Uygun birimlerle problem şudur:
$$ u_t = u_{xx} \quad (x > 0 , \ t > 0) , \qquad u(x, 0) = 0 , \qquad u(0, t) = 1 . $$ {#eq:lopc-heat-problem}
$t$'ye göre dönüşümü alırız ve buna izin olup olmadığını henüz sormayız. $U(x, s) = \mathcal{L}\{u(x, \cdot)\}(s)$ ile denklem $s U = U_{xx}$ olur ve uçtaki koşul $U(0, s) = \frac1s$ olur. Büyük $x$ için sınırlı kalan çözüm $U = \frac1s e^{-x\sqrt s}$'dir. Hangi fonksiyonun dönüşümü budur? Cevapta tamamlayıcı hata fonksiyonu (@def:gmfn-erf) vardır.

::: proposition prop:lopc-heat (Isı denkleminden iki dönüşüm) {lean="none: Mathlib has no transform of the complementary error function"}
$x > 0$ olsun ve $\sqrt s$ esas kök olsun. $\operatorname{Re} s > 0$ için
$$ \int_0^\infty e^{-st} \, \frac{x}{2\sqrt\pi \, t^{3/2}} \, e^{-x^2/(4t)} \, dt = e^{-x\sqrt s} , \qquad \int_0^\infty e^{-st} \operatorname{erfc}\Big( \frac{x}{2\sqrt t} \Big) \, dt = \frac{e^{-x\sqrt s}}{s} . $$ {#eq:lopc-heat}
:::

::: proof
*Bir integral.* $b > 0$ için $K(b) = \int_0^\infty e^{-v^2 - b^2/v^2} \, dv$ olsun. $v^2 + \frac{b^2}{v^2} = \big( v - \frac bv \big)^2 + 2b$ olduğundan
$$ e^{2b} K(b) = \int_0^\infty e^{-(v - b/v)^2} \, dv = \int_0^\infty e^{-(v - b/v)^2} \, \frac{b}{v^2} \, dv , $$
burada ikinci biçim $v \to \frac bv$ değişken değiştirmesinden gelir. İki biçimin ortalamasını alırız. $w = v - \frac bv$ fonksiyonu, $dw = \big( 1 + \frac{b}{v^2} \big) dv$ ile, $-\infty$'dan $\infty$'a artar. Demek ki $e^{2b} K(b) = \frac12 \int_{-\infty}^\infty e^{-w^2} \, dw$'dir ve @thm:gaussian-integral gereğince
$$ K(b) = \frac{\sqrt\pi}{2} \, e^{-2b} . $$ {#eq:lopc-glasser}

*Birinci formül.* $t > 0$ için $h(t) = \frac{x}{2\sqrt\pi} t^{-3/2} e^{-x^2/(4t)}$ olsun. $v = \frac{x}{2\sqrt t}$ koyarız, dolayısıyla $t = \frac{x^2}{4v^2}$'dir ve $h(t) \, dt$, yönü tersine dönmüş olarak $\frac{2}{\sqrt\pi} e^{-v^2} \, dv$ olur. $s > 0$ için
$$ \int_0^\infty e^{-st} h(t) \, dt = \frac{2}{\sqrt\pi} \int_0^\infty e^{-v^2 - s x^2/(4v^2)} \, dv = \frac{2}{\sqrt\pi} \, K\Big( \frac{x\sqrt s}{2} \Big) = e^{-x\sqrt s} . $$
$h$ fonksiyonu $(0, \infty)$ üzerinde integrallenebilirdir ve integrali 1'dir. Demek ki dönüşümü $\operatorname{Re} s > 0$ için holomorftur ve $e^{-x\sqrt s}$ de orada holomorftur. Özdeşlik teoremi (@thm:cif-identity) gereğince formül $\operatorname{Re} s > 0$ için geçerlidir.

*İkinci formül.* $(0, t]$ üzerinde aynı değişken değiştirmesi şunu verir:
$$ \int_0^t h(w) \, dw = \frac{2}{\sqrt\pi} \int_{x/(2\sqrt t)}^\infty e^{-v^2} \, dv = \operatorname{erfc}\Big( \frac{x}{2\sqrt t} \Big) . $$ {#eq:lopc-heat-primitive}
Ters türev kuralı gereğince dönüşümü $\frac1s e^{-x\sqrt s}$'dir.
:::

::: example ex:lopc-heat (Sıcaklık)
$u(x, t) = \operatorname{erfc}\big( \frac{x}{2\sqrt t} \big)$ olsun. Bu fonksiyona giden yol biçimseldi, dolayısıyla onu doğrudan kontrol ederiz. @eq:lopc-heat-primitive gereğince $u_t = \frac{x}{2\sqrt\pi} t^{-3/2} e^{-x^2/(4t)}$'dir. Ayrıca $u_x = -\frac{1}{\sqrt{\pi t}} e^{-x^2/(4t)}$'dir ve bunun $x$'e göre türevi $u_t$ ile aynı fonksiyondur. Demek ki $x, t > 0$ için $u_t = u_{xx}$'tir. Sabit $x > 0$ için $t \to 0+$ iken $u \to 0$'dır ve sabit $t > 0$ için $x \to 0+$ iken $u \to 1$'dir. $x = t = 0$ köşesinde limit yoktur, çünkü $u$ yalnızca $\frac{x}{\sqrt t}$'ye bağlıdır.

$x = 1$ ve $t = 1$'de sıcaklık $\operatorname{erfc}\big( \frac12 \big) = 0.4795001222$'dir. 2 uzaklığında aynı sıcaklık 4 zamanında gelir. @fig:lopc-heat $u$'yu dört zamanda gösteriyor.
:::

::: figure fig:lopc-heat {fig=n23-lopc-heat width=0.85}
$t = 0.1$, $0.5$, $2$ ve $8$ zamanlarında, $0 \le x \le 6$ için yarı doğrudaki $u(x, t) = \operatorname{erfc}\big( \frac{x}{2\sqrt t} \big)$ sıcaklığı. Dört eğri de 1 değerinde başlar. Her birinin oradaki eğimi $-\frac{1}{\sqrt{\pi t}}$'dir. Noktalar, sıcaklığı $\operatorname{erfc}(\frac12)$ olan, $x = \sqrt t$'deki noktalardır.
:::

$u$'nun bir çözüm olduğunu öne sürüyoruz, biricik çözüm olduğunu değil. Biçimsel yöntem sınırlı bir çözüm buldu, çünkü $U$'nun var olduğunu ve $x$'e göre sınırlı kaldığını varsaydı. Büyüme üzerine bir koşul olmadan başkaları da vardır. $v$, Tychonoff'un bütün doğru üzerindeki çözümü (@exr:fpde-tychonoff) olmak üzere $w = \partial_x v$ olsun. O zaman $w$ ısı denklemini çözer ve $v$, $x$'e göre çift fonksiyon olduğundan $w(x, 0) = 0$ ve $w(0, t) = 0$'dır. Ama $w$ 0 değildir ve $u + w$ de @eq:lopc-heat-problem problemini çözer.

## Büyük zamanlar

Çoğu kez $F$ bilinir, $f$ bilinmez ve büyük $t$ için $f(t)$'yi isteriz. Rasyonel bir $F$ için cevabı gerçek kısmı en büyük olan kutuplar verir. $F$'nin 0'da bir dal noktası varsa ve negatif eksenin dışında başka tekilliği yoksa $F$'nin 0'daki davranışı belirleyicidir. Bu, @sec:asxp-loop kısmının verdiği sözdü. Bromwich doğrusunu o kısmın $H_{r,\eta}$ ilmeğine bükeriz.

::: theorem thm:lopc-large-time (Büyük zamanlar) {lean="none: Mathlib has no asymptotic theorem for inverse Laplace transforms"}
$f$, $[0, \infty)$ üzerinde yerel integrallenebilir olsun ve $F$ dönüşümü en az bir noktada yakınsasın. $F$'nin $|\operatorname{Arg} s| < \pi$'ye, yine $F$ diyeceğimiz holomorf bir devamı olsun. $0 < \eta < \frac\pi2$ olsun ve şunları varsayalım:

1. $|\operatorname{Arg} s| \le \pi - \eta$ için düzgün olarak, $|s| \to \infty$ iken $F(s) \to 0$'dır;
2. $\lambda_0 < \lambda_1 < \cdots$ ve $\lambda_n \to \infty$ olan gerçek sayılarla, $|\operatorname{Arg} s| \le \pi - \eta$ için düzgün olarak, $s \to 0$ iken $F(s) \sim \sum_{n \ge 0} a_n s^{\lambda_n - 1}$'dir.

O zaman $f$, $(0, \infty)$ üzerinde hemen hemen her yerde şu sürekli fonksiyonla uyuşur:
$$ J(t) = \frac{1}{2\pi i} \int_{H_{r,\eta}} e^{ts} F(s) \, ds \qquad (t > 0) , $$ {#eq:lopc-loop}
burada $r > 0$ keyfîdir ve
$$ J(t) \sim \sum_{n=0}^\infty \frac{a_n}{\Gamma(1 - \lambda_n)} \, t^{-\lambda_n} \qquad (t \to \infty) . $$ {#eq:lopc-large-time}
$\lambda_n \in \{1, 2, 3, \dots\}$ olan terimler 0'dır.
:::

@sec:lopc-inversion kısmının ters çevirme teoremi $f$'ye uygulanmaz, çünkü $f$'nin sınırlı değişimli olması ve $F$'nin bir doğru üzerinde integrallenebilir olması gerekmez. Onu $f$'nin, dönüşümü $\frac{F(s)}{s^2}$ yeterince küçük olan ikinci ters türevine uygularız. Sonra iki kez türev alırız.

::: proof
$\varphi(t) = \int_0^t \int_0^w f(u) \, du \, dw$ olsun. $f$'nin dönüşümü gerçek bir $s_0 > 0$'da yakınsar. @eq:lopc-primitive-bound gereğince $f_1(t) = \int_0^t f$ fonksiyonu $O(e^{s_0 t})$'dir, $\varphi$ de öyledir. Ters türev kuralını iki kez kullanırız. $\operatorname{Re} s > s_0$ için $\varphi$'nin dönüşümü mutlak yakınsar ve $\frac{F(s)}{s^2}$'dir. $c > s_0$ ve $t > 0$'ı sabitleyelim. $\varphi$ fonksiyonunun sürekli bir türevi, $f_1$, vardır, dolayısıyla $t$ yakınında sınırlı değişimlidir. @thm:lopc-bromwich gereğince
$$ \varphi(t) = \lim_{R \to \infty} \frac{1}{2\pi i} \int_{c - iR}^{c + iR} e^{ts} \, \frac{F(s)}{s^2} \, ds . $$

*Doğrudan ilmeğe.* $r < c$ alalım. Doğrunun $|s| \le R$ içindeki kısmını $H_{r,\eta}$'nın $|s| \le R$ içindeki kısmıyla karşılaştırırız. Uçları $|s| = R$ çemberinin iki yayı birleştirir. Aralarındaki bölge, $e^{ts} F(s) s^{-2}$'nin holomorf olduğu yarıklı düzlemdedir, dolayısıyla Cauchy teoremi uygulanır. Yaylar üzerinde $\operatorname{Re} s \le c$'dir, dolayısıyla $|e^{ts}| \le e^{ct}$'dir ve 1. varsayım gereğince büyük $R$ için $|F(s)| \le 1$'dir. Demek ki yayların katkısı en çok $2\pi R \cdot \frac{e^{ct}}{R^2}$'dir ve bu 0'a yakınsar. Doğrunun $|s| = R$ ile $|{\operatorname{Im} s}| = R$ arasında kesilip atılan kısmının uzunluğu sınırlıdır ve katkısı $O(R^{-2})$'dir. Demek ki
$$ \varphi(t) = \frac{1}{2\pi i} \int_{H_{r,\eta}} e^{ts} \, \frac{F(s)}{s^2} \, ds \qquad (t > 0) . $$ {#eq:lopc-second-primitive}

*İki türev.* İlmek üzerinde $|s| \ge r$'dir ve $F$, sürekli olduğundan ve sonsuzda 0'a yakınsadığından, bir $B$ sabitiyle sınırlıdır. İki ışın üzerinde $|e^{ts}| = e^{-t|s|\cos\eta}$'dır. $t \ge t_1 > 0$ olsun. İntegrandın $t$'ye göre 2 mertebesine kadar türevleri ışınlar üzerinde en çok $B (1 + r^{-2}) \, e^{-t_1 |s| \cos\eta}$'dır ve sınırlı $t$ için yay üzerinde sınırlıdır. Demek ki integral altında iki kez türev alabiliriz (@thm:mct-parameter-derivative) ve sonuç süreklidir. Bu, @eq:lopc-loop içindeki $J$ ile $(0, \infty)$ üzerinde $\varphi'' = J$ verir.

*$f$ fonksiyonu.* $\varphi' = f_1$'dir ve $f_1$'in türevi hemen hemen her yerde $f$'dir (@thm:ldiff-ftc). Demek ki hemen hemen her yerde $f = J$'dir.

*Açılım.* 1. varsayım gereğince $F$, kapalı sektörde $|s| \ge 1$ için sınırlıdır. Demek ki @thm:asxp-loop $c = 0$ ile $F$'ye uygulanır. $J(t)$'nin $r$'ye bağlı olmadığını söyler ve @eq:lopc-large-time açılımını verir.
:::

::: example ex:lopc-large-time ($\frac{1}{s + \sqrt s}$'nin ters dönüşümü)
$F(s) = \frac{1}{s + \sqrt s} = \frac{1}{\sqrt s (1 + \sqrt s)}$ olsun. Yarıklı düzlemde $\operatorname{Re} \sqrt s > 0$'dır, dolayısıyla $|1 + \sqrt s| \ge 1$'dir ve $F$, $|F(s)| \le |s|^{-1/2}$ ile holomorftur. $|s| < 1$ için
$$ F(s) = \sum_{n=0}^\infty (-1)^n s^{(n - 1)/2} , \qquad \lambda_n = \frac{n + 1}{2} , \quad a_n = (-1)^n . $$
$n$ terimden sonraki kalan $\frac{(-1)^n s^{(n-1)/2}}{1 + \sqrt s}$'dir, dolayısıyla açılım düzgündür. $n$'nin tek sayı olduğu terimler 0 verir. $\Gamma(\frac12) = \sqrt\pi$, $\Gamma(-\frac12) = -2\sqrt\pi$ ve $\Gamma(-\frac32) = \frac43 \sqrt\pi$ ile, $f$ ters dönüşümü şunu sağlar:
$$ f(t) = \frac{1}{\sqrt{\pi t}} - \frac{1}{2\sqrt\pi \, t^{3/2}} + \frac{3}{4\sqrt\pi \, t^{5/2}} + O(t^{-7/2}) \qquad (t \to \infty) . $$

$F$ bir dönüşüm müdür, öyleyse neyin dönüşümüdür? $f(t) = e^t \operatorname{erfc}(\sqrt t)$ olsun. O zaman $f' = f - \frac{1}{\sqrt{\pi t}}$ ve $f(0) = 1$'dir. $y \ge 0$ için $e^{y^2} \operatorname{erfc}(y) = \frac{2}{\sqrt\pi} \int_0^\infty e^{-w^2 - 2yw} \, dw \le 1$ olduğundan $f$ sınırlıdır. Demek ki @eq:lopc-derivative-rule ve $\int_0^\infty t^{-1/2} e^{-st} \, dt = \sqrt{\pi/s}$ gereğince, $s > 1$ için $s F - 1 = F - s^{-1/2}$'dir. Bu, $F = \frac{1 - s^{-1/2}}{s - 1} = \frac{1}{s + \sqrt s}$ verir ve özdeşlik teoremi gereğince formül $\operatorname{Re} s > 0$ için geçerlidir.

| $t$ | bir terim | iki terim | üç terim | $f(t)$ |
| --- | --- | --- | --- | --- |
| 10 | 0.178412 | 0.169492 | 0.170830 | 0.170578 |
| 100 | 0.0564190 | 0.0561369 | 0.0561411 | 0.0561410 |
:::

::: pitfall pit:lopc-other-singularities (Sanal eksen üzerinde bir tekillik)
$F$'nin 0'daki davranışı ancak yarıklı düzlemde başka tekillik yoksa yeter. $F(s) = \frac{1}{\sqrt s \, (s^2 + 1)}$ fonksiyonu 0'da $s^{-1/2} + O(s^{3/2})$'dir ve bu, $f(t) \sim \frac{1}{\sqrt{\pi t}}$ olduğunu düşündürür. Ama $\pm i$'deki kutuplar, azalıp sönmeyen $2 \operatorname{Re} \frac{e^{it}}{2i\sqrt i} = \sin\big( t - \frac\pi4 \big)$ terimini ekler. Büyük $t$ için ana terim odur.
:::

::: check chk:lopc-heat
1. $x = 3$'teki sıcaklık hangi zamanda $\operatorname{erfc}(1) = 0.157299$'a ulaşır?
2. $F(s) = \frac{1}{1 + \sqrt s}$ olsun. Büyük $t$ için ters dönüşümünün ana terimini bulun.
3. $F(s) = e^{\sqrt s}$ için @thm:lopc-large-time teoreminin hangi varsayımı sağlanmaz? $F$ bir dönüşüm müdür?
:::
