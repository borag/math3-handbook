---
title: Çözümler
source: content/C4-optimization/02-convex-functions/solutions.md
source_hash: "312eaace"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi kontrol edin

::: answer chk:cvxf-definition
Evet: bu fonksiyon üç afin fonksiyonun maksimumudur ve her afin fonksiyon dışbükeydir. 0 düzeyindeki alt düzey kümesi $\{ (x, y) : x + y \le 0 , \ 2x - y \le 0 \}$ kümesidir, yani düzlemin $2x \le y \le -x$ olan kısmıdır. Bu küme iki yarı düzlemin kesişimidir, dolayısıyla dışbükey bir fonksiyonun her alt düzey kümesi gibi dışbükeydir.
:::

::: answer chk:cvxf-operations
$\lVert x \rVert$ normu dışbükeydir ve $1 - x_1$ afindir, bu yüzden maksimumları @prop:cvxf-supremum gereğince dışbükeydir. $x \mapsto x_1 + x_2$ dönüşümü doğrusaldır ve $t \mapsto t^2$ dışbükeydir, bu yüzden $(x_1 + x_2)^2$ ifadesi @prop:cvxf-operations önermesindeki afin yerine koyma gereğince dışbükeydir. İki dışbükey fonksiyonun toplamı dışbükeydir.
:::

::: answer chk:cvxf-first-order
Hesse matrisinin satırları $(2, 1)$ ve $(1, 2)$'dir, özdeğerleri $1$ ve $3$'tür. Matris pozitif tanımlıdır, bu yüzden $f$ kesin dışbükeydir. $(2x + y - 3, \ x + 2y)$ gradyanı $(2, -1)$ noktasında sıfırdır ve $f(2, -1) = 4 - 2 + 1 - 6 = -3$ minimum değerdir.
:::

::: answer chk:cvxf-strong-smooth
Hesse matrisinin satırları $(4, 2)$ ve $(2, 4)$'tür, özdeğerleri $2$ ve $6$'dır. Böylece $\mu = 2$, $L = 6$ ve $\kappa = 3$ olur. $p = (1, 0)$ noktasında $f(p) = 2$ ve $\nabla f(p) = (4, 2)$'dir. İniş lemması şunu söyler: $f(0, 0) \le 2 + \langle (4, 2), (-1, 0) \rangle + 3 \cdot 1 = 1$. Gerçekten de $f(0, 0) = 0$'dır.
:::

::: answer chk:cvxf-subgradients
$\lvert x \rvert + x^2$ için @prop:cvxf-subdifferential-rules önermesindeki kural 2, $\partial f(0) = [-1, 1] + \{ 0 \} = [-1, 1]$ verir. $\max(x, 2x, 0)$ için üç fonksiyon da $0$ noktasında $0$'dır, bu yüzden kural 3 gereğince $\partial f(0)$, $\{ 1, 2, 0 \}$ kümesinin örtüsüdür, yani $[0, 2]$ aralığıdır. İkisi de $0$'ı içerir, bu yüzden $0$ ikisinin de minimum noktasıdır. İkinci fonksiyon için $x \le 0$ olan her nokta bir minimum noktasıdır.
:::

::: answer chk:cvxf-conjugate
$\lvert x \rvert$ için eşlenik, @sec:cvxf-conjugate kısmındaki madde 5 gereğince $[-1, 1]$ üzerinde $0$, dışında $+\infty$'dur. $-\log x$ için $yx + \log x$ fonksiyonu $y \ge 0$ iken sınırsızdır. $y < 0$ iken maksimumu $x = -1/y$ noktasındadır, bu yüzden $f^*(y) = -1 - \log(-y)$ olur. $x = 2$, $y = -1$ noktasında: $f(2) + f^*(-1) = -\log 2 - 1 \approx -1.693$ değeri $\langle 2, -1 \rangle = -2$ değerinden küçük değildir.
:::

