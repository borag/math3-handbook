---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/03-harmonic-drift/exercises.md
source_hash: "6d5d9453"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:drift-two-servers {level=1}
İki sunucuyla kuyruk $X_{n+1} = \max(X_n - 2, 0) + A_{n+1}$'dir; burada varışlar, ortalaması $\rho$ olan Poisson dağılımlıdır.

1. $\rho = 1.5$ için $V(x) = x$'in $0$'daki, $1$'deki ve $x \ge 2$'deki sürüklenmesini bulun.
2. Zincirin $\rho < 2$ için pozitif kalıcı olduğunu gösterin.
3. $\rho = 1.5$ ve $F = \{0, 1\}$ olsun. Wald özdeşliğiyle $\mathbb{E}_{10}[\tau_F]$'nin $18$ ile $20$ arasında olduğunu gösterin.
:::

::: exercise exr:drift-walk-numbers {level=1}
Yansıtılmış yürüyüşte $p = 0.7$ olsun. Yürüyüşün $4$'ten başlayıp $0$'a ulaşma olasılığını, $0$'dan başlayıp $0$'a geri dönme olasılığını ve $0$'a dönüşlerin ortalama sayısını bulun.
:::

::: exercise exr:drift-maximum {level=1}
$P$, sonlu bir $S$ kümesi üzerinde indirgenemez olsun.

1. Her harmonik fonksiyonun sabit olduğunu martingal kullanmadan gösterin. Fonksiyonun en büyük olduğu bir duruma bakın.
2. Her üst harmonik fonksiyonun sabit olduğunu gösterin.
3. Sonsuz bir $S$ kümesi için hangi adım bozulur?
:::

::: exercise exr:drift-walk-mean {level=1}
@eq:cmc-reflected-walk yansıtılmış yürüyüşünde $p < \frac12$ olsun. Durağan dağılımının ortalamasını sınırlamak için $V(x) = x^2$ ve @thm:drift-comparison kullanın. Sınırı kesin ortalamayla karşılaştırın ve ikisini de $p = 0.4$ için hesaplayın.
:::

::: exercise exr:drift-uniqueness {level=2}
$A \subseteq S$ boş olmayan bir küme olsun. $A$ üzerinde sınırlı bir $\varphi$ fonksiyonu için, $S$ üzerinde sınırlı olan, $A$ dışında harmonik olan ve $A$ üzerinde $f = \varphi$ olan $f$ fonksiyonlarını göz önüne alın. Sınırlı her $\varphi$ için böyle bir ve yalnız bir $f$'nin ancak ve ancak bütün $x$'ler için $\mathbb{P}_x(\tau_A < \infty) = 1$ ise var olduğunu gösterin.
:::

::: exercise exr:drift-outward-bounded {level=2}
@ex:drift-outward örneğindeki dışa doğru yürüyüşü, @eq:drift-outward ile verilen $h$ fonksiyonuyla göz önüne alın.

1. Bu yürüyüşün her harmonik fonksiyonunun $\alpha + \beta h$ biçiminde olduğunu gösterin. Demek ki bütün harmonik fonksiyonları sınırlıdır.
2. $-3$'ten başlayan yürüyüşün $+\infty$'a gitme olasılığını bulun.
3. $\mathbb{Z}$ üzerindeki, olasılığı her yerde $p = 0.6$ olan yürüyüşün $(\frac23)^x$ harmonik fonksiyonu vardır. Bu neden onun Liouville özelliğiyle çelişmez?
:::

::: exercise exr:drift-least {level=2}
$F \subseteq S$ sonlu ve boş olmayan bir küme olsun.

1. $V(x) = \mathbb{E}_x[\tau_F]$'nin, $F$ dışında $PV \le V - 1$ olan en küçük $V : S \to [0, \infty]$ fonksiyonu olduğunu gösterin.
2. $p = 0.4$ olan yansıtılmış yürüyüş ve $F = \{0\}$ için, $F$ dışında $PV = V - 1$ olan bütün $V \ge 0$ fonksiyonlarını bulun. Hangisi en küçüktür?
:::

::: exercise exr:drift-general-arrivals {level=2}
@eq:drift-queue kuyruğunda varışların $\mathbb{N}$ üzerinde, ortalaması $\rho < 1$ ve varyansı $\sigma^2 < \infty$ olan ve zinciri $\mathbb{N}$ üzerinde indirgenemez yapan herhangi bir dağılımı olsun.

