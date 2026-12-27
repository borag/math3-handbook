---
title: "Şemalar"
source: content/G13-schemes/03-schemes-and-gluing/02-schm-schemes.md
source_hash: "7565c3a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

$\mathbb{Z}$ üzerindeki, sonsuzdaki noktalarıyla birlikte alınan doğru bir halkanın $\operatorname{Spec}$'i değildir, ama her noktasının böyle olan bir komşuluğu vardır. Bir şemanın koşulu budur. Bir manifoldun koşuluna benzer; $\mathbb{R}^n$'nin açık kümelerinin yerinde afin şemalar vardır.

::: definition def:schm-scheme (Şema)
Her noktasının, $(U, \mathcal{O}_X|_U)$ bir [[affine-scheme|afin şema]] olacak biçimde bir $U$ açık komşuluğu olan bir $X$ [[locally-ringed-space|yerel halkalı uzayına]] bir **şema** (scheme) denir. *Şemaların bir morfizması*, yerel halkalı uzayların bir morfizmasıdır.

Bir $U \subseteq X$ açık kümesi, $(U, \mathcal{O}_X|_U)$ bir afin şema ise *afindir*. $X$'in bir *afin açık örtüsü*, afin açık kümelerle bir örtüdür.
:::

::: lean def:schm-scheme
:::

Demek ki şemaların bir morfizması, fonksiyonların, sıfırları sıfırlara gönderen bir geri çekmesiyle birlikte sürekli bir dönüşümdür (@prop:lrs-vanish). Bir $X$ şeması ve bir $A$ halkası için @thm:aff-adjunction bütün $X \to \operatorname{Spec} A$ morfizmalarını verir: bunlar $A \to \Gamma(X, \mathcal{O}_X)$ halka homomorfizmalarıdır.

$U$, halkası $A = \mathcal{O}_X(U)$ olan bir afin açık küme ise $U$'yu @cor:aff-canonical-map içindeki kanonik izomorfizmayla $\operatorname{Spec} A$ ile özdeşleştiririz. $f \in A$ için $U_f = D(f)$ açık kümesi, halkası $A_f$ olan bir afin kümedir (@prop:aff-basic-affine). Bu kümelere $U$'nun *temel açık kümeleri* deriz. @fig:schm-pieces, üç afin parçalı bir eğri gösterir.

::: figure fig:schm-pieces {fig=g13-schm-pieces width=0.95}
Üç afin açık kümeyle örtülen bir $X$ eğrisi ve üç spektrum. $A_1$, $A_2$ ve $A_3$ halkaları parçalar üzerindeki fonksiyonlardır. $X$ üzerindeki bir global fonksiyon, ortak kısımlarda uyuşan elemanların bir üçlüsüdür.
:::

::: example ex:schm-first (Bazı şemalar ve şema olmayan iki uzay)
1. Bir afin şema bir şemadır, $\operatorname{Spec} 0$ boş uzayı da öyledir.
2. Herhangi bir afin şemalar ailesinin ayrık birleşimi bir şemadır (@ex:lrs-disjoint-union).
3. $\mathbb{P}^1_{\mathbb{Z}}$ bir şemadır, çünkü her nokta iki afin doğrunun birindedir.
4. Yalnız bir noktası ve $\mathbb{Z}_{(3)}$ halkası olan uzay bir yerel halkalı uzaydır, ama bir şema değildir. Noktanın biricik komşuluğu bütün uzaydır ve $\operatorname{Spec}\mathbb{Z}_{(3)}$'ün iki noktası vardır.
5. $\mathbb{R}$ doğrusu, sürekli fonksiyonlarıyla, bir yerel halkalı uzaydır, ama bir şema değildir. Bir afin şema kuazi kompakttır (@prop:prsp-quasi-compact) ve $\mathbb{R}$'nin boş olmayan hiçbir açık kümesi kuazi kompakt değildir.
:::

## Şemaların açık parçaları

::: proposition prop:schm-basis (Afin açık kümeler bir taban oluşturur)
$X$ bir şema olsun.

1. Afin açık kümeler $X$'in topolojisinin bir tabanıdır.
2. Her $U \subseteq X$ açık kümesi için $(U, \mathcal{O}_X|_U)$ açık alt uzayı bir şemadır.
3. $U$ ve $V$ afin açık kümeler ve $x \in U \cap V$ olsun. $x \in W \subseteq U \cap V$ olan ve hem $U$'nun hem de $V$'nin bir temel açık kümesi olan bir $W$ açık kümesi vardır.
:::

