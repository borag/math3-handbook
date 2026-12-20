---
title: Alıştırmalar
source: content/C1-numerical-analysis/11-multistep-methods/exercises.md
source_hash: "b36344b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lmm-ab2 {level=1}
AB2'nin katsayılarını @eq:lmm-ab ile türetin: $f$'yi $t_n$ ve $t_{n + 1}$ noktalarında interpole edin ve $[t_{n + 1}, t_{n + 2}]$ aralığı üzerinde integral alın. Sonra @prop:lmm-adams-coefficients içindeki $\gamma_2$ değerini hesaplayın.
:::

::: exercise exr:lmm-am-polys {level=1}
AM2 ve AM3 için $\rho$ ve $\sigma$ polinomlarını yazın ve iki yöntemin de tutarlı olduğunu kontrol edin.
:::

::: exercise exr:lmm-consistency-three {level=1}
Bu yöntemlerden hangileri tutarlı, hangileri sıfır kararlıdır?

1. $y_{n + 2} - y_n = 2h f_{n + 2}$.
2. $y_{n + 3} - y_n = 3h f_{n + 1}$.
3. $y_{n + 2} - 2 y_{n + 1} + y_n = h (f_{n + 1} - f_n)$.
:::

::: exercise exr:lmm-bdf2-roots {level=1}
BDF2 için $\rho$ polinomunun köklerini bulun. BDF2'nin indirgeme bağıntısını $y' = 0$, $y_0 = 1$ ve $y_1 = 1 + \varepsilon$ için çözün ve $y_n$ değerinin limitini bulun.
:::

::: exercise exr:lmm-leapfrog-order {level=2}
$y_{n + 2} - y_n = 2h f_{n + 1}$ açık orta nokta kuralı için $C_0, \dots, C_3$ değerlerini hesaplayın. Yöntemin mertebesini ve hata sabitini verin ve yöntemin sıfır kararlı olup olmadığına karar verin.
:::

::: exercise exr:lmm-error-constants {level=2}
AB2 ve AM2'nin hata sabitlerini @eq:lmm-constants ile hesaplayın ve @fig:lmm-adams-errors içindeki mertebe 2 doğrularının arasındaki 5 çarpanını bunlarla açıklayın.
:::

::: exercise exr:lmm-double-root {level=2}
$x_{n + 2} - 2 x_{n + 1} + x_n = 0$ denkleminin genel çözümünü ve $x_0 = 1$, $x_1 = 1.1$ olan çözümünü bulun. Sonra $\rho(\zeta) = (\zeta - 1)^{2}$ olan yöntemin neden yakınsayamayacağını açıklayın.
:::

::: exercise exr:lmm-milne-stable {level=2}
Milne-Simpson yönteminin sıfır kararlı olduğunu gösterin. Sonra $\rho(\zeta) - h \lambda \sigma(\zeta)$ polinomunun iki kökünü $h \lambda$ cinsinden birinci mertebeye kadar bulun.
:::

::: exercise exr:lmm-pece2 {level=2}
$y' = -y$, $h = 0.1$, $y_0 = 1$, $y_1 = e^{-0.1}$ için AB2 ve AM2 ile bir PECE adımı yapın. Milne'in @eq:lmm-milne ile verilen kestirimini $y_2$'nin gerçek hatasıyla karşılaştırın.
:::

::: exercise exr:lmm-bdf3 {level=2}
BDF3'ü @eq:lmm-bdf ile türetin ve @eq:lmm-constants ile mertebesinin 3, hata sabitinin $-\frac{1}{4}$ olduğunu kontrol edin.
:::

::: exercise exr:lmm-barrier-compute {level=2 compute=true}
`examples/C1/multistep/` içindeki `New`, `Order`, `ErrorConstant`, `RootCondition`, `AdamsMoulton` ve `BDF` fonksiyonlarını kullanın.

