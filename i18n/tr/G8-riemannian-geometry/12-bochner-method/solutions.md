---
title: "Çözümler"
source: content/G8-riemannian-geometry/12-bochner-method/solutions.md
source_hash: "cc0027da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:boch-opening
1. $x^2 \, dy$ için: $\delta\omega = -\partial_y(x^2) = 0$ ve $\Delta_H\omega = -2 \, dy$. $x^2 \, dx$ için: $\delta\omega = -2x$ ve $\Delta_H\omega = -2 \, dx$. İkisi de, $\Delta_H$'nin katsayılar üzerinde $-\Delta$ olarak etki ettiği kuralından da çıkar.
2. $dx \wedge dy$ ve $dy \wedge dz$ ortonormal olduğundan $\sqrt2$'dir.
3. İspat $\int_M \operatorname{div} X \, dV_g = 0$'ı gerektirir. $\mathbb{R}$ üzerinde, $0$'dan $1$'e giden bir $f$ fonksiyonuyla $\alpha = f$ ve $\beta = dx$ alın. O zaman $(df, dx) = 1$'dir, ama $\delta \, dx = 0$'dır.
:::

::: answer chk:boch-harmonic
1. $1$ boyutunda her form kapalıdır. Bir $u \, dx$ formu, birim alan üzerindeki $\frac{u}{a}$ değeri sabitse kokapalıdır. Demek ki $\omega = \frac{a \, dx}{\int_0^1 a(s) \, ds}$'dir ve bunun integrali $1$'dir.
2. Evet, çünkü $d$, $\nabla$ ve ortonormal çatılar $d$'ye, $\nabla$'ya ve ortonormal çatılara gider. İkinci durumda $\varphi$ birim dönüşüme homotoptur, dolayısıyla $\varphi^*\omega$ ve $\omega$ aynı sınıftadır. @prop:boch-shortest gereğince $\varphi^*\omega = \omega$'dır.
3. $\sigma^*\tilde{\omega} = \tilde{\omega}$ için: iki form da harmoniktir ve aynı sınıftadır.
:::

::: answer chk:boch-weitzenbock
1. $\nabla f = x$ ve $\operatorname{Hess} f = g$'dir. Sol taraf $\frac12 \Delta |x|^2 = n$'dir. Sağda $|g|^2 = n$'dir, $\Delta f = n$ sabittir ve $\operatorname{Ric} = 0$'dır.
2. $\operatorname{Ric} = -g$'dir, dolayısıyla $\Delta_H\omega = \nabla^*\nabla\omega - \omega$'dır. Harmonik bir form için $\nabla^*\nabla\omega = \omega$'dır, dolayısıyla $\omega = 0$ dışında paralel değildir.
3. @eq:boch-formula içinde sol taraf $0$'dır. Demek ki $0 = |\nabla\omega|^2 + \operatorname{Ric}(\omega^\sharp, \omega^\sharp)$'tır ve iki terim de $0$'dır. Burada $M$ kompakt olmak zorunda değildir.
:::

::: answer chk:boch-bochner
1. Hayır. $b_1(T^3) = 3 = n$'dir, dolayısıyla @thm:boch-bochner teoreminin 3\. maddesi gereğince metrik düzdür.
2. Hayır. Boyutu $3$ olan, $\operatorname{Ric} \ge 0$ olan kompakt, bağlantılı ve yönlendirilebilir bir $M$ için $b_1$ sayısı $0$, $1$ ya da $3$'tür.
3. $\frac12 \Delta|\omega|^2$'nin integrali $0$ değildir, var olmak zorunda da değildir. Örneğin $x \, dy + y \, dx = d(xy)$ harmoniktir ve paralel değildir.
:::

::: answer chk:boch-killing
1. @thm:boch-killing gereğince $X$ paraleldir, dolayısıyla sabit $|X| \ne 0$ uzunluğu vardır ve sıfırı yoktur.
2. $\frac12 \Delta|X|^2$'nin integrali, çünkü $\mathbb{H}^n$ kompakt değildir. Kompakt bir bölüm uzayı üzerinde $|X|^2$ fonksiyonunun bir maksimumu olurdu.
3. Hayır. Böyle bir etkinin akışı, bir $X \ne 0$ Killing alanının akışıdır. $X_p = 0$ ise @prop:boch-killing-number gereğince $(\nabla X)_p \ne 0$'dır. Bir düzlemin $0$ olmayan çarpık simetrik bir dönüşümü tersinirdir ve determinantı pozitiftir. Demek ki $p$, indeksi $1$ olan yalıtılmış bir sıfırdır. İndekslerin toplamı $\ge 0$'dır, ama $\chi(\Sigma_2) = -2$'dir.
:::

