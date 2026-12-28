---
title: Bu kitap nasıl kullanılır
source: content/D1-discrete-mathematics/00-front/01-d1-how-to-use.md
source_hash: "91c4fb4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

64 diskli Hanoi Kulesi bulmacası $2^{64} - 1 \approx 1.8 \cdot 10^{19}$ hamle gerektirir; bu, saniyede bir hamleyle $5 \cdot 10^{11}$ yıldan fazladır. 23 kişinin bulunduğu bir odada iki kişinin doğum gününün aynı olma olasılığı yaklaşık $0.507$'dir. Numaralı altı köşe üzerinde $1296$ ağaç vardır, ama numaraları unutursanız yalnızca 6 tane kalır. Birleştirmeli sıralama bir milyon sayıyı yarım saniyeden kısa sürede sıraya koyar, eklemeli sıralamanın ise aynı makinede aynı liste için neredeyse yedi dakikaya ihtiyacı vardır. Bu olguların her biri bu kitaptandır. Kitap size sonlu nesneleri saymayı, sayımların verdiği indirgeme bağıntılarını çözmeyi ve çizgeler, ağaçlar, eşlemeler ve boyamalar hakkındaki ilk teoremleri ispatlamayı öğretir. Sonlu uzaylarda olasılık hesaplamayı ve bir algoritmanın maliyetini ölçmeyi de öğretir. Kitap, basit algoritmaların O gösterimiyle analiziyle biter. Ana teoremi basit biçimiyle ispatlar ve Dijkstra algoritmasının bir çizgedeki en kısa yolları bulduğunu ispatlar. @fig:d1-chapter-graph içindeki resim, on altı bölümü ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:d1-chapter-graph {fig=d1-front-chapter-graph width=0.95}
Bu kitabın on altı bölümü, kısa başlıklarla, kesimlere göre renklendirilmiş. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi doğrudan kullandığını söyler. Bölüm 1, 2, 3 ve 5 sol üstü doldurur; yalnızca Bölüm 14'ün kullandığı Bölüm 4 sol alttadır. Bölüm 9, 10, 12, 13 ve 14 alttan ikinci sıra boyunca dizilir, Bölüm 11 bunların üzerindedir ve Kesim IV'ün iki bölümü sağda yükselir. Bölüm 16 dört kesimin hepsini kullanır.
:::

## Neden okumalı

Bir bilgisayarın üzerinde çalıştığı nesnelerin çoğu sonludur: listeler, ağlar, çizelgeler, kodlar, veri dosyaları. Bunlarla ilgili sorular ayrık matematiğin sorularıdır. Bir program kaç durumu kontrol etmelidir? Bir algoritma $n$ büyüklüğündeki bir girdide kaç adım atar? Bir sınav kümesi beş zaman dilimine sığar mı? Bir ağ parçalanmadan önce kaç bağlantısı bozulabilir? Bu kitap size böyle soruları bir ispatla cevaplamanın araçlarını verir.

