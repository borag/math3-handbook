---
title: "Alıştırmalar"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/exercises.md
source_hash: "fdf6dfd7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hmec-polar {level=1}
Kütlesi $m$ olan bir nokta düzlemde $U(r)$ potansiyel enerjisiyle hareket ediyor. Kutupsal koordinatlardaki $L$ ile başlayın. $p_r$, $p_\theta$ ve $H$'yi bulun ve Hamilton denklemlerini yazın. Hangi momentum sabittir?
:::

::: exercise exr:hmec-shifted-quadratic {level=1}
$a > 0$ olsun. $\mathbb{R}$ üzerinde $f(v) = \frac12av^2 + bv$'nin Legendre dönüşümünü bulun. Sonucun yeniden dönüşümünü alın ve karşılaştırın.
:::

::: exercise exr:hmec-natural {level=1}
$E = \sum v^i\,\partial L/\partial v^i - L$ enerji fonksiyonundan, bir doğal sistem için $H = T + U$ olduğunu gösterin. Sonra, $T_2$ $v$'ye göre bir kuadratik form ve $T_1$ $v$'ye göre doğrusal olmak üzere, $L = T_2 + T_1 - U$ için $E$'yi bulun.
:::

::: exercise exr:hmec-half-time {level=1}
$q' = p$, $p' = -\sin q - 0.2p$ sönümlü sarkacı için, durumlardan oluşan bir bölgenin alanı ne kadar süre sonra ilk değerinin yarısıdır? Cevap bölgeye bağlı mıdır?
:::

::: exercise exr:hmec-involution {level=2}
$f \colon \mathbb{R} \to \mathbb{R}$, $C^2$ sınıfından ve $f'' > 0$ olsun; $f'$ her gerçek değeri alsın. $f'(v) = p$ ile $g(p) = pv - f(v)$ tanımlayın. Türev alarak $g'(p) = v$ ve $g''(p) = 1/f''(v)$ olduğunu gösterin. Sonra, $g$ için kullanılan aynı formülün $f$'yi verdiğini gösterin.
:::

::: exercise exr:hmec-charge {level=2}
@eq:hmec-magnetic için, $t$'ye bağlı olabilen potansiyellerle, Hamilton denklemlerini yazın. Bunların $m\mathbf{x}'' = e(\mathbf{E} + \mathbf{x}' \times \mathbf{B})$ verdiğini gösterin.
:::

::: exercise exr:hmec-levels {level=2}
$T^*S^1$ silindiri üzerindeki $\{\frac12p^2 - \cos q = E\}$ kümelerini bütün gerçek $E$'ler için betimleyin. Her biri kaç yörünge içerir?
:::

::: exercise exr:hmec-linear {level=2}
$S$ sabit, simetrik bir $2n \times 2n$ matris olsun. Hamilton denklemleri $\mathbf{x}' = JS\mathbf{x}$ olacak biçimde $H$'yi bulun. $\operatorname{tr}(JS) = 0$ olduğunu ve $e^{tJS}$ akışının determinantının $1$ olduğunu gösterin.
:::

::: exercise exr:hmec-linear-term {level=2}
$\mathbb{R}^n$ üzerinde, pürüzsüz bir $A \colon \mathbb{R}^n \to \mathbb{R}^n$ dönüşümüyle $L = \frac12\lvert v\rvert^2 + A(q) \cdot v$ olsun. $L$'nin Legendre dönüşümünü ve $H$'yi bulun. Hareketler boyunca $q'' = (DA^{\mathsf T} - DA)q'$ olduğunu gösterin. $A = \nabla\chi$ ise hareketler nelerdir?
:::

::: exercise exr:hmec-scaling {level=2}
$\nu > 0$ ile $H = \frac12(p^2 + \nu^2q^2)$ olsun. $F(q, p) = (aq, p/a)$, $H$'nin hareketlerini $\frac12\nu(q^2 + p^2)$'nin hareketlerine taşıyacak biçimde $a > 0$ bulun. $E$ enerjili yörüngenin içindeki alanı bulun ve onu periyotla karşılaştırın.
:::

::: exercise exr:hmec-equations {level=3}
@thm:hmec-hamilton-equations teoreminin 1. ve 3. maddelerini diferansiyellerle ispatlayın. $dH$'yi $(t, q, v)$ değişkenlerinde, $p_i$ $\partial L/\partial v^i$ yerine geçmek üzere, $H = \sum p_iv^i - L$'den hesaplayın. Sonra onu $(t, q, p)$ değişkenlerindeki $dH$ ile karşılaştırın.
:::

