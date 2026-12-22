---
title: Bir haritanın çatısı ve Christoffel sembolleri
source: content/G3-curves-and-surfaces/07-theorema-egregium/01-egr-christoffel.md
source_hash: "28056942"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzaydaki bir eğrinin Frenet çatısı vardır ve Bölüm 1'deki Frenet denklemleri çatının türevini yine çatının kendisi cinsinden verir. Bir yüzeyin bir haritasının da çatısı vardır. $\mathbf{x}$ haritasının her noktasında $\mathbf{x}_u$, $\mathbf{x}_v$ vektörleri ve harita normali $\mathbf{N}$, $\mathbb{R}^3$ için bir tabandır. Bu üç vektörün türevlerini bu tabanda yazarız. Bu bölümde bütün haritalar pürüzsüzdür. Böylece her mertebeden türev alabiliriz ve @thm:schwarz ile türevlerin sırasını değiştirebiliriz.

## Çatının türevleri

$\langle \mathbf{N}, \mathbf{N} \rangle = 1$ olduğundan $\mathbf{N}$'nin türevleri teğettir ve @eq:gmap-weingarten bunları $\mathbf{x}_u$, $\mathbf{x}_v$ tabanında verir. $\mathbf{x}_u$ ve $\mathbf{x}_v$'nin türevleri ikinci türevler olan $\mathbf{x}_{uu}$, $\mathbf{x}_{uv} = \mathbf{x}_{vu}$ ve $\mathbf{x}_{vv}$'dir. Bunların bir normal kısmı ve bir teğet kısmı vardır. $\langle \mathbf{N}, \mathbf{x}_u \rangle = \langle \mathbf{N}, \mathbf{x}_v \rangle = 0$ olduğundan normal kısımlar @eq:gmap-efg ile $e$, $f$, $g$'dir. Teğet kısımların katsayılarına ad veririz.

