---
title: "Alıştırmalar"
source: content/C8-classical-mechanics/01-newton-two-body/exercises.md
source_hash: "65345466"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:nwtn-center-of-mass {level=1}
Kütleleri $1$, $2$ ve $3$ olan üç nokta $(0, 0, 0)$, $(3, 0, 0)$ ve $(0, 2, 0)$'dan $(1, 0, 0)$, $(0, 1, 0)$ ve $(0, 0, 1)$ hız vektörleriyle başlıyor. Kuvvetleri zıt çiftler hâlinde gelen kapalı bir sistem oluşturuyorlar. Her $t$ anındaki kütle merkezlerini bulun.
:::

::: exercise exr:nwtn-escape-speed {level=1}
$m = k = 1$ olsun. $r = 4$'teki kurtulma hızını bulun. Bir nokta $r = 4$'ten, merkezden geçen doğrunun dışındaki bir yönde $1$ hızıyla başlıyor. Merkezden uzaktaki hızını bulun.
:::

::: exercise exr:nwtn-circular-energy {level=1}
Kepler probleminde yarıçapı $r_0$ olan çembersel bir yörünge için $E = U/2 = -k/(2r_0)$ olduğunu ve kinetik enerjisinin $-E$ olduğunu gösterin.
:::

::: exercise exr:nwtn-equal-masses {level=1}
Kütlesi $m$ olan iki nokta birbirini $U = -Gm^2/r$ ile çekiyor. İkisi, kütle merkezlerinin etrafında, yarıçapı $R$ olan aynı çember üzerinde dolanıyor. Periyodun $4\pi\sqrt{R^3/(Gm)}$ olduğunu gösterin.
:::

::: exercise exr:nwtn-central-planar {level=2}
@prop:nwtn-central-planar önermesinin 3. maddesini ispatlayın: $\mathbf{M} = \mathbf{0}$ ise hareket, $\mathbf{0}$'dan geçen bir doğru üzerindedir.
:::

::: exercise exr:nwtn-third-law {level=2}
@prop:nwtn-third-law önermesindeki $T = 2\pi\sqrt{ma^3/k}$ eşitliğini @cor:nwtn-areal sonucundan ve elipsin $\pi ab$ alanından ispatlayın.
:::

::: exercise exr:nwtn-hyperbola {level=2}
@fig:nwtn-conics içinde $v = 1.6$ olan başlangıç bir hiperbol verir. $E$'yi, $e$'yi, merkezden uzaktaki $v_\infty$ hızını ve $M/v_\infty$ çarpma parametresini bulun. Hız vektörünün, $\sin(\chi/2) = 1/e$ olan $\chi$ açısı kadar döndüğünü gösterin ve $\chi$'yi hesaplayın.
:::

::: exercise exr:nwtn-virial {level=2}
$M > 0$ olan sınırlı bir Kepler yörüngesi için $\langle f \rangle$, $f$'nin bir periyot üzerindeki ortalaması olsun. $2\langle \frac12 m\lvert\mathbf{x}'\rvert^2 \rangle = -\langle U \rangle$ olduğunu göstermek için $m\,\mathbf{x} \cdot \mathbf{x}'$'nün türevini alın. Örnek yörünge için iki ortalamayı da bulun.
:::

::: exercise exr:nwtn-galilean-dimension {level=2}
@eq:nwtn-galilean dönüşümü için $g(s, \mathbf{u}, \mathbf{b}, R)$ yazın. $g(s, \mathbf{u}, \mathbf{b}, R) \circ g(s', \mathbf{u}', \mathbf{b}', R')$'nün ve $g(s, \mathbf{u}, \mathbf{b}, R)^{-1}$'in parametrelerini bulun. (G4, @prop:sie-orthogonal-group) ile, Galilei grubunun, çarpımın ve tersin üzerinde pürüzsüz olduğu 10 boyutlu bir manifold olduğunu gösterin.
:::

::: exercise exr:nwtn-quartic {level=2}
Bir birim kütle $U(x) = x^4/4$ içinde $E = 1/4$ ile hareket ediyor. Periyodunun $4K(1/\sqrt2)$, yani @prop:nwtn-pendulum-period önermesindeki, genliği $\pi/2$ olan sarkacın periyodu olduğunu gösterin. $x = \cos\varphi$ koyun.
:::

::: exercise exr:nwtn-runge-lenz {level=3}
@thm:nwtn-runge-lenz teoreminin 1. maddesini ispatlayın. (A1, @exr:double-cross) alıştırmasının $\mathbf{a} \times (\mathbf{b} \times \mathbf{c}) = \mathbf{b}(\mathbf{a} \cdot \mathbf{c}) - \mathbf{c}(\mathbf{a} \cdot \mathbf{b})$ kuralını kullanın.
:::

::: exercise exr:nwtn-pendulum-elliptic {level=3}
$T(A) = 4K(\sin(A/2))$, @prop:nwtn-pendulum-period önermesindeki gibi olsun. $T$'nin $(0, \pi)$ üzerinde artan olduğunu, $T(A) > 2\pi$ olduğunu, $A \to \pi$ iken $T(A) \to \infty$ olduğunu ve $T(A) = 2\pi(1 + A^2/16) + O(A^4)$ olduğunu gösterin.
:::

