---
title: "Bu kitap nasıl kullanılır"
source: content/P4-stochastic-processes/00-front/01-p4-how-to-use.md
source_hash: "d705a852"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilesiz bir madenî para alın ve her tura için bir adım yukarı, her yazı için bir adım aşağı yürüyün. Bir milyon adımdan sonra zamanı milyonda birine, uzayı binde birine küçültün. Gördüğünüz yol, çiçek tozu tanelerinden çıkan parçacıkların sudaki yoluna benzer. Madenî paranın yerine, ortalaması 0 ve varyansı 1 olan herhangi bir dağılımın adımlarını koyun; limitin dağılımı aynıdır. Bu limit Brown hareketidir ve bunu söyleyen teorem, bu kitabın dönüm noktası olan Donsker değişmezlik ilkesidir. Bir stokastik süreç, zamanla değişen rastgele bir niceliktir: her günün havası, bir kuyruktaki müşterilerin sayısı, bir aile soyunun büyüklüğü ya da bir parçacığın konumu. Bu kitap başlıca süreçleri kurar, uzun vadeli yasalarını ispatlar ve Brown hareketiyle biter; ortalaması 0 ve varyansı sonlu olan bütün rastgele yürüyüşler uzaktan bu sürece benzer. @fig:p4-chapter-graph içindeki resim kitabın on üç bölümünü ve bunların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:p4-chapter-graph {fig=p4-front-chapter-graph width=0.95}
Bu kitabın beş kesimdeki on üç bölümü, kısa başlıklarla. Her kutu kesimini adlandırır ve her kesimin kutuları aynı renktedir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, oklardan oluşan bir yolun kendisine ulaştığı her bölümü de kullanır ve böyle bir yoldan çıkan ok çizilmemiştir. Kesikli ok, ikinci bölümün birincinin yalnızca bir parçasını kullandığını söyler. Bölüm 10, Bölüm 9'un yalnızca Kısım 9.4-9.6'sını, Bölüm 12 ise Bölüm 11'in yalnızca Kısım 11.2 ve 11.7'sini kullanır. Bölüm 13 yalnızca Kısım 11.4 ve 11.7'yi kullanır. Bölüm 12, Kısım 11.4'ü kullanmaz; bu yüzden, Bölüm 12'den geçen bir yol da onları birleştirdiği hâlde, Bölüm 11'den Bölüm 13'e giden ok çizilmiştir.
:::

## Neden okumalı

P3 Olasılık Teorisi, limit teoremlerini tek bir rastgele değişkenler dizisi için ispatladı. Üç sürece ilk bir bakış attı: bir çekirdekle verilen Markov zincirleri, Poisson süreci ve Brown hareketi. Bu kitap bir diziden bütün bir rastgele yola adım atar ve yolun uzun vadede ne yaptığını sorar. Dört soru sorar. Zamanı sonsuz bir kümede dolaştığında, bir süreç hangi uzayda yaşar? Bir zincir ne zaman bir durağan dağılıma oturur ve ne kadar hızlı? Bir kuyruğun sıçramaları, bir makinenin yenilenmeleri ve bir ailenin kuşakları hangi dağılımlara uyar? Bir Brown yolu neye benzer ve neden bütün rastgele yürüyüşler ona benzer?

