---
title: "Bu kitap nasıl kullanılır"
source: content/G8-riemannian-geometry/00-front/01-g8-how-to-use.md
source_hash: "8b6501b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç boyutlu, kenarı ve eksik noktası olmayan bir uzayda yaşıyorsunuz ve ışık bu uzayın en kısa yolları boyunca ilerliyor. Bu uzaydan çıkamazsınız ve onu dışarıdan göremezsiniz. Uzayın bütün olarak biçimi hakkında ne bulabilirsiniz?

Bir tür ölçüm yapıyorsunuz. Bir noktadan ince bir ışık konisi gönderiyor ve küçük bir $t$ uzaklığında bu koninin kesitinin alanını ölçüyorsunuz. Alışılmış uzayda bu alan $t^2$'nin bir sabit katıdır. Burada ise her noktada ve her yönde ondan küçüktür. Alışılmış alanın $1 - ct^2 + \cdots$ çarpanıyla çarpımıdır; burada $c$ noktaya ve yöne bağlıdır. Bütün ölçümlerinizde $c$ en az $1/3$ çıkıyor.

Her yerde $c = 1/3$ olan bir uzay vardır: $\mathbb{R}^4$ içindeki, yarıçapı 1 olan $S^3$ küresi. Oradaki çarpan $(\sin t/t)^2$'dir ve bu, $t = 0.1$'de 0.9967'dir. Sizin uzayınızın biçimi bir küreninkinden farklı olabilir ve siz yalnızca her noktanın yakınında ölçüm yaptınız. Uzay sonsuza kadar sürüp gidebilir mi?

Gidemez. Uzayın hiçbir iki noktası arasındaki uzaklık $\pi$'den büyük değildir. Uzay kompakttır. Ayrıca öyle bir $N$ sayısı vardır ki, her kapalı yol, $N$ kez dolaşıldığında, bir noktaya büzülebilir. Bu, kitabın dönüm noktası olan Bonnet-Myers teoremidir. $S^3$ küresi, $\pi$'nin en iyi sayı olduğunu gösterir. Teorem ayrıca bütün noktalar için tek bir $c \ge 1/3$ sınırına ihtiyaç duyar. Sonsuza kadar sürüp giden ve yine de her yerde $c > 0$ olan tam uzaylar vardır; onlarda $c$ uzakta 0'a yakındır. @fig:g8-chapter-graph içindeki resim, kitabın dört kesimdeki on iki bölümünü ve bölümlerin birbirine nasıl bağlı olduğunu gösteriyor.

