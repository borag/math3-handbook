---
title: "Çözümler"
source: content/C8-classical-mechanics/10-liouville-arnold/solutions.md
source_hash: "9e403195"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:larn-opening
1. $F_1 = \frac12p_1^2 + U(q^1)$ ve $F_2 = p_2$ alın. Farklı çiftlere bağlıdırlar, dolayısıyla $\{F_1, F_2\} = 0$ ve $H = F_1 + \frac12F_2^2$'dir. Diferansiyeller yalnızca $dF_1 = 0$ olan yerde bağımlıdır, dolayısıyla $p_1 = 0$'dır. Bu küme her $U$ için sıfır ölçülüdür.
2. Evet: $\{q^1 + p_2, q^2 + p_1\} = \{q^1, p_1\} + \{p_2, q^2\} = 1 - 1 = 0$.
3. Tam olarak $F_1, \dots, F_n$'nin bağımlı olduğu yerde. $dH = \sum dF_i$ olduğundan iki diferansiyel ailesi de her noktada aynı uzayı gerer.
:::

::: answer chk:larn-level-sets
1. $f_2 > 0$ için iki bileşen vardır: $p = (f_1, \pm\sqrt{f_2})$ düzlemleri; ikisi de regülerdir. $f_2 = 0$ için bir $p = (f_1, 0)$ düzlemi vardır. Regüler değildir, çünkü üzerinde $dF_2 = 2p_2\,dp_2 = 0$'dır. $f_2 < 0$ için seviye kümesi boştur.
2. Kritik noktalar, $E = 0$ olan $(\pm1, 0)$ ve $E = \frac14$ olan $(0, 0)$'dır. $E = 0$ için iki bileşen, regüler olmayan iki nokta vardır. $0 < E < \frac14$ için ikisi de regüler olan iki kapalı eğri vardır. $E = \frac14$ için regüler olmayan bir bileşen, bir sekiz şekli vardır. $E > \frac14$ için bir kapalı eğri vardır ve regülerdir.
3. Bir denge noktasında $X_H = 0$'dır, dolayısıyla $dF_1 = dH = 0$'dır. O zaman diferansiyeller bağımlıdır ve nokta regüler değildir.
:::

::: answer chk:larn-action
1. Akışlar $g_1^s(x, y) = (x + s, y)$ ve $g_2^r(x, y) = (x, y + rx)$'tir. Demek ki $g_1^s \circ g_2^r(x, y) = (x + s, y + rx)$'tir, ama $g_2^r \circ g_1^s(x, y) = (x + s, y + rx + rs)$'dir.
2. $g^\tau(x, \theta) = (x + \tau_1, \theta + \tau_1 + \tau_2)$'dir. Bu, $\tau_1 = 0$ ve $\tau_2 \in 2\pi\mathbb{Z}$ için $(x, \theta)$'dır.
3. Yörüngeler doğrulardır ve açık değildir. Boyutlar farklı olduğundan $\mathbb{R} \to \mathbb{R}^2$ yörünge dönüşümü bir yerel difeomorfizma değildir.
:::

::: answer chk:larn-lattices
1. Hayır. Ayrık olsaydı, bir $v$ için $\mathbb{Z}v$ olurdu. O zaman $m, n$ tam sayılarıyla $1 = mv$ ve $\sqrt2 = nv$ olur ve $\sqrt2 = n/m$ rasyonel olurdu. Önerme uygulanmaz. Grup @exr:larn-lean gereğince yoğundur.
2. $(1, 1)$ ve $(0, 2)$. Gerçekten de $(2, 0) = 2(1, 1) - (0, 2)$'dir ve iki vektör bağımsızdır.
3. $S^2$ kompakt olduğundan $S^2$ üzerindeki iki değişmeli alan tamdır. Her noktada bağımsız olsalardı $S^2$, $T^2$'ye difeomorf olurdu. Bu yanlıştır, çünkü $H^1(S^2) = 0$ ve $H^1(T^2) \cong \mathbb{R}^2$'dir (@prop:drc-torus). Demek ki $S^2$ üzerindeki iki değişmeli alan bir noktada bağımlıdır.
:::

::: answer chk:larn-theorem
1. $z = (1, 1, -1)$ ile rezonanslıdır. Hiçbir yörünge yoğun değildir. Hiçbir yörünge kapalı da değildir: bir $T$ periyodu $T \in 2\pi\mathbb{Z}$ ve $\sqrt2\,T \in 2\pi\mathbb{Z}$ gerektirirdi. Her yörüngenin kapanışı, üzerinde $\varphi_1 + \varphi_2 - \varphi_3$'ün sabit olduğu, boyutu 2 olan bir tordur.
2. Örneğin, $\det A = -1$ ile $A = \begin{pmatrix} -1 & 1 \\ 3 & -2 \end{pmatrix}$. Gerçekten de $-2 + 3 = 1$ ve $6 - 6 = 0$'dır.
3. $\nu$ rezonanssızdır. @prop:larn-weyl gereğince zaman ortalaması tor üzerindeki ortalamadır: $\frac12 \cdot \frac12 = \frac14$.
:::

::: answer chk:larn-actions
1. Düzey üzerinde $\theta$ bir kez dolanır ve $M$ sabittir. Demek ki $I = \frac1{2\pi}\int_0^{2\pi}M\,d\theta = M$ ve $H = I^2/(2mr_0^2)$'dir.
2. $H$'nin bir yörüngesi üzerinde iki açı da $2\pi$ kadar büyür. @prop:larn-action-well-defined gereğince $\oint\lambda = 2\pi(I_1 + I_2) = 2\pi(f_1 + f_2)$'dir.
3. $\varphi_1$, $-\varphi_1$ olur ve $I_1$, $-I_1$ olur. Bu, $A = \operatorname{diag}(-1, 1, \dots, 1)$ ile olan değişimdir.
:::

