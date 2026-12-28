---
title: "Bu kitap nasıl kullanılır"
source: content/C6-signal-processing/00-front/01-c6-how-to-use.md
source_hash: "6ee7e194"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir makine bir tonun sesini saniyede 8000 kez kaydeder ve sayıları saklar. Tonun frekansı 7000 Hz'dir. Sayıları geri çaldığınızda 1000 Hz'lik bir ton duyarsınız. Hiçbir şey bozuk değildir: $\cos(2\pi \cdot 7000\, t)$ ile $\cos(2\pi \cdot 1000\, t)$ değerleri her $t = n/8000$ anında aynıdır. Demek ki iki ton aynı sayı listesini verir ve hiçbir program sonradan onları birbirinden ayıramaz. Listenin sesi hâlâ içermesi için makine örneklemeden önce ne yapmalıdır? Liste elimize geçince onu nasıl temizleyebilir, kısaltabilir ya da gürültünün içinde saklanan bir tonu nasıl bulabiliriz? N8, Fourier dönüşümü üzerine, birinci soruyu cevaplayan teoremleri ispatladı. Bu kitap böyle teoremleri sesler ve resimler için filtrelere, programlara ve hata sınırlarına dönüştürür. @fig:c6-chapter-graph içindeki resim kitabın on bölümünü ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:c6-chapter-graph {fig=c6-front-chapter-graph width=0.95}
Bu kitabın on bölümü, kısa başlıklarla, dört kesimde. Aynı kesimin kutuları aynı renktedir. Bir bölümden başka bir bölüme giden düz çizgili ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, düz çizgili oklardan oluşan bir yolun başlayıp kendisine ulaştığı her bölümü de kullanır. Kesikli çizgili ok, yalnızca bazı kısımların kullandığını ya da kullanıldığını söyler; yanındaki yazı bu kısımları belirtir. Örneğin “7.7'de 5.6”, Kısım 7.7'nin Kısım 5.6'yı kullandığını söyler. İki kullanım çizilmemiştir: Bölüm 9 ve 10, Kısım 1.1'i; Kısım 9.3 ise Kısım 1.7'yi kullanır.
:::

## Neden okumalı

Bir telefon görüşmesi de bir fotoğraf da bir tıbbi tarama da bize sayı listeleri olarak ulaşır. Mikrofon ile kulak arasında programlar gürültüyü giderir, örnekleme hızını değiştirir ve listeleri kısaltır. Yöntemler farklı görünür, ama hepsini birkaç fikir taşır. Birinci fikir şudur: bütün anlara aynı biçimde davranan doğrusal bir sistem, birkaç istisna dışında, bir evrişimdir ve Fourier dönüşümü bir evrişimi bir çarpıma dönüştürür. İkinci fikir, örneklemenin spektrumu katladığıdır; bu yüzden bütün frekansları örnekleme hızının yarısının altında kalan bir sinyal, örneklerinden geri elde edilebilir. Üçüncü fikir, seslerin ve resimlerin çoğunun, onları doğru vektörlerle betimlediğimizde az sayıda büyük sayı gerektirmesidir.

