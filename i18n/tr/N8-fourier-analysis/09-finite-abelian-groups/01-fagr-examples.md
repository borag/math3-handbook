---
title: "Ayrık dönüşüm, yeniden"
source: content/N8-fourier-analysis/09-finite-abelian-groups/01-fagr-examples.md
source_hash: "386b8975"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A2, $\mathbb{C}^N$'deki bir $x$ vektörünün ayrık Fourier dönüşümünü (@def:cip-dft) şöyle tanımladı:
$$ X_k = \frac{1}{\sqrt N} \sum_{j=0}^{N-1} e^{-2\pi i jk/N} x_j , \qquad k = 0, \dots, N - 1 . $$ {#eq:fagr-unitary}
$\frac{1}{\sqrt N}$ çarpanıyla bu, üniter bir dönüşümdür (@prop:cip-dft-unitary). $x = (1, 2, 3, 4)$ için $X = (5, -1 + i, -1, -1 - i)$ verir ve iki vektörün de uzunluğunun karesi $30$'dur (@ex:cip-dft-four).

$j$ indislerini $N$ modülündeki kalan sınıfları olarak görmek en iyisidir, çünkü $j$ ya da $k$ sayısı $N$ kadar büyüdüğünde $e^{-2\pi i jk/N}$ değişmez. Demek ki $\mathbb{C}^N$'deki bir vektör $\mathbb{Z}/N\mathbb{Z}$ üzerinde bir fonksiyondur ve @eq:fagr-unitary onu $e^{2\pi i jk/N}$ dalgalarıyla karşılaştırır. Böyle dalgalar bu kitapta üç kez ortaya çıktı:

- çember üzerinde, her $n$ tam sayısı için $e^{in\theta}$;
- doğru üzerinde, her gerçek $\xi$ için $e^{2\pi i x\xi}$;
- $\mathbb{Z}/N\mathbb{Z}$ üzerinde, her $k$ sınıfı için $e^{2\pi i jk/N}$.

Her durumda dalganın modülü $1$'dir ve dalga, $e^{in(\theta + \eta)} = e^{in\theta} e^{in\eta}$ eşitliğindeki gibi, bir toplamı bir çarpıma dönüştürür. Bu bölümün birinci sorusu bu özelliğin nereye kadar götürdüğüdür. Kısım 9.2 onu herhangi bir sonlu değişmeli grup üzerinde bir dalganın tanımı olarak alır, Kısım 9.3 ise her zaman yeterince dalga bulunduğunu ispatlar. Kısım 9.5, A1'in Kısım 13.7'de sözünü ettiği JPEG biçiminin kosinüslerini açıklar.

İkinci soru, nasıl hesaplanacağıdır. @eq:fagr-unitary tanımı, $k$'nin $N$ değerinin her biri için $N$ çarpım ister.

::: algorithm alg:fagr-dft (Doğrudan dönüşüm)
1. girdi: $a_0, \dots, a_{N-1}$ karmaşık sayıları.
2. $r = 0, \dots, N - 1$ için $w_r = e^{-2\pi i r/N}$ kuvvetlerini saklayın.
3. Her $k = 0, \dots, N - 1$ için, $j = 0, \dots, N - 1$ olmak üzere $r = jk \bmod N$ ile $a_j w_r$ çarpımlarını toplayın ve toplama $A_k$ deyin.
4. çıktı: $N^2$ karmaşık çarpmadan sonra $A_0, \dots, A_{N-1}$.
:::

```go file=examples/N8/fft/fft.go region=dft
A := make([]complex128, N)
for k := range N {
    for j := range N {
        A[k] += a[j] * w[j*k%N]
        count++
    }
}
return A, count
```

$44\,100$ örnekli bir saniyelik ses için bu, yaklaşık $1.9 \cdot 10^9$ çarpmadır. Kısım 9.6 daha hızlı bir yöntem bulur.

Toplamın önünde üç farklı çarpan kullanılmaktadır, bu yüzden kendimizinkini şimdi belirliyoruz. Algoritmalar, Mathlib'in yaptığı gibi, $A_k$ yalın toplamını hesaplar. A2, $X_k = \frac{1}{\sqrt N} A_k$ alır. Kısım 9.3'ten başlayarak bir fonksiyonun dönüşümü, çember üzerindeki Fourier katsayılarında olduğu gibi, bir ortalamadır: $\frac1N A_k$.

::: check chk:fagr-examples
1. $x = (1, 2, 3, 4)$ için $A_k$ yalın toplamları ve $\frac14 A_k$ ortalamaları nedir?
2. Çember, doğru ve $\mathbb{Z}/N\mathbb{Z}$ üzerindeki dalgaların ortak iki özelliği hangileridir?
3. $N = 1024$ için @alg:fagr-dft kaç çarpma yapar?
:::
