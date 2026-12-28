---
title: Bu kitap nasıl kullanılır
source: content/G4-manifolds/00-front/01-g4-how-to-use.md
source_hash: "59ee69cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dünya'nın yüzeyi yuvarlaktır ama bir atlasın her sayfası düz bir haritadır. İki sayfanın üst üste bindiği yerde bir kural, bir sayfanın koordinatlarını öbür sayfanın koordinatlarına çevirir. Manifold, böyle bir atlası olan uzaydır. Her noktanın yakınında $\mathbb{R}^n$ içindeki bir açık küme gibi görünür ve her haritada analiz işler. N2 Çok Değişkenli Analiz, $\mathbb{R}^n$ içindeki açık kümeler üzerinde analiz yaptı. G1 Topoloji ise koordinatsız uzayları inceledi. Bu kitap ikisini birleştirir. Bir manifold üzerinde teğet vektörleri, vektör alanlarını, akışları ve diferansiyel formları tanımlar ve bunların haritaya bağlı olmadığını gösterir. Kitap, bir manifold üzerinde Stokes teoremi, de Rham kohomolojisi, Frobenius teoremi ve Lie gruplarına ilişkin ilk bilgilerle sona erer. Dört uzay her bölümde yeniden karşımıza çıkar: $S^2$ küresi, $T^2$ simidi, $\mathbb{R}P^2$ gerçek projektif düzlemi ve $SO(3)$ dönme grubu. @fig:g4-chapter-graph içindeki resim on iki bölümü ve bölümlerin birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:g4-chapter-graph {fig=g4-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla ve kesimlere göre renklendirilmiş olarak. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi doğrudan kullandığını söyler. Üst sıra haritalardan teğet uzaylara ve rank teoremine gider, orta sıra Sard teoremini, demetleri ve tensörleri ekler. Alt sıra formlardan Stokes teoremine, de Rham kohomolojisine ve Frobenius teoremine uzanır.
:::

## Neden okumalı

Modern matematiğin ve fiziğin uzaylarının çoğu manifolddur. Bir katı cismin konumları $SO(3)$ grubunu, bir çift sarkacın konumları da bir simidi oluşturur. Mekanik bir sistemin durumları, konum uzayının kotanjant demetini oluşturur. Genel görelilikte uzay ve zaman 4 boyutlu bir manifold oluşturur ve parçacık fiziğinin ayar teorileri Lie gruplarının ve demetlerin üzerine kurulur. Robotikte bir kolun duruşları bir manifold oluşturur ve bir yol planlayıcı onun haritalarında çalışır. İstatistikte ve makine öğrenmesinde veri çoğu zaman büyük boyutlu bir uzayda, küçük boyutlu bir manifoldun yakınında yer alır. Matematikte bu kitap, G8 Riemann Geometrisi, G9 Diferansiyel Topoloji, G12 Lie Grupları ve mekanik ile fizik ciltlerinin temelidir.

