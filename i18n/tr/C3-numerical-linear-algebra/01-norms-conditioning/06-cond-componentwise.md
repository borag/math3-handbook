---
title: Bileşen bazında koşullanma
source: content/C3-numerical-linear-algebra/01-norms-conditioning/06-cond-componentwise.md
source_hash: "ac8cab2d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$Ax = b$ sisteminin ilk denklemini $10^{10}$ ile çarpın. Çözüm değişmez ve hiçbir makul yöntem yeni sisteme eskisinden kötü davranmaz. Yine de @fig:cond-scaling ile gösterildiği gibi $\kappa_\infty$, $10^{10}$'a yakın bir çarpanla büyüyebilir. Norm bazında koşul sayısı, $A$'daki değişimleri tek bir $\lVert \Delta A \rVert$ sayısıyla ölçer. Büyük olan ilk satırın yanında küçük kalan bir değişim, öbür satırların yanında büyük olabilir. Yuvarlama böyle değişimler yapmaz. Her elemanı küçük bir bağıl miktarda değiştirir: saklanan $a_{ij}$, $|\delta_{ij}| \le u$ olmak üzere $a_{ij}(1 + \delta_{ij})$ olur. Bu kısım, $Ax = b$ sisteminin koşulunu bu türden değişimler için ölçer.

## Matrisler arasındaki eşitsizlikler

Bir $M$ matrisi için, vektörlerde olduğu gibi, $|m_{ij}|$ modüllerinden oluşan matrisi $|M|$ ile yazarız. Her $i$ ve $j$ için $m_{ij} \le n_{ij}$ ise $M \le N$ yazarız. Her eleman için üçgen eşitsizliğinden $|M + N| \le |M| + |N|$ ve $|MN| \le |M| \, |N|$ çıkar. $M \ge 0$ ve $|x| \le |y|$ ise $M|x| \le M|y|$ olur. $\infty$-normu mutlak ve monotondur (@prop:cond-absolute-monotone), bu yüzden $|x| \le |y|$ ise $\lVert x \rVert_\infty \le \lVert y \rVert_\infty$ olur ve $\lVert\, |M| \,\rVert_\infty = \lVert M \rVert_\infty$ olur. Ayrıca $M \ge 0$ için, $Me$ satır toplamlarının vektörü olduğundan, $e = (1, \dots, 1)$ olmak üzere $\lVert M \rVert_\infty = \lVert Me \rVert_\infty$ olur.

## Skeel koşul sayısı

