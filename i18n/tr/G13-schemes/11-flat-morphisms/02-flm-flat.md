---
title: "Düz morfizmalar"
source: content/G13-schemes/11-flat-morphisms/02-flm-flat.md
source_hash: "33efadad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Saplar üzerinde tanım

$f : X \to S$ şemaların bir morfizması ve $s = f(x)$ olmak üzere $x \in X$ olsun. $f^\flat_x : \mathcal{O}_{S,s} \to \mathcal{O}_{X,x}$ homomorfizması, her $\mathcal{O}_X$-modülünün $x$'teki sapını $\mathcal{O}_{S,s}$ üzerinde bir modül yapar.

::: definition def:flm-flat (Düz morfizma)
$\mathcal{F}$ bir $\mathcal{O}_X$-modülleri demeti olsun. $\mathcal{F}_x$, $\mathcal{O}_{S,f(x)}$ üzerinde düz bir modül ise $\mathcal{F}$, *$x$'te $S$ üzerinde düzdür*. Bu her $x \in X$'te geçerliyse $\mathcal{F}$, *$S$ üzerinde düzdür*. $\mathcal{O}_X$, $S$ üzerinde düz ise $f$ morfizmasına **düz morfizma** (flat morphism) denir. Bu durumda, $s \in S$ olmak üzere $X_s$ liflerine de $S$ üzerinde bir **düz aile** (flat family) deriz.
:::

::: lean def:flm-flat
:::

Hesaplar için afin açık kümelerin halkalarına ihtiyacımız vardır.

::: proposition prop:flm-affine (Afin test) {lean="none: Mathlib has the statement only for the structure sheaf, not for a quasi-coherent sheaf"}
$f : X \to S$ bir morfizma ve $\mathcal{F}$, $X$ üzerinde bir kuazi koherent demet olsun. Aşağıdakiler denktir.

1. $\mathcal{F}$, $S$ üzerinde düzdür.
2. $f(U) \subseteq V$ olan bütün $U \subseteq X$ ve $V \subseteq S$ afin açık kümeleri için $\mathcal{F}(U)$ modülü $\mathcal{O}_S(V)$ üzerinde düzdür.
3. $X$'i örten öyle $U_i$ afin açık kümeleri ve $S$'nin öyle $V_i \supseteq f(U_i)$ afin açık kümeleri vardır ki her $\mathcal{F}(U_i)$, $\mathcal{O}_S(V_i)$ üzerinde düzdür.
:::

::: proof
$f(U) \subseteq V$ olmak üzere $U = \operatorname{Spec} B$ ve $V = \operatorname{Spec} A$, ayrıca $M = \mathcal{F}(U)$ olsun. Bir $x \in U$ noktası $B$'nin bir $\mathfrak{q}$ asalıdır. $A$'nın bir $\mathfrak{p}$ asalının üzerindedir ve $\mathcal{F}_x = M_{\mathfrak{q}}$'dur. $M$'nin $A$ üzerinde ancak ve ancak bütün $\mathfrak{q}$'lar için $M_{\mathfrak{q}}$, $A_{\mathfrak{p}}$ üzerinde düz ise düz olduğunu gösteriyoruz. Bu, önermeyi ispatlar, çünkü 1. koşul yalnızca noktalarla ilgilidir.

$N' \to N$, $A$-modüllerinin birebir bir homomorfizması ve $K$, $N' \otimes_A M \to N \otimes_A M$'nin çekirdeği olsun. Bu, $B$-modüllerinin bir homomorfizmasıdır, dolayısıyla $K$ bir $B$-modülüdür. Yerelleştirme iki yandan tamdır, dolayısıyla $K_{\mathfrak{q}}$ şunun çekirdeğidir:
$$ N' \otimes_A M_{\mathfrak{q}} \to N \otimes_A M_{\mathfrak{q}} . $$ {#eq:flm-stalk-kernel}
$A \setminus \mathfrak{p}$'nin elemanları $M_{\mathfrak{q}}$ üzerinde tersinir elemanlar olarak etki eder. Demek ki @eq:flm-stalk-kernel aynı zamanda $N'_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{q}} \to N_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{q}}$ dönüşümüdür.

Bütün $M_{\mathfrak{q}}$'lar $A_{\mathfrak{p}}$ üzerinde düz ise, $N'_{\mathfrak{p}} \to N_{\mathfrak{p}}$ birebir olduğundan, bütün $K_{\mathfrak{q}}$'lar $0$'dır. Demek ki $K = 0$'dır (@prop:lclz-exact-local) ve $M$ düzdür. Tersine, $M$, $A$ üzerinde düz ve $N' \to N$, $A_{\mathfrak{p}}$-modüllerinin birebir bir homomorfizması olsun. O zaman $N'_{\mathfrak{p}} = N'$ ve $N_{\mathfrak{p}} = N$'dir. $A$-modüllerinin bir homomorfizması olarak $N' \to N$ için $K = 0$'dır, dolayısıyla $K_{\mathfrak{q}} = 0$'dır. Bu yüzden $M_{\mathfrak{q}}$, $A_{\mathfrak{p}}$ üzerinde düzdür.
:::

