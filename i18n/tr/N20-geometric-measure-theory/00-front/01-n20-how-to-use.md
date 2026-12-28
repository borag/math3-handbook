---
title: Bu kitap nasıl kullanılır
source: content/N20-geometric-measure-theory/00-front/01-n20-how-to-use.md
source_hash: "637c4bc4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kenarı 2 olan bir karenin dört köşesini alın. İki eğri bu köşeleri ikişer ikişer birleştirebilir. İki köşegenin toplam uzunluğu $4\sqrt2 = 5.66$, karşılıklı iki kenarın toplam uzunluğu ise 4'tür. Demek ki çarpı biçimindeki şekil en kısa çözüm değildir. Düzlemde en kısa iki eğri hiçbir zaman kesişmez.

Şimdi düzlemden $\mathbb{R}^4$ uzayına geçin. Noktalarını, $x$ ve $y$ $\mathbb{R}^2$ içinde olmak üzere $(x, y)$ ikilileri olarak yazın. $|x| = |y| = 1$ koşulunu sağlayan noktalar bir simit oluşturur. Sınırı bu simit olan hangi hiperyüzeyin hacmi en küçüktür? Adaylardan biri konidir, yani 0'dan simide giden bütün doğru parçalarının birleşimidir. Hacmi 18.61'dir ve koni 0'da pürüzsüz değildir. Başka bir aday 0'dan uzak durur ve hacmi 18.39'dur. Koni yine kaybeder, ama yalnızca yaklaşık yüzde 1 farkla.

$\mathbb{R}^8$ uzayında, $x$ ve $y$ $\mathbb{R}^4$ içindeyken, koni kazanır. Aynı sınıra sahip hiçbir hiperyüzeyin hacmi, bu iki kürenin çarpımı üzerindeki koninin hacminden küçük değildir. Bu, Bombieri, De Giorgi ve Giusti'nin 1969 tarihli bir teoremidir. Demek ki $\mathbb{R}^8$ içinde alanı en küçük olan bir hiperyüzeyin pürüzsüz olmadığı bir nokta bulunabilir.

Bu, $\mathbb{R}^7$ içinde olabilir mi? Böyle noktaların kümesi $\mathbb{R}^{20}$ içinde ne kadar büyük olabilir? Bu kitap cevabı ispatlar. $\mathbb{R}^n$ içinde çevresi en küçük olan bir kümenin sınırı, boyutu en çok $n - 8$ olan kapalı bir kümenin dışında pürüzsüzdür. $n \le 7$ için her yerde pürüzsüzdür. Bu düzgünlük teoremi kitabın kilometre taşıdır ve $\mathbb{R}^8$ içindeki koni, 8 sayısının doğru olduğunu gösterir. @fig:n20-chapter-graph kitabın on iki bölümünü dört kesim hâlinde ve birbirlerine nasıl bağlı olduklarını gösterir.

