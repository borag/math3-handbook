---
title: "Bu kitap nasıl kullanılır"
source: content/N8-fourier-analysis/00-front/01-n8-how-to-use.md
source_hash: "bb9ceffc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İnce bir metal halkanın uzunluğu $2\pi$'dir ve $u(\theta, t)$, $t$ anında $\theta$ açısındaki sıcaklıktır. 0 anında halkanın bir yarısının sıcaklığı 1, öteki yarısının sıcaklığı $-1$'dir. Demek ki $u(\theta, 0)$, $(-\pi, \pi)$ üzerindeki $\operatorname{sign}\theta$ kare dalgasıdır. Isı, $u_t = u_{\theta\theta}$ denklemine göre akar. Fourier, kare dalgayı bir dalgalar toplamı olarak yazdı:
$$ \operatorname{sign}\theta = \frac{4}{\pi}\Bigl(\sin\theta + \frac{\sin 3\theta}{3} + \frac{\sin 5\theta}{5} + \cdots\Bigr) . $$
$\sin k\theta$ dalgası, $e^{-k^2 t}$ ile çarpıldığında ısı denklemini çözer. Demek ki sıcaklık şudur:
$$ u(\theta, t) = \frac{4}{\pi}\sum_{k \text{ tek}} e^{-k^2 t}\,\frac{\sin k\theta}{k} . $$
$t = 1$ anında $\sin 3\theta$ dalgasının önündeki çarpan $e^{-9} \approx 0.0001$'dir. Demek ki bir birim zaman sonra sıcaklık neredeyse tek bir dalgadır ve $u(\pi/2, 1) \approx 4/(\pi e) \approx 0.468$ olur. Aynı seri $t = 0$ anında üç soru doğurur. $\theta = \pi/2$ noktasında $1 - 1/3 + 1/5 - \cdots = \pi/4$ Leibniz serisini verir. 0'daki sıçramanın yakınında kısmi toplamları fonksiyonu aşar ve tepeleri 1'e değil, $1.17898$'e yakınsar. Parseval özdeşliği katsayılarını $(8/\pi^2)\sum_{k \text{ tek}} 1/k^2 = 1$ toplamına dönüştürür ve buradan iki satırda $\sum 1/n^2 = \pi^2/6$ çıkar. Bu kitap, böyle bir serinin ne zaman ve hangi anlamda yakınsadığını söyler. Sonra seriyi, bütün doğru üzerindeki bir fonksiyon için bir integralle, sonlu bir grup üzerindeki bir fonksiyon için sonlu bir toplamla değiştirir. @fig:n8-chapter-graph içindeki resim, kitabın dört kesimdeki on iki bölümünü ve bölümlerin birbirine nasıl bağlı olduğunu gösteriyor.

