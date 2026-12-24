---
title: "Hidrojen atomu"
source: content/N12-spectral-theory/10-schrodinger-operators/06-schr-hydrogen.md
source_hash: "6b6b202b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sabit duran bir protonun alanındaki, kütlesi $m$ ve yükü $-e$ olan bir elektronun enerji operatörü $-\frac{\hbar^2}{2m} \Delta - \frac{e^2}{|x|}$'dir. Birimleri $\frac{\hbar^2}{2m} = 1$ ve $e^2 = 1$ olacak biçimde seçiyor ve şunu inceliyoruz:
$$ H = -\Delta - \frac{1}{|x|} \qquad \text{şu uzayda: } H^2(\mathbb{R}^3) . $$ {#eq:schr-hydrogen}
@ex:krel-hydrogen ve @thm:krel-kato gereğince $H$ öz-eşleniktir ve $C_c^\infty(\mathbb{R}^3)$ bir öz tanım kümesidir. Bir Schrödinger operatörünün, esas spektrumunun altındaki bir özdeğer için bir özvektörüne **bağlı durum** (bound state) denir. Spektrumun alt ucu bir özdeğerse onun özvektörlerine **temel durum** (ground state), özdeğere de temel durum enerjisi denir.

$\chi \in C^\infty(\mathbb{R})$, $(-\infty, 1]$ üzerinde $0$, $[2, \infty)$ üzerinde $1$ olsun ve $\mathbb{R}^3$ üzerinde $\chi_\varepsilon(x) = \chi(|x|/\varepsilon)$ olsun. O zaman $|\nabla \chi_\varepsilon| \le C/\varepsilon$ ve $|\Delta \chi_\varepsilon| \le C/\varepsilon^2$'dir; ikisinin de desteği, hacmi $28\pi\varepsilon^3/3$ olan $\varepsilon \le |x| \le 2\varepsilon$ kabuğundadır.

::: proposition prop:schr-ground-state (Hidrojenin temel durumu)
$\psi_0(x) = e^{-|x|/2}$ fonksiyonu $H^2(\mathbb{R}^3)$'tedir ve $H \psi_0 = -\frac14 \psi_0$'dır. Her $f \in H^2(\mathbb{R}^3)$ için $\langle f, H f \rangle \ge -\frac14 \lVert f \rVert^2$'dir. Demek ki $-\frac14$, $H$'nin spektrumunun alt ucudur.
:::

::: proof
*Özvektör.* @thm:schr-hydrogen için daha fazlasını ispatlıyoruz. $f \in C^2(\mathbb{R}^3 \setminus \{0\})$ olsun, $f$ ve $\nabla f$, $0 < |x| < 1$ üzerinde sınırlı olsun ve $f$ ile $\mathbb{R}^3 \setminus \{0\}$ üzerinde hesaplanan $g = -\Delta f - f/|x|$, $L^2(\mathbb{R}^3)$'te olsun. $f \in H^2(\mathbb{R}^3)$ ve $H f = g$ olduğunu gösteriyoruz. $\varphi \in C_c^\infty(\mathbb{R}^3)$ olsun. $\chi_\varepsilon f$ fonksiyonu $\mathbb{R}^3$ üzerinde $C^2$ sınıfındandır, dolayısıyla iki kısmi integrasyon şunu verir:
$$ \int \chi_\varepsilon f \, \Delta \bar\varphi \, dx = \int \big( \chi_\varepsilon \Delta f + 2 \nabla \chi_\varepsilon \cdot \nabla f + f \Delta \chi_\varepsilon \big) \bar\varphi \, dx . $$
Son iki terim $O(\varepsilon^{-1} \varepsilon^3)$ ve $O(\varepsilon^{-2} \varepsilon^3)$'tür. $\Delta f = -g - f/|x|$ olduğundan ve $1/|x|$, $0$'ın yakınında integrallenebilir olduğundan baskın yakınsaklık (@thm:mct-dominated), $\varepsilon \to 0$ iken, $\langle H \varphi, f \rangle = \langle \varphi, g \rangle$ verir. $C_c^\infty(\mathbb{R}^3)$ bir öz tanım kümesi olduğundan $H$'nin ona kısıtlamasının eşleniği $H^* = H$'dir, dolayısıyla $f \in H^2(\mathbb{R}^3)$ ve $H f = g$'dir. $\psi_0$ için @chk:schr-radial, $g = -\frac14 \psi_0$ verir ve $|\nabla \psi_0| = \frac12 \psi_0$'dır.

*Sınır.* Eşitsizliğin iki tarafı da $H$'nin grafik normunda süreklidir, dolayısıyla $f \in C_c^\infty(\mathbb{R}^3)$ almak yeter. Kompakt destekli bir Lipschitz fonksiyonu olan $g = e^{|x|/2} f$ ile $f = \psi_0 g$ yazalım. $\nabla \psi_0 = -\frac12 \psi_0 \, x/|x|$ eşitliğinden
$$ |\nabla f|^2 = e^{-r} \Big( |\nabla g|^2 - \frac{x}{2r} \cdot \nabla |g|^2 + \frac{|g|^2}{4} \Big) . $$
$F = e^{-r} x/r$ olsun; $x \ne 0$ için $\operatorname{div} F = e^{-r} (2/r - 1)$'dir. $\chi_\varepsilon F \cdot \nabla |g|^2$'nin kısmi integrasyonu, $\nabla \chi_\varepsilon$'dan gelen $O(\varepsilon^2)$'lik bir hatayla, $-\frac12 \int F \cdot \nabla |g|^2 \, dx = \frac12 \int e^{-r} (2/r - 1) |g|^2 \, dx$ verir. Demek ki
$$ \langle f, H f \rangle = \int |\nabla f|^2 \, dx - \int \frac{|f|^2}{r} \, dx = \int e^{-r} |\nabla g|^2 \, dx - \frac14 \lVert f \rVert^2 \ge -\frac14 \lVert f \rVert^2 . $$
:::

$Y_{\ell m}$'ler, @prop:schr-radial-reduction önermesindeki gibi, $\mathcal{H}_\ell$'lerin ortonormal tabanları olsun.

::: theorem thm:schr-hydrogen (Hidrojenin spektrumu)
$H^2(\mathbb{R}^3)$ üzerindeki $H = -\Delta - 1/|x|$ operatörünün esas spektrumu $[0, \infty)$'dur ve
$$ \sigma(H) = \Big\{ -\frac{1}{4n^2} : n = 1, 2, 3, \ldots \Big\} \cup [0, \infty) . $$ {#eq:schr-hydrogen-spectrum}
Her $-1/(4n^2)$, $n^2$ katlılıklı bir özdeğerdir; özvektörleri $0 \le \ell \le n - 1$ ve $-\ell \le m \le \ell$ için $\psi_{n\ell m} = r^{-1} u_{n\ell}(r) Y_{\ell m}(\omega)$'dır. Burada $u_{n\ell}(r) = r^{\ell + 1} e^{-r/(2n)} v_{n\ell}(r)$'dir ve $v_{n\ell} = \sum_k c_k r^k$, $n - \ell - 1$. dereceden, $c_0 = 1$ olan ve şunu sağlayan polinomdur:
$$ c_{k+1} = \frac{2\kappa (k + \ell + 1) - 1}{(k + 1)(k + 2\ell + 2)} \, c_k , \qquad \kappa = \frac{1}{2n} . $$ {#eq:schr-series}
:::

@eq:schr-hydrogen-spectrum kümesine **hidrojen atomunun spektrumu** (spectrum of the hydrogen atom) denir.

::: proof
*Plan.* Bir özvektörün @eq:schr-radial-coefficient ile verilen radyal katsayıları $\tau_\ell u = \lambda u$'yu çözer ve $0$'da sıfır olur. Bunu, $L^2$'de bir çözüm için sona ermek zorunda olan bir kuvvet serisiyle çözüyoruz; seri ancak ve ancak $\lambda = -1/(4n^2)$ ise sona erer.

*Adım 0.* @thm:essp-schrodinger teoremini uygulayan @ex:essp-hydrogen gereğince $\sigma_{ess}(H) = [0, \infty)$'dur ve $\sigma(H) \cap (-\infty, 0)$ sonlu katlılıklı özdeğerlerden oluşur.

*Adım 1.* $\psi \ne 0$ ve $\lambda = -\kappa^2 < 0$ ile $H\psi = \lambda \psi$ olsun. @lem:krel-sobolev-infinity gereğince $\psi$ sınırlı ve süreklidir. $Y \in \mathcal{H}_\ell$ için $u(r) = r \int_{S^2} \overline{Y(\omega)} \psi(r\omega) \, d\sigma(\omega)$ olsun. O zaman $u$ süreklidir, $|u(r)| \le C r$'dir ve @prop:schr-radial-reduction gereğince $u \in L^2(0, \infty)$'dur. Gerçek $w \in C_c^\infty(0, \infty)$ için $\varphi = r^{-1} w(r) Y(\omega)$, $C_c^\infty(\mathbb{R}^3)$'tedir ve $v(r) = -1/r$ ile @eq:schr-radial gereğince $H\varphi = r^{-1} (\tau_\ell w) Y$'dir. Kutupsal koordinatlar $\langle H\varphi, \psi \rangle = \lambda \langle \varphi, \psi \rangle$ eşitliğini şuna dönüştürür:
$$ \int_0^\infty (\tau_\ell w) \, u \, dr = \lambda \int_0^\infty w u \, dr . $$
Demek ki, $q(r) = \ell(\ell + 1)/r^2 - 1/r + \kappa^2$ ile, $(0, \infty)$ üzerinde distribüsyon olarak $u'' = q u$'dur. $F(r) = \int_1^r (r - s) q(s) u(s) \, ds$ fonksiyonu $C^2$ sınıfındandır ve $F'' = q u$'dur, dolayısıyla $(u - F)'' = 0$'dır ve $u - F$ afindir (yumuşatın). Demek ki $u$, $u'' = q u$'nun $C^2$ sınıfından bir çözümüdür.

*Adım 2.* $u = r^{\ell + 1} e^{-\kappa r} v$ koyalım. O zaman $u'' = q u$ şuna dönüşür:
$$ r v'' + 2(\ell + 1 - \kappa r) v' + \big( 1 - 2\kappa(\ell + 1) \big) v = 0 . $$
Bir $v = \sum c_k r^k$ kuvvet serisi bunu ancak ve ancak katsayılar @eq:schr-series eşitliğini sağlarsa çözer. $c_{k+1}/c_k \to 0$ olduğundan seri, $c_0 = 1$ ile, bütün $r$'ler için yakınsar ve $r \to 0$ iken $u_0(r)/r^{\ell + 1} \to 1$ olan bir $u_0 = r^{\ell + 1} e^{-\kappa r} v_0$ çözümünü verir. $W = u_0 u' - u_0' u$ Wronskiyeni sabittir. $u_0 > 0$ olan bir $(0, r_1]$ aralığında $(u/u_0)' = W/u_0^2$'dir, dolayısıyla
$$ u(r) = u_0(r) \Big( \frac{u(r_1)}{u_0(r_1)} - W \int_r^{r_1} \frac{ds}{u_0(s)^2} \Big) . $$
$r \to 0$ iken integral yaklaşık $r^{-2\ell - 1}/(2\ell + 1)$, $W$'li terim de yaklaşık $-W r^{-\ell}/(2\ell + 1)$'dir. $W = 0$ olmadıkça bu, $O(r)$ değildir. Demek ki $(0, r_1]$ üzerinde, @thm:cmap-picard-lindelof içindeki biriciklik gereğince de $(0, \infty)$ üzerinde $u = C u_0$'dır.

*Adım 3.* Serinin sona ermediğini, dolayısıyla hiçbir $c_k$'nin $0$ olmadığını varsayalım. $K$ büyük olmak üzere $k \ge K$ için @eq:schr-series içindeki çarpan en az $\frac{3\kappa/2}{k + 1}$'dir, dolayısıyla $k \ge K$ olan $c_k$'lerin işareti aynıdır ve $c' > 0$ ile $|c_k| \ge c' (3\kappa/2)^k / k!$'dir. O zaman bir $p$ polinomu için $|v_0(r)| \ge c' e^{3\kappa r/2} - p(r)$ ve büyük $r$ için $|u_0(r)| \ge e^{\kappa r/2}$'dir. Demek ki $u_0 \notin L^2$ ve $C = 0$'dır. Seri, bir $k$ için $c_{k+1} = 0 \ne c_k$ olduğunda, yani $2\kappa(k + \ell + 1) = 1$, ya da $n = k + \ell + 1 \ge \ell + 1$ ile $\lambda = -1/(4n^2)$ olduğunda sona erer. O zaman $v_0 = v_{n\ell}$ ve $u_0 = u_{n\ell}$'dir.

*Adım 4.* Bütün $n$'ler için $\lambda \ne -1/(4n^2)$ ise $\psi$'nin bütün katsayıları sıfırdır, dolayısıyla $\psi = 0$'dır. $\lambda = -1/(4n^2)$ ise $\psi$'nin $Y_{\ell m}$ yönündeki katsayısı $\ell \ge n$ için $0$, $\ell < n$ için $u_{n\ell}$'nin bir $C_{\ell m} u_{n\ell}$ katıdır. Demek ki $\psi \mapsto (C_{\ell m})$, $N = \sum_{\ell < n} (2\ell + 1) = n^2$ olmak üzere $\mathbb{C}^N$'nin içine birebirdir. Tersine, $p \in h_\ell$ ile $Y_{\ell m} = p|_{S^2}$ yazalım. O zaman $\psi_{n\ell m} = e^{-r/(2n)} v_{n\ell}(r) p(x)$, $0$'dan uzakta pürüzsüzdür, $0$'ın yakınında gradyanıyla birlikte sınırlıdır, türevleriyle birlikte üstel olarak azalır ve @eq:schr-radial gereğince $0$'dan uzakta $-\Delta f - f/|x| = \lambda f$'yi çözer. @prop:schr-ground-state ispatı gereğince $H \psi_{n\ell m} = \lambda \psi_{n\ell m}$'dir. $n^2$ tane $\psi_{n\ell m}$ fonksiyonu @prop:schr-radial-reduction gereğince ortogonaldir, dolayısıyla katlılık $n^2$'dir.
:::

$-1/(4n^2)$ enerjisi $\ell < n$'ye bağlı değildir. Dönmeler altında değişmezlik $2\ell + 1$ çarpanını açıklar, ama bunu açıklamaz; @exr:schr-pauli1926 bunun arkasındaki daha büyük simetriyi bulur. Özdeğerler, @thm:mmax-coulomb-infinite teoreminin öngördüğü gibi, sonsuz toplam katlılıkla $0$'da yığılır. $[0, \infty)$'da özdeğer yoktur (@cor:schr-no-positive).

::: example ex:schr-hydrogen-states (Hidrojenin ilk durumları)
$n = 1$ için biricik $\ell$ değeri $0$'dır ve $v_{10} = 1$'dir. $\int_0^\infty r^2 e^{-r} \, dr = 2$ olduğundan normlanmış radyal fonksiyon $u_{10} = r e^{-r/2}/\sqrt 2$'dir ve $Y_{00} = (4\pi)^{-1/2}$ ile temel durum $\psi_{100} = (8\pi)^{-1/2} e^{-r/2}$'dir. $r$'nin olasılık yoğunluğu $\frac12 r^2 e^{-r}$'dir; en büyük değerini, bu birimlerde Bohr yarıçapı olan $r = 2$'de alır. Ortalama yarıçap şudur:
$$ \langle r \rangle = \frac12 \int_0^\infty r^3 e^{-r} \, dr = 3 , \qquad \Big\langle \frac1r \Big\rangle = \frac12 \int_0^\infty r e^{-r} \, dr = \frac12 . $$
$n = 2$ ve $\ell = 1$ için @eq:schr-series, $v_{21} = 1$ ve $u_{21} = r^2 e^{-r/4}$ verir; $\int_0^\infty r^4 e^{-r/2} \, dr = 768$'dir. $p = x_3$ ile özvektör $x_3 e^{-|x|/4}$'tür. $n = 2$ ve $\ell = 0$ için $c_1 = -\frac14$ ve $v_{20} = 1 - r/4$'tür; $r = 4$'te bir düğümü vardır (@fig:schr-hydrogen).
:::

::: figure fig:schr-hydrogen {fig=n12-schr-hydrogen width=0.95}
Hidrojenin normlanmış $u_{n\ell}$ radyal fonksiyonları, $r$'ye karşı. (a) $n = 1, \ell = 0$ ve $n = 2, \ell = 0, 1$. (b) $n = 3$, $\ell = 0, 1, 2$. Her $u_{n\ell}$'nin $(0, \infty)$'da $n - \ell - 1$ sıfırı vardır ve fonksiyonlar $n^2$ gibi yayılır.
:::

Yükü $Z > 0$ olan bir çekirdek için @prop:ston-dilation içinde $e^\theta = Z$ olsun. $U(\theta)$, $-\Delta$'yı $Z^{-2}$ ile, $|x|^{-1}$'i $Z^{-1}$ ile ölçeklediğinden
$$ -\Delta - \frac{Z}{|x|} = Z^2 \, U(\theta) H U(\theta)^{-1} . $$
Özdeğerleri, $\psi_{n\ell m}(Zx)$ özvektörleriyle, $n^2$ katlılıklı $-Z^2/(4n^2)$'lerdir; temel durum $e^{-Z|x|/2}$'dir.

::: check chk:schr-hydrogen
1. $H$'nin, $Y \in \mathcal{H}_2$ ile $r^{-1} u(r) Y(\omega)$ biçiminde ve $-\frac1{16}$ özdeğerli bir özvektörü neden yoktur?
2. $-\Delta - 3/|x|$'in temel durum enerjisi nedir ve temel durumunun ortalama yarıçapı nedir?
:::
