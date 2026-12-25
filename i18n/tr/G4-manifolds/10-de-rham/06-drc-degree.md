---
title: Bir dönüşümün derecesi
source: content/G4-manifolds/10-de-rham/06-drc-degree.md
source_hash: "d79c89ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim çemberin $z \mapsto z^2$ dönüşümü, çemberi kendi üzerine iki kez sarar. Açı formunu kendisinin iki katına geri çeker: $F^*d\theta = 2 \, d\theta$. Dolayısıyla $\int_{S^1} F^*d\theta = 2 \int_{S^1} d\theta$. Bir regüler değerin iki ters görüntüsü vardır ve her ikisinde de dönüşüm dönme yönünü korur. @fig:drc-degree iki sayımı da gösteriyor. Bu kısımda dönüşümün derecesini integralle tanımlıyoruz ve bunun ters görüntülerin işaretli sayısı olduğunu ispatlıyoruz.

::: figure fig:drc-degree {fig=g4-drc-degree width=1.0}
Derecesi $2$ olan bir çember dönüşümü. (a) $f(2\pi) = f(0) + 4\pi$ olan bir $F \colon S^1 \to S^1$ dönüşümünün $\theta \mapsto f(\theta)$ kaldırmasının grafiği. Bir regüler değerin $q$ ve $q + 2\pi$ seviyelerindeki yatay doğrular grafikle dört kez kesişir: üç kez yukarı giderken ($+1$), bir kez aşağı giderken ($-1$). (b) Çember üzerinde çizilmiş aynı dönüşüm, $q$'nun dört ters görüntüsü ve bunların işaretleri; işaretlerin toplamı $2$'dir.
:::

## İntegralle derece

$M$ ve $N$, $n \ge 1$ boyutlu, sınırı olmayan, kompakt, bağlantılı, yönlendirilmiş manifoldlar olsun ve $F \colon M \to N$ pürüzsüz bir dönüşüm olsun. @thm:drc-top-cohomology gereğince integraller $H^n(M)$ ve $H^n(N)$ uzaylarını $\mathbb{R}$ ile özdeşleştirir. O zaman $F^* \colon H^n(N) \to H^n(M)$ bir $\mathbb{R} \to \mathbb{R}$ doğrusal dönüşümüdür, yani bir sayıyla çarpmadır.

