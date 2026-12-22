---
title: Ailelerin dönme sayısı ve şeytan merdiveni
source: content/N10-dynamical-systems/06-circle-homeomorphisms/06-rotn-staircase.md
source_hash: "7a7d080e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Arnold ailesinde dönme sayısı iki parametrenin fonksiyonudur. Her $K > 0$ için dönme sayısı her rasyonel değerin çevresindeki bir aralıkta sabittir ve her irrasyonel değeri tek bir noktada alır. Grafiği, her rasyonel yükseklikte bir basamağı olan bir merdivendir. $K = 1$ olduğunda bu basamaklar başka hiçbir şeye yer bırakmaz.

## Mod kilitlenmesi

$0 \le K \le 1$ sabitleyin ve @eq:rotn-arnold yükseltmesinin öteleme sayısını $\rho(\omega) = \rho(F_{\omega, K})$ diye yazın. $K = 0$ için $\rho(\omega) = \omega$ olur. Genel olarak $F_{\omega + 1, K} = F_{\omega, K} + 1$ olduğundan $\rho(\omega + 1) = \rho(\omega) + 1$ olur. @prop:rotn-continuity gereğince $\rho$ sürekli ve azalmayandır.

::: theorem thm:rotn-staircase (Arnold ailesinin şeytan merdiveni)
$0 < K \le 1$ olsun.