::: answer chk:boch-eigenvalue
1. @eq:boch-lichnerowicz içinde $n - 1$'e böleriz. $n = 1$ için eşitsizlik $0 \ge 0$ der. $R$ yarıçaplı çember için $\operatorname{Ric} = 0$ ve $\lambda_1 = 1/R^2$'dir ve bu, herhangi bir pozitif sayı olabilir.
2. @lem:boch-spectrum gereğince iki çarpanın fonksiyonlarının çarpımları yeter. Özdeğerler $\frac{m^2}{R^2} + l(l+1)$'dir, dolayısıyla $\lambda_1 = \min(\frac{1}{R^2}, 2)$'dir ve bu, $R \to \infty$ için $0$'a gider. Ricci eğriliği çember yönünde $0$'dır, dolayısıyla hiçbir $k > 0$ alınamaz.
3. $a \in \mathbb{R}^{n+1}$ olmak üzere $f(x) = \langle a, x \rangle$ fonksiyonları. Gerçekten $f$, bir $p$ noktasından çıkan her jeodezik boyunca $u'' = -u$'yu sağlar. Demek ki $f$'yi $f(p)$ ve $df_p$ belirler ve çözümlerin uzayının boyutu en çok $n + 1$'dir.
:::

::: answer chk:boch-forms
1. $0$'dır. Çarpık simetrik bir $\Xi$ dönüşümünün izi $0$'dır, dolayısıyla her $\omega$ $n$-formu için $\Xi\omega = 0$'dır.
2. Birinci çarpanın $e_1, e_2$ ve ikincisinin $e_3, e_4$ birim vektörleri için $\hat{R}$, $e_1 \wedge e_2$ ve $e_3 \wedge e_4$ üzerinde $1$, onların ortogonal tümleyeni üzerinde $0$'dır. Demek ki $\hat{R} \ge 0$'dır ve harmonik bir form paraleldir ve $(e_1 \wedge e_2)\omega = (e_3 \wedge e_4)\omega = 0$'ı sağlar. Bu özelliği yalnızca $a \, e^1 \wedge e^2 + b \, e^3 \wedge e^4$ taşır. Demek ki harmonik $2$-formlar, çarpanların $\omega_1, \omega_2$ alan formları ve $a, b$ sabitleriyle $a \, \omega_1 + b \, \omega_2$'dir. Boyut $2$, sınır ise $\binom42 = 6$'dır.
3. Hayır. Çemberin $d\theta$ formu kapalıdır ve tam değildir, dolayısıyla $b_1 \ne 0$'dır.
:::

::: answer chk:boch-computing
1. $u' = -\frac{\sinh t}{\cosh^2 t}$ ve $u'' = \frac{1}{\cosh t} - \frac{2}{\cosh^3 t} = \big( 1 - \frac{2}{\cosh^2 t} \big) u$'dur. Bu, $m = 1$ ve $\lambda = 2$ için $(m^2 - \lambda A^2) u$'dur.
2. $u = \tanh t$, yani $z$ yüksekliği. İkinci türevi $-\frac{2 \tanh t}{\cosh^2 t} = -2A^2u$'dur.
3. Yalnızca $a = b = 0$ için. $\omega_0 + df$'nin kapalı bir yatay doğru üzerindeki integrali $a$, düşey bir doğru üzerindeki integrali $b$'dir.
:::

## Alıştırmalar

::: solution exr:boch-divergence
@eq:boch-codifferential ve @eq:boch-nabla-form gereğince $\delta\omega = -\sum_i (\nabla_{e_i}\omega)(e_i)$'dir. $\nabla g = 0$ olduğundan $(\nabla_Y \omega)(Z) = \langle \nabla_Y X, Z \rangle$'dir. Demek ki $\delta\omega = -\sum_i \langle \nabla_{e_i} X, e_i \rangle = -\operatorname{div} X$'tir. Bir haritada $X^i = \sum_j g^{ij}\omega_j$'dir ve @prop:lcc-divergence gereğince
$$ \delta\omega = -\frac{1}{\sqrt{\det g}} \sum_{i,j} \partial_i \big( \sqrt{\det g} \; g^{ij} \omega_j \big) . $$
:::

::: solution exr:boch-circle-sphere
Ricci eğriliği çember yönünde $0$, küre üzerinde $1$'dir ve karışık terimler $0$'dır. Demek ki $\operatorname{Ric} \ge 0$'dır. @thm:boch-bochner ispatı gereğince harmonik bir $\omega$ $1$-formu paraleldir ve $\operatorname{Ric}(\omega^\sharp, \omega^\sharp) = 0$'dır. Demek ki $\omega^\sharp$ her noktada çembere teğettir ve $\omega = c \, d\theta$'dır. Uzunluğu sabittir, dolayısıyla $c$ sabittir. Tersine $d\theta$ paraleldir, dolayısıyla harmoniktir. Harmonik $1$-formlar, $c \in \mathbb{R}$ olmak üzere $c \, d\theta$ formlarıdır.
:::

