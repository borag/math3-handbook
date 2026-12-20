---
title: "Sabit oranlar ve yarı logaritmik çizimler"
source: content/S24-precalculus/11-fitting-models/02-fit-ratios.md
source_hash: "59ab0976"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:fit-differences kısmının sonundaki tasarruf hesabı her yıl aynı 1.1 çarpanıyla büyüdü ve farkları hiçbir zaman sabitlenmedi. Bu tür büyümede çıkarmak yerine böleriz. Sonra logaritma alırız. Logaritma bölmeyi yeniden çıkarmaya, eğriyi de bir doğruya dönüştürür.

## Sabit oranlar

::: proposition prop:fit-ratios (Tablolardan üstel modeller)
Bir tablonun adımları eşit ve $h$ olsun, değerleri $y_i$ pozitif olsun. Tablonun noktaları, ancak ve ancak bütün $\frac{y_{i+1}}{y_i}$ oranları aynı $r$ sayısı ise $a > 0$ ve $b > 0$ olmak üzere bir $y = a \cdot b^x$ [[exponential-model|üstel modelin]] grafiği üzerinde yer alır. O zaman $b = r^{1/h}$ ve $a = y_1 \, b^{-x_1}$ olur.
:::

::: proof
Her $i$ için $y_i = a\,b^{x_i}$ ise her $i$ için $\frac{y_{i+1}}{y_i} = \frac{a\,b^{x_i + h}}{a\,b^{x_i}} = b^h$ olur.

Tersine, bütün oranlar $r$ olsun. O zaman değerler bir [[geometric-sequence|geometrik dizi]] oluşturur ve $y_i = y_1 r^{i-1}$ olur. $i - 1 = \frac{x_i - x_1}{h}$ ve $b = r^{1/h}$ ile bu, $y_i = y_1\,b^{x_i - x_1} = \left(y_1 b^{-x_1}\right) b^{x_i}$ olur.
:::

Demek ki $x$'teki eşit adımlar $y$'yi aynı çarpanla çarpıyorsa model üsteldir. Eşit adımlar aynı miktarı ekliyorsa model doğrusaldır. Üstel bir modelin farkları da aynı örüntüyü yeniden gösterir.

::: proposition prop:fit-exp-differences (Bir üstel modelin farkları)
Bir tablonun adımları eşit ve $h$ olsun, $y_i = a\,b^{x_i}$ olsun. O zaman $y_{i+1} - y_i = (b^h - 1)\,y_i$ olur. Yani birinci farklar değerlerle orantılıdır ve aynı $b^h$ oranıyla bir geometrik dizi oluşturur.
:::

::: proof
$y_{i+1} - y_i = a\,b^{x_i}\,b^h - a\,b^{x_i} = (b^h - 1)\,a\,b^{x_i} = (b^h - 1)\,y_i$. Her fark, bir değerin aynı katıdır. Bu yüzden komşu iki farkın oranı, komşu iki değerin oranı olan $b^h$'ye eşittir.
:::

Tasarruf hesabının farkları bu yüzden 100, 110, 121 idi: her biri bir değerin onda biriydi. Fark satırlarının her biri de üstteki satırın büyümesini bu yüzden tekrar eder.

## Yarı logaritmik çizim

Ölçülen değerlerin oranları hiçbir zaman tam olarak eşit olmaz. Doğru niceliği çizersek bir resim, oranların eşite yakın olup olmadığını hemen gösterir.

::: definition def:fit-semilog (Yarı logaritmik çizim)
$(x_1, y_1), \dots, (x_n, y_n)$ her $y_i > 0$ olan veriler olsun. Verinin **yarı logaritmik çizim**i, $(x_i, \log y_i)$ noktalarının çizimidir. Yatay eksen olağan ölçeğe sahiptir, düşey eksen $\log y$ değerlerini taşır.
:::

Burada $\log$, S18'deki gibi 10 tabanında [[logarithm|onluk logaritma]]dır. Düşey eksen, $y$ değerleri $\log y$ yüksekliklerine yazılarak işaretlenirse çizim, S18'deki [[semi-log-graph|yarı logaritmik grafik]]tir ve yarı logaritmik kâğıda çizilir. Resim aynıdır, yalnızca etiketler farklıdır.

