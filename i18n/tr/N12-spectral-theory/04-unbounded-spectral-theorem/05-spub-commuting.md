---
title: Değişmeli operatörler
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/05-spub-commuting.md
source_hash: "42d8cd60"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınırsız operatörler için $A B = B A$ yanlış koşuldur; bu kısmın sonundaki Nelson örneği bunu gösterir. Doğru koşul izdüşüm değerli ölçülere konur.

::: definition def:spub-strongly-commuting (Güçlü değişmeli operatörler)
$\mathcal{H}$ içindeki öz-eşlenik iki operatör, $A$ ve $B$, bütün $\Omega, \Omega' \subseteq \mathbb{R}$ Borel kümeleri için $E_A(\Omega) E_B(\Omega') = E_B(\Omega') E_A(\Omega)$ ise **güçlü değişmeli operatörler**dir (strongly commuting operators), yani güçlü değişmelidir.
:::

::: proposition prop:spub-commuting-resolvents (Değişmeli rezolventler)
Öz-eşlenik $A$ ve $B$ operatörleri, ancak ve ancak bütün $z, w \in \{ i, -i \}$ için $R_A(z) R_B(w) = R_B(w) R_A(z)$ ise güçlü değişmelidir; o zaman bu, gerçek olmayan bütün $z$ ve $w$ için geçerlidir.
:::

::: proof
Gerçek olmayan $z$ için, @thm:spub-spectral teoreminin ispatının teklik kısmındaki akıl yürütme $R_A(z) = \int (z - \lambda)^{-1} \, dE_A(\lambda)$ verir. $(z - \lambda)^{-1}$ basit fonksiyonların düzgün limiti olduğundan $R_A(z)$, @eq:spbd-pvm-norm gereğince $E_A(\Omega)$ izdüşümlerinin doğrusal bileşimlerinin norm limitidir. Aynısı $R_B(w)$ için de geçerlidir, dolayısıyla güçlü değişmelilik değişmeli rezolventler verir. Tersine, bu dört çarpımda çarpanların değişmeli olduğunu varsayalım. @thm:spub-spectral teoreminden sonraki açıklama gereğince $R_B(i)$ ve $R_B(-i)$ o zaman her $E_A(\Omega)$ ile değişmelidir. Aynı açıklama $B$'ye uygulanınca her $E_A(\Omega)$ her $E_B(\Omega')$ ile değişmeli olur.
:::

Demek ki $A$ ve $B$, $A$'nın bütün sınırlı fonksiyonları $B$'ninkilerle değişmeli olduğunda güçlü değişmelidir. Sınırlı $A$ ve $B$ için bu, @thm:spbd-borel-calculus teoreminin 4. maddesi gereğince $A B = B A$ demektir.

::: example ex:spub-position-momentum (Konum ve momentum)
Maksimal tanım kümesiyle $L^2(\mathbb{R})$ üzerinde $Q = M_x$ ve $H^1(\mathbb{R})$ üzerinde $P = -i \frac{d}{dx}$ olsun. İkisinin de kendi içine götürdüğü $\mathcal{S}(\mathbb{R})$ üzerinde $(Q P - P Q) u = -i x u' + i (x u)' = i u$'dur; bu, @thm:uncp-heisenberg teoreminin arkasındaki bağıntıdır. Güçlü değişmeli değildirler. $E_1 = E_Q([0, 1]) = M_{\chi_{[0, 1]}}$ ve $E_2 = E_P([-2\pi, 2\pi])$, yani $\chi_{[-1, 1]}(\xi)$ çarpanı olsun (@ex:spub-momentum). $E_1$ ve $E_2$ değişmeli olsaydı $E_1 E_2$, $\operatorname{ran} E_1 \cap \operatorname{ran} E_2$ üzerine izdüşüm olurdu. Bu kesişimdeki bir $u$ fonksiyonu $[0, 1]$'in dışında sıfırdır ve $u(x) = \int_{-1}^1 \hat u(\xi) e^{2\pi i x \xi} \, d\xi$, $x$'in, $(1, 2)$ üzerinde sıfır olan bir tam fonksiyonuna genişler, dolayısıyla $u = 0$'dır. Buradan $E_1 E_2 = 0$ ve $E_2 E_1 = (E_1 E_2)^* = 0$ çıkar. Ama $u(x) = \int_{-1}^1 e^{2\pi i x \xi} \, d\xi = \frac{\sin 2\pi x}{\pi x}$, $\operatorname{ran} E_2$ içindedir ve $u(0) = 2$ olduğundan $E_1 u \ne 0$'dır. Demek ki $E_1$ ve $E_2$ değişmeli değildir.
:::

