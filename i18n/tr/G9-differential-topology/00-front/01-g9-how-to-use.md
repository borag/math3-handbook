---
title: Bu kitap nasıl kullanılır
source: content/G9-differential-topology/00-front/01-g9-how-to-use.md
source_hash: "a23ed1db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde yalnızca gerçek bir açıyla kesişen iki kapalı eğri çizin ve kesişmeleri sayın. Bu sayı her zaman çifttir. Bir simit üzerinde ise çift olması gerekmez: tüpün çevresindeki bir çember ile deliğin çevresindeki bir çember yalnız bir kez kesişir. Her iki çemberi de itebilir, uzatabilir ve bükebilirsiniz; yeni kesişmeler çiftler hâlinde ortaya çıkar ve kaybolur. Bu yüzden bir kesişme her zaman kalır. Bu sayı çizime değil, simide aittir.

Şimdi simit bir masanın üzerinde tekerlek gibi dursun ve çevresinde su yükselsin. Su altında kalan parça önce bir disk, sonra bir dairesel halka, sonra delikli bir simit ve en sonunda simidin tamamıdır. Biçimi yalnızca dört kez, su teğet düzlemin yatay olduğu dört noktadan geçerken değişir. Demek ki bir manifold üzerindeki bir fonksiyon, manifoldu basit parçalardan nasıl kuracağınızı size söyler; her kritik nokta için bir parça vardır.

Bu kitap iki fikri birleştirir. Bir manifoldu bir fonksiyonla parçalara ayırır ve parçaların nasıl kesiştiğini sayar. Sayılar izin verdiğinde iki parça birbirini sadeleştirir ve her ikisi de atılabilir. Varılacak ana hedef, Smale'in 1960 dolaylarından bir teoremidir. Bir kürenin homotopi tipine sahip olan, boyutu 6 veya daha büyük kapalı bir pürüzsüz manifold, küreye homeomorftur. @fig:g9-chapter-graph kitabın on bir bölümünü ve onları okumanın beş yolunu gösterir.

::: figure fig:g9-chapter-graph {fig=g9-front-chapter-graph width=0.95}
Bu kitabın on bir bölümü, kısa başlıklarıyla, dört kesim için bantlar içinde. Her sütunda bir satır, bölümün her kısmı için soldan sağa sırayla bir kare içerir. Dolu bir kare, sütunun adını verdiği okuma yolunun bir kısmıdır; boş bir kare ise yolun dışarıda bıraktığı bir kısımdır. Hiçbir kısım kendisinden sonraki bir kısmı kullanmaz, bu yüzden her yolu yukarıdan aşağıya okuyun.
:::

## Neden okumalı

G4 Manifoldlar size bu konunun nesnelerini, G5 Cebirsel Topoloji ise uzayları birbirinden ayıran grupları verdi. Bu kitap, grupların ne kadarını bildiğini sorar. İki manifoldun homolojisi ve temel grubu aynıysa bu manifoldlar difeomorf mudur? Boyut 2'de kapalı yüzeyler için cevap evettir. Yüksek boyutlarda sorunun dikkatli bir biçiminin iyi bir cevabı vardır. İspat uzundur ama yalnızca yüzeyler üzerinde iş başında görebileceğiniz araçlar gerektirir.

İlk araç genel konumdur. Uzaydaki iki eğri neredeyse hiçbir zaman kesişmez ve düzlemdeki iki eğri neredeyse hiçbir zaman kesişmeden birbirine değmez. Sard teoremi “neredeyse hiçbir zaman” sözlerini bir ispata dönüştürür. İkinci araç, kesişimlerin mod 2 ya da işaretli olarak sayılmasıdır. Üçüncüsü, Marston Morse'un 1925'ten itibaren incelediği, basit kritik noktaları olan bir fonksiyondur.

