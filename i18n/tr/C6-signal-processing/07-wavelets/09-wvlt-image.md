---
title: "İki yön"
source: content/C6-signal-processing/07-wavelets/09-wvlt-image.md
source_hash: "fec22cea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir görüntü iki değişkenli bir fonksiyondur. Onu $x$ yönünde, sonra $y$ yönünde dönüştürürüz. Bir adım için bu, dört çeyrek verir: iki yönde de ortalamalar, yönlerden birinde ayrıntılar ve iki yönde de ayrıntılar. Fonksiyonlar cinsinden:

::: proposition prop:wvlt-two-dimensions (Düzlemde dalgacıklar) {lean="none: the wavelets in the plane need a multiresolution analysis on L^2 of the line and tensor products of Hilbert bases of L^2, which Mathlib does not have"}
$\varphi$ ve $\psi$, bir çok çözünürlüklü analizin ölçekleme fonksiyonu ve dalgacığı olsun. Şu fonksiyonlar
$$ \varphi_{j, k}(x) \, \psi_{j, l}(y) , \qquad \psi_{j, k}(x) \, \varphi_{j, l}(y) , \qquad \psi_{j, k}(x) \, \psi_{j, l}(y) , \qquad j, k, l \in \mathbb{Z} , $$ {#eq:wvlt-plane}
$L^2(\mathbb{R}^2)$'nin bir ortonormal tabanıdır.
:::

$\varphi_{j, k}(x) \varphi_{j, l}(y)$ çarpımları, $j$ ile büyüyen bir uzay gerer. $j$'den $j + 1$'e adım üç tür ayrıntı ekler, çünkü $(V_j \oplus W_j) \otimes (V_j \oplus W_j)$'nin $V_j \otimes V_j$'den başka üç parçası vardır. @exr:wvlt-two-dimensions ispatı ister.

Üç tür farklı şeyler görür. $\varphi(x) \psi(y)$ çarpımı $x$ boyunca bir ortalama, $y$ boyunca bir farktır, dolayısıyla yatay kenarlara yanıt verir. $\psi(x) \varphi(y)$ çarpımı düşey kenarlara, $\psi(x) \psi(y)$ ise köşelere ve eğik kenarlara yanıt verir.

::: example ex:wvlt-small-image (Küçük bir görüntü)
Haar filtrelerini ve dört satırlı ve dört sütunlu şu görüntüyü alın:
$$ \begin{pmatrix} 2 & 2 & 2 & 6 \\ 2 & 2 & 2 & 6 \\ 2 & 2 & 2 & 6 \\ 8 & 8 & 8 & 8 \end{pmatrix} . $$
Dört piksellik bir $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ bloğu, $\frac12 (a + b + c + d)$ ortalamasını ve $y$ boyunca $\frac12 (a + b - c - d)$, $x$ boyunca $\frac12 (a - b + c - d)$ ve ikisi boyunca $\frac12 (a - b - c + d)$ ayrıntılarını verir. Dört blok için sonuçlar şunlardır:
$$ \begin{pmatrix} 4 & 8 \\ 10 & 12 \end{pmatrix} , \qquad \begin{pmatrix} 0 & 0 \\ -6 & -4 \end{pmatrix} , \qquad \begin{pmatrix} 0 & -4 \\ 0 & -2 \end{pmatrix} , \qquad \begin{pmatrix} 0 & 0 \\ 0 & -2 \end{pmatrix} . $$
İkinci tablo son satırın üstündeki kenarı, üçüncüsü son sütundan önceki kenarı gösterir. Görüntünün enerjisi $400$'dür ve dört tablo bunun $324$, $52$, $20$ ve $4$'ünü içerir.
:::

$N$ pikselli bir görüntü üzerinde bir adım, satırlar için $2LN$'den az işleme, sütunlar için de aynısına mal olur. Sonraki adımda $\frac N4$ piksel vardır. Demek ki bütün dönüşüm $4LN (1 + \frac14 + \dots) = \frac{16}{3} LN$'den az işlem gerektirir.

@fig:wvlt-image içindeki resimde ayrıntıların çoğu $0$'a yakındır. En büyük katsayıları tutar ve öbürlerini $0$ yaparsak kenarlar keskin, pürüzsüz parçalar pürüzsüz kalır. Bölüm 8, görüntülerin sıkıştırılması için bunu kosinüs dönüşümüyle karşılaştırır, Bölüm 9 ise böyle kısa bir toplamın ne kadar iyi olabileceğini sorar. Bir sınır da vardır. Uzunluğu $1$ olan eğri bir kenar, $j$ ölçeğinin yaklaşık $2^j$ karesiyle karşılaşır, dolayısıyla düzlemdeki bir kenar, doğrudaki bir sıçramadan çok daha fazla katsayıya mal olur.

::: figure fig:wvlt-image {fig=c6-wvlt-image width=0.95}
$128 \times 128$ piksellik bir test görüntüsü (solda) ve dört katsayılı filtreyle iki ölçek üzerinden dönüşümü (sağda). Sol üstteki küçük kare ortalamaları içerir. Öbür parçalarda koyu, büyük bir ayrıntı demektir. Ayrıntılar yalnızca kenarlarda büyüktür.
:::

::: check chk:wvlt-image
1. Bir görüntü $x$ boyunca sabittir. Üç tür ayrıntıdan hangileri $0$'dır?
2. $N$ pikselli bir görüntünün dönüşümündeki sayıların kaçı üç adımdan sonra ortalamadır?
:::
