---
title: Otonom denklemler ve faz doğrusu
source: content/N4-ordinary-differential-equations/01-first-order/05-foe-phase-line.md
source_hash: "e2266565"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y' = ry(1 - y/K)$ lojistik denkleminin sağ tarafı $t$'ye bağlı değildir. Böyle denklemlerde yön alanı her düşey doğru üzerinde aynıdır ve tek bir doğru üzerindeki bir resim bütün çözümleri anlatır. Bu kısım bu ifadeyi kesin hâle getirir.

::: definition def:foe-autonomous (Otonom denklem)
Sağ tarafı $t$'ye değil yalnızca $y$'ye bağlı olan $y' = f(y)$ denklemine **otonom denklem** (autonomous equation) denir. $f$'yi açık bir $I$ aralığında $C^1$ sınıfından alırız. Böylece $f$ yerel Lipschitz olur ve @thm:picard-lindelof, $\mathbb{R} \times I$ kümesinin her noktasından geçen tek bir çözüm verir.
:::

::: lean def:foe-autonomous
:::

$y$ otonom bir denklemin çözümüyse, her $t \mapsto y(t - s)$ kayması da çözümdür, çünkü $\frac{d}{dt} y(t - s) = f(y(t - s))$ olur. Dolayısıyla $y(t_0) = y_0$ koşulunu sağlayan çözümler, $y(0) = y_0$ koşulunu sağlayan çözümün kaymalarıdır ve başlangıç zamanı olarak $0$'ı incelemek yeterlidir.

::: definition def:foe-equilibrium (Denge noktası)
$f(c) = 0$ olan bir $c \in I$ noktasına $y' = f(y)$ denkleminin **denge noktası** (equilibrium) denir. O zaman $y = c$ sabit fonksiyonu bir çözümdür; bu çözüme denge çözümü denir.
:::

::: lean def:foe-equilibrium
:::

## Tek bir çözümün davranışı

::: theorem thm:foe-phase-line (Otonom bir denklemin çözümleri)
$f$, açık bir $I$ aralığında $C^1$ sınıfından olsun ve $y$, $y' = f(y)$ denkleminin $y(0) = y_0$ koşulunu sağlayan, en geniş varlık aralığındaki bir çözümü olsun.

1. $f(y_0) = 0$ ise $y$, $y_0$ sabitidir.
2. $f(y_0) \ne 0$ ise her $t$ için $f(y(t))$'nin işareti $f(y_0)$'ın işaretiyle aynıdır ve $y$ kesin monotondur.
3. $a < y_0 < b$ denge noktaları olsun ve $(a, b)$ üzerinde $f > 0$ olsun. O zaman $y$ her $t \in \mathbb{R}$ için vardır, artandır, $t \to \infty$ iken $y(t) \to b$ ve $t \to -\infty$ iken $y(t) \to a$ olur. $(a, b)$ üzerinde $f < 0$ ise $a$ ile $b$'nin rollerinin yeri değiştirilerek aynısı geçerlidir.
:::

::: proof
1. $y_0$ sabiti bir çözümdür ve çözümler tektir.

2. Bir $t_1$ için $f(y(t_1)) = 0$ ise $y(t_1)$ bir denge noktasıdır ve teklikten $y$, $y(t_1)$ sabitidir. O zaman $f(y_0) = 0$ olur, ki bu yanlıştır. Demek ki sürekli $t \mapsto f(y(t))$ fonksiyonunun sıfırı yoktur ve ara değer teoremi gereğince işaretini korur. $y' = f(y)$ olduğundan $y$ kesin monotondur.

