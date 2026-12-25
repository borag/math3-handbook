---
title: Daldırılmış altmanifoldlar
source: content/G4-manifolds/03-submersions-immersions/07-sie-immersed.md
source_hash: "32eb231a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sekiz şekli ile yoğun doğru gömülü altmanifold değildir, ama birebir daldırmaların görüntüleridir ve onlara tanım kümesinin yapısını verebiliriz. Bu kısım böyle alt kümeleri adlandırır ve topoloji alt uzay topolojisi olmadığında neyin ters gittiğini gösterir.

## Tanım ve örnekler

::: definition def:sie-immersed-submanifold (Daldırılmış altmanifold)
Alt uzay topolojisi olması gerekmeyen bir topoloji ve bir pürüzsüz yapı ile donatılmış, $\iota \colon S \to M$ içerme dönüşümü bir pürüzsüz daldırma olan bir $S \subseteq M$ alt kümesine $M$'nin bir **daldırılmış altmanifold**u (immersed submanifold) denir.
:::

::: lean def:sie-immersed-submanifold
:::

Her gömülü altmanifold bir daldırılmış altmanifolddur. $F \colon P \to M$ birebir bir daldırma ise görüntüsü $F(P)$ bir daldırılmış altmanifolddur: $F(P)$'ye, $F \colon P \to F(P)$ birebir örten dönüşümünü bir difeomorfizma yapan topolojiyi ve pürüzsüz yapıyı verin. O zaman $F(P)$'nin içerme dönüşümü $F \circ F^{-1}$ olur ve bir daldırmadır. Tersine, her daldırılmış altmanifold, birebir $\iota$ daldırmasının görüntüsüdür. Yani daldırılmış altmanifoldlar, yapısı taşınmış olarak, birebir daldırmaların görüntüleridir.

Yapı, alt küme tarafından belirlenmez. $E$, $(-\pi, \pi)$ üzerinde $\beta(t) = (\sin 2t, \sin t)$ dönüşümünün görüntüsü olan sekiz şekli olsun. $(-\pi, \pi)$ üzerinde $\tilde\beta(t) = \beta(t + \pi) = (\sin 2t, -\sin t)$ dönüşümü de görüntüsü $E$ olan birebir bir daldırmadır. $\beta$ gibi, $t = 0$ anında orijinden geçer, ama öbür kol boyunca:
$$ \beta'(0) = (2, 1) , \qquad \tilde\beta'(0) = (2, -1) . $$
Böylece $E$'nin bir daldırılmış altmanifold olarak iki yapısı vardır: $E_\beta$ ve $E_{\tilde\beta}$. Bunların $T_{(0,0)}E$ teğet doğruları farklıdır. $E_\beta$'da orijin çevresindeki küçük bir yay, eğimi $1/2$ olan yaydır. $E_{\tilde\beta}$'da eğimi $-1/2$ olan yaydır. İkisi de alt uzay topolojisi değildir, çünkü @prop:sie-figure-eight gereğince iki dönüşümden hiçbiri, bu topolojiyle donatılmış $E$ üzerine bir homeomorfizma değildir.

@prop:sie-dense-line içindeki $\gamma(\mathbb{R}) \subseteq T^2$ yoğun doğrusu, boyutu $1$ olan bir daldırılmış altmanifolddur. Topolojisi $\mathbb{R}$'nin topolojisidir ve alt uzay topolojisinden çok uzaktır: $T^2$'nin her küçük açık diski, $\gamma(\mathbb{R})$ ile doğrunun sonsuz sayıda ayrık aralığında kesişir.

## Altmanifoldlara giden dönüşümler

$S \subseteq M$ bir altmanifold ve $G \colon P \to M$ değerleri $S$'de olan pürüzsüz bir dönüşüm olsun. $G$, $S$'ye giden bir dönüşüm olarak pürüzsüz müdür? Gömülü altmanifoldlar için cevap her zaman evettir. Daldırılmış altmanifoldlar için tek engel sürekliliktir.

::: theorem thm:sie-immersed-smooth (Altmanifoldlara giden dönüşümler) {lean="none: the proof needs the slice chart theorem, which this library has not stated yet"}
$S \subseteq M$ bir daldırılmış altmanifold ve $G \colon P \to M$, $G(P) \subseteq S$ olan pürüzsüz bir dönüşüm olsun.