::: figure fig:n8-chapter-graph {fig=n8-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla ve dört kesim için çizilmiş çerçeveler içinde. Boyalı Bölüm 1, 2, 3, 5 ve 6 çekirdek bölümlerdir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine bir ok yoluyla ulaşan her bölümü de kullanır; bu yüzden Bölüm 12, Bölüm 1-8'i kullanır. Bir bölüm, kullandığı bir bölümün çoğu zaman yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Yalnızca başka hiçbir ok yolunun vermediği oklar çizilmiştir. Bölüm 3'ten Bölüm 10'a giden ok, Bölüm 5'ten Bölüm 6'ya giden oku keser ve bu okların hiçbir çizimi bütün kesişmelerden kaçınamaz.
:::

## Neden okunmalı

Fourier analizi bir fonksiyonu bir dalgalar toplamı olarak yazar. Çember üzerindeki bir $e^{in\theta}$ dalgası ya da doğru üzerindeki bir $e^{2\pi i x\xi}$ dalgası, türevi alınacak, ötelenecek ve evrişimi alınacak en basit fonksiyondur. Bu işlemlerin her biri dalgayı bir sayıyla çarpar. Bu yüzden sabit katsayılı bir doğrusal denklem, her dalga için, sayılar arasında tek bir denkleme dönüşür. Yukarıdaki ısı denklemi böyle çözüldü. Aynı fikir $\zeta(2) = \pi^2/6$ değerini bulur ve Weyl'in, $n\sqrt{2}$ sayılarının kesir kısımlarının $[0, 1]$ aralığını eşit biçimde doldurduğunu söyleyen teoremini ispatlar. $n\sqrt{2}$ katlarının ilk 1000'inden 501'inin kesir kısmı $1/2$'den küçüktür. Yeterince sık örneklenen bir sinyalin neden örneklerinden geri elde edilebildiğini açıklar. Hızlı Fourier dönüşümünü de verir; bu yöntem 1024 nokta üzerindeki ayrık dönüşümü $1\,048\,576$ çarpma yerine 5120 çarpmayla hesaplar.

Zor sorular yakınsaklıkla ilgilidir. Sürekli bir fonksiyonun Fourier serisi bir noktada ıraksayabilir, oysa kısmi toplamlarının ortalamaları her zaman fonksiyona yakınsar. Doğru üzerinde serinin yerini bir integral, yani Fourier dönüşümü alır. Kitabın dönüm noktası şunu söyler: Fourier dönüşümü, ılımlı distribüsyonlar uzayının bir izomorfizmasıdır ve $L^2(\mathbb{R}^n)$'ye kısıtlaması üniter bir dönüşümdür. Bu tek dönüşümle deltanın ve bir polinomun da dönüşümü olur.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- periyodik bir fonksiyonun Fourier katsayılarını hesaplamak, pürüzsüzlüğünü katsayıların azalmasından okumak ve $\sum 1/n^2$, $\sum 1/n^4$ ve $\sum 1/(1 + n^2)$ gibi serilerin toplamını bunlarla bulmak;
- Dini testiyle ve Dirichlet ile Jordan'ın testiyle bir Fourier serisinin bir noktada yakınsayıp yakınsamadığına karar vermek ve yakınsamadığında onu Cesàro ve Abel ortalamalarıyla toplamak;
- Dirichlet, Fejér ve Poisson çekirdeklerini kullanmak ve Gibbs olayını açıklamak;
- Parseval özdeşliğini ispatlamak, çember üzerindeki Sobolev uzaylarında hesap yapmak ve izoperimetrik eşitsizlik ile Weyl'in eşit dağılım teoremini Fourier serileriyle ispatlamak;
- $\mathbb{R}^n$ üzerinde Fourier dönüşümlerini hesaplamak, bunları Schwartz uzayında ters çevirmek ve dönüşümü Plancherel teoremiyle $L^2$'nin üniter bir dönüşümüne genişletmek;
- Poisson toplama formülünü, teta fonksiyonunun dönüşüm yasasını ve örnekleme teoremini ispatlamak;
- delta, bir polinom ya da Dirac tarağı gibi bir ılımlı distribüsyonun Fourier dönüşümünü hesaplamak ve dönüm noktasını ifade edip ispatlamak;
- sonlu değişmeli bir grubun karakterlerini ve Fourier dönüşümünü hesaplamak ve hızlı Fourier dönüşümünün işlemlerini saymak;
- $\mathbb{R}^n$'nin, çemberin, $\mathbb{Z}$'nin ve sonlu değişmeli grupların dual gruplarını söylemek ve Pontryagin dualite teoremini ifade etmek;
- Heisenberg ve Hardy belirsizlik ilkelerini ve Paley-Wiener teoremini ispatlamak;
- $\mathbb{R}^n$ üzerinde ısı, dalga, Laplace ve Schrödinger denklemlerini Fourier dönüşümüyle çözmek.

## Bu kitap kimler için

Kitap, N5 Karmaşık Analiz ve N7 Fonksiyonel Analiz kitaplarını bitirmiş dördüncü sınıf üniversite öğrencileri içindir. Kendi kendine öğrenen yetişkinler için de yazılmıştır. Dördüncü yılın ilk analiz kitabıdır. N9 Kısmi Diferansiyel Denklemler, N12 Spektral Teori, N13 Harmonik Analiz, N23 Özel Fonksiyonlar, Asimptotik ve Yaklaşım ile N24 İntegral Denklemleri bu kitaptan başlar. D8 Toplamsal Kombinatorik ve C6 Sinyal İşleme de bu kitaptan başlar.

N7'nin bu kitaba giden yolunda belirttiği gibi, N7'nin çekirdeği olan Bölüm 1-5'e ve Bölüm 6-10 ile 12'ye ihtiyacınız var. Bunlar Parseval özdeşliğiyle birlikte ortonormal tabanları, Banach-Steinhaus teoremini, zayıf-yıldız topolojiyi ve distribüsyonları verir. Bu kitap N7, Bölüm 11'deki Banach cebirlerini de kullanır; N7'nin bu kitaba giden yolu o bölümün adını anmaz. Kısım 3.5'te Wiener cebiriyle karşılaşırsınız, Kısım 10.3 ve 10.4 ise o bölümdeki Gelfand dönüşümünü kullanır.

N5'ten çekirdek olan Bölüm 1-6'ya ve Bölüm 8, 11 ve 12'ye ihtiyacınız var; N5'te bu kitaba giden bir yol yoktur. Bu bölümler rezidülerle Fourier integrallerini, diskin Poisson çekirdeğini ve bir tam fonksiyonun mertebesini verir. Ayrıca, dönüşüm yasasını bu kitabın Bölüm 7'sinin ispatladığı teta fonksiyonunu verirler.

N6'dan, N6'nın harmonik analize ve kısmi diferansiyel denklemlere giden yolunda belirttiği gibi, çekirdek olan Bölüm 1-6'ya ve Bölüm 7, 8, 10 ve 11'e ihtiyacınız var. Bunlar Fubini teoremini ve evrişimi, Young eşitsizliğiyle birlikte $L^p$ uzaylarını, maksimal fonksiyonu, Lebesgue noktalarını ve $\mathbb{R}^n$'deki Gauss integrallerini verir. Kısım 3.6 ve Bölüm 10, N7'nin de kullandığı N6, Bölüm 12'deki Riesz temsil teoremini ve Haar ölçüsünü de kullanır.

N3'ten, N3'ün N6'ya ve N7'ye giden yolunda belirttiği gibi, çekirdek olan Bölüm 1-7'ye ve Bölüm 8, 9, 12 ve 13'e ihtiyacınız var. Bunlar M-testini, Fourier serisi ıraksayan sürekli bir fonksiyonu ve sınırlı değişimli fonksiyonları verir. Bölüm 2-4 ayrıca trigonometrik polinomların yoğunluğunu kullanır; N3, Bölüm 14 bunu Stone-Weierstrass teoremiyle ispatlar. A2'den onun analiz yoluna, yani Bölüm 1-6, 8, 9 ve 13'e ihtiyacınız var. A2'nin Bölüm 8'i ayrık Fourier dönüşümünü kurar ve testere dişinin katsayılarını hesaplar. Bölüm 10 için G1'den Bölüm 3'ün topolojik gruplarına, Bölüm 5'in kompakt uzaylarına, Bölüm 9'un Tychonoff teoremine ve Bölüm 12'nin kompakt-açık topolojisine ihtiyacınız var. Bölüm 4 ve 12, N2, Bölüm 13 ve 15'teki Green teoremini ve ısı denklemini kullanır. Bölüm 5, N1, Bölüm 12'nin has olmayan integrallerini; Bölüm 9 ise F1, Bölüm 9'un kalan sınıflarını ve S23, Bölüm 10'un birim köklerini kullanır.

Bu kitabın kapanışında A1 ve F3 ile okul ciltleri de vardır. Önce @sec:n8-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten N5, N6, N7, N3 ya da A2 kısmını belirtir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım, katsayılarını ya da dönüşümünü elle hesaplayabileceğiniz bir fonksiyonla başlar. Sonra tanımları, tam ispatlı teoremleri ve daha fazla örneği verir. Uzun bir ispat, numaralı adımlarla bir plan sunarak başlar ve ispat bu planı izler. “Dikkat” adlı bir kutu, kolayca yapılabilecek bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler arasında kare dalganın kısmi toplamları, teta fonksiyonunun toplamı, hızlı Fourier dönüşümü ve uzun bir aralıktaki ısı denklemi vardır. Programlar, kitabın kaynağındaki `examples/N8` klasöründedir ve sayılarını kesin değerlerle karşılaştıran testler içerir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de çember üzerindeki Fourier serileri, ters çevrilmesiyle birlikte $\mathbb{R}^n$ üzerindeki Fourier dönüşümü ve Poisson toplama formülü vardır. Schwartz uzayı, ılımlı distribüsyonlar ve Pontryagin duali de vardır. Bu kitabın birçok tanımı ve teoremi Mathlib'deki adlarıyla ilişkilendirilmiştir ve her bölümde Lean ile bir alıştırma vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean'in nasıl okunacağını F1, Kısım 1.6'dan başlayarak öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmın birlikte kullanımı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden ve kitaplardan alınmıştır. Her alıştırmanın, bölümün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları uzundur ya da sonraki kitapların araçlarını gerektirir. $L^2$'deki bir fonksiyonun Fourier serisinin hemen her yerde yakınsadığını söyleyen Carleson teoremi bunlardan biridir. Metin bunların her birini işaretler, ispatının nerede bulunacağını söyler ve onu örnekler üzerinde kontrol eder. Yedi bölüm bir Bağlantı kısmıyla biter: Kısım 2.9, 4.8, 5.8, 7.7, 9.8, 10.8 ve 12.7. Bu kısım, bölümün kapanışın dışındaki bir kitapla nerede buluştuğunu gösterir. Bu kitaplar N4 Adi Diferansiyel Denklemler, N10 Dinamik Sistemler, P3 Olasılık Teorisi, C1 Sayısal Analiz ve A8 Sonlu Grupların Temsilleri'dir. Bu kitabın hiçbir sonraki kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okunmalı

İspatlar bu kitabın ana içeriğidir. Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce, birkaç dakika boyunca fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Bir teoremi okumadan önce hesap yapın. Beş fonksiyon bütün kitap boyunca geri gelir.

- $(-\pi, \pi)$ üzerindeki $\operatorname{sign}\theta$ kare dalgası. Katsayıları, tek sayı olan $n$ için $2/(\pi i n)$, çift sayı olan $n$ için 0'dır. Sıçraması olan bir fonksiyonun katsayıları gibi, $1/n$ gibi azalırlar. Kısmi toplamları, sıçramanın yakınında fonksiyonu sıçramanın yaklaşık $\%9$'u kadar aşar.
- $[-\pi, \pi]$ üzerindeki $|\theta|$ üçgen dalgası. Katsayıları $n = 0$ için $\pi/2$, tek sayı olan $n$ için $-2/(\pi n^2)$ ve öteki çift $n$ sayıları için 0'dır. Serisi düzgün yakınsar. $\theta = 0$ noktasında $\sum_{k \text{ tek}} 1/k^2 = \pi^2/8$ toplamını verir; Parseval özdeşliği ise $\sum 1/n^4 = \pi^4/90 \approx 1.0823$ verir.
- A2'deki ve N7, Kısım 2.6'daki, $(-\pi, \pi)$ üzerindeki $\theta$ testere dişi. Katsayıları $n \neq 0$ için $(-1)^n i/n$ ve $n = 0$ için 0'dır.
- $\mathbb{R}$ üzerindeki $e^{-\pi x^2}$ Gauss fonksiyonu. Kendi Fourier dönüşümüdür ve integrali 1'dir.
- N5'teki, $0 \le r < 1$ için $P_r(\theta) = (1 - r^2)/(1 - 2r\cos\theta + r^2)$ Poisson çekirdeği. Katsayıları $r^{|n|}$'dir. Doğru üzerindeki biçimi olan, $y > 0$ için $y/(\pi(x^2 + y^2))$ fonksiyonunun dönüşümü $e^{-2\pi y|\xi|}$'dir.

Genel bir teoremi okumadan önce, onu bunlardan birinde kontrol edin.

Her teoremi önce çember üzerinde ya da sonlu bir grup üzerinde görün. $\mathbb{R}^n$ üzerindeki teoremlerin çoğunun, dönüşümün bir dizi olduğu çember üzerinde ve dönüşümün sonlu bir toplam olduğu sonlu bir grup üzerinde bir sürümü vardır. O sürümü yazın ve kontrol edin. Metin de aynısını yapar, sonra $\mathbb{R}^n$ üzerinde neyin değiştiğini gösterir.

Küçük bir durumu elle yaptıktan sonra bölümün programını çalıştırın. Kare dalganın kısmi toplamlarının tepesi, sıfırdan farklı 5 terimle 1.1823, 10 terimle 1.1798 ve 50 terimle 1.1790'dır ve 1.17898'e yakınsar. $\vartheta(t) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 t}$ teta fonksiyonu için $\vartheta(1) \approx 1.0864$'tür ve program bu değeri kapalı bir biçimle karşılaştırarak kontrol eder. 1024 nokta üzerindeki hızlı Fourier dönüşümü 5120 çarpma, doğrudan toplam ise $1024^2 = 1\,048\,576$ çarpma gerektirir.