::: exercise exr:nwtn-rosette {level=3}
$k > 0$ ile $U = -k/r + c/r^2$ ve $M^2 + 2mc > 0$ olsun. $u = 1/r$'nin, $\gamma^2 = 1 + 2mc/M^2$ ile $\ddot u + \gamma^2 u = mk/M^2$ denklemini çözdüğünü gösterin. Çember olmayan sınırlı bir yörüngede en yakın noktanın her turda $2\pi/\gamma - 2\pi$ kadar döndüğünü gösterin. @fig:nwtn-rosette içindeki alan için $\gamma^2$'yi, $r_{\max}$'ı ve bu açıyı bulun.
:::

::: exercise exr:nwtn-kepler-contraction {level=3}
$0 \le e < 1$ ve $\varphi(u) = \ell + e\sin u$ olsun. $\lvert \varphi(u) - \varphi(v) \rvert \le e\lvert u - v \rvert$ olduğunu ve $u_{j+1} = \varphi(u_j)$'nin, her $u_0$'dan başlayarak Kepler denkleminin $u^*$ çözümüne yakınsadığını gösterin. $u_0 = \ell$ için $\lvert u_j - u^* \rvert \le e^{j+1}$ olduğunu gösterin. $e = 0.44$ iken $10^{-12}$ için bu sınır kaç adım gerektirir?
:::

::: exercise exr:nwtn-bertrand {level=4 source=bertrand1873}
@thm:nwtn-bertrand teoremini [@arnold1989, §8]'in ipuçlarını izleyerek ispatlayın. $m = 1$ ve $W(x) = x^2/2 + U(M/x)$ olsun.

1. $W(x_1) = W(x_2) = E$ olmak üzere, bir en yakın noktadan bir sonrakine kadar olan açının $\Phi = 2\int_{x_1}^{x_2} dx/\sqrt{2(E - W(x))}$ olduğunu gösterin.
2. Yarıçapı $r$ olan çembere yakın yörüngeler için bunun $\Phi_c = 2\pi\sqrt{U'/(3U' + rU'')}$'ye gittiğini gösterin.
3. $M > 0$ olan bütün sınırlı yörüngeler kapandığında, hepsinin çember olmadığını ve $\Phi$'nin hepsi için aynı olduğunu verilmiş kabul edin. $\alpha > -2$, $\alpha \ne 0$ ile $U = ar^\alpha$ ya da $U = b\log r$ olduğunu ve $\Phi_c = 2\pi/\sqrt{\alpha + 2}$ olduğunu gösterin.
4. $\alpha > 0$ için $E \to \infty$ iken $\Phi \to \pi$ olduğunu, $\alpha < 0$ için de $E \to 0$ iken $\Phi \to 2\pi/(2 + \alpha)$ olduğunu gösterin. Sonuca varın.
:::

::: exercise exr:nwtn-newton-areas {level=4 source=newton1687}
Newton alanlar yasasını bir çokgenle ispatladı [@newton1687, I. Kitap, Önerme 1]. Bir cisim $h$ süresi boyunca düzgün hareket eder, $\mathbf{0}$ merkezine doğru bir itme alır, yeniden düzgün hareket eder ve böyle sürer: $c_j$ sayılarıyla $\mathbf{x}_{j+1} = \mathbf{x}_j + h\mathbf{v}_j$ ve $\mathbf{v}_j = \mathbf{v}_{j-1} + c_j\mathbf{x}_j$.

1. $\mathbf{x}_j \times \mathbf{v}_j$'nin bütün $j$'ler için aynı olduğunu, dolayısıyla $\mathbf{0}\mathbf{x}_j\mathbf{x}_{j+1}$ üçgenlerinin alanlarının eşit olduğunu gösterin.
2. Akıl yürütmenin, paralel doğrularla ve tabanları ile yükseklikleri eşit üçgenlerle yapılan, Newton'daki biçimini verin.
3. Karşıtını pürüzsüz durumda ispatlayın (I. Kitap, Önerme 2): $\mathbf{M}$ sabit ve $\mathbf{x} \ne \mathbf{0}$ ise kuvvet $\mathbf{x}$'e paraleldir.
:::

::: exercise exr:nwtn-compute {level=2 compute=true}
`kepler` paketinin `OrbitElements` ve `Step` fonksiyonlarıyla örnek yörüngeyi, $h = T/1000$ ve $h = T/4000$ ile, on periyot boyunca hesaplayın. $T = 14.993321$ olduğunu kontrol edin; $\mathbf{A}$'daki ve $E$'deki en büyük değişimi ve on periyot sonra başlangıca olan uzaklığı bulun. Bunlar $h$ ile nasıl ölçeklenir?
:::

::: exercise exr:nwtn-lean-torque {level=2 lean=true}
Mathlib'de `crossProduct x y`, `x y : Fin 3 → ℝ`'nin vektörel çarpımıdır, `x` ve `y`'ye göre çift doğrusaldır ve `cross_self`, `crossProduct x x = 0` der. @prop:nwtn-central-planar önermesinin $\mathbf{x} \times (c\mathbf{x}) = \mathbf{0}$ adımını ispatlayın.

```lean
example (x : Fin 3 → ℝ) (c : ℝ) : crossProduct x (c • x) = 0 := by
  sorry
```
:::

::: lean exr:nwtn-lean-torque
:::
