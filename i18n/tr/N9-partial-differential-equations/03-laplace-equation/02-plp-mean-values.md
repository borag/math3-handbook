---
title: "Ortalama değerler"
source: content/N9-partial-differential-equations/03-laplace-equation/02-plp-mean-values.md
source_hash: "b6501eee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## $\mathbb{R}^n$'de diverjans teoremi

$V$, $\mathbb{R}^n$'de sınırı pürüzsüz olan sınırlı bir açık küme ve $\nu$ onun dışa doğru birim normali olsun. $F$, $\bar V$ kapanışını içeren bir açık küme üzerinde $C^1$ sınıfından bir vektör alanı olsun. O zaman şu geçerlidir:
$$ \int_V \operatorname{div} F \, dx = \int_{\partial V} F \cdot \nu \, dS . $$ {#eq:plp-divergence}
Burada $dS$, boyutu $n - 1$ olan sınırın yüzey ölçüsüdür. Bu, [[divergence-theorem|diverjans teoremidir]]. N2 onu @thm:gauss-general içinde $\mathbb{R}^3$'teki cisimler için ifade eder ve $\mathbb{R}^n$'de de geçerli olduğunu söyler. Genel biçimi ispatsız kabul ediyoruz. Bu cilt onu buradan başlayarak kullanır; bu bölümün ispatları ise yalnızca yuvarlar için kullanır. $F = \nabla u$ için $\operatorname{div} F = \Delta u$ ve $F \cdot \nu = \partial_\nu u$'dur; bu sonuncusu normal yönündeki türevdir.

$\partial B(x, r)$ küresi üzerinde $dS$ ölçüsü, $S^{n-1}$ birim küresinin $\sigma$ ölçüsünün $r^{n-1}$ katıdır (@def:cvar-surface-measure). Sürekli $f$ için şu geçerlidir:
$$ \int_{\partial B(x, r)} f \, dS = r^{n-1} \int_{S^{n-1}} f(x + r\xi) \, d\sigma(\xi) . $$ {#eq:plp-sphere-scaling}
$f = 1$ ile alan $n \omega_n r^{n-1}$ bulunur.

## Küreler üzerindeki ortalamalar

::: definition def:plp-spherical-mean (Küresel ortalama)
$u$, $r > 0$ olmak üzere $\partial B(x, r)$ küresi üzerinde sürekli olsun. $u$'nun bu küre üzerindeki **küresel ortalama**sı (spherical mean) şudur:
$$ M_u(x, r) = \frac{1}{n \omega_n} \int_{S^{n-1}} u(x + r\xi) \, d\sigma(\xi) = \frac{1}{n \omega_n r^{n-1}} \int_{\partial B(x, r)} u \, dS . $$ {#eq:plp-spherical-mean}
$u$, $x$'te tanımlıysa $M_u(x, 0) = u(x)$ alırız.
:::

::: lean def:plp-spherical-mean
:::

$u$, $\bar B(x, R)$ üzerinde sürekliyse $M_u(x, r)$, $r \in [0, R]$'nin sürekli bir fonksiyonudur. Gerçekten de $u$ bu kompakt yuvar üzerinde düzgün süreklidir. Demek ki $r$, belirli bir $\delta$'dan daha az değiştiğinde $u(x + r\xi)$ bütün $\xi$'ler için birden $\varepsilon$'dan daha az değişir.

::: lemma lem:plp-mean-derivative (Ortalamanın türevi) {lean="none: Mathlib has no derivative of the spherical mean in the radius and no Gauss divergence theorem on a ball"}
$u$, $\bar B(x, R)$'yi içeren bir açık küme üzerinde $C^2$ sınıfından olsun. $0 < r < R$ için şu geçerlidir:
$$ \frac{\partial}{\partial r} M_u(x, r) = \frac{1}{n \omega_n r^{n-1}} \int_{B(x, r)} \Delta u \, dy . $$ {#eq:plp-mean-derivative}
:::

::: proof
$u(x + r\xi)$'nin $r$'ye göre türevi $\nabla u(x + r\xi) \cdot \xi$'dir. Bu türev $[0, R] \times S^{n-1}$ kompakt kümesi üzerinde süreklidir, dolayısıyla bir sabitle sınırlıdır. $\sigma$ ölçüsü sonludur. Demek ki @thm:mct-parameter-derivative integral işareti altında türev almaya izin verir ve şu elde edilir:
$$ \frac{\partial}{\partial r} M_u(x, r) = \frac{1}{n \omega_n} \int_{S^{n-1}} \nabla u(x + r\xi) \cdot \xi \, d\sigma(\xi) = \frac{1}{n \omega_n r^{n-1}} \int_{\partial B(x, r)} \nabla u \cdot \nu \, dS , $$
çünkü $x + r\xi$ noktasında $\nu = \xi$'dir. Yuvar ve $F = \nabla u$ için @eq:plp-divergence diverjans teoremi iddiayı verir.
:::

::: theorem thm:plp-mean-value (Ortalama değer özelliği) {lean="none: this library has only the circle mean in the plane, not the case of `ℝⁿ` or the converse"}
$u$, $U \subseteq \mathbb{R}^n$ açık kümesi üzerinde $C^2$ sınıfından olsun.

1. $u$, $U$ üzerinde harmonikse her $\bar B(x, r) \subseteq U$ kapalı yuvarı için şu geçerlidir:
$$ u(x) = M_u(x, r) = \frac{1}{\omega_n r^n} \int_{B(x, r)} u \, dy . $$ {#eq:plp-mean-value}
2. Her $\bar B(x, r) \subseteq U$ kapalı yuvarı için $u(x) = M_u(x, r)$ ise $u$, $U$ üzerinde harmoniktir.

@eq:plp-mean-value formülü, $u$, $\bar B(x, r)$ üzerinde sürekli ve $B(x, r)$ üzerinde harmonikse de geçerlidir.
:::

::: proof
*Madde 1.* Kapalı yuvar kompakttır, dolayısıyla $R > r$ olan daha büyük bir $\bar B(x, R)$ yuvarı da $U$ içindedir. @lem:plp-mean-derivative gereğince $s \mapsto M_u(x, s)$'nin türevi $(0, R)$ üzerinde $0$'dır. Demek ki ortalama orada sabittir. $s \to 0$ iken $u(x)$'e yakınsar, dolayısıyla $0 < s < R$ için $M_u(x, s) = u(x)$'tir. Yuvar için, $x$ çevresindeki kutupsal koordinatlar (@thm:cvar-polar) şunu verir:
$$ \int_{B(x, r)} u \, dy = \int_0^r n \omega_n s^{n-1} M_u(x, s) \, ds = u(x) \int_0^r n \omega_n s^{n-1} \, ds = \omega_n r^n u(x) . $$ {#eq:plp-ball-from-spheres}

*Son iddia.* $0 < s < r$ için, $B(x, r)$ açık kümesinde madde 1, $M_u(x, s) = u(x)$ verir. $s \to r$ olsun. Ortalama $s \in [0, r]$'ye göre süreklidir, dolayısıyla $M_u(x, r) = u(x)$'tir. O zaman @eq:plp-ball-from-spheres önceki gibi geçerlidir.

*Madde 2.* Bir $x \in U$ için $\Delta u(x) > 0$ olduğunu varsayalım. Süreklilik gereğince, $\bar B(x, R) \subseteq U$ olan bir $B(x, R)$ yuvarı üzerinde $\Delta u > 0$'dır. @lem:plp-mean-derivative gereğince $M_u(x, r)$ ortalaması $0 < r < R$ için kesin artar. Ama varsayım gereğince $u(x)$ sabit değerine eşittir. Bu bir çelişkidir. $\Delta u(x) < 0$ ise $-u$'yu kullanın.
:::

Düzlemde ilk formül @thm:harm-mean-value teoremidir. @fig:plp-mean-value bir örnek gösteriyor.

::: figure fig:plp-mean-value {fig=n9-plp-mean-value width=0.95}
$u = e^x \cos y$ harmonik fonksiyonu. (a) Eşit değer eğrileri ve merkezi $(0.3, 0.4)$, yarıçapı $1$ olan çember. (b) $u$'nun çember boyunca aldığı değerler, açıya göre. Bunların ortalaması, merkezdeki $1.2433$ değeridir.
:::

$|x|^2$ fonksiyonu harmonik değildir ve $\partial B(x, r)$ üzerindeki ortalaması $|x|^2 + r^2$'dir. $r^2$ farkı @lem:plp-mean-derivative ile uyumludur, çünkü $\Delta |x|^2 = 2n$ ve $\int_0^r \frac{2n \omega_n s^n}{n \omega_n s^{n-1}} \, ds = r^2$'dir.

::: example ex:plp-shell (Kabuklar üzerine Newton teoremi)
$a \in \mathbb{R}^3$, $a \ne 0$ ve $u(x) = \frac{1}{|x - a|}$ olsun. $u$'nun $|x| = r$ küresi üzerindeki ortalaması nedir? @prop:plp-radial gereğince $u$, $a$ noktasının dışında harmoniktir. $r < |a|$ için yuvar $a$'yı içermez, dolayısıyla ortalama $u(0) = \frac{1}{|a|}$'dır.

$r > |a|$ için içeride bir tekil nokta vardır ve hesap yaparız. Eksenleri, $a$ üçüncü eksen üzerinde olacak biçimde döndürün. $x = r\xi$ için $t = \xi_3$ olsun; o zaman $|x - a|^2 = r^2 + |a|^2 - 2r|a|t$'dir. Küresel koordinatlarda (@thm:spherical-integral) $t = \cos \theta$'dır ve $t$'nin bir fonksiyonunun ortalaması $\frac12 \int_{-1}^1 \dots \, dt$'dir. Demek ki şu elde edilir:
$$ M_u(0, r) = \frac12 \int_{-1}^1 \frac{dt}{\sqrt{r^2 + |a|^2 - 2r|a|t}} = \frac{(r + |a|) - \big| r - |a| \big|}{2r|a|} = \frac{1}{\max(r, |a|)} . $$ {#eq:plp-newton}
İntegral $r = |a|$ için de yakınsar ve formül geçerlidir.

Ortalama iki role göre simetriktir. Demek ki @eq:plp-newton, toplam kütlesi $1$ olan ve kütlesi eşit yayılmış, $r$ yarıçaplı bir kabuğun $a$ noktasındaki potansiyelidir de. Kabuk, dışarıda, kütlesi merkezdeymiş gibi davranır. İçeride potansiyel sabittir, dolayısıyla kabuk hiçbir kuvvet uygulamaz (@fig:plp-shell). Newton bunu kuvvetler için geometriyle ispatladı [@newton1687].
:::

::: figure fig:plp-shell {fig=n9-plp-shell width=0.7}
$\mathbb{R}^3$'te $a = (0, 0.6, 0.8)$ için, dolayısıyla $|a| = 1$ iken, $1/|x - a|$'nın $|x| = r$ küresi üzerindeki ortalaması. $r \le 1$ için $1$, bundan sonra $1/r$'dir. Noktalar, @alg:plp-means algoritmasının çarpım kuralının hesapladığı ortalamalardır.
:::

## Sürekli fonksiyonlar için karşıt teorem

Teoremin 2. maddesi $u$'nun ikinci türevleri olduğunu varsayar. Şimdi bu varsayımı kaldırıyoruz.

::: theorem thm:plp-converse (Ortalama değer özelliğinin karşıtı) {lean="none: Mathlib has no converse of the mean value property in R^n"}
$u$, $U$ üzerinde sürekli olsun ve her $\bar B(x, r) \subseteq U$ kapalı yuvarı için $u(x) = M_u(x, r)$ olsun. O zaman $u$'nun $U$ üzerinde her mertebeden sürekli türevi vardır ve $u$ harmoniktir.
:::

::: proof
Planın üç adımı vardır. $u$'yu radyal bir yumuşatıcıyla yumuşatın. Bunun $u$'yu değiştirmediğini gösterin. Sonra @thm:plp-mean-value teoreminin 2. maddesini kullanın.

*Adım 1.* $\varphi$, $\mathbb{R}^n$ üzerinde yalnızca $|x|$'e bağlı olan bir [[mollifier|yumuşatıcı]] olsun; @def:lsp-mollifier tanımından sonraki standart örnek böyledir. $\varphi_\varepsilon(x) = \varepsilon^{-n} \varphi(x/\varepsilon) = \psi_\varepsilon(|x|)$ yazın. $|x| \ge \varepsilon$ için sıfırdır. $x_0 \in U$ olsun ve $\bar B(x_0, 3\varepsilon) \subseteq U$ olan bir $\varepsilon > 0$ seçin. $\bar B(x_0, 3\varepsilon)$ üzerinde $g = u$, başka yerlerde $g = 0$ olsun. O zaman $g$, $\mathbb{R}^n$ üzerinde integrallenebilirdir. Demek ki @sec:lsp-convolution kısmında @prop:lsp-mollify önermesinden sonraki metnin gösterdiği gibi $g * \varphi_\varepsilon$'un her mertebeden sürekli türevi vardır.

*Adım 2.* $|x - x_0| < \varepsilon$ olsun. O zaman $\bar B(x, \varepsilon) \subseteq \bar B(x_0, 3\varepsilon)$'dur. $x$ çevresindeki kutupsal koordinatlar ve varsayım şunu verir:
$$ (g * \varphi_\varepsilon)(x) = \int_{B(x, \varepsilon)} u(y) \varphi_\varepsilon(x - y) \, dy = \int_0^\varepsilon \psi_\varepsilon(s) \, n \omega_n s^{n-1} M_u(x, s) \, ds = u(x) . $$ {#eq:plp-mollified}
Son adımda $M_u(x, s) = u(x)$ ve $\int_0^\varepsilon \psi_\varepsilon(s) n \omega_n s^{n-1} \, ds = \int \varphi_\varepsilon = 1$'dir.

*Adım 3.* Demek ki $B(x_0, \varepsilon)$ üzerinde $u = g * \varphi_\varepsilon$'dur ve $u$'nun orada her mertebeden sürekli türevi vardır. $x_0$ noktası keyfîydi. Özel olarak $u$, $C^2$ sınıfındandır ve @thm:plp-mean-value teoreminin 2. maddesi $u$'nun harmonik olduğunu gösterir.
:::

::: corollary cor:plp-smooth (Harmonik fonksiyonlar pürüzsüzdür) {lean="none: this library has only the case of the plane, not that of `ℝⁿ`"}
$U$ üzerinde harmonik olan bir fonksiyonun $U$ üzerinde her mertebeden sürekli türevi vardır ve her kısmi türevi yine harmoniktir.
:::

::: proof
@thm:plp-mean-value teoreminin 1. maddesi gereğince bir harmonik fonksiyon @thm:plp-converse teoreminin varsayımını sağlar. Kısmi türevler değişmelidir (@thm:schwarz), dolayısıyla $\Delta (D^\alpha u) = D^\alpha (\Delta u) = 0$'dır.
:::

Dalga denklemi için bu yanlıştır: $u(x, t) = F(x - ct)$, $F$'den daha pürüzsüz değildir.

## Bilgisayarda ortalamalar

$\mathbb{R}^3$'te bir küre üzerindeki ortalama, $t = \xi_3$ yüksekliği ve eksen çevresindeki $\phi$ açısı üzerinden bir integraldir.

::: algorithm alg:plp-means (Bir çarpım kuralıyla küreler üzerindeki ortalamalar)
Girdi: bir $u$ fonksiyonu, bir $c \in \mathbb{R}^3$ merkezi, bir $r$ yarıçapı ve bir $m \ge 1$ sayısı. Çıktı: $M_u(c, r)$'nin bir yaklaşık değeri.

1. $[-1, 1]$ üzerindeki Gauss-Legendre kuralının $m$ tane $t_i$ düğümünü ve $\sum w_i = 2$ olan $w_i$ ağırlıklarını hesaplayın.
2. Her $t_i$ için, $u$'nun, yüksekliği $t_i$ ve açıları $0 \le j < 2m$ olmak üzere $\phi_j = \pi j/m$ olan $2m$ noktadaki değerlerini toplayın.
3. Her toplamı $w_i$ ile çarpın, bunları toplayın ve $4m$'ye bölün.
:::

```go file=examples/N9/laplace/laplace.go region=mean
// Mean returns the mean of u over the sphere with center c and radius r,
// by a product rule with m heights and 2m angles.
func Mean(u func(Point) float64, c Point, r float64, m int) float64 {
    heights, weights := gauss(m)
    sum := 0.0
    for i, t := range heights {
        s := math.Sqrt(1 - t*t)
        for j := range 2 * m {
            a := math.Pi * float64(j) / float64(m)
            x := Point{c[0] + r*s*math.Cos(a), c[1] + r*s*math.Sin(a), c[2] + r*t}
            sum += weights[i] * u(x)
        }
    }
    return sum / float64(4*m) // the weights have the sum 2
}
```

Kural, derecesi en çok $2m - 1$ olan polinomlar için, yuvarlama farkıyla kesindir. $2m$ eşit açı üzerinden toplam, $i + j < 2m$ için $\cos^i \phi \sin^j \phi$'nin integralini kesin olarak verir. $i$ ya da $j$ tek sayıysa toplam $0$'dır. Değilse $t$'nin, derecesi en çok $2m - 1$ olan bir polinomu kalır ve $m$ düğümlü Gauss kuralı onun için kesindir. Bir test, derecesi en çok $7$ olan $20$ harmonik polinomun ortalamalarını $m = 5$ ile hesaplar. Bunlar merkezlerdeki değerlerden $10^{-12}$'den daha az farklıdır.

$a = (0, 0.6, 0.8)$ için, dolayısıyla $|a| = 1$ iken, $u = 1/|x - a|$ ve $m = 8$ ile program $r = \frac12$'de $1.0000008$ ve $r = 2$'de $0.5000004$ verir. @eq:plp-newton gereğince kesin ortalamalar $1$ ve $\frac12$'dir.

::: check chk:plp-mean-values
1. $x_1^2$'nin $\mathbb{R}^n$'deki $|x| = r$ küresi üzerindeki ortalamasını integral almadan bulun. Bu, $3x_1^2 - x_2$'nin ortalaması için ne verir?
2. $u$, $\mathbb{R}^2 \setminus \{0\}$ üzerinde harmonik olsun. $r > |x|$ için $u(x) = M_u(x, r)$ geçerli olmak zorunda mıdır?
3. @thm:plp-converse teoreminin ispatı, yumuşatıcının radyal olduğunu nerede kullanır?
:::
