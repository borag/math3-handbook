---
title: Alt alta çarpma
source: content/S4-big-numbers/05-long-multiplication/index.md
source_hash: "421ea900"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okul salonunun zemini yeni kare karolarla kaplandı. Canan, Eren ve Kim bir duvar boyunca karoları sayıyor: 46 karo var. Öteki duvar boyunca 25 karo var. “Zeminde kaç karo var?” diye soruyor Canan. @fig:s4-lmul-opening içindeki resme bakın.

::: figure fig:s4-lmul-opening {fig=s4-lmul-opening width=1}
Salonun zemini: bir yönde 46 karo, öteki yönde 25 karo. Her on karodan sonra daha kalın bir çizgi var. Eren'in bir cevabı, Kim'in başka bir cevabı var.
:::

Zeminde kırk altışar karoluk 25 satır var, bu yüzden cevap $46 \times 25$'tir. Eren iki sayıyı alt alta yazıyor. $46 \times 5 = 230$ ve $46 \times 2 = 92$ buluyor, sonra bunları topluyor: $230 + 92 = 322$. Kim 1150 buluyor.

Canan zemine bir kez daha bakıyor. “Kalın çizgilere bakın,” diyor. “20'den fazla satır var ve her satırda 40'tan fazla karo var. 40 karoluk 20 satır 800 karo eder. Yani zeminde 800'den fazla karo var ve 322 çok küçük.”

Canan haklı ve Kim'in cevabı doğru. Ama Eren'in yolu neredeyse doğru yol. Eren küçük bir hata yaptı. Birçok öğrenci de aynı hatayı yapar. Bu bölümde büyük sayıları kâğıt üzerinde çarpmayı ve her adımın neden işe yaradığını öğreneceksiniz. Bölümün sonunda Eren'in hatasını kendiniz bulabileceksiniz.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- üç ya da dört basamaklı bir sayıyı bir basamaklı bir sayıyla alt alta çarpmak, örneğin $3 \times 246 = 738$;
- iki basamaklı iki sayıyı dört parçalı bir ızgarayla çarpmak, örneğin $24 \times 15 = 360$;
- iki basamaklı iki sayıyı alt alta çarpma yöntemiyle çarpmak, örneğin $46 \times 25 = 1150$;
- alt alta çarpmanın ikinci satırının neden 0 ile bittiğini söylemek;
- üç ya da dört basamaklı bir sayıyı iki basamaklı bir sayıyla çarpmak, örneğin $4836 \times 27 = 130\,572$;
- bir çarpımı bir tahminle ve iki çarpanın yerini değiştirerek kontrol etmek.

## Başlamadan önce

Çarpım tablolarını biliyorsunuz (S3, Bölüm 3 ve 5). İki basamaklı bir sayıyı bir basamaklı bir sayıyla ızgarayla ve alt alta çarpabiliyor, yeni onlukları elde olarak aktarabiliyorsunuz (S3, Bölüm 8). [[factor|Çarpanların]] yerini değiştirebileceğinizi biliyorsunuz: $3 \times 4 = 4 \times 3$ (S3, Bölüm 4). Kareli kâğıt üzerinde bir dikdörtgenin alanını bulabiliyorsunuz (S3, Bölüm 9). Bu kitapta 10, 100 ve 1000 ile çarptınız. Onlukları onluklarla da çarptınız, örneğin $30 \times 40 = 1200$ (Bölüm 4). Büyük sayıları alt alta toplayabiliyorsunuz (S2, Bölüm 4).

::: note {for=parents}
Bu bölüm, yazılı çarpma yöntemini bir dikdörtgen resminden yola çıkarak kurar. Çocuk önce büyük bir sayıyı basamaklarına ayırır ve her basamağı bir basamaklı bir sayıyla çarpar, tıpkı S3'te olduğu gibi. Sonra $46 \times 25$'teki iki sayıyı da onluklara ve birliklere ayırır. Dikdörtgeni de çarpımları 800, 120, 200 ve 30 olan dört parçaya ayırır. Alt alta çarpma bu parçaları iki satıra yerleştirir: $46 \times 5 = 230$ ve $46 \times 20 = 920$. Sık yapılan hata, Eren'in yaptığı gibi ikinci satıra 92 yazmaktır. 25'teki 2, 2 onluktur, bu yüzden satır 920 olur ve 0 birler basamağının yerini tutar. Her ikinci satırda çocuğa “Bu 2'nin değeri nedir?” diye sorun. Hızlı bir tahmin de yardımcı olur: $46 \times 25$, $40 \times 20 = 800$'den büyüktür, bu yüzden 322 doğru olamaz.
:::
