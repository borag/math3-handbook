---
title: "Alıştırmalar"
source: content/G13-schemes/01-locally-ringed-spaces/exercises.md
source_hash: "68362dce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Halkalar $1$'li ve değişmelidir, $k$ bir cisimdir.

::: exercise exr:lrs-skyscraper {level=1}
$X = \{s, \eta\}$, @ex:lrs-two-point uzayı ve $A \ne 0$ bir değişmeli grup olsun. $s_\ast A$ ve $\eta_\ast A$ gökdelen demetlerinin bütün kesitlerini, kısıtlama dönüşümlerini ve saplarını bulun. İkisinden hangisi bir sabit demettir?
:::

::: exercise exr:lrs-double-point {level=1}
$n \ge 1$ olsun. $k[x]/(x^n)$'in tam olarak bir asal ideali ve tam olarak $n + 1$ ideali olduğunu gösterin. Halkanın hangi elemanları tersinirdir?
:::

::: exercise exr:lrs-support {level=1}
$X = \{s_1, s_2, \eta\}$, en küçük açık kümeleri $U_{s_i} = \{s_i, \eta\}$ ve $\{\eta\}$ olan uzay olsun. @prop:shv-finite gereğince $X$ üzerinde $k$ üzerindeki vektör uzaylarının bir demeti, bu üç küme üzerindeki değerleriyle ve iki doğrusal dönüşümle verilir.

1. Değerler $k$, $k$ ve $0$ olsun. $\Gamma(X, \mathcal{F})$'yi ve $(1, 0)$ kesitinin desteğini bulun.
2. $\mathcal{F}$, $\underline{k}$ sabit demeti olsun. $X$'in hangi alt kümeleri global kesitlerin desteğidir?
:::

::: exercise exr:lrs-one-point {level=1}
Yalnız bir noktası olan bütün halkalı uzayları ve aralarındaki bütün morfizmaları betimleyin. Hangi uzaylar yerel halkalıdır ve hangi morfizmalar yerel halkalı uzayların morfizmalarıdır? Yalnız bir noktası olan iki yerel halkalı uzay arasında, yerel halkalı uzayların bir morfizması olmayan bir halkalı uzay morfizması verin.
:::

::: exercise exr:lrs-basis-morphisms {level=2}
$\mathcal{B}$, $X$'in topolojisinin, kesişimler altında kapalı olması gerekmeyen bir tabanı olsun. $\mathcal{F}$ ve $\mathcal{G}$, $X$ üzerinde değişmeli grup demetleri ve $U \in \mathcal{B}$ için $\varphi_U : \mathcal{F}(U) \to \mathcal{G}(U)$, $\mathcal{B}$'nin üyeleri arasındaki kısıtlama dönüşümleriyle değişmeli olan homomorfizmalar olsun.

1. $\mathcal{B}$'nin üyeleri üzerinde bu dönüşümlere sahip yalnız bir $\varphi : \mathcal{F} \to \mathcal{G}$ morfizması olduğunu gösterin.
2. $U \in \mathcal{B}$ olan bütün $\varphi_U$'lar birebir örten ise $\varphi$'nin bir izomorfizma olduğunu gösterin.
3. @exr:lrs-support alıştırmasının $X$ uzayı üzerinde $\mathcal{G} = \underline{\mathbb{Z}}$ olsun. $\mathcal{F}$'nin $U_{s_1}$ ve $U_{s_2}$ üzerindeki değerleri $\mathbb{Z}$, $\{\eta\}$ üzerindeki değeri $\mathbb{Z}^2$, kısıtlama dönüşümleri ise $m \mapsto (m, 0)$ ve $m \mapsto (0, m)$ olsun. $\{U_{s_1}, U_{s_2}, \{\eta\}\}$ tabanının her üyesi üzerinde örten olan, ama $X$ üzerinde örten olmayan bir $\varphi : \mathcal{F} \to \mathcal{G}$ morfizması bulun.
:::

::: exercise exr:lrs-basis-stalks {level=2}
$\mathcal{B}$, sonlu kesişimler altında kapalı bir taban olsun. $P$, $X$ üzerinde, $\mathcal{B}$ üzerindeki değerleri $\mathcal{B}$ üzerinde bir demet oluşturan bir değişmeli grup ön demeti ve $\mathcal{F}'$ bu değerleri genişleten demet (@thm:lrs-basis) olsun.

