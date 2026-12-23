---
title: "Dönme olan en büyük parça"
source: content/N16-ergodic-theory/07-spectral-theory/07-kpm-kronecker.md
source_hash: "d82d3b7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sistemin bazı özfonksiyonları olabilir, ama bunlar bir taban için yetmeyebilir. $H_d$, $L^2(\mu)$ içindeki bütün özfonksiyonların kapalı doğrusal germesi, $H_c$ de onun ortogonal tümleyeni olsun.

::: lemma lem:kpm-algebra (Özfonksiyonların σ-cebiri)
Her sistem için $\mathcal{K} = \{ A \in \mathcal{B} : 1_A \in H_d \}$ ailesi, $T^{-1}\mathcal{K} \subseteq \mathcal{K}$ olan bir σ-cebirdir ve $H_d = L^2(X, \mathcal{K}, \mu)$'dür.
:::

::: proof
*Çarpımlar.* $f$ bir özfonksiyon olsun. O zaman hemen her yerde $\lvert f \rvert \circ T = \lvert f \rvert$'dir, dolayısıyla $f 1_{\{ \lvert f \rvert \le c \}}$ ya bir özfonksiyondur ya da $0$'dır ve $c \to \infty$ iken $L^2$ içinde $f$'ye yakınsar. Demek ki sınırlı özfonksiyonların $E$ germesi $H_d$ içinde yoğundur. $E$ çarpımlar ve eşlenikler altında kapalıdır. $u, v \in H_d$ sınırlı olsun ve $u_j, v_k \in E$ ile $L^2$ içinde $u_j \to u$ ve $v_k \to v$ olsun. Sabit tutulan $k$ için $u_j v_k \to u v_k$'dir, dolayısıyla $u v_k \in H_d$'dir. O zaman $u v_k \to uv$'dir, dolayısıyla $uv \in H_d$'dir.

*Bir σ-cebir.* $1 \in H_d$ olduğundan $\mathcal{K}$ ailesi $X$'i ve kendi kümelerinin tümleyenlerini içerir. Birinci adım gereğince iki kümenin kesişimlerini içerir. $\mathcal{K}$'nin kümelerinin artan bir birleşimi $L^2$ içinde bir limittir, dolayısıyla $\mathcal{K}$ içindedir. Ayrıca $A \in \mathcal{K}$ için $1_{T^{-1}A} = U1_A \in H_d$'dir.

*Uzay.* $\mathcal{K}$'nin basit fonksiyonları $H_d$ içindedir, dolayısıyla $L^2(X, \mathcal{K}, \mu) \subseteq H_d$'dir. Karşıtı için sınırlı ve gerçek bir $u \in H_d$ almak yeter, çünkü $E$ yoğundur ve fonksiyonlarının eşleniklerini içerir. $u$'nun polinomları birinci adım gereğince $H_d$ içindedir. @thm:sw-weierstrass gereğince sürekli $\varphi$ için $\varphi(u)$ da öyledir. $1_{\{u > c\}}$ fonksiyonu böyle fonksiyonların sınırlı bir limitidir, dolayısıyla her $c$ için $\{ u > c \} \in \mathcal{K}$'dir.
:::

Demek ki $(X, \mathcal{K}, \mu, T)$ bir sistemdir ve birim dönüşüm, $(X, \mathcal{B}, \mu, T)$'den ona bir çarpan dönüşümüdür.

::: definition def:kpm-kronecker (Kronecker çarpanı)
$\mathcal{K}$, $1_A \in H_d$ olan $A \in \mathcal{B}$ kümelerinin σ-cebiri olmak üzere, $(X, \mathcal{K}, \mu, T)$ sistemine $(X, \mathcal{B}, \mu, T)$ sisteminin **Kronecker çarpanı** (Kronecker factor) denir.
:::

::: theorem thm:kpm-kronecker (Ayrık spektrumlu en büyük çarpan)
$(X, \mathcal{B}, \mu, T)$, tersinir olsun ya da olmasın, bir sistem olsun.

1. Kronecker çarpanının spektrumu ayrıktır. $\varphi$, $X$'ten ayrık spektrumlu bir $(Y, \mathcal{C}, \nu, S)$ sistemine bir çarpan dönüşümüyse her $C \in \mathcal{C}$ için $\varphi^{-1}(C) \in \mathcal{K}$'dir.
2. $T$ ergodik ve $L^2(\mu)$ ayrılabilir olsun ve $\theta$, @lem:kpm-map lemmasındaki, $G_\Lambda$'nın $R_a$ dönmesine çarpan dönüşümü olsun. O zaman $H_d = \{ F \circ \theta : F \in L^2(\nu) \}$'dir. Demek ki $\mathcal{K}$, sıfır ölçülü kümeler farkıyla, $B$, $G_\Lambda$'nın bir Borel kümesi olmak üzere $\theta^{-1}(B)$ kümelerinden oluşur.
3. $T$, ancak ve ancak her $A \in \mathcal{K}$ için $\mu(A)$, $0$ ya da $1$ ise zayıf karıştırıcıdır.
:::

