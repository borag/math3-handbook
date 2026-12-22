---
title: Çözümler
source: content/N6-measure/02-sigma-algebras/solutions.md
source_hash: "f6eae4d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:salg-algebras
1. İlk aile bir cebirdir: $\{1\}$ ve $\{2, 3, 4\}$ hücrelerinin birleşimlerinden oluşan ailedir. İkincisi cebir değildir, çünkü $\{1\}$ kümesinin tümleyeni olan $\{2, 3, 4\}$ eksiktir.
2. $E_1, E_2, \dots \in \mathcal{A}$ için $A_n = E_1 \cup \dots \cup E_n$ kümeleri $\mathcal{A}$ içindedir, artar ve birleşimleri $E_n$ kümelerinin birleşimiyle aynıdır.
3. Bu bir cebirdir: tümleyen almak sonlu kümeleri ve tümleyeni sonlu kümeleri birbirine çevirir, iki sonlu kümenin birleşimi sonludur ve tümleyeni sonlu bir kümeyle birleşimin tümleyeni de sonludur. Bir σ-cebir değildir: çift sayılar $\{2n\}$ kümelerinin birleşimidir, ama ne sonludur ne de tümleyeni sonludur.
:::

::: answer chk:salg-generated
1. Atomlar $\{1\}$, $\{2\}$, $\{3\}$ ve $\{4, 5\}$ kümeleridir, bu yüzden $\sigma(\{A, B\})$ ailesinin $2^4 = 16$ üyesi vardır.
2. Tek noktalı kümeler, sayılabilir ve tümleyeni sayılabilir kümelerin $\mathcal{C}$ σ-cebiri içindedir, bu yüzden $\sigma(\text{noktalar}) \subseteq \mathcal{C}$. Her sayılabilir küme sayılabilir çoklukta noktanın birleşimidir ve tümleyeni sayılabilir her küme böyle bir kümenin tümleyenidir, bu yüzden $\mathcal{C} \subseteq \sigma(\text{noktalar})$. $[0, 1]$ aralığı, $\mathcal{C}$ içinde olmayan bir Borel kümesidir.
3. $(x, \infty)$ yarı doğruları açıktır, bu yüzden Borel kümeleridir. Tümleyenleri, rasyonel $x$ için $(-\infty, x]$ yarı doğrularıdır ve @prop:salg-borel-generators gereğince bunlar $\mathcal{B}(\mathbb{R})$ σ-cebirini üretir.
:::

::: answer chk:salg-measures
1. $\mu(\{a, b, c\}) = 0.55$, $\mu(\{c, d, e\}) = 0.60$ ve birleşim $X$'tir, ölçüsü $1$'dir. Kesişim $\{c\}$'dir, ölçüsü $0.15$'tir ve $1 + 0.15 = 0.55 + 0.60$.
2. $\mu([0, 1]) = 5$, $\mu((0, 1)) = 0$ ve $\mu(\{1, 2, 3\}) = 3$.
3. $\mu(A_n) = n$ artarak $\infty = \mu(\mathbb{N})$ değerine yakınsar.
:::

::: answer chk:salg-complete
1. Sıfır kümeleri, $0$ noktasını içermeyen Borel kümeleridir. $x^2 > 0$ önermesi yalnızca $0$ noktasında geçersizdir ve $\{0\}$ sıfır kümesi değildir, bu yüzden $\mu$-hemen her yerde geçerli değildir. $x^2 \ge 0$ önermesi her yerde geçerlidir, bu yüzden $\mu$-hemen her yerde geçerlidir.
2. Sıfır kümesi $\{1, 2\}$'dir, bu yüzden $\overline{\mathcal{A}}$ ailesinin $8$ üyesi vardır: $\emptyset$, $\{1\}$, $\{2\}$, $\{1, 2\}$, $\{3, 4\}$, $\{1, 3, 4\}$, $\{2, 3, 4\}$ ve $X$.
3. Uzay tam ise, bir sıfır kümesindeki her $N$ kümesi $\mathcal{A}$ içindedir, bu yüzden $A \cup N \in \mathcal{A}$. Tersine, $\overline{\mathcal{A}} = \mathcal{A}$ ise, bir sıfır kümesinin alt kümesi olan $N$ için $\emptyset \cup N \in \mathcal{A}$ olur.
:::

