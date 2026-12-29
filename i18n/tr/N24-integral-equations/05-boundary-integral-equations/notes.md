---
title: Notlar
source: content/N24-integral-equations/05-boundary-integral-equations/notes.md
source_hash: "0357d9ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Carl Friedrich Gauss, potansiyellerin genel teorisini 1840'ta basılan bir makalede kurdu [@gauss1840]. Sonraki adımlar için [@archibald1996] içindeki tarihi izliyoruz. 1870'te Carl Neumann, Dirichlet problemi için bir yöntem duyurdu ve ayrıntıları 1877 tarihli bir kitapta verdi. Eğrinin bir parçasının bir noktadan görüldüğü açıyı aldı. Böylece @lem:layr-gauss içindeki $2\pi$, $\pi$ ve 0 sayılarını ve potansiyelin bir yoğunlukla sıçramasını elde etti. Dışbükey bir eğrinin çift tabakası, sınır değerlerinin bir ortalamasını verir ve Neumann bu adımı yineledi. Buna aritmetik ortalama yöntemi adını verdi. Kitabındaki ispat, dışbükey eğrilerin sınırlı bir sınıfı içindir.

Henri Poincaré 1897 tarihli bir makalede, dışbükey olmayan bölgeler için Neumann serisinin yakınsaklığını inceledi [@poincare1897]. [@ando2020] derlemesine göre, son bölümlerinde bir alanın içerideki ve dışarıdaki enerjilerini karşılaştırır. Bunlar @eq:layr-two-energies içindeki iki integraldir. Bu serinin yakınsaklığı Ivar Fredholm için de bir problemdi. Dirichlet probleminin operatörü kompakttır ve onun 1903 tarihli teorisi denklemin ne zaman bir çözümü olduğuna karar verir [@fredholm1903]. Josip Plemelj'in 1911 tarihli kitabı, potansiyel teorisini yeni araçlarla ele alır [@plemelj1911]. Derleme, $S_0K' = KS_0$ bağıntısının kaynağı olarak bu kitabı gösterir.

Torsten Carleman, doktora tezinde, bir köşesi olan bir bölge için denklemi inceledi. Orada spektrum artık bir özdeğer dizisi değildir [@ando2020]. Johann Radon 1919'da sınırlı dönmeli eğrileri ele aldı [@radon1919]. Lipschitz eğrileri üzerinde $L^2(\Gamma)$'yı kullanmak gerekir ve Gregory Verchota'nın teoremi 1984 tarihlidir [@verchota1984].

$K$'nin özdeğerlerinin Dirichlet probleminin dışında da bir yaşamı vardır. Lars Ahlfors 1952'de, $\frac12$'nin altındaki en büyük özdeğeri, eğriye göre kuazikonform yansımalarla ilişkilendirdi [@ahlfors1952]. Düzlemde pürüzsüz bir eğri için $-\frac12$ dışındaki özdeğerler, örneklerimizdeki gibi, $\pm\lambda$ çiftleri hâlinde gelir. [@ando2020] derlemesi bunu açıklar ve kaynakları verir. Khavinson, Putinar ve Shapiro, Poincaré'nin fikrini çağımızın yöntemleriyle yeniden ele aldı [@khavinson2007].

## Buradan nereye

Gerçek bir $\varphi$ yoğunluğu için $-D\varphi$ fonksiyonu bir Cauchy integralinin gerçek kısmıdır. Bölüm 6, Cauchy integrallerini bir esas değerle inceler ve orada sıçrama bağıntıları Sokhotski ve Plemelj'in formülleridir. Kısım 7.6, birinci türden $S_0\psi = f$ denklemini çözer. Bölüm 12, @alg:layr-dirichlet algoritmasının yakınsaklığını ispatlar, $S_0$'daki logaritmayı ele alır ve eğriye yakın değerleri onarır.

Lipschitz bölgelerinde maksimum normu ile $L^2(\Gamma)$ uzayı farklı davranır. 2021'de Chandler-Wilde ve Spence, $K$'nin $L^2(\Gamma)$'daki kompakt operatörlere uzaklığının en az $\frac12$ olduğu Lipschitz eğrileri buldular [@chandlerwildespence2021]. Demek ki Verchota teoremi denklemin bir çözümü olduğunu söylese de bu eğriler için Radon'unki gibi basit bir teorem yoktur.

## Başka kitaplar

[@kress2014, Bölüm 6] potansiyel teorisi, [@kress2014, Bölüm 7] tekil sınır integral denklemleri üzerinedir. [@kellogg1929], uzaydaki potansiyeller için klasik kitaptır. Bu kitapta Bölüm 6'da potansiyellerin bir yüzeydeki limitleri, Bölüm 11'de integral denklemleri vardır. [@kral1980], sınırı genel olan bölgeler üzerinedir.

Mathlib'de [@mathlib2026], bir kümenin bir komşuluğunda harmonik olan bir fonksiyon `InnerProductSpace.HarmonicOnNhd`'dir. Kompakt bir operatör için `IsCompactOperator.hasEigenvalue_or_mem_resolventSet`, bir $\lambda \ne 0$ sayısının bir özdeğer olduğunu ya da rezolvent kümesinde olduğunu söyler. Mathlib'de iç bölgesiyle birlikte kapalı eğriler, tabaka potansiyelleri ve sıçrama bağıntıları yoktur. Logaritmik kapasite de yoktur.
