---
title: "Funktör olarak şemalar"
source: content/G13-schemes/12-functor-of-points/02-fop-yoneda.md
source_hash: "5cbac9bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir şemanın funktörü

Bir $S$ taban şemasını sabit tutalım. Bu kısımdaki bütün şemalar $S$-şemalarıdır ve $X(T)$, $T \to X$ $S$-morfizmalarının kümesidir. $S = \operatorname{Spec}\mathbb{Z}$ için bu bir koşul değildir, çünkü her şemanın $\operatorname{Spec}\mathbb{Z}$'ye yalnız bir morfizması vardır.

::: definition def:fop-points (Noktalar funktörü)
Bir $X$ $S$-şemasının **noktalar funktörü** (functor of points), $S$-şemalarından kümelere giden ve şu eşitlikle verilen $h_X$ kontravaryant funktörüdür:
$$ h_X(T) = X(T) = \operatorname{Hom}_S(T, X) . $$ {#eq:fop-points}
Bu funktör bir $g : T' \to T$ $S$-morfizmasını $X(T) \to X(T')$, $s \mapsto s \circ g$ dönüşümüne gönderir.
:::

::: lean def:fop-points
:::

$k$ bir halka olmak üzere $S = \operatorname{Spec} k$ için, $A$ $k$-cebirlerinde $X(A) = X(\operatorname{Spec} A)$ değerlerini de kullanırız. Bir $A \to B$ homomorfizması bir $\operatorname{Spec} B \to \operatorname{Spec} A$ morfizması, dolayısıyla bir $X(A) \to X(B)$ dönüşümü verir. Demek ki funktör halkalar üzerinde kovaryanttır. Bütün bölümde tek bir anlaşma geçerlidir: şemalar üzerindeki funktörler kontravaryant, halkalar üzerindeki funktörler kovaryanttır ve aynı $X$ için bunlar yalnızca $\operatorname{Spec}$ ile farklıdır.

::: example ex:fop-vectors (Vektörler, tersinir elemanlar ve matrisler)
1. $T$'den $\operatorname{Spec} B$'ye bir morfizma, bir $B \to \Gamma(T, \mathcal{O}_T)$ homomorfizmasıdır (@thm:aff-adjunction). Demek ki $\mathbb{A}^n(T) = \Gamma(T, \mathcal{O}_T)^n$ ve $\mathbb{A}^n(A) = A^n$'dir.
2. $\operatorname{Spec}\mathbb{Z}[x, x^{-1}]$'in $A$ değerli noktaları $A^\times$'tir. $n^2$ değişkenli $\mathbb{Z}[x_{ij}, 1/\det]$ halkası bir $\operatorname{GL}_n$ şeması verir ve $\operatorname{GL}_n(A)$, $A$ üzerindeki tersinir matrislerin grubudur.
3. $U = \mathbb{A}^n \setminus \{ 0 \}$, $\mathbb{A}^n_{\mathbb{Z}}$'nin, $D(x_i)$ kümelerinin birleşimi olan açık alt şeması olsun. Bir $a \in A^n$ vektörü $\mathbb{A}^n$'ye bir morfizmadır ve $D(x_i)$'nin ters görüntüsü $D(a_i)$'dir. Demek ki morfizma, ancak ve ancak $D(a_i)$ kümeleri $\operatorname{Spec} A$'yı örtüyorsa $U$'nun içine düşer. Dolayısıyla $U(A)$, unimodüler vektörlerin kümesidir.
4. Bir $A$ yerel halkası için $\mathbb{P}^n(A)$ kümesi, tersinir eleman çarpanı farkıyla, unimodüler vektörlerden oluşur (@thm:schm-local-points). Başka halkalar için, @exr:schm-class-group alıştırmasının gösterdiği gibi, daha çok nokta olabilir.
5. @eq:fpr-functor-base gereğince $(X \times_S Y)(T)$ kümesi, $X(T) \times Y(T)$'deki ikililerin kümesidir.
:::

## Morfizmalar doğal dönüşümlerdir

