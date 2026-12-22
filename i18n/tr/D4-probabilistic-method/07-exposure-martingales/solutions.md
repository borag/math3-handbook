---
title: "Çözümler"
source: content/D4-probabilistic-method/07-exposure-martingales/solutions.md
source_hash: "2f0af132"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:expo-opening
1. Burada $\sqrt{n - 1} = \sqrt{399} \approx 19.97$'dir, dolayısıyla aralık $\mathbb{E}[\chi(G)] \pm 39.95$'tir. En az $1 - 2e^{-2} \approx 0.729$ olasılıkla geçerlidir.
2. Beklenen değer, $p = 400^{-0.9}$ ile $\binom{400}{3} p^3$'tür ve yaklaşık $0.998$'dir. Beklenen değeri bu olan bir Poisson sayımı yaklaşık $e^{-1} \approx 0.37$ olasılıkla 0'dır, dolayısıyla örneklerin büyük bir bölümünde üçgen olmamalıdır. 1000 örneğin hepsinde $\chi = 3$'tür, dolayısıyla birçoğunda, uzunluğu tek sayı olan ve üçgenden daha uzun bir döngü bulunmalıdır.
3. $Y_i - Y_{i-1}$ adımı, $f$'nin yalnızca $i$ köşesinin ayrıtlarında farklı olan iki çizgedeki değerlerinin farkının, açığa çıkarılmamış bölüm üzerinden ortalamasıdır. Böyle her fark en çok 1'dir, dolayısıyla ortalamaları en çok 1'dir.
:::

::: answer chk:expo-exposure
1. $X_0$, $X_1$'in iki değerinin ortalamasıdır, dolayısıyla $X_1 = 2 \cdot 151/64 - 81/32 = 35/16$.
2. İkisi için de hayır. Yalıtılmış iki köşe arasındaki bir ayrıt, yalıtılmış köşelerin ikisini yok eder. $v$'den $k$ yalıtılmış köşeye giden ayrıtlar bunların $k + 1$'ini yok eder.
3. $c_k = 1$ ve $C = 100$ ile her kuyruk en çok $e^{-2 \cdot 225/100} = e^{-4.5} \approx 0.0111$'dir.
:::

::: answer chk:expo-chromatic
1. $Y(G) = 0$, $G$'nin kendisinin $u$ renkle bir boyaması olması, yani $\chi(G) \le u$ demektir.
2. $\lambda = \sqrt{\ln(100)/2} \approx 1.517$ ve $c = 2\lambda \approx 3.035$.
3. $p = 1/2$ için $G(n, 1/2)$ yüksek olasılıkla $K_4$ içerir; $K_4$ ise 3-boyanabilir değildir.
:::

::: answer chk:expo-applications
1. $2e^{-2\lambda^2} = 0.05$ eşitliği $\lambda = \sqrt{\ln(40)/2} \approx 1.358$ verir ve pencere $\mathbb{E}\alpha(G) \pm 1.358 \sqrt{99} \approx \pm 13.5$'tir.
2. $\varepsilon = 1$ için $\lambda = 0$ ve $w = 0$ elde ederiz, ama @thm:expo-bounded-differences $t > 0$ gerektirir ve ispatın kesin eşitsizliği bozulur.
3. $A$'nın ölçüsü yaklaşık $0.01216 \ge 0.01$'dir, bu yüzden $\varepsilon = 0.01$ alın. Yarıçap $\sqrt{800 \ln 100} \approx 60.70$'tir. Ağırlığı en az 238 olan bir noktanın $A$'ya uzaklığı en az 61'dir, dolayısıyla bu noktaların ölçüsü en çok $0.01$'dir. Gerçek ölçüleri yaklaşık $8.5 \cdot 10^{-5}$'tir.
:::

::: answer chk:expo-talagrand
1. $U_A(x)$'in tek elemanı $u(x, y)$ vektörüdür, dolayısıyla $V_A(x) = \{u(x, y)\}$ ve bu vektörün uzunluğu, içindeki birlerin sayısının kareköküdür.
2. $n \ge 3$ için hayır. $f(y) \ge 1$ değeri, yalıtılmış bir köşedeki $n - 1$ ikilinin hepsinin ayrıt olmamasını gerektirir ve $|I| \le 1$ olan bir $I$ kümesi bunları sabitleyemez.
3. Evet: tura gelen $s$ atış $X \ge s$ olduğuna sertifika olur ve $X$, sabiti 1 olan bir Lipschitz fonksiyonudur. $N$ çift sayı ise ortanca $m = N/2$'dir ve $\mathbb{P}(X \le N/2 - t\sqrt{N/2}) \le 2e^{-t^2/4}$ olur. Hoeffding eşitsizliği aynı olay için $e^{-t^2}$ verir, dolayısıyla burada sonucun ölçeği doğru, ama sabiti daha kötüdür.
:::

