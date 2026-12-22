---
title: "Alıştırmalar"
source: content/A9-lie-algebras/12-weyl-character-formula/exercises.md
source_hash: "c422807a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:wchf-dims-sl3 {level=1}
1. $\mathfrak{sl}_3$ ve $a + b \leq 3$ olan bütün $a, b \geq 0$ için $\dim L(a, b)$'yi bulun.
2. $\tfrac12(a + 1)(b + 1)(a + b + 2)$ neden her zaman bir tam sayıdır?
:::

::: exercise exr:wchf-product-sl2 {level=1}
$\mathfrak{sl}_2$ için $x = e^{\omega_1}$ olsun.

1. $\operatorname{ch}(V(2) \otimes V(1))$'i $x$'in bir Laurent polinomu olarak yazın.
2. $V(2) \otimes V(1)$'i indirgenemez modüllere ayrıştırın.
:::

::: exercise exr:wchf-rho-g2 {level=1}
$\alpha_1$, $G_2$'nin kısa basit kökü olsun. Pozitif kökleri listeleyin ve $\rho = 5\alpha_1 + 3\alpha_2$ olduğunu gösterin. Sonra $\langle\alpha_1, \alpha_2\rangle = -1$ ve $\langle\alpha_2, \alpha_1\rangle = -3$ ile $\langle\rho, \alpha_1\rangle = \langle\rho, \alpha_2\rangle = 1$ olduğunu kontrol edin.
:::

::: exercise exr:wchf-tensor-other-side {level=2}
$\mathfrak{sl}_3$ için $L(1, 1) \otimes L(1, 0)$'ı yeniden, bu kez $L(1, 0)$'ın ağırlıklarını $(1, 1) + \rho$'ya ekleyerek ayrıştırın. Yapılan işi @ex:wchf-tensor-adjoint örneğindekiyle karşılaştırın.
:::

::: exercise exr:wchf-rho-pairs {level=2}
@prop:wchf-rho önermesini başka bir yoldan, $s_i\rho$'yu hesaplamadan ispatlayın.

1. $\beta$, $\alpha_i$ dışındaki pozitif kökleri dolaşmak üzere $\sum \langle\beta, \alpha_i\rangle = 0$ olduğunu gösterin. $\beta$'yı $s_i\beta$ ile eşleyin.
2. $\langle\rho, \alpha_i\rangle = 1$ ve $\rho = \omega_1 + \dots + \omega_\ell$ olduğunu çıkarın.
:::

::: exercise exr:wchf-casimir-lowest {level=2}
$\lambda \in \Lambda^+$ ve $w_0$, $W$'nin en uzun elemanı olsun.

1. Killing formunun Casimir elemanının $L(\lambda)$ üzerindeki değerini, ağırlığı $w_0\lambda$ olan bir $u \neq 0$ vektöründen hesaplayın. Cevabın @prop:wchf-casimir-value önermesindeki sayı olduğunu gösterin.
2. $\mathfrak{sl}_3$'ün $\operatorname{tr}(xy)$ formunun Casimir elemanını $e_1 \in \mathbb{C}^3$ vektörü üzerinde $E_{ij}$ matrislerinden hesaplayın. @eq:wchf-casimir-sl3 ile karşılaştırın.
:::

::: exercise exr:wchf-zero-weight {level=2}
$\mathfrak{sl}_3$'ün $L(1, 1)$ modülünün $0$ ağırlığının katlılığının $2$ olduğunu göstermek için Freudenthal formülünü kullanın.
:::

::: exercise exr:wchf-a2-denominator {level=2}
$A_2$ için payda özdeşliğini, çarpımı açarak ispatlayın. $a = e^{\alpha_1/2}$ ve $b = e^{\alpha_2/2}$ yazın ve altı terimin her biri için $w$ elemanını bulun.
:::

::: exercise exr:wchf-g2-dims {level=2}
$G_2$ için, altı pozitif $\alpha$ kökü ve $\lambda = 0$, $(1, 0)$, $(0, 1)$, $(2, 0)$ ve $(1, 1)$ için $(\lambda + \rho, \alpha)$ sayılarının bir tablosunu yapın. $(\alpha_1, \alpha_1) = 2$ kullanın. $7$, $14$, $27$ ve $64$ boyutlarını çıkarın.
:::

::: exercise exr:wchf-linked {level=2}
Bu alıştırma @thm:wchf-harish-chandra teoreminin bir yönünü ispatlar.

