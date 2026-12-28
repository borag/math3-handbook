---
title: "Eğim fonksiyonu"
source: content/S24-precalculus/09-secant-slopes/05-sec-slope-function.md
source_hash: "46d2e7f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = x^2$ grafiğinin $x = a$ noktasındaki eğimi $2a$'dır. Her hesapta nokta sabitti ama cevap $a$ cinsinden bir formüldür. $x = 1$ noktasında eğim 2, $x = 3$ noktasında 6, $x = -2$ noktasında ise $-4$'tür. Demek ki bir fonksiyonun eğimleri yeni bir fonksiyon oluşturur.

## Eğimler bir fonksiyon oluşturur

::: definition def:sec-slope-function (Eğim fonksiyonu)
$f$ bir açık aralıkta tanımlı olsun ve grafiğinin bu aralığın her noktasında bir eğimi olsun. Aralıktaki her $x$'i grafiğin $(x, f(x))$ noktasındaki eğimine götüren fonksiyon, $f$'nin **eğim fonksiyonu**dur.
:::

@sec:sec-powers ve @sec:sec-exp-sin kısımlarındaki sonuçlar bir tablo verir.

| fonksiyon | $x^n$ | $\frac1x$ | $\sqrt x$ | $e^x$ | $b^x$ | $\sin x$ | $\cos x$ |
|---|---|---|---|---|---|---|---|
| eğim fonksiyonu | $n x^{n-1}$ | $-\frac{1}{x^2}$ | $\frac{1}{2\sqrt x}$ | $e^x$ | $(\ln b)\, b^x$ | $\cos x$ | $-\sin x$ |

Burada $n \ge 1$ bir doğal sayıdır ve $b > 0$'dır. Çarpmaya göre ters için $x \ne 0$, kök için $x > 0$ gerekir. @prop:sec-sum-rule gereğince bir toplamın eğim fonksiyonu, eğim fonksiyonlarının toplamıdır ve sabit çarpan önde kalır. Böylece $5x^3 - 2\sin x + 7$ fonksiyonunun eğim fonksiyonu $15x^2 - 2\cos x$ olur.

Tablonun iki satırı dikkat çeker. $e^x$ fonksiyonu kendi eğim fonksiyonudur. $2^x$ fonksiyonunun eğim fonksiyonu $(\ln 2)\, 2^x \approx 0.693 \cdot 2^x$'tir, yani kendisinin sabit bir katıdır.

::: example ex:sec-growth-rate (Bakterilerin büyüme hızı)
@ex:sec-population içinde $t$ saat sonra $P(t) = 1000 \cdot 2^t$ hücre vardı. @cor:sec-base ve katlar için kurala göre $P$'nin $t$ anındaki eğimi, saatte hücre sayısı cinsinden şudur:
$$ 1000 \cdot (\ln 2)\, 2^t = (\ln 2)\, P(t) \approx 0.693\, P(t) $$
Başlangıçta kültür saatte yaklaşık 693 hücre artar, 8000 hücreye ulaştığında ise saatte yaklaşık 5545 hücre artar. Büyüme hızı büyüklükle orantılıdır. Bu yüzden hız da büyüklük gibi her saat iki katına çıkar.
:::

## Bir eğim fonksiyonunu çizmek

Bir eğim fonksiyonunu formül olmadan, yalnızca bir grafikten çizebiliriz. Grafiği soldan sağa okuyun.

1. Teğetin yatay olduğu yerde eğim fonksiyonu 0'dır.
2. Grafiğin yükseldiği yerde eğim fonksiyonu pozitif, düştüğü yerde negatiftir.
3. Grafiğin daha dik olduğu yerde eğim fonksiyonu 0'dan daha uzaktır.
4. Bir köşede eğim fonksiyonunun bir kopukluğu vardır.

::: example ex:sec-sketch (Bir üçüncü derece fonksiyonun eğim fonksiyonu)
@fig:sec-slope-function üstte $f(x) = x^3 - 3x$ grafiğini, altta eğim fonksiyonunu gösteriyor. Grafik $x = -1$'e kadar yükselir, $-1$ ile $1$ arasında düşer ve 1'den sonra yeniden yükselir. Bu yüzden eğim fonksiyonu önce pozitif, sonra negatif, sonra yine pozitiftir ve sıfırları $\pm 1$'dedir. Grafik en dik biçimde $x = 0$ noktasında düşer ve eğim fonksiyonunun en küçük değeri oradadır. @ex:sec-cubic içindeki formül çizimi doğrular: eğim fonksiyonu $3x^2 - 3$'tür. Bu, sıfırları $\pm 1$'de olan ve 0'da en küçük değeri $-3$ olan bir paraboldür.
:::

