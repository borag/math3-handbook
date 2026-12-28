---
title: Sayılar vektör olur
source: content/C7-combinatorial-optimization/11-semidefinite/02-sdpr-vectors.md
source_hash: "da660d86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İç çarpım tabloları

Üç birim vektörün iç çarpımları $v_1 \cdot v_2 = v_1 \cdot v_3 = v_2 \cdot v_3 = -\frac12$ olsun. Böyle vektörler var mıdır? Evet, düzlemde, 120 derecelik açılarla. Peki $-\frac12$ yerine $-\frac35$ ile? Var olduklarını varsayın. $s = v_1 + v_2 + v_3$ toplamının uzunluğunun karesi $s \cdot s = 3 - 6 \cdot \frac35 < 0$'dır ve bu olanaksızdır. Demek ki bir iç çarpım tablosu bir testi geçmek zorundadır: böyle hiçbir “uzunluk karesi” negatif değildir.

::: proposition prop:sdpr-gram (İç çarpım tabloları) {lean="none: Mathlib has Matrix.posSemidef_gram for part 1 in one direction; @exr:sdpr-lean-gram states it"}
$X$ gerçek simetrik bir $n \times n$ matris olsun.

1. $X$ ancak ve ancak bütün $i, j$'ler için $x_{ij} = v_i \cdot v_j$ olan bir $d$ sayısı ve $v_1, \dots, v_n \in \mathbb{R}^d$ vektörleri varsa pozitif yarı tanımlıdır.
2. $X$ pozitif yarı tanımlıysa olanaklı en küçük $d$, $X$'in rankıdır.
:::

::: proof
$x_{ij} = v_i \cdot v_j$ olsun ve $V$, sütunları $v_1, \dots, v_n$ olan $d \times n$ matris olsun. O zaman $X = V^{\mathsf T} V$'dir. Her $z \in \mathbb{R}^n$ için $z^{\mathsf T} X z = \lVert V z \rVert^2 \ge 0$ elde ederiz, dolayısıyla $X$ pozitif yarı tanımlıdır. Rankı en çok $V$'nin rankıdır ve bu da en çok $d$'dir.

Tersine, $X$, rankı $r$ olan pozitif yarı tanımlı bir matris olsun. Spektral teorem (@thm:spectral-real) gereğince $X = \sum_k \lambda_k q_k q_k^{\mathsf T}$ olan ortonormal $q_1, \dots, q_n$ özvektörleri vardır. Özdeğerler en az 0'dır ve tam olarak $r$ tanesi pozitiftir; bunlar ilk $r$ tanesi olsun. $v_i \in \mathbb{R}^r$'nin elemanları, $k = 1, \dots, r$ için $\sqrt{\lambda_k} \, q_k(i)$ olsun. O zaman $v_i \cdot v_j = \sum_{k \le r} \lambda_k q_k(i) q_k(j) = x_{ij}$'dir. Demek ki $r$ boyut yeter ve birinci kısım gereğince daha azı yetmez.
:::

Pozitif tanımlı bir matris için özvektörlerden daha hızlı bir yol vardır: $X = R^{\mathsf T} R$ [[cholesky-factorization|Cholesky ayrışımındaki]] $R$ çarpanının sütunları böyle vektörlerdir (@thm:cholesky). Bütün vektörleri birlikte döndürürsek hiçbir iç çarpım değişmez.

