---
title: "Üzerinde bulunma varyeteleri"
source: content/G7-algebraic-varieties/10-grassmannians/04-grsm-incidence.md
source_hash: "7ef50028"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki izdüşüm

$\mathbb{P}^3$ içinde, verilen bir eğriyi kesen bütün doğruların kümesi ne kadar büyüktür? Önce bir parametreyle eğrinin bir noktasını, sonra iki parametreyle ondan geçen bir doğruyu seçebiliriz. Ama bu, bir nokta *ve* bir doğrudan oluşan ikilileri sayar. Eğriyi iki noktada kesen bir doğru iki kez sayılır.

Bu yüzden ikililerin kendilerini inceleyelim. Önce bir nokta ile ondan geçen bir doğrudan oluşan bütün ikilileri alın:
$$ I = \{ (x, L) \in \mathbb{P}^3 \times \mathrm{Gr}(2, 4) : x \in L \} . $$
Bunun iki izdüşümü vardır (@fig:grsm-incidence). Bir $x$ noktasının üzerinde, $x$'ten geçen bütün doğruların $\Pi_x$ düzlemi bulunur. Bir $L$ doğrusunun üzerinde doğrunun kendisi bulunur. İki sayma yolu da aynı boyutu verir: $3 + 2 = 5$ ve $4 + 1 = 5$.

::: figure fig:grsm-incidence {fig=g7-grsm-incidence width=0.85}
Uzaydaki noktaların ve doğruların üzerinde bulunma varyetesi, iki izdüşümüyle birlikte. Her sayı bir boyuttur. Yukarıdaki boyut, iki tarafta da, aşağıdaki boyut ile lifin boyutunun toplamıdır.
:::

Varyetelerin bir çarpımının, noktaları birbirine göre verilen bir konumda olan nesne ikilileri olan kapalı bir alt kümesine **üzerinde bulunma varyetesi** (incidence variety) denir. Konumlara örnek olarak “$x$, $W$ içindedir” ve “$W$, $X$ içindedir” verilebilir. Çoğu zaman bir izdüşümün lifleri kolay anlaşılır, öteki izdüşüm ise soruyu yanıtlar. Araçlar, @ex:vdim-incidence örneğindeki gibi, birinci izdüşüm için @thm:vdim-irreducible, ikincisi için @thm:vdim-fibres teoremidir.

$d \ge 1$ için $S_d$, $S = k[x_0, \dots, x_{n - 1}]$ içindeki $d$ dereceli formların uzayı olsun. $\mathbb{P}^{n - 1}$ içindeki $d$ dereceli hiperyüzeyler, boyutu $\binom{n - 1 + d}{d} - 1$ olan $\mathbb{P}(S_d)$ projektif uzayının $[F]$ noktalarıyla verilir. Sıfırdan farklı bütün formlara, katlı çarpanları olanlara da izin veririz.

::: proposition prop:grsm-incidence (İki üzerinde bulunma varyetesi) {lean="none: Mathlib has no products of Grassmannians with projective spaces as varieties and no theorem on the dimension of fibres, so these incidence varieties have no statement there"}
$0 < r < n$ ve $d \ge 1$ olsun.

