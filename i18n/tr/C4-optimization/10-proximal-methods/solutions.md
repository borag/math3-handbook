---
title: Çözümler
source: content/C4-optimization/10-proximal-methods/solutions.md
source_hash: "ad5e4dc5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:prox-subgradient
Burada $R = G = \sqrt5$ olduğundan $\alpha_k = 1/\sqrt{k}$ olur. $g_0 = (1, 2)$ olan $x_0 = (2, 1)$ noktasından $x_1 = (1, -1)$ ve $f(x_1) = 3$ buluruz. $x_1$ noktasında alt gradyan $(1, -2)$ ve $\alpha_2 = 0.70711$ olduğundan $x_2 = (0.29289, 0.41421)$ ve $f(x_2) = 1.12132$ olur. $x_2$ noktasında alt gradyan $(1, 2)$ ve $\alpha_3 = 0.57735$ olduğundan $x_3 = (-0.28446, -0.74049)$ ve $f(x_3) = 1.76544$ olur. Değerler $4$, $3$, $1.121$ ve $1.765$'tir: $f$ adım 3'te artar. $x^* = 0$ noktasına olan uzaklıkların kareleri $5$, $2$, $0.2574$ ve $0.6292$'dir, yani uzaklık da adım 3'te artar. @eq:prox-subgradient-one-step içinde, $f(x_{k-1}) - f^* > \alpha_k G^2/2$ olduğunda uzaklık kesin olarak azalır. Adım 1'de $4 > 2.5$, adım 2'de $3 > 1.768$ olur. Adım 3'te $f(x_2) = 1.121$ değeri $\alpha_3 G^2/2 = 1.443$ değerinin altındadır, dolayısıyla eşitsizlik artışa izin verir. $x_2$ noktası $x^*$ noktasına zaten yakındır ve adım onun için fazla uzundur.
:::

::: answer chk:prox-operator
$v = -2$ ve $\lambda = \frac12$ için $f(p) = -p$ ve $\partial f(p) = \{-1\}$ olan bir $p < 0$ noktası deneyin. $(v - p)/\lambda = -1$ koşulu $p = v + \lambda = -1.5$ verir. Bu negatiftir, dolayısıyla $\operatorname{prox}_{\lambda f}(-2) = -1.5$ olur. Test: $(-2 + 1.5)/\frac12 = -1 \in \partial f(-1.5)$. $\lambda = 1$ ile 1-normu için @prop:prox-soft-thresholding, $S_1(1.5, -0.2, -4) = (0.5, 0, -3)$ verir. $\frac12 \lVert x \rVert^2$ için, $A = I$ ve $b = 0$ olan @eq:prox-quadratic, $v/(1 + \lambda) = (0.75, -0.1, -2)$ verir. 1-normu her elemanı $1$ kaydırır ve küçük olanı $0$ yapar; kare ise her elemanı $2$'ye böler.
:::

::: answer chk:prox-moreau
@eq:prox-soft gereğince $\operatorname{prox}_f(3) = 2$ ve $\operatorname{prox}_f(0.5) = 0$ olur. Böylece $M_f(3) = \lvert 2 \rvert + \frac12 (3 - 2)^2 = 2.5$ ve $M_f(0.5) = 0 + \frac12 \cdot 0.25 = 0.125$ bulunur. @eq:prox-envelope-gradient gereğince türevler $3 - 2 = 1$ ve $0.5 - 0 = 0.5$'tir; bu, @eq:prox-huber ile uyuşur. $\lvert x \rvert$ fonksiyonunun eşleniği $[-1, 1]$ kümesinin gösterge fonksiyonudur ve onun proksimal operatörü $[-1, 1]$ üzerine izdüşümdür. Dolayısıyla @eq:prox-moreau-decomposition, $3 = 2 + 1$ ve $0.5 = 0 + 0.5$ olarak okunur. Tek değişkende bir dönüşümün eğimleri $[-1, 1]$ içindeyse dönüşüm genişlemeyendir, $[0, 1]$ içindeyse sıkıca genişlemeyendir. $2x$ dönüşümünün eğimi $2$'dir; ne genişlemeyendir ne de sıkıca genişlemeyendir. $-x$ dönüşümü genişlemeyendir ama eğimi $-1$ olduğundan sıkıca genişlemeyen değildir. $\frac12 x$ dönüşümü sıkıca genişlemeyendir.
:::

::: answer chk:prox-gradient
Burada $A^{\mathsf T} A = \operatorname{diag}(1, 4)$ olduğundan $L = 4$ ve $A^{\mathsf T} b = (3, 4)$ olduğundan $\lambda_{\max} = 4$ olur. @eq:prox-ista içindeki bir adım $x^+ = S_{1/4}\big( x - \frac14 A^{\mathsf T}(Ax - b) \big)$ biçimindedir. $x_0 = 0$ noktasından gradyan adımı $(\frac34, 1)$ verir ve $x_1 = (0.5, 0.75)$ olur. $x_1$ noktasından $A^{\mathsf T}(Ax_1 - b) = (-2.5, -1)$ olur, gradyan adımı $(1.125, 1)$ verir ve $x_2 = (0.875, 0.75)$ bulunur. Problem ayrılabilirdir. İlk eleman $\frac12 (x - 3)^2 + \lvert x \rvert$ ifadesini minimize eder, yani $2$'dir. İkinci eleman $\frac12 (2x - 2)^2 + \lvert x \rvert$ ifadesini minimize eder, yani $4x - 4 + 1 = 0$ ve eleman $0.75$'tir. İkinci elemanda gradyan adımı her $x$ için $x - (4x - 4)/4 = 1$ verir, dolayısıyla tek adımdan sonra kesindir. İlk elemanda adım $x + (3 - x)/4$ verir ve pozitif değerler için $x^+ = \frac34 x + \frac12$ olur. Böylece $x^+ - 2 = \frac34 (x - 2)$ elde edilir.
:::