3. Çözüm, 2. madde gereğince $a$ ya da $b$'ye ulaşamaz, bu yüzden $(a, b)$ içinde kalır ve artar. $L$, $f$'nin $[a, b]$ üzerindeki Lipschitz sabiti olsun. Şunu tanımlayalım:
$$ G(z) = \int_{y_0}^{z} \frac{ds}{f(s)} \qquad (a < z < b) . $$ {#eq:foe-time-map}
Zincir kuralı gereğince $\frac{d}{dt} G(y(t)) = y'(t)/f(y(t)) = 1$ olur, dolayısıyla varlık aralığındaki her $t$ için $G(y(t)) = t$ olur. Şimdi $s < b$ için $0 < f(s) = f(s) - f(b) \le L (b - s)$ olduğundan şu bulunur:
$$ G(z) \ge \int_{y_0}^{z} \frac{ds}{L (b - s)} = \frac{1}{L} \ln \frac{b - y_0}{b - z} \to \infty \quad (z \to b) . $$
Çözüm her $t$ için vardır. Bunu görmek için $[a, b]$ üzerinde $g = f$, dışında $g = 0$ alalım. $f(a) = f(b) = 0$ olduğundan $g$ sürekli ve bütün $\mathbb{R}$ üzerinde $L$ sabitiyle Lipschitz süreklidir. Bu yüzden @thm:cmap-picard-lindelof gereğince $y' = g(y)$ denkleminin her $[-T, T]$ aralığında $y(0) = y_0$ koşulunu sağlayan bir çözümü vardır. $g$ için 2. madde gereğince bu çözüm $g = f$ olan $(a, b)$ içinde kalır, yani bizim çözümümüzdür. $y$ artan ve sınırlı olduğundan $t \to \infty$ iken bir $y_\infty \le b$ limiti vardır. $y_\infty < b$ olsaydı her $t$ için $G(y(t)) \le G(y_\infty) < \infty$ olurdu ve bu $G(y(t)) = t$ ile çelişirdi. Demek ki $y_\infty = b$. $-\infty$'daki limit, $f(s) - f(a) \le L(s - a)$ kullanılarak aynı argümanla $a$ bulunur.
:::

Üçüncü madde, denge noktalarında Lipschitz koşulunu kullanır. Bu koşul olmadan bir çözüm bir denge noktasına sonlu zamanda ulaşabilir; @exr:foe-continuous-f alıştırmasında bu, $y' = -2\sqrt{|y|}$ için gösterilir.

$G(y(t)) = t$ formülü, $dy/f(y) = dt$ değişkenlerine ayrılabilir denkleminin çözümüdür. Teorem onu yalnızca zamanı ölçmek için kullanır ve $G$'yi tersine çevirmemiz gerekmez.

## Faz doğrusu

@thm:foe-phase-line gereğince her çözümün davranışı, denge noktaları ve aralarında $f$'nin işareti ile belirlenir. Bunu bir doğru üzerinde çizeriz. $y' = f(y)$ denkleminin **faz doğrusu** (phase line), denge noktalarının nokta olarak işaretlendiği ve denge noktaları arasındaki her aralıkta bir ok bulunan $I$ aralığıdır: $f > 0$ olan yerde yukarı, $f < 0$ olan yerde aşağı doğru.

::: example ex:foe-phase-line (Bir kübik)
$y' = y(1 - y)(y - 2)$ için denge noktaları $0$, $1$ ve $2$'dir. $f$'nin işareti $(-\infty, 0)$ üzerinde $+$, $(0, 1)$ üzerinde $-$, $(1, 2)$ üzerinde $+$ ve $(2, \infty)$ üzerinde $-$'dir. Bu yüzden $0$ ile $1$ arasındaki çözümler azalarak $0$'a, $1$ ile $2$ arasındaki çözümler artarak $2$'ye yakınsar; zamanda geriye doğru ikisi de $1$'e yakınsar. $2$'nin üstündeki bir çözüm azalarak $2$'ye, $0$'ın altındaki bir çözüm artarak $0$'a yakınsar; zamanda geriye doğru ikisi de, $y' = -y^3$ için olduğu gibi, sonlu zamanda sonsuza ıraksar. @fig:foe-phase-line içindeki resim faz doğrusunu çözümlerin solunda gösterir.
:::

::: figure fig:foe-phase-line {fig=n4-foe-phase-line width=0.8}
$y' = y(1 - y)(y - 2)$ denkleminin çözümleri ve faz doğrusu (solda). $0$ ve $2$ denge noktaları çeker, $1$ denge noktası iter. Çözümler, denge noktaları arasındaki her bantta birbirinin kaymalarıdır.
:::

İki yandaki yakın çözümler de $c$'ye yakınsıyorsa $c$ denge noktasına [çukur]{.idx}, iki yanda da uzaklaşıyorsa [kaynak]{.idx} denir. Çözümler bir yanda $c$'ye yakınsayıp öbür yanda uzaklaşıyorsa denge noktası [yarı kararlı]{.idx}dır. Bu sözcükler, Bölüm 10'un sistemler için tanımladığı kararlılığın yerel sürümleridir.

::: proposition prop:foe-sign-test (Türev testi)
$c$, $y' = f(y)$ denkleminin bir denge noktası olsun. $f'(c) < 0$ ise $c$ bir çukurdur. $f'(c) > 0$ ise $c$ bir kaynaktır.
:::

::: proof
$f'(c) < 0$ ise $y \to c$ iken $f(y)/(y - c) \to f'(c) < 0$ olur. Bu yüzden öyle bir $\delta > 0$ vardır ki $(c - \delta, c)$ üzerinde $f > 0$ ve $(c, c + \delta)$ üzerinde $f < 0$ olur. @thm:foe-phase-line teoreminin 3. maddesi gereğince bu iki aralıkta başlayan çözümler $c$'ye yakınsar. $f'(c) > 0$ durumu, işaretler ters çevrilip $-\infty$'daki limit alınarak aynı biçimde görülür.
:::

$f'(c) = 0$ olduğunda test hiçbir şey söylemez. $y' = -y^3$, $y' = y^3$ ve $y' = y^2$ denklemlerinin üçünde de $f'(0) = 0$'dır ve $0$ sırasıyla bir çukur, bir kaynak ve bir yarı kararlı denge noktasıdır. Bir çukurun yakınında $y' = f(y)$ denkleminin bir çözümü $y - c \approx C e^{f'(c) t}$ sağlar, dolayısıyla $-f'(c)$ sayısı yaklaşma hızıdır. $y' = -y^3$ için yaklaşma her üstel yaklaşmadan yavaştır: $y = 1/\sqrt{2t + 1}$ çözümü $t^{-1/2}$ gibi $0$'a yakınsar.

