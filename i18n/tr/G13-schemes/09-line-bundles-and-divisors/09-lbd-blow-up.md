---
title: "Yine patlatma"
source: content/G13-schemes/09-line-bundles-and-divisors/09-lbd-blow-up.md
source_hash: "c915d1ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tersinir hâle gelen bir ideal

$Z$, $X$'in, ideal demeti $\mathcal{I}$ olan bir kapalı alt şeması ve $f : T \to X$ bir morfizma olsun. $f^{-1}(Z) = Z \times_X T$ kapalı alt şemasının ideal demeti için $\mathcal{I}\mathcal{O}_T$ yazarız. Afin kümeler üzerinde, $A \to C$ ve $I \subseteq A$ için, bu $IC$ idealidir. $f^\ast\mathcal{I} \to \mathcal{O}_T$'nin görüntüsüdür. Aşağıdaki örneğin gösterdiği gibi iki demet farklı olabilir.

::: theorem thm:lbd-blow-up (Patlatmanın evrensel özelliği) {lean="none: the statement uses blow-ups, which Mathlib does not have"}
$X$ bir Noether şeması, $Z$, ideal demeti $\mathcal{I}$ olan bir kapalı alt şema ve $b : \operatorname{Bl}_Z X \to X$ patlatma olsun.

1. $b^{-1}(Z)$ istisnai böleni, $\operatorname{Bl}_Z X$ üzerinde bir efektif Cartier bölenidir.
2. $T$ bir şema ve $f : T \to X$, $f^{-1}(Z)$'nin $T$ üzerinde bir efektif Cartier böleni olduğu bir morfizma olsun. O zaman $b \circ g = f$ olan yalnız bir $g : T \to \operatorname{Bl}_Z X$ morfizması vardır.
:::

Demek ki $Z$'nin ideali $\operatorname{Bl}_Z X$ üzerinde tersinir olur ve onu tersinir yapan her morfizma, yalnız bir biçimde, $b$ üzerinden geçer. Bu, **patlatmanın evrensel özelliği**dir (universal property of the blow-up). $\operatorname{Bl}_Z X$'i, $X$ üzerinde biricik bir izomorfizma farkıyla belirler.

