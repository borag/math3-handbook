---
title: Uzunluklar ve açılar
source: content/G3-curves-and-surfaces/04-first-fundamental-form/02-ffm-lengths-angles.md
source_hash: "6765f661"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzey üzerindeki bir eğrinin uzunluğu ve iki eğrinin açısı $\mathbb{R}^3$ içinde ölçülür. Bir haritada ikisi de $E$, $F$ ve $G$ ile bulunur ve harita hakkında başka hiçbir bilgi gerekmez.

## Eğrilerin uzunlukları

$\boldsymbol{\alpha}(t) = \mathbf{x}(u(t), v(t))$, $a \le t \le b$, bir haritanın görüntüsündeki bir eğri olsun. @eq:rsf-velocity gereğince hız vektörü $\boldsymbol{\alpha}' = u'\,\mathbf{x}_u + v'\,\mathbf{x}_v$ olur, dolayısıyla @eq:ffm-efg onun hızını verir.

::: definition def:ffm-length (Yüzey üzerindeki bir eğrinin uzunluğu)
$\boldsymbol{\alpha}$ eğrisinin $S$ üzerindeki uzunluğu, onun $\mathbb{R}^3$ içindeki [[arc-length|yay uzunluğu]]dur:
$$ L(\boldsymbol{\alpha}) = \int_a^b \lVert \boldsymbol{\alpha}'(t) \rVert \, dt = \int_a^b \sqrt{E\,u'^2 + 2F\,u'v' + G\,v'^2} \, dt , $$ {#eq:ffm-length}
burada $E$, $F$, $G$ değerleri $(u(t), v(t))$ noktasında alınır.
:::

::: lean def:ffm-length
:::

İlk integral bir haritadan söz etmez, bu yüzden ikinci integral eğriyi içeren her haritada aynı sayıyı verir. Bir haritanın görüntüsünden çıkan eğri parçalara bölünür ve parçaların uzunlukları toplanır. Kürenin $\theta = \theta_0$ meridyeninin $\varphi_0$ enleminden $\varphi_1$ enlemine kadar olan parçası için @eq:ffm-sphere şunu verir: $\int_{\varphi_0}^{\varphi_1} \sqrt{G}\,d\varphi = \varphi_1 - \varphi_0$. $\varphi = \varphi_0$ paraleli için uzunluk, boylam değişiminin $\cos\varphi_0$ katıdır.

## Açılar

