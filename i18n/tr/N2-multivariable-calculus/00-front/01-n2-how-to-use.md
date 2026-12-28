---
title: Bu kitap nasıl kullanılır
source: content/N2-multivariable-calculus/00-front/01-n2-how-to-use.md
source_hash: "506c9938"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birim yuvarın hacmi doğru üzerinde 2, düzlemde $\pi$, uzayda $\frac43 \pi$'dir. $\mathbb{R}^5$'te hacmi yaklaşık $5.264$'tür ve oradan sonra düşer: $\mathbb{R}^{20}$'de yaklaşık $0.0258$'dir. Bütün köşeleri yarıçapı 1 ve yüksekliği 1 olan bir silindirin üzerinde bulunan, $256$ üçgenden oluşan bir çokyüzlünün alanı $9.65$'tir, oysa silindirin alanı $2\pi \approx 6.28$'dir. Aynı türden daha çok üçgenle alan sınırsız büyür. Newton yöntemi, $x^2 + y^2 = 4$ çemberinin $xy = 1$ hiperbolüyle kesiştiği bir noktayı bulur. $(2, 1)$ başlangıcından hataları yaklaşık $0.49$, $0.070$, $0.0018$, $1.5 \cdot 10^{-6}$ ve $1.1 \cdot 10^{-12}$'dir; demek ki doğru basamakların sayısı her adımda kabaca iki katına çıkar. Geri izlemeli gradyan inişi, Rosenbrock fonksiyonunda $(-1.2, 1)$ noktasından başladığında, gradyanın uzunluğu $10^{-4}$'ün altına düşmeden önce yaklaşık $6400$ adım gerektirir. $xy(x^2 - y^2)/(x^2 + y^2)$ fonksiyonunun orijinde iki karışık kısmi türevi vardır; her sıra için bir tane: $-1$ ve $1$. $(-y, x)/(x^2 + y^2)$ alanı, orijini çıkarılmış düzlemin her noktasında $\partial P / \partial y = \partial Q / \partial x$ testini geçer. Birim çember boyunca eğrisel integrali 0 değil $2\pi$'dir, dolayısıyla orada bir fonksiyonun gradyanı değildir. Bu kitap bu olguların her birini açıklar. N1 Analiz'in konusunu çok değişkenli fonksiyonlara taşır: limitler, türevler, ekstremumlar, integraller ve vektör analizinin integral teoremleri. Dönüm noktası; Bölüm 11, 13 ve 15'teki, arkasında değişken değiştirme teoremi bulunan Green, Stokes ve Gauss teoremleridir. Kısım 16.6 bunları bir teorem olarak, küpler için Stokes teoremi olarak yazar. Bu teorem, diferansiyel formların diliyle, bir küpün her pürüzsüz $c$ görüntüsü için $\int_c d\omega = \int_{\partial c} \omega$ olduğunu söyler. Böyle kümeler için bu formül tek başına gradyan teoremini, Green teoremini ve Stokes ve Gauss teoremlerini içerir. @fig:n2-chapter-graph içindeki resim, kitabın dört kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:n2-chapter-graph {fig=n2-front-chapter-graph width=0.95}
Bu kitabın on altı bölümü, dört kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Kesim IV, Kesim I'den sonraki her kesimi kullanır, bu yüzden Kesim IV, Kesim II ve III'ün üstünde bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Her bölüm yalnızca kendinden önceki bölümleri kullanır.
:::

## Neden okumalı

