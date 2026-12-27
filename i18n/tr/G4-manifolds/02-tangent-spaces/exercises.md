---
title: Alıştırmalar
source: content/G4-manifolds/02-tangent-spaces/exercises.md
source_hash: "c4942cf3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tgt-height-south {level=1}
$S^2$ üzerinde $h(x, y, z) = z$ olsun. $h$'yi $\varphi_S$ stereografik haritasında yazın, $dh_p$'nin matrisini $\partial/\partial u^1|_p, \partial/\partial u^2|_p$ tabanında hesaplayın ve bu matrisin yalnızca kuzey kutbunda sıfır olduğunu gösterin. Haritanın hangi noktasında $\lvert dh_p(\partial/\partial u^1|_p) \rvert$ değeri $u^1$ ekseni boyunca en büyüktür?
:::

::: exercise exr:tgt-spherical {level=1}
$\mathbb{R}^3$'ün bir açık kümesi üzerinde küresel koordinatlar $(\rho, \theta, \phi)$ olsun ve $x = \rho\cos\phi\cos\theta$, $y = \rho\cos\phi\sin\theta$, $z = \rho\sin\phi$ olsun. $\partial/\partial\rho$, $\partial/\partial\theta$ ve $\partial/\partial\phi$ vektörlerini $\partial/\partial x$, $\partial/\partial y$ ve $\partial/\partial z$ cinsinden yazın. Bu üç vektörün ortogonal olduğunu ve uzunluklarının $1$, $\rho\cos\phi$ ve $\rho$ olduğunu gösterin.
:::

::: exercise exr:tgt-powers {level=1}
$v \in T_pM$ ve $f \in C^\infty(M)$ olsun. Her $k \ge 1$ için $v(f^k) = k f(p)^{k-1} v(f)$ olduğunu gösterin. $f(p) \ne 0$ ise, $1/f$ fonksiyonu $p$ yakınında tanımlı olmak üzere, $v(1/f) = -v(f)/f(p)^2$ olduğunu gösterin.
:::

