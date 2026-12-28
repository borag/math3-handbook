---
title: Bu kitap nasıl kullanılır
source: content/N1-calculus/00-front/01-n1-how-to-use.md
source_hash: "86589480"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\tfrac12 + \tfrac14 + \tfrac18 + \cdots$ toplamını alın; on terimden sonra toplam $0.9990234375$ olur. Kaç terim alırsanız alın toplam $1$'i geçmez. $1 + \tfrac12 + \tfrac13 + \cdots$ toplamını alın; toplam dört terimden sonra $2$'yi, on bir terimden sonra $3$'ü, $12\,367$ terimden sonra $10$'u geçer ve sonunda her sayıyı geçer. $1 + 1 + \tfrac12 + \tfrac16 + \cdots + \tfrac1{10!}$ toplamının on bir terimi, yedi doğru ondalık basamakla $e = 2.7182818\ldots$ verir ve Taylor teoremi yedisinin de doğru olduğunu ispatlar. $x^3 = x + 1$ denkleminin tek bir gerçek kökü vardır: $1.324717957244746$. İkiye bölme yöntemi her adımda bu kökün yaklaşık $0.3$ basamağını kazanır, $1.5$'ten başlayan Newton yöntemi ise bir `float64` sayısının $16$ basamağının hepsine $5$ adımda ulaşır. Machin formülü ve arktanjant serisi, $934$ terimden $\pi$'nin ilk $1000$ ondalık basamağını, her basamağın doğru olduğunun ispatıyla birlikte verir. Takagi fonksiyonu testere dişi dalgalarının bir toplamıdır: her noktada süreklidir ve hiçbir noktada türevi yoktur. Bu kitap bu olguların her birini açıklar. Gerçek sayıların aksiyomlarından başlar ve okuldaki analizin ispatsız kullandığı teoremleri ispatlar: limitler, süreklilik, türevler, integraller ve seriler. Dönüm noktası, tamlık aksiyomundan ispatlanan analizin temel teoremidir (@thm:ftc-first, @thm:ftc-second); $\exp$, $\ln$, $\sin$ ve $\cos$ ise Bölüm 16'da kuvvet serilerinden kurulur. @fig:n1-chapter-graph içindeki resim, kitabın beş kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:n1-chapter-graph {fig=n1-front-chapter-graph width=0.95}
Bu kitabın on yedi bölümü, kısa başlıklarla, beş kesimde. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Bir ok zincirinden çıkan bir ok çizilmemiştir. Demek ki Kesim III, Kesim I'i de; Kesim IV, Kesim I ve II'yi de; Kesim V, Kesim II ve III'ü de kullanır. Kesikli ok, geriye giden tek kullanımdır: Bölüm 12, Bölüm 16'nın sinüsünü, kosinüsünü ve $\pi$ sayısını kullanır.
:::

## Neden okumalı

Okulda analiz bir kurallar topluluğudur. $x^3$'ün türevi $3x^2$, $\sin x$'in türevi $\cos x$, $x^2$'nin $0$'dan $1$'e integrali $\tfrac13$'tür. Kurallar okulun fonksiyonları için doğru cevapları verir ve nedenini kimse söylemez. Bazıları başka fonksiyonlarda geçersiz kalır. $0$'daki değeri $0$ olan $x^2 \sin(1/x)$ fonksiyonunun her noktada türevi vardır, ama türevi $0$'da sürekli değildir. $1 - \tfrac12 + \tfrac13 - \cdots$ toplamının terimleri, toplam sizin seçtiğiniz herhangi bir sayı olacak şekilde yeni bir sıraya konabilir. Sürekli fonksiyonların bir dizisi, her noktada, sürekli olmayan bir fonksiyona yakınsayabilir. Bir kuralın ne zaman geçerli olduğunu söylemek için ispatına ihtiyacınız vardır ve ispatlar gerçek sayıların kesin bir betimlemesini gerektirir.

Bu kitap bu betimlemeyi ve ispatları verir. Bölüm 1 tam ve sıralı bir cismin aksiyomlarını ifade eder ve sonraki her teorem bunlardan çıkar. İspatlar F1 İspatlar'ın dilini kullanır: niceleyiciler, kümeler, fonksiyonlar ve tümevarım. Dolayısıyla bu dili gerçek sorular üzerinde, $\varepsilon$ ve $\delta$ ile kullanmayı öğrendiğiniz yer de bu kitaptır. Aynı akıl yürütmeler; analiz, olasılık ve hesaplama üzerine sonraki her kitapta geri gelir.