Fen bilimlerinde ve mühendislikte olağan durum, çok değişkenli bir fonksiyondur. Bir odadaki sıcaklık üç koordinata, bir ürünün maliyeti parçalarının fiyatlarına, bir modelin hatası bütün parametrelerine bağlıdır. Fiziğin kuvvetleri vektör alanlarıdır; Gauss yasası ve kütlenin korunumu yasası, yüzeyler ve cisimler üzerindeki integraller hakkında önermelerdir. Bu kitap bu soruların gerektirdiği araçları ispatlarıyla verir. $\mathbb{R}^n$'den $\mathbb{R}^m$'ye bir dönüşümün türevinin ne olduğunu ve ne zaman var olduğunu sorar. Bir fonksiyonun uç değerlerinin, kısıtlarla ve kısıtsız, nasıl bulunacağını ve bir denklemin bir değişkeni ne zaman ötekilerin bir fonksiyonu olarak tanımladığını sorar. Sonra düzlemin ya da uzayın bir bölgesi üzerinde nasıl integral alınacağını ve böyle bir integralde değişkenlerin nasıl değiştirileceğini sorar. Son kesim, bir bölge üzerindeki bir integrali, bölgenin sınırı üzerindeki bir integrale bağlar.

Kitabın türevi bir doğrusal dönüşümdür, yani fonksiyonun bir nokta yakınındaki en iyi doğrusal yaklaşımıdır. Bu, N1, Kısım 7.2'nin fikridir, ama bir sayının yerinde bir matris vardır; A1'in doğrusal cebiri de bunun için gerekir. Zincir kuralı matrislerin bir çarpımı, ikinci türev simetrik bir matris olur ve değişken değiştirme bir determinant gerektirir. Kitap neyi ispatladığı konusunda dürüsttür. Bir kutu üzerinde Fubini teoremini, değişken değiştirme teoremini ve temel parçalara kesilebilen bölgeler için Green teoremini ispatlar. Stokes teoremini, bir dikdörtgen üzerinde tek bir dönüşümle verilen bir yüzey için, Gauss teoremini ise bir kutu ve temel cisimler için ispatlar. Green, Stokes ve Gauss teoremlerinin genel biçimleri varsayımlarıyla ifade edilir. Alan ve sınır pürüzsüz olduğunda, sınırda kenar ve köşe yokken, bunları G4 Manifoldlar ispatlar. Jordan eğri teoremi ispatsız ifade edilir.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- $\mathbb{R}^n$ üzerinde Öklid normuyla, maksimum normuyla ve 1-normuyla ve bir doğrusal dönüşümün operatör normuyla çalışmak;
- bir kümenin açık, kapalı, kompakt ya da yol bağlantılı olup olmadığına karar vermek ve kompakt kümelerde uç değer teoremini ve düzgün sürekliliği kullanmak;
- bir eğrinin uzunluğunu, eğriliğini ve burulmasını hesaplamak ve bir eğriyi yay uzunluğuyla yeniden parametrize etmek;
- kısmi ve yönlü türevleri hesaplamak, bir dönüşümün türevlenebilir olup olmadığına karar vermek ve Jacobi matrisini ve teğet düzlemini yazmak;
- zincir kuralını üç biçimiyle, ortalama değer eşitsizliğini ve kutupsal, silindirik ve küresel koordinatları kullanmak;
- ikinci mertebeden Taylor formülünü Hesse matrisiyle yazmak ve kritik noktaları minimumlar, maksimumlar ve eyerler olarak sınıflandırmak;
- kompakt kümelerde uç değerleri bulmak, en küçük karelerle veriye bir model uydurmak ve gradyan inişini çalıştırmak;
- ters fonksiyon ve kapalı fonksiyon teoremlerini uygulamak, bir düzey kümesinin teğet uzayını bulmak ve denklem sistemlerini Newton yöntemiyle çözmek;
- bir ya da birkaç kısıt altındaki uç değerleri Lagrange çarpanlarıyla bulmak;
- katlı integralleri Fubini teoremiyle, bir değişken değiştirmeyle ve bir bilgisayarla hesaplamak ve alanları, hacimleri, kütleleri ve kütle merkezlerini bulmak;
- eğrisel integralleri ve yüzey integrallerini hesaplamak, bir alanın korunumlu olup olmadığına karar vermek ve kapalı bir eğrinin dolanım sayısını bulmak;
- Green, Stokes ve Gauss teoremlerini uygulamak ve rotasyoneli ve diverjansı dolaşım ve akı olarak okumak;
- diferansiyel formlarla, bunların dış türeviyle ve geri çekmesiyle hesap yapmak ve küpler için Stokes teoremini ve Poincaré lemmasını ifade etmek.