::: answer chk:expo-lis
1. $100^{40}/(40!)^2 \approx 1.50 \cdot 10^{-16}$'dır; daha zayıf olan biçim ise $(e^2/16)^{40} \approx 3.79 \cdot 10^{-14}$ verir.
2. Kuyruklar $e^{-u^2/(4m)}$ ve $e^{-u^2/(4(m + u))}$'dur. $s = u/n^{1/4}$ cinsinden, $m_n$'ye bağlı olmayan bir sınır elde etmek için ispat, $m_n$ için $\sqrt{n}$ mertebesinde bir üst sınır gerektirir.
3. $4e^{-s^2/16} = 0.01$ eşitliği $s = 4\sqrt{\ln 400} \approx 9.791$ verir; bu en çok $n^{1/4} = 10$'dur. Yarı genişlik $s n^{1/4} \approx 97.91$'dir.
:::

::: answer chk:expo-limits
1. $\sqrt{10^6} = 1000$ ve $10^6/(2 \log_2 10^6) \approx 25\,086$. Pencere, değerin yaklaşık yüzde 4'üdür, dolayısıyla değeri vermez.
2. Bir ikili, $K_n$'nin $n - 2$ üçgeninde bulunur ve ikili verildiğinde bunların her biri $p^2 = 1/n$ olasılıkla bulunur. Demek ki beklenen değer $(n - 2)/n < 1$'dir, en kötü durum ise $n - 2$'dir.
:::

## Çözümler ve ipuçları

::: solution exr:expo-triangles
Bir ikili $K_n$'nin $n - 2$ üçgeninde, bir köşe ise $\binom{n - 1}{2}$ üçgeninde bulunur, dolayısıyla $c = n - 2$ ve $c' = \binom{n - 1}{2}$. $K_n$ çizgesi ile $K_n$'nin bir ayrıtı ya da bir köşedeki ayrıtları çıkarılmış hâli karşılaştırılınca ikisine de ulaşıldığı görülür. Ayrıtları açığa çıkarmanın $N = \binom{n}{2}$ koordinatı vardır ve $(n - 2)\sqrt{N}$ büyüklüğünde bir pencere verir. Köşeleri açığa çıkarmanın $n - 1$ koordinatı vardır; bunlar $2 \le i \le n$ için $i$ köşesinden $[i - 1]$'e giden ikililerdir ve $\binom{n - 1}{2} \sqrt{n - 1}$ verir. İkincinin birinciye oranı $(n - 1)/\sqrt{2n}$'dir ve bu, $n \ge 4$ için 1'den büyüktür. Demek ki $n \ge 4$ için daha küçük pencereyi ayrıtları açığa çıkarmak, $n = 3$ için köşeleri açığa çıkarmak verir.
:::

::: solution exr:expo-independence-lipschitz
$H'$, $H$'ye bir $\{a, b\}$ ayrıtı eklenmiş hâli olsun. $H'$'nün bir bağımsız kümesi $H$'de bağımsızdır, dolayısıyla $\alpha(H') \le \alpha(H)$. $I$, $H$'de bağımsızsa $I \setminus \{a\}$ $H'$'de bağımsızdır, dolayısıyla $\alpha(H') \ge \alpha(H) - 1$. İki köşe için boş çizgede $\alpha = 2$, $K_2$'de $\alpha = 1$'dir. $\chi$ için, $H'$'nün bir boyaması $H$'yi boyar ve $H$'nin, $a$'ya yeni bir renk verilmiş bir boyaması $H'$'yü boyar, dolayısıyla $\chi(H) \le \chi(H') \le \chi(H) + 1$. Aynı iki çizgede $\chi = 1$ ve $\chi = 2$'dir.
:::

::: solution exr:expo-azuma-hundred
@prop:mart-azuma önermesinin 1. maddesi $e^{-s^2/200}$ verir ve $s \ge \sqrt{200 \ln 100} \approx 30.35$ için $e^{-s^2/200} \le 0.01$'dir. $c_k = 1$ ile @thm:expo-bounded-differences $e^{-2s^2/100}$ verir; bu, $s \ge \sqrt{50 \ln 100} \approx 15.17$, yani birinci değerin yarısı için en çok $0.01$'dir.
:::

