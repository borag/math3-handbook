---
title: Büyük sayıları karşılaştırmak ve sıralamak
source: content/S4-big-numbers/02-reading-big-numbers/05-grp-compare.md
source_hash: "28013b6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Büyük sayıları karşılaştırmak için yine basamakları kullanırız.

## Basamak sayısı fazla olan sayı büyüktür

$98\,765$ ile $102\,345$'ten hangisi büyüktür? Birinci sayının rakamları büyük ama sayı yalnızca beş basamaklıdır. İkinci sayının altı rakamı vardır. İki sayıya @fig:s4-grp-more-digits içindeki sayı doğrusunda bakın.

::: figure fig:s4-grp-more-digits {fig=s4-grp-more-digits width=1}
0'dan $200\,000$'e kadar bir sayı doğrusu. Beş basamaklı bütün sayılar $100\,000$'den küçüktür. Altı basamaklı bütün sayılar $100\,000$'den başlar. Bu yüzden $98\,765$, $102\,345$'in solundadır.
:::

::: proposition prop:grp-more-digits (Basamak sayısı fazla olan sayı büyüktür)
0 ile başlamayan iki doğal sayı alın. Bir sayının basamak sayısı ötekinden fazlaysa, o sayı daha büyüktür.
:::

::: proof (Neden işe yarar)
Beş basamaklı her sayı en çok $99\,999$'dur, yani $100\,000$'den küçüktür. Altı basamaklı her sayı en az $100\,000$'dir. Bu yüzden @fig:s4-grp-more-digits içindeki gibi, sayı doğrusunda altı basamaklı her sayı beş basamaklı her sayının sağındadır. Aynı durum herhangi iki uzunluk için de geçerlidir: basamak sayısı fazla olan sayının, kısa sayıda bulunmayan bir basamakta bir rakamı vardır.
:::

::: pitfall pit:grp-first-digit (Önce rakamları sayın)
Kim, $98\,765$ ile $102\,345$'i karşılaştırıyor. İlk rakamlara, 9 ile 1'e bakıyor ve $98\,765$'in daha büyük olduğunu söylüyor. Ama ilk rakamlar aynı basamakta değil. 9'un değeri $90\,000$, 1'in değeri $100\,000$'dir. Önce rakamları sayın ya da sayıları sağdan hizalayın.
:::

## Basamak sayısı aynıysa soldan karşılaştırın

Canan ile Eren bir ay boyunca attıkları adımları sayıyor. Canan'ın $346\,012$ adımı, Eren'in $345\,678$ adımı var. İki sayının da altı rakamı var. @fig:s4-grp-compare içindeki gibi, onları aynı tabloya alt alta yazın.

::: figure fig:s4-grp-compare {fig=s4-grp-compare width=1}
Canan'ın $346\,012$ sayısı, Eren'in $345\,678$ sayısının üstünde. Soldan bakınca yüz binlikler aynı, on binlikler de aynı. Aynı olmayan ilk basamak binliklerdir: 6, 5'ten büyüktür.
:::

Soldan, en büyük basamaktan başlayın. Yüz binlikler 3 ve 3: aynı. On binlikler 4 ve 4: aynı. Binlikler 6 ve 5. Burada sayılar aynı değildir ve $6 > 5$. Demek ki $346\,012 > 345\,678$ ve Canan'ın adım sayısı daha fazladır.

Öbür basamaklar neden önemli değil? Canan'ın en az $346\,000$ adımı var. Eren'in adımları $346\,000$'den azdır, çünkü onun ilk üç rakamı 345'tir. Sağdaki basamakların toplam değeri bin etmez.

::: example ex:grp-compare (Hangisi büyük?)
$5\,090\,300$ ile $5\,089\,999$ arasına $>$ ya da $<$ koyun.

*Cevap.* İkisinin de yedi rakamı var. Milyonlar 5 ve 5, aynı. Yüz binlikler 0 ve 0, aynı. On binlikler 9 ve 8 ve $9 > 8$. Bu yüzden $5\,090\,300 > 5\,089\,999$. Sağdaki çok sayıda 9 önemli değildir.
:::

## Büyük sayıları sıralamak

Birkaç sayıyı sıralamak için onları ikişer ikişer karşılaştırın. @fig:s4-grp-order bir sayı doğrusunda dört kasabayı gösteriyor. A kasabasında $45\,230$, B kasabasında $54\,320$, C kasabasında $45\,032$, D kasabasında $50\,400$ kişi yaşıyor.

::: figure fig:s4-grp-order {fig=s4-grp-order width=1}
$40\,000$'den $60\,000$'e kadar bir sayı doğrusunda dört kasaba. Soldan: C ($45\,032$), A ($45\,230$), D ($50\,400$), B ($54\,320$).
:::

::: example ex:grp-order (Kasabaları sıralayın)
Dört kasabayı en küçükten en büyüğe doğru sıralayın.

*Cevap.* Dört sayının da beş rakamı var, o hâlde on binliklere bakın. A ile C'nin 4 on binliği, B ile D'nin 5 on binliği var. Bu yüzden A ile C en küçük ikisidir. A ile C için binlikler 5 ve 5, aynı; yüzlükler ise 2 ve 0. Demek ki C, A'dan küçüktür. B ile D için binlikler 4 ve 0, yani D, B'den küçüktür. Sıra, doğrudaki gibi C, A, D, B'dir.
:::

## Oyun: En büyük sayı

İki ya da üç oyuncu için bir oyun. Üzerinde 0'dan 9'a kadar rakamlar yazılı on kart gerekir. Her oyuncu için de @fig:s4-grp-game içindeki gibi altı basamaklık bir tahta gerekir.

1. Kartları karıştırın ve ters çevirip koyun.
2. Sırayla oynayın. Bir kart çevirin. Her oyuncu rakamı tahtada boş bir basamağa yazar. Rakamı sonra başka yere taşıyamazsınız.
3. Kartı geri koyun ve kartları yeniden karıştırın. Altı basamak da dolana kadar oynayın.
4. Her oyuncu sayısını sesli okur. En büyük sayıyı yazan turu kazanır.

::: figure fig:s4-grp-game {fig=s4-grp-game width=0.9}
(a) Bir turda çıkan altı rakam. (b) Bu rakamlarla yapılabilecek en büyük sayı, $975\,310$: rakamlar en büyükten en küçüğe doğru dizilir.
:::

9 en soldaki basamağa gider, çünkü o basamağın değeri en büyüktür. 0 ise en sağdaki basamağa gider. Peki 6, soldaki basamaklardan birine yazılacak kadar büyük mü? Yeni bir oyunda en küçük sayıyı yapmaya çalışın. 0 en başa yazılamaz.

::: check chk:grp-compare
1. $99\,999$ ile $100\,001$'den hangisi büyüktür? Neden?
2. $703\,519$ ile $730\,159$ arasına $>$ ya da $<$ koyun.
3. En küçükten başlayarak sıralayın: $62\,500$, $26\,500$, $65\,200$, $56\,200$.
:::
