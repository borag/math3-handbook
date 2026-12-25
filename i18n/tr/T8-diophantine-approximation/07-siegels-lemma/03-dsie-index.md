---
title: İndeks
source: content/T8-diophantine-approximation/07-siegels-lemma/03-dsie-index.md
source_hash: "9ade6432"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki değişkende bir sıfırın mertebesi $x$ ile $y$'yi farklı biçimde ele almalıdır. Thue'nun ispatında $p_2/q_2$, $\alpha$'ya $p_1/q_1$'den çok daha yakındır, bu yüzden bir $y - \alpha$ çarpanı birçok $x - \alpha$ çarpanına bedeldir.

$K$, karakteristiği $0$ olan bir cisim olsun; burada $K = \mathbb{R}$ yeterlidir. $P \in K[x, y]$ ve $i, j \geq 0$ tam sayıları için şöyle tanımlayalım:
$$ \partial_{ij}P = \frac1{i!\,j!}\,\frac{\partial^{i+j}P}{\partial x^i\,\partial y^j} . $$ {#eq:dsie-divided}
Bu bir *bölünmüş türev*dir. $x^ay^b$'yi $\binom ai\binom bjx^{a-i}y^{b-j}$'ye gönderir. Bu yüzden tam sayı katsayıları korur ve onları en çok $2^{a+b}$ çarpanı kadar büyütür. $\beta = (\beta_1, \beta_2)$ noktasında Taylor formülü şudur:
$$ P = \sum_{i,j}\partial_{ij}P(\beta)\,(x - \beta_1)^i(y - \beta_2)^j . $$ {#eq:dsie-taylor}

::: definition def:dsie-index (İndeks)
$d_1, d_2 > 0$ gerçek sayılar olmak üzere $d = (d_1, d_2)$ ve $\beta \in K^2$ olsun. Bir $P \neq 0$ polinomu için, $\beta$ noktasında $1/d_1$ ve $1/d_2$ ağırlıklarıyla **polinomun indeksi** (index of a polynomial) şudur:
$$ i_{(d;\beta)}(P) = \min\Bigl\{\frac i{d_1} + \frac j{d_2} : \partial_{ij}P(\beta) \neq 0\Bigr\} . $$ {#eq:dsie-index}
$0$ polinomunun indeksi $\infty$'dur. $d$ ve $\beta$ sabitse $\operatorname{ind}P$ yazarız.
:::

Minimum vardır, çünkü $P$'nin sonlu sayıda Taylor katsayısı vardır ve bunların hepsi birden sıfır değildir. $\operatorname{ind}P = 0$ ancak ve ancak $P(\beta) \neq 0$ ise sağlanır. $d_1 = d_2 = 1$ ile indeks, sıfırın mertebesidir.

::: example ex:dsie-index (İki ağırlık)
$P = x^4 - y$ ve $\beta = (0, 0)$ olsun. Sıfırdan farklı katsayılar $(4, 0)$ ve $(0, 1)$ ikililerine aittir. $1$ ve $1$ ağırlıklarıyla indeks $\min(4, 1) = 1$ olur. $\frac14$ ve $1$ ağırlıklarıyla her iki terim de $1$ sayılır. $\frac18$ ve $1$ ağırlıklarıyla indeks $\frac12$'dir ve $x^4$'ten gelir.
:::

## Kurallar

::: proposition prop:dsie-index-rules (İndeks için kurallar) {lean="none: Mathlib has weighted orders of power series in several variables, but not this index"}
$d$ ve $\beta$ sabit olsun ve $P, Q \in K[x, y]$ olsun. $t + \infty = \infty$ kuralını kullanırız.

1. $\operatorname{ind}(P + Q) \geq \min(\operatorname{ind}P, \operatorname{ind}Q)$.
2. $\operatorname{ind}(PQ) = \operatorname{ind}P + \operatorname{ind}Q$.
3. $\operatorname{ind}(\partial_{ij}P) \geq \operatorname{ind}P - \frac i{d_1} - \frac j{d_2}$.
:::

::: proof
$\beta = (0, 0)$ alabiliriz, çünkü değişkenlerin ötelenmesi hiçbir Taylor katsayısını değiştirmez. O zaman $P = \sum a_{ij}x^iy^j$ ve $Q = \sum b_{ij}x^iy^j$ olur. $\frac i{d_1} + \frac j{d_2}$ sayısına $(i, j)$'nin ağırlığı diyelim. İkililerin toplamının ağırlığı, ağırlıkların toplamıdır. Polinomlardan biri $0$ ise üç kuralın hepsi sağlanır. Bu yüzden $P, Q \neq 0$ olsun.

(1) $P + Q$'nun bir katsayısı, ancak $P$'nin veya $Q$'nun aynı yerdeki katsayısı sıfırdan farklıysa sıfırdan farklı olabilir.

(2) $s = \operatorname{ind}P$ ve $t = \operatorname{ind}Q$ olsun. $PQ$'nun bir $e$ ikilisindeki katsayısı, $e' + e'' = e$ olan $a_{e'}b_{e''}$ çarpımlarının toplamıdır. Bu katsayı sıfırdan farklıysa çarpımlardan biri sıfırdan farklıdır ve $e$'nin ağırlığı en az $s + t$'dir. Demek ki $\operatorname{ind}(PQ) \geq s + t$.

Diğer eşitsizlik için $e_1$, ağırlığı $s$ olan ve $a_{e_1} \neq 0$ koşulunu sağlayan ikililerden birinci koordinatı en küçük olanı olsun. Bu ikili biriciktir, çünkü ağırlık ile birinci koordinat bir ikiliyi belirler. $Q$ ve $t$ için $e_2$'yi aynı yolla seçelim. $e' + e'' = e_1 + e_2$ ve $a_{e'}b_{e''} \neq 0$ olsun. $e'$ ve $e''$ ikililerinin ağırlıkları en az $s$ ve $t$'dir ve toplamları $s + t$'dir, bu yüzden bu ağırlıklar $s$ ve $t$'dir. O zaman birinci koordinatlar en az $e_1$ ve $e_2$'ninkiler kadardır ve toplamları aynıdır. Demek ki $e' = e_1$ ve $e'' = e_2$ olur ve $PQ$'nun $e_1 + e_2$'deki katsayısı $a_{e_1}b_{e_2} \neq 0$ olur.

(3) $\partial_{ij}P$'nin $(u, v)$'deki katsayısı $\binom{u+i}i\binom{v+j}ja_{u+i,v+j}$'dir. Bu katsayı sıfırdan farklıysa $(u + i, v + j)$'nin ağırlığı en az $\operatorname{ind}P$'dir. Demek ki $(u, v)$'nin ağırlığı en az $\operatorname{ind}P - \frac i{d_1} - \frac j{d_2}$'dir.
:::

Kural 1 ve 3'te kesin eşitsizlik olabilir. $d = (1, 2)$ için $x + y$ ve $-y$ polinomlarının indeksi $\frac12$'dir, toplamları $x$'in indeksi ise $1$'dir. $d = (1, 1)$ için $x + y^3$'ün indeksi $1$'dir ve $\partial_{01}(x + y^3) = 3y^2$'nin indeksi $2$'dir.

## Üçgen

Bir noktada büyük bir indeks, $P$'nin katsayıları üzerinde bir doğrusal koşullar listesidir: $\frac i{d_1} + \frac j{d_2} < t$ olan her $\partial_{ij}P(\beta)$ sıfır olmalıdır. $(i, j)$ ikililerinin düzleminde bu koşullar, köşeleri $(0, 0)$, $(td_1, 0)$ ve $(0, td_2)$ olan bir üçgeni doldurur. $P$'nin dereceleri en çok $d_1$ ve $d_2$ ise bütün ikililer, alanı $d_1d_2$ olan bir dikdörtgenin içinde yer alır. $t \leq 1$ için üçgenin alanı $\frac{t^2}2d_1d_2$'dir. Demek ki en az $t$ olan bir indeks, bütün katsayıların yaklaşık $\frac{t^2}2$ kadarlık bölümüne mal olur. @fig:dsie-newton-triangle içinde bu, $25$ ikilidir; toplam ikili sayısı $77$'dir.

::: figure fig:dsie-newton-triangle {fig=t8-dsie-newton-triangle width=0.8}
$x$'e göre derecesi en çok $10$ ve $y$'ye göre derecesi en çok $6$ olan $77$ tek terimli, $(0, 0)$ noktasında ve $d = (10, 6)$ ile. En az $\frac45$ olan bir indeks, içi boş çizilen $25$ tanesini, yani $\frac i{10} + \frac j6 < \frac45$ olanları yok eder. İçi dolu olanlar kalabilir.
:::

Thue'nun polinomu başka bir şekil kullanır. $y$'ye göre derecesi $1$'dir ve $P(x, \alpha)$'nın $\alpha$'da mertebesi $m$ olan bir sıfırı vardır. $\beta = (\alpha, \alpha)$ ve $d = (m, 1)$ alalım. O zaman şu elde edilir:
$$ P(x, y) = P_0(x) - yP_1(x) = P(x, \alpha) - (y - \alpha)P_1(x) . $$ {#eq:dsie-split}
Birinci parçanın terimleri $i \geq m$ olan $(x - \alpha)^i$ terimleridir ve ikinci parçanın her teriminde bir $y - \alpha$ çarpanı vardır. Demek ki $P$'nin $(\alpha, \alpha)$'daki indeksi en az $1$'dir. Kural 3 gereğince $\partial_{j0}P$ türevinin indeksi en az $1 - \frac jm$'dir. Bu kayıp, Thue'nun planındaki adım 3'ün bedelidir.

::: check chk:dsie-index
1. $x^2y + y^3$'ün $(0, 0)$'daki indeksini $d = (1, 1)$ için ve $d = (2, 1)$ için hesaplayın.
2. $(x - 1)^2(y - 2)^5$'in $(1, 2)$'deki ve $(1, 1)$'deki indeksi, $d = (4, 10)$ için nedir?
3. $\operatorname{ind}P \neq \operatorname{ind}Q$ olsun. Kural 1'in bir eşitlik olduğunu gösterin.
:::
