---
title: "Sonraki adım"
source: content/N9-partial-differential-equations/99-back/02-n9-where-next.md
source_hash: "6c21b49c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık Laplace, ısı ve dalga denklemlerini bütün uzayda ve sınırı olan bölgelerde çözebilirsiniz. Tekliği maksimum ilkesiyle ve enerjiyle ispatlayabilirsiniz; varlığın ya da tekliğin bozulduğu örnekleri bilirsiniz. Karakteristikleri bir çözüm kırılana kadar izleyebilir ve çözümü köşelerle ya da şoklarla sürdürebilirsiniz. Bir davulun özdeğerleriyle ve sabit katsayılı her doğrusal denklem için bir temel çözümle tanıştınız. Bu beceriler birkaç yol açar.

## N11 Eliptik Denklemler

Kısım 7.5 sınırlı bir açık kümenin enerji uzayını kullandı, Kısım 8.3 de bu uzayda bir enerjinin minimumunu buldu. N11 bu uzaya bir Sobolev uzayı der ve böyle uzayların teorisini kurar. Sonra katsayıları noktadan noktaya değişen denklemleri çözer: önce bir zayıf çözüm, sonra zayıf çözümün pürüzsüz olduğunun bir ispatı. Kısım 3.7'deki Weyl lemması bu ikinci adımın ilk örneğidir. N11'in dönüm noktası De Giorgi, Nash ve Moser teoremidir: katsayılar yalnızca sınırlı ve ölçülebilir olduğunda bile böyle bir çözüm Hölder süreklidir.

## N22 Evrim Denklemleri

Kısım 7.6 ısı denkleminin çözümünü $e^{t\Delta}g$ olarak yazdı. N22, Hille ve Yosida teoremiyle, birçok $A$ operatörü için $e^{tA}$'ya bir anlam verir ve doğrusal olmayan denklemleri doğrusal olanların bir bozulması olarak ele alır. Bölüm 10'un şoklarının çok daha zor olduğu sistemleri de ele alır. Dönüm noktası, $\mathbb{R}^3$'teki Navier-Stokes denklemlerinin, sonlu enerjili her başlangıç hız alanı için global bir zayıf çözümü olduğunu söyleyen Leray teoremidir. N11 ve N13 Harmonik Analiz gerekir.

## N17 Varyasyonlar Hesabı

Kısım 8.2'deki Dirichlet ilkesi, harmonik bir fonksiyonu bir integralin minimumu olarak buldu. Kısım 9.7'deki Hopf-Lax formülü de bir minimumdur. N17 böyle minimumları genel olarak inceler ve düzenli dışbükey integralleri en küçük yapan fonksiyonların pürüzsüz olduğunu ispatlar. Hamilton-Jacobi denklemine de döner. Orada, Hamilton fonksiyonu dışbükey olmadığında da doğru çözümü seçen viskozite çözümlerini tanımlar. N11 ve C8 Klasik Mekanik gerekir.

## N13 Harmonik Analiz

Kısım 4.1, $-\Delta u = f$'yi Newton potansiyeliyle çözdü. $f$, $L^p$'deyse, $u$'nun ikinci türevleri de $L^p$'de midir? $1 < p < \infty$ için öyledir ve N13'ün dönüm noktası olan Calderón ve Zygmund teoremi bunu ispatlar. N13 için yalnızca N8 gerekir, dolayısıyla onu şimdi okuyabilirsiniz.

## C15 Genel Görelilik

Einstein denklemleri, doğrusal olmayan dalga denklemlerinden oluşan bir sistemdir. Kısım 8.5'in, dışında bir sinyalin hissedilmediği konisi, eğri bir uzay-zamanın ışık konisi olur. C15'in dönüm noktası, bu denklemler için başlangıç değer probleminin iyi konulmuş olduğunu söyleyen Choquet-Bruhat teoremidir. G8 Riemann Geometrisi de gerekir.

## C23 Matematiksel Biyoloji

Kısım 2.6 yaşlara ayrılmış bir nüfusu, Bölüm 5 ise ısının difüzyonunu izledi. C23 bir nüfusun aynı anda hem büyümesine hem yayılmasına izin verir. Dönüm noktası, $r$ büyüme hızı ve $D$ difüzyon hızı olmak üzere, ilerleyen bir cephenin en küçük $2\sqrt{rD}$ hızıdır. N10 Dinamik Sistemler ve P4 Stokastik Süreçler de gerekir.

## C18 Sürekli Ortamlar Mekaniği ve Alanlar

Bölüm 1 model denklemleri denge yasalarından türetti. C18 bunu katılar, akışkanlar ve elektromanyetik alanlar için yapar ve her biri üzerine ilk teoremleri ispatlar. Bölüm 10'un şoklarıyla gazlarda ve esnek cisimlerde karşılaşır. Eriyen buzun kenarı gibi serbest sınırları da ele alır. N11 ve C8 gerekir.

## Bu kitabın yanında

Kapanışın dışındaki dört kitap, Bağlantı kısımlarında bu kitapla buluşur. C8 Klasik Mekanik, Kısım 2.5'teki süreklilik denklemini faz uzayındaki hacim için, Hamilton-Jacobi denklemini de parçacıkların hareketi için kullanır. P4 Stokastik Süreçler, Dirichlet problemini rastgele bir yolla çözer: $x$'teki çözüm, $x$'ten başlayan bir Brown hareketinin bölgeden çıktığı noktadaki sınır değerlerinin ortalamasıdır. Isı çekirdeği aynı hareketin yoğunluğudur. C1 Sayısal Analiz, Kısım 3.9'un büyük doğrusal sistemlerini çözer. Sonuncusu N11'dir.

## Başka kitaplar

Dört kitap, her biri kendi sırası ve beğenisiyle, bu kitabın konularından birçoğunu kapsar.

- L. C. Evans, *Partial Differential Equations*, standart lisansüstü ders kitabıdır. İlk dört bölümü bu kitabın konularını ele alır, geri kalanı Sobolev uzaylarına ve doğrusal olmayan denklemlere geçer.
- F. John, *Partial Differential Equations*, daha kısadır ve klasik formüllere yakındır; dalga denklemi üzerine özenli bölümleri vardır.
- W. A. Strauss, *Partial Differential Equations: An Introduction*, daha az ön koşul ister ve fizikten birçok problem içerir.
- G. B. Folland, *Introduction to Partial Differential Equations*, Fourier dönüşümünü baştan beri kullanır ve N8'i okumuş birine uygundur.

Kendi notlarınızı, aklınızda bir soruyla yeniden okuyun. Her teorem için: hangi tür denklem hakkındadır ve öteki türler için bozulur mu? Maksimum ilkesi dalga denklemi için, sonlu hız ise ısı denklemi için bozulur. Bu iki bozulmayı açıklayabilen bir okur kitabı anlamıştır.
