---
title: Spektral tipler
source: content/N12-spectral-theory/03-bounded-spectral-theorem/06-spbd-types.md
source_hash: "8ead6bee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}$ üzerinde sonlu bir $\mu$ Borel ölçüsü üç kısma ayrılır. @thm:radn-lebesgue-decomposition gereğince, Lebesgue ölçüsüne göre $\mu_{ac}$ mutlak sürekli ve $\mu_s$ tekil olmak üzere $\mu = \mu_{ac} + \mu_s$'dir. $\mu$'nün atomlarının $C$ kümesi sayılabilirdir, çünkü kütlesi $\frac1n$'den büyük olan en çok $n \mu(\mathbb{R})$ nokta vardır. $\mu_{pp}(\Omega) = \mu(\Omega \cap C)$ ve $\mu_{sc} = \mu_s - \mu_{pp}$ diyelim. O zaman $\mu_{sc}$ tekildir, atomu yoktur ve şu geçerlidir:
$$ \mu = \mu_{pp} + \mu_{ac} + \mu_{sc} . $$ {#eq:spbd-three-parts}
$\mathcal{H}$'nin vektörlerinin spektral ölçüleri $\mathcal{H}$'yi aynı biçimde ayırır. $E$, öz-eşlenik bir $A \in B(\mathcal{H})$'nin izdüşüm değerli ölçüsü olsun, yani $\mu_x(\Omega) = \lVert E(\Omega) x \rVert^2$ olsun; şöyle tanımlayalım:
$$ \begin{aligned} \mathcal{H}_{pp} &= \{ x : E(C) x = x \text{, sayılabilir bir küme için: } C \} , \\ \mathcal{H}_{ac} &= \{ x : E(N) x = 0 \text{, Lebesgue sıfır ölçülü her küme için: } N \} , \\ \mathcal{H}_{sc} &= \{ x : E(N) x = x \text{, sıfır ölçülü bir küme için: } N, \text{ ve } E(\{t\}) x = 0 \text{, her sayı için: } t \} . \end{aligned} $$
Demek ki $\mu_x$ atomların bir toplamı olduğunda $x \in \mathcal{H}_{pp}$, $\mu_x$ mutlak sürekli olduğunda $x \in \mathcal{H}_{ac}$, $\mu_x$ atomsuz ve tekil olduğunda $x \in \mathcal{H}_{sc}$ olur.

::: theorem thm:spbd-spectral-subspaces (Spektral alt uzaylar)
$\mathcal{H}_{pp}$, $\mathcal{H}_{ac}$ ve $\mathcal{H}_{sc}$, $A$'yı indirgeyen kapalı alt uzaylardır ve şu geçerlidir:
$$ \mathcal{H} = \mathcal{H}_{pp} \oplus \mathcal{H}_{ac} \oplus \mathcal{H}_{sc} . $$
$x$'in üç bileşeninin spektral ölçüleri $(\mu_x)_{pp}$, $(\mu_x)_{ac}$ ve $(\mu_x)_{sc}$'dir.
:::

::: proof
*Alt uzaylar.* $\mathcal{H}_{ac}$ çekirdeklerin bir kesişimidir. $E(C) x = x$ ve $E(C') y = y$ ise $E(C \cup C')$, $x$ ve $y$'yi sabit bırakır, çünkü $E(C \cup C') E(C) = E(C)$'dir. $E(C_n) x_n = x_n$ ile $x_n \to x$ ise $C = \bigcup_n C_n$ sayılabilirdir ve $E(C) x = x$ olur. Demek ki $\mathcal{H}_{pp}$ kapalı bir alt uzaydır; sıfır ölçülü kümelerin sayılabilir birleşimleri sıfır ölçülü olduğundan $\mathcal{H}_{sc}$ de aynı akıl yürütmeyle öyledir.

*Ortogonallik.* $C$ sayılabilir olmak üzere $E(C) x = x$ olsun. $y \in \mathcal{H}_{ac}$ ise $C$ sıfır ölçülü olduğundan $\langle x, y \rangle = \langle x, E(C) y \rangle = 0$'dır. $y \in \mathcal{H}_{sc}$ ise @eq:spbd-pvm gereğince $E(C) y = \sum_{t \in C} E(\{t\}) y = 0$ ve yine $\langle x, y \rangle = 0$ olur. $x \in \mathcal{H}_{ac}$ ve $N$ sıfır ölçülü olmak üzere $E(N) y = y$ ise $\langle x, y \rangle = \langle E(N) x, y \rangle = 0$ olur.