::: proof
1. $W$ açık ve $x \in W$ olsun. $x$ noktasının bir $U$ afin açık komşuluğu vardır. $U$'nun temel açık kümeleri $U$'nun topolojisinin bir tabanıdır, dolayısıyla bunlardan biri $x$'i içerir ve $W \cap U$'nun içindedir. Bu küme afindir.
2. Madde 1 gereğince $U$'nun her noktasının $U$'nun içinde bir afin açık komşuluğu vardır.
3. $x \in U_f \subseteq U \cap V$ olan bir $f \in \mathcal{O}_X(U)$ ve sonra $x \in V_g \subseteq U_f$ olan bir $g \in \mathcal{O}_X(V)$ seçin. $W = V_g$ koyun. $g$'nin $U_f$'ye kısıtlaması $\mathcal{O}_X(U)_f$'nin bir elemanıdır, dolayısıyla $h \in \mathcal{O}_X(U)$ olmak üzere $h/f^n$'dir. $W$ kümesi, $U_f$'nin $g$'nin $0$ olmadığı noktalarından oluşur. $U_f$ üzerinde $f$ fonksiyonu bir tersinir elemandır, dolayısıyla bunlar $U_f$'nin $h$'nin $0$ olmadığı noktalarıdır. Demek ki $W = U_f \cap U_h = U_{fh}$'dir.
:::

::: lean prop:schm-basis
:::

$(U, \mathcal{O}_X|_U)$ şemasına $X$'in bir **açık alt şema**sı (open subscheme) denir. Görüntüsü $U$'nun içinde olan bir $Y \to X$ morfizması, @sec:lrs-open kısmında gördüğümüz gibi, bir $Y \to U$ morfizmasıyla aynı şeydir.

::: example ex:schm-punctured (Afin olmayan bir açık alt şema)
$k$ bir cisim ve $U$, orijini çıkarılmış $\operatorname{Spec} k[x, y]$ düzlemi olsun. @prop:schm-basis gereğince $U$, $D(x)$ ve $D(y)$ afin açık örtüsüyle bir şemadır. @prop:aff-punctured gereğince afin değildir ve $\Gamma(U, \mathcal{O}_U) = k[x, y]$'dir. Demek ki bir şema, bir afin şemanın içindeki iki afin açık kümenin birleşimi olup yine de afin olmayabilir.
:::

İki afin açık kümenin bir kesişimi açıktır, dolayısıyla bir şemadır, ama afin olmak zorunda değildir. @ex:schm-two-origins bunu gösterir. Önermenin 3. maddesi burada yardımcı olur: küçük temel açık kümeler iki afin parçaya da aittir.

::: pitfall pit:schm-points-map (Bir morfizma, noktalar üzerindeki dönüşümünden fazlasıdır)
$A$, bir $p$ asal sayısı için $p = 0$ olan bir halka olsun. O zaman $\varphi(a) = a^p$ bir $A \to A$ halka homomorfizmasıdır ve her $\mathfrak{p}$ asal ideali için $\varphi^{-1}(\mathfrak{p}) = \mathfrak{p}$'dir. Demek ki $\varphi$'nin $\operatorname{Spec} A \to \operatorname{Spec} A$ morfizması noktalar üzerinde birim dönüşümdür. $A = \mathbb{F}_p[t]$ için birim morfizma değildir, çünkü $t$ fonksiyonunu geriye, $t^p$'ye taşır. İki morfizmanın eşit olduğunu göstermek için fonksiyonları da karşılaştırın.
:::

::: check chk:schm-schemes
1. $\operatorname{Spec}\mathbb{Z} \setminus \{(2), (3)\}$ açık alt kümesi afin midir? Halkası nedir?
2. $X$ yalnız bir noktası olan bir şema olsun. $X$'in afin olduğunu gösterin. Hangi halkalar ortaya çıkar?
3. Bir $X$ şemasından $\operatorname{Spec}\mathbb{Z}[t]$'ye ve $\operatorname{Spec}\mathbb{Z}[t, t^{-1}]$'e giden morfizmaları betimleyin.
4. $U$, $X$'in bir afin açık kümesi ve $f \in \Gamma(X, \mathcal{O}_X)$ olsun. $U \cap X_f$ neden afindir?
:::