Yöntemler azdır ve ayrık matematik rafının sonraki her kitabında geri gelirler. Birebir eşlemeyle sayma, iki yoldan sayma, güvercin yuvası ilkesi ve içerme ve dışlama, Kesim I'in sayma problemlerinin çoğunu çözer. Bir indirgeme bağıntısı ve üreteç fonksiyonu, bir sayımı bir formüle dönüştürür. Bir çizge, bir ağla ilgili soruyu köşeler ve ayrıtlarla ilgili bir soruya dönüştürür. Sonlu bir uzayın olasılığı ve bir rastgele değişkenin beklenen değeri, bir nesnenin var olduğuna ilişkin kısa ispatlar verir. Kitap sizi D2 Kombinatorik, D3 Çizge Teorisi, D11 Olimpiyat Kombinatoriği ve P1 Olasılık kitaplarına, P1 üzerinden de D12 Algoritmalar'a hazırlar.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- dizilimleri, seçimleri ve bölüntüleri saymak ve bir sayımı bir birebir eşlemeyle ya da iki yoldan saymayla ispatlamak;
- binom katsayılarının özdeşliklerini sayarak ve cebirle ispatlamak ve kafes yollarını yansıma ilkesiyle saymak;
- güvercin yuvası ilkesini genel ve sonsuz biçimleriyle kullanmak ve monoton alt diziler üzerine Erdős-Szekeres teoremini ispatlamak;
- içerme ve dışlamayla saymak: düzensiz sıralamalar, örten fonksiyonlar ve Euler'in $\varphi$ fonksiyonu;
- sabit katsayılı doğrusal indirgeme bağıntılarını çözmek ve Fibonacci sayıları için Binet formülünü ispatlamak;
- formal kuvvet serileriyle hesap yapmak, bir indirgeme bağıntısını bir üreteç fonksiyonla çözmek ve ikili ağaçları, Dyck yollarını ve tam sayı bölüntülerini bir üreteç fonksiyonla saymak;
- iki türden Stirling sayılarını ve Bell sayılarını indirgeme bağıntılarından hesaplamak;
- çizgeler hakkındaki ilk teoremleri ispatlamak: el sıkışma lemması, Euler devreleri üzerine Euler teoremi, uzunluğu tek sayı olan döngülerle iki parçalılık testi ve ağaçların karakterizasyonları;
- genişlik öncelikli aramayı, derinlik öncelikli aramayı ve Kruskal algoritmasını çalıştırmak ve bunların ne bulduğunu ispatlamak;
- etiketli ağaçlar için $n^{n-2}$ Cayley formülünü Prüfer koduyla ispatlamak;
- eşlemeler üzerine Hall ve Kőnig teoremlerini ispatlamak, artırıcı yollarla bir en büyük eşleme ve Gale ve Shapley algoritmasıyla bir kararlı eşleme bulmak;
- çizgeleri boyamak, düzlem çizgeleri için Euler formülünü kullanmak ve beş renk teoremini ispatlamak;
- $R(3, 3) = 6$ gibi küçük Ramsey olgularını ve Erdős'ün sayarak bulduğu alt sınırı ispatlamak;
- sonlu uzaylarda olasılıkları, beklenen değerleri ve varyansları hesaplamak, beklenen değerin doğrusallığını ve Chebyshev eşitsizliğini kullanmak;
- basit bir algoritmanın çalışma süresini O gösterimiyle ifade etmek ve ispatlamak.

## Bu kitap kimler için

Kitap, F1 İspatlar kitabını bitirmiş, matematik ya da bilgisayar bilimi okuyan, üniversitenin birinci yılındaki öğrenciler içindir. Kullandıkları yöntemlerin arkasındaki ispatları isteyen programcılar için de yazılmıştır. Kendi hızında, bir arkadaşla ya da bir çalışma grubuyla çalışan yetişkinler için de yazılmıştır. Matematik olimpiyatına hazırlanan güçlü lise öğrencileri de okuyabilir. Aşağıda anlatılan Bağlantı kısımlarının dışında kitap doğrusal cebir kullanmaz; analizden de yalnızca $e^x$ ve $\ln x$ için, aşağıda adı geçen üç eşitsizliği kullanır. Geri kalan her şey F1'den ve okul cebirinden gelir.

F1, ispatların dili ve şu bölümleri için gerekir:

- F1, Bölüm 4: kümeler, birleşimler, kesişimler ve tümleyenler, kartezyen çarpım ve kuvvet kümesi. Bölüm 1 bunları sayar.
- F1, Bölüm 5: fonksiyonlar, her şeyden önce birebir örten fonksiyonlar ve tersleri, $[n]$ üzerinde fonksiyon olarak diziler ve $\lfloor x \rfloor$ tam değeri.
- F1, Bölüm 6: bağıntılar, denklik bağıntıları ve bir kümenin bölüntüleri. Bölüm 1, 8, 9 ve 10 bunları kullanır.
- F1, Bölüm 7: tümevarımla ve güçlü tümevarımla ispatlar, özyinelemeli tanımlar, Fibonacci sayıları, faktöriyel ve Pascal kuralı ile binom teoremiyle birlikte binom katsayıları. Hemen her bölüm bunları kullanır.
- F1, Bölüm 8: kalanlı bölme ve en büyük ortak bölen, Bölüm 4 ve 5 için.
- F1, Bölüm 9: asal sayılar, denklikler ve Euler fonksiyonu, Kısım 3.6 ve 5.5 için.
- F1, Bölüm 10: sonlu ve sonsuz kümeler ve güvercin yuvası ilkesi, Bölüm 4 ve 9 için.

