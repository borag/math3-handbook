---
title: Çözümler
source: content/S18-exponentials-and-logarithms/10-half-lives/solutions.md
source_hash: "8deba7ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hlf-doubling-time
1. $T = \frac{\log 2}{\log 1.08} \approx 9.01$ yıl.
2. 6 yılda çarpan 1.3'tür, bu yüzden $T = \frac{6 \log 2}{\log 1.3} \approx 15.9$ yıl.
3. $2^{12/3} = 16$ ve $2^{1/3} \approx 1.26$.
4. $8 = 2^3$, yani üç ikiye katlanma: $Q(t + 3T) = 2^3 Q(t)$.
:::

::: answer chk:hlf-half-life
1. $H = \frac{\log 2}{\log \frac{1}{0.9}} \approx 6.58$ saat.
2. $80 \left(\frac12\right)^{40/8.02} \approx 2.5$ mg.
3. Bir gün 6 yarı ömürdür: $\frac{1}{64}$.
4. $2^{n-1} > 100$ olduğunda $2 - \frac{1}{2^{n-1}} > 1.99$ olur, yani $n = 8$'den itibaren.
:::

::: answer chk:hlf-rule-of-70
1. Kural: 35, 10 ve 5 yıl. Formülle bulunan değerler yaklaşık 35.0, 10.24 ve 5.29 yıldır.
2. Yaklaşık $\frac{70}{1.2} \approx 58$ yıl.
3. Kural: $\%7$. Formülle bulunan değer: $100 \cdot \left(2^{0.1} - 1\right) \approx 7.18$, yani yaklaşık $\%7.18$.
4. $1.98 < T < 2.67$. Formülle bulunan değer yaklaşık 2.31'dir.
:::

::: answer chk:hlf-dating
1. $\frac14 = \left(\frac12\right)^2$, yani iki yarı ömür: 11 460 yıl.
2. $5730 \log_2 1.25 \approx 1840$ yıl.
3. $\left(\frac12\right)^{1000/5730} \approx 0.886$.
4. $5730 \log_2 \frac{0.62}{0.60} \approx 270$ yıl.
:::

::: answer chk:hlf-semi-log
1. $\log 3 \approx 0.477$ ve $\log 30 \approx 1.477$ birim.
2. 5 birimde 16 çarpanı 4 ikiye katlanmadır, bu yüzden $T = 1.25$ ve $Q(t) = 40 \cdot 2^{t/1.25}$.
3. $Q(t) = 1000 \cdot 10^{-0.15t} \approx 1000 \cdot 0.708^t$ ve $H = \frac{0.301}{0.15} \approx 2.0$.
4. Küçük $t$ için grafik $\log 101$ civarında neredeyse yataydır, büyük $t$ için $t \log 2$ doğrusuna yaklaşır.
:::

## Alıştırmalar

::: solution exr:hlf-compute
1. 3.80 saat. 2. 10.24 saat. 3. 0.63 saat. 4. Yarı ömür 13.5 saat. 5. Yarı ömür 3 saat. 6. Yarı ömür $\frac{\ln 2}{0.1} \approx 6.93$ saat.
:::

::: solution exr:hlf-table
640, 320, 160, 80, 40 ve 20 g. $640 \left(\frac12\right)^{t/3} < 1$ olduğunda, yani $t > 3 \log_2 640 \approx 28.0$ gün olduğunda kütle 1 g'dan azdır.
:::

::: solution exr:hlf-forms
$T = \frac{\log 2}{\log 1.26} \approx 3.00$, bu yüzden $Q(t) \approx 5 \cdot 2^{t/3}$. $H = \frac{\log 2}{\log 1.25} \approx 3.11$, bu yüzden $R(t) \approx 80 \left(\frac12\right)^{t/3.11}$.
:::

::: solution exr:hlf-mental
Kural: 70, 20, 10 ve 2 yıl. Formülle bulunan değerler yaklaşık 69.66, 20.15, 10.24 ve 2.31 yıldır. $\%35$'te hata $\%13$'tür.
:::

::: solution exr:hlf-carbon-quick
5730, 17 190 ve 22 920 yıl. 11 460 yıl iki yarı ömürdür, bu yüzden $\frac14$ kalır.
:::

::: solution exr:hlf-caffeine
1. $5 \log_2 100 \approx 33.2$ saat sonra, saat 8:00'den başlayarak, ertesi gün yaklaşık 17:13'te.
2. Saat 23:00'te ilk fincanda $100 \left(\frac12\right)^3 = 12.5$ mg, ikincide $100 \left(\frac12\right)^2 = 25$ mg vardır. Toplam 37.5 mg.
:::

