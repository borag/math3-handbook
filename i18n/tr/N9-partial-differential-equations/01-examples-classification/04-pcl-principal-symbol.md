---
title: "Daha çok değişken"
source: content/N9-partial-differential-equations/01-examples-classification/04-pcl-principal-symbol.md
source_hash: "e1b96fd0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ değişkende $2$. mertebeden bir doğrusal denklem şudur:
$$ Lu = \sum_{i,j=1}^{n} a_{ij}(x) u_{x_i x_j} + \sum_{i=1}^{n} b_i(x) u_{x_i} + c(x) u = f(x) , \qquad x \in U \subseteq \mathbb{R}^n . $$ {#eq:pcl-linear-n}
$u \in C^2$ için türevlerin sırası önemli değildir, dolayısıyla $a_{ij}$ yerine $\frac12 (a_{ij} + a_{ji})$ koyabiliriz. Bundan sonra $a_{ij} = a_{ji}$'dir. Zaman, değişkenlerden biri olabilir.

## Baş sembol

::: definition def:pcl-symbol (Baş sembol)
$L = \sum_{|\alpha| \le m} a_\alpha(x) D^\alpha$, $U$ üzerinde $m$ mertebeli bir doğrusal operatör olsun. Aşağıdaki fonksiyona $L$'nin **baş sembol**ü (principal symbol) denir:
$$ \sigma(x, \xi) = \sum_{|\alpha| = m} a_\alpha(x) \xi^\alpha , \qquad x \in U , \ \xi \in \mathbb{R}^n , \quad \xi^\alpha = \xi_1^{\alpha_1} \cdots \xi_n^{\alpha_n} . $$
:::

::: lean def:pcl-symbol
:::

Sembol, en yüksek mertebeli terimlerde $\partial_{x_j}$ yerine $\xi_j$ sayısını koyar. Bazı kitaplar $i \xi_j$ kullanır; bu, $\sigma$'yı $i^m$ ile çarpar. @eq:pcl-linear-n için sembol, matrisi $M(x) = (a_{ij}(x))$ olan $\sigma(x, \xi) = \sum a_{ij}(x) \xi_i \xi_j$ kuadratik formudur. $M(x)$ gerçek ve simetrik olduğundan özdeğerleri gerçektir.

::: definition def:pcl-types-n ($n$ değişkende tipler)
$n \ge 2$ olsun. Bir $x$ noktasında $n_+$, $n_-$ ve $n_0$, $M(x)$'in sırasıyla pozitif, negatif ve sıfır olan özdeğerlerinin, katlılıkla sayılmış sayıları olsun. @eq:pcl-linear-n denklemi

1. $n_+ = n$ ya da $n_- = n$ ise $x$'te eliptiktir;
2. $n_0 = 0$ ise ve $n_+$ ile $n_-$'den biri $1$, öteki $n - 1$ ise $x$'te hiperboliktir;
3. $n_0 = 1$ ise ve öteki $n - 1$ özdeğerin işareti aynıysa $x$'te paraboliktir.
:::

::: lean def:pcl-types-n
:::

$n = 2$ için iki özdeğerin çarpımı $\det M = ac - b^2$'dir, dolayısıyla buradaki tanım ile @def:pcl-types uyuşur. $n \ge 3$ için bu üç tipin hiçbirinden olmayan denklemler vardır, örneğin işaretleri $(+, +, -, -)$ olanlar. Herhangi bir $m$ mertebeli bir operatöre, bütün gerçek $\xi \ne 0$ için $\sigma(x, \xi) \ne 0$ ise $x$'te eliptik denir. $m = 2$ ve $n \ge 2$ için bu yine 1. maddedir, çünkü $0$ dışında gerçek sıfırı olmayan bir kuadratik form tek bir işaret taşır.

::: remark rem:pcl-parabolic (Parabolik durumda 1 mertebeli terim)
$k \Delta u - u_t = 0$ ısı denkleminin özdeğerleri $k, \dots, k, 0$'dır. $(x, t)$ değişkenlerinde $u_{xx} = 0$ denkleminin işaretleri de $(+, 0)$'dır. Onu dışarıda bırakmak için birçok kitap ayrıca, sıfır özdeğerinin yönünde $1$ mertebeli türevin de denklemde bulunmasını ister.
:::

::: proposition prop:pcl-sylvester (İşaret sayıları ve normal biçimler) {lean="none: Mathlib has no Sylvester law of inertia for real quadratic forms with the numbers of positive and negative eigenvalues"}
1. Jacobi matrisi tersinir olan, $C^2$ sınıfından bir $y = y(x)$ değişken değiştirmesi, bir noktada $n_+$, $n_-$ ve $n_0$'ı değiştirmez.
2. $a_{ij}$'ler sabitse, @eq:pcl-linear-n denklemini şu biçime getiren tersinir bir doğrusal değişken değiştirme vardır:
$$ v_{y_1 y_1} + \dots + v_{y_p y_p} - v_{y_{p+1} y_{p+1}} - \dots - v_{y_{p+q} y_{p+q}} + \text{terimler, mertebesi en çok } 1 = f , $$
burada $p = n_+$ ve $q = n_-$'dir.
:::

::: proof
Madde 1. Kısım 1.3'teki gibi zincir kuralı, $J = (\partial y_k / \partial x_i)$ olmak üzere, yeni matris olarak $J M J^{\mathsf T}$'yi verir. Bu, aynı kuadratik formun başka bir tabandaki matrisidir. Sylvester'ın eylemsizlik yasası (@thm:form-sylvester) gereğince pozitif, negatif ve sıfır karelerin sayıları tabana bağlı değildir. Özvektörlerden oluşan bir ortonormal tabanda bu sayılar $n_+$, $n_-$ ve $n_0$'dır.

Madde 2. @thm:spectral-real gereğince, $O$ ortogonal bir matris ve $\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$ olmak üzere $M = O \Lambda O^{\mathsf T}$'dir. Özdeğerleri, pozitif olanlar başta, sıfırlar sonda olacak biçimde sıralayın. $\lambda_k \ne 0$ ise $s_k = |\lambda_k|^{-1/2}$, $\lambda_k = 0$ ise $s_k = 1$ olsun. $S = \operatorname{diag}(s_k)$ ve $y = S O^{\mathsf T} x$ ile yeni matris $S O^{\mathsf T} M O S = S \Lambda S$'dir; bunun köşegenindeki elemanlar $1$, $-1$ ve $0$'dır. $y$'nin ikinci türevleri $0$'dır.
:::

Katsayılar $x$'e bağlı olduğunda 2. madde yalnızca bir noktada işler. $n \ge 3$ için, bir noktanın yakınında normal biçimi veren bir değişken değiştirme genel olarak yoktur.

::: example ex:pcl-three (Üç değişkende bir sembol)
$\mathbb{R}^3$'te $u_{xy} + u_{yz} + u_{zx} = 0$ denklemini $2$ ile çarpın. O zaman şu elde edilir:
$$ M = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix} . $$
$M + I$ matrisinin bütün elemanları $1$'dir, dolayısıyla $(1, 1, 1)$ vektörüyle $3$ özdeğeri ve katlılığı $2$ olan $0$ özdeğeri vardır. Demek ki $M$'nin özdeğerleri $2, -1, -1$'dir ve denklem hiperboliktir. $\frac{1}{\sqrt 3}(1, 1, 1)$ ile başlayan bir ortonormal tabanın $(\tau, y_2, y_3)$ koordinatlarında denklem $2 v_{\tau\tau} - v_{y_2 y_2} - v_{y_3 y_3} = 0$'dır. Bu, zamanı $\tau$ ve hızı $1/\sqrt 2$ olan bir dalga denklemidir.
:::