1. $y_{n + 3} - y_n = \frac{3h}{8} (f_{n + 3} + 3 f_{n + 2} + 3 f_{n + 1} + f_n)$ yönteminin mertebesini ve hata sabitini bulun.
2. Mertebesi 6 olan kapalı 3 adımlı yöntem ile mertebesi 7 olan açık 4 adımlı yöntem için mertebe koşullarını kesirlerle, kesin olarak çözün ve ikisinin de sıfır kararlı olmadığını kontrol edin.
3. AM5 (4 adımlı) ve BDF4'ün mertebelerini bulun ve ikisinin de engeli sağladığını kontrol edin.
:::

::: exercise exr:lmm-repeated-root {level=3}
@thm:lmm-difference-equation teoremini Jordan biçimini kullanmadan ispatlayın. $\zeta$, katlılığı $m > l$ olan bir kök olduğunda $n^{l} \zeta^{n}$ dizisinin @eq:lmm-difference denklemini çözdüğünü ve $k$ dizinin doğrusal bağımsız olduğunu gösterin.
:::

::: exercise exr:lmm-explicit-two {level=3}
Açık 2 adımlı yöntemler arasında mertebesi 3 olan tek bir yöntemin, yani @prop:lmm-unstable-example önermesindeki yöntemin bulunduğunu ve sıfır kararlı her açık 2 adımlı yöntemin mertebesinin en çok 2 olduğunu gösterin.
:::

::: exercise exr:lmm-wrong-equation {level=3}
$\rho(1) = 0$ olsun, $\rho$ kök koşulunu sağlasın ve $\sigma(1) \ne 0$ olsun. $(\rho, \sigma)$ yönteminin $K = \sigma(1)/\rho'(1)$ olmak üzere $y' = K f(t, y)$ denkleminin çözümüne yakınsadığını gösterin ve bunu $y_{n + 2} - y_n = h f_{n + 1}$ yöntemine uygulayın.
:::

::: exercise exr:lmm-leapfrog {level=3}
Açık orta nokta kuralını $y' = -y$, $y(0) = 1$ problemine uygulayın. $\zeta^{2} + 2h \zeta - 1$ polinomunun $\zeta_1, \zeta_2$ köklerini bulun, $\zeta_2 \approx -e^{h}$ olduğunu gösterin ve hesaplanan çözümün neden $e^{t}$ gibi büyüyen bir genlikle salındığını açıklayın. Bunu Go koduyla $h = 0.01$ için $t = 20$'ye kadar kontrol edin.
:::

::: exercise exr:lmm-dahlquist {level=4 source=dahlquist1956}
Dahlquist'in makalesinde mertebe engelinin ispatını okuyun. @sec:lmm-first-barrier kısmında taslağı verilen genel ispatı, $z / \log \frac{1 + z}{1 - z}$ ifadesinin katsayılarının işaretleri dahil, tamamlayın.
:::

::: exercise exr:lmm-adams-history {level=4 source=bashforth1883}
Adams yöntemini, Bashforth'un 1883 tarihli sıvı damlaları hakkındaki kitabında anlattı. Hangi mertebeyi kullandığını ve yöntemi nasıl başlattığını bulun ve formüllerini [@hairer1993, Bölüm III] içindeki Adams yöntemlerinin geriye doğru fark biçimiyle karşılaştırın.
:::

## Konuşalım

- @fig:lmm-opening içindeki yöntemin yerel hatası AB2'den küçüktür, ama yöntem başarısız olur. Bunu bir yöntemin mertebesine güvenen birine nasıl açıklarsınız?
- Sıfır kararlılık yalnızca $\rho$ polinomuna bağlıdır, mertebe ise $\rho$ ve $\sigma$ polinomlarına bağlıdır. Engel neden yine de ikisini birden içerir?
- Bir meslektaşınız Milne-Simpson yöntemini çözümleri sönen bir problemde çalıştırıyor ve çalışmanın sonlarına doğru çılgınca salınımlar görüyor. Ona ne önerirsiniz?
- Küçük proje: Milne tekniğiyle adım uzunluğu kontrolü yapan ve adımı interpolasyonla değiştiren bir Adams PECE kodu yazın ve onu $e = 0.5$ ve $e = 0.9$ için Kepler probleminde Dormand-Prince ile karşılaştırın.
