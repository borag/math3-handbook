---
title: "Bu kitap nasıl kullanılır"
source: content/N9-partial-differential-equations/00-front/01-n9-how-to-use.md
source_hash: "e95bac35"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$'te yarıçapı 1 olan içi dolu bir yuvar alın ve onun hakkında üç soru sorun.

Birincisi, yüzeyinin üst yarısını 1 sıcaklığında, alt yarısını 0 sıcaklığında tutun ve hiçbir şey değişmeyene kadar bekleyin. Eksen üzerinde $1/2$ yüksekliğindeki nokta ne kadar sıcaktır? $u$ sıcaklığı yuvarda $\Delta u = 0$ Laplace denklemini çözer ve Poisson formülü bu noktada $u \approx 0.829$ verir.

İkincisi, yuvarın sıcaklığı 1, çevresindeki bütün uzayın sıcaklığı 0 olsun ve ısı aksın. Merkeze uzaklığı 5 olan bir nokta ne kadar sıcaktır? Sıcaklık $u_t = \Delta u$ ısı denklemini çözer. $t = 1$ anında yaklaşık $0.0003$, $t = 5$ anında yaklaşık $0.0024$'tür. Ne kadar küçük olursa olsun her $t > 0$ anında pozitiftir, dolayısıyla ısı her yere bir anda ulaşır.

Üçüncüsü, yuvar bir ses başlatsın; 0 anında basınç 0, basıncın değişme hızı ise yuvarda 1, dışında 0 olsun. Merkeze uzaklığı 5 olan nokta sesi ne zaman duyar? Basınç $u_{tt} = \Delta u$ dalga denklemini çözer. $t = 4$'e kadar tam olarak 0'dır, $t = 5$'te $0.05$'e yükselir ve $t = 6$'dan itibaren yine tam olarak 0'dır. Sesin keskin bir başlangıcı ve keskin bir sonu vardır. Düzlemde aynı veriler hiç bitmeyen bir ses verir.

Birbirine benzeyen üç denklem üç tür davranış verir. Bu kitap bunun nedenini açıklar. Her denklem için bir çözümün olup olmadığını, çözümün yalnızca bir tane olup olmadığını ve verilerdeki küçük bir değişikliğin çözümü az değiştirip değiştirmediğini sorar. @fig:n9-chapter-graph içindeki resim, kitabın dört kesimdeki on bir bölümünü ve bölümlerin birbirine nasıl bağlı olduğunu gösteriyor.

::: figure fig:n9-chapter-graph {fig=n9-front-chapter-graph width=0.95}
Bu kitabın on bir bölümü, kısa başlıklarıyla ve dört kesim için çizilmiş çerçeveler içinde. Boyalı Bölüm 3, 4, 5, 6 ve 8, dönüm noktasının ispatını içerir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine bir ok yoluyla ulaşan her bölümü de kullanır; bu yüzden Bölüm 8, Bölüm 1-7'yi kullanır. Bir bölüm, kullandığı bir bölümün çoğu zaman yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Yalnızca başka hiçbir ok yolunun vermediği oklar çizilmiştir. Bölüm 5'ten Bölüm 10'a giden ok, Bölüm 2'den Bölüm 6'ya giden oku keser.
:::

## Neden okunmalı

Bir adi diferansiyel denklem, zaman geçerken bir noktayı izler. Bir kısmi diferansiyel denklem ise bütün bir fonksiyonu izler: bir cismin sıcaklığını, bir davulun biçimini, bir yoldaki arabaların yoğunluğunu. Bilinmeyen fonksiyon birden çok değişkene bağlıdır ve denklem onun kısmi türevlerini birbirine bağlar. Isı, ses, ışık, esnek cisimler, akışkanlar ve fiyatlar böyle denklemlerle betimlenir. Geometride ve olasılıkta bu denklemler ispat araçlarıdır.

