---
title: Bölüntüler
source: content/F1-proofs/06-relations/04-partitions.md
source_hash: "8907bd1e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir öğretmen, bir proje için sınıftaki öğrencileri gruplara ayırıyor. Her öğrenci bir grupta, hiçbir öğrenci iki grupta değil ve hiçbir grup boş değil. Sonuç, sınıfın bir bölüntüsüdür. Bu kısım, bölüntülerle denklik bağıntılarının aynı şeyi anlatmanın iki yolu olduğunu gösterir.

## Tanım

::: definition def:partition (Bölüntü)
$A$'nın alt kümelerinden (bölüntünün bloklarından) oluşan ve şu koşulları sağlayan bir $\mathcal{P}$ kümesine $A$ kümesinin bir **bölüntü**sü (partition) denir:

1. hiçbir blok boş değildir;
2. farklı iki blok ayrıktır: $S, T \in \mathcal{P}$ ve $S \neq T$ ise $S \cap T = \varnothing$;
3. blokların birleşimi $A$'dır: her $a \in A$ bir bloğun içindedir.
:::

::: lean def:partition
:::

Koşul 2 ve 3 birlikte, $A$'nın her elemanının tek bir blokta bulunduğunu söyler.

::: example ex:rel-partitions-small (Üç elemanlı bir kümenin bölüntüleri)
$\{1, 2, 3\}$ kümesinin tam beş bölüntüsü vardır:
$$ \begin{gathered} \{\{1\}, \{2\}, \{3\}\}, \quad \{\{1, 2\}, \{3\}\}, \quad \{\{1, 3\}, \{2\}\}, \\ \{\{2, 3\}, \{1\}\}, \quad \{\{1, 2, 3\}\} . \end{gathered} $$
Başka bölüntü olmadığını görmek için en büyük bloğun büyüklüğüne göre sayın. Bu büyüklük bir bölüntüde 1, üç bölüntüde 2 (ikilinin her seçimi için bir tane) ve bir bölüntüde 3'tür. $\{\{1, 2\}, \{2, 3\}\}$ kümesi bir bölüntü değildir, çünkü bloklar 2 elemanını paylaşır. $\{\{1\}, \{2\}\}$ de değildir, çünkü 3'ü içermez.
:::

::: example ex:rel-partition-integers (Tam sayıların iki bölüntüsü)
Çift ve tek tam sayılar, $\mathbb{Z}$'nin iki bloklu bir bölüntüsünü oluşturur. $\{0\}$, $\{1, -1\}$, $\{2, -2\}$, $\{3, -3\}$ ve benzeri kümeler, $\mathbb{Z}$'nin sonsuz sayıda bloklu bir bölüntüsünü oluşturur.
:::

## Denklik bağıntıları bölüntü verir, bölüntüler de denklik bağıntısı

::: theorem thm:equivalence-partition (Denklik bağıntıları ve bölüntüler)
$A$ bir küme olsun.

1. $\sim$, $A$ üzerinde bir denklik bağıntısıysa, denklik sınıflarının kümesi $A$'nın bir bölüntüsüdür.
2. $\mathcal{P}$, $A$'nın bir bölüntüsüyse, “$a$ ve $b$, $\mathcal{P}$'nin aynı bloğunda bulunur” bağıntısı $A$ üzerinde bir denklik bağıntısıdır ve sınıfları $\mathcal{P}$'nin bloklarıdır.
3. İki yapı birbirini geri alır. $\sim$ ile başlar, madde 1 ile bölüntüyü, sonra madde 2 ile bağıntıyı oluşturursanız yeniden $\sim$ bağıntısını bulursunuz. $\mathcal{P}$ ile başlar, bağıntıyı ve sonra sınıflarını oluşturursanız yeniden $\mathcal{P}$'yi bulursunuz.
:::

::: proof
1. @def:partition tanımındaki üç koşulu sınıflar için kontrol ederiz. @prop:class-equal-or-disjoint gereğince her $[a]$ sınıfı $a$'yı içerir, dolayısıyla boş değildir ve her $a \in A$ bir sınıfın, yani $[a]$'nın içindedir. İki sınıf farklıysa @prop:class-equal-or-disjoint önermesinin 3. maddesi gereğince ayrıktırlar.

