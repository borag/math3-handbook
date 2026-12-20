---
title: Notlar
source: content/N2-multivariable-calculus/11-change-of-variables/notes.md
source_hash: "ba958c0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Euler, 1769 tarihli bir makalede çift katlı integrallerde değişkenleri değiştirdi [@euler1769] ve iki değişken için çarpanı buldu. Lagrange, 1773'te bir elipsoidin çekimini küresel koordinatlarda hesaplarken aynısını üç katlı integraller için yaptı [@lagrange1773]. İkisi de kendi durumu için çarpanı elle buldu [@katz1982]. Carl Gustav Jacob Jacobi, 1841 tarihli uzun bir makalede $n$ değişkenli $n$ fonksiyonun kısmi türevlerinin determinantını inceledi [@jacobi1841]. Bu determinantın ana özelliklerini ispatladı. Bunların arasında iki dönüşümün bileşkesi için çarpım kuralı ve fonksiyonlar birbirine bağlı olduğunda determinantın 0 olması vardır. Katlı integralde değişken değiştirme formülünü de yazdı. James Joseph Sylvester, 1853 tarihli bir makalede determinanta Jacobi adını verdi [@sylvester1853].

Sıfırdan farklı determinantlı bütün $C^1$ sınıfı dönüşümler için geçerli bir ispat çok daha sonra geldi. Yirminci yüzyılın ilk yarısındaki olağan ispatlar boyut üzerinden tümevarım kullandı ve dönüşümü, her biri tek bir koordinatı değiştiren basit dönüşümlerin bileşkesi olarak yazdı. Jacob Schwartz, 1954'te kısa ve doğrudan bir ispat verdi [@schwartz1954]. Küçük bir küpün görüntüsünü türevin paralelyüzü ile karşılaştırdı ve ters eşitsizlik için ters dönüşümü kullandı. Bu, @sec:cov-theorem içindeki yöntemdir.

Laplace, 1774 tarihli olasılık üzerine bir çalışmada $\int e^{-x^2} \, dx = \sqrt\pi$ değerini hesapladı [@laplace1774] ve Gauss aynı integrali 1809'da hata yasası için kullandı [@gauss1809]. @prop:gaussian-integral-polar içindeki kutupsal koordinatlarla ispat çoğunlukla Poisson'a atfedilir. Ludwig Schläfli, 1850 ile 1852 arasında $n$ boyutlu bir geometri yazdı. Bu geometride düzgün politoplar ve küreler üzerindeki hacimler vardı [@schlafli1901]. Çağının matematikçilerinden pek azı üç boyuttan yüksek geometriyi ciddiye aldı ve eser ancak 1901'de, ölümünden sonra basıldı.

## Buradan nereye

Bölüm 12 ile 15, aralıkların ve dikdörtgenlerin dönüşümler altındaki görüntüleri olan eğriler ve yüzeyler üzerinde integral alır. Orada çarpan, bir determinantın mutlak değeri yerine, bir teğet vektörün uzunluğu ya da iki teğet vektörün paralelkenarının alanıdır. Bölüm 16, $\det J_{\boldsymbol{\Phi}} \, du_1 \cdots du_n$ çarpanını mutlak değer olmadan bir diferansiyel formun geri çekilmesi olarak yazar ve işaret yönlendirmeye dönüşür. N6 Ölçü cildi, $f$'nin yalnızca integrallenebilir olması gereken Lebesgue integrali için değişken değiştirme formülünü ispatlar. Olasılık kuramında, bir $\boldsymbol{\Phi}(\mathbf{X})$ rastgele vektörünün yoğunluğu, $\mathbf{X}$'in yoğunluğundan aynı formülle elde edilir ve $n$ boyutlu normal dağılım çok değişkenli istatistiğin temelidir.

## Başka kitaplar

[@spivak1965, Bölüm 3], değişken değiştirme teoremini boyut üzerinden tümevarımla ve birimin ayrışımlarıyla birkaç yoğun sayfada ispatlar. [@munkres1991, Bölüm 4], difeomorfizmayı her seferinde tek bir koordinatı değiştiren dönüşümlere ayırarak, bütün ayrıntılarıyla ispatlar. [@lebl2023, Bölüm 10], teoremi Bölüm 10'daki Jordan ölçülebilir kümelerle ele alır ve çok sayıda alıştırma içerir. Mathlib teoremi, ölçülebilir bir küme üzerinde türevlenebilir ve bire bir bir dönüşüm ile Lebesgue integrali için `MeasureTheory.integral_image_eq_integral_abs_det_fderiv_smul` olarak, kutupsal koordinatları ise `integral_comp_polarCoord_symm` olarak ifade eder [@mathlib2026].
