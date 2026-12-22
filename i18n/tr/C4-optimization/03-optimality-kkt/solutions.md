---
title: Çözümler
source: content/C4-optimization/03-optimality-kkt/solutions.md
source_hash: "eb820d68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kkt-problems
$x + y - 4 \le 0$, $-x \le 0$ ve $-y \le 0$ kısıtlarıyla $-xy$ fonksiyonunu minimize edin. Olurlu küme kapalı bir üçgendir, bu yüzden @prop:kkt-existence gereğince bir minimum noktası vardır; bu nokta $(2, 2)$'dir. $-xy$ amaç fonksiyonunun Hesse matrisinin satırları $(0, -1)$ ve $(-1, 0)$'dır. Bu matris belirsizdir (indefinite), bu yüzden problem bir dışbükey program değildir. İkinci problem, açık birinci bölgede dışbükey olan $-\log x - \log y$ fonksiyonunu afin bir kısıt altında minimize eder. Bu yüzden o küme üzerinde bir dışbükey programdır ve minimum noktası aynıdır.
:::

::: answer chk:kkt-unconstrained
$(3x^2 - 3, \ 2y)$ gradyanı $(1, 0)$ ve $(-1, 0)$ noktalarında sıfırdır. Hesse matrisi, köşegen elemanları $6x$ ve $2$ olan köşegen matristir. $(1, 0)$ noktasında $6$ ve $2$ özdeğerleri pozitiftir, bu yüzden bu nokta bir kesin yerel minimum noktasıdır. $(-1, 0)$ noktasında özdeğerler $-6$ ve $2$'dir, bu yüzden bu nokta bir eyer noktasıdır. Yerel minimum noktası global değildir, çünkü $x \to -\infty$ iken $f(x, 0) \to -\infty$ olur.
:::

::: answer chk:kkt-convex-set
$(2, -1, 0)$ noktasını kutuya kırpmak $(1, 0, 0)$ verir. Orada $\nabla f = (-2, 2, 0)$'dır. Birinci koordinat üst sınırındadır ve $-\partial_1 f = 2 \ge 0$ olur. İkinci koordinat alt sınırındadır ve $-\partial_2 f = -2 \le 0$ olur. Üçüncü koordinat alt sınırındadır ve $-\partial_3 f = 0 \le 0$ olur. Böylece $-\nabla f \in N_C(x)$ olur ve $(1, 0, 0)$ minimum noktasıdır.
:::

::: answer chk:kkt-theorem
Kısıt $g = 2 - x - y \le 0$'dır. Durağanlık koşulu $(2x, 2y) + \lambda (-1, -1) = 0$ olarak yazılır. $\lambda = 0$ için nokta $(0, 0)$'dır ve bu nokta olurlu değildir. Kısıt aktifken $x = y = \lambda / 2$ ve $x + y = 2$ olur, bu yüzden $x = y = 1$ ve $\lambda = 2 \ge 0$ bulunur. Minimum noktası $(1, 1)$'dir.
:::

::: answer chk:kkt-second-order
$(0, 0)$ noktasında durağanlık koşulu $(0, 2) + \nu (0, -c) = 0$ olarak yazılır, bu yüzden $\nu^* = 2/c$ olur. Lagrange fonksiyonunun Hesse matrisi, köşegen elemanları $-2 + 2\nu^* = -2 + 4/c$ ve $2$ olan köşegen matristir. Kısıtın teğet uzayını $(1, 0)$ gerer, bu yüzden indirgenmiş Hesse matrisi $-2 + 4/c$'dir. Bu değer $c < 2$ için pozitiftir ve orijin o zaman bir kesin yerel minimum noktasıdır. Kısıt üzerinde $y = x^2/c$ olur, bu yüzden $f = x^4/c^2 + (2/c - 1) x^2$ bulunur. $c = 2$ için bu $x^4/4$ olur, yani test bir şey söylemese de orijin hâlâ bir kesin minimum noktasıdır. $c > 2$ için orijin bir minimum noktası değildir.
:::

::: answer chk:kkt-convex
$2 < x < 4$ koşulunu sağlayan her $x$, örneğin $x = 3$, bir Slater noktasıdır. $x^* = 2$ noktasında durağanlık koşulu $2 \cdot 2 + \lambda (2 \cdot 2 - 6) = 0$ olarak yazılır, bu yüzden $\lambda^* = 2$ olur. O zaman $x^2 + 1 + 2 (x - 2)(x - 4) = 3x^2 - 12x + 17 = 3 (x - 2)^2 + 5$ olur ve minimum değer $x = 2$ noktasında $5$'tir.
:::