::: answer chk:cvxf-quasiconvex
Hayır. $(1, 0)$ ve $(0, 1)$ noktaları 0 düzeyindeki alt düzey kümesindedir ama orta noktalarında $f = \frac14$ olur. Birinci bölge üzerinde de yarı dışbükey değildir: $(4, \frac14)$ ve $(\frac14, 4)$ noktalarında $f = 1$'dir ve orta noktalarında $f = 2.125^2 > 1$ olur. Orada log-içbükeydir, çünkü $\log f = \log x_1 + \log x_2$ içbükeydir.
:::

## Alıştırmalar

::: solution exr:cvxf-normal-cone
1. $g \in \partial \iota_C(x)$ demek, her $y$ için $\iota_C(y) \ge \langle g, y - x \rangle$ demektir. $y \notin C$ için bu geçerlidir, $y \in C$ için $\langle g, y - x \rangle \le 0$ demektir. Her $y$ için bu $g$'lerin kümesi 0'dan geçen kapalı bir yarı uzaydır, bu yüzden kesişimleri kapalı bir dışbükey konidir.
2. Merkezde $\{ 0 \}$. $(1, \frac12)$ noktasında $\{ (t, 0) : t \ge 0 \}$ ışını. $(1, 1)$ noktasında $\{ (s, t) : s, t \ge 0 \}$ birinci bölgesi.
3. $\{ t x : t \ge 0 \}$ ışını: Cauchy-Schwarz eşitsizliği gereğince, dairedeki her $y$ için ancak ve ancak $g$, $x$'in negatif olmayan bir katı ise $\langle g, y - x \rangle \le 0$ olur.
:::

::: solution exr:cvxf-quasiconvex-line
$\mathbb{R}$ üzerinde dışbükey kümeler aralıklardır. $f$ üç biçimden birine sahipse ve $s < t < u$ ise $f(t) \le \max(f(s), f(u))$ olur, bu yüzden her alt düzey kümesi bir aralıktır. Tersine, $f$ yarı dışbükey olsun ve $c$, $f$'nin $[a, b]$ kapalı aralığındaki bir minimum noktası olsun. $f$, $[a, c]$ üzerinde artmayan olmasaydı, $f(s) < f(t)$ olan $s < t \le c$ bulunurdu. O zaman $s$ ve $c$, $\max(f(s), f(c)) < f(t)$ düzeyindeki alt düzey kümesinde olurdu ama $t$ olmazdı, bu imkânsızdır. Aynı biçimde $f$, $[c, b]$ üzerinde azalmayandır. Şimdi $c_k$, $f$'yi $[-k, k]$ üzerinde minimize etsin. Bir alt dizi $c$'ye yakınsıyorsa, bu $k$'ler için $f$, $[-k, c_k]$ üzerinde artmayan ve $[c_k, k]$ üzerinde azalmayandır. Süreklilik gereğince $f$, $c$'ye kadar azalır ve ondan sonra artar. $c_k \to +\infty$ ise yeterince büyük her $k$ için $f$, $[-k, c_k]$ üzerinde artmayandır, bu yüzden $f$ monotondur. $c_k \to -\infty$ için de aynısı geçerlidir.
:::

::: solution exr:cvxf-monotone-convex
$z_t = x + t(y - x)$ olsun. $s < t$ için $\varphi'(t) - \varphi'(s) = \langle \nabla f(z_t) - \nabla f(z_s), y - x \rangle = \frac{1}{t - s} \langle \nabla f(z_t) - \nabla f(z_s), z_t - z_s \rangle \ge 0$ olur. Böylece $\varphi$ her doğru için dışbükeydir ve $f$ de dışbükeydir: $x, y$ için dışbükeylik eşitsizliği, $\varphi$'nin $0$ ve $1$ noktalarındaki eşitsizliğidir.
:::