Kitap hesap da yapar. İkiye bölme, Newton yöntemi, yamuk kuralı, Simpson kuralı, Euler yöntemi ve temel fonksiyonların serilerinin her biri bir hata sınırıyla birlikte gelir. Her biri aynı zamanda Go dilinde kısa bir programdır ve programın testleri sınırı kontrol eder. Kitap bir programın $\ln 2 = 0.6931471805599453$ verdiğini söylediğinde, bu basamaklardan kaçının doğru olduğunu da ispatlar.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- gerçek sayıların aksiyomlarını ifade etmek, bir kümenin supremumunu ve infimumunu bulmak, $\sqrt{2}$'nin var olduğunu ve gerçek sayıların sayılamaz olduğunu ispatlamak;
- bir dizinin verilen bir limiti olduğunu tanımdan ispatlamak, limit cebiriyle ve sıkıştırma teoremiyle limit hesaplamak ve monoton ve sınırlı bir dizinin yakınsadığını ispatlamak;
- Bolzano-Weierstrass teoremini ispatlamak, Cauchy dizilerini kullanmak ve üst limiti ve alt limiti hesaplamak;
- bir serinin yakınsayıp yakınsamadığına karşılaştırma, oran, kök ve alterne seri testleriyle karar vermek ve koşullu yakınsak bir serinin neden herhangi bir toplam verecek şekilde yeniden düzenlenebildiğini açıklamak;
- bir fonksiyonun sürekli olduğunu $\varepsilon$ ve $\delta$ ile ispatlamak ve ara değer teoremini, uç değer teoremini ve düzgün sürekliliği kullanmak;
- türev alma kurallarını, ortalama değer teoremini ve L'Hôpital kuralını ispatlamak ve $f'$ ile $f''$'nin işaretlerinden bir grafik çizmek;
- bir Taylor polinomunun hatasını sınırlamak ve bir kritik noktanın maksimum mu yoksa minimum mu olduğuna yüksek mertebeden türevlerle karar vermek;
- Riemann integralini alt ve üst toplamlarla tanımlamak, sürekli fonksiyonların ve monoton fonksiyonların integrallenebilir olduğunu ispatlamak ve analizin temel teoremini ispatlamak;
- kısmi integrasyonla, değişken değiştirmeyle ve basit kesirlere ayırmayla integral almak, has olmayan bir integralin yakınsayıp yakınsamadığına karar vermek ve $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$ olduğunu ve Stirling formülünü ispatlamak;
- bir bilgisayarın bir sayıyı nasıl sakladığını açıklamak ve kökleri ve integralleri ikiye bölmeyle, sabit nokta yinelemesiyle, Newton yöntemiyle, yamuk kuralıyla, Simpson kuralıyla ve Romberg tablosuyla, her birinin hatası için bir sınırla birlikte bulmak;
- bir fonksiyon dizisinin düzgün yakınsayıp yakınsamadığına karar vermek, teoremlerin koşulları altında bir limitin bir integralle ya da bir türevle sırasını değiştirmek ve Weierstrass yaklaşım teoremini ispatlamak;
- bir kuvvet serisinin yakınsaklık yarıçapını bulmak, terim terim türevini almak ve $\pi$'yi ispatlanmış bir hata sınırıyla çok sayıda basamağa kadar hesaplamak;
- $\exp$, $\ln$, $a^x$, $\sin$, $\cos$ ve $\pi$'yi kuvvet serilerinden tanımlamak, ana özdeşliklerini ispatlamak ve $e$ ile $\pi$'nin irrasyonel olduğunu ispatlamak;
- değişkenlerine ayrılabilir ve doğrusal birinci mertebeden diferansiyel denklemleri çözmek, Picard ve Lindelöf teoremini ispatlamak ve Euler yönteminin hatasını sınırlamak.

## Bu kitap kimler için

Kitap, F1 İspatlar'ı okumuş ya da onu bu kitapla aynı zamanda okuyan, üniversitenin birinci yılındaki öğrenciler içindir. Analizi her gün kullanan ve kurallarının neden geçerli olduğunu ve ne zaman geçersiz kaldığını bilmek isteyen mühendisler, bilim insanları, ekonomistler ve programcılar için de yazılmıştır. Okurların çoğu türevlerle ve integrallerle okulda karşılaşmıştır ve bölümler çoğu zaman okuldaki kuraldan başlar. Kitap bunları bildiğinizi varsaymaz. Her limiti, türevi ve integrali yeniden tanımlar ve her kuralı ispatlar.

