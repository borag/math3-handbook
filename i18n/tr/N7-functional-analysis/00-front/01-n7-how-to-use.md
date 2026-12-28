---
title: Bu kitap nasıl kullanılır
source: content/N7-functional-analysis/00-front/01-n7-how-to-use.md
source_hash: "2ea31603"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzunluğu 1 olan bir tel iki ucundan tutuluyor ve ona bir $f$ kuvveti etki ediyor. Telin biçimi olan $u$, $u(0) = u(1) = 0$ koşuluyla $-u'' = f$ denklemini çözer. Çözüm $u = Kf$'tir; burada $(Kf)(x) = \int_0^1 (\min(x, y) - xy) f(y) \, dy$'dir. $f = 1$ için bu, $u(x) = x(1 - x)/2$ verir ve $-u'' = 1$ olduğunu kontrol edebilirsiniz. $\sin(n\pi x)$ fonksiyonları $K \sin(n\pi x) = \sin(n\pi x)/(n^2\pi^2)$ eşitliğini sağlar. Yani $K$, bu fonksiyonlar üzerinde elemanları $1/(n^2\pi^2)$ olan bir köşegen matris gibi davranır. Bir matriste köşegen elemanlarının toplamı özdeğerlerin toplamına eşittir. $K$ için çekirdeğinin köşegen boyunca integrali $\int_0^1 (x - x^2) \, dx = 1/6$ olur. Matrisler için geçerli olan kural $K$ için de geçerliyse, $1/(n^2\pi^2)$ terimlerinin toplamı $1/6$ ve $1/n^2$ terimlerinin toplamı $\pi^2/6$ olur. Kural $K$ için gerçekten geçerlidir ve bu kitap bunu ispatlar. Kitap, bu tür kuralların nerede bozulduğunu da gösterir. $(Vf)(x) = \int_0^x f$ ile verilen Volterra operatörünün hiç özdeğeri yoktur, oysa ona yaklaşan her matrisin özdeğerleri vardır. @fig:n7-chapter-graph içindeki resim, kitabın dört kesimdeki on iki bölümünü ve bölümlerin birbirine nasıl bağlı olduğunu gösteriyor.

