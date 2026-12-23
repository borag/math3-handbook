---
title: Trigonometrik integraller
source: content/N5-complex-analysis/06-residues/03-res-trigonometric.md
source_hash: "c818646c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\cos \theta$ ve $\sin \theta$ içeren bir rasyonel fonksiyonun tam bir periyot üzerindeki integrali, aslında birim çember üzerinde alınan bir kontur integralidir. $z = e^{i\theta}$ çemberi üzerinde,
$$ \cos \theta = \frac12 \Big( z + \frac1z \Big) , \qquad \sin \theta = \frac{1}{2i} \Big( z - \frac1z \Big) , \qquad d\theta = \frac{dz}{iz} . $$ {#eq:res-circle-substitution}

::: proposition prop:res-trigonometric (Trigonometrik integraller) {lean="none: rests on thm:res-residue-theorem"}
$R(x, y)$, iki değişkenli bir rasyonel fonksiyon olsun ve $x^2 + y^2 = 1$ çemberi üzerinde kutbu bulunmasın. Şunu tanımlayın:
$$ F(z) = \frac1z R\Big( \frac12 \Big( z + \frac1z \Big), \frac{1}{2i} \Big( z - \frac1z \Big) \Big) . $$
O zaman
$$ \int_0^{2\pi} R(\cos \theta, \sin \theta) \, d\theta = 2\pi \sum_{|a| < 1} \operatorname{Res}(F, a) , $$ {#eq:res-trigonometric}
olur. Toplam, $F$'nin açık birim diskteki kutupları üzerinden alınır.
:::

::: proof
@eq:res-circle-substitution ve kontur integralinin tanımı (@def:cint-contour-integral) gereğince sol taraf $\oint_{C(0, 1)} \frac{1}{i} F(z) \, dz$ olur. $F$ rasyonel olduğundan sonlu sayıda kutbu vardır ve $R$ üzerindeki varsayım gereğince bunların hiçbiri çember üzerinde değildir. @eq:res-inside gereğince integral, içerideki rezidülerin toplamının $\frac{1}{i} \cdot 2\pi i$ katıdır.
:::

::: example ex:res-two-plus-cos ($1/(2 + \cos \theta)$ integrali)
Burada $F(z) = \frac1z \cdot \frac{1}{2 + \frac12 (z + 1/z)} = \frac{2}{z^2 + 4z + 1}$ olur. Kutuplar $a = -2 + \sqrt3 \approx -0.268$ ve $b = -2 - \sqrt3 \approx -3.732$ kökleridir ve yalnızca $a$ birim diskin içindedir. @eq:res-simple-pole gereğince $\operatorname{Res}(F, a) = \frac{2}{2a + 4} = \frac{2}{2\sqrt3} = \frac{1}{\sqrt3}$ bulunur. Böylece
$$ \int_0^{2\pi} \frac{d\theta}{2 + \cos \theta} = \frac{2\pi}{\sqrt3} \approx 3.6276 . $$
:::

@fig:res-trigonometric iki kutbu ve çemberi gösteriyor. $z^2 + 4z + 1$ polinomunun köklerinin çarpımı $1$'dir, bu yüzden bir kök çemberin içinde, öbürü dışındadır. Aynısı her $a > 1$ için $\frac{1}{a + \cos \theta}$ integrali için de geçerlidir. @exr:res-trig-a alıştırması bunu ele alır.

::: figure fig:res-trigonometric {fig=n5-res-trigonometric width=0.9 panels=2}
(a) Birim çember ve $F(z) = \frac{2}{z^2 + 4z + 1}$ fonksiyonunun kutupları: $-2 + \sqrt3 \approx -0.268$ kutbu içeridedir ve $\frac{1}{\sqrt3}$ rezidüsünü katar, $-2 - \sqrt3 \approx -3.732$ kutbu ise dışarıdadır. (b) $[0, 2\pi]$ üzerinde $\frac{1}{2 + \cos \theta}$ integrandı, $\frac13$ ile $1$ arasındadır. Grafiğin altındaki alan $\frac{2\pi}{\sqrt3} \approx 3.628$'tür.
:::

İntegrandda bir $\cos n\theta$ çarpanı olursa, $\frac12 (z^n + z^{-n})$ aracılığıyla $0$ noktasında mertebesi $n + 1$ olan bir kutup ortaya çıkar. Bunun yerine $\cos n\theta = \operatorname{Re} e^{in\theta}$ yazıp $z^n$'nin integralini almak daha iyidir.

::: example ex:res-cos-two-theta (Bir Fourier katsayısı)
$I = \int_0^{2\pi} \frac{\cos 2\theta}{5 - 4\cos \theta} \, d\theta$ integralini hesaplayalım. $J = \int_0^{2\pi} \frac{e^{2i\theta}}{5 - 4\cos \theta} \, d\theta$ integrali için $I = \operatorname{Re} J$ olur. $J$ için fonksiyon şudur:
$$ F(z) = \frac1z \cdot \frac{z^2}{5 - 2(z + 1/z)} = \frac{-z^2}{2z^2 - 5z + 2} = \frac{-z^2}{(2z - 1)(z - 2)} . $$
$\frac12$ kutbu çemberin içindedir ve rezidüsü $\frac{-1/4}{2 \, (\frac12 - 2)} = \frac{1}{12}$'dir. Böylece $J = \frac{2\pi}{12} = \frac{\pi}{6}$ olur. Bu sayı gerçektir, dolayısıyla $I = \frac{\pi}{6}$ ve $\int_0^{2\pi} \frac{\sin 2\theta}{5 - 4\cos \theta} \, d\theta = 0$ bulunur.
:::

Yöntem tam bir periyot ister. $[0, \pi]$ üzerinde çift olan bir integrand için, örneğin $\frac{1}{2 + \cos \theta}$ için, $[\pi, 2\pi]$ üzerinde $\theta \mapsto 2\pi - \theta$ değişken değiştirmesi uygulanırsa $[0, 2\pi]$ üzerindeki integralin yarısı elde edilir.

::: check chk:res-trigonometric
1. $\int_0^{2\pi} \frac{d\theta}{3 + \sin \theta}$ integralini $C(0, 1)$ üzerinde bir rasyonel fonksiyonun integrali olarak yazın.
2. Bunu @prop:res-trigonometric ile hesaplayın.
3. $\int_0^{\pi} \frac{d\theta}{2 + \cos \theta}$ integralini hesaplayın.
:::
