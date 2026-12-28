---
title: Ekstra özel gruplar
source: content/A15-finite-group-theory/02-p-groups/06-pgrp-extraspecial.md
source_hash: "9c1e86c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi $p^3$ olan, değişmeli olmayan gruplar, değişmeli olmayan en küçük $p$-gruplarıdır. Bu kısımda bunların kopyalarını merkezleri boyunca birbirine yapıştırıyoruz. Sonuç, doğrusal cebirin tam bir cevap verdiği bir grup ailesidir.

## Merkezî çarpımlar

::: definition def:pgrp-central-product (Merkezî çarpım) {lean="none: not in Mathlib"}
$G = HK$ ise ve $H$'nin her elemanı $K$'nin her elemanıyla değişmeliyse $G$ grubuna $H$ ve $K$ alt gruplarının **merkezî çarpım**ı (central product) denir. $H$ ve $K$, merkezlerinin mertebesi $p$ olan $p$-gruplarıysa $H \circ K$, $\varphi : Z(H) \to Z(K)$ bir izomorfizma olmak üzere, $H \times K$'nin bütün $(z, \varphi(z)^{-1})$'lerden oluşan alt gruba göre bölüm grubu olsun.
:::

Bir merkezî çarpımda $H \cap K$ grubu merkezîdir. $H \circ K$'de iki merkez, mertebesi $p$ olan bir alt grup olarak yapıştırılır, dolayısıyla $|H \circ K| = |H||K|/p$ olur. $H$ ve $K$'nin görüntüleri $H$'ye ve $K$'ye izomorftur ve $H \circ K$ bunların merkezî çarpımıdır. $p = 2$ için $\varphi$'nin yalnızca bir seçimi vardır. Aşağıdaki gruplar için de seçim, @thm:pgrp-extraspecial gereğince, önemli değildir.

::: definition def:pgrp-extraspecial (Ekstra özel grup) {lean="none: not in Mathlib"}
$|Z(P)| = p$ ise ve $P/Z(P)$, birden çok elemanı olan elemanter değişmeli bir grupsa bir $P$ $p$-grubuna **ekstra özel grup** (extraspecial group) denir.
:::

O zaman $P$ değişmeli değildir ve $1 \ne P' \le Z(P)$'dir. Demek ki $P' = Z(P)$'dir. Ayrıca $\Phi(P) = P'P^p \le Z(P)$'dir ve $P' = Z(P) = \Phi(P)$ elde ederiz. Mertebesi $p^3$ olan ve değişmeli olmayan her grup ekstra özeldir (@exr:pgrp-order-p-cubed). $H$ ve $K$ ekstra özelse $H \circ K$ de öyledir. Gerçekten, $(h, k)$'nin sınıfı yalnızca $h$ ve $k$ merkezîyse merkezîdir ve merkeze göre bölüm grubu $H/Z(H) \times K/Z(K)$'dir.

## Form olarak komütatörler ve kuvvetler

$P$ ekstra özel olsun, $z$, $Z(P)$'yi üretsin ve $\mathbb{F}_p$ üzerinde bir vektör uzayı olarak bölüm grubuna $V = P/Z(P)$ yazalım. Elemanlarını $\bar x$ olarak yazar ve toplarız.

::: lemma lem:pgrp-commutator-form (Ekstra özel bir grubun formları) {lean="none: not in Mathlib"}
$P$ ekstra özel bir $p$-grubu olsun.

1. $[x, y] = z^{\beta(\bar x, \bar y)}$ formülü $V$ üzerinde bir simplektik form $\beta$, yani her $v \ne 0$ için $\beta(v, \cdot) \ne 0$ olan alterne bir form tanımlar. Demek ki $\dim V = 2n$ çift sayıdır ve $|P| = p^{1 + 2n}$'dir.
2. $p$ tek sayıysa $x^p = z^{\lambda(\bar x)}$, $V$ üzerinde doğrusal bir $\lambda$ formu tanımlar.
3. $p = 2$ ise $x^2 = z^{q(\bar x)}$, $V$ üzerinde, $q(v + w) = q(v) + q(w) + \beta(v, w)$ olan kuadratik bir $q$ formu tanımlar.
:::

