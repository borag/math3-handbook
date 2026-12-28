---
title: "Bu kitap nasıl kullanılır"
source: content/G12-lie-groups/00-front/01-g12-how-to-use.md
source_hash: "c00f58e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir topu merkezi çevresinde döndürün. Topun konumları $SO(3)$ grubunu oluşturur, çünkü bir dönmenin ardından yapılan başka bir dönme yine bir dönmedir. Konumlar aynı zamanda bir uzay oluşturur. Her konumun yakınında üç sayı ötekileri betimler, hiçbir konum eksik değildir ve her birinden ötekilerin her birine bir yol gider. İki dönmenin çarpımı her ikisine de pürüzsüz biçimde bağlıdır. Başka hangi uzaylar bu biçimde birer gruptur?

Boyut 1'de yalnızca çember, boyut 2'de yalnızca simit vardır. Boyut 3'te üç tane vardır. Bunlar $T^3$ simidi, $SO(3)$ grubu ve uzayı $S^3$ küresi olan $SU(2)$ grubudur. Boyut 4 ve 5'in her birinde böyle dört grup, boyut 6'da sekiz grup vardır. Listenizde, kimsenin aklına gelmemiş bir grup eksik olabilir. Eksik olmadığından nasıl emin olabilirsiniz?

Cevap, kurşun kalemle çizebileceğiniz bir resimdir. Her kompakt bağlantılı Lie grubunun içinde en büyük bir simit vardır ve bu simit bir kafes, yani noktalardan oluşan düzenli bir desen verir. Kafesin içinde sonlu bir vektör kümesi, yani kökler bulunur. Kafes, kökler ve köklerin dual vektörleri grubu belirler. Birkaç kısa kuralı sağlayan böyle her resim bir gruptan gelir. Böylece eğri uzaylar hakkındaki bir soru, sonlu vektör kümeleri hakkında bir soruya dönüşür.

