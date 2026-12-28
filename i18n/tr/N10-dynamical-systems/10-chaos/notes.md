---
title: Notlar
source: content/N10-dynamical-systems/10-chaos/notes.md
source_hash: "36941f06"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Lorenz, 1961'de bir hava durumu modelini üç basamağa yuvarlanmış sayılardan yeniden başlattığında başlangıç koşullarına hassas bağımlılığı buldu. 1963 tarihli makalesi [@lorenz1963] bir konveksiyon modelini üç denkleme indirgedi ve $z$'nin ardışık maksimumlarını @fig:chao-lorenz-map içindeki gibi çizdi. Makaleyi on yıl boyunca meteorologlar okudu, matematikçiler ise neredeyse hiç okumadı. Li ve Yorke [@li1975] kaos sözcüğüne matematiksel kullanımını kazandırdı. Devaney'nin tanımı, [@devaney2003] kitabının 1986'daki ilk basımında yer aldı ve ders kitaplarının tanımı oldu. Banks, Brooks, Cairns, Davis ve Stacey [@banks1992], bu tanımın üçüncü koşulunun ilk ikisinden çıktığını gösterdi.

Adler, Konheim ve McAndrew [@adler1965], Kolmogorov ve Sinai'nin ölçüler için tanımladığı entropiden sonra, topolojik entropiyi açık örtülerle tanımladı. Bowen [@bowen1971] ve Dinaburg, bu bölümün kullandığı ayrılmış ve geren kümelerle tanımı verdi. Misiurewicz ve Szlenk [@misiurewicz1980] entropiyi monoton parça sayılarıyla ilişkilendirdi. Adler ve Weiss [@adler1970], kedi dönüşümünün entropisini bir Markov bölüntüsüyle hesapladı.

Oseledets [@oseledets1968], bir değişmez ölçünün hemen her noktası için @def:chao-lyapunov-exponent içindeki üsleri veren çarpımsal ergodik teoremi ispatladı. Ruelle ve Takens [@ruelle1971], türbülans için garip çekici adını ortaya attı. Hénon [@henon1976], kendi dönüşümünü Lorenz sisteminin dönüş dönüşümü için daha basit bir model olarak buldu. Kaplan ve Yorke [@kaplan1979], boyutlarını 1979 tarihli bir konferans cildinde önerdi. Bowen [@bowen1975], hiperbolik kümeler için gölgelemeyi ispatladı. Tucker [@tucker2002], aralık aritmetiği ve orijin yakınındaki bir normal biçimle Lorenz çekicisinin var olduğunu ispatladı.

## Buradan nereye

Bölüm 9, at nalını ve gölgelemenin ve pozitif entropinin genel olarak ispatlandığı hiperbolik kümeleri kurar. Bölüm 11, @eq:chao-mean-log içindeki ortalamaları Birkhoff ortalamalarına dönüştürür ve bunların ne zaman yakınsadığını sorar. Bölüm 13, kaosla polinomların Julia kümelerinde yeniden karşılaşır. N16, Bölüm 8, bir ölçünün entropisini tanımlar ve onu @def:chao-entropy ile ilişkilendiren varyasyonel ilkeyi ispatlar. Oseledets teoremi, planlanan N42 Pürüzsüz Ergodik Teori ve Rijitlik cildinin konusudur.

## Başka kitaplar

[@devaney2003], Devaney kaosunu, kaydırma dönüşümünü, Hénon dönüşümünü ve sembolik dinamiği birçok örnekle ele alır. [@strogatz2018, Bölüm 9, 10 ve 12], Lorenz sistemini, onun dönüş dönüşümünü, Lyapunov üslerini ve Hénon dönüşümünü sayısal deneylerle tanıtır. [@lind1995], sonlu tipte kaydırmaların entropisi için başvuru kaynağıdır. [@demelo1993], Misiurewicz ve Szlenk teoremini ispatlar ve tek tepeli dönüşümlerin entropisinin yoğurma teorisini ele alır. [@guckenheimer1983], geometrik Lorenz çekicisini ve genel olarak garip çekicileri tartışır.

Mathlib, bir düzgün uzayın bir dönüşümünün topolojik entropisini, Bowen ve Dinaburg tarzı örtülerle, genişletilmiş gerçek sayılarda değerler alan `coverEntropy` olarak tanımlar [@mathlib2026]. `coverEntropy_eq_iSup_netEntropyEntourage` ayrılmış kümelerle sürümü verir, `Metric.IsSeparated` ise bir metrik uzayın ayrılmış kümelerini verir. `coverEntropy_image_of_comap` ve `coverEntropy_image_le_of_uniformContinuous`, @thm:chao-entropy-conjugacy içindeki değişmezliği ve faktörler için eşitsizliği verir. `HasDerivAt.iterate`, @eq:chao-mean-log arkasındaki yörünge boyunca zincir kuralıdır ve @exr:chao-lean içinde kullanılır. Hausdorff boyutu `dimH` ile gösterilir. Lyapunov üsleri, gölgeleme ve kutu sayma boyutu Mathlib'de yoktur.