F1 İspatlar ve okul cebiri gerekir. Kitap F1'den niceleyicileri, çelişkiyle ispatı, kümeleri ve fonksiyonları, üst sınırları, tümevarımı ve $\sum$ işaretini ve sayılabilir kümeleri kullanır. Okuldan kesirler, kuvvetler, mutlak değerler, karekökler ve sayıları bir doğru üzerinde çizme alışkanlığı gerekir. A1 Doğrusal Cebir ve D1 Ayrık Matematik aynı yılın kitaplarıdır. Bu kitap onları gerektirmez ve onları bu kitabın yanında herhangi bir sırayla okuyabilirsiniz. Önce @sec:n1-are-you-ready kısmındaki testi çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten F1 kısmının ya da okul kitabı kısmının adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

Birçok okur bu konuyu başkalarıyla birlikte öğrenir. On dört bölümün alıştırmaları “Konuşalım” adlı bir parçayla biter. Burada, $0.999\ldots = 1$'in bir olgu mu yoksa bir tanım mı olduğu gibi, bir arkadaşla ya da bir grupla tartışılacak sorular ve başkalarına gösterilecek küçük projeler vardır. Bir arkadaşınıza adım adım açıkladığınız bir ispat, anladığınız bir ispattır.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve F1'in bölümleri.
4. Kısımlar. Her kısım tanımları, tam ispatlarıyla teoremleri ve sayılarla örnekleri verir. Uzun bir ispat planıyla başlar. “Dikkat” adlı bir kutu, var olmayan bir limiti sadeleştirmek ya da iki limitin sırasını buna izin veren bir teorem olmadan değiştirmek gibi, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. On altı algoritma sözde kodla ve Go dilinde programlar olarak yazılmıştır. Programlar, kitabın kaynağındaki `examples/N1` klasöründe, `github.com/tamnd/math3-handbook/examples` modülündedir. Bölüm 1 ve 6'daki `bisection`'dan Bölüm 17'deki `euler`'e kadar, her konu için bir tane olmak üzere on dört paket vardır. Her paketin, programları teoremlerin sınırlarına karşı kontrol eden testleri vardır. Programlar yalnızca Go'nun standart kütüphanesini kullanır, bu yüzden onları çalıştırmak için başka bir şeye ihtiyacınız yoktur.
6. “Lean'de” adlı kutular. Kitabın teoremlerinin çoğu, bir ispatın her adımını kontrol eden bir bilgisayar programı olan Lean'de de ispatlanmıştır ve kısımların çoğunda böyle bir kutu vardır. Kutu, teoremin Lean'deki adını ve Lean'in okuduğu biçimiyle ifadesini verir. Bu kutuları atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak bunları okumayı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bölümün sembollerinin ve her birinin tanımlandığı kısmın bir tablosuyla birlikte bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik kitaplardan alınmıştır. (Hesaplama) ile işaretli alıştırmalar, bir programı çalıştırmanızı, değiştirmenizi ve gördüğünüzü açıklamanızı ister. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

## Nasıl okunmalı

İspatlar bu kitabın ana içeriğidir ve çoğu kısadır. Her ispatı elinizde bir kalemle okuyun. Okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın. Sonra onu birine açıklayın. Limitin tanımında üç niceleyici vardır: “her $\varepsilon > 0$ için öyle bir $N$ vardır ki bütün $n \ge N$ için”. Bu kitaptaki hataların çoğu bunların sırasından gelir. Bir ispat $N$ ya da $\delta$ seçtiğinde, bunun hangi sayılara bağlı olabileceğini sorun.

İspatlamadan önce hesaplayın. $\sqrt[n]{n} \to 1$ olduğunu ispatlamaya çalışmadan önce $\sqrt[n]{n}$'yi $n = 10$, $100$ ve $1000$ için hesaplayın. Bir serinin yakınsadığını ispatlamaya çalışmadan önce ilk terimlerini bir hesap makinesiyle ya da bölümün programıyla toplayın. Bir sayı tablosu neyin doğru olduğunu gösterir ve çoğu zaman nedenini de sezdirir. Hiçbir şeyi ispatlamaz: harmonik seri kayan noktalı sayılarla sınırlı görünür, çünkü bir bilgisayar, toplamın son basamağından küçük terimleri artık eklemez.