::: answer chk:larn-angles
1. $\nu = dE/dI = 1 + 2I$ ve $(1 + 2I)^2 = 1 + 4E$'dir. Demek ki $T = 2\pi/\sqrt{1 + 4E}$'dir.
2. $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ve $(A^{-1})^{\mathsf T} = \begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix}$'dir. Demek ki $I' = (I_1, I_2 - I_1)$ ve $E = \nu_1I'_1 + \nu_2(I'_1 + I'_2) = (\nu_1 + \nu_2)I'_1 + \nu_2I'_2$'dir. Frekanslar $A\nu$'dür.
3. Düzey, kenarları $\ell$ ve $2\sqrt{2mE}$ olan bir dikdörtgendir, dolayısıyla $I = \ell\sqrt{2mE}/\pi$'dir. O zaman $2\pi\,dI/dE = \ell\sqrt{2m/E}$'dir. Hız $\sqrt{2E/m}$, $2\ell$ uzunluğu için geçen süre ise $2\ell\sqrt{m/(2E)} = \ell\sqrt{2m/E}$'dir.
:::

::: answer chk:larn-examples
1. Etkiler $p_1, p_2$'dir ve $E = \frac12(I_1^2 + I_2^2)$'dir. Demek ki $\nu(I) = I$'dır ve determinant $1$'dir. Sistem dejenere değildir. İkisi birden $0$ olmayan bazı tam sayılar için $z_1p_1 + z_2p_2 = 0$ olan torlar rezonanslıdır.
2. @ex:larn-central gereğince çembersel bir yörünge için $dH$ ve $dM$ bağımlıdır. Kararlı bir çembersel yörünge için seviye kümesinin bileşeni bir çemberdir, boyutu 2 olan bir tor değildir.
3. Yörüngeler, merkezi alanın merkezi olan elipslerdir. $\theta$'nın bir turunda uzaklığın iki minimumu vardır. Demek ki $\theta$'nın bir radyal periyottaki büyümesi $\pi$'dir ve $\nu_\theta/\nu_r = \frac12$'dir.
:::

## Alıştırmalar

::: solution exr:larn-two-oscillators
$F_1 = \frac12(p_1^2 + (q^1)^2)$ ve $F_2 = \frac12(p_2^2 + 4(q^2)^2)$ farklı çiftlere bağlıdır, dolayısıyla $\{F_1, F_2\} = 0$'dır. Ayrıca $H = F_1 + F_2$'dir, dolayısıyla $\{F_i, H\} = 0$'dır. $dF_1 = 0$ tam olarak $q^1 = p_1 = 0$ için, $dF_2 = 0$ tam olarak $q^2 = p_2 = 0$ için geçerlidir. İkisinin de sıfır olmadığı yerde, farklı koordinatlar kullandıklarından, bağımsızdırlar. Demek ki sıfır ölçülü olan iki düzlemin birleşimi üzerinde bağımlıdırlar.

$f_1 > 0$, $f_2 = 0$ için seviye kümesi $p_1^2 + (q^1)^2 = 2f_1$, $q^2 = p_2 = 0$ çemberidir. Kompakt ve bağlantılıdır, ama regüler değildir ve boyutu $2$ değil, $1$'dir.
:::

::: solution exr:larn-oscillator-action
$H = E$ düzeyi, yarı eksenleri $\sqrt{2E/(m\nu^2)}$ ve $\sqrt{2mE}$ olan bir elipstir. Alanı $\pi \cdot 2E/\nu$'dür. Demek ki $I = E/\nu$ ve $T = 2\pi\,dI/dE = 2\pi/\nu$'dür.

$n$ osilatör için $F_i$, $i$'incisinin enerjisi olsun. Bütün $f_i > 0$ olan $F = f$ toru, böyle $n$ elipsin çarpımıdır. $\gamma_i$ eğrisi $i$'inci elipsi dolanır ve üzerinde $\sum_jp_j\,dq^j$ yalnızca $p_i\,dq^i$'dir. Demek ki $I_i = f_i/\nu_i$ ve $E(I) = \sum_i\nu_iI_i$'dir.
:::

::: solution exr:larn-closed-orbits
$\varphi(t) = (\varphi_1 + t, \varphi_2 + t/2)$'dir. Bu, $2\pi$ modülünde ancak ve ancak $t \in 2\pi\mathbb{Z}$ ve $t/2 \in 2\pi\mathbb{Z}$, yani $t \in 4\pi\mathbb{Z}$ ise $\varphi(0)$'dır. Periyot $4\pi$'dir. Bu sürede $\varphi_1$ iki kez, $\varphi_2$ bir kez dolanır.

$\varphi' = (\varphi_2, \varphi_1 - 2\varphi_2)$ alın. $A = \begin{pmatrix} 0 & 1 \\ 1 & -2 \end{pmatrix}$ matrisinin determinantı $-1$'dir ve $A\nu = (\frac12, 1 - 1) = (\frac12, 0)$'dır.
:::

::: solution exr:larn-central-involution
$M_z$'nin kısmi türevleri $\partial_{q^1} = p_2$, $\partial_{q^2} = -p_1$, $\partial_{p_1} = -q^2$, $\partial_{p_2} = q^1$'dir. $H$ için bunlar $\partial_{q^i} = U'(r)q^i/r$ ve $\partial_{p_i} = p_i/m$'dir. Demek ki
$$ \{M_z, H\} = p_2\frac{p_1}m - p_1\frac{p_2}m - \Bigl( -q^2\,\frac{U'q^1}r + q^1\,\frac{U'q^2}r \Bigr) = 0 . $$
:::

