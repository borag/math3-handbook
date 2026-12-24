---
title: Rastgele matrislerin toplamları
source: content/P8-high-dimensional-probability/07-matrix-concentration/01-mci-opening.md
source_hash: "6daffd56"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A_1, \ldots, A_N$ sabit simetrik $n \times n$ matrisler ve $S = \sum_{i \le N} \varepsilon_i A_i$ olsun. $\lVert S \rVert$ ne kadar büyüktür? $n = 1$ için Hoeffding eşitsizliği, $\sigma^2 = \sum_i A_i^2 > 0$ olmak üzere $\mathbb{P}(|S| \ge t) \le 2 e^{-t^2/(2\sigma^2)}$ olduğunu söyler. İspatın iki adımı vardır. Bağımsızlık şunu verir:
$$ \mathbb{E} e^{\lambda S} = \prod_i \mathbb{E} e^{\lambda \varepsilon_i A_i} \le \prod_i e^{\lambda^2 A_i^2/2} , $$
gerisini de Markov eşitsizliği yapar. İkinci adımın matrisler için iyi bir biçimi vardır.

$A = Q \operatorname{diag}(\lambda_1, \ldots, \lambda_n) Q^{\mathsf T}$ simetrik ve $Q$ ortogonal olsun (@thm:spectral-real); $f$ de bütün $\lambda_i$'leri içeren bir aralık üzerinde gerçek bir fonksiyon olsun. Şöyle tanımlarız:
$$ f(A) = Q \operatorname{diag}(f(\lambda_1), \ldots, f(\lambda_n)) Q^{\mathsf T} . $$ {#eq:mci-function}
$p$, her $i$ için $p(\lambda_i) = f(\lambda_i)$ olan bir polinom ise $f(A) = p(A)$ olur, bu yüzden $Q$'nun seçimi önemli değildir. $f = \exp$ için bu, [[matrix-exponential|matris üsteli]]dir (@thm:exp-diagonal). $\log A$ ve $A^{-1}$ için $A$ matrisi [[positive-definite|pozitif tanımlı]] olmalıdır ve o zaman $e^{\log A} = A$ olur. $f(A)$'nın izi $\sum_i f(\lambda_i)$'dir.

::: proposition prop:mci-laplace (Matrisler için üstel yöntem) {lean="none: not in Mathlib"}
$S$ rastgele bir simetrik $n \times n$ matris, $\lambda > 0$ ve $t \in \mathbb{R}$ olsun. O zaman şu geçerlidir:
$$ \mathbb{P}\big( \lambda_{\max}(S) \ge t \big) \le e^{-\lambda t} \, \mathbb{E} \operatorname{tr} e^{\lambda S} . $$ {#eq:mci-laplace}
:::

::: proof
@cor:man-weyl gereğince $\lambda_{\max}$ matrisin sürekli bir fonksiyonudur, bu yüzden $\lambda_{\max}(S)$ bir rastgele değişkendir. $e^{\lambda S}$'nin özdeğerleri pozitiftir ve $e^{\lambda \lambda_{\max}(S)}$ bunlardan biridir. Dolayısıyla $e^{\lambda \lambda_{\max}(S)} \le \operatorname{tr} e^{\lambda S}$ olur. Beklenen değeri alın ve Markov eşitsizliğini kullanın (@thm:markov-inequality).
:::

Norm $\lVert S \rVert = \max(\lambda_{\max}(S), \lambda_{\max}(-S))$ biçimindedir, bu yüzden @eq:mci-laplace eşitsizliğini iki kez kullanmak onu sınırlar. İz en çok bir $n$ çarpanına mal olur, çünkü $\operatorname{tr} e^{\lambda S} \le n e^{\lambda \lambda_{\max}(S)}$ olur. Buna karşılık iz doğrusaldır, bu yüzden beklenen değerle yer değiştirebilir.

Zor olan birinci adımdır, çünkü $e^{a+b} = e^a e^b$ eşitliğini kullanır.

::: example ex:mci-two-traces (İki iz)
$A = \operatorname{diag}(1, -1)$ ve $B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ olsun. Burada $A^2 = B^2 = I$ olur, bu yüzden üstel seri $e^A = (\cosh 1) I + (\sinh 1) A$ eşitliğini verir ve aynısı $B$ için de geçerlidir. $A$, $B$ ve $AB$ matrislerinin hepsinin izi $0$'dır. Dolayısıyla şu elde edilir:
$$ \operatorname{tr}(e^A e^B) = 2 \cosh^2 1 = 4.762 . $$
Ayrıca $AB + BA = 0$ ve $(A + B)^2 = 2I$ olur. Dolayısıyla $e^{A+B} = (\cosh \sqrt2) I + \frac{\sinh \sqrt2}{\sqrt2} (A + B)$ ve $\operatorname{tr} e^{A+B} = 2 \cosh \sqrt2 = 4.356$ olur. $e^A e^B$ çarpımı simetrik bile değildir.
:::

Demek ki $\operatorname{tr} e^{\lambda S}$'nin beklenen değeri bir çarpım değildir. Eşitliğin yerine iki eşitsizlik geçebilir. @sec:mci-golden-thompson kısmı $\operatorname{tr} e^{A+B} \le \operatorname{tr}(e^A e^B)$ eşitsizliğini ispatlar; bu eşitsizlik her seferinde bir toplananı ayırır. @sec:mci-lieb kısmı izin içinde $e^{X_i}$'nin yerine onun beklenen değerini koyar, bunu bütün toplananlar için aynı anda yapar ve bu, doğru varyansı verir.

Bölüm 6'daki gibi bir ağ bunların hiçbirine ihtiyaç duymaz ama bedeli daha büyüktür. $A_i = e_i e_i^{\mathsf T}$ ve $N = n$ için $S$ matrisi köşegendir ve $\lVert S \rVert = 1$ olur. Bir $x$ birim vektörü için $\langle x, Sx \rangle = \sum_i \varepsilon_i x_i^2$ sayısının varyansı $\sum_i x_i^4 \le 1$'dir. $e^{cn}$ nokta üzerinden bir birleşim sınırı $\sqrt n$ mertebesinde bir sınır verir, bu bölümün sınırları ise $\sqrt{\log n}$ verir.

::: check chk:mci-opening
1. $f(x) = x^2$ için $f(A)$'yı @eq:mci-function eşitliğiyle hesaplayın ve onu $AA$ matris çarpımıyla karşılaştırın.
2. @eq:mci-laplace sınırı neden $\lambda < 0$ ile kullanılamaz?
3. Hangi simetrik $S$ matrisleri için $\operatorname{tr} e^S = n e^{\lambda_{\max}(S)}$ olur?
:::
