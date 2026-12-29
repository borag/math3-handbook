---
title: "Tekil eğriler"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/05-rrcv-singular.md
source_hash: "635456cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $k$ cebirsel kapalıdır ve $C$, $k$ üzerinde, bileşenleri $C_1, \dots, C_s$ olan indirgenmiş bir eğridir.

## Tekil bir noktanın maliyeti

$\pi : \widetilde{C} \to C$, $C_i$'lerin [[normalization-of-scheme|normalleştirmelerinin]] ayrık birleşimi olsun. $\widetilde{C}$ eğrisi pürüzsüzdür ve $\pi$ sonludur (@thm:mph-normalization). $C$'nin bir $P$ noktası için $\widetilde{\mathcal{O}}_P$, $\pi_\ast\mathcal{O}_{\widetilde{C}}$'nin $P$'deki sapı olsun. Bu, $\mathcal{O}_{C, P}$'nin, $P$'den geçen bileşenlerin fonksiyon cisimlerinin çarpımındaki tam kapanışıdır. $C$ indirgenmiş olduğundan şu tam dizi vardır:
$$ 0 \to \mathcal{O}_C \to \pi_\ast\mathcal{O}_{\widetilde{C}} \to \mathcal{S} \to 0 , $$ {#eq:rrcv-normalization}
burada $\mathcal{S}$'nin desteği sonludur. $\delta_P = \dim_k\mathcal{S}_P = \dim_k\widetilde{\mathcal{O}}_P/\mathcal{O}_{C, P}$ olsun. İndirgenemez eğriler için bu, @def:blw-delta tanımındaki sayıdır. Tam olarak pürüzsüz noktalarda $0$'dır.

::: proposition prop:rrcv-singular-genus (Tekil bir eğrinin cinsi) {lean="none: Mathlib has no arithmetic genus of a curve"}
$k$ cebirsel kapalı ve $C$, $k$ üzerinde indirgenmiş, bağlantılı bir eğri olsun. $g_1, \dots, g_s$, bileşenlerinin normalleştirmelerinin cinsleri olsun. O zaman
$$ h^1(\mathcal{O}_C) = p_a(C) = \sum_{i=1}^s (g_i - 1) + 1 + \sum_{P \in C}\delta_P . $$ {#eq:rrcv-singular-genus}
:::

::: proof
@eq:rrcv-normalization dizisinin Euler karakteristiği $\chi(\mathcal{O}_C) = \sum_i (1 - g_i) - \sum_P\delta_P$'yi verir. Ayrıca $p_a = 1 - \chi(\mathcal{O}_C)$'dir ve @prop:vlc-constants gereğince $h^0(\mathcal{O}_C) = 1$'dir.
:::

Bu, @thm:blw-genus teoremini düzlem eğrilerinden bütün indirgenmiş eğrilere genişletir. @fig:rrcv-delta en basit tekil noktaları gösterir.

::: figure fig:rrcv-delta {fig=g14-rrcv-delta width=0.98}
Düzlemde bir düğüm, bir sivri nokta, bir değme düğümü ve bir üç katlı nokta; her birinde, normalleştirme üzerindeki bir fonksiyonun sağlaması gereken koşulların $\delta$ sayısıyla.
:::

::: example ex:rrcv-three-lines (Bir kuartik ve üç doğru)
Bir düzlem kuartiği için $p_a = 3$'tür (@eq:sfin-plane-genus). İndirgenemez ise ve $\delta_P = 1$ olan tam olarak bir $P$ tekil noktası varsa normalleştirmesinin cinsi $2$'dir.

Bir düzlemin bir noktasından geçen üç doğru bir kübik oluşturur, dolayısıyla $p_a = 1$'dir. Formül $1 = -3 + 1 + \delta$ der, dolayısıyla $\delta = 3$'tür. Uzayın üç koordinat ekseni de bir $P$ noktasında kesişir. Burada $\mathcal{O}_{C, P}$, $\widetilde{\mathcal{O}}_P$'deki, $P$'nin üstündeki üç noktada değerleri aynı olan bütün üçlülerden oluşur. Çünkü ortak değeri $e$ olan bir $(a, b, c)$ üçlüsü $a(x) + b(y) + c(z) - 2e$'nin kısıtlamasıdır. Demek ki $\delta = 2$ ve $p_a = 0$'dır.
:::

::: lemma lem:rrcv-delta-one (Bir koşullu noktalar) {lean="none: left to a later pass"}
$k$ cebirsel kapalı, $C$ indirgenmiş bir eğri ve $P$, $\delta_P = 1$ olan bir nokta olsun. O zaman $\mathcal{O}_{C, P}$'nin $\mathfrak{m}_P$ maksimal ideali $\widetilde{\mathcal{O}}_P$'nin bir idealidir ve aşağıdakilerden biri geçerlidir.

1. $P$'nin üstünde tam olarak iki $P_1, P_2$ noktası vardır ve $\mathcal{O}_{C, P} = \{a \in \widetilde{\mathcal{O}}_P : a(P_1) = a(P_2)\}$'dir.
2. $P$'nin üstünde tam olarak bir $P'$ noktası vardır. $t$ onun maksimal idealini üretiyorsa $\mathcal{O}_{C, P} = k + t^2\widetilde{\mathcal{O}}_P$'dir.
:::

::: proof
$\widetilde{\mathcal{O}}_P/\mathcal{O}_{C, P}$ $\mathcal{O}_{C, P}$-modülünün uzunluğu $1$'dir, dolayısıyla $\mathfrak{m}_P$ onu sıfırlar. Demek ki $\mathfrak{m}_P\widetilde{\mathcal{O}}_P \subseteq \mathcal{O}_{C, P}$'dir. $P$'nin üstündeki bütün noktalar $\mathfrak{m}_P$'nin sıfırları olduğundan bu ideal $1$'i içermez. Demek ki $\mathfrak{m}_P$'dir ve $\dim_k\widetilde{\mathcal{O}}_P/\mathfrak{m}_P = 2$'dir. $\widetilde{\mathcal{O}}_P$'nin koboyutu $2$ olan idealleri, $P$'nin üstündeki $P_1 + P_2$ ve $2P'$ bölenlerine aittir. Son olarak $\mathcal{O}_{C, P} = k + \mathfrak{m}_P$'dir.
:::

Birinci maddedeki gibi bir nokta bir *düğüm*, ikinci maddedeki gibi bir nokta bir *sivri noktadır*. Düğümlerden başka tekil noktası olmayan indirgenmiş bir eğriye **düğümlü eğri** (nodal curve) denir. Bir düğümde iki dal aynı bileşene ya da iki bileşene ait olabilir.

## Doğru demetleri

::: theorem thm:rrcv-singular-picard (Tekil bir eğrinin Picard grubu) {lean="none: Mathlib has the Picard group of a ring, but not that of a projective curve"}
$k$ cebirsel kapalı ve $C$, $k$ üzerinde, normalleştirmesi yukarıdaki gibi $\pi : \widetilde{C} \to C$ olan indirgenmiş bir eğri olsun.

1. Şu tam dizi vardır:
$$ 1 \to H^0(C, \mathcal{O}_C^\times) \to H^0(\widetilde{C}, \mathcal{O}_{\widetilde{C}}^\times) \to \bigoplus_{P}\widetilde{\mathcal{O}}_P^\times/\mathcal{O}_{C, P}^\times \to \operatorname{Pic} C \xrightarrow{\ \pi^\ast\ } \operatorname{Pic}\widetilde{C} \to 1 , $$ {#eq:rrcv-picard}
   burada $P$ tekil noktalar üzerinde değişir.
2. $\widetilde{\mathcal{O}}_P^\times/\mathcal{O}_{C, P}^\times$ grubu bir düğümde, $a \mapsto a(P_1)/a(P_2)$ ile, $k^\times$'tir. Bir sivri noktada, $a_0 + a_1t + \cdots \mapsto a_1/a_0$ ile, toplamsal $k$ grubudur.
:::

::: proof

1. $\pi_\ast\mathcal{O}_{\widetilde{C}}^\times/\mathcal{O}_C^\times$ demeti, $\widetilde{\mathcal{O}}_P^\times/\mathcal{O}_{C, P}^\times$ saplarıyla, sonlu sayıdaki tekil noktada toplanmıştır. Demek ki $H^0$'ı bunların toplamıdır ve $H^1$'i $0$'dır. @cor:shfc-picard gereğince $H^1(C, \mathcal{O}_C^\times) = \operatorname{Pic} C$'dir. Bu nedenle uzun tam dizi, $\operatorname{Pic}\widetilde{C}$'nin yerinde $H^1(C, \pi_\ast\mathcal{O}_{\widetilde{C}}^\times)$ olan @eq:rrcv-picard dizisidir. @cor:shfc-leray sonucunun 2. maddesi gereğince $R^1\pi_\ast\mathcal{O}_{\widetilde{C}}^\times = 0$ ise iki grup eşittir. O zaman son dönüşüm $\pi^\ast$'dır, çünkü iki dönüşüm de bir doğru demetinin geçiş fonksiyonlarını geri çeker. $V$, bir $P$ noktasının, bütün bileşenleri $P$'yi içeren bir afin komşuluğu olsun. @prop:shfc-direct-image gereğince, $\pi^{-1}(V)$ üzerindeki her $\mathcal{M}$ doğru demetinin daha küçük bir $V'$ komşuluğu için $\pi^{-1}(V')$ üzerinde aşikâr olduğunu göstermeliyiz. $\pi^{-1}(V)$ şeması afindir, dolayısıyla $\mathcal{M}$'nin, $P$'nin üstündeki sonlu sayıdaki noktada değerleri sıfırdan farklı olan bir kesiti vardır. Bunun sıfırları sonlu bir küme oluşturur. Bu kümenin görüntüsünü $V$'den çıkarın.
2. Bir düğümde $a \mapsto a(P_1)/a(P_2)$ dönüşümü $k^\times$ üzerine bir homomorfizmadır ve @lem:rrcv-delta-one gereğince çekirdeği $\mathcal{O}_{C, P}^\times$'tir. Bir sivri noktada $t^2$ modülünde $(a_0 + a_1t)(b_0 + b_1t) \equiv a_0b_0 + (a_0b_1 + a_1b_0)t$'dir. Demek ki $a \mapsto a_1/a_0$, $k$ üzerine bir homomorfizmadır ve $a_1 = 0$ olan elemanlar çekirdeğidir.
:::

Demek ki düğümlü bir eğri üzerindeki bir doğru demeti, normalleştirme üzerindeki bir doğru demeti ile bir yapıştırmadır: her düğüm için $P_1$ ve $P_2$'deki liflerin bir izomorfizması.

::: example ex:rrcv-nodal-cubic (Tekil kübikler)
$C$, bir düğümü olan indirgenemez bir düzlem kübiği olsun. Normalleştirmesi $\mathbb{P}^1$'dir. İki eğri üzerindeki global tersinir elemanlar sabitlerdir. Demek ki $1 \to k^\times \to \operatorname{Pic} C \to \mathbb{Z} \to 0$ tamdır. $\mathbb{Z}$ serbest olduğundan parçalanır ve $\operatorname{Pic} C \cong k^\times \times \mathbb{Z}$'dir. Bir sivri noktayla $k \times \mathbb{Z}$ elde ederiz. Demek ki derecesi $0$ olan sınıflar $k^\times$ ya da $k$ grubunu oluşturur. Pürüzsüz bir kübik için noktaların grubunu oluştururlar (@prop:rrcv-genus-one).
:::

## Tekil bir noktada formlar

$\omega^\circ$ demetinin de normalleştirme üzerinde bir betimlemesi vardır (@fig:rrcv-node). $\Omega_K$, $\widetilde{C}$ üzerindeki rasyonel formların, yani her bileşen için bir rasyonel formdan oluşan ailelerin uzayı olsun.

::: proposition prop:rrcv-nodal-dualizing (İndirgenmiş bir eğrinin dualleyici demeti) {lean="none: Mathlib has no dualizing sheaves"}
$k$ cebirsel kapalı ve $C$, $k$ üzerinde, normalleştirmesi $\pi : \widetilde{C} \to C$ olan indirgenmiş bir eğri olsun.

1. $\omega^\circ_C$ dualleyici demeti, $\widetilde{C}$ üzerindeki, açık kümenin her $P$ noktasında şunu sağlayan $\omega$ rasyonel formlarının demetidir:
$$ \sum_{\pi(P') = P}\operatorname{Res}_{P'}(a\omega) = 0 \qquad \text{şunların hepsi için: } a \in \mathcal{O}_{C, P} . $$ {#eq:rrcv-rosenlicht}

2. Bir düğümde bunlar, $P_1$ ve $P_2$'de en çok basit kutupları olan ve $\operatorname{Res}_{P_1}\omega + \operatorname{Res}_{P_2}\omega = 0$ olan formlardır. $\omega^\circ_C$ demeti orada tersinirdir. Demek ki düğümlü bir eğri Gorenstein'dır ve $\deg\omega^\circ_C = 2p_a - 2$'dir.
:::

::: figure fig:rrcv-node {fig=g14-rrcv-node width=0.9}
Bir düğüm ve iki dalı. Dualleyici demetin bir kesiti, normalleştirme üzerinde, düğümün üstündeki iki noktada basit kutupları olan bir formdur. Rezidüler birbirinin ters işaretlisidir.
:::

::: proof

1. İspat, $\omega^\circ_C$'yi $\pi_\ast\Omega_{\widetilde{C}}$ ile @eq:rrcv-rosenlicht koşulunun demeti arasına yerleştirir ve uzunlukları karşılaştırır.

   *Demet rasyonel formlardan oluşur.* Her $P$ noktası için $\operatorname{Hom}(\kappa(P), \omega^\circ_C) = H^1(\kappa(P))^\vee = 0$'dır. Demek ki $\omega^\circ_C$'nin, desteği sonlu olan sıfırdan farklı kesiti yoktur. @thm:sdua-residues gereğince, rezidülerin toplamıyla birlikte diferansiyeller, $\widetilde{C}$'nin her bileşeninin dualleyici demetidir. Demek ki $\Omega_{\widetilde{C}}$, bütün rezidülerin toplamıyla, $\widetilde{C}$ ayrık birleşiminin dualleyici demetidir ve @prop:sdua-finite şunu verir:
$$ \pi_\ast\Omega_{\widetilde{C}} \cong \mathcal{H}om(\pi_\ast\mathcal{O}_{\widetilde{C}}, \omega^\circ_C) , \qquad e(\varphi) = \varphi(1) , \qquad \operatorname{res} = \operatorname{tr}_C \circ\, e_\ast . $$
   Jenerik noktalarda $\pi$ bir izomorfizmadır, dolayısıyla $e : \pi_\ast\Omega_{\widetilde{C}} \to \omega^\circ_C$ orada bir izomorfizmadır. İki demetin de desteği sonlu olan sıfırdan farklı kesiti yoktur. Demek ki $e$ birebirdir ve $\pi_\ast\Omega_{\widetilde{C}} \subseteq \omega^\circ_C \subseteq \Omega_K$'dir.

   *Uzunluk.* $\mathcal{T} = \omega^\circ_C/\pi_\ast\Omega_{\widetilde{C}}$ bölüm demetinin desteği sonludur. $C$ üzerinde ve $\widetilde{C}$'nin bileşenleri üzerinde @thm:rrcv-riemann-roch teoreminin 3. maddesi gereğince
$$ \dim_k H^0(\mathcal{T}) = \chi(\omega^\circ_C) - \chi(\Omega_{\widetilde{C}}) = \chi(\mathcal{O}_{\widetilde{C}}) - \chi(\mathcal{O}_C) = \sum_P\delta_P . $$ {#eq:rrcv-dualizing-length}

   *Rezidüler $0$'dır.* $\omega$, $\omega^\circ_C$'nin $P$'deki sapında olsun. $\mathcal{T}_P \subseteq H^0(\mathcal{T})$'nin bir elemanını tanımlar. Bunun $H^1(C, \pi_\ast\Omega_{\widetilde{C}}) = H^1(\widetilde{C}, \Omega_{\widetilde{C}})$'deki görüntüsü, işaret farkıyla, $\omega$'nın $P$'nin üstündeki noktalardaki esas kısımlarının sınıfıdır (@prop:sdua-repartitions). Bu sınıf $H^1(C, \omega^\circ_C)$'de $0$'a gider. $\operatorname{res} = \operatorname{tr}_C \circ\, e_\ast$ olduğundan $\sum_{P'}\operatorname{Res}_{P'}\omega = 0$ elde ederiz. $a \in \mathcal{O}_{C, P}$ için $a\omega$ formu da saptadır. Bu, @eq:rrcv-rosenlicht koşuludur.

   *Hiçbir şey eksik değildir.* $W_P$, @eq:rrcv-rosenlicht koşulunu sağlayan formların uzayı ve $\widetilde{\Omega}_P$, $\pi_\ast\Omega_{\widetilde{C}}$'nin sapı olsun.
$$ W_P/\widetilde{\Omega}_P \times \widetilde{\mathcal{O}}_P/\mathcal{O}_{C, P} \to k , \qquad (\omega, a) \mapsto \sum_{\pi(P') = P}\operatorname{Res}_{P'}(a\omega) $$
   eşlemesi iyi tanımlıdır. $\omega$'nın, $P$'nin üstündeki bir $P'$ noktasında $m \geq 1$ mertebeli bir kutbu olsun. $P'$'de $m - 1$ mertebeli bir sıfırı ve $P$'nin üstündeki öteki noktalarda yüksek mertebeli sıfırları olan bir $a \in \widetilde{\mathcal{O}}_P$ vardır. O zaman toplam $0$ değildir. Demek ki $\dim_k W_P/\widetilde{\Omega}_P \leq \delta_P$'dir. @eq:rrcv-dualizing-length gereğince bütün $P$'ler için eşitlik geçerlidir ve $W_P$, $\omega^\circ_C$'nin sapıdır.
2. @lem:rrcv-delta-one gereğince $\mathcal{O}_{C, P} = k + \mathfrak{m}_P$'dir; burada $\mathfrak{m}_P$, $P_1$ ve $P_2$'de sıfır olan fonksiyonlardan oluşur. Bütün $a \in \mathfrak{m}_P$'ler için koşul, kutupların en çok basit olduğunu söyler. $a = 1$ için koşul, rezidüler üzerindeki koşuldur. $\omega_0$, basit kutupları olan ve rezidüleri $1$ ve $-1$ olan bir form olsun. Saptaki öteki her form, $b \in \widetilde{\mathcal{O}}_P$ ve $b(P_1) - b(P_2) = 0$ ile $b\omega_0$'dır. Demek ki $\omega_0$ bir tabandır. Derece, @thm:rrcv-riemann-roch teoreminin 2. maddesidir.
:::

@fig:rrcv-node resmini @ex:sdua-node-cusp örneğindeki $dt/(t(t + 1))$ formuyla karşılaştırın. Uzaydaki üç eksen Gorenstein değildir. Orada @eq:rrcv-rosenlicht, üç rezidüsünün toplamı $0$ olan basit kutuplara izin verir. Bu, $\mathfrak{m}_P\omega^\circ_C$ modülünde boyutu $2$ olan bir uzaydır, dolayısıyla bir üreteç yetmez.

::: check chk:rrcv-singular

1. Derecesi $5$ olan indirgenemez bir düzlem eğrisinin dört düğümü ve bir sivri noktası vardır, başka tekil noktası yoktur. Normalleştirmesinin cinsini bulun.
2. $\mathbb{P}^1$'in iki kopyası $n$ düğümde kesişir ve eğrinin başka tekil noktası yoktur. $p_a$'yı ve $\omega^\circ$'nin her bileşen üzerindeki derecesini bulun.
3. @thm:rrcv-singular-picard teoreminin ispatı $C$'nin indirgenmiş olduğunu nerede kullanır?
:::
