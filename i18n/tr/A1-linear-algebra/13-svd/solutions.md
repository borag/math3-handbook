---
title: Çözümler
source: content/A1-linear-algebra/13-svd/solutions.md
source_hash: "588bad4f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:svd-circle
1. $A^{\mathsf T}A = \begin{bmatrix} 9 & 0 \\ 0 & 4 \end{bmatrix}$, bu yüzden tekil değerler 3 ve 2'dir. $\lVert A\mathbf{x} \rVert$ uzunluğu $\mathbf{x} = \pm\mathbf{e}_1$ noktasında en büyüktür. Orada $A\mathbf{x} = \pm(0, 3)$ olur.
2. Burada $p = \min(1, 2) = 1$. $AA^{\mathsf T} = 25$, bu yüzden $\sigma_1 = 5$'tir; bu, satırın uzunluğudur.
3. Elipsin yarı eksenleri 4 ve 1'dir, bu yüzden alanı $4\pi$'dir.
:::

::: answer chk:svd-decomposition
1. $A^{\mathsf T}A = \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix}$ matrisinin özdeğerleri 4 ve 0'dır, bu yüzden $\sigma_1 = 2$ ve $\sigma_2 = 0$. $\mathbf{v}_1 = (1, 1)/\sqrt2$ için $\mathbf{u}_1 = A\mathbf{v}_1/2 = (1, 1)/\sqrt2$. $\mathbf{v}_2 = \mathbf{u}_2 = (-1, 1)/\sqrt2$ ile tamamlayın. Tam biçim $U = V = \frac{1}{\sqrt2}\begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$ ve $\Sigma = \begin{bmatrix} 2 & 0 \\ 0 & 0 \end{bmatrix}$ olur. İndirgenmiş biçim $A = 2\mathbf{u}_1\mathbf{v}_1^{\mathsf T}$'dir.
2. $A\mathbf{v}_2 = (-3, 1)/\sqrt2 = \sqrt5\,(-3, 1)/\sqrt{10}$, çünkü $\sqrt5/\sqrt{10} = 1/\sqrt2$. Ayrıca $A^{\mathsf T}\mathbf{u}_2 = (-9 + 4, 5)/\sqrt{10} = 5(-1, 1)/\sqrt{10} = \sqrt5\,(-1, 1)/\sqrt2$.
3. Özdeğerler $1$ ve $10^{-20}$'dir. Hesaplanan $A^{\mathsf T}A$ matrisinin elemanlarında yaklaşık $10^{-16}$ büyüklüğünde yuvarlama hataları vardır. Bu, küçük özdeğerin on bin katıdır, bu yüzden onun hiçbir basamağı kalmaz.
:::

::: answer chk:svd-reading
1. Rank 2'dir. Satır uzayının boyutu 2, sıfır uzayının boyutu 1'dir ve ikisi de $\mathbb{R}^3$ içindedir. Sütun uzayının boyutu 2, sol sıfır uzayının boyutu 3'tür ve ikisi de $\mathbb{R}^5$ içindedir.
2. Sol sıfır uzayını $\mathbf{u}_3$ gerer. Sıfır uzayı $\{\mathbf{0}\}$ olduğundan $V$'nin hiçbir sütunu gerekmez: ikisi de pozitif tekil değerlere aittir.
3. $|\det A| = 5 \cdot 2 \cdot 0.1 = 1$. $A^{-1}$'in en büyük tekil değeri $1/0.1 = 10$'dur.
:::

::: answer chk:svd-norms
1. Tekil değerler 4, 2, 1'dir. Böylece $\lVert A \rVert = 4$, $\lVert A \rVert_F = \sqrt{21}$ ve $\kappa(A) = 4$.
2. Bütün tekil değerler 1'dir, bu yüzden $\lVert Q \rVert = 1$ ve $\kappa(Q) = 1$.
3. Yaklaşık $10 - 6 = 4$ basamak.
:::

::: answer chk:svd-pinv
1. $n \times m$ boyutlu sıfır matrisi.
2. $A^{+} = \operatorname{diag}(\tfrac12, 0, -\tfrac15)$.
3. $B^{+}\mathbf{b} = \tfrac13(2 - 1 + 2, 2 + 2 - 1) = (1, 1)$ ve $B(1, 1) = (2, 1, 1) = \mathbf{b}$. Burada $\mathbf{b}$ sütun uzayındadır, çünkü $b_1 = b_2 + b_3$.
:::

