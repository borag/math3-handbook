---
title: Oran-bozulma teorisi
source: content/P5-information-theory/11-rate-distortion/index.md
source_hash: "0f1e7325"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir telefon 12 milyon noktalı bir resim çeker; her nokta için üç bayt vardır. Bu 36 milyon bayt eder. Kaydettiği dosyada yalnızca birkaç milyon bayt vardır ve göz hiçbir fark görmez. Bölüm 5'teki hiçbir kod bunu her resim için yapamaz, çünkü böyle bir kod her biti aynen geri verir. Telefon gerçeğin bir parçasından vazgeçer ve kimsenin onun eksikliğini duymayacağını umar.

Demek ki yeni bir ödünleşme vardır. Bir yanda sakladığımız bitlerin sayısı, öteki yanda kabul ettiğimiz hasar durur. Her $D$ hasar miktarı için, her harf başına en az bit sayısı vardır: oran-bozulma fonksiyonu $R(D)$. @fig:ratd-curve onu üç para için gösteriyor.

::: figure fig:ratd-curve {fig=p5-ratd-curve width=1.0}
Kabul ettiğimiz yanlış atışların $D$ payına göre, her atış için en az bit sayısı. Üç para 0.5, 0.2 ve 0.1 olasılıklarıyla tura gelir. $D = 0$'da her eğri paranın entropisinden başlar. Sabit bir tahminin yaptığı hataların payında biter.
:::

Cevap, bir kanalın kapasitesiyle aynı biçimdedir. Kapasite, karşılıklı bilginin girdi dağılımları üzerinden bir maksimumudur. $R(D)$ fonksiyonu ise karşılıklı bilginin kanallar üzerinden bir minimumudur. İki durumda da karşıt, bilgiyi harf harf toplar, öteki yarı ise rastgele bir tablo çeker. Rollerde bir değişiklik vardır. Bir kanal kodu, kelime bulutlarının birbirinden ayrı kalmasını ister. Burada bulutlar her şeyi örtmelidir.

Son iki kısım uygulamaya geri döner. Gerçek sayıları bir ızgaraya yuvarlar ve bunun her sayı için yaklaşık bir çeyrek bite mal olduğunu görürüz. Sonra bir kaynağı gürültülü bir kanaldan gönderir ve sonuçta bir miktar hasarı kabul ederiz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir paranın, düzgün dağılımlı bir harfin ve normal bir değişkenin oran-bozulma fonksiyonunu hesaplamak;
- ortalama bozulması $D$ olan hiçbir kodun oranının $R(D)$'nin altında olmadığını ispatlamak;
- $R(D)$'nin üstündeki her oranın yeterli olduğunu rastgele bir tabloyla ispatlamak;
- herhangi bir sonlu bozulma tablosu için $R(D)$'yi bir yinelemeyle hesaplamak ve sonucun gerçek değerden ne kadar uzak olduğunu söylemek;
- bir ızgarayı, Lloyd yöntemini ve bir blok kodunu $R(D)$ sınırıyla karşılaştırmak;
- bir kaynağın bir kanaldan verilen bir ortalama bozulmayla gönderilip gönderilemeyeceğine karar vermek.

## Ön koşullar

Bölüm 1: @thm:entr-bounds, @thm:entr-chain-rule, @thm:entr-conditioning. Bölüm 2: @thm:mutu-nonnegative, @def:mutu-information, @prop:mutu-forms, @ex:mutu-noisy-bit, @thm:mutu-concave-convex, @prop:mutu-continuous, @def:mutu-markov-triple, @thm:mutu-data-processing. Bölüm 4: @def:aepr-varentropy, @cor:aepr-ball. Bölüm 7: @def:cpty-dmc, @def:cpty-capacity, @lem:cpty-compensation, @thm:cpty-kkt, @thm:cpty-blahut-arimoto, @thm:cpty-n-letters. Bölüm 8: @def:cnvs-code, @thm:cnvs-fano. Bölüm 9: @def:ccth-jointly-typical, @thm:ccth-joint-aep, @eq:ccth-pointwise, @thm:ccth-coding, @def:ccth-source-channel, @ex:ccth-hamming. Bölüm 10: @def:gchn-differential-entropy, @eq:gchn-normal-entropy, @def:gchn-tame, @lem:gchn-tame, @prop:gchn-sum. P1: @thm:chebyshev-inequality, @def:conditional-expectation, @thm:tower-rule, @def:normal-law, @ex:jd-polar-normal, @ex:jd-normal-sum. N1: @def:convex-function, @prop:jensen-finite. N3: @thm:cpt-heine-borel, @prop:cpt-rm-sequential, @thm:mcont-extreme-value. Alıştırmalar ayrıca @lem:aepr-type-class, @ex:ccth-uncoded ve @thm:convolution-density sonuçlarını kullanır.

Kısım 2-5, 7 ve 9'da bütün alfabeler sonludur ve boş değildir. Kısım 6 ve 8 gerçek sayıları ele alır. $\log$ logaritmasının tabanı 2'dir ve $\ln$ doğal logaritmadır. $[0, 1]$ içindeki bir sayının $h$ fonksiyonu ikili entropidir; $h(X)$ ise yoğunluğu olan bir $X$ değişkeninin diferansiyel entropisidir.

Programlar `examples/P5/distortion/` içindedir.