::: figure fig:g8-chapter-graph {fig=g8-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla ve dört kesim için çizilmiş çerçeveler içinde. Boyalı Bölüm 1-7, dönüm noktasının ispatını içerir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine bir ok yoluyla ulaşan bölümleri de kullanır; böylece Bölüm 8-12'nin her birinin Bölüm 7'ye ve ondan önceki bölümlere ihtiyacı vardır. Bir bölüm, kullandığı bir bölümün çoğu zaman yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Yalnızca başka hiçbir ok yolunun vermediği oklar çizilmiştir.
:::

## Neden okunmalı

Bir Riemann metriği, bir manifoldun her teğet uzayına bir iç çarpım verir ve böylece uzunlukları ve açıları ölçer. Bu kitaptaki geri kalan her şey ondan gelir: düz çizgiler, uzaklık, hacim ve eğrilik. Genel görelilik aynı fikirleri uzay ve zaman için kullanır. Bir robot kolu, bir resim kümesi ya da bir olasılık dağılımları ailesi de çoğu zaman eğri bir uzaydır ve böyle bir uzayda bir ortalama ya da bir en kısa yol, bu kitabın araçlarını gerektirir.

Kitabın ana sorusu küçükten büyüğe gider. Eğrilik, bir noktanın yakınında hesaplayabileceğiniz bir sayıdır. Bütün uzay hakkında ne söyler? Pozitif eğrilik bir uzayı kapatır. Hiçbir yerde pozitif olmayan eğrilik uzayı açar, öyle ki evrensel örtüsü $\mathbb{R}^n$'nin bir kopyası olur. İki sınır arasındaki eğrilik, uzayın üçgenlerini bilinen bir uzayınkilerden daha ince ya da daha şişman yapar. Sabit eğrilik geriye yalnızca üç modelin bölüm uzaylarından oluşan bir liste bırakır.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- çarpımlarla, bölüm uzaylarıyla, batırmalarla ve bükülmüş çarpımlarla ve Lie grupları üzerinde metrikler kurmak;
- bir vektör demetinin kesitlerinin türevini almak, vektörleri eğriler boyunca taşımak ve Levi-Civita koneksiyonunu hesaplamak;
- jeodezikleri denklemlerinden, simetriden ve batırmalardan bulmak;
- kesit eğriliğini, Ricci eğriliğini ve skaler eğriliği elle ve bir programla hesaplamak;
- eşlenik noktaları bulmak ve hacimleri karşılaştırmak için Jacobi alanlarını kullanmak;
- bir manifoldun tam olup olmadığına karar vermek ve en kısa jeodezikleri bulmak;
- Bonnet ve Myers teoremini ve Synge teoremini ispatlamak;
- eğriliği pozitif olmayan bir manifoldu evrensel örtüsüyle ve temel grubuyla betimlemek;
- Rauch ve Toponogov teoremleriyle, üçgenleri bir model uzayınkilerle karşılaştırmak;
- sabit eğrilikli uzayları üç modelin bölüm uzayları olarak listelemek;
- bir simetrik uzayın eğriliğini ve maksimal düz altmanifoldlarını hesaplamak;
- eğrilik üzerindeki bir sınırı harmonik formlar, Killing alanları ve özdeğerler üzerinde bir sınıra çevirmek.

## Bu kitap kimin için

Kitap, manifoldları, yüzeyleri ve temel grubu bilen, lisansüstü programın birinci yılındaki öğrenciler içindir. Kendi kendine öğrenen yetişkinler için de yazılmıştır. G11 Karakteristik Sınıflar, C15 Genel Görelilik ve G20, G30, G44, N21 ve N34 araştırma ciltleri bu kitaptan başlar.

Koneksiyonlara, fonksiyonel analize ya da kısmi diferansiyel denklemlere ihtiyacınız yok. Önceki kitapların şu parçalarına ihtiyacınız var.

- G4 Manifoldlar'dan: Bölüm 1-10, Kısım 11.1-11.4 ve Bölüm 12. En çok Bölüm 7'deki tensör alanları, Lie türevi ve Killing alanları ile Bölüm 12'deki Lie grupları kullanılır.
- G3 Eğriler ve Yüzeyler'den: onun bu kitaba giden yolu, yani Bölüm 3-10 ve 12. G3'te yüzeyler için jeodezikler, eğrilik ve Gauss ve Bonnet teoremi vardır. Bu kitap bu konuların her birine yüzeylerin durumuyla başlar ve o durumu yeniden öğretmez.
- G5 Cebirsel Topoloji'den: Bölüm 1-5. Bunlar temel grubu, örtü uzaylarını, evrensel örtüyü ve kompakt yüzeylerin listesini verir. Kısım 9.7'de bir olgu daha vardır; bu olgu birinci kohomoloji grubunu homomorfizmalarla betimler.
- N3 Gerçek Analiz'den: Bölüm 8'in diferansiyel denklemler üzerine teoremleri ve Bölüm 11'deki kapalı fonksiyon teoremi.
- G1 Topoloji'den: has dönüşümler ve Kısım 12.5'teki Ascoli teoremi.
- A2 İleri Doğrusal Cebir'den: bir formun imzası, tensör daralması ve Hodge yıldızı.

Bu kitabın kapanışında A1, A3, A4, F1, F3, N1 ve N2 ile okul ciltleri de vardır. Önce @sec:g8-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmı belirtir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir resim ve bölümün çözdüğü bir problem. Problem çoğu zaman, G3'ten bildiğiniz bir yüzey durumudur ve bir yüzeyin cevaplayamayacağı bir soruyla birlikte gelir.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Bir fikir önce küre, düz düzlem ve hiperbolik düzlem üzerinde görülür. Sonra tanımlar, tam ispatlı teoremler ve eğriliğin sabit olmadığı örnekler gelir. Uzun bir ispat, sözle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılabilecek bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler arasında bir fonksiyonla verilen bir metriğin eğriliği, bir elipsoidin eşlenik noktaları, jeodezik oluncaya kadar kısalan bir eğri ve pozitif tanımlı matrislerin ortalaması vardır. Programlar, kitabın kaynağındaki `examples/G8` klasöründedir ve sayılarını kesin değerlerle karşılaştıran testler içerir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de Riemann metrikleri, yolların uzunluğu, kovaryant türevler ve bunların burulması ile örtü dönüşümleri vardır. Eğrilik tensörü ve bir Riemann manifoldunun jeodeziği yoktur, dolayısıyla bu kitabın teoremlerinin çoğu hâlâ formal bir ispat beklemektedir. Her bölümde Lean ile tek bir alıştırma vardır. Lean'in nasıl okunacağını, Kısım 1.6'dan başlayarak, F1 öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmın birlikte kullanımını gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız ifade edilir, çünkü ispatları başka araçlar gerektirir. Harmonik formlar üzerine Hodge teoremi bunlardan biridir, bir manifoldun izometrilerinin bir Lie grubu oluşturduğunu söyleyen teorem de bir başkasıdır. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Altı bölüm, başlığı “Bağlantı” ile başlayan bir kısımla biter. Bu kısım, bölümün kapanışın dışındaki bir kitapla nerede buluştuğunu gösterir. Bu kitaplar G11 Karakteristik Sınıflar, C8 Klasik Mekanik, G17 Geometrik Grup Teorisi, G41 Karşılaştırma Geometrisi, G31 Hiperbolik 3-Manifoldlar ve G12 Lie Grupları'dır. Bu kitabın sonraki hiçbir kısmı bir “Bağlantı” kısmını kullanmaz.

## Nasıl okunmalı

Elinizde bir kalemle okuyun ve iki yolla hesap yapın. İndisli bir formül size nasıl hesaplayacağınızı, indissiz bir formül ise nesnenin ne olduğunu söyler. Metin birini verdiğinde, ötekini 2 boyutlu birim küre için siz yazın. Eğrilik tensörüyle yapılan hataların çoğu işaret hatasıdır ve onları küre bulur, çünkü kürenin eğriliği $+1$ çıkmak zorundadır.

Eğrilik üzerine bir varsayımı olan her teorem için üç soru sorun.

Birincisi, bu hangi eğriliktir? Kesit eğriliği üzerindeki bir sınır her düzlemden söz eder ve üçgenleri denetler. Ricci eğriliği üzerindeki bir sınır, bir yönü içeren düzlemler üzerinden alınan bir ortalamadan söz eder. Hacimleri, çapları ve kapalı 1-formları denetler. Skaler eğrilik üzerindeki bir sınır çok daha az şey söyler.

İkincisi, tamlık nerede kullanılıyor? Bir kürenin açık üst yarısının eğriliği küreninkiyle aynıdır ve bu yarı kompakt değildir. Bölüm 7'den itibaren hemen hemen her teorem onun için bozulur.

Üçüncüsü, önerme hangi uzay için keskindir? Orada ispatın her eşitsizliğinin bir eşitliğe dönüştüğünü görürsünüz.

Birkaç uzay birçok bölümde geri gelir. Her yeni teoremi bunlar üzerinde test edin.

- Eğrilikleri 1, 0 ve $-1$ olan $S^n$ küresi, $T^n$ düz simidi ve $\mathbb{H}^n$ hiperbolik uzayı.
- $S^1 \times S^2$ çarpımı. Ricci eğriliği en az 0'dır ve temel grubu sonsuzdur, dolayısıyla dönüm noktasının sınırında yer alır.
- $z = x^2 + y^2$ paraboloidi. Tamdır, eğriliği pozitiftir ve kompakt değildir.
- $n \ge 2$ olan $\mathbb{C}P^n$ karmaşık projektif uzayı. Kesit eğrilikleri 1'den 4'e kadar olan aralığı doldurur.
- Geometrinin cebire dönüştüğü $SU(2)$ grubu ve pozitif tanımlı matrisler uzayı.

## Gösterim

$(M, g)$, $n$ boyutlu, bağlantılı, sınırı olmayan bir Riemann manifoldudur ve her önerme onun tam ya da kompakt olup olmadığını söyler. $\langle X, Y \rangle$, $g(X, Y)$'dir ve $|X|$, $X$'in uzunluğudur. $\mathfrak{X}(M)$ vektör alanlarının uzayı, $\Gamma(E)$ ise bir $E$ demetinin kesitlerinin uzayıdır. $\nabla_X Y$ bir kovaryant türevdir, $D_t$ ise bir eğri boyunca kovaryant türevdir. Kısım 2.7'den itibaren $\nabla$ Levi-Civita koneksiyonudur. $\nabla f$ bir fonksiyonun gradyanıdır; G4 bunu $\operatorname{grad} f$ diye yazar. Bir kez üstte ve bir kez altta bulunan bir indis üzerinden alınan toplam, toplam işareti olmadan yazılır.

Kitaplar eğrilik tensörünün işaretinde birbirinden ayrılır. Burada
$$ R(X, Y)Z = \nabla_X\nabla_Y Z - \nabla_Y\nabla_X Z - \nabla_{[X, Y]}Z , \qquad K(u, v) = \frac{\langle R(u, v)v, u \rangle}{|u|^2|v|^2 - \langle u, v \rangle^2} , $$
kuralları geçerlidir ve birim küre için $K = 1$'dir. do Carmo'nun kitabında $R$'nin işareti ötekidir, $K$ ise aynıdır. $\mathrm{Ric}(Y, Z)$, $X \mapsto R(X, Y)Z$ dönüşümünün izi, $\mathrm{scal}$ ise $\mathrm{Ric}$'in izidir; dolayısıyla birim küre için $\mathrm{Ric} = (n - 1)g$ ve $\mathrm{scal} = n(n - 1)$'dir.

$\exp_p$, $p$'deki üstel dönüşümdür ve $d(p, q)$ Riemann uzaklığıdır. $J$, bir $\gamma$ jeodeziği boyunca bir Jacobi alanıdır. $\mathrm{sn}_k$ fonksiyonu, $f(0) = 0$ ve $f'(0) = 1$ ile $f'' + kf = 0$'ı çözer. $k = 1$ için $\sin t$, $k = 0$ için $t$ ve $k = -1$ için $\sinh t$'dir. $M_k^n$, $n$ boyutlu, $k$ eğrilikli model uzaydır.

G4'teki gibi $\Delta f$, $\nabla f$'nin diverjansıdır, dolayısıyla $\mathbb{R}^n$ üzerinde $\Delta = \sum_i \partial_i^2$'dir. Hodge'un formlar üzerindeki Laplasyeni $\Delta_H = d\delta + \delta d$'dir. Fonksiyonlar üzerinde işareti ötekidir: $\Delta_H f = -\Delta f$. “G4, Kısım 7.7” gibi bir gönderme G4'ün bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1-3, araçları kurar. Bölüm 1 birçok metrik verir; bunların çoğu, $\mathbb{R}^3$'teki hiçbir resmin göstermediği manifoldlar üzerindedir. Bölüm 2, bir Riemann manifoldu üzerinde bir vektör alanının türevini almanın tek iyi yolunu bulur. Bölüm 3 jeodezikleri inceler: oluşturdukları akışı, üstel dönüşümü ve kısa jeodeziklerin en kısa eğriler olduğunun ispatını.

Kesim II, Bölüm 4-6, eğrilik ve tamlık hakkındadır. Bölüm 4 eğrilik tensörünü ve izlerini tanımlar, bunları Bölüm 1'in örnekleri için hesaplar ve Gauss ve Bonnet teoremini kompakt bir yüzey üzerindeki her metrik için ispatlar. Bölüm 5, Jacobi denklemiyle, jeodeziklerin birbirinden ne kadar hızlı uzaklaştığını ölçer. Bölüm 6 Hopf ve Rinow teoremini ispatlar: tam bir manifoldda herhangi iki noktayı bir en kısa jeodezik birleştirir.

Kesim III, Bölüm 7-9, eğrilikten topolojiye gider. Bölüm 7 dönüm noktasını uzunluğun ikinci varyasyonuyla ispatlar. Bölüm 8 hiçbir yerde pozitif olmayan eğrilik için Cartan ve Hadamard teoremini ispatlar ve bunun temel grup hakkında ne söylediğini bulur. Bölüm 9 üçgenleri bir model uzayınkilerle karşılaştırır ve bir küre teoremi ispatlar.

Kesim IV, Bölüm 10-12, üç konu içerir. Bölüm 10 sabit eğrilikli uzayları listeler. Bölüm 11 her noktasında bir simetrisi olan uzayları inceler. Bölüm 8'i de kullanır. Bölüm 12 harmonik formları ve Killing alanlarını Bochner yöntemiyle sayar ve Bölüm 10'un düz manifoldlarını kullanır. Bölüm 11 ve 12'yi istediğiniz sırayla okuyabilirsiniz.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının kullandığı her kısmı içerir ve @fig:g8-chapter-graph resmini çizen program bunu kısım kısım kontrol eder.

- Dönüm noktası: Kısım 1.1-1.3, 1.5, 1.6, 2.1-2.5, 2.7 ve 3.1-3.5. Sonra Kısım 4.1-4.4, 4.6, 5.1-5.4, 6.1-6.3, 6.6, 7.1, 7.2 ve 7.6'yı okuyun.
- G11 Karakteristik Sınıflar'a giden yol: Bölüm 1 ve 2 ile Kısım 3.1-3.5, 4.1-4.4 ve 4.6-4.9.
- G20 Geometrik Akışlar'a ve G41 Karşılaştırma Geometrisi'ne giden yol: Bölüm 1-10 ve 12.
- N21 Optimal Taşıma'ya giden yol: Bölüm 1-7. N34 Minimal Yüzeyler ve Min-Maks Teorisi için ve G44 Minimal Yüzeyler ve Skaler Eğrilik için Kısım 12.1-12.3 ve 12.6-12.8'i de okuyun.
- G30 Kafesler ve Rijitlik'e ve G31 Hiperbolik 3-Manifoldlar'a giden yol: Bölüm 1-8, 10 ve 11.
- C15 Genel Görelilik'e giden yol: Bölüm 1-5 ile Kısım 6.1-6.3 ve 7.1-7.3.
- Bir dönemlik ders: araçlar için Kısım 1.1-1.8, 2.1-2.5, 2.7, 2.8 ve 3.1-3.7. Sonra Kısım 4.1-4.6, 4.8, 5.1-5.7, 6.1-6.4, 6.6 ve 6.7 gelir. En son Kısım 7.1-7.3, 7.6-7.8 ve 8.1-8.3 gelir.
