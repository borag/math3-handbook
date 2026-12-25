---
title: "Geometrik noktalar"
source: content/G13-schemes/04-fibre-products/08-fpr-geometric.md
source_hash: "e1c987ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki karmaşık doğrulu bir gerçek nokta

$x^2 + y^2$ polinomu $\mathbb{R}$ üzerinde indirgenemezdir. Demek ki $X = \operatorname{Spec}\mathbb{R}[x, y]/(x^2 + y^2)$ bir tamlık şemasıdır. $\mathbb{C}$ üzerinde polinom $(x + iy)(x - iy)$'dir ve $X_{\mathbb{C}}$ iki doğrunun birleşimidir. İki doğru, $X$'in kalan sınıfı cismi $\mathbb{R}$ olan biricik noktası olan orijinde kesişir (@fig:fpr-geometric). Karmaşık eşlenik alma, doğruların yerlerini değiştirir. Demek ki $\mathbb{R}$ üzerinde bunlar tek bir eğridir.

::: figure fig:fpr-geometric {fig=g13-fpr-geometric width=0.9}
$x^2 + y^2 = 0$ şeması. Altta: $\mathbb{R}$ üzerinde, yalnız bir gerçek noktası olan tek bir indirgenemez eğri vardır. Üstte: $\mathbb{C}$ üzerinde iki doğru vardır ve $\sigma$ eşlenik alması yerlerini değiştirir. İçi boş noktalar, $X$'in kalan sınıfı cismi $\mathbb{C}$ olan bir kapalı noktası ve onun üzerindeki iki noktadır.
:::

Cismin bütün genişletilmelerinden sonra kalan bir özellik, denklemler hakkında daha çok, cisim hakkında daha az şey söyler. Böyle özellikleri *geometrik olarak* sözüyle adlandırırız. Bir nokta da yeterince büyük bir cisimle alınabilir.

::: definition def:fpr-geometric-point (Geometrik nokta)
Bir $X$ şeması için, $\Omega$ cebirsel kapalı bir cisim olmak üzere bir $\operatorname{Spec}\Omega \to X$ morfizmasına $X$'in bir **geometrik nokta**sı (geometric point) denir.
:::

::: lean def:fpr-geometric-point
:::

Bir geometrik nokta, bir $\kappa(x) \to \Omega$ homomorfizmasıyla birlikte bir $x \in X$ noktasıdır (@prop:schm-points). $k$, bir cebirsel kapanışı $\overline{k}$ olan bir cisim ve $X$, sonlu üreteçli $k$-cebirlerinin spektrumlarıyla bir örtüsü olan bir $k$-şeması olsun. @eq:fpr-base-change gereğince $\operatorname{Spec}\overline{k} \to X$ $k$-morfizmaları $X_{\overline{k}}$'nin $\overline{k}$-rasyonel noktalarıdır. @prop:nlst-residue-fields gereğince bunlar $X_{\overline{k}}$'nin afin parçalarının kapalı noktalarıdır. $X = \operatorname{Spec} k[x_1, \dots, x_n]/(F_1, \dots, F_r)$ için bunlar $\overline{k}^n$'deki çözümlerdir. $X$'in bir $x$ kapalı noktası, her $\kappa(x) \to \overline{k}$ $k$-homomorfizması için bir tane olmak üzere, bunların en çok $[\kappa(x) : k]$ tanesinin görüntüsüdür.

## Geometrik özellikler

::: definition def:fpr-geometrically (Geometrik olarak indirgenemez, indirgenmiş, bağlantılı)
$X$, bir $k$ cismi üzerinde bir şema olsun. $k$'nin her $K$ genişleme cismi için $X_K$ indirgenemez ise $X$'e $k$ üzerinde bir **geometrik olarak indirgenemez şema** (geometrically irreducible scheme) denir. Her $X_K$ indirgenmiş ise *geometrik olarak indirgenmiş*, her $X_K$ bağlantılı ise *geometrik olarak bağlantılıdır*. Her $X_K$ bir tamlık şeması ise *geometrik olarak tamlık şemasıdır*.
:::

