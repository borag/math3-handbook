---
title: Çözümler
source: content/A1-linear-algebra/05-dimension/solutions.md
source_hash: "27e67241"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:independence
1. Doğrusal bağımlıdırlar: $(1, 2, 3) - 2(2, 3, 4) + (3, 4, 5) = \mathbf{0}$.
2. Sütunları $(1, t)$ ve $(t, 4)$ olan matris, $1$ ve $4 - t^2$ pivotlarına indirgenir. Yani vektörler ancak ve ancak $t^2 \neq 4$ olduğunda, yani $t \neq 2$ ve $t \neq -2$ olduğunda doğrusal bağımsızdır.
3. Hayır. $x(x - 1) = x^2 - x$ olduğu için $x - x^2 + x(x - 1) = 0$ bir bağımlılıktır.
:::

::: answer chk:exchange
1. Hayır: $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ vektörleri $\mathbb{R}^3$'ü gerer, bu yüzden bağımsız bir listede en çok 3 vektör bulunur. Hayır: $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ bağımsızdır, bu yüzden geren bir listede en az 3 vektör bulunur.
2. İki vektörün gerdiği uzaydaki üç vektör bağımlıdır, çünkü $3 > 2$.
3. Evet: $\mathbf{u}_2 = 0\mathbf{u}_1 + \mathbf{e}_2 + \mathbf{e}_3$ ifadesinde $\mathbf{e}_3$'ün ağırlığı 1'dir ve $\mathbf{u}_1, \mathbf{e}_2, \mathbf{u}_2$ vektörleri $\mathbb{R}^3$'ü gerer. Hayır: $\mathbf{u}_1$'in ağırlığı 0'dır ve $\mathbf{u}_2, \mathbf{e}_2, \mathbf{e}_3$ vektörleri yalnızca $\mathbf{e}_2$ ile $\mathbf{e}_3$'ün düzlemini gerer.
:::

::: answer chk:bases
1. Hayır: $(2, 4) = 2(1, 2)$ olduğu için ikili bağımlıdır. Hayır: $\mathbb{R}^2$'nin üç vektörü bağımlıdır.
2. Denklem $x = 2y - z$ verir; serbest değişkenler $y$ ve $z$'dir. $(2, 1, 0)$ ve $(-1, 0, 1)$ temel çözümleri bir tabandır.
3. Hayır. $\mathbf{e}_k$, $k$. yerinde 1, diğer yerlerinde 0 bulunan dizi olsun. Her $n$ için $\mathbf{e}_1, \dots, \mathbf{e}_{n+1}$ dizileri bağımsızdır, bu yüzden değişim lemmasına göre hiçbir $n$ dizi uzayı germez.
:::

::: answer chk:dimension
1. Altı: $i \le j$ olan $E_{ij}$ matrisleri bir tabandır.
2. Hayır. $\mathbb{R}^4$ uzayının boyutu 4'tür ve 4'ten az vektör onu germez.
3. $W$, $x^3 = (x^3 + x) - x$ polinomunu içerir, bu yüzden $1, x, x^2, x^3$ tabanını içerir ve $W = \mathcal{P}_3$ olur.
:::

::: answer chk:coordinates
1. $(3, 3) = (2, 1) + (1, 2)$ olduğu için koordinatlar $(1, 1)$'dir.
2. $x^2 = 1 - 2(1 + x) + (1 + x)^2$ olduğu için koordinatlar $(1, -2, 1)$'dir.
3. $L_1 = -x(x - 2) = 2x - x^2$ olduğu için koordinatlar $(0, 2, -1)$'dir.
:::

::: answer chk:four-subspaces
1. Satır uzayı 3 ve sıfır uzayı $7 - 3 = 4$ boyutludur, ikisi de $\mathbb{R}^7$ içindedir. Sütun uzayı 3 ve sol sıfır uzayı $5 - 3 = 2$ boyutludur, ikisi de $\mathbb{R}^5$ içindedir.
2. Burada $R = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$ ve $r = 1$'dir. Satır uzayı: $(1, 1)$. Sıfır uzayı: $(-1, 1)$. Sütun uzayı: $(1, 1)$. Sol sıfır uzayı: $(-1, 1)$.
3. Hayır. Satır uzayının boyutu $r$, sıfır uzayının boyutu $3 - r$'dir. İkisi de ancak $r = 1$ ve $r = 2$ ise 1 olur.
:::

