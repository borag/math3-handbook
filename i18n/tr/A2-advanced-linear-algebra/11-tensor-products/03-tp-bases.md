---
title: Tabanlar ve rank
source: content/A2-advanced-linear-algebra/11-tensor-products/03-tp-bases.md
source_hash: "3c4e5bcb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Evrensel özellik $V \otimes W$ uzayının ne yaptığını söyler, ama ne kadar büyük olduğunu söylemez. Bunu bir taban söyler.

::: theorem thm:tp-basis (Tensör çarpımının tabanı)
$e_1, \dots, e_m$, $V$ uzayının ve $f_1, \dots, f_n$, $W$ uzayının bir tabanı olsun. O zaman $mn$ tane $e_i \otimes f_j$ tensörü $V \otimes W$ uzayının bir tabanını oluşturur. Özel olarak
$$ \dim (V \otimes W) = \dim V \cdot \dim W. $$ {#eq:tp-dimension}
:::

::: proof
*Germe.* $v = \sum_i v_i e_i$ ve $w = \sum_j w_j f_j$ olsun. $\otimes$ çift doğrusal olduğundan,
$$ v \otimes w = \sum_{i=1}^{m} \sum_{j=1}^{n} v_i w_j \, e_i \otimes f_j. $$ {#eq:tp-pure-coordinates}
Yani her saf tensör $e_i \otimes f_j$ tensörlerinin bir doğrusal bileşimidir ve @prop:tp-sum-of-pure gereğince her tensör de öyledir.

*Bağımsızlık.* $\varepsilon_1, \dots, \varepsilon_m$, $V^{*}$ uzayının dual tabanı ve $\varphi_1, \dots, \varphi_n$, $W^{*}$ uzayının dual tabanı olsun (@thm:dual-basis): $\varepsilon_k(v) = v_k$ ve $\varphi_l(w) = w_l$. Her $(k, l)$ çifti için $(v, w) \mapsto \varepsilon_k(v)\varphi_l(w)$ dönüşümü çift doğrusaldır, bu yüzden $c_{kl}(v \otimes w) = v_k w_l$ olacak şekilde doğrusal bir $c_{kl} : V \otimes W \to F$ dönüşümü vardır. Özel olarak $c_{kl}(e_i \otimes f_j)$, $(i, j) = (k, l)$ iken 1, aksi hâlde 0'dır. $\sum_{i, j} t_{ij}\, e_i \otimes f_j = 0$ ise $c_{kl}$ dönüşümünü uygulayın ve $t_{kl} = 0$ bulun. Bu, her $(k, l)$ için geçerlidir.
:::

::: lean thm:tp-basis
:::

Aynı ispat, $(e_i)_{i \in I}$ ve $(f_j)_{j \in J}$ tabanlarına sahip sonsuz boyutlu uzaylar için de işler: $e_i \otimes f_j$ tensörleri $V \otimes W$ uzayının bir tabanını oluşturur. Özel olarak $F[x] \otimes F[y]$ uzayının tabanı $x^a \otimes y^b$ tensörleridir ve bu uzay, $p \otimes q \mapsto p(x)q(y)$ ile iki değişkenli polinomların $F[x, y]$ uzayına izomorftur.

## Matrisler olarak tensörler

@thm:tp-basis gereğince bir $t \in V \otimes W$ tensörünün $t = \sum_{i, j} t_{ij}\, e_i \otimes f_j$ biçiminde tek bir yazılışı vardır. $m \times n$ boyutlu $[t_{ij}]$ matrisine, $t$ tensörünün iki tabandaki katsayı matrisi diyoruz. $t \mapsto [t_{ij}]$ dönüşümü $V \otimes W$ uzayından $F^{m \times n}$ uzayına bir izomorfizmadır ve @eq:tp-pure-coordinates gereğince bir $v \otimes w$ saf tensörünü $[v_i w_j]$ matrisine, yani koordinat vektörlerinin dış çarpımına götürür.

$V = F^m$ ve $W = F^n$ için, standart tabanlarla şunu elde ederiz:
$$ F^m \otimes F^n \cong F^{m \times n}, \qquad v \otimes w \mapsto v w^{\mathsf T}. $$ {#eq:tp-matrices}
Yani umduğumuz gibi, @sec:tp-problem kısmındaki dış çarpım bir tensör çarpımıdır. $v = (1, 2, -1)$ ve $w = (2, 0, 3)$ için $v \otimes w$ tensörünün katsayı matrisi @fig:tp-opening içindeki matristir:
$$ v w^{\mathsf T} = \begin{bmatrix} 2 & 0 & 3 \\ 4 & 0 & 6 \\ -2 & 0 & -3 \end{bmatrix}. $$

Tensör yalnızca $v$ ve $w$ vektörlerine bağlıdır; matris ise tabanlara da bağlıdır. Yeni koordinatlar, tersinir $P$ ve $Q$ için $P^{-1}v$ ve $Q^{-1}w$ ise doğrusallıktan dolayı her tensörün $C$ katsayı matrisi $P^{-1} C Q^{-\mathsf T}$ olur. Tersinir matrislerle iki yandan çarpmak rankı değiştirmez ve bu, tensörler için tabana ihtiyaç duymayan bir rank tanımına götürür.

::: definition def:tp-tensor-rank (Bir tensörün rankı)
$t \in V \otimes W$ tensörünün **tensör rankı** (tensor rank), $t$ tensörünü $r$ tane saf tensörün toplamı olarak yazmaya yeten en küçük $r$ sayısıdır. Sıfır tensörünün rankı 0'dır.
:::

::: lean def:tp-tensor-rank
:::

Sıfırdan farklı saf tensörler, rankı 1 olan tensörlerdir. İki çarpanlı bir tensör için rank tanıdık bir sayıdır.

::: proposition prop:tp-rank-matrix (Tensör rankı matris rankıdır) {lean="none: this library has the tensor rank, but not its link with the rank of the coefficient matrix; the proof is long"}
$t \in V \otimes W$ tensörünün tensör rankı, herhangi bir taban çiftindeki katsayı matrisinin rankıdır.
:::

::: proof
$t = \sum_{k=1}^{r} v_k \otimes w_k$ ise katsayı matrisi, $v_k$ vektörünün koordinat vektörü $a_k$ ve $w_k$ vektörünün koordinat vektörü $b_k$ için $C = \sum_k a_k b_k^{\mathsf T}$ olur. Bu yüzden sütunları $a_1, \dots, a_r$ vektörlerinin germesinde yer alır ve $\operatorname{rank} C \le r$ olur. Tersine, sütun uzayının bir $a_1, \dots, a_r$ tabanı $C$ matrisini $r$ tane dış çarpımın $\sum_k a_k b_k^{\mathsf T}$ toplamı olarak yazar ve bu, $t$ tensörünü $r$ tane saf tensörün toplamı olarak verir. Ayrıntıları @exr:tp-rank-matrix tamamlar.
:::

Özel olarak, sıfırdan farklı bir tensör ancak ve ancak katsayı matrisinin rankı 1 ise saftır; bu da bütün $2 \times 2$ minörlerinin, yani $t_{ij} t_{kl} - t_{il} t_{kj}$ ifadelerinin sıfır olması demektir. @pit:tp-not-pure içindeki $e_1 \otimes e_1 + e_2 \otimes e_2$ tensörünün katsayı matrisi, rankı 2 olan $I$ matrisidir, dolayısıyla saf değildir.

## Uzayların tensör çarpımı için kurallar

Tensör çarpımı sayıların çarpımı gibi davranır: değişmelidir, birleşmelidir, direkt toplamlar üzerine dağılır ve birimi $F$ cismidir. Bunların her biri, tek bir doğal izomorfizma anlamında geçerlidir.

::: theorem thm:tp-isomorphisms (Değişme, birleşme, birim ve dağılma)
$U$, $V$, $V_1$, $V_2$ ve $W$, $F$ üzerinde sonlu boyutlu vektör uzayları olsun. Şu kurallarla verilen doğrusal izomorfizmalar vardır ve her biri tektir:
$$ V \otimes W \to W \otimes V, \qquad v \otimes w \mapsto w \otimes v, $$
$$ (U \otimes V) \otimes W \to U \otimes (V \otimes W), \qquad (u \otimes v) \otimes w \mapsto u \otimes (v \otimes w), $$
$$ F \otimes V \to V, \qquad c \otimes v \mapsto cv, $$
$$ (V_1 \oplus V_2) \otimes W \to (V_1 \otimes W) \oplus (V_2 \otimes W), \qquad (v_1 + v_2) \otimes w \mapsto (v_1 \otimes w, v_2 \otimes w). $$
:::

::: proof
Her dönüşüm, evrensel özellik gereğince bir çift doğrusal dönüşümden gelir; dönüşümün tekliğini de bu özellik verir. @thm:tp-basis gereğince dönüşüm bir tabanı bir tabana götürür. Birincisi için $(v, w) \mapsto w \otimes v$ çift doğrusaldır ve dönüşüm $e_i \otimes f_j$ tensörünü $f_j \otimes e_i$ tensörüne götürür. Üçüncüsünü @ex:tp-f-tensor-v örneğinde yaptık. İkincisi bir adım daha ister, çünkü $(U \otimes V) \otimes W$ uzayı $U \otimes V$ uzayından kurulur; bunu @exr:tp-associative alıştırması yapar, dördüncüsünü de @exr:tp-distributive alıştırması.
:::

::: lean thm:tp-isomorphisms
:::

Bu izomorfizmalar her boyuttaki uzaylar için de geçerlidir; ispatlar aynıdır ve tabanların yerine ters dönüşümler kullanılır [@roman2008, Bölüm 14]. İkincisi sayesinde $U \otimes V \otimes W$ ve $u \otimes v \otimes w$ ifadelerini parantezsiz yazarız.

$W = V$ olduğunda birinci izomorfizma, birim dönüşümden farklı bir $V \otimes V \to V \otimes V$ dönüşümüdür: katsayı matrislerinde bu dönüşüm devrik alma işlemidir. Bölüm 12, onun sabit bıraktığı ve işaretini değiştirdiği tensörleri inceler.

## Üç çarpan

$U \otimes V \otimes W$ uzayındaki bir tensör, tabanların büyüklükleri $m$, $n$ ve $p$ ise, $mnp$ sayıdan oluşan bir $t_{ijk}$ tablosudur: bir dikdörtgen yerine bir sayı kutusu. Rankı da aynı biçimde, toplamı $t$ olan $u \otimes v \otimes w$ saf tensörlerinin en küçük sayısı olarak tanımlanır. Kutular için yok etme yoktur ve üç yönlü bir tablonun rankı, bir matrisin rankında görülmeyen biçimlerde davranır.

Birincisi, hesaplaması zordur. Rasyonel sayılardan oluşan bir kutunun rankının en çok $r$ olup olmadığına karar vermek NP-zordur [@hastad1990]. İkincisi, rank cisme bağlı olabilir: @exr:tp-rank-r-vs-c, $\mathbb{R}$ üzerinde rankı 3, $\mathbb{C}$ üzerinde rankı 2 olan gerçek bir $2 \times 2 \times 2$ tablo verir. Üçüncüsü, rankı 2 olan tensörlerin bir limitinin rankı 3 olabilir. Şunu alın:
$$ t = e_1 \otimes e_1 \otimes e_2 + e_1 \otimes e_2 \otimes e_1 + e_2 \otimes e_1 \otimes e_1 \in F^2 \otimes F^2 \otimes F^2. $$ {#eq:tp-w-tensor}
Bu tensörün rankı hem $\mathbb{R}$ hem $\mathbb{C}$ üzerinde 3'tür [@landsberg2012, Bölüm 3]. $e_1 + \varepsilon e_2$ vektörünün küpünü üç doğrusallıkla açın:
$$ (e_1 + \varepsilon e_2)^{\otimes 3} = e_1^{\otimes 3} + \varepsilon\, t + \varepsilon^2 (e_1 \otimes e_2 \otimes e_2 + e_2 \otimes e_1 \otimes e_2 + e_2 \otimes e_2 \otimes e_1) + \varepsilon^3 e_2^{\otimes 3}, $$
burada $x^{\otimes 3} = x \otimes x \otimes x$ demektir. Yani $\frac{1}{\varepsilon}\bigl((e_1 + \varepsilon e_2)^{\otimes 3} - e_1^{\otimes 3}\bigr)$ tensörünün rankı en çok 2'dir ve $\varepsilon \to 0$ iken $t$ tensörüne yakınsar. Matrislerde bu olamaz: rankı en çok $r$ olan matrisler, boyutu $r + 1$ olan minörlerin sıfırlarıdır ve polinomların sıfırlarının limiti de bir sıfırdır. @sec:tp-rank, üç yönlü tabloların rankının hesaplama için neden önemli olduğunu gösterir.

::: check chk:tp-bases
1. $F^2 \otimes F^3 \otimes F^4$ uzayının boyutu kaçtır? $F^{2 \times 2} \otimes F^3$ uzayının boyutu kaçtır?
2. $F^2 \otimes F^2$ uzayındaki $e_1 \otimes f_1 + e_1 \otimes f_2 + e_2 \otimes f_1 + e_2 \otimes f_2$ tensörünün rankını bulun ve onu bu sayıda saf tensörle yazın.
3. @eq:tp-matrices altında, $F^2 \otimes F^2$ uzayındaki $e_1 \otimes (e_1 + e_2) - e_2 \otimes e_2$ tensörüne hangi matris karşılık gelir?
:::