## Bu kitap kimler için

Kitap, N1 Analiz'i ve A1 Doğrusal Cebir'i bitirmiş, üniversitenin birinci yılındaki öğrenciler içindir. İşlerinde gradyanları, Jacobi matrislerini ve katlı integralleri kullanan ve kuralların neden geçerli olduğunu görmek isteyen mühendisler, fizikçiler, ekonomistler ve programcılar için de yazılmıştır. Sekiz kitap bu kitaptan başlar ve sekizi de yazılmıştır. Bunlar N4 Adi Diferansiyel Denklemler, N5 Karmaşık Analiz, N6 Ölçü, G3 Eğriler ve Yüzeyler, G4 Manifoldlar, P2 İstatistik, C1 Sayısal Analiz ve C4 Optimizasyon'dur. Kitabın sonundaki “Sonraki adım”, her birinin bu kitabın hangi bölümlerini kullandığını söyler.

N1 ve A1 gerekir. Kitap N1'den, gerçek sayılar, tamlık ve diziler üzerine Bölüm 1 ile 3 arasını, Bolzano ve Weierstrass teoremiyle birlikte kullanır. Süreklilik üzerine Bölüm 5 ve 6'yı; ara değer teoremi, uç değer teoremi ve düzgün süreklilikle birlikte kullanır. Türev, ortalama değer teoremi ve Taylor teoremi üzerine Bölüm 7 ile 9 arasını ve Riemann integrali, temel teorem, değişken değiştirme, has olmayan integraller ve Gauss integrali üzerine Bölüm 10 ile 12 arasını kullanır. Sabit nokta yinelemesi, Newton yöntemi ve Simpson kuralı üzerine Kısım 13.3 ile 13.5 arasını ve sinüs, kosinüs ve $\pi$ sayısı üzerine Kısım 16.5 ve 16.6'yı da kullanır. Kitap A1'den standart iç çarpım, doğrular, düzlemler ve vektörel çarpım üzerine Bölüm 1'i, matrislerin çarpımları, transpozları ve LU ayrışımı üzerine Bölüm 3'ü kullanır. Doğrusal dönüşümler ve matrisleri üzerine Bölüm 6'yı, determinantlar ve bunların hacimleri nasıl ölçeklediği üzerine Bölüm 7'yi kullanır. Spektral teorem, kuadratik formlar ve pozitif tanımlı matrisler üzerine Bölüm 12'yi de kullanır. Üç ayrı kısım listeyi tamamlar: Kısım 10.3'teki ortogonal tümleyenler, Kısım 11.2'deki normal denklemler ve Kısım 13.4'teki matris normları. Kitabın bir yeri üçüncü bir kitabı kullanır. Kısım 10.7'nin ikinci yarısı bir integrali rastgele noktalarla kestirir. P1 Olasılık, Kısım 4.5'in varyansını, P1, Kısım 10.2'nin zayıf büyük sayılar yasasını ve P1, Kısım 10.5'in Monte Carlo yöntemini kullanır. Kitabın geri kalanı için P1 gerekmez. Kısmın bu yarısını ve Bölüm 10 ve 11'in onu kullanan birkaç alıştırmasını atlayabilirsiniz. Önce @sec:n2-are-you-ready kısmındaki testi çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım tanımları, tam ispatlarıyla teoremleri ve örnekleri verir. Kitapta $100$ kısım, $155$ çözümlü örnek ve $139$ şekil vardır. “Dikkat” adlı bir kutu, bir noktada bütün kısmi türevleri olan bir fonksiyonun orada sürekli olduğu inancı gibi, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Altı algoritma sözde kodla ve Go dilinde programlar olarak yazılmıştır. Bunlar Kısım 3.2'deki yay uzunluğu, Kısım 7.7'deki gradyan inişi ve Kısım 8.7'deki $\mathbb{R}^n$ içinde Newton yöntemidir. Sonra Kısım 10.7'deki, katlı integralleri hesaplayan iki yöntem ve Kısım 13.5'teki ayakkabı bağı formülü gelir. Programlar, kitabın kaynağındaki `examples/N2` klasöründe, metnin sayılarını kontrol eden testleri olan dokuz pakettedir.
6. “Lean'de” adlı kutular. Kitabın bazı teoremleri, bir ispatın her adımını kontrol eden bir bilgisayar programı olan Lean'de de ispatlanmıştır. Kutu, teoremin Lean'deki adını ve Lean'in okuduğu biçimiyle ifadesini verir. Her bölümde böyle kutular vardır. Bu kutuları atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak bunları okumayı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdivende, toplam $253$ alıştırma. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; dört tepe noktası teoremi gibi $16$ tanesi araştırma makalelerinden ve klasik kitaplardan gelir. (Hesaplama) ile işaretli alıştırmalar, bir programı çalıştırmanızı, değiştirmenizi ve gördüğünüzü açıklamanızı ister; (Lean) ile işaretli alıştırmalar ise Lean'de kısa bir ispat yazmanızı ister. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