::: lean def:fpr-geometrically
:::

$k$ cismi tanımın bir parçasıdır. $\operatorname{Spec}\mathbb{C}$ şeması $\mathbb{C}$ üzerinde geometrik olarak indirgenemezdir, ama $\mathbb{R}$ üzerinde değildir. Tanım bütün $K$ cisimlerini ister. $K = \overline{k}$'nin yettiğini gösteriyoruz. Cebir G7'den gelir.

::: lemma lem:fpr-domain (Cebirsel kapalı bir cisim üzerinde tamlık bölgeleri) {lean="none: the proof is long and is left to a later pass"}
$k$ cebirsel kapalı bir cisim, $A$ ve $B$ de tamlık bölgesi olan $k$-cebirleri olsun. O zaman $A \otimes_k B$ bir tamlık bölgesidir.
:::

::: proof
$A \otimes_k B$'de $uv = 0$ olsun. $u$ ve $v$'de $A$ ve $B$'nin sonlu sayıda elemanı bulunur. Bunlar $A_0$ ve $B_0$ alt cebirlerini üretir ve bir cisim üzerindeki modüller düz olduğundan $A_0 \otimes_k B_0 \to A \otimes_k B$ birebirdir (@prop:injf-projective-flat). Demek ki $A_0 \otimes_k B_0$'da $uv = 0$'dır. Bu halka @cor:avar-tensor-domain gereğince bir tamlık bölgesidir. Buradan $u = 0$ ya da $v = 0$ çıkar.
:::

::: proposition prop:fpr-geometric-test (Cebirsel kapanış yeter) {lean="none: the proof is long and is left to a later pass"}
$X$, bir $k$ cismi üzerinde bir şema olsun. $X_{\overline{k}}$ indirgenemez ise $X$ geometrik olarak indirgenemezdir.
:::

::: proof
*Ortak bir cisim.* $K$, $k$'nin bir genişleme cismi olsun. $\overline{k} \otimes_k K$ halkası $0$ değildir. $L$ onun bir kalan sınıfı cismi olsun. O zaman $L$, $\overline{k}$'yi ve $K$'yi içerir. $X_L = (X_K)_L$'dir ve $X_L \to X_K$ izdüşümü @prop:fpr-points gereğince örtendir. İndirgenemez bir uzayın görüntüsü indirgenemezdir. Demek ki $X_L$'nin indirgenemez olması yeter. Bu, $(X_{\overline{k}})_L$'dir. Demek ki $k = \overline{k}$ ve $X$'in indirgenemez olduğunu varsayabiliriz.

*İndirgenmiş şemalar yeter.* $X_{\mathrm{red}} \to X$ kapalı daldırmasının taban değişimi $(X_{\mathrm{red}})_L \to X_L$'dir. Bu bir kapalı daldırmadır ve @prop:fpr-points gereğince örtendir. Demek ki bir homeomorfizmadır ve $X$'in yerine $X_{\mathrm{red}}$'i koyabiliriz. Bu şema bir tamlık şemasıdır (@prop:schm-integral).

*Tamlık şeması olan parçalar.* $U = \operatorname{Spec} A$, $X$'in boş olmayan bir afin açık kümesi olsun. O zaman $A$ bir tamlık bölgesidir ve $X_L$'nin $U_L = \operatorname{Spec}(A \otimes_k L)$ açık parçası @lem:fpr-domain gereğince indirgenemezdir. Böyle iki $U_L$ ve $V_L$ parçası kesişir, çünkü $U \cap V \ne \varnothing$'dir ve $X_L \to X$ örtendir. $O$ ve $O'$, $X_L$'nin boş olmayan açık kümeleri olsun. O zaman $O$ bir $U_L$ ile, $O'$ de bir $V_L$ ile kesişir. İndirgenemez $U_L$ uzayında boş olmayan $O \cap U_L$ ve $U_L \cap V_L$ açık kümeleri kesişir. Demek ki $O$, $V_L$ ile kesişir. $V_L$'de boş olmayan $O \cap V_L$ ve $O' \cap V_L$ açık kümeleri kesişir. Demek ki $O \cap O' \ne \varnothing$'dir.
:::

