---
title: "Kanonik dönüşümler için testler"
source: content/C8-classical-mechanics/08-canonical-transformations/04-cano-tests.md
source_hash: "356b011e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bir özellik için üç dilimiz var: formlar, parantezler ve matrisler. Bu kısım bunların uyuştuğunu gösterir, sonra da kanonik dönüşümlerin iki büyük ailesini bulur.

## Üç test

::: theorem thm:cano-characterization (Kanonik dönüşümler için testler) {lean="none: math3-lean proves this for symplectic manifolds that are open sets of vector spaces, not yet for all symplectic manifolds"}
$\Phi \colon N \to \bar{N}$, aynı $2n$ boyutlu simplektik manifoldlar arasında pürüzsüz bir dönüşüm olsun. O zaman $\Phi$, ancak ve ancak bütün parantezleri koruyorsa kanoniktir:
$$ \{f \circ \Phi, g \circ \Phi\} = \{f, g\} \circ \Phi \qquad \text{her pürüzsüz } f, g \text{ için; tanım kümesi: } \bar{N} . $$ {#eq:cano-keeps-brackets}
$N$ ve $\bar{N}$, kotanjant demetler gibi, kanonik koordinatlarla örtülmüş olsun. $\Phi$'nin böyle koordinatlardaki kısmi türevlerinin matrisi için $D$, $\Phi$'nin bileşenleri için $(Q^1, \dots, Q^n, P_1, \dots, P_n)$ yazın. O zaman aşağıdakilerin her biri de, bütün noktalarda ve bir örtünün koordinatları için, buna denktir:

1. $D^{\mathsf T}JD = J$;
2. $DJD^{\mathsf T} = J$;
3. bütün $i, j$ için $\{Q^i, Q^j\} = 0$, $\{P_i, P_j\} = 0$ ve $\{Q^i, P_j\} = \delta^i_j$.
:::

Bunu @exr:cano-characterization alıştırmasında ispatlarsınız. Elle çalışmak için olan üçüncü testtir. $n = 1$ için bu, tek bir $\{Q, P\} = 1$ denklemidir. Örneğin $p > 0$ üzerinde $Q = \sqrt{2p}\,\sin q$ ve $P = \sqrt{2p}\,\cos q$ için
$$ \{Q, P\} = \sqrt{2p}\cos q \cdot \frac{\cos q}{\sqrt{2p}} + \frac{\sin q}{\sqrt{2p}} \cdot \sqrt{2p}\sin q = 1 . $$
Bu, @ex:cano-polar örneğindeki dönüşümün başka harflerle yazılmış hâlidir.

Teorem böyle bir dönüşümün birebir olduğunu söylemez; örnek yine @ex:cano-polar örneğidir. $D$'nin tersinir olduğunu söyler, dolayısıyla ters dönüşüm her noktanın yakınında vardır ve o da kanoniktir.

## Hamilton akışları

@thm:dfm-hamiltonian-flow gereğince $X_H$'nin $\theta_t$ akışı $\theta_t^*\omega = \omega$'yı sağlar. Demek ki her $\theta_t$, çözümü $t$ anına kadar yaşayan noktaların açık kümesinden görüntüsü üzerine kanonik bir difeomorfizmadır. $X_H$ tamsa bu küme $N$'nin tümüdür. Değilse daha küçük, bazı $t$'ler için de boş olabilir.

Demek ki hareketin kendisi bir kanonik dönüşümler ailesidir. @ex:cano-shears örneğinin kaymaları, $U(q)$ ve $T(p)$'nin $a$ anında alınan akışlarıdır. $M_3$'ün akışı, $\mathbf{q}$ ve $\mathbf{p}$'nin birlikte üçüncü eksen etrafındaki dönmesidir, çünkü @eq:cano-angular gereğince değişim hızları $\{q^1, M_3\} = -q^2$, $\{q^2, M_3\} = q^1$, $\{q^3, M_3\} = 0$'dır ve $\mathbf{p}$ için de aynıdır.

Bazı kanonik dönüşümler akış dönüşümü değildir. $P = \operatorname{diag}(-2, -\frac12)$ ile $z \mapsto Pz$ dönüşümü kanoniktir. Onun, düzlemde bir $H$'nin akışı için $\theta_1$ olduğunu varsayalım. O zaman $\theta_1$ bütün $\theta_t$'lerle değişmelidir, dolayısıyla $\theta_t(0)$, $\theta_1$'in bir sabit noktasıdır. Biricik sabit nokta $0$'dır, dolayısıyla $0$ durgun bir noktadır. O zaman, @thm:dep-differentiable gereğince, doğrusallaştırılmış alanın $B$ matrisi için $P = e^B$'dir. Demek ki $P$, gerçek $e^{B/2}$ matrisinin karesidir; bu matris $P$ ile değişmelidir ve bu nedenle köşegendir. Ama $-2$ bir gerçek sayının karesi değildir.

## Konfigürasyon uzayının dönüşümlerinin yükseltmeleri

$q$ koordinatlarının bir değişimi momentumları da değiştirir. Nasıl değiştirdiğini @eq:tgt-covector-change kovektör kuralı söyler.

::: definition def:cano-cotangent-lift (Kotanjant yükseltme) {lean="none: math3-lean has this definition for a configuration space that is an open set of a vector space, not yet for every manifold"}
$h \colon Q \to \bar{Q}$ bir difeomorfizma olsun. Onun **kotanjant yükseltme**si (cotangent lift), şöyle tanımlanan $\hat{h} \colon T^*Q \to T^*\bar{Q}$ dönüşümüdür:
$$ \hat{h}(q, p) = \bigl( h(q), \; p \circ (dh_q)^{-1} \bigr) . $$ {#eq:cano-lift}
:::

Koordinatlarda yeni momentum $\bigl( Dh(q)^{-1} \bigr)^{\mathsf T}p$'dir. Ters gereklidir, çünkü $q$'daki bir kovektör $h(q)$'daki vektörlere etki etmelidir. Demek ki $h$ en azından bir yerel difeomorfizma olmalıdır.

::: proposition prop:cano-cotangent-lift (Yükseltmeler kanoniktir) {lean="none: math3-lean proves this for a configuration space that is an open set of a vector space, not yet for every manifold"}
$\hat{h}$ kotanjant yükseltmesi bir difeomorfizmadır. Totolojik 1-formu korur, yani $\hat{h}^*\bar\lambda = \lambda$'dır, dolayısıyla kanoniktir. Üstelik $\widehat{h_1 \circ h_2} = \hat{h}_1 \circ \hat{h}_2$'dir.
:::

::: proof
Koordinat formülü $\hat{h}$'nin pürüzsüz olduğunu gösterir. Bileşkeler için kural zincir kuralından çıkar ve $h^{-1}$'in yükseltmesinin $\hat{h}$'nin tersi olduğunu gösterir. $\pi$ ve $\bar\pi$ izdüşümler olsun. O zaman $\bar\pi \circ \hat{h} = h \circ \pi$'dir. $\xi = (q, p) \in T^*Q$ ve $v \in T_\xi(T^*Q)$ için @def:dfm-tautological-form şunu verir:
$$ (\hat{h}^*\bar\lambda)_\xi(v) = \bar\lambda_{\hat{h}(\xi)}(d\hat{h}\,v) = p\bigl( (dh_q)^{-1}\,d\bar\pi\,d\hat{h}\,v \bigr) = p\bigl( (dh_q)^{-1}\,dh_q\,d\pi\,v \bigr) = p(d\pi\,v) = \lambda_\xi(v) . $$
$\omega = -d\lambda$ ve @thm:dfm-pullback-d ile $\hat{h}^*\bar\omega = \omega$ elde ederiz.
:::

@fig:cano-cotangent-lift, $h(q) = q + \frac12\sin q$ çember dönüşümünün yükseltmesini, yani $\hat{h}(q, p) = \bigl( h(q), p/(1 + \frac12\cos q) \bigr)$'yu gösteriyor. $h$'nin çemberi uzattığı yerde momentumlar küçülür ve alanlar aynı kalır.

::: figure fig:cano-cotangent-lift {fig=c8-cano-cotangent-lift width=1.0}
Bir çember dönüşümü ve onun, $q = \pm\pi$'de kesilip açılmış $T^*S^1$ silindirine yükseltmesi. (a) $h(q) = q + \frac12\sin q$'nun grafiği. (b) Aynı genişlikte on iki hücresiyle $0 \le p \le 1$ bandı. (c) Bandın görüntüsü. $h$'nin uzattığı yerde daha alçak, $h$'nin noktaları sıkıştırdığı yerde daha yüksektir. Her hücre $\pi/6$ olan alanını korur.
:::

$U'$ özdeş olarak $0$ olmamak üzere $(q, p) \mapsto (q, p - U'(q))$ darbesi kanoniktir, ama bir yükseltme değildir, çünkü birim dönüşümün üzerindeki bir yükseltme birim dönüşümdür.

## Simetriler ve fonksiyonları

Bir $G$ Lie grubu $Q$ üzerinde soldan pürüzsüz etki etsin ve $\mathfrak{g}$ onun Lie cebiri olsun. $\xi \in \mathfrak{g}$ için $\xi_Q$, @eq:lgp-generator içindeki, $Q$ üzerindeki üreteç olsun. $q \mapsto g \cdot q$ dönüşümlerinin yükseltmeleri, $G$'nin $T^*Q$ üzerinde bir etkisini oluşturur.

::: proposition prop:cano-momentum-map (Momentum dönüşümü) {lean="none: math3-lean proves this for a configuration space that is an open set of a vector space, not yet for every manifold"}
$\xi \in \mathfrak{g}$ için $M_\xi$ şöyle tanımlansın:
$$ M_\xi(q, p) = \langle p, \xi_Q(q) \rangle . $$ {#eq:cano-momentum-map}
O zaman:

1. yükseltilmiş etkinin üreteci $X_{M_\xi}$ Hamilton alanıdır;
2. $\xi, \eta \in \mathfrak{g}$ için $\{M_\xi, M_\eta\} = M_{[\xi, \eta]}$'dır;
3. $T^*Q$ üzerindeki bir $H$ fonksiyonu yükseltilmiş etki altında değişmezse her $M_\xi$, $X_H$'nin bir ilk integralidir.
:::

::: proof
1. $Y$, $\xi$ için yükseltilmiş etkinin üreteci olsun. Akışı yükseltmelerden oluşur, dolayısıyla $\lambda$'yı korur ve $\mathcal{L}_Y\lambda = 0$'dır. @thm:dfm-cartan gereğince $0 = d(\lambda(Y)) + i_Yd\lambda$'dır, dolayısıyla $i_Y\omega = d(\lambda(Y))$'dir. $d\pi(Y) = \xi_Q$ olduğundan $\lambda(Y) = \langle p, \xi_Q(q) \rangle = M_\xi$'dir.

2. $Q$ üzerindeki bir $X$ alanı için $\langle p, X \rangle = \sum p_iX^i(q)$ yazın. @eq:cano-bracket-coordinates gereğince
$$ \{\langle p, X \rangle, \langle p, Y \rangle\} = \sum_{i, j}p_i\Bigl( \frac{\partial X^i}{\partial q^j}Y^j - \frac{\partial Y^i}{\partial q^j}X^j \Bigr) = -\langle p, [X, Y] \rangle . $$ {#eq:cano-linear-functions}
Sabit tutulan $q$ için $g \mapsto g \cdot q$ dönüşümü, $\xi$'nin sağ değişmez alanını $\xi_Q$'ya taşır, çünkü $\exp(t\xi)g \cdot q = \exp(t\xi) \cdot (g \cdot q)$'dur. @exr:lgp-right-invariant ve @thm:vff-bracket-jacobi teoreminin 4. maddesi gereğince $[\xi_Q, \eta_Q] = -[\xi, \eta]_Q$'dur. İki işaret birbirini götürür.

3. $H$, $X_{M_\xi}$'nin akışı boyunca sabittir. Demek ki $\{H, M_\xi\} = 0$'dır ve @prop:cano-first-integral uygulanır.
:::

$M_\xi$ fonksiyonları birlikte, şimdi $T^*Q$ üzerinde, @def:symn-momentum-map tanımının momentum dönüşümüdür: orada $p$, $\partial L/\partial v$'dir. 3\. madde, parantezlerin diliyle @thm:symn-noether teoremidir. $\mathbb{R}^3$ üzerinde $G = SO(3)$ ve bir dönmenin $\mathbf{a}$ vektörü için üreteç $\mathbf{a} \times \mathbf{q}$'dur. Demek ki $M_{\mathbf{a}} = \mathbf{p} \cdot (\mathbf{a} \times \mathbf{q}) = \mathbf{a} \cdot \mathbf{M}$'dir ve 2. madde, @prop:lgp-so3-cross ile, şöyle okunur:
$$ \{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{M}\} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{M} . $$ {#eq:cano-rotation-brackets}
Bu, yine @prop:cano-angular-brackets önermesidir.

::: check chk:cano-tests
1. $(q, p) \mapsto (q + p^2, p)$ kanonik midir? $(q, p) \mapsto (qp, p)$, $p > 0$ üzerinde kanonik midir?
2. $q > 0$ üzerinde $h(q) = q^3$'ün kotanjant yükseltmesini bulun. $h$'nin $\mathbb{R}$'nin tümü üzerinde neden yükseltmesi yoktur?
3. $\mathbb{R}^3$'ün $\mathbf{q} \mapsto \mathbf{q} + s\mathbf{a}$ ötelemeleri ve $\mathbf{q} \mapsto e^s\mathbf{q}$ ölçeklemeleri için $M_\xi$'yi bulun.
:::