Cevaplar kitabın teoremleridir. Kolmogorov genişleme teoremi, bir süreci sonlu boyutlu dağılımlarından kurar. Sayılabilir bir küme üzerindeki zincirler için ergodik teorem, Foster-Lyapunov ölçütleri ve karışma zamanları üzerindeki sınırlar ikinci soruyu yanıtlar. Poisson nokta süreçleri, sürekli zamanlı zincirler, yenileme teorisi ve dallanma süreçleri üçüncüyü yanıtlar. Brown hareketinin kuruluşu, yol özellikleri, yansıma ilkesi ve Donsker teoremi dördüncüyü yanıtlar.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir süreci, herhangi bir indis kümesi üzerinde, sonlu boyutlu dağılımlarından kurmak ve dağılımının hangi olayları görebildiğini söylemek;
- sayılabilir bir küme üzerindeki bir zincirin geçici mi, sıfır kalıcı mı, yoksa pozitif kalıcı mı olduğuna hesapla, gezintilerle ve test fonksiyonlarıyla karar vermek ve ergodik teoremi ispatlamak;
- bir zincirin karışma zamanını bağlaşımla, bir güçlü durağanlık zamanıyla, spektral aralıkla ve iletkenlikle sınırlamak;
- genel uzaylar üzerinde Poisson nokta süreçleri kurmak, onları dönüştürmek ve işaretlemek ve Campbell teoremiyle hesap yapmak;
- sayılabilir bir küme üzerinde sürekli zamanlı bir zinciri Q-matrisinden kurmak, patlayıp patlamadığına karar vermek ve uzun vadeli dağılımını bulmak; örnekler kuyruklar ve ağlardır;
- yenileme teoremlerini ispatlamak ve onları bir sürecin yaşı, yenileme ödülü, Little yasası ve M/G/1 kuyruğu için kullanmak;
- bir dallanma sürecini sınıflandırmak, tükenme olasılığını ve toplam soyunu hesaplamak ve bir salgına bir dallanma süreciyle yaklaşmak;
- bir Gauss sürecini kovaryans fonksiyonundan kurmak, spektral ölçüsünü ve Karhunen-Loève açılımını bulmak ve Gauss süreci regresyonuyla öngörüde bulunmak;
- Brown hareketini üç yolla kurmak ve Kolmogorov-Chentsov teoremini ispatlamak;
- Brown hareketi için Blumenthal yasasını, Lévy'nin süreklilik modülünü ve yinelenmiş logaritma yasasını ispatlamak;
- maksimumların, geçiş zamanlarının ve son sıfırların dağılımlarını hesaplamak için sürekli zamanda isteğe bağlı durdurmayı, güçlü Markov özelliğini ve yansıma ilkesini kullanmak;
- Donsker değişmezlik ilkesini sıkılıkla ve bir kez de Skorokhod gömmesiyle ispatlamak ve onu rastgele yürüyüşlerin limit dağılımlarını bulmak için kullanmak.

## Bu kitap kimler için

Kitap, P3 Olasılık Teorisi'ni bitirmiş, üniversitenin dördüncü yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de yazılmıştır. Arkadaşlarınızla ya da bir sınıfla çalışabilir, simülasyonları birlikte çalıştırıp sonuçları karşılaştırabilirsiniz. P6 Stokastik Kalkülüs, P10 Perkolasyon ve Kafes Modelleri, P13 Etkileşen Parçacıklar ve KPZ Evrenselliği, P14 Karışma Zamanları ve P17 Bayesçi Parametrik Olmayan Yöntemler bu kitaptan başlar. C13 Monte Carlo Yöntemleri, C23 Matematiksel Biyoloji, C24 Kontrol Teorisi, D15 Rastgele Algoritmalar ve D18 Rastgele Çizgeler de öyle.

P3'ten, onun P4'e giden okuma yolunun adlandırdığı parçalara ihtiyacınız var. Bunlar çekirdek, yani Bölüm 1-4 ve 9-11, sonra Bölüm 5, 6 ve 7, sonra Kesim IV, yani Bölüm 12 ve 13'tür. Bunlar dağılımları ve bağımsızlığı, sıfır-bir yasalarını ve güçlü yasayı, Prokhorov teoremiyle birlikte zayıf yakınsaklığı verir. Karakteristik fonksiyonları ve merkezî limit teoremini, koşullu beklenen değeri ve Doob teoremleriyle birlikte martingalleri de verir. Son olarak Markov çekirdekleri, Poisson süreci, sonlu bir küme üzerinde sürekli zamanlı zincirler ve Brown hareketine ilk bir bakış gelir. Orada daha kısa bir yol izlediyseniz bile P3, Bölüm 9'un tamamını okuyun. Bu kitabın Bölüm 1 ve 9'u, P3, Kısım 9.6'nın çekirdeklerini ve düzenli koşullu dağılımlarını, Bölüm 9'u ise P3, Kısım 9.7'nin Gauss koşullamasını kullanır.

P1 Olasılık'tan, durum kümesi sonlu ya da sayılabilir olan Markov zincirleri üzerine Bölüm 12'ye ihtiyacınız var: kalıcılık, durağan dağılımlar, toplam varyasyon ve bağlaşım. P1, Bölüm 9'daki dallanma süreçleri ve tükenme olasılıkları ile P1, Bölüm 13'teki Metropolis zinciri de gerekir. N6 Ölçü'den Carathéodory genişleme teoremi, N3 Gerçek Analiz'den Arzelà ve Ascoli teoremi gerekir. G1 Topoloji'den Polonya uzayları, A1 Doğrusal Cebir'den simetrik matrisler için spektral teorem gerekir. D1 Ayrık Matematik'ten kafes yolları için yansıma ilkesi, içerme-dışlama ve hiperküp çizgesi gerekir. N2 Çok Değişkenli Analiz'den harmonik fonksiyonlar gerekir.

