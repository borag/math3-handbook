---
title: Normal ve üniter operatörler
source: content/N12-spectral-theory/03-bounded-spectral-theorem/07-spbd-normal.md
source_hash: "79ba4761"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Normal bir $T \in B(\mathcal{H})$ için, $\sigma(T)$, $\mathbb{C}$'nin kompakt bir alt kümesi olmak üzere, $C(\sigma(T))$ üzerinde @thm:gelf-functional-calculus teoremindeki sürekli hesap zaten vardır. @thm:spbd-borel-calculus teoreminden sonraki açıklama onu sınırlı Borel fonksiyonlarına genişletir ve gösterge fonksiyonlarındaki değerleri $\mathbb{C}$ üzerinde izdüşüm değerli bir ölçü oluşturur.

::: theorem thm:spbd-normal (Sınırlı normal operatörler için spektral teorem)
$T \in B(\mathcal{H})$ normal olsun. $\mathbb{C}$ üzerinde, desteği sınırlı olan ve $T = \int z \, dE(z)$ eşitliğini sağlayan tek bir $E$ izdüşüm değerli ölçüsü vardır. Desteği $\sigma(T)$'dir ve $C(\sigma(T))$ üzerinde $f \mapsto \int f \, dE$ dönüşümü, @thm:gelf-functional-calculus teoremindeki hesaptır.
:::

::: proof
*Ölçü.* $K = \sigma(T)$ olsun; bu, $\mathbb{C}$'nin kompakt bir alt kümesidir. @thm:gelf-functional-calculus gereğince $f \mapsto f(T)$, $C(K)$'den $B(\mathcal{H})$'ye doğrusal ve çarpımsal bir dönüşümdür; $\overline{f}(T) = f(T)^*$, $1(T) = I$, $\lVert f(T) \rVert = \lVert f \rVert_\infty$ ve $u(z) = z$ için $u(T) = T$ olur. @thm:spbd-borel-calculus teoreminden sonraki açıklama gereğince bu dönüşüm $B_b(K)$'ye, 1-3. maddeleri sağlayarak genişler. @thm:spbd-spectral teoreminin ispatındaki gibi $E(\Omega) = \chi_{\Omega \cap K}(T)$, $\mathbb{C}$ üzerinde $E(\mathbb{C} \setminus K) = 0$ olan izdüşüm değerli bir ölçüdür ve her $f \in B_b(K)$ için $\int f \, dE = f(T)$'dir. $f = u$ ile bu $T = \int z \, dE$ verir; sürekli $f$ için de $f \mapsto \int f \, dE$'nin $C(\sigma(T))$ üzerinde @thm:gelf-functional-calculus teoremindeki hesap olduğunu gösterir.

*Destek.* $E(\mathbb{C} \setminus K) = 0$ olduğundan $E$'nin desteği $K$'nin içindedir. $z_0 \in K$ olsun ve $z_0$ merkezli, $r$ yarıçaplı bir $D$ açık diski için $E(D) = 0$ olduğunu varsayalım. O zaman $g(z) = (z - z_0)^{-1} \chi_{K \setminus D}(z)$, $K$ üzerinde sınırlı bir Borel fonksiyonudur ve $(z - z_0) g(z) = \chi_{K \setminus D}(z)$ olur. 1\. madde gereğince $(T - z_0) g(T) = g(T) (T - z_0) = E(K \setminus D) = I$'dır, dolayısıyla $z_0 \notin \sigma(T)$ olur; bu bir çelişkidir. Demek ki destek $K$'dir.

*Teklik.* $F$ böyle başka bir ölçü ise @prop:spbd-pvm-integral gereğince $z$ ve $\overline{z}$'nin her $p$ polinomu için $\int p \, dF = p(T, T^*)$ olur. Bu polinomlar her kompakt $L \subseteq \mathbb{C}$ için $C(L)$ içinde yoğundur, çünkü gerçek kısımları $\operatorname{Re} z$ ve $\operatorname{Im} z$'nin bütün gerçek polinomlarını içerir (@thm:sw-stone-weierstrass). Demek ki $\mu^F_x = \mu^E_x$ ve @thm:spbd-spectral teoreminin ispatındaki gibi $F = E$ olur.
:::