1. Her irrasyonel $r$ için $\rho(\omega) = r$ olan tek bir $\omega$ vardır.
2. Her rasyonel $p/q$ için $\rho(\omega) = p/q$ olan $\omega$ değerlerinin kümesi kapalı bir $[\omega^-, \omega^+]$ aralığıdır. Bu küme, şu koşulu sağlayan $\omega$ değerlerinden oluşur:
$$ \min_x \big( F_{\omega, K}^q(x) - x \big) \le p \le \max_x \big( F_{\omega, K}^q(x) - x \big) . $$ {#eq:rotn-locked}
3. $K = 1$ için bu aralıkların her birinin uzunluğu pozitiftir.
:::

::: proof
$F_\omega = F_{\omega, K}$ yazalım. $\delta > 0$ ise $F_{\omega + \delta} = F_\omega + \delta$ olur. $F_\omega$ artan olduğundan tümevarımla $F_{\omega + \delta}^q(x) \ge F_\omega^q(x) + \delta$ bulunur.

1. $\rho$ sürekli olduğundan ve $\rho(\omega + 1) = \rho(\omega) + 1$ olduğundan, ara değer teoremi gereği her değer alınır. $\rho(\omega) = r$ irrasyonel ve $0 < \delta < 1$ olsun. $q \ge 1$ için $qr$ sayılarının kesirli kısımları $[0, 1]$ içinde yoğundur. Bu yüzden $p = \lceil qr \rceil$ tam sayısı için $p - \delta \le qr < p$ olan bir $q$ vardır. $x$, $F_\omega^q(x) - x$ ifadesinin en büyük olduğu nokta olsun. @eq:rotn-error ve ispatı gereği bu en büyük değer $M_q$, $qr$'den küçük değildir. O zaman
$$ F_{\omega + \delta}^q(x) \ge F_\omega^q(x) + \delta \ge x + qr + \delta \ge x + p , $$
olur ve @lem:rotn-compare bize $\rho(\omega + \delta) \ge p/q > r$ verir. Demek ki $\rho$, $\omega$ noktasında kesin olarak artar ve $r$ değerini yalnızca bir kez alır.
2. $g_\omega(x) = F_\omega^q(x) - x - p$ olsun. @lem:rotn-compare gereğince ancak ve ancak $\max g_\omega \ge 0$ ise $\rho(\omega) \ge p/q$ olur ve ancak ve ancak $\min g_\omega \le 0$ ise $\rho(\omega) \le p/q$ olur. Bu, @eq:rotn-locked koşuludur. $\omega \mapsto \max g_\omega$ ve $\omega \mapsto \min g_\omega$ fonksiyonları süreklidir ve birinci paragraf gereği kesin olarak artar. Bu yüzden birinci koşul bir $[\omega^-, \infty)$ aralığında, ikinci koşul bir $(-\infty, \omega^+]$ aralığında sağlanır. $\rho$ değeri $p/q$'yu aldığı için bu iki aralığın kesişimi boş değildir.
3. $\omega^- = \omega^+$ ise bu $\omega$ için $\max g_\omega = \min g_\omega = 0$ olur, dolayısıyla her $x$ için $F_\omega^q(x) = x + p$ olur. $F_\omega'(\frac12) = 1 - K = 0$ olduğundan, zincir kuralı gereği sol tarafın $x = \frac12$ noktasındaki türevi $0$'dır. Sağ tarafın türevi $1$'dir. Bu bir çelişkidir.
:::

İkinci maddedeki aralıklar $0 < K < 1$ için de pozitif uzunluktadır, ama ispat başka bir fikir ister: $F_\omega^q(x) = x + p$ özdeşliği, $F_\omega$'nın birebir olmadığı karmaşık $x$ değerlerine de genişlerdi. Bu olguyu kullanıyoruz ve ispatını vermiyoruz. Demek ki her $K > 0$ için ailenin dönme sayısı, her rasyonel $p/q$ değerine $\omega$'nın bütün bir aralığı boyunca *kilitlenir*. Buna **mod kilitlenmesi** (mode locking) denir: @sec:rotn-homeomorphisms kısmındaki vuruşlarla sürülen osilatör, doğal frekanslarının bütün bir aralığı için her $q$ vuruşta $p$ çevrim tamamlar ve $\omega$ biraz değiştiğinde periyodik yörüngesini korur.

Sabit olmayan ama birleşimi yoğun olan bir açık aralıklar ailesinin her birinde sabit olan sürekli ve azalmayan bir fonksiyona **şeytan merdiveni** (devil's staircase) denir. N3'teki Cantor fonksiyonu (@prop:bv-cantor-function) bir örnektir: Cantor kümesinden çıkarılan her aralıkta sabittir. $0 < K \le 1$ için $\rho$ fonksiyonu bir şeytan merdivenidir. $\rho(\omega) < \rho(\omega')$ olan iki $\omega$ değerinin arasında, $\rho$'nun rasyonel bir sayı olduğu bütün bir aralık bulunur, bu yüzden açık basamaklar yoğundur. Bölümün başındaki @fig:rotn-opening içindeki resim, $K = 1$ için merdiveni gösteriyor.

## Arnold dilleri

İki parametrenin düzleminde basamaklar, $K = 0$ doğrusunun noktalarından büyüyen bölgeler hâlinde birleşir.

::: definition def:rotn-tongue (Arnold dili)
Bir rasyonel $p/q$ için $p/q$'nun **Arnold dili** (Arnold tongue) şu kümedir:
$$ T_{p/q} = \{ (\omega, K) : 0 \le K \le 1, \ \rho(F_{\omega, K}) = p/q \} . $$
:::

@thm:rotn-staircase gereğince her yatay $K = K_0$ doğrusu $T_{p/q}$ kümesini kapalı bir aralıkta keser. Bu aralık $K = 0$ için bir noktadır. $0$ dilini bulmak kolaydır: $F_{\omega, K}(x) - x = \omega + (K/2\pi) \sin 2\pi x$ olur ve $q = 1$ ile @eq:rotn-locked koşulu $|\omega| \le K/2\pi$ der. Demek ki $0$ dilinin $K$ yüksekliğindeki genişliği $K/\pi$'dir. Küçük $K$ için $p/q$ dili çok daha incedir: genişliği $K^q$ mertebesindedir. @fig:rotn-tongues içindeki resim, aşağıdaki algoritmayla hesaplanan, $q \le 5$ olan dilleri gösteriyor.

::: algorithm alg:rotn-tongue (İkiye bölme yöntemiyle bir dilin kenarları)
1. girdi: bir $p/q$ kesri, bir $0 \le K \le 1$ sayısı, bir $\tau > 0$ toleransı
2. verilen $\omega$ için $M(\omega)$ ve $m(\omega)$, $x \in [0, 1)$ üzerinde $F_{\omega, K}^q(x) - x - p$ ifadesinin en büyük ve en küçük değeri olsun; bunlar bir nokta ızgarasında bulunur ve altın kesit aramasıyla inceltilir
3. $a \leftarrow p/q - K/2\pi$, $b \leftarrow p/q + K/2\pi$; $b - a > \tau$ iken: $c \leftarrow (a + b)/2$; $M(c) \ge 0$ ise $b \leftarrow c$, değilse $a \leftarrow c$
4. $\omega^- \leftarrow (a + b)/2$
5. 3\. adımı $M$ yerine $m$ ile tekrarlayın ve sonuç $\omega^+$ olsun
6. $[\omega^-, \omega^+]$ aralığını döndürün
:::

Uç noktalar 3. adımdaki başlangıç aralığında yer alır: $|F_{\omega, K}(x) - x - \omega| \le K/2\pi$ olduğundan, $F^q$'nun yer değiştirmesi $q\omega$ değerinin $qK/2\pi$ yakınında kalır. `rotation` paketinin `Tongue` fonksiyonu algoritmayı izler.

```go file=examples/N10/rotation/rotation.go region=tongue
c := k / (2 * math.Pi)
r := float64(p) / float64(q)
bisect := func(useMax bool) float64 {
    // |F(x) - x - omega| <= c, so the end lies in [r - c, r + c].
    a, b := r-c-tol, r+c+tol
    for b-a > tol {
        w := (a + b) / 2
        hi, lo := extremes(Arnold(w, k), p, q, 64*q)
        v := lo
        if useMax {
            v = hi
        }
        if v >= 0 {
            b = w
        } else {
            a = w
        }
    }
    return (a + b) / 2
}
return bisect(true), bisect(false), nil
```

$K = 1$ için algoritma şu genişlikleri verir: $0$ noktasındaki basamak için $1/\pi = 0.3183$, $\frac12$ için $0.0740$, $\frac13$ için $0.0306$ ve $\frac25$ için $0.0102$. $K = \frac12$ için aynı basamakların genişlikleri $0.1592$, $0.0195$, $0.0042$ ve $0.00035$'tir.

::: figure fig:rotn-tongues {fig=n10-rotn-tongues panels=2 width=1.0}
(a) $\omega \in [0, 1]$ ve $K \in [0, 1]$ düzleminde $q \le 5$ olan $T_{p/q}$ Arnold dilleri. @alg:rotn-tongue ile $41$ yükseklikte hesaplanmıştır; $0$ dili iki yandaki iki bölgedir. (b) $[0.3, 0.45]$ üzerinde $K = \frac12$ (gri) ve $K = 1$ (siyah) için $\rho(\omega)$ dönme sayısı: $\frac13$, $\frac25$ ve $\frac38$ basamakları $K = 1$ için görünür, $K = \frac12$ için çok daha kısadır.
:::

$K = 1$ olduğunda basamaklar hemen her yeri doldurur. Świątek, $\rho(F_{\omega, 1})$ dönme sayısı irrasyonel olan $\omega \in [0, 1]$ kümesinin uzunluğunun $0$ olduğunu ispatladı [@swiatek1988]. Böylece basamakların toplam uzunluğu, Cantor fonksiyonunda olduğu gibi $1$'dir. $0 < K < 1$ için irrasyonel dönme sayılarının kümesi pozitif uzunluktadır ve Arnold'un gösterdiği gibi $K \to 0$ iken $[0, 1]$ aralığının hemen hemen tamamını doldurur [@arnold1961]. $K > 1$ için dönüşümler homeomorfizma değildir, diller üst üste biner ve bir yörüngenin artık tek bir dönme sayısı olmaz.

::: check chk:rotn-staircase
1. Hangi $\omega \in [0, 1)$ değerleri için $f_{\omega, 1/2}$ dönüşümünün bir sabit noktası vardır?
2. $K = 0$ için $\omega \mapsto \rho(\omega)$ fonksiyonu neden bir şeytan merdiveni değildir?
3. $K = 1$ için $\frac12$ basamağı $[0.4630, 0.5370]$ aralığıdır. $\rho(F_{\omega, 1}) = \frac32$ olduğu $\omega$ aralığı hangisidir?
:::
