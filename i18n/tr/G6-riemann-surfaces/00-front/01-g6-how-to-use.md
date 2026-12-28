---
title: "Bu kitap nasıl kullanılır"
source: content/G6-riemann-surfaces/00-front/01-g6-how-to-use.md
source_hash: "55b7fdaf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karekökün, düzlemin 0 dışındaki her noktasında iki değeri vardır ve bunlardan birinin hiçbir sürekli seçimi 0'ın çevresindeki bir ilmek üzerinde işlemez. Düzlemin iki kopyasını alın, her birini pozitif gerçek eksen boyunca kesin ve her kesimin üst kenarını ötekinin alt kenarına yapıştırın. Elde ettiğiniz yüzey üzerinde $\sqrt{z}$'nin her noktada yalnız bir değeri vardır ve holomorftur. Riemann'ın 1851'deki fikri buydu: birçok değeri olan bir fonksiyon, başka bir yüzey üzerinde yalnız bir değeri olan bir fonksiyondur. $y^2 = x^5 - 1$ eğrisi aynı yolla, $x$-düzleminin üzerinde, $x^5 = 1$'in beş kökünde ve $\infty$'da buluşan iki yapraklı bir yüzey verir. Bölüm 2 onun cinsini Riemann-Hurwitz formülüyle sayar: $2g - 2 = 2 \cdot (-2) + 6$, dolayısıyla $g = 2$. Bölüm 3 onun üzerinde iki holomorf diferansiyel, $dx/y$ ve $x \, dx/y$'yi bulur; Bölüm 4 ise cinsi $g$ olan kompakt bir yüzeyin bunlardan tam $g$ tane taşıdığını ispatlar. Tek kutbu $\infty$'da ve mertebesi en çok 3 olan fonksiyonlar $a + bx$'lerdir ve Bölüm 6'nın Riemann-Roch teoremi bu sayıyı cinsten öngörür. Bütün kitabın yöntemi aynıdır: çizebileceğiniz bir yüzey üzerinde yeni bir nesne hesaplayın, sonra onu her kompakt yüzeyde veren teoremi ispatlayın. @fig:g6-chapter-graph içindeki resim, kitabın on bölümünü dört kesim hâlinde ve birbirlerine nasıl dayandıklarını gösteriyor.

::: figure fig:g6-chapter-graph {fig=g6-front-chapter-graph width=0.95}
Bu kitabın on bölümü, kısa başlıklarıyla, dört kesimin çerçeveleri içinde. Boyalı Bölüm 1-6 çekirdektir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine bir ok yoluyla ulaşılan her bölümü de kullanır; bu yüzden Bölüm 10, Bölüm 1-6 ve 9'u kullanır. Bir bölüm çoğu zaman kullandığı bir bölümün yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Yalnızca başka hiçbir ok yolunun vermediği oklar çizilmiştir.
:::

## Neden okumalı

N5 Karmaşık Analiz, düzlemin açık kümeleri üzerinde çalışır. N5'in birçok fonksiyonu orada doğal biçimde yaşamaz: $\sqrt{z}$ ve $\log z$'nin birçok değeri vardır, N5, Bölüm 13'ün eliptik fonksiyonları ise bir simit üzerindeki fonksiyonlardır. Riemann yüzeyi, üzerinde karmaşık analizin işlediği bir yüzeydir, çünkü haritaları holomorf dönüşümlerle değişir. Kompakt bir Riemann yüzeyi üzerinde analiz, G5'in topolojisiyle ve polinomların cebiriyle buluşur. Holomorf diferansiyellerin sayısı, G5'in topolojiyle tanımladığı cinstir. Kitabın dönüm noktası olan Riemann-Roch teoremi, kutupları verilmiş meromorf fonksiyonları cinsten ve kutupların derecesinden sayar. Bunun sonucu, her kompakt Riemann yüzeyinin, projektif uzayda bir polinom denklemleri kümesinin eğrisi olmasıdır. Jacobi varyetesi, yüzeyin içinde bulunduğu $g$ boyutlu kompakt bir karmaşık tordur. Uniformizasyon teoremi her Riemann yüzeyinin kürenin, düzlemin ya da diskin bir bölüm uzayı olduğunu gösterir, bu yüzden çoğu yüzey eğriliği $-1$ olan bir metrik taşır.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- haritalardan, bir düzlem eğrisinden ya da cebirsel bir fonksiyondan bir Riemann yüzeyi kurmak ve kompakt olup olmadığına karar vermek;
- holomorf bir dönüşümün derecesini ve dal noktalarını, bir yüzeyin cinsini de Riemann-Hurwitz formülüyle hesaplamak;
- hipereliptik bir yüzeyin ya da pürüzsüz bir düzlem eğrisinin holomorf diferansiyellerinin bir tabanını yazmak ve rezidüleri ve periyotları hesaplamak;
- kompakt bir Riemann yüzeyinin neden sabit olmayan meromorf fonksiyonlar taşıdığını, harmonik diferansiyeller ve Hodge ayrışımı yoluyla açıklamak;
- fonksiyonların ve diferansiyellerin bölenlerini, $L(D)$ uzaylarını ve bir yüzeyin doğrusal bir sistemle projektif uzaya dönüşümünü hesaplamak;
- Riemann-Roch teoremini ve Serre dualitesini ifade edip ispatlamak ve bunları Weierstrass noktalarını bulmak için kullanmak;
- bir periyot matrisi hesaplamak, Jacobi varyetesini kurmak ve derecesi 0 olan bir bölenin bir fonksiyonun böleni olup olmadığına Abel teoremiyle karar vermek;
- kompakt bir Riemann yüzeyini projektif uzaya gömmek, fonksiyon cismini bulmak ve kanonik eğrisini hesaplamak;
- uniformizasyon teoremini ifade etmek ve Riemann yüzeylerini evrensel örtülerine göre ayırmak;
- bir Fuchs grubunun bir temel bölgesini bulmak ve bir modüler eğrinin cinsini, eliptik noktalarını ve sivri uçlarını hesaplamak.

