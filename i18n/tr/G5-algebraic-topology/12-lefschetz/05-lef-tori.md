---
title: "Simitlerin dönüşümleri"
source: content/G5-algebraic-topology/12-lefschetz/05-lef-tori.md
source_hash: "bedceec2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir simit üzerinde teorem bir sabit nokta bulmaktan fazlasını yapar. Doğrusal dönüşümler için hepsini sayar ve $L(f) \neq 0$ olduğunda bu sayı $|L(f)|$'dir.

## Simidin doğrusal dönüşümleri

$T^n = \mathbb{R}^n / \mathbb{Z}^n$ ve $A$, $n \times n$ bir tam sayı matrisi olsun. $A \mathbb{Z}^n \subseteq \mathbb{Z}^n$ olduğundan $\mathbb{R}^n$'nin $x \mapsto A x$ dönüşümü şu dönüşümü indükler:
$$ f_A \colon T^n \to T^n , \qquad f_A(x + \mathbb{Z}^n) = A x + \mathbb{Z}^n . $$
$n = 1$ için bu, $A = (d)$ ile $z \mapsto z^d$'dir. $\det A = \pm 1$ iken $f_A$ dönüşümü bir homeomorfizmadır, çünkü o zaman $A^{-1}$ bir tam sayı matrisidir.

$0 \le t \le 1$ için $t \mapsto t e_j$ ilmeği, $T^n$'nin $j$-inci çemberidir. Görüntüsü olan $t \mapsto t A e_j$, $0$'dan $A e_j$ sütununa giden yola yükselir, dolayısıyla $\sum_i a_{ij} e_i$'nin ilmeğine homotoptur. Buradan $f_*$, $\pi_1(T^n) \cong \mathbb{Z}^n$ üzerinde, @thm:shom-hurewicz gereğince de $H_1(T^n) \cong \mathbb{Z}^n$ üzerinde $A$ matrisidir.

::: theorem thm:lef-torus (Simitlerin doğrusal dönüşümlerinin sabit noktaları) {lean="none: the proof needs the homology of the torus, which this library has not stated yet"}
$A$, $n \times n$ bir tam sayı matrisi olsun.

1. $L(f_A) = \det(I - A)$'dır.
2. $\det(I - A) \neq 0$ ise $f_A$'nın tam olarak $|\det(I - A)|$ sabit noktası vardır; bunlar $(A - I) x \in \mathbb{Z}^n$ olan $x + \mathbb{Z}^n$ noktalarıdır.
:::

::: proof
Madde 1. $\alpha_1, \ldots, \alpha_n$, $H^1(T^n)$'nin, @prop:cup-tn önermesindeki gibi, çemberlere dual olan tabanı olsun. @prop:coh-free-case gereğince $H^1$ üzerindeki $f^*$, $f_*$'ın devriğidir, dolayısıyla $f^* \alpha_i = \sum_j a_{ij} \alpha_j$'dir. $S = \{ i_1 < \cdots < i_k \}$ için $f^* \alpha_S = f^* \alpha_{i_1} \cdots f^* \alpha_{i_k}$ çarpımını $\alpha_j^2 = 0$ ve $\alpha_j \alpha_l = - \alpha_l \alpha_j$ kurallarıyla açın. $\alpha_S$'nin katsayısı, $S$'nin sıralamaları üzerinden alterne toplamdır; bu, $S$'deki satırlar ve sütunlar üzerindeki $\det A_{S S}$ minörüdür. Demek ki $\operatorname{tr} f^*|_{H^k} = \sum_{|S| = k} \det A_{S S}$'dir. Yine @prop:coh-free-case gereğince $H_k$ üzerindeki $f_*$'ın izi aynıdır, dolayısıyla
$$ L(f_A) = \sum_{S \subseteq \{ 1, \ldots, n \}} (-1)^{|S|} \det A_{S S} . $$
$I - A$'nın $j$-inci sütunu $e_j - A e_j$'dir. Determinant her sütuna göre doğrusaldır, dolayısıyla $\det(I - A)$, $- A e_j$'yi aldığımız sütunların $S$ kümeleri üzerinden bir toplamdır. O terimde, $j \notin S$ olan $e_j$ sütunları boyunca açılım geriye $(-1)^{|S|} \det A_{S S}$ bırakır. Demek ki iki toplam aynıdır.

