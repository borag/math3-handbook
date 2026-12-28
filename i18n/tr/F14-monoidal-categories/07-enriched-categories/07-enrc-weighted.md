---
title: Ağırlıklı limitler
source: content/F14-monoidal-categories/07-enriched-categories/07-enrc-weighted.md
source_hash: "422f0bac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek yönlü doğruda $r \pitchfork b$ kotensörü $b - r$ noktasıdır (@ex:enrc-cotensors). Bir evrensel özelliği vardır, dolayısıyla bir limit olmalıdır. Ama hangi diyagramın limiti? Görünürdeki tek nokta $b$'dir ve $b$'nin kopyalarının bir limiti yine $b$'dir. Bir koninin $r$ sayısına *ağırlık* olarak ihtiyacı vardır.

## Tanım

$G$ üzerinde, tepesi $b$ olan sıradan bir koni, her $i$ için bir $b \to G(i)$ morfizmasıdır. Bu, sabit $1$ funktöründen $\operatorname{Hom}(b, G(-))$'ye bir doğal dönüşümdür. Sabit funktörün yerine $\mathcal{V}$'ye giden herhangi bir funktör koyarız.

*Bu kısımda $\mathcal{V}$ kapalı ve simetriktir ve bütün küçük limitleri vardır.* $\mathcal{D}$ küçük, $\mathcal{B}$ ise herhangi bir $\mathcal{V}$-kategorisi olsun. Bir $G \colon \mathcal{D} \to \mathcal{B}$ $\mathcal{V}$-funktörü ve bir $b$ nesnesi için $G_{i, j} \cdot 1 \colon \mathcal{D}(i, j) \otimes \mathcal{B}(b, G(i)) \to \mathcal{B}(b, G(j))$ morfizmaları $\mathcal{B}(b, G(-))$'yi bir $\mathcal{D} \to \mathcal{V}$ $\mathcal{V}$-funktörü yapar.

