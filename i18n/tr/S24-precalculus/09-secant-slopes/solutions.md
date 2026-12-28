---
title: Çözümler
source: content/S24-precalculus/09-secant-slopes/solutions.md
source_hash: "249d374f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sec-average-rate
1. 1 ile 3 arasında: $\frac{27 - 1}{2} = 13$. $-1$ ile 1 arasında: $\frac{1 - (-1)}{2} = 1$.
2. Noktalar $(1, 1)$ ve $\left(4, \frac14\right)$ olduğundan eğim $\frac{1/4 - 1}{3} = -\frac14$ olur. Doğru $y = 1 - \frac14(x - 1)$, yani $y = \frac{5 - x}{4}$ doğrusudur.
3. $\frac{30\,000 - 24\,000}{2020 - 2005} = \frac{6000}{15} = 400$ kişi/yıl.
4. $\frac{(a + h)^2 - a^2}{h} = \frac{2ah + h^2}{h} = 2a + h$.
:::

::: answer chk:sec-shrinking
1. Kesenin eğimi $6 + h$ olur: tablo $6.1$, $5.9$, $6.01$ ve $5.99$ değerlerini verir ve bunlar 6'yı düşündürür. $h_n \to 0$ olan adımlar için $6 + h_n \to 6$ olur, bu yüzden eğim $6 = 2 \cdot 3$ olur.
2. $\frac{5(2 + h)^2 - 20}{h} = \frac{20h + 5h^2}{h} = 20 + 5h$ ifadesi 20'ye yakınsar. Taş saniyede 20 metre hızla düşer.
3. Eğim $-4$ olur ve teğet $y = 4 - 4(x + 2)$, yani $y = -4x - 4$ doğrusudur.
4. $(2, 0)$ noktasında kesen eğimleri 0'daki $|x|$ için olduğu gibi $\frac{|h|}{h} = \pm 1$ olur, bu yüzden eğim yoktur. $(5, 3)$ noktasında $|h| < 3$ için $5 + h - 2$ sayısı pozitiftir ve her kesen eğimi 1 olur. Eğim 1'dir.
:::

::: answer chk:sec-powers
1. $x^5$ fonksiyonunun eğimi $5a^4$ olur: $a = -1$ için 5, $a = 2$ için 80.
2. Eğim $3a^2 - 4a$ olur ve $a = 2$ için 4 eder. Nokta $(2, 4)$ olur ve teğet $y = 4 + 4(x - 2) = 4x - 4$ doğrusudur.
3. $-\frac{1}{2^2} = -\frac14$ ve $\frac{1}{2\sqrt9} = \frac16$.
4. Eğim $3a^2 - 12$ olur ve $a = \pm 2$ için 0 eder. Teğetler $(2, -16)$ ve $(-2, 16)$ noktalarında yataydır.
:::

::: answer chk:sec-exp-sin
1. $e^2 \approx 7.389$ ve $e^{\ln 5} = 5$.
2. $\ln 3 \approx 1.099$. Taban $\frac12$ için eğim $\ln\frac12 = -\ln 2 \approx -0.693$ olur: grafik düşer.
3. $\sin$ fonksiyonunun $\pi$ noktasındaki eğimi $\cos\pi = -1$ olduğundan teğet $y = -(x - \pi) = \pi - x$ doğrusudur. $\cos$ fonksiyonunun $\frac{\pi}{2}$ noktasındaki eğimi $-\sin\frac{\pi}{2} = -1$ olduğundan teğet $y = \frac{\pi}{2} - x$ doğrusudur.
4. Eğim, $\sin a = 1$ olduğunda $-\sin a = -1$ olur. Bu yalnızca $a = \frac{\pi}{2}$ için, yani $\left(\frac{\pi}{2}, 0\right)$ noktasında olur.
:::

::: answer chk:sec-slope-function
1. $20x^4 - 2x$; $3e^x - \sin x$; $(\ln 10)\, 10^x \approx 2.303 \cdot 10^x$.
2. Eğim fonksiyonu 2'nin solunda pozitiftir, $x = 2$ noktasında 0'ı keser ve 2'nin sağında negatiftir.
3. Eğim fonksiyonu $3x^2 - 12 = 3(x - 2)(x + 2)$ olur. $x < -2$ için pozitif, $-2$ ile 2 arasında negatif, $x > 2$ için pozitiftir. Bu yüzden $(-2, 16)$ noktasında bir zirve ve $(2, -16)$ noktasında bir çukur vardır.
4. Her $x$ için $x^4 \ge 0 = f(0)$ olduğundan orijin bir çukurdur.
:::