N2, küp zincirleri ve uzaydaki yüzeyler için Stokes teoremini ispatladı ve Poincaré lemmasını ifade etti. G1, topolojik manifoldları ve birimin ayrışımlarını tanımladı. Bu kitap, sınırı olan her kompakt yönlendirilmiş manifold için Stokes teoremini ispatlar (Bölüm 9) ve Poincaré lemmasını bir homotopi operatörüyle ispatlar (Bölüm 10). Ayrıca Sard ve Whitney teoremlerini (Bölüm 4) ve Frobenius teoremini (Bölüm 11) ispatlar. Kürelerin ve simitlerin de Rham kohomolojisini hesaplar ve bunun bir difeomorfizma altında değişmediğini gösterir (Bölüm 10).

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir atlastan pürüzsüz bir manifold kurmak ve $S^n$, $T^n$, $\mathbb{R}P^n$, Grassmann manifoldlarının, $SO(3)$ grubunun ve kapalı yuvarın, sınırı olan ya da olmayan birer manifold olduğunu göstermek;
- haritalarda teğet uzayları ve diferansiyelleri hesaplamak, eğrilerin hız vektörleri, türetmeler ve koordinatlar arasında geçiş yapmak;
- $O(n)$ ya da $SO(3)$ gibi bir seviye kümesinin bir altmanifold olduğunu göstermek için rank teoremini ve regüler değerleri kullanmak, bir gömmeyi birebir daldırmadan ayırt etmek;
- yerel nesneleri birimin ayrışımlarıyla yapıştırmak, Sard teoremini ispatlamak ve $n$ boyutlu kompakt bir manifoldu $\mathbb{R}^{2n+1}$ içine gömmek;
- bir vektör alanının akışını bulmak, Lie parantezlerini ve Lie türevlerini hesaplamak ve bunlarla iki akışın değişmeli olup olmadığını test etmek;
- vektör demetleriyle, teğet ve normal demetlerle ve Riemann metrikleriyle çalışmak;
- manifoldlar üzerinde diferansiyel formlarla hesap yapmak: kama çarpımı, geri çekme, dış türev, iç çarpım ve Cartan formülü;
- bir manifoldun yönlendirilebilir olup olmadığına karar vermek, yönlendirilmiş bir manifold üzerinde bir formun integralini almak, Stokes teoremini ispatlamak ve kullanmak;
- kürelerin, simitlerin ve $\mathbb{R}P^n$ uzaylarının de Rham kohomolojisini hesaplamak ve bir dönüşümün derecesini kullanmak;
- Frobenius teoremiyle, bir düzlem alanının integral manifoldlarının olup olmadığına karar vermek;
- bir matris grubunun Lie cebirini ve üstel dönüşümünü hesaplamak ve $SU(2)$ grubunun $SO(3)$ grubunun iki katlı örtüsü olduğunu ispatlamak.

## Bu kitap kimin için

Kitap, G1 Topoloji, A2 İleri Doğrusal Cebir ve N2 Çok Değişkenli Analiz kitaplarını bitirmiş üniversite üçüncü sınıf öğrencileri içindir. Modern geometrinin ve fiziğin dilini öğrenmek isteyen, kendi kendine çalışan yetişkinler için de yazılmıştır. Kitabı bir arkadaş grubuyla birlikte okuyabilirsiniz: her kısmın resimleri ve hesapları paylaşmak ve birlikte kontrol etmek için uygundur.

G1'den uzayları, dönüşümleri, bölüm uzaylarını, bağlantılılığı, kompaktlığı, sayılabilirliği ve birimin ayrışımlarını anlatan Bölüm 1-7 gerekir. Metriklenebilirlik ve parakompakt uzaylar üzerine Kısım 10.1, 10.2 ve 10.4 ile üstel yasa üzerine Kısım 12.4 de gerekir. A2'den bölüm uzayları ve dualite (Bölüm 2 ve 3), çift doğrusal formlar (Bölüm 10), tensör çarpımları (Bölüm 11) ve dış cebir (Bölüm 12) gerekir. N2'den tam türev (Bölüm 4), ters ve kapalı fonksiyon teoremleri (Bölüm 8) ve değişken değiştirme (Bölüm 11) gerekir. Ayrıca eğrisel integraller ve Green teoremi (Bölüm 12 ve 13), Stokes ve Gauss teoremleri (Bölüm 15) ve formlara ilk bakış (Bölüm 16) gerekir. Bu kitap bu konuları yeniden öğretmez. Her bölüm, kullandığı sonuçları bir kaynak göstererek hatırlatan kısa bir paragrafla başlar ve sonra devam eder.

