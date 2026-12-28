---
title: "Sinüs ve kosinüsün grafikleri"
source: content/S19-trigonometry/07-waves/01-wav-graphs.md
source_hash: "c9d6fe0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda sinüsün ve kosinüsün grafiklerini çizeceğiz ve grafiklerin gösterdiği şeyi ispatlayacağız: dalgalar kendini tekrar eder ve $-1$ ile 1 arasındaki her değeri alır.

## Çemberden grafiğe

$t$ sayısı, birim çember üzerinde $P(t) = (\cos t, \sin t)$ noktasını verir. $t$, 0'dan $2\pi$'ye büyürken nokta, $(1, 0)$ noktasından başlayarak çemberin çevresinde saat yönünün tersine bir kez döner. Yüksekliği $\sin t$, 0'dan $t = \frac{\pi}{2}$ için 1'e çıkar, $t = \pi$ için 0'dan geçerek $t = \frac{3\pi}{2}$ için $-1$'e iner ve $t = 2\pi$ için yeniden 0'a gelir. $y = \sin x$ grafiğini çizmek için çemberi açarız: @fig:wav-unwrap içindeki gibi $t$ yayını $x$ ekseni üzerine koyar ve yüksekliği koruruz.

::: figure fig:wav-unwrap {fig=s19-wav-unwrap width=0.95}
Birim çember üzerindeki $P(t)$ noktası ile grafiğin $(t, \sin t)$ noktası aynı yüksekliktedir.
:::

Bölüm 2'deki tam değerler grafiğin noktalarını verir. Radyan cinsinden:

| $x$ | 0 | $\frac{\pi}{6}$ | $\frac{\pi}{4}$ | $\frac{\pi}{3}$ | $\frac{\pi}{2}$ | $\frac{2\pi}{3}$ | $\frac{3\pi}{4}$ | $\frac{5\pi}{6}$ | $\pi$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\sin x$ | 0 | 0.5 | 0.71 | 0.87 | 1 | 0.87 | 0.71 | 0.5 | 0 |
| $\cos x$ | 1 | 0.87 | 0.71 | 0.5 | 0 | $-0.5$ | $-0.71$ | $-0.87$ | $-1$ |

$\pi < x < 2\pi$ için @prop:rad-symmetry içindeki $\sin(\pi + t) = -\sin t$ kuralı aynı değerleri ters işaretle verir. @prop:rad-repeat gereğince değerler, hem sağa hem sola doğru, her $2\pi$'de bir tekrar eder. @fig:wav-sine içindeki resim $-2\pi \le x \le 2\pi$ için grafiği gösteriyor.

::: figure fig:wav-sine {fig=s19-wav-sine width=0.95}
$y = \sin x$ grafiği. Uzunluğu $2\pi$ olan her aralıktan sonra kendini tekrar eder.
:::

## Periyodik fonksiyonlar

::: definition def:wav-periodic (Periyodik fonksiyon)
$f$ bir fonksiyon ve $p > 0$ bir sayı olsun. $f$'nin tanım kümesindeki her $x$ için $x + p$ ve $x - p$ sayıları tanım kümesinde olsun ve $f(x + p) = f(x)$ olsun. O zaman $f$ bir **periyodik fonksiyon**dur ve $p$, $f$'nin bir periyodudur. $f$'nin en küçük pozitif periyodu varsa, ona $f$ için **periyot** deriz.
:::

$p$, $f$'nin bir periyodu ise $f(x + 2p) = f(x + p) = f(x)$ olur. Yani $2p$, $3p$ ve $p$'nin her pozitif tam sayı katı da birer periyottur. Bu yüzden periyodik bir fonksiyonun çok sayıda periyodu vardır ve “periyot” en küçüğü demektir. Sabit bir fonksiyon periyodiktir ve her $p > 0$ onun bir periyodudur. En küçük periyodu yoktur, bu yüzden bizim anlamımızda periyodu yoktur.

::: theorem thm:wav-period (Sinüs ve kosinüsün periyodu)
Sinüs ve kosinüs periyodiktir ve her birinin periyodu $2\pi$'dir.
:::

::: proof
@prop:rad-repeat gereğince $2\pi$, iki fonksiyonun da bir periyodudur. $p > 0$, sinüsün bir periyodu olsun. O zaman $\sin\left(\frac{\pi}{2} + p\right) = \sin\frac{\pi}{2} = 1$ olur. Birim çemberde yüksekliği 1 olan tek nokta $(0, 1)$'dir. Demek ki $P\left(\frac{\pi}{2} + p\right) = P\left(\frac{\pi}{2}\right)$ olur ve iki açı esas ölçüleri eşit açılardır. Radyan cinsinden @prop:uci-coterminal gereğince bir $k$ tam sayısı için $p = 2k\pi$ olur. $p > 0$ olduğundan $k \ge 1$ ve $p \ge 2\pi$ bulunur.

