---
title: Çözümler
source: content/T8-diophantine-approximation/09-subspace-theorem/solutions.md
source_hash: "d261c95f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dsub-opening
1. $z = 0$ üzerinde çarpım $(x^2 - 2y^2)(x + \sqrt2\,y)$ olur. $(577, -408)$ noktasında $x^2 - 2y^2 = 1$ olduğundan çarpım $577 - 408\sqrt2 = 1/(577 + 408\sqrt2) = 0.000867$ değerindedir. $577 + 408\sqrt2 = 1153.999\ldots$ olduğundan bu, $1/1154$ ile üç basamağa kadar uyuşur.
2. $x = 1$ noktası $\lvert x/10\rvert = 0.1 < 1 = \lvert x\rvert^{-\delta}$ koşulunu sağlar ve $0$ içinde değildir. Çözümler sonlu sayıdadır ama öz alt uzayların içinde değildir.
3. $\alpha$'nın irrasyonel olduğu adım; orada Roth teoremi $\varepsilon = \frac\delta2$ ile uygulanır. $\alpha = -a/b$ sayısı cebirseldir, çünkü katsayılar cebirseldir.
:::

::: answer chk:dsub-approximation
1. $p_i$ tam sayıları $q\alpha_i$ sayılarına en yakın tam sayılardır, bu yüzden $q$ onları belirler. En yakın tam sayı biriciktir, çünkü $\alpha_i$ irrasyoneldir.
2. $1, \sqrt2, \sqrt8$ sayıları bağımlıdır, çünkü $\sqrt8 = 2\sqrt2$. Bütün $q = k(2, -1)$ noktaları $q \cdot \alpha = 0$ verir, bu yüzden sonsuz sayıda $q$, @eq:dsub-linear-form eşitsizliğini sağlar.
3. Her ikisi de $q^{1+\delta}\lVert q\alpha_1\rVert < 1$ eşitsizliğinin sonlu sayıda $q \neq 0$ çözümü olduğunu söyler. Bu, Roth teoremidir.
:::

::: answer chk:dsub-parametric
1. Matrisin satırları $(1, 0, 0)$, $(\sqrt2, -1, 0)$, $(\sqrt3, 0, -1)$, determinantı $1$'dir. Bu yüzden hacim bütün $Q$ için $2^3/1 = 8$ olur.
2. Bir $L_i(x) \neq 0$ değeri, $K$'nin, paydası sınırlı ve eşlenikleri en çok $B\lvert x\rvert$ olan bir elemanıdır. Liouville eşitsizliği büyük $\lvert x\rvert$ için $\lvert L_i(x)\rvert \geq \lvert x\rvert^{-d}$ verir, bu yüzden $a_i \geq -d$.
3. $C_2/4$ sabiti. Burada $C_2 = 4^2 \cdot 2/V_2 = 32/\pi$, bu yüzden $C_2/4 = 8/\pi = 2.546\ldots$.
:::

::: answer chk:dsub-index
1. Burada $\beta = 1$ ve $T_i(J) = j_{1i}/8 - \frac12$. $\lvert T_1(J)\rvert > \frac14$ koşulu $j_{11} \in \{0, 1, 7, 8\}$ demektir ve $T_2$ aynı $J$'leri verir, çünkü $j_{12} = 8 - j_{11}$. Bu yüzden kötü $J$'ler $(0, 8)$, $(1, 7)$, $(7, 1)$ ve $(8, 0)$'dır.
2. $Q_1 \leq Q_h$ olduğundan $\prod_hQ_h^{-\delta r_h/2} \leq Q_1^{-\delta\sum r_h/2}$ olur.
3. $y_{hk}$ değişkenleri $n - 1$ tane $v_{hk}$ vektörünün hepsine aittir. $\lvert u_{hik}\rvert \leq Q_h^{-\delta}$ sınırı, her $k \leq n - 1$ için $\lambda_k(Q_h) \leq Q_h^{-\delta}$ olmasını gerektirir.
:::

