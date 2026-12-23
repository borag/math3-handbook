---
title: Çözümler
source: content/C4-optimization/04-lagrange-duality/solutions.md
source_hash: "1179dd03"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ldual-function
$x^2 + \lambda (2 - x)$ Lagrange fonksiyonunun $x$ üzerindeki minimumu $x = \lambda / 2$ noktasındadır, bu yüzden $q(\lambda) = 2\lambda - \frac14 \lambda^2$ olur. Bu içbükey fonksiyon $\lambda = 4$ noktasında en büyüktür ve değeri $4$'tür. Bu değer, $x = 2$ noktasında elde edilen $p^* = 4$ değerine eşittir.
:::

::: answer chk:ldual-weak
@eq:ldual-running ve $q$ formülüne göre $q(1.8) = (1 + 16.2 - 3.24)/2.8 = 13.96/2.8 \approx 4.9857$ bulunur. Zayıf dualite $q(1.8) \le p^* \le f(2.1) = 5.41$ eşitsizliğini verir. Bu yüzden $f(2.1)$, $p^*$ değerinin en fazla $5.41 - 4.9857 \approx 0.424$ üstündedir. Aslında $p^* = 5$ ve gerçek uzaklık $0.41$'dir.
:::

::: answer chk:ldual-saddle
Her $x$ için $\sin(x + y)$ ifadesinin $y$ üzerinden supremumu $1$'dir, bu yüzden sağ taraf $1$'dir. Her $y$ için $x$ üzerinden infimum $-1$'dir, bu yüzden sol taraf $-1$'dir. $-1 \le 1$ eşitsizliği kesindir ve $F$ fonksiyonunun eyer noktası yoktur.
:::

::: answer chk:ldual-strong
Yalnızca $x = 0$ olurludur, bu yüzden $p^* = 0$. $\lambda > 0$ için $x + \lambda x^2$ fonksiyonunun minimumu $x = -\frac{1}{2\lambda}$ noktasında $-\frac{1}{4\lambda}$'dır ve $q(0) = -\infty$ olur. Böylece $d^* = \sup_{\lambda > 0} \big( -\frac{1}{4\lambda} \big) = 0 = p^*$ ve boşluk yoktur. Hiçbir $\lambda$ bu supremuma ulaşmaz, bu yüzden dual optimum yoktur. Hiçbir $x$ için $x^2 < 0$ olmadığından Slater koşulu bozulur.
:::

::: answer chk:ldual-sensitivity
Kısıt $x \ge 1 - u$ biçiminde yazılır. $u \le 1$ için minimum $x = 1 - u$ noktasındadır, yani $p^*(u) = (1 - u)^2$; $u \ge 1$ için minimum $x = 0$ noktasında $0$'dır. $u = 0$ için $x = 1$ noktasındaki $2x - \lambda = 0$ KKT koşulu $\lambda^* = 2$ verir ve bu değer $-\frac{d}{du} p^*(0)$'a eşittir. @eq:ldual-sensitivity sınırı $p^*(u) \ge 1 - 2u$ biçimini alır. $u = -1$ için $4 \ge 3$, $u = 2$ için $0 \ge -3$ elde edilir.
:::

::: answer chk:ldual-fenchel
$f(x) = \frac12 x^2$ ve $g(z) = \lvert z - 1 \rvert$ alın. O zaman $f^*(y) = \frac12 y^2$ olur ve $g^*(w) = \sup_z ( wz - \lvert z - 1 \rvert )$ ifadesi $\lvert w \rvert \le 1$ için $w$, aksi hâlde $+\infty$ olur. Dual problem “$\lvert y \rvert \le 1$ kısıtıyla $y - \frac12 y^2$ fonksiyonunu maksimize edin” problemidir ve $y^* = 1$, $d^* = \frac12$ bulunur. Primal fonksiyon $x < 1$ için azalır, $x > 1$ için artar; bu yüzden $x^* = 1$ ve $p^* = \frac12$ olur. @eq:ldual-fenchel-kkt koşulları sağlanır: $1 \in \partial f(1)$ ve $-1 \in \partial g(1) = [-1, 1]$.
:::

