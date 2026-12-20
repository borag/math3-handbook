---
title: İntegrallerin ve süperpozisyonun türevleri
source: content/N3-real-analysis/11-banach-derivatives/02-bder-examples.md
source_hash: "331dde0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Analizdeki dönüşümler çoğu zaman fonksiyonları sayılara ya da fonksiyonlara götürür. Bu kısımda sürekli fonksiyonlar uzaylarında üç böyle dönüşümün türevini alacağız: bir karenin integrali, $f \mapsto g \circ f$ dönüşümü ve bir eğrinin enerjisi. Her durumda türevi biçimsel bir açılımdan tahmin eder, sonra kalanı sınırlarız.

## Bir karenin integrali

::: example ex:bder-square-integral (Bir karenin integrali)
$C[0, 1]$ üzerinde maksimum normuyla $F(f) = \int_0^1 f(x)^2 \, dx$ olsun. Kareyi açın:
$$ F(f + h) - F(f) = 2 \int_0^1 f h \, dx + \int_0^1 h^2 \, dx . $$
$A h = 2 \int_0^1 f h$ dönüşümü doğrusaldır ve $|A h| \le 2 \lVert f \rVert_\infty \lVert h \rVert_\infty$ olur. Kalan $\int_0^1 h^2 \le \lVert h \rVert_\infty^2$ olur ve bu $o(\lVert h \rVert_\infty)$'dır. Böylece $DF(f) h = 2 \int_0^1 f h$ bulunur.
:::

Aynı hesap, $C[0, 1]$ üzerinde $L^2$ normu $\lVert h \rVert_2 = (\int_0^1 h^2)^{1/2}$ ile de işler. O zaman Cauchy-Schwarz eşitsizliğine göre $|A h| \le 2 \lVert f \rVert_2 \lVert h \rVert_2$ olur ve kalan $\lVert h \rVert_2^2$'dir.

## Süperpozisyon operatörleri

$g \colon \mathbb{R} \to \mathbb{R}$ bir fonksiyon olsun. $g$'nin [süperpozisyon operatörü]{.idx} $N$, bir $f$ fonksiyonunu $N(f) = g \circ f$ fonksiyonuna gönderir. $g(t) = t^2$ için bu, @ex:bder-linear-bilinear örneğindeki $f \mapsto f^2$ karesidir. $g = \sin$ için ise $f \mapsto \sin \circ f$ olur. Türev için biçimsel tahmin, $g' \circ f$ ile çarpmadır.

::: proposition prop:bder-superposition (Sürekli fonksiyonlarda süperpozisyon)
$g \colon \mathbb{R} \to \mathbb{R}$ fonksiyonunun sürekli bir türevi olsun. O zaman $N(f) = g \circ f$ dönüşümü, maksimum normlu $C[a, b]$ üzerinde türevlenebilirdir ve türevi şudur:
$$ DN(f) h = (g' \circ f) \, h . $$ {#eq:bder-superposition}
:::

::: proof
$f$'yi sabitleyin ve $R = \lVert f \rVert_\infty + 1$ alın. @thm:mcont-heine-cantor gereğince $g'$ fonksiyonu $[-R, R]$ üzerinde düzgün süreklidir. Bu yüzden her $\varepsilon > 0$ için, $s, t \in [-R, R]$ ve $|s - t| \le \delta$ olduğunda $|g'(s) - g'(t)| \le \varepsilon$ olacak şekilde bir $\delta \in (0, 1)$ vardır. $\lVert h \rVert_\infty \le \delta$ olsun ve $x \in [a, b]$ sabitleyin. @thm:mean-value gereğince $f(x)$ ile $f(x) + h(x)$ arasında öyle bir $\xi$ vardır ki
$$ g(f(x) + h(x)) - g(f(x)) - g'(f(x)) h(x) = \big( g'(\xi) - g'(f(x)) \big) h(x) . $$
$\xi$ ve $f(x)$ ikisi de $[-R, R]$ içindedir ve $|\xi - f(x)| \le \delta$ olur. Bu yüzden sol tarafın mutlak değeri en çok $\varepsilon \lVert h \rVert_\infty$'dir. Bu sınır her $x$ için geçerlidir, dolayısıyla kalanın maksimum normu en çok $\varepsilon \lVert h \rVert_\infty$ olur. $h \mapsto (g' \circ f) h$ dönüşümü doğrusaldır ve normu en çok $\lVert g' \circ f \rVert_\infty$'dir.
:::

İspat maksimum normu gerektirir. Kalanı her noktada $\varepsilon \lvert h(x) \rvert$ ile yalnızca her noktada $\lvert h(x) \rvert \le \delta$ olduğunda sınırlayabilir ve küçük bir $L^1$ normu bunu sağlamaz.