::: answer chk:salg-pi-lambda
1. Hayır: iki ayrık aralığın kesişimi $\emptyset$'dir ve bu, $a \le b$ olan bir $[a, b]$ aralığı değildir. $\emptyset$ eklenince aile bir π-sistemi olur.
2. $\{\emptyset, X, \{1, 2\}, \{3, 4\}, \{1, 3\}, \{2, 4\}\}$. Bu bir σ-cebir değildir, çünkü $\{1, 2\} \cap \{1, 3\} = \{1\}$ eksiktir.
3. De Morgan yasalarına göre $E \cap F = (E^c \cup F^c)^c$, bu yüzden sistem bir π-sistemidir ve @lem:salg-pi-dynkin uygulanır.
:::

::: answer chk:salg-uniqueness
1. $[x, \infty)$ yarı doğruları bir π-sistemi oluşturur, çünkü $[x, \infty) \cap [y, \infty) = [\max(x, y), \infty)$. Tümleyenleri $(-\infty, x)$ aralıklarıdır ve $(-\infty, x] = \bigcap_n (-\infty, x + \frac1n)$ olur, bu yüzden @prop:salg-borel-generators gereğince $\mathcal{B}(\mathbb{R})$ σ-cebirini üretirler. $\mu(\mathbb{R}) = \nu(\mathbb{R}) = 1$ olduğundan @thm:salg-uniqueness, $\mu = \nu$ sonucunu verir.
2. Sayma ölçüsü ve sayma ölçüsünün iki katı: ikisi de $a < b$ olan her açık $(a, b)$ aralığına $\infty$, $\emptyset$ kümesine $0$ verir.
3. $(a - \frac1n, a]$ kümeleri $\{a\}$ kümesine doğru azalır ve ölçüleri sonludur, bu yüzden $\mu(\{a\}) = \lim_n \left(F(a) - F(a - \frac1n)\right) = F(a) - F(a^-)$ olur; bu, $F$'nin $a$ noktasındaki sıçramasıdır.
:::

## Alıştırmalar

::: solution exr:salg-two-sets
Atomlar $\{1, 2\} = A \setminus B$, $\{3\} = A \cap B$, $\{4\} = B \setminus A$ ve $\{5\}$ kümeleridir. $16$ birleşim şunlardır: $\emptyset$, $\{1, 2\}$, $\{3\}$, $\{4\}$, $\{5\}$, $\{1, 2, 3\}$, $\{1, 2, 4\}$, $\{1, 2, 5\}$, $\{3, 4\}$, $\{3, 5\}$, $\{4, 5\}$, $\{1, 2, 3, 4\}$, $\{1, 2, 3, 5\}$, $\{1, 2, 4, 5\}$, $\{3, 4, 5\}$ ve $X$. $\{1\}$ kümesi üye değildir, $\{1, 2, 5\}$ ise üyedir.
:::

::: solution exr:salg-which-families
1. Bir π-sistemidir, çünkü $\{1\} \cap \{2\} = \emptyset$. $X$ eksik olduğu için Dynkin sistemi ya da cebir değildir.
2. π-sistemi değildir: $\{2, 3, 4\} \cap \{1, 2\} = \{2\}$ eksiktir. Dynkin sistemi değildir: $\{1\}$ ve $\{3, 4\}$ ayrıktır ve birleşimleri $\{1, 3, 4\}$ eksiktir. Dolayısıyla cebir de değildir.
3. Bir Dynkin sistemidir: $X$ ve tümleyenleri içerir ve tek ayrık çiftler bir küme ile tümleyeni ya da $\emptyset$ ile oluşan çiftlerdir. π-sistemi değildir, çünkü $\{1, 2\} \cap \{1, 3\} = \{1\}$ eksiktir, dolayısıyla cebir de değildir.
4. Bunlar $\{1\}$, $\{2\}$ ve $\{3, 4\}$ hücrelerinin $8$ birleşimidir, bu yüzden aile bir σ-cebirdir ve üçü birden olur.
:::

