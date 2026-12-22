---
title: Alıştırmalar
source: content/C1-numerical-analysis/12-stiffness/exercises.md
source_hash: "e998a388"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:stf-three-r {level=1}
Açık Euler, kapalı Euler ve yamuk yönteminin kararlılık fonksiyonu $R(z)$'yi, hem yöntemlerin kendilerinden hem de tablolarından @eq:stf-stability-function ile bulun.
:::

::: exercise exr:stf-euler-step {level=1}
Açık Euler, $y' = -100 \, y$ denklemine uygulanıyor. Hesaplanan çözümün büyümediği en büyük $h$ adımını ve işaret değiştirmediği en büyük adımı bulun.
:::

::: exercise exr:stf-ab2-poly {level=1}
AB2'nin $\rho(\zeta) - z \sigma(\zeta)$ kararlılık polinomunu yazın ve $z = -1$ için köklerini bulun. $z = -1$, AB2'nin bölgesinde mi?
:::

::: exercise exr:stf-midpoint {level=1}
$y_1 = y_0 + h f(t_0 + \frac{1}{2} h, y_0 + \frac{1}{2} h f(t_0, y_0))$ ile verilen açık orta nokta yöntemi A-kararlı mıdır? @sec:stf-implicit-rk kısmındaki kapalı orta nokta kuralı A-kararlı mıdır?
:::

::: exercise exr:stf-rk4-r {level=2}
RK4 için $R(z)$'yi tablosundan @eq:stf-stability-function ile hesaplayın. Sonra gerçek eksen üzerindeki kararlılık aralığının sol ucunu üç basamak doğrulukla bulun.
:::

::: exercise exr:stf-trapezoid-l {level=2}
Yamuk yönteminin A-kararlı olduğunu ama L-kararlı olmadığını gösterin. Yöntemi $y(0) = 2$ ve $h = 0.1$ ile $y' = -10^{4} (y - \cos t) - \sin t$ denklemine uygulayın ve ilk beş adımdaki hatayı anlatın.
:::

::: exercise exr:stf-am1-locus {level=2}
AM1'in, yani tek adımlı bir “çok adımlı yöntem” olarak yazılan kapalı Euler yönteminin, sınır eğrisini bulun. Eğrinin hangi tarafı mutlak kararlılık bölgesidir?
:::

::: exercise exr:stf-bdf2-a-stable {level=2}
BDF2'nin sınır eğrisinin $\operatorname{Re} z(\theta) = (1 - \cos \theta)^{2}$ koşulunu sağladığını gösterin. BDF2'nin A-kararlı olduğu sonucuna varmak için @prop:stf-boundary-locus önermesini kullanın.
:::

::: exercise exr:stf-gauss-one {level=2}
@def:stf-collocation tanımından tek aşamalı Gauss yöntemini bulun ve bunun kapalı orta nokta kuralı olduğunu gösterin. Mertebesi nedir?
:::

::: exercise exr:stf-rk4-robertson {level=2}
$t = 40$ anında @eq:stf-robertson denkleminin çözümü $y \approx (0.7158, \, 9.186 \cdot 10^{-6}, \, 0.2842)$'dir. Orada Jacobi matrisini yazın ve özdeğerlerini bulun. RK4'ün en büyük kararlı adımını ve bu adım bütün aralıkta geçerli olsaydı $[0, 40]$ üzerindeki RK4 adımlarının sayısını kestirin.
:::

::: exercise exr:stf-robertson-compute {level=2 compute=true}
`examples/C1/stiff/` içinden `Radau`, `BDF2`, `Robertson`, `RobertsonJac` ve `examples/C1/ode/` içinden `DoPri` kullanın.

1. @eq:stf-robertson denklemini $[0, 40]$ üzerinde Radau IIA ve BDF2 ile $10^{-6}$ ve $10^{-8}$ bağıl toleranslarında, Dormand-Prince ile de $10^{-6}$ toleransında çözün. Adımları, değerlendirmeleri ve reddedilen adımları kaydedin.
2. Kapalı yöntemlerin her birinin adım sayısının tolerans ile mertebesine göre nasıl değiştiğini açıklayın.
:::

