---
title: Notlar
source: content/C1-numerical-analysis/01-floating-point/notes.md
source_hash: "9da54316"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

K. Zuse'nin 1941 tarihli Z3 röleli bilgisayarı ikili kayan noktayı zaten kullanıyordu. 1960'larda ve 1970'lerde her bilgisayar üreticisinin kendi biçimi ve kendi yuvarlama kuralları vardı. W. Kahan, 1985'te IEEE 754 standardına dönüşen çalışmayı yönetti. Standart 2008 ve 2019'da gözden geçirildi [@ieee2019]. Kahan bu çalışma için 1989'da Turing Ödülü'nü aldı. Telafili toplama üzerine notu [@kahan1965] daha eskidir.

J. Wilkinson, yuvarlama hatalarının analizini 1950'lerde İngiltere'deki National Physical Laboratory'de oluşturdu. Makalesi [@wilkinson1959], tesadüfen karşılaştığı ve @sec:flp-conditioning içindeki polinomu anlattı. Kitabı [@wilkinson1963] geri hata analizini standart yöntem hâline getirdi. P. Sterbenz lemmasını 1974'te ispatladı. D. Goldberg'in derlemesi [@goldberg1991] bu sonuçları programcılara ulaştırdı. W. Horner yöntemini 1819'da yayımladı ama on üçüncü yüzyılın Çinli matematikçileri ve I. Newton bu yöntemi daha önce biliyordu.

## Buradan nereye

Standart model, bu ciltteki her hata analizinin başlangıcıdır. Bölüm 2, Newton yöntemini durdurmak için Horner algoritmasının yürüyen hata sınırını kullanır. Bölüm 7, Gauss yok etmesinin geriye doğru kararlılığını @eq:flp-model ile ispatlar. Bölüm 11, @sec:flp-stability içindeki kararsız indirgeme bağıntısını çok adımlı yöntemler için bir kararlılık teorisine dönüştürür. C3, analizi sayısal doğrusal cebir için sürdürür.

Hatasız dönüşümler, @lem:flp-two-sum içindeki gibi, telafili Horner algoritmalarını ve iki katı duyarlık kadar doğru iç çarpımları verir [@muller2018]. Karma duyarlık, işin büyük kısmı için 16 bitlik biçimleri, örneğin $u = 2^{-8}$ olan bfloat16 biçimini, analizin gerekli gördüğü yerlerde ise çift duyarlığı kullanır.

## Başka kitaplar

N. Higham [@higham2002], Bölüm 1 ile 5 arası, eksiksiz ispatlar ve tarihçeyle bu bölümün başvuru kaynağıdır. M. Overton [@overton2001], IEEE 754'e kısa bir giriştir. J.-M. Muller ve yazar arkadaşları [@muller2018], kayan nokta aritmetiğinin el kitabını yazdı. L. Trefethen ve D. Bau [@trefethenbau1997, Ders 13 ile 15], kayan noktayı ve kararlılığı doğrusal cebir diliyle ele alır.
