---
title: "Çözümler"
source: content/C8-classical-mechanics/01-newton-two-body/solutions.md
source_hash: "17d83258"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nwtn-opening
1. İkisi de değildir. $(t, \mathbf{x}) \mapsto (2t, \mathbf{x})$ dönüşümü her zaman aralığını iki katına çıkarır. $(t, \mathbf{x}) \mapsto (t, \mathbf{x} + (t^2, 0, 0))$ dönüşümü zaman aralıklarını ve eşzamanlı olayların uzaklıklarını korur, ama afin değildir, dolayısıyla @eq:nwtn-galilean biçiminde değildir.
2. Yalnızca $\mathbf{u} = \mathbf{0}$ için. Önce kaydırmayı, sonra düzgün hareketi uygulamak $(t + 1, \mathbf{x} + \mathbf{u}(t + 1))$ verir. Öteki sıra $(t + 1, \mathbf{x} + \mathbf{u}t)$ verir.
3. Hayır. @ex:nwtn-inertia gereğince tek bir nokta üzerindeki kuvvet her eylemsiz çerçevede $\mathbf{0}$'dır. $-\mathbf{x}$ kuvveti için orijinde ikinci bir cisim gerekir ve o zaman bir noktadan oluşan sistem kapalı değildir.
:::

::: answer chk:nwtn-energy
1. $\mathbf{X} = (1 \cdot (0, 0, 0) + 3 \cdot (4, 0, 0))/4 = (3, 0, 0)$.
2. $-\nabla U = (-x, -4y, 0)$ olduğundan $U = x^2/2 + 2y^2$'dir. Enerji $E = \frac12 \cdot 1 + U(1, 0, 0) = 1$'dir.
3. Hayır. $(P, Q) = (-y, x)$ alanında $\partial Q/\partial x - \partial P/\partial y = 2 \ne 0$'dır, dolayısıyla alan bir gradyan değildir. Çember üzerinde hız vektörü, $s > 0$ hızıyla $s(-y, x, 0)$'dır, dolayısıyla $T' = \mathbf{F} \cdot \mathbf{x}' = s(x^2 + y^2) = s > 0$'dır. Kinetik enerji, @eq:nwtn-work gereğince her turda $2\pi$ kadar büyür.
:::

::: answer chk:nwtn-one-degree
1. Enerjisi $E > 0$ olan bir hareket $\pm\sqrt{E}$'de geri döner ve @eq:nwtn-period her genlik için $T = \sqrt4 \int_{-\sqrt E}^{\sqrt E} dx/\sqrt{E - x^2} = 2\pi$ verir.
2. $x^4/4 = 1/4$ olan yerde, yani $x = \pm 1$'de geri döner; orada $U'(\pm1) = \pm1 \ne 0$'dır. @eq:nwtn-period ve simetri gereğince $T = \sqrt2 \cdot 2 \int_0^1 dx/\sqrt{(1 - x^4)/4} = 4\sqrt2 \int_0^1 dx/\sqrt{1 - x^4} = 7.416299$'dur. @exr:nwtn-quartic bu değeri kapalı biçimde bulur.
3. @exr:nwtn-pendulum-elliptic gereğince $K(k) \to \infty$ olur. Demek ki ayırıcı eğrinin yakınındaki salınımlar gittikçe daha uzun sürer. Ayırıcı eğri üzerinde sarkaç dik konuma hiçbir zaman ulaşmaz: o konum bir denge noktasıdır ve @thm:exu-picard-lindelof gereğince başka hiçbir çözüm onunla sonlu bir anda buluşmaz.
:::

::: answer chk:nwtn-central
1. $\mathbf{M} = (2, 0, 0) \times (0, 0.5, 0.5) = (0, -1, 1)$. @prop:nwtn-central-planar gereğince hareket $-y + z = 0$, yani $y = z$ düzlemindedir.
2. Alan $\pi ab = 8.995992$'dir ve $M/(2m) = 0.6$ hızıyla taranır, dolayısıyla süre $14.99332$, yani $T$ periyodudur.
3. $U_{\mathrm{eff}} = -1/r + 1/(2r^2)$ için $U_{\mathrm{eff}}' = 1/r^2 - 1/r^3$'tür ve bu $r = 1$'de sıfırdır. Oradaki çembersel yörüngede $E = U_{\mathrm{eff}}(1) = -1/2$'dir.
:::

::: answer chk:nwtn-two-body
1. $\mu = 1/2$. @eq:nwtn-bodies gereğince $\mathbf{x}_1 = \mathbf{x}/2$ ve $\mathbf{x}_2 = -\mathbf{x}/2$'dir.
2. Hafif cisim $-\frac34\mathbf{x}$'tedir ve $\lvert\mathbf{x}\rvert \le r_{\max} = 18/7$'dir. Demek ki en büyük uzaklığı $\frac34 \cdot \frac{18}{7} = 27/14 = 1.928571$'dir.
3. $\mu = 1/2$ ve $U' = 1/r^2$ ile @eq:nwtn-relative, $\mathbf{x}'' = -2\mathbf{x}/\lvert\mathbf{x}\rvert^3$ verir. $m_1 = 2$ için $\mu = 2/3$ ve $\mathbf{x}'' = -\frac32 \mathbf{x}/\lvert\mathbf{x}\rvert^3$'tür.
:::

