---
title: "Noktalar"
source: content/G13-schemes/03-schemes-and-gluing/03-schm-points.md
source_hash: "24e6605c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir dönüşüm olarak nokta

G7'de bir nokta, bir fonksiyonun $k$'de bir değer aldığı yerdir. Bir şemada $f(x)$ değeri, $x$'e bağlı olan $\kappa(x)$ kalan sınıfı cismindedir. Bunu, tek noktalı $\operatorname{Spec}\kappa(x)$ şemasından çıkan bir morfizmaya dönüştürüyoruz. $\mathcal{O}_{X,x}$ yerel halkası ikinci ve daha büyük bir test şeması verir.

::: proposition prop:schm-points (Bir noktanın iki kanonik dönüşümü) {lean="none: the proof is long and is left to a later pass"}
$X$ bir şema ve $x \in X$ olsun. $U = \operatorname{Spec} A$, $x$'i içeren bir afin açık küme ve $\mathfrak{p} \subseteq A$, $x$'in asal ideali olsun.

1. $A \to A_{\mathfrak{p}} = \mathcal{O}_{X,x}$ homomorfizması bir $j_x : \operatorname{Spec}\mathcal{O}_{X,x} \to X$ morfizması verir. Bu morfizma $U$'ya bağlı değildir. $x \in \overline{\{y\}}$ olan $y \in X$ noktalarının, alt küme topolojisiyle alınan kümesinin üzerine bir homeomorfizmadır ve saplar üzerinde bir izomorfizmadır.
2. $j_x$'in $\operatorname{Spec}\kappa(x) \to \operatorname{Spec}\mathcal{O}_{X,x}$ ile bileşkesi, görüntüsü $x$ olan bir $i_x : \operatorname{Spec}\kappa(x) \to X$ morfizmasıdır. Bir $f$ fonksiyonunun $i_x$ boyunca geri çekmesi onun $f(x)$ değeridir.
3. $K$ bir cisim olsun. $\operatorname{Spec} K \to X$ morfizmaları, bir $x \in X$ noktası ile bir $\sigma : \kappa(x) \to K$ cisim homomorfizmasının $(x, \sigma)$ ikilileridir. $(x, \sigma)$'nın morfizması, $\operatorname{Spec} K \to \operatorname{Spec}\kappa(x)$'in $i_x$ ile bileşkesidir.
:::

::: proof
1. *Bağımsızlık.* $V$, $x$'i içeren ikinci bir afin açık küme olsun. @prop:schm-basis gereğince $x \in W$ olan bir $W = U_f = V_g$ temel açık kümesi vardır. $\mathcal{O}_X(U)$'dan ve $\mathcal{O}_X(V)$'den sapa giden homomorfizmalar $\mathcal{O}_X(W)$ üzerinden çarpanlanır. Demek ki $X$'e giden iki morfizma da $W$'nin verdiği morfizmaya eşittir.

   *Görüntü.* $A_{\mathfrak{p}}$'nin asalları $A$'nın $\mathfrak{q} \subseteq \mathfrak{p}$ asallarıdır (@thm:lclz-prime-correspondence) ve bunlar $x \in \overline{\{y\}}$ olan $y \in U$ noktalarıdır. $x \in \overline{\{y\}}$ olan bir $y \in X$ noktası $x$'i içeren her açık kümededir, dolayısıyla $U$'dadır. $a \in A$ ve $s \notin \mathfrak{p}$ için $D(a/s)$ kümesi $D(a)$'nın ters görüntüsüdür. Demek ki $\operatorname{Spec} A_{\mathfrak{p}}$'nin topolojisi $U$'nun bir alt kümesinin topolojisidir. $\mathfrak{q}$'daki saplar üzerinde homomorfizma $A_{\mathfrak{q}} \to (A_{\mathfrak{p}})_{\mathfrak{q}A_{\mathfrak{p}}}$'dir. İki halka da $A$'nın, paydaları $\mathfrak{q}$'nun dışında olan kesirleridir, dolayısıyla bu bir izomorfizmadır.