::: figure fig:n7-chapter-graph {fig=n7-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla ve dört kesim için çizilmiş çerçeveler içinde. Boyalı Bölüm 1 ile 5 arası çekirdek bölümlerdir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine ok yolu ulaşan her bölümü de kullanır; bu yüzden Bölüm 12, Bölüm 1 ile 5 arasını kullanır. Bir bölüm, kullandığı bir bölümün çoğunlukla yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Yalnızca başka hiçbir ok yolunun vermediği oklar çizilmiştir.
:::

## Neden okunmalı

Doğrusal cebir, sonlu boyutlu bir uzayda denklemleri çözer. Analizin birçok denklemi de doğrusaldır, ama bilinmeyenleri fonksiyonlardır ve fonksiyonlar uzayı sonsuz boyutludur. Bir diferansiyel denklem, bir integral denklemi ve bir en iyi yaklaşım problemi bu türdendir. Fonksiyonel analiz, her fonksiyon uzayını bir norm taşıyan tek bir nesne olarak ele alır. Sonra doğrusal cebirin hangi teoremlerinin sonsuz boyuta geçişte ayakta kaldığını sorar. Cevap şudur: bazıları ayakta kalır, bazıları yeni bir varsayımla ayakta kalır, bazıları ise bozulur. Karmaşık bir kare matrisin her zaman bir özdeğeri vardır, ama $V$'nin yoktur. Sonlu boyutlu bir uzayda her doğrusal dönüşüm süreklidir, ama $[0, 1]$ üzerinde sup normu verilmiş polinomlar uzayında türev alma sürekli değildir. Kitap, ayakta kalan teoremleri ispatlar ve bozulan her biri için bir örnek gösterir. Dönüm noktası, Fredholm alternatifiyle birlikte kompakt öz-eşlenik operatörler için spektral teoremdir. Bu iki teorem yukarıdaki tel problemini çözer ve onunla birlikte titreşim ve ısı ile ilgili birçok problemi de çözer. Kitap, köşeli bir fonksiyonun türevini almanızı sağlayan ve kısmi diferansiyel denklemler teorisini taşıyan dağılımlarla biter.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- dizilerin, fonksiyonların ve operatörlerin normlarını hesaplamak ve bir normlu uzayın tam, ayrılabilir, kesin dışbükey ya da düzgün dışbükey olup olmadığına karar vermek;
- bir Hilbert uzayının kapalı bir alt uzayında en yakın noktayı bulmak, bir fonksiyonu ortonormal tabanda açmak ve zayıf bir sınır değer problemini Lax-Milgram teoremiyle çözmek;
- $c_0$, $\ell^p$, $L^p$ ve $C(K)$ uzaylarının dualini belirlemek ve $\ell^1$, $L^1$ ile $C[0, 1]$ uzaylarının refleksif olmadığını göstermek;
- bir fonksiyoneli Hahn-Banach teoremiyle genişletmek, dışbükey kümeleri kapalı bir hiperdüzlemle ayırmak ve bir Banach limiti kurmak;
- düzgün sınırlılık ilkesini, açık dönüşüm teoremini ve kapalı grafik teoremini kullanmak ve her birinin tamlıkla ilgili hangi varsayıma ihtiyaç duyduğunu söylemek;
- zayıf ve zayıf-yıldız yakınsaklıkla çalışmak, Banach-Alaoglu teoremini Tychonoff teoreminden ispatlamak ve bir birim yuvarın uç noktalarını bulmak;
- bir operatörün eşleniğini ve spektrumunu hesaplamak, spektrumu nokta, sürekli ve artık kısımlarına ayırmak ve spektral yarıçapı Gelfand formülüyle hesaplamak;
- $K$ kompakt olmak üzere $I - K$ için Fredholm alternatifini ispatlamak, bir kompakt operatörün spektrumunu betimlemek ve bir Fredholm operatörünün indeksini hesaplamak;
- kompakt öz-eşlenik operatörler için spektral teoremi, min-max ilkesini ve Mercer teoremini ispatlamak ve bunlarla $1/n^2$ ile $1/n^4$ terimlerinin toplamlarını bulmak;
- $\ell^1(\mathbb{Z})$ için Gelfand dönüşümünü hesaplamak ve Wiener lemmasını ispatlamak;
- bir distribüsyonun türevini almak, düzlemde Laplace operatörünün temel çözümünü hesaplamak ve test fonksiyonları uzayının neden yakınsamasını veren bir normu olmadığını söylemek.

## Bu kitap kimler için

Kitap, N6 Ölçü ve A2 İleri Doğrusal Cebir kitaplarını bitirmiş üçüncü sınıf üniversite öğrencileri içindir. Kendi kendine öğrenen yetişkinler için de yazılmıştır. N6'dan sonra gelen, üçüncü yılın ikinci analiz kitabıdır. N8 Fourier Analizi, N15 Çok Değişkenli Karmaşık Analiz ve N16 Ergodik Teori bu kitaptan başlar, N20 Geometrik Ölçü Teorisi ise bu kitabı kullanır. P6 Stokastik Kalkülüs, P8 Yüksek Boyutlu Olasılık, C17 Dışbükey Analiz, F22 İspat Madenciliği ve X6 Yoğunlaşmış Matematik de bu kitaptan başlar.

N6'nın bu kitaba giden yolunda belirttiği gibi, N6'nın çekirdeğine ve Bölüm 7, 8, 9 ve 12'ye ihtiyacınız var. Bunlar Hölder eşitsizliğiyle $L^p$ uzaylarını, $L^2$'de izdüşüm teoremini, Radon-Nikodym teoremini ve $C(K)$ üzerindeki fonksiyonellerin ölçülerle Riesz temsilini verir. A2'nin analiz yoluna da, yani Bölüm 1-6, 8, 9 ve 13'e ihtiyacınız var. Bu bölümler dual uzayları ve ikinci duali, iç çarpımları ve eşlenik operatörleri, normal operatörler için spektral teoremi, matrislerin normlarını ve spektral yarıçapını verir.

N3'ten, N3'ün bu kitaba giden yolunda belirttiği gibi, çekirdek olan Bölüm 1-7'ye ve Bölüm 8, 9, 12 ve 13'e ihtiyacınız var. Bunlar normlu uzayları ve Banach uzaylarını, sınırlı doğrusal dönüşümleri, Neumann serisini, Baire kategori teoremini ve düzgün sınırlılık ilkesini verir. Ayrıca Riemann-Stieltjes integraliyle sınırlı değişimli fonksiyonları ve $L^1[a, b]$ uzayının tamlığını verir. Bu kitap, N3'ün bu kitaba giden yolunun adını anmadığı üç parçasını da kullanır. Birincisi, N3 Bölüm 10'daki kompakt operatörlerle birlikte Arzelà-Ascoli teoremidir. İkincisi, N3 Bölüm 14'teki Stone-Weierstrass teoremidir. Üçüncüsü, Kısım 5.7'nin kullandığı, N3 Kısım 11.6'daki ters fonksiyon teoremidir. G1'den, G1'in bu kitaba giden yolunda belirttiği gibi, Bölüm 1-3, 5-7, 9, 11 ve 12'ye ihtiyacınız var. Bu kitabın Bölüm 7'si G1 Bölüm 8'deki ağları da kullanır. F3'ten seçim aksiyomuna ve Zorn lemmasına, yani F3 Kısım 1.6 ve 7.3'e ihtiyacınız var. Kısım 8.4 ve Bölüm 12, N2 Kısım 13.4'teki Green teoremini kullanır; Bölüm 12 ayrıca N2 Kısım 15.5'teki Gauss teoremini kullanır.

Bu kitabın kapanışında A1, F1, N1 ve N2 ile okul ciltleri de vardır. Önce @sec:n7-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten N6, A2, A1, N3 ya da G1 kısmını belirtir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım, elle hesap yapabileceğiniz bir uzay ya da operatörle başlar. Sonra tanımları, tam ispatlı teoremleri ve daha fazla örneği verir. Uzun bir ispat, numaralı adımlarla bir plan sunarak başlar ve ispat bu planı izler. “Dikkat” adlı bir kutu, kolayca yapılabilecek bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler arasında $V$'ye yaklaşan bir matrisin normu, $K$'ye yaklaşan bir matrisin özdeğerleri ve Wiener lemmasında $1/f$ fonksiyonunun katsayıları vardır. Programlar, kitabın kaynağındaki `examples/N7` klasöründedir ve sayılarını kesin değerlerle karşılaştıran testler içerir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib, fonksiyonel analizin büyük bir bölümünü içerir. Bu kitabın birçok tanımı ve teoremi Mathlib'deki adlarıyla ilişkilendirilmiştir ve her bölümde Lean ile bir alıştırma vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean'in nasıl okunacağını F1, Kısım 1.6'dan başlayarak öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmın birlikte kullanımı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden ve kitaplardan alınmıştır. Her alıştırmanın, bölümün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları uzundur ya da sonraki kitapların araçlarını gerektirir. Metin bunların her birini işaretler, ispatının nerede bulunacağını söyler ve onları örnekler üzerinde kontrol eder. Bazı bölümler, başlığı “Bağlantı” ile başlayan bir kısımla biter. Bu kısım, bölümün kapanışın dışındaki bir kitapla, örneğin N4 Adi Diferansiyel Denklemler ya da N5 Karmaşık Analiz ile nerede buluştuğunu gösterir. Bu kitabın hiçbir sonraki kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okunmalı

İspatlar bu kitabın ana içeriğidir. Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce, birkaç dakika boyunca fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Bir teoremi okumadan önce hesap yapın. Dört operatör her bölümde geri gelir.

- $L^2[0, 1]$ üzerinde $(Vf)(x) = \int_0^x f$ ile verilen Volterra operatörü $V$. $1$'i $x$'e, $x$'i $x^2/2$'ye, $x^{n-1}/(n-1)!$'i $x^n/n!$'e gönderir. Normu $2/\pi$'dir, özdeğeri yoktur ve spektrumu $\{0\}$'dır.
- $\ell^2$ üzerinde $S(x_1, x_2, \ldots) = (0, x_1, x_2, \ldots)$ ile verilen sağa kaydırma $S$. Her normu korur, ama örten değildir ve özdeğeri yoktur. Spektrumu kapalı birim disktir. Sola kaydırmanın ise $|z| < 1$ koşulunu sağlayan her $z$ sayısı bir özdeğeridir; buna karşılık gelen özvektör $(1, z, z^2, \ldots)$'dir.
- $L^2[0, 1]$ üzerinde $(Mf)(x) = x f(x)$ ile verilen çarpma operatörü $M$. Öz-eşleniktir, spektrumu $[0, 1]$'dir ve özdeğeri yoktur.
- Yukarıdaki telin operatörü $K$. Kompakt ve öz-eşleniktir; özdeğerleri $1/(n^2\pi^2)$, özfonksiyonları $\sqrt{2} \sin(n\pi x)$'tir.

Genel bir teoremi okumadan önce, onu bunlardan birinde kontrol edin.

Her teoremi önce matrislerde kontrol edin. Bu kitabın çoğu teoreminin, A1 ya da A2'de ispatlanmış bir matris sürümü vardır. O sürümü yazın, sonra ispatının hangi adımının sonlu boyuta ihtiyaç duyduğunu sorun. Metin de aynısını yapar, sonra sonsuz boyutta neyin geçersiz olduğunu ya da değiştiğini gösterir.

Küçük bir durumu elle yaptıktan sonra bölümün programını çalıştırın. $V$'ye yaklaşan bir matrisin normu $2/\pi \approx 0.6366$ değerine yakınsar ve bunu izleyebilirsiniz. $K$'ye yaklaşan bir matrisin en büyük özdeğeri $1/\pi^2 \approx 0.1013$ değerine yakınsar.

## Gösterim

$X$ ve $Y$ normlu uzaylardır ve $\|x\|$, $x$'in normudur. $H$ bir Hilbert uzayıdır ve $\langle x, y \rangle$ onun iç çarpımıdır. $B(X, Y)$, $X$'ten $Y$'ye sınırlı doğrusal dönüşümlerin $\|T\|$ operatör normuyla oluşturduğu uzaydır ve $B(X) = B(X, X)$'tir. $I$ birim dönüşümdür. $X^*$, $X$'in dualidir, yani $X$ üzerindeki sınırlı doğrusal fonksiyonellerin uzayıdır; $X^{**}$ onun ikinci dualidir. $x \in X$ ve $f \in X^*$ için $\langle x, f \rangle$ eşleşmesi $f(x)$ sayısıdır. Aynı ayraçlar hem bir eşleşmeyi hem bir iç çarpımı gösterir ve ikisi birden göründüğünde metin hangisini kastettiğini söyler. $T \in B(X, Y)$ için $T'$, $B(Y^*, X^*)$ içindeki Banach uzayı eşleniğidir. $T \in B(H)$ için $T^*$, A2'deki matrislerde olduğu gibi Hilbert uzayı eşleniğidir.

$\sigma(T)$, bir $T$ operatörünün spektrumudur ve $r(T)$ onun spektral yarıçapıdır. Önceki kitaplar bu harfleri başka biçimlerde kullanır. N6'da $\sigma(\mathcal{C})$, bir $\mathcal{C}$ küme ailesinin ürettiği σ-cebirdir; A1'de $\sigma_i$, bir matrisin bir tekil değeridir. A2, bir matrisin spektral yarıçapını $\rho(A)$ diye yazar. Bu kitapta $\sigma(T)$ her zaman bir spektrum, $r(T)$ her zaman bir spektral yarıçaptır. $\ell^p$, $\sum |x_n|^p < \infty$ koşulunu sağlayan dizilerin uzayıdır; $p = \infty$ için sınırlı dizilerin uzayıdır. $c_0$, 0'a yakınsayan dizilerin uzayıdır. $L^p$, N6'daki uzaydır ve $C(K)$, kompakt bir $K$ uzayı üzerinde sup normuyla sürekli fonksiyonların uzayıdır. Bu kitapta $K$ aynı zamanda telin operatörüdür ve metin ikisini birbirinden ayırır. $\mathbb{R}^n$ içindeki bir $\Omega$ açık kümesi için $\mathcal{D}(\Omega)$, $\Omega$ üzerindeki test fonksiyonları uzayıdır ve $\mathcal{D}'(\Omega)$, $\Omega$ üzerindeki distribüsyonlar uzayıdır. “N6, Kısım 8.7” gibi bir gönderme, N6'nın bir kısmını gösterir. Önceki bir kitabın numaralı bir ifadesi de aynı biçimde, önce kitabın adıyla anılır: “N3, Teorem” ve numarası.

## Dört kesim

Bölüm 1-3'ten oluşan Kesim I, uzayları ve operatörleri verir. Bölüm 1, $\ell^p$, $c_0$, $C[0, 1]$ ve $L^p$ Banach uzaylarını bölüm uzaylarıyla, tabanlarla ve birim yuvarın biçimiyle birlikte kurar. Bölüm 2 Hilbert uzaylarını işler: ortogonal izdüşüm, Riesz-Fréchet teoremi, ortonormal tabanlar ve Lax-Milgram teoremi. Bölüm 3'te dört operatörle, operatör normuyla, Neumann serisiyle ve dual uzaylarla tanışırsınız. Bölüm 4-7'den oluşan Kesim II büyük teoremleri ve dualiteyi içerir. Bunlar ayırmayla birlikte Hahn-Banach teoremi ile düzgün sınırlılık, açık dönüşüm ve kapalı grafik teoremleridir. Sonra refleksiflikle birlikte $L^p$ uzaylarının dualleri, Banach-Alaoglu ve Krein-Milman teoremleriyle birlikte zayıf ve zayıf-yıldız topolojiler gelir. Bölüm 8-10'dan oluşan Kesim III, operatörleri ve spektrumlarını işler: eşlenikler ve spektrum, kompakt operatörler ve Fredholm alternatifi, kompakt öz-eşlenik operatörler için spektral teorem. Bölüm 11 ve 12'den oluşan Kesim IV, bir Banach uzayı üzerindeki operatörlerin ötesine iki yoldan gider. Bölüm 11 Banach cebirlerini, Gelfand dönüşümünü ve C*-cebirlerini inceler. Bölüm 12, normlu uzayları bırakıp test fonksiyonları ve distribüsyonlarla birlikte yerel dışbükey uzaylara geçer.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve çekirdekten sonraki her yol, sonraki kitaplardan bir gruba çıkar. Her yol, kısımlarının kullandığı her kısmı içerir.

- Her okur için çekirdek: Bölüm 1-5.
- Dönüm noktasına ve N12 Spektral Teori'ye giden yol: çekirdek, sonra Kısım 7.1 ve 7.2 ile Bölüm 8, 9 ve 10. Fonksiyonel hesap için Kısım 7.4 ve 7.5 ile Bölüm 11'i ekleyin.
- N8 Fourier Analizi'ne ve onun üzerinden N9 Kısmi Diferansiyel Denklemler ile N11 Eliptik Denklemler'e giden yol: çekirdek, sonra Bölüm 6-10 ve Bölüm 12.
- Olasılığa (P6 ve P8) giden yol: çekirdek, sonra Bölüm 6 ve 7, Kısım 8.1-8.6, Kısım 9.1 ve 9.2 ile Kısım 10.1-10.6.
- Bir dönemlik ders: Bölüm 1-5, Kısım 7.1 ve 7.2 ile Bölüm 8-10; Kısım 7.3-7.5 proje olarak.
