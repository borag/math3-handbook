---
title: Düz simit teoremi
source: content/G17-geometric-group-theory/09-cat-zero-spaces/07-catz-torus.md
source_hash: "ac4bf688"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ekseni olan bir izometri bir doğru verir. Birbiriyle değişmeli olan $n$ izometrinin $n$ boyutlu bir düz uzay verdiğini gösteriyoruz (@fig:catz-torus). Bu kısımda $A$, $n \geq 1$ olmak üzere $\mathbb{Z}^n$'ye izomorf olan bir gruptur.

@def:qiso-geometric-action içindeki ikinci özelliğin yalnızca zayıf bir biçimine ihtiyacımız var. $X$ üzerindeki bir etkide her $x \in X$ noktasının, yalnızca sonlu sayıda $g$ için $gB \cap B \neq \emptyset$ olacak şekilde, $r > 0$ olan bir $B = B(x, r)$ yuvarı varsa bu etkiye has etki denir. Geometrik bir etki bu anlamda hastır ve bir alt gruba kısıtlaması da öyledir.

::: theorem thm:catz-flat-torus (Düz simit teoremi)
$A \cong \mathbb{Z}^n$ grubu, tam bir CAT(0) uzayı $X$ üzerinde yarı basit izometrilerle has biçimde etki etsin ve $M = \bigcap_{a \in A} \operatorname{Min}(a)$ olsun.

1. $M$ boş değildir ve $Y$ tam bir CAT(0) uzayı olmak üzere $Y \times E^n$ uzayına izometriktir.
2. Her $a \in A$, $M$ üzerinde $a(y, w) = (y, w + \tau(a))$ ile etki eder; burada $\tau \colon A \to \mathbb{R}^n$ birebir bir homomorfizmadır.
3. $\tau(A)$ görüntüsü bir kafestir, yani $\mathbb{R}^n$'nin bir $v_1, \dots, v_n$ tabanı için $\tau(A) = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_n$ olur. Dolayısıyla her $\{y\} \times E^n$ kümesinin $A$ ile bölümü $n$ boyutlu bir simittir.
:::

::: figure fig:catz-torus {fig=g17-catz-torus width=1.0}
(a) $a, b$ üzerindeki serbest grubun $T$ ağacının bir parçası, $a$'nın ve $b$'nin eksenleriyle birlikte. (b) $T \times \mathbb{R}$'nin bir parçası. İki eksenin üzerindeki düzlemler, $1$ köşesinin üzerindeki doğruda kesişir. (c) $a$'nın ekseninin üzerindeki düzlemde $\langle a \rangle \times \mathbb{Z}$ grubu, $\mathbb{Z}^2$ kafesi olarak etki eder.
:::

::: proof
$a_1, \dots, a_n$, $A$'nın bir tabanı olsun. Her seferinde bir üreteç alarak $M_0 = X \supseteq M_1 \supseteq \dots \supseteq M_n$ kümelerini kuruyoruz.