Aynısı bağlantılı şemalar için de doğrudur. @exr:fpr-rational-connected çözümünün son adımı bunu ispatlar. İndirgenmiş şemalar için bu, sıradaki sonucun bir maddesidir.

## Mükemmel bir cisim üzerinde indirgenmiş

::: proposition prop:fpr-perfect (Mükemmel bir cisim üzerinde indirgenmiş şemalar) {lean="none: the proof is long and is left to a later pass"}
$X$, bir $k$ cismi üzerinde bir şema olsun.

1. $k$ mükemmel ve $X$ indirgenmiş ise $X$ geometrik olarak indirgenmiştir.
2. Her $k$ cismi için: $X_{\overline{k}}$ indirgenmiş ise $X$ geometrik olarak indirgenmiştir.
:::

$k$ üzerindeki her indirgenemez polinom ayrılabilir ise $k$'nin mükemmel olduğunu hatırlayın (@def:sepn-perfect). Bu, karakteristik $0$'da geçerlidir; karakteristik $p$'de ise ancak ve ancak her eleman bir $p$'inci kuvvet ise geçerlidir (@thm:sepn-perfect-fields).

::: proof
1. $X$ şeması afin açık kümelerle örtülür, dolayısıyla $A$ indirgenmiş bir $k$-cebiri olmak üzere $X = \operatorname{Spec} A$ ve $K$, $k$'nin bir genişleme cismi olsun. $A \otimes_k K$'nin indirgenmiş olduğunu gösteriyoruz. $k$ cismi üzerinde $M \mapsto M \otimes_k N$'nin birebir dönüşümleri koruduğunu birkaç kez kullanıyoruz.

   *Sonlu üreteçli cebirler.* $A \otimes_k K$'nin nilpotent bir elemanı, tensörlerin sonlu bir toplamıdır. Demek ki $A$'nın sonlu üreteçli bir $A_0$ alt cebiri için $A_0 \otimes_k K$'dedir. Bu bir alt halkadır ve $A_0$ indirgenmiştir. Demek ki $A$'nın sonlu üreteçli olduğunu varsayabiliriz.

   *Cisimler.* Şimdi $A$ bir Noether halkasıdır, dolayısıyla sonlu sayıda $\mathfrak{p}_1, \dots, \mathfrak{p}_m$ minimal asalı vardır (@thm:prsp-components). Bunların kesişimi $(0)$ nilradikalidir. $F_i$, $A/\mathfrak{p}_i$'nin kesirler cismi olsun. O zaman $A \to F_1 \times \dots \times F_m$ birebirdir, $A \otimes_k K \to \prod_i F_i \otimes_k K$ da öyledir. Demek ki $k$'nin sonlu üreteçli bir $F$ genişleme cismi için $F \otimes_k K$'nin indirgenmiş olması yeter.

   *Ayrılabilir bir genişleme.* $k$ mükemmel olduğundan @lem:vdim-separating, $F$'nin $k$ üzerinde cebirsel bağımsız olan $t_1, \dots, t_r$ elemanlarını, $F$, $E = k(t_1, \dots, t_r)$ üzerinde sonlu ve ayrılabilir olacak biçimde verir. @thm:sepn-primitive-element gereğince, ayrılabilir indirgenemez bir $G$ polinomuyla $F = E[y]/(G)$'dir. $E \otimes_k K$ halkası, $k[t_1, \dots, t_r] \otimes_k K = K[t_1, \dots, t_r]$'nin, paydaları sıfırdan farklı olan bir kesirler halkasıdır. Demek ki $M = K(t_1, \dots, t_r)$'nin bir alt halkasıdır. Şimdi $F$ bir serbest $E$-modülüdür. Demek ki
   $$ F \otimes_k K = F \otimes_E (E \otimes_k K) \subseteq F \otimes_E M = M[y]/(G) . $$ {#eq:fpr-separable}
   $G$ ve $G'$ polinomlarının $E$ üzerindeki en büyük ortak böleni $1$'dir, dolayısıyla $M$ üzerinde de öyledir (@thm:sepn-multiple-root). Demek ki $G$'nin $M$ üzerinde çok katlı indirgenemez çarpanı yoktur. @thm:tnsm-fields gereğince $M[y]/(G)$ halkası cisimlerin bir çarpımıdır ve indirgenmiştir.
2. $K$, $k$'nin bir genişleme cismi ve $L$, @prop:fpr-geometric-test ispatındaki gibi, $\overline{k}$'yi ve $K$'yi içeren bir cisim olsun. $\overline{k}$ cismi mükemmeldir. 1\. madde gereğince $X_L = (X_{\overline{k}})_L$ şeması indirgenmiştir. $X$'in bir $\operatorname{Spec} A$ afin açık kümesi için $A \otimes_k K$ halkası $A \otimes_k L$'nin bir alt halkasıdır. Demek ki $X_K$ indirgenmiştir.
:::

Mükemmel olmayan bir cisim için 1. maddeye her zaman bir karşı örnek vardır. $a \in k$'nin $k$'de bir $p$'inci kökü olmasın ve $u^p = a$ olmak üzere $K = k(u)$ olsun. $a$'nın bir $p$'inci kökü olmadığından $x^p - a$ indirgenemezdir ve hesap @ex:fpr-fields örneğinin 2. maddesindekiyle aynıdır: $K \otimes_k K = K[\varepsilon]/(\varepsilon^p)$. Demek ki $\operatorname{Spec} K$ indirgenmiştir ve $k$ üzerinde geometrik olarak indirgenmiş değildir.

::: example ex:fpr-geometric (Rasyonel sayılar üzerinde eğriler)
1. $C_{\mathbb{Q}}$ çemberi geometrik olarak tamlık şemasıdır. $\overline{\mathbb{Q}}$ üzerinde $u = x + iy$ ve $v = x - iy$ koyun. O zaman $x^2 + y^2 - 1 = uv - 1$'dir ve halka, bir tamlık bölgesi olan $\overline{\mathbb{Q}}[u, u^{-1}]$'dir. Demek ki $C_{\overline{\mathbb{Q}}}$ indirgenemez ve indirgenmiştir ve iki önerme uygulanır.
2. $\mathbb{Q}$ üzerindeki $x^2 - 2y^2 = 0$ şeması bir tamlık şemasıdır. $\mathbb{Q}(\sqrt{2})$ üzerinde iki doğrunun birleşimidir. Geometrik olarak bağlantılıdır, çünkü iki doğru da orijini içerir.
3. $\mathbb{A}^2_{\mathbb{Q}}$'daki $x^2 = 2$ şeması, halkası $\mathbb{Q}(\sqrt{2})[y]$ olan bir tamlık şemasıdır. $\mathbb{Q}(\sqrt{2})$ üzerinde iki doğrunun ayrık birleşimidir. Geometrik olarak bağlantılı değildir.
:::

Üçüncü örnekte kalan sınıfı cismi $\mathbb{Q}$ olan bir nokta yoktur. Bu bir rastlantı değildir: $k$-rasyonel bir noktası olan bağlantılı bir $k$-şeması geometrik olarak bağlantılıdır (@exr:fpr-rational-connected).

::: check chk:fpr-geometric
1. $\mathbb{A}^2_{\mathbb{Q}}$'daki $x^2 - cy^2 = 0$ şeması hangi $c \in \mathbb{Q}$ için geometrik olarak indirgenemezdir? Hangi $c$ için geometrik olarak indirgenmiştir?
2. $\operatorname{Spec}\mathbb{Q}[x]/(x^3 - 2)$'nin $\Omega = \mathbb{C}$ ile kaç geometrik noktası vardır? Şemanın kaç noktası vardır?
3. $X$, $k$ üzerinde geometrik olarak indirgenemez bir şema ve $K$, $k$'nin bir genişleme cismi olsun. $X_K$, $K$ üzerinde geometrik olarak indirgenemez midir?
4. @prop:fpr-perfect ispatı $k$'nin mükemmel olduğunu nerede kullanır?
:::