::: solution exr:hlf-two-doses
3 saatte çarpan $\frac{45}{120} = 0.375$'tir, bu yüzden $H = \frac{3 \log 2}{\log \frac{1}{0.375}} \approx 2.12$ saat. Saatlik çarpan $b = 0.375^{1/3} \approx 0.721$ ve doz $\frac{120}{b} \approx 166$ mg idi.
:::

::: solution exr:hlf-factor-k
@prop:hlf-base-two gereğince $Q(t + s) = Q(t) \, 2^{s/T}$ olur. Bu, ancak ve ancak $2^{s/T} = k$, yani $s = T \log_2 k$ ise $k \, Q(t)$ olur. $\%6$'da $T \approx 11.90$ ve $T \log_2 3 \approx 18.9$ yıl.
:::

::: solution exr:hlf-transistors
Çarpan $\frac{5.7 \cdot 10^{10}}{2300} \approx 2.48 \cdot 10^7$'dir. 2 tabanına göre logaritması yaklaşık 24.6'dır, yani 50 yılda 24.6 ikiye katlanma olmuştur ve $T \approx 2.0$ yıl.
:::

::: solution exr:hlf-any-interval
Tümevarım: $A_1 = D$ ve $A_{n+1} = q A_n + D = D(1 + q + \cdots + q^n)$. $S = 1 + q + \cdots + q^{n-1}$ toplamını $1 - q$ ile çarpın: terimler ikişer ikişer sadeleşir ve $(1 - q) S = 1 - q^n$ olur. $q^n > 0$ olduğundan $A_n < \frac{D}{1 - q}$. Burada $q = 2^{-4/3} \approx 0.397$ ve düzey yaklaşık 166 mg'dır.
:::

::: solution exr:hlf-continuous
$e^{0.02T} = 2$ eşitliği $T = \frac{\ln 2}{0.02} \approx 34.66$ yıl verir. 70 kuralı 35 yıl, 69.3 kuralı 34.65 yıl verir; ikisi de tam değer değildir, ama ikincisi çok daha yakındır.
:::

::: solution exr:hlf-cloth
$5730 \log_2 \frac{1}{0.92} \approx 690$ yıl. $0.92 \cdot 1.01$ ve $\frac{0.92}{1.01}$ ile yaşlar yaklaşık 610 ve 770 yıl olur.
:::

::: solution exr:hlf-fit
Logaritmalar 3.08, 3.28, 3.49, 3.68, 3.90 ve 4.10'dur, neredeyse bir doğru üzerindedir. $(0, 3.08)$ ve $(5, 4.10)$ noktalarından geçen eğilim doğrusunun eğimi $0.204$'tür. Bu yüzden $b \approx 10^{0.204} \approx 1.60$, $N(t) \approx 1200 \cdot 1.60^t$ ve $T \approx \frac{0.301}{0.204} \approx 1.48$ saat.
:::

::: solution exr:hlf-half-from-slope
800'den 50'ye geçiş $\frac{1}{16}$ çarpanıdır, yani 12 birimde dört yarıya iniş vardır ve $H = 3$. O zaman $Q(t) = a \left(\frac12\right)^{t/3}$ ve $a = 800 \cdot 2^{2/3} \approx 1270$.
:::

::: hint exr:hlf-seventy-two
$L = \frac{100 \ln 2}{p}$ alın ve $\frac{72 - 69.31}{p} < 0.693$ olduğunda $L < \frac{72}{p} < L + \ln 2$ olduğunu gösterin. İkinci soru için $\frac{69.3}{p} + 0.35$ ifadesini $L$ ile ve $L + \ln 2$ ile karşılaştırın. İfade her $p > 0.05$ için ikisinin arasındadır.
:::

::: hint exr:hlf-uranium
$t$ milyon yıl geriye gitmek her miktarı $2^{t/H}$ ile çarpar. Bu yüzden oran $2^{t/704 - t/4470}$ ile çarpılır. $2^{t/704 - t/4470} = \frac{3}{0.72}$ denklemini çözün. Cevap yaklaşık 1700 milyon (1.7 milyar) yıl öncesidir.
:::

::: hint exr:hlf-not-converse
$n \le t < n + 1$ ise $n + 1 \le t + 1 < n + 2$ olur. $Q$ her saat boyunca sabittir. $b > 1$ olan üstel bir model ise artandır, $0 < b < 1$ ise azalandır; hiçbir aralıkta sabit kalmaz. Teorem, bir modelin ikiye katlanma süresi olduğunu söyler. İkiye katlanma süresi olan her fonksiyonun bir model olduğunu söylemez.
:::