::: answer chk:dimension-of-sum
1. Toplamın boyutu 3 ile 5 arasındadır, bu yüzden $\dim (U \cap W) = 6 - \dim (U + W)$ değeri 1, 2 ya da 3'tür.
2. Hayır: @eq:intersection-bound uyarınca kesişimin boyutu en az $4 + 4 - 6 = 2$'dir.
3. Hayır: toplamın boyutu $2 + 3 - 0 = 5$ olurdu, bu da $\dim \mathbb{R}^4$'ten büyüktür.
:::

## Alıştırmalar

::: solution exr:independent-test
1. Bağımsızdır. Sütunları bu vektörler olan matris üç pivota indirgenir; Bölüm 7'nin tanımladığı determinantı $-2$'dir.
2. Bağımlıdır: $(1, 2, 3, 4) - 2(2, 3, 4, 5) + (3, 4, 5, 6) = \mathbf{0}$.
3. Bağımsızdır. $a(1 + x) + b(1 - x) + cx^2 = 0$ eşitliği $a + b = 0$, $a - b = 0$ ve $c = 0$ verir.
4. Bağımlıdır: birinci matris eksi ikinci matris, üçüncü matristir.
:::

::: solution exr:bases-of-subspaces
1. $x = y - 2z$. Taban $(1, 1, 0)$, $(-2, 0, 1)$; boyut 2.
2. $x_1 = -x_2$ ve $x_3 = x_4$. Taban $(-1, 1, 0, 0)$, $(0, 0, 1, 1)$; boyut 2.
3. Koşul, katsayılar üzerinde $a_0 + a_1 + a_2 + a_3 = 0$'dır; dört bilinmeyenli tek bir denklemdir. Taban $x - 1$, $x^2 - 1$, $x^3 - 1$; boyut 3.
4. Dört vektörü sütun yapan matrisin pivot sütunları 1 ve 3'tür. Taban $(1, 2, 1)$, $(1, 0, 1)$; boyut 2.
:::

::: solution exr:dimension-count
1. Yanlış: @thm:exchange uyarınca $\mathbb{R}^3$'ün 3'ten fazla vektörü bağımlıdır.
2. Yanlış: $\mathbb{R}^4$'ü geren bir listede en az 4 vektör bulunur.
3. Doğru, @cor:n-vectors-basis içindeki 2. kısım gereği.
4. Doğru, @prop:subspace-dimension gereği.
5. Yanlış: $(1, 0)$ ve $(2, 0)$ sıfırdan farklı ve bağımlıdır.
:::

::: solution exr:coordinates-r2
1. $(1, 0)$ için $(\tfrac12, \tfrac12)$, $(0, 1)$ için $(\tfrac12, -\tfrac12)$ ve $(5, 1)$ için $(3, 2)$.
2. $(1, 0)$ için $(\tfrac23, -\tfrac13)$, $(0, 1)$ için $(-\tfrac13, \tfrac23)$ ve $(5, 1)$ için $(3, -1)$.
3. $\mathbf{x} = 3(2, 1) - (1, 2) = (5, 1)$; bu, 2. kısımla uyuşur.
:::

