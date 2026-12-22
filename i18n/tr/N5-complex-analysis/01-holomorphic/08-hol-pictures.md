---
title: Karmaşık fonksiyonların resimleri
source: content/N5-complex-analysis/01-holomorphic/08-hol-pictures.md
source_hash: "d8f68d47"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $\mathbb{C} \to \mathbb{C}$ fonksiyonunun grafiği dört gerçek boyutlu bir uzayda durur, bu yüzden onu çizemeyiz. İki başka resim işe yarar. Birincisi, @fig:hol-opening içindeki gibi, $z$-düzleminde bir ızgara ve onun $w$-düzlemindeki görüntüsünü çizer. İkincisi, $z$-düzleminde $u = \operatorname{Re} f$ ve $v = \operatorname{Im} f$ fonksiyonlarının seviye eğrilerini çizer. Holomorf fonksiyonlarda iki resim de neredeyse kare kalan küçük kareler ve dik açıyla kesişen eğriler gösterir.

## Izgaraların görüntüleri

Bir ızgara doğrusu bir $t \mapsto z_0 + t d$ doğru parçasıdır ve görüntüsü $t \mapsto f(z_0 + td)$ eğrisidir. $f(z) = z^2$ ve $x = a \neq 0$ düşey doğrusu için $u = a^2 - t^2$ ve $v = 2at$ buluruz. Böylece görüntü, sola açılan $u = a^2 - v^2/4a^2$ parabolüdür. $y = b \neq 0$ yatay doğrusu, sağa açılan $u = v^2/4b^2 - b^2$ parabolüne gider. $a + bi$ noktasının görüntüsünde iki parabol, iki doğru gibi, dik açıyla kesişir.

$f(z) = 1/z$ için görüntüler çemberlerdir. $w = 1/z$ yazalım; o zaman $z = 1/w$ olur. $w = u + iv$ olsun. $a \neq 0$ için $x = a$ doğrusu, $\operatorname{Re}(1/w) = u/(u^2 + v^2) = a$ olan kümedir, yani $u^2 + v^2 - u/a = 0$. Bu, merkezi $1/(2a)$ ve yarıçapı $1/(2|a|)$ olan ve $0$ noktası çıkarılmış çemberdir. Aynı biçimde $y = b$ doğrusu, merkezi $-i/(2b)$ olan ve $0$'dan geçen çembere gider. @fig:hol-inversion bu görüntüleri gösteriyor. @sec:hol-riemann-sphere kısmındaki Riemann küresi üzerinde eksik nokta $\infty$'un görüntüsüdür ve @thm:hol-stereographic-circles doğrunun ve çemberin ikisinin de küre üzerinde çember olduğunu söyler.

::: figure fig:hol-inversion {fig=n5-hol-inversion width=0.85}
(a) $a, b = \pm\tfrac12, \pm1, \pm2$ için $x = a$ ve $y = b$ doğruları. (b) Bunların $z \mapsto 1/z$ altındaki görüntüleri: $0$'dan geçen, merkezleri gerçek eksende $1/(2a)$ ve sanal eksende $-i/(2b)$ olan çemberler. $x = \tfrac12$ doğrusu $|w - 1| = 1$ çemberine, $x = 2$ doğrusu $|w - \tfrac14| = \tfrac14$ çemberine gider.
:::

Bir program her dönüşüm için böyle resimler çizer. Her ızgara doğrusundan çok sayıda nokta örnekler, örnekleri dönüştürür ve görüntüleri doğru parçalarıyla birleştirir. $1/z$ için $0$ gibi, $f$'nin tanımlı olmadığı bir noktanın yakınında, komşu iki örneğin görüntüleri birbirinden uzak olabilir ve aralarındaki doğru parçası resmin üstünden geçen sahte bir çizgi olurdu. Program kırık çizgiyi orada keser.

::: algorithm alg:hol-grid-image (Izgara doğrularının görüntüleri)
1. girdi: $f$, $a$'dan $b$'ye bir doğru parçası, bir $n$ adım sayısı ve görüntüde bir adımın uzunluğu için bir $J$ sınırı
2. $k = 0, 1, \dots, n$ için:
3. | $z = a + (b - a) k / n$ ve $w = f(z)$ değerlerini hesaplayın
4. | $w$ sonlu değilse ya da geçerli parçanın son noktasının $w$'ye uzaklığı $J$'den büyükse geçerli parçayı kapatın
5. | $w$ sonluysa $w$'yi geçerli parçaya ekleyin
6. en az iki noktası olan parçaları döndürün
:::

