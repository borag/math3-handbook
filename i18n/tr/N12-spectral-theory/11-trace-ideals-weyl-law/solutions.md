---
title: "Çözümler"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/solutions.md
source_hash: "95bcb29d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:trid-opening
1. $\frac{\pi}{0.4} - \frac12 \sqrt{10\pi} + \frac14 = 7.853982 - 2.802496 + 0.25 = 5.301486$.
2. İz, kenarı $\pi$ olan karenin $s = t\pi^2/a^2$ anındaki izidir. $s$'yi @eq:trid-square-trace içinde yerine koyun: $\frac{a^2}{4\pi t} - \frac{a}{2\sqrt{\pi t}} + \frac14$. Alan $a^2$, sınırın uzunluğu $4a$'dır ve sabit her $a$ için $\frac14$'tür.
:::

::: answer chk:trid-schatten
1. $\sum_k k^{-p/2} < \infty$ olması, ancak ve ancak $p > 2$ ise geçerlidir.
2. $\lVert A \rVert = s_1(A)$ ve $s_1(A)^p \le \sum_n s_n(A)^p$'dir.
:::

::: answer chk:trid-trace
1. $\operatorname{tr} A = 0 + 0 = 0$'dır. Ama $A^* A$'nın özdeğerleri $1$ ve $0$'dır, dolayısıyla $\lVert A \rVert_{\mathcal{S}_1} = 1$'dir.
2. $e(x) = e^x$ ile $T_k g = \langle \bar e, g \rangle e$'dir; bu, rankı bir olan bir operatördür, dolayısıyla $\operatorname{tr} T_k = \int_0^1 e^{2x} \, dx = \frac{e^2 - 1}{2}$'dir.
:::

::: answer chk:trid-kss
1. $\lVert \mathbf{1}_{[0, 1]} \rVert_2 \lVert \mathbf{1}_{[-1, 1]} \rVert_2 = \sqrt 2$. $\check g(z) = \int_{-1}^1 e^{2\pi i z\xi} \, d\xi = \frac{\sin 2\pi z}{\pi z}$ olduğundan çekirdek $\mathbf{1}_{[0, 1]}(x) \frac{\sin 2\pi(x - y)}{\pi(x - y)}$'dir.
2. $g(\xi) = (4\pi^2 |\xi|^2 + 1)^{-1}$ ile $(-\Delta + 1)^{-1} = T_g$'dir ve $g$, $2p > 3$ için $L^p(\mathbb{R}^3)$'tedir. Demek ki teorem her $p \ge 2$ için uygulanır.
:::

::: answer chk:trid-birman-schwinger
1. $x = x'/\lambda$ ve $y = y'/\lambda$ ile integrali alınan fonksiyon $\lambda^4 \cdot \lambda^2$, ölçü ise $\lambda^{-6}$ çarpanını kazanır. Sayı da değişmez: $u \mapsto \lambda^{3/2} u(\lambda x)$ genleşmesi üniterdir ve $-\Delta + V$'yi, üniter denklik farkıyla, $-\Delta + \lambda^2 V(\lambda x)$'in $\lambda^{-2}$ katına götürür.
2. @eq:trid-bs-bound, $N(0, H) \le \lVert V \rVert_R^2 / (16\pi^2) < 1$ verir, dolayısıyla $N(0, H) = 0$'dır.
:::

::: answer chk:trid-heat-trace
1. $e^{-t\pi^2 k^2/L^2}$ terimleri $k$'ye göre azalır, dolayısıyla $k \ge 1$ üzerinden toplamları en çok $\int_0^\infty e^{-t\pi^2 x^2/L^2} \, dx = \frac{L}{2\sqrt{\pi t}} = \frac{L}{\sqrt{4\pi t}}$'dir.
2. Parseval özdeşliği gereğince $p_U(x) = \sum_j |\langle k(x, \cdot), e_j \rangle|^2 = \sum_j |T e_j(x)|^2$'dir ve @prop:trid-heat-upper önermesinin ispatı her kısmi toplamı $(4\pi t)^{-n/2}$ ile sınırlar.
:::

::: answer chk:trid-weyl
1. Her $\varepsilon > 0$ için $N(\lambda_k) < k \le N(\lambda_k + \varepsilon)$ olduğundan, $\lambda_k \sim 4\pi^2 \big( k/(\omega_n |U|) \big)^{2/n}$ olduğunu söyler.
2. Noktasal eşitsizliklerin $\nu_t$'ye göre integralini alan $\int P_1(e^{-x}) e^{-x} \, d\nu_t \le \nu_t([0, 1]) \le \int P_2(e^{-x}) e^{-x} \, d\nu_t$ eşitsizliklerinin ikisinde de kullanılır.
:::