Değişmeli ailelerin $\mathbb{R}^n$ üzerinde ortak bir izdüşüm değerli ölçüsü vardır. @sec:spub-multiplication kısmındaki $h$ ve $\tilde h$'yi anımsayın.

::: theorem thm:spub-joint (Ortak spektral teorem)
$A_1, \dots, A_n$, ikişer ikişer güçlü değişmeli olan öz-eşlenik operatörler olsun.

1. $\mathbb{R}^n$ üzerinde, bütün $\Omega_k \subseteq \mathbb{R}$ Borel kümeleri için $E(\Omega_1 \times \dots \times \Omega_n) = E_{A_1}(\Omega_1) \cdots E_{A_n}(\Omega_n)$ olan tek bir $E$ izdüşüm değerli ölçüsü vardır. Onun için her $k$'de $A_k = \int \lambda_k \, dE(\lambda)$ olur.
2. $\mathcal{H}$ ayrılabilirse öyle sonlu bir $(X, \mu)$ ölçü uzayı, $X$ üzerinde gerçek ölçülebilir $g_1, \dots, g_n$ fonksiyonları ve üniter bir $W \colon L^2(X, \mu) \to \mathcal{H}$ vardır ki her $k$ için $W^{-1} A_k W = M_{g_k}$ olur.
:::

::: proof
*Sınırlı operatörler.* $B_k = h(A_k)$ olsun. @thm:spub-multiplication-form teoreminin ispatı gereğince $E_{B_k} = h_* E_{A_k}$'dir, dolayısıyla $E_{B_k}$'lerin değerleri birbiriyle değişmelidir ve $[-1, 1]$ üzerinde taşınırlar. $m$'yi sabit tutalım, $[-1, 1]$'i uzunlukları en çok $1/m$ olan ayrık $J_1, \dots, J_r$ aralıklarına ayıralım, $c_l \in J_l$ seçelim ve $B_k^{(m)} = \sum_l c_l E_{B_k}(J_l)$ olsun. O zaman @eq:spbd-pvm-norm gereğince $\lVert B_k^{(m)} - B_k \rVert \le 1/m$ olur. Bir $\alpha = (l_1, \dots, l_n)$ çoklu indisi için $P_\alpha = E_{B_1}(J_{l_1}) \cdots E_{B_n}(J_{l_n})$ ve $c_\alpha = (c_{l_1}, \dots, c_{l_n})$ olsun. $P_\alpha$'lar, $\alpha \ne \beta$ için $P_\alpha P_\beta = 0$ ve $\sum_\alpha P_\alpha = I$ olan ortogonal izdüşümlerdir ve $B_k^{(m)} = \sum_\alpha (c_\alpha)_k P_\alpha$'dır. Demek ki $n$ değişkenli bir $p$ polinomu için $p(B^{(m)}) = \sum_\alpha p(c_\alpha) P_\alpha$'nın normu, $K = [-1, 1]^n$ olmak üzere, en çok $\sup_K |p|$'dir. $m \to \infty$ alınırsa $\lVert p(B_1, \dots, B_n) \rVert \le \sup_K |p|$ elde edilir. @thm:sw-stone-weierstrass gereğince polinomlar $C(K)$ içinde yoğundur, dolayısıyla $p \mapsto p(B_1, \dots, B_n)$, $C(K)$ üzerinde doğrusal, çarpımsal bir $\Phi$ dönüşümüne genişler. $\Phi(\overline f) = \Phi(f)^*$, $\Phi(1) = I$ ve $\lVert \Phi(f) \rVert \le \lVert f \rVert_\infty$ olur. @sec:spbd-borel ve @sec:spbd-theorem kısımlarındaki yapı yalnızca bu özellikleri ve $K$ üzerinde de geçerli olan Riesz temsil teoremini kullanır. Demek ki $\mathbb{R}^n$ üzerinde, $K$ üzerinde taşınan ve $f \in C(K)$ için $\int f \, dG = \Phi(f)$ olan izdüşüm değerli bir $G$ ölçüsü verir.