::: pitfall pit:foe-equilibrium-in-time
Bir çözüm bir çukura sonlu zamanda ulaşmaz ve teorem bunu ispatlar: $c$'den geçen tek çözüm denge çözümüdür. Sayısal çözümlerin grafikleri çoğu zaman denge noktasına ulaşıyor gibi görünür, çünkü uzaklık çizginin kalınlığının altına düşer. “Çözüm $t = 3$ anında $c$'ye ulaşır” iddiası, $f$ fonksiyonunun $c$ yakınında Lipschitz olduğu her durumda yanlıştır.
:::

## Avlanma

$y$, taşıma kapasitesi biriminde bir balık nüfusu olsun. Nüfus $1$ hızında lojistik olarak büyüsün ve balıklar sabit bir $h \ge 0$ hızıyla avlansın:
$$ y' = y (1 - y) - h . $$ {#eq:foe-harvest}
Denge noktaları $y^2 - y + h = 0$ denkleminin çözümleridir. $h < \tfrac14$ için iki denge noktası vardır:
$$ y_\pm = \frac{1 \pm \sqrt{1 - 4h}}{2} , $$
Bunların arasında $f > 0$ olur. Bu yüzden büyük olan $y_+$ bir çukur, küçük olan $y_-$ bir kaynaktır. $y_-$'nin üstündeki bir nüfus hayatta kalır ve $y_+$'ya yakınsar. $y_-$'nin altındaki bir nüfus azalır ve sonlu zamanda $0$'a ulaşır; yani balıkçılık çöker. $h = 0.16$ için iki denge noktası $0.2$ ve $0.8$'dir. @fig:foe-harvest içindeki resim bu durumu ve daha büyük iki hızı gösterir.

::: figure fig:foe-harvest {fig=n4-foe-harvest width=1.0}
$y' = y(1 - y) - h$ denkleminin $h = 0.16$ (solda), $h = 0.25$ (ortada) ve $h = 0.3$ (sağda) için çözümleri. $h = \tfrac14$ olduğunda çukur ve kaynak $y = \tfrac12$'de birleşir, sonra kaybolur ve bütün çözümler $0$'a ulaşır.
:::

$h = \tfrac14$ için iki denge noktası $\tfrac12$'de birleşir. Orada $f'(\tfrac12) = 0$'dır ve denge noktası yarı kararlıdır. $h > \tfrac14$ için denge noktası yoktur, her yerde $f < 0$'dır ve her nüfus yok olur. Nüfusun sonsuza dek kaldırabileceği en büyük av $h = \tfrac14$'tür, yani $y(1 - y)$'nin maksimumudur. $y' = ry(1 - y/K)$ lojistik denkleminin birimlerinde bu $rK/4$'tür ve buna [en büyük sürdürülebilir verim]{.idx} denir. Bu hızda işletilen bir balıkçılık sınırdadır: balık sayısındaki küçük bir kayıp nüfusu yarı kararlı noktanın altına iter ve nüfus çöker. $h = \frac14$ değerindeki değişim, bir sonraki kısmın konusudur.

::: check chk:foe-phase-line
1. $y' = \sin y$ denkleminin faz doğrusunu çizin ve denge noktalarını sınıflandırın.
2. $y' = y^2(1 - y)$ için türev testi hangi denge noktasında sonuç vermez ve bu noktanın türü nedir?
3. @eq:foe-harvest denkleminde $h = 0.16$ ve $y(0) = 0.1$ ise nüfus hayatta kalır mı?
:::
