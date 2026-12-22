---
title: Dairesel sıralamalar
source: content/D1-discrete-mathematics/02-permutations-combinations/05-circular-arrangements.md
source_hash: "7c7afec1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beş arkadaş yuvarlak bir masaya oturuyor. İki oturma düzeni yalnızca bütün masanın döndürülmesiyle birbirinden farklıysa, her kişinin sağındaki ve solundaki komşusu iki düzende de aynıdır ve bu düzenleri aynı sayarız. Bu kısımda bu tür dizilimleri bir bölme kuralıyla sayacağız, sonra bu kuralın nerede işlemez hâle geldiğini göstereceğiz.

## Bölme kuralı

Önceki kısımlarda alt kümeler için $k!$ ile, anagramlar için $k_1! \cdots k_m!$ ile böldük. Her iki durumda da kolay sayılan nesnelerin bir kümesi aynı büyüklükte sınıflara ayrıldı. Aşağıdaki kural bunu bir kez söyler.

::: proposition prop:sel-division-rule (Bölme kuralı)
$X$ sonlu bir küme olsun ve $\sim$, $X$ üzerinde bir [[equivalence-relation|denklik bağıntısı]] olsun. Bu bağıntının bütün [[equivalence-class|denklik sınıfları]] tam $d \ge 1$ elemanlıysa sınıfların sayısı $\lvert X \rvert / d$ olur.
:::

::: proof
$Y$ sınıfların kümesi olsun ve $R \subseteq X \times Y$, $x \in C$ olan $(x, C)$ ikililerinden oluşsun. Her $x$ tek bir sınıfta bulunur, bu yüzden $\lvert R \rvert = \lvert X \rvert$ olur. Her $C$ sınıfının $d$ elemanı vardır, bu yüzden @thm:double-counting gereğince $\lvert R \rvert = d \lvert Y \rvert$ olur. Buradan $\lvert Y \rvert = \lvert X \rvert / d$ çıkar.
:::

::: lean prop:sel-division-rule
:::

Alt kümelerde $X$, $k$-dizilimlerin kümesidir ve aynı harflerden oluşan iki dizilim denktir; her sınıfın $k!$ elemanı vardır. BOOK için $X$, işaretlenmiş 24 dizilimin kümesidir ve her sınıfın 2 elemanı vardır. Her kullanımda zor olan kısım, bütün sınıfların aynı büyüklükte olduğunun ispatıdır.

## Yuvarlak masada oturma düzenleri

Yuvarlak bir masanın koltuklarını saat yönünde $0, 1, \dots, n - 1$ diye numaralandırın. $n$ kişinin bir oturma düzeni, kişilerden koltuklara giden birebir örten bir fonksiyondur, yani $n!$ oturma düzeni vardır. Masayı bir yer döndürmek, $i$ numaralı koltuktaki kişiyi $i + 1$ numaralı koltuğa, $n - 1$ numaralı koltuktaki kişiyi de 0 numaralı koltuğa taşır. Belli sayıda döndürme bir düzeni diğerine götürüyorsa iki düzen denktir. Bu bir denklik bağıntısıdır: sıfır döndürme bağıntının yansıyan olduğunu gösterir, $n - r$ döndürme $r$ döndürmeyi geri alır ve döndürmeler birbirine eklenir. @fig:round-table, 4 kişilik bir düzenin dört döndürmesini gösteriyor.

::: figure fig:round-table {fig=d1-round-table width=0.9}
A, B, C, D kişilerinin yuvarlak bir masadaki bir düzeninin dört döndürmesi. Bir sıra hâlinde yazılınca ABCD, BCDA, CDAB, DABC olmak üzere dört farklı kelimedir, ama masada her kişinin komşuları dördünde de aynıdır. Böylece $4! = 24$ düzen, $24 / 4 = 6$ yuvarlak düzene ayrılır.
:::

::: proposition prop:sel-round-table (Yuvarlak masalar)
Birbirinden bir döndürmeyle elde edilen iki düzen aynı sayılırsa $n \ge 1$ kişi yuvarlak bir masaya $(n - 1)!$ yolla oturabilir.
:::

