---
title: Alıştırmalar
source: content/P8-high-dimensional-probability/09-vc-dimension/exercises.md
source_hash: "61037fd0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:vcu-unit-intervals {level=1}
$a \in \mathbb{R}$ olmak üzere $[a, a + 1]$ aralıklarının sınıfının VC boyutunu bulun.
:::

::: exercise exr:vcu-seven {level=1}
$7$ kümeli bir sınıfın VC boyutunun en çok $2$ olduğunu gösterin. $7$ kümeli ve boyutu $1$ olan bir sınıf bulun.
:::

::: exercise exr:vcu-three-points {level=1}
$\{1, 2, 3\}$ kümesinin hangi alt kümelerini $\mathbb{R}$'nin, boş olan da dahil, sınırlı aralıkları kesip çıkarır? Bu alt kümelerin sınıfı $\{1, 2, 3\}$ kümesinin kaç alt kümesini parçalar? @lem:vcu-pajor ile karşılaştırın.
:::

::: exercise exr:vcu-one-function {level=1}
1. $f$ integrallenebilir olsun. $R_N(\{f\})$ değerini hesaplayın.
2. $R_2(\{0, f\})$ değerini $f = 1$ sabit fonksiyonu için hesaplayın.
:::

::: exercise exr:vcu-pajor {level=2}
@lem:vcu-pajor ifadesini $F$'nin büyüklüğü üzerinden tümevarımla ispatlayın.
:::

::: exercise exr:vcu-powers {level=2}
1. $1 \le d \le N$ olsun. $\binom Nd \ge (N/d)^d$ olduğunu gösterin. Demek ki @eq:vcu-sauer içindeki toplam $(N/d)^d$ ile $(eN/d)^d$ arasındadır.
2. $N \ge 1$ ve $d \ge 0$ olsun. $\sum_{k \le d} \binom Nk \le (N + 1)^d$ olduğunu gösterin. İpucu: en çok $d$ noktalı bir alt kümeyi $d$ elemanlı bir liste olarak yazın.
:::

::: exercise exr:vcu-discs {level=2}
Düzlemin açık disklerinin sınıfının VC boyutunun $3$ olduğunu gösterin. Üst sınır için ipucu: dört noktada $\sum_i v_i = 0$ ve $\sum_i v_i x_i = 0$ olacak şekilde $v_i$ ağırlıkları bulun.
:::

::: exercise exr:vcu-complement {level=2}
$\mathcal{A}^c$, $\mathcal{A}$ içindeki kümelerin tümleyenlerinin sınıfı olsun.

1. $\mathcal{A}$ ile $\mathcal{A}^c$ sınıflarının aynı kümeleri parçaladığını ve aynı büyüme fonksiyonuna sahip olduğunu gösterin.
2. $\mathcal{A} \cup \mathcal{A}^c$ sınıfının VC boyutunu $(-\infty, t]$ yarı doğruları için bulun.
:::

::: exercise exr:vcu-tail {level=2}
@prop:vcu-tail ifadesini ispatlayın.
:::

::: exercise exr:vcu-k-intervals {level=2}
$k \ge 1$ olsun. En çok $k$ tane sınırlı $\mathbb{R}$ aralığının bütün birleşimlerinin sınıfının VC boyutunu bulun.
:::

::: exercise exr:vcu-linear {level=3}
@prop:vcu-linear ifadesini ispatlayın. Alt sınır için, $f \in L$ fonksiyonlarının değerlerinin serbestçe seçilebildiği $k$ nokta bulun.
:::

::: exercise exr:vcu-radon {level=3}
1. Radon lemmasını ispatlayın: $\mathbb{R}^n$ uzayının herhangi $n + 2$ farklı noktası, dışbükey örtülerinin ortak bir noktası olan iki parçaya ayrılabilir.
2. Bunu kullanarak, @prop:vcu-linear olmadan, $\{x : \langle a, x \rangle \le b\}$ yarı uzaylarının $n + 2$ noktalı hiçbir kümeyi parçalamadığını gösterin.
3. Bu yarı uzayların $0$ ile $n$ tane $e_1, \ldots, e_n$ birim vektöründen oluşan kümeyi parçaladığını gösterin.
:::

::: exercise exr:vcu-sine {level=3}
1. @ex:vcu-sine içindeki iddiayı ispatlayın.
2. Formül $N = 3$ ve $B = \emptyset$ için hangi $m$ değerini verir? Üç işareti kontrol edin.
:::

::: exercise exr:vcu-lower {level=3}
$\mathcal{A}$ sınıfının VC boyutu sonlu ve $d \ge 2$ olsun, ayrıca $N \ge d$ olsun. $P$, parçalanan ve $d$ noktalı bir $F$ kümesi üzerindeki düzgün dağılım olsun. $N_j$ de $F$'nin $j$ noktasında bulunan örneklem noktalarının sayısı olsun.

1. $\sup_{A \in \mathcal{A}} \lvert P_N(A) - P(A) \rvert \ge \frac12 \sum_{j=1}^d \lvert \frac{N_j}{N} - \frac1d \rvert$ olduğunu gösterin.
2. $Y = N_1 - \frac Nd$ olsun. $\mathbb{E} \lvert Y \rvert \ge (\mathbb{E} Y^2)^{3/2} / (\mathbb{E} Y^4)^{1/2}$ ve $\mathbb{E} Y^4 \le 5 (\mathbb{E} Y^2)^2$ olduğunu gösterin.
3. En büyük hatanın ortalamasının en az $\frac{1}{2\sqrt{10}} \sqrt{d/N}$ olduğu sonucuna varın.
4. Boyutu $1$ olan ve en büyük hatası her dağılım ve her örneklem için $0$ olan bir sınıf bulun.
:::