Bütün kısmi diferansiyel denklemlerin ortak bir teorisi yoktur. Konu birkaç model denklemden doğup büyür ve bu kitap her birini kendi yöntemleriyle ele alır. Kitabın dönüm noktası, üç model problem için varlık ve tekliktir. Bir yuvarda Dirichlet problemini Poisson formülü çözer, maksimum ilkesi de ikinci bir çözümün olmadığını ispatlar. Isı denklemi için Cauchy problemini ısı çekirdeği çözer. $\mathbb{R}^3$'te dalga denklemi için Cauchy problemini Kirchhoff formülü çözer, tekliği de enerji yöntemi verir.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- ikinci mertebeden doğrusal bir denklemi eliptik, parabolik ya da hiperbolik olarak sınıflandırmak ve karakteristik eğrilerini bulmak;
- birinci mertebeden bir denklemi karakteristiklerle çözmek ve çözümün kırıldığı zamanı bulmak;
- $\mathbb{R}^n$'de ortalama değer özelliğini ve maksimum ilkesini ispatlamak ve bunları teklik için ve hata sınırları için kullanmak;
- bir yarı uzayın ve bir yuvarın Green fonksiyonlarını yazmak ve bir yuvarda Dirichlet problemini çözmek;
- ısı denklemi için Cauchy problemini çözmek ve tekliğin neden çözümün büyümesi üzerine bir koşul gerektirdiğini söylemek;
- dalga denklemini 1, 2 ve 3 boyutta çözmek ve $\mathbb{R}^3$'te bir sesin neden keskin bir sonu olduğunu açıklamak;
- çözümleri bir dikdörtgende, bir diskte ve bir yuvarda özfonksiyonlar cinsinden açmak ve sınırlı bir açık kümenin özdeğerleri için Weyl yasasını ispatlamak;
- tekliği ve sonlu yayılma hızını enerjiyle ispatlamak;
- bir Hamilton-Jacobi denklemini Hopf-Lax formülüyle, bir skaler korunum yasasını şoklarla çözmek;
- temel çözümleri Fourier dönüşümüyle bulmak.

## Bu kitap kimler için

Kitap, N4 Adi Diferansiyel Denklemler ve N8 Fourier Analizi kitaplarını bitirmiş dördüncü sınıf üniversite öğrencileri içindir. Kendi kendine öğrenen yetişkinler için de yazılmıştır. N11 Eliptik Denklemler, C15 Genel Görelilik ve C23 Matematiksel Biyoloji bu kitaptan başlar. Kitap N11 üzerinden N17 Varyasyonlar Hesabı, N22 Evrim Denklemleri ve C18 Sürekli Ortamlar Mekaniği ve Alanlar kitaplarına götürür.

Sobolev uzaylarına ya da manifoldlara ihtiyacınız yok; metin bunları adlarıyla kullanmaz. Önceki kitapların şu parçalarına ihtiyacınız var.

- N4'ten: N4'ün bu kitaba giden yolunda belirttiği gibi, çekirdek (Bölüm 1-4) ve Bölüm 5-8. Bunlar akışları ve akışların başlangıç değerine pürüzsüz bağımlılığını, Bessel fonksiyonlarını, bir aralıktaki sınır değer problemlerini Green fonksiyonlarıyla birlikte ve Sturm ile Liouville'in açılımlarını verir.
- N8'den: onun bu kitaba giden yolu. Bu yol Bölüm 1, 2, 3, 5 ve 6, Kısım 4.5, 4.6 ve 7.1-7.3 ile Bölüm 8 ve 12'dir. Bunlar çember üzerindeki ısı denklemini, $\mathbb{R}^n$ üzerindeki Fourier dönüşümünü ve ılımlı distribüsyonları verir. Bu kitabın yalnızca Bölüm 11'i ılımlı distribüsyonlara bir ispatta ihtiyaç duyar.
- N7'den: onun N8'e giden yolu. Hilbert uzayları, kompakt operatörler için spektral teorem ve distribüsyonlar burada kullanılır; ilk ikisi Bölüm 7 ve 8'de, sonuncusu Bölüm 11'de.
- N6'dan: N6'nın kısmi diferansiyel denklemlere giden yolunda belirttiği gibi, çekirdek (Bölüm 1-6) ve Bölüm 7, 8, 10 ve 11. Bunlar Fubini teoremini, yumuşatıcıları, $L^p$'deki kompakt kümeleri, Lebesgue noktalarını ve $\mathbb{R}^n$'de kutupsal koordinatları verir.
- N5'ten: Cauchy kestirimleri için Bölüm 4 ve düzlemdeki harmonik fonksiyonların teorisini içeren Bölüm 8. Bu kitabın Bölüm 3 ve 4'ü aynı sonuçları $\mathbb{R}^n$'de başka araçlarla ispatlar.
- N2'den: Bölüm 6'nın Laplace operatörü, Bölüm 8'in ters fonksiyon teoremi, Bölüm 10, 11 ve 14'ün integralleri ve Bölüm 15'in diverjans teoremi. Bu kitabın hemen hemen her bölümü diverjans teoremini kullanır.