G3 Eğriler ve Yüzeyler gerekli değildir. Onu okuduysanız, bazı bölümlerin sonundaki “Bağlantı” adlı kısımlar sizin içindir. Bu kısımlar, G3'ün yüzeylerinin, birinci temel formunun ve Gauss-Bonnet teoreminin bu kitaba nasıl oturduğunu gösterir. Bu kısımları atlayabilirsiniz.

Önce @sec:g4-are-you-ready kısmındaki testi çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten G1, A2 ya da N2 kısmının adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her yeni fikir, dört test uzayından birinde, bir resimle verilen bir örnekle başlar ve tanım ancak ondan sonra gelir. Sonra tam ispatlı teoremler ve daha fazla örnek gelir. Uzun bir ispat, numaralı adımlardan oluşan bir planla başlar. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Teoremin bozulduğu örnekler. Her teoremle birlikte, her varsayımın neden gerekli olduğunu gösteren bir örnek gelir. Bunlar arasında iki orijinli doğru, sekiz şekli, simit üzerindeki yoğun doğru, Möbius şeridi ve delinmiş düzlemdeki açı formu vardır.
6. Algoritmalar. Her bölümde, Go dilinde bir program içeren bir kısım vardır. Programlar, kitabın kaynağındaki `examples/G4` klasöründedir ve onları kontrol eden testlerle birliktedir. Programlar bir atlasın geçiş dönüşümlerini kontrol eder, bir dönüşümün rankını bulur, bir vektör alanının akışını izler ve Lie parantezlerini hesaplar. Ayrıca kama çarpımlarını ve dış türevleri hesaplar, formların $S^2$ ve $T^2$ üzerinde integralini alır, Betti sayılarını bulur ve bir matrisin üstelini hesaplar.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
8. Notlar, özet ve alıştırmalar. Notlar fikirlerin tarihini, sonraki matematikte nereye vardıklarını ve başka kitapları anlatır.
9. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmın birlikte kullanımı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean kütüphanesi Mathlib'de pürüzsüz manifoldlar, teğet uzaylar, Lie grupları ve bir vektör uzayının açık kümeleri üzerinde dış türev vardır, bu yüzden bu kitabın birçok tanımının biçimsel bir sürümü vardır. Her bölümde, bir ispatın her adımını kontrol eden bir bilgisayar programı olan Lean'de bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir.

## Nasıl okunmalı

Resmi çizin. Bir manifoldun kendine ait bir resmi yoktur ama dört test uzayının her birinin vardır. $S^2$ uzaydaki küredir, $T^2$ karşılıklı kenarları yapıştırılmış bir karedir ve $\mathbb{R}P^2$ kenarındaki karşılıklı noktaları yapıştırılmış bir disktir. $SO(3)$, kenarındaki karşılıklı noktaları yapıştırılmış, yarıçapı $\pi$ olan bir yuvardır. Bir tanım soyut olduğunda, önce onu bu dört uzayda test edin. Sonra teoremin niceliğini iki haritada hesaplayın ve iki cevabın uyuştuğunu kontrol edin.

Bu kitaptaki birçok hesap koordinatlarla yapılır ve işaret ya da indis hatası yapmak kolaydır. Her sonucu küre üzerinde kontrol edin: orada iki stereografik harita her formülü iki kez verir. Kitabın Go programları cebiri kontrol edebilir ama ilk örnekleri elle yapın.

## Gösterim

Bir manifold, $n$ boyutlu $M$ ya da $N$'dir ve bir harita, $(x^1, \dots, x^n)$ koordinatlarıyla $(U, \varphi)$ çiftidir. Koordinatların indisleri üsttedir ve kovektörlerin indisleri alttadır. İlk beş bölüm toplam kuralını kullanmaz. Kapalı üst yarı uzay $\mathbb{H}^n$'dir.