Madde 2. Bir $x + \mathbb{Z}^n$ noktası, $A x - x \in \mathbb{Z}^n$ olduğunda sabittir. $\det B = \pm \det(I - A) \neq 0$ olan $B = A - I$'yı alın. $x \mapsto B x$ dönüşümü, sabit noktaların kümesi olan $B^{-1} \mathbb{Z}^n / \mathbb{Z}^n$'den $\mathbb{Z}^n / B \mathbb{Z}^n$ üzerine birebir örten bir dönüşümdür. @thm:fab-smith gereğince, $P$ ve $Q$ unimodüler ve $D$, elemanları $d_1, \ldots, d_n$ olan köşegen bir matris olmak üzere, $B = P D Q$'dur. Demek ki $\mathbb{Z}^n / B \mathbb{Z}^n \cong \mathbb{Z}^n / D \mathbb{Z}^n$'dir ve bunun $|d_1 \cdots d_n| = |\det B|$ elemanı vardır.
:::

$f_A$, her sabit noktada, $\mathbb{R}^n$'nin bir sabit noktasının yakınındaki $A$ doğrusal dönüşümü gibi görünür. Hepsi aynı işaretle, $\det(I - A)$'nın işaretiyle sayılır, dolayısıyla sabit noktaların sayısı $|L(f_A)|$'dır. Genel bir dönüşüm için sabit noktalar işaretlerle, yani sabit nokta indeksleriyle gelir ve bunların toplamı $L(f)$'dir. İndeksi burada tanımlamıyoruz.

## Kedi dönüşümü

