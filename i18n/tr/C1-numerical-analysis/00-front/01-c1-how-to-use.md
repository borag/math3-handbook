---
title: Bu kitap nasıl kullanılır
source: content/C1-numerical-analysis/00-front/01-c1-how-to-use.md
source_hash: "a5f15972"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bilgisayarda $0.1 + 0.2$ toplamı $0.3$ değildir. İkinci dereceden denklemin kök formülü, olduğu gibi yazılırsa, küçük kökün bütün basamaklarını kaybedebilir. Newton yöntemi $\sqrt{2}$ sayısını beş adımda 16 basamak doğrulukla bulur, ama aynı yöntem çift katlı kökü olan bir polinomda aynı basamaklar için yaklaşık elli adım ister. $1/(1 + 25x^2)$ fonksiyonunun eşit aralıklı 21 değerinden geçen polinomun hatası, aralığın uçlarına yakın yerlerde 60'a yaklaşır. İyi seçilmiş 21 noktadan geçen polinomun hatası ise her yerde 0.02'den küçüktür. Satır değişimi yapmayan yok etme, çözümü $(1, 1)$'e yakın olan iki denklemli bir sistemi çözer ve $(0, 1)$ verir. Açık Euler yönteminin biraz fazla uzun bir adımı, çözümleri sönen bir denklemin hesaplanan çözümünü sınırsız büyütür. Kendi türündeki bütün öteki yöntemlerden daha doğru görünen iki adımlı bir yöntem, $y' = y$ denkleminde 40 adımdan sonra $-4 \cdot 10^{20}$ civarında bir sayı verir; gerçek değer ise yaklaşık 55'tir. Bu kitap, bunların her birinin neden olduğunu ve olmaması için nasıl hesap yapılacağını öğretir. Kitabın dönüm noktası Germund Dahlquist'in iki teoremidir. Doğrusal çok adımlı bir yöntem ancak ve ancak tutarlı ve sıfır kararlı ise yakınsar. Sönen her doğrusal problem için kararlı olan doğrusal çok adımlı bir yöntemin mertebesi en çok 2'dir. @fig:c1-chapter-graph içindeki resim, kitabın dört kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:c1-chapter-graph {fig=c1-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, dört kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Kesim II'yi Kesim III ve IV, Kesim III'ü de Kesim IV kullanır.
:::

## Neden okumalı

