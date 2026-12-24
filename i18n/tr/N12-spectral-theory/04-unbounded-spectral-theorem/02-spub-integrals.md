---
title: Sınırsız fonksiyonların integralleri
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/02-spub-integrals.md
source_hash: "beaeb45e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$E$, $\mathbb{R}$, $\mathbb{C}$ ya da $\mathbb{R}^n$ üzerinde izdüşüm değerli bir ölçü (@def:spbd-pvm), spektral ölçüleri $\mu_x(\Omega) = \langle x, E(\Omega) x \rangle = \lVert E(\Omega) x \rVert^2$ olsun. Bölüm 3, $\mathbb{R}$ ve $\mathbb{C}$ üzerinde çalışır; $\mathbb{R}^n$ üzerinde tanımlar ve ispatlar aynıdır. @prop:spbd-pvm-integral gereğince sınırlı bir $f$ Borel fonksiyonunun, şu eşitliği sağlayan bir $I(f) = \int f \, dE \in B(\mathcal{H})$ integrali vardır:
$$ \lVert I(f) x \rVert^2 = \int |f|^2 \, d\mu_x . $$ {#eq:spub-bounded-norm}
Sınırsız $f$ için sağ taraf sonsuz olabilir ve $I(f)$'nin nerede tanımlanabileceğini söyler. İki olgu sık sık kullanılır. Birincisi, sınırlı $g$ için $E(\Omega) I(g) = I(\chi_\Omega g)$'dir, dolayısıyla @eq:spub-bounded-norm gereğince şu geçerlidir:
$$ \mu_{I(g) x}(\Omega) = \lVert I(\chi_\Omega g) x \rVert^2 = \int_\Omega |g|^2 \, d\mu_x , \qquad \text{yani} \qquad d\mu_{I(g) x} = |g|^2 \, d\mu_x . $$ {#eq:spub-measure-change}
İkincisi, $\mu_{x + y}(\Omega) = \lVert E(\Omega) x + E(\Omega) y \rVert^2 \le 2 \mu_x(\Omega) + 2 \mu_y(\Omega)$ olur.

::: proposition prop:spub-integral (Sınırsız bir fonksiyonun integrali)
$f$, karmaşık değerli ve her yerde sonlu bir Borel fonksiyonu olsun ve $D_f = \{ x \in \mathcal{H} : \int |f|^2 \, d\mu_x < \infty \}$ olsun.

1. $D_f$ yoğun bir alt uzaydır. $\Omega_n = \{ |f| \le n \}$ ve $f_n = f \chi_{\Omega_n}$ olsun. $x \in D_f$ için $I(f) x = \lim_n I(f_n) x$ limiti vardır ve $D(I(f)) = D_f$ üzerindeki $I(f) = \int f \, dE$ operatörü şunları sağlar:
$$ \lVert I(f) x \rVert^2 = \int |f|^2 \, d\mu_x , \qquad \langle x, I(f) x \rangle = \int f \, d\mu_x . $$ {#eq:spub-unbounded-norm}
2. $I(f)$ kapalıdır, $I(f)^* = I(\overline f)$'dir ve $x \in D_f = D(I(f)^*)$ için $\lVert I(f) x \rVert = \lVert I(f)^* x \rVert$'dir. Demek ki $I(f)$ normaldir ve $f$ gerçek olduğunda öz-eşleniktir.
3. $g$ sınırlıysa $I(f) I(g) = I(f g)$ ve $I(g) I(f) \subset I(f g)$ olur. Bir $c$ sabiti için $I(f) + c = I(f + c)$'dir.
4. Her $g$ Borel fonksiyonu için $I(f) + I(g) \subset I(f + g)$ ve $D(I(f) I(g)) = D_g \cap D_{fg}$ ile $I(f) I(g) \subset I(f g)$ olur.
:::

::: proof
*1. madde.* Yukarıdaki ikinci olgu gereğince $D_f$ bir alt uzaydır. $x \in \mathcal{H}$ olsun. $g = \chi_{\Omega_n}$ ile @eq:spub-measure-change gereğince $\int |f|^2 \, d\mu_{E(\Omega_n) x} = \int_{\Omega_n} |f|^2 \, d\mu_x \le n^2 \lVert x \rVert^2$ olur, dolayısıyla $E(\Omega_n) x \in D_f$'dir. $f$ sonlu olduğundan $\Omega_n$'ler uzayın tamamına artar ve @eq:spbd-pvm gereğince $E(\Omega_n) x \to x$ olur. Demek ki $D_f$ yoğundur.

$x \in D_f$ olsun. @eq:spub-bounded-norm gereğince $\lVert I(f_n) x - I(f_m) x \rVert^2 = \int |f_n - f_m|^2 \, d\mu_x$ olur. İntegrali alınan fonksiyon noktasal olarak $0$'a yakınsar ve en çok $|f|^2 \in L^1(\mu_x)$'dir, dolayısıyla baskın yakınsaklık (@thm:mct-dominated) gereğince $I(f_n) x$ bir Cauchy dizisidir. $I(f) x$ limiti $x$'e göre doğrusaldır ve $\lVert I(f) x \rVert^2 = \lim \int |f_n|^2 \, d\mu_x = \int |f|^2 \, d\mu_x$ olur. Ayrıca @prop:spbd-pvm-integral gereğince $\langle x, I(f_n) x \rangle = \int f_n \, d\mu_x$'tir ve $|f_n| \le |f| \le 1 + |f|^2$ olup $\mu_x$ sonlu olduğundan baskın yakınsaklık @eq:spub-unbounded-norm içindeki ikinci formülü verir.

*3. madde.* $x \in \mathcal{H}$ olsun. @eq:spub-measure-change gereğince $\int |f|^2 \, d\mu_{I(g) x} = \int |f g|^2 \, d\mu_x$ olur, dolayısıyla, ancak ve ancak $x \in D_{fg}$ ise $I(g) x \in D_f$'dir. Böyle $x$ için $I(f) I(g) x = \lim I(f_n) I(g) x = \lim I(f_n g) x$ olur. Şimdi $f_n g = (f g) \chi_{\Omega_n}$'dir. Hem $f_n g$ hem de $f g$'nin kesmeleri noktasal olarak $f g$'ye yakınsar ve $|f g|$ ile sınırlıdır, dolayısıyla @eq:spub-bounded-norm ve baskın yakınsaklık gereğince $I(f_n g) x \to I(f g) x$ olur. Demek ki $I(f) I(g) = I(f g)$'dir. $x \in D_f$ ise $|f g| \le \sup |g| \, |f|$ olduğundan $x \in D_{fg}$'dir ve $I(g) I(f) x = \lim I(g) I(f_n) x = \lim I(g f_n) x = I(f g) x$ olur. Sabitler için kural açıktır, çünkü $D_{f + c} = D_f$'dir ve sınırlı olarak $(f + c) \chi_{\Omega_n} - f_n - c \to 0$ olur.

*2. madde.* Tanım kümeleri $D_f$ olmak üzere $T = I(f)$ ve $S = I(\overline f)$ yazalım. $x, y \in D_f$ için @prop:spbd-pvm-integral gereğince $\langle S y, x \rangle = \lim \langle I(\overline{f_n}) y, x \rangle = \lim \langle y, I(f_n) x \rangle = \langle y, T x \rangle$'tir, dolayısıyla $S \subset T^*$ olur. Tersine, $y \in D(T^*)$ ve $z = T^* y$ olsun. Her $x$ için 3. madde $T E(\Omega_n) x = I(f_n) x$ verir, dolayısıyla $\langle E(\Omega_n) z, x \rangle = \langle y, T E(\Omega_n) x \rangle = \langle y, I(f_n) x \rangle = \langle I(\overline{f_n}) y, x \rangle$ olur. Buradan $I(\overline{f_n}) y = E(\Omega_n) z$ ve $\int_{\Omega_n} |f|^2 \, d\mu_y = \lVert E(\Omega_n) z \rVert^2 \le \lVert z \rVert^2$ olur. Monoton yakınsaklık (@thm:mct-monotone) gereğince $y \in D_f$'dir. Demek ki $T^* = S$'dir. $f$ yerine $\overline f$ ile aynı akıl yürütme $S^* = T$ verir, dolayısıyla $T$, bir eşlenik olarak, kapalıdır. Son olarak $x \in D_f$ için $\lVert T x \rVert^2 = \int |f|^2 \, d\mu_x = \lVert S x \rVert^2$ olur.

Madde 4, @exr:spub-integral-rules alıştırmasıdır.
:::

4\. maddedeki kapsamalar kesin olabilir. $f(\lambda) = \lambda$ ve $g(\lambda) = -\lambda$ ise $f + g = 0$'dır ve $I(f + g) = 0$ her yerde tanımlıdır, oysa $I(f) + I(g)$ yalnızca $D_f$ üzerinde tanımlıdır. $x$'in $D_f$ içinde olup olmadığı yalnızca $\mu_x$'in kuyruğuna bağlıdır. İki birim vektör bu ayrımın farklı taraflarında olabilir (@fig:spub-domain).

::: figure fig:spub-domain {fig=n12-spub-domain width=0.95}
@sec:spub-opening kısmındaki $A = \int \lambda \, dE$ operatörü için iki birim vektör, $x$ ve $y$. (a) $e^{-\lambda/2\pi} \lambda^{-1/2}$ ile orantılı olan $\mu_x$'in ve $(1 + \lambda)^{-5/2}$ ile orantılı olan $\mu_y$'nin yoğunlukları, logaritmik ölçekte. $\mu_y$'nin kuyruğu daha ağırdır. (b) $\int_0^\Lambda \lambda^2 \, d\mu$ kısmi integralleri. $x$ için yakınsarlar, dolayısıyla $x \in D(A)$'dır. $y$ için $\Lambda^{1/2}$ gibi büyürler, dolayısıyla $y \notin D(A)$'dır.
:::

::: pitfall
Karmaşık $\mu_{y, x}(\Omega) = \langle y, E(\Omega) x \rangle$ ölçüsü için $\langle y, I(f) x \rangle = \int f \, d\mu_{y, x}$ formülü, $x \in D_f$ ve her $y$ için geçerlidir (@exr:spub-integral-rules), ama öteki $x$'ler için $I(f) x$'i tanımlamaz. $x \notin D_f$ ise integral yine de birçok $y$ için var olabilir. @sec:spub-opening kısmındaki $E$ ve $f(\lambda) = \lambda$ için, $D_f$ içinde olmayan $\hat x(\xi) = (1 + \xi^2)^{-1}$'i ve $\hat y$'si kompakt destekli herhangi bir $y$'yi alın.
:::

::: check chk:spub-integrals
1. $E$, $\ell^2$ üzerinde köşegen bir operatörün $\mathbb{R}$ üzerindeki izdüşüm değerli ölçüsü, $E(\Omega) x = \sum_{n : n \in \Omega} x_n \delta_n$ olsun. $f(\lambda) = \lambda^2$ için $D_f$ ve $I(f)$'yi bulun.
2. $f$ sınırlı olduğunda $D_f = \mathcal{H}$ olduğunu ve o zaman $I(f)$'nin @prop:spbd-pvm-integral önermesindeki operatör olduğunu gösterin.
:::