::: figure fig:sec-slope-function {fig=s24-sec-slope-function width=0.85}
Üstte $f(x) = x^3 - 3x$ grafiği; zirve $(-1, 2)$ ve çukur $(1, -2)$ noktalarında teğetler yataydır. Altta, $x$ için aynı ölçekle, eğim fonksiyonu $3x^2 - 3$. $f$ yükselirken pozitif, düşerken negatiftir; zirvenin ve çukurun altında 0'dır.
:::

## Zirveler, çukurlar ve düz noktalar

$a$ çevresindeki bir açık aralıktaki her $x$ için $f(x) \le f(a)$ ise $f$'nin $a$'da bir zirvesi vardır. Bu tür her $x$ için $f(x) \ge f(a)$ ise $a$'da bir çukuru vardır. Zirveye yerel maksimum, çukura yerel minimum noktası da denir. Düzgün bir tepenin üstünde yol bir an için yataydır. Sıradaki teorem bunu eğimlerle söyler.

::: theorem thm:sec-peak (Zirvede ya da çukurda eğim)
$f$'nin $a$'da bir zirvesi ya da çukuru varsa ve grafiğinin $(a, f(a))$ noktasında bir eğimi varsa, bu eğim 0'dır.
:::

::: proof
$f$'nin $a$'da bir zirvesi olsun ve eğim $m$ olsun. $h_n = \frac1n$ adımları için, belirli bir indisten sonra $a + h_n$ aralığın içinde kalır. Bu yüzden $f(a + h_n) - f(a) \le 0$ olur ve kesen eğimleri $\le 0$ olur. $\le 0$ olan sayıların limiti $\le 0$'dır, bunu @exr:sql-sign verir, dolayısıyla $m \le 0$. $h_n = -\frac1n$ için pay $\le 0$, payda negatiftir. Böylece kesen eğimleri $\ge 0$ olur ve $m \ge 0$ çıkar. Sonuç olarak $m = 0$. $f$'nin $a$'da bir çukuru varsa, $-f$'nin orada bir zirvesi vardır ve @prop:sec-sum-rule gereğince eğimi $-m$'dir. Yani $-m = 0$.
:::

Karşıtı yanlıştır. $y = x^3$ grafiğinin orijinde eğimi $3 \cdot 0^2 = 0$'dır ama grafik iki yanda da yükselir: $x < 0$ için $x^3 < 0$, $x > 0$ için $x^3 > 0$. Orijin bir düz noktadır, ne zirvedir ne çukurdur. @fig:sec-peaks üç durumu gösteriyor.

::: figure fig:sec-peaks {fig=s24-sec-peaks width=0.9}
(a) $y = x^3 - 3x$ fonksiyonunun, teğetleri yatay olan bir zirvesi ve bir çukuru. (b) $y = x^3$ fonksiyonunun orijindeki düz noktası: teğet yataydır, yani $x$ eksenidir, ama grafik iki yanda da yükselir ve onu keser.
:::

::: example ex:sec-box (Yine en büyük kutu)
@ex:ieq-box örneğinde kenarı 12 olan bir levha, $0 < x < 6$ için hacmi $V(x) = x(12 - 2x)^2 = 4x^3 - 48x^2 + 144x$ olan üstü açık bir kutu oldu. Eğim fonksiyonu şudur:
$$ 12x^2 - 96x + 144 = 12(x - 2)(x - 6). $$
$0 < x < 6$ aralığında bu fonksiyon yalnızca $x = 2$'de 0'dır. Hacim iki uca yakın yerde küçüktür ve N1, hacmin aralığın içinde bir en büyük değeri olduğunu ispatlar. @thm:sec-peak gereğince bu değer eğimin 0 olduğu yerde, yani $x = 2$'de bulunur ve $V(2) = 128$'dir. Bölüm 3'teki ortalamalar eşitsizliği aynı kutuyu vermişti.
:::

::: pitfall pit:sec-flat (Sıfır eğim her zaman bir zirve değildir)
Eğim fonksiyonunun bir sıfırı bir aday gösterir, zirve değil. Nokta bir çukur ya da $x^3$'ün 0'daki durumu gibi bir düz nokta olabilir. Bir zirvenin de hiç eğimi olmayabilir: $-|x|$ fonksiyonunun 0'da bir zirvesi vardır ve orada eğimi yoktur. Her adayı iki yanındaki eğimlerin işaretleriyle kontrol edin, köşeleri ve aralığın uçlarını da kontrol edin.
:::

::: check chk:sec-slope-function
1. $4x^5 - x^2$, $3e^x + \cos x$ ve $10^x$ fonksiyonlarının eğim fonksiyonlarını yazın.
2. Yükselen, $x = 2$'de yatay teğeti olan ve sonra düşen bir grafik çizin. Altına eğim fonksiyonunu çizin.
3. $x^3 - 12x$ fonksiyonunun zirvelerini ve çukurlarını bulun ve hangisinin hangisi olduğunu söyleyin.
4. $f(x) = x^4$ fonksiyonunun 0'daki eğimi 0'dır. Orijin bir zirve mi, bir çukur mu, yoksa bir düz nokta mıdır?
:::