::: proof
1. @lem:kpm-algebra gereğince özfonksiyonlar, $L^2(X, \mathcal{K}, \mu)$ içinde germeleri yoğun olan fonksiyonlardır. $g$, $S$'nin bir özfonksiyonuysa $g \circ \varphi$, $T$'nin bir özfonksiyonudur. $g \mapsto g \circ \varphi$ dönüşümü bir izometridir, dolayısıyla $L^2(\nu)$'yü $H_d$'nin içine götürür. Özel olarak $1_{\varphi^{-1}(C)} = 1_C \circ \varphi \in H_d$'dir.
2. $F \mapsto F \circ \theta$ dönüşümü bir izometridir ve $\chi_\lambda$'yı $g_\lambda$'ya gönderir. $\chi_\lambda$'ların germesi $C(G_\Lambda)$ içinde, dolayısıyla $L^2(\nu)$ içinde yoğundur ve $g_\lambda$'ların germesi $H_d$ içinde yoğundur. Hemen her yerde $1_A = F \circ \theta$ ise $A$, sıfır ölçülü bir küme farkıyla $\theta^{-1}(F^{-1}(1))$'dir.
3. @thm:wmx-eigenfunctions gereğince $T$, ancak ve ancak $H_d$ sabitlerden oluşuyorsa zayıf karıştırıcıdır.
:::

Demek ki ergodik standart bir sistemin Kronecker çarpanı, kompakt bir grubun bir dönmesidir.

::: proposition prop:kpm-splitting ($L^2$'nin iki parçası)
Her sistem ve her $f \in L^2(\mu)$ için aşağıdakiler denktir.

1. $f \in H_c$'dir.
2. $\sigma_f$ ölçüsünün atomu yoktur.
3. Her $g \in L^2(\mu)$ için yoğunlukta $\langle U^n f, g \rangle \to 0$ olur.
:::

İspat, @exr:kpm-splitting alıştırmasıdır.

::: example ex:kpm-skew (Bir çarpık çarpım)
$\alpha$ irrasyonel ve $\mathbb{T}^2$ üzerinde $F(x, y) = (x + \alpha, y + x)$ olsun. $e_{(k,l)}(x, y) = e^{2\pi i(kx + ly)}$ dalgaları $U e_{(k,l)} = e^{2\pi i k\alpha} \, e_{(k + l, l)}$ eşitliğini sağlar. $l = 0$ için bunlar özfonksiyonlardır. Şimdi $l \ne 0$ olsun. $n \in \mathbb{Z}$ için $(k + nl, l)$ dalga sayılarının hepsi birbirinden farklıdır, dolayısıyla $n \ne 0$ için $\langle U^n e_{(k,l)}, e_{(k,l)} \rangle = 0$'dır. Demek ki bu dalgaların spektral ölçüsü $m$'dir. $l \ne 0$ olan dalgaların kapalı germesi, $0 \le k < \lvert l \rvert$ olan $Z(e_{(k,l)})$ devirli alt uzaylarının bir toplamıdır. @prop:kpm-cyclic ve @lem:kpm-sums gereğince onun her fonksiyonunun spektral ölçüsünün yoğunluğu vardır. Demek ki @prop:kpm-splitting gereğince bu uzay $H_c$'dir ve $H_d$, $x$'in fonksiyonlarından oluşur. Kronecker çarpanı, $\theta(x, y) = x$ ile, $\alpha$ kadar dönmedir (@fig:kpm-kronecker). Maksimal spektral tip, $m + \sum_k 2^{-\lvert k \rvert} \delta_{k\alpha}$'nın sınıfıdır.
:::

::: figure fig:kpm-kronecker {fig=n16-kpm-kronecker width=0.95}
$\alpha = \sqrt2 - 1$ ile $F(x, y) = (x + \alpha, y + x)$ çarpık çarpımı. Solda: düşey bir şerit ve ilk iki görüntüsü. Sağda: $e^{2\pi i x}$'in (gerçek kısım) ve $e^{2\pi i y}$'nin korelasyonları.
:::

::: check chk:kpm-kronecker
1. Kedi dönüşümünün Kronecker çarpanını bulun.
2. İrrasyonel bir dönme ile kedi dönüşümünün çarpımının Kronecker çarpanı nedir?
3. $T$ birim dönüşüm olsun. $H_d$'yi ve $\mathcal{K}$'yi bulun.
:::