## Gösterim

$\mathbb{T}$, $\mathbb{R}/2\pi\mathbb{Z}$ çemberidir ve $\mathbb{T}$ üzerindeki bir fonksiyon, $\mathbb{R}$ üzerinde periyodu $2\pi$ olan bir fonksiyondur. $\mathbb{T}$ üzerindeki integraller $d\theta/2\pi$ ölçüsüyle alınır; böylece $\mathbb{T}$'nin ölçüsü 1 olur. N6, $\mathbb{T}$ harfini $\mathbb{C}$'deki birim çember için kullanır ve $\theta \mapsto e^{i\theta}$ dönüşümü ikisini özdeşleştirir. $\mathbb{T}$ üzerindeki bir $f$ için $\hat{f}(n)$ onun $n$-inci Fourier katsayısı, $S_N f$ ise serisinin $-N$'den $N$'ye kısmi toplamıdır. $D_N$, $F_N$ ve $P_r$; Dirichlet, Fejér ve Poisson çekirdekleridir. Demek ki $S_N f = f * D_N$'dir ve $F_N$, $D_n$ çekirdeklerinin bir ortalamasıdır. $f * g$; $\mathbb{T}$, $\mathbb{R}^n$ ya da bir grup üzerinde $f$ ile $g$'nin evrişimidir. $\mathbb{R}^n$ üzerindeki bir $f$ için $\hat{f}$ ve $\mathcal{F}f$ onun Fourier dönüşümü, $\check{f}$ ise ters dönüşümüdür. $e(x)$, $e^{2\pi i x}$'tir. $\mathcal{S}(\mathbb{R}^n)$ Schwartz uzayı, $\mathcal{S}'(\mathbb{R}^n)$ ılımlı distribüsyonlar uzayıdır. $H^s$, $\mathbb{T}$ ya da $\mathbb{R}^n$ üzerinde $s$ mertebeli Sobolev uzayıdır. Değişmeli bir $G$ grubu için $\widehat{G}$ onun dual grubudur.