::: definition def:egr-christoffel (Christoffel sembolleri)
$\mathbf{x} \colon U \to S$, harita normali $\mathbf{N}$ olan bir harita olsun. $\mathbf{x}$ haritasının **Christoffel sembolleri** (Christoffel symbols), $k = 1, 2$ ve $ij = 11, 12, 22$ için $U$ üzerinde tanımlı olan ve şu eşitlikleri sağlayan altı $\Gamma^k_{ij}$ fonksiyonudur:
$$ \begin{aligned} \mathbf{x}_{uu} &= \Gamma^1_{11}\,\mathbf{x}_u + \Gamma^2_{11}\,\mathbf{x}_v + e\,\mathbf{N} , \\ \mathbf{x}_{uv} &= \Gamma^1_{12}\,\mathbf{x}_u + \Gamma^2_{12}\,\mathbf{x}_v + f\,\mathbf{N} , \\ \mathbf{x}_{vv} &= \Gamma^1_{22}\,\mathbf{x}_u + \Gamma^2_{22}\,\mathbf{x}_v + g\,\mathbf{N} . \end{aligned} $$ {#eq:egr-frame}
$\mathbf{x}_{vu} = \mathbf{x}_{uv}$ olduğundan $\Gamma^k_{21} = \Gamma^k_{12}$ de yazarız.
:::

::: lean def:egr-christoffel
:::

$1$ indisi $u$'yu, $2$ indisi $v$'yi temsil eder. Böylece $\Gamma^k_{ij}$, $i$-inci taban vektörünün $j$-inci yöndeki türevinde $k$-ıncı taban vektörünün katsayısıdır. @eq:egr-frame ve @eq:gmap-weingarten birlikte bütün çatının türevlerini verir. Bunlar [Gauss-Weingarten denklemleri]{.idx}dir ve Frenet denklemlerinin rolünü oynarlar. @fig:egr-frame içindeki resim, bir koordinat eğrisi boyunca çatıyı gösterir.

::: figure fig:egr-frame {fig=g3-egr-frame width=1.0}
Simit haritasının $\mathbf{x}_u$ (mavi), $\mathbf{x}_v$ (turuncu) ve $\mathbf{N}$ (yeşil) çatısı, $v = 0.6$ koordinat eğrisinin beş noktasında (solda). Çatı döner ve vektörlerinin uzunluğu eğri boyunca değişir. Sağda: $\mathbf{x}_{uu}$'nun çatıdaki üç bileşeni, $\Gamma^1_{11} = 0$, $\Gamma^2_{11} = (A + R\cos v)\sin v/R$ ve $e$, $v$'nin fonksiyonları olarak, $A = 2$ ve $R = 0.8$ için. Simit bir dönel yüzey olduğundan bunlar $u$'ya bağlı değildir, bu yüzden soldaki eğri boyunca sabittirler. Noktalar $v = 0.6$ değerini gösterir.
:::

## Birinci temel formdan semboller

Gauss-Weingarten denklemleri dışsal veri gibi görünür. $e$, $f$, $g$ ve $a_{ij}$ katsayıları normale bağlıdır. Christoffel sembolleri ise bağlı değildir: $E$, $F$, $G$ ve bunların birinci türevleri ile belirlenirler.

::: proposition prop:egr-christoffel-formulas (E, F, G'den Christoffel sembolleri)
Bir haritanın Christoffel sembolleri, şu üç doğrusal sistemin çözümleridir:
$$ \begin{aligned} E\,\Gamma^1_{11} + F\,\Gamma^2_{11} &= \tfrac12 E_u , & F\,\Gamma^1_{11} + G\,\Gamma^2_{11} &= F_u - \tfrac12 E_v , \\ E\,\Gamma^1_{12} + F\,\Gamma^2_{12} &= \tfrac12 E_v , & F\,\Gamma^1_{12} + G\,\Gamma^2_{12} &= \tfrac12 G_u , \\ E\,\Gamma^1_{22} + F\,\Gamma^2_{22} &= F_v - \tfrac12 G_u , & F\,\Gamma^1_{22} + G\,\Gamma^2_{22} &= \tfrac12 G_v . \end{aligned} $$ {#eq:egr-christoffel-systems}
Her sistemin matrisi @eq:ffm-matrix içindeki $M$'dir, bu yüzden tek bir çözümü vardır. $F = 0$ ise
$$ \Gamma^1_{11} = \frac{E_u}{2E} , \quad \Gamma^2_{11} = -\frac{E_v}{2G} , \quad \Gamma^1_{12} = \frac{E_v}{2E} , \quad \Gamma^2_{12} = \frac{G_u}{2G} , \quad \Gamma^1_{22} = -\frac{G_u}{2E} , \quad \Gamma^2_{22} = \frac{G_v}{2G} . $$ {#eq:egr-christoffel-orthogonal}
:::

::: proof
@eq:egr-frame içindeki her satırın $\mathbf{x}_u$ ile ve $\mathbf{x}_v$ ile iç çarpımını alın. Normal terim düşer ve @eq:egr-christoffel-systems sistemlerinin sol tarafları kalır. Sağ taraflar için ikinci türevlerin $\mathbf{x}_u$ ve $\mathbf{x}_v$ ile altı çarpımına ihtiyacımız var. $E = \langle \mathbf{x}_u, \mathbf{x}_u \rangle$ ve $G = \langle \mathbf{x}_v, \mathbf{x}_v \rangle$ ifadelerinin türevleri şunları verir:
$$ \langle \mathbf{x}_{uu}, \mathbf{x}_u \rangle = \tfrac12 E_u , \quad \langle \mathbf{x}_{uv}, \mathbf{x}_u \rangle = \tfrac12 E_v , \quad \langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle = \tfrac12 G_u , \quad \langle \mathbf{x}_{vv}, \mathbf{x}_v \rangle = \tfrac12 G_v . $$
$F = \langle \mathbf{x}_u, \mathbf{x}_v \rangle$ ifadesinin türevleri $F_u = \langle \mathbf{x}_{uu}, \mathbf{x}_v \rangle + \langle \mathbf{x}_u, \mathbf{x}_{uv} \rangle$ ve $F_v = \langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle + \langle \mathbf{x}_u, \mathbf{x}_{vv} \rangle$ verir. Böylece
$$ \langle \mathbf{x}_{uu}, \mathbf{x}_v \rangle = F_u - \tfrac12 E_v , \qquad \langle \mathbf{x}_{vv}, \mathbf{x}_u \rangle = F_v - \tfrac12 G_u . $$ {#eq:egr-second-products}
Bu, @eq:egr-christoffel-systems sistemlerini verir. Her sistemin determinantı $EG - F^2 > 0$'dır. $F = 0$ olduğunda her sistem, her birinde bir bilinmeyen olan iki denkleme ayrılır ve çözümleri @eq:egr-christoffel-orthogonal ile verilenlerdir.
:::

::: lean prop:egr-christoffel-formulas
:::

::: example ex:egr-polar (Kutupsal koordinatlarda düzlem)
$r > 0$ için $\mathbf{x}(r, \theta) = (r\cos\theta, r\sin\theta, 0)$ haritasında $E = 1$, $F = 0$, $G = r^2$'dir. @eq:egr-christoffel-orthogonal ile sıfır olmayan semboller yalnızca şunlardır:
$$ \Gamma^1_{22} = -r , \qquad \Gamma^2_{12} = \frac1r . $$
Bunu doğrudan görebiliriz: $\mathbf{x}_{\theta\theta} = -(r\cos\theta, r\sin\theta, 0) = -r\,\mathbf{x}_r$ ve $\mathbf{x}_{r\theta} = (-\sin\theta, \cos\theta, 0) = \frac1r\,\mathbf{x}_\theta$. Demek ki düz bir yüzeyin Christoffel sembollerinin sıfır olması gerekmez. Semboller yüzeye olduğu kadar koordinatlara da bağlıdır.
:::

::: example ex:egr-revolution (Dönel yüzeyler)
@prop:gcv-revolution içindeki $\mathbf{x}(u, v) = (\varphi(v)\cos u, \varphi(v)\sin u, \psi(v))$ haritası için $E = \varphi^2$, $F = 0$, $G = 1$'dir. Böylece $E_u = 0$ ve $E_v = 2\varphi\varphi'$ olur ve @eq:egr-christoffel-orthogonal şunu verir:
$$ \Gamma^1_{12} = \frac{\varphi'}{\varphi} , \qquad \Gamma^2_{11} = -\varphi\varphi' , $$
Diğer dört sembol sıfırdır. Simit için $\varphi(v) = A + R\cos v$, yay uzunluğu olmayan $v$ açısının bir fonksiyonudur. O zaman $G = R^2$ olur ve ikinci sembol $-\varphi\varphi'/R^2$'dir.
:::

Bir yerel izometri $\boldsymbol{\varphi}$, bir $\mathbf{x}$ haritasını aynı $E$, $F$, $G$ değerlerine sahip bir $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$ haritasına götürür (@thm:ffm-isometry-criterion). @prop:egr-christoffel-formulas ile iki haritanın Christoffel sembolleri de aynıdır. Yüzeyde yaşayan ve yalnızca uzunlukları ölçebilen bir böcek bunları hesaplayabilir. Bölüm 8, bunların böcek için ne anlama geldiğini gösterir: bir eğrinin ivmesinin teğet kısmını verirler.

## Sembolleri hesaplamak

Önerme, yalnızca $E$, $F$, $G$ fonksiyonlarını gerektiren bir algoritma verir. Uzaya bir dönüşüm gerekmez.

::: algorithm alg:egr-christoffel (Bir metrikten Christoffel sembolleri)
Girdi: $U$ üzerinde $E$, $F$, $G$ fonksiyonları, bir $(u, v)$ noktası ve bir $h$ adımı.

1. $E$, $F$, $G$'nin altı birinci türevini $(u, v)$ noktasında, $h$ adımıyla merkezî farklarla hesaplayın.
2. Her $ij = 11, 12, 22$ için @eq:egr-christoffel-systems sistemlerinin sağ taraflarını oluşturun ve $M$ matrisli sistemi Cramer kuralıyla çözün.
3. Altı sembolü döndürün.
:::

::: lean alg:egr-christoffel
:::

```go file=examples/G3/surface/intrinsic.go region=christoffel
// Christoffel returns the symbols Gamma^k_ij at (u, v) as gam[k][i][j], where the index 0 stands for u and
// 1 for v. For each pair i, j it solves the two equations E Gamma^1 + F Gamma^2 = a, F Gamma^1 + G Gamma^2 = b,
// whose right sides a, b are the derivatives of E, F, G, found by central differences with the step h.
func Christoffel(m Metric, u, v, h float64) (gam [2][2][2]float64) {
    s := sample(m, u, v, h)
    E, F, G := s[1][1][0], s[1][1][1], s[1][1][2]
    Eu, Fu, Gu := s.du(0, h), s.du(1, h), s.du(2, h)
    Ev, Fv, Gv := s.dv(0, h), s.dv(1, h), s.dv(2, h)
    rhs := [2][2][2]float64{
        {{Eu / 2, Fu - Ev/2}, {Ev / 2, Gu / 2}},
        {{Ev / 2, Gu / 2}, {Fv - Gu/2, Gv / 2}},
    }
    det := E*G - F*F
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            a, b := rhs[i][j][0], rhs[i][j][1]
            gam[0][i][j] = (G*a - F*b) / det
            gam[1][i][j] = (E*b - F*a) / det
        }
    }
    return gam
}
```

`Metric`, bir noktada $E$, $F$, $G$ değerlerini döndüren bir Go fonksiyonudur. `Induced` fonksiyonu bir haritayı, @alg:ffm-coefficients algoritmasının hesapladığı metriğe çevirir. Testler, @ex:egr-polar içindeki kutupsal düzlemi $10^{-7}$ hassasiyetle kontrol eder. Simit üzerinde ayrıca @eq:egr-frame denklemini de kontrol ederler: $\mathbf{x}_{uu} - \Gamma^1_{11}\mathbf{x}_u - \Gamma^2_{11}\mathbf{x}_v$ vektörü yüzeye diktir.

::: check chk:egr-christoffel
1. Düzlemin $(u, v, 0)$ haritasının ve silindirin $(\cos u, \sin u, v)$ haritasının Christoffel sembollerini bulun.
2. Bir haritada $E = G = \lambda(u, v)$ ve $F = 0$ olsun. Altı Christoffel sembolünü $\lambda$ ve türevleriyle yazın.
:::
