---
title: "Alıştırmalar"
source: content/G13-schemes/08-quasi-coherent-sheaves/exercises.md
source_hash: "009ce39b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:qcoh-z60 {level=1}
$\mathbb{Z}/60$'ın demetinin $\operatorname{Spec}\mathbb{Z}$'nin bütün noktalarındaki rankını bulun. Sonra, demetinin $(2)$'deki rankı $2$ olan $60$ elemanlı bütün değişmeli grupları bulun. Sonlu bir değişmeli grup, eleman sayısıyla ve demetinin ranklarıyla belirlenir mi?
:::

::: exercise exr:qcoh-cubics {level=1}
$\mathbb{P}^2_{\mathbb{Z}}$ üzerinde $\mathcal{O}(3)$'ün kesitlerinin bir tabanını verin. Bir $k$ cismi için, $\mathcal{O}(3)$'ün $\mathbb{P}^2_k$ üzerindeki, $(1 : 0 : 0)$'da sıfır olan kesitlerinin uzayının boyutunu bulun.
:::

::: exercise exr:qcoh-cross-support {level=1}
$A = k[x, y]$, $M = A/(xy)$ ve $N = A/(x) \oplus A/(y)$ olsun. $\widetilde{M}$ ve $\widetilde{N}$'nin desteklerini ve sıfırlayanlarını ve bütün noktalardaki ranklarını bulun. İki demet izomorf mudur?
:::

::: exercise exr:qcoh-pullback-z12 {level=1}
$\mathcal{F}$, $\mathbb{Z}/12$'nin $\operatorname{Spec}\mathbb{Z}$ üzerindeki demeti olsun. $\operatorname{Spec}\mathbb{F}_2$, $\operatorname{Spec}\mathbb{Z}/4$, $\operatorname{Spec}\mathbb{Z}[1/2]$ ve $\operatorname{Spec}\mathbb{Q}$'ya geri çekmelerini bulun.
:::

::: exercise exr:qcoh-zero-fibres {level=2}
1. $M$ sonlu üreteçli bir $A$-modülü olsun. Ancak ve ancak $\widetilde{M}$'nin bütün lifleri $0$ ise $\widetilde{M} = 0$ olduğunu gösterin.
2. $\mathbb{Q}/\mathbb{Z}$ $\mathbb{Z}$-modülünün demetinin bütün liflerinin $0$ olduğunu gösterin.
:::

::: exercise exr:qcoh-twists {level=2}
$A \ne 0$ bir halka, $\mathcal{O}(d)$ ve $\mathcal{O}(e)$ ise $n \ge 1$ olmak üzere $\mathbb{P}^n_A$ üzerinde demetler olsun.

1. $\mathcal{H}om(\mathcal{O}(d), \mathcal{O}(e)) \cong \mathcal{O}(e - d)$ olduğunu gösterin.
2. $\mathcal{O}(d) \cong \mathcal{O}(e)$'nin yalnızca $d = e$ için geçerli olduğunu gösterin.
3. $\Gamma(\mathcal{O}(d)) \otimes_A \Gamma(\mathcal{O}(e)) \to \Gamma(\mathcal{O}(d + e))$ dönüşümü hangi $d$ ve $e$ için örtendir?
:::

::: exercise exr:qcoh-square-map {level=2}
$k$ bir cisim ve $f : \mathbb{A}^1_k \to \mathbb{A}^1_k$, $x \mapsto x^2$ morfizması olsun. $t$ hedefin koordinatı olsun.

1. $f_\ast\mathcal{O}$'nun, rankı $2$ olan serbest demet olduğunu gösterin. Onun üzerinde $x$ ile çarpmanın matrisini bulun.
2. $x = 0$ ve $x = 1$ noktalarındaki gökdelen demetlerinin direkt görüntülerini bulun.
3. $\mathcal{F}$, kaynak üzerinde rankı $r$ olan yerel serbest demet olsun. $f_\ast\mathcal{F}$'nin, rankı $2r$ olan yerel serbest demet olduğunu gösterin.
:::

::: exercise exr:qcoh-extension-by-zero {level=2}
$X = \mathbb{A}^1_k$ ve $U$, $X$'in, $U \ne \varnothing$ ve $U \ne X$ olan bir açık kümesi olsun. Açık $V$ için, $V \subseteq U$ ise $\mathcal{J}(V) = \mathcal{O}_X(V)$, değilse $\mathcal{J}(V) = 0$ koyun.

1. $\mathcal{J}$'nin bir ideal demeti olduğunu gösterin ve saplarını bulun.
2. $\mathcal{J}$'nin kuazi koherent olmadığını gösterin.
3. Noktaları $X \setminus U$ olan her $Z$ kapalı alt şeması için $\mathcal{J} \subseteq \mathcal{I}_Z$ olduğunu gösterin.
:::

::: exercise exr:qcoh-onto-iso {level=2}
1. $\varphi : \mathcal{E} \to \mathcal{F}$, bir şema üzerinde aynı sonlu $r$ rankına sahip yerel serbest demetlerin örten bir morfizması olsun. $\varphi$'nin bir izomorfizma olduğunu gösterin.
2. Bunun, “örten” yerine “birebir” ile ve ayrıca sonsuz ranklı serbest demetler için yanlış olduğunu gösterin.
:::

