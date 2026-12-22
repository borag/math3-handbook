---
title: Koordinatlarda formlar
source: content/G3-curves-and-surfaces/05-gauss-map/06-gmap-coordinates.md
source_hash: "bb904d2c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şekil operatörü koordinatsız tanımlanır, ama onu bir haritada hesaplarız. Bu kısım, matrisini $E$, $F$, $G$ ve $e$, $f$, $g$ cinsinden yazar. Asli eğrilikleri bir ikinci dereceden denklemin kökleri olarak bulur ve dönel yüzeyleri ve simidi hesaplar.

## Weingarten denklemleri

Bir $\mathbf{x}$ haritasında $\mathbf{N}_u$ ve $\mathbf{N}_v$ vektörleri teğet düzlemde yer alır, bu yüzden $\mathbf{x}_u$ ve $\mathbf{x}_v$ vektörlerinin doğrusal bileşimleridir:
$$ \mathbf{N}_u = a_{11}\,\mathbf{x}_u + a_{21}\,\mathbf{x}_v , \qquad \mathbf{N}_v = a_{12}\,\mathbf{x}_u + a_{22}\,\mathbf{x}_v . $$ {#eq:gmap-weingarten}
$A = (a_{ij})$ matrisi, $d\mathbf{N}_{\mathbf{p}}$ dönüşümünün $\mathbf{x}_u$, $\mathbf{x}_v$ tabanındaki matrisidir ve $-A$, $W_{\mathbf{p}}$ dönüşümünün matrisidir.

::: theorem thm:gmap-weingarten (Weingarten denklemleri)
@eq:ffm-matrix ile verilen $M$ matrisi ve @eq:gmap-matrix ile verilen $B$ matrisi için
$$ A = -M^{-1} B , $$
yani
$$ a_{11} = \frac{fF - eG}{EG - F^2} , \quad a_{12} = \frac{gF - fG}{EG - F^2} , \quad a_{21} = \frac{eF - fE}{EG - F^2} , \quad a_{22} = \frac{fF - gE}{EG - F^2} . $$
:::

::: proof
@eq:gmap-weingarten denkleminin $\mathbf{x}_u$ ve $\mathbf{x}_v$ ile iç çarpımlarını alın ve @lem:gmap-second-form-coefficients sonucunu kullanın:
$$ -e = \langle \mathbf{N}_u, \mathbf{x}_u \rangle = a_{11}E + a_{21}F , \qquad -f = \langle \mathbf{N}_u, \mathbf{x}_v \rangle = a_{11}F + a_{21}G , $$
$$ -f = \langle \mathbf{N}_v, \mathbf{x}_u \rangle = a_{12}E + a_{22}F , \qquad -g = \langle \mathbf{N}_v, \mathbf{x}_v \rangle = a_{12}F + a_{22}G . $$
Bu dört denklem $MA = -B$ demektir. $M$ matrisi tersinirdir ve $M^{-1} = \frac{1}{EG - F^2}\begin{pmatrix} G & -F \\ -F & E \end{pmatrix}$ olur. $-M^{-1}B$ çarpımı açıkça yazılınca dört eleman bulunur.
:::

::: lean thm:gmap-weingarten
:::

$W_{\mathbf{p}}$ dönüşümünün $M^{-1}B$ matrisinin simetrik olması gerekmez. Dönüşüm yine de koordinatların $M$ iç çarpımına göre öz-eşleniktir, bunu @thm:gmap-self-adjoint söyler.

## Bir haritada asli eğrilikler

Bir $k$ sayısı ancak ve ancak $\det(M^{-1}B - kI) = 0$, yani $\det(B - kM) = 0$ ise $M^{-1}B$ matrisinin bir özdeğeridir. Açık yazılırsa bu, şu ikinci dereceden denklemdir:
$$ (EG - F^2)\,k^2 - (eG - 2fF + gE)\,k + (eg - f^2) = 0 . $$ {#eq:gmap-principal-equation}
Kökleri $k_1$ ve $k_2$ olduğundan Vieta bağıntılarına göre
$$ k_1 k_2 = \frac{eg - f^2}{EG - F^2} , \qquad k_1 + k_2 = \frac{eG - 2fF + gE}{EG - F^2} . $$ {#eq:gmap-det-trace}
Bunlar $W_{\mathbf{p}}$ dönüşümünün [[determinant|determinantı]] ve [[trace|izi]]dir; Bölüm 6 bunları bir yüzeyin iki ana değişmezi yapar. $EG - F^2 > 0$ olduğundan, $B \ne 0$ olmak koşuluyla nokta, $eg - f^2$ değerinin pozitif, negatif ya da sıfır olmasına göre eliptik, hiperbolik ya da paraboliktir.

$\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v \ne \mathbf{0}$ teğet vektörü, bir $k$ için $B\binom{a}{b} = k\,M\binom{a}{b}$ ise asli doğrultudadır. $M\binom{a}{b} \ne \mathbf{0}$ olduğundan bu, $M\binom{a}{b}$ ve $B\binom{a}{b}$ vektörleri paralel olduğunda gerçekleşir, yani
$$ (fE - eF)\,a^2 + (gE - eG)\,ab + (gF - fG)\,b^2 = 0 . $$ {#eq:gmap-lines-equation}
Bir $t \mapsto \mathbf{x}(u(t), v(t))$ eğrisi, her $t$ için $(a, b) = (u', v')$ çifti @eq:gmap-lines-equation denklemini sağlıyorsa bir eğrilik çizgisidir. Aynı biçimde, eğri
$$ e\,u'^2 + 2f\,u'v' + g\,v'^2 = 0 . $$ {#eq:gmap-asymptotic-equation}
denklemini sağlıyorsa asimptotik eğridir. $F = f = 0$ olduğunda @eq:gmap-lines-equation denklemi $(gE - eG)\,ab = 0$ olur. Demek ki koordinat eğrileri eğrilik çizgileridir ve asli eğrilikler $\mathbf{x}_u$ boyunca $e/E$, $\mathbf{x}_v$ boyunca $g/G$ değerleridir.

## Dönel yüzeyler ve simit

Burada $e$, $f$, $g$ ikinci formun katsayılarını adlandırdığından, @eq:rsf-revolution içindeki profil eğrisini $(\varphi(v), \psi(v))$ olarak yazarız; $\varphi > 0$ ve eğri birim hızlıdır: $\varphi'^2 + \psi'^2 = 1$.

::: example ex:gmap-revolution (Bir dönel yüzey)
$\mathbf{x}(u, v) = (\varphi(v)\cos u, \ \varphi(v)\sin u, \ \psi(v))$ haritası için @prop:ffm-revolution gereğince $E = \varphi^2$, $F = 0$, $G = 1$ olur. Kısmi türevleri $\mathbf{x}_u = (-\varphi\sin u, \varphi\cos u, 0)$ ve $\mathbf{x}_v = (\varphi'\cos u, \varphi'\sin u, \psi')$ olup
$$ \mathbf{x}_u \times \mathbf{x}_v = \varphi\,(\psi'\cos u, \ \psi'\sin u, \ -\varphi') , \qquad \mathbf{N} = (\psi'\cos u, \ \psi'\sin u, \ -\varphi') . $$
$\mathbf{x}_{uu} = (-\varphi\cos u, -\varphi\sin u, 0)$, $\mathbf{x}_{uv} = (-\varphi'\sin u, \varphi'\cos u, 0)$ ve $\mathbf{x}_{vv} = (\varphi''\cos u, \varphi''\sin u, \psi'')$ olduğundan
$$ e = -\varphi\,\psi' , \qquad f = 0 , \qquad g = \varphi''\psi' - \varphi'\psi'' . $$
Böylece asli eğrilikler paraleller boyunca $-\psi'/\varphi$, meridyenler boyunca $\varphi''\psi' - \varphi'\psi''$ olur. İkincisi, profil eğrisinin $xz$ düzlemindeki işaretli eğriliğinin eksisidir.
:::

$\varphi = A + R\cos v$, $\psi = R\sin v$ ve $A > R > 0$ olan simidin profili birim hızlı değildir, bu yüzden onu doğrudan hesaplarız. Harita normali $\mathbf{N} = (\cos v\cos u, \ \cos v\sin u, \ \sin v)$ dış normaldir ve
$$ E = (A + R\cos v)^2 , \quad F = 0 , \quad G = R^2 , \qquad e = -\cos v\,(A + R\cos v) , \quad f = 0 , \quad g = -R . $$ {#eq:gmap-torus}
Asli eğrilikler paraleller boyunca $-\cos v/(A + R\cos v)$, meridyenler boyunca $-1/R$ değerleridir. Çarpımları olan $\cos v / (R(A + R\cos v))$ sayısı $\cos v$ ile aynı işarettedir. Yani simidin dış yarısı eliptik, iç yarısı hiperbolik, üstteki ve alttaki $v = \pm\pi/2$ çemberleri ise parabolik olur; @fig:gmap-point-types içindeki resim bunu gösterir. @fig:gmap-asymptotic içindeki asimptotik eğriler @eq:gmap-asymptotic-equation denklemini sağlar ve bu denklem burada $\cos v\,(A + R\cos v)\,u'^2 + R\,v'^2 = 0$ biçimini alır.

::: figure fig:gmap-point-types {fig=g3-gmap-point-types width=0.7}
$A = 2$ ve $R = 0.8$ olan simit. Koyu renkli dış yarı eliptik, açık renkli iç yarı hiperbolik, ikisinin buluştuğu iki çember parabolik.
:::

## Bilgisayarla asli eğrilikler

::: algorithm alg:gmap-principal (Bir haritada asli eğrilikler)
Girdi: bir $\mathbf{x}$ haritası, bir $(u, v)$ noktası ve bir $h$ adımı.

1. $E$, $F$, $G$ değerlerini @alg:ffm-coefficients ile, harita normali $\mathbf{N}$ vektörünü de hesaplayın.
2. $\mathbf{x}_{uu}$, $\mathbf{x}_{uv}$, $\mathbf{x}_{vv}$ vektörlerini $h$ adımlı merkezî farklarla, $e$, $f$, $g$ değerlerini de @eq:gmap-efg ile hesaplayın.
3. $m = (eG - 2fF + gE)/(2(EG - F^2))$ ve $d = (eg - f^2)/(EG - F^2)$ olsun; bunlar $M^{-1}B$ matrisinin izinin yarısı ve determinantıdır. $k_{1,2} = m \pm \sqrt{\max(m^2 - d, 0)}$ değerlerini döndürün.
4. $k_1$ doğrultusu için $B - k_1 M$ matrisinin daha büyük satırını $(r, s)$ olarak alın; $(B - k_1M)\binom{a}{b} = \mathbf{0}$ denkleminin çözümü $(a, b) = (s, -r)$ olur. Bir göbek noktasında iki satır da sıfırdır ve her doğrultu asli doğrultudur. $a\,\mathbf{x}_u + b\,\mathbf{x}_v$ vektörünü uzunluğu $1$ olacak biçimde ölçeklenmiş olarak ve bu vektörün $\mathbf{N}$ ile vektörel çarpımını döndürün.
:::

::: lean alg:gmap-principal
:::

```go file=examples/G3/surface/shape.go region=second
// SecondForm returns the coefficients e = <N, x_uu>, f = <N, x_uv> and g = <N, x_vv> of the second fundamental
// form at (u, v), with the unit normal N = x_u x x_v / |x_u x x_v| and the second partial derivatives by central
// differences with the step h. The errors are of order h^2 plus rounding errors of order 1e-16 / h^2, so h near
// 1e-4 is a good choice.
func SecondForm(x Patch, u, v, h float64) (e, f, g float64) {
    n, _, _ := Normal(x, u, v, h, 0)
    c := x(u, v)
    xuu := x(u+h, v).Add(x(u-h, v)).Sub(c.Scale(2)).Scale(1 / (h * h))
    xvv := x(u, v+h).Add(x(u, v-h)).Sub(c.Scale(2)).Scale(1 / (h * h))
    xuv := x(u+h, v+h).Sub(x(u+h, v-h)).Sub(x(u-h, v+h)).Add(x(u-h, v-h)).Scale(1 / (4 * h * h))
    return n.Dot(xuu), n.Dot(xuv), n.Dot(xvv)
}
```

```go file=examples/G3/surface/shape.go region=principal
// Principal returns the principal curvatures k1 >= k2 of x at (u, v) for the normal x_u x x_v, and unit principal
// directions d1 and d2 in R^3. The curvatures are the eigenvalues of M^{-1}B, where M and B are the matrices of
// the first and the second fundamental form, and a direction for k is a nonzero solution of (B - kM)c = 0. At an
// umbilic, where B = kM, every direction is principal, and d1 is x_u / |x_u|.
func Principal(x Patch, u, v, h float64) (k1, k2 float64, d1, d2 Vec) {
    E, F, G := FirstForm(x, u, v, h)
    e, f, g := SecondForm(x, u, v, h)
    det := E*G - F*F
    H := (e*G - 2*f*F + g*E) / (2 * det) // half the trace of M^{-1}B
    K := (e*g - f*f) / det               // the determinant of M^{-1}B
    r := math.Sqrt(math.Max(H*H-K, 0))
    k1, k2 = H+r, H-r
    xu, xv := Partials(x, u, v, h)
    n, _, _ := Normal(x, u, v, h, 0)
    // The two rows of B - k1 M. Each is orthogonal to the solution c, so c is the row turned by a right angle.
    a1, b1 := e-k1*E, f-k1*F
    a2, b2 := f-k1*F, g-k1*G
    if a2*a2+b2*b2 > a1*a1+b1*b1 {
        a1, b1 = a2, b2
    }
    if a1*a1+b1*b1 < 1e-18*(e*e+f*f+g*g+1) {
        d1 = xu.Scale(1 / xu.Norm())
    } else {
        w := xu.Scale(b1).Sub(xv.Scale(a1))
        d1 = w.Scale(1 / w.Norm())
    }
    return k1, k2, d1, n.Cross(d1)
}
```

$\max(m^2 - d, 0)$ terimi, $m^2 - d = ((k_1 - k_2)/2)^2$ değerinin $0$'a yakın olduğu bir göbek noktası civarında yuvarlamadan doğan küçük negatif bir sayıya karşı önlem alır. İkinci farkların hatası formülden gelen $h^2$ mertebesinde ve yuvarlamadan gelen $10^{-16}/h^2$ mertebesindedir, bu yüzden $h = 10^{-4}$ ikisini yaklaşık $10^{-8}$ düzeyinde dengeler. Paketin testleri birim küreyi ($k_1 = k_2 = -1$) ve yarıçapı $2$ olan silindiri ($0$ ve $-1/2$, ilk doğrultu silindirin doğrusu) kontrol eder. Ayrıca @eq:gmap-torus simidini beş $v$ değerinde, $z = xy$ eyerini ($\pm 1$) ve yarı eksenleri $3$, $2$, $1$ olan elipsoidin bir göbek noktasını kontrol eder. Hepsi $10^{-5}$ ya da daha iyi bir hassasiyetle uyuşur.

::: check chk:gmap-coordinates
1. $\mathbf{x}(u, v) = (r\cos u, r\sin u, v)$ silindirinin asli eğriliklerini, @eq:gmap-principal-equation denklemini ve $E$, $F$, $G$ ile $e$, $f$, $g$ değerlerini kullanarak bulun.
2. @eq:gmap-torus simidinde, paralelin normal eğriliğinin meridyeninkine eşit olduğu noktalar hangileridir?
:::
