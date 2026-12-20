---
title: Notlar
source: content/A1-linear-algebra/12-symmetric/notes.md
source_hash: "afdd6c7b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Simetrik matrisler matematiğe gezegenlerin hareketi yoluyla girdi. 1770'lerde Joseph-Louis Lagrange ve Pierre-Simon Laplace, yörüngelerin yavaş değişimlerini, yani seküler pertürbasyonları, katsayıları simetrik bir dizilim oluşturan doğrusal diferansiyel denklem sistemleriyle inceledi. Çözümler bir polinom denkleminin köklerine, yani bizim karakteristik polinomumuza bağlıdır. Bir kök karmaşık olsaydı bir yörünge sınırsız büyüyebilirdi. Bu yüzden köklerin gerçek olması, güneş sisteminin kararlılığıyla ilgili bir soruydu. Laplace gezegenler için bir akıl yürütme verdi. Lagrange da aynı denklemle mekanik bir sistemin küçük salınımlarında karşılaştı. İkisinin de genel bir simetrik dizilim için ispatı yoktu [@hawkins1975].

Augustin-Louis Cauchy ilk genel ispatı 1829'da, herhangi sayıda değişkenli bir kuadratik form için verdi. Formun birim küre üzerindeki uç değerlerini Lagrange çarpanlarıyla buldu. Bu, @thm:rayleigh içindeki fikirdir. Bu değerler için yazılan denklemin yalnızca gerçek kökleri olduğunu gösterdi. Ayrıca esas eksenlerin birbirine dik olduğunu ispatladı ve ispatta determinantları ve minörlerini kullandı. Thomas Hawkins bu çalışmayı ve onun sonradan bir matrisler teorisine dönüşmesini anlatır [@hawkins1975]. Daha önce Leonhard Euler ve Lagrange, dönen katı bir cismin esas eksenlerini bulmuştu. Bunlar, cismin etrafında düzgün biçimde dönebildiği birbirine dik üç eksendir. Bu eksenler, simetrik bir $3 \times 3$ matrisin, yani eylemsizlik matrisinin özvektörleridir.

1852'de James Joseph Sylvester eylemsizlik yasasını ispatladı [@sylvester1852]. Birçok değişken değiştirme, bir kuadratik formu işaretli karelerin toplamına çevirir. Yasa, bunların hepsinin aynı sayıda pozitif kare ve aynı sayıda negatif kare verdiğini söyler. $A = Q\Lambda Q^{\mathsf T}$ ve $A = LDL^{\mathsf T}$ ikisi de böyle değişken değiştirmeleridir. Dolayısıyla yasa, yok etme satır değiştirme gerektirmediğinde bir simetrik matrisin pivotlarında neden özdeğerleriyle aynı sayıda pozitif ve aynı sayıda negatif sayı bulunduğunu açıklar.

Carl Gustav Jacobi, gezegenlerin seküler pertürbasyonlarını elle hesaplamak için dönme yöntemini 1846'da yayımladı [@jacobi1846]. Teori varlık sorularına yöneldiğinde yöntem unutuldu ve yaklaşık bir yüzyıl sonra, basit ve kararlı yöntemlere ihtiyaç duyan ilk elektronik bilgisayarlarla geri geldi. Fransız subay ve jeodezi uzmanı André-Louis Cholesky, ayrışımını 1910 dolayında haritacılığın en küçük kareler problemleri için buldu. 1918'de Birinci Dünya Savaşı'nda öldü ve bir subay arkadaşı olan Ernest Benoit yöntemi 1924'te yayımladı [@benoit1924]. Spektral teorem adı, yirminci yüzyılın ilk yıllarında bir integral denkleminin spektrumundan söz eden David Hilbert'ten gelir. Daha sonra atomların spektral çizgilerinin, kuantum mekaniğindeki simetrik operatörlerin özdeğerleri olduğu anlaşıldı.

## Buradan nereye

Bölüm 13, spektral teoremi kare olsun ya da olmasın herhangi bir $A$ matrisinin $A^{\mathsf T}A$ ve $AA^{\mathsf T}$ simetrik matrislerine uygular. Bunların özdeğerleri @exr:sym-ata gereğince en az 0'dır ve karekökleri $A$'nın tekil değerleridir. Sonuç olan tekil değer ayrışımı, iki ortogonal matrisli $A = U\Sigma V^{\mathsf T}$ ayrışımıdır. Bölüm 14, spektral teoremi bir veri tablosunun kovaryans matrisine uygular: özvektörleri temel bileşenlerdir, yani verinin en çok yayıldığı birbirine dik yönlerdir.

Çok değişkenli analizde, bir kritik noktadaki ikinci türevler matrisi simetriktir. @exr:sym-hessian içindeki gibi, bu matrisin tanımlılığı minimum, maksimum ve eyer arasında karar verir. Optimizasyonda, ikinci türevler matrisi her yerde pozitif tanımlı olan bir fonksiyonun en çok bir minimumu vardır. En büyük özdeğerin en küçüğüne oranı büyük olduğunda @fig:energy-bowl ile gösterilen en dik iniş yavaşlar. Bölüm 13 bu oranı koşul sayısı olarak ölçer. A2 cildinin son bölümü, büyük simetrik matrislerin özdeğerlerini hesaplayan QR algoritmasını ve Lanczos yöntemini işler. Fizikte $\mathbf{x}^{\mathsf T}A\mathbf{x}$ enerjisi bir yay sisteminin enerjisidir ve özvektörler onun normal titreşim kipleridir.

## Başka kitaplar

[@axler2024, Bölüm 7], gerçek ve karmaşık iç çarpım uzayları üzerindeki operatörler için spektral teoremi ispatlar, pozitif operatörleri ve karekökleri işler. [@strang2023, Bölüm 6], pozitif tanımlı matrisler için beş testi birçok örnekle ve enerji kâsesinin resimleriyle verir. [@hornjohnson2013, Bölüm 4 ve 7], @exr:sym-courant-fischer içindeki Courant-Fischer teoremi dahil özdeğerlerin varyasyonel karakterizasyonlarını ve pozitif tanımlı matrisler üzerine uzun bir bölümü içerir. [@trefethenbau1997, Ders 24 ile 31 arası], bilgisayarların simetrik matrislerin özdeğerlerini nasıl bulduğunu açıklar. [@golubvanloan2013, Bölüm 8] ise Jacobi yöntemini ve onun modern biçimlerini işler.
