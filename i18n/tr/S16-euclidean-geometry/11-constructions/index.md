---
title: "Cetvel ve pergel neler yapabilir? Çizimler"
source: content/S16-euclidean-geometry/11-constructions/index.md
source_hash: "7d35975d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S12'de bir açıyı cetvel ve pergelle iki eş açıya ayırdınız. Merkezi $A$ köşesi olan ve kolları $B$ ile $C$ noktalarında kesen bir yay çizin. Merkezleri $B$ ve $C$ olan, aynı yarıçaplı iki yay çizin. Bu yayların kesiştiği noktaya $D$ deyin. $AD$ ışını açıyı iki eş açıya ayırır (@fig:cns-opening (a)). Her açı için üç yay ve bir doğru yeter.

::: figure fig:cns-opening {fig=s16-cns-opening width=0.8}
(a) Üç yay, $\angle BAC$ açısının $AD$ açıortayını bulur. (b) $60^\circ$'lik bir açıyı $20^\circ$'lik üç açıya bölen iki ışın. Cetvel ve pergelle yapılan hiçbir çizim bunları bulamaz.
:::

Şimdi aynı araçlarla bir açıyı üç eşit parçaya bölmeyi deneyin. Bazı açılar için bu kolaydır: $90^\circ$'lik bir açının parçaları $30^\circ$'dir ve bir eşkenar üçgen size $60^\circ$ verir, onu da ikiye bölebilirsiniz. Ama $60^\circ$'lik bir açı için kimse bir yol bulamaz (@fig:cns-opening (b)). Yunan geometriciler bu problemle ve buna benzer iki problemle yaklaşık 2400 yıl önce uğraştı. 1837'de genç bir Fransız matematikçi olan Pierre Wantzel, böyle bir yolun olmadığını ispatladı [@oconnor1997w]. Her açıyı cetvel ve pergelle üç eşit parçaya bölen bir çizim yoktur.

Bir şeyin yapılamayacağı nasıl ispatlanır? Önce araçların tam olarak neler yapabileceğini söylemeliyiz. Sonra bütün çizimlerin taşıdığı, ama $60^\circ$'lik açıyı üç eşit parçaya bölmenin taşımadığı bir özellik bulmalıyız. Bu bölüm birinci kısmı eksiksiz yapar. Bilinen çizimlerin doğru sonuç verdiğini aksiyomlardan ispatlar ve cetvel ile pergelin hangi uzunlukları çizebildiğini bulur. İkinci kısım sonraki bir cildin cebirini gerektirir, bu yüzden bölüm sonucu ifade eder ve nereden geldiğini açıklar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. çember aksiyomunu ifade etmek ve iki çemberin kesişip kesişmediğine yarıçaplardan ve merkezler arasındaki uzaklıktan karar vermek;
2. temel çizimleri (bir doğru parçasını ve bir açıyı kopyalamak, bir doğru parçasını ve bir açıyı iki eş parçaya bölmek, dikmeler ve paraleller çizmek) yapmak ve her birinin doğru sonuç verdiğini ispatlamak;
3. üç kenarı, iki kenarı ile aradaki açısı ya da bir kenarı ile iki açısı verilen bir üçgeni çizmek ve iki kenar ile başka bir açının verdiği üçgenleri saymak;
4. çemberin dışındaki bir noktadan çembere iki teğet çizmek ve tam iki teğet olduğunu ispatlamak;
5. bir doğru parçasını eşit parçalara bölmek ve verilen $a$, $b$ uzunluklarından ve bir birimden $a + b$, $a - b$, $ab$, $a / b$ ve $\sqrt{a}$ uzunluklarını çizmek;
6. antik çağın üç problemini ifade etmek ve hangi sonuçların cetvel ile pergelin bunları çözemeyeceğini gösterdiğini söylemek.

## Başlamadan önce

Bölüm 1'den cetvelin, bir doğrunun iki tarafının ve açıölçerin aksiyomlarını bilmeniz gerekir. Bölüm 2 ile 5 arasından KAK ve KKK eşlik kurallarını (@def:cgr-axiom-sas, @thm:cgr-sss), ikizkenar üçgeni (@thm:cgr-base-angles, @cor:cgr-isosceles-half), paralel doğrular için koşulları (@thm:pll-alternate-parallel), üçgen eşitsizliğini (@thm:iso-triangle-inequality) ve orta dikmeyi (@thm:iso-perp-bisector) bilmeniz gerekir. @sec:cns-lengths kısmı kesenler üzerindeki eşit parçalar teoremini (@thm:pgm-equal-intercepts), temel orantı teoremini (@thm:smr-intercept) ve hipotenüse inen yüksekliği (@thm:pyt-altitude) kullanır. Bölüm 8'den doğru ile çemberi (@prop:cir-line-distance), teğeti (@thm:cir-tangent-radius) ve çapı gören çevre açıyı (@cor:cir-semicircle) bilmeniz gerekir. S12, Bölüm 3'ten de çizimlerin kendilerini, çizilmiş hâlleriyle bilmeniz gerekir.

::: note {for=teachers}
S12 çizimleri kısa gerekçeleriyle, çizim olarak öğretti. Bu bölüm onları ispatlar ve bunun için bir aksiyom daha gerekir: yarıçapları ile merkezleri arasındaki uzaklık üçgen eşitsizliğini sağlayan iki çember kesişir. Öklid bu gerçeği ilk önermesinde ifade etmeden kullanır ve @pit:cns-euclid-gap bunun hikâyesini anlatır. Bölüm sonra uzunluklara geçer: bir birim verilince cetvel ve pergel toplayabilir, çıkarabilir, çarpabilir, bölebilir ve karekök alabilir, başka bir şey yapamaz. Üç klasik problemin imkânsızlığı, ispatı sonra gelen (A5, Bölüm 3) bir teorem olarak dürüstçe ifade edilir. Sınıf, buradaki “imkânsız” sözünün ispatlanmış bir teorem olduğunu, akıllıca bir fikrin henüz bulunmamış olması anlamına gelmediğini duymalıdır. Kısım 1 ve 2 iki derse, Kısım 3 bir derse, Kısım 4 iki derse, Kısım 5 bir derse uygundur. Çizimler çalışmanın bir parçasıdır: bölümdeki her çizim kâğıt üzerinde bir kez yapılmalıdır.
:::