Kitap bu fikirleri sırayla izler. Kesim I sistemleri, örnekleri ve hızlı Fourier dönüşümünü inceler. Kesim II filtreler tasarlar. Kesim III bir sinyalin zamanda ve frekansta aynı anda nasıl betimlenebileceğini sorar, dalgacıklar kurar ve resimler üzerinde çalışır. Kesim IV, az sayıda sıfırdan farklı sayısı olan sinyalleri inceler. Kitabın dönüm noktası bir sıkıştırılmış algılama teoremidir; bu konu Candès, Romberg ve Tao'nun ve Donoho'nun 2006'daki makaleleriyle başladı. Teorem, az sayıda sıfırdan farklı elemanı olan bir vektörün, mutlak değerlerin toplamı minimum yapılarak, az sayıda uygun ölçümden tam olarak geri elde edilebileceğini söyler. Bölüm 10 bu türden daha sonraki bir teoremi kısa bir ispatla ispatlar ve yeterince satırı olan rastgele matrislerin, onun koşulunu yüksek olasılıkla sağladığını gösterir.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- doğrusal zamanla değişmeyen bir sistemin darbe yanıtını bulmak, bu yanıtın sistemi ne zaman belirlediğini ispatlamak ve sistemin kararlı olup olmadığına bu yanıttan karar vermek;
- örneklemenin bir spektruma ne yaptığını açıklamak, bir hız seçmek ve bir tutmanın, bir niceleyicinin ve tek bitlik bir dönüştürücünün hatalarını sınırlamak;
- hesaplanmış bir spektrumu okumak, bir pencere seçmek ve hızlı Fourier dönüşümünü her uzunluk için, uzun evrişimler için ve Toeplitz sistemleri için kullanmak;
- bir filtreyi bir pencereyle, en küçük karelerle ya da en büyük hatası en küçük olacak biçimde tasarlamak ve gürültüye karşı en iyi doğrusal filtreyi hesaplamak;
- bir fark denklemi, onun kutupları ve sıfırları ve frekans yanıtı arasında geçiş yapmak, kökleri bulmadan kararlılığı test etmek ve bir güç spektrumunu çarpanlarına ayırmak;
- bir kısa zamanlı Fourier dönüşümünü hesaplamak ve tersini almak, çatılarla çalışmak ve Gabor türünden hiçbir ortonormal tabanın hem zamanda hem frekansta iyi yerelleşmediğini ispatlamak;
- bir filtreden ortonormal bir dalgacık tabanı kurmak ve onunla doğrusal zamanda hesap yapmak;
- sıfır olan $p$ momentin $2p$ katsayılı bir filtre gerektirdiğini ve her $p$ için böyle bir filtrenin var olduğunu ispatlamak (Daubechies);
- bir görüntüyü bulanıklaştırmak, keskinleştirmek, onarmak ve sıkıştırmak ve bir resmi izdüşümlerinden yeniden kurmak;
- bir sinyalin ne kadar seyrek olduğunu ölçmek, gürültüyü bir eşikle gidermek ve açgözlü yöntemlerin ve $\ell^1$ minimizasyonunun en seyrek gösterimi ne zaman bulduğunu ispatlamak;
- matrisin, yeterince küçük bir sabitle kısıtlı izometri özelliği olduğunda, $\ell^1$ minimizasyonunun her seyrek vektörü geri kazandığını ispatlamak;
- yeterince satırı olan rastgele matrislerin bu özelliği yüksek olasılıkla taşıdığını ispatlamak.

## Bu kitap kimler için

Kitap; N8 Fourier Analizi, C3 Sayısal Doğrusal Cebir, P1 Olasılık ve C4 Optimizasyon kitaplarını bitirmiş dördüncü sınıf üniversite öğrencileri içindir. Elektrik mühendisliği ya da görüntü işleme okumuş olmanız gerekmez. Kitap ayrıca araçlarının arkasındaki ispatları isteyen mühendisler ve kendi kendine öğrenen yetişkinler içindir. Arkadaşlarınızla ya da bir sınıfla çalışabilir, filtreleri birlikte dinleyip resimleri karşılaştırabilirsiniz.

N8'den çekirdeğe, yani Bölüm 1, 2, 3, 5 ve 6'ya ihtiyacınız var. Kısım 4.1, 4.2, 4.5, 4.6, 7.1-7.3 ve 7.6'ya, Bölüm 9'a ve Kısım 11.1, 11.2, 11.6 ve 11.7'ye de ihtiyacınız var. Bunlar Fourier serilerini ve Fourier dönüşümünü, Plancherel teoremini, örnekleme teoremini ve sonlu gruplar üzerindeki dönüşümü içerir. Bölüm 6; Kısım 11.1, 11.2 ve 11.7'den başlar, Kısım 9.5 ise Kısım 11.6'yı kullanır. N8'in C6'ya giden yolu Kısım 4.2 ve 11.6'nın adını anmaz, bu yüzden bu ikisini de okuyun.

C3'ten Bölüm 1, 2, 4, 5, 12 ve 13'e ihtiyacınız var. Bunlar koşul sayılarını, yuvarlama hatalarını, en küçük kareleri, tekil değer ayrışımını, eşlenik gradyanları ve ön koşullandırmayı içerir.

P1'den Bölüm 1-7, 9 ve 10'a ihtiyacınız var. Bunlar beklenen değeri, varyansı, normal dağılımı, bağımsızlığı, moment üreten fonksiyonları ve üstel kuyruk sınırlarını içerir. Bunları Bölüm 1-4 ve 8 gürültü ve rastgele sinyaller için, Bölüm 9 birçok gürültülü sayının en büyüğü için, Bölüm 10 ise rastgele matrisler için kullanır.

