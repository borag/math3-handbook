---
title: "Dual uzaylar"
source: content/N7-functional-analysis/03-bounded-operators/04-bop-dual.md
source_hash: "c7be0cc6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$ üzerinde sınırlı bir doğrusal fonksiyonel, $X$'ten $\mathbb{R}$'ye sınırlı bir doğrusal dönüşümdür. Doğrusal cebirde, bir $W$ vektör uzayı üzerindeki bütün doğrusal fonksiyonellerden oluşan bir $W^*$ dual uzayı zaten vardır (@def:dual-space). Bir normlu uzayda yalnızca sınırlı olanları tutarız.

::: definition def:bop-dual (Normlu uzayın duali)
$X$ bir normlu uzay olsun. $X$ üzerindeki sınırlı doğrusal fonksiyonellerin $X^* = B(X, \mathbb{R})$ uzayına $X$'in duali ya da **normlu uzayın duali** (dual of a normed space) denir. Bir $f \in X^*$ için **fonksiyonelin normu** (norm of a functional), onun operatör normudur:
$$ \lVert f \rVert = \sup \{ |f(x)| : x \in X, \ \lVert x \rVert \le 1 \} . $$
:::

::: lean def:bop-dual
:::

Sonlu boyutta her doğrusal fonksiyonel sınırlıdır, dolayısıyla $X^*$, A2'deki dual uzayın bir normla donatılmış hâlidir. Sonsuz boyutta iki uzay farklıdır. Sup normlu $c_{00}$ üzerinde $f(x) = \sum_k k \, x_k$ fonksiyoneli doğrusaldır, çünkü her toplam sonludur. Sınırlı değildir, çünkü $\lVert e_k \rVert_\infty = 1$ iken $f(e_k) = k$'dir. Bir Hamel tabanı, sonsuz boyutlu her normlu uzay üzerinde böyle bir fonksiyonel verir (@exr:bop-unbounded-functional).

::: proposition prop:bop-dual-complete (Dual tamdır)
Her $X$ normlu uzayı için, fonksiyonelin normuyla birlikte $X^*$ duali bir Banach uzayıdır.
:::

::: proof
$\mathbb{R}$ uzayı tamdır, dolayısıyla bu, $Y = \mathbb{R}$ ile @thm:bop-complete teoreminin 1. maddesidir.
:::

::: lean prop:bop-dual-complete
:::

$X$ uzayı tam olmak zorunda değildir. Örneğin sup normlu $c_{00}$ tam değildir, ama duali bir Banach uzayıdır. Aşağıda bu dualin $\ell^1$ olduğunu buluyoruz.

## $c_0$ uzayının duali

Her $a \in \ell^1$, $c_0$ üzerinde bir $\varphi_a(x) = \sum_k a_k x_k$ fonksiyoneli verir. N3, $c_0$ üzerindeki her fonksiyonelin bu biçimde olduğunu ve $\lVert \varphi_a \rVert = \lVert a \rVert_1$ olduğunu ispatladı (@exr:nsp-dual-c0). Demek ki $a \mapsto \varphi_a$, $\ell^1$'den $c_0^*$ üzerine normu koruyan doğrusal birebir örten bir dönüşümdür. Kısım 3.7 böyle bir dönüşüme izometrik izomorfizma der. Bu anlamda $c_0^* = \ell^1$'dir.

$\varphi_a$'nın normu, ulaşılması gerekmeyen bir supremumdur. $a_1, \dots, a_n$'nin işaretlerinden oluşan ve sıfırlarla devam eden $x$ dizisi için $\lVert x \rVert_\infty = 1$ ve $\varphi_a(x) = \sum_{k \le n} |a_k|$ olur. $n \to \infty$ iken bu değerler $\lVert a \rVert_1$'e yakınsar. Bütün $a_k$'lerin işaretlerinden oluşan dizi hemen $\lVert a \rVert_1$'i verirdi, ama sonsuz çoklukta $a_k \ne 0$ iken bu dizi $c_0$ içinde değildir.

::: example ex:bop-dual-c0 ($c_0$ üzerinde bir fonksiyonel)
$a_k = (-1)^{k+1}/k^2$ olsun. O zaman $\lVert \varphi_a \rVert = \sum_k 1/k^2 = \pi^2/6 \approx 1.645$ olur. $x^{(n)} = (1, -1, 1, \dots, \pm 1, 0, 0, \ldots)$ işaret dizileri, $\pi^2/6$'ya yakınsayan $\varphi_a(x^{(n)}) = \sum_{k \le n} 1/k^2$ değerlerini verir. @fig:bop-dual-c0 içindeki resim $a$ ve $x^{(6)}$ dizilerini gösteriyor.
:::