::: answer chk:nwtn-kepler
1. $p = 1$, $e = \sqrt{1 - 1} = 0$, $a = 1/(2 \cdot 0.5) = 1$ ve $T = 2\pi$. Yörünge birim çemberdir.
2. $r_{\min} = a(1 - e) = 0.1a = 0.5$'tir, dolayısıyla $a = 5$, $r_{\max} = a(1 + e) = 9.5$ ve $T = 2\pi \cdot 5^{3/2} = 70.248$'dir.
3. Çember için $a = 2$ ve $T = 2\pi \cdot 2^{3/2} = 17.772$'dir. Öteki yörünge için $E = 0.845 - 1 = -0.155$'tir, dolayısıyla $a = 1/0.31 = 3.2258$ ve $T = 36.403$'tür. $T$, $a$ ile büyüdüğünden ikinci periyot daha uzundur.
:::

::: answer chk:nwtn-runge-lenz
1. $\mathbf{M} = (0, 0, 1)$ ve $\mathbf{x}' \times \mathbf{M} = (0, 1, 0) \times (0, 0, 1) = (1, 0, 0)$'dır, dolayısıyla $\mathbf{A} = \mathbf{0}$'dır. @cor:nwtn-orbit-from-a gereğince yörünge $r = p = 1$ çemberidir.
2. $\mathbf{M} = (0, 0, 1.6)$ ve $\mathbf{x}' \times \mathbf{M} = (2.56, 0, 0)$'dır, dolayısıyla $\mathbf{A} = (1.56, 0, 0)$ ve $e = 1.56$'dır; yörünge bir hiperboldür.
3. Hayır. $\omega = \sqrt2$ ile $\mathbf{x} = (\alpha\cos\omega t, \beta\sin\omega t, 0)$ hareketi $\mathbf{x}'' = -2\mathbf{x}$ denklemini çözer ve $\mathbf{M} = \alpha\beta\omega\mathbf{e}_3$'tür. O zaman $\mathbf{x}' \times \mathbf{M} = \alpha\beta\omega^2(\beta\cos\omega t, \alpha\sin\omega t, 0)$'dır. $t = 0$'da vektör $(\alpha\beta^2\omega^2 - k, 0, 0)$, $\omega t = \pi/2$'de ise $(0, \alpha^2\beta\omega^2 - k, 0)$'dır. Yalnızca $\alpha = \beta$ ise ikisi de sıfır olur. Demek ki $\alpha \ne \beta$ için hiçbir $k$ onu sabit yapmaz.
:::

::: answer chk:nwtn-kepler-equation
1. $\pi - e\sin\pi = \pi$ olduğundan $u = \pi$'dir ve çözüm @prop:nwtn-kepler-unique gereğince biriciktir. Nokta $(-a(1 + e), 0)$'dır; bu, $r = a(1 + e)$ ile en uzak noktadır.
2. @prop:nwtn-kepler-unique önermesinin simetrileri ve @ex:nwtn-kepler-quarter gereğince $u(-\pi/2) = -1.975289$ ve $u(5\pi/2) = 2\pi + 1.975289 = 8.258475$'tir.
3. $t_0 + T/2$ anında $\ell = nT/2 = \pi$'dir. 1. madde gereğince $u = \pi$'dir; bu, en uzak noktadır.
:::

## Alıştırmalar

::: solution exr:nwtn-center-of-mass
Toplam kütle $6$'dır. Demek ki $\mathbf{X}(0) = (1 \cdot (0, 0, 0) + 2 \cdot (3, 0, 0) + 3 \cdot (0, 2, 0))/6 = (1, 1, 0)$ ve $\mathbf{P} = (1, 0, 0) + (0, 2, 0) + (0, 0, 3) = (1, 2, 3)$'tür. Kapalı bir sistemde iç kuvvetler çiftler hâlinde gelir, dolayısıyla @prop:nwtn-momentum şunu verir:
$$ \mathbf{X}(t) = (1, 1, 0) + \frac{t}{6}(1, 2, 3) = \Bigl(1 + \frac{t}{6}, \ 1 + \frac{t}{3}, \ \frac{t}{2}\Bigr) . $$
:::

::: solution exr:nwtn-escape-speed
@ex:nwtn-escape gereğince $v_{\mathrm{esc}} = \sqrt{2k/(mr)} = \sqrt{1/2} = 0.707107$'dir. $1$ hızıyla başlayan harekette $E = \frac12 - \frac14 = \frac14 > 0$'dır, dolayısıyla yörüngesi bir hiperboldür ve $r \to \infty$ olur. O zaman $\frac12 v^2 = E + 1/r \to E$'dir, dolayısıyla hız $v_\infty = \sqrt{2E} = 0.707107$'ye gider. Genel olarak $v_\infty^2 = v^2 - v_{\mathrm{esc}}^2$'dir.
:::

::: solution exr:nwtn-circular-energy
@ex:nwtn-circular gereğince $k/r_0^2 = M^2/(mr_0^3)$ ve $v = M/(mr_0)$'dır. Demek ki $mv^2 = M^2/(mr_0^2) = k/r_0$'dır ve kinetik enerji $\frac12 mv^2 = k/(2r_0)$'dır. O zaman $E = k/(2r_0) - k/r_0 = -k/(2r_0) = U/2$'dir ve kinetik enerji $E - U = -E$'dir.
:::