::: theorem thm:fit-semilog (Üstel modeller yarı logaritmik çizimde doğrudur)
$a > 0$ ve $b > 0$ olsun. $(x, y)$ noktaları, ancak ve ancak $(x, \log y)$ noktaları $Y = mx + c$ doğrusu üzerinde ise $y = a \cdot b^x$ grafiği üzerinde yer alır. Burada $m$ ve $c$ şunlardır:
$$ m = \log b, \qquad c = \log a. $$
Tersine, $(x, \log y)$ noktaları $Y = mx + c$ doğrusu üzerindeyse $y = 10^c \cdot \left(10^m\right)^x$ olur.
:::

::: proof
@thm:logl-product ve @thm:logl-power çarpım ve kuvvet kuralları gereğince $\log\left(a\,b^x\right) = \log a + x \log b$ olur. Bu yüzden $y = a\,b^x$ eşitliği, belirtilen $m$ ve $c$ ile $\log y = mx + c$ verir. Tersine, $\log y = mx + c$ eşitliği, logaritmanın tanımına ve üs kurallarına göre $y = 10^{mx + c} = 10^c \cdot \left(10^m\right)^x$ demektir.
:::

Doğru bize modeli söyler. Eğimi $m$, $x$'in her birimi için büyüme çarpanını verir: $b = 10^m$. Doğrunun $x = 0$'daki yüksekliği $c$ ise başlangıç değerini verir: $a = 10^c$. Yükselen bir doğru, $m > 0$, her birim için yüzde $100(b - 1)$ büyüme demektir. [[doubling-time|İkiye katlanma süresi]], doğrunun $\log 2$ kadar yükseldiği yatay uzaklıktır, yani $\frac{\log 2}{m}$ olur. Alçalan bir doğru, $m < 0$, azalma demektir ve [[half-life|yarı ömrü]] $\frac{\log 2}{-m}$ olur.

## Nüfus

::: example ex:fit-census (Amerika Birleşik Devletleri, 1790 ile 1860 arası)
Amerika Birleşik Devletleri nüfus sayımları, milyon olarak şu nüfusları saydı [@forstall1996].

| yıl | 1790 | 1800 | 1810 | 1820 | 1830 | 1840 | 1850 | 1860 |
|---|---|---|---|---|---|---|---|---|
| $P$ | 3.929 | 5.308 | 7.240 | 9.638 | 12.866 | 17.069 | 23.192 | 31.443 |
| $\log P$ | 0.594 | 0.725 | 0.860 | 0.984 | 1.109 | 1.232 | 1.365 | 1.498 |

Komşu sayımların oranları $1.351$, $1.364$, $1.331$, $1.335$, $1.327$, $1.359$ ve $1.356$'dır. Birbirine yakındırlar, bu yüzden üstel bir model iyi bir tahmindir. $n$, 1790'dan sonraki on yıl sayısı olsun. Yarı logaritmik çizimde ilk ve son noktadan geçen doğrunun eğimi şudur:
$$ m = \frac{1.498 - 0.594}{7} = 0.129 \text{ (on yıl başına)}. $$
Böylece on yıl başına $b = 10^{0.129} = 1.346$ ve model $P = 3.929 \cdot 1.346^n$ milyondur. Yıl başına çarpan $1.346^{1/10} = 1.030$'dur, yani yılda yüzde 3 büyüme. İkiye katlanma süresi $\frac{0.301}{0.129} = 2.33$ on yıldır, yaklaşık 23 yıl.
:::

@fig:fit-census yarı logaritmik çizimi gösteriyor. Her nokta doğrunun $0.015$ yakınındadır ve $0.015$'lik bir yükseklik $10^{0.015} = 1.035$ çarpanına karşılık gelir. Bu yüzden her sayım modelin yüzde 4 yakınındadır.

