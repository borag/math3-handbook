---
title: En yakın doğal sayıya yuvarlayın
source: content/S6-decimals-and-percent/03-comparing-rounding/04-rnd-nearest-whole.md
source_hash: "56777b1f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren'in eski tartısı yalnızca tam kilogramları gösteriyor. Canan'ın 2.3 kg gelen balkabağı için 2 kg gösteriyor. Balkabağı 2 kg ile 3 kg arasındadır ve 2 kg'a daha yakındır. S2, Bölüm 7'de doğal sayıları en yakın onluğa yuvarlamıştınız. Şimdi ondalık gösterimleri en yakın doğal sayıya yuvarlayacağız.

## Hangi doğal sayı daha yakın?

@fig:rnd-nearest-whole içindeki resme bakın. Doğru, 3'ten 4'e kadar onda birlerle ilerliyor. 3.4 sayısı 3'e 4 tane onda bir, 4'e 6 tane onda bir uzaklıktadır. 3'e daha yakındır, bu yüzden 3.4 sayısı 3'e yuvarlanır. 3.7 sayısı 3'e 7 tane onda bir, 4'e 3 tane onda bir uzaklıktadır. 4'e daha yakındır, bu yüzden 3.7 sayısı 4'e yuvarlanır.

::: figure fig:rnd-nearest-whole {fig=s6-rnd-nearest-whole width=1}
3'ten 4'e kadar onda birlerle gösterilen bir sayı doğrusu. Kesikli çizgi ortayı, yani 3.5'i gösteriyor. Bir ok 3.4'ten geriye 3'e, bir ok da 3.7'den ileriye 4'e gidiyor.
:::

Kesikli çizgi ortayı, yani 3.5'i gösterir. 3.5 sayısı 3'e 5 tane onda bir, 4'e de 5 tane onda bir uzaklıktadır. İki doğal sayı da eşit uzaklıktadır. S2, Bölüm 7'deki gibi, insanlar bir kuralda anlaşmıştır: ortadaki sayı yukarı yuvarlanır. Yani 3.5 sayısı 4'e yuvarlanır.

Yuvarlarken $\approx$ işaretini yazarız. $3.4 \approx 3$ yazarız ve “3.4, 3'e yaklaşık eşittir” ya da “3.4 yaklaşık 3'tür” diye okuruz. İki sayı birbirine yakınsa **yaklaşık eşit**tir. $=$ işareti iki sayının aynı olduğunu söyler. $\approx$ işareti ise sayıların yakın olduğunu, ama belki aynı olmadığını söyler.

::: proposition prop:rnd-whole (En yakın doğal sayıya yuvarlayın)
Bir ondalık gösterimi en yakın doğal sayıya yuvarlamak için onda birler basamağındaki rakama bakın. Bu rakam 0, 1, 2, 3 ya da 4 ise aşağı yuvarlayın: tam kısmını koruyun. Bu rakam 5, 6, 7, 8 ya da 9 ise yukarı yuvarlayın: tam kısmına 1 ekleyin.
:::

::: proof (Neden işe yarar)
3.4 ve 3.48 sayılarını alın. İkisinin de tam kısmı 3'tür, yani her ikisi de 3 ile 4 arasındadır. Onda birler basamağındaki rakam 4'tür, bu yüzden her ikisi de 3.5'ten küçüktür: 3.48, 348 tane yüzde birdir ve 3.5, 350 tane yüzde birdir. 3.5'ten küçük bir sayı 4'e değil 3'e daha yakındır. Şimdi 3.7 ve 3.52 sayılarını alın. Onda birler basamağındaki rakam 5 ya da daha büyüktür, bu yüzden her ikisi de 3.5 ya da daha büyüktür. 3.5'ten büyük bir sayı 4'e daha yakındır ve 3.5 sayısı kurala göre yukarı yuvarlanır. Demek ki yalnızca onda birler basamağındaki rakam belirler, ondan sonraki rakamların önemi yoktur.
:::

::: example ex:rnd-whole-list (Birkaç ondalık gösterimi yuvarlayın)
En yakın doğal sayıya yuvarlayın. 6.8 sayısında 8 tane onda bir var, bu yüzden $6.8 \approx 7$. 12.49 sayısında 4 tane onda bir var, bu yüzden $12.49 \approx 12$. 0.5 sayısında 5 tane onda bir var, bu yüzden $0.5 \approx 1$. 9.6 sayısında 6 tane onda bir var, bu yüzden $9 + 1 = 10$'a yuvarlanır. 4.05 sayısında 0 tane onda bir var, bu yüzden $4.05 \approx 4$.
:::

::: example ex:rnd-measure (Bir uzunluğu yuvarlayın)
Kim kurşun kalemini ölçüyor. Kalemin uzunluğu 14.7 cm. Arkadaşı kaç santimetre olduğunu soruyor. Kim “yaklaşık 15 cm” diyor, çünkü 14.7 sayısında 7 tane onda bir var: $14.7 \approx 15$.
:::

::: pitfall pit:rnd-in-steps (Tek adımda yuvarlayın)
Kim, 2.47 sayısını en yakın doğal sayıya yuvarlıyor. Önce 2.5'e yuvarlıyor, sonra 2.5'i 3'e yuvarlıyor. Ama 2.47, 2.5'ten küçüktür, bu yüzden 3'e değil 2'ye daha yakındır. Sayının kendisindeki onda birler basamağına bakın: bu rakam 4'tür. Yani $2.47 \approx 2$. Adım adım yuvarlamayın.
:::

::: check chk:rnd-whole
1. En yakın doğal sayıya yuvarlayın: 5.6, 5.06, 19.5 ve 0.38.
2. Yalnız bir ondalık basamağı olan hangi sayılar 8'e yuvarlanır?
3. Canan, 9 yukarı yuvarlandığı için $3.49 \approx 4$ olduğunu söylüyor. Haklı mı? Açıklayın.
:::