::: proof
1. $x$ ya da $y$ merkezî bir elemanla çarpılınca bir komütatör değişmez, bu yüzden $\beta$ iyi tanımlıdır. Komütatörler merkezî olduğundan @lem:pgrp-commutator-rules gereğince iki değişkeninde de toplamsaldır ve $\beta(v, v) = 0$'dır. $\beta(\bar x, \cdot) = 0$ ise $x$ merkezîdir ve $\bar x = 0$'dır. @thm:form-symplectic-basis gereğince boyut çift sayıdır.

2. ve 3. maddeler: $V$ elemanter değişmeli olduğundan $x^p$, $Z(P)$'dedir. $c \in Z(P)$ için $(xc)^p = x^p$'dir. @prop:pgrp-class-two gereğince $(xy)^p = x^py^p[y, x]^{p(p-1)/2}$'dir. Tek sayı olan $p$ için son çarpan 1'dir. $p = 2$ için $[y, x] = [x, y]$'dir.
:::

Artık grup ile form verilmiş bir uzay arasında bir sözlüğümüz vardır. İki eleman ancak ve ancak sınıfları $\beta$ için ortogonal ise birbiriyle değişmelidir. $Z(P)$'yi içeren bir alt grup ancak ve ancak görüntüsü, üzerinde $\beta$'nın sıfır olduğu bir alt uzaysa değişmelidir. @fig:pgrp-commutator-form, mertebesi 32 olan iki grubu bu biçimde gösterir.

::: figure fig:pgrp-commutator-form {fig=a15-pgrp-commutator-form width=1}
Mertebesi 32 olan iki ekstra özel grup. 15 nokta $V = \mathbb{F}_2^4$'ün sıfırdan farklı vektörleridir. İki sınıf ancak ve ancak noktaları 15 doğrudan birinin üzerindeyse birbiriyle değişmelidir; bazı doğrular yay olarak çizilmiştir. $q = 0$ ise, yani sınıfındaki iki elemanın mertebesi 2 ise bir noktanın içi doludur. Solda: $D_4 \circ D_4$; dokuz dolu nokta, altı kalın doğru üzerindedir. Sağda: $D_4 \circ Q_8$; beş dolu nokta vardır ve bunların hiçbir ikisi birbiriyle değişmeli değildir.
:::

## Her mertebe için iki grup

::: theorem thm:pgrp-extraspecial (Ekstra özel grupların sınıflandırılması) {lean="none: not in Mathlib"}
Her $p$ asalı ve her $n \ge 1$ için, izomorfizma farkıyla, mertebesi $p^{1+2n}$ olan tam olarak iki ekstra özel grup vardır. Her biri, mertebesi $p^3$ olan ve değişmeli olmayan $n$ grubun merkezî çarpımıdır.

1. $p$ tek sayıysa bir grubun üssü $p$, öbürünün üssü $p^2$'dir.
2. $p = 2$ ise bir grup, $n$ çarpanlı $D_4 \circ \dots \circ D_4$'tür ve onda $x^2 = 1$'in $2^{2n} + 2^n$ çözümü vardır. Öbürü, $n - 1$ tane $D_4$ çarpanıyla $D_4 \circ \dots \circ D_4 \circ Q_8$'dir ve onda $x^2 = 1$'in $2^{2n} - 2^n$ çözümü vardır.
:::

İki grup, teoremdeki sırayla, $p_+^{1+2n}$ ve $p_-^{1+2n}$ ile gösterilir.

::: proof
Plan, $V$'nin, üzerinde $p$. kuvvetlerin önceden belirlenen değerler aldığı simplektik bir tabanını seçmektir. Böyle değerler grubu belirler.