*Ayrışım.* $x \in \mathcal{H}$ olsun, $C$, $\mu_x$'in atomlarının kümesi olsun ve $N$, $(\mu_x)_s(\mathbb{R} \setminus N) = 0$ olan sıfır ölçülü bir küme olsun. $N$'nin yerine $N \setminus C$ koyun ve $R = \mathbb{R} \setminus (C \cup N)$ olsun. O zaman $x = E(C) x + E(N) x + E(R) x$'tir ve $E(\Omega') x$'in spektral ölçüsü $\Omega \mapsto \mu_x(\Omega \cap \Omega')$'dür. Demek ki $E(C) x$'in ölçüsü $(\mu_x)_{pp}$'dir ve $E(C) x$, $\mathcal{H}_{pp}$ içindedir. $E(N) x$'in ölçüsü, sıfır ölçülü $N$ kümesi üzerinde taşınan ve atomu olmayan $(\mu_x)_{sc}$'dir, dolayısıyla $E(N) x$, $\mathcal{H}_{sc}$ içindedir. $E(R) x$'in ölçüsü $(\mu_x)_{ac}$'dir, dolayısıyla $E(R) x$, $\mathcal{H}_{ac}$ içindedir.

*İndirgeme.* $E(\Omega)$, $A$ ile değişmelidir, dolayısıyla $A$ bu üç alt uzayın her birini kendi içine götürür. Öz-eşlenik bir operatörün kapalı değişmez bir alt uzayı, @sec:spbd-multiplication kısmındaki $\mathcal{H}_x$ gibi, onu indirger.
:::

::: definition def:spbd-spectral-types (Spektral tipler)
$A$'nın $\mathcal{H}_{pp}$, $\mathcal{H}_{ac}$ ve $\mathcal{H}_{sc}$'ye kısıtlamalarının spektrumlarına sırasıyla $A$'nın **saf nokta spektrumu** (pure point spectrum), **mutlak sürekli spektrum**u (absolutely continuous spectrum) ve **tekil sürekli spektrum**u (singular continuous spectrum) denir; bunlar $\sigma_{pp}(A)$, $\sigma_{ac}(A)$ ve $\sigma_{sc}(A)$ ile gösterilir ve $\sigma(A|_{\{0\}}) = \emptyset$'dir.
:::

O zaman $\sigma(A) = \sigma_{pp}(A) \cup \sigma_{ac}(A) \cup \sigma_{sc}(A)$'dır, çünkü $z - A$, ancak ve ancak üç kısıtlaması da tersinirse tersinirdir. $E(C) x = x$ ise $x = \sum_{t \in C} E(\{t\}) x$, yani @prop:spbd-support gereğince özvektörlerin bir toplamıdır. Demek ki $\mathcal{H}_{pp}$ özvektörlerin kapalı gerenidir ve $\sigma_{pp}(A)$ özdeğerler kümesinin kapanışıdır. $\mathcal{H} = \mathcal{H}_{ac}$ olduğunda $A$ operatörünün spektrumu saf mutlak süreklidir; öteki iki tip için de benzer biçimde söylenir. @fig:spbd-types içindeki üç dağılım fonksiyonu üç ölçü tipini gösteriyor.

::: figure fig:spbd-types {fig=n12-spbd-types width=0.95}
$[0, 1]$ üzerindeki üç ölçü tipinin $\lambda \mapsto \mu((-\infty, \lambda])$ dağılım fonksiyonları. (a) Saf nokta: $\frac14 (\delta_{0.2} + 2 \delta_{0.5} + \delta_{0.8})$, bir merdiven. (b) Mutlak sürekli: $6 \lambda (1 - \lambda)$ yoğunluğu, pürüzsüz bir eğri. (c) Tekil sürekli: Cantor fonksiyonu, süreklidir ve Cantor kümesinin dışında sabittir.
:::

::: example ex:spbd-types-examples
$L^2[0, 1]$ üzerindeki $M_x$'in ve $\ell^2(\mathbb{Z})$ üzerindeki $-\Delta$'nın spektrumu saf mutlak süreklidir. $M_x$ için bu, $d\mu_u = |u|^2 \, dx$'tir. $-\Delta$ için $\mu_u$, $|U u|^2 \, d\theta / 2\pi$'nin $g = 2 - 2 \cos \theta$ altındaki görüntüsüdür; $N$ sıfır ölçülü olduğunda $g^{-1}(N)$ de sıfır ölçülüdür, çünkü $\{0, \pi\}$ dışında $g' \ne 0$'dır. @ex:spbd-diagonal örneğindeki köşegen operatörün saf nokta spektrumu $\{0\} \cup \{\frac1n\}$'dir; bu küme, özdeğer olmayan $0$ noktasını içerir.
:::

