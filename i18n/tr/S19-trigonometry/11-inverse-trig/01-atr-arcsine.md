---
title: Arksinüs
source: content/S19-trigonometry/11-inverse-trig/01-atr-arcsine.md
source_hash: "d86f75e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sinüs birebir değildir: birçok açının sinüsü aynıdır. S17'deki yatay doğru testine (@thm:finv-horizontal-line) göre sinüsün $\mathbb{R}$ üzerinde tersi yoktur. S17'de $x^2$ için yaptığımızı (@prop:finv-quadratic) burada da yaparız: tanım kümesinin yalnızca fonksiyonun birebir olduğu bir parçasını tutarız.

## Tanım kümesinin bir parçası

Aralık olan, küçük pozitif açıları içeren ve üzerinde sinüsün $-1$ ile 1 arasındaki her değeri bir kez aldığı bir parça istiyoruz. $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ aralığı bunu sağlar. Bu aralıkta sinüs $-1$'den 1'e artar (@prop:wav-increasing). @fig:atr-opening içindeki renkli parça bunu gösterir. Böylece $[-1, 1]$ aralığındaki her $y$ sayısı, bu aralıktaki tek bir açının sinüsüdür.

::: definition def:atr-arcsine (Arksinüs)
$y$, $-1 \le y \le 1$ olan bir sayı olsun. $y$'nin **arksinüs**ü $\arcsin y$ diye yazılır. Bu, şu koşulları sağlayan $x$ açısıdır:
$$ -\frac{\pi}{2} \le x \le \frac{\pi}{2} \qquad \text{ve} \qquad \sin x = y . $$
$\arcsin$ fonksiyonunun tanım kümesi $[-1, 1]$, görüntü kümesi $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ aralığıdır. Bu fonksiyon, sinüsün $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ aralığına kısıtlamasının tersidir.
:::

$\sin x = y$ denkleminin sonsuz sayıda çözümü vardır ve $\arcsin y$ bunlardan biridir. Bu, **esas değer**dir: sabit bir kuralla seçtiğimiz çözümdür. Burada kural, $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ içindeki çözümü almaktır. Bölüm 12, diğer bütün çözümleri esas değerden bulur.

::: example ex:atr-values (Tam değerler)
$\arcsin\frac12 = \frac{\pi}{6}$, çünkü $\sin\frac{\pi}{6} = \frac12$ ve $\frac{\pi}{6}$, $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ içindedir. $\frac{5\pi}{6}$ açısının sinüsü de $\frac12$'dir ama bu açı aralıkta değildir.

$\arcsin\left(-\frac{\sqrt2}{2}\right) = -\frac{\pi}{4}$, çünkü $\sin\left(-\frac{\pi}{4}\right) = -\frac{\sqrt2}{2}$. Cevap negatiftir. $\frac{5\pi}{4}$ açısının sinüsü aynıdır ama bu açı aralıkta değildir.

$\arcsin 1 = \frac{\pi}{2}$, $\arcsin 0 = 0$ ve $\arcsin(-1) = -\frac{\pi}{2}$. $\arcsin 2$ tanımsızdır, çünkü hiçbir açının sinüsü 1'den büyük değildir.
:::

## Hesap makinesi tuşu

Çoğu hesap makinesinde arksinüs tuşunun etiketi $\sin^{-1}$'dir. Buradaki $-1$ bir kuvvet değil, ters fonksiyon anlamına gelir. Bu kitapta $\arcsin$ yazarız ve $\sin^{-1}$ etiketini yalnızca hesap makinesi tuşlarında okuruz.

::: example ex:atr-calculator (Merdiven)
Girişteki merdiven için $\arcsin 0.8 \approx 0.9273$ radyandır, derece olarak $53.13^\circ$'dir. Önce hesap makinesinin kipini ayarlayın. Hesap makinesinin cevabı her zaman $-90^\circ$ ile $90^\circ$ arasındadır, radyan olarak $-\frac{\pi}{2}$ ile $\frac{\pi}{2}$ arasındadır.
:::