::: solution exr:larn-commuting
*1.* $x \in \mathcal{T}$'de $dF_j(X_{F_i}) = \pm\{F_j, F_i\} = 0$'dır, dolayısıyla @lem:larn-regular-component gereğince $X_{F_i}(x) \in \ker dF_x = T_x\mathcal{T}$'dir. $u \mapsto \omega(u, \cdot)$ dönüşümü bir izomorfizmadır ve $X_{F_i}$'yi $dF_i$'ye götürür. $dF_i$'ler bağımsızdır, dolayısıyla $n$ tane $X_{F_i}$ vektörü de bağımsızdır. $\dim T_x\mathcal{T} = n$ olduğundan bir tabandırlar.

*2.* @prop:cano-bracket-fields gereğince $[X_{F_i}, X_{F_j}] = -X_{\{F_i, F_j\}} = -X_0 = 0$'dır.

*3.* Alanlar, gömülü $\mathcal{T}$ altmanifoldu üzerinde pürüzsüz alanlara kısıtlanır. Parantezleri, $N$ üzerindeki parantezlerin kısıtlamalarıdır, dolayısıyla $0$'dır. Kompakt bir manifold üzerindeki pürüzsüz bir alan @thm:vff-compact-complete gereğince tamdır. Demek ki @thm:vff-commuting-flows, $\mathcal{T}$ üzerinde uygulanır ve akışlar değişmelidir.

*4.* 1\. maddedeki gibi $dF_j(X_H) = 0$'dır, dolayısıyla $X_H$, $\mathcal{T}$'ye teğettir. 1\. madde gereğince $\mathcal{T}$ üzerinde $a_i$ fonksiyonlarıyla $X_H = \sum_ia_iX_{F_i}$'dir. Bunlar haritalarda Cramer kuralı gereğince pürüzsüzdür. Yine $[X_{F_j}, X_H] = -X_{\{F_j, H\}} = 0$'dır. Parantezin çarpım kuralı gereğince
$$ 0 = [X_{F_j}, X_H] = \sum_i(X_{F_j}a_i)\,X_{F_i} + \sum_ia_i[X_{F_j}, X_{F_i}] = \sum_i(X_{F_j}a_i)\,X_{F_i} . $$
Demek ki bütün $i, j$'ler için $X_{F_j}a_i = 0$, yani $\mathcal{T}$ üzerinde $da_i = 0$'dır. $\mathcal{T}$ bağlantılı olduğundan $a_i$ sabittir.
:::

::: solution exr:larn-open-orbit
$x \in Y$ olsun ve $\mathcal{O}_x = \{g^\tau(x)\}$ onun yörüngesi olsun. $\Theta_x(\tau) = g^\tau(x)$ yörünge dönüşümü için $d\Theta_x(e_i) = X_i$'dir. Bunlar, boyutu $n = \dim Y$ olan bir uzayda $n$ bağımsız vektördür. Demek ki $d\Theta_x$ her $\tau$'da bir izomorfizmadır ve @thm:inverse-function gereğince $\Theta_x$ bir yerel difeomorfizmadır. Dolayısıyla bir açık dönüşümdür ve $\mathcal{O}_x$ açıktır. Bu adım $\dim Y = n$'yi kullanır.

İki yörünge ya eşit ya da ayrıktır. Demek ki $Y \setminus \mathcal{O}_x$ öteki yörüngelerin birleşimidir ve bu açıktır. Şimdi $Y$, ayrık $\mathcal{O}_x \ne \varnothing$ ve $Y \setminus \mathcal{O}_x$ açık kümelerinin birleşimidir. $Y$ bağlantılı olduğundan ikinci küme boştur.
:::

::: solution exr:larn-lagrangian
@prop:larn-commuting gereğince $T_x\mathcal{T}$'nin tabanı $X_{F_i}(x)$'tir ve $\omega(X_{F_i}, X_{F_j}) = \{F_i, F_j\} = 0$'dır. Demek ki $\omega_x$, $T_x\mathcal{T}$ üzerinde sıfırdır.

Bütün $w \in T_x\mathcal{T}$'ler için $\omega_x(u, w) = 0$ olsun. $w = X_{F_i}$ ile bütün $i$'ler için $dF_i(u) = \omega(X_{F_i}, u) = 0$ elde ederiz. Demek ki $u \in \ker dF_x = T_x\mathcal{T}$'dir.

$x$ regüler ve bütün $i$'ler için $\{G, F_i\} = 0$ olsun. O zaman bütün $i$'ler için $\omega_x(X_G, X_{F_i}) = 0$'dır. $X_{F_i}(x)$'lerin gerdiği uzay $\ker dF_x$'tir, çünkü ikisinin de boyutu $n$'dir ve $dF_j(X_{F_i}) = 0$'dır. İkinci adım gereğince $X_G(x)$ bu gergidedir, dolayısıyla $x$'te $X_G = \sum c_iX_{F_i}$'dir. Dolayısıyla $x$'te $dG = \sum c_i\,dF_i$'dir.
:::

::: solution exr:larn-period
*Birinci yol.* $F_1 = H$ alın; o zaman $f = E$'dir. $n = 1$ için $\Gamma(E) \subset \mathbb{R}$ kafesi, $g^\tau(x) = x$ olan $\tau$ zamanlarının kümesidir, dolayısıyla pozitif üreteci $T(E)$ periyodudur. $v = T$ olan $\gamma$ eğrisi hareketin yönünde katedilir. @eq:larn-action-derivative gereğince $dI/dE = T/(2\pi)$'dir.