::: example ex:spbd-cantor
$\mu_c$, dağılım fonksiyonu Cantor fonksiyonu olan, $[0, 1]$ üzerindeki Cantor ölçüsü olsun ve $A$, $L^2(\mu_c)$ üzerinde $x$ ile çarpma olsun. @ex:spbd-position örneğindeki gibi $d\mu_u = |u|^2 \, d\mu_c$'dir. $\mu_c$ ölçüsünün atomu yoktur ve sıfır ölçülü olan Cantor kümesi üzerinde taşınır (@exr:spbd-cantor-singular). Demek ki $A$'nın spektrumu saf tekil süreklidir ve Cantor kümesidir. $\mu_c$'nin Fourier katsayıları, yani $\hat\mu_c(n) = \int e^{-2\pi i n t} \, d\mu_c(t)$ sayıları da tekilliği gösterir. Bağımsız ve hilesiz $\varepsilon_k \in \{0, 1\}$ basamaklarıyla $t = \sum_k 2 \varepsilon_k 3^{-k}$ olduğundan şu geçerlidir:
$$ |\hat\mu_c(n)| = \prod_{k \ge 1} \Big| \cos \frac{2 \pi n}{3^k} \Big| . $$ {#eq:spbd-cantor-product}
$n = 3^m$ için ilk $m$ çarpan $1$'dir, dolayısıyla her $m$ için $|\hat\mu_c(3^m)| = |\hat\mu_c(1)| \approx 0.3714$'tür (@fig:spbd-cantor). Mutlak sürekli bir ölçünün katsayıları @thm:ftr-riemann-lebesgue gereğince $0$'a yakınsar, dolayısıyla $\mu_c$ mutlak sürekli değildir.
:::

::: figure fig:spbd-cantor {fig=n12-spbd-cantor width=0.9}
$1 \le n \le 250$ için Cantor ölçüsünün Fourier katsayılarının @eq:spbd-cantor-product eşitliğinden bulunan $|\hat\mu_c(n)|$ modülleri. $n = 1, 3, 9, 27, 81, 243$ noktalarının (daha büyük noktalar) hepsinde değer $0.3714$'tür ve katsayılar $0$'a yakınsamaz.
:::

::: example ex:spbd-rank-one
Spektral tip, rankı bir olan bir pertürbasyon altında değişebilir. $c > 0$ ve $L^2[0, 1]$ üzerinde $B_c u = x u + c \langle 1, u \rangle 1$ olsun. $\lambda > 1$ için $u(x) = 1/(\lambda - x)$ olsun. O zaman $(B_c - \lambda) u = -1 + c \langle 1, u \rangle$ ve $\langle 1, u \rangle = \log \frac{\lambda}{\lambda - 1}$ olur. Demek ki $c \log \frac{\lambda}{\lambda - 1} = 1$ olduğunda $\lambda$ bir özdeğerdir, yani şu durumda:
$$ \lambda = \frac{1}{1 - e^{-1/c}} > 1 . $$
Demek ki $B_c$'nin sıfırdan farklı bir saf nokta kısmı vardır, oysa $M_x = B_0$'ın yoktur. @exr:spbd-rank-one alıştırması bundan başka özdeğer olmadığını gösterir ve $c < 0$ durumunu ele alır.
:::

::: pitfall
Üç spektrum ayrık olmayabilir ve $\sigma_{pp}(A)$ özdeğerler kümesi değildir. $A$, @ex:spbd-diagonal örneğindeki operatör olmak üzere $M_x \oplus A$ için $\sigma_{pp} = \{0\} \cup \{\frac1n\}$, $\sigma_{ac} = [0, 1]$'in içindedir.
:::

::: check chk:spbd-types
1. Her özvektör neden $\mathcal{H}_{pp}$ içindedir?
2. $\mathbb{C}^2 \oplus L^2[0, 1]$ üzerindeki $\operatorname{diag}(1, 2) \oplus M_x$ için $\mathcal{H}_{pp}$, $\mathcal{H}_{ac}$ ve $\mathcal{H}_{sc}$'yi bulun.
:::
