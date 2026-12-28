---
title: L-pürüzsüz dışbükey fonksiyonlar için hız
source: content/C4-optimization/06-gradient-descent/02-gdes-convex.md
source_hash: "02aa3a80"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda $f$ dışbükey ve L-pürüzsüzdür ve bir $x^*$ minimum noktası vardır; dolayısıyla $f^* = f(x^*)$ ve $\nabla f(x^*) = 0$ olur. $1/L$ adımıyla gradyan inişinin farkı en az $1/k$ hızında küçülttüğünü ispatlarız. İspat, tek bir adım için bir eşitsizlik ve ardından teleskopik bir toplamdır; bu, cildin sonraki bütün hız ispatlarının izlediği kalıptır.

## Yinelemeler uzaklaşmaz

::: proposition prop:gdes-monotone-distance (Yinelemeler bir minimum noktasından uzaklaşmaz) {lean="none: the proof needs the co coercivity of the gradient, which Mathlib does not have"}
$f$ dışbükey ve L-pürüzsüz olsun, $x^*$ da $f$'nin bir minimum noktası olsun ve $0 < t \le 2/L$ olsun. O zaman $t_k = t$ için @eq:gdes-iteration yinelemeleri şunu sağlar:
$$ \lVert x_{k+1} - x^* \rVert^2 \le \lVert x_k - x^* \rVert^2 - t \Big( \frac{2}{L} - t \Big) \lVert \nabla f(x_k) \rVert^2 . $$ {#eq:gdes-monotone-distance}
Özel olarak $\lVert x_{k+1} - x^* \rVert \le \lVert x_k - x^* \rVert$ olur.
:::

::: proof
$g_k = \nabla f(x_k)$ yazalım. Kareyi açalım:
$$ \lVert x_{k+1} - x^* \rVert^2 = \lVert x_k - x^* - t g_k \rVert^2 = \lVert x_k - x^* \rVert^2 - 2t \langle g_k, x_k - x^* \rangle + t^2 \lVert g_k \rVert^2 . $$
Ko-koersiflik (@prop:cvxf-cocoercive), $x = x_k$, $y = x^*$ ve $\nabla f(x^*) = 0$ ile $\langle g_k, x_k - x^* \rangle \ge \frac1L \lVert g_k \rVert^2$ verir. $t > 0$ olduğundan şu eşitsizlik elde edilir:
$$ \lVert x_{k+1} - x^* \rVert^2 \le \lVert x_k - x^* \rVert^2 - \frac{2t}{L} \lVert g_k \rVert^2 + t^2 \lVert g_k \rVert^2 , $$
bu da @eq:gdes-monotone-distance eşitsizliğidir. $t \le 2/L$ için @eq:gdes-monotone-distance eşitsizliğinin son terimi pozitif değildir.
:::

Demek ki her $x^*$ minimum noktası için bütün yinelemeler, merkezi $x^*$ ve yarıçapı $\lVert x_0 - x^* \rVert$ olan yuvarın içinde kalır.

## Hız

::: theorem thm:gdes-convex-rate (Dışbükey fonksiyonlar için gradyan inişinin hızı) {lean="none: Mathlib has no convergence rates for gradient descent, and the proof needs a long telescoping argument"}
$f$ dışbükey ve L-pürüzsüz olsun ve bir $x^*$ minimum noktası olsun. Sabit $t = 1/L$ adımıyla gradyan inişi her $k \ge 1$ için şunu sağlar:
$$ f(x_k) - f^* \le \frac{L \lVert x_0 - x^* \rVert^2}{2k} . $$ {#eq:gdes-convex-rate}
:::

İspat iki adımlık bir plan izler.

1. Tek adım eşitsizliği. Her $k \ge 0$ için
$$ f(x_{k+1}) - f^* \le \frac{L}{2} \Big( \lVert x_k - x^* \rVert^2 - \lVert x_{k+1} - x^* \rVert^2 \Big) . $$ {#eq:gdes-basic}
Bu eşitsizlik iniş lemmasından ve dışbükeylikten gelir.
2. Toplam. @eq:gdes-basic eşitsizliğini $j = 0, \dots, k - 1$ için toplayın. Sağ taraflar teleskopik olarak sadeleşir ve toplamları en çok $\frac{L}{2} \lVert x_0 - x^* \rVert^2$ olur. $f(x_j)$ değerleri azaldığı için sol taraf en az $k (f(x_k) - f^*)$ olur.

::: proof
Adım 1. $g = \nabla f(x_k)$ yazalım. @eq:cvxf-sufficient-decrease yeterli azalması şunu verir:
$$ f(x_{k+1}) \le f(x_k) - \frac{1}{2L} \lVert g \rVert^2 . $$
Dışbükeylik için birinci mertebe koşulu, yani $x = x_k$ ve $y = x^*$ ile @eq:cvxf-first-order, $f(x_k) \le f^* + \langle g, x_k - x^* \rangle$ verir. İkisi birlikte şunu verir:
$$ f(x_{k+1}) - f^* \le \langle g, x_k - x^* \rangle - \frac{1}{2L} \lVert g \rVert^2 . $$
Şimdi tam kareye tamamlayalım. $a = x_k - x^*$ ve $x_{k+1} - x^* = a - g/L$ ile şu eşitlik elde edilir:
$$ \frac{L}{2} \Big( \lVert a \rVert^2 - \lVert a - \tfrac1L g \rVert^2 \Big) = \frac{L}{2} \Big( \frac2L \langle g, a \rangle - \frac{1}{L^2} \lVert g \rVert^2 \Big) = \langle g, a \rangle - \frac{1}{2L} \lVert g \rVert^2 . $$
Böylece yukarıdaki sağ taraf, @eq:gdes-basic eşitsizliğinin sağ tarafına eşittir.

Adım 2. @eq:gdes-basic eşitsizliğini $j = 0, 1, \dots, k - 1$ için toplayalım:
$$ \sum_{j=1}^{k} \big( f(x_j) - f^* \big) \le \frac{L}{2} \Big( \lVert x_0 - x^* \rVert^2 - \lVert x_k - x^* \rVert^2 \Big) \le \frac{L}{2} \lVert x_0 - x^* \rVert^2 . $$
$t = 1/L$ ile @prop:gdes-one-step gereğince değerler azalır: $j \le k$ için $f(x_k) \le f(x_j)$. Bu yüzden soldaki toplam en az $k (f(x_k) - f^*)$ olur. $k$'ye bölün.
:::

Sınır her minimum noktası için geçerlidir ve $n$ boyutuna bağlı değildir. @exr:gdes-convex-rate-proof alıştırması bunu her sabit $t \in (0, 1/L]$ adımına, $\lVert x_0 - x^* \rVert^2 / (2tk)$ sınırıyla genişletir.

## Alt doğrusal yakınsama

Bir $e_k \to 0$ hata dizisi, $c/k$ ya da $c/k^2$ dizilerinin yaptığı gibi her geometrik diziden daha yavaş $0$'a yakınsıyorsa, dizinin **alt doğrusal yakınsama** (sublinear convergence) gösterdiği söylenir. $\log e_k$ değerinin $\log k$'ye karşı çizildiği bir grafikte $c/k^p$ hatası eğimi $-p$ olan bir doğrudur ve $c/k$ için her yeni basamak, bir öncekinin on katı adıma mal olur.

Gerçekte olan $1/k$ hızı mıdır? @sec:gdes-strong kısmındaki doğrusal hız $\mu$'ye bağlıdır ve küçük bir $\mu$ için pek bir şey söylemez. @fig:gdes-sublinear içindeki resim böyle bir durumu gösterir. Şu fonksiyonu alalım:
$$ f(x) = \frac12 \sum_{i=0}^{29} 2^{-i} x_i^2 \qquad \text{uzay: } \mathbb{R}^{30} $$ {#eq:gdes-octaves}
Bu fonksiyon için $L = 1$ ve $\mu = 2^{-29} \approx 1.9 \cdot 10^{-9}$ olur. $x_0 = (1, \dots, 1)$ noktasından $t = 1$ ile gradyan inişi, her adımda $x_i$ koordinatını $1 - 2^{-i}$ ile çarpar. Böylece şu eşitlik geçerlidir:
$$ f(x_k) = \frac12 \sum_{i=0}^{29} 2^{-i} \big( 1 - 2^{-i} \big)^{2k} . $$
@eq:gdes-convex-rate sınırı $15/k$'dir. $k f(x_k)$ çarpımı $k = 1$ için $0.238$, $k = 100$ için $0.3589$ ve $k = 10^5$ için $0.3606$'dır (`TestConvexRate`).

::: figure fig:gdes-sublinear {fig=c4-gdes-sublinear width=0.8}
Logaritmik eksenlerde, $(1, \dots, 1)$ noktasından @eq:gdes-octaves üzerinde $t = 1/L$ ile gradyan inişi. @thm:gdes-convex-rate teoreminin $15/k$ sınırı eğimi $-1$ olan bir doğrudur. $f(x_k)$ farkı önce bükülür, yaklaşık $k = 100$'den itibaren sınıra paralel, yaklaşık $0.36/k$ düzeyinde ilerler.
:::

$i$ koordinatının terimi, $\lambda = 2^{-i}$ ile en çok $\frac12 \lambda e^{-2k\lambda}$ olur. $k$ adımdan sonra $\lambda$ değeri $1/k$'den çok büyük olan terimler yok olur. $\lambda < 1/k$ olan terimlerin toplamı $1/k$'den küçüktür ve $\lambda$ değeri $1/k$'ye yakın olan birkaç terim $1/k$ mertebesinde bir miktar ekler. Her eğrilik oktavı sırası geldiğinde temizlenir. $1/k$ hızı birinci mertebeden bir yöntem için en iyi hız değildir: Bölüm 7 $1/k^2$ mertebesine ulaşır.

## Dışbükey olmayan fonksiyonlar

Dışbükeylik olmadan sınırlanacak bir fark yoktur. Ama iniş lemması dışbükeyliğe ihtiyaç duymaz ve yeterli azalma, gradyanın normu için bir hız verir.

::: theorem thm:gdes-nonconvex-rate (Dışbükey olmayan fonksiyonlar için gradyan inişinin hızı)
$f$ L-pürüzsüz ve alttan sınırlı olsun ve $f_{\inf} = \inf f$ olsun. Sabit $t = 1/L$ adımıyla gradyan inişi her $k \ge 1$ için şunu sağlar:
$$ \min_{0 \le j < k} \lVert \nabla f(x_j) \rVert^2 \le \frac{2L \big( f(x_0) - f_{\inf} \big)}{k} . $$ {#eq:gdes-nonconvex-rate}
Ayrıca $\nabla f(x_k) \to 0$ olur.
:::

::: proof
@eq:cvxf-sufficient-decrease gereğince her $j$ için $\frac{1}{2L} \lVert \nabla f(x_j) \rVert^2 \le f(x_j) - f(x_{j+1})$. Bu eşitsizlikleri $j = 0, \dots, k - 1$ için toplayın. Sağ taraflar teleskopik olur:
$$ \frac{1}{2L} \sum_{j=0}^{k-1} \lVert \nabla f(x_j) \rVert^2 \le f(x_0) - f(x_k) \le f(x_0) - f_{\inf} . $$
$k$ sayının minimumu en çok ortalamalarına eşittir; bu da @eq:gdes-nonconvex-rate eşitsizliğini verir. Kısmi toplamlar için sınır her $k$ için geçerlidir, bu yüzden $\sum_j \lVert \nabla f(x_j) \rVert^2$ serisi yakınsar ve terimleri $0$'a yakınsar.
:::

::: lean thm:gdes-nonconvex-rate
:::

Teorem, ilk $k$ yineleme arasında yaklaşık bir kritik nokta verir; bir minimuma yakın bir nokta vermez. Şu fonksiyonu alalım:
$$ f(x, y) = 1 - \cos x + \tfrac12 (1 - \cos 3y) , $$
Bu fonksiyonun Hesse matrisi $\operatorname{diag}(\cos x, \frac92 \cos 3y)$ olur, dolayısıyla ortalama değer eşitsizliğiyle (@thm:mean-value-inequality) $L = \frac92$'dir. $(\pi, 1)$ noktasından başlayınca $\sin \pi = 0$ olduğundan birinci koordinat $\pi$'de kalır ve yinelemeler, Hesse matrisinin $\operatorname{diag}(-1, \frac92)$ olduğu $(\pi, 0)$ eyer noktasına yakınsar. Bölüm 12 eyer noktalarına döner ve @thm:gdes-nonconvex-rate teoremini kullanır.

::: check chk:gdes-convex
$t = 1/L$ ile gradyan inişi, $L = 2$ olan dışbükey bir fonksiyon üzerinde, bir minimum noktasına uzaklığı $3$ olan bir noktadan başlatılıyor. @thm:gdes-convex-rate teoremi $f(x_k) - f^* \le 10^{-2}$ eşitsizliğini garanti etmek için kaç adıma ihtiyaç duyar? @prop:gdes-monotone-distance önermesi yinelemelerin konumu hakkında ne söyler?
:::
