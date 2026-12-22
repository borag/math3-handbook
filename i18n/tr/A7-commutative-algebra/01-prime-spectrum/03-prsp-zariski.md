---
title: "Zariski topolojisi"
source: content/A7-commutative-algebra/01-prime-spectrum/03-prsp-zariski.md
source_hash: "262450f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}$ doğrusu üzerinde polinomların sıfır kümeleri, sonlu kümeler ve bütün doğrudur. $\operatorname{Spec} A$ üzerinde elemanların sıfır kümeleri aynı rolü oynar. Bunlar bir topolojinin kapalı kümelerini oluşturur ve topolojiler hakkında yalnızca birkaç sözcüğe ihtiyacımız vardır.

Bir $X$ kümesi üzerinde bir topoloji, $X$'in kapalı denen alt kümelerinin, üç kurala uyan bir seçimidir. $\emptyset$ ve $X$ kümeleri kapalıdır. Kapalı kümelerin, sayıları ne olursa olsun, her kesişimi kapalıdır. İki kapalı kümenin birleşimi kapalıdır. Kapalı kümelerin tümleyenleri açık kümelerdir. Bir $Y$ alt kümesinin kapanışı, $Y$'yi içeren bütün kapalı kümelerin kesişimidir; bu, $Y$'yi içeren en küçük kapalı kümedir. Kapanışı $X$ olan bir $Y$ alt kümesi yoğundur. Böyle iki uzay arasındaki bir $g : X \to X'$ dönüşümü, her kapalı kümenin ters görüntüsü kapalı olduğunda süreklidir. $X$'in bir $Y$ alt kümesinin kendi topolojisi vardır; bunun kapalı kümeleri, $F$, $X$ içinde kapalı olmak üzere $Y \cap F$ kümeleridir. Kısım 1.8 bu sözcükleri G1'e bağlar.

Bir $A$ halkasının bir $S$ alt kümesi için
$$ V(S) = \{ \mathfrak{p} \in \operatorname{Spec} A : S \subseteq \mathfrak{p} \} , $$ {#eq:prsp-zero-set}
diyelim; bu, $S$'nin her elemanının sıfır olduğu noktaların kümesidir. $I$, $S$ ile üretilen ideal ise $V(S) = V(I)$'dır, çünkü bir asal ancak ve ancak $I$'yı içeriyorsa $S$'yi içerir. Ayrıca $V(I) = V(\operatorname{rad}(I))$'dır, çünkü $I$'yı içeren bir asal, $f^n \in I$ olan her $f$'yi içerir.

::: proposition prop:prsp-closed-sets (V(I) kümeleri için kurallar)
$A$ bir halka olsun.

1. $V(0) = \operatorname{Spec} A$ ve $V(1) = \emptyset$'dir.
2. İdeallerin her $(I_j)_{j \in J}$ ailesi için $V\bigl(\sum_j I_j\bigr) = \bigcap_j V(I_j)$'dir.
3. İki $I$ ve $I'$ ideali için $V(II') = V(I \cap I') = V(I) \cup V(I')$'dür.
4. $I \subseteq I'$ ise $V(I') \subseteq V(I)$'dır.
:::

::: lean prop:prsp-closed-sets
:::

İspat @exr:prsp-closed-sets alıştırmasındadır. Asal olmaya ihtiyaç duyan kural 3. kuraldır: $\mathfrak{p}$, $II'$'yü içeriyor ama $I$'yı içermiyorsa $a \notin \mathfrak{p}$ olan bir $a \in I$ alın. O zaman her $b \in I'$ için $ab \in \mathfrak{p}$'dir, dolayısıyla $I' \subseteq \mathfrak{p}$'dir.

::: definition def:prsp-zariski (Zariski topolojisi)
$\operatorname{Spec} A$ üzerinde, kapalı kümeleri $A$'nın $I$ idealleri için $V(I)$ kümeleri olan topolojiye **Zariski topolojisi** (Zariski topology) denir.
:::

::: lean def:prsp-zariski
:::

@prop:prsp-closed-sets önermesinin 1-3. kuralları, bu kümelerin bir topolojinin üç kuralını sağladığını söyler. Bundan sonra $\operatorname{Spec} A$, bu topolojiyle birlikte asalların kümesi demektir.