::: figure fig:n20-chapter-graph {fig=n20-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla, dört kesimin çerçeveleri içinde. Boyalı Bölüm 12 kilometre taşını içerir. Bir bölümden ötekine giden bir ok, ikinci bölümün birinciyi kullandığını söyler. Aynı şey, kendisinden o bölüme bir ok yolu ulaşan bölümler için de geçerlidir. Yalnızca başka hiçbir ok yolunun vermediği oklar çizilmiştir. Bir bölüm çoğu zaman önceki bir bölümün yalnızca birkaç kısmına ihtiyaç duyar ve aşağıdaki okuma yolları bunu hesaba katar.
:::

## Neden okumalı

Alanı en küçük olan bir yüzey bulmak için önce, gittikçe daha iyi adaylardan oluşan bir dizinin limitinin bulunduğu bir yüzeyler uzayına ihtiyacımız vardır. Pürüzsüz yüzeyler böyle bir uzay oluşturmaz. Pürüzsüz yüzeylerden oluşan bir dizi ince dokunaçlar çıkarabilir, parçalara ayrılabilir ya da iki tabaka üst üste gelene kadar katlanabilir. Geometrik ölçü teorisi bir yüzeyi bir ölçüyle ya da diferansiyel formlar üzerindeki bir doğrusal fonksiyonelle betimler. O zaman limitler vardır ve yeni bir soru ortaya çıkar: limit hâlâ bir yüzey midir?

Cevabın iki yarısı vardır ve bunlar bu kitabın iki yarısıdır. İlk yarı, neredeyse hiç pürüzsüzlüğü olmayan kümeleri ve dönüşümleri inceler. Bir Lipschitz dönüşümünün hemen hemen her noktada türevi vardır. Uzunluğu ya da alanı sonlu olan bir küme iki parçaya ayrılır: bir parçanın hemen her yerde teğet düzlemi vardır, öteki parça ise doğrultuların büyük bölümünden bakıldığında neredeyse görünmezdir. İkinci yarı, alanı en küçük olan yüzeyleri bulur ve bunların küçük bir kümenin dışında pürüzsüz olduğunu ispatlar.

Bu araçlar başka birçok yerde de işe yarar. Koalan formülü ve sonlu çevreli kümeler, resimlerden gürültüyü gidermek için kullanılır. Çevre teorisi, izoperimetrik eşitsizliği bütün ölçülebilir kümeler için ispatlar. Doğrultulabilir kümeler ve yoğunlukları; tekil integrallerin, harmonik ölçünün ve fraktal kümelerin incelenmesine götürür. Min-max teorisi, eğri uzaylardaki minimal yüzeyleri varifoldlarla bulur.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- Hausdorff ölçüsüyle hesap yapmak ve bir ölçüyü yoğunluklar aracılığıyla onunla karşılaştırmak;
- Lipschitz dönüşümleri için alan formülünü ve koalan formülünü kullanmak;
- uzunluğu ya da alanı sonlu olan bir kümenin doğrultulabilir olup olmadığına karar vermek ve teğet düzlemlerini bulmak;
- sonlu çevreli bir kümenin, sınırının hemen hemen her noktasında bir normali olduğunu ispatlamak;
- $\mathbb{R}^n$ içinde izoperimetrik eşitsizliği ispatlamak ve ne zaman eşitlik olduğunu söylemek;
- Plateau problemini integral akımlarla çözmek ve bir yüzeyin alanının en küçük olduğunu bir kalibrasyonla ispatlamak;
- bir yüzeyin pürüzsüz olduğunu, küçük ölçeklerde bir düzleme uzaklığı için bir kestirimden yola çıkarak ispatlamak;
- çevresi en küçük olan kümelerin $\mathbb{R}^7$ içinde neden pürüzsüz olduğunu ve bunun $\mathbb{R}^8$ içinde neden geçerli olmadığını açıklamak.

## Bu kitap kimler için

Kitap, lisansüstü programın birinci ya da ikinci yılında olan ve N11 Eliptik Denklemler ile G4 Manifoldlar ciltlerini bitirmiş öğrenciler içindir. Evde çalışan yetişkinler de onu kullanabilir, çünkü her alıştırmanın bir çözümü ya da bir ipucu vardır. N33 Serbest Sınır Problemleri, N34 Minimal Yüzeyler ve Min-Max Teorisi, N46 Asimptotik Geometrik Analiz, N52 Harmonik Ölçü ve Doğrultulabilirlik ve G44 Minimal Yüzeyler ve Skaler Eğrilik bu kitaptan başlar.

Önceki kitapların şu parçalarına ihtiyacınız vardır.

- N6'dan: Bölüm 4-7'deki integral, Bölüm 9'daki Radon ve Nikodym teoremi, Bölüm 10'daki Vitali lemması ve Lebesgue teoremi. Ayrıca Bölüm 12'deki Radon ölçülerine ve Bölüm 13'teki Hausdorff ölçüsü ile boyutuna ihtiyacınız vardır.
- N11'den: Bölüm 1'deki zayıf türevler ve Lipschitz bölgeleri, Bölüm 2'deki Morrey ve Poincaré eşitsizlikleri ile kompaktlık teoremi. Bu kitabın 11 ve 12 numaralı bölümleri ayrıca Bölüm 6'daki Schauder kestirimlerini ve Bölüm 8'in özdeğerlerini kullanır. Bölüm 9'daki De Giorgi, Nash ve Moser teoremini ve Bölüm 11'deki minimal yüzey denklemini de kullanırlar.
- G4'ten: Bölüm 3'teki gömülü altmanifoldlar, Kısım 4.4'teki Sard teoremi, Bölüm 8'deki diferansiyel formlar ve Bölüm 9'daki Stokes teoremi. Kısım 10.2'deki homotopi formülü de kullanılır.
- A2'den: Bölüm 12'deki, bir vektör uzayının dış kuvvetleri.
- N7'den: Bölüm 7'deki zayıf ve zayıf yıldız yakınsama ve Bölüm 12'deki dağılımlar.
- N9'dan: Bölüm 3'teki harmonik fonksiyonlar ve Kısım 9.7'deki Rademacher teoremi.
- N3'ten: Kısım 10.3'teki Arzelà ve Ascoli teoremi.

Riemann geometrisine, varyasyonlar hesabına ya da tekil integrallere ihtiyacınız yoktur. G3 gibi, eğriler ve yüzeyler üzerine bir ders resimlerde yardımcı olur, ama hiçbir ispat onu kullanmaz. Önce @sec:n20-are-you-ready testini yapın. Test yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir, bu yüzden yanlış bir cevap size başlamadan önce ne okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve sayılarla verilen bir problem. Bu çoğu zaman çizebileceğiniz bir kümedir; örneğin piksellerden oluşan bir disk, bir Koch eğrisi ya da 120 derecelik açılarla buluşan üç doğru parçası.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Genel bir önerme önce tek bir küme üzerinde görülür. Sonra tanımlar, tam ispatlarıyla teoremler ve daha fazla örnek gelir. Uzun bir ispat, sözcüklerle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı gösterir.
5. Algoritmalar. Her bölüm, Go dilinde programlarıyla birlikte algoritmalar verir. Bir Cantor ölçüsünün yoğunluğu, bir resmin çevresi, bir doğrusal programla bulunan en küçük yüzey ve bir çeyrek düzlemde maliyeti en küçük olan eğri bunlara örnektir. Programlar, kitabın kaynağındaki `examples/N20` klasöründedir ve sayılarını kontrol eden testlerle birlikte gelir.
6. Lean. Lean, bir ispatın her adımını denetleyen bir bilgisayar programıdır. Kütüphanesi Mathlib'de Hausdorff ölçüsü, Besicovitch örtü teoremi ve Rademacher teoremi vardır. Doğrultulabilir kümeler, akımlar ve sonlu çevreli kümeler yoktur, bu yüzden bu kitabın teoremlerinin büyük bölümü hâlâ biçimsel bir ispat bekler. Her bölümde Lean ile bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmı birlikte ister. Üç yıldız (★★★) bir fikir ister ve bunların bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da bir ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları başka araçlar ya da kendilerine ait bir kitap ister. Besicovitch ve Federer'in izdüşümler üzerine teoremi ile Almgren'in daha yüksek koboyutlu yüzeyler üzerine teoremi bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Bu kitabın hiçbir ispatı onları kullanmaz.

Konu hızlı ilerliyor ve bazı cevaplar bu kitaptan daha genç. Yalnızca ön baskı olarak var olan bir sonuca burada iddia denir. Metin onun tarihini ve bir bağlantısını verir ve hiçbir hakemin onu denetlemediğini söyler. Bu kitabın hiçbir teoremi böyle bir iddia değildir ve hiçbir ispat böyle bir iddiayı kullanmaz.

## Nasıl okunur

Önce çizin. Bu kitabın her teoremi kümeler hakkındadır ve fikirlerinin büyük bölümü düzlemde görülebilir. Her teoreme üç soru sorun.

Birincisi, küçük bir ölçekte ne olur? Kümenin bir noktasını alın, çevresindeki küçük bir yuvarı birim yuvara büyütün ve yarıçapı 0'a götürün. Bu, noktada büyütmedir ve kitabın ana aracıdır. Pürüzsüz bir noktanın yakınında limit bir düzlemdir. Düzgünlük üzerine teoremler, karşıtının ne zaman geçerli olduğunu söyler.

İkincisi, sıfır ölçülü küme nerededir? Birçok önerme, Lebesgue ölçüsü ya da bir Hausdorff ölçüsü için “hemen hemen her noktada” geçerlidir. İstisna kümesinin boş olmadığı bir örnek bulun ve bu kümenin boyutunu bulun.

Üçüncüsü, bir limitten sonra ne ayakta kalır? Bu kitabın kullandığı limitlerde uzunluklar ve alanlar düşebilir, ama hiçbir zaman yukarı sıçramaz. Bu, alttan yarı sürekliliktir. Alanı en küçük olan bir yüzeyin varlığını verir. Kaybolan kütleyi arayın ve nereye gittiğini söyleyin.

Birkaç küme birçok bölümde yeniden karşınıza çıkar. Her yeni teoremi onlar üzerinde deneyin.

- Düzlemdeki dört köşeli Cantor kümesi. Uzunluğu pozitif ve sonludur ve teğet doğrusu yoktur.
- Uzunluğu sonsuz, boyutu 1 ile 2 arasında olan Koch eğrisi.
- Hemen hemen her noktada bir teğet düzlemi olan, bir Lipschitz fonksiyonunun grafiği.
- Yoğun bir dizinin noktaları çevresindeki, yarıçapları $2^{-j}$ olan yuvarların birleşimi. Çevresi sonludur ve topolojik sınırının hacmi pozitif olabilir.
- Bir noktada 120 derecelik açılarla buluşan üç doğru parçası.
- $\mathbb{R}^4$ ve $\mathbb{R}^8$ içindeki $|x| = |y|$ konisi.

## Gösterim

$\mathbb{R}^n$ uzaydır, $m$ onun içindeki bir kümenin boyutudur ve $s$, doğal sayı olması gerekmeyen bir boyuttur. $|E|$, bir $E$ kümesinin Lebesgue ölçüsüdür ve $\omega_n$, $\mathbb{R}^n$ uzayının birim yuvarının hacmidir. $B(x, r)$ açık yuvardır. “Pürüzsüz”, $C^\infty$ sınıfından demektir. Bir hiperyüzeyin boyutu $n - 1$'dir.

$\mathcal{H}^s$ Hausdorff ölçüsüdür. N6 onu, önünde bir sabit olmadan tanımladı. Bu kitap öne $\omega_s 2^{-s}$ sabitini koyar; burada $\omega_s = \pi^{s/2}/\Gamma(s/2 + 1)$ olur. O zaman $\mathcal{H}^n$, $\mathbb{R}^n$ üzerindeki Lebesgue ölçüsüdür ve $m$ boyutlu pürüzsüz bir yüzeyin $\mathcal{H}^m$ ölçüsü onun alanıdır. N6'nın sıfır ölçülü kümeler ya da boyut üzerine bir önermesi değişmez. İçinde bir sayı olan bir önerme bu çarpan kadar değişir ve metin bunu söyler.

$\mu \llcorner A$, bir ölçünün bir kümeye kısıtlamasıdır, yani $(\mu \llcorner A)(B) = \mu(A \cap B)$. $\Theta^s(\mu, x)$, bir ölçünün bir noktadaki yoğunluğudur. Küçük $r$ için $\mu(B(x, r))$ ile $\omega_s r^s$ değerlerini karşılaştırır. $\Theta$ harfinin üstündeki ya da altındaki bir yıldız, üst ya da alt yoğunluğu gösterir.

$P(E; U)$, $E$'nin $U$ açık kümesi içindeki çevresidir ve $P(E)$, $\mathbb{R}^n$ içindeki çevredir. $\partial^* E$ indirgenmiş sınırdır, yani sınırın, $E$'nin bir normalinin bulunduğu parçasıdır. $\nu_E$ normali $E$'nin dışına doğru bakar. Bazı kitaplar iç normali alır ve o zaman işaretler değişir.

$T$ bir akımdır, $\partial T$ onun sınırıdır ve $\mathbf{M}(T)$ onun kütlesidir. $V$ bir varifolddur ve $\lVert V \rVert$ onun ağırlığıdır. Ortalama eğrilik, asli eğriliklerin toplamıdır, ortalaması değildir. Bu yüzden $\mathbb{R}^3$ içindeki $r$ yarıçaplı kürenin ortalama eğriliği $2/r$ olur.

“N6, Kısım 13.3” gibi bir gönderme, N6'nın bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1-3, ölçüler ve dönüşümler hakkındadır. Bölüm 1, Hausdorff ölçüsünün hacimle uyuştuğunu ispatlar ve Besicovitch örtü teoremini içerir. Bölüm 2, bir Lipschitz fonksiyonunun hemen her yerde türevi olduğunu gösterir. Bölüm 3, bir görüntünün alanı ve düzey kümelerinin alanları için iki formül ispatlar.

Kesim II, Bölüm 4 ve 5, boyutu doğal sayı olan ve boyutu kesirli olan kümeleri inceler. Bölüm 4, hemen her yerde teğet düzlemi olan kümeleri bulur. Bölüm 5, Marstrand teoremini ispatlar: bir ölçünün, ölçüsü pozitif olan bir küme üzerinde $s$ boyutlu, pozitif ve sonlu bir yoğunluğu varsa, $s$ bir doğal sayıdır.

Kesim III, Bölüm 6 ve 7, çevre hakkındadır. Bölüm 6, herhangi bir ölçülebilir kümenin çevresini tanımlar ve De Giorgi yapı teoremini ispatlar. Bölüm 7, izoperimetrik eşitsizliği eşitlik durumuyla birlikte ispatlar.

Kesim IV, Bölüm 8-12, alanı en küçük olan yüzeyler hakkındadır. Bölüm 8 ve 9, akımlar teorisini kurar ve Plateau problemini çözer. Bölüm 10, varifoldları ve bir yüzeyin pürüzsüz parçasını bulan Allard teoremini içerir. Bölüm 11, bir en küçükleyenin tekil noktalarının küçük bir küme oluşturduğunu ispatlar. Bölüm 12, bu kümenin boyutunu hesaplar ve kilometre taşını ispatlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının kullandığı her kısmı içerir ve @fig:n20-chapter-graph içindeki resmin programı bunu kısım kısım kontrol eder. Bölüm 5, Bölüm 3 ve 4'ün sonuçlarını yalnızca onlarla karşılaştırma yapmak için ya da bir örnekte anar ve bir yol bu yerleri dışarıda bırakabilir.

- Kilometre taşına giden en kısa yol, ki bu aynı zamanda N33 Serbest Sınır Problemleri cildine giden yoldur: Kısım 1.2-1.8, 2.2, 2.3, 2.5-2.7, 3.2-3.6 ve 4.2-4.5. Sonra Kısım 6.2-6.9, 10.2-10.7, 11.1-11.7 ve 12.1-12.5 gelir.
- N34 Minimal Yüzeyler ve Min-Max Teorisi ile G44 Minimal Yüzeyler ve Skaler Eğrilik ciltlerine giden yol: aynı kısımlar ve Bölüm 8 ve 9.
- İzoperimetrik eşitsizlik, ki bu aynı zamanda N46 Asimptotik Geometrik Analiz cildine giden yoldur: Kısım 1.2-1.8, 2.2, 2.3, 2.5-2.7, 3.2-3.7 ve 4.2-4.5 ile Bölüm 6 ve 7.
- Boyut ve izdüşümler, ki bu aynı zamanda N52 Harmonik Ölçü ve Doğrultulabilirlik cildine giden yoldur: Bölüm 1-5.
- Akımlar ve Plateau problemi: Kısım 1.2-1.8, 2.2, 2.3, 2.5-2.7, 3.2-3.6, 4.2-4.5 ve 6.2-6.5 ile Bölüm 8 ve 9.
- Bir dönemlik bir ders: Kısım 1.1-1.8, 2.1-2.7, 3.1-3.7 ve 4.1-4.5, Bölüm 6 ve Kısım 7.1-7.5.
