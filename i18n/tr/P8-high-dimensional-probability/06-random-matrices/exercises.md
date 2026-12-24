---
title: Alıştırmalar
source: content/P8-high-dimensional-probability/06-random-matrices/exercises.md
source_hash: "d780fbd6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rmn-interval {level=1}
$T = [0, 1]$ ve $\varepsilon = \frac{1}{10}$ olsun. $P(T, 2 \varepsilon)$, $N(T, \varepsilon)$ ve $P(T, \varepsilon)$ sayılarını hesaplayın ve bunları @eq:rmn-packing ile karşılaştırın. Yarıçapı $\frac{1}{10}$ olan kaç kapalı yuvar yeterlidir?
:::

::: exercise exr:rmn-row {level=1}
$m = 1$ olsun; böylece $A$, $\mathbb{R}^n$ içinde $\lVert X \rVert_{\psi_2} \le K$ koşulunu sağlayan tek bir izotrop $X^{\mathsf T}$ satırıdır. $s_1(A)$ ve $s_n(A)$ nedir? @thm:rmn-two-sided $\lvert X \rvert$ hakkında ne söyler? Koordinatlar bağımsızsa @thm:rvd-norm ne söyler?
:::

::: exercise exr:rmn-diagonal {level=1}
$D$ bir $n \times n$ köşegen matris olsun.

1. Köşegen elemanları bağımsız rastgele işaretlerdir. $\lVert D \rVert$ normunu hesaplayın ve @eq:rmn-upper ile karşılaştırın.
2. Köşegen elemanları bağımsızdır ve dağılımları $N(0, 1)$'dir. $\lVert D \rVert$ hangi büyüklük mertebesindedir? @prop:sgv-gaussian-maximum önermesini kullanın.
:::

::: exercise exr:rmn-equality {level=1}
1. $P(T, 2 \varepsilon) = N(T, \varepsilon) = P(T, \varepsilon) = 2$ olacak şekilde iki noktalı bir $T$ kümesi ve bir $\varepsilon$ bulun.
2. $P(T, 2 \varepsilon) = 1$ ve $N(T, \varepsilon) = 3$ olacak şekilde üç noktalı bir $T$ kümesi ve bir $\varepsilon$ bulun.
:::

::: exercise exr:rmn-packing {level=2}
@prop:rmn-packing önermesini ispatlayın. Sayılardan birinin $\infty$ olduğu durumu da ele alın.
:::

::: exercise exr:rmn-net-norm {level=2}
@lem:rmn-net-norm lemmasının her iki maddesini ispatlayın.
:::

::: exercise exr:rmn-cube {level=2}
$T = \{0, 1\}^n$, $d_H$ Hamming uzaklığı ile alınsın ve $V(n, r) = \sum_{j \le r} \binom nj$ olsun.

1. $\frac{2^n}{V(n, r)} \le P(T, d_H, r + 1)$ ve $P(T, d_H, 2s + 1) \le \frac{2^n}{V(n, s)}$ eşitsizliklerini $r, s \ge 0$ tam sayıları için ispatlayın.
2. @thm:hoeffding ile, $T$'nin aralarındaki bütün uzaklıklar $n/4$'ten büyük olan en az $e^{n/8}$ noktası bulunduğunu ispatlayın.
:::

::: exercise exr:rmn-symmetric {level=2}
$S$ simetrik bir rastgele $n \times n$ matris olsun. Köşegenin üzerindeki ve yukarısındaki elemanları bağımsızdır, beklenen değerleri $0$'dır ve $\lVert S_{ij} \rVert_{\psi_2} \le K$ sağlanır. Her $t \ge 0$ için, $\lVert S \rVert \le 9K (\sqrt n + t)$ eşitsizliğinin en az $1 - 2e^{-t^2}$ olasılıkla sağlandığını ispatlayın.
:::

::: exercise exr:rmn-decoupling {level=2}
@lem:rmn-decoupling lemmasını ispatlayın.

