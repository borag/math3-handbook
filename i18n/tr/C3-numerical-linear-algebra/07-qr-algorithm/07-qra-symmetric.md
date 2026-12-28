---
title: Simetrik üç köşegenli problem
source: content/C3-numerical-linear-algebra/07-qr-algorithm/07-qra-symmetric.md
source_hash: "6596dcc1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Simetrik bir matris, $4 n^{3} / 3$ flop ile simetrik bir [[tridiagonal-matrix|üç köşegenli]] $T$ matrisine indirgenir (@thm:qra-hessenberg-reduction). Özdeğerleri gerçektir ve özvektörleri ortogonaldir. Bu kısım işi bitirmenin üç yolunu verir: QR adımı, ikiye bölme ve böl ve fethet.

## Kapalı simetrik QR adımı

$T$ matrisinin köşegeni $a_1, \dots, a_n$, köşegen dışı elemanları $b_1, \dots, b_{n - 1}$ olsun. @sec:qra-step içindeki adım, Wilkinson kaydırması $\mu$ ile (@eq:evc-wilkinson-shift) üç köşegenli kalır ve $O(n)$ flop tutar (@prop:qra-step-cost). Adım kapalı olarak yürür: ilk dönme $(a_1 - \mu, b_1)$ çiftinden gelir, geri kalanlar bir tümseği kovalar.

::: algorithm alg:qra-symmetric-qr (Wilkinson kaydırmalı simetrik QR)
1. $m \leftarrow n$ olsun; $m > 1$ iken:
2. $\quad$ $l = 1$ ya da $\lvert b_{l - 1} \rvert \le u (\lvert a_{l - 1} \rvert + \lvert a_l \rvert)$ olacak biçimde $l \le m$ koşulunu sağlayan en büyük $l$ değerini bulun ve $b_{l - 1} \leftarrow 0$ yapın
3. $\quad$ $l = m$ ise: $a_m$ değerini kabul edin, $m \leftarrow m - 1$ yapın ve 1. adıma gidin
4. $\quad \mu \leftarrow$ satırları $(a_{m - 1}, b_{m - 1})$ ve $(b_{m - 1}, a_m)$ olan bloğun Wilkinson kaydırması olsun
5. $\quad x \leftarrow a_l - \mu$, $z \leftarrow b_l$ olsun
6. $\quad$ $k = l, \dots, m - 1$ için: $k, k + 1$ koordinatlarında, $z$ değerini $x$'e göre sıfırlayan $G_k$ dönmesini bulun; $T \leftarrow G_k^{\mathsf T} T G_k$ yapın; $k < m - 1$ ise $x \leftarrow b_k$ ve $z \leftarrow t_{k + 2, k}$ olsun, yani tümsek
7. $a_1, \dots, a_n$ değerlerini döndürün
:::

`examples/C3/hqr/` içindeki `SymmetricQR` bu algoritmayı izler. 100 mertebeli Laplace matrisinde 210 adım atar, yani her özdeğer için yaklaşık iki adım, ve en büyük hata $1.0 \cdot 10^{-14}$ olur. Francis algoritması aynı matriste $2.2 \cdot 10^{-14}$ verir. Vektörler olmadan özdeğerler, indirgemeden sonra $O(n^{2})$ flop tutar. Özvektörler için dönmeleri biriktirmek toplamı yaklaşık $9 n^{3}$'e çıkarır [@golubvanloan2013, Kısım 8.3].

## İkiye bölme

C1, $T$ matrisinin $x$ değerinin altındaki özdeğerlerini bir [[sturm-sequence|Sturm dizisinin]] işaretleriyle saymıştı (@thm:evc-sturm-count). Her sayım $O(n)$ flop tutar. Sayım üzerinde ikiye bölme, $k$. özdeğeri istenen doğrulukta bulur, sayım başına yaklaşık bir bit kazandırır. Bu, birkaç özdeğer için ya da bir aralıktaki özdeğerler için seçilecek yöntemdir. Özvektörlerini sonra ters yineleme verir.

## Böl ve fethet