1. $G$, $S$'ye giden bir dönüşüm olarak sürekliyse, $S$'ye giden bir dönüşüm olarak pürüzsüzdür.
2. $S$ gömülüyse, $G$, $S$'ye giden bir dönüşüm olarak süreklidir, dolayısıyla $S$'ye pürüzsüzdür.
:::

::: proof
*Madde 1.* $p \in P$ ve $q = G(p)$ olsun. $\iota$ daldırmasına uygulanan @cor:sie-local-forms gereğince $q$ noktasında $S$'nin bir $(U_0, \varphi_0)$ haritası ve $M$'nin $U_0 \subseteq V$ olan bir $(V, \psi)$ haritası vardır ve bunlarda $\psi \circ \iota \circ \varphi_0^{-1}(\mathbf{x}) = (\mathbf{x}, \mathbf{0})$ olur. $\pi$, ilk $k = \dim S$ koordinata izdüşüm olsun. $G$, $S$'ye sürekli olduğundan $W = G^{-1}(U_0)$ kümesi $p$'nin açık bir komşuluğudur. $p' \in W$ için $G(p')$ noktası $U_0$'dadır ve $\psi(G(p')) = \big( \varphi_0(G(p')), \mathbf{0} \big)$ olur. Böylece $W$ üzerinde şu eşitlik geçerlidir:
$$ \varphi_0 \circ G = \pi \circ \psi \circ G , $$
Sağ taraf pürüzsüzdür, çünkü $G$, $M$'ye pürüzsüzdür. Demek ki $G$, $p$ yakınında $S$'ye pürüzsüzdür.

*Madde 2.* $S$'nin topolojisi alt uzay topolojisi ise, $S$'ye giden bir dönüşüm ancak ve ancak $M$'ye giden bir dönüşüm olarak sürekliyse süreklidir; $G$ de böyledir.
:::

Madde 1'deki süreklilik koşulu sağlanmayabilir. $S = E_\beta$ ve değerleri $E$'de olan, $(-\pi, \pi)$ üzerinden $\mathbb{R}^2$'ye giden pürüzsüz $\tilde\beta$ dönüşümünü alın. $E_\beta$'ya giden bir dönüşüm olarak bu, $\beta \circ \tau$ dönüşümüdür. Burada $\tau = \beta^{-1} \circ \tilde\beta$ şöyledir:
$$ \tau(t) = t + \pi \text{, şu değerler için: } -\pi < t < 0 , \qquad \tau(0) = 0 , \qquad \tau(t) = t - \pi \text{, şu değerler için: } 0 < t < \pi . $$
$\tau$, $t = 0$ noktasında sıçrar. Bu yüzden $\tilde\beta$, $E_\beta$'ya sürekli değildir ve $\mathbb{R}^2$'ye pürüzsüz olduğu hâlde $E_\beta$'ya pürüzsüz değildir.

Madde 2, @sec:sie-submanifolds kısmındaki resmi tamamlar. Gömülü bir $S \subseteq M$ altmanifoldunun tek bir yapısı vardır ve $S$'ye giden pürüzsüz dönüşümler, değerleri $S$'de olan ve $M$'ye giden pürüzsüz dönüşümlerdir. Örneğin $t$'yi $z$ ekseni çevresinde $t$ açısıyla dönmeye götüren $\mathbb{R} \to SO(3)$ dönüşümü $SO(3)$'e pürüzsüzdür, çünkü dokuz elemanı $t$'nin pürüzsüz fonksiyonlarıdır. Pürüzsüz bir $F \colon M \to M'$ dönüşümünün, değerleri gömülü bir $S'$ altmanifoldunda olan, gömülü bir $S$ altmanifolduna kısıtlaması, $S \to S'$ dönüşümü olarak pürüzsüzdür, çünkü $F \circ \iota$ pürüzsüzdür.

::: check chk:sie-immersed
1. $E$'nin hangi noktalarında $E_\beta$ ve $E_{\tilde\beta}$ yapılarının teğet doğruları farklıdır?
2. Bir daldırılmış altmanifoldun her açık alt kümesi bir daldırılmış altmanifold müdür?
3. $S = E_\beta$ olsun. $(-\pi, \pi)$ aralığından $t \mapsto \beta(t/2)$ dönüşümü $S$'ye pürüzsüz müdür?
:::
