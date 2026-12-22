---
title: Periyotlar
source: content/T4-elliptic-curves/08-complex-tori/04-ctor-periods.md
source_hash: "664f342c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:ctor-j-agree her eğriye bir kafes verir ama onu bulmanın bir yolunu vermez. Bu kısım kafesi eğri üzerindeki integrallerle ve AGM ile bulur.

## Değişmez diferansiyel

$E$, bir Weierstrass denklemi olan $\mathbb{C}$ üzerinde bir eliptik eğri olsun. Onun *değişmez diferansiyeli* şudur:
$$ \omega = \frac{dx}{2y + a_1x + a_3} . $$ {#eq:ctor-omega}
@eq:ctor-to-lattice koordinatlarında $\omega = dX/Y$ olur ve bu, kafes biçiminde $dx/y$ demektir. $X = \wp(z)$ ve $Y = \wp'(z)$ ile $dX = Y\,dz$ elde ederiz, dolayısıyla
$$ \omega = dz . $$ {#eq:ctor-omega-dz}
Ötelemeler $dz$'yi korur, bu yüzden $\omega$, $P \mapsto P + Q$ dönüşümüyle değişmez. $E^\circ$, $E(\mathbb{C})$ kümesinden $O$ ve mertebesi 2 olan üç noktanın çıkarılmasıyla elde edilen küme olsun.

::: definition def:ctor-periods (Eliptik eğrinin periyotları)
$E$, $\mathbb{C}$ üzerinde bir eliptik eğri olsun. $E^\circ$ içindeki kapalı $\gamma$ yolları boyunca alınan $\int_\gamma \omega$ integrallerine $E$ için **eliptik eğrinin periyotları** (periods of an elliptic curve) denir. Periyotlar kümesini $\Lambda_E$ ile gösteririz.
:::

Periyotlar kafesi oluşturur: $\Lambda_E = \Lambda$. $U = \mathbb{C} \setminus \tfrac12\Lambda$ üzerinde $\wp' \neq 0$ olduğundan $\psi \colon U \to E^\circ$ dönüşümünün yerel holomorf tersleri vardır ve bunların herhangi ikisi $\Lambda$'nın bir elemanı kadar farklıdır. Böylece $E^\circ$ içindeki bir $\gamma$ yolu, $U$ içindeki bir $z(t)$ yoluna yükselir ve @eq:ctor-omega-dz eşitliği $\int_\gamma \omega = z(1) - z(0)$ verir. Kapalı $\gamma$ için bu değer $\Lambda$ içindedir. Tersine, $\lambda \in \Lambda$ için $z_0$'dan $z_0 + \lambda$'ya giden doğru parçası çoğu $z_0$ için $\tfrac12\Lambda$'dan kaçınır ve görüntüsü integrali $\lambda$ olan kapalı bir yoldur. @fig:ctor-loops, $\omega_1$ ve $\omega_2$ için iki ilmeği gösteriyor.

::: figure fig:ctor-loops {fig=t4-ctor-loops width=0.95}
Solda: $y^2 + y = x^3 - x$ eğrisinin periyot dikdörtgeni; $\alpha$ ilmeği gerçek eksen boyunca, $\beta$ ilmeği $\omega_1/2$ noktasından geçen düşey doğru boyunca uzanır. Ortada: simit üzerindeki ilmekler, bir kez kesişirler. Sağda: $X$ koordinatında $\alpha$, $[e_1, \infty)$ üzerinde iki kez, $\beta$ ise $[e_2, e_1]$ üzerinde iki kez dolaşır. Yarım periyotlardan biraz uzaklaştırılınca $E^\circ$ içinde ilmekler olurlar. $dX/Y$ integralleri $\omega_1 \approx 2.9935$ ve $\omega_2 \approx 2.4514i$ değerleridir.
:::

Yükseltme $\psi$'yi de tersler: $\omega$'nın $O$'dan $P = \psi(z)$'ye integrali, bir periyot farkıyla $z$'dir. $\psi^{-1} \colon E(\mathbb{C}) \to \mathbb{C}/\Lambda_E$ dönüşümüne $E$'nin **Abel-Jacobi dönüşümü** (Abel-Jacobi map) denir. Gerçek noktalar üzerinde bu, @sec:ctor-real kısmındaki *eliptik logaritma*dır.

## Gerçek periyot

Şimdi $a_i$ gerçek olsun, böylece $f(X) = 4X^3 - g_2X - g_3$ gerçek olur. $\Delta > 0$ ise $f$'nin kökleri $e_1 > e_2 > e_3$ olur ve gerçek noktalar ya $X \geq e_1$ (içinde $O$ bulunan dal) ya da $e_3 \leq X \leq e_2$ (oval) koşulunu sağlar. $\Delta < 0$ ise $f$'nin tek bir gerçek kökü $e_1$ ve eşlenik kökleri $e_2$, $e_3$ vardır ve gerçek noktalar $X \geq e_1$ koşulunu sağlar. Bu, @prop:glaw-real-components önermesinin $X$, $Y$ koordinatlarındaki hâlidir.

::: definition def:ctor-real-period (Gerçek periyot)
$E$, $\mathbb{R}$ üzerinde bir eliptik eğri olsun. $E$'nin **gerçek periyot** (real period) olarak adlandırılan sayısı şudur:
$$ \Omega_E = \int_{E(\mathbb{R})} |\omega| = 2\int_{e_1}^{\infty}\frac{dX}{\sqrt{f(X)}} + \begin{cases} 2\displaystyle\int_{e_3}^{e_2}\frac{dX}{\sqrt{f(X)}} , & \Delta > 0 , \\ 0 , & \Delta < 0 . \end{cases} $$
:::

2 çarpanı $Y$'nin iki işaretini sayar. $f$'nin kökleri basit olduğu için bu eliptik integraller (@def:ell-elliptic-integral) yakınsar.

::: proposition prop:ctor-agm-period (AGM ile gerçek periyot)
$E$, $\mathbb{R}$ üzerinde bir eliptik eğri olsun ve $f$'nin kökleri yukarıdaki gibi adlandırılsın.

1. $\Delta > 0$ ise $\Omega_E = 2\pi/M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})$ olur ve dal ile ovalin her biri bunun yarısını verir.
2. $\Delta < 0$ ise $\beta = \sqrt{3e_1^2 - g_2/4}$ olsun. O zaman $\Omega_E = 2\pi/M(2\sqrt\beta, \sqrt{2\beta + 3e_1})$ olur.
:::

