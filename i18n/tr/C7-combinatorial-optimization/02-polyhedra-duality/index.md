---
title: Çokyüzlüler ve doğrusal programlarda dualite
source: content/C7-combinatorial-optimization/02-polyhedra-duality/index.md
source_hash: "1e85fa5f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hiçbir ayrıtın iki ucu birden seçilemiyorsa bir üçgende kaç köşe seçebiliriz? Bir. Aynı soru için bir doğrusal program bir buçuk der. @fig:pldy-opening nedenini gösterir. Programın, koordinatları yarımlar olan bir köşesi vardır ve bir eşitsizlik daha bu köşeyi kesip atar.

::: figure fig:pldy-opening {fig=c7-pldy-opening width=0.95}
Bir üçgen çizge ve uzayda iki politop. Sol: her ayrıt, uçlarından en çok birine izin verir. Orta: $x \ge 0$ ve üç ayrıt için $x_i + x_j \le 1$ olan noktalar. Bu politopun beş köşesi vardır. İşaretli olan $(1/2, 1/2, 1/2)$'dir. Sağ: $x_1 + x_2 + x_3 \le 1$ eşitsizliği onu kesip atar ve kalan dört köşe tam sayı noktalarıdır.
:::

Bu resim cildin planıdır. Kombinatoryal bir problem bir politopa, olurlu kümeleri de köşelere dönüşür. Politopun eşitsizliklerini bilirsek doğrusal programlama problemi çözer, dualite de cevabı ispatlar. Hangi eşitsizlikler gereklidir, hiçbirinin eksik olmadığını nasıl ispatlarız ve üstel sayıda eşitsizlik varsa ne olur?

Kısım 2.1 üçgeni elle onarır. Kısım 2.2, maliyeti doğrusal olan her problemi bir politopa dönüştürür. Kısım 2.3'te, bu cildin kullandığı biçimleriyle dualite ve Farkas lemması vardır. Kısım 2.4 ve 2.5, bir çokyüzlünün yüzlerini en küçüklerinden fasetlere kadar inceler. Kısım 2.6 ve 2.7 köşelerin tam sayı olması için iki test verir; biri optimal değerlerle, öbürü dual ile. Kısım 2.8, yazılamayacak kadar çok eşitsizliği olan bir politop üzerinde optimizasyon yapar. Kısım 2.9 aynı şeyi uygulamada, her seferinde bir eşitsizlik ekleyen bir döngüyle yapar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kombinatoryal bir problemi, geliş vektörlerinin örtüsü üzerinde bir doğrusal program olarak yazmak;
- eşitsizlikleri, denklemleri ve serbest bilinmeyenleri olan bir programın dualini yazmak ve tamamlayıcı gevşekliği kullanmak;
- bir çokyüzlünün yüzlerini ve boyutlarını bulmak ve bir eşitsizliğin bir faset tanımlayıp tanımlamadığını test etmek;
- bir çokyüzlünün tam sayılı olduğunu, Edmonds ve Giles teoremiyle ya da tümüyle dual tam sayılı bir sistemle ispatlamak ve tümüyle dual tam sayılılığın neden çokyüzlüye değil sisteme ait olduğunu söylemek;
- bir eşitsizlik ailesinin ayırma problemini ifade etmek ve elipsoit yönteminin onu nasıl kullandığını açıklamak;
- dual simpleks yöntemiyle, kesin kesirlerle bir kesme döngüsü çalıştırmak.

## Ön koşullar

C4'ten çokyüzlüler ve [[extreme-point|uç noktaları]] (@prop:cvxs-extreme-active), [[farkas-lemma-cones|Farkas lemması]] (@thm:cvxs-farkas), standart biçimdeki [[linear-program|doğrusal programlar]], [[simplex-method|simpleks yöntemi]] (@alg:lpsx-tableau) ve dualite teoremi (@thm:lpsx-duality) gerekir. A1'den bir matrisin [[rank-of-matrix|rank]]ı (@def:rank) ve determinantlar gerekir. Kısım 2.8 pozitif tanımlı matrisler kullanır.