::: answer chk:ldual-applications
$y_1 = -1$ ve $y_2 = 1$ iken $\sum_k \lambda_k y_k = 0$ denklemi $\lambda_1 = \lambda_2 = c$ verir ve $\sum_k \lambda_k y_k a_k = 2c$ olur. Dual amaç fonksiyonu $2c - 2c^2$'dir ve $c = \frac12$ noktasında en büyüktür. Böylece $w^* = 1$ ve $\beta^* = y_2 - w^* a_2 = -1$ bulunur. Hiperdüzlem $1$ noktasıdır, şerit $[0, 2]$ aralığıdır ve genişliği $2 / \lvert w^* \rvert = 2$'dir. İki değer de $\frac12$'dir.
:::

## Alıştırmalar

::: solution exr:ldual-one-constraint
$\lambda = 0$ için $x$'in infimumu $-\infty$'dur. $\lambda > 0$ için $x + \lambda (x^2 - 1)$ fonksiyonunun minimumu $x = -\frac{1}{2\lambda}$ noktasındadır, bu yüzden $q(\lambda) = -\frac{1}{4\lambda} - \lambda$ olur. Türevi $\frac{1}{4\lambda^2} - 1$, $\lambda = \frac12$ noktasında sıfırdır ve $d^* = q(\frac12) = -1$ bulunur. Minimum noktası $x = -1$'dir, yani $p^* = -1 = d^*$.
:::

::: solution exr:ldual-weak-disc
$\lambda > 0$ için $x + y + \lambda (x^2 + y^2 - 2)$ fonksiyonunun minimumu $x = y = -\frac{1}{2\lambda}$ noktasındadır, bu yüzden $q(\lambda) = -\frac{1}{2\lambda} - 2\lambda$ olur. Maksimum $\lambda^* = \frac12$ noktasındadır ve $d^* = -2$ bulunur. $(-1, -1)$ noktası olurludur ve $f = -2$ değerini verir; bu yüzden $-2 = d^* \le p^* \le -2$ ve boşluk $0$'dır.
:::

::: solution exr:ldual-lp-inequality
Lagrange fonksiyonu $\langle c, x \rangle + \langle \lambda, Ax - b \rangle = \langle c + A^{\mathsf T} \lambda, x \rangle - \langle b, \lambda \rangle$ biçimindedir. $x$'in doğrusal bir fonksiyonu ancak sıfır olduğunda alttan sınırlıdır; bu yüzden $A^{\mathsf T} \lambda + c = 0$ iken $q(\lambda) = -\langle b, \lambda \rangle$, aksi hâlde $-\infty$ olur. Bir minimizasyon olarak dual problem, “$A^{\mathsf T} \lambda + c = 0$ ve $-\lambda \le 0$ kısıtlarıyla $\langle b, \lambda \rangle$ fonksiyonunu minimize edin” problemidir. $\nu$ ve $\mu \ge 0$ çarpanlarıyla Lagrange fonksiyonu $\langle b + A \nu - \mu, \lambda \rangle + \langle c, \nu \rangle$ olur. Bu fonksiyon $\lambda$ bakımından ancak $\mu = b + A\nu$ iken alttan sınırlıdır ve $\mu \ge 0$ koşulu $A\nu \ge -b$ demektir. Böylece ikinci dual, “$A\nu \ge -b$ kısıtıyla $\langle c, \nu \rangle$ fonksiyonunu maksimize edin” problemidir. $x = -\nu$ ile bu, “$Ax \le b$ kısıtıyla $-\langle c, x \rangle$ fonksiyonunu maksimize edin” problemi olur; yani amaç fonksiyonunun işareti değişmiş ilk problemdir.
:::

::: solution exr:ldual-least-norm
$q(\nu) = -\frac14 \lVert A^{\mathsf T} \nu \rVert^2 - \langle b, \nu \rangle$ fonksiyonunun gradyanı $-\frac12 A A^{\mathsf T} \nu - b$'dir. Satırlar bağımsız olduğundan $A A^{\mathsf T}$ matrisi tersinirdir; bu yüzden gradyan $\nu^* = -2 (A A^{\mathsf T})^{-1} b$ noktasında sıfırdır ve bu nokta içbükey $q$ fonksiyonunun maksimum noktasıdır. Lagrange fonksiyonunun minimum noktası $x = -\frac12 A^{\mathsf T} \nu^* = A^{\mathsf T} (A A^{\mathsf T})^{-1} b$'dir ve $Ax^* = b$ sağlanır. Son olarak $d^* = -\langle b, (AA^{\mathsf T})^{-1} b \rangle + 2 \langle b, (AA^{\mathsf T})^{-1} b \rangle = \langle b, (AA^{\mathsf T})^{-1} b \rangle = \lVert x^* \rVert^2$ olur.
:::