Her tanım için bir resim çizin. $L$'ye yakınsayan bir dizi, $L - \varepsilon$ ile $L + \varepsilon$ arasındaki şeride girer ve orada kalır. $a$'da sürekli bir fonksiyon, $a$ çevresindeki küçük bir aralığı $f(a)$ çevresindeki bir şeridin içine gönderir. Bir alt toplam, bir grafiğin altındaki bir merdivendir. Kitaptaki ispatların çoğu böyle bir resimden başlar ve her bölümün resimleri onu sizin için çizer.

Her teoremi, geçersiz kaldığı bir örnekle test edin. Uç değer teoremi kapalı ve sınırlı bir aralık ve sürekli bir fonksiyon gerektirir. En büyük değeri olmayan, $(0, 1)$ üzerinde bir fonksiyon ve $[0, 1]$ üzerinde tek bir sıçraması olan bir fonksiyon bulun. Bir teoremin her varsayımı, onsuz teoremi bozan bir fonksiyon bulunduğu için oradadır ve bölüm çoğunlukla o fonksiyonu gösterir.

## Gösterim

$\mathbb{N} = \{0, 1, 2, \dots\}$, F1'deki gibi, doğal sayılar kümesidir; $\mathbb{Z}$, $\mathbb{Q}$ ve $\mathbb{R}$ tam sayılar, rasyonel sayılar ve gerçek sayılardır. Bir $(a_n)$ dizisi, $(r^n)_{n \ge 0}$ dizisinde olduğu gibi indisinin $0$'dan başladığı söylenmedikçe, pozitif tam sayılar üzerinde bir fonksiyondur. $[a, b]$ kapalı, $(a, b)$ açık bir aralıktır ve açık bir aralığı bir sayı ikilisinden bağlam ayırt eder. $\sup S$ ve $\inf S$, bir $S$ kümesinin supremumu ve infimumudur. $a_n \to L$, $(a_n)$ dizisinin $L$'ye yakınsadığını söyler; $\infty$ ise bir gerçek sayı değildir. $x \to a^+$ ve $x \to a^-$, bir fonksiyonun sağdan ve soldan limitlerini verir.

$f'$ ve $\dfrac{df}{dx}$ türev, $f''$ ve $f^{(n)}$ yüksek mertebeden türevlerdir. $C^k$, $k$ tane sürekli türevi olan fonksiyonların sınıfıdır. $T_n$, $n$ dereceli Taylor polinomu, $R_n$ onun kalanıdır. Bölüm 13'te ise $T_n(f)$ yamuk kuralıdır. $\int_a^b f$ integral, $[G]_a^b = G(b) - G(a)$'dır ve $\int_a^\infty f$ has olmayan bir integraldir. Her bölüm, Bölüm 10'un Riemann toplamları, Bölüm 13'ün saklanan $\operatorname{fl}(x)$ sayısı ve Bölüm 14'ün düzgün normu gibi öteki sembollerini, onları ilk kullandığı yerde tanımlar. Her bölümün özeti sembollerini bir tabloda listeler.

$\exp$, $\ln$, $\sin$, $\cos$, $\tan$, $\arctan$, $\sinh$ ve $\cosh$, Bölüm 16'nın temel fonksiyonlarıdır ve $a > 0$ için $a^x = \exp(x \ln a)$ olur. Bölüm 11, Bölüm 16 $\ell = \ln$ olduğunu ispatlamadan önce, $\ln$ için $\ell(x) = \int_1^x dt/t$ yazar. Açılar radyan cinsindendir. $\pi$ sayısı Bölüm 1 ile 15 arasındaki örneklerde okuldaki anlamını taşır; Bölüm 16 onu kosinüsün ilk pozitif sıfırının iki katı olarak tanımlar (@def:pi). Sözde kod dizileri 1'den, Go programları ise 0'dan başlayarak numaralar. “F1, Kısım 7.2” gibi bir gönderme F1'in bir kısmını gösterir.

## Beş kesim

Kesim I, Bölüm 1 ile 6 arası, gerçek sayıları ve limitleri verir. Bölüm 1 tam ve sıralı bir cismin aksiyomlarını ifade eder ve Arşimet özelliğini, köklerin varlığını ve gerçek sayıların sayılamaz olduğunu ispatlar. Bölüm 2 bir dizinin limitini ve limit cebirini tanımlar. Bölüm 3 tamlığı, monoton ve sınırlı dizilerin yakınsadığını ispatlamak, $e$'yi tanımlamak ve Bolzano ile Weierstrass'ın ve Cauchy'nin teoremlerini ispatlamak için kullanır. Bölüm 4 sayı serilerini ve testlerini işler. Bölüm 5 bir fonksiyonun limitini ve sürekliliği, tuhaf fonksiyonlardan bir galeriyle birlikte tanımlar. Bölüm 6 ara değer teoremini ve uç değer teoremini ispatlar, düzgün sürekliliği ve ters fonksiyonları işler.