Yeni semboller şunlardır. Bölüm 2, $M$ üzerindeki pürüzsüz fonksiyonlar için $C^\infty(M)$, $p$ noktasındaki teğet uzay için $T_pM$, bir $F$ dönüşümünün $p$ noktasındaki diferansiyeli için $dF_p$ ve koordinat teğet vektörleri için $\partial/\partial x^i|_p$ yazar. Ayrıca teğet demet için $TM$, kotanjant uzay ve kotanjant demet için $T^*_pM$ ve $T^*M$, koordinat kovektörleri için $dx^i|_p$ yazar. Bölüm 5 vektör alanları için $\mathfrak{X}(M)$, bir akış için $\theta_t$ ve Lie parantezi için $[X, Y]$ yazar. Bölüm 7 bir Riemann metriği için $g$ ve Lie türevi için $\mathcal{L}_X$ yazar. Bölüm 8 $k$-formlar için $\Omega^k(M)$, geri çekme için $F^*$ ve iç çarpım için $\iota_X$ yazar. Bölüm 9 bir metriğin hacim formu için $dV_g$ ve bir yüzey üzerinde $dA$ yazar. Bölüm 10 de Rham kohomolojisi için $H^k_{\mathrm{dR}}(M)$, Betti sayıları için $b_k(M)$ ve bir dönüşümün derecesi için $\deg F$ yazar. Bölüm 12, birim elemanı $e$ olan bir Lie grubu için $G$, onun Lie cebiri için $\mathfrak{g}$ ve üstel dönüşümü için $\exp$ yazar. G3, $\exp_p$ ve $N$ sembollerini başka anlamlarla kullanır ve bağlam bunları birbirinden ayırır. “N2, Kısım 8.3” gibi bir gönderme, N2'nin bir kısmını gösterir.

## Dört kesim

Kesim I, yani Bölüm 1-4, nesneleri kurar. Bölüm 1 pürüzsüz manifoldları atlaslarıyla tanımlar, Bölüm 2 pürüzsüz dönüşümleri, teğet vektörleri ve diferansiyelleri tanımlar. Bölüm 3 rank teoremini ispatlar ve batırmaları, daldırmaları, gömmeleri ve altmanifoldları inceler. Bölüm 4 tümsek fonksiyonlarını ve birimin ayrışımlarını kurar, Sard ve Whitney teoremlerini ispatlar. Kesim II, yani Bölüm 5-7, bir manifold üzerine alanlar koyar. Bölüm 5 vektör alanlarını, akışlarını ve Lie parantezini inceler. Bölüm 6 vektör demetlerini, Bölüm 7 tensör alanlarını, Riemann metriklerini ve Lie türevini inceler. Kesim III, yani Bölüm 8-10, integral alır. Bölüm 8 bir manifold üzerinde diferansiyel formları ve dış türevi tanımlar. Bölüm 9 yönlendirmeyi tanımlar, formların integralini alır ve Stokes teoremini ispatlar. Bölüm 10 de Rham kohomolojisini kurar ve küreler, simitler ve projektif uzaylar için hesaplar. Kesim IV, yani Bölüm 11 ve 12, iki tür yapıyı inceler. Bölüm 11 düzlem alanları üzerine Frobenius teoremini ispatlar, Bölüm 12 Lie gruplarına ilk bakıştır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Bir dönemlik çekirdek yol: Bölüm 1-5 ve 7-9, Kısım 10.1-10.4.
- Dönüm noktasına giden kısa yol: Bölüm 1 ve 2, Kısım 3.1-3.5, 4.1-4.3, 7.1 ve 7.2, Bölüm 8-10.
- G12 Lie Grupları'na ve fizik ciltlerine giden Lie grubu yolu: Bölüm 1-3, 5 ve 12, Kısım 7.3.
- G8 Riemann Geometrisi'ne giden yol: Bölüm 1-10, Kısım 11.1-11.4 ve Bölüm 12.
- Hesaplama yolu: her bölümün Go programı içeren kısımları, her biri kendi bölümünde kendinden önceki kısımlardan sonra, Hesaplama alıştırmalarıyla birlikte.
