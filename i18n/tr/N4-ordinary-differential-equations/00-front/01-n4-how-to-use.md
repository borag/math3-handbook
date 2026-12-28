---
title: Bu kitap nasıl kullanılır
source: content/N4-ordinary-differential-equations/00-front/01-n4-how-to-use.md
source_hash: "1bb2f408"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sarkaç salınır, bir nüfus besin tükenene kadar büyür, bir devrede akım akar, bir gölde iki balık türü birbiriyle yarışır. Bunların her biri bir diferansiyel denklemle anlatılır: bir durumun değişim hızını durumun kendisinden veren bir kural. N1 Analiz ilk örnekleri formüllerle çözdü, N3 Gerçek Analiz de bir başlangıç değer probleminin çözümünün var ve tek olduğunu ispatladı. Çoğu denklemin kapalı biçimde bir çözümü yoktur. Bu kitap, bu denklemler hakkında yine de neler söyleyebileceğinizi gösterir. Bir çözümün bütün zamanlar için var olduğunu ya da patladığını ispatlayabilirsiniz. Çözümü bilinen bir doğrulukla hesaplayabilir ya da bir seriye açabilirsiniz. Bir denge noktasının kararlı olup olmadığına karar verebilir, bir kapalı yörüngenin, onun için bir formül olmadan, var olduğunu ispatlayabilirsiniz. @fig:n4-chapter-graph içindeki resim, kitabın dört kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:n4-chapter-graph {fig=n4-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, dört kesimde. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. İki okluk bir zincirden çıkan ok çizilmemiştir. Bu yüzden Kesim IV, Kesim I'i de kullanır. Kesim II ve III birbirini kullanmaz.
:::

## Neden okumalı

Diferansiyel denklemler doğa bilimlerinin ve mühendisliğin dilidir. Newton yasaları, bir devrenin denklemleri, salgın ve kimyasal tepkime modelleri ve bir robot kolunun denklemleri, adi diferansiyel denklem sistemleridir. Aynı denklemler saf matematiğin içinde de karşımıza çıkar. Bir yüzey üzerindeki jeodezikler, topolojideki vektör alanlarının akışları ve sayı teorisinin ve fiziğin özel fonksiyonları, bu tür sistemlerin çözümleridir.

Kitap bir denkleme iki açıdan bakar. Birinci bakış N1'in bakışıdır: çözümü bir formülle, bir seriyle ya da bir programla bulmak. İkinci bakış bütün çözümlere birlikte, bir akışın yörüngeleri olarak bakar ve onların biçimi hakkında sorular sorar. Zaman ilerledikçe çözümler nereye gider? Hangi durumlar yakınlarındaki durumları kendine çeker? Bir çözüm başladığı yere geri döner mi? İkinci bakış Poincaré'ye uzanır ve kitabın dönüm noktası olan Poincaré-Bendixson teoremi, bu bakışın ilk büyük sonucudur. Teorem, düzlemdeki bir çözümün ne zaman bir kapalı yörüngeye yaklaşmak zorunda olduğunu söyler.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- birinci mertebeden standart denklemleri çözmek ve bir otonom denklemin davranışını faz doğrusundan okumak;
- sabit katsayılı her doğrusal sistemi matris üsteliyle çözmek ve düzlemdeki doğrusal sistemleri iz ve determinanta göre sınıflandırmak;
- bir maksimal çözümün var olduğunu ispatlamak, bu çözümün bütün zamanlar için var olup olmadığına karar vermek ve bir otonom sistemin akışını kullanmak;
- iki çözümün farkını Grönwall eşitsizliğiyle sınırlamak, bir çözümün başlangıç değerine göre türevini almak ve bir Runge-Kutta hesabının hatasını değerlendirmek;
- temel matrislerle ve Wronskiyenle çalışmak ve periyodik katsayılı bir doğrusal sistemin kararlılığına Floquet teorisiyle karar vermek;
- adi noktalarda ve düzgün tekil noktalarda seri çözümleri bulmak; başlıca örnekler Legendre ve Bessel denklemleridir;
- sınır değer problemlerini Green fonksiyonlarıyla çözmek ve bir fonksiyonu bir Sturm-Liouville probleminin özfonksiyonlarına göre açmak;
- bir denge noktasının kararlılığına doğrusallaştırmayla ve bir Lyapunov fonksiyonuyla karar vermek;
- düzlemde faz portreleri çizmek ve okumak, bir periyodik yörüngenin var olduğunu ya da var olmadığını ispatlamak ve Poincaré-Bendixson teoremini uygulamak.

## Bu kitap kimler için

Kitap, N2 Çok Değişkenli Analiz, N3 Gerçek Analiz ve A2 İleri Doğrusal Cebir kitaplarını bitirmiş, üniversitenin ikinci yılındaki öğrenciler içindir. Diferansiyel denklemler teorisini tam ispatlarıyla isteyen, kendi başına öğrenen yetişkinler için de yazılmıştır. Diferansiyel denklemleri kullanan bilim insanları ve mühendisler kitapta daha kısa bir yol izleyebilir (aşağıdaki “Okuma yolları” başlığına bakın). N9 Kısmi Diferansiyel Denklemler, N10 Dinamik Sistemler ve N23 Özel Fonksiyonlar, Asimptotik ve Yaklaşım bu kitaptan başlar.

N1, Bölüm 17'deki denklemler gerekir: değişkenlerine ayrılabilir ve doğrusal denklemler, yön alanları, kısa bir aralıkta Picard-Lindelöf teoremi ve Euler yöntemi. A1, Bölüm 9'daki ve A2, Bölüm 6'daki matris üsteli ve Jordan biçimi, N2'deki türev ve eğrisel integraller, N3'teki büzülme ilkesi ve kompaktlık da gerekir. Önce @sec:n4-are-you-ready kısmındaki testi çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten N1, N2, N3, A1 ya da A2 kısmının adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım tanımları, tam ispatlarıyla teoremleri ve örnekleri verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Çoğu bölüm, Go dilinde bir programla birlikte bir algoritma verir. Örnekler: bir Runge-Kutta çözücüsü, bir matrisin üsteli, bir seri çözüm, bir sınır değer çözücüsü ve bir Poincaré dönüşümü. Programlar, kitabın kaynağındaki `examples/N4` klasöründedir ve onları kontrol eden testlerle birliktedir. Faz portrelerinin ve çözümlerin resimlerinin çoğu, böyle bir programın çıktısından çizilmiştir.
6. “Lean'de” adlı kutular. Kitabın bazı teoremleri, bir ispatın her adımını kontrol eden bir bilgisayar programı olan Lean ile de ispatlanmıştır. Kutu, teoremin Lean'deki adını ve Lean'in okuduğu biçimiyle ifadesini verir. Bu kutuları atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak bunları okumayı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

## Nasıl okunmalı

Önce resmi çizin. Bir denklemi çözmeden önce yön alanını ya da faz portresini elle çizin. Denge noktalarını, alanın bir bileşeninin sıfır olduğu eğrileri ve bu eğrilerin arasında alanın yönünü bulun. Sonra çiziminizi bir programla kontrol edin. Kesim III ve IV'teki teoremlerin çoğu, bu türden bir resmi bir ispata dönüştürür.

Her ispatı elinizde bir kalemle okuyun. Kesim I'deki varlık ispatları büzülme ilkesini ve Grönwall eşitsizliğini tekrar tekrar kullanır. Kesim II'deki ispatlar A1 ve A2'nin doğrusal cebirini kullanır. Kesim IV'teki ispatlar N2'deki Jordan eğri teoremini kullanır. Bir ispatı okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Hesaplanmış bir çözüme gerekçesiz güvenmeyin. Bir program her denklem için sayılar verir; çözümü patlayan ya da tek olmayan bir denklem için de. Bölüm 4, bir hesabın hatasının nasıl sınırlanacağını ve hangi durumlarda hiçbir sınırın mümkün olmadığını gösterir.

## Gösterim

Bir nokta ya da bir üst tırnak zamana göre türevdir: $\dot x = x' = dx/dt$. Bir denklem sistemi $x' = f(t, x)$ biçimindedir ve $x$, $\mathbb{R}^n$ içindedir; bir otonom sistem $x' = f(x)$ biçimindedir. Bir otonom sistemin akışı $\varphi_t(x)$ ya da $\varphi(t, x)$ ile gösterilir: $x$'ten başlayan çözümün $t$ anındaki değeri. Bir $A$ kare matrisinin üsteli $e^{A}$'dır ve $e^{tA}$, $x' = Ax$ sisteminin akışıdır. Bir $x' = A(t)x$ doğrusal sistemi için bir temel matris $\Phi(t)$, esas matris $\Phi(t, s)$ ile gösterilir. Wronskiyen $W$, bir Green fonksiyonu $G(t, s)$ ile gösterilir; $\dot V$ de bir $V$ fonksiyonunun bir sistemin çözümleri boyunca türevidir. Bir $x$ noktasının $\omega$-limit kümesi $\omega(x)$'tir. “N3, Teorem 8.4” gibi bir gönderme, N3'teki numaralı bir ifadeyi gösterir.

## Dört kesim

Kesim I, Bölüm 1 ile 4 arası, çözümler hakkındadır. Bölüm 1 birinci mertebeden standart denklemleri çözer ve otonom denklemleri faz doğrularından okur. Bölüm 2 sabit katsayılı her doğrusal sistemi matris üsteliyle çözer ve düzlemdeki doğrusal sistemleri sınıflandırır. Bölüm 3 maksimal çözümlerin var olduğunu ispatlar ve akışı kurar. Bölüm 4 çözümlerin verilerine sürekli ve türevlenebilir biçimde bağlı olduğunu ispatlar ve aynı kestirimleri sayısal yöntemlerin hatasını sınırlamak için kullanır. Kesim II, Bölüm 5 ile 8 arası, değişken katsayılı doğrusal denklemler hakkındadır. Konuları temel matrisler ve Floquet teorisi, seri çözümler ve Bessel fonksiyonları, sınır değer problemleri ve Green fonksiyonları ile özdeğerlerin ve salınımın Sturm-Liouville teorisidir. Kesim III, Bölüm 9 ve 10, denge noktalarının doğrusallaştırmayla ve Lyapunov fonksiyonlarıyla incelenen kararlılığı hakkındadır. Kesim IV, Bölüm 11 ve 12, düzlem hakkındadır: faz portreleri, ilk integraller, bir eğrinin indisi, limit çevrimler ve kitabın dönüm noktası olan Poincaré-Bendixson teoremi.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Bölüm 1 ile 4 arası çekirdektir; bilim insanları ve mühendisler için olan yol dışında her yol onlarla başlar. Aşağıdaki yollar, sonra okuyacağınız kitap için bölümler ekler.

- N9 Kısmi Diferansiyel Denklemler'e giden yol: çekirdek, sonra Bölüm 5 ile 8 arası.
- N10 Dinamik Sistemler'e giden yol: çekirdek, sonra Bölüm 5 ve Bölüm 9 ile 12 arası.
- N23 Özel Fonksiyonlar, Asimptotik ve Yaklaşım'a giden yol: çekirdek, sonra Bölüm 5, 6 ve 8.
- Bilim insanları ve mühendisler için: Bölüm 1, 2, 4, 7, 9 ve 11.
- Bir dönemlik bir ders: Bölüm 1 ile 5 arası ve 9 ile 11 arası.
