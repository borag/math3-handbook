---
title: "Sonsuz geometrik seri"
source: content/S20-sequences-and-series/11-infinite-geometric-series/index.md
source_hash: "449cb752"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan, Bölüm 10'da $0.999\ldots = 1$ olduğunu öğrendi (@pit:inf-reach). Şimdi $0.9$, $0.99$ ve $0.999$ sayılarını bir sayı doğrusunda çiziyor, sonra 1'in yakınına on kat daha yakından bakıyor. Yeni resim eskisinin bir kopyası. Bunun nedeni ne? Başka hangi sonsuz toplamların resimleri böyle tekrarlanır?

::: figure fig:igs-opening {fig=s20-igs-opening width=0.9}
(a) $0.8$ ile 1 arasındaki bir sayı doğrusunda $0.9$, $0.99$ ve $0.999$ sayıları. (b) $0.98$ ile 1 arasındaki parçanın on kat büyütülmüş hâli; üzerinde $0.99$, $0.999$ ve $0.9999$ var. Her doğrudaki açık renkli şerit, doğrunun son onda biridir ve (a) içindeki şerit, (b) resminin gösterdiği parçadır. Her seferinde on kat daha yakından baktığımızda resim aynıdır: 1'e olan uzaklık, bir önceki uzaklığın onda biridir.
:::

@fig:igs-opening içindeki resimde 1'e olan $0.1$, $0.01$, $0.001$, ... uzaklıkları, ortak oranı $\frac{1}{10}$ olan bir geometrik dizi oluşturur. Bu yüzden $\frac{9}{10} + \frac{9}{100} + \frac{9}{1000} + \dots$ [[infinite-series|serisinin]] terimleri bir geometrik dizi oluşturur. Bu bölümde, ortak oranı $-1$ ile 1 arasında olan her böyle serinin toplamını buluyoruz. Sonra bu serileri ondalık gösterimler, alanlar, sonsuza dek sıçrayan bir top, ilaçlar ve para için kullanıyoruz.

::: note {for=teachers}
Bölüm 10, terim sayısı sonsuz olan bir toplamın anlamını verdi (@def:inf-sum) ve $\frac12 + \frac14 + \dots = 1$ sonucunu buldu. Bu bölüm aynı işi her geometrik seri için yapar. @sec:igs-formula, $|r| < 1$ için $a + ar + ar^2 + \dots = \frac{a}{1 - r}$ eşitliğini $\frac{ar^n}{1 - r}$ kalanıyla ispatlar ve $|r| \ge 1$ için toplamın olmadığını gösterir. @sec:igs-decimals her devirli ondalık gösterimi bir kesre çevirir. @sec:igs-pictures Aşil'in her yarışının süresini bulur ve Arşimet'in yöntemiyle alanlar bulur. @sec:igs-bounce bir topun sıçramalarını ve bir ilacın dozlarını toplar. @sec:igs-money hiç bitmeyen bir ödemenin fiyatını bulur ve kitabı kapatır. İki hata yaygındır: $|r| \ge 1$ için $\frac{a}{1 - r}$ formülünü kullanmak ve bir toplamın “hiç varmadığına” inanmak. Öğrencilerden bir toplama inanmadan önce kısmi toplamları ve iddia edilen toplama olan farkı yazmalarını isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $|r| < 1$ olan bir sonsuz geometrik serinin toplamını bulmak ve $|r| \ge 1$ olduğunda neden toplam olmadığını açıklamak;
2. her devirli ondalık gösterimi bir kesir olarak yazmak ve $0.\overline{9} = 1$ eşitliğinin nedenini açıklamak;
3. sonsuz geometrik serileri uzaklık, süre ve alan için kullanmak;
4. tekrarlanan ilaç dozlarının yaklaştığı düzeyi bulmak;
5. sonsuza kadar süren bir ödemenin bugünkü değerini ve bir harcama turunun toplam etkisini bulmak.

## Başlamadan önce

Bölüm 4'ten [[geometric-sequence|geometrik dizileri]], bunların $r$ [[common-ratio|ortak oranını]] ve $|r| < 1$ olduğunda terimlerin küçüldüğünü (@thm:gsq-size) bilmeniz gerekir. Bölüm 5'ten $a + ar + \dots + ar^{n-1}$ [[geometric-sum|toplamını]] (@thm:gsm-sum) ve [[present-value|bugünkü değeri]] bilmeniz gerekir. Bölüm 7'den [[recursive-rule|indirgeme bağıntılarını]] bilmeniz gerekir. Bölüm 10'dan bir serinin [[series-partial-sum|kısmi toplamlarını]], [[sum-of-infinite-series|sonsuz serinin toplamını]] (@def:inf-sum) ve [[divergent-infinite-series|ıraksak serileri]] bilmeniz gerekir. S6'dan [[repeating-decimal|devirli ondalık gösterimleri]], S18'den Bernoulli eşitsizliğini (@prop:dbl-bernoulli) bilmeniz gerekir.