*Değerler grubu belirler.* $\bar x_1, \bar y_1, \dots, \bar x_n, \bar y_n$, $V$'nin simplektik bir tabanı olsun; demek ki $[x_i, y_i] = z$'dir ve bu elemanların öbür bütün ikilileri birbiriyle değişmelidir. $x_i^p = z^{a_i}$ ve $y_i^p = z^{b_i}$ olsun. $E$, üreteçleri $x_i, y_i, z$, bağıntıları bunlar, $z^p = 1$ ve $z$'nin bütün üreteçlerle değişmeli olduğunu söyleyen bağıntılar olan grup olsun. $E$'de her eleman, üsler 0 ile $p - 1$ arasında olmak üzere, $x_1^{i_1}y_1^{j_1} \cdots x_n^{i_n}y_n^{j_n}z^k$ olarak yazılabilir. Demek ki $|E| \le p^{1 + 2n}$'dir. @thm:pres-dyck gereğince $E$'den $P$ üzerine bir homomorfizma vardır ve bu bir izomorfizmadır. Demek ki $a_i, b_i$ sayıları aynı olan iki ekstra özel grup izomorftur. Ayrıca $P$, $\langle x_i, y_i \rangle$ gruplarının merkezî çarpımıdır ve bunların her birinin mertebesi $p^3$'tür ve hiçbiri değişmeli değildir.

*Tek sayı olan $p$.* $\lambda = 0$ ise bütün $a_i$ ve $b_i$'ler 0'dır ve $P$'nin üssü $p$'dir. $\lambda \ne 0$ olduğunu varsayalım. $V$'den dual uzayına giden $v \mapsto \beta(v, \cdot)$ dönüşümü birebirdir, dolayısıyla birebir örtendir ve bir $v \ne 0$ için $\lambda = \beta(v, \cdot)$ olur. $\beta(v, w) = 1$ olan bir $w$ seçin. O zaman $V$, $\langle v, w \rangle$ ile onun ortogonal uzayının direkt toplamıdır. Demek ki $v, w$ ve ortogonal uzayın simplektik bir tabanı, $V$'nin simplektik bir tabanını oluşturur. $\lambda$'nın bunun üzerindeki değerleri $\lambda(w) = 1$ ve öbürlerinin hepsi için 0'dır. Demek ki $\lambda \ne 0$ olan en çok bir grup vardır ve üssü $p^2$'dir.

İki grup da vardır. $U_3(\mathbb{F}_p)$'de kuvvet dönüşümü 0'dır, çünkü @prop:pgrp-class-two gereğince $(a, b, c)^p = 1$'dir. @eq:pgrp-modular içindeki $M_{p^3}$ grubunun üssü $p^2$'dir. Demek ki $U_3(\mathbb{F}_p) \circ \dots \circ U_3(\mathbb{F}_p)$ ve $M_{p^3} \circ U_3(\mathbb{F}_p) \circ \dots \circ U_3(\mathbb{F}_p)$ aranan iki gruptur.

*2 asalı, en çok iki grup.* $W$, tabanı $v, w$ olan ve $\beta(v, w) = 1$ olan bir düzlem olsun. O zaman $q(v + w) = q(v) + q(w) + 1$ olur. Demek ki $W$'nin sıfırdan farklı üç vektöründen ya birinin ya da üçünün birden değeri 1'dir. Birinci durumda tabanı $q(v) = q(w) = 0$ olacak biçimde seçebiliriz ve $W$'ye bir $D$-düzlemi deriz. İkinci durumda bütün değerler 1'dir ve $W$'ye bir $Q$-düzlemi deriz. Örneğin $V$, $D_4$ için bir $D$-düzlemi, $Q_8$ için bir $Q$-düzlemidir.

$V$ uzayı $n$ düzlemin ortogonal toplamıdır. Bunlardan ikisinin, tabanları $v_1, w_1$ ve $v_2, w_2$ olan $Q$-düzlemleri olduğunu varsayalım. Toplamları aynı zamanda şu iki düzlemin ortogonal toplamıdır:
$$
\langle v_1 + v_2, \ w_1 \rangle \quad \text{ve} \quad \langle v_2, \ w_1 + w_2 \rangle .
$$
Gerçekten, $\beta(v_1 + v_2, w_1 + w_2) = 1 + 1 = 0$'dır ve iki düzlem arasındaki öbür üç çarpım 0'dır. $q(v_1 + v_2) = 1 + 1 = 0$ ve $q(w_1 + w_2) = 0$'dır. Demek ki yeni düzlemlerin ikisi de $D$-düzlemidir. Bu biçimde $Q$-düzlemlerini, en çok bir tane kalana kadar ikişer ikişer değiştirebiliriz. Birinci adım gereğince en çok iki grup vardır. Bunlar teoremdeki iki çarpımdır, çünkü uzayların toplamı merkezî çarpıma karşılık gelir.

