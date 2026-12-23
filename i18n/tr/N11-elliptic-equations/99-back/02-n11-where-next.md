---
title: "Sonraki adım"
source: content/N11-elliptic-equations/99-back/02-n11-where-next.md
source_hash: "7d93ffe5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık katsayıları yalnızca sınırlı olan bir eliptik denklemi çözebilir, çözümün ne kadar pürüzsüz olduğunu ve sabitlerin neye bağlı olduğunu söyleyebilirsiniz. $L^2$'de, $L^p$'de ve Hölder uzaylarında kestirimleri, maksimum ilkesinin birkaç biçimini ve katsayılar üzerinde, sınırları dışında hiçbir koşul gerektirmeyen iki teoremi biliyorsunuz. Bir kestirimi doğrusal olmayan bir denklem için bir varlık teoremine çevirebilirsiniz. Teorinin nerede durduğunu da biliyorsunuz: köşelerde, sınır üslerinde, dışbükey olmayan bölgelerde ve sistemlerde. Bu beceriler birkaç yol açar.

## N17 Varyasyonlar Hesabı

Kısım 3.7 bir zayıf çözümü bir enerjinin minimumu olarak buldu, Kısım 9.6 da $\operatorname{div} F'(\nabla u) = 0$'ın bir çözümünün pürüzsüz olduğunu ispatladı. N17 genel integraller için bu ikisini birleştirir. En küçük yapan fonksiyonların var olduğunu ispatlar ve dönüm noktası Hilbert'in 19. probleminin çözümüdür: düzenli dışbükey integralleri en küçük yapan fonksiyonlar pürüzsüzdür. Kısım 10.7'nin tam doğrusal olmayan denklemlerine bir anlam veren viskozite çözümlerini de tanımlar. C8 Klasik Mekanik de gerekir.

## N22 Evrim Denklemleri

Bir zaman türevi ekleyin; $Lu = f$ denklemi, aynı $L$ operatörleriyle, $u_t + Lu = f$ olur. N22 böyle denklemlerin teorisini operatör yarıgruplarıyla kurar ve Bölüm 9 ve 10'un teoremlerinin parabolik biçimleri vardır. Dönüm noktası Leray teoremidir: $\mathbb{R}^3$'teki Navier-Stokes denklemlerinin, sonlu enerjili her başlangıç hızı için global bir zayıf çözümü vardır. N13 de gerekir.

## N13 Harmonik Analiz

Bölüm 7 tekil integrallerin tek bir ailesini, Newton potansiyelinin ikinci türevlerini inceledi. N13 bunların hepsini, sınırlı ortalama salınımlı fonksiyonlar uzayıyla ve tam hâlleriyle interpolasyon teoremleriyle ele alır. Dönüm noktası, böyle operatörlerin $1 < p < \infty$ için $L^p(\mathbb{R}^n)$ üzerinde sınırlı olduğunu söyleyen Calderón ve Zygmund teoremidir. N13 için yalnızca N8 gerekir, dolayısıyla onu şimdi okuyabilirsiniz.

## N12 Spektral Teori

Bölüm 8'in özdeğerleri sınırlı bölgelerdeki operatörlere aittir. $\mathbb{R}^n$ üzerinde $-\Delta + V$ operatörünün aynı anda hem özdeğerleri hem de spektrumunun sürekli bir parçası olabilir. N12'nin dönüm noktası, üniter gruplar üzerine Stone teoremiyle birlikte, sınırsız özeşlenik operatörler için spektral teoremdir. Yalnızca N8 gerekir.

## N20 Geometrik Ölçü Teorisi

Kısım 2.8 Sobolev eşitsizliğinden bir izoperimetrik eşitsizlik ispatladı, Bölüm 11 ise grafik olan minimal yüzeyler buldu. N20, çevresi en küçük olan kümeleri ve grafik olmayan yüzeyleri inceler. Kısım 12.7'nin düzeni, yani ölçeklenmiş bir enerjinin küçük olduğu yerde bir kestirim ve geri kalanın büyüklüğü için bir sınır, onun dönüm noktasında geri gelir. Orada, $\mathbb{R}^n$'de çevreyi en küçük yapan bir kümenin sınırı, boyutu en çok $n - 8$ olan kapalı bir kümenin dışında pürüzsüzdür. N7 ve G4 Manifoldlar gerekir.

