---
title: Alıştırmalar
source: content/A1-linear-algebra/13-svd/exercises.md
source_hash: "84146330"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:svd-two-by-two {level=1}
$A = \begin{bmatrix} 2 & 2 \\ -1 & 1 \end{bmatrix}$ matrisinin tekil değer ayrışımını bulun. Birim çemberi, $\mathbf{v}_1$ ve $\mathbf{v}_2$ vektörlerini, ayrıca $\sigma_1\mathbf{u}_1$ ve $\sigma_2\mathbf{u}_2$ vektörleriyle elipsi çizin.
:::

::: exercise exr:svd-rank-one {level=1}
$A = \mathbf{a}\mathbf{b}^{\mathsf T}$ olsun; burada $\mathbf{a} = (1, 2, 2)$ ve $\mathbf{b} = (1, 2)$.

1. $A$'yı yazın ve rankını bulun.
2. $A$'nın indirgenmiş tekil değer ayrışımını bulun. $\sigma_1$, $\mathbf{a}$ ve $\mathbf{b}$ cinsinden nedir?
3. Bunu tam bir tekil değer ayrışımına tamamlayın: $\mathbf{v}_2$ vektörünü ve iki vektör, $\mathbf{u}_2$ ile $\mathbf{u}_3$ vektörlerini bulun.
:::

::: exercise exr:svd-diagonal {level=1}
Her matris için bir tekil değer ayrışımı bulun. Sıraya ve işaretlere dikkat edin.

1. $\begin{bmatrix} 3 & 0 \\ 0 & -5 \end{bmatrix}$
2. $\begin{bmatrix} 0 & -2 \\ 1 & 0 \end{bmatrix}$
:::

::: exercise exr:svd-read {level=1}
$4 \times 3$ boyutunda bir matrisin $A = U\Sigma V^{\mathsf T}$ biçiminde bir tekil değer ayrışımı var. Tekil değerler $6$, $2$, $0$; $U$'nun sütunları $\mathbf{u}_1, \dots, \mathbf{u}_4$, $V$'nin sütunları $\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3$'tür. Cevaplarınızı bu vektörler cinsinden verin.

1. $A$'nın rankı nedir? Dört alt uzayının her biri için bir taban verin.
2. $\lVert A \rVert$ ve $\lVert A \rVert_F$ değerlerini bulun.
3. $A\mathbf{x} = \mathbf{0}$ ve $A\mathbf{x} = \mathbf{u}_1$ denklemlerinin bütün çözümlerini bulun. $A\mathbf{x} = \mathbf{u}_3$ denkleminin çözümü var mı?
:::

::: exercise exr:svd-norm-condition {level=2}
$A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ olsun; bu, Bölüm 3'teki kaymadır.

1. $A$'nın tekil değerlerini bulun. Bunların $\varphi$ ve $1/\varphi$ olduğunu gösterin; burada $\varphi = (1 + \sqrt5)/2$.
2. $\lVert A \rVert$, $\lVert A \rVert_F$ ve $\kappa(A)$ değerlerini bulun ve @thm:norm-sigma teoremini Frobenius normu için kontrol edin.
3. $A$'nın özdeğerlerinin ikisi de 1'dir. Bunlar $A$'nın uzatması hakkında neden hiçbir şey söylemez?
:::

::: exercise exr:svd-pinv-small {level=2}
Her matrisin sözde tersini tekil değer ayrışımından bulun ve $AA^{+}A = A$ eşitliğini kontrol edin.

1. $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$
2. $\begin{bmatrix} 1 \\ 1 \end{bmatrix}$ sütunu
3. $\begin{bmatrix} 1 & 2 & 2 \end{bmatrix}$ satırı
4. $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$
:::

::: exercise exr:svd-symmetric {level=2}
$A$, spektral ayrışımı $A = Q\Lambda Q^{\mathsf T}$ olan simetrik bir matris olsun.

1. $A$'nın tekil değerlerinin, azalan sırada, $|\lambda_i|$ sayıları olduğunu gösterin.
2. $Q$ ve $\Lambda$'dan $A$'nın bir tekil değer ayrışımını bulun. $U = V = Q$ almak ne zaman mümkündür?
3. Bunu $A = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$ için yapın.
:::

