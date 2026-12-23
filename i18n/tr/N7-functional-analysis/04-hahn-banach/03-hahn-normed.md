---
title: "Normlu uzaylardaki sonuçlar"
source: content/N7-functional-analysis/04-hahn-banach/03-hahn-normed.md
source_hash: "a68ffa89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir normlu uzayda @thm:hahn-dominated teoremini, alt doğrusal fonksiyonel olarak normun bir katıyla uygularız. Bu, aynı normlu genişlemeleri ve verilen bir vektörün normuna ulaşan fonksiyonelleri verir.

## Aynı normlu genişleme

::: theorem thm:hahn-norming (Genişleme ve normlayan fonksiyoneller)
$X$ bir normlu uzay olsun.

1. $M$, $X$'in bir alt uzayı ve $f \in M^*$ olsun. O zaman $M$ üzerinde $F = f$ ve $\lVert F \rVert = \lVert f \rVert$ olan bir $F \in X^*$ vardır.
2. $x_0 \in X$ ve $x_0 \ne 0$ olsun. O zaman $\lVert f \rVert = 1$ ve $f(x_0) = \lVert x_0 \rVert$ olan bir $f \in X^*$ vardır.
:::

::: proof
1. $p(x) = \lVert f \rVert \lVert x \rVert$ olsun. O zaman $p$ alt doğrusaldır ve $m \in M$ için $f(m) \le |f(m)| \le p(m)$ olur. @thm:hahn-dominated gereğince $X$ üzerinde, $M$ üzerinde $F = f$ ve $F \le p$ olan doğrusal bir $F$ vardır. O zaman $-p(-x) \le F(x) \le p(x)$, dolayısıyla $|F(x)| \le \lVert f \rVert \lVert x \rVert$ olur. Demek ki $F$ sınırlıdır ve $\lVert F \rVert \le \lVert f \rVert$ olur. Ayrıca $F$, $f$'yi genişlettiği için $\lVert F \rVert \ge \lVert f \rVert$ olur.
2. $M = \mathbb{R} x_0$ ve $g(t x_0) = t \lVert x_0 \rVert$ olsun. O zaman $|g(t x_0)| = \lVert t x_0 \rVert$, dolayısıyla $\lVert g \rVert = 1$ olur. 1\. madde $g$'yi, $\lVert f \rVert = 1$ olan bir $f \in X^*$ fonksiyoneline genişletir ve $f(x_0) = g(x_0) = \lVert x_0 \rVert$ olur.
:::

::: lean thm:hahn-norming
:::

2\. maddedeki gibi bir $f$ fonksiyoneli, $x_0$ için bir normlayan fonksiyoneldir. Geometrik olarak $f = \lVert x_0 \rVert$ hiperdüzlemi, $0$ merkezli ve $\lVert x_0 \rVert$ yarıçaplı kapalı yuvara $x_0$ noktasında değer ve yuvar $f \le \lVert x_0 \rVert$ yarı uzayında kalır. @fig:hahn-supporting içindeki resim $\mathbb{R}^2$ içinde bir durumu gösteriyor.

::: figure fig:hahn-supporting {fig=n7-hahn-supporting width=0.55}
$\mathbb{R}^2$ içinde $x = (1, 0.8)$ için, $\lVert \cdot \rVert_3$ normunun $\lVert x \rVert_3$ yarıçaplı yuvarı ve $f(y) = (x_1^2 y_1 + x_2^2 y_2)/\lVert x \rVert_3^2$ normlayan fonksiyoneli için $f = \lVert x \rVert_3$ doğrusu. Doğru yuvara $x$ noktasında değer ve yuvarı bir yanda bırakır.
:::