::: answer chk:dsub-heights
1. $(1, 2, 0) \times (0, 1, 2) = (4, -2, 1)$ ve bu vektör ilkeldir. Bu yüzden yükseklik $\sqrt{21}$'dir.
2. $\sum c_i = 0$ olduğundan en az bir $i$ için $c_i \geq 0 \geq -\eta/2$ olur.
3. Bütün $j \leq n - 1$ için geçerli olan $\lvert L_i(v_j)\rvert \leq \lambda_jQ^{c_i} \leq Q^{c_i-\delta}$ sınırında.
:::

::: answer chk:dsub-roth-lemma
1. $H = 9$ ve $a = 3$. O hâlde $g_1 = \gcd(9, 4) = 1$ ve $g_2 = \gcd(9, 6) = 3$. $H^{1/2} = 3$ olduğundan hem $b = 1$ ($q = 9$ ile) hem de $b = 2$ ($q = 3$ ile) iyidir.
2. $P$'nin bütün terimleri $X_D$'yi içerebilir. O zaman $X_D = 0$'da $P = 0$ olur ve $G$, $0$ olurdu.
3. Varsayım 4 sağlanmaz: $X_{1a}^{r_1}$'in katsayısı $N_{1a}^{r_1}$'dir, bu yüzden $H(P) \geq H_1^{r_1}$. Adım 1'in koordinatlarında $P = y_1^{r_1}$ olur ve indeksi $r_1/r_1 = 1$'dir.
:::

::: answer chk:dsub-three
1. $\sum c''_i = \sum c_i + \frac\delta2 - \frac\delta2 = 0$. $\Pi_{c''}(Q)$'nun sınırları $i \neq k$ için $Q^{\delta/6}Q^{c_i}$ ve $R = Q^{\delta/2}$ olmak üzere $Q^{\delta/6}Q^{c_k}/R$'dir. Bunlar $K'$'nün sınırlarının $Q^{\delta/6}$ katıdır.
2. $x$ noktası iki bağımsız doğrusal denklemi, $w_1 \cdot x = w_2 \cdot x = 0$ denklemlerini sağlar ve bunların $\mathbb{Q}^3$ içindeki çözümleri bir doğru oluşturur.
3. @lem:dsub-vanishing katsayıları $Q_1$'in bir kuvvetiyle sınırlar ve bunun için bütün $h$ için $Q_1 \leq Q_h$ olması gerekir.
:::

::: answer chk:dsub-general
1. Kümeler $\{1, 2\}$, $\{1, 3\}$, $\{1, 4\}$, $\{2, 3\}$, $\{2, 4\}$, $\{3, 4\}$'tür ve $c_I = c_i + c_j$'dir. Her $c_i$ üç kez geçer, bu yüzden toplam $3\sum c_i = 0$ olur.
2. Böyle bir $I$'nın $p$ elemanı vardır ve $I$, $\{q + 1, \dots, n\}$ değildir, bu yüzden bir $i \leq q$ içerir. O zaman $v_I\wedge v_1\wedge\dots\wedge v_q$ içinde $v_i$ iki kez geçer ve bu çarpım $0$'dır.
3. $\infty$'da maksimum $6$'dır, $2$'de $\max(\frac14, \frac12) = \frac12$'dir, $3$'te $1$'dir ve bütün diğer yerlerde $1$'dir. Bu yüzden $H(x) = 3$.
:::

::: answer chk:dsub-uses
1. $N(5, 4, 3) = 125 + 128 + 108 - 360 = 1$.
2. $e$ sayısı $d = 5$'i böler ve $e \leq 2$'dir. Bu yüzden $e = 1$.
3. $\xi = \frac14 + \frac1{16} + \dots = \frac13$. Bu sayı rasyoneldir, önerme ise $\xi$'nin irrasyonel olduğunu varsayar.
:::

## Alıştırmalar

