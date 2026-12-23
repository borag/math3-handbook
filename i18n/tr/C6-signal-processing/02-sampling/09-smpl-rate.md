---
title: "Hızı değiştirmek"
source: content/C6-signal-processing/02-sampling/09-smpl-rate.md
source_hash: "6453c78d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Müzik CD'lerinde saniyede $44\,100$, filmlerin sesinde ise $48\,000$ örnek vardır. Bir CD'deki bir şarkıyı bir filme koymak için bir program, eski örneklerden yeni örnekler hesaplamak zorundadır. Bunu tek bir filtre yapar.

## Daha az örnek, daha çok örnek

$n = 0, \dots, 7$'de değerleri $3, 5, 4, 8, 13, 11, 7, 5$ olan sinyali alın. Her iki değerden birini tutun; $3, 4, 13, 7$ elde edersiniz. Bunların her birinden sonra bir sıfır koyun; $3, 0, 4, 0, 13, 0, 7, 0$ elde edersiniz.

::: definition def:smpl-resampling (Alt örnekleme ve üst örnekleme)
$M \ge 1$ bir tam sayı ve $x$ bir sinyal olsun. $M$ ile **alt örnekleme** (downsampling), $(\downarrow_M x)[n] = x[Mn]$ sinyalini verir. $M$ ile **üst örnekleme** (upsampling), $(\uparrow_M x)[Mn] = x[n]$ olan ve $M$'nin bölmediği bütün zamanlarda değeri $0$ olan $\uparrow_M x$ sinyalini verir.
:::

::: lean def:smpl-resampling
:::

İki dönüşüm de doğrusaldır, ama $M \ge 2$ için zamanla değişmeyen dönüşümler değildir (@def:ltis-lti). $x$'i bir adım kaydırırsanız $\downarrow_2 x$ değerlerin öteki yarısını alır. Bir sonraki ifadedeki $h * x$ evrişimi, @def:ltis-convolution tanımındaki evrişimdir.

::: proposition prop:smpl-resampling (Hız değişikliği için kurallar) {lean="none: the rules need the discrete time Fourier transform of l^1 signals as a function on the circle with its sums over the M branches, which the Lean files do not develop"}
$M \ge 1$ ve $x \in \ell^1$ olsun. Her gerçek $\omega$ için:

1. $\widehat{\uparrow_M x}(\omega) = \hat x(M\omega)$.
2. $\widehat{\downarrow_M x}(\omega) = \frac1M \sum_{j=0}^{M-1} \hat x\big( \frac{\omega + 2\pi j}{M} \big)$.

$h \in \ell^1$ olsun ve $x$ sınırlı olsun. O zaman:

3. $h * (\downarrow_M x) = \downarrow_M \big( (\uparrow_M h) * x \big)$ ve $\uparrow_M (h * x) = (\uparrow_M h) * (\uparrow_M x)$.
:::

::: proof
*Madde 1.* Yalnızca $k = Mn$ zamanları hesaba katılır, dolayısıyla $\sum_k (\uparrow_M x)[k]\, e^{-ik\omega} = \sum_n x[n]\, e^{-inM\omega}$ olur.

*Madde 2*, @exr:smpl-downsampling alıştırmasıdır. $e^{2\pi i jn/M}$ sayılarının $j = 0, \dots, M - 1$ üzerinden ortalaması, $M$, $n$'yi bölüyorsa $1$, öteki durumda $0$'dır ve bu, doğru örnekleri seçer.

*Madde 3.* Bütün toplamlar mutlak yakınsar. $n$ zamanında $\downarrow_M ((\uparrow_M h) * x)$ sinyali $\sum_k h[k]\, x[Mn - Mk]$'dir ve bu $\sum_k h[k]\, (\downarrow_M x)[n - k]$'dir.

İkinci kural için $((\uparrow_M h) * (\uparrow_M x))[r] = \sum_k h[k]\, (\uparrow_M x)[r - Mk]$ olur. $M$, $r$'yi bölmüyorsa bütün terimler $0$'dır. $r = Mn$ ise toplam $\sum_k h[k]\, x[n - k]$'dir.
:::

Üst örnekleme spektrumun grafiğini sıkıştırır, dolayısıyla eski bandın $M$ kopyası bir periyodun içinde bulunur. Madde 2, bu kez bir fonksiyon yerine bir sinyal için, yine @thm:smpl-spectrum teoremidir. Alt örnekleme $M$ gerilmiş kopyayı toplar ve $\frac\pi M \le |\omega| \le \pi$ için $\hat x$ fonksiyonu $0$ olmadıkça bunlar üst üste binebilir. Bu yüzden alt örneklemeden önce, $\frac\pi M$'de biten alçak geçiren bir filtre uygulayın.

