---
title: "Alıştırmalar"
source: content/N16-ergodic-theory/02-recurrence/exercises.md
source_hash: "5b2f8b63"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:prc-permutation {level=1}
$T$, $n$ noktalı bir kümenin bir permütasyonu olsun ve her noktaya $\frac1n$ ölçüsünü verin. Her $A$ kümesinin her noktasının $A$'ya sonsuz kez geri döndüğünü gösterin. $A = \{x\}$ için $r_A$'yı bulun ve @eq:prc-kac eşitliğini kontrol edin.
:::

::: exercise exr:prc-doubling {level=1}
İkiye katlama dönüşümü için $[0, \frac12)$'ye dönüş zamanının dağılımını ve ortalamasını bulun.
:::

::: exercise exr:prc-integers {level=1}
$T(x) = x + 1$, sayma ölçüsüyle $\mathbb{Z}$ üzerinde olsun. @thm:prc-poincare ispatının hangi adımı geçersiz kalır? Hangi $A$ kümeleri için $A$'nın her noktası sonsuz kez geri döner?
:::

::: exercise exr:prc-cat-square {level=1}
Kedi dönüşümü, Bölüm 4'ün ispatladığı gibi, ergodiktir. $S = [0, \frac14)^2$ karesine ortalama dönüş zamanını bulun. $S$'nin dörtte birinin bir adım sonra yeniden $S$'de olduğunu gösterin.
:::

::: exercise exr:prc-soon-sharp {level=2}
Her $N \ge 1$ için, $\mu(A) = \frac1N$ ve $1 \le n < N$ için $\mu(A \cap T^{-n}A) = 0$ olan bir sistem ve bir $A$ kümesi bulun.
:::

::: exercise exr:prc-induced-ergodic {level=2}
Sistem, tersinir olsun ya da olmasın, ergodik olsun ve $\mu(A) > 0$ olsun. $T_A$'nın $\mu_A$ ölçüsüyle ergodik olduğunu gösterin.
:::

::: exercise exr:prc-differences {level=2}
$\mu(A) > 0$ olsun ve $n_1 < n_2 < \cdots$ pozitif tam sayılar olsun. Bir $i < j$ çifti için $\mu(A \cap T^{-(n_j - n_i)}A) > 0$ olduğunu gösterin.
:::

::: exercise exr:prc-vdw-finite {level=2}
@cor:prc-vdw-finite sonucunu @thm:prc-vdw teoreminden çıkarın.
:::

::: exercise exr:prc-colorings {level=2}
$1, \dots, 8$'in R ve B ile, tek renkli üç terimli aritmetik dizisi olmayan bütün boyamalarını elle bulun.
:::

::: exercise exr:prc-waiting {level=3}
Sistem, tersinir olsun ya da olmasın, ergodik olsun ve $\mu(A) > 0$ olsun. $\int_X r_A \, d\mu = \frac12 \int_A r_A (r_A + 1) \, d\mu$ olduğunu gösterin.
:::

::: exercise exr:prc-aperiodic {level=3}
$(X, \mathcal{B}, \mu, T)$, hemen hemen hiçbir noktası periyodik olmayan standart bir sistem olsun. @thm:prc-rokhlin teoreminin sonucunu ispatlayın. Önce $X$'in hemen hemen tamamını, $F_i, T^{-1}F_i, \dots, T^{-(N-1)}F_i$ kümeleri ikişer ikişer ayrık olan sayılabilir çoklukta $F_i$ kümesiyle örtün.
:::

::: exercise exr:prc-conservative {level=3}
$T$, σ-sonlu bir $\mu$ ölçüsünü korusun.

1. $T$'nin ancak ve ancak her $A$ için $A$'nın hemen hemen her noktası $A$'ya sonsuz kez geri dönüyorsa korunumlu olduğunu gösterin.
2. @thm:prc-hopf teoreminin 3. maddesini ispatlayın.
:::

::: exercise exr:prc-divergence {level=3}
$T$, σ-sonlu bir $\mu$ ölçüsünü korusun ve $f > 0$, hemen hemen her $x$ için $\sum_{n \ge 0} f(T^n x) = \infty$ olan integrallenebilir bir fonksiyon olsun. $T$'nin korunumlu olduğunu gösterin.
:::

::: exercise exr:prc-cat-period {level=3}
Program, kedi dönüşümünün ızgara üzerindeki periyodunun $N \le 300$ için en çok $3N$ olduğunu bulur. Bu periyodun her $N \ge 2$ için en çok $N^2 - 1$ olduğunu ispatlayın.
:::

::: exercise exr:prc-boshernitzan {level=4 source=boshernitzan1993}
$X$, bir $\beta > 0$ için $\mathcal{H}^\beta(X) < \infty$ olan bir metrik uzay olsun (@def:haus-measure) ve $T$, onun Borel kümeleri üzerinde bir olasılık ölçüsünü korusun. Hemen hemen her $x$ için $\liminf_{n \to \infty} n^{1/\beta} d(T^n x, x) < \infty$ olduğunu gösterin. Bir örtünün parçaları için Kac teoremini kullanın.
:::

::: exercise exr:prc-gallai {level=4 source=furstenbergweiss1978}
1. $T_1, \dots, T_l$, boş olmayan kompakt bir $X$ metrik uzayının birbiriyle değişmeli homeomorfizmaları olsun ve $\varepsilon > 0$ olsun. $1 \le j \le l$ için $d(T_j^n x, x) < \varepsilon$ olan $x \in X$ ve $n \ge 1$ bulunduğunu gösterin.
2. Gallai teoremini çıkarın. $F \subset \mathbb{Z}^d$ sonlu olsun ve $\mathbb{Z}^d$'yi $r$ renkle boyayın. O zaman öyle $a \in \mathbb{Z}^d$ ve $n \ge 1$ vardır ki $a + nF$ tek renklidir.
:::

::: exercise exr:prc-vdw-compute {level=2 compute=true}
@alg:prc-vdw algoritmasını bir program olarak yazın. $W(2, 3)$, $W(3, 3)$ ve $W(2, 4)$'ü en uzun boyamalarla birlikte bulun. Sonra R rengi $3$ terimli aritmetik dizilerden, B rengi $k$ terimli aritmetik dizilerden kaçınsın. $k = 4, 5, 6$ için, bunun $1, \dots, N$ üzerinde olanaksız olduğu en küçük $N$'yi bulun.
:::

::: exercise exr:prc-lean {level=2 lean=true}
Lean'de ifade edin ve ispatlayın: sonlu bir kümenin bir $\sigma$ permütasyonu ve her $x$ noktası için $\sigma^n x = x$ olan bir $n \ge 1$ vardır.
:::

## Konuşalım

- Bir gazın yeterince uzun süren bir filminin neden başlangıcı yeniden gösterdiğini ve neden kimsenin bunu beklemediğini bir arkadaşınıza açıklayın.
- Bir grupta tartışın: $000$ gelmeyen on atıştan sonra $000$'ın gelme zamanı gelmiş midir?
- Kac teoremini, @fig:prc-kac içindeki sütunları kâğıttan keserek öğretin.
- Proje: kendi seçtiğiniz bir resmi kedi dönüşümü altında canlandırın ve periyodu kısa olan boyutlar bulun.