::: solution exr:nwtn-equal-masses
@eq:nwtn-relative-gravity gereğince $\mathbf{x} = \mathbf{x}_1 - \mathbf{x}_2$, $\mathbf{x}'' = -2Gm\,\mathbf{x}/\lvert\mathbf{x}\rvert^3$ denklemine göre hareket eder. $\mathbf{X} = \mathbf{0}$ ile @eq:nwtn-bodies, $\mathbf{x}_1 = \mathbf{x}/2$ ve $\mathbf{x}_2 = -\mathbf{x}/2$ verir, dolayısıyla $\mathbf{x}$, yarıçapı $2R$ olan bir çember üzerinde dolanır. @prop:nwtn-third-law gereğince, $a = 2R$ ve $m_1 + m_2 = 2m$ ile,
$$ T = 2\pi\sqrt{\frac{(2R)^3}{2Gm}} = 4\pi\sqrt{\frac{R^3}{Gm}} . $$
:::

::: solution exr:nwtn-central-planar
Alan $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ üzerinde tanımlıdır, dolayısıyla $\mathbf{x}(t) \ne \mathbf{0}$'dır ve $r = \lvert\mathbf{x}\rvert$, $r' = \mathbf{x} \cdot \mathbf{x}'/r$ ile $C^1$ sınıfındandır. (A1, @exr:double-cross) gereğince $\mathbf{x} \times (\mathbf{x} \times \mathbf{x}') = (\mathbf{x} \cdot \mathbf{x}')\mathbf{x} - r^2\mathbf{x}'$'dür. $\mathbf{x} \times \mathbf{x}' = \mathbf{M}/m = \mathbf{0}$ olduğundan sol taraf $\mathbf{0}$'dır. Demek ki $\mathbf{x}' = (\mathbf{x} \cdot \mathbf{x}')\mathbf{x}/r^2$'dir. $\mathbf{w} = \mathbf{x}/r$ olsun. O zaman
$$ \mathbf{w}' = \frac{\mathbf{x}'}{r} - \frac{(\mathbf{x} \cdot \mathbf{x}')\mathbf{x}}{r^3} = \mathbf{0} . $$
Demek ki $\mathbf{w}$ sabit bir birim vektördür ve $\mathbf{x}(t) = r(t)\mathbf{w}$, $\mathbf{0}$'dan geçen, $\mathbf{w}$ yönündeki doğru üzerindedir.
:::

::: solution exr:nwtn-third-law
$M > 0$ ve $E < 0$ olsun. Yörünge $r = p/(1 + e\cos(\theta - \theta_0))$ elipsidir ve @eq:nwtn-m-polar gereğince açı artar. $r = r(\theta)$ ve $\theta' = M/(mr^2)$ olduğundan $(\mathbf{x}, \mathbf{x}')$ durumu $\theta$'nın bir fonksiyonudur. Demek ki hareket, ancak ve ancak $\theta$ açısı $2\pi$ kadar büyümüşse yinelenir ve bir $T$ periyodunda doğru parçası elipsin tamamını bir kez tarar. @cor:nwtn-areal gereğince $\pi ab = MT/(2m)$'dir. $b = \sqrt{ap}$ ve @eq:nwtn-p-e gereğince $M = \sqrt{mkp}$ ile,
$$ T = \frac{2\pi m a\sqrt{ap}}{\sqrt{mkp}} = 2\pi\sqrt{\frac{ma^3}{k}} . $$
:::

::: solution exr:nwtn-hyperbola
Burada $m = k = 1$, $E = 1.28 - 1 = 0.28$, $M = 1.6$, $p = 2.56$ ve $e = \sqrt{1 + 2 \cdot 0.28 \cdot 2.56} = \sqrt{2.4336} = 1.56$'dır. Uzakta $\frac12 v^2 \to E$ olur, dolayısıyla $v_\infty = \sqrt{0.56} = 0.748331$'dir ve çarpma parametresi $M/v_\infty = 2.138090$'dır.

Yörünge, $\lvert\theta\rvert < \theta_\infty$ için $r = 2.56/(1 + 1.56\cos\theta)$'dır; burada $\cos\theta_\infty = -1/1.56$'dır, dolayısıyla $\theta_\infty = 2.266630$'dur. $r \to \infty$ iken @eq:nwtn-polar-velocity içindeki hız vektörünün $r\theta' = M/(mr)$ bileşeni $0$'a gider, dolayısıyla hız vektörü $\pm\mathbf{e}_r$ boyunca yönelir. Nokta $-\mathbf{e}_r(-\theta_\infty) = \mathbf{e}_r(\pi - \theta_\infty)$ yönünde gelir ve $\mathbf{e}_r(\theta_\infty)$ yönünde gider. Bunların arasındaki açı $\chi = 2\theta_\infty - \pi$'dir, dolayısıyla $\sin(\chi/2) = -\cos\theta_\infty = 1/e$'dir. Burada $\chi = 1.391668$, yani $79.7367°$'dir.
:::

::: solution exr:nwtn-virial
$T = \frac12 m\lvert\mathbf{x}'\rvert^2$ kinetik enerji olsun. O zaman
$$ (m\,\mathbf{x} \cdot \mathbf{x}')' = m\lvert\mathbf{x}'\rvert^2 + \mathbf{x} \cdot m\mathbf{x}'' = 2T - k\frac{\mathbf{x} \cdot \mathbf{x}}{\lvert\mathbf{x}\rvert^3} = 2T + U . $$
Sol taraf periyodik bir fonksiyonun türevidir, dolayısıyla bir periyot üzerindeki ortalaması $0$'dır. Demek ki $2\langle T \rangle + \langle U \rangle = 0$'dır. $\langle T \rangle + \langle U \rangle = E$ ile birlikte bu, $\langle U \rangle = 2E$ ve $\langle T \rangle = -E$ verir. Örnek yörünge için $\langle U \rangle = -0.56$ ve $\langle T \rangle = 0.28$'dir.
:::

::: solution exr:nwtn-galilean-dimension
Önce $g' = g(s', \mathbf{u}', \mathbf{b}', R')$'yü, sonra $g = g(s, \mathbf{u}, \mathbf{b}, R)$'yi uygulayın:
$$ g(g'(t, \mathbf{x})) = (t + s + s', \ RR'\mathbf{x} + (R\mathbf{u}' + \mathbf{u})t + R\mathbf{b}' + \mathbf{u}s' + \mathbf{b}) . $$
Demek ki çarpımın parametreleri $(s + s', \mathbf{u} + R\mathbf{u}', \mathbf{b} + R\mathbf{b}' + \mathbf{u}s', RR')$'dür. @prop:nwtn-galilean-structure önermesinin ispatındaki ters $(t - s, R^{\mathsf T}\mathbf{x} - R^{\mathsf T}\mathbf{u}t + R^{\mathsf T}(\mathbf{u}s - \mathbf{b}))$'dir ve parametreleri $(-s, -R^{\mathsf T}\mathbf{u}, R^{\mathsf T}(\mathbf{u}s - \mathbf{b}), R^{\mathsf T})$'dir.

@prop:nwtn-galilean-structure gereğince $\mathbb{R} \times \mathbb{R}^3 \times \mathbb{R}^3 \times O(3)$'ten grubun üzerine giden parametre dönüşümü birebir örtendir. $n = 3$ ile (G4, @prop:sie-orthogonal-group) gereğince $O(3)$, $3$ boyutlu bir manifolddur. Demek ki grup, aktarılan yapıyla, $1 + 3 + 3 + 3 = 10$ boyutlu bir manifolddur. Yukarıdaki formüller parametrelerin elemanlarının polinomlarıdır, dolayısıyla çarpım ve ters pürüzsüzdür.
:::

::: solution exr:nwtn-quartic
Hareket $\pm1$'de geri döner ve @eq:nwtn-period, simetriyle birlikte, @chk:nwtn-one-degree içindeki gibi $T = 4\sqrt2\int_0^1 dx/\sqrt{1 - x^4}$ verir. $1 - x^4 = (1 - x^2)(1 + x^2)$ yazın ve $0 \le \varphi \le \pi/2$ ile $x = \cos\varphi$ koyun. O zaman $dx = -\sin\varphi \, d\varphi$ ve $\sqrt{1 - x^2} = \sin\varphi$'dir, dolayısıyla
$$ \int_0^1 \frac{dx}{\sqrt{1 - x^4}} = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 + \cos^2\varphi}} = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{2 - \sin^2\varphi}} = \frac{1}{\sqrt2} K\Bigl(\frac{1}{\sqrt2}\Bigr) . $$
Demek ki $T = 4K(1/\sqrt2)$'dir. $\sin(\pi/4) = 1/\sqrt2$ olduğundan bu, @prop:nwtn-pendulum-period önermesindeki $T(\pi/2) = 7.416299$'dur.
:::

