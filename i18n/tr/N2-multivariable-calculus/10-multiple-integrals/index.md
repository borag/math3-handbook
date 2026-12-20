---
title: Katlı integraller
source: content/N2-multivariable-calculus/10-multiple-integrals/index.md
source_hash: "813f6dc7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çadır kare biçiminde bir zemin üzerinde duruyor ve çadırın çatısı, bu karenin üzerinde $f(x, y)$ fonksiyonunun grafiğidir. İçinde ne kadar hava var? N1'de bir grafiğin altındaki alan ince dikdörtgenlerden elde edilmişti. Burada bir grafiğin altındaki hacim ince sütunlardan elde edilir. Kareyi küçük karelere bölün, her küçük karenin üzerine yüksekliği $f$'nin orada aldığı bir değer olan bir sütun koyun ve sütunların hacimlerini toplayın. @fig:mult-riemann-boxes, eğri bir çatının altındaki on altı sütunu gösteriyor. Kareler küçüldükçe sütunların hacimlerinin toplamı tek bir sayıya yaklaşır. Bu sayı, $f$'nin kare üzerindeki integralidir.

::: figure fig:mult-riemann-boxes {fig=n2-riemann-boxes width=0.6}
$f(x, y) = 2.2 - (x^2 + y^2)/4$ fonksiyonunun $[0, 2] \times [0, 2]$ üzerindeki alt toplamı. Bölüntü, 16 eşit kareye ayırmadır. Her karenin üzerindeki sütunun yüksekliği, $f$'nin o karedeki en küçük değeridir. Bu değer, orijinden en uzak köşedeki değerdir. Sütunlar grafiğin altında kalır. Toplam hacimleri $L(f, P) = 5.05$ ve integral $8.8 - 8/3 \approx 6.133$'tür.
:::

Tanım, N1'deki Bölüm 10'un tanımının, aralıkların yerine kutularla yazılmış bir kopyasıdır. Yeni iş iki yerdedir. Birincisi, düzlemde bir daire gibi bir bölge bir kutu değildir ve kenarı eğridir. Bölge üzerinde integral almak için fonksiyonu 0 ile bir kutuya genişletiriz ve kenardaki sıçramaların zarar vermediğini göstermemiz gerekir. Kenar kesin bir anlamda küçükse, yani içeriği sıfır ise zarar vermezler. İkincisi, toplamlarla verilen bir tanım hesaplamak için uygun bir yol değildir. Fubini teoremi, bir çift katlı integrali art arda alınan tek değişkenli iki integral olarak hesaplar. Sonra her birine analizin temel teoremi uygulanır.

Bu bölüm bir kutu üzerindeki integrali tanımlar ve sürekli fonksiyonların integrallenebilir olduğunu ispatlar. İçeriği sıfır olan kümeleri ve kenarının içeriği sıfır olan bir bölge üzerindeki integrali tanımlar. Fubini teoremini bir kutu üzerinde bütün ayrıntılarıyla ispatlar ve teoremi iki grafik arasında kalan bölgelere genişletir. Bu bölgelerde integrasyon sırası bir seçime dönüşür. Sonra alanları, hacimleri, kütleleri ve kütle merkezlerini hesaplar. İki kısa kısım, bir bilgisayarın bir katlı integrali çarpım kurallarıyla ve rastgele noktalarla nasıl bulduğunu, bölge ya da fonksiyon sınırlı olmadığında ne olduğunu gösterir. Bölüm, Lebesgue integralinin neyi değiştirdiğiyle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sınırlı bir fonksiyonun bir kutu üzerindeki integralini alt ve üst toplamlarla tanımlamak ve sürekli fonksiyonların integrallenebilir olduğunu ispatlamak;
- bir kümenin içeriğinin sıfır olduğunu göstermek ve kenarının içeriği sıfır olan bir bölge üzerinde integral almak;
- Fubini teoremini bir kutu üzerinde ispatlamak ve çift ve üç katlı integralleri ardışık integraller olarak hesaplamak;
- bir bölgeyi iki sırayla eşitsizliklerle tanımlamak ve integrasyon sırasını değiştirmek;
- alanları, hacimleri, kütleleri, kütle merkezlerini ve eylemsizlik momentlerini hesaplamak;
- bir katlı integrali bir çarpım kuralıyla ve rastgele noktalarla tahmin etmek ve hatalarını karşılaştırmak;
- sınırlı olmayan bir fonksiyonun iki ardışık integralinin neden farklı olabileceğini açıklamak.

## Ön koşullar

N1'den, alt ve üst toplamlarla Riemann integralini (@def:lower-sum, @def:upper-sum, @def:riemann-integral, @thm:riemann-criterion), analizin temel teoremini (@thm:ftc-second), has olmayan integralleri (@def:improper-integral) ve Gauss integralini (@thm:gaussian-integral) bilmeniz gerekir. Bu ciltten kompakt kümeleri (@thm:heine-borel), uç değer teoremini (@thm:extreme-value-rn), düzgün sürekliliği (@thm:uniform-continuity-rn) ve bir kümenin sınırını (@def:boundary) bilmeniz gerekir. @sec:mult-cubature için P1'den bir rastgele değişkenin varyansını (@def:variance) bilmeniz gerekir.
