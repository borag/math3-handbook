---
title: Alıştırmalar
source: content/P1-probability/13-simulation/exercises.md
source_hash: "5269f35c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sim-inverse-practice {level=1}
Her dağılım için ters dönüşüm yöntemiyle kantil fonksiyonu $F^{-1}$'i ve $u = 0.25$ için örneği bulun.

1. $[0, 1]$ üzerinde $f(x) = 2x$ yoğunluğu.
2. $\mathbb{R}$ üzerinde $F(x) = \frac12 + \frac1\pi \arctan x$ olan Cauchy dağılımı.
3. $\mathbb{R}$ üzerinde $F(x) = 1 / (1 + e^{-x})$ olan lojistik dağılım.
:::

::: exercise exr:sim-lcg-hand {level=1}
$x_{k+1} = a x_k \bmod 7$ üretecini 1 tohumundan başlayarak önce $a = 3$ ile, sonra $a = 2$ ile çalıştırın. Her durumda periyodu bulun. 0 tohumundan başlarsanız ne olur? $\{1, \dots, 6\}$ içinde hangi $a$ çarpanları 6 periyodunu verir?
:::

::: exercise exr:sim-discrete-order {level=1}
$\{1, 2, 3, 4\}$ üzerindeki bir dağılımda $p(k) = k / 10$ olsun.

1. Bu dağılımdan @sec:sim-discrete kısmındaki tablo yöntemiyle $U = 0.35$ ve $U = 0.72$ için örnek çekin.
2. Değerler 1, 2, 3, 4 sırasıyla denendiğinde ve 4, 3, 2, 1 sırasıyla denendiğinde doğrusal aramanın ortalama karşılaştırma sayısını bulun.
:::

::: exercise exr:sim-sample-size {level=1}
Bir simülasyon, $0.3$ civarındaki bir $p$ olasılığını kestiriyor. Yarı genişliği $0.005$ olan $\%95$'lik bir güven aralığı için kaç örnek gerekir? Her $p$ için kaç örnek yeter? Yarı genişlik yarıya indiğinde bu sayı nasıl değişir?
:::

::: exercise exr:sim-chi-squared-hand {level=1}
$\{0, 1, 2\}$ üzerindeki $(0.5, 0.3, 0.2)$ dağılımının bir örnekleyicisi 1000 çekilişte $(540, 280, 180)$ sayımlarını veriyor. @def:sim-chi-squared tanımındaki $X^2$'yi hesaplayın. Test, $0.05$ düzeyinde dağılımı reddeder mi?
:::

::: exercise exr:sim-alias-hand {level=2}
$\{0, 1, 2, 3\}$ üzerindeki $\left(\frac12, \frac13, \frac1{12}, \frac1{12}\right)$ dağılımının takma ad tablosunu kurun. Bunu @alg:alias-method ile yapın ve Go kodunun yaptığı gibi her listenin son elemanını alın. Tablonun dağılımı verdiğini @eq:sim-alias-law ile kontrol edin.
:::

::: exercise exr:sim-integral-transform {level=2}
@thm:inverse-transform teoreminin 2. maddesini ispatlayın. $0 < u < 1$ için $y = F^{-1}(u)$ olsun. $F(y) = u$ ve $\{F(X) \ge u\} = \{X \ge y\}$ olduğunu gösterin, sonra $\mathbb{P}(F(X) \le u) = u$ sonucuna varın.
:::

::: exercise exr:sim-antithetic-square {level=2}
$\int_0^1 u^2 \, du = \frac13$ integralini $2n$ düzgün sayıyla kestirin.

1. Sade kestiricinin varyansını bulun.
2. $n$ çiftli antitetik kestiricinin varyansını ve iki varyansın oranını bulun.
3. $h(u) = (u - \frac12)^2$ için tekrarlayın. @prop:sim-antithetic burada neden yardımcı olmaz?
:::

::: exercise exr:sim-metropolis-hand {level=2}
$\{1, 2, 3, 4\}$ üzerinde $\pi(i) \propto i$ olsun. Öneri, $\frac12$'şer olasılıkla $i - 1$'e ya da $i + 1$'e gider ve $\{1, 2, 3, 4\}$ dışına çıkan öneri reddedilir. @alg:metropolis algoritmasının geçiş matrisini yazın. Ayrıntılı dengeyi kontrol edin ve zincirin neden $\pi$'ye yakınsadığını söyleyin.
:::

::: exercise exr:sim-ks-free {level=2}
@prop:sim-ks-free önermesini ispatlayın. $X_k = F^{-1}(U_k)$ yazın, burada $U_k$ bağımsız düzgün değişkenlerdir (@thm:inverse-transform). $F_n(x) = G_n(F(x))$ olduğunu gösterin ve $F$'nin değerleri üzerindeki supremumun $[0, 1]$ üzerindeki supremum olduğunu gösterin.
:::