::: answer chk:trid-li-yau
1. $F \le \lVert e_\xi \rVert_{L^2(U)}^2 = |U|$'da; bu, küvetin $m$ yüksekliğidir. Özfonksiyonlardan oluşan taban, $|U| < \infty$ olduğu için vardır (@prop:trid-heat-upper).
2. Sınır $\frac12 \cdot 4\pi^2 \cdot \frac{1}{\pi} \cdot \frac{1}{\pi^2} = \frac{2}{\pi} \approx 0.64$'tür; bu, $2$'nin epeyce altındadır.
:::

::: answer chk:trid-computing
1. Pencerede üç model fonksiyonunun büyüklükleri $\frac{1}{4\pi t}$, $\frac{1}{8\sqrt{\pi t}}$ ve $1$'dir. İzdeki hata, kesmeden ve $\sqrt t$ mertebesindeki terimlerden gelir. Bu hata, daha büyük bir terimin daha küçük bir parçasıdır, dolayısıyla $\frac{1}{4\pi t}$'nin katsayısını en az, sabiti en çok kaydırır.
2. İç içe geçme gereğince $j_{1,2} > j_{0,2}$ ve $j_{3,1} > j_{2,1}$'dir, dolayısıyla $5.2$'nin altındaki sıfırlar $j_{0,1} < j_{1,1} < j_{2,1}$'dir. $1, 2, 2$ katlılıklarıyla $j_{2,1}^2 = 26.37$, $\lambda_4 = \lambda_5$'tir.
:::

## Alıştırmalar

::: solution exr:trid-diagonal
$A^* A e_k = |a_k|^2 e_k$'dir, dolayısıyla $|A| e_k = |a_k| e_k$'dir. Tekil değerler, $|A|$'nın katlılıkla azalan sıradaki sıfırdan farklı özdeğerleridir, yani azalan sırada sıfırdan farklı $|a_k|$'lerdir ve $\lVert A \rVert_{\mathcal{S}_p}$ formülü buradan çıkar. $p_0 \le p < q$ için $S = \lVert A \rVert_{\mathcal{S}_p}$ olsun. O zaman $s_n(A)/S \le 1$'dir, dolayısıyla $\sum_n (s_n(A)/S)^q \le \sum_n (s_n(A)/S)^p = 1$ ve $\lVert A \rVert_{\mathcal{S}_q} \le S$ olur. Ayrıca $s_1^p \le \sum_n s_n^p \le s_1^{p - p_0} \sum_n s_n^{p_0}$'dır, dolayısıyla $s_1 \le \lVert A \rVert_{\mathcal{S}_p} \le s_1^{1 - p_0/p} \lVert A \rVert_{\mathcal{S}_{p_0}}^{p_0/p}$ olur ve sağ taraf $s_1 = \lVert A \rVert$'ya yakınsar.
:::

::: solution exr:trid-no-schatten
$k \le N$ için elemanları $1/\log(k + 1)$ olan köşegen operatörler sonlu ranklıdır ve elemanlar $0$'a yakınsadığından normda $A$'ya yakınsar. Demek ki $A$ kompakttır. @exr:trid-diagonal gereğince $s_k(A) = 1/\log(k + 1)$'dir. $p < \infty$ için, büyük $k$'de $(\log(k + 1))^p \le k + 1$'dir, dolayısıyla $\sum_k (\log(k + 1))^{-p} \ge \sum_k \frac{1}{k + 1} - C = \infty$'dur.
:::

::: solution exr:trid-projection
$f_1, \ldots, f_n$, $P$'nin görüntüsünün bir ortonormal tabanı olsun. Bir $(e_j)$ ortonormal tabanı için $\langle e_j, P e_j \rangle = \lVert P e_j \rVert^2 = \sum_i |\langle f_i, e_j \rangle|^2$'dir ve Parseval özdeşliği gereğince $\sum_j \sum_i |\langle f_i, e_j \rangle|^2 = \sum_i \lVert f_i \rVert^2 = n$'dir. $P^* P = P$'nin $1$ özdeğeri $n$ katlılığıyla, bunun dışında da $0$ özdeğeri olduğundan $s_1 = \cdots = s_n = 1$ ve $\lVert P \rVert_{\mathcal{S}_p} = n^{1/p}$'dir.
:::

