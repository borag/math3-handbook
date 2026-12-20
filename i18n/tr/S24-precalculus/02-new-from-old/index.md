---
title: "Eski fonksiyonlardan yeni fonksiyonlar: toplamlar, çarpımlar, bölümler ve bileşkeler"
source: content/S24-precalculus/02-new-from-old/index.md
source_hash: "88f65690"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = x$ doğrusunu ve $y = \sin x$ dalgasını aynı eksen takımına çizin. Şimdi her noktada iki yüksekliği toplayın, sonra çarpın. $y = x + \sin x$ grafiği doğru gibi yükselir ve onun çevresinde dalgalanır. $y = x \sin x$ grafiği $y = x$ ve $y = -x$ doğruları arasında salınır ve $x$ 0'dan uzaklaştıkça salınımları büyür. Tek bir değer hesaplamadan, böyle bir grafiği onu oluşturan iki grafikten tahmin edebilir misiniz?

::: figure fig:nfo-opening {fig=s24-nfo-opening width=0.95}
Solda: $y = x + \sin x$ toplamı (düz çizgi), $y = x$ doğrusunun (kesikli çizgi) çevresinde dalgalanır ve $y = x - 1$ ile $y = x + 1$ arasında kalır. Sağda: $y = x \sin x$ çarpımı (düz çizgi), $y = x$ ve $y = -x$ doğruları (kesikli çizgi) arasında salınır ve $\sin x = \pm 1$ olduğu yerlerde onlara değer.
:::

@fig:nfo-opening her iki cevabı da gösteriyor. Bilimde karşılaştığınız fonksiyonların çoğu, Bölüm 1'deki on iki fonksiyondan birkaç yolla kurulur: onları toplarız, çarparız, böleriz ve birini ötekinin içine koyarız. Bu bölüm, yeni fonksiyonun grafiğini parçalarının grafiklerinden okur ve yeni fonksiyonun tanımlı olduğu sayıları bulur.

::: note {for=teachers}
@sec:nfo-sums-products fonksiyonları toplar ve çarpar, sonucu parçaların grafiklerinden okur; ana örnek sönümlü dalgadır. @sec:nfo-quotients fonksiyonları böler: düşey asimptotlar, boşluklar, işaretler ve 0 yakınında $\cos x$ ile 1 arasında sıkışan $\frac{\sin x}{x}$ bölümü. @sec:nfo-compositions bir fonksiyonu ötekinin içine koyar, bir formülü basit adımlardan oluşan bir zincire ayırır ve sıranın önemli olduğunu gösterir. @sec:nfo-transformations $a f(b(x - c)) + d$ ifadesini tek bir kuralla ele alır ve $|f(x)|$ ile $f(|x|)$ ifadelerini karşılaştırır. @sec:nfo-domain-hunt, her parça için bir koşul çözerek birleşik bir fonksiyonun tanım kümesini bulur. Sık yapılan hatalar şunlardır: $f(g(x))$ ifadesini bir çarpım gibi okumak, $f(2x - 6)$ grafiğini 3 yerine 6 ötelemek ve önce formülü sadeleştirip tanım kümesinin bir noktasını kaybetmek ($\ln (x^2) = 2 \ln x$ örneğindeki gibi). Öğrencilerden bütünü çizmeden önce parçaları çizmelerini isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. iki fonksiyonun toplamını ve çarpımını grafiklerinden çizmek;
2. bir bölümün nerede düşey asimptota, boşluğa ya da sıfıra sahip olduğunu söylemek ve her aralıktaki işaretini bulmak;
3. $x$, 0'a yaklaşırken $\frac{\sin x}{x}$ ifadesinin neden 1'e yaklaştığını açıklamak;
4. $e^{-x^2}$ ya da $\sqrt{1 - x^2}$ gibi bir formülü basit fonksiyonlardan oluşan bir zincir olarak yazmak;
5. $f$ fonksiyonunun grafiğinden $y = a f(b(x - c)) + d$ grafiğini çizmek;
6. köklerden, logaritmalardan ve kesirlerden kurulan bir fonksiyonun tanım kümesini bulmak.

## Başlamadan önce

S17'den [[function-value|fonksiyonun değeri]], [[natural-domain|en geniş tanım kümesi]], [[function-composition|bileşke]], bir grafiğin [[vertical-shift|ötelemeleri]] ve [[vertical-stretch|uzatmaları]], [[even-function|çift]] ve [[odd-function|tek fonksiyonlar]], bir [[rational-function|rasyonel fonksiyonun]] [[vertical-asymptote|düşey asimptotları]] ve [[hole-of-graph|boşlukları]] ile [[sign-chart|işaret tabloları]] gerekir. S19'dan [[unit-circle|birim çember]], [[radian|radyanlar]] ve sinüs ile kosinüsün grafikleri gerekir. Bölüm 1'den on iki temel fonksiyonun grafikleri gerekir.