::: solution exr:dsub-one
$x \neq 0$ için $\lvert x\rvert^{-\delta} \leq 1$'dir, bu yüzden $\lvert\alpha\rvert\lvert x\rvert < 1$ ve $\lvert x\rvert < 1/\lvert\alpha\rvert$ olur. Bunlar sonlu sayıda tam sayıdır. $\alpha = \frac1{10}$ için $x = 1$ tam sayısı bir çözümdür ve $0$ içinde değildir.
:::

::: solution exr:dsub-plane-y
Burada $L_1 = 7 + 4\sqrt3$ ve $L_2 = L_3 = 7 - 4\sqrt3$. $49 - 48 = 1$ olduğundan çarpım $7 - 4\sqrt3 = 0.071796\ldots$ olur ve $7 \cdot 0.071796\ldots = 0.50257\ldots < 1$.
:::

::: solution exr:dsub-height-x2y
İlkel normal $(1, -2, 0)$'dır, bu yüzden @eq:dsub-height gereğince $H = \sqrt5$. Tam sayı noktaları $(2y, y, z) = y\,(2, 1, 0) + z\,(0, 0, 1)$ biçimindedir, bu yüzden bu iki vektör bir tabandır. Vektörel çarpımları $(1, -2, 0)$'dır ve bu, indeksin $1$ olduğunu doğrular.
:::

::: solution exr:dsub-subfield
$y = 0$ üzerinde dört form, her işaret iki kez olmak üzere $x \pm \sqrt3\,z$'dir, bu yüzden $N = (x^2 - 3z^2)^2$. $t_1 = (1, 0, 0)$ ve $t_2 = (0, 0, 1)$ ile $\gamma = \sqrt3$, $e = [K : \mathbb{Q}(\sqrt3)] = 2$, $f = 2$ ve $g = a^2 - 3b^2$ elde ederiz. $(2, 0, 1)$, $(7, 0, 4)$, $(26, 0, 15)$ noktaları $N = 1$ verir.
:::

::: solution exr:dsub-roth-back
$\alpha$ cebirsel ve irrasyonel, $\varepsilon > 0$ ve $q \geq 1$ ile $\lvert\alpha - p/q\rvert < q^{-2-\varepsilon}$ olsun. $x = (q, p)$'yi ve bağımsız $x_1$ ve $\alpha x_1 - x_2$ formlarını alın. Çarpımları $q\lvert q\alpha - p\rvert < q^{-\varepsilon}$ olur. $A = \lvert\alpha\rvert + 1$ ile $\lvert x\rvert \leq Aq$'dur, bu yüzden çarpım $\lvert x\rvert > A^2$ için $A^\varepsilon\lvert x\rvert^{-\varepsilon} < \lvert x\rvert^{-\varepsilon/2}$ ifadesinden küçüktür. $\frac\varepsilon2$ ile uygulanan @thm:dsub-subspace gereğince bu $x$'ler sonlu sayıda doğru üzerindedir ve ötekiler sonlu sayıdadır. Bir doğru üzerindeki, $q > 0$ olan bütün $(q, p)$ noktaları aynı $p/q$ kesrini verir. Bu yüzden sonlu sayıda kesir ortaya çıkar.
:::

::: solution exr:dsub-independent
$\sqrt2$'nin bir $p/q$ yakınsayanı için $\lvert\sqrt2\,q - p\rvert < 1/q$ ve $p < 2q$'dur, bu yüzden $\lvert x\rvert = p$ olur ve şu geçerlidir:
$$ \lvert L_1L_2(q, p)\rvert < q^{-2} < 4\lvert x\rvert^{-2} \leq \lvert x\rvert^{-1} \qquad (\lvert x\rvert \geq 4) . $$
$(q, p)$ noktaları ilkeldir ve herhangi ikisi orantılı değildir. Bir doğru yalnızca iki ilkel nokta içerir, bu yüzden hiçbir sonlu doğru kümesi bunların hepsini içermez.
:::