::: exercise exr:stf-explicit-bound {level=3}
@thm:stf-explicit-not-a-stable, açık Runge-Kutta yönteminin bölgesinin sınırlı olduğunu söyler. Bunu nicel hâle getirin: $s$ aşamalı ve mertebesi en az 1 olan açık bir yöntem $[-\beta, 0]$ gerçek aralığında kararlıysa $\beta \le 2 s^{2}$ olur. $T_s$ Chebyshev polinomu olmak üzere $R(z) = T_s(1 + z/s^{2})$ fonksiyonunun bu sınıra ulaştığını gösterin.
:::

::: exercise exr:stf-pade {level=3}
$s$ aşamalı bir kolokasyon yönteminin kararlılık fonksiyonunun, payının ve paydasının derecesi en çok $s$ olan bir rasyonel fonksiyon olduğunu gösterin. Gauss yöntemi için bunun $e^{z}$'nin $s$ ve $s$ dereceli Padé yaklaşımı, Radau IIA için $s - 1$ ve $s$ dereceli Padé yaklaşımı olduğunu gösterin.
:::

::: exercise exr:stf-barrier-two {level=3}
@thm:stf-second-barrier teoremini $k = 2$ için elle ispatlayın. Mertebesi en az 3 olan kapalı 2 adımlı yöntemlerin $\rho(\zeta) = (\zeta - 1)(\zeta - a)$, $\sigma(\zeta) = \frac{1}{12} ((5 + a) \zeta^{2} + 8 (1 - a) \zeta - (1 + 5 a))$ olduğunu ve sıfır kararlı olanlardan hiçbirinin A-kararlı olmadığını gösterin.
:::

::: exercise exr:stf-bdf3-angle {level=3}
BDF3'ün $\alpha$ açısını sınır eğrisinden hesaplayın. $\lvert \arg(-z(\theta)) \rvert$ değerinin en küçük olduğu $\theta$ değerini ve oradaki $z$ noktasını bulun.
:::

::: exercise exr:stf-dahlquist {level=4 source=dahlquist1963}
Dahlquist'in 1963 tarihli makalesini okuyun. İkinci engel için ispatını @sec:stf-second-barrier kısmındaki altı adımla karşılaştırın ve pozitif gerçek kısımlı fonksiyonların bir özelliğini kullandığı yeri bulun.
:::

::: exercise exr:stf-order-stars {level=4 source=wanner1978}
Wanner, Hairer ve Nørsett'in $e^{z}$'nin hangi Padé yaklaşımlarının A-kararlı olduğuna karar vermek için mertebe yıldızlarını nasıl kullandığını okuyun. Pay derecesi 0 ve payda derecesi 3 olan yaklaşım için argümanlarını açıklayın ve onun mertebe yıldızını çizin.
:::

## Konuşalım

- @fig:stf-opening içindeki resim, açık çiftin pürüzsüz bir çözüm üzerinde 30217 adım attığını gösteriyor. Daha küçük bir toleransın bunu neden düzeltmediğini bir meslektaşınıza nasıl açıklarsınız?
- İkinci engel çok adımlı yöntemler için geçerlidir ama kapalı Runge-Kutta yöntemleri için geçerli değildir. Runge-Kutta yöntemleri yüksek mertebeden A-kararlılık için ne bedel öder?
- Yamuk yöntemi katı bir problem için iyi bir seçim midir? L-kararlı olmaması ne zaman önem kazanır?
- Küçük proje: BDF koduna adım uzunluğu kontrolü ve BDF1'den BDF5'e mertebe değişimi ekleyin. Onu Robertson problemi ve $N = 100$ için @eq:stf-heat ısı denklemi üzerinde Radau IIA ile karşılaştırın.
