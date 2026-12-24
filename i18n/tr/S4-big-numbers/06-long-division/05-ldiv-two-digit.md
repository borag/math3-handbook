---
title: İki basamaklı bir sayıya bölün
source: content/S4-big-numbers/06-long-division/05-ldiv-two-digit.md
source_hash: "025fb22e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölen iki basamaklı olduğunda dört adım aynı kalır. Yalnızca ilk adım daha zordur: 12'nin ya da 36'nın çarpım tablosunu ezbere bilmezsiniz. Her rakamı bulmanın iki yolu var. Bölenin çarpım tablosunu yazabilirsiniz ya da tahmin edip sonra deneyebilirsiniz.

## Bölenin çarpım tablosunu yazın

Bir okulda 936 sandalye var ve her sıraya 12 sandalye konuyor. Kaç sıra olur? $936 \div 12$ işlemi gerekiyor. Önce Kim, @fig:s4-ldiv-936x12 (a) içindeki 12'nin çarpım tablosunu yazıyor. Her seferinde 12 ekliyor: 12, 24, 36 ve böyle 108'e kadar.

::: figure fig:s4-ldiv-936x12 {fig=s4-ldiv-936x12 width=0.85}
$936 \div 12$. (a) $9 \times 12 = 108$ çarpımına kadar 12'nin çarpım tablosu. Bölmede kullanılan iki çarpım işaretli. (b) Yazılı bölme: $936 \div 12 = 78$.
:::

Şimdi @fig:s4-ldiv-936x12 (b) içindeki gibi bölüyor.

1. 9 yüzlük 12 için çok azdır, bu yüzden 9'un üstüne rakam yazılmaz. 93 onlukla başlayın.
2. Tabloda 84, 93'ten büyük değildir ama 96, 93'ten büyüktür. Bu yüzden rakam 7'dir. 7'yi 3'ün üstüne yazın. Çarpın: $7 \times 12 = 84$. Çıkarın: $93 - 84 = 9$.
3. 6'yı aşağı indirin: 96 birlik. Tabloya göre $8 \times 12 = 96$. 8'i 6'nın üstüne yazın. Çıkarın: 0.

Böylece $936 \div 12 = 78$ olur ve okulda 78 sıra vardır. Kontrol: $78 \times 12 = 156 + 780 = 936$.

## Tahmin edin, sonra deneyin

Bir tablo yazmak zaman alır. Başka bir yol, her rakamı tahmin edip sonra denemektir. 93 onluğu 12'ye paylaştırmak için 12'yi yaklaşık 10 sayın: 93'ü 10'a paylaştırınca yaklaşık 9 düşer. Sonra tahmini @fig:s4-ldiv-tries içindeki gibi deneyin.

::: figure fig:s4-ldiv-tries {fig=s4-ldiv-tries width=1}
$936 \div 12$ işleminin ilk rakamı için üç deneme. 9 ve 8, 93'ten büyük çarpımlar verir. 7, 84 verir ve artan 9, 12'den küçüktür, bu yüzden rakam 7'dir.
:::

9 tahmini $9 \times 12 = 108$ verir. Bu 93'ten büyüktür, bu yüzden 9 çok büyüktür. 8 tahmini 96 verir, o da hâlâ çok büyüktür. 7 tahmini 84 verir ve $93 - 84 = 9$ olur. Artan 9, 12'den küçüktür, bu yüzden 7 uygundur.

::: proposition prop:ldiv-digit (Doğru rakam)
Bölümün bir rakamı, iki koşul sağlandığında doğrudur. Rakamın bölenle çarpımı elinizdeki sayıdan büyük değildir. Çıkarmadan sonra artan da bölenden küçüktür.
:::

::: proof (Neden işe yarar)
Çarpım, dağıttığımız blokların sayısıdır ve elimizdeki bloklardan fazlasını dağıtamayız. Bu yüzden çarpım sayıdan büyük değildir. Artan, geriye kalan bloklardır. Artan bölen kadar büyük olsaydı her tepsiye bir tane daha verilebilirdi ve rakam çok küçük olurdu. Bu yüzden @fig:s4-ldiv-tries içindeki gibi iki koşulu da yalnızca bir rakam sağlar.
:::

## Dört basamaklı bir sayıyı iki basamaklı bir sayıya bölmek

::: example ex:ldiv-9072 (Tabloyla üç tur)
$9072 \div 36$ işlemini bulun. @fig:s4-ldiv-9072 içindeki resme bakın.

- 9 binlik 36 için çok azdır. 90 yüzlükle başlayın. 90'ın içinde 36, 2 kere vardır (72). 3 kere yoktur, çünkü 108 çok büyüktür. Bu yüzden 2 yazın. $90 - 72 = 18$.
- 7'yi aşağı indirin: 187 onluk. 180 sığar ve 216 çok büyüktür, bu yüzden 5 yazın. $187 - 180 = 7$.
- 2'yi aşağı indirin: 72 birlik. $72 = 2 \times 36$, bu yüzden 2 yazın. Artan 0'dır.

Böylece $9072 \div 36 = 252$ olur. Kontrol: $252 \times 36 = 1512 + 7560 = 9072$.
:::

::: figure fig:s4-ldiv-9072 {fig=s4-ldiv-9072 width=0.85}
$9072 \div 36$. (a) $9 \times 36 = 324$ çarpımına kadar 36'nın çarpım tablosu, bölmede kullanılan çarpımlar işaretli. (b) Yazılı bölme: $9072 \div 36 = 252$.
:::

::: pitfall pit:ldiv-guess-low (Bir tahmin çok küçük olabilir)
Eren 187 onluğu 36'ya bölüyor. 36'yı yaklaşık 40 sayıyor. 187'yi 40'a paylaştırınca yaklaşık 4 düşer. 4 yazıyor: $4 \times 36 = 144$ ve $187 - 144 = 43$. Ama 43, 36'dan büyüktür, bu yüzden bir 36 daha sığar. Rakam 4 değil, 5'tir. Bir tahminden sonra artana her zaman bakın.
:::

Tahmin size ilk denemeyi verir. Artan da yukarı mı aşağı mı gideceğinizi söyler. Çarpım çok büyükse bir eksiğini deneyin. Artan bölen kadar büyükse bir fazlasını deneyin.

::: check chk:ldiv-two-digit
1. $768 \div 12$ işlemini bulun. Önce 12'nin çarpım tablosunu yazın.
2. $925 \div 25$ işlemini bulun. Her rakamı tahmin edin, sonra deneyin.
3. $2604 \div 21$ işlemini bulun ve cevabınızı çarparak kontrol edin.
:::