::: answer chk:svd-low-rank
1. Spektral normda $\sigma_3 = 1$, Frobenius normunda $\sqrt{1 + 0.25} \approx 1.118$.
2. İki tekil değer de 5'tir, bu yüzden @thm:eckart-young sınırı $\sigma_2 = 5$ verir. En iyi matris tek değildir: her birim vektör $\mathbf{w}$ için $B = 5\mathbf{w}\mathbf{w}^{\mathsf T}$ matrisinin hatası $\lVert 5(I - \mathbf{w}\mathbf{w}^{\mathsf T}) \rVert = 5$'tir.
3. $k(m + n + 1)$ sayı: uzunluğu $m$ olan $k$ vektör, uzunluğu $n$ olan $k$ vektör ve $k$ tekil değer.
:::

::: answer chk:svd-picture
1. $10 \cdot 257 = 2570$ sayı, $128^2 = 16384$'ün yaklaşık $\%15.7$'si.
2. Resim tamamen siyah değilse rank 1'dir. O zaman $A_1 = A$ olur ve hata 0'dır.
3. Bütün elemanlar pozitif ve birbirine yakın büyüklüktedir, bu yüzden $A$, rankı bir olan ve bütün elemanları ortalama gri değere eşit olan matrise yakındır. $\mathbf{x} = \mathbf{y} = (1, \dots, 1)/\sqrt{128}$ için $\sigma_1 \ge \mathbf{y}^{\mathsf T}A\mathbf{x}$ olur ve bu, ortalamanın 128 katıdır. $\lVert A \rVert_F$ ise elemanların karesel ortalamasının 128 katıdır. Elemanlar az değiştiğinde ikisi birbirine yakındır.
:::

## Alıştırmalar

::: solution exr:svd-two-by-two
$A^{\mathsf T}A = \begin{bmatrix} 5 & 3 \\ 3 & 5 \end{bmatrix}$ matrisinin özdeğerleri 8 ve 2'dir; özvektörleri $\mathbf{v}_1 = (1, 1)/\sqrt2$ ve $\mathbf{v}_2 = (-1, 1)/\sqrt2$'dir. Böylece $\sigma_1 = 2\sqrt2$ ve $\sigma_2 = \sqrt2$. Sonra $A\mathbf{v}_1 = (4, 0)/\sqrt2 = 2\sqrt2\,\mathbf{e}_1$ ve $A\mathbf{v}_2 = (0, 2)/\sqrt2 = \sqrt2\,\mathbf{e}_2$, bu yüzden $\mathbf{u}_1 = \mathbf{e}_1$ ve $\mathbf{u}_2 = \mathbf{e}_2$:
$$ A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}\begin{bmatrix} 2\sqrt2 & 0 \\ 0 & \sqrt2 \end{bmatrix}\frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ -1 & 1 \end{bmatrix} . $$
Elipsin yarı uzunluğu $2\sqrt2$ olan uzun ekseni $x$ ekseni boyunca, yarı uzunluğu $\sqrt2$ olan kısa ekseni $y$ ekseni boyunca uzanır.
:::

::: solution exr:svd-rank-one
1. $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \\ 2 & 4 \end{bmatrix}$. Bütün satırlar $(1, 2)$'nin katıdır, bu yüzden rank 1'dir.
2. $A = \lVert \mathbf{a} \rVert\,\lVert \mathbf{b} \rVert\,\frac{\mathbf{a}}{\lVert \mathbf{a} \rVert}\frac{\mathbf{b}^{\mathsf T}}{\lVert \mathbf{b} \rVert}$, bu yüzden $\sigma_1 = \lVert \mathbf{a} \rVert\,\lVert \mathbf{b} \rVert = 3\sqrt5$, $\mathbf{u}_1 = (1, 2, 2)/3$ ve $\mathbf{v}_1 = (1, 2)/\sqrt5$.
3. $\mathbf{v}_2 = (-2, 1)/\sqrt5$. $U$ için $x + 2y + 2z = 0$ düzleminin ortonormal bir tabanı gerekir, örneğin $\mathbf{u}_2 = (2, -1, 0)/\sqrt5$ ve $\mathbf{u}_3 = (2, 4, -5)/(3\sqrt5)$. $\mathbf{u}_3$, $3\mathbf{u}_1$ ile $\sqrt5\,\mathbf{u}_2$ vektörlerinin vektörel çarpımının kendi uzunluğuna bölünmesiyle elde edilir.
:::