::: figure fig:fit-census {fig=s24-fit-census width=0.85}
Amerika Birleşik Devletleri nüfusunun 1790 ile 1860 arasındaki yarı logaritmik çizimi ve ilk ile son noktadan geçen doğru. Doğru her on yılda $0.129$ yükselir, yani $1.346$ çarpanı kadar.
:::

## Soğuma

90 derecedeki bir fincan kahve, 20 derecelik bir odada duruyor. Bir sınıf her 5 dakikada bir sıcaklığını, $T$'yi okuyor.

| $t$ (dk) | 0 | 5 | 10 | 15 | 20 | 25 | 30 |
|---|---|---|---|---|---|---|---|
| $T$ | 90.0 | 79.6 | 70.4 | 63.1 | 56.4 | 51.2 | 46.5 |
| $T - 20$ | 70.0 | 59.6 | 50.4 | 43.1 | 36.4 | 31.2 | 26.5 |

Sıcaklıkların oranları $0.884$, $0.884$, $0.896$, $0.894$, $0.908$ ve $0.908$'dir. Yukarı doğru kayıyorlar, bu yüzden $T$'nin kendisi bir üstel modele uymaz. Bu şaşırtıcı değildir: $b < 1$ olan bir üstel model 0'a doğru azalır, oysa kahve oda sıcaklığı olan 20 dereceye doğru soğur. Oda sıcaklığının üstündeki $T - 20$ fazlalığının oranları $0.851$, $0.846$, $0.855$, $0.845$, $0.857$ ve $0.849$'dur ve hepsi $0.85$'e yakındır.

::: example ex:fit-cooling (Kahve için bir model)
$E = T - 20$ fazlalığının yarı logaritmik çiziminde yükseklikler $t = 0$'da $\log 70 = 1.845$ ve $t = 30$'da $\log 26.5 = 1.423$'tür. Bu iki noktadan geçen doğrunun eğimi şudur:
$$ m = \frac{1.423 - 1.845}{30} = -0.0141 \text{ (dakika başına)}, $$
dolayısıyla $b = 10^{-0.0141} = 0.968$. Fazlalık her dakika kendisinin yüzde 3.2'sini kaybeder ve yarı ömrü $\frac{0.301}{0.0141} = 21$ dakikadır. Model şudur:
$$ T = 20 + 70 \cdot 0.968^t. $$
$t = 15$'te $63.1$ derece verir, ölçülen değer budur.
:::

@fig:fit-cooling düzeyin neden önemli olduğunu gösteriyor. $T - 20$'nin logaritmaları bir doğru üzerinde yer alır, $T$'nin logaritmaları ise bükülür.

::: figure fig:fit-cooling {fig=s24-fit-cooling width=0.9}
(a) Kahvenin sıcaklıkları, kesik çizgiyle çizilen oda sıcaklığına doğru düşer. (b) Yarı logaritmik çizimde $(t, \log(T - 20))$ noktaları bir doğru üzerinde yer alır, $(t, \log T)$ noktaları ise bükülür ve düzleşir.
:::

::: pitfall pit:fit-level (Önce düzeyi çıkarın)
$L \ne 0$ değerinde düzleşen bir nicelik kendisi üstel değildir ama düzeyden uzaklığı $|y - L|$ üstel olabilir. $y$'nin değil, $y - L$'nin logaritmasını alın. Aynı biçimde, yarı logaritmik çizimde 0 ya da negatif değerlere yer yoktur. S18'deki @pit:hlf-no-zero kutusu bunu uyarır.
:::

::: check chk:fit-ratios
1. Tabloda $x = 0, 1, 2, 3$ ve $y = 5, 15, 45, 135$ var. Bir model bulun.
2. Tabloda $x = 0, 2, 4, 6$ ve $y = 80, 20, 5, 1.25$ var. $y = a \cdot b^x$ biçiminde bir model bulun.
3. Bir verinin yarı logaritmik çizimi $\log y = 0.3 + 0.05x$ doğrusu üzerinde yer alıyor. Modeli, $x$'in her birimi için yüzde kaç büyüme olduğunu ve ikiye katlanma süresini bulun.
4. Logaritma almadan önce kahvenin sıcaklıklarından neden 20 çıkardık?
:::
