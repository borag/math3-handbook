---
title: Dizilim yapın
source: content/S3-multiplying-and-dividing/02-arrays/03-make-an-array.md
source_hash: "af79780e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in 12 sayma pulu var. Bunları bir dizilim hâlinde koyabilir mi? @fig:arr-build üç yolu gösteriyor: altışarlı 2 satır, dörderli 3 satır ve 12'lik 1 satır. Her biri 12 pulun hepsini kullanır.

::: figure fig:arr-build {fig=s3-arr-build width=1}
12 sayma pulundan dizilimler: (a) altışarlı 2 satır; (b) dörderli 3 satır; (c) 12'lik 1 satır.
:::

Bir dizilim yapmak için pulları aynı büyüklükte satırlara koyun. Son satır doluysa dizilim elde etmişsinizdir. Son satır dolu değilse başka bir satır büyüklüğü deneyin.

::: proposition prop:arr-make (Satırlar tam çıktığında)
12 pulu dörderli satırlara koyabilirsiniz, çünkü dörderli 3 satır 12 eder. Beşerli satırlara koyamazsınız: beşerli iki satır 10 pul kullanır ve kalan 2 pul bir satırı doldurmaz.
:::

::: proof (Neden işe yarar)
Bir dizilimde her satır doludur. Satırları tek tek doldurun. Pullar bir satırın sonunda biterse her satır doludur ve bir dizilim elde edersiniz. Pullar bir satırın ortasında biterse o satır dolu değildir.
:::

::: example ex:arr-seven (Yedi sayma pulu)
Canan 7 pulluk bir dizilim yapmayı deniyor. İkişerli satırlar: 2, 4, 6 ve 1 pul artıyor. Üçerli satırlar: 3, 6 ve 1 pul artıyor. Dörderli, beşerli ya da altışarlı satırlarda: bir satır doluyor ve kalanlar bir satırı doldurmuyor. Yalnızca 7'lik 1 satır olur. 7 gibi bazı sayılar yalnızca tek bir uzun satır oluşturur.
:::

::: pitfall pit:arr-last-row (Kısa kalan son satır)
Eren 10 pulu üçerli satırlara koyuyor: 3, 3, 3 ve 1. “Üçerli 4 satır” diyor. Ama son satırda yalnızca 1 pul var, bu yüzden bu bir dizilim değildir. Üçerli dört dolu satır için 12 pul gerekir.
:::

## Oyun: Dizilim ustası

İki oyunculu bir oyun. Bir zar, kareli kâğıt ve iki kalem gerekir. Her oyuncu zarı iki kez atar. İlk atış satır sayısıdır, ikinci atış her satırdaki sayıdır. Dizilimini kâğıda çizin ve çarpmasını yazın. Daha çok karesi olan oyuncu turu kazanır. @fig:arr-game bir turu gösteriyor: Canan 3 ve 4 atıyor, Eren 2 ve 5 atıyor.

::: figure fig:arr-game {fig=s3-arr-game width=1}
Dizilim ustası oyununun bir turu: (a) Canan'ın attığı 3 ve 4, $3 \times 4 = 12$ kare verir; (b) Eren'in attığı 2 ve 5, $2 \times 5 = 10$ kare verir. Turu Canan kazanır.
:::

::: check chk:arr-make
1. 10 pulluk bir dizilimi 2 satırla yapabilir misiniz? 3 satırla?
2. 8 pulluk iki dizilim bulun.
3. Canan'ın 6 pulu var. Yapabileceği bütün dizilimleri yazın.
:::
