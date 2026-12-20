---
title: Hamilton akışları ve kesitleri
source: content/N10-dynamical-systems/12-area-preserving/01-apm-liouville.md
source_hash: "dd779073"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$m$ serbestlik dereceli bir Hamilton sistemi, $\mathbb{R}^{2m}$ içindeki açık bir küme üzerinde $\mathbf{x}' = J \nabla H(\mathbf{x})$ denklemidir (@eq:lyap-hamiltonian). Burada $\mathbf{x} = (\mathbf{q}, \mathbf{p})$ konumları ve momentumları tutar ve
$$ J = \begin{pmatrix} 0 & I_m \\ -I_m & 0 \end{pmatrix} , \qquad \omega(\mathbf{u}, \mathbf{w}) = \mathbf{u}^{\mathsf T} J \mathbf{w} = \sum_{k=1}^{m} (u_{q_k} w_{p_k} - u_{p_k} w_{q_k}) $$ {#eq:apm-omega}
A2'deki standart alterne form $\omega$'nın matrisidir. $m = 1$ için $(H_p, -H_q)$ alanının diverjansı $H_{pq} - H_{qp} = 0$'dır, dolayısıyla Liouville teoremi gereğince $\varphi_t$ akışı alanı korur (@prop:dep-volume). $H$ ayrıca $t$'ye $\tau$ periyoduyla bağlı olduğunda da aynısı geçerlidir. @thm:dep-liouville teoreminin ispatı yalnızca varyasyonel denklemi kullanır. Bu denklemin matrisinin izi her zamanda $0$'dır, bu yüzden $\mathbf{x}(0) \mapsto \mathbf{x}(\tau)$ periyot dönüşümünün determinantı $1$'dir.

@fig:apm-opening içindeki tekmelenen rotor, böyle sistemlerin bir limitidir. $K \sin\theta$ kuvveti, tam sayı zamanlarında kısa vuruşlar hâlinde etki eder. Periyot dönüşümü şudur:
$$ T_K(\theta, r) = (\theta + r + K\sin\theta, \ r + K\sin\theta) . $$ {#eq:apm-standard}
Bu dönüşüm, $(\theta, r) \mapsto (\theta, r + K\sin\theta)$ tekmesinin $(\theta, r) \mapsto (\theta + r, r)$ serbest hareketiyle bileşkesidir. Her biri Jacobi determinantı $1$ olan bir kaymadır, bu yüzden $T_K$'nin determinantı her yerde $1$'dir. @fig:apm-area, iki daireyi $T_{0.97}$ altında izler.

::: figure fig:apm-area {fig=n10-apm-area panels=2 width=1.0}
$K = 0.97$ için düzlemde daireler ve $T_K$ altındaki görüntüleri. (a)~$(\pi - 1, 0)$ merkezli $0.4$ yarıçaplı daire ve $T_K, \dots, T_K^5$ altındaki görüntüleri. Görüntüler $(\pi, 0)$ etrafında saat yönünde döner ve kayar. (b)~$(0.5, 0.2)$ merkezli $0.3$ yarıçaplı daire ve $T_K, T_K^2, T_K^3$ altındaki görüntüleri. Görüntüler $(0, 0)$ noktasından geçen bir eğri boyunca uzayarak, dairenin genişliğinin üç katından uzun bir iğneye dönüşür. Her görüntünün alanı, üç basamağa kadar, kendi dairesinin alanına eşittir.
:::

::: definition def:apm-area-preserving (Alan koruyan dönüşüm)
$W \subseteq \mathbb{R}^2$ açık olsun. $C^1$ sınıfından bir $f \colon W \to \mathbb{R}^2$ dönüşümü bire bir ise ve her $\mathbf{x} \in W$ için $\det Df(\mathbf{x}) = 1$ ise $f$'ye **alan koruyan dönüşüm** (area-preserving map) denir. Bu bölümde $\mathbb{S} = \mathbb{R}/2\pi\mathbb{Z}$ alınır (@sec:orb-circle kısmındaki $\mathbb{R}/\mathbb{Z}$ değil). $I$ bir aralık olmak üzere $\mathbb{S} \times I$ silindirinin bir dönüşümü, $\mathbb{R} \times I$ üzerindeki bir $F$ yükseltmesi alanı koruyorsa alanı korur; burada $F(\theta + 2\pi, r) = F(\theta, r) + (2\pi, 0)$ olur.
:::

Ters fonksiyon teoremi gereğince $f$, $W$'yu $f(W)$ açık kümesi üzerine taşıyan bir difeomorfizmadır. Böylece değişken değiştirme (@thm:change-of-variables), $W$ içindeki her kompakt Jordan ölçülebilir $D$ için $v(f(D)) = v(D)$ verir. $T_K$ dönüşümü düzlemde alanı korur. $T_K(\theta + 2\pi, r) = T_K(\theta, r) + (2\pi, 0)$ ve $T_K(\theta, r + 2\pi) = T_K(\theta, r) + (2\pi, 2\pi)$ olduğundan silindirde ve simitte de alanı korur.

## İki serbestlik dereceli sistemlerin kesitleri

$m = 2$ için akış $\mathbb{R}^4$ içinde hacmi korur ve $H$ enerjisini de korur. Bir $H = E$ seviye kümesi üzerindeki yörüngeler üç boyutlu bir küme doldurur ve bir Poincaré kesiti onu bir yüzeyde keser. Akışın türevi hacimden fazlasını korur.

::: lemma lem:apm-flow-omega (Akış $\omega$'yı korur)
$H$, $C^2$ sınıfından olsun ve $X(t) = D\varphi_t(\mathbf{x})$ olsun. O zaman $X(t)^{\mathsf T} J X(t) = J$ olur, yani bütün $\mathbf{u}$ ve $\mathbf{w}$ vektörleri için $\omega(X\mathbf{u}, X\mathbf{w}) = \omega(\mathbf{u}, \mathbf{w})$ olur.
:::

::: proof
@thm:dep-differentiable gereğince $X' = JSX$ ve $X(0) = I$ olur. Burada $S$, $H$'nin $\varphi_t(\mathbf{x})$ noktasındaki Hesse matrisidir ve simetriktir. $J^{\mathsf T} J = I$ ve $J^2 = -I$ olduğundan
$$ (X^{\mathsf T} J X)' = X^{\mathsf T} \big( S J^{\mathsf T} J + J J S \big) X = X^{\mathsf T} (S - S) X = 0 . $$
Böylece $X^{\mathsf T} J X$, $t = 0$ anındaki değeri olan $J$'ye eşit kalır.
:::

::: theorem thm:apm-poincare-section (Poincaré kesitleri alanı korur)
$H$, $W \subseteq \mathbb{R}^4$ açık kümesi üzerinde $C^2$ sınıfından olsun, $E$ de $H$'nin bir değeri olsun ve $\Sigma$ şu küme olsun:
$$ \Sigma = \{ \mathbf{x} \in W : q_1 = 0, \ H(\mathbf{x}) = E, \ \partial H / \partial p_1 (\mathbf{x}) > 0 \} . $$
$\Sigma$, her noktasının yakınında $(q_2, p_2)$ koordinatlarıyla bir yüzeydir. $U \subseteq \Sigma$ açık olsun ve $\tau \colon U \to \mathbb{R}$, $P(\mathbf{x}) = \varphi_{\tau(\mathbf{x})}(\mathbf{x}) \in \Sigma$ olacak biçimde $C^1$ sınıfından olsun. O zaman $P$ dönüşümünün $(q_2, p_2)$ koordinatlarında yazılmış Jacobi determinantı $1$'dir.
:::

::: proof
Kapalı fonksiyon teoremi, $\Sigma$'nın her noktasının yakınında $H(0, q_2, p_1, p_2) = E$ denklemini $p_1$ için çözer, dolayısıyla $(q_2, p_2)$ birer koordinattır. Bir $\mathbf{u}$ vektörü, $u_{q_1} = 0$ ve $\nabla H \cdot \mathbf{u} = 0$ ise $\Sigma$'ya teğettir. Böyle iki vektör için @eq:apm-omega içindeki $k = 1$ terimleri sıfırdır, dolayısıyla $\omega(\mathbf{u}, \mathbf{w}) = u_{q_2} w_{p_2} - u_{p_2} w_{q_2}$ olur. Bu, $\bar{\mathbf{u}} = (u_{q_2}, u_{p_2})$ ve $\bar{\mathbf{w}}$ koordinat vektörlerinin determinantıdır.

$\mathbf{F} = J \nabla H$ alan olsun. Zincir kuralı $DP(\mathbf{x})\mathbf{u} = X\mathbf{u} + (D\tau(\mathbf{x})\mathbf{u}) \, \mathbf{F}$ verir. Burada $X = D\varphi_{\tau(\mathbf{x})}(\mathbf{x})$ ve $\mathbf{F}$, $P(\mathbf{x})$ noktasında alınır. Her $\mathbf{v}$ vektörü için $\omega(\mathbf{F}, \mathbf{v}) = \nabla H^{\mathsf T} J^{\mathsf T} J \mathbf{v} = \nabla H \cdot \mathbf{v}$ olur. Akış $H$'yi korur, bu yüzden $\Sigma$'ya teğet bir $\mathbf{u}$ için $\nabla H \cdot X\mathbf{u} = \nabla H \cdot \mathbf{u} = 0$ olur. Açarsak şunu buluruz:
$$ \omega(DP\mathbf{u}, DP\mathbf{w}) = \omega(X\mathbf{u}, X\mathbf{w}) + (D\tau \, \mathbf{w}) \, \omega(X\mathbf{u}, \mathbf{F}) + (D\tau \, \mathbf{u}) \, \omega(\mathbf{F}, X\mathbf{w}) = \omega(\mathbf{u}, \mathbf{w}) , $$
Bu eşitlik @lem:apm-flow-omega ve $\omega(\mathbf{F}, \mathbf{F}) = 0$ eşitliğinden gelir. $N$, $DP$'nin koordinatlardaki matrisi ise sol taraf $\det(N\bar{\mathbf{u}}, N\bar{\mathbf{w}}) = \det N \det(\bar{\mathbf{u}}, \bar{\mathbf{w}})$ olur. Böylece $\det N = 1$ bulunur.
:::

::: example ex:apm-oscillators (İki osilatör)
$\nu_1, \nu_2 > 0$ için $H = \frac12 (p_1^2 + \nu_1^2 q_1^2) + \frac12 (p_2^2 + \nu_2^2 q_2^2)$ olsun. Her $(q_k, p_k)$ ikilisi, $\nu_k$ açısal hızıyla bir elips üzerinde döner ve bir yörünge, $2\pi/\nu_1$ süre sonra $p_1 > 0$ olarak $q_1 = 0$ kesitine döner. $\beta = 2\pi\nu_2/\nu_1$ olsun. O zaman $P$ şudur:
$$ P(q_2, p_2) = \Big( q_2 \cos\beta + \frac{p_2}{\nu_2} \sin\beta , \ -\nu_2 q_2 \sin\beta + p_2 \cos\beta \Big) , $$
ve determinantı $\cos^2\beta + \sin^2\beta = 1$'dir. Kesit, $\frac12 (p_2^2 + \nu_2^2 q_2^2) < E$ dairesidir ve $P$, her $p_2^2 + \nu_2^2 q_2^2 = c$ elipsini $\beta$ açısıyla döndürür. $\nu_2/\nu_1$ rasyonel ise $P$'nin her yörüngesi periyodiktir. Değilse her yörünge, @thm:orb-irrational-rotation içindeki dönmelerde olduğu gibi kendi elipsinde yoğundur.
:::

Bu osilatörler integrallenebilir bir sistemdir: ikinci bir ilk integral olan $\frac12 (p_2^2 + \nu_2^2 q_2^2)$, kesiti değişmez eğrilere ayırır. İki osilatörün küçük bir bağlaşımı bu integrali bozar. @sec:apm-chaos kısmı, böyle bağlaşık bir sistemin kesitini gösterir. Orada değişmez eğriler bazı yerlerde varlığını korur, başka yerlerde ise yerini kaotik bir denize bırakır.

::: check chk:apm-liouville
1. $T_K$ dönüşümünü iki kaymanın doğru sırayla bileşkesi olarak yazın ve her kaymanın tersini bulun.
2. $(x, y) \mapsto (2x, y/2)$ alanı korur mu? $0$ merkezli çemberleri korur mu?
3. $\nu_2 = 2\nu_1$ olduğunda @ex:apm-oscillators içindeki Poincaré dönüşümü nedir?
:::