::: figure fig:bop-dual-c0 {fig=n7-bop-dual-c0 width=0.8}
$\ell^1$'in $a_k = (-1)^{k+1}/k^2$ dizisi (çubuklarla) ve $c_0$'ın, $k \le 6$ için $\pm 1$, sonra $0$ olan $x^{(6)}$ işaret dizisi. $\sum a_k x^{(6)}_k = \sum_{k \le 6} 1/k^2 \approx 1.491$ toplamı $\lVert a \rVert_1 = \pi^2/6$'ya yakındır.
:::

$c_{00}$, $c_0$ içinde yoğun olduğundan, $c_{00}$ üzerindeki her sınırlı fonksiyonelin $c_0$'a tek bir sınırlı genişlemesi vardır ve bunun normu aynıdır. Demek ki $c_{00}^*$ da $\ell^1$'dir.

## $\ell^1$ ve $\ell^p$ uzaylarının dualleri

Öteki $\ell^p$ uzayları için eşleme aynıdır: $\varphi_b(x) = \sum_k b_k x_k$. Her seferinde fonksiyonel $b_k = \varphi(e_k)$ değerleriyle belirlenir ve yapılacak iş, $b$'nin normunu $\varphi$'nin normundan bulmaktır.

::: theorem thm:bop-dual-ell1 ($\ell^1$ uzayının duali)
$b \mapsto \varphi_b$ dönüşümü, $\ell^\infty$'dan $(\ell^1)^*$ üzerine doğrusal birebir örten bir dönüşümdür ve $\lVert \varphi_b \rVert = \lVert b \rVert_\infty$ olur.
:::

::: proof
$b \in \ell^\infty$ ve $x \in \ell^1$ için $|\varphi_b(x)| \le \sum_k |b_k| |x_k| \le \lVert b \rVert_\infty \lVert x \rVert_1$ olur. Demek ki $\varphi_b \in (\ell^1)^*$ ve $\lVert \varphi_b \rVert \le \lVert b \rVert_\infty$ olur. Ayrıca $\varphi_b(e_k) = b_k$ ve $\lVert e_k \rVert_1 = 1$'dir, dolayısıyla her $k$ için $\lVert \varphi_b \rVert \ge |b_k|$ olur. Demek ki $\lVert \varphi_b \rVert = \lVert b \rVert_\infty$ olur ve dönüşüm birebirdir.

$\varphi \in (\ell^1)^*$ ve $b_k = \varphi(e_k)$ olsun. O zaman $|b_k| \le \lVert \varphi \rVert$, dolayısıyla $b \in \ell^\infty$ olur. $\varphi$ ve $\varphi_b$ fonksiyonelleri her $e_k$'de, dolayısıyla $c_{00}$ üzerinde çakışır. Toplanabilir bir serinin kuyrukları $0$'a yakınsadığından $c_{00}$ uzayı $\ell^1$ içinde yoğundur. Yoğun bir kümede çakışan iki sınırlı fonksiyonel her yerde çakışır, dolayısıyla $\varphi = \varphi_b$ olur.
:::

::: lean thm:bop-dual-ell1
:::

::: theorem thm:bop-dual-ellp ($\ell^p$ uzayının duali)
$1 < p < \infty$ olsun ve $q$, $1/p + 1/q = 1$ eşitliğini sağlasın. $b \mapsto \varphi_b$ dönüşümü, $\ell^q$'dan $(\ell^p)^*$ üzerine doğrusal birebir örten bir dönüşümdür ve $\lVert \varphi_b \rVert = \lVert b \rVert_q$ olur.
:::

::: proof
$b \in \ell^q$ ve $x \in \ell^p$ için, toplamlar için Hölder eşitsizliği (sayma ölçüsüyle @thm:lsp-holder) $|\varphi_b(x)| \le \lVert b \rVert_q \lVert x \rVert_p$ verir. Demek ki $\varphi_b \in (\ell^p)^*$ ve $\lVert \varphi_b \rVert \le \lVert b \rVert_q$ olur.

