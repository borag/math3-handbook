---
title: "Çarparak ilerleyen ölçekler: desibel, pH ve deprem büyüklükleri"
source: content/S18-exponentials-and-logarithms/11-log-scales/index.md
source_hash: "16da8a8b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Genç bir kulağın duyabildiği en sessiz ses, her metrekareden yaklaşık $10^{-12}$ vat taşır. 30 m uzaktaki bir jet motoru ise her metrekareden yaklaşık 10 vat taşır. İkinci sayı, birincinin on milyon milyon katıdır. Yine de kulak iki sesi de duyar ve kimse “jet, on milyon milyon kat daha gürültülü” demez. İnsanlar jetin yaklaşık 130 desibel, bir fısıltının ise yaklaşık 30 desibel olduğunu söyler. @fig:lsc-opening günlük hayattaki sesleri bu ölçek üzerinde gösteriyor.

::: figure fig:lsc-opening {fig=s18-lsc-opening width=1}
Seslerden oluşan bir merdiven. Çizginin üstünde desibel cinsinden ses düzeyi, altında metrekare başına vat cinsinden şiddet var. Her 10 dB'lik adım şiddeti 10 ile çarpar. Bu yüzden jetin 130 dB'i, duyma eşiğindeki şiddetin $10^{13}$ katıdır.
:::

0 ile 130 arasındaki sayılar neden 10'un 13 kuvvetlik bir aralığını anlatıyor? Cevap [[common-logarithm|onluk logaritmadır]]. Desibel, bir oranın içindeki 10 çarpanlarını sayar. Asitlik ölçeği, bir depremin büyüklüğü ve bir yıldızın kadiri de aynısını yapar. Bu ölçeklerin her birinde sabit bir sayı eklemek, niceliği sabit bir çarpanla çarpmak anlamına gelir. Bu bölümde çarparak ilerleyen bu ölçekleri inceliyoruz. Onları okuyacağız, onlarla hesap yapacağız ve ölçeğin logaritmik olduğunu unutan insanların yaptığı hataları öğreneceğiz.

::: note {for=teachers}
@sec:lsc-orders büyüklük mertebesini ve logaritmik ölçeği tanımlar, ayrıca logaritmik ölçekte iki sayının ortasının onların geometrik ortalaması olduğunu ispatlar. @sec:lsc-decibels, @sec:lsc-ph ve @sec:lsc-earthquakes üç ölçeği gerçek verilerle işler. Her biri Bölüm 8'deki logaritmanın özelliklerini aynı biçimde kullanır, böylece öğrenciler ölçekleri karşılaştırabilir. @sec:lsc-stars-music, ölçeğin tersine işlediği yıldız kadirlerini ve tabanın 2 olduğu müzikteki yarım sesleri ekler. Her kısım için bir ders planlayın. Telefondaki bir ses ölçer uygulaması ya da bir paket pH kâğıdı, sınıfta iyi bir çalışma sağlar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir sayının büyüklük mertebesini bulmak ve sayıları logaritmik ölçek üzerine yerleştirmek;
2. iki gücün oranını desibele, desibeli de orana çevirmek, birlikte çalışan iki kaynağın düzeyini bulmak;
3. bir çözeltinin pH değerini hidrojen iyonu derişiminden ve tersini hesaplamak;
4. iki depremi dalgalarının genliğine ve enerjisine göre karşılaştırmak;
5. iki yıldızın parlaklığını kadirlerinden karşılaştırmak ve iki nota arasındaki yarım sesleri saymak.

## Başlamadan önce

Bölüm 7'den [[common-logarithm|onluk logaritmayı]] bilmeniz gerekir: $\log x = \log_{10} x$, $10^y = x$ eşitliğini sağlayan $y$ üssüdür. Ayrıca $10^{\log x} = x$ ve $\log 10^y = y$ eşitliklerini (@prop:logd-cancel) ve [[log-function|logaritma fonksiyonunun]] artan olduğunu (@thm:logd-inverse) bilmeniz gerekir. Bölüm 8'den [[laws-of-logarithms|logaritmanın özelliklerini]], özellikle $\log(xy) = \log x + \log y$, $\log \frac{x}{y} = \log x - \log y$ ve $\log x^r = r \log x$ eşitliklerini, ayrıca $\log_2$ için [[change-of-base|taban değiştirmeyi]] bilmeniz gerekir. S15'ten $3.2 \cdot 10^5$ gibi [[scientific-notation|bilimsel gösterimi]] de bilmeniz gerekir.
