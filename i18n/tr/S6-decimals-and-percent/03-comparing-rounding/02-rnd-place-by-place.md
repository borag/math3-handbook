---
title: Basamak basamak karşılaştırın
source: content/S6-decimals-and-percent/03-comparing-rounding/02-rnd-place-by-place.md
source_hash: "065983bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hangi balkabağı daha ağır: Canan'ın 2.3 kg'lık balkabağı mı, Eren'in 2.25 kg'lık balkabağı mı? İki sayıda da 2 birlik var. Bu yüzden noktadan sonraki kısımları karşılaştırırız: 0.3 ve 0.25.

## Resimle karşılaştırın

@fig:rnd-squares-compare içindeki resme bakın. (a) içinde 0.3, yüzlük karenin 3 tam sütunudur. (b) içinde 0.25, 2 tam sütun ve üçüncü sütunun 5 hücresidir. 3 tam sütun, 2 tam sütun ve bir sütunun bir parçasından daha fazladır. Yani $0.3 > 0.25$ ve $2.3 > 2.25$. Canan'ın balkabağı Eren'in balkabağından daha ağırdır.

::: figure fig:rnd-squares-compare {fig=s6-rnd-squares-compare width=0.75}
İki yüzlük kare. (a) 0.3: 3 tam sütun boyalı. (b) 0.25: 2 tam sütun ve 5 hücre boyalı. (a) içindeki boyalı parça daha büyüktür.
:::

Hücreleri de sayabiliriz. $0.3 = 0.30$ olduğu için 0.3, 30 hücredir. 0.25 ise 25 hücredir. 30 hücre, 25 hücreden fazladır.

## Basamakları alt alta getirin

Resim çizmek zaman alır, bu yüzden basamak tablosu kullanırız. @fig:rnd-chart-compare içindeki tabloya bakın. Üç balkabağının kütleleri, noktalar alt alta gelecek biçimde tabloya yazılmıştır. 2.3 sayısında yüzde birler basamağı yoktur, bu yüzden bu basamağı gri bir 0 ile doldururuz. Artık her sayının iki ondalık basamağı var.

::: figure fig:rnd-chart-compare {fig=s6-rnd-chart-compare width=0.8}
2.30 (Canan), 2.25 (Eren) ve 2.08 (Kim) kütlelerinin yazıldığı bir basamak tablosu. Gri 0, 2.3 sayısının boş yüzde birler basamağını doldurur. Çerçeve onda birler basamağını gösterir: soldan başlayarak rakamların ilk kez farklı olduğu basamak.
:::

Tabloyu soldan okuyun. Birler basamağındaki rakamlar aynıdır: 2, 2 ve 2. Onda birler basamağında rakamlar 3, 2 ve 0'dır. Aynı değiller, bu yüzden onda birler basamağı karar verir: $2.30 > 2.25 > 2.08$. Yüzde birler basamağına bakmamız gerekmez. Canan'ın balkabağı en ağır, Kim'in balkabağı en hafiftir.

::: proposition prop:rnd-first-difference (Basamak basamak karşılaştırma)
İki ondalık gösterimi karşılaştırmak için onları aynı sayıda ondalık basamakla yazın. Sonra rakamları soldan başlayarak basamak basamak karşılaştırın. Rakamların ilk kez farklı olduğu basamakta, rakamı büyük olan sayı daha büyüktür.
:::

::: proof (Neden işe yarar)
2.30 ve 2.25 sayılarını alın. İkisinin de 2 ondalık basamağı var, yani ikisi de yüzde birleri sayar: 2.30, 230 tane yüzde bir; 2.25 ise 225 tane yüzde birdir. Şimdi aynı birimle iki doğal sayıyı, 230 ve 225'i karşılaştırırız. S2, Bölüm 2'de doğal sayıları soldan başlayarak basamak basamak karşılaştırmıştınız: rakamların ilk kez farklı olduğu basamak karar verir. Burada bu basamak, 230 ve 225 sayılarının onlar basamağıdır; bu da 2.30 ve 2.25 sayılarının onda birler basamağıdır. Yani $230 > 225$ ve $2.30 > 2.25$.
:::

::: example ex:rnd-whole-first (Önce tam kısım gelir)
12.5 ve 9.87 sayılarını karşılaştırın. Noktaları alt alta getirin: 12.50 ve 09.87. İlk basamak onlar basamağıdır: 1 ve 0. Yani $12.5 > 9.87$. 9.87 sayısının noktadan sonra daha çok rakamı var ama birlikleri daha azdır.
:::

::: example ex:rnd-three-places (Binde birlerle karşılaştırın)
0.407 ve 0.47 sayılarını karşılaştırın. $0.47 = 0.470$ yazın, böylece ikisinin de üç ondalık basamağı olur. Birler basamağında 0 ve 0, onda birler basamağında 4 ve 4 var. Yüzde birler basamağında 0 ve 7 var ve $0 < 7$. Yani $0.407 < 0.47$.
:::

::: pitfall pit:rnd-longer-larger (Daha çok rakam daha büyük demek değildir)
Eren, $25 > 3$ olduğu için $2.25 > 2.3$ dedi. Noktadan sonraki rakamları bir doğal sayı gibi okudu. Oysa 25, 25 tane yüzde birdir; 3 ise 3 tane onda birdir. Bunları karşılaştırmak için $2.3 = 2.30$ yazın. O zaman 30 tane yüzde bir, 25 tane yüzde birden fazladır.
:::

::: pitfall pit:rnd-shorter-larger (Daha az rakam daha büyük demek değildir)
Kim, “0.4'ün onda birleri var, onda birler yüzde birlerden büyüktür” diyerek $0.4 > 0.45$ olduğunu söylüyor. Ama 0.45 sayısında da 4 tane onda bir var, üstüne 5 tane yüzde bir daha var. $0.4 = 0.40$ yazın. O zaman 40 tane yüzde bir, 45 tane yüzde birden azdır, yani $0.4 < 0.45$.
:::

::: check chk:rnd-compare
1. Kutuya $<$, $>$ ya da $=$ yazın. (a) $0.7 \;\square\; 0.68$ (b) $3.05 \;\square\; 3.5$ (c) $1.20 \;\square\; 1.2$ (d) $0.099 \;\square\; 0.1$
2. Kim, $9 < 10$ olduğu için $5.9 < 5.10$ diyor. Haklı mı? Açıklayın.
3. Hangi torba daha ağır: 1.5 kg'lık torba mı, 1.45 kg'lık torba mı?
:::
