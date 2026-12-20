---
title: Bu kitap nasıl kullanılır
source: content/D11-olympiad-combinatorics/00-front/01-d11-how-to-use.md
source_hash: "1e470d4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir beşgenin köşelerinde beş sayı var ve toplamları pozitif. Bir $y$ sayısı negatif olduğu sürece, onu $-y$ ile değiştirebilir ve $y$'yi iki komşusunun her birine ekleyebilirsiniz. Bu süreç durmak zorunda mı? Bu, 1986 Uluslararası Matematik Olimpiyatı'nın 3. problemidir. D1'deki hiçbir formül bu soruyu yanıtlamaz ve bu soru D1'deki hiçbir teoremin özel bir hâli değildir. Bir fikir gerekir: her hamlenin küçülttüğü ve sonsuza kadar küçülemeyen bir nicelik. Bu kitap, bu türden problemlerin çoğunu çözen fikirleri öğretir ve bunları çalışmanız için size birkaç yüz problem verir. @fig:d11-chapter-graph içindeki resim kitabın dört kesimini ve kesimlerin birbirine nasıl bağlı olduğunu gösteriyor.

::: figure fig:d11-chapter-graph {fig=d11-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü dört kesimde. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birincinin bir bölümünü kullandığını söyler. Bütün kesimler Kesim I'den başlar. Kesim III ayrıca Kesim II'deki güvercin yuvası argümanlarını ve iki yoldan saymaları kullanır. Kesim IV yalnızca Kesim I'e ihtiyaç duyar.
:::

## Neden okumalı

D1 ayrık matematiğin araçlarını öğretti: sayma, güvercin yuvası ilkesi, indirgeme bağıntıları, çizgeler ve boyamalar. D1'de bir bölüm bir aracı öğretir ve alıştırmalar o aracı kullanır. Bir yarışmada ya da araştırmada ise problem hangi araca ihtiyaç duyduğunu söylemez. Aracı sizin bulmanız gerekir; çoğu zaman da önce aracın yanıtlayabileceği bir soru bulmanız gerekir. Bu kitap bu adımla ilgilidir. Her bölüm tek bir yöntemi öğretir, örneğin bir değişmezi, bir ekstremal nesneyi ya da bir tahtanın boyanmasını, ve yöntemi dünyanın dört bir yanındaki olimpiyatlardan gelen problemler üzerinde çalışırken gösterir.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- yeni bir probleme saldırmak: küçük durumları denemek, bir tablo yapmak, bir cevap tahmin etmek ve tahmini ispatlamak;
- bir konumun ulaşılamaz olduğunu gösteren bir değişmez bulmak ve bir sürecin durduğunu gösteren bir monovaryant bulmak;
- bir ekstremal nesne seçip ondan hareketle argüman kurmak ve sonsuz iniş yürütmek;
- bir güvercin yuvası argümanının yuvalarını ve bir iki yoldan saymanın iki yolunu seçmek;
- bir özdeşliği bir bire bir eşleme ya da bir involüsyonla ispatlamak;
- bir tahtayı, bir döşeme ya da bir hamle dizisi olanaksız olacak biçimde boyamak;
- bir problemi çizge olarak modellemek ve dereceleri, yolları, eşlemeleri ve Ramsey argümanlarını kullanmak;
- dışbükey örtülerle, dönen doğrularla, kafes noktalarıyla ve üçgenlemelerle argüman kurmak;
- bir cevabın en iyi cevap olduğunu, bir sınır ve ona ulaşan bir örnekle ispatlamak;
- tarafsız oyunları Sprague-Grundy teoremiyle çözmek ve eşleştirme ile strateji çalmayı kullanmak.

## Bu kitap kimin için

Kitap iki tür okur için yazıldı. Birincisi, D1 Ayrık Matematik'i bitirmiş, yalnızca ispatları izlemek değil problem çözmek isteyen birinci sınıf üniversite öğrencisidir. İkincisi, ulusal bir olimpiyata ya da Uluslararası Matematik Olimpiyatı'na hazırlanan başarılı bir lise öğrencisidir. İkinci okur üniversite matematiğine ihtiyaç duymaz: F1 İspatlar ve D1 yalnızca okul cebirini kullanır; aşağıdaki “Okuma yolları” kısmı da bu kitabın kullandığı F1 ve D1 bölümlerini verir.

Kitap, bir kulüpte, bir matematik çevresinde ya da bir eğitim kampında arkadaşlarıyla da çalışan kendi kendine öğrenenler için yazıldı. Problemler en iyi grupta öğrenilir. Biri ilk fikri bulur, bir diğeri içindeki hatayı, üçüncüsü de düzeltmeyi bulur. Her bölüm tartışılacak problemlerle biter ve çözümler başka birine anlatabileceğiniz biçimde yazılmıştır.

F1'e ve D1'in okuma yollarında adı geçen kısımlarına ihtiyacınız var. Önce @sec:d11-are-you-ready kısmındaki testi çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten F1 ya da D1 kısmını belirtir, böylece yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı kısımlardan oluşur.

1. Bölümün çözdüğü bir şekil ve bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı bu kitaptaki, F1'deki ve D1'deki bölümler.
4. Kısımlar. Bir kısım, çözülmüş bir problemle başlar. Sonra yöntemi adlandırır, mümkün olduğunda bir teorem olarak belirtir ve artan sırayla daha fazla problem verir. Çözülmüş bir problemin çözümü önce aramayı gösterir: ne denedik, neden olmadı ve fikir nereden geldi. Sonra ispatı verir; ispat tam ve bir yarışmada yazacağınız biçimde yazılmıştır.
5. Algoritmalar. Bazı kısımlar Go dilinde bir program verir; program küçük durumları hesaplar, bir tahmini kontrol eder ya da bir oyun oynar. Programlar kitabın kaynağındaki `examples/D11` klasöründedir ve onları kontrol eden testler vardır.
6. “Lean'de” adlı kutular. Kitaptaki bazı teoremler Lean'de de ispatlanmıştır; Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Bu kutuları atlayabilirsiniz. Bunları nasıl okuyacağınızı F1, Bölüm 12 öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
8. Notlar: fikirlerin ve problemlerin tarihi ve yöntemlerin sonraki matematikte nereye gittiği.
9. Bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir yöntemin doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve birçoğu ulusal olimpiyatlardan gelen problemlerdir. Dört yıldız (★★★★) zor problemlerdir; çoğu Uluslararası Matematik Olimpiyatı'ndan ya da bir yöntemin başladığı makalelerden gelir ve her biri kaynağını belirtir. Her alıştırmanın, kendi bölümünün sonunda bir ipucu ya da bir çözümü vardır.

## Bir problem üzerinde nasıl çalışılır

Problem üzerinde çalışmadan önce bir çözümü okumayın. İki ya da üç yıldızlı bir problem için iyi bir plan şöyledir.

1. Üzerinde en az 20 dakika çalışın. Küçük durumları deneyin, bir şekil çizin ve bulduklarınızı, bir yere varmasa bile, yazın.
2. Arkadaşlarınızla çalışıyorsanız, başka bir şey okumadan önce her birinizin ne denediğini karşılaştırın. Başarısız iki girişimin arasında çoğu zaman işe yarayan bir girişim saklıdır.
3. Varsa ipucunu okuyun ve 20 dakika daha çalışın.
4. Çözümü okuyun. Sonra kitabı kapatın ve çözümü kendi sözlerinizle yazın.
5. Fikrin ne olduğunu ve başka nerede işe yarayabileceğini sorun. Her bölümün notları bu soruda yardımcı olur.

Bir saat sonra çözdüğünüz bir problem, çözümünü okuduğunuz on problemden daha çok şey öğretir.

## Problemler ve kaynakları

Bu kitaptaki problemlerin çoğu yarışmalardan gelir. Bir yarışma problemi, yarışmayı, yılı ve problemin numarasını belirtir, örneğin “IMO 1986, Problem 3”, ve kaynakça özgün ifadenin basıldığı bir yer verir. Bir ifadenin sözlerini bazen değiştiririz ama matematiğini asla. Bu kitaptaki bütün çözümler bize aittir. Kaynağı olmayan bir problem bu kitabın problemidir ya da bilinen bir ilk kaynağı olmayan standart bir alıştırmadır.

## Gösterim

Kitap F1 ve D1'in gösterimini kullanır. $\{1, 2, \dots, n\}$ kümesi $[n]$'dir ve $\binom{n}{k}$ bir binom katsayısıdır. Bir çizgenin köşe kümesi $V$, ayrıt kümesi $E$'dir ve $\deg(v)$, $v$ köşesinin derecesidir. “D1, Kısım 4.2” gibi bir gönderme D1'in bir kısmını gösterir. Bölüm 12 oyunların gösterimini getirir: Nim toplamı $a \oplus b$, en küçük dışlanan sayı $\operatorname{mex}$ ve bir $x$ konumunun Grundy değeri $\mathcal{G}(x)$.

## Dört kesim

Kesim I (Bölüm 1 ile 4 arası) düşünme yollarını verir: bir probleme nasıl başlanır, değişmezler, monovaryantlar ve ekstremal ilke. Kesim II (Bölüm 5 ile 7 arası) sayma argümanlarını verir: tam gücüyle güvercin yuvası ilkesi, geliş matrisleriyle iki yoldan sayma ve bire bir eşlemeler. Kesim III (Bölüm 8 ile 10 arası) bu fikirleri üç tür yapıya uygular: tahtalar ve boyamaları, çizgeler ve düzlemdeki sonlu nokta kümeleri. Kesim IV (Bölüm 11 ve 12) kurmak ve oynamakla ilgilidir: bir sınırın keskin olduğunu gösteren yapılar ve kitabın ana sonucu olan Sprague-Grundy teoremiyle oyunlar.

## Okuma yolları

- Başarılı bir lise öğrencisi. F1'in şu bölümlerini okuyun: Bölüm 1 ile 3 arası (mantık ve ispat), Bölüm 7 (tümevarım), Bölüm 8 ve 9 (tam sayılar ve denklikler) ve Bölüm 10 (güvercin yuvası ilkesiyle birlikte sonlu ve sayılabilir kümeler). Sonra D1'in şu bölümlerini okuyun: Bölüm 1 ile 6 arası (sayma, binom katsayıları, güvercin yuvası ilkesi, içerme ve dışlama, indirgeme bağıntıları) ve Bölüm 9 ile 15 arası (çizgeler, ağaçlar, eşlemeler, boyamalar, Ramsey kuramı ve sonlu olasılık). Sonra bu kitabı sırayla okuyun. Bu bölümlerin hiçbiri analiz ya da doğrusal cebir gerektirmez.
- D1'i bitirmiş bir öğrenci. Bu kitabı sırayla okuyun. Bölüm 1'i hızlı okuyabilirsiniz ama alıştırmalarını yapın.
- Bir haftalık bir eğitim kampı. Bölüm 2, 3, 4, 8 ve 12'yi her gün bir tane olacak biçimde okuyun ve iki ve üç yıldızlı alıştırmaları problem kâğıdı olarak kullanın.
- Bu kitaptan sonra. T1 Temel Sayılar Teorisi olimpiyatların sayılar teorisini, G24 Olimpiyat Geometrisi de geometrisini verir. D2 Kombinatorik ve D3 Çizge Kuramı, Kesim II ve III'ü ikinci yıl düzeyinde sürdürür; D4 Olasılıksal Yöntem ise Bölüm 6'nın sayma argümanlarını sürdürür.
