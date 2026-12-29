---
title: "Notlar"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/notes.md
source_hash: "de4d3c14"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Erhard Schmidt, Hilbert'in öğrencisiydi. 1907 tarihli bir makalede, simetrik olmak zorunda olmayan çekirdekler için @sec:hske-expansion kısmındaki açılımı buldu ve ilk terimlerinin en iyi yaklaşım olduğunu ispatladı [@schmidt1907]. Carl Eckart ve Gale Young teoremi 1936'da matrisler için yeniden buldu [@eckart1936]. Bu nedenle teorem çoğu zaman yalnızca onların adlarını taşır. Bunu ve sonraki olguları [@stewart1993] içindeki derlemeden alıyoruz. Émile Picard 1909'da Schmidt'in açılımını, Frigyes Riesz'in 1907 tarihli bir teoremiyle [@riesz1907a] birleştirdi ve @sec:hske-picard kısmındaki ölçütü buldu. 1910 tarihli makalesinde tekil değerlerden söz eder, ama simetrik çekirdekler için [@picard1910]. Frank Smithies bu sözcükleri bugünkü anlamıyla 1930'larda kullandı [@smithies1938].

Issai Schur $\sum |\mu_j|^2 \le \sum s_j^2$ eşitsizliğini 1909'da ispatladı [@schur1909]. Hermann Weyl'in notu çarpımları ve toplamları içerir [@weyl1949]. Bir matrisin özdeğerlerinin çarpımları için sınırlar daha önce biliniyordu. Weyl'in adımı, dışbükey bir fonksiyonla çarpımlardan kuvvet toplamlarına geçmekti. [@dymkatsnelson2007] kaynağına göre S.-H. Chang, $\sum s_j^p < \infty$'un $\sum |\mu_j|^p < \infty$'u gerektirdiğini daha önce, daha uzun bir ispatla ve eşitsizlik olmadan ispatlamıştı. Bu, Weyl'i eşitsizliği aramaya yöneltti. George Pólya bir yıl sonra dışbükey fonksiyonlu adım üzerine bir açıklama ekledi [@polya1950]. Einar Hille ve Jacob Tamarkin, bir çekirdeğin özdeğerlerinin çekirdeğin pürüzsüzlüğüne nasıl bağlı olduğunu daha önce incelemişti [@hilletamarkin1931].

Oskar Perron 1907'de, pozitif elemanlı bir matrisin, öteki her özdeğerin modülünden büyük olan pozitif bir özdeğeri olduğunu ispatladı [@perron1907]. Robert Jentzsch bunu 1912'de integral denklemlerine taşıdı [@jentzsch1912], Georg Frobenius ise aynı yıl sıfırları olan matrisleri ele aldı [@frobenius1912]. Mark Krein ve Mark Rutman 1948'de pozitif fonksiyonların yerine bir Banach uzayındaki bir koniyi koydu [@kreinrutman1948].

Jacques Hadamard, çözümü var olan, tek olan ve veriye sürekli olarak bağlı olan problemler istedi [@hadamard1902; @hadamard1923]. @thm:hske-picard gereğince, sonsuz ranklı kompakt bir operatörle birinci tür bir denklem hiçbir zaman üç özelliğin üçünü birden taşımaz. Andrei Tikhonov, @sec:hske-tikhonov kısmındaki yöntemi integral denklemleri için 1963'te önerdi [@tikhonov1963].

## Buradan nereye

Bölüm 4, @lem:hske-approximation-numbers aracıyla, Abel operatörünün tekil değerlerinin büyüklüğünü bulur. Bunlar yalnızca $\frac1n$'nin küçük üslü bir kuvveti gibi azalır, dolayısıyla Abel denklemi hatalara, @sec:hske-picard kısmındaki pürüzsüz çekirdekli denklemlerden daha az tepki verir. Bölüm 12 kuadratür kurallarının hatasını inceler. Orada pürüzsüz bir çekirdek, @sec:hske-smooth ve @sec:hske-analytic kısımlarındakiyle aynı nedenle, hızlı yakınsama verir.

@sec:hske-picard ve @sec:hske-tikhonov kısımlarının teorisi, planlanan Ters Problemler cildinde başka yöntemlerle ve $\alpha$'yı veriden seçen kurallarla sürer. $\sum s_n^p$ toplamları N12'nin Schatten sınıflarına götürür. Bu bağlantıyı bu bölümün bağlantı kısmı kurar.

## Başka kitaplar

[@kress2014, Bölüm 15 ve 16] birinci tür denklemleri ve Tikhonov yöntemini, birçok başka yöntemle birlikte içerir. [@engl1996, Bölüm 2 ve 5] Hilbert uzaylarındaki denklemleri ve @sec:hske-tikhonov kısmındaki hızları daha ayrıntılı işler. [@gohbergkrein1969, Bölüm 2] ve [@simon2005, Bölüm 1] kompakt operatörlerin tekil değerlerini ve @sec:hske-weyl kısmındakiler gibi eşitsizlikleri inceler. [@hansen1990], matrisler için Picard ölçütü üzerine kısa bir makaledir.

Mathlib'de [@mathlib2026] kompakt bir operatör `IsCompactOperator`, eşlenik `ContinuousLinearMap.adjoint`'tir ve `exists_hilbertBasis` bir tam ortonormal sistem verir. `ContinuousLinearMap.orthogonalComplement_iSup_eigenspaces_eq_bot` gereğince kompakt öz-eşlenik bir operatörün özuzayları yoğun bir alt uzay gerer. Tekil değerler, sonlu boyutlu uzaylar arasındaki doğrusal dönüşümler için ve 0'dan başlayan sayılarla numaralanmış olarak, `LinearMap.singularValues`'tur. Mathlib'de kompakt bir operatörün Schmidt açılımı, Hilbert-Schmidt operatörleri ve yaklaşım sayıları yoktur. Weyl'in eşitsizliği, Picard ölçütü ve Jentzsch teoremi de yoktur. Matrisler için ilkel matrislerin bir tanımı, `Matrix.IsPrimitive`, vardır, ama Perron teoremi yoktur.
