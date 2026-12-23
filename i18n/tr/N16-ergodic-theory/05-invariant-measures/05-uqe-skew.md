---
title: "Ergodikten tek türlü ergodiğe"
source: content/N16-ergodic-theory/05-invariant-measures/05-uqe-skew.md
source_hash: "703a8118"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sonraki teorem, hemen hemen her nokta ile her nokta arasındaki boşluğu kapatır. $c(x) = 2x + \alpha$ ise dönüşümü @ex:uqe-squares örneğindekidir.

::: theorem thm:uqe-furstenberg (Furstenberg'in çarpık çarpımlar üzerine teoremi)
$X$ kompakt bir metrik uzay, $T : X \to X$ sürekli ve değişmez ölçüsü $\nu$ olan tek türlü ergodik bir dönüşüm, $c : X \to \mathbb{T}^d$ de sürekli olsun. $X \times \mathbb{T}^d$'nin $F(x, y) = (Tx, y + c(x))$ çarpık çarpımı $\nu \times m$ için ergodikse $F$ tek türlü ergodiktir.
:::

::: proof
$\lambda = \nu \times m$ olsun ve $E$, $F$'nin $\lambda$ için jenerik noktalarının kümesi olsun. Sayılabilir çoklukta fonksiyon yettiğinden bu bir Borel kümesidir. @thm:uqe-generic gereğince $\lambda(E) = 1$'dir.

*$E$ kümesi tam liflerin bir birleşimidir.* $t \in \mathbb{T}^d$ için $V_t(x, y) = (x, y + t)$ olsun. O zaman $V_t F = F V_t$ olur ve $V_t$, $\lambda$'yı korur. $q \in E$ ise ve $f$ sürekliyse $A_N f(V_t q) = A_N (f \circ V_t)(q)$, $\int f \circ V_t \, d\lambda = \int f \, d\lambda$ değerine yakınsar. Demek ki $V_t q \in E$'dir. Buradan, $E_0 = \{ x : (x, 0) \in E \}$ olmak üzere $E = E_0 \times \mathbb{T}^d$ çıkar. Bu bir Borel kümesidir ve $\nu(E_0) = 1$'dir.

*Her değişmez ölçü $E$'yi görür.* $\rho \in M(X \times \mathbb{T}^d, F)$ olsun ve $\pi(x, y) = x$ olsun. $\pi F = T \pi$ olduğundan $\pi_*\rho$ görüntüsü $M(X, T)$'dedir. Demek ki $\pi_*\rho = \nu$ ve $\rho(E) = \rho(\pi^{-1}E_0) = \nu(E_0) = 1$ olur.

*Sonuç.* Sürekli $f$ için $A_N f$ ortalamaları $E$ üzerinde, dolayısıyla $\rho$ için hemen her yerde, $\int f \, d\lambda$'ya yakınsar. Bunlar sınırlıdır ve her $N$ için $\int A_N f \, d\rho = \int f \, d\rho$'dur. Baskın yakınsaklık gereğince $\int f \, d\rho = \int f \, d\lambda$ olur. Demek ki $\rho = \lambda$'dır.
:::

Aynı ispat, $y$'nin başka bir kompakt metrik grupta olduğu $(x, y) \mapsto (Tx, y \, c(x))$ dönüşümleri ve o grubun Haar ölçüsü için de geçerlidir. Orada $V_t(x, y) = (x, ty)$'dir ve Haar ölçüsü sağ ötelemeler altında da değişmez olduğu için $F$, $\lambda$'yı korur.

Her iki varsayım da gereklidir. $T$ iki farklı $\nu, \nu'$ ölçüsünü koruyorsa $F$, $\nu \times m$ ve $\nu' \times m$ ölçülerini korur. $F(x, y) = (x + \alpha, y)$ ise her $t$ için $m \times \delta_t$'yi korur.

## Dönmelerden bir kule

Bir sonraki dönüşüm, derecesi $d$ olan polinomlar için yapılmıştır.

::: proposition prop:uqe-tower (Her derece için bir çarpık çarpım)
$d \ge 1$ ve $\alpha$ irrasyonel olsun. $\mathbb{T}^d$'nin $F_d(x_1, \dots, x_d) = (x_1 + \alpha, x_2 + x_1, \dots, x_d + x_{d-1})$ dönüşümü tek türlü ergodiktir ve değişmez ölçüsü $m$ Lebesgue ölçüsüdür.
:::

::: proof
*Ergodiklik.* $f \in L^2(\mathbb{T}^d, m)$, $f \circ F_d = f$ olsun ve Fourier katsayıları $c_k$ olsun. $Bk = (k_1 + k_2, \dots, k_{d-1} + k_d, k_d)$ olmak üzere $e_k \circ F_d = e^{2\pi i k_1 \alpha} e_{Bk}$ olur. Bu matrisin determinantı $1$'dir, dolayısıyla $B$, $\mathbb{Z}^d$ üzerinde birebirdir. Katsayıları karşılaştırırız ve $c_{Bk} = e^{2\pi i k_1 \alpha} c_k$ elde ederiz. Demek ki $\lvert c_{Bk} \rvert = \lvert c_k \rvert$'dir. $k, Bk, B^2k, \dots$ vektörlerinin hepsi birbirinden farklıysa, $\sum_k \lvert c_k \rvert^2$ sonlu olduğundan, $c_k = 0$ olur. Bunlardan ikisi eşitse bir $q \ge 1$ için $B^q k = k$ olur. $B = I + D$ yazın; o zaman $D^d = 0$'dır. $Dk \ne 0$ olduğunu varsayalım ve $r \ge 1$, $D^r k \ne 0$ olan en büyük sayı olsun. $D^{r-1}$'i $0 = B^q k - k = q \, Dk + \binom q2 D^2 k + \dots$ eşitliğine uygularız ve $q \, D^r k = 0$ elde ederiz; bu bir çelişkidir. Demek ki $Dk = 0$, yani $k = (k_1, 0, \dots, 0)$'dır. O zaman $Bk = k$ ve $c_k = e^{2\pi i k_1 \alpha} c_k$ olur. $\alpha$ irrasyonel olduğundan $k = 0$ olmadıkça $c_k = 0$'dır. Demek ki $f$ hemen her yerde sabittir ve @thm:mps-ergodic-forms gereğince $F_d$, $m$ için ergodiktir.

*Tek türlü ergodiklik.* $d$ üzerinden tümevarım kullanırız. $d = 1$ için dönüşüm $R_\alpha$ dönmesidir ve @thm:erg-rotation teoremini uygularız. $d \ge 2$ için $F_d$ dönüşümü, $F_{d-1}$'in $c(x_1, \dots, x_{d-1}) = x_{d-1}$ ile çarpık çarpımıdır. $F_{d-1}$ dönüşümü tümevarım gereğince tek türlü ergodiktir ve $F_d$ ergodiktir. Demek ki @thm:uqe-furstenberg uygulanır.
:::

::: example ex:uqe-squares-again (Kareler için dönüşüm)
$\alpha$ irrasyonel olmak üzere $F(x, y) = (x + \alpha, y + 2x + \alpha)$ olsun. Şimdi $e_{(k, l)} \circ F = e^{2\pi i (k + l)\alpha} e_{(k + 2l, \, l)}$ olur. $l \ne 0$ ise $j \ge 0$ olan $(k + 2jl, l)$ vektörlerinin hepsi birbirinden farklıdır. Demek ki yukarıdaki akıl yürütme yine işler ve $F$ tek türlü ergodiktir. Her yörünge simitte eşit dağılımlıdır, $(0, 0)$'ın yörüngesi de (@fig:uqe-skew).
:::

::: figure fig:uqe-skew {fig=n16-uqe-skew width=0.95}
$(0, 0)$'ın $F(x, y) = (x + \alpha, y + 2x + \alpha)$ altındaki yörüngesinin ilk $1500$ noktası. Sol: $\alpha = \sqrt2$. Sağ: $\alpha = \frac{7}{20}$; burada yörüngenin yalnızca $20$ noktası vardır.
:::

::: check chk:uqe-skew
1. $T$, tek bir noktanın dönüşümü olsun. @thm:uqe-furstenberg ne söyler?
2. İspatta $T$'nin tek türlü ergodik olmasını nerede kullanırız?
3. $(x, y) \mapsto (x + \sqrt2, y + \sqrt3)$ bu türden midir? Tek türlü ergodik midir?
:::