::: solution exr:salg-three-sets
1. $\mu(C) = 0.9 - 0.2 - 0.3 = 0.4$ ve $\mu(A \cup C) = 0.6$.
2. @prop:salg-subadditive önermesinin 2. maddesine göre $\mu(A \cup B \cup C) = \mu(A \cup B) + \mu(C) - \mu((A \cap C) \cup (B \cap C))$. Aynı kuralı $\mu(A \cup B)$ ve $\mu((A \cap C) \cup (B \cap C))$ için uygulayın; ikincisinin kesişim terimi $\mu(A \cap B \cap C)$'dir. Sonra terimleri toplayın.
:::

::: solution exr:salg-generators
1. Kompakt kümeler kapalıdır, bu yüzden Borel kümeleridir. Her $[a, b]$ kompakttır ve $(a, b) = \bigcup_n [a + \frac1n, b - \frac1n]$, bu yüzden açık aralıklar kompakt kümelerin ürettiği σ-cebir içindedir. @prop:salg-borel-generators önermesinin 1. maddesini uygulayın.
2. Her $[a, b) = \bigcap_n (a - \frac1n, b)$ bir Borel kümesidir. Rasyonel $a < b$ için, $n$ büyükken $(a, b) = \bigcup_n [a + \frac1n, b)$, uçları rasyonel bu tür aralıkların sayılabilir birleşimidir. @prop:salg-borel-generators önermesini rasyonel uçlarla uygulayın.

Açık diskler açıktır. $U \subseteq \mathbb{R}^2$ açık, $x \in U$ ve $B(x, r) \subseteq U$ olsun. Koordinatları rasyonel olan ve $|x - q| < \frac r3$ sağlayan bir $q$ noktası ile $\frac r3 < s < \frac{2r}3$ sağlayan rasyonel bir $s$ alın. O zaman $x \in B(q, s)$ olur ve $y \in B(q, s)$ için $|y - x| < s + \frac r3 < r$, bu yüzden $B(q, s) \subseteq U$. Demek ki $U$, $U$ içinde kalan, merkezi ve yarıçapı rasyonel olan sayılabilir çoklukta diskin birleşimidir.
:::

::: solution exr:salg-finite-or-uncountable
1. $E \in \mathcal{A}$ kümesine, $E$ içinde $\mathcal{A}$'nın sonsuz sayıda üyesi varsa büyük deyin. $X$ büyüktür. $E$ büyük olsun ve $G \subseteq E$, $G \ne \emptyset$, $G \ne E$ olan bir $G \in \mathcal{A}$ alın. Bir $F \subseteq E$ üyesi $(F \cap G) \cup (F \cap (E \setminus G))$ kümesidir, bu yüzden $G$ ve $E \setminus G$ kümelerinin her birinin altında sonlu sayıda üye olsaydı $E$'nin altında da olurdu. Demek ki ikisinden biri büyüktür. Ona $E_1$ deyin, öbürüne de $A_1$ deyin; $A_1$ boş değildir. $X$ yerine $E_1$ ile tekrarlayarak $A_2 \subseteq E_1$ ve büyük bir $E_2 \subseteq E_1$ elde edin, böyle sürdürün. Her $A_{n+1}$ kümesi $E_n$ içindedir ve $E_n$, $A_1, \dots, A_n$ kümelerinden ayrıktır.
2. Her $S \subseteq \mathbb{N}$ kümesi için $\bigcup_{n \in S} A_n$ birleşimi $\mathcal{A}$ içindedir ve $A_n$ kümeleri ayrık olduğundan ve hiçbiri boş olmadığından farklı $S$ kümeleri farklı birleşimler verir. Demek ki $\mathcal{A}$'nın üye sayısı en az $\mathcal{P}(\mathbb{N})$ kadardır ve bu küme sayılamazdır (@cor:card-power-nat-uncountable).
:::

