---
title: "İntegral ve periyotlar"
source: content/G6-riemann-surfaces/03-forms-on-surfaces/05-sdf-integration.md
source_hash: "8049dbd6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yüzey üzerinde holomorf bir diferansiyel kapalıdır. Bu yüzden onun kapalı ilmekler boyunca integralleri, yani periyotlar, yalnızca ilmeklerin homoloji sınıflarına bağlıdır.

## Kapalı formlar ve yerel ilkeller

Yalnızca sürekli olduğunu söylemedikçe burada bir $\gamma \colon [a, b] \to X$ yolu parçalı pürüzsüzdür. Bir $\omega$ $1$-formunun $\gamma$ boyunca integrali $\int_\gamma \omega = \int_a^b \omega_{\gamma(t)} (\gamma'(t)) \, dt$'dir. Bir haritada bu, $\mathbb{C}$'deki bir yol boyunca $\int f \, dz + g \, d\bar{z}$ integralidir. Pürüzsüz bir $F$ fonksiyonu için $\omega = dF$ ise $\int_\gamma dF = F(\gamma(b)) - F(\gamma(a))$ olur. Sınırı pürüzsüz olan kompakt bir $D \subseteq X$ bölgesi için, gerçek ve sanal kısımlara uygulanan @thm:stk-stokes şunu verir:
$$ \int_{\partial D} \omega = \int_D d\omega , $$ {#eq:sdf-stokes}
$\partial D$ sınırı, $D$ solunda kalacak biçimde, sınır yönlendirmesini taşır. $D$ üzerinde $d\omega = 0$ ise $\partial D$ üzerindeki integral $0$'dır.

::: theorem thm:sdf-closed (Holomorf diferansiyeller kapalıdır) {lean="none: Mathlib has no differential forms on a manifold and no exterior derivative of such forms"}
$\omega$, bir Riemann yüzeyi üzerinde $(1, 0)$ tipinde bir $1$-form olsun. O zaman $d\omega = 0$ ancak ve ancak $\omega$ holomorf bir diferansiyel ise sağlanır. Bu durumda her noktanın, üzerinde holomorf bir $F$ fonksiyonuyla $\omega = dF$ olan bir komşuluğu vardır.
:::

::: proof
Bir haritada $\omega = f \, dz$'dir ve Kısım 3.2 gereğince $d\omega = \bar{\partial} \omega = \frac{\partial f}{\partial \bar{z}} \, d\bar{z} \wedge dz$ olur. Bu, ancak ve ancak $\partial f/\partial \bar{z} = 0$ ise, yani ancak ve ancak $f$ holomorf ise $0$'dır. Holomorf bir $f$'nin haritadaki bir disk üzerinde bir $F$ ilkeli vardır (@cor:cint-primitive-star) ve orada $dF = f \, dz$'dir.
:::

Daha genel olarak, gerçek ve sanal kısımlar için @thm:drc-poincare-lemma gereğince, $X$ üzerindeki her kapalı $\omega$ $1$-formu, bir haritanın bir disk üzerine gönderdiği her açık küme üzerinde, pürüzsüz bir $F$ ile $dF$'dir. Bağlantılı bir küme üzerinde iki ilkelin farkı bir sabittir. Bütün $X$ üzerinde bir ilkel var olmayabilir: $\mathbb{C} \setminus \{ 0 \}$ üzerinde $dz/z$ formunun birim çember boyunca integrali $2 \pi i$'dir.

## Periyotlar

Yerel ilkeller, kapalı bir $\omega$ formuna yalnızca sürekli olan bir $\gamma$ yolu boyunca da bir integral verir. $[a, b]$'yi $a = t_0 < \dots < t_n = b$ noktalarında öyle kesin ki $\gamma([t_{j-1}, t_j])$, üzerinde $\omega = dF_j$ olan bir $U_j$ harita diskinde kalsın ve şunu koyun:
$$ \int_\gamma \omega = \sum_{j=1}^{n} \big( F_j(\gamma(t_j)) - F_j(\gamma(t_{j-1})) \big) . $$ {#eq:sdf-continuous-path}
Toplam disklere bağlı değildir. $\gamma([t_{j-1}, t_j])$ iki diskte birden kalıyorsa iki ilkelin farkı bu bağlantılı küme üzerinde bir sabittir. Alt bölüntünün inceltilmesi toplamı değiştirmez. Parçalı pürüzsüz bir yol için bu, yukarıdaki integraldir.

::: lemma lem:sdf-homotopy (Homotopi değişmezliği) {lean="none: Mathlib has no differential forms on a manifold and no line integrals along paths in a manifold"}
$\omega$, $X$ üzerinde kapalı bir $1$-form olsun. Uçları aynı olan sürekli iki $\gamma_0$ ve $\gamma_1$ yolu uçları sabit tutarak homotop ise $\int_{\gamma_0} \omega = \int_{\gamma_1} \omega$ olur.
:::

::: proof
$H \colon [0, 1]^2 \to X$ bir homotopi olsun. Lebesgue sayısı lemması (@thm:cpt-lebesgue-number) gereğince kareyi, her birini $H$'nin bir harita diskinin içine gönderdiği $N^2$ eşit kareye kesin. Her küçük karede tek bir ilkel alın. O zaman $\omega$'nın karenin sınırının görüntüsü boyunca integrali, dört köşedeki değerlerin birbirini götüren farklarının bir toplamıdır, dolayısıyla $0$'dır. Bu eşitlikleri bütün küçük kareler üzerinden toplayın. Bir iç kenar, zıt yönlerde olmak üzere, iki kez geçer ve sadeleşir. Geriye $[0, 1]^2$'nin sınırının görüntüsü boyunca integral kalır. $H$'nin sabit olduğu iki kenarın katkısı $0$'dır, öteki ikisinin katkısı ise $\int_{\gamma_0} \omega - \int_{\gamma_1} \omega$'dır.
:::

::: theorem thm:sdf-period-map (Kapalı bir formun periyot dönüşümü) {lean="none: the statement integrates closed forms over the first homology of the surface, and Mathlib has no differential forms or line integrals on a manifold"}
$X$ bir Riemann yüzeyi ve $\omega$, $X$ üzerinde kapalı bir $1$-form olsun. Şu özelliği olan tek bir homomorfizma vardır:
$$ \operatorname{per}_\omega \colon H_1(X, \mathbb{Z}) \to \mathbb{C} \quad \text{öyle ki} \quad \operatorname{per}_\omega([\gamma]) = \int_\gamma \omega $$ {#eq:sdf-period-map}
burada eşitlik her $\gamma$ kapalı yolu için sağlanır. Bu homomorfizma ancak ve ancak $X$ üzerinde pürüzsüz bir $F$ fonksiyonu için $\omega = dF$ ise $0$'dır. $\omega$ holomorf bir diferansiyel ise böyle bir $F$ holomorftur.
:::

::: proof
Bir $x_0 \in X$ seçip sabit tutun. @lem:sdf-homotopy gereğince $[\gamma] \mapsto \int_\gamma \omega$, iyi tanımlı bir $\pi_1(X, x_0) \to \mathbb{C}$ dönüşümüdür. Bu bir homomorfizmadır, çünkü yolların çarpımı boyunca integral, integrallerin toplamıdır. $\mathbb{C}$ grubu değişmelidir, dolayısıyla komütatörler $0$'a gider. @thm:shom-hurewicz gereğince dönüşüm $H_1(X, \mathbb{Z}) = H_1(X)$ üzerinden yalnız bir biçimde çarpanlara ayrılır. Başlangıç noktası başka bir $x_1$ olan kapalı bir $\gamma$ yolu, $x_0$'dan $x_1$'e giden bir $\delta$ yolu için $\delta \gamma \delta^{-1}$'e homologdur ve iki integral uyuşur.

$\omega = dF$ ise kapalı yollar boyunca bütün integraller $0$'dır. Tersine, bunların hepsi $0$ olsun. O zaman $F(x) = \int_{x_0}^x \omega$ yola bağlı değildir. Her noktanın yakınında $F$'nin yerel bir ilkelden farkı bir sabittir, dolayısıyla $F$ pürüzsüzdür ve $dF = \omega$'dır. $\omega$'nın tipi $(1, 0)$ ise $\bar{\partial} F = 0$'dır ve @prop:sdf-holomorphic-dbar gereğince $F$ holomorftur.
:::

::: definition def:sdf-period (Periyot) {lean="none: the definition uses the period map of closed forms, which needs line integrals on a manifold that Mathlib does not have"}
$\omega$, $X$ üzerinde kapalı bir $1$-form ve $c \in H_1(X, \mathbb{Z})$ olsun. $\operatorname{per}_\omega(c)$ sayısına $\omega$'nın $c$ boyunca periyodu, yani **kapalı 1-formun periyodu** (period of a closed 1-form) denir ve bu sayı $\int_c \omega$ ile gösterilir.
:::

$\omega$ ve $\omega + dF$ formlarının periyotları aynıdır. @thm:drc-de-rham gereğince periyotlar, $\omega$'nın karmaşık katsayılı de Rham kohomolojisindeki sınıfını belirler ve her $H_1(X, \mathbb{Z}) \to \mathbb{C}$ homomorfizması kapalı bir formun periyot dönüşümüdür. Kompakt bir yüzey üzerinde $\omega \in \Omega(X)$'in bütün periyotları $0$ ise, $F$, $X$ üzerinde holomorf olmak üzere $\omega = dF$'dir; dolayısıyla $F$ sabittir (@thm:rsurf-compact-constant) ve $\omega = 0$'dır.

::: example ex:sdf-torus-periods (Bir simit üzerinde $dz$'nin periyotları)
$X = \mathbb{C}/\Lambda$ olsun. $[0]$'daki kapalı bir $\gamma$ yolu, $\mathbb{C}$'de $0$'dan bir $\lambda \in \Lambda$'ya giden bir $\tilde{\gamma}$ yoluna yükselir ve $\int_\gamma dz = \int_{\tilde{\gamma}} dz = \lambda$ olur. Her $\lambda$ ortaya çıkar. Demek ki $dz$'nin periyotlarının kümesi $\Lambda$ kafesidir ve simit, holomorf diferansiyelinden geri elde edilebilir. Periyot dönüşümü bir $H_1(X, \mathbb{Z}) \to \Lambda$ izomorfizmasıdır, dolayısıyla $\lambda$'sı aynı olan iki ilmek homologdur (@fig:sdf-cycles).
:::

::: figure fig:sdf-cycles {fig=g6-sdf-cycles width=0.9}
$\mathbb{C}/\Lambda$ üzerinde iki $\gamma$ ve $\gamma'$ ilmeği: (a) $\Lambda$'nın bir paralelkenarında, (b) simit üzerinde çizilmiş olarak. Her biri, uçlarının farkı $\omega_1$ olan bir yola yükselir, dolayısıyla $\int_\gamma dz = \int_{\gamma'} dz = \omega_1$'dir. Birlikte, üzerinde $dz$'nin kapalı olduğu boyalı bölgeyi sınırlarlar.
:::

## Aritmetik-geometrik ortalamayla bir periyot

$e_1 > e_2 > e_3$ gerçek sayılar olsun ve $X$, cinsi $1$ olan kompakt $y^2 = (x - e_1)(x - e_2)(x - e_3)$ yüzeyi olsun. $[e_1, \infty]$'un üzerindeki noktalar, $(e_1, 0)$ ve $\infty$'dan geçen kapalı bir ilmek oluşturur. Bunun iki yarısında $y$'nin işaretleri zıttır ve $x$ zıt yönlerde ilerler, bu yüzden iki yarı da aynı integrali verir. Periyot, işaret farkıyla, $dx/y$'nin $y > 0$ iken $e_1$'den $\infty$'a integralinin iki katıdır. $x = e_1 + t^2$ değişken değiştirmesini yapın; o zaman $dx = 2t \, dt$ olur. İntegral, Gauss'un $M$ [[arithmetic-geometric-mean|aritmetik-geometrik ortalamasıyla]] (@def:ell-agm, @thm:ell-agm-period) hesapladığı bir integrale dönüşür:
$$ \int_{e_1}^\infty \frac{dx}{\sqrt{(x - e_1)(x - e_2)(x - e_3)}} = \int_0^\infty \frac{2 \, dt}{\sqrt{(t^2 + e_1 - e_2)(t^2 + e_1 - e_3)}} = \frac{\pi}{M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})} . $$ {#eq:sdf-agm-period}

$y^2 = x^3 - x$ için kökler $1, 0, -1$'dir ve integral $\pi/M(\sqrt{2}, 1)$'dir. $(a_0, b_0) = (\sqrt{2}, 1)$'den başlayan üç adım $a_3 = 1.1981402348$ ve $b_3 = 1.1981402347$ verir. Demek ki $M(\sqrt{2}, 1) = 1.19814023 \ldots$, integral $2.62205755 \ldots$ ve gerçek periyot $\varpi_1 = 5.24411510 \ldots$'dur (@fig:sdf-agm).

::: figure fig:sdf-agm {fig=g6-sdf-agm width=0.95}
(a) $y^2 = x^3 - x$'in gerçek noktaları. $x \geq 1$'in üzerindeki dal $\infty$'da kapanır ve $dx/y$'nin onun boyunca integrali gerçek periyottur. (b) $a_0 = \sqrt{2}$ ve $b_0 = 1$'den başlayan $a_n$ ve $b_n$ ortalamaları. (c) Logaritmik ölçekte $a_n - b_n$ farkı. Doğru basamakların sayısı her adımda yaklaşık iki katına çıkar.
:::

::: algorithm alg:sdf-agm (Üç gerçek kökü olan bir kübiğin periyotları) {lean="none: Mathlib has no arithmetic-geometric mean and no link between it and elliptic integrals"}
Girdi: $e_1 > e_2 > e_3$ gerçek sayıları ve bir $\varepsilon > 0$ toleransı.

1. $a = \sqrt{e_1 - e_3}$ ve $b = \sqrt{e_1 - e_2}$ koyun.
2. $a - b > \varepsilon a$ olduğu sürece $(a, b)$'nin yerine $\big( (a + b)/2, \sqrt{ab} \big)$ koyun.
3. $y^2 = (x - e_1)(x - e_2)(x - e_3)$ üzerinde $dx/y$'nin $2\pi/a$ gerçek periyodunu çıktı olarak verin.
4. Adım 1 ve 2'yi $b = \sqrt{e_2 - e_3}$ ile yineleyin. $[e_2, e_1]$'in üzerindeki ilmek için $2 \pi i/a$ saf sanal periyodunu çıktı olarak verin (@exr:sdf-imaginary-period).
:::

```go file=examples/G6/periods/periods.go region=agm
// AGM returns the arithmetic-geometric mean of a >= b > 0.
func AGM(a, b float64) float64 {
    for i := 0; i < 64 && a-b > 1e-15*a; i++ {
        a, b = (a+b)/2, math.Sqrt(a*b)
    }
    return (a + b) / 2
}

// RealPeriod returns twice the integral of dx/y from e1 to infinity on
// y^2 = (x - e1)(x - e2)(x - e3) with e1 > e2 > e3.
func RealPeriod(e1, e2, e3 float64) float64 {
    return 2 * math.Pi / AGM(math.Sqrt(e1-e3), math.Sqrt(e1-e2))
}
```

$x^3 - x$ için $e_1 - e_2 = e_2 - e_3$'tür, dolayısıyla iki periyot $\varpi_1$ ve $i \varpi_1$'dir.

## Dal noktası çiftlerinin çevresindeki ilmekler

$y^2 = h(x)$ üzerinde, $x$-düzleminde $h$'nin iki kökünün çevresinde dönen ve bütün köklerden kaçınan bir ilmek $y$'nin işaretini iki kez değiştirir. Demek ki yüzey üzerinde kapalı bir ilmeğe yükselir (@fig:sdf-hyperelliptic-cycles). $x^j \, dx/y$'nin yükseltme boyunca integrali, Kısım 1.6'da yapıldığı gibi, ilmek boyunca $y$'yi izleyen bir kuadratürle hesaplanır.

::: figure fig:sdf-hyperelliptic-cycles {fig=g6-sdf-hyperelliptic-cycles width=0.7}
$x$-düzleminde, her biri $x^5 - 1$'in ardışık iki kökünün çevresinde dönen dört $c_1, \dots, c_4$ ilmeği. $x \mapsto e^{2 \pi i/5} x$ dönmesi her ilmeği bir sonrakine götürür ve $dx/y$'nin periyodunu, yükseltmenin seçiminin verdiği işaret farkıyla, $e^{2 \pi i/5}$ ile çarpar.
:::

::: algorithm alg:sdf-loop-integral (Kapalı bir çokgen boyunca integral) {lean="none: the proof that the method is correct needs error bounds for the quadrature and for following the branch of the square root, which Mathlib does not have"}
Girdi: bir $h$ polinomu ve bir $f(x, y)$ fonksiyonu; $h$'nin köklerinden ve $f$'nin kutuplarından kaçınan kapalı bir çokgenin $c_0, \dots, c_{m - 1}$ köşeleri; $y_0^2 = h(c_0)$ olan bir $y_0$ değeri; bir $N$ parça sayısı.

1. $S = 0$ ve $y = y_0$ koyun. $c_m = c_0$ olmak üzere $[c_i, c_{i + 1}]$ kenarlarını sırayla alın ve her birini $N$ eşit parçaya kesin.
2. Her parçada Gauss-Legendre kuralının $8$ tane $x_k$ düğümünü ve ağırlıklarını alın. Her düğümde, sırayla, $y$'nin yerine $h(x_k)$'nin $y$'ye daha yakın olan karekökünü koyun. $y$ öteki köke de neredeyse aynı ölçüde yakınsa durun: $N$ çok küçüktür. Aksi hâlde ağırlık çarpı $f(x_k, y)$'yi $S$'ye ekleyin.
3. $y$'yi kenarın sonuna kadar izleyin.
4. $S$'yi ve $y$'nin son değerini çıktı olarak verin. Bu değer $y_0$ ise yükseltme kapalıdır ve $S$, onun boyunca $\int f(x, y) \, dx$'in yaklaşık değeridir.
:::

`examples/G6/periods/periods.go` içindeki `Loop` fonksiyonu bunu yapar. $h = 1$ ve $y_0 = 1$ ile bu, $\mathbb{C}$ üzerindeki bir $f(z) \, dz$ diferansiyelinin integralidir. $dz/z$ ve $0$'ın çevresindeki bir kare için $12$ ondalığa kadar $2 \pi i$ verir. $y^2 = x^5 - 1$ üzerinde, $1$ ve $\zeta = e^{2 \pi i/5}$'in çevresindeki ilmek, $dx/y$'nin mutlak değeri $2.9476974865$ olan bir periyodunu verir. Bu, $2 |1 - \zeta| \int_0^1 dx/\sqrt{1 - x^5}$'tir: ilmeği $0$'dan $1$'e ve $\zeta$'ya giden doğru parçalarına büzmenin sonucu.

::: check chk:sdf-integration
1. $\mathbb{C}/\Lambda$ üzerinde $d\bar{z}$'nin kapalı olduğunu gösterin ve periyotlarını bulun.
2. $f$, $X$ üzerinde sıfırı olmayan holomorf bir fonksiyon olsun. $df/f$'nin periyotlarının $2 \pi i$'nin tam sayı katları olduğunu gösterin.
3. $\int_2^\infty dx/\sqrt{(x - 2)(x - 1)(x + 2)}$ integralini, ortalamanın iki adımıyla, $1/M$'nin bir değeri olarak bulun.
:::
