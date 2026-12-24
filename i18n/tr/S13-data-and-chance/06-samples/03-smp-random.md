---
title: Rastgele örneklemler
source: content/S13-data-and-chance/06-samples/03-smp-random.md
source_hash: "168be7a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai 40 öğrencisini nasıl seçmeli? Bazı öğrencileri öne çıkaran her yol yanlıdır. Bu yüzden hiç kimseyi öne çıkarmayan bir yol kullanır: seçimi şansa bırakır.

## Rastgele seçmek

::: definition def:smp-random (Rastgele örneklem) {lean="none: the school description of a random sample by a fair draw in which every group of the same size has the same chance, before probability is defined"}
$n$ üyeli bir **rastgele örneklem**, evrenin $n$ üyeli her grubuna örneklem olmak için aynı olabilirliği veren bir yöntemle seçilir. Böyle bir yöntem şudur: her adı eşit bir karta yazın, kartları bir kutuda iyice karıştırın ve bakmadan $n$ kart çekin.
:::

Bölüm 7 “aynı olabilirlik” sözünün tam olarak ne demek olduğunu anlatır. Şimdilik bir kutudan yapılan adil çekiliş bizim modelimizdir.

600 öğrenci için kart hazırlamak yavaştır. Bunun yerine Mai her öğrenciye 001 ile 600 arasında bir numara verir ve rastgele rakamlar kullanır. Rastgele rakam tablosu, on parçalı adil bir çark gibi şansa dayalı bir yöntemle üretilmiş rakamları sıralar. Bir hesap makinesi ya da bir bilgisayar da rastgele sayılar üretebilir. @fig:smp-digits, rastgele rakam tablosunun bir kısmını üçerli gruplar hâlinde okunmak üzere gösteriyor.

::: figure fig:smp-digits {fig=s13-smp-digits width=0.85}
Rastgele üç basamaklı sayılardan oluşan bir tablo. Satırlar boyunca okununca boyalı sayılar, 001 ile 600 arasında olan ve daha önce gelmemiş ilk 10 sayıdır.
:::

::: example ex:smp-digits (600 öğrenciden 10 öğrenci seçmek)
@fig:smp-digits tablosunu kullanarak 600 öğrenciden 10 öğrencilik bir rastgele örneklem seçin.

Adım 1. Her öğrenciye 001 ile 600 arasında bir numara verin, örneğin okul listesindeki sıraya göre.

Adım 2. Tabloyu satırlar boyunca üçer rakam üçer rakam okuyun: 482, 917, 056, 733, 482, 260 ve böyle devam eder.

Adım 3. Bir sayı 001 ile 600 arasındaysa ve daha önce gelmediyse alın. Çok büyük olan 917 ve 733'ü atlayın, ikinci 482'yi de atlayın. Daha sonra 000'ı atlayın.

Adım 4. Alınan ilk 10 sayı 482, 056, 260, 391, 004, 127, 573, 238, 341 ve 519'dur. Bu numaralara sahip öğrenciler örneklemi oluşturur.
:::

::: example ex:smp-not-random (Örnek olmayan bir durum: Eren'in karşılaştığı kişiler)
Eren teneffüste okul bahçesinde yürür ve karşılaştığı 40 öğrenciyi durdurur. Onları “rastgele” seçtiğini söyler. Ama kütüphanedeki, sınıflardaki ya da hasta olup evde olan öğrenciler hiçbir zaman seçilemez ve Eren güler yüzlü görünen öğrencileri durdurmuş olabilir. Plansız bir seçim rastgele örneklem değildir. Rastgele örneklem için kartlar ya da rastgele rakamlar gibi şansa dayalı bir yöntem gerekir.
:::

## Rastgele örneklemden tahminler

Rastgele bir örneklemde, örneklemdeki kesir evrendeki kesir için iyi bir tahmindir ve örneklemin aritmetik ortalaması evrenin aritmetik ortalaması için iyi bir tahmindir. Tahmin kesin değildir ama bir yöne eğilmez. Bir sayının tahmini de @prop:smp-sure içindeki kesin gerçeklerle hiçbir zaman çelişmez.

::: proposition prop:smp-estimate (Tahmin kesin sınırların içinde kalır)
Bir evrenin $N$ üyesi vardır ve bunlardan $n$ üyelik bir örneklemde bir özelliğe sahip $a$ üye bulunur. O hâlde $\dfrac{a}{n} \times N$ tahmini $a$ ile $N - n + a$ arasındadır.
:::

::: proof
$N \geq n$ olduğundan $\dfrac{a}{n} \times N \geq \dfrac{a}{n} \times n = a$ olur. Öbür sınır için,
$$
(N - n + a) - \frac{a}{n} \times N = (N - n) - \frac{a}{n} \times (N - n) = (N - n) \times \left(1 - \frac{a}{n}\right).
$$
$N \geq n$ ve $a \leq n$ olduğundan iki çarpan da en az 0'dır. Bu yüzden tahmin en çok $N - n + a$ olur.
:::

Örneğin Mai'nin 40 öğrencilik rastgele örnekleminde okuma süresinin aritmetik ortalaması 72 dakikadır ve 40 öğrencinin 6'sı okula bisikletle gelir. Mai müdüre şunu söyler: “Öğrencilerin haftada yaklaşık 72 dakika okuduğunu ve 600 öğrencinin yaklaşık 90'ının bisikletle geldiğini tahmin ediyoruz.”

::: pitfall pit:smp-random-exact (Rastgele örneklem tam cevabı vermez)
Mai'nin arkadaşı şöyle der: “Örneklemin rastgeleydi, demek ki bisikletlilerin gerçek sayısı 90.” Bu yanlıştır. Rastgele örneklem adildir ama yine de şanssız olabilir. 40 öğrencilik başka bir rastgele örneklem farklı bir tahmin verirdi. Sonraki kısım, rastgele örneklemlerden elde edilen tahminlerin ne kadar değiştiğini gösterir.
:::

::: check chk:smp-random
1. 30 kişilik bir sınıftan kartlarla 5 öğrencilik bir rastgele örneklemi nasıl seçeceğinizi anlatın.
2. @fig:smp-digits tablosunu üçüncü satırın başından başlayarak kullanın ve 600 öğrenciden 3 öğrenci seçin.
3. Bir okulun 1200 öğrencisinden 50 öğrencilik rastgele bir örneklemde 9 öğrenci satranç oynuyor. Okuldaki satranççı sayısını tahmin edin.
4. Leo, sınıf listesinde alfabe sırasına göre her onuncu adı seçiyor. Listede yan yana olan iki öğrenci onun örneklemine birlikte girebilir mi? Bu, bizim tanımımıza göre rastgele bir örneklem midir?
:::