## Bu kitap kimin için

Kitap, N5 Karmaşık Analiz, G4 Manifoldlar ve G5 Cebirsel Topoloji kitaplarını bitirmiş dördüncü sınıf üniversite öğrencileri içindir. Üniversite dışında, arkadaşlarıyla ya da bir çalışma grubunda çalışan yetişkinler için de yazılmıştır. Sonraki üç kitap bu kitaptan yola çıkar: G15 Karmaşık Geometri, G31 Hiperbolik 3-Manifoldlar ve T7 Modüler Formlar. Kitabın sonundaki @sec:g6-where-next her birinin bu kitaptan ne aldığını söyler.

N5'ten on üç bölümün hepsine ihtiyacınız var. N5'in bu kitaba giden yolu, çekirdeğini, yani Bölüm 1-6'yı ve Kısım 8.6 ile birlikte Bölüm 9-13'ü adlandırır. Bu kitap Bölüm 7 ve 8'in geri kalanını da kullanır. Bölüm 7, Bölüm 1 ve 2 için argüman ilkesini, holomorf bir dönüşümün $z \mapsto z^k$ yerel biçimini ve açık dönüşüm teoremini verir. Bölüm 8, Bölüm 4 ve 9 için ortalama değer özelliğini, maksimum ilkesini, Poisson formülünü, diskte Dirichlet problemini ve Harnack ilkesini verir. N5, Bölüm 9; Bölüm 1, 9 ve 10 için Möbius dönüşümlerini ve diskin ve yarı düzlemin otomorfizmalarını verir. Bölüm 10, uniformizasyonun ispatı için Riemann dönüşüm teoremini verir. Bölüm 11, Kısım 6.3 için Mittag-Leffler teoremini verir. Bölüm 12, Bölüm 1 için analitik devamı ve monodromi teoremini, Kısım 7.7 için teta fonksiyonunu verir. Bölüm 13, hemen hemen her bölüm için $\mathbb{C}/\Lambda$ simidini, $\wp$ fonksiyonunu, modüler grubu ve $j$-değişmezini verir.

G4'ten çekirdek yoluna, yani Kısım 10.1-10.4 ile birlikte Bölüm 1-5 ve 7-9'a, ayrıca iki parçaya daha ihtiyacınız var. Bölüm 6, Bölüm 5'in doğru demetleri için vektör demetlerini geçiş fonksiyonlarıyla birlikte verir. Kısım 10.7, Kısım 3.5'in periyotları ve Kısım 4.5'in Hodge ayrışımı için de Rham teoremini verir. Kısım 2.4, her pürüzsüz manifoldun bir üçgenlemesi olduğu teoremini de kullanır; G4 bunu Kısım 4.8'de belirtir. G5'ten bu kitaba giden yoluna ihtiyacınız var: Bölüm 1-8, Kısım 9.1-9.5 ve 10.1-10.3 ve Bölüm 11. Bu yol örtü uzaylarını, kapalı yüzeylerin sınıflandırılmasını ve bir yüzeyin birinci homolojisini kesişim formuyla birlikte verir.