1. Her $U \in \mathcal{B}$ üzerinde ve her sap üzerinde birebir örten olan bir $\theta : P \to \mathcal{F}'$ ön demet morfizması kurun.
2. $\theta$ ile birlikte $\mathcal{F}'$'nün $P$'nin demetleştirmesi olduğunu gösterin (@def:shv-sheafification).
3. Bunu, kısıtlama dönüşümü olarak birim dönüşümle, $P(\varnothing) = 0$ ve bütün öteki $U$'lar için $P(U) = A$ olan, $\mathbb{R}$ üzerindeki ön demete uygulayın.
:::

::: exercise exr:lrs-direct-products {level=2}
$X$ üzerindeki $\mathcal{F}_i$ değişmeli grup demetleri için $\prod_i \mathcal{F}_i$, kesitleri $\prod_i \mathcal{F}_i(U)$ olan ön demet olsun.

1. Bunun bir demet olduğunu ve sürekli her $f : X \to Y$ dönüşümü için $f_\ast \prod_i \mathcal{F}_i = \prod_i f_\ast \mathcal{F}_i$ olduğunu gösterin.
2. Sonlu sayıda demet için çarpımın sapının sapların çarpımı olduğunu gösterin.
3. $X = \mathbb{R}$ olsun ve $i = 1, 2, 3, \dots$ için bütün $\mathcal{F}_i$'ler sürekli fonksiyonlar demeti olsun. Bileşenlerinin her birinin $0$'daki filizi $0$ olduğu hâlde, $0$'daki filizi sıfırdan farklı olan bir çarpım kesiti bulun.
:::

::: exercise exr:lrs-smooth {level=2}
$C^\infty$, $\mathbb{R}$ üzerindeki, her mertebeden türevi olan gerçek fonksiyonların demeti olsun.

1. $(\mathbb{R}, C^\infty)$'un bir yerel halkalı uzay olduğunu gösterin ve kalan sınıfı cisimlerini bulun.
2. $C^\infty(V) \to \mathcal{C}(V)$ içermeleriyle birlikte $\mathbb{R}$'nin birim dönüşümünün, yerel halkalı uzayların bir $(\mathbb{R}, \mathcal{C}) \to (\mathbb{R}, C^\infty)$ morfizması olduğunu gösterin.
3. $(\mathbb{R}, \mathcal{C})$ ile $(\mathbb{R}, C^\infty)$'un hiçbir dönüşümle izomorf olmadığını gösterin. Hangi filizler küptür?
:::

::: exercise exr:lrs-local-compose {level=2}
$\varphi : A \to B$ ve $\psi : B \to C$ yerel halkaların homomorfizmaları olsun.

1. $\varphi$ ve $\psi$ yerel ise $\psi \circ \varphi$'nin yerel olduğunu gösterin.
2. $\psi \circ \varphi$ yerel ise $\varphi$'nin yerel olduğunu gösterin. $\psi \circ \varphi$'nin yerel olduğu ve $\psi$'nin yerel olmadığı bir örnek verin.
3. $\varphi$ örten ise yerel olduğunu gösterin.
:::

::: exercise exr:lrs-functions {level=3}
@prop:lrs-functions önermesini ispatlayın. $k$-doğrusal bir $(f, f^\flat)$ morfizması için $h \in \mathcal{O}_Y(V)$ ve $x \in f^{-1}(V)$ olsun ve $f^\flat(h)(x) = h(f(x))$ olduğunu gösterin. $f^\flat$'ın $k$ üzerinde doğrusal olduğunu nerede, @def:vspc-space tanımının üçüncü koşulunu nerede kullanıyorsunuz?
:::

::: exercise exr:lrs-monodromy {level=3}
$S^1$, $[0, 1]$'den $0$ ve $1$'i tek bir $o$ noktasına yapıştırdığımızda elde ettiğimiz çember, $p : [0, 1] \to S^1$ de bunun dönüşümü olsun. $\mathcal{F}$, $S^1$ üzerinde $k$ üzerindeki vektör uzaylarının, sapları sonlu boyutlu olan yerel sabit bir demeti olsun.

1. $[0, 1]$ üzerindeki vektör uzaylarının yerel sabit her $\mathcal{G}$ demetinin bir sabit demete izomorf olduğunu, dolayısıyla $\Gamma([0, 1], \mathcal{G}) \to \mathcal{G}_t$'nin her $t$ için birebir örten olduğunu gösterin.
2. $V = \mathcal{F}_o$ ve $\mathcal{G} = p^{-1}\mathcal{F}$ olsun. O zaman $\mathcal{G}_0 = \mathcal{G}_1 = V$'dir. $T : V \to V$, $\mathcal{G}$'nin bir global kesitinin $0$'daki filizini $1$'deki filizine göndersin. $\mathcal{F}$'nin, $W$ üzerindeki kesitleri, $o \in W$ ise $v(0) = T v(1)$ olan yerel sabit $v : p^{-1}(W) \to V$ dönüşümleri olan $\mathcal{F}_T$ demetine izomorf olduğunu gösterin.
3. Tersinir $T$ ve $T'$ matrisleri için $\mathcal{F}_T$ ile $\mathcal{F}_{T'}$'nün, ancak ve ancak tersinir bir $A$ matrisi için $T' = A T A^{-1}$ ise izomorf olduğunu gösterin.
4. $\Gamma(S^1, \mathcal{F}_T)$'yi bulun ve @ex:lrs-twisted ile karşılaştırın.
:::

