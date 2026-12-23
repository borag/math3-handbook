---
title: "İki Weyl grubu"
source: content/G12-lie-groups/08-maximal-tori/07-mtor-weyl-roots.md
source_hash: "9e383438"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $i\mathfrak{t}$'ye etki eden iki grup vardır. Biri, $G$ grubundan gelen $W = N(T)/T$'dir. Ötekini, $\alpha \in \Phi$ olan $s_\alpha$ yansımaları üretir. Bir kök sistemi için A9 buna [[weyl-group|Weyl grubu]] der. @thm:mtor-su2-root gereğince birinci grup ikincisini içerir.

$\{ H \in i\mathfrak{t} : \alpha(H) = 0 \}$ aynaları $i\mathfrak{t}$'yi parçalara böler. $\{ H : \alpha(H) \ne 0 \text{, şu köklerin her biri için: } \alpha \in \Phi \}$ kümesinin bağlantılı bileşenleri, $i\mathfrak{t}$'nin [[weyl-chamber|odalarıdır]]. Her birini $\alpha(H)$ sayılarının işaretleri verir, dolayısıyla her oda konvekstir. $G$ bir simit ise ayna yoktur ve tek oda $i\mathfrak{t}$'dir.

::: theorem thm:mtor-weyl-roots (İki Weyl grubu çakışır) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
$T$, kompakt bağlantılı bir $G$ Lie grubunun bir maksimal simidi olsun.

1. $W$'yi, $\alpha \in \Phi$ olan $s_\alpha$ yansımaları üretir.
2. $i\mathfrak{t}$'nin iki $C$ ve $C'$ odası için $wC = C'$ olan tam olarak bir $w \in W$ vardır. Demek ki $|W|$, odaların sayısıdır.
3. $W$, ancak ve ancak $G$ bir simit ise aşikârdır.
:::

::: proof
*A9 ile karşılaştırma.* $W'$, $s_\alpha$'ların ürettiği grup olsun. $W'$'nün odalar üzerinde geçişli etki ettiğini gösteririz. $\Phi$ boş ise bir tek oda vardır. Değilse $\mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s}$, @prop:mtor-roots-a9 önermesindeki gibi olsun. Bütün kökler $\mathfrak{z}$ üzerinde $0$'dır ve her $\alpha^\vee$, bir parantez olduğundan $i\mathfrak{t}_{\mathfrak{s}}$'dedir. Demek ki $W'$, $i\mathfrak{z}$'nin her noktasını sabit bırakır ve her oda, $i\mathfrak{z}$ ile $i\mathfrak{t}_{\mathfrak{s}}$'nin bir odasının toplamıdır. A9, $\mathfrak{s}_{\mathbb{C}}$'nin köklerinin $E$ gerçek germesinde, @thm:rtsp-euclidean teoreminin iç çarpımıyla çalışır. $\gamma \in E$'ye, bütün $\alpha \in \Phi$ için $\alpha(H) = (\gamma, \alpha)$ olan $H \in i\mathfrak{t}_{\mathfrak{s}}$ karşılık gelir. Bu bir izomorfizmadır, çünkü kökler $i\mathfrak{t}_{\mathfrak{s}}$'nin dual uzayını gerer (@thm:rtsp-euclidean, 1. madde). Bu izomorfizma @def:rsys-chamber tanımının odalarını $i\mathfrak{t}_{\mathfrak{s}}$'nin odalarına, $\alpha$'nın $E$'deki yansımasını da $s_\alpha$'ya götürür. @thm:wgrp-regular gereğince $W'$ grubu odalar üzerinde geçişlidir.