::: solution exr:trid-interval-trace
$s = \pi t/L^2$ ile, $\vartheta(s) = \sum_{m \in \mathbb{Z}} e^{-\pi m^2 s}$ için $\sum_{k \ge 1} e^{-t\pi^2 k^2/L^2} = \frac12 (\vartheta(s) - 1)$'dir. @thm:psum-theta gereğince $\vartheta(s) = s^{-1/2} \vartheta(1/s)$'dir ve $s^{-1/2} = L/\sqrt{\pi t}$, $\pi/s = L^2/t$'dir. Demek ki iz $\frac{L}{2\sqrt{\pi t}} (1 + 2\sum_{j \ge 1} e^{-j^2 L^2/t}) - \frac12$'dir ve bu, formüldür. $L = \pi$ için, $t \le 1$'de $0 < \varepsilon(t) \le 2\sqrt{\pi/t} \, e^{-\pi^2/t}$ olmak üzere izi $\frac12 \sqrt{\pi/t} - \frac12 + \varepsilon(t)$ olarak yazın. Kenarı $\pi$ olan karenin izi $\big( \frac12 \sqrt{\pi/t} - \frac12 + \varepsilon \big)^2 = \frac{\pi}{4t} - \frac12 \sqrt{\pi/t} + \frac14 + O(t^{-1} e^{-\pi^2/t})$'dir.
:::

::: solution exr:trid-triangle
$S_N = (\sum_{n \le N} s_n^p)^{1/p}$ ve $c_n = s_n^{p-1}/S_N^{p-1}$ ile $B_N = \sum_{n \le N} c_n \langle y_n, \cdot \rangle x_n$ olsun. O zaman $C B_N = \sum_{n \le N} c_n s_n \langle y_n, \cdot \rangle y_n$'dir, dolayısıyla $\operatorname{tr}(C B_N) = \sum_{n \le N} s_n^p / S_N^{p-1} = S_N$'dir. $B_N$'nin tekil değerleri $c_n$'lerdir ve $(p - 1) q = p$ olduğundan $\sum_{n \le N} c_n^q = \sum_{n \le N} s_n^p / S_N^p = 1$'dir. Demek ki supremum her $N$ için en az $S_N$, dolayısıyla en az $\lVert C \rVert_{\mathcal{S}_p}$'dir; @prop:trid-trace-holder gereğince de en çok $\lVert C \rVert_{\mathcal{S}_p}$'dir. Kompakt $C$ ve $D$ ve sonlu ranklı $B$ için $\operatorname{tr}((C + D)B) = \operatorname{tr}(CB) + \operatorname{tr}(DB)$'dir ve supremum almak $\lVert C + D \rVert_{\mathcal{S}_p} \le \lVert C \rVert_{\mathcal{S}_p} + \lVert D \rVert_{\mathcal{S}_p}$ verir.
:::

::: solution exr:trid-trace-holder
$s_n = s_n(A)$ yazın. *Bir sınır.* Kompakt $D$ ve $M \ge 1$ için $\sigma_k = \sum_{m \le k} \langle x_m, D y_m \rangle$ ve $\tau_k = \sum_{m \le k} s_m(D)$ olsun; dolayısıyla @eq:trid-ky-fan-sup gereğince $|\sigma_k| \le \tau_k$'dir. Kısmi toplama ve $s_m - s_{m+1} \ge 0$ şunu verir:
$$ \Big| \sum_{m \le M} s_m \langle x_m, D y_m \rangle \Big| = \Big| \sum_{m < M} (s_m - s_{m+1}) \sigma_m + s_M \sigma_M \Big| \le \sum_{m < M} (s_m - s_{m+1}) \tau_m + s_M \tau_M = \sum_{m \le M} s_m s_m(D) . $$

*$AB$ iz sınıfındandır.* $(u_n)$, $(v_n)$, $k$ vektörden oluşan ortonormal aileler ve $C = \sum_{n \le k} \langle v_n, \cdot \rangle u_n$ olsun; dolayısıyla $\lVert C \rVert \le 1$ ve $s_m(BC) \le s_m(B)$'dir. O zaman $\sum_{n \le k} \langle v_n, AB u_n \rangle = \sum_m s_m \langle x_m, BC y_m \rangle$'dir ve @eq:trid-ky-fan-sup gereğince, $D = BC$ ile sınır ve diziler için Hölder eşitsizliği $\sum_{n \le k} s_n(AB) \le \sum_m s_m s_m(B) \le \lVert A \rVert_{\mathcal{S}_p} \lVert B \rVert_{\mathcal{S}_q}$ verir.