::: solution exr:expo-clique-three
Klik sayısı boş çizge için 1, üçgen için 3 ve öteki 6 çizge için 2'dir, dolayısıyla $X_0 = (1 + 12 + 3)/8 = 2$. Birinci ikili bir ayrıtsa öteki iki ikili $2, 2, 2, 3$ değerlerini verir, dolayısıyla $X_1 = 9/4$. Değilse $1, 2, 2, 2$ değerlerini verirler, dolayısıyla $X_1 = 7/4$. $9/4$ ile $7/4$'ün ortalaması 2'dir.
:::

::: solution exr:expo-which-lipschitz
$n \ge 2$ olsun. Ayrıt sayısı tam olarak 1 değişir. Yalıtılmış köşelerin sayısı en çok 2 değişir ve yalıtılmış iki köşe arasındaki bir ayrıt 2'ye ulaşır. Her derece en çok 1 değişir, dolayısıyla en büyük derece de öyle; boş çizge ile $K_2$ arasındaki fark ise 1'dir. Bir ayrıt en çok iki bileşeni bir bileşende birleştirir, dolayısıyla bileşenlerin sayısı en çok 1 değişir ve aynı iki çizge buna ulaşır. Demek ki sırasıyla $c = 1, 2, 1, 1$'dir.
:::

::: solution exr:expo-vertex-edges
$G_i$, $G$'nin $[i]$ üzerinde üretilmiş alt çizgesi olsun. $[i]$'nin içindeki ikililer verildiğinde öteki $N - \binom{i}{2}$ ikilinin her biri $p$ olasılıkla ayrıttır, dolayısıyla $Y_i = e(G_i) + (N - \binom{i}{2}) p$. O zaman $Y_i - Y_{i-1} = d_i - (i - 1)p$ olur; burada $d_i$, $i$'den $[i - 1]$'e giden ayrıtların sayısıdır. $0 \le d_i \le i - 1$ olduğundan adım $[-(i - 1)p, (i - 1)(1 - p)]$'dedir; bu, uzunluğu $i - 1$ olan bir aralıktır. @thm:expo-bounded-differences, köşe koordinatları üzerinde $c_i = i - 1$ ile $C = \sum_{i=1}^{n-1} i^2 = (n - 1) n (2n - 1)/6$, yani $n^{3/2}$ büyüklüğünde bir pencere verir. Ayrıtları açığa çıkarmak, büyüklüğü $n$ olan $\sqrt{N}$'yi verir ve bu daha iyidir.
:::

::: solution exr:expo-from-azuma
$M_k - M_{k-1}$ adımı, $x \in \Omega_k$ üzerinden $g_k(\xi_1, \dots, \xi_k) - g_k(\xi_1, \dots, \xi_{k-1}, x)$'in bir ortalamasıdır ve her terimin mutlak değeri en çok $c_k$'dir. Demek ki $|M_k - M_{k-1}| \le c_k$ ve @prop:mart-azuma önermesinin 1. maddesi $\mathbb{P}(Z - \mathbb{E}Z \ge t) \le e^{-t^2/(2C)}$ verir. $t = \lambda\sqrt{C}$'de bu $e^{-\lambda^2/2}$'dir; @eq:expo-bounded-differences ise $e^{-2\lambda^2}$ verir. Bir $\varepsilon$ düzeyi için birincisi $\lambda = \sqrt{2 \ln(1/\varepsilon)}$, ikincisi bunun yarısı olan $\sqrt{\ln(1/\varepsilon)/2}$'yi gerektirir.
:::

::: solution exr:expo-clique-windows
Klik sayısı ayrıt Lipschitz'dir ve köşe Lipschitz'dir. @cor:expo-graph-lipschitz sonucunun 1. maddesi $\mathbb{P}(|\omega - \mathbb{E}\omega| \ge \lambda\sqrt{N}) \le 2e^{-2\lambda^2}$ verir; bu, $n/\sqrt{2}$ büyüklüğünde bir penceredir, $\lambda > \sqrt{2}$ için $n$'den büyüktür ve $\omega \le n$ olduğundan işe yaramaz. 2\. madde $\lambda\sqrt{n - 1}$ verir; bu da $\omega \approx 2\log_2 n$'den hâlâ çok daha büyüktür. @thm:smm-clique-two-point, $\omega$'yı 1'e yakınsayan bir olasılıkla iki değere yerleştirir. Burada ikinci moment yöntemi kazanır, çünkü klik sayımlarının kesin dağılımını kullanır.
:::

