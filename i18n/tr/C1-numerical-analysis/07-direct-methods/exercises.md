---
title: Alıştırmalar
source: content/C1-numerical-analysis/07-direct-methods/exercises.md
source_hash: "5cd1c136"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dls-lu-3x3 {level=1}
$A = \begin{pmatrix} 2 & 1 & 1 \\ 4 & 3 & 3 \\ 8 & 7 & 9 \end{pmatrix}$ olsun.

1. Kısmi pivotlama ile $PA = LU$ ayrışımını hesaplayın. $P$, $L$ ve $U$'yu yazın.
2. $L$'nin her elemanının mutlak değerinin en çok 1 olduğunu kontrol edin.
3. Ayrışım çarpanlarını kullanarak $Ax = (4, 10, 24)^{\mathsf T}$ denklemini çözün.
:::

::: exercise exr:dls-forward-cost {level=1}
1. $n$ mertebeli bir alt üçgen $L$ için ileri yerine koymanın flop sayısını bulun. Sayının $n^{2}$ olduğunu gösterin.
2. $L$'nin köşegeninde, yok etme çarpanında olduğu gibi, birler varsa sayı nasıl değişir?
:::

::: exercise exr:dls-thomas-4 {level=1}
Matrisi, satırları $(-1, 2, -1)$ olan 4 mertebeli üç köşegenli matris ve sağ tarafı $d = (1, 0, 0, 1)^{\mathsf T}$ olan sistemi Thomas algoritmasıyla çözün. Bütün $m_i$, $u_i$ ve $y_i$ değerlerini yazın ve çözümünüzü kontrol edin.
:::

::: exercise exr:dls-growth-given {level=1}
1. $\begin{pmatrix} 0.1 & 1 \\ 1 & 1 \end{pmatrix}$ matrisi için pivotsuz yok etmenin ve kısmi pivotlamanın büyüme çarpanını hesaplayın.
2. $\begin{pmatrix} 1 & 2 \\ 1 & -2 \end{pmatrix}$ matrisi için kısmi pivotlamanın büyüme çarpanını hesaplayın.
:::

::: exercise exr:dls-no-pivot-fails {level=2}
1. Tersinir $\begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ matrisinin, $L$ birim alt üçgen ve $U$ üst üçgen olacak şekilde, $A = LU$ ayrışımı olmadığını gösterin.
2. $A_\epsilon = \begin{pmatrix} \epsilon & 1 \\ 1 & 1 \end{pmatrix}$ ve $b = (1, 2)^{\mathsf T}$ için pivotsuz yok etmeyi kayan noktalı aritmetikte izleyin. $\epsilon \le u/4$ ve $\epsilon$ bir 2 kuvveti olduğunda hesaplanan $x_1$'in 0 olduğunu gösterin. Program $\epsilon = u/2$ için ne hesaplar?
3. $\kappa_\infty(A_\epsilon)$ değerini hesaplayın ve başarısızlığın neden probleme değil algoritmaya ait olduğunu açıklayın.
:::

::: exercise exr:dls-wilkinson-growth {level=2}
1. $W_4$'ü yazın ve kısmi pivotlamalı yok etmeyi elle yapın. Hiçbir satırın yer değiştirmediğini ve $U$'nun son sütununun $(1, 2, 4, 8)^{\mathsf T}$ olduğunu kontrol edin.
2. $W_n$ için $L$'nin köşegen altındaki her yerde $-1$ içerdiğini gösterin.
:::

::: exercise exr:dls-dominance-columns {level=2}
$A$ sütunlara göre kesin olarak köşegen baskın olsun.

1. Kısmi pivotlamanın ilk adımda hiçbir yer değiştirme yapmadığını gösterin.
2. Kalan bloğun yine sütunlara göre kesin olarak köşegen baskın olduğunu gösterin. $A^{\mathsf T}$ için @thm:dls-diagonal-dominance teoremini ve $A^{\mathsf T}$'nin kalan bloğunun $A$'nın kalan bloğunun devriği olduğunu kullanın.
3. Kısmi pivotlamanın hiç yer değiştirme yapmadığı sonucuna varın.
:::

