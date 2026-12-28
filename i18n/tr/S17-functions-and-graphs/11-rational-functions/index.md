---
title: "Rasyonel fonksiyonlar ve asimptotlar"
source: content/S17-functions-and-graphs/11-rational-functions/index.md
source_hash: "fdb0ddaa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

100 litre temiz su tutan bir tank var. $t = 0$ anından başlayarak, her litresinde 30 gram tuz bulunan tuzlu su dakikada 5 litre hızla tanka akıyor ve tank taşmıyor. $t$ dakika sonra tankta $100 + 5t$ litre su ve $30 \cdot 5t = 150t$ gram tuz vardır. Böylece litre başına gram cinsinden derişim şudur:
$$ c(t) = \frac{150t}{100 + 5t} = \frac{30t}{t + 20}. $$
Başlangıçta derişim 0'dır. Derişim hiçbir zaman akan suyun derişimi olan 30'a ulaşamaz ama 30'a istediğimiz kadar yaklaşır. @fig:rfn-opening, problemin zamanları için ve bütün $t$ sayıları için grafiği gösteriyor.

::: figure fig:rfn-opening {fig=s17-rfn-opening width=1}
(a) $0 \le t \le 200$ için $c(t) = \frac{30t}{t + 20}$ derişimi. Grafik 0'dan yükselir ve noktalı $c = 30$ doğrusuna yaklaşır. (b) Aynı formül, $t \ne -20$ olan bütün $t$ değerleri için. Solda ikinci bir kol görünür ve iki kol da noktalı $c = 30$ ve $t = -20$ doğrularına yaklaşır.
:::

$c$ fonksiyonu iki polinomun bölümüdür. Bu tür fonksiyonlara rasyonel fonksiyon denir. Bunların grafiklerinin, polinom grafiklerinde bulunmayan özellikleri vardır. Paydanın 0 olduğu yerde grafik düşey bir doğru boyunca yukarı ya da aşağı gidebilir ya da grafiğin tek bir noktası eksik olabilir. Orijinden uzakta grafik yatay bir doğruya ya da eğik bir doğruya yaklaşabilir. Bu doğrulara grafiğin asimptotları denir. Bu bölümde asimptotları formülden buluruz, resimlerin söylediği gibi davrandıklarını ispatlarız ve rasyonel fonksiyonların grafiklerini kabaca çizeriz.

::: note {for=teachers}
Kısım 1 rasyonel fonksiyonları tanımlar ve $\frac1x$, $\frac{1}{x^2}$ eğrilerini ve ötelenmiş $\frac{ax + b}{cx + d}$ eğrilerini inceler. Kısım 2, paydanın payın kökü olmayan bir kökünün düşey asimptot verdiğini ispatlar ve boşlukları ele alır. Kısım 3, Bölüm 7'deki @prop:pdiv-proper-small sınırını kullanarak yatay asimptotların üç durumunu derecelerden ispatlar. Kısım 4 eğik asimptotlar için aynısını yapar ve bir asimptot doğrusunun tek olduğunu ispatlar. Kısım 5 bilgileri kabaca çizim için bir yöntemde birleştirir. “Limit” sözcüğü kullanılmaz; tanımlar eşitsizliklerle yazılır ve N1 bunları limite dönüştürür.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir rasyonel fonksiyonun tanım kümesini, grafiğinin eksenleri kestiği noktaları ve boşluklarını bulmak;
2. düşey asimptotları bulmak ve grafiğin hangi tarafta yukarı, hangi tarafta aşağı gittiğini söylemek;
3. yatay ya da eğik asimptotu derecelerden ve bölmeyle bulmak ve grafiğin asimptotun hangi tarafında kaldığını söylemek;
4. bir rasyonel fonksiyonun işaret tablosunu yapmak ve grafiğini kabaca çizmek;
5. bir rasyonel fonksiyonun grafiğini tank gibi problemlerde kullanmak.

## Başlamadan önce

Bölüm 1'den en geniş tanım kümesini (@def:dom-natural) bilmeniz gerekir. Bölüm 2 ve 3'ten ötelenmiş grafikleri (@thm:tr-combined) ve bir noktaya göre simetriyi (@thm:eo-centre) bilmeniz gerekir. Bölüm 7'den bölme teoremini (@thm:pdiv-division), bir polinom artı basit kesir yazımını (@prop:pdiv-fraction), basit kesirler için sınırı (@prop:pdiv-proper-small) ve ortak kökleri (@prop:pdiv-common-roots) bilmeniz gerekir. Bölüm 10'dan katlılıkları, bir polinomun bir noktanın yakınındaki işaretini (@lem:pgr-near) ve işaret tablolarını (@thm:pgr-sign-between) bilmeniz gerekir.
