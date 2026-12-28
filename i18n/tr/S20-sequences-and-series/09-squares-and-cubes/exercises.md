---
title: Alıştırmalar
source: content/S20-sequences-and-series/09-squares-and-cubes/exercises.md
source_hash: "28e7afd0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sqc-compute {level=1}
Hesaplayın: (a) $1^2 + 2^2 + \dots + 15^2$, (b) $1^3 + 2^3 + \dots + 15^3$, (c) $21^2 + 22^2 + \dots + 30^2$.
:::

::: exercise exr:sqc-oranges {level=1}
Minh, portakallardan 12 katlı bir kare piramit kuruyor. (a) Kaç portakala ihtiyacı var? (b) En alttaki beş katta kaç portakal var?
:::

::: exercise exr:sqc-rules {level=1}
Bu bölümdeki toplam kurallarını ve formülleri kullanın. Hesaplayın: (a) $\sum_{k=1}^{20} (k^2 - k)$, (b) $\sum_{k=1}^{10} (2k + 1)^2$, (c) $\sum_{k=1}^{6} (k^3 - 6k)$.
:::

::: exercise exr:sqc-find-n {level=1}
(a) Toplardan yapılmış bir kare piramitte 506 top var. Piramit kaç katlıdır? (b) Hangi $n$ için $1^3 + 2^3 + \dots + n^3 = 2025$ olur?
:::

::: exercise exr:sqc-row-six {level=1}
(a) @fig:sqc-nicomachus içindeki 6. satırı yazın ve toplamının $6^3$ olduğunu kontrol edin. (b) 99 tek sayısı hangi satırdadır?
:::

::: exercise exr:sqc-tetra-count {level=1}
Kenji, konserve kutularını 8 katlı bir üçgen yığın biçiminde diziyor. (a) En alt katta kaç kutu var? (b) Yığında kaç kutu var? (c) 220 kutuluk bir üçgen yığın kaç katlıdır?
:::

::: exercise exr:sqc-even-squares {level=2}
$2^2 + 4^2 + 6^2 + \dots + (2n)^2$ için bir formül bulun ve $n = 3$ için kontrol edin.
:::

::: exercise exr:sqc-odd-induction {level=2}
Her $n \ge 1$ için $1^2 + 3^2 + \dots + (2n - 1)^2 = \frac{n(2n - 1)(2n + 1)}{3}$ olduğunu tümevarımla ispatlayın.
:::

::: exercise exr:sqc-rect-pile {level=2}
Bir kutu yığınında her kat bir dikdörtgendir. En üst kat $1 \times 2$ kutu, sonraki kat $2 \times 3$ kutu ve böyle devam eder. $k$. kat $k \times (k + 1)$ kutudur. (a) $n$ katlı bir yığında kaç kutu vardır? (b) En alt katı $5 \times 6$ olan bir yığında kaç kutu vardır?
:::

::: exercise exr:sqc-chessboard {level=2}
$n \times n$ birim kareden oluşan bir tahtada her boyuttan toplam kaç kare bulabilirsiniz? Önce kenarı $k$ olan kareleri sayın. $8 \times 8$ boyutlarındaki bir satranç tahtasında kaç kare vardır?
:::

::: exercise exr:sqc-odd-cubes {level=2}
$1^3 + 3^3 + 5^3 + \dots + (2n - 1)^3 = n^2(2n^2 - 1)$ olduğunu ispatlayın. $(2n)^3$'e kadar bütün küplerin toplamını kullanın ve çift küpleri çıkarın.
:::

::: exercise exr:sqc-reverse-product {level=2}
$1 \cdot n + 2 \cdot (n - 1) + 3 \cdot (n - 2) + \dots + n \cdot 1 = \mathrm{Te}_n$ olduğunu gösterin. $n = 4$ için kontrol edin.
:::

::: exercise exr:sqc-cubes-fold {level=2}
$(k + 1)^4 - k^4 = 4k^3 + 6k^2 + 4k + 1$ eşitliğini ve @sec:sqc-telescoping kısmındaki gibi bir teleskopik toplamı kullanarak $1^3 + 2^3 + \dots + n^3$ için bir formül bulun. Bulduğunuzu @thm:sqc-cubes ile karşılaştırın.
:::

::: exercise exr:sqc-cube-bounds {level=2}
Her $n \ge 1$ için $\frac{n^4}{4} < 1^3 + 2^3 + \dots + n^3 < \frac{(n + 1)^4}{4}$ olduğunu ispatlayın.
:::

::: exercise exr:sqc-three-neighbours {level=2}
$1 \cdot 2 \cdot 3 + 2 \cdot 3 \cdot 4 + \dots + n(n + 1)(n + 2) = \frac{n(n + 1)(n + 2)(n + 3)}{4}$ olduğunu ispatlayın. Önce terimi açın.
:::

::: exercise exr:sqc-fourth {level=3}
$(k + 1)^5 - k^5$ ifadesini ve @sec:sqc-telescoping kısmındaki yöntemi kullanarak $\sum_{k=1}^{n} k^4 = \frac{n(n + 1)(2n + 1)(3n^2 + 3n - 1)}{30}$ olduğunu ispatlayın.
:::

::: exercise exr:sqc-rectangles {level=3}
$n \times n$ birim kareden oluşan bir ızgara, $n + 1$ yatay ve $n + 1$ düşey doğruyla çizilmiştir. Izgarada her boyuttan kaç dikdörtgen vardır? Cevabın $1^3 + 2^3 + \dots + n^3$ olduğunu gösterin.
:::

::: exercise exr:sqc-spread {level=3}
$m = \frac{n + 1}{2}$, $1, 2, \dots, n$ sayılarının aritmetik ortalaması olsun. $\sum_{k=1}^{n} (k - m)^2 = \frac{(n - 1)n(n + 1)}{12}$ olduğunu ispatlayın.
:::

## Konuşalım

1. Bu bölüm $\sum k^2$ formülüne ulaşmak için dört yol verdi: bir oran tablosu, tümevarım, üç üçgen ve bir teleskopik toplam. Formülü bir arkadaşınıza anlatmak için hangi yolu kullanırdınız? $\sum k^5$ toplamını bulmak için hangi yolu kullanırdınız?
2. $n$ büyük olduğunda $P_n$ neden $\frac{n^3}{3}$'e yakındır? Toplardan yapılmış bir piramidin ve içi dolu bir piramidin resmini kullanın.
3. İlk $n$ küpün toplamı her $n$ için bir karedir, ama ilk $n$ karenin toplamı yalnızca $n = 1$ ve $n = 24$ için bir karedir. Bu sizi şaşırtıyor mu?