::: solution exr:expo-distinct-values
$X(y) \ge s$ ise $y$'nin değerlerinin birbirinden farklı olduğu $s$ konum seçin. Orada $y$ ile aynı olan her $z$'nin en az $s$ farklı değeri vardır, dolayısıyla $X$ sertifikalanabilirdir. $\xi_i$'nin değişmesi en çok bir değeri yok eder ve en çok bir değer ekler, dolayısıyla $X$ en çok 1 değişir. Tam sayı olan bir $m \ge 1$ ortancası için @cor:expo-median, $\mathbb{P}(X \le m - t\sqrt{m}) \le 2e^{-t^2/4}$ ve $b - t\sqrt{b} \ge m$ için $\mathbb{P}(X \ge b) \le 2e^{-t^2/4}$ verir. $X \le K$ olduğundan ölçek en çok $\sqrt{K}$'dir, oysa @thm:expo-bounded-differences $\sqrt{N}$ verir. $K$, $N$'den çok daha küçük olduğunda birincisi daha iyidir.
:::

::: solution exr:expo-lis-compute
`examples/D4/lis/lis_test.go` içindeki `TestScan` testi bu hesabı `Stats(n, 400, n)` ile yapar. $k$ numaralı örnek `rand.NewPCG(n, k)` üretecini kullanır, dolayısıyla tohum $n$'dir. Test aşağıdaki ortalamaları, ortancaları ve yayılımları, yayılımın $n^{1/4}$'e bölümünün azaldığını ve $n^{1/6}$'ya bölümünün $0.7$ ile $1$ arasında olduğunu kontrol eder.

| $n$ | ortalama | ortanca | ss | ss$/n^{1/4}$ | ss$/n^{1/6}$ |
| --- | --- | --- | --- | --- | --- |
| $10^3$ | 57.875 | 58 | 2.52 | 0.448 | 0.796 |
| $10^4$ | 192.2425 | 192 | 4.14 | 0.414 | 0.892 |
| $10^5$ | 621.245 | 621 | 6.34 | 0.356 | 0.930 |

$n^{1/4}$'e oran azalır, $n^{1/6}$'ya oran ise $0.79$ ile $0.93$ arasında kalır. Demek ki örneklere Baik, Deift ve Johansson'ın $n^{1/6}$ ölçeği uyar ve @thm:expo-lis teoreminin penceresi çok büyüktür. Ortalamalar, $63.25$, $200$ ve $632.46$ olan $2\sqrt{n}$'nin altındadır.
:::

::: solution exr:expo-lean-azuma
Mathlib eşitsizliği, her adım için bir $c_i$ parametresiyle ispatlar. $c_i = c$ sabitiyle parametrelerin toplamı $nc$'dir ve `simp` toplamı yeniden yazar.

```lean
import Mathlib.Probability.Moments.SubGaussian

open MeasureTheory ProbabilityTheory Real
open scoped NNReal

/-- Azuma-Hoeffding with the same parameter `c` at each step: if `Y 0` and each later increment,
given the past, have a sub-Gaussian mgf with parameter `c`, then the sum of the first `n` terms is
at least `ε` with probability at most `exp (-ε ^ 2 / (2 * (n * c)))`. -/
example {Ω : Type*} {mΩ : MeasurableSpace Ω} [StandardBorelSpace Ω] {μ : Measure Ω}
    [IsProbabilityMeasure μ] {ℱ : Filtration ℕ mΩ} {Y : ℕ → Ω → ℝ} {c : ℝ≥0}
    (h_adapted : StronglyAdapted ℱ Y) (h0 : HasSubgaussianMGF (Y 0) c μ) (n : ℕ)
    (h_subG : ∀ i < n - 1, HasCondSubgaussianMGF (ℱ i) (ℱ.le i) (Y (i + 1)) c μ)
    {ε : ℝ} (hε : 0 ≤ ε) :
    μ.real {ω | ε ≤ ∑ i ∈ Finset.range n, Y i ω} ≤ exp (-ε ^ 2 / (2 * ((n : ℝ) * c))) := by
  have h := measure_sum_ge_le_of_hasCondSubgaussianMGF (cY := fun _ ↦ c) h_adapted h0 n h_subG hε
  simpa [Finset.sum_const, Finset.card_range, nsmul_eq_mul] using h
```

Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: solution exr:expo-cube-half
$x \mapsto (1 - x_1, \dots, 1 - x_n)$ dönüşümü, $n/2$'den çok 1 içeren noktaları $n/2$'den az 1 içeren noktalara götürür, dolayısıyla bunlar küpün en çok yarısıdır ve $A$'nın en az $2^{n-1}$ noktası vardır. $|x| > n/2$ olan bir $x$'ten $A$'ya ulaşmak için en az $|x| - n/2$ tane 1'in 0 olması gerekir ve bu kadarı yeterlidir. Demek ki $r > 0$ ile $d_H(\xi, A) \ge r$, $|\xi| - n/2 \ge r$ demektir ve @thm:hoeffding $e^{-2r^2/n}$ verir. $r = \sqrt{n \ln(1/\varepsilon)/2}$ için bu en çok $\varepsilon$'dur. @thm:expo-cube $\varepsilon \le 1/2$ için uygulanır ve bunun iki katı olan $\sqrt{2n \ln(1/\varepsilon)}$'u verir. $\varepsilon = 1/2$ ve $n = 100, 400, 10^4$ için iki yarıçap sırasıyla $11.77$ ve $5.89$, $23.55$ ve $11.77$, $117.74$ ve $58.87$'dir.
:::

