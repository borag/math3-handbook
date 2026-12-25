---
title: "Bir taban üzerindeki şemalar"
source: content/G13-schemes/04-fibre-products/02-fpr-base.md
source_hash: "92fd1c03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yapı morfizması olan şemalar

$\mathbb{R}$ üzerinde bir cebir, $\mathbb{R}$'den bir homomorfizması olan bir halkadır. Şemalar için ok öteki yönde gider ve taban herhangi bir şema olabilir.

::: definition def:fpr-over (Bir taban üzerinde şema)
$S$ bir şema olsun. Bir $X \to S$ morfizmasıyla, yani *yapı morfizmasıyla* birlikte bir $X$ şemasına bir **S-şeması** (S-scheme) denir. $X$'ten $Y$'ye bir *$S$-morfizması*, $Y \to S$ ile bileşkesi $X$'in yapı morfizması olan bir $h : X \to Y$ morfizmasıdır. $S$-morfizmalarının kümesi için $\operatorname{Hom}_S(X, Y)$ yazarız. $S = \operatorname{Spec} A$ ise *$A$-şeması* ve *$A$-morfizması* da deriz.
:::

::: lean def:fpr-over
:::

@thm:aff-adjunction gereğince bir $A$-şeması, bir $A \to \Gamma(X, \mathcal{O}_X)$ homomorfizmasıyla birlikte bir $X$ şemasıdır. Demek ki bütün $\mathcal{O}_X(U)$ halkaları $A$-cebirleridir ve kısıtlamalar $A$-doğrusaldır. Bir morfizma, ancak ve ancak fonksiyonları geri çekmesi $A$-doğrusal ise bir $A$-morfizmasıdır. Bir cisim için bu, @rem:lrs-linear koşuludur. $S = \operatorname{Spec} k$ için @sec:schm-points kısmının $k$-şemalarını ve $k$-morfizmalarını elde ederiz. Her şema yalnız bir biçimde bir $\mathbb{Z}$-şemasıdır (@cor:aff-canonical-map) ve bütün morfizmalar $\mathbb{Z}$-morfizmalarıdır.

::: example ex:fpr-over (Üç taban üzerinde aynı şema)
$X = \operatorname{Spec}\mathbb{C}$ olsun. Kaç $X \to X$ morfizması vardır?

1. $\mathbb{C}$ üzerinde yalnız bir tane, birim morfizma, vardır.
2. $\mathbb{R}$ üzerinde iki tane, birim morfizma ve karmaşık eşlenik alma, vardır.
3. $\mathbb{Z}$ üzerinde her $\mathbb{C} \to \mathbb{C}$ cisim homomorfizması için bir tane vardır. Bunlardan sonsuz sayıda vardır.

Şimdi $X = \mathbb{A}^1_{\mathbb{C}} = \operatorname{Spec}\mathbb{C}[t]$ olsun. Bir $\operatorname{Spec}\mathbb{C} \to X$ $\mathbb{C}$-morfizması bir $c$ sayısı, $t$'nin görüntüsüdür. $\mathbb{Z}$ üzerinde bir morfizma, bir $\mathbb{C} \to \mathbb{C}$ homomorfizmasıyla birlikte bir sayıdır.
:::

Bir $S \to X$ $S$-morfizmasına $X \to S$'nin bir *kesiti* denir. Çemberin tam sayı çözümleri $C \to \operatorname{Spec}\mathbb{Z}$'nin kesitleridir. Bir $k$ cismi için $X \to \operatorname{Spec} k$'nin kesitleri, $k \to \kappa(x)$'in bir izomorfizma olduğu $x$ noktalarıdır (@prop:schm-points). Bunlara *$k$-rasyonel noktalar* denir ve bunlar $X(k)$ kümesini oluşturur.

## Lif çarpımı

$X$ ve $Y$, $S$-şemaları olsun. Noktaları, $X$'in bir noktası ile $Y$'nin bir noktasının ikilileri olan $S$-şemasını arıyoruz. Burada “nokta”, değerleri bir $T$ şemasında olan nokta demektir. Genel kavram F6'dadır (@def:lim-pullback).

::: definition def:fpr-fibre-product (Şemaların lif çarpımı)
$f : X \to S$ ve $g : Y \to S$ şemaların morfizmaları olsun. $X$ ve $Y$ için $S$ üzerinde bir **şemaların lif çarpımı** (fibre product of schemes), $f \circ p = g \circ q$ olan ve şu evrensel özelliği taşıyan $p : X \times_S Y \to X$ ve $q : X \times_S Y \to Y$ morfizmalarıyla birlikte bir $X \times_S Y$ şemasıdır. Her $T$ şeması ve $f \circ a = g \circ b$ olan bütün $a : T \to X$ ve $b : T \to Y$ morfizmaları için $p \circ h = a$ ve $q \circ h = b$ olan yalnız bir $h : T \to X \times_S Y$ morfizması vardır. $h = (a, b)$ yazarız.
:::

::: lean def:fpr-fibre-product
:::

