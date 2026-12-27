---
title: "İdealler ve cebirler"
source: content/G13-schemes/08-quasi-coherent-sheaves/06-qcoh-ideals.md
source_hash: "4cc78811"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kapalı alt şemalar ideal demetleridir

::: definition def:qcoh-ideal (İdeal demeti) {lean="none: the definition is left to a later pass, with the results that use it"}
Bir $X$ şeması üzerinde bir **ideal demeti** (sheaf of ideals), $\mathcal{O}_X$'in bir $\mathcal{I}$ $\mathcal{O}_X$-alt modülüdür. Demek ki her $U$ açık kümesi için $\mathcal{I}(U)$, $\mathcal{O}_X(U)$'nun bir idealidir.
:::

$i : Z \to X$ bir kapalı daldırma olsun. Tanım gereğince $i^\flat : \mathcal{O}_X \to i_\ast\mathcal{O}_Z$ örtendir (@def:fpr-immersions). Çekirdeği olan $\mathcal{I}_Z$ bir ideal demetidir: $Z$ üzerinde sıfır olan fonksiyonlar. Şu tam diziyi elde ederiz:
$$ 0 \to \mathcal{I}_Z \to \mathcal{O}_X \to i_\ast\mathcal{O}_Z \to 0 . $$ {#eq:qcoh-ideal-sequence}
@fig:qcoh-ideal içinde gösterilmiştir. Çekirdek yalnızca kapalı alt şemaya, yani kapalı daldırmanın sınıfına bağlıdır.

::: figure fig:qcoh-ideal {fig=g13-qcoh-ideal width=0.95}
Bir $Z$ kapalı alt şemasının, burada bir $X$ düzlemindeki bir eğrinin, tam dizisi. Gölgeli küme ya da kalın eğri, sapın $0$ olmadığı noktaların kümesidir. $\mathcal{I}_Z$ ve $\mathcal{O}_X$ için bu, düzlemdir. $i_\ast\mathcal{O}_Z$ için eğridir. Eğri boyunca $\mathcal{I}_Z$'nin sapı $\mathcal{O}_{X,x}$'in bir öz idealidir, başka yerlerde ise $\mathcal{O}_{X,x}$'in tamamıdır.
:::

::: theorem thm:qcoh-closed (Kapalı alt şemalar ve idealler) {lean="none: this library has only one direction of the bijection"}
$X$ bir şema olsun. $Z \mapsto \mathcal{I}_Z$ dönüşümü, $X$'in kapalı alt şemaları ile $X$ üzerindeki kuazi koherent ideal demetleri arasında bir birebir eşlemedir. $Z$ kümesi, $\mathcal{I}_{Z, x} \ne \mathcal{O}_{X, x}$ olan $x$ noktalarından oluşur. Ayrıca alt şemalar olarak $Z \subseteq Z'$, ancak ve ancak $\mathcal{I}_{Z'} \subseteq \mathcal{I}_Z$ ise geçerlidir.
:::

::: proof
*$\mathcal{I}_Z$ kuazi koherenttir.* $U$ bir afin açık küme olsun. @cor:fpr-closed-pieces gereğince $i^{-1}(U)$, $U$'nun, $\mathcal{O}_X(U)$'nun bir $I_U$ idealiyle verilen kapalı alt şemasıdır ve $\Gamma(U, i_\ast\mathcal{O}_Z) = \mathcal{O}_X(U)/I_U$'dur. Demek ki $\mathcal{I}_Z(U) = I_U$'dur. $f \in \mathcal{O}_X(U)$ için $i^{-1}(U_f)$'nin ideali $I_U \cdot \mathcal{O}_X(U)_f = (I_U)_f$'dir. Bu, @thm:qcoh-affine teoreminin 3. maddesindeki koşuldur.

*Dönüşüm birebir örtendir.* $\mathcal{I}$ bir kuazi koherent ideal demeti ve $U$ afin açık kümeleri için $I_U = \mathcal{I}(U)$ olsun. @thm:qcoh-affine teoreminin 3. maddesi gereğince $I_{U_f} = (I_U)_f$'dir ve bu, $\mathcal{O}_X(U)_f$'nin $I_U$'nun ürettiği idealidir. Demek ki @lem:fpr-ideals gereğince bütün $U$'lar için $Z \cap U = V(I_U)$ olan tam olarak bir $Z$ kapalı alt şeması vardır. O zaman bütün afin $U$'lar için $\mathcal{I}_Z(U) = I_U = \mathcal{I}(U)$'dur. Bu kümeler bir tabandır, dolayısıyla $\mathcal{I}_Z = \mathcal{I}$'dır.

*Noktalar ve kapsamalar.* $x$ noktası, ancak ve ancak $i_\ast\mathcal{O}_Z = \mathcal{O}_X/\mathcal{I}_Z$'nin $x$'teki sapı $0$ değilse $Z$'dedir. Bir afin açık küme üzerinde son iddia @thm:fpr-closed-affine teoreminin bir parçasıdır ve iki kapsamayı da afin açık kümeler üzerinde test etmek yeter.
:::

@ex:qcoh-dvr örneğinde $\mathcal{O}_X$'in $(0, K)$ alt modülü, kuazi koherent olmayan bir ideal demetidir. $\mathcal{O}_X/(0, K)$ bölüm demetinin sapı $s$ kapalı noktasında $A$, $\eta$'da ise $0$'dır. Ama yalnız $s$ noktası olan bir kapalı alt şemanın halkası, $n \ge 1$ ile bir $A/(\pi^n)$'dir. Demek ki $(0, K)$, @exr:fpr-dvr-ideal alıştırmasındaki gibi, hiçbir kapalı alt şema vermez.

::: example ex:qcoh-ideal-operations (Kapalı alt şemalarla işlemler)
$Z$ ve $Z'$, $X$'in kapalı alt şemaları olsun.

- $Z \cap Z'$ kesişiminin ideal demeti $\mathcal{I}_Z + \mathcal{I}_{Z'}$'dür (@def:fpr-intersection).
- $\mathcal{I}_Z \cap \mathcal{I}_{Z'}$ demeti @prop:qcoh-operations gereğince kuazi koherenttir. Kapalı alt şemasının noktaları $Z \cup Z'$'dür.
- Afin $U$ için $N_U$, $\mathcal{O}_X(U)$'nun nilpotent elemanlarının ideali olsun. $a/f^n$, $\mathcal{O}_X(U)_f$'de nilpotent ise bir $m$ için $f^m a$, $\mathcal{O}_X(U)$'da nilpotenttir. Demek ki $N_U$ idealleri @lem:fpr-ideals lemmasının koşulunu sağlar ve bir kapalı alt şemadan gelirler. Bu, $X_{\mathrm{red}}$'dir (@prop:fpr-reduced) ve @thm:qcoh-closed onun ideal demetini verir.
:::

Bir yerel Noether şeması üzerinde her kuazi koherent ideal demeti koherenttir. Demek ki kapalı alt şemalar, $\mathcal{O}_X$ cebirinin $\mathcal{O}_X/\mathcal{I}$ koherent bölüm cebirlerine aittir.

## Afin morfizmalar cebir demetleridir

$\operatorname{Spec} A$ üzerinde bir afin şema bir $A$-cebiridir. Bir $X$ şemasına giden bir afin morfizma nedir? Bir cebir demetidir. Bir *kuazi koherent $\mathcal{O}_X$-cebiri*, $\mathcal{A}$'yı bir kuazi koherent $\mathcal{O}_X$-modülü yapan bir $\mathcal{O}_X \to \mathcal{A}$ homomorfizmasıyla birlikte bir $\mathcal{A}$ değişmeli halka demetidir.

::: theorem thm:qcoh-relative-spec (Bağıl spektrum) {lean="none: the proof needs the relative spectrum of a quasi-coherent sheaf of algebras, which this library has not stated yet"}
$X$ bir şema ve $\mathcal{A}$ bir kuazi koherent $\mathcal{O}_X$-cebiri olsun.

1. $\mathcal{O}_X$-cebirlerinin bir $\pi_\ast\mathcal{O} \cong \mathcal{A}$ izomorfizmasıyla bir $\pi : \operatorname{Spec}_X \mathcal{A} \to X$ afin morfizması vardır. $U \subseteq X$ afin açık kümesi için $\pi^{-1}(U)$ şeması $\operatorname{Spec}\mathcal{A}(U)$'dur.
2. Her $t : T \to X$ morfizması için, $T \to \operatorname{Spec}_X\mathcal{A}$ $X$-morfizmaları ile $\mathcal{O}_X$-cebirlerinin $\mathcal{A} \to t_\ast\mathcal{O}_T$ homomorfizmaları arasında, $T$'de doğal olan bir birebir eşleme vardır.
3. Her $f : Y \to X$ afin morfizması $\operatorname{Spec}_X f_\ast\mathcal{O}_Y \to X$'e izomorftur.
:::

::: proof
1. Bir $U$ afin açık kümesi için, $\pi_U : Y_U \to U$ morfizmasıyla, $Y_U = \operatorname{Spec}\mathcal{A}(U)$ olsun. $V \subseteq U$ afin ve açık olsun. $V$'ye kısıtlama, $V \to U$ altındaki geri çekmedir, dolayısıyla @prop:qcoh-tilde-rules önermesinin 3. maddesi gereğince $\mathcal{A}(V) = \mathcal{O}_X(V) \otimes_{\mathcal{O}_X(U)} \mathcal{A}(U)$'dur. Bu, $Y_V = V \times_U Y_U$ demektir (@lem:fpr-affine). Demek ki $Y_V \to Y_U$, görüntüsü $\pi_U^{-1}(V)$ olan bir açık daldırmadır (@lem:fpr-open).

   $U$ ve $U'$ afin açık kümeler olsun. Her afin $V \subseteq U \cap U'$ için $\pi_U^{-1}(V)$ ve $\pi_{U'}^{-1}(V)$ açık alt şemalarının ikisi de $Y_V$ ile özdeşleştirilir. $V' \subseteq V$ için özdeşleştirmeler uyuşur, çünkü $\mathcal{A}$'nın kısıtlama dönüşümleri bileşkeye uyar. Demek ki $\pi_U^{-1}(U \cap U')$'nden $\pi_{U'}^{-1}(U \cap U')$'ne bir izomorfizmaya yapışırlar (@prop:lrs-glue-morphisms). Koçevrim koşulu geçerlidir, çünkü her afin $V \subseteq U \cap U' \cap U''$ üzerinde üç parçanın hepsi $Y_V$ ile özdeşleştirilir. @thm:schm-glue gereğince $Y_U$'lar bir $Y$ şemasına, $\pi_U$'lar ise $\pi^{-1}(U) = Y_U$ olan bir $\pi : Y \to X$'e yapışır. $U$ afin açık kümeleri $X$'i örter, dolayısıyla $\pi$ afindir (@thm:mph-affine-local). $\pi_\ast\mathcal{O}_Y$'nin $U$ üzerindeki kesitleri, kısıtlamayla uyumlu olarak, $\mathcal{A}(U)$'dur. Demek ki $\pi_\ast\mathcal{O}_Y \cong \mathcal{A}$'dır (@exr:lrs-basis-morphisms) ve bu, bir taban üzerinde öyle olduğundan çarpımlara uyar.
2. Bir $h : T \to Y$ $X$-morfizması, bütün $U$ afin açık kümeleri için, $V \subseteq U$ üzerinde uyuşan bir $h_U : t^{-1}(U) \to Y_U$ $U$-morfizmaları ailesidir. @thm:aff-adjunction gereğince $h_U$, $\mathcal{O}_X(U)$-cebirlerinin bir $\mathcal{A}(U) \to \Gamma(t^{-1}(U), \mathcal{O}_T) = (t_\ast\mathcal{O}_T)(U)$ homomorfizmasıdır. $V \subseteq U$ üzerindeki koşul, bu dönüşümlerin kısıtlamayla değişmeli olduğunu söyler. @exr:lrs-basis-morphisms gereğince böyle bir aile bir demet morfizmasıdır ve bir taban üzerinde öyle olduğundan çarpımlara uyar.
3. Bir afin morfizma kuazi kompakt ve kuazi ayrılmıştır, dolayısıyla $\mathcal{A} = f_\ast\mathcal{O}_Y$ kuazi koherenttir (@thm:qcoh-direct-image). 2\. madde gereğince $\mathcal{A}$'nın birim dönüşümü bir $Y \to \operatorname{Spec}_X\mathcal{A}$ $X$-morfizması verir. Bir $U$ afin açık kümesi üzerinde bu, $f^{-1}(U) \to \operatorname{Spec}\Gamma(f^{-1}(U), \mathcal{O}_Y)$ kanonik morfizmasıdır. $f^{-1}(U)$ afin olduğundan bu bir izomorfizmadır.
:::

$\operatorname{Spec}_X \mathcal{A}$ şeması $\mathcal{A}$'nın **bağıl spektrum**udur (relative spectrum). $X = \operatorname{Spec} A$ için bu $\operatorname{Spec}\Gamma(X, \mathcal{A})$'dır.

::: example ex:qcoh-relative-spec (Dört cebir demeti)
- $\mathcal{A} = \mathcal{O}_X[x_1, \dots, x_n]$ polinomları $\mathbb{A}^n_X$ afin uzayını verir. 2\. madde gereğince $X$ üzerinde bir $T \to \mathbb{A}^n_X$ morfizması, $T$ üzerinde $n$ fonksiyonun bir seçimidir.
- Bir $\mathcal{I}$ kuazi koherent ideal demeti için $\mathcal{O}_X/\mathcal{I}$ cebiri, @thm:qcoh-closed teoreminin kapalı alt şemasını verir.
- $X$ bir tamlık şeması ve $\nu : X' \to X$ onun normalleştirmesi olsun (@thm:mph-normalization). $\nu$ morfizması tamdır, dolayısıyla afindir ve $\mathcal{A} = \nu_\ast\mathcal{O}_{X'}$, @thm:qcoh-direct-image gereğince kuazi koherenttir. Boş olmayan afin $U$ için $\mathcal{A}(U)$ halkası, $\mathcal{O}_X(U)$'nun fonksiyon cismindeki tam kapanışıdır.
- $\mathcal{F}$ bir kuazi koherent demet olsun. $\mathcal{O}_X \oplus \mathcal{F}$ modülü, $(a, s)(b, t) = (ab, at + bs)$ ile bir cebir olur. Spektrumunun noktaları $X$'inkilerle aynıdır ve $\mathcal{F}$ onda, karesi $0$ olan bir ideal demetidir.
:::

::: check chk:qcoh-ideals
1. $x$, $X = \mathbb{P}^1_k$'nin, koordinatları $(0 : 1)$ olan bir kapalı noktası olsun. $\mathcal{I}_x$'i iki standart afin parça üzerinde betimleyin. Kısıtlamalardan hangileri serbesttir?
2. Bir $X$ tamlık şemasının hangi $Z$ kapalı alt şemaları için $\mathcal{I}_Z$, $0$ demetidir? Hangileri için $\mathcal{O}_X$'tir?
3. $\mathcal{A} = \mathcal{O}_X \times \mathcal{O}_X$ olsun. $\operatorname{Spec}_X\mathcal{A}$ nedir? $\mathcal{A} = 0$ için nedir?
4. $j : U \to X$, delinmiş düzlemin düzleme kapsaması olsun. $\operatorname{Spec}_X j_\ast\mathcal{O}_U$'yu hesaplayın. Neden $U$ değildir?
:::
