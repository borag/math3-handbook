---
title: 70 kuralı
source: content/S18-exponentials-and-logarithms/10-half-lives/03-hlf-rule-of-70.md
source_hash: "0685172f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bankacılar ve yatırımcılar ikiye katlanma süresini hesap makinesi kullanmadan yaklaşık olarak bulur: 70'i faiz oranının yüzde sayısına ($\%5$ için 5'e) bölerler. Yılda $\%5$ için $\frac{70}{5} = 14$ yıl bulunur; formülle bulunan değer ise yaklaşık 14.21 yıldır. Kuralın neden işe yaradığını ve hatasının ne kadar büyük olabileceğini görelim.

## 70 nereden geliyor

Bir nicelik her dönemde $\%p$ artsın. Büyüme çarpanı $b = 1 + r$ olur ve $r = \frac{p}{100}$ alınır. @thm:hlf-doubling gereğince, dönem cinsinden ikiye katlanma süresi şudur:
$$ T = \frac{\ln 2}{\ln(1 + r)}, $$
burada $\ln$ [[natural-log|doğal logaritmadır]]. Bunun $\frac{70}{p}$'ye yakın olmasının iki nedeni vardır. Birincisi, $\ln 2 \approx 0.693$. İkincisi, $r$ küçükken $\ln(1 + r) \approx r$. O zaman $T \approx \frac{0.693}{r} = \frac{69.3}{p}$ olur ve 70, 69.3'e yakın yuvarlak bir sayıdır. İkinci nedeni ispatlamak için $e^x$ ile ilgili bir eşitsizliğe ihtiyacımız var.

