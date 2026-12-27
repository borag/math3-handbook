---
title: Açıklık
source: content/S13-data-and-chance/04-range-quartiles/01-spr-range.md
source_hash: "fdad330b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Minh'in gecikmelerinin ne kadar yayılmış olduğunu söylemenin en basit yolu, en kısa ve en uzun gecikmeyi vermektir. A hattı 5 ile 7 dakika arasında, B hattı ise 1 ile 10 dakika arasında değişiyor. İki ucun farkı, yayılımı ölçen tek bir sayıdır.

## En büyük eksi en küçük

::: definition def:spr-range (Açıklık) {lean="none: the school name for the greatest value of data minus the least value"}
Nicel verinin en büyük değerinden en küçük değeri çıkarınca bulunan sayıya **açıklık** denir.
:::

A hattının açıklığı $7 - 5 = 2$ dakika, B hattının açıklığı $10 - 1 = 9$ dakikadır. Daha büyük açıklık, B hattının daha çok yayılmış olduğunu söyler. Açıklık hiçbir zaman negatif değildir ve yalnızca bütün değerler eşit olduğunda 0'dır.

::: example ex:spr-temps (İki şehir)
Bir hafta boyunca deniz kenarındaki bir şehirde en yüksek sıcaklıklar 21, 22, 22, 23, 23, 24 ve 26 derece oldu. Dağlardaki bir şehirde ise 14, 18, 22, 25, 27, 28 ve 27 derece oldu.

Adım 1. Deniz kenarındaki açıklık $26 - 21 = 5$ derecedir.

Adım 2. Dağlardaki en küçük değer 14, en büyük değer 28'dir. Bu yüzden açıklık $28 - 14 = 14$ derecedir.

Adım 3. Dağlardaki hava günden güne çok daha fazla değişir.
:::

Açıklık, verinin birimini korur. Dakika cinsinden gecikmeler dakika cinsinden bir açıklık, derece cinsinden sıcaklıklar derece cinsinden bir açıklık verir.

::: proposition prop:spr-range-shift (Veriyi kaydırmak ve uzatmak)
Her veri değerine aynı $k$ sayısı eklenirse açıklık değişmez. Her değer aynı pozitif $k$ sayısıyla çarpılırsa açıklık $k$ ile çarpılır.
:::

::: proof
$a$ en küçük, $b$ en büyük değer olsun. Bu durumda açıklık $b - a$ olur. $k$ eklemek değerlerin sırasını korur. Bu yüzden yeni en küçük değer $a + k$, yeni en büyük değer $b + k$ olur. Yeni açıklık $(b + k) - (a + k) = b - a$ olur. Pozitif bir $k$ ile çarpmak da sırayı korur, çünkü $x \leq y$ olması ile $k \times x \leq k \times y$ olması aynı şeydir. Yeni açıklık $k \times b - k \times a = k \times (b - a)$ olur.
:::

Yani her öğrenciye 3 puan ek vermek notları kaydırır ama daha çok yaymaz. Bütün fiyatları iki katına çıkarmak, fiyatların açıklığını da iki katına çıkarır.

::: example ex:spr-not-range (Örnek olmayan bir durum: “1'den 10'a”)
Leo şöyle yazıyor: “B hattının açıklığı 1'den 10'a.” Bu, iki ucu verir ama açıklık değildir. Açıklık tek bir sayıdır: $10 - 1 = 9$ farkı. İki farklı uç çifti aynı açıklığı verebilir: 1'den 10'a kadar gecikmelerin de 21'den 30'a kadar gecikmelerin de açıklığı 9'dur.
:::

::: pitfall pit:spr-two-values (Açıklık yalnızca iki değeri görür)
Açıklık yalnızca en küçük ve en büyük değeri kullanır. A hattında 25 dakikalık gecikmeyle geçen kötü bir gün olsaydı, açıklığı 2'den 20'ye fırlardı. Oysa 9 günün 8'inde hiçbir şey değişmedi. Tek bir aykırı değer açıklığı büyük yapabilir. Kısım 3, aykırı değerlerden az etkilenen bir ölçü verir.
:::

::: check chk:spr-range
1. 12, 7, 19, 3, 15 verisinin açıklığını bulun.
2. Bir verinin açıklığı 0'dır. Değerler hakkında ne söyleyebilirsiniz?
3. Bazı paketlerin kütlelerinin açıklığı 4 kg'dır. Her pakete 1 kg ambalaj ekleniyor. Yeni açıklık kaçtır?
4. Açıklığı 6 olan iki veri kümesi verin: biri 3 değerli, biri 6 değerli olsun.
:::
