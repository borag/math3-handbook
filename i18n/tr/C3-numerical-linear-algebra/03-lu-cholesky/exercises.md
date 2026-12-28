---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/03-lu-cholesky/exercises.md
source_hash: "29225b69"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:luc-two-by-two {level=1}
$A = \begin{pmatrix} 4 & 3 \\ 6 & 3 \end{pmatrix}$ olsun.

1. Pivotlama yapmadan $A$'nın LU çarpanlarını bulun.
2. Kısmi pivotlama ile $P A = L U$ olacak şekilde $P$, $L$ ve $U$'yu bulun.
3. 2\. maddenin çarpanlarıyla $b = (7, 9)$ için $A x = b$ denklemini çözün.
:::

::: exercise exr:luc-blocked-cost {level=1}
$n = k b$ olsun ve @sec:luc-lu içindeki sağa bakan bloklu LU'nun flop sayısını baş mertebeye kadar sayın. Etkin bloğunun mertebesi $m$ olan adımı ele alın. Panelin $m$ satırı ve $b$ sütunu vardır, $U_{12}$ için yapılan çözümün $m - b$ sağ tarafı vardır ve güncelleme, iç boyutu $b$ olan bir çarpımdır.

1. Panellerin toplamda yaklaşık $\frac{1}{2} n^{2} b$ flop tuttuğunu ve çözümlerin de yaklaşık aynı kadar tuttuğunu gösterin.
2. Güncellemelerin, $n b^{2}$ mertebesindeki terimler farkıyla, $\frac{2}{3} n^{3} - n^{2} b$ flop tuttuğunu gösterin.
3. Yalnızca paneller 2. düzeyde çalışır. 3. düzeyin dışındaki flop oranının yaklaşık $3b/(4n)$ olduğunu gösterin ve bunu $n = 1000$ ve $b = 64$ için hesaplayın.
:::

::: exercise exr:luc-schur-three {level=1}
$A = \begin{pmatrix} 4 & 2 & 2 \\ 2 & 5 & 1 \\ 2 & 1 & 6 \end{pmatrix}$ olsun.

1. $A$ içinde $a_{11}$'in Schur tümleyenini hesaplayın.
2. Mertebesi 2 olan baştaki $A_{11}$ bloğunun Schur tümleyenini hesaplayın.
3. 1\. maddede bulunan matriste $(1, 1)$ elemanının Schur tümleyeninin 2. maddedeki sayıya eşit olduğunu kontrol edin ve @prop:luc-schur-det ile $\det A$ değerini iki yolla hesaplayın.
:::

::: exercise exr:luc-blas-levels {level=1}
Her işlem için flop sayısını ve bir kez okunup bir kez yazılan sayıların adedini sayın. İşlemin BLAS düzeyini söyleyin.

1. Uzunluğu $n$ olan iki vektörün iç çarpımı $x^{\mathsf T} y$.
2. Bloklu LU'nun $A_{22} \leftarrow A_{22} - L_{21} U_{12}$ güncellemesi. Burada $A_{22}$'nin boyutu $n \times n$, $L_{21}$'in boyutu $n \times b$ ve $U_{12}$'nin boyutu $b \times n$'dir.
3. 2\. maddenin oranının $n b/(n + b)$ olduğunu gösterin ve bunu $n = 1000$ ve $b = 64$ için hesaplayın.
:::

::: exercise exr:luc-small-pivot {level=2}
$0 < \varepsilon < 1$ olmak üzere $A_\varepsilon = \begin{pmatrix} \varepsilon & 1 \\ 1 & 0 \end{pmatrix}$ olsun.

1. Mertebesi 1 olan pivotlarla ve değişim yapmadan $A_\varepsilon$'nun LDLᵀ ayrışımını bulun. $\varepsilon \to 0$ iken büyümesi nedir?
2. $\varepsilon < \alpha$ olduğunda @def:luc-bunch-kaufman içindeki hangi durum $A_\varepsilon$ için geçerlidir?
3. $\begin{pmatrix} 0 & 1 & 2 \\ 1 & 0 & 3 \\ 2 & 3 & 0 \end{pmatrix}$ matrisine Bunch-Kaufman pivotlamayla bir adım uygulayın. Pivotu ve Schur tümleyenini bulun, onunla $\det A$ değerini kontrol edin.
:::

