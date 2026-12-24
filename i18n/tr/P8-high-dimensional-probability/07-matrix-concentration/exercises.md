---
title: Alıştırmalar
source: content/P8-high-dimensional-probability/07-matrix-concentration/exercises.md
source_hash: "084217ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mci-signs {level=1}
$S = \sum_{i \le n} \varepsilon_i e_i e_i^{\mathsf T}$ olsun. $\sigma^2$ ve $\lVert S \rVert$ değerlerini, ayrıca @thm:mci-khinchin ve @cor:mci-expectation ile $\mathbb{E} \lVert S \rVert$ için elde edilen sınırları hesaplayın.
:::

::: exercise exr:mci-projection {level=1}
$P$, rankı $k$ olan bir ortogonal izdüşümün matrisi ve $s \in \mathbb{R}$ olsun. $e^{sP} = I + (e^s - 1)P$ olduğunu gösterin. $\operatorname{tr} e^{sP}$ ve $a > -1$ için $\log(I + aP)$ nedir?
:::

::: exercise exr:mci-congruence {level=1}
$A \preceq B$ ve $C \succeq 0$ olsun. $CAC \preceq CBC$ midir? $C \succeq 0$ gerekli midir?
:::

::: exercise exr:mci-number {level=1}
@cor:mci-expectation içindeki sınırı $\sigma = M = 1$ ve $n = 100$ için, sonra da $n = 10^6$ için hesaplayın.
:::

::: exercise exr:mci-trace-monotone {level=2}
@prop:mci-trace-monotone önermesini ispatlayın.
:::

::: exercise exr:mci-inverse {level=2}
$A$ pozitif tanımlı olsun. $\langle x, A^{-1} x \rangle = \max_y \big( 2 \langle x, y \rangle - \langle y, Ay \rangle \big)$ olduğunu gösterin ve buradan $A \preceq B$ koşulunun $B^{-1} \preceq A^{-1}$ verdiği sonucunu yeniden çıkarın.
:::

::: exercise exr:mci-rectangular {level=2}
@cor:mci-rectangular sonucunu $X^\ast = \begin{bmatrix} 0 & X \\ X^{\mathsf T} & 0 \end{bmatrix}$ matrisiyle ispatlayın. Önce $\lambda_{\max}(X^\ast) = \lVert X \rVert$ olduğunu gösterin.
:::

::: exercise exr:mci-expectation {level=2}
@cor:mci-expectation sonucunu ispatlayın.

1. $0 < \lambda < 3/M$ için $\mathbb{E} \lambda_{\max}(S) \le \frac1\lambda (\log n + g\sigma^2)$ olduğunu gösterin; burada $g$, @thm:mci-bernstein teoreminin ispatındaki $g$'dir. Sonra $\frac1\lambda = \frac M3 + \frac{\sigma}{\sqrt{2 \log n}}$ alın.
2. Norm için, köşegeninde $S$ ve $-S$ blokları bulunan blok matrisi kullanın.
:::

::: exercise exr:mci-commuting {level=2}
$A$ ve $B$ simetrik olsun.

1. $AB = BA$ olsun. $e^{A+B} = e^A e^B$ olduğunu, dolayısıyla @eq:mci-golden-thompson eşitsizliğinin bir eşitlik olduğunu gösterin.
2. $e^{A+B} = e^A e^B$ olsun. $AB = BA$ olduğunu gösterin.
:::

::: exercise exr:mci-three {level=3}
$A$, $B$ ve $C$, @ex:mci-three örneğindeki matrisler olsun. $\operatorname{tr}(e^A e^B e^C) = \cosh s \, (2 - \sinh^2 s)$ olduğunu gösterin. Hangi $s$ değerleri için $\operatorname{tr} e^{A+B+C}$ bu sayının mutlak değerinden büyüktür?
:::

::: exercise exr:mci-variational {level=3}
@lem:mci-variational lemmasını ispatlayın. İpucu: $D(T \Vert P)$ değerini $P = e^{H + \log A}$ için hesaplayın.
:::

::: exercise exr:mci-root {level=3}
$0 \preceq A \preceq B$ olsun. $A^{1/2} \preceq B^{1/2}$ olduğunu gösterin. İpucu: pozitif tanımlı bir $B$ için $\lVert A^{1/2} B^{-1/2} \rVert \le 1$ olduğunu gösterin ve $A^{1/2} B^{-1/2}$ ile $B^{-1/4} A^{1/2} B^{-1/4}$ matrislerinin özdeğerlerini karşılaştırın.
:::

::: exercise exr:mci-coupons {level=3}
@ex:mci-coupons örneğinde $0 < \eta < 1$ ve $N \le (1 - \eta) n \log n$ olsun; $Z$ de ortaya çıkmayan kuponların sayısı olsun.

