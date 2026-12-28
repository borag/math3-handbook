---
title: "Ötelemeler, uzatmalar ve katlamalar"
source: content/S24-precalculus/02-new-from-old/04-nfo-transformations.md
source_hash: "0c2f4909"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir grafiğin [[vertical-shift|öteleme]] ya da [[vertical-stretch|uzatma]] ile değişmesi, doğrusal bir fonksiyonla bileşkedir. S17 bu hareketleri tek tek ele aldı. Bu kısım onları tek bir kuralda toplar, sonra mutlak değerle bileşke alır.

## Dört hareket için tek kural

$a$, $b$, $c$ ve $d$, $a \neq 0$ ve $b \neq 0$ olan sayılar olsun ve $g$ şu fonksiyon olsun:
$$ g(x) = a f(b(x - c)) + d. $$
İçteki $b(x - c)$, $x$'in doğrusal bir fonksiyonudur. Dıştaki $a u + d$ ise $u = f(\cdot)$ değerinin doğrusal bir fonksiyonudur. Yani $g$, üç fonksiyonun zinciridir: önce doğrusal, sonra $f$, sonra doğrusal.

::: proposition prop:nfo-move (Her noktanın gittiği nokta)
$(u, v)$, $f$'nin grafiğinin bir noktası ise $\left(c + \frac{u}{b},\ a v + d\right)$, $g$'nin grafiğinin bir noktasıdır. $g$'nin grafiğinin her noktası, bu yolla $f$'nin grafiğinin tek bir noktasından gelir.
:::

::: proof
$v = f(u)$ ve $x = c + \frac{u}{b}$ olsun. O zaman $b(x - c) = u$ olur, dolayısıyla $g(x) = a f(u) + d = a v + d$ bulunur. Tersine, $(x, y)$, $g$'nin grafiğinin bir noktası olsun ve $u = b(x - c)$ alalım. O zaman $x = c + \frac{u}{b}$ ve $y = a f(u) + d$ olur, yani $(x, y)$ noktası $(u, f(u))$ noktasından gelir.
:::

Kuralı iki yarıda okuyun. Yatayda $u \mapsto c + \frac{u}{b}$ önce $\frac{1}{b}$ çarpanıyla uzatır, sonra $c$ kadar öteler. Düşeyde $v \mapsto a v + d$ önce $a$ çarpanıyla uzatır, sonra $d$ kadar öteler. Negatif bir $b$ grafiği $y$ eksenine göre, negatif bir $a$ ise $x$ eksenine göre yansıtır.

::: example ex:nfo-population (Tavanı olan bir yolcu sayısı)
Bir kasaba yeni bir otobüs hattı açıyor. Başlangıçtan $t$ hafta sonraki günlük yolcu sayısı şu modelle veriliyor:
$$ R(t) = \frac{3000}{1 + e^{-0.5(t - 10)}}. $$
Bu, $L(x) = \frac{1}{1 + e^{-x}}$ lojistik fonksiyonu, $a = 3000$, $b = 0.5$, $c = 10$ ve $d = 0$ ile $a L(b(t - c))$ biçimindedir. $L$'nin $(0, \frac{1}{2})$ noktası $(10, 1500)$ noktasına gider: 10 hafta sonra hat, son yolcu sayısının yarısına ulaşmıştır. $\frac{1}{b} = 2$ çarpanıyla yatay uzatma büyüme hızını yarıya indirir, düşey uzatma ise tavanı 1'den 3000'e taşır. @fig:nfo-transform iki grafiği gösteriyor.
:::

::: figure fig:nfo-transform {fig=s24-nfo-transform width=0.95}
Solda: orta noktası $(0, \frac{1}{2})$ ve tavanı $y = 1$ olan $y = \frac{1}{1 + e^{-x}}$ lojistik fonksiyonu. Sağda: orta noktası $(10, 1500)$ noktasına, tavanı $R = 3000$ değerine taşınmış $R(t) = \frac{3000}{1 + e^{-0.5(t - 10)}}$ modeli.
:::

