---
title: "G(n, p) rastgele çizgeleri ve ilk eşikleri"
source: content/D4-probabilistic-method/04-random-graphs/index.md
source_hash: "15d5adcf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

100 köşenin her ikilisini, birbirinden bağımsız olarak, $p$ olasılıkla bir ayrıtla birleştirin. $p = 0.005$ için kısa yollar ve hiç ayrıtı olmayan birçok köşe görürsünüz, $p = 0.06$ için ise çizge bağlantılıdır. @fig:gnp-opening, aradaki dört adımı gösteriyor. Rastgele bir çizge hangi yoğunlukta bağlantılı olur ve bu arada neler olur?

::: figure fig:gnp-opening {fig=d4-gnp-opening width=1}
$p$'nin dört değeri için $G(100, p)$, her ikili için bir düzgün dağılımlı sayıdan (tohum 1); bu yüzden her çizge bir öncekini içerir. En büyük bileşenin (vurgu rengi) 8, 76, 95 ve 100 köşesi vardır.
:::

$p = (\ln n + c)/n$ için $G(n, p)$'nin bağlantılı olması olasılığı $e^{-e^{-c}}$'ye yakınsar ve son engel, ayrıtı olmayan bir köşedir. Daha önce, $p = c/n$'de çizgenin biçimi değişir: $c < 1$ için bütün bileşenler küçüktür, $c > 1$ için ise bir dev bileşen köşelerin $\beta(c)$ kadarlık bir oranını içerir.

Araçlar birinci moment yöntemi, varyans, bağlaşım ve dallanma süreçleridir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- monoton bir özelliği $G(n, p)$ ile $G(n, m)$ arasında taşımak;
- her monoton özelliğin bir eşik fonksiyonu olduğunu ispatlamak;
- sabit bir $H$ çizgesinin eşiğini $m(H)$'den bulmak;
- bağlantılılığın $\ln n / n$ keskin eşiğini ispatlamak;
- $G(n, c/n)$'nin $c < 1$ için küçük bileşenleri, $c > 1$ için ise bir dev bileşeni olduğunu ispatlamak;
- $G(n, p)$'den $O(n + pn^2)$ sürede örnek almak ve bileşenlerini ölçmek;
- sayılabilir rastgele çizgenin Rado çizgesi olduğunu ispatlamak.

## Ön koşullar

D1 ve P1'den, Bölüm 1'de hatırlatıldığı gibi: @thm:linearity-expectation-finite ve @thm:markov-inequality. P1'den: @thm:chebyshev-inequality, [[binomial-distribution|binom]] ve [[poisson-distribution|Poisson]] dağılımları, @thm:poisson-limit ve @thm:chernoff-bound. Yine P1'den: [[coupling|bağlaşım]] (@def:coupling), @thm:borel-cantelli-second ve [[branching-process|dallanma süreçleri]] (@thm:extinction-probability). D1 ve D3'ten: [[connected-component|bileşenler]], [[tree|ağaçlar]], @thm:cayley-formula ve @thm:bonferroni. Bölüm 2 kısa döngüleri saydı (@prop:altr-short-cycles).
