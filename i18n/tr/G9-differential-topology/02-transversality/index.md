---
title: Transversallik
source: content/G9-differential-topology/02-transversality/index.md
source_hash: "44a0ce37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$y = 1/2$ doğrusu $y = x^2$ parabolünü iki noktada keser, $y = -1/2$ doğrusu ise onunla hiç kesişmez. Bu doğrulardan birini biraz iterseniz nokta sayısı aynı kalır. $y = 0$ doğrusu parabole bir noktada değer. Bu doğrunun hemen hemen her itilişi, @fig:trnv-opening ile gösterildiği gibi, ya iki nokta verir ya da hiç nokta vermez. Birinci türden resimler küçük bir değişiklikten sonra da aynı kalır, ikinci türden bir resim ise birinci türden bir resme dönüştürülebilir.

::: figure fig:trnv-opening {fig=g9-trnv-opening width=1.0}
Bir parabol ile $c = 1/2$, $0$ ve $-1/2$ için $y = c$ doğruları ve $c$'nin fonksiyonu olarak ortak noktaların sayısı. (a) $y = 1/2$ doğrusu parabolü iki kez keser. (b) $y = 0$ doğrusu ona değer. (c) $y = -1/2$ doğrusu onunla kesişmez. (d) Nokta sayısı her $c \neq 0$ yakınında sabittir ve $c = 0$'da sıçrar.
:::

Bu bölüm her iki gözlemi de manifoldlar arası dönüşümler için teoremlere dönüştürür. Bu teoremlerle, genel konumdaki bir dönüşümün neye benzediğini buluruz. Bu kitabın sonraki her bölümü bu araçlarla bir şeyi genel konuma getirir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sınırı olan bir manifoldun bir dönüşümünün bir altmanifolda transversal olup olmadığına karar vermek ve altmanifoldun ters görüntüsünü doğru sınırıyla bulmak;
- sürekli bir dönüşümün yerine ona yakın pürüzsüz bir dönüşüm, pürüzsüz dönüşümlerin bir homotopisinin yerine de pürüzsüz bir homotopi koymak;
- bir dönüşümü bir altmanifolda transversal olana kadar hareket ettirmek ve onu zaten transversal olduğu kapalı bir kümenin yakınında sabit tutmak;
- bir altmanifoldun tümleyeninin nasıl bağlantılı olduğunu bulmak ve bir yüzeyin bir dönüşümünü 5 veya daha büyük boyutta bir gömmeye dönüştürmek;
- kompakt bir manifoldun daldırmalarının, gömmelerinin ve transversal dönüşümlerinin, birinci türevleri küçük olan küçük değişikliklerden sonra da bu özelliklerini koruduğunu ispatlamak;
- genel konumdaki bir dönüşümün sahip olabileceği tekil noktaları jetleri kullanarak listelemek;
- iki kapalı eğrinin kesişmelerini bir programla saymak ve sayımın doğru olduğunu belgelemek.

## Ön koşullar

G4'ten, ters görüntüleri ve aileleriyle birlikte [[transverse-maps|transversal]] dönüşümler (@def:pou-transverse, @prop:pou-transversality, @prop:pou-parametric), [[smooth-homotopy|pürüzsüz homotopiler]] (@def:pou-smooth-homotopy), [[smooth-partition-of-unity|birimin ayrışımları]] (@thm:pou-partition-exists) ve Sard teoremi (@thm:pou-sard) gerekir. Ayrıca [[manifold-with-boundary|sınırı olan manifoldlar]] (@def:smf-manifold-with-boundary) ve [[normal-bundle|normal demet]] (@def:vbd-normal-bundle) gerekir. Bölüm 1'den sınırı olan ters görüntüler (@thm:msrd-preimage-boundary) ve kapalı gömmeler (@thm:msrd-whitney) gerekir. @sec:trnv-complement kısmında G5'teki [[fundamental-group|temel grup]] (@def:fgrp-fundamental-group) kullanılır. Bu kısmı atlayan bir okurun homotopi gruplarına ihtiyacı yoktur.
