---
title: Bölümü tahmin etmek
source: content/S4-big-numbers/11-estimate-then-compute/03-est4-quotients.md
source_hash: "87899be8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bölümü tahmin etmek için bölenin çarpım tablosunu ve 10, 100 ve 1000 sayılarını kullanırsınız. Böylece kâğıt üzerinde bölmeden önce cevabın ne kadar büyük olduğunu bilirsiniz.

## İki yüzlük arasında

Okul 6 sınıf için 936 elma alıyor. Her sınıf kaç elma alır? Bölmeden önce $936 \div 6$ işleminin sonucunu @fig:est4-quotient içindeki sayı doğrusuyla tahmin edin.

::: figure fig:est4-quotient {fig=s4-est4-quotient width=0.9}
0'dan 1200'e bir sayı doğrusu. İşaretler $6 \times 100 = 600$ ve $6 \times 200 = 1200$ değerlerini gösterir ve 936 bunların arasındadır. 936'ya yakın olan $6 \times 150 = 900$'dür.
:::

Doğru üzerinde $6 \times 100 = 600$ ve $6 \times 200 = 1200$'dür. 936 sayısı 600 ile 1200 arasındadır. Demek ki her sınıf 100'den fazla, 200'den az elma alır. Bölümün 3 basamağı vardır ve ilk rakamı 1'dir.

Daha yakın bir tahmin için 936'ya yakın, 6 ile yapılan bir çarpım arayın. $6 \times 150 = 900$ olduğundan her sınıf yaklaşık 150 elma alır. Kâğıt üzerinde, Bölüm 6'daki gibi, $936 \div 6 = 156$ bulunur.

::: example ex:est4-quotient (Önce tahmin edin, sonra bölün)
\(a) $1236 \div 4$ ve (b) $9072 \div 36$ işlemlerinin sonuçlarını tahmin edin. Sonra kesin bölümlerle kontrol edin: $1236 \div 4 = 309$ ve $9072 \div 36 = 252$.

*Cevap.* (a) $4 \times 300 = 1200$ ve bu sayı 1236'ya yakındır. Bölüm yaklaşık 300'dür ve 309 uyar. (b) 9072 sayısı 9000'e yakındır ve $36 \times 250 = 9000$'dir, çünkü $4 \times 250 = 1000$ ve 36 sayısı $9 \times 4$'tür. Bölüm yaklaşık 250'dir ve 252 uyar.
:::

\(b) işleminde böleni yuvarlak bir sayıya da çevirebilirsiniz: 36 sayısı 40'a yakındır ve $9000 \div 40$ işleminin sonucu 200'den biraz fazladır. İki tahmin de bölümün 3 basamaklı olduğunu gösterir.

## Kaç basamaklı?

Bir tahmin, bölümün kaç basamaklı olduğunu söyler. Bu, yazılı bölmede sık yapılan bir hatayı bulur.

Eren $816 \div 8$ işlemini yapıyor ve 12 buluyor. Tahmin: $8 \times 100 = 800$ ve bu sayı 816'ya yakındır. Bölüm yaklaşık 100'dür. Bu bölüm 3 basamaklıdır, 12 ise yalnızca 2 basamaklı. Eren işlemine yeniden bakıyor. 8 yüzlükten sonra 1 onluğu kalmış ve 1 onluk 8'den küçüktür. Onlar basamağına 0 yazmamış. Demek ki $816 \div 8 = 102$'dir.

::: pitfall pit:est4-lost-zero (Bölümde kaybolan sıfır)
Yazılı bölmenin bir adımı 0 verirse, 0'ı bölüme yazmalısınız. Yazmazsanız öbür rakamlar yanlış basamaklara kayar ve bölüm on kat küçük çıkar. Önce tahmin edin ve tahminin basamaklarını sayın.
:::

::: check chk:est4-quotients
1. $872 \div 4$ bölümü hangi iki yüzlük arasındadır?
2. $2416 \div 8$ işleminin sonucunu tahmin edin. Eren 32 buluyor. Doğru mu?
3. $4940 \div 52$ işleminin sonucunu tahmin edin.
:::