::: exercise exr:tgt-equator {level=1}
$\gamma(t) = (\cos t, \sin t, 0)$, $S^2$'nin ekvatoru olsun. $\gamma$'yı $\varphi_N$ haritasında yazın ve $\gamma'(t)$'nin bileşenlerini $\partial/\partial u^1, \partial/\partial u^2$ tabanında bulun. @prop:tgt-level-set yardımıyla $d\iota\big( \gamma'(t) \big) = (-\sin t, \cos t, 0)$ olduğunu kontrol edin.
:::

::: exercise exr:tgt-antipodal {level=1}
$a(\mathbf{x}) = -\mathbf{x}$, $S^2$'nin antipodal dönüşümü olsun. $\varphi_S \circ a \circ \varphi_N^{-1}(\mathbf{u}) = -\mathbf{u}$ olduğunu gösterin. $da_p$'nin bu haritalardaki matrisini ve determinantını bulun. $da_{\mathbf{p}}$, bir $\mathbf{p}^\perp \to (-\mathbf{p})^\perp$ dönüşümü olarak nedir?
:::

::: exercise exr:tgt-odd-powers {level=2}
$k \ge 1$ bir tek sayı olmak üzere $\mathbb{R}_k$, yalnızca $\psi_k(t) = t^k$ haritasından oluşan atlasın verdiği pürüzsüz yapıyla donatılmış $\mathbb{R}$ kümesi olsun. Yani $\mathbb{R}_1 = \mathbb{R}$ olur ve $\mathbb{R}_3$, @sec:tgt-smooth-maps kısmındaki $\mathbb{R}_\psi$ doğrusudur. Her $k$ ve $l$ tek sayısı için $\mathbb{R}_k$ ile $\mathbb{R}_l$'nin difeomorf olduğunu gösterin ve bir difeomorfizma bulun. $k$, $l$'yi bölüyorsa $\mathbb{R}_k \to \mathbb{R}_l$ birim dönüşümü pürüzsüz müdür? $l$, $k$'yi bölüyorsa?
:::

::: exercise exr:tgt-rp1 {level=2}
$\pi \colon S^1 \to \mathbb{R}P^1$ bölüm dönüşümü olsun. $S^1$'in $(-\pi/2, \pi/2)$ üzerindeki $\theta$ açı haritasını ve $\mathbb{R}P^1$'in $[x : y] \mapsto y/x$ afin haritasını kullanın. $\pi$'nin yerel temsilcisinin $\tan$ olduğunu gösterin ve $\pi$'nin bir yerel difeomorfizma olduğu sonucuna varın. Bölüm 1'deki $\mathbb{R}P^1 \cong S^1$ difeomorfizması altında $\pi$ hangi $S^1 \to S^1$ dönüşümüne dönüşür?
:::

::: exercise exr:tgt-circle-bundle {level=2}
$E = \{ (\mathbf{p}, \mathbf{v}) \in \mathbb{R}^2 \times \mathbb{R}^2 : \lVert \mathbf{p} \rVert = 1, \ \mathbf{p} \cdot \mathbf{v} = 0 \}$ olsun. $S^1$'in bir $W$ açık kümesi üzerindeki bir $\theta$ açı haritası için, $E$'nin $\mathbf{p} \in W$ olan noktalarında $\chi(\mathbf{p}, \mathbf{v}) = \big( \theta(\mathbf{p}), \, -p^2 v^1 + p^1 v^2 \big)$ olsun.

1. Bu haritaların $E$'yi pürüzsüz bir $2$-manifold yaptığını ve @lem:smf-ambient-charts koşullarını sağladığını gösterin.
2. $TS^1 \to E$, $(p, v) \mapsto \big( p, d\iota_p(v) \big)$ ve $S^1 \times \mathbb{R} \to E$, $(\mathbf{p}, t) \mapsto \big( \mathbf{p}, t(-p^2, p^1) \big)$ dönüşümlerinin difeomorfizma olduğunu gösterin.
:::

::: exercise exr:tgt-column-e1 {level=2}
$G \colon SO(3) \to S^2$, $G(A) = A\mathbf{e}_1$ olsun. $I$ noktasındaki $c$ Cayley haritasını ve $S^2$'nin $x > 0$ üzerindeki $(x, y, z) \mapsto (y, z)$ grafik haritasını kullanın. $dG_I$'nın matrisini, rankını ve çekirdeğini bulun. Hangi dönmelerin hız vektörleri çekirdekte yer alır?
:::

::: exercise exr:tgt-integral {level=2}
$C^\infty(\mathbb{R})$ üzerinde $L(f) = \int_0^1 f'(t) \, dt$ olsun. $L$'nin doğrusal olduğunu ve hiçbir $p$ noktasında bir türetme olmadığını gösterin. Sonra, $p \ne q$ olan iki noktada türetme olan her $C^\infty(\mathbb{R}) \to \mathbb{R}$ doğrusal dönüşümünün $0$ olduğunu gösterin.
:::

::: exercise exr:tgt-dtheta {level=2}
$\mathbb{R}^2$ üzerinde $\omega = -y \, dx + x \, dy$ olsun. $\omega$'nın $S^1$'in her noktasında $\omega_p = \omega|_{T_pS^1}$ kovektörüne kısıtlandığını ve $\omega_p(\partial_\theta|_p) = 1$ olduğunu gösterin; burada $\partial_\theta$, @ex:tgt-circle-bundle içindeki vektördür. $T^*S^1$'in $S^1 \times \mathbb{R}$ ile difeomorf olduğu sonucuna varın. Bir $\theta$ açı haritası için $\omega_p = d\theta_p$ midir?
:::

::: exercise exr:tgt-hadamard-star {level=3}
1. @prop:tgt-hadamard önermesini, $\mathbf{a}$ noktasına göre yıldız biçimli bir $U$ açık kümesi için ispatlayın: $\mathbf{a}$'dan $U$'nun bir noktasına giden her doğru parçası $U$ içinde kalır.
2. $n = 1$ için $g$ fonksiyonunun tek türlü belirlendiğini gösterin. $n = 2$, $\mathbf{a} = \mathbf{0}$ ve $f(x, y) = xy$ için iki farklı $(g_1, g_2)$ ikilisi bulun.
3. Hadamard lemmasının $a = 0$ noktasında $f(x) = x \lvert x \rvert$ için geçersiz olduğunu gösterin: $f(x) = x g(x)$ olacak ve $g$ fonksiyonu $0$'da türevlenebilir olacak şekilde sürekli bir $g$ yoktur.
:::

::: exercise exr:tgt-curve-classes {level=3}
$p \in M$ olsun. $p$ noktasından geçen ve $\gamma(0) = \sigma(0) = p$ olan iki pürüzsüz $\gamma, \sigma$ eğrisine, $p$ noktasındaki bir $\varphi$ haritası için $(\varphi \circ \gamma)'(0) = (\varphi \circ \sigma)'(0)$ ise denk deyin.

1. Bu bağıntının haritaya bağlı olmadığını gösterin.
2. $[\gamma] \mapsto \gamma'(0)$ dönüşümünün, sınıflar kümesinden $T_pM$'ye iyi tanımlı bir birebir örten dönüşüm olduğunu gösterin.
3. Sınıflar bu dönüşüm yoluyla bir vektör uzayı oluşturur. $[\gamma] + [\sigma]$ toplamını bir haritadaki bir eğriyle betimleyin.
:::

::: exercise exr:tgt-product {level=3}
$M$ ve $N$ pürüzsüz manifoldlar olsun ve $\pi_1 \colon M \times N \to M$ ile $\pi_2 \colon M \times N \to N$ izdüşümleri verilsin. Şu dönüşümün bir izomorfizma olduğunu gösterin:
$$ T_{(p, q)}(M \times N) \to T_pM \oplus T_qN , \qquad v \mapsto \big( d(\pi_1)_{(p, q)}(v), \, d(\pi_2)_{(p, q)}(v) \big) $$
$S^1 \times S^1$ simidinin teğet uzaylarını bu yolla betimleyin ve $T(S^1 \times S^1)$'in $S^1 \times S^1 \times \mathbb{R}^2$ ile difeomorf olduğunu gösterin.
:::

::: exercise exr:tgt-boundary-diffeo {level=3}
$F \colon M \to N$, sınırı olan pürüzsüz manifoldlar arasında bir difeomorfizma olsun: yani $F$ ve $F^{-1}$, @sec:smf-boundary anlamında haritalarda pürüzsüz olan bir birebir örten dönüşüm. @thm:tgt-invariance teoremini kullanarak $F(\partial M) = \partial N$ ve $F(\operatorname{Int} M) = \operatorname{Int} N$ olduğunu gösterin. @ex:smf-closed-ball içindeki $\bar B^n$ kapalı yuvarının her difeomorfizmasının $S^{n-1}$ küresini kendi üzerine taşıdığı sonucuna varın.
:::

::: exercise exr:tgt-sphere-bundle {level=3}
$E = \{ (\mathbf{p}, \mathbf{v}) \in \mathbb{R}^3 \times \mathbb{R}^3 : \lVert \mathbf{p} \rVert = 1, \ \mathbf{p} \cdot \mathbf{v} = 0 \}$ olsun ve $(p, v) \in TS^2$ için $\Phi(p, v) = \big( p, d\iota_p(v) \big)$ olsun.

1. $\Phi$'nin $TS^2$'den $E$'ye birebir örten bir dönüşüm olduğunu gösterin.
2. $\varphi_N$ ve $\varphi_S$ haritalarının doğal haritalarının $\Phi$ ile $E$'ye taşınmış hâllerinin @lem:smf-ambient-charts koşullarını sağladığını gösterin.
3. $\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$ dönüşümünün Jacobi matrisini kullanarak iki doğal haritanın @eq:tgt-bundle-transition geçiş dönüşümünü hesaplayın.
:::

::: exercise exr:tgt-milnor {level=4 source=milnor1956}
Milnor'un $7$-küreye homeomorf manifoldlar üzerine 1956 tarihli makalesini okuyun [@milnor1956]. Hangi $7$-manifoldları kuruyor ve bunları $S^4$ üzerindeki hangi demetlerden kuruyor? Hangi $\lambda$ değişmezini tanımlıyor ve bu değişmez, bu manifoldlardan bazılarının $S^7$ ile difeomorf olmadığını neden gösteriyor? Bunların $S^7$ ile homeomorf olduğunu nasıl ispatlıyor?
:::

::: exercise exr:tgt-kervaire {level=4 source=kervaire1960}
Kervaire'in 1960 tarihli makalesini okuyun [@kervaire1960]. Onun manifoldunun boyutu nedir ve nasıl kurulur? Makalenin teoremini kendi sözlerinizle ifade edin: pürüzsüz yapılar hakkında ne söylüyor? Hangi değişmezi kullanıyor ve ispatın hangi adımı pürüzsüz yapıya ihtiyaç duyuyor?
:::

::: exercise exr:tgt-compute {level=2 compute=true}
`examples/G4/tangent` paketinde, $S^2 \to \mathbb{R}P^2$ bölüm dönüşümünün $\varphi_N$ haritasından $\varphi_3$ afin haritasına yerel temsilcisi olan `QuotientLocal` vardır.

1. $\hat{\pi}(\mathbf{u}) = 2\mathbf{u}/(s - 1)$ dönüşümünün Jacobi matrisinin, $s = \lVert \mathbf{u} \rVert^2$ olmak üzere, $\frac{2}{s - 1} \big( I - \frac{2\mathbf{u}\mathbf{u}^{\mathsf T}}{s - 1} \big)$ olduğunu gösterin.
2. Bu matrisi ve @eq:tgt-double-cover-det determinantını, $[-3, 3]^2$ içindeki, $\lvert s - 1 \rvert \ge 0.2$ olan $1000$ rastgele noktada `Jacobian` ile karşılaştırın. $\mathbf{u} = (2, 0)$ ve $(0.5, 0)$ noktalarında determinantlar nedir?
3. `Pushforward` ile $\partial/\partial u^1$ koordinat vektörünün $\mathbf{u} = (2, 0)$ noktasındaki $d\pi$ görüntüsünü bulun. Cevapta neden yalnızca birinci bileşen var?
:::

::: exercise exr:tgt-lean {level=2 lean=true}
Mathlib'de manifoldlar arasındaki bir dönüşümün bir noktadaki diferansiyeli, teğet uzaylar arasında sürekli bir doğrusal dönüşüm olan `mfderiv` ile gösterilir. $\mathbb{R}$'nin birim dönüşümünün $0$ noktasındaki diferansiyelinin birim dönüşüm olduğunu gösterin.

```lean
open Manifold in
example : mfderiv 𝓘(ℝ, ℝ) 𝓘(ℝ, ℝ) (id : ℝ → ℝ) 0 = ContinuousLinearMap.id ℝ ℝ := by
  sorry
```
:::

::: lean exr:tgt-lean
:::