$X = \operatorname{Spec} B$ ve $S = \operatorname{Spec} A$ için morfizma, ancak ve ancak $A \to B$ bir düz halka homomorfizması ise düzdür (@def:flt-flat-hom). Demek ki A7'nin bütün örnekleri burada da örnektir. $\mathbb{A}^n_S$ afin uzayları ve $\mathbb{P}^n_S$ projektif uzayları $S$ üzerinde düzdür, çünkü polinom halkaları serbesttir. Bir cismin spektrumuna giden her morfizma düzdür.

## Bileşke ve taban değişimi

::: proposition prop:flm-permanence (Bileşke ve taban değişimi)
1. Açık daldırmalar düzdür. $f : X \to Y$, $x$'te düz ve $g : Y \to S$, $f(x)$'te düz ise $g \circ f$, $x$'te düzdür.
2. $X \to S$ bir morfizma ve $\mathcal{F}$, $X$ üzerinde, $S$ üzerinde düz olan bir kuazi koherent demet olsun. Her $T \to S$ morfizması için $\mathcal{F}$'nin $X_T = X \times_S T$'ye geri çekmesi $T$ üzerinde düzdür. Özel olarak, $X \to S$ düz ise $X_T \to T$ düzdür.
:::

::: proof
1. Bir açık daldırma saplar üzerinde izomorfizmalar verir. İkinci iddia, $\mathcal{O}_{S,g(f(x))} \to \mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x}$ sapları için @prop:flt-base-change önermesinin 2. maddesidir.
2. $X_T$ şeması, $\operatorname{Spec} B \subseteq X$ ve $\operatorname{Spec} A' \subseteq T$, $\operatorname{Spec} A \subseteq S$'nin içine gitmek üzere, $\operatorname{Spec} B \otimes_A A'$ afin kümeleriyle örtülür. Böyle bir küme üzerinde geri çekme, $M = \mathcal{F}(\operatorname{Spec} B)$ ile $M \otimes_B (B \otimes_A A') = M \otimes_A A'$ modülüne aittir. Bu modül, @prop:flt-base-change önermesinin 1. maddesi gereğince $A'$ üzerinde düzdür.
:::

::: lean prop:flm-permanence
:::

Düz bir morfizmanın tabanın her noktasına ulaşması gerekmez.

::: definition def:flm-faithfully-flat (Sadık düz morfizma)
Şemaların düz ve örten olan bir morfizmasına **sadık düz morfizma** (faithfully flat morphism) denir.
:::

::: lean def:flm-faithfully-flat
:::

@thm:flt-faithful gereğince $\operatorname{Spec} B \to \operatorname{Spec} A$, ancak ve ancak $B$ bir sadık düz $A$-modülü ise sadık düzdür. Örten morfizmalar taban değişimi altında örten kalır (@exr:fpr-surjective), dolayısıyla sadık düz morfizmalar da sadık düz kalır.

::: example ex:flm-half (Düz olan ve sadık düz olmayan)
$\operatorname{Spec}\mathbb{Z}[1/2] \to \operatorname{Spec}\mathbb{Z}$ morfizması düzdür ve $(2)$ noktasına ulaşmaz. Demek ki sadık düz değildir. $N = \mathbb{Z}/2$ modülü $N \otimes \mathbb{Z}[1/2] = 0$ olur ve onu yukarıda göremeyiz. Şimdi $B = \mathbb{Z}[1/2] \times \mathbb{Z}[1/3]$ alın. Spektrumu, $\operatorname{Spec}\mathbb{Z}$'yi örten $D(2)$ ve $D(3)$ açık kümelerinin ayrık birleşimidir. Demek ki $\mathbb{Z} \to B$ sadık düzdür. Aynı biçimde, bir şemanın her açık örtüsü, üyelerinin ayrık birleşiminden bir sadık düz morfizma verir.
:::

## Bir eğri üzerinde aileler

Bir eğri üzerinde düzlüğü görebiliriz. $C$, boyutu $1$ olan düzenli (@def:smo-regular) bir Noether tamlık şeması ve $\eta$ jenerik noktası olsun. $\mathbb{A}^1_k$, $\mathbb{P}^1_k$, $\operatorname{Spec}\mathbb{Z}$ ve bir ayrık değerleme halkasının spektrumu örnektir. $C$'nin boş olmayan her afin açık kümesi, bir $A$ Dedekind bölgesi için $\operatorname{Spec} A$'dır: $A$'nın yerel halkaları cisim ya da ayrık değerleme halkasıdır (@prop:rlr-dimension-one), dolayısıyla $A$ tam kapalıdır (@prop:intx-normal-local).

::: proposition prop:flm-curve (Düzenli bir eğri üzerinde düz) {lean="none: the proof is long and is left to a later pass"}
$f : X \to C$, yukarıdaki gibi bir $C$ şemasına giden bir morfizma olsun.

