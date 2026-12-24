---
title: "Hangisi önce gelir? İşlem önceliği"
source: content/S4-big-numbers/07-which-comes-first/index.md
source_hash: "fe5b4e7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren okul şenliğine gidiyor. 5 tane tek çıkartma alıyor. Sonra 3 paket çıkartma alıyor, her pakette 4 çıkartma var. @fig:s4-ord-opening içindeki resme bakın.

::: figure fig:s4-ord-opening {fig=s4-ord-opening width=1}
Eren'in çıkartmaları. Solda 5 tek çıkartma var. Sağda 3 paket var, her pakette 4 çıkartma.
:::

Eren çıkartmalarının sayısını tek bir satırda yazıyor: $5 + 3 \times 4$. Canan bunu soldan sağa doğru hesaplıyor. “Beş ile üç sekiz eder, sekiz çarpı dört de 32 eder,” diyor. Kim ise resimdeki çıkartmaları sayıyor. “Ben 17 tane sayıyorum,” diyor. Sayılardan ve işaretlerden oluşan tek bir satır iki cevap veriyor. İkisi birden haklı olamaz.

Kim'in cevabı doğru: Eren'in 17 çıkartması var. Bu bölümde bunun nedenini ve parantezlerin işlem sırasını nasıl değiştirdiğini öğreneceksiniz.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- bir ifadenin neden tek bir değerinin olması gerektiğini söylemek;
- toplamadan ve çıkarmadan önce çarpmak ve bölmek;
- önce parantez içindeki kısmı hesaplamak;
- işaretler aynı türdense soldan sağa doğru hesaplamak, $20 - 5 - 3$ ve $24 \div 4 \times 2$ örneklerindeki gibi;
- iki adımlı bir hikâyeyi, gerektiğinde parantez kullanarak tek bir ifade olarak yazmak;
- hesap makinesi kullanmak ve onun bu sıraya uyup uymadığını anlamak.

## Başlamadan önce

Çarpım tablosunu ve bölme işlemlerini biliyorsunuz (S3, Bölüm 3'ten 6'ya kadar). İki adımlı bir hikâyeyi çözebilir ve onu şerit modeliyle çizebilirsiniz (S3, Bölüm 11). Sayı doğrusu üzerinde toplayabilir ve çıkarabilirsiniz (S2). Yanınızda birkaç sayma pulu ya da düğme bulundurun. Hesap makinesi son kısımda işinize yarar.

::: note {for=parents}
Bu bölümde çocuk işlem önceliğini öğrenir: önce parantez, sonra çarpma ve bölme, sonra toplama ve çıkarma; aynı türdeki işaretler ise soldan sağa doğru. Bu sıra bir anlaşmadır ama her parçasının bir nedeni vardır. Bölüm bu nedenleri sayma pulları ve şeritlerle gösterir. En sık yapılan hata her durumda soldan sağa doğru hesaplamaktır. Böylece $5 + 3 \times 4$ ifadesi 32 olur. İkinci bir hata, bütün toplamaları bütün çıkarmalardan önce yapmaktır. Böylece $20 - 5 + 3$ ifadesi 12 olur. Çocuktan ifade için bir hikâye anlatmasını ve cevabı hikâyeyle kontrol etmesini isteyin. Basit bir hesap makinesi soldan sağa doğru çalışır ve bu, birlikte konuşmaya değer bir konudur.
:::