N1 Analiz, sayısal yöntemlere ilk bir bakışla biter: kayan noktalı sayılar, ikiye bölme yöntemi, sabit noktalar, Newton yöntemi, yamuk ve Simpson kuralları, Richardson ekstrapolasyonu ve Euler yöntemi. A1 ve A2 bunlara yok etmeyi, QR ayrışımını, koşul sayısını, kuvvet yöntemini ve eşlenik gradyan yöntemini ekler. Bu kitap oradan devam eder. Her yöntem, ne kadar hızlı yakınsadığının ya da hatasının ne kadar büyük olduğunun ispatıyla birlikte gelir. Ayrıca ispatın nasıl işlediğini gerçek sayılarla gösteren bir çalıştırmayla ve sizin çalıştırıp değiştirebileceğiniz bir programla birlikte gelir. Kitap, önceki kitapların açık bıraktığı bir soruyu da sorar: hesaplanan bir cevap yanlış olduğunda suçlu problem midir, yöntem midir? Bunun için kullanılan sözcükler koşullanma ve kararlılıktır; Bölüm 1 bunları tanımlar. Sonraki her bölüm bunları kullanır.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- kayan nokta aritmetiğini modellemek, toplamların, çarpımların ve polinom değerlerinin yuvarlama hatasını sınırlamak ve kötü koşullu bir problemi kararsız bir algoritmadan ayırt etmek;
- tek bir denklemi ve bir denklem sistemini kök aralığı yöntemleriyle, sabit nokta yinelemesiyle, Newton yöntemiyle ve kiriş yöntemiyle çözmek ve her yöntemin mertebesini ispatlamak;
- barisentrik formülle interpolasyon yapmak, hatayı sınırlamak, Runge olayını Lebesgue sabitiyle açıklamak, Chebyshev noktalarını ve kübik spline'ları kullanmak;
- eşit salınım teoremini ispatlamak, en küçük kareler ve minimax yaklaşımlarını hesaplamak ve bir fonksiyonun pürüzsüzlüğünü Chebyshev katsayılarının azalışından okumak;
- periyodik verilere sinüs ve kosinüs toplamlarıyla interpolasyon yapmak, hızlı Fourier dönüşümünü türetmek ve onu evrişim, türev ve Chebyshev katsayıları için kullanmak;
- doğru adımla sayısal türev ve integral almak, Newton-Cotes ve Gauss kurallarının hatalarını ispatlamak ve bir uyarlamalı kuadratür yazmak;
- doğrusal sistemleri pivotlamalı yok etmeyle çözmek, bu yöntemin geri hatası üzerine Wilkinson teoremini açıklamak, bant ve seyrek yapıdan yararlanmak;
- büyük seyrek sistemleri Jacobi, Gauss-Seidel, ardışık aşırı gevşetme ve ön koşullandırılmış eşlenik gradyan yöntemleriyle çözmek ve yakınsama hızını spektrumdan kestirmek;
- özdeğerleri kuvvet yöntemi, ters yineleme, Rayleigh bölümü yinelemesi, QR algoritması ve Sturm dizileriyle hesaplamak ve bir özdeğerin ne kadar iyi belirlendiğini söylemek;
- başlangıç değer problemlerini adım uzunluğu kontrollü Runge-Kutta ve çok adımlı yöntemlerle çözmek, bunların yakınsadığını ispatlamak ve katı bir problem için kapalı bir yöntem seçmek;
- Dahlquist denklik teoremini ve ikinci Dahlquist engelini ifade etmek ve ispatlamak.

## Bu kitap kimler için

Kitap, N2 Çok Değişkenli Analiz ve A2 İleri Doğrusal Cebir kitaplarını, dolayısıyla N1 Analiz, A1 Doğrusal Cebir ve F1 İspatlar kitaplarını bitirmiş, üniversitenin ikinci yılındaki öğrenciler içindir. Sayısal yazılım kullanan ve bu yazılımın neden çalıştığını ve ne zaman başarısız olduğunu bilmek isteyen mühendisler, bilim insanları ve programcılar için de yazılmıştır. C3 Sayısal Doğrusal Cebir ve C13 Monte Carlo Yöntemleri bu kitaptan başlar; C3 üzerinden de C10 Sayısal KDD'ye gidilir.

