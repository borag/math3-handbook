---
title: "Alıştırmalar"
source: content/A8-representations-of-finite-groups/01-representations-modules/exercises.md
source_hash: "f46e0b12"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rgal-cyclic-shift {level=1}
$C_4 = \langle g \rangle$, $\mathbb{C}^4$ üzerinde $ge_i = e_{i+1}$ devirli kaydırmasıyla etki etsin; burada $0, 1, 2, 3$ indisleri $4$ modülünde okunur.

1. $g$, $g^2$ ve $g^3$'ün matrislerini ve izlerini yazın.
2. $\lambda^4 = 1$ olan $\lambda$ için $u_\lambda = \sum_i \lambda^{-i}e_i$ vektörünün $gu_\lambda = \lambda u_\lambda$ eşitliğini sağladığını gösterin.
3. $\mathbb{C}^4$'ün, derecesi $1$ olan dört alt temsilin direkt toplamı olduğunu sonuçlandırın.
:::

::: exercise exr:rgal-determinant {level=1}
$\rho$, $G$'nin bir temsili olsun. $g \mapsto \det\rho(g)$'nin bir doğrusal karakter olduğunu gösterin. Üçgenin düzlemi için ve $S_n$'nin $k^n$ üzerindeki permütasyon temsili için onu bulun.
:::

::: exercise exr:rgal-regular-c3 {level=1}
$C_3 = \{1, g, g^2\}$'nin düzenli temsilinin üç matrisini $1, g, g^2$ tabanında yazın. Bu temsilin, $C_3$'ün $\{1, 2, 3\}$ üzerinde $g \mapsto (1\ 2\ 3)$ ile verilen permütasyon temsiline denk olduğunu gösterin.
:::

::: exercise exr:rgal-q8-check {level=1}
$I_i$, $J$ ve $K$, $i$, $j$ ve $k$'nin @sec:rgal-examples kısmındaki matrisleri olsun.

1. $I_i^2 = J^2 = K^2 = -I$, $I_iJ = K$ ve $JI_i = -K$ olduğunu kontrol edin.
2. $\pm I, \pm I_i, \pm J, \pm K$'nin birbirinden farklı sekiz matris olduğunu ve $Q_8$'den giden dönüşümün sadık bir temsil olduğunu gösterin.
3. Bu temsilin $\mathbb{C}$ üzerinde indirgenemez olduğunu gösterin.
:::

::: exercise exr:rgal-kernel-image {level=2}
$f: V \to W$ bir örgüleyen dönüşüm ve $U$, $V$'nin bir alt temsili olsun.

1. $g(v + U) = \rho(g)v + U$'nun $V/U$ üzerinde iyi tanımlı bir temsil olduğunu gösterin.
2. $f$'nin bir $V/\ker f \cong \operatorname{im} f$ denkliği verdiğini gösterin.
3. $V$ ve $W$ indirgenemez ise $f$'nin $0$ ya da bir denklik olduğunu, modüller dilini kullanmadan gösterin.
:::

::: exercise exr:rgal-dual-tensor-hom {level=2}
$V$ ve $W$'nin dereceleri sırasıyla $n$ ve $m$ olsun.

1. $g$'nin $\operatorname{Hom}(V, W)$ üzerindeki izinin $\operatorname{tr}\sigma(g) \cdot \operatorname{tr}\rho(g^{-1})$ olduğunu gösterin. İpucu: matrislerin $E_{ij}$ tabanını kullanın.
2. $V^{*} \otimes V$'nin, @prop:rgal-dual-tensor-hom önermesindeki $\Phi$'nin birim dönüşüme gönderdiği elemanını bulun ve bu elemanın değişmez olduğunu gösterin.
:::

::: exercise exr:rgal-linear-d4-q8 {level=2}
@prop:rgal-linear-abelianization önermesini kullanarak $D_4$'ün ve $Q_8$'in $\mathbb{C}$ üzerindeki bütün doğrusal karakterlerini bulun. $D_4' = \{1, r^2\}$ ve $Q_8' = \{\pm 1\}$ olduğunu ve her iki grubun da dört doğrusal karakteri olduğunu gösterin.
:::

