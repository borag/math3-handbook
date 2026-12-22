---
title: "Bir ispattan bir algoritmaya"
source: content/D4-probabilistic-method/11-derandomization/01-drnd-opening.md
source_hash: "a687d9e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, @prop:large-cut önermesinin birinci moment ispatını bir algoritmaya dönüştürür.

## Rastgele kesim

$G$, köşeleri $v_1, \dots, v_n$ olan ve $m$ ayrıtı olan bir çizge olsun. Her köşeyi, birbirinden bağımsız olarak, hilesiz bir parayla 0 tarafına ya da 1 tarafına koyun. $X$, uçları farklı taraflarda olan ayrıtların sayısı, yani kesimin büyüklüğü olsun. Bir ayrıt $1/2$ olasılıkla kesilir; dolayısıyla beklenen değerin doğrusallığı gereğince (@thm:linearity-expectation-finite)
$$ \mathbb{E} X = \frac{m}{2} . $$ {#eq:drnd-cut-mean-zero}
Demek ki en az $m/2$ ayrıtlı bir kesim vardır (@prop:dp-first-moment). İspat bunun hangisi olduğunu söylemez ve $2^n$ kesimin hepsinde arama yapmak üstel süre alır.

## Bir köşeyi sabitleme

$s(v)$, $v$'nin tarafı olsun. $\mathbb{E} X$'i tanımlayan toplamı $v_1$'in tarafına göre ayırın. Her tarafın olasılığı $1/2$'dir, dolayısıyla
$$ \mathbb{E} X = \tfrac12 \, \mathbb{E}[X \mid s(v_1) = 0] + \tfrac12 \, \mathbb{E}[X \mid s(v_1) = 1] . $$
Demek ki iki taraftan biri için koşullu beklenen değer en az $m/2$'dir. $v_1$'i o tarafta sabitler ve $v_1$ üzerindeki koşulu koruyarak $v_2$ ile devam ederiz. Koşullu beklenen değer hiçbir adımda azalmaz. $n$ adımdan sonra bu değer kesimin büyüklüğüdür, dolayısıyla kesimin en az $m/2$ ayrıtı vardır.

Koşullu beklenen değerler burada kolaydır. $v_1, \dots, v_j$'nin taraflarını sabitleyin. İki ucu da bunların arasında olan bir ayrıt ya kesilmiştir ya da kesilmemiştir. Öteki her ayrıt hâlâ $1/2$ olasılıkla kesilir. $c_j$, yerleştirilmiş köşeler arasındaki kesilmiş ayrıtların sayısı, $e_j$ ise iki ucu da yerleştirilmiş ayrıtların sayısı olsun. O zaman
$$ \mathbb{E}[X \mid s(v_1), \dots, s(v_j)] = c_j + \frac{m - e_j}{2} . $$ {#eq:drnd-cut-mean}

## Kural

Şimdi $v_{j+1}$'i yerleştirin. Yerleştirilmiş komşularının $a$ tanesi 0 tarafında, $b$ tanesi 1 tarafında olsun. Köşe, 1 tarafında $a$, 0 tarafında $b$ kesilmiş ayrıt ekler; her iki durumda da $e_j$, $a + b$ artar. Dolayısıyla @eq:drnd-cut-mean gereğince koşullu beklenen değer $\pm (a - b)/2$ değişir. Daha iyi taraf, yerleştirilmiş komşuların çoğunluğunun karşısındaki taraftır ve beklenen değeri $\lvert a - b \rvert / 2$ artırır.

Böylece yöntem, içinde hiç olasılık olmayan açgözlü bir kural verir: her köşeyi, yerleştirilmiş komşularının çoğunun karşısındaki tarafa koyun. Olasılık ispattadır, algoritmada değildir. @exr:dp-cut-greedy alıştırmasındaki yerel aramadan farklı olarak bu kural her köşeye bir kez bakar.

::: example ex:drnd-petersen (Petersen çizgesi)
Petersen çizgesinin dış döngüsünü $0, 1, 2, 3, 4$ diye etiketleyin ve $i$'yi $i + 5$ iç köşesine birleştirin; iç köşeler $5, 7, 9, 6, 8$ döngüsünü oluşturur. Eşitlik durumunda köşe 0 tarafına gider. 0 köşesi 0 tarafına gider ve beklenen değer $7.5$'te kalır. 1 köşesi 0 köşesini 0 tarafında görür, bu yüzden 1 tarafına gider ve beklenen değer 8'e çıkar. Sonra 2 ve 3 dönüşümlü olarak yerleşir ve beklenen değerler $8.5$ ve 9 olur. 4 köşesi 3'ü 1 tarafında, 0'ı 0 tarafında görür; bu bir eşitliktir, bu yüzden 0 tarafına gider ve beklenen değer 9'da kalır. Ardından iç köşeler gelir ve 9 köşesi üç komşusu 4, 6 ve 7'yi 0 tarafında görür. 1 tarafına gider ve $3/2$ ekler. @fig:drnd-opening, $7.5, 7.5, 8, 8.5, 9, 9, 9.5, 10, 10, 10.5, 12$ beklenen değerlerini gösteriyor. Kesimin 12 ayrıtı vardır; bu, bu çizge için olanaklı en büyük sayıdır.
:::

Petersen çizgesinde kural, şans eseri bir en iyi kesim bulur. Kural $m/2$'yi güvence altına alır, daha fazlasını değil: bazı çizgelerde, bütün ayrıtları içeren bir kesim varken $m/2$ yakınında biter (@exr:drnd-greedy-bad).

## En büyük kesim problemi

**En büyük kesim problemi** (maximum cut problem), verilen bir çizgede en çok ayrıtı olan bir kesim ister. R. Karp, ayrıt ağırlıklı biçimin NP-tam olduğunu 1972'de ispatladı [@karp1972]. M. Garey, D. Johnson ve L. Stockmeyer aynısını “$G$'nin en az $c$ ayrıtlı bir kesimi var mıdır?” sorusu için ispatladı [@garey1976]. En büyük kesimin en çok $m$ ayrıtı vardır, dolayısıyla kural en büyük büyüklüğün en az yarısını verir: bu, oranı $1/2$ olan bir yaklaşım algoritmasıdır.

Bu fikir, rastgele seçimleri bağımsız olan ve koşullu beklenen değerleri hesaplanabilen her birinci moment ispatı için işler. @sec:drnd-conditional yöntemi bu biçimde ifade eder.

::: check chk:drnd-opening
1. $v_1 v_2$, $v_2 v_3$ ve $v_3 v_4$ ayrıtlarından oluşan yol için, $v_1$ ve $v_2$ aynı tarafa yerleştirildikten sonraki koşullu beklenen değeri @eq:drnd-cut-mean ile hesaplayın.
2. Kuralı $K_3$ üçgeni üzerinde çalıştırın. Kural kaç ayrıt keser ve bu en iyisi midir?
3. Son adımdan sonra koşullu beklenen değer neden kesimin büyüklüğüne eşittir?
:::
