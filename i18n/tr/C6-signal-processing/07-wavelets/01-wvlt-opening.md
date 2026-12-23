---
title: "Ortalamalar ve farklar"
source: content/C6-signal-processing/07-wavelets/01-wvlt-opening.md
source_hash: "3bf339bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x = (3, 5, 4, 8, 13, 11, 7, 5)$ blok sinyalini alın. Çiftlerinin ortalamaları $(4, 6, 12, 6)$'dır ve yarı farkları, soldakinden sağdaki çıkarılarak, $(-1, -2, 1, 1)$'dir. Her çift, ortalama artı ve eksi yarı fark olarak geri gelir: $3 = 4 - 1$ ve $5 = 4 + 1$. Sonraki iki adım şunları verir:

| Ortalamalar | Yarı farklar |
| --- | --- |
| $(4, 6, 12, 6)$ | $(-1, -2, 1, 1)$ |
| $(5, 9)$ | $(-1, 3)$ |
| $(7)$ | $(-2)$ |

$7$, $-2$, $-1$, $3$, $-1$, $-2$, $1$, $1$ sekiz sayısı bütün sinyali içerir. Birincisi onun ortalamasıdır.

$x$'in enerjisi $478$'dir, ama sekiz sayının karelerinin toplamı $70$'tir. Başka bir çarpanla adım enerjiyi korur.