::: solution exr:salg-finitely-additive
1. $E$ ve $F$ ayrık ve ikisi de sonluysa birleşim sonludur ve $0 = 0 + 0$. Biri sonsuzsa birleşim sonsuzdur ve $\infty = \infty$. Ama $\mathbb{N}$, $\{n\}$ kümelerinin ayrık birleşimidir ve $\mu(\mathbb{N}) = \infty \ne 0 = \sum_n \mu(\{n\})$.
2. Tümleyeni sonlu iki küme kesişir, çünkü kesişimlerinin de tümleyeni sonludur. Bu yüzden iki ayrık üyeden en çok birinin tümleyeni sonludur ve her durumda $\nu(E \cup F) = \nu(E) + \nu(F)$ olur. Ama $\nu(\mathbb{N}) = 1$ ve $\sum_n \nu(\{n\}) = 0$, oysa $\mathbb{N}$ ve bütün $\{n\}$ kümeleri cebirin üyesidir.
:::

::: solution exr:salg-countable-measure
Boş küme sayılabilirdir, bu yüzden $\mu(\emptyset) = 0$. $E_n$ ayrık üyeler olsun. $\mathbb{R}$ sayılamaz olduğundan tümleyeni sayılabilir iki küme kesişir, bu yüzden en çok bir $E_n$ kümesinin tümleyeni sayılabilirdir. Hiçbirinin tümleyeni sayılabilir değilse birleşim sayılabilirdir ve iki taraf da $0$'dır. $E_m$ kümesinin tümleyeni sayılabilirse birleşimin tümleyeni de sayılabilirdir ve iki taraf da $1$'dir. Ölçü tamdır: sıfır kümeleri sayılabilir kümelerdir ve onların alt kümeleri de sayılabilir olduğundan üyedirler.
:::

::: solution exr:salg-dirac-completion
Sıfır kümeleri, $0$ noktasını içermeyen Borel kümeleridir. $S$ Borel kümesi olmayan bir küme olsun. O zaman $S \setminus \{0\}$ de Borel kümesi değildir, çünkü aksi hâlde $S$ iki Borel kümesinin birleşimi olurdu. Bu küme $\mathbb{R} \setminus \{0\}$ sıfır kümesinin içindedir, bu yüzden $\mu$ tam değildir. Tamlamada, $0 \notin E$ olan her $E$ kümesi, $E \subseteq \mathbb{R} \setminus \{0\}$ olmak üzere $\emptyset \cup E$ biçimindedir ve ölçüsü $0$'dır; $0 \in E$ olan her $E$ kümesi $\{0\} \cup (E \setminus \{0\})$ biçimindedir ve ölçüsü $\delta_0(\{0\}) = 1$'dir. Demek ki $\overline{\mathcal{A}} = \mathcal{P}(\mathbb{R})$ ve $\bar\mu = \delta_0$.
:::

::: solution exr:salg-restriction
1. $\mu_E(\emptyset) = 0$ ve $A_n$ ayrıksa $A_n \cap E$ kümeleri de ayrıktır ve birleşimleri $\left(\bigcup_n A_n\right) \cap E$ olur.
2. $E = X \cap E$; $A \cap E$ kümesinin $E$ içindeki tümleyeni $A^c \cap E$'dir; ve $\bigcup_n (A_n \cap E) = \left(\bigcup_n A_n\right) \cap E$. Her $A \cap E$ kümesi $\mathcal{A}$ içindedir ve $B \subseteq E$ olan bir üye $B \cap E$ kümesidir.
3. $X = \bigcup_n X_n$ ve $\mu(X_n) < \infty$ ise $Y_n = X_1 \cup \dots \cup X_n$ kümeleri $X$'e doğru artar ve $\mu(Y_n) \le \sum_{k \le n} \mu(X_k) < \infty$. Karşıt yön, artan kümeler özel bir durum olduğundan @def:salg-measure tanımından gelir.
:::

::: solution exr:salg-compute
$10\,000$ denemelik bir çalıştırma şu ortalamaları verdi:

| $m$ | ortalama atom sayısı | $2^m (1 - (1 - 2^{-m})^{10})$ | $10$ atomlu olanların payı |
| --- | --- | --- | --- |
| $1$ | $1.998$ | $1.998$ | $0$ |
| $2$ | $3.766$ | $3.775$ | $0$ |
| $3$ | $5.897$ | $5.895$ | $0$ |
| $4$ | $7.590$ | $7.609$ | $0.026$ |
| $5$ | $8.701$ | $8.705$ | $0.203$ |
| $6$ | $9.328$ | $9.325$ | $0.481$ |