Bu kitabın kapanışında A1, A2, F1, F3, G1, N1 ve N3 ile okul ciltleri de vardır. Önce @sec:n9-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten kısmı belirtir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Bir yöntem önce, çözümünü elle hesaplayabileceğiniz bir problem üzerinde görülür. Sonra tanımlar, tam ispatlı teoremler ve daha fazla örnek gelir. Uzun bir ispat, numaralı adımlarla verilen planıyla başlar ve ispat bu planı izler. “Dikkat” adlı bir kutu, kolayca yapılabilecek bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler arasında rüzgâr yönlü şema, Laplace denklemi için gevşetme, kuadratürle Kirchhoff formülü ve şoklar için Godunov şeması vardır. Programlar, kitabın kaynağındaki `examples/N9` klasöründedir ve sayılarını kesin değerlerle karşılaştıran testler içerir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de Laplace operatörü, diskteki Poisson formülüyle birlikte harmonik fonksiyonlar ve Fourier dönüşümü vardır. Isı denklemi, dalga denklemi ve korunum yasaları yoktur, dolayısıyla bu kitabın teoremlerinin çoğu hâlâ formal bir ispat beklemektedir. Her bölümde Lean ile bir alıştırma vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean'in nasıl okunacağını F1, Kısım 1.6'dan başlayarak öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmın birlikte kullanımını gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden ve kitaplardan alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları sonraki kitapların araçlarını gerektirir. Bir bölgenin sınır noktaları için Wiener ölçütü ve Lewy'nin çözümü olmayan denklemi bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Altı bölüm, başlığı “Bağlantı” ile başlayan bir kısımla biter. Bu kısım, bölümün kapanışın dışındaki bir kitapla nerede buluştuğunu gösterir. Bu kitaplar C8 Klasik Mekanik, C1 Sayısal Analiz, P4 Stokastik Süreçler ve N11 Eliptik Denklemler'dir. Bu kitabın hiçbir sonraki kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okunmalı

İspatlar bu kitabın ana içeriğidir. Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce, birkaç dakika boyunca fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Fiziksel sözler neyin doğru olduğunu tahmin etmenize yardım eder. Onu ispatlamaz. Isı sıcaktan soğuğa akar, dolayısıyla bir sıcaklığın maksimumunu başlangıçta ya da sınırda almasını beklersiniz. Maksimum ilkesi bunu denklemden ispatlar. Her fiziksel cümleyi bu biçimde, cevabını bir teoremin verdiği bir soru olarak okuyun.

Bir formülü iki yolla kontrol edin. Onu denklemde yerine koyup türev alın ve bölümün programıyla bir değer hesaplayın. Birkaç çözüm birden çok bölümde geri gelir ve yeni bir teoremi bunların her birinde deneyebilirsiniz.

