---
title: Alıştırmalar
source: content/S24-precalculus/02-new-from-old/exercises.md
source_hash: "93c0d444"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:nfo-domain-sum {level=1}
\(a) $\sqrt{x - 1} + \ln (5 - x)$, (b) $\frac{1}{x} \cdot \sqrt{x + 4}$, (c) $e^x \ln x$ fonksiyonlarının her birinin tanım kümesini bulun.
:::

::: exercise exr:nfo-parity {level=1}
Her fonksiyon çift mi, tek mi, yoksa ikisi de değil mi? (a) $x^2 \sin x$, (b) $x + x^3$, (c) $e^x + e^{-x}$, (d) $x \cos x + 1$, (e) $\frac{\sin x}{x}$.
:::

::: exercise exr:nfo-cancel {level=1}
$\frac{x^2 + x - 6}{x - 2}$ ifadesini sadeleştirin ve grafiğini çizin. Boşluk nerede?
:::

::: exercise exr:nfo-chains {level=1}
Her fonksiyonu basit fonksiyonlardan oluşan bir zincir olarak yazın: (a) $(3x + 1)^5$, (b) $e^{\cos x}$, (c) $\ln (1 + x^2)$, (d) $\frac{1}{\sqrt{x - 2}}$.
:::

::: exercise exr:nfo-compose-pair {level=1}
$f(x) = x + 3$ ve $g(x) = \sqrt{x}$ olsun. $f(g(x))$ ve $g(f(x))$ fonksiyonlarını tanım kümeleriyle birlikte bulun.
:::

::: exercise exr:nfo-shift-read {level=1}
$y = -2(x - 1)^3 + 4$ grafiğinin $y = x^3$ grafiğinden nasıl elde edildiğini anlatın. $(0, 0)$ noktası nereye gider? $(1, 1)$ noktası nereye gider?
:::

::: exercise exr:nfo-damped-cos {level=2}
$y = e^{-x} \cos 2x$ grafiğini, $0 \le x \le 2\pi$ için zarfının içinde çizin. Üst zarfa nerede değiyor, alt zarfa nerede değiyor?
:::

::: exercise exr:nfo-sign-chart {level=2}
$\frac{x^2 - 1}{x^2 - 4x}$ ifadesinin nerede pozitif, nerede negatif, nerede sıfır olduğunu bulun ve düşey asimptotlarını yazın.
:::

::: exercise exr:nfo-hole-asymptote {level=2}
$\frac{x^2 - 3x + 2}{x^2 - 1}$ fonksiyonunun boşluklarını ve düşey asimptotlarını bulun.
:::

::: exercise exr:nfo-tan-ratio {level=2}
@thm:nfo-sinc teoremini kullanarak $0 < |x| < \frac{\pi}{2}$ için $\frac{\tan x}{x} > 1$ olduğunu gösterin. $x = 0.5$, $0.1$ ve $0.01$ için bir tablo yapın. 0 yakınında $\frac{\tan x}{x}$ hangi değere yaklaşır?
:::

::: exercise exr:nfo-domain-hard {level=2}
\(a) $\frac{\sqrt{4 - x^2}}{\ln (x + 1)}$, (b) $\ln (e^x - 2)$, (c) $\sqrt{x - \lfloor x \rfloor}$ fonksiyonlarının her birinin tanım kümesini bulun.
:::

::: exercise exr:nfo-riders {level=2}
Yeni bir oyunun çıkışından $t$ gün sonra $N(t) = \dfrac{500}{1 + e^{-0.3(t - 20)}}$ bin oyuncusu var. Tavan değeri, oyuncu sayısının tavan değerin yarısı olduğu günü ve çıkış günündeki oyuncu sayısını bulun.
:::

::: exercise exr:nfo-abs-sin {level=2}
$-2\pi \le x \le 2\pi$ için $|\sin x|$ ve $\sin |x|$ grafiklerini çizin. Hangisi periyodik ve periyodu kaçtır?
:::

::: exercise exr:nfo-compose-parity {level=2}
İspatlayın: $g$ çift ise her $f$ için $f \circ g$ çifttir. $f$ ve $g$ ikisi de tek ise $f \circ g$ tektir. Bunu kullanarak $e^{-x^2}$ ve $\sin (x^3)$ fonksiyonlarının çift mi tek mi olduğuna karar verin.
:::

::: exercise exr:nfo-wave-fit {level=3}
$y = a \sin (b(x - c)) + d$ fonksiyonunun en büyük değeri 5, en küçük değeri 1, periyodu 4 olacak ve $x = 1$ noktasında en büyük değerini alacak biçimde $a > 0$, $b > 0$, $c$ ve $d$ sayılarını bulun.
:::

::: exercise exr:nfo-cos-ratio {level=3}
$1 - \cos x = 2 \sin^2 \frac{x}{2}$ eşitliğini ve @thm:nfo-sinc teoremini kullanarak, $x$ sayısı 0'a yaklaşırken $\frac{1 - \cos x}{x^2}$ ifadesinin neden $\frac{1}{2}$ değerine yaklaştığını açıklayın.
:::

::: exercise exr:nfo-two-roots {level=3}
$\sqrt{\sin x} + \sqrt{-\sin x}$ fonksiyonunun tanım kümesini bulun. Bu fonksiyonun grafiği nasıl görünür?
:::

::: exercise exr:nfo-x-plus-sin {level=4}
$x + \sin x$ fonksiyonunun bütün doğru üzerinde artan olduğunu ispatlayın. $\sin a - \sin b = 2 \cos \frac{a + b}{2} \sin \frac{a - b}{2}$ eşitliğini ve @thm:nfo-sinc teoremini kullanın.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “$f + g$ fonksiyonunun grafiği, iki grafiğin birlikte çizilmesidir.” Bunda yanlış olan nedir? İki fonksiyonun toplamını bir resimle nasıl açıklarsınız?
2. 0 yakınındaki $\frac{\sin x}{x}$ tablosu 1 değerini düşündürür ve @thm:nfo-sinc bunu ispatlar. Bir tablo hiç yanıltabilir mi? $x = 0.1$, $0.01$ ve $0.001$ için $\sin \left(\frac{\pi}{x}\right)$ ifadesini deneyin.
3. $f$ ve $g$ grafiklerinden hareketle hangisini çizmek daha kolaydır: toplamı, çarpımı, bölümü ya da bileşkesi? Bir örnekle açıklayın.

Proje: Büyüyüp sonra yatay seyreden bir nicelik seçin. Örneğin bir yaz boyunca ayçiçeğinin boyu ya da bir haberi duyan kişilerin sayısı olabilir. Yaklaşık on değer toplayın ya da bulun. Değerleri çizin ve eğri noktalarınıza yakın geçsin diye $\frac{a}{1 + e^{-b(t - c)}}$ ifadesindeki $a$, $b$ ve $c$ sayılarını seçin. Her sayıyı nasıl seçtiğinizi açıklayın.