::: solution exr:boch-sphere-radius
$K = \frac{1}{r^2}$'dir, dolayısıyla $\operatorname{Ric} = \frac{n-1}{r^2} g$ ve $k = \frac{1}{r^2}$'dir. Sınır $\frac{n}{r^2}$'dir. Metrik $r^2$ ile çarpılırsa $\Delta$, $r^{-2}$ ile çarpılır. Demek ki @ex:boch-sphere-spectrum gereğince $\lambda_1 = \frac{n}{r^2}$'dir ve sınıra ulaşılır.
:::

::: solution exr:boch-flat-killing
Burada $\operatorname{Ric} = 0$'dır. @thm:boch-killing gereğince her Killing alanı paraleldir, dolayısıyla $\mathbb{R}^n$'ye yükseltmesi sabittir. Tersine her sabit alan simide iner ve paraleldir, dolayısıyla bir Killing alanıdır. Demek ki uzayın boyutu $n$'dir. Bu, yalnızca $n = 1$ için $\frac12 n(n+1)$'dir.
:::

::: solution exr:boch-star
$k$-formlar üzerinde $\star\star = (-1)^{k(n-k)}$'dir. @eq:boch-star formülüne $\star$'ı uygulayın. $d\star\omega$ formunun derecesi $n - k + 1$'dir, dolayısıyla
$$ \star\delta\omega = (-1)^{n(k+1)+1+(n-k+1)(k-1)} \, d\star\omega = (-1)^k \, d\star\omega . $$
Gerçekten $(n-k+1)(k-1) = n(k-1) - (k-1)^2$'dir ve üs, paritesi $k$'ninki olan $2nk + 1 - (k-1)^2$'dir. @eq:boch-star içinde $\omega$'nın yerine $\star\omega$ koyun. Derece $n - k$'dir ve
$$ \delta\star\omega = (-1)^{n(n-k+1)+1+k(n-k)} \star d\omega = (-1)^{k+1} \star d\omega . $$
Burada üs $n(n+1) + 1 - k^2$'dir. $\delta\omega$'nın derecesi $k - 1$ olduğundan iki kuralla $\star \, d\delta\omega = (-1)^{k} \, \delta\star\delta\omega = \delta d\star\omega$'dır. Aynı biçimde $\star \, \delta d\omega = (-1)^{k+1} \, d \star d\omega = d\delta\star\omega$'dır. Toplam $\star\Delta_H = \Delta_H\star$'dır.

Demek ki $\star$, $\mathcal{H}^k(M)$'den $\mathcal{H}^{n-k}(M)$ üzerine bir izomorfizmadır. Kompakt $M$ için iki boyut eşittir ve @thm:boch-hodge gereğince $b_k = b_{n-k}$'dir.
:::

::: solution exr:boch-product-tori
$S$'nin düz koordinatları $x^i$, $T$'ninkiler $y^j$ olsun. $S \times T$ çarpımı, koordinatları $(x, y)$ olan bir düz simittir. @ex:boch-torus gereğince harmonik $k$-formlar, $|I| + |J| = k$ olan $dx^I \wedge dy^J$ formlarının sabit katsayılı toplamlarıdır. $dx^I$ formu $S$ üzerinde, $dy^J$ ise $T$ üzerinde harmoniktir. Bu formları sayarsak şunu elde ederiz:
$$ b_k(S \times T) = \sum_{i=0}^{k} b_i(S) \, b_{k-i}(T) . $$
:::

::: solution exr:boch-normal
$f_i = \partial_i f$ vb. yazın ve $p$'de hesaplayın. $p$'de $\partial_l g^{ij} = 0$ olduğundan her $h$ fonksiyonu için orada $\Delta h = \sum_l \partial_l^2 h$'dir. Demek ki
$$ \tfrac12 \Delta |\nabla f|^2 = \tfrac12 \sum_l \partial_l^2 \Big( \sum_{i,m} g^{im} f_i f_m \Big) = \sum_{i,l} f_{il}^2 + \sum_{i,l} f_i f_{ill} + \tfrac12 \sum_{i,m,l} (\partial_l^2 g^{im}) f_i f_m . $$
Birinci toplam $|\operatorname{Hess} f|^2$'dir. $\Delta f = \sum g^{lm} \big( f_{lm} - \sum_k \Gamma^k_{lm} f_k \big)$'den $\partial_i \Delta f = \sum_l f_{lli} - \sum_{l,m} (\partial_i \Gamma^m_{ll}) f_m$ elde ederiz. Demek ki
$$ \tfrac12 \Delta |\nabla f|^2 = |\operatorname{Hess} f|^2 + \langle \nabla f, \nabla \Delta f \rangle + \sum_{i,m} f_i f_m \sum_l \Big( \tfrac12 \partial_l^2 g^{im} + \partial_i \Gamma^m_{ll} \Big) . $$
$p$'de $\partial_l^2 g^{im} = -\partial_l^2 g_{im}$ ve $\partial_i \Gamma^m_{ll} = \partial_i\partial_l g_{lm} - \frac12 \partial_i\partial_m g_{ll}$'dir. Son parantez ile, onun $i$ ve $m$'nin yerleri değiştirilmiş hâlinin ortalamasını alın. Bu ortalama şudur:
$$ -\tfrac12 \sum_l \big( \partial_l^2 g_{im} + \partial_i\partial_m g_{ll} - \partial_i\partial_l g_{lm} - \partial_m\partial_l g_{li} \big) = \operatorname{Ric}_{im} , $$
çünkü iki $\Gamma$'nın çarpımlarının $0$ olduğu $p$'de $\operatorname{Ric}_{im} = \sum_l (\partial_l \Gamma^l_{im} - \partial_i \Gamma^l_{lm})$'dir.
:::

