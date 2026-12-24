---
title: Her basamak için bir rakam
source: content/S4-big-numbers/06-long-division/03-ldiv-zeros.md
source_hash: "8be3c564"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazen bir basamak paylaştırmak için çok küçüktür. O zaman her tepsiye o basamaktan hiçbir şey düşmez ve bunu göstermek için bölüme bir 0 gerekir. Bu 0'ı unutmak kolaydır.

## Bölümde bir 0

$816 \div 8$ işlemini bulun. @fig:s4-ldiv-zeros (a) içindeki resme bakın.

1. 8 yüzlük 8 tepsiye paylaştırılınca her tepsiye 1 yüzlük düşer. 1'i 8'in üstüne yazın. Çarpın: 8. Çıkarın: 0.
2. 1'i aşağı indirin: 1 onluğumuz var. Bir onluk 8 tepsi için çok azdır, bu yüzden her tepsiye 0 onluk düşer. 0'ı 1'in üstüne yazın.
3. 6'yı aşağı indirin: 16 birliğimiz var. $16 \div 8 = 2$. 2'yi 6'nın üstüne yazın. Çarpın: 16. Çıkarın: 0.

Bölüm 102'dir. Her tepsiye 1 yüzlük, 2 birlik düşer, hiç onluk düşmez.

::: figure fig:s4-ldiv-zeros {fig=s4-ldiv-zeros width=0.85}
Bölümünde 0 olan iki yazılı bölme. (a) $816 \div 8 = 102$. (b) $1236 \div 4 = 309$. 0, paylaştırılamayacak kadar küçük kalan bir basamağın yerini tutar.
:::

@fig:s4-ldiv-zeros içinde 0'lı adım kısadır: 1 onluk paylaştırmak için çok azdır, bu yüzden üste 0 yazarız ve hemen sıradaki rakamı aşağı indiririz. Resimde 16, 816'nın altında tek bir satırdır.

::: example ex:ldiv-1236 (Dört basamağın ortasında bir 0)
@fig:s4-ldiv-zeros (b) içindeki gibi $1236 \div 4$ işlemini bulun. 1 binlik 4 için çok azdır, bu yüzden 12 yüzlükle başlayın. $12 \div 4 = 3$: 3'ü 2'nin üstüne yazın, hiçbir şey artmaz. 3'ü aşağı indirin: 3 onluk 4 için çok azdır, bu yüzden 3'ün üstüne 0 yazın. 6'yı aşağı indirin: 36 birlik var ve $36 \div 4 = 9$. Demek ki $1236 \div 4 = 309$.
:::

::: proposition prop:ldiv-zero (Her basamak için bir rakam)
Bölümün ilk rakamından sonra, bölünenin her rakamının üstüne bir rakam yazın. Elinizdeki sayı bölenden küçükse bu rakam 0'dır.
:::

::: proof (Neden işe yarar)
Bölümün her rakamı bir basamağın payıdır. Bir basamakta bütün tepsilere yetecek kadar blok yoksa her tepsiye o basamaktan hiçbir şey düşmez, bu yüzden o basamağın rakamı 0'dır. 0, öbür rakamları kendi basamaklarında tutar. @fig:s4-ldiv-ben-zero (b) içindeki gibi 1 rakamı 1 onluğu değil, 1 yüzlüğü göstermelidir.
:::

## Eren 0'ı unutuyor

::: pitfall pit:ldiv-lost-zero (Bir basamağı atlamayın)
Eren $816 \div 8 = 12$ buluyor. @fig:s4-ldiv-ben-zero (a) içindeki resme bakın. 1'i 8'in üstüne yazdı. Sonra 1 onluk çok az olduğu için onu atladı ve 2'yi 1'in yanına yazdı. Oysa her tepsiye 1 yüzlük, 0 onluk ve 2 birlik düşer, bu da 102 eder. Hızlı bir kontrol hatayı gösterir: $12 \times 8 = 96$ ve 96, 816'dan çok uzaktır.
:::

::: figure fig:s4-ldiv-ben-zero {fig=s4-ldiv-ben-zero width=1}
(a) Eren'in $816 \div 8$ işlemi: bulduğu 12 bölümünün onlar basamağı yok. (b) Bloklar: 8 tepsinin her birinde 1 yüzlük ve 2 birlik var, hiç onluk yok. Bu da 102 eder.
:::

İyi bir alışkanlık bu hatayı önler. Başlamadan önce bölümün ilk rakamının hangi basamağa geldiğini bulun. $816 \div 8$ işleminde ilk rakam yüzler basamağının üstüne gelir, bu yüzden bölüm üç basamaklıdır: yüzler, onlar ve birler. $1236 \div 4$ işleminde de ilk rakam yüzler basamağının üstüne gelir, bu yüzden 309 üç basamaklıdır.

::: example ex:ldiv-920 (Sonda bir 0)
$920 \div 4$ işlemini bulun. $9 \div 4 = 2$ ve 1 artar. 2'yi aşağı indirin: $12 \div 4 = 3$ ve hiçbir şey artmaz. 0'ı aşağı indirin: 0 birliğimiz var ve $0 \div 4 = 0$. 0'ı 0'ın üstüne yazın. Demek ki $920 \div 4 = 230$ olur, 23 değil. Sondaki 0 da bir basamaktır.
:::

::: check chk:ldiv-zeros
1. $618 \div 6$ işlemini bulun.
2. $2436 \div 4$ işlemini bulun. Bölüm kaç basamaklıdır?
3. Eren $840 \div 7 = 12$ buluyor. Hatasını bulun ve doğru bölümü bulun.
:::
