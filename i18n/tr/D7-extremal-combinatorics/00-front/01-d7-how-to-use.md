---
title: Bu kitap nasıl kullanılır
source: content/D7-extremal-combinatorics/00-front/01-d7-how-to-use.md
source_hash: "7912a62d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

10 köşeli bir çizgede üçgen yoksa çizgenin en çok kaç ayrıtı olabilir? Cevap 25'tir ve yalnız bir çizgenin bu kadar ayrıtı vardır: 5'er köşeli iki grup, grupların arasında bütün ayrıtlar, grupların içinde ise hiç ayrıt yok. Mantel bunu 1907'de ispatladı ve ispat birkaç satır sürer.

Şimdi yalnızca en büyüğünü değil, üçgen içermeyen bütün çizgeleri sorun. 7 etiketli köşe üzerinde $2^{21} = 2\,097\,152$ çizge vardır ve bunların $133\,501$ tanesinde üçgen yoktur. Bunların da $103\,237$ tanesi iki parçalıdır, bu da yaklaşık 100'de 77 eder. 100 köşe için kimse böyle bir liste yapamaz. Orada üçgen içermeyen en büyük çizgenin 2500 ayrıtı vardır ve $2^{2500}$ alt çizgesinin hiçbirinde de üçgen yoktur. Bunlardan başka çok sayıda çizge var mıdır? Çizgelerin büyük bölümü yine en büyüğüne benzer mi?

Bu kitap, büyük $n$ için cevabı ispatlar. $n$ köşeli üçgensiz çizgelerin sayısı $2^{n^2/4 + o(n^2)}$ olur. Bunların hemen hemen bütünü, az sayıda ayrıt sildikten sonra iki parçalı hâle gelir. İspat bütün bu çizgeleri kapsayıcılara yerleştirir. Kapsayıcılar çizgelere göre az sayıdadır ve her kapsayıcıda az sayıda üçgen vardır. Kapsayıcıları bulan teorem, içinde iki ayrıtın buluştuğu her yasak çizge için geçerlidir. Bu, kitabın kilometre taşı olan hiperçizge kapsayıcı teoremidir. Onu Balogh, Morris ve Samotij buldu, Saxton ve Thomason da buldu. @fig:d7-chapter-graph kitabın on iki bölümünü dört kesim hâlinde ve birbirlerine nasıl bağlı olduklarını gösterir.