*İkinci yol.* Etki-açı değişkenlerinde $\nu = E'(I)$ ile $\varphi' = \nu$'dür. Düzey üzerinde $dH \ne 0$ ve $H = E(I)$ olduğundan $\nu \ne 0$'dır. Açı, kapalı eğri üzerinde $2\pi$ modülünde bir koordinattır, dolayısıyla hareket ilk kez $\lvert\nu\rvert t = 2\pi$ olduğunda kapanır. $\gamma$ hareket boyunca yönlendirilmişse $\nu > 0$ ve $T = 2\pi/E'(I) = 2\pi\,dI/dE$'dir.
:::

::: solution exr:larn-separatrix
Ayırıcı eğrinin enerjisi, üst denge noktasının enerjisi olan $\nu^2$'dir. Demek ki $\frac12p^2 = \nu^2(1 + \cos q) = 2\nu^2\cos^2(q/2)$ ve $p = \pm2\nu\cos(q/2)$'dir. Alan şudur:
$$ 2\int_{-\pi}^\pi2\nu\cos\frac q2\,dq = 16\nu , $$
etki ise $8\nu/\pi \approx 2.546\,\nu$'dür. Ayırıcı eğrinin enerjisi dibin $2\nu^2$ yukarısındadır. Bu enerjili doğrusal osilatörün etkisi $2\nu^2/\nu = 2\nu$'dür. Sarkacınki daha büyüktür, çünkü aynı enerjili düzey eğrileri daha geniştir: $q \ne 0$ için $1 - \cos q < \frac12q^2$'dir.
:::

::: solution exr:larn-central-actions
@eq:larn-radial-action içindeki kökün içinde $2m(E + k/r) - (M^2 + 2mc)/r^2$ vardır. Bu, $M$ yerine $\tilde M = \sqrt{M^2 + 2mc}$ konmuş Kepler probleminin ifadesidir. Demek ki $-mk^2/(2\tilde M^2) < E < 0$ için @prop:larn-kepler-degenerate gereğince $I_r = k\sqrt{m/(-2E)} - \tilde M$'dir. $s(I_\theta) = \sqrt{I_\theta^2 + 2mc}$ ve $G = I_r + s(I_\theta)$ ile şunları elde ederiz:
$$ E(I_r, I_\theta) = -\frac{mk^2}{2G^2} , \qquad \nu_r = \frac{mk^2}{G^3} , \qquad \nu_\theta = \frac{mk^2}{G^3}\,s'(I_\theta) , \qquad \frac{\nu_\theta}{\nu_r} = \frac M{\sqrt{M^2 + 2mc}} . $$
$E = e(G)$ yazın. O zaman $\partial_r^2E = e''$, $\partial_r\partial_\theta E = e''s'$ ve $\partial_\theta^2E = e''s'^2 + e's''$'dir. Determinant $e''\,e'\,s''$'dir. Burada $e' = mk^2G^{-3} \ne 0$, $e'' = -3mk^2G^{-4} \ne 0$ ve $s'' = 2mc\,(I_\theta^2 + 2mc)^{-3/2}$'dir; sonuncusu $c \ne 0$ için $0$ değildir.
:::

::: solution exr:larn-discrete-second
$d$ olabildiğince büyük olduğundan $\Gamma$'nın her elemanı $u_1, \dots, u_d$'nin bir bileşimidir. Sınırlı bir küme $\Gamma$'nın yalnızca sonlu sayıda elemanını içerir. Demek ki her $j$ için betimlenen elemanların kümesi sonludur. $u_j$'yi içerir, dolayısıyla boş değildir ve $v_j$ vardır. $\delta_j \in (0, 1]$ onun $c_j$ katsayısı olsun. $v_1, \dots, v_d$'yi $u_1, \dots, u_d$ ile ifade eden matris, köşegen elemanları $\delta_j > 0$ olan üçgensel bir matristir. Demek ki $v_j$'ler bağımsızdır.

$j$ üzerinden tümevarımla, $\sum_{i \le j}c_iu_i$ biçimindeki her $\gamma \in \Gamma$'nın $v_1, \dots, v_j$'nin tam sayı katsayılı bir bileşimi olduğunu gösterelim. $j = 0$ için $\gamma = 0$'dır. $j \ge 1$ için, $u_j$'nin katsayısı $[0, \delta_j)$'ye gelecek biçimde, bir $m$ tam sayısıyla $mv_j$ katını çıkarın. Sonra, $u_1, \dots, u_{j - 1}$'in katsayıları $[0, 1)$'e gelecek biçimde, bunların tam sayı katlarını çıkarın. Sonuç $\Gamma$'dadır. $u_j$ katsayısı $\delta_j$'den küçüktür, dolayısıyla $v_j$'nin seçimi gereğince $0$'dır. Dolayısıyla $\gamma - mv_j$, $\sum_{i \le j - 1}c_iu_i$ biçimindedir ve tümevarım varsayımı uygulanır.
:::

::: solution exr:larn-tori-second
*Formlar kapalıdır.* Bir $\alpha$ $1$-formu ve alanlar için $d\alpha(X, Z) = X(\alpha(Z)) - Z(\alpha(X)) - \alpha([X, Z])$'dir. $\alpha^i$ ve $X_j, X_k$ için $\alpha^i(X_j)$ fonksiyonları sabittir ve $[X_j, X_k] = 0$'dır. Demek ki $d\alpha^i(X_j, X_k) = 0$'dır ve $X_j$'ler her teğet uzayını gerer.