Bu kitabın kapanışında A1-A4, F1, F3, G1, N1, N2 ve N3 ile okul ciltleri de vardır. N2'den, Kısım 1.6'nın düzlem eğrileri için kapalı fonksiyon teoremine ve Kısım 7.6 için ters fonksiyon teoremine ihtiyacınız var; ikisi de N2, Bölüm 8'dedir. G1'den, Kısım 2.7'nin bölüm uzayları için Kısım 3.5'teki yörünge uzayına ihtiyacınız var. N3'ten, Kısım 4.3'ün karesi integrallenebilir formları için Kısım 3.5'teki, bir metrik uzayın tamlanmasına ihtiyacınız var. A3'ten, Bölüm 5'in bölenleri için Kısım 8.2'deki serbest Abel gruplarına ihtiyacınız var. Bölüm 8'in fonksiyon cisimleri için A4'ten Kısım 3.5'teki kesirler cismine, A2'den ise Kısım 1.7'deki bir cisim genişlemesinin derecesine ihtiyacınız var.

Önce @sec:g6-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten N5, G4 ya da G5 kısmını adlandırır; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün cevapladığı bir soru.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım, üzerinde elle hesap yapabileceğiniz bir yüzeyle başlar. Sonra tanımları, tam ispatlı teoremleri ve daha fazla örneği verir. Riemann-Roch teoreminin ya da uniformizasyonun ispatı gibi uzun bir ispat, numaralı adımlardan oluşan planıyla başlar ve ispat bu planı izler. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler, $F(x, y) = 0$'ın bir kökünün bir yol boyunca devamı, bir yüzeyin monodromisinden cinsi ve $X_0(N)$ modüler eğrisinin cinsidir. Programlar kitabın kaynağındaki `examples/G6` klasöründedir; yanlarındaki testler, programların bulduğu sayıları elle hesaplayabileceğiniz değerlerle karşılaştırır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de karmaşık manifoldlar, örtü dönüşümleri, üst yarı düzlem ve modüler grup vardır. Riemann-Roch teoremi yoktur. Bu kitabın birçok tanımı ve teoremi Mathlib'deki adlarına bağlanmıştır ve her bölümde Lean ile bir alıştırma vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, cevapları bölümün sonunda.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımı ister. Üç yıldız (★★★) bir fikir ister ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bazıları klasik makalelerden ve kitaplardandır. Her alıştırmanın bölümün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları uzundur ya da sonraki kitapların araçlarını ister. Örnekler: her Riemann yüzeyinin sayılabilir bir tabanı olduğunu söyleyen Radó teoremi, Riemann'ın sıfır olma teoremi ve projektif uzaydaki analitik kümeler üzerine Chow teoremi. Metin bunların her birini işaretler, ispatının nerede bulunacağını söyler ve örnekler üzerinde kontrol eder. Çoğu bölüm, başlığı “Bağlantı” ile başlayan bir kısımla biter. Bu kısım, bölümün kapanışın dışındaki bir kitapla nerede buluştuğunu gösterir: G2 Klasik Geometri, G3 Eğriler ve Yüzeyler, N7 Fonksiyonel Analiz, A5 Galois Teorisi, F6 Kategori Teorisi ya da T4 Eliptik Eğriler. Bu kitabın sonraki hiçbir kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okunur

İspatlar bu kitabın asıl içeriğidir. Her ispatı kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Bir teoremi okumadan önce hesap yapın. Beş yüzey her bölümde geri gelir ve her yeni nesne önce onların üzerinde hesaplanır.

- $z$ ve $1/z$ iki haritasıyla $\mathbb{P}^1$ Riemann küresi. Cinsi 0'dır ve meromorf fonksiyonları rasyonel fonksiyonlardır.
- Bir $\Lambda$ kafesinin $\mathbb{C}/\Lambda$ simidi. Cinsi 1'dir, holomorf diferansiyeli $dz$'dir ve fonksiyonları N5'in eliptik fonksiyonlarıdır.
- $x$-düzleminin üzerinde iki yapraklı $y^2 = x^5 - 1$ yüzeyi. Cinsi 2'dir, holomorf diferansiyelleri $dx/y$ ve $x \, dx/y$'dir, kutupları yalnızca $\infty$'da olan fonksiyonlar ise $x$ ve $y$'nin polinomlarıdır.
- Projektif düzlemdeki $x^3 y + y^3 z + z^3 x = 0$ Klein kuartiği. Cinsi 3'tür, 168 otomorfizması ve 24 Weierstrass noktası vardır ve onu hiperbolik düzlemin 24 yedigeni döşer.
- $x^d + y^d = z^d$ Fermat eğrileri. Derecesi $d$ olan eğrinin cinsi $(d - 1)(d - 2)/2$'dir, dolayısıyla $d = 3$ bir simit, $d = 4$ ise cinsi 3 olan bir yüzey verir.