::: solution exr:dsub-algebraic
$q_k = 10^{k!}$ ve $p_k = q_k\sum_{j\leq k}10^{-j!}$ olsun; $p_k$ bir tam sayıdır. O zaman $0 < q_k\xi - p_k < 2q_k10^{-(k+1)!}$ olur ve $x = (q_k, p_k)$ için $\lvert x\rvert = q_k$'dir. Bu yüzden çarpım $2q_k^210^{-(k+1)!} = 2 \cdot 10^{-(k-1)k!}$ sayısından küçüktür, bu da $k \geq 3$ için $q_k^{-1} = 10^{-k!}$ sayısından küçüktür. $p_k/q_k$ kesirleri artar, bu yüzden noktalar farklı doğrular üzerindedir. Formlar bağımsızdır ve $\xi$ bir Liouville sayısıdır, bu yüzden aşkındır.
:::

::: solution exr:dsub-exceptional
Formların matrisinin determinantı $1$'dir. $x = 0$ üzerinde ve $y = 0$ üzerinde çarpım $0$'dır, bu yüzden bu düzlemlerin her tam sayı noktası bir çözümdür. $xy \neq 0$ olsun. $x + z$ bir tam sayı olduğundan $\lvert x - \sqrt2\,y + z\rvert \geq \lVert\sqrt2\,y\rVert$. $\sqrt2\lvert y\rvert$'ye en yakın $p$ tam sayısı için $\lvert 2y^2 - p^2\rvert \geq 1$ ve $\sqrt2\lvert y\rvert + p < 4\lvert y\rvert$'dir, bu yüzden $\lVert\sqrt2\,y\rVert > 1/(4\lvert y\rvert)$. Bu yüzden çarpım $\lvert x\rvert/4 \geq \frac14$ sayısından büyüktür. Bir çözüm için $\lvert u\rvert^{-1/2} > \frac14$, yani $\lvert u\rvert < 16$ olması gerekir. Bunlar sonlu sayıda noktadır; örneğin $(1, 1, 0)$.
:::

::: solution exr:dsub-two-roots
$41\sqrt2 = 57.98275\ldots$ ve $41\sqrt3 = 71.01408\ldots$'dir, bu yüzden değer $41^{3/2} \cdot 0.017244 \cdot 0.014083 = 0.0637\ldots$ olur. $q = 10864$ için uzaklıklar $0.016141\ldots$ ve $0.00002657\ldots$, değer de $0.4856\ldots$'dır. Sonuç yalnızca listenin sonlu olduğunu söyler. Daha uzun bir liste de daha kısa bir liste de onunla uyuşur, çünkü ispat $q$ için bir sınır vermez.
:::

::: solution exr:dsub-product-two
$v_1, v_2$ minimumlara ulaşan vektörler olsun. Bunlar bağımsız tam sayı vektörleridir, bu yüzden $\lvert\det(v_1, v_2)\rvert \geq 1$. $\lvert L_i(v_j)\rvert \leq \lambda_jQ^{c_i}$ ve $c_1 + c_2 = 0$ olduğundan şu geçerlidir:
$$ \lvert D\rvert \leq \lvert\det(Mv_1, Mv_2)\rvert = \lvert L_1(v_1)L_2(v_2) - L_1(v_2)L_2(v_1)\rvert \leq 2\lambda_1\lambda_2 . $$
@fig:dsub-body içindeki cisim için $Q = 3$'teki norm $\max(\lvert x_1\rvert/3, 3\lvert\sqrt2\,x_1 - x_2\rvert)$'dir. Bu norm $(2, 3)$'te $\frac23$, $(3, 4)$'te $1$'dir. $\lvert x_1\rvert \leq 1$ olan noktaların normu en az $3(\sqrt2 - 1) = 1.24\ldots$'dür, bu yüzden $\lambda_1 = \frac23$ ve $\lambda_2 = 1$. $\frac23$ çarpımı $\frac12$ ile $8/\pi$ arasındadır.
:::