::: pitfall pit:smpl-down-first
Filtresiz alt örnekleme katlar. $x[n] = (-1)^n$ sinyali var olan en hızlı tondur. Her iki değerden birini tutun; en yavaş ton olan $1$ sabitini elde edersiniz.
:::

## Hızı bir kesirle değiştirmek

$L$ ve $M$ tam sayılarıyla $F$ hızından $\frac LM F$ hızına geçmek için üç adım kullanın: $L$ ile üst örnekleyin, filtreleyin ve $M$ ile alt örnekleyin. Filtre ortadaki $LF$ hızında çalışır. İki görevi vardır. $\frac\pi L$'nin üstündeki fazladan $L - 1$ kopyayı giderir ve $\frac\pi M$'nin üstünde katlanacak olan her şeyi giderir. Demek ki bandı $\frac\pi L$ ile $\frac\pi M$'nin küçük olanında biter. Kazancı $L$'dir, çünkü sıfırlar sinyalin ortalamasını $L$'de birine indirir.

::: example ex:smpl-three-halves (8000'den 12 000'e)
$x[n] = \cos(\frac{\pi n}{4})$, $F = 8000$'de $1000$ Hz'lik bir ton olsun. $12\,000$ hızını istiyoruz, dolayısıyla $L = 3$ ve $M = 2$'dir.

$\uparrow_3$'ten sonra hız $24\,000$'dir. Madde 1 gereğince $\omega$'daki spektrum, $x$'in $3\omega$'daki spektrumudur. Demek ki $3\omega = \pm\frac\pi4 + 2\pi k$ olan her yerde, yani $[0, \pi]$ içinde $\frac{\pi}{12}$, $\frac{7\pi}{12}$ ve $\frac{3\pi}{4}$'te bir ton vardır. Hertz cinsinden bunlar, her birinin genliği $\frac13$ olmak üzere, $1000$, $7000$ ve $9000$'dir.

Filtre $\frac\pi3$ ile $\frac\pi2$'nin küçük olanında, yani $\frac\pi3$'te ya da $4000$ Hz'de biter ve kazancı $3$'tür. Geriye $\cos(\frac{\pi n}{12})$'yi bırakır. Şimdi $\downarrow_2$, $\cos(\frac{\pi n}{6})$ verir; bu, $12\,000$ hızında $1000$ Hz'lik bir tondur.
:::

Üç adım emeği boşa harcar, çünkü filtrenin girdilerinin çoğu sıfırdır ve çıktılarının çoğu atılır. $h$ ortadaki hızdaki filtreyse sonuç şudur:
$$ y[n] = \big( h * (\uparrow_L x) \big)[Mn] = \sum_k x[k]\, h[Mn - Lk] . $$ {#eq:smpl-resample}
`Resample` programı bu toplamı hesaplar. İdeal filtre ve $L \ge M$ için $h[r] = \operatorname{sinc}(\frac rL)$'dir, dolayısıyla $y[n] = \sum_k x[k] \operatorname{sinc}(\frac{Mn}{L} - k)$ olur. Bu, yeni $\frac{Mn}{LF}$ zamanındaki örnekleme serisidir.

::: example ex:smpl-cd-film (44 100'den 48 000'e)
$44\,100 = 300 \cdot 147$ ve $48\,000 = 300 \cdot 160$ olduğundan $\frac LM = \frac{160}{147}$ gerekir. Ortadaki hız $160 \cdot 44\,100 = 7\,056\,000$ Hz'dir. Filtre, iki katlanma frekansının küçük olanı olan $22\,050$ Hz'de biter ve kazancı $160$'tır.

Çekirdeğin $64$ eski örneğe uzandığını varsayın. O zaman $h$'nin $64 \cdot 160 = 10\,240$ katsayısı vardır. Üç adım saniyede $10\,240 \cdot 7\,056\,000$, yani yaklaşık $7 \cdot 10^{10}$ çarpma ister. @eq:smpl-resample içinde her çıktı katsayıların yalnızca $64$'ünü kullanır, dolayısıyla iş saniyede $64 \cdot 48\,000 = 3\,072\,000$ çarpmadır. Bu, öncekinin $160 \cdot 147 = 23\,520$'de biridir.
:::

@prop:smpl-resampling önermesinin 3. maddesindeki kurallar da iş tasarrufu sağlar: $\downarrow_M$'den önceki bir $\uparrow_M h$ filtresi, onun arkasında, düşük hızda, $h$ filtresine dönüşür. Filtre bankaları ve hızlı dalgacık programları bu iki kuraldan kurulur.

::: check chk:smpl-rate
1. $x[n] = \cos(\frac{3\pi n}{4})$ olsun. $\downarrow_2 x$ hangi tondur?
2. Hangi $L$ ve $M$, saniyede $48\,000$ örneği $32\,000$ örneğe çevirir? Filtrenin bandı hertz cinsinden nerede biter?
:::
