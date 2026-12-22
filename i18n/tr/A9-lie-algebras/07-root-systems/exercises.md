---
title: "Alıştırmalar"
source: content/A9-lie-algebras/07-root-systems/exercises.md
source_hash: "22665c53"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir alıştırma aksini söylemedikçe $\Phi$, $E$ Öklid uzayında bir kök sistemi, $\Delta$ da $\Phi$'nin bir tabanıdır.

::: exercise exr:rsys-b2-axioms {level=1}
$\mathbb{R}^2$'de $\Phi = \{\pm\varepsilon_1, \pm\varepsilon_2, \pm\varepsilon_1 \pm \varepsilon_2\}$ olsun. (R1)-(R4) aksiyomlarını koordinatlarla kontrol edin: her $\pm\alpha$ çiftinin bir kökü için $s_\alpha(x, y)$'yi yazın ve $\langle\beta, \alpha\rangle$'nın bütün değerlerini bulun.
:::

::: exercise exr:rsys-g2-positive {level=1}
@ex:rsys-g2-coordinates örneğindeki gibi $\alpha_1 = \varepsilon_1 - \varepsilon_2$ ve $\alpha_2 = -2\varepsilon_1 + \varepsilon_2 + \varepsilon_3$ alın.

1. $G_2$'nin altı pozitif kökünü koordinatlarla yazın ve hangilerinin kısa olduğunu söyleyin.
2. Koordinatlarının toplamı $0$ olan ve $(\gamma, \alpha_1) = (\gamma, \alpha_2) = 1$ olan $\gamma$'yı bulun. Pozitif köklerin yüksekliklerini $\gamma$ ile hesaplayın.
:::

::: exercise exr:rsys-b2-dual {level=1}
$\Phi$, @exr:rsys-b2-axioms alıştırmasındaki $B_2$ kök sistemi olsun. $\Phi^\vee$'yi yazın. $\Phi^\vee$'den $\Phi$'ye bir izomorfizma olan bir $f$ doğrusal dönüşümü bulun ve $\Phi^\vee$'nin uzun ve kısa elemanlarının görüntülerini bulun.
:::

::: exercise exr:rsys-regular {level=1}
$\gamma = (1, 3, 2)$ olsun ve $\Phi$, $\mathbb{R}^3$'teki $B_3$ kök sistemi olsun.

1. $\gamma$'nın düzenli olduğunu gösterin ve $\Phi^+(\gamma)$ ile $\Delta(\gamma)$'yı bulun.
2. $\gamma$'nın odasını üç eşitsizlikle betimleyin. $B_3$'ün kaç odası vardır?
:::

::: exercise exr:rsys-a3-d3 {level=2}
$A_3$ ile $D_3$'ün izomorf olduğunu gösterin. $A_3$'ün tabanı üzerinde bir doğrusal dönüşüm ve bütün pozitif köklerin görüntülerini verin.
:::

::: exercise exr:rsys-pairs {level=2}
Bu, $\langle\alpha, \beta\rangle\langle\beta, \alpha\rangle \in \{0, 1, 2, 3\}$ olduğunun ikinci bir ispatıdır. $\alpha, \beta \in \Phi$ ve $\beta \neq \pm\alpha$ olsun. $a = \langle\alpha, \beta\rangle$ ve $b = \langle\beta, \alpha\rangle$ koyun.

1. $s_\alpha s_\beta$'nın, $\alpha$ ile $\beta$'nın düzlemi üzerinde $\alpha, \beta$ tabanındaki matrisini ve izini bulun.
2. $s_\alpha s_\beta$'nın bu düzlemin bir dönmesi olduğunu ve birim dönüşüm olmadığını gösterin. $0 \leq ab \leq 3$ sonucunu çıkarın.
3. $ab$'nin her değeri için dönmenin mertebesini bulun.
:::

::: exercise exr:rsys-difference {level=2}
@cor:rsys-difference sonucunun 1. maddesini @prop:rsys-pairs olmadan ispatlayın: $\alpha$, $\beta$'dan uzun olmadığında $\langle\alpha, \beta\rangle < 2$ olduğunu göstermek için Cauchy-Schwarz eşitsizliğini (@thm:orth-cauchy-schwarz) kullanın.
:::

::: exercise exr:rsys-obtuse {level=2}
1. Bir tabanın iki elemanı için @lem:rsys-obtuse lemmasını @cor:rsys-difference olmadan ispatlayın: $s_\alpha(\beta)$'nın katsayılarına bakın.
2. İki basit kök hangi açıları oluşturabilir?
:::