1. $\delta_1, \ldots, \delta_n$ değişkenleri $X$'ten ve birbirlerinden bağımsız olsun; $0$ ve $1$ değerlerini $\frac12$ olasılıkla alsınlar. $\langle X, BX \rangle$ değerinin, $4 \sum_{i,j} \delta_i (1 - \delta_j) b_{ij} X_i X_j$ ifadesinin $\delta$ üzerinden beklenen değeri olduğunu gösterin ve Jensen eşitsizliğini kullanın.
2. $\mathbb{E} F(\langle X, BX \rangle) \le \mathbb{E} F\big( 4 \sum_{i \in I, j \notin I} b_{ij} X_i X_j' \big)$ olacak şekilde bir $I$ kümesinin var olduğu sonucuna varın.
3. $4 \langle X, BX' \rangle$ ifadesinin öbür terimlerinin koşullu beklenen değerinin $0$ olduğunu gösterin ve Jensen eşitsizliğini yeniden kullanın.
:::

::: exercise exr:rmn-mean-norm {level=2}
$A$, @thm:rmn-upper içindeki gibi olsun. $\mathbb{E} \lVert A \rVert \le 12K(\sqrt m + \sqrt n)$ olduğunu gösterin. İpucu: $\mathbb{E} Z \le a + \int_a^\infty \mathbb{P}(Z > u) \, du$ eşitsizliği $Z \ge 0$ ve $a \ge 0$ için geçerlidir.
:::

::: exercise exr:rmn-lower {level=3}
$G$, elemanları bağımsız ve $N(0, 1)$ dağılımlı bir $m \times n$ matris olsun.

1. $\mathbb{E} \lVert G \rVert \ge \frac{1}{\sqrt{2\pi}} (\sqrt m + \sqrt n)$ olduğunu gösterin. İpucu: $\sqrt m \, \lvert z \rvert \ge \sum_i \lvert z_i \rvert$ eşitsizliği $z \in \mathbb{R}^m$ için geçerlidir.
2. $G_1$ ilk satır ve $x = G_1/\lvert G_1 \rvert$ olsun. $\lvert Gx \rvert^2$ değişkeninin dağılımını bulun ve $\mathbb{E} \lVert G \rVert^2 \ge m + n - 1$ sonucuna varın.
:::

::: exercise exr:rmn-distance {level=3}
@cor:rmn-distance sonucunu ispatlayın. Karekökü @thm:rmn-two-sided teoreminin ispatındaki gibi ele alın.
:::

::: exercise exr:rmn-low-rank {level=3}
$1 \le r \le \min(m, n)$ olsun ve $R_r$, rankı en çok $r$ olan ve $\lVert X \rVert_F \le 1$ koşulunu sağlayan gerçek $m \times n$ $X$ matrislerinin kümesi olsun. $0 < \varepsilon \le 1$ için şunu ispatlayın:
$$ N(R_r, \lVert \cdot \rVert_F, \varepsilon) \le \Big( \frac5\varepsilon \Big)^{(m + n) r} . $$
İpucu: $X = Y Z^{\mathsf T}$ yazın; burada $\lVert Y \rVert_F \le 1$ ve $Z^{\mathsf T} Z = I_r$ olsun.
:::

::: exercise exr:rmn-density {level=3}
$G$, @thm:rmn-smallest içindeki gibi ve $R = \lvert G^{-1} e_1 \rvert$ olsun.

1. $1/R$ değişkeninin yoğunluğunu ve $R$'nin yoğunluğunu bulun.
2. $G^{-1} e_1 / R$ vektörünün $S^{n-1}$ üzerinde düzgün dağıldığını ve $R$'den bağımsız olduğunu gösterin. İpucu: $G$ ile $GU$, ortogonal bir $U$ için aynı dağılıma sahiptir.
3. $\lVert G^{-1} \rVert_F^2 = \sum_i \lvert G^{-1} e_i \rvert^2$ eşitliğini ve birleşim sınırını kullanarak $\mathbb{P}(s_n(G) \le \varepsilon/\sqrt n)$ olasılığını üstten sınırlayın. @thm:rmn-smallest teoreminin ispatındaki rastgele yön ne kazandırır?
:::

::: exercise exr:rmn-three-groups {level=3}
$n$ kişi, büyüklüğü $n/3$ olan üç grupta bulunsun. Olasılık bir grubun içinde $p$, gruplar arasında $q < p$ olsun; bu, $A$ tablosunun köşegeninde de geçerli olsun. $\bar A = \mathbb{E} A$ olsun.

1. $\bar A$ matrisinin özdeğerlerini bulun. @thm:rmn-davis-kahan neden ikinci özdeğere uygulanamaz?
2. $E = A - \bar A$ ve $h = n(p - q)/3$ olsun ve $\lVert E \rVert \le h/2$ olduğunu varsayalım. $Y$, sütunları $A$'nın en büyük üç özdeğerine ait ortonormal özvektörleri olan $n \times 3$ matris, $\Pi$ ise $\bar A$ matrisinin görüntüsü üzerine izdüşüm olsun. $\lVert Y - \Pi Y \rVert \le 2 \lVert E \rVert / h$ olduğunu gösterin.
3. $\sqrt n \, \Pi Y$ matrisinin satırlarının gruplar üzerinde sabit olduğunu ve farklı grupların satırları arasındaki uzaklığın, $\lVert E \rVert \le h/4$ ise, en az $2$ olduğunu gösterin. $\sqrt n \, Y$ matrisinin kaç satırının, kendi grubunun $\sqrt n \, \Pi Y$ içindeki satırına uzaklığı $\frac12$'den büyük olabilir?
:::

::: exercise exr:rmn-komlos {level=4 source=komlos1967}
$A$, bağımsız rastgele işaretlerden oluşan bir $n \times n$ matris ve $L = \lceil \log n \rceil$ olsun. $\mathbb{P}(A \text{ tekildir}) \to 0$ yakınsamasını $n \to \infty$ için ispatlayın.

1. $\mathbb{R}^n$ uzayının $k$ boyutlu bir alt uzayı en çok $2^k$ işaret vektörü içerir. Bunu ilk $n - L$ satır için kullanın.
2. $a \in \mathbb{R}^n$ vektörünün en az $k \ge 1$ tane sıfırdan farklı koordinatı olsun. Bir satırın $a$'ya ortogonal olma olasılığının en çok $\binom{k}{\lfloor k/2 \rfloor} 2^{-k}$ olduğunu gösterin.
3. $1$'e yakınsayan bir olasılıkla, sıfırdan farklı koordinatlarının sayısı $n/20$'den az olan sıfırdan farklı hiçbir vektörün ilk $n - L$ satıra ortogonal olmadığını gösterin.
:::

::: exercise exr:rmn-errors {level=2 compute=true}
`examples/P8/matrices/` içindeki `Network` fonksiyonu, her biri $n/2$ kişilik iki grubu olan bir tablo çeker; `Errors` ise ikinci özvektörün yanlış gruba koyduğu kişileri sayar.

1. $n = 400$ ve $p + q = 0.4$ alın. Her biri için $20$ tablo kullanarak ortalama hata sayısını $p - q = 0.20, 0.16, 0.12, 0.08$ ve $0.04$ için hesaplayın.
2. $\bar A$ matrisinin ikinci özdeğeri olan $n(p-q)/2$ sayısını gürültünün normuyla karşılaştırın; bu norm burada yaklaşık $2 \sqrt{n \cdot 0.2 \cdot 0.8} = 16$'dır. Yöntem nerede başarısız olur?
:::

::: exercise exr:rmn-lean-net {level=2 lean=true}
@eq:rmn-net-symmetric eşitsizliğinin ana adımını Lean'de ispatlayın. `hS` varsayımı, formun mutlak değerinin $\lVert S \rVert$ olduğu bir birim vektör verir. $\{0\}$ olmayan sonlu boyutlu bir uzay üzerindeki simetrik bir $S$ için böyle bir vektör vardır.

```lean
open scoped InnerProductSpace

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (S : E →L[ℝ] E) (N : Set E) (ε M : ℝ) (hε : ε < 1 / 2)
    (hS : ∃ x, ‖x‖ = 1 ∧ |⟪S x, x⟫_ℝ| = ‖S‖)
    (hN : ∀ x, ‖x‖ = 1 → ∃ y ∈ N, ‖y‖ = 1 ∧ ‖x - y‖ ≤ ε)
    (hM : ∀ y ∈ N, |⟪S y, y⟫_ℝ| ≤ M) :
    ‖S‖ ≤ M / (1 - 2 * ε) := by
  sorry
```
:::

## Konuşalım

- **Bir arkadaşınıza öğretin.** Tek bir yön için verilen bir sınırın neden norm için bir sınır olmadığını, sonlu bir yön kümesinin ve bir kuyruğun bunu nasıl düzelttiğini açıklayın.
- **Tartışın.** Bir şirket, kullanıcılarını bir bağlantı tablosunun ikinci özvektörüyle iki gruba ayırıyor. @thm:rmn-communities teoreminin hangi varsayımları gerçek verilerde sağlanmayabilir ve hiç grup yoksa yöntem ne döndürür?
- **Proje.** İşaretlerden oluşan $n \times n$ matrisleri, $n$ sayısı $2$ ile $12$ arasındayken rastgele çekin ve tekil olanları sayın. Bunların payını, iki satırın ya da iki sütunun eşit veya ters işaretli olma olasılığıyla karşılaştırın.