::: solution exr:cvxf-logistic
1. $\frac{d}{du} \log(1 + e^{-u}) = -\sigma(-u)$ olduğundan $\nabla \ell(x) = -b \sigma(-u) a$ olur. Yeniden türev almak, $\sigma' = \sigma (1 - \sigma)$ ve $b^2 = 1$ ile $\sigma(-u)(1 - \sigma(-u)) a a^{\mathsf T} = \sigma(u) \sigma(-u) a a^{\mathsf T}$ verir.
2. $p = \sigma(u)$ için $p(1 - p)$ çarpanı $(0, \frac14]$ aralığındadır ve $a a^{\mathsf T}$ matrisinin özdeğerleri $\lVert a \rVert^2$ ve 0'dır. Böylece $0 \preceq \nabla^2 \ell \preceq \frac14 \lVert a \rVert^2 I$ olur ve @prop:cvxf-hessian-bounds, $L = \frac14 \lVert a \rVert^2$ verir. $x = 0$ noktasında sınıra ulaşılır, bu yüzden daha küçük bir $L$ işe yaramaz.
3. $n \ge 2$ için Hesse matrisinin $a$'ya dik yönlerde $0$ özdeğeri vardır. $n = 1$ için $u \to \infty$ iken $\sigma(u) \sigma(-u) \to 0$ olur. İki durumda da hiçbir $\mu > 0$ Hesse matrisini alttan sınırlamaz. Ridge terimiyle $\mu = \lambda$ ve $L = \frac14 \lVert a \rVert^2 + \lambda$ olur.
:::

::: solution exr:cvxf-self-conjugate
$y = x$ ile @eq:cvxf-fenchel-young, $2 f(x) \ge \lVert x \rVert^2$ verir, yani $q = \frac12 \lVert \cdot \rVert^2$ için $f \ge q$ olur. $g \le h$ ise $\langle y, x \rangle - h(x) \le \langle y, x \rangle - g(x)$ olur, bu yüzden $h^* \le g^*$ elde edilir. Dolayısıyla $f = f^* \le q^* = q$ ve $f = q$ olur.
:::

::: solution exr:cvxf-norm-conjugate
1. $\lVert y \rVert_* \le 1$ ise her $x$ için $\langle y, x \rangle \le \lVert x \rVert$ olur, bu yüzden supremum $x = 0$ noktasında $0$'dır. $\lVert y \rVert_* > 1$ ise $\lVert x \rVert \le 1$ ve $\langle y, x \rangle > 1$ olan bir $x$ vardır. O zaman $\langle y, tx \rangle - \lVert tx \rVert \ge t (\langle y, x \rangle - 1) \to \infty$ olur.
2. $\lVert \cdot \rVert_1$ normunun birim yuvarı üzerinde doğrusal bir fonksiyonun maksimumu bir $\pm e_i$ köşesindedir, bu yüzden dual norm $\max_i \lvert y_i \rvert$ olur. Öklid normu için Cauchy-Schwarz eşitsizliği $\langle y, x \rangle \le \lVert y \rVert$ verir ve eşitlik $x = y / \lVert y \rVert$ noktasında sağlanır.
3. $x$'i $r \ge 0$ ve $\lVert u \rVert_1 = 1$ için $r u$ olarak yazın. O zaman $\sup_x (\langle y, x \rangle - \frac12 \lVert x \rVert_1^2) = \sup_{r \ge 0} (r \lVert y \rVert_\infty - \frac12 r^2) = \frac12 \lVert y \rVert_\infty^2$ olur.
:::

::: solution exr:cvxf-subdifferential-sum
$g_i \in \partial f_i(x)$ için @eq:cvxf-subgradient içindeki iki eşitsizliği toplayın. $g \in \partial \phi(Ax + b)$ için $\phi(Ay + b) \ge \phi(Ax + b) + \langle g, A(y - x) \rangle = h(x) + \langle A^{\mathsf T} g, y - x \rangle$ olur. Maksimum $f$ için $g_i \in \partial f_i(x)$ ise $f_i(x) = f(x)$ olduğundan $f(y) \ge f_i(y) \ge f(x) + \langle g_i, y - x \rangle$ olur. İki eşitsizliği $1 - t$ ve $t$ ağırlıklarıyla birleştirin. İki alt diferansiyel de dışbükey olduğundan bu birleşimler örtünün tamamını oluşturur.
:::