*2 asalı, sayım.* $S(V) = \sum_{v \in V} (-1)^{q(v)}$ olsun. Bir ortogonal toplam için $S(V_1 \oplus V_2) = S(V_1)S(V_2)$'dir. Bir $D$-düzlemi için $S = 3 - 1 = 2$, bir $Q$-düzlemi için $S = 1 - 3 = -2$'dir. Demek ki $Q$-düzlemi yoksa $S(V) = 2^n$, bir tane varsa $S(V) = -2^n$'dir. $q(v) = 0$ olan $v$'lerin sayısı $\frac12(2^{2n} + S(V))$'dir. Böyle her $v$, iki $x$ elemanının sınıfıdır ve ikisi için de $x^2 = 1$'dir. Demek ki çözüm sayısı $2^{2n} + S(V)$'dir. Bu sayı iki grup için farklıdır, dolayısıyla gruplar izomorf değildir.
:::

::: example ex:pgrp-central-products (Mertebe 32)
İspat, $Q_8 \circ Q_8 \cong D_4 \circ D_4$ olduğunu gösterir. İki grupta da $x^2 = 1$'in $16 + 4 = 20$ çözümü vardır, dolayısıyla mertebesi 2 olan 19, mertebesi 4 olan 12 eleman vardır. $D_4 \circ Q_8$'de $16 - 4 = 12$ çözümü vardır, dolayısıyla mertebesi 2 olan 11, mertebesi 4 olan 20 eleman vardır.

İzomorfizmayı düzlemlerden bulmak kolaydır. $i, j$, $Q_8 \circ Q_8$'in birinci çarpanını, $i', j'$ ikincisini üretsin. O zaman $(ii')^2 = i^2i'^2 = z^2 = 1$ olur. $ii'$ ve $j$ elemanları bir $D_4$ grubu üretir, $i'$ ve $jj'$ elemanları bir başkasını üretir ve iki grup birbiriyle değişmelidir.
:::

::: example ex:pgrp-pauli (Pauli matrisleri)
$X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $Y = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ olsun. O zaman $X^2 = Y^2 = 1$ ve $XY = -YX$ olur, dolayısıyla $X$ ve $Y$, merkezi $\{1, -1\}$ olan ve $D_4$'e izomorf olan bir grup üretir. Fizikte ikinci matrise $Z$ denir ve $Y$ adı $iXZ$ için kullanılır. $n$ tensör çarpanı alın ve $X_i$ ile $Y_i$, $i$ numaralı çarpanda etki etsin. Büyüklüğü $2^n$ olan bu $2n$ matris $2_+^{1+2n}$ grubunu üretir. Kuantum hesaplamada böyle matrislerin bir çarpımı, $n$ kübit üzerindeki bir hatayı betimler. İki hatanın birbiriyle değişmeli olup olmadığına $\beta$ formu karar verir.
:::

Örnek, derecesi $2^n$ olan bir temsil verir. @exr:pgrp-extraspecial-characters gereğince, mertebesi $p^{1+2n}$ olan ekstra özel bir grubun her indirgenemez karakterinin derecesi 1 ya da $p^n$'dir. Ekstra özel gruplar merkezleyen olarak da ortaya çıkar. Mertebesi 168 olan basit $\mathrm{GL}_3(2)$ grubunda, hepsi eşlenik olan 21 involüsyon vardır, dolayısıyla her birinin merkezleyeninin mertebesi 8'dir. Bu merkezleyen bir Sylow 2-alt grubudur, bu yüzden birim üst üçgensel matrislerin, $D_4$'e izomorf olan $U_3(\mathbb{F}_2)$ grubuna eşleniktir.

::: check chk:pgrp-extraspecial
1. Mertebesi $p^{1+2n}$ olan ekstra özel bir grubun değişmeli bir alt grubunun mertebesinin en çok $p^{1+n}$ olduğunu gösterin.
2. $M_{27} \circ M_{27}$, $M_{27} \circ U_3(\mathbb{F}_3)$'e izomorf mudur?
3. $2_-^{1+6}$ grubunun mertebesi 2 olan kaç elemanı vardır?
:::
