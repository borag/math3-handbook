---
title: "Alıştırmalar"
source: content/C6-signal-processing/05-z-transform/exercises.md
source_hash: "a556007d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ztrf-taps {level=1}
$(1, 2, 1)$ katsayılarının z dönüşümünü ve sıfırlarını bulun. Filtre hangi frekansı giderir?
:::

::: exercise exr:ztrf-growing {level=1}
$n \ge 0$ için $x[n] = 2^n$, $n < 0$ için $x[n] = 0$ olan sinyalin z dönüşümünü ve yakınsama bölgesini bulun. $x$'in bir $\hat x$ dönüşümü var mıdır?
:::

::: exercise exr:ztrf-is-it-stable {level=1}
$y[n] = 1.5\, y[n-1] - 0.5\, y[n-2] + x[n]$ kararlı mıdır? Varsa, çıktısı sınırsız olan sınırlı bir girdi bulun.
:::

::: exercise exr:ztrf-shift {level=2}
@prop:ztrf-rules[(a)] maddesini ispatlayın.
:::

::: exercise exr:ztrf-polynomial-factor {level=2}
$n \ge 0$ için darbe yanıtı $h[n] = n^2\, 2^{-n}$ olan bir özyineleme bulun. @prop:ztrf-rules[(c)] maddesini iki kez kullanın.
:::

::: exercise exr:ztrf-triangle {level=2}
$a_1$ ve $a_2$ gerçek olmak üzere $y[n] = a_1 y[n-1] + a_2 y[n-2] + x[n]$'in ancak ve ancak $|a_2| < 1$ ve $|a_1| < 1 - a_2$ ise kararlı olduğunu göstermek için @alg:ztrf-schur-cohn algoritmasını kullanın.
:::

::: exercise exr:ztrf-all-pass {level=2}
@prop:ztrf-all-pass önermesini ispatlayın. (b) için $|z^{-1} - \bar p|^2 - |1 - p z^{-1}|^2$'yi hesaplayın. (c) için $u = 1 - p e^{-i\omega}$ ile $H_p(e^{i\omega}) = e^{-i\omega}\, \bar u / u$ yazın.
:::

::: exercise exr:ztrf-notch-60 {level=2}
Saniyede 8000 örnek için, $r = 0.99$ ile, 60 Hz'deki çentiğin özyinelemesini yazın. 50 Hz'deki kazancı nedir? $r^n$, $r = 0.99$ için ve $r = 0.995$ için, kaç örnekten sonra $\%1$'e inmiştir?
:::

::: exercise exr:ztrf-causal-or-stable {level=2}
Dönüşümü $\frac{1}{(1 - 0.5/z)(1 - 2/z)}$ olan nedensel sinyali ve $\ell^1$'deki sinyali bulun. İki özelliği de taşıyan tek bir sinyal var mıdır?
:::

::: exercise exr:ztrf-three-factors {level=2}
Üç katsayılı ve kazancının karesi $33 + 40\cos\omega + 8\cos 2\omega$ olan bütün gerçek filtreleri bulun. Bunlardan hangisi minimum fazlıdır?
:::

::: exercise exr:ztrf-energy {level=3}
@prop:ztrf-energy-delay önermesindeki tek bir sıfır çifti durumunu, @eq:ztrf-energy-step eşitliğini ispatlayın. $h_n$ ve $\tilde h_n$'yi $F$'nin $f_n$ ve $f_{n-1}$ katsayılarıyla yazın.
:::

::: exercise exr:ztrf-bilinear {level=3}
@prop:ztrf-bilinear önermesini ispatlayın.
:::

::: exercise exr:ztrf-butterworth {level=3}
@prop:ztrf-butterworth önermesini ispatlayın. Önce bütün $s \in \mathbb{C}$'ler için $Q(s)\, Q(-s) = 1 + \big( \frac{s}{i\Omega_c} \big)^{2N}$ olduğunu gösterin.
:::

::: exercise exr:ztrf-sensitivity {level=3}
@prop:ztrf-sensitivity önermesini ispatlayın. $p$'nin yakınındaki kökleri Rouché teoremiyle sayın. Sonra $P(z) = (z - p)\, S(z)$ yazın ve $p$ ile $\tilde p$'deki değerleri karşılaştırın.
:::

::: exercise exr:ztrf-schur-algorithm {level=4 source=schur1917b}
$f$, açık birim diskte $|f| \le 1$ ile holomorf olsun ve $\gamma_0 = f(0)$ için $|\gamma_0| < 1$ olsun. $f_1(z) = \dfrac{f(z) - \gamma_0}{z\, (1 - \bar\gamma_0 f(z))}$ koyun.

1. Diskte $|f_1| \le 1$ olduğunu gösterin. Demek ki adım yinelenebilir ve $\gamma_0, \gamma_1, \dots$ sayılarını verir.
2. Bütün kökleri açık diskte olan monik bir $P$ için $f = P/P^*$ alın. @eq:ztrf-schur-step içindeki $Q$ ile $f_1 = Q/Q^*$ olduğunu gösterin.
3. Sürecin hangi $f$ için bittiğini kaynakta okuyun ve $\gamma_n$ sayılarının $f$ hakkında ne söylediği üzerine bir rapor yazın.
:::

::: exercise exr:ztrf-fejer-bound {level=4 source=fejer1916}
Bütün $t$'ler için $1 + \lambda_1 \cos t + \dots + \lambda_n \cos nt \ge 0$ olsun. Fejér $|\lambda_1| \le 2\cos\frac{\pi}{n+2}$'yi ispatlar.

1. $n = 1$ durumunu doğrudan ispatlayın.
2. $\lambda_1$'i bir çarpanın katsayılarıyla yazmak için @thm:ztrf-fejer-riesz teoremini kullanın. Sonra sınırı ispatlayın ve $n = 2$ için eşitliği sağlayan bir toplam bulun.
3. Makaledeki, bu yolla çıkan öteki sınırlar üzerine bir rapor yazın.
:::

::: exercise exr:ztrf-rounding-run {level=2 compute=true}
Kısım 5.8'deki, mertebesi 8 olan filtrenin özyineleme katsayılarını $3$, $4$, $5$ ve $6$ ondalık basamağa, doğrudan biçimde ve bölümlerde, yuvarlayın. Her durumda kutupların modüllerinin en büyüğünü yazdırın.
:::

::: exercise exr:ztrf-lean {level=2 lean=true}
Gerçek $x$ için $5 + 4\cos x = |2 + e^{ix}|^2$ olduğunu Lean'de ispatlayın. `Complex.sq_norm` ve `Complex.normSq_apply` kullanın.
:::

::: lean exr:ztrf-lean
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “Filtrenin $2$'de bir kutbu var, ama $2$'deki sıfır onu sadeleştiriyor. Demek ki güvenli.” Ne cevap verirsiniz?
- Tek bir formülün neden iki sinyale ait olabildiğini kendi sözlerinizle öğretin.
- Proje: kaydedilmiş bir el çırpmasından yankıyı bir programla kaldırın ve iki grafiği de gösterin.
