---
title: Her eğri mümkündür
source: content/C3-numerical-linear-algebra/11-gmres/04-gmr-any-curve.md
source_hash: "5e58da27"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:gmr-finite, GMRES artıklarının artmadığını söyler. Sıradaki teorem [@greenbaum1996], bunun her matris için geçerli tek kural olduğunu söyler: özdeğerler eğriye başka bir sınır koymaz.

::: theorem thm:gmr-any-curve (Greenbaum, Pták ve Strakoš) {lean="none: the proof builds A and b from a companion matrix and a basis chosen for the given residual norms, a long construction that is not done here"}
$f_0 \ge f_1 \ge \dots \ge f_{n - 1} > 0$ olsun ve $\lambda_1, \dots, \lambda_n$ sıfırdan farklı gerçek sayılar olsun. Özdeğerleri $\lambda_1, \dots, \lambda_n$ olan bir $A$ matrisi ve bir $b$ vektörü vardır öyle ki $A x = b$ sistemine $x_0 = 0$ başlangıcından uygulanan GMRES için $k = 0, \dots, n - 1$ olmak üzere $\lVert r_k \rVert = f_k$ olur.
:::

::: proof
$g \in \mathbb{R}^n$ vektörünün elemanları $j < n$ için $g_j = (f_{j - 1}^2 - f_j^2)^{1/2}$ ve $g_n = f_{n - 1}$ olsun. O zaman $\sum_{j > k} g_j^2 = f_k^2$ olur. $w_1, \dots, w_n$, bir ortogonal $W$ matrisinin sütunları olsun ve $b = W g$ alalım.

Önce neye ihtiyacımız olduğunu gösterelim. $A$'nın tekil olmadığını ve $j = 1, \dots, n - 1$ için $A^j b = w_j$ olduğunu varsayalım. O zaman $k < n$ için $A \mathcal{K}_k(A, b)$ uzayını $w_1, \dots, w_k$ gerer. $x \in \mathcal{K}_k$ olmak üzere $b - A x$ artığı en küçük değerini, $A x$ vektörü $b$'nin bu vektörlerin gerdiği uzay üzerine ortogonal izdüşümü olduğunda alır. Bu yüzden $r_k = \sum_{j > k} g_j w_j$ ve $\lVert r_k \rVert = f_k$ olur.

Şimdi $A$'yı kuralım. $\chi(z) = z^n + a_{n - 1} z^{n - 1} + \dots + a_0 = \prod_i (z - \lambda_i)$ olsun; böylece $a_0 = (-1)^n \prod_i \lambda_i \ne 0$ olur. $g_n \ne 0$ olduğu için $b, w_1, \dots, w_{n - 1}$ vektörleri $\mathbb{R}^n$ uzayının bir tabanıdır. $A$'yı bu tabanda şöyle tanımlayalım:
$$ A b = w_1 , \qquad A w_j = w_{j + 1} \ (j < n - 1) , \qquad A w_{n - 1} = -a_0 b - \sum_{i = 1}^{n - 1} a_i w_i . $$
O zaman $j < n$ için $A^j b = w_j$ olur ve $A^n b = -a_0 b - \sum_{i \ge 1} a_i A^i b$ olduğundan $\chi(A) b = 0$ elde edilir. $b, A b, \dots, A^{n - 1} b$ tabanında $A$'nın matrisi, $\chi$ polinomunun eşlik matrisidir ve bu matrisin karakteristik polinomu $\chi$'dir. Bu yüzden $A$'nın özdeğerleri $\lambda_1, \dots, \lambda_n$'dir ve $A$ tekil değildir.
:::

İspat, $A = W R K^{-1} W^{\mathsf T}$ matrisini verir. Burada $K = [g, e_1, \dots, e_{n - 1}]$ ve $R$ bir üst üçgen matristir: ilk $n - 1$ sütunu birim matrisin sütunlarıdır, sonra $-a_0 g - \sum_i a_i e_i$ sütunu gelir. `AnyCurve` Go fonksiyonu, bir $c > 0$ için $e_j$ vektörünü $c^j$ ile ölçekler. Bu, kesin aritmetikte hiçbir şeyi değiştirmez ama sayıları orta büyüklükte tutar.

@fig:gmr-any-curve, aynı özdeğerlere sahip iki eğriyi gösteriyor. Biri beş adım boyunca 1'de, dört adım boyunca $0.5$'te kalır. Öbürü $0.3^k$ gibi düşer. GMRES ikisini de $10^{-7}$ doğrulukla yeniden üretir. $[1, 10]$ aralığında Chebyshev polinomu $\min_p \max_i \lvert p(\lambda_i) \rvert \le 2 \cdot 0.52^k$ verir ve bu değer $k = 8$ için $0.0106$'dır. Birinci matriste $\lVert r_8 \rVert = 0.5$ olduğundan, @thm:gmr-diagonalizable gereğince $\kappa(X)$ değeri en az 47'dir.

::: figure fig:gmr-any-curve {fig=c3-gmr-any-curve width=0.85}
$1, 2, \dots, 10$ özdeğerlerine sahip, @thm:gmr-any-curve ispatındaki gibi kurulmuş, mertebesi 10 olan iki matris. Boş daireler önceden belirlenen artıkları gösterir, çizgiler ise GMRES'in hesapladığı artıkları birleştirir. İkisi de 10. adımda 0'a ulaşır.
:::

Demek ki yalnızca özdeğerleri kullanan bir GMRES sınırı bütün matrisler için geçerli olamaz. Sınır ayrıca $\kappa(X)$ değerini ya da normallikten sapmayı gören $W(A)$ veya $\Lambda_\varepsilon(A)$ gibi bir kümeyi de kullanmalıdır. Teorem, $f_0 = \dots = f_{n - 1}$ durumuna da izin verir: GMRES, $n$. adıma kadar hiç ilerleme kaydetmeyebilir. Arioli, Pták ve Strakoš, verilen bir eğriye ve verilen özdeğerlere sahip bütün $A$, $b$ çiftlerini betimler [@arioli1998]. @sec:gmr-restart bunu yapan basit bir matris verir.

::: check chk:gmr-any-curve
1. $A \mathcal{K}_k(A, b)$ uzayını $w_1, \dots, w_k$ gerdiğinde neden $\lVert r_k \rVert = f_k$ olur?
2. $b, w_1, \dots, w_{n - 1}$ vektörleri neden bir tabandır?
3. Teorem, yalnızca özdeğerleri kullanan sınırlar hakkında ne söylüyor?
:::
