---
title: Çözümler
source: content/N6-measure/01-riemann-not-enough/solutions.md
source_hash: "2f2bd25c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:riem-limits
1. $r_8 = \frac15$ değerinden sonra $r_9 = \frac25$, $r_{10} = \frac35$, $r_{11} = \frac45$, $r_{12} = \frac16$, $r_{13} = \frac56$ gelir.
2. Limit, $[0, 1)$ üzerinde $0$, $1$ noktasında $1$'dir. Bu fonksiyon Riemann integrallenebilirdir ve integrali $0 = \lim \frac{1}{n+1}$'dir. Yakınsaklık düzgün değildir, çünkü her $n$ için $\sup_{[0, 1)} x^n = 1$'dir.
3. $S_1 = [0, \frac38] \cup [\frac58, 1]$ olur ve $[\frac38, \frac12]$ ile $[\frac12, \frac58]$ yamaçlarının her biri $\frac12 \cdot \frac18 = \frac1{16}$ alanlı bir üçgen ekler. Böylece $d_1(g_1, \varphi_1) = \frac18$ bulunur.
:::

::: answer chk:riem-n3
1. $(0, \frac1{200})$ aralığı, $n > 200$ için $\frac1n$ noktalarını içerir. Diğer $200$ noktanın her birini uzunluğu $\frac1{50000}$ olan bir aralıkla örtün. Toplam $0.005 + 0.004 < 0.01$ olur.
2. Evet. Bunlar $k / 10^n$ sayılarıdır ve sayılabilir bir küme oluşturur, bu yüzden @prop:riem-rationals-null uygulanır.
3. İntegral $0$'dır. Thomae fonksiyonu irrasyonel sayılarda süreklidir, bu yüzden @thm:leb-criterion gereğince Riemann integrallenebilirdir. Her parça irrasyonel sayılar içerdiğinden alt toplamları $0$'dır.
:::

::: answer chk:riem-slicing
1. $E_1 = \{0 \le f < 2\} = [1, 2) \cup [3, 4]$ ve $E_2 = \{2 \le f < 4\} = [0, 1) \cup [2, 3)$ olur, ikisinin de uzunluğu $2$'dir. Alt toplam $0 \cdot 2 + 2 \cdot 2 = 4$, üst toplam $2 \cdot 2 + 4 \cdot 2 = 12$'dir. İntegral olan $7$ bunların arasındadır.
2. $E_1 = [0, \frac12)$, $E_2 = [\frac12, 1]$, $E_3 = \emptyset$ olur. Alt toplam $0 \cdot \frac12 + \frac12 \cdot \frac12 + 1 \cdot 0 = \frac14$'tür. @eq:riem-layer-cake eşitliğinin sağ tarafında $\frac12 |\{f \ge \frac12\}| + \frac12 |\{f \ge 1\}| = \frac14 + 0$ bulunur.
3. Hayır: $f(x) = x$ için $\{f \ge 0\} = [0, \infty)$ açık değildir. Bu küme, açık $\{f < t\}$ kümesinin tümleyeni olarak kapalıdır.
:::

::: answer chk:riem-length
1. $[0, 1]$, $[0, 1] \setminus \mathbb{Q}$ ile sayılabilir $\mathbb{Q} \cap [0, 1]$ kümesinin ayrık birleşimidir, bu yüzden $m([0, 1] \setminus \mathbb{Q}) = 1 - 0 = 1$ olur. Ayrıca @prop:riem-wish-consequences önermesinin 2. maddesi gereğince $m(\mathbb{Q}) = 0$'dır.
2. Kümeler $[0, 1)$ kümesine doğru artar ve $m(A_n) = 1 - \frac1n \to 1 = m([0, 1))$ olur.
3. Aralıklar ayrıktır, bu yüzden L3 ve L1'den $\sum_{n \ge 1} 2^{-n} = 1$ bulunur.
:::

