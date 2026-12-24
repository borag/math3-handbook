---
title: "Eksik değerler"
source: content/C5-data-analysis/01-data-as-matrices/05-dmx-missing.md
source_hash: "67ddf9af"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek tablolarda boşluklar vardır. Auto MPG'nin 398 otomobilinden 6'sının beygir gücü dosyada yoktur. İki penguenin dört ölçümünün hepsi, kalan 342 penguenden 9'unun da cinsiyeti eksiktir. Bir matris yöntemi her elemana ihtiyaç duyar, bu yüzden boşluklarla ne yapacağımıza karar vermeliyiz ve doğru seçim, değerlerin neden eksik olduğuna bağlıdır.

## Değerler neden eksiktir

$R \in \{0, 1\}^{n \times p}$ boşlukları kaydetsin; $x_{ij}$ gözlenmişse $r_{ij} = 1$ olsun. $X$'in ve $R$'nin satırlarını rastgele olarak düşünün. $X$'i gözlenen $X_{\mathrm{obs}}$ parçasına ve eksik $X_{\mathrm{mis}}$ parçasına ayırın.

::: definition def:dmx-missing-mechanisms (Eksik verinin mekanizmaları) {lean="none: MAR asks for the law of R given the part X_obs of the data that R itself selects, and Mathlib has no conditional law given such a random part of a vector"}
**Eksik veri** (missing data) içeren bir tabloda gözlenmemiş elemanlar vardır; bunları $R$ kaydeder. Değerler

1. $R$'nin dağılımı $X$'e bağlı değilse tamamen rastgele eksiktir (MCAR);
2. $X$ verildiğinde $R$'nin dağılımı yalnızca $X_{\mathrm{obs}}$'a bağlıysa rastgele eksiktir (MAR);
3. diğer durumlarda rastgele olmayan biçimde eksiktir (MNAR).
:::

MCAR altında tam satırlar, bütün satırların rastgele bir örneklemidir. MAR altında bir değerin eksik olma şansı, gördüğümüz başka değerlere, örneğin otomobilin ağırlığına bağlı olabilir. MNAR altında ise, çok içki içenlerin alkolle ilgili soruyu atladığı durumda olduğu gibi, eksik değerin kendisine bağlıdır. Veri MAR'ı MNAR'dan ayırt edemez, çünkü bunun testi eksik olan değerlere ihtiyaç duyar.

## Tam gözlemler

En basit seçim tam gözlem analizidir: boşluğu olan her satırı silin. O zaman Auto MPG'de 392 otomobil kalır. Bu, MCAR altında yansızdır ve silinen satırların öteki elemanlarını boşa harcar.

Beygir gücü eksik olan 6 otomobil rastgele bir örneklem değildir. Ortalama ağırlıkları 2503 lb'dir, 398 otomobilin hepsi için bu 2970 lb'dir; ortalama yakıt ekonomileri galon başına 28.0 mildir, hepsi için ise 23.5'tir. 392 eksiksiz otomobilin ortalama yakıt ekonomisi 23.45'tir, yani bütün otomobillerinkinden biraz düşüktür. Burada fark küçüktür, çünkü yalnızca 6 satır gitmiştir, ama farkın yönü boşlukların MCAR olmadığını gösterir. Eksik olanlar hafif otomobiller olduğundan, boşluklar ağırlık verildiğinde MAR olabilir.

## Ortalama atama

İkinci bir seçim, bir sütunun her boşluğunu o sütunun gözlenen değerlerinin ortalamasıyla doldurur. Bu, bütün satırları korur ve yayılımı değiştirir.

::: proposition prop:dmx-mean-imputation (Ortalama atama varyansı küçültür)
$x_1, \ldots, x_m$, bir sütunun gözlenen değerleri olsun; ortalamaları $\bar{x}_m$, örneklem varyansları $s_m^2$ olsun. Öteki $n - m$ eleman eksik olsun ve $2 \le m < n$ olsun. Her eksik elemanı $\bar{x}_m$ ile doldurun. Doldurulmuş sütunun ortalaması $\bar{x}_m$, örneklem varyansı ise şudur:
$$ s_n^2 = \frac{m - 1}{n - 1} \, s_m^2 . $$
$s_m^2 > 0$ ise $s_n^2 < s_m^2$ olur.
:::

::: proof
Doldurulmuş sütunda toplamı $m \bar{x}_m$ olan $m$ değer ve $\bar{x}_m$'ye eşit $n - m$ değer vardır, dolayısıyla toplamı $n \bar{x}_m$, ortalaması $\bar{x}_m$'dir. Doldurulan elemanların bu ortalamadan sapması 0'dır, bu yüzden sapmaların kareleri toplamı $\sum_{i \le m} (x_i - \bar{x}_m)^2 = (m - 1) s_m^2$'dir. $n - 1$'e bölmek formülü verir; $m - 1 < n - 1$ ise $s_m^2 > 0$ olduğunda eşitsizliği verir.
:::

::: lean prop:dmx-mean-imputation
:::

Auto MPG'nin beygir gücü için $m = 392$ ve $n = 398$'dir. Gözlenen varyans 1481.57'dir; altı boşluk 104.47 olan ortalamayla doldurulduktan sonra $1481.57 \cdot 391/397 = 1459.18$ olur. @fig:dmx-missing, doldurulan otomobillerin nereye düştüğünü gösterir.

::: figure fig:dmx-missing {fig=c5-dmx-missing width=0.85}
Auto MPG'nin 398 otomobili için ağırlığa göre beygir gücü. Beygir gücü eksik olan altı otomobil 104.47 olan ortalamayla doldurulmuştur ve kesikli doğrunun üzerindedir. Bunların en hafif üçü, 1835, 2046 ve 2320 lb'de, benzer ağırlıktaki neredeyse bütün otomobillerin üstünde kalır, bu yüzden bu doldurulmuş noktalar bulutun dışındadır.
:::

Beygir gücü ile ağırlığın korelasyonu 0.8645'ten 0.8606'ya düşer. 398 satırda 6 boşlukla zarar küçüktür. Çok boşluk olduğunda ortalama atama, güven aralıklarını fazla dar, korelasyonları fazla zayıf yapar; @exr:dmx-mean-imputation da boşlukları doldurabilecek sabitler içinde varyansı en çok küçültenin ortalama olduğunu gösterir.

Daha iyi bir doldurma öteki sütunları kullanır. Beygir gücünün ağırlık üzerine, 392 eksiksiz otomobile uydurulan en küçük kareler doğrusu $\widehat{\mathrm{hp}} = -12.18 + 0.03918 \cdot \mathrm{weight}$'tir. Altı boşluğu 68.0, 100.5, 59.7, 101.6, 78.7 ve 106.7 ile doldurur, böylece hafif Renault otomobilleri düşük bir güç alır. Bu regresyonla atama, ağırlık verildiğinde MAR altında ortalamada doğrudur. Yine de doldurulan noktaları bir doğru üzerine koyar, bu yüzden o da yayılımı küçültür. Bölüm 8 boşlukları, bunu hesaba katan EM ile doldurur; Bölüm 12 ise çok boşluğu olan bütün bir matrisi, rankının düşük olduğu varsayımıyla doldurur.

::: check chk:dmx-missing
1. Bir anket geliri sorar ve geliri yüksek olanlar yanıtlamayı daha sık reddeder. Bu hangi mekanizmadır?
2. Bir sütunda gözlenen 2, 4, 6 değerleri ve iki boşluk vardır. Boşlukları ortalamayla doldurun. Önceki ve sonraki varyans nedir?
3. Tam gözlem analizi MAR altında neden yanlı olabilir?
:::
