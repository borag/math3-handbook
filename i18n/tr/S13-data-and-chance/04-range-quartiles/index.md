---
title: "Ne kadar yayılmış? Açıklık ve çeyrekler"
source: content/S13-data-and-chance/04-range-quartiles/index.md
source_hash: "e863fbbd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Minh'in okulunun yakınından iki otobüs hattı geçiyor. Minh 9 gün boyunca her otobüsün kaç dakika geciktiğini yazar. A hattı 5, 5, 6, 6, 6, 6, 6, 7 ve 7 dakika gecikir. B hattı 1, 2, 4, 5, 6, 8, 8, 10 ve 10 dakika gecikir. İki hattın da gecikme aritmetik ortalaması 6 dakikadır ve ikisinin de ortancası 6'dır. Ama @fig:spr-opening içindeki resim, iki hattın hiç de birbirine benzemediğini gösterir.

::: figure fig:spr-opening {fig=s13-spr-opening width=1}
İki otobüs hattının 9 günlük gecikmeleri. İkisinin de aritmetik ortalaması 6 dakikadır. A hattının gecikmeleri birbirine yakındır, B hattınınkiler ise 1 dakikadan 10 dakikaya kadar yayılmıştır.
:::

A hattında Minh evden ne zaman çıkacağını bilir: otobüs 5 ile 7 dakika arasında geç gelir. B hattında plan yapamaz. Otobüs 1 dakika da geç gelebilir, 10 dakika da. Bir merkezî eğilim ölçüsü bu farkı görmez. İkinci bir sayıya ihtiyacımız var: bir yayılım ölçüsü. Bu bölümde bunlardan üçünü öğreneceksiniz: açıklık, çeyrekler açıklığı ve ortalama mutlak sapma.

::: note {for=teachers}
Bu bölüm verilerin ne kadar yayıldığını ölçer. İlk kısım açıklığı tanımlar ve her değere bir sayı eklemenin onu değiştirmediğini ispatlar. İkinci kısım alt ve üst çeyrekleri, alt ve üst yarıların ortancaları olarak tanımlar. Değer sayısı tek sayı olduğunda ortanca iki yarıdan da çıkarılır. Bu kısım, beş sayının sıralı olduğunu ispatlar. Hesap makineleri ve başka kitaplar çeyrekler için biraz farklı kurallar kullanır ve bölüm bunu belirtir. Üçüncü kısım çeyrekler açıklığını tanımlar ve en az 6 değer varsa en büyük değerin artmasının çeyrekler açıklığını değiştirmediğini ispatlar. Dördüncü kısım ortalama mutlak sapmayı tanımlar. Sık görülen hatalar şunlardır: açıklığı iki sayı olarak vermek ve çeyrekleri açıklığın dörtte bir noktaları sanmak. Diğerleri, tek sayıda değer içeren bir listenin yarılarında ortancayı da saymak ve aritmetik ortalamadan işaretli farkları toplayıp 0 bulmaktır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilerin açıklığını bulmak ve tek bir değerin onu neden değiştirebileceğini söylemek;
- değer sayısı tek ve çift olduğunda alt ve üst çeyreği bulmak;
- çeyrekler açıklığını bulmak ve aykırı değerlerin onu neden değiştirmediğini açıklamak;
- küçük verilerin ortalama mutlak sapmasını bulmak;
- uygun bir ölçüyle iki grubun yayılımını karşılaştırmak.

## Başlamadan önce

S8'deki aritmetik ortalamayı bilmeniz gerekir. Bölüm 3'ten [[data-median|ortanca]], [[measure-of-centre|merkezî eğilim ölçüsü]] ve [[outlier|aykırı değer]] kavramlarını bilmeniz gerekir. Bölüm 2'den [[dot-plot|nokta grafiği]] kavramını bilmeniz gerekir.
