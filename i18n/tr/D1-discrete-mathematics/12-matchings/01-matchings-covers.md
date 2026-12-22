---
title: Eşlemeler ve köşe örtüleri
source: content/D1-discrete-mathematics/12-matchings/01-matchings-covers.md
source_hash: "0907d946"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Eşlemeler

::: definition def:matching (Eşleme)
Bir $G$ çizgesinde **eşleme** (matching), $G$'nin ayrıtlarından oluşan ve hiçbir iki ayrıtının ortak ucu olmayan bir $M$ kümesidir. Bir köşe, $M$'nin bir ayrıtının ucuysa $M$ tarafından [örtülür]{.idx}, değilse [serbesttir]{.idx}.
:::

::: lean def:matching
:::

Ayrıt sayısı en büyük olan eşleme bir [en büyük eşleme]{.idx}dir ve büyüklüğü $\nu(G)$ ile yazılır. Bir eşlemeye $G$'nin hiçbir ayrıtı eklenemiyorsa o eşleme [maksimal]{.idx}dir. Her en büyük eşleme maksimaldir, ama karşıtı doğru değildir: $(a, b, c, d)$ yolunda $\{bc\}$ eşlemesi maksimaldir, $\{ab, cd\}$ ise daha büyüktür.

@fig:matching içindeki resimde taraflar $X = \{x_1, \dots, x_5\}$ ve $Y = \{y_1, \dots, y_5\}$'dir ve komşuluklar şöyledir:
$$ N(x_1) = \{y_1, y_2\}, \quad N(x_2) = \{y_1, y_3\}, \quad N(x_3) = \{y_2, y_4, y_5\}, \quad N(x_4) = \{y_1\}, \quad N(x_5) = \{y_1, y_3\} . $$
$\{x_1 y_2, x_2 y_3, x_3 y_4, x_4 y_1\}$ eşlemesinin 4 ayrıtı vardır. Hiçbir eşlemenin neden 5 ayrıtı olmadığını yakında göreceğiz.

::: definition def:perfect-matching (Mükemmel eşleme)
Bir $G$ çizgesinde bir $M$ eşlemesi, $G$'nin her köşesini örtüyorsa **mükemmel eşleme** (perfect matching) olur.
:::

::: lean def:perfect-matching
:::

$n$ köşeli bir çizgenin mükemmel eşlemesinin $n/2$ ayrıtı vardır, bu yüzden $n$ çift olmalıdır. Tarafları $X$ ve $Y$ olan bir iki parçalı çizgede çoğu zaman daha azını isteriz: $X$'i örten bir eşleme. Bu eşlemenin $\lvert X \rvert$ ayrıtı vardır ve $\lvert X \rvert = \lvert Y \rvert$ olduğunda mükemmeldir.

::: example ex:match-count-perfect (Mükemmel eşlemeleri saymak)
$K_{n,n}$ tam iki parçalı çizgesinin $n!$ mükemmel eşlemesi vardır: $x_1$'in eşi $n$ yolla, sonra $x_2$'nin eşi $n - 1$ yolla seçilebilir ve böyle devam eder. $K_{n,n}$'nin bir mükemmel eşlemesi, $X$'ten $Y$'ye bir birebir örten fonksiyonla aynı şeydir. $K_{2n}$ tam çizgesinin
$$ (2n - 1)(2n - 3) \cdots 3 \cdot 1 = \frac{(2n)!}{2^n \, n!} $$
mükemmel eşlemesi vardır: en küçük köşenin eşi için $2n - 1$ seçenek vardır ve geri kalanı $K_{2n-2}$'nin bir mükemmel eşlemesidir. $K_4$ için 3 tane vardır; bunlar dört kişiyi iki çifte ayırmanın üç yoludur.
:::

## Köşe örtüleri

Bir eşlemenin en büyük olduğunu göstermek için bütün eşlemelerin listesi çok uzundur. Başka bir nesne kısa bir ispat verir.

::: definition def:vertex-cover (Köşe örtüsü)
Bir $G$ çizgesinin **köşe örtüsü** (vertex cover), $G$'nin köşelerinden oluşan ve $G$'nin her ayrıtının en az bir ucu içinde olan bir $C$ kümesidir.
:::

