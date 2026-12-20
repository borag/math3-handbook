---
title: "Nokta kestirimi: yanlılık, varyans ve tutarlılık"
source: content/P2-statistics/03-point-estimation/index.md
source_hash: "371443dc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ana, eğri bir madenî parayı 10 kez atıyor ve 3 tura geliyor. Tura gelme olasılığı $p$ için en iyi tahmini nedir? $\frac{3}{10}$ kesri ilk cevaptır. Laplace kuralı bir tura ve bir yazı ekler ve $\frac{4}{12}$ verir. Üçüncü bir kural $\frac{3 + \sqrt{10}/2}{10 + \sqrt{10}} \approx 0.348$ verir. Her kural verinin bir fonksiyonudur ve her biri hata yapar, çünkü veri rastgeledir. @fig:pest-opening içindeki resim, her kuralın hata kareler ortalamasını gerçek $p$'nin bir fonksiyonu olarak gösterir. $p$, 0'a ya da 1'e yakınken en iyi kural kesirdir. $p$, $\frac12$'ye yakınken en iyi kural üçüncü kuraldır. Her $p$ için en iyi olan bir kural yoktur.

::: figure fig:pest-opening {fig=p2-pest-opening width=1}
$n = 10$ atışta $X$ tura gelmesine göre $p$'nin üç kestiricisinin hata kareler ortalamaları, gerçek $p$'ye karşı. Dikey eksen hatanın 100 katını gösterir. Eğriler kesişir: her kestirici bazı $p$ değerleri için en iyisidir.
:::

Bu bölüm “bir kestirici ne kadar iyidir?” sorusunu kesinleştirir. İşe istatistiksel modellerle başlar: parametrenin her değeri için bir dağılım içeren bir dağılımlar ailesi. Kestirici, parametreyi kestirmek için kullandığımız bir veri fonksiyonudur. Kestiricinin hata kareler ortalaması, yanlılığının karesi ile varyansının toplamıdır. Tutarlı bir kestirici örneklem büyüdükçe gerçek değere yakınsar ve momentler yöntemi birçok modelde böyle kestiriciler verir.

Bölümün ikinci yarısı verinin hangi kısımlarının önemli olduğunu sorar. Yeterli bir istatistik, parametre hakkındaki bütün bilgiyi korur ve çarpanlara ayırma teoremi böyle bir istatistik bulur. Rao ve Blackwell'in teoremi, bir kestiriciyi yeterli bir istatistiğe koşullayarak iyileştirir. Lehmann ve Scheffé'nin teoremi ise sonucun ne zaman en iyi yansız kestirici olduğunu gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir örnekleme düzeni için istatistiksel bir model yazmak ve modelin tanımlanabilir olup olmadığına karar vermek;
- bir kestiricinin yanlılığını, varyansını ve hata kareler ortalamasını hesaplamak, $S^2$ ile bölenin $n$ olduğu varyansı karşılaştırmak;
- bir kestiricinin tutarlı olduğunu hata kareler ortalamasından ya da büyük sayılar yasasından ispatlamak;
- momentler yöntemiyle kestiriciler bulmak ve bunların tutarlı olduğunu ispatlamak;
- çarpanlara ayırma teoremiyle yeterli bir istatistik bulmak ve bir modeli üstel aile olarak yazmak;
- yansız bir kestiriciyi Rao ve Blackwell'in teoremiyle iyileştirmek ve tam, yeterli bir istatistikle en küçük varyanslı yansız kestiriciyi bulmak;
- bir kestiricinin yanlılığını, varyansını ve hata kareler ortalamasını Go ile simülasyonla kestirmek.

## Ön koşullar

P1, Bölüm 4'ten beklenen değeri ve varyansı (@thm:linearity-expectation, @prop:variance-formula), Chebyshev eşitsizliğini (@thm:chebyshev-inequality) ve Jensen eşitsizliğini (@thm:jensen) bilmeniz gerekir. P1, Bölüm 5 ve 6'dan klasik dağılımları (@def:bernoulli, @def:poisson, @def:hypergeometric, @def:normal-law, @def:exponential-law, @def:uniform-law, @def:gamma-law, @thm:gamma-mean-variance) bilmeniz gerekir. P1, Bölüm 7'den bağımsızlığı ve bir toplamın varyansını (@def:independent-random-variables, @thm:variance-of-sum) bilmeniz gerekir. P1, Bölüm 8'den koşullu beklenen değeri, kule kuralını ve koşullu varyans formülünü (@def:conditional-expectation, @thm:tower-rule, @thm:total-variance) bilmeniz gerekir. P1, Bölüm 9 ile 11'den moment üreten fonksiyonu (@thm:mgf-moments), büyük sayılar yasalarını (@thm:weak-law, @thm:strong-law) ve Berry-Esseen sınırını (@prop:berry-esseen) bilmeniz gerekir. Bölüm 1'den b.a.d. örneklemleri ve örneklem varyansı $S^2$'yi (@def:desc-iid-sample, @def:desc-sample-variance), Bölüm 2'den bir istatistik ve onun örnekleme dağılımı fikrini bilmeniz gerekir.