Üniter bir $U$, $\lVert U \rVert = \lVert U^{-1} \rVert = 1$ olduğundan $\sigma(U) \subseteq \mathbb{T}$ olan normal bir operatördür. Ölçüsü çemberin üzerindedir ve $U^{-1} = U^* = \int \overline{z} \, dE$ olduğundan bütün $n \in \mathbb{Z}$ için $U^n = \int z^n \, dE$ olur. $c_n = \langle x, U^n x \rangle$ sayıları pozitif tanımlı bir dizi oluşturur: $(U^k)^* U^j = U^{j-k}$ olduğundan şu geçerlidir:
$$ \sum_{j, k = 0}^{N} c_{j-k} z_j \overline{z_k} = \Big\lVert \sum_{j=0}^{N} z_j U^j x \Big\rVert^2 \ge 0 . $$
$z = e^{i\theta}$ yazılırsa $c_n = \int e^{in\theta} \, d\mu_x(\theta)$ olur. Demek ki @thm:ltwo-herglotz teoreminin $(c_n)$ için verdiği, katsayıları $\int e^{-in\theta} \, d\nu$ olan ölçü, o teoremdeki teklik gereğince $\nu(\Omega) = \mu_x(-\Omega)$ yansımasıdır. $\ell^2(\mathbb{Z})$ üzerindeki $(U u)(n) = u(n - 1)$ iki yönlü kaydırması için $c_n = \langle \delta_0, \delta_n \rangle$, $n = 0$ için $1$, öteki durumlarda $0$'dır, dolayısıyla $\mu_{\delta_0}$ normalleştirilmiş $d\theta / 2\pi$ Lebesgue ölçüsüdür.

::: example ex:spbd-fourier
N8'in $\mathcal{F}$ Fourier dönüşümü $L^2(\mathbb{R})$ üzerinde üniterdir ve Hermite tabanı için $\mathcal{F} e_n = (-i)^n e_n$'dir (@thm:plch-hermite-basis, @cor:plch-eigenvalues). Demek ki $\sigma(\mathcal{F}) = \{1, -i, -1, i\}$'dir ve izdüşüm değerli ölçüsünün dört atomu vardır. $P_k = E(\{(-i)^k\})$ izdüşümü, $n \equiv k \pmod 4$ olan $e_n$'lerin kapalı gereni üzerinedir. $\sigma(\mathcal{F})$ üzerinde $(-i)^k$ noktasının gösterge fonksiyonu $\frac14 \sum_{m=0}^{3} (i^k z)^m$ polinomudur, dolayısıyla şu geçerlidir:
$$ P_k = \frac14 \sum_{m=0}^{3} i^{km} \mathcal{F}^m , \qquad k = 0, 1, 2, 3 . $$ {#eq:spbd-fourier-projections}
Örneğin $\mathcal{F}^2 f(x) = f(-x)$ olduğundan $P_0 + P_2 = \frac12 (I + \mathcal{F}^2)$, $f$'yi çift kısmına götürür. $f$'nin spektral ölçüsü $\sum_k \lVert P_k f \rVert^2 \delta_{(-i)^k}$'dir ve $e_0$ Gauss fonksiyonu için bu $\delta_1$'dir (@fig:spbd-hermite).
:::

::: figure fig:spbd-hermite {fig=n12-spbd-hermite width=0.8}
Fourier dönüşümünün birim çember üzerindeki dört özdeğeri, $1, -i, -1, i$; her birinin yanında, özuzayındaki $e_0, e_1, e_2, e_3$ Hermite fonksiyonu.
:::

::: pitfall
Teorem normalliği gerektirir. Her $\int f \, dE$ operatörü normaldir, çünkü @prop:spbd-pvm-integral gereğince $\int \overline{f} \, dE$ eşleniğiyle değişmelidir. $B$ ve $C$ öz-eşlenik ise $T = B + i C$ için $T^* T - T T^* = 2 i (B C - C B)$ olur. Demek ki $B C \ne C B$ olduğunda $T$ normal değildir ve hiçbir izdüşüm değerli ölçü $T = \int z \, dE$ vermez.
:::

::: check chk:spbd-normal
1. $\mathbb{C}^3$ üzerindeki $T = \operatorname{diag}(1, i, i)$ için $E(\{i\})$'yi ve $(1, 1, 1)$'in spektral ölçüsünü bulun.
2. @eq:spbd-fourier-projections eşitliğini $k = 1$ ile $e_1$'e ve $e_2$'ye uygulayın.
:::