::: answer chk:riem-vitali
1. $\frac12 - \frac13 = \frac16$ rasyonel olduğu için evet. $\frac12 - \frac{\sqrt 2}{2}$ irrasyonel olduğu için hayır.
2. $q_n \ne 0$ kadar öteleme, kümeyi $[0, 1)$ dışına çıkarır. Mod $1$ alınırsa kopyalar $[0, 1)$ aralığını tam olarak doldururdu, ama L2 $\mathbb{R}$'nin ötelemelerinden söz eder ve çemberin bir dönmesi bir kümenin iki parçasını farklı miktarlarda kaydırır. Doğru bu adımdan kaçınır.
3. Örtme bozulur: $x \in [0, 1)$ için $x - v$ rasyonel sayısı $(-1, 1)$ içindedir, her zaman $[-\frac12, \frac12]$ içinde değildir. Bu yüzden $1$ alt sınırı kaybolur.
:::

::: answer chk:riem-paradoxes
1. $a b^{-1} a \, a^{-1} b a = a b^{-1} b a = a a$ olur ve tersi $a^{-1} a^{-1}$'dir.
2. $b W(b^{-1})$, $b$ ile başlamayan kelimelerin kümesidir. Bunlardan uzunluğu en çok $1$ olanlar $e$, $a$, $a^{-1}$, $b^{-1}$'dir. Bu kümedeki hiçbir kelime $b$ ile başlamaz, bu yüzden $W(b)$ ile kesişmez.
3. $\{e\}$ kullanılmaz. Buna izin vardır: @def:riem-paradoxical tanımı bir bölüntü değil, $E$'nin ayrık alt kümelerini ister.
:::

::: answer chk:riem-plan
1. $0 < h \le 1$ için $[1 - h, 1 + h]$ penceresi $[0, 1]$ ile $[1 - h, 1]$ aralığında kesişir, bu yüzden $A_h f(1) = \frac12$ olur.
2. İntegral altında limitler: Bölüm 6. Tamlık: Bölüm 8. Volterra fonksiyonu: Bölüm 10.
3. Evet: $\{D > t\}$ kümesi $t < 0$ için $[0, 1]$, $0 \le t < 1$ için $\mathbb{Q} \cap [0, 1]$ ve $t \ge 1$ için $\emptyset$'dir. Ortadaki küme, kapalı olan noktaların sayılabilir birleşimidir.
:::

::: answer chk:riem-probability
1. Çemberde $V$'nin döndürülmüş kopyaları $[0, 1)$ aralığını tam olarak doldurur, bu yüzden olasılıkları toplamı $1$ eder. Doğruda ise ötelemeler $[0, 1)$ dışına taşar ve yalnızca $1$ ile $3$ sınırları elde edilebilir.
2. $\mathbb{P}(X > x)$, $[0, 1)$ üzerinde $1$, $[1, 2)$ üzerinde $\frac23$, $[2, 3)$ üzerinde $\frac13$ ve sonrasında $0$'dır. Bu yüzden integral $1 + \frac23 + \frac13 = 2 = \mathbb{E}[X]$ olur.
:::

## Alıştırmalar

::: solution exr:riem-step-sums
1. Riemann toplamı $3 + 1 + 4 + 1 + 2 = 11$'dir. $0, \dots, 5$ düzeyleriyle: $E_1 = \emptyset$, $E_2 = [1, 2) \cup [3, 4)$, $E_3 = [4, 5]$, $E_4 = [0, 1)$, $E_5 = [2, 3)$ olur, yani alt Lebesgue toplamı $1 \cdot 2 + 2 \cdot 1 + 3 \cdot 1 + 4 \cdot 1 = 11$'dir.
2. $E_1 = \{\varphi < 2.5\}$ kümesinin uzunluğu $3$, $E_2 = \{2.5 \le \varphi < 5\}$ kümesinin uzunluğu $2$'dir. Toplamlar $0 \cdot 3 + 2.5 \cdot 2 = 5$ ve $2.5 \cdot 3 + 5 \cdot 2 = 17.5$'tir. Bunlar $11$'i aralarına alır ve farkları $12.5 = 2.5 \cdot 5$'tir.
:::

::: solution exr:riem-square-slices
$t = -1$ için: $[-1, 2]$, uzunluk $3$. $t = 0$ için: $[-1, 0) \cup (0, 2]$, uzunluk $3$. $t = \frac14$ için: $[-1, -\frac12) \cup (\frac12, 2]$, uzunluk $2$. $t = 1$ için: $(1, 2]$, uzunluk $1$, çünkü $f(-1) = 1$ değeri $1$'den büyük değildir. $t = 4$ için: $\emptyset$. Bu kümeler $[-1, 2]$'ye göre açıktır.
:::

