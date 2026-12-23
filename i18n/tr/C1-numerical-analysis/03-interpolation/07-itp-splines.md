---
title: Kübik spline'lar
source: content/C1-numerical-analysis/03-interpolation/07-itp-splines.md
source_hash: "fd706b83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:itp-spline içindeki veri bir basamaktır: $x = 0, 1, \dots, 7$ için $0, 0, 0, 1, 1, 1, \frac{1}{2}, \frac{1}{2}$. Bu noktalardan geçen 7. dereceden polinom, verinin düz olduğu ilk iki nokta arasında $0.96$ değerine çıkar. Noktalardan geçen kırık doğrunun böyle salınımları yoktur ve pürüzsüz $f$ için hatası @eq:itp-error gereğince en çok $h^2 \lVert f'' \rVert_\infty/8$'dir. Ama köşeleri vardır. Kübik bir spline her parçada düşük dereceyi korur ve köşeleri ortadan kaldırır.

::: figure fig:itp-spline {fig=c1-itp-spline width=0.9}
$x = 0, \dots, 7$ noktalarında sekiz veri noktası. Siyah: 7. dereceden interpolasyon polinomu; verinin düz olduğu yerlerde $0.96$, $-0.36$ ve $-0.29$ değerlerine varan salınımlar var. Vurgulu: aynı noktalardan geçen doğal kübik spline; $-0.2$ ile $1.2$ arasında kalır.
:::

## Tanım

::: definition def:itp-spline (Kübik spline)
$a = x_0 < x_1 < \dots < x_n = b$ düğüm noktaları olsun. Bu düğümler üzerinde bir **kübik spline** (cubic spline), her $[x_i, x_{i + 1}]$ aralığında derecesi en çok 3 olan bir polinom olan $s \in C^2[a, b]$ fonksiyonudur. Bir **doğal kübik spline** (natural cubic spline) ayrıca $s''(a) = s''(b) = 0$ koşulunu sağlar.
:::

::: lean def:itp-spline
:::

Ad, çizimcilerin çivilerin arasından büktüğü ince ahşap cetvelden, yani spline'dan gelir. Matematiksel tanımı Schoenberg vermiştir [@schoenberg1946]. Bir interpolasyon spline'ı için koşulları sayın: $n$ kübiğin $4n$ katsayısı vardır. Düğümlerdeki değerler ile $n - 1$ iç düğümde $s'$ ve $s''$ sürekliliği $2n + 2(n - 1) = 4n - 2$ koşul verir. İki koşul kalır, her uçta bir tane. Doğal spline orada $s'' = 0$ alır.

