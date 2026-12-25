---
title: "Alıştırmalar"
source: content/A8-representations-of-finite-groups/10-frobenius-schur/exercises.md
source_hash: "afd56f87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fsi-cyclic-three {level=1}
$C_3$'ün üç karakteri için $\nu(\chi)$'yi @def:fsi-indicator tanımından hesaplayın ve her birinin tipini verin.
:::

::: exercise exr:fsi-s4-involutions {level=1}
$S_4$'ün $\sigma^2 = 1$ olan $10$ tane $\sigma$ elemanı olduğunu gösterin; bunu $\sum_\lambda f^\lambda$ ile ve $S_4$'ün dereceleriyle karşılaştırın.
:::

::: exercise exr:fsi-s3-plane {level=1}
$S_3$'ün derecesi $2$ olan karakterinin tipini $\nu$ ile ve bir kez de bir üçgenin simetrileriyle bulun.
:::

::: exercise exr:fsi-a4-three {level=1}
$A_4$'ün derecesi $3$ olan $\psi$ karakterinin gerçek tipli olduğunu $\nu(\psi)$ ile ve bir kez de düzgün bir dörtyüzlünün dönmeleriyle gösterin.
:::

::: exercise exr:fsi-self-dual-matrices {level=2}
$\rho$, duali $\rho^*(g) = \rho(g^{-1})^{\mathsf T}$ olan bir matris temsili olsun. $M$'nin ancak ve ancak her $g$ için $M\rho(g) = \rho^*(g)M$ ise bir değişmez formun matrisi olduğunu gösterin. Buradan @prop:fsi-self-dual önermesinin 2. ve 3. maddelerinin denk olduğunu çıkarın.
:::

::: exercise exr:fsi-form-matrices {level=2}
$M$, indirgenemez bir $\rho$ matris temsilinin bir değişmez formunun tersinir matrisi olsun. $M^{-1}M^{\mathsf T}$'nin her $\rho(g)$ ile değişmeli olduğunu gösterin ve buradan $M^{\mathsf T} = \pm M$ olduğunu çıkarın (@prop:fsi-form-type).
:::

::: exercise exr:fsi-odd-squares {level=2}
$|G|$ tek sayı olsun. $x \mapsto x^2$'nin $G$'den $G$'ye birebir ve örten olduğunu, dolayısıyla $\nu(\chi) = \langle \chi, 1 \rangle$ olduğunu gösterin ve buradan @cor:fsi-odd-order sonucunu yeniden çıkarın.
:::

::: exercise exr:fsi-q8-alternating {level=2}
$Q_8$'in $\psi$'si için $\nu(\psi) = -1$ olduğunu eleman eleman hesaplayın. Sonra $g = i, j$ için $\sigma(g)^{\mathsf T} M \sigma(g) = M$ denklemini çözün ve her değişmez formun $\delta$'nın bir katı olduğunu gösterin.
:::

::: exercise exr:fsi-a5 {level=2}
@thm:ctab-a5 ile, $A_5$'in beş karakterinin hepsi için $\nu = 1$ olduğunu gösterin. Buradan $A_5$'te mertebesi $2$ olan elemanların sayısını çıkarın ve bunu devir tipleriyle kontrol edin.
:::

::: exercise exr:fsi-young-real {level=2}
Her $\chi^\lambda$'nın gerçek tipli olduğunu Bölüm 9'u kullanmadan gösterin. Şekli $\lambda$ olan tabloitlerin gerçek katsayılarla gerdiği $W$ uzayını, @prop:symr-triangular önermesini ve @cor:symr-rational sonucunu kullanın.
:::

::: exercise exr:fsi-every-table {level=2 compute=true}
Kitabın her grubunun tablosunun her satırı için $\nu$'yü hesaplayın ve @thm:fsi-square-roots teoremini her sınıfta kontrol edin. Hangi grupların kuaterniyonik tipli bir satırı vardır? $\mathrm{SL}_2(\mathbb{F}_3)$'ünkini $r(1)$ ile açıklayın.
:::

::: exercise exr:fsi-lean-quaternion {level=2 lean=true}
Mathlib'de `QuaternionGroup 2`, `i : ZMod 4` için `a i` ve `xa i` elemanlarından oluşan $Q_8$'dir. Burada `a 2`, $-1$'dir; `xa i`'ler ise $\pm j$, $\pm k$'dir. Her `xa i`'nin mertebesinin $4$ ve karesinin $-1$ olduğunu gösterin.