*Dikdörtgenler.* $\pi_k(s) = s_k$ olsun. O zaman $(\pi_k)_* G$'nin desteği sınırlıdır ve $\int s \, d(\pi_k)_* G(s) = \Phi(\pi_k) = B_k$'dir, dolayısıyla @thm:spbd-spectral teoremindeki teklik gereğince $(\pi_k)_* G = E_{B_k}$ olur. Buradan $G(\pi_k^{-1}(\Omega_k)) = E_{B_k}(\Omega_k)$ çıkar; $\Omega_1 \times \dots \times \Omega_n$, $\pi_k^{-1}(\Omega_k)$ kümelerinin kesişimi olduğundan $G(\Omega_1 \times \dots \times \Omega_n) = E_{B_1}(\Omega_1) \cdots E_{B_n}(\Omega_n)$ olur.

*$A_k$'lere geri dönüş.* $H(s) = (\tilde h(s_1), \dots, \tilde h(s_n))$ ve $E = H_* G$ olsun. $E_{A_k} = \tilde h_* E_{B_k}$ olduğundan $E(\Omega_1 \times \dots \times \Omega_n) = \prod_k E_{B_k}(\tilde h^{-1}(\Omega_k)) = \prod_k E_{A_k}(\Omega_k)$ olur. Özel olarak $(\pi_k)_* E = E_{A_k}$'dir, dolayısıyla @lem:spub-image gereğince $\int \lambda_k \, dE(\lambda) = \int t \, dE_{A_k}(t) = A_k$ olur.

*Teklik.* $E'$ böyle başka bir ölçü ise sonlu $\langle x, E(\cdot) x \rangle$ ve $\langle x, E'(\cdot) x \rangle$ ölçüleri dikdörtgenler üzerinde aynıdır; dikdörtgenler sonlu kesişimler altında kapalıdır ve Borel kümelerini üretir, dolayısıyla bu ölçüler aynıdır ve kutuplamayla $E = E'$ olur.

*2. madde.* $x \in \mathcal{H}$ için $\mathcal{H}_x$, $\{ \int f \, dE \, x : f \text{ sınırlı Borel} \}$ kümesinin kapanışı olsun. @lem:spbd-cyclic-decomposition lemmasının ispatı, $A$'nın polinomlarının yerine bu operatörlerle, $\mathcal{H} = \bigoplus_j \mathcal{H}_{x_j}$ olan $x_1, x_2, \dots$ vektörlerini verir ve $\lVert x_j \rVert = 2^{-j}$ alabiliriz. @eq:spub-bounded-norm gereğince $f \mapsto \int f \, dE \, x_j$, $L^2(\mathbb{R}^n, \mu_{x_j})$ içindeki sınırlı Borel fonksiyonlarından $\mathcal{H}_{x_j}$'nin yoğun bir alt uzayı üzerine bir izometridir, dolayısıyla üniter bir $U_j$'ye genişler. $X$, $\mathbb{R}^n$'nin $X_j$ kopyalarının ayrık birleşimi, $X_j$ üzerinde $\mu = \mu_{x_j}$ (bu, sonlu bir ölçüdür), $\ell \colon X \to \mathbb{R}^n$ her kopya üzerinde birim dönüşüm ve $W = \bigoplus_j U_j$ olsun. O zaman $E(\Omega) \int f \, dE \, x_j = \int \chi_\Omega f \, dE \, x_j$ olduğundan $W^{-1} E(\Omega) W$, $\chi_\Omega \circ \ell$ ile çarpmadır. @ex:spub-multiplication-pvm örneğindeki akıl yürütme şimdi $g_k = \pi_k \circ \ell$ ile $W^{-1} A_k W = M_{g_k}$ verir.
:::