Tanım, @fig:fpr-square içindeki karenin şemalar kategorisinde bir geri çekme olduğunu söyler. Değerleri $T$'de olan noktalar cinsinden, her $T$ şeması için bir
$$ (X \times_S Y)(T) \to X(T) \times_{S(T)} Y(T) , \qquad h \mapsto (p \circ h, q \circ h) , $$ {#eq:fpr-functor}
birebir eşlemesi vardır ve bu, $T$'ye göre doğaldır. Burada $X(T)$, bütün $T \to X$ morfizmalarının kümesidir. $X(k)$, yalnızca bir $X$ $k$-şeması ve $k$ cisminin kendisi için, @sec:schm-points kısmındaki gibi, $k$-morfizmaları anlamına gelir. Sağ tarafta kümelerin bir lif çarpımı vardır: $S(T)$'deki görüntüleri aynı olan $(a, b)$ ikilileri. $T$ bir $S$-şeması ise $S$-morfizmalarına kısıtlayabilir ve şunu elde ederiz:
$$ \operatorname{Hom}_S(T, X \times_S Y) = \operatorname{Hom}_S(T, X) \times \operatorname{Hom}_S(T, Y) . $$ {#eq:fpr-functor-base}
Demek ki $X \times_S Y$, $X$ ve $Y$'nin $S$-şemaları kategorisindeki çarpımıdır.

::: figure fig:fpr-square {fig=g13-fpr-square width=0.66}
Lif çarpımının evrensel özelliği. $S$ üzerinde uyuşan her $(a, b)$ ikilisi yalnız bir $h$ morfizmasından, kesikli oktan, gelir.
:::

Bir lif çarpımı, $p$ ve $q$'ya uyan biricik bir izomorfizma farkıyla biriciktir. Bu, $h$'nin biricikliği gereğince her geri çekme için geçerlidir. Sonraki kısım, her zaman var olduğunu ispatlar. Böyle bir izomorfizma için sık sık bir eşitlik işareti yazarız.

Yalnızca evrensel özellikten birkaç olgu çıkar. $X \times_S S = X$ ve $X \times_S Y = Y \times_S X$'tir. $u : X \to X'$ ve $v : Y \to Y'$ $S$-morfizmaları için $(u \circ p, v \circ q)$ ikilisiyle verilen bir $u \times v : X \times_S Y \to X' \times_S Y'$ morfizması vardır. İki birim morfizmanın ikilisi *köşegeni* verir:
$$ \Delta_X = (\mathrm{id}_X, \mathrm{id}_X) : X \to X \times_S X . $$ {#eq:fpr-diagonal}
Değerleri $T$'de olan noktalar üzerinde bu $a \mapsto (a, a)$'dır. Bölüm 6, iki orijinli doğruyu dışlamak için köşegeni kullanır. Bir $u : X \to Y$ $S$-morfizmasının bir $(\mathrm{id}_X, u) : X \to X \times_S Y$ *grafiği* vardır ve @exr:fpr-graph onu $Y$'nin köşegenine bağlar.

::: example ex:fpr-equal-functions (Bildiğiniz lif çarpımları)
1. $f_1, f_2 : X \to \mathbb{A}^1_{\mathbb{Z}}$, $X$ üzerinde iki fonksiyon olsun. $f_1$ ve $f_2$'nin $\mathbb{A}^1_{\mathbb{Z}}$ üzerindeki lif çarpımının $T$ değerli noktaları, $a^\flat(f_1) = b^\flat(f_2)$ olan $(a, b)$ ikilileridir. Bu, $f_1(x) = f_2(x')$ denkleminin $X$'in iki noktasındaki çözümüdür.
2. $S$, bir $S'$ şemasının bir açık alt şeması, $X$ ve $Y$ de $S$-şemaları olsun. İki $T \to S$ morfizması, ancak ve ancak $S'$'ye giden morfizmalar olarak eşitse eşittir. Demek ki $X \times_S Y = X \times_{S'} Y$'dir.
:::

Taban önemlidir. Tabanın halkası büyüdüğünde iki nokta daha çok bakımdan uyuşmalıdır, dolayısıyla çarpım küçülür. $\operatorname{Spec}\mathbb{C} \times_{\mathbb{C}} \operatorname{Spec}\mathbb{C}$'nin tek bir nokta olduğunu, $\mathbb{R}$ üzerindeki çarpımın iki noktası, $\mathbb{Q}$ üzerindeki çarpımın ise sonsuz sayıda noktası olduğunu göreceğiz. Burada $\times_{\mathbb{C}}$, $\times_{\operatorname{Spec}\mathbb{C}}$ yerine geçer.

::: check chk:fpr-base
1. $A$ bir halka olsun. Hangi $\mathbb{A}^1_A \to \mathbb{A}^1_A$ $A$-morfizmaları vardır?
2. Bütün $\operatorname{Spec}\mathbb{C} \to \operatorname{Spec}\mathbb{R}[t]$ $\mathbb{R}$-morfizmalarını bulun. Görüntüleri nelerdir?
3. Her $Y \to X$ morfizması için $X \times_X Y = Y$ olduğunu @eq:fpr-functor ile gösterin.
4. $u : X \to Y$ bir $S$-morfizması olsun. $u$, grafiğiyle belirlenir mi? Hangi bileşke $u$'yu geri verir?
:::
