---
title: "Orta çizgi ve faz kayması"
source: content/S19-trigonometry/07-waves/03-wav-shift.md
source_hash: "cf131216"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dönme dolabın dalgası eksen çevresinde değil, $h = 12$ doğrusu çevresinde salınır. Gelgit dalgası yükselişine gece yarısında değil, sabah saat 3'te başlayabilir. Böyle dalgaları anlatmak için $y = A\sin Bx$ grafiğini yukarı ya da aşağı, sola ya da sağa öteleriz.

## Sinüzoitler

::: definition def:wav-sinusoid (Sinüzoit, orta çizgi ve faz kayması)
$A \ne 0$, $B > 0$, $h$ ve $D$ birer sayı olsun. Şu biçimdeki bir fonksiyona **sinüzoit** (grafiğine sinüs eğrisi) denir:
$$ f(x) = A\sin\big(B(x - h)\big) + D $$
$y = D$ doğrusu onun **orta çizgi**sidir ve $h$ sayısı $f$ fonksiyonunun bir **faz kayması**dır.
:::

Sinüzoidin grafiği, @thm:tr-combined gereğince, $y = A\sin Bx$ grafiğinin $h$ kadar sağa ve $D$ kadar yukarı ötelenmiş hâlidir. $h < 0$ ise öteleme sola, $D < 0$ ise aşağı doğrudur. Ötelemeler dalganın biçimini değiştirmez, bu yüzden periyodu ve genliği de değiştirmez.

::: theorem thm:wav-sinusoid (Bir sinüzoidin parçaları)
$A \ne 0$ ve $B > 0$ olmak üzere $f(x) = A\sin\big(B(x - h)\big) + D$ olsun. O zaman:

(a) $f$ periyodiktir ve periyodu $\frac{2\pi}{B}$'dir;

(b) $f$'nin en büyük değeri $D + |A|$, en küçük değeri $D - |A|$'dır, yani genlik $|A|$'dır;

(c) $y = D$ orta çizgisi, en büyük ve en küçük değerin tam ortasında yer alır;

(d) $A > 0$ ise grafik orta çizgiyi $x = h$ noktasında yukarı doğru keser ve bir tam dalga $h$ ile $h + \frac{2\pi}{B}$ arasında uzanır.
:::

::: proof
$g(x) = A\sin Bx$ olsun, böylece $f(x) = g(x - h) + D$ olur. (a) için, bir $p > 0$ sayısının $f$'nin periyodu olması, her $x$ için $g(x - h + p) = g(x - h)$ olmasıyla aynıdır. $x - h$ bütün gerçek sayıları dolaştığından bu, $p$'nin $g$'nin periyodu olduğunu söyler. Demek ki $f$ ve $g$'nin periyotları aynıdır ve en küçüğünü @thm:wav-stretch verir.

\(b) için, @thm:wav-stretch gereğince $g$'nin değerleri $[-|A|, |A|]$ aralığını doldurur. $D$ eklemek her değeri $D$ kadar yukarı öteler. (c) buradan çıkar: $\frac{(D + |A|) + (D - |A|)}{2} = D$. (d) için $f(h) = A\sin 0 + D = D$ olur. $h < x < h + \frac{\pi}{B}$ için $B(x - h)$ sayısı 0 ile $\pi$ arasındadır. Bu yüzden $\sin B(x - h) > 0$ olur ve $A > 0$ iken $f(x) > D$ olur. Grafik $h$ noktasında orta çizgi üzerindedir, $h$'nin sağında onun yukarısındadır. $h - \frac{\pi}{B} < x < h$ için aynı biçimde $\sin B(x - h) < 0$ olur, yani grafik $h$'nin solunda onun aşağısındadır.
:::

Faz kayması tek değildir. $h$ ve $h + \frac{2\pi}{B}$ sayıları aynı fonksiyonu verir, çünkü $\sin$ fonksiyonunun periyodu $2\pi$'dir. Genellikle $|h|$ değeri en küçük olan faz kaymasını seçeriz.

Kosinüs dalgası da bir sinüzoittir. @prop:rad-symmetry önermesinin (e) kuralına göre $\cos u = \sin\left(u + \frac{\pi}{2}\right)$ olduğundan şu eşitlik geçerlidir:
$$ A\cos\big(B(x - h)\big) + D = A\sin\left(B\left(x - h + \frac{\pi}{2B}\right)\right) + D . $$
Bu sinüzoidin faz kayması $h - \frac{\pi}{2B}$'dir. Uygulamada dalgayı, daha sade bir $h$ veren sinüsle ya da kosinüsle yazarız.

::: example ex:wav-shift (Bir sinüzoidi okumak)
$y = 3\sin\left(2x - \frac{\pi}{3}\right) + 1$ grafiğini çizin.