Şunu alın:
$$ A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \qquad \det A = 1 , \qquad \operatorname{tr} A = 3 . $$ {#eq:lef-cat-matrix}
$f_A$ dönüşümü $T^2$'nin bir homeomorfizmasıdır. Birim kareyi $\lambda = \frac{3 + \sqrt{5}}{2}$ özdeğerinin özvektörü boyunca uzatır ve öteki özvektör boyunca kısaltır, sonra keser ve parçaları kareye geri koyar (@fig:lef-cat-map).

::: figure fig:lef-cat-map {fig=g5-lef-cat-map width=0.95}
(a) Birim karenin $A$ altındaki görüntüsü, yani köşeleri $0$, $(2, 1)$, $(3, 2)$, $(1, 1)$ olan paralelkenar. (b) $\mathbb{Z}^2$'nin doğruları boyunca kesilmiş paralelkenar ve tam sayı vektörleriyle birim kareye geri taşınmış parçaları. $\det A = 1$ olduğundan kareyi bir kez doldururlar.
:::

::: proposition prop:lef-cat-map (Kedi dönüşümü) {lean="none: the proof needs the homology of the torus, which this library has not stated yet"}
@eq:lef-cat-matrix ile verilen $A$ matrisi için $L(f_A) = -1$'dir ve $0$, $f_A$'nın tek sabit noktasıdır. $f_{A^2}$ dönüşümünün $5$ sabit noktası vardır; bunlar, $\mathbb{Z}^2$ modülünde, $k = 0, \ldots, 4$ için $\frac{k}{5}(1, 2)$ noktalarıdır.
:::

::: proof
$\det(I - A) = (1 - 2)(1 - 1) - (-1)(-1) = -1$'dir. Demek ki @thm:lef-torus $L(f_A) = -1$ ve bir sabit nokta verir; bu nokta $0$'dır. Sonra, $A^2 = \begin{pmatrix} 5 & 3 \\ 3 & 2 \end{pmatrix}$ ve $\det(I - A^2) = (-4)(-1) - 9 = -5$'tir. Demek ki $f_{A^2}$'nin $5$ sabit noktası vardır. $x = \frac{1}{5}(1, 2)$ için $(A^2 - I) x = \frac{1}{5}(4 + 6, 3 + 2) = (2, 1) \in \mathbb{Z}^2$'dir. Demek ki $x$'in $5$ tane katı sabittir ve bunlar $\mathbb{Z}^2$ modülünde farklıdır.
:::

$k \neq 0$ olan dört noktayı $f_A$ sabit bırakmaz. $A x = \frac{1}{5}(4, 3) \equiv 4 x$ olduğundan $f_A$ dönüşümü $k$'yi, $5$ modülünde, $4 \equiv -1$ ile çarpar. Demek ki $k = 1$ ile $k = 4$'ün ve $k = 2$ ile $k = 3$'ün yerlerini değiştirir: periyodu $2$ olan iki yörünge (@fig:lef-periodic). `examples/G5/lefschetz/lefschetz.go` dosyasındaki `TorusFixed` fonksiyonu herhangi bir $A$ için $f_A$'nın sabit noktalarını listeler, `TorusCount` ise $|\det(I - A)|$'yı döndürür.

::: figure fig:lef-periodic {fig=g5-lef-periodic width=0.5}
$f_{A^2}$'nin birim kare üzerindeki $5$ sabit noktası, yani $\mathbb{Z}^2$ modülünde $\frac{k}{5}(1, 2)$ noktaları, her biri $k$ ile etiketlenmiş olarak. $0$ noktasını $f_A$ sabit bırakır ve oklar, periyodu $2$ olan iki yörüngeyi, $\{ \frac{1}{5}(1, 2), \frac{1}{5}(4, 3) \}$ ve $\{ \frac{1}{5}(2, 4), \frac{1}{5}(3, 1) \}$'i gösterir.
:::

::: algorithm alg:lef-torus (Simidin bir doğrusal dönüşümünün sabit noktaları)
1. girdi: $D = \det(I - A) \neq 0$ olan $n \times n$ bir $A$ tam sayı matrisi
2. @thm:lef-torus teoreminin verdiği $|D|$ sayısını döndürün
3. noktaları listelemek için, ek matris formülü gereğince $D (A - I)^{-1}$'in bir tam sayı matrisi olduğuna, dolayısıyla her $x$ sabit noktası için $|D| x \in \mathbb{Z}^n$ olduğuna dikkat edin
4. $n = 2$ için: her $i \in \{ 0, \ldots, |D| - 1 \}$ için, $|D|$ modülünde $(A - I) (i, j) \equiv 0$ olan iki denkliği $j$'ye göre çözün ve $\frac{1}{|D|}(i, j)$ noktalarını listeleyin
:::

Adım 4, her $i$ için, $b$, $A - I$'nın sağ üst elemanı olmak üzere, $|D|$ modülünde bir $b j \equiv c$ denkliğini çözer. Bunun en çok $\gcd(b, D)$ çözümü vardır. Demek ki bu adım yaklaşık $|D| \gcd(b, D)$ işlem adımı alır: $b$, $D$ ile aralarında asal olduğunda bu sayı $|D|$'dir, $|D|$ sayısı $b$'yi böldüğünde ise $|D|^2$'ye varabilir. Kedi dönüşümünün $f_{A^n}$ dönüşümleri için $|\det(I - A^n)|$ sayıları $n = 1, \ldots, 5$ için $1$, $5$, $16$, $45$, $121$'dir ve Go testleri bunları listelerle karşılaştırarak kontrol eder.

## Nielsen sayısı

Teorem yalnızca $L(f) \neq 0$ olduğunda bir alt sınır verir, o zaman da yalnızca $1$ sınırını verir. Nielsen daha keskin bir $N(f)$ sayısı, $f$'nin **Nielsen sayısı**nı (Nielsen number) tanımladı. $f$'nin sabit noktalarını sınıflara ayırdı: iki sabit nokta, aralarındaki bir yol, uçları sabit tutularak, $f$ altındaki görüntüsüne homotop olduğunda aynı sınıftadır. Her sınıfın bir indeksi vardır ve $N(f)$, indeksi sıfırdan farklı olan sınıfları sayar. Nielsen sayısı bir homotopi değişmezidir ve $f$'ye homotop olan her dönüşümün en az $N(f)$ sabit noktası vardır. Simitlerin $\det(I - A) \neq 0$ olan doğrusal dönüşümleri için her sabit nokta tek başına bir sınıftır ve $N(f_A) = |\det(I - A)|$'dır. Demek ki $f_A$'ya homotop hiçbir dönüşümün sabit noktalarının sayısı $f_A$'nınkinden az değildir. Bu olguları ispatlamıyoruz.

::: check chk:lef-tori
1. $T^2$ üzerinde $A = -I$ için $L(f_A)$'yı hesaplayın ve sabit noktaları listeleyin.
2. $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ için $L(f_A) = 0$ olduğunu gösterin ve $f_A$'nın sabit noktalarını bulun.
3. $2 \times 2$ matrisler için $\det(I - A) = 1 - \operatorname{tr} A + \det A$ formülünü kontrol edin ve onu @eq:lef-cat-matrix ile verilen matrisin $A^2$ karesi için kullanın.
:::
