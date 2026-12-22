---
title: Radon ölçüleri
source: content/N6-measure/12-riesz-representation/01-rmk-radon.md
source_hash: "06bbffc4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $X$, [[locally-compact|yerel kompakt]] bir [[hausdorff-space|Hausdorff uzayı]] olsun (@def:tcpt-locally-compact). Örnekler $\mathbb{R}^n$, $\mathbb{R}^n$'nin açık ve kapalı alt kümeleri, ayrık uzaylar ve kompakt Hausdorff uzaylarıdır. $X$ üzerinde bir Borel ölçüsü, $X$'in açık kümelerinin ürettiği Borel kümelerinin $\sigma$-cebiri $\mathcal{B}(X)$ üzerinde bir ölçüdür.

@def:omeas-regular tanımı, $\mathbb{R}^n$ üzerinde bir ölçüye, $\mu(E)$ değeri $U \supseteq E$ açık kümeleri üzerinden $\mu(U)$ değerlerinin infimumu ise, $E$ kümesinde [[outer-regular-measure|dıştan düzenli]] der. $\mu(E)$ değeri $K \subseteq E$ kompakt kümeleri üzerinden $\mu(K)$ değerlerinin supremumu ise, ölçü $E$ kümesinde [[inner-regular-measure|içten düzenli]]dir. Aynı sözcükleri $X$ üzerindeki Borel ölçüleri için de kullanırız. $\mathbb{R}$ üzerindeki Lebesgue ölçüsü ve Dirac ölçüsü $\delta_0$, kompakt kümelerde sonludur ve iki düzenlilik türüne de sahiptir.

::: definition def:rmk-radon (Radon ölçüsü)
$X$ üzerinde bir Borel ölçüsü $\mu$ için aşağıdakiler sağlanıyorsa $\mu$'ye **Radon ölçüsü** (Radon measure) denir:

1. Her kompakt $K$ kümesi için $\mu(K) < \infty$,
2. $\mu$ her Borel kümesinde dıştan düzenlidir ve
3. $\mu$ her açık kümede içten düzenlidir.
:::

::: example ex:rmk-radon-examples (Radon ölçüleri)
1. $\mathbb{R}^n$'nin Borel kümeleri üzerinde Lebesgue ölçüsü $m_n$. Kompakt bir küme sınırlıdır, bu yüzden ölçüsü sonludur. Dıştan düzenlilik, $\mathbb{R}^n$'de geçerli olan @thm:omeas-regularity teoreminin 2. maddesidir (@sec:omeas-rn). Açık bir $U$ kümesi için 4. madde, $m_n(U \setminus F)$ küçük olacak şekilde $F \subseteq U$ kapalı kümelerini verir ve $F \cap [-k, k]^n$ kompakt kümeleri artarak $F$'ye yakınsar.
2. Bir $x \in X$ noktasındaki Dirac ölçüsü $\delta_x$; $x \in E$ için $\delta_x(E) = 1$, aksi hâlde $\delta_x(E) = 0$. $x \notin E$ ise $X \setminus \{x\}$ kümesi açıktır, çünkü Hausdorff uzayında noktalar kapalıdır. Bu küme $E$'yi içerir ve ölçüsü $0$'dır. $x \in U$ ise $\{x\} \subseteq U$ kompakt kümesinin ölçüsü $1$'dir.
3. $\mathbb{Z}$ üzerinde sayma ölçüsü. Kompakt kümeler sonlu kümelerdir. Her küme açıktır ve her küme kendi sonlu alt kümelerinin birleşimidir.
:::

::: proposition prop:rmk-counting-not-radon (Doğru üzerinde sayma ölçüsü)
$\mathbb{R}$ üzerindeki sayma ölçüsü her kümede içten düzenlidir ama kompakt kümelerde sonlu değildir ve $\{0\}$ kümesinde dıştan düzenli değildir.
:::

::: proof
Bu ölçü $[0, 1]$ kümesine $\infty$ ölçüsünü verir. $0$'ı içeren her açık küme sonsuzdur, oysa $\{0\}$ kümesinin ölçüsü $1$'dir. Sonlu kümeler kompakttır ve her küme kendi sonlu alt kümelerinin birleşimidir.
:::

Demek ki @def:rmk-radon tanımındaki üç koşul birbirinden farklı şeyler söyler.

Tanım, içten düzenliliği yalnızca açık kümelerde ister. @sec:rmk-theorem kısmının her pozitif fonksiyonel için ispatlayabildiği düzenlilik budur. Bazı uzaylarda, bir Radon ölçüsünün içten düzenli olmadığı Borel kümeleri bulunabilir [@folland1999, Bölüm 7]. Ama ölçüsü sonlu olan kümelerde içten düzenlidir.

::: proposition prop:rmk-inner-finite (Ölçüsü sonlu kümelerde içten düzenlilik)
Bir Radon ölçüsü $\mu$, $\mu(E) < \infty$ olan her Borel kümesi $E$ üzerinde içten düzenlidir.
:::

::: proof
$\varepsilon > 0$ olsun. Dıştan düzenlilik, $\mu(U) < \mu(E) + \varepsilon$ olacak şekilde $E$'yi içeren bir $U$ açık kümesi verir. $U$ üzerindeki içten düzenlilik, $\mu(F) > \mu(U) - \varepsilon$ olacak şekilde $F \subseteq U$ kompakt kümesi verir. $\mu(E) < \infty$ olduğundan $\mu(U \setminus E) = \mu(U) - \mu(E) < \varepsilon$ olur. Bu yüzden $U \setminus E$'yi içeren ve $\mu(V) < \varepsilon$ olan bir $V$ açık kümesi vardır. $K = F \setminus V$ kümesi $F$ içinde kapalıdır, bu yüzden @thm:tcpt-closed-subset gereğince kompakttır ve $K \subseteq U \setminus (U \setminus E) = E$ olur. $F \subseteq K \cup V$ olduğundan şu sağlanır:
$$ \mu(K) \ge \mu(F) - \mu(V) > \mu(U) - 2 \varepsilon \ge \mu(E) - 2 \varepsilon . $$
:::

::: check chk:rmk-radon
1. $\mathbb{R}$ üzerinde $\mu = 2 \delta_0 + \delta_1$ olsun. $\mu((0, 1])$ değerini ve $\mu(U) = \mu((0, 1])$ olan, $(0, 1]$'i içeren bir $U$ açık kümesini bulun.
2. $\mathbb{Z}$ üzerindeki sayma ölçüsü neden her kümede içten düzenlidir?
3. @prop:rmk-inner-finite ispatı $\mu(E) < \infty$ koşulunu nerede kullanır?
:::