- $\mathbb{R}^3$ üzerinde, 0 dışında, $|x|^{-1}$ fonksiyonu. Harmoniktir ve $1/(4\pi)$ çarpanıyla bir nokta yükün potansiyelidir.
- $K_t(x) = (4\pi t)^{-n/2} e^{-|x|^2/(4t)}$ ısı çekirdeği. $\mathbb{R}^n$ üzerindeki integrali her $t > 0$ için 1'dir.
- $c > 0$ hızıyla ve $C^2$ sınıfından iki $F$ ve $G$ fonksiyonuyla, doğru üzerindeki $F(x - ct) + G(x + ct)$ dalgası. Biçimi değişmeden ilerleyen iki profilin toplamıdır.
- $k = 1, 2, \ldots$ için $e^{-k^2 t}\sin kx$ çarpımı. $[0, \pi]$ üzerinde ısı denklemini çözer ve iki uçta da sıfırdır.
- $|x| \ge t$ için $u(x, t) = |x| - t/2$ ve $|x| \le t$ için $x^2/(2t)$ olan fonksiyon. $|x|$ başlangıç değeriyle $u_t + u_x^2/2 = 0$ denklemini çözer. $x$'e göre türevi, yelpaze gibi açılan bir dalgadır.

Her yeni problem için o üç soruyu sorun. Bir çözüm var mı? Yalnızca bir tane mi var? Verilerdeki küçük bir değişiklik çözümü az mı değiştirir? Cevaplar şaşırtıcı olabilir. Doğru üzerindeki ısı denkleminin, 0 olmayan ve 0'dan başlayan bir çözümü vardır. Cauchy verileriyle Laplace denklemi, büyüklüğü $e^{-10}$ olan bir hatayı büyüklüğü $10^{36}$ olan bir hataya dönüştürebilir. Doğrusal olmayan bir denklem pürüzsüz başlayıp sonlu bir süre sonra kırılabilir.

## Gösterim

$U$, $\mathbb{R}^n$'nin bir açık kümesidir; metin aksini söylemedikçe sınırlıdır. $\partial U$ onun sınırı, $\nu$ dışa doğru birim normaldir. $\Delta$ Laplace operatörü, yani $x_1, \ldots, x_n$'ye göre ikinci türevlerin toplamıdır. Türevler indis olarak da yazılır; örneğin $u_t = \partial u/\partial t$ ve $u_{xx} = \partial^2 u/\partial x^2$. $\nabla u$, uzay değişkenlerine göre gradyandır. $U_T = U \times (0, T]$ uzay ve zamanda bir silindirdir; $\Gamma_T$ ise onun parabolik sınırı, yani tabanı ve yan yüzleridir. $\omega_n$, $\mathbb{R}^n$'nin birim yuvarının hacmidir, dolayısıyla birim kürenin alanı $n\omega_n$'dir. $dS$, bir yüzey üzerindeki alan ölçüsüdür. $M_u(x, r)$, $u$'nun merkezi $x$ ve yarıçapı $r$ olan küre üzerindeki ortalamasıdır. $g$, $h$ ve $f$ harfleri sırasıyla başlangıç ya da sınır değerleri, bir başlangıç hızı ve bir kaynaktır. $c$ harfi bir dalganın hızıdır. Bölüm 10'da $f$ akıdır.

Üç fonksiyonun işareti bütün kitapta sabittir. $\Phi$, $-\Delta\Phi = \delta$ olan temel çözümdür. $\mathbb{R}^3$'te $1/(4\pi|x|)$'tir, dolayısıyla pozitiftir. N7, $\Delta$'nın kendisinin $\Delta E = \delta$ olan bir $E$ temel çözümünü alır, dolayısıyla $\Phi = -E$'dir. $G(x, y)$, $-\Delta$'nın Green fonksiyonudur ve N4, Bölüm 7'deki $-y''$'nün Green fonksiyonu gibi hiçbir zaman negatif değildir. Sınırlı bir açık kümenin $\lambda_1 \le \lambda_2 \le \cdots$ özdeğerleri, sınırda 0 değeriyle $-\Delta$'nın özdeğerleridir, dolayısıyla pozitiftir. $N(\lambda)$, bunlardan $\lambda$'yı aşmayanların sayısıdır.

Fourier dönüşümü N8'dekidir:
$$ \hat{f}(\xi) = \int_{\mathbb{R}^n} f(x)\,e^{-2\pi i x \cdot \xi}\,dx , $$
ve önünde çarpan yoktur. Demek ki $\Delta f$'nin dönüşümü $-4\pi^2|\xi|^2 \hat{f}(\xi)$'dir. N8'deki gibi, $K_t$ $\mathbb{R}^n$'nin ısı çekirdeği, $H_t$ çemberin ısı çekirdeğidir. İndissiz $H$ harfi Bölüm 9'un Hamilton fonksiyonu, $L$ ise onun Lagranjiyenidir. $E(t)$, bir çözümün $t$ anındaki enerjisidir. “N4, Kısım 7.3” gibi bir gönderme N4'ün bir kısmını gösterir.

