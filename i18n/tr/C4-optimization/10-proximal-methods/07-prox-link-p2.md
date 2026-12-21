---
title: "Bağlantı: lasso ve ridge regresyonu"
source: content/C4-optimization/10-proximal-methods/07-prox-link-p2.md
source_hash: "9f528d3a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P2, lassonun daha eski bir akrabası olan ridge regresyonunu ele alır. Bu kısım iki cezayı proksimal operatörleri üzerinden karşılaştırır. Sonraki bölümler bu kısma dayanmaz.

## Aynı uyum üzerinde iki ceza {#sec:prox-link-ridge link=P2}

[[ridge-regression|Ridge regresyonu]] (@def:ols-ridge) $\lVert \mathbf{Y} - X\mathbf{b} \rVert^2 + \lambda \lVert \mathbf{b} \rVert^2$ ifadesini minimize eder. $2$'ye bölün: bu, bu bölümdeki $\frac12 \lVert X\mathbf{b} - \mathbf{Y} \rVert^2 + \frac{\lambda}{2} \lVert \mathbf{b} \rVert^2$ problemidir. Burada $A$'nın yerinde $X$ tasarım matrisi, $b$'nin yerinde $\mathbf{Y}$ yanıtları vardır. Bu, başka bir adla Tikhonov düzenlileştirmesidir. @eq:prox-lasso lasso problemi, 2-normun karesinin yerine $\lambda \lVert \mathbf{b} \rVert_1$ koyar. İkisi de katsayıları $0$'a doğru çeker. Yalnızca lasso bazılarını tam olarak $0$ yapar.

Fark, $X$'in sütunları ortonormal olduğunda, yani $X^{\mathsf T} X = I$ iken en açıktır. O zaman $\frac12 \lVert X\mathbf{b} - \mathbf{Y} \rVert^2 = \frac12 \lVert \mathbf{b} - X^{\mathsf T} \mathbf{Y} \rVert^2 + \frac12 \lVert \mathbf{Y} \rVert^2 - \frac12 \lVert X^{\mathsf T} \mathbf{Y} \rVert^2$ olur ve cezalı her problem, kendi cezasının proksimal operatörünün en küçük kareler kestirimi $\hat{\boldsymbol{\beta}} = X^{\mathsf T} \mathbf{Y}$ noktasındaki değeridir:
$$ \hat{\boldsymbol{\beta}}_{\text{ridge}} = \frac{1}{1 + \lambda} \hat{\boldsymbol{\beta}} , \qquad \hat{\boldsymbol{\beta}}_{\text{lasso}} = S_\lambda(\hat{\boldsymbol{\beta}}) . $$ {#eq:prox-ridge-lasso}
Birincisi, $A = I$ ve $b = 0$ için @eq:prox-quadratic eşitliğidir. İkincisi @prop:prox-soft-thresholding önermesidir. Ridge regresyonu her katsayıyı aynı çarpanla çarpar ve zaten $0$ olmayan hiçbir katsayı $0$ olmaz. Lasso her katsayıyı $0$'a doğru aynı $\lambda$ miktarı kadar yaklaştırır ve $\lvert \hat\beta_j \rvert \le \lambda$ olan her katsayıyı $0$ yapar. Yani lasso değişken seçer, ridge regresyonu seçmez. @fig:prox-opening içindeki resimde uyumun elipsleri, 1-normunun eşkenar dörtgenine bir köşede, yuvarlak yuvara ise pürüzsüz bir noktada değer.

Genel bir $X$ için @prop:ols-ridge-svd aynı resmi tekil koordinatlarda verir: ridge regresyonu $\mathbf{v}_j$ boyunca olan bileşeni $d_j^2/(d_j^2 + \lambda)$ ile çarpar. Bu koordinatlar bütün değişkenleri karıştırır, bu yüzden ridge kestiriminin genelde sıfır elemanı yoktur. 1-normu dönmeler altında değişmez değildir ve lassonun sıfırları değişkenlerin koordinatlarında görünür.

İki yol aynı farkı gösterir. @fig:ols-ridge-path içindeki ridge yolu $\lambda$'ya göre pürüzsüzdür ve bütün katsayılar $0$'a ancak limitte ulaşır. @fig:prox-lasso-path içindeki lasso yolu $\lambda$'ya göre parçalı doğrusaldır: @prop:prox-lasso-zero gereğince $\lambda \ge \lambda_{\max}$ için $0$'dır ve $\lambda$ azaldıkça değişkenler tek tek girer. O resimde sekiz değişkenin ikisi $\lambda_{\max}/100$ değerinde henüz girmemiştir.

*Elastik ağ cezası.* $\lambda_1 \lVert \mathbf{b} \rVert_1 + \frac{\lambda_2}{2} \lVert \mathbf{b} \rVert^2$ cezasının proksimal operatörü her elemanda $S_{\lambda_1}(v)/(1 + \lambda_2)$ olur: önce eşikleyin, sonra küçültün. $X$'in iki sütunu hemen hemen eşit olduğunda lasso bunlardan birini seçme eğilimindedir, bu ceza ise ağırlığı ikisi arasında paylaştırır.

*$\lambda$'nın seçimi.* İki yöntem de bir ağırlığa ihtiyaç duyar ve P2 bunu [[cross-validation|çapraz doğrulama]] ile seçer (@def:ols-loocv). Ridge kestirimi $\mathbf{Y}$'ye göre doğrusaldır, bu yüzden birini dışarıda bırakan çapraz doğrulama her $\lambda$ için tek bir uyum ister. Lasso kestirimi $\mathbf{Y}$'ye göre doğrusal değildir, bu yüzden bu kestirme yol işlemez. Uygulamada veri $K$ parçaya (çoğu zaman $K = 10$) bölünür ve dışarıda bırakılan her parça için @alg:prox-lasso-path lasso yolu bir kez hesaplanır. Sıcak başlangıçlar sayesinde bütün bir yol, tek bir uyumun birkaç katına mal olur.

*Seyrek geri kazanım.* @sec:prox-fista kısmındaki lasso probleminde olduğu gibi bilinmeyenlerin sayısı gözlemlerin sayısından büyük olsun ve $\mathbf{Y} = X \boldsymbol{\beta} + \text{gürültü}$ olsun. En küçük kareler $\boldsymbol{\beta}$'yı bulamaz, çünkü denklemlerin çok sayıda çözümü vardır. $\boldsymbol{\beta}$'nın sıfırdan farklı elemanları az ve $X$'in sütunları küçük kümelerde ortogonale yakınsa lasso bulabilir. Sıkıştırılmış algılama teorisi bunu kesin hâle getirir.

Bayes kestirimleri olarak bakıldığında ridge regresyonu, $\boldsymbol{\beta}$ üzerinde normal önsel için sonsal moddur; lasso ise Laplace önseli için sonsal moddur.