::: lean def:vertex-cover
:::

Bir köşe örtüsünün büyüklüğünün en küçük değeri $\beta(G)$ ile yazılır. Bütün köşelerin kümesi bir köşe örtüsüdür, bir köşe hariç bütün köşelerin kümesi de öyledir. @fig:matching içindeki resimde $\{x_1, x_3, y_1, y_3\}$ kümesi bir köşe örtüsüdür: $x_1$ ve $x_3$ köşelerindeki ayrıtların bir ucu bu kümededir, $x_2$, $x_4$ ve $x_5$ köşelerinin her birinin bütün komşuları $y_1$ ve $y_3$ arasındadır.

::: proposition prop:match-weak-duality (Eşlemeler örtülerden büyük değildir)
$M$, bir $G$ çizgesinin bir eşlemesi ve $C$ de bir köşe örtüsü olsun. O zaman $\lvert M \rvert \le \lvert C \rvert$. Dolayısıyla $\nu(G) \le \beta(G)$.
:::

::: proof
$M$'nin her ayrıtının bir ucu $C$ içindedir. $M$'nin her ayrıtı için böyle bir uç seçin. $M$'nin iki ayrıtının ortak ucu yoktur, bu yüzden seçilen köşeler birbirinden farklıdır. Demek ki $C$'nin en az $\lvert M \rvert$ elemanı vardır.
:::

::: lean prop:match-weak-duality
:::

Bu önerme bir sertifika verir. Bir $M$ eşlemesi ile bir $C$ köşe örtüsü aynı büyüklükteyse, hiçbir eşleme $M$'den büyük değildir ve hiçbir örtü $C$'den küçük değildir. @fig:matching içindeki resimde büyüklüğü 4 olan eşleme ile büyüklüğü 4 olan örtü birbirinin en iyi olduğunu ispatlar, yani $\nu(G) = \beta(G) = 4$ olur ve hiçbir eşleme $X$'in tamamını örtmez.

Başka çizgelerde bu iki sayı farklı olabilir. $C_5$ döngü çizgesinde bir eşlemenin en çok 2 ayrıtı vardır, çünkü 3 ayrıt için 6 uç gerekir. Bir köşe örtüsü için 3 köşe gerekir, çünkü 2 köşe 5 ayrıttan en çok 4'üne değebilir. Böylece $\nu(C_5) = 2 < 3 = \beta(C_5)$. $K_n$ tam çizgesinde $\nu(K_n) = \lfloor n/2 \rfloor$ ama $\beta(K_n) = n - 1$'dir: iki köşe bir $C$ kümesinin dışındaysa aralarındaki ayrıt örtülmez. @sec:konig-theorem, bu farkın bir iki parçalı çizgede hiçbir zaman oluşmadığını ispatlar.

::: pitfall pit:match-greedy (Maksimal bir eşleme en büyük olmak zorunda değildir)
“İki ucu da serbest olan herhangi bir ayrıtı, böyle ayrıt kalmayana kadar alın” açgözlü kuralı maksimal bir eşleme verir ama her zaman en büyüğünü vermez. @fig:matching içindeki resimde $x_1 y_1$, $x_2 y_3$, $x_3 y_2$ açgözlü seçimi 3 ayrıtla durur: $x_4$ ve $x_5$ köşelerinin bütün komşuları örtülmüştür. @exr:match-greedy-half, maksimal bir eşlemenin büyüklüğünün en büyük eşlemenin büyüklüğünün en az yarısı olduğunu gösterir; @sec:augmenting-paths ise onun nasıl iyileştirileceğini gösterir.
:::

::: check chk:match-basics
1. $P_5$ yol çizgesi ile $C_6$ döngü çizgesi için $\nu$ ve $\beta$ değerlerini bulun.
2. $K_{3,3}$ ve $K_6$'nın kaç mükemmel eşlemesi vardır?
3. Yıldız çizgesi için $\nu(K_{1,n}) = \beta(K_{1,n}) = 1$ olduğunu gösterin. $K_3$ üçgeni için $\nu$ ve $\beta$ değerlerini bulun.
:::
