---
title: "Bir eğri ne kadar diktir? Kesenlerin eğimleri"
source: content/S24-precalculus/09-secant-slopes/index.md
source_hash: "0f4c8836"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = 2^x$ grafiği $(0, 1)$ noktasında ne kadar diktir? Bir doğrunun her yerde tek bir eğimi vardır, ama bu eğri sağa gittikçe dikleşir. $(0, 1)$ noktasından $(1, 2)$ noktasına giden doğrunun eğimi 1'dir, $(-1, \frac12)$ noktasından $(0, 1)$ noktasına giden doğrunun eğimi ise $\frac12$'dir. Eğri $(0, 1)$ noktasında ikinci doğrudan daha dik, birinciden ise daha az dik olmalıdır. İkinci noktayı yaklaştırın: $(0, 1)$ noktasından $(0.1, 2^{0.1})$ noktasına giden doğrunun eğimi $0.7177$, $(-0.1, 2^{-0.1})$ noktasından $(0, 1)$ noktasına giden doğrunun eğimi $0.6697$'dir. $h = \pm 0.001$ ile iki eğim $0.6934$ ve $0.6929$ olur. Bunların hepsinin arasında kalan tek bir sayı var mı ve onu hesap makinesi olmadan bulabilir miyiz?

::: figure fig:sec-opening {fig=s24-sec-opening width=0.85}
$y = 2^x$ grafiğinin $(0, 1)$ yakınındaki görünümü. $(0, 1)$ noktasından grafiğin $x = 1$ ve $x = -1$ noktalarına giden, eğimleri 1 ve $\frac12$ olan doğrular çizilmiştir. $(0, 1)$ noktasından geçen kesikli doğrunun eğimi $0.693$'tür. Bu doğru diğer ikisinin arasında kalır ve eğriye $(0, 1)$ noktasında değer.
:::

@fig:sec-opening içindeki resim, iki doğruyu ve aralarında kalan, eğriye değen üçüncü bir doğruyu gösterir. Bir eğrinin iki noktasından geçen doğruya kesen denir ve eğimi, yüksekliğin değişiminin $x$'in değişimine bölümüdür. Eğrinin bir noktadaki eğimi, ikinci nokta birinciye yaklaştıkça kesenlerin eğimlerinin yakınsadığı sayıdır. Bölüm 8, bu “yakınsama” fikrine diziler için kesin bir anlam verdi. Burada onu $h = \frac1n$ adımlarıyla kullanırız. Aynı fikir, bir arabanın bir andaki hızını, bir nüfusun bir zamandaki artışını ve @sec:twelve-functions içindeki her grafiğin dikliğini verir. Bölümün sonunda her fonksiyonun yanında ikinci bir fonksiyon bulunur: eğim fonksiyonu. Bu fonksiyon, birincinin her noktada ne kadar dik olduğunu söyler.

::: note {for=teachers}
@sec:sec-average-rate, bir fonksiyonun bir aralıktaki ortalama değişim oranını tanımlar ve bunu bir kesenin eğimi olarak okur. Hızın birimi vardır: hareket eden araba için saniyede metre, bir kasaba için yılda kişi. @sec:sec-shrinking, $h$ adımını küçültür, noktanın iki yanından kesen eğimi tabloları yapar ve bir eğrinin bir noktadaki eğimini @sec:sequence-limits içindeki dizi limitleriyle tanımlar. Ayrıca $|x|$ grafiğinin köşesinde eğim olmadığını gösterir. @sec:sec-powers, $x^n$ fonksiyonunun eğimlerini S21'deki binom teoremiyle, $\frac1x$ ve $\sqrt x$ fonksiyonlarınınkini ise eşlenik ile bulur. @sec:sec-exp-sin, $e^x$ fonksiyonunun 0'daki eğimini S18'deki kirişlerden, $\sin x$ fonksiyonunun 0'daki eğimini @thm:nfo-sinc ile bulur. Bunları üs kuralları ve toplam formülleriyle her noktaya taşır. @sec:sec-slope-function, eğimleri eğim fonksiyonlarında toplar, bir grafikten eğim fonksiyonunun grafiğini çizer ve eğimin bir zirvede ve bir çukurda 0 olduğunu gösterir. İki yaygın hata, kesen eğimine $h = 0$ koyup $\frac00$ bulmak ve bir tabloya yalnızca bir yandan güvenmektir. Diğer ikisi, toplam değişimi toplam süreye bölmek yerine iki hızın ortalamasını almak ve derece ile çalışmaktır. Eğim sözcüğünü olduğu gibi koruyoruz: N1 bu fikre fonksiyon limitleriyle resmî adını verir. Bir hesap tablosu, tabloları hızla yapmayı sağlar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir fonksiyonun bir aralıktaki ortalama değişim oranını hesaplamak, ona birim vermek ve eğimi bu hız olan kesen doğruyu çizmek;
2. bir noktanın iki yanından kesen eğimi tablosu yapmak ve tablodan ve cebirden, eğrinin orada bir eğimi olup olmadığına karar vermek;
3. $y = x^n$ fonksiyonunun $x = a$ noktasındaki eğiminin $n a^{n-1}$ olduğunu ispatlamak, $\frac1x$, $\sqrt x$ ve bu tür fonksiyonların toplamlarının eğimlerini bulmak;
4. $e^x$, $2^x$, $\sin x$ ve $\cos x$ fonksiyonlarının her noktadaki eğimlerini bulmak;
5. bir fonksiyonun eğim fonksiyonunu yazmak ve grafiğini çizmek, eğim fonksiyonunun sıfırlarını kullanarak zirveleri ve çukurları bulmak.

## Başlamadan önce

S9'dan [[average-speed|ortalama hız]] gerekir. S14'ten bir doğrunun [[slope-of-line|eğimi]] ve [[point-slope-form|nokta-eğim biçimi]] gerekir. S15'ten [[laws-of-exponents|üs kuralları]], [[difference-of-squares|iki kare farkı]] ile [[conjugate-surd|eşlenik]] ve @prop:sys-tangent-slope ile bir parabolün teğeti gerekir. S16'dan bir çemberin [[secant-line|keseni]] gerekir. S17'den [[absolute-value-function|mutlak değer fonksiyonu]] gerekir. S18'den [[natural-exponential|doğal üstel fonksiyon]], onun kirişleri @prop:enum-chord, sıralama kuralı @prop:rexp-order-real ve [[natural-log|doğal logaritma]] gerekir. S19'dan [[radian|radyan]] ve [[addition-formulas|toplam formülleri]] gerekir. S21'den [[binomial-theorem-school|binom teoremi]] gerekir. Bu kitaptan @thm:nfo-sinc içindeki $\frac{\sin x}{x}$ için sıkıştırma, @sec:pmc-speed içindeki hızlar ve @sec:sequence-limits içinden limit @def:sql-limit, kurallar @thm:sql-rules, sıkıştırma @thm:sql-squeeze ve fonksiyonların içindeki limitler @prop:sql-inside gerekir.