::: exercise exr:sim-lean {level=2 lean=true}
Mathlib'de `ℝ` üzerindeki `volume`, Lebesgue ölçüsüdür ve $U$ düzgün sayısı, `volume` altında `Set.Ioc 0 1` kümesinin bir noktasıdır. @thm:inverse-transform teoreminin ölçü gerektiren adımını ispatlayın: $G$, $(0, 1]$ üzerinde $G(u) \le x \iff u \le F(x)$ değiştirme kuralını sağlıyorsa ve $F \le 1$ ise, $G(U) \le x$ olan kümenin ölçüsü $F(x)$'tir.

```lean
open MeasureTheory Set

example (F G : ℝ → ℝ) (hF : ∀ x, F x ≤ 1)
    (hG : ∀ u ∈ Ioc (0 : ℝ) 1, ∀ x, G u ≤ x ↔ u ≤ F x) (x : ℝ) :
    volume {u : ℝ | u ∈ Ioc 0 1 ∧ G u ≤ x} = ENNReal.ofReal (F x) := by
  sorry
```
:::

::: lean exr:sim-lean
:::

::: exercise exr:sim-envelope-compute {level=2 compute=true}
`examples/P1/sampling` içindeki `Reject` fonksiyonunu kullanarak düzgün öneriyle $\operatorname{Beta}(2, 4)$ dağılımından örnek çekin: bir kez doğru $M = 2.109375$ sabitiyle, bir kez de tepe noktası yakınında @eq:sim-envelope koşulunu bozan $M = 1.5$ ile. Her seferinde $10^5$ örnek çekin, ortalamaları ve $D_n$ uzaklıklarını $1.36 / \sqrt n$ sınırıyla karşılaştırın. İkinci örnekleyici hangi dağılımdan çeker?
:::

::: exercise exr:sim-metropolis-compute {level=2 compute=true}
`examples/P1/sampling` içindeki Metropolis zincirini @ex:sim-two-humps örneğindeki iki tümsek üzerinde $w = 0.5$ ve $w = 2.5$ ile $2 \cdot 10^5$ adım boyunca çalıştırın. İlk 1000 adımı atın ve saf standart hatayı, 20 grup kullanan `BatchMeans` hatasıyla karşılaştırın. Korelasyonlu $n$ durumdan oluşan bir çalıştırma, $n_{\text{eff}} = n \, (\text{saf standart hata} / \text{grup standart hatası})^2$ bağımsız örneğe değerdir. Her iki adım büyüklüğü için $n_{\text{eff}}$'i hesaplayın.
:::

::: exercise exr:sim-rejection-general {level=3}
@thm:rejection-correct teoreminin iki genellemesini ispatlayın.

1. Kesikli dağılımlar: $p$ ve $q$, sayılabilir bir küme üzerinde her $x$ için $p(x) \le M q(x)$ olan dağılımlar olsun. $V$ düzgün olmak üzere, $V M q(Y) \le p(Y)$ olduğunda $Y \sim q$ önerisini kabul edin. Çıktının dağılımının $p$ olduğunu ve kabul oranının $\frac1M$ olduğunu gösterin.
2. Normalize edilmemiş yoğunluklar: $\tilde f = c f$ olsun, burada $c > 0$ bilinmeyen bir sabittir ve $\tilde f \le \tilde M g$ olsun. $V \tilde M g(Y) \le \tilde f(Y)$ olduğunda kabul edin. Çıktının yoğunluğunun $f$ olduğunu gösterin ve kabul oranını bulun.
:::

::: exercise exr:sim-box-muller-full {level=3}
@thm:box-muller teoremini ispatlayın. $u_1 = e^{-(z_1^2 + z_2^2)/2}$ ve $u_2 = \theta / (2\pi)$ olmak üzere $(z_1, z_2) \mapsto (u_1, u_2)$ ters dönüşümünü yazın; burada $\theta \in [0, 2\pi)$, $(z_1, z_2)$'nin açısıdır. Jacobi determinantını hesaplayın ve @thm:jd-change-of-variables ile $(Z_1, Z_2)$'nin yoğunluğunu bulun.
:::

::: exercise exr:sim-polar-method {level=3}
@ex:sim-polar-method örneğinde $(V_1, V_2)$, merkezi çıkarılmış birim diskte düzgün olsun ve $V_1 = \sqrt S \cos \Theta$, $V_2 = \sqrt S \sin \Theta$ yazın.

1. $S$'nin $(0, 1)$ üzerinde düzgün olduğunu, $\Theta$'nın $[0, 2\pi)$ üzerinde düzgün olduğunu ve ikisinin bağımsız olduğunu gösterin.
2. @thm:box-muller ile kutupsal yöntemin iki bağımsız standart normal sayı verdiği sonucuna varın.
3. Her çıktı çifti için ortalama düzgün çift sayısının $\frac4\pi$ olduğunu gösterin.
:::

