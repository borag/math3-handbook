---
title: Spektral teorem
source: content/N12-spectral-theory/03-bounded-spectral-theorem/04-spbd-theorem.md
source_hash: "2cb141cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:spbd-borel kısmındaki Borel hesabı, gösterge fonksiyonlarına uygulandığında $A$'nın izdüşüm değerli ölçüsünü verir. Burada $A \in B(\mathcal{H})$ öz-eşleniktir ve $K = \sigma(A)$'dır.

::: theorem thm:spbd-spectral (Sınırlı öz-eşlenik operatörler için spektral teorem)
$\mathbb{R}$ üzerinde, desteği sınırlı olan ve şu eşitliği sağlayan tek bir $E$ izdüşüm değerli ölçüsü vardır:
$$ A = \int \lambda \, dE(\lambda) . $$ {#eq:spbd-spectral}
Bu ölçü $E(\Omega) = \chi_{\Omega \cap K}(A)$'dır; $E(\mathbb{R} \setminus K) = 0$, her $x$ için $\mu^E_x = \mu_x$ ve her $f \in B_b(K)$ için $f(A) = \int f \, dE$ olur.
:::

::: proof
*Varlık.* $E(\Omega) = \chi_{\Omega \cap K}(A)$ olsun. $\chi^2 = \chi = \overline{\chi}$ olduğundan @thm:spbd-borel-calculus teoreminin 1. maddesi $E(\Omega)$'yı öz-eşlenik idempotent bir operatör, yani ortogonal bir izdüşüm yapar. $E(\emptyset) = 0$, $E(\mathbb{R}) = 1(A) = I$ ve $E(\mathbb{R} \setminus K) = 0$'dır. $\Omega_n$ kümeleri ayrıksa $\Omega_1 \cup \dots \cup \Omega_N$'nin gösterge fonksiyonları noktasal olarak birleşiminkine yakınsar ve $1$ ile sınırlıdır, dolayısıyla 3. madde @eq:spbd-pvm eşitliğini verir. @eq:spbd-borel gereğince $\langle x, E(\Omega) y \rangle = \mu_{x, y}(\Omega \cap K)$'dır, dolayısıyla $\mu^E_{x, y} = \mu_{x, y}$ olur ve $\int f \, dE$'yi @prop:spbd-pvm-integral içinde, $f(A)$'yı @eq:spbd-borel içinde tanımlayan formüller aynıdır. $f(\lambda) = \lambda$ ile bu, @eq:spbd-spectral eşitliğidir.

*Teklik.* $F$, desteği kompakt bir $L$ kümesinin içinde olan ve $A = \int \lambda \, dF$ eşitliğini sağlayan izdüşüm değerli bir ölçü olsun; burada integrali alınan, sınırlı $\lambda \chi_L$ fonksiyonudur. @prop:spbd-pvm-integral içindeki çarpımsallık, sınırlı $\lambda^k \chi_L$ fonksiyonlarına uygulanınca, her $p$ polinomu için $\int p \, dF = p(A)$ verir. Demek ki $\int p \, d\mu^F_x = \langle x, p(A) x \rangle = \int p \, d\mu_x$ olur. İki ölçü de $K \cup L$ üzerindedir ve polinomlar $C(K \cup L)$ içinde yoğundur (@thm:sw-stone-weierstrass), dolayısıyla $\mu^F_x = \mu_x$ olur. Böylece her $x$ için $\langle x, F(\Omega) x \rangle = \langle x, E(\Omega) x \rangle$ ve kutuplamayla $F(\Omega) = E(\Omega)$ olur.
:::

Bu, N7, Kısım 11.6'nın sonunda söz verilen **sınırlı öz-eşlenik operatörler için spektral teorem**dir (spectral theorem for bounded self-adjoint operators). Matris durumunu içerir: teklik gereğince orada $E(\Omega)$, $\lambda_j \in \Omega$ olan $P_j$ öz izdüşümlerinin toplamıdır. @eq:spbd-spectral integrali, toplamların bir norm limitidir. $K$'yi, uzunlukları en çok $\delta$ olan ayrık $\Delta_1, \dots, \Delta_m$ aralıklarıyla örtün ve $\lambda_j \in \Delta_j$ seçin. $s = \sum_j \lambda_j \chi_{\Delta_j}$ basamak fonksiyonu $K$ üzerinde $|\lambda - s(\lambda)| \le \delta$ eşitsizliğini sağlar, dolayısıyla @eq:spbd-pvm-norm gereğince şu geçerlidir:
$$ \Big\lVert A - \sum_{j=1}^{m} \lambda_j E(\Delta_j) \Big\rVert \le \delta . $$ {#eq:spbd-riemann}
Demek ki $A$, birbiriyle değişmeli olan ve toplamı $I$ olan izdüşümlerin gerçek bileşimlerinin bir norm limitidir: $\delta$ hatasıyla köşegendir.

::: proposition prop:spbd-support (Destek ve özdeğerler)
$E$, $A$'nın izdüşüm değerli ölçüsü olsun.

1. $E$'nin desteği $\sigma(A)$'dır.
2. $\lambda$, ancak ve ancak $E(\{\lambda\}) \ne 0$ ise $A$'nın bir özdeğeridir ve $E(\{\lambda\})$, $\ker(A - \lambda)$ üzerine ortogonal izdüşümdür.
:::

İspat, @exr:spbd-support alıştırmasıdır. Madde 1 için: $E$, $\lambda$ çevresindeki bir aralıkta sıfırsa $(\lambda - t)^{-1}$ bu aralığın dışında sınırlıdır ve $\lambda - A$'nın bir tersini verir.

::: example ex:spbd-position
$L^2[0, 1]$ üzerindeki $M_x$ için, @ex:spbd-pvm-multiplication örneğindeki izdüşüm değerli ölçünün desteği sınırlıdır ve $\int \lambda \, dE = M_x$'tir. Teklik gereğince bu, $M_x$'in spektral ölçüsüdür: $E(\Omega)$, $\chi_\Omega$ ile çarpmadır, $g \in B_b([0, 1])$ için $g(M_x) = M_g$'dir ve $u \in L^2[0, 1]$'in spektral ölçüsü $d\mu_u = |u|^2 \, dx$'tir. 2\. maddeye uygun olarak atomu yoktur: $M_x$'in özdeğeri yoktur.
:::

::: example ex:spbd-diagonal
$\ell^2$ üzerinde, standart $(e_n)_{n \ge 1}$ tabanıyla $A e_n = \frac1n e_n$ olsun. O zaman $\sigma(A) = \{0\} \cup \{\frac1n : n \ge 1\}$'dir. $P_n$, $\mathbb{C} e_n$ üzerine izdüşüm ve güçlü bir toplam olarak $E(\Omega) = \sum_{1/n \in \Omega} P_n$ olsun. Bu, $\int \lambda \, dE = \sum_n \frac1n P_n = A$ olan izdüşüm değerli bir ölçüdür, dolayısıyla teoremdeki ölçüdür ve $\mu_x = \sum_n |x_n|^2 \delta_{1/n}$ olur. Bu yine @thm:cst-spectral teoremidir. $0$ noktası destektedir ama $E(\{0\}) = 0$'dır: özdeğer olmadan spektrumdadır.
:::

::: example ex:spbd-projection
$P$, $P \ne 0, I$ olan ortogonal bir izdüşüm olsun. O zaman $\sigma(P) = \{0, 1\}$'dir ve bu küme üzerinde $\chi_{\{1\}}(t) = t$ ve $\chi_{\{0\}}(t) = 1 - t$'dir. Demek ki $E(\{1\}) = P$ ve $E(\{0\}) = I - P$'dir ve $\mu_x = \lVert (I - P) x \rVert^2 \delta_0 + \lVert P x \rVert^2 \delta_1$'in iki atomu vardır.
:::

::: pitfall
$E(\{\lambda\}) = 0$ olması $\lambda \notin \sigma(A)$ demek değildir; @ex:spbd-diagonal örneğindeki $0$ ve @ex:spbd-position örneğindeki her $\lambda \in [0, 1]$ bunu gösterir. Spektrum $E$'nin desteğidir, kapalı bir kümedir ve hiçbir atom taşımayabilir.
:::

::: check chk:spbd-theorem
1. @ex:spbd-diagonal örneğindeki $A$ için $E((\frac13, 1])$ ve $E([0, \frac1{10}))$'u bulun.
2. $L^2[0, 1]$ üzerindeki $M_x$ için $E(\mathbb{Q})$'yu bulun.
:::
