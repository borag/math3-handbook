---
title: Aynı periyotlu iki dalganın toplamı
source: content/S19-trigonometry/09-addition-formulas/04-afm-one-wave.md
source_hash: "908671eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aynı perdeden ses veren iki diyapazon aynı anda çalıyor. Her biri havayı aynı periyotlu bir sinüs dalgası gibi hareket ettirir ama farklı anlarda başlamış olabilirler. Toplam nasıl bir ses verir? Bu kısımda toplamın yine aynı periyotlu tek bir sinüs dalgası olduğunu ispatlayacağız. Toplam formülleri bize bu dalganın genliğini ve ne kadar kaydığını söyler.

## Harmonik biçim

@fig:afm-waves içindeki $y = 3\sin x + 4\cos x$ grafiğine bakın. Grafik, genliği 5 olan ve biraz sola kaymış bir sinüs dalgasına benziyor. Şimdi bunun tam olarak böyle bir dalga olduğunu ispatlayalım.

::: figure fig:afm-waves {fig=s19-afm-waves width=1}
$y = 3\sin x$ ve $y = 4\cos x$ grafikleri (noktalı) ve bunların toplamı olan $y = 3\sin x + 4\cos x$ grafiği (düz çizgi). Toplam, genliği 5 ve periyodu $2\pi$ olan bir dalgadır. En yüksek noktası $x = \frac{\pi}{2} - \varphi \approx 0.64$ noktasındadır. Burada $\cos\varphi = \frac35$ ve $\sin\varphi = \frac45$'tür.
:::

