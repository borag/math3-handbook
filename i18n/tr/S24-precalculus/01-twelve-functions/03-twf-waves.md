---
title: "Sinüs ve kosinüs"
source: content/S24-precalculus/01-twelve-functions/03-twf-waves.md
source_hash: "2a17d18b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sinüs ve kosinüs, tekrar eden birçok şeyi anlatır. Örnekler şunlardır: bir sarkacın salınımı, dönme dolaptaki bir koltuğun yüksekliği, duvar prizindeki gerilim, bir yıl boyunca günün uzunluğu. Bu kısım, S19'daki grafiklerini hatırlatır ve ikisi arasındaki bağı ispatlar.

## Çemberden dalgaya

Bu kitapta açılar S19'daki gibi radyanla ölçülür ve $x$ bir gerçek sayıdır, derece sayısı değildir. $(1, 0)$ noktasından başlayarak birim çember üzerinde saat yönünün tersine $t$ uzunluğunda yürüyün. Bir noktaya varırsınız ve bu noktanın koordinatları $(\cos t, \sin t)$ olur. $t$ negatif olduğunda saat yönünde yürüyün. Yani $\sin t$ noktanın yüksekliğidir, $\cos t$ ise noktanın $y$ ekseninin sağındaki uzaklığıdır ve bir işareti vardır.

@fig:twf-circle-wave yüksekliği çemberden bir grafiğe taşır. $t$, 0'dan $2\pi$'ye büyürken nokta çemberi bir kez dolaşır. Noktanın yüksekliği $\sin x$ grafiğinin bir dalgasını çizer: 0'dan 1'e çıkar, 0'dan geçerek $-1$'e iner ve yeniden 0'a döner.

::: figure fig:twf-circle-wave {fig=s24-twf-circle-wave width=0.95}
Birim çember üzerindeki $(\cos t, \sin t)$ noktasının $\sin t$ yüksekliği, $y = \sin x$ grafiğinin $x = t$ noktasındaki yüksekliğidir. Burada $t = 2$, yani yaklaşık $115°$'lik bir açıdır.
:::

$(\cos t, \sin t)$ noktası birim çember üzerindedir, bu yüzden $\cos^2 t + \sin^2 t = 1$ olur. Çemberin bir noktasının her koordinatı $-1$ ile 1 arasındadır. Bu yüzden sinüs ve kosinüs her gerçek sayı için tanımlıdır ve değerleri $-1$ ile 1 arasındadır. $-1$ ile 1 arasındaki her değer, çemberin bir noktasının yüksekliğidir. Yani her fonksiyonun görüntü kümesi $-1 \le y \le 1$ kapalı aralığıdır.

## Periyot ve sıfırlar

Bir tur daha attıktan sonra $t + 2\pi$ uzunluğundaki yürüyüş, $t$ uzunluğundaki yürüyüşle aynı noktada biter. Bu yüzden şu eşitlikler vardır:
$$ \sin(x + 2\pi) = \sin x \quad \text{ve} \quad \cos(x + 2\pi) = \cos x \quad \text{her değeri için: } x. $$
S19'un diliyle, iki fonksiyon da periyodiktir ve periyotları $2\pi$'dir: bundan küçük hiçbir pozitif sayı bu özelliği taşımaz. Her fonksiyonun grafiği, $2\pi$ uzunluğundaki her aralıktan sonra tekrar eder.

Çemberin noktası $x$ ekseni üzerinde, yani $(1, 0)$ ya da $(-1, 0)$ noktasında olduğunda yüksekliği 0'dır. Bu, iki yönde de $0$, $\pi$, $2\pi$, ... yarım dönüşten sonra olur. Yani ancak ve ancak bir $k$ tam sayısı için $x = k\pi$ ise $\sin x = 0$ olur. Aynı biçimde nokta $y$ ekseni üzerinde olduğunda $\cos x = 0$ olur, yani ancak ve ancak bir $k$ tam sayısı için $x = \frac{\pi}{2} + k\pi$ ise.

## Simetri

::: proposition prop:twf-sin-odd (Sinüs tektir, kosinüs çifttir)
Her gerçek $x$ için $\sin(-x) = -\sin x$ ve $\cos(-x) = \cos x$.
:::