::: answer chk:prox-fista
$t_0 = 1$ ile $t_1 = (1 + \sqrt5)/2 \approx 1.618$ ve $t_2 = (1 + \sqrt{1 + 4 t_1^2})/2 \approx 2.1935$ olur. Momentum katsayıları $(t_0 - 1)/t_1 = 0$ ve $(t_1 - 1)/t_2 \approx 0.2818$'dir. $A = I$ için $L = 1$ ve $y$ noktasından adım $S_\lambda(y - (y - b)) = S_\lambda(b)$ olur; bu, @prop:prox-soft-thresholding gereğince $x^*$ çözümüdür. Dolayısıyla her $x_0$ için $x_1 = x^*$ olur. $y_0 = x_0$ ve ilk momentum katsayısı $0$ olduğundan $y_1 = x_1 = x^*$ olur. Sonraki her adım $x_{k+1} = S_\lambda(b) = x^*$ verir, yani $x_{k+1} - x_k = 0$ ve $y_{k+1} = x^*$ olur.
:::

::: answer chk:prox-admm
Burada $f(x) = \frac12 (x - 3)^2$ ve $g(z) = \lvert z \rvert$ olur. $x$ adımı $\frac12 (x - 3)^2 + \frac12 (x - z_k + u_k)^2$ ifadesini minimize eder, dolayısıyla $x_{k+1} = (3 + z_k - u_k)/2$ olur. $z$ adımı $z_{k+1} = S_1(x_{k+1} + u_k)$ ve $u_{k+1} = u_k + x_{k+1} - z_{k+1}$ biçimindedir. Adım 1: $x_1 = 1.5$, $z_1 = S_1(1.5) = 0.5$ ve $u_1 = 1$. Adım 2: $x_2 = 1.25$, $z_2 = S_1(2.25) = 1.25$ ve $u_2 = 1$. Adım 3: $x_3 = 1.625$, $z_3 = 1.625$ ve $u_3 = 1$. Adım 2'den itibaren $u_k = 1$ ve $z_k = x_k$ olur, dolayısıyla $x_{k+1} = 1 + x_k/2$ ve $x_{k+1} - 2 = (x_k - 2)/2$ olur: hata her adımda yarıya iner. Limitler $x = z = 2$ ve $y = \rho u = 1$'dir. $\frac12 (x - 3)^2 + \lvert x \rvert$ ifadesinin çözümü @eq:prox-soft gereğince $2$'dir ve $z = 2$ noktasında $1 \in \partial \lvert z \rvert$ olur. $B = -1$ ile $-B^{\mathsf T} y \in \partial g(z)$ koşulu aynı şeyi söyler.
:::

## Alıştırmalar

::: solution exr:prox-abs-values
$\lambda = 1$ ile @eq:prox-soft gereğince değerler $S_1(3) = 2$, $S_1(0.5) = 0$ ve $S_1(-2) = -1$'dir. @eq:prox-characterization ile testler: $3 - 2 = 1 \in \partial \lvert x \rvert (2) = \{1\}$; $0.5 - 0 = 0.5 \in \partial \lvert x \rvert (0) = [-1, 1]$; $-2 - (-1) = -1 \in \partial \lvert x \rvert (-1) = \{-1\}$.
:::

::: solution exr:prox-max-subgradient
İki doğru $x = 1$ noktasında kesişir ve orada ikisi de $1$ olur. Her $x$ için $f(x) \ge 1 + g(x - 1)$ ise $g$ sayısı $1$ noktasında bir alt gradyandır. $x > 1$ için $f(x) = 2x - 1$ ve koşul $2(x - 1) \ge g(x - 1)$ olur, yani $g \le 2$. $x < 1$ için $f(x) = x$ ve koşul $x - 1 \ge g(x - 1)$ olur; $x - 1 < 0$ ile bölmek $g \ge 1$ verir. Böylece $\partial f(1) = [1, 2]$ olur. $0$ yakınında fonksiyon $x$'tir ve türevlenebilirdir, dolayısıyla $\partial f(0) = \{1\}$. $2$ yakınında fonksiyon $2x - 1$'dir, dolayısıyla $\partial f(2) = \{2\}$. Hiçbir alt diferansiyel $0$ içermez, bu yüzden @prop:cvxf-optimality-subgradient gereğince $f$ fonksiyonunun minimum noktası yoktur. Gerçekten de $x \to -\infty$ iken $f(x) = x \to -\infty$ olur.
:::