@fig:hahn-supporting içindeki fonksiyonel, @thm:bop-dual-ellp teoreminin ispatındaki test vektöründen gelir. $1 < p < \infty$ için $\ell^p$ içinde bir $x \ne 0$ vektörünün normlayan fonksiyoneli şudur:
$$ f(y) = \frac{1}{\lVert x \rVert_p^{p-1}} \sum_k \operatorname{sgn}(x_k) |x_k|^{p-1} y_k . $$
Gerçekten, $f(x) = \lVert x \rVert_p^p / \lVert x \rVert_p^{p-1} = \lVert x \rVert_p$ olur ve $(p - 1) q = p$ olduğundan katsayılar dizisinin $\ell^q$ içindeki normu $1$'dir. Genel bir uzayda böyle bir formül bilinmez ve normlayan fonksiyoneli @thm:hahn-norming verir.

## Yeterince çok fonksiyonel

::: corollary cor:hahn-separates-points (Dual, noktaları ayırır)
$X \ne \{0\}$ bir normlu uzay olsun.

1. $X^*$ duali $\{0\}$ değildir.
2. $x, y \in X$ ve $x \ne y$ ise $f(x) \ne f(y)$ olan bir $f \in X^*$ vardır.
3. Her $x \in X$ için şu geçerlidir:
$$ \lVert x \rVert = \max \{ |f(x)| : f \in X^*, \ \lVert f \rVert \le 1 \} , $$
ve maksimuma ulaşılır.
:::

::: proof
2\. madde için @thm:hahn-norming teoremini $x_0 = x - y \ne 0$ vektörüne uygulayın. $f$ fonksiyoneli için $f(x) - f(y) = \lVert x - y \rVert \ne 0$ olur. $X$'in iki farklı noktası olduğundan 1. madde 2. maddeden çıkar. 3\. madde için, $\lVert f \rVert \le 1$ olan her $f$'de $|f(x)| \le \lVert x \rVert$ olur. $x \ne 0$ için bu sınıra @thm:hahn-norming teoreminin normlayan fonksiyoneli, $x = 0$ için ise $0$ fonksiyoneli ulaşır.
:::

::: lean cor:hahn-separates-points
:::

1\. madde, Bölüm 3'ün bir akıl yürütmesini tamamlar. Orada, $B(X, Y)$'nin yalnızca $Y$ tam iken tam olduğunu göstermek için $X$ üzerinde bir $\varphi \ne 0$ fonksiyoneline gereksinim duyduk. 1\. madde, her $X \ne \{0\}$ normlu uzayı üzerinde böyle bir fonksiyonel verir. Demek ki $X \ne \{0\}$ için $B(X, Y)$, ancak ve ancak $Y$ bir Banach uzayı ise bir Banach uzayıdır.

## Bir alt uzaya uzaklık

Bir $X$ normlu uzayının bir $M$ alt uzayının sıfırlayanı $M^0 = \{ f \in X^* : f = 0 \text{ şu küme üzerinde: } M \}$ kümesidir. Bu, bütün doğrusal fonksiyonellerin dual uzayı yerine $X^*$ duali alınmış hâliyle A2'deki sıfırlayandır (@def:dual-annihilator).

::: proposition prop:hahn-distance (Bir alt uzaya uzaklık)
$M$, bir $X$ normlu uzayının bir alt uzayı ve $x_0 \in X$ olsun. O zaman şu geçerlidir:
$$ \operatorname{dist}(x_0, M) = \max \{ f(x_0) : f \in M^0, \ \lVert f \rVert \le 1 \} , $$
ve maksimuma ulaşılır.
:::

::: proof
$d = \operatorname{dist}(x_0, M)$ olsun. $\lVert f \rVert \le 1$ olan $f \in M^0$ ve her $m \in M$ için $f(x_0) = f(x_0 - m) \le \lVert x_0 - m \rVert$ olur. $m$ üzerinden infimum alarak $f(x_0) \le d$ elde edin.

