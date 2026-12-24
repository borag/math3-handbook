---
title: Talagrand'ın teoremi
source: content/P8-high-dimensional-probability/12-generic-chaining/05-gnc-majorizing.md
source_hash: "25c8bfa8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: theorem thm:gnc-majorizing (Baskın ölçü teoremi) {lean="none: far from Mathlib; it needs Slepian's inequality"}
Öyle bir evrensel $c > 0$ sabiti vardır ki her merkezlenmiş $(X_t)_{t \in T}$ Gauss süreci ve onun kanonik metriği $d$ için şu eşitsizlikler sağlanır:
$$ c \, \gamma_2(T, d) \le \mathbb{E} \sup_{t \in T} X_t \le 5 \, \gamma_2(T, d) . $$ {#eq:gnc-majorizing}
Özel olarak, ya her iki sayı da sonludur ya da her ikisi de sonsuzdur.
:::

Supremumun beklenen değeri @eq:gcp-sup-finite kuralına uyar. Bu sonuca **baskın ölçü teoremi** (majorizing measure theorem) denir; ad, Kısım 12.8'deki ölçü içeren daha eski biçimden gelir.

::: proof
*Üst sınır.* Merkezlenmiş bir Gauss süreci, kanonik metriği için @eq:chn-exponential koşulunu sağlar. @thm:gnc-upper gereğince beklenen değer en çok $3.5 \sqrt2 \, \gamma_2(T, d) \le 5 \gamma_2(T, d)$ olur.

*Alt sınır.* $F$, @eq:gnc-functional ile verilen fonksiyonel olsun. $F(T) < \infty$ olduğunu varsayabiliriz. $s, t \in T$ için $\mathbb{E} \max(X_s, X_t) = \mathbb{E} \max(X_s - X_t, 0) = d(s, t)/\sqrt{2\pi}$ eşitliği vardır, dolayısıyla $\Delta(T) \le \sqrt{2\pi} \, F(T) < \infty$ olur. @prop:gnc-growth gereğince $F$, büyüme koşulunu evrensel $c_0$ ve $r$ sabitleriyle sağlar. Böylece @thm:gnc-partition kabul edilebilir bir bölüntü dizisi verir ve @prop:gnc-partitions içindeki soldaki eşitsizlikle şunu elde ederiz:
$$ \gamma_2(T, d) \le \sup_{t \in T} \sum_{n=0}^\infty 2^{n/2} \Delta(A_n(t)) \le \Big( \frac{120 \, r}{c_0} + 6 \sqrt{2\pi} \Big) F(T) . $$
:::

Kısım 12.3'teki $c_2 = 0.479$ sayısal değeriyle parantezin içindeki sayı yaklaşık $8000$ olur. @ex:gnc-equal içinde $\gamma_2(T, d)$'nin supremumun beklenen değerine oranı yalnızca $3.2$'dir.

## Teorem ne söylüyor

Bir $T \subseteq \mathbb{R}^n$ kümesi ve $X_t = \langle g, t \rangle$ için metrik $\lvert s - t \rvert$ olur, beklenen değer ise Kısım 8.8'deki Gauss genişliğidir. Dolayısıyla $w(T)$ ve $\gamma_2(T, \lvert \cdot \rvert)$, her boyutta, evrensel bir çarpan farkıyla aynı sayıdır.

$\mathbb{E} \sup X_t$'yi üstten sınırlamak için bir kabul edilebilir dizi vermek yeterlidir. Teorem gereğince doğru büyüklükte bir dizi her zaman vardır, bu yüzden başka hiçbir yöntem, sabit bir çarpanı aşan ölçüde daha iyi değildir.

::: example ex:gnc-convex (Dışbükey örtü)
$T \subseteq \mathbb{R}^n$ sınırlı olsun ve dışbükey örtüsü $\operatorname{conv} T$ olsun. Doğrusal bir fonksiyonun supremumu her iki küme üzerinde aynıdır, dolayısıyla $w(\operatorname{conv} T) = w(T)$ olur. @eq:gnc-majorizing gereğince $\gamma_2(\operatorname{conv} T, \lvert \cdot \rvert) \le C \, \gamma_2(T, \lvert \cdot \rvert)$ olur. $T = \{\pm e_1, \ldots, \pm e_n\}$ alalım. $T$ için toplamı $\sqrt{\log n}$ mertebesinde olan bir kabul edilebilir dizi yazmak kolaydır. Dışbükey örtü, $\ell^1$'in birim yuvarıdır. Teorem gereğince onun da böyle bir dizisi vardır ve böyle bir dizi yazmak kolay değildir.
:::

$\mathbb{R}^n$'de Dudley ve Sudakov sınırları birlikte $\log n$ mertebesinde bir çarpanı açık bırakır (@prop:chn-two-sided). $\gamma_2$ fonksiyoneli bu boşluğu kapatır.

::: check chk:gnc-majorizing
1. $\mathbb{E} \sup_t X_t < \infty$ olsun. @thm:gnc-majorizing, $N(T, d, \varepsilon)$ örtme sayıları hakkında ne söyler?
2. $(X_t)$ ve $(Y_t)$, $T$ üzerinde, metrikleri $d_X \le 2 d_Y$ koşulunu sağlayan merkezlenmiş Gauss süreçleri olsun. Supremumları @thm:gnc-majorizing ile ve @thm:gcp-sudakov-fernique ile karşılaştırın.
:::