C4'ten Bölüm 1-7, 10 ve 11'e ihtiyacınız var. Bunlar dışbükey fonksiyonları, doğrusal programları, dualiteyi ve proksimal yöntemleri içerir. Bölüm 4 stokastik gradyan yöntemini, Bölüm 8-10 ise ötekileri kullanır.

Bu kitabın kapanışında N1, N2, N3, N5, N6, N7, C1, A1, A2, D1, F1, F3, G1 ve S22 dışındaki okul ciltleri de vardır. N5'ten Bölüm 4 için özdeşlik teoremine, Bölüm 5 için Laurent serilerine, rezidülere ve Rouché teoremine ihtiyacınız var. N3'ten Bölüm 7 için Hölder koşuluna ihtiyacınız var. N6'dan $L^p$ uzaylarına, Fubini teoremine, Fatou lemmasına ve baskın yakınsaklığa, N7'den ise Hilbert uzaylarına, Banach limitlerine ve Wiener cebirine ihtiyacınız var. C1'den yuvarlama hatalarına, interpolasyona, polinomlarla en iyi yaklaşıma, hızlı Fourier dönüşümüne, ön koşullandırıcılara ve doğrusal fark denklemlerine ihtiyacınız var. N4 Adi Diferansiyel Denklemler, C5 Veri Analizi ve D12 Algoritmalar kapanışta değildir. Beş Bağlantı kısmı onlara işaret eder: Kısım 1.9 ve 5.9 N4'e, Kısım 8.9 ve 9.10 D12'ye, Kısım 10.9 ise C5'e. Bu Bağlantı kısımlarını atlayabilirsiniz. Önce @sec:c6-are-you-ready testini çözün. Yaklaşık 45 dakika ayırın. Her cevap, o beceriyi öğreten kısmı belirtir. @sec:c6-recall, kitabın önceki ciltlerden hatırlattıklarını listeler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir resim ve bir açılış sorusu; örneğin kaydedilmiş bir tonun neden fazla pes duyulabildiği. Bölüm, bir teorem ifade etmeden önce bir sese, bir resme ya da bir hesaba bakar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım tanımlar, ispatlı teoremler ve çözülmüş örnekler verir. Uzun bir ispat, numaralı adımlarla yazılmış planıyla başlar ve ispat bu planı izler.
5. Programlar. Her bölümün, kitabın kaynağındaki `examples/C6` klasöründe, Go dilinde bir paketi ve onu kontrol eden testleri vardır.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdiven üzerinde on sekiz, Bölüm 10'da ise yirmi bir alıştırma. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmın birlikte kullanımını gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden alınmıştır. Bir alıştırma sizden bölümün programıyla hesap yapmanızı, bir alıştırma da Lean'de bir ispat yazmanızı ister. Her alıştırmanın bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız ifade edilir, çünkü ispatları bu kitaba sığmayacak kadar çok şey gerektirir. Bölüm 2'de Landau'nun örneklerin yoğunluğu üzerine teoremi, Bölüm 6'da Hudson'ın Wigner dağılımı üzerine teoremi ve Bölüm 10'da Fourier matrisinin rastgele satırları üzerine sonuç bunlar arasındadır. Metin bu teoremlerin her birini işaretler ve ispatının nerede bulunacağını söyler.

Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean'in kütüphanesi Mathlib'de ayrık Fourier dönüşümü, $L^2$'de Fourier serileri, doğru üzerinde Plancherel teoremi, Poisson toplama formülü ve Gauss ölçüleri vardır. 2026'nın sonunda kütüphanede yaptığımız aramada örnekleme teoremi, dalgacık ve kısıtlı izometri bulamadık. Bu yüzden bu kitabın Lean alıştırmaları, ispatların içindeki toplamlarla, eşitsizliklerle ve doğrusal cebirle çalışır.

## Nasıl okunmalı

Elinizde bir kalemle ve grafik çizebilen bir programla okuyun. Bir kısım bir filtre betimlediğinde filtre katsayılarını, yani darbe yanıtının sayılarını bulun. 0 ve $\pi$ frekanslarında kazancını, yani bir tonun büyüklüğüne ait çarpanı, ve bir sıçramaya ne yaptığını bulun. Kısım bir sınır ifade ettiğinde sınırı, ardından gelen örnekle karşılaştırın. Bir ispatı okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Kitap dört kurala uyar.

