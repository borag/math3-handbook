---
title: "Kaç kare kaplar? Dikdörtgenin alanı"
source: content/S7-shapes-area-and-volume/06-area-of-rectangles/index.md
source_hash: "928c2de0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren'in büyükannesi küçük odasına yeni halı döşetmek istiyor. Dükkân, kenarı 50 cm olan kare halı karoları satıyor. Oda 3 m uzunluğunda ve 2.5 m genişliğinde. “Kaç karo gerekiyor?” diye soruyor. Canan, Eren ve Kim zemini ölçüyor ve kareli kâğıda zeminin planını çiziyor. @fig:arect-opening içindeki resme bakın.

::: figure fig:arect-opening {fig=s7-arect-opening width=0.9}
(a) Halı karolarıyla kaplı oda zemini, 3 m'ye 2.5 m. (b) 50 cm'lik dört karo, kenarı 1 m olan bir kare oluşturur.
:::

Kim uzun duvar boyunca sayıyor. Her karo yarım metre, bu yüzden 3 m için 6 karo gerekir. Eren kısa duvar boyunca sayıyor: 2.5 m için 5 karo gerekir. “Her sırada 6 karo olan 5 sıra var, yani 30 karo,” diyor Canan. Sonra Eren dört karoyu zeminde yan yana getiriyor. Karolar kenarı 1 m olan bir kare oluşturuyor. “Öyleyse 30 karo, kenarı 1 m olan $30 \div 4 = 7.5$ karenin kapladığı zemini kaplar,” diyor Eren. Kim iki uzunluğu çarpıyor: $3 \times 2.5 = 7.5$. Sayılar aynı çıkıyor.

S3'te [[area|alanı]] bulmak için bir [[rectangle|dikdörtgeni]] kaplayan kareleri saydınız, sonra satır sayısını bir satırdaki kare sayısıyla çarptınız. Bu bölümde kenarlar ondalık gösterim ya da kesir olduğunda da uzunluğu genişlikle çarpacaksınız. Zeminler, tarlalar ve ülkeler için daha büyük alan birimleri kullanacaksınız. Alandan eksik bir kenarı ve dikdörtgenlerden oluşan şekillerin alanını bulacaksınız. Sonunda, çevresinin uzunluğu aynı olan iki şeklin alanlarının farklı olabileceğini göreceksiniz.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- kenar uzunlukları doğal sayı, ondalık gösterim ya da kesir olan bir dikdörtgenin alanını uzunluk çarpı genişlik ile bulmak;
- milimetrekare, santimetrekare, metrekare, hektar ve kilometrekare arasında dönüşüm yapmak;
- bir posta pulu, bir oda, bir çiftlik ya da bir ülke için uygun bir alan birimi seçmek;
- alanından ve diğer kenarından bir dikdörtgenin eksik kenarını bulmak;
- dikdörtgenlerden oluşan bir şeklin alanını, parçaları toplayarak ya da bir parçayı çıkararak bulmak;
- alanı şeklin çevresinin uzunluğundan ayırt etmek ve çevresinin uzunluğu belli olan dikdörtgenler içinde alanı en büyük olanı bulmak.

## Başlamadan önce

Bir şeklin alanının, onu kaplayan karelerin sayısı olduğunu biliyorsunuz (S3, Bölüm 9). Kenarları tam santimetre olan bir dikdörtgen için alan, uzunluk çarpı genişliktir ve santimetrekare cinsindendir. Ondalık gösterimlerle (S6, Bölüm 5) ve kesirlerle (S5, Bölüm 9) çarpma, ondalık gösterimlerle bölme yapabilirsiniz (S6, Bölüm 6). 1 m'nin 100 cm, 1 km'nin 1000 m olduğunu biliyorsunuz (S6, Bölüm 8). Bölüm 1'de [[right-angle|dik açıyı]], Bölüm 3'te şekil ailesindeki dikdörtgeni ve kareyi öğrendiniz. Yanınızda kareli kâğıt, cetvel, makas ve bir metre çubuğu bulundurun.

::: note {for=parents}
Bu bölümde alan, saymaktan hesaplamaya geçer. Çocuk her uzunluk için uzunluk çarpı genişliği kullanır, alan birimleri arasında dönüşüm yapar ve alandan geriye doğru giderek bir kenarı bulur. Sık görülen bir hata, kare birimleri uzunluk birimlerinin çarpanıyla dönüştürmektir: 1 m, 100 cm'dir ama 1 m², 100 cm² değil, $100 \times 100 = 10\,000$ cm²'dir. Bir başka hata, alanı bir şeklin çevresinin uzunluğuyla karıştırmaktır. Çocuktan ikisini de çizmesini isteyin: alanı için şeklin içindeki kareleri, çevresinin uzunluğu için kenarını saran bir ipi. Evde birlikte bir masayı, bir kapıyı ya da bir odayı ölçün ve alanını metrekare cinsinden bulun.
:::
