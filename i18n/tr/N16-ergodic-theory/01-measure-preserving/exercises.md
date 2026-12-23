---
title: "Alıştırmalar"
source: content/N16-ergodic-theory/01-measure-preserving/exercises.md
source_hash: "ca5694d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mps-square {level=1}
$Tx = x^2$, $[0, 1]$ üzerindeki Lebesgue ölçüsünü korur mu? $[0, 1]$ üzerinde koruduğu iki olasılık bulun.
:::

::: exercise exr:mps-tent {level=1}
$[0, 1]$ üzerindeki $x \mapsto 1 - \lvert 1 - 2x \rvert$ çadır dönüşümünün $m$'yi koruduğunu ispatlayın.
:::

::: exercise exr:mps-words {level=1}
@ex:mps-markov örneğindeki Markov kaydırmasının uzunluğu $2$ olan bütün silindirlerinin ölçülerini hesaplayın. $01$ ile $10$'ın ölçüsü neden aynıdır?
:::

::: exercise exr:mps-kernel {level=1}
$\mathbb{T}^2$'nin kaç noktası, satırları $(3, 1)$ ve $(1, 1)$ olan matrisin simit dönüşümü altında $0$'a gider? Bunları bulun.
:::

::: exercise exr:mps-increase {level=2}
$T$, $\mu$ olasılığını korusun ve $f : X \to \mathbb{R}$, hemen her yerde $f \circ T \ge f$ olan ölçülebilir bir fonksiyon olsun. Hemen her yerde $f \circ T = f$ olduğunu ispatlayın. $f$ fonksiyonu integrallenebilir olmayabilir.
:::

::: exercise exr:mps-factor-ergodic {level=2}
Ergodik bir sistemin bir çarpanının ergodik olduğunu ispatlayın. Ergodik bir sistemin bir genişlemesi ergodik midir?
:::

::: exercise exr:mps-square-not-ergodic {level=2}
Kendisi ergodik olan, ama $T^2$'si ergodik olmayan bir $(X, \mathcal{B}, \mu, T)$ sistemi bulun.
:::

::: exercise exr:mps-boole {level=2}
Gerçek $x \ne 0$ için $Tx = x - \frac1x$ ve $T0 = 0$ olsun. Her $y$'nin, $x + x' = y$ olan iki $x, x' \neq 0$ ters görüntüsü olduğunu gösterin. $T$'nin $\mathbb{R}$ üzerindeki Lebesgue ölçüsünü koruduğu sonucuna varın.
:::

::: exercise exr:mps-translation {level=2}
$\mathbb{T}^2$'nin $(\alpha_1, \alpha_2)$ kadar ötelemesinin ancak ve ancak $1, \alpha_1, \alpha_2$, $\mathbb{Q}$ üzerinde doğrusal bağımsızsa ergodik olduğunu ispatlayın.
:::

::: exercise exr:mps-det-preimages {level=3}
$A$, $\det A \ne 0$ olan, tam sayılardan oluşan bir $d \times d$ matrisi olsun. Simit dönüşümünün her değeri tam olarak $\lvert \det A \rvert$ kez aldığını ispatlayın.
:::

::: exercise exr:mps-interval-exchange {level=3}
$[0, 1)$'i, soldan başlayarak bu sırayla, uzunlukları $a, b, c > 0$ olan üç aralığa kesin ve bunları ötelemelerle başka bir sırada yeniden yerleştirin. Bu dönüşümün $m$'yi koruduğunu gösterin. Eskisinden farklı olan ve $a, b, c$, $\mathbb{Q}$ üzerinde doğrusal bağımsız olsa bile dönüşümün ergodik olmadığı bir sıra bulun.
:::

::: exercise exr:mps-extension-ergodic {level=3}
Standart bir sistemin doğal genişlemesinin ancak ve ancak sistem ergodikse ergodik olduğunu ispatlayın.
:::

::: exercise exr:mps-baker {level=3}
@prop:mps-baker önermesini ispatlayın.
:::

::: exercise exr:mps-piecewise-linear {level=3}
$0 = t_0 < t_1 < \dots < t_n = 1$ ve $I_i = (t_{i-1}, t_i)$ olsun. Her $I_i$ üzerinde $T$, eğimi $s_i \ne 0$ olan afin bir dönüşüm olsun ve $T$, sonlu sayıda nokta farkıyla, $I_i$'yi bu aralıklardan bazılarının bir birleşimi üzerine götürsün. $T$'nin, yoğunluğu her $I_i$ üzerinde sabit olan bir olasılığı koruduğunu ispatlayın.
:::

::: exercise exr:mps-boole-ergodic {level=4 source=adlerweiss1973}
$T$, @exr:mps-boole alıştırmasındaki Boole dönüşümü olsun. $T^{-1}A = A$ olan bir $A \subseteq \mathbb{R}$ Borel kümesinin $m(A) = 0$ ya da $m(\mathbb{R} \setminus A) = 0$ koşulunu sağladığını ispatlayın. İpucu: $y > 0$ olan $z = x + iy$ için $\omega_z$, $\mathbb{R}$ üzerinde yoğunluğu $\frac1\pi \cdot \frac{y}{(x - t)^2 + y^2}$ olan olasılık olsun. $Tz = z - \frac1z$ ile $T_*\omega_z = \omega_{Tz}$ olduğunu gösterin.
:::

::: exercise exr:mps-ulam-converges {level=4 source=li1976}
$0 = t_0 < \dots < t_r = 1$ olsun ve $T$, uçlardaki değerleri değiştirildikten sonra her $[t_{i-1}, t_i]$ üzerinde $C^2$ sınıfından olan ve $\lvert T' \rvert \ge \lambda > 2$ olan bir $[0, 1]$ dönüşümü olsun. $T$'nin, yoğunluğu olan tek bir olasılığı koruduğunu varsayın ve $\rho$ bunun yoğunluğu olsun. $\rho_n \ge 0$, Ulam yönteminin $n$ hücresi üzerinde sabit olan ve yöntemin bir adımının sabit bıraktığı bir yoğunluk olsun. $\rho_n$'nin var olduğunu ve $\lVert \rho_n - \rho \rVert_1 \to 0$ olduğunu ispatlayın.
:::

::: exercise exr:mps-beta {level=2 compute=true}
$\beta = 1.5$, $1.8$ ve $\pi$ için $x \mapsto \beta x \bmod 1$ dönüşümünün değişmez yoğunluğunu $1024$ hücreyle Ulam yöntemiyle hesaplayın. Bunu $10^6$ noktalı bir yörüngenin histogramıyla karşılaştırın. Yoğunluk $0$'ın yakınında ve $1$'in yakınında hangi değerleri alır?
:::

::: exercise exr:mps-lean {level=2 lean=true}
$T$, $\mu$ ölçüsünü korusun. Her $n$ ve her ölçülebilir $A$ için $\mu(T^{-n}A) = \mu(A)$ olduğunu Mathlib ile Lean'de ispatlayın.
:::

## Konuşalım

Bir arkadaşınız ikiye katlama dönüşümünün yörüngelerini kayan noktalı sayılarla hesaplıyor ve bütün yörüngelerin $0$'da bittiğini söylüyor. Program neyi gösterir, neyi göstermez? Bir bilgisayar, dönüşümle ilgili hangi soruları sonlu sayıda bitle cevaplayabilir?