::: pitfall
$C[0, 1]$ üzerinde $L^1$ normu $\lVert h \rVert_1 = \int_0^1 |h|$ ile, $f \mapsto \sin \circ f$ dönüşümü $f = 0$ noktasında türevlenebilir değildir. Yüksekliği $\pi$ olan yüksek ve dar bir çadır biçimli $h$ fonksiyonunun $L^1$ normu küçüktür, ama $\sin \circ h - h$, $h$'ye göre küçük değildir. Ayrıntılar @exr:bder-superposition-l1 alıştırmasındadır. $L^1$ üzerindeki bir süperpozisyon operatörü yalnızca $g$ afin olduğunda türevlenebilirdir.
:::

## Bir eğrinin enerjisi

$C^1([0, 1], \mathbb{R}^n)$, sürekli türevi olan $\gamma$ eğrilerinin uzayı olsun ve normu $\lVert \gamma \rVert_{C^1} = \lVert \gamma \rVert_\infty + \lVert \gamma' \rVert_\infty$ olsun. Burada $\lVert \gamma \rVert_\infty = \max_t |\gamma(t)|$ ve $\mathbb{R}^n$ üzerinde Öklid normu kullanılır. Uzay, her koordinata uygulanan @prop:nsp-derivative-limit gereğince tamdır.

::: example ex:bder-energy (Bir eğrinin enerjisi)
Bir eğrinin enerjisi $E(\gamma) = \frac12 \int_0^1 |\gamma'(t)|^2 \, dt$ ile verilir. Kareyi açın:
$$ E(\gamma + h) - E(\gamma) = \int_0^1 \gamma' \cdot h' \, dt + \frac12 \int_0^1 |h'|^2 \, dt . $$
İlk terim $h$'ye göre doğrusaldır ve mutlak değeri en çok $\lVert \gamma' \rVert_\infty \lVert h \rVert_{C^1}$'dir. İkincisi en çok $\frac12 \lVert h \rVert_{C^1}^2$'dir. Böylece $DE(\gamma) h = \int_0^1 \gamma' \cdot h' \, dt$ olur.
:::

Enerji, maksimum normlu $C([0, 1], \mathbb{R}^n)$ üzerinde türevlenebilir değildir, çünkü orada tanımlı değildir. Uzayın seçimi problemin bir parçasıdır. Türevin sıfır olduğu bir noktaya [kritik nokta]{.idx} denir. Uç noktaları sabit eğriler için türev, $h(0) = h(1) = 0$ olan $h$ yönlerinde etki eder, çünkü $\gamma + h$ aynı uçlara sahip olmalıdır.

::: proposition prop:bder-energy-critical (Kritik eğriler doğru parçalarıdır)
$\gamma \in C^1([0, 1], \mathbb{R}^n)$ eğrisi, $h(0) = h(1) = 0$ koşulunu sağlayan her $h \in C^1([0, 1], \mathbb{R}^n)$ için $\int_0^1 \gamma' \cdot h' \, dt = 0$ olacak şekilde olsun. O zaman $\gamma'$ sabittir ve $\gamma$, $\gamma(t) = \gamma(0) + t (\gamma(1) - \gamma(0))$ doğru parçasıdır.
:::

::: proof
$c = \int_0^1 \gamma' \, dt = \gamma(1) - \gamma(0)$ olsun ve $h(t) = \int_0^t (\gamma'(s) - c) \, ds$ alın. O zaman $h$, $C^1$ sınıfındadır, $h(0) = 0$ ve $h(1) = c - c = 0$ olur. Varsayıma göre
$$ 0 = \int_0^1 \gamma' \cdot (\gamma' - c) \, dt = \int_0^1 |\gamma' - c|^2 \, dt + c \cdot \int_0^1 (\gamma' - c) \, dt = \int_0^1 |\gamma' - c|^2 \, dt . $$
İntegrand süreklidir ve negatif değildir, bu yüzden sıfırdır ve $[0, 1]$ üzerinde $\gamma' = c$ olur.
:::

Bu, varyasyonlar hesabının ilk örneğidir. Doğru parçası, aynı uçlara sahip eğriler arasında en küçük enerjiye de sahiptir: Cauchy-Schwarz eşitsizliği $|\gamma(1) - \gamma(0)|^2 \le \int_0^1 |\gamma'|^2$ verir ve eşitlik doğru parçası için sağlanır.

::: check chk:bder-examples
1. $C[0, 1]$ üzerinde $F(f) = \int_0^1 f(x)^3 \, dx$ dönüşümünün türevini bulun.
2. $C[0, 1]$ üzerinde $N(f) = e^f$ olsun. $DN(0)$'ı yazın.
3. $E$ enerjisinin ikinci dereceden bir dönüşüm olduğunu gösterin: bir sınırlı çift doğrusal $q$ dönüşümü için $E(\gamma) = q(\gamma, \gamma)$. @eq:bder-bilinear ile $DE$'yi yeniden bulun.
:::