1. $\operatorname{Var} Z \le \mathbb{E} Z$ olduğunu ve $n \to \infty$ iken $\mathbb{E} Z \to \infty$ ve $\mathbb{P}(Z = 0) \to 0$ olduğunu gösterin.
2. Buradan, @eq:mci-chernoff eşitsizliklerinin ikinci satırındaki $n$ çarpanının yerine bir sabit konulamayacağı sonucunu çıkarın.
:::

::: exercise exr:mci-khinchin {level=3}
@thm:mci-khinchin teoremini hem işaretler hem de Gauss değişkenleri için ispatlayın.
:::

::: exercise exr:mci-lower {level=3}
$S = \sum_i \varepsilon_i A_i$ ve $\sigma^2 = \lVert \sum_i A_i^2 \rVert$ olsun. $\mathbb{E} \lvert Sx \rvert^4 \le 3 \big( \mathbb{E} \lvert Sx \rvert^2 \big)^2$ eşitsizliğinin her $x \in \mathbb{R}^n$ için geçerli olduğunu gösterin ve buradan $\mathbb{E} \lVert S \rVert \ge \sigma/\sqrt3$ sonucunu çıkarın.
:::

::: exercise exr:mci-schatten {level=4 source=buchholz2005}
$S = \sum_i \varepsilon_i A_i$, $V = \sum_i A_i^2$ ve $p \ge 1$ bir tam sayı olsun. Şunu ispatlayın:
$$ \mathbb{E} \operatorname{tr} S^{2p} \le (2p - 1)^p \operatorname{tr} V^p . $$

1. $q \ge 1$ tek sayı olsun ve simetrik $W$, $Z$ ve $A$ için $W - Z = 2A$ olsun. $\operatorname{tr}\big( A(W^q - Z^q) \big) \le q \operatorname{tr}\big( A^2 (W^{q-1} + Z^{q-1}) \big)$ olduğunu gösterin.
2. Önce bir $\varepsilon_i$ işareti üzerinden ortalama alın ve $\mathbb{E} \operatorname{tr} S^{2p} \le (2p - 1) \, \mathbb{E} \operatorname{tr}(V S^{2p-2})$ olduğunu gösterin.
3. İki pozitif yarı tanımlı matrisin çarpımının izi için Hölder eşitsizliğini ispatlayın ve ispatı tamamlayın.
4. Buradan, hiçbir üstel fonksiyon kullanmadan, $\mathbb{E} \lVert S \rVert$ için $\sigma \sqrt{1 + \log n}$ mertebesinde bir sınır bulun.
:::

::: exercise exr:mci-families {level=2 compute=true}
Pakette üç matris listesi vardır: $i \le n$ için $e_i e_i^{\mathsf T}$ matrisleri (`DiagonalFamily`), $0 \le k < n$ için, $\lvert i - j \rvert = k$ olan bütün yerlerdeki elemanı $1$ olan matrisler (`ToeplitzFamily`) ve @ex:mci-gaussian-full örneğindeki $A_{ij}$ matrisleri (`FullFamily`). Her listeyi kendi $\sigma$ değerine bölün; böylece hepsinin varyansı aynı olur. $\lVert \sum_i \varepsilon_i A_i \rVert$ normunun ortalamasını $n = 8, 16, 32$ için hesaplayın ve @eq:mci-khinchin ile karşılaştırın.
:::

::: exercise exr:mci-lean-congruence {level=2 lean=true}
@lem:mci-order-rules lemmasının 1. maddesini simetrik bir $C$ matrisi için Lean'de ispatlayın. Mathlib'de matrisler üzerindeki sıralama, @def:mci-loewner tanımındaki sıralamadır.

```lean
open scoped MatrixOrder

example {n : Type*} [Fintype n] (A B C : Matrix n n ℝ) (hC : C.IsSymm) (h : A ≤ B) :
    C * A * C ≤ C * B * C := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Hoeffding eşitsizliğinin ispatının matrisler için neden işlemediğini ve Lieb teoreminin $e^{a+b} = e^a e^b$ eşitliğinin yerine ne koyduğunu açıklayın.
- **Tartışın.** Bir şirket, bir puan tablosundaki boşlukları @prop:mci-completion önermesindeki $\hat A$ matrisiyle dolduruyor. İnsanlar, izlemeyi kendilerinin seçtiği filmlere puan veriyor. Hangi varsayım sağlanmaz ve hata hangi yönde olabilir?
- **Proje.** `EdgeSum` içindeki işaretlerin yerine $1$ ve $0$ değerlerini koyun, ortalamayı çıkarın ve normu hem az hem de çok sayıda toplanan için @eq:mci-expectation ile karşılaştırın.
