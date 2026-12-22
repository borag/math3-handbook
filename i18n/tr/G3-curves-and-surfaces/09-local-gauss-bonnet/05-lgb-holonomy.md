---
title: Holonomi
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/05-lgb-holonomy.md
source_hash: "b802d072"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kuzey kutbunda, boylamı $0^\circ$ olan meridyen boyunca uzanan bir okla durun. Bu meridyen boyunca ekvatora yürüyün ve oku paralel tutun, böylece ok hep güneyi göstersin. Ekvator boyunca doğuya, $90^\circ$ boylamına yürüyün: ok hâlâ güneyi gösterir ve yolunuza dik durur. Kutba geri yürüyün: ok güneyi gösterir, şimdi tam arkanızdadır. Kutupta ok $90^\circ$ meridyeni boyunca uzanır, yani oku hiç çevirmediğiniz hâlde bir dik açı kadar dönmüştür. @fig:lgb-holonomy içindeki resim yürüyüşü gösteriyor. $\pi/2$ açısı, yürüyüşün çevrelediği üçgenin alanıdır ve bu kısım bunun bir rastlantı olmadığını ispatlar.

::: figure fig:lgb-holonomy {fig=g3-lgb-holonomy width=0.7}
Köşeleri kuzey kutbunda ve ekvatorun $0^\circ$ ile $90^\circ$ boylamlarında olan jeodezik üçgenin çevresinde paralel taşıma ile taşınan bir vektör (koyu oklar). Vektör kutupta ilk meridyen boyunca başlar (renkli ok) ve ikinci meridyen boyunca geri gelir (renkli ok), üçgenin alanı olan $\pi/2$ kadar dönmüş olarak.
:::

## Holonomi açısı

Bölüm 8, bir eğri boyunca paralel taşımayı tanımlar: başlangıçtaki her $\mathbf{w}_0$ teğet vektörü için, eğri boyunca $\mathbf{w}(0) = \mathbf{w}_0$ olan tek bir paralel $\mathbf{w}$ alanı vardır. Eğrisel bir çokgen boyunca her kenar boyunca sırayla taşırız ve her kenara, kendinden önceki kenarın bittiği vektörle başlarız. Sonuç, bütün eğri boyunca sürekli olan ve her kenarda paralel olan bir $\mathbf{w}$ alanıdır.

Paralel bir alan uzunluğunu korur, çünkü $(\mathbf{w} \cdot \mathbf{w})' = 2\,\mathbf{w}' \cdot \mathbf{w} = 2\,\frac{D\mathbf{w}}{dt} \cdot \mathbf{w} = 0$ olur; $\mathbf{w}' - D\mathbf{w}/dt$ yüzeye normaldir. Açıları da korur: $\mathbf{v}$ ve $\mathbf{w}$ bir kenar boyunca birim paralel alanlarsa ve $\varphi$, $\mathbf{v}$'den $\mathbf{w}$'ye bir açıysa, @thm:lgb-angle-derivative gereğince $\varphi' = 0$ olur. Eğrisel bir çokgen boyunca $\varphi$, @thm:gpc-lifting gereğince süreklidir ve her kenarda sabittir, dolayısıyla sabittir.

Şimdi $\boldsymbol{\alpha} \colon [0, \ell] \to S$, yönlendirilmiş bir yüzey üzerinde kapalı bir eğrisel çokgen olsun ve $\boldsymbol{\alpha}(0) = \boldsymbol{\alpha}(\ell) = \mathbf{p}$ olsun. $\mathbf{v}$, bu eğri boyunca bir $\mathbf{v}(0)$ birim vektörüyle başlayan paralel alan olsun. $\Delta$ da $T_{\mathbf{p}}S$ teğet düzleminde $\mathbf{v}(0)$'dan $\mathbf{v}(\ell)$'ye bir açı olsun, öyle ki $\mathbf{v}(\ell)$, $\mathbf{v}(0)$'ın $\Delta$ kadar döndürülmüş hâli olsun. İkinci bir birim paralel alan $\mathbf{w}$ için, $\mathbf{v}$'den $\mathbf{w}$'ye açı $0$'da ve $\ell$'de aynıdır. Dolayısıyla $\mathbf{w}(\ell)$, $\mathbf{w}(0)$'ın aynı $\Delta$ kadar döndürülmüş hâlidir. Paralel taşıma uzunlukları koruduğundan, bu $\mathbf{p}$ noktasındaki her teğet vektör için, uzunluğu ne olursa olsun, geçerlidir.