*Formül.* $A_N = \sum_{n \le N} s_n \langle x_n, \cdot \rangle y_n$ olsun. O zaman $A_N B = \sum_{n \le N} s_n \langle B^* x_n, \cdot \rangle y_n$'nin izi $\sum_{n \le N} s_n \langle x_n, B y_n \rangle$'dir. $A - A_N$'nin tekil değerleri $s_{N+1}, s_{N+2}, \ldots$'dir, dolayısıyla önceki adım $\lVert (A - A_N) B \rVert_{\mathcal{S}_1} \le (\sum_{n > N} s_n^p)^{1/p} \lVert B \rVert_{\mathcal{S}_q} \to 0$ verir. $|\operatorname{tr} T| \le \lVert T \rVert_{\mathcal{S}_1}$ ile $\operatorname{tr}(AB) = \sum_n s_n \langle x_n, B y_n \rangle$ olur ve $D = B$ ile $M \to \infty$ için sınır $|\operatorname{tr}(AB)| \le \sum_n s_n s_n(B) \le \lVert A \rVert_{\mathcal{S}_p} \lVert B \rVert_{\mathcal{S}_q}$ verir.
:::

::: solution exr:trid-kss-torus
*Vektörler.* $f g(D) e_k = g(k) f e_k$ ve $|e_k| = 1$'dir, dolayısıyla $\sum_k \lVert f g(D) e_k \rVert^2 = \sum_k |g(k)|^2 \lVert f \rVert_2^2$'dir.

*Çekirdek.* $G(z) = \sum_k g(k) e^{2\pi i k z}$ olsun; dolayısıyla Parseval özdeşliği gereğince $\lVert G \rVert_2 = \lVert g \rVert_{\ell^2}$ ile $G \in L^2(\mathbb{T})$'dir. $h \in L^2(\mathbb{T})$ için $g(D) h = \sum_k g(k) \hat h(k) e_k = G * h$'dir, dolayısıyla $f g(D)$'nin çekirdeği $f(x) G(x - y)$'dir. $\mathbb{T}$ ötelemeler altında değişmez olduğundan karesinin integrali $\int |f(x)|^2 \int |G(x - y)|^2 \, dy \, dx = \lVert f \rVert_2^2 \lVert G \rVert_2^2$'dir.
:::

::: solution exr:trid-bathtub-equality
Eşitlik geçerliyse $(|\xi|^2 - R^2)(F - G) \ge 0$ fonksiyonunun integrali $0$'dır, dolayısıyla fonksiyon hemen her yerde sıfırdır ve sıfır ölçülü bir küme olan $|\xi| = R$ küresinin dışında hemen her yerde $F = G$'dir. Şimdi, $|U| < \infty$ olduğundan Cauchy-Schwarz eşitsizliği gereğince $\varphi_k \in L^1$'dir, dolayısıyla $\hat\varphi_k$ ve $F$ süreklidir. Hemen her yerde $|U| \mathbf{1}_{|\xi| \le R}$'ye eşit olan sürekli bir fonksiyon açık yuvar üzerinde $|U|$, kapalı yuvarın dışında $0$'dır; bu, kürenin bir noktasında olanaksızdır. Demek ki lemma $F$ için kesin eşitsizliktir, @eq:trid-li-yau de öyledir.
:::

::: solution exr:trid-volterra
$J^* g(x) = \int_x^1 g$'dir ve @ex:trid-mercer örneğindeki gibi $J J^*$'ın çekirdeği $\min(x, y)$'dir. $\mu > 0$ ile $J J^* u = \mu u$ ise $u = \mu^{-1} \int_0^1 \min(x, y) u(y) \, dy$ süreklidir ve $u(0) = 0$'dır; sonra $u' = \mu^{-1} \int_x^1 u$ ve $u'(1) = 0$, ve $u'' = -u/\mu$ olur. Demek ki $\omega = \mu^{-1/2}$ ve $\cos \omega = 0$, yani $\omega = (k - \frac12)\pi$ ile $u = \sin(\omega x)$'tir ve her özdeğer basittir. Tersine, bu fonksiyonlar özfonksiyonlardır. $J^* J$ ile $J J^*$'ın sıfırdan farklı özdeğerleri katlılıkla aynıdır, dolayısıyla $s_k(J) = \mu_k^{1/2} = \frac{2}{(2k - 1)\pi}$'dir.
:::