::: definition def:enrc-weighted (Ağırlıklı limit)
$\phi \colon \mathcal{D} \to \mathcal{V}$ ve $G \colon \mathcal{D} \to \mathcal{B}$ birer $\mathcal{V}$-funktörü olsun. Tepesi $L$ olan bir *$\phi$-konisi*, şu eşitliği sağlayan bir $\gamma_i \colon \phi(i) \to \mathcal{B}(L, G(i))$ ailesidir:
$$ \gamma_j \circ (1_{\mathcal{D}(i, j)} \cdot 1_{\phi(i)}) = G_{i, j} \cdot \gamma_i \colon \mathcal{D}(i, j) \otimes \phi(i) \to \mathcal{B}(L, G(j)) . $$ {#eq:enrc-cone}
Her $b$ için $(\gamma_i \cdot 1_{\mathcal{B}(b, L)}) \circ \sigma \colon \mathcal{B}(b, L) \otimes \phi(i) \to \mathcal{B}(b, G(i))$ morfizmaları şunu verir:
$$ \mathcal{B}(b, L) \to [\mathcal{D}, \mathcal{V}] \bigl( \phi, \mathcal{B}(b, G(-)) \bigr) . $$ {#eq:enrc-weighted}
@eq:enrc-weighted her $b$ için $\mathcal{V}$'nin bir izomorfizması ise $\gamma$ ile birlikte $L$ nesnesine, $G$'nin, *ağırlığı* $\phi$ olan bir **ağırlıklı limit**i (weighted limit) denir ve $\{\phi, G\}$ yazılır.
:::

Bu aile, $X = \mathcal{B}(b, L)$ biçimli bir dönüşümdür: $\mathcal{A}(a, -)$ yerine $\phi$ konulmuş @eq:enrc-equivariant-shape eşitliğinde iki taraf, $\sigma_{X, \mathcal{D}(i, j) \otimes \phi(i)}$'den sonra ve $(1 \otimes \sigma_{X, \phi(i)}) \circ (\sigma_{X, \mathcal{D}(i, j)} \otimes 1)$'den sonra $G_{i, j} \cdot \gamma_i \cdot 1_X$'tir ve bunlar birinci altıgen gereğince aynıdır. @eq:enrc-weighted noktalarına uygulanan @cor:yon-iso gereğince iki ağırlıklı limit $\mathcal{B}_0$ içinde izomorftur.

$\mathcal{D}$'nin, $\mathcal{D}(\ast, \ast) = I$ olan bir tek $\ast$ nesnesi varsa $\phi$ bir $X$ nesnesi, $G$ bir $b$ nesnesidir ve $\{\phi, G\} = X \pitchfork b$ olur. Demek ki kotensörler ağırlıklı limitlerdir.

## Konik limitler

Sıradan bir diyagrama sabit $I$ ağırlığı verilir. $\mathcal{V}$'nin küçük koçarpımları varsa bu özel bir durumdur [@kelly1982, Kısım 3.8]. Biz limiti doğrudan tanımlıyoruz. $J$ küçük bir kategori, $G \colon J \to \mathcal{B}_0$ bir funktör ve $\pi_i \colon I \to \mathcal{B}(L, G(i))$, $\mathcal{B}_0$ içinde bir koni olsun. Her $b$ için, bileşenleri $\pi_i \cdot 1$ olan
$$ \mathcal{B}(b, L) \to \lim_{i \in J} \mathcal{B}(b, G(i)) , $$ {#eq:enrc-conical}
morfizması $\mathcal{V}$'nin bir izomorfizması ise $L$'ye $G$'nin bir *konik limiti* deriz. Konik çarpımlar ve konik eşitleyiciler bu biçimde tanımlanır. @eq:enrc-conical noktaları alışılmış evrensel özelliği verir, dolayısıyla bir konik limit $\mathcal{B}_0$ içinde bir limittir. Ama daha fazlasını isteriz. Uzaklıklar için noktalar bir uzaklığın ne zaman $0$ olduğunu söyler, izomorfizma ise bütün $b$ için $d(b, L) = \sup_i d(b, G(i))$ olduğunu söyler.

::: theorem thm:enrc-weighted (Ağırlıklı limitlerin inşası)
$\mathcal{V}$ bütün küçük limitleri olan bir kapalı simetrik monoidal kategori ve $\mathcal{D}$ küçük olmak üzere $\phi \colon \mathcal{D} \to \mathcal{V}$ ile $G \colon \mathcal{D} \to \mathcal{B}$ birer $\mathcal{V}$-funktörü olsun. $\mathcal{B}$'nin kotensörleri, konik küçük çarpımları ve konik eşitleyicileri varsa $\{\phi, G\}$ vardır. Bu, şu konik eşitleyicidir:
$$ \{\phi, G\} \to \prod_i \phi(i) \pitchfork G(i) \rightrightarrows \prod_{i, j} \bigl( \mathcal{D}(i, j) \otimes \phi(i) \bigr) \pitchfork G(j) . $$ {#eq:enrc-weighted-equalizer}
:::

::: proof
$P$ ve $Q$ bu iki çarpım olsun. $P$'nin $\phi(i) \pitchfork G(i)$ üzerine izdüşümü ve bu kotensörün $\varepsilon$ morfizması $p_i \colon \phi(i) \to \mathcal{B}(P, G(i))$'yi verir; aynı biçimde $Q$'nun da $q_{i, j} \colon \mathcal{D}(i, j) \otimes \phi(i) \to \mathcal{B}(Q, G(j))$ morfizmaları vardır. @eq:enrc-conical ve @eq:enrc-cotensor gereğince, bütün $b$ ve $X$ için $x \mapsto ((p_i \cdot x) \circ \sigma_{X, \phi(i)})_i$, $x \colon X \to \mathcal{B}(b, P)$ morfizmalarından $X \otimes \phi(i) \to \mathcal{B}(b, G(i))$ morfizmalarının ailelerine birebir örten bir fonksiyondur. Aynısı $Q$ ve $q_{i, j}$'ler için de geçerlidir. Burada çarpımların konik olmasını kullanıyoruz. $\mathcal{B}_0$ içinde bir çarpım bu birebir örten fonksiyonu yalnızca $X = I$ için verir ve bu, aşağıda yeterli değildir.

$b = P$ ve $X = I$ için $Q$ hakkındaki ifade, $\mathcal{B}_0$'ın, @eq:enrc-cone içindeki gibi $q_{i, j} \cdot s = p_j \circ (1 \cdot 1)$ ve $q_{i, j} \cdot t = G_{i, j} \cdot p_i$ olan iki $s, t \colon P \to Q$ morfizmasını verir. $e \colon I \to \mathcal{B}(L, P)$ onların konik eşitleyicisi ve $\gamma_i = p_i \cdot e$ olsun. $s \cdot e = t \cdot e$ eşitliğinden @eq:enrc-cone çıkar, dolayısıyla $\gamma$ bir $\phi$-konisidir.

$b$ ve $X$ herhangi nesneler olsun. Eşitleyici için @eq:enrc-conical gereğince $y \mapsto e \cdot y$, $X \to \mathcal{B}(b, L)$ morfizmalarından $s \cdot x = t \cdot x$ olan $x \colon X \to \mathcal{B}(b, P)$ morfizmalarına birebir örten bir fonksiyondur. $\theta_i^\flat = (p_i \cdot x) \circ \sigma_{X, \phi(i)}$ alın. $Q$ hakkındaki ifade gereğince $s \cdot x = t \cdot x$ eşitliği ancak ve ancak bütün $i$ ve $j$ için şu eşitlik geçerli ise geçerlidir:
$$ \bigl( p_j \circ (1 \cdot 1) \bigr) \cdot x = G_{i, j} \cdot p_i \cdot x \colon \mathcal{D}(i, j) \otimes \phi(i) \otimes X \to \mathcal{B}(b, G(j)) . $$
Her iki tarafın $\sigma_{X, \mathcal{D}(i, j) \otimes \phi(i)}$ izomorfizmasıyla bileşkesini alın. Bunun doğallığı gereğince sol taraf $\theta_j^\flat \circ (1_X \otimes (1 \cdot 1))$ olur. Birinci altıgen gereğince sağ taraf $(G_{i, j} \cdot \theta_i^\flat) \circ (\sigma_{X, \mathcal{D}(i, j)} \otimes 1)$ olur. Demek ki bu eşitlik, $\phi$ ve $\mathcal{B}(b, G(-))$ için @eq:enrc-equivariant-shape eşitliğidir. $\theta$'nın $X$ biçimli bir dönüşüm olduğunu söyler.

Buna göre $y \mapsto ((\gamma_i \cdot y) \circ \sigma)_i$, $X \to \mathcal{B}(b, L)$ morfizmalarından $X$ biçimli dönüşümlere, $X$'e göre doğal olan birebir örten bir fonksiyondur. @prop:enrc-functor-category içindeki madde 1 gereğince bunlar, $X$'ten @eq:enrc-weighted sağ tarafına giden morfizmalardır. Bu birebir örten fonksiyon, @eq:enrc-weighted morfizmasıyla bileşke almaktır. @cor:yon-iso gereğince bu morfizma bir izomorfizmadır.
:::

$\mathcal{V} = \mathsf{Set}$ için $S \pitchfork b$ kotensörü $b$'nin kopyalarının bir çarpımıdır; dolayısıyla çarpımları ve eşitleyicileri olan bir kategorinin bütün ağırlıklı limitleri vardır ve bu, @thm:lim-products-equalizers teoremini kapsar.

## Muafiyet olarak ağırlıklar

::: example ex:enrc-weighted-metric (Bir Lawvere metrik uzayında ağırlıklar)
$\phi \colon D \to [0, \infty]$ ve $G \colon D \to X$ uzaklığı büyütmesin; $\phi$ için bu, $\phi(j) \le \phi(i) + d(i, j)$ demektir. @eq:enrc-sup gereğince @eq:enrc-weighted sağ tarafı bir supremumdur. Demek ki bir $L$ noktası ancak ve ancak şu geçerli ise bir ağırlıklı limittir:
$$ d(x, L) = \sup_i \bigl( d(x, G(i)) - \phi(i) \bigr)^+ \quad \text{şunların hepsi için: } x \in X . $$ {#eq:enrc-weighted-metric}
$\phi(i)$'yi bir muafiyet, yani $G(i)$'ye yolculuğun bedelsiz olan parçası olarak düşünün. $\phi = 0$ için konik limiti elde ederiz: $L$'ye uzaklık, $G(i)$ noktalarına uzaklıkların en büyüğüdür.

Tek yönlü doğruda $\phi$ sonlu olsun ve $D$ boş olmasın. Sağ taraf $(\sup_i (G(i) - \phi(i)) - x)^+$'dır, dolayısıyla bu supremum sonlu ise $\{\phi, G\} = \sup_i (G(i) - \phi(i))$ olur. $D$'nin üç noktası olsun, farklı noktalar arasındaki uzaklık $\infty$ olsun ve $G$'nin yükseklikleri $2$, $5$, $3$ olsun. Konik limit, en büyük yükseklik olan $5$'tir. $1$, $4$, $0$ ağırlıklarıyla limit $\max(1, 1, 3) = 3$'tür (@fig:enrc-weights).
:::

::: figure fig:enrc-weights {fig=f14-enrc-weights width=0.95}
Tek yönlü doğruda bir konik limit ve bir ağırlıklı limit. İnce çizgiler, $x$'ten yukarıdaki üç noktaya yolculuğun bedelleridir; solda muafiyetsiz, sağda $1$, $4$, $0$ muafiyetleriyle. Kalın çizgi bunların maksimumu, yani limite yolculuğun bedelidir. Sağda ince çizgilerin ikisi çakışır.
:::

Daha büyük bir diyagramla ağırlıklardan kurtulabilir miydik? $\mathcal{V} = \mathsf{Set}$ için bu, $\phi(i)$'nin her elemanı için $G(i)$'nin bir kopyasıyla işe yarar. Genel olarak işe yaramaz.

::: proposition prop:enrc-graded-weight (Sabit olmayan bir ağırlık)
$G$ değişmeli bir grup, $a \neq 1$, $G$'nin bir elemanı olsun ve $\mathcal{V} = \mathsf{Vect}_K(G)$'nin (@def:mnct-graded) simetrisi takas olsun. O zaman $\mathcal{V}$ içinde $K_a \pitchfork I \cong K_{a^{-1}}$ olur. Bütün nesneler üzerindeki değeri $I$ olan bir $J \to \mathcal{V}$ funktörünün hiçbir konik limiti $K_{a^{-1}}$'e izomorf değildir.
:::

::: proof
Takas dereceleri korur, çünkü $G$ değişmelidir. Bir $U \otimes V \to W$ morfizması, $U_g \otimes V_b \to W_{g b}$ doğrusal dönüşümlerinin bir ailesidir, dolayısıyla $\mathcal{V}$, $[V, W]_g = \prod_b \operatorname{Hom}(V_b, W_{g b})$ ile kapalıdır. $V = K_a$ ve $W = I$ için yalnızca $b = a$ ve $g = a^{-1}$, $0$ olmayan bir uzay verir. Demek ki $K_a \pitchfork I = [K_a, I] \cong K_{a^{-1}}$ olur.

$L$, bütün değerleri $I$ olan bir funktörün konik limiti olsun. $b = K_g$ için @eq:enrc-conical iki tarafının $1$ derecesini karşılaştırırız. Solda bu, $[K_g, L]_1 = \operatorname{Hom}(K, L_g) \cong L_g$'dir. Sağda ise $[K_g, I]_1 \cong I_g$ uzaylarının limitidir, çünkü $V \mapsto V_1 \cong \operatorname{Hom}(I, V)$ funktörü limitleri korur (@thm:lim-hom-preserves). $g \neq 1$ için $I_g = 0$'dır, dolayısıyla $L_g = 0$ olur. Ama $K_{a^{-1}}$, $a^{-1} \neq 1$ derecesinde $0$ değildir.
:::

::: check chk:enrc-weighted
1. Tek yönlü doğrunun $2$, $5$, $3$ yüksekliklerindeki üç noktasının ağırlıkları $0$, $2$, $4$'tür. Ağırlıklı limiti bulun.
2. Bir metrik uzayda $L$, $x$ ile $y$'nin konik çarpımı olsun. $x = y$ olduğunu gösterin.
:::