::: solution exr:ldual-partition-ones
$(\sum_i x_i)^2 = \sum_i x_i^2 + \sum_{i \ne j} x_i x_j = n + \langle x, Wx \rangle$ açılımını yazın. $n = 3$ için üç işaretin toplamı tek sayıdır, bu yüzden $p^* = 1 - 3 = -2$ olur. $n = 4$ için toplam $0$ olabilir, bu yüzden $p^* = -4$ olur. $J - I$ matrisinin özdeğerleri $n - 1$ ve $-1$'dir, bu yüzden sınır $-n$'dir. $\nu = \mathbf 1$ noktası dual olurludur, çünkü $W + I = J$ pozitif yarı tanımlıdır, ve değeri $-n$'dir. İndisler permüte edildiğinde dual problem değişmez. Bu yüzden dual olurlu bir $\nu$'nun permüte edilmiş kopyalarının ortalaması da dual olurludur ve içbükeylik gereği değeri en az o kadar büyüktür. Bu ortalama $t \mathbf 1$ biçimindedir ve $J + (t - 1) I \succeq 0$ koşulu $t \ge 1$ ister; bu yüzden değeri $-nt$, en fazla $-n$'dir. Dolayısıyla $d^* = -n$. $n = 3$ için boşluk $1$'dir. $n = 4$ için boşluk yoktur. Genel olarak boşluk, $n$ tek iken $1$, $n$ çift iken $0$'dır.
:::

::: solution exr:ldual-game
Satır minimumları $-1$ ve $-2$'dir, bu yüzden $\max_i \min_j A_{ij} = -1$. Sütun maksimumları $3$ ve $1$'dir, bu yüzden $\min_j \max_i A_{ij} = 1$. Bunlar farklıdır; yani saf stratejilerle eyer noktası yoktur. Satır oyuncusu satırları $(s, 1 - s)$ ağırlıklarıyla oynarsa iki sütun $5s - 2$ ve $1 - 2s$ verir. Bunlar $s = \frac37$ için eşittir ve ikisi de $\frac17$'dir. Sütun oyuncusu $(r, 1 - r)$ oynarsa satırlar $4r - 1$ ve $1 - 3r$ verir; bunlar $r = \frac27$ için eşittir ve değer $\frac17$'dir. Her oyuncu $\frac17$'yi güvenceye alır; bu yüzden oyunun değeri budur ve $(\frac37, \frac47)$ ile $(\frac27, \frac57)$ stratejileri optimaldir.
:::

::: solution exr:ldual-five-points
Destek vektörlerini diğer sınıfa en yakın noktalar olan $(1, 0)$, $(0, 1)$ ve $(2, 2)$ olarak tahmin edin. $\lambda_1 = \lambda_5 = 0$ iken denklem $\lambda_4 = \lambda_2 + \lambda_3$ verir ve $w = (\lambda_2 + 2\lambda_3, \ 2\lambda_2 + \lambda_3)$ olur. $2(\lambda_2 + \lambda_3) - \frac12 \lVert w \rVert^2$ dual amaç fonksiyonunun gradyanı $(2 - 5\lambda_2 - 4\lambda_3, \ 2 - 4\lambda_2 - 5\lambda_3)$'tür ve $\lambda_2 = \lambda_3 = \frac29$ için sıfırdır. Böylece $\lambda = (0, \frac29, \frac29, \frac49, 0)$, $w^* = (\frac23, \frac23)$ ve $\beta^* = 1 - \langle w^*, (2, 2) \rangle = -\frac53$ bulunur. Genişlik $2 / \lVert w^* \rVert = 3 / \sqrt2 \approx 2.12$'dir. $y_k (\langle w^*, a_k \rangle + \beta^*)$ değerleri $\frac53, 1, 1, 1, \frac73$'tür ve hepsi en az $1$'dir. Bu yüzden $(w^*, \beta^*)$ olurludur ve değeri $\frac49$'dur; bu, dual değere eşittir ve tahmin doğrudur.
:::

