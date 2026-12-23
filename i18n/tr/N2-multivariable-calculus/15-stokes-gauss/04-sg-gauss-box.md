---
title: Kutu ve temel cisimler için Gauss teoremi
source: content/N2-multivariable-calculus/15-stokes-gauss/04-sg-gauss-box.md
source_hash: "79945134"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir cismin sınırı kapalı bir yüzeydir ve ona dış normali veririz. Bir vektör alanının cisimden dışarı akısı, $\mathbf{F} \cdot \mathbf{n}$ ifadesinin sınır üzerindeki integralidir. Gauss teoremi, bu akının diverjansın üç katlı integraline eşit olduğunu söyler. İspat, bir dikdörtgen için Green teoreminin ispatının bir boyut yukarıdaki biçimidir.

## Bir kutu

$Q = [a_1, b_1] \times [a_2, b_2] \times [a_3, b_3]$ bir kutu olsun ve vektör alanını $\mathbf{F} = (F_1, F_2, F_3)$ diye yazalım. $\partial Q$ sınırının altı yüzü vardır; @fig:sg-gauss-box içindeki resme bakın. $x_1 = b_1$ yüzünde dış normal $\mathbf{e}_1$, $x_1 = a_1$ yüzünde $-\mathbf{e}_1$'dir. Diğer dört yüzün normalleri $\pm \mathbf{e}_2$ ve $\pm \mathbf{e}_3$'tür.

::: figure fig:sg-gauss-box {fig=n2-gauss-box width=0.6}
Bir kutu ve altı yüzü; her yüzün merkezinde dış birim normal vardır. $x_1 = a_1$ ve $x_1 = b_1$ yüzlerinin normalleri $-\mathbf{e}_1$ ve $\mathbf{e}_1$'dir, bu yüzden bu yüzler vektör alanının yalnızca ilk koordinatı $F_1$'i görür. $x_1$ eksenine paralel bir doğru parçası kutuya bu yüzlerden birinden girer, ötekinden çıkar.
:::