## Nasıl okunmalı

Önce resmi çizin. Kitabın fikirlerinin çoğu düzlemde ya da uzayda yaşar; orada onları görebilirsiniz. Bir türev bir teğet düzlemdir, bir kritik nokta bir çanak, bir kubbe ya da bir eyerdir ve bir kısıt altındaki bir uç değerde kısıt bir düzey eğrisine değer. Bir integral ince sütunların bir toplamıdır ve bir değişken değiştirme küçük bir kareyi uzatıp yaklaşık bir paralelkenara dönüştürür. Her bölüm böyle bir resimle başlar. Bir teoremi okumadan önce resmini iki değişkenli bir fonksiyon için çizin ve varsayımlarının nerede önemli olduğunu bulun.

Her ispatı elinizde bir kalemle okuyun. Kitabın birçok ispatı, $\mathbb{R}^n$ içindeki bir soruyu bir değişkenli bir soruya indirger ve sonra N1'in bir teoremini kullanır. Taylor formülü, fonksiyonun bir doğru parçasına kısıtlamasından çıkar; Fubini teoremi ise çift katlı bir integrali, bir değişkenli iki integral olarak hesaplar. Bir dikdörtgen için Green teoremi, Fubini teoreminden ve analizin temel teoreminden çıkar. Bir ispat bunu yaptığında, kullandığı bir değişkenli fonksiyonu ve N1 teoremini bulun. Bir ispatı okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Karşı örnekleri arayın. Bir fonksiyonun, bir noktadan geçen her doğru boyunca limiti 0 olabilir ve o noktada limiti olmayabilir. Bir fonksiyonun bir noktada bütün kısmi türevleri olabilir ve fonksiyon orada sıçrayabilir; iki karışık kısmi türevi de farklı olabilir. Açı alanı bir gradyan için olan testi geçer ve bir gradyan değildir. Kitap bu örnekleri, sınırladıkları teoremlerin yanında verir. Her örneği teoremiyle birlikte öğrenin.

Hesap yapın. Örnekleri elle yapın, sonra bölümün Go programlarını kendi fonksiyonlarınız üzerinde çalıştırın. Newton yöntemi, gradyan inişi ve katlı integral kuralları, hızlarını birkaç satırlık çıktıda gösterir ve yanlış bir formül kendini yanlış bir sayı olarak belli eder.

## Gösterim