::: proof
Bir $s$ düzenini sabitleyin. Onun $0, 1, \dots, n - 1$ yer döndürülmüş $n$ hâli farklı düzenlerdir, çünkü sabit bir kişiyi $n$ farklı koltuğa oturturlar. $n$ kez döndürmek hiç döndürmemekle aynıdır, bu yüzden başka döndürme yoktur ve $s$'nin sınıfının tam $n$ elemanı vardır. @prop:sel-division-rule gereğince $n! / n = (n - 1)!$ sınıf vardır.
:::

::: lean prop:sel-round-table
:::

İkinci bir ispat önce sabit bir kişiyi oturtur. Döndürmeler önemli olmadığı için masayı bu kişi 0 numaralı koltukta olacak şekilde döndürebiliriz. Diğer $n - 1$ kişi kalan koltukları $(n - 1)!$ yolla doldurur ve farklı doldurmalar birbirinin döndürülmüş hâli değildir.

::: example ex:sel-dinner (Bir yemek masası)
Altı konuk yuvarlak bir masaya $5! = 120$ yolla oturur. Birbirinin ayna görüntüsü olan düzenler de aynı sayılırsa, her kişinin iki komşusu yine aynı olduğundan, her sınıfın büyüklüğü iki katına çıkar. $n \ge 3$ için bir düzen ile ayna görüntüsü hiçbir zaman birbirinin döndürülmüş hâli değildir, bu yüzden $120 / 2 = 60$ düzen vardır. Konuklardan ikisi yan yana oturmak zorundaysa onları tek bir blok olarak birleştirin: 5 blok $4! = 24$ yolla oturur ve bloktaki iki kişi yer değiştirebilir, böylece $48$ düzen elde edilir.
:::

## Kolyeler: bölmenin işlemediği yer

Her biri $k$ renkten birinde olan $n$ boncuklu bir kolye, $k$ renk üzerinde $n$ uzunluğunda, bir çember boyunca okunan bir kelimedir. Bir döndürme birini diğerine götürüyorsa iki kelime aynı kolyeyi verir. Örneğin 0011, 0110, 1100 ve 1001, yan yana iki siyah ve iki beyaz boncuklu tek bir kolyedir. $k^n$ kelime vardır, bu yüzden bir bölme kuralı $k^n / n$ kolye verirdi. @fig:necklace-rotations bu tahmini $n = 4$ ve $k = 2$ için test eder.

::: figure fig:necklace-rotations {fig=d1-necklace-rotations width=0.95}
İki renk üzerinde 4 uzunluğundaki 16 kelime, kolyeler hâlinde gruplanmış. Altı sınıfın büyüklükleri 1, 4, 4, 2, 4 ve 1'dir, bu yüzden $16 / 4$ kolye sayısı değildir; kolye sayısı 6'dır.
:::

$n = 4$ ve $k = 2$ için tahmin $16 / 4 = 4$'tür, ama resim 6 kolye gösterir. 0000 kelimesi her döndürmeden sonra aynıdır, bu yüzden sınıfının 1 elemanı vardır. 0101 kelimesi 2 döndürmeden sonra geri gelir, bu yüzden sınıfının 2 elemanı vardır. Sınıfların büyüklüğü aynı değildir ve @prop:sel-division-rule önermesinin varsayımı sağlanmaz. Kolyeleri sayarken bir döndürmenin sabit bıraktığı kelimeleri ele almak gerekir. @exr:sel-burnside bunu yapan bir formülü, Burnside lemmasını, (döndürme, sabit kelime) ikililerini iki yoldan sayarak ispatlar.

::: pitfall pit:sel-symmetric-objects (Simetrisi olan nesneler)
Bölme kuralı, her sınıfın aynı büyüklükte olmasını ister. $n$ farklı kişinin oturma düzenleri bu özelliğe sahiptir, çünkü sıfır dışındaki hiçbir döndürme bir düzeni sabit bırakmaz. Renkleri tekrarlanan kolyeler bu özelliğe sahip değildir, çünkü bir döndürme bir kelimeyi sabit bırakabilir. Nesneler tekrarlanabiliyorsa, bölmeden önce bazılarının simetrisi olup olmadığını kontrol edin.
:::

::: check chk:sel-circular
1. 8 kişi, döndürmeler aynı sayılarak, yuvarlak bir masaya kaç yolla oturabilir?
2. @prop:sel-round-table ispatı, iki renk üzerinde 4 uzunluğundaki kelimeler için neden işlemez?
3. 2 renkli 3 boncuklu kolyeleri listeleyin. Kaç tane vardır?
:::
