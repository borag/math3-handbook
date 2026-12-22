---
title: Aralıklarda sürekli fonksiyonlar
source: content/N1-calculus/06-intervals/index.md
source_hash: "ff30096d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulda bir denklemin kökü bir işaret değişiminden bulunur. $x^3 - x - 1$ polinomu $x = 1$ için $-1$, $x = 2$ için $5$ değerini alır. Bu yüzden 1 ile 2 arasında bir yerde “grafik ekseni kesmek zorundadır”. Aynı biçimde kapalı bir aralıkta sürekli bir fonksiyonun “bir en büyük değeri vardır” ve okul yöntemi bu değeri türevi sıfıra eşitleyerek bulur. @fig:int-ivt ilk resmi gösteriyor: yatay bir doğrunun altında başlayıp üstünde biten ve yol üzerinde bu doğruyu kesen bir grafik.

::: figure fig:int-ivt {fig=n1-ivt width=0.8}
$[a, b]$ üzerinde $f(a) < y < f(b)$ koşulunu sağlayan sürekli bir fonksiyon. Grafik, $y$ yüksekliğindeki yatay doğruyu $c_1$, $c_2$ ve $c_3$ noktalarında keser. Ara değer teoremi böyle en az bir nokta olduğunu garanti eder; kaç tane olduğunu ya da nerede bulunduklarını söylemez.
:::

Bölüm 5, “sürekli” kavramını her seferinde tek bir noktada kesinleştirdi. Bu bölüm, bütün bir aralıkta sürekliliğin neler verdiğini ispatlar ve her ispat Bölüm 1'deki $\mathbb{R}$'nin tamlığını kullanır. Önce ara değer teoremi gelir; ispatı ikiye bölmeyle yapılır ve bu ispat aynı zamanda bir algoritmadır. Teorem, derecesi tek sayı olan polinomların köklerini ve sabit noktaları verir. Ardından uç değer teoremi gelir; ispatı Bölüm 3'teki Bolzano-Weierstrass teoreminden geçer. Sonra düzgün süreklilik, bütün noktalarda aynı anda işe yarayan tek bir $\delta$ ister. Bölüm, sürekli ve kesin artan bir fonksiyonun tersiyle biter; bu ters de süreklidir. Buradan $n$. dereceden köklerin sürekliliği ve Bölüm 16'da logaritmanın sürekliliği çıkar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir denklemin verilen bir aralıkta kökü olduğunu ispatlamak ve kökü ikiye bölmeyle istenen duyarlıkta bulmak, hata ve adım sayısı için ispatlanmış bir sınırla;
- derecesi tek sayı olan her polinomun bir gerçek kökü olduğunu ve $[a, b]$ aralığını kendi içine gönderen her sürekli fonksiyonun bir sabit noktası olduğunu ispatlamak;
- uç değer teoremini ifade etmek ve varsayımlarının her birinin gerekli olduğunu örneklerle göstermek;
- bir fonksiyonun düzgün sürekli olup olmadığına karar vermek: bütün noktalar için işe yarayan bir $\delta$ ile ya da böyle bir $\delta$ olmadığını gösteren iki diziyle;
- bir aralıkta sürekli ve birebir bir fonksiyonun kesin monoton olduğunu ve tersinin sürekli olduğunu ispatlamak.

## Ön koşullar

Bölüm 5'ten bir noktada sürekliliği (@def:continuous-at), onun dizilerle ifadesini (@cor:cont-sequential) ve sürekli bir fonksiyonun bir noktanın yakınında işaretini koruduğunu (@prop:cont-sign) bilmeniz gerekir. Bölüm 1'den aralıkları (@def:reals-interval), iç içe aralıklar özelliğini (@prop:reals-nested-intervals), supremumu (@def:reals-supremum) ve onun yaklaşım özelliğini (@prop:reals-sup-approx) bilmeniz gerekir. Bölüm 2 ve 3'ten dizilerin limitlerini (@def:sequence-limit), limitlerin kesin olmayan eşitsizlikleri koruduğunu (@prop:limit-preserves-le) ve Bolzano-Weierstrass teoremini (@thm:bolzano-weierstrass) bilmeniz gerekir. Birebir fonksiyonlar ve ters fonksiyonlar F1, Bölüm 5'tekilerdir. $\exp$, $\ln$ ve $\sin$ fonksiyonları yalnızca örneklerde ve alıştırmalarda görünür; Bölüm 16 onları tanımlar.
