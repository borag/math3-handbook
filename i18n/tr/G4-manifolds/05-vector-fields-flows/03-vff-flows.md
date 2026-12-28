---
title: Akışlar
source: content/G4-manifolds/05-vector-fields-flows/03-vff-flows.md
source_hash: "09fc1a4a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her $p$ noktasının kendi $\gamma_p$ maksimal integral eğrisi vardır. Şimdi başlangıç noktasının da değişmesine izin verin. Bütün eğrileri aynı $t$ süresi boyunca izlemek, $M$'nin noktalarını birden taşır; tıpkı dünya küresinin dönerken bütün noktalarını birden taşıması gibi.

::: definition def:vff-flow (Akış)
$X$, $M$ üzerinde pürüzsüz bir vektör alanı olsun ve maksimal integral eğrileri $\gamma_p \colon J_p \to M$ olsun. $X$'in akış tanım kümesi (flow domain) şu kümedir:
$$ \mathcal{D} = \{ (t, p) \in \mathbb{R} \times M : t \in J_p \} , $$
$X$'in maksimal akışı (maximal flow) ise $\theta \colon \mathcal{D} \to M$, $\theta(t, p) = \gamma_p(t)$ dönüşümüdür. Buna **vektör alanının akışı** (flow of a vector field) deriz ve $\theta_t(p) = \theta(t, p)$ yazarız. Her $t$ için $\theta_t$ dönüşümü, $M_t = \{ p \in M : (t, p) \in \mathcal{D} \}$ kümesi üzerinde tanımlıdır.
:::

::: lean def:vff-flow
:::

$t \mapsto \theta_t(p)$ eğrisi $\gamma_p$'dir ve $\theta_0 = \mathrm{id}_M$ olur. İki örnek, @fig:vff-flow-domain içinde $\mathcal{D}$'nin biçimini gösterir. $M = (0, 1)$ aralığı üzerindeki $\partial/\partial x$ alanı için $x$'ten geçen eğri, $(0, 1)$ içinde kaldığı sürece $t \mapsto x + t$'dir. Böylece $J_x = (-x, 1 - x)$ olur ve $\mathcal{D}$, $-x < t < 1 - x$ eğik şerididir. $\mathbb{R}$ üzerindeki $x^2 \, \partial/\partial x$ için @eq:vff-escape, $tx < 1$ bölgesinde $\theta_t(x) = x/(1 - tx)$ verir.

::: figure fig:vff-flow-domain {fig=g4-vff-flow-domain width=1.0}
$(t, x)$-düzleminde iki akış tanım kümesi $\mathcal{D}$. (a) $(0, 1)$ üzerinde $\partial/\partial x$ alanı: $-x < t < 1 - x$ şeridi. (b) $\mathbb{R}$ üzerinde $x^2 \, \partial/\partial x$ alanı: $tx = 1$ hiperbolünün iki kolu arasında kalan $tx < 1$ bölgesi. Her panelde yatay doğru parçası, bir maksimal integral eğrisinin $J_x$ tanım kümesidir.
:::

Her iki örnekte de $\mathcal{D}$ açıktır ve $t = 0$ doğrusunu içerir. Akış, tanımlı olduğu ölçüde bir grup yasasına uyar.

::: lemma lem:vff-group-law (Grup yasası)
$p \in M$ ve $s \in J_p$ olsun, $q = \theta_s(p)$ olsun. O zaman $J_q = J_p - s = \{ t - s : t \in J_p \}$ ve $t \in J_q$ için $\theta_t(q) = \theta_{s + t}(p)$ olur.
:::

::: proof
$t \in J_p - s$ için $\gamma(t) = \gamma_p(s + t)$ eğrisi $q$'dan başlar ve hızı $\gamma_p'(s + t) = X_{\gamma(t)}$'dir. Yani $q$'dan başlayan bir integral eğrisidir. @thm:vff-integral-curves gereğince $J_p - s \subseteq J_q$ ve $J_p - s$ üzerinde $\gamma = \gamma_q$ olur. Aynı biçimde $t \mapsto \gamma_q(t - s)$ eğrisi, ispatın ilk kısmı gereğince $\gamma_q(-s) = p$ olduğundan, $p$'den başlayan bir integral eğrisidir. Böylece $J_q + s \subseteq J_p$ olur ve iki aralık birbirine eşittir.
:::

