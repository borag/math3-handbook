---
title: Golden-Thompson eşitsizliği
source: content/P8-high-dimensional-probability/07-matrix-concentration/03-mci-golden-thompson.md
source_hash: "2d402121"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: theorem thm:mci-golden-thompson (Golden-Thompson eşitsizliği) {lean="none: not in Mathlib"}
$A$ ve $B$ simetrik $n \times n$ matrisler olsun. O zaman
$$ \operatorname{tr} e^{A+B} \le \operatorname{tr}(e^A e^B) . $$ {#eq:mci-golden-thompson}
:::

Buna **Golden-Thompson eşitsizliği** (Golden-Thompson inequality) denir. Değişmeli olan $A$ ve $B$ için bu bir eşitliktir (@exr:mci-commuting). İspat her iki üsteli $q$ eşit parçaya böler. Büyük $q$ için parçalar neredeyse değişmelidir ve $(e^{A/q} e^{B/q})^q$, $e^{A+B}$ matrisine yakındır. Bu yüzden $2q$ çarpanı sıraladığımızda izin azalmadığını göstermek yeter.

::: lemma lem:mci-sorting (Çarpanları sıralama) {lean="none: not in Mathlib"}
$U$ ve $V$ pozitif yarı tanımlı $n \times n$ matrisler ve $k \ge 0$ olmak üzere $q = 2^k$ olsun. O zaman $\operatorname{tr}\big( (UV)^q \big) \le \operatorname{tr}(U^q V^q)$ olur. Ayrıca $\lvert \operatorname{tr} Z^{2q} \rvert \le \operatorname{tr}\big( (ZZ^{\mathsf T})^q \big)$ eşitsizliği her gerçek $n \times n$ matris $Z$ için geçerlidir.
:::

::: proof
$\operatorname{tr}(XY) = \operatorname{tr}(YX)$ eşitliğini ve elemanlar için Cauchy-Schwarz eşitsizliğini, yani $\lvert \operatorname{tr}(XY) \rvert \le \lVert X \rVert_F \lVert Y \rVert_F$ eşitsizliğini kullanırız. Birinci önermeye $a_k$, ikincisine $b_k$ diyelim. $q = 1$ için $a_0$ önermesi bir eşitliktir ve $b_0$ önermesi $\lvert \operatorname{tr}(ZZ) \rvert \le \lVert Z \rVert_F^2$ eşitsizliğidir. $k \ge 1$ olsun ve $a_j$ ile $b_j$, $j < k$ için doğru olsun.

$b_k$ için $W = Z^2$ ve $r = q/2$ koyalım. O zaman $b_{k-1}$ önermesi $\lvert \operatorname{tr} Z^{2q} \rvert = \lvert \operatorname{tr} W^{2r} \rvert \le \operatorname{tr}\big( (WW^{\mathsf T})^r \big)$ verir. $(WW^{\mathsf T})^r = (Z Z Z^{\mathsf T} Z^{\mathsf T})^r$ ifadesinde ilk $Z$ çarpanını sona taşırız. $U = ZZ^{\mathsf T}$ ve $V = Z^{\mathsf T} Z$ ile $a_{k-1}$ önermesi ve Cauchy-Schwarz şunu verir:
$$ \operatorname{tr}\big( (UV)^r \big) \le \operatorname{tr}(U^r V^r) \le \lVert U^r \rVert_F \lVert V^r \rVert_F = \big( \operatorname{tr} U^{q} \big)^{1/2} \big( \operatorname{tr} V^{q} \big)^{1/2} = \operatorname{tr}\big( (ZZ^{\mathsf T})^q \big) , $$
çünkü yine çevrimsel bir taşımayla $\operatorname{tr} V^q = \operatorname{tr} U^q$ olur.

$a_k$ için $Z = UV$ olsun. $b_{k-1}$ gereğince $\operatorname{tr}\big( (UV)^q \big) \le \operatorname{tr}\big( (UV^2U)^{q/2} \big) = \operatorname{tr}\big( (U^2 V^2)^{q/2} \big)$ olur ve $U^2$ ile $V^2$ için $a_{k-1}$ önermesi bunu üstten $\operatorname{tr}(U^q V^q)$ ile sınırlar.
:::

::: proof (@thm:mci-golden-thompson için ispat)
$q = 2^k$, $U = e^{A/q}$ ve $V = e^{B/q}$ olsun. O zaman $U^q = e^A$ ve $V^q = e^B$ olur ve @lem:mci-sorting şunu verir:
$$ \operatorname{tr}\big( (e^{A/q} e^{B/q})^q \big) \le \operatorname{tr}(e^A e^B) . $$
Geriye $(UV)^q \to e^{A+B}$ yakınsamasını $q \to \infty$ iken göstermek kalır. $E = e^{(A+B)/q}$ ve $a = \lVert A \rVert + \lVert B \rVert$ olsun. İki üstel seri, $q^{-2}$ mertebesinden terimler farkıyla $I + (A + B)/q$ ile aynıdır. Bu yüzden $q$'ya bağlı olmayan bir $K$ ile $\lVert E - UV \rVert \le K/q^2$ olur. $E$ ve $UV$ matrislerinin normları en çok $e^{a/q}$ olur. Şimdi çarpanları birbiri ardına değiştirelim:
$$ \lVert E^q - (UV)^q \rVert = \Big\lVert \sum_{j=0}^{q-1} E^j (E - UV) (UV)^{q-1-j} \Big\rVert \le q \, e^a \, \frac{K}{q^2} \to 0 . $$
İz, matrisin sürekli bir fonksiyonudur.
:::

@fig:mci-golden, @ex:mci-two-traces içindeki matrisler için iki tarafı gösterir. Burada $\operatorname{tr}(e^{sA} e^{sB}) = 2 \cosh^2 s$ ve $\operatorname{tr} e^{s(A+B)} = 2 \cosh(\sqrt2 s)$ olur. İki seri $s^3$ terimine kadar aynıdır ve fark $\frac13 s^4$ ile başlar.

::: figure fig:mci-golden {fig=p8-mci-golden width=0.85}
@ex:mci-two-traces içindeki matrisler için $e^{sA} e^{sB}$ matrisinin izi (kesikli çizgi) ve $e^{s(A+B)}$ matrisinin izi (düz çizgi), $s$ değişkenine göre.
:::

::: example ex:mci-three (Üç matris)
$\operatorname{tr} e^{A+B+C} \le \lvert \operatorname{tr}(e^A e^B e^C) \rvert$ eşitsizliği yanlıştır. Şu üç matrisi alalım:
$$ A = s \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix} , \qquad B, C = \frac s2 \begin{bmatrix} -1 & \pm\sqrt3 \\ \pm\sqrt3 & 1 \end{bmatrix} $$
Bunların toplamı $0$ olur, bu yüzden $\operatorname{tr} e^{A+B+C} = 2$ eşitliği her $s$ için geçerlidir. $\sinh s = \sqrt2$ için, yani $s = 1.146$ için, $e^A e^B e^C$ matrisinin izi $0$ olur (@exr:mci-three).
:::

Demek ki @eq:mci-golden-thompson eşitsizliği $N$ toplanana tek adımda uygulanamaz. Her seferinde bir toplananı ayırır.

::: check chk:mci-golden-thompson
1. $\operatorname{tr}(e^A e^B)$, simetrik $A$ ve $B$ için her zaman pozitif midir?
2. $\operatorname{tr}\big( (UV)^2 \big) \le \operatorname{tr}(U^2 V^2)$ eşitsizliğini simetrik $U$ ve $V$ için, $\lVert UV - VU \rVert_F^2$ değerini hesaplayarak gösterin.
3. @lem:mci-sorting için verilen ispatın hangi adımında $q$'nun $2$'nin bir kuvveti olduğu kullanılır?
:::
