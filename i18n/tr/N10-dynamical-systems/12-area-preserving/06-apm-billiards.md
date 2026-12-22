---
title: Bilardo
source: content/N10-dynamical-systems/12-area-preserving/06-apm-billiards.md
source_hash: "ba594d20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir top, bir masanın içinde sürtünmesiz yuvarlanır ve kenardan seker. Yansıma açısı geliş açısına eşittir. Yarıçapı $1$ olan yuvarlak bir masa alın. Top, yay uzunluğu $s$ olan noktadan teğetle $\alpha \in (0, \pi)$ açısı yaparak yola çıksın. İzlediği kiriş, uzunluğu $2\alpha$ olan bir yayı ayırır ve çemberle yeniden aynı açıda kesişir. Böylece sekmeler $(s, \alpha) \mapsto (s + 2\alpha, \alpha)$ dönüşümünü izler. Bu, her noktadan açısı sabit bir çemberin geçtiği, dairesel halkanın bir burulma dönüşümüdür.

::: definition def:apm-billiard (Bilardo dönüşümü)
$\Gamma$, bir dışbükey küme sınırlayan, uzunluğu $\ell$ olan, $C^2$ sınıfından kapalı bir eğri olsun. Eğriliği her yerde pozitif olsun. $\gamma(s)$, eğrinin saat yönünün tersine ölçülen yay uzunluğu $s$ olan noktası olsun. $\alpha \in (0, \pi)$ olmak üzere $(s, \alpha)$ ikilisini $(s', \alpha')$ ikilisine götüren $B$ dönüşümüne **bilardo dönüşümü** (billiard map) denir. Burada $\gamma(s')$, $\gamma(s)$ noktasından $\gamma'(s)$ ile $\alpha$ açısı yapan ışın üzerinde $\Gamma$'nın bir sonraki noktasıdır. $\alpha'$ ise $\gamma'(s')$ ile yansıyan yön arasındaki açıdır. $\alpha$ yerine $p = -\cos\alpha \in (-1, 1)$ kullanırız.
:::

::: proposition prop:apm-billiard-area (Bilardo dönüşümü alanı korur)
$(s, p)$ koordinatlarında bilardo dönüşümü, çevresi $\ell$ olan silindirin bir burulma dönüşümüdür. $h(s, s') = -|\gamma(s') - \gamma(s)|$ fonksiyonu, @thm:apm-generating-function anlamında onu üretir.
:::