::: solution exr:ldual-die
1. Lagrange fonksiyonu $\sum_k p_k \log p_k - \langle \theta, \sum_k p_k f_k - m \rangle + \nu (\sum_k p_k - 1)$'dir. $p_k$'ye göre türevi $\log p_k + 1 - \langle \theta, f_k \rangle + \nu$'dür ve $p_k = e^{\langle \theta, f_k \rangle - 1 - \nu}$ için sıfırdır. Burada $p_k$ içeren terimlerin toplamı $-p_k$ olur, bu yüzden infimum $\langle \theta, m \rangle - e^{-1-\nu} Z(\theta) - \nu$'dür. $\nu$'ye göre türevi $e^{-1-\nu} Z(\theta) = 1$ iken, yani $\nu = \log Z(\theta) - 1$ iken sıfırdır ve oradaki değer $\langle \theta, m \rangle - \log Z(\theta)$'dır.
2. $\theta = 0$ için $p_0$ dağılımı düzgündür ve ortalaması $3.5$'tir, bu yüzden $\nabla \phi(0) = 0$ ve @prop:ldual-max-entropy gereğince $\theta^* = 0$ olur.
3. $r = e^{\theta}$ ile $p_\theta(k) = r^k / \sum_l r^l$ olur ve $4.5$ ortalaması $\sum_k (k - 4.5) r^k = 0$ demektir. Sol taraf $r = 1$ için $-6$, $r = 2$ için $75$'tir. $\phi$ fonksiyonu $\theta$ bakımından kesin dışbükey olduğundan sol tarafın $r > 0$ için tek bir kökü vardır. İkiye bölme yöntemi $r \approx 1.4493$ verir.
:::

::: solution exr:ldual-diet-range
$\varepsilon \le \frac12$ için ilk iki gereksinimin köşesi $(1 + \varepsilon, 2 - \varepsilon)$ noktasıdır; orada $x + 3y = 7 - 2\varepsilon \ge 6$ ve maliyet $7 + \varepsilon$'dur, $(1, 1, 0)$ dual noktası da aynı değere sahiptir. $\frac12 \le \varepsilon \le 8$ için birinci ve üçüncü gereksinimler aktiftir: $2x + y = 4 + \varepsilon$ ve $x + 3y = 6$ denklemleri $((6 + 3\varepsilon)/5, (8 - \varepsilon)/5)$ verir. Burada $x + y = (14 + 2\varepsilon)/5 \ge 3$ ve $y \ge 0$ sağlanır. Maliyet $(34 + 7\varepsilon)/5$'tir ve $(\frac75, 0, \frac15)$ dual noktası olurludur, aynı değere sahiptir. $\varepsilon \ge 8$ için $((4 + \varepsilon)/2, 0)$ noktası $6 + \frac32 \varepsilon$ maliyetiyle optimaldir ve dual nokta $(\frac32, 0, 0)$'dır. $N_1$'in fiyatı $1$'den $\frac75$'e, oradan $\frac32$'ye yükselir; bu yüzden maliyet, @prop:ldual-value-convex ifadesinin söylediği gibi $\varepsilon$'un dışbükey bir fonksiyonudur.
:::

::: solution exr:ldual-lasso-scalar
$x > 0$ için türev $x - b + \tau$, $x < 0$ için $x - b - \tau$'dur. Böylece $b > \tau$ ise $x^* = b - \tau$, $b < -\tau$ ise $x^* = b + \tau$ ve $\lvert b \rvert \le \tau$ ise $x^* = 0$ olur. Dual problem, $\lvert y \rvert \le \tau$ üzerinde $by - \frac12 y^2$ fonksiyonunu maksimize eder; bu yüzden $y^*$, $b$'nin $[-\tau, \tau]$ aralığına kırpılmış hâlidir. Üç durumda $y^* = \tau$, $-\tau$ ve $b$ olur ve her seferinde $y^* = b - x^*$ sağlanır.
:::

::: solution exr:ldual-svm-compute
Program, üç destek vektörünün indislerinde $1.0204$, $0.8242$ ve $0.1962$ çarpanlarını, başka yerlerde $0$ değerini döndürür; $w$ ve $\beta$ de $10^{-9}$ doğrulukla belirtildiği gibidir. $\lambda_k = 0$ olan bir nokta çıkarıldıktan sonra, eski $(w^*, \beta^*)$ ve kalan çarpanlar daha küçük problemin KKT koşullarını yine sağlar. Bu yüzden @prop:ldual-kkt-gap gereğince cevap aynıdır ve program onu yeniden bulur.
:::