2. $A \to \kappa(x)$'in çekirdeği $\mathfrak{p}$'dir, dolayısıyla görüntü $x$ noktasıdır. Gerisi değerin tanımıdır.
3. $h : \operatorname{Spec} K \to X$ bir morfizma, $x$ onun görüntüsü olsun ve yukarıdaki gibi $U = \operatorname{Spec} A$ alın. O zaman $h$, $U$'ya giden bir morfizmadır, dolayısıyla bir $A \to K$ homomorfizmasıyla verilir. Çekirdeği $\mathfrak{p}$'dir. Paydaları $\mathfrak{p}$'nin dışında olan kesirlere genişler ve $A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}} = \kappa(x)$ üzerinden yalnız bir biçimde çarpanlanır. Tersine, her $\sigma$ böyle bir homomorfizma verir.
:::

$x \in \overline{\{y\}}$ olan bir $y$ noktasına $x$'in bir *genelleşmesi*, $x$'e ise $y$'nin bir *özelleşmesi* denir. İndirgenemez bir eğrinin bir kapalı noktası için $\operatorname{Spec}\mathcal{O}_{X,x}$'in iki noktası vardır: $x$ ve eğrinin jenerik noktası. Bu yerel halka bir ayrık değerleme halkası ise spektrumuna bir *trait* denir. Bu, bir eğrinin, üzerinde bir noktanın hareket edebildiği en küçük parçasıdır (@fig:schm-point-maps).

::: figure fig:schm-point-maps {fig=g13-schm-point-maps width=0.95}
Bir $X$ yüzeyine giden dönüşümleriyle üç test şeması. $\operatorname{Spec}\kappa(x)$ noktası $x$'e gider. $\operatorname{Spec}\mathcal{O}_{X,x}$ yerel şeması $x$'i, $x$'ten geçen bütün eğrilerin jenerik noktalarını ve $X$'in jenerik noktasını kaplar. Bir $\operatorname{Spec} R$ trait'inin tek bir kapalı noktası $s$ ve tek bir jenerik noktası $\eta$ vardır.
:::

## Bir yerel şemadan çıkan dönüşümler