Okul cebirinden Bölüm 6 için polinomlar, kökleri ve kök formülü, Bölüm 7 için polinomların bölünmesi gerekir. Kısım 7.3 basit kesirlere ayırmayı hatırlatır. Kısım 15.6, $1 - x \le e^{-x}$ eşitsizliğini kullanır. Kısım 16.3 doğal logaritmayı ve onun için iki eşitsizliği kullanır; metin bunu yerinde söyler.

Önce @sec:d1-are-you-ready kısmındaki testi çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten F1 kısmının adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

D2 Kombinatorik, D3 Çizge Teorisi, D11 Olimpiyat Kombinatoriği ve P1 Olasılık bu kitaptan başlar. D2, Bölüm 1 ile 9 arasını, 11 ve 16'yı kullanır. D3, Bölüm 9 ile 13 arasını ve Bölüm 15'in olasılığını kullanır. D11, Bölüm 1 ile 15 arasını, bir kısmında da Bölüm 16'yı kullanır. P1, Bölüm 15'in sonlu olasılık uzaylarından başlar ve Markov zincirleri bölümü, Bölüm 9 ve 10'un yürüyüşlerini ve Bölüm 6'nın indirgeme bağıntılarını kullanır. D12 Algoritmalar, Bölüm 16'dan devam eder.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve F1'in bölümleri.
4. Kısımlar. Her kısım, elle sayabileceğiniz ya da çizebileceğiniz küçük bir durumla başlar, sonra tanımları, tam ispatlarıyla teoremleri ve başka örnekleri verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Birçok kısım, Go dilinde bir programla birlikte bir algoritma verir. Programlar, kitabın kaynağındaki `examples/D1` klasöründedir ve onları kontrol eden testlerle birliktedir. Programlar permütasyonları ve alt kümeleri listeler, binom katsayılarını, Stirling sayılarını ve bölüntülerin sayısını hesaplar ve bir derece listesini test eder. Bölüm 10'un aramalarını da çalıştırır, en küçük kapsayan ağaçlar ve Prüfer kodları kurar, eşlemeler ve kararlı eşlemeler bulur ve çizgeleri boyar. Başkaları doğum günlerinin ve kuponların simülasyonunu yapar, listeleri sıralar ve Dijkstra algoritmasını çalıştırır.
6. “Lean'de” adlı kutular. Kitabın teoremlerinin çoğu, bir ispatın her adımını kontrol eden bir bilgisayar programı olan Lean ile de ispatlanmıştır. Kutu, teoremin Lean'deki adını ve Lean'in okuduğu biçimiyle ifadesini verir. Bu kutuları atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak bunları okumayı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. (Hesaplama) ile işaretli alıştırmalar, bölümün bir programını çalıştırmanızı, değiştirmenizi ya da bir program yazmanızı ister. (Lean) ile işaretli alıştırmalar, küçük bir olguyu Lean'de ifade etmenizi ya da ispatlamanızı ister. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır. Birçok bölümün alıştırmaları “Konuşalım” ile biter: bir arkadaşla ya da bir grupla tartışılacak sorular.