::: solution exr:prox-ista-identity
$A = I$ ile $L = 1$ olur ve $x_0$ noktasından gradyan adımı $x_0 - (x_0 - b) = b$ olur. Böylece her $x_0$ için $x_1 = S_\lambda(b) = (2, 0, -1)$ bulunur. Lasso, $\sum_i \big( \frac12 (x_i - b_i)^2 + \lambda \lvert x_i \rvert \big)$ ifadesidir ve @prop:prox-soft-thresholding gereğince minimum noktası $\operatorname{prox}_{\lambda \lVert \cdot \rVert_1}(b) = S_\lambda(b)$ olur. Yani tek adım onu çözer. $b = 3$ ve $\lambda = 1$ ile tek değişkenli durumda çözüm $S_1(3) = 2$'dir.
:::

::: solution exr:prox-ball-box
@prop:prox-indicator-projection gereğince operatör izdüşümdür. Kutu, aralıkların çarpımıdır ve gösterge fonksiyonu aralıkların gösterge fonksiyonlarının toplamıdır. @prop:prox-separable gereğince izdüşüm eleman eleman işler: $p_i = \max(l_i, \min(u_i, v_i))$. Yuvar için $\lVert v \rVert \le r$ iken $p = v$, aksi hâlde $p = r v / \lVert v \rVert$ olur. İkinci durumu @eq:prox-characterization ile test edin. $\lVert p \rVert = r$ olan $p$ noktasında $\iota_C$ fonksiyonunun alt diferansiyeli her $t \ge 0$ için $t p$ içerir: $x \in C$ için Cauchy-Schwarz eşitsizliği gereğince $\langle t p, x - p \rangle = t (\langle p, x \rangle - r^2) \le 0$ olur. Burada $(v - p)/\lambda = \frac{1}{\lambda} (\lVert v \rVert / r - 1) p$ ve çarpan pozitiftir, dolayısıyla koşul sağlanır. $\lambda \iota_C$ fonksiyonu her $\lambda > 0$ için $\iota_C$ fonksiyonuna eşittir, çünkü $\lambda \cdot 0 = 0$ ve $\lambda \cdot \infty = \infty$. Dolayısıyla operatör $\lambda$'ya bağlı olamaz.
:::

::: solution exr:prox-quadratic-forms
1. Burada @eq:prox-quadratic içinde $A = \mu I$ ve $b = 0$ olur, dolayısıyla $\operatorname{prox}_{\lambda f}(v) = v / (1 + \lambda \mu)$.
2. Burada $f(x) = \frac12 x^{\mathsf T} A^{\mathsf T} A x - (A^{\mathsf T} b)^{\mathsf T} x + \frac12 \lVert b \rVert^2$ olur. Sabit terim minimum noktasını değiştirmez ve @eq:prox-quadratic, $\operatorname{prox}_{\lambda f}(v) = (I + \lambda A^{\mathsf T} A)^{-1} (v + \lambda A^{\mathsf T} b)$ verir. $I + \lambda A^{\mathsf T} A$ matrisi $v$'ye bağlı değildir. Bu matrisin tek bir Cholesky ayrışımı, sonraki her değeri iki üçgensel çözümle verir; bunların maliyeti $O(n^3)$ yerine $O(n^2)$'dir. Lasso için ADMM bunu kullanır.
3. @eq:prox-characterization gereğince $p$ ancak ve ancak $v - p \in \lambda (\partial \lvert p \rvert + \mu p)$, yani $v - (1 + \lambda \mu) p \in \lambda \partial \lvert p \rvert$ ise operatörün değeridir. $q = (1 + \lambda \mu) p$ olsun. $\partial \lvert p \rvert = \partial \lvert q \rvert$ olduğundan koşul $v - q \in \lambda \partial \lvert q \rvert$ olarak okunur, yani $q = S_\lambda(v)$ ve $p = S_\lambda(v)/(1 + \lambda \mu)$ olur.
:::

::: solution exr:prox-envelope-interval
Kesin dışbükey olan $h(x) = \lvert x \rvert + (x - v)^2/(2\lambda)$ olsun. $x > 0$ için $h'(x) = 1 + (x - v)/\lambda$ ifadesi $x = v - \lambda$ noktasında sıfır olur; bu nokta $v > \lambda$ iken pozitiftir ve orada $h = v - \lambda + \lambda/2 = v - \lambda/2$ olur. $x < 0$ için aynı yolla $v < -\lambda$ iken $x = v + \lambda$ ve $h = -v - \lambda/2$ olur. $\lvert v \rvert \le \lambda$ ise $x > 0$ için $h'(x) = 1 + (x - v)/\lambda > 0$ ve $x < 0$ için $h'(x) = -1 + (x - v)/\lambda < 0$ olur, dolayısıyla minimum noktası $0$, minimum ise $v^2/(2\lambda)$ olur. Bu, @eq:prox-huber eşitliğidir.

