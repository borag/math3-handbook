---
title: Açık kümeler, limitler ve süreklilik
source: content/N2-multivariable-calculus/02-open-sets-continuity/index.md
source_hash: "6c6361eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir hava durumu haritası, hava basıncını iki değişkenli, boylam ve enlemin bir fonksiyonu olarak gösterir. Bir meteorolog haritayı bir noktanın yakınında okur: bir şehirde basınç yüksekse, çevresindeki şehirlerde de basınç yüksektir. Bu, sürekliliktir ve düzlemde “bir noktanın çevresi” kavramını gerektirir. Doğruda bu kavram bir $(a - r, a + r)$ aralığıdır. $\mathbb{R}^n$ içinde ise bir yuvardır, yani merkeze uzaklığı $r$'den küçük olan noktaların kümesi. @fig:top-open-closed içindeki resim kenarı olmayan bir yuvarı, kenarıyla birlikte bir yuvarı ve ne açık ne kapalı olan bir kümeyi gösteriyor.

::: figure fig:top-open-closed {fig=n2-open-closed width=0.95}
Düzlemde üç küme. (a) $x^2 + y^2 < 1$ açık diski: kesikli çizilen kenarı diske ait değildir ve diskin her noktasının çevresinde kümenin içinde kalan küçük bir disk vardır. (b) Kenarıyla birlikte $x^2 + y^2 \le 1$ kapalı diski. (c) Kenarının yalnızca üst yarısını içeren disk: ne açıktır ne kapalıdır.
:::

Bu bölüm, N1'deki doğrunun topolojisini $\mathbb{R}^n$ içine taşır. Yuvarlar açık ve kapalı kümeleri, onlarla birlikte de bir kümenin içini, kapanışını ve sınırını verir. Noktalardan oluşan diziler, her koordinat yakınsadığında yakınsar; bu yüzden N1'deki dizi teoremlerinin çoğu koordinat koordinat aktarılır. Bolzano-Weierstrass teoremi $\mathbb{R}^n$ içinde de geçerlidir ve kompakt kümeleri verir: Heine-Borel teoremine göre bunlar kapalı ve sınırlı kümelerdir. Sonra çok değişkenli fonksiyonların limitleri ve sürekliliği gelir, bir uyarıyla: bir fonksiyonun bir noktadan geçen her doğru boyunca limiti 0 olabilir ve yine de o noktada limiti olmayabilir. N1'in $[a, b]$ üzerinde sürekli fonksiyonlara ilişkin iki teoremi, kompakt kümeler üzerine teoremlere dönüşür: sürekli bir fonksiyonun orada bir maksimumu vardır ve fonksiyon orada düzgün süreklidir. Bölüm, ara değer teoreminin geçerli olduğu yol bağlantılı kümelerle sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{R}^n$ içindeki bir kümenin açık, kapalı, sınırlı ya da kompakt olup olmadığına karar vermek; iç, kapanış ve sınırını bulmak;
- $\mathbb{R}^n$ içindeki dizilerin limitlerini koordinat koordinat hesaplamak;
- çok değişkenli bir fonksiyonun sürekli olduğunu ispatlamak ya da iki farklı yaklaşma yolu kullanarak bir limitin var olmadığını ispatlamak;
- kompakt kümelerde uç değer teoremini, yol bağlantılı kümelerde ara değer teoremini kullanmak.

## Ön koşullar

Bölüm 1'den Öklid normunu ve uzaklığı (@def:euclidean-norm, @def:distance-rn), bir koordinatın norm ile sınırlanmasını (@eq:rn-coordinate-bound) ve normların denkliğini (@thm:norms-equivalent) bilmeniz gerekir. N1'den dizilerin limitlerini (@def:sequence-limit), alt dizileri ve Bolzano-Weierstrass teoremini (@def:subsequence, @thm:bolzano-weierstrass), iç içe aralıkları (@prop:reals-nested-intervals) ve Cauchy dizilerini (@thm:cauchy-criterion) bilmeniz gerekir. Ayrıca sürekliliği ve dizisel ölçütü (@def:continuous-at, @thm:sequential-criterion) ile ara değer, uç değer ve Heine-Cantor teoremlerini (@thm:intermediate-value, @thm:extreme-value, @thm:heine-cantor) bilmeniz gerekir.
