---
title: Bu kitap nasıl kullanılır
source: content/N10-dynamical-systems/00-front/01-n10-how-to-use.md
source_hash: "5d61ec7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir hesap makinesinin bir düğmesine tekrar tekrar basın. Kosinüs düğmesiyle sayılar 0.739085 değerine yerleşir. $x \mapsto 4x(1 - x)$ için bir düğmeyle sayılar sonsuza kadar oradan oraya sıçrar ve hiç tekrarlanmaz. On basamağa kadar aynı olan iki başlangıç değeri, kırk basıştan sonra birbirinden ayrılan sayılar verir. Bir dinamik sistem, bir durumu zamanda ileri taşıyan bir kuraldır; bu kitap kural çok kez uygulandığında ne olduğunu inceler. N4 Adi Diferansiyel Denklemler, diferansiyel denklemlerin akışlarını inceledi ve düzlemdeki sınırlı çözümlerin uysal olduğunu söyleyen Poincaré-Bendixson teoremini ispatladı. Bu kitap, sınırlı yörüngelerin uysal olmayabileceği dönüşümlere ve yüksek boyutlu akışlara geçer. @fig:n10-chapter-graph kitabın beş kesimini, her kesimdeki bölümleri ve kesimlerin birbirine nasıl dayandığını gösterir.

::: figure fig:n10-chapter-graph {fig=n10-front-chapter-graph width=0.95}
Bu kitabın beş kesimi ve her kesimdeki bölümler. Bir kesimden başka bir kesime giden ok, ikinci kesimin birinciyi kullandığını söyler. Başka okların zincirinden çıkan bir ok çizilmemiştir, bu yüzden kesimler bir zincir oluşturur. Gölgeli Kesim I çekirdektir.
:::

## Neden okumalı

Yineleme her yerdedir. Newton yöntemi bir kök bulmak için bir dönüşümü yineler, bir nüfus modeli de bir dönüşümü bir yıldan ötekine yineler. Bir periyodik yörüngenin dönüş dönüşümü, bir diferansiyel denklemin akışını yinelenen bir dönüşüme çevirir. Gezegenler, hava durumu ve kalp birer dinamik sistemdir; bir basamak dizisinin kaydırılması ve bir çemberin dönmesi de öyledir. Dinamik sistemler saf matematiğin parçalarını da birbirine bağlar. Sayı teorisi dinamikle bir çemberin dönmesinde buluşur, olasılık bir yörüngenin ortalamalarında buluşur, karmaşık analiz de bir polinomun Julia kümelerinde buluşur.

Kitap iki türden soru sorar. Birinci tür yereldir: bir sabit noktanın ya da bir periyodik yörüngenin yakınındaki yörüngeler ne yapar ve sistem biraz değiştirildiğinde resim korunur mu? Yanıtları Hartman-Grobman teoremi, kararlı manifold teoremi ve çatallanmalar teorisidir. İkinci tür globaldir: tek bir dönüşümün yörüngeleri ne kadar karmaşık olabilir? Yanıtları sembolik dinamik, topolojik entropi ve kitabın dönüm noktası olan Smale at nalıdır. At nalı, iki sembolden oluşan her dizinin bir kopyasını içeren bir düzlem dönüşümüdür. Yani düzlemin küçük bir bölgesi, yazı tura atışları kadar rastgele yörüngeler barındırır.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- doğrunun, çemberin ve düzlemin dönüşümleri için sabit noktaları, periyodik noktaları ve kararlılıklarını hesaplamak, örümcek ağları ve faz portreleri çizmek;
- dönüşümler ve akışlar için Hartman-Grobman teoremini ve kararlı manifold teoremini ifade etmek, kullanmak ve büzülme ilkesiyle ispatlamak;
- basit durumlarda bir sistemin yapısal kararlı olup olmadığına karar vermek ve bir ailenin eyer-düğüm, flip, dirgen, Hopf ve Neimark-Sacker çatallanmalarını bulmak;
- bir çember homeomorfizmasının dönme sayısını hesaplamak ve homeomorfizmanın ne zaman bir dönmeye eşlenik olduğuna karar vermek;
- lojistik ailede kaosa giden periyot ikilenmesi yolunu açıklamak, Sharkovskii teoremini ve Schwarz türevini kullanmak;
- bir dönüşümün yörüngelerini sembol dizileriyle kodlamak, bir alt kaydırmanın periyodik noktalarını bir matrisin kuvvetleriyle saymak ve at nalının kaydırmaya eşlenik olduğunu ispatlamak;
- topolojik entropiyi ve Lyapunov üslerini hesaplamak ve kaosun ne demek olduğunu söylemek;
- yörüngeler boyunca zaman ortalamalarını hesaplamak, Weyl'in eşit dağılım teoremini ispatlamak ve onu $2^n$ sayısının basamaklarına uygulamak;
- alan koruyan dönüşümleri tanımak, standart dönüşümün ve bir bilardonun faz portresini çizmek;
- $z^2 + c$'nin Julia kümelerini ve Mandelbrot kümesini çizmek ve onlarla ilgili ilk olguları ispatlamak.