$\varphi \in (\ell^p)^*$ ve $b_k = \varphi(e_k)$ olsun. $N$'yi sabitleyin ve $k \le N$ için $x_k = \operatorname{sgn}(b_k) |b_k|^{q-1}$, $k > N$ için $x_k = 0$ olsun. O zaman $(q - 1) p = q$ olur, dolayısıyla şunlar geçerlidir:
$$ \varphi(x) = \sum_{k \le N} |b_k|^q = s_N , \qquad \lVert x \rVert_p = \Big( \sum_{k \le N} |b_k|^{(q-1) p} \Big)^{1/p} = s_N^{1/p} . $$
$\varphi(x) \le \lVert \varphi \rVert \, \lVert x \rVert_p$ sınırı $s_N \le \lVert \varphi \rVert s_N^{1/p}$ verir. $s_N > 0$ ise $s_N^{1/p}$ ile bölerek $s_N^{1/q} \le \lVert \varphi \rVert$ elde edin. $N \to \infty$ alın: $b \in \ell^q$ ve $\lVert b \rVert_q \le \lVert \varphi \rVert$ olur. @thm:bop-dual-ell1 teoreminin ispatındaki gibi $\varphi$ ve $\varphi_b$, $p < \infty$ için $\ell^p$ içinde yoğun olan $c_{00}$ üzerinde çakışır. Demek ki $\varphi = \varphi_b$ olur.

Herhangi bir $b \in \ell^q$ ile $\varphi = \varphi_b$ için bu $\lVert b \rVert_q \le \lVert \varphi_b \rVert$ verir. İlk paragrafla birlikte $\lVert \varphi_b \rVert = \lVert b \rVert_q$ olur, dolayısıyla dönüşüm birebirdir.
:::

::: lean thm:bop-dual-ellp
:::

İspattaki $x$ test vektörü, Hölder eşitsizliğinin eşitlik durumudur. $p = 2$ için bu, $b$'nin kendisidir ve teorem $\ell^2$ üzerindeki her fonksiyonelin $x \mapsto \langle x, b \rangle$ olduğunu söyler. Bu, $\ell^2$ için Riesz-Fréchet teoremidir (@thm:hilb-riesz-frechet) ve N6 onu $L^2(\mu)$ için ispatladı (@prop:lsp-l2-functional).

::: example ex:bop-harmonic-functional (Bir dizi, üç norm)
$b_k = 1/k$ ve $\varphi(x) = \sum_k x_k/k$ olsun. $\ell^2$ üzerinde $\lVert \varphi \rVert = \lVert b \rVert_2 = (\sum_k 1/k^2)^{1/2} = \pi/\sqrt6 \approx 1.283$'tür ve bu değere $x = b$'de ulaşılır. $\ell^1$ üzerinde $\lVert \varphi \rVert = \lVert b \rVert_\infty = 1$'dir ve bu değere $e_1$'de ulaşılır. $c_0$ üzerinde toplam sınırlı bir fonksiyonel tanımlamaz, çünkü $b \notin \ell^1$'dir. $c_0$ içindeki $x_k = 1/\log(k + 1)$ için seri ıraksar.
:::

$\ell^\infty$ uzayı listede yoktur. Duali aynı eşleşme yoluyla $\ell^1$'i içerir, ama ondan daha büyüktür. Bölüm 4, $\ell^\infty$ üzerinde, $c$ üzerindeki limiti genişleten bir fonksiyonel kurar ve bu fonksiyonel $\varphi_b$ biçiminde değildir. $L^p(\mu)$ uzayları için, $1 \le p < \infty$ ve $\sigma$-sonlu bir $\mu$ ile $L^p$'nin duali $L^q$'dur. İspat N6'daki Radon-Nikodym teoremini kullanır ve onu Bölüm 6 verir.

::: check chk:bop-dual
1. $x \mapsto x_1 - 2 x_2 + 3 x_3$ fonksiyonelinin $\ell^1$, $\ell^2$ ve $c_0$ üzerindeki normunu bulun.
2. $\varphi(x) = \sum_k 2^{-k} x_k$ olsun. $\lVert \varphi \rVert$ değerini $\ell^1$, $\ell^2$ ve $c_0$ üzerinde bulun. Bu üç normdan hangilerine ulaşılır?
3. @thm:bop-dual-ellp teoreminin ispatında $p < \infty$ koşulunu nerede kullanırız?
:::