::: solution exr:ldual-partition-compute
$4096$ noktanın hepsini denemek $p^* = -142$ verir; $W$ matrisinin en küçük özdeğeri yaklaşık $-12.923$'tür, bu yüzden sınır yaklaşık $-155.07$'dir. $\nu$ dual olurlu ise $\lambda_{\min}(W + \operatorname{diag} \nu) \ge 0$ olur; bu yüzden $\mu = \nu$ ile ifade en az $-\sum_i \nu_i$'dir. Tersine, her $\mu$ için $\nu = \mu - \lambda_{\min}(W + \operatorname{diag} \mu) \mathbf 1$ noktası olurludur ve $-\sum_i \nu_i$ değeri ifadeye eşittir. Böylece iki maksimum da $d^*$'dır. $\mu \mapsto \lambda_{\min}(W + \operatorname{diag} \mu)$ fonksiyonu içbükeydir; birim vektörler üzerindeki $\langle v, (W + \operatorname{diag} \mu) v \rangle$ doğrusal fonksiyonlarının minimumudur ve $\mu$ noktasında bir özvektör $v$'nin $(v_i^2)_i$ vektörü bir üst gradyandır. $1/k$ uzunluğundaki adımlar yaklaşık $-143.17$ değerine ulaşır; bu yüzden boşluk en fazla $1.2$'dir ve özdeğer sınırının $13$'ünden çok daha azdır.
:::

::: solution exr:ldual-lean-weak
```lean
import Mathlib

theorem weak_duality (f g : ℝ → ℝ) (lam x : ℝ) (hlam : 0 ≤ lam) (hx : g x ≤ 0)
    (hb : BddBelow (Set.range fun y => f y + lam * g y)) :
    ⨅ y, (f y + lam * g y) ≤ f x :=
  calc ⨅ y, (f y + lam * g y) ≤ f x + lam * g x := ciInf_le hb x
    _ ≤ f x := by linarith [mul_nonpos_of_nonneg_of_nonpos hlam hx]
```

İlk adım, infimumun herhangi bir değerin altında kalmasıdır. İkinci adım $\lambda g(x) \le 0$ eşitsizliğidir; bu, @thm:ldual-weak ispatındaki adımdır.
:::

::: solution exr:ldual-saddle-proof
$h_j(x^*) = 0$ ve $g_i(x^*) \le 0$ olduğundan
$$ f(x^*) = q(\lambda^*, \nu^*) \le \mathcal{L}(x^*, \lambda^*, \nu^*) = f(x^*) + \sum_i \lambda^*_i g_i(x^*) \le f(x^*) . $$
Böylece $\sum_i \lambda^*_i g_i(x^*) = 0$ olur ve her terim en fazla $0$ olduğundan her biri $0$'dır. O zaman $\mathcal{L}(x^*, \lambda^*, \nu^*) = f(x^*)$ olur. $\lambda \ge 0$ ve herhangi bir $\nu$ için $\mathcal{L}(x^*, \lambda, \nu) = f(x^*) + \sum_i \lambda_i g_i(x^*) \le f(x^*)$ olur; bu, @eq:ldual-saddle eşitsizliklerinin birincisidir. $x \in D$ için $\mathcal{L}(x, \lambda^*, \nu^*) \ge q(\lambda^*, \nu^*) = f(x^*)$ olur; bu da ikincisidir.
:::

::: solution exr:ldual-sensitivity-proof
$G(u, v) = p^*(u, v) - p^* + \langle \lambda^*, u \rangle + \langle \nu^*, v \rangle$ olsun. @eq:ldual-sensitivity gereğince $G \ge 0$ ve $G(0, 0) = 0$'dır. Yani $(0, 0)$, $G$ fonksiyonunun bir minimum noktasıdır. $p^*$ fonksiyonu $(0, 0)$ noktasında türevlenebilirse $G$ de türevlenebilirdir ve oradaki gradyanı Fermat kuralı gereğince sıfırdır. $G$ fonksiyonunun kısmi türevleri $\frac{\partial p^*}{\partial u_i} + \lambda^*_i$ ve $\frac{\partial p^*}{\partial v_j} + \nu^*_j$'dir.
:::

