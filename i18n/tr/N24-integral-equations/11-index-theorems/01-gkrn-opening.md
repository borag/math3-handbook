---
title: Bir eğri ve bir sayı
source: content/N24-integral-equations/11-index-theorems/01-gkrn-opening.md
source_hash: "b4f4184b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birim çember $\mathbb{T}$ üzerinde $a(z) = z^2 + \frac12 z$ olsun. @sec:tplz-toeplitz kısmındaki $T(a)$ Toeplitz operatörü, $H^2$ Hardy uzayının fonksiyonlarını $a$ ile çarpar. Matrisinin elemanları, ana köşegenin altındaki ikinci köşegende 1, birinci köşegende $\frac12$ ve bütün öteki yerlerde 0'dır. Bir $\lambda$ sayısı için $T(a) - \lambda = T(a - \lambda)$ operatörü hakkında iki soru sorarız. Sıfır uzayında kaç bağımsız vektör vardır? $(T(a) - \lambda) f = g$'nin bir çözümü varsa $g$ kaç bağımsız koşulu sağlamak zorundadır? Bir resim iki soruya da cevap verir.

## Üç bölgede sıfır uzayı vektörleri

$z$ çemberi bir kez dolanırken $a(z)$, @fig:gkrn-regions içindeki kapalı eğri boyunca ilerler. Eğri 0'ın çevresini iki kez dolanır. Dıştaki bir kuşağın her noktasının çevresini bir kez, dışarıdaki noktaların çevresini ise hiç dolanmaz.

::: example ex:gkrn-opening (z² + z/2 için sıfır uzayı vektörleri)
*Sıfır uzayı vektörü yok.* $f \in H^2$ ile $(a - \lambda) f = 0$ ise hemen hemen her yerde $f = 0$'dır, çünkü $a - \lambda$ polinomunun en çok iki sıfırı vardır. Demek ki her $\lambda$ için $T(a) - \lambda$'nın sıfır uzayında 0'dan farklı bir vektör yoktur.