::: exercise exr:svd-orthogonal {level=2}
1. Bir ortogonal matris $Q$'nun tekil değerlerini ve $Q$'nun bir tekil değer ayrışımını bulun.
2. Tekil değerlerinin hepsi 1 olan bir kare matrisin ortogonal olduğunu gösterin.
3. Bir $c$ sayısı için $cQ$'nun tekil değerleri nelerdir?
:::

::: exercise exr:svd-tall-full {level=2}
$A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix}$ matrisinin, $U$'su 3. mertebeden olan tam tekil değer ayrışımını bulun. $U$'nun hangi sütunu sol sıfır uzayını gerer? Cevabınızı $A^{\mathsf T}\mathbf{y} = \mathbf{0}$ ile kontrol edin.
:::

::: exercise exr:svd-ellipse {level=2}
$A$, tersinir bir $2 \times 2$ matris olsun.

1. $\mathbf{y} = A\mathbf{x}$ için $\lVert \mathbf{x} \rVert = 1$ olmasının, ancak ve ancak $\mathbf{y}^{\mathsf T}(AA^{\mathsf T})^{-1}\mathbf{y} = 1$ olmasına denk olduğunu gösterin.
2. Bu denklemi $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ için yazın ve $\sigma_1\mathbf{u}_1$'in bu denklemi sağladığını kontrol edin.
3. @cor:principal-axes sonucunu kullanarak elipsin yarı eksenlerini denklemden okuyun. @prop:ellipse ile karşılaştırın.
:::

::: exercise exr:svd-condition-sensitivity {level=2 compute=true}
$A = \begin{bmatrix} 1 & 1 \\ 1 & 1.001 \end{bmatrix}$ olsun.

1. $A\mathbf{x} = (2, 2.001)$ ve $A\mathbf{x} = (2, 2.002)$ denklemlerini çözün. $\mathbf{b}$'nin bağıl değişimini $\mathbf{x}$'in bağıl değişimiyle karşılaştırın.
2. Tekil değerleri ve $\kappa(A)$'yı elle ya da Go paketiyle hesaplayın. @eq:condition-bound sınırı burada keskine yakın mı?
3. Sonucu elips resmiyle açıklayın.
:::

::: exercise exr:svd-jacobi-step {level=2}
@alg:svd-jacobi algoritmasının bir dönmesini $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ matrisinin sütunlarına uygulayın. $\alpha$, $\beta$, $\gamma$, $\zeta$, $t$, $c$, $s$ değerlerini ve yeni sütunları bulun. Tek bir dönmenin bütün tekil değer ayrışımını verdiğini gösterin ve @ex:svd-square ile karşılaştırın.
:::

::: exercise exr:svd-best-rank-one {level=2}
$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ için:

1. $A_1$'i ve $\lVert A - A_1 \rVert$ ile $\lVert A - A_1 \rVert_F$ hatalarını bulun.
2. $B = \begin{bmatrix} 0 & 0 \\ 4 & 5 \end{bmatrix}$ matrisinin rankı da birdir. $\lVert A - B \rVert$ değerini bulun ve bunun $\lVert A - A_1 \rVert$ değerinden büyük olduğunu kontrol edin.
:::

::: exercise exr:svd-transpose {level=3 lean=true}
$A$ ile $A^{\mathsf T}$ matrislerinin pozitif tekil değerlerinin aynı olduğunu, sol ve sağ tekil vektörlerin ise rollerinin yer değiştirdiğini gösterin. Buradan $\lVert A^{\mathsf T} \rVert = \lVert A \rVert$ olduğu ve tersinir kare $A$ için $\kappa(A^{\mathsf T}) = \kappa(A)$ olduğu sonucunu çıkarın.
:::

::: exercise exr:svd-norm-sigma {level=3 lean=true}
@thm:norm-sigma teoreminin Frobenius kısmını ispatlayın: $\lVert A \rVert_F^2 = \sigma_1^2 + \dots + \sigma_p^2$.
:::

::: exercise exr:svd-polar {level=3}
1. Her kare matrisin, bir ortogonal matris $Q$ ile simetrik pozitif yarı tanımlı bir matris $S$'nin çarpımı olan $A = QS$ biçiminde yazılabildiğini gösterin. Bu, kutupsal ayrışımdır. $Q = UV^{\mathsf T}$ ve $S = V\Sigma V^{\mathsf T}$ alın.
2. $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ için $Q$ ve $S$'yi bulun.
3. $S^2 = A^{\mathsf T}A$ olduğunu gösterin. @exr:sym-square-root alıştırmasını kullanarak $S$'nin tek olduğunu ve $A$ tersinir olduğunda $Q$'nun da tek olduğunu gösterin.
:::

