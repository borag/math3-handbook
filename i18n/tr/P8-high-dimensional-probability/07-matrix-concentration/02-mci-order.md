---
title: Simetrik matrislerin sıralaması
source: content/P8-high-dimensional-probability/07-matrix-concentration/02-mci-order.md
source_hash: "33c7662f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir matrisin en çok bir başka matris kadar olduğunu söylemek için kuadratik formları karşılaştırırız.

::: definition def:mci-loewner (Loewner sıralaması)
$A$ ve $B$ simetrik $n \times n$ matrisler olsun. $B - A$ [[positive-semidefinite|pozitif yarı tanımlı]] olduğunda, yani her $x \in \mathbb{R}^n$ için $\langle x, Ax \rangle \le \langle x, Bx \rangle$ olduğunda $A \preceq B$ yazarız. Buna **Loewner sıralaması** (Loewner order) denir.
:::

Bu bir kısmi sıralamadır: $A \preceq B$ ve $B \preceq A$ ise $B - A$ matrisinin bütün özdeğerleri $0$'dır ve $A = B$ olur. $n \ge 2$ için bu sıralama tam değildir. @fig:mci-cone, $n = 2$ için $X \succeq 0$ matrislerini ve $0 \preceq X \preceq B$ kümesini gösteriyor.

::: figure fig:mci-cone {fig=p8-mci-cone width=0.85 panels=2}
Satırları $(z + x, y)$ ve $(y, z - x)$ olan simetrik matrisler, $(x, y, z)$ noktaları olarak. (a) Pozitif yarı tanımlı matrislerin $z \ge \sqrt{x^2 + y^2}$ konisi. (b) $0$ ile üstteki nokta olan $B$ matrisi arasındaki parça. Bu parçanın iki konisi kesikli çizilen elipste buluşur.
:::

::: lemma lem:mci-order-rules (Sıralamanın kuralları)
$A$ ve $B$ simetrik $n \times n$ matrisler olsun.

1. $A \preceq B$ ise ve $C$ bir $m \times n$ matris ise $CAC^{\mathsf T} \preceq CBC^{\mathsf T}$ olur.
2. $A \preceq B$ ise her $k$ için $A$'nın $k$-inci en büyük özdeğeri en çok $B$'ninki kadardır.
3. $A$'nın bütün özdeğerlerini içeren bir aralıkta $f \le g$ ise $f(A) \preceq g(A)$ olur.
4. $A \preceq B$ ve $P \succeq 0$ ise $\operatorname{tr}(PA) \le \operatorname{tr}(PB)$ olur.
:::

::: proof
1. $\langle x, C(B - A)C^{\mathsf T} x \rangle = \langle C^{\mathsf T} x, (B - A) C^{\mathsf T} x \rangle \ge 0$.
2. Bu, $B = A + (B - A)$ için @cor:man-weyl ile verilen sonuçtur; burada $\lambda_{\min}(B - A) \ge 0$ olur.
3. $g(A) - f(A)$ matrisinin özdeğerleri $g(\lambda_i) - f(\lambda_i) \ge 0$ sayılarıdır.
4. $D = B - A$ olmak üzere $PD$'nin izi, $P^{1/2} D P^{1/2}$ matrisinin izidir ve bu matris madde 1 gereğince pozitif yarı tanımlıdır.
:::

Kural 3'te iki tarafta da aynı $A$ vardır. Sıradaki kuralda iki matris vardır ama bu kural yalnızca izden söz eder.

::: proposition prop:mci-trace-monotone (Monoton iz fonksiyonları) {lean="none: not in Mathlib"}
$f$, $A$ ve $B$'nin bütün özdeğerlerini içeren bir aralıkta artan olsun. $A \preceq B$ ise $\operatorname{tr} f(A) \le \operatorname{tr} f(B)$ olur.
:::

İspat @exr:mci-trace-monotone alıştırmasındadır. İz olmadan önerme yanlıştır, kare için de yanlıştır.