1. $\tau \in \Lambda$ ve $\alpha_i$ bir basit kök olsun; $\tau' = s_i(\tau + \rho) - \rho$ koyun. $k = \langle\tau + \rho, \alpha_i\rangle$ olmak üzere $\tau' = \tau - k\alpha_i$ olduğunu gösterin.
2. $\chi_\tau = \chi_{\tau'}$ olduğunu gösterin. $k \geq 1$ için @lem:hwm-simple-step lemmasını kullanın.
3. Her $w \in W$ ve her $\tau \in H^*$ için $\chi_\tau = \chi_{w(\tau + \rho) - \rho}$ olduğunu gösterin. Sabit tutulan $z$ için, önce $\chi_\tau(z)$'nin $\tau$'nun koordinatlarının bir polinomu olduğunu gösterin.
:::

::: exercise exr:wchf-strings {level=3}
@thm:wchf-freudenthal teoremini, @eq:wchf-trace-step yerine $\mathfrak{sl}_2$'nin modülleriyle ispatlayın. $V = L(\lambda)$, $\mu \in \Lambda$ ve $\alpha \in \Phi^+$ olsun; $e, h, f$, $\alpha$'nın üçlüsü olsun.

1. Tabanı $v_0, \dots, v_m$ olan $V(m)$'de $efv_i = (i + 1)(m - i)v_i$ olduğunu ve bu sayının, $h$'nin $v_0, \dots, v_i$ üzerindeki özdeğerlerinin toplamı olduğunu gösterin.
2. $\bigoplus_{k \in \mathbb{Z}} V_{\mu + k\alpha}$'yı $e, h, f$ altında ayrıştırın. $ef$'nin $V_\mu$ üzerindeki izinin $\sum_{k \geq 0} \langle\mu + k\alpha, \alpha\rangle\, m(\mu + k\alpha)$ olduğunu gösterin. $V_\mu$'de vektörü olmayan $V(m)$ toplam terimlerine dikkat edin.
3. Freudenthal formülünü ispatlayın.
:::

::: exercise exr:wchf-laplacian {level=3}
@thm:wchf-character-formula teoremini Verma modülleri olmadan ispatlayın. $\tfrac12\Lambda$'nın grup halkasında karmaşık katsayılarla çalışın ve $\chi = \operatorname{ch} L(\lambda)$ yazın. $\mathcal{L}(e^\mu) = (\mu, \mu)e^\mu$ ve $\nabla_\alpha(e^\mu) = (\mu, \alpha)e^\mu$ ile doğrusal dönüşümler, $B(e^\mu, e^\nu) = (\mu, \nu)e^{\mu + \nu}$ ile çift doğrusal bir dönüşüm tanımlayın.

1. $\mathcal{L}(fg) = \mathcal{L}(f)g + 2B(f, g) + f\mathcal{L}(g)$ olduğunu gösterin.
2. $G_\alpha = \sum_\mu g_\alpha(\mu)e^\mu$ olsun; burada $g_\alpha(\mu)$'ler @thm:wchf-freudenthal teoreminin ispatındaki izlerdir. $(1 - e^{-\alpha})G_\alpha = \nabla_\alpha(\chi)$ ve $(\lambda, \lambda + 2\rho)\chi = \mathcal{L}(\chi) + \sum_{\alpha \in \Phi^+} (1 + e^{-\alpha})G_\alpha$ olduğunu gösterin.
3. $\mathcal{L}(D\chi) = \lvert\lambda + \rho\rvert^2D\chi$ olduğunu çıkarın.
4. Karakter formülünü ispatlayın.
:::

::: exercise exr:wchf-q-dimension {level=3}
$\lambda \in \Lambda^+$ olsun. $L(\lambda)$'nın bir $\mu = \lambda - \sum k_i\alpha_i$ ağırlığı için $\sum k_i$'ye onun derinliği deyin. $d_j$, derinliği $j$ olan ağırlıkların katlılıklarının toplamı olsun.

1. Payda özdeşliğini $\Phi^\vee$ dual kök sistemine uygulayın ve $q \neq 1$ olan gerçek $q > 0$ için şunu ispatlayın:
$$ \sum_{j \geq 0} d_jq^j = \prod_{\alpha \in \Phi^+} \frac{1 - q^{\langle\lambda + \rho, \alpha\rangle}}{1 - q^{\langle\rho, \alpha\rangle}} . $$
2. Bir limitle @thm:wchf-dimension teoremini çıkarın.
3. $\mathfrak{sl}_3$'ün $L(2, 2)$ modülü için bütün $d_j$'leri bulun.
:::

::: exercise exr:wchf-kostant-recursion {level=3}
@prop:wchf-kostant önermesini karakter formülünden, $D$'ye bölmeden ispatlayın.

1. $\sum_{w \in W} \varepsilon(w)\,m_\lambda(\mu + \rho - w\rho)$'nun, bir $u \in W$ için $\mu + \rho = u(\lambda + \rho)$ ise $\varepsilon(u)$, değilse $0$ olduğunu gösterin.
2. $\sum_{w \in W} \varepsilon(w)\,p(\gamma - (\rho - w\rho))$'nun $\gamma = 0$ için $1$, öteki bütün $\gamma \in Q$'lar için $0$ olduğunu gösterin. Yalnızca @lem:wchf-verma-character lemmasını ve payda özdeşliğini kullanın.
3. @eq:wchf-kostant formülünün sağ tarafının 1. maddedeki özelliği taşıdığını gösterin. Önermeyi, en yüksek ağırlıktan aşağıya doğru tümevarımla çıkarın.
:::

::: exercise exr:wchf-kostant-source {level=4 source=kostant1959}
Kostant'ın makalesi katlılıkları bölüntü fonksiyonuyla ifade eder. İşte onun formülünün iki sonucu.

1. $\lambda \in \Lambda^+$ ve $\gamma = \sum k_i\alpha_i \in Q^+$ olsun ve bütün $i$ ve $j$'ler için $\langle\lambda, \alpha_j\rangle \geq k_i$ olduğunu varsayın. $m_\lambda(\lambda - \gamma) = p(\gamma)$ olduğunu gösterin. Demek ki en yüksek ağırlığın yakınında $L(\lambda)$, Verma modülüne benzer.
2. $\mathfrak{g} = \mathfrak{sl}_3$ olsun; $\lambda = (a, b)$ ve $k, l \geq 0$ olmak üzere $\mu = \lambda - k\alpha_1 - l\alpha_2$ baskın olsun. $m_\lambda(\mu) = \min(k, l, a, b) + 1$ olduğunu gösterin.
3. $L(2, 2)$'nin beş baskın ağırlığı için 2. maddeyi kontrol edin.
:::

::: exercise exr:wchf-adjoint-zero {level=4 source=freudenthal1954}
Bu alıştırma Freudenthal'in 1954 tarihli makalesindeki formülü kullanır. $\mathfrak{g}$ basit olsun, dolayısıyla $\Phi$ indirgenemezdir.

1. $\theta$ en yüksek kök olsun, dolayısıyla $\mathfrak{g} \cong L(\theta)$'dır. $\mu = 0$'daki Freudenthal formülünden $\dim H = \sum_{\alpha \in \Phi} (\alpha, \alpha)$ olduğunu gösterin ve bu eşitliği @eq:rtsp-form-as-sum eşitliğinden de ispatlayın.
2. Uzunluğu en küçük olan köklere kısa deyin. Tam olarak bir $\theta_s$ kısa kökünün baskın olduğunu gösterin.
3. $L(\theta_s)$'nin sıfırdan farklı ağırlıklarının, katlılığı $1$ olan kısa kökler olduğunu gösterin. Sonra $0$ ağırlığının katlılığının, $N_s$ kısa köklerin sayısı olmak üzere, $N_s/(1 + \langle\rho, \theta_s\rangle)$ olduğunu gösterin.
4. $B_n$, $C_n$, $F_4$ ve $G_2$ için $\dim L(\theta_s)$'yi bulun. $F_4$ için, $\rho = \tfrac12(11, 5, 3, 1)$ ile, $\pm\varepsilon_i$, $\pm\varepsilon_i \pm \varepsilon_j$ ve $\tfrac12(\pm\varepsilon_1 \pm \varepsilon_2 \pm \varepsilon_3 \pm \varepsilon_4)$ köklerini kullanın.
:::

::: exercise exr:wchf-compute {level=2 compute=true}
1. @alg:wchf-freudenthal için bir program yazın. $\mathfrak{sl}_3$'ün $L(2, 2)$ ve $L(3, 3)$ modüllerinin baskın ağırlıklarının katlılıklarını bulun. $27$ ve $64$ boyutlarını kontrol edin.
2. @alg:wchf-dimension için bir program yazın. $E_8$ için $\dim L(\omega_8)$ ve $\dim L(\omega_1)$'i bulun.
:::

::: exercise exr:wchf-lean {level=2 lean=true}
Weyl boyut formülünde $\mathfrak{sl}_3$'ün üç pozitif kökü üzerinden çarpımın $(2, 2)$'de $27$ ve $(3, 3)$'te $64$ olduğunu Lean'de ispatlayın.

```lean
import Mathlib

example :
    ((2 + 1) / 1 * ((2 + 1) / 1) * ((2 + 2 + 2) / 2) : ℚ) = 27 ∧
      ((3 + 1) / 1 * ((3 + 1) / 1) * ((3 + 3 + 2) / 2) : ℚ) = 64 := by
  sorry
```
:::