N2 ve A2 gerekir, onlar aracılığıyla da N1, A1 ve F1. Bu kitap onların bazı bölümlerini daha çok kullanır. N1'den ortalama değer teoremini anlatan Bölüm 8'i, kalanlı Taylor teoremini anlatan Bölüm 9'u ve sayısal yöntemleri anlatan Bölüm 13'ü kullanır. Ayrıca düzgün yakınsaklığı ve Weierstrass yaklaşım teoremini anlatan Bölüm 14'ü ve diferansiyel denklemleri anlatan Bölüm 17'yi kullanır. N2'den normları anlatan Bölüm 1'i ve $\mathbb{R}^n$ üzerindeki bir dönüşümün türevini anlatan Bölüm 4 ve 5'i kullanır. A1'den yok etmeyi ve LU ayrışımını anlatan Bölüm 2 ve 3'ü ve kuvvet yöntemini anlatan Kısım 8.8'i kullanır. Ayrıca ortogonalliği, en küçük kareleri, simetrik matrisleri ve koşul sayısını anlatan Bölüm 10-13'ü kullanır. A2'den eşlik matrislerini anlatan Bölüm 7'yi ve ayrık Fourier dönüşümünü anlatan Kısım 8.7'yi kullanır. Ayrıca spektral yarıçapı ve özdeğer sınırlarını anlatan Bölüm 13'ü ve ilk sayısal doğrusal cebiri anlatan Bölüm 14'ü kullanır. Birçok okur N3 Gerçek Analiz, D12 Algoritmalar ve P1 Olasılık kitaplarını da okumuştur. Bu kitap onlara dayanmaz, ama onlarla nerede buluştuğunu söyler. Önce @sec:c1-are-you-ready kısmındaki testi çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bölümün çözdüğü bir problem ve bir resim.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım, bir cep hesap makinesiyle ya da kısa bir programla izleyebileceğiniz küçük bir hesapla başlar: dört yöntemle $\sqrt{2}$, on bir noktada örneklenmiş bir fonksiyon, üç denklemli bir sistem. Sonra tanımları, algoritmaları, tam ispatlarıyla teoremleri ve başka örnekleri verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir.
5. Algoritmalar. Her algoritma sözde kodla ve Go dilinde bir program olarak yazılmıştır. Programlar, kitabın kaynağındaki `examples/C1` klasöründedir. Her paketin, programları bilinen cevaplara ve teoremlerin hata sınırlarına karşı kontrol eden testleri vardır. Programlar yalnızca Go'nun standart kütüphanesini kullanır, bu yüzden onları çalıştırmak için başka bir şeye ihtiyacınız yoktur.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte ve yazılımda nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. (Hesaplama) ile işaretli alıştırmalar, bölümün bir programını çalıştırmanızı, değiştirmenizi ve gördüğünüzü açıklamanızı ister. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

## Nasıl okunmalı

Bir sayısal yöntemde anlaşılması gereken üç şey vardır: neyi hesapladığı, hatasının ne kadar büyük olduğu ve maliyeti. Bir ispatı okumadan önce yöntemi kısmın küçük örneği üzerinde çalıştırın ve hatayı adım adım izleyin. Bir yinelemede $p > 1$ mertebesinin ispatı, doğru basamak sayısının her adımda yaklaşık $p$ katına çıktığını söyler. Adımı $h$ olan bir kuralda, adım yarıya indirildiğinde hatanın $2^p$ ile bölündüğünü söyler. Bunu sayılarda kontrol edin. Bir ispatı okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Sonra Go programını çalıştırın ve onun ölçtüğünü teoremin söylediğiyle karşılaştırın. Bu kitabın resimlerinin çoğu gerçek çalıştırmaların grafikleridir: hata logaritmik ölçekte çizilir ve teoremin öngördüğü eğim, ölçülen eğrinin yanına çizilir. İkisi uyuşmadığında bunun bir nedeni vardır: fonksiyon yeterince pürüzsüz değildir, yuvarlama hatası baskın çıkmıştır ya da adım kararlılık için fazla uzundur. Metin hangisi olduğunu söyler, alıştırmalar da bunu kendiniz bulmanızı ister.

## Gösterim

Kitap, $x$'e en yakın kayan noktalı sayıyı $\operatorname{fl}(x)$ diye, çift duyarlığın birim yuvarlamasını da $u = 2^{-53}$ diye yazar. A2'deki makine epsilonu $2u$'dur. A2'deki gibi $\gamma_n = nu/(1 - nu)$'dur. $\kappa_f(x)$, bir $f$ fonksiyonunun $x$ noktasındaki bağıl koşul sayısıdır; $\kappa(A)$ da A1'deki gibi bir matrisin koşul sayısıdır. $f[x_0, \dots, x_k]$ bir bölünmüş farktır, $\Lambda_n$ bir Lebesgue sabitidir ve $E_n(f)$, $n$ dereceli en iyi düzgün yaklaşımın hatasıdır. Bölüm 4-6'da $T_n$, $n$ dereceli Chebyshev polinomudur. N1'de aynı harf yamuk toplamını ve Taylor polinomunu gösterir; bu kitap bunları sözcüklerle yazar. Vektörler $\mathbf{x}$ gibi kalın küçük harflerle, matrisler A1'deki gibi büyük harflerle yazılır.