Bazı kısımlar, “Bağlantı: N1” gibi başka bir kitabın işaretini taşır. Bu Bağlantı kısımları, N1 Analiz'deki analizi ya da A1 Doğrusal Cebir'deki matrisleri kullanır; bu kitabın onlara ihtiyacı yoktur. Bunlardan dört tane vardır. Kısım 5.3'ün sonu, düzensiz sıralamaların oranının $1/e$'ye yakınsadığını gösterir. Kısım 7.7, bir formal kuvvet serisini yakınsaklık yarıçapı olan bir fonksiyon olarak okur. Kısım 9.7'nin sonu yürüyüşleri komşuluk matrisinin kuvvetleriyle, Kısım 11.7 kapsayan ağaçları bir determinantla sayar. Bir Bağlantı kısmını atlayabilirsiniz; işareti olmayan hiçbir kısım ona dayanmaz.

Kitap birkaç teoremi, ispatları uzun olduğu için, tam ispat vermeden ifade eder: mükemmel eşlemeler üzerine Tutte teoremi, Brooks teoremi, Vizing teoremi, matris-ağaç teoremi ve Kuratowski teoremi. Her ifade, örneklerle ve ispatın kısa olan parçasıyla birlikte gelir. D3 Çizge Teorisi beşini de ispatlar. Dört renk teoremi tarihiyle birlikte ifade edilir ve Bölüm 13 beş renk teoremini ispatlar.

## Nasıl çalışmalı

Küçük durumları elle sayın. Bir formülün ispatını okumadan önce, $n = 3$ ya da $n = 4$ için nesneleri listeleyin ve listeyi formülle karşılaştırın. Listeler kısadır ve çoğu zaman ispatın neden işe yaradığını gösterir. Çizgelerle ilgili bir teoremi okumadan önce iki ya da üç çizge çizin ve ifadeyi bunlar üzerinde test edin. Kitabın resimlerinin çoğu böyle listeler ve çizimlerdir.

Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın. Bu kitaptaki birçok ispat bir birebir eşlemedir ya da iki yoldan saymadır ve bunları bir kez başka birine açıkladığınızda hatırlamak kolaylaşır. Başkalarıyla çalışıyorsanız sırayla çalışın: bir kişi tahtada bir ispatı açıklar, ötekiler her adımın neden geçerli olduğunu sorar.

Bir formülü $n$'nin birçok değeri üzerinde test etmekte ve bir algoritmayı büyük bir girdide çalıştırmakta bilgisayar yardımcı olur. Kitabın Go programları, kitaptaki dizilerin çoğunun ilk terimlerini hesaplar. Küçük durumları önce elle yapın, sonra cevabınızı kontrol etmek için bir program kullanın.

## Gösterim

Kitap F1'in gösterimini kullanır. $n \ge 0$ tam sayısı için $[n] = \{1, 2, \dots, n\}$'dir ve $\lvert A \rvert$, sonlu bir $A$ kümesinin büyüklüğüdür. $A$'nın $k$ elemanlı alt kümelerinin kümesi $\binom{A}{k}$, azalan faktöriyel de $n^{\underline{k}} = n (n - 1) \cdots (n - k + 1)$'dir. İkinci ve birinci tür Stirling sayıları $S(n, k)$ ve $c(n, k)$'dir ve kitap yalnızca işaretsiz $c(n, k)$ sayılarını kullanır. Fibonacci sayıları $F_n$, düzensiz sıralama sayıları $D_n$, Bell sayıları $B_n$'dir; $p(n)$ ise $n$ tam sayısının bölüntülerinin sayısıdır. Bir $A(x)$ formal kuvvet serisinde $x^n$'nin katsayısı $[x^n] A(x)$'tir.

Bir çizge $G = (V, E)$'dir ve $uv$, uçları $u$ ve $v$ olan ayrıttır. Bir köşenin derecesi $\deg(v)$, komşularının kümesi $N(v)$'dir; $\delta(G)$ ve $\Delta(G)$ en küçük ve en büyük derecedir. Kromatik sayı $\chi(G)$, kromatik indeks $\chi'(G)$'dir. Tam çizge, yol ve döngü $K_n$, $P_n$ ve $C_n$'dir. Bölüm 7 ve 11'de $C_n$ aynı zamanda Catalan sayısıdır; metin hangisini kastettiğini her zaman söyler.