::: proposition prop:wvlt-haar-step (Ortalamaların ve farkların bir adımı)
$x \in \ell^2(\mathbb{Z})$ için şunları alın:
$$ a[k] = \frac{x[2k] + x[2k + 1]}{\sqrt2} , \qquad d[k] = \frac{x[2k] - x[2k + 1]}{\sqrt2} . $$ {#eq:wvlt-haar-step}
O zaman $\lVert a \rVert^2 + \lVert d \rVert^2 = \lVert x \rVert^2$'dir ve şu geçerlidir:
$$ x[2k] = \frac{a[k] + d[k]}{\sqrt2} , \qquad x[2k + 1] = \frac{a[k] - d[k]}{\sqrt2} . $$ {#eq:wvlt-haar-back}
$x \mapsto (a, d)$ dönüşümü, $\ell^2(\mathbb{Z})$'den $\ell^2(\mathbb{Z}) \times \ell^2(\mathbb{Z})$ üzerine bir üniter dönüşümdür.
:::

::: lean prop:wvlt-haar-step
:::

$\frac{1}{\sqrt2} \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$ matrisi her çifte etki eder ve ortogonaldir. @exr:wvlt-haar-step ayrıntıları ister.

::: example ex:wvlt-haar (Blok sinyalinin enerjisi)
$\frac{1}{\sqrt2}$ çarpanıyla $s$ adımdan sonra ortalamalar $2^{s/2}$ çarpanını taşır, yarı farklar da öyle. Demek ki $x$'in dönüşümü şudur:
$$ \sqrt8 \cdot 7 , \quad \sqrt8 \cdot (-2) , \quad 2 \cdot (-1, 3) , \quad \sqrt2 \cdot (-1, -2, 1, 1) . $$
Enerjiler $392$, $32$, $40$ ve $14$'tür ve toplamları $478 = \lVert x \rVert^2$'dir. Ortalama, enerjinin $\%82$'sini içerir. Ortalamayı ve $\sqrt8 \cdot (-2)$ ve $2 \cdot 3$ farklarını tutarsak hatanın enerjisi $4 + 14 = 18$'dir, yani $\%4$'ten azdır.
:::

## Haar fonksiyonları

Doğru üzerinde bir aralık üzerinden ortalama, bir basamak fonksiyonuyla bir iç çarpımdır; yarı fark ise $1$ ve $-1$ değerlerini alan bir fonksiyonla bir iç çarpımdır.

::: definition def:wvlt-haar (Haar dalgacığı)
$\varphi = \mathbf{1}_{[0, 1)}$ olsun. $\psi = \mathbf{1}_{[0, 1/2)} - \mathbf{1}_{[1/2, 1)}$ fonksiyonuna **Haar dalgacığı** (Haar wavelet) denir. Haar fonksiyonları, $j, k \in \mathbb{Z}$ olmak üzere $\psi_{j, k}(x) = 2^{j/2} \psi(2^j x - k)$ fonksiyonlarıdır.
:::

::: lean def:wvlt-haar
:::

$\psi_{j, k}$ fonksiyonu $[k 2^{-j}, (k + 1) 2^{-j})$ dyadik aralığı üzerinde yaşar. Bu aralığın iki yarısında değerleri $2^{j/2}$ ve $-2^{j/2}$'dir. N7, $[0, 1]$ üzerinde $j \ge 0$ olan Haar fonksiyonlarını $1$ sabitiyle birlikte kullandı. Bütün doğru üzerinde sabit gerekmez.

*Haar fonksiyonları $L^2(\mathbb{R})$'nin bir ortonormal tabanıdır.* N7'de verilen nedenle ortonormaldirler: herhangi ikisinin destekleri ayrıktır ya da biri öbürünün desteği üzerinde sabittir. Şimdi $f$, $[-2^J, 2^J)$ dışında sıfır olsun. Bu aralığın her yarısına ölçeklenen @prop:hilb-haar-complete gereğince $f$, bir Haar fonksiyonları serisi ile $c$ ve $c'$ iki ortalama değer olmak üzere bir $c \, \mathbf{1}_{[0, 2^J)} + c' \, \mathbf{1}_{[-2^J, 0)}$ fonksiyonunun toplamıdır. $[0, 2^{J + i})$ üzerinden ortalama değer $2^{-i} c$'dir, dolayısıyla daha büyük ölçeklerin Haar fonksiyonları $c \, \mathbf{1}_{[0, 2^J)}$'yi $2^{-i} c \, \mathbf{1}_{[0, 2^{J + i})}$'ye çevirir. Bu kalanın normu $2^{-i/2} \cdot |c| \, 2^{J/2}$'dir ve $0$'a yakınsar. Aynısı solda da geçerlidir. Böyle $f$ fonksiyonları $L^2(\mathbb{R})$'de yoğundur, dolayısıyla sistem tamdır.

::: remark rem:wvlt-integral
Her $\psi_{j, k}$'nin integrali $0$'dır, ama $f$'ninki $0$ olmayabilir. Bu bir çelişki değildir, çünkü seri $L^1$'de değil, $L^2$'de yakınsar. $2^{-i} c \, \mathbf{1}_{[0, 2^{J + i})}$ kalanı yassılaşır ve uzar. $L^2$'deki normu $0$'a yakınsar, integrali ise aynı kalır.
:::

::: example ex:wvlt-jump-third (Tek bir sıçrama)
$[0, 1)$ üzerinde $f = \mathbf{1}_{[1/3, 1)}$ olsun. Bir $\langle \psi_{j, k}, f \rangle$ katsayısı ancak sıçrama $\psi_{j, k}$'nin aralığının içindeyse sıfırdan farklıdır. Demek ki her $j \ge 0$ ölçeğinin sıfırdan farklı tek bir katsayısı vardır. $\frac13$'ün, $2^{-j}$'nin en yakın katına uzaklığı her $j \ge 0$ için $\frac13 2^{-j}$'dir, dolayısıyla şu geçerlidir:
$$ |\langle \psi_{j, k}, f \rangle| = 2^{j/2} \cdot \tfrac13 \, 2^{-j} = \tfrac13 \, 2^{-j/2} . $$ {#eq:wvlt-jump-third}
Karelerin toplamı $\frac19 (1 + \frac12 + \frac14 + \dots) = \frac29$'dur. Ortalamanın karesi olan $\frac49$ ile birlikte bu $\frac23 = \lVert f \rVert^2$'dir.
:::

::: check chk:wvlt-opening
1. Bir kaydın son ortalaması $7$'dir. $8$ örneğinin toplamı nedir?
2. $2^J$ örneklik bir kayıt, tek bir sıçrama dışında sabittir. Sıfırdan farklı farkların sayısı en çok kaçtır?
3. $f = \mathbf{1}_{[0, 1)}$'in hangi $\langle \psi_{j, k}, f \rangle$ katsayıları sıfırdan farklıdır ve karelerinin toplamı nedir?
:::