::: remark rem:hlf-tangent (e üzeri x'in grafiği teğetinin yukarısındadır)
$x \ne 0$ olan her gerçek sayı için $e^x > 1 + x$ olur. Bölüm 6, bunu $k$ pozitif bir tam sayı olmak üzere $x = \pm\frac1k$ için ispatladı (@prop:enum-above). N1 Analiz cildi bunu her $x$ için ispatlar, biz de oradan alıyoruz.
:::

::: proposition prop:hlf-ln-bounds (1 + r'nin logaritması için sınırlar)
$r > -1$ ve $r \ne 0$ olsun. O zaman şu eşitsizlik geçerlidir:
$$ \frac{r}{1 + r} < \ln(1 + r) < r. $$
:::

::: proof
$x = \ln(1 + r)$ alın, böylece $e^x = 1 + r$ olur. $r \ne 0$ olduğundan $1 + r \ne 1$ ve dolayısıyla $x \ne 0$ olur. @rem:hlf-tangent ile $e^x > 1 + x$, yani $1 + r > 1 + \ln(1 + r)$ olur. Buradan $\ln(1 + r) < r$ çıkar. Sonra @rem:hlf-tangent açıklamasını $-x$ ile kullanın: $e^{-x} > 1 - x$. Burada $e^{-x} = \frac{1}{1 + r}$ olduğundan $\frac{1}{1 + r} > 1 - \ln(1 + r)$ olur. Buradan şu çıkar:
$$ \ln(1 + r) > 1 - \frac{1}{1 + r} = \frac{r}{1 + r}. $$
:::

@fig:hlf-ln-bounds üç grafiği gösteriyor.

::: figure fig:hlf-ln-bounds {fig=s18-hlf-ln-bounds width=0.65}
$y = \ln(1 + r)$ grafiği (ortadaki eğri); yukarısında $y = r$ doğrusu, aşağısında $y = \frac{r}{1 + r}$ eğrisi vardır. Üçü de $(0, 0)$ noktasından eğim 1 ile geçer.
:::

## Kural ve hatası

::: theorem thm:hlf-seventy-bounds (İkiye katlanma süresi için sınırlar)
Bir nicelik her dönemde $\%p$ artsın ve $p > 0$ olsun. Dönem cinsinden ikiye katlanma süresi $T$ şunu sağlar:
$$ \frac{100 \ln 2}{p} < T < \frac{100 \ln 2}{p} + \ln 2. $$
:::

::: proof
$r = \frac{p}{100} > 0$ alın. @prop:hlf-ln-bounds ile $\frac{r}{1 + r} < \ln(1 + r) < r$ olur ve üç sayı da pozitiftir. Pozitif sayıların çarpmaya göre tersleri ters sırada gelir:
$$ \frac1r < \frac{1}{\ln(1 + r)} < \frac{1 + r}{r} = \frac1r + 1. $$
$\ln 2 > 0$ ile çarpın. Ortadaki terim $T$ olur ve $\frac{\ln 2}{r} = \frac{100 \ln 2}{p}$ olur.
:::

::: definition def:hlf-rule-of-70 (70 kuralı)
Şu kurala **70 kuralı** denir: her dönemde $\%p$ artan bir nicelik yaklaşık $\frac{70}{p}$ dönem sonra ikiye katlanır.
:::

::: proposition prop:hlf-seventy-error (70 kuralının hatası)
Bir nicelik her dönemde $\%p$ artsın ve $p \ge 1$ olsun. O zaman ikiye katlanma süresi $T$ ile $\frac{70}{p}$ arasındaki fark 0.7 dönemden azdır.
:::

::: proof
$L = \frac{100 \ln 2}{p}$ alın. @thm:hlf-seventy-bounds ile $T$, $L$ ile $L + \ln 2$ arasındadır. $100 \ln 2 < 69.32$ olduğundan $\frac{70}{p} - L > \frac{0.68}{p} > 0$ olur. $100 \ln 2 > 69.31$ olduğundan, $p \ge 1$ için $\frac{70}{p} - L < \frac{0.69}{p} \le 0.69 < \ln 2$ olur. Yani $\frac{70}{p}$ de $L$ ile $L + \ln 2$ arasındadır. Uzunluğu $\ln 2 < 0.7$ olan bir aralıktaki iki sayı birbirinden 0.7'den az farklıdır.
:::

::: example ex:hlf-prices (Yükselen fiyatlar)
Fiyatlar yılda $\%3$ artıyor. Ne zaman iki katına çıkarlar? Yılda $\%10$ için ne olur?

$\%3$ için kural $\frac{70}{3} \approx 23.3$ yıl verir; formülle bulunan değer $\frac{\ln 2}{\ln 1.03} \approx 23.45$ yıldır. $\%10$ için kural 7 yıl verir; formülle bulunan değer $\frac{\ln 2}{\ln 1.1} \approx 7.27$ yıldır. @prop:hlf-seventy-error önermesinin söylediği gibi iki hata da 0.7 yıldan azdır.
:::

@fig:hlf-rule-error, $\%2$ ile $\%20$ arasındaki oranlar için kuralları gerçek ikiye katlanma süresiyle karşılaştırıyor.

::: figure fig:hlf-rule-error {fig=s18-hlf-rule-error width=0.75}
(a) $\%p$ oranları için ($p = 2, 3, \ldots, 20$) gerçek ikiye katlanma süresi $T$ (noktalar) ile $\frac{70}{p}$ ve $\frac{72}{p}$ tahminleri. (b) $\frac{70}{p} - T$ ve $\frac{72}{p} - T$ hataları, dönem cinsinden. 72 kuralı $\%8$ civarında, 70 kuralı $\%2$ civarında en iyisidir.
:::

Aralığın ortası yaklaşık $\frac{69.3}{p} + 0.35$ olur ve $p = 8$ için bu yaklaşık 9.01'dir; $\frac{72}{8} = 9$ buna çok yakındır. Bu nedenle bankacılar sık sık 72 kuralını kullanır; ayrıca 72'nin çok böleni vardır. 72 kuralı, Luca Pacioli'nin 1494'te Venedik'te bastırdığı bir aritmetik kitabında yer alır [@vacca1915].

## Sürekli büyüme ve azalma

$r$ oranıyla [[continuous-compounding|sürekli bileşik faiz]] durumunda tutar $P e^{rt}$ olur ve $e^{rT} = 2$ eşitliğinden tam olarak $T = \frac{\ln 2}{r}$ bulunur. Yani sürekli büyümede $p = 100r$ ise ikiye katlanma süresi tam olarak $\frac{100 \ln 2}{p}$'dir. $\frac{69.3}{p}$ bunun çok iyi bir yaklaşık değeridir (@exr:enum-doubling-time ile karşılaştırın).

$0 < p < 100$ olsun. Her dönemde $\%p$ azalmanın çarpanı, $s = \frac{p}{100}$ olmak üzere, $1 - s$ olur. @prop:hlf-ln-bounds önermesini $r = -s$ ile kullanın ve $-1$ ile çarpın: $s < -\ln(1 - s) < \frac{s}{1 - s}$. @thm:hlf-seventy-bounds teoreminin ispatındaki gibi bu şunu verir:
$$ \frac{100 \ln 2}{p} - \ln 2 < H < \frac{100 \ln 2}{p}. $$
Yani 70 kuralı yarı ömrü de tahmin eder ama biraz fazla büyük bir değer verir.

::: pitfall pit:hlf-large-rates (Büyük oranlar için kural)
70 kuralı küçük oranlar içindir. @sec:hlf-half-life kısmındaki ilaç her saat $\%30$ kaybeder. Kural $\frac{70}{30} \approx 2.33$ saat verir ama yarı ömür 1.94 saattir. Hata $\%20$'dir.
:::

::: check chk:hlf-rule-of-70
1. Yılda $\%2$, $\%7$ ve $\%14$ için ikiye katlanma süresini 70 kuralıyla tahmin edin. Sonra değerleri formülle hesaplayın.
2. Bir ülkenin nüfusu her yıl $\%1.2$ artıyor. Büyüme sürerse nüfus yaklaşık kaç yılda ikiye katlanır?
3. 70 kuralına göre hangi yüzde oranı bir parayı 10 yılda ikiye katlar? Teorem 10.1'deki formüle göre hangi oran?
4. @thm:hlf-seventy-bounds teoremiyle $\%35$ için ikiye katlanma süresine bir aralık verin.
:::
