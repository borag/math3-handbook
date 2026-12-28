---
title: Çözümler
source: content/S22-statistics/01-studies-experiments/solutions.md
source_hash: "8902dae4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sty-population
1. Bir parametre. Veriler evrendeki her bebeği kapsar, bu yüzden bir sayımdır ve 3.4 kg bütün evrenin ortalamasıdır.
2. Evren 7 milyon yetişkindir ve parametre, bunlar arasında haberlere güvenenlerin oranıdır. Örneklem sorulan 1200 kişidir ve istatistik $\frac{492}{1200} = 0.41$'dir.
3. Örneğin 1, 1, 0, 1, 0: üç tane 1 ve iki tane 0, ortalama $\frac35 = 0.6$.
:::

::: answer chk:sty-random
1. @prop:sty-srs-chance gereğince olasılık $\frac{8}{40} = \frac15$'tir. Olası örneklem sayısı $\binom{40}{8} = 76\,904\,685$'tir.
2. Firmada 600 çalışan var, bu yüzden her türden $\frac{50}{600} = \frac{1}{12}$ oranında alınır: 10 büro çalışanı ve 40 fabrika çalışanı.
3. Yalnızca cep telefonu olan haneler, telefonu olmayan haneler ve yurtta kalan öğrenciler ya da evsizler gibi bir hanede yaşamayan kişiler.
:::

::: answer chk:sty-bias
1. Burada $r = 0.3$ ve $p_R = 0.7$'dir. @cor:sty-bounds gereğince $p$, $0.3 \cdot 0.7 = 0.21$ ile $0.21 + 0.7 = 0.91$ arasındadır.
2. $p = 0.3 \cdot 0.7 + 0.7 \cdot 0.4 = 0.21 + 0.28 = 0.49$ ve $p_R - p = 0.21$. Kontrol: $(1 - 0.3)(0.7 - 0.4) = 0.21$.
3. Seçim yanlılığı: yalnızca bu istasyonun dinleyicileri arayabilir ve güçlü görüşleri olanlar daha sık arar. Örneklem kendini seçer, bu yüzden hiçbir evrenin rastgele örneklemi değildir.
:::

::: answer chk:sty-observational
1. $0.5 \cdot 0.2 + 0.5 \cdot 0.05 = 0.125$ ve $0.1 \cdot 0.2 + 0.9 \cdot 0.05 = 0.065$. Fark $0.06 = (0.5 - 0.1)(0.2 - 0.05)$'tir.
2. Örneğin ailenin geliri. Gruplar arasında farklı olabilir ve kitaplar, sessiz odalar ve evdeki yardım yoluyla notlarla ilişkilidir.
3. Gözlemsel çalışma. Araştırmacılar sorar ama kimin ne yiyeceğine karar vermez.
:::

::: answer chk:sty-experiments
1. 60 öğrencinin 30'unu basit rastgele örneklemle programa seçin ve sonunda 60 öğrencinin hepsini grupları bilmeyen değerlendiricilerle test edin. Plasebo, sıradan okumayla geçirilen eşit miktarda ek zamandır.
2. $\frac{30}{2} = 15$.
3. Onay aileyle ilişkiliydi. Onay vermeyen aileler daha az varlıklı olma eğilimindeydi ve çocuklarının çocuk felci riski daha düşüktü. Plasebo grubu onay veren ailelerin çocuklarından oluşuyordu.
:::

## Alıştırmalar

::: solution exr:sty-name
(a) 2000 elma; bunların ortalama kütlesi; tartılan 40 elma; 182 g.

(b) 60 000 müşteri; bunların memnun olanlarının oranı; sorulan 300 müşteriden cevap verenler; %57. Yanıtsızlık bu istatistiği yanlı kılabilir.

(c) O saatteki 400 durak; 400 durağın hepsindeki ortanca gürültü; 25 durak; 71 dB.
:::

::: solution exr:sty-param-stat
(a) Bir parametre: 28 öğrencinin hepsi evrendir. (b) Bir istatistik. (c) Bir parametre. (d) Bir istatistik: tura gelme olasılığı parametredir ve 200 atış, paranın atışlarından bir örneklemdir.
:::

::: solution exr:sty-srs-chance
(a) $\binom{500}{25}$. (b) $\binom{499}{24}$, çünkü diğer 24 üye diğer 499 öğrenciden gelir. (c) $\binom{499}{24} \Big/ \binom{500}{25} = \frac{25}{500} = \frac{1}{20}$, bu da $\frac{n}{N}$'dir.
:::