::: theorem thm:gauss-box (Kutu için Gauss teoremi)
$Q$, $\mathbb{R}^3$ içinde bir kutu olsun ve $\mathbf{F}$, $Q$'yu içeren bir açık küme üzerinde $C^1$ sınıfından bir vektör alanı olsun. O zaman şu eşitlik geçerlidir:
$$ \iint_{\partial Q} \mathbf{F} \cdot d\mathbf{S} = \iiint_Q \operatorname{div} \mathbf{F} \, dV , $$ {#eq:sg-gauss-box}
burada $\partial Q$ üzerinde dış normal alınır.
:::

::: proof
Normalleri $\pm \mathbf{e}_1$ olan iki yüzün $\iiint_Q \partial F_1 / \partial x_1 \, dV$ verdiğini gösteririz. Diğer iki çift için aynı akıl yürütme $\partial F_2 / \partial x_2$ ve $\partial F_3 / \partial x_3$ integrallerini verir ve toplam @eq:sg-gauss-box olur.

$x_1 = b_1$ yüzünde $\mathbf{F} \cdot \mathbf{n} = F_1$, $x_1 = a_1$ yüzünde $\mathbf{F} \cdot \mathbf{n} = -F_1$'dir. Her yüz, uzayda taşınmış bir $A = [a_2, b_2] \times [a_3, b_3]$ dikdörtgenidir ve $dS = dx_2 \, dx_3$'tür. Böylece iki yüzün katkısı şudur:
$$ \iint_A \big( F_1(b_1, x_2, x_3) - F_1(a_1, x_2, x_3) \big) \, dx_2 \, dx_3 = \iint_A \int_{a_1}^{b_1} \frac{\partial F_1}{\partial x_1}(x_1, x_2, x_3) \, dx_1 \, dx_2 \, dx_3 , $$
burada son eşitlik, sabit $(x_2, x_3)$ için $x_1$ değişkeninde analizin temel teoreminden gelir. $\partial F_1 / \partial x_1$ fonksiyonu $Q$ üzerinde süreklidir, bu yüzden Fubini teoremi (@thm:fubini-box) ardışık integrali $\iiint_Q \partial F_1 / \partial x_1 \, dV$ integraline çevirir.
:::

::: lean thm:gauss-box
:::

Aynı ispat, $\mathbb{R}^n$ içindeki $2n$ yüzlü bir kutu için de geçerlidir. $n = 2$ için bu, bir dikdörtgen üzerinde Green teoreminin akı biçimidir (@prop:green-flux-form).

::: example ex:sg-cube-again (Bölüm 14'teki küp)
@ex:surf-cube-flux örneğinde $\mathbf{F}(\mathbf{x}) = \mathbf{x}$ alanının birim küpten dışarı akısı 3'tü. Diverjansı 3'tür ve küpün hacmi 1'dir, bu yüzden @thm:gauss-box hemen 3 verir. $[0, 2]^3$ küpü için $3 \cdot 8 = 24$ verir. Birim küp üzerinde $(x^2, \ y^2, \ z^2)$ alanı için $\iiint (2x + 2y + 2z) \, dV = 3$ verir.
:::

Şimdi @eq:sg-div-limit eşitliğini ispatlayalım. $Q_h$, merkezi $\mathbf{p}$ olan ve kenarı $h$ olan küp olsun. @thm:gauss-box gereğince $Q_h$'den dışarı akı $\iiint_{Q_h} \operatorname{div} \mathbf{F} \, dV$'dir. $\varepsilon > 0$ olsun. Diverjans süreklidir, bu yüzden $h$ küçükken $Q_h$ üzerinde $\operatorname{div} \mathbf{F}(\mathbf{p})$'den $\varepsilon$'dan az farklıdır. O zaman akı, $h^3 \operatorname{div} \mathbf{F}(\mathbf{p})$'den en çok $h^3 \varepsilon$ kadar farklıdır. Bu, @eq:sg-div-limit eşitliğidir.

## Temel cisimler

İki grafik arasındaki bir cisim, @def:elementary-region içindeki temel bölgenin uzaydaki benzeridir. Gauss teoremi için böyle bir betimleme üç yönün her birinde gerekir.

::: definition def:elementary-solid (Temel cisim)
Üç koordinatın her biri için aşağıdaki biçimde olan bir $E \subseteq \mathbb{R}^3$ kümesine **temel cisim** (elementary solid) denir. $z$ koordinatı için bu biçim şudur:
$$ E = \{ (x, y, z) : (x, y) \in D, \ \varphi(x, y) \le z \le \psi(x, y) \} , $$
burada $D$, $xy$-düzleminin bir temel bölgesidir ve $\varphi \le \psi$, $D$ üzerinde sürekli, $D$'nin içinde $C^1$ sınıfından fonksiyonlardır. $x$ ve $y$ koordinatları için de harflerin rolleri değiştirilerek aynısı geçerlidir. Ayrıca $E$'nin sınırı sonlu sayıda regüler yüzey yamasından oluşur.
:::

::: lean def:elementary-solid
:::

Kutular, dört yüzlüler, yuvarlar ve dolu silindirler temel cisimlerdir. $a$ yarıçaplı yuvar için $D$ bölgesi $a$ yarıçaplı disktir ve $\psi = -\varphi = \sqrt{a^2 - x^2 - y^2}$'dir. Bu fonksiyonun $x^2 + y^2 = a^2$ çemberinde türevi yoktur ve tanımın türevi yalnızca $D$'nin içinde istemesinin nedeni budur. Dolu bir koni temel cisim değildir, çünkü ucu $D$'nin içinde bir noktadır ve orada $\varphi$'nin türevi yoktur. Bir temel cismin sınırının üç parçası vardır; @fig:sg-gauss-elementary içindeki resme bakın. Bunlar üst yüz, yani $\psi$'nin grafiği; alt yüz, yani $\varphi$'nin grafiği; ve yan duvardır. Yan duvar, $(x, y)$'nin $\partial D$ üzerinde ve $\varphi \le z \le \psi$ olduğu $(x, y, z)$ noktalarının kümesidir. Yan duvar düşeydir ve boş olabilir.

::: figure fig:sg-gauss-elementary {fig=n2-gauss-elementary width=0.75}
$xy$-düzleminin bir $D$ diski üzerinde, aşağıda $\varphi$'nin grafiği ile yukarıda $\psi$'nin grafiği arasında kalan bir cisim. Dış normal üstte yukarı, altta aşağı, düşey yan duvarda yana doğrudur. Düşey bir doğru parçası cisme alttan girer, üstten çıkar.
:::

::: theorem thm:gauss-elementary (Temel cisim için Gauss teoremi) {lean="none: the proof needs flux integrals over the curved faces of an elementary solid, and it is long"}
$E$ bir temel cisim olsun ve $\mathbf{F}$, $E$'yi içeren bir açık küme üzerinde $C^1$ sınıfından bir vektör alanı olsun. O zaman şu eşitlik geçerlidir:
$$ \iint_{\partial E} \mathbf{F} \cdot d\mathbf{S} = \iiint_E \operatorname{div} \mathbf{F} \, dV , $$ {#eq:sg-gauss}
burada $\partial E$ üzerinde dış normal alınır.
:::

::: proof
$\mathbf{F} = (P, Q, R)$ yazalım. $E$'nin $z$ yönündeki betimlemesiyle şu eşitliği ispatlayacağız:
$$ \iint_{\partial E} (0, 0, R) \cdot d\mathbf{S} = \iiint_E \frac{\partial R}{\partial z} \, dV $$ {#eq:sg-gauss-third}
$x$ ve $y$ yönlerindeki betimlemeler $P$ ve $Q$ için aynı formülleri verir ve toplam @eq:sg-gauss olur.

Yan duvarda normal yataydır, bu yüzden $(0, 0, R) \cdot \mathbf{n} = 0$ olur ve duvar 0 verir. Üst yüz, $D$ üzerinde $\psi$'nin grafiğidir ve dış normali yukarı bakar. $(0, 0, R)$ alanı için @eq:surf-graph-flux gereğince üst yüz $\iint_D R(x, y, \psi(x, y)) \, dA$ verir. $\psi$'nin türevleri yalnızca $D$'nin içinde varsa, yuvarda olduğu gibi, @eq:surf-graph-flux eşitliğini $D$'nin içindeki daha küçük bölgelere uygularız ve bunları $D$'ye doğru büyütürüz; bu, @ex:surf-hemisphere-graph örneğindeki gibidir. $R(x, y, \psi(x, y))$ integrandı $D$ üzerinde süreklidir, bu yüzden limit aynı integraldir. Bu limitin ayrıntılarını atlıyoruz. Alt yüz $\varphi$'nin grafiğidir ve dış normali aşağı, yani grafik yamasının normalinin tersine bakar. Böylece alt yüz $-\iint_D R(x, y, \varphi(x, y)) \, dA$ verir. Bunlar birlikte şunu verir:
$$ \iint_{\partial E} (0, 0, R) \cdot d\mathbf{S} = \iint_D \big( R(x, y, \psi) - R(x, y, \varphi) \big) \, dA = \iint_D \int_{\varphi(x, y)}^{\psi(x, y)} \frac{\partial R}{\partial z} \, dz \, dA , $$
burada son eşitlik $z$ değişkeninde analizin temel teoreminden gelir. Sağ taraf, iki grafik arasındaki bir cisim için Fubini teoremi (@eq:mult-fubini-solid) gereğince $\iiint_E \partial R / \partial z \, dV$ integraline eşittir.
:::

## Örnekler

::: example ex:sg-gauss-cylinder (Bir silindir)
$E$, $x^2 + y^2 \le 4$, $0 \le z \le 3$ dolu silindiri ve $\mathbf{F} = (x^3, \ y^3, \ z^2)$ olsun. Eğri yan yüzden ve iki diskten geçen akı için üç integral gerekir. Gauss teoremiyle $\operatorname{div} \mathbf{F} = 3x^2 + 3y^2 + 2z$ olur ve silindirik koordinatlarda şu bulunur:
$$ \iiint_E \operatorname{div} \mathbf{F} \, dV = \int_0^3 \int_0^{2\pi} \int_0^2 (3s^2 + 2z) \, s \, ds \, d\theta \, dz = \int_0^3 2\pi (12 + 4z) \, dz = 72\pi + 36\pi = 108\pi . $$
:::

$\mathbf{F} = (x, 0, 0)$, $(0, y, 0)$ ya da $(0, 0, z)$ ile $\operatorname{div} \mathbf{F} = 1$ olur ve teorem $E$'nin hacmini bir akı olarak verir. Üç alanın ortalaması $\mathbf{x}/3$'tür, bu yüzden şu eşitlik geçerlidir:
$$ \operatorname{vol}(E) = \frac{1}{3} \iint_{\partial E} \mathbf{x} \cdot \mathbf{n} \, dS . $$ {#eq:sg-volume-flux}
$a$ yarıçaplı yuvar için küre üzerinde $\mathbf{x} \cdot \mathbf{n} = a$'dır ve formül $\frac{1}{3} a \cdot 4\pi a^2 = \frac{4}{3}\pi a^3$ verir.

## Teoremi sayısal olarak kontrol etmek

Örneklerdeki `FluxOut` fonksiyonu, bir kutudan dışarı akıyı her yüz için orta nokta kuralıyla yüz yüz hesaplar. `DivIntegral` fonksiyonu, diverjansın üç katlı integralini $m^3$ küçük kutu üzerinde orta nokta kuralıyla hesaplar. Akı döngüsü, @thm:gauss-box ispatındaki gibi, normalleri $\pm \mathbf{e}_k$ olan iki yüzü eşler:

```go file=examples/N2/boxflux/boxflux.go region=flux
sum := 0.0
for k := 0; k < 3; k++ {
    i, j := (k+1)%3, (k+2)%3 // the coordinates along the two faces
    hi, hj := (b[i]-a[i])/float64(m), (b[j]-a[j])/float64(m)
    for s := 0; s < m; s++ {
        for t := 0; t < m; t++ {
            var p, q [3]float64 // the matching points on the two faces
            p[i] = a[i] + (float64(s)+0.5)*hi
            p[j] = a[j] + (float64(t)+0.5)*hj
            q = p
            p[k], q[k] = b[k], a[k]
            sum += (F(p)[k] - F(q)[k]) * hi * hj
        }
    }
}
return sum
```

@ex:sg-gauss-cylinder örneğindeki alan için $[0, 1] \times [0, 2] \times [0, 3]$ kutusunda her iki fonksiyon da orta nokta kuralının hatası farkıyla $48$ verir. Bu hata $1/m^2$ gibi azalır (@exr:sg-box-compute).

::: check chk:sg-gauss
1. @thm:gauss-box yardımıyla $\mathbf{F} = (xy, \ yz, \ zx)$ alanının $[0, 1]^3$ birim küpünden dışarı akısını hesaplayın.
2. @eq:sg-volume-flux eşitliğini kullanarak köşeleri $\mathbf{0}$, $\mathbf{e}_1$, $\mathbf{e}_2$ ve $\mathbf{e}_3$ olan dört yüzlünün hacmini hesaplayın. Yüzlerinden üçünde neden $\mathbf{x} \cdot \mathbf{n} = 0$ olur?
:::