$E$ ölçüsüne $A_1, \dots, A_n$'nin **ortak spektral ölçü**sü (joint spectral measure), desteğine de ortak spektrumları denir. $\mathbb{R}^n$ üzerinde bir $f$ Borel fonksiyonu için $f(A_1, \dots, A_n) = \int f \, dE$ yazarız.

::: example ex:spub-partial-derivatives (Kısmi türevler)
$L^2(\mathbb{R}^2)$ üzerinde, $\{ u : \xi_k \hat u \in L^2 \}$ üzerinde $P_k = -i \partial_k = \mathcal{F}^{-1} M_{2\pi \xi_k} \mathcal{F}$ olsun. Spektral izdüşümleri, birbiriyle değişmeli olan $\chi_\Omega(2\pi \xi_k)$ çarpanlarıdır ve ortak spektral ölçü, $\Omega \subseteq \mathbb{R}^2$ Borel kümeleri için $E(\Omega) = \mathcal{F}^{-1} M_{\chi_\Omega(2\pi\xi)} \mathcal{F}$'dir. Desteği, yani ortak spektrum, düzlemin tamamıdır. @lem:spub-image gereğince $P_1^2 + P_2^2 = \int (\lambda_1^2 + \lambda_2^2) \, dE(\lambda) = -\Delta$'dır, çünkü @prop:spub-laplacian önermesindeki çarpanla betimleme gereğince hem toplamın $D(P_1^2) \cap D(P_2^2)$ tanım kümesi hem de integralin tanım kümesi $H^2(\mathbb{R}^2)$'dir. Ayrıca $E_{-\Delta}(\Omega) = E(\{ \lambda : \lambda_1^2 + \lambda_2^2 \in \Omega \})$'dır, dolayısıyla $-\Delta$'nın bir spektral izdüşümü bir dairesel halkanın ortak izdüşümüdür (@fig:spub-joint).
:::

::: figure fig:spub-joint {fig=n12-spub-joint width=0.95}
$-i\partial_1$ ve $-i\partial_2$'nin ortak spektrumu düzlemdir. (a) Bir $\Omega$ diski ve $\lambda_1$ ekseni üzerine $\pi_1(\Omega)$ izdüşümü: $E(\Omega) \le E(\pi_1^{-1}(\pi_1(\Omega))) = E_{P_1}(\pi_1(\Omega))$. (b) Ortak izdüşümü $E_{-\Delta}([1, 4])$ olan $\{ 1 \le \lambda_1^2 + \lambda_2^2 \le 4 \}$ dairesel halkası.
:::

Ortak, yoğun, değişmez bir $D$ tanım kümesi üzerinde değişmeli olmak, iki operatör de $D$ üzerinde esasen öz-eşlenik olduğunda bile yetmez [@nelson1959]. Nelson'ın örneği $\sqrt z$'nin Riemann yüzeyi üzerindedir; orada $A = -i \partial_x$, $B = -i \partial_y$'dir ve $D$, dallanma noktasından uzakta kompakt destekli pürüzsüz fonksiyonlardır (@exr:spub-nelson). Nelson ayrıca, $A^2 + B^2$ de $D$ üzerinde esasen öz-eşlenik olduğunda $D$ üzerinde değişmeli olmanın yettiğini ispatladı.

::: check chk:spub-commuting
1. $A$ öz-eşlenik olsun. $A$'nın her gerçek $f$ Borel fonksiyonu için $f(A)$ ile güçlü değişmeli olduğunu gösterin.
2. $A$ ve $B$ güçlü değişmeli olsun. $e^{isA}$ ve $e^{itB}$'nin bütün gerçek $s$ ve $t$ için değişmeli olduğunu gösterin.
:::
