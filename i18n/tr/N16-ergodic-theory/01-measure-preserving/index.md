---
title: "Ölçü koruyan sistemler ve örnekler"
source: content/N16-ergodic-theory/01-measure-preserving/index.md
source_hash: "9a95b18a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$0.1$ sayısını alın, iki katına çıkarın ve tam kısmını atın. Bunu tekrar tekrar yapın. Bir bilgisayar, yörüngenin $55$ adım sonra $0$'a ulaştığını ve orada kaldığını söyler. Elle hesaplarsanız $\frac{1}{10}, \frac15, \frac25, \frac45, \frac35$ ve sonra yine $\frac15$ bulursunuz, dolayısıyla yörünge sonsuza kadar dört noktayı dolaşır. @fig:mps-opening iki cevabı da gösterir. Hangisi doğrudur ve bunlardan herhangi biri başka bir sayının yörüngesi hakkında ne söyler?

::: figure fig:mps-opening {fig=n16-mps-opening width=0.95}
$x \mapsto 2x \bmod 1$ dönüşümünün $0.1$'den başlayan ilk $70$ adımı. Üstte: kayan noktalı hesapta yörünge, gerçek yörüngeyi yaklaşık $50$ adım boyunca izler ve adım $55$'ten itibaren $0$'dır. Altta: $\frac{1}{10}$'un kesin yörüngesi, ikinci noktasından itibaren $4$ periyotludur.
:::

Bir bilgisayarın birbirinden ayıramadığı iki başlangıç noktasının yörüngeleri farklıdır. Bu yüzden bu kitap tek bir noktanın nereye gittiğini sormaz. Verilen bir yere varan noktaların kümesinin ne kadar büyük olduğunu sorar ve birçok dönüşüm için bu büyüklük zamanla değişmez. Bu bölüm böyle dönüşümleri tanımlar, sonraki bütün bölümlerin kullandığı örnekleri kurar ve bir sistemin ne zaman iki parçaya ayrılamayacağını söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönüşümün bir ölçüyü koruduğunu birkaç kümeden ya da Fourier katsayılarından ispatlamak;
- dönmeleri, simit dönüşümlerini, Bernoulli kaydırmalarını ve Markov kaydırmalarını kurmak ve bunların hangilerinin tersinir olduğunu söylemek;
- aktarma operatörüyle bir değişmez yoğunluk bulmak ve onu test etmek;
- çarpımlarla, çarpık çarpımlarla ve çarpanlarla yeni sistemler elde etmek ve bir sistemi tersinir yapmak;
- tersinirliği ve ergodikliği $f \mapsto f \circ T$ operatöründen okumak;
- bir sistemin ergodik olduğunu ya da olmadığını beş yolla ispatlamak;
- kesin yörüngeler ve değişmez yoğunluklar hesaplamak.

## Ön koşullar

N6'dan görüntü ölçülerine (@def:mfn-image), sonlu ölçüler için teklik teoremine (@thm:salg-uniqueness), Tonelli teoremine (@thm:fub-tonelli), değişken değiştirmeye (@thm:cvar-change-of-variables) ve Riesz teoremine (@thm:rmk-riesz) ihtiyacınız var. N3'ten Stone ve Weierstrass teoremine (@thm:sw-stone-weierstrass), P3'ten Kolmogorov'un genişleme teoremine ve 0-1 yasasına (@thm:indep-kolmogorov-extension, @thm:indep-kolmogorov-01) ihtiyacınız var. N10'da kaydırmalar ve silindirler vardır (@def:symb-shift, @def:symb-cylinder).

Lebesgue ölçüsü $[0, 1)$ üzerinde, doğru üzerinde ve $\mathbb{T}^d = \mathbb{R}^d / \mathbb{Z}^d$ simidi üzerinde $m$'dir. Sıfır ölçülü küme, ölçüsü $0$ olan bir kümedir.
