---
title: 0'dan 1'e
source: content/S13-data-and-chance/07-how-likely/03-prb-scale.md
source_hash: "9fc9b91f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S8'de olayları imkânsızdan kesine uzanan bir olabilirlik doğrusu üzerine yerleştirmiştiniz. Leo bir zar atıyor ve beş olay hakkında soru soruyor: A, 7 gelmesi; B, 6 gelmesi; C, çift sayı gelmesi; D, 6'dan küçük bir sayı gelmesi; E, 7'den küçük bir sayı gelmesi. A olayı hiç gerçekleşmez, E olayı ise her zaman gerçekleşir. Öbür üçü bu ikisinin arasında bir yerdedir. Olasılıklar, bu beş olayı sayılarla tek bir doğru üzerine yerleştirir.

## İmkânsız ve kesin olaylar

::: definition def:prb-impossible-certain (İmkânsız olay ve kesin olay) {lean="none: the school names for the empty event and the event of all outcomes of a finite experiment"}
Bir deneyin çıktılarından hiçbirini içermeyen olaya **imkânsız olay** denir. Bütün çıktıları içeren olaya **kesin olay** denir.
:::

Bir zar için “7 gelmesi” imkânsız bir olaydır, “7'den küçük bir sayı gelmesi” ise kesin bir olaydır. Sıradaki teorem bunların olasılıklarını verir ve diğer her olasılığın bu ikisinin arasında olduğunu gösterir.

::: theorem thm:prb-zero-one (Her olasılık 0 ile 1 arasındadır)
Çıktıları eş olasılıklı bir deney ve bir A olayı alalım. O zaman
$$0 \leq P(A) \leq 1.$$
Üstelik $P(A) = 0$ olması için gerek ve yeter koşul A'nın imkânsız bir olay olmasıdır, $P(A) = 1$ olması için gerek ve yeter koşul da A'nın kesin bir olay olmasıdır.
:::

::: proof
Bütün çıktıların sayısına $n$, A'daki çıktıların sayısına $a$ deyin. A olayı çıktıların bir kısmını içerir, bu yüzden $a$ 0 ile $n$ arasında bir doğal sayıdır: $0 \leq a \leq n$. Pozitif $n$ sayısına bölelim: $0 \leq \tfrac{a}{n} \leq 1$, yani $0 \leq P(A) \leq 1$. $\tfrac{a}{n}$ kesri tam olarak $a = 0$ olduğunda, yani A hiçbir çıktı içermediğinde 0'dır. Tam olarak $a = n$ olduğunda, yani A bütün çıktıları içerdiğinde 1'dir.
:::

Demek ki olasılıklar 0'dan 1'e uzanan bir doğru üzerinde yer alır. @fig:prb-scale, Leo'nun zarındaki beş olayı bu doğru üzerinde gösteriyor. S8'deki sözcükler doğrunun bölümleriyle eşleşir. Olasılığı $\tfrac{1}{2}$'den küçük olan olay az olasıdır, olasılığı $\tfrac{1}{2}$'den büyük olan olay olasıdır. Yarı yarıya, tam olarak $\tfrac{1}{2}$'dir.

::: figure fig:prb-scale {fig=s13-prb-scale width=0.95}
Bir zar atışının beş olayı olasılık doğrusu üzerinde. A (7 gelmesi) 0'da, B (6 gelmesi) $\tfrac{1}{6}$'dedir. C (çift sayı gelmesi) $\tfrac{1}{2}$'de, D (6'dan küçük gelmesi) $\tfrac{5}{6}$'tedir ve E (7'den küçük gelmesi) 1'dedir.
:::

::: example ex:prb-five (Zarın beş olayı)
Zarın eş olasılıklı 6 çıktısı vardır. A olayı bunlardan hiçbirini içermez, bu yüzden $P(A) = \tfrac{0}{6} = 0$. B bir tanesini, yani 6'yı içerir, bu yüzden $P(B) = \tfrac{1}{6}$. C, 2, 4 ve 6'yı içerir, bu yüzden $P(C) = \tfrac{3}{6} = \tfrac{1}{2}$. D, 1, 2, 3, 4 ve 5'i içerir, bu yüzden $P(D) = \tfrac{5}{6}$. E altısını da içerir, bu yüzden $P(E) = 1$.
:::

::: example ex:prb-too-big (Örnek olmayan bir durum: 6 olasılığı)
Mai, iki zar için $P(\text{7 toplamı}) = \tfrac{36}{6}$ buluyor. Bu 6 eder ve 1'den büyüktür, bu yüzden @thm:prb-zero-one gereği bir olasılık olamaz. Kesri ters yazmıştır. 36 ikili arasında toplamı 7 olan 6 ikili vardır, bu yüzden olasılık $\tfrac{6}{36} = \tfrac{1}{6}$'dir. 0'dan küçük ya da 1'den büyük bir olasılık her zaman bir hata olduğunu gösterir.
:::

## Olasılıkları karşılaştırmak

Olasılık ne kadar büyükse olay o kadar olasıdır. İki olasılığı karşılaştırmak için, S5'teki gibi iki kesri karşılaştırın: kesirleri ortak paydayla ya da ondalık gösterimle yazın.

::: example ex:prb-two-bags (Kırmızı için hangi torba daha iyi?)
1\. torbada 8 pul arasında 3 kırmızı pul var. 2. torbada 12 pul arasında 5 kırmızı pul var. Mai kırmızı istiyor. Hangi torbayı seçmeli?

Adım 1. İki olasılığı bulun: $P_1 = \tfrac{3}{8}$ ve $P_2 = \tfrac{5}{12}$.

Adım 2. Ortak payda 24 ile yazın: $\tfrac{3}{8} = \tfrac{9}{24}$ ve $\tfrac{5}{12} = \tfrac{10}{24}$.

Adım 3. Karşılaştırın: $\tfrac{10}{24} > \tfrac{9}{24}$, bu yüzden 2. torbadan kırmızı çekmek daha olasıdır.

Adım 4. Ondalık gösterimle kontrol edin: $3 \div 8 = 0.375$ ve $5 \div 12 \approx 0.417$.
:::

::: pitfall pit:prb-more-counters (Daha çok kırmızı pul, yani daha olası mı?)
1\. torbada 10 pul arasında 4 kırmızı pul, 2. torbada 6 pul arasında 3 kırmızı pul var. Leo, daha çok kırmızı pul olduğu için 1. torbayı seçiyor. Ama $P_1 = \tfrac{4}{10} = 0.4$ ve $P_2 = \tfrac{3}{6} = 0.5$, bu yüzden 2. torbadan kırmızı çekmek daha olasıdır. Olasılık hem parçaya hem bütüne bağlıdır. Sayıları değil, kesirleri karşılaştırın.
:::

::: check chk:prb-scale
1. Bir torbada 5 mavi pul var ve başka hiçbir şey yok. $P(\text{mavi})$ ve $P(\text{kırmızı})$ değerlerini bulun. Hangi olay kesindir, hangisi imkânsızdır?
2. Bir zar atışının şu olaylarını en az olasıdan başlayarak sıraya koyun: “1 ya da 2 gelmesi”, “1'den büyük bir sayı gelmesi”, “6 gelmesi”.
3. Mai $-\tfrac{1}{4}$ olasılığı buluyor. Ona ne söylersiniz?
4. 1\. çarkın 5 eşit parçası var ve 2'si kırmızı, 2. çarkın 7 eşit parçası var ve 3'ü kırmızı. Hangi çark kırmızıyı daha büyük olasılıkla verir?
:::
