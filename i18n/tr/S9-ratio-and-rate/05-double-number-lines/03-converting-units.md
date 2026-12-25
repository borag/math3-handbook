---
title: Birimleri değiştirmek
source: content/S9-ratio-and-rate/05-double-number-lines/03-converting-units.md
source_hash: "86e8edbc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yol levhası, sonraki kasabanın 2.4 km uzakta olduğunu söylüyor. Bu kaç metre eder? Bir koşucu yarışı 2.4 saatte bitiriyor. Bu 2 saat 40 dakika mıdır? Çift sayı doğrusu her iki soruyu da cevaplar, çünkü aynı niceliğin iki birimi arasındaki oran sabittir.

## Dönüşüm çarpanı

1 km'de 1000 m vardır. Bu yüzden bir uzunluğun metre cinsinden değeri ile kilometre cinsinden değeri, uzunluk ne olursa olsun, $1000 : 1$ oranındadır. @fig:dnl-km-m iki birimi tek bir çift sayı doğrusunda gösteriyor.

::: figure fig:dnl-km-m {fig=s9-dnl-km-m width=1}
Üst doğruda kilometre, alt doğruda metre. 1 km işareti 1000 m'nin üstündedir. Aynı resim 2.4 km'nin 2400 m, 650 m'nin de 0.65 km olduğunu gösterir.
:::

Resimdeki her çift, iki birimle yazılmış tek bir uzunluktur. 1 km ile 1000 m çifti, doğrular arasındaki çarpanı verir: alt doğrudaki sayı, üst doğrudaki sayının 1000 katıdır. Böylece 2.4 km, $2.4 \times 1000 = 2400$ m eder ve 650 m, $650 \div 1000 = 0.65$ km eder.

::: definition def:dnl-conversion-factor (Dönüşüm çarpanı) {lean="none: the name of a number in a computation; the proposition of this section states the fact"}
İki birim aynı türden bir niceliği ölçer ve birinci birimin 1'i ikinci birimin $f$ kadarına eşittir. $f$ sayısına birinci birimden ikinci birime **dönüşüm çarpanı** denir.
:::

Kilometreden metreye dönüşüm çarpanı 1000'dir. Saatten dakikaya dönüşüm çarpanı 60'tır. Metreden kilometreye dönüşüm çarpanı $\tfrac{1}{1000} = 0.001$'dir, çünkü 1 m, 0.001 km'dir.

::: proposition prop:dnl-convert (Dönüşüm çarpanıyla birim değiştirmek)
A biriminden B birimine dönüşüm çarpanı $f$ olsun. O zaman $x$ birim A olan bir nicelik, $f \times x$ birim B eder. $y$ birim B olan bir nicelik, $y \div f$ birim A eder. B'den A'ya dönüşüm çarpanı $\tfrac{1}{f}$'dir.
:::

::: proof
Üst doğruda A birimi, alt doğruda B birimi olan bir çift sayı doğrusu çizin. Üzerindeki bir çift, iki birimle ölçülmüş tek bir niceliktir. Bu yüzden 0, 0'ın üstündedir ve 1'in $f$'nin üstünde olması bilinen çifttir. @prop:dnl-same-ratio uyarınca, $a = 1$ ve $b = f$ alınırsa, $x$'in alt doğrudaki eşi $\tfrac{f}{1} \times x = f \times x$ olur. İkinci iddia için, $y$'nin eşi olan $x$ için $y = f \times x$ olduğundan $x = y \div f$ bulunur. Özel olarak $1$ birim B, $1 \div f = \tfrac{1}{f}$ birim A eder ve bu, B'den A'ya dönüşüm çarpanıdır.
:::

Küçük bir sınama, çarpmanız mı yoksa bölmeniz mi gerektiğini söyler. Büyük bir birimde çok sayıda küçük birim vardır. Bu yüzden küçük birimle ifade edilen niceliğin sayısı daha büyüktür. 2.4 km, 2400 m eder: küçük birime geçerken sayı büyür. 650 m, 0.65 km eder: büyük birime geçerken sayı küçülür.

## Saat ve dakika

Zaman en çok hataya yol açan birimdir, çünkü bir saatte 100 değil 60 dakika vardır. @fig:dnl-hours saat ve dakikayı tek bir çift sayı doğrusunda gösteriyor.