$\mathbb{R}^n$'nin noktaları ve vektörleri kalındır: $\mathbf{x} = (x_1, \dots, x_n)$; $\mathbf{e}_1, \dots, \mathbf{e}_n$ ise standart tabandır. $\mathbf{x} \cdot \mathbf{y}$ standart iç çarpım, $\lVert \mathbf{x} \rVert$ Öklid normudur. $\lVert \mathbf{x} \rVert_\infty$ ve $\lVert \mathbf{x} \rVert_1$ maksimum normu ve 1-normu, $\lVert T \rVert$ ise bir $T$ doğrusal dönüşümünün operatör normudur. $B(\mathbf{a}, r)$, merkezi $\mathbf{a}$ ve yarıçapı $r$ olan açık yuvar, $\overline{B}(\mathbf{a}, r)$ kapalı yuvardır. Bir $A$ kümesi için $\operatorname{int} A$ kümenin içi, $\overline{A}$ kapanışı, $\partial A$ sınırıdır. Bir eğri $\boldsymbol{\gamma}(t)$, parametrize bir yüzey $\mathbf{r}(u, v)$ ile gösterilir. Gerçek değerli bir fonksiyon $f$'dir; değerleri $\mathbb{R}^m$'de olan bir dönüşüm ise kalındır, $\mathbf{f} = (f_1, \dots, f_m)$.

$\partial_i f$, $\frac{\partial f}{\partial x_i}$ ve iki değişkende $f_x$ ve $f_y$ kısmi türevlerdir. $D_{\mathbf{u}} f(\mathbf{a})$, $\mathbf{u}$ boyunca yönlü türevdir. $D\mathbf{f}(\mathbf{a})$ tam türevdir, yani bir doğrusal dönüşümdür; $J_{\mathbf{f}}(\mathbf{a})$ ise onun matrisi olan Jacobi matrisidir. $\nabla f$ gradyan, $H_f$ Hesse matrisi, $\Delta u$ Laplace operatörünün $u$'daki değeridir. $C^k$, $k$'ye kadar mertebedeki kısmi türevleri var ve sürekli olan fonksiyonların sınıfıdır. Bir çoklu indis, mertebesi $|\alpha|$ olan $\alpha = (\alpha_1, \dots, \alpha_n)$'dir. Bir $Q$ kutusu için $v(Q)$ hacmi, $\int_Q f$ ise $f$'nin onun üzerindeki integralidir. $\int_{\boldsymbol{\gamma}} f \, ds$ yay uzunluğuna göre bir eğrisel integral, $\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$ bir alanın eğrisel integralidir. İşaretin üzerindeki bir çember, $\oint$, kapalı bir eğriyi belirtir. $\iint_S \mathbf{F} \cdot d\mathbf{S}$, $\mathbf{F}$'nin, birim normali $\mathbf{n}$ olan bir $S$ yüzeyinden akısıdır. $\operatorname{curl} \mathbf{F} = \nabla \times \mathbf{F}$ ve $\operatorname{div} \mathbf{F} = \nabla \cdot \mathbf{F}$ rotasyonel ve diverjanstır. Bölüm 16'da $dx \wedge dy$ bir kama çarpımı, $d\omega$ bir $\omega$ formunun dış türevi, $\boldsymbol{\varphi}^{*} \omega$ ise formun bir $\boldsymbol{\varphi}$ dönüşümüyle geri çekmesidir. “N1, Kısım 8.3” gibi bir gönderme N1'in bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1 ile 3 arası, $\mathbb{R}^n$ uzayını kurar. Bölüm 1 normu ve uzaklığı verir, Öklid normunu başka normlarla karşılaştırır ve doğrusal dönüşümlere kendi normlarını verir. Bölüm 2 doğrunun topolojisini $\mathbb{R}^n$'ye taşır: açık ve kapalı kümeler, diziler, kompakt kümeler, limitler ve süreklilik ve yol bağlantılı kümeler. Bölüm 3 eğrileri, yani değerleri $\mathbb{R}^n$'de olan bir değişkenli fonksiyonları işler. Yay uzunluğunu, eğriliği ve burulmayı tanımlar ve N1'in $\pi$ sayısını birim çemberin çevresine bağlayan çember uzunluğuyla biter. Sonraki her kesim Kesim I'i kullanır.

