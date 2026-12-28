---
title: Ana teorem
source: content/F14-monoidal-categories/11-tannakian-categories/05-tnag-main-theorem.md
source_hash: "d3e1aa1b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu boyutlu bir uzay ve bir nilpotent dönüşümden oluşan $(V, N)$ ikilileriyle devam ediyoruz. $V \otimes W$'ye $N \otimes 1 + 1 \otimes N$ dönüşümünü verin. Bu, @ex:tnag-nilpotent içindeki $B$ kocebirine ne yapar?

Binom formülü $(N \otimes 1 + 1 \otimes N)^k = \sum_{i + j = k} \binom{k}{i} N^i \otimes N^j$ verir. Demek ki @eq:tnag-nilpotent-coaction gereğince
$$ \rho(v \otimes w) = \sum_{i, j} N^i v \otimes N^j w \otimes \tbinom{i + j}{i} d_{i + j} . $$
$B$, $d_i d_j = \binom{i + j}{i} d_{i + j}$ olan bir cebir ise bu, $\sum v_0 \otimes w_0 \otimes v_1 w_1$'dir. Demek ki kategorinin tensör çarpımı $B$ üzerinde bir çarpım verir. Karakteristik 0'da $d_i = d_1^i / i!$ olur, dolayısıyla $d_1$ ilkel olmak üzere $B = K[d_1]$'dir. Bu, $\mathcal{O}(\mathbb{G}_a)$'dır ve $r \in R$, $V \otimes R$ üzerinde $\exp(rN)$ ile etki eder. Grubu bulduk.

::: definition def:tnag-neutral (Nötr Tannaka kategorisi)
$K$ bir cisim olsun. $K$ üzerinde bir **nötr Tannaka kategorisi** (neutral Tannakian category), rijit bir simetrik monoidal yapısı olan, $K$-doğrusal bir $\mathcal{C}$ Abel kategorisidir; öyle ki:

- nesnelerin izomorfizma sınıfları bir küme oluşturur, $\otimes$ funktörü morfizmalar üzerinde $K$-çift doğrusaldır ve $\operatorname{End}(I) = K$'dir;
- iki yandan tam, sadık, $K$-doğrusal bir $\omega \colon \mathcal{C} \to \mathsf{Vect}_K$ funktörü vardır; bu funktör güçlü monoidal ve *simetrik*tir: uzayların $\tau$ takasıyla, bütün $X$ ve $Y$ için $\omega(\sigma_{X, Y}) \circ \varphi_{X, Y} = \varphi_{Y, X} \circ \tau$ olur.
:::

$\omega$ funktörü bir [[fibre-functor|lif funktörüdür]]. Değerleri sonlu boyutludur ve @cor:rgpv-faithful gereğince kendiliğinden sadıktır. @thm:tnag-comodules gereğince bir afin grup şemasının $\operatorname{Rep}_K(G)$ kategorisi bir örnektir.