Her noktaya $m$ cevaptan oluşan rastgele bir kelime düşer; $2^m$ kelimenin hepsi eşit olasılıklıdır. Atomlar, bir noktaya düşen kelimelerdir. Belirli bir kelimenin $10$ noktanın hiçbirine düşmeme olasılığı $(1 - 2^{-m})^{10}$'dur ve $2^m$ kelime üzerinden toplamak beklenen değeri verir. $10$ nokta $10$ farklı kelime alıyorsa σ-cebir bütün kuvvet kümesidir; $m = 6$ için bunun olasılığı $\frac{64 \cdot 63 \cdots 55}{64^{10}} \approx 0.477$'dir. $m \le 3$ için en çok $8$ kelime vardır, bu yüzden $10$ atom hiçbir zaman olmaz.
:::

::: solution exr:salg-lean
İlk madde `Measure.dirac_apply_of_mem` teoremidir ve ölçülebilirlik gerektirmez. İkincisi için `Measure.dirac_apply'`, $s$ ölçülebilirken $\delta_a(s)$ değerini $s$ kümesinin $a$ noktasındaki gösterge fonksiyonu olarak yazar. Üçüncüsü `tendsto_measure_iUnion_atTop` teoremidir; Mathlib bunu yalnızca ölçülebilir kümeler için değil, bütün kümeler için ispatlar, çünkü dış ölçüyle çalışır. Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.

```lean
import Mathlib

open MeasureTheory Set Filter Topology

theorem dirac_of_mem {α : Type*} [MeasurableSpace α] {a : α} {s : Set α} (h : a ∈ s) :
    Measure.dirac a s = 1 :=
  Measure.dirac_apply_of_mem h

theorem dirac_of_not_mem {α : Type*} [MeasurableSpace α] {a : α} {s : Set α}
    (hs : MeasurableSet s) (h : a ∉ s) : Measure.dirac a s = 0 := by
  rw [Measure.dirac_apply' a hs, Set.indicator_of_notMem h]

theorem from_below {α : Type*} [MeasurableSpace α] (μ : Measure α) (A : ℕ → Set α)
    (hA : Monotone A) : Tendsto (fun n => μ (A n)) atTop (𝓝 (μ (⋃ n, A n))) :=
  tendsto_measure_iUnion_atTop hA
```
:::

::: solution exr:salg-limits-of-sets
1. $B_n = \bigcap_{k \ge n} E_k$ kümeleri $\liminf E_n$ kümesine doğru artar ve $\mu(B_n) \le \inf_{k \ge n} \mu(E_k)$. @thm:salg-continuity gereğince $\mu(\liminf E_n) = \lim_n \mu(B_n) \le \lim_n \inf_{k \ge n} \mu(E_k) = \liminf \mu(E_n)$.
2. $C_n = \bigcup_{k \ge n} E_k$ kümeleri $\limsup E_n$ kümesine doğru azalır, ölçüleri sonludur ve $\mu(C_n) \ge \sup_{k \ge n} \mu(E_k)$. @thm:salg-continuity teoreminin 2. maddesi iddiayı verir. $\mathbb{N}$ üzerindeki sayma ölçüsü ve $E_n = \{n\}$ için her nokta yalnızca bir $E_n$ içindedir, bu yüzden $\limsup E_n = \emptyset$, oysa $\mu(E_n) = 1$.
3. Her $n$ için @prop:salg-subadditive gereğince $\mu(\limsup E_n) \le \mu(C_n) \le \sum_{k \ge n} \mu(E_k)$ ve yakınsak bir serinin kuyruğu $0$'a yakınsar.
:::