## Karakteristik yüzeyler

$\varphi \in C^2(U)$ ve $S$ üzerinde $\nabla \varphi \ne 0$ olmak üzere $S = \{ x \in U : \varphi(x) = 0 \}$ olsun. $S$'nin bir $x$ noktasındaki normali $\nu = \nabla \varphi(x) / |\nabla \varphi(x)|$'tir.

::: definition def:pcl-characteristic-surface (Karakteristik yüzey)
$L$, baş sembolü $\sigma$ olan $m$ mertebeli bir doğrusal operatör olsun. $\sigma(x, \nabla \varphi(x)) = 0$ ise $S$ yüzeyi bir $x \in S$ noktasında $L$ için karakteristiktir. Bu, $S$'nin her noktasında geçerliyse $S$'ye **karakteristik yüzey** (characteristic surface) denir; hiçbir noktada geçerli değilse $S$ karakteristik olmayan bir yüzeydir.
:::

::: lean def:pcl-characteristic-surface
:::

$\sigma(x, s\xi) = s^m \sigma(x, \xi)$ olduğundan $\varphi$ fonksiyonu değil, yalnızca normalin yönü önemlidir.

::: example ex:pcl-characteristic-models (Model denklemler)
Tanım gereği eliptik bir operatörün karakteristik yüzeyi yoktur. $\partial_t - k\Delta$ ısı operatörü için sembol $-k |\xi|^2$'dir; burada $\xi$, normalin uzay yönlerindeki parçasıdır. Sembol yalnızca $\xi = 0$ için $0$'dır, dolayısıyla karakteristik yüzeyler $t = \text{sabit}$ düzlemlerinin parçalarıdır. $\partial_t^2 - c^2 \Delta$ dalga operatörü için koşul $\varphi_t^2 = c^2 |\nabla \varphi|^2$'dir. $|\omega| = 1$ olmak üzere $\omega \cdot x - ct = \text{sabit}$ düzlemleri bu koşulu sağlar; tepesi çıkarılmış $|x - x_0| = \pm c(t - t_0)$ konileri de sağlar.
:::