@prop:prox-indicator-projection gereğince @eq:prox-envelope içindeki minimum noktası $P_C(v)$'dir ve orada $\iota_C = 0$'dır. Böylece $M_{\lambda \iota_C}(v) = \frac{1}{2\lambda} \lvert v - P_C(v) \rvert^2 = \frac{1}{2\lambda} \operatorname{dist}(v, C)^2$ elde edilir. Bu, $[-1, 1]$ üzerinde $0$, dışında $\frac{1}{2\lambda} (\lvert v \rvert - 1)^2$ olur. @eq:prox-envelope-gradient gereğince türev $(v - P_C(v))/\lambda$ olur, yani $[-1, 1]$ üzerinde $0$, dışında $(v - \operatorname{sign}(v))/\lambda$ olur. $\lambda = 1$ ve $\lvert v \rvert \le 1$ için @eq:prox-huber, $\frac12 v^2 + 0 = \frac12 v^2$ verir. $\lvert v \rvert > 1$ için $\lvert v \rvert - \frac12 + \frac12 (\lvert v \rvert - 1)^2 = \frac12 v^2$ verir. Çift $f = \lvert \cdot \rvert$ ve $f^* = \iota_{[-1, 1]}$ olur. @exr:prox-moreau-paper, $M_f + M_{f^*} = \frac12 \lVert v \rVert^2$ özdeşliğini genel olarak ispatlar.
:::

::: solution exr:prox-lasso-orthonormal
$A^{\mathsf T} A = I$ ise $\lVert Ax - b \rVert^2 = \lVert x \rVert^2 - 2 \langle x, A^{\mathsf T} b \rangle + \lVert b \rVert^2 = \lVert x - A^{\mathsf T} b \rVert^2 + \lVert b \rVert^2 - \lVert A^{\mathsf T} b \rVert^2$ olur. Dolayısıyla lassonun minimum noktası $\operatorname{prox}_{\lambda \lVert \cdot \rVert_1}(A^{\mathsf T} b) = S_\lambda(A^{\mathsf T} b)$ olur. Bunun $j$ numaralı elemanı ancak ve ancak $\lvert a_j^{\mathsf T} b \rvert > \lambda$ ise sıfırdan farklıdır. Yani ancak ve ancak $\lambda \ge \max_j \lvert a_j^{\mathsf T} b \rvert = \lambda_{\max}$ ise $x = 0$ olur ve $\lambda$ azaldıkça $j$ numaralı eleman $\lambda = \lvert a_j^{\mathsf T} b \rvert$ değerinde, en büyüğü önce olmak üzere çözüme girer. @fig:prox-lasso-path içindeki resimde ilk eleman $x_6$'dır; bu, $\lvert a_j^{\mathsf T} b \rvert = \lambda_{\max} = 0.3463747$ olan indekstir. Genel olarak, $A^{\mathsf T}(b - Ax) \in \lambda \partial \lVert x \rVert_1$ optimallik koşulu (@prop:cvxf-optimality-subgradient), $x_j \ne 0$ olmasına ancak $\lvert a_j^{\mathsf T} (b - Ax) \rvert = \lambda$ iken izin verir. Küçük bir $x$ için sol taraf $\lvert a_j^{\mathsf T} b \rvert$ değerine yakındır; $\lambda$, $\lambda_{\max}$ değerine yakınken diğer her $j$ için bu değer $\lambda$'nın altındadır. Sonraki elemanlar $\lvert a_j^{\mathsf T} b \rvert$ sayılarından farklı bir sırayla gelir, çünkü $Ax$ korelasyonları değiştirir.

Genel bir $A$ için: $\frac12 \lVert Ax - b \rVert^2$ fonksiyonu türevlenebilirdir ve $\lambda \lVert x \rVert_1$ sonludur, dolayısıyla @prop:cvxf-subdifferential-rules ve @prop:cvxf-optimality-subgradient gereğince $x$ noktası ancak ve ancak $A^{\mathsf T}(b - Ax) \in \lambda \partial \lVert x \rVert_1$ ise lassoyu çözer. $x = 0$ noktasında $\partial \lVert 0 \rVert_1$ alt diferansiyeli $[-1, 1]^n$ kutusudur. Dolayısıyla $0$ ancak ve ancak $A^{\mathsf T} b$ vektörünün her elemanı $[-\lambda, \lambda]$ içinde ise, yani $\lVert A^{\mathsf T} b \rVert_\infty \le \lambda$ ise bir çözümdür.
:::

::: solution exr:prox-interval-firm
$P(x) = \max(a, \min(b, x))$ olsun. $x \mapsto \min(b, x)$ ve $x \mapsto \max(a, x)$ dönüşümleri azalmayandır ve her biri $x$ ile $y$ arasında en çok $\lvert x - y \rvert$ kadar değişir. Dolayısıyla $x > y$ için bileşke $0 \le P(x) - P(y) \le x - y$ eşitsizliğini sağlar. $P(x) - P(y) \ge 0$ ile çarpın: $(P(x) - P(y))^2 \le (P(x) - P(y))(x - y)$; bu, @eq:prox-firmly eşitsizliğidir. $x < y$ durumu simetriden gelir. @eq:prox-firmly-sum gereğince $I - P$ dönüşümü de sıkıca genişlemeyendir. Eğimleri $[a, b]$ dışında $1$, içinde $0$'dır ve ikisi de $[0, 1]$ içindedir.
:::