Cevabın içinde bir sürpriz de vardır. 1956'da John Milnor, 7 boyutlu küreye homeomorf olan ama ona difeomorf olmayan manifoldlar buldu. Bu yüzden ana hedefteki “homeomorf” sözcüğünün yerine “difeomorf” konamaz. Son bölümde başka bir sürpriz vardır: uzaydaki bir kürenin, kendi içinden geçmesine izin verilirse, hiç kırışmadan içi dışına çevrilebilir.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- Sard teoremi için bir dönüşümün ne kadar pürüzsüz olması gerektiğine karar vermek ve her manifoldu bir Öklid uzayına gömmek;
- bir dönüşümü, bir altmanifolda transversal olacak şekilde biraz oynatmak;
- kesişim sayılarını, kenetlenme sayılarını ve dereceleri mod 2 ve işaretli olarak hesaplamak;
- vektör alanlarının sıfırları hakkındaki Poincaré-Hopf teoremini her boyutta ispatlamak;
- bir izotopiyi çevreleyen manifolda taşımak ve manifoldları, sonuç seçimlere bağlı olmayacak şekilde yapıştırmak;
- bir manifoldun homotopi tipini bir Morse fonksiyonundan okumak;
- bir manifoldu kulplara ayırmak, kulpları kaydırmak ve sadeleştirmek, homolojiyi onlardan hesaplamak;
- düşük boyutlarda iki manifoldun kobordant olup olmadığına karar vermek ve bir dönüşüm sınıfını çatılı bir altmanifolda dönüştürmek;
- h-kobordizm teoreminin ispatının her adımını izlemek ve boyut 6'nın nerede devreye girdiğini söylemek;
- başka pürüzsüz yapıları olan 7 boyutlu küreler kurmak ve bunların farklı olduğunu ispatlamak;
- uzaydaki bir kürenin içinin dışına çevrilebileceğini ispatlamak.

## Bu kitap kimin için

Kitap, G4 Manifoldlar ve G5 Cebirsel Topoloji kitaplarını bitirmiş lisansüstü öğrenciler içindir. Kendi başına, arkadaşlarıyla ya da bir çalışma grubunda öğrenen yetişkinler için de yazılmıştır. Sonraki dört kitap doğrudan bu kitaptan başlar: G18 Düşük Boyutlu Topoloji, G28 Cerrahi Teorisi, G29 Tekillikler ve G36 Floer Teorisi.

Karakteristik sınıflara, birinciden sonraki homotopi gruplarına ya da bir Riemann manifoldunun eğriliğine ihtiyacınız yoktur. İki kitabın şu parçalarına ihtiyacınız vardır.

- G4'ten: manifoldlar, dönüşümler, gömmeler, birimin ayrışımları, akışlar ve vektör demetleri için Bölüm 1-6. Metrikler ve gradyanlar için Kısım 7.1-7.4'ü, SU(2) ve SO(3) grupları için Kısım 12.7'yi de okuyun. Bölüm 8-10 diferansiyel formlar, yönlendirme, Stokes teoremi, de Rham kohomolojisi ve derece içindir.
- G5'ten: temel grup, örtü uzayları, CW kompleksleri, homoloji, kohomoloji, kup çarpımı ve Poincaré dualitesi için Bölüm 1-11. Bölüm 4 için, Lefschetz sayısı hakkındaki Kısım 12.1-12.4'ü de okuyun.

Her iki kitabın Bağlantı kısımlarını, G4'ün yapraklanmalar hakkındaki Bölüm 11'ini ve G4'ün 8.7 ve 8.8 numaralı kısımlarını atlayabilirsiniz. G4'ün 4.8 numaralı Bağlantı kısmından yalnızca üçgenlemeler hakkındaki önermeyi okuyun. Bu kitabın dayandığı kitapların tamamında ayrıca A1-A4, F1, F3, G1, N1-N3 ve S22 dışındaki okul ciltleri de vardır. Önce @sec:g9-are-you-ready kısmındaki testi çözün. Yaklaşık bir saat sürer. Her cevap, o beceriyi öğreten kısmın adını verir; böylece yanlış bir cevap, başlamadan önce ne okumanız gerektiğini size söyler.

## Bir bölüm nasıl ilerler

Her bölümde aynı parçalar vardır.

