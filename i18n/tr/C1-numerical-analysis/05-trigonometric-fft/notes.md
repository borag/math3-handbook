---
title: Notlar
source: content/C1-numerical-analysis/05-trigonometric-fft/notes.md
source_hash: "d398f5a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

C. F. Gauss, 1805'te Pallas ve Juno asteroitlerinin yörüngelerini, açının eşit adımlarında yapılmış gözlemlerden belirlemek için trigonometrik interpolasyon kullandı. Aynı yayımlanmamış çalışmada, uzunluğu $N = N_1 N_2$ olan bir dönüşümü daha kısa dönüşümlere bölerek katsayıları hesapladı. Bu, FFT'nin fikridir. Çalışma ancak 1866'da, toplu eserlerinde, Latince olarak ve yöntemi gizleyen bir gösterimle yayımlandı. Heideman, Johnson ve Burrus [@heideman1984] bu tarihi izlediler. Ayrıca C. Runge'nin 1903'teki, G. C. Danielson ile C. Lanczos'un 1942'deki ve I. J. Good'un 1958'deki sonraki yöntemlerini de incelediler. Bu yöntemlerin her biri fikrin bir parçasını yeniden bulmuştu.

J. W. Cooley ve J. W. Tukey, genel bileşik $N$ için algoritmayı 1965'te yayımladı [@cooley1965]. O zamanın sayısal bilgisayarları algoritmayı hemen yararlı kıldı ve birkaç yıl içinde spektroskopide, kristalografide, sinyal işlemede ve kısmi diferansiyel denklemlerin çözümünde kullanıldı. A. Schönhage ve V. Strassen, 1971'de bu algoritmayı $n$ basamaklı tam sayıları $O(n \log n \log \log n)$ bit işlemiyle çarpmak için kullandı [@schonhage1971]. D. Harvey ve J. van der Hoeven 2021'de $O(n \log n)$'e ulaştı [@harvey2021]. FFT'nin ilk hata çözümlemeleri 1960'larda ortaya çıktı. Higham [@higham2002], @sec:tgi-rounding içindeki sınırı ispatıyla birlikte verir. Periyodik fonksiyonlar için yamuk kuralının hızlı yakınsaması on dokuzuncu yüzyılda biliniyordu. Trefethen ve Weideman [@trefethen2014] bunun uzun tarihini inceler.

## Buradan nereye

Bölüm 6, Euler-Maclaurin formülü aracılığıyla periyodik yamuk kuralına geri döner, her mertebeden sonlu fark formüllerini türetir ve @sec:tgi-chebyshev içindeki Chebyshev katsayıları üzerine Clenshaw-Curtis kuadratürünü kurar. Bölüm 8, ayrık Laplasyen ile karşılaşır. Bu operatörün periyodik bir ızgaradaki matrisi dairesel bir matristir ve @thm:tgi-convolution ile gösterildiği gibi FFT ile köşegenleştirilir. Bölüm 12, spektral türev almanın $ik$ özdeğerlerini kullanarak kısmi diferansiyel denklemlerin bu tür ayrıklaştırmalarının neden katı olduğunu gösterir.

## Başka kitaplar

Trefethen [@trefethen2019], Chebyshev katsayılarını FFT ile hesaplar. Chebyshev ile trigonometrik interpolasyon arasındaki bağı, programlı kısa bölümlerde açıklar. @sec:tgi-chebyshev onun anlatımını izler. Higham [@higham2002], FFT'nin doğruluğu üzerine bir bölüm içerir. Bu bölümde @eq:tgi-fft-error sınırı ve deneyler yer alır. Trefethen ve Weideman [@trefethen2014], periyodik fonksiyonlar için ve gerçek sayı doğrusu üzerinde yamuk kuralını birçok örnekle ele alır.