::: solution exr:four-small
$R = \begin{bmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \end{bmatrix}$ ve $r = 1$. Satır uzayı: $(1, 2, 3)$, boyut 1. Sıfır uzayı: $(-2, 1, 0)$ ve $(-3, 0, 1)$, boyut 2. Sütun uzayı: $(1, 2)$, boyut 1. Sol sıfır uzayı: $(-2, 1)$, boyut 1. $(-2, 1, 0) \cdot (1, 2, 3)$ ve $(-3, 0, 1) \cdot (1, 2, 3)$ iç çarpımları 0'dır. $A$'nın sütunları $(1, 2)$, $(2, 4)$, $(3, 6)$'dır ve her birinin $(-2, 1)$ ile iç çarpımı 0'dır.
:::

::: solution exr:extend-small
Sütunları $(1, 2, 0, 0)$, $(0, 1, 1, 0)$, $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3, \mathbf{e}_4$ olan matrisin pivot sütunları 1, 2, 3 ve 6'dır. Yani taban $(1, 2, 0, 0)$, $(0, 1, 1, 0)$, $\mathbf{e}_1$, $\mathbf{e}_4$'tür.
:::

::: solution exr:matrices-conditions
1. $n(n + 1)/2$. $n = 3$ için: $E_{11}$, $E_{22}$, $E_{33}$, $E_{12} + E_{21}$, $E_{13} + E_{31}$, $E_{23} + E_{32}$.
2. Köşegen 0 olduğu için $n(n - 1)/2$. $n = 3$ için: $E_{12} - E_{21}$, $E_{13} - E_{31}$, $E_{23} - E_{32}$.
3. $n(n + 1)/2$. $n = 3$ için: $i \le j$ olan altı $E_{ij}$.
4. $n^2$ eleman üzerinde tek bir denklem olduğu için $n^2 - 1$. $n = 3$ için: $i \neq j$ olan altı $E_{ij}$ ile $E_{11} - E_{22}$, $E_{22} - E_{33}$.
5. $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$ ile $AJ = JA$ eşitliği $c = 0$ ve $a = d$ verir. Yani $A = aI + bE_{12}$ olur ve boyut 2'dir.
:::

::: solution exr:polynomials-conditions
$\mathcal{P}_4$ uzayının boyutu 5'tir ve her bağımsız doğrusal koşul boyutu 1 azaltır.

1. Boyut 4: $x$, $x^2$, $x^3$, $x^4$.
2. Koşul $a_1 + a_3 = 0$'dır. Boyut 4: $1$, $x^2$, $x^4$, $x^3 - x$.
3. Boyut 3: $1$, $x^2$, $x^4$.
4. Boyut 3: $x^2$, $x^3$, $x^4$.
5. Koşul $2a_0 + \tfrac23 a_2 + \tfrac25 a_4 = 0$'dır. Boyut 4: $x$, $x^3$, $3x^2 - 1$, $5x^4 - 1$.
:::

::: solution exr:coordinates-lagrange
1. $L_{-1} = \tfrac12 x(x - 1)$, $L_0 = 1 - x^2$, $L_1 = \tfrac12 x(x + 1)$.
2. Koordinatlar, $-1$, $0$, $1$ noktalarındaki değerlerdir: $[1]_{\mathcal{L}} = (1, 1, 1)$, $[x]_{\mathcal{L}} = (-1, 0, 1)$, $[x^2]_{\mathcal{L}} = (1, 0, 1)$.
3. $M = \begin{bmatrix} 0 & 1 & 0 \\ -\tfrac12 & 0 & \tfrac12 \\ \tfrac12 & -1 & \tfrac12 \end{bmatrix}$ ve $V = \begin{bmatrix} 1 & -1 & 1 \\ 1 & 0 & 0 \\ 1 & 1 & 1 \end{bmatrix}$ olur ve çarpım $I$'dır. Nedeni: $M$, Lagrange koordinatlarını tek terimlilerin koordinatlarına çevirir, $V$ ise tersini yapar. Böylece $MV$, tek terimli koordinatlarını kendilerine çevirir.
:::

::: solution exr:four-subspaces-3x4
1. $[\,A \mid I\,]$ matrisi $\left[\begin{array}{cccc|ccc} 1 & 0 & -2 & 1 & 0 & -3 & 1 \\ 0 & 1 & 1 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 & 1 & -1 \end{array}\right]$ matrisine indirgenir ve rank 2'dir.
2. Satır uzayı: $(1, 0, -2, 1)$, $(0, 1, 1, 0)$. Sıfır uzayı: $(2, -1, 1, 0)$, $(-1, 0, 0, 1)$. Sütun uzayı: $(1, 0, 1)$, $(2, 1, 3)$. Sol sıfır uzayı: $(1, 1, -1)$. Boyutlar $2 = r$, $2 = n - r$, $2 = r$ ve $1 = m - r$'dir.
3. $b_1 + b_2 - b_3 = 0$; yani $\mathbf{b}$, $N(A^{\mathsf T})$'nin $(1, 1, -1)$ tabanına ortogonaldir. $A$'nın 3. satırı, 1. satır artı 2. satırdır.
:::

::: solution exr:sum-dimension-r4
Dört vektörü sütun yapan matrisin rankı 3'tür ve sıfır uzayını $(-1, -1, 1, 0)$ gerer: $(1, 1, 0, 0) + (0, 1, 1, 0) = (1, 2, 1, 0)$. Yani $\dim (U + W) = 3$ olur ve $U \cap W$ kesişiminin tabanı $(1, 2, 1, 0)$'dır. Kontrol: $3 + 1 = 2 + 2$.
:::

::: solution exr:independent-functions
1. Bağımsızdır. $t = e^x$ ile $ae^x + be^{2x} + ce^{3x} = at + bt^2 + ct^3$ ifadesi her $t > 0$ için 0'dır. Sonsuz sayıda kökü olan bir polinom 0'dır, dolayısıyla $a = b = c = 0$.
2. Bağımsızdır. Her $x$ için $a + bx + c\lvert x \rvert = 0$ ise $x = 0$ için $a = 0$, $x = \pm 1$ için $b + c = 0$ ve $-b + c = 0$ bulunur.
3. Bağımlıdır. $\sin(x + k) = \cos k \sin x + \sin k \cos x$ olduğu için üç fonksiyon, $\sin x$ ile $\cos x$'in gerdiği uzayda yer alır ve ikisinin gerdiği uzaydaki üç vektör bağımlıdır.
4. Bağımlıdır: $\cos 2x = 2\cos^2 x - 1$.
:::

::: solution exr:three-lines
$U$, $W$, $X$, $\mathbb{R}^2$'de $\mathbf{0}$'dan geçen üç farklı doğru olsun. Herhangi ikisi yalnızca $\mathbf{0}$'da kesişir ve $U + W + X = \mathbb{R}^2$ olur. Formülün sol tarafı $\dim \mathbb{R}^2 = 2$'dir. Sağ tarafı $1 + 1 + 1 - 0 - 0 - 0 + 0 = 3$'tür.
:::

::: hint exr:dimension-of-sum-proof
İkinci kısım için: $[\,A \ B\,](\mathbf{x}, \mathbf{z}) = \mathbf{0}$ eşitliği $A\mathbf{x} = -B\mathbf{z}$ der; bu, hem $U$'nun hem $W$'nin bir vektörüdür. Sıfır uzayının iki vektörü aynı $A\mathbf{x}$ değerini veriyorsa farklarının $A\mathbf{x} = \mathbf{0}$ özelliği vardır. $A$'nın sütunları bağımsız olduğu için $\mathbf{x} = \mathbf{0}$ olur, sonra $B\mathbf{z} = \mathbf{0}$ eşitliği $\mathbf{z} = \mathbf{0}$ verir. Üçüncü kısımda @prop:coordinates-linear önermesini aynı biçimde kullanın. Lean kütüphanesi teoremi Mathlib'in `Submodule.finrank_sup_add_finrank_inf_eq` sonucundan ispatlar.
:::

::: hint exr:rank-of-sum
$(A + B)\mathbf{x} = A\mathbf{x} + B\mathbf{x}$. Sonra @prop:subspace-dimension ve @thm:dimension-of-sum teoremini kullanın: $\dim (C(A) + C(B)) \le \dim C(A) + \dim C(B)$. 3. kısım için $A = E_{11}$, $B = E_{22}$ ve $B = -A$ durumlarını deneyin.
:::

::: hint exr:sines-independent
$j, k \ge 1$ doğal sayıları için $\int_0^{\pi} \sin jx \sin kx \, dx$ integrali $j \neq k$ olduğunda 0, $j = k$ olduğunda $\pi/2$'dir. $\sum c_j \sin jx = 0$ bağımlılığını $\sin kx$ ile çarpın ve integralini alın.
:::

::: hint exr:hyperplanes
Birinci kısım için sıfırdan farklı bir satırın rankı 1'dir. Karşıt için hiperdüzlemin bir tabanını $(n - 1) \times n$ boyutlu bir matrisin satırları yapın ve sıfır uzayından sıfırdan farklı bir $\mathbf{a}$ alın. İkinci kısım için @eq:intersection-bound ve tümevarımı kullanın: bir $X$ alt uzayı bir hiperdüzlemle en az $\dim X - 1$ boyutunda kesişir.
:::

::: hint exr:oddtown
$\mathbb{F}_2$ üzerinde $\mathbf{v}_i \cdot \mathbf{v}_i$, $i$. kulübün büyüklüğüdür ve $\mathbf{v}_i \cdot \mathbf{v}_j$ ortak kısmın büyüklüğüdür; ikisi de $\mathbb{F}_2$'de alınır. Yani $\mathbf{v}_i \cdot \mathbf{v}_i = 1$ ve $i \neq j$ için $\mathbf{v}_i \cdot \mathbf{v}_j = 0$ olur. Bir bağımlılığın $\mathbf{v}_j$ ile iç çarpımını alın. Her biri tek kişilik $n$ kulüp sınıra ulaşır. Çift büyüklükteki kulüpler için kişileri ikili eşleyin ve ikililerin bütün birleşimlerini alın.
:::

::: hint exr:equal-sum-squares
Koşullar, 10 bilinmeyenli ve rankı 7 olan 8 denklemdir, bu yüzden $\dim \mathcal{M} = 3$'tür. Bir taban: bütün elemanları 1 olan matris, $\begin{bmatrix} 1 & -1 & 0 \\ -1 & 0 & 1 \\ 0 & 1 & -1 \end{bmatrix}$ ve $\begin{bmatrix} 0 & 1 & -1 \\ -1 & 0 & 1 \\ 1 & -1 & 0 \end{bmatrix}$. 4. kısım için orta satırı, orta sütunu ve iki köşegeni toplayın. Satır ve sütun toplamları eşit olan kareler, boyutu 5 olan bir uzay oluşturur.
:::