::: solution exr:boch-bi-invariant
$\omega$ iki yanlı değişmez bir $k$-form olsun. $\nu(ax) = \nu(x) a^{-1}$ olduğundan $\nu$ dönüşümü sol ve sağ ötelemelerin yerlerini değiştirir. Demek ki $\nu^*\omega$ da iki yanlı değişmezdir. $\nu$'nün $1$'deki türevi $-1$'dir, dolayısıyla $1$'de, değişmezlik gereğince de her yerde $\nu^*\omega = (-1)^k\omega$'dır.

$d\omega$ formu, derecesi $k + 1$ olan iki yanlı değişmez bir formdur. Demek ki $(-1)^{k+1} d\omega = \nu^* d\omega = d\nu^*\omega = (-1)^k d\omega$ ve $d\omega = 0$'dır.

Ötelemeler izometrilerdir. $\nu$ de öyledir, çünkü $\nu(ax) = \nu(x)a^{-1}$ ifadeyi, türevin $-1$ olduğu $1$ noktasına taşır. İzometriler $\delta$ ile değişmelidir. Demek ki $\delta\omega$, derecesi $k - 1$ olan iki yanlı değişmez bir formdur ve aynı hesap $\delta\omega = 0$ verir. Dolayısıyla $\omega$ harmoniktir.
:::

::: solution exr:boch-parallel
$\nabla\omega = 0$ ise @lem:boch-d gereğince $d\omega = 0$ ve tanım gereğince $\delta\omega = 0$'dır. Demek ki $\Delta_H\omega = 0$'dır.

$\mathbb{R}^2$ üzerinde $x \, dy + y \, dx = d(xy)$'yi alın. Kapalı ve kokapalıdır ve katsayıları sabit değildir.

Herhangi bir metrikle $\Sigma_2$ üzerinde $b_1 = 4$'tür. Demek ki @thm:boch-hodge gereğince harmonik bir $\omega \ne 0$ $1$-formu vardır. Kısım 12.1 gereğince bir sıfırı vardır. Sıfırı olan paralel bir form $0$'dır, dolayısıyla $\omega$ paralel değildir.
:::

::: solution exr:boch-low-dimension
1. $n - 1$ tane bağımsız harmonik $1$-form vardır ve bunlar paraleldir. Demek ki her noktada ortonormal olan $n - 1$ tane paralel $Z_i$ alanı vardır. $e$, bir noktada onlara ortogonal olan bir birim vektör olsun. O zaman $R(x, y)Z_i = 0$'dır, dolayısıyla $\langle R(x, y)e, Z_i \rangle = 0$'dır ve $\langle R(x, y)e, e \rangle = 0$'dır. Demek ki $R = 0$'dır. $M$ yönlendirilebilir olsaydı $n - 1$ formun çarpımının yıldızı, onlara ortogonal olan bir paralel $1$-form daha olurdu. Bu, $b_1 = n$ verirdi. Demek ki $M$ yönlendirilebilir değildir. $n = 2$ için @prop:scc-flat-surfaces gereğince bir Klein şişesidir ve @exr:drc-klein gereğince $b_1 = 1$ doğrudur. $n = 3$ için çarpım metriğiyle $K \times S^1$'i alın. Klein şişesinin $dx$ formu ve $d\theta$ paraleldir, dolayısıyla $b_1 \ge 2$'dir. Manifold yönlendirilebilir değildir, dolayısıyla bir düz simit değildir ve $b_1 = 2$'dir.

2. @thm:rcur-gauss-bonnet gereğince, $M$ ya da onun yönlendirme çift örtüsü için, $\chi(M) \ge 0$'dır. @thm:cw-classification gereğince $M$; $S^2$, $\mathbb{R}P^2$, simit ya da Klein şişesidir. Bunların $b_1$ Betti sayıları $0, 0, 2, 1$'dir. Demek ki $S^2$ ve $\mathbb{R}P^2$ ortaya çıkar; yuvarlak metrikleriyle gerçekten çıkarlar.

