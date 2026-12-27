---
title: "Modül demetleri"
source: content/G13-schemes/08-quasi-coherent-sheaves/02-qcoh-modules.md
source_hash: "2ffa86e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yapı demeti üzerinde modüller

::: definition def:qcoh-module (Modül demeti)
$X$ bir halkalı uzay olsun. $X$ üzerinde bir **modül demeti** (sheaf of modules), ya da bir $\mathcal{O}_X$-*modülü*, bir $\mathcal{F}$ değişmeli grup demeti ile her $U$ açık kümesi için $\mathcal{F}(U)$ üzerinde, şunu sağlayan bir $\mathcal{O}_X(U)$-modülü yapısıdır:
$$ (as)|_V = a|_V \, s|_V \qquad \text{şunlar için: } V \subseteq U,\ a \in \mathcal{O}_X(U),\ s \in \mathcal{F}(U) . $$
$\mathcal{O}_X$-modüllerinin bir $\varphi : \mathcal{F} \to \mathcal{G}$ *morfizması*, her $\varphi_U$, $\mathcal{O}_X(U)$-doğrusal olacak biçimde bir demet morfizmasıdır. $\mathcal{F}$'nin bir $\mathcal{O}_X$-*alt modülü*, her $\mathcal{F}'(U)$, $\mathcal{F}(U)$'nun bir alt modülü olacak biçimde bir $\mathcal{F}'$ alt demetidir.
:::

::: lean def:qcoh-module
:::

$\mathcal{O}_X$ yapı demeti bir $\mathcal{O}_X$-modülüdür. $\mathcal{F}_x$ sapı, $a_x s_x = (as)_x$ ile, $\mathcal{O}_{X, x}$ üzerinde bir modüldür. Bir $U$ açık kümesine kısıtlama için $\mathcal{F}|_U$ yazarız. Bu, $\mathcal{O}_U = \mathcal{O}_X|_U$ üzerinde bir modüldür.

Değişmeli grup demetleriyle hangi kuruluşlar $\mathcal{O}_X$-modülleri verir? Bir $\varphi$ morfizmasının çekirdeği $U \mapsto \ker \varphi_U$'dur ve bu bir alt modüldür. Koçekirdek ve görüntü için, $\mathcal{O}_X$-modüllerinin bir $\mathcal{P}$ ön demetinin demetleştirmesine ihtiyacımız vardır. Demetleştirmenin $U$ üzerindeki bir kesiti, yerel olarak $\mathcal{P}$'nin kesitlerinden gelen bir $(p_x)_{x \in U}$ filizler ailesidir (@thm:shv-sheafification). $a \in \mathcal{O}_X(U)$ ise $(a_x p_x)_x$ yine böyle bir ailedir. Demek ki demetleştirme bir $\mathcal{O}_X$-modülüdür ve $\mathcal{P}$'den bir $\mathcal{O}_X$-modülüne giden her morfizma, onun üzerinden doğrusal bir dönüşümle çarpanlanır.

::: proposition prop:qcoh-abelian (Çekirdekler, koçekirdekler, tam diziler)
$X$ bir halkalı uzay olsun. $\mathcal{O}_X$-modüllerinin bir morfizmasının, değişmeli grup demetleri için alınan çekirdeği, görüntüsü ve koçekirdeği $\mathcal{O}_X$-modülleridir. $\mathcal{O}_X$-modülleri bir Abel kategorisi oluşturur. $\mathcal{O}_X$-modüllerinin bir dizisi, ancak ve ancak bütün noktalardaki sapların dizileri tam ise tamdır.
:::

::: proof
Birinci iddiayı gördük. Çekirdeğin ve koçekirdeğin evrensel özellikleri doğrusal dönüşümler için geçerlidir, çünkü verdikleri dönüşümler doğrusaldır. Değişmeli grup demetlerinin bir izomorfizması olan bir morfizmanın tersi doğrusaldır. Demek ki bir [[abelian-category|Abel kategorisinin]] aksiyomları değişmeli grup demetleri için olanlardan çıkar, saplar üzerindeki test de öyle (@thm:shv-abelian).
:::

::: lean prop:qcoh-abelian
:::

$\bigoplus_i \mathcal{F}_i$ *direkt toplamı*, $U \mapsto \bigoplus_i \mathcal{F}_i(U)$'nun demetleştirmesidir. Sonlu sayıda toplanan için bu ön demet zaten bir demettir. Sapları sapların direkt toplamlarıdır ve ondan bir morfizma, bir $\mathcal{F}_i \to \mathcal{G}$ morfizmaları ailesidir.