::: lean lem:vff-group-law
:::

## Başlangıç değerlerine pürüzsüz bağımlılık

Akış, $t$'de olduğu gibi $p$'de de pürüzsüzdür. Bunun için çözümlerin başlangıç değerlerine pürüzsüz bağımlılığı gerekir. N3, sürekli bağımlılığı ispatlar (@thm:cmap-dependence). Pürüzsüz bağımlılık N4'ün bir teoremidir (@cor:dep-ck) ve burada ispatsız veriyoruz; onu [@lee2013, Ek D] de ispatlar.

::: lemma lem:vff-smooth-dependence (Başlangıç değerlerine pürüzsüz bağımlılık) {lean="none: the proof is long and is left to a later pass"}
$F \colon W \to \mathbb{R}^n$, $\mathbb{R}^n$'nin açık bir $W$ alt kümesi üzerinde pürüzsüz olsun ve $\mathbf{x}_0 \in W$ olsun. Bir $\varepsilon > 0$, $W$ içinde $\mathbf{x}_0$'ı içeren açık bir $V$ kümesi ve pürüzsüz bir $\Phi \colon (-\varepsilon, \varepsilon) \times V \to W$ dönüşümü vardır öyle ki her $\mathbf{x} \in V$ için $t \mapsto \Phi(t, \mathbf{x})$ eğrisi $\mathbf{y}' = F(\mathbf{y})$, $\mathbf{y}(0) = \mathbf{x}$ problemini çözer.
:::

$\Phi$'nin sürekliliği, iki problemde aynı alanla uygulanan @thm:cmap-dependence teoreminden zaten çıkar: @lem:vff-cutoff içindeki kesilmiş problemin, $\mathbf{x}$ ve $\mathbf{z}$ başlangıç noktalı iki çözümü $|\Phi(t, \mathbf{x}) - \Phi(t, \mathbf{z})| \le |\mathbf{x} - \mathbf{z}| \, e^{L|t|}$ eşitsizliğini sağlar. $D_{\mathbf{x}} \Phi$ türevi, $\mathbf{Y}' = DF(\Phi) \, \mathbf{Y}$ doğrusallaştırılmış denklemini çözer ve N4'teki ispat, fark bölümlerinin ona yakınsadığını gösterir.

## Akışların temel teoremi

::: theorem thm:vff-fundamental-flows (Akışların temel teoremi) {lean="none: this library has the flow domain, the maximal flow and the group law (def:vff-flow, lem:vff-group-law), but not that the flow domain is open, which needs about 300 to 500 more lines of chart work, nor the smooth dependence on the initial point, which Mathlib does not have"}
$X$, $M$ üzerinde pürüzsüz bir vektör alanı olsun; akış tanım kümesi $\mathcal{D}$ ve maksimal akışı $\theta$ olsun.

1. $\mathcal{D}$, $\mathbb{R} \times M$ içinde açıktır ve $\{0\} \times M$'yi içerir, ayrıca $\theta \colon \mathcal{D} \to M$ pürüzsüzdür.
2. Her $t$ için $M_t$ kümesi açıktır ve $\theta_t$, $M_t$'yi $M_{-t}$ üzerine gönderen, tersi $\theta_{-t}$ olan bir difeomorfizmadır.
3. $p \in M_s$ ve $\theta_s(p) \in M_t$ ise $p \in M_{s + t}$ ve $\theta_t(\theta_s(p)) = \theta_{s + t}(p)$ olur.
4. $p \in M_t$ için $d(\theta_t)_p(X_p) = X_{\theta_t(p)}$ olur.
:::

::: proof
Madde 3, @lem:vff-group-law ile aynıdır. Önce 1. maddeyi ispatlarız.

