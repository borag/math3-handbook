---
title: Bu kitap nasıl kullanılır
source: content/G5-algebraic-topology/00-front/01-g5-how-to-use.md
source_hash: "bc3cb54d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kare alın ve karşılıklı kenarlarını, her çiftin okları aynı yöne bakacak biçimde yapıştırın. Bir simit, yani bir çöreğin yüzeyini elde edersiniz. Küpün yüzeyi hücrelerden yapılmış bir küredir: 8 köşesi, 12 ayrıtı ve 6 yüzü vardır ve $8 - 12 + 6 = 2$ olur. Kareden elde edilen simitte tek bir köşe vardır, çünkü dört köşe tek bir noktaya dönüşür. İki ayrıtı ve bir yüzü vardır ve $1 - 2 + 1 = 0$ olur. $V - E + F$ sayısının bir yüzeyi hücrelere nasıl böldüğünüze bağlı olmadığını varsayın. O zaman simit, ne kadar bükerseniz bükün, bir küre değildir. Bu kitap, sayının hücrelere bağlı olmadığını Bölüm 8'de ispatlar. İlmekler ikinci bir ispat verir. Kürede her kapalı lastik bant, yüzeyden çıkmadan bir noktaya büzülebilir. Simitte deliğin çevresinden geçen bir bant büzülemez. Bölüm 2 ilmekleri bir gruba çevirir, yani temel gruba, ve bu grubun simit için $\mathbb{Z}^2$, küre için $0$ olduğunu bulur. Bütün kitabın yöntemi aynıdır: her uzaya, uzay bükülünce değişmeyen cebirsel bir nesne verin ve bu nesneyi elle hesaplayın. @fig:g5-chapter-graph içindeki resim, kitabın on iki bölümünü üç kesim hâlinde ve birbirlerine nasıl dayandıklarını gösteriyor.