::: proof
1. $I = \Gamma(\operatorname{Spec} A, \mathcal{I})$ olan bir $\operatorname{Spec} A$ afin açık kümesi üzerinde patlatma, $a \in I$ olan $\operatorname{Spec} A[I/a]$ kümeleriyle örtülür. Orada $I \cdot A[I/a]$, sıfır bölen olmayan $a$ ile üretilir (@prop:prj-blow-up-pieces).
2. *Biriciklik.* $g$ ve $g'$ böyle iki morfizma olsun. $X$'in her afin açık kümesi üzerinde $b$ morfizması hastır, dolayısıyla $b$ ayrılmıştır. @prop:vlc-graph gereğince $T$'nin öyle bir $F$ kapalı alt şeması vardır ki bir $h : T' \to T$ morfizması, ancak ve ancak $gh = g'h$ ise $F$ üzerinden çarpanlanır. $X \setminus Z$ üzerinde $b$ morfizması bir izomorfizmadır. Demek ki $T \setminus f^{-1}(Z)$ üzerinde $g = g'$'dür. $\operatorname{Spec} C \subseteq T$, $\mathcal{I}\mathcal{O}_T$'nin sıfır bölen olmayan bir $c \in C$ elemanıyla üretildiği bir açık küme ve $J \subseteq C$, $F$'nin ideali olsun. O zaman $\operatorname{Spec} C_c$, $F$ üzerinden çarpanlanır, dolayısıyla $J$, $C_c$'de $0$'a gider. $C \to C_c$ dönüşümü birebirdir. Bu yüzden $J = 0$'dır. Demek ki $F = T$ ve $g = g'$'dür.

   *Varlık.* $T$ şeması, $f$'nin, $X$'in bir $\operatorname{Spec} A$ afin açık kümesinin içine gönderdiği $T'$ açık kümeleriyle örtülür. Varsayım $T'$'nün her açık alt kümesi için geçerlidir. Demek ki biriciklik gereğince $T'$ kümeleri üzerindeki morfizmalar ortak kısımlarda uyuşur ve yapışırlar. Bu yüzden $X = \operatorname{Spec} A$ alabiliriz. $I = (a_0, \dots, a_r)$ olsun. $a_i$'lerin görüntüleri, $\mathcal{I}\mathcal{O}_T$ tersinir demetinin onu üreten kesitleridir. @thm:lbd-maps gereğince $A$ üzerinde bir $\varphi = (a_0 : \dots : a_r) : T \to \mathbb{P}^r_A$ morfizması verirler. Patlatma, $\mathbb{P}^r_A$'nın, $A[x_0, \dots, x_r] \to A[It]$, $x_i \mapsto a_it$, homomorfizmasının $K$ çekirdeğine ait olan kapalı alt şemasıdır. $T_{a_i}$, $a_i$'nin $\mathcal{I}\mathcal{O}_T$'yi ürettiği açık küme olsun. Onun üzerinde $e_j = a_j/a_i$ olsun; öyle ki $\mathcal{O}_T$'de $e_ja_i = a_j$'dir. $P \in K$, $d$ dereceli homojen olsun. O zaman $A$'da $P(a_0, \dots, a_r) = 0$'dır, dolayısıyla $T_{a_i}$ üzerinde $a_i^dP(e_0, \dots, e_r) = 0$'dır. Orada $a_i$, $\mathcal{I}\mathcal{O}_T$'nin bir tabanıdır, dolayısıyla sıfır bölen değildir. Bu yüzden $P(e_0, \dots, e_r) = 0$'dır. Patlatmanın $U_i$ üzerindeki ideali $P/x_i^d$ elemanlarıyla üretilir ve $\varphi$ onları $0$'a gönderir. Demek ki $\varphi$ patlatma üzerinden çarpanlanır.
:::

$\mathcal{I}$, $X$ üzerinde tersinir ise $X$'in birim dönüşümünün 2. maddedeki özelliği vardır, dolayısıyla $b$ bir izomorfizmadır. Bu, yine @exr:prj-principal alıştırmasıdır. $\mathcal{I}$ nilpotent ise, örneğin $Z = X$ ise, $\mathcal{I}\mathcal{O}_T$'nin yerel bir $c$ üreteci nilpotenttir. Yalnızca halka $0$ ise sıfır bölen değildir. Demek ki biricik $T$ boş şemadır ve bu patlatmadır.

## Orijinde düzlem

::: example ex:lbd-blow-up-plane (Evrensel özellikten düzlem)
$X = \mathbb{A}^2_k = \operatorname{Spec} k[x, y]$, $Z$ orijin ve $\widetilde{X} = \operatorname{Bl}_Z X$ olsun.

*$\widetilde{X}$'e giden morfizmalar.* Bir $f : T \to X$ morfizması, $T$ üzerinde bir $(x, y)$ fonksiyonlar ikilisidir. $T$ üzerinde yerel olarak fonksiyonlardan biri ötekini bölüyor ve sıfır bölen değilse $\widetilde{X}$ üzerinden geçer. $t \mapsto (t^2, t^3)$ eğrisi için ideal $(t^2, t^3) = (t^2)$'dir. Demek ki eğri patlatma üzerinden, $y = sx$ olan $\operatorname{Spec} k[x, s]$ parçasında, $t \mapsto (x, s) = (t^2, t)$ olarak geçer. Sivri nokta, $x = 0$ istisnai bölenine değen pürüzsüz bir eğri olmuştur (@fig:lbd-blow-up). $X$'in birim dönüşümü $\widetilde{X}$ üzerinden geçmez, çünkü $(x, y)$ tersinir değildir.