::: solution exr:riem-dirichlet-double-limit
1. $|\cos(m! \pi x)| \le 1$ olur ve eşitlik ancak ve ancak $m! x$ bir tam sayı ise sağlanır. Bu yüzden $m! x \in \mathbb{Z}$ ise limit $1$, değilse $0$'dır.
2. $x = p/q$ ise her $m \ge q$ için $m! x$ bir tam sayıdır, bu yüzden $m$ üzerinden limit $1$'dir. $x$ irrasyonel ise $m! x$ hiçbir zaman tam sayı olmaz ve limit $0$'dır.
:::

::: solution exr:riem-monotone-limits
$x \mapsto \operatorname{dist}(x, S)$ dönüşümü $1$-Lipschitz'tir, bu yüzden $\psi_k$ süreklidir ve $S$ üzerinde $1$'dir. $x \notin S$ için, $S$ kapalı olduğundan $\operatorname{dist}(x, S) > 0$ olur ve $k \ge 1/\operatorname{dist}(x, S)$ olduğunda $\psi_k(x) = 0$ olur. Ayrıca $\psi_{k+1} \le \psi_k$'dir. Böylece $\psi_k$ azalarak $\mathbf 1_S$'ye yakınsar. $S$ hiçbir aralık içermediğinden $S$'nin her noktası $S$ dışındaki noktaların limitidir, bu yüzden $\mathbf 1_S$ fonksiyonu $S$ üzerinde süreksizdir. $S$ ise sıfır ölçülü değildir (@prop:leb-fat-cantor). @thm:leb-criterion gereğince $\mathbf 1_S$ Riemann integrallenebilir değildir.
:::

::: solution exr:riem-countable-null
$\sum_{n \ge 1} \varepsilon 2^{-n-1} = \frac{\varepsilon}{2}$ olur ve her $x_n$ noktası kendi aralığındadır, bu yüzden sayılabilir bir kümenin toplam uzunluğu en çok $\varepsilon/2 < \varepsilon$ olan örtüleri vardır. $\varepsilon = \frac1{10}$ için aralıklar $(-0.0125, 0.0125)$, $(0.99375, 1.00625)$, $(0.496875, 0.503125)$, $(0.3317708, 0.3348958)$, $(0.6658854, 0.6674479)$'dur. Son ikisi dışarıya doğru yuvarlanmıştır.
:::

::: solution exr:riem-thomae-slices
$T(x) \ge t > 0$ olması $x = p/q$ ve $q \le 1/t$ demektir ve $[0, 1]$ içinde böyle sonlu sayıda $x$ vardır. Bu yüzden $E_1 = \{T < \frac1m\}$ kümesi $[0, 1]$'in sonlu bir küme çıkarılmış hâlidir ve uzunluğu $1$'dir. Diğer her $E_k$ sonludur ve uzunluğu $0$'dır. Alt toplam $0$, üst toplam $\frac1m$'dir ve ikisi de $0$'a yakınsar.
:::

::: solution exr:riem-finite-unions
1. $E$, $I_1, \dots, I_n$ aralıklarının ayrık birleşimi ise $\mathbf 1_E = \sum_j \mathbf 1_{I_j}$ bir basamak fonksiyonudur ve $\int \mathbf 1_E = \sum_j |I_j|$ olur. Böylece $|E| = \int \mathbf 1_E$ yalnızca $E$'ye bağlıdır.
2. Ayrık $E$ ve $F$ için $\mathbf 1_{E \cup F} = \mathbf 1_E + \mathbf 1_F$ olur ve integral doğrusaldır. Her $I_j$ aralığını $x$ kadar ötelemek uzunluğunu değiştirmez.
3. $r_1, r_2, \dots$ noktaları $\mathcal{E}$ içindedir ama birleşimleri olan $\mathbb{Q} \cap [0, 1]$ kümesi $\mathcal{E}$ içinde değildir: aralıkların sonlu bir birleşimi ya sonludur ya da pozitif uzunluklu bir aralık içerir ve bu aralık irrasyonel sayılar içerir.
:::