Bir $s \in \Gamma(X, \mathcal{F})$ kesiti, $a \mapsto as$ ile, bir $\mathcal{O}_X \to \mathcal{F}$ morfizmasıyla aynı şeydir. Demek ki bir $(s_i)_{i \in I}$ kesitler ailesi, $\mathcal{O}_X$'in kopyalarının direkt toplamı olan $\mathcal{O}_X^{(I)}$'den bir morfizmayla aynı şeydir. Bu morfizma örten ise, yani $s_i$'lerin filizleri her $\mathcal{F}_x$ sapını üretiyorsa, kesitler $\mathcal{F}$'yi *üretir*.

## Tensör çarpımları ve homomorfizma demetleri

::: definition def:qcoh-tensor (Tensör çarpımı ve homomorfizma demeti) {lean="none: the definition is left to a later pass, with the results that use it"}
$\mathcal{F}$ ve $\mathcal{G}$, $\mathcal{O}_X$-modülleri olsun.

1. $\mathcal{F} \otimes_{\mathcal{O}_X} \mathcal{G}$, yani **modül demetlerinin tensör çarpımı** (tensor product of sheaves of modules), $U \mapsto \mathcal{F}(U) \otimes_{\mathcal{O}_X(U)} \mathcal{G}(U)$ ön demetinin demetleştirmesidir.
2. $\mathcal{H}om_{\mathcal{O}_X}(\mathcal{F}, \mathcal{G})$ **homomorfizma demeti**nin (sheaf of homomorphisms) $U$ üzerindeki kesitleri, bilinen kısıtlamayla, $\mathcal{O}_U$-modüllerinin $\mathcal{F}|_U \to \mathcal{G}|_U$ morfizmalarıdır.
:::

İkinci kural zaten bir demettir, çünkü morfizmalar yapışır (@lem:lrs-glue-maps). $U \mapsto \operatorname{Hom}(\mathcal{F}(U), \mathcal{G}(U))$ değildir: bir $\mathcal{F}(U) \to \mathcal{G}(U)$ doğrusal dönüşümü daha küçük açık kümeler hakkında hiçbir şey söylemez, dolayısıyla bu kuralın kısıtlama dönüşümleri yoktur.

