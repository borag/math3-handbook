---
title: Notlar
source: content/N6-measure/02-sigma-algebras/notes.md
source_hash: "9446e752"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kümelerin sayılabilir toplamsal bir ölçüsünü ilk isteyen Émile Borel oldu. 1898 tarihli derslerinde $[0, 1]$ aralığının, aralıklardan ayrık kümelerin sayılabilir birleşimleri ve farklar yoluyla elde edilen kümelerini ölçer [@borel1898]. Her küme, ölçülerin toplamını ya da farkını alır. Bunlar @sec:salg-generated içindeki Borel kümeleridir ve @exr:salg-borel-1898 onun iki işleminin bu kümelerin hepsine zaten ulaştığını gösterir. Borel, bir kümenin değerinin kümenin nasıl kurulduğuna bağlı olmadığını tam olarak göstermedi. Bunu 1902'de Lebesgue'in dış ölçüsü yaptı ve Bölüm 3 onun yolunu izler.

Doğrudan herhangi bir kümeye geçişi 1915'te Maurice Fréchet yaptı [@frechet1915]. Soyut bir kümenin, sayılabilir birleşimler ve farklar altında kapalı bir alt küme ailesini, bu aile üzerinde sayılabilir toplamsal bir küme fonksiyonunu ve böyle bir fonksiyona göre integrali ele aldı. Bu makaleyle birlikte ölçü artık uzunluğa bağlı değildir. Andrey Kolmogorov, 1933'te olasılığı aynı kavramlara dayandırdı: olasılık, olaylardan oluşan bir σ-cebir üzerinde toplam kütlesi $1$ olan bir ölçüdür ve rastgele değişken ölçülebilir bir fonksiyondur [@kolmogorov1933].

π-λ teoreminin iki kaynağı vardır. Wacław Sierpiński, 1928'de belirli işlemler altında kapalı küme aileleri üzerine genel bir teorem ispatladı [@sierpinski1928]. Bu sonuç @thm:salg-pi-lambda içindeki argümanı zaten içerir. Eugene Dynkin, Markov süreçleri üzerine kitabında teoremi olasılığın standart bir aracı yaptı [@dynkin1961] ve @def:salg-dynkin içindeki aileler onun adını taşır. @exr:salg-monotone-class içindeki monoton sınıf teoremi, aynı fikrin daha eski bir biçimidir.

## Buradan nereye

Bölüm 3, $\mathcal{B}(\mathbb{R})$ üzerinde ve onun tamlaması üzerinde Lebesgue ölçüsünü kurar. Artan fonksiyonların ölçülerini de bununla kurar, bunların tekliği @cor:salg-line ile verilir. Bölüm 4 ölçülebilir fonksiyonları tanımlar. $\sigma(\mathcal{C})$, $\mathcal{C}$'yi içeren en küçük σ-cebir olduğundan, ölçülebilirlik testi üreteçlere indirgenir. Bölüm 7 iki ölçünün çarpımını kurar ve onun tek olduğunu göstermek için π-λ teoremini kullanır. Bölüm 12, bir Radon ölçüsünün sürekli fonksiyonların integralleriyle belirlendiğini gösterir. Olasılıkta P3, koşullu beklenen değerleri ve bağımsız σ-cebirleri aynı araçlar üzerine kurar.

## Başka kitaplar

Billingsley'in kitabı bu bölümün konusunu olasılık için geliştirir ve π-sistemlerini ve Dynkin sistemlerini ilk bölümden itibaren kullanır [@billingsley1995, Bölüm 1]. Folland'ın kitabı π-λ teoremini monoton sınıf teoremi biçiminde ispatlar ve doğru üzerindeki Borel ölçülerini dağılım fonksiyonları yoluyla verir [@folland1999, Bölüm 1]. Mathlib'de bir tip üzerindeki σ-cebir `MeasurableSpace` sınıfıdır, üyeleri `MeasurableSet` sağlar, üretilen σ-cebir `MeasurableSpace.generateFrom` ve Borel σ-cebiri `borel` ile gösterilir. Ölçüler `MeasureTheory.Measure` ile, `Measure.count` ve `Measure.dirac` ile birlikte verilir. @sec:salg-pi-lambda içindeki aileler `IsPiSystem` ve `MeasurableSpace.DynkinSystem` ile gösterilir, π-λ teoremi `MeasurableSpace.induction_on_inter` ve @thm:salg-uniqueness ise `MeasureTheory.ext_of_generate_finite` ile gösterilir [@mathlib2026].