::: figure fig:g5-chapter-graph {fig=g5-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla, üç kesimin çerçeveleri içinde. Boyalı Bölüm 1 ile 4 arası ve 6 ile 8 arası, açık renkle boyalı Bölüm 5'in 5.1 ile 5.4 arası kısımlarıyla birlikte çekirdeği oluşturur. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine bir ok yoluyla ulaşılan her bölümü de kullanır; bu yüzden Bölüm 12, Bölüm 1 ile 10 arasını kullanır. Bir bölüm çoğu zaman kullandığı bir bölümün yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Yalnızca başka hiçbir ok yolunun vermediği oklar çizilmiştir.
:::

## Neden okumalı

G1 Topoloji, iki uzayın ne zaman homeomorf olduğunu söyler ama iki uzayın homeomorf olmadığını göstermenin az yolunu verir. Bağlantılılık, $\mathbb{R}$ ile $\mathbb{R}^2$'nin farklı olduğunu gösterir ve G1, sonraki durumu, yani $\mathbb{R}^2$ ile $\mathbb{R}^3$'ü bu kitaba bırakmıştı. Cebirsel topoloji her uzaya, homeomorfizmanın koruduğu bir grup ya da halka verir. Gruplar farklıysa uzaylar farklıdır. Gruplar uzay deforme edilince de aynı kalır, bu yüzden bir uzayın büyüklüğünü değil biçimini bulurlar. Temel grup, büzülemeyen ilmekleri sayar. Örtü uzayları, doğrunun çemberi açması gibi, bir uzayı açar. Homoloji her boyuttaki delikleri sayar ve hücrelerden kolayca hesaplanır. Kohomoloji bir çarpım ekler. Kitabın dönüm noktası olan Poincaré dualitesi, kapalı ve yönlendirilmiş bir manifoldun kohomolojisinin simetrik olduğunu gösterir. Bu araçlarla $m \neq n$ için $\mathbb{R}^m$ ile $\mathbb{R}^n$'nin homeomorf olmadığını ispatlayabilirsiniz. Kapalı bir diskten kendisine giden her dönüşümün bir sabit noktası olduğunu ve yeryüzünde sıcaklığı ve basıncı aynı olan iki antipodal nokta bulunduğunu ispatlayabilirsiniz.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- iki uzayın aynı homotopi tipine sahip olup olmadığına karar vermek ve bir deformasyon retraksiyonu bulmak ya da hiçbirinin olmadığını göstermek;
- 2 boyutlu bir hücre kompleksinin temel grubunu hücrelerinden hesaplamak ve değişmelileştirme ile bu tür iki grubun farklı olup olmadığına karar vermek;
- bir çizgenin ya da bir yüzeyin örtü uzaylarını temel grubunun alt gruplarından kurmak ve yükseltme ölçütünü kullanmak;
- kapalı yüzeyleri bir çokgenin kelimesiyle sınıflandırmak ve bir yüzeyi yönlendirilebilirliğinden ve Euler karakteristiğinden adlandırmak;
- simpleksel, tekil ve hücresel homolojiyi hesaplamak ve daha basit parçalardan yapıştırılmış bir uzayın homolojisini bulmak için uzun tam diziyi, eksizyonu ve Mayer-Vietoris dizisini kullanmak;
- küreler arasındaki bir dönüşümün derecesini hesaplamak; Brouwer'in, Borsuk ile Ulam'ın teoremlerini ve bölgenin değişmezliğini ispatlamak;
- $\mathbb{Z}$ ve $\mathbb{Z}/2$ katsayılı kohomolojiyi evrensel katsayı teoremiyle, yüzeylerin, simitlerin ve projektif uzayların kup çarpımı halkasını da hesaplamak;
- Poincaré dualitesini ispatlamak ve onunla $\mathbb{C}P^n$'nin kohomoloji halkasını ve bir yüzeyin kesişim formunu bulmak;
- bir Lefschetz sayısı hesaplamak ve simidin doğrusal bir dönüşümünün sabit noktalarını ve periyodik noktalarını saymak.

## Bu kitap kimin için

Kitap, G1 Topoloji ve A4 Halkalar kitaplarını bitirmiş üçüncü sınıf üniversite öğrencileri içindir. Üniversite dışında, arkadaşlarıyla ya da bir çalışma grubunda çalışan yetişkinler için de yazılmıştır. Üçüncü yılın topoloji kitabıdır. Sonraki on iki kitap, geometride, homotopi teorisinde, veri analizinde, çizgelerde, mantıkta ve analizde, bu kitaptan yola çıkar. Kitabın sonundaki @sec:g5-where-next bu kitapları adlandırır ve her birinin bu kitaptan ne aldığını söyler.

G1'den, G1'in bu kitaba giden yolunda söylediği gibi, Bölüm 1 ile 7 arasına, Kısım 10.1, 10.2 ve 10.4'e ve Kısım 12.4'e ihtiyacınız var. Bunlar bölüm uzaylarını (bir kareden yapıştırılan çember, simit, Klein şişesi ve projektif düzlemle birlikte), kama toplamını ve yörünge uzayını verir. Ayrıca yol bağlantılı uzayları, kompakt ve Hausdorff uzayları, manifoldları ve dönüşümler uzayında yollar olarak homotopileri verir. A4'ten halkalar ve esas ideal bölgeleri için Bölüm 1, 2 ve 4'e, modüller, tam diziler ve Smith normal biçimi için Bölüm 8 ve 9'a ihtiyacınız var.

Bu kitabın kapanışında A3, A2, A1, N3, N1, F3 ve F1 ile okul ciltleri de vardır. A3'ten Bölüm 1 ile 4 arasına, Bölüm 8'e ve Bölüm 11'e ihtiyacınız var. Bunlar bir grubun değişmelileştirmesini, grup etkilerini, $\mathbb{Z}$ üzerindeki Smith biçimiyle birlikte serbest Abel gruplarını ve sunumlarla ve Nielsen-Schreier teoremiyle birlikte serbest grupları verir. A2'den Kısım 2.6'daki tam dizilere, Bölüm 3'teki dual uzaya, Bölüm 11'deki tensör çarpımına ve Bölüm 12'deki dış cebire ihtiyacınız var. A1'den iz ve determinanta, N1'den bir dönüşümün sabit noktalarına ihtiyacınız var. N3'ten Kısım 4.4'teki Lebesgue sayısı lemmasına ve Kısım 6.5'teki yollara ihtiyacınız var. F3, Kısım 7.3 ve A2, Kısım 1.4'teki Zorn lemması Bölüm 3 ve 9'da kullanılır.

Önce @sec:g5-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten G1, A3, A4 ya da A2 kısmını adlandırır; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün cevapladığı bir soru.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım, üzerinde elle hesap yapabileceğiniz bir uzayla başlar. Sonra tanımları, tam ispatlı teoremleri ve daha fazla örneği verir. Uzun bir ispat, numaralı adımlardan oluşan planıyla başlar ve ispat bu planı izler. Uzun ispatlar şunlardır: Seifert-van Kampen teoremi, örtü uzaylarının ve yüzeylerin sınıflandırılması, eksizyon, hücresel ve tekil homolojinin eşitliği, evrensel katsayı teoremi, Poincaré dualitesi ve simpleksel yaklaşım teoremi. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler, sonlu bir uzaydan vuruş noktalarının çıkarılması ve bir serbest grubun indeksi $n$ olan alt gruplarının sayılmasıdır. Bir başkası, bir simpleksel kompleksin homolojisinin, sınır matrislerinin Smith normal biçimiyle bulunmasıdır. Programlar kitabın kaynağındaki `examples/G5` klasöründedir; yanlarındaki testler, programların bulduğu sayıları elle hesaplayabileceğiniz değerlerle karşılaştırır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de homotopiler, temel grup ve grupoit, örtü dönüşümleri, zincir kompleksleri ve homoloji vardır. Bu kitabın birçok tanımı ve teoremi Mathlib'deki adlarına bağlanmıştır ve her bölümde Lean ile bir alıştırma vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, cevapları bölümün sonunda.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımı ister. Üç yıldız (★★★) bir fikir ister ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bazıları klasik makalelerden ve kitaplardandır. Her alıştırmanın bölümün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları uzundur ya da sonraki kitapların araçlarını ister. Örnekler: her yüzeyin bir üçgenlemesi olduğunu söyleyen Radó teoremi ve Hopf değişmezi üzerine Adams teoremi. Metin bunların her birini işaretler, ispatının nerede bulunacağını söyler ve örnekler üzerinde kontrol eder. Çoğu bölüm, başlığı “Bağlantı” ile başlayan bir kısımla biter. Bu kısım, bölümün kapanışın dışındaki bir kitapla, örneğin N2 Çok Değişkenli Analiz, G3 Eğriler ve Yüzeyler, G4 Manifoldlar ya da N10 Dinamik Sistemler ile nerede buluştuğunu gösterir. Bu kitabın sonraki hiçbir kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okunur

İspatlar bu kitabın asıl içeriğidir. Her ispatı kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Bir teoremi okumadan önce hesap yapın. Altı uzay her bölümde geri gelir ve her biri bir çokgen ya da az hücreli bir komplekstir.

- Çember $S^1$: bir köşe ve bir ayrıt. Temel grubu $\mathbb{Z}$'dir ve homolojisi 0 ve 1 derecelerinde $\mathbb{Z}$'dir.
- Sekiz şekli $S^1 \vee S^1$: bir köşe ve iki ayrıt. Temel grubu, $a$ ve $b$ harfleri üzerindeki serbest gruptur; bu grupta $ab \neq ba$ olur.
- Simit $T^2$: $aba^{-1}b^{-1}$ kelimesiyle kare. Temel grubu $\mathbb{Z}^2$'dir ve homolojisi $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$'dir.
- Gerçek projektif düzlem $\mathbb{R}P^2$: $aa$ kelimesiyle disk. Temel grubunun mertebesi 2'dir ve $H_1(\mathbb{R}P^2) = \mathbb{Z}/2$'dir. $abab$ kelimesiyle kare de $\mathbb{R}P^2$'yi verir ama köşeleri iki noktada toplanır; metin bunun önemli olduğu yerlerde sizi uyarır.
- Klein şişesi $K$: $abab^{-1}$ kelimesiyle kare. Temel grubu $\langle a, b \mid abab^{-1} \rangle$'dir ve değişmelileştirmesi $\mathbb{Z} \oplus \mathbb{Z}/2$'dir.
- Küreler $S^n$: bir nokta ve $n$ boyutlu bir hücre. $n \geq 2$ için temel grup $0$'dır ve homoloji $0$ ve $n$ derecelerinde $\mathbb{Z}$'dir.

Genel bir teoremi okumadan önce onu bunlardan birinde kontrol edin. Sonra genel ispatın, örneğin göstermediği neyi yapması gerektiğini sorun. Metin de aynısını yapar.

Her uzayı çizin. Bu kitabın çoğu uzayı, kenarları ikişer ikişer yapıştırılmış çokgenlerdir ya da birkaç hücreden kurulmuştur. Çokgeni çizin, kenarlarına okları işaretleyin ve hangi köşelerin tek bir nokta olduğunu görmek için köşeleri izleyin. Hücrelerin resmi çoğu zaman hesabın tamamıdır.

Küçük bir durumu elle yaptıktan sonra bölümün programını çalıştırın. 7 köşeli, 21 ayrıtlı ve 14 üçgenli simit, $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$ homolojisini verir. Rankı 2 olan serbest grubun indeksi 1 ile 5 arası olan alt gruplarının sayıları sırasıyla 1, 3, 13, 71 ve 461'dir. Küçük durumları elle kontrol edebilir, büyük olanları programlara bırakabilirsiniz.

## Gösterim

$X$ ve $Y$ topolojik uzaylardır ve dönüşümler süreklidir. $I$, $[0, 1]$ aralığıdır. $X \simeq Y$, $X$ ile $Y$'nin aynı homotopi tipine sahip olduğunu, $f \simeq g$ ise $f$ ve $g$ dönüşümlerinin homotop olduğunu söyler. $[X, Y]$, $X$'ten $Y$'ye dönüşümlerin homotopi sınıfları kümesidir. $\pi_1(X, x_0)$, $X$'in $x_0$ noktasındaki temel grubudur ve $f_*$, bir $f$ dönüşümünün indüklediği homomorfizmadır. $G * H$ iki grubun serbest çarpımı, $X \vee Y$ iki uzayın kama toplamıdır. $S^n$, $\mathbb{R}^{n+1}$ içindeki birim küre, $D^n$ ise $\mathbb{R}^n$ içindeki kapalı birim disktir. $\mathbb{R}P^n$ ve $\mathbb{C}P^n$ gerçek ve karmaşık projektif uzaylardır, $L(m, r)$ bir mercek uzayıdır. $T^n$, $n$ boyutlu simit, $K$ Klein şişesi, $M \# N$ iki yüzeyin ya da manifoldun bağlantılı toplamıdır.

$C_n(X)$, $X$'in tekil $n$-zincirlerinin grubudur ve $\partial$ sınır dönüşümüdür. $H_n(X)$, $X$'in tekil homolojisi, $\tilde{H}_n(X)$ indirgenmiş homoloji, $H_n(X, A)$ bir çiftin homolojisi ve $H_n(X; G)$ katsayıları bir $G$ değişmeli grubunda olan homolojidir. $H^n(X; G)$ kohomolojidir ve $\delta$ kosınır dönüşümüdür. Bu kitapta $\delta$ her zaman bir kosınır dönüşümüdür ve metin Kronecker deltasını sözcüklerle yazar. $\operatorname{Ext}$ ve $\operatorname{Tor}$ Bölüm 9'daki gruplardır ve $\otimes$ değişmeli grupların tensör çarpımıdır. $\alpha \smile \beta$ kup çarpımı, $\alpha \frown \mu$ ise kap çarpımıdır. $[M]$, kapalı ve yönlendirilmiş bir $M$ manifoldunun temel sınıfıdır. $\chi(X)$ Euler karakteristiği, $\deg f$ küreler arasındaki bir dönüşümün derecesi ve $L(f)$ bir $f$ dönüşümünün Lefschetz sayısıdır. Böylece $L$ harfi hem bir mercek uzayını hem bir Lefschetz sayısını adlandırır; argümanları bunları birbirinden ayırır: mercek uzayının iki sayısı, Lefschetz sayısının bir dönüşümü vardır. Kısım 12.7'de tek indisli $\ell_k$ Lucas sayısıdır. “G1, Kısım 12.4” gibi bir gönderme G1'in bir kısmına işaret eder. Önceki bir kitabın numaralı bir ifadesi aynı biçimde, önce kitabın adı yazılarak anılır: “A3, Teorem” ve numarası.

## Üç kesim

Kesim I, yani Bölüm 1 ile 4 arası, homotopi ve temel grup hakkındadır. Bölüm 1 homotopi denkliğini, deformasyon retraksiyonlarını, konileri ve süspansiyonları tanımlar ve homotopi tipinin sonlu sıralamalar hakkında bir soru olduğu sonlu uzaylarla biter. Bölüm 2 temel grubu kurar, çember için hesaplar ve Brouwer sabit nokta teoremini 2 boyutta ve cebirin temel teoremini ispatlar. Bölüm 3, parçalardan yapıştırılmış bir uzayın temel grubunu hesaplayan Seifert-van Kampen teoremini ispatlar ve kitap boyunca geri gelen altı uzayın hepsinin ve yonca düğümünün gruplarını bulur. Bölüm 4 bir uzayın örtü uzaylarını temel grubunun alt gruplarıyla sınıflandırır ve A3'ün serbest gruplar üzerine teoremlerinin topolojik ispatlarını verir.

Kesim II, yani Bölüm 5 ile 8 arası, hücre kompleksleri ve homoloji hakkındadır. Bölüm 5 CW komplekslerini kurar ve kapalı yüzeyleri çokgen kelimeleriyle sınıflandırır. Bölüm 6 simpleksel ve tekil homolojiyi tanımlar ve homotop dönüşümlerin homolojide aynı dönüşümü indüklediğini ispatlar. Bölüm 7 eksizyonu, uzun tam dizi ve Mayer-Vietoris dizisiyle birlikte ispatlar ve kürelerin homolojisini hesaplar. Bunun sonuçları boyutun ve bölgenin değişmezliğidir. Bölüm 8 homolojiyi hücrelerden, bir dönüşümün derecesiyle birlikte hesaplar ve Euler karakteristiğinin hücrelere bağlı olmadığını ispatlar.

Kesim III, yani Bölüm 9 ile 12 arası, kohomoloji ve dualite hakkındadır. Bölüm 9 kohomolojiyi tanımlar ve evrensel katsayı teoremini Ext ve Tor gruplarıyla ispatlar. Bölüm 10 kohomolojiye bir çarpım, yani kup çarpımı koyar ve Künneth formülünü ve Borsuk-Ulam teoremini her boyutta ispatlar. Bölüm 11 yönlendirmeleri ve bir manifoldun temel sınıfını tanımlar ve Poincaré dualitesini ispatlar. Bölüm 12 Lefschetz sabit nokta teoremini simpleksel yaklaşımla ispatlar ve simidin doğrusal dönüşümlerinin sabit noktalarını sayar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve çekirdekten sonraki yolların çoğu sonraki kitaplardan bir gruba çıkar. Her yol, kısımlarının kullandığı her kısmı içerir.

- Çekirdek, her okur için: Bölüm 1 ile 4 arası, Kısım 5.1 ile 5.4 arası ve Bölüm 6 ile 8 arası.
- Dönüm noktasına giden yol: çekirdek, sonra Kısım 5.5 ile 5.7 arası ve Bölüm 9 ile 11 arası.
- G17 Geometrik Grup Teorisi'ne giden yol: Bölüm 1 ile 5 arası.
- G6 Riemann Yüzeyleri'ne giden yol: Bölüm 1 ile 8 arası, Kısım 9.1 ile 9.5 arası, Kısım 10.1 ile 10.3 arası ve Bölüm 11.
- G9 Diferansiyel Topoloji, G10 Homotopi Teorisi ve G11 Karakteristik Sınıflar'a giden yol: bütün bölümler.
- C30 Topolojik Veri Analizi'ne giden yol: çekirdek, sonra Bölüm 9.
- Bir dönemlik ders: çekirdek, Kısım 5.5 ve 5.6 da bir proje olarak.
