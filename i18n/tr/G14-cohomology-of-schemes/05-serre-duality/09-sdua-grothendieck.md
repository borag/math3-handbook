---
title: "Bir morfizma için dualite"
source: content/G14-cohomology-of-schemes/05-serre-duality/09-sdua-grothendieck.md
source_hash: "ab96ef89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Aileler için aynı kalan şey

Dualleyici demet, bir cisim üzerindeki bir şemaya aittir. Ailelerde cismin yerini bir $S$ şeması, $X \to \operatorname{Spec} k$'nin yerini de has bir $f : X \to S$ morfizması alır. Genel teoremi, **Grothendieck dualitesi** (Grothendieck duality) teoremini, ispatsız ifade ederiz. Bu teorem türetilmiş kategorilerde yaşar. Bir $X$ şeması için $D_{qc}(X)$, kohomoloji demetleri kuazi koherent olan $\mathcal{O}_X$-modül komplekslerinin, kuazi izomorfizmaların tersinir kılındığı kategorisi olsun. $+$ ya da $-$ üssü, kohomolojinin bütün yeterince düşük ya da bütün yeterince yüksek derecelerde $0$ olduğunu belirtir. $R$ ve $L$ harfleri türetilmiş funktörleri gösterir.

::: theorem thm:sdua-grothendieck (Grothendieck dualitesi, ispatsız) {lean="none: not in Mathlib at the pinned version"}
$S$ bir Noether şeması, $X$ ve $Y$, $S$ üzerinde sonlu tipli ayrılmış şemalar ve $f : X \to Y$, $S$ üzerinde has bir morfizma olsun.

1. $Rf_\ast : D_{qc}(X) \to D_{qc}(Y)$ funktörünün bir sağ eşleniği vardır. $D^+_{qc}(Y)$ üzerinde onu $f^!$ ile gösteririz.
2. Kohomoloji demetleri koherent olan $\mathcal{K} \in D^-_{qc}(X)$ ve $\mathcal{M} \in D^+_{qc}(Y)$ için bir $Rf_\ast R\mathcal{H}om(\mathcal{K}, f^!\mathcal{M}) \cong R\mathcal{H}om(Rf_\ast\mathcal{K}, \mathcal{M})$ izomorfizması vardır.
3. $f$ sonlu ise $f_\ast f^!\mathcal{M} = R\mathcal{H}om(f_\ast\mathcal{O}_X, \mathcal{M})$'dir. $f$, göreli boyutu $d$ olan pürüzsüz bir morfizma ise $f^!\mathcal{M} \cong f^\ast\mathcal{M} \otimes \omega_{X/Y}[d]$'dir; burada $[d]$, bir kompleksi $d$ yer sola kaydırır.
:::

Teorem Grothendieck'indir. Yukarıdaki biçim Stacks Project'tedir [@stacksproject2026]: 1. madde için Tag 0A9E, ötekiler için Tag 0AU3.

$Y = \operatorname{Spec} k$ ve $\mathcal{M} = k$ için $f^!k$ kompleksi dualleyici demetin yerini alır. $X$ Cohen-Macaulay ve bütün bileşenlerinin boyutu $n$ ise bu kompleks $\omega^\circ_X[n]$'dir ve 2. madde @thm:sdua-duality teoremidir. Kısım 5.1'deki iki düzlem için iki kohomoloji demeti vardır: $-2$ derecesinde $\omega_{Y_1} \oplus \omega_{Y_2}$ ve $-1$ derecesinde $k(P)$. Bunlar @eq:sdua-planes-omega eşitliklerindeki iki demettir. Demek ki komplekslerle her projektif şemanın bütün derecelerde bir dualitesi vardır. Sonlu $f$ için 3. madde, bu kez bütün derecelerde, @prop:sdua-finite önermesidir.

Bu cilt yalnızca ispatladığını kullanır. Sonraki bölümler, bir cisim üzerindeki pürüzsüz projektif eğriler ve yüzeyler için dualite teoremini, rezidülerle verilen izi ve @prop:sdua-finite önermesini kullanır.

::: check chk:sdua-grothendieck

1. $f : X \to \operatorname{Spec} k$, göreli boyutu $n$ olan pürüzsüz ve projektif bir morfizma olsun. 2. maddede $\mathcal{K} = \mathcal{E}$'yi yerel serbest alın ve @cor:sdua-smooth sonucunun dualitesini okuyun.
2. $X \subseteq P = \mathbb{P}^N_k$, boyutu $n$ ve içermesi $i$ olan bir kapalı alt şema olsun. $(gi)^!k$'nin kohomoloji demetlerini bulmak için $g : P \to \operatorname{Spec} k$ ile $(gi)^! = i^!g^!$'yi kullanın.
:::