Bu kitabın kapanışında A1, D1, F1, F3, G1, N1, N2, N3, N6, P1, P3 ve S22 dışındaki okul ciltleri vardır. P2 İstatistik, D2 Kombinatorik, C5 Veri Analizi, N4 Adi Diferansiyel Denklemler, N5 Karmaşık Analiz ve N10 Dinamik Sistemler kapanışta değildir. Birçok okur onlarla karşılaşmıştır ve sekiz kısım onlara bağlantıdır. Kısım 2.8 N10'a, Kısım 3.8 N4'e, Kısım 4.8 C5'e ve Kısım 5.8 P2'ye bağlanır. Kısım 8.8 D2 ve N4'e, Kısım 9.8 C5'e, Kısım 12.8 N5'e ve Kısım 13.8 P2'ye bağlanır. Bu bağlantı kısımlarını atlayabilirsiniz ve sonraki hiçbir kısım onlara ihtiyaç duymaz. Önce @sec:p4-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, ilgili beceriyi öğreten P3 kısmını belirtir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve gerçek bir veri kümesi ya da bir simülasyon hakkında bir açılış sorusu; örneğin bir kıştaki yağışlı günlerin oranı ya da bir deste kâğıdı karıştıran karmaların sayısı.
2. Hedefler: bölümden sonra yapabilecekleriniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım verilerle ya da bir simülasyonla açılır, sonra tanımları, tam ispatlarıyla teoremleri ve çözülmüş örnekleri verir. Uzun bir ispat, numaralı adımlardan oluşan planıyla başlar. Kitabın ispatsız ifade ettiği bir teorem bunu söyler ve bir kaynak gösterir.
5. Programlar. Her bölümün, kitabın kaynağındaki `examples/P4` klasöründe, Go dilinde, sayılarını kontrol eden testleri olan bir paketi vardır. Her bölümün ayrıca 10 resmi vardır ve her birini `figs/P4` klasöründeki bir program çizer.
6. “Lean'de” adlı kutular. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve onu nasıl okuyacağınızı F1, Bölüm 12 öğretir. Kutu, bir teoremin Lean'deki adını ve Lean'in okuduğu hâliyle ifadesini verir. Bu kutuları atlayabilirsiniz.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde on sekiz alıştırma. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, bazıları klasik makalelerden gelir. “Hesaplama” adlı bir alıştırma, programın bir parametresini değiştirmenizi ve onu çalıştırmadan önce sonucu tahmin etmenizi ister. “Lean” adlı başka bir alıştırma, Lean'de bir ispat ister. Her alıştırmanın bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız ifade edilir, çünkü ispatları bu kitabın alabileceğinden fazlasını gerektirir. Bölüm 1'deki de Finetti teoremi ve Bölüm 4'te iki desteli karma üzerine Bayer ve Diaconis teoremi bunların arasındadır. Bölüm 5'teki Lévy ve Khintchine formülü, Bölüm 7'de aritmetik olmayan dağılımlar için Blackwell teoremi ve Bölüm 8'de büyük bir salgının büyüklüğünün limiti de öyle. Metin bunların her birini işaretler, ispatının nerede bulunacağını söyler ve onu bir örnek ya da bir simülasyon üzerinde kontrol eder.

Lean kütüphanesi Mathlib'de Kolmogorov genişleme teoremi, Ionescu-Tulcea teoremi ve değişmez, tersinir ve indirgenemez çekirdekler vardır. Filtrasyonlar, durma zamanları ve ayrık zamanlı martingaller, toplam varyasyon, iki yönüyle Prokhorov teoremi ve Gauss süreçleri de vardır. Bir sürecin bir özelliği olarak Brown hareketi de vardır. Zincirler için ergodik teorem, karışma zamanları, nokta süreçleri, yenileme teorisi ve dallanma süreçleri yoktur. Brown hareketi için bir varlık teoremi ve Donsker teoremi de yoktur, dolayısıyla bu sonuçların henüz bir Lean ispatı yoktur.

## Nasıl okunur

Önce simülasyonu çalıştırın ve ispatı okumadan önce sonucunu tahmin edin. Her süreç, bir teoremle karşılaşmadan önce somut bir örnekle karşılaşır ve her teorem, örneği hakkında ne öngördüğünü söyler. Bir program iki tarafı da hesaplar, böylece onları karşılaştırabilirsiniz.

Kitap dört kurala uyar.