::: proof
1. Dal üzerinde $X = e_1 + s^2$ alın. O zaman $dX/\sqrt{f(X)} = ds/\sqrt{(s^2 + e_1 - e_2)(s^2 + e_1 - e_3)}$ olur ve @eq:ell-agm-period eşitliğinin ikinci biçimi $\pi/(2M)$ verir. Oval üzerinde $X = e_3 + (e_2 - e_3)\sin^2\theta$ alın. O zaman $e_1 - X = (e_1 - e_3)\cos^2\theta + (e_1 - e_2)\sin^2\theta$ olur ve şu eşitlik bulunur:
$$ \int_{e_3}^{e_2}\frac{dX}{\sqrt{f(X)}} = \int_0^{\pi/2}\frac{d\theta}{\sqrt{(e_1 - e_3)\cos^2\theta + (e_1 - e_2)\sin^2\theta}} , $$
@eq:ell-agm-period eşitliğinin birinci biçimine göre bu da aynı sayıdır.

2. $X = e_1 + s$ ile $f = 4s(s^2 + 3e_1s + \beta^2)$ elde ederiz; burada $\beta^2 = (e_1 - e_2)(e_1 - e_3) = |e_1 - e_2|^2 > 0$ olur. Böylece $\Omega_E = I(3e_1)$ olur; burada $I(c)$ şudur:
$$ I(c) = \int_0^\infty \frac{ds}{\sqrt{s(s^2 + cs + \beta^2)}} \quad (|c| < 2\beta) . $$
$s = \beta u^2$ ve $k = c/\beta$ alın. O zaman $I(c) = (2/\sqrt\beta)\int_0^\infty du/\sqrt{u^4 + ku^2 + 1}$ olur. İntegrand $u \mapsto 1/u$ altında değişmez, bu yüzden $[1, \infty)$ üzerindeki integrali ikiye katlayabiliriz. Orada $v = u - 1/u$ için $dv = (1 + u^{-2})\,du$ ve $u^4 + ku^2 + 1 = u^2(v^2 + 2 + k)$ olur, dolayısıyla şunu buluruz:
$$ \int_0^\infty \frac{du}{\sqrt{u^4 + ku^2 + 1}} = 2\int_0^\infty \frac{dv}{\sqrt{(v^2 + 4)(v^2 + 2 + k)}} = \frac{\pi}{M(2, \sqrt{2 + k})} . $$
$M(ta, tb) = tM(a, b)$ olduğundan $I(c) = 2\pi/M(2\sqrt\beta, \sqrt{2\beta + c})$ olur. Son olarak $|3e_1| < 2\beta$ doğrudur: $w = e_1 - e_2$ ile, $e_2 + e_3 = -e_1$ olduğundan $\operatorname{Re}w = 3e_1/2$ olur; ayrıca $|w| = \beta$ ve $w \notin \mathbb{R}$ olur.
:::

