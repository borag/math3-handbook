---
title: "Adjoint temsil"
source: content/G12-lie-groups/01-lie-groups-and-algebras/06-gliea-adjoint.md
source_hash: "d68484fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A9'da bir Lie cebirinin $\operatorname{ad} X = [X, \cdot\,]$ dönüşümü vardır (@prop:lalg-adjoint). Burada yeni olan, bunun ait olduğu grup dönüşümüdür. Bu dönüşüm, $G$'deki çarpımlar hakkındaki bir soruyu $\mathfrak{g}$ üzerinde doğrusal cebire çevirir.

$g \in G$ için $C_g(h) = ghg^{-1}$ olsun. Bu, $G$'nin bir otomorfizmasıdır ve $e$'yi sabit bırakır.

::: definition def:gliea-adjoint (Bir Lie grubunun adjoint temsili) {lean="none: Mathlib has the Lie algebra of a Lie group, but not the adjoint representation"}
$\operatorname{Ad}(g) = d(C_g)_e$ olan $\operatorname{Ad} \colon G \to GL(\mathfrak{g})$ dönüşümüne $G$ **Lie grubunun adjoint temsili** (adjoint representation of a Lie group) denir.
:::

Bir matris grubu için $C_g$ doğrusal bir dönüşümün kısıtlamasıdır, dolayısıyla $\operatorname{Ad}(g)X = gXg^{-1}$'dir.

::: example ex:gliea-ad-so3 (Dönmeler)
$R \in SO(3)$ ve $\mathbf{w} \in \mathbb{R}^3$ olsun. $R$ vektörel çarpımı koruduğundan, her $\mathbf{v}$ için $R\hat{\mathbf{w}}R^{-1}\mathbf{v} = R(\mathbf{w} \times R^{-1}\mathbf{v}) = (R\mathbf{w}) \times \mathbf{v}$'dir. Demek ki $\operatorname{Ad}(R)\hat{\mathbf{w}} = (R\mathbf{w})^\wedge$'dir. $\mathfrak{so}(3) = \mathbb{R}^3$ üzerinde $\operatorname{Ad}(R)$, $R$'nin kendisidir. $\hat{\mathbf{w}}$ bir eksen çevresindeki dönmeleri üretiyorsa $\operatorname{Ad}(R)\hat{\mathbf{w}}$, döndürülmüş eksen çevresindeki dönmeleri üretir (@fig:gliea-adjoint).
:::

::: figure fig:gliea-adjoint {fig=g12-gliea-adjoint width=1.0}
$SO(3)$'ün adjoint temsili. (a) $\mathbf{w}$ vektörü ve $\mathbf{w}$ çevresindeki dönmelerin noktaları üzerinde hareket ettirdiği bir çember. (b) Düşey eksen çevresindeki $70^\circ$'lik $R$ dönmesinden sonra aynısı. Vektör $R\mathbf{w}$'dir ve onun çevresindeki dönmeler $R \, e^{t\hat{\mathbf{w}}} R^{-1}$'dir.
:::

::: theorem thm:gliea-ad (Ad'nin türevi ad'dir) {lean="none: Mathlib has no adjoint representation of a Lie group"}
$G$ bir Lie grubu olsun.

