---
title: "Eşlenik önsellerle Bayes çıkarımı"
source: content/P2-statistics/07-bayesian-inference/index.md
source_hash: "7496a330"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Minh yeni bir çeşitten 20 tohum ekiyor ve bunların 14'ü çimleniyor. Çimlenme oranı $p$ hakkında şimdi ne biliyor? Bölüm 4 tek bir sayı olan $\hat p = 0.7$ değerini verir, Bölüm 5 ise kapsaması belirtilmiş bir aralık verir. Bu bölüm $p$'nin kendisini belirsiz sayar ve ona bir dağılım verir. Denemeden önce Minh'in $p$ hakkındaki inancı bir yoğunluktur: önsel. Denemeden sonra Bayes kuralı onu yeni bir yoğunluğa dönüştürür: sonsal. @fig:conj-opening iki yoğunluğu ve onları birbirine bağlayan olabilirliği gösteriyor.

::: figure fig:conj-opening {fig=p2-conj-opening width=0.8}
20 tohumdan 14'ü çimlendikten sonra çimlenme oranı. $\operatorname{Beta}(2, 2)$ önseli (kesikli çizgi) geniştir ve $\frac12$ etrafında merkezlenmiştir. Alanı 1 olacak biçimde ölçeklenen $p^{14}(1-p)^6$ olabilirlik fonksiyonu (noktalı çizgi) en çok olabilirlik kestirimi olan 0.7'de tepe yapar. $\operatorname{Beta}(16, 8)$ sonsalı (düz çizgi) ikisinin arasında yer alır ve ikisinden de daha dardır.
:::

Sonsal dağılım eksiksiz bir cevaptır: $p$ hakkındaki her önermenin olasılığını verir, örneğin $P(p > 0.5 \mid \text{veri}) = 0.953$. Çoğu önsel için sonsal dağılımın kapalı bir biçimi yoktur. Bazı model ve önsel çiftlerinde ise sonsal dağılım önselle aynı ailededir ve güncelleme yalnızca parametreleri değiştirir. Bu eşlenik çiftler bölümün konusudur. Kâğıt ve kalemle kesin cevaplar verirler ve sonraki ciltlerin simülasyonla hesapladığı Bayes çıkarımının genel davranışını gösterirler.

İlk üç kısım sonsal dağılımları bulur: bir parametre için Bayes kuralı, beta-binom çifti ve gama, normal ve üstel aile çiftleri. Sonraki üç kısım onları kullanır: özetler ve inanılır aralıklar, bir kayıp fonksiyonundan Bayes kestiricileri ve yeni verilerin öngörüleri. Son üç kısım önselin seçimini, iki bilinmeyen parametreli normal modeli ve büyük örneklemlerdeki davranışı ele alır. Büyük örneklemlerde sonsal dağılım önseli unutur ve Bayes faktörleri modelleri karşılaştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir önselden ve bir olabilirlik fonksiyonundan, bir ızgara üzerinde ya da kapalı biçimde, sonsal dağılımı hesaplamak;
- beta, gama ve normal eşlenik önsellerini güncellemek ve sonsal ortalamayı ağırlıklı bir ortalama olarak açıklamak;
- bir üstel ailenin eşlenik önselini bulmak;
- eşit kuyruklu ve en yüksek sonsal yoğunluk aralıklarını hesaplamak ve güven aralıklarından nasıl ayrıldıklarını açıklamak;
- kare kaybı ve mutlak kayıp için Bayes kestiricilerini türetmek;
- sonsal öngörü olasılıklarını hesaplamak;
- düz, bilgi veren ve Jeffreys önselleri arasında seçim yapmak ve uygun olmayan bir önselin uygun bir sonsal verip vermediğini kontrol etmek;
- sonsal dağılımın gerçek değerde yoğunlaştığını göstermek ve bir Bayes faktörü hesaplamak.

## Ön koşullar

P1'den Bayes kuralını (@thm:bayes), toplam olasılık kuralını (@thm:total-probability), koşullu yoğunlukları (@def:conditional-density), kule kuralını (@thm:tower-rule) ve Chebyshev eşitsizliğini (@thm:chebyshev-inequality) bilmeniz gerekir. Ayrıca binom, Poisson ve normal dağılımları (@def:binomial, @def:poisson, @def:normal-law) ile gama ve beta dağılımlarını (@def:gamma-law, @def:beta-law, @prop:cl-beta-function) bilmeniz gerekir. Bölüm 2'den $t$ dağılımını (@def:sdist-t) ve normal bir örneklemin dağılımlarını (@thm:sdist-normal-sample) bilmeniz gerekir. Bölüm 3'ten üstel aileleri (@def:pest-exponential-family), yeterliliği (@thm:pest-factorization) ve yanlılığı (@def:pest-bias) bilmeniz gerekir. Bölüm 4'ten olabilirlik fonksiyonunu (@def:mle-likelihood) ve Fisher bilgisini (@def:mle-fisher-information) bilmeniz gerekir. Bölüm 5'ten $t$ aralığını (@thm:cint-t-interval) ve kapsamayı (@def:cint-coverage) bilmeniz gerekir.