::: exercise exr:vcu-net {level=3}
@prop:vcu-net ifadesini ispatlayın. $X$ örneklem, $X'$ de $N$ noktalı ikinci bir örneklem olsun. $\mathcal{C}$, supremumlar için kuraldaki sayılabilir alt sınıf olsun.

1. $E_1$, $X$'in $P(C) > \frac\varepsilon2$ olan bir $C \in \mathcal{C}$ kümesini ıskalaması olayı olsun. $\mathbb{P}(E_1) \le \frac12$ olduğunu ispatlamanın yeterli olduğunu gösterin.
2. $E_2$, $X$'in öyle bir $C \in \mathcal{C}$ kümesini ıskalaması olayı olsun ki $X'$ örnekleminin en az $\varepsilon N/4$ noktası bu kümede bulunsun. $\mathbb{P}(E_2) \ge \frac12 \mathbb{P}(E_1)$ olduğunu gösterin.
3. $X_i$ ile $X_i'$ noktalarını $\frac12$ olasılıkla, her $i$ için bağımsız olarak, birbiriyle değiştirin ve $\mathbb{P}(E_2) \le \Pi(2N) \, 2^{-\varepsilon N/4}$ olduğunu gösterin.
4. $N$'nin büyüklüğünü yerine koyun.
:::

::: exercise exr:vcu-haussler {level=4 source=haussler1995}
$\mathcal{A}$ sınıfının VC boyutu sonlu ve $d \ge 1$ olsun, $P$ bir dağılım ve $0 < \varepsilon \le 1$ olsun. $P(\mathcal{A}, d_P, \varepsilon) \le 2 (4e/\varepsilon^2)^d$ olduğunu ispatlayın.

1. $V \subset \{0, 1\}^m$ boş olmayan bir küme olsun. $\{1, \ldots, m\}$ kümesinin alt kümelerinin bir sınıfı olarak VC boyutu en çok $d$ olsun. $V$'nin iki vektörünü, yalnız bir yerde farklılarsa bir ayrıtla birleştirin. En çok $d \lvert V \rvert$ ayrıt olduğunu gösterin.
2. Her $v \in V$ vektörünün bir $w(v) \ge 0$ ağırlığı olsun ve bir ayrıtın ağırlığı, iki ucunun ağırlıklarından küçük olanı olsun. Bütün ayrıtların ağırlıkları toplamının en çok $d \sum_v w(v)$ olduğunu gösterin.
3. $A_1, \ldots, A_k \in \mathcal{A}$ kümelerinin aralarındaki uzaklıklar en az $\varepsilon$ olsun. Dağılımı $P$ olan $s = \lceil 4d/\varepsilon^2 \rceil$ tane bağımsız $Y_1, \ldots, Y_s$ noktası alın. $V$, $(\mathbf{1}_{A_i}(Y_1), \ldots, \mathbf{1}_{A_i}(Y_s))$ vektörlerinin kümesi olsun ve $w(v)$, vektörü $v$ olan $i$ indislerinin sayısı olsun. Son yerdeki ayrıtların ortalama ağırlığı için, $Y_1, \ldots, Y_{s-1}$ sabit tutulduğunda, bir alt sınır bulun.
4. Sonuca varın. Bu ispatta neden $\log k$ yoktur?
:::

::: exercise exr:vcu-table {level=2 compute=true}
$P$, $\mathbb{R}^2$ üzerindeki standart Gauss dağılımı olsun. `examples/P8/vc/` içindeki `HalfPlaneError` fonksiyonu, bir örneklem için bütün yarı düzlemler üzerinden en büyük hatayı verir.

1. En büyük hatanın ortalamasını $N = 10, 30, 100, 300$ ve $1000$ için kestirin ve bunu @thm:vcu-uniform ile verilen sınırla, $c(N)$ sayısını $\Pi(N)$ yerine koyarak karşılaştırın.
2. Ortalamaları $\sqrt N$ ile çarpın. Bir $\sqrt{\log N}$ çarpanı görüyor musunuz?
:::

::: exercise exr:vcu-lean-line {level=2 lean=true}
@prop:vcu-half-spaces ifadesini $n = 1$ için Lean'de ispatlayın: $\{x : ax \le b\}$ kümeleri $\{0, 1\}$ kümesini parçalar ve üç noktalı hiçbir kümeyi parçalamaz.

```lean
example :
    (∀ B ⊆ ({0, 1} : Finset ℝ), ∃ a b : ℝ, ∀ x ∈ ({0, 1} : Finset ℝ), x ∈ B ↔ a * x ≤ b) ∧
    ∀ F : Finset ℝ, F.card = 3 → ∃ B ⊆ F, ¬ ∃ a b : ℝ, ∀ x ∈ F, x ∈ B ↔ a * x ≤ b := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Örneklem üzerinde hiç hatası olmayan bir kuralın yeni noktalar için neden işe yaramaz olabileceğini, bütün sonlu kümelerin sınıfıyla açıklayın. VC boyutunun bununla ne ilgisi var?
- **Tartışın.** Bir şirket aynı test verileri üzerinde $1000$ kural deniyor ve en iyisinin hatasını bildiriyor. Bu sayı gerçek değerden ne kadar uzak olabilir?
- **Proje.** Üçgenlerin ya da kenarları eksenlere paralel olan karelerin VC boyutunu, rastgele noktalar üzerinde arama yaparak bulan bir program yazın. Bir arama, cevabın hangi kısmını hiçbir zaman ispatlayamaz?