::: exercise exr:sim-control-optimal {level=3}
@eq:sim-control eşitliğini ispatlayın. Sonra $U$, $(0, 1)$ üzerinde düzgün olmak üzere $h(u) = e^u$ ve $c(u) = u$ alın. $b^*$ ve $\rho_{hc}^2$'yi hesaplayın ve kontrol değişkeninin varyansın $\%98$'ini ortadan kaldırdığı iddiasını kontrol edin.
:::

::: exercise exr:sim-antithetic-monotone {level=3}
$h$ monoton ve $\mathbb{E}[h(U)^2] < \infty$ olsun. @prop:sim-antithetic önermesinin son iddiası olan $\operatorname{Cov}(h(U), h(1 - U)) \le 0$ eşitsizliğini ispatlayın. $U$'nun bağımsız bir kopyası $V$'yi alın ve $\big( h(U) - h(V) \big) \big( h(1 - U) - h(1 - V) \big)$ çarpımının işaretine bakın.
:::

::: exercise exr:sim-hastings {level=3}
$\pi > 0$ sonlu bir küme üzerinde bir dağılım olsun ve $Q$, $Q(i, j) > 0$ olması ile $Q(j, i) > 0$ olması aynı anlama gelen bir geçiş matrisi olsun. $i$ durumundan $Q(i, j)$ olasılığıyla $j$'yi önerin ve şu olasılıkla kabul edin:
$$ a(i, j) = \min\Big( 1, \frac{\pi(j) \, Q(j, i)}{\pi(i) \, Q(i, j)} \Big) . $$
Zincirin $\pi$ ile ayrıntılı dengeyi sağladığını gösterin, böylece @prop:detailed-balance-stationary gereğince $\pi$ durağandır. Algoritma için $\pi$'nin bir sabit çarpan dışında bilinmesinin yettiğini gösterin.
:::

::: exercise exr:sim-importance {level=3}
Önem örneklemesi. $f$ ve $g$, $h f \ne 0$ olan her yerde $g > 0$ olan yoğunluklar olsun ve $Y_1, \dots, Y_n$, $g$ yoğunluklu bağımsız değişkenler olsun.

1. $\hat\theta = \frac1n \sum_k h(Y_k) f(Y_k) / g(Y_k)$ ifadesinin $\theta = \mathbb{E}_f[h(X)]$ için yansız bir kestirici olduğunu gösterin ve varyansını bulun.
2. $h \ge 0$ ve $\theta > 0$ için $g = h f / \theta$ seçiminin varyansı 0 yaptığını gösterin. Bir program bu $g$'yi neden kullanamaz?
3. $Z \sim \mathcal N(0, 1)$ için $p = \mathbb{P}(Z > 4) \approx 3.167 \cdot 10^{-5}$ olsun. $g$, $\mathcal N(4, 1)$ yoğunluğu olmak üzere ağırlığın $f(y) / g(y) = e^{8 - 4y}$ olduğunu gösterin. Bir terimin varyansının $e^{16} (1 - \Phi(8)) - p^2$ olduğunu gösterin. $\%10$'luk göreli hata için gereken örnek sayısını sade kestiriciyle karşılaştırın.
:::

::: exercise exr:sim-alias-split {level=3}
@alg:alias-method algoritmasının doğru bir tabloyla bittiğini ve en çok $n - 1$ sütunun takma adının kendi değerinden farklı olduğunu ispatlayın. İpucu: henüz bitmemiş sütunların yüksekliklerinin toplamının her zaman onların sayısına eşit olduğunu gösterin.
:::

::: exercise exr:sim-randu-planes {level=4}
Bu alıştırma, Marsaglia'yı [@marsaglia1968] izleyerek $x_{k+1} = 65539 \, x_k \bmod 2^{31}$ olan RANDU üretecini inceler.

1. @eq:sim-randu-planes eşitliğini türetin ve $c$ tam sayısının $-5, \dots, 9$ değerlerinden biri olduğunu gösterin.
2. $9x - 6y + z = c$ düzlemlerinden komşu iki düzlem arasındaki uzaklığın $1 / \sqrt{118}$ olduğunu gösterin.
3. Düzgün ve bağımsız $U_0, U_1, U_2$ için $S = 9 U_0 - 6 U_1 + U_2$ toplamının bir $f_S$ yoğunluğu vardır. RANDU üçlülerinin $c$ düzlemindeki payının neden $f_S(c)$'ye yakın olması gerektiğini açıklayın. $f_S(-5)$ ve $f_S(2)$'yi hesaplayın ve @sec:sim-testing kısmındaki $10^6$ üçlünün 9356 ve 111 655 sayımlarıyla karşılaştırın.
4. Marsaglia, $m$ modüllü herhangi bir doğrusal kongrüans üretecinin üçlülerinin en çok $(6m)^{1/3}$ paralel düzlem üzerinde yer aldığını ispatladı. Bu sınırı $m = 2^{31}$ için hesaplayın ve 15 ile karşılaştırın.
:::