## C10 Sayısal KDD

Kısım 3.9 ve 4.8 doğrusal sonlu elemanların yakınsama mertebesini buldu. C10 her dereceden elemanları ve koersif olmayan problemleri ele alır. Dönüm noktası, inf-sup koşulu altında Galerkin yönteminin hatası için, derecesi $k$ olan elemanlarda $h^k$ hızıyla, bir sınırdır. C3 Sayısal Doğrusal Cebir de gerekir.

## C18 Sürekli Ortamlar Mekaniği ve Alanlar

Kısım 12.3'ün kenarı ankastre cismi, doğrusal elastisitenin ilk problemidir. C18 katıların ve akışkanların denklemlerini denge yasalarından türetir ve onlar için varlık teoremleri ispatlar. C8 de gerekir.

## G15 Karmaşık Geometri

Kompakt bir manifold üzerinde Bölüm 4 ve 6'nın kestirimleri haritalarda geçerlidir ve birimin bir ayrışımı onları birleştirir. Bunlar her kohomoloji sınıfında bir harmonik form verir; bu, Hodge teorisinin başlangıcıdır. G15'in dönüm noktası Kodaira'nın gömme teoremidir: pozitif bir doğru demeti olan kompakt bir karmaşık manifold bir projektif uzaya gömülür. G6 Riemann Yüzeyleri ve G11 Karakteristik Sınıflar da gerekir.

## P4 Stokastik Süreçler

Kısım 10.8'in rastgele yürüyüşünün sürekli zamanda bir limiti, üreteci $-L$ olan bir difüzyon vardır. Bölüm 10'un Harnack eşitsizliği ilk kez onunla, bir yolun bir kümeye çarpma olasılığı için bir sınır olarak ispatlandı. P4 Brown hareketini, P6 Stokastik Kalkülüs ise stokastik diferansiyel denklemleri çözen difüzyonları kurar.

## N32 Doğrusal Olmayan Eliptik ve Parabolik Düzenlilik

Kısım 10.7, $F(D^2 u) = 0$'ın çözümlerinin gradyanı için bir kestirimde durur. N32 oradan devam eden bir araştırma cildidir. Tam doğrusal olmayan ve yerel olmayan denklemleri ele alır. Dönüm noktası Evans ve Krylov teoremidir: içbükey bir $F$ için çözümler $C^{2,\gamma}$ sınıfındandır. N13 ve N17 gerekir.

## Başka kitaplar

Beş kitap, her biri kendi sırası ve beğenisiyle, bu kitabın konularından birçoğunu kapsar.

- L. C. Evans, *Partial Differential Equations*, Bölüm 5 ve 6'sında Sobolev uzaylarını, zayıf çözümleri ve $L^2$'de düzenliliği ele alır, sonra evrim denklemlerine ve varyasyonlar hesabına geçer.
- D. Gilbarg ve N. S. Trudinger, *Elliptic Partial Differential Equations of Second Order*, standart başvuru kitabıdır. İkinci mertebeden denklemler üzerine hemen hemen her şeyi bütün ayrıntılarıyla içerir.
- Q. Han ve F. Lin, *Elliptic Partial Differential Equations*, kısadır ve doğrudan bizim Bölüm 5, 6, 9 ve 10'umuzun kestirimlerine gider.
- M. Giaquinta, *Multiple Integrals in the Calculus of Variations and Nonlinear Elliptic Systems*, kısmi düzenlilik ve ters Hölder eşitsizlikleriyle, sistemler için başvurulacak kitaptır.
- L. A. Caffarelli ve X. Cabré, *Fully Nonlinear Elliptic Equations*, Bölüm 10'u $D^2 u$'ya doğrusal olmayan biçimde bağlı denklemlere doğru sürdürür.

Kendi notlarınızı, aklınızda tek bir soruyla yeniden okuyun. Her teorem için: sabit neye bağlıdır? Liste yalnızca boyutu ve eliptiklik sabitlerini içeriyorsa teorem doğrusal olmayan bir denkleme hizmet edebilir. Liste katsayıların pürüzsüzlüğünü içeriyorsa teorem ancak başka bir teorem bu pürüzsüzlüğü ispatladıktan sonra hizmet edebilir. Bu kitabın teoremlerini bu sıraya koyabilen bir okur onu anlamıştır.