1. $\{ (x, W) \in \mathbb{P}^{n - 1} \times \mathrm{Gr}(r, n) : x \in W \}$ kümesi kapalıdır ve indirgenemezdir, boyutu $r(n - r) + r - 1$'dir.
2. $\{ (W, [F]) \in \mathrm{Gr}(r, n) \times \mathbb{P}(S_d) : F = 0 \text{, şunun üzerinde: } W \}$ kümesi kapalıdır ve indirgenemezdir, boyutu şudur:
$$ r(n - r) + \dim \mathbb{P}(S_d) - \binom{r - 1 + d}{d} . $$ {#eq:grsm-incidence-dim}
:::

::: proof
1\. maddeyi ispatlayalım. 2. madde @exr:grsm-incidence alıştırmasıdır.

$x = [w]$ olsun ve $\omega$, $W$'nin bir tabanının kama çarpımı olsun. O zaman $w \in W$ ancak ve ancak $w \wedge \omega = 0$ ise doğrudur (@cor:wedge-span). $w \wedge \omega$'nın koordinatları, $w$'nin koordinatları ile $p_I(W)$'lerde $(1, 1)$ dereceli bihomojendir. Demek ki küme kapalıdır (@prop:mrat-product). Bir projektif varyetedir.

Şimdi $\mathrm{Gr}(r, n)$'ye izdüşümü alın. $W$'nin üzerindeki lif, $\mathbb{P}^{n - 1}$'in $\mathbb{P}(W)$ doğrusal alt uzayıdır. Boyutu $r - 1$ olan indirgenemez bir kümedir ve hiçbir zaman boş değildir. $\mathrm{Gr}(r, n)$ varyetesi @prop:grsm-charts gereğince indirgenemezdir ve boyutu $r(n - r)$'dir. Demek ki @thm:vdim-irreducible iddiayı verir.
:::

2\. maddede $\binom{r - 1 + d}{d}$ sayısı koşulların sayısıdır: bu, $W$ üzerindeki $d$ dereceli formların uzayının boyutudur. Bir doğru için $d + 1$ koşul vardır.

## Bir varyeteyi kesen doğrular

::: proposition prop:grsm-meeting (Bir varyeteyi kesen doğrular) {lean="none: Mathlib has no Grassmannian as a variety and no theorem on the dimension of fibres, so the variety of lines that meet X has no statement there"}
$X \subsetneq \mathbb{P}^{n - 1}$, boyutu $m$ olan indirgenemez bir projektif varyete ve $n \ge 3$ olsun. $X$'i kesen doğruların kümesi, $\mathrm{Gr}(2, n)$'nin boyutu $m + n - 2$ olan kapalı, indirgenemez bir alt kümesidir.
:::

::: proof
$I_X$, $x \in X \cap L$ olan $(x, L)$ ikililerinin kümesi olsun. @prop:grsm-incidence önermesinin 1. maddesi gereğince bu bir projektif varyetedir. $X$'in bir $x = [w]$ noktasının üzerindeki lif, $x$'ten geçen bütün doğruların kümesidir. Bunlar $[w \wedge v]$ noktalarıdır ve Plücker uzayının boyutu $n - 2$ olan bir doğrusal alt uzayını oluştururlar. Demek ki @thm:vdim-irreducible gereğince $I_X$ indirgenemezdir ve boyutu $m + n - 2$'dir.

Söz konusu küme, $I_X$'in $\mathrm{Gr}(2, n)$ içindeki $Z$ görüntüsüdür. Demek ki kapalıdır (@cor:mrat-image) ve indirgenemezdir. Boyutu için bir $q \notin X$ noktası, bir $x \in X$ noktası ve $q$ ile $x$'ten geçen $L$ doğrusunu seçin. $X \cap L$ kümesi $L$'nin kapalı bir alt kümesidir. $L$ değildir ve boş değildir, dolayısıyla sonludur. Bu nedenle $I_X \to Z$'nin $L$ üzerindeki lifinin boyutu $0$'dır. @thm:vdim-fibres teoreminin 1. maddesi gereğince $0 \ge \dim I_X - \dim Z$ olur. $\dim Z \le \dim I_X$ olduğundan iki boyut eşittir.
:::

$\mathbb{P}^3$ içindeki bir nokta için boyutu $2$ olan $\Pi_x$ düzlemini elde ederiz. $\mathbb{P}^3$ içindeki bir doğru için, @sec:grsm-klein kısmındaki hiperdüzlem kesitiyle uyumlu olarak, $3$ boyutunu elde ederiz. Bir eğri için de boyut $3$'tür. @exr:grsm-chow, tek bir denklem olduğunu ve bunun derecesinin, genel bir düzlemin eğriyi kestiği noktaların sayısı olduğunu gösterir. $\mathbb{P}^3$ içindeki bir yüzeyi bütün doğrular keser: boyut $2 + 2 = 4$'tür.

## Bayraklar

Bir düzlemdeki bir doğrunun üzerindeki bir nokta, $\mathbb{P}^3$ içinde bir *bayraktır*. A2'de bir bayrağın her boyuttan bir alt uzayı vardır ve buna *tam bayrak* deriz. Burada bir bayrak, verilen herhangi boyutlardaki alt uzayların bir zinciridir.

::: definition def:grsm-flag (Bayrak varyetesi)
$0 < r_1 < r_2 < \dots < r_m < n$ olsun. $\mathrm{Fl}(r_1, \dots, r_m; n)$ **bayrak varyetesi** (flag variety), şu zincirlerin
$$ W_1 \subset W_2 \subset \dots \subset W_m \subset k^n , \qquad \dim W_i = r_i , $$
$\mathrm{Gr}(r_1, n) \times \dots \times \mathrm{Gr}(r_m, n)$'nin bir alt kümesi olarak alınan kümesidir.
:::

::: lean def:grsm-flag
:::

Bu küme kapalıdır, dolayısıyla bir projektif varyetedir. Bunu görmek için $\omega$, $W_2$'nin bir tabanının kama çarpımı olsun. $W_1 \subset W_2$ koşulu, $W_1$'in $w$ taban vektörleri için $w \wedge \omega = 0$ olduğunu söyler. $\mathrm{Gr}(r_1, n)$'nin bir $G_I$ haritası üzerinde bu vektörler, @prop:grsm-charts önermesindeki $X$ matrisinin satırlarıdır. Demek ki koşul, haritanın koordinatları ile $\omega$'da, $\omega$'ya göre doğrusal olan polinomlarla verilir. @prop:mrat-product gereğince bu, her haritanın üzerinde kapalı bir kümedir. Haritalar bir açık örtüdür, dolayısıyla koşul kapalıdır. Öteki adımların koşulları da aynıdır.

::: example ex:grsm-flags (Bir nokta, bir doğru ve bir düzlem)
@fig:grsm-incidence içindeki $I$ üzerinde bulunma varyetesi $\mathrm{Fl}(1, 2; 4)$'tür. $\mathbb{P}^3$ içindeki bütün tam bayrakların $\mathrm{Fl}(1, 2, 3; 4)$ varyetesi, noktayı alarak $\mathbb{P}^3$'e gider. Bu noktadan geçen doğrular bir $\mathbb{P}^2$, verilen bir doğruyu içeren düzlemler ise bir $\mathbb{P}^1$ oluşturur. Demek ki boyut $3 + 2 + 1 = 6$'dır.
:::

@exr:grsm-full-flags, $k^n$ içindeki tam bayrakları ele alır.

::: check chk:grsm-incidence
1. $\mathbb{P}^3$ içinde $x \in h$ olan bir $x$ noktası ile bir $h$ düzleminden oluşan $(x, h)$ ikililerinin varyetesinin boyutu nedir? Onu iki izdüşümle de hesaplayın.
2. $\mathbb{P}^3$ içinde $d$ dereceli bir yüzeyin verilen bir düzlemi içermesi kaç koşuldur? Bunu $d - 1$ dereceli formların uzayının boyutuyla karşılaştırın.
3. $C$ ve $C'$, $\mathbb{P}^3$ içinde ayrık iki eğri olsun. İkisini de kesen doğruların kümesi için hangi boyutu beklersiniz? Bunu iki aykırı doğru için ispatlayın.
:::