## Alıştırmalar

::: solution exr:sec-rates
(a) $f(0) = 0$ ve $f(2) = -4$ değerleri $\frac{-4}{2} = -2$ verir. $f(1) = -3$ ve $f(4) = 0$ değerleri $\frac{3}{3} = 1$ verir. (b) $\frac{3 - 1}{8} = \frac14$. (c) $\frac{1 - 0}{\pi/2} = \frac{2}{\pi} \approx 0.637$.
:::

::: solution exr:sec-units
Yolun ilk parçasında $\frac16$ saatte 6 km gidilir, yani hız 36 km/sa olur. İkinci parçada $\frac14$ saatte 15 km gidilir, yani hız 60 km/sa olur. Üçüncü parçada $\frac14$ saatte 9 km gidilir, yani hız 36 km/sa olur. Bütün yolculukta $\frac23$ saatte 30 km gidilir, yani hız 45 km/sa olur.
:::

::: solution exr:sec-cube-table
$(1 + h)^3 - 1 = 3h + 3h^2 + h^3$ olur ve $h$'ye bölmek $3 + 3h + h^2$ verir. Tablo $h = \pm 0.1$ için $3.31$ ve $2.71$, $h = \pm 0.01$ için $3.0301$ ve $2.9701$ değerlerini verir. $h_n \to 0$ olan adımlar için eğimler 3'e yakınsar.
:::

::: solution exr:sec-polys
Eğim $6a^2 - 5$ olur: 0'da $-5$, 1'de $1$, 2'de $19$. $f(1) = -2$ olduğundan $x = 1$ noktasındaki teğet $y = -2 + (x - 1) = x - 3$ doğrusudur.
:::

::: solution exr:sec-train
İlk 60 km $\frac{60}{80} = 0.75$ saat, sonraki 60 km $0.5$ saat sürer. Ortalama hız $\frac{120}{1.25} = 96$ km/sa olur. Tren düşük hızda daha çok zaman geçirir, bu yüzden düşük hız @pit:sec-average-of-rates içindeki gibi daha çok sayılır.
:::

::: solution exr:sec-reciprocal-square
$$ \frac{1}{h}\left(\frac{1}{(a + h)^2} - \frac{1}{a^2}\right) = \frac{a^2 - (a + h)^2}{h\,a^2 (a + h)^2} = -\frac{2a + h}{a^2 (a + h)^2}. $$
$h_n \to 0$ olan adımlar için pay $2a$'ya, payda $a^4 \ne 0$ değerine yakınsar. Bu yüzden eğim $-\frac{2a}{a^4} = -\frac{2}{a^3}$ olur. Bu, $n = -2$ için $n a^{n-1}$ ifadesidir.
:::

::: solution exr:sec-root-tangent
Eğim $\frac{1}{2\sqrt4} = \frac14$ olur ve teğet $y = 2 + \frac14(x - 4)$ doğrusudur. $x = 4.1$ için $2.025$ verir, oysa $\sqrt{4.1} = 2.024\,85\ldots$ olur. Hata $0.000\,2$'den küçüktür.
:::

::: solution exr:sec-e-tangent
$(0, 1)$ noktasında eğim 1 olur ve teğet $y = 1 + x$ doğrusudur. $(1, e)$ noktasında eğim $e$ olur ve teğet $y = e + e(x - 1) = ex$ doğrusudur. Bu doğru $(0, 0)$ noktasından geçer.
:::