::: solution exr:riem-compute
Program şu değerleri verir.

| $m$ | alt Lebesgue | üst Lebesgue | sol Riemann | orta nokta Riemann |
| --- | --- | --- | --- | --- |
| $10$ | $0.289491$ | $0.389491$ | $0.285$ | $0.3325$ |
| $100$ | $0.328537$ | $0.338537$ | $0.32835$ | $0.333325$ |
| $1000$ | $0.332840$ | $0.333840$ | $0.332834$ | $0.33333325$ |

$y_j - y_{j-1} = \frac1m$ ve $|\{x^2 \ge j/m\}| = 1 - \sqrt{j/m}$ olduğundan @eq:riem-layer-cake eşitliğinden alt toplam $\frac1m \sum_{j=1}^{m-1} (1 - \sqrt{j/m})$ olur. $j = m$ terimi $0$'dır. Bu toplamın $\frac13 - L_m$ hatası sırasıyla $0.0438$, $0.0048$, $0.00049$ olur ve $\frac{1}{2m}$'ye yakındır. Sol Riemann toplamının $\frac{3m - 1}{6m^2}$ hatası da öyledir. Hatası $\frac{1}{12 m^2}$ olan orta nokta toplamı çok daha iyidir. Pürüzsüz bir fonksiyon için Lebesgue toplamları bir şey kazandırmaz.
:::

::: solution exr:riem-lean
Rasyonel sayıların gösterge fonksiyonu sıfır ölçülü bir küme dışında $0$'dır, bu yüzden integrali $0$'dır. Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.

```lean
import Mathlib

open Set MeasureTheory

theorem countable_null {s : Set ℝ} (hs : s.Countable) : volume s = 0 :=
  hs.measure_zero volume

theorem translate_length (s : Set ℝ) (a : ℝ) :
    volume ((fun x => x + a) ⁻¹' s) = volume s :=
  measure_preimage_add_right volume a s

theorem dirichlet_integral :
    ∫ x in Icc (0 : ℝ) 1, (range ((↑) : ℚ → ℝ)).indicator (fun _ => (1 : ℝ)) x = 0 := by
  have h : volume (range ((↑) : ℚ → ℝ)) = 0 := (countable_range _).measure_zero volume
  apply integral_eq_zero_of_ae
  apply ae_restrict_of_ae
  exact indicator_ae_eq_zero.2 (measure_mono_null inter_subset_left h)
```
:::

::: solution exr:riem-vitali-weaker
$c = m([0, 1))$ olsun. Bütün kümelerin boş olduğu L3 durumu $m(\emptyset) \in \{0, \infty\}$ verir ve $m(\emptyset) = \infty$ olsaydı $m([0, 1)) = \infty$ olurdu. Bu yüzden $m(\emptyset) = 0$'dır ve sonlu toplamsallık ile monotonluk bundan çıkar. $[-1, 2)$, $[0, 1)$ aralığının üç ötelemesinin ayrık birleşimidir, bu yüzden $m([-1, 2)) = 3c$ olur. İspat $c \le \sum_n m(V) \le 3c$ verir ve bu, $0 < c < \infty$ için imkânsızdır. İkinci iddia için: $[0, 1)$, $[0, \frac1n)$ aralığının $n$ ötelemesinin ayrık birleşimidir, bu yüzden $m([0, \frac1n)) = \frac1n$ olur ve $[a, a + \frac pq)$, $[0, \frac1q)$ aralığının $p$ ötelemesinin birleşimidir. Bir noktanın ölçüsü $0$'dır, çünkü onun sonsuz sayıda ötelemesi $[0, 1)$ içinde yer alır. Böylece uçları rasyonel olan her aralık kendi uzunluğunu alır.
:::