::: exercise exr:qcoh-lean {level=2 lean=true}
İki $R$-modülünün $M \oplus N$ direkt toplamının demetinin, iki demetin direkt toplamı olduğunu Lean'de ifade edin ve ispatlayın.
:::

::: lean exr:qcoh-lean
:::

::: exercise exr:qcoh-random-strata {level=2 compute=true}
Elemanları, $a, b, c \in \mathbb{F}_p$ ile $a + bx + cy$ olan, $n$ satırlı ve $m$ sütunlu bir matris alın.

1. Böyle $p^{3mn}$ matrisin hepsini ele alın. $\mathbb{F}_p^2$'de koçekirdeğin rankının $r$ olduğu noktaların ortalama sayısının $p^2 N_{n - r}/p^{mn}$ olduğunu gösterin. Burada $N_s$, $\mathbb{F}_p$ üzerinde $n$ satırlı ve $m$ sütunlu, rankı $s$ olan matrislerin sayısıdır.
2. $n = m = 2$ ve $p = 3, 5, 7$ için ortalamaları hesaplayın.
3. Bu türden $2000$ rastgele matris alan, katmanları @alg:qcoh-rank ile bulan ve ortalamaları karşılaştıran bir program yazın.
:::

::: exercise exr:qcoh-hom {level=3}
$\mathcal{F}$ ve $\mathcal{G}$, bir $X$ şeması üzerinde kuazi koherent demetler olsun.

1. $\mathcal{F}$ sonlu sunumlu olsun. $\mathcal{H}om(\mathcal{F}, \mathcal{G})$'nin kuazi koherent olduğunu gösterin.
2. $X$ yerel Noether ve $\mathcal{F}$ ile $\mathcal{G}$ koherent olsun. $\mathcal{H}om(\mathcal{F}, \mathcal{G})$'nin koherent olduğunu gösterin.
3. $X = \operatorname{Spec}\mathbb{Z}$ ve $\mathcal{F} = \mathcal{O}_X^{(\mathbb{N})}$ olsun. $\mathcal{H}om(\mathcal{F}, \mathcal{O}_X)$'in kuazi koherent olmadığını gösterin.
:::

::: exercise exr:qcoh-projection-formula {level=3}
$f : X \to Y$ halkalı uzayların bir morfizması, $\mathcal{F}$ bir $\mathcal{O}_X$-modülü ve $\mathcal{E}$, $Y$ üzerinde sonlu ranklı bir yerel serbest demet olsun.

1. Bir $f_\ast\mathcal{F} \otimes \mathcal{E} \to f_\ast(\mathcal{F} \otimes f^\ast\mathcal{E})$ morfizması kurun ve bunun bir izomorfizma olduğunu gösterin.
2. $f : \mathbb{P}^n_A \to \operatorname{Spec} A$ olsun. Sonlu üreteçli bir serbest $P$ $A$-modülü için $\Gamma(\mathbb{P}^n_A, f^\ast\widetilde{P})$'yi bulun.
3. $f$, delinmiş düzlemin düzleme kapsaması olsun. $\mathcal{F} = \mathcal{O}$ ve orijinin $\mathcal{E} = \kappa(0)$ gökdelen demeti için 1. maddenin geçersiz olduğunu gösterin.
:::

::: exercise exr:qcoh-infinite-union {level=3}
$X$, $n \in \mathbb{N}$ için $X_n = \operatorname{Spec}\mathbb{Z}$ şemalarının ayrık birleşimi ve $f : X \to \operatorname{Spec}\mathbb{Z}$, her $X_n$ üzerinde birim dönüşüm olan morfizma olsun.

1. $f_\ast\mathcal{O}_X$'in kuazi koherent olmadığını gösterin.
2. @thm:qcoh-direct-image teoreminin hangi varsayımı geçersizdir ve hangisi geçerlidir?
3. $\mathcal{F}$, $X$ üzerinde, her $X_n$ üzerinde $\mathbb{Z}/2$'ye eşlik eden demet olsun. $f_\ast\mathcal{F}$ kuazi koherent midir?
:::

::: exercise exr:qcoh-large-degrees {level=3}
$A$ bir halka, $S = A[x_0, \dots, x_n]$ ve $M$ bir dereceli $S$-modülü olsun. $e \in \mathbb{Z}$ için $M_{\ge e} = \bigoplus_{d \ge e} M_d$ olsun.

1. $M_{\ge e}$'nin bir alt modül olduğunu ve $\mathbb{P}^n_A$ üzerinde $M$ ile aynı demeti verdiğini gösterin.
2. $M$ sonlu üreteçli olsun. Ancak ve ancak bütün büyük $d$'ler için $M_d = 0$ ise $\widetilde{M} = 0$ olduğunu gösterin.
3. $k[x_0, x_1]$'in, tek bir noktası olan aynı kapalı alt şemayı veren iki farklı homojen idealini bulun. 2\. maddenin “sonlu üreteçli” olmadan geçersiz olduğunu da gösterin.
:::

