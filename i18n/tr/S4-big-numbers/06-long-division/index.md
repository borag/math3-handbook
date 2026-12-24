---
title: Yazılı bölme
source: content/S4-big-numbers/06-long-division/index.md
source_hash: "60e928a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okul kütüphanesine 936 yeni kitap geldi. Kitaplar okulun 6 sınıfına gidecek ve her sınıf aynı sayıda kitap alacak. Canan, “Her sınıf kaç kitap alır?” diye soruyor.

Eren hızlı düşünüyor. “Her sınıf 100 kitap alır,” diyor. “Bu 600 kitap eder ve 336 kitap kalır.” Şimdiye kadar haklı ama 336 kitapla ne yapacağını bilmiyor.

Kim onluk taban blokları alıyor: 9 yüzlük, 3 onluk ve 6 birlik. Her sınıf için bir tane olmak üzere 6 tepsi koyuyor ve blokları paylaştırıyor. Sonunda her tepside 1 yüzlük, 5 onluk ve 6 birlik oluyor, @fig:s4-ldiv-opening içindeki gibi. “Her sınıf 156 kitap alır,” diyor.

::: figure fig:s4-ldiv-opening {fig=s4-ldiv-opening width=1}
6 tepsiye paylaştırılan, onluk taban bloklarıyla gösterilmiş 936. Her tepside 1 yüzlük, 5 onluk ve 6 birlik var, bu da 156 eder.
:::

Canan cevabı Bölüm 5'teki alt alta çarpmayla kontrol ediyor: $156 \times 6 = 936$. Demek ki eksik de yok, artan da yok.

Eren'in yolu iyi bir başlangıçtı. Her sınıfa 100 kitap verdi, sonra 50 kitap daha, sonra 6 kitap daha verebildi. Kim'in blokları da aynı işi yapıyor, her seferinde bir basamak. Bu bölümde Kim'in paylaştırmasını kâğıda yazmayı öğreneceksiniz. Bu yazılı yol 936 kitap için de işe yarar, $9072$ kitap için de.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- büyük bir sayıyı onluk taban blokları ile yüzlüklerden birliklere doğru paylaştırmak ve artanı bir sonraki basamağa çevirmek, örneğin 3 yüzlüğü 30 onluğa;
- büyük bir sayıyı tek basamaklı bir sayıya yazılı bölmeyle bölmek, örneğin $936 \div 6 = 156$;
- bir basamak paylaştırılamayacak kadar küçükse bölüme 0 yazmak, örneğin $816 \div 8 = 102$;
- bir bölmeyi çarpmayla kontrol etmek: bölüm çarpı bölen, artı kalan, bölüneni verir;
- iki basamaklı bir sayıya bölmek ve her rakamı bir tahminle bulmak, örneğin $936 \div 12 = 78$;
- bir hikâyede kalanın ne anlama geldiğine karar vermek.

## Başlamadan önce

Çarpım tablosundaki [[division|bölme]] işlemlerini biliyorsunuz (S3, Bölüm 6). Kalanlı bölme yapabiliyorsunuz, örneğin $14 \div 4 = 3 \text{ kalan } 2$. Kalanın bölenden küçük olduğunu da biliyorsunuz (S3, Bölüm 7). Alt alta çıkarma yapabiliyorsunuz (S2, Bölüm 6). Büyük sayıları alt alta çarpabiliyorsunuz (Bölüm 5), 10 ve 100 ile de çarpabiliyorsunuz (Bölüm 4).

::: note {for=parents}
Bu bölüm, bölmenin yazılı yöntemini onluk taban blokları ile paylaştırmadan kurar. Çocuk önce yüzlükleri paylaştırır, artan yüzlükleri onluklara çevirir, onlukları paylaştırır ve böyle devam eder. Yazılı bölme bu paylaştırmanın kaydıdır. Yazılı çalışmanın her adımı bir anlam kazanana kadar çocuğun blokları ya da çizimleri kullanmasına izin verin. İki nokta özen ister: bir basamak paylaştırılamayacak kadar küçük olduğunda bölüme yazılan 0 ve bölen iki basamaklı olduğunda her rakamın seçimi. Her bölme bir çarpma kontrolüyle biter. Türkiye'de okulda bölen sağa, bölüm de bölenin altına yazılır. Bu kitap böleni sola, bölümü üste yazar. Adımlar ve sonuç aynıdır. Çocuk ödevinde okulun düzenini kullansın.
:::