## Dört kesim

Bölüm 1 ve 2'den oluşan Kesim I ilk adımları atar. Bölüm 1 model denklemleri denge yasalarından türetir, ikinci mertebeden denklemleri sınıflandırır ve analitik veriler üzerine Cauchy-Kovalevskaya teoremini ispatlar. Bölüm 2 birinci mertebeden denklemleri karakteristik eğrilerini izleyerek çözer. Bölüm 3-6'dan oluşan Kesim II, üç model denklem hakkındadır. Bölüm 3, harmonik fonksiyonlar için ortalama değer özelliğini ve maksimum ilkesini ispatlar. Bölüm 4 Green fonksiyonlarını bulur, Poisson formülünü ispatlar ve Dirichlet problemini Perron yöntemiyle çözer. Bölüm 5 ısı denklemini çekirdeğiyle, maksimum ilkesiyle ve tekliğin sınırlarıyla ele alır. Bölüm 6 dalga denklemini 1, 2 ve 3 boyutta çözer.

Bölüm 7 ve 8'den oluşan Kesim III, sınırı olan bölgeler hakkındadır. Bölüm 7 değişkenleri ayırır, Bessel fonksiyonlarıyla ve küresel harmoniklerle karşılaşır ve Weyl yasasını ispatlar. Bölüm 8 tekliği, azalmayı ve sonlu hızı tek bir yöntemle, enerji integraliyle ispatlar. Bölüm 9-11'den oluşan Kesim IV, doğrusal olmayan denklemler ve dönüşümler hakkındadır. Bölüm 9 Hamilton-Jacobi denklemini ve Hopf-Lax formülünü ele alır. Bölüm 10 korunum yasalarını ele alır; orada çözümler sıçrar ve bir entropi koşulu doğru olanı seçer. Bölüm 11, Fourier dönüşümüyle doğrusal denklemlere döner ve sabit katsayılı her doğrusal denklemin bir temel çözümü olduğunu ispatlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının kullandığı her kısmı içerir ve @fig:n9-chapter-graph resmini çizen program bunu kısım kısım kontrol eder.

- Dönüm noktası: Bölüm 1, Kısım 2.1, Kısım 3.1-3.3 ve Kısım 4.1, 4.2 ve 4.4. Bunlardan sonra Kısım 5.1, 5.2, 5.5 ve 5.6, Kısım 6.1, 6.2, 6.4 ve 6.5 ile Kısım 8.1, 8.4 ve 8.5 gelir.
- N11 Eliptik Denklemler'e giden yol: Bölüm 1, 3 ve 4, Kısım 5.1, 5.2 ve 5.5, Bölüm 7 ile Kısım 8.1-8.3.
- N22 Evrim Denklemleri'ne giden yol: Bölüm 1, 2 ve 3, Kısım 4.1, Bölüm 5 ve 6, Kısım 7.1, 7.5 ve 7.6 ile Bölüm 8-11.
- N17 Varyasyonlar Hesabı'ndaki Hamilton-Jacobi denklemine ve C18 Sürekli Ortamlar Mekaniği ve Alanlar'daki şoklara giden yol: Kısım 1.1-1.5 ve Bölüm 2. Bunlardan sonra Kısım 5.1, 5.2, 5.5 ve 5.6 ile Bölüm 9 ve 10 gelir.
- C15 Genel Görelilik'e ve C23 Matematiksel Biyoloji'ye giden yol: Bölüm 1-7. C15 için Kısım 8.1, 8.4 ve 8.5'i ekleyin.
- Bir dönemlik ders: Bölüm 1-3 ile Kısım 4.1-4.4, 5.1-5.6 ve 6.1-6.6. Bunlardan sonra Kısım 7.1-7.5 ve 8.1-8.6 gelir. Bölüm 9 proje olarak kullanılabilir.