*İzdüşüm genişler.* $x$ ve $y$ kesitleri $\mathcal{I}\mathcal{O}_{\widetilde{X}} = \mathcal{O}_{\widetilde{X}}(-E)$ tersinir demetini üretir. Demek ki $E$ dışında $(x : y)$ olan bir $\widetilde{X} \to \mathbb{P}^1_k$ morfizması verirler. $E$ üzerinde bu bir $E \to \mathbb{P}^1_k$ izomorfizmasıdır ve $\mathcal{O}_{\widetilde{X}}(-E)|_E = \mathcal{O}(1)$'dir. Aynı yolla @ex:lbd-projection örneğinin izdüşümü, $\mathbb{P}^2_k$'nin taban noktasındaki patlatması üzerinde bir morfizma olur.

*Geri çekme ideal değildir.* $B = k[x, s]$ olmak üzere $\operatorname{Spec} B$ üzerinde $b^\ast\mathcal{I}$'nın modülü $(x, y) \otimes_{k[x, y]} B$'dir. $x$ ve $y$'ye ait olan $e_1, e_2$ üreteçleri ve tek bir $ye_1 = xe_2$ bağıntısı vardır. $y = sx$ olduğundan bu, $x(se_1 - e_2) = 0$'dır. $se_1 - e_2$ elemanı $0$ değildir ve $x$ onu sıfırlar. $\mathcal{I}\mathcal{O}_{\widetilde{X}}$'te, yani $xB$ idealinde, $sx - y = 0$ olur. Demek ki $b^\ast\mathcal{I}$ tersinir değildir.
:::

::: figure fig:lbd-blow-up {fig=g13-lbd-blow-up width=0.95}
Doğrudan düzleme giden $f(t) = (t^2, t^3)$ dönüşümü patlatma üzerinden geçer. Ortada, patlatmanın koordinatları $x$ ve $s = y/x$ olan parçası, $g(t) = (t^2, t)$ kaldırması ve $E$ istisnai böleniyle görülür. Yatay $s = c$ doğruları, sağda, orijinden geçen $y = cx$ doğrularına gider. $t = 0$ noktası $E$'nin $s = 0$ noktasına, yani sivri noktanın teğetinin yönüne gider.
:::

$k$ üzerinde sonlu tipli bir $X$ şeması üzerindeki bir $V \subseteq \Gamma(X, \mathcal{L})$ doğrusal sistemi için $V$'deki kesitler, tek bir $\mathcal{B}$ ideal demeti için $\mathcal{B}\mathcal{L} \subseteq \mathcal{L}$'yi üretir. Onun sıfır kümesi taban noktalarının kümesidir. $b : \widetilde{X} \to X$ ile $\mathcal{B}$'yi patlatın. O zaman kesitlerin geri çekmeleri $\mathcal{B}\mathcal{O}_{\widetilde{X}} \otimes b^\ast\mathcal{L}$ tersinir demetini üretir. Demek ki $V$'nin taban noktaları dışında verdiği, $\mathbb{P}^n_k$'ye giden morfizma $\widetilde{X}$'in tamamına genişler.

::: check chk:lbd-blow-up
1. $(p, q) \mapsto (p, pq)$, $(p, q) \mapsto (p, q^2)$ ve $(p, q) \mapsto (pq, pq)$ ile verilen $\mathbb{A}^2_k \to \mathbb{A}^2_k$ morfizmalarından hangileri orijinin patlatması üzerinden geçer?
2. $Z$, $\operatorname{Spec} k[x]/(x^2)$'nin orijini olsun. Patlatmayı evrensel özellikten bulun.
3. $f^{-1}(Z)$, $T$'nin tamamı ise teoremdeki biriciklik neden bozulur? İki $g$ morfizması olan bir örnek verin.
4. $t \mapsto (t, t^2 + t)$ eğrisinin, düzlemin orijinindeki patlatmaya kaldırmasını ve bunun $E$ üzerindeki noktasını bulun.
:::