Bir $f : X \to Y$ $S$-morfizması, her $T$ için bir $X(T) \to Y(T)$, $s \mapsto f \circ s$ dönüşümü verir. Bu dönüşümler bütün $T' \to T$ morfizmalarıyla uyumludur. Başka bir deyişle bunlar bir $h_X \to h_Y$ [[natural-transformation|doğal dönüşümüdür]] (@fig:fop-yoneda). Yoneda lemması (@thm:yon-lemma, @cor:yon-hom) başkasının olmadığını söyler: her $\alpha : h_X \to h_Y$ doğal dönüşümü yalnız bir morfizmadan gelir; bu morfizma, $Y(X)$'in $\alpha_X(\operatorname{id}_X)$ elemanıdır. Daha genel olarak, $S$-şemalarından kümelere giden her $F$ kontravaryant funktörü için $h_X \to F$ doğal dönüşümleri $F(X)$'in elemanlarıdır. Şemalar kategorisi küçük değildir ve lemma küçük olmasını istemez.

::: figure fig:fop-yoneda {fig=g13-fop-yoneda width=0.95}
Bir $f : X \to Y$ morfizması ve noktalar üzerindeki etkisi. $f$, her $T$ test şeması için kümelerin bir $X(T) \to Y(T)$ dönüşümüdür ve bir $T' \to T$ morfizmasının dönüşümleriyle oluşan kareler değişmelidir. Burada $f$, afin doğru üzerinde $x \mapsto x^2$, $T = \operatorname{Spec}\mathbb{Z}/4$ ve $T' = \operatorname{Spec}\mathbb{Z}/2$'dir. $3$ elemanı iki yoldan da $1$'e gider.
:::

Özel olarak, funktörleri izomorf olan iki şema izomorftur ve funktörlerin izomorfizması verildiğinde şemaların izomorfizması biriciktir (@cor:yon-iso).

## Halkalar yeter

Bir morfizma vermek için her $T$ şeması için bir $X(T) \to Y(T)$ dönüşümü gerekir. Çoğu zaman bir $A$ halkası için $X(A)$'yı betimleyebiliriz, $X(T)$ ise daha az açıktır. Sıradaki teorem halkaların yettiğini söyler. Bu, Yoneda lemmasından daha fazlasıdır, çünkü $X$ bir halkanın spektrumu olmak zorunda değildir. Demek ki $\operatorname{id}_X$, izin verilen test noktalarından biri değildir.

::: theorem thm:fop-rings (Değerleri halkalarda olan noktalar bir morfizmayı belirler) {lean="none: the proof is long and is left to a later pass"}
$k$ bir halka, $X$ ve $Y$ de $k$-şemaları olsun. $f$'yi $X(A) \to Y(A)$, $s \mapsto f \circ s$ dönüşümlerinin ailesine gönderen dönüşüm, $X \to Y$ $k$-morfizmalarından, $k$-cebirleri üzerindeki $A \mapsto X(A)$ ve $A \mapsto Y(A)$ funktörleri arasındaki doğal dönüşümlere bir birebir eşlemedir.
:::

::: proof
$X$'in bir $U = \operatorname{Spec} B$ afin açık kümesi için $i_U \in X(B)$, $U \to X$ içermesi olsun.

*$f$'nin kurulması.* $\alpha$ bir doğal dönüşüm olsun ve $f_U = \alpha_B(i_U) : U \to Y$ koyalım. $V = \operatorname{Spec} B' \subseteq U$ daha küçük bir afin açık küme olsun. $B \to B'$ homomorfizması $i_U$'yu $i_V$'ye gönderir. $\alpha$ doğal olduğundan $f_V = f_U|_V$'dir. Şimdi $U$ ve $U'$ herhangi iki afin açık küme olsun. $V \subseteq U \cap U'$ afin açık kümeleri $U \cap U'$'yü örter (@prop:schm-basis) ve bunların her birinin üzerinde $f_U$ ve $f_{U'}$, $f_V$'ye eşittir. Demek ki $U \cap U'$ üzerinde $f_U = f_{U'}$'dür. @prop:lrs-glue-morphisms gereğince, bütün $U$'lar için $f|_U = f_U$ olan yalnız bir $f : X \to Y$ morfizması vardır. $f_U$'lar $k$-morfizması olduğundan $f$ de bir $k$-morfizmasıdır.