$d = 0$ ise $f = 0$, $d$ değerine ulaşır. $d > 0$ olsun. O zaman $x_0 \notin M$ olur, dolayısıyla $N = M + \mathbb{R} x_0$ uzayının her vektörünün tek bir $m + t x_0$ yazılışı vardır. $N$ üzerinde $g(m + t x_0) = t d$ olsun. $t \ne 0$ için $-m/t \in M$, dolayısıyla şu geçerlidir:
$$ |g(m + t x_0)| = |t| \, d \le |t| \, \lVert x_0 + m/t \rVert = \lVert m + t x_0 \rVert . $$
$t = 0$ için de $|g(m)| \le \lVert m \rVert$ sınırı sağlanır. Demek ki $\lVert g \rVert \le 1$ olur. @thm:hahn-norming gereğince $g$'nin, $\lVert f \rVert \le 1$ olan bir $f \in X^*$ genişlemesi vardır. O zaman $M$ üzerinde $f = 0$ ve $f(x_0) = d$ olur.
:::

::: lean prop:hahn-distance
:::

İki sonuç sık kullanılır. Bir $x_0$ vektörü, ancak ve ancak her $f \in M^0$ için $f(x_0) = 0$ ise $\overline{M}$ kapanışındadır, çünkü ikisi de $\operatorname{dist}(x_0, M) = 0$ demektir. Özel olarak $M$, ancak ve ancak $M^0 = \{0\}$ ise $X$ içinde yoğundur.

::: example ex:hahn-dist-c0 ($c_0$ uzayına uzaklık)
$X = \ell^\infty$, $M = c_0$ ve $x \in c$ olsun; $x$'in limiti $L$ olsun. $x - L \mathbf{1}$ dizisi $c_0$ içindedir, dolayısıyla $\operatorname{dist}(x, c_0) \le \lVert L \mathbf{1} \rVert_\infty = |L|$ olur. Öteki sınır için, limit $c$ üzerinde normu $1$ olan bir fonksiyoneldir ve $c_0$ üzerinde $0$'dır. @thm:hahn-norming gereğince bunun, $\lVert f \rVert = 1$ olan bir $f \in (\ell^\infty)^*$ genişlemesi vardır. O zaman $\pm f \in M^0$ ve $\pm f(x) = \pm L$ olur. Demek ki @prop:hahn-distance gereğince $\operatorname{dist}(x, c_0) = |L|$ olur.
:::

## Sonlu boyutlu alt uzaylar tümlenmiştir

Bölüm 1, bir Banach uzayının tümlenmiş alt uzayını tanımladı (@def:bsp-complemented) ve sonlu koboyutlu kapalı bir alt uzayın tümlenmiş olduğunu gösterdi. Aynısının sonlu boyutlu bir alt uzay için de ispatlanacağı sözünü verdi.

::: proposition prop:hahn-finite-complemented (Sonlu boyutlu alt uzaylar)
$X$ bir normlu uzay ve $M$, tabanı $e_1, \dots, e_n$ olan, sonlu $n$ boyutlu bir alt uzay olsun. $i = j$ için $f_i(e_j) = 1$, öteki durumlarda $f_i(e_j) = 0$ olan $f_1, \dots, f_n \in X^*$ vardır. $P x = \sum_i f_i(x) e_i$ dönüşümü, $X$'ten $M$ üzerine sınırlı bir izdüşümdür. $X$ bir Banach uzayı ise $M$ tümlenmiştir.
:::

::: proof
Her $m \in M$ elemanının tek bir $m = \sum_j t_j e_j$ yazılışı vardır. $g_i(m) = t_i$ koordinat fonksiyonelleri $M$ üzerinde doğrusaldır. Sonlu boyutlu bir normlu uzay üzerindeki her doğrusal dönüşüm sınırlı olduğundan (@cor:nsp-finite-dim) bunlar sınırlıdır. @thm:hahn-norming gereğince her $g_i$'nin bir $f_i \in X^*$ genişlemesi vardır ve $f_i(e_j) = g_i(e_j)$, $i = j$ için $1$, öteki durumlarda $0$'dır.