::: definition def:sdpr-vector-program (Vektör programı) {lean="none: Mathlib has no optimization problems over tuples of vectors"}
İç çarpımları arasındaki doğrusal denklemler ve eşitsizlikler altında, iç çarpımlarının doğrusal bir fonksiyonunu en büyük ya da en küçük yapan $v_1, \dots, v_n \in \mathbb{R}^n$ vektörlerini isteyen probleme **vektör programı** (vector program) denir:
$$ \max \sum_{i,j} c_{ij} \, v_i \cdot v_j \quad \text{kısıtlar:} \quad \sum_{i,j} a^{(k)}_{ij} \, v_i \cdot v_j \le b_k \quad \text{şunlar için: } k = 1, \dots, m , $$ {#eq:sdpr-vector-program}
burada $\le$ işaretlerinden bazıları $=$ olabilir.
:::

@prop:sdpr-gram gereğince $x_{ij} = v_i \cdot v_j$ iç çarpımları bütün pozitif yarı tanımlı matrisleri dolaşır. $n$ boyutu yeterlidir, çünkü $X$'in rankı en çok $n$'dir. Demek ki bir vektör programı, $X$ matrisi için bir yarı tanımlı programdır. Bir eşitsizlik, $b_k$'ye kalan farkı dolduran bir $s_k \ge 0$ sayısı daha gerektirir ve bu sayıları daha büyük bir matrisin köşegenine koyarız.

## En büyük kesim için program

Köşeleri $1, \dots, n$ olan ve ayrıtlarında $w_{ij}$ ağırlıkları bulunan bir çizge için program şudur:
$$ \operatorname{sdp}(G, w) = \max \sum_{ij} w_{ij} \frac{1 - v_i \cdot v_j}{2} \quad \text{kısıtlar:} \quad v_i \cdot v_i = 1 \quad \text{şunlar için: } i = 1, \dots, n . $$ {#eq:sdpr-cut-program}
Toplam, her ayrıt için bir kez olmak üzere ayrıtlar üzerindendir. En büyük değere ulaşılır. $X$ cinsinden olurlu küme, $x_{ii} = 1$ ve bütün $\lvert x_{ij} \rvert \le 1$ olan matrislerin bir kümesidir. Bu küme sınırlıdır ve $z^{\mathsf T} X z \ge 0$ koşulları kapalı olduğundan kapalıdır. Demek ki sürekli olan amaç fonksiyonunun bir en büyük değeri vardır (@thm:extreme-value-rn).

Ağırlıklı $L$ Laplace matrisi programı kısaltır. Köşegeninde $d_i = \sum_j w_{ij}$ *ağırlıklı derecesi*, dışında $-w_{ij}$ vardır; burada $ij$ bir ayrıt değilse $w_{ij} = 0$'dır. Kareleri açarsak şunu görürüz:
$$ \sum_{ij} w_{ij} \frac{1 - v_i \cdot v_j}{2} = \frac14 \sum_{ij} w_{ij} \lVert v_i - v_j \rVert^2 = \frac14 \sum_{i,j = 1}^{n} l_{ij} \, v_i \cdot v_j = \frac14 \langle L, X \rangle . $$ {#eq:sdpr-laplacian}
İlk iki toplam ayrıtlar üzerinden, üçüncüsü bütün indis ikilileri üzerindendir.

$n = 3$ için $X$ matrisinin yalnızca üç serbest sayısı vardır: $x_{12}$, $x_{13}$ ve $x_{23}$. Demek ki bütün olurlu matrisleri uzayda bir cisim olarak çizebiliriz, bkz. @fig:sdpr-elliptope.

::: figure fig:sdpr-elliptope {fig=c7-sdpr-elliptope width=0.72}
Köşegeninde birler olan pozitif yarı tanımlı $3 \times 3$ matrislerin cismi, $x_{12}$, $x_{13}$, $x_{23}$ koordinatlarında. İşaretli dört nokta, üç köşenin bölmelerinin matrisleridir; örneğin üçü de birlikteyse $(1, 1, 1)$. Bunlar cismin köşeleridir ve aralarındaki altı doğru parçası cismin yüzeyi üzerindedir. Yüzeyin eğri parçasında sonsuz sayıda başka köşe vardır.
:::

Bu cisim üzerinde doğrusal bir fonksiyon en büyük değerini yüzeyde alır. Bu değere yalnızca eğri parçadaki noktalar ulaşıyorsa sınır her kesimden büyüktür.

::: example ex:sdpr-triangle (Üçgen)
Üç köşe var ve bütün ağırlıklar 1. Bütün birim vektörler için $0 \le \lVert v_1 + v_2 + v_3 \rVert^2 = 3 + 2 (v_1 \cdot v_2 + v_1 \cdot v_3 + v_2 \cdot v_3)$'tür. Demek ki üç iç çarpımın toplamı en az $-\frac32$, programın değeri de en çok $\frac12 (3 + \frac32) = \frac94$'tür. Aralarında 120 derecelik açılar olan vektörler ona ulaşır. En büyük kesimin 2 ayrıtı vardır, dolayısıyla oran $\frac89$'dur.
:::

## Dual program

Üçgen için ispat bir kareler toplamıydı. Dual program bu türden en iyi ispatı arar. $y_1, \dots, y_n$ sayıları için $\operatorname{Diag}(y)$, köşegeninde bu sayılar, dışında sıfırlar olan matris olsun. @eq:sdpr-cut-program programının duali şudur:
$$ \min \sum_{i=1}^{n} y_i \quad \text{kısıtlar:} \quad \operatorname{Diag}(y) - \tfrac14 L \succeq 0 . $$ {#eq:sdpr-cut-dual}

::: proposition prop:sdpr-cut-duality (En büyük kesim için iki program) {lean="none: Mathlib has no duality for semidefinite programs"}
$w$, bir çizgenin ayrıtlarında gerçek sayı olan ağırlıklar olsun.

1. $y$, @eq:sdpr-cut-dual için olurluysa $\operatorname{opt} \le \operatorname{sdp}(G, w) \le \sum_i y_i$'dir.
2. İki programın da kesin olurlu noktaları vardır. İkisinin de optimal çözümleri vardır ve değerleri eşittir.
3. $v_1, \dots, v_n$ ve $y$ optimalse $y_i = \frac14 \bigl( d_i + \lVert s_i \rVert \bigr)$'dir; burada $s_i = \sum_j w_{ij} v_j$, komşuların vektörlerinin ağırlıklı toplamıdır.
:::

::: proof
*Madde 1.* Bir kesimin $x_i = \pm 1$ işaretleri tek boyutta birim vektörlerdir, dolayısıyla $\operatorname{opt} \le \operatorname{sdp}(G, w)$'dir. $M = \operatorname{Diag}(y) - \frac14 L$ olsun ve $v_1, \dots, v_n$, elemanları $v_i(k)$ olan birim vektörler olsun. O zaman
$$ \sum_i y_i - \frac14 \sum_{i,j} l_{ij} \, v_i \cdot v_j = \sum_{i,j} m_{ij} \, v_i \cdot v_j = \sum_{k} \sum_{i,j} m_{ij} \, v_i(k) v_j(k) \ge 0 , $$ {#eq:sdpr-weak}
çünkü içteki her toplam, $M$'nin kuadratik formunun bir vektördeki değeridir.

*Madde 2.* $X = I$ matrisi pozitif tanımlıdır ve köşegeninde birler vardır: bütün vektörler birbirine ortogonaldir. Dualde bütün $y_i$'ler, $\frac14 \lambda_{\max}(L)$'den büyük aynı sayıya eşit olsun. O zaman $M$'nin özdeğerleri pozitiftir. Gerisi @thm:ipm-sdp-duality teoremidir; orada bizim maksimumumuz, $-\frac14 L$ matrisiyle minimumdur.

*Madde 3.* Şimdi @eq:sdpr-weak eşitliğinin sol yanı 0'dır. Demek ki her $k$ için $(v_1(k), \dots, v_n(k))$ vektörünün $M \succeq 0$'ın kuadratik formundaki değeri 0'dır ve buna göre $M$ onu 0'a gönderir. Bu denklemlerin $i$ satırı $(y_i - \frac14 d_i) v_i + \frac14 s_i = 0$ der. $y_i - \frac14 d_i$ sayısı $M$'nin bir köşegen elemanıdır, dolayısıyla en az 0'dır. Uzunlukları almak $y_i - \frac14 d_i = \frac14 \lVert s_i \rVert$ verir.
:::

Üçüncü maddenin bir resmi vardır. Optimal bir çözümde her vektör, bu toplam 0 değilse, komşularının ağırlıklı toplamının tam karşıt yönünü gösterir. Kısım 11.9 bundan bir çözücü ve bir sertifika kurar.

Üçgen için $d_i = 2$'dir ve $s_i = v_j + v_k = -v_i$'nin uzunluğu 1'dir. Demek ki üç köşenin hepsi için $y_i = \frac34$'tür ve toplam $\frac94$'tür.

::: check chk:sdpr-vectors
1. Köşegene 1, 1, 1 sayılarını ve $x_{12} = 1$, $x_{13} = 0$ yazın. Hangi $x_{23}$ sayıları bir iç çarpım tablosu verir?
2. Bir çizgenin, ağırlığı 5 olan tek bir ayrıtı var. Programın ve dualinin birer optimal çözümünü verin.
3. “Birim vektörler için, $i \neq j$ olan $\lVert v_i - v_j \rVert^2$ sayılarının en küçüğünü maksimize edin” bir vektör programı mıdır? Yeni bir bilinmeyen sayıya ihtiyacınız varsa onu nasıl yazdığınızı söyleyin.
4. @eq:sdpr-cut-program programına $v_1 \cdot v_2 = 1$ koşulunu ekleyin. Bu, kesim için ne anlama gelir?
:::