::: solution exr:prox-l1-decomposition
@def:cvxf-conjugate gereğince $f^*(y) = \sup_x \sum_i (y_i x_i - \lvert x_i \rvert)$ olur. Her $i$ için $\lvert y_i \rvert \le 1$ ise her terim en çok $0$ olur ve $x = 0$ değeri $0$ verir, yani $f^*(y) = 0$. Bir $i$ için $\lvert y_i \rvert > 1$ ise $x_i = t \operatorname{sign}(y_i)$ alın ve diğer elemanları $0$ yapın: $t (\lvert y_i \rvert - 1)$ değeri $\infty$'a ıraksar. Dolayısıyla $f^*$, $\lVert y \rVert_\infty \le 1$ kutusunun gösterge fonksiyonudur ve onun proksimal operatörü @prop:prox-indicator-projection gereğince izdüşümdür. Eleman eleman @eq:prox-moreau-decomposition, $v_i = S_1(v_i) + \max(-1, \min(1, v_i))$ olarak okunur: $v_i > 1$ için $(v_i - 1) + 1$, $\lvert v_i \rvert \le 1$ için $0 + v_i$ ve $v_i < -1$ için $(v_i + 1) - 1$ olur. Ölçek: $S_\lambda(v) = \lambda S_1(v/\lambda)$, dolayısıyla $v - S_\lambda(v) = \lambda \big( v/\lambda - S_1(v/\lambda) \big)$ olur; bu, $v/\lambda$ vektörünün birim kutuya izdüşümünün $\lambda$ katıdır, yani $v$ vektörünün $\lambda$ yarıçaplı kutuya izdüşümüdür.
:::

::: solution exr:prox-subgradient-rate-proof
$x^*$ bir minimum noktası olsun. @eq:prox-subgradient-one-step eşitsizliği, $\lVert g_{j-1} \rVert \le G$ ile her $j \ge 1$ için geçerlidir:
$$ \lVert x_j - x^* \rVert^2 \le \lVert x_{j-1} - x^* \rVert^2 - 2 \alpha_j \big( f(x_{j-1}) - f^* \big) + \alpha_j^2 G^2 . $$
Bunları $j = 1, \dots, k$ için toplayın. Uzaklıklar teleskopik olarak sadeleşir:
$$ \lVert x_k - x^* \rVert^2 \le \lVert x_0 - x^* \rVert^2 - 2 \sum_{j=1}^k \alpha_j \big( f(x_{j-1}) - f^* \big) + G^2 \sum_{j=1}^k \alpha_j^2 . $$
Sol taraf en az $0$'dır ve $\lVert x_0 - x^* \rVert^2 \le R^2$ olduğundan $2 \sum_j \alpha_j (f(x_{j-1}) - f^*) \le R^2 + G^2 \sum_j \alpha_j^2$ olur. $1 \le j \le k$ için her $f(x_{j-1}) - f^*$ değeri en az $m_k = \min_{0 \le i \le k} f(x_i) - f^*$ kadardır ve $\alpha_j$ pozitiftir, dolayısıyla $2 m_k \sum_j \alpha_j \le R^2 + G^2 \sum_j \alpha_j^2$ olur. @eq:prox-subgradient-rate eşitsizliğini elde etmek için $2 \sum_j \alpha_j$ ile bölün.

Sabit $\alpha_j = R/(G\sqrt{k})$ adımı için pay $R^2 + G^2 k R^2/(G^2 k) = 2R^2$ ve payda $2k R/(G \sqrt{k}) = 2R\sqrt{k}/G$ olur. Oran $RG/\sqrt{k}$ olur. $\alpha_j = R/(G\sqrt{j})$ için pay $R^2 (1 + \sum_{j=1}^k 1/j)$ olur. $j \ge 2$ için $1/j \le \int_{j-1}^j dt/t$ olduğundan $\sum_{j=1}^k 1/j \le 1 + \ln k$ ve pay en çok $R^2 (2 + \ln k)$ olur. Her $1/\sqrt{j}$ değeri en az $1/\sqrt{k}$ olduğundan $\sum_{j=1}^k 1/\sqrt{j} \ge \sqrt{k}$ ve payda en az $2 R \sqrt{k}/G$ olur. Oran en çok $RG (2 + \ln k)/(2\sqrt{k})$ olur.
:::

::: solution exr:prox-firmly-nonexpansive-proof
$x, y \in \mathbb{R}^n$, $p = \operatorname{prox}_{\lambda f}(x)$ ve $q = \operatorname{prox}_{\lambda f}(y)$ olsun. İki nokta da $\operatorname{dom} f$ içindedir, çünkü bir yerde sonlu değerleri olan fonksiyonları minimize ederler. @prop:prox-characterization gereğince $(x - p)/\lambda \in \partial f(p)$ ve $(y - q)/\lambda \in \partial f(q)$ olur. @def:cvxf-subgradient içindeki alt gradyan eşitsizliği şunu verir:
$$ f(q) \ge f(p) + \frac{1}{\lambda} \langle x - p, q - p \rangle , \qquad f(p) \ge f(q) + \frac{1}{\lambda} \langle y - q, p - q \rangle . $$
$f(p)$ ve $f(q)$ değerleri sonludur. İki eşitsizliği toplayın ve $\lambda > 0$ ile çarpın:
$$ 0 \ge \langle x - p, q - p \rangle + \langle y - q, p - q \rangle = - \langle (x - y) - (p - q), p - q \rangle . $$
Dolayısıyla $\langle x - y, p - q \rangle \ge \lVert p - q \rVert^2$ olur; bu, @eq:prox-firmly eşitsizliğidir. Cauchy-Schwarz eşitsizliği gereğince $\lVert p - q \rVert^2 \le \lVert x - y \rVert \lVert p - q \rVert$ olur ve $p \ne q$ iken $\lVert p - q \rVert$ ile bölünce $\lVert p - q \rVert \le \lVert x - y \rVert$ bulunur.
:::