::: solution exr:svd-diagonal
1. $A^{\mathsf T}A = \operatorname{diag}(9, 25)$, bu yüzden $\sigma_1 = 5$ için $\mathbf{v}_1 = \mathbf{e}_2$, $\sigma_2 = 3$ için $\mathbf{v}_2 = \mathbf{e}_1$ olur. Sonra $\mathbf{u}_1 = A\mathbf{e}_2/5 = -\mathbf{e}_2$ ve $\mathbf{u}_2 = \mathbf{e}_1$:
$$ A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}\begin{bmatrix} 5 & 0 \\ 0 & 3 \end{bmatrix}\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} . $$
2. $A^{\mathsf T}A = \operatorname{diag}(1, 4)$, bu yüzden $\sigma_1 = 2$ için $\mathbf{v}_1 = \mathbf{e}_2$, $\sigma_2 = 1$ için $\mathbf{v}_2 = \mathbf{e}_1$ olur. Sonra $\mathbf{u}_1 = A\mathbf{e}_2/2 = -\mathbf{e}_1$ ve $\mathbf{u}_2 = A\mathbf{e}_1 = \mathbf{e}_2$:
$$ A = \begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix}\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} . $$
:::

::: solution exr:svd-read
1. Rank 2'dir. @thm:svd-rank gereğince $\mathbf{v}_1, \mathbf{v}_2$ satır uzayının, $\mathbf{v}_3$ sıfır uzayının, $\mathbf{u}_1, \mathbf{u}_2$ sütun uzayının ve $\mathbf{u}_3, \mathbf{u}_4$ sol sıfır uzayının tabanıdır.
2. $\lVert A \rVert = 6$ ve $\lVert A \rVert_F = \sqrt{36 + 4} = 2\sqrt{10}$.
3. $A\mathbf{x} = \mathbf{0}$ tam olarak $\mathbf{x} = c\,\mathbf{v}_3$ için sağlanır. $A\mathbf{v}_1 = 6\mathbf{u}_1$ olduğundan $A\mathbf{x} = \mathbf{u}_1$ denkleminin çözümleri $\mathbf{x} = \mathbf{v}_1/6 + c\,\mathbf{v}_3$'tür. $\mathbf{u}_3$ vektörü sütun uzayına ortogonaldir ve sıfır değildir, bu yüzden $A\mathbf{x} = \mathbf{u}_3$ denkleminin çözümü yoktur.
:::

::: solution exr:svd-norm-condition
1. $A^{\mathsf T}A = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$ matrisinin karakteristik polinomu $\lambda^2 - 3\lambda + 1$, özdeğerleri $(3 \pm \sqrt5)/2$'dir. $\varphi^2 = (6 + 2\sqrt5)/4 = (3 + \sqrt5)/2$ ve $\varphi^{-2} = (3 - \sqrt5)/2$ olduğundan tekil değerler $\varphi \approx 1.618$ ve $1/\varphi \approx 0.618$'dir.
2. $\lVert A \rVert = \varphi$, $\kappa(A) = \varphi^2 \approx 2.618$ ve $\lVert A \rVert_F = \sqrt{1 + 1 + 1} = \sqrt3$. Kontrol: $\varphi^2 + \varphi^{-2} = 3$.
3. Bir özdeğer, $A$'nın yalnızca özvektörleri üzerindeki etkisini söyler. Kayma, $\mathbf{e}_1$ doğrusunu korur, bu yüzden özdeğer 1'dir. Ama $\mathbf{v}_1$ gibi başka yönleri uzatır; en büyük uzatma çarpanı $\varphi$'dir. Tekil değerlerin çarpımı, özdeğerlerde olduğu gibi $\det A = 1$'dir.
:::

::: solution exr:svd-pinv-small
1. $A = \mathbf{e}_1\mathbf{e}_1^{\mathsf T}$ ve $\sigma_1 = 1$, bu yüzden $A^{+} = \mathbf{e}_1\mathbf{e}_1^{\mathsf T} = A$ ve $AA^{+}A = A^3 = A$.
2. $\sigma_1 = \sqrt2$, $\mathbf{u}_1 = (1, 1)/\sqrt2$ ve $v_1 = 1$. Böylece $A^{+} = v_1\mathbf{u}_1^{\mathsf T}/\sqrt2 = \begin{bmatrix} \tfrac12 & \tfrac12 \end{bmatrix}$ ve $AA^{+}A = A \cdot 1 = A$.
3. $\sigma_1 = 3$, $u_1 = 1$ ve $\mathbf{v}_1 = (1, 2, 2)/3$. Böylece $A^{+} = (1, 2, 2)^{\mathsf T}/9$, $AA^{+} = 9/9 = 1$ ve $AA^{+}A = A$.
4. $\sigma_1 = 2$ ve $\mathbf{u}_1 = \mathbf{v}_1 = (1, 1)/\sqrt2$, bu yüzden $A^{+} = \tfrac12\mathbf{v}_1\mathbf{u}_1^{\mathsf T} = A/4$. $A^2 = 2A$ olduğundan $AA^{+}A = A^3/4 = 4A/4 = A$.
:::