*Bir odayı yalnızca $e$ korur.* Yeni adım budur. Bir $C$ odası için $uC = C$ olan bir $u \in W$ alın ve $m$, $u$'nun mertebesi olsun. $v_0 \in C$ alın ve şunu koyun:
$$ v = \frac1m\big( v_0 + uv_0 + \dots + u^{m-1}v_0 \big) . $$ {#eq:mtor-average}
$C$ konveks olduğundan $v \in C$'dir. Demek ki $uv = v$ ve bütün $\alpha \in \Phi$ için $\alpha(v) \ne 0$'dır. $S$, $\{ \exp(isv) : s \in \mathbb{R} \}$'nin kapanışı olsun. $T$'nin içinde bir simittir. $G$'nin bir elemanı, ancak ve ancak bütün $\exp(isv)$'lerle değişmeli ise $S$ ile değişmelidir. Demek ki $Z_G(S)$'nin Lie cebiri, $[v, X] = 0$ olan $X \in \mathfrak{g}$'lerden oluşur. $v$'de hiçbir kök $0$ olmadığından, @eq:mtor-root-spaces gereğince bunun karmaşıklaştırması $\mathfrak{t}_{\mathbb{C}}$'dir. Demek ki $Z_G(S)$'nin Lie cebiri $\mathfrak{t}$'dir. @thm:mtor-centralizer gereğince $Z_G(S)$ grubu bağlantılıdır ve buradan $Z_G(S) = T$'dir. $u = nT$ olsun. O zaman $n\exp(isv)n^{-1} = \exp(is\,uv) = \exp(isv)$'dir, dolayısıyla $n \in Z_G(S) = T$'dir. Bu, $u = e$ demektir.

*Madde 1, 2 ve 3.* $w \in W$ ve $C$ bir oda olsun. $W$ grubu kökleri permüte eder, dolayısıyla $wC$ bir odadır. $w'wC = C$ olan bir $w' \in W'$ vardır. Son adım gereğince $w'w = e$'dir, dolayısıyla $w = w'^{-1} \in W'$'dür. Bu, 1. maddedir. 2\. madde iki adımdan çıkar. $G$ bir simit değilse bir $\alpha$ kökü vardır ve $s_\alpha \ne e$, $W$'dedir.
:::

Demek ki A9'un Weyl grupları üzerine sonuçları $W$ için geçerlidir. Bir $C$ odası seçin. $C$ üzerinde pozitif olan kökler $\Phi^+$ pozitif kökleridir ve bunlardan iki pozitif kökün toplamı olmayanlar bir $\{\alpha_1, \dots, \alpha_\ell\}$ [[root-system-base|tabanı]] oluşturur. $W$'yi $s_{\alpha_1}, \dots, s_{\alpha_\ell}$ yansımaları üretir (@thm:wgrp-generated). $W$'nin $i\mathfrak{t}$'deki her yörüngesi, $\overline{C}$ kapalı odasıyla tek bir noktada kesişir (@prop:wgrp-fundamental-domain).

::: example ex:mtor-weyl-orbit (Bir noktanın yörüngesi)
$G = SU(3)$ ve $a + b + c = 0$ ile $H = \operatorname{diag}(a, b, c)$ olsun. $WH$ yörüngesi, aynı elemanları herhangi bir sırada taşıyan köşegen matrislerden oluşur. $a, b, c$ birbirinden farklı ise altı noktası vardır. Bunlardan tam olarak ikisi aynı ise $H$ bir aynanın üzerindedir ve yörüngenin üç noktası vardır. $H = 0$ için bir noktası vardır. @fig:mtor-weyl bir yörüngeyi ve üç aynayı gösterir. Altı odanın her birinde, yörüngenin altı noktasından biri bulunur.

$SO(5)$ grubunun düzlemde $\theta_1 = 0$, $\theta_2 = 0$, $\theta_1 = \theta_2$ ve $\theta_1 = -\theta_2$ olmak üzere dört aynası, dolayısıyla sekiz odası vardır. Bunlar, açıların Kısım 8.1'deki sekiz değişikliğine aittir. $W$, bir karenin simetri grubudur.
:::

::: figure fig:mtor-weyl {fig=g12-mtor-weyl width=0.6}
$SU(3)$'ün $i\mathfrak{t}$ düzlemi, üç kök çiftinin aynalarıyla. Altı nokta, bir $H$'nin $W$ altındaki görüntüleridir. Gölgeli oda $\theta_1 > \theta_2 > \theta_3$'tür. Kesikli altıgen komşuları birleştirir ve kenarlarının her biri bir aynaya diktir.
:::

::: example ex:mtor-inverse (Tersine eşlenik olan elemanlar)
@prop:mtor-conjugate-in-t gereğince $T$'nin $t$ ve $t^{-1}$ elemanları, ancak ve ancak bir $w \in W$ için $wt = t^{-1}$ ise $G$'de eşleniktir. Bir $t$ topolojik üreteci için bu, $w$'nin $i\mathfrak{t}$'ye $-1$ olarak etki ettiğini söyler. Demek ki $G$'nin her elemanı, ancak ve ancak $-1$, $W$'de ise kendi tersine eşleniktir. $SO(5)$ ve $Sp(n)$ için, bütün işaretlerin değiştirilmesiyle, $-1$, $W$'dedir. $SU(3)$ için değildir: hiçbir permütasyon $\operatorname{diag}(3, -1, -2)$'yi $\operatorname{diag}(-3, 1, 2)$'ye götürmez.
:::

Aynı ispat Lie cebirinin elemanları için de işler. $\operatorname{Ad}(g)H = H'$ olan $H, H' \in i\mathfrak{t}$ alın. @prop:mtor-conjugate-in-t önermesinden sonraki açıklamadaki $M$ kümesi olarak $\{ \exp(isH) \}$'nin kapanışını kullanın. O zaman bir $w \in W$ için $wH = H'$'dür. @prop:mtor-maximal ve @thm:mtor-conjugacy gereğince her $X \in \mathfrak{g}$, $\mathfrak{t}$'nin bir elemanına eşleniktir. Demek ki $G$'nin $\mathfrak{g}$ üzerindeki yörüngeleri $\overline{C}$ kapalı odasının noktalarına karşılık gelir.

::: check chk:mtor-weyl-roots
1. $SO(4)$'ün kaç odası vardır? Weyl grubunun elemanlarını listeleyin.
2. $\operatorname{diag}(1, 1, -2)$'nin, $SU(3)$'ün Weyl grubu altındaki yörüngesinin kaç noktası vardır? $W$'nin hangi elemanları bu noktayı sabit bırakır?
3. $G = SU(2) \times SU(2) \times U(1)$ için $W$'yi bulun ve odaları betimleyin.
:::
