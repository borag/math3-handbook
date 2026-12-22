---
title: "Baire kategorisi iş başında: düzgün sınırlılık, açık dönüşüm ve kapalı grafik"
source: content/N7-functional-analysis/05-baire-at-work/index.md
source_hash: "c3e1ccfd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T_k f = k \big( f(1/k) - f(0) \big)$, $f$'nin $[0, 1/k]$ üzerindeki keseninin eğimi olsun. Bir $p$ polinomu için $T_k p$, $p'(0)$'a yakınsar, dolayısıyla $T_k p$ sayıları sınırlı kalır. $f(x) = \sqrt{x}$ için sınırlı kalmazlar: $T_k f = \sqrt{k}$'dir. @fig:omap-opening içindeki resim ikisini de gösteriyor. Sup normlu polinomlar üzerinde her $T_k$ sınırlıdır ve aile her noktada sınırlıdır, ama normlar büyür. Tam olan $C[0, 1]$ uzayında bu olamaz ve $\sqrt{x}$ gibi bir fonksiyon ortaya çıkmak zorundadır.

::: figure fig:omap-opening {fig=n7-omap-opening width=0.95}
Solda: $\sqrt{x}$ ve $[0, 1]$, $[0, \frac14]$ ve $[0, \frac1{16}]$ üzerindeki, eğimleri $1$, $2$ ve $4$ olan kesenleri. Sağda: $T_k \sqrt{x} = \sqrt{k}$ eğimleri büyür, oysa $p(x) = x - x^2$ için $T_k p = 1 - 1/k$, $p'(0) = 1$'e yakınsar.
:::

N3, Baire teoremini ve düzgün sınırlılık ilkesini ispatladı. Bu bölüm onları Banach uzaylarına uygular ve orada sınırlı operatörler üzerine üç teorem verirler. Banach-Steinhaus teoremi, operatörlerin ne zaman her noktada yakınsadığına karar verir. Açık dönüşüm teoremi, bir Banach uzayı üzerine sınırlı bir operatörün açık kümeleri açık kümelere gönderdiğini, dolayısıyla sınırlı ve birebir örten bir dönüşümün sınırlı bir tersi olduğunu gösterir. Kapalı grafik teoremi, bir operatörün sınırlı olduğunu, grafiği üzerindeki daha zayıf bir koşuldan ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir operatör dizisinin her noktada yakınsayıp yakınsamadığına, kuadratür kurallarında ve Fourier kısmi toplamlarında olduğu gibi, normlarla karar vermek;
- açık dönüşüm teoremini Baire teoremi ve ardışık yaklaşımla ispatlamak;
- sınırlı ters teoremini kullanarak tam normları karşılaştırmak ve bir dönüşümün örten olmadığını göstermek;
- kapalı grafik teoremiyle bir operatörün sınırlı olduğunu göstermek ve sınırlı olmayan kapalı operatörleri tanımak;
- tümlenmiş bir alt uzay üzerine sınırlı bir izdüşüm bulmak;
- yalnızca birebir örten olduğu bilinen bir türevle, doğrusal olmayan bir integral denklemini Newton yöntemiyle çözmek.

## Ön koşullar

N3'ten Baire teoremi (@thm:baire-category, @cor:baire-category) ve düzgün sınırlılık ilkesi (@thm:baire-uniform-boundedness) gerekir. Ayrıca Weierstrass teoremi (@thm:sw-weierstrass) ile Banach uzaylarında ters fonksiyon teoremi ve Newton yöntemi (@thm:bder-inverse-function, @thm:bder-newton) gerekir. Bölüm 1'den bölüm uzayları ve tümlenmiş alt uzaylar (@def:bsp-quotient-norm, @def:bsp-complemented) gerekir. Bölüm 2'den ortogonal izdüşümler (@prop:hilb-projection-operator) gerekir. Bölüm 3'ten dual uzay ve Volterra operatörü (@def:bop-dual, @def:bop-volterra), Bölüm 4'ten ikinci dual (@def:hahn-bidual) gerekir.

Skalerler gerçektir. Bütün operatörler doğrusaldır ve bir normlu uzay üzerindeki bir operatör, metin ona bir tanım kümesi vermedikçe, sınırlıdır.