2 çarpanını parantezden çıkarın: $2x - \frac{\pi}{3} = 2\left(x - \frac{\pi}{6}\right)$. Böylece $A = 3$, $B = 2$, $h = \frac{\pi}{6}$ ve $D = 1$ olur. Periyot $\pi$, genlik 3, orta çizgi $y = 1$, en büyük değer 4 ve en küçük değer $-2$'dir. Dalga $x = \frac{\pi}{6}$ noktasında orta çizgiden yukarı doğru başlar. Periyodun dörtte biri kadar sonra, $x = \frac{\pi}{6} + \frac{\pi}{4} = \frac{5\pi}{12}$ noktasında 4 değerine ulaşır. Grafik @fig:wav-shift içindeki resimde görülüyor.
:::

::: figure fig:wav-shift {fig=s19-wav-shift width=0.6}
$y = 3\sin\big(2\left(x - \frac{\pi}{6}\right)\big) + 1$ grafiği; $y = 1$ orta çizgisi kesikli çizgiyle, genlik 3 ise işaretle gösterilmiştir. Noktalar iki dalganın başlangıçlarını, $\frac{\pi}{6}$ ve $\frac{7\pi}{6}$ noktalarını gösterir.
:::

::: pitfall pit:wav-phase (Önce çarpanı dışarı alın)
$y = \sin\left(2x - \frac{\pi}{3}\right)$ grafiği, $y = \sin 2x$ grafiğinin $\frac{\pi}{3}$ kadar sağa ötelenmişi değildir. Öteleme $\frac{\pi}{6}$'dir, çünkü $\sin\left(2x - \frac{\pi}{3}\right) = \sin\big(2\left(x - \frac{\pi}{6}\right)\big)$. Genel olarak $\sin(Bx - c)$ ifadesinin faz kayması $\frac{c}{B}$'dir. Bir noktada kontrol edin: dalga $Bx - c = 0$ olan yerde başlar.
:::

## Grafikten formüle

Bir dalganın sinüs biçiminde olduğunu ve grafiğinden en büyük değer $M$'yi, en küçük değer $m$'yi ve periyot $T$'yi okuyabildiğimizi varsayalım. O zaman $A > 0$ olan bir $y = A\sin\big(B(x - h)\big) + D$ formülü dört adımda bulunur.

1. Genlik $A = \frac{M - m}{2}$'dir.
2. Orta çizgi $y = D$ ve $D = \frac{M + m}{2}$'dir.
3. Periyottan $B = \frac{2\pi}{T}$ bulunur.
4. $h$ için grafiğin orta çizgiyi yukarı doğru kestiği bir nokta alın. Bu nokta, bir en yüksek noktadan periyodun dörtte biri kadar öncedir.

::: example ex:wav-from-graph (İki noktadan bir dalga)
Sinüs biçiminde bir dalganın bir en yüksek noktası $(1, 5)$, sonraki en alçak noktası $(4, -1)$'dir. Bir formül bulun.

Genlik $A = \frac{5 - (-1)}{2} = 3$ ve orta çizgi $D = \frac{5 + (-1)}{2} = 2$'dir. Bir en yüksek noktadan sonraki en alçak noktaya kadar yarım periyottur, yani $T = 2 \cdot 3 = 6$ ve $B = \frac{2\pi}{6} = \frac{\pi}{3}$ olur. Dalga orta çizgiyi yukarı doğru, tepeden periyodun dörtte biri kadar önce, $h = 1 - \frac{6}{4} = -\frac12$ noktasında keser. Böylece formül şudur:
$$ y = 3\sin\left(\frac{\pi}{3}\left(x + \frac12\right)\right) + 2 . $$
Kontrol edin: $x = 1$ için parantez $\frac{\pi}{3} \cdot \frac32 = \frac{\pi}{2}$ ve $y = 3 + 2 = 5$ olur. $x = 4$ için parantez $\frac{3\pi}{2}$ ve $y = -3 + 2 = -1$ olur. Kosinüsle formül daha kısadır, $y = 3\cos\left(\frac{\pi}{3}(x - 1)\right) + 2$, çünkü kosinüs en yüksek noktasından başlar.
:::

::: check chk:wav-shift
1. $y = 2\sin\left(3x + \frac{\pi}{2}\right) - 4$ için genliği, periyodu, orta çizgiyi ve bir faz kaymasını verin.
2. $y = 5 - 3\cos 2x$ fonksiyonunun en büyük ve en küçük değerleri nelerdir?
3. Bir dalganın bir en alçak noktası $(0, 1)$, sonraki en yüksek noktası $(5, 9)$'dur. Kosinüsle bir formül yazın.
:::
