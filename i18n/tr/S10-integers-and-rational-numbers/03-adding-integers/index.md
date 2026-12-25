---
title: Sayı doğrusunda toplama
source: content/S10-integers-and-rational-numbers/03-adding-integers/index.md
source_hash: "0846e803"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir kış sabahı saat 6'da Mai'nin kasabasında hava sıcaklığı $-7$ °C'dir. Saat 10'a kadar hava 4 derece ısınır. Saat 10'da sıcaklık kaçtır? Mai termometrede yukarı doğru sayar: $-6$, $-5$, $-4$, $-3$. Böylece sıcaklık $-3$ °C olur. Leo soruyu $-7 + 4$ toplamı olarak yazar ve ne yapacağından emin değildir. 7 ile 4'ü toplayıp 11 mi bulmalıdır? Cevap negatif mi, pozitif mi olmalıdır? @fig:iad-opening, Mai'nin sayışını sayı doğrusunda tek bir hareket olarak gösterir.

::: figure fig:iad-opening {fig=s10-iad-opening width=1}
Sıcaklık $-7$ °C'den 4 derece yükselir. Sayı doğrusunda $-7$'den başlayan $+4$ hareketi $-3$'te biter. Böylece $-7 + 4 = -3$.
:::

Mai haklıdır: $-7 + 4 = -3$. Bu bölümde $-7 + 4$ gibi bir toplamın ne anlama geldiğini ve onu üç yolla nasıl bulacağınızı öğreneceksiniz. Birinci yol, resimdeki gibi sayı doğrusunda bir harekettir. İkinci yol sayma pullarını kullanır. Bir pozitif pul ile bir negatif pul birbirini götürür. Üçüncü yol, hiç resim olmadan işe yarayan iki kuraldır. Her kuralın bir gerekçesi vardır ve bu gerekçeler hareketlerden ve pullardan gelir. Bölümün sonunda, bir banka hesap özetindeki gibi, pozitif ve negatif sayılardan oluşan uzun listeleri toplarsınız.

::: note {for=teachers}
Bu bölüm, tam sayılarla toplama için iki model verir ve işaretle ilgili iki kuralı bu modellerden ispatlar. Sayı doğrusu modeli $a + b$ ifadesini “$a$'dan başlayın ve $b$ kadar ilerleyin” diye okur. Önceki kitaplarda her hareket sağa doğruydu. Bu model, toplamanın oradaki anlamını genişletir. Sayma pulu modeli bir sayıyı pozitif ve negatif pullardan oluşan bir grup, toplamayı da iki grubu bir araya getirmek olarak okur. Temel fikri sıfır çiftidir: bir pozitif ve bir negatif pul birlikte 0 eder. “İşaretler aynıysa: mutlak değerleri toplayın” ve “İşaretler farklıysa: küçük mutlak değeri büyüğünden çıkarın” kuralları modellerden gelir, ezberden değil. Temel hata, toplama ilk sayının işaretini vermek ya da mutlak değerleri her zaman toplamaktır. Öğrenciden önce işareti tahmin etmesini isteyin: hareketin sola gittiği uzaklık, sağa gittiğinden daha mı fazladır? Değişme ve birleşme özelliklerinin sayma pullarıyla geçerli olduğu gösterilir. Bu özellikler, öğrencilerin pozitifleri ve negatifleri kendi aralarında toplayarak birçok sayıyı toplamasını sağlar. Wu [@wu2020] sayı doğrusu modelini aynı biçimde verir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki tam sayıyı sayı doğrusundaki hareketlerle toplamak;
- iki tam sayıyı toplamak için sayma pulları ve sıfır çiftleri kullanmak;
- aynı işaretli iki sayıyı ve farklı işaretli iki sayıyı kurallarla toplamak ve kuralların neden doğru olduğunu açıklamak;
- birçok pozitif ve negatif sayıyı toplamak için değişme ve birleşme özelliklerini kullanmak;
- sıcaklıklar, yükseklikler, para ve puanlarla ilgili problemleri tam sayıların toplamlarıyla çözmek.

## Başlamadan önce

Bölüm 1'deki [[negative-number|negatif sayılar]], [[integer-on-number-line|tam sayılar]] ve sayı doğrusundaki sıralama konularını bilmeniz gerekir. Bölüm 2'deki [[opposite-number|ters işaretli sayı]] ve [[absolute-value-as-distance|mutlak değer]] kavramlarını bilmeniz gerekir. Ayrıca önceki kitaplardan doğal sayılar, kesirler ve ondalık gösterimlerle toplama ve çıkarmayı, toplamanın değişme ve birleşme özelliklerini bilmeniz gerekir.