Aynı resim, grubun karmaşık bir vektör uzayı üzerinde matrislerle etki etmesinin bütün yollarını da listeler. $SU(2)$ için her $d = 1, 2, 3, \dots$ boyutunda yalnız bir indirgenemez etki vardır. Özdeğerleri $e^{it}$ ve $e^{-it}$ olan bir eleman orada izi $\sin(dt)/\sin t$ olarak etki eder. Her kompakt bağlantılı grup için bu kesirlerin yerini alan formülü Hermann Weyl buldu. Sınıflandırma ve Weyl formülü bu kitabın dönüm noktasıdır. @fig:g12-chapter-graph içindeki resim, kitabın on iki bölümünü dört kesim hâlinde ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:g12-chapter-graph {fig=g12-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla ve dört kesimin çerçeveleri içinde. Gölgeli olan Bölüm 1-10, dönüm noktasının ispatını içerir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, oklardan oluşan bir yolla kendisine ulaşılan bölümleri de kullanır. Yalnızca, oklardan oluşan başka hiçbir yolun vermediği oklar çizilmiştir. Bölüm 11, Bölüm 6-10'dan yalnızca Kısım 8.1-8.5'i ve 10.4'ü kullanır ve bunlar Bölüm 6, 7 ve 9'dan hiçbir şey kullanmaz. Demek ki Bölüm 5'ten bu altı kısım üzerinden Bölüm 11'e geçebilirsiniz. Bölüm 12 yalnızca Bölüm 1, 2, 3 ve 5'i kullanır.
:::

## Neden okumalı

Bir şeklin, bir denklemin ya da bir fizik yasasının simetrisi bir grubun elemanıdır. Simetriler azar azar değişebiliyorsa grup bir Lie grubudur. Uzayın dönmeleri, özel göreliliğin dönüşümleri ve kuantum mekaniğinin üniter matrisleri buna örnektir. Sophus Lie, böyle bir grubun, birim elemandaki teğet uzayı ve onun üzerindeki bir parantez tarafından neredeyse belirlendiğini gördü. Bu, eğri bir uzay hakkındaki soruları doğrusal cebire dönüştürür.

Kitabın birinci sorusu, Lie cebirinin ne kadar şey bildiğidir. Lie cebiri, birim elemanın yakınındaki çarpımı, parantezlerden oluşan açık bir seri yoluyla bilir. Gruptaki bir ilmeğin bir noktaya büzülüp büzülemeyeceğini bilmez. Bu iki olgu birlikte tam bir cevap verir.

İkinci soru, bir grubun vektörler üzerinde nasıl etki ettiğidir. Kompakt bir grupta bütün grup üzerinde ortalama alabilirsiniz. O zaman her temsil indirgenemez temsillere ayrılır ve grup üzerindeki her sürekli fonksiyon, bunların matris elemanlarının toplamlarının bir limitidir. Bu, $e^{int}$ sayılarının yerinde matrisler olmak üzere, yine Fourier serisidir.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir matris grubunun Lie cebirini, boyutunu, bileşenlerini ve merkezini bulmak;
- iki üsteli Baker, Campbell ve Hausdorff'un formülüyle çarpmak ve hatanın ne kadar büyük olduğunu söylemek;
- bir alt grubun ne zaman bir Lie grubu, bir bölüm uzayının ne zaman bir manifold olduğuna karar vermek;
- klasik grupların temel gruplarını hesaplamak;
- Lie cebirlerinin bir dönüşümünden grupların bir dönüşümüne geçmek ve bunun ne zaman mümkün olmadığını söylemek;
- bir grup üzerinde integral almak, grubun modüler fonksiyonunu bulmak ve düzgün dağılımla rastgele bir dönme seçmek;
- $SU(2)$'nin ya da $SO(3)$'ün bir temsilini karakterler yardımıyla indirgenemez temsillere ayırmak;
- kompakt bir grup üzerindeki bir fonksiyonu matris elemanlarına açmak ve bunu bir rastgele yürüyüşü incelemek için kullanmak;
- kompakt bir grubun bir maksimal simidini, köklerini ve Weyl grubunu bulmak;
- karakterleri ve boyutları Weyl formülleriyle hesaplamak;
- kompakt bir grubu kök verisinden okumak ve Lie cebiri verilmiş olan bütün kompakt bağlantılı grupları listelemek;
- bir matrisi Cartan, Iwasawa ve Bruhat ayrışımlarıyla çarpanlara ayırmak;
- $\mathbb{R}^n$'deki bir kafesler kümesinin kapanışının ne zaman kompakt olduğuna karar vermek ve $SL(n, \mathbb{Z})$'nin $SL(n, \mathbb{R})$ içinde sonlu eş hacmi olduğunu ispatlamak.

## Bu kitap kimler için

Kitap, manifoldları, örtüleri, yarı basit Lie cebirlerini ve kompakt operatörleri bilen, lisansüstü programın birinci yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de uygundur. N26 Soyut Harmonik Analiz, N42 Pürüzsüz Ergodik Teori ve Rijitlik, T11 Otomorf Formlar, C16 Kuantum Alan Teorisi ve X8 Homojen Dinamik bu kitaptan başlar.

Riemann geometrisi, cebirsel geometri ya da sonlu grupların temsilleri gerekmez. Önceki kitapların şu parçaları gerekir.

- G4 Manifoldlar'dan: Bölüm 1-5, 8, 9, 11 ve 12 ile bir dönüşümün derecesi hakkındaki Kısım 10.5 ve 10.6. En çok, Lie grupları hakkındaki Bölüm 12 kullanılır.
- G5 Cebirsel Topoloji'den: Bölüm 1, 2 ve 4. Bunlar temel grubu, örtüleri ve evrensel örtüyü verir.
- A9 Lie Cebirleri'nden: on iki bölümün hepsi. Bölüm 1-6 baştan beri, Bölüm 7-12 ise bu kitabın Bölüm 8'inden itibaren kullanılır. Bu kitap, A9'un kökler hakkında ispatladıklarını yeniden ispatlamaz.
- N6 Ölçü'den: Fubini teoremi, değişken değiştirme ve Radon ölçüleriyle birlikte Bölüm 1-8, 11 ve 12.
- N7 Fonksiyonel Analiz'den: kompakt öz-eşlenik operatörler için spektral teoremle birlikte Bölüm 2, 3, 9 ve 10.
- N3 Gerçek Analiz'den: Ascoli teoremi ve Stone ile Weierstrass'ın teoremi.
- A2, A4 ve A6'dan: spektral teorem ve bir matrisin kutupsal ayrışımı, $\mathbb{Z}^n$'nin alt grupları ve bunların tabanları ve Schur lemması.

Bu kitabın dayandığı kitaplar arasında A1, A3, F1, F3, G1, N1 ve N2 ile okul ciltleri de vardır. Önce @sec:g12-are-you-ready testini çözün. Yaklaşık 70 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir; bu yüzden yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem. Bu problemlerin çoğu dönmeler, küçük matrisler ya da hesaplayabileceğiniz sayılar hakkındadır.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Bir fikir önce çember üzerinde, $SU(2)$ ve $SO(3)$ üzerinde ya da $x \mapsto ax + b$ dönüşümlerinin grubu üzerinde görülür. Sonra $U(n)$ ve öteki klasik gruplar, en son genel grup gelir. Teoremlerin tam ispatları vardır ve uzun bir ispat, sözlerle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı gösterir.
5. Algoritmalar. Her bölüm, Go dilindeki programlarıyla birlikte algoritmalar verir. Bir çarpım için parantezler serisi, rastgele bir dönme, kompakt bir grubun karakterleri ve bir kafesin en kısa vektörü bunlara örnektir. Programlar, sayılarını kesin değerlerle karşılaştıran testlerle birlikte, kitabın kaynağındaki `examples/G12` klasöründedir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de bir Lie grubunun Lie cebiri, modüler fonksiyonla birlikte Haar ölçüsü ve kök sistemleri vardır. Bir Lie grubunun üstel dönüşümü ve Peter ile Weyl'in teoremi yoktur; bu yüzden bu kitabın teoremlerinin çoğu hâlâ biçimsel bir ispat beklemektedir. Her bölümde bir Lean alıştırması vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bunların bazılarının bir ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bunların birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız verilir, çünkü ispatları başka araçlar ister. Gleason ve Yamabe'nin küçük alt grubu olmayan gruplar hakkındaki teoremi bunlardan biridir. Holomorf kesitlerle verilen alışılmış biçimiyle Borel ve Weil'in teoremi bir başkasıdır. Kısım 9.8, bu teoremin yalnızca grup üzerindeki fonksiyonlardan söz eden bir biçimini ispatlar. Kısım 12.6'daki Siegel ortalama değer teoremi bütün $n$'ler için ifade edilir ve $n = 2$ için ispatlanır. Kısım 10.6'daki sınıflandırma, dört istisnai tip için Serre teoremini kullanır ve A9 bu teoremi ispatsız verir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Bölüm 6 ve 11'in son kısımları, bölümün, bu kitabın dayandığı kitapların dışındaki bir kitapla nerede buluştuğunu gösterir. Bu kitaplar A8 Sonlu Grupların Temsilleri ve G8 Riemann Geometrisi'dir. Kısım 12.10 aynı biçimde ileriye, G30 Kafesler ve Rijitlik'e bakar. Bu kitabın başka hiçbir kısmı bu üç kitaptan birini kullanmaz.

## Nasıl okunur

Elinizde kalemle okuyun ve her ifadeyi küçük bir grup üzerinde test edin. Lie grupları hakkındaki bir teoremin bozulabilecek en az üç parçası vardır, bu yüzden üç soru sorun.

Birincisi, grup bağlantılı mı? Lie cebiri yalnızca birim elemanın bileşenini görür. $O(3)$ ve $SO(3)$'ün Lie cebiri aynıdır.

İkincisi, grup basit bağlantılı mı? Öyleyse Lie cebirlerinin her dönüşümü grupların bir dönüşümünden gelir. $SU(2)$ basit bağlantılıdır, $SO(3)$ değildir ve işaretlerle ilgili hataların çoğu bu farktan doğar.

Üçüncüsü, grup kompakt mı? Kompakt bir grupta ortalama alabilirsiniz ve bağlantılı bir kompakt grubun üstel dönüşümü örtendir. $SL(2, \mathbb{R})$ için ikisi de bozulabilir.

Birkaç grup birçok bölümde geri gelir. Her yeni teoremi bunlar üzerinde test edin.

- $U(1)$ çemberi ve $T^n$ simidi; burada kitap Fourier serileri ve kafesler teorisine dönüşür.
- Değişmeli olmayan en küçük kompakt bağlantılı gruplar olan $SU(2)$ ve $SO(3)$.
- Altı köküyle $SU(3)$; resminin boyutu 2 olan en küçük basit grup.
- $a > 0$ olan $x \mapsto ax + b$ dönüşümlerinin grubu; bunun sol ve sağ Haar ölçüleri farklıdır.
- Köşegeninde birler olan üçgensel $3 \times 3$ matrislerin Heisenberg grubu; bunun için parantezler serisi bir parantezden sonra durur.
- Hiperbolik düzlemi hareket ettiren $SL(2, \mathbb{R})$ ve onun $SL(2, \mathbb{Z})$ alt grubu.

## Gösterim

$G$, birim elemanı $e$ ve Lie cebiri $\mathfrak{g}$ olan bir Lie grubudur ve her ifade $G$'nin bağlantılı ya da kompakt olup olmadığını söyler. $G_0$, $e$'nin bileşenidir. $H$ kapalı bir alt grup, $K$ kompakt bir grup ve $T$ bir simittir; cebirleri $\mathfrak{h}$, $\mathfrak{k}$ ve $\mathfrak{t}$'dir. G4'teki gibi, $\mathfrak{g}$'nin parantezi sol değişmez vektör alanlarından gelir. Matrisler için bu $XY - YX$'tir. $\mathrm{Ad}$ ve $\mathrm{ad}$, $G$'nin ve $\mathfrak{g}$'nin adjoint temsilleridir.

Kitaplar simplektik grupların adlarında birbirinden ayrılır. Burada $Sp(n)$, kuaterniyonik üniter $n \times n$ matrislerin kompakt grubudur, dolayısıyla $Sp(1)$, $SU(2)$'dir. $Sp(2n, \mathbb{R})$ ve $Sp(2n, \mathbb{C})$ grupları alterne bir formu korur ve addaki sayı matrisin büyüklüğüdür.

$\mu_G$, $G$ üzerinde bir sol Haar ölçüsüdür ve $G$ kompakt ise toplam kütlesi 1'dir. $\Delta_G$ modüler fonksiyonu şöyle tanımlanır:
$$ \mu_G(Ag) = \Delta_G(g)\,\mu_G(A) . $$
Bazı kitaplar bu fonksiyonun tersi için $\Delta_G$ yazar. $V_m$, $SU(2)$'nin boyutu $m + 1$ olan indirgenemez temsilidir ve $\chi_V$, $V$'nin karakteridir.

Maksimal bir $T$ simidi olan kompakt bir $G$ grubunun kökleri, A9'daki gibi, $i\mathfrak{t}$ üzerinde gerçektir. Demek ki $e^\lambda$, $T$'nin, $H \in \mathfrak{t}$ için $e^\lambda(\exp H) = e^{\lambda(H)}$ olan karakteridir. $X^*(T)$ bu $\lambda$ ağırlıklarının kafesi, $X_*(T)$ ise $i\mathfrak{t}$ içindeki dual kafestir. $\Phi$ köklerin kümesi, $\alpha^\vee$ $\alpha$'nın eş kökü, $W$ Weyl grubu ve $\rho$ pozitif köklerin toplamının yarısıdır. $V(\lambda)$, en yüksek ağırlığı $\lambda$ olan indirgenemez temsildir; A9 bunu $L(\lambda)$ ile yazar.

“A9, Kısım 12.6” gibi bir gönderme, A9'un bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1-4, bir Lie grubu ve onun Lie cebiri hakkındadır. Bölüm 1 klasik grupları, onların bileşenlerini ve adjoint temsili verir. Bölüm 2, iki üstelin çarpımını parantezlerden bulur. Bölüm 3, her kapalı alt grubun bir Lie grubu olduğunu ve yan kümelerinin bir manifold oluşturduğunu ispatlar. Bölüm 4, hangi dönüşümlerin ve hangi alt grupların cebirden geldiğini söyler.

Kesim II, Bölüm 5-7, integral ve temsiller hakkındadır. Bölüm 5, bir grubun koruduğu ölçüyü kurar ve kompakt bir grup üzerinde ortalamalar alır. Bölüm 6, $SU(2)$ ve $SO(3)$'ün bütün temsillerini bulur. Bölüm 7, Peter ile Weyl'in teoremini, yani kompakt bir grubun Fourier serisini ispatlar.

Kesim III, Bölüm 8-10, dönüm noktasını ispatlar. Bölüm 8, kompakt bağlantılı bir grubun bütün maksimal simitlerinin birbirine eşlenik olduğunu gösterir ve kökleri ile Weyl grubunu bulur. Bölüm 9, grup üzerindeki integrali simit üzerindeki bir integralle hesaplar ve bundan Weyl karakter formülü çıkar. Bölüm 10, grupları kök verileriyle sınıflandırır ve $G_2$ grubunu oktonyonlardan kurar.

Kesim IV, Bölüm 11 ve 12, kompakt grupların dışına çıkar. Bölüm 11, yarı basit bir grubu kompakt bir gruba, köşegen matrislerin bir grubuna ve üçgensel matrislerin bir grubuna ayırır. Bölüm 12, bölüm uzayının hacmi sonlu olan ayrık alt grupları inceler. Ana örneği $SL(n, \mathbb{Z})$'dir ve Mahler ölçütü hangi kafes kümelerinin kapanışının kompakt olduğunu söyler.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kendi kısımlarının kullandığı her kısmı içerir ve @fig:g12-chapter-graph resminin programı bunu kısım kısım kontrol eder. İki ispat bir alıştırmanın sonucunu da kullanır. Kısım 3.7'deki ispat @exr:gliea-un-quotient alıştırmasını, Kısım 12.7'deki ise @exr:mahl-cocompact alıştırmasını kullanır.

- Dönüm noktası. Kesim I ve II için Kısım 1.1-1.7, 2.1-2.6, 3.1-3.8, 4.1-4.6 ve 4.8'i okuyun. Kısım 5.1-5.3, 5.5, 5.6, 6.1-6.3, 7.1-7.4 ve 7.6 ile sürdürün. Kesim III için Kısım 8.1-8.8, 9.1-9.6 ve 10.1-10.7'yi okuyun.
- Kökler olmadan, kompakt gruplar üzerinde harmonik analiz. Kısım 1.1-1.7, 2.1-2.7, 3.1-3.8, 4.1-4.4 ve 4.8'i okuyun. Sonra Kısım 5.1-5.4, 5.6, 6.1-6.4, 7.1-7.6 ve 7.9'u okuyun.
- N26 Soyut Harmonik Analiz'e giden yol. Kısım 1.1-1.7, 2.1-2.6, 3.1-3.8, 4.1-4.4, 4.8 ve 5.1-5.6'yı okuyun. Sonra Kısım 6.1-6.4, 6.6, 6.7, 7.1-7.4, 7.6-7.8, 8.1-8.5, 10.4 ve 11.1-11.6'yı okuyun.
- X8 Homojen Dinamik ile G30 Kafesler ve Rijitlik'e giden yol. Kısım 1.1-1.7, 2.1-2.6, 3.1-3.8 ve 4.1-4.4'ü okuyun. Sonra Kısım 5.1-5.6, 8.1-8.5, 10.4, 11.1-11.7 ve 12.1-12.8'i okuyun.
- T11 Otomorf Formlar'a giden yol: Bölüm 1-7, Kısım 8.1-8.5 ve 10.4 ile Bölüm 11 ve 12.
- C16 Kuantum Alan Teorisi'ne giden yol: Bölüm 1-10 ve Kısım 11.1-11.4 ile 11.8.
- N42 Pürüzsüz Ergodik Teori ve Rijitlik'e giden yol. Kısım 1.1-1.6, 2.1-2.5, 3.1, 3.2 ve 3.4-3.6'yı okuyun. Sonra Kısım 5.1-5.3 ve 5.5'i okuyun.
- Bir dönemlik bir ders. Kısım 1.1-1.8, 2.1-2.6, 3.1-3.8, 4.1-4.4 ve 4.8 ile başlayın. Sonra Kısım 5.1-5.6, 6.1-6.4, 7.1-7.4, 7.6, 8.1-8.8 ve 9.1-9.6 gelir.
