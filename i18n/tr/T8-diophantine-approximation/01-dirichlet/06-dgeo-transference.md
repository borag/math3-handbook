---
title: Aktarım
source: content/T8-diophantine-approximation/01-dirichlet/06-dgeo-transference.md
source_hash: "f286eb36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\alpha \in \mathbb{R}^n$ için iyi bir ortak payda arayabiliriz ya da $a \cdot \alpha - r$ ifadesinin küçük bir değerini arayabiliriz. Bu iki problemin kafesleri birbirinin dualidir. Bu yüzden problemlerden biri üzerine bir sonuç, öbürü üzerine de bir sonuç verir.

## Kutupsal cisim ve dual kafes

::: definition def:dgeo-polar (Kutupsal cisim) {lean="none: Mathlib has polar sets, but not as convex bodies"}
$\mathbb{R}^n$ içindeki bir $K$ dışbükey cisminin **kutupsal cisim**i (polar body) şudur: $K^* = \{ y \in \mathbb{R}^n : x \cdot y \leq 1 \text{, her nokta için: } x \in K \}$.
:::

::: proposition prop:dgeo-polar (Kutupsal cisim için kurallar) {lean="none: Mathlib has polar sets, but not as convex bodies"}
$K$, $\mathbb{R}^n$ içinde bir dışbükey cisim olsun.

1. $K^*$ bir dışbükey cisimdir ve $|x \cdot y| \leq |x|_K|y|_{K^*}$ eşitsizliği bütün $x, y \in \mathbb{R}^n$ için geçerlidir.
2. $K \subseteq K'$ ise $K'^* \subseteq K^*$ olur. Tersinir bir $S$ matrisi için $(SK)^* = (S^{\mathsf T})^{-1}K^*$ olur.
3. Birim yuvarın kutupsal cismi birim yuvardır.
4. $i = 1, \dots, n$ olmak üzere $K$, $|x_i| \leq c_i$ kutusu, $K'$ de $|y_i| \leq \frac1{c_i}$ kutusu olsun. O zaman $\frac1nK' \subseteq K^* \subseteq K'$ olur.
:::

::: proof
1. $K^*$ kapalı ve dışbükeydir; $K$ simetrik olduğu için o da simetriktir. $K$, yarıçapları $r$ ve $R$ olan yuvarların arasındaysa $K^*$, yarıçapları $\frac1R$ ve $\frac1r$ olan yuvarların arasındadır. Eşitsizlik geçerlidir, çünkü $\pm u \cdot v \leq 1$ eşitsizliği $u \in K$ ve $v \in K^*$ için sağlanır.
2. İlk iddia tanımdan çıkar. $Sx \cdot y = x \cdot S^{\mathsf T}y$ olduğundan bir $y$ noktası, ancak ve ancak $S^{\mathsf T}y \in K^*$ ise $(SK)^*$ içindedir.
3. Bu, Cauchy ve Schwarz eşitsizliğidir; karşıtı için $x = y$ alınır.
4. $x \cdot y$ çarpımının kutu üzerindeki en büyük değeri $\sum c_i|y_i|$ olur. Bu değer, bütün $c_i|y_i| \leq \frac1n$ ise en çok $1$'dir; en az bir $i$ için $c_i|y_i| > 1$ ise $1$'den büyüktür.
:::