## Bu kitap kimler için

Kitap, N4 Adi Diferansiyel Denklemler ile G1 Topoloji'yi bitirmiş, üniversitenin üçüncü yılındaki öğrenciler içindir. Dinamik sistemler teorisini tam ispatlarla ve çok sayıda resimle öğrenmek isteyen, kendi başına öğrenen yetişkinler için de yazılmıştır. Modellerde kaosla karşılaşan bilim insanları ve mühendisler kitapta daha kısa bir yol izleyebilir (aşağıdaki “Okuma yolları” başlığına bakın). N16 Ergodik Teori ve N41 Holomorf Dinamik bu kitaptan başlar. A23 Sıralanabilir Gruplar, C20 Yerin ve Göğün Matematiği, C23 Matematiksel Biyoloji ve C24 Kontrol Teorisi bu kitabı kullanır.

N1'deki sabit noktaları ve yinelemeleri, N2'deki türevi ve ters fonksiyon teoremini, N3'teki metrik uzayları, kompaktlığı, Cantor kümesini ve büzülme ilkesini bilmeniz gerekir. N4'teki doğrusal sistemleri, akışları, bir denge noktasında doğrusallaştırmayı, Lyapunov fonksiyonlarını ve Poincaré dönüşümünü bilmeniz gerekir. G1'den çarpım topolojilerini ve Cantor küpünü, A2'den Jordan biçimini, spektral yarıçapı ve Perron-Frobenius teoremini bilmeniz gerekir. Önce @sec:n10-are-you-ready içindeki sınavı çözün. Yaklaşık 45 dakika sürer. Her yanıt, becerinin öğretildiği N1, N2, N3, N4, G1 veya A2 kısmını belirtir; böylece yanlış bir yanıt, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptan ve önceki kitaplardan bölümler.
4. Kısımlar. Her kısım tanımlar, tam ispatlı teoremler ve örnekler verir. Kitabın ispatsız ifade ettiği bir teorem bunu söyler ve bir kaynak belirtir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler bir dönüşümün yörüngeleri ve örümcek ağları, bir sabit noktanın bir parametreye göre sürdürülmesi ve bir çember dönüşümünün dönme sayısıdır. Başkaları lojistik ailenin çatallanma diyagramını çizer, bir alt kaydırmanın periyodik noktalarını sayar ve bir Julia kümesinin kaçış zamanını bulur. Programlar, kitabın kaynağındaki `examples/N10` klasöründedir; sayılarını kesin değerlerle karşılaştıran testleri vardır. Kitabın çoğu şekli böyle bir programın çıktısından çizilmiştir.
6. “Lean'de” adlı kutular. Kitabın bazı teoremleri, bir ispatın her adımını denetleyen bir bilgisayar programı olan Lean ile de ispatlanmıştır. Kutu, teoremin Lean'deki adını ve Lean'in okuduğu biçimiyle ifadesini verir. Bu kutuları atlayabilirsiniz. F1, Bölüm 12 onları nasıl okuyacağınızı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; yanıtları bölümün sonundadır.
8. Notlar: düşüncelerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her alıştırmanın bölümün sonunda bir çözümü ya da ipucu vardır.

## Nasıl okunur

Önce resmi çizin. Doğrunun bir dönüşümü hakkında bir ispatı okumadan önce grafiğini ve köşegeni çizin ve bir yörüngeyi örümcek ağıyla izleyin. Düzlemin bir dönüşümü hakkında bir ispatı okumadan önce bir kare ve görüntüsünü çizin. Bu kitaptaki ispatların çoğu böyle bir resmi kestirimlere çevirir.

Programları çalıştırın. Bir dinamik sistem, çok kez yinelenene kadar davranışını gizler ve bir bilgisayar bunu bir kalemden daha hızlı yapar. Bir ailenin parametresini değiştirin ve resmin değişmesini izleyin. Sonra neden değiştiğini sorun ve bunu söyleyen teoremi bulun.

Hesaplanmış bir yörüngeye fazla güvenmeyin. Bir bilgisayar her sayıyı yuvarlar ve kaotik bir sistemde küçük bir hata hızla büyür. Bölüm 10, resimlerin neden yine de doğru olduğunu gösterir: hesaplanmış bir yörünge, aynı noktadan başlayan gerçek yörüngeden uzak olsa bile, gerçek bir yörüngeye yakın kalır.