1. Bir şekil ve bir soru. Soru çoğunlukla düzlemdeki ya da bir yüzey üzerindeki eğriler hakkındadır.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Yeni bir fikir önce, bir resmin ispat olduğu boyut 1 ya da 2'de görülür. Sonra tanımlar, teoremler ve resmi olmayan bir boyuttaki bir durum gelir. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı adlandırır.
5. Algoritmalar. Her bölümün sonuna yakın bir kısım, Go dilinde programlarla birlikte algoritmalar verir. Bir çizimden kenetlenme sayıları, bir kulp ayrışımının homolojisi ve simit üzerindeki bir fonksiyonun kritik noktaları bunlara örnektir. Programlar kitabın kaynağındaki `examples/G9` klasöründedir ve yanlarında sayılarını kontrol eden testler vardır.
6. Lean. Lean, bir ispatın her adımını denetleyen bir bilgisayar programıdır. Kütüphanesi Mathlib'de şimdilik az diferansiyel topoloji vardır. Her bölümün notları, o bölümün konusunda Mathlib'de nelerin bulunduğunu ve nelerin bulunmadığını söyler. Her bölümde Lean ile bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmın birlikte kullanılmasını gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bunların bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden ve kitaplardan alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları başka araçlarla dolu koca bir kitap gerektirir. Bölüm 8 ve 10'un kullandığı imza teoremi bunlardan biridir. Bölüm 10'daki Kervaire ve Milnor sınıflandırması bir başkasıdır. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Teorem başlıkları, teoremin hangi boyutlarda geçerli olduğunu söyler.

Beş bölüm (2, 6, 7, 9 ve 10), bölümün sonraki bir kitapla nerede buluştuğunu gösteren kısa bir kısımla biter. Başka hiçbir kısım onu kullanmaz ve @fig:g9-chapter-graph onu dışarıda bırakır.

## Nasıl okumalı

Bu kitabın asıl içeriği ispatlardır. Her ispatı elinizde kalemle okuyun ve yanına bir yüzeydeki bir eğri durumunu çizin. Buradaki birçok ispat bir şeyi hareket ettirir. Bunların her biri için üç şey yazın: ne hareket ediyor, hangi hareket ailesi kullanılıyor ve ne sabit kalıyor. Genel konumla yapılan bir ispat en sık üçüncü noktada yanlış olur.

Boyut 2'deki bir resme fazla güvenmeyin. Bir yüzeyde, zıt işaretlerle iki kez kesişen iki eğri sıklıkla birbirinden ayrılabilir. Aynı adım boyut 4'te başarısız olabilir. Boyutu 6 veya daha büyük olan basit bağlantılı bir manifoldda, her iki altmanifoldun koboyutu en az 3 olduğunda bu adım yeniden işe yarar. Bunun nedeni bir disktir: genel konumdaki bir disk, boyut en az 5 olduğunda kendisiyle kesişmez. Her adımda, o adımın hangi boyutu gerektirdiğini sorun.

Üç sözcük günlük konuşmada birbirine benzer ve bu kitap onları hiçbir zaman karıştırmaz. İki dönüşümden biri sürekli dönüşümler içinden öbürüne deforme edilebiliyorsa bu dönüşümler homotoptur. İki gömmeyi gömmelerin pürüzsüz bir ailesi birleştiriyorsa bu gömmeler izotoptur. İki manifoldu, tersi de pürüzsüz olan pürüzsüz bir dönüşüm birleştiriyorsa bu manifoldlar difeomorftur. Uzayda üzerinde düğüm olan bir çember, yuvarlak bir çembere homotoptur ama ona izotop değildir; oysa her ikisi de $S^1$'e difeomorftur.

Birkaç örnek birçok bölümde geri gelir. Her yeni tanımı ve her teoremi onlar üzerinde deneyin.

- Bir masanın üzerinde duran simit ve fonksiyon olarak yükseklik. Dört kritik noktası vardır.
- Projektif düzlem: burada bir doğru, kendisinin her küçük itilmişiyle, ikisi transversal ise, tek sayıda noktada kesişir.
- Karmaşık projektif düzlem $\mathbb{C}P^2$: burada iki doğru bir kez ve her zaman $+1$ işaretiyle kesişir.
- Hopf halkası, yani $S^3$ içinde kenetlenme sayısı $1$ ya da $-1$ olan iki çember ve lifleri böyle çemberler olan $S^3 \to S^2$ Hopf dönüşümü.
- Mercek uzayları, yani sınırları boyunca yapıştırılmış iki dolu simit.
- $S^3$ kürelerinin $S^4$ üzerindeki demetleri. Bunların bazıları, yeni bir pürüzsüz yapısı olan 7 boyutlu kürelerdir.
- $E_8$ matrisi, yani rankı 8 ve determinantı 1 olan bir form. Bölüm 10 ondan böyle bir küre daha kurar.