::: definition def:drc-degree (Derece) {lean="none: the definition uses the integral of a form over a manifold, which this library has not defined yet"}
Yukarıdaki gibi bir $F \colon M \to N$ dönüşümü için şu koşulu sağlayan $\deg F$ gerçek sayısına **pürüzsüz dönüşümün derecesi** (degree of a smooth map) denir:
$$ \int_M F^*\omega = \deg F \int_N \omega \quad \text{her } n\text{-form } \omega \text{ için, uzay: } N . $$ {#eq:drc-degree}
:::

Tanım, @thm:drc-top-cohomology teoreminin madde 1'ini kullanır. Bu, ispatlamadığımız adımı da içerir. $M = N = S^n$ için bu adım @thm:drc-spheres gereğince geçerlidir, bu yüzden antipodal dönüşüm, tüylü top teoremi ve cebirin temel teoremi ona bağlı değildir. Tanımdan üç özellik çıkar. Birincisi, $\deg(G \circ F) = \deg G \cdot \deg F$. İkincisi, @thm:stk-integral-well-defined gereğince bir difeomorfizmanın derecesi, yönlendirmeyi koruyorsa $1$, ters çeviriyorsa $-1$'dir. Üçüncüsü, @thm:drc-homotopy-invariance gereğince pürüzsüz homotop dönüşümlerin dereceleri aynıdır.

## İşaretli sayım

::: proposition prop:drc-degree-count (Sayım olarak derece) {lean="none: the statement uses the degree of a smooth map, which this library has not defined yet"}
$q \in N$, $F$'nin bir regüler değeri olsun. O zaman $F^{-1}(q)$ sonludur ve şu eşitlik geçerlidir:
$$ \deg F = \sum_{p \in F^{-1}(q)} \operatorname{sign} \det dF_p , $$ {#eq:drc-degree-count}
burada $dF_p$ pozitif tabanları pozitif tabanlara götürüyorsa işaret $+1$, aksi hâlde $-1$'dir. Özellikle $\deg F$ bir tam sayıdır ve $F$ örten değilse $\deg F = 0$'dır.
:::

::: proof
Her $p \in F^{-1}(q)$ noktasında $dF_p$ bir izomorfizmadır, bu yüzden ters fonksiyon teoremi gereğince $F$, $p$ yakınında bir difeomorfizmadır. Dolayısıyla ters görüntü ayrıktır ve kompakt $M$ içinde kapalı olduğu için sonludur. $F^{-1}(q) = \{p_1, \dots, p_m\}$ olsun. @lem:pou-stack içindeki gibi, $F^{-1}(V) = U_1 \sqcup \dots \sqcup U_m$ olacak biçimde bağlantılı bir açık $V \ni q$ vardır ve $F$ her $U_i$'yi $V$ üzerine difeomorf olarak götürür. $V$'yi küçültün ki her $F|_{U_i}$ yönlendirmeyi korusun ya da ters çevirsin; işaret $\det dF_{p_i}$'nin işareti olan $\epsilon_i$'dir. Desteği $V$ içinde olan ve $\int_N \omega = 1$ koşulunu sağlayan bir $\omega$ $n$-formu alın; bu, bir tümsek fonksiyonu çarpı bir haritanın pozitif formudur. O zaman $F^*\omega$'nın desteği $F^{-1}(V)$ içindedir ve @thm:stk-integral-well-defined gereğince şu eşitlik geçerlidir:
$$ \int_M F^*\omega = \sum_{i=1}^m \int_{U_i} (F|_{U_i})^*\omega = \sum_{i=1}^m \epsilon_i \int_V \omega = \sum_{i=1}^m \epsilon_i . $$
$F$ örten değilse, görüntünün dışındaki bir nokta ters görüntüsü olmayan bir regüler değerdir.
:::

Sard teoremi (@thm:pou-sard) gereğince regüler değerler vardır. Dolayısıyla her pürüzsüz dönüşümün bir tam sayı derecesi vardır ve @eq:drc-degree-count toplamı regüler değerin seçimine bağlı değildir. $2$ modülünde sayım, Bölüm 4'teki mod 2 derecedir (@def:pou-mod2-degree): $\deg_2 F \equiv \deg F \pmod 2$. Derece, $2$ modülünde sayımın unuttuğu işaretleri korur.

$S^1$'den kendisine bir $F$ dönüşümü ve bir $f \colon \mathbb{R} \to \mathbb{R}$ kaldırması için $F^*d\theta = f'(\theta) \, d\theta$ ve $\deg F = \frac{1}{2\pi}(f(2\pi) - f(0))$ olur. Bu, N10'daki çember dönüşümünün derecesidir. $S^2$ üzerinde, bir dönüşümü karmaşık bir değişkenin fonksiyonu olarak yazmak için kuzey kutbundan stereografik haritayı kullanın. $\infty \mapsto \infty$ ile $z \mapsto z^n$ dönüşümünün her $w \ne 0$ değeri için $n$ ters görüntüsü vardır. Gerçek türevi $n z^{n-1}$ ile çarpmadır ve determinantı $|n z^{n-1}|^2 > 0$'dır. Yani derecesi $n$'dir. $z \mapsto \bar{z}^n$ dönüşümünün derecesi $-n$'dir.

::: algorithm alg:drc-degree ($S^2$'nin bir dönüşümünün derecesini ters görüntüleri sayarak bulmak)
Girdi: $S^2$'den kendisine pürüzsüz bir $F$ dönüşümü, stereografik haritada $z$'nin fonksiyonu olarak; kuzey kutbunda ters görüntüsü olmayan bir regüler değer $w$.

1. $F(z) = w$ için Newton yöntemini $\mathbb{R}^2$'de, yarıçapları $0.03$'ten $40$'a kadar olan çemberler üzerindeki bir başlangıç noktaları ızgarasından çalıştırın.
2. Yakınsayan çözümleri tutun ve $10^{-7}$ içinde birbirine uyan iki çözümü bir sayın.
3. Her çözümde $\det dF$'yi merkezî farklarla hesaplayın ve işaretini ekleyin.

Çıktı: işaretlerin toplamı, yani @eq:drc-degree-count gereğince $\deg F$, ve ters görüntülerin listesi.
:::

```go file=examples/G4/cohomology/cohomology.go region=degree
// Degree is the degree of a smooth map of S^2 to itself, given in the stereographic chart from the north pole as a
// map F of the complex plane. The value w must be regular, with no preimage at the pole. Newton's method runs from
// a polar grid of starting points; solutions closer than 1e-7 count once. Each solution adds the sign of det dF.
func Degree(F func(complex128) complex128, w complex128) (int, []complex128) {
    var roots []complex128
    for r := 0.03; r < 40; r *= 1.25 {
        for k := 0; k < 36; k++ {
            start := cmplx.Rect(r, 2*math.Pi*(float64(k)+0.5)/36)
            z, ok := newton(F, w, start)
            if ok && !near(roots, z) {
                roots = append(roots, z)
            }
        }
    }
    deg := 0
    for _, z := range roots {
        if JacobianDet(F, z) > 0 {
            deg++
        } else {
            deg--
        }
    }
    return deg, roots
}
```

$F$'nin iki yanında da aynı harita kullanılır, bu yüzden haritanın kendi işareti birbirini götürür ve haritadaki $\det dF$'nin işareti @eq:drc-degree-count içindeki işarettir. Testler $n \le 6$ için $z^n$ ve $\bar{z}^n$ dönüşümlerini, bir üçüncü dereceden polinomu, derecesi $3$ olan $z^2 + 1/z$ dönüşümünü ve haritada $z \mapsto -1/\bar{z}$ olan antipodal dönüşümü kontrol eder. Newton yöntemi ilke olarak bir çözümü kaçırabilir, bu yüzden yöntem bir kontroldür, ispat değildir.

## Antipodal dönüşüm ve tüylü top

::: proposition prop:drc-antipodal (Antipodal dönüşüm) {lean="none: the statement uses the degree of a smooth map, which this library has not defined yet"}
$S^n$'nin $a(x) = -x$ antipodal dönüşümünün derecesi $(-1)^{n+1}$'dir.
:::

::: proof
$x^i$ koordinatının işaretini değiştiren $r_i$ yansıması, $S^n$'nin yönlendirmeyi ters çeviren bir difeomorfizmasıdır. $q^i > 0$ olan regüler değeri ve onun tek ters görüntüsü $r_i(q)$'yu alın. Böylece $\deg r_i = -1$. $a = r_1 \circ \dots \circ r_{n+1}$ olduğundan, çarpım kuralı $\deg a = (-1)^{n+1}$ verir.
:::

::: proposition prop:drc-hairy-ball (Tüylü top teoremi) {lean="none: Mathlib has no hairy ball theorem"}
$S^n$ üzerinde ancak ve ancak $n$ tek sayı ise sıfırı olmayan bir vektör alanı vardır.
:::

::: proof
$n = 2m - 1$ tek sayı ise $X(x) = (-x^2, x^1, -x^4, x^3, \dots, -x^{2m}, x^{2m-1})$, $x \cdot X(x) = 0$ olduğundan $S^n$'ye teğettir ve $|X(x)| = 1$'dir. Tersine, $X$, $S^n$ üzerinde sıfırı olmayan bir vektör alanı olsun ve $v(x) = X(x)/|X(x)|$ olsun; bu, $x$'e ortogonal bir birim vektördür. O zaman
$$ H(x, t) = \cos(\pi t) \, x + \sin(\pi t) \, v(x) $$
için $|H(x, t)| = 1$'dir, yani $H$, $S^n$ içinde birim dönüşümden antipodal dönüşüme giden pürüzsüz bir homotopidir. Dolayısıyla $\deg a = \deg \mathrm{id} = 1$ olur ve @prop:drc-antipodal gereğince $(-1)^{n+1} = 1$'dir. Yani $n$ tek sayıdır.
:::

$n = 2$ için bu, **çift boyutlu küreler için tüylü top teoremi**nin (hairy ball theorem for even spheres) ilk durumudur: $S^2$ üzerindeki her vektör alanının bir sıfırı vardır. @fig:drc-hairy-ball bir sıfırı olan bir alanı ve sıfırı olmayan bir alanın vereceği homotopiyi gösteriyor. İspat, G3'teki ispatın (@thm:ggb-hairy-ball) aksine indeks teorisi kullanmaz.

::: figure fig:drc-hairy-ball {fig=g4-drc-hairy-ball width=1.0}
Tüylü top. (a) Düzlemin sabit bir alanının, kuzey kutbundan stereografik izdüşümün tersi altında $S^2$ üzerindeki görüntüsü. Akış çizgileri kuzey kutbundan geçen çemberlerdir ve alan yalnızca orada sıfırdır; indeksi $2$'dir. (b) $S^1$ üzerinde $v(x)$ birim alanının sıfırı yoktur ve $t \mapsto \cos(\pi t) \, x + \sin(\pi t) \, v(x)$ yayları her noktayı antipoduna taşır. $S^2$ üzerinde böyle bir homotopi, derecesi $-1$ olan antipodal dönüşümü birim dönüşüme homotop yapardı.
:::

## İki uygulama

::: proposition prop:drc-fundamental-algebra (Cebirin temel teoremi)
$n \ge 1$ olan her $p(z) = z^n + c_{n-1} z^{n-1} + \dots + c_0$ karmaşık polinomunun bir kökü vardır.
:::

::: proof
$t \in \mathbb{R}$ için $p_t(z) = z^n + t(c_{n-1} z^{n-1} + \dots + c_0)$ olsun ve $p_t(\infty) = \infty$ olsun. Her iki yanda da $\infty$ yakınında $u = 1/z$ haritasında $p_t$, $u \mapsto u^n / (1 + t c_{n-1} u + \dots + t c_0 u^n)$ dönüşümüdür ve bu, $u = 0$ yakınında $(u, t)$ için pürüzsüzdür. Yani $(z, t) \mapsto p_t(z)$, $S^2$'nin dönüşümlerinin $z^n$'den $p$'ye pürüzsüz bir homotopisidir ve $\deg p = n \ge 1$'dir. $p$'nin kökü olmasaydı $0$ değerini almazdı ve derecesi @prop:drc-degree-count gereğince $0$ olurdu.
:::

::: lean prop:drc-fundamental-algebra
:::

İkinci uygulama Gauss dönüşümüdür. $M \subset \mathbb{R}^{n+1}$, dış normali $N \colon M \to S^n$ olan kompakt, bağlantılı bir hiperyüzey olsun (@thm:stk-jordan-brouwer). $S^n$'nin hacim formunun $N$ ile geri çekmesi, Gauss-Kronecker eğriliği $K$ çarpı $M$'nin hacim formudur. Dolayısıyla @eq:drc-degree şunu verir:
$$ \int_M K \, dV = \deg N \cdot \operatorname{Vol}(S^n) . $$ {#eq:drc-gauss-map}
Toplam eğrilik, kürenin hacminin bir tam sayı katıdır. $\mathbb{R}^3$ içindeki bir yüzey için @sec:drc-link-g3 bu tam sayıyı belirler.

::: check chk:drc-degree
1. $S^1$ üzerinde $z \mapsto z^2 \bar{z}^3$ dönüşümünün derecesini bir kaldırmadan bulun.
2. Derecesi $2$ olan bir $S^n \to S^n$ dönüşümünün örten olduğunu gösterin ve derecesi $0$ olan örten bir dönüşüm verin.
3. @eq:drc-gauss-map eşitliğini kullanarak birim küre $S^2 \subset \mathbb{R}^3$ için $\deg N$ değerini bulun.
:::