1. $\operatorname{Ad} \colon G \to GL(\mathfrak{g})$, Lie gruplarının bir homomorfizmasıdır ve her $\operatorname{Ad}(g)$, $\mathfrak{g}$ Lie cebirinin bir otomorfizmasıdır.
2. $\operatorname{Ad}$'nin $e$'deki diferansiyeli $\operatorname{ad}$'dir. Bu, $X, Y \in \mathfrak{g}$ için şu demektir:
$$ \frac{d}{dt}\Big|_{t=0} \operatorname{Ad}(\exp tX) \, Y = [X, Y] . $$ {#eq:gliea-ad}
3. $g \in G$ ve $X \in \mathfrak{g}$ için
$$ \operatorname{Ad}(\exp X) = e^{\operatorname{ad} X} , \qquad g \, (\exp X) \, g^{-1} = \exp(\operatorname{Ad}(g)X) . $$ {#eq:gliea-ad-exp}
:::

::: proof
1. $C_{gh} = C_gC_h$ olduğundan zincir kuralı $\operatorname{Ad}(gh) = \operatorname{Ad}(g)\operatorname{Ad}(h)$ verir. $c(g, h) = ghg^{-1}$ dönüşümü $G \times G$ üzerinde pürüzsüzdür. @prop:tgt-global-differential gereğince global diferansiyeli pürüzsüzdür. Bunun $(g, e)$ üzerindeki $(0, X)$ vektöründeki değeri $\operatorname{Ad}(g)X$'tir. Demek ki $\operatorname{Ad}(g)X$, $g$'ye pürüzsüz biçimde bağlıdır. $C_g$'ye uygulanan @thm:lgp-homomorphism gereğince $\operatorname{Ad}(g)$ parantezleri korur.
2. @thm:lgp-exponential gereğince $X^L$'nin akışı $\theta_t(g) = g\exp(tX)$'tir. Demek ki $\theta_{-t}$, $\exp(-tX)$ ile sağ ötelemedir. $Y^L$ alanının $\exp(tX)$'teki değeri $d(L_{\exp tX})_eY$'dir. İki ötelemenin bileşkesi $h \mapsto \exp(tX) \, h \exp(-tX)$'tir. Dolayısıyla
$$ d(\theta_{-t})\big( Y^L_{\exp tX} \big) = d(C_{\exp tX})_eY = \operatorname{Ad}(\exp tX)Y . $$
$p = e$ için @prop:vff-lie-derivative gereğince, sol tarafın $t = 0$'daki türevi $[X^L, Y^L](e) = [X, Y]$'dir.
3. @thm:lgp-homomorphism teoreminin 1. maddesini $\operatorname{Ad}$ ve $C_g$ homomorfizmalarına uygulayın. $GL(\mathfrak{g})$'nin üstel dönüşümü matrislerin serisidir.
:::

Matrisler için 2. madde, $e^{tX}Ye^{-tX}$'in türevidir ve bu $XY - YX$'tir. $\mathfrak{z}(\mathfrak{g}) = \{ X : [X, Y] = 0 \text{, şu elemanların her biri için: } Y \}$, $\mathfrak{g}$'nin merkezi olsun.

::: corollary cor:gliea-center (Merkez ve Lie cebiri) {lean="none: the proof needs the adjoint representation of a Lie group, which Mathlib does not have"}
$G$ bağlantılı bir Lie grubu olsun.

1. $\ker \operatorname{Ad} = Z(G)$'dir. Demek ki $Z(G)$ kapalı gömülü bir altmanifolddur ve Lie cebiri $\mathfrak{z}(\mathfrak{g})$ olan bir Lie grubudur.
2. $G$, ancak ve ancak $\mathfrak{g}$ değişmeli ise değişmelidir.
:::

::: proof
$g \in Z(G)$ ise $C_g$ birim dönüşümdür ve $\operatorname{Ad}(g) = I$'dır. Tersine, $\operatorname{Ad}(g) = I$ olsun. O zaman $C_g$ ile $G$'nin birim dönüşümü, $e$'deki diferansiyelleri aynı olan homomorfizmalardır. $G$ bağlantılı olduğundan @thm:lgp-homomorphism gereğince eşittirler ve $g \in Z(G)$'dir. $\operatorname{ad}$'nin çekirdeği $\mathfrak{z}(\mathfrak{g})$ olduğundan, 1. maddenin geri kalanı $\operatorname{Ad}$ için @prop:gliea-constant-rank önermesidir.

$G$ değişmeli ise 1. madde gereğince $\mathfrak{z}(\mathfrak{g}) = \mathfrak{g}$'dir. $\mathfrak{g}$ değişmeli ise $Z(G)$'nin boyutu $G$'ninkidir, dolayısıyla $Z(G)$ açık bir alt gruptur. @prop:gliea-components önermesinin 2. maddesi gereğince bu alt grup $G$'dir.
:::

::: pitfall pit:gliea-ad-not-connected
Bağlantılılık olmadan iki madde de bozulur. Her sonlu grubun Lie cebiri, değişmeli olan $0$'dır ve o zaman $\ker \operatorname{Ad}$ grubun tümüdür. $O(2)$'de $\operatorname{Ad}$'nin çekirdeği $SO(2)$, merkez ise $\{I, -I\}$'dır (@exr:gliea-ker-ad).
:::

::: example ex:gliea-ad-affine ($ax + b$ dönüşümleri)
$xv_1 + yv_2$ için, yani birinci satırı $(x, y)$ ve ikinci satırı $0$ olan matris için $(x, y)$ yazın. O zaman
$$ \begin{pmatrix} a & b \\ 0 & 1 \end{pmatrix} \begin{pmatrix} x & y \\ 0 & 0 \end{pmatrix} \begin{pmatrix} a^{-1} & -a^{-1}b \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} x & ay - bx \\ 0 & 0 \end{pmatrix} . $$
Demek ki $\operatorname{Ad}(a, b)(x, y) = (x, ay - bx)$'tir. $\operatorname{Ad}$'nin çekirdeği $\{e\}$'dir, merkez de öyledir. $\operatorname{Ad}(a, b)$'nin özdeğerleri $1$ ve $a$'dır. Demek ki $\operatorname{Ad}$'nin $1$'den farklı determinantları vardır ve Bölüm 5 bunun gruptaki yüzölçümleri için ne anlama geldiğini gösterir.
:::

::: check chk:gliea-adjoint
1. $\operatorname{ad}(x, y)(x', y') = (0, xy' - yx')$ eşitliğini @ex:gliea-ad-affine örneğinden türetin.
2. $X \in \mathfrak{g}$ ve $g = \exp X$ olsun. $\operatorname{Ad}(g)X = X$ olduğunu gösterin.
3. $SU(2)$ grubu $\mathfrak{su}(2)$ üzerinde $\operatorname{Ad}$ ile etki eder. Çekirdek nedir?
:::
