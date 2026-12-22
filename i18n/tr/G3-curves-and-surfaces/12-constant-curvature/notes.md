---
title: Notlar
source: content/G3-curves-and-surfaces/12-constant-curvature/notes.md
source_hash: "1f79f65f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Minding 1839'da iki yüzeyin ne zaman birbirinin üzerine bükülebileceğini sordu ve aynı sabit eğriliğe sahip iki yüzeyin her zaman bükülebileceğini gösterdi [@minding1839]. Sabit negatif eğrilikli dönel yüzeylerden verdiği örnekler arasında traktrisin yüzeyi vardır. Bu yüzey, bu bölümün psödoküresidir (@exr:ccs-minding-source). Minding ayrıca bir kürenin bükülüp bükülemeyeceğini de sordu. Liebmann bunu 1899'da @sec:ccs-liebmann kısmındaki teoremle yanıtladı [@liebmann1899] (@exr:ccs-liebmann-source).

Beltrami 1868'de Lobaçevski'nin düzlem geometrisinin, doğruların yerine jeodezikler alınarak, sabit negatif eğrilikli yüzeylerde geçerli olduğunu gösterdi [@beltrami1868]. Metriği jeodezikleri kiriş olan bir diskte yazdı, Lobaçevski'nin paralellik açısını buldu ve bir üçgenin alanının $R^2(\pi - \alpha - \beta - \gamma)$ olduğunu buldu (@exr:ccs-beltrami-source). Psödokürenin bu geometrinin yalnızca bir parçasını taşıdığını gördü. Bu, paralellik aksiyomunun geçersiz, öbür aksiyomların geçerli olduğu ilk modeli verdi. @sec:ccs-hyperbolic-plane kısmındaki yarı düzlem modeli, onun diskinin bir koordinat değişikliğidir.

Hilbert 1901'de uzayda, tekil nokta içermeyen, sabit negatif eğrilikli analitik bir yüzeyin bulunmadığını ispatladı [@hilbert1901]. @sec:ccs-hilbert kısmındaki gibi asimptotik eğrilerin ağını ve bu ağın dörtgenlerinin alanı için bir sınırı kullandı. Aynı makalede, $k_1$ ve $k_2$ üzerine bir lemma ile Liebmann teoreminin ispatını verdi (@exr:ccs-hilbert-source). Chebyshev 1878'de, giysi kesimi için, karşılıklı kenarları aynı uzunlukta olan ağları incelemişti [@chebyshev1878]. Sabit ortalama eğrilikli yüzeyler üzerindeki teoremle ilgili karşıt bir soru vardır. Alexandrov 1962'de, sabit ortalama eğrilikli kompakt gömülü bir yüzeyin küre olduğunu ispatladı [@alexandrov1962]. Wente de 1986'da sabit ortalama eğrilikli, daldırılmış bir simit buldu [@wente1986]. Dolayısıyla @thm:ccs-constant-mean teoremindeki $K > 0$ hipotezi, daldırılmış yüzeyler için bırakılamaz.

Efimov 1964'te Hilbert teoremini $K \le -\delta < 0$ olan tam yüzeylere genişletti [@efimov1964]. Nash 1954'te [@nash1954] ve Kuiper 1955'te [@kuiper1955], $C^1$ sınıfından dönüşümlerde durumun değiştiğini gösterdi. Borrelli, Jabrane, Lazarus ve Thibert 2012'de $C^1$ sınıfından düz bir simit çizdi [@borrelli2012] (@exr:ccs-flat-torus-source). Bobenko, Hoffmann ve Sageman-Furnas 2025'te kompakt Bonnet çiftleri kurdu [@bobenko2025].

## Buradan nereye

Riemann geometrisi cildi, bu bölümün yalnızca ifade ettiği Hopf-Rinow teoremini ve Hadamard-Cartan teoremini ispatlar ve sabit eğrilikli uzayları bütün boyutlarda ele alır. Hiperbolik düzlem, karmaşık analizde izometrileri Möbius dönüşümleri olan üst yarı düzlem olarak, Riemann yüzeyleri incelemesinde ise çoğu kompakt yüzeyin $K = -1$ olan bir metrik taşıdığı yer olarak geri döner. Sine-Gordon denklemi, integrallenebilir bir denklemin klasik bir örneğidir. @fig:ccs-sine-gordon içindeki resimdeki Kuen yüzeyinin çözümü gibi birkaç kink'li çözümleri, Bäcklund ve Bianchi dönüşümleriyle birbirinden elde edilir ve geometrik yanları olarak aynı $K = -1$ yüzeylerine sahiptir. Nash ve Kuiper'in olukları, çok sayıda çözümü olan diferansiyel bağıntılar için bir yöntem olan dışbükey integrasyonun ilk örneğidir.

## Başka kitaplar

[@docarmo2016, Kısım 4-6, 5-2 ve 5-11], Minding teoremini, Liebmann teoremini ve Hilbert teoremini, bu bölümün yalnızca ifade ettiği @lem:ccs-global-net lemmasındaki global asimptotik ağla birlikte ispatlar. [@docarmo2016, Kısım 5-3 ve 5-6], Hopf-Rinow ve Hadamard teoremlerini ispatlar. [@pressley2010, Bölüm 11], psödoküreyi ve hiperbolik düzlemi, jeodezikleri ve izometrileriyle birlikte, birçok örnekle ele alır. Mathlib'de üst yarı düzlem `UpperHalfPlane` olarak vardır; hiperbolik uzaklığı ve $SL(2, \mathbb{R})$'nin izometrilerle etkisi de oradadır [@mathlib2026]. Mathlib'de $\mathbb{R}^3$ içinde eğriliği olan yüzeyler yoktur.