$R$ bir yerel halka, $s \in \operatorname{Spec} R$ onun kapalı noktası ve $h : \operatorname{Spec} R \to X$ bir morfizma olsun. $\operatorname{Spec} R$'nin $s$'yi içeren biricik açık kümesi bütün uzaydır, çünkü boş olmayan her kapalı küme $s$'yi içerir. Demek ki $U \subseteq X$, $h(s) \in U$ olan bir açık küme ise $h^{-1}(U)$ her şeydir ve
$$ h(\operatorname{Spec} R) \subseteq U . $$ {#eq:schm-local-in-affine}
Demek ki bir yerel şemadan çıkan bir dönüşüm tek bir afin parçanın içine düşer ve tek bir halka homomorfizmasıyla betimlenir. @exr:schm-local-maps alıştırmasında böyle bütün dönüşümleri bulursunuz: bunlar bir $x$ noktası ile bir $\mathcal{O}_{X,x} \to R$ yerel homomorfizmasının ikilileridir.

## Jenerik noktalar

::: proposition prop:schm-generic (İndirgenemez her kapalı kümenin yalnız bir jenerik noktası vardır)
$X$ bir şema ve $Z \subseteq X$ indirgenemez kapalı bir alt küme olsun. $\overline{\{\eta\}} = Z$ olan yalnız bir $\eta \in Z$ noktası vardır. $U$, $Z$ ile kesişen bir afin açık küme ise $\eta \in U$'dur ve $\eta$, $Z \cap U$'nun jenerik noktasıdır.
:::

::: proof
$U$, $Z$ ile kesişen bir afin açık küme olsun. $Z \cap U$ kümesi $Z$'nin boş olmayan açık bir alt kümesidir, dolayısıyla $Z$'de yoğundur ve indirgenemezdir. @thm:prsp-irreducible gereğince $U$'da yalnız bir $\eta$ jenerik noktası vardır. $\{\eta\}$'nın $X$'teki kapanışı $Z \cap U$'yu içerir, dolayısıyla $Z$'dir. Şimdi $\eta'$, $\overline{\{\eta'\}} = Z$ olan herhangi bir nokta olsun. $\eta' \notin U$ ise $\{\eta'\}$, $Z$'den küçük olan $Z \setminus U$ kapalı kümesinin içindedir. Bu olanaksızdır. Demek ki $\eta' \in U$'dur, $\eta'$, $Z \cap U$'nun bir jenerik noktasıdır ve $\eta' = \eta$'dır.
:::

::: lean prop:schm-generic
:::

Demek ki $x \mapsto \overline{\{x\}}$, bir şemanın noktalarından onun indirgenemez kapalı alt kümelerine bir birebir eşlemedir. Özel olarak iki farklı noktanın kapanışları farklıdır. $\operatorname{Spec}\mathbb{Z}[t]$ yüzeyi üzerinde indirgenemez kapalı alt kümeler bütün yüzey, indirgenemez eğriler ve kapalı noktalardır.

## Değerleri bir halkada olan noktalar

$x^2 + y^2 = 1$ gibi bir denklemin her halkada çözümleri vardır. Sıradaki tanım bunları bir araya getirir.

::: definition def:schm-valued-point (Değerleri bir halkada olan noktalar)
$X$ bir şema ve $A$ bir halka olsun. Bir $\operatorname{Spec} A \to X$ morfizmasına $X$'in bir **A değerli nokta**sı (A-valued point) denir. Bunların hepsinin kümesi için $X(A)$ yazarız. Daha genel olarak, bir $T$ şeması için $X(T)$, $T \to X$ morfizmalarının kümesidir.
:::

::: lean def:schm-valued-point
:::

$k$ bir cisim olsun. Bir *$k$-şeması*, bir $Y \to \operatorname{Spec} k$ morfizmasıyla birlikte bir $Y$ şemasıdır ve bir *$k$-morfizması*, $\operatorname{Spec} k$'ye giden bu morfizmalara uyan bir morfizmadır. Bir $Y$ $k$-şeması için $Y(k)$'yi yalnızca $\operatorname{Spec} k \to Y$ $k$-morfizmaları için yazarız.

Bir $A \to B$ homomorfizması, $\operatorname{Spec} B \to \operatorname{Spec} A$ ile bileşke alarak bir $X(A) \to X(B)$ dönüşümü verir. Bir $X \to Y$ morfizması bir $X(A) \to Y(A)$ dönüşümü verir.

::: example ex:schm-solutions (Denklemlerin çözümleri)
1. $X = \operatorname{Spec}\mathbb{Z}[x_1, \dots, x_n]/(F_1, \dots, F_m)$ olsun. Bu halkadan $A$'ya giden bir homomorfizma, $x_i$'lerin $a_i$ görüntüleriyle verilir, dolayısıyla şu geçerlidir:
$$ X(A) = \{ a \in A^n : F_1(a) = \dots = F_m(a) = 0 \} . $$
Özel olarak $\mathbb{A}^n_{\mathbb{Z}} = \operatorname{Spec}\mathbb{Z}[x_1, \dots, x_n]$ *afin uzayı* için $\mathbb{A}^n_{\mathbb{Z}}(A) = A^n$'dir. Herhangi bir $B$ halkası için $\mathbb{A}^n_B = \operatorname{Spec} B[x_1, \dots, x_n]$ yazarız.
2. $\mathbb{A}^1_{\mathbb{Z}}$ afin doğrusunun $\mathbb{C}$ değerli noktaları $c \in \mathbb{C}$ sayılarıdır. @prop:schm-points gereğince her $c$, bir $\kappa(x) \to \mathbb{C}$ homomorfizmasıyla birlikte bir $x$ noktasıdır. $\sqrt{2}$ ve $-\sqrt{2}$ sayıları iki homomorfizmayla aynı $(t^2 - 2)$ noktasını verir. Her aşkın sayı, kalan sınıfı cismi $\mathbb{Q}(t)$ olan $(0)$ jenerik noktasını verir.
3. $x^2 + y^2 = -1$ denkleminin $\mathbb{R}$'de çözümü yoktur ve onun $\mathbb{R}$ üzerindeki şemasının yine de sonsuz sayıda noktası vardır. Bir şemada noktalar ile bir halkadaki çözümler farklı şeylerdir.
:::

::: check chk:schm-points
1. $\mathbb{A}^1_{\mathbb{Z}}$'nin $(3)$ noktasının kalan sınıfı cismini ve kapanışını bulun. Hangi $y$ noktaları için $(3, t) \in \overline{\{y\}}$'dir?
2. $\operatorname{Spec}\mathbb{F}_2[t]/(t^2 + t + 1)$'in kaç $\mathbb{F}_4$ değerli noktası ve kaç noktası vardır?
3. $R$ bir ayrık değerleme halkası olsun. Bir $\operatorname{Spec} R \to X$ morfizmasının görüntüsünü $X$'in iki noktasıyla betimleyin.
4. En az iki noktası olan bir şema neden en kaba topolojili, yani yalnızca $\varnothing$ ve bütün uzayın açık olduğu bir uzay değildir?
:::