$\mathsf{CAlg}_K$'deki bir $R$ için $\omega_R$, $R$-modüllerinin $\mathsf{Mod}_R$ kategorisine giden $X \mapsto \omega(X) \otimes R$ funktörü olsun. $\otimes_R$ için güçlü monoidaldir. $\operatorname{Aut}^{\otimes}(\omega)(R)$, $\omega_R \Rightarrow \omega_R$ monoidal doğal izomorfizmalarının grubu olsun. Bir eleman, $\omega(X) \otimes R$'nin $\theta_X$ $R$-doğrusal otomorfizmalarının, doğal olan ve $\varphi$ ile $\varphi_0$ aracılığıyla özdeşleştirerek $\theta_{X \otimes Y} = \theta_X \otimes_R \theta_Y$ ve $\theta_I = 1$ eşitliklerini sağlayan bir ailesidir. Bir $R \to R'$ homomorfizması, $- \otimes_R R'$ ile, $\operatorname{Aut}^{\otimes}(\omega)(R) \to \operatorname{Aut}^{\otimes}(\omega)(R')$ verir.

::: theorem thm:tnag-deligne-milne (Bir grubun kategorisinden geri kurulması)
$\mathcal{C}$, bir $K$ cismi üzerinde, funktörü @def:tnag-neutral içindeki $\omega$ olan bir nötr Tannaka kategorisi olsun.

1. $G = \operatorname{Aut}^{\otimes}(\omega) \colon \mathsf{CAlg}_K \to \mathsf{Grp}$ funktörü $K$ üzerinde bir afin grup şemasıdır.
2. $G(R)$, her $X$ için $\omega(X) \otimes R$ üzerinde etki eder ve bu etkilerle $\omega$, simetrik monoidal kategorilerin bir $\mathcal{C} \to \operatorname{Rep}_K(G)$ denkliği olur.
:::

*İspatın planı.* @thm:tnag-coalgebra içindeki $B$ kocebiriyle başlarız. $\mathcal{C}$'nin tensör çarpımı $B$ üzerinde bir çarpım verir, simetri de onu değişmeli yapar. Bir $B \to R$ cebir homomorfizması, $R$ üzerinde bir monoidal ailedir. Dualler böyle her aileyi tersinir yapar ve bu, antipodu verir. @fig:tnag-main içindeki resme bakın.

::: figure fig:tnag-main {fig=f14-tnag-main width=0.95}
Ana teoremin adımları. Yukarıda: kategorinin kullanılan yapısı. Aşağıda: bunun $B$ için verdiği. Son kutu, $\mathcal{O}(G) = B$ olan $G$ grup şemasıdır.
:::

::: lemma lem:tnag-two-variables (İki ve üç nesne)
$\mathcal{C}$, $\omega$, $B$ ve $\rho$, @thm:tnag-coalgebra içindeki gibi olsun. Her $V$ vektör uzayı için, $\theta_{X, Y} \colon \omega(X) \otimes \omega(Y) \to \omega(X) \otimes \omega(Y) \otimes V$ doğrusal dönüşümlerinin $X$'e göre ve $Y$'ye göre doğal olan her ailesi, tam olarak bir $u \colon B \otimes B \to V$ doğrusal dönüşümü için şu biçimdedir:
$$ v \otimes w \mapsto \sum v_0 \otimes w_0 \otimes u(v_1 \otimes w_1) $$ {#eq:tnag-two-variables}
Aynısı üç nesne ve $B \otimes B \otimes B \to V$ doğrusal dönüşümleri için de geçerlidir.
:::

::: proof
$Y$'yi sabit tutun ve $E_Y = \operatorname{Hom}_K(\omega(Y), \omega(Y) \otimes V)$ yazın. $\omega(Y)$ sonlu boyutlu olduğundan $\operatorname{Hom}_K(\omega(Y), \omega(X) \otimes \omega(Y) \otimes V) = \omega(X) \otimes E_Y$ olur. Demek ki $\theta_{-, Y}$ bir $\omega \to \omega \otimes E_Y$ doğal dönüşümüdür. @eq:tnag-universal gereğince tam olarak bir $u_Y \colon B \to E_Y$ doğrusal dönüşümüyle verilir. $t \colon Y \to Y'$ bir morfizma olsun. $\theta$, $Y$'ye göre doğal olduğundan $b \mapsto (\omega(t) \otimes 1) \circ u_Y(b)$ ve $b \mapsto u_{Y'}(b) \circ \omega(t)$ doğrusal dönüşümleri $X$'e göre aynı doğal dönüşümü tanımlar. Teklik gereğince eşittirler. Demek ki her $b \in B$ için $u_Y(b)$ dönüşümleri $Y$'ye göre doğaldır ve @eq:tnag-universal gereğince $\operatorname{Hom}_K(B, V)$'nin tam olarak bir elemanıyla verilirler. Bu eleman $b$'ye doğrusal olarak bağlıdır ve bir tek $B \to \operatorname{Hom}_K(B, V)$ doğrusal dönüşümü, yani $u \colon B \otimes B \to V$ elde ederiz. Üç nesne için üçüncüsünü sabit tutar ve bu adımı yineleriz. Bu, @thm:cody-fubini içindeki, uçların yer değiştirmesinin elle yapılmış hâlidir.
:::

*@thm:tnag-deligne-milne için ispat.* $B$ ve $\rho$, @thm:tnag-coalgebra içindeki gibi olsun. $\omega(X) \otimes \omega(Y)$'yi $\varphi$ ile $\omega(X \otimes Y)$ ile özdeşleştiririz.

*Adım 1: çarpım.* $\rho_{X \otimes Y}$ koetkisi $X$ ve $Y$'ye göre doğaldır. @lem:tnag-two-variables gereğince, bir çarpım olarak yazılan ve şu eşitliği sağlayan tam olarak bir $B \otimes B \to B$ doğrusal dönüşümü vardır:
$$ \rho_{X \otimes Y}(v \otimes w) = \sum v_0 \otimes w_0 \otimes v_1 w_1 . $$ {#eq:tnag-product}
$\varphi_0$ izomorfizması $\omega(I)$'yı $K$ ile özdeşleştirir. Demek ki $\rho_I(1) = 1 \otimes e$ olan bir $e \in B$ elemanı vardır.

*Adım 2: $B$ bir değişmeli bicebirdir.* Her yasa iki doğal aile arasındaki bir eşitliktir ve @lem:tnag-two-variables içindeki tekliği kullanırız.

- *Birleşmeli.* Birleştirici $\mathcal{C}$'nin bir morfizmasıdır ve @eq:mnct-lax-assoc gereğince $\omega$ onu uzayların birleştiricisine gönderir. $\rho$ doğal olduğundan $\sum v_0 \otimes w_0 \otimes z_0 \otimes (v_1 w_1) z_1 = \sum v_0 \otimes w_0 \otimes z_0 \otimes v_1 (w_1 z_1)$ olur. Demek ki $B$ içinde $(ab)c = a(bc)$'dir.
- *Birim.* $\lambda_X \colon I \otimes X \to X$ morfizması ve @eq:mnct-lax-unit, $\sum v_0 \otimes e v_1 = \sum v_0 \otimes v_1$ verir. @eq:tnag-universal gereğince $eb = b$ olur. Aynı biçimde $be = b$'dir. Demek ki $e$, $B$'nin birimidir ve bundan sonra onun için $1$ yazarız.
- *Değişmeli.* $\sigma_{X, Y}$ simetrisi $\mathcal{C}$'nin bir morfizmasıdır ve $\omega(\sigma_{X, Y})$ takastır. Demek ki $\sum w_0 \otimes v_0 \otimes v_1 w_1 = \sum w_0 \otimes v_0 \otimes w_1 v_1$ ve $ab = ba$ olur.
- *Koçarpım.* $X \otimes Y$ için $(1 \otimes \Delta) \rho = (\rho \otimes 1) \rho$ yasasında @eq:tnag-product eşitliğini yerine koyarız. Bu, $\sum v_0 \otimes w_0 \otimes \Delta(v_1 w_1) = \sum v_0 \otimes w_0 \otimes v_1 w_1 \otimes v_2 w_2$ verir. Demek ki $\Delta(ab) = \Delta(a) \Delta(b)$ olur. $(1 \otimes \varepsilon) \rho = 1$ yasası $\varepsilon(ab) = \varepsilon(a) \varepsilon(b)$ verir. $\omega(I) = K$ üzerindeki koetki $\Delta(1) = 1 \otimes 1$ ve $\varepsilon(1) = 1$ verir.

*Adım 3: noktalar monoidal ailelerdir.* $R$ değişmeli bir cebir olsun. $\omega(X) \otimes R$'nin $R$-doğrusal bir dönüşümü, $K$-doğrusal bir $\omega(X) \to \omega(X) \otimes R$ dönüşümüyle verilir. Demek ki $V = R$ için @eq:tnag-universal gereğince $\omega_R \Rightarrow \omega_R$ doğal dönüşümleri şu ailelerdir:
$$ \theta^u_X(v \otimes 1) = \sum v_0 \otimes u(v_1) , \qquad u \in \operatorname{Hom}_K(B, R) . $$
$\theta^u \theta^{u'}(v \otimes 1) = \sum v_0 \otimes u(v_1) u'(v_2)$ olur. Demek ki bileşke, $u * u'$ evrişimidir ve $u = \eta_R \circ \varepsilon$ için $\theta^u = 1$'dir. @eq:tnag-product gereğince
$$ \theta^u_{X \otimes Y}(v \otimes w) = \sum v_0 \otimes w_0 \otimes u(v_1 w_1) , \qquad (\theta^u_X \otimes_R \theta^u_Y)(v \otimes w) = \sum v_0 \otimes w_0 \otimes u(v_1) u(w_1) . $$
@lem:tnag-two-variables gereğince bunlar bütün $X$ ve $Y$ için ancak ve ancak bütün $a, b \in B$ için $u(ab) = u(a) u(b)$ ise eşittir. $\theta^u_I = 1$ koşulu $u(1) = 1$'dir. Demek ki $\omega_R \Rightarrow \omega_R$ monoidal doğal dönüşümleri, evrişimle birlikte, $B \to R$ cebir homomorfizmalarıdır.

*Adım 4: antipot.* $\mathcal{C}$'nin her nesnesinin bir sol duali vardır ve $\omega_R$ güçlü monoidaldir. @thm:rgpv-transformation-iso gereğince her $\omega_R \Rightarrow \omega_R$ monoidal doğal dönüşümü bir izomorfizmadır. Demek ki $\operatorname{Hom}(B, R)$, $\operatorname{Aut}^{\otimes}(\omega)(R)$ grubudur. $R = B$ için $1_B$ birim dönüşümünün bu grupta bir $S$ tersi vardır. Bu, $S * 1_B = \eta \circ \varepsilon = 1_B * S$ demektir, dolayısıyla $S$ bir antipottur. Buna göre $B$ bir değişmeli Hopf cebiridir. @thm:tnag-hopf gereğince $G = \operatorname{Aut}^{\otimes}(\omega)$ funktörü, $\mathcal{O}(G) = B$ olan bir afin grup şemasıdır. Bu, birinci iddiadır.

*Adım 5: denklik.* @thm:tnag-comodules gereğince sonlu boyutlu $B$-komodülleri $\operatorname{Rep}_K(G)$'nin nesneleridir ve adım 3 gereğince $G(R)$'nin $\omega(X) \otimes R$ üzerindeki etkisi verilen etkidir. Demek ki @thm:tnag-coalgebra, $\omega$'nın bir $\mathcal{C} \to \operatorname{Rep}_K(G)$ denkliği verdiğini söyler. @eq:tnag-product ve $\rho_I(1) = 1 \otimes 1$ gereğince $\varphi$ ve $\varphi_0$ dönüşümleri temsil izomorfizmalarıdır. Demek ki denklik güçlü monoidaldir ve $\omega$ simetrik olduğundan simetriktir. @thm:mnct-equivalence gereğince bir kuazi tersi de güçlü monoidaldir.

Simetri olmadan yine bir $B$ bicebiri elde ederiz, ama $B$ değişmeli olmayabilir. Duali olmayan nesneler varsa ama $\omega$'nın bütün değerleri sonlu boyutluysa $\operatorname{Hom}(B, R)$ genel olarak yalnızca bir monoiddir. Örneğin $0, 1, 2, \dots$ dereceleriyle derecelenmiş uzaylar, $\Delta(x) = x \otimes x$ ile $B = K[x]$ verir. Burada $\operatorname{Hom}(B, R)$, çarpmasıyla birlikte $R$ kümesidir ve derecesi 1 olan bir doğrunun kategoride duali yoktur.

## Öbür yön

Bir grubun kategorisini alıyor ve grubu unutuyoruz. Aynı grubu geri elde eder miyiz?

::: theorem thm:tnag-recover (Bir grup şeması temsillerinden geri elde edilir)
$G$, herhangi bir $K$ cismi üzerinde bir afin grup şeması, $\omega$ da $\operatorname{Rep}_K(G)$'nin unutkan funktörü olsun. $g$'yi, $V \otimes R$ uzayları üzerindeki etkilerinin ailesine gönderen $G(R) \to \operatorname{Aut}^{\otimes}(\omega)(R)$ dönüşümü her $R$ için bir grup izomorfizmasıdır. Demek ki $G \cong \operatorname{Aut}^{\otimes}(\omega)$ olur.
:::

::: proof
$A = \mathcal{O}(G)$ olsun. $A$'nın, $\rho_X \colon X \to X \otimes A$ koetkileriyle, @eq:tnag-universal özelliğini taşıdığını gösteriyoruz.

*Örten.* $\theta \colon \omega \to \omega \otimes V$ doğal olsun. $A$ düzenli komodülü, sonlu boyutlu $U$ alt komodüllerinin birleşimidir. Kapsamalar için doğallık gereğince $\theta_U$ dönüşümleri birbirine uyar ve bir tek $\theta_A \colon A \to A \otimes V$ doğrusal dönüşümü verir. $h \colon X \to A$ bir komodül dönüşümü ve $X$ sonlu boyutlu ise $\theta_A \circ h = (h \otimes 1) \circ \theta_X$ olur, çünkü $h(X)$, $U$'lardan biridir. $u = (\varepsilon \otimes 1) \circ \theta_A \colon A \to V$ yazın. $X$ üzerindeki bir $\xi$ doğrusal formu için $h_\xi = (\xi \otimes 1) \circ \rho_X \colon X \to A$ olsun. Bu bir komodül dönüşümüdür, çünkü
$$ \Delta \circ h_\xi = (\xi \otimes 1 \otimes 1) (1 \otimes \Delta) \rho_X = (\xi \otimes 1 \otimes 1) (\rho_X \otimes 1) \rho_X = (h_\xi \otimes 1) \circ \rho_X . $$
Ayrıca $\varepsilon \circ h_\xi = \xi$ olur. Demek ki
$$ (\xi \otimes 1) \circ \theta_X = (\varepsilon \otimes 1)(h_\xi \otimes 1) \, \theta_X = (\varepsilon \otimes 1) \, \theta_A \, h_\xi = u \circ h_\xi = (\xi \otimes 1) (1 \otimes u) \rho_X . $$
Bu bütün $\xi$'ler için geçerlidir, dolayısıyla $\theta_X = (1 \otimes u) \circ \rho_X$ olur.

*Birebir.* Bütün $X$'ler için $(1 \otimes u) \circ \rho_X = 0$ ve $a \in A$ olsun. $a \in U$ olan sonlu boyutlu bir $U$ alt komodülü alın. $X = U$ ve $\xi = \varepsilon$ için $h_\varepsilon(a) = (\varepsilon \otimes 1) \Delta(a) = a$ olur. Demek ki $u(a) = u(h_\varepsilon(a)) = 0$ ve $u = 0$'dır.

Demek ki $(A, \rho)$ ikilisi, $\operatorname{Rep}_K(G)$ için @thm:tnag-coalgebra içindeki $(B, \rho)$ ikilisidir. $A$'nın çarpımı, komodüllerin tensör çarpımının tanımı gereğince @eq:tnag-product eşitliğini sağlar ve $\rho_I(1) = 1 \otimes 1$ olur. Demek ki bu, $B$'nin çarpımıdır. Yukarıdaki adım 3 gereğince $R$ üzerindeki monoidal aileler, $v \otimes 1 \mapsto \sum v_0 \otimes v_1(g)$ ile etki eden $g \colon A \to R$ homomorfizmalarıdır. Bunlar $g \in G(R)$ elemanlarının etkileridir.
:::

Demek ki $K$ üzerindeki afin grup şemaları ile $K$ üzerindeki, bir $\omega$ seçilmiş nötr Tannaka kategorileri aynı bilgidir.

::: check chk:tnag-main-theorem
1. Karakteristik $p$'de bu kısmın başındaki çarpım $d_1^p = 0$ verir. Bunu gösterin. Bu durumda grup neden $\mathbb{G}_a$ değildir?
2. İspatın hangi adımı dualleri kullanır?
:::
