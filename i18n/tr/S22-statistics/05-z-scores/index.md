---
title: "z puanları ve yüzdelikler"
source: content/S22-statistics/05-z-scores/index.md
source_hash: "e42f4842"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın matematik sınavında 70, İngilizce sınavında 80 puanı var. Hangi sonuç daha iyi? Ham sayılar bunu bize söylemez. İki sınavın ölçekleri farklıdır ve sınıf sınavlardan birinde daha başarılı olmuştur. @fig:zsc-opening bütün sınıfın puanlarını gösteriyor. Bu puanlar gerçek değildir, bu bölüm için seçilmiştir.

::: figure fig:zsc-opening {fig=s22-zsc-opening width=0.95}
20 kişilik bir sınıfın iki sınavdaki puanları (örnek veri). (a) Matematik: ortalama 60, standart sapma 10. (b) İngilizce: ortalama 72, standart sapma 4. Canan'ın puanı her sınavda renkli noktadır.
:::

Matematikte Canan, ortalamanın 10 puan üstündedir, yani bir standart sapma üstündedir. İngilizcede Canan, ortalamanın 8 puan üstündedir, yani iki standart sapma üstündedir. Standart sapma cinsinden ölçülünce İngilizce sonucu daha iyidir. Sınıfta İngilizcede 80 ya da daha fazla alan yalnızca iki öğrenci vardır ama matematikte 70 ya da daha fazla alan dört öğrenci vardır. Bu bölüm her değeri bir standart sapma sayısına çevirir: z puanı. Bölüm 4'teki normal eğriyle birlikte bir z puanı, bir listenin yüzde kaçının bir değerin altında kaldığını da söyler.

::: note {for=teachers}
Kısım 1, z puanını tanımlar ve bir listenin z puanlarının ortalamasının 0, standart sapmasının 1 olduğunu ispatlar. Kısım 2, birim değişiminin z puanına ne yaptığını ispatlar ve iki listeden alınan değerleri karşılaştırır. Kısım 3, normal bir listenin yüzdelerini $\Phi$ ile bulur. Kısım 4, veriler için ve normal bir eğri için yüzdelik sıraları ve yüzdelikleri tanımlar ve Bölüm 4'teki tabloyu tersten okur. Normal eğrinin çeyreklerini S13'teki kutu grafiklerine bağlar. Kısım 5, bir listenin normale yakın olup olmadığına karar vermek için çeyrekleri ve normal yüzdelik grafiğini kullanır. Öğrenciler çoğu zaman 80 yüzdelik sırasını %80'lik bir puanla karıştırır. Her seferinde sorun: “Neyin $\%80$'i?”
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir değerin z puanını bulmak ve bir z puanını yeniden değere çevirmek;
2. bir listenin z puanlarının ortalamasının 0, standart sapmasının 1 olduğunu ispatlamak ve birim değişiminin onlara ne yaptığını söylemek;
3. iki listeden alınan değerleri z puanlarıyla karşılaştırmak ve bu karşılaştırmanın ne zaman anlamlı olduğunu söylemek;
4. normal bir listenin verilen değerlerin altında, üstünde ya da arasında kalan yüzdesini bulmak;
5. veriler ve normal bir eğri için yüzdelik sıraları ve yüzdelikleri bulmak ve $\mu \pm 0.674\sigma$ çeyreklerini kullanmak;
6. bir listenin normale yakın olup olmadığına çeyrekleriyle ve normal yüzdelik grafiğiyle karar vermek.

## Başlamadan önce

Bölüm 3'ten bir listenin $\bar{x}$ ortalamasına ve $n$ bölenli $\sigma$ standart sapmasına ihtiyacınız var. Bölüm 4'ten $\Phi$ fonksiyonuna, tablosuna ve kurallarına (@def:nor-cdf, @prop:nor-rules) ve herhangi bir normal eğrinin altındaki alanlara (@thm:nor-any) ihtiyacınız var. S13'ten [[quartile|çeyrekler]], [[interquartile-range|çeyrekler açıklığı]] ve [[box-plot|kutu grafiği]] bilgisine ihtiyacınız var. S20'den toplamlar için kurallara (@prop:sig-constant, @prop:sig-factor, @prop:sig-add) ihtiyacınız var.