1. $\pi(0) = 1 - \rho$ olduğunu ve şunu gösterin:
$$ \sum_x x \, \pi(x) \le \frac{\rho}{2} + \frac{\sigma^2}{2 (1 - \rho)} . $$ {#eq:drift-general-mean}
2. $\mathbb{E}[A_1^3] < \infty$ olsun. $V(x) = x^3$ kullanarak $\sum_x x^2 \pi(x) < \infty$ olduğunu gösterin ve buradan @eq:drift-general-mean eşitsizliğinin bir eşitlik olduğunu çıkarın.
3. $A_1$, $0.4$ olasılıkla $2$, $0.6$ olasılıkla $0$ olsun. Ortalama sırayı aynı yükteki Poisson hâliyle karşılaştırın.
:::

::: exercise exr:drift-tail {level=2}
$\rho < 1$ olan @eq:drift-queue kuyruğu için, $V(x) = \rho^{-x}$ ve @eq:drift-queue-geometric kullanarak şunu gösterin:
$$ \sum_x \rho^{-x} \pi(x) \le \frac{(1 - \rho)^2 e^{1 - \rho}}{1 - \rho \, e^{1 - \rho}} . $$
Buradan $\pi(\{k, k + 1, \ldots\})$ için bir sınır çıkarın ve onu $\rho = 0.8$ ve $k = 20$ için hesaplayın.
:::

::: exercise exr:drift-plane {level=3}
$x \ne 0$ olan $x \in \mathbb{Z}^2$ için $V(x) = (\log |x|)^{1/2}$ ve $V(0) = 0$ olsun. Basit rastgele yürüyüş için $V$'nin sürüklenmesinin yeterince büyük bütün $|x|$ değerlerinde negatif olduğunu gösterin. Buradan, yolları saymadan, $\mathbb{Z}^2$ üzerindeki yürüyüşün kalıcı olduğunu çıkarın. $\log |x|$ neden daha kötü bir seçimdir?
:::

::: exercise exr:drift-green {level=3}
$P$ indirgenemez ve geçici olsun ve $G(x, y) = \sum_{n \ge 0} P^n(x, y)$, $x$'ten başlayınca $y$'ye yapılan ziyaretlerin ortalama sayısı olsun.

1. $x \mapsto G(x, y)$ fonksiyonunun sınırlı ve üst harmonik olduğunu, $y$ dışında harmonik olduğunu ve sabit olmadığını gösterin.
2. Buradan, indirgenemez bir zincirin ancak ve ancak sınırlı her üst harmonik fonksiyon sabit ise kalıcı olduğunu çıkarın. Bunu, karşıtı yanlış olan @prop:drift-liouville ile karşılaştırın.
3. $\mathbb{Z}$ üzerindeki, yukarı adım olasılığı her yerde $p = 0.6$ olan yürüyüş için $G(x, 0)$'ı her $x$ için bulun. $0$'daki sürüklenmeyi kontrol edin.
:::

::: exercise exr:drift-finite-range {level=3}
$\xi_1, \xi_2, \ldots$, $\mathbb{Z}^d$'de sonlu sayıda değer alan, ortalaması $0$ ve kovaryans matrisi $\sigma^2 > 0$ ile $\sigma^2 I$ olan, bağımsız ve aynı dağılımlı adımlar olsun. $X_n = x + \xi_1 + \cdots + \xi_n$ yürüyüşü $\mathbb{Z}^d$ üzerinde indirgenemez olsun ve $d \ge 3$ olsun. Yürüyüşün geçici olduğunu gösterin.
:::

::: exercise exr:drift-reducible {level=3}
$F$, $V$ ve $\varepsilon$, @eq:drift-foster koşulunu sağlasın, ama $P$ herhangi bir geçiş matrisi olsun; indirgenemez olması gerekmez.

1. Pozitif kalıcı durumlardan oluşan en az bir kapalı sınıf olduğunu gösterin.
2. En çok $|F|$ kapalı sınıf olduğunu ve bunların her birinin pozitif kalıcı olduğunu gösterin.
3. Zincirin her başlangıçtan bunlardan birine hemen hemen kesin olarak girdiğini gösterin.
:::

::: exercise exr:drift-log-correction {level=3}
@prop:drift-birth-death önermesindeki zincirin yukarı adım olasılığı, yeterince büyük bütün $x$ için şu olsun:
$$ p_x = \frac12 + \frac{1}{4x} + \frac{c}{x \log x} . $$
$V(x) = (\log x)^\beta$ kullanarak zincirin $c < \frac14$ için kalıcı, $c > \frac14$ için geçici olduğunu gösterin.
:::

::: exercise exr:drift-foster-queue {level=4 source=foster1953}
@eq:drift-queue kuyruğundaki varışların dağılımı $a_k = \mathbb{P}(A_1 = k)$ olsun; burada $a_0 > 0$, $a_0 + a_1 < 1$ ve $\rho$ ortalaması sonludur. $0 \le s \le 1$ için $a(s) = \sum_k a_k s^k$ olsun.

1. Zincirin indirgenemez olduğunu, $\rho < 1$ için pozitif kalıcı, $\rho = 1$ için sıfır kalıcı ve $\rho > 1$ için geçici olduğunu gösterin.
2. $\rho < 1$ için, $0 \le s < 1$ iken $a(s) > s$ olduğunu ve durağan dağılımın üreten fonksiyonunun şu olduğunu gösterin:
$$ \sum_x \pi(x) s^x = (1 - \rho) \, \frac{(1 - s) \, a(s)}{a(s) - s} , \qquad 0 \le s < 1 . $$ {#eq:drift-generating}
3. Poisson varışları için buradan $\pi(1) = (1 - \rho)(e^\rho - 1)$ eşitliğini çıkarın ve onu $\rho = 0.8$ için hesaplayın.
:::

::: exercise exr:drift-general-state {level=4 source=meyn2009}
Sonlu kümenin yerini, içinden başlayan zincirin başlangıcını unuttuğu bir $C$ kümesi aldığında, sürüklenme koşulları genel bir durum uzayı üzerindeki zincirler için de işler. $\mathbb{R}$ üzerinde bir hâl şudur. $0 < |a| < 1$ olsun, $\xi_1, \xi_2, \ldots$ bağımsız standart normal değişkenler olsun ve $X_{n+1} = a X_n + \xi_{n+1}$ olsun.

1. $V(x) = 1 + x^2$ için $\mathbb{E}_x[V(X_1)] = a^2 V(x) + 2 - a^2$ olduğunu gösterin.
2. $a^2 < \lambda < 1$ ve $C = \{x : V(x) \le (2 - a^2)/(\lambda - a^2)\}$ olsun. $\mathbb{E}_x[V(X_1)] \le \lambda V(x) + (2 - a^2) \mathbf{1}_C(x)$ ve $\mathbb{E}_x[\lambda^{-\tau_C}] \le V(x)$ olduğunu gösterin.
3. $\mathbb{P}_x(X_1 \in B) \ge \delta \nu(B)$ eşitsizliğini bütün $x \in C$ ve bütün $B$ Borel kümeleri için sağlayan bir $\delta > 0$ sayısı ve $\mathbb{R}$ üzerinde bir $\nu$ olasılığı olduğunu gösterin.
4. Ortalaması $0$ ve varyansı $1/(1 - a^2)$ olan $\pi$ normal dağılımının durağan olduğunu ve $X_n$'nin dağılımının her başlangıçtan $\pi$'ye zayıf yakınsadığını gösterin. $\int V \, d\pi$'yi, @thm:drift-comparison teoreminin düşündürdüğü $(2 - a^2)/(1 - \lambda)$ sınırıyla karşılaştırın.
:::

::: exercise exr:drift-compute {level=2 compute=true}
$\rho = 0.95$ olan kuyruğu $x = 50$'den başlatın.

1. $\mathbb{E}_{50}[\tau_0]$'ı kestirmek için `examples/P4/drift` içindeki `MeanTimeToEmpty` fonksiyonunu $10^4$ çalıştırmayla kullanın ve @eq:drift-queue-empty ile karşılaştırın.
2. $\mathbb{P}_x$ altında $\tau_0$'ın varyansının $x \rho / (1 - \rho)^3$ olduğunu gösterin. 1. maddedeki fark olağan mıdır?
3. Kaç çalıştırma $1$ adımlık bir standart hata verir?
:::

::: exercise exr:drift-lean-supermartingale {level=2 lean=true}
@lem:drift-supermartingale lemmasının ispatı, negatif olmayan üst martingallerin yakınsaklığını kullanır. Mathlib yakınsaklık teoremini, $L^1$ içinde sınırlı alt martingaller için, `MeasureTheory.Submartingale.exists_ae_tendsto_of_bdd` adıyla ifade eder. Negatif olmayan üst martingaller için olan biçimini türetin.

```lean
import Mathlib.Probability.Martingale.Convergence
open MeasureTheory Filter Topology

example {Ω : Type*} {m0 : MeasurableSpace Ω} {μ : Measure Ω} [IsFiniteMeasure μ]
    {ℱ : Filtration ℕ m0} {f : ℕ → Ω → ℝ} (hf : Supermartingale f ℱ μ)
    (h0 : ∀ n ω, 0 ≤ f n ω) :
    ∀ᵐ ω ∂μ, ∃ c, Tendsto (fun n => f n ω) atTop (𝓝 c) := by
  sorry
```
:::
