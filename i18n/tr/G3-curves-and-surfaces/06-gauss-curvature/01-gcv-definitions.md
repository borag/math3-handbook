---
title: Şekil operatöründen iki sayı
source: content/G3-curves-and-surfaces/06-gauss-curvature/01-gcv-definitions.md
source_hash: "083d9848"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S$, birim normal alanı $\mathbf{N}$ olan yönlendirilmiş bir regüler yüzey olsun ve $W_{\mathbf{p}} = -d\mathbf{N}_{\mathbf{p}}$, onun $\mathbf{p}$ noktasındaki şekil operatörü olsun (@def:gmap-shape-operator). Bu, $T_{\mathbf{p}}S$ düzleminin öz-eşlenik bir dönüşümüdür ve özdeğerleri $k_1 \ge k_2$ asli eğriliklerdir (@def:gmap-principal-curvatures). Bir düzlemin doğrusal dönüşümünün taban seçimine bağlı olmayan iki sayısı vardır: determinantı ve izi.

## Tanımlar

::: definition def:gcv-gauss-curvature (Gauss eğriliği)
$S$'nin $\mathbf{p}$ noktasındaki **Gauss eğriliği** (Gauss curvature) $K(\mathbf{p}) = \det W_{\mathbf{p}} = k_1 k_2$ sayısıdır.
:::

::: lean def:gcv-gauss-curvature
:::

::: definition def:gcv-mean-curvature (Ortalama eğrilik)
$S$'nin $\mathbf{p}$ noktasındaki **ortalama eğrilik** (mean curvature) $H(\mathbf{p}) = \frac{1}{2}\operatorname{tr} W_{\mathbf{p}} = \frac{1}{2}(k_1 + k_2)$ sayısıdır.
:::

::: lean def:gcv-mean-curvature
:::

Buna göre bir nokta, $K > 0$ ise eliptik, $K < 0$ ise hiperbolik, $K = 0$ ise parabolik ya da düzlemseldir (@def:gmap-point-types). $\mathbf{N}$ yerine $-\mathbf{N}$ aldığımızda şekil operatörü $-W_{\mathbf{p}}$ olur. $2 \times 2$ bir matrisin determinantı matris işaret değiştirdiğinde değişmez, iz ise değişir. Bu yüzden $K$ yönlendirmeye bağlı değildir ve yönlendirilmiş olsun ya da olmasın her regüler yüzeyde tanımlıdır. Ortalama eğrilik $\mathbf{N}$ ile birlikte işaret değiştirir ve normal seçmeden yalnızca $\lvert H \rvert$ tanımlıdır.

$\lambda > 0$ olmak üzere $\mathbf{p} \mapsto \lambda\mathbf{p}$ homotetisi, yarıçapı $\lambda r$ olan bir kürede olduğu gibi, asli eğrilikleri $\lambda$'ya böler. Dolayısıyla $H$'yi $\lambda$'ya, $K$'yi $\lambda^2$'ye böler. Ortalama eğriliğin birimi uzunluğun tersidir, Gauss eğriliğinin birimi ise alanın tersidir.

## Bir haritada formüller

