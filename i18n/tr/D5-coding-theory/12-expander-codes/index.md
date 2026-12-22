---
title: "Genişletici kodlar ve doğrusal zamanda çözme"
source: content/D5-coding-theory/12-expander-codes/index.md
source_hash: "c1aaacbc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her denetim yalnızca birkaç harf okuyorsa bir kod kelimesini denetlemek ucuzdur. Yanlış bir kelimeyi düzeltmek çok daha zor görünür. Önceki bölümlerin çözücüleri denklemler çözer ya da polinomlar çarpar ve yaptıkları iş uzunluktan daha hızlı büyür. Bir çözücü, denetimin kendisi kadar ucuz olabilir mi?

::: figure fig:expc-opening {fig=d5-expc-opening width=0.62}
Bir çizge olarak $[7, 4]$ Hamming kodu. Yedi konum solda, üç denetim sağdadır. Bir kelime, ancak ve ancak her denetimde o denetime bağlı konumların harflerinin toplamı 0 ise bir kod kelimesidir.
:::

Bu bölümde bir kod bir çizgedir (@fig:expc-opening) ve çözücü her seferinde bir bit çevirir. Her adım, bir konumun yakınındaki birkaç denetime bakar. Uygun çizgeler için bu küçük adımlar konumların sabit bir kesrine kadar hatayı düzeltir ve bütün adımlar birlikte uzunlukla orantılı bir zaman alır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir denetim matrisinin Tanner çizgesini çizmek ve kodunun oranını derecelerle sınırlamak;
- iki parçalı genişleticinin ne olduğunu söylemek ve rastgele çizgelerin genişletici olduğunu ispatlamak;
- bir kodun en küçük uzaklığını çizgesinin genişlemesinden bulmak;
- bit çevirerek çözmek ve bunun, konumların sabit bir kesrine kadar hatayı doğrusal zamanda düzelttiğini ispatlamak;
- bir çizgenin ayrıtları üzerindeki bir kodun uzaklığını çizgenin özdeğerleriyle sınırlamak.

## Ön koşullar

Bölüm 2'den denetim matrisleri, Bölüm 4'ten asimptotik olarak iyi aileler (@def:cbd-asymptotically-good) gerekir. D1'den iki parçalı çizgeler, dereceler ve bir toplamın beklenen değeri gerekir. Kısım 12.6, A1'in spektral teoremini (@thm:spectral-real) kullanır.