Kesim II, Bölüm 7 ile 9 arası, türevleri verir. Bölüm 7 türevi fark bölümlerinin limiti olarak tanımlar, onu en iyi doğrusal yaklaşım olarak yazar ve kurallarını ispatlar. Bölüm 8 ortalama değer teoremini ispatlar ve ondan monotonluğu, L'Hôpital kuralını, dışbükeyliği ve grafik çizimini çıkarır. Bölüm 9 Taylor teoremini Lagrange, Cauchy ve Peano kalanlarıyla ispatlar ve Taylor serisinin toplamı olmayan pürüzsüz bir fonksiyon gösterir.

Kesim III, Bölüm 10 ile 13 arası, integralleri verir. Bölüm 10 Riemann integralini alt ve üst toplamlarla tanımlar. Bölüm 11 dönüm noktası olan analizin temel teoremini ispatlar ve logaritmayı bir integral olarak tanımlar. Bölüm 12, Gauss integraline ve Stirling formülüne kadar, integral alma tekniklerini ve has olmayan integralleri verir. Bölüm 13 hesaplamaya geçer: kayan noktalı sayılar, ikiye bölme, sabit noktalar, Newton yöntemi, sayısal integrasyon ve Richardson ekstrapolasyonu.

Kesim IV, Bölüm 14 ile 16 arası, fonksiyon serilerini ve temel fonksiyonları verir. Bölüm 14 düzgün yakınsaklığı, Takagi fonksiyonunu ve Weierstrass yaklaşım teoremini işler. Bölüm 15 kuvvet serilerini, Abel teoremini ve $\pi$'nin basamaklarını işler. Bölüm 16 $\exp$, $\ln$, $\sin$, $\cos$ ve bunların akrabalarını kuvvet serilerinden kurar, $\pi$'yi tanımlar ve $e$ ile $\pi$'nin irrasyonel olduğunu ispatlar.

Kesim V, Bölüm 17, diferansiyel denklemlere ilk bakıştır. Büyümenin, soğumanın ve osilatörün denklemlerini çözer, Picard ve Lindelöf teoremini ispatlar ve çözümleri Euler ve Heun yöntemleriyle hesaplar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Her okur için çekirdek: Bölüm 1 ile 11 arası. Bu bölümler gerçek sayıları, limitleri, türevleri, integralleri ve temel teoremi verir.
- Bir dönemlik ders: Kısım 1.8, 3.5 ve 4.7 dışında çekirdek. Sonraki bölümlerden yalnızca Bölüm 15 ve 16 bu üç kısmı kullanır.
- İkinci bir ders: Kısım 3.5 ve 4.7, sonra Bölüm 14, 15, 16, 12, 13 ve 17, bu sırayla.
- A2 İleri Doğrusal Cebir'e giden yol: Bölüm 1 ile 4 arası, sonra Kısım 13.1. A2, Kesim I'in dizilerini ve serilerini matrislerin normları için, Kısım 13.1'in kayan noktalı sayılarını ise son bölümü için kullanır. A2'nin Kısım 8.7'si, Bölüm 5 ve 6'yı gerektiren Bölüm 10'un integralini de kullanır.
- N2 Çok Değişkenli Analiz, N3 Gerçek Analiz ve P1 Olasılık'a giden yol: kitabın tamamı. N2 ve N3 beş kesimin hepsinden, P1 ise ilk dördünden kısımlara gönderme yapar. P1 en çok Bölüm 4, 12, 15 ve 16'yı kullanır: seriler, has olmayan integraller, Stirling formülü, kuvvet serileri ve $(1 + x/n)^n \to e^x$ limiti.
- Hesaplamaya, N2 ve A2'den sonra C1 Sayısal Analiz'e giden yol: çekirdek, sonra Bölüm 13, Kesim IV ve Bölüm 17.

Bölüm 12, Bölüm 16'nın sinüsünü, kosinüsünü ve $\pi$'sini kullanır. Sırayla okuyorsanız Bölüm 12'de bunların okuldaki anlamını kullanın ve kullandığınız her olguyu Bölüm 16'nın ispatladığını sonra kontrol edin.
