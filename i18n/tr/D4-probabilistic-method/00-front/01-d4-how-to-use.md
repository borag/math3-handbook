---
title: "Bu kitap nasıl kullanılır"
source: content/D4-probabilistic-method/00-front/01-d4-how-to-use.md
source_hash: "a6230e99"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Herhangi iki oyuncunun ikisinin de üçüncü bir oyuncuya yenildiği bir turnuva kurabilir misiniz? Altı oyuncu yetmez; bunu bir bilgisayar, 6 oyunculu 32 768 turnuvanın hepsini kontrol ederek bulur. Yedi oyuncu yeter: $i$ oyuncusu, 7 modülünde $i + 1$, $i + 2$ ve $i + 4$ oyuncularını yensin. Schütte aynı soruyu iki oyuncu yerine $k$ oyuncu için sordu ve Erdős onu tek bir turnuva bile kurmadan yanıtladı. Her oyunun sonucunu hilesiz bir parayla belirleyin. Verilen $k$ oyunculu bir kümenin ortak galibi olmaması olasılığı $(1 - 2^{-k})^{n-k}$'dir. $\binom{n}{k}$ ile bu sayının çarpımı 1'den küçükse, bu özelliğe sahip, $n$ oyunculu bir turnuva vardır. $k = 2$ için bu argüman 7 değil 21 oyuncu ister, ama her $k$ için işler. Bu kitap böyle argümanları bir yönteme dönüştürür. @fig:d4-chapter-graph içindeki resim, kitabın on iki bölümünü ve bölümlerin birbirine nasıl dayandığını gösteriyor.

