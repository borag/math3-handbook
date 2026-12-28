---
title: "İşaret tabloları: eşitsizlikleri çözmek"
source: content/S17-functions-and-graphs/12-sign-charts/index.md
source_hash: "c630e0e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şu eşitsizlik hangi $x$ sayıları için sağlanır:
$$ x^3 - 2x^2 - 5x + 6 > 0? $$
Bazı sayıları deneyebiliriz. $x = 0$ için değer 6, $x = 2$ için $-4$, $x = 4$ için 18'dir. Ama birkaç deneme, deneme noktalarının arasında ne olduğunu bize söylemez. Çıkış yolu çarpanlarına ayırmaktır. Bölüm 8'deki çarpan teoremine göre şu eşitlik vardır:
$$ x^3 - 2x^2 - 5x + 6 = (x + 2)(x - 1)(x - 3). $$
Her çarpan işaretini yalnızca bir noktada değiştirir. Bu yüzden $-2$, 1 ve 3 noktaları sayı doğrusunu dört aralığa böler ve her aralıkta çarpımın işareti değişemez. Cevap, @fig:sgn-opening içindeki gibi $-2 < x < 1$ ya da $x > 3$'tür.

::: figure fig:sgn-opening {fig=s17-sgn-opening width=0.8}
$y = x^3 - 2x^2 - 5x + 6 = (x + 2)(x - 1)(x - 3)$ fonksiyonunun grafiği. Grafiğin $x$ ekseninin yukarısında kalan parçaları mavi, aşağısında kalan parçaları gridir. $x$ ekseni üzerindeki kalın doğru parçaları, eşitsizliğin $-2 < x < 1$ ya da $x > 3$ çözümünü gösterir.
:::

Bu bölüm fikri bir yönteme, yani işaret tablosuna dönüştürür. Yöntem, polinomlu ve kesirli eşitsizlikler için işe yarar. Biraz dikkatle mutlak değerli ve kareköklü eşitsizlikler için de işe yarar. Bölümün sonunda onu en geniş tanım kümelerini bulmak ve iki grafiği karşılaştırmak için kullanırız. Bir karton parçasından katlayabileceğimiz en büyük kutuyu da grafik ve türev kullanmadan buluruz.

::: note {for=teachers}
Bölümün tek bir merkezî sonucu vardır, @thm:sgn-constant: birinci dereceden çarpanların çarpımı, ardışık kökler arasında işaretini korur. Kısım 1 bunu çarpımlar için işaret kuralından (@prop:sgn-product) ispatlar ve işaret tablosunu kurar. Kısım 2 çarpanların kuvvetlerini (@thm:sgn-multiplicity) ve kökü olmayan ikinci dereceden çarpanları (@prop:sgn-no-root) ekler. Kısım 3 bir bölümü çarpıma indirger (@prop:sgn-quotient). Kısım 4, kare almanın çözümleri ne zaman değiştirmediğini inceler (@prop:sgn-square, @prop:sgn-sqrt). Kısım 5'te uygulamalar ve bir kutunun en büyük hacminin ispatı vardır. Sık yapılan hatalar şunlardır: $r - x$ biçiminde bir çarpan (@pit:sgn-reversed-factor), gözden kaçan tek noktalık bir çözüm (@pit:sgn-lost-point), işareti bilinmeyen bir ifadeyle çarpma (@pit:sgn-multiply) ve negatif olabilen bir tarafın karesini alma (@pit:sgn-squaring). Bölüm 10 ve 11 gerekmez: bu bölüm kullandığı bütün işaret bilgilerini kendisi ispatlar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir çarpımın ya da bölümün işaretini çarpanlarının işaretlerinden bulmak ve birinci dereceden çarpanların çarpımının kökleri arasında işaretini koruduğunu ispatlamak;
2. bir işaret tablosu yapmak ve bir eşitsizliğin çözümlerini ondan okumak;
3. tekrarlı köklü ve kökü olmayan ikinci dereceden çarpanlı polinom eşitsizliklerini çözmek;
4. rasyonel eşitsizlikleri, işareti bilinmeyen bir ifadeyle çarpmadan çözmek;
5. mutlak değerli ve kareköklü eşitsizlikleri, durumlara ayırarak ya da iki tarafın da sıfır veya pozitif olduğu yerde kare alarak çözmek;
6. işaret tablolarını en geniş tanım kümelerini bulmak, grafikleri karşılaştırmak ve kutular ile çitler hakkındaki soruları cevaplamak için kullanmak.

## Başlamadan önce

S11'den [[inequality|eşitsizlikleri]] ve sıralamayı koruyan ya da çeviren işlemleri (@prop:ine-moves) bilmeniz gerekir. Bölüm 1'den [[interval-of-numbers|aralıkları]] ve gösterimlerini (@def:dom-interval) ve bir formülün [[natural-domain|en geniş tanım kümesini]] (@def:dom-natural) bilmeniz gerekir. Bölüm 1, $(x - a)(x - b)$ ifadesinin işaretini de bulmuştu (@prop:dom-two-factors). Bu bölüm aynı işi herhangi sayıda çarpan için yapar. Bir polinomu çarpanlarına ayırmak için çarpan teoremi (@thm:rft-factor) ve rasyonel kök teoremi (@thm:rrt-rational-root) gerekir. S15'ten [[discriminant|diskriminantı]] ve diskriminantı negatif olan ikinci dereceden bir ifadenin baş katsayısının işaretini taşıdığını (@prop:par-sign) bilmeniz gerekir. Bölüm 4'ten [[absolute-value-function|mutlak değeri]] (@prop:abs-cases, @prop:abs-basic) bilmeniz gerekir.

Bölüm 10, bir polinomun grafiğinin bir kökte $x$ eksenini nasıl kestiğini ya da ona nasıl değdiğini gösterir (@thm:pgr-cross-touch) ve polinomların ilk işaret tablolarını yapar (@thm:pgr-sign-between). Bölüm 11 polinom bölümlerinin grafiklerini çizer. Bu iki bölüm, bu bölümün birçok sonucu için resimler verir, ama buradaki ispatlar onları kullanmaz.