::: exercise exr:lrs-germs-square {level=3}
$\mathfrak{m}$, sürekli fonksiyonların $0$'daki filizlerinin $\mathcal{C}_{\mathbb{R}, 0}$ halkasının maksimal ideali olsun.

1. $\mathfrak{m} = \mathfrak{m}^2$ olduğunu gösterin.
2. $\mathfrak{m}$'nin sonlu üreteçli olmadığını gösterin.
3. $\mathfrak{n}$, her mertebeden türevi olan fonksiyonların $0$'daki filizlerinin halkasının maksimal ideali olsun. $\mathfrak{n} = (x)$ ve $\mathfrak{n}^2 \ne \mathfrak{n}$ olduğunu gösterin. $\mathfrak{n}/\mathfrak{n}^2$'nin $\mathbb{R}$ üzerindeki boyutu nedir?
:::

::: exercise exr:lrs-flasque {level=3}
$X$ üzerindeki bir $\mathcal{F}$ değişmeli grup demetine, bütün $V \subseteq U \subseteq X$ açık kümeleri için $\mathcal{F}(U) \to \mathcal{F}(V)$ örten ise *gevşek* diyelim.

1. $\mathcal{F}$ gevşek ise $f_\ast\mathcal{F}$'nin gevşek olduğunu gösterin.
2. $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$ tam ve $\mathcal{F}'$ gevşek olsun. $0 \to \mathcal{F}'(X) \to \mathcal{F}(X) \to \mathcal{F}''(X) \to 0$'ın tam olduğunu gösterin. $s \in \mathcal{F}(U)$'nun, $\mathcal{F}''(X)$'in verilen bir kesitinin $U$ üzerindeki bir kaldırması olduğu $(U, s)$ ikilileri için Zorn lemmasını kullanın.
3. $\mathcal{F}'$ ve $\mathcal{F}$ gevşek ise $\mathcal{F}''$'nün gevşek olduğunu gösterin.
4. İkinci madde, @ex:lrs-not-exact örneğinin $\underline{2 \pi i \mathbb{Z}}$ demeti hakkında ne söyler? Genişlemeyen bir kesit verin.
:::

::: exercise exr:lrs-inverse-presheaf {level=3}
Sürekli bir $f : X \to Y$ dönüşümü ve $Y$ üzerindeki bir $\mathcal{G}$ değişmeli grup demeti için $P(U) = \operatorname{colim}_{V \supseteq f(U)} \mathcal{G}(V)$ olsun. $P$ ön demetinin demetleştirmesi $f^{-1}\mathcal{G}$'dir.

1. $X$ iki açık noktadan, $Y$ tek bir noktadan oluşsun ve $\mathcal{G} = \underline{\mathbb{Z}}$ olsun. $P$'nin bir demet olmadığını gösterin.
2. $Y = \{a, b, \eta\}$, en küçük açık kümeleri $\{a, \eta\}$, $\{b, \eta\}$ ve $\{\eta\}$ olan uzay, $X = \{a, b\}$, içerme dönüşümüyle birlikte, ve $\mathcal{G} = \underline{\mathbb{Z}}$ olsun. $f$ birebir ve kapalı bir kümenin üzerine bir homeomorfizma olduğu hâlde $P$'nin bir demet olmadığını gösterin.
3. $f$ birebir ise ve açık kümeleri açık kümelere gönderiyorsa $P$'nin bir demet olduğunu gösterin.
4. $P(U) \to f^{-1}\mathcal{G}(U)$'nun her zaman birebir olduğunu gösterin.
:::

::: exercise exr:lrs-tensor {level=3}
$\mathcal{A} \to \mathcal{B}$ ve $\mathcal{A} \to \mathcal{C}$, $Y$ üzerindeki halka demetlerinin morfizmaları olsun. $\mathcal{B} \otimes_{\mathcal{A}} \mathcal{C}$, $V \mapsto \mathcal{B}(V) \otimes_{\mathcal{A}(V)} \mathcal{C}(V)$ halka ön demetinin demetleştirmesi olsun.