## Gösterim

Dönüşüm $f$'dir ve $f^n$ onun $n$-inci yinelemesidir, yani $n$ çarpanlı $f \circ \cdots \circ f$; asla bir kuvvet değildir. $x$'in yörüngesi $x, f(x), f^2(x), \ldots$ dizisidir. Sabit noktalar kümesi $\operatorname{Fix}(f)$, $n$ periyotlu noktalar kümesi $\operatorname{Per}_n(f)$'dir. Bir otonom sistemin akışı, N4'te olduğu gibi $\varphi_t$'dir. Bir doğrusal dönüşümün kararlı ve kararsız alt uzayları $E^s$ ve $E^u$'dur, bir $p$ sabit noktasının kararlı ve kararsız manifoldları da $W^s(p)$ ve $W^u(p)$'dir. Bir çember homeomorfizmasının dönme sayısı $\rho(f)$'dir; A2'de aynı harf spektral yarıçaptır ve ikisi birlikte göründüğünde bu kitap hangisini kastettiğini söyler. Schwarz türevi $Sf$'dir. Kaydırma $\sigma$, iki sembolün dizilerinden oluşan uzay $\Sigma_2$ ve $A$ matrisli sonlu tipte bir alt kaydırma $\Sigma_A$'dır. Topolojik entropi $h_{\mathrm{top}}(f)$, $x$ noktasındaki Lyapunov üssü $\lambda(x)$'tir. Simit $\mathbb{T}^2$'dir. $z^2 + c$'nin dolu Julia kümesi ve Julia kümesi $K_c$ ve $J_c$, Mandelbrot kümesi $M$'dir. “N4, Teorem 9.4” gibi bir gönderme, N4'teki numaralı bir ifadeyi gösterir.

## Beş kesim

Bölüm 1'den 3'e kadar olan Kesim I çekirdektir. Bölüm 1; dönüşümleri ve akışları, yörüngeleri, sabit noktaları, periyodik noktaları ve eşlenikliği ikiye katlama dönüşümü, çadır dönüşümü ve lojistik dönüşüm örnekleriyle kurar. Bölüm 2, her boyutta dönüşümler ve akışlar için Hartman-Grobman teoremini ispatlar. Bölüm 3, kararlı manifold teoremini ispatlar ve homoklinik noktalarla karşılaşır. Bölüm 4 ve 5'ten oluşan Kesim II, hangi sistemlerin küçük değişikliklerde resmini koruduğunu ve resim değiştiğinde ne olduğunu sorar: yapısal kararlılık ile sabit noktaların ve periyodik yörüngelerin çatallanmaları. Bölüm 6 ve 7'den oluşan Kesim III, bir boyutlu dönüşümler hakkındadır: bir çember homeomorfizmasının dönme sayısı ve periyot ikilenmeleri çağlayanıyla lojistik aile. Bölüm 8'den 10'a kadar olan Kesim IV kaos hakkındadır: sembolik dinamik, kitabın dönüm noktası olan Smale at nalı, topolojik entropi ve Lyapunov üsleri. Bölüm 11'den 13'e kadar olan Kesim V, konunun üç başka yüzüne bakar: bir yörüngenin ortalamaları, alan koruyan dönüşümler ve karmaşık polinomların Julia kümeleri.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Bölüm 1'den 3'e kadar olanlar çekirdektir ve çoğu yol onlarla başlar. Aşağıdaki yollar, sonra okuyacağınız kitap için bölümler ekler.

- Bir boyutlu dinamik: Bölüm 1, 6, 7, 8 ve 10.
- At nalına: çekirdek, sonra Bölüm 4, 7, 8 ve 9.
- N16 Ergodik Teori'ye: Bölüm 1, 6, 8, 10 ve 11, “Bağlantı” kısımlarıyla birlikte.
- N41 Holomorf Dinamik'e: Bölüm 1, 7, 8 ve 13.
- Bilim insanları ve mühendisler için: Bölüm 1, 2, 3, 5, 7, 10 ve 12.
- Bir dönemlik ders: Bölüm 1-3, 5 ve 7-9.

Bir bölümü bitiren bazı kısımların başlığında “Bağlantı” sözcüğü vardır. Bunlar bölümü, bu kitabın ön koşulu olmayan bir kitaba bağlar: N5 Karmaşık Analiz, N6 Ölçü veya T1 Temel Sayı Teorisi. Bunları atlayabilirsiniz; sonraki hiçbir bölüm onlara ihtiyaç duymaz.