*$f$ morfizması $\alpha$'yı geri verir.* $s \in X(A)$ olsun. $X$'in afin açık kümelerinin ters görüntüleri $\operatorname{Spec} A$'yı örter. Demek ki birim ideali üreten öyle $a_1, \dots, a_m \in A$ elemanları vardır ki $s$, her $D(a_j)$'yi bir $U_j = \operatorname{Spec} B_j$ afin açık kümesinin içine gönderir. $t_j : D(a_j) \to U_j$ kısıtlama olsun, dolayısıyla $s|_{D(a_j)} = i_{U_j} \circ t_j$'dir. $\alpha$'nın önce $A \to A_{a_j}$ için, sonra $t_j$'nin $B_j \to A_{a_j}$ homomorfizması için doğal olduğunu kullanıyoruz:
$$ \alpha(s)|_{D(a_j)} = \alpha(i_{U_j} \circ t_j) = f_{U_j} \circ t_j = (f \circ s)|_{D(a_j)} . $$ {#eq:fop-local-test}
Demek ki $\alpha(s)$ ve $f \circ s$, $\operatorname{Spec} A$'nın bir açık örtüsü üzerinde uyuşur ve eşittir.

*Biriciklik.* $f$ ve $g$ aynı dönüşümleri verirse, her $U$ afin açık kümesi için $f|_U = f \circ i_U = g \circ i_U = g|_U$'dur, dolayısıyla $f = g$'dir.
:::

$k$-cebirleri bir öz sınıf oluşturur, ama bir doğal dönüşüm $i_U$ elemanlarındaki değerleriyle belirlenir. Demek ki bu dönüşümler bir küme oluşturur.

::: example ex:fop-formulas (Formüller morfizmadır)
1. @lem:schm-vector-map lemmasının $(a_0, \dots, a_n) \mapsto [a]$ kuralı bir unimodüler vektörü $\mathbb{P}^n(A)$'nın bir noktasına gönderir ve halka homomorfizmalarıyla uyumludur. Demek ki bir $\mathbb{A}^{n + 1} \setminus \{ 0 \} \to \mathbb{P}^n$ morfizmasıdır. Haritalara ihtiyacımız olmadı.
2. $A$ üzerindeki her tersinir matris için $A$'nın bir elemanını veren ve bütün $A \to B$ homomorfizmalarıyla uyumlu olan bir kural, bir $\operatorname{GL}_n \to \mathbb{A}^1$ morfizmasıdır. Demek ki $\mathbb{Z}[x_{ij}, 1/\det]$'in bir elemanıdır: matrisin elemanlarının ve $1/\det$'in, katsayıları tam sayı olan ve bütün halkalar için işleyen tek bir polinomudur.
:::

::: pitfall pit:fop-fields (Cisimler yetmez)
Bir $k$ cismi üzerindeki $\operatorname{Spec} k$ ve $\operatorname{Spec} k[\varepsilon]$ şemalarının, cisim olan her $K$ $k$-cebirindeki noktaları aynıdır: tek bir nokta, çünkü $\varepsilon$, $0$'a gitmek zorundadır. Ama şemalar farklıdır. $A = k[\varepsilon]$ halkası bunu görür. Orada ikinci şemanın, $c \in k$ olmak üzere, $\varepsilon \mapsto c\varepsilon$ noktaları vardır. Nilpotent elemanları olan test halkaları gereklidir.
:::

::: check chk:fop-yoneda
1. Her $A$ halkası için bir tane olmak üzere, hangi $A \to A$ kuralları bütün halka homomorfizmalarıyla uyumludur? İki örnek ve uyumlu olmayan bir kural verin.
2. $\mathbb{A}^2 \setminus \{ 0 \}$ şemasının $\mathbb{Z}/6$ değerli kaç noktası vardır?
3. $X = \operatorname{Spec}\mathbb{Z}[x, y]/(xy)$ olsun. $X(\mathbb{Z}/6)$'yı $(\mathbb{Z}/6)^2$'deki iki koordinat ekseninin birleşimiyle karşılaştırın.
4. @thm:fop-rings teoreminin ispatında $Y$'nin bir şema ya da en azından morfizmaların yapıştığı bir uzay olduğunu nerede kullanıyoruz?
:::