*Koşullar.* $\lambda$ eğri üzerinde olmayan bir nokta olsun. O zaman $\mathbb{T}$ üzerinde $|a - \lambda| \ge \delta > 0$'dır. Demek ki $\lVert (a - \lambda) f \rVert_2 \ge \delta \lVert f \rVert_2$'dir ve $T(a) - \lambda$'nın görüntüsü kapalıdır. @prop:hilb-perp-perp gereğince görüntü, eşlenik operatörün sıfır uzayı vektörlerine ortogonal olan bütün $g$'lerden oluşur ve @eq:tplz-adjoint gereğince bu operatör $T(\overline{a} - \overline{\lambda})$'dır. Demek ki bağımsız koşulların sayısı, eşlenik operatörün bağımsız sıfır uzayı vektörlerinin sayısıdır. Bu operatör $g_0, g_1, \dots$ katsayılarına şöyle etki eder:
$$ g_j \; \longmapsto \; -\overline{\lambda} \, g_j + \tfrac12 g_{j+1} + g_{j+2} . $$ {#eq:gkrn-opening-adjoint}
$w$, $a - \lambda$'nın $|w| < 1$ olan bir sıfırıysa $g_j = \overline{w}^{\,j}$ bir sıfır uzayı vektörüdür, çünkü sağ taraf $\overline{w}^{\,j} \, \overline{(a(w) - \lambda)} = 0$'dır. Bu vektör şu fonksiyona aittir:
$$ k_w(z) = \sum_{j \ge 0} \overline{w}^{\,j} z^j = \frac{1}{1 - \overline{w} z} . $$ {#eq:gkrn-opening-kernel}
$|w| > 1$ olan bir sıfır, büyüyen bir dizi verir ve bu $\ell^2$'de değildir. $\frac12 g_{j+1} + g_{j+2} = \overline{\lambda} g_j$ fark denkleminin bütün çözümleri iki kuvvetin doğrusal bileşimleridir. $w_1 = w_2 = w$ ise ikinci çözüm $j \overline{w}^{\,j-1}$'dir. Demek ki eşlenik operatörün bağımsız sıfır uzayı vektörlerinin sayısı, $z^2 + \frac12 z - \lambda$'nın açık birim diskteki sıfırlarının sayısıdır.

*Beş nokta.* Bir program bunu eğrinin turlarıyla karşılaştırır.

| $\lambda$ | $a - \lambda$'nın sıfırları | eğrinin turları | $T(a) - \lambda$'nın sıfır uzayı vektörleri | eşleniğinkiler |
| --- | --- | --- | --- | --- |
| $0$ | $0$ ve $-0.5$ | 2 | 0 | 2 |
| $-\frac12$ | $-0.25 \pm 0.6614i$ | 2 | 0 | 2 |
| $i$ | $0.4795 + 0.6854i$ ve $-0.9795 - 0.6854i$ | 1 | 0 | 1 |
| $1$ | $0.7808$ ve $-1.2808$ | 1 | 0 | 1 |
| $2$ | $1.1861$ ve $-1.6861$ | 0 | 0 | 0 |

Son üç sütun `examples/N24/index` paketinin `Winding` ve `Nullity` fonksiyonlarından gelir.
:::

Her satırda sıfır uzayı vektörlerinin sayısı eksi koşulların sayısı, tur sayısının *eksi işaretlisidir*. Bir polinom için bunun nedeni argüman ilkesidir (@thm:argp-argument-principle). $\lambda$'nın çevresindeki tur sayısı, $a - \lambda$'nın diskteki sıfırlarının sayısıdır. Genel bir sürekli sembol için bir diskte sayılacak sıfırlar yoktur, çünkü sembol yalnızca çember üzerinde tanımlıdır. Eğrinin yine de turları vardır. Bu bölüm onların aynı farkı verdiğini gösterir.

## Bir program sıfır uzayı vektörlerini nasıl sayar

Bir sıfır uzayı vektörü sonsuz bir dizidir ve bir program yalnızca sonlu sayıda bileşen görür. $M$, $T(a) - \lambda$'nın ilk $n$ sütununu içeren matris olsun. Bu sütunlarda $n + 2$. satırın altındaki bütün elemanlar 0'dır, dolayısıyla $n + 2$ satır tutarız. O zaman $\lVert M x \rVert$, katsayıları $x$ olan $f$ polinomu için $(T(a) - \lambda) f$'nin hatasız normudur. Geç katsayıları küçük olan bir sıfır uzayı vektörü, kesildikten sonra, $\lVert Mx \rVert < \varepsilon \lVert x \rVert$ olan bir $x$ vektörü verir.

Demek ki program, $x \ne 0$ için $\lVert Mx \rVert < \varepsilon \lVert x \rVert$ olan en büyük uzayın boyutunu sayar. Bu, $M^* M - \varepsilon^2 I$'nın negatif özdeğerlerinin sayısıdır. Satır değiştirmeden yapılan yok etme, bu matrisi köşegen bir $D$ matrisiyle $L D L^*$ olarak yazar. Hiçbir pivot, yani $D$'nin hiçbir köşegen elemanı 0 olmadıkça bu işler. $L$ tersinir olduğundan Sylvester eylemsizlik yasası (@thm:form-hermitian-inertia), sayımın negatif pivotların sayısı olduğunu söyler.

```go file=examples/N24/index/index.go region=pivots
count := 0
for c := range g {
    g[c][c] -= complex(tol*tol, 0)
}
for c := range g {
    if real(g[c][c]) < 0 {
        count++
    }
    for i := c + 1; i < len(g); i++ {
        f := g[i][c] / g[c][c]
        for j := c; j < len(g); j++ {
            g[i][j] -= f * g[c][j]
        }
    }
}
return count
```

Burada `g`, $M^* M$ matrisidir ve `tol`, $\varepsilon$'dur. Tablo $n = 60$ ve $\varepsilon = 10^{-3}$ ile yapıldı.

Sayım doğru mudur? $d$, $N$ sıfır uzayının boyutu olsun ve $N$'ye ortogonal olan bütün $f$'ler için $\lVert (T(a) - \lambda) f \rVert \ge \delta \lVert f \rVert$ olsun. $\varepsilon \le \delta$ ise boyutu $d + 1$ olan bir uzay böyle bir $f \ne 0$ içerir, dolayısıyla sayım en çok $d$'dir. Büyük $n$ için kesilmiş sıfır uzayı vektörleri, $\lVert Mx \rVert$'in küçük olduğu $d$ boyutlu bir uzay gerer ve sayım $d$'dir. Ancak ve ancak görüntü kapalıysa böyle bir $\delta > 0$ sayısı vardır. Eğrinin kendisi üzerinde böyle bir $\delta$ yoktur ve sayım $\varepsilon$ ile $n$'ye bağlıdır.

## İşaretler

Tablodaki fark, N7'deki indekstir. Bir $A$ Fredholm operatörü için indeks şudur:
$$ \operatorname{ind} A = \dim \ker A - \operatorname{codim} \operatorname{ran} A $$ {#eq:gkrn-index}
(@def:fred-operator, @def:fred-index). Bu ciltte indeksi olan üç operatör ailesi vardır ve her birinin dolanım sayılı bir formülü vardır. İki formülün işareti eksi, birinin işareti artıdır.

::: remark rem:gkrn-signs (Üç formül ve işaretleri)
Eğriler pozitif yönde dolanılır, $\omega$, $-\infty$'dan $\infty$'a gider ve wind, 0'ın çevresindeki dolanım sayısıdır (@def:rhpr-index).

| operatör | indeksi | örnek |
| --- | --- | --- |
| $H^2$ üzerinde $T(a)$ | $-\operatorname{wind} a$ | $T(z)$, indeksi $-1$ olan sağa kaydırmadır |
| $L^2(0, \infty)$ üzerinde $W_\sigma$ | $-\operatorname{wind} \sigma$ | $\sigma = \frac{\omega - i}{\omega + i}$ için operatörün indeksi $-1$'dir |
| $L^2(\Gamma)$ üzerinde $aI + bS$ | $+\operatorname{wind} \frac{a - b}{a + b}$ | $a = 1 + t$, $b = 1 - t$ için $\frac{a-b}{a+b} = t$ ve operatörün indeksi $1$'dir |

Üç işaretin arkasındaki kural tek bir olgudur. $1, z, z^2, \dots$ kuvvetlerini $z$ ile çarpan operatör sabit fonksiyonları kaybeder, dolayısıyla indeksi $-1$'dir. Üçüncü satırda oranın payında *öteki* yarının, yani negatif kuvvetleri içeren yarının katsayısı vardır. $\frac{a+b}{a-b}$ ile işaret orada da eksi olurdu.
:::

Bu bölümde $S$ harfi, Bölüm 6-8'deki gibi, tekil Cauchy operatörüdür. Sağa kaydırma $T(z)$, sola kaydırma $T(z^{-1})$ ile gösterilir (@ex:tplz-shifts).

Sonraki kısım, @eq:gkrn-index eşitliğindeki iki sayının yerine bir tek özellik koyar: operatörün, kompakt operatörler farkıyla, bir tersi vardır. @sec:gkrn-commute, sembolleri sürekli olan Toeplitz operatörlerinin, kompakt operatörler farkıyla, sembolleri gibi çarpıldığını gösterir. @sec:gkrn-gohberg-krein iki parçayı birleştirir ve birinci satırdaki formülü ispatlar. Öteki satırlar @sec:gkrn-half-line ve @sec:gkrn-noether kısımlarındadır.

::: check chk:gkrn-opening
1. $a(\mathbb{T})$ eğrisinin $\lambda = -\frac34$ çevresindeki turlarını ve $a - \lambda$'nın birim diskteki sıfırlarını bulun.
2. $\lambda = \frac12$ noktası $a(-1)$'dir. $(-1)^j$ dizisi, eşlenik operatörün fark denklemini sağlar. Neden $H^2$'de bir sıfır uzayı vektörü değildir?
3. $a^*(z) = \overline{a(z)}$ olsun. $T(a^*)$'ın kaç bağımsız sıfır uzayı vektörü ve kaç koşulu vardır?
:::