::: solution exr:salg-completion-sandwich
$E = A \cup N$, $N \subseteq Z$ ve $\mu(Z) = 0$ ise $B = A \cup Z$ alın; o zaman $A \subseteq E \subseteq B$ ve $B \setminus A \subseteq Z$. Tersine, $A \subseteq E \subseteq B$ ve $\mu(B \setminus A) = 0$ ise $E = A \cup (E \setminus A)$ ve $E \setminus A \subseteq B \setminus A$. Her iki durumda da $\bar\mu(E) = \mu(A)$ ve $\mu(B) = \mu(A) + \mu(B \setminus A) = \mu(A)$.
:::

::: solution exr:salg-monotone-class
1. Cebir olan bir $\mathcal{M}$ monoton sınıfının $E_1, E_2, \dots$ üyeleri için $E_1 \cup \dots \cup E_n$ kümeleri üyedir ve artar, bu yüzden birleşimleri $\bigcup_n E_n$ de üyedir.
2. $A^c \in \mathcal{M}$ olan $A$ kümelerinin ailesi bir monoton sınıftır, çünkü tümleyen almak artan dizileri azalan dizilere çevirir, ve $\mathcal{A}_0$ ailesini içerir. Bu yüzden $\mathcal{M}$ ailesini de içerir ve $\mathcal{M}$ tümleyen almaya göre kapalıdır. 1. adım: $B \in \mathcal{A}_0$ için $A \cap B \in \mathcal{M}$ olan $A$ kümeleri bir monoton sınıf oluşturur, çünkü $\left(\bigcup_n A_n\right) \cap B = \bigcup_n (A_n \cap B)$ ve kesişimler için de aynısı geçerlidir. Bu sınıf $\mathcal{A}_0$ ailesini içerir, dolayısıyla $\mathcal{M}$ ailesini de içerir. 2. adım: $A \in \mathcal{M}$ için $C \cap A \in \mathcal{M}$ olan $C$ kümeleri, 1. adımdan dolayı $\mathcal{A}_0$ ailesini içeren bir monoton sınıf oluşturur, dolayısıyla $\mathcal{M}$ ailesini de içerir. Demek ki $\mathcal{M}$ kesişim ve tümleyen almaya göre kapalıdır ve $X \in \mathcal{A}_0 \subseteq \mathcal{M}$, bu yüzden bir cebirdir.
3. Madde 1 ve 2'ye göre $\mathcal{M}$, $\mathcal{A}_0$ ailesini içeren bir σ-cebirdir, bu yüzden $\sigma(\mathcal{A}_0) \subseteq \mathcal{M}$. Bir σ-cebir bir monoton sınıftır, bu yüzden $\mathcal{M} \subseteq \sigma(\mathcal{A}_0)$.
:::

::: solution exr:salg-four-points
1. $\mu$ her noktaya $\frac14$ versin ve $\nu = \frac12 \delta_1 + \frac12 \delta_4$ olsun. İkisi de $\{1, 2\}$ ve $\{1, 3\}$ kümelerine $\frac12$ verir ve $\mu(\{1\}) = \frac14 \ne \frac12 = \nu(\{1\})$. İki kümenin atomları dört noktadır, bu yüzden $\mathcal{P}(X)$'i üretirler.
2. $\{\{1, 2\}, \{1, 3\}, \{1\}\}$ ailesi bir π-sistemidir ve toplam kütlelerin ikisi de $1$'dir. @thm:salg-uniqueness teoremini uygulayın.
3. $a < b$ için her $(a, b] \cap \mathbb{Q}$ kümesi sonsuzdur, bu yüzden iki ölçü de ona $\infty$ verir. Bu tür iki küme, aynı biçimde bir kümede ya da $\emptyset$ içinde kesişir. Her $\{q\} = \bigcap_n (q - \frac1n, q] \cap \mathbb{Q}$ noktası üretilen σ-cebir içindedir ve $\mathbb{Q}$'nun her alt kümesi de, noktaların sayılabilir birleşimi olarak içindedir. Ama $\mu(\{0\}) = 1 \ne 2 = \nu(\{0\})$. Sağlanmayan varsayım $X_n$ kümeleriyle ilgili olandır: π-sisteminin hiçbir üyesinin ölçüsü sonlu değildir.
:::