::: theorem thm:gcv-formulas (Bir haritada Gauss ve ortalama eğrilik)
$\mathbf{x}$, harita normaliyle birlikte alınan bir harita olsun ve $E$, $F$, $G$ ile $e$, $f$, $g$ iki temel formun katsayıları olsun. O zaman
$$ K = \frac{eg - f^2}{EG - F^2} , \qquad H = \frac{eG - 2fF + gE}{2\,(EG - F^2)} . $$ {#eq:gcv-formulas}
İkisi de haritanın görüntüsü üzerinde pürüzsüz fonksiyonlardır.
:::

::: proof
@thm:gmap-weingarten gereğince $W$'nin $\mathbf{x}_u$, $\mathbf{x}_v$ tabanındaki matrisi $M^{-1}B$'dir. Burada $M$, @eq:ffm-matrix ile, $B$ ise @eq:gmap-matrix ile verilir. $M^{-1}B$'nin determinantı $\det B/\det M = (eg - f^2)/(EG - F^2)$'dir. $M^{-1} = \frac{1}{EG - F^2}\begin{pmatrix} G & -F \\ -F & E \end{pmatrix}$ olduğundan $M^{-1}B$'nin köşegen elemanları $(Ge - Ff)/(EG - F^2)$ ve $(-Ff + Eg)/(EG - F^2)$'dir ve toplamları $H$ formülünün iki katıdır. Bu, @eq:gmap-det-trace eşitliğidir. Altı katsayı pürüzsüzdür ve $EG - F^2 > 0$'dır, bu yüzden $K$ ve $H$ pürüzsüzdür.
:::

::: lean thm:gcv-formulas
:::

Asli eğrilikler ikinci dereceden bir denklemin kökleridir, bu yüzden eşit oldukları yerlerde pürüzsüz olmaları gerekmez. Onları $K$ ve $H$'den geri bulabiliriz.

::: proposition prop:gcv-principal-from-kh (K ve H'den asli eğrilikler)
Her noktada $H^2 \ge K$ olur ve eşitlik ancak ve ancak nokta bir göbek noktasıysa sağlanır. Ayrıca
$$ k_{1,2} = H \pm \sqrt{H^2 - K} . $$ {#eq:gcv-principal-from-kh}
Dolayısıyla $k_1$ ve $k_2$, $S$ üzerinde sürekli fonksiyonlardır. $H^2 > K$ olan açık kümede, yani göbek noktası olmayan noktalar kümesinde pürüzsüzdürler.
:::

::: proof
$W_{\mathbf{p}}$'nin [[characteristic-polynomial|karakteristik polinomu]] $\lambda^2 - (\operatorname{tr} W_{\mathbf{p}})\lambda + \det W_{\mathbf{p}} = \lambda^2 - 2H\lambda + K$'dir. Kökleri $k_1$ ve $k_2$'dir ve bunlar $H \pm \sqrt{H^2 - K}$'dir. Ayrıca $H^2 - K = \frac14 (k_1 + k_2)^2 - k_1k_2 = \frac14 (k_1 - k_2)^2 \ge 0$'dır ve bu ifade ancak ve ancak $k_1 = k_2$ ise, yani bir göbek noktasında $0$ olur (@def:gmap-umbilical). $H$ ve $K$ fonksiyonları @thm:gcv-formulas gereğince pürüzsüzdür, karekök $[0, \infty)$ üzerinde sürekli ve $(0, \infty)$ üzerinde pürüzsüzdür ve $H^2 > K$ kümesi açıktır.
:::

::: lean prop:gcv-principal-from-kh
:::

::: example ex:gcv-basic (Beş yüzey)
1. Bir düzlemde $W = 0$'dır, bu yüzden $K = H = 0$.
2. Dışa doğru normalli, yarıçapı $r$ olan kürede $W = -\frac1r\,\mathrm{id}$'dir (@ex:gmap-forms). Dolayısıyla her noktada $K = 1/r^2$ ve $H = -1/r$'dir.
3. Dışa doğru normalli, yarıçapı $r$ olan silindirde $k_1 = 0$ ve $k_2 = -1/r$'dir. Dolayısıyla $K = 0$ ve $H = -1/(2r)$'dir.
4. $z = (x^2 - y^2)/2$ eyerinin orijinde $k_{1,2} = \pm 1$'dir. Dolayısıyla orada $K = -1$ ve $H = 0$'dır.
5. @eq:gmap-torus ile verilen simit için, @eq:gcv-formulas gereğince,
$$ K = \frac{\cos v}{R\,(A + R\cos v)} , \qquad H = -\frac{A + 2R\cos v}{2R\,(A + R\cos v)} . $$ {#eq:gcv-torus}
:::

Dışa doğru normalle kürenin ortalama eğriliği negatiftir. Pek çok kitap kapalı yüzeylerde içe doğru normali seçer, böylece kürede $H = 1/r$ olur. $H$'nin işareti bir kabuldür, $K$'nin işareti ise değildir.

## Bilgisayarla eğrilikler

Bölüm 5'teki `examples/G3/surface` paketi iki temel formu merkezî farklarla hesaplar. Sonra @eq:gcv-formulas, $K$ ve $H$'yi verir.

::: algorithm alg:gcv-curvatures (Bir haritada Gauss ve ortalama eğrilik)
Girdi: bir $\mathbf{x}$ haritası, bir $(u, v)$ noktası ve bir $h$ adımı.

1. $E$, $F$, $G$ değerlerini @alg:ffm-coefficients ile, $e$, $f$, $g$ değerlerini @alg:gmap-principal ile hesaplayın.
2. $K = (eg - f^2)/(EG - F^2)$ ve $H = (eG - 2fF + gE)/(2(EG - F^2))$ değerlerini döndürün.
:::

::: lean alg:gcv-curvatures
:::

```go file=examples/G3/surface/curvature.go region=curvatures
// Curvatures returns the Gauss curvature K = (eg - f^2) / (EG - F^2) and the mean curvature
// H = (eG - 2fF + gE) / (2(EG - F^2)) of x at (u, v), for the chart normal x_u x x_v / |x_u x x_v|. The six
// coefficients come from FirstForm and SecondForm with the step h. K does not depend on the normal; H changes sign
// with it.
func Curvatures(x Patch, u, v, h float64) (K, H float64) {
    E, F, G := FirstForm(x, u, v, h)
    e, f, g := SecondForm(x, u, v, h)
    det := E*G - F*F
    return (e*g - f*f) / det, (e*G - 2*f*F + g*E) / (2 * det)
}
```

@alg:gmap-principal algoritmasının aksine bu algoritma karekök gerektirmez, bu yüzden göbek noktalarında sorun çıkarmaz. Paketin testleri birim küreyi, yarıçapı $2$ olan silindiri ve simidi $v$'nin beş değerinde kontrol eder. Ayrıca @ex:ffm-catenoid içindeki katenoidi ve helikoidi, bir grafiği ve yarı eksenleri $3$, $2$, $1$ olan elipsoidi de kontrol eder. Hepsi tam değerlerle $10^{-5}$ ya da daha iyi bir hassasiyetle uyuşur.

::: check chk:gcv-definitions
1. Bir noktada asli eğrilikler $3$ ve $-1$'dir. $K$ ve $H$'yi bulun, sonra ters normal için yeniden bulun.
2. Bir noktada $K = 4$ ve $H = -2$'dir. Noktanın bir göbek noktası olduğunu gösterin ve $W_{\mathbf{p}}$'yi bulun.
:::
