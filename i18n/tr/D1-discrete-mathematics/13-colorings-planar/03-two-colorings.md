---
title: İki renk ve tek uzunlukta döngüler
source: content/D1-discrete-mathematics/13-colorings-planar/03-two-colorings.md
source_hash: "bef4c0be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hangi çizgeler iki renkle boyanabilir? İki renkle boyanmış bir çizgede bir yol boyunca yürüyün: renkler sırayla değişir: 1, 2, 1, 2 ve böyle sürer. Şimdi bir döngü boyunca yürüyüp başlangıca dönün. Başladığınız renge yalnızca döngünün adım sayısı çiftse dönersiniz. Yalnızca bu gözlem soruyu çözer.

## Döngüler

::: proposition prop:odd-cycle-chromatic (Bir döngünün kromatik sayısı)
$n \ge 3$ olsun. $n$ çift ise $C_n$ döngüsü için $\chi(C_n) = 2$, $n$ tek ise $\chi(C_n) = 3$ olur.
:::

::: proof
Köşeleri döngü boyunca $0, 1, \dots, n - 1$ diye numaralandırın. Böylece ayrıtlar $0 \le i \le n - 2$ için $\{i, i + 1\}$ ve $\{n - 1, 0\}$ olur. Döngünün bir ayrıtı vardır, bu yüzden $\chi(C_n) \ge 2$ olur.

$n$ çift olsun. $i$ çift ise $i$ köşesine 1, $i$ tek ise 2 rengini verin. $\{i, i + 1\}$ ayrıtının uçlarının paritesi farklıdır. $\{n - 1, 0\}$ ayrıtının uçlarının paritesi de farklıdır, çünkü $n - 1$ tektir. Demek ki bu bir 2-boyamadır.

$n$ tek olsun ve $c$ bir 2-boyama olsun. $i$ ve $i + 1$ komşularının renkleri farklıdır, bu yüzden $c(i + 1) = 3 - c(i)$ olur. $i$ üzerinden tümevarımla, çift $i$ için $c(i) = c(0)$ ve tek $i$ için $c(i) = 3 - c(0)$ olur. O zaman $n - 1$ çifttir, yani $c(n - 1) = c(0)$, ama $n - 1$ ile $0$ komşudur. Bu çelişki $\chi(C_n) \ge 3$ olduğunu gösterir. Üç renk yeter: $0, 1, \dots, n - 2$ yolunu sırayla 1 ve 2 ile boyayın, $n - 1$ köşesine 3 rengini verin.
:::

@fig:odd-cycle-colors içindeki resim iki durumu gösteriyor. (b) resminde renkler en üstten başlayarak son köşeye kadar sırayla değişir; son köşenin iki komşusu iki rengi de zaten kullanmıştır.

::: figure fig:odd-cycle-colors {fig=d1-odd-cycle-colors width=0.95}
(a) Sırayla 1 ve 2 renkleriyle boyanmış $C_6$ döngüsü. (b) En üstten saat yönünde 1, 2, 1, 2 ile boyanmış $C_5$ döngüsü: beşinci köşenin her renkten bir komşusu var ve ona verilecek renk kalmıyor. (c) Üç renkle boyanmış $C_5$ döngüsü.
:::

Mathlib ile Lean'de `SimpleGraph.chromaticNumber_cycleGraph_of_odd`, @prop:odd-cycle-chromatic önermesinin tek durumunu verir. @exr:col-lean-cycle bunu kullanmanızı ister.

## İki parçalı çizgeler

Bir çizgenin köşe kümesi, ayrık iki $A$ ve $B$ kümesinin birleşimiyse ve her ayrıtın bir ucu $A$'da, bir ucu $B$'de ise çizgeye iki parçalı denir (@def:bipartite-graph). $A$'yı 1 ile, $B$'yi 2 ile boyamak bir 2-boyama verir. Tersine, bir 2-boyamanın iki renk sınıfı böyle $A$ ve $B$ kümeleridir. Demek ki bir çizge ancak ve ancak iki parçalıysa 2-boyanabilir. Bölüm 10, iki parçalı çizgeleri döngüleriyle karakterize etti; bununla sorumuzun tam cevabını elde ederiz.