3. $\omega$, uzunluğu $1$ olan harmonik bir form ve $X = \omega^\sharp$ olsun. $\omega$'nın ilmekler üzerindeki integralleri $\mathbb{R}$'nin bir $P$ alt grubunu oluşturur. $\pi_1(M)$ grubu sonlu üretilir ve $b_1(M) = 1$'dir. Demek ki bütün $\pi_1(M) \to \mathbb{R}$ homomorfizmaları, görüntüsü $\mathbb{Z}$ olan bir homomorfizmanın katlarıdır. Dolayısıyla $P = c\mathbb{Z}$'dir ve $\omega$ tam olmadığından $c > 0$'dır: kompakt bir manifold üzerindeki bir fonksiyonun bir kritik noktası vardır. Demek ki $h(x) = \int_p^x \omega$, $dh = \omega$ olan bir $h \colon M \to \mathbb{R}/c\mathbb{Z}$ dönüşümüdür.

    $X$ alanı paraleldir, dolayısıyla $\varphi_t$ akışı izometrilerden oluşur ve $h(\varphi_t(x)) = h(x) + t$'dir. $F = h^{-1}(0)$ olsun. Bu, $X$'e ortogonal olan kompakt bir yüzeydir. $\Phi \colon \mathbb{R} \times F \to M$, $\Phi(t, x) = \varphi_t(x)$ dönüşümü örtendir. $X$, bütün $\varphi_t(F)$'lere ortogonal bir birim alan olduğundan $\Phi$, çarpım metriği için bir yerel izometridir. $\Phi(t, x) = \Phi(t', x')$, ancak ve ancak bir $m$ tam sayısı için $t' = t + mc$ ve $x' = \varphi_{-mc}(x)$ ise geçerlidir. Demek ki $M$, $\varphi = \varphi_{-c}|_F$ ile $(t, x) \mapsto (t + c, \varphi(x))$'e göre bölüm uzayıdır. $F$'nin $m > 1$ bileşeni olsaydı $M$ bağlantılı olduğundan $\varphi$ onları tek bir döngüde permüte ederdi. O zaman her ilmeğin integrali $mc\mathbb{Z}$'de olurdu; bu, $P = c\mathbb{Z}$ ile çelişir. Demek ki $F$ bağlantılıdır.

    Çarpımın Ricci eğriliği, $TF$ üzerinde, $K$ çarpı $F$'nin metriğidir, dolayısıyla $K \ge 0$'dır. Demek ki madde 2 ve @thm:rcur-gauss-bonnet gereğince $F$; $S^2$, $\mathbb{R}P^2$, bir düz simit ya da düz bir Klein şişesidir. Dördü de ortaya çıkar. $S^2$ ve $\mathbb{R}P^2$ için $S^1 \times F$'yi alın. $M$ üzerindeki harmonik bir $1$-form, $a \, dt$ artı $F$'nin, $\varphi$'nin koruduğu paralel bir formudur. Demek ki düz bir $F$ için, $F$'nin $0$ dışında hiçbir paralel $1$-formunu korumayan bir $\varphi$'ye ihtiyacımız var. $\mathbb{R}^2/\mathbb{Z}^2$ için $\varphi(x) = -x$'i alın. $K_{a,b}$ Klein şişesi için $\varphi(x, y) = (-x, y)$'yi alın. Bu, $\varphi\alpha\varphi^{-1} = \alpha^{-1}$ ve $\varphi\beta\varphi^{-1} = \beta$'yı sağlar ve paralel $dx$ formunu $-dx$'e götürür.

    İki $\varphi$ izometrisi, izometrilerin pürüzsüz bir $\varphi_s$ ailesiyle birleştirilebiliyorsa bölüm uzayları difeomorftur. Bunu görmek için $\varphi$'yi $t$ ekseni boyunca birinden öbürüne değiştirin. Yuvarlak $S^2$'nin $O(3)$ izometri grubunun iki bileşeni vardır. Bunlar $S^1 \times S^2$'yi ve $\varphi(x) = -x$ ile, yönlendirilebilir olmayan tek bir manifoldu verir. Yuvarlak $\mathbb{R}P^2$'nin izometri grubu $O(3)/\{1, -1\} \cong SO(3)$'tür ve bağlantılıdır. Demek ki burada $M$, $S^1 \times \mathbb{R}P^2$'ye difeomorftur.
:::

