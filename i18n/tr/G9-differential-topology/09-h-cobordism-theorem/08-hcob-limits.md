---
title: Teoremin sınırları
source: content/G9-differential-topology/09-h-cobordism-theorem/08-hcob-limits.md
source_hash: "90f8b41e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:hcob-h-cobordism sonucunun iki güçlü varsayımı vardır: temel gruplar aşikârdır ve boyut en az $6$'dır. Bunlar olmadan geriye ne kalır? Bu kısım bilinenleri aktarır. Buradaki büyük teoremlerin, vermediğimiz uzun ispatları vardır ve kaynaklar belirtilmiştir.

## h-kobordant olan ve farklı olan iki manifold

[[lens-space|Mercek uzayları]] $L(7, 1)$ ve $L(7, 2)$'nin her ikisinin de temel grubu $\mathbb{Z}/7$'dir (@prop:covr-lens). $2 \equiv 3^2 \bmod 7$ olduğundan homotopi denktirler ve homeomorf değildirler [@milnor1966].

::: theorem thm:hcob-milnor-lens (Milnor) {lean="none: Mathlib has no lens spaces and no cobordism relation"}
Kapalı 7-manifoldlar $L(7, 1) \times S^4$ ve $L(7, 2) \times S^4$ h-kobordanttır ve difeomorf değildir.
:::