Her bölüm kendi nesnesini, Bölüm 2'deki cinsten Bölüm 10'daki yedigenlerle döşemeye kadar, bu beşi üzerinde hesaplar. Cevaplar kısadır. $y^2 = x^5 - 1$ üzerinde $L(n\infty)$ uzayının tabanı, $j \leq 1$ ve $2i + 5j \leq n$ olan $x^i y^j$'lerdir, dolayısıyla $l(3\infty) = 2$'dir ve $\infty$'daki 1 ve 3 kutup mertebeleri eksiktir. Genel bir teoremi okumadan önce onu beşinden birinde kontrol edin. Sonra genel ispatın, örneğin göstermediği neyi yapması gerektiğini sorun. Metin de aynısını yapar.

Yaprakları çizin. Bu kitabın çoğu yüzeyi, yaprakların buluştuğu dallanma noktalarıyla küreyi birkaç kez örter. Düzlemdeki dal değerlerini, aralarındaki kesimleri ve kesimlerin üzerindeki yaprakları çizin. Her dal değerinin çevresinde küçük bir ilmeği izleyin ve yaprakları nasıl permüte ettiğini yazın. Bu permütasyonlar cinsi, periyotları ve kanonik homoloji tabanını verir.

Küçük bir durumu elle yaptıktan sonra bölümün programını çalıştırın. Bölüm 8'in programı $y^2 = x^5 - 1$ bağıntısını, $\infty$'daki kutup mertebesi en çok 10 olan ve boyutu 9 olan bir uzayda bulunan on tane $x^i y^j$ tek terimlisinden yeniden bulur. Bölüm 10'un programı $X_0(N)$'nin cinsinin $N = 1$'den 10'a kadar ve 12, 13, 16, 18 ve 25 için 0, $N = 11$ için 1 olduğunu bulur.

## Gösterim

$X$ ve $Y$ Riemann yüzeyleridir, tanım gereğince bağlantılıdır ve $g(X)$ ya da $g$, kompakt olanın cinsidir. $\mathbb{P}^1$, N5'in $\hat{\mathbb{C}}$ yazdığı Riemann küresi, $\mathbb{P}^n$ karmaşık projektif uzaydır. $\mathbb{C}/\Lambda$, bir $\Lambda$ kafesinin simididir. $\mathbb{D}$ birim disk, $H$ ise $\operatorname{Im} z > 0$ üst yarı düzlemidir. G4, bu kitabın kullanmadığı kapalı bir yarı uzay için $\mathbb{H}^n$ yazar. Bir $f$ meromorf fonksiyonu ve bir $p$ noktası için $\operatorname{ord}_p f$, $f$'nin $p$'deki mertebesidir ve $e_p$, holomorf bir dönüşümün $p$'deki katlılığıdır. $\partial$ ve $\bar\partial$, $d$ dış türevinin $(1, 0)$ ve $(0, 1)$ tipindeki parçalarıdır ve $\star$, 1-formlar üzerindeki yıldız operatörüdür. $\operatorname{Res}_p \omega$, bir $\omega$ meromorf diferansiyelinin $p$'deki rezidüsüdür. N5 bir fonksiyonun rezidüsü için $\operatorname{Res}(f, a)$ yazar; bu, burada $\operatorname{Res}_a f(z) \, dz$'dir.

$\operatorname{div} f$ bir fonksiyonun ya da bir diferansiyelin böleni, $\deg D$ bir $D$ böleninin derecesidir ve $D \geq 0$, $D$'nin negatif katsayısı olmadığını söyler. $L(D)$, $\operatorname{div} f + D \geq 0$ olan $f$ meromorf fonksiyonlarının uzayıdır ve $l(D)$ onun boyutudur. $K$ kanonik bir bölendir, yani meromorf bir diferansiyelin bölenidir. $|D|$, $D$'nin tam doğrusal sistemi ve $\varphi_D$, onun projektif uzaya dönüşümüdür. $O(D)$, $D$'nin doğru demetidir. $H^1(D)$, Kısım 6.3'teki Laurent kuyruklarının global fonksiyonlar modülündeki uzayıdır ve $h^1(D)$ onun boyutudur. $\operatorname{Jac} X$, $X$'in Jacobi varyetesi, $A$ Abel-Jacobi dönüşümü, $\operatorname{Sym}^g X$ simetrik kuvvet ve $\theta(z, Z)$ bir $Z$ periyot matrisinin Riemann teta fonksiyonudur. Cins 1 iken bu, N5'in teta fonksiyonudur. $\operatorname{PSL}(2, \mathbb{R})$, $H$'nin Möbius dönüşümlerinin grubu, $\Gamma_0(N)$ ve $\Gamma(N)$, $\operatorname{PSL}(2, \mathbb{Z})$'nin kongrüans alt grupları, $X_0(N)$, $\Gamma_0(N)$'nin modüler eğrisi ve $j$, $j$-değişmezidir. “G5, Kısım 11.6” gibi bir gönderme G5'in bir kısmına işaret eder. Önceki bir kitabın numaralı bir ifadesi aynı biçimde, önce kitabın adı yazılarak anılır: “N5, Teorem” ve numarası.

