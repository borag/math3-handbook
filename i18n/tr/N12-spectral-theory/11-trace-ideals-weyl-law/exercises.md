---
title: "Alıştırmalar"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/exercises.md
source_hash: "ea08a6e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:trid-diagonal {level=1}
$\ell^2$ üzerinde $a_k \to 0$ ile $A e_k = a_k e_k$ olsun. $A$'nın tekil değerlerinin azalan sırada $|a_k|$ sayıları olduğunu, dolayısıyla $\lVert A \rVert_{\mathcal{S}_p} = (\sum_k |a_k|^p)^{1/p}$ olduğunu gösterin. $A \in \mathcal{S}_{p_0}$ ise $\lVert A \rVert_{\mathcal{S}_p}$'nin $p \ge p_0$'a göre azaldığını ve $p \to \infty$ iken $\lVert A \rVert$'ya yakınsadığını gösterin.
:::

::: exercise exr:trid-no-schatten {level=1}
$A e_k = e_k / \log(k + 1)$'in, $\ell^2$ üzerinde, $p < \infty$ olan hiçbir $\mathcal{S}_p$'de olmayan kompakt bir operatör tanımladığını gösterin.
:::

::: exercise exr:trid-projection {level=1}
$P$, boyutu $n$ olan bir alt uzayın üzerine ortogonal izdüşüm olsun. Her ortonormal tabanda $\operatorname{tr} P = n$ olduğunu ve $\lVert P \rVert_{\mathcal{S}_p} = n^{1/p}$ olduğunu gösterin.
:::

::: exercise exr:trid-interval-trace {level=1}
$(0, L)$'nin Dirichlet özdeğerleri $(k\pi/L)^2$'dir. @thm:psum-theta teoremini kullanarak şunu gösterin:
$$ \operatorname{tr} e^{t\Delta} = \frac{L}{\sqrt{4\pi t}} - \frac12 + \frac{L}{\sqrt{\pi t}} \sum_{j \ge 1} e^{-j^2 L^2/t} , $$
ve @eq:trid-square-trace içindeki üç terimi bundan türetin.
:::

::: exercise exr:trid-triangle {level=2}
$1 < p < \infty$ ve $\frac1p + \frac1q = 1$ olsun. Kompakt $C = \sum_n s_n \langle x_n, \cdot \rangle y_n$ için, rankı $N$ olan ve $\lVert B_N \rVert_{\mathcal{S}_q} = 1$ ile $\operatorname{tr}(C B_N) = (\sum_{n \le N} s_n^p)^{1/p}$'yi sağlayan bir $B_N$ bulun. Supremum $\lVert B \rVert_{\mathcal{S}_q} \le 1$ olan sonlu ranklı $B$'ler üzerinden alınmak üzere $\lVert C \rVert_{\mathcal{S}_p} = \sup |\operatorname{tr}(CB)|$ olduğunu ve @thm:trid-ideal teoremindeki üçgen eşitsizliğinin ikinci bir ispatını bundan çıkarın.
:::

::: exercise exr:trid-trace-holder {level=2}
@prop:trid-trace-holder önermesini Horn eşitsizliği olmadan ispatlayın. $A = \sum_n s_n(A) \langle x_n, \cdot \rangle y_n$ ve $B \in \mathcal{S}_q$ olsun. $\operatorname{tr}(AB) = \sum_n s_n(A) \langle x_n, B y_n \rangle$ olduğunu gösterin. @eq:trid-ky-fan-sup eşitliğini ve kısmi toplamayı kullanarak $|\operatorname{tr}(AB)| \le \sum_n s_n(A) s_n(B)$ elde edin ve diziler için Hölder eşitsizliğiyle bitirin.
:::

::: exercise exr:trid-kss-torus {level=2}
$\mathbb{T} = \mathbb{R}/\mathbb{Z}$ ve $e_k(x) = e^{2\pi i k x}$ ile $L^2(\mathbb{T})$ üzerinde, $g \in \ell^2(\mathbb{Z})$ için $g(D) e_k = g(k) e_k$ olsun ve $f \in L^2(\mathbb{T})$ olsun. $\lVert f g(D) \rVert_{\mathcal{S}_2} = \lVert f \rVert_2 \lVert g \rVert_{\ell^2}$ olduğunu iki yolla gösterin: $f g(D) e_k$ vektörlerinden ve $f g(D)$'nin çekirdeğinden.
:::

::: exercise exr:trid-bathtub-equality {level=2}
@lem:trid-bathtub lemmasında eşitliğin yalnızca hemen her yerde $F = m \mathbf{1}_{|\xi| \le R}$ ise geçerli olduğunu gösterin. $\hat\varphi_k$'nin sürekliliğinden @eq:trid-li-yau eşitsizliğinin kesin eşitsizlik olduğunu çıkarın.
:::

::: exercise exr:trid-volterra {level=2}
$L^2[0, 1]$ üzerinde $J f(x) = \int_0^x f$ olsun. $J J^*$'ın çekirdeğinin $\min(x, y)$, özfonksiyonlarının $\sin((k - \frac12)\pi x)$ ve $s_k(J) = \frac{2}{(2k - 1)\pi}$ olduğunu gösterin.
:::

::: exercise exr:trid-rectangle {level=3}
$(0, a) \times (0, b)$ dikdörtgeninin ısı izinin, bir $c > 0$ için $O(t^{-1/2} e^{-c/t})$ olan bir hata farkıyla, $\frac{ab}{4\pi t} - \frac{a + b}{4\sqrt{\pi t}} + \frac14$ olduğunu gösterin. Isı izinin dikdörtgeni eşlik farkıyla belirlediğini çıkarın.
:::

