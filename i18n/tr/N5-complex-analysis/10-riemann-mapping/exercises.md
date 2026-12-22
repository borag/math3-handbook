---
title: Alıştırmalar
source: content/N5-complex-analysis/10-riemann-mapping/exercises.md
source_hash: "c8e19462"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rmt-locally-bounded {level=1}
Bu ailelerden hangileri $\mathbb{D}$ üzerinde yerel sınırlıdır? (a) $\{ z^n : n \ge 1 \}$; (b) $\{ n z^n : n \ge 1 \}$; (c) $\{ n z : n \ge 1 \}$; (d) $|c| \le 1$ olmak üzere $\frac{c}{1 - z}$ dönüşümleri.
:::

::: exercise exr:rmt-normal-which {level=1}
$\{ z^n : n \ge 1 \}$ ailesinin $\mathbb{D}$ üzerinde normal olduğunu ve $\{ |z| > 1 \}$ üzerinde normal olmadığını gösterin. Aile $D(1, \frac12)$ diski üzerinde normal midir?
:::

::: exercise exr:rmt-half-planes {level=1}
$\{ \operatorname{Re} z > 0 \}$ sağ yarı düzleminin taban noktası $1$ olan Riemann dönüşümünü bulun. Onun $1$ noktasındaki konform yarıçapını @eq:rmt-conformal-radius içindeki sınırlarla karşılaştırın.
:::

::: exercise exr:rmt-bounded-compact {level=2}
$U$ bir bölge olsun. $\{ f \in H(U) : \text{her } z \in U \text{ için } |f(z)| \le 1 \}$ kümesinin, @eq:rmt-metric metriğiyle $H(U)$ içinde kompakt bir alt küme olduğunu gösterin.
:::

::: exercise exr:rmt-slit-plane {level=2}
Esas karekök alınarak $f(z) = \frac{\sqrt{z} - 1}{\sqrt{z} + 1}$ dönüşümünün, $\mathbb{C} \setminus (-\infty, 0]$ bölgesinin taban noktası $1$ olan Riemann dönüşümü olduğunu ve $f'(1) = \frac14$ olduğunu gösterin.
:::

::: exercise exr:rmt-plane-not-disc {level=2}
1. Liouville teoremini kullanarak $\mathbb{C}$'nin $\mathbb{D}$'ye konform denk olmadığını gösterin.
2. $\mathbb{D} \setminus \{ 0 \}$ kümesinin $\mathbb{D}$'ye konform denk olmadığını gösterin. İpucu: $g \colon \mathbb{D} \setminus \{ 0 \} \to \mathbb{D}$ konform dönüşümünü $0$ noktasına genişletin.
:::

::: exercise exr:rmt-positive-real {level=2}
$\mathcal{P}$, $\mathbb{D}$ üzerinde $\operatorname{Re} f > 0$ ve $f(0) = 1$ koşullarını sağlayan holomorf $f$ fonksiyonlarının ailesi olsun. $f \in \mathcal{P}$ için $|f(z)| \le \frac{1 + |z|}{1 - |z|}$ olduğunu ve $\mathcal{P}$'nin normal bir aile olduğunu gösterin.
:::

::: exercise exr:rmt-annulus {level=2}
$A = \{ 1 < |z| < 2 \}$ olsun. @thm:rmt-simply-connected teoremini kullanmadan, $A$ üzerinde $g(z)^2 = z$ olan holomorf bir $g$ bulunmadığını gösterin. İpucu: $g'/g$ ifadesinin $|z| = \frac32$ çemberi boyunca integralini alın.
:::

::: exercise exr:rmt-conformal-radius {level=2}
(a) $\{ 0 < \operatorname{Im} z < \pi \}$ şeridinin $\frac{i\pi}{2}$ noktasındaki ve (b) $\{ \operatorname{Re} z > 0, \operatorname{Im} z > 0 \}$ çeyrek düzleminin $1 + i$ noktasındaki Riemann dönüşümünü ve konform yarıçapını bulun. @eq:rmt-conformal-radius içindeki sınırları kontrol edin.
:::

::: exercise exr:rmt-real-symmetric {level=2}
$U \ne \mathbb{C}$ basit bağlantılı olsun ve her $z \in U$ için $\bar z \in U$ olsun. $a \in U$ gerçek bir sayı olsun. Taban noktası $a$ olan Riemann dönüşümünün $f(\bar z) = \overline{f(z)}$ koşulunu sağladığını ve $f$'nin $U \cap \mathbb{R}$ üzerinde gerçek olduğunu gösterin.
:::

::: exercise exr:rmt-montel-converse {level=2}
$H(U)$ içindeki normal bir ailenin yerel sınırlı olduğunu gösterin.
:::

::: exercise exr:rmt-vitali {level=3}
$U$ bir bölge olsun ve $(f_n)$, $H(U)$ içinde yerel sınırlı bir dizi olsun. $U$ içinde bir yığılma noktası bulunan bir $E \subseteq U$ kümesinin her $z$ noktasında $\lim f_n(z)$ değerinin var olduğunu varsayın. $(f_n)$ dizisinin $U$ üzerinde yerel düzgün yakınsadığını gösterin. Bu, Vitali teoremidir.
:::

