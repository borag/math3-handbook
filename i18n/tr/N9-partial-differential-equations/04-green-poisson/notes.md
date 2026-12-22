---
title: "Notlar"
source: content/N9-partial-differential-equations/04-green-poisson/notes.md
source_hash: "583c6f8b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

George Green, Nottingham'da az öğrenim görmüş bir değirmenciydi. 1828'de elektrik ve manyetizma üzerine bir denemeyi kendi parasıyla yayımladı [@green1828]. Bu deneme “potansiyel fonksiyonu” sözünü ortaya atar, ikinci özdeşliği ispatlar ve bugün onun adını taşıyan fonksiyonu kullanır. Onu az kişi okudu. William Thomson 1845'te bir kopyasını buldu ve onu bir matematik dergisinde yeniden bastırdı.

Poisson, yoğunluğu $\rho$ olan bir kütlenin $V$ potansiyelinin, kütlenin içinde $\Delta V = -4\pi\rho$ denklemini sağladığını gösterdi; Laplace orada $0$ yazmıştı. Adı, 1820'lerde trigonometrik serileri toplamak için kullandığı, diskteki integral için de kullanılır. Belirli integraller üzerine incelemesi [@poisson1823] bu çalışmanın bir parçasıdır. Schwarz, diskteki integralin sınır değerlerini aldığının ilk tam ispatını verdi ve 1870'te, problemi bölgelerin birleşimleri için kendi alterne yöntemiyle çözdü [@schwarz1870].

Sonradan Lord Kelvin olan Thomson, bir küre ve bir nokta yük için görüntüler yöntemini buldu. Bir küreye göre evirtimi Liouville'e yazdığı, 1847'de yayımlanan mektuplarda açıkladı [@thomson1847].

Zaremba ve Lebesgue, problemin çözümünün olmadığı bölgeler buldular [@zaremba1911; @lebesgue1912]. Bu, soruyu değiştirdi: bir harmonik fonksiyonun kurulmasını, sınır değerlerinin incelenmesinden ayırmak gerekiyordu. Perron'un 1923 tarihli makalesi bunu yapar [@perron1923]. Wiener, her sınırlı bölge için bir çözüm ve bölgenin sınır noktaları için kesin ölçütü verdi [@wiener1924].

## Buradan nereye

Bölüm 5, $\Phi$'nin rolünü üstlenen, ısı denkleminin çekirdeğini bulur. Bölüm 6 dalga denklemini, yine küreler üzerindeki integrallerle çözer. Bölüm 7, $-\Delta$'nın özfonksiyonlarını her sınırlı açık küme üzerinde bulur ve düzenli bir sınır gerekmez. Bölüm 8, $-\Delta u = f$'ye döner ve $u$'yu enerjisi en küçük olan fonksiyon olarak bulur. Bölüm 11, sabit katsayılı her operatör için bir temel çözüm bulur. N11 Eliptik Denklemler, $u$'nun pürüzsüz bir sınıra kadar $C^2$ sınıfından olduğunu ispatlar; bunu @eq:pgn-green-solution formülünde bir varsayım olarak kullanmıştık.

## Başka kitaplar

[@evans2010, Kısım 2.2.4] yarı uzayın ve yuvarın Green fonksiyonlarını aynı yolla türetir. [@john1982, Bölüm 4] Poisson formülünü ve Perron yöntemini birkaç sayfada ele alır. [@gilbargtrudinger2001, Kısım 2.4-2.9] Green fonksiyonlarını, Poisson formülünü, Perron yöntemini ve Wiener ölçütünü ele alır. [@morters2010, Bölüm 3] Dirichlet problemini Brown hareketiyle çözer.

Mathlib'de diskteki Poisson formülü `HarmonicOnNhd.circleAverage_poissonKernel_smul` ve `HarmonicContOnCl.circleAverage_poissonKernel_smul` olarak vardır. Bir kutu üzerindeki diverjans teoremi `MeasureTheory.integral_divergence_of_hasFDerivAt_off_countable` olarak vardır [@mathlib2026]. Newton potansiyeli, $\mathbb{R}^n$'deki bir yuvar için Poisson formülü ve Perron yöntemi Mathlib'de yoktur.