Bütün kitapta iki uzlaşım geçerlidir. Çember üzerinde katsayılar şöyledir:
$$ \hat{f}(n) = \frac{1}{2\pi}\int_{-\pi}^{\pi} f(\theta)\,e^{-in\theta}\,d\theta , $$
$\mathbb{R}^n$ üzerinde ise dönüşüm ve tersi şöyledir:
$$ \hat{f}(\xi) = \int_{\mathbb{R}^n} f(x)\,e^{-2\pi i x \cdot \xi}\,dx , \qquad f(x) = \int_{\mathbb{R}^n} \hat{f}(\xi)\,e^{2\pi i x \cdot \xi}\,d\xi . $$
İkinci uzlaşımla $e^{-\pi x^2}$ kendi dönüşümüdür ve ters çevirme formülünde sabit yoktur. Mathlib de aynı uzlaşımı kullanır. N5, Kısım 6.5 ise $\mathbb{R}$ üzerinde $e^{-i\xi x}$ çekirdeğini kullanır. Onun $\int f(x)\,e^{-i\xi x}\,dx$ integrali, bu kitapta $\hat{f}(\xi/2\pi)$'dir.

Bazı harflerin önceki kitaplarda başka anlamları vardır. N5, teta fonksiyonunu $\theta$ ile gösterir; bu kitap $\vartheta$ yazar, çünkü $\theta$ çember üzerindeki açıdır. $H^s$ burada bir Sobolev uzayıdır, N6 ise Hausdorff ölçüsünü $\mathcal{H}^s$ ile gösterir. $H$, Hilbert dönüşümüdür. Isı çekirdeği, Bölüm 4'te çember üzerinde $H_t$, Bölüm 12'de $\mathbb{R}^n$ üzerinde $K_t$'dir. “N6, Kısım 8.6” gibi bir gönderme, N6'nın bir kısmını gösterir. Önceki bir kitabın numaralı bir ifadesi de aynı biçimde, önce kitabın adıyla anılır: “N5, Önerme” ve numarası.