Kaynak [@milnor1961b] çalışmasıdır. Demek ki bunların arasındaki $8$ boyutlu bir $W$ h-kobordizmi silindir değildir. Teoremimiz onun hakkında ne söyler? Grubun $7$ elemanı olduğundan $\widetilde{W}$ evrensel örtüsü kompakttır. Boyutu $8$'dir. $V \to W$ içermesi bir homotopi denkliğidir, bu yüzden $\widetilde{W}$'nin $V$ üzerindeki parçası, $V$'nin evrensel örtüsü olan $S^3 \times S^4$'tür. Aynısı $V'$ için de geçerlidir. Dolayısıyla $\widetilde{W}$, temel grupları aşikâr olan bir h-kobordizmdir ve @thm:hcob-h-cobordism gereğince şu geçerlidir:
$$ \widetilde{W} \cong S^3 \times S^4 \times [0, 1] . $$ {#eq:hcob-cover-cylinder}
Demek ki $W$, bir silindirin yedi simetriyle elde edilen bir bölümüdür. Ama @eq:hcob-cover-cylinder ile verilen türden hiçbir difeomorfizma, bu simetrileri $t \in [0, 1]$ yüksekliğini koruyan dönüşümlere çevirmez. Çünkü öyle olsaydı $W$ bir silindir olurdu.

## Engel

*Bu parça ikinci bir okumayı bekleyebilir.* $\pi = \pi_1(W)$ aşikâr olmadığında ispatta ne aksar? $W$, $V$'den $V'$'ne bir h-kobordizm olsun ve bütün kulpları $\widetilde{W}$ evrensel örtüsüne yükseltelim. Her kulbun üzerinde, bir yükseltmenin $g \in \pi$ elemanlarıyla ötelenmişleri bulunur. Böylece $\widetilde{W}$'nin kulp zincir kompleksi, şu *grup halkası* üzerindeki serbest modüllerden oluşur:
$$ \mathbb{Z}[\pi] = \Bigl\{ \sum_g a_g g \ :\ a_g \in \mathbb{Z}, \text{ hemen hemen hepsi } 0 \Bigr\} , $$ {#eq:hcob-group-ring}
ve $W$'nin her kulbu için bir taban elemanı vardır. Matrislerinin elemanları $\mathbb{Z}[\pi]$ içindedir ve $g$'nin katsayısı, yapıştırma küresinin kuşak küresinin $g$ etiketli bir yükseltmesiyle buluştuğu noktaları sayar.

@sec:hcob-whitney kısmındaki akıl yürütmeler her etiket için işler. İşaretleri ters ve $g$'si *aynı* olan iki noktanın arasında, $W$ içinde aşikâr olan bir ilmek vardır, bu yüzden bir Whitney diski vardır. Bir kulp, başka bir kulbun $g$ ile ötelenmişi üzerinden kayabilir. Böylece bir sütunun $\pm g$ katını başka bir sütuna ekleyebiliriz. Bir serbestlik daha, yükseltmenin seçimidir: bu seçim bir sütunu ya da bir satırı $\pm g$ ile çarpar. Sonunda iki indeks kalır ve aralarındaki $D$ matrisi $\mathbb{Z}[\pi]$ üzerinde tersinirdir. Hamlelerimiz onu birim matrise dönüştürür mü?

$\mathbb{Z}$ üzerinde cevap evettir (@lem:hcob-elementary). $\mathbb{Z}[\pi]$ üzerinde cevap hayır olabilir. Engel, bir grubun bir elemanıdır. $\mathbb{Z}[\pi]$ üzerindeki her büyüklükten bütün tersinir matrisleri alın; burada $A$, $\begin{pmatrix} A & 0 \\ 0 & 1 \end{pmatrix}$ ile aynı sayılır. Standart bir kulp çiftinin bir matrise yaptığı budur. *Whitehead grubu* $\operatorname{Wh}(\pi)$, bu grubun, elemanter matrislerin ve $1 \times 1$ türündeki $(\pm g)$ matrislerinin ürettiği alt gruba bölümüdür. Bu grup değişmelidir [@milnor1966]. Kulplarının yalnızca iki komşu indeksi olan bir h-kobordizmin *burulması* $\tau(W, V) \in \operatorname{Wh}(\pi)$, indeksin çift ya da tek oluşuna göre $D$'nin ya da tersinin sınıfıdır.

::: theorem thm:hcob-s-cobordism (Barden, Mazur ve Stallings'in s-kobordizm teoremi) {lean="none: Mathlib has no Whitehead group and no handle decompositions"}
$V$, boyutu en az $5$ olan ve temel grubu $\pi$ olan kapalı bağlantılı bir manifold olsun.

1. $W$, $V$'den $V'$'ne bir h-kobordizm olsun. Her $x \in V$ noktasını $(x, 0)$ noktasına gönderen bir $W \to V \times [0, 1]$ difeomorfizması ancak ve ancak $\tau(W, V) = 0$ ise vardır.
2. $\operatorname{Wh}(\pi)$'nin her elemanı, $V$'den başlayan bir h-kobordizmin burulmasıdır.
:::

İspat için bkz. [@kervaire1965; @milnor1966]. $\pi = 1$ için madde 1 bizim teoremimizdir, çünkü @lem:hcob-elementary gereğince $\operatorname{Wh}(1) = 0$ olur. Şimdi $0$ olmayan bir gruba bakalım.

::: example ex:hcob-unit (Bir işaretle bir elemanın çarpımı olmayan bir tersinir eleman)
$\pi = \mathbb{Z}/5$ ve üreteci $t$ olsun. $\mathbb{Z}[\pi]$ içinde $t^3 = t^{-2}$ olur ve şu geçerlidir:
$$ (t + t^{-1} - 1)(t^2 + t^{-2} - 1) = t^3 + t^{-1} + t + t^{-3} - t - t^{-1} - t^2 - t^{-2} + 1 = 1 . $$ {#eq:hcob-unit}
Demek ki $1 \times 1$ türündeki $u = (t + t^{-1} - 1)$ matrisi tersinirdir. $\operatorname{Wh}(\mathbb{Z}/5)$ içindeki sınıfı $0$ değildir. Bunu görmek için bir matrisin bütün elemanlarında $t$ yerine $\zeta = e^{2\pi i/5}$ koyun ve determinantının mutlak değerini alın. Bu, tersinir matrislerden pozitif gerçek sayılara bir homomorfizma verir. Elemanter matrisler $1$'e gider, $(\pm t^k)$ matrisleri de öyle. Ama $u$, $|2\cos 72^\circ - 1| \approx 0.382$ sayısına gider. @thm:hcob-s-cobordism teoreminin 2 numaralı maddesi gereğince, grubu $\mathbb{Z}/5$ olan her kapalı bağlantılı 5-manifold üzerinde burulması bu olan $6$ boyutlu bir h-kobordizm vardır. Bu h-kobordizm silindir değildir.
:::

## Küçük boyutlar

Şimdi bütün gruplar aşikâr olsun. $W$'nin hangi $n$ boyutu için, uçları basit bağlantılı olan her basit bağlantılı h-kobordizm bir silindirdir?

| $n = \dim W$ | Bir silindire difeomorf mu? | Gerekçe |
| --- | --- | --- |
| $1$ | evet | $W$ bir aralıktır |
| $2$ | böyle bir $W$ yok | boş olmayan her kapalı 1-manifoldda bir çember vardır |
| $3$ | evet | $V \cong S^2$ ve $3$ boyutta Poincaré sanısı [@perelman2002] |
| $4$ | çözülmemiş | $V \cong S^3$ ve her homotopi 4-küresinin $S^4$'e difeomorf olup olmadığına karar veren hakemli bir ispat bilinmiyor (notlara bakın) |
| $5$ | hayır | bir 4-manifold çifti [@donaldson1987] |
| $\geq 6$ | evet | @thm:hcob-h-cobordism |

$n = 3$ için $W$'nin her ucuna bir yuvar yapıştırın. Sonuç kapalı basit bağlantılı bir 3-manifolddur, dolayısıyla $S^3$'tür. Disk teoremi (@thm:tubn-disc) gereğince $S^3$ içindeki iki ayrık diskin tümleyeni, bir difeomorfizma farkıyla, her zaman aynı manifolddur ve $W$ bir silindirdir.

En şaşırtıcı boyut $5$'tir. Kulpların arasındaki düzeylerin boyutu $4$'tür. Bir Whitney diski, $2$ boyutlu bir diskin $4$ boyutlu bir manifolda bir dönüşümüdür. Genel konumda hâlâ yalıtılmış çift noktaları vardır ve @lem:hcob-disc-exists geçerli olmaz. Bu noktalar başka bir yolla yok edilebilir mi?

::: theorem thm:hcob-freedman-donaldson (Freedman, Donaldson) {lean="none: Mathlib has no cobordism relation"}
1. $W$, uçları basit bağlantılı olan $5$ boyutlu basit bağlantılı bir h-kobordizm olsun. O hâlde $W$, $V \times [0, 1]$'e homeomorftur.
2. Öyle kapalı basit bağlantılı pürüzsüz $V$ ve $V'$ 4-manifoldları vardır ki bunlar h-kobordanttır ve difeomorf değildir.
:::

Madde 1, [@freedman1982] çalışmasındadır. Freedman her çift noktaya yeni bir disk koyar, sonra yeni disklerin çift noktalarına diskler koyar ve bu sonsuza kadar böyle sürer. Limit, topoloji açısından bir disktir ama pürüzsüz değildir. Madde 2, [@donaldson1987] çalışmasındadır. Donaldson bir 4-manifold üzerinde bir diferansiyel denklem kullanır ve bu denklemin çözümleri pürüzsüz yapıyı görür. İki madde birlikte, $V$ ve $V'$'nün homeomorf olduğunu ve difeomorf olmadığını söyler. Demek ki $4$ boyutta pürüzsüz manifoldlar ile topolojik manifoldlar, gruplar aşikâr olduğunda bile birbirinden çok uzaktır.

::: pitfall pit:hcob-five (Neyin boyutu?)
Teoremdeki $6$ sayısı kobordizmin boyutudur. $V$ ve $V'$ manifoldlarının boyutu en az $5$'tir. “Teorem $4$ boyutta yanlıştır” gibi bir cümle $V$ hakkındadır ve “$\dim W = 5$ için yanlıştır” ile aynı anlama gelir.
:::

::: check chk:hcob-limits
1. $V$ kapalı ve bağlantılı, $\dim V \geq 5$ olsun ve $\pi_1(V)$, $\operatorname{Wh}(\pi_1(V)) = 0$ olan bir grup olsun. $V$'den başlayan h-kobordizmler hakkında ne biliyorsunuz?
2. Neden $\operatorname{Wh}(1) = 0$ olur?
3. Her homotopi 4-küresinin $S^4$'e difeomorf olduğunu varsayın. Bu durumda $n = 4$ satırındaki cevabın “evet” olduğunu gösterin.
:::
