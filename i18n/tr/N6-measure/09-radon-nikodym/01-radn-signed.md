---
title: İşaretli ölçüler
source: content/N6-measure/09-radon-nikodym/01-radn-signed.md
source_hash: "fc504b39"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:radn-opening içindeki gibi, $X = [0, 3]$ üzerinde $f(x) = \pi \cos \pi x + \frac12$ olsun ve her Borel kümesi $A \subseteq X$ için $\nu(A) = \int_A f \, dm$ yazalım. $f$ fonksiyonu süreklidir, bu yüzden integrallenebilirdir ve $\nu([0, x]) = F(x) = \sin \pi x + \frac{x}{2}$ olur. Bazı değerler pozitif, bazıları negatiftir:
$$ \nu([0, 3]) = \tfrac32 , \qquad \nu([0, x_0]) = \sin \pi x_0 + \tfrac{x_0}{2} \approx 1.263 , \qquad \nu([x_0, 2 - x_0]) = 1 - x_0 - 2 \sin \pi x_0 \approx -1.525 , $$
burada $x_0 = \frac1\pi \arccos(-\frac{1}{2\pi}) \approx 0.551$, $f$ fonksiyonunun ilk sıfırıdır. $A_1, A_2, \dots$ ayrık kümeler ve birleşimleri $A$ ise $\sum_k \int |f| \mathbf{1}_{A_k} \, dm = \int_A |f| \, dm < \infty$ olur. Bu yüzden @cor:mct-series-signed sonucundan $\nu(A) = \sum_k \nu(A_k)$ elde edilir. Demek ki $\nu$, bir ölçü gibi sayılabilir toplamsaldır, ama her iki işareti de alır.

::: definition def:radn-signed (İşaretli ölçü)
$(X, \mathcal{A})$ bir ölçülebilir uzay ve $\nu : \mathcal{A} \to \mathbb{R}$, $\nu(\emptyset) = 0$ olan bir dönüşüm olsun. Ayrık $A_1, A_2, \dots \in \mathcal{A}$ kümelerinin her dizisi için $\sum_k \nu(A_k)$ serisi yakınsıyor ve aşağıdaki eşitlik sağlanıyorsa $\nu$'ye $\mathcal{A}$ üzerinde bir **işaretli ölçü** (signed measure) denir:
$$ \nu\Big( \bigcup_{k=1}^{\infty} A_k \Big) = \sum_{k=1}^{\infty} \nu(A_k) . $$
:::

Bu bölümde bir işaretli ölçü yalnızca gerçek değerler alır, yani sonludur. Bazı kitaplar $+\infty$ ve $-\infty$ değerlerinden birini alan işaretli ölçülere de izin verir, ama ikisini birden almalarına izin vermez. Hahn ve Jordan teoremleri bunlar için de geçerlidir, ispatlarda küçük değişiklikler gerekir [@folland1999, Kısım 3.1]. Bir birleşim kümelerin sırasına bağlı değildir, bu yüzden yukarıdaki seri her sırada yakınsar. Riemann'ın yeniden düzenleme teoremine göre seri o zaman mutlak yakınsaktır.

::: example ex:radn-signed-kinds (İki tür işaretli ölçü)
1. $\mu_1$ ve $\mu_2$, $\mathcal{A}$ üzerinde sonlu ölçüler ise $\nu = \mu_1 - \mu_2$ bir işaretli ölçüdür. Örneğin $\mathcal{B}(\mathbb{R})$ üzerinde $\delta_0 - \delta_1$, $0$'ı içeren ama $1$'i içermeyen kümelere $+1$ verir.
2. $\mu$ bir ölçü ve $f$, $\mu$ için integrallenebilir ise $\nu(A) = \int_A f \, d\mu$ yukarıdaki gerekçeyle bir işaretli ölçüdür. @prop:mct-density-measure içindeki $f \ge 0$ yoğunluğunda olduğu gibi, $\nu = f \cdot \mu$ yazarız.
:::

