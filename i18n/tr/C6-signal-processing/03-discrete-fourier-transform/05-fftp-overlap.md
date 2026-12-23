---
title: "Uzun evrişimler"
source: content/C6-signal-processing/03-discrete-fourier-transform/05-fftp-overlap.md
source_hash: "2b2436d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M + 1$ katsayılı bir filtre bir sinyale $y[n] = \sum_{m=0}^{M} h[m]\, x[n - m]$ ile etki eder. Bu, örnek başına $M + 1$ çarpmaya mal olur. Sinyalin bütününün tek bir dönüşümü daha ucuz olurdu, ama bir telefon görüşmesinin henüz son örneği yoktur. Sinyali bloklara keseriz.

::: proposition prop:fftp-overlap-add (Örtüştür ve topla) {lean="none: the block decomposition of a convolution with the overlaps of the blocks is a bookkeeping of finite sums with no short proof from Mathlib"}
$h$, $n < 0$ ve $n > M$ için $h[n] = 0$ olan bir filtre olsun. $x$, $n < 0$ için $x[n] = 0$ olan bir sinyal, $B \ge 1$ olsun ve şunu alın:
$$ x_j[n] = \begin{cases} x[n] & \text{eğer } jB \le n < (j+1)B , \\ 0 & \text{aksi durumda,} \end{cases} \qquad j = 0, 1, 2, \dots $$

(a) $y = h * x$, $\sum_{j \ge 0} h * x_j$ toplamıdır ve her $n$'de yalnızca sonlu sayıda terim sıfırdan farklıdır.

(b) $h * x_j$, $jB \le n < (j+1)B + M$ dışında sıfırdır.

(c) $L \ge B + M$ olsun. O zaman $h * x_j$'nin $n = jB$'den $jB + L - 1$'e kadarki değerleri, ikisi de sıfırlarla devam ettirilen $h[0], \dots, h[M]$ filtresi ile $x[jB], \dots, x[jB + B - 1]$ bloğunun $L$ uzunluğundaki dairesel evrişimidir.
:::

::: proof
(a) $x = \sum_j x_j$'dir, her $n$ için en çok bir terim sıfırdan farklıdır ve $y[n]$, $h[m]\, x[n - m]$'lerin sonlu bir toplamıdır.

(b) $h[m]\, x_j[n - m] \ne 0$ ise $0 \le m \le M$ ve $jB \le n - m \le (j+1)B - 1$'dir. İkisini toplayın.

(c) Bu, uzunlukları $M + 1$ ve $B$ olan ve evrişiminin uzunluğu $B + M \le L$ olan iki sonlu sinyal için @prop:tgi-zero-padding önermesidir.
:::

Komşu iki bloğun çıktıları $M$ yerde örtüşür ve orada onları toplarız. Buna **örtüştür ve topla yöntemi** (overlap-add method) denir; @fig:fftp-overlap onu üç blok için gösterir.

::: algorithm alg:fftp-overlap-add (Örtüştür ve topla yöntemi)
Girdi: $n < 0$ için $x[n] = 0$ olan bir $x$ sinyali, bir $h[0], \dots, h[M]$ filtresi, bir $L > M$ uzunluğu.

1. $B \leftarrow L - M$ ve $H \leftarrow$ sıfırlarla $L$ uzunluğuna kadar devam ettirilen $h$'nin dönüşümü
2. $y \leftarrow 0$
3. sinyal sürdükçe $j = 0, 1, 2, \dots$ için
4. | $V \leftarrow$ sıfırlarla $L$ uzunluğuna kadar devam ettirilen $x[jB], \dots, x[jB + B - 1]$'in dönüşümü
5. | $v \leftarrow$ $H[k] V[k]$'nin ters dönüşümü
6. | $n = 0, \dots, L - 1$ için $y[jB + n] \leftarrow y[jB + n] + v[n]$
7. | $y[jB], \dots, y[jB + B - 1]$ değerleri kesinleşmiştir
:::

```go file=examples/C6/fft/overlap.go region=overlap
B := L - len(h) + 1
H := Mixed(complexes(h, L))
y := make([]float64, len(x)+len(h)-1)
for s := 0; s < len(x); s += B {
    Y := Mixed(complexes(x[s:min(s+B, len(x))], L))
    for k := range Y {
        Y[k] *= H[k]
    }
    for n, v := range Inverse(Y) {
        if s+n < len(y) {
            y[s+n] += real(v)
        }
    }
}
return y
```

::: figure fig:fftp-overlap {fig=c6-fftp-overlap width=1}
60 örneklik bir sinyal, $h[n] = \frac19$ olan 9 katsayıyla, $B = 20$'lik bloklar hâlinde filtrelenir. Üst bölüm: sinyal ve kesme yerleri. Ortada: her biri 28 değerli üç $h * x_j$ çıktısı, alt alta (düz, kesikli ve noktalı). Alt bölüm: bunların toplamı, yani $h * x$. Boyalı yerlerde iki çıktı örtüşür.
:::

Bloklar ne kadar uzun olmalıdır? Her blok $L$ uzunluğunda iki dönüşüm ve $L$ çarpma gerektirir ve $B = L - M$ kesinleşmiş değer verir. 2 tabanıyla çıktı örneği başına karmaşık çarpma sayısı şudur:
$$ \frac{L \log_2 L + L}{L - M} . $$ {#eq:fftp-block-cost}
Küçük bir $L$ örtüşmeyi boşa harcar, büyük bir $L$ logaritmanın bedelini öder. 129 katsayılı, yani $M = 128$ olan bir filtre için sayılar şöyledir:

| $L$ | 256 | 512 | 1024 | 2048 | 4096 |
| --- | --- | --- | --- | --- | --- |
| $B$ | 128 | 384 | 896 | 1920 | 3968 |
| örnek başına çarpma | 18.00 | 13.33 | 12.57 | 12.80 | 13.42 |

2'nin en iyi kuvveti $L = 1024$'tür ve minimum yassıdır. Bir karmaşık çarpmada dört gerçek çarpma vardır, dolayısıyla bu, doğrudan toplamın $129$'una karşı örnek başına $50.3$ gerçek çarpmadır. Sinyal ve filtre gerçektir, bu yüzden tek bir karmaşık dönüşüm, biri gerçek kısımda ve biri sanal kısımda olmak üzere iki blok taşıyabilir. O zaman sayı $25.1$'e iner.

Bedeli bir gecikmedir. $y[jB]$ değeri ancak $j$ bloğunun bütünü geldikten sonra çıkabilir. Saniyede 8000 örnekle, 896 örneklik bir blok $0.112$ saniye sürer. Bir görüşme için bu uzun bir süredir ve daha kısa bir blok, daha pahalı olduğu hâlde, daha iyi olabilir.

::: check chk:fftp-overlap
1. Bir filtrenin 3 katsayısı vardır ve $B = 4$'tür. Hangi $y[n]$ çıktıları iki bloktan katkı alır?
2. 4\. adımda $L = B$ kullanırsanız ne bozulur?
3. $129$ katsayı ve $L = 4096$ için, saniyede 8000 örnekle gecikme ne kadardır?
:::
