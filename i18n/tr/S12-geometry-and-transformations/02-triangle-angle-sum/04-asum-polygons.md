---
title: Çokgenin açıları
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/04-asum-polygons.md
source_hash: "27372dec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S7'de bir köşegen dört kenarlı bir şekli iki üçgene ayırmıştı. Bu yüzden açılarının toplamı $360^\circ$ ediyordu (@prop:prot-four-sides). Bu kısımda aynı işi kenar sayısı herhangi bir sayı olan bir çokgen için yapacağız.

## İç açılar ve dışbükey çokgenler

::: definition def:asum-interior (Çokgenin iç açısı)
Bir çokgenin bir köşedeki **iç açı**sı, o köşedeki iki kenar arasında kalan ve çokgenin içinde bulunan açıdır. Bir çokgenin iç açılarının toplamına **çokgenin iç açıları toplamı** denir.
:::

İç açılarının her biri $180^\circ$'den küçük olan çokgene dışbükey denir. S7'de dışbükey bir çokgenin hiçbir köşesinin içe doğru bakmadığını söylemiştik. Dışbükey bir çokgende her köşegen çokgenin içinde kalır. Bu kısımda, son başlığa kadar bütün çokgenler dışbükeydir.

## Üçgenlere ayırmak

@fig:asum-diagonals bir dörtgeni, bir beşgeni ve bir altıgeni gösteriyor. Her birinde bir köşeden çıkan bütün köşegenleri çiziyoruz.

::: figure fig:asum-diagonals {fig=s12-asum-diagonals width=0.95}
Bir köşeden çıkan köşegenler, 4, 5 ya da 6 kenarlı bir çokgeni 2, 3 ya da 4 üçgene ayırır.
:::

$n$ kenarlı bir çokgenin $n$ köşesi vardır. $A_1$ köşesinden, $A_1$'in kendisine ve iki komşusu $A_2$ ile $A_n$'ye köşegen çizilmez. Bu yüzden $A_1$'den $n - 3$ köşegen çıkar. Bu köşegenler çokgeni $n - 2$ üçgene ayırır.

::: theorem thm:asum-polygon-sum (Çokgenin iç açıları toplamı)
$n$ kenarlı dışbükey bir çokgenin iç açılarının toplamı şudur:
$$(n - 2) \times 180^\circ.$$
:::

::: proof
Çokgen $A_1 A_2 \ldots A_n$ olsun. $A_1$'den $A_3$'e, $A_4$'e ve böyle devam ederek $A_{n-1}$'e köşegenler çizin. Bu köşegenler çokgeni $A_1 A_2 A_3$, $A_1 A_3 A_4$ üçgenlerinden $A_1 A_{n-1} A_n$ üçgenine kadar $n - 2$ üçgene ayırır.

Bir üçgenin her açısı, çokgenin bir iç açısıdır ya da bir iç açının bir parçasıdır. $A_1$'de bütün üçgenlerin açıları yan yana durur ve $A_1$'deki iç açıyı doldurur. Diğer her köşede bir ya da iki üçgenin açıları iç açıyı doldurur. Böylece $n - 2$ üçgenin açıları birlikte, hiçbir şey artmadan çokgenin iç açılarını oluşturur. @thm:asum-triangle-sum gereğince her üçgen $180^\circ$ verir. Toplam $(n - 2) \times 180^\circ$ olur.
:::

| Kenar sayısı $n$ | Üçgen sayısı $n - 2$ | İç açıların toplamı | Düzgünse her açı |
| --- | --- | --- | --- |
| 3 | 1 | $180^\circ$ | $60^\circ$ |
| 4 | 2 | $360^\circ$ | $90^\circ$ |
| 5 | 3 | $540^\circ$ | $108^\circ$ |
| 6 | 4 | $720^\circ$ | $120^\circ$ |
| 8 | 6 | $1080^\circ$ | $135^\circ$ |
| 10 | 8 | $1440^\circ$ | $144^\circ$ |
| 12 | 10 | $1800^\circ$ | $150^\circ$ |

## Düzgün çokgenler