::: solution exr:salg-translation
1. $(0, 1]$ aralığı, $(0, \frac1q] + \frac jq$, $j = 0, \dots, q - 1$ olmak üzere $q$ ötelemenin ayrık birleşimidir, bu yüzden $1 = q \, \mu((0, \frac1q])$. Rasyonel $a < b$ için $b - a = \frac pq$ yazın; o zaman $(a, b]$, $(0, \frac1q] + a + \frac jq$, $j = 0, \dots, p - 1$ olmak üzere $p$ ötelemenin ayrık birleşimidir.
2. $a < b$ gerçek olsun ve $a_m \downarrow a$, $b_n \downarrow b$ olan rasyonel sayılar alın. Sabit bir $n$ için $(a_m, b_n]$ aralıkları $(a, b_n]$ aralığına doğru artar, bu yüzden $\mu((a, b_n]) = \lim_m (b_n - a_m) = b_n - a$. $(a, b_n]$ aralıkları $(a, b]$ aralığına doğru azalır ve ölçüleri sonludur, bu yüzden $\mu((a, b]) = \lim_n (b_n - a) = b - a$.
3. Böyle iki ölçü bütün $(a, b]$ aralıklarında aynı ve sonlu değerleri alır, bu yüzden @cor:salg-line gereğince eşittir.
:::

::: solution exr:salg-borel-1898
$\mathcal{B}_0$, $[0, 1]$'in aralıklarını içeren ve iki işleme göre kapalı olan en küçük aile olsun. $[0, 1]$ kümesini içerir ve $[0, 1] \setminus E$ tümleyeni izin verilen türden bir farktır, bu yüzden $\mathcal{B}_0$, $[0, 1]$ üzerinde bir Dynkin sistemidir. Aralıklar $\emptyset$ ile birlikte $\mathcal{B}([0, 1])$ σ-cebirini üreten bir π-sistemi oluşturur, bu yüzden @thm:salg-pi-lambda gereğince $\mathcal{B}([0, 1]) \subseteq \mathcal{B}_0$. Tersine, $\mathcal{B}([0, 1])$ aralıkları içerir ve iki işleme göre kapalıdır, bu yüzden $\mathcal{B}_0 \subseteq \mathcal{B}([0, 1])$. Borel'in geriye, kurallarının her kümeye tek bir değer verdiğini göstermesi kalıyordu: bir küme birçok yolla elde edilebilir, değer yola bağlı olmamalı ve negatif olmamalıdır. Ders notları bunun tam bir ispatını vermez. @thm:salg-uniqueness gereğince böyle bir değer en çok bir tanedir ve Bölüm 3, Lebesgue'in ardından, bir tane olduğunu gösterir.
:::

::: solution exr:salg-dynkin-1961
$\mathcal{L}$, $X$ kümesini içersin ve öz farklara ve artan birleşimlere göre kapalı olsun. O zaman $E^c = X \setminus E \in \mathcal{L}$. $E$ ve $F$ ayrık üyelerse $E \subseteq F^c$, bu yüzden $F^c \setminus E \in \mathcal{L}$ ve tümleyeni $E \cup F$ kümesi $\mathcal{L}$ içindedir. Tümevarımla sonlu ayrık birleşimler üyedir ve sayılabilir bir ayrık birleşim, sonlu parçalarının artan birleşimidir. Demek ki $\mathcal{L}$ bir Dynkin sistemidir. Tersine, bir Dynkin sistemi, @lem:salg-pi-dynkin öncesinde gösterildiği gibi öz farklara göre kapalıdır ve artan bir birleşim $\bigcup_n A_n$, $A_1$ ile $A_{n+1} \setminus A_n$ öz farklarının ayrık birleşimidir. Dynkin'in terimleriyle teorem şöyle okunur: bir $\mathcal{P}$ π-sistemi bu türden bir $\mathcal{L}$ sisteminin içindeyse $\sigma(\mathcal{P}) \subseteq \mathcal{L}$. @thm:salg-pi-lambda ispatı aynen işler: 1. adımda $A^c \cap B = B \setminus (A \cap B)$ bir öz farktır ve $A_n$ kümelerinin artan birleşimi, $A_n \cap B$ kümelerinin artan birleşimini verir.
:::