::: answer chk:kkt-worked
Üçgenin $(x, y) \mapsto (y, x)$ simetrisi gereğince $(-1, 3)$ noktasına en yakın nokta $(0, 1)$'dir. Çarpanlar $x \ge 0$ için $3$, $y \ge 0$ için $0$ ve $x + y \le 1$ için $2$'dir. $6$ toplam gücü için üç kanalın üçü de açıktır: $3\nu - 7 = 6$ eşitliğinden $\nu = \frac{13}{3} > 4$ bulunur ve güçler $(\frac{10}{3}, \frac73, \frac13)$'tür.
:::

## Alıştırmalar

::: solution exr:kkt-disc-linear
Durağanlık koşulu $(1, 1) + 2 \lambda (x, y) = 0$ olarak yazılır, bu yüzden $\lambda \ne 0$ olur, kısıt aktiftir ve $x = y = -1/(2\lambda)$ bulunur. O zaman $x^2 + y^2 = 1$ eşitliğinden $x = y = -1/\sqrt2$ ve $\lambda = 1/\sqrt2$ çıkar. $(1, 1)/\sqrt2$ noktası için $\lambda = -1/\sqrt2 < 0$ gerekirdi. Disk kompakttır, bu yüzden bir minimum noktası vardır. LICQ her noktada geçerlidir, bu yüzden minimum noktası bir KKT noktasıdır ve bu nokta $-(1, 1)/\sqrt2$'dir.
:::

::: solution exr:kkt-half-disc-active
$g_1 = x^2 + y^2 - 1$ ve $g_2 = -y$ yazın. $(1, 0)$ noktasında ikisi de aktiftir ve gradyanları $(2, 0)$ ile $(0, -1)$'dir. $(0, 1)$ noktasında yalnızca $g_1$ aktiftir ve gradyanı $(0, 2)$'dir. $(0, 0)$ noktasında yalnızca $g_2$ aktiftir ve gradyanı $(0, -1)$'dir. Her durumda aktif gradyanlar doğrusal bağımsızdır, bu yüzden LICQ geçerlidir.
:::

::: solution exr:kkt-saddle-line
Evet. $y = 0$ doğrusu üzerinde $f = x^2 \ge 0$ olur, bu yüzden $(0, 0)$ hatta bir kesin global minimum noktasıdır. $f$'nin Hesse matrisi, köşegen elemanları $2$ ve $-2$ olan köşegen matristir ve belirsizdir. Ama $\nabla f(0, 0) = 0$ olduğundan $\nu^* = 0$ olur, bu yüzden $H$, $f$'nin Hesse matrisidir ve kritik koni $d_2 = 0$ doğrusudur. Orada $d \ne 0$ için $d^{\mathsf T} H d = 2 d_1^2 > 0$ olur ve @thm:kkt-second-order teoreminin 2. maddesi uygulanır.
:::

::: solution exr:kkt-triangle
$g_1 = -x$, $g_2 = -y$ ve $g_3 = x + y - 1$ ile $\frac12 (x - 2)^2 + \frac12 (y - 1)^2$ fonksiyonunu minimize edin. $(1, 0)$ noktasını deneyin: $g_1$ aktif değildir, bu yüzden $\lambda_1 = 0$ olur ve durağanlık koşulu $(-1, -1) + \lambda_2 (0, -1) + \lambda_3 (1, 1) = 0$ olarak yazılır. Böylece $\lambda_3 = 1$ ve $\lambda_2 = 0$ bulunur. Problem dışbükeydir, bu yüzden $(1, 0)$ minimum noktasıdır. $y \ge 0$ kısıtı sıfır çarpanla aktiftir: nokta, $x + y = 1$ doğrusu üzerine izdüşümdür ve bu izdüşüm köşeye düşer.
:::

::: solution exr:kkt-water-three
Durağanlık koşulu $-1/(\alpha_i + p_i) - \lambda_i + \eta = 0$ ve $\eta = 1/\nu = \frac13$'tür. $i = 1, 2$ için $\alpha_i + p_i = 3$ ve $\lambda_i = 0$ olur. $i = 3$ için $p_3 = 0$ ve $\lambda_3 = \frac13 - \frac14 = \frac1{12} \ge 0$ olur. Güçlerin toplamı $3$'tür ve $\lambda_3 p_3 = 0$'dır. Üçüncü kanal, $\nu > 4$ olduğunda, yani toplam güç $(4 - 1) + (4 - 2) = 5$ değerini aştığında güç alır.
:::

