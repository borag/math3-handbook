---
title: Hesaplama
source: content/N20-geometric-measure-theory/10-varifolds-allard/09-vrfd-computing.md
source_hash: "b330d314"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Durgun bir yüzey bilgisayarla bulunabilir: sınırı doğru olan herhangi bir yüzeyle başlayın ve onu alanı azalacak şekilde hareket ettirin. Bunu doğru parçalarından oluşan ağlar ve üçgenlerden oluşan yüzeyler için yapıyoruz. Her iki durumda da bir şekil, köşelerin bir listesi $p_1, \dots, p_N \in \mathbb{R}^3$ ile hücrelerin bir listesidir; hücreler köşe ikilileri ya da üçlüleridir. Bazı köşeler sabittir.

## Gradyan

$A(p_1, \dots, p_N)$, hücrelerin uzunluklarının ya da alanlarının toplamı olsun. Bunun gradyanı, şeklin her hücre üzerinde doğrusal olan vektör alanları için birinci varyasyonudur. $a$'dan $b$'ye giden bir doğru parçasının katkısı şudur:
$$ \frac{\partial |b - a|}{\partial a} = - \frac{b - a}{|b - a|} , \qquad \frac{\partial |b - a|}{\partial b} = \frac{b - a}{|b - a|} . $$ {#eq:vrfd-edge-gradient}
Köşeleri $a, b, c$ olan bir üçgen için $N = \frac{(b - a) \times (c - a)}{|(b - a) \times (c - a)|}$ olsun. $a$ hareket ettiğinde alan, $b$'den $c$'ye giden kenara ait yükseklik gibi değişir, dolayısıyla şu geçerlidir:
$$ \frac{\partial \operatorname{area}}{\partial a} = \tfrac12 N \times (c - b) . $$ {#eq:vrfd-triangle-gradient}
Bu vektör üçgenin düzleminde yatar, karşı kenara ortogonaldir ve ondan uzağa doğru yönelir. Bir ağın bir düğümü için gradyan $- \sum_i u_i$ olur. Dolayısıyla gradyan ancak ve ancak her serbest düğüm dengede ise $0$ olur. O zaman üç doğru parçası olan bir serbest düğümün açıları $120°$ olur.

::: algorithm alg:vrfd-gradient (Uzunluk ya da alan için iniş)
Girdi: bazıları sabit olan $p$ köşeleri, hücrelerin bir listesi ve $\varepsilon > 0$ ile $\sigma > 0$ sayıları. Çıktı: $|\nabla A(p)| \le \varepsilon$ koşulunu sağlayan $p$ köşeleri ya da bir hücrenin fazla küçüldüğünü bildiren bir rapor.

1. $t = 1$ alın.
2. $A(p)$ ve $g = \nabla A(p)$ değerlerini hesaplayın ve sabit köşelerde $g = 0$ alın.
3. Bir hücrenin uzunluğu ya da alanı $\sigma$'dan küçükse bunu bildirin ve durun. $|g| \le \varepsilon$ ise $p$'yi döndürün.
4. $q = p - t g$ olsun. $A(q) > A(p) - \frac t2 |g|^2$ olduğu sürece $t$ yerine $\frac t2$ koyun ve $q$'yu yeniden hesaplayın.
5. $p = q$ ve $t = 2t$ alın. Adım 2'ye gidin.
:::

Küçük $t$ için $A(p - tg) = A(p) - t|g|^2 + O(t^2)$ olur, dolayısıyla adım 4'teki döngü sona erer. Bütün hücreler sabit bir boyuttan büyük kalırsa $A$'nın ikinci türevleri yol boyunca sınırlıdır ve bütün $t$ adımları pozitif bir sayının üstünde kalır. $\frac t2 |g|^2$ sayılarının toplamı en çok başlangıçtaki uzunluk ya da alan kadardır. Dolayısıyla $|g|$, $0$'a yakınsar ve algoritma sona erer. Limit dengededir. Limitin en kısa ağ olması gerekmez ve hücrelerin listesi hiç değişmez.

```go file=examples/N20/varifolds/varifolds.go region=descend
// Descend moves the free corners against the gradient until its length is at
// most tol. It stops with done = false if a cell gets smaller than tiny, or
// after the given number of steps.
func (s *Shape) Descend(tol, tiny float64, steps int) (total float64, done bool) {
    total, grad, least := s.Measure(s.P)
    for t := 1.0; steps > 0 && least >= tiny; steps-- {
        g2 := 0.0
        for _, g := range grad {
            g2 += dot(g, g)
        }
        if g2 <= tol*tol {
            return total, true
        }
        for {
            q := make([]Vec, len(s.P))
            for i := range q {
                q[i] = add(s.P[i], grad[i], -t)
            }
            if m, g, l := s.Measure(q); m <= total-t*g2/2 {
                s.P, total, grad, least = q, m, g, l
                break
            }
            t /= 2
        }
        t *= 2
    }
    return total, false
}
```

Bu kural için sınır, $10^{-8}$ dolayında bir toleranstır. O zaman $\frac t2 |g|^2$, $A$'nın yuvarlama hatasından küçüktür ve adım 4 bir azalmayı gürültüden ayırt edemez.

## Ağlar

::: example ex:vrfd-networks (Dört sabit nokta)
Genişliği $w$ ve yüksekliği $1$ olan bir dikdörtgenin köşelerini alın. İki serbest düğüm birbirine bağlıdır; birincisi soldaki iki köşeye, ikincisi sağdaki iki köşeye bağlıdır.

$w = 1$ için program $2.7321$ uzunluğuyla sona erer; bu, @eq:vrfd-square-network eşitliğindeki gibi $1 + \sqrt3$ sayısıdır. Açılar $120°$'dir ve kosinüsteki hata $10^{-5}$'ten küçüktür. @fig:vrfd-network başlangıcı ve sonu gösteriyor.

$w = \frac12$ için bu şeklin bir dengesi yoktur. İki üçlü noktanın arasındaki uzaklığın $w - \frac{1}{\sqrt3} < 0$ olması gerekirdi. Program bu noktaları birbirine doğru hareket ettirir ve aralarındaki uzaklık $\sigma = 10^{-3}$ değerinden küçük olunca durur. Artık ağ neredeyse iki köşegendir. Köşegenler, @ex:vrfd-junctions gereğince dengededir. Ama bir düğümün üst kenar, bir düğümün alt kenar için olduğu farklı bir hücre listesi daha kısa olan $1 + \frac{\sqrt3}{2} = 1.8660$ uzunluğunu verir. Köşegenlerin uzunluğu $\sqrt5 = 2.2361$ olur. Program bu değişikliği yapmaz. Bunu bir insanın ya da başka bir programın yapması gerekir.
:::

::: figure fig:vrfd-network {fig=n20-vrfd-network width=0.95}
(a) Birim kare için başlangıçtaki ağ (kesikli) ve inişten sonraki ağ. (b) Genişliği $\frac12$ olan bir dikdörtgen. İki üçlü nokta buluşur ve program durur. (c) Aynı dört nokta, öbür hücre listesiyle. Bu ağ dengededir ve daha kısadır.
:::

## İki çember arasında bir yüzey

Paralel düzlemlerde, aralarındaki uzaklık $h$ olan ve merkezleri aynı eksen üzerinde bulunan iki birim çember alın. Bir $\{ |(x_1, x_2)| = c \cosh \frac{x_3}{c} \}$ katenoidi, $c \cosh \frac{h}{2c} = 1$ ise her iki çemberle de buluşur. $c \mapsto c \cosh \frac{h}{2c}$ fonksiyonu dışbükeydir, dolayısıyla bu denklemin iki çözümü ya da bir çözümü vardır ya da hiç çözümü yoktur. $h = 1.3255$ uzaklığına kadar bir çözüm vardır. Daha büyük bir $h$ için hiçbir katenoit çemberleri birleştirmez.

::: example ex:vrfd-descent-catenoid (Üçgenler ve bir katenoit)
$h = 1$ için büyük olan çözüm $c = 0.8483$ olur. Katenoidin alanı $\pi c (h + c \sinh \frac hc) = 5.9918$ olur. Çemberler arasındaki silindirin alanı $2\pi = 6.2832$ olur. Program, her birinde $k$ köşe bulunan $j + 1$ çemberli bir silindirle başlar. İniş şunları verir:

| $k$ | $j$ | alan | $5.9918$ ile fark |
| --- | --- | --- | --- |
| $12$ | $4$ | $5.9546$ | $0.0372$ |
| $24$ | $8$ | $5.9828$ | $0.0090$ |

Üçgenlerin boyutunun yarıya inmesi farkı yaklaşık $4$'e böler. Alan fazla küçüktür, çünkü çemberin yerini çemberin içindeki bir çokgen alır. $h = 1.4$ için boyun, bir üçgen $\sigma$'dan küçük olana kadar incelir ve program durur. Bir sabun zarı bu anda kopar ve geriye iki disk bırakır.
:::

Üçgenlenmiş yüzeyler için daha iyi yöntemler, her adımda katsayıları açıların kotanjantları olan bir doğrusal denklem çözer [@pinkallpolthier1993].

::: check chk:vrfd-computing
1. Bir üçgenin köşeleri için @eq:vrfd-triangle-gradient ile verilen üç gradyanı toplayın. Toplam neden $0$ olmak zorundadır?
2. Başlangıç, merkezde bir serbest düğümü olan köşegen çifti ise algoritma ne yapar?
3. Program $h = 1.4$ için neden iki diski bulmaz?
:::
