---
title: Siegel lemması ve yardımcı polinomlar
source: content/T8-diophantine-approximation/07-siegels-lemma/index.md
source_hash: "d32d4c83"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kesir $\sqrt[3]{2}$ sayısına ne kadar iyi yaklaşabilir? Liouville teoremi, $\lvert\sqrt[3]{2} - p/q\rvert$ değerinin en az bir sabit çarpı $q^{-3}$ olduğunu söyler. $3$ üssü gerçeğin kendisi midir, yoksa yalnızca bir yöntemin sınırı mıdır? Bu bölüm Thue'nun 1909 tarihli teoremini ispatlar: derecesi $n \geq 3$ olan bir cebirsel sayı için $\frac n2 + 1$ değerinin üzerindeki her üs yalnızca sonlu sayıda kesre izin verir. $\sqrt[3]{2}$ için bu değer $3$ yerine $2.5$ olur. @fig:dsie-exponents, Thue'nun üssünü başka dört teoremin üsleriyle karşılaştırır.

::: figure fig:dsie-exponents {fig=t8-dsie-exponents width=0.85}
$n = 2$ ile $10$ arasındaki dereceler için beş üs. $n = 2$ için hepsi $2$'dir. Siegel'in üssü $3 \leq n \leq 6$ için Thue'nunkine eşittir ve $n = 7$'den itibaren daha küçüktür.
:::

Bu ispat, bu türden sonraki bütün ispatların modelidir. Siegel lemmasıyla iki değişkenli bir polinom kurar ve iki iyi kesirdeki bir değeri üstten ve alttan sınırlar. Önce Siegel lemmasını ardışık minimumlarla iyileştiririz. Sonra indeks, Thue'nun polinomu, bir determinant ve ispat gelir. Son iki kısım, ispatın neyi vermediğini ve Dyson ile Roth'un nasıl daha ileri gittiğini anlatır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir derece için beş üssü hesaplamak;
- bir doğrusal denklem sisteminin tam sayı çözümlerinin kafesini ve bu kafesin eş hacmini hesaplamak;
- bir polinomun indeksini hesaplamak ve indeksin kurallarını kullanmak;
- Thue'nun polinomunu kurmak ve katsayılarını sınırlamak;
- Thue teoremini, seçimleri doğru sırada yaparak ispatlamak;
- hangi sınırların etkin olduğunu söylemek ve boşluk ilkesiyle çözümleri saymak.

## Ön koşullar

Bölüm 1'den ardışık minimumlara ve Minkowski'nin ikinci teoremine (@thm:dgeo-second-theorem) ihtiyacınız var. Bölüm 5'ten basit Siegel lemması (@lem:dgsc-siegel), T2'den bir kafesin eş hacmi (@def:geon-covolume), A3'ten Smith normal biçimi (@thm:fab-smith) ve A4'ten Gauss lemması (@thm:pring-gauss-lemma) gerekir.
