---
title: Hangi nesnelerin duali vardır
source: content/F14-monoidal-categories/06-rigid-categories/03-rgpv-dualizable.md
source_hash: "9e2f33c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İpleri bükebilmek bir nesne üzerinde bir koşuldur, bütün nesneler için bir kurma yöntemi değildir. Dört kategorideki duallenebilir nesneleri buluyor, sonra dualleri bir doğal dönüşümün tersini almak için kullanıyoruz.

## Modüller

::: theorem thm:rgpv-dualizable-modules (Duallenebilir modüller)
$R$ değişmeli bir halka olsun. Bir $M$ modülünün $(\mathsf{Mod}_R, \otimes_R, R)$ içinde ancak ve ancak sonlu üreteçli ve projektif ise bir sol duali vardır. O zaman $\operatorname{ev}(f \otimes m) = f(m)$ ile $M^* = \operatorname{Hom}_R(M, R)$'dir.
:::

::: proof
*Bir dual projektif bir modül verir.* $D$, $\operatorname{ev}$ ve $\operatorname{coev}$ ile $M$'nin bir sol duali olsun. $\operatorname{coev}(1)$ elemanı, $x_i \in M$ ve $d_i \in D$ olmak üzere sonlu bir $\sum_{i=1}^n x_i \otimes d_i$ toplamıdır. $\varphi_i \colon M \to R$, $m \mapsto \operatorname{ev}(d_i \otimes m)$ doğrusal dönüşümü olsun. $m \in M$'ye uygulanan birinci zikzak denklemi şudur:
$$ m = \sum_{i=1}^n \varphi_i(m) \, x_i . $$ {#eq:rgpv-dual-basis}
Demek ki $m \mapsto (\varphi_i(m))_i$ ile $(c_i)_i \mapsto \sum_i c_i x_i$'nin $M \to R^n \to M$ bileşkesi birim dönüşümdür. İkinci dönüşüm örtendir, dolayısıyla $M$ sonlu üreteçlidir ve $M$, $R^n$'nin bir doğrudan toplananıdır. @thm:proj-equivalent gereğince projektiftir.

*Projektif bir modülün duali vardır.* $M$ sonlu üreteçli ve projektif olsun. @thm:proj-equivalent gereğince bileşkesi $1_M$ olan $M \to R^n \to M$ doğrusal dönüşümleri vardır. $\varphi_i \colon M \to R$ birinci dönüşümün koordinatları, $x_i \in M$ ise taban vektörlerinin ikincisi altındaki görüntüleri olsun. O zaman @eq:rgpv-dual-basis geçerlidir. $M^* = \operatorname{Hom}_R(M, R)$ olsun. $(f, m) \mapsto f(m)$ dönüşümü çift doğrusaldır, dolayısıyla $\operatorname{ev} \colon M^* \otimes M \to R$'yi verir. $\operatorname{coev}(1) = \sum_i x_i \otimes \varphi_i$ olsun. Birinci zikzak @eq:rgpv-dual-basis eşitliğidir. İkincisi $f \in M^*$'ı $\sum_i f(x_i) \varphi_i$'ye gönderir ve bütün $m \in M$ için
$$ \sum_i f(x_i) \varphi_i(m) = f \Bigl( \sum_i \varphi_i(m) x_i \Bigr) = f(m) $$
olur. Demek ki bu, $M^*$'ın birim dönüşümüdür.
:::

$x_i$'lerin bir taban olması gerekmese de, @eq:rgpv-dual-basis eşitliğini sağlayan $(x_i, \varphi_i)$ ikililerine $M$'nin bir *dual tabanı* denir. @prop:rgpv-dual-unique gereğince $\sum_i x_i \otimes \varphi_i$ seçime bağlı değildir.

::: example ex:rgpv-ideal (Tabansız bir dual)
$R = \mathbb{Z}[\sqrt{-5}]$ ve $M = (2, 1 + \sqrt{-5})$ olsun. Bu ideal projektiftir ve serbest değildir (@thm:proj-ideal-not-free). $x_1 = 2$, $x_2 = 1 + \sqrt{-5}$ ve
$$ \varphi_1(m) = -m , \qquad \varphi_2(m) = \tfrac{1}{2} (1 - \sqrt{-5}) \, m . $$
alın. $\varphi_2(x_1) = 1 - \sqrt{-5}$ ve $\varphi_2(x_2) = \tfrac{6}{2} = 3$ olduğundan $\varphi_2$ dönüşümünün değerleri $R$ içindedir. $m \in M$ için $\varphi_1(m) x_1 + \varphi_2(m) x_2 = -2m + 3m = m$ elde ederiz. Demek ki $M$'nin bir duali vardır ve $\sum_i \varphi_i(x_i) = -2 + 3 = 1$ olur. Bu, bir doğrunun sahip olması gereken sayıdır.
:::

Bir $K$ cismi için $\mathsf{Vect}_K$'nin duallenebilir nesneleri sonlu boyutlu uzaylardır; bu, açılışın sonunu doğrular.

## Kümeler ve bağıntılar

::: proposition prop:rgpv-sets-relations (Kümelerin dualleri)
1. $(\mathsf{Set}, \times)$ içinde bir kümenin ancak ve ancak tam olarak bir elemanı varsa bir sol duali vardır.
2. $\mathsf{Rel}$ içinde her $X$ kümesi, şu bağıntılarla kendisinin sol dualidir:
$$ \operatorname{ev} = \{ ((x, x), \ast) : x \in X \} , \qquad \operatorname{coev} = \{ (\ast, (x, x)) : x \in X \} . $$
Bir $S \subseteq X \times Y$ bağıntısının eşi, $S^* = \{ (y, x) : (x, y) \in S \}$ ters bağıntısıdır.
:::

::: proof
*Madde 1.* $X$'in bir sol duali olsun. $I = \{\ast\}$'a yalnızca bir dönüşüm vardır ve bir $x_0 \in X$ için $\operatorname{coev}(\ast) = (x_0, d_0)$'dır. Birinci zikzak her $x \in X$'i $x_0$'a gönderir, dolayısıyla $X = \{x_0\}$ olur. Tersine, tek elemanlı bir küme $I$'ya izomorftur ve $I$ kendisinin dualidir.

*Madde 2.* Birinci zikzakta $x$, her $x' \in X$ için $(x', x', x)$ ile bağıntılıdır. $\operatorname{ev}$ bağıntısı son iki bileşeni ancak ve ancak $x' = x$ ise kabul eder ve o zaman sonuç $x$'tir. Demek ki bileşke özdeşlik bağıntısıdır. İkinci zikzak, sırası ters çevrilmiş olarak aynısıdır. @eq:rgpv-mate gereğince, aşağıdakileri sağlayan $x' \in X$ ve $y' \in Y$ varsa $y$, $S^*$ altında $x$ ile bağıntılıdır:
$$ y \mapsto (y, x', x') \mapsto (y, y', x') \mapsto x' , \qquad (x', y') \in S , \quad y = y' , \quad x' = x . $$
Bu, ancak ve ancak $(x, y) \in S$ ise geçerlidir.
:::

::: example ex:rgpv-converse (İki bükmeyle ters bağıntı)
$X = \{2, 3\}$, $Y = \{4, 6\}$ olsun ve $S$ “böler” bağıntısı, $S = \{(2, 4), (2, 6), (3, 6)\}$, olsun. $6 \in Y$ ile başlayın ve $x \in X$'i tahmin edin. $S$ kutusu $x$'i $Y$ içindeki her katına gönderir ve $\operatorname{ev}$, bu katın $6$ olduğu durumu alıkoyar. Demek ki $6$, $2$ ile ve $3$ ile, $4$ ise yalnızca $2$ ile bağıntılıdır. “Böler”in eşi “katıdır” bağıntısıdır.
:::

## Funktörler

::: example ex:rgpv-endofunctors (Bir dual funktör bir eşleniktir)
$F \otimes G = F \circ G$ ile $\mathcal{D} \to \mathcal{D}$ funktörleri kategorisinde $F$'nin bir sol duali, $\operatorname{ev} \colon F^* F \Rightarrow 1$ ve $\operatorname{coev} \colon 1 \Rightarrow F F^*$ ile bir $F^*$ funktörüdür. Zikzak denklemleri, $F^*$ ve $F$ funktörleri için @thm:adj-unit-counit teoreminin üçgen özdeşlikleridir. Demek ki $F$'nin bir sol duali $F$'nin bir sol eşleniği, $F$'nin bir sağ duali ise bir sağ eşleniktir.

$\mathsf{Set}$ üzerindeki $F = A \times -$ funktörünü alın. Bunun $\operatorname{Map}(A, -)$ sağ eşleniği vardır. $A$'nın eleman sayısı bir değilse $F(\{\ast\}) \cong A$ kümesi $\mathsf{Set}$ içinde son nesne değildir, dolayısıyla $F$ limitleri korumaz ve sol eşleniği yoktur (@thm:adj-preserves-limits). Bu kategoride bir nesnenin, sol duali olmadan bir sağ duali olabilir.
:::

## Dönüşümler tersinirdir

$F$ ve $G$ monoidal funktörler olsun. Bir $\theta \colon F \Rightarrow G$ doğal dönüşümünün genel olarak tersi yoktur. Dualler bir ters verir, çünkü @fig:rgpv-transformation içindeki gibi, bir $F(X^*) \to G(X^*)$ morfizmasının, $G(X)$'ten geriye, $F(X)$'e giden bir eşi vardır.

::: theorem thm:rgpv-transformation-iso (Dualler bir dönüşümü tersinir yapar)
$F, G \colon \mathcal{C} \to \mathcal{D}$ güçlü monoidal funktörler ve $\theta \colon F \Rightarrow G$ bir monoidal doğal dönüşüm olsun. $X$'in $\mathcal{C}$ içinde bir sol duali varsa $\theta_X$ bir izomorfizmadır ve tersi şudur:
$$ \theta_X^{-1} = (1_{F(X)} \otimes \operatorname{ev}^G_X) \circ (1_{F(X)} \otimes \theta_{X^*} \otimes 1_{G(X)}) \circ (\operatorname{coev}^F_X \otimes 1_{G(X)}) , $$ {#eq:rgpv-inverse}
burada $\operatorname{ev}^G$ ve $\operatorname{coev}^F$, @eq:rgpv-functor-dual içindeki morfizmalardır. Demek ki $\mathcal{C}$'nin her nesnesinin bir sol duali varsa $\theta$ bir izomorfizmadır; her nesnenin bir sağ duali varsa da öyledir.
:::

::: figure fig:rgpv-transformation {fig=f14-rgpv-transformation width=0.95}
$\theta_X$'in tersi. Solda: @eq:rgpv-inverse resmi; ortasında $\theta_{X^*}$ kutusu olan, $G(X)$'ten $F(X)$'e giden bir ip. Sağda: $\theta_X$'ten sonra bu morfizma. $\theta_{X^*}$ ve $\theta_X$ kutuları $G$'nin dönüşünün üstünde durur ve @eq:rgpv-theta-duals gereğince ortadan kalkıp $F$'nin dönüşünü bırakır.
:::

::: proof
Önce $\theta$'nın dönüşlerle uyumlu olduğunu gösteririz:
$$ \operatorname{ev}^G_X \circ (\theta_{X^*} \otimes \theta_X) = \operatorname{ev}^F_X , \qquad (\theta_X \otimes \theta_{X^*}) \circ \operatorname{coev}^F_X = \operatorname{coev}^G_X . $$ {#eq:rgpv-theta-duals}
$\varphi$ ve $\gamma$, $F$ ve $G$'nin yapı dönüşümleri olsun. @eq:mnct-transformation gereğince $\gamma_{X^*, X} \circ (\theta_{X^*} \otimes \theta_X) = \theta_{X^* \otimes X} \circ \varphi_{X^*, X}$ olur. Doğallık gereğince $G(\operatorname{ev}_X) \circ \theta_{X^* \otimes X} = \theta_I \circ F(\operatorname{ev}_X)$ olur. @eq:mnct-transformation içindeki ikinci eşitlik gereğince $\gamma_0^{-1} \circ \theta_I = \varphi_0^{-1}$ olur. Bu üçü birlikte birinci iddiayı verir. İkincisi, $\operatorname{coev}_X$'in doğallık karesinden aynı şekilde çıkar.

$\kappa$, @eq:rgpv-inverse eşitliğinin sağ tarafı olsun. $\kappa \circ \theta_X$ içinde $\theta_X$ kutusu $\operatorname{coev}^F_X$'i geçerek aşağı iner ve $\theta_{X^*}$'ın yanında durur. Birinci iddia gereğince
$$ \kappa \circ \theta_X = (1 \otimes \operatorname{ev}^G_X (\theta_{X^*} \otimes \theta_X)) \circ (\operatorname{coev}^F_X \otimes 1) = (1 \otimes \operatorname{ev}^F_X) \circ (\operatorname{coev}^F_X \otimes 1) = 1_{F(X)} . $$
$\theta_X \circ \kappa$ içinde $\theta_X$ kutusu sol ipte yukarı çıkar ve $\theta_{X^*}$'ın yanında durur. İkinci iddia gereğince $\theta_X \circ \kappa = (1 \otimes \operatorname{ev}^G_X) \circ (\operatorname{coev}^G_X \otimes 1) = 1_{G(X)}$ olur. Sağ dualler için ayna görüntüsünü kullanırız.
:::

Demek ki bir rijit kategori üzerindeki bir güçlü monoidal funktörün her monoidal endomorfizması bir otomorfizmadır ve bunlar bir grup oluşturur. Bölüm 10 sonlu bir grubu bu yolla geri bulur.

::: example ex:rgpv-no-inverse (Dualler olmadan)
@def:mnct-graded içindeki $G$ grubunun yerine $(\mathbb{N}, +)$ monoidini koyun. $F$, $\mathsf{Vect}_K$'ye giden ve derecelenmeyi unutan funktör, $\theta_V \colon V \to V$ de $V_0$ üzerine izdüşüm olsun. Bir $v \otimes w$ tensörünün derecesi ancak ve ancak $v$ ve $w$'nin derecesi 0 ise 0'dır, dolayısıyla $\theta_{V \otimes W} = \theta_V \otimes \theta_W$ olur. Demek ki $\theta$ bir $F \Rightarrow F$ monoidal doğal dönüşümüdür ve 1 derecesindeki bir $V$ doğrusu için $\theta_V = 0$'dır. Bu doğrunun duali yoktur: her $W$ için $V \otimes W$ uzayının derecesi 0 olan kısmı yoktur, dolayısıyla her $K \to V \otimes W$ morfizması $0$'dır ve @eq:rgpv-zigzag içindeki birinci denklem sağlanmaz.
:::

::: check chk:rgpv-dualizable
1. Hangi sonlu üreteçli değişmeli grupların $(\mathsf{Mod}_{\mathbb{Z}}, \otimes)$ içinde bir duali vardır?
2. $\mathsf{Rel}$ içinde $S \colon X \to Y$ kümeler arasında bir dönüşüm olsun. $S^*$ eşi ne zaman bir dönüşümdür?
3. @thm:rgpv-transformation-iso ispatı, $F$'nin yalnızca gevşek değil güçlü olmasını nerede kullanır?
:::