*Yerel bir akış.* $q \in M$ olsun. @lem:vff-smooth-dependence lemmasını $q$ noktasındaki bir $(U, \varphi)$ haritasında $\hat{X}$ bileşenlerine uygulayın. Bu, bir $\varepsilon > 0$, $q$'yu içeren açık bir $U_0$ kümesi ve $(-\varepsilon, \varepsilon) \times \varphi(U_0)$ üzerinde pürüzsüz bir $\Phi$ dönüşümü verir. $p \in U_0$ için $t \mapsto \varphi^{-1}(\Phi(t, \varphi(p)))$ eğrisi, $p$'den başlayan bir integral eğrisidir. @thm:vff-integral-curves gereğince bu eğri $\gamma_p$'nin bir kısıtlamasıdır. Böylece $(-\varepsilon, \varepsilon) \times U_0 \subseteq \mathcal{D}$ olur ve $\theta$ orada pürüzsüzdür.

*Bütün $\mathcal{D}$.* $\mathcal{W}$, $\mathcal{D}$ içinde $\theta$'nın pürüzsüz olduğu bir $I \times U$ komşuluğuna sahip olan $(t, p) \in \mathcal{D}$ noktalarının kümesi olsun. Burada $I$, $0$ ve $t$'yi içeren açık bir aralık, $U$ ise açık bir kümedir. O zaman $\mathcal{W}$ açıktır ve $\theta$, $\mathcal{W}$ üzerinde pürüzsüzdür. $\mathcal{W} = \mathcal{D}$ olduğunu gösteririz. Diyelim ki $(t_0, p_0) \in \mathcal{D} \setminus \mathcal{W}$ ve $t_0 > 0$; $t_0 < 0$ durumu aynıdır. $\tau$, $(t, p_0) \notin \mathcal{W}$ olan $t \ge 0$ değerlerinin infimumu olsun. $p_0$'daki yerel akış $\tau > 0$ verir ve $\tau \le t_0$ olduğundan $\tau \in J_{p_0}$'dır. $q_0 = \theta_\tau(p_0)$ olsun ve $q_0$'daki yerel akış için $\varepsilon$ ile $U_0$'ı alın. $\gamma_{p_0}$'ın sürekliliğinden, $\theta_{t_1}(p_0) \in U_0$ olacak biçimde bir $t_1 \in (\tau - \varepsilon, \tau)$ vardır. $t_1 < \tau$ olduğundan $(t_1, p_0)$ noktası $\mathcal{W}$ içindedir ve $\theta$'nın pürüzsüz olduğu bir $I \times U_1$ komşuluğuna sahiptir. $U_1$'i, $\theta_{t_1}(U_1) \subseteq U_0$ olacak biçimde küçültün. $p \in U_1$ ve $|t - t_1| < \varepsilon$ için 3. madde şunu verir:
$$ \theta(t, p) = \theta\big( t - t_1, \theta(t_1, p) \big) , $$
ve sağ taraf, pürüzsüz dönüşümlerin bileşkesi olarak $(t, p)$'de pürüzsüzdür. Böylece $\theta$, $(I \cup (t_1 - \varepsilon, t_1 + \varepsilon)) \times U_1$ üzerinde pürüzsüzdür ve bu küme $[0, t_1 + \varepsilon) \times \{p_0\}$'ı içerir. O zaman $0 \le t < t_1 + \varepsilon$ için $(t, p_0) \in \mathcal{W}$ olur ve $t_1 + \varepsilon > \tau$'dur. Bu, $\tau$'nun seçimiyle çelişir.

Madde 2. $\mathcal{D}$ açık olduğundan $M_t$ açıktır. $p \in M_t$ olsun. @lem:vff-group-law $s = t$ ile uygulanırsa, $\theta_t(p)$'den geçen eğrinin tanım kümesi $J_p - t$ olur ve bu küme $-t$'yi içerir. Yani $\theta_t(p) \in M_{-t}$ ve $\theta_{-t}(\theta_t(p)) = \theta_0(p) = p$ olur. Aynı biçimde $\theta_t \circ \theta_{-t}$, $M_{-t}$'nin birim dönüşümüdür. 1. madde gereğince her iki dönüşüm de pürüzsüzdür.

Madde 4. Küçük $|s|$ için 3. madde $\theta_t(\gamma_p(s)) = \gamma_p(s + t)$ verir. $s = 0$'daki türev, zincir kuralı (@thm:tgt-chain-rule) gereğince $d(\theta_t)_p(\gamma_p'(0)) = \gamma_p'(t)$ olur ve bu istenen eşitliktir.
:::