::: solution exr:dsub-dual-body
$M$ matrisinin satırları $(1, 0)$ ve $(\sqrt2, -1)$'dir ve $M^2 = I$'dır. Bu yüzden $M^{-\mathsf T} = M^{\mathsf T}$ ve $L^*_1(y) = y_1 + \sqrt2\,y_2$, $L^*_2(y) = -y_2$ olur. Gerçekten de $L^*_1L_1 + L^*_2L_2 = y_1x_1 + y_2x_2$. $\Pi^\dagger$ cismi $\lvert y_1 + \sqrt2\,y_2\rvert \leq Q^{-1}$, $\lvert y_2\rvert \leq Q$ ile verilir. $Q = 3$'te norm $(-3, 2)$'de $\frac23$, $(-4, 3)$'te $1$'dir ve $\lvert y_2\rvert \leq 1$ olan noktaların normu en az $1.24\ldots$'dür. Bu yüzden $\mu_1 = \frac23$ ve $\mu_2 = 1$. O zaman $\lambda_1\mu_2 = \lambda_2\mu_1 = \frac23$ olur ve bu, $[\frac12, c(2)]$ içindedir.
:::

::: solution exr:dsub-cross-four
$V$, sütunları $v_j$ olan $4 \times 3$ matris olsun. Son satırı olmadan birim matristir ve minörü $1$'dir. İlk satırı olmadan minör $\det\begin{pmatrix}0&1&0\\0&0&1\\1&1&1\end{pmatrix} = 1$'dir ve öteki iki minör de $\pm1$'dir. Vektörel çarpım $v_j$'lere ortogonaldir, bu yüzden $\pm(1, 1, 1, -1)$'dir. Bu vektör ilkeldir, bu yüzden indeks $k = 1$'dir, vektörler bir tabandır ve $H(S) = \lvert(1, 1, 1, -1)\rvert_2 = 2$.
:::

::: solution exr:dsub-dichotomy-lines
$n = 2$ için $S(Q)$ düzlemi $v_1 = (q, p)$'nin doğrusudur. $v_1$ vektörü ilkeldir, bu yüzden $N(Q) = \pm(p, -q)$ ve $H(S(Q)) = \lvert v_1\rvert_2$. Burada $\eta = \frac12$ ve $I = \{i : c_i \geq -\frac14\} = \{1\}$. @exr:dsub-dual-body gereğince $L^*_1(y) = y_1 + \sqrt2\,y_2$'dir ve bunun $0$ dışında tam sayı sıfırı yoktur, bu yüzden $V(I) = 0$. $d = 2$ ile $\gamma = \frac18$ elde ederiz.

$\lambda_1(Q) \leq Q^{-1/2}$ ise $\lvert q\rvert \leq Q^{1/2}$ ve $\lvert\sqrt2\,q - p\rvert \leq Q^{-3/2}$ olur, bu yüzden $q \neq 0$. @exr:dsub-exceptional çözümündeki gibi $\lvert\sqrt2\,q - p\rvert > 1/(4\lvert q\rvert)$. Bu yüzden $Q^{3/2} < 4\lvert q\rvert \leq 4Q^{1/2}$ ve $Q < 4$. Demek ki $\mathcal{Q}$ kümesi sınırlıdır; @thm:dsub-penultimate için verilen ispat da $V(I) = 0$ durumunda bunu gösterir.
:::