$\Lambda$ kafesinin *dual kafesi* $\Lambda^* = \{ y \in \mathbb{R}^n : x \cdot y \in \mathbb{Z} \text{, her nokta için: } x \in \Lambda \}$ kümesidir. $\Lambda = B\mathbb{Z}^n$ ise $y \in \Lambda^*$ olması $B^{\mathsf T}y \in \mathbb{Z}^n$ demektir. Buradan şu çıkar:
$$ \Lambda^* = (B^{\mathsf T})^{-1}\mathbb{Z}^n , \qquad \operatorname{covol}(\Lambda)\operatorname{covol}(\Lambda^*) = 1 . $$ {#eq:dgeo-dual-lattice}
@fig:dgeo-polar bir cismi ve bir kafesi dualleriyle birlikte gösteriyor.

::: figure fig:dgeo-polar {fig=t8-dgeo-polar width=0.98}
Solda: bir $K$ elipsi ve minimumlara erişen $v_1, v_2$ vektörleriyle bir $\Lambda$ kafesi. Sağda: $K^*$ kutupsal elipsi ve $w_1, w_2$ ile birlikte $\Lambda^*$ dual kafesi. Burada $v_1 \cdot w_1 = 0$ olur; $v_1 \cdot w_2$ ve $v_2 \cdot w_1$ ise $\pm1$ değerindedir.
:::

::: theorem thm:dgeo-dual-minima (Dual kafesin minimumları) {lean="none: Mathlib has no successive minima of a lattice"}
$K$, $\mathbb{R}^n$ içinde bir dışbükey cisim, $\Lambda$ da bir kafes olsun. $\lambda_i = \lambda_i(K, \Lambda)$ ve $\lambda_i^* = \lambda_i(K^*, \Lambda^*)$ olsun. $i = 1, \dots, n$ için şu geçerlidir:
$$ 1 \leq \lambda_i\,\lambda_{n+1-i}^* \leq c(n) , \qquad c(n) = \frac{n4^n}{V_n^2} . $$
$K$ bir elipsoit ise $c(n)$ yerine $4^n/V_n^2$ alınabilir.
:::

::: proof
*Alt sınır.* $v_1, \dots, v_n$ vektörleri $K, \Lambda$ için, $w_1, \dots, w_n$ vektörleri de $K^*, \Lambda^*$ için minimumlara erişsin. $v_1, \dots, v_i$ vektörlerinin germesi ile $w_1, \dots, w_{n+1-i}$ vektörlerinin germesinin boyutları sırasıyla $i$ ve $n + 1 - i$ olur. Bu boyutların toplamı $n$'den büyüktür, dolayısıyla iki germe ortogonal değildir. Öyle $j \leq i$ ve $k \leq n + 1 - i$ vardır ki $v_j \cdot w_k \neq 0$ olur. Bu sayı bir tam sayıdır, dolayısıyla $1 \leq |v_j \cdot w_k| \leq \lambda_j\,\lambda_k^* \leq \lambda_i\,\lambda_{n+1-i}^*$ olur.

*Bir elipsoit için üst sınır.* $B$ birim yuvar olmak üzere $K = SB$ olsun. O zaman $K^* = (S^{\mathsf T})^{-1}B$ ve buradan $\operatorname{vol} K\operatorname{vol} K^* = V_n^2$ olur. @thm:dgeo-second-theorem içindeki madde 2'yi her iki çift için yazıp çarpın ve @eq:dgeo-dual-lattice eşitliğini kullanın. Bütün $\lambda_i\,\lambda_{n+1-i}^*$ sayılarının çarpımı en çok $4^n/V_n^2$ olur. $n$ çarpanın hepsi en az $1$'dir, dolayısıyla her biri için aynı sınır geçerlidir.

*Her cisim için üst sınır.* @lem:dgeo-octahedron ile verilen $E \subseteq K \subseteq nE$ elipsoidini alın. O zaman $\lambda_i(K, \Lambda) \leq \lambda_i(E, \Lambda)$ olur. Ayrıca $K^* \supseteq (nE)^* = \frac1nE^*$ olduğundan $\lambda_j(K^*, \Lambda^*) \leq n\lambda_j(E^*, \Lambda^*)$ olur. Çarpım en çok $n \cdot 4^n/V_n^2$ olur.
:::

Burada $c(1) = 1$, $c(2) = 3.24\ldots$ ve $c(3) = 10.9\ldots$ olur. Demek ki $\lambda_n$, ancak ve ancak $\lambda_1^*$ küçükse büyüktür.

## Khinchin eşitsizlikleri

$N = n + 1$ olsun. Bir ortak payda için kafes ve onun duali şunlardır:
$$ \Lambda = \{ (q, q\alpha - p) : q \in \mathbb{Z}, p \in \mathbb{Z}^n \} , \qquad \Lambda^* = \{ (r - a \cdot \alpha, a) : r \in \mathbb{Z}, a \in \mathbb{Z}^n \} . $$ {#eq:dgeo-two-lattices}
Gerçekten de $(q, q\alpha - p) \cdot (y_0, y) = q(y_0 + \alpha \cdot y) - p \cdot y$ olur. Bu sayı, ancak ve ancak $y = a \in \mathbb{Z}^n$ ve $y_0 + \alpha \cdot a \in \mathbb{Z}$ ise bütün $q$ ve $p$ için bir tam sayıdır.

::: theorem thm:dgeo-khinchin-transference (Khinchin aktarım ilkesi) {lean="none: Mathlib has neither the exponents nor the successive minima"}
$\alpha \in \mathbb{R}^n$ vektörünün üsleri $\omega = \omega(\alpha)$ ve $\lambda = \lambda(\alpha)$ olsun. O zaman şu geçerlidir:
$$ \frac{\omega}{(n - 1)\omega + n} \leq \lambda \leq \frac{\omega - n + 1}{n} . $$ {#eq:dgeo-khinchin}
$\omega = \infty$ için sol taraf, $n \geq 2$ ise $\frac1{n-1}$, $n = 1$ ise $\infty$ anlamına gelir; sağ taraf ise $\infty$ anlamına gelir.
:::

Bu, **Khinchin aktarım ilkesi**dir (Khinchin's transference principle) [@khinchin1926b]. $\omega = n$ için her iki taraf $\frac1n$ olur. $1, \alpha_1, \dots, \alpha_n$ doğrusal bağımlı ise $\omega = \infty$ olur ve $n \geq 2$ için teoremin içeriği $\lambda \geq \frac1{n-1}$ eşitsizliğidir.

Her iki yarının planı aynıdır. İyi bir yaklaşım, kafeslerden birinde kısa bir vektördür, dolayısıyla öbür kafesin son minimumu büyüktür. İkinci teorem gereğince o kafesin ilk minimumu bu durumda küçüktür.

::: proof
$K$, $|x_0| \leq X$ ve $i = 1, \dots, n$ için $|x_i| \leq Y$ ile verilen kutu olsun; hacmi $2^NXY^n$ olur. Burada $C$, yalnızca $n$, $w$ ve $l$ sayılarına bağlı olan ve satırdan satıra değişebilen pozitif bir sayıdır. Her iki kafesin eş hacmi $1$'dir.

*Sol eşitsizlik.* $0 < w < \omega$ olsun. $A = |a|_\infty$ olmak üzere, $\mathbb{Z}^n$ içinde, bir $r$ tam sayısı için $|r - a \cdot \alpha| \leq A^{-w}$ koşulunu sağlayan sonsuz çoklukta $a \neq 0$ vardır. Böyle bir $a$ için $X = YA^{w+1}$ alın. $K^*$, $|y_0| \leq \frac1X$, $|y_i| \leq \frac1Y$ kutusunun $\frac1N$ katını içerdiğinden, $\Lambda^*$ kafesinin $(r - a \cdot \alpha, a)$ vektörü $\lambda_1^* \leq N\max(XA^{-w}, YA) = NYA$ sınırını verir. Dolayısıyla @thm:dgeo-dual-minima gereğince $\lambda_N \geq \frac1{NYA}$ olur. @cor:dgeo-second-general ile şu elde edilir:
$$ \lambda_1^n \leq \lambda_1 \cdots \lambda_{N-1} \leq \frac{C}{XY^n\lambda_N} \leq \frac{C\,YA}{XY^n} = C\,A^{-w}Y^{-n} . $$
Bu son $C$ ile $Y = C^{1/n}A^{-w/n}$ seçin. O zaman $\lambda_1 \leq 1$ olur ve $|q| \leq X = C\,A^{w+1-w/n}$ ile $|q\alpha - p|_\infty \leq Y = C\,A^{-w/n}$ koşullarını sağlayan $(q, p) \neq (0, 0)$ vardır. Büyük $A$ için $Y < 1$, dolayısıyla $q \neq 0$ olur. $q > 0$ alabiliriz. Üslerin oranı $l(w) = \frac{w/n}{w + 1 - w/n} = \frac{w}{(n-1)w + n}$ olur, dolayısıyla $\max_i\lVert q\alpha_i \rVert \leq Cq^{-l(w)}$ elde edilir. $A$, $\infty$'a giderken hatalar $0$'a yakınsar. Sonsuz çoklukta $q$ ortaya çıkıyorsa $\lambda \geq l(w)$ olur. Aksi hâlde hatası $0$ olan bir $q$ vardır, dolayısıyla $\alpha \in \mathbb{Q}^n$ ve $\lambda = \infty$ olur. $w \to \omega$ alın.

*Sağ eşitsizlik.* $\omega$'nın sonlu olduğunu varsayabiliriz. $0 < l < \lambda$ olsun. En az bir $p$ için $|q\alpha - p|_\infty \leq q^{-l}$ koşulunu sağlayan sonsuz çoklukta $q \geq 1$ vardır. Böyle bir $q$ için $X = Yq^{1+l}$ alın. $\Lambda$ kafesinin $(q, q\alpha - p)$ vektörü $\lambda_1 \leq \max(q/X, q^{-l}/Y) = q^{-l}/Y$ sınırını verir. Dolayısıyla $\lambda_N^* \geq Yq^l$ olur. $\operatorname{vol} K^* \geq C/(XY^n)$ olduğundan, $K^*$ ve $\Lambda^*$ için aynı adımlar $(\lambda_1^*)^n \leq C\,XY^n/(Yq^l) = C\,q\,Y^n$ verir. $Y$'yi $C\,q\,Y^n = 1$ olacak şekilde seçin. O zaman $\lambda_1^* \leq 1$ olur ve $K^*$, $|y_0| \leq \frac1X$, $|y_i| \leq \frac1Y$ kutusunun içinde kaldığından, $|a|_\infty \leq \frac1Y = C\,q^{1/n}$ ve $|r - a \cdot \alpha| \leq \frac1X = C\,q^{1/n - 1 - l}$ koşullarını sağlayan $(r, a) \neq (0, 0)$ vardır. Büyük $q$ için ikinci sınır $1$'in altındadır, dolayısıyla $a \neq 0$ olur. Bu sınır $C(q^{1/n})^{-(nl + n - 1)}$ sayısıdır, dolayısıyla $\lVert a \cdot \alpha \rVert \leq C|a|_\infty^{-(nl+n-1)}$ olur. $\omega$ sonlu olduğundan hiçbir $a \neq 0$ için $\lVert a \cdot \alpha \rVert = 0$ olmaz. Demek ki $q$, $\infty$'a giderken sonsuz çoklukta $a$ ortaya çıkar ve $\omega \geq nl + n - 1$ olur. $l \to \lambda$ alın.
:::

$n = 2$ için eşitsizlikler $\frac{\omega}{\omega + 2} \leq \lambda \leq \frac{\omega - 1}2$ der. Her iki uç değer de her $\omega \geq 2$ için ortaya çıkar [@jarnik1936]. @exr:dgeo-khinchin-ends bunun bir kısmını ispatlar.

## Devrik sistemler

::: corollary cor:dgeo-bad-transpose (Devrik matris) {lean="none: Mathlib has no badly approximable matrices"}
Gerçek bir $A$ matrisi, ancak ve ancak $A^{\mathsf T}$ kötü yaklaşılabilir ise kötü yaklaşılabilirdir.
:::

::: proof
Bir yönü ispatlamak yeterlidir. $A$'nın $n$ satırı ve $m$ sütunu olsun, $N = m + n$ olsun ve $\delta$, @lem:dgeo-bad-box içindeki gibi olsun. $T \geq 1$ için $K_T$, $\mathbb{R}^m \times \mathbb{R}^n$ içindeki $|x|_\infty \leq T^n$, $|y|_\infty \leq T^{-m}$ kutusu olsun. Hacmi $2^N$ olur. Lemma, @eq:dgeo-lattice-of-system ile verilen kafes için $\lambda_1(K_T, \Lambda_A) \geq \delta$ olduğunu söyler. @cor:dgeo-second-general gereğince $\lambda_N(K_T, \Lambda_A) \leq M$ olur; burada $M = C_N2^{-N}\delta^{1-N}$ sayısıdır. Dolayısıyla $K_T^*$ cisminin $\Lambda_A^*$ üzerindeki ilk minimumu, @thm:dgeo-dual-minima gereğince en az $\frac1M$ olur. @eq:dgeo-two-lattices içindeki gibi, $\Lambda_A^* = \{ (r - A^{\mathsf T}s, s) : r \in \mathbb{Z}^m, s \in \mathbb{Z}^n \}$ olur. @prop:dgeo-polar gereğince $K_T^*$ cismi $\frac1NK'$ kümesini içerir; burada $K'$, $|x|_\infty \leq T^{-n}$, $|y|_\infty \leq T^m$ kutusudur. Dolayısıyla $(r, s) \neq (0, 0)$ için $T^{-m}|s|_\infty$ ve $T^n|A^{\mathsf T}s - r|_\infty$ sayılarının maksimumu en az $\frac1{MN}$ olur. Bu, $m$ satırı ve $n$ sütunu olan $A^{\mathsf T}$ için @lem:dgeo-bad-box içindeki koşuldur.
:::

@thm:dgeo-perron gereğince, $1, \alpha_1, \dots, \alpha_n$ gerçek bir sayı cisminin tabanı ise $\alpha$ bir kötü yaklaşılabilir vektördür. Demek ki her $n$ için $\frac1n$ üssü olabilecek en iyi üstür. $\alpha = (\sqrt[3]2, \sqrt[3]4)$ için $\sqrt q\max_i\lVert q\alpha_i \rVert$ ifadesinin $q < 3 \cdot 10^5$ aralığındaki en küçük değeri $0.295\ldots$ olur ve bu değer $q = 46$ için alınır.

::: check chk:dgeo-transference
1. $\frac{x^2}4 + y^2 \leq 1$ elipsinin kutupsal cismini bulun.
2. $\Lambda = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 1)$ olsun. $\Lambda^*$ kafesinin bir tabanını ve eş hacmini bulun.
3. $\lambda(\alpha)$ için $n = 2$ durumunda $\omega(\alpha) = 3$ eşitliğinden hangi sınırlar çıkar?
:::