::: solution exr:ldual-subgradient-dual
Bir yön @thm:ldual-sensitivity ile gelir. Öbür yön için eşitsizliğin sağlandığını varsayın. Daha büyük bir $u_i$ daha çok noktaya izin verir, bu yüzden $t > 0$ için $p^*(t e_i, 0) \le p^*$ olur ve $p^* - t \lambda_i \le p^*$ ifadesi $\lambda_i \ge 0$ verir. $x \in D$ için $u = g(x)$ ve $v = h(x)$ alın. O zaman $x$, $(u, v)$ ile kısıtları sağlar; dolayısıyla $f(x) \ge p^*(u, v) \ge p^* - \langle \lambda, g(x) \rangle - \langle \nu, h(x) \rangle$ olur. Böylece her $x \in D$ için $\mathcal{L}(x, \lambda, \nu) \ge p^*$ ve $q(\lambda, \nu) \ge p^*$ bulunur. Zayıf dualite ile $q(\lambda, \nu) = p^*$ olur.
:::

::: solution exr:ldual-von-neumann
1. $K = \{ Ax + u : x \in \Delta_n , \ u \ge 0 \}$ kümesi dışbükeydir ve kompakt bir küme ile kapalı bir koninin toplamı olarak kapalıdır. $0 \in K$ ise bir $x \in \Delta_n$ için $Ax = -u \le 0$ olur. Değilse @thm:cvxs-separation, $\langle y, z \rangle > 0$ eşitsizliğini her $z \in K$ için sağlayan bir $y$ vektörü verir. $u \ge 0$ istediğimiz kadar büyük olabildiğinden $y \ge 0$ ve $y \ne 0$ olur; bu yüzden $y$'yi ölçekleyip $\Delta_m$ içine alabiliriz. $x = e_j$ ve $u = 0$ ile $\langle y, A e_j \rangle > 0$ olur. İki durum birlikte olamaz: $y \ge 0$ ve $Ax \le 0$ iken $\langle y, Ax \rangle \le 0$ olur, ikinci durum ise $\langle y, Ax \rangle = \sum_j x_j \langle y, A e_j \rangle > 0$ verir.
2. $x \in \Delta_n$ ve $y \in \Delta_m$ için $\langle y, (A - tJ) x \rangle = \langle y, Ax \rangle - t$ olur. Bir $x \in \Delta_n$ için $(A - tJ) x \le 0$ olsaydı $\max_y \langle y, Ax \rangle \le t < v$ olurdu ve bu $v$ tanımıyla çelişirdi. Bu yüzden madde 1, $\langle y, Ax \rangle > t$ eşitsizliğini her $x \in \Delta_n$ için sağlayan bir $y \in \Delta_m$ verir ve teoremin sol tarafı $t$'den büyüktür. Bu her $t < v$ için geçerlidir; yani sol taraf en az $v$'dir ve @prop:ldual-minimax-inequality minimaks eşitsizliği öbür yönü verir.
:::

::: solution exr:ldual-cortes-vapnik
1. $\langle a, a \rangle = 2$ için $K = 9$ olur. Dört noktadan farklı iki noktanın $\langle a, b \rangle$ değeri $0$ ya da $-2$'dir ve ikisi de $K = 1$ verir.
2. Çekirdek duali, $\lambda \ge 0$ ve $\sum_k \lambda_k y_k = 0$ kısıtlarıyla $\sum_k \lambda_k - \frac12 \sum_{k, l} \lambda_k \lambda_l y_k y_l K(a_k, a_l)$ fonksiyonunu maksimize eder. $\lambda_k$'ye göre gradyanı $1 - y_k \sum_l \lambda_l y_l K(a_k, a_l)$'dir. Her $l$ için $\lambda_l = c$ iken, $\sum_l y_l = 0$ olduğundan toplam $c y_k (9 - 1) = 8c y_k$ olur. Bu yüzden gradyan $1 - 8c$'dir ve $c = \frac18$ için sıfırdır. Nokta olurludur; amaç fonksiyonu içbükey ve gradyan sıfır olduğundan optimaldir.
3. $(1 + \langle a_k, a \rangle)^2 = 1 + 2\langle a_k, a \rangle + \langle a_k, a \rangle^2$ açılımını yazın. $\sum_k y_k$ ve $\sum_k y_k a_k$ toplamları $0$'dır ve $\sum_k y_k \langle a_k, a \rangle^2 = 2(a_1 + a_2)^2 - 2(a_1 - a_2)^2 = 8 a_1 a_2$ olur. Bu yüzden toplam $\frac18 \cdot 8 a_1 a_2 = a_1 a_2$'dir. Her nokta bir destek vektörüdür ve $\beta = y_k - a_{k1} a_{k2} = 0$ olur. $\operatorname{sign}(a_1 a_2)$ sınıflandırıcısı dört noktanın hepsini doğru etiketler.
:::