## Dört kesim

Bölüm 1-4'ten oluşan Kesim I, Fourier serileri hakkındadır. Bölüm 1 katsayıları hesaplar, pürüzsüzlüğü katsayıların azalmasından okur ve Riemann-Lebesgue lemmasını ispatlar. Bölüm 2, serinin bir noktada ne zaman yakınsadığını sorar. Orada Dirichlet, Fejér ve Poisson çekirdekleriyle, Gibbs olayıyla ve serisi ıraksayan sürekli bir fonksiyonla karşılaşırsınız. Bölüm 3 Parseval özdeşliğini, çember üzerindeki Sobolev uzaylarını ve çember üzerindeki ölçüleri verir. Bölüm 4 serileri izoperimetrik eşitsizlikte, Weyl'in eşit dağılım teoreminde ve çember üzerindeki ısı denkleminde kullanır. Bölüm 5-8'den oluşan Kesim II, $\mathbb{R}^n$ üzerindeki Fourier dönüşümü hakkındadır. Bölüm 5 dönüşümü kurar ve Schwartz uzayında ters çevirme formülünü ispatlar. Bölüm 6 Plancherel teoremini ispatlar; orada Hermite fonksiyonlarıyla ve Hilbert dönüşümüyle karşılaşırsınız. Bölüm 7, teta fonksiyonu ve örnekleme teoremiyle birlikte Poisson toplama formülünü ispatlar. Bölüm 8 dönüşümü ılımlı distribüsyonlara genişletir ve dönüm noktasını ispatlar. Bölüm 9 ve 10'dan oluşan Kesim III, gruplar hakkındadır. Bölüm 9 sonlu değişmeli bir grup üzerindeki dönüşümü ve hızlı Fourier dönüşümünü verir. Bölüm 10 seriyi, $\mathbb{R}^n$ üzerindeki dönüşümü ve sonlu dönüşümü tek bir dönüşümün durumları yapar ve Pontryagin dualitesini ispatlar. Bölüm 11 ve 12'den oluşan Kesim IV, belirsizlik ve denklemler hakkındadır. Bölüm 11, bir fonksiyon ile dönüşümünün ikisinin birden küçük olamayacağını ispatlar. Bölüm 12, $\mathbb{R}^n$ üzerinde ısı, dalga, Laplace ve Schrödinger denklemlerini çözer.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve çekirdekten sonraki her yol, sonraki kitaplardan bir gruba çıkar. Her yol, kısımlarının kullandığı her kısmı içerir ve @fig:n8-chapter-graph resmini çizen program bunu kısım kısım kontrol eder.

