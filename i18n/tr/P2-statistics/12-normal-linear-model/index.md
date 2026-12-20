---
title: "Normal doğrusal model: Gauss-Markov ve Cochran"
source: content/P2-statistics/12-normal-linear-model/index.md
source_hash: "abb70e25"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 10, bir seferde tek bir katsayıyı $t$ istatistiğiyle test etti. Bilimdeki birçok soru birkaç katsayıyı birlikte sorar. Bir eğri mi gerekir, yoksa bir doğru yeter mi? Dört gübre aynı ortalama verimi veriyor mu? On regresörlü bir model, üç regresörlü bir modelden daha fazlasını açıklıyor mu? Her soru, küçük bir modeli onu içeren daha büyük bir modelle karşılaştırır. @fig:nlm-opening bu karşılaştırmayı $\mathbb{R}^3$ içinde gösteriyor. $\mathbf{y}$ veri vektörü, büyük modelin düzlemine ve küçük modelin doğrusuna izdüşürülür. İki artık ve iki uyum arasındaki fark bir dik üçgen oluşturur.

::: figure fig:nlm-opening {fig=p2-nlm-opening width=1}
$\mathbb{R}^3$ içinde $\mathbf{y} = (1, 3, 2)$ verisi, $\mathbf{1}$ ve $\mathbf{x} = (1, 2, 3)$ ile gerilen $L$ düzlemi ve $\mathbf{1}$ doğrusu $L_0$. Düzlemdeki uyum $\hat{\mathbf{y}} = (1.5, 2, 2.5)$, doğru üzerindeki uyum $\hat{\mathbf{y}}_0 = (2, 2, 2)$ olur. Artıkların uzunluklarının kareleri $\operatorname{RSS} = 1.5$ ve $\operatorname{RSS}_0 = 2$ olur. $\hat{\mathbf{y}} - \hat{\mathbf{y}}_0$ kenarının uzunluğunun karesi $0.5 = 2 - 1.5$ olur.
:::

$F$ istatistiği, her biri kendi serbest doğrultu sayısına bölünmüş iki uzunluk karesini karşılaştırır. Hatalar normal olduğunda ve küçük model doğru olduğunda bu oranın dağılımı her örneklem büyüklüğü için kesindir. İspat iki teoreme dayanır. Gauss ve Markov teoremi, en küçük karelerin hiç normallik varsaymadan en iyi doğrusal yansız kestiricileri verdiğini söyler. Cochran teoremi, normal değişkenlerin bir kareler toplamını bağımsız ki-kare parçalarına ayırır ve $F$ dağılımı hemen çıkar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- normal doğrusal modeli yazmak, en çok olabilirlik kestiricilerini bulmak ve $\sigma^2$ için $\frac{\operatorname{RSS}}{n}$ kestiricisinin neden yanlı olduğunu açıklamak;
- katsayıların bir doğrusal fonksiyonunun tahmin edilebilir olup olmadığına karar vermek ve onun bütün doğrusal yansız kestiricilerini bulmak;
- Gauss-Markov teoremini skaler biçimde ve matris biçiminde ispatlamak ve ridge regresyonunun ona neden ters düşmediğini açıklamak;
- korelasyonlu ya da eşit olmayan hatalı bir modeli genelleştirilmiş ya da ağırlıklı en küçük karelerle uydurmak ve Aitken teoremini beyazlatma ile ispatlamak;
- normal bir vektörün kuadratik formunun dağılımını bulmak, Cochran teoremini ispatlamak ve merkezî olmayan ki-kare dağılımını kullanmak;
- bir doğrusal hipotezin kesin $F$ testini türetmek, gücünü hesaplamak ve bunun olabilirlik oranı testi olduğunu göstermek;
- iki katsayı için bir güven elipsi çizmek, Scheffé aralıklarını ve Working-Hotelling bandını kullanmak;
- hangi sonuçların normallik gerektirdiğini söylemek ve varyanslar eşit değilken sandviç standart hatalarını kullanmak;
- $F$ testlerini, genelleştirilmiş en küçük kareler uyumlarını ve güven elipslerini Go ile hesaplamak.

## Ön koşullar

A1'den izdüşüm matrislerini (@def:orthogonal-projection, @prop:orth-projection-matrix), rank ve izi (@def:rank, @def:trace) ve kuadratik formları (@def:quadratic-form) bilmeniz gerekir. Ayrıca spektral teoremi (@thm:spectral-real), pozitif tanımlı ve pozitif yarı tanımlı matrisleri (@def:positive-definite, @def:positive-semidefinite), Cholesky ayrışımını (@thm:cholesky) ve Cauchy-Schwarz eşitsizliğini (@thm:cauchy-schwarz) bilmeniz gerekir. A2'den direkt toplamları (@thm:inv-direct-sum-many) ve pozitif bir operatörün karekökünü (@thm:spec-square-root) bilmeniz gerekir. P1'den moment üreten fonksiyonları (@thm:mgf-uniqueness) bilmeniz gerekir. Bölüm 2'den normal vektörleri ve izdüşümlerini (@thm:sdist-mvn-affine, @thm:sdist-mvn-independence, @prop:sdist-orthogonal-invariance, @cor:sdist-independent-projections, @thm:sdist-projection-chi-squared) ve $F$ dağılımını (@def:sdist-f) bilmeniz gerekir. Bölüm 4 ve 6'dan en çok olabilirliği (@def:mle-mle) ve olabilirlik oranı testini (@def:hyt-lrt) bilmeniz gerekir. Bölüm 10'dan doğrusal modeli, en küçük kareler kestiricisini ve momentlerini (@def:ols-linear-model, @thm:ols-estimator-formula, @thm:ols-moments, @thm:ols-normal-inference) bilmeniz gerekir.
