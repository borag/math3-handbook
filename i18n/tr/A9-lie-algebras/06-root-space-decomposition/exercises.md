---
title: "Alıştırmalar"
source: content/A9-lie-algebras/06-root-space-decomposition/exercises.md
source_hash: "583d7b0f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir alıştırma aksini söylemedikçe $L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri, $H$ maksimal bir toral alt cebir ve $\Phi$ köklerin kümesidir.

::: exercise exr:rtsp-sl3-roots {level=1}
$\mathfrak{sl}_3$'te $\alpha_1 = \varepsilon_1 - \varepsilon_2$ ve $\alpha_2 = \varepsilon_2 - \varepsilon_3$ koyun. Altı kökün hepsini $\alpha_1$ ve $\alpha_2$'nin bileşimleri olarak yazın, her biri için bir kök vektörü verin ve $\operatorname{diag}(3, -1, -2)$'deki değerlerini bulun.
:::

::: exercise exr:rtsp-toral-sl2 {level=1}
1. $\mathfrak{sl}_2(\mathbb{C})$'nin toral alt cebirlerinin $0$ ile, $x \neq 0$ yarı basit olmak üzere, $\mathbb{C}x$ doğruları olduğunu gösterin.
2. $e + h$, $e - f$ ve $h + e - f$'nin gerdiği doğrulardan hangileri toraldır?
:::

::: exercise exr:rtsp-a2-strings {level=1}
$\alpha_1, \alpha_2$, $\mathfrak{sl}_3$'ün @exr:rtsp-sl3-roots alıştırmasındaki kökleri olsun. Her $\alpha \neq \pm\alpha_2$ kökü için $\alpha_2$'nin $\alpha$ boyunca dizisini bulun ve $r - q$'yu $\alpha_2(h_\alpha)$ ile karşılaştırın.
:::

::: exercise exr:rtsp-tensor-dual {level=1}
$\mathfrak{sl}_3$'ün köşegen matrislerinin $\mathbb{C}^3 \otimes (\mathbb{C}^3)^*$ üzerindeki ağırlıklarını katlılıklarıyla birlikte bulun. Bunları adjoint modülün ağırlıklarıyla karşılaştırın.
:::

::: exercise exr:rtsp-toral-abelian {level=2}
@prop:rtsp-toral-abelian için ikinci bir ispat verin. $x, y$, $[x, y] = ay$ ve $a \neq 0$ olmak üzere bir toral alt cebirin içinde olsun. @cor:nsol-triangular sonucunu $\operatorname{ad} x$ ile $\operatorname{ad} y$'nin germesine uygulayın.
:::

::: exercise exr:rtsp-additive {level=2}
$L_\alpha V_\mu \subseteq V_{\mu + \alpha}$ için ikinci bir ispat verin. $x \otimes v \mapsto xv$'nin $L \otimes V \to V$ $L$-modüllerinin bir homomorfizması olduğunu gösterin ve $x \otimes v$'nin ağırlığını bulun.
:::

::: exercise exr:rtsp-orthogonality {level=2}
@prop:rtsp-orthogonality önermesinin 1. maddesi için, $\kappa$'nın bir iz olarak tanımından ikinci bir ispat verin. $\operatorname{ad} x \operatorname{ad} y$, $L$'nin ağırlık uzaylarını nasıl kaydırır?
:::

::: exercise exr:rtsp-sp4 {level=2}
$\mathfrak{sp}_4$'ün genel elemanını, on parametresi olan $4 \times 4$ bir matris olarak yazın. $H$'yi, sekiz kökü ve kök uzaylarını @prop:rtsp-classical-roots önermesini kullanmadan okuyun.
:::

::: exercise exr:rtsp-sln-length {level=2}
$\mathfrak{sl}_n$'nin bir $\alpha$ kökü için $\langle\gamma, \alpha\rangle = 2, 1, 0, -1, -2$ olan $\gamma$ köklerini sayın. @eq:rtsp-length formülünden $(\alpha, \alpha) = \tfrac1n$ sonucunu çıkarın.
:::

::: exercise exr:rtsp-direct-sum {level=2}
$L_1$ ve $L_2$ yarı basit idealler olmak üzere $L = L_1 \oplus L_2$ olsun ve $H_i$, $L_i$'nin, köklerinin kümesi $\Phi_i$ olan maksimal bir toral alt cebiri olsun. $H = H_1 \oplus H_2$'nin $L$'nin maksimal bir toral alt cebiri olduğunu gösterin. $L$'nin köklerini bulun ve farklı toplam terimlerinden gelen köklerin birbirine ortogonal olduğunu gösterin.
:::

::: exercise exr:rtsp-compute {level=2 compute=true}
`SP`, `SO` ve `Roots` Go fonksiyonlarını kullanarak $\mathfrak{sp}_4$ ve $\mathfrak{so}_5$'in köklerini eş köklerinin köşegenleriyle birlikte yazdırın. Çıktıyı @eq:rtsp-classical-coroots ile karşılaştırın.
:::