::: example ex:prsp-spec-z-closed ($\operatorname{Spec}\mathbb{Z}$'nin kapalı kümeleri)
$\mathbb{Z}$'nin her ideali bir $n \ge 0$ için $(n)$'dir. $n \ge 1$ için $V(n)$, $n$'yi bölen $p$'ler için $(p)$ asallarının sonlu kümesidir ve $V(1) = \emptyset$'dir. $V(0)$ ise bütün uzaydır. Dolayısıyla $\operatorname{Spec}\mathbb{Z}$'nin kapalı kümeleri bütün uzay ve sıfırdan farklı asalların sonlu kümeleridir. $(0)$ noktası, bütün uzay dışında hiçbir kapalı kümenin içinde değildir, dolayısıyla boş olmayan her açık küme onu içerir. @fig:prsp-spec-z içinde $(0)$'ın doğrunun üzerine yayılmış çizilmesinin nedeni budur. Aynısı, $(x - a)$ noktalarının sonlu kümeleriyle, $\operatorname{Spec}\mathbb{C}[x]$ için de geçerlidir.
:::

## Temel açık kümeler

$V(f)$'nin tümleyeni, $f$'nin sıfır olmadığı noktaların kümesidir:
$$ D(f) = \{ \mathfrak{p} \in \operatorname{Spec} A : f \notin \mathfrak{p} \} . $$ {#eq:prsp-basic-open}
Bu kümeler açıktır ve her açık küme bunların bir birleşimidir: 2. kural gereğince $V(I)$'nın tümleyeni, $f \in I$ için $D(f)$'lerin birleşimidir. Bir asal ancak ve ancak $f$'yi ya da $g$'yi içeriyorsa $fg$'yi içerdiğinden
$$ D(f) \cap D(g) = D(fg) . $$ {#eq:prsp-basic-meet}
Dolayısıyla $D(f)$ kümeleri, topolojinin, sonlu kesişimler altında kapalı bir tabanını oluşturur. Onlara temel açık kümeler deriz. İkisini tanımak kolaydır. @thm:prsp-nilradical gereğince ancak ve ancak $f$ nilpotent ise $D(f) = \emptyset$'dir. Ancak ve ancak $f$ hiçbir maksimal idealin içinde değilse, yani $f$ tersinir ise de $D(f) = \operatorname{Spec} A$'dır (A4, @cor:rquo-nonunit-maximal).

Gerçek düzlem, $\operatorname{Spec}\mathbb{R}[x, y]$'nin bir parçasını, $(a, b) \in \mathbb{R}^2$ için $(x - a, y - b)$ maksimal ideallerini gösterir. @fig:prsp-closed-sets ve @fig:prsp-basic-open, kapalı kümeleri ve temel açık kümeleri bu parça üzerinde çizer. Kısım 1.5, böyle resimlerden gereğinden fazla anlam çıkarmaya karşı uyarır.

::: figure fig:prsp-closed-sets {fig=a7-prsp-closed-sets width=0.95}
$f = x^2 + y^2 - 1$ ve $g = x - y$ olmak üzere, $\operatorname{Spec}\mathbb{R}[x, y]$'nin gerçek noktalarıyla çizilen üç kapalı kümesi. Solda: $V(fg) = V(f) \cup V(g)$, çember ve doğru. Ortada: $V(f, g) = V(f) \cap V(g)$, iki $\pm(1/\sqrt{2}, 1/\sqrt{2})$ noktası. Sağda: $V(f^2) = V(f)$, yine çember.
:::

::: figure fig:prsp-basic-open {fig=a7-prsp-basic-open width=0.9}
$f = x^2 + y^2 - 1$ olmak üzere, $\operatorname{Spec}\mathbb{R}[x, y]$'nin gerçek noktalarıyla çizilen temel açık kümeleri. Solda: $D(f)$, çembersiz düzlem. Sağda: $D(xf) = D(x) \cap D(f)$; bu, $x = 0$ doğrusunu da kaybeder.
:::

Bütün uzayın, $\mathbb{R}^n$'nin kompakt kümelerinin de sahip olduğu bir sonluluk özelliği vardır.

::: proposition prop:prsp-quasi-compact (Spektrum kuazi kompakttır)
$\operatorname{Spec} A$'nın açık kümelerle her örtüsünün sonlu bir alt örtüsü vardır.
:::

::: proof
Önce örtü temel açık kümelerden oluşsun: $\operatorname{Spec} A = \bigcup_{j \in J} D(f_j)$. O zaman $\bigcap_j V(f_j) = \emptyset$'dir ve 2. kural gereğince bu, $f_j$'lerin ürettiği $I$ ideali için $V(I)$'dır. Bir has ideal bir maksimal idealin içindedir (A4, @prop:rquo-maximal-exists) ve bu, $V(I)$'nın bir noktasıdır. Dolayısıyla $I = A$'dır ve bazı $a_i \in A$ ve $j_1, \dots, j_n \in J$ için
$$ 1 = a_1 f_{j_1} + \dots + a_n f_{j_n} $$
olur. O zaman $f_{j_i}$'ler $A$'yı üretir, dolayısıyla $V(f_{j_1}) \cap \dots \cap V(f_{j_n}) = \emptyset$'dir ve $D(f_{j_1}), \dots, D(f_{j_n})$ kümeleri $\operatorname{Spec} A$'yı örter.

Şimdi $(U_j)$ herhangi bir açık örtü olsun. Her $U_j$, temel açık kümelerin bir birleşimidir ve bütün bu temel kümeler birlikte $\operatorname{Spec} A$'yı örter. İspatın ilk parçası gereğince bunların sonlu tanesi onu örter. Bunların her biri bir $U_j$'nin içindedir ve bu sonlu sayıda $U_j$, $\operatorname{Spec} A$'yı örter.
:::

::: lean prop:prsp-quasi-compact
:::

$\operatorname{Spec} A$ kuazi kompakttır deriz, çünkü birçok kitap kompakt sözcüğünü Hausdorff uzayları için saklar (Kısım 1.8). Her $D(f)$ temel açık kümesi de kuazi kompakttır (@exr:prsp-basic-open).

## Spektrumlar arasındaki dönüşümler

Bir halka homomorfizması, spektrumlar arasında ters yönde bir dönüşüm verir.

::: proposition prop:prsp-functorial (Bir halka homomorfizması sürekli bir dönüşüm verir)
$\varphi : A \to B$ bir halka homomorfizması olsun ve $\mathfrak{q} \in \operatorname{Spec} B$ için $\varphi^*(\mathfrak{q}) = \varphi^{-1}(\mathfrak{q})$ diyelim.

1. $\varphi^* : \operatorname{Spec} B \to \operatorname{Spec} A$ dönüşümü süreklidir. Her $I$ ideali ve her $f \in A$ için
$$ (\varphi^*)^{-1}(V(I)) = V(\varphi(I)B) , \qquad (\varphi^*)^{-1}(D(f)) = D(\varphi(f)) . $$
2. $A$'nın bir $I$ ideali ve $\pi : A \to A/I$ bölüm dönüşümü için $\pi^*$ dönüşümü, $\operatorname{Spec}(A/I)$'dan $\operatorname{Spec} A$'nın, alt küme topolojisiyle alınan $V(I)$ kapalı kümesinin üzerine bir homeomorfizmadır.
:::

::: proof
Bir asal idealin ters görüntüsü asaldır (A4, @exr:rquo-preimage-prime), dolayısıyla $\varphi^*$ spektrumlar arasında bir dönüşümdür. $B$'nin bir $\mathfrak{q}$ asalı için, ancak ve ancak $\varphi(I) \subseteq \mathfrak{q}$ ise $I \subseteq \varphi^{-1}(\mathfrak{q})$'dur. $\mathfrak{q}$ bir ideal olduğundan bu, ancak ve ancak $\varphi(I)B$ ideali $\mathfrak{q}$'nun içindeyse sağlanır. Bu, birinci eşitliktir. İkincisi bundan çıkar, çünkü ancak ve ancak $\varphi(f) \notin \mathfrak{q}$ ise $f \notin \varphi^{-1}(\mathfrak{q})$'dur. Her kapalı kümenin ters görüntüsü kapalıdır, dolayısıyla $\varphi^*$ süreklidir.

Şimdi 2. madde: @cor:prsp-radical-primes ispatı, $\mathfrak{q} \mapsto \pi^{-1}(\mathfrak{q})$'nun $\operatorname{Spec}(A/I)$'dan $V(I)$ üzerine bir birebir eşleme olduğunu gösterir. 1. madde gereğince süreklidir. Karşılık teoremi gereğince $\operatorname{Spec}(A/I)$'nın bir kapalı kümesi, bir $J \supseteq I$ ideali için $V(J/I)$'dır. Görüntüsü $J$'yi içeren asalların kümesidir ve bu $V(J) = V(I) \cap V(J)$'dir. Dolayısıyla eşleme, kapalı kümeleri $V(I)$'nın kapalı kümelerine götürür ve bir homeomorfizmadır.
:::

::: lean prop:prsp-functorial
:::

Kısım 1.1'deki $\mathbb{Z} \to \mathbb{Q}$'nun yanında, spektrumlar arasında iki dönüşüm daha:

- $\mathbb{Z} \to \mathbb{Z}/12$ bölüm dönüşümü, $\operatorname{Spec}\mathbb{Z}/12$'yi $\operatorname{Spec}\mathbb{Z}$'nin $V(12) = \{(2), (3)\}$ kapalı kümesiyle özdeşleştirir.
- $\mathbb{Z} \to \mathbb{Z}[x]$ içerme dönüşümü bir $P$ asalını $P \cap \mathbb{Z}$'ye götürür. $(p)$ maksimal olduğundan, ancak ve ancak $P \in V(p)$ ise $P \cap \mathbb{Z} = (p)$'dir. Dolayısıyla $(p)$ üzerindeki lif $V(p)$'dir ve 2. madde onu $\operatorname{Spec}\mathbb{F}_p[x]$ ile özdeşleştirir. Bu, @fig:prsp-opening içindeki düşey doğrudur.

::: check chk:prsp-zariski
1. $\operatorname{Spec}\mathbb{C}[x]$ içinde $V(x^2 - 1)$'i bulun ve $D(x^2 - 1)$'i sonlu bir kümenin tümleyeni olarak yazın.
2. $\operatorname{Spec}\mathbb{Z}$ içinde $\{(0)\}$ açık mıdır? Sıfırdan farklı asalların kümesi açık mıdır?
3. Her $f \in A$ için $D(f) = D(f^2)$ olduğunu gösterin.
4. $\operatorname{Spec}\mathbb{Z}[x] \to \operatorname{Spec}\mathbb{Z}$ altında $(5, x - 2)$ noktasının ve $(x^2 + 1)$'in görüntüsünü bulun.
:::