::: exercise exr:rmt-automorphisms {level=3}
$U \ne \mathbb{C}$ basit bağlantılı olsun, $a \in U$ olsun ve $f$, taban noktası $a$ olan Riemann dönüşümü olsun.

1. $U$'nun otomorfizmalarının, $T$ bir $\mathbb{D}$ otomorfizması olmak üzere $f^{-1} \circ T \circ f$ biçimindeki dönüşümler olduğunu gösterin.
2. $S(a) = a$ olan bir $S$ otomorfizmasının, bir gerçek $\theta$ için $f^{-1}(e^{i\theta} f)$ olduğunu ve ayrıca $S'(a) > 0$ ise $S$'nin birim dönüşüm olduğunu gösterin.
3. $U$'nun otomorfizmalarının $U$ üzerinde geçişli etki ettiğini gösterin.
:::

::: exercise exr:rmt-quarter {level=4 source=bieberbach1916}
Bu alıştırma Koebe çeyrek teoremini ispatlar.

1. $g(z) = z + b_0 + \sum_{n \ge 1} b_n z^{-n}$, $\{ |z| > 1 \}$ üzerinde birebir ve holomorf olsun. $|z| = r > 1$ çemberinin görüntüsü, alanı $\frac{1}{2i} \oint \bar g \, dg$ olan bir bölgeyi sınırlar. Bu alanın $\pi \big( r^2 - \sum_n n |b_n|^2 r^{-2n} \big)$ olduğunu gösterin ve $\sum_n n |b_n|^2 \le 1$ sonucunu çıkarın.
2. $f(z) = z + a_2 z^2 + \dots$, $\mathbb{D}$ üzerinde yalınkat olsun. $h(z) = z \sqrt{f(z^2)/z^2}$ fonksiyonunun yalınkat olduğunu ve $h(-z) = -h(z)$ sağladığını, yani bir tek fonksiyon olduğunu gösterin; $|a_2| \le 2$ bulmak için madde 1'i $g(z) = 1/h(1/z)$ fonksiyonuna uygulayın.
3. $w \notin f(\mathbb{D})$ olsun. Madde 2'yi $\frac{w f}{w - f}$ fonksiyonuna uygulayın ve $|w| \ge \frac14$ sonucunu çıkarın.
:::

::: exercise exr:rmt-caratheodory {level=4 source=caratheodory1913}
$U$, bir Jordan eğrisi $J$'nin içi olsun ve $g \colon \mathbb{D} \to U$ konform olsun. $|z_0| = 1$ ve $0 < \delta < 1$ olsun. $L(\rho)$, $C_\rho = \{ |z - z_0| = \rho \} \cap \mathbb{D}$ yayının $g$ altındaki görüntüsünün uzunluğu olsun.

1. $\int_\delta^{\sqrt\delta} L(\rho)^2 \frac{d\rho}{\rho} \le \pi \operatorname{area}(U)$ olduğunu gösterin ve en az bir $\rho \in (\delta, \sqrt\delta)$ için $L(\rho)^2 \le \frac{2\pi \operatorname{area}(U)}{\log(1/\delta)}$ olduğunu çıkarın.
2. Madde 1'i kullanarak $g$'nin $\mathbb{D}$ üzerinde düzgün sürekli olduğunu, böylece $\bar{\mathbb{D}}$ üzerine sürekli olarak genişletilebildiğini gösterin. Şunu kullanabilirsiniz: her $\varepsilon > 0$ için öyle bir $\eta > 0$ vardır ki, $J$ üzerinde uzaklığı $\eta$'dan küçük olan iki nokta $J$'yi iki yaya böler ve bu yaylardan birinin çapı $\varepsilon$'dan küçüktür.
:::

::: exercise exr:rmt-square-compute {level=2 compute=true}
1. $K = \int_0^1 (1 - t^4)^{-1/2} \, dt$ ve $\int_0^1 (1 + t^4)^{-1/2} \, dt$ değerlerini altı basamak doğrulukla hesaplayın ve ikincisinin $K/\sqrt{2}$ olduğunu kontrol edin. Bunu @eq:rmt-square ile açıklayın.
2. `riemannmap` Go paketini $Q$ karesi üzerinde $200$ ve $400$ adım için çalıştırın ve aralığın $\sqrt{2} K$ değerini içerdiğini kontrol edin.
3. $1 - r_n \approx C/n$ olduğunu varsayın. @sec:rmt-computing içindeki tablodan $C$ değerini ve genişliği $10^{-3}$ olan bir aralık için gereken adım sayısını tahmin edin.
:::

::: exercise exr:rmt-lean {level=2 lean=true}
Montel teoreminde kullanılan Arzelà-Ascoli teoreminin biçimini Lean ile Mathlib kullanarak ispatlayın. Kompakt bir uzay üzerinde, değerleri $\mathbb{C}$ içinde olan sınırlı sürekli fonksiyonlardan oluşan bir küme, her noktada $R$ ile sınırlı ve eş sürekli olsun. Kapanışının kompakt olduğunu gösterin. `BoundedContinuousFunction.arzela_ascoli` kullanın. Sonra, bir açık küme üzerindeki holomorf fonksiyonların yerel düzgün limitinin holomorf olduğunu `TendstoLocallyUniformlyOn.differentiableOn` ile gösterin.
:::

::: lean exr:rmt-lean
:::