- Her süreç bir teoremden önce somut bir örnekle karşılaşır. Örnek ya kaynağı gösterilen, herkese açık gerçek veridir ya da simüle edilmiş veridir. @sec:p4-data altı gerçek veri kümesini listeler ve simülasyonların tohumlarını nasıl sabitlediğini söyler.
- Her teorem örneği hakkında ne öngördüğünü söyler ve bir program iki tarafı da hesaplar. Örnekler, bir zincirin durağan dağılımına karşı yağışlı günlerin uzun vadeli oranı ve bir nüfus sayımının sayılarına karşı aile soylarının tükenme olasılığıdır.
- Her limit teoremi, ispatından önce bir simülasyon üzerinde kontrol edilir. Program birçok yol çizer ve teoremin yakınsadığını söylediği niceliği grafikle gösterir; metin yolların sayısını ve tohumu verir.
- Her bölümün, her biri `figs/P4` klasöründeki bir programla çizilen 10 resmi ve `examples/P4` klasöründe, sayılarını yeniden hesaplayabileceğiniz bir Go paketi vardır.

Kitabın bazı sayılarını şimdi kontrol edebilirsiniz. Clarke, güney Londra'nın 576 karesine düşen uçan bombaları saydı. 537 isabet, kare başına $0.9323$ hızını verir. 0, 1, 2, 3, 4 ve 5 ya da daha çok isabet alan karelerin sayıları 229, 211, 93, 35, 7 ve 1'dir. Bu hıza sahip Poisson dağılımı $226.7$, $211.4$, $98.5$, $30.6$, $7.1$ ve $1.6$ öngörür. Lotka'nın 1920 nüfus sayımından elde edilen tablosunda, Amerika Birleşik Devletleri'nde doğan beyaz bir erkek çocuğun ortalama $1.1451$ oğlu olur. Onun erkek soyunun tükenme olasılığı $0.8797$'dir. Bu sayıları Bölüm 5 ve 8 açıklar.

## Gösterim

$S$ sayılabilir bir durum uzayı, $P$ ise onun üzerinde bir geçiş matrisi ya da bir çekirdektir; $P^n(x, y)$ P1'deki gibidir. $x$'ten başlayan zincirin dağılımı ve beklenen değeri, P3'teki gibi, $\mathbb{P}_x$ ve $\mathbb{E}_x$'tir. $\tau_A$ bir $A$ kümesine ulaşma zamanı, $\tau_x^+$ $x$'e ilk dönüş zamanı, $m_x = \mathbb{E}_x \tau_x^+$ ise ortalama dönüş zamanıdır. Bölüm 4'te $d(t)$, $t$ anında $\pi$'ye en büyük toplam varyasyon uzaklığı, $s(t)$ ise ayrılma uzaklığıdır. $t_{\mathrm{mix}}(\varepsilon)$ karışma zamanı, $\gamma$ spektral aralık, $\gamma_*$ mutlak spektral aralık ve $t_{\mathrm{rel}} = 1/\gamma_*$ gevşeme zamanıdır. $Q(A, B)$, $A$'dan $B$'ye akış, $\Phi_*$ ise iletkenliktir. Bölüm 5'te $N(A)$, $A$'daki noktaların sayısı, $\Lambda$ ise yoğunluk ölçüsüdür. Bölüm 6'da $Q$, P3'teki gibi bir Q-matrisi, $P_t$, $t$ anındaki geçiş matrisi ve $\zeta$ patlama zamanıdır. Bölüm 7'de $U(t)$ yenileme fonksiyonu, $A_t$ P3'teki gibi yaş ve $R_t$ kalan ömürdür. Bölüm 8'de $Z_n$, $n$ kuşağının büyüklüğü, $f$ yavru dağılımının üreten fonksiyonu ve $m$ onun ortalamasıdır. Orada $q$ tükenme olasılığı, $W$ ise $Z_n/m^n$'nin limitidir. Bölüm 9'da $K(s, t)$ bir kovaryans fonksiyonudur. $B_t$ P3'teki gibi bir Brown hareketi, $\mathcal{F}_{t+}$ bir filtrasyonun sağ limiti, $\mathcal{F}_{0+}$ ise P3'teki gibi filiz σ-cebiridir. $T_a$, $a$'ya ilk geçiş zamanı, $M_t$ ise o ana kadarki maksimumdur. Bölüm 13'te $C[0, 1]$, supremum normuyla sürekli yolların uzayı, $\omega(x, \delta)$ bir $x$ yolunun süreklilik modülü ve $\widetilde{W}_n$ P3'teki gibi yeniden ölçeklenmiş yürüyüştür. “P3, Teorem 12.2” gibi bir gönderme, P3'teki numaralı bir ifadeyi gösterir.

