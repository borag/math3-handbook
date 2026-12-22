---
title: Vektör alanları ve akışlar
source: content/G4-manifolds/05-vector-fields-flows/index.md
source_hash: "95c09794"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küreyi ekseni etrafında sabit bir hızla döndürün. Kürenin her noktası enlem çemberi boyunca hareket eder ve her anda bir hız vektörü vardır, yani noktada bir teğet vektör. Bu hızlar $S^2$ üzerinde bir vektör alanı oluşturur: @fig:vff-opening içindeki resmin (a) panelinde görüldüğü gibi, her noktada bir teğet vektör ve bu vektör pürüzsüz biçimde değişir. Tersine, alan her noktaya bir sonraki gideceği yeri söyler. Okları $t$ süresi boyunca izlemek bütün küreyi bir $\theta_t$ dönüşümüyle hareket ettirir. Burada bu, $t$ açısı kadar bir dönmedir.

::: figure fig:vff-opening {fig=g4-vff-opening width=1.0}
(a) $S^2$ üzerinde $(-y, x, 0)$ alanı; okları küreyi ekseni etrafında döndürür. Oklar ekvatorda uzundur ve kutuplarda sıfırdır. (b) Simit üzerinde açılara göre sabit olan bir alan, $\partial/\partial u + \frac{1}{2} \partial/\partial v$. Hiç sıfırı yoktur. (c) Bir kareye açılmış simit; eğimi $\sqrt{2}$ olan alan ve hiç kapanmayan integral eğrilerinden biri.
:::

Bu bölüm aynı işi her pürüzsüz manifold üzerinde yapar. Vektör alanı, her noktada bir teğet vektörün pürüzsüz bir seçimidir; Bölüm 2'deki teğet demetin bir kesitidir. İntegral eğrileri her haritada bir diferansiyel denklem sistemini çözer, bu yüzden N1 ve N3'ün teoremleri gereğince vardırlar ve tektirler. Hep birlikte alanın akışını oluştururlar: $\theta_s \circ \theta_t = \theta_{s + t}$ özelliğini sağlayan bir $\theta_t$ difeomorfizma ailesi. Kompakt bir manifoldda akış bütün zamanlar için tanımlıdır. Simit üzerinde sabit bir alanın akışı yoğun biçimde dolanabilir, doğru üzerinde ise $x^2 \, \partial/\partial x$ alanı noktalarını sonlu sürede sonsuza fırlatır.

İki vektör alanı $X$ ve $Y$ için bir Lie parantezi $[X, Y]$ vardır; bu üçüncü bir alandır. $X$ ve $Y$ akışlarının değişmeli olmaktan ne kadar uzak olduğunu ölçer. $X$ boyunca, sonra $Y$ boyunca, sonra $X$ boyunca geri ve $Y$ boyunca geri gidin; her biri $t$ süresince olsun. Başlangıç noktasını yaklaşık $t^2 [X, Y]$ kadar ıskalarsınız. $S^2$ üzerinde üç eksen etrafındaki dönmeler, parantezleri $\mathbb{R}^3$ içindeki vektörel çarpımı izleyen alanlar verir. Bölüm akış kutusu teoremiyle biter: bir alanın sıfır olmadığı bir noktanın yakınında bir harita, onu $\partial/\partial x^1$ sabit alanına dönüştürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir manifold üzerinde pürüzsüz vektör alanlarını tanımlamak ve $S^1$, $T^2$ ve boyutu tek sayı olan her küre üzerinde hiçbir yerde sıfır olmayan alanlar vermek;
- bir vektör alanını $C^\infty(M)$ üzerinde bir türetme olarak ele almak;
- bir alanın integral eğrilerini ve akışını bulmak; varlıklarını, tekliklerini ve pürüzsüzlüklerini diferansiyel denklemler teoremlerinden ispatlamak;
- bir alanın tam olup olmadığına karar vermek ve kompakt bir manifold üzerindeki her alanın tam olduğunu ispatlamak;
- alanları difeomorfizmalarla ileri itmek ve akışları manifoldlar arasında taşımak için ilişkili alanları kullanmak;
- Lie parantezlerini koordinatlarla hesaplamak ve iki akışın değişmeli olup olmadığını test etmek için kullanmak;
- bir alanı regüler bir noktanın yakınında akış kutusu teoremiyle düzleştirmek;
- bir akışı Runge-Kutta yöntemiyle integre etmek ve dört akışın farkını bir programla ölçmek.

## Ön koşullar

Bölüm 2'den pürüzsüz dönüşümleri ve difeomorfizmaları (@def:tgt-smooth-map, @def:tgt-diffeomorphism), türetmeleri ve teğet uzayları (@def:tgt-derivation, @def:tgt-tangent-space), diferansiyeli ve zincir kuralını (@def:tgt-differential, @thm:tgt-chain-rule), eğrilerin hızlarını (@def:tgt-velocity) ve teğet demeti (@def:tgt-tangent-bundle) bilmeniz gerekir. Ayrıca ters fonksiyon teoremine (@thm:tgt-inverse-function) ihtiyacınız var. Bölüm 3'ten gömülü altmanifoldları (@def:sie-embedded-submanifold) ve simit üzerindeki yoğun doğruyu (@prop:sie-dense-line) bilmeniz gerekir. N1'den [[initial-value-problem|başlangıç değer problemi]]ni (@def:solution-ivp) bilmeniz gerekir. N3'ten yerel çözümlerin varlığını (@thm:cmap-picard-local), [[lipschitz-map|Lipschitz dönüşümleri]] için global teoremi (@thm:cmap-picard-lindelof) ve başlangıç değerlerine bağımlılığı (@thm:cmap-dependence) bilmeniz gerekir. N2'den $\mathbb{R}^n$ içindeki [[vector-field|vektör alanlarını]] ve onların [[flow-line|akış çizgilerini]] (@def:vector-field, @def:flow-line) bilmeniz gerekir. A1'den [[cross-product|vektörel çarpımı]] (@def:cross-product) bilmeniz gerekir.