::: solution exr:sty-alloc
Kasabada $10\,000$ hane var ve örneklem her mahallenin $\frac{800}{10\,000} = \frac{2}{25}$ kadarını alır: 120, 200 ve 480 hane. @prop:sty-strata gereğince her hane $\frac{2}{25} = 0.08$ olasılıkla seçilir.
:::

::: solution exr:sty-wording
(a) “Mükemmel” sözcüğü evet cevabına yönlendirir. Tarafsız soru: “Belediye başkanı ikinci kez seçilmeli mi?” (b) “Boşa harcamak” sözcüğü cevabı yargılar. Tarafsız soru: “Günde kaç saat telefon kullanıyorsunuz?” (c) Aynı anda iki şey sorar. İki soru sorun: biri öğle arası, biri sınavlar hakkında.
:::

::: solution exr:sty-obs-exp
(a) Gözlemsel: hastalar yürümeyi kendileri seçti. (b) Rastgele atama yapılan bir deney. (c) Bir deney, çünkü caddeleri şehir seçti; ama rastgele değil. Bölüm 7'nin açıkladığı gibi, bir yıl en çok kaza olan caddelerde ertesi yıl zaten daha az kaza olma eğilimi vardır. (d) Gözlemsel.
:::

::: solution exr:sty-nonresp
(a) $r = 0.4$ ve $p_R = 0.55$, bu yüzden $p$, $0.22$ ile $0.22 + 0.6 = 0.82$ arasındadır. (b) $p = 0.4 \cdot 0.55 + 0.6 \cdot 0.35 = 0.22 + 0.21 = 0.43$ ve $p_R - p = 0.12 = 0.6 \cdot 0.2$. (c) Hayır. $(1 - r)(p_R - p_N) = 0.12$ yanlılığı yalnızca $r$, $p_R$ ve $p_N$'ye bağlıdır, örneklemin büyüklüğüne değil.
:::

::: solution exr:sty-mix
(a) A: $0.7 \cdot \%15 + 0.3 \cdot \%3 = \%11.4$. B: $0.3 \cdot \%15 + 0.7 \cdot \%3 = \%6.6$. (b) $(0.7 - 0.3)(\%15 - \%3) = 4.8$ yüzde puan ve $11.4 - 6.6 = 4.8$. (c) Yaşlı hastaları yaşlı hastalarla, genç hastaları genç hastalarla karşılaştırmalıdır. O zaman hastaneler eşittir.
:::

::: solution exr:sty-strata-mean
@prop:sty-strata gereğince tahmin $0.15 \cdot 6.5 + 0.25 \cdot 5.0 + 0.6 \cdot 3.2 = 0.975 + 1.25 + 1.92 = 4.145$ saattir, yaklaşık 4.1 saat. 4.9 olan aritmetik ortalama her mahalleye aynı ağırlığı verir, oysa hanelerin %60'ı üçüncü mahallededir.
:::

::: solution exr:sty-rows
(a) Bir öğrenciye ancak ve ancak zar onun sırasını gösterirse soru sorulur; bunun olasılığı $\frac16$'dır. (b) Yöntem yalnızca 6 grup seçebilir, yani 6 sırayı. Basit rastgele örneklem $\binom{30}{5} = 142\,506$ gruptan herhangi birini seçebilir. (c) Basit rastgele örneklemde 5 kişilik her grubun olasılığı aynıdır. Burada iki sıradan öğrencilerin oluşturduğu bir grubun olasılığı 0'dır.
:::

::: solution exr:sty-plots
(a) 20 parselin 10'unu basit rastgele örneklemle gübre için seçin, bütün parsellere öteki her bakımdan aynı işlemi uygulayın ve ortalama verimleri karşılaştırın. (b) En iyi görünen parsellerin toprağı daha iyi olabilir ya da daha çok güneş alabilir. Bunlar karıştırıcı değişkenlerdir. (c) Kontrol parselleri gübre almaz. Bitkiler beklentiye tepki vermez, bu yüzden plaseboya gerek yoktur. Ama verimi gözle değerlendiren kişi grupları bilmemelidir.
:::

::: solution exr:sty-salk-rates
$\frac{56}{221\,998} \cdot 100\,000 \approx 25.2$, $\frac{391}{725\,173} \cdot 100\,000 \approx 53.9$ ve $\frac{54}{123\,605} \cdot 100\,000 \approx 43.7$. Doğru karşılaştırma, onay veren ve aşı olmayan çocukların oranıdır. Bu tasarımda böyle bir grup yoktur: onay veren her ikinci sınıf çocuğu aşılandı ve birinci ile üçüncü sınıflarda onay istenmedi.
:::

