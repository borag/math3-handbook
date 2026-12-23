---
title: "Küresel uzay formları"
source: content/G8-riemannian-geometry/10-space-forms/04-scc-spherical.md
source_hash: "3cd6c146"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eğriliği $1$ olan bir uzay formuna **küresel uzay formu** (spherical space form) denir. @thm:scc-killing-hopf gereğince bu, $S^n$ üzerinde serbest etki eden sonlu bir $\Gamma \subset O(n+1)$ grubuyla $S^n/\Gamma$'dır. Tersine, sonlu bir grubun serbest bir etkisi bir örtü uzayı etkisidir (@lem:covr-finite-free). Bir $g$ matrisinin küre üzerinde ancak ve ancak $1$ özdeğeri varsa bir sabit noktası vardır. Demek ki hiçbir $g \ne 1$'in $1$ özdeğerinin olmadığı sonlu ortogonal matris gruplarını arıyoruz. İzdüşümün $|\Gamma|$ yaprağı vardır, dolayısıyla $\mathrm{vol}(S^n/\Gamma) = \mathrm{vol}(S^n)/|\Gamma|$'dır.

::: theorem thm:scc-even (Boyutun çift sayı olması)
$n$ çift sayı ise boyutu $n$ olan küresel uzay formları $S^n$ ve $\mathbb{R}P^n$'dir.
:::

::: proof
$A \in SO(n+1)$ olsun. $A A^{T} = 1$ ve $n + 1$ tek sayı olduğundan
$$ \det(A - 1) = \det A \cdot \det(1 - A^{T}) = \det(1 - A) = (-1)^{n+1}\det(A - 1) = -\det(A - 1) . $$
Dolayısıyla $\det(A - 1) = 0$'dır ve $A$'nın $1$ özdeğeri vardır. Demek ki $\Gamma$'nın $SO(n+1)$'deki biricik elemanı $1$'dir. $g \in \Gamma$ için $\det g^2 = 1$'dir, dolayısıyla $g^2 = 1$'dir. O zaman $g$, özdeğerleri $\pm 1$ olmak üzere köşegenleştirilebilirdir. $g \ne 1$ için $1$ özdeğerine izin yoktur, dolayısıyla $g = -1$'dir. Böylece $\Gamma$, $\{1\}$ ya da $\{1, -1\}$'dir.
:::

Bu, yalnızca $K > 0$ gerektiren ve grubu veren, ama metriği vermeyen Synge teoremiyle (@cor:svar-even) uyuşur. Boyut tek sayı ise birçok grup vardır. İki olgu onları kısıtlar.

::: theorem thm:scc-cyclic (Değişmeli alt gruplar)
$\Gamma \subset O(n+1)$, $n \ge 1$ olan $S^n$ üzerinde serbest etki eden sonlu bir grup olsun. O zaman $\Gamma$'nın her değişmeli alt grubu devirlidir. $\Gamma$'nın mertebesi $2$ olan bir elemanı varsa bu $-1$'dir ve başkası yoktur.
:::

::: proof
$H \subseteq \Gamma$ değişmeli olsun. $H$'nin matrisleri birbiriyle değişmelidir ve her biri $\mathbb{C}^{n+1}$ üzerinde üniterdir. Demek ki $hv = \chi(h)v$ olan ortak bir $v \in \mathbb{C}^{n+1}$, $v \ne 0$ özvektörleri vardır. Burada $\chi \colon H \to \mathbb{C}^*$ bir homomorfizmadır. $\chi(h) = 1$ olsun. O zaman $hv = v$'dir ve $h$ gerçek olduğundan $\operatorname{Re} v$'yi ve $\operatorname{Im} v$'yi sabit bırakır. Bunlardan biri $0$ değildir, dolayısıyla $h$'nin $1$ özdeğeri vardır ve $h = 1$'dir. Demek ki $\chi$ birebirdir ve $H$, $\mathbb{C}^*$'ın sonlu bir alt grubuna izomorftur. $m$ elemanı varsa bunlar $z^m = 1$'in $m$ köküdür ve devirli bir grup oluştururlar.

Mertebesi $2$ olan bir $g$ elemanının özdeğerleri $\pm 1$'dir ve $1$'e izin yoktur. Demek ki $g = -1$'dir.
:::

::: example ex:scc-excluded (Ortaya çıkamayan gruplar)
$\mathbb{Z}/3 \times \mathbb{Z}/3$ değişmelidir ve devirli değildir. Demek ki, boyutu ne olursa olsun, hiçbir küre üzerinde serbest olarak ve izometrilerle etki etmez. $S_3$ simetrik grubunun bütün değişmeli alt grupları devirlidir. Ama mertebesi $2$ olan üç elemanı vardır, dolayısıyla o da ortaya çıkamaz. Birim kuaterniyonların $Q_8 = \{\pm 1, \pm i, \pm j, \pm k\}$ grubu iki testi de geçer ve $S^3$ üzerinde çarpmayla serbest etki eder.
:::

::: check chk:scc-spherical
1. $K = 1$ olan ve boyutu $4$ olan hangi manifoldlar tam ve yönlendirilebilirdir?
2. $\mathbb{R}^4$'ün, $x_1$, $x_2$ düzleminde $90°$'lik ve $x_3$, $x_4$ düzleminde $180°$'lik dönmesinin $1$ özdeğeri yoktur. Ürettiği grup $S^3$ üzerinde serbest etki eder mi?
3. Mertebesi $4$ olan ve mertebesi $2$ olan üç elemanı bulunan bir grup, bir küresel uzay formunun temel grubu olabilir mi?
:::