Bazı sembollerin bu kitaptaki anlamı, serinin öteki kitaplarındaki anlamından farklıdır. Bölüm 11 ve 12'de $\rho(\zeta)$ ve $\sigma(\zeta)$, çok adımlı bir yöntemin iki karakteristik polinomudur. Bunlar A2'deki spektral yarıçap ya da bir tekil değer değildir; bu bölümlerde kitap “$A$'nın spektral yarıçapı” ifadesini sözcüklerle yazar. $R(z)$, Bölüm 12'de bir yöntemin kararlılık fonksiyonudur, bir kalan değildir. Bölüm 5'teki ayrık Fourier dönüşümünde, A2'deki üniter dönüşümden farklı olarak, $1/\sqrt{N}$ çarpanı yoktur: kitap $\hat c_k = \frac{1}{N}\sum_j f_j e^{-ikx_j}$ yazar ve dönüşümün başladığı yerde bunu belirtir. Sözde kod dizileri 1'den, Go programları 0'dan indisler. Bir kısım başka türlü söylemedikçe bütün hesaplar IEEE çift duyarlıkla yapılır. “N1, Kısım 13.4” gibi bir gönderme, N1'in bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1 ve 2, temelleri verir. Kayan nokta aritmetiğinin yuvarlama hatasını modeller, bir problemin koşullanmasını ve bir algoritmanın kararlılığını tanımlar. Sonra tek bir denklemi ve denklem sistemlerini, mertebelerini ispatladığı yöntemlerle çözer. Kesim II, Bölüm 3-6, fonksiyonlara yaklaşır. Polinomlarla ve spline'larla interpolasyon yapar; eşit aralıklı noktaların neden başarısız olduğunu ve Chebyshev noktalarının neden başarısız olmadığını açıklar. En iyi düzgün yaklaşım için eşit salınım teoremini ispatlar ve hızlı Fourier dönüşümünü türetir. Sonra interpolasyon polinomlarından türev ve integral kuralları kurar; Gauss ve Clenshaw-Curtis kuadratürüne kadar gider. Kesim III, Bölüm 7-9, doğrusal sistemleri ve özdeğer problemlerini çözer. Kısmi pivotlamalı yok etmenin pratikte geriye doğru kararlı olduğunu ispatlar, bant ve seyrek yapıdan yararlanır, büyük seyrek sistemlerde yineleme yapar ve özdeğerleri kuvvet yöntemi, QR algoritması ve Sturm dizileriyle hesaplar. Kesim IV, Bölüm 10-12, başlangıç değer problemlerini çözer. Tek adımlı yöntemlerin yakınsadığını ispatlar, adım uzunluğu kontrollü Runge-Kutta yöntemleri kurar, çok adımlı yöntemler için Dahlquist denklik teoremini ispatlar; katılığı, kararlılık bölgelerini ve ikinci Dahlquist engelini açıklar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Bir dönemlik çekirdek yol: Bölüm 1 ve 2 ile Kısım 3.1-3.5, 4.3-4.5, 5.1-5.4 ve 6.1-6.5. Sonra Kısım 7.1-7.3, 8.1-8.3 ve 8.6 ile Bölüm 10 ve 11.
- Dönüm noktasına giden yol: Kısım 1.1-1.6, 2.3, 3.1, 3.4 ve 6.1; Bölüm 10-12.
- N3 Gerçek Analiz'den ve C10'daki spektral yöntemlerden önce yaklaşım yolu: Bölüm 1 ve Bölüm 3-6.
- C3 Sayısal Doğrusal Cebir'den önce doğrusal cebir yolu: Bölüm 1 ve Bölüm 7-9.
- Programcılar için hesaplama yolu: kitabın bütün Go programları ve bütün (Hesaplama) alıştırmaları, her programın geldiği kısımlarla birlikte.