::: solution exr:svd-symmetric
1. $A^{\mathsf T}A = A^2 = Q\Lambda^2Q^{\mathsf T}$ matrisinin özdeğerleri $\lambda_i^2$'dir, bu yüzden sıraladıktan sonra $\sigma_i = \sqrt{\lambda_i^2} = |\lambda_i|$.
2. Özdeğerleri $|\lambda_1| \ge \dots \ge |\lambda_n|$ olacak şekilde sıralayın. $S$, $\lambda_i < 0$ ise $s_i = -1$, değilse $s_i = 1$ olan köşegen matris olsun. O zaman $\Lambda = S|\Lambda|$ ve $A = (QS)|\Lambda|Q^{\mathsf T}$ bir tekil değer ayrışımıdır, çünkü $QS$ ortogonaldir. Hiçbir özdeğer negatif değilse, yani $A$ pozitif yarı tanımlı ise $U = V = Q$ alabiliriz.
3. $\lambda_1 = 3$ için $\mathbf{q}_1 = (1, 1)/\sqrt2$, $\lambda_2 = -1$ için $\mathbf{q}_2 = (1, -1)/\sqrt2$. Tekil değerler 3 ve 1'dir; $V = [\mathbf{q}_1 \; \mathbf{q}_2]$ ve $U = [\mathbf{q}_1 \; -\mathbf{q}_2]$ alınır.
:::

::: solution exr:svd-orthogonal
1. $Q^{\mathsf T}Q = I$ matrisinin bütün özdeğerleri 1'dir, bu yüzden bütün tekil değerler 1'dir. Bir tekil değer ayrışımı $Q = Q\,I\,I^{\mathsf T}$'dir.
2. Bütün tekil değerler 1 ise $\Sigma = I$ ve $A = UV^{\mathsf T}$ ortogonal matrislerin çarpımıdır. @prop:orth-matrix-group gereğince bu çarpım ortogonaldir.
3. $(cQ)^{\mathsf T}(cQ) = c^2I$, bu yüzden bütün tekil değerler $|c|$'dir.
:::

::: solution exr:svd-tall-full
$A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ matrisinin özdeğerleri 3 ve 1'dir; özvektörleri $\mathbf{v}_1 = (1, 1)/\sqrt2$ ve $\mathbf{v}_2 = (-1, 1)/\sqrt2$'dir. Böylece $\sigma_1 = \sqrt3$, $\sigma_2 = 1$, $\mathbf{u}_1 = A\mathbf{v}_1/\sqrt3 = (1, 1, 2)/\sqrt6$ ve $\mathbf{u}_2 = A\mathbf{v}_2 = (-1, 1, 0)/\sqrt2$. İkisine de ortogonal bir birim vektör $\mathbf{u}_3 = (1, 1, -1)/\sqrt3$'tür. O zaman
$$ A = \begin{bmatrix} 1/\sqrt6 & -1/\sqrt2 & 1/\sqrt3 \\ 1/\sqrt6 & 1/\sqrt2 & 1/\sqrt3 \\ 2/\sqrt6 & 0 & -1/\sqrt3 \end{bmatrix}\begin{bmatrix} \sqrt3 & 0 \\ 0 & 1 \\ 0 & 0 \end{bmatrix}\frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ -1 & 1 \end{bmatrix} . $$
$\mathbf{u}_3$ sütunu sol sıfır uzayını gerer. Kontrol: $A^{\mathsf T}\mathbf{y} = (y_1 + y_3, y_2 + y_3) = \mathbf{0}$ denklemi $\mathbf{y} = c(1, 1, -1)$ verir.
:::