Kesim II, Bölüm 4 ile 9 arası, diferansiyel hesaptır. Bölüm 4 tam türevi bir doğrusal dönüşüm olarak tanımlar ve kısmi türevlerin neden yetmediğini gösterir. Bölüm 5 zincir kuralını ve ortalama değer eşitsizliğini ispatlar ve kutupsal, silindirik ve küresel koordinatların Jacobi matrislerini verir. Bölüm 6 karışık kısmi türevler üzerine Schwarz teoremini ve Taylor formülünü ispatlar. Bölüm 7 kritik noktaları Hesse matrisiyle sınıflandırır ve en küçük kareler ve gradyan inişiyle biter. Bölüm 8 ters fonksiyon ve kapalı fonksiyon teoremlerini büzülme ilkesinden ispatlar ve $\mathbb{R}^n$ içinde Newton yöntemini verir. Bölüm 9 Lagrange çarpanları yöntemini ispatlar.

Kesim III, Bölüm 10 ve 11, integral hesaptır. Bölüm 10 bir kutu üzerindeki integrali tanımlar, bir kutu üzerinde Fubini teoremini ispatlar, sınırının içeriği sıfır olan bölgeler üzerinde integral alır ve bir bilgisayarın bir katlı integrali nasıl bulduğunu gösterir. Bölüm 11 değişken değiştirme teoremini ispatlar. Bölüm onunla $\mathbb{R}^n$ içindeki yuvarın hacmini ve $n$ boyutta Gauss integralini bulur. Kesim III, Kesim II'yi kullanır: değişken değiştirme, ters fonksiyon teoremini gerektirir.

Kesim IV, Bölüm 12 ile 16 arası, vektör analizidir. Bölüm 12 eğrisel integralleri tanımlar, gradyan teoremini ispatlar ve kapalı bir eğrinin dolanım sayısını verir. Bölüm 13 Green teoremini ispatlar; Bölüm 14 ise yüzeyleri, alanlarını ve onlardan geçen akıyı tanımlar. Bölüm 15 Stokes ve Gauss teoremlerini yukarıdaki durumlarda ispatlar ve genel biçimlerini ifade eder. Bölüm 16 dört teoremi, diferansiyel formların diliyle, bir teorem olarak yazar. Küpler için Stokes teoremini ispatlar ve Poincaré lemmasını ifade eder.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Bölüm 1, 2, 4 ve 5 çekirdektir ve her yol onlarla başlar. Aşağıdaki yollar, sonra okuyacağınız kitap için bölümler ekler.

- C1 Sayısal Analiz'e: çekirdek, sonra Kısım 6.1, 6.2 ve 6.4 ve Kısım 7.1 ile 7.3 arası, 7.6 ve gradyan inişi üzerine 7.7.
- C4 Optimizasyon'a: çekirdek, sonra Bölüm 6 ile 9 arası.
- N4 Adi Diferansiyel Denklemler'e: çekirdek, sonra Bölüm 3, 6-8 ve 10-13.
- N5 Karmaşık Analiz'e: çekirdek, sonra Bölüm 3, 6, 8, 10, 12 ve 13.
- N6 Ölçü'ye: çekirdek, sonra Bölüm 8, 10 ve 11.
- P2 İstatistik'e: çekirdek, sonra Bölüm 6 ile 8 arası, 10 ve 11.
- G3 Eğriler ve Yüzeyler'e: çekirdek, sonra Bölüm 3 ve 6 ile 14 arası.
- G4 Manifoldlar'a: Bölüm 7 ve 9 dışındaki bütün bölümler.
- İki dönemlik bir ders: birinci dönemde diferansiyel hesap üzerine Bölüm 1 ile 9 arası, ikinci dönemde Bölüm 10 ile 16 arası.