::: figure fig:dnl-hours {fig=s9-dnl-hours width=1}
Üst doğruda saat, alt doğruda dakika. 1 saat, 60 dakikanın üstündedir. Bir saatin dörtte biri olan 0.25 saat, 15 dakikanın üstündedir. 0.4 saat, 24 dakikanın üstünde; 2.4 saat ise 144 dakikanın üstündedir.
:::

Koşucu yarışı 2.4 saatte bitirdi. Saatten dakikaya dönüşüm çarpanı 60'tır, bu yüzden 2.4 saat $2.4 \times 60 = 144$ dakika eder. Bu 120 dakika ve 24 dakika daha, yani 2 saat 24 dakikadır. Bu kısmın başındaki sorunun cevabı hayırdır.

::: pitfall pit:dnl-decimal-hours (Noktadan sonraki rakamlar dakika değildir)
2.4 saat, 2 saat 40 dakika değildir. Noktadan sonraki 4 rakamı bir saatin onda dördü demektir ve bir saatin onda biri $60 \div 10 = 6$ dakikadır. Bu yüzden 0.4 saat, $4 \times 6 = 24$ dakikadır. Aynı şekilde 1.5 saat, 1 saat 50 dakika değil, 1 saat 30 dakikadır. Saat cinsinden bir zamanı kontrol etmek için dakikaları 60 çarpanıyla bulun.
:::

Ters yön de aynı biçimde işler. 45 dakikayı saat olarak yazmak için çarpana bölün: $45 \div 60 = 0.75$ saat. Bunu resimden de okuyabilirsiniz: 45 dakika, 15 dakikalık 3 adımdır ve her adım 0.25 saattir.

## Birimli oranların birimleri

Bir [[speed|hızın]] iki birimi vardır: biri uzaklık için, biri zaman için. 36 km/sa hızla giden bir araba her saatte 36 km yol alır. Peki her saniyede kaç metre gider? Birimleri birer birer değiştirin.

- 36 km, $36 \times 1000 = 36\,000$ m eder.
- 1 saat, $60 \times 60 = 3600$ saniye eder.
- Böylece araba 3600 saniyede $36\,000$ m gider. Bu, her saniyede $36\,000 \div 3600 = 10$ m eder.

Demek ki 36 km/sa, 10 m/s eder. @fig:dnl-speed iki birimin daha fazla çiftini gösteriyor.

::: figure fig:dnl-speed {fig=s9-dnl-speed width=1}
Üst doğruda km/sa, alt doğruda m/s cinsinden hızlar. 36 km/sa, 10 m/s'nin üstündedir ve 18 km/sa'lik her adım, 5 m/s'lik bir adımın üstündedir. Böylece 72 km/sa, 20 m/s; 90 km/sa, 25 m/s eder.
:::

Adımlar 18 km/sa'in 5 m/s olduğunu gösterir. km/sa cinsinden her hız, m/s cinsinden değerinin $18 \div 5 = 3.6$ katıdır. Yani m/s'den km/sa'e dönüşüm çarpanı 3.6'dır ve km/sa'ten m/s'ye dönüşüm çarpanı $\tfrac{1}{3.6}$'dır.

::: example ex:dnl-sprinter (Bir sprinter)
Bir sprinter 100 m'yi 10 saniyede koşuyor. Hızı km/sa cinsinden kaçtır?

Hızı $100 \div 10 = 10$ m/s'dir. m/s'den km/sa'e dönüşüm çarpanı 3.6 olduğu için hızı $10 \times 3.6 = 36$ km/sa olur. Birimlerle kontrol edin: 1 saatte $10 \times 3600 = 36\,000$ m, yani 36 km koşardı.
:::

::: example ex:dnl-fabric (Her metre için bir fiyat)
Bir dükkân kumaşın metresini 6 liraya satıyor. Mai'nin 350 cm kumaşa ihtiyacı var. Ne öder?

Fiyat metre içindir, bu yüzden uzunluğu metre olarak yazın. Santimetreden metreye dönüşüm çarpanı $\tfrac{1}{100}$'dir, bu yüzden 350 cm, $350 \div 100 = 3.5$ m eder. Mai $3.5 \times 6 = 21$ lira öder.
:::

::: check chk:dnl-units
1. 3.75 km'yi metre olarak, 420 m'yi kilometre olarak yazın.
2. 0.2 saati dakika olarak, 50 dakikayı kesir olarak saat cinsinden yazın.
3. Bir tren 30 m/s hızla gidiyor. Hızı km/sa cinsinden kaçtır?
4. Gramdan kilograma dönüşüm çarpanı kaçtır?
:::
