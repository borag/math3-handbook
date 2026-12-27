---
title: "Alıştırmalar"
source: content/N16-ergodic-theory/06-continued-fraction-digits/exercises.md
source_hash: "c9ced4d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gkm-sqrt2 {level=1}
$\sqrt 2 - 1$'in ilk dört basamağını bulun. Hangi basamakların sıklığı pozitiftir ve bu neden @cor:gkm-frequencies ile çelişmez?
:::

::: exercise exr:gkm-interval-111 {level=1}
$I(1, 1, 1)$ aralığını, uzunluğunu ve Gauss ölçüsünü bulun. $[0, \frac12]$'nin Gauss ölçüsünü de bulun ve uzunluğuyla karşılaştırın.
:::

::: exercise exr:gkm-ten {level=1}
Hemen hemen her sayının basamaklarının ne kadarı en az $10$'dur? Bunu $m \{ a_1 \ge 10 \}$ ile karşılaştırın.
:::

::: exercise exr:gkm-pair {level=2}
Hemen hemen her sayının basamakları arasında $(1, 1)$ ikilisinin sıklığını hesaplayın. Bir $1$'den sonra bir $1$'in gelme olasılığı daha mı çok, daha mı azdır?
:::

::: exercise exr:gkm-arithmetic {level=2}
Hemen hemen her $x$ için $\frac1n (a_1 + \dots + a_n) \to \infty$ olduğunu ispatlayın.
:::

::: exercise exr:gkm-harmonic {level=2}
$n \big/ \sum_{j \le n} \frac{1}{a_j}$ harmonik ortalamasının limitinin, hemen hemen her $x$ için aynı $H$ olduğunu ispatlayın. $\frac1H$'yi bir seri olarak yazın. Değeri $H = 1.7454\dots$'tür.
:::

::: exercise exr:gkm-error-rate {level=2}
Hemen hemen her $x$ için $\frac1n \log \lvert x - \frac{p_n}{q_n} \rvert \to - \frac{\pi^2}{6 \log 2}$ olduğunu ispatlayın.
:::

::: exercise exr:gkm-pair-law {level=2}
$x$'in dağılımı $\mu$ olsun. Her sürekli $f : [0, 1]^2 \to \mathbb{R}$ için $f \big( G^n x, \frac{q_{n-1}(x)}{q_n(x)} \big)$'in ortalamasının $\int f \, d\widehat\mu$'ye yakınsadığını ispatlayın. İpucu: $y$'yi de rastgele seçin ve @prop:gkm-extension önermesini kullanın.
:::

::: exercise exr:gkm-quadratic {level=3}
$x \in X$ olsun. $x$'in basamaklarının, ancak ve ancak $x$ bir karesel irrasyonelse bir yerden sonra yinelendiğini ispatlayın. İpucu: $A x^2 + B x + C = 0$ ise her $G^n x$ için ikinci dereceden bir denklem bulun ve içindeki tam sayıların sınırlı kaldığını gösterin.
:::

::: exercise exr:gkm-periodic {level=3}
$x$'in basamakları bir yerden sonra $b_1, \dots, b_r$ periyoduyla yinelensin. Basamakların geometrik ortalamasının limitini bulun. Her $M$ için, limiti $M$'den büyük olan bir karesel irrasyonel ve limiti $K_0$'a en çok $10^{-6}$ uzaklıkta olan bir karesel irrasyonel bulun.
:::

::: exercise exr:gkm-even {level=3}
Hemen hemen her sayının basamaklarının ne kadarı çift sayıdır? Bunu bir çarpımın $\log_2$'si olarak yazın ve çarpımı $\Gamma(s + 1) = s \, \Gamma(s)$ ve $\frac{\Gamma(n + s)}{\Gamma(n)} n^{-s} \to 1$ formülleriyle bulun.
:::

::: exercise exr:gkm-bounded {level=3}
$x$ irrasyonel ve $M = \limsup a_n < \infty$ olsun. $\frac{1}{M + 2} \le \liminf_{q \to \infty} q^2 \min_p \lvert x - \frac pq \rvert \le \frac1M$ olduğunu ispatlayın. Bütün $n \ge 1$ için $a_n \le M$ ise bütün kesirler için $\lvert x - \frac pq \rvert \ge \frac{1}{(M + 2) q^2}$ olduğunu ispatlayın.
:::

::: exercise exr:gkm-log {level=3}
Hemen hemen her $x$ için $\lvert x - \frac pq \rvert < \frac{1}{q^2 \log q}$ olan sonsuz çoklukta kesir olduğunu ispatlayın. Bunu @thm:gkm-khinchin-approx olmadan, @thm:gkm-borel-bernstein ve @thm:gkm-levy ile yapın.
:::

::: exercise exr:gkm-monotone {level=3}
$P$, @eq:gkm-operator içindeki normalleştirilmiş operatör olsun. $f$ azalmıyorsa $Pf$'nin artmadığını ispatlayın. Buradan, her $t$ için $m \{ G^n x < t \} - \log_2(1 + t)$'nin işaretinin $(-1)^{n+1}$ ya da değerinin $0$ olduğunu çıkarın.
:::

::: exercise exr:gkm-largest {level=4 source=iosifescukraaikamp2002}
$L_n$, ilk $n$ basamağın en büyüğü olsun. Her $s > 0$ için $\mu \{ x : L_n(x) \le \frac{s n}{\log 2} \} \to e^{-1/s}$ olduğunu ispatlayın. İpucu: $1, \dots, n$'yi aralarında boşluklar olan $k$ bloğa bölün ve @lem:gkm-contraction lemmasını kullanın.
:::

::: exercise exr:gkm-nearest {level=4 source=nakada1981}
$T0 = 0$ olmak üzere $T : [0, \frac12] \to [0, \frac12]$, $x$'i $\frac1x$'in en yakın tam sayıya uzaklığına göndersin. $T$'nin, yoğunluğu aşağıdaki olan olasılık ölçüsünü koruduğunu ispatlayın:
$$ \frac{1}{\log \varphi} \Big( \frac{1}{\varphi + x} + \frac{1}{\varphi^2 - x} \Big) , \qquad \varphi = \frac{1 + \sqrt 5}{2} . $$
:::

::: exercise exr:gkm-cube-root {level=2 compute=true}
$\sqrt[3]{2}$'nin, ilk $10^4$ ondalık basamağının belirlediği basamaklarını hesaplayın. $1$'den $5$'e kadar olan basamakların oranlarını, geometrik ortalamayı, $\frac1n \log q_n$'yi ve ondalık basamak başına basamak sayısını Kısım 6.5 ile karşılaştırın.
:::

::: exercise exr:gkm-lean {level=2 lean=true}
$a : \mathbb{N} \to \mathbb{Z}$ olsun ve $p_n$ ile $q_n$'yi @eq:gkm-recurrence ile, $p_{-1} = 1$, $q_{-1} = 0$, $p_0 = 0$, $q_0 = 1$'den başlayarak tanımlayın. $p_{n-1} q_n - p_n q_{n-1} = (-1)^n$ olduğunu Lean'de Mathlib ile ispatlayın.
:::

## Konuşalım

Bir arkadaşınız yeni bir sabitin sürekli kesrinin bir milyon basamağını hesaplar. Geometrik ortalama $2.6855$'tir ve arkadaşınız şöyle der: “Demek ki sabit Gauss yasasına uyuyor.” Hesap neyi göstermiştir?
