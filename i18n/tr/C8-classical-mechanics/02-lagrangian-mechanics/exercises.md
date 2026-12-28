---
title: "Alıştırmalar"
source: content/C8-classical-mechanics/02-lagrangian-mechanics/exercises.md
source_hash: "de0edfeb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lagm-cart {level=1}
Kütlesi $m_0$ olan bir araba yatay bir ray üzerinde sürtünmesiz yuvarlanıyor. Arabaya, uzunluğu $\ell$ ve topunun kütlesi $m$ olan bir sarkaç asılı. $L$'yi arabanın $x$ konumu ve $q$ açısı cinsinden, sonra da Lagrange denklemlerini yazın. Hangi büyüklük sabittir?
:::

::: exercise exr:lagm-torus {level=1}
@eq:lagm-pendulum-charts içindeki $(\theta_1, \theta_2) \mapsto (\mathbf{X}_1, \mathbf{X}_2)$'nin, $S^1 \times S^1$ simidinden çift sarkacın konfigürasyon uzayı üzerine, pürüzsüz ve tersi pürüzsüz bir birebir örten dönüşüm verdiğini gösterin.
:::

::: exercise exr:lagm-parabola {level=1}
Kütlesi $m$ olan bir boncuk, düşey bir düzlemdeki $y = kx^2$ teli üzerinde, $y$ yukarı olmak üzere, sürtünmesiz kayıyor. $L$'yi $x$ koordinatında yazın ve hareket denklemini bulun.
:::

::: exercise exr:lagm-count {level=1}
Konfigürasyon uzayının boyutunu bulun ve genelleştirilmiş koordinatlar seçin.

1. Bir düzlemde uzunluğu sabit bir çubuk.
2. Yatay bir düzlemde verilen bir açısal hızla dönen düz bir tel üzerinde bir boncuk.
3. Uzayda üç çubukla birleştirilmiş üç nokta.
:::

::: exercise exr:lagm-spherical {level=2}
Küresel sarkaç için, @eq:lagm-spherical gereğince sabit olan $\kappa = \sin^2\theta\,\varphi'$ alınsın ve $\kappa \ne 0$ olsun. $V(\theta) = \frac{\kappa^2}{2\sin^2\theta} - \frac{g}{\ell}\cos\theta$ ile $\theta'' = -V'(\theta)$ olduğunu gösterin. Açısı sabit bir $\theta_0$ olan hareketin $\varphi'$ açısal hızını bulun. Bu hareket neden $\theta_0 < \pi/2$ gerektirir?
:::

::: exercise exr:lagm-atwood {level=2}
$m_1$ ve $m_2$ kütleleri, hafif ve sürtünmesiz bir makaradan geçen bir ipin iki ucunda asılı. İvmeyi Lagrange denkleminden bulun. Sonra ipteki gerilmeyi bulmak için @prop:lagm-constraint-force önermesini kullanın.
:::

::: exercise exr:lagm-gauge {level=2}
@prop:lagm-gauge önermesini ispatlayın.
:::

::: exercise exr:lagm-hoop {level=2}
@prop:lagm-hoop önermesini ispatlayın. Kararsız denge noktaları için @thm:phpl-energy, kararlılar için @thm:lyap-stability teoremini kullanın. $\Omega^2 = g/R$ durumunu dikkatle ele alın.
:::