::: proof
$-x$ uzunluğundaki yürüyüş, $x$ uzunluğundaki yürüyüşle aynı yolu alır ama saat yönündedir. Bu yüzden $x$ uzunluğundaki yürüyüşün bitiş noktasının $x$ eksenine göre yansımasında biter. $x$ eksenine göre yansıma $(a, b)$ noktasını $(a, -b)$ noktasına götürür. Yani $(\cos(-x), \sin(-x)) = (\cos x, -\sin x)$ olur.
:::

## Kosinüs, ötelenmiş bir sinüstür

@fig:twf-waves içindeki $\sin x$ ve $\cos x$ grafikleri aynı biçimdedir. Kosinüs en üst noktasına $x = 0$ değerinde, yani sinüsten çeyrek periyot önce ulaşır. Sinüs en üst noktasına $x = \frac{\pi}{2}$ değerinde ulaşır.

::: proposition prop:twf-shift (Kaydırılmış sinüs olarak kosinüs)
Her gerçek $x$ için $\cos x = \sin\left(x + \frac{\pi}{2}\right)$. Yani $\cos x$ grafiği, $\sin x$ grafiğinin sola doğru $\frac{\pi}{2}$ ötelenmiş hâlidir.
:::

::: proof
S19'daki toplam formülüne göre
$$ \sin\left(x + \frac{\pi}{2}\right) = \sin x \cos \frac{\pi}{2} + \cos x \sin \frac{\pi}{2} = \sin x \cdot 0 + \cos x \cdot 1 = \cos x. $$
S17'ye göre, $c > 0$ olmak üzere $y = f(x + c)$ grafiği, $y = f(x)$ grafiğinin sola doğru $c$ ötelenmiş hâlidir.
:::

::: figure fig:twf-waves {fig=s24-twf-waves width=1.0}
$-2\pi$ ile $2\pi$ arasında $y = \sin x$ ve $y = \cos x$ grafikleri. Ok, sinüsün en üst noktasını kosinüsün en üst noktasına taşıyan $\frac{\pi}{2}$ ötelemeyi gösterir. Küme parantezi bir periyodu işaretler.
:::

## Uzatılmış dalgalar

S19 sinüs dalgasını iki yönde uzattı. $A > 0$ ve $B > 0$ olmak üzere $y = A \sin(Bx)$ grafiğinin genliği $A$'dır: değerleri $-A$ ile $A$ arasında değişir. Periyodu $\frac{2\pi}{B}$'dir, çünkü $x$ uzunluğu $\frac{2\pi}{B}$ olan bir aralıkta değişirken $B x$, uzunluğu $2\pi$ olan bir aralıkta değişir.

::: example ex:twf-stretch (Uzatılmış bir dalga)
$3 \sin 2x$ fonksiyonunun genliği 3, periyodu $\frac{2\pi}{2} = \pi$'dir. Sıfırları $2x = k\pi$ olan yerlerdedir, yani $x = \frac{k\pi}{2}$ noktalarındadır. En büyük değeri olan 3'e, $2x = \frac{\pi}{2} + 2k\pi$ olan yerlerde, yani $x = \frac{\pi}{4} + k\pi$ noktalarında ulaşır.
:::

$A \sin(Bx + C) + D$ biçimindeki her fonksiyon, S19'un diliyle bir sinüzoittir. Bölüm 2, bu tür dalgaları $\sin x$ fonksiyonundan S17'deki hareketlerle adım adım kurar.

::: pitfall pit:twf-degrees (Derece değil, radyan)
Derece kipindeki bir hesap makinesi $\sin 30 = 0.5$ verir. Bu kitapta $\sin 30$, 30 radyanın sinüsüdür ve $\sin 30 \approx -0.988$. Bu bölümün formülleri, örneğin $2\pi$ periyodu, yalnızca radyanla geçerlidir. Hesap yapmadan önce hesap makinesinin kipini kontrol edin.
:::

::: check chk:twf-waves
1. $-2\pi$ ile $2\pi$ arasında $\cos x = 0$ olan bütün $x$ değerlerini bulun ve onları @fig:twf-waves içindeki grafiklerde işaretleyin.
2. $2 \cos 3x$ fonksiyonunun genliğini, periyodunu ve sıfırlarını verin.
3. @prop:twf-shift ile $\sin x = \cos\left(x - \frac{\pi}{2}\right)$ olduğunu gösterin. Sonra @prop:twf-sin-odd ile $\sin x = \cos\left(\frac{\pi}{2} - x\right)$ olduğunu gösterin.
:::
