---
title: "İntegraller ve Poisson teoremi"
source: content/C8-classical-mechanics/08-canonical-transformations/03-cano-integrals.md
source_hash: "61cc9385"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ilk integral, her çözüm boyunca sabit olan bir fonksiyondur. Parantez integralleri cebirle bulur.

## Değişim hızı

::: proposition prop:cano-first-integral (Bir akış boyunca değişim hızı) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$H$ ve $f$, $\mathbb{R} \times N$ üzerinde pürüzsüz fonksiyonlar, yani $(t, z)$'nin fonksiyonları olsun. $H$ için Hamilton denklemlerinin her $z(t)$ çözümü boyunca
$$ \frac{d}{dt}f(t, z(t)) = \Bigl( \frac{\partial f}{\partial t} + \{f, H\} \Bigr)(t, z(t)) . $$ {#eq:cano-rate}
Burada parantez sabit bir anda alınır. Demek ki $f$, ancak ve ancak $\partial f/\partial t + \{f, H\} = 0$ ise bütün çözümler boyunca sabittir. $f$ ve $H$, $t$'ye bağlı değilse $f$, ancak ve ancak $\{f, H\} = 0$ ise $X_H$'nin bir [[first-integral|ilk integralidir]].
:::

::: proof
Zincir kuralı $\partial f/\partial t + df(X_H)$ verir ve @eq:cano-bracket-derivative gereğince $df(X_H) = \{f, H\}$'dir. Her $(t, z)$'den, en azından kısa bir süre için tanımlı olan bir çözüm geçer. Demek ki türev, ancak ve ancak sağ taraf her noktada $0$ olduğunda bütün çözümler boyunca $0$'dır.
:::

$\{f, H\} = 0$ koşulu simetriktir. $f$, $H$ için bir integralse $H$ de $f$ için bir integraldir: $X_f$'nin akışı enerjiyi korur. Bu, simetrilerle integraller arasında @thm:symn-noether teoreminin kurduğu bağın başka bir biçimidir.

::: theorem thm:cano-poisson-theorem (Poisson teoremi) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$f$, $g$ ve $H$ $t$'ye bağlı olabilmek üzere, $f$ ve $g$, $H$ için bütün çözümler boyunca sabit olsun. O zaman $\{f, g\}$ bütün çözümler boyunca sabittir.
:::

::: proof
@prop:cano-first-integral gereğince $\partial f/\partial t = -\{f, H\}$ ve $\partial g/\partial t = -\{g, H\}$'dir. $t$'ye göre türev, @eq:cano-bracket-coordinates içindeki türevlerle değişmelidir. Kanonik koordinatlarda, son adımda @eq:cano-jacobi-derivation ile,
$$ \frac{\partial}{\partial t}\{f, g\} = \Bigl\{ \frac{\partial f}{\partial t}, g \Bigr\} + \Bigl\{ f, \frac{\partial g}{\partial t} \Bigr\} = -\{\{f, H\}, g\} - \{f, \{g, H\}\} = -\{\{f, g\}, H\} . $$
Demek ki $\{f, g\}$, @prop:cano-first-integral önermesinin koşulunu sağlar. Verilmiş kanonik koordinatları olmayan bir manifoldda, $\omega$ $t$'ye bağlı olmadığından $X_{\partial f/\partial t} = \partial X_f/\partial t$ olduğuna dikkat edin. Demek ki ilk adım orada da geçerlidir.
:::

Bu, **Poisson teoremi**dir (Poisson's theorem). $\{f, g\}$'nin yeni olduğuna söz vermez. $H = \frac1{2m}p^2$ serbest parçacığı için $p$ ve $f = q - tp/m$ fonksiyonları çözümler boyunca sabittir. Parantezleri $\{f, p\} = 1$'dir. Başka durumlarda parantez $0$'dır ya da $f$ ve $g$'nin bir fonksiyonudur. En iyi durum bir sonrakidir.

## Açısal momentum

$\omega = \sum dq^i \wedge dp_i$ ile $N = \mathbb{R}^3 \times \mathbb{R}^3$ olsun ve iki vektör için $\mathbf{q}$ ve $\mathbf{p}$ yazın. Açısal momentum $\mathbf{M} = \mathbf{q} \times \mathbf{p}$'dir; bileşenleri $M_1 = q^2p_3 - q^3p_2$ ve döngüsel sırayla ötekilerdir. $(i, j, k)$, $(1, 2, 3)$'ün çift permütasyonuysa ya da tek permütasyonuysa $\varepsilon_{ijk}$ sırasıyla $1$ ya da $-1$, aksi hâlde $0$ olsun.

::: proposition prop:cano-angular-brackets (Açısal momentumla parantezler)
$i, j \in \{1, 2, 3\}$ için
$$ \{M_i, q^j\} = \sum_k \varepsilon_{ijk}\,q^k , \qquad \{M_i, p_j\} = \sum_k \varepsilon_{ijk}\,p_k , \qquad \{M_i, M_j\} = \sum_k \varepsilon_{ijk}\,M_k . $$ {#eq:cano-angular}
$f$, $\lvert\mathbf{q}\rvert^2$, $\lvert\mathbf{p}\rvert^2$ ve $\mathbf{q} \cdot \mathbf{p}$'nin pürüzsüz bir fonksiyonuysa $i = 1, 2, 3$ için $\{M_i, f\} = 0$'dır. Özel olarak $\{M_i, \lvert\mathbf{M}\rvert^2\} = 0$'dır.
:::

::: lean prop:cano-angular-brackets
:::

Bunu @exr:cano-angular alıştırmasında ispatlarsınız. Açıkça yazılırsa $\{M_1, M_2\} = M_3$, $\{M_2, M_3\} = M_1$ ve $\{M_3, M_1\} = M_2$'dir.

::: example ex:cano-angular-point (Bir noktada parantezler)
$\{M_1, M_2\}$'yi @eq:cano-bracket-coordinates ile hesaplayalım. $M_1 = q^2p_3 - q^3p_2$ ve $M_2 = q^3p_1 - q^1p_3$'tür. İkisinin de içerdiği biricik değişken çifti $q^3$ ve $p_3$'tür, dolayısıyla
$$ \{M_1, M_2\} = \frac{\partial M_1}{\partial q^3}\frac{\partial M_2}{\partial p_3} - \frac{\partial M_1}{\partial p_3}\frac{\partial M_2}{\partial q^3} = (-p_2)(-q^1) - q^2p_1 = M_3 . $$
$\mathbf{q} = (1, 2, 0)$ ve $\mathbf{p} = (0, 1, 3)$'te $\mathbf{M} = (6, -3, 1)$ elde ederiz, dolayısıyla orada $\{M_1, M_2\} = 1$'dir. Bu noktada $M_1$'in akışı $M_2$'yi $X_{M_1}M_2 = \{M_2, M_1\} = -1$ hızıyla değiştirir.
:::

@fig:cano-angular bunun anlamını gösteriyor. $M_3$'ün akışı boyunca $\mathbf{M}$ vektörünün değişim hızı $\{\mathbf{M}, M_3\} = (-M_2, M_1, 0) = \mathbf{e}_3 \times \mathbf{M}$'dir. Demek ki bu akış $\mathbf{M}$'yi üçüncü eksen etrafında döndürür ve $\lvert\mathbf{M}\rvert$ değişmez.

::: figure fig:cano-angular {fig=c8-cano-angular width=0.95}
(a) $\mathbf{M}$'nin bileşenlerinin parantezleri. Bir ok boyunca iki bileşenin parantezi üçüncüsüdür, oka ters yönde ise üçüncüsünün eksilisidir. (b) $\mathbf{M} = (6, -3, 1)$ vektörüyle $\lvert\mathbf{M}\rvert^2 = 46$ küresi. $M_3$'ün akışı $\mathbf{M}$'yi çember boyunca, $\mathbf{e}_3 \times \mathbf{M} = (3, 6, 0)$ yönünde hareket ettirir.
:::

Poisson teoremi gereğince, uzayda, $\mathbf{M}$'nin tam olarak iki bileşeninin integral olduğu bir sistem yoktur. $M_1$ ve $M_2$ integralse $M_3 = \{M_1, M_2\}$ de bir integraldir.

## Kepler probleminin cebiri

$m, k > 0$ ile $H = \frac1{2m}\lvert\mathbf{p}\rvert^2 - k/\lvert\mathbf{q}\rvert$ olsun. @def:nwtn-runge-lenz tanımının Runge-Lenz vektörü, $\mathbf{x}' = \mathbf{p}/m$ ile, şudur:
$$ \mathbf{A} = \frac1m\,\mathbf{p} \times \mathbf{M} - k\frac{\mathbf{q}}{\lvert\mathbf{q}\rvert} . $$ {#eq:cano-lenz}
Her hareket boyunca sabittir (@thm:nwtn-runge-lenz). Elipsler $H < 0$'a aittir. Açık $N_- = \{\mathbf{q} \ne \mathbf{0}, \; H < 0\}$ kümesi üzerinde şunu koyarız:
$$ \mathbf{D} = \sqrt{\frac{m}{-2H}}\;\mathbf{A} . $$ {#eq:cano-scaled-lenz}

::: proposition prop:cano-kepler-algebra (Kepler probleminin integralleri)
$\{\mathbf{q} \ne \mathbf{0}\}$ üzerinde
$$ \{M_i, A_j\} = \sum_k \varepsilon_{ijk}A_k , \qquad \{A_i, A_j\} = -\frac{2H}{m}\sum_k \varepsilon_{ijk}M_k . $$ {#eq:cano-lenz-brackets}
$N_-$ üzerinde altı $M_i$, $D_i$ fonksiyonu integraldir, doğrusal bağımsızdır ve
$$ \{M_i, M_j\} = \sum_k \varepsilon_{ijk}M_k , \quad \{M_i, D_j\} = \sum_k \varepsilon_{ijk}D_k , \quad \{D_i, D_j\} = \sum_k \varepsilon_{ijk}M_k . $$ {#eq:cano-so4}
Bunların gerdiği uzay parantezle bir Lie cebiridir ve çarpık simetrik $4 \times 4$ matrislerin $\mathfrak{so}(4)$ Lie cebirine, yani $SO(4)$'ün Lie cebirine izomorftur.
:::

::: lean prop:cano-kepler-algebra
:::

Bunu @exr:cano-kepler-algebra alıştırmasında ispatlarsınız. Uzayın dönmeleri yalnızca $\mathbf{M}$'yi açıklar. Öbür üç integralin böyle basit bir kaynağı yoktur (@prop:symn-not-from-space), bu yüzden gizli bir simetriden söz edilir. $\mathbf{B}^\pm = \frac12(\mathbf{M} \pm \mathbf{D})$ bileşimleri cebiri ayırır: @eq:cano-so4 gereğince
$$ \{B^\pm_i, B^\pm_j\} = \sum_k \varepsilon_{ijk}B^\pm_k , \qquad \{B^+_i, B^-_j\} = 0 . $$
Bunlar $\mathbf{M}$'nin cebirinin, birbiriyle değişmeli iki kopyasıdır. İfade parantezler hakkındadır. $SO(4)$ grubunun $N_-$'nin tümü üzerinde etki ettiğini söylemez. $\mathbf{M} = \mathbf{0}$ olan yörüngeler sonlu sürede merkeze çarpar, dolayısıyla $H$'nin akışı orada tam değildir.

::: check chk:cano-integrals
1. $H = \frac1{2m}(p_1^2 + p_2^2) + U(q^1 - q^2)$'nin $p_1 + p_2$ integraline sahip olduğunu parantezler kullanarak gösterin.
2. $H = \frac12(p_1^2 + p_2^2 + (q^1)^2 + (q^2)^2)$ için $f = p_1p_2 + q^1q^2$ ve $g = q^1p_2 - q^2p_1$ olsun. İkisinin de integral olduğunu gösterin ve $\{f, g\}$'yi hesaplayın.
3. $\lvert\mathbf{D}\rvert^2 + \lvert\mathbf{M}\rvert^2 = mk^2/(-2H)$ olduğunu gösterin. $\lvert\mathbf{A}\rvert = ke$'yi ve $e$ için @eq:nwtn-p-e içindeki formülü kullanın.
:::