::: solution exr:kkt-price
Köşe noktası $(x_\varepsilon, 1 + \varepsilon)$'dur ve $x_\varepsilon = \sqrt{5 - (1 + \varepsilon)^2}$ olur. Orada $(1, 2) = \lambda_1 (2x_\varepsilon, 2 + 2\varepsilon) + \lambda_2 (0, 1)$ eşitliği $\lambda_1 = 1/(2 x_\varepsilon)$ ve $\lambda_2 = 2 - (1 + \varepsilon)/x_\varepsilon$ verir. İkisi de küçük $\varepsilon$ için pozitiftir. Böylece köşe noktası minimum noktasıdır ve değeri $f(\varepsilon) = -x_\varepsilon - 2 (1 + \varepsilon)$ olur. Türevi $(1 + \varepsilon)/x_\varepsilon - 2$'dir ve $\varepsilon = 0$ için $\frac12 - 2 = -\frac32$ eder.
:::

::: solution exr:kkt-no-multiplier
Yarıçapı $1$ olan iki disk yalnızca orijinde birbirine değer, bu yüzden olurlu küme $\{ (0, 0) \}$'dır ve orijin minimum noktasıdır. Hiçbir noktada iki $g_i$ birden $< 0$ değildir, bu yüzden Slater koşulu bozulur. Orijinde $\nabla g_1 = (-2, 0)$ ve $\nabla g_2 = (2, 0)$'dır ve $(1, 1) + \lambda_1 (-2, 0) + \lambda_2 (2, 0) = 0$ durağanlık koşulu ikinci bileşende bozulur.
:::

::: solution exr:kkt-mfcq-not-licq
$(-1, 0)$, $(0, -1)$ ve $(-1, -1)$ gradyanlarının üçü de $\mathbb{R}^2$ içindedir, bu yüzden bağımlıdırlar ve LICQ bozulur. $d = (1, 1)$ yönü $-1$, $-1$ ve $-2$ iç çarpımlarını verir, bu yüzden MFCQ geçerlidir. Birinci bölge üzerinde $f = x + 2y \ge 0 = f(0, 0)$ olur, bu yüzden orijin minimum noktasıdır. Durağanlık koşulu $(1, 2) = \lambda_1 (1, 0) + \lambda_2 (0, 1) + \lambda_3 (1, 1)$ olarak yazılır. $\lambda \ge 0$ olan çözümleri $0 \le t \le 1$ için $\lambda = (1 - t, 2 - t, t)$'dir. Bu, çarpanlardan oluşan bir doğru parçasıdır.
:::

::: solution exr:kkt-entropy
İki denklemin $\eta$ ve $\beta$ çarpanlarıyla durağanlık koşulu $\log p_i + 1 + \eta + \beta a_i = 0$ olarak yazılır, bu yüzden $p_i = e^{-1 - \eta} e^{-\beta a_i}$ olur ve $\sum_i p_i = 1$ eşitliği $p_i = e^{-\beta a_i} / Z(\beta)$ verir. $m(\beta) = \sum_i a_i p_i$ ortalamasının türevi $-\sum_i (a_i - m(\beta))^2 p_i < 0$'dır, çünkü $a_i$'lerin en az ikisi birbirinden farklıdır. Ortalama, $\beta \to -\infty$ iken $\max a_i$'ye, $\beta \to +\infty$ iken $\min a_i$'ye yakınsar. Bu yüzden $m(\beta) = m$ eşitliğini sağlayan tek bir $\beta$ vardır. Amaç fonksiyonu $p > 0$ üzerinde kesin dışbükeydir ve kısıtlar afindir, bu yüzden bu KKT noktası tek minimum noktasıdır.
:::

::: solution exr:kkt-portfolio-compute
$-w_i \le 0$ kısıtını $\lambda_i$ çarpanıyla yazın. Aktif işaret kısıtı yokken @prop:kkt-markowitz formülü $w \approx (-0.116, 0.483, 0.634)$ verir ve bu olurlu değildir. $w_1 = 0$ aktifken $w = (0, 0.25, 0.75)$ olur ve $\lambda_1 \approx 0.108 \ge 0$ bulunur. Bu yüzden bu nokta minimum noktasıdır ve $\sigma \approx 0.320$ olur. $w_2 = 0$ için $w = (0.125, 0, 0.875)$ olurludur ama $\lambda_2 \approx -0.112 < 0$ olur. $w_3 = 0$ için $w = (-0.75, 1.75, 0)$ olurlu değildir. İki ya da üç aktif işaret kısıtında dört ya da beş kısıt satırı $\mathbb{R}^3$ içinde yer alır, bu yüzden bağımlıdırlar ve sistem her $r$ için tekildir. Tek varlıklı bir portföyün getirisi zaten $0.13$ olamaz.
:::

