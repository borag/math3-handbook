---
title: Çarpımları tahmin etmek
source: content/S4-big-numbers/11-estimate-then-compute/02-est4-products.md
source_hash: "c64abb1b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi @fig:est4-opening içindeki salona dönelim: 38 sıra var ve her sırada 24 koltuk var. $38 \times 24$ çarpımını iki yolla tahmin edebilirsiniz.

## İki çarpımın arasında bir çarpım

38, 30 ile 40 arasındadır. 24, 20 ile 30 arasındadır. Bu yüzden koltuklar iki dikdörtgenin arasına sığar. @fig:est4-between içindeki resme bakın.

::: figure fig:est4-between {fig=s4-est4-between width=0.7}
Köşesi aynı olan üç dikdörtgen. 30'a 20'lik dikdörtgen (600), 38'e 24'lük dikdörtgenin (912) içine sığar. O da 40'a 30'luk dikdörtgenin (1200) içine sığar.
:::

30'a 20'lik dikdörtgende $30 \times 20 = 600$ kare vardır. Bu dikdörtgen, 38'e 24'lük dikdörtgenin içine sığar. 38'e 24'lük dikdörtgen de 40'a 30'luk dikdörtgenin içine sığar ve onda $40 \times 30 = 1200$ kare vardır. Demek ki $38 \times 24$, 600'den büyük ve 1200'den küçüktür.

::: proposition prop:est4-between (Bir çarpım iki çarpımın arasındadır)
Bir çarpımdaki iki sayıyı da küçültürseniz çarpım küçülür. İki sayıyı da büyütürseniz çarpım büyür. Bu yüzden $30 \times 20 = 600$, $38 \times 24$'ten küçüktür ve $40 \times 30 = 1200$, $38 \times 24$'ten büyüktür.
:::

::: proof (Neden işe yarar)
Bir çarpım, S3, Bölüm 9'daki gibi, bir dikdörtgendeki karelerin sayısıdır. @fig:est4-between içinde 30'a 20'lik dikdörtgen, 38'e 24'lük dikdörtgenin içine sığar, bu yüzden daha az karesi vardır. 38'e 24'lük dikdörtgen de 40'a 30'luk dikdörtgenin içine sığar, bu yüzden ondan daha az karesi vardır. Biri ötekinden hem daha dar hem daha alçak olan her iki dikdörtgen için aynısı geçerlidir.
:::

600 ve 1200 çarpımları kesindir ama birbirinden uzaktır. Eren'in cevabı olan 912 bu ikisinin arasındadır. Canan'ın cevabı olan 9120 arasında değildir, bu yüzden yanlıştır.

## Her sayıyı yuvarlayın

Daha yakın bir tahmin için her sayıyı en yakın onluğa yuvarlayın: 38, 40'a yakındır ve 24, 20'ye yakındır. O zaman $40 \times 20 = 800$ olur, Kim'in bulduğu gibi. Kesin çarpım 912'dir.

Daha büyük sayılarda her sayıyı, 0 olmayan tek bir rakamı kalacak biçimde yuvarlayın. O zaman Bölüm 4'teki gibi çarpmayı kafanızdan yapabilirsiniz.

::: example ex:est4-product (Büyük bir çarpımı tahmin edin)
Bir kamyon 27 kutu taşıyor. Her kutuda 4836 çivi var. Kamyon yaklaşık kaç çivi taşıyor?

*Cevap.* 4836, 5000'e yakındır ve 27, 30'a yakındır. Bu yüzden kamyon yaklaşık $5000 \times 30 = 150\,000$ çivi taşır. Kesin çarpım $4836 \times 27 = 130\,572$'dir.
:::

Tahmin, son rakamlarında kesin çarpıma yakın değildir. Ama cevabın 6 basamaklı olduğunu ve $100\,000$ civarında olduğunu gösterir. Cevap $13\,000$ değildir ve bir milyon da değildir.

::: pitfall pit:est4-count-zeros (Bütün sıfırları sayın)
Eren $5000 \times 30$ çarpımını tahmin ediyor. $5 \times 3 = 15$ buluyor ve $15\,000$ yazıyor. Ama 5000'in üç sıfırı, 30'un bir sıfırı var. Bu yüzden 15'in dört sıfırı olmalı: $5000 \times 30 = 150\,000$. Sıfırların sayısı yanlış olursa tahmin on kat fazla ya da on kat az çıkar.
:::

::: check chk:est4-products
1. $47 \times 33$, onlukların hangi iki çarpımı arasındadır?
2. Her sayıyı en yakın onluğa yuvarlayarak $47 \times 33$ çarpımını tahmin edin.
3. $612 \times 48$ çarpımını tahmin edin.
:::