::: theorem thm:afm-harmonic (İki dalgadan bir dalga)
$a$ ve $b$ ikisi birden 0 olmayan sayılar olsun ve $R = \sqrt{a^2 + b^2}$ olsun. Şu koşulları sağlayan bir $\varphi$ açısı vardır:
$$ \cos\varphi = \frac{a}{R} \quad \text{ve} \quad \sin\varphi = \frac{b}{R} , $$
ve her $x$ için şu eşitlik geçerlidir:
$$ a\sin x + b\cos x = R\sin(x + \varphi) . $$ {#eq:afm-harmonic}
:::

::: proof
$\left(\frac{a}{R}, \frac{b}{R}\right)$ noktası birim çember üzerindedir, çünkü $\frac{a^2}{R^2} + \frac{b^2}{R^2} = \frac{a^2 + b^2}{R^2} = 1$. Bölüm 5'e göre birim çemberin her noktası bir açının noktasıdır. $\varphi$ böyle bir açı olsun. O zaman $\cos\varphi = \frac{a}{R}$ ve $\sin\varphi = \frac{b}{R}$ olur. @thm:afm-addition gereğince şunu buluruz:
$$ R\sin(x + \varphi) = R\sin x \cos\varphi + R\cos x \sin\varphi = a\sin x + b\cos x . $$
:::

@eq:afm-harmonic eşitliğinin sağ tarafı, $a\sin x + b\cos x$ ifadesinin **harmonik biçim**idir. Bölüm 7'ye göre grafiği, $y = \sin x$ grafiğinin $\varphi$ kadar sola ötelenip $y$ ekseni doğrultusunda $R$ çarpanıyla uzatılmasıyla elde edilir. Yani toplamın genliği $R = \sqrt{a^2 + b^2}$, periyodu $2\pi$'dir.

::: example ex:afm-sin-plus-cos (Sinüs artı kosinüs)
$\sin x + \cos x$ için $a = b = 1$ ve $R = \sqrt2$ olur. $\varphi$ açısı için $\cos\varphi = \sin\varphi = \frac{1}{\sqrt2}$ olduğundan $\varphi = \frac{\pi}{4}$ bulunur. Böylece $\sin x + \cos x = \sqrt2 \sin\left(x + \frac{\pi}{4}\right)$ olur. $\sin x + \cos x$ ifadesinin en büyük değeri $\sqrt2$'dir ve $x = \frac{\pi}{4}$ noktasında alınır.
:::

::: example ex:afm-root3 (Sağa öteleme)
$\sqrt3 \sin x - \cos x$ ifadesini harmonik biçimde yazın. Burada $a = \sqrt3$, $b = -1$ ve $R = \sqrt{3 + 1} = 2$'dir. $\cos\varphi = \frac{\sqrt3}{2}$ ve $\sin\varphi = -\frac12$ olmalıdır. $\left(\frac{\sqrt3}{2}, -\frac12\right)$ noktası $-\frac{\pi}{6}$ açısının noktasıdır. Böylece şu eşitlik bulunur:
$$ \sqrt3 \sin x - \cos x = 2\sin\left(x - \frac{\pi}{6}\right) . $$
$x = 0$ için kontrol edin: sol taraf $-1$'dir ve sağ taraf $2\sin\left(-\frac{\pi}{6}\right) = -1$'dir.
:::

## En büyük ve en küçük değer

::: proposition prop:afm-max ($a\sin x + b\cos x$ ifadesinin görüntü kümesi)
$a$ ve $b$ ikisi birden 0 olmayan sayılar olsun. $a\sin x + b\cos x$ ifadesinin görüntü kümesi $\left[-\sqrt{a^2 + b^2}, \sqrt{a^2 + b^2}\right]$ aralığıdır.
:::

::: proof
@thm:afm-harmonic gereğince ifade $R\sin(x + \varphi)$ biçimindedir. $x$ bütün gerçek sayıları dolaştıkça $x + \varphi$ da dolaşır ve sinüs $-1$ ile 1 arasındaki her değeri alır (Bölüm 7). $R > 0$ ile çarpın.
:::

::: example ex:afm-largest (Bir toplamın en büyük değeri)
$y = 3\sin x + 4\cos x$ için $R = 5$ bulunur, yani $-5 \le y \le 5$ olur. En büyük değer olan 5, $\sin(x + \varphi) = 1$ olduğunda alınır, yani $x = \frac{\pi}{2} - \varphi$ noktasında ve buna $2\pi$'nin herhangi bir katı eklenerek bulunan noktalarda. Burada $\cos\varphi = \frac35$ ve $\sin\varphi = \frac45$ olduğundan $\varphi \approx 0.927$ ve $x \approx 0.644$ olur. @fig:afm-waves içinde de böyledir.

En büyük değer için $3 + 4 = 7$ tahmini yanlıştır: $\sin x$ ve $\cos x$ hiçbir $x$ için aynı anda 1'e eşit olmaz.
:::

Aynı fikir $3\sin x + 4\cos x = 2$ gibi denklemleri de çözer: bunlar $5\sin(x + \varphi) = 2$ denklemine dönüşür. Bu, Bölüm 12'nin çözdüğü türden bir denklemdir.

::: pitfall pit:afm-phase-quadrant ($\varphi$'nin bölgesi)
$\cos\varphi = \frac{a}{R}$ ve $\sin\varphi = \frac{b}{R}$ koşulları birlikte $\varphi$'nin noktasını, dolayısıyla bölgesini belirler. Tek başına $\tan\varphi = \frac{b}{a}$ koşulu belirlemez. $-\sin x - \cos x$ için $\tan\varphi = 1$ bulunur ama $\varphi = \frac{\pi}{4}$ yanlıştır. $\left(-\frac{1}{\sqrt2}, -\frac{1}{\sqrt2}\right)$ noktası $\frac{5\pi}{4}$ açısının noktasıdır. Böylece $-\sin x - \cos x = \sqrt2 \sin\left(x + \frac{5\pi}{4}\right)$ olur.
:::

::: check chk:afm-one-wave
1. $\sin x - \cos x$ ifadesini harmonik biçimde yazın.
2. $5\sin x - 12\cos x$ ifadesinin en büyük ve en küçük değerini bulun.
3. $\cos x - \sqrt3 \sin x$ ifadesini $R > 0$ olacak şekilde $R\sin(x + \varphi)$ biçiminde yazın.
:::