Bu iki tür aynıdır. @thm:radn-jordan her işaretli ölçüyü iki sonlu ölçünün farkı olarak yazar. Bir Hahn ayrışımı $(P, N)$ için $\nu = (\mathbf{1}_P - \mathbf{1}_N) \cdot |\nu|$ eşitliğini de verir, yani $\nu$'nün $|\nu|$'ye göre bir yoğunluğu vardır. σ-sonlu bir $\mu$ için @thm:radn-radon-nikodym şunu gösterir: $\nu = f \cdot \mu$ eşitliğini sağlayan integrallenebilir bir $f$, ancak ve ancak $|\nu| \ll \mu$ ise vardır.

İşaretli ölçü, toplamsallıktan gelen kuralları korur. $A \subseteq B$ ise $\nu(B \setminus A) = \nu(B) - \nu(A)$ olur. @thm:salg-continuity ispatı yalnızca toplamsallığı ve sonlu değerleri kullanır, bu yüzden $\nu$ için de geçerlidir: $A_n$ kümeleri $A$'ya artarak ya da azalarak yaklaşıyorsa $\nu(A_n) \to \nu(A)$ olur. Ama $\nu$ monoton değildir. Örnekte $[0, x_0] \subseteq [0, 2 - x_0]$ ve $\nu([0, x_0]) > 0 > \nu([0, 2 - x_0]) \approx -0.263$ olur.

::: definition def:radn-positive-set (Pozitif, negatif ve sıfır kümeleri)
$\nu$, $\mathcal{A}$ üzerinde bir işaretli ölçü olsun. $E \subseteq P$ olan her $E \in \mathcal{A}$ için $\nu(E) \ge 0$ ise $P \in \mathcal{A}$ kümesi $\nu$ için bir **pozitif küme** (positive set) olur. $E \subseteq N$ olan her $E$ için $\nu(E) \le 0$ ise $N \in \mathcal{A}$ kümesi bir **negatif küme** (negative set) olur. Hem pozitif hem negatif olan küme $\nu$ için sıfır kümesidir.
:::

Koşul, kümenin bütün ölçülebilir alt kümeleri üzerindedir. $\nu(A) > 0$ olan bir küme pozitif olmak zorunda değildir ve $\nu(A) = 0$ olan bir küme sıfır kümesi olmak zorunda değildir: $\delta_0 - \delta_1$, $\{0, 1\}$ kümesine $0$ verir. $\nu = f \cdot \mu$ için $\{f \ge 0\}$ kümesi pozitif, $\{f \le 0\}$ kümesi negatiftir, çünkü $\int_E f \, d\mu$ değeri $E$ üzerinde $f$'nin işaretini taşır. Örnekte pozitif küme $\{f \ge 0\}$, $[0, x_0] \cup [2 - x_0, 2 + x_0]$ kümesidir.

Pozitif bir kümenin ölçülebilir her alt kümesi pozitiftir. $P_1, P_2, \dots$ pozitif kümelerinin sayılabilir bir birleşimi pozitiftir. $E \subseteq \bigcup_k P_k$ için $E_k = E \cap P_k \setminus (P_1 \cup \dots \cup P_{k-1})$ kümeleri ayrıktır, birleşimleri $E$'dir ve $E_k \subseteq P_k$ olduğundan $\nu(E) = \sum_k \nu(E_k) \ge 0$ olur. Aynısı negatif kümeler için de geçerlidir.

::: check chk:radn-signed
1. $\mathcal{B}(\mathbb{R})$ üzerinde $\nu = \delta_0 - \delta_1$ için birleşimi $\mathbb{R}$ olan bir pozitif küme ve bir negatif küme bulun.
2. $\nu = f \cdot m$ ve $[0, 3]$ üzerinde $f(x) = \pi \cos \pi x + \frac12$ olsun. $\nu([2, 3])$ değerini bulun. $[2, 3]$ bir pozitif küme midir?
3. Bir işaretli ölçünün sonlu toplamsal olduğunu gösterin.
:::