::: proof
$s < s' < s + \ell$ için $L(s, s') = |\gamma(s') - \gamma(s)|$ ve $u = (\gamma(s') - \gamma(s))/L$ olsun. O zaman $\partial L/\partial s = -\langle u, \gamma'(s) \rangle = -\cos\alpha = p$ olur. Ayrıca yansıma $u$'nun teğetsel bileşenini koruduğu için $\partial L/\partial s' = \langle u, \gamma'(s') \rangle = \cos\alpha' = -p'$ olur. Böylece $p = -\partial_1 h$ ve $p' = \partial_2 h$ bulunur ve bu @eq:apm-generating eşitliğidir. Bir kez daha türev almak $\partial_1 \partial_2 L = \sin\alpha \sin\alpha' / L > 0$ verir, yani $\partial_1 \partial_2 h < 0$ olur. Bilardo dönüşümü birebir olduğundan geri kalanı @thm:apm-generating-function teoreminin 1. maddesi verir: ters yönde giden top aynı kirişi geri izler.
:::

Demek ki $ds \, dp = \sin\alpha \, ds \, d\alpha$ ölçüsü korunur. Yuvarlak masada $p$ de korunur ve her $p = c$ çemberi bir değişmez çemberdir. @eq:apm-euler-lagrange gereğince bilardo dönüşümünün yörüngeleri, $\Gamma$ içine çizilen kapalı çokgenlerin uzunluğunun kritik noktalarıdır. Birkhoff bu yolla, $0 < p < q$ olan her aralarında asal $p$ ve $q$ için, masanın etrafında $p$ kez dolanan, periyodu $q$ olan en az iki yörünge buldu [@birkhoff1927]. Çevresi en uzun olan çokgen bunlardan biridir. $q = 2$ durumunu ispatlıyoruz.

::: theorem thm:apm-billiard-two-periodic (Periyodu iki olan iki yörünge)
@def:apm-billiard tanımındaki her masanın, aynı kiriş olmayan, periyodu $2$ olan en az iki yörüngesi vardır. Tam iki yörüngesi varsa bunlar masanın çapı ve en dar kirişidir.
:::

::: proof
Periyodu $2$ olan bir yörünge, iki ucunda da $\Gamma$'ya dik olan bir kiriş boyunca ileri geri seker. Kompaktlık sayesinde var olan en uzun kiriş $\gamma(s_1)\gamma(s_2)$, $L$'nin bir kritik noktasıdır. Bu yüzden $\partial_1 L = \partial_2 L = 0$ olur, iki açı da $\pi/2$ olur ve kiriş bir yörüngedir.

İkinci yörünge için $u(\varphi) = (\cos\varphi, \sin\varphi)$ olsun. $x_\pm(\varphi)$, $\pm\langle x, u(\varphi) \rangle$ ifadesinin en büyük olduğu $\Gamma$ noktaları olsun. $w(\varphi) = \langle x_+ - x_-, u \rangle$ genişliği türevlenebilirdir. $u$, $x_\pm$ noktalarında $\Gamma$'ya normal olduğundan $w'(\varphi) = \langle x_+ - x_-, u'(\varphi) \rangle$ olur. $w$'nin minimumunda $x_+ - x_-$ kirişi $u'$ vektörüne diktir, yani $u$ vektörüne paraleldir ve iki ucunda da $\Gamma$'ya diktir. En uzun kirişin uzunluğu $\max w$'dir. İki kiriş çakışırsa $\min w = \max w$ olur, masanın genişliği sabittir ve her yön periyodu $2$ olan bir kiriş verir.
:::

## Elips

$a > b > 0$ olmak üzere $x_1^2/a^2 + x_2^2/b^2 = 1$ elipsi için $A = \operatorname{diag}(1/a^2, 1/b^2)$ olsun. Elipsin bir $x$ noktası ve oradan ayrılan birim hız vektörü $v$ için Joachimsthal integrali $J = \langle Ax, v \rangle$ olur. @exr:apm-joachimsthal alıştırması, bilardo dönüşümünün $J$'yi koruduğunu ispatlar. Bir bilardonun **kostik**i (caustic), bir yörüngenin her kirişine teğet olan eğridir. @fig:apm-ellipse iki yörüngeyi ve kostiklerini gösteriyor.

::: figure fig:apm-ellipse {fig=n10-apm-ellipse panels=2 width=1.0}
$x^2/4 + y^2 = 1$ elipsinde bilardo yörüngeleri, her biri $40$ kiriş. (a) $t = 0.3$ parametresinden $0.9$ açısıyla: kirişler eş odaklı bir elipsi sarar, $\lambda = 0.774$. (b) $t = 1.2$ parametresinden $0.8$ açısıyla: kirişler $(\pm\sqrt3, 0)$ odakları arasından geçer ve eş odaklı bir hiperbole teğet olur, $\lambda = 1.856$.
:::

::: proposition prop:apm-ellipse-caustic (Elipsin kostikleri)
Elipsteki bir yörünge için $\lambda = a^2 b^2 J^2$ olsun ve $\lambda \ne b^2$ olsun. Yörüngenin her kirişi, odakları masanınkilerle aynı olan $x_1^2/(a^2 - \lambda) + x_2^2/(b^2 - \lambda) = 1$ konik kesitine teğettir. $\lambda < b^2$ ise bu bir elips, $b^2 < \lambda < a^2$ ise bir hiperboldür.
:::

::: proof
Birim normali $n$ olan ve $0$'a uzaklığı $d$ olan doğru, ancak ve ancak $d^2 = c_1 n_1^2 + c_2 n_2^2$ ise $x_1^2/c_1 + x_2^2/c_2 = 1$ konik kesitine teğettir. $x$ noktasından geçen ve yönü $v$ olan doğru için $n = (-v_2, v_1)$ ve $d = x_1 v_2 - x_2 v_1$ olur. Dolayısıyla doğru, $\lambda = b^2 v_1^2 + a^2 v_2^2 - d^2$ ise $\lambda$ parametreli konik kesite teğettir. $y = (x_1/a, x_2/b)$ birim vektörünü ve $z = (b v_1, a v_2)$ vektörünü alın. O zaman $\langle y, z \rangle = abJ$ ve $y_1 z_2 - y_2 z_1 = d$ olur. $\langle y, z \rangle^2 + (y_1 z_2 - y_2 z_1)^2 = |y|^2 |z|^2$ özdeşliği $a^2 b^2 J^2 = b^2 v_1^2 + a^2 v_2^2 - d^2$ verir. $J$ her kiriş için aynı olduğundan $\lambda$ da aynıdır. Odaklar, masada olduğu gibi $\pm\sqrt{(a^2 - \lambda) - (b^2 - \lambda)}$ noktalarındadır.
:::

@fig:apm-billiard-phase içindeki resimde $\lambda < 1$ olan yörüngeler masanın çevresinde dolanır, $\lambda > 1$ olanlar ise kısa eksen etrafında sallanır. Elipsin kaotik yörüngesi yoktur.

::: figure fig:apm-billiard-phase {fig=n10-apm-billiard-phase panels=1 width=1.0}
$x^2/4 + y^2 = 1$ içindeki bilardonun faz silindiri. Uzunluğu $9.688$'dir ve $s$, $(2, 0)$ noktasından ölçülür. $16$ yörünge $(0, 1)$ noktasından $k\pi/17$ açılarıyla ayrılır. Her biri $J$'nin bir seviye kümesi üzerindedir. Dolu noktalar kısa eksendeki periyodu $2$ olan yörüngedir ve eliptiktir. İçi boş noktalar uzun eksendeki yörüngedir ve hiperboliktir.
:::

::: algorithm alg:apm-billiard (Bilardo dönüşümü)
1. girdi: $P$ periyotlu dışbükey bir $c(t)$ eğrisi, bir $t$ parametresi ve masanın içine doğru bir birim hız $v$
2. $j = 1, \dots, 63$ değerlerini tarayarak, $c(t + jP/64)$ noktasının $c(t)$ noktasından $v$ boyunca giden ışının üzerinde ya da solunda olduğu ilk $j$ değerini bulun
3. taranan son iki parametre arasında son bite kadar ikiye bölün ve $t'$ değerini elde edin
4. yansıtın: $v' \leftarrow 2\langle v, \tau \rangle \tau - v$, burada $\tau$, $t'$ noktasındaki birim teğettir
5. $P$ modülünde $t'$ değerini ve $v'$ vektörünü döndürün
:::

`Bounce` fonksiyonu, `Ellipse` ve `Stadium` gibi her `Curve` için algoritmayı izler.

```go file=examples/N10/symplectic/symplectic.go region=billiard
x0, y0 := c.Point(t)
P := c.Period()
// side(s) > 0 while c(t+s) lies to the right of the ray, <= 0 after it
side := func(s float64) float64 {
    x, y := c.Point(t + s)
    return ((x-x0)*vy - (y-y0)*vx) / s
}
const scan = 64
lo, hi := 0.0, P
for j := 1; j < scan; j++ {
    if side(P*float64(j)/scan) <= 0 {
        hi = P * float64(j) / scan
        break
    }
    lo = P * float64(j) / scan
}
for i := 0; i < 200; i++ { // bisection down to the last bit
    mid := (lo + hi) / 2
    if mid <= lo || mid >= hi {
        break
    }
    if side(mid) > 0 {
        lo = mid
    } else {
        hi = mid
    }
}
t2 := math.Mod(t+(lo+hi)/2, P)
tx, ty := c.Tangent(t2)
n := math.Hypot(tx, ty)
tx, ty = tx/n, ty/n
d := vx*tx + vy*ty // reflect: keep the tangential part, reverse the normal part
return t2, 2*d*tx - vx, 2*d*ty - vy
```

@fig:apm-ellipse içindeki (a) yörüngesi için $J = -0.439989324241$ olur ve $1000$ sekme boyunca $3.5 \times 10^{-14}$ kadar kayar. Bu durumda $\lambda = 0.774362$ olur ve her kiriş, ispattaki teğetlik testini $1.7 \times 10^{-13}$ hassasiyetle sağlar. (b) için $J = -0.681119179680$ değeri $1.3 \times 10^{-14}$ kadar kayar ve $\lambda = 1.855693$ olur.

## Stadyum

Stadyumun sınırı $C^1$ sınıfındandır ama $C^2$ değildir ve eğriliği doğru parçaları üzerinde $0$'dır. Bu yüzden @def:apm-billiard onu kapsamaz. Yine de Bounce çalışır. Bunimovich, stadyumun bilardo dönüşümünün $ds \, dp$ ölçüsü için ergodik olduğunu ispatladı [@bunimovich1979]: hemen hemen her yörünge, @fig:apm-stadium içinde olduğu gibi, bütün faz silindirine yayılır. Birbirinden $10^{-10}$ uzakta başlayan iki yörünge, $10$, $20$, $30$ ve $40$ sekmeden sonra sırasıyla $1.81 \times 10^{-6}$, $0.125$, $1.71$ ve $2.82$ kadar ayrılır. Tabachnikov'un kitabı bilardolar için bir rehberdir [@tabachnikov2005].

::: figure fig:apm-stadium {fig=n10-apm-stadium panels=2 width=1.0}
Stadyum: uzunluğu $2$ olan doğru parçalarıyla birleştirilmiş, yarıçapı $1$ olan iki yarım çember. (a) $s = 0.5$ noktasından $1.0$ açısıyla çıkan bir yörüngenin ilk $30$ kirişi. (b) Aynı yörüngenin $20\,000$ sekmede uğradığı, faz silindiri üzerindeki $120$'ye $40$'lık bir ızgaranın hücreleri: hücrelerin $\%97$'sinden fazlası.
:::

::: check chk:apm-billiards
1. Yuvarlak masada hangi yörüngeler periyodiktir? Hangilerinin masada yoğun yörüngesi vardır?
2. Elipste, ilk kirişi bir odaktan geçen bir yörünge için $\lambda$ değerini bulun.
3. Bilardo dönüşümünün neden çeken bir sabit noktası yoktur?
:::
