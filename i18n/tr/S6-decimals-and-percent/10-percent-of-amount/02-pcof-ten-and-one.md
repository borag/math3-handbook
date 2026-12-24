---
title: "%10 ve %1 adımları"
source: content/S6-decimals-and-percent/10-percent-of-amount/02-pcof-ten-and-one.md
source_hash: "8ddbb152"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her yüzde, temel yüzdelerden biri değildir. Bir miktarın %35'ini ya da %7'sini bulmak için yüzdeyi küçük adımlardan kurun.

## Bir miktarın yüzde biri

Kim'in 300 g pirinç içeren bir torbası var. Pirinci yüzlük bir kareye yayıyor, her hücreye aynı miktarda koyuyor. @fig:pcof-cells içindeki resme bakın.

::: figure fig:pcof-cells {fig=s6-pcof-cells width=0.9}
300 g pirinç için yüzlük bir kare. Her hücrede 3 g var ve bu, pirincin %1'idir. 35 hücre boyalı: pirincin %35'i, yani $35 \times 3 = 105$ g.
:::

100 hücre 300 g'ı paylaşır, bu yüzden her hücrede $300 \div 100 = 3$ g vardır. Bir hücre karenin %1'idir, yani pirincin %1'i 3 g'dır. O zaman pirincin %35'i 35 hücredir, bu da $35 \times 3 = 105$ g eder.

::: proposition prop:pcof-one-percent (%1'den kurun)
Her $A$ miktarı için $A$'nın %1'i $A \div 100$'dür. Yani $A$'nın $\%p$'si $p \times (A \div 100)$'dür.
:::

::: proof (Neden işe yarar)
$A$ miktarını yüzlük bir kareye, her hücrede aynı olacak şekilde yayın. 100 hücre $A$'yı paylaşır, bu yüzden her hücrede $A \div 100$ vardır. Bir hücre karenin yüzde biridir, yani $A$'nın %1'idir. $\%p$ ise $p$ hücredir, bu yüzden bir hücrenin $p$ katıdır: $p \times (A \div 100)$.
:::

::: example ex:pcof-seven (Yüzde yedi)
800 m'nin %7'sini bulun.

*Cevap.* 800 m'nin %1'i $800 \div 100 = 8$ m'dir. Yani %7'si $7 \times 8 = 56$ m'dir.
:::

## %10 ve %5 adımları

%1'lik adımlar yavaş olabilir. %10'luk adımlar daha büyüktür. Bir miktarın %10'u, yüzlük karenin on hücresidir, yani tam bir sütundur. @fig:pcof-build, 400'ün %35'ini %10 ve %5 adımlarıyla nasıl bulacağınızı gösteriyor.

::: figure fig:pcof-build {fig=s6-pcof-build width=0.95}
400 için bir şerit, her biri 40 olan 10 eşit parçaya bölünmüş, yani her parça %10'dur. Üç parça boyalı: %30, yani 120. Sonraki parçanın yarısı taralı: %5, yani 20. Birlikte %35 eder, bu da 140'tır.
:::

%10'luk her adım $400 \div 10 = 40$'tır. Yani %30, $3 \times 40 = 120$'dir. %5'lik bir adım, %10'luk adımın yarısıdır, bu yüzden %5, $40 \div 2 = 20$'dir. O zaman %35, $\%30 + \%5$'tir, yani $120 + 20 = 140$.

Kullanabileceğiniz adımlar şunlardır:

- %10, miktarın 10'a bölünmesidir;
- %5, %10'un yarısıdır;
- %1, miktarın 100'e bölünmesidir;
- %100, miktarın tamamıdır.

Bir yüzdeyi bulmak için onu bildiğiniz adımların toplamı olarak yazın, her adımı bulun ve toplayın.

::: example ex:pcof-steps (%45'e ve %90'a adımlar)
60 kg'ın %45'ini ve %90'ını bulun.

*Cevap.* 60 kg'ın %10'u 6 kg'dır, yani %40'ı $4 \times 6 = 24$ kg'dır. %5, 6 kg'ın yarısıdır, yani 3 kg'dır. Böylece %45, $24 + 3 = 27$ kg'dır. %90 için %10'luk 9 adım alabilirsiniz: $9 \times 6 = 54$ kg. Ya da bütünü alıp bir adımı çıkarabilirsiniz: $60 - 6 = 54$ kg.
:::

::: pitfall pit:pcof-add-percents (Her adım miktarın bir parçasıdır)
Canan, 400'ün %35'ini buluyor. %30'un 120 olduğunu buluyor, sonra 125 bulmak için 5 ekliyor. Ama 400'ün %5'i 5 değildir. 40'ın yarısıdır, yani 20'dir. Her adım miktarın bir parçası olmalıdır. Yani 400'ün %35'i $120 + 20 = 140$'tır.
:::

## Ondalık gösterimle

@prop:pcof-one-percent önermesine göre $A$'nın $\%p$'si $p \times (A \div 100)$'dür. $\%p$'yi ondalık gösterimle yazıp çarpabilirsiniz de. Örneğin %35, 0.35'tir ve 400'ün %35'i $0.35 \times 400 = 140$'tır, adımlarla bulunan cevabın aynısı. Bir ondalık gösterimi bir doğal sayıyla çarpmayı Bölüm 5'te öğrendiniz.

Çarpmadan önce bir temel yüzdeyle tahmin yapın. Böylece cevabın makul olup olmadığını görebilirsiniz.

::: example ex:pcof-estimate (Önce tahmin edin, sonra bulun)
300'ün %48'ini bulun. Önce bir tahmin yapın.

*Cevap.* %48, %50'den biraz azdır ve 300'ün %50'si 150'dir. Yani cevap 150'den biraz azdır. Şimdi bulun: 300'ün %1'i 3'tür, yani %48, $48 \times 3 = 144$'tür. Ondalık gösterimle $0.48 \times 300 = 144$. 144 cevabı, tahminin söylediği gibi 150'den biraz azdır.
:::

Tahmin, ondalık noktadaki hataları da yakalar. 300'ün %48'i için 1440 ya da 14.4 bulursanız, yaklaşık 150 olan tahmin noktanın yanlış yerde olduğunu gösterir.

::: check chk:pcof-ten-and-one
1. 500'ün %1'ini ve %6'sını bulun.
2. 80'in %15'ini %10 ve %5 adımlarıyla bulun.
3. 70'in %52'si 35'ten fazla mıdır, az mıdır? Bulmadan nasıl bildiğinizi söyleyin.
:::
