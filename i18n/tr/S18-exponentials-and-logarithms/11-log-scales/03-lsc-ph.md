---
title: Asitler ve pH
source: content/S18-exponentials-and-logarithms/11-log-scales/03-lsc-ph.md
source_hash: "ffdd6330"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Limon suyu ekşidir, çünkü çok sayıda hidrojen iyonu içerir. Hidrojen iyonları, bir sıvıyı asit yapan $\mathrm{H}^+$ parçacıklarıdır. Kimyacılar bunları litre başına mol (mol/L) olarak sayar. Bu derişim için $[\mathrm{H}^+]$ yazarız. Limon suyunda $[\mathrm{H}^+]$ yaklaşık $0.005$ mol/L'dir. 25 °C'deki saf suda $10^{-7}$ mol/L, evde kullanılan çamaşır suyunda ise yaklaşık $3 \cdot 10^{-13}$ mol/L'dir. Bu değerler 10'dan fazla büyüklük mertebesini kapsar ve çoğu, çok sıfırlı küçük sayılardır. Logaritma bunları çoğunlukla 0 ile 14 arasında kalan sayılara dönüştürür.

## Tanım

::: definition def:lsc-ph (pH)
$[\mathrm{H}^+]$, bir çözeltinin mol/L cinsinden hidrojen iyonu derişimi olsun. Çözeltinin **pH değeri** şudur:
$$ \mathrm{pH} = -\log [\mathrm{H}^+]. $$
:::

Eksi işareti sayesinde sık görülen pH değerleri pozitif olur. @prop:logd-cancel gereğince tanım şuna denktir:
$$ [\mathrm{H}^+] = 10^{-\mathrm{pH}}. $$
Böylece saf suyun $\mathrm{pH} = -\log 10^{-7} = 7$, limon suyunun $\mathrm{pH} = -\log 0.005 \approx 2.3$ olur. 25 °C'de $\mathrm{pH} < 7$ olan çözelti asidik, $\mathrm{pH} > 7$ olan çözelti baziktir. @fig:lsc-ph-scale bazı sıvılar için yuvarlanmış değerleri gösteriyor.

::: figure fig:lsc-ph-scale {fig=s18-lsc-ph-scale width=1}
Yuvarlanmış değerlerle pH ölçeği. Her ikinci işaretin altında mol/L cinsinden $[\mathrm{H}^+] = 10^{-\mathrm{pH}}$ derişimi var. Asidik çözeltiler 7'nin solunda, bazik çözeltiler sağındadır.
:::

::: proposition prop:lsc-ph-step (pH 1 azalınca derişim 10 katına çıkar)
Bir çözeltinin pH'ı $d$ kadar düşerse $[\mathrm{H}^+]$, $10^d$ ile çarpılır. Özellikle pH'ı 3 olan çözeltinin litresindeki hidrojen iyonu sayısı, pH'ı 4 olan çözeltidekinin 10 katı, pH'ı 5 olan çözeltidekinin 100 katıdır.
:::

::: proof
pH, $p$ değerinden $p - d$ değerine değişsin. Üs kurallarına (@thm:rexp-laws) göre derişim $10^{-p}$ değerinden $10^{-(p - d)} = 10^{-p} \cdot 10^{d}$ değerine değişir.
:::

::: example ex:lsc-blood (Kan ve kahve)
Kanın pH'ı yaklaşık 7.4'tür ve vücut onu 7.35 ile 7.45 arasında tutar. Kahvenin pH'ı yaklaşık 5'tir. Her biri için $[\mathrm{H}^+]$ değerini bulun ve karşılaştırın.

Kan için $[\mathrm{H}^+] = 10^{-7.4} \approx 4.0 \cdot 10^{-8}$ mol/L'dir. Kahve için $[\mathrm{H}^+] = 10^{-5}$ mol/L'dir. Oran $10^{7.4 - 5} = 10^{2.4} \approx 250$ olur. İki pH değeri yalnızca 2.4 farklı olsa da bir fincan kahvenin hidrojen iyonu derişimi kanınkinin yaklaşık 250 katıdır.
:::

::: example ex:lsc-ocean (Asitlenen okyanus)
Okyanus yüzeyinin pH'ı 18. yüzyılda yaklaşık 8.2 idi, bugün yaklaşık 8.1'dir, çünkü su havadaki karbondioksiti alır. $[\mathrm{H}^+]$ hangi çarpanla arttı?

