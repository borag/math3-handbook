---
title: "Bu kitap nasıl kullanılır"
source: content/G7-algebraic-varieties/00-front/01-g7-how-to-use.md
source_hash: "69775817"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^3 + y^3 + z^3 + 1 = 0$ denklemi uzayda bir yüzey tanımlar. Yüzey kavislidir, ama doğrular içerir. $y = -x$ ve $z = -1$ koyun. O zaman sol taraf her $x$ için $x^3 - x^3 - 1 + 1 = 0$'dır, dolayısıyla bütün $(t, -t, -1)$ noktaları yüzeyin üzerindedir ve bir doğru oluşturur. Dört terim başka iki yolla daha eşleştirilebilir ve bu iki doğru daha verir. Gerçek sayılar üzerinde başka doğru yoktur.

Karmaşık sayılar üzerinde daha çok doğru vardır. $\omega$ ve $\omega'$, 1'in küpkökleri olsun. O zaman $y = -\omega x$, $z = -\omega'$ yine yüzey üzerinde bir doğrudur. $\omega$ ve $\omega'$ için dokuz seçim ve terimleri eşleştirmenin üç yolu vardır, dolayısıyla yüzeyin 27 doğrusu vardır. Şimdi denklemin katsayılarını biraz değiştirin. Yüzey bükülür ve doğrular yer değiştirir, ama projektif uzayda sayıları yine tam 27'dir. Cayley ve Salmon 1849'da, denklemi ne olursa olsun, her pürüzsüz kübik yüzeyin tam 27 doğrusu olduğunu ispatladı.

Bunu ispatlamak için, limitler değil yalnızca cebir varken “pürüzsüz” sözcüğünün ne anlama geldiğini bilmelisiniz. Sonsuzdaki noktaları eklemeli ve uzayın bütün doğrularını yeni bir varyetenin noktaları olarak ele almalısınız. Bir çözüm kümesinin boyutunu, çözümleri bilmeden önce de bilmelisiniz. Bu kitap bu araçları kurar ve teoremi Bölüm 11'de ispatlar. @fig:g7-chapter-graph, kitabın on iki bölümünü dört kesim hâlinde ve birbirlerine nasıl dayandıklarını gösterir.

