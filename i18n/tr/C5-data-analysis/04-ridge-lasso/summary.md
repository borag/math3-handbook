---
title: "Özet"
source: content/C5-data-analysis/04-ridge-lasso/summary.md
source_hash: "0b5f174b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bölüm, 1599 kırmızı şarabın kalitesine standartlaştırılmış on bir ölçümle modeller uydurur; 1199 şarap eğitim, 400 şarap test içindir (@eq:rgl-test-error). En küçük karelerin test hatası 0.436'dır ve doğrusal bağlantılı iki sütunun, sabit asitlik ile yoğunluğun, aralıkları en geniştir.
- Ridge regresyonu $\lVert y - Xb \rVert^2 + \lambda \lVert b \rVert^2$ ifadesini minimize eder (@eq:rgl-ridge). $X = UDV^{\mathsf T}$ tekil değer ayrışımında, $y$'nin $j$ temel skoru boyunca bileşenini $d_j^2/(d_j^2 + \lambda)$ ile çarpar (@eq:rgl-ridge-svd); yani en çok, verinin en az değiştiği yerde küçültür. @alg:rgl-ridge, tek bir tekil değer ayrışımından bütün bir yolu hesaplar.
- Doğrusal bir $Hy$ uyumunun etkin serbestlik derecesi $\operatorname{tr} H$'dir (@def:rgl-effective-df). Ridge regresyonu için bu, $p$'den 0'a inen $\sum_j d_j^2/(d_j^2 + \lambda)$ toplamıdır (@thm:rgl-effective-df). Ridge regresyonu aynı zamanda bir yuvar içinde en küçük karelerdir ve $\lambda = \sigma^2/\tau^2$ olmak üzere normal bir önsel altında sonsal beklenen değerdir (@prop:rgl-ridge-prior).
- Lasso $\frac{1}{2n} \lVert y - Xb \rVert^2 + \lambda \lVert b \rVert_1$ ifadesini minimize eder (@eq:rgl-lasso). Bir vektör ancak ve ancak her $x_j^{\mathsf T} r / n$ kovaryansı, sıfırdan farklı katsayılarda $\lambda \operatorname{sign} b_j$'ye eşitse, ötekilerde $[-\lambda, \lambda]$ içindeyse bir çözümdür (@thm:rgl-lasso-kkt). Ortonormal sütunlarda, en küçük kareler katsayılarına lasso yumuşak eşikleme, en iyi alt küme seçimi sert eşikleme uygular; ridge regresyonu ise onları ölçekler (@thm:rgl-orthonormal).
- Koordinat inişi her seferinde bir katsayıyı yumuşak eşiklemeyle günceller (@prop:rgl-coordinate-update, @alg:rgl-lasso-cd). Sıcak başlangıçlarla 100 ağırlığı birkaç bin ucuz taramada hesaplar ve şaraplar üzerinde C4'ün proksimal gradyan yöntemini geçer.
- Lasso yolu $\lambda_{\max} = \lVert X^{\mathsf T} y \rVert_\infty / n$'de başlar (@prop:rgl-lambda-max), uyumu tektir (@prop:rgl-fit-unique) ve parçalı doğrusaldır (@thm:rgl-path-linear). Lasso değişikliğiyle en küçük açı regresyonu onu düğümden düğüme izler (@alg:rgl-lars). Şaraplarda bir katsayı yoldan çıkar ve geri döner.
- Test şaraplarında ridge regresyonu 0.430'a, lasso altı ölçümle 0.432'ye ulaşır. En küçük karelere göre iki kazanç da bir standart hata içindedir. Bir yol boyunca en küçük test hatası iyimserdir ve $\lambda$'nın dürüst bir seçimi, test için kullanılmayan veri gerektirir.
- $\lambda \ge 2 \lVert X^{\mathsf T} \varepsilon \rVert_\infty / n$ ise uyumun hatası her tasarım için en çok $3\lambda \lVert \beta^* \rVert_1$'dir (@thm:rgl-slow-rate). Kısıtlı özdeğer koşulu altında $k\lambda^2/\kappa$ mertebesindedir (@def:rgl-restricted-eigenvalue, @prop:rgl-fast-rate). Temsil edilemezlik koşulu altında ve yeterince büyük katsayılarla lasso desteği bulur (@def:rgl-irrepresentable, @thm:rgl-support).
- Elastik ağ lassoya bir ridge cezası ekler (@def:rgl-elastic-net). Korelasyonlu sütun gruplarını bir arada tutar ve çözümü tektir.

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $\lambda$ | cezanın ağırlığı | @sec:rgl-ridge |
| $\hat\beta_\lambda$ | $\lambda$ ağırlığındaki ridge ya da lasso kestirimi | @sec:rgl-ridge |
| $H_\lambda$ | ridge regresyonunun $X (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T}$ şapka matrisi | @sec:rgl-ridge |
| $\operatorname{df}(\lambda)$ | bir uyumun etkin serbestlik derecesi | @sec:rgl-ridge |
| $F(b)$ | lassonun amaç fonksiyonu | @sec:rgl-lasso |
| $S_\lambda$ | $\lambda$ eşiğinde yumuşak eşikleme | @sec:rgl-lasso |
| $\lambda_{\max}$ | lasso çözümü 0 olan en küçük ağırlık | @sec:rgl-path |
| $\beta^*$ | gerçek katsayılar; desteği, büyüklüğü $k$ olan $S$'dir | @sec:rgl-recovery |
| $\kappa$ | kısıtlı özdeğer koşulunun sabiti | @sec:rgl-recovery |
| $\gamma$ | temsil edilemezlik koşulunun sabiti | @sec:rgl-recovery |
| $\alpha$ | elastik ağın cezasında 1-normun payı | @sec:rgl-recovery |