::: exercise exr:rgal-standard-s4 {level=2}
$S_4$'ün $V_0$ standart temsilinin $\mathbb{C}$ üzerinde indirgenemez olduğunu gösterin. İpucu: $w_i \ne w_j$ olan bir $w \in V_0$ için $w - (i\ j)w$'yi hesaplayın. Argüman $S_n$ için işler mi?
:::

::: exercise exr:rgal-tensor-square {level=2}
$V$, $1 + 1 \ne 0$ olan bir cisim üzerinde bir temsil olsun.

1. Temsiller olarak $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$ olduğunu gösterin.
2. $g$'nin $\mathrm{Sym}$ üzerindeki izinin $\tfrac{1}{2}(\operatorname{tr}\rho(g)^2 + \operatorname{tr}\rho(g^2))$ olduğunu gösterin ve $\mathrm{Alt}$ üzerindeki izi bulun.
3. Üçgenin düzlemi için @sec:rgal-constructions kısmındaki izleri kontrol edin.
:::

::: exercise exr:rgal-lift-s4 {level=2}
$N$, $G$'nin bir normal alt grubu olsun.

1. Yükseltmenin, $G/N$'nin temsillerinden $G$'nin çekirdeği $N$'yi içeren temsillerine birebir örten bir dönüşüm olduğunu ve indirgenemezliği koruduğunu gösterin.
2. $V$, üçgenin düzleminin $S_4 \to S_3$ ile $S_4$'e yükseltmesi olsun. $V$'nin $(1\ 2)$, $(1\ 2\ 3)$, $(1\ 2)(3\ 4)$ ve $(1\ 2\ 3\ 4)$'teki izini bulun. $V$ sadık mıdır?
:::

::: exercise exr:rgal-cube-diagonals {level=2 compute=true}
Küpün $24$ dönmesini $(x, y, z) \mapsto (-y, x, z)$ çeyrek dönüşünden ve $(x, y, z) \mapsto (z, x, y)$ üçte birlik dönüşünden kuran bir program yazın. Her dönme için $d_1, \dots, d_4$ köşegenleri üzerindeki etkisinin $4 \times 4$ permütasyon matrisini yazın. Bu matrislerin bir temsil oluşturduğunu @alg:rgal-check-rep ile kontrol edin, birbirinden farklı olduklarını kontrol edin ve izleri sayın.
:::

::: exercise exr:rgal-lean-inverse {level=2 lean=true}
Mathlib bir temsil için `Representation k G V` yazar; bu, `G`'den `V`'nin doğrusal dönüşümlerine bir monoit homomorfizmasıdır. $\rho(g^{-1})\rho(g) = 1$ eşitliğini `map_mul`, `inv_mul_cancel` ve `map_one` ile ispatlayın.

```lean
import Mathlib

example {k G V : Type*} [CommRing k] [Group G] [AddCommGroup V] [Module k V]
    (ρ : Representation k G V) (g : G) : ρ g⁻¹ * ρ g = 1 := by
  sorry
```
:::

::: lean exr:rgal-lean-inverse
:::

::: exercise exr:rgal-abelian-closed {level=3}
$k$, karakteristiği herhangi bir sayı olabilen cebirsel kapalı bir cisim olsun.

1. Sonlu boyutlu bir $V \ne 0$ uzayının birbiriyle değişmeli olan doğrusal dönüşümlerinin ortak bir özvektörü olduğunu $\dim V$ üzerinde tümevarımla gösterin.
2. Sonlu bir değişmeli grubun $k$ üzerindeki her indirgenemez temsilinin derecesinin $1$ olduğunu sonuçlandırın.
3. $g \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$'in, $C_3$'ün $\mathbb{F}_2$ üzerinde derecesi $2$ olan indirgenemez bir temsili olduğunu gösterin.
:::

