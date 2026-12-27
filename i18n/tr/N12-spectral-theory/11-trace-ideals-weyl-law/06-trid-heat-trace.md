---
title: "Isı izi"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/06-trid-heat-trace.md
source_hash: "03c68d1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U \subset \mathbb{R}^n$, $|U| < \infty$ olan bir açık küme olsun; sınırlı ya da sınırı düzenli olmak zorunda değildir. $-\Delta_U$'nun rezolventi kompakt olduğunda $0 < \lambda_1 \le \lambda_2 \le \cdots$ özdeğerleri $N(\lambda) = \#\{k : \lambda_k < \lambda\}$ ile sayılır ve şuna **ısı izi** (heat trace) denir:
$$ \operatorname{tr} e^{t\Delta_U} = \sum_{k} e^{-t\lambda_k} = \int_0^\infty e^{-t\lambda} \, dN(\lambda) , \qquad t > 0 . $$ {#eq:trid-heat-trace}

::: proposition prop:trid-heat-upper (Isı izi için üst sınır)
$t > 0$ için $e^{t\Delta_U}$ iz sınıfındandır ve $\operatorname{tr} e^{t\Delta_U} \le (4\pi t)^{-n/2} |U|$'dur. Demek ki $-\Delta_U$'nun rezolventi kompakttır.
:::

::: proof
$T = e^{t\Delta_U/2}$ olsun, dolayısıyla $T = T^*$ ve $T^2 = e^{t\Delta_U}$'dur. $K_s * K_s = K_{2s}$ ve $K_s$ çift fonksiyon olduğundan $\lVert K_{t/2} \rVert_2^2 = K_t(0) = (4\pi t)^{-n/2}$'dir. $(e_j)$, $L^2(U)$'nun bir ortonormal tabanı olsun ve $N$'yi sabit tutalım. $|c| \le 1$ olan $c \in \mathbb{C}^N$ ve $f = \sum_{j \le N} c_j e_j$ için @prop:qfrm-domination ve Cauchy-Schwarz eşitsizliği, hemen hemen her $x$ için $|\sum_{j \le N} c_j \, T e_j(x)| \le (K_{t/2} * |f|)(x) \le \lVert K_{t/2} \rVert_2 \lVert f \rVert_2 \le (4\pi t)^{-n/4}$ verir. Sıfır ölçülü ortak bir kümenin dışında bu, gerçek ve sanal kısımları rasyonel olan bütün $c$'ler için, dolayısıyla $|c| \le 1$ olan bütün $c$'ler için geçerlidir; o zaman $\sum_{j \le N} |T e_j(x)|^2 \le (4\pi t)^{-n/2}$ olur. $U$ üzerinde integral alın ve $N \to \infty$ alın: $\lVert T \rVert_{\mathcal{S}_2}^2 \le (4\pi t)^{-n/2} |U|$. Demek ki $e^{t\Delta_U} = T^* T$ iz sınıfındandır ve izi $\lVert T \rVert_{\mathcal{S}_2}^2$'dir (@prop:trid-trace).

$-\Delta_U$'nun $(-\infty, \lambda)$'ya ait spektral izdüşümünün görüntüsü üzerinde $\lVert e^{t\Delta_U} u \rVert \ge e^{-t\lambda} \lVert u \rVert$'dur. Kompakt bir operatör yalnızca sonlu boyutlu bir alt uzay üzerinde alttan sınırlıdır, dolayısıyla bu görüntü sonlu boyutludur, $\sigma_{ess}(-\Delta_U) = \emptyset$'dir ve @cor:essp-compact-resolvent uygulanır.
:::

Bir alt sınır için bir küpün çekirdeği gerekir. $I = (-r, r)$ üzerinde özfonksiyonlar $\varphi_k(x) = r^{-1/2} \sin(k\pi (x + r)/(2r))$ fonksiyonlarıdır, özdeğerleri $\lambda_k = (k\pi/(2r))^2$'dir ve @ex:spub-heat-interval örneğindeki gibi $e^{t\Delta_I}$'nın sürekli $p_I(t, x, y) = \sum_k e^{-t\lambda_k} \varphi_k(x) \varphi_k(y)$ çekirdeği vardır. $Q = I^n$ küpü üzerinde $\Phi_k = \varphi_{k_1}(x_1) \cdots \varphi_{k_n}(x_n)$ çarpımları $\overline{Q}$ üzerinde pürüzsüzdür ve $-\Delta \Phi_k = (\lambda_{k_1} + \cdots + \lambda_{k_n}) \Phi_k$ eşitliğini sağlar. $\varphi_k \in Q_I$ olduğundan bunlar, $I$ üzerindeki test fonksiyonlarının çarpımlarının $H^1$ limitleridir. Demek ki $-\Delta_Q$'nun form tanım kümesindedirler ve @eq:qfrm-dirichlet-domain gereğince özfonksiyonlardır. Fubini teoremi gereğince ortonormaldirler (@thm:fub-fubini, @thm:fub-complete). Ayrıca tamdırlar. $n = 1$ için bu, bir ölçek değişikliğinden sonra @ex:spub-dirichlet-interval örneğidir. $f \in L^2(Q)$ bunların hepsine ortogonal olsun ve $\Psi$, son $n - 1$ değişkene bağlı bir çarpım olsun. Tonelli teoremi (@thm:fub-tonelli) ve Cauchy-Schwarz eşitsizliği gereğince $g(x_1) = \langle f(x_1, \cdot), \Psi \rangle$, $L^2(I)$'dadır ve Fubini teoremi gereğince her $\varphi_k$'ye ortogonaldir, dolayısıyla hemen hemen her $x_1$ için $g(x_1) = 0$'dır. Sayılabilir sayıda $\Psi$ vardır, dolayısıyla hemen hemen her $x_1$ için $f(x_1, \cdot)$ fonksiyonu bunların hepsine ortogonaldir. $n$ üzerinden tümevarımla bu fonksiyon sıfırdır ve böylece $f = 0$'dır. @thm:spub-compact-resolvent gereğince $e^{t\Delta_Q} u = \sum_k e^{-t(\lambda_{k_1} + \cdots + \lambda_{k_n})} \langle u, \Phi_k \rangle \Phi_k$'dir. $|\varphi_k| \le r^{-1/2}$ ve $\sum_k e^{-t\lambda_k} < \infty$ olduğundan $\sum_k e^{-t(\lambda_{k_1} + \cdots + \lambda_{k_n})} \Phi_k(x) \Phi_k(y)$ çekirdek serisi mutlak ve düzgün yakınsar. Bu seri $e^{t\Delta_Q}$'nun çekirdeğidir ve $p_Q(t, x, y) = \prod_i p_I(t, x_i, y_i)$ biçiminde çarpanlarına ayrılır.

::: lemma lem:trid-interval-kernel (Bir küpün merkezindeki çekirdek)
$p_I(t, 0, 0) = (4\pi t)^{-1/2} \sum_{j \in \mathbb{Z}} (-1)^j e^{-j^2 r^2/t}$ ve $p_Q(t, 0, 0) \ge (4\pi t)^{-n/2} (1 - 2n e^{-r^2/t})$'dir.
:::

::: proof
$\varphi_k(0)^2$, tek sayı olan $k$ için $1/r$, çift sayı olan $k$ için $0$ olduğundan, $a = \pi^2 t/(4r^2)$ olmak üzere $p_I(t, 0, 0) = \frac{1}{2r} \sum_{k \text{ tek sayı}} e^{-ak^2}$'dir; toplam, bütün $k \in \mathbb{Z}$ tek sayıları üzerindendir. Bu toplam, $\vartheta(s) = \sum_{m \in \mathbb{Z}} e^{-\pi m^2 s}$ için $\vartheta(a/\pi) - \vartheta(4a/\pi)$'dir. İki terime de @thm:psum-theta teoremini uygulayın. $\pi^2/a = 4r^2/t$ olduğundan
$$ \sum_{k \text{ tek sayı}} e^{-ak^2} = \sqrt{\frac{\pi}{a}} \Big( \sum_{m} e^{-4m^2 r^2/t} - \frac12 \sum_{j} e^{-j^2 r^2/t} \Big) = \frac{r}{\sqrt{\pi t}} \sum_{j} (-1)^j e^{-j^2 r^2/t} , $$
olur, çünkü birinci toplam, ikincisinin çift sayı olan $j$'ler üzerindeki parçasıdır. Bu, formüldür. Toplam, terimleri azalan $1 - 2e^{-r^2/t} + 2(e^{-4r^2/t} - e^{-9r^2/t}) + \cdots$ toplamıdır, dolayısıyla en az $1 - 2e^{-r^2/t}$'dir. $s \le 1$ için $(1 - s)^n \ge 1 - ns$ Bernoulli eşitsizliği $p_Q(t, 0, 0) = p_I(t, 0, 0)^n$'yi sınırlar; $s > 1$ için sınır negatiftir, dolayısıyla geçerlidir.
:::

$j$ terimi, $2rj$'deki, işareti $(-1)^j$ olan bir görüntü kaynağının $K_t$ serbest çekirdeğidir ve işaretler toplamın $\pm r$'de sıfır olmasını sağlar (@fig:trid-images).

::: figure fig:trid-images {fig=n12-trid-images width=0.95}
(a) $I = (-1, 1)$ üzerinde, $t = 0.1$ için, $2j$'deki işaretli Gauss fonksiyonlarının (kesikli) toplamı olarak $p_I(t, x, 0)$ (düz çizgi). (b) $(4\pi t)^{1/2} p_I(t, 0, 0)$ (düz çizgi) ve $1 - 2e^{-1/t}$ sınırı (kesikli).
:::

$d(x)$, $x \in U$'nun $\mathbb{R}^n \setminus U$'ya uzaklığı olsun.

::: theorem thm:trid-heat-trace (Birinci mertebeden ısı izi)
$U \subset \mathbb{R}^n$, $|U| < \infty$ olan bir açık küme olsun ve $M, \rho_0 > 0$, $0 < \rho \le \rho_0$ için $|\{x \in U : d(x) < \rho\}| \le M\rho$ olacak biçimde olsun. O zaman $t > 0$ için şu geçerlidir:
$$ |U| - nM\sqrt{\pi n t} - 2n |U| e^{-\rho_0^2/(nt)} \le (4\pi t)^{n/2} \operatorname{tr} e^{t\Delta_U} \le |U| . $$ {#eq:trid-heat-trace-bounds}
Demek ki $t \to 0$ iken $\operatorname{tr} e^{t\Delta_U} = (4\pi t)^{-n/2} (|U| + O(\sqrt t))$'dir.
:::

::: proof
*Çekirdek.* @prop:trid-heat-upper önermesinin ispatı gereğince $T = e^{t\Delta_U/2}$ bir Hilbert-Schmidt operatörüdür, dolayısıyla bir $k \in L^2(U \times U)$ çekirdeği vardır; $T$ öz-eşlenik ve gerçek olduğundan bu çekirdek gerçek ve simetriktir. $p_U(x) = \int_U k(x, z)^2 \, dz$ olsun. O zaman $\operatorname{tr} e^{t\Delta_U} = \lVert T \rVert_{\mathcal{S}_2}^2 = \int_U p_U(x) \, dx$'tir.

*Bir küple karşılaştırma.* $Q \subset U$ bir küp ve $k_Q$, $e^{t\Delta_Q/2}$'nin çekirdeği olsun. @prop:qfrm-domination gereğince $Q$'da desteklenen $f \ge 0$ için $0 \le e^{t\Delta_Q/2} f \le T f$'dir. $A, B \subset Q$ kutuları için $f = \mathbf{1}_A$ ve $\mathbf{1}_B$ ile test etmek, $Q \times Q$ üzerinde hemen her yerde $0 \le k_Q \le k$ verir. Demek ki hemen hemen her $x \in Q$ için $p_U(x) \ge \int_Q k_Q(x, z)^2 \, dz = p_Q(t, x, x)$'tir; buradaki eşitlik, $k_Q(x, \cdot)$'nın $Q$'nun özfonksiyonlarına göre açılımı için Parseval özdeşliğidir. Merkezi ve kenarı rasyonel olan bütün küpleri birlikte alın. $p_Q(t, x, x)$, $Q$'nun merkezine ve kenarına göre sürekli olduğundan, hemen hemen her $x \in U$ için eşitsizlik, $x \in Q \subset U$ olan her $Q$ küpü için geçerlidir.

*$x$'teki küp.* Merkezi $x$ ve yarı kenarı $r = d(x)/\sqrt n$ olan küpün yarı köşegeni $d(x)$'tir, dolayısıyla küp $U$'nun içindedir (@fig:trid-cubes). $x$'e ötelenmiş @lem:trid-interval-kernel gereğince $p_U(x) \ge (4\pi t)^{-n/2} (1 - 2n e^{-d(x)^2/(nt)})$'dir.

*İntegral alma.* Tonelli teoremi gereğince
$$ \int_U e^{-d^2/(nt)} \, dx = \int_0^\infty |\{d < \rho\}| \, \frac{2\rho}{nt} e^{-\rho^2/(nt)} \, d\rho \le \frac{M\sqrt{\pi n t}}{2} + |U| e^{-\rho_0^2/(nt)} , $$
olur; burada $\rho \le \rho_0$ için $|\{d < \rho\}| \le M\rho$, $\rho > \rho_0$ için $|\{d < \rho\}| \le |U|$ ve $\int_0^\infty \rho^2 e^{-\rho^2/(nt)} \, d\rho = \sqrt{\pi} (nt)^{3/2}/4$ kullanılır. $p_U$ için bulunan sınırın integralini almak @eq:trid-heat-trace-bounds eşitsizliğinin sol tarafını verir, sağ taraf ise @prop:trid-heat-upper önermesidir.
:::

::: figure fig:trid-cubes {fig=n12-trid-cubes width=0.8}
Bir elips ve bazı $x$ noktalarında, merkezi $x$ ve yarı köşegeni $d(x)$ olan kare. Kesikli eğri, $t = 0.03$ olmak üzere, sınırdan $\sqrt{2t}$ uzaklıktadır. Onun dışında, ölçüsü yaklaşık $|\partial U| \sqrt{2t}$ olan bir şerit üzerinde, @lem:trid-interval-kernel lemmasının sınırı zayıftır.
:::

Sınırı parçalı pürüzsüz olan düzlemsel bir bölge için $M$ yaklaşık $|\partial U|$'dur ve hata, gerçek ikinci terim olan $-|\partial U| / (8\sqrt{\pi t})$'nin mertebesindedir.

::: check chk:trid-heat-trace
1. $(0, L)$ aralığı için ısı izinin her $t > 0$ için en çok $L/\sqrt{4\pi t}$ olduğunu gösterin.
2. Hemen hemen her $x$ için neden $p_U(x) \le (4\pi t)^{-n/2}$'dir?
:::