- Her okur için çekirdek: Bölüm 1, 2, 3, 5 ve 6.
- N9 Kısmi Diferansiyel Denklemler'e ve N11 Eliptik Denklemler'e giden yol: çekirdek, sonra Kısım 4.1, 4.5 ve 4.6, Kısım 7.1-7.3 ve Bölüm 8 ile 12.
- N12 Spektral Teori'ye ve N13 Harmonik Analiz'e giden yol: çekirdek, sonra Kısım 4.1, 4.5 ve 4.6, Kısım 7.1-7.3 ve 7.6 ile Bölüm 8. Bunlardan sonra Kısım 9.1-9.3 ile Bölüm 10 ve 11 gelir.
- C6 Sinyal İşleme'ye giden yol: çekirdek, sonra Kısım 4.1, 4.5 ve 4.6 ile Kısım 7.1-7.3 ve 7.6. Bunlardan sonra Bölüm 9 ile Kısım 11.1, 11.2 ve 11.7 gelir.
- D8 Toplamsal Kombinatorik'e giden yol: Bölüm 1, Kısım 2.1-2.6, Bölüm 3, Kısım 4.4, Bölüm 9 ve Kısım 11.6.
- Bir dönemlik ders: Bölüm 1-3, Kısım 4.1-4.6, Bölüm 5 ve 6 ile Kısım 7.1-7.4 ve 8.1-8.5. Bölüm 9 proje olarak kullanılabilir.