::: solution exr:prox-moreau-smooth-proof
@prop:prox-well-defined gereğince @eq:prox-envelope içindeki minimum her $v$ için vardır, dolayısıyla $M = M_{\lambda f}$ fonksiyonunun değerleri sonludur. $T = \operatorname{prox}_{\lambda f}$ yazın.

*Dışbükeylik.* $\phi(x, v) = f(x) + \frac{1}{2\lambda} \lVert x - v \rVert^2$ fonksiyonu $(x, v)$ çiftine göre dışbükeydir: $f(x)$ dışbükeydir ve $\lVert x - v \rVert^2$, $(x, v)$ vektörünün bir doğrusal dönüşümünün dışbükey bir fonksiyonudur. @prop:cvxf-partial-min gereğince $x$ üzerinden minimumu olan $M$ dışbükeydir.

*Gradyan.* $v, w \in \mathbb{R}^n$, $p = T(v)$, $q = T(w)$, $g = (v - p)/\lambda$ ve $h = (w - q)/\lambda$ olsun. $p$ noktası $M(w)$ tanımında bir adaydır, dolayısıyla şu eşitsizlik geçerlidir:
$$ M(w) \le f(p) + \frac{1}{2\lambda} \lVert (p - v) + (v - w) \rVert^2 = M(v) + \langle g, w - v \rangle + \frac{1}{2\lambda} \lVert w - v \rVert^2 . $$
Aynı yolla, $v$ ve $w$ yer değiştirince $M(v) \le M(w) + \langle h, v - w \rangle + \frac{1}{2\lambda} \lVert w - v \rVert^2$ olur. Böylece şu eşitsizlik elde edilir:
$$ M(w) \ge M(v) + \langle g, w - v \rangle + \langle h - g, w - v \rangle - \frac{1}{2\lambda} \lVert w - v \rVert^2 . $$
@thm:prox-firmly-nonexpansive ve @eq:prox-firmly-sum gereğince $I - T$ dönüşümü sıkıca genişlemeyendir, dolayısıyla $\langle (w - q) - (v - p), w - v \rangle \ge 0$, yani $\langle h - g, w - v \rangle \ge 0$ olur. İkisi birlikte şunu verir:
$$ \big\lvert M(w) - M(v) - \langle g, w - v \rangle \big\rvert \le \frac{1}{2\lambda} \lVert w - v \rVert^2 . $$
Sağ tarafı $\lVert w - v \rVert$ ile bölünce elde edilen ifade $w \to v$ iken $0$'a yakınsar. Dolayısıyla $M$, $v$ noktasında türevlenebilirdir ve $\nabla M(v) = g$ olur; bu, @eq:prox-envelope-gradient ifadesidir.

*Sabit.* $I - T$ genişlemeyen olduğundan $\lVert \nabla M(v) - \nabla M(w) \rVert = \frac{1}{\lambda} \lVert (v - T v) - (w - T w) \rVert \le \frac{1}{\lambda} \lVert v - w \rVert$ olur.

*Minimum noktaları.* $M$ dışbükey ve türevlenebilirdir, dolayısıyla $v$ noktası ancak ve ancak $\nabla M(v) = 0$ ise, yani $T v = v$ ise $M$ fonksiyonunu minimize eder (@prop:cvxf-optimality-subgradient). @prop:prox-fixed-points gereğince bu ancak ve ancak $v$ noktası $f$ fonksiyonunu minimize ediyorsa geçerlidir. Değerler için: $x = v$ seçimi $M(v) \le f(v)$ verir ve $M(v) = f(Tv) + \frac{1}{2\lambda} \lVert Tv - v \rVert^2 \ge f(Tv) \ge \inf f$ olur. Dolayısıyla $\inf M = \inf f$ olur. $f$ fonksiyonunun bir minimum noktası olan $v$ noktasında $Tv = v$ ve $M(v) = f(v) = f^*$ olur.
:::

::: solution exr:prox-gradient-rate-proof
$d_j = x_{j+1} - x_j$ yazın. @eq:prox-basic eşitsizliğini $y = x_j$ ile uygulayın; böylece $y^+ = x_{j+1}$ olur.

*Değerler artmaz.* $x = x_j$ ile iç çarpım sıfırlanır ve $F(x_j) - F(x_{j+1}) \ge \frac{L}{2} \lVert d_j \rVert^2 \ge 0$ olur.