::: exercise exr:hmec-recurrence {level=3}
@thm:hmec-poincare-recurrence teoremini, hacmi $1$ olan $D = \mathbb{R}^d/\mathbb{Z}^d$ simidi ve $\lvert \det D\Phi\rvert = 1$ olan, $C^1$ sınıfından birebir bir $\Phi \colon D \to D$ dönüşümü için ispatlayın. Sonra $\Phi(x) = x + \alpha$ bir öteleme olsun. Her $x$ için $\Phi^{k_i}(x) \to x$ olan $k_1 < k_2 < \cdots$ sayılarının bulunduğunu gösterin.
:::

::: exercise exr:hmec-liouville {level=3}
$H(t, q, p)$, açık bir $G \subseteq \mathbb{R}^{2n}$ kümesiyle $\mathbb{R} \times G$ üzerinde pürüzsüz olsun. $X(t)$, $\Phi_{t,s}$'nin bir $z$ noktasındaki türevi olsun. Varyasyon denklemini (@def:dep-variational) $H$'nin ikinci türevlerinin $S(t)$ matrisiyle yazın. $X^{\mathsf T}JX = J$ ve $\det X = 1$ olduğunu ispatlayın ve kompakt Jordan ölçülebilir kümeler için @thm:hmec-liouville teoreminin 2. maddesini çıkarın.
:::

::: exercise exr:hmec-damped {level=3}
@prop:hmec-damped önermesini daha güçlü bir biçimde ispatlayın. @eq:hmec-damped sistemi için $X(t) = D\Phi_t(z)$ olsun. $X^{\mathsf T}JX = e^{-ct}J$, yani $\Phi_t^*\,\omega = e^{-ct}\omega$ olduğunu gösterin. Hacmin çarpanını çıkarın.
:::

::: exercise exr:hmec-liouville1838 {level=4 source=liouville1838}
Liouville, mertebesi $n$ olan tek bir $x^{(n)} = P(t, x, x', \dots, x^{(n-1)})$ denklemini inceledi. Bunun $x(t; a_1, \dots, a_n)$ çözümü $n$ sabit içerir. $u(t)$, $i$. satır ve $k$. sütundaki elemanı $\partial x^{(i-1)}/\partial a_k$ olan determinant olsun.

1. $P$'nin türevi çözüm boyunca alınmak üzere, $u' = u\,\partial P/\partial x^{(n-1)}$ olduğunu ispatlayın.
2. $P$, $x^{(n-1)}$'i içermiyorsa $u$'nun sabit olduğunu ve sabitler $x, x', \dots, x^{(n-1)}$'in bir $t_0$ anındaki değerleriyse $u = 1$ olduğunu gösterin.
3. Doğru üzerinde $mq'' = F(t, q)$ olsun. Hareketlerin, $q$ ve $p = mq'$ düzlemindeki alanı koruduğunu çıkarın.
:::

::: exercise exr:hmec-poincare1890 {level=4 source=poincare1890}
Poincaré, üç cisim problemi üzerine olan incelemesinde, durumlardan oluşan bir kümeye, hacmi $0$ ise istisnai der. $D$ ve $\Phi$'yi @thm:hmec-poincare-recurrence teoremindeki gibi alın ve $K \subseteq D$ bir kapalı küp olsun. $A$, bütün $k \ge 1$'ler için $\Phi^k(x) \notin K$ olan $x \in K$ noktalarının kümesi olsun.

1. $A, \Phi(A), \Phi^2(A), \dots$ kümelerinin ikişer ikişer ayrık olduğunu gösterin.
2. $A$'nın her kompakt Jordan ölçülebilir alt kümesinin hacminin $0$ olduğunu gösterin.
3. $h \ge 1$ olsun. Aynı şeyi, bütün $k \ge h$'ler için $\Phi^k(x) \notin K$ koşulunu sağlayan $x \in K$ noktalarının kümesi için gösterin.
:::

::: exercise exr:hmec-compute {level=2 compute=true}
$(0, 1.4)$ merkezli, $0.5$ yarıçaplı çemberin $2000$ noktasını $q' = p$, $p' = -\sin q$'nun akışıyla $5$ anına taşıyın. Çokgenin alanını hesaplayın ve $\pi/4$ ile $10^{-4}$ duyarlıkla uyuştuğunu kontrol edin. Sonra $-0.2p$ sürtünme terimini ekleyin ve $e^{-1}\pi/4$ ile karşılaştırın.
:::

::: exercise exr:hmec-lean {level=2 lean=true}
Mathlib'de `Matrix.symplecticGroup` grubu, $AJA^{\mathsf T} = J$ olan $A$ matrislerinden oluşur. Böyle bir gerçek matrisin determinantının tersinir eleman olduğunu Lean'de ispatlayın. $A^{\mathsf T}JA = J$ olan $2 \times 2$ matrisler için determinantın $1$ olduğunu ispatlayın.
:::

::: lean exr:hmec-lean
:::
