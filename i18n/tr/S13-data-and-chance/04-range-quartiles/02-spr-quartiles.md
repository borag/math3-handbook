---
title: Çeyrekler
source: content/S13-data-and-chance/04-range-quartiles/02-spr-quartiles.md
source_hash: "210152b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ortanca, sıraya dizilmiş veriyi iki yarıya böler. Her yarıyı kendi ortancasından bir kez daha keserseniz, her birinde yaklaşık aynı sayıda değer bulunan dört parça elde edersiniz. Yeni iki kesim noktası çeyreklerdir. Ortancayla birlikte, verinin alt dörtte birinin, orta yarısının ve üst dörtte birinin nerede olduğunu gösterirler.

## Yarıların ortancaları

::: definition def:spr-quartiles (Alt ve üst çeyrek) {lean="none: the school rule for quartiles as the medians of the lower and upper halves of data in order, with the median left out of both halves when the number of values is odd"}
$n$ değeri sıraya dizin. $n$ çiftse alt yarı ilk $\dfrac{n}{2}$ değerdir, $n$ tekse alt yarı ilk $\dfrac{n - 1}{2}$ değerdir. Üst yarı, sondaki aynı sayıda değerdir. $n$ tek olduğunda ortadaki değer iki yarıya da girmez. Alt çeyrek alt yarının ortancasıdır, üst çeyrek de üst yarının ortancasıdır. İkisine birlikte verinin **çeyrek**leri denir.
:::

@fig:spr-quartiles iki durumu da gösteriyor. 11 değer varken ortanca, altıncı değer olan 10'dur. Alt yarı 3, 5, 6, 8, 9 değerleridir ve ortancası 6'dır. Üst yarı 12, 13, 15, 18, 20 değerleridir ve ortancası 15'tir. 10 değer varken her yarıda 5 değer vardır ve çeyrekler 5 ile 13'tür.

::: figure fig:spr-quartiles {fig=s13-spr-quartiles width=1}
Sıraya dizilmiş verinin çeyrekleri. (a) 11 değer: 10 ortancası iki yarıya da girmez ve çeyrekler 6 ile 15'tir. (b) 10 değer: 9 ortancası yarıların arasında kalır ve çeyrekler 5 ile 13'tür.
:::

Alt çeyreği $Q_1$, üst çeyreği $Q_3$ diye yazarız. Ortanca ortadadır ve bazen $Q_2$ diye yazılır. Bu adlar “birinci çeyrek” ve “üçüncü çeyrek” sözlerinin kısaltmasıdır.

::: proposition prop:spr-order (Beş sayı sıralıdır)
Her veri için en küçük değer $\leq Q_1 \leq$ ortanca $\leq Q_3 \leq$ en büyük değer.
:::

::: proof
Alt yarının her değeri verinin en küçük değerinden küçük değildir. Hepsi $a$'dan küçük olmayan sayıların ortancası da $a$'dan küçük değildir, çünkü ortanca bu sayılardan biridir ya da ikisinin ortalamasıdır. Demek ki $Q_1$, en küçük değerden küçük değildir. Alt yarının her değeri verinin orta yerinde ya da ondan önce gelir, bu yüzden ortancadan büyük değildir. Aynı biçimde, bu değerlerin ortancası olan $Q_1$ de verinin ortancasından büyük değildir. Üst yarı için aynı gerekçeler ortanca $\leq Q_3 \leq$ en büyük değer sonucunu verir.
:::

::: example ex:spr-homework (Ödev sürelerinin çeyrekleri)
On iki öğrenci dün gece ödeve ayırdıkları dakikaları yazıyor: 31, 25, 44, 20, 35, 28, 40, 22, 33, 27, 37, 30. Çeyrekleri bulun.

Adım 1. Değerleri sıraya dizin: 20, 22, 25, 27, 28, 30, 31, 33, 35, 37, 40, 44.

Adım 2. 12 değer var, bu yüzden ortanca altıncı ve yedinci değerlerin ortalamasıdır: $(30 + 31) \div 2 = 30.5$.

Adım 3. Alt yarı 20, 22, 25, 27, 28, 30 değerleridir. Ortancası $(25 + 27) \div 2 = 26$'dır, yani $Q_1 = 26$.

Adım 4. Üst yarı 31, 33, 35, 37, 40, 44 değerleridir. Ortancası $(35 + 37) \div 2 = 36$'dır, yani $Q_3 = 36$.
:::

Öğrencilerin yaklaşık dörtte biri 26 dakikadan az, yaklaşık dörtte biri de 36 dakikadan fazla çalıştı. Orta yarı 26 ile 36 dakika arasında çalıştı.

Hesap makineleri, hesap tabloları ve başka kitaplar çeyrekler için biraz farklı kurallar kullanır. Örneğin bazıları $n$ tek sayı olduğunda ortancayı iki yarıya da katar. Küçük verilerde cevaplar biraz değişebilir. Büyük verilerde birbirine yakındır. Bu kitapta her zaman tanımdaki kuralı kullanırız.

::: example ex:spr-not-quarter-points (Örnek olmayan bir durum: açıklığın dörtte bir noktaları)
Eren, ödev sürelerinin 20 ile 44 arasındaki açıklığını 26, 32 ve 38 noktalarından dört eşit parçaya böler. 26 ile 38'e çeyrekler der. Oysa çeyrekler değerleri sayar: verinin dörtte biri $Q_1$'in altındadır. Eren'in noktaları ise sayı doğrusu üzerindeki uzunlukları ölçer. Burada gerçek üst çeyrek 38 değil 36'dır, ortanca da 32 değil 30.5'tir.
:::

::: pitfall pit:spr-median-in-half (Yarının içindeki ortanca)
Sam, 11 değer için @fig:spr-quartiles (a) içindeki 10 ortancasını iki yarıya da koyar. Alt yarısı 3, 5, 6, 8, 9, 10 olur, ortancası 7'dir ve $Q_1 = 7$ bulur. Bu kitapta tek sayıda değeri olan bir listenin ortadaki değeri iki yarıya da girmez ve $Q_1 = 6$'dır.
:::

::: check chk:spr-quartiles
1. 4, 7, 8, 10, 12, 15, 16, 19 değerlerinin ortancasını ve çeyreklerini bulun.
2. 2, 3, 3, 5, 6, 8, 9, 11, 14 değerlerinin ortancasını ve çeyreklerini bulun.
3. Alt çeyrek ortancaya eşit olabilir mi? Bir örnek verin.
4. Verinin yaklaşık kaçta kaçı iki çeyreğin arasındadır?
:::