::: pitfall pit:atr-reciprocal (Ters fonksiyon çarpmaya göre ters değildir)
$\arcsin$ fonksiyonu $\frac{1}{\sin}$ değildir. Bir sayıyla deneyin: $\arcsin 1 = \frac{\pi}{2} \approx 1.57$ ama $\frac{1}{\sin 1} \approx 1.19$. $\sin^2 x$ içindeki üs bir kuvvettir ve bu yüzden $\sin^{-1} x$, $(\sin x)^{-1}$ gibi görünür. Kitabın $\arcsin x$ yazmasının nedeni budur.
:::

## Grafik

@thm:finv-mirror gereğince bir ters fonksiyonun grafiği, fonksiyonun grafiğinin $y = x$ doğrusuna göre yansımasıdır. @fig:atr-arcsine içindeki resim iki grafiği gösterir.

::: figure fig:atr-arcsine {fig=s19-atr-arcsine width=0.6}
Sinüsün $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ üzerindeki grafiği ve kesikli $y = x$ doğrusuna göre yansıması olan $\arcsin$ grafiği. Arksinüs, $x = -1$ noktasında $-\frac{\pi}{2}$'den $x = 1$ noktasında $\frac{\pi}{2}$'ye artar.
:::

Arksinüsün grafiği orijine göre simetriktir. Bunu sonraki kural söyler.

::: proposition prop:atr-arcsine-odd (Arksinüs tek fonksiyondur)
$[-1, 1]$ içindeki her $y$ için $\arcsin(-y) = -\arcsin y$.
:::

::: proof
$x = \arcsin y$ olsun. O zaman $-x$ de $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ içindedir ve $\sin(-x) = -\sin x = -y$ olur. Yani $-x$, $-y$ için tanımdaki açıdır ve $\arcsin(-y) = -x$ olur.
:::

## Sadeleştirme kuralları

@prop:finv-cancel gereğince bir fonksiyon ile tersinin bileşkesi birim fonksiyondur. Arksinüs için bu şunu söyler:
$$ \sin(\arcsin y) = y \quad \text{eğer } -1 \le y \le 1 , \qquad \arcsin(\sin x) = x \quad \text{eğer } -\frac{\pi}{2} \le x \le \frac{\pi}{2} . $$ {#eq:atr-cancel}
Birinci kural, $\arcsin y$ ifadesinin tanımlı olduğu her $y$ için geçerlidir. İkinci kural yalnızca kısıtlanmış tanım kümesinde geçerlidir.

::: example ex:atr-outside (Aralığın dışında)
$\arcsin\left(\sin\frac{5\pi}{6}\right)$ değerini bulun.

$\frac{5\pi}{6}$ açısı $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ içinde değildir, bu yüzden cevap $\frac{5\pi}{6}$ değildir. $\sin\frac{5\pi}{6} = \frac12$ ve $\arcsin\frac12 = \frac{\pi}{6}$ olur. Demek ki $\arcsin\left(\sin\frac{5\pi}{6}\right) = \frac{\pi}{6}$.
:::

::: pitfall pit:atr-cancel ($\arcsin(\sin x)$ her zaman $x$'e eşit değildir)
$\arcsin(\sin x) = x$ kuralı yalnızca $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ içindeki $x$ için geçerlidir. Diğer $x$ değerleri için $\arcsin(\sin x)$, bu aralıkta sinüsü $x$'inkiyle aynı olan açıdır.
:::

::: check chk:atr-arcsine
1. $\arcsin\frac{\sqrt3}{2}$, $\arcsin\left(-\frac12\right)$ ve $\arcsin\left(-1\right)$ değerlerini bulun.
2. $\sin\left(\arcsin 0.3\right)$ ve $\arcsin\left(\sin\frac{2\pi}{3}\right)$ değerlerini bulun.
3. Hesap makinesiyle $\arcsin 0.25$ değerini derece ve radyan olarak bulun.
:::