$P$ dönüşümü doğrusaldır ve $\lVert P x \rVert \le \big( \sum_i \lVert f_i \rVert \lVert e_i \rVert \big) \lVert x \rVert$ olur. Görüntü kümesi $M$ içindedir ve her $j$ için $P e_j = e_j$, dolayısıyla $m \in M$ için $P m = m$ olur. Buradan, görüntü kümesi $M$ olmak üzere $P^2 = P$ çıkar. $N = \{ x : P x = 0 \}$ çekirdeği kapalıdır, $M$, @cor:nsp-finite-dim gereğince kapalıdır ve $P x \in M$ ve $x - P x \in N$ olmak üzere $x = P x + (x - P x)$ olur. $x \in M \cap N$ ise $x = P x = 0$ olur. Demek ki $X$ bir Banach uzayı iken $M$ tümlenmiştir.
:::

::: lean prop:hahn-finite-complemented
:::

Örneğin $M$, $C[0, 1]$ içindeki sabitlerin doğrusu ve tabanı $e_1 = \mathbf{1}$ olsun. $f_1(u) = u(0)$ fonksiyoneli için $f_1(\mathbf{1}) = 1$'dir ve $P u = u(0) \mathbf{1}$, normu $1$ olan bir izdüşümdür. Çekirdeği, $u(0) = 0$ olan $u$'ların kapalı alt uzayıdır.

## Ayrılabilir dualler

::: proposition prop:hahn-dual-separable (Ayrılabilir bir dual)
$X$ bir normlu uzay olsun. $X^*$ ayrılabilir ise $X$ ayrılabilirdir.
:::

::: proof
$X \ne \{0\}$ varsayabiliriz. $X^*$'ın $S$ birim küresi, ayrılabilir bir metrik uzayın alt kümesidir, dolayısıyla yoğun bir $(f_n)$ dizisi vardır. Her $n$ için $\lVert x_n \rVert \le 1$ ve $f_n(x_n) \ge \frac12$ olan bir $x_n \in X$ seçin. $\lVert f_n \rVert = 1$ olduğundan bu olanaklıdır. $M$, $x_n$'lerin germesinin kapanışı olsun. $x_n$'lerin rasyonel katsayılı sonlu bileşimleri $M$ içinde yoğundur, dolayısıyla $M$ ayrılabilirdir.

$M \ne X$ olduğunu varsayın ve $x_0 \in X$, $x_0 \notin M$ olsun. $M$ kapalı olduğundan $\operatorname{dist}(x_0, M) > 0$ olur. @prop:hahn-distance gereğince $f(x_0) > 0$ olan bir $f \in M^0$ vardır, dolayısıyla $f \ne 0$ olur ve $f/\lVert f \rVert$, $S \cap M^0$ içindedir. Demek ki $f \in S$ varsayabiliriz. $\lVert f - f_n \rVert < \frac12$ olan bir $n$ seçin. O zaman $f(x_n) = 0$ olur ve şu çıkar:
$$ \tfrac12 \le f_n(x_n) = (f_n - f)(x_n) \le \lVert f_n - f \rVert \lVert x_n \rVert < \tfrac12 . $$
Bu yanlıştır, dolayısıyla $M = X$ olur ve $X$ ayrılabilirdir.
:::

::: lean prop:hahn-dual-separable
:::

Karşıtı yanlıştır. $\ell^1$ uzayı ayrılabilirdir, ama $\ell^\infty$ duali (@thm:bop-dual-ell1) ayrılabilir değildir (@prop:bsp-ellinfty-nonseparable).

::: check chk:hahn-normed
1. $\lVert \cdot \rVert_\infty$ normlu $\mathbb{R}^2$ içinde, $x_0 = (1, 1)$ için ve $x_0 = (1, 0)$ için bütün normlayan fonksiyonelleri bulun.
2. Hangi $a \in \ell^1$ için $c_0$ üzerindeki $\varphi_a(x) = \sum_k a_k x_k$ fonksiyonelinin normuna $\lVert x \rVert_\infty \le 1$ olan bir $x$'te ulaşılır?
3. $M$, bir $X$ normlu uzayının bir alt uzayı olsun. $M^0 = (\overline{M})^0$ olduğunu gösterin.
:::
