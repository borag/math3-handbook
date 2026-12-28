---
title: "Binom dağılımı"
source: content/S21-counting-and-probability/12-binomial-distribution/index.md
source_hash: "6cf609e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir basketbolcu serbest atışlarının $\%70$'ini sayıya çeviriyor. Bir maçta 10 serbest atış yapıyor. En olası basket sayısı 7'dir, yani 10'un $\%70$'i. Peki tam olarak 7 basket olasılığı ne kadar? Birçok kişi bunun yarıdan büyük olduğunu tahmin eder. Gerçek cevap yaklaşık 0.27'dir. Dört maçın neredeyse üçünde başka bir sayıda basket atar.

::: figure fig:bdi-opening {fig=s21-bdi-opening width=0.85}
Her atış 0.7 olasılıkla sayı olduğunda, 10 serbest atışta $k$ basket olasılığı, $k = 0$'dan 10'a kadar. En uzun sütun, $k = 7$ için, yaklaşık 0.27'dir. Basket sayısının ortalaması 7'dir.
:::

@fig:bdi-opening her basket sayısının olasılığını gösterir. Her atış iki sonuçlu bir denemedir: basket ya da kaçırma. Atışlar aynı olasılıkla tekrarlanır ve bir atış sonrakini etkilemez. Böyle denemelerde başarı sayısının bir formülü olan bir dağılımı vardır. Bu, binom dağılımıdır ve formülü Bölüm 3'teki binom katsayılarını ve Bölüm 5'teki binom teoremini kullanır. Bu bölüm formülü bulur, sütun grafiğinin biçimini inceler, ortalamasını ve varyansını Bölüm 11'in araçlarıyla bulur. Son kısım onu ilk bir test için kullanır: bir madenî para hilesiz mi?

::: note {for=teachers}
@sec:bdi-trials bir Bernoulli denemesini ve tekrarlanan bağımsız denemeleri tanımlar ve tek bir sonuç dizisinin olasılığını bulur. @sec:bdi-formula, $k$ başarı içeren dizileri sayar ve olasılıkların toplamının 1 olduğunu @thm:bnt-binomial ile ispatlar. @sec:bdi-shape, en olası başarı sayısını iki komşu terimin oranından bulur. @sec:bdi-mean, $np$ ortalamasını ve $np(1 - p)$ varyansını gösterge değişkenleriyle, neredeyse hiç hesap yapmadan elde eder. @sec:bdi-decide istatistiksel teste kısa bir ilk bakıştır; yalnızca bu kitaptaki sözcükleri kullanır ve biçimsel dili S22'ye bırakır. Öğrenciler çoğu zaman en olası değerin olası olduğunu düşünür. @fig:bdi-opening ve @fig:bdi-grow ile bunun öyle olmadığını gösterin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir deneyin Bernoulli denemeleri dizisi olup olmadığına karar vermek ve tek bir sonuç dizisinin olasılığını bulmak;
2. $P(X = k) = \binom{n}{k} p^k (1 - p)^{n-k}$ formülünü kullanmak ve bu olasılıkların toplamının 1 olduğunu binom teoremiyle ispatlamak;
3. en olası başarı sayısını bulmak ve sütun grafiğinin biçimini betimlemek;
4. $E(X) = np$ ve $\operatorname{Var}(X) = np(1 - p)$ eşitliklerini kullanmak ve gösterge değişkenleriyle ispatlamak;
5. ortalamadan en az gözlenen bir sonuç kadar uzak olan bir sonucun olasılığını hesaplamak ve bunu bir madenî paranın hilesiz olup olmadığına karar vermek için kullanmak.

## Başlamadan önce

Bölüm 3'ten @def:cmb-combination tanımındaki [[binomial-coefficient-school|binom katsayılarını]] $\binom{n}{k}$, Bölüm 5'ten [[binomial-theorem-school|binom teoremini]] @thm:bnt-binomial ve @prop:bnt-rise bilmeniz gerekir. Bölüm 9'dan [[independent-trials|bağımsız denemeleri]] bilmeniz gerekir. Bölüm 11'den [[random-variable-school|rastgele değişkenleri]], [[indicator-of-event|gösterge değişkenlerini]], [[linearity-of-expectation|beklenen değerin doğrusallığını]] @thm:rvr-linearity ve [[variance-school|varyansı]] bilmeniz gerekir.
