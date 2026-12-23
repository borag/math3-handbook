---
title: "Sonlu elemanlar"
source: content/N11-elliptic-equations/03-weak-solutions/09-ewk-fem.md
source_hash: "da01a6d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir ağ üzerindeki fonksiyonlar

Bir zayıf çözüm, sonsuz sayıda $a(u, v) = \ell(v)$ denklemiyle tanımlanır. Galerkin'in fikri, bunların sonlu sayıda olanını kullanmaktır. $V \subset H_0^1(U)$ sonlu boyutlu olsun ve $a(u_V, v) = \ell(v)$ eşitliğini her $v \in V$ için sağlayan bir $u_V \in V$ bulun. $a$, $H_0^1(U)$ üzerinde koersifse bunun @prop:hilb-galerkin gereğince yalnız bir çözümü vardır ve bu çözüm neredeyse $V$'deki en iyi seçim kadar iyidir. Geriye, $V$'yi, denklemleri yazmak ve çözmek kolay olacak biçimde seçmek kalır.

$U \subset \mathbb{R}^2$, bir Lipschitz bölgesi olan bir çokgen olsun. $U$'nun bir $\mathcal{T}$ *üçgenlemesi*, birleşimi $\bar U$ olan sonlu bir kapalı üçgenler kümesidir. Farklı iki üçgenin kesişimi ya boştur ya ortak bir köşedir ya da ortak bir kenardır. Üçgenlemenin $h$ *ağ büyüklüğü*, bütün üçgenlerin kenarlarının en uzunudur. $V_\mathcal{T}$, $\bar U$ üzerinde sürekli, her üçgen üzerinde doğrusal ve $\partial U$ üzerinde $0$ olan fonksiyonların kümesi olsun. Böyle fonksiyonlar Lipschitz'dir, dolayısıyla @prop:esb-zero-boundary gereğince $V_\mathcal{T} \subset H_0^1(U)$'dur. $V_\mathcal{T}$'deki bir fonksiyonu $U$ içindeki köşelerdeki değerleri belirler. $\varphi_i$ *taban fonksiyonu*, $p_i$ köşesinde $1$, öteki bütün köşelerde $0$'dır.

