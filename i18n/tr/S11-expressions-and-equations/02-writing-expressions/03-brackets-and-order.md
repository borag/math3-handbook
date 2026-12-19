---
title: Parantezler ve işlem sırası
source: content/S11-expressions-and-equations/02-writing-expressions/03-brackets-and-order.md
source_hash: "384dd76c"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

İki arkadaşınızdan 5 sayısını tutmalarını isteyin. Birinci arkadaş 3 ekler, sonra iki katına çıkarır. İkinci arkadaş iki katına çıkarır, sonra 3 ekler. Birinci arkadaş 16 bulur, ikinci arkadaş ise 13 bulur. Adımlar aynıdır ama sıraları farklıdır. @fig:wri-machines bu iki sırayı iki makine satırı olarak gösterir.

::: figure fig:wri-machines {fig=s11-wri-machines width=0.8}
(a) İlk makine 3 ekler, ikinci makine iki katına çıkarır: $5$ önce $8$, sonra $16$ olur. (b) İlk makine iki katına çıkarır, ikinci makine 3 ekler: $5$ önce $10$, sonra $13$ olur.
:::

Harfle yazınca birinci kural $2(n + 3)$, ikinci kural $2n + 3$ olur. Bölüm 1 işlem sırasını verdi: önce parantezler, sonra üslü ifadeler, sonra çarpımlar, sonra toplamlar. Parantez yoksa $2n$ çarpımı toplamadan önce yapılır. Bu yüzden sözlü kuralda önce toplama yapılıyorsa parantez gerekir.

## Parantezler sözcüklere uyar

Birkaç adımlı bir kuralı yazmak için adımları sözlerdeki sırayla yazın. Bir adım o ana kadarki sonucun tamamına uygulanıyorsa, o sonucu parantez içine alın.

::: example ex:wri-three-steps (Üç adım)
$n$'ye 4 ekleyin, sonucu 3 ile çarpın, sonra 2 çıkarın.

Adım 1. 4 ekleyin: $n + 4$.

Adım 2. Sonucun tamamını 3 ile çarpın. Toplamanın önce yapılması gerekir, bu yüzden toplam parantez içine alınır: $3(n + 4)$.

Adım 3. 2 çıkarın: $3(n + 4) - 2$. Sondaki çıkarma için parantez gerekmez, çünkü çarpım ondan önce gelir.

Adım 4. $n = 1$ ile deneyin. Sözler $1 + 4 = 5$, sonra $15$, sonra $13$ verir. İfade $3 \cdot 5 - 2 = 13$ verir.
:::

Bir şerit modeli, @fig:wri-machines içindeki iki kuralın neden farklı olduğunu gösterir. @fig:wri-order-bars içinde $2(n + 3)$ kuralında $n + 3$ şeridinin iki kopyası vardır. $2n + 3$ kuralında iki $n$ şeridi ve yalnızca bir tane 3 parçası vardır.

::: figure fig:wri-order-bars {fig=s11-wri-order-bars width=0.8}
$2(n + 3)$ şeridi, $n + 3$'ün iki kopyasıdır, bu yüzden 3 parçasını iki kez içerir. $2n + 3$ şeridi 3 parçasını bir kez içerir. $n = 5$ için şeritlerin uzunlukları $16$ ve $13$'tür.
:::

Resim ayrıca her $n$ için birinci şeridin uzunluğunun ikincininkinden 3 fazla olduğunu gösterir.

## Kareler ve parantezler

Üslü ifadeler de aynı kurala uyar. “$n$'ye 1 ekleyin, sonra karesini alın” ifadesi $(n + 1)^2$ olur. “$n$'nin karesini alın, sonra 1 ekleyin” ifadesi $n^2 + 1$ olur. $n = 3$ için birincisi $4^2 = 16$, ikincisi $3^2 + 1 = 10$ olur. @fig:wri-square-plus ikisini de küçük karelerle çizer.

::: figure fig:wri-square-plus {fig=s11-wri-square-plus width=0.6}
$n = 3$ için $(n + 1)^2$ karesinin kenarı 4'tür ve 16 küçük kare içerir. $n^2$ karesinin kenarı 3'tür ve 9 küçük kare içerir; $n^2 + 1$ ise bir kare daha ekleyerek 10'a ulaşır.
:::

::: example ex:wri-half-sum (Bir toplamın yarısı)
“$a$ ile $b$'nin toplamının yarısı” ifadesini yazın.

Adım 1. Toplam: $a + b$.

Adım 2. Toplamın tamamının yarısı: $\frac{a + b}{2}$. Kesir çizgisi, $a + b$'nin tamamının altında olduğu için parantez görevi görür.

Adım 3. $a = 6$ ve $b = 10$ ile deneyin. Toplam 16, yarısı 8'dir. İfade $\frac{16}{2} = 8$ verir. $a + \frac{b}{2}$ dizisi $6 + 5 = 11$ verir, bu yüzden farklı bir ifadedir.
:::

## İki anlamlı bir söz öbeği

“Bir sayının üç katı artı bir” söz öbeği tek bir ifade vermez. $3n + 1$ ya da $3(n + 1)$ anlamına gelebilir ve $n = 2$ için bunlar 7 ve 9 olur. İki anlamlı bir söz öbeği iyi bir kural değildir. Bunun yerine $3n + 1$ için “$n$'nin üç katının bir fazlası” yazın. $3(n + 1)$ için “$n$ ile birin toplamının üç katı” yazın.

::: pitfall pit:wri-brackets (Unutulan parantezler)
Öğrenciler “$n$ ile 3'ün toplamının iki katı” ifadesini sık sık $2n + 3$, “$n + 1$'in karesi” ifadesini de $n + 1^2$ diye yazar. İkisinde de parantezler unutulmuştur. Bir adım sonucun tamamına uygulanıyorsa sonucu parantez içine alın: $2(n + 3)$ ve $(n + 1)^2$. Bir sayıyla deneyin: $n = 5$ için $2(n + 3) = 16$, ama $2n + 3 = 13$.
:::

::: check chk:wri-brackets
1. İfade olarak yazın: “$n$'ye 5 ekleyin, sonra 4 ile çarpın”; “$n$'yi 4 ile çarpın, sonra 5 ekleyin”. $n = 2$ için iki değeri de bulun.
2. “$n$'den 1 çıkarın, sonra karesini alın” ifadesini yazın ve $n = 6$ için değerini bulun.
3. $\frac{x + 2}{3}$ ifadesinin adımlarını sözle söyleyin.
4. Hangi söz öbeği $3(n + 1)$ ifadesini verir: “$n$'nin üç katının bir fazlası” mı, “$n$'nin bir fazlasının üç katı” mı?
:::