::: exercise exr:svd-penrose {level=3}
$X = A^{+}$ matrisinin @rem:penrose açıklamasındaki dört denklemi sağladığını kontrol edin. Sonra bu dört özelliği olan $X$ matrisinin tek olduğunu gösterin: $X$ ve $Y$ matrislerinin ikisi de bu özellikleri taşıyorsa $X = XAX = \dots = Y$ olduğunu gösterin.
:::

::: exercise exr:svd-eigen-bound {level=3}
$A$, gerçek bir $\lambda$ özdeğeri olan bir kare matris olsun.

1. $\sigma_n \le |\lambda| \le \sigma_1$ olduğunu gösterin.
2. Bütün özdeğerler gerçek olduğunda $|\det A| = \sigma_1\cdots\sigma_n$ değerinin $|\lambda_i|$ çarpımına eşit olduğunu gösterin.
3. $A = \begin{bmatrix} 1 & 10 \\ 0 & 1 \end{bmatrix}$ için özdeğerleri tekil değerlerle karşılaştırın. Bu, $A^k$ ile $\sigma_1^k$ karşılaştırması hakkında ne söylüyor?
:::

::: exercise exr:svd-randomized {level=4 compute=true source=halko2011}
Go paketinin `Randomized(a, k, p, q, rng)` fonksiyonu en büyük $k$ tekil değeri kestirir. $A$'yı rastgele sayılardan oluşan $n \times (k + p)$ boyutunda bir $\Omega$ matrisiyle çarpar, $Y = A\Omega$ matrisinin sütunlarını ortonormal yapar ve küçük $Q^{\mathsf T}A$ matrisinin tekil değerlerini döndürür.

1. Bunu deneme resmi üzerinde $k = 20$, $p = 10$ ve $q = 0, 1, 2$ kuvvet adımıyla çalıştırın ve `SVD` ile karşılaştırın. `TestRandomized` testi en kötü bağıl hatayı yazdırır.
2. Bir kuvvet adımı $A$'yı $(AA^{\mathsf T})^qA$ ile değiştirir. Bu matrisin tekil değerleri nelerdir? Bunları kullanarak hatanın $q$ ile neden azaldığını açıklayın.
3. $m \times n$ boyutunda bir matris için bir çalıştırmadaki çarpmaları sayın ve @alg:svd-jacobi algoritmasının bir taramasındaki çarpma sayısıyla karşılaştırın.
:::

::: exercise exr:svd-interlacing {level=4 source=hornjohnson2013}
$A$, $m \ge n$ olan $m \times n$ boyutunda bir matris olsun ve $B$, $A$'dan son sütun silinerek elde edilen matris olsun. Tekil değerlerin iç içe geçtiğini gösterin:
$$ \sigma_1(A) \ge \sigma_1(B) \ge \sigma_2(A) \ge \sigma_2(B) \ge \dots \ge \sigma_{n-1}(B) \ge \sigma_n(A) . $$
Bunu $A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 1 \end{bmatrix}$ için kontrol edin.
:::

## Konuşalım

- @fig:svd-opening içindeki üç adımı, seçtiğiniz bir matris için bir çizimle bir arkadaşınıza açıklayın. Sonra arkadaşınızın bir matris seçmesine izin verin ve üç adımdan hangisinin en çok değişiklik yaptığını tahmin edin.
- Bir matrisin tekil değerlerinin neden çoğu zaman özdeğerlerinden daha yararlı olduğunu tartışın. İkisinin birbirinden çok uzak olduğu bir matris ve ikisinin çakıştığı bir matris sınıfı bulun.
- Rankı 128 olan bir resim rank 20'de tutulduğunda nelerin kaybolduğunu bir arkadaşınızla konuşun. Bir resmin hangi kısımları düşük rankta korunur, hangileri korunmaz? Kötü sıkışan bir resim tasarlamayı deneyin.
- Küçük bir proje: PGM biçimindeki gri bir resmi okuyan, $k$ tekil değeri tutan ve sonucu yazan bir Go programı yazın. Bunu PGM'ye çevrilmiş bir fotoğraf üzerinde deneyin ve hataları @fig:eckart-young-error içindeki resimle karşılaştırın.