Algoritmanın 2., 3., 4. ve 5. adımlarındaki döngü şu koddur.

```go file=examples/N5/cplx/cplx.go region=sample
for k := 0; k <= n; k++ {
    z := a + (b-a)*complex(float64(k)/float64(n), 0)
    w := f(z)
    if !finite(w) || (len(cur) > 0 && cmplx.Abs(w-cur[len(cur)-1]) > jump) {
        if len(cur) > 1 {
            out = append(out, cur)
        }
        cur = nil
        if !finite(w) {
            continue
        }
    }
    cur = append(cur, w)
}
```

Paketin testleri $x = 1$ doğrusunun $z^2$ ve $1/z$ altındaki görüntülerini kontrol eder. Ayrıca sanal eksenin $1/z$ altındaki görüntüsünün iki parça olarak geldiğini kontrol eder. Paket ayrıca $u_x$, $u_y$, $v_x$ ve $v_y$ değerlerini merkezî fark bölümleriyle yaklaşık olarak hesaplar ve @eq:hol-cauchy-riemann denklemlerinden $|u_x - v_y| + |u_y + v_x|$ sapmasını bildirir. Adım $10^{-5}$ iken sapma $z^2$ için $10^{-8}$'in altındadır, $\bar z$ için her noktada $2$'dir.

## Seviye eğrileri

İkinci resim, birkaç sabit için $u = c$ ve $v = d$ eğrilerini çizer. $f(z) = z^2$ için bunlar, @fig:hol-level-curves içindeki gibi, $x^2 - y^2 = c$ ve $2xy = d$ hiperbolleridir.

::: figure fig:hol-level-curves {fig=n5-hol-level-curves width=0.42}
$0$, $\pm\tfrac12$, $\pm1$ ve $\pm2$ seviyeleri için $u = x^2 - y^2$ ve $v = 2xy$ fonksiyonlarının seviye eğrileri. $0$ dışında her $u = c$ eğrisi her $v = d$ eğrisiyle dik açıyla kesişir. $2z$ türevinin sıfır olduğu $0$'da $u = 0$ (köşegenler) ve $v = 0$ (eksenler) seviye kümeleri $\pi/4$ açısıyla kesişir.
:::

::: corollary cor:hol-orthogonal-levels (Seviye eğrileri dik açıyla kesişir)
$f = u + iv$, $U$ üzerinde holomorf olsun ve $a \in U$ için $f'(a) \neq 0$ olsun. O zaman $u$ ve $v$'nin $a$ noktasındaki gradyanları ortogonaldir, sıfırdan farklıdır ve aynı $|f'(a)|$ uzunluğundadır. Dolayısıyla $u$ ve $v$'nin $a$'dan geçen seviye eğrileri dik açıyla kesişir.
:::

::: proof
@eq:hol-cauchy-riemann gereğince gradyanlar $\nabla u = (u_x, u_y)$ ve $\nabla v = (v_x, v_y) = (-u_y, u_x)$ olur. İç çarpımları $0$'dır ve ikisinin de uzunluğu $\sqrt{u_x^2 + u_y^2} = |f'(a)|$ olup $0$ değildir. Bir fonksiyonun bir noktadan geçen seviye eğrisi, N2'ye göre (@cor:inv-level-set-graph ve @prop:tangent-space-kernel), orada gradyanına diktir. Bu yüzden iki seviye eğrisi dik açıyla kesişir.
:::

::: lean cor:hol-orthogonal-levels
:::

İki resim tek bir olguyu gösterir. $f'(a) \neq 0$ olan holomorf bir dönüşüm, $a$ noktasındaki bütün yönleri aynı açıyla döndürür, bu yüzden eğriler arasındaki açıları korur. Bölüm 9 bu tür dönüşümlere konform der.

::: check chk:hol-pictures
1. $y = x$ doğrusunun $z^2$ ve $1/z$ altındaki görüntüsünü bulun.
2. $\operatorname{Re}(1/z)$ ve $\operatorname{Im}(1/z)$ fonksiyonlarının seviye eğrilerini bulun ve dik açıyla kesiştiklerini kontrol edin.
3. @alg:hol-grid-image algoritmasındaki program, gerçek eksenin $1/z$ altındaki görüntüsü için, $-1$'den $1$'e çift sayıda adımla örneklenince ne çizer?
:::
