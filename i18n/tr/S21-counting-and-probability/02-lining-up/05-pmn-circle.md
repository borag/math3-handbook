---
title: "Yuvarlak masalar"
source: content/S21-counting-and-probability/02-lining-up/05-pmn-circle.md
source_hash: "5d0ed266"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$, $B$, $C$ ve $D$ adlı dört arkadaş, 4 sandalyeli yuvarlak bir masaya oturuyor. Onlar için yalnızca masanın çevresindeki sıra önemlidir: her kişinin solunda ve sağında kimin oturduğu. Hepsi aynı yönde bir sandalye kayarsa oturma düzeni değişmez.

Yani iki oturma düzeni, biri ötekinin döndürülmüş hâliyse aynıdır. Dört arkadaş kaç farklı biçimde oturabilir?

## Bir kişiyi sabitleyin

Her oturma düzenini, $A$ en üstteki sandalyede olacak şekilde döndürün. Her oturma düzeninin böyle tek bir döndürülmüş hâli vardır. O zaman $B$, $C$ ve $D$, $A$'dan başlayarak saat yönünde kalan üç sandalyeye herhangi bir sırayla oturur. Yani @fig:pmn-circle ile gösterildiği gibi $3! = 6$ oturma düzeni vardır.

::: figure fig:pmn-circle {fig=s21-pmn-circle width=1}
Dört arkadaşın yuvarlak bir masadaki 6 farklı oturma düzeni. Her düzende $A$ en üstte oturur, diğer üç arkadaş da $A$'dan başlayarak saat yönünde $3! = 6$ sıradan birine göre oturur.
:::

::: theorem thm:pmn-circle (Yuvarlak masada oturma düzenleri)
$n \ge 1$ olsun. $n$ kişi ve $n$ sandalyeli yuvarlak bir masa var ve masanın döndürülmesiyle birbirinden farklı olan iki oturma düzeni aynı sayılıyor. O zaman $(n - 1)!$ farklı oturma düzeni vardır. Bu düzenlere dönel (dairesel) permütasyon da denir.
:::

::: proof
Bir $P$ kişisini seçin. Her oturma düzeninin, $P$'yi en üstteki sandalyeye getiren tek bir döndürülmüş hâli vardır. Bu yüzden $P$ en üstte olan oturma düzenlerini sayabiliriz. Diğer $n - 1$ kişiyi $P$'den başlayarak saat yönünde okuyun. Bu, $n - 1$ kişinin bir sıralamasını verir ve her sıralama tek bir oturma düzeni verir. @thm:pmn-orders gereğince $(n - 1)!$ sıralama vardır.
:::

Bu sayımı görmenin ikinci bir yolu da var. Sandalyeleri 1'den $n$'ye kadar numaralandırın. O zaman numaralı sandalyelerden oluşan bir sırada $n!$ oturma düzeni vardır. Her yuvarlak oturma düzeni bunlardan tam $n$ tanesini verir, masanın her döndürülmesi için bir tane. Yani $\frac{n!}{n} = (n - 1)!$ yuvarlak oturma düzeni vardır. Bu, yine @sec:pmn-repeats kısmındaki fikirdir: her nesneyi birkaç kez sayın, sonra bölün.

::: example ex:pmn-round-ten (Yuvarlak masada on konuk)
Bölümün başındaki on konuk şimdi on sandalyeli yuvarlak bir masaya oturuyor. @thm:pmn-circle gereğince $9! = 362\,880$ farklı oturma düzeni vardır. Bu, bir sıradaki 3 628 800 düzenin $\frac{1}{10}$'idir.
:::

::: example ex:pmn-couples (Yan yana oturan çiftler)
Üç çift, 6 sandalyeli yuvarlak bir masaya oturuyor ve her çift yan yana oturuyor. Kaç farklı biçimde oturabilirler?

Her çifti tek bir blok olarak bağlayın. 3 blok masanın çevresine $(3 - 1)! = 2$ sırayla oturur. Bu sıraların her biri için, her çift kendi bloğunun içinde 2 sırayla oturabilir. Yani $2 \cdot 2 \cdot 2 \cdot 2 = 16$ oturma düzeni vardır.
:::

::: pitfall pit:pmn-necklace (Bir kolye ters çevrilebilir)
Bir kolyede beş farklı boncuk var. Kai $(5 - 1)! = 24$ kolye sayıyor. Ama bir kolye ters de çevrilebilir ve bu, saat yönünü saat yönünün tersine çevirir. Masadaki bir oturma düzeni ters çevrilemez. 3 ya da daha fazla boncuk için her kolye 24 sıra içinde iki kez görünür, bu yüzden $\frac{24}{2} = 12$ kolye vardır. Her zaman hangi hareketlerin aynı nesneyi verdiğini sorun.
:::

::: check chk:pmn-circle
1. 6 kişi, 6 sandalyeli yuvarlak bir masaya kaç farklı biçimde oturabilir?
2. Beş kişi, 5 sandalyeli yuvarlak bir masaya oturuyor ve Ayşe, Eren'in yanında oturuyor. Kaç oturma düzeni vardır?
3. 6 farklı boncukla kaç farklı kolye yapabilirsiniz?
4. Yuvarlak bir masanın sandalyeleri 1'den $n$'ye kadar numaralandırılmış ve sandalyenin numarası önemli. Şimdi neden $n!$ oturma düzeni vardır?
:::