::: solution exr:svd-ellipse
1. $\mathbf{x} = A^{-1}\mathbf{y}$, bu yüzden $\lVert \mathbf{x} \rVert^2 = \mathbf{y}^{\mathsf T}(A^{-1})^{\mathsf T}A^{-1}\mathbf{y} = \mathbf{y}^{\mathsf T}(AA^{\mathsf T})^{-1}\mathbf{y}$.
2. $AA^{\mathsf T} = \begin{bmatrix} 9 & 12 \\ 12 & 41 \end{bmatrix}$ ve determinantı 225'tir, bu yüzden $(AA^{\mathsf T})^{-1} = \frac{1}{225}\begin{bmatrix} 41 & -12 \\ -12 & 9 \end{bmatrix}$ ve elips $41y_1^2 - 24y_1y_2 + 9y_2^2 = 225$ denklemiyle verilir. $\sigma_1\mathbf{u}_1 = 3\sqrt5\,(1, 3)/\sqrt{10} = (3, 9)/\sqrt2$ için: $(41 \cdot 9 - 24 \cdot 27 + 9 \cdot 81)/2 = (369 - 648 + 729)/2 = 225$.
3. $(AA^{\mathsf T})^{-1} = U\Sigma^{-2}U^{\mathsf T}$, özdeğerleri $1/\sigma_i^2$ ve özvektörleri $\mathbf{u}_i$'dir. @cor:principal-axes koordinatlarında denklem $y_1'^2/\sigma_1^2 + y_2'^2/\sigma_2^2 = 1$ olur. Bu, yarı eksenleri $\mathbf{u}_1$ boyunca $\sigma_1$ ve $\mathbf{u}_2$ boyunca $\sigma_2$ olan bir elipstir; @prop:ellipse önermesi de bunu söyler.
:::

::: solution exr:svd-condition-sensitivity
1. Çözümler $(1, 1)$ ve $(0, 2)$'dir. Sağ taraf $0.001$ kadar değişti; bağıl değişim $0.001/\lVert (2, 2.001) \rVert \approx 3.5 \times 10^{-4}$. Çözüm $\lVert (-1, 1) \rVert = \sqrt2$ kadar değişti; bağıl değişim $\sqrt2/\sqrt2 = 1$. Oran yaklaşık 2800'dür.
2. $\sigma_1 \approx 2.0005$ ve $\sigma_2 \approx 4.999 \times 10^{-4}$, bu yüzden $\kappa(A) \approx 4002$. Sınır, gözlenen 2800 çarpanının yaklaşık $\sqrt2$ katıdır: $\mathbf{b}$ neredeyse $\mathbf{u}_1 \approx (1, 1)/\sqrt2$ boyunca uzanır ve $\delta\mathbf{b} = (0, 0.001)$, $\mathbf{u}_2 \approx (1, -1)/\sqrt2$ ile $45°$ açı yapar.
3. Birim çemberin görüntüsü $(1, 1)$ boyunca uzanan, yarı genişliği $5 \times 10^{-4}$ olan ince bir elipstir. $\mathbf{b}$'nin elipsi enine kesen küçük bir hareketi, $\mathbf{x}$'in $\mathbf{v}_2$ boyunca yaklaşık 2000 katı büyüklükte bir hareketini gerektirir.
:::

::: solution exr:svd-jacobi-step
Sütunlar $\mathbf{w}_1 = (3, 4)$ ve $\mathbf{w}_2 = (0, 5)$'tir, bu yüzden $\alpha = 25$, $\beta = 25$ ve $\gamma = 20$. O zaman $\zeta = 0$, $t = 1$ ve $c = s = 1/\sqrt2$. Yeni sütunlar $(\mathbf{w}_1 - \mathbf{w}_2)/\sqrt2 = (3, -1)/\sqrt2$ ve $(\mathbf{w}_1 + \mathbf{w}_2)/\sqrt2 = (3, 9)/\sqrt2$'dir. İç çarpımları $(9 - 9)/2 = 0$, uzunlukları $\sqrt5$ ve $3\sqrt5$'tir. $V$'nin sütunları $(1, -1)/\sqrt2$ ve $(1, 1)/\sqrt2$ olur. Bir sonraki tarama ortogonal sütunlar bulur ve durur. Sıraladıktan sonra $\sigma_1 = 3\sqrt5$, $\mathbf{v}_1 = (1, 1)/\sqrt2$ ve $\mathbf{u}_1 = (1, 3)/\sqrt{10}$; $\sigma_2 = \sqrt5$, $\mathbf{v}_2 = (1, -1)/\sqrt2$ ve $\mathbf{u}_2 = (3, -1)/\sqrt{10}$. Bu, $\mathbf{u}_2$ ile $\mathbf{v}_2$ vektörlerinin ikisinin de işareti değiştirilmiş olarak @ex:svd-square örneğindeki ayrışımdır.
:::