- Aynı küçük örnekler bütün kitap boyunca geri gelir ve bunlardan birini kullanan bir bölüm onunla bir teoremden önce karşılaşır. Dört sinyal vardır: 440 Hz'lik bir ton, sekiz sayıdan oluşan bir blok sinyali, gürültülü bir kayıt ve sıfırdan farklı 8 elemanı olan bir vektör. Beşinci örnek özyinelemeli bir filtredir. @sec:c6-recall bunların her birini betimler.
- Her tanımdan önce bir ses, bir resim ya da bir hesap gelir. Her tasarım yöntemini, hataları ölçülmüş bir filtre; her sınırı, onu gerçekle karşılaştırabileceğiniz bir durum izler.
- Metnin yazdığı her sayıyı bir Go programı yeniden hesaplar, dolayısıyla onu siz de yeniden hesaplayabilirsiniz.
- Her bölümde 9 ya da 10 şekil vardır ve her birini `figs/C6` klasöründeki bir program çizer. Hesaplanmış bir olguyu gösteren bir şekil programı o olguyu kontrol eder; örneğin bir zayıflamayı, bir enerjiyi ya da geri kazanılan vektörlerin sayısını.

Kitabın bazı sayılarını şimdiden kontrol edebilirsiniz. $y[n] = 0.9\, y[n-1] + 0.1\, x[n]$ özyinelemeli filtresi bir sabiti olduğu gibi bırakır ve en hızlı sinyal olan $(-1)^n$'yi $1/19 = 0.0526316$ ile çarpar. Her örneği bir sonraki gelene kadar tutarsak spektrum bir çarpanla çarpılır. Örnekleme hızının yarısında bu çarpanın büyüklüğü $2/\pi$'dir; bu, 3.92 desibellik bir kayıptır. $(3, 5, 4, 8, 13, 11, 7, 5)$ blok sinyalinin ortalamaları $(4, 6, 12, 6)$, sonra $(5, 9)$ ve sonra $7$'dir. 256 uzunluğundaki bir vektörün sıfırdan farklı 8 elemanı $\binom{256}{8} = 409\,663\,695\,276\,000$ farklı yer kümesinde bulunabilir ve Bölüm 10, bir deneyde, doğru kümeyi 64 sayıdan bulur.

Kitabın resimlerini kendi programları formüllerle üretir: diskler, çubuklar, ızgara desenleri ve elipslerden oluşan bir fantom, yani bir vücut kesitinin yerini tutan bir deneme resmi. Dolayısıyla her birini siz de yeniden üretebilirsiniz. Rastgelelik gerektiren her program bir tohum alır, bu yüzden her seferinde aynı sayıları yazdırır.

## Gösterim

Ayrık zamanlı bir sinyal, $n \in \mathbb{Z}$ ve köşeli parantezlerle $x[n]$; sürekli zamanlı bir sinyal ise $f(t)$ ya da $x(t)$'dir. Birim darbe $\delta$'dır: $\delta[0] = 1$ ve öteki $n$'ler için $\delta[n] = 0$'dır. Kaydırma $(Sx)[n] = x[n-1]$'dir. Bir bölüm başka bir şey söylemedikçe $\ell^p$ uzayı $\ell^p(\mathbb{Z})$'dir ve normu $\|x\|_p$'dir. $x$'in sıfırdan farklı elemanlarının sayısı, bir norm olmadığı hâlde, $\|x\|_0$ ile yazılır. Dizilerin evrişimi $x * h$, dairesel evrişim ise C1'deki gibi $\circledast$'dır.

Doğru üzerindeki Fourier dönüşümü N8'inkidir: integrallenebilir bir $f$ için $\hat f(\xi) = \int f(t)\, e^{-2\pi i t \xi}\, dt$. Demek ki $t$ saniye cinsindense $\xi$ hertz cinsindendir. Bir dizinin dönüşümü $\hat x(\omega) = \sum_n x[n]\, e^{-in\omega}$'dır. Periyodu $2\pi$'dir ve $\omega$, örnek başına radyan cinsindendir. $F$ örnekleme hızında bir $\xi$ frekansına $\omega = 2\pi\xi/F$ karşılık gelir. 0'daki değeri 1 olan $\operatorname{sinc}(u) = \sin(\pi u)/(\pi u)$ fonksiyonu N8'inkidir.