::: solution exr:boch-torus-group
$G$, $\operatorname{Iso}(M)$'nin birim bileşeni olsun. @thm:hori-myers-steenrod ve Kısım 6.8 gereğince $\operatorname{Iso}(M)$ bir Lie grubudur ve @prop:hori-isometry-compact gereğince kompakttır. Onun tek parametreli grupları Killing alanlarının akışlarıdır. @thm:boch-killing gereğince bu alanlar paraleldir. Paralel alanlar için $[X, Y] = \nabla_X Y - \nabla_Y X = 0$'dır, dolayısıyla akışları birbiriyle değişmelidir. Bağlantılı $G$ grubunu tek parametreli grupları üretir, dolayısıyla $G$ değişmelidir. Kompakt, bağlantılı ve değişmeli bir Lie grubu, bir $L$ kafesiyle $\mathbb{R}^d/L$'dir: $\mathbb{R}^d \to G$ üstel dönüşümü bir homomorfizmadır, örtendir ve çekirdeği ayrıktır. Demek ki $G$ bir simittir. $d$ boyutu, paralel alanların uzayının boyutunu aşmaz ve bu boyut en çok $n$'dir.
:::

::: solution exr:boch-gradient-sum
1. Bu fonksiyonlar $f(x) = \langle a, x \rangle$'tir ve $\operatorname{Hess} f = -fg$'dir. $C$'nin $Y$ yönündeki türevi $2\operatorname{Hess} f(\nabla f, Y) + 2f \, Yf = 0$'dır. Üstelik $C = |a|^2$'dir, çünkü $\nabla f$, $a$'nın $x$'e ortogonal olan bileşenidir.

2. $C$ sabitse bütün $Y$'ler için $\operatorname{Hess} f(\nabla f, Y) = -f \, Yf$'dir. Demek ki $\nabla f \ne 0$ olan yerde $\nabla f$ vektörü, $\operatorname{Hess} f$'nin, özdeğeri $-f$ olan bir özvektörüdür. İz $-\lambda f$'dir, dolayısıyla öbür özdeğer $(1 - \lambda)f$'dir. Dolayısıyla $|\operatorname{Hess} f|^2 = f^2 + (1 - \lambda)^2 f^2$'dir. @eq:boch-functions eşitliğinin sol tarafı $\frac12 \Delta (C - f^2) = -|\nabla f|^2 + \lambda f^2$'dir. Demek ki
$$ (K - \lambda + 1) \, |\nabla f|^2 = (\lambda - 1)(2 - \lambda) \, f^2 . $$
    $\nabla f \ne 0$ olan noktalar yoğundur: $f$'nin sabit olduğu bir açık küme üzerinde $\lambda f = -\Delta f = 0$'dır, dolayısıyla orada $f = 0$ ve $C = 0$'dır, ama $C \ge \max f^2 > 0$'dır. Şimdi $|\nabla f|$, $f^2$'nin bir maksimumunda $0$'dır. $\nabla f \ne 0$ olan noktalar ona gitsin. $K$ sınırlı olduğundan sol taraf $0$'a, $f^2$ ise $\max f^2 > 0$'a gider. Demek ki $\lambda = 1$ ya da $\lambda = 2$'dir. O zaman sağ taraf her yerde $0$'dır ve yoğun bir küme üzerinde, dolayısıyla $M$ üzerinde $K = \lambda - 1$'dir.

3. @ex:rcur-spheroid gereğince kutuplarda $K = c^2$ ve ekvator üzerinde $K = \frac{1}{c^2}$'dir. $c \ne 1$ için bunlar farklıdır, dolayısıyla $K$ sabit değildir. Madde 2 gereğince $C$ hiçbir özfonksiyon için sabit değildir.
:::

::: solution exr:boch-dual-lattice
$\xi \in \Lambda^*$ için $\cos 2\pi\langle \xi, x \rangle$ ve $\sin 2\pi\langle \xi, x \rangle$ fonksiyonları $T$ üzerinde fonksiyonlardır ve ikisi için de $-\Delta f = 4\pi^2|\xi|^2 f$'dir. Toplama formülleri gereğince sonlu toplamları bir cebir oluşturur ve bu cebir $1$'i içerir. $T$'nin noktalarını ayırır: $\Lambda^*$'ın bir tabanındaki bütün $\xi$'ler için $\langle \xi, x - y \rangle \in \mathbb{Z}$ ise $x - y \in \Lambda$'dır. @thm:sw-stone-weierstrass gereğince cebir $C(T)$'de yoğundur. @lem:boch-spectrum gereğince özdeğerlerin listesi eksiksizdir ve $\lambda_1 = 4\pi^2 \min_{\xi \ne 0}|\xi|^2$'dir.

$a \ge 1$ için $\Lambda$, tabanı $a e_1, \frac{1}{a} e_2, e_3, \dots, e_n$ olan kafes olsun. Onun simidi düzdür ve hacmi $1$'dir. $\frac{1}{a} e_1$ vektörü $\Lambda^*$'dadır. Demek ki $\lambda_1 \le \frac{4\pi^2}{a^2}$'dir ve bu, $a \to \infty$ için $0$'a gider.
:::