::: solution exr:nwtn-runge-lenz
$r = \lvert\mathbf{x}\rvert$ olsun, dolayısıyla $r' = \mathbf{x} \cdot \mathbf{x}'/r$'dir. @prop:nwtn-central-planar gereğince $\mathbf{M}$ sabittir, dolayısıyla $(\mathbf{x}' \times \mathbf{M})' = \mathbf{x}'' \times \mathbf{M}$'dir. $\mathbf{x}'' = -k\mathbf{x}/(mr^3)$ ve (A1, @exr:double-cross) ile
$$ \mathbf{x}'' \times \mathbf{M} = -\frac{k}{r^3}\,\mathbf{x} \times (\mathbf{x} \times \mathbf{x}') = -\frac{k}{r^3}\bigl((\mathbf{x} \cdot \mathbf{x}')\mathbf{x} - r^2\mathbf{x}'\bigr) = \frac{k\,\mathbf{x}'}{r} - \frac{k(\mathbf{x} \cdot \mathbf{x}')\mathbf{x}}{r^3} . $$
Ayrıca
$$ \Bigl(k\frac{\mathbf{x}}{r}\Bigr)' = \frac{k\,\mathbf{x}'}{r} - \frac{k\,r'\mathbf{x}}{r^2} = \frac{k\,\mathbf{x}'}{r} - \frac{k(\mathbf{x} \cdot \mathbf{x}')\mathbf{x}}{r^3} . $$
İki türev aynıdır, dolayısıyla $\mathbf{A}' = \mathbf{0}$'dır.
:::

::: solution exr:nwtn-pendulum-elliptic
Her $\varphi \in (0, \pi/2]$ için @eq:nwtn-k integrandı $k$'ye göre kesin artandır ve $k > 0$ için $1$'den büyüktür. Demek ki $K$ artandır ve $0 < k < 1$ için $K(k) > \pi/2$'dir. $\sin(A/2)$, $(0, \pi)$ üzerinde artan olduğundan $T$ artandır ve $T(A) > 4 \cdot \pi/2 = 2\pi$'dir.

$k' = \sqrt{1 - k^2}$ olsun. O zaman $[0, \pi/2]$ üzerinde $1 - k^2\sin^2\varphi = \cos^2\varphi + k'^2\sin^2\varphi \le (\cos\varphi + k'\sin\varphi)^2$'dir. Demek ki her $\delta \in (0, \pi/2)$ için
$$ K(k) \ge \int_0^{\pi/2 - \delta} \frac{d\varphi}{\cos\varphi + k'\sin\varphi} \to \int_0^{\pi/2 - \delta} \frac{d\varphi}{\cos\varphi} \quad (k \to 1) . $$
Sağ taraf, $\log(\sec\varphi + \tan\varphi)$'nin $\pi/2 - \delta$'daki değeridir ve küçük $\delta$ için istediğimiz kadar büyüktür. Demek ki $k \to 1$ iken $K(k) \to \infty$ ve $A \to \pi$ iken $T(A) \to \infty$ olur.

$0 \le s \le \frac12$ için Taylor formülü, $0 \le R(s) \le \frac38 (\frac12)^{-5/2} s^2 \le 3s^2$ ile $(1 - s)^{-1/2} = 1 + s/2 + R(s)$ verir. $s = k^2\sin^2\varphi$ ve $\int_0^{\pi/2}\sin^2\varphi \, d\varphi = \pi/4$ ile
$$ K(k) = \frac{\pi}{2}\Bigl(1 + \frac{k^2}{4}\Bigr) + O(k^4) . $$
$k^2 = \sin^2(A/2) = A^2/4 + O(A^4)$ olduğundan $T(A) = 4K = 2\pi(1 + A^2/16) + O(A^4)$'tür.
:::

::: solution exr:nwtn-rosette
Burada $U(1/u) = -ku + cu^2$'dir, dolayısıyla $\frac{d}{du}U(1/u) = -k + 2cu$'dur ve @eq:nwtn-binet-general, $\ddot u + u = mk/M^2 - 2mcu/M^2$, yani $\gamma > 0$ ile $\ddot u + \gamma^2 u = mk/M^2$ verir. Çözümleri şunlardır:
$$ u = \frac{mk}{M^2\gamma^2} + C\cos\bigl(\gamma(\theta - \theta_0)\bigr) , \qquad C \ge 0 . $$
$C > 0$ için $u$, $j$ tam sayılarıyla $\theta = \theta_0 + 2\pi j/\gamma$'da en büyük, $r$ ise en küçüktür. Demek ki bir en yakın noktadan bir sonrakine açı $2\pi/\gamma$ kadar büyür ve en yakın nokta her turda $2\pi/\gamma - 2\pi$ kadar döner.

@fig:nwtn-rosette içinde $m = k = 1$, $c = -0.05$ ve $M = 1.2$'dir. Demek ki $\gamma^2 = 1 - 0.1/1.44 = 67/72$ ve $mk/(M^2\gamma^2) = 1/1.34 = 50/67$'dir. Başlangıçta $u = 1$ ve $\dot u = -(m/M)r' = 0$'dır, dolayısıyla $\theta_0 = 0$ ve $C = 17/67$'dir. En küçük $u$, $33/67$'dir, dolayısıyla $r_{\max} = 67/33 = 2.030303$'tür. Dönme $2\pi\sqrt{72/67} - 2\pi = 0.230229$'dur. $72 \cdot 67 = 4824$, $69^2$ ile $70^2$'nin kesin olarak arasında bulunduğundan $\sqrt{72/67} = \sqrt{4824}/67$ irrasyoneldir.
:::

::: solution exr:nwtn-kepler-contraction
Ortalama değer teoremi gereğince $\lvert\sin u - \sin v\rvert \le \lvert u - v\rvert$'dir, dolayısıyla $\lvert\varphi(u) - \varphi(v)\rvert \le e\lvert u - v\rvert$'dir. O zaman $\lvert u_{j+1} - u_j\rvert \le e^j\lvert u_1 - u_0\rvert$'dır ve $i < j$ için
$$ \lvert u_j - u_i\rvert \le \frac{e^i}{1 - e}\lvert u_1 - u_0\rvert . $$
Demek ki $(u_j)$, limiti $L$ olan bir Cauchy dizisidir. Süreklilik gereğince $\varphi(L) = L$, yani $L - e\sin L = \ell$'dir ve @prop:nwtn-kepler-unique gereğince $L = u^*$'dır. Ayrıca $\lvert u_j - u^*\rvert = \lvert\varphi(u_{j-1}) - \varphi(u^*)\rvert \le e^j\lvert u_0 - u^*\rvert$'dır. $u_0 = \ell$ için $\lvert\ell - u^*\rvert = e\lvert\sin u^*\rvert \le e$'dir, dolayısıyla $\lvert u_j - u^*\rvert \le e^{j+1}$'dir.

$e = 0.44$ için $0.44^{j+1} \le 10^{-12}$, $j + 1 \ge 12/\log_{10}(1/0.44) = 33.66$ gerektirir, dolayısıyla $j = 33$ adım gerekir. @ex:nwtn-kepler-quarter örneğinde hata $15$ adımdan sonra $10^{-12}$'nin altındadır, çünkü kökün yakınında çarpan $e\lvert\cos u^*\rvert = 0.173$'tür.
:::

::: solution exr:nwtn-bertrand
1. $M > 0$ olsun. @prop:nwtn-effective-potential gereğince, $r$, $r_{\min}$'den $r_{\max}$'a büyürken $d\theta/dr = \theta'/r' = (M/r^2)/\sqrt{2(E - U_{\mathrm{eff}}(r))}$'dir. $x = M/r$ koyun; böylece $dx = -M\,dr/r^2$ ve $U_{\mathrm{eff}}(M/x) = W(x)$ olur. En yakın noktadan en uzak noktaya olan açı $\int_{x_1}^{x_2} dx/\sqrt{2(E - W(x))}$'tir ve zamandaki simetri gereğince dönüş yolu aynı açıyı alır.

2. Yarıçapı $r$ olan bir çember için $x_0 = M/r$'de $W'(x_0) = 0$'dır. Şimdi $W'(x) = x - (M/x^2)U'(M/x)$'tir, dolayısıyla $x_0^3 = MU'(r)$ ve $U'(r) > 0$'dır. Sonra $W''(x) = 1 + (2M/x^3)U' + (M^2/x^4)U''$'dür. $M/x_0^3 = 1/U'(r)$ ve $M^2/x_0^4 = r/U'(r)$ ile
$$ W''(x_0) = \frac{3U'(r) + rU''(r)}{U'(r)} . $$
Kütle $1$ ile @eq:nwtn-period gereğince $\Phi$, $y'' = -W'(y)$'nin, enerjisi $E$ olan hareketinin periyodudur. $W''(x_0) > 0$ ve $E \to W(x_0)$ için, işareti $x - x_0$'ın işareti olmak üzere $u = \pm\sqrt{2(W - W(x_0))}$ koyun. Bu, $x_0$ yakınında pürüzsüz bir koordinattır ve $x_0$'da $du/dx = \sqrt{W''(x_0)}$'dır. $u = \sqrt{2(E - W(x_0))}\sin\varphi$ ile $\Phi = 2\int_{-\pi/2}^{\pi/2} (dx/du)\,d\varphi \to 2\pi/\sqrt{W''(x_0)} = \Phi_c$ olur.

3. Madde 2 her $r > 0$'da gerekir, bu yüzden önce her yarıçapta, $W''(x_0) > 0$ olan kararlı bir çember bulunduğunu gösteriyoruz. Verilene göre var olan, $M > 0$ olan ve çember olmayan sınırlı bir yörünge alın. Kapalıdır, dolayısıyla $x_1 < x_2$'dir ve bunların arasında $W < E$'dir. Demek ki $W$, $[x_1, x_2]$ üzerindeki en küçük değeri $W_0$'ı içerideki bir $x_0$ noktasında alır ve $W'(x_0) = 0$'dır. $W''(x_0) = 0$ olduğunu varsayın. Taylor formülü gereğince $x_0$ yakınında $W(x) - W_0 \le C|x - x_0|^3$'tür. $W_0$'ın biraz üstünde bir $E'$ ve $\delta = ((E' - W_0)/C)^{1/3}$ alın. $(x_1', x_2')$, $x_0$'ın etrafında $W < E'$ olan aralık olsun; bu aralık $(x_0 - \delta, x_0 + \delta)$'yı içerir. Bir uçta $W' = 0$ ise, bu aralıkta enerjisi $E'$ olan bir yörünge sınırlıdır, bir çembere yaklaşır ve kapanmaz. Demek ki iki uçta da $W' \ne 0$'dır ve 1. madde $\Phi \ge 4\delta/\sqrt{2(E' - W_0)}$ verir. $E' \to W_0$ iken bu $\infty$'a gider, ama $\Phi$ sabittir. Demek ki $W''(x_0) > 0$'dır.

Şimdi $G$, $U'(r) > 0$ ve $3U'(r) + rU''(r) > 0$ olan bütün $r > 0$'ların kümesi olsun. $M^2 = r^3U'(r)$ ile bunlar kararlı çemberlerin yarıçaplarıdır, dolayısıyla $G$ açıktır ve $M/x_0$'ı içerir. 2. madde gereğince $G$ üzerinde $\Phi_c = \Phi$'dir. $c > 0$ sabitiyle $\Phi = 2\pi c$ olsun. O zaman $G$ üzerinde $U'/(3U' + rU'') = c^2$'dir, dolayısıyla $\alpha = 1/c^2 - 2 > -2$ ile $rU''/U' = \alpha - 1$'dir. $I$, $G$'nin $M/x_0$'ı içeren aralığı olsun. $I$ üzerinde $(\log U')' = (\alpha - 1)/r$ ve $C > 0$ ile $U' = Cr^{\alpha - 1}$'dir. $I$'nin $0 < r_2 < \infty$ olan bir $r_2$ ucu olduğunu varsayın. Süreklilik gereğince $r_2$'de $U'(r_2) = Cr_2^{\alpha - 1} > 0$ ve $3U' + rU'' = (\alpha + 2)U' > 0$'dır. Demek ki $r_2 \in G$'dir ve bu, $I$'nin bir ucu için olanaksızdır. Demek ki $I$, $r > 0$ yarı doğrusunun tamamıdır. $\alpha \ne 0$ için, bir sabit farkıyla, $a = C/\alpha$ ile $U = ar^\alpha$'dır. $\alpha = 0$ için, bir sabit farkıyla, $U = C\log r$'dir. Her iki durumda da $U'/(3U' + rU'') = 1/(\alpha + 2)$'dir.

4. $\alpha > 0$ olsun, dolayısıyla $a > 0$ ve $W(x) = x^2/2 + aM^\alpha x^{-\alpha}$'dır. $E \to \infty$ iken $x_2 \to \infty$ ve $x_1 \to 0$ olur. $x = x_2 y$ koyun. O zaman $\varepsilon = 2aM^\alpha x_2^{-\alpha - 2} \to 0$ ile $2(E - W) = x_2^2\bigl((1 - y^2) - \varepsilon(y^{-\alpha} - 1)\bigr)$'dir. $g(y) = (1 - y^2) - \varepsilon(y^{-\alpha} - 1)$ koyun; böylece $y_1 = x_1/x_2$ ile $\Phi = 2\int_{y_1}^1 dy/\sqrt{g(y)}$ olur. Burada $g$ içbükeydir ve $g(y_1) = g(1) = 0$'dır. Bir $\delta \in (0, 1)$ sabit tutun. Küçük $\varepsilon$ için $g(\delta) > 0$'dır, dolayısıyla $y_1 < \delta$ ve $[y_1, \delta]$ üzerinde $g(y) \ge g(\delta)(y - y_1)/(\delta - y_1)$'dir. Demek ki $\int_{y_1}^\delta dy/\sqrt{g} \le 2\delta/\sqrt{g(\delta)}$'dır ve bu, $2\delta/\sqrt{1 - \delta^2}$'ye gider. $[\delta, 1]$ üzerinde $(y^{-\alpha} - 1)/(1 - y)$ oranı sınırlıdır. Demek ki orada düzgün olarak $g(y)/(1 - y^2) \to 1$ ve $\int_\delta^1 dy/\sqrt{g} \to \int_\delta^1 dy/\sqrt{1 - y^2}$ olur. Şimdi $\delta \to 0$ olsun. O zaman $\Phi \to 2\int_0^1 dy/\sqrt{1 - y^2} = \pi$ olur.

$-2 < \alpha < 0$ ve $\beta = -\alpha$ olsun, dolayısıyla $b > 0$ ile $U = -br^{-\beta}$ ve $W(x) = x^2/2 - bM^{-\beta}x^\beta$'dır. Sınırlı yörüngeler için $\min W < E < 0$'dır. $E$ alttan $0$'a giderken $x_1 \to 0$ ve $x_2^{2 - \beta} \to 2bM^{-\beta}$ olur. $x = x_2 y$ ile $2(E - W) = x_2^2 g(y)$'dir; burada $g(y) = \eta y^\beta - y^2 - (\eta - 1)$ ve $\eta = 2bM^{-\beta}x_2^{\beta - 2} \to 1$'dir. $z = y^\beta$ cinsinden $G(z) = \eta z - z^{2/\beta} - (\eta - 1)$, $2/\beta > 1$ olduğundan içbükeydir. $z_1 = y_1^\beta$'da ve $1$'de sıfırdır. Bir $\delta \in (0, 1)$ sabit tutun. Yukarıdaki gibi, $1$'e yakın $\eta$ için $z_1 < \delta$ ve $[z_1, \delta]$ üzerinde $G(z) \ge G(\delta)(z - z_1)/\delta$'dır. $\gamma = 1/\beta - 1 > -1/2$ koyun; böylece $dy = z^\gamma dz/\beta$ olur. O zaman $\int dy/\sqrt{g}$'nin $z \in [z_1, \delta]$ olan parçası en çok $\beta^{-1}\sqrt{\delta/G(\delta)}\int_{z_1}^\delta z^\gamma(z - z_1)^{-1/2}\,dz \le C_\beta\,\delta^{1/\beta}/\sqrt{G(\delta)}$'dır. Burada $G(\delta) \to \delta - \delta^{2/\beta}$ ve $1/\beta > 1/2$'dir, dolayısıyla $\delta \to 0$ iken bu sınır $0$'a gider. $\gamma \ge 0$ için $z^\gamma \le \delta^\gamma$ ve $\gamma < 0$ için $z^\gamma \le (z - z_1)^\gamma$ olduğundan $C_\beta$ sabiti $z_1$'e bağlı değildir. $y \ge \delta^{1/\beta}$ için düzgün olarak $g(y)/(1 - y) \to (y^\beta - y^2)/(1 - y)$ olur. Bu limit pozitiftir ve $y = 1$'deki değeri $2 - \beta$'dır. Demek ki, $\alpha > 0$ için olduğu gibi, $\Phi$ limitin integraline gider. $s = y^{(2 - \beta)/2}$ koyun. O zaman
$$ \Phi \to 2\int_0^1 \frac{dy}{\sqrt{y^\beta - y^2}} = \frac{4}{2 - \beta}\int_0^1 \frac{ds}{\sqrt{1 - s^2}} = \frac{2\pi}{2 + \alpha} . $$
$\Phi$ sabit ve $\Phi_c$'ye eşit olduğundan şunları elde ederiz: $\alpha > 0$ için $\pi = 2\pi/\sqrt{\alpha + 2}$, $\alpha = 2$ verir. $\alpha < 0$ için $2\pi/(2 + \alpha) = 2\pi/\sqrt{2 + \alpha}$, $\alpha = -1$ verir, dolayısıyla $k = -a > 0$ ile $U = -k/r$'dir. $U = C\log r$ için $\Phi = \Phi_c = 2\pi/\sqrt2$'dir; bu, $2\pi$'nin irrasyonel bir katıdır, dolayısıyla yörüngeler kapanmaz. 3. maddede verilmiş kabul edilen olgularla bu, @thm:nwtn-bertrand teoremini ispatlar.
:::

::: solution exr:nwtn-newton-areas
1. İki kural ve @prop:cross-rules gereğince $\mathbf{x}_{j+1} \times \mathbf{v}_{j+1} = \mathbf{x}_{j+1} \times (\mathbf{v}_j + c_{j+1}\mathbf{x}_{j+1}) = \mathbf{x}_{j+1} \times \mathbf{v}_j = (\mathbf{x}_j + h\mathbf{v}_j) \times \mathbf{v}_j = \mathbf{x}_j \times \mathbf{v}_j$'dir. $\mathbf{0}\mathbf{x}_j\mathbf{x}_{j+1}$ üçgeninin alanı $\frac12\lvert\mathbf{x}_j \times h\mathbf{v}_j\rvert$'dir ve bütün $j$'ler için aynıdır.

2. $S$ merkez olsun ve cisim $h$ süresinde $A$'dan $B$'ye gitsin. İtme olmasaydı, aynı doğru üzerinde $Bc = AB$ olan $c$'ye kadar giderdi. $SAB$ ve $SBc$ üçgenlerinin tabanları aynı doğru üzerinde ve eşit, tepeleri de aynı $S$ noktasıdır, dolayısıyla alanları eşittir. $B$'deki itme $BS$ boyuncadır, dolayısıyla cisim, $cC$'nin $SB$'ye paralel olduğu bir $C$ noktasına gider. $SBC$ ve $SBc$ üçgenlerinin ortak tabanı $SB$'dir, $C$ ve $c$ de ona paralel bir doğru üzerindedir. Demek ki yükseklikleri ve alanları eşittir. Demek ki $SAB$ ve $SBC$'nin alanları eşittir ve her adım için böyle sürer.

3. @eq:nwtn-torque gereğince $\mathbf{x} \times \mathbf{F} = \mathbf{M}' = \mathbf{0}$'dır. (A1, @exr:double-cross) gereğince $\mathbf{0} = \mathbf{x} \times (\mathbf{x} \times \mathbf{F}) = (\mathbf{x} \cdot \mathbf{F})\mathbf{x} - \lvert\mathbf{x}\rvert^2\mathbf{F}$'dir. Demek ki $\mathbf{F} = (\mathbf{x} \cdot \mathbf{F}/\lvert\mathbf{x}\rvert^2)\,\mathbf{x}$, $\mathbf{x}$'e paraleldir.
:::

::: solution exr:nwtn-compute
`OrbitElements(1, 1, x0, v0)`, $T = 14.993321$ döndürür. `Newton(1)` alanıyla `Step`'in on periyodu, hesap boyunca $\mathbf{A}$ ve $E$'deki şu en büyük değişimleri ve sonunda başlangıca olan şu uzaklığı verir:

| $h$ | $\mathbf{A}$'daki değişim | $E$'deki değişim | başlangıca uzaklık |
| --- | --- | --- | --- |
| $T/1000$ | $2.0 \times 10^{-8}$ | $5.0 \times 10^{-10}$ | $3.4 \times 10^{-7}$ |
| $T/4000$ | $7.8 \times 10^{-11}$ | $1.1 \times 10^{-12}$ | $9.1 \times 10^{-10}$ |

$h$ dörtte birine indiğinde üç hata $256$, $456$ ve $377$ çarpanlarıyla küçülür. @alg:foe-rk4 gibi, mertebesi $4$ olan bir yöntem için beklenen çarpan $4^4 = 256$'dır; enerji ve uzaklık burada biraz daha iyidir. Paketin `TestTenPeriods` testi iki satırı da kontrol eder.
:::

::: solution exr:nwtn-lean-torque
`crossProduct x` dönüşümü doğrusaldır, dolayısıyla `map_smul`, `crossProduct x (c • x)`'i `c • crossProduct x x`'e dönüştürür. Sonra `cross_self` `c • 0`'ı, `smul_zero` da `0`'ı verir.

```lean
example (x : Fin 3 → ℝ) (c : ℝ) : crossProduct x (c • x) = 0 := by
  rw [map_smul, cross_self, smul_zero]
```
:::
