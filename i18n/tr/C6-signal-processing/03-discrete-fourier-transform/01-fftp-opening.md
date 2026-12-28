---
title: "Bir spektrumu okumak"
source: content/C6-signal-processing/03-discrete-fourier-transform/01-fftp-opening.md
source_hash: "14720f3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılıştaki kaydın, saniyede $F = 8000$ örnekleme hızıyla alınmış $N = 1024$ değeri $x[0], \dots, x[N-1]$ vardır. [[discrete-fourier-transform|Ayrık Fourier dönüşümü]] bunları şuna çevirir:
$$ X[k] = \sum_{n=0}^{N-1} x[n]\, e^{-2\pi i kn/N} , \qquad k = 0, \dots, N - 1 . $$ {#eq:fftp-dft}
Bu ciltte dönüşümün önünde çarpan yoktur. @def:cip-dft tanımındaki üniter biçim $\frac{1}{\sqrt N} X$'tir. Ters dönüşüm $x[n] = \frac1N \sum_k X[k]\, e^{2\pi i kn/N}$'dir.

$X[k]$ elemanı hangi frekansa karşılık gelir? $e^{2\pi i kn/N}$ dalgası $N$ örnekte, yani $\frac NF$ saniyede, $k$ tur atar. Demek ki saniyede $\frac{kF}{N}$ tur atar.

::: definition def:fftp-bin (Frekans kutusu)
$F$ hızıyla $N$ örnek alınmış olsun. @eq:fftp-dft içindeki $k$ indisine, $\frac{kF}{N}$ frekansıyla birlikte, $k$ numaralı **frekans kutusu** (frequency bin) denir. Komşu kutular arasındaki uzaklık $\frac FN$'dir. Bir $\nu$ frekansının kutu cinsinden [konumu]{.idx}, tam sayı olması gerekmeyen $p = \frac{\nu N}{F}$ sayısıdır.
:::

::: lean def:fftp-bin
:::

Aralarındaki fark $F$ olan frekansların örnekleri aynıdır (@prop:smpl-folding). Bu yüzden $k > \frac N2$ kutusu, negatif $\frac{(k - N)F}{N}$ frekansına da karşılık gelir. Sonraki önerme $X[k]$ sayılarının nereden geldiğini söyler. Kaydı, öbür bütün $n \in \mathbb{Z}$ için $x[n] = 0$ alarak genişletin. Bu, [kesilmiş sinyal]{.idx}dir ve @eq:ltis-transform gereğince dönüşümü $\hat x(\omega) = \sum_{n=0}^{N-1} x[n]\, e^{-in\omega}$'dır.

::: proposition prop:fftp-bins (Kutular tek bir eğrinin örnekleridir) {lean="none: this library has only part (c) on real records, not that the bins are samples of one curve"}
$x[0], \dots, x[N-1]$, dönüşümü @eq:fftp-dft ile verilen $X$ olan bir kayıt, $\hat x$ de kesilmiş sinyalin dönüşümü olsun.

(a) $k = 0, \dots, N - 1$ için $X[k] = \hat x\big( \frac{2\pi k}{N} \big)$'dir.

(b) $L \ge N$ olsun. $L - N$ sıfırla devam ettirilen $x$'in $Y$ dönüşümü için $Y[k] = \hat x\big( \frac{2\pi k}{L} \big)$'dir.

(c) $x$ gerçekse, $1 \le k \le N - 1$ için $X[N - k] = \overline{X[k]}$'dir. Demek ki $X[0], \dots, X[\lfloor N/2 \rfloor]$ elemanları öbürlerinin hepsini belirler.
:::

İspat @exr:fftp-bins alıştırmasıdır. Gerçek sinyaller için bir programın yalnızca $0$'dan $\frac N2$'ye kadar olan kutuları yazdırmasının nedeni (c) maddesidir; bunlar $0$'dan $\frac F2$ katlanma frekansına kadar olan frekanslardır.

@fig:fftp-bins içindeki resimde kutular arasında $7.8125$ Hz vardır ve 440 Hz'in konumu $\frac{440 \cdot 1024}{8000} = 56.32$'dir. En büyük eleman 56. kutudadır ve bu kutu $437.5$ Hz'e karşılık gelir. Genlik bu elemandan okunsaydı 1 değil, $\frac2N \lvert X[56] \rvert = 0.840$ olurdu. Eğrinin tepesi iki kutunun arasındadır ve biz yalnızca noktaları görürüz.

## Daha çok nokta ya da daha uzun bir kayıt

\(b) maddesi gereğince [[zero-padding|sıfır doldurma]] aynı eğrinin daha çok noktasını hesaplar. 3072 sıfırla uzunluk 4096 olur ve kutular arasındaki uzaklık dörtte birine iner. Şimdi en büyük eleman, $439.45$ Hz'e karşılık gelen 225. kutudadır. Eski değerler, her dördüncü kutuda, hâlâ yerindedir.

Yeni noktalar, eğrinin zaten kaynaştırmış olduğu tonları ayırmaz. İkisi de genliği 1 olan $\cos(2\pi \nu n/F)$ biçiminde, 440 ve 442 Hz'lik iki ton alın. 1024 örnekte aralarındaki uzaklık $0.26$ kutudur. $\lvert \hat x \rvert$ eğrisinin $441.0$ Hz'de yalnız bir yüksek maksimumu vardır ve kaç sıfır eklenirse eklensin ikincisi ortaya çıkmaz. 4096 örneklik bir kayıt yarım saniye sürer ve orada iki tonun arasındaki uzaklık $1.02$ kutudur. Bunun eğrisinin $439.7$ ve $442.3$ Hz'de iki yüksek maksimumu vardır.

Demek ki hangi tonları ayırabileceğimizi kaydın saniye cinsinden uzunluğu belirler. Kural olarak iki tonun arasında en az bir ya da iki kutuluk bir uzaklık, yani kaydın süresinde bir ya da iki tur fazlası gerekir.

::: check chk:fftp-opening
1. Bir kayıtta, saniyede 48 000 örnekle 2000 örnek vardır. Kutular arasındaki uzaklık nedir? 440 Hz'e en yakın kutu hangisidir?
2. Uzunluğu 8 olan gerçek bir kayıt için $X[1] = 2 - i$ ve $X[3] = 4i$'dir. Başka hangi elemanları biliyorsunuz?
3. Aralarında 1 Hz olan iki tonu ayırmanız gerekiyor. Yukarıdaki kurala göre en az ne kadar süre kayıt yapmalısınız? Daha yüksek bir örnekleme hızı işe yarar mı?
:::