::: solution exr:boch-einstein-three
1. Bir ortonormal çatıda $a_{ij} = \langle \nabla_{e_i} X, e_j \rangle$ olsun. O zaman $\mathcal{L}_X g$'nin elemanları $a_{ij} + a_{ji}$, $d\omega$'nın elemanları $a_{ij} - a_{ji}$'dir. Demek ki
$$ |\mathcal{L}_X g|^2 = 2\sum_{i,j} a_{ij}^2 + 2\sum_{i,j} a_{ij}a_{ji} , \qquad |d\omega|^2 = \sum_{i<j} (a_{ij} - a_{ji})^2 = \sum_{i,j} a_{ij}^2 - \sum_{i,j} a_{ij}a_{ji} . $$
    Dolayısıyla $\frac12 |\mathcal{L}_X g|^2 = 2|\nabla X|^2 - |d\omega|^2$'dir. @thm:boch-weitzenbock ve @prop:boch-rough gereğince $\int_M |\nabla X|^2 \, dV_g = (\Delta_H\omega, \omega) - \int_M \operatorname{Ric}(X, X) \, dV_g$'dir. $\delta\omega = 0$ olduğundan @eq:boch-energy, $\|d\omega\|^2 = (\Delta_H\omega, \omega)$ verir. İkisi birlikte formülü verir.

2. $\Delta_H\omega = 4\omega$ ise sağ taraf $4\|\omega\|^2 - 4\|\omega\|^2 = 0$'dır. Demek ki $\mathcal{L}_X g = 0$'dır ve $X$ bir Killing alanıdır. Tersine, bir Killing alanı için @lem:boch-killing, $\nabla^*\nabla\omega = \operatorname{Ric}(\omega) = 2\omega$ verir. Demek ki $\Delta_H\omega = 2\omega + 2\omega = 4\omega$'dır.

3. $S^3$'ün Killing alanları $6$ boyutlu bir uzay oluşturur. @prop:boch-killing-number gereğince bu uzay daha büyük değildir ve $4 \times 4$ boyutlu çarpık simetrik matrisler bu kadar alan verir. @ex:boch-groups içindeki formlar bunların $3$'üdür.
:::

::: solution exr:boch-maximum
1. $\omega = X^\flat$, $\omega^\sharp = X$ olan $1$-form olsun. $\nabla X$ simetrik olduğundan kapalı, $\operatorname{div} X = 0$ olduğundan kokapalıdır. Demek ki @eq:boch-formula, $\frac12 \Delta|X|^2 = |\nabla X|^2 + \operatorname{Ric}(X, X)$ der. $|X|^2$'nin bir maksimumunda sol taraf $\le 0$'dır. Demek ki orada $\operatorname{Ric}(X, X) \le 0$'dır ve bu noktada $X = 0$'dır. $|X|^2$'nin maksimumu $0$'dır.

2. $\nabla X$'i çarpık simetrik olan bir alan bir Killing alanıdır. @eq:boch-killing gereğince $\frac12 \Delta|X|^2 = |\nabla X|^2 - \operatorname{Ric}(X, X)$'tir. $|X|^2$'nin bir maksimumunda bu $\le 0$'dır, dolayısıyla $\operatorname{Ric}(X, X) \ge 0$'dır ve orada yine $X = 0$'dır.

3. Yalnızca $\operatorname{Ric} \ge 0$ ise maksimumda, her yerde değil, yalnızca bu tek noktada $\nabla X = 0$ ve $\operatorname{Ric}(X, X) = 0$ elde ederiz. Demek ki bu akıl yürütme ne $X$'in paralel olduğunu ne de $b_1 \le n$'yi verir. Yalnızca tek bir noktada kesin olan bir işaret durumunu da vermez, çünkü maksimum başka bir noktada olabilir. Aynısı $\operatorname{Ric} \le 0$ için de geçerlidir. İntegral bütün noktaları aynı anda görür. Makaleyle karşılaştırma size kalmıştır.
:::

::: solution exr:boch-lowest
1. $\Xi$'yi karmaşık $k$-formlara genişletin. Çarpık simetriktir, dolayısıyla $i\Xi$ karmaşık iç çarpım için simetriktir ve onun özdeğerlerine ihtiyacımız var. $|\Xi| = 1$ olduğundan $\sum_j \mu_j^2 = 1$'dir. $1$-formlar üzerinde $\Xi$'nin özvektörleri, özdeğerleri bir sırayla $\pm i\mu_j$ olan $e^{2j-1} \pm i e^{2j}$'dir; $n$ tek sayı ise $e^n$ üzerinde özdeğer $0$'dır. Bu $1$-formların $k$'li çarpımları karmaşık $k$-formların bir tabanıdır ve bunlar özvektördür. Bir çarpımda aynı $j$ için iki vektör de varsa bunların iki özdeğeri birbirini götürür. Demek ki $i\Xi$'nin $k$-formlar üzerindeki her özdeğeri, en çok $k$ elemanlı bir $S$ kümesi için $\sum_{j \in S} \pm \mu_j$'dir. Cauchy-Schwarz eşitsizliği gereğince karesi en çok $k \sum_j \mu_j^2 = k$'dir.