::: exercise exr:dls-band-pivot {level=2}
1. @prop:dls-band-lu önermesindeki madde 2'yi tümevarımla ispatlayın: kısmi pivotlama altında, kalan her bloğun $i$ satırının sıfırdan farklı elemanları yalnızca $i + p + q$ sütununa kadarki sütunlardadır.
2. $A = \begin{pmatrix} 1 & 1 & 0 \\ 2 & 1 & 1 \\ 0 & 1 & 1 \end{pmatrix}$ matrisini kısmi pivotlama ile ayrıştırın ve $U$'nun üst bant genişliğinin $2 = p + q$ olduğunu kontrol edin.
:::

::: exercise exr:dls-triangular-2 {level=2}
$L = \begin{pmatrix} l_{11} & 0 \\ l_{21} & l_{22} \end{pmatrix}$ için, ileri yerine koymada hesaplanan $\hat{y}_1$ ve $\hat{y}_2$ değerlerini standart modelin $\delta_i$ yuvarlama hatalarıyla yazın. $(L + \Delta L) \hat{y} = b$ olacak şekilde $\Delta L$'yi açıkça bulun ve $\lvert \Delta L \rvert \le \gamma_2 \lvert L \rvert$ olduğunu kontrol edin.
:::

::: exercise exr:dls-inverse-cost {level=2}
$A^{-1}$'i hesaplamak için $PA = LU$ ayrışımını yapın ve $j = 1, \dots, n$ için $LUx_j = Pe_j$ denklemlerini çözün.

1. $Pe_j$ ile ileri yerine koymanın yalnızca birin konumunun altındaki satırlara ihtiyaç duyduğunu ve $n$ ileri yerine koymanın hepsinin birlikte yaklaşık $\frac{1}{3} n^{3}$ flop tuttuğunu gösterin.
2. Toplam maliyetin yaklaşık $2n^{3}$ flop, yani ayrışımın maliyetinin üç katı olduğunu gösterin.
3. $k$ sağ taraf için $Ax = b$ çözümünün maliyetini, ayrışım çarpanlarıyla ve $A^{-1}$ ile karşılaştırın.
:::

::: exercise exr:dls-cholesky-solve {level=3}
$\hat{L}$, pozitif tanımlı bir $A$ matrisinin hesaplanan Cholesky çarpanı olsun. $\hat{x}$ da $\hat{L}$ ile ileri yerine koyma ve $\hat{L}^{\mathsf T}$ ile geriye doğru yerine koyma yoluyla hesaplansın.

1. $\gamma_a + \gamma_b + \gamma_a \gamma_b \le \gamma_{a + b}$ ve $\gamma_a + \gamma_b \le \gamma_{a + b}$ olduğunu gösterin.
2. $\lvert \Delta A \rvert \le \gamma_{3n + 1} \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T}$ olmak üzere $(A + \Delta A) \hat{x} = b$ olduğunu gösterin.
3. @thm:dls-cholesky-stable teoremindeki gibi, $\lvert \Delta a_{ij} \rvert$ için $\sqrt{a_{ii} a_{jj}}$ cinsinden bir sınır çıkarın.
:::

::: exercise exr:dls-cholesky-positive {level=3}
$A$ simetrik pozitif tanımlı olsun.

1. $a_{11} > 0$ olduğunu ve $a'_{ij} = a_{ij} - a_{i1} a_{1j} / a_{11}$ ile verilen kalan bloğun yine simetrik pozitif tanımlı olduğunu gösterin.
2. $a'_{ii} \le a_{ii}$ olduğunu ve her pozitif tanımlı matris için $\lvert a_{ij} \rvert \le \sqrt{a_{ii} a_{jj}}$ olduğunu gösterin.
3. Pivotsuz yok etmenin, kesin aritmetikte pozitif pivotlarla sonuna kadar çalıştığı ve $\rho_n \le 1$ olduğu sonucuna varın.
:::

::: exercise exr:dls-arrow-fill {level=3}
$A$, köşegeninde, ilk satırında ve ilk sütununda sıfırdan farklı elemanlar olan $n$ mertebeli ok matrisi olsun ve hiçbir sadeleşmenin olmadığını varsayın.

1. Pivotsuz yok etmenin $A$'nın her sıfırını doldurduğunu, yani dolgunun $(n - 1)(n - 2)$ eleman içerdiğini gösterin.
2. Bilinmeyenlerin ve denklemlerin sırası ters çevrildikten sonra dolgu olmadığını gösterin.
3. İki ayrışımın maliyetlerini karşılaştırın.
4. Her iki sonucu da, bir yıldız olan $A$'nın çizgesi üzerinde açıklamak için @prop:dls-graph-elimination önermesini kullanın.
:::