$\mathbf{w}_i = a_i\,\mathbf{x}_u + b_i\,\mathbf{x}_v$ olan iki teğet vektörün iç çarpımı şudur:
$$ \langle \mathbf{w}_1, \mathbf{w}_2 \rangle = E\,a_1 a_2 + F\,(a_1 b_2 + a_2 b_1) + G\,b_1 b_2 . $$ {#eq:ffm-inner}
$S$ üzerinde $\mathbf{p}$ noktasından $\mathbf{w}_1$ ve $\mathbf{w}_2$ hız vektörleriyle geçen iki regüler eğri, şu eşitliği sağlayan $\vartheta \in [0, \pi]$ [[angle|açısı]] ile kesişir:
$$ \cos\vartheta = \frac{\langle \mathbf{w}_1, \mathbf{w}_2 \rangle}{\lVert \mathbf{w}_1 \rVert \, \lVert \mathbf{w}_2 \rVert} . $$ {#eq:ffm-angle}
@fig:ffm-angles bu açıyı teğet düzlemde gösteriyor. $v = \text{sabit}$ ve $u = \text{sabit}$ koordinat eğrilerinin hız vektörleri $\mathbf{x}_u$ ve $\mathbf{x}_v$'dir. Bu yüzden $\cos\vartheta = F/\sqrt{EG}$ olan açıyla kesişirler ve ancak ve ancak $F = 0$ ise her noktada [[orthogonal|ortogonal]]dırlar. @sec:ffm-definition içindeki bütün haritalarda $F = 0$'dır. Bir dönel yüzeyde meridyenler ve paraleller dik açıyla kesişir.

::: figure fig:ffm-angles {fig=g3-ffm-angles width=0.75}
Bir yüzey üzerinde $\mathbf{p}$ noktasından geçen iki eğri, bunların $T_{\mathbf{p}}S$ teğet düzlemindeki $\mathbf{w}_1$, $\mathbf{w}_2$ hız vektörleri ve aralarındaki $\vartheta$ açısı.
:::

## Loksodromlar

Sabit bir pusula yönünü koruyan bir gemi her meridyeni aynı açıyla keser. Geminin küre üzerindeki yolu bir **loksodrom**dur (loxodrome): bütün meridyenleri sabit bir $\beta$ açısıyla kesen bir eğri. $\beta = 0$ ve $\beta = \pi/2$ durumları meridyenleri ve paralelleri verir. Biz $0 < \beta < \pi/2$ alırız.

::: proposition prop:ffm-loxodrome (Bir loksodromun denklemi)
@eq:rsf-spherical haritasında $\beta$ açılı bir loksodrom şu eğridir:
$$ \theta = \theta_0 + \tan\beta \, \psi(\varphi) , \qquad \psi(\varphi) = \ln\tan\Big( \frac{\pi}{4} + \frac{\varphi}{2} \Big) , \qquad -\frac{\pi}{2} < \varphi < \frac{\pi}{2} , $$ {#eq:ffm-loxodrome}
ya da onun ayna görüntüsü $\theta = \theta_0 - \tan\beta\,\psi(\varphi)$.
:::

::: proof
Eğri bir paralel değildir, bu yüzden enlemi parametre olarak kullanabiliriz: $\varphi \mapsto (\theta(\varphi), \varphi)$. Hız vektörü $\theta'\,\mathbf{x}_\theta + \mathbf{x}_\varphi$ olur ve noktadan geçen meridyenin hız vektörü $\mathbf{x}_\varphi$'dir. @eq:ffm-sphere ve @eq:ffm-angle ile
$$ \cos\beta = \frac{1}{\sqrt{\cos^2\varphi\,\theta'^2 + 1}} , \qquad \text{yani} \qquad \cos\varphi \, \lvert \theta' \rvert = \tan\beta . $$
$\theta'$ fonksiyonu süreklidir ve hiçbir zaman $0$ olmaz, bu yüzden işareti sabittir. $+$ işaretiyle $\theta' = \tan\beta / \cos\varphi$ buluruz. $\psi$'nin türevi şudur:
$$ \psi'(\varphi) = \frac{1}{2\sin(\pi/4 + \varphi/2)\cos(\pi/4 + \varphi/2)} = \frac{1}{\sin(\pi/2 + \varphi)} = \frac{1}{\cos\varphi} , $$
bu yüzden $\theta - \tan\beta\,\psi$ sabittir. $-$ işareti ayna görüntüsünü verir.
:::

$\varphi \to \pi/2$ iken $\psi(\varphi)$ fonksiyonu sonsuza ıraksar. Bu yüzden loksodrom, @fig:ffm-loxodrome içindeki resimde görüldüğü gibi kuzey kutbunun etrafında sonsuz kez döner ve aynısı güney kutbunda da geçerlidir. Buna rağmen uzunluğu sonludur: @exr:ffm-loxodrome-length bir kutuptan öbürüne uzunluğun $\pi/\cos\beta$ olduğunu gösterir. $\psi$ fonksiyonu Mercator haritasındaki yüksekliktir ve @sec:ffm-conformal bu haritanın her loksodromu bir doğruya dönüştürdüğünü gösterir.

::: figure fig:ffm-loxodrome {fig=g3-ffm-loxodrome width=1.0}
Solda: küre üzerinde $\beta = 75^\circ$ olan loksodrom. Meridyenleri sabit bir açıyla keser ve her iki kutbun etrafında döner. Sağda: kuzey kutbunun üstünden görünüş.
:::

## Bilgisayarla uzunluklar

$E$, $F$, $G$ için kapalı bir form yoksa bir program bunları haritadan, sonra da @eq:ffm-length integralini hesaplar.

::: algorithm alg:ffm-coefficients (Katsayılar ve uzunluklar)
Girdi: bir $\mathbf{x}$ haritası, $[a, b]$ üzerinde bir $t \mapsto (u(t), v(t))$ eğrisi, bir $n$ adım sayısı ve bir $h$ adımı.

1. Bir $(u, v)$ noktasında, @alg:rsf-surface içindeki gibi merkezî farklarla $\mathbf{x}_u$ ve $\mathbf{x}_v$ vektörlerini hesaplayın ve $E = \mathbf{x}_u \cdot \mathbf{x}_u$, $F = \mathbf{x}_u \cdot \mathbf{x}_v$, $G = \mathbf{x}_v \cdot \mathbf{x}_v$ değerlerini döndürün.
2. $[a, b]$ aralığının $n$ eşit adımının $t_i$ orta noktaları için merkezî farklarla $u'(t_i)$, $v'(t_i)$ değerlerini ve $\sqrt{E u'^2 + 2F u'v' + G v'^2}$ hızını hesaplayın.
3. Hızların toplamının $(b - a)/n$ katını döndürün.
:::

::: lean alg:ffm-coefficients
:::

```go file=examples/G3/surface/form.go region=coefficients
// FirstForm returns the coefficients E = x_u.x_u, F = x_u.x_v and G = x_v.x_v at (u, v), from the central
// differences of Partials with the step h.
func FirstForm(x Patch, u, v, h float64) (e, f, g float64) {
    xu, xv := Partials(x, u, v, h)
    return xu.Dot(xu), xu.Dot(xv), xv.Dot(xv)
}
```

```go file=examples/G3/surface/form.go region=length
// CurveLength returns the length of the curve t -> x(u(t), v(t)) for a <= t <= b by the midpoint rule with n
// steps, with the integrand sqrt(E u'^2 + 2F u'v' + G v'^2) and u', v' by central differences.
func CurveLength(x Patch, c func(t float64) (u, v float64), a, b float64, n int, h float64) float64 {
    dt := (b - a) / float64(n)
    sum := 0.0
    for i := 0; i < n; i++ {
        t := a + (float64(i)+0.5)*dt
        u, v := c(t)
        u1, v1 := c(t + h)
        u0, v0 := c(t - h)
        du, dv := (u1-u0)/(2*h), (v1-v0)/(2*h)
        e, f, g := FirstForm(x, u, v, h)
        sum += math.Sqrt(e*du*du + 2*f*du*dv + g*dv*dv)
    }
    return sum * dt
}
```

Paketin testleri katsayıları kürede @eq:ffm-sphere ile, simitte @prop:ffm-revolution ile $10^{-8}$ hassasiyetle karşılaştırır. $\pm 1.4$ enlemleri arasındaki $\beta = \pi/3$ olan loksodromun uzunluğu $2.8/\cos\beta = 5.6$'dır ve $4000$ adım bunu $10^{-5}$ hassasiyetle verir.

::: check chk:ffm-lengths-angles
1. @prop:ffm-revolution içindeki simitte $v = v_0$ paralelinin ve $u = u_0$ meridyeninin uzunluğunu bulun.
2. Küre üzerindeki $\theta = \varphi$ eğrisi ekvatoru hangi açıyla keser?
:::