$Ax = b$ ve $(A + \Delta A)(x + \Delta x) = b + \Delta b$ olsun; değişimler şunu sağlasın:
$$ |\Delta A| \le \varepsilon |A| , \qquad |\Delta b| \le \varepsilon |b| . $$ {#eq:cond-componentwise-change}
@thm:cond-perturbation ispatındaki gibi $\Delta x = A^{-1}(\Delta b - \Delta A \, x - \Delta A \, \Delta x)$ olur. Şimdi normlar yerine modülleri eleman eleman alırız. $|b| = |Ax| \le |A| \, |x|$ olduğundan şunu buluruz:
$$ |\Delta x| \le \varepsilon |A^{-1}| \big( |A| \, |x| + |A| \, |x| + |A| \, |\Delta x| \big) = \varepsilon \big( 2 |A^{-1}| \, |A| \, |x| + |A^{-1}| \, |A| \, |\Delta x| \big) . $$
$\infty$-normunu alın. Bu, iki koşul sayısı önerir.

::: definition def:cond-skeel (Bileşen bazında koşul sayıları)
$A$ tersinir ve $x \ne 0$ olsun. $Ax = b$ sisteminin $x$ noktasındaki **bileşen bazında koşul sayısı** (componentwise condition number) şudur:
$$ \operatorname{cond}(A, x) = \frac{\lVert\, |A^{-1}| \, |A| \, |x| \,\rVert_\infty}{\lVert x \rVert_\infty} , $$ {#eq:cond-componentwise}
$A$'nın **Skeel koşul sayısı** (Skeel's condition number) ise şudur:
$$ \operatorname{cond}(A) = \lVert\, |A^{-1}| \, |A| \,\rVert_\infty . $$ {#eq:cond-skeel}
:::

::: lean def:cond-skeel
:::

Bu sayılarla yukarıdaki eşitsizlik $\lVert \Delta x \rVert_\infty \le \varepsilon ( 2 \operatorname{cond}(A, x) \lVert x \rVert_\infty + \operatorname{cond}(A) \lVert \Delta x \rVert_\infty )$ verir. Bu yüzden $\varepsilon \operatorname{cond}(A) < 1$ için şu eşitsizlik elde edilir:
$$ \frac{\lVert \Delta x \rVert_\infty}{\lVert x \rVert_\infty} \le \frac{2 \varepsilon \operatorname{cond}(A, x)}{1 - \varepsilon \operatorname{cond}(A)} . $$ {#eq:cond-componentwise-bound}
Bu, @eq:cond-componentwise-change değişimleri için @eq:cond-perturbation eşitsizliğinin benzeridir ve 2 çarpanı farkıyla keskindir [@higham2002, Kısım 7.2].

Üç sayı sıralıdır:
$$ \operatorname{cond}(A, x) \le \operatorname{cond}(A) \le \kappa_\infty(A) . $$ {#eq:cond-order}
İlk eşitsizlik, $|A^{-1}| \, |A| \, |x| \le \lVert x \rVert_\infty |A^{-1}| \, |A| \, e$ olduğu için geçerlidir ve $x = e$ için eşitlik sağlanır. Yani $\operatorname{cond}(A)$, $\operatorname{cond}(A, x)$'in en büyük değeridir. İkincisi, $\lVert\, |A^{-1}| \, |A| \,\rVert_\infty \le \lVert\, |A^{-1}| \,\rVert_\infty \lVert\, |A| \,\rVert_\infty = \lVert A^{-1} \rVert_\infty \lVert A \rVert_\infty$ olduğu için geçerlidir.

Örnek: satırları $(1, 2)$ ve $(3, 4)$ olan $A$ için
$$ |A^{-1}| \, |A| = \begin{bmatrix} 2 & 1 \\ 1.5 & 0.5 \end{bmatrix} \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} = \begin{bmatrix} 5 & 8 \\ 3 & 5 \end{bmatrix} , $$
dolayısıyla $\operatorname{cond}(A) = 13$ olur, oysa $\kappa_\infty(A) = 21$'dir. `TestSkeelAndScaling` testi bu değeri kontrol eder.

$\operatorname{cond}(A)$'nın ana özelliği, satırların ölçeklenmesinin onu değiştirmemesidir. $D$ tersinir bir köşegen matris olsun. Köşegen bir çarpan yalnızca satırları ya da sütunları çarptığı için $|(DA)^{-1}| = |A^{-1}| \, |D^{-1}|$ ve $|DA| = |D| \, |A|$ olur. $|D^{-1}| \, |D| = I$ olduğundan şunu buluruz:
$$ \operatorname{cond}(DA) = \lVert\, |A^{-1}| \, |D^{-1}| \, |D| \, |A| \,\rVert_\infty = \operatorname{cond}(A) . $$ {#eq:cond-row-scaling}
@eq:cond-componentwise-change değişimleri de ölçeklenmeyi görmez: $|\Delta A| \le \varepsilon |A|$ ise $|D \Delta A| \le \varepsilon |DA|$ olur. Sütunların ölçeklenmesi başka bir konudur. Bilinmeyenleri değiştirir ve $\operatorname{cond}(A)$'yı değiştirir.

## Satırların en iyi ölçeklenmesi

$\kappa_\infty(DA)$ fonksiyonu $D$'ye bağlıdır ve @eq:cond-order ile @eq:cond-row-scaling gereğince hiçbir zaman $\operatorname{cond}(A)$'nın altına inmez. Bauer, en iyi $D$'nin bu değere ulaştığını göstermiştir [@bauer1963].

::: theorem thm:cond-bauer-scaling (Satır ölçeklemesi için Bauer teoremi) {lean="none: the minimum over all diagonal scalings needs the infinity norm of DA as a maximum of row sums, and Mathlib has no row scaling"}
$A$ tersinir olsun. Tersinir her köşegen $D$ matrisi için $\kappa_\infty(DA) \ge \operatorname{cond}(A)$ olur. $D = \operatorname{diag}(d_1, \dots, d_n)$ ve $d_i = 1/(|A| e)_i$ için eşitlik sağlanır. Bu seçim $A$'nın her satırını 1-normu 1 olacak biçimde ölçekler. Yani
$$ \operatorname{cond}(A) = \min_D \kappa_\infty(DA) . $$ {#eq:cond-bauer}
:::

::: proof
@eq:cond-row-scaling ve @eq:cond-order gereğince $\operatorname{cond}(A) = \operatorname{cond}(DA) \le \kappa_\infty(DA)$ olur. Şimdi $d_i = 1/(|A|e)_i$ olsun. Bu, $A$'nın $i$ numaralı satırının 1-normunun tersidir; $A$ tersinir olduğu için bu norm sıfır değildir. $DA$'nın her satırının 1-normu 1'dir, bu yüzden $\lVert DA \rVert_\infty = 1$ olur. $|A^{-1} D^{-1}| = |A^{-1}| \, |D^{-1}|$ matrisinin negatif elemanı yoktur ve $|D^{-1}| e = |A| e$ olur. Böylece şunu buluruz:
$$ \lVert A^{-1} D^{-1} \rVert_\infty = \lVert\, |A^{-1}| \, |D^{-1}| e \,\rVert_\infty = \lVert\, |A^{-1}| \, |A| e \,\rVert_\infty = \lVert\, |A^{-1}| \, |A| \,\rVert_\infty = \operatorname{cond}(A) . $$
Dolayısıyla $\kappa_\infty(DA) = 1 \cdot \operatorname{cond}(A)$ olur.
:::

Bu ölçeklemeye satır **dengeleme** (equilibration) denir: satırlar aynı norma sahip olacak biçimde ölçeklenir. Uygulamada satırlar, çoğu zaman sütunlar da ölçeklenir ve ölçek çarpanları 2'nin kuvvetlerine yuvarlanır, böylece ölçeklemenin kendisi yuvarlama hatası yapmaz. LAPACK'ın `xGEEQUB` rutini bu türden ölçek çarpanlarını hesaplar. Aşağıdaki algoritma $\operatorname{cond}(A)$'yı ve dengelenmiş matrisi hesaplar.

::: algorithm alg:cond-skeel (Skeel koşul sayısı ve satır dengeleme)
1. $X = A^{-1}$ matrisini kısmi pivotlamalı LU ile hesaplayın
2. $\operatorname{cond}(A) = \lVert\, |X| \, |A| \,\rVert_\infty$ değerini döndürün
3. $i = 1, \dots, n$ için:
4. | $d_i \leftarrow 1 / \lVert A \text{ matrisinin } i \text{. satırı} \rVert_1$
5. | $DA$ matrisinin $i$. satırı $\leftarrow d_i \cdot$ ($A$ matrisinin $i$. satırı)
6. $d$ ve $DA$'yı döndürün
:::

`norms` paketinin `Skeel` fonksiyonu 1. ve 2. satırları, `Equilibrate` ise 3., 4., 5. ve 6. satırları yapar.

```go file=examples/C3/norms/norms.go region=skeel
X, err := mat.Inverse(A)
if err != nil {
    return math.Inf(1), err
}
return mat.Mul(X.Abs(), A.Abs()).NormInf(), nil
```

```go file=examples/C3/norms/norms.go region=equilibrate
d := make([]float64, A.Rows)
DA := A.Copy()
for i := range d {
    d[i] = 1 / mat.Norm1Vec(A.Row(i))
    for j := range DA.Row(i) {
        DA.Row(i)[j] *= d[i]
    }
}
```

@fig:cond-scaling, kötü ölçeklenmiş bir matris ailesi için üç sayıyı gösterir. `TestSkeelAndScaling` testi 5. mertebeden rastgele bir matris alır. $\operatorname{cond}$'un $10^8$'e kadar satır ölçeklemelerinde değişmediğini kontrol eder. Ayrıca dengelenmiş matrisin $\kappa_\infty$ değerinin $\operatorname{cond}(A)$'ya on basamağa kadar eşit olduğunu ve rastgele köşegen ölçeklemelerin hiçbir zaman daha küçük bir $\kappa_\infty$ vermediğini kontrol eder.

::: figure fig:cond-scaling {fig=c3-cond-scaling width=0.8}
$B$ matrisinin satırları $(4, 1, 0, 1)$, $(1, 4, 1, 0)$, $(0, 1, 4, 1)$ ve $(1, 0, 2, 5)$ olsun ve $k = 0, \dots, 10$ için $D_k = \operatorname{diag}(10^k, 1, 1, 1)$ olsun. $D_k B$ matrisleri için $\kappa_\infty(D_k B)$ koşul sayısı (noktalar) $4$'ten yaklaşık $2.8 \cdot 10^{10}$'a büyür. Skeel sayısı $\operatorname{cond}(D_k B)$ (çizgi) ve dengelenmiş matrisin $\kappa_\infty$ değeri (daireler) her $k$ için $101/29 \approx 3.48$'de kalır.
:::

::: check chk:cond-componentwise
1. $A = \operatorname{diag}(1, 10^{-8})$ için $\operatorname{cond}(A)$'yı bulun ve $\kappa_\infty(A)$ ile karşılaştırın.
2. Satırları $(1, 2)$ ve $(3, 4)$ olan $A$ için $x = (1, 0)$ noktasında $\operatorname{cond}(A, x)$'i bulun.
3. Satırları $(1, 2)$ ve $(3, 4)$ olan $A$ için @thm:cond-bauer-scaling içindeki satır ölçeklemesi $D$'yi bulun ve $\kappa_\infty(DA) = 13$ olduğunu kontrol edin.
:::
