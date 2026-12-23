---
title: "Alıştırmalar"
source: content/N16-ergodic-theory/10-ergodic-decomposition/exercises.md
source_hash: "26d850f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:edc-permutation {level=1}
$T$, beş noktanın $1 \mapsto 2 \mapsto 1$, $3 \mapsto 4 \mapsto 5 \mapsto 3$ permütasyonu olsun. Bütün değişmez olasılık ölçülerini ve düzgün ölçünün ergodik parçalarını bulun.
:::

::: exercise exr:edc-first-coordinate {level=1}
$\mathcal{Y}$, Lebesgue ölçüsüyle birim karenin birinci koordinatının σ-cebiri olsun. $f(x, y) = (x + y)^2$ için $\mathbb{E}[f \mid \mathcal{Y}]$'yi hesaplayın.
:::

::: exercise exr:edc-partition {level=1}
$\mathcal{Y}$, $X$'in pozitif ölçülü $A_1, \dots, A_r$ kümelerine bir bölüntüsüyle üretilsin. $\mathcal{Y}$'nin koşullu ölçülerini bulun.
:::

::: exercise exr:edc-rational-rotation {level=1}
$\frac pq$ en sade hâlinde bir kesir olsun. $Tx = x + \frac pq$ dönmesinin ergodik parçalarını bulun. Bunlar $p$'ye bağlı mıdır?
:::

::: exercise exr:edc-point-mass {level=2}
$X$ standart bir uzay olsun. Ancak ve ancak sıfır ölçülü kümeler farkıyla $\mathcal{Y} = \mathcal{B}$ ise, hemen hemen her $x$ için $\mu_x$'in bir nokta kütlesi olduğunu ispatlayın.
:::

::: exercise exr:edc-double-skew {level=2}
Simit üzerinde $T(x, y) = (x, y + 2x)$'in ergodik parçalarını bulun. $T$, $x = \frac12$ çemberi üzerinde ne yapar ve bu neden hiçbir şeyi değiştirmez?
:::

::: exercise exr:edc-commute {level=2}
@prop:edc-equivariance önermesinin bir karşıtını ispatlayın: $T$ tersinir olsun ve her sınırlı $f$ için hemen her yerde $\mathbb{E}[f \mid \mathcal{Y}] \circ T = \mathbb{E}[f \circ T \mid \mathcal{Y}]$ olsun. O zaman $\mathcal{Y}$ değişmezdir.
:::

::: exercise exr:edc-mixture {level=2}
$T$, iki farklı $\nu$ ve $\nu'$ ölçüsü için ergodik ve $0 < a < 1$ olsun. $T$'nin $a \nu + (1 - a) \nu'$ için ergodik olmadığını ispatlayın.
:::

::: exercise exr:edc-common-factor {level=2}
Standart uzaylar üzerindeki, ayrışık ve tersinir iki sistemin, standart bir uzay üzerindeki aynı $(Z, \zeta, R)$ tersinir sistemi bir çarpanı olsun. $Z$'nin her ölçülebilir kümesinin ölçüsünün $0$ ya da $1$ olduğunu ispatlayın.
:::

::: exercise exr:edc-everywhere {level=3}
$T$, kompakt bir $K$ metrik uzayının sürekli bir dönüşümü olsun. Her $f \in C(K)$ için $A_N f$ ortalamalarının her noktada sürekli bir $f^*$ fonksiyonuna yakınsadığını varsayın. Her $x \in K$ için öyle bir $\mu_x$ olasılık ölçüsü bulun ki her $f \in C(K)$ için $x \mapsto \int f \, d\mu_x$ sürekli olsun, her $\mu_x$ ergodik olsun ve başka ergodik ölçü bulunmasın. @sec:edc-opening kısmındaki dönüşüm varsayımı sağlar mı?
:::

::: exercise exr:edc-self {level=3}
Bir sistemin ancak ve ancak $\mathcal{B}$'nin her kümesinin ölçüsü $0$ ya da $1$ ise kendisinden ayrışık olduğunu ispatlayın.
:::

