---
title: "En çok olabilirlik"
source: content/P2-statistics/04-maximum-likelihood/index.md
source_hash: "d953c9fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Minh, yeni bir çeltik türünden 20 tohum ekiyor ve bunların 7'si çimleniyor. Çimlenme oranı $p$ nedir? Deneyden önce, çimlenen tohumların sayısı $X$ binom dağılımına sahiptir ve 7 değerinin olasılığı $\binom{20}{7} p^7 (1-p)^{13}$ olur. Deneyden sonra 7 sabittir ve $p$ bilinmez. Aynı formülü $p$'nin bir fonksiyonu olarak okuyun. @fig:mle-opening içindeki resim bu fonksiyonu gösterir. Fonksiyon, verilerin imkânsız olduğu $p = 0$ ve $p = 1$ noktalarında 0'dır ve en büyük değerini $p = 0.35$ noktasında alır. $0.35$ değeri, gözlenen sonucu en olası yapan orandır.

::: figure fig:mle-opening {fig=p2-mle-opening width=1}
20 denemede 7 çimlenmenin olasılığı $L(p) = \binom{20}{7} p^7 (1 - p)^{13}$, bilinmeyen $p$ oranının bir fonksiyonu olarak okunuyor. Fonksiyon en büyük değerini $\hat p = \frac{7}{20} = 0.35$ noktasında alır ve bu değer $0.1844$'tür.
:::

Bu bölüm söz konusu fikri genel bir yönteme dönüştürür. Olabilirlik fonksiyonu, gözlenen verilerin olasılığının ya da yoğunluğunun parametrenin bir fonksiyonu olarak okunmasıdır. En çok olabilirlik kestiricisi, olabilirliğin en büyük olduğu noktadır. Yöntem akıllıca bir tahmin gerektirmez: yoğunluğu olan her modele uygulanır ve basit modellerde sağduyuyla aynı yanıtı verir.

Bölümün ikinci yarısı yöntemin neden işe yaradığını açıklar. Skor ve Fisher bilgisi, olabilirliğin parametreyle ne kadar hızlı değiştiğini ölçer. Cramér ve Rao'nun sınırı, hiçbir yansız kestiricinin varyansının bilginin tersinin altına inemeyeceğini söyler. Örneklem büyüdükçe en çok olabilirlik kestiricisi gerçek değere yakınsar, dağılımı yaklaşık olarak normal olur ve varyansı bu sınıra yaklaşır. Son iki kısım, hiçbir formül yokken kestiriciyi Newton yöntemiyle hesaplar ve ona bir standart hata verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir modelin olabilirliğini ve log-olabilirliğini yazmak, en çok olabilirlik kestiricisini türev hesabıyla ya da bir sınırda bulmak;
- parametrenin bir fonksiyonunu kestirmek için kestiricinin değişmezliğini kullanmak;
- skoru ve Fisher bilgisini hesaplamak, bilginin iki biçimi arasındaki özdeşliği ispatlamak;
- Cramér ve Rao'nun sınırını ispatlamak ve bir yansız kestiricinin bu sınıra ulaşıp ulaşmadığına karar vermek;
- tutarlılığı Kullback-Leibler ıraksamasıyla açıklamak ve Gibbs eşitsizliğini ispatlamak;
- kestiricinin asimptotik normalliğini ifade etmek ve ispatlamak, bunu bir standart hata vermek için kullanmak;
- kestiriciyi Newton yöntemi ve Fisher skorlama yöntemiyle Go dilinde hesaplamak ve global olmayan bir yerel maksimumu tanımak;
- modelin başka parametreleri de olduğunda bir parametrenin profil olabilirliğini oluşturmak.

## Ön koşullar

P1'den klasik dağılımlara (@def:bernoulli, @def:binomial, @def:poisson, @def:normal-law, @def:exponential-law, @def:uniform-law, @def:gamma-law, @def:cauchy-law) ihtiyacınız var. Ayrıca Jensen eşitsizliğine (@thm:jensen), beklenen değerler için Cauchy-Schwarz eşitsizliğine (@thm:cauchy-schwarz-expectation), büyük sayılar yasalarına (@thm:weak-law, @thm:strong-law), merkezî limit teoremine (@thm:clt) ve yakınsama türlerine (@def:convergence-in-probability, @def:convergence-in-distribution) ihtiyacınız var. N1'den Taylor teoremi (@thm:taylor-lagrange), Newton yöntemi (@def:newton-iteration, @thm:newton-quadratic), gama fonksiyonu (@def:gamma-function) ve integral işareti altında türev alma (@lem:tech-differentiate-under) gerekir. N2'den Hesse matrisi ve ikinci türev testi (@def:hessian, @thm:second-derivative-test-rn) gerekir. Bölüm 3'ten istatistiksel modeller, kestiriciler, tutarlılık, yeterlilik ve üstel aileler (@def:pest-model, @def:pest-estimator, @def:pest-consistent, @thm:pest-factorization, @def:pest-exponential-family, @prop:pest-expfam-moments) gerekir. Bölüm 2'den Slutsky teoremi (@thm:sdist-slutsky) ve delta yöntemi (@prop:sdist-delta-method) gerekir.