*Hız.* $x = x^*$ ile şu eşitsizlik elde edilir:
$$ F^* - F(x_{j+1}) \ge \frac{L}{2} \lVert d_j \rVert^2 + L \langle d_j, x_j - x^* \rangle = \frac{L}{2} \big( \lVert x_{j+1} - x^* \rVert^2 - \lVert x_j - x^* \rVert^2 \big) , $$
Buradaki eşitlik $\lVert d_j + (x_j - x^*) \rVert^2 = \lVert d_j \rVert^2 + 2 \langle d_j, x_j - x^* \rangle + \lVert x_j - x^* \rVert^2$ özdeşliğinden gelir. Böylece $F(x_{j+1}) - F^* \le \frac{L}{2} ( \lVert x_j - x^* \rVert^2 - \lVert x_{j+1} - x^* \rVert^2 )$ olur. Bunu $j = 0, \dots, k - 1$ üzerinden toplayın. Sağ taraflar teleskopik olarak sadeleşir ve toplamları en çok $\frac{L}{2} \lVert x_0 - x^* \rVert^2$ olur. Sol tarafta, $1 \le j \le k$ için her $F(x_j) - F^*$ değeri en az $F(x_k) - F^*$ kadardır, çünkü değerler artmaz. Dolayısıyla $k (F(x_k) - F^*) \le \frac{L}{2} \lVert x_0 - x^* \rVert^2$ olur; bu, @eq:prox-gradient-rate eşitsizliğidir.

*Kuvvetli dışbükeylik.* Şimdi @eq:prox-basic, sağ tarafta fazladan $\frac{\mu}{2} \lVert x - y \rVert^2$ terimiyle geçerlidir. $x = x^*$ ve $y = x_j$ ile şu eşitsizlik elde edilir:
$$ F^* - F(x_{j+1}) \ge \frac{L}{2} \big( \lVert x_{j+1} - x^* \rVert^2 - \lVert x_j - x^* \rVert^2 \big) + \frac{\mu}{2} \lVert x_j - x^* \rVert^2 . $$
Sol taraf en çok $0$'dır. Dolayısıyla $L \lVert x_{j+1} - x^* \rVert^2 \le (L - \mu) \lVert x_j - x^* \rVert^2$ olur ve böyle $k$ adım, $(1 - \mu/L)^k$ ile sınırı verir.
:::

::: solution exr:prox-moreau-paper
1. $\iota_K^*(y) = \sup_{x \in K} \langle y, x \rangle$ olur. $y \in K^\circ$ ise her terim en çok $0$ olur ve $x = 0$ değeri $0$ verir. Bir $x \in K$ için $\langle y, x \rangle > 0$ ise $t x \in K$ noktaları $\infty$'a ıraksayan değerler verir. Dolayısıyla $\iota_K^* = \iota_{K^\circ}$ olur ve @prop:prox-indicator-projection gereğince @eq:prox-moreau-decomposition, $v = P_K(v) + P_{K^\circ}(v)$ olarak okunur. $p = P_K(v)$ ve $q = v - p = P_{K^\circ}(v)$ olsun. $K$ içindeki $0$ ve $2p$ noktalarıyla, $p$ noktasındaki geniş açı koşulu @eq:cvxs-obtuse, $\langle q, -p \rangle \le 0$ ve $\langle q, p \rangle \le 0$ verir. Dolayısıyla $\langle p, q \rangle = 0$ olur.
2. $p = \operatorname{prox}_f(v)$ ve $q = v - p = \operatorname{prox}_{f^*}(v)$ olsun. @eq:prox-characterization gereğince $q \in \partial f(p)$ olur, dolayısıyla Fenchel-Young eşitsizliği @eq:cvxf-fenchel-young eşitlikle geçerlidir: $f(p) + f^*(q) = \langle p, q \rangle$. Sonra $M_f(v) + M_{f^*}(v) = f(p) + \frac12 \lVert q \rVert^2 + f^*(q) + \frac12 \lVert p \rVert^2 = \frac12 \lVert p + q \rVert^2 = \frac12 \lVert v \rVert^2$ olur. $f^*(q) + \frac12 \lVert v - q \rVert^2 = M_{f^*}(v)$ adımı, $q = \operatorname{prox}_{f^*}(v)$ olmasını kullanır.
3. $K = \{ x : x \ge 0 \}$ için kutup konisi $\{ y : y \le 0 \}$ olur. Ayrışım, eleman eleman $v = \max(v, 0) + \min(v, 0)$ biçimindedir; yani pozitif ve negatif kısım. İki kısım ortogonaldir.
:::