::: exercise exr:trid-images {level=3}
$I = (-r, r)$ olsun. @sec:trid-heat-trace kısmındaki $\varphi_k$ formülünün $\mathbb{R}$ üzerinde $\pm r$ çevresinde tek fonksiyon olduğunu ve periyodunun $4r$ olduğunu gösterin. $\int K_t(x - y) \sin(a x + b) \, dx = e^{-ta^2} \sin(a y + b)$'yi kullanarak $p_I(t, x, y) = \sum_{j \in \mathbb{Z}} \big( K_t(x - y + 4rj) - K_t(x + y - 2r + 4rj) \big)$ olduğunu gösterin ve $x = y = 0$'da @lem:trid-interval-kernel lemmasının formülünü yeniden elde edin.
:::

::: exercise exr:trid-bs-ball {level=3}
$\mathbb{R}^3$'te $V = -g \mathbf{1}_{|x| < 1}$ olsun. @ex:trid-square-well gereğince $g < 2$ için bağlı durum yoktur. Radyal bir $\psi$ özfonksiyonu için $u(r) = r \psi(r)$ ile, radyal bir bağlı durumun ancak ve ancak $g > \pi^2/4$ ise var olduğunu gösterin. İlk bağlı durum neden radyaldir?
:::

::: exercise exr:trid-karamata-monotone {level=3}
$N(\lambda) = \lambda (1 + \sin \lambda)$ olsun. $t \to 0$ iken $t \int_0^\infty e^{-t\lambda} \, dN(\lambda) \to 1$ olduğunu ve $N(\lambda)/\lambda$'nın limiti olmadığını gösterin. @thm:trid-karamata teoreminin hangi varsayımı bozulur?
:::

::: exercise exr:trid-thin-domain {level=3}
$U = \{(x, y) \in \mathbb{R}^2 : |y| < e^{-x^2}\}$ olsun. $|U| = 2\sqrt\pi$ ve $N(\lambda) \sim \lambda/(2\sqrt\pi)$ olduğunu gösterin. $U$'nun @thm:trid-heat-trace teoreminin varsayımını sağlamadığını gösterin.
:::

::: exercise exr:trid-polygon {level=4 source=kac1966}
Kac [@kac1966], açıları $\alpha_1, \ldots, \alpha_m$ olan bir $U$ çokgeni için şunu bildirir:
$$ \operatorname{tr} e^{t\Delta_U} = \frac{|U|}{4\pi t} - \frac{|\partial U|}{8\sqrt{\pi t}} + \sum_i \frac{\pi^2 - \alpha_i^2}{24\pi\alpha_i} + o(1) . $$

1. Kenarı $\pi$ olan kare için sabit terimi @eq:trid-square-trace ile kontrol edin.
2. $0 < y < x < \pi$ üçgeninin Dirichlet özdeğerleri, $j > k \ge 1$ olan $j^2 + k^2$ sayılarıdır. Isı izini @eq:trid-square-trace eşitliğinden $o(1)$ farkıyla hesaplayın ve formülün üç terimini de, $\frac38$ sabitiyle, kontrol edin.
3. Bütün üçgenler arasında sabit terimin, $\frac13$ olduğu eşkenar üçgende en küçük olduğunu gösterin.
:::

::: exercise exr:trid-liyau1983 {level=4 source=liyau1983}
Li ve Yau [@liyau1983], @eq:trid-li-yau eşitsizliğini $\frac1N \sum_{k \le N} \lambda_k \ge \frac{n}{n + 2} C_n (N/|U|)^{2/n}$ biçiminde ispatladı.

1. $C_n$'yi bulun ve onun, $\lambda_N$ için Weyl yasasının sabiti olduğunu gösterin.
2. Sol tarafı $\max_N (N\lambda - \sum_{k \le N} \lambda_k)$ olarak yazarak, @eq:trid-li-yau eşitsizliğinin $\sum_k (\lambda - \lambda_k)_+ \le \frac{2}{n + 2} \omega_n |U| \lambda^{1 + n/2} / (2\pi)^n$ Berezin eşitsizliğini gerektirdiğini gösterin.
3. Verilen $N$ için $\lambda$'yı seçerek karşıtını gösterin.
:::

::: exercise exr:trid-compute-disk {level=2 compute=true}
`examples/N12/heattrace` içindeki `DiskEigenvalues` ve `Fit` ile, birim diskin ilk $2000$ özdeğerinden $[0.0002, 0.002]$ penceresinde $A$, $L$ ve $c$'yi uydurun ve @sec:trid-computing kısmına göre değişimi açıklayın.
:::

::: exercise exr:trid-lean-trace {level=2 lean=true}
Mathlib'in, izi özdeğerlerin toplamı olarak veren `LinearMap.IsSymmetric.trace_eq_sum_eigenvalues` teoremini kullanarak, gerçek bir uzay üzerinde özdeğerleri negatif olmayan simetrik bir operatörün izinin negatif olmadığını Lean'de ispatlayın. Bu, @exr:trid-projection hakkında ne söyler?
:::

## Konuşalım

- Isı izi alanı, çevreyi ve köşeleri duyar, ama şekli duymaz. Özdeğerler size başka ne söyleyebilir?
- Weyl yasasının ispatı $U$'nun hiçbir düzenliliğini gerektirmez, ama hiçbir hız vermez. Bir hız ne zaman bir varsayıma değer?
- Proje: `heattrace` ile disk için $k = 10^4$'e kadar $\lambda_k / (4k)$'yi hesaplayın ve en küçük değeri arayın. Diskler için ispatlanmış olan @eq:trid-polya gereğince bu değer $1$'in üstünde kalır.