İki yoldan hesaplayın. Bir kesişim sayısı, noktaların bir sayımıdır ve sıklıkla bir determinant ya da bir integraldir de. Bir Euler karakteristiği hücreler üzerinden, kritik noktalar üzerinden ya da bir vektör alanının sıfırları üzerinden bir toplamdır. Bölümün programını çalıştırmadan önce küçük bir durumu elle yapın.

## Gösterim

$M$, $N$ ve $P$, boyutları $m$, $n$ ve $p$ olan, sınırı olmayan pürüzsüz manifoldlardır. $X$, bir $\partial X$ sınırı olabilen bir manifolddur ve $\partial f$, bir $f$ dönüşümünün $\partial X$ üzerine kısıtlamasıdır. $Z$, bir dönüşümün hedefinin bir altmanifoldudur. Metin aksini söylemedikçe gömülüdür ve alt küme olarak kapalıdır. Kapalı manifold, G5'teki gibi, sınırı olmayan kompakt bir manifolddur.

$f \pitchfork Z$ işareti, G4'teki gibi, $f$'nin $Z$'ye transversal olduğunu söyler. $I_2(f, Z)$ mod 2 kesişim sayısı, $I(f, Z)$ ise işaretli olanıdır. İki altmanifold için metin $S \cdot T$ de yazar. $\deg_2$ ve $\deg$ iki derecedir, $\operatorname{ind}_p(v)$ ise $p$ sıfırının $v$ vektör alanı için indisidir ve $\operatorname{lk}(K, L)$ bir kenetlenme sayısıdır. $\nu(Z)$, $Z$'nin çevresindeki manifold içindeki normal demetidir.

Bölüm 6'dan itibaren $f$ çoğunlukla bir Morse fonksiyonudur. $\lambda$ her zaman bir kritik noktanın ya da bir kulbun indeksidir ve $c_\lambda$, indeksi $\lambda$ olan kritik noktaların sayısıdır. $\xi$ gradyan benzeri bir alandır ve $M_a$, $f \leq a$ olan noktaların kümesidir. $D^k$, $\mathbb{R}^k$'nin kapalı birim diskidir ve sınırı $S^{k-1}$'dir. $\lambda$ indeksli bir kulp, $D^\lambda \times D^{n-\lambda}$ çarpımıdır. Bir kobordizm $(W; V, V')$ diye yazılır ve orada $n$, $W$'nin boyutudur.

