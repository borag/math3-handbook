---
title: "Notlar"
source: content/N8-fourier-analysis/02-convergence-summability/notes.md
source_hash: "0f85aaf3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dirichlet yakınsaklığın ilk doğru ispatını 1829'da, sonlu sayıda sıçraması, maksimumu ve minimumu olan fonksiyonlar için, bugün onun adını taşıyan çekirdekle verdi [@dirichlet1829]. Riemann'ın trigonometrik seriler üzerine, 1854'te yazılan ve 1867'de yayımlanan incelemesi yerelleştirme ilkesini içerir [@riemann1867]. Dini testini 1880 tarihli kitabında ispatladı [@dini1880]; Jordan da 1881'de sınırlı değişimli fonksiyonları, Dirichlet teoremini bunlara genişletmek için ortaya koydu [@jordan1881].

Fourier serisi bir noktada ıraksayan ilk sürekli fonksiyonu 1876'da du Bois-Reymond buldu [@duboisreymond1876]. Fejér 1909 ve 1910'da, Kısım 2.8'deki bloklarla daha basit örnekler verdi ve Lebesgue sabitlerinin büyümesini buldu [@fejer1910]. Kolmogorov 1923'te, serisi hemen her yerde ıraksayan integrallenebilir bir fonksiyon buldu [@kolmogorov1923]. Lusin 1915'te, karesi integrallenebilir bir fonksiyonun serisinin hemen her yerde yakınsayıp yakınsamadığını sormuştu; yakınsadığını 1966'da Carleson ispatladı [@carleson1966].

Fejér teoremini 1900 tarihli bir notta, henüz öğrenciyken ispatladı [@fejer1900]. Ondan önce Cesàro 1890'da ıraksak serilerin ortalamalarını incelemiş, Frobenius da 1880'de @prop:fejr-cesaro-abel önermesini ispatlamıştı. Tauber, Abel teoreminin @exr:fejr-tauber alıştırmasındaki kısmi karşıtını 1897'de [@tauber1897], Hardy de @exr:fejr-jordan-tauber alıştırmasındaki Tauber türü teoremi 1910'da ispatladı.

Wilbraham bir sıçramanın yakınındaki aşmayı 1848'de hesapladı [@wilbraham1848]. Makalesi okunmadan kaldı ve olay adını, Gibbs'in 1898 ve 1899'da, Michelson'ın başlattığı bir testere dişi tartışması içinde Nature'a yazdığı iki mektuptan aldı [@gibbs1899]. İkinci mektup birincisini düzeltir ve aşmayı betimler. İlk tam çözümlemeyi 1906'da Bôcher verdi.

## Buradan nereye

Bu cildin Bölüm 3'ü seriyi, kısmi toplamların her $f$ için normda yakınsadığı $L^2(\mathbb{T})$'de inceler. Bölüm 4, iyi çekirdeklere çember üzerindeki ısı çekirdeğini ekler ve @exr:fejr-vallee-poussin alıştırmasındaki de la Vallée Poussin çekirdeğini, Weierstrass fonksiyonunun türevi olmadığını ispatlamak için kullanır. Bölüm 5, Fourier dönüşümünün ters çevirme formülünü, $\mathbb{R}^n$ üzerinde iyi bir çekirdek olarak Gauss fonksiyonuyla ispatlar. Bölüm 6, M. Riesz'in eşlenik fonksiyon üzerine teoremini ifade eder; bu teorem $1 < p < \infty$ için $L^p(\mathbb{T})$'de yakınsaklık verir.

Sayısal analiz cildi C1, polinom interpolasyonunun Lebesgue sabitlerini inceler; bunlar Chebyshev noktaları için $\log n$ gibi, eşit aralıklı noktalar için üstel olarak büyür. Sinyal işlemedeki filtreler, $S_N$'nin $1$ olan ağırlıklarının yerine, Fejér ortalamalarının yaptığı gibi $0$'a azalan ağırlıklar koyar ve böylece Gibbs aşmasını giderir.

## Başka kitaplar

[@katznelson2004, Bölüm I ve II] Fejér teoremini çember üzerindeki fonksiyonların homojen Banach uzayları için ispatlar, serileri ıraksak olan sürekli fonksiyonları ve Kolmogorov'un fonksiyonunu kurar. [@steinshakarchi2003a, Bölüm 2 ve 3] iyi çekirdekleri tanıtır, Fejér teoremini ve Abel ortalamalarının yakınsaklığını bu bölümün düzeyinde ispatlar. [@korner1988, Kesim I] önce Fejér teoremini ispatlar ve yakınsaklık problemini tarihi boyunca kısa bölümlerle izler. [@trefethen2019, Bölüm 9] polinom interpolasyonu ve yaklaşımı için Gibbs olayını inceler.

Mathlib'de `AddCircle T` üzerindeki bir fonksiyonun Fourier katsayıları `fourierCoeff`, $L^2$'de yakınsaklık `hasSum_fourier_series_L2`, toplanabilir katsayılar için noktasal toplam `has_pointwise_sum_fourier_series_of_summable` olarak bulunur [@mathlib2026]. Yakınsak bir dizinin Cesàro ortalamalarının yakınsaklığı `Filter.Tendsto.cesaro`, Abel'in limit teoremi `Real.tendsto_tsum_powerSeries_nhdsWithin_lt`'dir. İntegrali $1$ olan ve destekleri bir noktaya büzülen pozitif çekirdeklerin bir ailesiyle evrişim `convolution_tendsto_right`'tır; bu, @thm:fejr-good-kernel teoreminin 1. maddesini bir grup üzerinde böyle çekirdekler için ispatlar. Mathlib'de ne Dirichlet çekirdeği ne de Fejér çekirdeği vardır.