::: exercise exr:dls-lauchli {level=3}
$A$, $\epsilon > 0$ için @sec:dls-least-squares içindeki Läuchli matrisi olsun.

1. $A^{\mathsf T} A$'nın özdeğerlerini bulun ve $\kappa_2(A) = \sqrt{2 + \epsilon^{2}}/\epsilon$ olduğunu gösterin.
2. $b = (2, \epsilon, \epsilon)^{\mathsf T}$ ile $Ax = b$ denkleminin sıfır artıklı kesin çözümünün $x = (1, 1)^{\mathsf T}$ olduğunu gösterin.
3. Hesaplanan $A^{\mathsf T} A$'nın $\epsilon \le 2^{-27}$ için tekil olduğunu ve $\epsilon = 10^{-6}$ için normal denklemlerin yalnızca yaklaşık 4 doğru basamak vermesinin beklenebileceğini gösterin.
:::

::: exercise exr:dls-complete-growth {level=4 source=wilkinson1961}
Wilkinson'ın tam pivotlama için büyüme sınırını çıkarışını okuyun. Bu çıkarış pivotları $p_k$, kalan blokların determinantları cinsinden yazar ve her bloğa Hadamard eşitsizliğini uygular. Argümanı yeniden yazın, @sec:dls-pivoting içindeki sınırı türetin ve $n = 10$, $100$ ve $1000$ için hesaplayın. Bu sınırın her $c > 0$ için neden $2^{cn}$'den daha yavaş büyüdüğünü açıklayın.
:::

::: exercise exr:dls-mixed-refinement {level=4 source=higham2002}
Higham'ın kitabında Bölüm 12'deki karma duyarlıkta yinelemeli iyileştirme analizini okuyun. $A$'yı tek duyarlıkta (`float32`) ayrıştıran, artıkları çift duyarlıkta hesaplayan ve düzeltmeleri tek duyarlıklı çarpanlarla çözen bir Go programı yazın. Programı $\kappa_2(A) = 10^{2}, 10^{4}, 10^{6}$ ve $10^{8}$ olan 100 mertebeli matrislerde test edin ve gözlenen limiti ve yakınsama hızını @thm:dls-refinement teoremiyle karşılaştırın.
:::

::: exercise exr:dls-compute-growth {level=2 compute=true}
Bağımsız standart normal elemanlı rastgele matrisler için kısmi pivotlamanın büyüme çarpanını ölçmek üzere `linsys` paketinin `Growth` fonksiyonunu kullanın.

1. $n = 10, 50, 100, 200$ ve $500$ mertebelerinin her birinden 20 matris alın ve her $n$ için büyüme çarpanının ortalamasını ve en büyüğünü yazdırın.
2. Logaritmalar üzerinde en küçük kareler ile ortalamalara $\rho_n \approx c n^{\alpha}$ eğrisini uydurun ve $\alpha$'yı @fig:dls-growth ile karşılaştırın.
3. $n = 500$ için gözlenen en büyük büyüme çarpanını $2^{499}$ sınırıyla karşılaştırın.
:::

## Konuşalım

- Bir arkadaşınız şöyle der: “Programım her çözümden sonra $\lVert b - A\hat{x} \rVert$ değerini kontrol ediyor ve bu hep çok küçük, yani çözümler doğru.” Ona ne cevap verirsiniz ve programa ne eklersiniz?
- Kısmi pivotlamanın büyüme sınırı $2^{n - 1}$'dir ve bu $n = 100$ için işe yaramaz, ama her kütüphane onu kullanır. Bu iyi mühendislik mi, şans mı? Sizi her iki yönde ikna edecek şey ne olurdu?
- Bir en küçük kareler probleminde normal denklemleri Householder QR'ye ne zaman tercih edersiniz ve önce neyi kontrol edersiniz?
- Küçük proje: $m \times m$ ızgarada beş noktalı Laplasyen için bir seyrek Cholesky programı yazın. Yalnızca alt üçgeni saklasın, $L$'nin desenini çizge üzerinde yok etme ile bulsun, sonra $L$'yi sayısal olarak hesaplasın. $m = 20, 40$ ve $80$ için doğal sıra, en küçük derece sıralaması ve ızgaranın bir orta satırını en sona numaralayan bir sıra için dolguyu ve süreyi karşılaştırın.