$M \mathbin{\#} N$ bağlantılı toplamdır ve $-M$, öbür yönlendirmesiyle $M$'dir. $\mathfrak{N}_n$ ve $\Omega_n$, yönlendirmesiz ve yönlendirmeli kobordizm gruplarıdır. $\sigma(M)$, boyutu 4'ün katı olan kapalı yönlendirilmiş bir manifoldun imzasıdır. $\Theta_n$, $n$ boyutlu homotopi küreleri grubudur. Bölüm 11'de $J^r(M, N)$, $r$ mertebeli jetlerin uzayıdır ve $\mathcal{R}$ bir diferansiyel bağıntıdır.

Bütün işaretleri iki kural belirler. Yönlendirilmiş bir manifoldun sınırında, G4'teki gibi, dışa doğru olan vektör önce gelir. Bir $f^{-1}(Z)$ ters görüntüsünde normal uzay önce gelir. Bölüm 4 her iki kuralı, onlardan çıkan işaretlerin bir tablosuyla birlikte yeniden verir. Başka kitaplar başka kurallar alır, bu yüzden bir işareti karşılaştırmadan önce kuralları karşılaştırın. “G4, Kısım 4.6” gibi bir gönderme, G4'ün bir kısmını gösterir.

## Dört kesim

Kesim I, yani Bölüm 1 ve 2, genel konum hakkındadır. Bölüm 1, Sard teoremini yalnızca sonlu sayıda türevi olan dönüşümler için ispatlar, teoremdeki türev sayısının azaltılamayacağını gösterir ve her manifoldu bir Öklid uzayına gömer. Bölüm 2 dönüşümleri transversal olana kadar hareket ettirir; bunu bir sınırda ve bir parça sabit kalırken de yapar.

Kesim II, yani Bölüm 3 ve 4, kesişimleri sayar. Bölüm 3 mod 2 sayar. Kapalı bağlantılı bir hiperyüzeyin uzayı iki parçaya ayırdığını ve düzlemdeki iki sınırlı kümenin aynı doğruyla yarıya bölünebileceğini gösterir. Bölüm 4 işaretli olarak sayar. Derecenin aynı boyutlu bir küreye giden dönüşümleri sınıflandırdığını ve bir vektör alanının indislerinin toplamının Euler karakteristiği olduğunu ispatlar.

Kesim III, yani Bölüm 5-8, manifoldları parçalarına ayırır. Bölüm 5 bir altmanifoldun komşuluğunu inceler, yapıştırmayı ve bağlantılı toplamı kesinleştirir. Bölüm 6 bir manifoldun homotopi tipini bir fonksiyondan okur. Bölüm 7, Bölüm 6'daki hücreleri kalınlaştırır ve kapalı yüzeylerin ikinci bir sınıflandırmasını bulur. Bölüm 8, birlikte üçüncü bir manifoldu sınırlayan iki manifolda eşit der ve bu bağıntıyı gruplara dönüştürür.

Kesim IV, yani Bölüm 9-11, küreler hakkındadır. Bölüm 9 h-kobordizm teoremini ve ana hedefi ispatlar. Bölüm 10 Milnor'un kürelerini kurar ve pürüzsüz yapılar hakkında bilinen olguları toplar. Bölüm 11 başka bir yoldan gider: daldırmaların esnek olduğunu gösterir ve hangilerinin birbirine deforme edilebileceğine, türevleri hakkındaki bir soru karar verir.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarındaki tanımların, teoremlerin ve ispatların gerektirdiği her kısmı içerir. @fig:g9-chapter-graph için yazılan program bunu kısım kısım kontrol eder. Bir örnek ya da bir açıklama, yolun dışındaki bir kısmı gösterebilir. Onu atlayın ya da sonra okuyun.

- Ana hedef: Kısım 1.1, 1.2, 1.6, 1.7, 2.1-2.6, 3.1, 3.2, 4.1-4.4 ve 4.8. Sonra Kısım 5.1-5.7, 6.1-6.5, 7.1-7.6 ve 9.1-9.7.
- Egzotik kürelere giden yol: ana hedefin kısımları, yerli yerinde eklenen Kısım 4.5-4.7, 7.7, 7.8, 8.1, 8.2 ve 8.6 ile birlikte, ve Bölüm 10.
- G18 Düşük Boyutlu Topoloji kitabına giden yol: Kısım 1.1, 1.2, 1.6 ve 1.7, Bölüm 2 ve Kısım 3.1, 3.2, 4.1-4.4, 4.6 ve 4.8. Sonra Bölüm 5-7.
- G28 Cerrahi Teorisi kitabına giden yol: Bölüm 1 ve 2, Kısım 3.1 ve 3.2 ve Bölüm 4-10.
- G29 Tekillikler kitabına giden yol: Bölüm 1 ve 2, Kısım 5.1-5.5 ve 5.8 ve Bölüm 6.
- G36 Floer Teorisi kitabına giden yol: Bölüm 1 ve 2, Kısım 3.1, 3.2, 4.1-4.8 ve 5.1-5.7, Bölüm 6 ve Kısım 7.1-7.6.
- h-ilkesi: Kısım 1.1, 1.6, 1.7, 2.1-2.4, 2.6 ve 2.7 ve Bölüm 11.
- Bir yarıyıllık ders: Kısım 1.1-1.4, 1.6, 1.7, 2.1-2.6, 3.1-3.6 ve 4.1-4.8. Sonra Kısım 5.1-5.7, 6.1-6.7 ve 7.1-7.7.

Kısım 1.4'ü içermeyen bir yol, Sard teoremini pürüzsüz dönüşümler için kullanır; bunu G4, Kısım 4.4 ispatlar. Kısım 1.3-1.5 daha az türevi olan dönüşümler içindir.
