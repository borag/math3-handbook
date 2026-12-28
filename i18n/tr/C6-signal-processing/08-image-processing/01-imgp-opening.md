---
title: "Tablo olarak bir resim"
source: content/C6-signal-processing/08-image-processing/01-imgp-opening.md
source_hash: "75e0c25c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gri tonlu bir fotoğraf bir sayı tablosudur, her küçük kare için bir sayı vardır.

::: definition def:imgp-image (Sayısal görüntü)
$M$ satırlı ve $N$ sütunlu bir **sayısal görüntü** (digital image), $0 \le i < M$ ve $0 \le j < N$ olan $(i, j)$ ikilileri üzerinde gerçek bir $f$ fonksiyonudur. $f[i,j]$ sayısı, yukarıdan sayılan $i$ satırındaki ve soldan sayılan $j$ sütunundaki gri değerdir. Her $(i, j)$ ikilisi bir **piksel**dir (pixel).
:::

::: lean def:imgp-image
:::

Burada $0$ genellikle siyah, $1$ ya da $255$ beyazdır. Bir görüntünün *histogramı*, her gri değerin kaç pikselde bulunduğunu sayar. Piksellerin nerede olduğunu unutur.

## Maskeler

Düzlemde bir filtre her değerin yerine, komşularının ağırlıklı bir toplamını koyar. Ağırlıklar, $|k| \le a$ ve $|l| \le b$ olmak üzere $h[k,l]$ *maskesidir*. Çıktı şudur:
$$ g[i,j] = \sum_{k=-a}^{a} \sum_{l=-b}^{b} h[k,l] \, f[i-k, \, j-l] . $$ {#eq:imgp-filter}
Bu, @def:ltis-convolution tanımındaki evrişimin iki indisli hâlidir. Sınırın yakınında toplam, görüntünün dışındaki pikselleri ister. Orada en yakın pikselin değerini alırız. Demek ki toplamı $1$ olan bir maske her sabit görüntüyü korur.

$3 \times 3$ pikselin ortalamasının dokuz elemanı vardır, hepsi $\frac19$'dur. Satırı $(\frac12, 0, -\frac12)$ olan maske $\frac12 (f[i, j+1] - f[i, j-1])$ verir. Bu, resmin satır boyunca sabit olduğu yerde $0$'dır, gri değerin satır boyunca değiştiği yerde ise büyüktür. @fig:imgp-masks üç maskeyi iş başında gösterir.

::: figure fig:imgp-masks {fig=c6-imgp-masks width=0.95}
Soldan sağa: $64 \times 64$ piksellik bir resim, $5 \times 5$ pikselin ortalaması, genişliği $2$ olan Gauss filtresi (@sec:imgp-gaussian) ve satır boyunca fark. Son resimde $0$ gridir.
:::

## Bir geçiş yerine iki geçiş

::: definition def:imgp-separable (Ayrılabilir filtre)
$u$ ve $v$ gibi iki vektör için $h[k,l] = u[k] \, v[l]$ ise $h$ maskesi ayrılabilirdir. Bu maskeli filtreye **ayrılabilir filtre** (separable filter) denir.
:::

::: lean def:imgp-separable
:::

Matris olarak $h = u v^{\mathsf T}$, @fig:imgp-separable içindeki gibi, bir sütun ile bir satırın çarpımıdır. $3 \times 3$ pikselin ortalaması için $u = v = \frac13 (1, 1, 1)$'dir.

::: figure fig:imgp-separable {fig=c6-imgp-separable width=0.6}
Genişliği $1$ olan Gauss filtresinin maskesi bir sütun ile bir satırın çarpımıdır. Koyu kareler büyük ağırlıklardır.
:::

::: proposition prop:imgp-separable (Ayrılabilir maskelerin rankı 1'dir) {lean="none: this library has only one direction, from separable to rank 1, not the converse"}
$0$ olmayan bir maske ancak ve ancak matrisinin rankı $1$ ise ayrılabilirdir. $h = u v^{\mathsf T}$ ise $h$ maskeli filtre, önce $v^{\mathsf T}$ satırlı filtrenin, ardından $u$ sütunlu filtrenin uygulanmasıdır.
:::

Birinci kısım matrisler üzerine bir olgudur. İkinci kısım için @eq:imgp-filter içinde önce $l$ üzerinden toplayın:
$$ g[i,j] = \sum_k u[k] \Big( \sum_l v[l] \, f[i-k, \, j-l] \Big) . $$ {#eq:imgp-two-passes}
Ayrıntıları, sınırla birlikte, @exr:imgp-separable alıştırmasında bulursunuz. $p$ satır ve $q$ sütun için iki geçiş piksel başına $p + q$ çarpmaya, doğrudan toplam ise $pq$ çarpmaya mal olur. $9 \times 9$ için bu, $81$ yerine $18$'dir.

Rankı $r$ olan bir maske $r$ ayrılabilir maskenin toplamıdır, dolayısıyla böyle $r$ geçiş çifti yeter. Ayrık Laplasyenin
$$ \begin{pmatrix} 0 & 1 & 0 \\ 1 & -4 & 1 \\ 0 & 1 & 0 \end{pmatrix} $$ {#eq:imgp-laplace-mask}
maskesinin rankı $2$'dir. Bu maske, satırlar boyunca $(1, -2, 1)$ ikinci farkı ile sütunlar boyunca aynısının toplamıdır.

::: check chk:imgp-opening
1. Bir görüntünün $M = 480$ satırı ve $N = 640$ sütunu vardır. Kaç pikseli vardır ve sol alt köşede hangi piksel bulunur?
2. Hangi maske resmi bir piksel sağa kaydırır?
3. $15 \times 15$ pikselin ortalaması piksel başına doğrudan kaç çarpmaya, ayrılabilir filtre olarak kaç çarpmaya mal olur?
:::