::: figure fig:d7-chapter-graph {fig=d7-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla, dört kesim için çizilen çerçevelerin içinde. Kilometre taşı, boyalı olan Bölüm 12'dedir. Bir bölümden ötekine giden ok, ikinci bölümün birinciden bir şey kullandığını söyler. Bir bölüm, oklardan oluşan bir yolla kendisine ulaşılan bölümlere de ihtiyaç duyabilir ve böyle bir kullanımın kendi oku yoktur. Bölüm 3 ve 9 yalnızca önceki kitapları gerektirir. Bazı kısımlar önceki bir sonucu yalnızca onunla karşılaştırma yapmak için anar ve bu bir ok vermez. Bir bölüm çoğu zaman önceki bir bölümün yalnızca birkaç kısmını gerektirir ve aşağıdaki okuma yolları bunu hesaba katar.
:::

## Neden okumalı

Ekstremal bir problem, bir nesnenin bir örüntüden kaçınırsa ne kadar büyük olabileceğini sorar. Nesne, üçgen içermeyen bir çizge, herhangi iki kümesi kesişen bir küme ailesi ya da aritmetik dizi oluşturan üç terim içermeyen bir sayı kümesi olabilir. İyi bir cevabın dört parçası vardır: bir sınır, bu sınıra ulaşan bir örnek, örneğin biricikliği ve sınıra yaklaşan bütün nesnelerin yapısı.

Problemleri ifade etmek kolaydır. Onları çözen yöntemler birçok alandan gelir. Bir sınır, bir vektör uzayının boyutundan, bir polinomun derecesinden, rastgele bir kümenin entropisinden ya da bir bilgisayarın çözdüğü yarı tanımlı bir programdan gelebilir. Düzenlilik lemması, her büyük çizgenin, sayısı sınırlı köşe grupları arasındaki rastgele bir çizgeye benzediğini söyler. Bilgisayar bilimciler onu çok büyük bir çizgeyi birkaç soruyla test etmek için kullanır. Sayı teorisyenleri onu aritmetik diziler bulmak için kullanır.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- bir Turán problemi için kararlılığı ispatlamak ve onu kesin ekstremal çizgeyi bulmak için kullanmak;
- verilen bir $H$ çizgesini içermeyen en büyük ayrıt sayısını $o(n^2)$ farkıyla bulmak ve $H$ iki parçalıysa neyin bilindiğini söylemek;
- Szemerédi düzenlilik lemmasını ifade edip ispatlamak ve onu bir sayma lemması ve bir çıkarma lemmasıyla birlikte kullanmak;
- sonlu kümelerden oluşan bir aileyi zincirlerle, kaydırmayla ve gölgelerle sınırlamak;
- kümeler için bir kuralı vektörler ya da polinomlar üzerine bir önermeye dönüştürmek ve ondan bir sınır okumak;
- yoğunluklar üzerine bir problemi yarı tanımlı bir program olarak yazmak ve programın verdiği sertifikayı kontrol etmek;
- bir çizge dizisinden limitine geçmek ve örneklemeyle geri dönmek;
- bir kapsayıcı lemması ispatlamak, $H$ içermeyen çizgeleri saymak ve rastgele bir çizgenin böyle en büyük alt çizgesini bulmak.

## Bu kitap kimler için

Kitap, D4 Olasılıksal Yöntem kitabını bitirmiş, lisansüstü programın birinci yılındaki öğrenciler içindir. Her alıştırmanın bir çözümü ya da ipucu olduğu için, evde çalışan yetişkinler de onu kullanabilir. D8 Toplamsal Kombinatorik, D10 Yapısal Çizge Teorisi, D17 Ramsey Teorisi, D18 Rastgele Çizgeler, D19 Tasarımlar ve Ayrışımlar ve D23 Geliş Geometrisi ve Polinom Yöntemi bu kitaptan başlar.

Önceki kitapların şu parçalarına ihtiyacınız var.

- D4'ten: Bölüm 1'deki birinci moment ile küme ikilileri eşitsizliği ve Kısım 2.5'teki kesişme lemması. Ayrıca Bölüm 4'teki rastgele çizgelerin alt çizgelerine, Bölüm 6'daki bağımlı rastgele seçime, Bölüm 7'deki sınırlı farklara ve Bölüm 8'deki aşağı kümelere ihtiyacınız var. Bu kitabın Bölüm 7'si, oradaki Bölüm 12'den yayılmış aileleri ve ayçiçeklerini kullanır.
- D3'ten: Bölüm 8'deki Turán teoremi ve akrabaları, Bölüm 10'daki bir çizgenin özdeğerleri ve Bölüm 11'deki bir asal modulo kareler, arkadaşlık teoremi ve Paley çizgeleri.
- D1'den: Bölüm 1'deki iki yoldan sayma ve Bölüm 14'teki Ramsey teoremi.
- A1'den: Bölüm 5'teki boyut, Bölüm 7'deki determinantlar ve Bölüm 12'deki spektral teorem.
- P1'den: Bölüm 4'teki beklenen değer ve eşitsizlikleri, Kısım 10.3'teki Chernoff ve Hoeffding sınırları. Bu kitabın Bölüm 11'i ayrıca Kısım 2.5'teki birinci Borel-Cantelli lemmasını ve Kısım 10.4'teki büyük sayıların güçlü yasasını kullanır.
- N6 ve P3'ten, yalnızca Bölüm 11 için: N6'nın Bölüm 4-8'indeki integral, P3'ün Bölüm 9'undaki koşullu beklenen değer ve P3'ün Bölüm 11'indeki martingallerin yakınsaması.

Sonlu cisimler teorisine, yarı tanımlı programlamaya ya da bilgi teorisine ihtiyacınız yok. Kitap onlardan kullandığını ispatlar. Önce @sec:d7-are-you-ready testini yapın. Test yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir. Böylece yanlış bir cevap, başlamadan önce ne okumanız gerektiğini size söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Sayılarla bir soru. Bu çoğu zaman, 10 köşeli bir çizge ya da 7 satırlı bir matris gibi, elle kontrol edebileceğiniz küçük bir durumdur ve bölüm cevabı açıklar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün bu kitaptan ve önceki kitaplardan kullandığı bölümler.
4. Kısımlar. Genel bir önerme önce sayılarla görülür. Sonra tanımlar, tam ispatlarıyla teoremler ve başka örnekler gelir. Uzun bir ispat, sözcüklerle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Düzenlilik lemmasının bölüntüsü, cap kümeleri için bir arama, bir bayrak cebiri sertifikasının kontrolü ve bir parmak izinin seçimi bunlara örnektir. Programlar, kitabın kaynağındaki `examples/D7` klasöründedir ve sayılarını kontrol eden testleri vardır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de Turán teoremi, düzenlilik lemması, üçgen çıkarma lemması, Kruskal-Katona teoremi ve Kombinatorik Nullstellensatz vardır. İçinde bayrak cebirleri, çizge limitleri ve kapsayıcı teoremi yoktur, bu yüzden bu kitabın birçok teoremi hâlâ biçimsel bir ispat bekliyor. Her bölümde Lean ile bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, cevapları bölümün sonunda.
8. Notlar: fikirlerin tarihçesi, daha sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmı birlikte ister. Üç yıldız (★★★) bir fikir ister ve bunların bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bunların birçoğu özgün makalelerden gelir. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları başka araçlar ya da kendilerine ait bir kitap gerektirir. Gowers'ın düzenlilik lemması için alt sınırları ve Razborov'un üçgenler için eğrisi bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Bu kitabın hiçbir ispatı onları kullanmaz.

Ekstremal kombinatorik hızlı ilerler ve bazı cevaplar bu kitaptan daha gençtir. Yalnızca ön baskı olarak var olan bir sonuca burada iddia denir. Metin onun tarihini ve bir bağlantısını verir ve onu hiçbir hakemin kontrol etmediğini söyler. Bu kitabın hiçbir teoremi böyle bir iddia değildir ve hiçbir ispat böyle bir iddiayı kullanmaz.

## Nasıl okumalı

Önce küçük durumları hesaplayın. 5 köşeli çizgeleri çizin ya da dört elemanlı bir kümenin alt kümelerini yazın. Bu kitaptaki birçok ispat böyle bir listeden doğdu. Her sınır için üç soru sorun.

Birincisi, hangi örnek ona ulaşır? Böyle bir örnek varsa ispatın her adımına bakın ve adımın orada neden bir eşitlik olduğunu görün. Yoksa bir şey kaybettiren adımı bulun.

İkincisi, sınıra yakın nesneler neye benzer? Hepsi en iyi örneğe benziyorsa problem kararlıdır ve kararlılık çoğu zaman kesin cevabı verir.

Üçüncüsü, $n$ ne kadar büyük olmalıdır? “Bütün büyük $n$ için” sözü $n \ge 10$ demek olabilir. Düzenlilik lemmasından sonra ise hiçbir bilgisayarın yazamayacağı, ikilerden oluşan bir kule demek olabilir. Metin hangi durumun söz konusu olduğunu söyler.

Birkaç nesne birçok bölümde geri gelir. Her yeni teoremi onlar üzerinde deneyin.

- İki tarafı eşit olan tam iki parçalı çizge ve onun $r$ taraflı akrabası olan Turán çizgesi.
- Beşgen ve şişirmeleri. Şişirme, her köşenin yerine, içinde ayrıt olmayan bir köşe grubu koyar.
- $G(n, p)$ rastgele çizgesi ve rastgele görünen ama rastgele olmayan Paley çizgesi.
- $\{1, \ldots, n\}$ kümesinin, bir küpün köşeleri olarak görülen alt kümeleri.
- Fano düzlemi: yedi nokta ve yedi üçlü; her nokta ikilisi tek bir üçlünün içindedir.

## Gösterim

$G$, incelediğimiz çizgedir, $n$ köşesi ve $m$ ayrıtı vardır; $H$ ise yasak olan çizgedir. $v(H)$ ve $e(H)$, onun köşelerinin ve ayrıtlarının sayılarıdır. “$H$ içermeyen”, $H$'ye izomorf bir alt çizgesi olmayan demektir ve bu alt çizgenin üretilmiş olması gerekmez. $\operatorname{ex}(n, H)$, $n$ köşeli ve $H$ içermeyen bir çizgenin en büyük ayrıt sayısıdır. $T_r(n)$, $r$ parçalı Turán çizgesidir ve $t_r(n)$ onun ayrıtlarının sayısıdır. $\pi(H)$, Turán yoğunluğudur. Bu harfler D3'ün harfleridir.

Bir hiperçizge $\mathcal{H}$ ile gösterilir ve her ayrıtının $k$ köşesi varsa $k$-düzgündür. $[n]$, $\{1, \ldots, n\}$ kümesidir ve $\binom{[n]}{k}$, onun $k$ elemanlı alt kümelerinin ailesidir. Bir $\mathcal{F}$ ailesi, sonlu kümelerden oluşan bir kümedir, bu yüzden hiçbir küme onun içinde iki kez geçmez.

$d(A, B)$, iki köşe kümesi arasındaki ayrıtların yoğunluğudur ve $d(v)$, bir köşenin derecesidir. $\delta(G)$, $G$'nin en küçük derecesidir. Argümansız yazılan küçük bir $\delta$ sayısı, $\varepsilon$'a ait bir parametredir. $W$ bir grafondur ve $t(H, W)$, $H$'nin onun içindeki yoğunluğudur.

$\log$ doğal logaritmadır ve $\log_2$'nin tabanı 2'dir. $f = o(g)$, $n \to \infty$ iken $f/g$'nin 0'a gittiğini söyler. $f = O(g)$ ise bir $C$ sabiti için $|f| \le C g$ olduğunu söyler.

“D3, Kısım 8.2” gibi bir gönderme, D3'ün bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1-3, çizgeler için Turán problemleri hakkındadır. Bölüm 1, Turán teoreminin sınırına yakın çizgeleri inceler. Bölüm 2, iki parçalı olmayan her $H$ çizgesi için $\operatorname{ex}(n, H)$'nin ilk terimini bulur. Bölüm 3, büyüme mertebesinin çoğu zaman bilinmediği iki parçalı $H$ çizgeleri hakkındadır.

Kesim II, Bölüm 4 ve 5, Szemerédi düzenlilik lemmasını ve kullanımlarını içerir. Bölüm 4, bir çizgenin köşelerini, aralarındaki ayrıtlar neredeyse rastgele olan gruplara ayırır. Bölüm 5, böyle bir bölüntüde alt çizgeleri sayar. Az sayıda üçgeni olan bir çizgenin, az sayıda ayrıt silinerek bütün üçgenlerini kaybedebileceğini ispatlar ve Roth teoremini türetir.

Kesim III, Bölüm 6-9, küme aileleri hakkındadır. Bölüm 6, Sperner'in, Erdős, Ko ve Rado'nun, Kruskal ve Katona'nın klasik teoremlerini içerir. Bölüm 7, ayçiçekleri arar ve birleşime kapalı aileleri inceler. Bölüm 8 ve 9, bir aileyi bir vektör ya da polinom uzayının boyutuyla sınırlar.

Kesim IV, Bölüm 10-12, bütün büyük çizgelerle aynı anda çalışır. Bölüm 10, bir bilgisayarın yardımıyla yoğunluklar arasındaki eşitsizlikleri bulur. Bölüm 11, bir çizge dizisinin limitinin bulunduğu bir uzay kurar. Bölüm 12, kapsayıcı teoremini ispatlar ve onu saymak için kullanır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının kullandığı her kısmı içerir ve @fig:d7-chapter-graph resmini çizen program bunu kısım kısım kontrol eder. Birkaç kısım, önceki bir sonucu yalnızca onunla karşılaştırma yapmak için anar ve bir yol o sonucu dışarıda bırakabilir.

- Kilometre taşına giden en kısa yol: Kısım 1.1-1.5 ve 2.1-2.4 ile Kısım 12.8 dışında Bölüm 12.
- D8 Toplamsal Kombinatorik kitabına giden yol: Kısım 1.1-1.5, 2.1-2.4 ve 2.6 ile Bölüm 4 ve 5. Sonra Kısım 9.1-9.7, 12.1-12.5 ve 12.8 gelir.
- D23 Geliş Geometrisi ve Polinom Yöntemi kitabına giden yol: Kısım 6.1 ile Bölüm 3, 8 ve 9.
- Yoğun çizgeler: Bölüm 1, 2, 4, 5, 10 ve 11. Kısım 10.7 ayrıca Bölüm 6'nın bir alıştırmasını kullanır ve bu alıştırma Kısım 6.7'yi gerektirir.
- Küme sistemleri: Bölüm 6-9.
- İki yarıdan oluşan bir dönemlik ders. İlk yarı Kısım 1.1-1.5, 2.1-2.4, 3.1-3.4, 4.1-4.4 ve 5.1-5.5'tir. Sonra Kısım 6.1-6.7, 8.1-8.5, 9.1, 9.4, 9.5 ve 12.1-12.6 gelir. Ders, kilometre taşı ve onun ilk kullanımlarıyla biter.