2. $a$ ve $b$ aynı blokta olduğunda $a \approx b$ yazalım. Yansıyan: $a$ bir bloktadır ve kendisiyle aynı bloktadır. Simetrik: “aynı blok” koşulu $a$ ile $b$'nin sırasına bağlı değildir. Geçişken: $a, b$ bir $S$ bloğunda, $b, c$ de bir $T$ bloğunda olsun. O zaman $b \in S \cap T$ olur, koşul 2 gereğince $S = T$ olur ve $a, c$ aynı $S$ bloğunda bulunur.

Sınıflar için $a \in A$ alalım ve $S$, $a$'nın bloğu olsun. O zaman $x \approx a$, $x$'in $a$'nın bloğunda bulunması, yani $x \in S$ demektir. Dolayısıyla $a$'nın sınıfı $S$'dir. Hiçbir blok boş değildir, bu yüzden her blok bir $a$ içerir ve o $a$'nın sınıfıdır.

3. $\sim$ ile başlayalım. Sınıflara ayırma bölüntüsünde $a$ ve $b$ ancak ve ancak $[a] = [b]$ ise, yani @prop:class-equal-or-disjoint gereğince ancak ve ancak $a \sim b$ ise aynı bloktadır. Bu yüzden madde 2'deki bağıntı yine $\sim$'dir. $\mathcal{P}$ ile başlayalım. Madde 2 gereğince “aynı blok” bağıntısının sınıfları $\mathcal{P}$'nin bloklarıdır, yani yeniden $\mathcal{P}$'yi buluruz.
:::

::: lean thm:equivalence-partition
:::

Yani $A$ üzerinde bir denklik bağıntısı vermek, $A$'nın bir bölüntüsünü vermekle aynı şeydir. Bazen, denkliklerde olduğu gibi, bağıntıyı anlatmak daha kolaydır, bazen de, öğrenci gruplarında olduğu gibi, bölüntüyü.

::: example ex:rel-partition-to-relation (Bir bölüntüden bağıntısına)
$\{1, 2, 3\}$ kümesinin $\{\{1, 2\}, \{3\}\}$ bölüntüsü şu bağıntıyı verir:
$$ \{(1, 1), (1, 2), (2, 1), (2, 2), (3, 3)\} . $$
Her $S$ bloğu, $S \times S$ içindeki bütün ikilileri katar. Bağıntının tablosunda elemanları blok blok sıralarsanız bloklar, köşegen üzerinde birlerden oluşan kareler olarak görünür.
:::

::: corollary cor:rel-count-equivalences (Beş denklik bağıntısı)
Üç elemanlı bir kümenin tam beş denklik bağıntısı vardır.
:::

::: proof
@thm:equivalence-partition gereğince bir kümenin denklik bağıntıları, bölüntüleriyle birebir karşılık gelir. @ex:rel-partitions-small örneğinde görüldüğü gibi üç elemanlı bir kümenin beş bölüntüsü vardır.
:::

::: lean cor:rel-count-equivalences
:::

$n$ elemanlı bir kümenin bölüntülerinin sayısı $B_n$ Bell sayısıdır. İlk değerler $B_1 = 1$, $B_2 = 2$, $B_3 = 5$, $B_4 = 15$ ve $B_5 = 52$'dir. @exr:rel-five-equivalences alıştırması sizden $B_4 = 15$ olduğunu kontrol etmenizi ister.

::: check chk:rel-partitions
1. $\{\{1, 4\}, \{2\}, \{3, 5\}\}$, $\{1, 2, 3, 4, 5\}$ kümesinin bir bölüntüsü müdür? $\{\{1, 4\}, \{2\}, \{3, 4, 5\}\}$ bir bölüntü müdür?
2. $\{a, b, c\}$ kümesinin $\{\{a\}, \{b, c\}\}$ bölüntüsünün denklik bağıntısını ikililer kümesi olarak yazın.
3. 2 modülünde denklik, $\mathbb{Z}$'nin hangi bölüntüsüne karşılık gelir?
:::