::: figure fig:g7-chapter-graph {fig=g7-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla, dört kesimin çerçeveleri içinde. Boyalı Bölüm 1-5, 10 ve 11, dönüm noktasının ispatını içerir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine bir ok yoluyla ulaşılan her bölümü de kullanır; bu yüzden Bölüm 12, Bölüm 1-8'i kullanır. Bir bölüm çoğu zaman kullandığı bir bölümün yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Yalnızca başka hiçbir ok yolunun vermediği oklar çizilmiştir.
:::

## Neden okumalı

Bir polinom denklemleri sisteminin bir çözüm kümesi vardır ve bu küme geometrik bir nesnedir: bir noktalar kümesi, bir eğri, bir yüzey ya da daha yüksek boyutlu bir şey. Böyle bir kümeye varyete denir. Doğrusal cebir doğrusal denklemler hakkındaki her soruyu cevaplar, ama iki bilinmeyenli 3. dereceden tek bir denklem bile zor olabilir. Cebirsel geometri, çözüm kümesinin tamamının biçimini sorar. Kaç parçası vardır? Boyutu nedir? Nerede pürüzsüzdür? Noktalarını listeleyen bir formül var mıdır? Bir doğru içerir mi?

Yöntem, bir varyeteyi üzerindeki fonksiyonlar yoluyla incelemektir. Bir afin varyete üzerinde bu fonksiyonlar bir halka oluşturur ve A7 Değişmeli Cebir böyle halkalar hakkında güçlü teoremler ispatlamıştır. Bu kitap teoremleri geometriye dönüştürür. Bir asal ideal bir eğri ya da bir yüzey olur, bir yerelleştirme bir varyetenin küçük bir parçası olur ve Krull boyutu, gördüğünüz boyut olur. Hiçbir adım limit gerektirmez, dolayısıyla sonuçların çoğu cebirsel kapalı her cisim üzerinde, sonlu bir cismin cebirsel kapanışı üzerinde de geçerlidir. Birkaçı karakteristik üzerine bir koşul gerektirir ve metin bunu belirtir.

Kitabın dönüm noktası Cayley ve Salmon'un teoremidir: karmaşık projektif 3 boyutlu uzaydaki her pürüzsüz kübik yüzey tam 27 doğru içerir. İspat bütün doğruların uzayını, liflerin boyutu teoremini ve yüzeyin pürüzsüzlüğünü kullanır ve cebirsel kapalı her cisim üzerinde işler.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir denklem sistemi, onun ideali, noktalar kümesi ve fonksiyonlar halkası arasında geçiş yapmak;
- bir afin varyetenin projektif uzayda kapanışını almak ve sonsuzdaki noktalarını bulmak;
- bir rasyonel dönüşümün nerede tanımlı olduğuna karar vermek ve iki varyetenin birasyonel olduğunu ya da izomorf olmadığını ispatlamak;
- bir varyetenin boyutunu fonksiyon cisminden, liflerinden ve denklemlerinden bulmak;
- bir varyetenin tekil noktalarını ve bir düzlem eğrisinin bunların her birindeki teğet doğrularını bulmak;
- iki düzlem eğrisinin bir noktadaki kesişim sayısını hesaplamak ve Bézout teoremini kullanmak;
- bir düzlem eğrisinin cinsini hesaplamak ve kutupları verilmiş fonksiyonları Riemann-Roch teoremiyle bulmak;
- bir düzlem eğrisinin tekilliklerini noktaları patlatarak çözmek;
- verilen doğruları kesen doğruları saymak ve bir yüzey üzerindeki doğruları bulmak için Grassmann varyetesini kullanmak;
- pürüzsüz bir kübik yüzeyin 27 doğrusunu bulmak ve bunların hangilerinin kesiştiğini betimlemek;
- yapıştırmayla bir varyete kurmak ve şemalar dilinin ne eklediğini söylemek.

## Bu kitap kimin için

Kitap, A7 Değişmeli Cebir ve G1 Topoloji kitaplarını bitirmiş dördüncü sınıf üniversite öğrencileri içindir. Kendi başına, arkadaşlarıyla ya da bir çalışma grubunda öğrenen yetişkinler için de yazılmıştır. Sonraki kitaplardan yedisi bu kitaptan yola çıkar: G13 Şemalar, A11 Cebirsel Gruplar, G29 Tekillikler, A28 Tensör Rankı, A30 Salkım Cebirleri, C32 Yarı Tanımlı Programlama ve Kareler Toplamları ve F18 O-Minimallik ve Diofant Geometrisi.

Manifoldlara, demetlere, kategorilere, karmaşık analize ya da projektif geometriye ihtiyacınız yok. Önceki kitapların şu parçalarına ihtiyacınız var.

- A7'den: bu kitaba giden yolu. Bu, Bölüm 1-9, Kısım 10.1-10.3 ve Bölüm 11'dir. Bölüm 8 için Dedekind bölgeleri üzerine Kısım 10.4 ve 10.5'i de okuyun. Bu bölümler asal spektrumu, yerelleştirmeyi, tam genişlemeleri, Nullstellensatz'ı, Noether normalleştirmesini, Krull esas ideal teoremini, Hilbert fonksiyonlarını, ayrık değerleme halkalarını ve düzenli yerel halkaları verir.
- G1'den: Bölüm 1-4 ile Kısım 5.1 ve 5.2. Bunlar topolojileri, sürekli dönüşümleri, alt uzayları ve çarpımları, bağlantılı uzayları, kompakt uzayları ve Hausdorff uzaylarını verir.
- A5'ten: bir genişlemenin derecesi için Bölüm 1, resültant için Bölüm 2, ayrılabilir genişlemeler ve ilkel eleman teoremi için Bölüm 4. Sonlu cisimler için Kısım 5.1'i, diskriminant için Kısım 10.1'i, aşkınlık derecesi ve Lüroth teoremi için Bölüm 11'i de okuyun.
- A4'ten: Bölüm 1-7 ve 9-11. Bunlar idealleri ve bölüm halkalarını, polinom halkalarında tek türlü çarpanlara ayırmayı, Çin kalan teoremini, Smith ve Jordan normal biçimlerini ve ilk varyetelerle birlikte Hilbert taban teoremini verir.
- A6'dan: cebirlerin tensör çarpımları için Bölüm 5, bir modülün uzunluğu için Kısım 9.3 ve 9.4, Nakayama lemması için Kısım 12.3.
- A2'den: bölüm uzayları için Kısım 2.2, dual uzaylar için Kısım 3.1-3.4, kuadratik formlar için Bölüm 10. Tensör çarpımları için Bölüm 11'i, dış kuvvetler ve Plücker koordinatları için Kısım 12.1-12.5'i de okuyun.
- A3'ten: Bölüm 11 ve 12 için, onun Bölüm 4'ündeki grup etkileri.

Bu kitabın kapanışında A1, F1, F3, N1 ve N3 ile S22 dışındaki okul ciltleri de vardır. Önce @sec:g7-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten kısmı adlandırır; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler. @sec:g7-recall, kitabın önceki ciltlerden hatırlattıklarını listeler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bir eğri ya da bir yüzey hakkında, bölümün cevapladığı bir soru.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Yeni bir fikir önce, çizebileceğiniz bir eğri ya da bir yüzey üzerinde görülür. Sonra tanımlar, tam ispatlı teoremler ve daha fazla örnek gelir. Uzun bir ispat, numaralı adımlardan oluşan planıyla başlar ve ispat bu planı izler. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler, beş noktadan geçen konik, iki eğrinin kesişim sayısı, bir tekil noktanın patlatmalarının ağacı ve bir kübik yüzeyin sonlu bir cisim üzerindeki doğrularıdır. Programlar kitabın kaynağındaki `examples/G7` klasöründedir; yanlarındaki testler sayılarını kontrol eder.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de Nullstellensatz, Krull boyutu, düzenli yerel halkalar ve şemalar vardır. Düzlem eğrileri için Bézout teoremi, Riemann-Roch teoremi ve kübik yüzeyler yoktur, dolayısıyla bu kitabın birçok teoremi hâlâ biçimsel bir ispat bekliyor. Her bölümde Lean ile bir alıştırma vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, cevapları bölümün sonunda.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bazıları klasik makalelerden ve kitaplardandır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları sonraki kitapların araçlarını gerektirir. Hironaka'nın tekilliklerin çözülmesi üzerine teoremi ve Lang ile Weil'in sonlu bir cisim üzerindeki noktaların sayısı üzerine teoremi bunların ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Üç bölüm, başlığı “Bağlantı” ile başlayan bir kısımla biter. Bu kısım, bölümün kapanışın dışındaki bir kitapla nerede buluştuğunu gösterir. Bu kitaplar G4 Manifoldlar, G6 Riemann Yüzeyleri ve G13 Şemalar'dır. Bu kitabın sonraki hiçbir kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okunur

İspatlar bu kitabın asıl içeriğidir. Her ispatı kurşun kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Her eğrinin ve yüzeyin gerçek noktalarını çizin ve sonra resmin neyi gizlediğini sorun. $x^2 + y^2 = 1$ çemberi ile $x^2 + y^2 = -1$ eğrisi, ikincisinin hiç noktasının olmadığı $\mathbb{R}$ üzerinde farklı görünür. $\mathbb{C}$ üzerinde bir koordinat değişikliği birini ötekine dönüştürür. Bir resim sonsuzdaki noktaları da gizler ve karakteristik 2 ya da 3'te yanlış bir şey düşündürebilir. Metin her seferinde neyin eksik olduğunu söyler.

Birkaç varyete birçok bölümde geri gelir. Her yeni tanımı ve her teoremi onlar üzerinde test edin.

- Orijinde kendisini kesen $y^2 = x^3 + x^2$ düğümlü kübiği ve orada sivri bir noktası olan $y^2 = x^3$ sivri noktalı kübiği. İkisi de tek bir parametrenin polinomlarıyla verilir.
- $y^2 = x^3 - x$ kübiği. 2'den farklı karakteristikte pürüzsüzdür ve Bölüm 3, bu eğrinin noktalarının tek bir parametrenin rasyonel fonksiyonlarıyla listelenemeyeceğini ispatlar.
- Burulmuş kübik: uzayda $(t, t^2, t^3)$ noktalarının, sonsuzdaki tek bir noktayla birlikte oluşturduğu eğri.
- $xz = y^2$ konisi: tek bir tekil noktası olan bir yüzey.
- Projektif 3 boyutlu uzayda, iki doğru ailesi taşıyan $xw = yz$ kuadriği.
- $x^3 + y^3 + z^3 + w^3 = 0$ Fermat kübik yüzeyi: ilk sayfanın yüzeyi, sonsuzdaki noktalarıyla birlikte. Karakteristik 3 olmadığında pürüzsüzdür.

İki yolla hesap yapın. Bu kitabın birçok önermesi bir sayımdır ve bir program onları sonlu bir cisim üzerinde kontrol edebilir. $q$ elemanlı cisim üzerindeki projektif düzlemin $q^2 + q + 1$ noktası, rankı 3 olan bir koniğin $q + 1$ noktası vardır. 7 elemanlı cisim üzerindeki Fermat kübik yüzeyinin 27 doğrusunun hepsi ve 99 noktası vardır. Bölümün programını çalıştırmadan önce küçük bir durumu elle yapın.

## Gösterim

$k$ taban cismidir. Karakteristiği ne olursa olsun cebirsel kapalıdır ve karakteristik üzerine bir koşul gerektiren bir önerme bunu söyler. $\mathbb{F}_q$, $q$ elemanlı sonlu bir cisimdir. $\mathbb{A}^n$ ve $\mathbb{P}^n$, $k$ üzerinde $n$ boyutlu afin ve projektif uzaydır ve $[x_0 : \dots : x_n]$, $\mathbb{P}^n$'nin bir noktasıdır. P1 Olasılık, $\mathbb{P}$'yi bir olasılık için kullanır; bu, burada geçmez. $S$, $k[x_0, \dots, x_n]$ polinom halkasıdır ve $S_d$, derecesi $d$ olan formlarının, yani her teriminin derecesi $d$ olan polinomların uzayıdır. A7, $S$'yi çarpımsal bir küme için kullanır.

$V(J)$, bir $J$ idealinin sıfırlarının kümesi, $I(X)$ ise bir $X$ noktalar kümesinin idealidir. A4'teki gibi, bir varyete bir sıfırlar kümesidir ve birkaç bileşeni olabilir. Bu yüzden “indirgenemez” her gerektiğinde yazılır. $k[X]$, bir $X$ afin varyetesi üzerindeki polinom fonksiyonlarının halkası, $k(X)$ ise indirgenemez bir varyete üzerindeki rasyonel fonksiyonların cismidir. $\mathcal{O}_X(U)$, bir $U$ açık kümesi üzerindeki regüler fonksiyonların halkasıdır, $\mathcal{O}_{X, p}$, $p$ noktasındaki yerel halkadır ve $\mathfrak{m}_p$ onun maksimal idealidir. $\varphi^*$, bir $\varphi$ morfizması boyunca fonksiyonların geri çekmesidir. $T_pX$, G4'teki sembolle, $p$'deki teğet uzaydır.

Düzlem eğrileri için $F$ ve $G$ formlardır, $f$ ve $g$ ise bunların düzlemin bir afin parçası üzerinde verdiği polinomlardır. $m_p(F)$, bir eğrinin $p$'deki katlılığıdır ve $i_p(F, G)$, iki eğrinin $p$'deki kesişim sayısıdır. Bölüm 8 ve 9'da $g$, bir eğrinin cinsidir. $D$, bir eğri üzerinde bir bölendir, $\deg D$ onun derecesi, $L(D)$ onun fonksiyonlar uzayı ve $l(D)$ bu uzayın boyutudur. Bu iki bölümde $K$, G6'daki gibi, bir kanonik bölendir. Daha önceki bazı bölümlerde $K$ bir cisimdir. $E$, bir patlatmanın istisnai eğrisidir. $\mathrm{Gr}(r, n)$, $k^n$'nin boyutu $r$ olan alt uzaylarının Grassmann varyetesidir, dolayısıyla $\mathbb{P}^3$'ün doğruları $\mathrm{Gr}(2, 4)$'ü oluşturur. Bölüm 11'de $a_i$, $b_i$ ve $c_{ij}$, 27 doğrudur. “A7, Kısım 1.5” gibi bir gönderme A7'nin bir kısmına işaret eder.

## Dört kesim

Kesim I, yani Bölüm 1-3, varyeteler ve dönüşümler hakkındadır. Bölüm 1 Nullstellensatz'ı idealler ile noktalar kümeleri arasında bir sözlük olarak okur ve polinom dönüşümlerinin, fonksiyon halkalarının homomorfizmalarıyla aynı şey olduğunu gösterir. Bölüm 2 sonsuzdaki noktaları ekler ve projektif varyeteleri kurar. Bölüm 3 morfizmaları ve rasyonel dönüşümleri tanımlar ve bir projektif varyetenin görüntüsünün kapalı olduğunu ispatlar.

Kesim II, yani Bölüm 4 ve 5, boyut ve pürüzsüzlük hakkındadır. Bölüm 4 boyutları birkaç yolla hesaplar ve liflerin boyutu teoremini ispatlar. Bölüm 5 teğet uzayı cebirle tanımlar ve bir varyetenin çoğu noktasının pürüzsüz olduğunu ve genel bir hiperdüzlemin pürüzsüz bir projektif varyeteyi pürüzsüz bir varyetede kestiğini ispatlar.

Kesim III, yani Bölüm 6-9, eğriler hakkındadır. Bölüm 6 bir düzlem eğrisinin noktalarını sınıflandırır ve büküm noktalarını, yani teğet doğrunun eğriyi ikiden çok kez kestiği noktaları bulur. Bölüm 7 iki düzlem eğrisinin ortak noktalarını sayar ve Bézout teoremini ispatlar. Bölüm 8 bir eğri üzerindeki bir fonksiyonun hangi sıfırları ve kutupları olabileceğini sorar ve Riemann-Roch teoremini ispatlar. Bölüm 9 bir noktanın yerine ondan geçen yönlerin kümesini koyar ve bunu bir eğrinin tekil noktalarını gidermek için kullanır.

Kesim IV, yani Bölüm 10-12, doğrular, yüzeyler ve yapıştırma hakkındadır. Bölüm 10 uzayın bütün doğrularından bir varyete yapar ve genel konumdaki dört doğruyu tam iki doğrunun kestiğini ispatlar. Bölüm 11 dönüm noktasını ispatlar. Sonra pürüzsüz bir kübik yüzeyin, altı noktada patlatılmış düzlem olduğunu gösterir ve 27 doğrunun, mertebesi $51\,840$ olan simetri grubunu bulur. Bölüm 12 varyeteleri, çevrelerinde bir uzay olmadan, yapıştırmayla tanımlar ve şemalar teorisinin başladığı yerde biter.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının kullandığı her kısmı içerir ve @fig:g7-chapter-graph resminin programı bunu kısım kısım kontrol eder.

- Dönüm noktası: Bölüm 1 ve 2, Kısım 3.1-3.7, 4.1-4.7 ve 5.1-5.6. Bunlardan sonra Kısım 10.1-10.5 ve 11.1-11.4'ü okuyun.
- G13 Şemalar'a giden yol: Bölüm 1-8, Kısım 9.1-9.4 ve Bölüm 12.
- A11 Cebirsel Gruplar'a giden yol: Bölüm 1-5 ve Kısım 8.1, 8.2, 10.1-10.4, 10.6 ve 12.1-12.7. Kısım 8.2'de pürüzsüz düzlem eğrilerinin örneklerini atlayın. Bunlar Kısım 6.4 ve 7.5'i kullanır ve bu yoldaki hiçbir şey bunları gerektirmez.
- G29 Tekillikler'e giden yol: Bölüm 1-9.
- A28, A30 ve C32'ye giden yol: Kısım 6.1-6.4, 7.1-7.4 ve 7.7 ile birlikte Bölüm 1-5 ve 10.
- Bir dönemlik ders: Bölüm 1-7, sonra Kısım 10.1-10.5 ve 11.1-11.4.