*İddia.* $M_k = \operatorname{Min}(a_1) \cap \dots \cap \operatorname{Min}(a_k)$ kümesi boş değildir, kapalı ve dışbükeydir ve bütün $a \in A$ için $aM_k = M_k$ olur. Öyle bir tam CAT(0) uzayı $Y_k$, bir $m \leq k$ sayısı ve bir $M_k \cong Y_k \times E^m$ izometrisi vardır ki her $a \in A$ şu biçimde etki eder:
$$ a(y, w) = (a'(y), w + \tau(a)) , $$ {#eq:catz-split}
burada $a'$, $Y_k$'nin bir izometrisidir ve $\tau(a) \in \mathbb{R}^m$ olur. $a = a_1, \dots, a_k$ için $a' = \mathrm{id}$ olur.

$k = 0$ için $Y_0 = X$ ve $m = 0$ alın. İddianın $k < n$ için geçerli olduğunu varsayalım ve $b = a_{k+1}$ olsun. @lem:catz-invariant gereğince $b$, $M_k$ üzerinde yarı basittir ve öteleme uzunluğu aynıdır. @eq:catz-split eşitliğinden şunu elde ederiz:
$$ d((y, w), b(y, w))^2 = d(y, b'(y))^2 + |\tau(b)|^2 . $$
Dolayısıyla $b'$, $Y_k$'nin yarı basit bir izometrisidir ve $M_{k+1} = \operatorname{Min}(b) \cap M_k = \operatorname{Min}(b') \times E^m$ olur. $A$ değişmeli olduğundan $a'$ izometrileri birbiriyle değişmelidir. Bu yüzden $\operatorname{Min}(b')$ kümesini kendisine götürürler.

$b'$'nün bir sabit noktası varsa $Y_{k+1} = \operatorname{Min}(b')$ olsun ve $m$ aynı kalsın. Bu küme üzerinde $b'$ özdeşliktir. $b'$ hiperbolik ise @cor:catz-min, $\operatorname{Min}(b') = Y_{k+1} \times \mathbb{R}$ verir. Orada her $a'$, $Y_{k+1}$'in bir izometrisi ve $\mathbb{R}$'nin bir ötelemesi olarak etki eder; $b'$ ise yalnızca $\mathbb{R}$'nin bir ötelemesidir. Dolayısıyla $M_{k+1} = Y_{k+1} \times E^{m+1}$ olur ve @eq:catz-split yine geçerlidir. Her iki durumda da $a_1, \dots, a_k$, $Y_{k+1}$'in her noktasını hâlâ sabit bırakır. Bu, iddiayı ispatlar.

*Kafes.* Şimdi $m \leq n$ olmak üzere $M_n \cong Y \times E^m$ olur ve bir $\tau \colon A \to \mathbb{R}^m$ homomorfizmasıyla bütün $a \in A$ için $a(y, w) = (y, w + \tau(a))$ olur. Bir $x = (y, 0)$ noktası ve onun için has etkinin tanımındaki gibi bir $r$ sayısı alın. $|\tau(a)| \leq r$ ise $ax \in aB \cap B$ olur. Dolayısıyla yalnızca sonlu sayıda $a \in A$, $|\tau(a)| \leq r$ koşulunu sağlar. Özel olarak $\tau$'nun çekirdeği sonludur. $A$'da burulma olmadığından $\tau$ birebirdir. Yarıçapı $\frac r2$ olan bir yuvar, $L = \tau(A)$'nın yalnızca sonlu sayıda vektörünü içerir, çünkü bunlardan ikisinin farkının uzunluğu en çok $r$'dir. Dolayısıyla her sınırlı küme yalnızca sonlu sayıda vektör içerir.

$k$ olabildiğince büyük olacak şekilde doğrusal bağımsız $v_1, \dots, v_k \in L$ vektörlerini seçin ve $L' = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_k$ olsun. $L$'nin $L'$ modülüne göre her sınıfı, $0 \leq t_i < 1$ olmak üzere bir $\sum t_i v_i$ vektörü içerir; dolayısıyla $L/L'$ sonludur. Bu yüzden $L \cong \mathbb{Z}^n$ ile $L' \cong \mathbb{Z}^k$ aynı ranka sahiptir (@thm:fab-structure) ve $n = k \leq m \leq n$ olur. Dolayısıyla $m = n$ olur ve $L$, $\mathbb{R}^n$'yi gerer. O hâlde $L$ grubunun bir tabanı $\mathbb{R}^n$'nin de bir tabanıdır.

*$M$ kümesi.* $M \subseteq M_n$ olur. Tersine, her $a \neq 1$, $M_n$'nin noktalarını doğrular boyunca $|\tau(a)| > 0$ kadar hareket ettirir. @prop:catz-axis içindeki madde 2 gereğince $M_n \subseteq \operatorname{Min}(a)$ olur. Dolayısıyla $M_n = M$ olur.
:::

Bu teoreme **düz simit teoremi** (flat torus theorem) denir. Gromoll ile Wolf ve onlardan bağımsız olarak Lawson ile Yau, teoremi $K \leq 0$ olan manifoldlar için ispatladı. Varsayımlardan ikisi şu nedenlerle gereklidir:

- *Yarı basit.* $\mathbb{Z}$, $\mathbb{H}^2$ üzerinde $z \mapsto z + n$ ile has biçimde etki eder ama hiçbir doğruyu korumaz.
- *Has.* $\mathbb{Z}^2$, $E^1$ üzerinde $x \mapsto x + k + l\sqrt2$ ile etki eder. Her eleman yarı basittir ama $E^1$ hiçbir düzlem içermez.

İspat, $X$'in tamlığını $M_k$ kümelerine izdüşümler için kullanır.

::: corollary cor:catz-flat-planes (Geometrik bir etkide düz uzaylar)
Bir $G$ grubu bir CAT(0) uzayı $X$ üzerinde geometrik olarak etki etsin. $G$'nin bir $A \cong \mathbb{Z}^n$ alt grubu varsa, $X$ uzayı $E^n$'ye izometrik olan ve üzerinde $A$'nın kompakt bir bölümle etki ettiği bir alt küme içerir.
:::

::: proof
@lem:catz-proper gereğince $X$ uzayı tamdır, @prop:catz-geometric gereğince her $a \in A$ yarı basittir ve $A$'nın etkisi hastır. @thm:catz-flat-torus sonucunu uygulayın.
:::

::: example ex:catz-screw (Bir vida hareketi)
$G \cong \mathbb{Z}^2 \rtimes \mathbb{Z}$; $x$ ekseni ve $y$ ekseni boyunca $1$ kadar olan $a$ ve $b$ ötelemeleri ile $t(x, y, z) = (-y, x, z + 1)$ tarafından üretilen, $E^3$'ün hareketlerinden oluşan grup olsun. Bu grup geometrik olarak etki eder ama bir kafes olarak etki etmez: $\operatorname{Min}(t)$ yalnızca $z$ eksenidir. $t^4$ kuvveti bir ötelemedir ve indeksi $4$ olan $\langle a, b, t^4 \rangle \cong \mathbb{Z}^3$ alt grubu $E^3$ üzerinde bir kafes olarak etki eder.
:::

::: example ex:catz-tree-line (Serbest grup çarpı $\mathbb{Z}$)
$F$, $a, b$ üzerinde serbest olsun ve $T$ onun Cayley çizgesinin ağacı olsun. $F \times \mathbb{Z}$, $T \times \mathbb{R}$ üzerinde geometrik olarak etki eder. $w \neq 1$ olan $w \in F$ için $\langle w \rangle \times \mathbb{Z}$ grubu $c_w \times \mathbb{R}$ düzlemini korur; burada $c_w$, $w$'nin eksenidir. Bölüm, kenarları $\ell(w)$ ve $1$ olan bir dikdörtgenden yapılmış bir simittir. $a$ ve $b$ için olan düzlemler tek bir doğruda kesişir (@fig:catz-torus).
:::

::: check chk:catz-torus
1. İspat, $A$'da burulma olmadığını nerede kullanır?
2. $g \geq 2$ olmak üzere $\pi_1(M_g)$ grubunun neden $\mathbb{Z}^2$'ye izomorf bir alt grubu yoktur?
3. $\mathbb{Z}^n$, $E^m$ üzerinde yarı basit izometrilerle has biçimde etki etsin. $n$ ve $m$ hakkında ne biliyorsunuz?
:::