::: exercise exr:edc-extremes {level=3}
$\mathcal{Y} = \{\emptyset, X\}$ için ve $\mathcal{Y} = \mathcal{B}$ için $\mu \times_{\mathcal{Y}} \mu$'yü hesaplayın. Hangi sistemler için iki birleştirme eşittir?
:::

::: exercise exr:edc-exchangeable {level=3}
$\mu$, $\{0, 1\}^{\mathbb{N}}$ üzerinde, yerlerin sonlu permütasyonları altında değişmeyen bir ölçü olsun. Kaydırmanın $\mu$'yü koruduğunu ispatlayın ve ergodik parçalarını bulun. Böyle hangi $\mu$'ler için kaydırma ergodiktir? Kaydırmanın her ergodik ölçüsü bu türden midir?
:::

::: exercise exr:edc-adjoint {level=3}
$H$, $X \times X$ üzerinde sınırlı ölçülebilir bir fonksiyon olsun. $L^2(\mu)$'nün $f \mapsto H * f$ operatörünün eşlenik operatörünü bulun.
:::

::: exercise exr:edc-entropy {level=3}
@prop:edc-entropy önermesini ispatlayın. İpucu: sonlu bir $\xi$ bölüntüsü için $n \, h_\mu(T, \xi) \le H(\xi_0^{n-1} \mid \mathcal{I}) \le H(\xi_0^{n-1})$ olduğunu gösterin. $1_A(T^j x)$'in $j \ge n$ üzerinden ortalamaları $\mathbb{E}[1_A \mid \mathcal{I}]$'yi belirler.
:::

::: exercise exr:edc-choquet {level=4 source=phelps2001}
Choquet teoremi: $M$, yerel dışbükey bir uzayın kompakt, dışbükey ve metriklenebilir bir alt kümesi ve $\mu \in M$ olsun. O zaman $M$'nin uç noktaları üzerinde öyle bir $P$ olasılık ölçüsü vardır ki her sürekli doğrusal $\varphi$ fonksiyoneli için $\varphi(\mu) = \int \varphi \, dP$ olur. Bunu kullanarak, kompakt bir metrik uzayın sürekli bir dönüşümünün her değişmez ölçüsünün ergodik ölçülerin bir ortalaması olduğuna ikinci bir ispat verin.
:::

::: exercise exr:edc-zero-entropy {level=4 source=furstenberg1967}
Entropisi $0$ olan bir sistemin, sonlu sayıda sembolü olan, iki yönlü her Bernoulli kaydırmasından ayrışık olduğunu ispatlayın. İpucu: $\xi$ ilk uzayın sonlu bir bölüntüsü, $\eta$ da kaydırmanın $y_0$ sembolüne göre bölüntüsü olsun. $H(\xi_0^{n-1} \vee \eta_0^{n-1})$'i $n H(\eta)$ ile karşılaştırın.
:::

::: exercise exr:edc-cat-grid {level=2 compute=true}
$N \le 60$ için, $N$ modülündeki ikililer üzerinde kedi dönüşümünün döngülerini bulun. Bir döngünün uzunluğu, matrisin $N$ modülündeki mertebesi ise döngü tam uzunluktadır. Noktaların hangi oranı tam uzunluktaki döngüler üzerindedir? Hangi $N$'ler için biri dışında bütün noktalar böyle döngüler üzerindedir?
:::

::: exercise exr:edc-lean {level=2 lean=true}
Lean'de Mathlib ile ispatlayın: $T$ sonlu $\mu$ ölçüsünü koruyorsa ve $\mu(B \cap T^{-1}B) = \mu(B)$ ise, sıfır ölçülü bir küme farkıyla $T^{-1}B = B$'dir.
:::

## Konuşalım

Bir şirket, bir müşterinin mağazasında geçirdiği ortalama süreyi ölçüyor: bütün müşteriler üzerinden $20$ dakika. Bir arkadaş şöyle diyor: “Ergodik teoreme göre, birini yeterince uzun izlersek her müşteri ortalama $20$ dakika geçirir.” Teorem ne söyler ve ilk olarak hangi soruyu sorarsınız?
