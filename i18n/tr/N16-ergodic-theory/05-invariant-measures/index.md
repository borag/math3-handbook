---
title: "Sürekli dönüşümlerin değişmez ölçüleri ve tek türlü ergodiklik"
source: content/N16-ergodic-theory/05-invariant-measures/index.md
source_hash: "d255c2c6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n = 1, 2, 3, \dots$ için $2^{n^2}$ sayıları $2, 16, 512, 65\,536, 33\,554\,432, \dots$, bunların ilk basamakları ise $2, 1, 5, 6, 3, 6, 5, 1, 2, 1, \dots$ olur. Bu basamakların ne kadarı $1$'dir? @fig:uqe-opening, $n \le 1000$ için dokuz basamağın oranlarını gösterir. Bu oranlar, N10'un $2^n$ kuvvetleri için çemberin bir dönmesiyle ispatladığı Benford yasasına yakındır. $n^2$ üsleri için başka bir dönüşüme ihtiyacımız var.

::: figure fig:uqe-opening {fig=n16-uqe-opening width=0.95}
$1 \le n \le 1000$ için $2^{n^2}$ sayıları arasında her ilk basamağın oranı ve Benford yasası $\log_{10}(1 + \frac1d)$.
:::

Bölüm 3'ün ergodik teoremleri hemen hemen her noktada ne olduğunu söyler. Burada ise nokta bellidir ve sıfır ölçülü bir küme onu içerebilir. Bu bölüm kompakt bir uzayın sürekli bir dönüşümünü alır ve onun bütün değişmez ölçülerine birlikte bakar. Yalnız bir tane varsa her sürekli fonksiyonun ortalamaları her noktada yakınsar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- değişmez ölçüler kümesinin uç noktalarının ergodik ölçüler olduğunu ve böyle bir ölçünün hemen hemen her noktasının jenerik olduğunu ispatlamak;
- bir tam kaydırmanın değişmez ölçülerine periyodik yörüngelerle yaklaşmak;
- kompakt bir grubun bir dönmesinin ne zaman tek türlü ergodik olduğuna karar vermek;
- Weyl'in polinomlar üzerine teoremini çarpık çarpımlarla ispatlamak;
- ilkel bir yerine koymanın kelimelerinin sıklıklarını bulmak;
- birden çok değişmez ölçüsü olan minimal bir dönüşüm söylemek.

## Ön koşullar

Bölüm 1'den sistemlere, çarpık çarpımlara ve ergodikliğe (@def:mps-system, @def:mps-skew, @thm:mps-ergodic-forms), ayrıca noktasal ergodik teoreme (@thm:bkh-birkhoff) ihtiyacınız var. N10'dan tek türlü ergodik dönüşümlere (@def:erg-uniquely-ergodic, @thm:erg-unique-uniform), Weyl ölçütüne (@thm:erg-weyl) ve dizi uzaylarına (@def:symb-cylinder) ihtiyacınız var. N6 ve N7'den pozitif fonksiyonellerin ölçülerine (@thm:rmk-riesz) ve zayıf-yıldız topolojisine (@prop:wtop-sequential, @thm:wtop-krein-milman) ihtiyacınız var. @sec:uqe-substitutions, A2'deki Perron ve Frobenius teoremini kullanır (@thm:man-perron-frobenius).

Bu bölümde $X$, Borel kümeleriyle birlikte, boş olmayan kompakt bir metrik uzaydır ve $T : X \to X$ süreklidir. Dönüşümün tersinir olması gerekmez; dolayısıyla ikiye katlama dönüşümü ve tek yönlü kaydırmalar da kapsanır.