$N$ sayının ayrık Fourier dönüşümü, Mathlib'deki ve yazılımların çoğundaki gibi, çarpansız olarak $X[k] = \sum_{n=0}^{N-1} x[n]\, e^{-2\pi i k n/N}$'dir. A2'nin üniter biçiminde $1/\sqrt N$ çarpanı vardır ve metin o biçimi her kullandığında adını anar. z dönüşümü $X(z) = \sum_n x[n]\, z^{-n}$'dir, dolayısıyla iki toplamın da yakınsadığı yerde $\hat x(\omega) = X(e^{i\omega})$ olur. $M$ mertebeli bir filtrenin $M + 1$ filtre katsayısı vardır: $h[0], \dots, h[M]$. Bir $g$ kazancı, desibel cinsinden $20 \log_{10} g$'dir.

Bölüm 7'de alçak geçiren $h$ filtresinin toplamı $\sqrt 2$, ölçekleme fonksiyonu $\varphi$ ve dalgacık $\psi$'dir; $\psi_{j,k}(x) = 2^{j/2}\, \psi(2^j x - k)$ yazılır. Demek ki büyük bir $j$ ince bir ölçektir. Bölüm 9 ve 10'da $A$ matrisinin $m$ satırı ve $N$ sütunu vardır, $k$ sıfırdan farklı elemanların sayısıdır ve $A_S$, $A$'nın indisi $S$'de olan sütunlarını içerir. $\log_2$ logaritması tabanıyla yazılır, tabansız $\log$ ise doğal logaritmadır. “N8, Teorem 7.21” gibi bir gönderme N8'in bir sonucunu gösterir.

## Dört kesim

Kesim I, yani Bölüm 1-3, sistemler ve örnekleme üzerinedir. Bölüm 1 bir kaydırmayla değişmeli olan sistemleri bulur, bunların darbe yanıtını ve frekans yanıtını tanımlar ve gürültü içinde bilinen bir biçimi bulur. Bölüm 2 bir sinyali örnekler, örnekleri yuvarlar ve sinyali yeniden kurar; her hata için bir sınır verir. Bölüm 3 uygulamada ayrık Fourier dönüşümünü inceler: pencereler, her uzunluk için hızlı yöntemler, Toeplitz sistemleri, yuvarlama hataları ve gürültülü spektrumlar.

Kesim II, yani Bölüm 4 ve 5, filtreler üzerinedir. Bölüm 4 sonlu sayıda katsayısı olan filtreleri üç yöntemle tasarlar, gürültüye karşı en iyi doğrusal filtreyi bulur ve bir filtrenin öğrenmesini sağlar. Bölüm 5 özyinelemeli filtreleri z dönüşümünün kutupları ve sıfırları aracılığıyla, bir kararlılık testi ve Fejér ile Riesz'in çarpanlara ayırmasıyla birlikte inceler.

Kesim III, yani Bölüm 6-8, zaman, frekans ve ölçek üzerinedir. Bölüm 6 bir sesi kısa parçalara böler, çatıları tanımlar ve Balian-Low teoremini ispatlar. Bölüm 7 filtrelerden dalgacıklar kurar ve Daubechies'in teoremini ispatlar. Bölüm 8 görüntüler üzerinde çalışır: kenarlar, bulanıklık, toplam değişim, sıkıştırma ve bir resmin gölgelerinden yeniden kurulması.

Kesim IV, yani Bölüm 9 ve 10, seyreklik üzerinedir. Bölüm 9 seyrekliği ölçer, gürültüyü bir eşikle giderir ve en seyrek bir gösterimin ne zaman biricik olduğunu ve iki hızlı yöntemin onu ne zaman bulduğunu ispatlar. Bölüm 10 dönüm noktasına, seyrek vektörlerin az sayıda ölçümden tam olarak geri kazanılmasına ulaşır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. @fig:c6-chapter-graph resmini çizen program, her yolun kullandığı her bölümü ve kısmı içerdiğini kontrol eder.

- Her okur için çekirdek: Bölüm 1-3.
- Filtrelere giden yol: çekirdek, sonra Bölüm 4 ve 5.
- Görüntülere giden yol: çekirdek, sonra Bölüm 4 ve 8.
- Dalgacıklara giden yol: filtrelere giden yol, sonra Bölüm 6 ve 7.
- Dönüm noktasına giden yol: Kısım 1.1, Kısım 9.1, 9.4, 9.7 ve 9.8 ve Bölüm 10. Kısım 10.7'deki, Kısım 5.2 ve 5.3'ü kullanan Prony yöntemini ve Kısım 10.8'deki, Kısım 8.6 ve 8.8'i kullanan fantomu dışarıda bırakın.
- Bir yarıyıllık ders: Bölüm 1-4, Kısım 5.1-5.6, Kısım 6.6 dışında Bölüm 6 ve Kısım 7.1-7.7.