*Eğriler.* $c \colon [0, 1] \to Y$, $c(0) = x_0$ olan parçalı pürüzsüz bir eğri olsun ve $\tau(s) \in \mathbb{R}^n$'nin bileşenleri $\int_0^s\alpha^i(c'(r))\,dr$ olsun. O zaman $c' = \sum_i\tau_i'X_i(c)$'dir. @eq:larn-orbit-map gereğince $g^{\tau(s)}(x_0)$ eğrisi aynı diferansiyel denklemi aynı başlangıçla sağlar. Teklik gereğince $c(s) = g^{\tau(s)}(x_0)$'dır. Özel olarak $c(1) = \Theta(\tau(1))$'dir.

*Dönüşüm.* $x \in Y$ için $x_0$'dan $x$'e bir $c$ eğrisi seçin. $Y$ bağlantılı olduğundan böyle bir eğri vardır. Bu, $\Theta$'nın örten olduğunu da gösterir. Başka bir eğri $\tilde\tau(1)$ veriyorsa $\Theta(\tau(1)) = x = \Theta(\tilde\tau(1))$'dir, dolayısıyla $\tau(1) - \tilde\tau(1) \in \Gamma$'dır. Demek ki $\Gamma$ modülünde $\Upsilon(x) = \tau(1)$ iyi tanımlıdır ve $\Theta(\Upsilon(x)) = x$'tir. Tersine, $s \mapsto g^{s\sigma}(x_0)$ eğrisi için $\alpha^i(c') = \sigma_i$'dir, dolayısıyla $\Gamma$ modülünde $\Upsilon(\Theta(\sigma)) = \sigma$'dır. Demek ki $\Upsilon$, $\Theta$'ya ait $\mathbb{R}^n/\Gamma \to Y$ dönüşümünün tersidir.

*Pürüzsüzlük.* Bir noktanın yakınında kapalı $\alpha^i$ formları pürüzsüz fonksiyonların diferansiyelleridir. Demek ki bu noktanın yakınında $\Upsilon$, bağımsız $\alpha^1, \dots, \alpha^n$ diferansiyelleri olan pürüzsüz fonksiyonlarla verilir. @lem:larn-stabilizer-discrete ve @prop:larn-discrete-subgroups gereğince $\Gamma$'nın, $\mathbb{R}^n$'nin bir tabanına tamamlanan bir tabanı, $\mathbb{R}^n/\Gamma$'yı $T^d \times \mathbb{R}^{n - d}$ ile özdeşleştirir. $\Upsilon$ dönüşümü birebir örtendir ve bir yerel difeomorfizmadır, dolayısıyla bir difeomorfizmadır.
:::

::: solution exr:larn-two-degrees
Kompakt $\mathcal{T}$ yüzeyi üzerinde $\mathbb{R}^2$'nin $g^\tau$ etkisi, örten $\Theta$ yerel difeomorfizması ve kapalı ayrık $\Gamma$ grubu vardır (@prop:larn-action, @lem:larn-open-orbit, @lem:larn-stabilizer-discrete). $\Gamma \ne \{0\}$'dır, çünkü aksi hâlde $\Theta$, $\mathbb{R}^2$'nin kompakt bir uzay üzerine bir homeomorfizması olurdu. Sınırlı bir küme $\Gamma$'nın yalnızca sonlu sayıda elemanını içerir, dolayısıyla $\Gamma$'da en kısa bir $v \ne 0$ vardır. O zaman $0 < s < 1$ için $sv \notin \Gamma$'dır, dolayısıyla $C$, $0 \le s < 1$ için bir kez katedilen kapalı bir eğridir. $sv \in \Gamma$ ise $s$ bir tam sayıdır.

*İlk dönüş.* $R$, $g^{rw}(x_0) \in C$ olan $r > 0$'ların kümesi olsun. $R$'nin boş olduğunu varsayın. O zaman $\Theta(sv + rw)$, $r$'yi ve $1$ modülünde $s$'yi belirler: böyle iki nokta aynıysa $r$'nin iki değerinin farkı $R$'dedir ya da $0$'dır. Demek ki $\mathcal{T}$, kompakt olmayan $S^1 \times \mathbb{R}$'ye homeomorf olurdu. Demek ki $R$ boş değildir. En küçük bir $r_1$ elemanı vardır. Gerçekten de $C$ kompakttır, dolayısıyla $R$'nin elemanlarının limitleri koşulu sağlar. Küçük $r > 0$'lar $R$'de değildir: $\lvert s\rvert \le \frac12$ ile $g^{rw}(x_0) = g^{sv}(x_0)$ ise $rw - sv \in \Gamma \setminus \{0\}$'dır. $r \to 0$ için bu elemanlar sınırlıdır, dolayısıyla yalnızca sonlu sayıdadır. Ama $w$'nin $r$ katsayısı sonsuz sayıda değer alırdı.

*Tor.* Bir $c$ için $g^{r_1w}(x_0) = g^{-cv}(x_0)$'dır, dolayısıyla $u = r_1w + cv$, $\Gamma$'dadır. Şu alınsın:
$$ \Psi(\varphi_1, \varphi_2) = \Theta\Bigl( \frac{\varphi_1}{2\pi}v + \frac{\varphi_2}{2\pi}u \Bigr) . $$
İki açıda da periyodu $2\pi$'dir, örtendir ve bir yerel difeomorfizmadır. $sv + ru \in \Gamma$ olsun. $u$'nun bir katını çıkardıktan sonra $0 \le r < 1$ olur. O zaman $g^{rr_1w}(x_0) = g^{-(s + rc)v}(x_0) \in C$ ve $rr_1 < r_1$'dir, dolayısıyla $r = 0$'dır. O zaman $sv \in \Gamma$'dır ve $s$ bir tam sayıdır. Demek ki $\Psi$, $T^2$ üzerinde birebirdir ve $T^2$'den $\mathcal{T}$'ye bir difeomorfizmadır.

*Hareket.* @prop:larn-commuting gereğince sabitlerle $X_H = a_1X_{F_1} + a_2X_{F_2}$'dir. Hareket $g^{ta}(x)$'tir. $a = \frac{\nu_1}{2\pi}v + \frac{\nu_2}{2\pi}u$ ile bu, $\varphi(t) = \varphi(0) + t\nu$'dür.
:::

::: solution exr:larn-action-angle-one
$\mathcal{T}$, $H = E_0$'ın kompakt regüler bileşeni, yani kapalı bir eğri olsun ve $T_0$ onun periyodu olsun. Üzerindeki hareket periyodiktir, çünkü sıfırı olmayan bir alanı olan kompakt bağlantılı bir eğri bir kapalı yörüngedir. Bu, $n = 1$ için, @prop:larn-discrete-subgroups ile birlikte @lem:larn-open-orbit lemmasıdır. $x_0 \in \mathcal{T}$'yi ve $H(\sigma(E)) = E$ ile $\sigma(E_0) = x_0$ olan pürüzsüz bir $\sigma$'yı seçin (@thm:sie-submersion-sections). $G(t, E) = \Phi_t(\sigma(E))$ olsun. $[-T_0, 2T_0] \times \{E_0\}$'ın yakınında tanımlı ve pürüzsüzdür. $H$ akış boyunca sabit olduğundan $dH(\partial_t) = 0$ ve $dH(\partial_E) = 1$'dir. Demek ki
$$ (G^*\omega)(\partial_t, \partial_E) = \omega(X_H, dG(\partial_E)) = dH(dG(\partial_E)) = 1 , $$
yani $G^*\omega = dt \wedge dE$'dir. Demek ki $G$ bir yerel difeomorfizmadır.

*Periyot.* $G(T_0, E_0) = \sigma(E_0)$'dır. $(T_0, E_0)$'ın yakınında $G$ dönüşümünün pürüzsüz bir tersi vardır ve bunun $\sigma(E)$'deki değeri, pürüzsüz bir $T$ fonksiyonuyla $(T(E), E)$'dir. Demek ki $\sigma(E)$'nin yörüngesi $T(E)$ süresinden sonra kapanır. $E_0$'a yakın $E$'ler için bu en küçük periyottur. Aksi hâlde periyotları $T_k \le \frac12T(E_k)$ olan $E_k \to E_0$ vardır. Bir alt dizinin limiti, $0 \le s \le \frac12T_0$ ve $G(s, E_0) = \sigma(E_0)$ olan bir $s$ zamanıdır, dolayısıyla $s = 0$'dır. Ama $G$, $(0, E_0)$'ın yakınında birebirdir; bu bir çelişkidir.

*Değişkenler.* Şunları koyun:
$$ I(E) = \frac1{2\pi}\int_{E_0}^ET(s)\,ds + \text{sabit} , \qquad \varphi = \frac{2\pi t}{T(E)} . $$
O zaman $d\varphi \wedge dI = \bigl( \frac{2\pi}T\,dt + (\dots)\,dE \bigr) \wedge \frac T{2\pi}\,dE = dt \wedge dE = \omega$'dır. $(t, E)$ ve $(t + T(E), E)$ noktalarının görüntüsü aynıdır, dolayısıyla $\varphi$, $2\pi$ modülünde bir açıdır. $(\varphi, I)$'dan faz düzlemine giden dönüşüm $S^1 \times D$ üzerinde birebirdir, çünkü $T(E)$ en küçük periyottur ve $E$, $H$'nin değeridir. Bir yerel difeomorfizmadır, dolayısıyla $\mathcal{T}$'yi içeren bir açık küme üzerine bir difeomorfizmadır. $E$ yalnızca $I$'ya bağlı ve $dI/dE = T/(2\pi) > 0$ olduğundan $\varphi' = 2\pi/T = dE/dI$ ve $I' = 0$'dır. $\omega = -d\lambda$ ise $I$, bir sabit farkıyla, $\frac1{2\pi}\oint\lambda$'dır. Gerçekten de Stokes teoremi gereğince $\oint\lambda$'nın iki düzey üzerindeki farkı, $dt \wedge dE$'nin bunlar arasındaki integralidir; bu da $\int T\,dE$'dir.
:::

::: solution exr:larn-top
Burada $I_1$ ve $I_3$ etkiler değil, @def:rigb-heavy-top tanımındaki asal momentlerdir.

$0 < \theta < \pi$ için $(\varphi, \theta, \psi)$ Euler açıları $SO(3)$'ün koordinatlarıdır ve @eq:rigb-top-integrals gereğince $p_\varphi = M_z$, $p_\psi = M_3$'tür. @eq:rigb-top-energy gereğince
$$ H = \frac{p_\theta^2}{2I_1} + \frac{(p_\varphi - p_\psi\cos\theta)^2}{2I_1\sin^2\theta} + mgl\cos\theta + \frac{p_\psi^2}{2I_3} . $$
$H$'de $\varphi$ de $\psi$ de bulunmaz. Demek ki orada $\{p_\varphi, H\} = \{p_\psi, H\} = \{p_\varphi, p_\psi\} = 0$'dır. $H$, $M_3$ ve $M_z$ fonksiyonları $T^*SO(3)$'ün tamamı üzerinde pürüzsüzdür; parantezleri de öyle. $0 < \theta < \pi$ olan küme yoğundur, dolayısıyla süreklilik gereğince parantezler her yerde sıfırdır.

$\theta \in \{0, \pi\}$ olan dönmelerin kümesi, boyutu 3 olan $SO(3)$ manifoldunda iki çemberin birleşimidir. $T^*SO(3)$'teki ters görüntüsü sıfır ölçülüdür. Başka yerlerde $dH$, $dp_\varphi$, $dp_\psi$ ancak $\partial H/\partial p_\theta = p_\theta/I_1 = 0$ ise bağımlı olabilir. Bu küme de sıfır ölçülüdür. Demek ki topaç, Liouville anlamında integrallenebilir bir sistemdir. Daha kesin olarak, $0 < \theta < \pi$ olan bağımlı noktalarda $p_\theta = 0$ ve $\partial H/\partial\theta = 0$'dır. Bunlar düzgün presesyonlardır.

Uyuyan bir durumda eksen düşeydir ve açısal momentum $M_3\mathbf{e}_3$'tür. $M_z$'nin akışı cismi ve açısal momentumunu uzayın düşey ekseni etrafında, $M_3$'ün akışı ise cismi kendi ekseni etrafında döndürür. Uyuyan bir durumda ikisi aynı şeyi yapar: cismi düşey etrafında $s$ açısı kadar döndürürler ve açısal momentum uzayda aynı vektör olarak kalır. Demek ki orada $X_{M_z} = X_{M_3}$ ve $dM_z = dM_3$'tür.
:::

::: solution exr:larn-delaunay
$\omega$'nın verilen biçimi, $\varphi = (\ell, g, h)$ ve $I = (\Lambda, M, M_3)$ ile @eq:larn-canonical biçimidir ve $H$ yalnızca $I$'ya bağlıdır. Kanonik koordinatlardaki momentumların parantezleri sıfır olduğundan $\Lambda, M, M_3$ fonksiyonları involüsyondadır. Bağımsızdırlar. Verilen açık kümedeki seviye kümeleri kompakt ve bağlantılı $T^3$ torlarıdır. Demek ki bunlar, torların her birinin yakınında etki-açı değişkenleridir.

Frekans dönüşümü $\nu = (mk^2/\Lambda^3, 0, 0)$'dır. Birinci bileşeni $0$ değildir. Demek ki $\langle z, \nu\rangle = 0$ tam olarak $z_1 = 0$ için geçerlidir ve bütün torlar rezonanslıdır. Her yörünge, $\ell$'nin değiştiği, $g$ ve $h$'nin sabit olduğu çemberdir. Kapalıdır, dolayısıyla en küçük kapalı küme kendisidir. $\partial\nu_i/\partial I_j$ matrisinin $0$ olmayan yalnızca bir elemanı vardır, dolayısıyla sistem dejeneredir.

$\lambda = \sum p_i\,dq^i$ olsun. O zaman $\eta = \lambda - \Lambda\,d\ell - M\,dg - M_3\,dh$ kapalıdır, çünkü $d\lambda = -\omega$'dır. $(\Lambda, M, M_3)$'ün değerlerinin kümesi bağlantılıdır ve torların ikisi üzerindeki $\gamma_j$ eğrileri homotoptur. Demek ki @thm:drc-homotopy-invariance gereğince $\oint_{\gamma_j}\eta$ bütün torlar için aynı sabittir. Dolayısıyla $\frac1{2\pi}\oint_{\gamma_1}\lambda = \Lambda + \text{sabit}$'tir; $M$ ve $M_3$ için de aynı yolla.
:::

::: solution exr:larn-liouville-note
*(a)* @thm:implicit-function gereğince $F(q, p) = a$ denklemlerinin noktanın yakınında pürüzsüz bir $p = w(q, a)$ çözümü vardır. Sabit tutulan $a$ için $q \mapsto (q, w(q, a))$ grafiği, bir $M_a$ seviye kümesinin açık bir parçasıdır. Bütün noktaları regülerdir. @prop:larn-lagrangian gereğince $\omega$ onun üzerinde sıfırdır. Demek ki $d\lambda = -\omega$'nın grafiğe geri çekmesi olan $d(\sum w_i\,dq^i)$, $0$'dır. $q$'nun bir yuvarı üzerinde kapalı form, @thm:drc-poincare-lemma gereğince tamdır. Sabit tutulan bir $q_0$ noktasından çıkan doğru parçaları boyunca integral, @lem:li-differentiate-under gereğince $(q, a)$'ya göre pürüzsüz bir fonksiyon verir.

*(b)* Demek ki, $a$'nın bir fonksiyonu eklenmek üzere, $S(t, q, a) = \int_{q_0}^q\sum w_i\,dq^i - E(a)t$'dir. $F = a$ olan bir hareket boyunca $p = w(q(t), a)$ ve $(q^i)' = \partial H/\partial p_i$'dir. $\partial S/\partial a_j$'nin onun boyunca türevi şudur:
$$ \frac d{dt}\frac{\partial S}{\partial a_j} = \sum_i\frac{\partial w_i}{\partial a_j}\,\frac{\partial H}{\partial p_i} - \frac{\partial E}{\partial a_j} . $$
$H(q, w(q, a)) = E(a)$'nın $a_j$'ye göre türevini alın. Bu, $\sum_i\frac{\partial H}{\partial p_i}\frac{\partial w_i}{\partial a_j} = \frac{\partial E}{\partial a_j}$ verir. Demek ki türev $0$'dır.

*(c)* $\partial S/\partial a_j$'nin $q^i$'ye göre türevi $\partial w_i/\partial a_j$'dir. $(\partial w_i/\partial a_j)$ matrisi $(\partial F_i/\partial p_j)$'nin tersidir, dolayısıyla determinantı $0$ değildir. @thm:implicit-function gereğince $\partial S/\partial a_j(t, q, a) = b_j$ denklemleri, noktanın yakınında $q$'yu $t$'nin pürüzsüz bir fonksiyonu olarak belirler. $p = w(q, a)$ ile birlikte bu, $a$ ve $b$'den oluşan $2n$ sabitle, genel çözümdür.
:::

::: solution exr:larn-ellipsoid
*(a)* Kuvvet $\mathcal{E}$'ye normaldir ve $x$'teki normal $Bx$'tir. Demek ki bir $\mu$ fonksiyonuyla $x'' = -\mu Bx$'tir. $\langle Bx, x\rangle = 1$'in iki kez türevini alın: $\langle Bx, x'\rangle = 0$ ve $\langle Bx', x'\rangle + \langle Bx, x''\rangle = 0$. $P = \langle Bx', x'\rangle$ ve $R = \langle Bx, Bx\rangle > 0$ olsun. O zaman $P = \mu R$ ve $\mu = P/R$'dir.

*(b)* $P' = 2\langle Bx', x''\rangle = -2\mu\langle Bx', Bx\rangle$ ve $R' = 2\langle Bx, Bx'\rangle$'dür. Demek ki $P' = -\mu R' = -PR'/R$ ve $(PR)' = P'R + PR' = 0$'dır. Dolayısıyla $J = PR$ sabittir.

*(c)* Burada $n = 2$'dir. Metrik, $T^*\mathcal{E}$'yi $(x, x')$ çiftlerinin kümesiyle özdeşleştirir ve $H = \frac12\lvert x'\rvert^2$'dir. (b) gereğince $\{J, H\} = 0$'dır. Demek ki $H$ ve $J$ involüsyondadır ve bağımlı oldukları kümenin sıfır ölçülü olması gerekir.

$x$'i sabit tutun ve $x' \in T_x\mathcal{E}$'yi değiştirin. $dH$ ve $dJ$, $(x, x')$'de bağımlıysa $\lvert x'\rvert^2$ ve $\langle Bx', x'\rangle$ kuadratik formlarının $T_x\mathcal{E}$ düzlemi üzerindeki türevleri $x'$'de bağımlıdır. $B$'nin bu düzleme kısıtlaması metriğin bir katı değilse bu, yalnızca iki asal eksen üzerindeki $x'$'ler için olur. Bunlar düzlemdeki iki doğrudur.

Bir katı olduğunu, yani $y \perp Bx$ için $\langle By, y\rangle = c\lvert y\rvert^2$ olduğunu varsayın. O zaman $\mathbb{R}^3$ üzerindeki $\langle(B - c)y, y\rangle$ formu bir düzlem üzerinde sıfırdır. Demek ki iki doğrusal formun çarpımıdır. Böyle bir çarpımın matrisi tekildir ve iki pozitif ya da iki negatif özdeğeri yoktur. Demek ki $c$ ortadaki özdeğer olan $1/a_2$'dir. $(\frac1{a_1} - c)y_1^2 - (c - \frac1{a_3})y_3^2$ formu tam olarak iki düzlem üzerinde sıfırdır. Demek ki $Bx$'in yönü, işaret farkıyla, iki yönden biridir ve böyle dört $x$ noktası vardır.

Demek ki bağımlı noktalar bu dört noktanın üzerinde ya da öteki her teğet düzlemdeki iki doğru üzerindedir. Bu küme Fubini teoremi gereğince sıfır ölçülüdür. Sistem integrallenebilirdir. $\mathcal{E}$ kompakt ve $\lvert x'\rvert$ sabit olduğundan $H = E > 0$ olan seviye kümeleri kompakttır. Demek ki her regüler bileşen bir $T^2$ torudur ve üzerindeki jeodezik akış yarı periyodiktir.
:::

::: solution exr:larn-compute-period
Ortalamaların üç adımı $K = 1.854075$ ve $T = 4K = 7.416299$ verir. @ex:larn-pendulum örneğinin tablosu adımları gösterir. $64$ düğümle, $E = 0$'da $2\pi\,dI/dE$'nin $4K$'den farkı $h = 10^{-2}$ için yaklaşık $3.1 \cdot 10^{-5}$, $h = 10^{-3}$ için $3.1 \cdot 10^{-7}$ ve $h = 10^{-4}$ için $3.1 \cdot 10^{-9}$'dur. Demek ki hata $h^2$ gibi davranır. Çok daha küçük $h$ için $10^{-16}/h$ büyüklüğündeki yuvarlama hataları görünür hâle gelir. Adımı `actionangle` paketinin `PeriodFromAction` fonksiyonu yapar ve testi değerleri kontrol eder.
:::

::: solution exr:larn-lean
Mathlib'de şu seçenek vardır: $\mathbb{R}$'nin bir alt grubu yoğundur ya da devirlidir. Varsayım ikinci durumu dışarıda bırakır.

```lean
example (G : AddSubgroup ℝ) (h : ¬ IsAddCyclic G) : Dense (G : Set ℝ) := by
  exact G.dense_or_isCyclic.resolve_right h
```
:::
