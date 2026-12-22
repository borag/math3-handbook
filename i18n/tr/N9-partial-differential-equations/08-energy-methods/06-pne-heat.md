---
title: "Isı enerji yitirir"
source: content/N9-partial-differential-equations/08-energy-methods/06-pne-heat.md
source_hash: "a0541f1b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Isı için $\frac12 \int u^2 \, dx$'i kullanırız. Bu, $\int u \, dx$ olan ısı miktarı değildir. Poincaré eşitsizliğiyle birlikte bir hız verir.

::: proposition prop:pne-heat-decay (Azalma ve pürüzsüzleştirme) {lean="none: needs the energy identity for the heat equation on a bounded domain with the Poincare inequality, which Mathlib does not have"}
$U$ sınırlı ve sınırı pürüzsüz olsun ve $\lambda_1$ onun ilk Dirichlet özdeğeri olsun. $u$, $\bar U \times [0, T]$ üzerinde sürekli ve $\bar U \times (0, T]$ üzerinde $C^2$ sınıfından olsun; $U \times (0, T]$'de $u_t = \Delta u$, $\partial U \times [0, T]$ üzerinde $u = 0$ ve $t = 0$'da $u = g$ olsun. O zaman $0 < t \le T$ için şunlar geçerlidir:
$$ \lVert u(\cdot, t) \rVert \le e^{-\lambda_1 t} \lVert g \rVert , \qquad \int_U |\nabla u(x, t)|^2 \, dx \le \frac{\lVert g \rVert^2}{2t} . $$ {#eq:pne-heat-bounds}
:::

Demek ki $\lVert u \rVert^2$ en az $2\lambda_1$ hızıyla düşer. Özel olarak $g = 0$, $u = 0$ verir: bu sınıftan, kaynağı, sınır değerleri ve başlangıcı aynı olan iki çözüm eşittir. Maksimum ilkesi bunu daha çok fonksiyon için ispatlar (@cor:pht-uniqueness-bounded), ama hızlar ya da gradyanlar hakkında hiçbir şey söylemez. @exr:pne-heat-decay ispatı ister, fikir ise şudur. $y(t) = \lVert u(\cdot, t) \rVert^2$ ve $D(t) = D(u(\cdot, t))$ olsun. @eq:pne-heat-energy ve keskin biçimiyle $D(v) \ge \lambda_1 \lVert v \rVert^2$ Poincaré eşitsizliği (@thm:psv-eigenfunctions) gereğince $t > 0$ için $y' = -2D \le -2\lambda_1 y$'dir. $t = 0$'da türev var olmak zorunda değildir, çünkü $g$ yalnızca sürekli olabilir. Bu yüzden $[\varepsilon, t]$ üzerinde çalışılır ve $\varepsilon \to 0$ alınır; bu yalnızca $y$'nin sürekli olmasını gerektirir. İkinci sınır için @eq:pne-by-ut $D$'nin artmadığını gösterir ve şu geçerlidir:
$$ y(\varepsilon) - y(t) = 2 \int_\varepsilon^t D(s) \, ds \ge 2 (t - \varepsilon) D(t) . $$ {#eq:pne-heat-balance}

İkinci sınırın sağ tarafı $g$'nin hiçbir türevini içermez. Enerjisi $\lVert g \rVert^2$ olan pürüzlü bir başlangıcın, sonraki her anda $L^2(U)$'da bir gradyanı vardır ve sınır bunun ne kadar büyük olabileceğini söyler. Özfonksiyon serisiyle @prop:psv-heat-general daha iyi olan $\frac{1}{2et}$ sabitini verir. Enerjiyle ispat $e$ çarpanını yitirir, ama özfonksiyon gerektirmez.

::: example ex:pne-rod (Bir uzunluğundaki çubuk)
$U = (0, 1)$ için $\lambda_1 = \pi^2$'dir, dolayısıyla $\lVert u \rVert^2$, $2\pi^2 = 19.74$ hızıyla düşer. @ex:psv-ice örneğindeki gibi $g(x) = 4x(1 - x)$ alın. O zaman $\lVert g \rVert^2 = 16 \int_0^1 x^2 (1 - x)^2 \, dx = \frac{8}{15}$'tir. $t = 0.1$'de sınırlar $\lVert u \rVert^2 \le \frac{8}{15} e^{-0.2\pi^2} = 0.0741$ ve $\int_0^1 u_x^2 \, dx \le \frac{8}{15} \cdot 5 = 2.67$'dir. Seride yalnızca ilk terim önemlidir: $\lVert u \rVert^2 = \frac12 \big( \frac{32}{\pi^3} \big)^2 e^{-0.2\pi^2} = 0.0740$ ve $\int_0^1 u_x^2 \, dx = \pi^2 \cdot 0.0740 = 0.730$'dur. Birinci sınır neredeyse keskindir, çünkü $g$ neredeyse $\sin \pi x$'in bir katıdır. İkincisinin $3.7$ katlık bir güvenlik payı vardır.
:::

Yalıtılmış duvarlarla, $\partial_\nu u = 0$, $u$'nun ortalama değeri sabittir. Demek ki enerji yalnızca bu ortalama $0$ ise $0$'a düşer (@exr:pne-insulated).

::: check chk:pne-heat
1. Kenarı $a$ olan bir küpün yüzeyi $0$'dadır. $\lVert u \rVert^2$'nin hızı nedir? $a$ iki katına çıkarsa nasıl değişir?
2. $U$ üzerinde $u_t = \Delta u + 3u$ ve $\partial U$ üzerinde $u = 0$ olsun. Enerji yöntemi hangi $\lambda_1$ için $L^2(U)$'da $u \to 0$ olduğunu ispatlar?
3. @eq:pne-heat-balance içinde $D$'nin artmadığı nerede kullanılır?
:::