Kosinüs için $p > 0$ bir periyot olsun. O zaman $\cos p = \cos 0 = 1$ olur. Birim çemberde $x = 1$ olan tek nokta $(1, 0)$'dır, yani $P(p) = P(0)$ olur ve yine $k \ge 1$ için $p = 2k\pi$ bulunur.
:::

## Değerler, sıfırlar ve en büyük değer

::: proposition prop:wav-range (Sinüs ve kosinüs $-1$ ile 1 arasındaki her değeri alır)
$-1 \le c \le 1$ olan her $c$ sayısı için $-\frac{\pi}{2} \le t \le \frac{\pi}{2}$ ve $\sin t = c$ olan bir $t$ sayısı, ayrıca $0 \le s \le \pi$ ve $\cos s = c$ olan bir $s$ sayısı vardır.
:::

::: proof
$Q = \left(\sqrt{1 - c^2}, c\right)$ olsun. Uzaklık formülüyle $OQ = \sqrt{1 - c^2 + c^2} = 1$ olur, yani $Q$ birim çember üzerindedir. Birinci koordinatı negatif değildir, bu yüzden $Q$, çemberin $(0, -1)$ ile $(0, 1)$ arasındaki sağ yarısındadır. $(1, 0)$ noktasından $Q$'ya giden yayın uzunluğu en çok $\frac{\pi}{2}$'dir. $c \ge 0$ ise saat yönünün tersine, $c < 0$ ise saat yönünde gidin. Bu, $|t| \le \frac{\pi}{2}$ ve $P(t) = Q$ olan bir $t$ sayısı verir, yani $\sin t = c$ olur. Kosinüs için çemberin üst yarısındaki $\left(c, \sqrt{1 - c^2}\right)$ noktasını kullanın. Bu nokta, $0 \le s \le \pi$ olan bir $s$ için $P(s)$'dir.
:::

@prop:uci-bounds gereğince değerler hiçbir zaman $[-1, 1]$ aralığının dışına çıkmaz. Yani sinüsün görüntü kümesi $[-1, 1]$ aralığıdır, kosinüsün görüntü kümesi de öyle.

::: proposition prop:wav-zeros (Sıfırlar ve uç değerler)
$k$ herhangi bir tam sayı olsun.

(a) $\sin x = 0$ eşitliği ancak ve ancak $x = k\pi$ ise sağlanır. $\cos x = 0$ eşitliği ancak ve ancak $x = \frac{\pi}{2} + k\pi$ ise sağlanır.

(b) $\sin x = 1$ eşitliği ancak ve ancak $x = \frac{\pi}{2} + 2k\pi$ ise sağlanır. $\sin x = -1$ eşitliği ancak ve ancak $x = -\frac{\pi}{2} + 2k\pi$ ise sağlanır.

(c) $\cos x = 1$ eşitliği ancak ve ancak $x = 2k\pi$ ise sağlanır. $\cos x = -1$ eşitliği ancak ve ancak $x = \pi + 2k\pi$ ise sağlanır.
:::

::: proof
(a) $\sin x = 0$ eşitliği ancak ve ancak $P(x)$ noktası $x$ ekseni üzerindeyse sağlanır, yani $P(x) = (1, 0)$ ya da $P(x) = (-1, 0)$ olmalıdır. Bunlar $2k\pi$ ve $\pi + 2k\pi$ açılarının noktalarıdır ve birlikte $\pi$'nin katlarıdır. Kosinüs, $\frac{\pi}{2} + 2k\pi$ ve $-\frac{\pi}{2} + 2k\pi$ açılarının $(0, \pm 1)$ noktalarında 0'dır ve bu açılar birlikte $\frac{\pi}{2} + k\pi$ olur. (b) ve (c) maddeleri, $(0, 1)$, $(0, -1)$, $(1, 0)$ ve $(-1, 0)$ noktalarından ve her birinin esas ölçüleri eşit açılarından gelir.
:::

## Sinüsün arttığı yer

::: proposition prop:wav-increasing (Sinüs, $-\frac{\pi}{2}$ ile $\frac{\pi}{2}$ arasında artar)
$-\frac{\pi}{2} \le a < b \le \frac{\pi}{2}$ ise $\sin a < \sin b$ olur.
:::