::: exercise exr:rgal-p-group {level=3}
$G$ bir $p$-grubu ve $k$, karakteristiği $p$ olan bir cisim olsun. $V \ne 0$, $G$'nin $k$ üzerinde bir temsili olsun.

1. $v \ne 0$ olsun ve $W$, $gv$ vektörlerinin $\mathbb{F}_p$ üzerinde gerdiği uzay olsun. $W$'nin, $G$'nin permüte ettiği sonlu bir küme olduğunu gösterin.
2. A3, @prop:act-fixed-points-mod-p önermesini kullanarak $V^G \ne 0$ olduğunu gösterin.
3. $G$'nin $k$ üzerindeki tek indirgenemez temsilinin aşikâr temsil olduğunu sonuçlandırın.
:::

::: exercise exr:rgal-faithful-cyclic {level=3}
$\mathbb{C}$ üzerinde sadık bir indirgenemez temsili olan sonlu bir değişmeli grubun devirli olduğunu gösterin. Hangi devirli grupların böyle bir temsili vardır?
:::

::: exercise exr:rgal-klein-f2 {level=3}
$C_2 \times C_2 = \langle a, b \rangle$ olsun ve bu grubun $\mathbb{F}_2$ üzerinde derecesi $2$ olan temsillerini ele alın.

1. $\mathrm{GL}_2(\mathbb{F}_2)$'nin $t^2 = I$ olan $t \ne I$ elemanlarının $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$, $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ matrisleri olduğunu ve bunların hiçbir ikisinin birbiriyle değişmeli olmadığını gösterin.
2. $10$ tane $C_2 \times C_2 \to \mathrm{GL}_2(\mathbb{F}_2)$ homomorfizması olduğunu sonuçlandırın.
3. Aşikâr olmayan $9$ homomorfizmanın her birinin tam olarak bir doğruyu koruduğunu, bu doğrunun değişmez tümleyeni olmadığını ve bu homomorfizmaların denklik farkıyla $3$ sınıfa ayrıldığını gösterin.
:::

::: exercise exr:rgal-schur1905 {level=4 source=schur1905}
Schur lemmasını matrisler için ifade etti. $\rho$ ve $\sigma$, $G$'nin $\mathbb{C}$ üzerinde, dereceleri sırasıyla $m$ ve $n$ olan indirgenemez matris temsilleri olsun.

1. $P$, bütün $g$ için $\sigma(g)P = P\rho(g)$ olan $n \times m$ bir matris olsun. Ya $P = 0$ olduğunu ya da $m = n$ ve $P$'nin tersinir olduğunu, $\sigma = \rho$ ise $P = cI$ olduğunu gösterin.
2. Herhangi bir $n \times m$ $X$ matrisi için $P = \sum_g \sigma(g)X\rho(g^{-1})$'in 1\. maddedeki koşulu sağladığını gösterin.
3. $\rho$ ile $\sigma$ denk değilse bütün $i, j, k, l$ için $\sum_g \sigma(g)_{ij}\rho(g^{-1})_{kl} = 0$ olduğunu ve $\sum_g \rho(g)_{ij}\rho(g^{-1})_{kl} = \tfrac{|G|}{m}\delta_{il}\delta_{jk}$ olduğunu sonuçlandırın.
:::

::: exercise exr:rgal-q8-real {level=4 source=serre1977}
$Q_8$, $\mathbb{H} = \mathbb{R}^4$ kuaterniyonları üzerinde soldan çarpma ile etki etsin.

1. Derecesi $4$ olan bu gerçek temsilin $\mathbb{R}$ üzerinde indirgenemez olduğunu gösterin.
2. $\mathbb{H} \to \mathbb{H}$ örgüleyen dönüşümlerinin $x \mapsto xq$ sağdan çarpmaları olduğunu, dolayısıyla $\mathbb{R}$ olmayan bir bölme halkası oluşturduklarını gösterin.
3. A6, @prop:artw-rq8 önermesini kullanarak $Q_8$'in $\mathbb{R}$ üzerindeki indirgenemez temsillerini listeleyin.
:::
