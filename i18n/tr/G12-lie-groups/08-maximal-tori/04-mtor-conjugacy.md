---
title: "Eşleniklik teoremi"
source: content/G12-lie-groups/08-maximal-tori/04-mtor-conjugacy.md
source_hash: "1b0d809e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bundan böyle $G$ kompakt bağlantılı bir Lie grubu, $T$ de $G$'nin, Weyl grubu $W$ olan bir maksimal simididir.

::: theorem thm:mtor-conjugacy (Maksimal simitler eşleniktir) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
$G$ kompakt bağlantılı bir Lie grubu ve $T$, $G$'nin bir maksimal simidi olsun.

1. $G$'nin her elemanı $T$'nin bir elemanına eşleniktir.
2. $T'$, $G$'nin bir başka maksimal simidi ise bir $g \in G$ için $T' = gTg^{-1}$'dir.
:::

$U(n)$ için 1. madde spektral teoremdir: her üniter matrisin özvektörlerden oluşan bir ortonormal tabanı vardır. $SO(m)$ için bu, @prop:mtor-angles önermesidir. Genel durum için özvektörsüz bir ispat gerekir. Bütün eşleniklere bir anda, şu dönüşümle bakarız:
$$ q \colon G/T \times T \to G , \qquad q(gT, t) = gtg^{-1} . $$ {#eq:mtor-q}
İki tarafın da boyutu $\dim G$'dir. $q$'nun derecesinin $|W|$ olduğunu gösteririz. Derecesi $0$ olmayan bir dönüşüm örtendir.

::: proof
$T = G$ ise 1. madde geçerlidir ve bir $T'$ maksimal simidi $T$'nin içindedir, dolayısıyla $T' = T$'dir. Bu, aşikâr grubu da kapsar. Öyleyse $T \ne G$ olsun.

*Dönüşüm.* $s \in T$ için $(gs)t(gs)^{-1} = gtg^{-1}$'dir, dolayısıyla $q$ iyi tanımlıdır. $G \times T \to G$, $(g, t) \mapsto gtg^{-1}$ dönüşümü pürüzsüzdür ve $G \to G/T$ bir batırmadır (@thm:gsub-quotient), dolayısıyla $q$ pürüzsüzdür. $G/T \times T$ ve $G$ uzayları kompakt ve bağlantılıdır.

*Türev.* $\mathfrak{g}$ üzerinde $\operatorname{Ad}(G)$'nin koruduğu bir iç çarpım alın (@thm:lhaa-averaging). $\mathfrak{m}$, $\mathfrak{t}$'nin ortogonal tümleyeni olsun. $\operatorname{Ad}(T)$, $\mathfrak{t}$'yi koruduğundan $\mathfrak{m}$'yi de korur. Sabit tutulan bir $g$ için $X \mapsto \frac{d}{ds}\big|_{s=0} g\exp(sX)T$ dönüşümü, $\mathfrak{m}$'den $G/T$'nin $gT$'deki teğet uzayına bir izomorfizmadır. $X \in \mathfrak{m}$ ve $H \in \mathfrak{t}$ olsun ve $(g\exp(sX)T, t\exp(sH))$ eğrisini düşünün. Bunun $q$ altındaki görüntüsü, soldan $(gtg^{-1})^{-1}$ ile çarpıldığında, şudur:
$$ g\big( t^{-1}\exp(sX)t \cdot \exp(sH) \cdot \exp(-sX) \big)g^{-1} . $$
$s = 0$'daki türev şudur:
$$ \operatorname{Ad}(g)\big( (\operatorname{Ad}(t^{-1}) - 1)X + H \big) . $$ {#eq:mtor-dq}
Demek ki bu özdeşleştirmelerde $dq$, $\mathfrak{m} \oplus \mathfrak{t} = \mathfrak{g}$'den kendisine doğrusal bir dönüşümdür. $\operatorname{Ad}(g)$ dönüşümü ortogonaldir ve $\det\operatorname{Ad}(g)$, bağlantılı $G$ grubu üzerinde süreklidir, dolayısıyla $1$'dir. Geri kalan kısım $\mathfrak{m}$'yi korur ve $\mathfrak{t}$ üzerinde birim dönüşümdür. Buradan
$$ \det dq_{(gT, t)} = \det\big( (\operatorname{Ad}(t^{-1}) - 1)|_{\mathfrak{m}} \big) . $$ {#eq:mtor-jacobian}
Bu, $g$'ye bağlı değildir.

*Yönlendirmeler.* $\mathfrak{m}$'nin ve $\mathfrak{t}$'nin yönlendirmelerini seçin ve $\mathfrak{g} = \mathfrak{m} \oplus \mathfrak{t}$'ye toplamın yönlendirmesini verin. Sol ötelemeler bunları $T$'ye ve $G$'ye taşır. $G/T$ üzerinde, $\mathfrak{m}$'nin $gT$'deki teğet uzayla izomorfizmasını kullanırız. Bu, $g$'ye bağlıdır. $s \in T$ ile $g$'nin yerine $gs$ koyarsak
$$ gs\exp(uX)T = g\exp(u\operatorname{Ad}(s)X)T , $$
olur, dolayısıyla izomorfizmadaki değişiklik $\operatorname{Ad}(s)|_{\mathfrak{m}}$'dir. Bunun determinantı $1$ ya da $-1$'dir ve $s$'de süreklidir. $T$ bağlantılı olduğundan $1$'dir. Demek ki $gT$'deki teğet uzayın yönlendirmesi iyi tanımlıdır ve $G \to G/T$'nin pürüzsüz yerel kesitleri olduğundan sürekli değişir. Bu yönlendirmelerle $dq$'nun işareti @eq:mtor-jacobian ifadesinin işaretidir.

*Bir üreteçteki işaret.* $t$, $T$'nin bir topolojik üreteci olsun (@thm:mtor-kronecker). $\operatorname{Ad}(t^{-1})|_{\mathfrak{m}}$ dönüşümü ortogonaldir, dolayısıyla özdeğerlerinin mutlak değeri $1$'dir. $X \in \mathfrak{m}$ ile $1$ özdeğerinin bulunduğunu varsayın. O zaman bütün $k$'ler için $\operatorname{Ad}(t^k)X = X$'tir, dolayısıyla bütün $s \in T$ için $\operatorname{Ad}(s)X = X$ ve bütün $H \in \mathfrak{t}$ için $[H, X] = 0$'dır. $\mathfrak{t}$ maksimal değişmeli olduğundan (@prop:mtor-maximal) $X \in \mathfrak{t} \cap \mathfrak{m} = 0$'dır. $-1$ özdeğerinin bulunduğunu varsayın. O zaman $\operatorname{Ad}(t^{-2})$'nin $\mathfrak{m}$ üzerinde $1$ özdeğeri vardır. Ama $t^2$ de bir topolojik üreteçtir, dolayısıyla bu olanaksızdır. Demek ki özdeğerlerin hiçbiri gerçek değildir ve özdeğerler $\mu, \bar\mu$ çiftleri hâlinde gelir. Buradan $\dim G/T$ çift sayıdır ve
$$ \det dq_{(gT, t)} = \prod (\mu - 1)(\bar\mu - 1) = \prod |\mu - 1|^2 > 0 , $$ {#eq:mtor-positive}
burada çarpım çiftler üzerinden alınır.

*Bir üretecin ters görüntüleri.* $s \in T$ ile $q(gT, s) = t$ olsun. O zaman $g^{-1}tg = s \in T$'dir, dolayısıyla $t$'nin bütün kuvvetleri $gTg^{-1}$'dedir. Bu grup kapalıdır, dolayısıyla $T \subseteq gTg^{-1}$'dir. $T$ maksimal olduğundan ikisi eşittir ve $g \in N(T)$'dir. Demek ki $t$'nin ters görüntüleri $nT \in W$ olan $(nT, n^{-1}tn)$ noktalarıdır ve bunlardan $|W|$ tane vardır. Her birinde ikinci bileşen yine $T$'nin bir topolojik üretecidir, dolayısıyla @eq:mtor-positive gereğince $dq$'nun işareti $+1$'dir. Demek ki $t$, $q$'nun bir regüler değeridir ve @prop:drc-degree-count şunu verir:
$$ \deg q = |W| \ge 1 . $$ {#eq:mtor-degree}
Örten olmayan bir dönüşümün derecesi $0$'dır. Demek ki $q$ örtendir ve bu, 1. maddedir.

*Madde 2.* $t'$, $T'$'nün bir topolojik üreteci olsun. 1\. madde gereğince $t \in T$ ile $t' = gtg^{-1}$'dir. Demek ki $t' \in gTg^{-1}$ ve buradan $T' \subseteq gTg^{-1}$'dir. $T'$ maksimal olduğundan $T' = gTg^{-1}$'dir.
:::

[[degree-of-smooth-map|Derece]], kompakt bağlantılı yönlendirilmiş bir manifoldun en üst kohomolojisiyle tanımlanır. Gereken teoremi G4 ifade eder (@thm:drc-top-cohomology) ve ispatın bir adımını bir kitaptan alır. İspatın geri kalanı burada tamdır.

::: example ex:mtor-degree-two ($S^2 \times S^1 \to S^3$ dönüşümü)
$G = SU(2)$ birim kuaterniyonların grubu, $T$ de $\cos\theta + \sin\theta\,\mathbf{i}$'lerin çemberi olsun. $gT \mapsto g\mathbf{i}g^{-1}$ dönüşümü $G/T$'yi, pür birim kuaterniyonların $S^2$ küresiyle özdeşleştirir (@thm:gsub-quotient, @prop:gsub-orbit). O zaman
$$ q(u, \theta) = \cos\theta + \sin\theta \; u . $$ {#eq:mtor-su2-map}
$x \ne \pm1$ olan her $x \in S^3$'ün $(u, \theta)$ ve $(-u, -\theta)$ olmak üzere iki ters görüntüsü vardır. İkisi de $+1$ işaretiyle sayılır, dolayısıyla derece $2 = |W|$'dir. $1$ ve $-1$ noktalarının ters görüntüleri bütün birer küredir. @fig:mtor-degree bir noktanın iki ters görüntüsünü gösterir.
:::

::: figure fig:mtor-degree {fig=g12-mtor-degree width=1.0}
$q \colon S^2 \times S^1 \to S^3$ dönüşümü. Solda: $S^2$'nin bir $u$ noktası ve karşıt noktası. Ortada: çember üzerinde $\theta$ ve $-\theta$ açıları. Sağda: $S^3$'ün $1$, $\mathbf{i}$ ve $\mathbf{j}$'nin gerdiği parçası. $(u, \theta)$ çifti ile $(-u, -\theta)$ çiftinin görüntüsü aynı $x$'tir. Eğri, $\{u\} \times S^1$'in görüntüsüdür; bu, $x$'ten geçen maksimal simittir.
:::

## İlk sonuçlar

::: corollary cor:mtor-exp-onto (Üstel dönüşüm örtendir) {lean="none: Mathlib has no exponential map of a Lie group"}
$G$ kompakt bağlantılı bir Lie grubu olsun. O zaman $\exp \colon \mathfrak{g} \to G$ örtendir.
:::

::: proof
$t \in T$ ile $x = gtg^{-1}$ olsun. @thm:gexp-abelian gereğince $H \in \mathfrak{t}$ ile $t = \exp H$'dir. Demek ki $x = \exp(\operatorname{Ad}(g)H)$'dir.
:::

::: corollary cor:mtor-center (Merkez) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
$G$ kompakt bağlantılı bir Lie grubu olsun. $Z(G)$ [[center-of-group|merkezi]], $G$'nin bütün maksimal simitlerinin kesişimidir.
:::

::: proof
$z \in Z(G)$ ve $T$ bir maksimal simit olsun. @thm:mtor-conjugacy gereğince $t \in T$ ile $z = gtg^{-1}$'dir. $z$ merkezde olduğundan $t = g^{-1}zg = z$'dir. Demek ki $z \in T$'dir. Tersine, $x$ bütün maksimal simitlerde ve $y \in G$ olsun. O zaman $y$ bir maksimal simidin içindedir. Bu grup değişmelidir ve $x$'i içerir, dolayısıyla $xy = yx$'tir.
:::

Teoremin 2. maddesi gereğince $G$'nin bütün maksimal simitlerinin boyutu aynıdır.

::: definition def:mtor-rank (Rank)
$G$ kompakt bağlantılı bir Lie grubu olsun. $G$'nin maksimal simitlerinin boyutuna **kompakt Lie grubunun rankı** (rank of a compact Lie group), yani $G$'nin rankı denir.
:::

::: lean def:mtor-rank
:::

@ex:mtor-classical-tori gereğince $U(n)$, $SO(2n)$, $SO(2n + 1)$ ve $Sp(n)$ gruplarının rankı $n$, $SU(n)$'nin rankı $n - 1$'dir. Maksimal simitlerin bir $T_1 \times T_2$ çarpımı $G_1 \times G_2$'nin bir maksimal simididir, dolayısıyla ranklar toplanır.

::: pitfall pit:mtor-hypotheses (Her iki varsayım da gereklidir)
*Bağlantılı.* $O(2)$ grubu kompakttır ve maksimal simidi $SO(2)$'dir. Bir yansıma hiçbir simidin içinde değildir. *Kompakt.* $SL(2, \mathbb{R})$'deki bir simit kompakt bir gruptur. $\operatorname{diag}(2, \frac12)$'nin kuvvetleri sınırlı değildir, dolayısıyla bu eleman hiçbir simidin içinde değildir.
:::

::: check chk:mtor-conjugacy
1. $SU(3) \times SO(4)$'ün rankını bulun.
2. $T \subset SO(3)$, $z$ ekseni çevresindeki dönmeler olsun. $z$ ekseni çevresinde $180^\circ$'lik dönmenin $q$ altında kaç ters görüntüsü vardır ve orada @eq:mtor-jacobian içindeki determinant nedir?
3. $U(2)$'nin merkezinin skaler matrislerden oluştuğunu göstermek için @cor:mtor-center sonucunu kullanın.
:::