Cuppen'in **böl ve fethet özdeğer yöntemi** (divide and conquer eigenvalue method), üç köşegenli problemi iki yarıya böler [@cuppen1981]. $m = \lfloor n / 2 \rfloor$, $\beta = b_m$ ve $v = e_m + e_{m + 1}$ olsun. O zaman
$$ T = \begin{pmatrix} T_1' & 0 \\ 0 & T_2' \end{pmatrix} + \beta v v^{\mathsf T} , $$ {#eq:qra-dc-split}
olur. Burada $T_1'$, son köşegen elemanından $\beta$ çıkarılmış $m$ mertebeli baştaki blok, $T_2'$ ise ilk köşegen elemanından $\beta$ çıkarılmış sondaki bloktur. Yarıları çözün: $T_i' = Q_i D_i Q_i^{\mathsf T}$. $Q = \operatorname{diag}(Q_1, Q_2)$ ve $D = \operatorname{diag}(D_1, D_2)$ ile
$$ T = Q (D + \beta z z^{\mathsf T}) Q^{\mathsf T} , \qquad z = Q^{\mathsf T} v . $$ {#eq:qra-dc-merge}
$z$ vektörü, $Q_1$'in son satırını ve $Q_2$'nin ilk satırını taşır. Geriye bir köşegen matris artı rankı bir olan bir matris kalır.

::: definition def:qra-secular (Seküler denklem)
$D = \operatorname{diag}(d_1, \dots, d_n)$, $z \in \mathbb{R}^n$ ve $\rho \ne 0$ olsun. $D + \rho z z^{\mathsf T}$ matrisinin **seküler fonksiyon**u (secular function) şudur:
$$ f(\lambda) = 1 + \rho \sum_{i = 1}^{n} \frac{z_i^{2}}{d_i - \lambda} , $$ {#eq:qra-secular}
$f(\lambda) = 0$ denklemine de **seküler denklem** (secular equation) denir.
:::

::: lean def:qra-secular
:::

[[secular-equation|Seküler denklemin]] adı, bu tür denklemlerin gezegen yörüngelerinin yavaş (seküler) değişimlerini verdiği gök mekaniğinden gelir. @fig:qra-secular içindeki resim, $n = 4$ için seküler fonksiyonu çizer.

::: theorem thm:qra-secular (Rankı bir olan değişimin özdeğerleri)
$n \ge 2$ olsun, $d_1 < d_2 < \dots < d_n$ olsun, her $z_i \ne 0$ olsun ve $\rho > 0$ olsun. $D + \rho z z^{\mathsf T}$ matrisinin özdeğerleri, seküler denklemin $\lambda_1 < \dots < \lambda_n$ biçimindeki $n$ köküdür ve bunlar $d_i$ değerleriyle iç içe geçer:
$$ d_1 < \lambda_1 < d_2 < \lambda_2 < \dots < d_n < \lambda_n < d_n + \rho \lVert z \rVert^{2} . $$ {#eq:qra-interlace}
$\lambda_i$ için bir özvektör $(D - \lambda_i I)^{-1} z$ vektörüdür.
:::

::: proof
Hiçbir $d_j$ özdeğer değildir. $(D + \rho z z^{\mathsf T}) x = d_j x$ ise $j$. satır $\rho z_j (z^{\mathsf T} x) = 0$ verir, yani $z^{\mathsf T} x = 0$ ve $D x = d_j x$ olur. O zaman $x$, $e_j$'nin bir katıdır ve $z^{\mathsf T} x = z_j x_j \ne 0$ olur, bu bir çelişkidir.

$\lambda$, özvektörü $x$ olan bir özdeğer olsun. O zaman $(D - \lambda I) x = -\rho (z^{\mathsf T} x) z$ olur ve $D - \lambda I$ tersinir olduğundan $z^{\mathsf T} x \ne 0$ olur. Dolayısıyla $x$, $(D - \lambda I)^{-1} z$ vektörünün bir katıdır. $x = -\rho (z^{\mathsf T} x) (D - \lambda I)^{-1} z$ eşitliğini $z^{\mathsf T}$ ile çarpıp $z^{\mathsf T} x$ değerine bölmek $f(\lambda) = 0$ verir. Tersine, $f(\lambda) = 0$ ise
$$ (D + \rho z z^{\mathsf T}) (D - \lambda I)^{-1} z = \lambda (D - \lambda I)^{-1} z + f(\lambda) z = \lambda (D - \lambda I)^{-1} z . $$
Şimdi $f'(\lambda) = \rho \sum z_i^{2} / (d_i - \lambda)^{2} > 0$ olduğundan $f$, kutupları arasında artar. $d_i$ yakınında soldan $+\infty$'a, sağdan $-\infty$'a gider. Böylece $f$'nin her $(d_i, d_{i + 1})$ aralığında tek bir kökü vardır ve $d_n$'nin sağında, 1'e doğru yükseldiği yerde bir kökü daha vardır. $d_1$'in solunda, 1'in üstünde kaldığı için kökü yoktur. $\lambda = d_n + \rho \lVert z \rVert^{2}$ noktasında her $\lvert d_i - \lambda \rvert \ge \rho \lVert z \rVert^{2}$ olur ve $i < n$ için eşitsizlik kesindir, dolayısıyla $f(\lambda) > 0$ olur. Bunlar $n$ köktür, yani bütün özdeğerler bunlardır.
:::

::: lean thm:qra-secular
:::

::: figure fig:qra-secular {fig=c3-qra-secular width=0.9}
$d = (1, 2, 3.5, 4.5)$, $z_i = 0.5$ ve $\rho = 1$ için seküler fonksiyon. Kutuplar kesikli çizgilerle gösterilir. Her kol sıfırdan bir kez yükselerek geçer (renkli noktalar), 1.17, 2.23, 3.73 ve 4.87 değerlerinde. Son kök $d_4 + \rho \lVert z \rVert^{2} = 5.5$ değerinin altındadır.
:::

$\rho < 0$ ise teoremi $-D - \rho z z^{\mathsf T}$ matrisine uygulayın. Bir $z_i = 0$ ise $d_i$, özvektörü $e_i$ olan bir özdeğerdir. $d_i = d_j$ ise $i, j$ koordinatlarındaki bir dönme $z_i, z_j$ değerlerinden birini sıfır yapar. Bu [[matrix-deflation|deflasyon]] uygulamada sık görülür ve çok iş kazandırır.

Her kök kendi aralığında, @eq:qra-secular üzerinde ikiye bölmeyle güvenceye alınmış Newton yöntemiyle bulunur. Orijin, daha yakın kutba kaydırılır; böylece $\lambda - d_i$ küçük bağıl hatayla hesaplanır. `examples/C3/hqr/` içindeki `Secular` bunu yapar.

$(D - \lambda_i I)^{-1} z$ formülü, kökler kutuplara yakın olduğunda ortogonalliği kaybeder. Gu ve Eisenstat bunu onardı [@gu1995]. $D + \rho z z^{\mathsf T} - \lambda I$ matrisinin determinantı $\prod_i (d_i - \lambda) f(\lambda) = \prod_i (\lambda_i - \lambda)$ olur ve $\lambda = d_j$ noktasında bu şunu verir:
$$ z_j^{2} = \frac{\prod_{i} (\lambda_i - d_j)}{\rho \prod_{i \ne j} (d_i - d_j)} . $$ {#eq:qra-gu-eisenstat}
Hesaplanan kökleri @eq:qra-gu-eisenstat içine koyarak, hesaplanan köklerin kesin özdeğerleri olduğu bir $\hat z$ vektörü elde ederler. O zaman $(D - \hat\lambda_i I)^{-1} \hat z$ vektörleri çalışma duyarlığında ortogonaldir.

::: proposition prop:qra-cuppen-cost (Böl ve fethetin maliyeti) {lean="none: a count of flops, and the book has no model of the cost of an algorithm in Lean"}
$n = 2^{p}$ olsun. Her birleştirme seküler denklemlerini $O(n^{2})$ flop ile çözerse ve $Q$ matrisini, $D + \rho z z^{\mathsf T}$ matrisinin özvektör matrisiyle yoğun matrisler olarak çarparsa, böl ve fethet yönteminin maliyeti şudur:
$$ \sum_{j = 0}^{p - 1} 2^{j} \Bigl( \frac{n}{2^{j}} \Bigr)^{3} + O(n^{2}) = \frac{4}{3} n^{3} \bigl( 1 - 4^{-p} \bigr) + O(n^{2}) \text{ flop.} $$ {#eq:qra-cuppen-cost}
:::

::: proof
$r$ mertebeli bir birleştirme, $r / 2$ mertebeli iki bloğu olan $Q = \operatorname{diag}(Q_1, Q_2)$ matrisini $r \times r$ bir matrisle çarpar. Bu $2 \cdot 2 (r / 2)^{2} r = r^{3}$ flop tutar. Ağacın $j$. düzeyinde $n / 2^{j}$ mertebeli $2^{j}$ birleştirme vardır ve maliyet $n^{3} / 4^{j}$ olur. Geometrik seriyi toplayın; @fig:qra-dc-tree içindeki resim, $n = 16$ için düzeyleri gösterir. Seküler denklemler birleştirme başına $O(r^{2})$ ekler, bu da bütün düzeylerde $O(n^{2})$ eder.
:::

::: figure fig:qra-dc-tree {fig=c3-qra-dc-tree width=0.9}
$n = 16$ için, 31 düğümlü bölme ağacı. Dört düzeydeki birleştirmeler $n^{3}$, $n^{3} / 4$, $n^{3} / 16$ ve $n^{3} / 64$ tutar; $n = 16$ için bu toplam $4096 + 1024 + 256 + 64 = 5440$ flop eder.
:::

::: algorithm alg:qra-divide-conquer (Böl ve fethet)
1. $n = 1$ ise $d_1$ ve $Q = [1]$ değerlerini döndürün
2. $T$ matrisini @eq:qra-dc-split ile bölün ve $T_1'$ ile $T_2'$ matrislerini bu algoritmayla çözün
3. $D$, $z$ ve $\rho = \beta$ değerlerini @eq:qra-dc-merge ile oluşturun; $\rho < 0$ ise $D$ ve $\rho$ değerlerinin, sonda da özdeğerlerin işaretini değiştirin
4. $u \lVert T \rVert$ değerinin altındaki $z_i$ değerlerini ve yakın $d_i, d_j$ çiftlerini deflasyonla çıkarın
5. kalan her kök için seküler denklemi, ikiye bölmeyle güvenceye alınmış Newton yöntemiyle çözün
6. $\hat z$ değerini @eq:qra-gu-eisenstat ile ve $w_i \parallel (D - \lambda_i I)^{-1} \hat z$ birim vektörlerini oluşturun
7. $\lambda_i$ değerlerini ve $Q [w_1, \dots, w_n]$ matrisini sıralı olarak döndürün
:::

`examples/C3/hqr/` içindeki `DivideConquer`, @alg:qra-divide-conquer algoritmasını izler. 100 mertebeli Laplace matrisinde en büyük hatası $6.7 \cdot 10^{-16}$ olur ve özvektörleri $10^{-14}$ içinde ortogonaldir. Deflasyonla yöntem çoğu zaman @eq:qra-cuppen-cost değerinden çok daha hızlıdır ve LAPACK, bütün özvektörler için `dsyevd` rutininde onu kullanır.

Dhillon ve Parlett, çoklu bağıl sağlam gösterimler yöntemiyle daha da ileri gitti [@dhillon2004]. Yöntem, $T$ matrisinin kaydırılmış kopyalarının $L D L^{\mathsf T}$ ayrışımlarıyla çalışır ve her özvektörü $O(n)$ flop ile, hepsini de $O(n^{2})$ ile bulur.

::: check chk:qra-symmetric
1. $z = (1, 1) / \sqrt{2}$ için $\operatorname{diag}(1, 2) + z z^{\mathsf T}$ matrisinin özdeğerlerini seküler denklemden bulun ve @eq:qra-interlace ilişkisini kontrol edin.
2. 4 mertebeli bir üç köşegenli matris için @eq:qra-dc-split bölmesini yazın.
3. $[0, 4]$ aralığındaki bir özdeğeri $10^{-12}$ içinde bulmak için ikiye bölme kaç Sturm sayımı ister?
:::