::: solution exr:prox-point-paper
1. Adım, $F = f$, pürüzsüz kısım $0$ ve $L = 1/\lambda_j$ ile @eq:prox-gradient adımıdır, dolayısıyla @eq:prox-basic, $L = 1/\lambda_j$ ile geçerlidir. @exr:prox-gradient-rate-proof içindeki gibi, $x = x_j$ için $f(x_{j+1}) \le f(x_j)$ olduğu görülür ve $x = x^*$ için $\lambda_j (f(x_{j+1}) - f^*) \le \frac12 (\lVert x_j - x^* \rVert^2 - \lVert x_{j+1} - x^* \rVert^2)$ bulunur. Bunu $j < k$ üzerinden toplayın ve $f(x_k) \le f(x_{j+1})$ olduğunu kullanın: $(\sum_{j<k} \lambda_j)(f(x_k) - f^*) \le \frac12 \lVert x_0 - x^* \rVert^2$. Dolayısıyla $\sum_j \lambda_j = \infty$ olduğunda yöntem, adımlar büyük de küçük de olsa yakınsar.
2. $\hat x_{k+1} = \operatorname{prox}_{\lambda_k f}(x_k)$ olsun. $x^*$ minimum noktası operatörün bir sabit noktasıdır (@prop:prox-fixed-points) ve operatör genişlemeyendir (@thm:prox-firmly-nonexpansive). Dolayısıyla $\lVert x_{k+1} - x^* \rVert \le \lVert x_{k+1} - \hat x_{k+1} \rVert + \lVert \hat x_{k+1} - x^* \rVert \le \varepsilon_k + \lVert x_k - x^* \rVert$ olur. Tümevarımla $\lVert x_k - x^* \rVert \le \lVert x_0 - x^* \rVert + \sum_j \varepsilon_j$ bulunur. Rockafellar, yinelemelerin de yakınsadığını ispatlamıştır.
3. Bölüm 9'daki çarpanlar yöntemi. $y$ çarpanında dual fonksiyon üzerindeki bir proksimal adım, genişletilmiş Lagrange fonksiyonunun $x$ üzerinden minimizasyonu ve ardından $y$'nin artığın $\rho$ katı kadar güncellenmesidir. Rockafellar bunu aynı yılın ikinci bir makalesinde işlemiştir.
:::

::: solution exr:prox-lasso-counts
$\lambda = 0.1 \lambda_{\max}$ için ISTA $602$ adım, geri izlemeli ISTA $423$ adım (son $L$ kestirimi $2$'dir), FISTA $139$ adım ve yeniden başlatmalı FISTA $80$ adım ister (`TestLassoCounts`). $0.05 \lambda_{\max}$ için ISTA, FISTA ve yeniden başlatmalı FISTA sayıları $880$, $155$ ve $97$'dir. $0.2 \lambda_{\max}$ için bunlar $193$, $80$ ve $58$'dir. Burada daha büyük bir $\lambda$ bütün yöntemleri hızlandırır. Çözümün yakınında yöntemler, destek üzerindeki $A$ sütunlarının belirlediği bir hızla doğrusal olarak yakınsar. Aynı verilerle yapılan bir hesapta destekler $23$, $25$ ve $20$ elemanlıdır ve $S$ desteği üzerinde $A_S^{\mathsf T} A_S$ matrisinin en küçük özdeğeri $0.030$, $0.028$ ve $0.058$'dir. Dolayısıyla $0.2$ durumu en iyi koşullanmış olandır. $0.05$ durumu, benzer bir koşullanmayla $0.1$ durumundan yavaştır, çünkü yinelemelerin desteği bulması için daha çok adıma ihtiyaç vardır. Yeniden başlatmalı FISTA üç durumda da en hızlısıdır.
:::

::: solution exr:prox-consensus-rho
İki artık da $\rho = 0.1$, $1$ ve $10$ için sırasıyla $413$, $46$ ve $109$ adımdan sonra $10^{-6}$ değerinin altına iner ve $z$'nin limiti, üst üste konan $50$ denklemin en küçük kareler çözümüyle $10^{-12}$ hassasiyetle uyuşur (`TestConsensus`). $\rho = 0.1$ için primal artık, adım 5'ten sona kadar her adımda daha büyük olandır: ceza zayıftır, $x_i$ kopyaları kendi verilerine uyar ve yavaş uzlaşır. $\rho = 10$ için dual artık bu adımların hepsinde daha büyük olandır: kopyalar hemen uzlaşır ama $z$, verinin uyumuna doğru yavaş hareket eder. $\rho = 1$ seçimi ikisini dengede tutar.
:::

::: solution exr:prox-lean-projicc
`Set.coe_projIcc` izdüşümü $\max(a, \min(b, x))$ olarak yazar ve `abs_le` hedefi iki doğrusal sınıra çevirir. Sağ taraftaki mutlak değeri kaldırmak için $x$ ve $y$ sırasına göre ayırın. Sonra `max` ve `min` tanımlarını açın ve her durumu `linarith` ile kapatın.

```lean
import Mathlib

theorem prox_projIcc_nonexpansive (a b : ℝ) (h : a ≤ b) (x y : ℝ) :
    |(Set.projIcc a b h x : ℝ) - Set.projIcc a b h y| ≤ |x - y| := by
  rw [Set.coe_projIcc, Set.coe_projIcc, abs_le]
  rcases le_total x y with hxy | hxy <;>
  [rw [abs_of_nonpos (by linarith)]; rw [abs_of_nonneg (by linarith)]] <;>
  constructor <;> simp only [max_def, min_def] <;> split_ifs <;> linarith
```

Mathlib bu olguyu `Set.abs_projIcc_sub_projIcc` olarak içerir ve `LipschitzWith.projIcc` bunu $1$ sabitiyle bir Lipschitz sınırı olarak ifade eder.
:::