::: solution exr:svd-best-rank-one
1. @sec:reading-the-svd kısmından $A_1 = \begin{bmatrix} 1.5 & 1.5 \\ 4.5 & 4.5 \end{bmatrix}$ bulunur. $A - A_1$ hatasının rankı birdir ve tek tekil değeri $\sqrt5$'tir, bu yüzden iki hata da $\sqrt5 \approx 2.236$'dır.
2. $A - B = \begin{bmatrix} 3 & 0 \\ 0 & 0 \end{bmatrix}$ matrisinin normu 3'tür; bu, @thm:eckart-young teoreminin söylediği gibi $\sqrt5$'ten büyüktür.
:::

::: solution exr:svd-transpose
$A = U\Sigma V^{\mathsf T}$ eşitliğinden $A^{\mathsf T} = V\Sigma^{\mathsf T}U^{\mathsf T}$ elde ederiz. Burada $V$ ve $U$ ortogonaldir ve $\Sigma^{\mathsf T}$, köşegeninde aynı pozitif $\sigma_1, \dots, \sigma_r$ sayıları olan $n \times m$ boyutlu bir matristir. Bu, $A^{\mathsf T}$'nin bir tekil değer ayrışımıdır: $V$'nin sütunları sol, $U$'nun sütunları sağ tekil vektörlerdir. O zaman @thm:norm-sigma gereğince $\lVert A^{\mathsf T} \rVert = \sigma_1 = \lVert A \rVert$. Kare ve tersinir $A$ için iki matrisin $n$ tekil değeri aynıdır, bu yüzden $\kappa(A^{\mathsf T}) = \sigma_1/\sigma_n = \kappa(A)$.
:::

::: solution exr:svd-norm-sigma
$\lVert A \rVert_F^2 = \operatorname{tr}(A^{\mathsf T}A)$ ve @thm:trace-det-eigenvalues gereğince iz, $A^{\mathsf T}A$ matrisinin özdeğerlerinin toplamıdır. Bunlar $\sigma_1^2, \dots, \sigma_p^2$ ve sıfırlardır. Başka bir yol: ortogonal $Q$ için $\lVert QB \rVert_F = \lVert B \rVert_F$, çünkü $Q$, $B$'nin her sütununun uzunluğunu korur. Devrik alınca aynısı $BR$ için de geçerlidir. Böylece $\lVert A \rVert_F = \lVert U\Sigma V^{\mathsf T} \rVert_F = \lVert \Sigma \rVert_F$ ve bu, $\sqrt{\sigma_1^2 + \dots + \sigma_p^2}$'dir.
:::

::: solution exr:svd-polar
1. $A = U\Sigma V^{\mathsf T} = (UV^{\mathsf T})(V\Sigma V^{\mathsf T})$. İlk çarpan, ortogonal matrislerin çarpımı olarak ortogonaldir. İkincisi simetriktir ve özdeğerleri $\sigma_i \ge 0$'dır, bu yüzden pozitif yarı tanımlıdır.
2. @ex:svd-square içindeki $V = \frac{1}{\sqrt2}\begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$ ve $U = \frac{1}{\sqrt{10}}\begin{bmatrix} 1 & -3 \\ 3 & 1 \end{bmatrix}$ ile,
$$ S = 3\sqrt5\,\mathbf{v}_1\mathbf{v}_1^{\mathsf T} + \sqrt5\,\mathbf{v}_2\mathbf{v}_2^{\mathsf T} = \sqrt5\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} , \qquad Q = UV^{\mathsf T} = \frac{1}{\sqrt5}\begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix} . $$
Kontrol: $QS = \begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix}\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$. $Q$, tanjantı $\tfrac12$ olan açıyla dönmedir.
3. $S^2 = V\Sigma^2V^{\mathsf T} = V\Sigma^{\mathsf T}U^{\mathsf T}U\Sigma V^{\mathsf T} = A^{\mathsf T}A$. $A = QS$ ise ($Q$ ortogonal, $S$ pozitif yarı tanımlı) $A^{\mathsf T}A = SQ^{\mathsf T}QS = S^2$, bu yüzden $S$, $A^{\mathsf T}A$ matrisinin pozitif yarı tanımlı kareköküdür ve bu karekök @exr:sym-square-root gereğince tektir. $A$ tersinir olduğunda $S$ de tersinirdir ve $Q = AS^{-1}$ de tektir.
:::

