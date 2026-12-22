---
title: "Notlar"
source: content/N8-fourier-analysis/01-fourier-series/notes.md
source_hash: "0e639ad2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Leonhard Euler'in 1748 tarihli Introductio'su sinüsü ve kosinüsü gerçek bir değişkenin fonksiyonları olarak ele aldı ve onları üstel fonksiyonla, $e^{i v} = \cos v + i \sin v$ biçiminde yazdı [@euler1748, Bölüm 8].

1807'de Joseph Fourier, Paris Akademisi'ne sunduğu bir incelemede, bir aralık üzerindeki keyfî bir fonksiyonun sinüslerin ve kosinüslerin bir toplamı olduğunu öne sürdü. 1822 tarihli kitabı, ısı denklemini bir halkada, bir kürede ve bir küpte böyle serilerle çözer ve katsayıları integrallerle bulur [@fourier1822]. Fourier, serinin yakınsadığının genel bir ispatını vermedi. @exr:fser-heat-ring onun ilk serisini izler.

Peter Gustav Lejeune Dirichlet, yakınsaklığın ilk doğru ispatını 1829'da verdi [@dirichlet1829]. Onun fonksiyonları parçalı monotondur ve sonlu sayıda sıçramaları vardır; bir sıçramada seri iki tek yönlü limitin ortalamasına yakınsar. Bölüm 2, onun teoremini bugün onun adını taşıyan çekirdekle ispatlar.

Bernhard Riemann, trigonometrik seriler üzerine Habilitationsschrift'ini 1854'te yazdı ve Richard Dedekind onu Riemann'ın ölümünden sonra, 1867'de yayımladı [@riemann1867]. Böyle bir serinin temsil edebildiği fonksiyonları incelemek için Riemann, integralini bölüntüler üzerindeki toplamlarla tanımladı. Ayrıca integrallenebilir bir fonksiyonun katsayılarının $0$'a yakınsadığını, @exr:fser-riemann-lemma alıştırmasındaki akıl yürütmeyle ispatladı.

Georg Cantor 1872'de, belirli türden bir kümenin dışındaki her noktada $0$'a yakınsayan bir trigonometrik serinin bütün katsayılarının $0$ olduğunu ispatladı [@cantor1872]. İstisna kümelerini betimlemek için bir kümenin limit noktalarını ve türev kümesini tanımladı. Cantor'un teoremi yalnızca Fourier serileri değil, keyfî trigonometrik seriler hakkındadır; bu yüzden @thm:fser-uniqueness teoreminden farklı bir ifadedir.

Henri Lebesgue'in 1906 tarihli dersleri teoriyi onun integraliyle yeniden kurdu [@lebesgue1906]. Bu dersler, integrallenebilir her fonksiyonun katsayılarının $0$'a yakınsadığını, yani bu bölümdeki @thm:fser-riemann-lebesgue biçimini ispatlar ve sınırlı değişimli fonksiyonları ele alır.

## Buradan nereye

Bölüm 2, @sec:fser-convolution kısmındaki Dirichlet çekirdeğini kapalı biçimde yazar ve $S_N f(\theta)$'nın ne zaman $f(\theta)$'ya yakınsadığını sorar. Dini testini ve Dirichlet ile Jordan'ın testini ispatlar, seriyi Fejér ve Abel ortalamalarıyla toplar ve kare dalganın sıçramasının yakınındaki aşmayı ölçer. Bölüm 3, Parseval özdeşliğini bu bölümün diliyle yeniden ispatlar, çember üzerindeki Sobolev uzaylarını katsayıların azalmasıyla tanımlar ve $\zeta(2k)$ toplamlarını bulur. Bölüm 4, @exr:fser-heat-ring alıştırmasının problemi olan çember üzerindeki ısı denklemini çözer ve Weyl'in eşit dağılım teoremini ispatlar.

$\mathbb{R}^n$ üzerinde katsayının yerini Bölüm 5'in Fourier dönüşümü alır. Riemann-Lebesgue lemması, evrişim için çarpım kuralı ve pürüzsüz fonksiyonların azalması orada da geçerlidir ve ispatları bu bölümdekileri izler.

## Başka kitaplar

[@steinshakarchi2003a, Bölüm 2 ve 3] çember üzerindeki Fourier serilerini, evrişimi, iyi çekirdekleri ve tekliği ele alır. [@katznelson2004, Bölüm I] baştan $L^1(\mathbb{T})$'de çalışır, katsayıların azalmasını inceler ve $0$'a yakınsayan, çift ve dışbükey olan her dizinin, integrallenebilir bir fonksiyonun katsayı dizisi olduğunu ispatlar. Katsayıların istediğimiz kadar yavaş azaldığı @ex:fser-slow-decay ile karşılaştırın. [@folland1999, Bölüm 8] evrişimi ve her boyutta torus üzerindeki Fourier serilerini ele alır.

Mathlib'de [@mathlib2026] uzunluğu $T$ olan çember, kütlesi $1$ olan `AddCircle.haarAddCircle` ölçüsüyle `AddCircle T`'dir; $e_n$ dalgası `fourier n`, katsayı `fourierCoeff`'tir. Bir aralık üzerindeki bir fonksiyon için `fourierCoeffOn_eq_integral`, @def:fser-fourier-coefficient tanımındaki integrali verir. @prop:fser-derivative önermesi `fourierCoeffOn_of_hasDerivAt`'tir, @thm:fser-absolute-convergence teoremi `hasSum_fourier_series_of_summable`'dır ve `span_fourier_closure_eq_top`, @thm:fser-uniqueness teoreminin arkasındaki yoğunluğu verir. Mathlib'de Riemann-Lebesgue lemması $\mathbb{R}$ üzerinde (`Real.zero_at_infty_fourier`) ve $\mathbb{R}^n$ üzerinde (`Real.zero_at_infty_vector_fourierIntegral`) vardır, ama ne çember üzerindeki lemma ne de bir evrişimin katsayıları için çarpım kuralı vardır.
