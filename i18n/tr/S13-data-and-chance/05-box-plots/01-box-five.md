---
title: Beş sayı özeti
source: content/S13-data-and-chance/05-box-plots/01-box-five.md
source_hash: "916a5ccf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4'te ödev süreleri için beş sayı bulduk: en küçük değer, alt çeyrek, ortanca, üst çeyrek ve en büyük değer. Bu beş sayı veriyi kısa bir biçimde anlatır. Verinin nerede başlayıp nerede bittiğini, ortanın nerede olduğunu ve verinin ortadaki yarısının nerede durduğunu söyler.

## Her veri için beş sayı

::: definition def:box-five (Beş sayı özeti) {lean="none: the school name for the list of the least value, the two quartiles, the median and the greatest value of data"}
Nicel verinin **beş sayı özeti**, beş sayıdan oluşan listedir: en küçük değer, alt çeyrek $Q_1$, [[data-median|ortanca]], üst çeyrek $Q_3$ ve en büyük değer.
:::

Bölüm 4'e göre beş sayı her zaman küçükten büyüğe sıralıdır. Bu sayılardan iki yayılım ölçüsü okunur: [[data-range|açıklık]] son sayı eksi ilk sayıdır, [[interquartile-range|çeyrekler açıklığı]] ise dördüncü sayı eksi ikinci sayıdır.

::: example ex:box-books (11 öğrencinin kitapları)
On bir öğrenci geçen yıl kaç kitap okuduğunu söylüyor: 12, 5, 21, 8, 2, 10, 7, 12, 4, 15, 5. Beş sayı özetini bulun.

Adım 1. Değerleri sıraya koyun: 2, 4, 5, 5, 7, 8, 10, 12, 12, 15, 21.

Adım 2. 11 değer var, bu yüzden ortanca altıncı değerdir, yani 8.

Adım 3. Alt yarı ilk beş değerdir: 2, 4, 5, 5, 7. Bunun ortancası 5'tir, bu yüzden $Q_1 = 5$.

Adım 4. Üst yarı son beş değerdir: 10, 12, 12, 15, 21. Bunun ortancası 12'dir, bu yüzden $Q_3 = 12$.

Adım 5. En küçük değer 2, en büyük değer 21'dir. Beş sayı özeti 2, 5, 8, 12, 21 olur.

Açıklık $21 - 2 = 19$ kitaptır, çeyrekler açıklığı ise $12 - 5 = 7$ kitaptır.
:::

::: example ex:box-not-five (Örnek olmayan bir durum: ortada aritmetik ortalama)
Leo kitaplar için 2, 5, 9.2, 12, 21 yazıyor. Değerlerin toplamı 101'dir ve $101 \div 11$ yaklaşık 9.2'dir, yani onun ortadaki sayısı aritmetik ortalamadır. Bu liste beş sayı özeti değildir. Ortadaki sayı ortanca, yani 8 olmalıdır. Beş sayı özeti yalnızca sıralı değerleri kullanır, bu yüzden aritmetik ortalamanın orada yeri yoktur.
:::

## Birim değişimi

Veri çoğu zaman bir birimle ölçülür, sonra başka bir birimle yazılır: dakikalar saniyeye, metreler santimetreye çevrilir. O zaman her değer aynı sayıyla çarpılır. Bazen de her değere aynı sayı eklenir, örneğin 3 puanlık bir ek puanda olduğu gibi. Beş sayı bu değişimi izler.

::: proposition prop:box-scale (Beş sayı birim değişimini izler)
$k$ bir sayı ve $c > 0$ olsun. Verinin her değerine $k$ eklersek beş sayı özetinin her sayısı $k$ kadar artar. Her değeri $c$ ile çarparsak beş sayı özetinin her sayısı $c$ ile çarpılır.
:::

::: proof
$k$ eklemek değerlerin sırasını korur, $c > 0$ ile çarpmak da korur. Bu yüzden en küçük değer, en büyük değer ve iki yarı daha önceki sıralardan oluşur. Beş sayının her biri ya belli bir sıradaki bir değerdir ya da iki sıradaki değerlerin aritmetik ortalamasıdır. Bir $x$ değeri $x + k$ olur ve $a$ ile $b$ değerlerinin aritmetik ortalaması $\dfrac{(a + k) + (b + k)}{2} = \dfrac{a + b}{2} + k$ olur. Aynı biçimde $x$ değeri $c \times x$ olur ve $a$ ile $b$'nin aritmetik ortalaması $\dfrac{c \times a + c \times b}{2} = c \times \dfrac{a + b}{2}$ olur.
:::

Örneğin yedi yüzücü uzun bir yüzme için 2, 3, 3, 4, 5, 6 ve 8 dakika harcıyor. Beş sayı özeti 2, 3, 4, 6, 8 dakikadır. Saniye cinsinden her değer 60 ile çarpılır, bu yüzden beş sayı özeti 120, 180, 240, 360, 480 saniye olur. Çeyrekleri yeniden bulmamız gerekmez.

::: pitfall pit:box-unsorted (Sırasız veriden beş sayı)
Kim, kitap sayılarının yazıldığı sırayla üçüncü, altıncı ve dokuzuncu değerlerini alıyor: 21, 10 ve 4. Bunlar çeyrekler ve ortanca değildir. Sıralar yalnızca sıralanmış veride anlam taşır. Önce her zaman değerleri sıraya koyun ve bulduğunuz beş sayının da sıralı olduğunu kontrol edin.
:::

::: check chk:box-five
1. 9, 3, 7, 1, 12, 5, 8 verisinin beş sayı özetini bulun.
2. 4, 6, 6, 7, 9, 10, 11, 15 verisinin beş sayı özetini bulun.
3. Bazı uzunlukların beş sayı özeti 12, 15, 18, 22, 30 cm'dir. Beş sayı özetini milimetre cinsinden yazın.
4. Bir verinin beş sayı özeti 3, 8, 11, 14, 20'dir. Açıklığı ve çeyrekler açıklığını bulun.
:::