::: figure fig:d4-chapter-graph {fig=d4-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, dört kesim hâlinde ve kısa başlıklarla. Aynı kesimin kutuları aynı renktedir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, oklardan oluşan bir yolla kendisine ulaşılan her bölümü de kullanır. Kesikli ok, Bölüm 12'nin Bölüm 8'den yalnızca Kısım 8.1 ve 8.2'yi kullandığını söyler. Kısım 12.6 ve 12.7 yalnızca Bölüm 1'i kullanır.
:::

## Neden okumalı

Belli bir özelliğe sahip bir nesnenin var olduğunu göstermek için rastgele bir nesne seçin ve bu nesnenin o özelliğe pozitif olasılıkla sahip olduğunu ispatlayın. Olasılıksal yöntem budur. Çoğu zaman, nesnenin var olduğunu ispatlamanın bilinen tek yolu budur. Erdős 1947'de bu yöntemle $R(k, k)$ Ramsey sayısının üstel olarak büyüdüğünü gösterdi ve o zamandan beri hiçbir açık inşa onun sınırına ulaşamadı. Yöntem, rastgele nesneler hakkında kesin yanıtlar da verir. $n$ köşeli, her ikilinin $p = (\ln n + c)/n$ olasılıkla ayrıt olduğu bir rastgele çizge alın. $n$ büyürken çizgenin bağlantılı olma olasılığı $e^{-e^{-c}}$ sayısına yakınsar. Bu sayı $c = 5$ için 0.993'tür, $c = -5$ için $10^{-60}$'tan küçüktür. Rastgele argümanların birçoğu aynı zamanda algoritmadır ve bunların bazıları deterministik algoritmalara dönüşür. Kitap, Kahn ve Kalai'nin sanısını ispatlayan Park ve Pham teoremiyle (2022) biter. Her artan özellik için eşik, beklenen değer eşiğini, yani bir birinci momentin verdiği alt sınırı, en çok logaritmik bir çarpanla aşar.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir beklenen değer hesaplayarak bir nesnenin var olduğunu ispatlamak ve rastgele bir nesnenin kötü parçalarını silerek sınırı iyileştirmek;
- bir sayımın sıfır olma olasılığını ikinci momentiyle sınırlamak ve $G(n, p)$ içinde küçük bir alt çizgenin eşiğini bulmak;
- az bağımlılığı olan seyrek olaylar için Lovász yerel lemmasını kullanmak ve nesneyi Moser ve Tardos'un algoritmasıyla bulmak;
- seyrek, iki parçalı bir çizgeyi bağımlı rastgele seçimle yoğun bir çizgeye gömmek;
- çok sayıda bağımsız seçimin bir fonksiyonunun yoğunlaştığını martingallerle ya da Talagrand eşitsizliğiyle ispatlamak;
- artan olayların pozitif korelasyonlu olduğunu ispatlamak ve bir ailenin hiçbir olayının gerçekleşmemesi olasılığını Janson eşitsizliğiyle sınırlamak;
- $G(n, 1/2)$'nin klik sayısını ve kromatik sayısını birinci mertebede hesaplamak;
- bir küme ailesini düşük diskrepansla boyamak ve rastgele bir inşayı deterministik bir algoritmaya dönüştürmek;
- Park ve Pham teoreminin tam ispatını okumak ve eşikleri bir logaritma farkıyla bulmak için bu teoremi kullanmak.

## Bu kitap kimler için

Kitap, D3 Çizge Teorisi ve P3 Olasılık Teorisi kitaplarını bitirmiş, üniversitenin üçüncü yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de uygundur. Arkadaşlarınızla ya da bir sınıfla çalışabilir, programları birlikte çalıştırıp sonuçları karşılaştırabilirsiniz. D7 Ekstremal Kombinatorik, D9 Boole Fonksiyonları, D14 Hesaplama Karmaşıklığı ve D15 Rastgele Algoritmalar bu kitaptan yola çıkar.

D1'den Bölüm 14 ve 15 gerekir. Bu bölümler Ramsey teoremini ve Erdős'ün $R(k, k)$ için alt sınırını, sonlu olasılık uzaylarını, beklenen değerin doğrusallığını ve sonlu uzaylar için Markov ve Chebyshev sınırlarını verir. D1, Kısım 15.7 olasılıksal yöntemin ilk adımlarını attı: birinci moment ilkesi, ayrıtların yarısını içeren bir kesim ve ne büyük kliği ne de büyük bağımsız kümesi olan bir çizge. Bu kitabın Bölüm 1'i, o kısmın durduğu yerden başlar. Asimptotik gösterim D1, Bölüm 16'dan gelir.

D3'ten Bölüm 5, 7, 8 ve 9 gerekir: boyamalar, liste boyamaları, Turán, Caro ve Wei ile Kővári, Sós ve Turán teoremleri, krallarıyla ve puan dizileriyle birlikte turnuvalar. D3, Kısım 5.4, çevresi ve kromatik sayısı büyük çizgeler üzerine Erdős teoremini rastgele bir çizgeyle ispatladı. Bu kitabın Bölüm 2'si o ispatı silme yöntemi olarak yeniden ele alır. D3'ün ekstremal yolunu, yani D3, Kısım 1.7 ile Bölüm 5, 8 ve 10'u izlediyseniz bu kitap onun sonraki adımıdır.

P1'den birleşim sınırı, Markov, Chebyshev, Jensen ve Cauchy-Schwarz eşitsizlikleri ve binom dağılımının Poisson limiti gerekir. Ayrıca P1, Kısım 10.3'teki Chernoff ve Hoeffding sınırları ile P1, Bölüm 12'deki bağlaşım gerekir. P3'ten ikişerli bağımsızlık ile P3, Bölüm 3'teki Borel ve Cantelli lemmaları ve P3, Bölüm 8'deki seyrek olaylara ilişkin sınırlar gerekir. Ayrıca P3, Bölüm 10'daki martingaller, P3, Kısım 10.8'deki Azuma-Hoeffding eşitsizliğiyle birlikte gerekir. O kısım, rastgele bir çizgenin kromatik sayısının beklenen değerine yakın kaldığını da ispatladı; bu kitabın Bölüm 7'si oradan başlar.

D11 Olimpiyat Kombinatoriği, Bölüm 6'sında iki yoldan sayma yaptı ve bu kitabın Bölüm 1'i bu sayımları rastgele bir seçimle sürdürür. Bu kitabı okumak için D11 gerekmez. Bölüm 10, alt sınırı için A1'in özdeğerlerini kullanır. Bu kitabın dayandığı kitaplar arasında A1, F1, F3, G1, N1-N3, N6 ve okul ciltleri de vardır. Önce @sec:d4-are-you-ready kısmındaki testi çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten D1, D3, P1 ya da P3 kısmını belirtir; bu yüzden yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve küçük sonlu bir nesne hakkında bir açılış sorusu; örneğin 7 oyunculu bir turnuva ya da 3 elemanlı 7 kümeden oluşan bir aile. Bölümün Go programı küçük durumu kesin olarak yanıtlar. Sonra rastgele argüman büyük durumu yanıtlar ve metin iki yanıtı karşılaştırır.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım tanımlar, tam ispatlı teoremler ve örnekler verir. Uzun bir ispat, numaralı adımlarla yazılmış planıyla başlar ve ispat bu planı izler.
5. Programlar. Her bölümün Go dilinde bir paketi vardır; paket kitabın kaynağındaki `examples/D4` klasöründedir ve onu kontrol eden testlerle birliktedir. Her bölümde, her biri bir programla çizilmiş on resim de vardır.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende on sekiz alıştırma. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden alınmıştır. Bir alıştırma bölümün programıyla hesap yapmanızı, bir başkası Lean'de bir ispat yazmanızı ister. Her alıştırmanın bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları bu kitabın alabileceğinden fazlasını ister. Bölüm 10'da Spencer'ın 6 sabiti, Bölüm 7'de en uzun artan alt dizi için $2\sqrt{n}$ limiti ve Bölüm 8'de van den Berg ve Kesten eşitsizliği bunların arasındadır. Metin bunların her birini işaretler, ispatının nerede bulunacağını söyler ve teoremi örnekler üzerinde kontrol eder.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir. Serinin kütüphanesinde bu kitabın her bölümü için bir modül vardır. Lean kütüphanesi Mathlib, $G(V, p)$ rastgele çizgesini tanımlar. Harris ve Kleitman eşitsizlikleri, dört fonksiyon teoremi, FKG ve Holley eşitsizlikleri ile Hoeffding ve Azuma eşitsizlikleri onda vardır. Turnuvalar, B özelliği, yerel lemma, Janson ya da Talagrand eşitsizliği, eşikler ve diskrepans ise yoktur; bu yüzden bu konuların tanımları serinin kütüphanesindedir.

## Nasıl okunur

Bu kitabın asıl içeriği ispatlardır. Her ispatı elinizde kalemle okuyun. Bir ispatı okumadan önce birkaç dakika rastgele nesneyi kendiniz bulmaya çalışın. Sonra soruya hangi sınırın karar verdiğini sorun: bir beklenen değer mi, bir varyans mı, yerel lemma mı, bir martingal mi, yoksa bir korelasyon eşitsizliği mi? İspatı okuduktan sonra kitabı kapatın ve onu kendi sözlerinizle yeniden yazın.

Kitap üç kurala uyar.

- Her bölüm küçük sonlu bir nesne hakkında bir soruyla açılır ve bir program küçük durumu kesin olarak yanıtlar.
- Her sınır bir programla kontrol edilir. Program, sınırı ve onun sınırladığı niceliği yazdırır. $G(n, p)$ içinde üçgen bulunmaması olasılığının Harris ve Janson sınırlarıyla karşılaştırılması buna örnektir. Örnekleme yapan bir program tohumunu sabitler; metin de tohumu ve örnek sayısını verir.
- Her bölümde, her biri bir programla çizilmiş on resim ve `examples/D4` içinde, sayılarını yeniden hesaplayabileceğiniz bir Go paketi vardır.

Kitabın bazı sayılarını şimdi kontrol edebilirsiniz. 6 oyunculu hiçbir turnuva, her 2 oyuncunun üçüncü bir oyuncuya yenilmesi özelliğine sahip değildir; yukarıdaki 7 oyunculu turnuva ise bu özelliğe sahiptir. Alt küme toplamları birbirinden farklı olan $k$ pozitif tam sayılı kümelerde en büyük elemanın alabileceği en küçük değer, $k = 1$'den 6'ya kadar sırasıyla 1, 2, 4, 7, 13 ve 24'tür. $G(n, 2/n)$'nin dev bileşeni köşelerin $\beta$ kadarlık bir oranını içerir; burada $1 - \beta = e^{-2\beta}$ olur, dolayısıyla dört basamağa kadar $\beta = 0.7968$ bulunur.

Bir bölümün programını, küçük bir durumu elle yaptıktan sonra çalıştırın. Sonra teoremin sınırını programın kesin yanıtıyla karşılaştırın. Aralarındaki fark çoğu zaman daha iyi bir ispatın nereden başlayabileceğini gösterir.

## Gösterim

Kitap, çizgeler için D1'in, olasılık için P1 ve P3'ün gösterimini kullanır. $\mathbb{P}$ bir olasılık, $\mathbb{E}$ bir beklenen değerdir. $\ln$ doğal logaritma, $\log_2$ ise 2 tabanında logaritmadır. $O$ içinde tabanın önemi yoktur ve kitap $\log$ yazar. $O$, $o$, $\Theta$ ve $\sim$ asimptotik işaretleri D1, Bölüm 16'dakilerdir.

$G(n, p)$, köşeleri $1, \dots, n$ olan ve her ikilinin öteki ikililerden bağımsız olarak $p$ olasılıkla ayrıt olduğu rastgele çizgedir. $G(n, m)$, bu köşeler üzerindeki $m$ ayrıtlı çizgeler arasından düzgün dağılımla seçilen bir çizgedir. $n$ sonsuza giderken olasılığı 1'e yakınsayan bir olay yüksek olasılıkla gerçekleşir; bu, kısaca whp diye yazılır. Sonlu bir $X$ kümesi için $2^X$, onun alt kümelerinin ailesidir ve $\mu_p$, $2^X$ üzerindeki çarpım ölçüsüdür. $\mu_p$ altında rastgele bir alt küme her elemanı öteki elemanlardan bağımsız olarak $p$ olasılıkla içerir.

$\omega(G)$, $\alpha(G)$ ve $\chi(G)$ bir $G$ çizgesinin klik sayısı, bağımsızlık sayısı ve kromatik sayısıdır; $\operatorname{ch}(G)$ ise seçim sayısıdır. $\Delta(G)$ en büyük derecedir. Bölüm 3 ve 9'da $A_i$ olayları rastgele bir alt kümeden gelir ve $\mu$ bunların olasılıklarının toplamıdır. Orada $\Delta$, $i \ne j$ olan ve olayları bağımlı olan sıralı ikililer üzerinden $\mathbb{P}(A_i \cap A_j)$ toplamıdır. Hangi $\Delta$'nın kastedildiği her zaman bağlamdan anlaşılır. $\operatorname{disc}$ ve $\operatorname{herdisc}$, bir küme ailesinin diskrepansı ve kalıtsal diskrepansıdır. Artan bir $\mathcal{F}$ ailesi için $p_c(\mathcal{F})$ onun kritik olasılığı, $q(\mathcal{F})$ ise beklenen değer eşiğidir. $\ell(\mathcal{F})$, $\mathcal{F}$'nin en büyük minimal elemanlarından birinin büyüklüğüdür.

“P3, Önerme 10.21” gibi bir gönderme P3'ün bir sonucunu gösterir. Burada bu sonuç Azuma-Hoeffding eşitsizliğidir.

## Dört kesim

Kesim I, Bölüm 1-3, beklenen değerler yöntemidir. Bölüm 1, bir nesnenin var olduğunu bir beklenen değerden ispatlar: turnuvalar, hiperçizgelerin B özelliği, liste boyamaları ve toplamsız kümeler. Bölüm 2, rastgele bir nesnenin kötü parçalarını siler; bunu Ramsey sayıları, bağımsız kümeler, baskın kümeler, kesişme lemması ve kodlar için yapar. Bölüm 3, bir sayımın pozitif olduğunu göstermek için varyansı kullanır; $K_4$'ün eşiği ve $G(n, 1/2)$'nin klik sayısının aldığı iki değer oradadır. Kesim II, Bölüm 4-6, rastgele çizgeler ve seyrek bağımlılıklar hakkındadır. Bölüm 4, $G(n, p)$'yi kurar ve onun ilk eşiklerini ispatlar: küçük alt çizgeler, bağlantılılık ve dev bileşen. Bölüm 5, Lovász yerel lemmasını ve Moser ve Tardos'un algoritmasını ispatlar. Bölüm 6, bağımlı rastgele seçimi iki parçalı çizgelerin Turán ve Ramsey sayıları için kullanır.

Kesim III, Bölüm 7-9, yoğunlaşmayı ve korelasyonu ele alır. Bölüm 7, çok sayıda bağımsız seçimin bir fonksiyonunun beklenen değerine yakın olduğunu göstermek için açığa çıkarma martingallerini ve Talagrand eşitsizliğini kullanır. Bölüm 8, Harris ve FKG eşitsizliklerini ve dört fonksiyon teoremini ispatlar. Bölüm 9, Janson eşitsizliğini ispatlar ve $G(n, 1/2)$'nin kromatik sayısını bulur. Kesim IV, Bölüm 10-12, diskrepansı, algoritmaları ve eşikleri verir. Bölüm 10, $n$ nokta üzerindeki $n$ kümenin diskrepansının $O(\sqrt{n})$ olduğunu söyleyen Spencer teoremini ispatlar. Bölüm 11, rastgele bitleri ispatlardan koşullu beklenen değerlerle ve küçük örnek uzaylarla kaldırır. Bölüm 12, Park ve Pham teoremini, Hamilton döngüleri, hiperçizgelerin mükemmel eşlemeleri ve derecesi sınırlı kapsayan ağaçlar için kullanımlarıyla birlikte ispatlar ve ayçiçekleriyle biter.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür. @fig:d4-chapter-graph resminin programı, her yolun, bölümlerinin kullandığı bütün bölümleri içerdiğini kontrol eder.

- Her okur için çekirdek: Bölüm 1-4.
- Dönüm noktasına giden yol: Bölüm 1, 3 ve 4, Kısım 8.1 ve 8.2 ve Bölüm 12.
- Rastgele çizgelere giden yol (D18): Bölüm 1-4, 7, 8 ve 9.
- Ekstremal kombinatoriğe giden yol (D7): Bölüm 1, 2, 3, 4, 6, 7 ve 12 ile Kısım 8.1 ve 8.2.
- Algoritmalara giden yol (D14 ve D15): Bölüm 1, 5, 10 ve 11.
- Bir dönemlik ders: Bölüm 1-5, 7, 8 ve 9.