::: proof
Önce $0 \le a < b \le \frac{\pi}{2}$ olsun. $0 < a$ ve $b < \frac{\pi}{2}$ ise ikisi de dar açıdır ve @prop:rtt-increasing, $\sin a < \sin b$ verir. $a = 0$ ise $\sin a = 0 < \sin b$ olur, çünkü $P(b)$, $x$ ekseninin yukarısındadır. $b = \frac{\pi}{2}$ ise $\sin b = 1$ olur ve @prop:wav-zeros gereğince $\sin a < 1$ olur. Demek ki sinüs, $\left[0, \frac{\pi}{2}\right]$ üzerinde artar.

Şimdi $-\frac{\pi}{2} \le a < b \le 0$ olsun. O zaman $0 \le -b < -a \le \frac{\pi}{2}$ olur, yani $\sin(-b) < \sin(-a)$ bulunur. @prop:rad-symmetry gereğince sinüs tek fonksiyondur, bu yüzden $-\sin b < -\sin a$ ve $\sin a < \sin b$ olur. Son olarak $a < 0 < b$ ise $\sin a < 0 < \sin b$ olur.
:::

$\sin(\pi - x) = \sin x$ kuralına göre $\left[\frac{\pi}{2}, \frac{3\pi}{2}\right]$ üzerindeki grafik, $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ üzerindeki grafiğin $x = \frac{\pi}{2}$ doğrusuna göre simetriğidir. Yani sinüs orada 1'den $-1$'e azalır. Bir periyotta sinüs yarım periyot boyunca yükselir ve yarım periyot boyunca düşer.

## Kosinüsün grafiği

@prop:rad-symmetry içindeki (e) kuralına göre her $x$ için $\cos x = \sin\left(x + \frac{\pi}{2}\right)$ olur. Bu, $h = -\frac{\pi}{2}$ için $\sin(x - h)$'dir. @thm:tr-horizontal gereğince kosinüsün grafiği, @fig:wav-cosine içindeki gibi sinüsün grafiğinin $\frac{\pi}{2}$ sola ötelenmiş hâlidir. Yani iki grafiğin biçimi aynıdır. Sinüsün periyodu, görüntü kümesi ve dalga biçimi kosinüste de aynıdır; sıfırlar, en büyük değerler ve artan olduğu aralıklar $\frac{\pi}{2}$ kadar sola kayar: kosinüs $[0, \pi]$ üzerinde 1'den $-1$'e azalır ve $[\pi, 2\pi]$ üzerinde artar.

::: figure fig:wav-cosine {fig=s19-wav-cosine width=0.95}
$y = \cos x$ grafiği (düz çizgi), $y = \sin x$ grafiğinin (kesikli çizgi) $\frac{\pi}{2}$ sola ötelenmiş hâlidir.
:::

Sinüs tek, kosinüs çift fonksiyondur. Bu yüzden @thm:eo-odd-graph gereğince sinüsün grafiği orijine göre simetriktir ve @thm:eo-even-graph gereğince kosinüsün grafiği $y$ eksenine göre simetriktir.

::: example ex:wav-compare (Hesap makinesi olmadan karşılaştırın)
$\sin 1$ ile $\sin 1.5$ sayılarından hangisi daha büyüktür? $\cos 2$ ile $\cos 3$ sayılarından hangisi daha büyüktür?

1 ve 1.5 sayıları $\left[0, \frac{\pi}{2}\right]$ aralığındadır ve sinüs orada artar. Yani $\sin 1 < \sin 1.5$ olur. 2 ve 3 sayıları $[0, \pi]$ aralığındadır ve kosinüs orada azalır. Yani $\cos 2 > \cos 3$ olur. Hesap makinesi $0.841 < 0.997$ ve $-0.416 > -0.990$ verir.
:::

::: pitfall pit:wav-degrees (Eksende dereceler)
$y = \sin x$ grafiğini $x$ derece cinsinden de çizebilirsiniz ve dalganın periyodu $360$ olur. Ama o zaman $x$ eksenindeki bir birim bir tam dönüşün $\frac{1}{360}$'idir ve dalga yassı ve uzun görünür. Radyanla, @thm:rad-squeeze ile sezildiği gibi grafiğin orijindeki eğimi 1'dir. Bu kitapta trigonometrik bir grafiğin $x$ ekseni, $^\circ$ işaretini göstermedikçe radyan cinsindendir.
:::

::: check chk:wav-graphs
1. $0 \le x \le 4\pi$ için $\sin x = 0$ olan bütün $x$ değerlerini ve $-2\pi \le x \le 2\pi$ için $\cos x = -1$ olan bütün $x$ değerlerini bulun.
2. Kosinüs, $[0, 2\pi]$ aralığının hangi alt aralıklarında artar? Nerede pozitiftir?
3. $\frac{\pi}{2}$, sinüsün bir periyodu mudur? Bir $x$ değeriyle gerekçe verin.
:::