::: solution exr:trid-rectangle
Özdeğerler $(j\pi/a)^2 + (k\pi/b)^2$'dir, dolayısıyla iz $Z_a(t) Z_b(t)$'dir; burada $Z_L(t) = \frac{L}{\sqrt{4\pi t}} - \frac12 + \varepsilon_L(t)$, @exr:trid-interval-trace alıştırmasındaki aralığın izidir ve $t \le 1$ için $0 < \varepsilon_L(t) \le C t^{-1/2} e^{-L^2/t}$'dir. Çarpımı açmak, $\frac{ab}{4\pi t} - \frac{a + b}{4\sqrt{\pi t}} + \frac14$ ile $m = \min(a, b)$ olmak üzere en çok $C' t^{-1} e^{-m^2/t}$ olan terimlerin toplamını verir; bu, her $c < m^2$ için $O(t^{-1/2} e^{-c/t})$'dir. İz, $t^{-1}$ ve $t^{-1/2}$'nin katsayılarını, dolayısıyla $ab$ ve $a + b$'yi belirler ve $a$, $b$, $x^2 - (a + b)x + ab$'nin kökleridir.
:::

::: solution exr:trid-images
$x + r$'yi $2r$ kaydırmak sinüsü $(-1)^k$ çarpanıyla değiştirir ve sinüs, sıfırlarının her birinin çevresinde tek fonksiyondur; bu, simetrileri ve $4r$ periyodunu verir. $y \in I$'yı sabit tutalım ve seriye $h(x)$ diyelim; seri düzgün yakınsar, dolayısıyla $h$ süreklidir ve $\pm r$'de sıfırdır. Birinci türden terimlerde $x \mapsto x - 4rj$, ikinci türden olanlarda $x \mapsto 2r - 4rj - x$ dönüşümünü yapın. $K_t$ çift fonksiyon, $\varphi_k$'nin periyodu $4r$ ve $\varphi_k(2r - x) = -\varphi_k(x)$ olduğundan terimler, $K_t(x - y) \varphi_k(x)$'in, $\mathbb{R}$'yi döşeyen $I + 4rj$ ve $(r, 3r) + 4rj$ aralıkları üzerindeki integralleri olur ve $a = k\pi/(2r)$ ile verilen formül gereğince
$$ \int_I h(x) \varphi_k(x) \, dx = \int_{\mathbb{R}} K_t(x - y) \varphi_k(x) \, dx = e^{-t\lambda_k} \varphi_k(y) , $$
elde edilir. Demek ki $h$ ile $p_I(t, \cdot, y)$'nin, $L^2(I)$'nın $(\varphi_k)$ ortonormal tabanındaki katsayıları aynıdır ve ikisi de süreklidir, dolayısıyla eşittirler. $x = y = 0$'da terimler $(-1)^m$ işaretiyle $K_t(2rm)$'dir ve bu, @lem:trid-interval-kernel lemmasının formülüdür.
:::