::: solution exr:cvxf-linear-fractional
$x \in P$ için $s = 1/(c^{\mathsf T} x + d) > 0$ ve $z = sx$ çifti $Gz = s Gx \le hs$ ve $c^{\mathsf T} z + ds = 1$ koşullarını sağlar, ve $a^{\mathsf T} z + bs$ oranın $x$ noktasındaki değeridir. Tersine, $(z, s)$ olurlu olsun. $s > 0$ ise $x = z / s$ noktası $P$ içindedir ve aynı değeri verir. $s = 0$ ise $Gz \le 0$ ve $c^{\mathsf T} z = 1$ olur, bu yüzden $z \ne 0$ ve her $x \in P$ ile $t \ge 0$ için $x + tz \in P$ olur. Bu, sınırlı bir $P$ için imkânsızdır. Böylece iki problemin değerleri aynıdır.
:::

::: solution exr:cvxf-legendre-compute
1. En büyük hata yaklaşık $5 \cdot 10^{-5}$'tir ve $y = \pm 4$ civarındadır. $yx - f(x)$ ifadesinin maksimum noktası $x^* = \operatorname{sign}(y) \sqrt{\lvert y \rvert}$ ızgaradan en çok $h/2$ uzaktadır, burada $h = 0.01$'dir. Bu yüzden hata en çok $\frac12 f''(x^*) (h/2)^2 = \lvert x^* \rvert h^2 / 4$ olur ve en büyük değerini $\lvert x^* \rvert = 2$ iken alır.
2. Çift eşlenik, $\cos$ fonksiyonunun $[0, 4\pi]$ üzerindeki dışbükey zarfıdır. $[\pi, 3\pi]$ üzerinde $-1$'e eşittir. $[0, \pi]$ üzerinde ise $(0, 1)$ noktasından çıkıp grafiğe $1 - \cos x = x \sin x$ denkleminin $x_0 \approx 2.331$ köküne teğet olan doğrudur, sonra $\cos$ fonksiyonunun kendisidir. İkisi $[x_0, \pi]$ üzerinde, $4\pi - x_0 \approx 10.235$ olmak üzere $[3\pi, 4\pi - x_0]$ üzerinde ve $0$ ile $4\pi$ uçlarında çakışır.
:::

::: solution exr:cvxf-lean-convex
```lean
import Mathlib

theorem convexOn_sq_add_norm :
    ConvexOn ℝ Set.univ (fun x : ℝ => x ^ 2 + ‖x‖) :=
  (Even.convexOn_pow even_two).add convexOn_univ_norm
```

`Even.convexOn_pow`, çift $n$ için $x^n$ fonksiyonunun $\mathbb{R}$ üzerinde dışbükey olduğunu, `convexOn_univ_norm` bir normun dışbükey olduğunu, `ConvexOn.add` ise iki dışbükey fonksiyonun toplamının dışbükey olduğunu söyler.
:::

::: solution exr:cvxf-first-order-proof
1. Kesin eşitsizlik $f(x) > f(z) + \langle \nabla f(z), x - z \rangle$ ve $f(y) > f(z) + \langle \nabla f(z), y - z \rangle$ verir. Ağırlıklı toplam $(1 - t) f(x) + t f(y) > f(z) + \langle \nabla f(z), (1 - t) x + t y - z \rangle = f(z)$ olur.
2. Teoremin 1. maddesi $f(m) \ge f(x) + \frac12 \langle \nabla f(x), y - x \rangle$ verir. $f(m) < \frac12 f(x) + \frac12 f(y)$ ile bu, $f(y) > f(x) + \langle \nabla f(x), y - x \rangle$ sonucunu verir.
3. $x \ne y$ için $y^4 - x^4 - 4x^3 (y - x) = (y - x)^2 (y^2 + 2xy + 3x^2)$ olur ve $y^2 + 2xy + 3x^2 = (y + x)^2 + 2x^2$ ifadesi $x = y = 0$ olmadıkça pozitiftir. Böylece madde 2'nin kesin eşitsizliği sağlanır ve $f''(0) = 0$ olmasına rağmen $x^4$ kesin dışbükeydir. Pozitif tanımlı bir Hesse matrisi kesin dışbükeylik için yeterlidir ama gerekli değildir.
:::