İspat, yerel bilginin bir eğri boyunca nasıl yayıldığını gösterir: $\gamma_{p_0}$'ın her noktasının yakınında akış kısa bir süre pürüzsüzdür ve grup yasası bu kısa parçaları birleştirerek bütün eğriyi verir.

::: example ex:vff-sphere-flow (Dönme alanının akışı)
@ex:vff-latitude gereğince, $S^2$ üzerindeki $Z = (-y, x, 0)$ dönme alanının akışı şudur:
$$ \theta_t(x, y, z) = (x\cos t - y\sin t, \ x\sin t + y\cos t, \ z) = R_t \, p , $$
burada $R_t \in SO(3)$, $z$ ekseni çevresinde $t$ açısı kadar dönmedir. Burada $\mathcal{D} = \mathbb{R} \times S^2$ ve grup yasası $R_s R_t = R_{s + t}$'dir. @fig:vff-sphere-rotation içindeki resmin (b) paneli, küçük bir kare üzerinde $\theta_{\pi/3}$'ü gösterir. 4. madde, $R_t$'nin alanı kendine taşıdığını söyler: $R_t Z(p) = Z(R_t p)$. Bunu formülden kontrol edebilirsiniz.
:::

## Bir akışı hesaplamak

Çoğu akışın formülü yoktur. Onları çizmek için @eq:vff-ode denklemini sayısal olarak integre ederiz. Klasik Runge-Kutta yöntemi her adım için alanın dört değerini alır ve sabit bir süre üzerindeki hatası $h$ adımına göre $h^4$ mertebesindedir.

::: algorithm alg:vff-flow (Runge-Kutta yöntemiyle bir akış)
Girdi: $\mathbb{R}^n$'nin açık bir kümesi üzerinde pürüzsüz bir $X$ alanı, ya da $\mathbb{R}^n$ içindeki bir manifold üzerinde, $\mathbb{R}^n$'nin bir alanıyla verilen bir alan; bir $\mathbf{x}$ noktası; bir $t$ süresi; $m$ adım sayısı.

1. $h = t/m$ ve $\mathbf{y} = \mathbf{x}$ olsun.
2. $m$ kez tekrarlayın: $\mathbf{k}_1 = X(\mathbf{y})$, $\mathbf{k}_2 = X(\mathbf{y} + \frac{h}{2}\mathbf{k}_1)$, $\mathbf{k}_3 = X(\mathbf{y} + \frac{h}{2}\mathbf{k}_2)$ ve $\mathbf{k}_4 = X(\mathbf{y} + h\mathbf{k}_3)$ değerlerini hesaplayın ve $\mathbf{y}$ yerine $\mathbf{y} + \frac{h}{6}(\mathbf{k}_1 + 2\mathbf{k}_2 + 2\mathbf{k}_3 + \mathbf{k}_4)$ yazın.

Çıktı: $\theta_t(\mathbf{x})$ için, hatası $h^4$ mertebesinde olan bir yaklaşıklık.
:::

```go file=examples/G4/flow/flow.go region=flow
// Field is a vector field on an open set of R^n, or on a manifold in R^n: it gives the vector X(x) at the point x.
type Field func(x []float64) []float64

// axpy returns x + a*v.
func axpy(x []float64, a float64, v []float64) []float64 {
    out := make([]float64, len(x))
    for i := range x {
        out[i] = x[i] + a*v[i]
    }
    return out
}

// Step returns one step of the classical Runge-Kutta method of order 4 for x' = X(x), from x with the step h.
func Step(X Field, x []float64, h float64) []float64 {
    k1 := X(x)
    k2 := X(axpy(x, h/2, k1))
    k3 := X(axpy(x, h/2, k2))
    k4 := X(axpy(x, h, k3))
    out := make([]float64, len(x))
    for i := range x {
        out[i] = x[i] + h*(k1[i]+2*k2[i]+2*k3[i]+k4[i])/6
    }
    return out
}

// Flow returns theta_t(x), the point at the time t on the integral curve of X that starts at x, by n steps of
// Step. A negative t runs the curve backwards.
func Flow(X Field, x []float64, t float64, n int) []float64 {
    h := t / float64(n)
    y := append([]float64(nil), x...)
    for k := 0; k < n; k++ {
        y = Step(X, y, h)
    }
    return y
}
```

