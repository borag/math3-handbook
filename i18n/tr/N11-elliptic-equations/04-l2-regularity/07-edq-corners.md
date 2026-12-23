---
title: "Köşeler ve dışbükey bölgeler"
source: content/N11-elliptic-equations/04-l2-regularity/07-edq-corners.md
source_hash: "020c8ab7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir köşedeki fonksiyon

@thm:edq-boundary, $C^2$ sınıfından bir sınır gerektirir. Bir çokgenin köşeleri vardır. $0 < \omega \le 2\pi$ için
$$ S_\omega = \{ (r \cos \theta, r \sin \theta) : 0 < r < 1, \ 0 < \theta < \omega \} $$
açısı $\omega$ olan *dilim* olsun ve şunu koyun:
$$ s(r, \theta) = r^\alpha \sin(\alpha \theta) , \qquad \alpha = \frac{\pi}{\omega} . $$ {#eq:edq-corner}

::: proposition prop:edq-corner (Köşe fonksiyonu)
1. $s$ fonksiyonu $S_\omega$'da harmonik, kapanış üzerinde sürekli ve $\theta = 0$ ve $\theta = \omega$ kenarları üzerinde $0$'dır. Her $\omega$ için $\int_{S_\omega} |\nabla s|^2 \, dx = \frac\pi2$'dir.
2. $0 < \varepsilon < 1$ ve $\omega \ne \pi$ için
$$ \int_{S_\omega \cap \{ r > \varepsilon \}} |D^2 s|^2 \, dx = \omega \alpha^2 (1 - \alpha) \big( \varepsilon^{-2(1 - \alpha)} - 1 \big) . $$ {#eq:edq-corner-second}
Demek ki ancak ve ancak $\omega \le \pi$ ise $s \in H^2(S_\omega)$'dır.
3. $\eta$, $r$'nin, $r \le \frac13$ için $\eta = 1$ ve $r \ge \frac23$ için $\eta = 0$ olan pürüzsüz bir fonksiyonu olsun. O zaman $u = \eta s$, $H_0^1(S_\omega)$'dadır. Bütün mertebelerden türevleri sınırlı olan ve köşenin yakınında $0$ olan bir $f$ fonksiyonu için $-\Delta u = f$'nin zayıf çözümüdür. $\omega > \pi$ için bu $u$, $H^2(S_\omega)$'da değildir.
:::

::: proof
*Madde 1.* $z = x_1 + i x_2 = r e^{i\theta}$ ile $s$ fonksiyonu, holomorf $F(z) = z^\alpha$ fonksiyonunun sanal kısmıdır. Demek ki harmoniktir. $\alpha \omega = \pi$ olduğundan $\theta = \omega$ için $0$'dır. Cauchy-Riemann denklemleri gereğince $|\nabla s| = |F'| = \alpha r^{\alpha - 1}$'dir. Demek ki enerji $\omega \int_0^1 \alpha^2 r^{2\alpha - 2} \, r \, dr = \frac{\omega \alpha}{2} = \frac\pi2$'dir.

*Madde 2.* $\partial_{11} s$, $\partial_{12} s$ ve $\partial_{22} s$ ikinci türevleri $\operatorname{Im} F''$, $\operatorname{Re} F''$ ve $-\operatorname{Im} F''$'dür. Demek ki
$$ |D^2 s|^2 = 2 |F''|^2 = 2 \alpha^2 (1 - \alpha)^2 r^{2\alpha - 4} . $$
@eq:edq-corner-second eşitliğini elde etmek için $\varepsilon < r < 1$ üzerinden integral alın. $\varepsilon \to 0$ için bu, $\alpha > 1$ ise sınırlı kalır ve $\alpha < 1$ ise $\infty$'a ıraksar. $\omega = \pi$ için $s = x_2$'dir.

*Madde 3.* $u$ fonksiyonu $H^1(S_\omega)$'dadır, kapanış üzerinde süreklidir ve sınır üzerinde $0$'dır. Demek ki @prop:esb-zero-boundary gereğince $u \in H_0^1(S_\omega)$'dır. $\Delta s = 0$ olduğundan
$$ f = -\Delta(\eta s) = -\big( \eta'' + \tfrac1r \eta' \big) s - 2 \eta' \, \partial_r s , $$
elde ederiz ve bu, $r < \frac13$ için $0$'dır. Köşenin yakınında $u = s$'dir.
:::

$s$ fonksiyonuna **köşe tekilliği** (corner singularity) denir (@fig:edq-corner). Önerme, bir açısı $\omega > \pi$ olan her çokgende bir karşı örnek verir: bu köşede, sığacak biçimde ölçeklenmiş $u = \eta s$, geri kalanda $u = 0$ koyun. Sağ taraf olabildiğince pürüzsüzdür ve çözüm $H^2$'de değildir. $s$'yi çözümden çıkaran koşullar dışında, $f$ üzerine hiçbir varsayım yardımcı olmaz.

::: figure fig:edq-corner {fig=n11-edq-corner width=0.95}
Köşe fonksiyonu. (a) Açısı $\frac{3\pi}{2}$ olan bir köşede $s = r^{2/3} \sin \frac{2\theta}{3}$'ün düzey eğrileri. Köşede sıklaşırlar. (b) Dört açı için gradyanın büyüklüğü, $\alpha r^{\alpha - 1}$. $\omega > \pi$ için sınırlı değildir, $\omega < \pi$ için köşede $0$'dır.
:::

::: example ex:edq-l-shape (L biçimli bölge ve yarık)
L biçimli bir bölgenin iç köşesinde $\omega = \frac{3\pi}{2}$'dir, dolayısıyla $\alpha = \frac23$ ve $|\nabla s| = \frac23 r^{-1/3}$'tür. Elastik bir cisimde böyle bir gradyan bir gerilmedir ve bir makine parçasının iç köşesi bu yüzden yuvarlatılır.

En kötü açı $\omega = 2\pi$'dir. O zaman $U$, bir yarıçapı çıkarılmış bir disktir ve $s = r^{1/2} \sin \frac\theta2$'nin gradyanının büyüklüğü $\frac12 r^{-1/2}$'dir. Bu, bir çatlağın ucundaki gerilmenin yasasıdır. Yarıklı disk bir Lipschitz bölgesi değildir, ama zayıf çözüm orada da vardır, çünkü @thm:ewk-existence yalnızca sınırlı bir açık küme ister.
:::

Üs, çözüm için bir formül olmadan ölçülebilir. $2^{-(j+1)} < r < 2^{-j}$ halkasında $s$'nin enerjisi $2^{-2\alpha j}$ ile, $|D^2 s|^2$'nin integrali $2^{2(1 - \alpha)j}$ ile orantılıdır. Demek ki iki halkanın oranı $\alpha$'yı verir.

::: algorithm alg:edq-sector (Bir köşenin çevresindeki halkalar)
Girdi: $S_\omega$ dilimi üzerinde bir $u$ fonksiyonu, $\omega$ açısı ve kaç halka kullanılacağı. Çıktı: $|\nabla u|^2$ ve $|D^2 u|^2$'nin $2^{-(j+1)} < r < 2^{-j}$ halkaları üzerindeki integralleri. $r$ ile orantılı bir adımla merkezi fark bölümlerini ve $r$ ve $\theta$'da orta nokta kuralını kullanın.
:::

```go file=examples/N11/regularity/regularity.go region=sector
// Rings returns the integrals of |grad u|^2 and |D^2 u|^2 over the parts
// 2^-(j+1) < r < 2^-j, 0 < theta < omega of a sector, for j < n. It uses only
// values of u: central difference quotients with a step of r/1000.
func Rings(u func(x, y float64) float64, omega float64, n int) (first, second []float64) {
    const m = 40 // steps in r and in theta, with the midpoint rule
    for j := 0; j < n; j++ {
        outer := math.Pow(2, -float64(j))
        dr, dt := outer/2/m, omega/m
        a, b := 0.0, 0.0
        for i := 0; i < m; i++ {
            for k := 0; k < m; k++ {
                r, t := outer/2+(float64(i)+0.5)*dr, (float64(k)+0.5)*dt
                x, y, h := r*math.Cos(t), r*math.Sin(t), r/1000
                e, w, o := u(x+h, y), u(x-h, y), u(x, y)
                no, so := u(x, y+h), u(x, y-h)
                ux, uy := (e-w)/(2*h), (no-so)/(2*h)
                uxx, uyy := (e-2*o+w)/(h*h), (no-2*o+so)/(h*h)
                uxy := (u(x+h, y+h) - u(x+h, y-h) - u(x-h, y+h) + u(x-h, y-h)) / (4 * h * h)
                a += (ux*ux + uy*uy) * r * dr * dt
                b += (uxx*uxx + 2*uxy*uxy + uyy*uyy) * r * dr * dt
            }
        }
        first, second = append(first, a), append(second, b)
    }
    return first, second
}
```

$\omega = \frac{3\pi}{2}$ için program şunları verir:

| $j$ | $0$ | $1$ | $2$ | $3$ | oran |
| --- | --- | --- | --- | --- | --- |
| halkadaki enerji | $0.9474$ | $0.3760$ | $0.1492$ | $0.0592$ | $0.397 = 2^{-4/3}$ |
| halkada $\int \lvert D^2 s \rvert^2 \, dx$ | $0.4101$ | $0.6509$ | $1.0333$ | $1.6402$ | $1.587 = 2^{2/3}$ |

Olumlu bir teorem de vardır. Bir çokgende $f \in L^2(U)$ için çözüm, $H^2(U)$'daki bir fonksiyon artı, $\omega_j > \pi$ olan her köşe için tek bir terim içeren bir $\sum_j c_j \eta_j s_j$ bileşimidir. İspatı [@grisvard1985, Bölüm 4] içindedir ve @exr:edq-polygon onun ilk adımını ister.

## Dışbükey bölgeler

Dışbükey bir çokgende bütün $\alpha$ üsleri $1$'den büyüktür (@fig:edq-convex). Dışbükeylik, her biçim ve her boyut için yeterlidir.

::: figure fig:edq-convex {fig=n11-edq-convex width=0.62}
Köşe fonksiyonunun $\alpha = \frac\pi\omega$ üssü, $\omega$ açısına karşı. $\alpha = 1$ doğrusunun yukarısında fonksiyon $H^2$'dedir. Bu, $\pi$'den küçük açılar, yani dışbükey çokgenlerin açıları için böyledir. Noktalar kareyi, L biçimli bölgenin iç köşesini ve yarığı işaretler.
:::

$\partial U$, $C^2$ sınıfından ve $x \in \partial U$ olsun. $x = 0$ olan ve $U$'nun $0$'ın yakınında, $\psi(0) = 0$ ve $\nabla \psi(0) = 0$ olmak üzere $\psi$'nin grafiğinin üstünde kaldığı koordinatlar seçin. $H(x) = \Delta \psi(0)$ koyun. Bu, sınırın $x$'teki eğriliklerinin toplamıdır. $R$ yarıçaplı bir yuvar için $\frac{n-1}{R}$'dir. $U$ dışbükeyse $\psi$ dışbükeydir ve $H \ge 0$'dır.

::: lemma lem:edq-curvature (Eğrilikli özdeşlik)
$U$ sınırlı ve sınırı $C^2$ sınıfından olsun ve $v$, $\bar U$ üzerinde $C^3$ sınıfından ve $\partial U$ üzerinde $v = 0$ olsun. O zaman
$$ \int_U (\Delta v)^2 \, dx = \int_U |D^2 v|^2 \, dx + \int_{\partial U} H \, (\partial_\nu v)^2 \, dS . $$ {#eq:edq-curvature}
:::

::: proof
*İçeride.* $X = \Delta v \, \nabla v - (D^2 v) \nabla v$ olsun. $\operatorname{div} X$'te üçüncü türevli terimler birbirini götürür:
$$ \operatorname{div} X = \sum_{i,j} \big( \partial_i v \, \partial_{ijj} v + \partial_{ii} v \, \partial_{jj} v - \partial_j v \, \partial_{iij} v - \partial_{ij} v \, \partial_{ij} v \big) = (\Delta v)^2 - |D^2 v|^2 . $$
@cor:esb-green gereğince $U$ üzerindeki integral $\int_{\partial U} X \cdot \nu \, dS$'dir.

*Sınır üzerinde.* $\partial U$ üzerinde $v = 0$ olduğundan orada $\nabla v = (\partial_\nu v) \, \nu$'dür. Demek ki $X \cdot \nu = \partial_\nu v \, ( \Delta v - (D^2 v) \nu \cdot \nu )$'dür. $H$'nin tanımındaki koordinatları alın. O zaman $\nu = -e_n$'dir ve parantez $\sum_{i < n} \partial_{ii} v(0)$'dır. $v(y', \psi(y')) = 0$'ın $y' = 0$'da $i$ yönünde iki kez türevini alın. $\nabla \psi(0) = 0$ olduğundan bu, $\partial_{ii} v + \partial_n v \, \partial_{ii} \psi = 0$ verir. $\partial_n v = -\partial_\nu v$ ile parantez $\partial_\nu v \, \Delta \psi(0) = H \, \partial_\nu v$'dir.
:::

Dışbükey bir bölge için @eq:edq-curvature içindeki son integral negatif değildir, dolayısıyla $\lVert D^2 v \rVert \le \lVert \Delta v \rVert$'dir. Sabit $1$'dir ve bölgeye bağlı değildir. Bu, pürüzsüz dışbükey bölgelerden bütün dışbükey bölgelere geçmemizi sağlar.

::: theorem thm:edq-convex (Dışbükey bölgelerde düzenlilik)
$U \subset \mathbb{R}^n$ sınırlı, açık ve dışbükey olsun ve $f \in L^2(U)$ olsun. $-\Delta u = f$'nin $u \in H_0^1(U)$ zayıf çözümü $H^2(U)$'dadır ve
$$ \lVert D^2 u \rVert \le \lVert f \rVert . $$ {#eq:edq-convex}
:::

::: proof
*$U$'nun içinde pürüzsüz dışbükey bölgeler.* $0 \in U$ olduğunu varsayabiliriz. $p$, $U$'nun Minkowski fonksiyoneli olsun (@def:hahn-gauge). @prop:hahn-gauge gereğince $p$ dışbükey ve Lipschitz'dir ve $U = \{ p < 1 \}$'dir. Çift fonksiyon olan bir yumuşatıcı alın ve $p_\varepsilon = p * \rho_\varepsilon$ ve $U_\varepsilon = \{ p_\varepsilon < 1 \}$ koyun.

- $p_\varepsilon$ fonksiyonu, $p$'nin kaydırılmış kopyalarının bir ortalaması olarak, pürüzsüz ve dışbükeydir. Demek ki $U_\varepsilon$ açık ve dışbükeydir.
- $\rho_\varepsilon$ çift fonksiyon ve $p$ dışbükey olduğundan $p_\varepsilon(x) = \int \frac12 ( p(x + y) + p(x - y) ) \, \rho_\varepsilon(y) \, dy \ge p(x)$'tir. Demek ki $U_\varepsilon \subset U$'dur.
- Düzgün olarak $p_\varepsilon \to p$ olur. Kompakt bir $K \subset U$ kümesi üzerinde $p$'nin maksimumu $1$'den küçüktür. Demek ki küçük $\varepsilon$ için $K \subset U_\varepsilon$'dur.
- $\varepsilon$, $p_\varepsilon(0) < 1$ olacak kadar küçük olsun. $p_\varepsilon(x) = 1$ ise dışbükeylik gereğince $p_\varepsilon(0) \ge p_\varepsilon(x) - \nabla p_\varepsilon(x) \cdot x$'tir, dolayısıyla $\nabla p_\varepsilon(x) \ne 0$'dır. Kapalı fonksiyon teoremi gereğince $\partial U_\varepsilon$, $C^\infty$ sınıfındandır.

*Oradaki çözümler.* $L^2(U)$'da $f_j \to f$ olan $f_j \in C_c^\infty(U)$'lar ve $\varepsilon_j \to 0$ seçin. $U_{\varepsilon_j}$ için $U_j$ yazın ve $u_j \in H_0^1(U_j)$, $U_j$'de $-\Delta u_j = f_j$'nin zayıf çözümü olsun. @cor:edq-smooth gereğince sınıra kadar pürüzsüzdür ve $H \ge 0$ ile @lem:edq-curvature, $\lVert D^2 u_j \rVert_{L^2(U_j)} \le \lVert f_j \rVert$ verir.

*Limit.* $u_j$'yi $0$ ile genişletin. O zaman $u_j \in H_0^1(U)$'dur ve $U_j$'deki @eq:ewk-estimate-zero, normları $j$'ye bağlı olmayan bir sabitle sınırlar. @thm:wtop-reflexive-ball gereğince bir alt dizi $H_0^1(U)$'da bir $\bar u$ fonksiyonuna zayıf yakınsar. $\varphi \in C_c^\infty(U)$ ve büyük $j$ için $\varphi$'nin desteği $U_j$'dedir. Demek ki $\int \nabla u_j \cdot \nabla \varphi \, dx = \int f_j \varphi \, dx$'tir ve limitte $\bar u$, $-\Delta \bar u = f$'nin bir zayıf çözümüdür. Çözüm biriciktir, dolayısıyla $\bar u = u$'dur.

$V \Subset U$ olsun. Büyük $j$ için $V \subset U_j$'dir ve $u_j$'nin ikinci türevleri $L^2(V)$'de sınırlıdır. Bunların bir alt dizisi $L^2(V)$'de zayıf yakınsar ve zayıf türevlerin tanımı gereğince limiti $D^2 u$'dur. Norm, zayıf alttan yarı süreklidir (@cor:wtop-lower-semicontinuous). Demek ki $\lVert D^2 u \rVert_{L^2(V)} \le \liminf_j \lVert f_j \rVert = \lVert f \rVert$'dir. Bu, her $V \Subset U$ için geçerlidir.
:::

Teorem, @ex:edq-square örneğindeki kareyi, her dışbükey çokgeni ve uzayda bir disk üzerindeki koniyi kapsar. $1$ sabitiyle @eq:edq-convex sınırı, genel pürüzsüz bölgeler için yanlıştır: sınırın içeri büküldüğü yerde $H < 0$'dır. Pürüzsüz bir bölge, açısı $\omega > \pi$ olan bir çokgene yaklaşırsa @thm:edq-boundary teoremindeki sabit sınırsız büyür.

::: pitfall pit:edq-convex-only-two (İkiden fazla türev yoktur)
Dışbükeylik $H^2$'yi verir, daha fazlasını vermez. $\frac\pi2 < \omega < \pi$ olan bir dilimde üs $1 < \alpha < 2$'yi sağlar. $s$'nin ikinci türevleri $r^{\alpha - 2}$ gibi büyür, dolayısıyla $s$ köşeye kadar $C^2$ sınıfından değildir ve $H^3$'te değildir. Pürüzsüz bir $f$ bunu değiştirmez.
:::

::: check chk:edq-corners
1. Düzgün bir altıgenin, küçük bir kare biçiminde bir deliği var. Köşelerindeki $\alpha$ üslerinin en küçüğü nedir?
2. Bir köşedeki üs $\alpha$'dır. $|\nabla s|^p$ hangi $p$ için, $|D^2 s|^p$ hangi $p$ için integrallenebilirdir?
3. $\mathbb{R}^n$'nin birim yuvarında $v = 1 - |x|^2$ için @eq:edq-curvature eşitliğini kontrol edin.
4. $\omega > \pi$ ile $S_\omega$'daki $s$ için Laplasyen $0$'dır. Bu, @eq:edq-identity ile neden çelişmez?
:::