::: solution exr:cvxf-continuity-proof
Adım 1. $x \pm \delta e_i$ köşelerine sahip çapraz politop $S$'nin her noktası köşelerin bir dışbükey bileşimidir, bu yüzden Jensen eşitsizliği gereğince $S$ üzerinde $f \le M$ olur; burada $M$, köşelerdeki en büyük değerdir. $S$, $B(x, \delta / \sqrt{n})$ yuvarını içerir. $2r = \delta / \sqrt{n}$ alın. Adım 2. $\lVert h \rVert < 2r$ için $f(x) \le \frac12 f(x + h) + \frac12 f(x - h)$ olur, bu yüzden $f(x + h) \ge 2 f(x) - M$ elde edilir. Böylece $\lvert f \rvert$, $B(x, 2r)$ üzerinde sınırlıdır ve $f$ orada en çok $2(M - f(x))$ kadar değişir. Adım 3. $w$ noktası $B(x, 2r)$ içindedir ve $\theta = \lVert z - y \rVert / (\lVert z - y \rVert + r)$ ile $z = (1 - \theta) y + \theta w$ olur. Dışbükeylik $f(z) - f(y) \le \theta (f(w) - f(y)) \le \frac{\lVert z - y \rVert}{r} \cdot 2 (M - f(x))$ verir. $y$ ile $z$'yi değiştirmek Lipschitz sınırını verir.
:::

::: solution exr:cvxf-cocoercive-proof
1. $g$, $f$'den doğrusal bir fonksiyon kadar farklıdır, bu yüzden dışbükeydir ve L-pürüzsüzdür, ve $\nabla g(z) = \nabla f(z) - \nabla f(x)$ olur; bu $z = x$ noktasında sıfırdır. @thm:cvxf-first-order gereğince $x$, $g$'yi minimize eder.
2. $g$ için $y$ noktasında @eq:cvxf-sufficient-decrease ile $g(x) \le g\big(y - \frac1L \nabla g(y)\big) \le g(y) - \frac{1}{2L} \lVert \nabla f(y) - \nabla f(x) \rVert^2$ olur. $g(x)$ ve $g(y)$'yi açıp yazın.
3. $x$ ile $y$'nin yerini değiştirmek $f(y) \le f(x) - \langle \nabla f(y), x - y \rangle - \frac{1}{2L} \lVert \nabla f(x) - \nabla f(y) \rVert^2$ verir. İkisinin toplamı @eq:cvxf-cocoercive eşitsizliğidir.
:::

::: solution exr:cvxf-fenchel-history
1. Sabit $y$ için $xy - f(x)$ fonksiyonu kesin içbükeydir ve türevi $y - f'(x)$'tir; bu türev $x = (f')^{-1}(y)$ noktasında sıfırdır. Böylece $g(y) = f^*(y)$ olur. $f'' > 0$ olduğundan $x(y)$ ters fonksiyonu türevlenebilirdir. $g(y) = x(y) y - f(x(y))$ ifadesinin türevi $g'(y) = x(y) + (y - f'(x(y))) x'(y) = x(y)$ verir. Böylece $g' = (f')^{-1}$ olur ve $g$'nin dönüşümü, aynı hesapla ya da @thm:cvxf-biconjugate ile $f$'dir.
2. $L'(v) = mv = p$, yani $v = p/m$ ve $H(p) = pv - \frac12 m v^2 = \frac{p^2}{2m}$ olur; bu kinetik enerjidir.
:::