2. Noktada $\omega \ne 0$ olsun ve, $\Xi_\alpha$'nın özdeğeri için $\rho_\alpha$ yazarak, @prop:boch-forms gösterimiyle $a_\alpha = |\Xi_\alpha\omega|^2/|\omega|^2$ olsun. O zaman madde 1 gereğince $0 \le a_\alpha \le k$ ve @eq:boch-sphere-term gereğince $\sum_\alpha a_\alpha = k(n-k)$'dir. $m = n - k$ olsun. $\alpha > m$ için $\rho_\alpha \ge \rho_m$'dir ve $\sum_{\alpha > m} a_\alpha = \sum_{\alpha \le m} (k - a_\alpha)$'dır. Demek ki
$$ \sum_\alpha \rho_\alpha a_\alpha \ge \sum_{\alpha \le m} \rho_\alpha a_\alpha + \rho_m \sum_{\alpha \le m} (k - a_\alpha) \ge \sum_{\alpha \le m} \rho_\alpha a_\alpha + \sum_{\alpha \le m} \rho_\alpha (k - a_\alpha) = k \sum_{\alpha \le m} \rho_\alpha . $$
    Şimdi en küçük $n - k$ özdeğerin toplamı her noktada pozitif olsun ve $\omega$ harmonik bir $k$-form olsun. @prop:boch-forms ve @prop:boch-rough gereğince $\int_M |\nabla\omega|^2 \, dV_g + \int_M \langle \mathcal{R}(\omega), \omega \rangle \, dV_g = 0$'dır. İki integrant da $\ge 0$'dır, dolayısıyla ikincisi $0$'dır ve $\omega = 0$'dır. @thm:boch-hodge gereğince $b_k(M) = 0$'dır. Bu adım, o teoremin ispatsız ifade edilen kısmını kullanır.

3. @ex:boch-cpn gereğince özdeğerler $0, 0, 2, 2, 2, 6$'dır. $k = 1$ için en küçük üçünün toplamı $2 > 0$'dır, dolayısıyla $b_1 = 0$'dır ve bu doğrudur. $k = 2$ için en küçük ikisinin toplamı $0$'dır ve teorem hiçbir şey söylemez. Gerçekte $b_2 \ge 1$'dir.
:::

::: solution exr:boch-spheroids
`examples/G8/bochner` içindeki `TestSpheroids` iki maddeyi de hesaplar.

1. $c = 0.5$, $1$ ve $2$ için sayılar Kısım 12.8'in tablosundadır. $c = 0.9$ için, $m = 0$'ın ikinci özdeğeri $2.2589$, $m = 1$'in birinci özdeğeri $2.0856$'dır. Demek ki $\lambda_1 = 2.0856$ ve $nk = 1.62$'dir. $c = 1.1$ için bunlar $1.7771$ ve $1.9250$'dir, dolayısıyla $\lambda_1 = 1.7771$ ve $nk = 1.6529$'dur. $c < 1$ için frekans $m = 1$, $c > 1$ için $m = 0$'dır. En küçük özdeğeri uzun yön verir. $c = 1$ için ikisi uyuşur.

2. Daha küçük bir adıma ihtiyacımız var, çünkü ekvatorun yakınında $s$ bir adımda yaklaşık $\frac{h}{c}$ değişir. $c = 0.2$ için $h = 0.004$ ve öbür ikisi için $h = 0.002$ ile $\lambda_1 = 3.1215$, $3.2962$ ve $3.3602$ elde ederiz. Frekans $1$'dir. Sayılar $3.38996$'ya yakınsıyor gibi görünüyor. Farklar $0.268$, $0.094$ ve $0.030$'dur. İki yüzü olan düz disk üzerinde, iki yüzde de aynı olan bir özfonksiyon sınırdaki koşulu sağlar.
:::

::: solution exr:boch-lean
Pisagor teoremi gereğince $\|h + e\|^2 = \|h\|^2 + \|e\|^2$'dir. Sonra $\ge 0$ olan iki sayının karelerini karşılaştırın.

```lean
example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] (h e : V)
    (he : inner ℝ h e = 0) : ‖h‖ ≤ ‖h + e‖ := by
  have key : ‖h + e‖ ^ 2 = ‖h‖ ^ 2 + ‖e‖ ^ 2 := by
    rw [norm_add_sq_real, he]
    ring
  nlinarith [norm_nonneg h, norm_nonneg (h + e), sq_nonneg ‖e‖]
```
:::