::: exercise exr:rsys-dual {level=2}
$\Delta^\vee = \{\alpha^\vee : \alpha \in \Delta\}$ olsun. $\Delta^\vee$'nin $\Phi^\vee$'nin bir tabanı olduğunu gösterin. İlk adım olarak, $\Phi$'nin düzenli bir $\gamma$ vektörünün $\Phi^\vee$ için düzenli olduğunu gösterin ve $(\Phi^\vee)^+(\gamma)$'yı bulun.
:::

::: exercise exr:rsys-rank-two-chambers {level=2}
$m \in \{2, 3, 4, 6\}$ olmak üzere $R_m$, @ex:rsys-four örneğindeki, kökleri $\beta_0, \dots, \beta_{2m - 1}$ olan kök sistemi olsun. İndisleri $2m$ modülüne göre okuyun.

1. $R_m$'nin tabanlarının, $0 \leq k < 2m$ için $\{\beta_k, \beta_{k + m - 1}\}$ kümeleri olduğunu gösterin. İki basit kök arasındaki açı nedir?
2. $A_2$, $B_2$ ve $G_2$'nin $6$, $8$ ve $12$ odası olduğu sonucunu yeniden çıkarın. Bir kök kaç tabanda bulunur?
:::

::: exercise exr:rsys-compute {level=2 compute=true}
`Closure` ve `Positive` Go fonksiyonlarını kullanarak $A_3$, $B_3$, $C_3$ ve $D_4$'ü basit köklerinden kurun. $12$, $18$, $18$ ve $24$ kökleri olduğunu kontrol edin ve her yükseklikteki pozitif kökleri sayın.
:::

::: exercise exr:rsys-lean {level=2 lean=true}
Bir kök eşlemesinin her yansımasının karesinin birim dönüşüm olduğunu Lean'de ispatlayın. `RootPairing.reflection_sq`'yu kullanın.

```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [AddCommGroup M] [Module R M]
    [AddCommGroup N] [Module R N] (P : RootPairing ι R M N) (i : ι) :
    P.reflection i ^ 2 = 1 := by
  sorry
```
:::

::: exercise exr:rsys-rank-two {level=3}
Bu, @thm:rsys-rank-two için ikinci bir ispattır. $\Phi$'nin rankı $2$ ve tabanı, $\alpha$, $\beta$'dan uzun olmamak üzere, $\{\alpha, \beta\}$ olsun.

1. $(\langle\alpha, \beta\rangle, \langle\beta, \alpha\rangle)$ ikilisinin $(0, 0)$, $(-1, -1)$, $(-1, -2)$ ya da $(-1, -3)$ olduğunu gösterin.
2. $\Phi'$, $\{\alpha', \beta'\}$ tabanı ve aynı iki tam sayısı olan ikinci bir kök sistemi olsun. $\Phi$ ile $\Phi'$'nün izomorf olduğunu gösterin.
3. İzomorfizma farkıyla, rankı $2$ olan tam olarak dört kök sistemi olduğu sonucunu çıkarın.
:::

::: exercise exr:rsys-base-exists {level=3}
Bu, tabanların var olduğunun ikinci bir ispatıdır. $E$ vektör uzayının bir tabanını sabitleyin. $v \neq 0$ ise ve sıfırdan farklı ilk koordinatı pozitif bir sayı ise $v \in E$'ye pozitif deyin ve $v > 0$ yazın. $v - w > 0$ ise $v > w$ yazın. $\Phi^+$, $\Phi$'nin bu anlamda pozitif elemanlarının kümesi olsun. $\Delta$, $\Phi^+$'nın, $\Phi^+$'nın iki elemanının toplamı olmayan elemanlarının kümesi olsun.

1. Pozitif vektörlerin toplamının ve pozitif bir vektörün pozitif bir katının pozitif olduğunu, $v \neq w$ için $v > w$ ile $w > v$'den tam olarak birinin geçerli olduğunu gösterin.
2. $\Delta$'nın, $\Phi$'nin pozitif kökleri $\Phi^+$ olan bir tabanı olduğunu gösterin. Düzenli bir vektör kullanmayın.
3. $B_n$ ve $\mathbb{R}^n$'nin standart tabanı için $\Delta$'yı bulun.
:::