Böyle uzaylarla Galerkin yöntemine **sonlu elemanlar yöntemi** (finite element method) denir. $u_\mathcal{T} = \sum_j z_j \varphi_j$ ile denklemler şu doğrusal sistemdir:
$$ \sum_j a(\varphi_j, \varphi_i) \, z_j = \ell(\varphi_i) , $$ {#eq:ewk-system}
burada $U$ içindeki her $p_i$ köşesi için tek bir denklem vardır. $p_i$ ve $p_j$ ortak bir üçgene ait olmadıkça $a(\varphi_j, \varphi_i)$ sayısı $0$'dır. Demek ki matrisin her satırında yalnızca birkaç eleman vardır (@fig:ewk-fem).

::: figure fig:ewk-fem {fig=n11-ewk-fem width=0.95}
(a) Birim karenin $h = \frac{\sqrt 2}{8}$ olan bir ağı. Bir köşenin çevresindeki altı üçgen, o köşenin taban fonksiyonunu taşır. (b) Bu taban fonksiyonu, bir çadır olarak. (c) $-\Delta u = 1$ için $\lVert \nabla (u - u_\mathcal{T}) \rVert$ hatası, ağın $\frac1m$ adımına karşı, $m = 4, 8, 16, 32, 64$ için, logaritmik ölçeklerde. Doğrunun eğimi $1$'dir.
:::

## Hata

Hata için $u$'yu, köşelerdeki değerleri aynı olan $I u \in V_\mathcal{T}$ fonksiyonuyla karşılaştırırız. Düzlemdeki bir Lipschitz bölgesi üzerinde, $H^2$'deki fonksiyonlar @thm:esm-embedding gereğince kapanış üzerinde süreklidir, dolayısıyla $Iu$ tanımlıdır.

::: lemma lem:ewk-interpolation-error (Doğrusal interpolasyonun hatası)
$K$, en uzun kenarı $h$ ve bütün açıları en az $\theta_0 > 0$ olan açık bir üçgen olsun. $u \in H^2(K)$ için $Iu$, üç köşede $u$ ile uyuşan doğrusal fonksiyon olsun. O zaman
$$ \lVert \nabla (u - Iu) \rVert_{L^2(K)} \le C h \, \lVert D^2 u \rVert_{L^2(K)} , $$ {#eq:ewk-interpolation}
burada $C$ yalnızca $\theta_0$'a bağlıdır.
:::

::: proof
*Tek bir üçgen.* $\hat K$'nin köşeleri $(0, 0)$, $(1, 0)$, $(0, 1)$ olsun ve $w \in H^2(\hat K)$ olsun. $w - p$, $\partial_1 (w - p)$ ve $\partial_2 (w - p)$'nin ortalamaları $0$ olacak biçimde, derecesi en çok $1$ olan bir $p$ polinomu vardır. @thm:esm-poincare-wirtinger teoremini önce türevlere, sonra $w - p$'ye uygulayın. $\lVert w - p \rVert_{H^2(\hat K)} \le C \lVert D^2 w \rVert_{L^2(\hat K)}$ elde ederiz. $I$ dönüşümü $p$'yi değiştirmez ve @thm:esm-embedding gereğince $\lVert \nabla I g \rVert_{L^2(\hat K)} \le C \max |g| \le C' \lVert g \rVert_{H^2(\hat K)}$'dir. $g = w - p$ için $w - Iw = g - Ig$'dir, dolayısıyla
$$ \lVert \nabla (w - Iw) \rVert_{L^2(\hat K)} \le C_0 \lVert D^2 w \rVert_{L^2(\hat K)} . $$ {#eq:ewk-reference}

*Bütün üçgenler.* $x = P y + p_0$, $\hat K$'yi $K$'ye göndersin; burada $p_0$, $K$'nin en uzun kenarının bir uç noktasıdır. $P$'nin sütunları $K$'nin iki kenarıdır, dolayısıyla operatör normu için $|P| \le \sqrt 2 \, h$'dir. Sinüs teoremi gereğince $K$'nin her kenarı en az $h \sin \theta_0$'dır. Demek ki en uzun kenara ait yükseklik en az $h \sin^2 \theta_0$ ve $|\det P| = 2 |K| \ge h^2 \sin^2 \theta_0$'dır. İki satırlı ve iki sütunlu bir matris için $|P^{-1}| = \frac{|P|}{|\det P|}$'dir. Buradan $|P^{-1}| \le \frac{\sqrt 2}{h \sin^2 \theta_0}$ çıkar.

$w(y) = u(Py + p_0)$ olsun. O zaman karşılıklı noktalarda $|\nabla u| \le |P^{-1}| \, |\nabla w|$ ve $|D^2 w| \le |P|^2 \, |D^2 u|$'dur ve interpolasyon, dönüşümle değişmelidir. İntegrallerdeki $|\det P|$ çarpanları birbirini götürür. Demek ki @eq:ewk-reference, $C_0 |P^{-1}| |P|^2 \le \frac{2\sqrt 2 \, C_0}{\sin^2 \theta_0} \, h$ ile @eq:ewk-interpolation eşitsizliğini verir.
:::

::: theorem thm:ewk-fem (Sonlu elemanlar yönteminin hatası)
$U \subset \mathbb{R}^2$, bir Lipschitz bölgesi olan bir çokgen olsun ve $\mathcal{T}$, ağ büyüklüğü $h$ ve bütün açıları en az $\theta_0$ olan bir üçgenleme olsun. $A$, @eq:ewk-elliptic koşulunu sağlasın, $\ell \in H^{-1}(U)$ olsun ve $u \in H_0^1(U)$, yaklaşımı $u_\mathcal{T} \in V_\mathcal{T}$ olmak üzere, $-\operatorname{div}(A \nabla u) = \ell$'nin zayıf çözümü olsun.

1. Her $v \in V_\mathcal{T}$ için $\lVert \nabla (u - u_\mathcal{T}) \rVert \le \frac{a_1}{a_0} \lVert \nabla (u - v) \rVert$'dir.
2. $u \in H^2(U)$ ise $\lVert \nabla (u - u_\mathcal{T}) \rVert \le C \, \frac{a_1}{a_0} \, h \, \lVert D^2 u \rVert$'dur; burada $C$ yalnızca $\theta_0$'a bağlıdır.
3. $h \to 0$ olur ve $\theta_0$ sabit kalırsa her $u \in H_0^1(U)$ için hata $0$'a yakınsar.
:::

::: proof
*Madde 1.* $D$ iç çarpımıyla $H_0^1(U)$'da formun sınırları $a_1$ ve $a_0$'dır. Demek ki bu, @prop:hilb-galerkin önermesinin 3. maddesidir.

*Madde 2.* $Iu$ fonksiyonu $V_\mathcal{T}$'dedir, çünkü $u$, $\bar U$ üzerinde sürekli ve $\partial U$ üzerinde $0$'dır (@thm:esb-trace-kernel). @eq:ewk-interpolation eşitsizliğinin karelerini alın ve bunları bütün üçgenler üzerinden toplayın. Sonra $v = Iu$ ile 1. maddeyi kullanın.

*Madde 3.* $\varepsilon > 0$ olsun ve $\varphi \in C_c^\infty(U)$, $\lVert \nabla (u - \varphi) \rVert \le \varepsilon$ ile verilsin. Küçük $h$ için $\lVert \nabla (\varphi - I\varphi) \rVert \le C h \lVert D^2 \varphi \rVert \le \varepsilon$ da geçerlidir. 1. madde gereğince hata en çok $2\varepsilon \, \frac{a_1}{a_0}$'dır.
:::

2\. madde, $u \in H^2(U)$ olmasını gerektirir. Bölüm 4 bunu dışbükey çokgenlerde $-\Delta u = f \in L^2(U)$ için ispatlar ve açısı $\pi$'den büyük olan bir köşede bunun yanlış olduğunu gösterir. Süreksiz katsayılar için de genel olarak yanlıştır. Ağ sıçramaları izliyorsa ve $u$ her parça üzerinde $H^2$'deyse $h$ mertebesi kalır, çünkü 2. maddenin ispatı her üçgen üzerinde işler.

## Bir program

Birim karenin, her yönde $m$ adımlı düzgün bir ağında her küçük kare tek bir köşegenle kesilir. Program bir ağı, köşelerin bir listesi ve üçgenlerin bir listesi olarak saklar, dolayısıyla her çokgen için çalışır.

::: algorithm alg:ewk-fem (Doğrusal sonlu elemanlar)
Girdi: bir üçgenleme ve bir $f$ fonksiyonu. Çıktı: $\partial U$ üzerinde $u = 0$ ile $-\Delta u = f$'nin yaklaşık çözümünün köşelerdeki değerleri. Her üçgen için alanı ve üç taban fonksiyonunun gradyanlarını hesaplayın. @eq:ewk-system sistemindeki matrisin bir vektörle çarpımı üçgenler üzerinden bir toplamdır, dolayısıyla matris hiç saklanmaz. $\int f \varphi_i$ integrallerini kenarların orta noktalarıyla hesaplayın. Sistemi eşlenik gradyan yöntemiyle çözün.
:::

```go file=examples/N11/fem/fem.go region=element
// Element returns the area of a triangle and the gradients of the three linear
// functions that are 1 at one vertex and 0 at the other two.
func (m Mesh) Element(t [3]int) (float64, [3][2]float64) {
    var g [3][2]float64
    p, q, r := m.P[t[0]], m.P[t[1]], m.P[t[2]]
    det := (q[0]-p[0])*(r[1]-p[1]) - (q[1]-p[1])*(r[0]-p[0])
    for i := range g {
        q, r := m.P[t[(i+1)%3]], m.P[t[(i+2)%3]]
        g[i] = [2]float64{(q[1] - r[1]) / det, (r[0] - q[0]) / det}
    }
    return math.Abs(det) / 2, g
}

// Apply returns the vector of the numbers D(u, v), where v runs through the
// basis functions. At the fixed vertices it returns 0.
func (m Mesh) Apply(u []float64) []float64 {
    w := make([]float64, len(u))
    for _, t := range m.T {
        area, g := m.Element(t)
        var s [2]float64 // the gradient of u on this triangle
        for i := range t {
            s[0] += u[t[i]] * g[i][0]
            s[1] += u[t[i]] * g[i][1]
        }
        for i := range t {
            if !m.Fixed[t[i]] {
                w[t[i]] += area * (s[0]*g[i][0] + s[1]*g[i][1])
            }
        }
    }
    return w
}
```

```go file=examples/N11/fem/fem.go region=solve
// Solve returns the values at the vertices of the solution of -Laplace u = f by
// the method of conjugate gradients.
func (m Mesh) Solve(f func(x, y float64) float64) []float64 {
    r := m.Load(f)
    u, d := make([]float64, len(r)), append([]float64{}, r...)
    rr := dot(r, r)
    for stop := 1e-24 * rr; rr > stop; {
        w := m.Apply(d)
        alpha := rr / dot(d, w)
        for i := range u {
            u[i] += alpha * d[i]
            r[i] -= alpha * w[i]
        }
        old := rr
        rr = dot(r, r)
        for i := range d {
            d[i] = r[i] + rr/old*d[i]
        }
    }
    return u
}
```

::: example ex:ewk-square ($f = 1$ ile birim kare)
Birim karede, sınır üzerinde $u = 0$ olan $-\Delta u = 1$ için çift indisli bir sinüs serisi $u(\frac12, \frac12) = 0.07367$ ve $\lVert \nabla u \rVert^2 = \int_U u \, dx = 0.035144$ verir. Hata $V_\mathcal{T}$'ye ortogonaldir, dolayısıyla $\lVert \nabla (u - u_\mathcal{T}) \rVert^2 = \lVert \nabla u \rVert^2 - \lVert \nabla u_\mathcal{T} \rVert^2$'dir. Program şunları verir:

| $m$ | merkezdeki değer | $\lVert \nabla (u - u_\mathcal{T}) \rVert$ hatası | oran |
| --- | --- | --- | --- |
| $4$ | $0.07031$ | $0.0796$ | |
| $8$ | $0.07278$ | $0.0415$ | $1.92$ |
| $16$ | $0.07345$ | $0.0210$ | $1.97$ |
| $32$ | $0.07361$ | $0.0105$ | $1.99$ |
| $64$ | $0.07366$ | $0.0053$ | $2.00$ |

Enerji normundaki hata, @thm:ewk-fem teoreminin 2. maddesiyle uyumlu olarak, $h$ ile birlikte yarıya iner. Merkezdeki değer daha iyidir: hatası her adımda yaklaşık dörtte birine iner. Bölüm 4, $L^2$'deki ikinci mertebeyi açıklar.
:::

::: pitfall pit:ewk-thin-triangles (İnce üçgenler)
@eq:ewk-interpolation içindeki sabit $\sin^{-2} \theta_0$ içerir. Bir program üçgenleri hep aynı köşeden tekrar tekrar bölerse açılar $0$'a yakınsar ve daha küçük bir $h$ daha küçük bir sınır vermeyebilir. Kenarların orta noktalarını birleştirerek inceltin: o zaman her üçgen, açıları aynı olan dört üçgene ayrılır.
:::

::: check chk:ewk-fem
1. $1$ boyutta $V$, $(0, 1)$'in bir ağı üzerinde parçalı doğrusal olan ve uçlarda $0$ olan fonksiyonlar olsun. $-u'' = f$ için Galerkin çözümünün bütün ağ noktalarında $u$ ile uyuştuğunu gösterin.
2. Birim karenin düzgün ağı için, $-\Delta$'nın matrisinin bir iç köşeye ait satırını hesaplayın.
3. $a = D$ için neden $\lVert \nabla u_\mathcal{T} \rVert \le \lVert \nabla u \rVert$'dir?
:::