Paket bu bölümün alanlarını da içerir.

```go file=examples/G4/flow/flow.go region=fields
// Rotation returns the field x -> a x x on R^3, the velocity of the rotation about the axis a. It is tangent to
// every sphere about 0. Rotation([]float64{0, 0, 1}) is (-y, x, 0).
func Rotation(a []float64) Field {
    return func(x []float64) []float64 {
        return []float64{a[1]*x[2] - a[2]*x[1], a[2]*x[0] - a[0]*x[2], a[0]*x[1] - a[1]*x[0]}
    }
}

// Hopf is the field (-x2, x1, -x4, x3) on R^4, which is tangent to S^3 and has no zero there: it is
// multiplication by i on C^2.
func Hopf(x []float64) []float64 {
    return []float64{-x[1], x[0], -x[3], x[2]}
}

// Torus returns the field d/dtheta + alpha d/dphi on the torus of revolution with the radii a > b, as a field on
// R^3: at the point with the angles (theta, phi) it is the derivative of the parametrization along (1, alpha).
func Torus(a, b, alpha float64) Field {
    return func(x []float64) []float64 {
        theta := math.Atan2(x[1], x[0])
        r := math.Hypot(x[0], x[1])
        phi := math.Atan2(x[2], r-a)
        st, ct, sp, cp := math.Sin(theta), math.Cos(theta), math.Sin(phi), math.Cos(phi)
        R := a + b*cp
        return []float64{-R*st - alpha*b*sp*ct, R*ct - alpha*b*sp*st, alpha * b * cp}
    }
}

// TorusPoint is the point of the torus of revolution with the radii a > b at the angles theta and phi.
func TorusPoint(a, b, theta, phi float64) []float64 {
    R := a + b*math.Cos(phi)
    return []float64{R * math.Cos(theta), R * math.Sin(theta), b * math.Sin(phi)}
}
```

Testler yöntemi bildiğimiz akışlarla karşılaştırır. Dönme alanı ve $p = (0.6, 0, 0.8)$ için $t = 1.3$ anındaki akış, $200$ adımla $R_{1.3}\,p$ ile $10^{-10}$ doğrulukla uyuşur ve nokta $S^2$ üzerinde $10^{-12}$ doğrulukla kalır. $0.7$ ve $0.6$ süreleri için iki akış, grup yasasının söylediği gibi, $1.3$ süresi için akışı $10^{-10}$ doğrulukla verir. Yarıçapları $2$ ve $0.75$ olan simit üzerinde, $\partial/\partial u + \sqrt{2} \, \partial/\partial v$ akışı $2$ süresi için $400$ adımla $(u_0 + 2, v_0 + 2\sqrt{2})$ açılarına $10^{-8}$ doğrulukla ulaşır. $S^3$ üzerinde, $(\frac12, \frac12, \frac12, \frac12)$ noktasından geçen Hopf alanı eğrisi, $1000$ adımla $10^{-9}$ doğrulukla $2\pi$ süresinden sonra kapanır.

Yöntem manifoldu bilmez. $S^2$'ye teğet olan bir $\mathbb{R}^3$ alanının kesin eğrileri $S^2$ üzerindedir ama yöntemin her adımı küreden çok küçük bir miktar ayrılır. Uzun sürelerde bu hata büyür ve programlar bu durumda noktaları manifolda geri izdüşürür ya da haritalarda integre eder.

::: check chk:vff-flows
1. $M = \mathbb{R} \setminus \{0\}$ üzerinde $\partial/\partial x$ alanının akış tanım kümesini bulun.
2. $\mathbb{R}^2$ üzerinde $x \, \partial/\partial x + 2y \, \partial/\partial y$ alanının akışını bulun ve grup yasasını kontrol edin.
3. @ex:vff-sphere-flow içindeki $Z$ ve $R_t$ için $R_t Z(p) = Z(R_t p)$ eşitliğini kontrol edin.
:::
