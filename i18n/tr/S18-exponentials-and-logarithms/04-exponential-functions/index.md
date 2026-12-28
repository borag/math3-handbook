---
title: "Üstel fonksiyonlar ve grafikleri"
source: content/S18-exponentials-and-logarithms/04-exponential-functions/index.md
source_hash: "689f88ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = x^2$ ve $y = 2^x$ eğrilerini aynı eksen takımında çizin. $x = 2$ noktasında ikisi de 4 değerini, $x = 4$ noktasında ikisi de 16 değerini verir. Bu noktaların arasında parabol daha yukarıdadır ve solda iki eğri üçüncü kez kesişir. Sağda çok uzakta hangi eğri daha yukarıdadır? $y = 2^x$ eğrisi solda $x$ eksenine hiç ulaşır mı? Ve bir eğrinin yalnızca birkaç noktasını görürsek üstel bir eğriyi bir parabolden nasıl ayırt edebiliriz?

::: figure fig:expf-opening {fig=s18-expf-opening width=0.85}
$-2.5 \le x \le 5$ için $y = x^2$ ve $y = 2^x$ eğrileri. Yaklaşık $x = -0.767$, $x = 2$ ve $x = 4$ noktalarında kesişirler. Solda $2^x$ eğrisi $x$ eksenine yakın ilerler.
:::

Bölüm 3, her $b > 0$ tabanı ve her $x$ gerçek sayı üssü için $b^x$ ifadesine bir anlam verdi. Böylece $x \mapsto b^x$ bütün gerçek sayılar üzerinde tanımlı bir fonksiyondur. Bu bölümde onu bir fonksiyon olarak, S17'nin araçlarıyla inceleyeceğiz: tanım kümesi ve görüntü kümesi, grafiği, dönüşümleri ve tersi. Grafiğin $x$ ekseniyle hiç kesişmediğini, her pozitif yüksekliğe yalnızca bir kez ulaştığını ve taban 1'den büyükse sonunda $x$'in her kuvvetini geçtiğini ispatlayacağız. Ayrıca üstel eğrileri verilere uyduracağız.

::: note {for=teachers}
@sec:expf-definition üstel fonksiyonu tanımlar ve Bölüm 1'deki noktaları bir eğriye dönüştürür. @sec:expf-properties grafiğin biçimini ispatlar. Görüntü kümesinin bütün pozitif sayılar olduğunun ispatı bir aralığı tekrar tekrar ikiye böler ve Bölüm 3'teki gerçek sayıların tamlığını kullanır; Bölüm 7'deki logaritmaya hazırlık yapar. @sec:expf-moving, $b^x$ fonksiyonunun ötelemesinin bir uzatma olduğunu ve bütün tabanların tek bir biçim verdiğini gösterir; burada en sık görülen hata asimptotla ilgilidir. @sec:expf-two-points iki noktadan geçen $a \cdot b^x$ eğrisini uydurur ve doğrusal ile üstel modelleri karşılaştırır. @sec:expf-vs-powers, $x \ge 5$ için $2^x > x^2$ olduğunu ve tabanı 1'den büyük her üstel fonksiyonun her kuvveti geçtiğini ispatlar. @sec:expf-vs-powers kısmındaki gerçek sayılarla ilgili kısım ilk okumada atlanabilir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir üstel fonksiyonu tanımak ve grafiğini bir tablodan çizmek;
2. $y = b^x$ için tanım kümesini, görüntü kümesini, sıralamayı ve asimptotu, hem $b > 1$ hem de $0 < b < 1$ durumunda söylemek ve ispatlamak;
3. $y = b^x$ grafiğini ötelemek ve yeni asimptotu, görüntü kümesini ve $x$-kesenini ve $y$-kesenini bulmak;
4. iki noktadan geçen $y = a \cdot b^x$ eğrisini bulmak ve doğrusal ile üstel model arasında karar vermek;
5. $n \ge 5$ için $2^n > n^2$ olduğunu ve tabanı 1'den büyük her üstel fonksiyonun $x$'in her kuvvetini geçtiğini ispatlamak.

## Başlamadan önce

Bölüm 1'den [[growth-factor|büyüme çarpanını]], [[initial-value|başlangıç değerini]], Bernoulli eşitsizliğini (@prop:dbl-bernoulli) ve @prop:dbl-wins önermesindeki yarışı bilmeniz gerekir. Bölüm 2'den $2^{3/2} = 2\sqrt{2}$ gibi [[rational-exponent|kesirli üsleri]] bilmeniz gerekir. Bölüm 3'ten [[real-exponent|gerçek sayı üsleri]], onların kurallarını (@thm:rexp-laws) ve sıralama kuralını (@prop:rexp-order-real) bilmeniz gerekir. S17'den bir fonksiyonun [[function-domain|tanım kümesini]] ve [[function-range|görüntü kümesini]] (Bölüm 1), grafiklerin dönüşümlerini (Bölüm 2), birebir fonksiyonları (Bölüm 6) ve asimptotları (Bölüm 11) bilmeniz gerekir.