$u$'nun $S$ üzerindeki Cauchy verileri, $u$ ve onun $S$ üzerindeki $\partial_\nu u = \nabla u \cdot \nu$ normal türevidir. Bunlar ve denklem, $u$'nun $S$ üzerindeki ikinci türevlerini verir mi?

::: proposition prop:pcl-cauchy-data (Cauchy verileri ve ikinci türevler) {lean="none: Mathlib has no Cauchy data on a hypersurface and no computation of second derivatives from them"}
@eq:pcl-linear-n denkleminin katsayıları ve $f$, $S$'nin bir $P$ noktasının yakınında sürekli olsun.

1. $S$, $P$'de karakteristik olmasın ve $u$ ile $w$, $P$ yakınında $C^2$ sınıfından, $S$ üzerindeki Cauchy verileri aynı olan çözümler olsun. O zaman $P$'deki bütün ikinci türevleri eşittir.
2. $S$, $P$'de karakteristikse, $S$ üzerindeki Cauchy verileri sıfır olan, $(Lz)(P) = 0$ olan ve $P$'deki ikinci türevlerinin en az biri $0$'dan farklı olan $C^2$ sınıfından bir $z$ fonksiyonu vardır. Demek ki veriler ve $P$'deki denklem oradaki ikinci türevleri vermez.
:::

::: proof
İspatı $S = \{ x_n = 0 \}$ düzlemi için veriyoruz. @exr:pcl-cauchy-data eğri bir yüzeyi ele alır.

Madde 1. $z = u - w$ olsun. O zaman $S$ üzerinde $z = 0$ ve $z_{x_n} = 0$'dır. Bu iki fonksiyonun $S$ boyunca türevleri $0$'dır, dolayısıyla $S$ üzerinde bütün $i$'ler için $z_{x_i} = 0$ olur. Ayrıca $S$ üzerinde, $(n, n)$ dışındaki bütün $(i, j)$ ikilileri için $z_{x_i x_j} = 0$'dır. $P$'de $Lz = 0$ denklemi $a_{nn}(P) z_{x_n x_n}(P) = 0$'a dönüşür. Burada, $e_n$ $S$'nin normali olmak üzere, $a_{nn}(P) = \sigma(P, e_n) \ne 0$'dır. Demek ki $z_{x_n x_n}(P) = 0$ olur.

Madde 2. $z = x_n^2$ olsun. O zaman $S$ üzerinde $z = z_{x_n} = 0$ ve $(Lz)(P) = 2 a_{nn}(P) = 2\sigma(P, e_n) = 0$'dır, ama $z_{x_n x_n} = 2$'dir.
:::

2\. maddede denklem, veriler üzerinde bir koşuldur. $t = 0$ üzerinde ısı denklemi için $u(x, 0) = g(x)$ ve $u_t(x, 0) = h(x)$ verileri $h = k \Delta g$'yi sağlamalıdır. $t = 0$ üzerinde dalga denklemi için iki veri de serbesttir.

::: check chk:pcl-symbol
1. $\mathbb{R}^3$'te $u_{xx} + u_{yy} + 2 u_{zz} + 4 u_{xy} = 0$ denkleminin tipini bulun.
2. $y = 0$ doğrusu $y u_{xx} + u_{yy} = 0$ Tricomi denklemi için karakteristik midir?
3. $\partial_t^2 + \Delta^2$ levha operatörünün baş sembolü nedir? Hangi düzlemler karakteristiktir?
:::