1. $X$ bir tamlık şeması olsun. O zaman $f$, ancak ve ancak $f(X)$, $C$'de yoğun ise düzdür.
2. $X$ yerel Noether olsun. O zaman $f$, ancak ve ancak $X$'in her $\operatorname{Spec} B$ afin açık kümesi için $B$'nin bütün ilişkili asalları $\eta$'ya gidiyorsa düzdür.
3. $X$ yerel Noether ve indirgenmiş olsun. O zaman $f$, ancak ve ancak $X$'in her indirgenemez bileşeninin $C$'deki görüntüsü yoğun ise düzdür.
:::

::: proof
@prop:flm-affine gereğince, $X$'in, $\operatorname{Spec} A \subseteq C$'nin içine giden $\operatorname{Spec} B \ne \varnothing$ afin açık kümeleri üzerinde çalışabiliriz. @prop:flt-dedekind gereğince $B$, $A$ üzerinde, ancak ve ancak sıfırdan farklı hiçbir $a \in A$, $B$ üzerinde sıfır bölen değilse düzdür. Burada $B$'nin bir asalı, sıfırdan farklı hiçbir $a \in A$'nın görüntüsünü içermiyorsa $\eta$'ya gider.

1. Şimdi $B$ bir tamlık bölgesidir, dolayısıyla koşul $A \to B$'nin birebir olduğunu söyler. Bu, $B$'nin $(0)$ asalının, yani $X$'in $\xi$ jenerik noktasının, $\eta$'ya gittiği anlamına gelir. $f(X) \subseteq \overline{\{f(\xi)\}}$ olduğundan bu, ancak ve ancak $f(X)$ yoğun ise geçerlidir.
2. $B$ üzerindeki sıfır bölenler, ilişkili asalların elemanlarıdır (@thm:pdec-zero-divisors). Demek ki koşul, hiçbir ilişkili asalın sıfırdan farklı bir $a$'nın görüntüsünü içermediğini söyler. İlişkili asallar yerelleştirmeyle uyumludur (@prop:pdec-ass-exact), dolayısıyla bir afin örtünün üyelerini test etmek yeter.
3. İndirgenmiş bir $B$ Noether halkasında $\mathfrak{q}_1, \dots, \mathfrak{q}_r$ minimal asallarının kesişimi $0$'dır. Demek ki $B$, $\prod_i B/\mathfrak{q}_i$'nin bir alt modülüdür ve ilişkili asallar minimal olanlardır (@prop:pdec-ass-exact). Bunlar, $\operatorname{Spec} B$ ile kesişen bileşenlerin jenerik noktalarıdır. 1\. maddedeki gibi, bir bileşenin görüntüsü, ancak ve ancak jenerik noktası $\eta$'ya gidiyorsa yoğundur.
:::

@fig:flm-curve, 3. maddenin nasıl bozulduğunu gösterir: tek bir lifin içinde bulunan bir bileşen, öteki liflerin limitinde değildir.

::: figure fig:flm-curve {fig=g13-flm-curve width=0.95}
$t$-doğrusu üzerinde iki yüzey. Solda: $xy = t$ yüzeyi indirgenemezdir ve doğru üzerinde düzdür. Sağda: $ty = 0$ yüzeyinin iki bileşeni vardır. $t = 0$ düzlemi tek bir lifin içindedir, dolayısıyla bu yüzey doğru üzerinde düz değildir. Kalın çizgiler liflerdir.
:::

::: example ex:flm-embedded (Görmediğiniz bir bileşen)
$B = k[t, y]/(ty, y^2)$ olsun. $B$'nin spektrumunun noktaları $t$-doğrusunun noktalarıdır ve $B_{\mathrm{red}} = k[t]$, $k[t]$ üzerinde düzdür. Ama $y \neq 0$ ve $ty = 0$ olduğundan $B$ düz değildir. $B$'nin ilişkili asalları $(y)$ ve $(t, y)$'dir ve ikincisi $t = 0$ üzerinde bir gömülü noktadır.
:::

Önermenin düzenli bir eğriye ihtiyacı vardır. Düğümlü bir eğrinin normalleştirmesi tamlık şeması olan eğrilerin bir morfizmasıdır, sonlu ve örtendir, ama düz değildir (@exr:flm-node). Patlatmanın gösterdiği gibi, boyutun $1$ olmasına da ihtiyacı vardır.

::: check chk:flm-flat
1. $\operatorname{Spec} A/I \to \operatorname{Spec} A$ kapalı daldırması $A = \mathbb{Z}$ ve $I = (6)$ için düz müdür? Ya $A = \mathbb{Z} \times \mathbb{Z}$ ve $I = 0 \times \mathbb{Z}$ için?
2. $\operatorname{Spec}\mathbb{Z}[x]/(nx - 1) \to \operatorname{Spec}\mathbb{Z}$ hangi $n \ge 0$ için düzdür ve hangi $n$ için sadık düzdür?
3. $\operatorname{Spec} k[t, x, y]/(txy)$'nin hangi bileşenleri vardır? $t$-doğrusu üzerinde düz müdür?
4. $X \to S$ düz ve $T \to S$ bir kapalı daldırma olsun. $X_T \to X$ düz müdür?
:::