::: theorem thm:col-two-colorable (İki renkle boyanabilen çizgeler)
Bir $G$ çizgesi için şunlar denktir:

1. $G$ 2-boyanabilir;
2. $G$ iki parçalıdır;
3. $G$'nin tek uzunlukta bir döngüsü yoktur.
:::

::: proof
1 ile 2'nin denk olduğunu yukarıda gösterdik. 2 ile 3'ün denk olması @thm:bipartite-odd-cycle teoremidir. 1'den 3'e giden yön için doğrudan bir ispat da vardır: $G$'nin tek uzunlukta bir $C$ döngüsü varsa, $G$'nin bir 2-boyaması $C$'ye kısıtlanınca $C$'nin bir 2-boyamasını verirdi; @prop:odd-cycle-chromatic bunu dışlar.
:::

::: lean thm:col-two-colorable
:::

Bölüm 10'daki @thm:bipartite-odd-cycle teoreminin ispatı bir algoritma da verir. Her bağlantılı bileşende bir $s$ köşesi seçin ve ondan genişlik öncelikli arama çalıştırın. Bir köşenin $s$'ye uzaklığı çiftse ona 1, tekse 2 rengini verin. Bir ayrıt aynı renkli iki köşeyi birleştiriyorsa, $s$'ye dönen iki yol ve bu ayrıt tek uzunlukta bir döngü içerir ve çizge 2-boyanamaz. `examples/D1/coloring` içindeki `TwoColor` fonksiyonu bunu yapar. Açgözlü boyamada olduğu gibi, işi $n + m$'nin sabit bir katıdır.

::: example ex:col-bipartite-examples (İki renkli çizgeler)
1. En az iki köşeli her ağacın kromatik sayısı 2'dir, çünkü bir ağacın hiç döngüsü yoktur.
2. Köşeleri $\{0, 1\}$ üzerindeki 3 uzunluklu sekiz kelime olan ve yalnızca bir yerde farklı olan iki kelimeyi bir ayrıtla birleştiren $Q_3$ küp çizgesi iki parçalıdır. Bir kelimeyi, içindeki birlerin sayısının paritesine göre boyayın: bir adım bu sayıyı 1 değiştirir.
3. Petersen çizgesi 5 uzunluğunda bir döngü içerir, bu yüzden iki parçalı değildir. Kromatik sayısı 3'tür; @exr:col-small-graphs alıştırması sizden bir 3-boyama ister.
:::

::: corollary cor:col-three-odd-cycle (Üç renk ve tek uzunlukta döngüler)
$\chi(G) \ge 3$ ise $G$ tek uzunlukta bir döngü içerir.
:::

Demek ki üç ya da daha çok renk isteyen çizgeler, tek uzunlukta döngüsü olanlardır. Tek uzunlukta bir döngü, bunun elle kontrol edebileceğiniz bir sertifikasıdır. Üç renk için bilinen böyle bir sertifika yoktur. Bir çizgenin 3-boyanabilir olup olmadığına karar vermek, Bölüm 16'nın adlandırdığı NP-tam bir problemdir.

::: pitfall pit:col-no-triangle (Üçgenin olmaması iki renk demek değildir)
Üçgen en kısa tek uzunlukta döngüdür ve üçgeni olan bir çizge üç renk ister. Ama üçgeni olmayan bir çizge de üç renk isteyebilir: $C_5$ döngüsünün üçgeni yoktur ve $\chi(C_5) = 3$. Bir çizgenin 2-boyanamaz olduğunu ispatlamak için yalnızca üçgenlere değil, herhangi bir tek uzunlukta döngüye bakın.
:::

::: check chk:col-bipartite
1. $C_{100}$ döngüsü 2-boyanabilir mi? $C_{101}$ döngüsü?
2. Bir çizge, iki köşegeni de çizilmiş bir kare olarak çiziliyor. Kromatik sayısı kaçtır?
3. Uzaklıklarla boyama yöntemini $W_5$ tekerleğinde, $s$ merkez köşe olacak biçimde çalıştırın. Hangi ayrıt $W_5$'in iki parçalı olmadığını gösterir?
:::