::: solution exr:sty-balance-small
(a) AB: 2, AC: 1, AD: 1, BC: 1, BD: 1, CD: 0. (b) Her grubun olasılığı $\frac16$'dır, bu yüzden beklenen sayı $\frac{2 + 1 + 1 + 1 + 1 + 0}{6} = 1 = \frac{2}{2}$'dir, @prop:sty-balance önermesinin dediği gibi. (c) Deney grubu AB ya da CD olduğunda iki sigara içen aynı gruptadır, bu yüzden olasılık $\frac{2}{6} = \frac13$'tür.
:::

::: hint exr:sty-one-side
$k$ deneğin hepsini içeren $m$ kişilik grupları sayın: diğer $m - k$ üyesi, kalan $2m - k$ denekten gelir.
:::

::: solution exr:sty-one-side
(a) Deney grubunun $m$ kişilik $\binom{2m}{m}$ gruptan her biri olma olasılığı eşittir. Grup, özelliği taşıyan $k$ deneğin hepsini ancak ve ancak diğer $m - k$ üyesi özelliği taşımayan $2m - k$ denekten seçilirse içerir; bu seçim $\binom{2m-k}{m-k}$ yolla yapılabilir. Dolayısıyla olasılık $\binom{2m-k}{m-k} \big/ \binom{2m}{m}$'dir.

(b) $\binom{16}{6} \big/ \binom{20}{10} = \frac{8008}{184\,756} \approx 0.043$ ve $m = 100$, $k = 10$ için olasılık yaklaşık 0.00077'dir.

(c) Büyük bir deneyde bir özelliğin güçlü biçimde dengesiz dağılması, kimsenin ölçmediği bir özellik için bile olası değildir.
:::

::: hint exr:sty-reverse-mix
Tedaviyi çoğunlukla ağır vakalara verin. Örneğin tedaviyle ağır vakaların %20'si ve hafif vakaların %2'si ölsün, tedavisiz ise %30'u ve %4'ü ölsün. Tedavi edilen hastaların %75'i, tedavi edilmeyen hastaların %25'i ağır vaka olsun.
:::

::: solution exr:sty-reverse-mix
İpucundaki sayılarla tedavili ölüm oranı $0.75 \cdot \%20 + 0.25 \cdot \%2 = \%15.5$, tedavisiz ölüm oranı $0.25 \cdot \%30 + 0.75 \cdot \%4 = \%10.5$'tir. Böylece tedavi, her vaka türü için daha iyi olduğu hâlde bütün grupta daha kötü görünür. Bunun için tedavi edilen grupta ağır vakaların oranı çok daha büyük olmalı ve ağır vakalar hafif vakalardan çok daha sık ölmelidir.
:::

::: hint exr:sty-random-response
Paranın yüzüne göre ayırın: tura gelirse cevap $p$ olasılıkla “evet”, yazı gelirse her zaman “evet”tir.
:::

::: solution exr:sty-random-response
(a) Para $\frac12$ olasılıkla tura gelir ve o zaman cevap $p$ olasılıkla “evet”tir. Para $\frac12$ olasılıkla yazı gelir ve o zaman cevap kesinlikle “evet”tir. S21'deki toplam olasılık kuralıyla $y = \frac12 p + \frac12 \cdot 1$. (b) $p = 2y - 1 = 2 \cdot 0.62 - 1 = 0.24$. (c) Soran kişi dâhil kimse, verilen bir “evet”in paradan mı, gerçekten mi geldiğini bilemez. Bu yüzden dürüst bir cevap öğrenciyi ele vermez.
:::

::: hint exr:sty-salk-consent
Onay payı $a = \frac{221\,998}{221\,998 + 123\,605} \approx 0.642$'dir. $53.9 = a\, q + (1 - a) \cdot 43.7$ denklemini $q$ için çözün.
:::

::: solution exr:sty-salk-consent
$a \approx 0.642$ ile @prop:sty-rate-mix, $53.9 = 0.642\, q + 0.358 \cdot 43.7$ verir, bu yüzden $q = \frac{53.9 - 15.6}{0.642} \approx 59.6$. Onay veren ama aşı olmayan çocukların oranı için bu tahmin 54'ün hayli üstündedir, yani gözlenen kontrollü tasarım aşının etkisini olduğundan az gösterdi. Yine de 71'in altındadır. İki tür bölge farklı yerlerdi, sınıfların yaşları farklıdır ve varsayımlar geçerli olmayabilir.
:::
