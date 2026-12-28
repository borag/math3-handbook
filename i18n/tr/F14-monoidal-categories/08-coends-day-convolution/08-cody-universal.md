---
title: Day evrişiminin evrensel özelliği
source: content/F14-monoidal-categories/08-coends-day-convolution/08-cody-universal.md
source_hash: "37df7fb5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir doğrusal dönüşüm, bir tabanın görüntüleriyle belirlenir. Ön demetler üzerinde kolimitleri koruyan bir funktör, temsil edilebilir ön demetlerdeki değerleriyle belirlenir. Bu, monoidal funktörler için de geçerli midir?

## Ön demetler

$\mathcal{A}$ küçük bir monoidal kategori olsun. @thm:cody-day teoremini $\mathcal{A}^{\mathrm{op}}$ monoidal kategorisine uygulayın. Ön demetler üzerinde şu çarpımı elde ederiz:
$$ (V * W)(c) = \int^{a, b} \mathcal{A}(c, a \otimes b) \times V(a) \times W(b) , $$ {#eq:cody-day-presheaf}
Ayrıca $\mathsf{y} \colon \mathcal{A} \to [\mathcal{A}^{\mathrm{op}}, \mathsf{Set}]$ Yoneda gömmesi, $u * v \mapsto u \otimes v$ ile $\mathsf{y}(a) * \mathsf{y}(b) \cong \mathsf{y}(a \otimes b)$ olan bir monoidal funktördür. $x \in V(a)$ ve $y \in W(b)$ için $x * y$ elemanı $(V * W)(a \otimes b)$ içindedir ve morfizmalar sağdan etki eder. Teoremin formülleri şunlar olur:
$$ \alpha((x * y) * z) = (x * (y * z)) \, \alpha_{a, b, c} , \qquad \lambda(1_I * x) = x \lambda_a , \qquad \rho(x * 1_I) = x \rho_a . $$ {#eq:cody-presheaf-structure}

Bir örnek olarak $\mathcal{A} = \mathbb{N}$ olsun ve $X$, $\otimes$'in koruduğu koçarpımları olan bir $\mathcal{E}$ monoidal kategorisinin bir nesnesi olsun. $n \mapsto X^{\otimes n}$ funktörü monoidaldir: yapı dönüşümleri formel morfizmalardır, dolayısıyla onlar için diyagramlar değişmelidir (@cor:mlch-diagrams). Bu funktör küme dizilerine
$$ \widehat{F}(W) = \coprod_{n} W_n \cdot X^{\otimes n} , $$ {#eq:cody-power-series}
ile genişler; bu, $X$'e göre, katsayıları kümeler olan bir kuvvet serisidir. @eq:cody-cauchy-product gereğince $\widehat{F}(V) \otimes \widehat{F}(W) \cong \widehat{F}(V * W)$ olur.

## Teorem

::: theorem thm:cody-day-universal (Day evrişiminin evrensel özelliği)
$\mathcal{A}$ küçük bir monoidal kategori olsun. $\mathcal{E}$, $\otimes$'in her değişkende kolimitleri koruduğu, yerel olarak küçük, kotam bir monoidal kategori olsun.

1. $(F, \varphi, \varphi_0) \colon \mathcal{A} \to \mathcal{E}$ bir monoidal funktör olsun. O zaman $\widehat{F} = - \otimes_{\mathcal{A}} F$, kolimitleri koruyan bir $[\mathcal{A}^{\mathrm{op}}, \mathsf{Set}] \to \mathcal{E}$ monoidal funktörüdür ve monoidal bir $F \cong \widehat{F} \circ \mathsf{y}$ izomorfizması vardır.
2. $\mathsf{y}$ boyunca kısıtlama, kolimitleri koruyan $[\mathcal{A}^{\mathrm{op}}, \mathsf{Set}] \to \mathcal{E}$ monoidal funktörlerinin kategorisinden $\mathcal{A} \to \mathcal{E}$ monoidal funktörlerinin kategorisine bir denkliktir. Her iki kategoride morfizmalar monoidal dönüşümlerdir.
:::

::: proof
*Gösterim.* $x \in V(a)$ için $j_x \colon F(a) \to \widehat{F}(V) = \int^a V(a) \cdot F(a)$, koucun yapı dönüşümü olsun. Kokama koşulu, $f \colon a' \to a$ için $j_{x f} = j_x F(f)$ olduğunu söyler. $t \colon V \to V'$ için $\widehat{F}(t) j_x = j_{t(x)}$ olur. $\widehat{F}(V)$'den çıkan dönüşümler $j_x$'ler üzerinde test edilir. @prop:cody-tensor-hom gereğince $\widehat{F}$ funktörü kolimitleri korur.

*Yapı dönüşümleri.* $\otimes$ her değişkende kolimitleri koruduğundan $\widehat{F}(V) \otimes \widehat{F}(W)$, $j_x \otimes j_y$ yapı dönüşümleriyle $(V(a) \times W(b)) \cdot (F(a) \otimes F(b))$'nin koucudur. Öte yandan @thm:cody-fubini ve @thm:cody-co-yoneda gereğince
$$ \begin{aligned} \widehat{F}(V * W) &= \int^c \Bigl( \int^{a, b} \mathcal{A}(c, a \otimes b) \times V(a) \times W(b) \Bigr) \cdot F(c) \\ &\cong \int^{a, b} (V(a) \times W(b)) \cdot \int^c \mathcal{A}(c, a \otimes b) \cdot F(c) \\ &\cong \int^{a, b} (V(a) \times W(b)) \cdot F(a \otimes b) . \end{aligned} $$
olur. İkinci satır, $S \cdot -$ ve $- \cdot F(c)$'nin kouçları korumasını kullanır. Birinci funktör için bu, @sec:cody-co-yoneda içindeki kural 3'tür; ikincisi ise @eq:cody-copower gereğince $\mathcal{E}(F(c), -)$'nin sol eşleniğidir. Bu koucun yapı dönüşümleri $j_{x * y} \colon F(a \otimes b) \to \widehat{F}(V * W)$'dir. Demek ki $\varphi_{a, b}$ izomorfizmaları, şu eşitliği sağlayan bir $\widehat\varphi \colon \widehat{F}(V) \otimes \widehat{F}(W) \to \widehat{F}(V * W)$ izomorfizması verir:
$$ \widehat\varphi \, (j_x \otimes j_y) = j_{x * y} \, \varphi_{a, b} . $$ {#eq:cody-hat-phi}
Bu, $V$ ve $W$'ye göre doğaldır. $\widehat\varphi_0 = j_{1_I} \varphi_0 \colon I \to F(I) \to \widehat{F}(\mathsf{y}(I))$ alın. @ex:cody-tensors gereğince $j_{1_a} \colon F(a) \to \widehat{F}(\mathsf{y}(a))$ dönüşümü her $a$ için bir izomorfizmadır.

*Aksiyomlar.* @eq:mnct-lax-assoc eşitliğinin her iki tarafının $(j_x \otimes j_y) \otimes j_z$ ile bileşkesini alın. @eq:cody-hat-phi ve @eq:cody-presheaf-structure gereğince
$$ \begin{aligned} \widehat{F}(\alpha) \, \widehat\varphi \, (\widehat\varphi \otimes 1) ((j_x \otimes j_y) \otimes j_z) &= \widehat{F}(\alpha) \, j_{(x * y) * z} \, \varphi (\varphi \otimes 1) = j_{x * (y * z)} \, F(\alpha) \varphi (\varphi \otimes 1) , \\ \widehat\varphi \, (1 \otimes \widehat\varphi) \, \alpha \, ((j_x \otimes j_y) \otimes j_z) &= \widehat\varphi \, (j_x \otimes j_{y * z}) (1 \otimes \varphi) \, \alpha = j_{x * (y * z)} \, \varphi (1 \otimes \varphi) \alpha . \end{aligned} $$
olur. Bunlar aynıdır, çünkü $F$ monoidaldir. Sol birim için
$$ \widehat{F}(\lambda) \, \widehat\varphi \, (\widehat\varphi_0 \otimes j_x) = \widehat{F}(\lambda) \, j_{1_I * x} \, \varphi (\varphi_0 \otimes 1) = j_x \, F(\lambda_a) \varphi (\varphi_0 \otimes 1) = j_x \lambda_{F(a)} = \lambda \, (1 \otimes j_x) . $$
olur. Sağ birim benzerdir. Demek ki $\widehat{F}$ bir monoidal funktördür.

*İzomorfizma.* $\kappa_a = j_{1_a} \colon F(a) \to \widehat{F}(\mathsf{y}(a))$ alın. Doğaldır, çünkü $f \colon a \to b$ için $\widehat{F}(\mathsf{y}(f)) j_{1_a} = j_f = j_{1_b} F(f)$ olur. $\mathsf{y}(a) * \mathsf{y}(b) \to \mathsf{y}(a \otimes b)$ dönüşümü $1_a * 1_b$'yi $1_{a \otimes b}$'ye gönderir. Demek ki $x = 1_a$ ve $y = 1_b$ için @eq:cody-hat-phi, $\kappa$'nın yapı dönüşümleriyle uyumlu olduğunu söyler; birim koşulu ise $\widehat\varphi_0$'ın tanımıdır. Bu, madde 1'i ispatlar. Ayrıca madde 2'deki funktörün özünde örten olduğunu gösterir.

*Tam sadıklık.* $L$ ve $M$, $[\mathcal{A}^{\mathrm{op}}, \mathsf{Set}]$ üzerinde kolimitleri koruyan monoidal funktörler, $\tau \colon L \mathsf{y} \to M \mathsf{y}$ de bir monoidal dönüşüm olsun. $x \in V(a)$ için $\hat x \colon \mathsf{y}(a) \to V$, $\hat x(1_a) = x$ olan dönüşüm olsun. @thm:kan-density gereğince $V$, $\mathsf{y}(a)$ ön demetlerinin, $x$ elemanları üzerinden, $\hat x$ dönüşümleriyle kolimitidir. $L$ funktörü bu kolimiti korur. Demek ki bütün $x$'ler için $\bar\tau_V L(\hat x) = M(\hat x) \tau_a$ olan tam olarak bir $\bar\tau_V \colon L(V) \to M(V)$ dönüşümü vardır. $\bar\tau_V$ dönüşümleri $V$'ye göre doğaldır, $\tau$'yu genişletir ve tek seçimdir.

$\bar\tau$'nun monoidal olduğunu gösteririz. @eq:mnct-transformation içindeki iki $L(V) \otimes L(W) \to M(V * W)$ dönüşümünü ele alın. $L(\hat x) \otimes L(\hat y)$ dönüşümleri bir kolimitin yapı dönüşümleridir, çünkü $\otimes$ ve $L$ kolimitleri korur. Demek ki bu dönüşümlerden sonra karşılaştırmak yeterlidir. Doğallık gereğince $V = \mathsf{y}(a)$, $W = \mathsf{y}(b)$ durumundayız. Orada $\mathsf{y}(a) * \mathsf{y}(b) \cong \mathsf{y}(a \otimes b)$ olur ve $\tau$ monoidaldir. Birim $\mathsf{y}(I)$'dır, dolayısıyla $\bar\tau$ için birim koşulu $\tau$ için olandır.
:::

Brian Day evrişimi 1970'te buldu [@day1970]. Evrensel özellik Im ve Kelly'ye aittir [@imkelly1986].

::: example ex:cody-free-monoid (Serbest monoid)
@eq:cody-power-series içinde $W = E$, $(1, 1, 1, \ldots)$ dizisi olsun. Bu, $*$ için bir monoiddir: her $E_i \times E_j \to E_{i + j}$ çarpımı, tek elemanlı bir kümeye giden tek dönüşümdür. Bir monoidal funktör monoidleri monoidlere gönderir, dolayısıyla $\widehat{F}(E) = \coprod_n X^{\otimes n}$, $\mathcal{E}$ içinde bir monoiddir. Çarpım, $X^{\otimes i} \otimes X^{\otimes j}$'yi $X^{\otimes (i + j)}$'ye birleştirir. $\mathcal{E} = \mathsf{Set}$ için bu, $X$ alfabesiyle yazılan sözcüklerin monoididir, $\mathcal{E} = \mathsf{Vect}_K$ için ise $X$'in tensör cebiridir.
:::

::: check chk:cody-universal
1. $\mathcal{E} = \mathsf{Set}$ ve $X$'in $3$ elemanı olsun. $\widehat{F}(E)$'nin $4$ dereceli parçasının kaç elemanı vardır?
2. İspat, $\otimes$'in her değişkende kolimitleri korumasını nerede kullanır?
3. $L$, ön demetler üzerinde kolimitleri koruyan bir gevşek monoidal funktör olsun ve $L \circ \mathsf{y}$ güçlü monoidal olsun. $L$'nin güçlü monoidal olduğunu gösterin.
:::