Bir olasılık $\mathbb{P}(A)$, bir beklenen değer $\mathbb{E}[X]$, bir varyans $\operatorname{Var}(X)$'tir. Bölüm 16, bir maliyetin büyümesi için $f(n) = O(g(n))$, $\Omega(g(n))$ ve $\Theta(g(n))$ yazar. 2 tabanında logaritma $\log_2$, doğal logaritma $\ln$'dir. Kitap $O$ ve $\Theta$ içinde tabansız $\log n$ yazar, çünkü iki taban bir sabit çarpan farkıyla aynı büyümeyi verir. “F1, Kısım 7.6” gibi bir gönderme, F1'in bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1 ile 5 arası, sayma üzerinedir. Toplama ilkesinden ve çarpma ilkesinden başlar, dizilimleri ve seçimleri sayar ve binom katsayılarının özdeşliklerini ispatlar. Sonra bir nesnenin var olduğunu ispatlamak için güvercin yuvası ilkesini, bir özellikler listesinden kaçınan nesneleri saymak için de içerme ve dışlamayı kullanır. Kesim II, Bölüm 6 ile 8 arası, sayımları formüllere dönüştürür. Doğrusal indirgeme bağıntılarını çözer, sonra indirgeme bağıntılarını çözmek ve ağaçlarla bölüntüleri saymak için üreteç fonksiyonları kullanır ve Stirling ve Bell sayılarıyla biter. Kesim III, Bölüm 9 ile 14 arası, çizgeler üzerinedir. Çizgeleri, yürüyüşleri ve bağlantılı çizgeleri tanımlar ve ağaçları, eşlemeleri, boyamaları ve düzlem çizgelerini inceler. Ramsey teorisinin ilk sonuçlarıyla biter. Kesim IV, Bölüm 15 ve 16, şansı ve maliyeti ekler. Bölüm 15 olasılığı sonlu kümeler üzerinde kurar ve onu verilen bir özelliğe sahip çizgelerin var olduğunu ispatlamak için kullanır. Bölüm 16 algoritmaların maliyetini ölçer, ana teoremi basit biçimiyle ispatlar ve Dijkstra algoritmasının doğru olduğunu ispatlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve çoğu sonraki bir kitaba götürür.

- Bir dönemlik ilk ders: Bölüm 1 ile 6 arası, 9, 10 ve 12, Kısım 11.5 olmadan Bölüm 11 ve Kısım 13.1 ile 13.3 arası. Kısım 11.5, Bölüm 7'nin Catalan sayılarını kullanır.
- D2 Kombinatorik'e giden sayma yolu: Bölüm 1 ile 8 arası, sonra ağaçlar ve Cayley formülü için Bölüm 9 ile 11 arası ve O gösterimi için Kısım 16.1 ile 16.3 arası.
- D3 Çizge Teorisi'ne giden çizge yolu: Bölüm 1, 2 ve 9-13, Kısım 11.5 olmadan. Sonra Ramsey teorisi için Bölüm 3, 4 ve 14'ü, son kısmındaki olasılıksal yöntem için de Bölüm 15'i ekleyin.
- D12 Algoritmalar'a giden bilgisayar bilimi yolu: Bölüm 1 ile 3 arası, 5 ve 6, Kısım 7.1 ve 7.4, Bölüm 9 ile 12 arası, Kısım 15.1 ile 15.6 arası ve Bölüm 16. Go programlarını da çalıştırın.
- P1 Olasılık'a giden olasılık yolu: Bölüm 1 ile 3 arası, 5 ve 6 ve Kısım 15.1 ile 15.6 arası. P1'in Markov zincirleri bölümünde kullandığı, çizgelerdeki yürüyüşler için Bölüm 9 ve 10'u ekleyin.
- D11 Olimpiyat Kombinatoriği'ne giden olimpiyat yolu: Bölüm 1 ile 15 arası, çok sayıda üç ve dört yıldızlı alıştırmayla birlikte.