::: hint exr:expo-five-values
$k$-boyanabilir olmayan minimal bir $T$ kümesinin $t \ge k + 1$ köşesi vardır ve en küçük derecesi en az $k$'dir, dolayısıyla en az $kt/2$ ayrıtı vardır. @lem:expo-three-colorable lemmasının ispatını izleyin. Üssü $t$ olan kuvvetin tabanı en çok bir sabit çarpı $n t^{k/2 - 1} p^{k/2} \le c' n^{1/2 + k/4 - \alpha k/2}$'dir ve $n$'nin üssü $\alpha > 1/2 + 1/k$ için negatiftir. $k = 4$ ile, @thm:expo-shamir-spencer teoreminin ispatında 4 yeni renk kullanın.
:::

::: hint exr:expo-talagrand-hamming
@lem:expo-weights lemmasını $a_i = 1/\sqrt{N}$ ile kullanın. O zaman $\mathbb{P}(A) \, \mathbb{P}(d_H(\xi, A) \ge r) \le e^{-r^2/(4N)}$. $\mathbb{P}(A) \ge \varepsilon$ için, $r = \sqrt{8N \ln(1/\varepsilon)}$ olduğunda $\mathbb{P}(d_H(\xi, A) \ge r)$ en çok $\varepsilon$'dur; bu $r$, @thm:expo-cube teoreminin yarıçapının iki katıdır.
:::

::: hint exr:expo-lcs-talagrand
@thm:expo-certifiable teoreminin ispatında $|I| \le rb$ ve $k \ge t\sqrt{rb}$ birlikte $k/\sqrt{|I|} \ge t$ verir. Uzunluğu $s$ olan bir ortak alt diziye $2s$ harfi sertifika olur ve bir harfin değişmesi uzunluğu en çok 1 değiştirir. Uzunluk $n$ mertebesindedir, dolayısıyla $\sqrt{rb}$ ölçeği, P3'teki gibi, yine $\sqrt{n}$ mertebesindedir.
:::

::: hint exr:expo-matching
$s$ ayrık ayrıtın $s$ ikilisi $\nu \ge s$ olduğuna sertifika olur. $p = n^{-3/2}$ için ayrıtların beklenen sayısı yaklaşık $\sqrt{n}/2$'dir ve bunların azının ortak köşesi vardır. Demek ki $\nu$'nün ortancası $\sqrt{n}$ mertebesinde, @cor:expo-median sonucunun penceresi de $n^{1/4}$ mertebesindedir; buna karşılık $\sqrt{N}$, $n$ mertebesindedir.
:::

::: hint exr:expo-bounded-values
Makale, değerlerin sayısı üzerinde $\alpha$'ya bağlı bir sınır gösterir. Küçük $S$ kümesini boyayan adımı @exr:expo-five-values ile karşılaştırın.
:::

::: hint exr:expo-talagrand-general
Makale eşitsizliği, boyut üzerinde aynı tümevarımla ispatlar. Dışbükey örtüye uzaklığı ve tümevarımın kullandığı analiz lemmasını arayın.
:::
