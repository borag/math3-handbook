---
title: "Notlar"
source: content/N23-special-functions-asymptotics-approximation/03-summability/notes.md
source_hash: "12ee8d81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

On sekizinci yüzyılda Leonhard Euler ıraksak serileri serbestçe kullandı. $1 - 1 + 1 - \cdots$ serisine $\frac12$ değerini verdi, $1 - 2^m + 3^m - \cdots$ serilerinin değerlerini buldu ve zeta fonksiyonunun fonksiyonel denklemini bunlardan gördü, $1 - 1! + 2! - 3! + \cdots$ serisine de birkaç yoldan bir sayı iliştirdi. Fikri, bir serinin bir ifadeden geldiği ve ifadenin değerinin toplam olduğuydu. Hardy bu hikâyeyi anlatır ve hesaplardan hangilerini çağdaş bir tanımın kapsadığını açıklar [@hardy1949].

On dokuzuncu yüzyılda, Abel ve Cauchy'nin çalışmalarından sonra, ıraksak serilerden çoğunlukla kaçınıldı. Onları tanımlar geri getirdi. 1882'de Otto Hölder kısmi toplamların ortalamalarını yineledi ve limitlerini Abel limitiyle karşılaştırdı [@holder1882a]. 1890'da Ernesto Cesàro, iki serinin çarpımı için daha yüksek mertebeden ortalamaları ortaya koydu [@cesaro1890]. @exr:smby-cauchy-product onun teoreminin ilk durumudur. Émile Borel yöntemleri üzerine uzun bir incelemeyi 1899'da yayımladı [@borel1899].

Matrislerle kurulan genel teori, düzenli üçgensel matrisleri 1911'de karakterize eden Otto Toeplitz ile başladı [@toeplitz1911]. Louis Silverman 1913'te böyle tanımlar üzerine bir kitap yazdı [@silverman1913] ve teorem bugün iki adı da taşır. Hugo Steinhaus 1911'de hiçbir düzenli matrisin sıfırlardan ve birlerden oluşan bütün dizileri toplamadığını gösterdi [@steinhaus1911]. @sec:smby-norlund kısmındaki ortalamalar Niels Erik Nörlund'un adını taşır, ama onları ondan önce Georgy Voronoi tanımlamıştı [@woronoi1932]. Stanisław Mazur ve Władysław Orlicz bir matrisin hangi dizileri toplayabildiğini inceledi. Ana sonuçlarını 1933'te ispatsız, ispatları 1954'te verdiler [@mazurorlicz1954].

## Buradan nereye

Bölüm 4 ters yönde gider: toplanabilir bir serinin yakınsadığı koşulları bulur ve asal sayı teoremini böyle bir teoremle ispatlar. Bölüm 5, $\sum (-1)^n n! \, x^n$ serisine ve Borel'in daha geniş yöntemine döner; orada seri bir fonksiyonun asimptotik açılımıdır. @sec:smby-cutoff kısmındaki pürüzsüz kesmeler Bölüm 11'de Mellin dönüşümleriyle geri gelir ve orada açılımın her terimi bir kutba aittir.

Fizikte $1 + 2 + 3 + \cdots$ gibi bir toplama bir kesmeyle ya da zeta fonksiyonuyla sonlu bir parça verilir. @thm:smby-smooth-cutoff iki sonlu parçanın neden eşit olduğunu ve ayrıca $N^2$'li bir terimin dışarıda bırakıldığını gösterir.

## Başka kitaplar

[@hardy1949] konunun klasik kitabıdır ve bu bölümün bütün yöntemlerini ve çok daha fazlasını işler. [@knopp1990, Bölüm 8 ve 13] daha kolay bir giriştir ve Euler dönüşümünün birçok örneğini içerir. [@korevaar2004, Bölüm 1] Cesàro, Abel ve Lambert yöntemlerini ilk Tauber teoremleriyle birlikte tanıtır.

Mathlib'de [@mathlib2026] Abel'in limit teoremi, gerçek seriler için `Real.tendsto_tsum_powerSeries_nhdsWithin_lt`, 1'deki bir sektörde karmaşık seriler için `Complex.tendsto_tsum_powerSeries_nhdsWithin_stolzSet` olarak bulunur. `Filter.Tendsto.cesaro` teoremi, yakınsak bir dizinin ortalamalarının dizinin limitini koruduğunu söyler. Banach-Steinhaus teoremi `banach_steinhaus`'tur. Mathlib'de ıraksak seriler için toplanabilme yöntemleri yoktur, dolayısıyla Silverman-Toeplitz teoremi, Cesàro mertebeleri ve Borel, Euler ve Nörlund yöntemleri orada bulunmaz.