::: solution exr:trid-bs-ball
Özdeğeri $-\kappa^2 < 0$ olan radyal bir $\psi$ özfonksiyonu için $u = r\psi$, $u(0) = 0$'ı, $r < 1$ için $-u'' = (g - \kappa^2) u$'yu ve $r > 1$ için $-u'' = -\kappa^2 u$'yu sağlar; $u$ ve $u'$, $1$'de süreklidir. Burada $\kappa^2 < g$'dir: $H \ge -g$ olduğundan $\kappa^2 \le g$'dir ve $\kappa^2 = g$, içeride $u = r$ verir, dolayısıyla $u'(1) = u(1)$'dir; dışarıda ise $u'(1) = -\kappa u(1)$'dir. Demek ki içeride $k = \sqrt{g - \kappa^2}$ ile $u = \sin(kr)$, dışarıda $u = c e^{-\kappa r}$ ve $k \cot k = -\kappa < 0$'dır. $g \le \pi^2/4$ ise $k < \pi/2$ ve $k \cot k > 0$'dır, dolayısıyla çözüm yoktur. $g > \pi^2/4$ ise $k \cot k + \sqrt{g - k^2}$ fonksiyonu $k = \pi/2$'de pozitif, $\min(\pi, \sqrt g)$'nin yakınında negatiftir, dolayısıyla orada bir sıfırı vardır. Temel durum radyaldir. $V$ radyal olduğundan $H$'nin her özuzayı $\psi = r^{-1} u(r) Y_{\ell m}$ fonksiyonlarıyla gerilir. $H^1$'deki böyle $\psi$'ler için kutupsal koordinatlar, @prop:schr-radial-reduction önermesindeki gibi, $q(\psi) = \int_0^\infty \big( |u'|^2 + \ell(\ell + 1) |u|^2 / r^2 - g \mathbf{1}_{r < 1} |u|^2 \big) \, dr$ verir. Merkezkaç terimi negatif değildir, dolayısıyla radyal $\psi_0 = r^{-1} u Y_{00}$ fonksiyonu için $q(\psi_0) \le q(\psi)$ ve $\lVert \psi_0 \rVert = \lVert \psi \rVert$'dir. Demek ki $q(\psi) = -\kappa^2 \lVert \psi \rVert^2$ ise $q(\psi_0) \le -\kappa^2 \lVert \psi_0 \rVert^2$'dir ve min-maks ilkesi gereğince $H$'nin radyal fonksiyonlar üzerinde en çok $-\kappa^2$ olan bir özdeğeri vardır.
:::

::: solution exr:trid-karamata-monotone
$1 + \sin \lambda \ge 0$, $N \ge 0$ verir ve $N(0) = 0$'dır. Kısmi integrasyon $\int_0^\infty e^{-t\lambda} \, dN = t \int_0^\infty e^{-t\lambda} N(\lambda) \, d\lambda = \frac1t + t \operatorname{Im} \frac{1}{(t - i)^2} = \frac1t + \frac{2t^2}{(1 + t^2)^2}$ verir. Demek ki $t Z(t) = 1 + \frac{2t^3}{(1 + t^2)^2} \to 1$'dir, $N(\lambda)/\lambda = 1 + \sin \lambda$ ise salınır. Bozulan varsayım $N$'nin azalmayan olmasıdır: $\lambda = (2m + 1)\pi$'de $N'(\lambda) = 1 + \sin \lambda + \lambda \cos \lambda = 1 - (2m + 1)\pi < 0$'dır.
:::

::: solution exr:trid-thin-domain
$|U| = \int 2 e^{-x^2} \, dx = 2\sqrt\pi$'dir ve @thm:trid-weyl-law, $N(\lambda) \sim \pi \cdot 2\sqrt\pi \cdot \lambda/(4\pi^2) = \lambda/(2\sqrt\pi)$ verir. Sınıra düşey uzaklık $d$'yi sınırlar, dolayısıyla $\{d < \rho\}$, $e^{-x^2} - \rho < |y| < e^{-x^2}$ olan noktaları içerir. $|x| \le \sqrt{\log(1/\rho)}$ için bu kümenin $y$'deki uzunluğu $2\rho$'dur, dolayısıyla $|\{d < \rho\}| \ge 4\rho \sqrt{\log(1/\rho)}$'dur ve hiçbir $M$ sabiti işe yaramaz.
:::

::: solution exr:trid-polygon
1. Her dik açı $\frac{\pi^2 - \pi^2/4}{24\pi \cdot \pi/2} = \frac1{16}$ verir; dördü, @eq:trid-square-trace eşitliğinin sabiti olan $\frac14$'ü verir.
2. $j > k \ge 1$ olan $\sin jx \sin ky - \sin kx \sin jy$ özfonksiyonları, $S(t) = \sum_{k \ge 1} e^{-tk^2}$ ile $\frac12 (S(t)^2 - S(2t))$ izini verir. @exr:trid-interval-trace gereğince $S(t) = \frac12 \sqrt{\pi/t} - \frac12 + o(1)$'dir, dolayısıyla iz şudur:
$$ \frac{\pi}{8t} - \frac{(2 + \sqrt 2)\sqrt\pi}{8\sqrt t} + \frac38 + o(1) . $$
$\frac{\pi^2}{2}$ alanı $\frac{\pi}{8t}$'yi, $(2 + \sqrt 2)\pi$ çevresi ikinci terimi verir. $\frac\pi2, \frac\pi4, \frac\pi4$ açıları $\frac1{16} + 2 \cdot \frac{15}{96} = \frac38$ verir.
3. $\alpha_1 + \alpha_2 + \alpha_3 = \pi$ ile sabit $\frac{1}{24\pi} \big( \pi^2 \sum_i \frac{1}{\alpha_i} - \pi \big)$'dir. $1/\alpha$ dışbükey olduğundan $\sum_i 1/\alpha_i \ge 9/\pi$'dir ve eşitlik yalnızca eşit açılar için geçerlidir, dolayısıyla sabit en az $\frac{9\pi - \pi}{24\pi} = \frac13$'tür.
:::

::: solution exr:trid-liyau1983
1. $C_n = 4\pi^2 \omega_n^{-2/n}$'dir ve Weyl yasası $\lambda_N \sim 4\pi^2 (N/(\omega_n |U|))^{2/n} = C_n (N/|U|)^{2/n}$ verir.
2. $\lambda - \lambda_k$ terimleri ancak ve ancak $\lambda_k < \lambda$ ise pozitiftir, dolayısıyla $\sum_k (\lambda - \lambda_k)_+ = \max_N (N\lambda - \sum_{k \le N} \lambda_k)$'dir. @eq:trid-li-yau gereğince bu, en çok $N\lambda - \frac{n}{n + 2} C_n |U|^{-2/n} N^{1 + 2/n}$'nin gerçek $N \ge 0$ üzerinden maksimumudur. Maksimum $N_* = |U| (\lambda/C_n)^{n/2}$'de $\frac{2}{n + 2} N_* \lambda$ değeriyle alınır ve $C_n^{-n/2} = \omega_n/(2\pi)^n$, Berezin sınırını verir.
3. Her $\lambda > 0$ için $\sum_{k \le N} \lambda_k \ge N\lambda - \sum_k (\lambda - \lambda_k)_+ \ge N\lambda - \frac{2}{n + 2} \omega_n |U| \lambda^{1 + n/2} / (2\pi)^n$'dir. $\omega_n |U| \lambda^{n/2}/(2\pi)^n = N$ olacak biçimde $\lambda = C_n (N/|U|)^{2/n}$ seçin. Sağ taraf $\frac{n}{n + 2} N\lambda$'dır ve bu, @eq:trid-li-yau eşitsizliğidir.
:::

::: solution exr:trid-compute-disk
$[0.002, 0.02]$ üzerinde uydurma, @sec:trid-computing kısmındaki gibi, $A = 3.141690$, $L = 6.287627$, $c = 0.170516$ verir. $[0.0002, 0.002]$ üzerinde $A = 1.19$, $L = -139$ ve $c = -161$ verir. Nedeni kesmedir: $\lambda_{2000} = 8161$'dir, dolayısıyla $t = 0.0002$'de eksik özdeğerlerin katkısı, yaklaşık $1220$ olan bir ize yaklaşık $e^{-1.63}/(4t) \approx 240$'tır. Pencerede $t_0 \lambda_K$ büyük olmalıdır; $t_0 = 0.0002$ için bu, $8 \cdot 10^4$ dolayında bir $\lambda_K$, yani yaklaşık $2 \cdot 10^4$ özdeğer gerektirir.
:::

::: solution exr:trid-lean-trace
```lean
import Mathlib

open LinearMap

theorem trace_nonneg_of_eigenvalues {E : Type*} [NormedAddCommGroup E]
    [InnerProductSpace ℝ E] [FiniteDimensional ℝ E] {n : ℕ}
    (hn : Module.finrank ℝ E = n) {T : E →ₗ[ℝ] E} (hT : T.IsSymmetric)
    (hpos : ∀ i, 0 ≤ hT.eigenvalues hn i) : 0 ≤ T.trace ℝ E := by
  rw [hT.trace_eq_sum_eigenvalues hn]
  simpa using Finset.sum_nonneg fun i (_ : i ∈ Finset.univ) => hpos i
```

Yeniden yazmadan sonra hedef, $\mathbb{R}$'ye dönüştürülmüş bir özdeğerler toplamının negatif olmadığıdır ve `simpa` bu dönüştürmeyi kaldırır. Bir $P$ ortogonal izdüşümü, özdeğerleri $0$ ve $1$ olan simetrik bir operatördür, dolayısıyla teorem $\operatorname{tr} P \ge 0$ verir; iz formülü ise, @exr:trid-projection alıştırmasındaki gibi, $\operatorname{tr} P = n$, yani $1$'e eşit özdeğerlerin sayısını verir.

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