$y^2 + y = x^3 - x$ için $\Delta = 37 > 0$ olur ve @sec:ctor-torsion kısmındaki köklerle AGM, $a_0 = \sqrt{e_1 - e_3}$ ve $b_0 = \sqrt{e_1 - e_2}$ değerlerinden başlar:

| $n$ | $a_n$ | $b_n$ |
| --- | --- | --- |
| 0 | 1.394534082398882 | 0.753638506764270 |
| 1 | 1.074086294581576 | 1.025170514349186 |
| 2 | 1.049628404465381 | 1.049343413316920 |
| 3 | 1.049485908891151 | 1.049485899217372 |
| 4 | 1.049485904054261 | 1.049485904054261 |

$a_n - b_n$ farkı yaklaşık olarak $0.64$, $0.049$, $2.8 \cdot 10^{-4}$, $9.7 \cdot 10^{-9}$ ve $1.1 \cdot 10^{-17}$ olur, yani doğru basamaklar her adımda ikiye katlanır (@fig:ctor-agm). Dolayısıyla $M = 1.0494859040542612783\ldots$ ve $\Omega_E = 2\pi/M = 5.9869172924639192597\ldots$ olur. LMFDB, 37.a1 eğrisi için $5.98691729\ldots$ değerini verir ve Cremona'nın tabloları aynı AGM'yi kullanır [@cremona1997].

::: figure fig:ctor-agm {fig=t4-ctor-agm width=0.9}
$y^2 + y = x^3 - x$ eğrisinin gerçek periyodu için AGM. Solda: $n = 0, \dots, 4$ için $a_n$ (azalan) ve $b_n$ (artan), $M \approx 1.0495$ değerinde buluşurlar. Sağda: $a_n - b_n$ farkı, logaritmik ölçekte, $0.64$'ten $1.1 \cdot 10^{-17}$'ye.
:::

## AGM ile periyotlar

Aynı ortalamalar $\Lambda_E$ için bir taban verir. @sec:ctor-real kısmı, kafesin $\Delta > 0$ için dikdörtgen, $\Delta < 0$ için eşkenar dörtgen biçiminde olduğunu ispatlar; 3. ve 6. adımların ispatı da oradadır.