1. Her $y \in Y$ için $(\mathcal{B} \otimes_{\mathcal{A}} \mathcal{C})_y \cong \mathcal{B}_y \otimes_{\mathcal{A}_y} \mathcal{C}_y$ olduğunu gösterin. İki halkadan bir $D$ halkasına giden homomorfizmaları karşılaştırın.
2. $f : X \to Y$ sürekli olsun. $f^{-1}\mathcal{B} \otimes_{f^{-1}\mathcal{A}} f^{-1}\mathcal{C}$'den $f^{-1}(\mathcal{B} \otimes_{\mathcal{A}} \mathcal{C})$'ye halka demetlerinin bir izomorfizmasını kurun.
:::

::: exercise exr:lrs-gelfand {level=4 source=gelfandkolmogorov1939}
$C(X) = \Gamma(X, \mathcal{C}_X)$ olsun ve $x \in X$ için $\mathfrak{n}_x$, $h(x) = 0$ olan $h \in C(X)$'lerin ideali olsun. $X$ ve $Y$ kompakt Hausdorff uzaylar olsun.

1. $x \mapsto \mathfrak{n}_x$'in, $X$'ten $C(X)$'in maksimal ideallerinin kümesine bir birebir eşleme olduğunu gösterin.
2. $h \in C(X)$ için $X_h$ kümelerinin $X$'in topolojisinin bir tabanı olduğunu gösterin.
3. Her $C(Y) \to C(X)$ halka homomorfizmasının, yalnız bir sürekli $f : X \to Y$ dönüşümü için $h \mapsto h \circ f$ olduğunu gösterin. $C(X)$ ve $C(Y)$ halkaları izomorf ise $X$ ile $Y$'nin homeomorf olduğu sonucunu çıkarın.
4. $C(\mathbb{R})$'nin, $\mathfrak{n}_x$'lerden biri olmayan bir maksimal ideali olduğunu gösterin.
:::

::: exercise exr:lrs-five-points {level=2 compute=true}
$X = \{a_1, a_2, a_3, d, e\}$, en küçük açık kümeleri $U_{a_i} = \{a_i, d, e\}$, $\{d\}$ ve $\{e\}$ olan uzay olsun. $\mathcal{F}$, $\mathbb{F}_5$ üzerindeki vektör uzaylarının, bu beş kümenin her biri üzerindeki değeri $\mathbb{F}_5$ olan demeti olsun. $a_i$'den $d$'ye kısıtlama dönüşümleri $1$, $a_1$, $a_2$ ve $a_3$'ten $e$'ye olanlar ise $1$, $2$ ve $2$'dir. @alg:lrs-sections ile her $W$ açık kümesi için $\mathcal{F}(W)$'nin boyutunu bulun. Sonucu, $1$, $2$ ve $2$'nin yerine herhangi üç $q_1, q_2, q_3 \in \mathbb{F}_5^\times$ çarpanı için elle açıklayın. $\mathcal{F}$ hangi çarpanlar için bir sabit demete izomorftur?
:::

::: exercise exr:lrs-lean-field {level=2 lean=true}
Bir cisimden bir yerel halkaya giden her halka homomorfizmasının yerel olduğunu gösterin. Bu, bir yerel halkalı uzaydan, $K$ bir cisim olmak üzere $(\{\ast\}, K)$ noktasına giden halkalı uzay morfizmaları hakkında ne söyler? Sonra birinci önermeyi Lean'de ispatlayın.

```lean
import Mathlib.RingTheory.LocalRing.RingHom.Basic

example {K R : Type*} [Field K] [CommRing R] [IsLocalRing R] (f : K →+* R) : IsLocalHom f := by
  sorry
```
:::

::: lean exr:lrs-lean-field
:::

## Konuşalım

- Çift katlı nokta üzerindeki $\varepsilon$ fonksiyonunun bir eğrinin nesini hatırladığını bir arkadaşınıza açıklayın.
- Grubunuzla tartışın: hangi demetler bir örtünün her parçası üzerinde sabittir, ama sabit değildir? Bir Möbius şeridinin kesitlerine bakın.
- Ana fikri kendi sözlerinizle öğretin: yerel halkalı bir uzay üzerindeki bir fonksiyonun değeri nedir ve bir morfizma neden $0$ değerine uymalıdır?
- Proje: $0$, $1$ ve $2$ boyutlarının her biri için iki nokta olmak üzere, bir küreyi taklit eden altı noktalı sonlu bir uzay çizin. Her noktaya bir boyutlu bir uzay, her oka bir işaret koyun. Hangi işaret seçimleri bir demet verir ve bu demetlerden hangileri sabittir? @sec:lrs-computing kısmının programını kullanın.
