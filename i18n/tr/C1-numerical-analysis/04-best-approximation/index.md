---
title: En iyi yaklaşım ve Chebyshev polinomları
source: content/C1-numerical-analysis/04-best-approximation/index.md
source_hash: "ad94d3d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3 önce noktaları sabitledi, sonra interpolasyon polinomunun ne kadar iyi olduğunu sordu. Bu bölüm soruyu tersinden soruyor: $n$ dereceli bütün polinomlar arasında hangisi $f$'ye en yakındır ve ne kadar yakındır? Maksimum normu için cevabın açık bir biçimi vardır. @fig:bap-opening içindeki resim, $[-1, 1]$ aralığında $e^{x}$ için 4. dereceden en iyi polinomun hatasını gösterir.

::: figure fig:bap-opening {fig=c1-bap-opening width=0.95}
$[-1, 1]$ aralığında $e^{x}$ için 4. dereceden en iyi yaklaşım $p^*$'ın hatası $e^{x} - p^*(x)$, $10^{-4}$ biriminde. Hata, $E_4 = 5.4667 \cdot 10^{-4}$ olmak üzere kesikli $\pm E_4$ doğrularına altı noktada (noktalar) dokunur. Bu noktalarda işaretler dönüşümlüdür ve aralığın iki ucu da bu noktalar arasındadır.
:::

Hata, dereceden iki fazla olan altı noktada $+E_4$ ile $-E_4$ arasında salınır. @sec:bap-minimax içindeki eşit salınım teoremi, en iyi yaklaşımın bu örüntüyle belirlendiğini söyler ve Remez algoritması $p^*$'ı hesaplamak için bu örüntüyü kullanır. Bölüm yol boyunca 2-normunu ele alır. Orada en iyi yaklaşım bir ortogonal izdüşümdür ve kötü koşullu tek terimlilerin yerini ortogonal polinomlar alır. Sonra bu türün en basit problemini kesin olarak çözen Chebyshev polinomlarını ele alır. Ardından Chebyshev serisi $E_n(f)$'nin ne kadar hızlı azaldığını açıklar. Son kısım, Chebyshev noktalarında interpolasyonun neredeyse en iyi yaklaşım kadar iyi ve çok daha ucuz olduğunu gösterir.

Programlar `examples/C1/approx/` içindedir ve her şekil, sayılarını denetleyen ve `figs/C1/` içinde bulunan bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu boyutlu bir alt uzaydan en iyi yaklaşımın var olduğunu ispatlamak ve ne zaman tek olduğuna karar vermek;
- ortogonal polinomlarla en küçük kareler yaklaşımlarını hesaplamak ve Hilbert matrisinin bunları bulmak için neden kötü bir yol olduğunu açıklamak;
- Legendre ve Chebyshev polinomları için üç terimli indirgeme bağıntısını kullanmak ve $T_n$'nin en küçüklük özelliğini ispatlamak;
- eşit salınım teoremini ifade etmek ve ispatlamak, en iyi yaklaşım için bir adayı denetlemekte kullanmak;
- Remez algoritmasını çalıştırmak ve her adımda $E_n(f)$'yi iki sınır arasına almak;
- $f$'nin Chebyshev katsayılarını pürüzsüzlüğü ile sınırlamak ve bir Chebyshev interpolasyon polinomunun verilen bir doğruluk için kaç noktaya ihtiyaç duyduğunu kestirmek.

## Ön koşullar

N1'den [[uniform-norm|düzgün norm]] (@def:uniform-norm), uç değer teoremi (@thm:extreme-value) ve Weierstrass yaklaşım teoremi (@thm:weierstrass-approximation) gerekir. N2'den [[norm]] aksiyomları (@def:rn-norm), $\mathbb{R}^{m}$ üzerinde normların denkliği (@thm:norms-equivalent) ve Heine-Borel teoremi (@thm:heine-borel) gerekir. A1'den [[inner-product|iç çarpımlar]] ve [[orthogonal-projection|ortogonal izdüşüm]] (@thm:best-approximation), [[gram-schmidt|Gram-Schmidt yöntemi]] (@thm:gram-schmidt), [[normal-equations|normal denklemler]] (@def:normal-equations) ve Fourier katsayıları (@def:fourier-coefficient) gerekir. Bölüm 3 düğüm polinomunu (@def:itp-node-polynomial), Chebyshev noktalarını (@def:itp-chebyshev-points) ve Lebesgue eşitsizliğini (@thm:itp-lebesgue) verir.