::: exercise exr:qcoh-many-extensions {level=3}
$X = \mathbb{A}^2_k$ ve $U$ orijini çıkarılmış düzlem olsun.

1. $\mathcal{O}_U$ demetinin $X$ üzerinde koherent demetlere, hiçbir ikisi izomorf olmayan, sonsuz sayıda genişlemesi olduğunu gösterin.
2. $\mathcal{E}$, $X$ üzerinde sonlu ranklı bir yerel serbest demet, $j : U \to X$ ise kapsama olsun. $\mathcal{E} \cong j_\ast(\mathcal{E}|_U)$ olduğunu gösterin. $U$ üzerindeki bir demetin, sonlu ranklı bir yerel serbest demete en çok bir genişlemesi olduğunu çıkarın.
:::

::: exercise exr:qcoh-curve-splitting {level=3}
$X$, boyutu $1$ olan normal bir Noether tamlık şeması ve $\mathcal{F}$, $X$ üzerinde bir koherent demet olsun.

1. Afin $U$'lar için $\Gamma(U, \mathcal{F})$ modüllerinin burulma elemanlarının bir $\mathcal{T}$ koherent alt modülü oluşturduğunu ve $\mathcal{F}/\mathcal{T}$'nin yerel serbest olduğunu gösterin.
2. $\mathcal{T}$'nin, $z$ kapalı noktalarındaki $i_{z\ast}T_z$ demetlerinin sonlu bir direkt toplamı olduğunu gösterin. Burada $T_z = \mathcal{T}_z$'dir ve $i_z : \{z\} \to X$ kapsamadır.
3. $\mathcal{F} \cong \mathcal{T} \oplus \mathcal{F}/\mathcal{T}$ olduğunu gösterin.
4. 1\. maddenin son iddiasının $\operatorname{Spec} k[t^2, t^3]$ sivri noktalı eğrisi için geçersiz olduğunu gösterin.
:::

::: exercise exr:qcoh-line-bundles-sum {level=4 source=hazewinkelmartin1982}
$k$ bir cisim ve $\mathcal{E}$, $\mathbb{P}^1_k$ üzerinde rankı $r$ olan yerel serbest demet olsun. $\mathcal{E} \cong \mathcal{O}(m_1) \oplus \dots \oplus \mathcal{O}(m_r)$ olduğunu ve $m_i$'lerin sıra farkıyla biricik olduğunu gösterin. $t = x_1/x_0$, $s = 1/t$, $M_0 = \Gamma(U_0, \mathcal{E})$ ve $M_1 = \Gamma(U_1, \mathcal{E})$ olsun. İkisi de $L = \Gamma(U_0 \cap U_1, \mathcal{E})$'nin alt modülleridir.

1. $M_0$'ın $k[t]$ üzerinde ve $M_1$'in $k[s]$ üzerinde, ikisinin de rankı $r$ olmak üzere, serbest olduğunu gösterin.
2. $e \in M_0$, $e \ne 0$ için $s^{\delta(e)}e \in M_1$ olan en küçük bir $\delta(e)$ tam sayısı olduğunu gösterin.
3. $M_0$'ın, $d_i = \delta(e_i)$'lerin toplamı mümkün olduğunca küçük olan bir $e_1, \dots, e_r$ tabanı olduğunu gösterin. $e_i$'leri $M_1$'in bir tabanında yazan matrisin determinantını kullanın.
4. Böyle bir taban için $s^{d_i}e_i$ elemanlarının $M_1/sM_1$'de doğrusal bağımsız olduğunu gösterin. Bunların $M_1$'in bir tabanı olduğunu çıkarın.
5. İspatı bitirin. Biriciklik için bütün $j$'ler için $\Gamma(\mathbb{P}^1_k, \mathcal{E}(j))$'nin boyutlarını kullanın.
:::

## Konuşalım

1. “Bir modül, bir uzay üzerinde bir vektör uzayları ailesidir.” Bu cümlede doğru olan nedir ve lifler ailesi neyi unutur? $\mathbb{Z}/4$ ve $k[\varepsilon]/(\varepsilon)$'u kullanın.
2. Bir afin şema üzerinde global kesitler demeti bilir. $\mathbb{P}^n$ üzerinde bilmezler. Bir arkadaşınıza burguların bunu nasıl onardığını açıklayın.
3. Bu bölümün hangi ispatları sonlu sayıda açık kümenin yettiğini kullanır? Sonsuz sayıda açık kümeyle ne ters gider?

Proje: @ex:qcoh-strata örneğinin matrisini bütün $p < 50$ asalları için $\mathbb{F}_p$ üzerinde alın. Her katmandaki noktaları sayın, $p$'nin $3$ modülündeki sınıfına bağlı formüller tahmin edin ve bunları ispatlayın. Sonra kendi doğrusal form matrisinizi seçin ve resmi $\det\Phi = 0$ eğrisiyle karşılaştırın.