::: exercise exr:luc-schur-spd-converse {level=2}
$A = \begin{pmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{pmatrix}$ simetrik olsun, $A_{11}$ pozitif tanımlı olsun ve $S$, $A_{11}$'in Schur tümleyeni olsun.

1. Blok birim alt üçgen bir $M$ ile $A = M \operatorname{diag}(A_{11}, S) M^{\mathsf T}$ yazın.
2. $A$'nın ancak ve ancak $S$ pozitif tanımlıysa pozitif tanımlı olduğunu ispatlayın.
3. $S$ ve $A$ için “pozitif tanımlı” yerine “pozitif yarı tanımlı” alarak aynısını ispatlayın.
:::

::: exercise exr:luc-wilkinson-four {level=2}
$W_4$, @thm:luc-wilkinson-matrix içindeki 4. mertebeden Wilkinson matrisi olsun.

1. Kısmi pivotlamalı yok etmeyi elle çalıştırın ve büyüme çarpanının 8 olduğunu gösterin.
2. Kale pivotlamayı çalıştırın. Her taramada mutlak değeri en büyük olan ilk elemanı alın ve yalnızca kesinlikle daha büyük bir elemana geçin. İlk iki pivot hangi elemanlardır ve büyüme çarpanı nedir?
3. Eşitlikler için aynı kuralla tam pivotlamayı çalıştırın ve üç büyüme çarpanını karşılaştırın.
:::

::: exercise exr:luc-alpha {level=2}
1. $\alpha = (1 + \sqrt{17})/8$ değerinin $4\alpha^{2} - \alpha - 1 = 0$ denkleminin pozitif kökü olduğunu gösterin.
2. $0 < \alpha < 1$ için bu denklemin $(1 + 1/\alpha)^{2} = 1 + 2/(1 - \alpha)$ denklemine denk olduğunu gösterin.
3. $\alpha$ için bu seçimin, @thm:luc-bunch-kaufman-growth içindeki sınırı ispatın verebileceği en küçük sınır yaptığını açıklayın.
:::

::: exercise exr:luc-schur-inverse {level=2}
$A$ ve $A_{11}$ tersinir olsun ve $S$, $A$ içinde $A_{11}$'in Schur tümleyeni olsun.

1. $S$'nin tersinir olduğunu gösterin.
2. $A^{-1}$'in $(2, 2)$ bloğunun $S^{-1}$ olduğunu gösterin.
3. $A^{-1}$'in diğer üç bloğunu $A_{11}^{-1}$, $A_{12}$, $A_{21}$ ve $S^{-1}$ cinsinden yazın.
:::

::: exercise exr:luc-lean-lu {level=2 lean=true}
@exr:luc-two-by-two alıştırmasındaki çarpanları Lean'de $\mathbb{Q}$ üzerinde kontrol edin. İlk önerme pivotlamasız ayrışımdır, ikincisi kısmi pivotlamanın satır değişimiyle yapılan ayrışımdır.

```lean
import Mathlib

theorem lu_four_three :
    !![(4 : ℚ), 3; 6, 3] = !![(1 : ℚ), 0; 3 / 2, 1] * !![(4 : ℚ), 3; 0, -3 / 2] := by
  sorry

theorem lu_four_three_pivot :
    !![(0 : ℚ), 1; 1, 0] * !![(4 : ℚ), 3; 6, 3] = !![(1 : ℚ), 0; 2 / 3, 1] * !![(6 : ℚ), 3; 0, 1] := by
  sorry
```
:::

::: lean exr:luc-lean-lu
:::

::: exercise exr:luc-refinement-steps {level=2}
@thm:luc-mixed-refinement teoremini $c = \eta/(1 - \eta)$ ve $\beta = \varphi/(1 - \eta) + \psi$ ile kullanın.

1. $\lVert e_k \rVert \le c^{k} \lVert e_0 \rVert + \beta (1 - c^{k})/(1 - c)$ olduğunu gösterin.
2. $\eta = 0.05$, $\lVert e_0 \rVert = 10^{-3}$, $\varphi = 10^{-15}$ ve $\psi = 10^{-16}$ olsun ve hepsi $\lVert x \rVert$'e göre bağıl olsun. Sınırın limitini ve sınırın $10^{-14}$'ün altına indiği en küçük $k$ değerini bulun.
3. @fig:luc-refinement içinde $\kappa = 10^{6}$ için her adım hatayı yaklaşık $2 \cdot 10^{-4}$ ile çarpar, oysa $u_f \kappa_2(A) \approx 0.06$'dır. Sınırın neden kötümser olduğuna bir gerekçe verin.
:::

::: exercise exr:luc-hager-sign {level=3}
$B = D C D$ olsun. Burada $D = \operatorname{diag}(d_1, \dots, d_n)$ ve $d_i = \pm 1$'dir, $C$'nin elemanları pozitiftir. $d = (d_1, \dots, d_n)$ yazın. @alg:luc-hager algoritmasını kesin aritmetikte çalıştırın.

1. $x = e_j$ köşesinde yöntemin her $l$ için $\lvert z_l \rvert = \lVert B e_l \rVert_1$ hesapladığını gösterin. Yöntemin ancak ve ancak $j$. sütun en büyük 1-normuna sahipse $e_j$'de durduğunu, aksi hâlde böyle bir sütuna geçip orada durduğunu sonuçlandırın.
2. $x = (1/n, \dots, 1/n)$ için ilk $y = B x$ vektörünün işaretlerinin $\pm d$ olduğunu varsayın. Yöntemin en çok iki adımdan sonra $\lVert B \rVert_1$ değerini verdiğini gösterin. Bu varsayımın $D = I$ olduğunda sağlandığını gösterin.
3. $B = \begin{pmatrix} 3 & -1 \\ -1 & 3 \end{pmatrix}$ olsun. Yöntemin ilk adımda $\gamma = 2$ ile durduğunu, oysa $\lVert B \rVert_1 = 4$ olduğunu gösterin. Higham'ın ek vektörü $v = (1, -2)$ için $\lVert B v \rVert_1 / \lVert v \rVert_1$ değerini hesaplayın.
:::

::: exercise exr:luc-blocked-order {level=3}
@sec:luc-lu içindeki, her panelin içinde kısmi pivotlama yapan sağa bakan bloklu LU'yu ve kısmi pivotlamalı bloksuz dış çarpım biçimini ele alın. Birleşik çarpma-toplama olmayan kayan nokta aritmetiği varsayın.

1. $k$'dan $e - 1$'e kadar olan sütunların paneli ayrıştırıldığında, sütunlarının bloksuz biçimdeki $k - 1$. adımdan sonraki sayıların aynısını tuttuğunu gösterin. İki biçimin aynı pivotları seçtiğini sonuçlandırın.
2. Her $(i, j)$ elemanının her iki biçimde de $t = 1, 2, \dots$ sırasıyla aynı $- l_{it} u_{tj}$ çıkarmalarını aldığını ve her çıkarmanın aynı sayılara uygulandığını gösterin.
3. İki biçimin bit bit aynı çarpanları verdiğini sonuçlandırın. Derleyici bir biçimde bir çarpmayı ve bir çıkarmayı birleştirir, öbüründe birleştirmezse ne değişebilir?
:::

::: exercise exr:luc-rook-search {level=3}
1. $B$, $b_{ii} = 2i - 1$ ve $b_{i, i + 1} = 2i$ olan 4. mertebeden üst iki köşegenli matris olsun. @def:luc-rook içindeki kale aramasını ilk adımda çalıştırın ve 1. sütunun ilk taramasını bir tarama sayın. 8 tarama gerektiğini gösterin.
2. Etkin bloğunun mertebesi $m$ olan bir adımdaki aramanın en çok $2m$ tarama gerektirdiğini ispatlayın.
3. Kale pivotlamanın $n$ mertebeli bir matris için en çok yaklaşık $\frac{2}{3} n^{3}$ karşılaştırma gerektirdiğini sonuçlandırın. İlk adımda $2n$ taramaya ulaşan, 1. maddedeki matrisin $n$ mertebeli durumunu verin.
:::

::: exercise exr:luc-complete-conjecture {level=4 source=higham2002}
Gerçek matrislerde tam pivotlama için $\rho_n \le n$ olduğu sanılmıştı ve bu sanı yirmi yıldan fazla ayakta kaldı.

1. $n$ mertebeli bir Hadamard matrisi $H$'nin elemanları $\pm 1$'dir ve $H^{\mathsf T} H = n I$'dir. $H$ üzerinde yok etmenin son pivotunun, yok etmenin sonuna kadar çalışmasını sağlayan her satır ve sütun değişimi seçimi için, örneğin tam pivotlama için, $\pm n$ olduğunu gösterin. Böylece $H$ için $\rho_n \ge n$ olur. $n = 2$ ve $n = 4$ durumlarını kontrol edin.
2. [@higham2002] kaynağında Kısım 9.4'ü ve orada anılan [@gould1991] makalesini okuyun. $\rho_{13} > 13$ olan 13. mertebeden bir matrisin nasıl bulunduğunu ve kayan nokta aritmetiğinde bulunan bir sonucun neden ek bir kontrole ihtiyaç duyduğunu açıklayın.
3. Bilinen karşı örneklerin büyüklüğünü, $n = 13$ için @eq:luc-complete-bound içindeki Wilkinson sınırı $f(n)$ ile karşılaştırın.
:::

::: exercise exr:luc-benoit {level=4 source=benoit1924}
1924 tarihli not [@benoit1924], bir arazi ölçümünün dengelenmesinde olduğu gibi, denklem sayısı bilinmeyen sayısından az olan bir doğrusal denklem sistemini çözer.

1. $A$, $m \times n$ boyutunda olsun, $m < n$ olsun ve rankı $m$ olsun. $A x = b$ denkleminin en küçük 2-normlu çözümünün $x = A^{\mathsf T} y$ olduğunu gösterin. Burada $A A^{\mathsf T} y = b$'dir.
2. $A A^{\mathsf T}$'nin simetrik pozitif tanımlı olduğunu gösterin ve $A A^{\mathsf T} y = b$ denklemini çözen Cholesky yönteminin adımlarını yazın.
3. Çarpmaları baş mertebeye kadar sayın: simetrisinden yararlanarak $A A^{\mathsf T}$'yi oluşturma, ona uygulanan Cholesky yöntemi ve simetriyi yok sayan yok etme. $m$, $n$'den çok küçükken hangi maliyet baskındır, $m = n$ iken hangisi?
:::

::: exercise exr:luc-growth-compute {level=3 compute=true}
Standart normal elemanlı rastgele matrislerde kısmi, kale ve tam pivotlamalı LU çalıştıran bir program yazın.

1. $n = 10, 20, 50, 100, 200, 500$ ve $1000$ için her strateji için ortalama büyüme çarpanını en az 10 matris üzerinden hesaplayın, en büyük $n$ için daha az matris kullanın.
2. Her strateji için $\log n$'ye karşı $\log \rho_n$ grafiğine bir doğru uydurun ve eğimleri @fig:luc-growth-random ile ve Trefethen ile Schreiber'in $n^{2/3}$ ve $n^{1/2}$ hızlarıyla karşılaştırın.
3. Kale pivotlamanın adım başına ortalama tarama sayısını kaydedin ve maliyetini kısmi pivotlamanın maliyetiyle karşılaştırın.
:::

## Konuşalım

- Kısmi pivotlamanın en kötü durumdaki büyümesi $2^{n - 1}$'dir, yine de LAPACK onu varsayılan olarak kullanır. En kötü durumu üstel, tipik durumu küçük olan bir yöntem kabul edilebilir mi? @fig:luc-growth-wilkinson ve @fig:luc-growth-random ile tartışın.
- Bir koşul kestiricisi, @exr:luc-hager-sign alıştırmasının gösterdiği gibi, büyük bir çarpanla yanılabilir. Bir kütüphane, garanti edemediği bir kestirimi bildirmeli midir?