::: solution exr:svd-penrose
$A = U\Sigma V^{\mathsf T}$ ve $X = V\Sigma^{+}U^{\mathsf T}$ yazın. O zaman $AXA = U\Sigma\Sigma^{+}\Sigma V^{\mathsf T} = A$, çünkü köşegen üzerinde $\sigma \cdot \sigma^{-1} \cdot \sigma = \sigma$ olur ve sıfırlar sıfır kalır. Aynı şekilde $XAX = V\Sigma^{+}\Sigma\Sigma^{+}U^{\mathsf T} = X$. Sonra $AX = U(\Sigma\Sigma^{+})U^{\mathsf T}$ ve $\Sigma\Sigma^{+}$, $r$ tane bir ve sıfırlardan oluşan köşegen bir matristir, bu yüzden $AX$ simetriktir. $XA = V(\Sigma^{+}\Sigma)V^{\mathsf T}$ de öyledir.

Teklik için $X$ ve $Y$ dört denklemi de sağlasın. Denklemleri sırayla kullanarak,
$$ X = XAX = X(AX)^{\mathsf T} = XX^{\mathsf T}A^{\mathsf T} = XX^{\mathsf T}A^{\mathsf T}Y^{\mathsf T}A^{\mathsf T} = X(AX)^{\mathsf T}(AY)^{\mathsf T} = XAXAY = XAY , $$
$$ Y = YAY = (YA)^{\mathsf T}Y = A^{\mathsf T}Y^{\mathsf T}Y = A^{\mathsf T}X^{\mathsf T}A^{\mathsf T}Y^{\mathsf T}Y = (XA)^{\mathsf T}(YA)^{\mathsf T}Y = XAYAY = XAY . $$
Böylece $X = Y$.
:::

::: solution exr:svd-eigen-bound
1. Gerçek bir birim vektör $\mathbf{x}$ için $A\mathbf{x} = \lambda\mathbf{x}$ olsun. O zaman $\lambda^2 = \lVert A\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x}$ olur ve bu değer @thm:rayleigh gereğince $A^{\mathsf T}A$ matrisinin en küçük ve en büyük özdeğeri arasındadır, yani $\sigma_n^2$ ile $\sigma_1^2$ arasındadır.
2. @thm:trace-det-eigenvalues gereğince $\det A$ özdeğerlerin çarpımıdır; @eq:svd-det gereğince da $|\det A| = \sigma_1\cdots\sigma_n$.
3. İki özdeğer de 1'dir, oysa $\sigma_1 \approx 10.099$ ve $\sigma_2 \approx 0.099$'dur; çarpımları 1'dir. Kuvvetler $A^k = \begin{bmatrix} 1 & 10k \\ 0 & 1 \end{bmatrix}$'dir, bu yüzden $\lVert A^k \rVert$, $10k$ gibi büyür ve bu, $\sigma_1^k$ sınırından çok daha yavaştır. Büyük $k$ için $A^k$'nin büyümesini özdeğerler belirler. Tek adımdaki en büyük uzatmayı ise tekil değerler belirler.
:::

::: solution exr:svd-randomized
1. Test, $q = 0, 1, 2$ için en kötü bağıl hataları $1.2 \times 10^{-1}$, $2.2 \times 10^{-2}$ ve $3.6 \times 10^{-3}$ olarak yazdırır.
2. $(AA^{\mathsf T})^qA = U\Sigma^{2q+1}V^{\mathsf T}$ ve tekil değerleri $\sigma_i^{2q+1}$, tekil vektörleri aynıdır. $Y$ örneği, $\sigma_i^{2q+1}\mathbf{u}_i$ vektörlerinin rastgele bir doğrusal bileşimidir. $i > k + p$ için $\mathbf{u}_i$ boyunca olan kısımlar $(\sigma_i/\sigma_k)^{2q+1}$ çarpanıyla küçülür, bu yüzden $Y$, $\mathbf{u}_1, \dots, \mathbf{u}_k$ vektörlerinin gerdiği uzaya daha yakın olur. Resmin tekil değerleri $\sigma_{20}$'den sonra yavaş düşer, bu yüzden $\sigma_{31}/\sigma_{20}$ oranı küçük değildir ve kuvvetler işe yarar.
3. $l = k + p$ ile $A\Omega$ ve $Q^{\mathsf T}A$ çarpımlarının her biri $mnl$ işlem tutar, her kuvvet adımı $2mnl$, ortonormalleştirmelerin her biri yaklaşık $2ml^2$ tutar. $l \times n$ matrisin tekil değer ayrışımı küçük $l$ için ucuzdur. $m = n = 128$, $l = 30$ ve $q = 2$ için bu yaklaşık $3 \times 10^6$ çarpmadır. @alg:svd-jacobi algoritmasının bir taraması, her biri yaklaşık $7m + 4n$ çarpma tutan $n(n - 1)/2$ dönmedir; bu yaklaşık $10^7$ eder ve resim 13 tarama ister.
:::