## Beş kesim

Kesim I, Bölüm 1, zemini kurar. Bir süreci sonlu boyutlu dağılımlarıyla tanımlar ve Kolmogorov genişleme teoremini bir Polonya uzayı ve herhangi bir indis kümesi için ispatlar. Ayrıca çarpım σ-cebirinin hangi olayları, örneğin bir yolun sürekli olması olayını, göremediğini gösterir ve genişleme teoreminden Ionescu-Tulcea teoremini elde eder.

Kesim II, Bölüm 2-4, sayılabilir bir küme üzerindeki zincirleri inceler. Bölüm 2 bir yolu gezintilere böler, onlardan değişmez ölçüler kurar ve ergodik teoremi ve dağılımda yakınsamayı ispatlar. Bölüm 3 kalıcılığa ve geçiciliğe harmonik ve üst harmonik fonksiyonlarla karar verir ve Foster ölçütünü ispatlar. Bölüm 4 bir zincirin ne kadar hızlı karıştığını sorar ve bağlaşımla, güçlü durağanlık zamanlarıyla, spektral aralıkla ve iletkenlikle yanıtlar.

Kesim III, Bölüm 5-8, sıçramaları, kuyrukları ve nüfusları inceler. Bölüm 5 genel uzaylar üzerinde Poisson nokta süreçlerini dönüştürme, seyreltme, işaretleme ve Campbell teoremiyle birlikte kurar. Bölüm 6 sayılabilir bir küme üzerindeki sürekli zamanlı zincirleri Q-matrislerinden, patlama, ergodik teorem, birçok sunucusu olan kuyruklar ve ağlarla birlikte kurar. Bölüm 7 yenileme teoremlerini ispatlar ve onları kuyruklar ve zincirler için merkezî limit teoremi için kullanır. Bölüm 8 dallanma süreçlerini, kritikliklerini, toplam soylarını, birçok tipi ve salgınları inceler.

Kesim IV, Bölüm 9-12, Gauss süreçlerini ve Brown hareketini inceler. Bölüm 9 Gauss süreçlerini kovaryans fonksiyonlarından, Ornstein-Uhlenbeck süreci, Brown köprüsü, Karhunen-Loève açılımı ve Gauss süreci regresyonuyla birlikte kurar. Bölüm 10 Brown hareketini Kolmogorov-Chentsov teoremiyle ve Wiener serisiyle kurar. Bölüm 11 yol özelliklerini ispatlar: Blumenthal yasası, Lévy modülü, yinelenmiş logaritma yasası ve sıfır kümesi. Bölüm 12 sürekli zamanda isteğe bağlı durdurmayı, güçlü Markov özelliğini, yansıma ilkesini ve Dynkin formülünü ispatlar.

Kesim V, Bölüm 13, kitabın dönüm noktası olan Donsker değişmezlik ilkesini ispatlar. $C[0, 1]$'de sıkılığı ispatlar, ilkenin kullanımlarını verir, Skorokhod gömmesini kurar ve toplamlar için yinelenmiş logaritma yasasını ispatlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Bölüm 1, 2, 5, 9 ve 10, her okur için çekirdektir. Aşağıdaki yollar bir amacın gerektirdiğini alır. Bazı yollar bir bölümün birkaç kısmını alır ve bu kısımlar bölümlerinin geri kalanını kullanmaz.

- Dönüm noktasına: Bölüm 1, Kısım 9.1-9.6, sonra Bölüm 10, 11, 12 ve 13.
- P6 Stokastik Kalkülüs'e: Bölüm 1, 5, 9, 10, 11, 12 ve 13.
- P14 Karışma Zamanları'na ve D15 Rastgele Algoritmalar'a: Bölüm 1-4.
- C13 Monte Carlo Yöntemleri'ne: Bölüm 1-4 ve Kısım 7.1-7.3 ve 7.8.
- Kuyruklara ve kullanımlarına: Bölüm 1, 2, 3, 5, 6 ve 7.
- C23 Matematiksel Biyoloji'ye: Bölüm 1, 2, 5, 7 ve 8.
- D18 Rastgele Çizgeler'e: Bölüm 1, 2, 5 ve 8.
- Bir dönemlik ders: Bölüm 1, 2, 3, 5, 9 ve 10, Kısım 11.1, 11.2 ve 11.7 ve Kısım 12.1-12.6.

@fig:p4-chapter-graph içindeki resmin programı her yolu kontrol eder: bir yolun aldığı her bölüm ya da kısım, yalnızca yolun da aldığı bölümleri ve kısımları kullanır.