::: exercise exr:lagm-lorentz {level=2}
@eq:lagm-charge-l Lagranjiyeninin Lagrange denklemlerinin $m\mathbf{x}'' = e(\mathbf{E} + \mathbf{x}' \times \mathbf{B})$ olduğunu ispatlayın.
:::

::: exercise exr:lagm-leave-sphere {level=2}
Bir nokta, yarıçapı $\ell$ olan sürtünmesiz bir kürenin tepesinde neredeyse durgun hâlden başlıyor ve aşağı kayıyor. Küre itebilir ama çekemez. Noktanın küreden ayrıldığı yerin tepeden ölçülen açısını bulmak için @eq:lagm-tension eşitliğini kullanın.
:::

::: exercise exr:lagm-coordinate-free {level=3}
@thm:lagm-coordinate-free teoremini ispatlayın. $\tilde{q} = \tau(q)$, $\tilde{v} = D\tau(q)v$ için $\partial\tilde{v}^j/\partial v^i$ ve $\frac{d}{dt}(\partial\tilde{q}^j/\partial q^i)$ ile başlayın.
:::

::: exercise exr:lagm-rolling-disk {level=3}
Yarıçapı $r$ olan dik bir disk bir düzlem üzerinde kaymadan yuvarlanıyor. Konumu, $(x, y)$ değme noktası, $\varphi$ yuvarlanmanın yönü ve $\psi$ yuvarlanmanın açısı olmak üzere, $M = \mathbb{R}^2 \times S^1 \times S^1$'deki $(x, y, \varphi, \psi)$'dir. Demek ki $x' = r\psi'\cos\varphi$ ve $y' = r\psi'\sin\varphi$'dir.

1. İzin verilen hız vektörlerini rankı $2$ olan bir $\mathcal{D}$ distribüsyonu olarak yazın ve integrallenebilir olmadığını göstermek için @thm:frb-frobenius teoremini kullanın.
2. $M$ üzerinde, izin verilen her hareket boyunca sabit olan pürüzsüz bir $f$ fonksiyonunun sabit olduğunu gösterin. Demek ki yuvarlanmadan konumlar arasında hiçbir denklem çıkmaz.
:::

::: exercise exr:lagm-foucault {level=3}
@eq:lagm-foucault denklemlerini @eq:lagm-frame-equation denkleminden türetin. Sonra onları $z = y_1 + iy_2$ ile çözün ve salınım düzleminin $-\Omega\sin\beta$ açısal hızıyla döndüğünü gösterin.
:::

::: exercise exr:lagm-time-energy {level=3}
$0 < \gamma < 2$ ve $\mathbb{R}$ üzerinde $L = e^{\gamma t}\bigl( \frac12v^2 - \frac12q^2 \bigr)$ olsun. Hareket denklemini bulun. $q = 0$ dışında hiçbir hareket boyunca $E$'nin sabit olmadığını gösterin. Sonra $E + \frac{\gamma}{2}e^{\gamma t}qq'$'nün sabit olduğunu gösterin.
:::

::: exercise exr:lagm-lagrange1788 {level=4 source=lagrange1788}
Méchanique analitique'te Lagrange her sistemin dinamiğini bir formülden elde eder. Bizim gösterimimizle formül, kısıtların izin verdiği bütün $\delta\mathbf{x}_i$ yer değiştirmeleri için
$$ \sum_{i=1}^N\bigl( m_i\mathbf{x}_i'' - \mathbf{F}_i \bigr) \cdot \delta\mathbf{x}_i = 0 $$
olduğunu söyler.

1. Bunun @eq:lagm-dalembert olduğunu gösterin.
2. $\delta$, bir $q(t, s)$ eğriler ailesinin $s$'ye göre $s = 0$'daki türevi, $\delta T$ ve $\delta U$ da $T$ ve $U$'nun değişimleri olsun. Şunu ispatlayın:
$$ \sum_i m_i\mathbf{x}_i'' \cdot \delta\mathbf{x}_i = \frac{d}{dt}\Bigl( \sum_i m_i\mathbf{x}_i' \cdot \delta\mathbf{x}_i \Bigr) - \delta T . $$
3. İki tarafı genelleştirilmiş koordinatlarla ifade edin ve Lagrange denklemlerini elde edin.
:::

::: exercise exr:lagm-cycloid {level=4 source=huygens1673}
Huygens, bir sikloit üzerindeki bir topun her genlik için aynı sürede salındığını gösterdi. Bir nokta, $y$ yukarı olmak üzere, $x = a(s + \sin s)$, $y = a(1 - \cos s)$, $-\pi < s < \pi$ üzerinde sürtünmesiz kaysın.

1. $L$'yi yazın. Koordinat olarak $\sigma = 4a\sin(s/2)$ yay uzunluğunu kullanın ve periyodu bulun.
2. Bir topu, $(0, 4a)$ sivri noktasından, uzunluğu $4a$ olan bir iplikle, $0 \le u \le \pi$ için $\bigl( \pm a(u - \sin u), \, a(3 + \cos u) \bigr)$ biçimindeki iki yanağın arasına asın. İplik bir yanak boyunca sarılır ve ondan teğet olarak ayrılır. Topun yukarıdaki sikloit üzerinde hareket ettiğini gösterin.
:::

::: exercise exr:lagm-compute {level=2 compute=true}
İki çift sarkacı $(\theta_1, \theta_2) = (2.5, 2)$ ve $(2.5 + 10^{-8}, 2)$'de durgun hâlden başlatın. Açılarının uzaklığının $10^{-2}$'den büyük olduğu ilk zamanı, $0.01$, $0.005$ ve $0.001$ adımlarıyla bulmak için `RK4` ve `DoublePendulum`'u kullanın. Aynısını $(1, 1)$ ve $(1 + 10^{-8}, 1)$ başlangıçları için $t = 40$'a kadar yapın.
:::

::: exercise exr:lagm-lean {level=2 lean=true}
$x'' = -U'(x)$ için enerjinin korunumunu Lean'de ispatlayın. Yararlı olgular `HasDerivAt.add`, `HasDerivAt.pow` ve `HasDerivAt.comp`'tur.

```lean
example (U U' x v : ℝ → ℝ) (hU : ∀ q, HasDerivAt U (U' q) q)
    (hx : ∀ t, HasDerivAt x (v t) t) (hv : ∀ t, HasDerivAt v (-U' (x t)) t) (t : ℝ) :
    HasDerivAt (fun s => v s ^ 2 / 2 + U (x s)) 0 t := by
  sorry
```
:::

::: lean exr:lagm-lean
:::