::: definition def:lgb-holonomy (Holonomi açısı)
$\boldsymbol{\alpha}$, yönlendirilmiş bir yüzey üzerinde kapalı bir eğrisel çokgen olsun ve $\boldsymbol{\alpha}(0) = \boldsymbol{\alpha}(\ell) = \mathbf{p}$ olsun. $\boldsymbol{\alpha}$'nın **holonomi açısı** (holonomy angle) öyle bir $\Delta$ sayısıdır ki, $\boldsymbol{\alpha}$ boyunca paralel taşıma, $\mathbf{p}$ noktasındaki her teğet vektörü $T_{\mathbf{p}}S$ içinde $\Delta$ kadar döndürülmüş aynı vektöre götürür. Bu sayı $2\pi$'nin bir katı farkıyla tanımlıdır.
:::

::: lean def:lgb-holonomy
:::

Düzlemde paralel bir alan sabittir, bu yüzden her kapalı eğrinin holonomi açısı $0$'dır. Bir yüzeyde holonomi açısı, yüzeyin eğrinin içinde bir düzlemden ne kadar uzak olduğunu ölçer.

## Holonomi teoremi

::: theorem thm:lgb-holonomy (Holonomi ve eğrilik)
$R$, yönlendirilmiş bir yüzeyin basit bir bölgesi olsun ve $\boldsymbol{\alpha}$ onun pozitif yönlendirilmiş sınırı olsun. O zaman $\boldsymbol{\alpha}$'nın holonomi açısı şudur:
$$ \Delta = \iint_R K\,dA \pmod{2\pi} . $$ {#eq:lgb-holonomy}
:::

::: proof
$\mathbf{x} \colon U \to S$ pozitif harita olsun ve $D \subseteq U$, @def:lgb-simple-region içindeki bölge olsun; $\mathbf{e}_1$, $\mathbf{e}_2$ çatısı ile @sec:lgb-angles kısmındaki $a$ ve $b$ fonksiyonlarını kullanalım. $\mathbf{w}$, $\boldsymbol{\alpha}(s) = \mathbf{x}(u(s), v(s))$ boyunca bir birim paralel alan olsun. $s \mapsto (\mathbf{w} \cdot \mathbf{e}_1, \ \mathbf{w} \cdot \mathbf{e}_2)$ dönüşümü $[0, \ell]$ üzerinde süreklidir, bu yüzden @thm:gpc-lifting gereğince sürekli bir $\psi$ açı fonksiyonu vardır. Her kenarda $\psi$ türevlenebilirdir ve @eq:lgb-parallel gereğince $\psi' = -(au' + bv')$ olur. Böylece şunu elde ederiz:
$$ \psi(\ell) - \psi(0) = -\oint_{\boldsymbol{\beta}} a\,du + b\,dv = \iint_R K\,dA , $$
Burada ikinci adım, @thm:lgb-gauss-bonnet ispatındaki gibi, @eq:lgb-frame-curvature ile Green teoremidir. $s = 0$ ve $s = \ell$ anlarında eğri aynı $\mathbf{p}$ noktasındadır ve orada çatı aynıdır. Dolayısıyla $\mathbf{w}(\ell)$, $\mathbf{w}(0)$'ın $\psi(\ell) - \psi(0)$ kadar döndürülmüş hâlidir.
:::

Bu ispat @thm:lgb-gauss-bonnet ispatından kısadır: dönen teğetler teoremine ihtiyaç duymaz, çünkü paralel bir alan, sınırın teğetinin aksine, köşelerde dönmez. Holonomi açısı eğrinin köşelerine hiç bağlı değildir.

Kısmın başındaki yürüyüş için üçgen, birim kürenin sekizde biridir ve alanı $\pi/2$'dir, dolayısıyla $\Delta = \pi/2$ olur. Birim kürenin doğuya doğru geçilen $v = v_0$ enleminde, soldaki bölge onun kuzeyindeki kalottur ve alanı $2\pi(1 - \sin v_0)$'dır. Böylece $\Delta = 2\pi(1 - \sin v_0) = -2\pi\sin v_0 \pmod{2\pi}$ olur; bu, @ex:lgb-latitude örneğinde çatıdan bulunan dönmedir. $v_0$, $\pi/2$'ye yakın olduğunda kalot küçüktür, $\Delta$ da öyle. Ekvatorda dönme $0$'dır ve yarım kürenin alanı $2\pi$'dir.

## Foucault sarkacı

1851'de Léon Foucault, Paris'te uzun bir telden ağır bir top astı ve onu salınıma bıraktı [@foucault1851]. Bu türden bir sarkaca **Foucault sarkacı** (Foucault pendulum) denir. Saatler boyunca salınım düzlemi zemine göre, yukarıdan bakıldığında saat yönünde, yavaşça döndü. Dünya sarkacın altında döner ve dönme hızını bir enlem boyunca paralel taşıma açıklar.

::: proposition prop:lgb-foucault (Bir enlem çevresinde taşıma)
$\mathbf{w}$, birim kürenin doğuya doğru bir kez geçilen $v = v_0$ enlemi boyunca bir paralel alan olsun. Doğu yönü $\mathbf{e}_1$'e göre açısı, boylamın radyanı başına $\sin v_0$ sabit hızıyla azalır ve bir tur sonunda $2\pi\sin v_0$ kadar azalmıştır.
:::

::: proof
Bu, $a = \sin v_0$, $b = 0$ ve $v' = 0$ ile @eq:lgb-parallel denklemidir, @ex:lgb-latitude içindeki gibi: $\psi' = -\sin v_0 \, u'$.
:::

Modelde asılma noktası Dünya ile birlikte yerin enlemi boyunca, $23.93$ saatlik bir yıldız gününde bir kez hareket eder. Sarkacın salındığı yön, küreye teğet yatay bir vektördür. Topa etki eden kuvvetler, yani yer çekimi ve telin çekimi, salınımın düşey düzleminde yatar, bu yüzden hiçbir şey bu düzlemi düşey etrafında döndürmez. Yönü yalnızca düşey değiştiği kadar değişir; yani türevi küreye normaldir: paralel bir alandır. Doğu ve kuzey yönleriyle zemin, Dünya ile birlikte döner. Böylece @prop:lgb-foucault gereğince salınım düzlemi, kuzey yarım kürede zemine göre saat yönünde, bir yıldız gününde $360^\circ\sin v_0$ kadar döner. Kuzey kutbunda bu bir günde tam bir dönüştür: orada Dünya sarkacın altında döner. Ekvatorda düzlem dönmez. Arada, tam bir dönüş $23.93/\sin v_0$ saat sürer. @fig:lgb-foucault içindeki resim her enlem için bir günlük dönmeyi gösteriyor ve @exr:lgb-paris alıştırması Paris için sayıları istiyor.

::: figure fig:lgb-foucault {fig=g3-lgb-foucault width=1.0}
Foucault sarkacı. (a) Salınım düzleminin bir yıldız gününde döndüğü açı, $360^\circ \sin v_0$, $v_0$ enlemine göre; nokta, $48.85^\circ$ kuzeyde olan Paris'i işaretler. Negatif değerler güney yarım kürede saat yönünün tersine dönmeyi gösterir. (b) Bir tam dönüş için saat sayısı, $23.93/\lvert \sin v_0 \rvert$.
:::

## Bilgisayarla holonomi

Holonomi teoremi, bir vektörü bir eğri boyunca taşıyan ve dönmeyi $K$'nin integraliyle karşılaştıran bir programla test edilebilir. Bir $\boldsymbol{\alpha}(t)$ eğrisi boyunca bir $\mathbf{w}$ teğet alanı, $\mathbf{w}'$ yüzeye normal olduğunda paraleldir. $\mathbf{w} \cdot \mathbf{N} = 0$ olduğundan, $\mathbf{w}'$ vektörünün normal kısmı $(\mathbf{w}' \cdot \mathbf{N})\mathbf{N} = -(\mathbf{w} \cdot \mathbf{N}')\mathbf{N}$ olur, bu yüzden paralel bir alan şu doğrusal denklemi sağlar:
$$ \mathbf{w}' = -(\mathbf{w} \cdot \mathbf{N}')\,\mathbf{N} , $$ {#eq:lgb-transport-ode}
Burada $\mathbf{N}(t)$, $\boldsymbol{\alpha}(t)$ noktasındaki birim normaldir.

::: algorithm alg:lgb-holonomy (Kapalı bir eğrinin holonomisi)
Girdi: bir $\mathbf{x}$ haritası, parçalar hâlinde verilen kapalı bir eğri $t \mapsto (u(t), v(t))$, $0 \le t \le 1$, ve her parçada bir $n$ adım sayısı.

1. İlk noktada $\mathbf{w} = \mathbf{x}_u/\lVert \mathbf{x}_u \rVert$ ile başlayın.
2. Her parçada, @eq:lgb-transport-ode için klasik Runge-Kutta yönteminin $n$ adımını atın; $\mathbf{N}'$'yü merkezî farklarla hesaplayın. Her adımdan sonra yeni noktada $\mathbf{w}$'nin normal kısmını çıkarın ve eski uzunluğuna getirin.
3. İlk $\mathbf{w}_0$ vektöründen son $\mathbf{w}_1$ vektörüne açıyı $\operatorname{atan2}(\mathbf{N} \cdot (\mathbf{w}_0 \times \mathbf{w}_1), \ \mathbf{w}_0 \cdot \mathbf{w}_1)$ olarak döndürün.
:::

::: lean alg:lgb-holonomy
:::

```go file=examples/G3/holonomy/holonomy.go region=transport
// normal returns the unit normal x_u x x_v / |x_u x x_v| of x at the point c(t) of the piece c.
func normal(x surface.Patch, c Piece, t, h float64) Vec {
    u, v := c(t)
    n, _, _ := surface.Normal(x, u, v, h, 0)
    return n
}

// rate returns w' = -<w, N'> N at the parameter t of the piece c, the equation of a parallel field along a curve
// on a surface: the derivative of a parallel field is normal to the surface. N' comes from central differences
// with the step h.
func rate(x surface.Patch, c Piece, t float64, w Vec, h float64) Vec {
    n := normal(x, c, t, h)
    dn := normal(x, c, t+h, h).Sub(normal(x, c, t-h, h)).Scale(1 / (2 * h))
    return n.Scale(-w.Dot(dn))
}

// Transport moves the tangent vector w along the pieces of a closed curve on x, with n steps of the classical
// Runge-Kutta method on each piece. After each step it takes away the normal part of w and restores the length,
// which the exact solution keeps. It returns the vector at the end of the last piece.
func Transport(x surface.Patch, pieces []Piece, w Vec, n int, h float64) Vec {
    length := w.Norm()
    dt := 1 / float64(n)
    for _, c := range pieces {
        for i := 0; i < n; i++ {
            t := float64(i) * dt
            k1 := rate(x, c, t, w, h)
            k2 := rate(x, c, t+dt/2, w.Add(k1.Scale(dt/2)), h)
            k3 := rate(x, c, t+dt/2, w.Add(k2.Scale(dt/2)), h)
            k4 := rate(x, c, t+dt, w.Add(k3.Scale(dt)), h)
            w = w.Add(k1.Add(k2.Scale(2)).Add(k3.Scale(2)).Add(k4).Scale(dt / 6))
            nn := normal(x, c, t+dt, h)
            w = w.Sub(nn.Scale(w.Dot(nn)))
            w = w.Scale(length / w.Norm())
        }
    }
    return w
}

// Holonomy returns the angle in (-pi, pi] by which parallel transport along the closed curve turns the unit
// vector x_u/|x_u| at its start, measured in the tangent plane with the orientation of x_u x x_v.
func Holonomy(x surface.Patch, pieces []Piece, n int, h float64) float64 {
    u, v := pieces[0](0)
    xu, _ := surface.Partials(x, u, v, h)
    w0 := xu.Scale(1 / xu.Norm())
    w1 := Transport(x, pieces, w0, n, h)
    nn := normal(x, pieces[0], 0, h)
    return math.Atan2(nn.Dot(w0.Cross(w1)), w0.Dot(w1))
}
```

Testler, algoritmayı birim kürenin enlemlerinde ve bir simidin $\mathbf{x}(u, v) = ((2 + \cos v)\cos u, \ (2 + \cos v)\sin u, \ \sin v)$ haritasındaki $[u_0, u_1] \times [v_0, v_1]$ dikdörtgenlerinde çalıştırır. Orada $K\,dA = \cos v\,du\,dv$ olur, dolayısıyla dikdörtgenin görüntüsü üzerinde $K$'nin integrali $(u_1 - u_0)(\sin v_1 - \sin v_0)$ olur. Her kenarda $300$ adımla:

| dikdörtgen | holonomi açısı | $\iint K\,dA$ |
|:--|--:|--:|
| $[0, 1] \times [-0.5, 0.7]$ | $1.123643$ | $1.123643$ |
| $[0.3, 2.5] \times [1, 2.8]$ | $-1.114262$ | $-1.114262$ |
| $[1, 1.8] \times [2, 4]$ | $-1.332880$ | $-1.332880$ |
| $[0, 0.6] \times [-2, 2]$ | $1.091157$ | $1.091157$ |

İki sütun dokuz basamağa kadar uyuşuyor. Üçüncü dikdörtgen simidin $K < 0$ olan iç yarısında yer alır ve vektör saat yönünde döner. İkinci dikdörtgen dış yarıya biraz uzanır, dördüncü ise iki yarıya da uzanır.

::: check chk:lgb-holonomy
1. Birim kürenin $z \ge \frac12$ kalotunun sınırının holonomi açısını bulun.
2. Bir silindirde bir vektör $v = \text{sabit}$ çemberi boyunca taşınıyor. Ne kadar döner? @thm:lgb-holonomy neden uygulanmaz?
3. Bir Foucault sarkacı Dünya'nın neresinde tam bir dönüşü iki günde tamamlar?
:::
