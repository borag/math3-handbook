---
title: Üçerli rakam grupları
source: content/S4-big-numbers/02-reading-big-numbers/02-grp-groups.md
source_hash: "d3c6f0d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

245368107 gibi uzun bir rakam dizisini okumak zordur. Şimdi $245\,368\,107$ sayısına bakın. Küçük boşluklar diziyi üçer rakamlı gruplara ayırır.

## Birler, binler, milyonlar

Bir sayının basamaklarını sağdan başlayarak üçerli gruplara ayırırız. Üç basamaklık her gruba **bölük** denir. Her bölükte bir yüzler basamağı, bir onlar basamağı ve bir birler basamağı vardır. Her bölüğün de bir adı vardır.

- Birler bölüğünde birler, onlar ve yüzler vardır.
- Binler bölüğünde binler, on binler ve yüz binler vardır.
- Milyonlar bölüğünde milyonlar, on milyonlar ve yüz milyonlar vardır.

@fig:s4-grp-periods, $245\,368\,107$ sayısının basamak tablosunu üç bölüğüyle gösteriyor. Her bölükte basamaklar yine Y, O ve B'dir: yüzler, onlar ve birler. Bölüğün adı, bu basamakların neyi saydığını söyler.

::: figure fig:s4-grp-periods {fig=s4-grp-periods width=1}
$245\,368\,107$ sayısının basamak tablosu. Dokuz basamak üç bölük oluşturur: milyonlar, binler ve birler. Her bölükte basamaklar yüzler (Y), onlar (O) ve birlerdir (B).
:::

Demek ki $245\,368\,107$ sayısındaki 8, binler bölüğünün birler basamağındadır. 8 binliği sayar ve değeri 8000'dir. 4 ise milyonlar bölüğünün onlar basamağındadır. 4 on milyonluğu sayar ve değeri $40\,000\,000$'dur.

## Neden üçerli gruplar?

@fig:s4-grp-places içindeki resme yeniden bakın. Sola doğru üç sıçrama $10 \times 10 \times 10 = 1000$ ile çarpar. Yani her bölüğün değeri, sağındaki bölüğün değerinin 1000 katıdır.

::: proposition prop:grp-thousand (Her bölük, sağındakinin bin katıdır)
Binler bölüğündeki bir 1, 1000 birliktir. Milyonlar bölüğündeki bir 1, 1000 tane binliktir. Aynı biçimde her bölük, sağındaki bölüğün saydığı şeylerin 1000 katı büyüklükteki şeyleri sayar.
:::

::: proof (Neden işe yarar)
Her basamağın değeri, sağındaki basamağın değerinin 10 katıdır. Bir bölükte üç basamak vardır. Bu yüzden bir bölüğün birler basamağından bir sonraki bölüğün birler basamağına geçmek için, @fig:s4-grp-places içindeki gibi sola doğru üç basamak sıçrarsınız. Her sıçrama 10 ile çarpar, bu yüzden üç sıçrama $10 \times 10 \times 10 = 1000$ ile çarpar.
:::

Böylece 1000 birlik bir bin eder, 1000 tane binlik de bir milyon eder. 1000 milyon da bir milyar eder: $1\,000\,000\,000$, yani bir 1 ve dokuz sıfır. Milyarlar, solda bir sonraki bölüktür. Bu kitapta milyonlarda duruyoruz.

## Sağdan ayırma

Uzun bir sayıya boşlukları koymak için sağ uçtan başlayın. Üç rakam sayın ve bir boşluk koyun. Üç rakam daha sayın ve bir boşluk koyun. Üçten az rakam kalana kadar böyle devam edin. @fig:s4-grp-split, 3040500'ün nereden ayrıldığını gösteriyor.

::: figure fig:s4-grp-split {fig=s4-grp-split width=1}
3040500'ü sağdan başlayarak bölüklere ayırma. (a) Sağdan üç rakam sayın: 500 birler bölüğüdür. (b) Üç rakam daha sayın: 040 binler bölüğüdür. (c) Kalan rakam, 3, milyonlar bölüğüdür.
:::

Soldaki bölükte bir, iki ya da üç rakam olabilir. Diğer bütün bölüklerde üç rakam vardır, rakamların bazıları sıfır olsa bile.

::: example ex:grp-cut (Boşlukları koyun)
7500000, 64012 ve 900800 sayılarını bölükler arasında boşluk bırakarak yazın.

*Cevap.* Her seferinde sağdan ayırın. 7500000 yedi rakamlıdır: $7\,500\,000$. 64012 beş rakamlıdır: $64\,012$. 900800 altı rakamlıdır: $900\,800$. Soldaki bölükte sırasıyla bir, iki ve üç rakam vardır.
:::

::: pitfall pit:grp-from-left (Soldan ayırmayın)
Eren 3040500'ü soldan ayırıyor: 304 0500. Şimdi son grupta dört rakam var ve 3, 3 yüzlük gibi görünüyor. Her zaman sağdan ayırın, çünkü birler basamağı sağdadır. O zaman soldaki bölük dışında her bölükte üç rakam olur.
:::

Türkiye'de gazetelerde ve fiyat etiketlerinde bölükleri bir nokta ayırır: 3.040.500. İngilizce kitaplarda ise virgül kullanılır: 3,040,500. Bu kitapta, birçok bilim kitabında olduğu gibi, küçük bir boşluk kullanıyoruz.

::: check chk:grp-groups
1. 1250000 ve 80706 sayılarını bölükler arasında boşluk bırakarak yazın.
2. $9\,876\,543$ sayısında binler bölüğünün yüzler basamağında hangi rakam var?
3. Bir milyonda kaç tane bin vardır?
:::