```lean
import Mathlib.GroupTheory.SpecificGroups.Quaternion

open QuaternionGroup

example (i : ZMod (2 * 2)) :
    orderOf (xa (n := 2) i) = 4 ∧ xa (n := 2) i ^ 2 = a 2 := by
  sorry
```
:::

::: lean exr:fsi-lean-quaternion
:::

::: exercise exr:fsi-indicator-trace {level=3}
$T \mapsto A^{\mathsf T} T A$'nın izinin, bütün $n \times n$ matrisler üzerinde $\operatorname{tr}(A)^2$, simetrik olanlar üzerinde $\frac{1}{2}(\operatorname{tr}(A)^2 + \operatorname{tr}(A^2))$ olduğunu gösterin. $A = \rho(g)$ üzerinden ortalama alarak @thm:fsi-indicator teoremini yeniden ispatlayın.
:::

::: exercise exr:fsi-roots-center {level=3}
$z = \sum_{x \in G} x^2$'nin $\mathbb{C}[G]$'de merkezî olduğunu ve karakteri $\chi$ olan bir indirgenemez temsil üzerinde $|G|\nu(\chi)/\chi(1)$ olarak etki ettiğini gösterin. $z$'yi $e_\chi$'lerle yazarak @thm:fsi-square-roots teoremini yeniden ispatlayın.
:::

::: exercise exr:fsi-real-count-trace {level=3}
@prop:fsi-real-count önermesini, sınıf fonksiyonları üzerindeki $Tf(g) = f(g^{-1})$ dönüşümünün izini iki tabanda hesaplayarak ispatlayın.
:::

::: exercise exr:fsi-quaternionic-even {level=3}
$V$, kuaterniyonik tipli ve derecesi $n$ olan bir indirgenemez temsil olsun.

1. $n$'nin çift sayı olduğunu $\mathbb{H}$ ile ve bir kez de A2, @thm:form-symplectic-basis ile gösterin.
2. $V_{\mathbb{R}}$, gerçek bir temsil olarak $V$ olsun. $\operatorname{End}_{\mathbb{R}G}(V_{\mathbb{R}}) \cong \mathbb{H}$ olduğunu ve $V_{\mathbb{R}}$'nin basit olduğunu gösterin.
:::

::: exercise exr:fsi-frobenius-schur1906 {level=4 source=frobeniusschur1906}
Frobenius ve Schur, dejenere olmayan simetrik bir formu koruyan sonlu bir matris grubunun, gerçek matrislerden oluşan bir gruba denk olduğunu ispatladı. $G$, $g^{\mathsf T}Sg = S$ olan sonlu bir üniter matris grubu olsun; burada $S$ simetrik ve tersinirdir.

1. $H = \overline{S}S$'nin Hermitsel ve pozitif tanımlı olduğunu, $G$ ile değişmeli olduğunu ve $S H = \overline{H} S$ olduğunu gösterin.
2. $S_1 = SH^{-1/2}$'nin simetrik olduğunu, $G$ tarafından korunduğunu ve $\overline{S_1}S_1 = I$ eşitliğini sağladığını gösterin.
3. Simetrik üniter bir matrisin, üniter bir $W$ için $W^{\mathsf T}W$ olduğunu gösterin.
4. $S_1 = W^{\mathsf T}W$ ile, $WgW^{-1}$ matrislerinin gerçek olduğunu gösterin.
:::

::: exercise exr:fsi-schur-index-q8 {level=4 source=isaacs1976}
$\psi$, $Q_8$'in derecesi $2$ olan karakteri ve $F \subseteq \mathbb{C}$ bir cisim olsun.

1. $F$'de $a^2 + b^2 = -1$ ise $i$ ve $j$ için, $\psi$'yi veren, $F$ üzerinde matrisler bulun.
2. Buradan $F = \mathbb{Q}(i)$ ve $F = \mathbb{Q}(\sqrt{-2})$ için $m_F(\psi) = 1$ olduğunu çıkarın.
3. $F \subseteq \mathbb{R}$ için $m_F(\psi) = 2$ olduğunu gösterin.
:::
