---
title: Yarımlı bir köşe
source: content/C7-combinatorial-optimization/02-polyhedra-duality/01-pldy-opening.md
source_hash: "ff8d3f52"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Köşeleri 1, 2, 3 ve ayrıtları 12, 13, 23 olan çizgeyi alın. Her ayrıtın en çok bir ucunu içeren, olabildiğince büyük bir köşe kümesi istiyoruz. İki köşe her zaman bir ayrıtla birleşiktir, dolayısıyla cevap 1'dir.

Şimdi soruyu sayılarla yazın. $i$ köşesi seçildiyse $x_i = 1$, seçilmediyse $x_i = 0$ olsun. O zaman $x_1 + x_2 + x_3$'ü şu kısıtlarla maksimize ederiz:
$$ x_1 + x_2 \le 1, \qquad x_1 + x_3 \le 1, \qquad x_2 + x_3 \le 1, \qquad x_1, x_2, x_3 \in \{0, 1\} . $$ {#eq:pldy-triangle}

## Gevşetme

Zor olan kısım $x_i \in \{0, 1\}$ koşuludur. Onun yerine $x_i \ge 0$ koyarız ve bir gevşetme (@def:gopt-relaxation) olan bir doğrusal program elde ederiz. Öbür kısıtlar, başka bir iş gerekmeden $x_i \le 1$ verir. En büyük değeri nedir? $x = (1/2, 1/2, 1/2)$ noktasını deneyin. Üç ayrıt kısıtı da sağlanır ve toplam $3/2$'dir.

Hiçbir nokta daha iyi değildir. Üç ayrıt kısıtını toplayın: $2x_1 + 2x_2 + 2x_3 \le 3$, dolayısıyla $x_1 + x_2 + x_3 \le 3/2$. Bu satır bir ispattır ve onu üç kısıtın $1/2, 1/2, 1/2$ çarpanlarıyla bulduk. Bunlar dual programın bir çözümüdür:
$$ \text{minimize edin: } y_{12} + y_{13} + y_{23} \quad \text{kısıtlar:} \quad y_{12} + y_{13} \ge 1, \quad y_{12} + y_{23} \ge 1, \quad y_{13} + y_{23} \ge 1, \quad y \ge 0 . $$
Birinci kısıt, $x_1$'in toplamdaki katsayısının en az 1 olduğunu söyler ve böyle devam eder.

Demek ki programın cevabı $3/2$'dir, gerçek cevap ise 1'dir. Program, problem için bir üst sınır verir, onun değerini vermez.

## Köşeler

$Q$, $x \ge 0$'ı ve üç ayrıt kısıtını sağlayan $x \in \mathbb{R}^3$ noktalarının kümesi olsun. @prop:cvxs-extreme-active gereğince $Q$'nun bir noktası ancak ve ancak orada üç bağımsız kısıt eşitlikle sağlanıyorsa bir köşedir. Altı kısıt vardır, dolayısıyla üç kısıtı seçmenin 20 yolu vardır. Bunlar şu beş köşeyi verir:
$$ (0, 0, 0), \quad (1, 0, 0), \quad (0, 1, 0), \quad (0, 0, 1), \quad (1/2, 1/2, 1/2) . $$
İlk dördü problemin izin verdiği kümelerdir: boş küme ve üç tek köşeli küme. Beşincisi bir küme değildir. Üç ayrıt kısıtının eşitlikli hâllerinin çözümüdür ve @fig:pldy-opening içindeki orta resimdedir.

## Onarım

Dört kümenin hepsinin sağladığı, yarımlı köşenin ise sağlamadığı bir eşitsizlik arıyoruz. Problemin izin verdiği bir kümede en çok bir köşe vardır. Demek ki $x_1 + x_2 + x_3 \le 1$ bunların hepsi için geçerlidir ve $(1/2, 1/2, 1/2)$'de bozulur. Onu ekleyin. $x \ge 0$ olduğundan ayrıt kısıtları ondan çıkar. Demek ki yeni politop şudur:
$$ \{ x \in \mathbb{R}^3 : x \ge 0, \ x_1 + x_2 + x_3 \le 1 \} . $$
Dört kısıtı ve dört köşesi vardır: $(0, 0, 0)$, $(1, 0, 0)$, $(0, 1, 0)$ ve $(0, 0, 1)$. $x_1 + x_2 + x_3$'ün en büyük değeri 1'dir ve dual ispat tek satırdır: yeni eşitsizliği 1 çarpanıyla kullanın.

Yeni eşitsizlik, doğrusal cebir anlamında öbürlerinin bir sonucu değildir, çünkü $(1/2, 1/2, 1/2)$ öbürlerinin hepsini sağlar. $x$'in bir *tam sayı* noktası olduğunu kullandık. Bunu görmenin bir yolu şudur: $2x_1 + 2x_2 + 2x_3 \le 3$'ten $x_1 + x_2 + x_3 \le 3/2$'yi elde ederiz ve en çok $3/2$ olan bir tam sayı en çok 1'dir.

::: example ex:pldy-weights (Aynı politoplar, ağırlıklarla)
Köşelerin ağırlıkları 4, 3, 2 olsun. İzin verilen en ağır küme, ağırlığı 4 olan $\{1\}$'dir. $Q$ üzerinde $4x_1 + 3x_2 + 2x_3$ fonksiyonu ilk dört köşede $0, 4, 3, 2$, beşincide $9/2$ değerini alır. Demek ki gevşetme yine yanlıştır. 5, 2, 1 ağırlıkları için beşinci değer 4'tür ve gevşetme doğru cevap olan 5'i verir. Ama bir yöntem bütün ağırlıklar için işe yaramalıdır.
:::

## Bölümün soruları

Üçgen için bir eşitsizlik tahmin ettik ve bütün köşelere baktık. 100 köşeli bir çizge için politopun köşelerini kimse listeleyemez. Bu yüzden bütün problem aileleri için cevaplara ihtiyacımız vardır.

1. Bir problem hangi eşitsizlikleri gerektirir? Kısım 2.5, tam boyutlu bir politopun en küçük tek bir listesi olduğunu gösterir ve listenin üyelerinin nasıl tanınacağını söyler.
2. Bir listenin tam olduğunu nasıl ispatlayabiliriz? Kısım 2.6, optimal *değerlere* bakmanın yeterli olduğunu gösterir: bütün tam sayı ağırlıklar için bunlar tam sayıysa bütün köşeler tam sayı noktalarıdır.
3. Liste uzunsa ne olur? Bazı problemlerde en küçük listenin üye sayısı, herhangi bir bilgisayarın saklayabileceğinden fazladır. Kısım 2.8 ve 2.9, yalnızca ihlal edilen bir üye bulmanın hızlı bir yoluna ihtiyacımız olduğunu gösterir.

::: check chk:pldy-opening
1. Onarılmış politop üzerinde iki farklı kümenin optimal olduğu $w_1, w_2, w_3 > 0$ ağırlıkları bulun.
2. $Q$'nun hangi kısıtları $(1, 0, 0)$'da eşitlikle sağlanır? Aralarında üç bağımsız kısıt var mıdır?
3. 4 köşeli tam çizgede de en çok bir köşe seçilebilir. $x \ge 0$ ve bütün $i \ne j$ için $x_i + x_j \le 1$ kısıtlarıyla $x_1 + x_2 + x_3 + x_4$'ün en büyük değeri nedir?
:::