## Dört kesim

Kesim I, yani Bölüm 1 ve 2, yüzeyler ve dönüşümler hakkındadır. Bölüm 1 Riemann yüzeylerini haritalarla tanımlar, beş ana örnek yüzeyi kurar ve holomorf bir dönüşümün $z \mapsto z^k$ yerel biçiminde olduğunu, dolayısıyla kompakt yüzeylerin sabit olmayan bir dönüşümünün örten olduğunu ispatlar. Bölüm 2 böyle bir dönüşümün derecesini sayar, Riemann-Hurwitz formülünü ispatlar ve her ana örnek yüzeyin cinsini bulur. Riemann varlık teoremini ve otomorfizmalar için Hurwitz'in $84(g - 1)$ sınırını da ispatlar.

Kesim II, yani Bölüm 3-6, formlar ve Riemann-Roch teoremi hakkındadır. Bölüm 3 holomorf ve meromorf diferansiyelleri, periyotları ve rezidüleriyle birlikte inceler. Bölüm 4 bir yüzey üzerinde Hodge ayrışımını ispatlar ve ondan, cinsi $g$ olan kompakt bir yüzeyin $g$ holomorf diferansiyeli ve birçok meromorf fonksiyonu olduğunu bulur. Bölüm 5 bölenleri, $L(D)$ uzaylarını ve doğru demetlerini tanımlar ve bir yüzeyi doğrusal bir sistemle projektif uzaya gönderir. Bölüm 6 Serre dualitesini ve Riemann-Roch teoremini ispatlar ve Weierstrass noktalarını bulur.

Kesim III, yani Bölüm 7 ve 8, Jacobi varyeteleri ve eğriler hakkındadır. Bölüm 7 periyot matrisini ve Jacobi varyetesini kurar, Abel teoremini ve Jacobi ters çevirmesini, teta fonksiyonuyla birlikte, ispatlar. Bölüm 8 her kompakt yüzeyi büyük dereceli bir bölenle projektif uzaya gömer, görüntünün pürüzsüz bir cebirsel eğri olduğunu gösterir ve kompakt yüzeyleri meromorf fonksiyonlarının cisimleriyle eşler.

Kesim IV, yani Bölüm 9 ve 10, uniformizasyon hakkındadır. Bölüm 9 basit bağlantılı her Riemann yüzeyinin $\mathbb{P}^1$, $\mathbb{C}$ ya da $\mathbb{D}$ olduğunu Perron yöntemiyle ispatlar ve her yüzeyi bunlardan birinin bölüm uzayı olarak bulur. Bölüm 10 Fuchs gruplarını temel bölgeleri yoluyla inceler, Poincaré'nin çokgen teoremini kompakt çokgenler için ispatlar ve modüler eğrilerin cinsini hesaplar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve çekirdekten sonraki yolların çoğu sonraki bir kitaba çıkar. Her yol, kısımlarının kullandığı her kısmı içerir.

- Çekirdek, her okur için: Bölüm 1-6.
- Dönüm noktasına ve onun sonucuna giden yol: çekirdek, sonra Bölüm 7 ve 8. Yalnızca eğrileri isteyen bir okur, çekirdekten sonra Kısım 8.1-8.6'yı okuyabilir.
- G15 Karmaşık Geometri'ye giden yol: Bölüm 1-8.
- G31 Hiperbolik 3-Manifoldlar'a giden yol: Bölüm 1-5, Kısım 6.1-6.5 ve Bölüm 9 ve 10.
- T7 Modüler Formlar'a giden yol: çekirdek, sonra Bölüm 9 ve 10.
- Bir dönemlik ders: çekirdek ve Kısım 8.1-8.4, Bölüm 9 da bir proje olarak.
