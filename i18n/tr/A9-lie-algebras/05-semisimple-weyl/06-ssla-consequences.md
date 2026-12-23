---
title: "Sonuçlar"
source: content/A9-lie-algebras/05-semisimple-weyl/06-ssla-consequences.md
source_hash: "d1eebc9e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Weyl teoremini $\mathfrak{gl}(V)$'ye ve bir türetmeden kurulan bir modüle uygularız.

## Bir matrisin parçaları $L$'nin içindedir

::: proposition prop:ssla-parts-in-l (Bir matrisin parçaları $L$'nin içindedir) {lean="none: needs the abstract Jordan decomposition, which Mathlib does not have"}
$V$, $\mathbb{C}$ üzerinde sonlu boyutlu bir uzay ve $L \subseteq \mathfrak{gl}(V)$ yarı basit bir alt cebir olsun. $x \in L$'nin $V$ üzerinde bir operatör olarak Jordan-Chevalley ayrışımı $x = s + n$ olsun. O zaman $s, n \in L$'dir. Demek ki $x_s = s$ ve $x_n = n$'dir.
:::

::: proof
$M$, iki özelliği taşıyan bütün $y \in \mathfrak{gl}(V)$'lerin uzayı olsun:

1. $[y, L] \subseteq L$;
2. $V$'nin her $W$ $L$-alt modülü için $yW \subseteq W$ ve $\operatorname{tr}(y|_W) = 0$.

Birincisi, $L \subseteq M$'dir. $y \in L$ için yalnızca iz bir ispat gerektirir. İz $0$'dır, çünkü $L = [L, L]$'dir (@cor:kill-ideals) ve bir komütatörün $W$ üzerindeki izi $0$'dır.

İkincisi, $s, n \in M$'dir. @eq:ssla-ad-parts gereğince $\operatorname{ad} s$ ve $\operatorname{ad} n$, $\operatorname{ad} x$'in $\mathfrak{gl}(V)$ üzerindeki parçalarıdır. Demek ki $\operatorname{ad} x$'in polinomlarıdır ve $L$'yi $L$'nin içine götürürler. Ayrıca $s$ ve $n$, $x$'in polinomlarıdır, dolayısıyla her $W$'yi $W$'nin içine götürürler. $n|_W$ operatörü nilpotenttir ve izi $0$'dır. Demek ki $\operatorname{tr}(s|_W) = \operatorname{tr}(x|_W) - \operatorname{tr}(n|_W) = 0$'dır.

Üçüncüsü, $M = L$'dir. 1. özellik $[L, M] \subseteq L \subseteq M$ verir, dolayısıyla $M$, parantez altında bir $L$-modülüdür ve $L$ bir alt modüldür. @thm:ssla-weyl gereğince, bir $N$ alt modülüyle $M = L \oplus N$'dir. O zaman $[L, N] \subseteq L \cap N = 0$'dır. $y \in N$ olsun ve $W$, $V$'nin indirgenemez bir alt modülü olsun. $y|_W$ operatörü $L$ ile değişmelidir. $y|_W$'nin bir özuzayı bir alt modüldür, dolayısıyla $y|_W$ bir sayıdır. İzi $0$'dır, dolayısıyla $y|_W = 0$'dır. @thm:ssla-weyl gereğince $V$, indirgenemez alt modüllerin bir toplamıdır. Demek ki $y = 0$, $N = 0$ ve $M = L$'dir.

Böylece $s$ ve $n$, $L$'nin içindedir. @eq:ssla-ad-parts eşitliğinden sonraki açıklama gereğince bunlar $x_s$ ve $x_n$'dir.
:::

Önerme başka cebirler için geçerli olmayabilir. @ex:ssla-line-types örneğinde $I + E_{12}$'nin gerdiği doğru, $I$ ve $E_{12}$ parçalarını içermez.

## Temsiller ayrışımı korur

::: theorem thm:ssla-preserve-jordan (Temsiller parçaları korur) {lean="none: needs the abstract Jordan decomposition and Weyl's theorem, which Mathlib does not have"}
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri ve $\varphi : L \to \mathfrak{gl}(V)$ sonlu boyutlu bir temsil olsun. Her $x \in L$ için $\varphi(x)$ operatörünün köşegenleştirilebilir parçası $\varphi(x_s)$, nilpotent parçası $\varphi(x_n)$'dir.
:::

::: proof
$L' = \varphi(L)$ olsun. $L' = 0$ ise bütün operatörler $0$'dır. $L' \neq 0$ olsun. O zaman $L' \cong L/\ker \varphi$ yarı basittir (@cor:kill-ideals).

Önce $\varphi(x) = \varphi(x_s) + \varphi(x_n)$'nin $L'$'deki soyut Jordan ayrışımı olduğunu gösterelim. $y, z \in L$ için $\operatorname{ad} \varphi(y)(\varphi(z)) = \varphi([y, z])$'dir. Demek ki $\varphi$, $\operatorname{ad} x_s$'nin bir özvektörünü $0$'a ya da $\operatorname{ad} \varphi(x_s)$'nin $L'$ üzerindeki bir özvektörüne taşır. $\operatorname{ad} x_s$'nin özvektörleri $L$'yi gerer, dolayısıyla görüntüleri $L'$'yü gerer ve $\operatorname{ad} \varphi(x_s)$, $L'$ üzerinde köşegenleştirilebilirdir. Aynı biçimde $(\operatorname{ad} x_n)^k = 0$, $L'$ üzerinde $(\operatorname{ad} \varphi(x_n))^k = 0$ verir. Ayrıca $[\varphi(x_s), \varphi(x_n)] = \varphi([x_s, x_n]) = 0$'dır. @thm:ssla-abstract-jordan teoremindeki teklik iddiayı ispatlar.

$L' \subseteq \mathfrak{gl}(V)$ için @prop:ssla-parts-in-l gereğince $\varphi(x)$'in soyut parçaları, onun $V$ üzerinde bir operatör olarak parçalarıdır.
:::

Demek ki bölümün birinci sorusunun cevabı evettir. Bir [[semisimple-element-lie|yarı basit eleman]] sonlu boyutlu her modül üzerinde köşegenleştirilebilir bir operatörle, ad-nilpotent bir eleman nilpotent bir operatörle etki eder. $x$'in türünü, $\mathfrak{sl}_n$ için $\mathbb{C}^n$ gibi, herhangi bir sadık modül üzerinde test edebiliriz.

::: corollary cor:ssla-integer-eigenvalues (Tam sayı özdeğerler) {lean="none: needs Weyl's theorem and the modules of sl2, which Mathlib does not have"}
$L$, $\mathbb{C}$ üzerinde, $[h, e] = 2e$, $[h, f] = -2f$ ve $[e, f] = h$ olan $e, h, f$ elemanları bulunan bir Lie cebiri olsun. Sonlu boyutlu her $V$ $L$-modülü üzerinde $h$ köşegenleştirilebilirdir ve özdeğerleri tam sayıdır. $a$ ve $-a$ özdeğerlerinin özuzaylarının boyutları aynıdır.
:::

::: proof
Üç eleman bir $\mathfrak{sl}_2(\mathbb{C}) \to L$ homomorfizması tanımlar, dolayısıyla $V$ bir $\mathfrak{sl}_2$-modülüdür. @thm:ssla-weyl gereğince indirgenemez modüllerin bir direkt toplamıdır ve @thm:sltw-classification gereğince bunların her biri bir $V(m)$'dir. $V(m)$ üzerinde $h$ elemanı köşegendir ve özdeğerleri, her biri bir kez olmak üzere, $m, m - 2, \dots, -m$'dir.
:::

## Whitehead lemması

$L$'nin bir türetmesi, $\delta([x, y]) = [x, \delta(y)] - [y, \delta(x)]$ olan bir $\delta : L \to L$ doğrusal dönüşümüdür. Bu biçimde ikinci $L$'nin yerine herhangi bir modül koyabiliriz.

::: proposition prop:ssla-whitehead (Whitehead'in birinci lemması) {lean="none: Mathlib has no Lie algebra cohomology in degree one with the Casimir element"}
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri ve $V$ sonlu boyutlu bir $L$-modülü olsun. $\delta : L \to V$, şu eşitliği sağlayan bir doğrusal dönüşüm olsun:
$$ \delta([x, y]) = x\delta(y) - y\delta(x) \quad \text{şu elemanların her biri için: } x, y \in L . $$ {#eq:ssla-cocycle}
O zaman öyle bir $v \in V$ vektörü vardır ki bütün $x \in L$ için $\delta(x) = xv$ olur.
:::

::: proof
$E = V \oplus \mathbb{C}$ uzayı üzerinde $x \in L$ şöyle etki etsin:
$$ x(u, t) = (xu + t\delta(x), 0) . $$
Bu bir modüldür: $x(y(u, t)) - y(x(u, t))$, $([x, y]u + t(x\delta(y) - y\delta(x)), 0)$'dır ve @eq:ssla-cocycle gereğince bu, $[x, y](u, t)$'dir. $V \oplus 0$ uzayı, koboyutu $1$ olan bir alt modüldür. @lem:ssla-codim-one gereğince aşikâr bir tümleyeni vardır. Bu, taban vektörü $(u, 1)$ olan bir doğrudur. Her $x$ için $0 = x(u, 1) = (xu + \delta(x), 0)$ elde ederiz. Demek ki $\delta(x) = -xu$'dur ve $v = -u$ aradığımız vektördür.
:::

@eq:ssla-cocycle eşitliğini sağlayan bir doğrusal dönüşüme $L$'den $V$'ye bir türetme, $x \mapsto xv$'ye ise iç türetme denir (@fig:ssla-whitehead). $V = L$ için önerme @thm:kill-derivations-inner teoremidir.

::: figure fig:ssla-whitehead {fig=a9-ssla-whitehead width=0.8}
$\mathfrak{sl}_2$'den $V(1)$'e, $\delta(e) = v_0$, $\delta(h) = -v_1$ ve $\delta(f) = 0$ olan bir $\delta$ türetmesi. Tek bir vektör üç değeri de verir: $\delta(x) = xv_1$. Önerme her türetmenin bu biçimde olduğunu söyler.
:::

::: example ex:ssla-whitehead (İç türetme olmayan bir türetme)
$L = \mathbb{C}x$ cebiri $1$ boyutlu, $V = \mathbb{C}$ aşikâr modül ve $\delta(x) = 1$ olsun. O zaman iki taraf da $0$ olduğundan @eq:ssla-cocycle geçerlidir. Ama her $v \in V$ için $xv = 0$'dır, dolayısıyla $\delta$ iç türetme değildir. İspattaki $E$ modülü, $x$'in $E_{12}$ ile etki ettiği $\mathbb{C}^2$'dir, yani @ex:ssla-line-types örneğinin ikinci modülüdür.
:::

## İzotipik bileşenler

@thm:ssla-weyl gereğince $\mathfrak{sl}_2$'nin $\mathbb{C}$ üzerindeki bir $V$ modülü, $V(m)$ modüllerinin bir direkt toplamıdır. $n_m$, $V(m)$'ye izomorf olan toplam terimlerinin sayısı olsun. $a \in \mathbb{Z}$ için $V_a$, $h$'nin $a$ için özuzayı olsun. $m \ge 0$ iken $m$, ancak ve ancak $l \ge m$ ve $l - m$ çift sayı ise $V(l)$ toplam teriminin bir özdeğeridir. Demek ki $m$'yi özdeğer olarak alan ama $m + 2$'yi almayan toplam terimleri $V(m)$'lerdir ve
$$ n_m = \dim V_m - \dim V_{m+2} \quad \text{şu sayılar için: } m \ge 0 . $$ {#eq:ssla-multiplicity}
Demek ki $n_m$ sayıları toplam terimlerinin seçimine bağlı değildir. $V(m)$'ye izomorf olan bütün alt modüllerin toplamı, A6'daki [[isotypic-component|izotipik bileşendir]] (@def:ssm-isotypic). @ex:ssla-casimir-sl2 gereğince bu, $ef + \tfrac12h^2 + fe$'nin $\tfrac12m(m + 2)$ değeri için özuzayıdır.

::: example ex:ssla-isotypic ($\mathfrak{sl}_2$'nin bir modülü olarak $\mathfrak{sl}_3$ cebiri)
$h = E_{11} - E_{22}$ olmak üzere $\mathfrak{sl}_2$'yi $\mathfrak{sl}_3$'ün sol üst köşesine yerleştirin. $\mathfrak{sl}_3$ üzerinde parantezle etki eder. $h$'nin özdeğeri $E_{12}$ üzerinde $2$, $E_{13}$ ve $E_{32}$ üzerinde $1$, köşegen matrisler üzerinde $0$, $E_{23}$ ve $E_{31}$ üzerinde $-1$ ve $E_{21}$ üzerinde $-2$'dir. Demek ki $V_2$, $V_1$, $V_0$'ın boyutları $1$, $2$, $2$'dir. @eq:ssla-multiplicity gereğince $n_2 = 1$, $n_1 = 2$ ve $n_0 = 2 - 1 = 1$'dir ve
$$ \mathfrak{sl}_3 \cong V(2) \oplus V(1) \oplus V(1) \oplus V(0) . $$
$V(2)$ toplam terimi köşenin kendisidir, $V(0)$'ı ise $\operatorname{diag}(1, 1, -2)$ gerer. İki $V(1)$ modülü, $E_{13}, E_{23}$'ün gerdiği uzay ve $E_{31}, E_{32}$'nin gerdiği uzaydır. Bunlar $4$ boyutlu tek bir izotipik bileşen oluşturur (@fig:ssla-isotypic).
:::

::: figure fig:ssla-isotypic {fig=a9-ssla-isotypic width=0.9}
Köşedeki $\mathfrak{sl}_2$'nin $\mathfrak{sl}_3$ modülü. Sütunlar $h$'nin özdeğerleridir ve her nokta bir taban vektörüdür; burada $z = \operatorname{diag}(1, 1, -2)$'dir. Gölgeli üç şerit, $V(2)$, $V(1)$ ve $V(0)$ için, boyutları $3$, $4$ ve $1$ olan izotipik bileşenlerdir.
:::

::: example ex:ssla-isotypic-sl3 ($\mathfrak{sl}_3$'ün iki modülü)
$L = \mathfrak{sl}_3(\mathbb{C})$ için $V = \mathbb{C}^3$ olsun. @ex:ssla-casimir-tensor gereğince Casimir elemanı $V \otimes V$'yi $6$ boyutlu simetrik tensörlere ve $3$ boyutlu çarpık tensörlere böler. Çarpık tensörler indirgenemezdir. Gerçekten de $W$ bir alt modül olsun. Köşegen matrislerin $e_i \otimes e_j - e_j \otimes e_i$ üzerindeki üç özdeğer sistemi birbirinden farklıdır, dolayısıyla $W \neq 0$ bu vektörlerden birini içerir ve $E_{kl}$'ler onu ötekilere taşır.

Simetrik tensörler de indirgenemezdir. $i \le j$ için $e_i \otimes e_j + e_j \otimes e_i$ üzerindeki altı özdeğer sistemi birbirinden farklıdır, dolayısıyla bir $W \neq 0$ alt modülü bu vektörlerden birini içerir. $i \neq j$ olan $e_i \otimes e_j + e_j \otimes e_i$'den $E_{ij}$ matrisi $2e_i \otimes e_i$'yi verir. $e_i \otimes e_i$'den $E_{ki}$ matrisleri ötekilerin hepsini, birbiri ardına verir. Demek ki $V \otimes V$, izomorf olmayan iki indirgenemez modülün toplamıdır ve her biri bir izotipik bileşendir. Aynı biçimde $V \otimes V^* \cong \mathfrak{sl}_3 \oplus \mathbb{C}$'dir.
:::

::: check chk:ssla-consequences
1. $x \in \mathfrak{sl}_n(\mathbb{C})$ nilpotent bir matris olsun. $x \otimes 1 + 1 \otimes x$, $\mathbb{C}^n \otimes \mathbb{C}^n$ üzerinde nilpotent midir? İki gerekçe verin.
2. $\mathfrak{sl}_2$'nin bir $V$ modülü üzerinde $h$ elemanının özdeğerleri $3, 1, 1, 1, -1, -1, -1, -3$'tür. Toplam terimlerini bulun.
3. Bütün $x \in L$ için $\delta(x) = xv$ ve aynı zamanda $\delta(x) = xv'$ olsun. $v - v'$ hakkında ne biliyorsunuz?
:::