::: solution exr:riem-not-complete-direct
1. $l > k$ için $S_l \subseteq S_k$ olur, bu yüzden $d_1(\varphi_k, \varphi_l) = |S_k| - |S_l| < 2^{-k-1}$ bulunur.
2. $j$ adımında çıkarılan bir $J$ aralığında, $k \ge j$ için $\varphi_k = 0$'dır. Bu yüzden $\int_J |g| \le d_1(\varphi_k, g) \to 0$ olur. $g$, $x$ noktasında sürekli olsun ve $(x - \delta, x + \delta)$ üzerinde $|g - g(x)| < \varepsilon$ olsun. $S$ hiçbir aralık içermediğinden çıkarılan bir $J$ aralığı $(x - \delta, x + \delta)$ ile pozitif uzunluklu bir $J'$ aralığında kesişir ve $(|g(x)| - \varepsilon) |J'| \le \int_{J'} |g| = 0$ olur. Demek ki $g(x) = 0$'dır.
3. @thm:leb-criterion gereğince $g$ hemen her yerde süreklidir, bu yüzden hemen her yerde $|g| = 0$ olur ve @prop:leb-ae-zero-integral gereğince $\int |g| = 0$'dır. O zaman $d_1(\varphi_k, g) \ge \int \varphi_k - \int |g| = |S_k| \ge \frac12$ olur ve bu, $d_1(\varphi_k, g) \to 0$ ile çelişir.
:::

::: solution exr:riem-vitali-inner
@thm:riem-vitali içindeki $q_n$ sayılarıyla, $A + q_n$ kümeleri ayrıktır, çünkü ayrık $V + q_n$ kümelerinin içindedirler. Bu kümeler $\mathcal{A}$ içindedir, birleşimleri $U$ da öyledir ve $U$, $[-1, 2)$ içinde yer alır. $[-1, 2) \setminus U \in \mathcal{A}$ olduğundan toplamsallık $\sum_n m(A) = m(U) \le 3$ verir, yani $m(A) = 0$'dır. $V \in \mathcal{A}$ ise bu $m(V) = 0$ verir, dolayısıyla $V + q_n$ kümelerinin birleşiminin ölçüsü $0$'dır. Ama bu birleşim $[0, 1)$ aralığını içerir, $[0, 1)$ ve birleşimin geri kalanı $\mathcal{A}$ içindedir, bu yüzden ölçüsü en az $1$'dir.
:::

::: solution exr:riem-lebesgue-sums-converge
$\mathbf 1_{E_k}$ bir basamak fonksiyonudur, bu yüzden $f \mathbf 1_{E_k}$ Riemann integrallenebilirdir ve $\int_a^b f = \sum_k \int_a^b f \mathbf 1_{E_k}$ olur. $E_k$ üzerinde $y_{k-1} \le f < y_k$ olduğundan $y_{k-1} |E_k| \le \int_a^b f \mathbf 1_{E_k} \le y_k |E_k|$ elde edilir. Toplamak iki sınırı verir ve fark $\sum_k (y_k - y_{k-1}) |E_k| \le \max_k (y_k - y_{k-1}) (b - a)$ olur. $0$ noktasındaki değeri $0$ olan $x \sin(1/x)$ fonksiyonunun sıfır kümesi $\{0\} \cup \{1/(k\pi) : k \ge 1\}$'dir. Bu küme sonsuzdur ve hiçbir aralık içermez.
:::

::: solution exr:riem-vitali-note
Vitali, uzunluğu $1$ olan bir doğru parçasını bir çember gibi döndürür, @fig:riem-vitali-circle içindeki resimde olduğu gibi. Kümesinin rasyonel dönmeleri ayrıktır ve doğru parçasını doldurur, bu yüzden sayılabilir çoklukta eşit ölçünün toplamı doğru parçasının ölçüsüne eşit olurdu. Ona yalnızca bu ölçünün pozitif ve sonlu olması gerekir ve L2, dönmeler altında değişmezliğe dönüşür.
:::

::: solution exr:riem-lebesgue-problem
$m([0, 1)) = 1$ iken @exr:riem-vitali-weaker alıştırmasından, uçları rasyonel olan bir aralık kendi uzunluğunu alır. Uçları $a < b$ olan bir aralık, uzunluğu $b - a$'ya yakın böyle aralıkları içerir ve böyle başka aralıkların içinde yer alır, bu yüzden monotonluk ona uzunluğunu verir. Lebesgue problemi yalnızca dış ve iç ölçüleri eşit olan kümeler için çözer ve her kümenin böyle olup olmadığını açık bırakır. @thm:riem-vitali, böyle olmayan kümelerin de bulunduğunu gösterir.
:::
