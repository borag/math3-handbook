---
title: "Yeniden Kepler problemi"
source: content/C8-classical-mechanics/09-hamilton-jacobi/05-hjac-kepler.md
source_hash: "b580c4a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, Kepler problemini Runge-Lenz vektörüyle çözdü (@thm:nwtn-runge-lenz). Şimdi onu uzayda değişkenlere ayırmayla çözüyor ve altı değişkenden beşinin sabit olduğu kanonik koordinatlar elde ediyoruz [@goldsteinpoolesafko2002, Bölüm 10].

## Küresel koordinatlar

$k > 0$ ile $U = -k/r$ olsun ve $\vartheta$ açısı $x_3$ ekseninden ölçülmek üzere $(r, \vartheta, \varphi)$ küresel koordinatlarını kullanın. Hamilton fonksiyonu bir zincirdir (@prop:hjac-separation):
$$ H = \frac1{2m}\Bigl( p_r^2 + \frac{H_2}{r^2} \Bigr) - \frac kr , \qquad H_2 = p_\vartheta^2 + \frac{H_3^2}{\sin^2\vartheta} , \qquad H_3 = p_\varphi . $$ {#eq:hjac-spherical}
Burada $H_3$, $\mathbf{M}$ açısal momentumunun $M_3$ bileşenidir ve $H_2 = \lvert\mathbf{M}\rvert^2$'dir. İkinci iddia geçerlidir, çünkü @prop:cross-orthogonal gereğince $\lvert\mathbf{p}\rvert^2 = p_r^2 + \lvert\mathbf{M}\rvert^2/r^2$'dir. Parametre olarak $E$, $M = \lvert\mathbf{M}\rvert$ ve $M_3$'ü alırız. Şunu varsayın:
$$ \lvert M_3 \rvert < M , \qquad -\frac{mk^2}{2M^2} < E < 0 . $$ {#eq:hjac-kepler-domain}
Demek ki yörünge, $0 < e < 1$ olan bir elipstir ve düzlemi $x_3 = 0$ düzlemi değildir. Hareketin $x_3 = 0$ düzlemini yukarı doğru kestiği nokta çıkış düğümüdür. $\iota$ eğiklik olsun; $\cos\iota = M_3/M$ ve $0 < \iota < \pi$'dir.

Çıkış düğümünde $\vartheta$ azalır, dolayısıyla orada $p_\vartheta < 0$'dır. $r_{\min}$ alt dönüş noktası olsun ve
$$ S = M_3\varphi + \int_\vartheta^{\pi/2}\sqrt{M^2 - \frac{M_3^2}{\sin^2s}}\,ds + \int_{r_{\min}}^r\sqrt{2mE + \frac{2mk}s - \frac{M^2}{s^2}}\,ds . $$ {#eq:hjac-kepler-s}

::: proposition prop:hjac-kepler (Kepler probleminin tam integrali) {lean="none: the integrals from the turning points are in Lean, but the angles of the orbit in space are not worked out there"}
@eq:hjac-kepler-domain, $p_r > 0$ ve $p_\vartheta < 0$ koşullarının geçerli olduğu küme üzerinde $S$ fonksiyonu, $(E, M, M_3)$ parametreleriyle bir tam integraldir. $u$ eksantrik anomali olsun ve $f$, en yakın noktadan cisme, merkezde ölçülen açı olsun. $\psi$, çıkış düğümünden cisme olan açı ve $h$, $x_1$ ekseninden düğüme olan açı olsun. O zaman
$$ \frac{\partial S}{\partial E} = \frac T{2\pi}(u - e\sin u) , \qquad \frac{\partial S}{\partial M} = \psi - f , \qquad \frac{\partial S}{\partial M_3} = h . $$ {#eq:hjac-kepler-derivatives}
:::

::: proof
@prop:hjac-separation gereğince $S$ bir tam integraldir ve @lem:hjac-turning gereğince integrallerin içinde türev alabiliriz.

*Yarıçap.* $0 < u < \pi$ ile $r = a(1 - e\cos u)$ yazın. @eq:hjac-kepler-s içindeki son kök $w_r = \sqrt{mk/a}\;ae\sin u/r$'dir, çünkü karesinin sıfırları $a(1 \pm e)$'dir. İkinci integral için $v = 1/r$ koyun ve $2mE + 2mkv - M^2v^2 = \frac{m^2k^2}{M^2}\bigl( e^2 - (\frac{M^2v}{mk} - 1)^2 \bigr)$ eşitliğini kullanın. $r_{\min}$'den $r$'ye integraller şunlardır:
$$ \int\frac{m\,dr}{w_r} = \sqrt{\frac{ma^3}k}\,(u - e\sin u) , \qquad \int\frac{M\,dr}{r^2w_r} = \arccos\Bigl( \frac1e\Bigl( \frac{M^2}{mkr} - 1 \Bigr) \Bigr) . $$ {#eq:hjac-true-anomaly}
@prop:nwtn-third-law gereğince kök $T/(2\pi)$'dir ve koniğin denklemi gereğince (@thm:nwtn-kepler-orbit) ikinci integral $f$'dir.

*Açılar.* @exr:hjac-central gereğince $\vartheta$ üzerinden integralin türevi $M$'ye göre $\psi$, $M_3$'e göre $-(\varphi - h)$'dir. Demek ki $\partial S/\partial M = \psi - f$ ve $\partial S/\partial M_3 = h$'dir.
:::

Şimdi @thm:hjac-jacobi hareket hakkında her şeyi verir. İkinci ve üçüncü fonksiyon sabittir: en yakın noktaya giden yön ve düğüm hareket etmez. Birinci fonksiyon $t + \text{sabit}$'tir; bu, Kepler denklemi olan @prop:nwtn-kepler-equation önermesidir. @fig:hjac-kepler bunu Newton denkleminin sayısal bir çözümüyle karşılaştırıyor.

::: figure fig:hjac-kepler {fig=c8-hjac-kepler width=0.75}
Örnek yörünge. Eğri, Newton denkleminin bir Runge-Kutta çözümüdür. Noktalar, @eq:hjac-substitution içindeki $s$'nin eşit adımları için, @eq:hjac-central-motion integrallerinden gelir. İkisinin de dış merkezliği $e = 0.44$'tür. $U = -1/r$ için $s$ değişkeni $u$ eksantrik anomalisidir.
:::

## Delaunay değişkenleri

$E$'ye göre türev her periyotta $T$ kadar büyür. $E$'den daha iyi bir parametre onu, $2\pi$ kadar büyüyen bir açıya dönüştürür.

::: definition def:hjac-delaunay (Delaunay değişkenleri) {lean="none: it needs the angles of the orbit in space from the complete integral of the Kepler problem, which is not in Lean"}
$\mathcal{D}$, Kepler probleminin $0 < e < 1$ ve $\lvert M_3 \rvert < M$ olan $(\mathbf{x}, \mathbf{p})$ durumlarının kümesi olsun. $\mathcal{D}$'deki bir durumun **Delaunay değişkenleri** (Delaunay variables) şu üç momentum
$$ \Lambda = \sqrt{mka} , \qquad M = \lvert\mathbf{M}\rvert , \qquad M_3 , $$ {#eq:hjac-delaunay}
ve $2\pi$ modülünde üç açıdır. Ortalama anomali $\ell = 2\pi(t - t_0)/T$'dir; burada $t_0$, en yakın noktada olunan bir andır. $g$ açısı yörünge düzleminde çıkış düğümünden en yakın noktaya, $h$ ise $x_1$ ekseninden çıkış düğümüne gider.
:::

Astronomide momentumlar $L$, $G$ ve $H$ ile yazılır. Burada $L$ Lagranjiyen, $H$ ise Hamilton fonksiyonudur, bu yüzden başka harfler kullanıyoruz.

::: proposition prop:hjac-delaunay (Delaunay dönüşümü kanoniktir) {lean="none: it needs the complete integral of the Kepler problem, which is not in Lean"}
$(\mathbf{x}, \mathbf{p}) \mapsto (\ell, g, h, \Lambda, M, M_3)$ dönüşümü, $d\ell \wedge d\Lambda + dg \wedge dM + dh \wedge dM_3$ formuyla, $\mathcal{D}$'den $(\mathbb{R}/2\pi\mathbb{Z})^3 \times \{0 < M < \Lambda, \lvert M_3 \rvert < M\}$ üzerine bir kanonik difeomorfizmadır. Bu değişkenlerde
$$ H = -\frac{mk^2}{2\Lambda^2} , \qquad \ell' = \frac{mk^2}{\Lambda^3} = \frac{2\pi}T , $$ {#eq:hjac-delaunay-h}
ve öteki beş değişken sabittir.
:::

::: proof
$E = -k/(2a)$'dan $H$'yi elde ederiz. Türevi olan $mk^2/\Lambda^3 = \sqrt{k/(ma^3)}$, $2\pi/T$'dir.

*$p_r > 0$ ve $p_\vartheta < 0$ olan yerde.* $S$'de $E = -mk^2/(2\Lambda^2)$ koyun. Sonuç, yeni momentumları $\Lambda$, $M$, $M_3$ olan bir üreteç fonksiyondur. @eq:hjac-kepler-derivatives ve zincir kuralı gereğince bunlara göre türevleri $u - e\sin u = \ell$, $\psi - f = g$ ve $h$'dir. Demek ki $\Delta$ diyeceğimiz dönüşüm, @prop:hjac-generating gereğince orada kanoniktir.

*Her yerde.* $\Delta$ dönüşümü $\mathcal{D}$ üzerinde pürüzsüzdür. Gerçekten de $e\cos u = 1 - r/a$, $e\sin u = \mathbf{x} \cdot \mathbf{p}/\Lambda$ ve $e > 0$, $u$'yu ve $\ell$'yi pürüzsüz kılar. $g$ ve $h$ açıları, pürüzsüz ve $0$ olmayan vektörler arasındaki açılardır. $\sigma$, geri çekilen form ile $\omega$'nın farkı olsun. $H$'nin akışı $\omega$'yı korur. $\Delta$ dönüşümü bu akışı $\ell \mapsto \ell + 2\pi s/T(\Lambda)$'ya, yani @eq:hjac-delaunay-h fonksiyonunun akışına taşır; bu akış yeni formu korur. Demek ki $H$'nin akışı $\sigma$'yı korur. $g \ne \pi/2$ ise yörüngenin bir yerinde $0 < f < \pi$ ve $\cos(f + g) > 0$, yani $p_r > 0$ ve $p_\vartheta < 0$'dır. Orada $\sigma = 0$'dır, dolayısıyla bütün yörünge boyunca $\sigma = 0$'dır. Durumun $\mathbf{M}$ etrafında küçük bir dönmesi $g$'yi değiştirir, dolayısıyla $g = \pi/2$ olan durumların iç noktası yoktur. $\sigma$ da süreklidir. Demek ki $\mathcal{D}$ üzerinde $\sigma = 0$'dır.

Bir kanonik dönüşüm bir yerel difeomorfizmadır. Altı değer elipsi, elipsin uzaydaki yerini ve cismin onun üzerindeki yerini belirler ve verilen kümedeki her değer ortaya çıkar. Demek ki $\Delta$ birebir örtendir, dolayısıyla bir difeomorfizmadır.
:::

::: pitfall pit:hjac-delaunay (Değişkenlerin bozulduğu yer)
Çembersel bir yörünge için en yakın nokta yoktur ve $\ell$ ile $g$ tanımlı değildir. Yörünge $x_3 = 0$ düzleminde yatıyorsa düğüm yoktur ve $g$ ile $h$ tanımlı değildir. Bu düzlemde, $\mathbf{M} = M\mathbf{e}_3$, $0 < M < \Lambda$ olan hareket için $(\ell, \Lambda)$ ve $(\varpi, M)$ çiftlerini kullanın; burada $\varpi$, $x_1$ ekseninden en yakın noktaya olan açıdır. İspat onlar için $S = M\theta + \int w_r\,dr$ ile işler.
:::

::: algorithm alg:hjac-delaunay (Bir konum ve bir momentumdan Delaunay değişkenleri)
1. girdi: $m > 0$, $k > 0$, $\mathbf{x} \ne \mathbf{0}$ olan bir $(\mathbf{x}, \mathbf{p})$ durumu
2. $E = \lvert\mathbf{p}\rvert^2/(2m) - k/\lvert\mathbf{x}\rvert$, $\mathbf{M} = \mathbf{x} \times \mathbf{p}$ ve $\mathbf{A} = \frac1m\mathbf{p} \times \mathbf{M} - k\,\mathbf{x}/\lvert\mathbf{x}\rvert$'yi hesaplayın
3. $E \ge 0$, $\mathbf{M} = \mathbf{0}$, $\mathbf{A} = \mathbf{0}$ ya da $M_1 = M_2 = 0$ ise durun: durum $\mathcal{D}$'de değildir
4. $a = -k/(2E)$, $\Lambda = \sqrt{mka}$ ve $M = \lvert\mathbf{M}\rvert$ koyun
5. $u$, $(1 - \lvert\mathbf{x}\rvert/a, \; \mathbf{x} \cdot \mathbf{p}/\Lambda)$ vektörünün açısı ve $e$ onun uzunluğu olsun; $\ell = u - e\sin u$ koyun
6. $\mathbf{n} = (-M_2, M_1, 0)$ ile, $h$, $(-M_2, M_1)$'in açısı olsun ve $g$, $\bigl( \mathbf{n} \cdot \mathbf{A}, \; (\mathbf{M} \times \mathbf{n}) \cdot \mathbf{A}/M \bigr)$'nin açısı olsun
7. $(\ell, g, h, \Lambda, M, M_3)$'ü, açılar $[0, 2\pi)$'de olmak üzere, döndürün
:::

```go file=examples/C8/hamjac/hamjac.go region=delaunay

// Variables returns the Delaunay variables of the state (x, p) of a mass m in
// the potential energy -k/r. It fails if the orbit is not an ellipse with
// 0 < e < 1, or if its plane is the plane x3 = 0.
func Variables(m, k float64, x, p kepler.Vec) (Delaunay, error) {
    r := x.Norm()
    e := p.Dot(p)/(2*m) - k/r
    am := x.Cross(p)
    a := p.Cross(am).Scale(1 / m).Add(x.Scale(-k / r))
    if e >= 0 || am.Norm() == 0 || a.Norm() == 0 || (am[0] == 0 && am[1] == 0) {
        return Delaunay{}, ErrState
    }
    axis := -k / (2 * e)
    lambda := math.Sqrt(m * k * axis)
    ec, es := 1-r/axis, x.Dot(p)/lambda // e cos u and e sin u
    node := kepler.Vec{-am[1], am[0], 0}
    return Delaunay{
        L:      angle(math.Atan2(es, ec) - es),
        G:      angle(math.Atan2(am.Cross(node).Dot(a)/am.Norm(), node.Dot(a))),
        H:      angle(math.Atan2(am[0], -am[1])),
        Lambda: lambda, M: am.Norm(), M3: am[2],
    }, nil
}

// angle moves an angle to the interval [0, 2 pi).
func angle(x float64) float64 {
    x = math.Mod(x, 2*math.Pi)
    if x < 0 {
        x += 2 * math.Pi
    }
    if x >= 2*math.Pi {
        x = 0
    }
    return x
}

```

Dışarıda bırakılan durumların yakınında 5. ve 6. adımlardaki vektörler kısadır ve açılarda büyük hatalar olur.

::: example ex:hjac-running-delaunay (Örnek yörünge)
$m = k = 1$ ve $a = 25/14$ olsun. O zaman $\Lambda = \sqrt{25/14} = 1.336306$, $H = -1/(2\Lambda^2) = -0.28$ ve $\ell' = \Lambda^{-3} = 0.419066$'dır; bu da $2\pi/14.993321$'dir. Yörünge $x_3 = 0$ düzleminde yatar, dolayısıyla @pit:hjac-delaunay gereğince değişkenleri $\ell$, $\varpi = 0$, $\Lambda$ ve $M = 1.2$'dir. Onu $x_1$ ekseni etrafında $30$ derece eğin: $\mathbf{p}(0) = (0, 1.2\cos\frac\pi6, 0.6)$. Şimdi altı değişkenin hepsi vardır. Başlangıçta $\ell = g = h = 0$ ve $M_3 = 1.2\cos\frac\pi6 = 1.039230$'dur.
:::

@fig:hjac-delaunay, bu yörünge boyunca iki açıyı karşılaştırıyor.

::: figure fig:hjac-delaunay {fig=c8-hjac-delaunay width=0.8}
Bir Runge-Kutta çözümü boyunca örnek yörüngenin iki periyodu. @alg:hjac-delaunay algoritmasının 5. adımından gelen $\ell$ ortalama anomalisi (vurgulu), eğimi $0.419066$ olan bir doğru boyunca büyür. Merkezdeki $f$ açısı (kesikli), en yakın noktanın yakınında hızlı, ondan uzakta yavaş büyür. İkisi de her periyotta $2\pi$ kadar büyür.
:::

Değişkenler en çok, $H$ Kepler probleminden biraz farklı olduğunda, örneğin Ay için, işe yarar. O zaman $\ell$ dışında hepsi yavaş değişir. @def:kam-averaging-principle böyle yavaş değişimleri betimler ve @prop:kam-homological küçük bir bozulmanın hangi terimlerinin birinci mertebeden kaldırılabileceğini gösterir.

::: check chk:hjac-kepler
1. $m = k = 1$ ve yarıçapı $r_0$ olan çembersel bir yörünge için $\Lambda$ ve $\ell'$'yü bulun. Çembersel bir yörünge için Delaunay değişkenlerinden hangileri vardır?
2. $e$'yi $\Lambda$ ve $M$ ile ifade edin.
3. $M_3 = 0$ ve $M > 0$ olan yörüngelerin biçimi nedir? Bunların hangileri $\mathcal{D}$'dedir?
:::