::: algorithm alg:ctor-periods (AGM ile periyotlar)
Girdi: $\Delta \neq 0$ olan, $\mathbb{R}$ üzerinde bir Weierstrass denklemi.
1. $g_2, g_3, \Delta \gets$ @alg:ctor-invariants; $e_1, e_2, e_3 \gets$ $4X^3 - g_2X - g_3$ polinomunun kökleri
2. $e_1 > e_2 > e_3$ olmak üzere, $\Delta > 0$ ise:
3. | $\omega_1 \gets \pi/M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})$; $\omega_2 \gets i\pi/M(\sqrt{e_1 - e_3}, \sqrt{e_2 - e_3})$
4. | $\omega_1$, $\omega_2$ ve $\Omega_E = 2\omega_1$ değerlerini döndürün
5. $e_1$ gerçek olmak üzere, $\Delta < 0$ ise: $\beta \gets \sqrt{3e_1^2 - g_2/4}$
6. | $\omega_1 \gets 2\pi/M(2\sqrt\beta, \sqrt{2\beta + 3e_1})$; $\omega_2 \gets \omega_1/2 + i\pi/M(2\sqrt\beta, \sqrt{2\beta - 3e_1})$
7. | $\omega_1$, $\omega_2$ ve $\Omega_E = \omega_1$ değerlerini döndürün
:::

Paket kökleri Cardano formülüyle bulur, Newton yöntemiyle iyileştirir ve N5'in AGM'sini çağırır. `RealPeriod`, $\omega_1$ değerini gerçek bileşenlerin sayısıyla çarpar.

```go file=examples/T4/torus/periods.go region=periods
// Periods returns a basis (w1, w2) of the lattice of c, with w1 > 0 the
// least positive real period. If disc > 0 the lattice is rectangular and
// w2 is purely imaginary. If disc < 0 it is rhombic, with Re w2 = w1/2.
func (c Curve) Periods() (w1, w2 complex128, err error) {
    g2, g3, disc := c.Invariants()
    if disc == 0 {
        return 0, 0, ErrSingular
    }
    e := roots(g2, g3, disc)
    if disc > 0 {
        e1, e2, e3 := e[0], e[1], e[2]
        m1, _ := elliptic.AGM(math.Sqrt(e1-e3), math.Sqrt(e1-e2))
        m2, _ := elliptic.AGM(math.Sqrt(e1-e3), math.Sqrt(e2-e3))
        return complex(math.Pi/m1, 0), complex(0, math.Pi/m2), nil
    }
    e1 := e[0]
    beta := math.Sqrt(3*e1*e1 - g2/4) // sqrt((e1 - e2)(e1 - e3))
    m1, _ := elliptic.AGM(2*math.Sqrt(beta), math.Sqrt(2*beta+3*e1))
    m2, _ := elliptic.AGM(2*math.Sqrt(beta), math.Sqrt(2*beta-3*e1))
    p := 2 * math.Pi / m1
    return complex(p, 0), complex(p/2, math.Pi/m2), nil
}

```

`TestRealPeriod37a` testi $\Omega_E$ değerini 13 basamağa kadar kontrol eder. `PeriodsBig` algoritmayı `big.Float` ile yineler ve `TestPeriodsBig` testi $\Omega_E = 2\omega_1 = 5.9869172924639192597\ldots$ ile $\omega_2 = 2.4513893819867900609\ldots\,i$ değerlerini 20 basamağa kadar kontrol eder. $\Delta = -1728$ olan $y^2 = x^3 - 2$ için $\omega_1 = \Omega_E \approx 2.163682$ ve $\omega_2 \approx 1.081841 + 1.873803\,i$ bulunur.

::: check chk:ctor-periods
1. $y^2 + y = x^3 - x$ eğrisinin değişmez diferansiyeli nedir ve @eq:ctor-37a içindeki $X$, $Y$ koordinatlarında nedir?
2. $\mathbb{R}$ üzerinde bir eğri için $\Delta > 0$ olsun. Dalın $\Omega_E$'ye katkısı $3.1$'dir. Ovalin katkısı nedir?
3. $\sqrt2$ ile $1$ sayılarının AGM'sinin, kökleri $1, 0, -1$ olan $y^2 = x^3 - x$ eğrisinin $2\varpi \approx 5.244115$ gerçek periyodunu verdiğini kontrol edin.
:::
