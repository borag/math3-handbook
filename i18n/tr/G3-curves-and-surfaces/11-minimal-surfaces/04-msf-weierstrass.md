---
title: Weierstrass-Enneper formülleri
source: content/G3-curves-and-surfaces/11-minimal-surfaces/04-msf-weierstrass.md
source_hash: "f9426500"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İzotermal koordinatlarda bir minimal yüzeyin koordinatları harmoniktir ve düzlemdeki harmonik fonksiyonlar karmaşık fonksiyonların gerçek kısımlarıdır. Bu kısım bunu bir tarife çevirir: karmaşık katsayılı iki polinom, $f$ ve $g$, bir minimal yüzey verir. Katenoit ve helikoit ailesinin her üyesi, bir karmaşık fazın döndürülmesiyle tek bir yüzeyden elde edilir.

## Üç karmaşık türev

Düzlemin $(u, v)$ noktasını $z = u + iv \in \mathbb{C}$ ile özdeşleştiririz. Bir $\mathbf{x} = (x_1, x_2, x_3)$ haritası için şu sayıları tanımlayalım:
$$ \phi_k = \frac{\partial x_k}{\partial u} - i\,\frac{\partial x_k}{\partial v} , \qquad k = 1, 2, 3 . $$ {#eq:msf-phi}
O zaman $\sum_k \phi_k^2 = \lVert \mathbf{x}_u \rVert^2 - \lVert \mathbf{x}_v \rVert^2 - 2i\langle \mathbf{x}_u, \mathbf{x}_v \rangle = E - G - 2iF$ ve $\sum_k \lvert \phi_k \rvert^2 = E + G$ olur. Böylece
$$ \mathbf{x} \text{ izotermaldir} \iff \phi_1^2 + \phi_2^2 + \phi_3^2 = 0 , \qquad \text{ve bu durumda } \lambda^2 = \tfrac12 \big( \lvert \phi_1 \rvert^2 + \lvert \phi_2 \rvert^2 + \lvert \phi_3 \rvert^2 \big) . $$ {#eq:msf-isotropic}

$z$'nin polinomları, harmonik fonksiyonların en basit kaynağıdır. $c_n \in \mathbb{C}$ olmak üzere $P(z) = \sum_n c_n z^n$ olsun ve $P'$, terim terim hesaplanan türevi olsun. $u$ ve $v$ değişkenlerinde zincir kuralı $\partial_u z^n = n z^{n-1}$ ve $\partial_v z^n = i n z^{n-1}$ verir, dolayısıyla
$$ \partial_u P = P' , \qquad \partial_v P = iP' , \qquad \Delta P = P'' + i^2 P'' = 0 . $$ {#eq:msf-polynomial}
$A$ ve $B$ gerçek olmak üzere $P = A + iB$ yazın. O zaman $A$ ve $B$ harmoniktir ve ilk iki denklem $A_u + iB_u = P'$ ve $A_v + iB_v = iP'$ olduğunu söyler. Yani $A_u = \operatorname{Re} P'$ ve $A_v = -\operatorname{Im} P'$, başka bir deyişle
$$ \frac{\partial A}{\partial u} - i \frac{\partial A}{\partial v} = P' . $$
Böylece $\mathbf{x} = \operatorname{Re}(P_1, P_2, P_3)$ için @eq:msf-phi eşitliğindeki $\phi_k$ sayıları $P_k'$ olur.

## Formüller

::: definition def:msf-weierstrass-data (Weierstrass verisi)
Karmaşık katsayılı ve $f \ne 0$ olan iki $f$ ve $g$ polinomuna **Weierstrass verisi** (Weierstrass data) denir. Bunların yüzeyi $\mathbf{x} = \operatorname{Re}(\Phi_1, \Phi_2, \Phi_3)$'tür. Burada $\Phi_k$, $\Phi_k(0) = 0$ ve $\Phi_k' = \phi_k$ olan polinomdur ve $\phi_k$ şöyle tanımlanır:
$$ \phi_1 = \tfrac12 f \, (1 - g^2) , \qquad \phi_2 = \tfrac{i}{2} f \, (1 + g^2) , \qquad \phi_3 = f g . $$ {#eq:msf-weierstrass}
:::

::: lean def:msf-weierstrass-data
:::

::: theorem thm:msf-weierstrass (Weierstrass-Enneper formülleri) {lean="none: this library has only the first fundamental form at one point, not that the surface is minimal and not its normal"}
$(f, g)$ Weierstrass verisi ve $\mathbf{x}$ onun yüzeyi olsun. O zaman
$$ E = G = \lambda^2 = \tfrac14 \lvert f \rvert^2 \big( 1 + \lvert g \rvert^2 \big)^2 , \qquad F = 0 . $$
Dolayısıyla $\mathbf{x}$, bir noktada ancak ve ancak $f(z) \ne 0$ ise regülerdir. Orada minimaldir ve birim normali şudur:
$$ N = \frac{1}{1 + \lvert g \rvert^2} \big( 2\operatorname{Re} g, \ 2\operatorname{Im} g, \ \lvert g \rvert^2 - 1 \big) . $$ {#eq:msf-normal}
:::

::: proof
@eq:msf-polynomial gereğince $\mathbf{x}$ için @eq:msf-phi eşitliğindeki $\phi_k$ değerleri @eq:msf-weierstrass eşitliğindekilerdir. Bunların karelerinin toplamı şudur:
$$ \tfrac14 f^2 \big( (1 - g^2)^2 - (1 + g^2)^2 \big) + f^2 g^2 = \tfrac14 f^2 \cdot (-4g^2) + f^2 g^2 = 0 . $$
Böylece @eq:msf-isotropic gereğince $\mathbf{x}$ izotermaldir ve şu eşitlik geçerlidir:
$$ 2\lambda^2 = \tfrac14 \lvert f \rvert^2 \big( \lvert 1 - g^2 \rvert^2 + \lvert 1 + g^2 \rvert^2 \big) + \lvert f \rvert^2 \lvert g \rvert^2 = \tfrac12 \lvert f \rvert^2 \big( 1 + \lvert g \rvert^4 \big) + \lvert f \rvert^2 \lvert g \rvert^2 , $$
çünkü $\lvert 1 - w \rvert^2 + \lvert 1 + w \rvert^2 = 2 + 2\lvert w \rvert^2$. Bu, $\lambda^2$ için verilen formüldür ve $\lambda^2$ bir noktada ancak ve ancak $f = 0$ ise $0$ olur. $\mathbf{x}$'in koordinatları polinomların gerçek kısımlarıdır, dolayısıyla harmoniktir ve @thm:msf-harmonic gereğince $\mathbf{x}$ minimaldir.

Normal için $\mathbf{n} = (2\operatorname{Re} g, 2\operatorname{Im} g, \lvert g \rvert^2 - 1)$ olsun ve $\phi = (\phi_1, \phi_2, \phi_3)$ koyun. $\operatorname{Re} g + i\operatorname{Im} g = g$ ve $\operatorname{Re} g - i\operatorname{Im} g = \bar g$ olduğundan şu bulunur:
$$ \sum_k n_k \phi_k = f \big( (1 - g^2)\operatorname{Re} g + i(1 + g^2)\operatorname{Im} g + (\lvert g \rvert^2 - 1) g \big) = f \big( g - g^2 \bar g + \lvert g \rvert^2 g - g \big) = 0 . $$
Bu toplamın gerçek ve sanal kısımları $\langle \mathbf{n}, \mathbf{x}_u \rangle$ ve $-\langle \mathbf{n}, \mathbf{x}_v \rangle$'dir. Yani $\mathbf{n}$ yüzeye normaldir ve $\lVert \mathbf{n} \rVert = 1 + \lvert g \rvert^2$. İşaret için, $\mathbf{x}_u \times \mathbf{x}_v$ vektörünün üçüncü koordinatı
$$ \operatorname{Re}\phi_2 \operatorname{Im}\phi_1 - \operatorname{Re}\phi_1 \operatorname{Im}\phi_2 = \operatorname{Im}\big( \phi_1 \bar\phi_2 \big) = \tfrac14 \lvert f \rvert^2 \big( \lvert g \rvert^4 - 1 \big) = \lambda^2 \, \frac{\lvert g \rvert^2 - 1}{1 + \lvert g \rvert^2} , $$
ve bu, $\lambda^2 \mathbf{n}/\lVert \mathbf{n} \rVert$ vektörünün üçüncü koordinatıdır. Bu, $\lvert g \rvert \ne 1$ olan yerlerde işareti belirler. $g$ sabit değilse bu noktalar yoğundur ve işaret süreklilikle her yerde geçerlidir. $g$ sabitse yüzey bir düzlemde yatar ve $\mathbf{x}_u \times \mathbf{x}_v$'nin doğrudan hesabı işareti verir.
:::

@eq:msf-normal normali, @eq:rsf-stereo-inverse gereğince, birim kürenin @eq:rsf-stereo stereografik izdüşümü $g(z)$ olan noktasıdır. Yani $g$, stereografik haritada okunan Gauss dönüşümüdür ve $f$ yüzeyin büyüklüğünü belirler.

::: example ex:msf-enneper-data ($f = 1$, $g = z$ ile Enneper yüzeyi)
$f = 1$ ve $g = z$ için türevler $\phi = \big( \frac12(1 - z^2), \frac{i}{2}(1 + z^2), z \big)$'dir, dolayısıyla şunlar bulunur:
$$ \Phi_1 = \tfrac12 \Big( z - \frac{z^3}{3} \Big) , \qquad \Phi_2 = \tfrac{i}{2} \Big( z + \frac{z^3}{3} \Big) , \qquad \Phi_3 = \tfrac12 z^2 . $$
$z^3 = u^3 - 3uv^2 + i(3u^2 v - v^3)$ ile gerçek kısımlar şunlardır:
$$ \mathbf{x}(u, v) = \tfrac12 \Big( u - \frac{u^3}{3} + uv^2, \ -v + \frac{v^3}{3} - u^2 v, \ u^2 - v^2 \Big) . $$
Bu, @def:msf-enneper tanımındaki dönüşümün $(u, -v)$ noktasındaki değerinin yarısıdır. Yani $(1, z)$ verisi Enneper yüzeyini yarı büyüklükte verir ve $\lambda = \frac12(1 + u^2 + v^2)$. @fig:msf-enneper içindeki resmi bu formüllerden çizdik.
:::

## Algoritma

`minimal` paketi, polinom verisinin yüzeyini hesaplar. Bir polinomu karmaşık katsayılarının listesi olarak saklar, @eq:msf-weierstrass eşitliğindeki çarpımları oluşturur ve terim terim integral alır.

::: algorithm alg:msf-weierstrass (Polinom verisinden minimal yüzeyler)
Girdi: $f$ ve $g$ polinomlarının katsayıları, bir $(u, v)$ noktası ve bir $t$ açısı.

1. @eq:msf-weierstrass eşitliğindeki $\phi_1$, $\phi_2$, $\phi_3$ polinomlarını oluşturun.
2. $\Phi_1$, $\Phi_2$, $\Phi_3$ polinomlarını bulmak için her birinde $c_n z^n$ yerine $c_n z^{n+1}/(n + 1)$ yazın.
3. Her polinomu Horner algoritması ile hesaplayarak $k = 1, 2, 3$ için $\operatorname{Re}\big( e^{it} \Phi_k(u + iv) \big)$ değerlerini döndürün.
:::

::: lean alg:msf-weierstrass
:::

```go file=examples/G3/minimal/minimal.go region=weierstrass
// Weierstrass returns the antiderivatives Phi_1, Phi_2, Phi_3 with Phi_k(0) = 0 of
// phi_1 = f(1 - g^2)/2, phi_2 = i f(1 + g^2)/2 and phi_3 = f g, for polynomial data f and g.
func Weierstrass(f, g Poly) [3]Poly {
    one := Poly{1}
    g2 := g.Mul(g)
    phi := [3]Poly{
        f.Mul(Add(0.5, one, -0.5, g2)),
        f.Mul(Add(0.5i, one, 0.5i, g2)),
        f.Mul(g),
    }
    var out [3]Poly
    for k, p := range phi {
        q := make(Poly, len(p)+1)
        for j, c := range p {
            q[j+1] = c / complex(float64(j+1), 0)
        }
        out[k] = q
    }
    return out
}

// Patch returns the surface x(u, v) = Re(e^{it} Phi(u + iv)) of the associate family of the data with the
// antiderivatives Phi. The value t = 0 gives the surface of the data.
func Patch(phi [3]Poly, t float64) surface.Patch {
    rot := cmplx.Exp(complex(0, t))
    return func(u, v float64) Vec {
        z := complex(u, v)
        var x Vec
        for k := range phi {
            x[k] = real(rot * phi[k].Eval(z))
        }
        return x
    }
}
```

Testler sonucu, $(1, z)$ verisi için @def:msf-enneper ile karşılaştırır. $f = 1 + z^2$ ve $g = z^2$ verisi için $t = 0$, $0.4$, $\pi/2$ ve $2$ değerlerinde $[-0.8, 0.8]^2$ karesi üzerinde $H$'yi $10^{-4}$ adımlı merkezî farklarla hesaplar. $\lvert H \rvert$'nin en büyük değeri $1.6 \cdot 10^{-7}$'dir; bu, farkların hata büyüklüğüdür ve $E$, $F$, $G$ değerleri @thm:msf-weierstrass ile $10^{-7}$ hassasiyetle uyuşur.

## İlişkili aile

@alg:msf-weierstrass algoritmasındaki $t$ açısı her $\phi_k$'yi $e^{it}$ ile çarpar. Bu, @eq:msf-isotropic eşitliğindeki her iki toplamı korur, dolayısıyla aynı $\lambda$ ile yeni bir minimal yüzey verir. $t = \pi/2$ olan yüzey [eşlenik yüzey]{.idx}dir ve bütün aileye **ilişkili aile** (associate family) denir. Bu aile yalnızca polinom verisi için değil, her minimal yüzey için vardır.

::: proposition prop:msf-associate-family (İlişkili aile) {lean="none: this library has only that the first fundamental form stays the same at one point, not the existence of the conjugate chart"}
$\mathbf{x} \colon B \to \mathbb{R}^3$, açık bir $B$ diski üzerinde izotermal koordinatlı minimal bir harita olsun. O zaman $B$ üzerinde, @eq:msf-phi gösteriminde $\phi^* = i\phi$ olan, bir öteleme farkıyla tek olan minimal bir $\mathbf{x}^*$ haritası vardır. Her $t$ için
$$ \mathbf{x}_t = \cos t \, \mathbf{x} + \sin t \, \mathbf{x}^* $$
dönüşümü minimaldir ve izotermaldir, $\mathbf{x}$ ile aynı $\lambda$'ya sahiptir ve aynı birim normal $N(u, v)$'ye sahiptir. Yani $\mathbf{x}(u, v) \mapsto \mathbf{x}_t(u, v)$ dönüşümleri yerel izometrilerdir.
:::

::: proof
@thm:msf-harmonic gereğince her $x_k$ koordinatı harmoniktir, dolayısıyla $B$ üzerindeki $(\partial_v x_k, -\partial_u x_k)$ alanı kapalıdır: $\partial_v \partial_v x_k = \partial_u(-\partial_u x_k)$. @thm:poincare-lemma gereğince bir sabit farkıyla tek olan, $\partial_u x^*_k = \partial_v x_k$ ve $\partial_v x^*_k = -\partial_u x_k$ koşullarını sağlayan bir $x^*_k$ potansiyeli vardır. O zaman
$$ \phi^*_k = \partial_v x_k + i\,\partial_u x_k = i\big( \partial_u x_k - i\,\partial_v x_k \big) = i\phi_k , $$
ve $\Delta x^*_k = \partial_u\partial_v x_k - \partial_v\partial_u x_k = 0$. $\mathbf{x}_t$ haritasının $\phi_t = (\cos t + i\sin t)\phi = e^{it}\phi$ değeri ve harmonik koordinatları vardır. @eq:msf-isotropic eşitliğindeki iki toplam $\phi_t$ ve $\phi$ için aynıdır, dolayısıyla $\mathbf{x}_t$ aynı $\lambda$ ile izotermaldir ve @thm:msf-harmonic gereğince minimaldir.

Normal için $\phi = \mathbf{a} + i\mathbf{b}$ yazın; burada $\mathbf{a} = \mathbf{x}_u$ ve $\mathbf{b} = -\mathbf{x}_v$ gerçek vektörlerdir. Vektörel çarpım, aynı formülle karmaşık vektörlere genişletildiğinde $\phi \times \bar\phi = -2i \, \mathbf{a} \times \mathbf{b}$ verir, dolayısıyla
$$ \mathbf{x}_u \times \mathbf{x}_v = -\mathbf{a} \times \mathbf{b} = -\tfrac{i}{2} \, \phi \times \bar\phi . $$
$\phi_t = e^{it}\phi$ için $e^{it} e^{-it} = 1$ çarpanı düşer, dolayısıyla $\mathbf{x}_{t,u} \times \mathbf{x}_{t,v} = \mathbf{x}_u \times \mathbf{x}_v$. Son iddia @thm:ffm-isometry-criterion teoreminden çıkar.
:::

Polinom verisi için eşlenik yüzey $(if, g)$ verisinin yüzeyidir ve $\mathbf{x}_t$, $(e^{it} f, g)$ verisinin yüzeyidir. $\mathbf{c}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$ katenoidi için @eq:msf-phi sayıları
$$ \phi^{\mathbf c} = \big( -\cosh v\sin u - i\sinh v\cos u , \ \cosh v\cos u - i\sinh v\sin u , \ -i \big) . $$
$\mathbf{h}(u, v) = (\sinh v\sin u, -\sinh v\cos u, u)$ helikoidinin $\phi^{\mathbf h} = (\sinh v\cos u - i\cosh v\sin u, \ \sinh v\sin u + i\cosh v\cos u, \ 1)$ değeri vardır ve terim terim bir karşılaştırma $\phi^{\mathbf h} = i\phi^{\mathbf c}$ olduğunu gösterir. Yani helikoit, katenoidin eşlenik yüzeyidir ve @eq:ffm-family onun ilişkili ailesidir. Bu aile @fig:msf-associate içindeki resimdedir.

::: figure fig:msf-associate {fig=g3-msf-associate width=1.0}
$0 \le u \le 2\pi$ ve $\lvert v \rvert \le 1$ üzerinde, katenoitten ($t = 0$) helikoide ($t = \pi/2$) giden $\mathbf{x}_t = \cos t\,\mathbf{c} + \sin t\,\mathbf{h}$ ilişkili ailesi. Aynı $v = 0.6$ eğrisi her yüzeyde çizilmiştir. Bu eğrinin uzunluğu hepsinde aynıdır ve eğri boyunca normal de aynıdır.
:::

::: check chk:msf-weierstrass
1. $f = 2$, $g = 0$ verisinin yüzeyini bulun.
2. Soru 1'deki yüzeyin eşlenik yüzeyini bulun.
3. $\phi = (1, i, 0)$ değerinin @eq:msf-isotropic denklemini sağladığını gösterin ve bu $\phi_k$ değerlerine sahip bir harita bulun.
:::