::: solution exr:kkt-frontier-compute
Açığa satış varken riskler $\sigma^2 = (A r^2 - 2Br + C)/D$ hiperbolü üzerindedir. $w \ge 0$ iken iki sınır, $0.0661$ ile $0.1223$ arasındaki ızgara noktalarında aynıdır. Bunlar, @prop:kkt-markowitz içindeki $w_3$ ve $w_1$ değerlerinin işaret değiştirdiği getirilerdir. Bu aralığın dışında işaret kısıtlı sınır kesin olarak sağda kalır: $0.0661$'in altında 1. ve 2. varlıkları, $0.1223$'ün üstünde 2. ve 3. varlıkları kullanır.
:::

::: solution exr:kkt-lean-fermat
```lean
import Mathlib

theorem deriv_zero_of_isLocalMin (f : ℝ → ℝ) (a : ℝ) (h : IsLocalMin f a) :
    deriv f a = 0 :=
  h.deriv_eq_zero
```

`f`, `a` noktasında türevlenebilirse Mathlib iddiayı Fermat kuralındaki akıl yürütmeyle ispatlar. Değilse `deriv f a` tanım gereği $0$'dır.
:::

::: solution exr:kkt-variational-proof
$t_k \to 0$, $t_k > 0$ ve $d_k \to d$ olmak üzere $x_k = x^* + t_k d_k \in S$ olsun. O zaman $x_k \to x^*$ olur, bu yüzden büyük $k$ için $f(x_k) \ge f(x^*)$ olur. Türevlenebilirlik $f(x_k) - f(x^*) = t_k \langle \nabla f(x^*), d_k \rangle + o(t_k) \ge 0$ verir. $t_k$'ya bölüp $k \to \infty$ alın: $\langle \nabla f(x^*), d \rangle \ge 0$ bulunur.
:::

::: solution exr:kkt-licq-proof
LICQ gereğince $\nabla g_i(x)$ ($i \in \mathcal{A}(x)$) ve $\nabla h_j(x)$ satırları tam ranka sahiptir, bu yüzden $u$ vardır. $d = 0$ ise ispatlanacak bir şey yoktur. $\varepsilon > 0$ olsun ve $v = d + \varepsilon u$ yazın. O zaman $\langle \nabla h_j(x), v \rangle = 0$ olur, bu yüzden @lem:lag-tangent-curves, $h(\gamma(t)) = 0$, $\gamma(0) = x$ ve $\gamma'(0) = v$ koşullarını sağlayan bir $C^1$ eğrisi $\gamma$ verir; $p = 0$ için $\gamma(t) = x + tv$ alın. Aktif $i$ için küçük $t > 0$ değerlerinde $g_i(\gamma(t)) = t \langle \nabla g_i(x), v \rangle + o(t) \le -\varepsilon t + o(t) < 0$ olur ve aktif olmayan $g_i$'ler negatif kalır. Böylece $\gamma(t) \in S$ olur ve $x_k = \gamma(1/k)$ dizisi $v \in T_S(x)$ olduğunu gösterir. $T_S(x)$ kapalı olduğundan $d = \lim_{\varepsilon \to 0} v$ da ona aittir.
:::

::: solution exr:kkt-second-order-proof
$d \in \mathcal{C}(x^*, \lambda^*)$ ve $d \ne 0$ olsun. $E$, $\langle \nabla g_i(x^*), d \rangle = 0$ olan aktif $i$ kümesi olsun. LICQ gereğince $g_i$ ($i \in E$) ve bütün $h_j$ gradyanları bağımsızdır ve $d$ bunların hepsine diktir, bu yüzden @lem:lag-tangent-curves $\gamma$ eğrisini verir. Öbür aktif $g_i$'ler için $\langle \nabla g_i(x^*), d \rangle < 0$ olur, bu yüzden küçük $t > 0$ için $\gamma(t)$ üzerinde negatiftirler. Aktif olmayanlar da öyledir. Böylece $\gamma(t) \in S$ olur. $\lambda^*_i > 0$ ise kritik koninin tanımı gereği $i \in E$ olur, bu yüzden her $i$ için $\lambda^*_i g_i(\gamma(t)) = 0$ olur ve $f(\gamma(t)) = \mathcal{L}(\gamma(t))$ bulunur. $\nabla_x \mathcal{L}(x^*) = 0$ olduğundan Taylor formülü $\mathcal{L}(y) = \mathcal{L}(x^*) + \frac12 (y - x^*)^{\mathsf T} H (y - x^*) + o(\lVert y - x^* \rVert^2)$ verir. $y = \gamma(t)$ ve $(\gamma(t) - x^*)/t \to d$ ile
$$ 0 \le f(\gamma(t)) - f(x^*) = \tfrac12 t^2 d^{\mathsf T} H d + o(t^2) , $$
olur, yani $d^{\mathsf T} H d \ge 0$.
:::

