---
title: "Analize hazır"
source: content/S24-precalculus/12-ready-for-calculus/index.md
source_hash: "d89d5505"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İşte üç görev. Birincisi, $y = x^2 e^{-x}$ fonksiyonunun grafiğini çizin. Bir hesap makinesi $x = 1$ için $0.368$, $x = 2$ için $0.541$ ve $x = 3$ için $0.448$ verir. Ama $x = -5$ için $3710$, $x = 20$ için $0.000\,000\,8$ verir. $0.541$, sağ tarafın en yüksek noktası mıdır ve grafiğin tamamı nasıl görünür? İkincisi, $\frac{x^2}{9} + \frac{y^2}{4} = 1$ elipsini çizin. Üçüncüsü, $y = 2^x$ grafiğinin $y$-eksenini kestiği yerdeki eğimi bulun. $(0, 1)$ noktasından $(0.001, 2^{0.001})$ noktasına çizilen kesenin eğimi $0.6934$'tür. Bunun arkasında kesin bir sayı var mıdır?

::: figure fig:rfc-opening {fig=s24-rfc-opening width=1}
Bölümün üç görevi. (a) $y = x^2 e^{-x}$ grafiği; sağ taraftaki en yüksek noktası $x = 2$'dedir. (b) $\frac{x^2}{9} + \frac{y^2}{4} = 1$ elipsi. (c) $y = 2^x$ grafiğinin $(0, 1)$ yakınındaki hâli, bir kesen ve $(0, 1)$ noktasından geçen, eğimi eğrinin oradaki eğimine eşit olan kesikli doğru.
:::

@fig:rfc-opening içindeki resim, bu bölümün ulaştığı cevapları gösteriyor. Bunlar kitabın hedefidir ve neredeyse her bölümü kullanır. Bölüm 1'deki on iki fonksiyona, Bölüm 4'teki elipse, Bölüm 8'deki büyüme merdivenine, Bölüm 9 ile 10'daki eğimlere ve alanlara ihtiyaç duyarlar. Yol boyunca $\cos x = x$ gibi denklemleri çözeriz ve yakınlaştırdığımızda bir eğrinin neden düz göründüğünü görürüz.

::: note {for=teachers}
@sec:rfc-sketch bir çizim için plan verir: tanım kümesi, sıfırlar ve işaret, simetri, uçlar ve bir tablo. $e^u \ge 1 + u$ eşitsizliğini kullanarak ve türev kullanmadan $x^2 e^{-x}$ fonksiyonunun $x = 2$'de zirve yaptığını ispatlar. @sec:rfc-equations, $\cos x = x$ ve $x e^x = 1$ gibi denklemleri grafiklerle, işaret değişimleriyle ve yarıya inen hata sınırıyla birlikte ikiye bölme yöntemiyle çözer. @sec:rfc-slope-area, analizin iki sorusunu $y = 2^x$ için yan yana koyar. 0'daki eğim $\ln 2$, $[0, 1]$ üzerindeki alan $\frac{1}{\ln 2}$'dir ve alan fonksiyonunun eğimi yüksekliktir. @sec:rfc-approximation, $e^x \approx 1 + x$ gibi beş doğrusal yaklaşımı, $x^2$ gibi küçülen hatalarla birlikte ele alır. @sec:rfc-review kitabı gözden geçirir ve kendini sınamak için bir harita verir. En sık yapılan hatalar, bir grafik programının tek bir penceresine güvenmek ve tanım kümesindeki bir boşluğun iki yanındaki işaret değişimini kök sanmaktır. Başka hatalar ise kesen eğiminde $h = 0$ koymak ya da bir yaklaşımı kendi noktasından uzakta kullanmaktır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. on iki temel fonksiyondan kurulan bir fonksiyonun grafiğini tanım kümesinden, sıfırlarından, işaretinden, simetrisinden, uçlarından ve bir tablodan çizmek, bir elipsi denkleminden çizmek;
2. $\cos x = x$ gibi bir denklemin çözümlerinin yerini grafiklerle ve işaret değişimleriyle belirlemek ve onları ikiye bölme yöntemiyle verilen bir doğrulukta bulmak;
3. bir eğrinin bir noktadaki eğimini kesen eğimleriyle, altındaki alanı dikdörtgen toplamlarıyla tahmin etmek ve bu iki sorunun nasıl birbirinin tersi olduğunu açıklamak;
4. $\sqrt{1 + x}$, $(1 + x)^n$, $\sin x$, $e^x$ ve $\ln(1 + x)$ için 0 yakınındaki doğrusal yaklaşımları kullanmak ve hatalarını sınırlamak;
5. kendinizi bütün kitap üzerinde sınamak ve N1 Analiz, A1 Doğrusal Cebir ile F1 İspatlar derslerinin buna ne eklediğini söylemek.

## Başlamadan önce

S9'dan [[compound-interest|bileşik faiz]] bilgisine ihtiyacınız var. S14'ten bir doğrunun [[slope-of-line|eğimi]] gerekir. S17'den [[natural-domain|en geniş tanım kümesi]], [[sign-chart|işaret tabloları]], [[even-function|çift]] ve [[odd-function|tek fonksiyonlar]], [[fixed-point-of-function|sabit noktalar]] ve işaret değişimi kuralı @thm:pgr-ivt gerekir. S18'den Bernoulli eşitsizliği @prop:dbl-bernoulli, sürekli bileşik faizle birlikte [[number-e|$e$ sayısı]] @def:enum-continuous ve [[natural-log|doğal logaritma]] gerekir. S19'dan [[radian|radyan]] ve [[small-angle-approximation|küçük açı yaklaşımı]] gerekir. S20'den [[geometric-sequence|geometrik diziler]] ve toplamları gerekir. S21'den [[binomial-theorem-school|binom teoremi]] gerekir. Bu kitaptan @sec:twf-features kısmındaki özellikler, @sec:nfo-domain-hunt kısmındaki tanım kümeleri ve sıkıştırma teoremi @thm:nfo-sinc gerekir. Ayrıca @sec:con-ellipse kısmındaki elips, @sec:pmc-motion kısmındaki parametrik eğriler, @sec:sql-tends kısmındaki limitler ve büyüme merdiveni @prop:sql-ladder gerekir.