::: exercise exr:rtsp-lean {level=2 lean=true}
Killing formu dejenere olmayan bir Lie cebirinin kök uzaylarının boyutunun $1$ olduğunu Lean'de ispatlayın. `LieAlgebra.IsKilling.finrank_rootSpace_eq_one`'ı kullanın.

```lean
import Mathlib

open LieAlgebra LieModule

example (K L : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [FiniteDimensional K L] [LieAlgebra.IsKilling K L]
    (H : LieSubalgebra K L) [H.IsCartanSubalgebra] [IsTriangularizable K H L]
    (α : Weight K H L) (hα : α.IsNonZero) :
    Module.finrank K (rootSpace H α) = 1 := by
  sorry
```
:::

::: exercise exr:rtsp-dim-one {level=3}
@thm:rtsp-dim-one için izlerle ikinci bir ispat verin. $\mathbb{C}f_\alpha$, $H$ ve $k \geq 1$ olan bütün $L_{k\alpha}$'ların toplamını ele alın ve $\operatorname{ad} h_\alpha$'nın bunun üzerindeki izini iki yoldan hesaplayın.
:::

::: exercise exr:rtsp-string {level=3}
@prop:rtsp-string için @cor:sltw-count sonucunu kullanmayan ikinci bir ispat verin. Bütün $\beta + i\alpha$'ların kök olduğu, $\beta + (a - 1)\alpha$ ile $\beta + (b + 1)\alpha$'nın kök olmadığı bir $a \leq i \leq b$ kesintisiz tam sayı aralığı için $\operatorname{ad} h_\alpha$'nın, $L_{\beta + i\alpha}$'ların toplamı üzerindeki izini hesaplayın.
:::

::: exercise exr:rtsp-so-odd {level=3}
$V = \mathbb{C}^{2n+1}$, Kısım 6.9'daki $B$ simetrik formuyla birlikte verilsin. $v, w \in V$ için $\varphi(v \wedge w)$, $u \mapsto B(w, u)v - B(v, u)w$ operatörü olsun. $\varphi$'nin, $\Lambda^2V$'den $\mathfrak{so}_{2n+1}$ üzerine $\mathfrak{so}_{2n+1}$-modüllerinin bir izomorfizması olduğunu gösterin. $\mathfrak{so}_{2n+1}$'in köklerini $V$'nin ağırlıklarından çıkarın.
:::

::: exercise exr:rtsp-nilpotent-cartan {level=3}
1. $L$, $\mathbb{C}$ üzerinde sonlu boyutlu nilpotent bir Lie cebiri ve $K \neq L$ bir alt cebir olsun. @thm:nsol-engel-common ile $N_L(K) \neq K$ olduğunu gösterin.
2. $L$'nin biricik Cartan alt cebirinin $L$'nin kendisi olduğu sonucunu çıkarın. Bunu Heisenberg cebirinde $K = \mathbb{C}p$ için kontrol edin: $K$'yi hangi elemanlar normaller?
:::

::: exercise exr:rtsp-sln-conjugate {level=4 source=humphreys1972}
$n \geq 2$ olsun ve $D$, $\mathfrak{sl}_n(\mathbb{C})$'deki köşegen matrislerin uzayı olsun.

1. $T$, $\mathfrak{sl}_n$'nin bir toral alt cebiri olsun. Bir $g \in \operatorname{SL}_n(\mathbb{C})$ için $gTg^{-1} \subseteq D$ olduğunu gösterin.
2. $\mathfrak{sl}_n$'nin her maksimal toral alt cebirinin, bir $g \in \operatorname{SL}_n(\mathbb{C})$ için $gDg^{-1}$ olduğu sonucunu çıkarın.
3. $K$, $\mathfrak{sl}_n$'nin bir Cartan alt cebiri olsun. $K$'nin her $x \in K$ için $x_s$ ve $x_n$'yi içerdiğini ve $x_s$'lerin, $[T, K] = 0$ olan bir $T$ toral alt cebiri oluşturduğunu gösterin.
4. $K = T$ olduğunu ve $K$'nin maksimal bir toral alt cebir olduğunu gösterin. $T$'nin $\mathbb{C}^n$ üzerindeki ağırlık uzaylarını ele alın ve @exr:rtsp-nilpotent-cartan alıştırmasını kullanın.
:::

::: exercise exr:rtsp-g2 {level=4 source=killing1888b}
Killing, $\det(t - \operatorname{ad} x) = 0$ karakteristik denkleminin köklerini inceledi. $\dim H = 2$ olsun ve $\alpha, \beta \in \Phi$ için $\beta(h_\alpha) = -3$ ve $\alpha(h_\beta) = -1$ olsun.

1. $\pm\alpha$, $\pm\beta$, $\pm(\alpha + \beta)$, $\pm(2\alpha + \beta)$, $\pm(3\alpha + \beta)$, $\pm(3\alpha + 2\beta)$ olmak üzere $12$ fonksiyonun kök olduğunu gösterin.
2. Bu vektörlerin uzunluklarını ve açılarını bulun ve başka kök olmadığını gösterin.
3. $a = \alpha(h)$ ve $b = \beta(h)$ olmak üzere $h \in H$ olsun. $\operatorname{ad} h$'nin karakteristik polinomunu yazın ve $\dim L$'yi bulun.
:::