::: solution exr:sec-sin-cos
Eğim fonksiyonu $\cos x - \sin x$ olur. $\tan x = 1$ olduğunda, yani $x = \frac{\pi}{4}$ ve $x = \frac{5\pi}{4}$ için 0 olur. $\left[0, \frac{\pi}{4}\right)$ aralığında pozitif, iki sıfır arasında negatif ($\pi$'de $-1$), $\frac{5\pi}{4}$'ten sonra pozitiftir. Bu yüzden $f$ fonksiyonunun $\frac{\pi}{4}$ noktasında $f = \sqrt2$ olan bir zirvesi, $\frac{5\pi}{4}$ noktasında $f = -\sqrt2$ olan bir çukuru vardır.
:::

::: solution exr:sec-sketch
(a) Eğim fonksiyonu $x < 0$ için $-1$, $x > 0$ için $1$ olur: 0'da bir boşluk bulunan iki yatay ışın. (b) $\frac{1}{2\sqrt x}$ olur: 0 yakınında büyüktür, sonra 0'a doğru düşer ve her zaman pozitiftir. (c) Yol yükselirken pozitif ve neredeyse sabittir, $x = 3$ noktasında 0'a düşer, sonra giderek daha negatif olur.
:::

::: solution exr:sec-chord-midpoint
$\frac{b^2 - a^2}{b - a} = a + b$ olur ve $\frac{a + b}{2}$ noktasındaki eğim $2 \cdot \frac{a + b}{2} = a + b$ olur. $px^2 + qx + r$ için kesen eğimi $\frac{p(b^2 - a^2) + q(b - a)}{b - a} = p(a + b) + q$ olur ve orta noktadaki eğim $2p \cdot \frac{a + b}{2} + q$ olur, yani aynı sayıdır.
:::

::: solution exr:sec-ball
Eğim fonksiyonu $20 - 10t$ olur. $t = 1$ anında top 10 m/s hızla yükselir, $t = 3$ anında 10 m/s hızla düşer. Eğim, parabolün tepe noktasının bulunduğu $t = 2$ anında 0 olur, bu yüzden en büyük yükseklik $40 - 20 = 20$ metredir. Top, $20t - 5t^2 = 0$ olduğunda, yani $t = 4$ anında 20 m/s hızla düşerek yere iner.
:::

::: solution exr:sec-symmetric
$\frac{f(a + h) - f(a - h)}{2h} = \frac12\left(\frac{f(a + h) - f(a)}{h} + \frac{f(a - h) - f(a)}{-h}\right)$. $x^2$ için bu $\frac{4ah}{2h} = 2a$ olur ve her $h$ için tam değerdir. $x^3$ için $\frac{6a^2 h + 2h^3}{2h} = 3a^2 + h^2$ olur. 0'daki $2^x$ için tablo $\frac{0.7177 + 0.6697}{2} = 0.6937$ ve $\frac{0.6956 + 0.6908}{2} = 0.6932$ değerlerini verir. Tam değerler $0.693\,70$ ve $0.693\,153$ olur, hatalar $0.000\,6$ ve $0.000\,006$ olur. Bunlar tek taraflı eğimlerin hatalarından çok daha küçüktür.
:::

::: hint exr:sec-factor
Sağ tarafı çarpın: $b^n$ ve $-a^n$ dışındaki bütün terimler ikişer ikişer sadeleşir. $b = a + h$ alınca kesen eğimi $n$ terimin toplamı olur.
:::

::: solution exr:sec-factor
Çarpınca $j = 1, \dots, n - 1$ için $b \cdot b^{n-1-j} a^j$ ve $a \cdot b^{n-j} a^{j-1}$ terimleri sadeleşir ve $b^n - a^n$ kalır. $b = a + h$ alınca kesen eğimi $\sum_{j=0}^{n-1} (a + h)^{n-1-j} a^j$ olur. $h_k \to 0$ olan adımlar için $n$ terimin her biri çarpım kuralına göre $a^{n-1}$'e yakınsar, bu yüzden toplam $n a^{n-1}$'e yakınsar. $0 < a < b$ için her $b^{n-1-j} a^j$ terimi $a^{n-1}$ ile $b^{n-1}$ arasındadır ve $n \ge 2$ için ilk terim $b^{n-1}$, $a^{n-1}$'den büyüktür, son terim $a^{n-1}$ ise $b^{n-1}$'den küçüktür. $n$ terimi toplamak iki kesin eşitsizliği verir.
:::

::: hint exr:sec-tan
$\tan(a + h) - \tan a$ farkını tek bir kesir olarak yazın ve payda sinüs için fark formülünü kullanın.
:::

::: solution exr:sec-tan
$$ \tan(a + h) - \tan a = \frac{\sin(a + h)\cos a - \cos(a + h)\sin a}{\cos(a + h)\cos a} = \frac{\sin h}{\cos(a + h)\cos a}. $$
Böylece kesen eğimi $\frac{\sin h}{h} \cdot \frac{1}{\cos(a + h)\cos a}$ olur. $h_n \to 0$ olan adımlar için birinci çarpan @lem:sec-sin-zero uyarınca 1'e yakınsar ve $\cos(a + h_n) \to \cos a \ne 0$ olur, bu @prop:sql-inside sonucudur. Eğim $\frac{1}{\cos^2 a}$ olur ve orijinde 1'dir.
:::

::: hint exr:sec-hyperbola-triangle
Teğet $y = \frac1a - \frac{1}{a^2}(x - a)$ doğrusudur. İki ekseni nerede kestiğini bulun.
:::

::: solution exr:sec-hyperbola-triangle
Teğet $y = \frac{2}{a} - \frac{x}{a^2}$ doğrusudur. $x$ eksenini $(2a, 0)$ noktasında, $y$ eksenini $\left(0, \frac2a\right)$ noktasında keser. Üçgenin alanı $\frac12 \cdot 2a \cdot \frac2a = 2$ olur. İki noktanın orta noktası $\left(a, \frac1a\right)$ olur, yani değme noktasıdır.
:::

::: hint exr:sec-fermat
Bölüm $10 - 2x - e$ olur. Kutu için @thm:sec-power, @prop:sec-reciprocal ve @prop:sec-sum-rule sonuçlarını kullanın.
:::

::: solution exr:sec-fermat
$\frac{(x + e)(10 - x - e) - x(10 - x)}{e} = \frac{10e - 2xe - e^2}{e} = 10 - 2x - e$. $e = 0$ alınca $10 - 2x = 0$ olur, yani $x = 5$ ve çarpım 25'tir. Kutu için eğim fonksiyonu $4\pi r - \frac{2000}{r^2}$ olur ve $r^3 = \frac{500}{\pi}$ olduğunda, yani $r \approx 5.42$ cm için 0 olur. O zaman yükseklik $\frac{1000}{\pi r^2} \approx 10.84$ cm $= 2r$ olur ve $S \approx 553.6$ cm$^2$ olur, @ex:ieq-can içindeki gibi.
:::

::: hint exr:sec-cube-root
$u = \sqrt[3]{a + h}$ ve $v = \sqrt[3]{a}$ alın. O zaman $h = u^3 - v^3 = (u - v)(u^2 + uv + v^2)$ olur ve $u^2 + uv + v^2 = \left(u + \frac{v}{2}\right)^2 + \frac{3v^2}{4} \ge \frac{3v^2}{4}$ olur.
:::

::: solution exr:sec-cube-root
İpucuyla kesen eğimi $\frac{u - v}{h} = \frac{1}{u^2 + uv + v^2}$ olur ve $|u - v| = \frac{|h|}{u^2 + uv + v^2} \le \frac{4|h|}{3v^2}$ olur. $a \ne 0$ ve $h_n \to 0$ olan adımlar için sıkıştırma $u_n \to v$ verir. Payda $3v^2 > 0$ değerine yakınsar, bu yüzden eğim $\frac{1}{3v^2} = \frac{1}{3\sqrt[3]{a^2}}$ olur. Bu, $n = \frac13$ için $n a^{n-1}$ ifadesidir. Orijinde kesen eğimi $\frac{\sqrt[3]{h}}{h} = \frac{1}{\sqrt[3]{h^2}}$ olur ve sınırsız büyür, bu yüzden eğim yoktur: teğet düşey $y$ eksenidir.
:::

::: hint exr:sec-product
$fg$ çarpımının kesen eğiminin payında $f(a + h)\,g(a)$ terimini ekleyin ve çıkarın. İlk iddia için $f(a + h_n) - f(a)$ farkını $h_n$ çarpı bir kesen eğimi olarak yazın.
:::

::: solution exr:sec-product
$f(a + h_n) - f(a) = h_n \cdot \frac{f(a + h_n) - f(a)}{h_n} \to 0 \cdot p = 0$. Sonra şu eşitlik geçerlidir:
$$ \frac{f(a + h)g(a + h) - f(a)g(a)}{h} = f(a + h)\,\frac{g(a + h) - g(a)}{h} + g(a)\,\frac{f(a + h) - f(a)}{h}, $$
ve $h_n \to 0$ olan adımlar için kurallar $f(a)\,q + g(a)\,p$ verir. $x \sin x$ fonksiyonunun eğim fonksiyonu $\sin x + x\cos x$, $x e^x$ fonksiyonunun eğim fonksiyonu $e^x + x e^x = (1 + x)e^x$ olur. Bu yalnızca $x = -1$ için 0 olur, solunda negatif, sağında pozitiftir. Bu yüzden $x e^x$ fonksiyonunun $\left(-1, -\frac1e\right)$ noktasında bir çukuru vardır.
:::