::: solution exr:svd-interlacing
$B^{\mathsf T}B$ matrisi, $A^{\mathsf T}A$ matrisinin son satırı ve sütunu silinmiş hâlidir. $A^{\mathsf T}A$ ve $B^{\mathsf T}B$ matrislerinin özdeğerlerine $\lambda_k$ ve $\mu_k$ deyin ve $\mathbb{R}^{n-1}$ uzayını, son elemanı 0 olan vektörlerden oluşan $\mathbb{R}^n$ içindeki $H$ alt uzayıyla özdeşleştirin. $H$ içindeki $\mathbf{x}$ için iki Rayleigh bölümü aynıdır, çünkü $B\mathbf{x}' = A\mathbf{x}$.

@exr:sym-courant-fischer gereğince $\mu_k$, $H$ içindeki $k$ boyutlu $W$ alt uzayları üzerinden, Rayleigh bölümünün $W$ üzerindeki minimumunun maksimumudur. Bu $W$ alt uzayları, $\mathbb{R}^n$ içindeki $k$ boyutlu alt uzaylar arasındadır, bu yüzden $\mu_k \le \lambda_k$. Sonra $V$, $\mathbb{R}^n$ içinde $k + 1$ boyutlu herhangi bir alt uzay olsun. O zaman $V \cap H$ en az $k$ boyutludur, bu yüzden $k$ boyutlu bir $W$ alt uzayı içerir. Rayleigh bölümünün $V$ üzerindeki minimumu, $W$ üzerindeki minimumundan büyük olamaz ve bu da en fazla $\mu_k$'dir. $V$ üzerinden maksimum alınca $\lambda_{k+1} \le \mu_k$ bulunur. Karekök sıralamayı korur, bu yüzden $\sigma_k(A) \ge \sigma_k(B) \ge \sigma_{k+1}(A)$.

Örnekte $\sigma(A) = \sqrt7, 1, 1$ ve $\sigma(B) = \sqrt5, 1$ ve $\sqrt7 \ge \sqrt5 \ge 1 \ge 1 \ge 1$.
:::

::: hint exr:svd-two-by-two
$A^{\mathsf T}A$ matrisinin köşegen elemanları eşittir, bu yüzden özvektörleri $(1, 1)$ ve $(-1, 1)$'dir.
:::

::: hint exr:svd-rank-one
$\mathbf{a}\mathbf{b}^{\mathsf T}$ matrisi için $\mathbf{a}$ ve $\mathbf{b}$ vektörlerini uzunluklarına bölün.
:::

::: hint exr:svd-diagonal
Tekil değerler hiçbir zaman negatif olmaz. İşareti $U$'nun bir sütununa koyun.
:::

::: hint exr:svd-norm-condition
Altın oran $\varphi^2 = \varphi + 1$ eşitliğini sağlar.
:::

::: hint exr:svd-symmetric
$A^{\mathsf T}A = A^2$ matrisini spektral ayrışımdan hesaplayın.
:::

::: hint exr:svd-ellipse
$\mathbf{x} = A^{-1}\mathbf{y}$ yazın ve $(A^{-1})^{\mathsf T}A^{-1} = (AA^{\mathsf T})^{-1}$ eşitliğini kullanın.
:::

::: hint exr:svd-polar
$U$ ile $\Sigma$ arasına $V^{\mathsf T}V = I$ koyun.
:::

::: hint exr:svd-penrose
Teklik için dört denklemi kullanarak $X$'ten $XAY$'ye ve $Y$'den $XAY$'ye gidin.
:::

::: hint exr:svd-eigen-bound
Bir birim özvektör $\mathbf{x}$ alın ve $\lVert A\mathbf{x} \rVert$ değerini iki yolla hesaplayın.
:::

::: hint exr:svd-randomized
$q$ kuvvet adımını $A$'nın tekil değer ayrışımıyla yazın.
:::

::: hint exr:svd-interlacing
$B^{\mathsf T}B$, $A^{\mathsf T}A$ matrisinin bir esas alt matrisidir. @exr:sym-courant-fischer içindeki minimaks ilkesini iki kez kullanın.
:::