Birinci kuralın demetleştirmeye ihtiyacı vardır. @sec:qcoh-proj kısmında $\mathbb{P}^1$ üzerinde, birinin yalnızca $0$ kesiti olan, ama tensör çarpımı $\mathcal{O}$ olan iki demetle karşılaşırız (@ex:qcoh-minus-one). Saplar beklendiği gibidir:
$$ (\mathcal{F} \otimes_{\mathcal{O}_X} \mathcal{G})_x \cong \mathcal{F}_x \otimes_{\mathcal{O}_{X,x}} \mathcal{G}_x . $$ {#eq:qcoh-tensor-stalk}
Gerçekten, demetleştirme sapları değiştirmez. $s_x \otimes t_x \mapsto (s \otimes t)_x$ filizleri sağdan sola bir dönüşüm, ön demet ise soldan sağa bir dönüşüm verir. Bunlar birbirinin tersidir. Evrensel özellik modüllerinkidir: bir $\mathcal{F} \otimes \mathcal{G} \to \mathcal{H}$ morfizması, kısıtlamayla değişmeli olan bir $\mathcal{F}(U) \times \mathcal{G}(U) \to \mathcal{H}(U)$ bilineer dönüşümler ailesiyle aynı şeydir. Bir açık kümeye kısıtlama iki kuruluşla da değişmelidir.

## Yerel serbest demetler

::: definition def:qcoh-locally-free (Yerel serbest demet) {lean="none: the definition is left to a later pass, with the results that use it"}
Bir $\mathcal{O}_X$-modülü, bir $I$ kümesi için $\mathcal{O}_X^{(I)}$'ye izomorf ise *serbesttir*. $X$'in, her $\mathcal{F}|_U$ serbest olacak biçimde $U$ kümeleriyle bir açık örtüsü varsa bir **yerel serbest demet**tir (locally free sheaf). Bir açık örtünün $U$ kümeleri için her $\mathcal{F}|_U$, $\mathcal{O}_U^r$'ye izomorf ise *rankı $r$ olan yerel serbest* demettir.
:::

Projektif uzay üzerindeki $\mathcal{O}(d)$ demetleri, rankı $1$ olan yerel serbest demetlerdir (@sec:qcoh-proj). A7'nin yerel serbest modülleri için @prop:qcoh-free-modules önermesine bakın.

## Uzayı değiştirmek

$f : X \to Y$, $f^\flat : \mathcal{O}_Y \to f_\ast \mathcal{O}_X$ homomorfizmasıyla, halkalı uzayların bir morfizması olsun. $\mathcal{F}$ bir $\mathcal{O}_X$-modülü ise $f_\ast \mathcal{F}$ direkt görüntüsü bir $\mathcal{O}_Y$-modülüdür: bir $b \in \mathcal{O}_Y(V)$ fonksiyonu $\mathcal{F}(f^{-1}(V))$ üzerinde $f^\flat(b)$ ile etki eder.

Öteki yönde, bir $\mathcal{O}_Y$-modülünün $f^{-1}\mathcal{G}$ ters görüntüsü yalnızca $f^{-1}\mathcal{O}_Y$ halka demeti üzerinde bir modüldür. $f^\flat$'e ait olan $f^{-1}\mathcal{O}_Y \to \mathcal{O}_X$ homomorfizması skalerleri genişletmemizi sağlar.

::: definition def:qcoh-pullback (Geri çekme)
$Y$ üzerindeki bir $\mathcal{G}$ için **modül demetinin geri çekmesi** (pullback of a sheaf of modules), $f : X \to Y$ altında, $f^\ast \mathcal{G} = \mathcal{O}_X \otimes_{f^{-1}\mathcal{O}_Y} f^{-1}\mathcal{G}$ $\mathcal{O}_X$-modülüdür.
:::

::: lean def:qcoh-pullback
:::

@eq:lrs-pullback-stalk ve @eq:qcoh-tensor-stalk gereğince sapları şunlardır:
$$ (f^\ast \mathcal{G})_x = \mathcal{O}_{X, x} \otimes_{\mathcal{O}_{Y, f(x)}} \mathcal{G}_{f(x)} . $$ {#eq:qcoh-pullback-stalk}
Bir $U$ açık kümesinin kapsaması için geri çekme, $\mathcal{G}|_U$ kısıtlamasıdır. $\mathcal{G}$'nin $V$ üzerindeki bir $t$ kesiti, $f^\ast \mathcal{G}$'nin $f^{-1}(V)$ üzerindeki $f^\ast t = 1 \otimes t$ kesitini verir.

::: proposition prop:qcoh-adjunction (Geri çekme ve direkt görüntü)
$f : X \to Y$ halkalı uzayların bir morfizması, $\mathcal{F}$ bir $\mathcal{O}_X$-modülü ve $\mathcal{G}$ bir $\mathcal{O}_Y$-modülü olsun. $\mathcal{F}$ ve $\mathcal{G}$'de doğal olan bir birebir eşleme vardır:
$$ \operatorname{Hom}_{\mathcal{O}_X}(f^\ast \mathcal{G}, \mathcal{F}) \cong \operatorname{Hom}_{\mathcal{O}_Y}(\mathcal{G}, f_\ast \mathcal{F}) . $$ {#eq:qcoh-adjunction}
Bu eşleme $\varphi$'yi $t \mapsto \varphi(f^\ast t)$ morfizmasına gönderir.
:::

::: proof
Değişmeli grup demetleri için @thm:shv-image-adjunction, $\psi : \mathcal{G} \to f_\ast \mathcal{F}$ morfizmaları ile $\varphi_0 : f^{-1}\mathcal{G} \to \mathcal{F}$ morfizmaları arasında doğal bir birebir eşleme verir. Filizler üzerinde bu, $x \in X$ için $\varphi_0(t_{f(x)}) = \psi(t)_x$'tir. Şimdi $\psi$, bütün $b, t$ kesitleri için $\psi(bt) = f^\flat(b)\psi(t)$ olduğunda $\mathcal{O}_Y$-doğrusaldır. $\mathcal{F}$'nin iki kesiti, filizleri eşit olduğunda eşittir. Demek ki bu, bütün $x$'ler için $\varphi_0(b_{f(x)} t_{f(x)}) = f^\flat(b)_x\, \varphi_0(t_{f(x)})$ olduğunu, yani $\varphi_0$'ın $f^{-1}\mathcal{O}_Y$ üzerinde doğrusal olduğunu söyler. Tensör çarpımının evrensel özelliği gereğince böyle bir $\varphi_0$, $\varphi(a \otimes t) = a\varphi_0(t)$ ile, $\mathcal{O}_X$-doğrusal bir $\varphi : f^\ast\mathcal{G} \to \mathcal{F}$ dönüşümüyle aynı şeydir.
:::

::: lean prop:qcoh-adjunction
:::

::: proposition prop:qcoh-pullback-rules (Geri çekme için kurallar)
$f : X \to Y$ halkalı uzayların bir morfizması olsun.

1. $f^\ast \mathcal{O}_Y = \mathcal{O}_X$'tir. $f^\ast$ funktörü koçekirdekleri ve direkt toplamları korur.
2. $f^\ast(\mathcal{G} \otimes \mathcal{G}') \cong f^\ast\mathcal{G} \otimes f^\ast\mathcal{G}'$ ve $g : Y \to Z$ için $(g \circ f)^\ast \cong f^\ast g^\ast$'dır.
3. $\mathcal{G}$, rankı $r$ olan yerel serbest demet ise $f^\ast\mathcal{G}$ de öyledir.
:::

::: proof
1. Birinci iddia $\mathcal{O}_X \otimes_{f^{-1}\mathcal{O}_Y} f^{-1}\mathcal{O}_Y = \mathcal{O}_X$'tir. @eq:qcoh-adjunction gereğince $f^\ast \mathcal{G}$'den bir morfizma, $\mathcal{G}$'den bir morfizmadır ve koçekirdeklerin ve direkt toplamların evrensel özellikleri onlardan giden morfizmalar hakkındadır.
2. $(t, t') \mapsto f^\ast t \otimes f^\ast t'$ bilineer dönüşümleri bir $\mathcal{G} \otimes \mathcal{G}' \to f_\ast(f^\ast\mathcal{G} \otimes f^\ast\mathcal{G}')$ morfizması, dolayısıyla $f^\ast(\mathcal{G} \otimes \mathcal{G}')$'den bir morfizma verir. Saplar üzerinde bu, $B \otimes_A (M \otimes_A M') \cong (B \otimes_A M) \otimes_B (B \otimes_A M')$ izomorfizmasıdır. İkinci iddia için $(g \circ f)_\ast = g_\ast f_\ast$'dır ve bir eşlenik funktör izomorfizma farkıyla biriciktir (@thm:adj-unique).
3. $\mathcal{G}|_V \cong \mathcal{O}_V^r$ ise geri çekme, 1. madde gereğince $f^{-1}(V)$ üzerinde $\mathcal{O}^r$'dir.
:::

::: lean prop:qcoh-pullback-rules
:::

Geri çekme çekirdekleri korumaz, çünkü modüllerin tensör çarpımı da korumaz. Direkt görüntü çekirdekleri korur, ama koçekirdekleri korumaz (@prop:lrs-exact, @ex:lrs-not-exact).

::: check chk:qcoh-modules
1. $s$, bir $\mathcal{F}$ $\mathcal{O}_X$-modülünün bir kesiti olsun. $X$ bir tamlık şeması, $\mathcal{F} = \mathcal{O}_X$ ve $s \ne 0$ olduğunda $\mathcal{O}_X \to \mathcal{F}$, $a \mapsto as$ morfizmasının birebir olduğunu gösterin.
2. $X$, halkası $A$ olan tek bir nokta olsun. Bir $\mathcal{O}_X$-modülü nedir? $\otimes$ ve $\mathcal{H}om$ nedir?
3. $\mathcal{F}$, rankı $r$ olan ve $\mathcal{G}$, rankı $s$ olan yerel serbest demetler olsun. $\mathcal{F} \otimes \mathcal{G}$ ve $\mathcal{H}om(\mathcal{F}, \mathcal{G})$'nin yerel serbest olduğunu gösterin ve ranklarını bulun.
4. $i : \{\mathfrak{p}\} \to \operatorname{Spec}\mathbb{Z}$, $\operatorname{Spec}\mathbb{F}_5$'ten bir morfizma olarak, $(5)$ noktasının kapsaması olsun. $\mathbb{Z}$-doğrusal $5 : \mathcal{O} \to \mathcal{O}$ dönüşümünün $i^\ast$'ını hesaplayın. $i^\ast$ tam mıdır?
:::
