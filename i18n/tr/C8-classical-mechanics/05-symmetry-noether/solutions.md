---
title: "Çözümler"
source: content/C8-classical-mechanics/05-symmetry-noether/solutions.md
source_hash: "9561f609"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:symn-opening
1. Kartezyen haritada yalnızca $z$. Silindirik koordinatlarda $L = \frac12m(r'^2 + r^2\theta'^2 + z'^2) - U(r^2)$'dir, dolayısıyla $\theta$ ve $z$ döngüseldir.
2. $q_2$ koordinatı, $p_2 = (1 + q_1^2)v_2$ ile, döngüseldir. Bu sabittir, ama $p_2 = 0$ olmadıkça $v_2 = p_2/(1 + q_1^2)$, $q_1$ ile değişir.
3. Hayır, çünkü $\partial L/\partial z = -mg \ne 0$'dır. @eq:symn-p-rate gereğince $p_z = mz'$, sabit $mg$ hızıyla azalır.
:::

::: answer chk:symn-actions
1. $Dh = \begin{pmatrix} 1 & 2y \\ 0 & 1 \end{pmatrix}$'dir. $(0, 1)$'de görüntü nokta $(1, 1)$, görüntü hız vektörü $(1 + 2, 1) = (3, 1)$'dir.
2. $L(ax, av) = a^2L(x, v)$'dir, dolayısıyla ancak ve ancak $a = 1$ ya da $a = -1$ için.
3. Burada $X^1 = -y$ ve $X^2 = x$'tir. Birinci toplam $-y \cdot (-2xU') + x \cdot (-2yU') = 0$'dır. İkinci toplamda $\partial X^1/\partial y = -1$ ve $\partial X^2/\partial x = 1$'dir, dolayısıyla toplam $-y'x' + x'y' = 0$'dır.
:::

::: answer chk:symn-noether
1. $h_s(x, y) = (x + s, y + s)$ kaydırmaları $x - y$'yi ve hızları korur. Üreteç $(1, 1)$, integral $x' + y'$'dür.
2. Eksen etrafındaki dönmeler koniyi ve $mgz$ potansiyel enerjisini korur. İntegral, eksene $r$ uzaklığıyla, $M_z = mr^2\varphi'$'dür.
3. O zaman $\gamma_s = h_s \circ \gamma$'dır ve etki $s$'ye bağlı değildir. Kısmi integrasyonda şimdi uç terimleri vardır: $0 = [I_X]_a^b - \int_a^b \sum_i \mathcal{E}_iX^i\,dt$. Bir hareket üzerinde $\mathcal{E}_i = 0$'dır, dolayısıyla $I_X$'in $a$ ve $b$'deki değerleri aynıdır. Bu, başka bir kısa ispattır.
:::

::: answer chk:symn-momentum-map
1. Lie cebiri, $\exp(s\xi) = s\xi$ ile, $\mathbb{R}^2$'dir, dolayısıyla $\xi_Q = \xi$ ve $\langle J, \xi\rangle = m\mathbf{v} \cdot \xi$'dir. Demek ki $J = m\mathbf{v}$, yani momentumdur.
2. @eq:symn-so3 gereğince yeni $\mathbf{M}$, $R(0, 0, 2)$'dir. Dönme $\mathbf{e}_2$'yi $\mathbf{e}_3$'e ve $\mathbf{e}_3$'ü $-\mathbf{e}_2$'ye götürür, dolayısıyla $\mathbf{M} = (0, -2, 0)$'dır.
3. Orijin etrafındaki dönmeler ve zaman kaydırması $L$'yi korur. Demek ki $\mathbf{M}$ ve $E$, yani dört sayı, sabittir. Kaydırmalar cisimleri güneşten uzaklaştırır, dolayısıyla $\mathbf{P}$ ve $\mathbf{K}$ genel olarak değişir.
:::

::: answer chk:symn-time
1. $v = w/u$ ile $\hat{L} = \frac{mw^2}{2u} - U(q)u$ ve $\partial\hat{L}/\partial u = -\frac{mw^2}{2u^2} - U = -\bigl( \frac12mv^2 + U \bigr)$'dur.
2. @eq:lagm-frame-energy gereğince enerji fonksiyonu $\frac12m\lvert\mathbf{y}'\rvert^2 + U$ eksi merkezkaç kısmıdır ve sabittir, çünkü halkanın koordinatında $L$, $t$'ye bağlı değildir. $T + U$ değildir, çünkü $T$'nin merkezkaç kısmının işareti terstir. Motor boncuk üzerinde iş yapar.
3. $K = m(x_0 + v_0t) - tmv_0 = mx_0$.
:::

::: answer chk:symn-routh
1. $U_{\mathrm{eff}}' = \sin\theta - c^2\cos\theta/\sin^3\theta$'dır ve bu, $c^2 = \sin^4\theta/\cos\theta$ için $0$'dır. $60$ derecede bu $\frac{9}{16} \cdot 2 = \frac98$'dir, dolayısıyla $c = \pm\frac{3}{2\sqrt2}$'dir. Her iki uçta $U_{\mathrm{eff}} \to \infty$ olduğundan ve bu, onun biricik kritik noktası olduğundan, minimum odur.
2. $p_1 = v^1 + v^2 = c$, $\psi = c - v^2$ verir. Demek ki $R = \frac12\psi^2 + \psi v^2 + (v^2)^2 - U - c\psi = \frac12(v^2)^2 + cv^2 - \frac12c^2 - U(q^2)$'dir. Denklem $(q^2)'' = -U'(q^2)$'dir. Doğrusal $cv^2$ terimi bir zaman türevidir ve kuvvet vermez.
3. Burada $p_1 = q^2$, $v^1$'i içermez, dolayısıyla $\partial^2L/\partial(v^1)^2 = 0$'dır ve $p_1 = c$, $v^1$ için çözülemez.
:::

::: answer chk:symn-similarity
1. $k = 4$'tür, dolayısıyla periyot $4^{1 - 2} = \frac14$ çarpanını alır.
2. $\langle T\rangle/E = k/(k + 2) = \frac23$.
3. Büyüklüklerin oranı $27^{2/3} = 9$'dur. Enerjilerin oranı, büyük yörüngeninkinin küçüğünkine oranı olarak, $9^{-1} = \frac19$'dur.
:::

::: answer chk:symn-hidden
1. Evet, $\mathbf{M} \cdot \mathbf{w} = m\mathbf{v} \cdot (\mathbf{w} \times \mathbf{x})$'tir. Alan $\mathbf{w} \times \mathbf{x}$'tir, yani $\mathbf{w}$ etrafındaki dönmelerin üretecidir.
2. Evet. Birim kütle başına enerji aynıdır, dolayısıyla $a$ aynıdır. @prop:nwtn-third-law gereğince periyot yalnızca $a$'ya ve gezegenin kütlesine bağlıdır.
3. $\lvert\mathbf{M}\rvert^2 = 1.44$ ve $\lvert\mathbf{D}\rvert^2 = 0.44^2/0.56 = 0.345714$'tür. Toplam, @eq:symn-spheres içinde söylendiği gibi, $1.785714 = 1/0.56$'dır.
:::

## Alıştırmalar

::: solution exr:symn-charge
$p_y = my' + eBx$ sabittir. Ona $eBx_0$ deyin; dolayısıyla $my' = -eB(x - x_0)$'dır. $x$ için Lagrange denklemi $mx'' = eBy'$'dür. Birlikte $x'' = -(eB/m)^2(x - x_0)$ verirler. Demek ki $x$, $x_0$ çevresinde salınır ve $x_0$'ı $p_y$ sabiti belirler.
:::

::: solution exr:symn-lifts
Dört dönüşümün hepsi $U = x^2y^2$'yi korur. @prop:symn-natural gereğince bir simetri aynı zamanda bir izometri olmalıdır. İlk üçü doğrusal ve ortogonaldir, dolayısıyla simetridir. Dördüncüsü $(1, 0)$'ın uzunluğunu değiştirir, dolayısıyla simetri değildir. Potansiyel, düzlemin eksenler dışında hiçbir doğrusu üzerinde ve hiçbir çemberi üzerinde sabit değildir, dolayısıyla düzlemin izometrilerinden oluşan tek parametreli hiçbir grup onu korumaz. Noether teoremi, $Q$'nun dönüşümlerinden hiçbir integral vermez. (Enerji yine de sabittir.)

Ayrıntısıyla: düzlemin izometrilerinden oluşan tek parametreli bir grup ya aşikârdır ya kaydırmalardan ya da bir nokta etrafındaki dönmelerden oluşur. Kaydırmaların yörüngeleri tek bir doğrultunun bütün doğruları, dönmelerinki tek bir nokta çevresindeki bütün çemberlerdir. Eksen olmayan bir doğru üzerinde $x^2y^2$, parametreye göre derecesi $2$ ya da $4$ olan bir polinomdur, dolayısıyla sabit değildir. Bir çember üzerinde de sabit değildir, çünkü hiçbir çember iki eksenin içinde ya da bir $xy = c$ hiperbolünün içinde bulunmaz.
:::

::: solution exr:symn-screw-chart
$L = \frac12m(r'^2 + r^2\theta'^2 + z'^2) - f(r, \theta - z/\beta)$'dır. Dönüşümler, $(0, 1, \beta)$ üreteciyle, $(r, \theta + s, z + \beta s)$'dir, dolayısıyla $I = mr^2\theta' + \beta mz'$'dür.

$\theta' = w' + z'/\beta$ ile
$$ L = \tfrac12m\Bigl( r'^2 + r^2\bigl( w' + \tfrac1\beta z' \bigr)^2 + z'^2 \Bigr) - f(r, w) . $$
Demek ki $z$ döngüseldir. Momentumu $p_z = \frac{m}{\beta}r^2\theta' + mz' = I/\beta$'dır; bu, eski haritanın $mz'$'ü değildir. Yeni haritada simetri tek bir koordinatı kaydırır.
:::

::: solution exr:symn-polar
$\partial U/\partial\theta = 0$ olduğunda, yani $U$ yalnızca $r$'ye bağlı olduğunda açı döngüseldir. Ağırlık için $\frac{d}{dt}p_\theta = -\partial U/\partial\theta = -mgr\cos\theta = -mgx$'tir. Bu, $\mathbf{F} = (0, -mg)$ ile $xF_y - yF_x$, yani ağırlığın orijine göre torkudur.
:::

::: solution exr:symn-cyclic
$q^1$ bir haritada döngüsel olsun. Harita üzerindeki $X = \partial/\partial q^1$ alanının bileşenleri $(1, 0, \dots, 0)$'dır ve bunlar sabittir. Demek ki @eq:symn-infinitesimal koşulunun sol tarafı $\partial L/\partial q^1 = 0$'dır ve $X$, $L$'yi korur. @thm:symn-noether gereğince, $q^1 \mapsto q^1 + s$ yerel akışı için, $I_X = \partial L/\partial v^1 = p_1$ fonksiyonu haritadaki her hareket boyunca sabittir.
:::

::: solution exr:symn-clairaut
Burada $L = \frac12m\lvert v\rvert^2$'dir ve eksen etrafındaki dönmeler yüzeyin izometrileridir. İntegral, @ex:symn-shift-rotation örneğindeki gibi, $mr^2\varphi'$'dür. Hız vektörünün paralel boyunca olan kısmı $r\varphi'$'dür ve bu $\lvert v\rvert\cos\alpha$'dır. Demek ki $r\lvert v\rvert\cos\alpha$ sabittir. Enerji gereğince $\lvert v\rvert$ de sabittir, dolayısıyla $r\cos\alpha$ sabittir.

Bir paralel boyunca bir başlangıç için $\cos\alpha = 1$ ve $r = r_0$'dır (ya da aynı akıl yürütmeyle $\cos\alpha = -1$'dir). Demek ki her an $r\cos\alpha = r_0$ ve $r = r_0/\cos\alpha \ge r_0$'dır.
:::

::: solution exr:symn-so2
Bir dönme $\lvert\mathbf{v}\rvert$'yi ve $x_1v_2 - x_2v_1$ determinantını korur, dolayısıyla $L$'yi korur. $\partial L/\partial\mathbf{v} = m\mathbf{v} + \frac12eB(-x_2, x_1)$ ve $\xi_Q = \xi(-x_2, x_1)$ ile
$$ J = m(x_1v_2 - x_2v_1) + \tfrac12eB\lvert\mathbf{x}\rvert^2 . $$
@thm:symn-momentum-map gereğince $J$ sabittir. Demek ki $\lvert\mathbf{x}\rvert$ değiştiğinde $m(x_1v_2 - x_2v_1)$ açısal momentumu değişir. $eB \ne 0$ için yalnızca orijin merkezli çemberler üzerinde ve durgun nokta için sabittir.
:::

::: solution exr:symn-oscillator
Burada $k = 2n$ ile $U = x^{2n}/(2n)$'dir. $A > 0$ için $x(t)$, $x = 1$'de durgun hâlden başlayan hareket olsun. $U$'nun biricik kritik noktası $0$'da olduğundan ve $U$ çift fonksiyon olduğundan hareket periyodiktir; periyoduna $T_1$ deyin. @prop:symn-similarity gereğince, $c = A$ ile, $Ax(t/\lambda)$, $\lambda = A^{1 - n}$ hareketi $A$'da durgun hâlden başlar. Demek ki $T(A) = A^{1 - n}T_1$'dir. Bu, ancak ve ancak $n = 1$ için $A$'ya bağlı değildir. $n = 2$ için periyot $1/A$ ile orantılıdır.
:::

::: solution exr:symn-virial
@eq:symn-homogeneous eşitliğinin $c = 1$'de $c$'ye göre türevini alın. Bu, $\sum_i \mathbf{x}_i \cdot \partial U/\partial\mathbf{x}_i = kU$ Euler bağıntısıdır. $G = \sum_i m_i\mathbf{x}_i \cdot \mathbf{x}_i'$ olsun. O zaman
$$ G' = \sum_i m_i\lvert\mathbf{x}_i'\rvert^2 + \sum_i \mathbf{x}_i \cdot m_i\mathbf{x}_i'' = 2T - \sum_i \mathbf{x}_i \cdot \frac{\partial U}{\partial\mathbf{x}_i} = 2T - kU . $$
$0$'dan $\tau$'ya integral alın ve $\tau$'ya bölün:
$$ 2\langle T\rangle_\tau - k\langle U\rangle_\tau = \frac{G(\tau) - G(0)}{\tau} . $$
Bütün $i$'ler ve $t$'ler için $\lvert\mathbf{x}_i\rvert \le a$ ve $\lvert\mathbf{x}_i'\rvert \le b$ ise, $m = \sum_i m_i$ ile $\lvert G\rvert \le mab$'dir. Demek ki sağ taraf, $C = 2mab$ ile, en çok $C/\tau$'dur ve $0$'a yakınsar.

$E = T + U$ enerjisi sabittir, dolayısıyla $\langle U\rangle_\tau = E - \langle T\rangle_\tau$'dur. O zaman sol taraf $(k + 2)\langle T\rangle_\tau - kE$'dir. $k \ne -2$ için $\langle T\rangle_\tau \to kE/(k + 2)$ ve $\langle U\rangle_\tau \to E - kE/(k + 2) = 2E/(k + 2)$ elde ederiz.
:::

::: solution exr:symn-spherical
@eq:lagm-spherical-l içinde $\varphi' = \psi = c/(m\ell^2\sin^2\theta)$ koyun ve $c\psi$'yi çıkarın:
$$ R = \tfrac12m\ell^2\theta'^2 + \frac{c^2}{2m\ell^2\sin^2\theta} + mg\ell\cos\theta - \frac{c^2}{m\ell^2\sin^2\theta} . $$
Bu, @eq:symn-spherical-r formülüdür. Potansiyeli için
$$ U_{\mathrm{eff}}'(\theta) = -\frac{c^2\cos\theta}{m\ell^2\sin^3\theta} + mg\ell\sin\theta . $$
Bu, ancak ve ancak $\cos\theta > 0$ ve $\sin^4\theta/\cos\theta = c^2/(m^2g\ell^3)$ ise $0$'dır. Sol taraf $(0, \pi/2)$ üzerinde $0$'dan $\infty$'a büyür, dolayısıyla böyle tek bir $\theta_0$ vardır. $0$ ve $\pi$'de $U_{\mathrm{eff}} \to \infty$ olduğundan en küçük değer oradadır.

$\theta_0$'daki ikinci türev, $c^2/(m\ell^2) = mg\ell\sin^4\theta_0/\cos\theta_0$ ile, şudur:
$$ \frac{c^2}{m\ell^2}\Bigl( \frac{1}{\sin^2\theta_0} + \frac{3\cos^2\theta_0}{\sin^4\theta_0} \Bigr) + mg\ell\cos\theta_0 = mg\ell\,\frac{1 + 3\cos^2\theta_0}{\cos\theta_0} . $$
$\theta_0$ yakınında $m\ell^2\theta'' = -U_{\mathrm{eff}}'(\theta)$ denkleminin doğrusal kısmı, verilen $\nu$ ile, $\theta'' = -\nu^2(\theta - \theta_0)$'dır. Küçük $\theta_0$ için bu, $\nu \approx 2\sqrt{g/\ell}$'dir. Küçük bir hareket bir elipstir ve merkezine uzaklık bir dönüşte iki kez salınır.
:::

::: solution exr:symn-lean
Her iki önerme de Mathlib'de vardır. İkincisi bir parantezin parantezini açar; sonra parantez, tanım gereği vektörel çarpımdır.

```lean
example (a b c : Fin 3 → ℝ) :
    crossProduct a (crossProduct b c) + crossProduct b (crossProduct c a)
      + crossProduct c (crossProduct a b) = 0 := by
  exact jacobi_cross a b c

attribute [local instance] Cross.lieRing

example (a b c : Fin 3 → ℝ) :
    ⁅⁅a, b⁆, c⁆ = crossProduct a (crossProduct b c) - crossProduct b (crossProduct a c) := by
  rw [lie_lie]
  rfl
```

İkinci satır, $\mathbf{c}$'ye uygulanmış olarak, $\widehat{\mathbf{a} \times \mathbf{b}} = \hat{\mathbf{a}}\hat{\mathbf{b}} - \hat{\mathbf{b}}\hat{\mathbf{a}}$ der.
:::

::: solution exr:symn-three-bodies
`examples/C8/noether` paketinin `TestThreeBodies` testi bu değerleri hesaplar.

| $h$ | $\mathbf{M}$'nin hatası | $E$'nin hatası |
| --- | --- | --- |
| $0.02$ | $8.83 \times 10^{-9}$ | $1.76 \times 10^{-8}$ |
| $0.01$ | $4.84 \times 10^{-10}$ | $1.21 \times 10^{-9}$ |
| $0.005$ | $2.86 \times 10^{-11}$ | $7.91 \times 10^{-11}$ |

$\mathbf{P}$ ve $\mathbf{K}$'nin hataları her adım için $10^{-12}$'nin altında kalır, çünkü bu integraller duruma göre doğrusaldır. Öbür ikisi, $\mathbf{M}$ için $18.2$ ve $16.9$, $E$ için $14.6$ ve $15.3$ çarpanlarıyla düşer. Bu, $2^4 = 16$'ya yakındır. Bu çarpanı her aralıkta beklemeyin. $0 \le t \le 10$ için $\mathbf{M}$'nin hatası birinci adımdan ikincisine $28.3$ çarpanıyla düşer, dolayısıyla orada $h$ henüz mertebeyi gösterecek kadar küçük değildir.
:::

::: solution exr:symn-noether
Bir hareket boyunca $\frac{d}{dt}\frac{\partial L}{\partial v^i} = \frac{\partial L}{\partial q^i}$'dir. Demek ki çarpım kuralı ve @eq:symn-quasi şunu verir:
$$ \frac{d}{dt}\sum_i \frac{\partial L}{\partial v^i}X^i = \sum_i \Bigl( \frac{\partial L}{\partial q^i}X^i + \frac{\partial L}{\partial v^i}\frac{d}{dt}X^i \Bigr) = \frac{d}{dt}f(q(t), t) . $$
Demek ki $\sum_i \frac{\partial L}{\partial v^i}X^i - f$'nin türevi her haritada $0$'dır. @eq:symn-fiber gereğince bu ifade haritaya bağlı değildir, dolayısıyla hareketin tamamı boyunca sabittir.

$X$, $t$'ye bağlı değilse $\frac{d}{dt}X^i = \sum_j \frac{\partial X^i}{\partial q^j}(q^j)'$'dür. $X$, $L$'yi koruyorsa @eq:symn-infinitesimal, $f = 0$ ile @eq:symn-quasi eşitliğidir. Demek ki $I_X$ sabittir.

Ağırlık ve $X = \mathbf{e}_3$ için @eq:symn-quasi eşitliğinin sol tarafı $\partial L/\partial z = -mg = \frac{d}{dt}(-mgt)$'dir. Demek ki $f = -mgt$'dir ve integral $mz' + mgt$'dir. $z$ boyunca kaydırmalar $L$'yi korumaz, ama onu bir zaman türevi kadar değiştirir.
:::

::: solution exr:symn-equivariance
$\zeta \in \mathfrak{g}$ için $s \mapsto g\exp(s\zeta)g^{-1}$ eğrisi, $0$'daki türevi $\mathrm{Ad}_g\zeta$ olan tek parametreli bir alt gruptur. @thm:lgp-exponential gereğince bu, $\exp(s\,\mathrm{Ad}_g\zeta)$'dır. Demek ki
$$ \Phi_g(\exp(s\zeta) \cdot p) = g\exp(s\zeta)g^{-1} \cdot (g \cdot p) = \exp(s\,\mathrm{Ad}_g\zeta) \cdot (g \cdot p) . $$
$s = 0$'daki türev $d(\Phi_g)_p(\zeta_Q(p)) = (\mathrm{Ad}_g\zeta)_Q(g \cdot p)$'dir. $\zeta = \mathrm{Ad}_{g^{-1}}\xi$ koyun. $\mathrm{Ad}_g\mathrm{Ad}_{g^{-1}}$ birim dönüşümün türevi olduğundan $\mathrm{Ad}_g\zeta = \xi$'dir ve bu, birinci iddiadır.

$\Phi_g$ bir simetri ve $d(\Phi_g)_p$ doğrusal olduğundan
$$ L\bigl( g \cdot p, d(\Phi_g)_p(v) + s\,d(\Phi_g)_p(w) \bigr) = L(p, v + sw) , \qquad v, w \in T_pQ . $$
$s = 0$'daki türev şudur:
$$ \Bigl\langle\frac{\partial L}{\partial v}(g \cdot (p, v)), d(\Phi_g)_p(w)\Bigr\rangle = \Bigl\langle\frac{\partial L}{\partial v}(p, v), w\Bigr\rangle . $$
$w = (\mathrm{Ad}_{g^{-1}}\xi)_Q(p)$ alın. Birinci iddia gereğince sol taraf $\langle\frac{\partial L}{\partial v}(g \cdot (p, v)), \xi_Q(g \cdot p)\rangle = \langle J(g \cdot (p, v)), \xi\rangle$'dir. Sağ taraf $\langle J(p, v), \mathrm{Ad}_{g^{-1}}\xi\rangle$'dir.
:::

::: solution exr:symn-ten-integrals
Madde 1. Önce, $Q$ bağlantılıdır. $\mathbf{x}, \mathbf{y} \in Q$ olsun. Bir $i < j$ çifti için $\mathbf{d} = \mathbf{x}_i - \mathbf{x}_j \ne \mathbf{0}$ olsun. $\mathbf{x}$'ten $\mathbf{z}$'ye giden doğru parçasında $i$ ile $j$'nin bir çarpışması, yalnızca $\mathbf{z}_i - \mathbf{z}_j$, $\{-s\mathbf{d} : s \ge 0\}$ ışını üzerindeyse vardır. Aynısı $\mathbf{y}$ için de geçerlidir. Sonlu sayıdaki “$\mathbf{z}_i - \mathbf{z}_j$ iki ışından birinin üzerindedir” koşulları, iç noktası olmayan kapalı kümeler tanımlar ve birleşimlerinin de iç noktası yoktur. Demek ki $\mathbf{z}$'yi bunların hepsinin dışında seçebiliriz ve $\mathbf{x}$'ten $\mathbf{z}$'ye, oradan $\mathbf{y}$'ye giden yol $Q$ içinde kalır.

$g = (R, \mathbf{b})$ için $g\mathbf{x} = (R\mathbf{x}_i + \mathbf{b})_i$ yazın. @prop:nwtn-galilean-invariance gereğince $\mathbf{F}_i(g\mathbf{x}) = R\mathbf{F}_i(\mathbf{x})$'tir. Demek ki $U(g\mathbf{x})$ fonksiyonunun gradyanı $R^{\mathsf T}\frac{\partial U}{\partial\mathbf{x}_i}(g\mathbf{x}) = \frac{\partial U}{\partial\mathbf{x}_i}(\mathbf{x})$'tir. $Q$ bağlantılı olduğundan $U(g\mathbf{x}) - U(\mathbf{x}) = c(g)$ bir sabittir. $U(gg'\mathbf{x}) - U(\mathbf{x}) = [U(gg'\mathbf{x}) - U(g'\mathbf{x})] + [U(g'\mathbf{x}) - U(\mathbf{x})]$'ten $c(gg') = c(g) + c(g')$ elde ederiz. Demek ki $c(g^{-1}) = -c(g)$ ve $c(ghg^{-1}) = c(h)$'dir.

Bir $h = (I, \mathbf{b})$ kaydırması için, $\mathbf{b}$'ye ortogonal bir eksen etrafında $180$ derecelik bir $R$ dönmesi seçin. O zaman $RhR^{-1}$, $R\mathbf{b} = -\mathbf{b}$ kadar kaydırmadır; bu da $h^{-1}$'dir. Demek ki $c(h) = -c(h)$ ve $c(h) = 0$'dır. Bir $R$ dönmesi için $R^n$ kuvvetlerini alın. O zaman $c(R^n) = nc(R)$'dir. Ama $c$, kompakt $SO(3)$ grubu üzerinde süreklidir, dolayısıyla orada sınırlıdır ve $c(R) = 0$'dır. $(R, \mathbf{b})$, bir dönme ve ardından bir kaydırma olduğundan $c = 0$'dır.

Madde 2. $U$'nun bu özelliği olsun. $s\mathbf{b}$ kadar kaydırmalar ve her eksen etrafındaki dönmeler $Q$'yu ve $L = T - U$'yu korur. @ex:symn-shift-rotation gereğince bütün $\mathbf{b}$ ve $\mathbf{n}$ için $\mathbf{P} \cdot \mathbf{b}$ ve $\mathbf{M} \cdot \mathbf{n}$ sabittir. $L$, $t$'ye bağlı değildir, dolayısıyla @thm:lagm-energy gereğince $E = T + U$ sabittir.

Madde 3. $m\mathbf{X}' = \mathbf{P}$ ve $\mathbf{P}' = \mathbf{0}$'dır. Demek ki $\mathbf{K}' = \mathbf{P} - \mathbf{P} - t\mathbf{P}' = \mathbf{0}$'dır ve $t = 0$'daki değer $m\mathbf{X}(0)$'dır.
:::

::: solution exr:symn-boost
Yeni hız vektörleri $\mathbf{x}_i' + s\mathbf{u}$'dur. Potansiyel enerji değişmez, çünkü her an bütün noktalar aynı $st\mathbf{u}$ vektörü kadar kaydırılır. Kinetik enerji
$$ \sum_i m_i\bigl( s\,\mathbf{x}_i' \cdot \mathbf{u} + \tfrac12s^2\lvert\mathbf{u}\rvert^2 \bigr) = s\,m\mathbf{X}' \cdot \mathbf{u} + \tfrac12s^2m\lvert\mathbf{u}\rvert^2 , $$
kadar değişir; bu, @eq:symn-boost zaman türevidir.

Şimdi @prop:symn-up-to-derivative içinde $X = (t\mathbf{u}, \dots, t\mathbf{u})$ alın. $U(\mathbf{x}_i + s\mathbf{u}) = U(\mathbf{x}_i)$'nin $s = 0$'daki türevi $\sum_i \frac{\partial U}{\partial\mathbf{x}_i} \cdot \mathbf{u} = 0$'dır. Demek ki @eq:symn-quasi eşitliğinin sol tarafı $\sum_i m_i\mathbf{x}_i' \cdot \mathbf{u} = \frac{d}{dt}(m\mathbf{X} \cdot \mathbf{u})$'dur ve $f = m\mathbf{X} \cdot \mathbf{u}$'dur. İntegral $\sum_i m_i\mathbf{x}_i' \cdot t\mathbf{u} - m\mathbf{X} \cdot \mathbf{u} = (t\mathbf{P} - m\mathbf{X}) \cdot \mathbf{u} = -\mathbf{K} \cdot \mathbf{u}$'dur.
:::

::: solution exr:symn-noether1918
1. Her $X_a$, $L$'yi korur, dolayısıyla @eq:symn-identity içindeki parantez $0$'dır ve her eğri boyunca $\sum_i \mathcal{E}_iX_a^i = \frac{d}{dt}I_{X_a}$'dır. Noether böyle bir ifadeye diverjans der. Tek değişkende bu bir türevdir. Bir hareket üzerinde sol taraf $0$'dır ve bu, @thm:symn-noether teoremidir.
2. $\hat{L}(q, t, \kappa w, \kappa u) = L(q, \frac{\kappa w}{\kappa u}, t)\kappa u = \kappa\hat{L}(q, t, w, u)$. $\phi' > 0$ ile $\tau = \phi(\sigma)$ olsun. $\sigma$'ya göre hızlar $\tau$'ya göre olanların $\phi'$ katıdır, dolayısıyla $\hat{L}$, $\phi'(\sigma)$ çarpanını alır. $d\tau = \phi'(\sigma)\,d\sigma$ olduğundan iki integral eşittir. Bu grup, tek bir keyfî $\phi$ fonksiyonuna bağlıdır.
3. $\hat{E} = \sum_i w^i\frac{\partial\hat{L}}{\partial w^i} + u\frac{\partial\hat{L}}{\partial u} - \hat{L}$, $\hat{L}$'nin enerji fonksiyonu olsun. 2. maddenin $\kappa$'ya göre $\kappa = 1$'deki türevi, her durumda $\hat{E} = 0$ olduğunu söyler. Öte yandan çarpım kuralı ve zincir kuralı her eğri boyunca şunu verir:
$$ \frac{d\hat{E}}{d\tau} = \sum_i w^i\hat{\mathcal{E}}_i + u\hat{\mathcal{E}}_t , $$
çünkü $\hat{L}$, $\tau$'ya bağlı değildir ve $dw^i/d\tau$ ile $du/d\tau$'lu terimler birbirini götürür. Demek ki sağ taraf $0$'dır. $\hat{L}$'nin $n + 1$ denklemi bir özdeşlik sağlar ve $t$ için denklemin yeni bir şey eklememesinin nedeni budur.
4. $y = (w, u)$ yazın. $\sum_j y^j\,\partial\hat{L}/\partial y^j = \hat{L}$ bağıntısı $u > 0$ olan bütün $y$'ler için geçerlidir. $y^i$'ye göre türevi $\sum_j y^j\,\partial^2\hat{L}/\partial y^i\partial y^j = 0$'dır. Demek ki matris $y \ne 0$ vektörünü $0$'a götürür.
:::

::: solution exr:symn-jacobi
1. Dönen çerçevede iki cismin kuvvetleri, birim kütle için $-(1 - \mu)/r_1 - \mu/r_2$ potansiyelinden gelir ve bu, $t$'ye bağlı değildir. @eq:lagm-frame-energy gereğince, $\Omega = 1$ ve $y_3 = 0$ ile, enerji fonksiyonu $\frac12\lvert\mathbf{y}'\rvert^2 + V(\mathbf{y})$'dir ve @thm:lagm-energy onun sabit olduğunu söyler. @eq:symn-turning gereğince bu, durgun çerçevede $E - M_z$'dir.
2. Çerçevedeki denklemler $\mathbf{y}'' + 2\mathbf{e}_3 \times \mathbf{y}' = -\nabla V$'dir, dolayısıyla denge noktaları $V$'nin kritik noktalarıdır. $S = (1 - \mu)/r_1^3 + \mu/r_2^3$ olsun. O zaman
$$ \frac{\partial V}{\partial y_2} = y_2(S - 1) , \qquad \frac{\partial V}{\partial y_1} = y_1(S - 1) + \mu(1 - \mu)\Bigl( \frac{1}{r_1^3} - \frac{1}{r_2^3} \Bigr) . $$
$y_2 \ne 0$ ise birincisi $S = 1$, ikincisi $r_1 = r_2$ verir ve o zaman $S = 1/r_1^3 = 1$, $r_1 = 1$ verir. Böyle iki nokta vardır: $(\frac12 - \mu, \pm\frac12\sqrt3)$. Bunlar iki cisimle eşkenar üçgenler oluşturur.
3. $y_2 = 0$ doğrusu üzerinde birinci denklem sağlanır. $V(y_1, 0)$ fonksiyonunun ikinci türevi şudur:
$$ -\frac{2(1 - \mu)}{r_1^3} - \frac{2\mu}{r_2^3} - 1 < 0 . $$
Demek ki $\partial V/\partial y_1$ üç aralığın her birinde kesin azalır. Her aralığın sol ucunda $+\infty$'a, sağ ucunda $-\infty$'a ıraksar. Demek ki her birinde tek bir sıfırı vardır.
4. İkiye bölme sıfırları bulur. `effectiveGradient`, $V$'nin iki türevini döndürür.

```go file=examples/C8/noether/noether.go region=equilibria
root := func(lo, hi float64) float64 { // V' falls from +inf to -inf
    for i := 0; i < 200; i++ {
        mid := (lo + hi) / 2
        if g, _ := effectiveGradient(mu, mid, 0); g > 0 {
            lo = mid
        } else {
            hi = mid
        }
    }
    return (lo + hi) / 2
}
h := math.Sqrt(3) / 2
return [5][2]float64{
    {root(-mu, 1-mu), 0}, {root(1-mu, 3), 0}, {root(-3, -mu), 0},
    {0.5 - mu, h}, {0.5 - mu, -h},
}
```

Sıfırlar $(-3, 3)$'te bulunur, çünkü hem $r_1 \ge 1$ hem $r_2 \ge 1$ olan yerde $\lvert\partial V/\partial y_1 + y_1\rvert \le 1$'dir. $\mu = 0.01$ için:

| $y_1$ | $y_2$ | $V$ |
| --- | --- | --- |
| $0.848079$ | $0$ | $-1.583821$ |
| $1.146765$ | $0$ | $-1.577160$ |
| $-1.004167$ | $0$ | $-1.504999$ |
| $0.49$ | $\pm0.866025$ | $-1.495050$ |
:::