::: solution exr:dsub-quadratic
$f(t) = x_2t^2 + x_1t + x_0$, $\beta$'nın ilkel minimal polinomu ve $x = (x_0, x_1, x_2)$ olsun; böylece $H(\beta) = \lvert x\rvert$ ve $x_2 \neq 0$ olur. $\beta'$ öteki kök olsun ve $\lvert\alpha - \beta\rvert \leq \lvert x\rvert^{-3-\delta}$ olduğunu varsayalım. $x_2(\beta + \beta') = -x_1$ eşitliğinden, $A = 2\lvert\alpha\rvert + 2$ olmak üzere $\lvert x_2(\alpha - \beta')\rvert \leq A\lvert x\rvert$ elde ederiz. Bu yüzden şu geçerlidir:
$$ \lvert x_0 + x_1\alpha + x_2\alpha^2\rvert = \lvert x_2(\alpha - \beta)(\alpha - \beta')\rvert \leq A\lvert x\rvert^{-2-\delta} . $$
$q = (x_1, x_2)$ olsun. O zaman $\lvert q\rvert \leq \lvert x\rvert$'tir, bu yüzden büyük $\lvert x\rvert$ için $\lvert q\rvert^{2+\delta/2}\lVert q \cdot (\alpha, \alpha^2)\rVert \leq A\lvert x\rvert^{-\delta/2} < 1$ olur. $1, \alpha, \alpha^2$ sayıları bağımsızdır, çünkü derece en az $3$'tür. $n = 2$ için @cor:dsub-linear-form gereğince (bu sonuç @thm:dsub-three teoremine dayanır) sonlu sayıda $q$ ortaya çıkar. Her $q$, $x_0$'ı $-q \cdot (\alpha, \alpha^2)$'ye en yakın tam sayı olarak verir ve $x$ iki $\beta$ sayısı verir. $\lvert x\rvert$ değeri sınırlı olan $x$'ler sonlu sayıdadır.
:::

::: solution exr:dsub-two-forms
$M$ matrisinin satırları $(1, 0, 0)$, $(\alpha_1, -1, 0)$, $(\alpha_2, 0, -1)$'dir ve $M^2 = I$'dır. Bu yüzden $M^{-\mathsf T} = M^{\mathsf T}$ ve dual formlar $y_0 + \alpha_1y_1 + \alpha_2y_2$, $-y_1$ ve $-y_2$'dir. $y_0 = -x_0$, $y_1 = x_1$, $y_2 = x_2$ ile bunlar, işaretler farkıyla, @cor:dsub-linear-form için verilen ispattaki $\alpha_1x_1 + \alpha_2x_2 - x_0$, $x_1$, $x_2$ formlarıdır.

$\Pi_c(Q)$ için $\lambda_1(Q) \leq Q^{-\delta}$ olsun. @eq:dsub-dual-minima gereğince $\mu_3 \geq 1/(3\lambda_1) \geq Q^\delta/3$. $\det M^{-\mathsf T} = 1$ olduğundan, $\Pi^\dagger$ için @eq:dsub-product $\mu_1\mu_2 \leq 9.93/\mu_3 \leq 30Q^{-\delta}$ verir. Sistemlerin rolleri değiştirilebilir, çünkü dual sistemin duali ilk sistemdir. Bu yüzden $n = 2$ için her iki sonuç da, birbirinin duali olan iki sistem için @thm:dsub-three teoremine dayanır.
:::

::: solution exr:dsub-lacunary
$a_j$ basamağı, ancak ve ancak $j$, $2$'nin bir kuvveti ise $1$'dir. Sonsuz sayıda $1$ vardır ve aralarındaki boşluklar sınırlı değildir. Sonsuz sayıda $1$ içeren ve bir yerden sonra periyodik olan bir dizinin boşlukları sınırlıdır, bu yüzden $\xi$ irrasyoneldir. $k \geq 2$ için $U = a_1\cdots a_{2^k}$ ve $V = 0^{2^{k-1}}$ olsun. $2^k + 1, \dots, 2^{k+1} - 1$ yerlerindeki basamaklar $0$'dır ve $2^k + \frac32 \cdot 2^{k-1} \leq 2^{k+1} - 1$. Bu yüzden basamaklar $UV^{3/2}$ ile başlar; burada $\lvert U\rvert = 2\lvert V\rvert$ ve $\lvert V\rvert \to \infty$. $w = \frac32$ ve $C = 2$ ile @prop:dsub-repetitions, $\xi$'nin aşkın olduğunu gösterir. Bu, ifadesi verilen @thm:dsub-p-adic teoremine dayanır.
:::

::: solution exr:dsub-two-places
Her noktayı $\ell$'nin bir kuvvetiyle çarpın ve koordinatlarının ortak çarpanına bölün; böylece $x \in \mathbb{Z}^3$ ilkel olur ve $H(x) = \lvert x\rvert$ olur. $\ell$'nin kuvveti @eq:dsub-p-adic eşitsizliğinin iki yanını da değiştirmez. $\ell$ ile aralarında asal bir $g$ çarpanı sol yanı $g^3$'e böler ve $H$'yi değiştirmez. Değişiklikler şunlardır:

1. *Cisimler.* $i \leq 3$ ve $v \in \{\infty, \ell\}$ için toplamı $0$ olan $c_{iv}$ üsleri vardır. $\lvert L_{i\ell}(x)\rvert_\ell \leq Q^{c_{i\ell}}$ koşulları $\mathbb{Z}^3$'ün bir $\Lambda(Q)$ alt kafesini tanımlar (bütün $c_{i\ell} \leq 0$ ise; genel olarak $\mathbb{Z}[\frac1\ell]^3$ içinde bir kafes). Eş hacmi $\ell$-adik çarpanların çarpımıdır ve gerçek koşullar bir paralelyüz verir. @eq:dsub-product bu cisim ve kafes için geçerlidir.
2. *İndirgeme.* $\log\lvert L_{iv}(x)\rvert_v/\log\lvert x\rvert$ üsleri kompakt bir kümede bulunur. $\ell$'deki Liouville eşitsizliği, $L_{i\ell}(x) \neq 0$ değerleri için çarpım formülünü kullanır.
3. *Polinom.* Her yerdeki üç form için @eq:dsub-count ile sayın. Siegel lemması değişmez.
4. *Küçük, o hâlde sıfır.* $G$'nin $\mathbb{Z}[\frac1\ell]$ içindeki bir $r \neq 0$ katsayısı için çarpım formülü gereğince $\lvert r\rvert_\infty\lvert r\rvert_\ell \geq 1$ olur. İspat $\lvert r\rvert_\infty\lvert r\rvert_\ell < 1$ olduğunu gösterir.
5. *Yükseklikler ve Roth lemması.* Düzlemler rasyoneldir, bu yüzden @prop:dsub-dichotomy her iki yerdeki dual formları gerektirir ve @thm:dsub-roth-lemma değişmez.
6. *Davenport ve duallik.* Davenport lemması, birinci minimuma ulaşılan yerdeki $c_{kv}$ üssünü değiştirir. Dual cisim, $\infty$'da kutupsal cismi ve $\ell$'de dual kafesi kullanır.
:::

::: solution exr:dsub-one-lean
@exr:dsub-one için verilen ispatın Lean'deki hâli.

```lean
import Mathlib.Analysis.SpecialFunctions.Pow.Real

example (α δ : ℝ) (hα : α ≠ 0) (hδ : 0 < δ) :
    Set.Finite {x : ℤ | x ≠ 0 ∧ |α * x| < |(x : ℝ)| ^ (-δ)} := by
  obtain ⟨N, hN⟩ := exists_nat_gt (1 / |α|)
  apply (Set.finite_Icc (-(N : ℤ)) N).subset
  rintro x ⟨hx0, hx⟩
  have h1 : (1 : ℝ) ≤ |(x : ℝ)| := by
    rw [← Int.cast_abs]; exact_mod_cast Int.one_le_abs hx0
  have h2 : |(x : ℝ)| ^ (-δ) ≤ 1 :=
    Real.rpow_le_one_of_one_le_of_nonpos h1 (by linarith)
  have hpos : 0 < |α| := abs_pos.mpr hα
  have h3 : |(x : ℝ)| < 1 / |α| := by
    rw [lt_div_iff₀ hpos, mul_comm, ← abs_mul]; linarith
  have h4 : ((|x| : ℤ) : ℝ) < (N : ℤ) := by
    rw [Int.cast_abs]; push_cast; linarith
  obtain ⟨h5, h6⟩ := abs_lt.mp (by exact_mod_cast h4 : |x| < (N : ℤ))
  exact ⟨h5.le, h6.le⟩
```
:::