@prop:lsc-ph-step gereğince çarpan $10^{0.1} \approx 1.26$ olur. pH yalnızca 0.1 değişmesine rağmen hidrojen iyonu derişimi yaklaşık $\%26$ arttı. Logaritmik bir ölçekteki küçük bir değişim, niceliğin büyük bir değişimi olabilir.
:::

## Su ve pOH

Suda ayrıca $\mathrm{OH}^-$ hidroksit iyonları da bulunur ve 25 °C'de iki derişim şu bağıntıyı sağlar:
$$ [\mathrm{H}^+] \cdot [\mathrm{OH}^-] = 10^{-14}. $$
Kimyacılar $\mathrm{pOH} = -\log [\mathrm{OH}^-]$ değerini aynı biçimde tanımlar. Çarpım kuralı $\log[\mathrm{H}^+] + \log[\mathrm{OH}^-] = \log 10^{-14} = -14$ verir, yani şu eşitlik çıkar:
$$ \mathrm{pH} + \mathrm{pOH} = 14. $$
Saf suda iki derişim eşittir, ikisi de $10^{-7}$'dir, bu yüzden $\mathrm{pH} = 7$ olur. $\mathrm{pH} = 12.5$ olan çamaşır suyunda pOH 1.5'tir.

## Bir asidi seyreltmek

0.1 mol/L'lik hidroklorik asit yaklaşık 0.1 mol/L hidrojen iyonu verir, yani pH'ı 1'dir. Hacim 10 katına çıkana kadar su ekleyin. Derişim 10 çarpanıyla düşer ve pH 1 artarak 2 olur. 10 kat seyreltmenin her biri pH'a 1 ekler.

Asidi çok kez seyrelterek baz yapabilir miyiz? Hayır. Suyun kendisi $10^{-7}$ mol/L hidrojen iyonu verir. Asit bundan çok daha azını verdiğinde pH'ı su belirler ve pH 7'nin altında kalır. Suyun iyonlarını da hesaba katan dikkatli bir hesap, derişimi $c$ mol/L olan bir asit için şu sonucu verir:
$$ [\mathrm{H}^+] = \frac{c}{2} + \sqrt{\frac{c^2}{4} + 10^{-14}} $$
@fig:lsc-ph-dilute sonucu gösteriyor: pH yaklaşık 6'ya kadar 1'er adımla artar, sonra 7'ye doğru kıvrılır.

::: figure fig:lsc-ph-dilute {fig=s18-lsc-ph-dilute width=0.85}
0.1 mol/L'lik hidroklorik asidin 10 çarpanıyla $k$ kez seyreltilmesinden sonraki pH'ı. Noktalı doğru $1 + k$ doğrusudur. Noktalar $k = 5$'e kadar onu izler, sonra $\mathrm{pH} = 7$ kesikli doğrusunun altında kalır: 6.98, 6.998, ... değerleri 7'ye çok yakın ama 7'den küçüktür.
:::

::: pitfall pit:lsc-ph-mean
Bir öğrenci pH'ı 2 olan bir sıvının 1 litresiyle pH'ı 4 olan bir sıvının 1 litresini karıştırır. İkisi de asittir. Öğrenci karışımın pH'ının 3 olduğunu söyler. Oysa pH değerleri değil, iyonlar toplanır. 2 litrede $0.01 + 0.0001 = 0.0101$ mol hidrojen iyonu vardır, bu yüzden $[\mathrm{H}^+] \approx 0.00505$ mol/L ve $\mathrm{pH} \approx 2.3$ olur. Daha güçlü asit hemen hemen her şeyi belirler, tıpkı @sec:lsc-decibels kısmında sesi daha yüksek olan kaynağın yaptığı gibi.
:::

::: check chk:lsc-ph
1. $[\mathrm{H}^+] = 10^{-4}$ ve $[\mathrm{H}^+] = 3 \cdot 10^{-9}$ mol/L için pH'ı bulun.
2. pH'ı 6.5 olan bir çözelti için $[\mathrm{H}^+]$ değerini bulun.
3. Sirkenin pH'ı 2.4, sütün pH'ı 6.6'dır. Hidrojen iyonu derişimlerini karşılaştırın.
4. Bir temizlik maddesinin pOH'ı 3'tür. pH'ı kaçtır? Asidik midir, bazik midir?
:::