::: exercise exr:rsys-add-simple {level=3}
1. @prop:rsys-add-simple önermesinin birinci iddiası için ikinci bir ispat verin: $\beta \in \Phi^+$ ve her $\alpha \in \Delta$ için $(\beta, \alpha) \leq 0$ ise $\Delta \cup \{\beta\}$'ya @lem:rsys-independent lemmasını uygulayın.
2. $\alpha \in \Delta$ olsun. $s_\alpha$'nın $\Phi^+ \setminus \{\alpha\}$ kümesini kendi üzerine götürdüğünü gösterin.
3. $\sigma$ bütün pozitif köklerin toplamı olsun. Her $\alpha \in \Delta$ için $\langle\sigma, \alpha\rangle = 2$ olduğunu gösterin ve bunu $G_2$ için kontrol edin.
:::

::: exercise exr:rsys-simple-irreducible {level=3}
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri, $H$ onun maksimal bir toral alt cebiri olsun ve $\Phi = \Phi_1 \cup \dots \cup \Phi_m$, kök sisteminin indirgenemez parçalara ayrışımı olsun. $I_i$, $\alpha \in \Phi_i$ olan bütün $t_\alpha$ ve $L_\alpha$'ların germesi olsun.

1. $L = I_1 \oplus \dots \oplus I_m$ olduğunu ve her $I_i$'nin bir ideal olduğunu gösterin.
2. $I_1, \dots, I_m$'nin, $L$'nin basit idealleri olduğunu gösterin.
3. Boyutu $11$ olan, $\dim H = 3$ olan ve kök sisteminin bir $A_2$ parçası bulunan yarı basit bir $L$'nin basit idealleri nelerdir?
:::

::: exercise exr:rsys-killing-g2 {level=4 source=killing1888b}
Bu alıştırma, rankı $2$ olan kök sistemlerini, aralarında $G_2$'yi de, iki tam sayıdan ve bir iç çarpım olmadan bulur. $a_{12}, a_{21} \leq 0$, ikisi de $0$ olan ya da ikisi de $0$ olmayan tam sayılar olsun. Tabanı $\alpha_1, \alpha_2$ olan bir $V$ gerçek vektör uzayı üzerinde $S_1$ ve $S_2$ şu doğrusal dönüşümler olsun:
$$ \begin{aligned} S_1(\alpha_1) &= -\alpha_1, & S_1(\alpha_2) &= \alpha_2 - a_{21}\alpha_1, \\ S_2(\alpha_2) &= -\alpha_2, & S_2(\alpha_1) &= \alpha_1 - a_{12}\alpha_2 . \end{aligned} $$
$\Psi$, $\alpha_1$ ve $\alpha_2$'nin $S_1$ ile $S_2$'nin çarpımları altındaki bütün görüntülerinin kümesi olsun.

1. $T = S_1S_2$ koyun. $\det T = 1$ ve $\operatorname{tr} T = a_{12}a_{21} - 2$ olduğunu gösterin.
2. $\Psi$ sonlu ise $a_{12}a_{21} \leq 3$ olduğunu gösterin.
3. $a_{12}a_{21} = 0, 1, 2, 3$ için $T$ dönüşümünün mertebesinin $2, 3, 4, 6$ olduğunu ve $\Psi$'nin sonlu olduğunu gösterin.
4. $a_{12} = -1$ ve $a_{21} = -3$ için $\Psi$'nin on iki elemanını bulun.
:::

::: exercise exr:rsys-coxeter {level=4 source=coxeter1934}
$G$, Öklid düzleminin ortogonal dönüşümlerinden oluşan, en az iki farklı doğru olmak üzere, $0$'dan geçen doğrulara göre yansımaların ürettiği sonlu bir grup olsun.

1. $G$'nin, $360^\circ/m$'nin katları kadar $m$ dönmeden ve $m$ yansımadan oluştuğu bir $m \geq 2$ tam sayısı olduğunu gösterin. $m \geq 3$ için $G$'nin, @def:grp-dihedral tanımındaki $D_m$ dihedral grubuna izomorf olduğunu gösterin.
2. $u, v$ düzlemin bir tabanı olsun ve $G$'nin $\mathbb{Z}u + \mathbb{Z}v$'yi kendisine götürdüğünü varsayın. $m \in \{2, 3, 4, 6\}$ olduğunu gösterin. Demek ki $G$'nin mertebesi $4$, $6$, $8$ ya da $12$'dir.
3. $A_1 \times A_1$, $A_2$, $B_2$ ve $G_2$'nin yansımalarının bu dört mertebeden gruplar ürettiğini ve bu grupların her birinin kök kafesini kendisine götürdüğünü gösterin.
:::