[[regular-polygon|Düzgün çokgen]]in kenarları eşit, açıları da eşittir. @fig:asum-regular içindeki gibi, $n$ eşit açı iç açıların toplamını paylaşır.

::: corollary cor:asum-regular-angle (Düzgün çokgenin her açısı)
$n$ kenarlı düzgün bir çokgenin her iç açısı şudur:
$$\frac{(n - 2) \times 180^\circ}{n}.$$
:::

::: figure fig:asum-regular {fig=s12-asum-regular width=0.95}
Düzgün bir beşgen, altıgen ve sekizgen. Her iç açı sırasıyla $540^\circ \div 5 = 108^\circ$, $720^\circ \div 6 = 120^\circ$ ve $1080^\circ \div 8 = 135^\circ$ olur.
:::

::: example ex:asum-which-polygon (Açıdan çokgene)
(a) Düzgün bir çokgenin her iç açısı $140^\circ$'dir. Kaç kenarı var?

$n$ açının toplamı $140n$ derecedir ve aynı zamanda $(n - 2) \times 180$ derecedir. Buna göre $180n - 360 = 140n$ olur. Sonra $40n = 360$ ve $n = 9$ bulunur. Bu, 9 kenarlı düzgün bir çokgendir.

(b) İç açıları $100^\circ$ olan düzgün bir çokgen var mı?

Aynı denklem $180n - 360 = 100n$ verir, yani $80n = 360$ ve $n = 4.5$ olur. Bir çokgenin kenar sayısı bir doğal sayıdır. Bu yüzden hiçbir düzgün çokgenin açıları $100^\circ$ değildir.
:::

::: pitfall pit:asum-n-triangles (Çok fazla üçgen)
Eren, altıgenin 6 köşesi olduğunu, bu yüzden 6 üçgene ayrıldığını söylüyor. O zaman açılarının toplamı $6 \times 180^\circ = 1080^\circ$ olurmuş. Bu yanlıştır. Bir köşeden çıkan köşegenler yalnızca $6 - 2 = 4$ üçgen yapar, çünkü köşenin kendisine ve iki komşusuna köşegen gitmez. İçerideki bir noktadan keserseniz gerçekten 6 üçgen elde edersiniz. Ama bu noktanın çevresindeki açıların toplamı $360^\circ$ eder ve bunlar altıgenin açıları değildir. İki yol da $720^\circ$ verir.
:::

## İçe doğru bakan bir köşe

İçe doğru bakan bir köşesi olan çokgen dışbükey değildir. Bu köşedeki iç açısı $180^\circ$'den büyüktür. @fig:asum-dart böyle bir dörtgeni, bir ok ucunu gösteriyor. $C$ köşesinde $230^\circ$'lik bir iç açı var. $A$'dan $C$'ye giden köşegen ok ucunun içinde kalır ve onu iki üçgene ayırır. Bu yüzden açılarının toplamı yine $360^\circ$ olur: $40^\circ + 45^\circ + 230^\circ + 45^\circ = 360^\circ$.

::: figure fig:asum-dart {fig=s12-asum-dart width=0.4}
Bir ok ucu: içe doğru bakan bir köşesi olan bir dörtgen. $AC$ köşegeni onu iki üçgene ayırır, bu yüzden açılarının toplamı yine $360^\circ$ olur.
:::

$(n - 2) \times 180^\circ$ formülü, dışbükey olsun olmasın, gerçekte her çokgen için geçerlidir. Ama her çokgen için ispat daha fazla özen ister, çünkü bir köşegen dışarıdan geçebilir. Bu kitapta ispatı vermiyoruz.

::: check chk:asum-polygons
1. 7 kenarlı bir çokgenin iç açıları toplamını bulun.
2. Bir beşgenin dört açısı $100^\circ$, $110^\circ$, $95^\circ$ ve $125^\circ$'dir. Beşinci açıyı bulun.
3. 15 kenarlı düzgün bir çokgenin her iç açısını bulun.
4. İç açıları $165^\circ$ olan düzgün bir çokgen var mı? Varsa kaç kenarı vardır?
:::
