---
title: Kritik değerleri hesaplama
source: content/G9-differential-topology/01-sard-theorem/08-msrd-computing.md
source_hash: "c32d8bfd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: algorithm alg:msrd-cantor-map (Bir Cantor kümesi üzerinde tırmanan fonksiyon)
*Girdi:* $x \in [0, 1]$ ve bir $D \geq 3$ derinliği.

*Çıktı:* en çok $3^{-D}$ hatayla $g(x)$ ve en çok $2s_D$ hatayla $g'(x)$.

1. $C$ için $I = [0, 1]$ ve $K$ için $J = [0, 1]$ ile başlayın.
2. $n = 0, \dots, D - 1$ için $I$'nın boşluğunu bulun. $x$ bu boşluktaysa $t \in (0, 1)$ onun buradaki konumu, $c$ de $J$'nin ilk noktası olsun. $c + 3^{-n-1}(1 + h(t))$ ve $s_n h'(t)$ değerlerini döndürün. $x$ boşluğun bir yanındaysa $I$ ve $J$ yerine bunların bu yandaki parçalarını alın.
3. $J$'nin ilk noktasını, türev için de $0$ değerini döndürün.
:::

*Neden doğrudur.* Her adımda $g$, $I$'yı $J$ üzerine örten olarak gönderir. $D$ adımdan sonra $J$'nin uzunluğu $3^{-D}$ olur ve $I$ üzerinde $g' \leq 2s_D$ olur, çünkü eğimler adım $3$'ten itibaren artmaz.

Programda `a` ve `c`, $I$ ile $J$'nin ilk noktalarıdır, `k` ise $J$'nin uzunluğudur. `step` fonksiyonu $h(t)$ ve $h'(t)$ değerlerini döndürür.

```go file=examples/G9/sard/cantor.go region=cantor
// Climb returns g(x) and g'(x) for 0 <= x <= 1. The error of g is at most 3^-depth.
func Climb(x float64, depth int) (g, slope float64) {
    a, c, k := 0.0, 0.0, 1.0 // at step n we have k = 3^-n
    for n := range depth {
        size := math.Ldexp(1, -n) / float64(n+1)
        child := math.Ldexp(1, -n-1) / float64(n+2)
        gap := size - 2*child
        t := (x - a - child) / gap
        switch {
        case t <= 0:
        case t < 1:
            h, dh := step(t)
            return c + k/3*(1+h), k / 3 / gap * dh
        default:
            a, c = a+child+gap, c+2*k/3
        }
        k /= 3
    }
    return c, 0
}
```

`examples/G9/sard` paketi bu algoritmayı ve bir sonrakini içerir. Paket, rasyonel sayılarla hesap yaparak $g$'nin, $C$'nin adım $10$'daki aralıklarının $2048$ uç noktasının hepsini $K$'ninkilere gönderdiğini bulur.

Şimdi $f$, $x$ ve $y$'ye göre periyodu $2\pi$ olan bir trigonometrik polinom, yani simit üzerinde bir fonksiyon olsun.

::: algorithm alg:msrd-critical-values (Birçok başlangıçtan kritik noktalar)
*Girdi:* bir $f$ trigonometrik polinomu ve bir $s$ sayısı.

*Çıktı:* $f$'nin kritik noktalarının, değerleriyle birlikte bir listesi.

1. $s \times s$ noktalı bir ızgaranın her noktasından başlayarak $df = 0$ denklemi için Newton yöntemini çalıştırın.
2. Yöntem $|df| < 10^{-11}$ olan bir noktaya ulaşırsa, zaten listede değilse bu noktayı listeye ekleyin.
3. İkinci türevlerin determinantının pozitif olduğu her kritik nokta için $1$, negatif olduğu her kritik nokta için $-1$ ekleyin.
:::

*Neyi ispatlar.* Liste bir kritik noktayı kaçırabilir. Simit üzerinde, bütün kritik noktalar yozlaşmamışsa, adım 3'teki toplamın bütün kritik noktalar üzerinden değeri, Poincaré-Hopf teoremi (Bölüm 4) gereğince $0$ olur. Dolayısıyla başka bir toplam, bir noktanın eksik olduğunu gösterir.

Yarıçapları $2$ ve $1$ olan simit üzerindeki $(2 + \cos y)\cos x$ yüksekliği için program, değerleri $-3, -1, 1, 3$ olan dört nokta bulur. Bunlar $x, y \in \{0, \pi\}$ olan noktalardır.

Bir ızgara, bütün kritik değerleri içeren bir küme de verebilir. $B$, $f$'nin ikinci türevinin normu için bir sınır olsun. $h = \sqrt{2} \, \pi/s$ olsun; böylece simidin her noktasına en çok $h$ uzaklıkta bir ızgara noktası vardır. $p$ kritikse ve $z$ ona yakın bir ızgara noktasıysa şunlar geçerlidir:
$$ |df_z| \leq Bh , \qquad |f(z) - f(p)| \leq \tfrac12 Bh^2 . $$ {#eq:msrd-blind}
$|df_z| \leq Bh$ olan ızgara noktalarını işaretleyin. Bütün kritik değerler, işaretli noktalardaki $f(z)$ değerlerinin çevresindeki $Bh^2$ uzunluğundaki aralıkların $E_s$ birleşiminde bulunur. Yükseklik için $B = 4$ alırız:

| $s$ | $25$ | $50$ | $100$ | $200$ |
| --- | --- | --- | --- | --- |
| işaretli noktalar | $79$ | $60$ | $60$ | $60$ |
| $E_s$ uzunluğu | $1.678$ | $0.315$ | $0.0789$ | $0.0197$ |

Uzunluk her $f$ için $0$'a gider mi? $V_\eta$, $|df_z| \leq \eta$ ve $|t| \leq \eta$ olmak üzere bütün $f(z) + t$ sayılarının kümesi olsun. Bu küme kompakttır ve büyük $s$ için $E_s \subseteq V_\eta$ olur. Bütün $V_\eta$ kümelerinin kesişimi, kritik değerlerin kümesidir. Dolayısıyla $V_\eta$'nın uzunluğu bu kümenin uzunluğuna gider ve bu uzunluk @thm:msrd-morse-sard gereğince $0$'dır.

::: check chk:msrd-computing
1. @alg:msrd-cantor-map ile verilen algoritmayı $x = \frac12$ için elle uygulayın. Hangi değeri ve hangi türevi elde edersiniz?
2. @eq:msrd-blind içindeki iki kestirimi ispatlayın.
3. $f$'nin bütün kritik noktaları yozlaşmamış olsun. $E_s$'nin uzunluğunun en çok bir sabit çarpı $1/s^2$ olduğunu gösterin.
:::