::: example ex:mci-square (Kare alma sıralamayı korumaz)
$P = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ ve $Q = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ olsun. O zaman $Q - P = \operatorname{diag}(1, 0)$ olur, dolayısıyla $0 \preceq P \preceq Q$ olur. Ama
$$ Q^2 - P^2 = \begin{bmatrix} 5 & 3 \\ 3 & 2 \end{bmatrix} - \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix} = \begin{bmatrix} 3 & 1 \\ 1 & 0 \end{bmatrix} $$
matrisinin determinantı $-1$, özdeğerleri $(3 \pm \sqrt{13})/2$ sayılarıdır. Bunlardan biri $-0.303$'tür.
:::

Bir aralıktaki $f$ fonksiyonu verilsin. Özdeğerleri bu aralıkta olan her boyuttan simetrik matrisler için $A \preceq B$ olması $f(A) \preceq f(B)$ olmasını veriyorsa $f$'ye **operatör monoton fonksiyon** (operator monotone function) denir.

::: theorem thm:mci-log-monotone (Ters ve logaritma)
$A$ pozitif tanımlı ve $A \preceq B$ olsun. O zaman $B$ pozitif tanımlıdır ve şunlar geçerlidir:
$$ B^{-1} \preceq A^{-1} , \qquad \log A \preceq \log B . $$ {#eq:mci-log-monotone}
:::

::: proof
$x \ne 0$ için $\langle x, Bx \rangle \ge \langle x, Ax \rangle > 0$ olur. $C = B^{-1/2}$ ile kural 1 gereğince $D = B^{-1/2} A B^{-1/2}$ matrisi $D \preceq I$ koşulunu sağlar. Dolayısıyla $D$'nin özdeğerleri $(0, 1]$ aralığındadır, $D^{-1} = B^{1/2} A^{-1} B^{1/2}$ matrisinin özdeğerleri en az $1$'dir ve $I \preceq D^{-1}$ olur. Yine $C = B^{-1/2}$ ile kural 1, $B^{-1} \preceq A^{-1}$ verir.

Logaritma, terslerin bir integralidir. Bir $a > 0$ sayısı için şu eşitlik geçerlidir:
$$ \log a = \int_0^\infty \Big( \frac{1}{1 + s} - \frac{1}{a + s} \Big) \, ds , $$ {#eq:mci-log-integral}
çünkü $R$'ye kadar olan integral $\log(1 + R) - \log(a + R) + \log a$ değerindedir. $a$'nın yerine $A$'nın özdeğerleri konunca bu, eleman eleman $\log A = \int_0^\infty \big( (1 + s)^{-1} I - (A + sI)^{-1} \big) \, ds$ olur. Her $s \ge 0$ için $A + sI \preceq B + sI$ olur ve ilk kısım $-(A + sI)^{-1} \preceq -(B + sI)^{-1}$ verir. Dolayısıyla her $x$ için $\langle x, (\log A) x \rangle$ ifadesinin integrandı en çok $\langle x, (\log B) x \rangle$ ifadesininki kadardır.
:::

Başka bir $P$ için çizilen @fig:mci-monotone içinde $P \preceq Q_s$ olur, ama panel (a)'da iki eğri de $0$'ın altına iner. Dolayısıyla üstel fonksiyon operatör monoton değildir. $X \preceq Y$ eşitsizliğinden logaritmalara geçebiliriz, ama üstellere yalnızca iz altında geçebiliriz.

::: figure fig:mci-monotone {fig=p8-mci-monotone width=0.85 panels=2}
$f(Q_s) - f(P)$ matrisinin en küçük özdeğeri, $s$'ye göre; burada $Q_s = P + s \operatorname{diag}(1, \frac1{20})$ ve $P$'nin satırları $(2, 1)$ ve $(1, 1)$'dir. (a) $f(x) = e^x$, düz çizgi, ve $f(x) = x^2$, kesikli çizgi. (b) $f(x) = \log x$, düz çizgi, ve $f(x) = -1/x$, kesikli çizgi.
:::

::: check chk:mci-order
1. Ne $A \preceq B$ ne de $B \preceq A$ olan iki simetrik $2 \times 2$ matris $A$ ve $B$ bulun.
2. $A \preceq B$ olsun. $\operatorname{tr} A^3 \le \operatorname{tr} B^3$ olur mu? $\operatorname{tr} A^2 \le \operatorname{tr} B^2$ olur mu?
3. Hangi simetrik $A$ matrisleri için $A \preceq \lVert A \rVert I$ geçerlidir, hangileri için $I + A \preceq e^A$ geçerlidir?
:::
