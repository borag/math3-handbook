---
title: Eksi çarpı eksi neden artı eder?
source: content/S10-integers-and-rational-numbers/05-multiplying-integers/index.md
source_hash: "c9d96f23"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir su deposundaki su sabit bir hızla boşalıyor. Su seviyesi her saat 4 cm düşüyor. Şu anda seviye 0 işaretinde. 3 saat sonra nerede olacak? 3 saat önce neredeydi? 3 saat sonra 12 cm daha aşağıda, $-12$'de olacak. Üç saat önce 12 cm daha yukarıda, 12'deydi. Leo saatlik değişimi $-4$ olarak, gelecekteki bir zamanı pozitif bir sayı, geçmişteki bir zamanı da negatif bir sayı olarak yazıyor. O hâlde “3 saat önce” $(-3) \times (-4)$ olur ve cevap 12'dir. Demek ki negatif bir sayının negatif bir sayıyla çarpımı pozitif bir sayıdır. @fig:imu-opening depoyu bir ölçek olarak gösteriyor.

::: figure fig:imu-opening {fig=s10-imu-opening width=0.55}
Su seviyesi her saat 4 cm düşer. 3 saat sonra seviye $3 \times (-4) = -12$ olur. Üç saat önce seviye $(-3) \times (-4) = 12$ idi.
:::

Pek çok kişi “eksi çarpı eksi artı eder” kuralını nedenini öğrenmeden ezberler. Bu bölüm nedenini açıklar. Önce negatif bir sayıyı bir doğal sayıyla tekrarlı toplama olarak çarpacaksınız. Sonra tekrarlı toplamanın cevaplayamadığı bir soruyla karşılaşacaksınız: $(-3) \times (-4)$ kaçtır? Cevap aritmetiğin özelliklerinden gelir. Bu özellikler bütün sayılar için geçerli olacaksa tek bir cevap mümkündür ve o da 12'dir. Su deposu hikâyesi de buna uyar, ama kuralları belirleyen özelliklerdir.

::: note {for=teachers}
Bu bölüm öğrencilerden işaret kurallarını kabul etmelerini istemez. Bu kuralların, öğrencilerin zaten güvendiği özelliklerden çıktığını gösterir. Bir doğal sayının negatif bir sayıyla çarpımı, doğal sayılarda olduğu gibi tekrarlı toplamadır. İlk çarpan negatif olduğunda değişme özelliği belirleyici olur. $0 \times a = 0$ kuralı ve $(-1) \times a = -a$ kuralı dağılma özelliğinden çıkar. Sonra dağılma özelliği $(-1) \times (-1) = 1$ olmasını zorunlu kılar ve genel kurallar da buradan çıkar. Su deposu örneğinde olduğu gibi örüntüler ve hikâyeler kuralları destekler ama onları ispatlamaz; metin de bunu söyler. Sık görülen hatalar, $(-2) \times (-5) = -10$ örneğindeki gibi toplama kurallarını çarpımlara uygulamak ve çıkarma işlemlerindeki eksi işaretlerini negatif çarpanlar olarak saymaktır. Öğrencilerden önce işareti, sonra büyüklüğü belirlemelerini isteyin. Wu [@wu2020] aynı ispatı daha ayrıntılı verir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- negatif bir sayıyı bir doğal sayıyla tekrarlı toplama olarak, sayı doğrusunda ve pullarla çarpmak;
- $0 \times a = 0$ ve $(-1) \times a = -a$ olduğunu dağılma özelliğiyle açıklamak;
- $(-1) \times (-1) = 1$ olduğunu ispatlamak ve $(-a) \times b = -(a \times b)$ ile $(-a) \times (-b) = a \times b$ kurallarını kullanmak;
- çok sayıda çarpanın çarpımının işaretini negatif çarpanların sayısından bulmak;
- değişim hızları, para ve sıcaklıklarla ilgili problemleri tam sayıların çarpımlarıyla çözmek.

## Başlamadan önce

Bölüm 1 ve 2'den [[integer-on-number-line|tam sayıları]] ve bir sayının [[opposite-number|ters işaretli sayısını]] bilmeniz gerekir. Bölüm 3 ve 4'ten toplama ve çıkarma kurallarını, ayrıca bir sayıyla toplandığında 0 veren tek bir sayı olduğunu bilmeniz gerekir. Ayrıca önceki kitaplardaki doğal sayılar, kesirler ve ondalık gösterimlerle çarpma konusunu ve değişme, birleşme ve dağılma özelliklerini bilmeniz gerekir.