$h_i = x_{i + 1} - x_i$ olsun, $d_i = (y_{i + 1} - y_i)/h_i$ kirişin eğimi olsun ve $M_i = s''(x_i)$ bilinmeyen ikinci türevler olsun. $[x_i, x_{i + 1}]$ üzerinde $s''$ doğrusaldır ve $M_i$'den $M_{i + 1}$'e gider. İki kez integral alıp $y_i, y_{i + 1}$ değerlerini sağlatınca şu elde edilir:
$$ s(x) = M_i \frac{(x_{i + 1} - x)^3}{6 h_i} + M_{i + 1} \frac{(x - x_i)^3}{6 h_i} + \Bigl( \frac{y_i}{h_i} - \frac{M_i h_i}{6} \Bigr) (x_{i + 1} - x) + \Bigl( \frac{y_{i + 1}}{h_i} - \frac{M_{i + 1} h_i}{6} \Bigr) (x - x_i) . $$ {#eq:itp-spline-piece}
$M_i$ değerleri ne olursa olsun bu $s$ süreklidir ve $s''$ de süreklidir. $x_i$ noktasında sağdan eğim $d_i - h_i (2 M_i + M_{i + 1})/6$, soldan eğim $d_{i - 1} + h_{i - 1} (M_{i - 1} + 2 M_i)/6$'dır. Bunlar şu durumda eşit olur:
$$ h_{i - 1} M_{i - 1} + 2 (h_{i - 1} + h_i) M_i + h_i M_{i + 1} = 6 (d_i - d_{i - 1}), \qquad i = 1, \dots, n - 1 . $$ {#eq:itp-spline-system}

::: proposition prop:itp-spline-system (Spline sistemi) {lean="none: Mathlib has no splines, the piecewise cubic polynomials with two continuous derivatives"}
Her düğüm ve değer seçimi için $s(x_i) = y_i$ koşulunu sağlayan tek bir doğal kübik spline $s$ vardır. İkinci türevleri $M_1, \dots, M_{n - 1}$, $M_0 = M_n = 0$ ile @eq:itp-spline-system sistemini çözer.
:::

::: proof
Yukarıdaki türetmeye göre $s$, ancak ve ancak $M_i$ değerleri sistemi çözüyorsa bir doğal interpolasyon spline'ıdır. Sistemin matrisi üç köşegenlidir ve her satırda $2(h_{i - 1} + h_i)$ köşegen elemanı, diğer elemanların toplamı $h_{i - 1} + h_i$'den büyüktür. $A M = 0$ olsun ve $\lvert M_i \rvert$ en büyük olsun. $i$. satır $2 (h_{i - 1} + h_i) \lvert M_i \rvert \le h_{i - 1} \lvert M_{i - 1} \rvert + h_i \lvert M_{i + 1} \rvert \le (h_{i - 1} + h_i) \lvert M_i \rvert$ verir, dolayısıyla $M_i = 0$ ve $M = 0$ olur. Demek ki $A$ tekil değildir.
:::

Bölüm 7, böyle bir matris için Gauss yok etmesinin satır değişimine gerek duymadığını ve kararlı kaldığını gösterir. Üç köşegenli bir matris için maliyeti $O(n)$ işlemdir. Program @eq:itp-spline-system satırlarını ve $M_0 = M_n = 0$ doğal uç satırlarını kurar:

```go file=examples/C1/interp/spline.go region=spline-natural
for i := 1; i < n; i++ { // row i: the slopes of the two pieces agree at x_i
    sub[i], dia[i], sup[i] = h[i-1], 2*(h[i-1]+h[i]), h[i]
    r[i] = 6 * ((y[i+1]-y[i])/h[i] - (y[i]-y[i-1])/h[i-1])
}
dia[0], dia[n] = 1, 1 // natural ends: M_0 = M_n = 0
```

$0, 1, 2, 3, 4$ düğümleri ve $0, 1, 0, 1, 0$ değerleri için örnek, $M_i$ değerlerini ve $s(0.5)$'i yazdırır:

```text
[0 -4.285714285714286 5.142857142857142 -4.285714285714286 0]
0.7679
```

Burada $d_i = \pm 1$'dir ve $4 M_1 + M_2 = -12$, $M_1 + 4 M_2 + M_3 = 12$, $M_2 + 4 M_3 = -12$ satırları $M_1 = M_3 = -\frac{30}{7}$ ve $M_2 = \frac{36}{7}$ verir.

## Diğer uç koşulları

$s'(a) = f'(a)$ ve $s'(b) = f'(b)$ eğimleri biliniyorsa, kenetli spline bunları kullanır. Yukarıdaki eğim formülleri şu uç satırlarını verir:
$$ 2 h_0 M_0 + h_0 M_1 = 6 (d_0 - f'(a)), \qquad h_{n - 1} M_{n - 1} + 2 h_{n - 1} M_n = 6 (f'(b) - d_{n - 1}) , $$
ve sistem köşegen baskın kalır. `Spline` fonksiyonu bu durum için bir bayrak alır. Eğimler yoksa, “düğüm değil” (not-a-knot) koşulu $s'''$ türevinin $x_1$ ve $x_{n - 1}$ noktalarında sürekli olmasını ister. Böylece ilk iki parça tek bir kübik, son iki parça da tek bir kübik olur. Her iki koşul da her kübiği yeniden üretir, doğal koşul bunu yapmaz.

## En küçük eğrilik

Doğal spline'ın adını açıklayan bir özelliği vardır.

::: theorem thm:itp-holladay (Holladay teoremi) {lean="none: Mathlib has no splines, the piecewise cubic polynomials with two continuous derivatives"}
$s$, $i = 0, \dots, n$, $n \ge 1$ için $s(x_i) = y_i$ koşulunu sağlayan doğal kübik spline olsun. $g(x_i) = y_i$ olan her $g \in C^2[a, b]$ için
$$ \int_a^b s''(x)^2 \, dx \le \int_a^b g''(x)^2 \, dx , $$
eşitlik yalnızca $g = s$ için geçerlidir [@holladay1957].
:::

::: proof
$e = g - s$ alın. O zaman $\int g''^2 = \int s''^2 + 2 \int s'' e'' + \int e''^2$ olur ve $\int_a^b s'' e'' = 0$ göstermek yeter. Kısmi integral alın: $\int_a^b s'' e'' = \bigl[ s'' e' \bigr]_a^b - \int_a^b s''' e'$. $s''(a) = s''(b) = 0$ olduğundan ilk terim $0$'dır. $(x_i, x_{i + 1})$ üzerinde $s'''$ bir $c_i$ sabitidir, bu yüzden ikinci terim $\sum_i c_i \bigl( e(x_{i + 1}) - e(x_i) \bigr) = 0$ olur, çünkü $e$ düğümlerde sıfırdır. Eşitlik $\int e''^2 = 0$ gerektirir, yani $e$ doğrusaldır ve $n + 1 \ge 2$ sıfırı vardır, dolayısıyla $e = 0$.
:::

İnce esnek bir çubuk için $\int s''^2$ eğilme enerjisine yakındır. Bu yüzden doğal spline, çivilerden geçen en az enerjili şekildir. @fig:itp-spline içindeki eğrinin sakin olmasının nedeni budur.

## Hata ve bir karşı örnek

$f \in C^4[a, b]$ için kenetli spline şunu sağlar:
$$ \lVert f - s \rVert_\infty \le \frac{5}{384} h^4 \lVert f^{(4)} \rVert_\infty , \qquad h = \max_i h_i , $$
ve aynısı başka bir sabitle “düğüm değil” spline için de geçerlidir [@deboor2001]. Paketin testleri bu sınırı $[0, \pi]$ üzerinde $\sin$ için kontrol eder. $h^4$ mertebesi kübik Hermite interpolasyonunun mertebesidir, ama spline yalnızca değerlere ihtiyaç duyar.

Bir karşı örnek: parçalı kübik Hermite interpolasyonu $C^1$ sınıfından bir fonksiyon verir, ama bu fonksiyon bir spline olmayabilir. $0, 1, 2$ noktalarında $0, 1, 1$ değerlerini ve $0, 0, 0$ eğimlerini alın. $[0, 1]$ üzerinde kübik $3x^2 - 2x^3$'tür ve $x = 1$ noktasında ikinci türevi $-6$'dır. $[1, 2]$ üzerinde ise $1$ sabitidir ve ikinci türevi $0$'dır. Eğrilik $x = 1$ noktasında sıçrar.

::: pitfall pit:itp-natural-ends
$s''(a) = s''(b) = 0$ doğal koşulu bir tahmindir. $f''(a) \ne 0$ ise doğal spline uçların yakınında $h^2$ mertebesinde, ortada yalnızca $h^4$ mertebesinde hata verir. $f$ pürüzsüzse ve uçlarda düz değilse kenetli ya da “düğüm değil” uç koşullarını kullanın.
:::

::: check chk:itp-splines
1. $(0, 0)$, $(1, 1)$, $(2, 2)$ noktalarından geçen doğal kübik spline'ı bulun.
2. $[0, 1]$ üzerinde $x^3$'e, $[1, 2]$ üzerinde $3x^2 - 3x + 1$'e eşit olan fonksiyon bir kübik spline mıdır? $x = 1$ noktasında $s$, $s'$ ve $s''$ değerlerini kontrol edin.
3. $f''(a) \ne 0$ olan bir kübik $f$'nin doğal spline'ı neden $f$'den farklıdır?
:::