::: solution exr:kkt-slater-equality
Üçlülerin $\mathcal{G}$ kümesi dışbükeydir, çünkü $g$ ve $f$ dışbükeydir ve $Ax - b$ afindir. Bu küme, $t < p^*$ olan $(0, 0, t)$ noktalarıyla kesişmez. @prop:cvxs-disjoint-separation gereğince, $\mathcal{G}$ üzerinde $\langle \lambda, u \rangle + \langle \nu, v \rangle + \mu t \ge \mu p^*$ olacak biçimde bir $(\lambda, \nu, \mu) \ne 0$ vardır. $u$ ve $t$'yi artırmak $\lambda \ge 0$ ve $\mu \ge 0$ olduğunu gösterir. $\mu = 0$ olsun. O zaman her $x$ için $\langle \lambda, g(x) \rangle + \langle \nu, Ax - b \rangle \ge 0$ olur. Slater noktasında bu $\lambda = 0$ verir. O zaman $\langle \nu, Ax - b \rangle$ afin fonksiyonu $\mathbb{R}^n$ üzerinde negatif olmayandır, bu yüzden $A^{\mathsf T} \nu = 0$ olur ve satırların bağımsızlığından $\nu = 0$ çıkar. Bu bir çelişkidir. Demek ki $\mu > 0$'dır. $\mu$'ya bölerek her $x$ için $f(x) + \langle \lambda, g(x) \rangle + \langle \nu, Ax - b \rangle \ge p^*$ elde edin ve @thm:kkt-convex-slater ispatının 4. adımındaki gibi bitirin.
:::

::: solution exr:kkt-karush
1. $\gamma$, $d$ için verilen eğri olsun. O zaman $x_k = \gamma(1/k)$ noktaları $S$ içindedir ve $k(x_k - x^*) \to d$ olur, bu yüzden $d \in T_S(x^*)$ bulunur. @prop:kkt-tangent-linearized ile bu $\mathcal{F}(x^*) = T_S(x^*)$ verir. @thm:kkt-licq ispatının 1, 2, 3 ve 4. adımları, çarpanların tekliği dışında, LICQ'yu yalnızca bu eşitlik yoluyla kullanır.
2. Orijinde $g_1 = -y$ ve $g_2 = y - x^3$ kısıtlarının ikisi de aktiftir ve gradyanları $(0, -1)$ ile $(0, 1)$'dir. Bu yüzden $\mathcal{F}(0) = \{ d : d_2 = 0 \}$ kümesi $(-1, 0)$'ı içerir. Bu hıza sahip bir eğri için küçük $t > 0$ değerlerinde $x < 0$ olur, ama $S$ üzerinde $x^3 \ge y \ge 0$ olduğundan orada $x \ge 0$ olmalıdır.
:::

::: solution exr:kkt-kuhn-tucker
$u_k$ çarpanlarıyla $-F_k(x) \le 0$ ve $s_i$ çarpanlarıyla $-x_i \le 0$ kısıtlarıyla $-g(x)$ fonksiyonunu minimize edin. Durağanlık koşulu $-\nabla g(x) - \sum_k u_k \nabla F_k(x) - s = 0$ olarak yazılır, bu yüzden $s = -\nabla_x \varphi$ olur. $s \ge 0$ işareti $\nabla_x \varphi \le 0$ olur. $s_i x_i = 0$ tamamlayıcı gevşekliği, $\langle x, \nabla_x \varphi \rangle$ toplamının her teriminin sıfır olduğunu söyler. Her terim $\le 0$ olduğundan bu, toplamın $0$ olmasıyla aynıdır. $\nabla_u \varphi = F(x)$ olduğundan geri kalan koşullar $F(x) \ge 0$ olurluluğu, $u \ge 0$ işareti ve yine her terimin tek bir işarete sahip olduğu $\langle u, F(x) \rangle = 0$ tamamlayıcı gevşekliğidir.
:::