::: example ex:nfo-wave (Bir dalga)
$y = 2 \sin \left(3\left(x - \frac{\pi}{6}\right)\right) + 1$ grafiği, $a = 2$, $b = 3$, $c = \frac{\pi}{6}$ ve $d = 1$ olan sinüs dalgasıdır. [[amplitude|Genliği]] 2, periyodu $\frac{2\pi}{3}$'tür, $\frac{\pi}{6}$ kadar sağa ötelenmiştir ve [[midline|orta çizgisi]] $y = 1$'dir. $\sin$'in $(0, 0)$ sıfırı $(\frac{\pi}{6}, 1)$ noktasına, $(\frac{\pi}{2}, 1)$ tepesi ise $(\frac{\pi}{6} + \frac{\pi}{6}, 3) = (\frac{\pi}{3}, 3)$ noktasına gider.
:::

::: pitfall pit:nfo-factor-shift (Ötelemeyi okumadan önce $b$'yi parantez dışına alın)
$y = \sin (2x - \pi)$ grafiği $\pi$ kadar değil, $\frac{\pi}{2}$ kadar ötelenmiştir. Önce $2x - \pi = 2\left(x - \frac{\pi}{2}\right)$ yazın, sonra $c = \frac{\pi}{2}$ okuyun. Aynı biçimde $f(2x - 6) = f(2(x - 3))$ grafiği 3 kadar ötelenmiştir.
:::

## Mutlak değerle katlama

[[absolute-value-function|Mutlak değer]] bir fonksiyonun dışına ya da içine konabilir ve iki yer farklı grafikler verir.

1. $y = |f(x)|$. $f(x) \ge 0$ olduğu yerde hiçbir şey değişmez, $f(x) < 0$ olduğu yerde değerin işareti değişir. Yani grafiğin $x$ ekseninin altındaki parçaları yukarı yansıtılır.
2. $y = f(|x|)$. $x \ge 0$ için bu $f(x)$'tir. $x < 0$ için $f(-x)$'tir, yani simetrik noktasındaki değerdir. Böylece $f$ grafiğinin sağ yarısı korunur ve $y$ eksenine göre simetriği sol yarının yerine geçer.

::: proposition prop:nfo-fold (İki katlama)
Her $f$ fonksiyonu için $f(|x|)$ fonksiyonu çifttir ve $f$'nin tanım kümesindeki her $x$ için $|f(x)| \ge 0$ olur.
:::

::: proof
$|-x| = |x|$ olduğundan $f(|-x|) = f(|x|)$ olur. Mutlak değer de hiçbir zaman negatif değildir.
:::

::: example ex:nfo-abs-log (Logaritmanın iki katlaması)
Logaritma $0 < x < 1$ aralığında negatiftir. Bu yüzden $|\ln x|$ o parçayı yukarı yansıtır: grafiği büyük değerlerden $x = 1$'de 0'a iner, sonra $\ln x$'i izler. Öte yandan $\ln |x|$ her $x \neq 0$ için tanımlıdır ve grafiği, $\ln x$ grafiği ile onun solundaki simetriğinden oluşur. @fig:nfo-abs-log ikisini de gösteriyor. İçteki katlamanın tanım kümesini değiştirdiğine dikkat edin: $|\ln x|$ için $x > 0$ gerekir, ama $\ln |x|$ için yalnızca $x \neq 0$ gerekir.
:::

::: figure fig:nfo-abs-log {fig=s24-nfo-abs-log width=0.95}
Solda: $y = |\ln x|$, $y = \ln x$ (kesikli) grafiğinin eksenin altındaki parçasını yansıtır ve $(1, 0)$ noktasında bir köşesi vardır. Sağda: $y = \ln |x|$, $x \neq 0$ için tanımlıdır ve sol yarısı sağ yarısının simetriğidir.
:::

::: check chk:nfo-transformations
1. $y = 3 (x + 1)^2 - 4$ grafiğinin $y = x^2$ grafiğinden nasıl elde edildiğini anlatın. Tepe noktası nereye gider?
2. $y = -\cos (2x + \pi) + 3$ için genliği, periyodu, ötelemeyi ve orta çizgiyi bulun.
3. $y = |x^2 - 4|$ ve $y = |x|^2 - 4$ grafiklerini çizin. Hangisi $x^2 - 4$'e eşittir?
4. $e^x$ grafiğinin $(1, e)$ noktası, $2e^{3x - 6}$ grafiğinde nereye gider?
:::
