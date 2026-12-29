---
title: "Gerçek kapalı cisimler ve Tarski teoremi"
source: content/F8-model-theory/06-real-closed-fields/index.md
source_hash: "06c66b17"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^3 - 3x + 1$'in kaç gerçek kökü vardır ve bunlar nerededir? Resim olmadan ve yaklaşık değerler kullanmadan cevap verebiliriz. Dört polinom yazın, bir sayı koyun ve işaret değişimlerini sayın. @fig:rcfm-opening bu sayımı grafiğin yanında gösterir.

::: figure fig:rcfm-opening {fig=f8-rcfm-opening width=0.9}
$p(x) = x^3 - 3x + 1$'in $[-2.2, 2.2]$ aralığındaki grafiği. $-2, 0, 1, 2$ noktalarının her birinin altında $p$'nin Sturm zincirindeki dört polinomun işaretleri ve işaret değişimlerinin sayısı durur. Bu sayı her kökte bir azalır. Resim, grafiğin aralığın dışında kalan ve başka kök bulunmayan kısmını göstermez.
:::

Yöntem Sturm'e aittir. Yalnızca bir cismin işlemlerini ve sıralamayı kullanır. Bu yüzden polinomların ara değer özelliğine sahip olduğu her sıralı cisimde işler. Bu cisimler *gerçek kapalı cisimler*dir. Bunların, Artin ile Schreier'in bulduğu, bütünüyle cebirsel bir betimlemesi vardır: $-1$ bir kareler toplamı değildir ve daha büyük hiçbir cebirsel genişlemede bu özellik yoktur.

Tarski, gerçek kapalı cisimler teorisinde sıralı cisimler dilinde niceleyici eleme olduğunu ispatladı. O hâlde gerçek sayılar hakkında $+$, $\cdot$, $<$ ve gerçek sayılar üzerinde niceleyiciler kullanan her ifade niceleyicisiz bir ifadeye denktir, dolayısıyla ona karar verilebilir. Noktalar sayı çiftleri olduğundan elemanter geometri de bunun bir parçasıdır.

Kısım 6.1 kökleri sayar ve dördüncü dereceden bir polinomun hiçbir zaman negatif olmaması için bir koşul bulur. Kısım 6.2 ve 6.3 sıralamaları ve gerçek kapalı cisimleri ele alır, Kısım 6.4 ise Sturm teoremini ispatlar. Kısım 6.5 sıralı bir cismin gerçek kapanışını kurar. Kısım 6.6, Tarski teoremini Bölüm 4'teki testle ispatlar. Kısım 6.7 tanımlanabilir kümeleri betimler, Kısım 6.8 ise Hilbert'in on yedinci problemini çözer. Kısım 6.9, bir algoritma olan ikinci bir ispat verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir cismin bir sıralaması olup olmadığına karar vermek ve küçük cisimlerin bütün sıralamalarını bulmak;
2. bir cismin gerçek kapalı olduğunu dört denk koşuldan biriyle ispatlamak;
3. bir polinomun bir aralıktaki farklı gerçek köklerini bir Sturm zinciriyle, elle ve bir programla saymak;
4. sıralı bir cismin gerçek kapanışını kurmak ve tek olduğunu ispatlamak;
5. gerçek kapalı cisimler teorisinde niceleyici eleme olduğunu, teorinin tam ve karar verilebilir olduğunu ispatlamak;
6. doğrunun tanımlanabilir alt kümelerini ve tanımlanabilir fonksiyonların büyümesini betimlemek ve bazı fonksiyonların tanımlanabilir olmadığını ispatlamak;
7. hiçbir zaman negatif olmayan bir polinomu rasyonel fonksiyonların karelerinin toplamı olarak yazmak ve polinomların neden yetmediğini açıklamak.

## Ön koşullar

Bölüm 4'ten eleme testi (@thm:qelm-test), küçük bir yapıyla tamlık (@prop:qelm-complete) ve elemeden karara giden yol (@rem:qelm-decision) gerekir. Cebirden N1'deki [[ordered-field|sıralı cisim]] (@def:reals-ordered-field), kesirler cisimleri (@thm:idom-fraction-field), ilkel elemanlar (@thm:sepn-primitive-element), Galois eşlemesi (@thm:ftgt-fundamental), Sylow alt grupları (@thm:syl-first) ve cebirsel kapanışlar (@thm:aclo-existence, @thm:aclo-uniqueness) gerekir. Zorn lemması (@thm:cho-zorn) sıralamaları ve gerçek kapanışları verir. Bölüm 5 gerekli değildir, ama karşılaştırmak yararlı olur.
