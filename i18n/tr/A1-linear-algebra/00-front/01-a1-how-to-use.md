---
title: Bu kitap nasıl kullanılır
source: content/A1-linear-algebra/00-front/01-a1-how-to-use.md
source_hash: "3b683aff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yaklaşık iki bin yıl önce, Çince bir problem kitabı olan *Matematik Sanatı Üzerine Dokuz Bölüm*, üç üründen her birinin bir demetinin ne kadar tahıl verdiğini soruyordu. Kitap, üç bilinmeyenli üç doğrusal denklem oluşturan üç hasat veriyor ve bu denklemleri bir sayma tahtası üzerinde çözüyordu. Cevap $9\frac14$, $4\frac14$ ve $2\frac34$ ölçektir ve sayma tahtasının yöntemi, bugün hâlâ kullandığımız yok etmedir. Aynı yöntem bir bilgisayarda 1000 bilinmeyenli bir sistemi yaklaşık 670 milyon işlemle çözer ve bilinmeyen sayısı bunun iki katı olan bir sistemin maliyeti yaklaşık sekiz kattır. Yedi bit, bir mesajın dört bitini öyle taşıyabilir ki alıcı, yanlış olan herhangi bir biti bulur ve düzeltir. Kod kelimeleri, 0 ve 1 olmak üzere iki elemanlı cisim üzerinde yedi bilinmeyenli üç denklemin çözümleridir. Her yıl bir şehirde yaşayanların $\%10$'unun banliyölere, banliyölerde yaşayanların $\%20$'sinin de şehre taşındığını varsayın. O zaman şehrin ve banliyölerin payları, her başlangıçtan $\frac23$ ve $\frac13$ değerlerine yaklaşır. 128'e 128 piksellik gri bir resim, 16 384 sayıdan oluşan bir matristir. Rankı 20 olan en iyi yaklaşımı 5140 sayı saklar ve hatası, bir matrisin en büyük uzatmasıyla ölçüldüğünde, resmin kendisininkinin $0.013$ katıdır. Ünlü bir tablo, 150 iris çiçeğinin her birinin dört ölçümünü listeler. Dört ölçümün uzayındaki bir yön, tablonun yayılımının $\%92.5$'ini açıklar. Bu kitap bu olguların her birini açıklar. Doğrusal sistemleri çözer ve bunların götürdüğü uzayları ve dönüşümleri inceler. Sonra bir matrisin döndürmediği yönleri, çözümü olmayan bir sistemin en iyi cevabını ve bir veri tablosunun ana yönlerini bulur. Kitabın dönüm noktası tekil değer ayrışımıdır (@thm:svd). $m \times n$ boyutlu her gerçek $A$ matrisi, $U$ ve $V$ ortogonal matrisler olmak üzere, bir $A = U\Sigma V^{\mathsf T}$ çarpımıdır. $\Sigma$ matrisi, köşegenindeki $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_r > 0$ sayıları dışında sıfırdır; burada $r$, $A$'nın rankıdır. Demek ki her matris uzayı döndürür, birbirine dik eksenler boyunca uzatır ve yeniden döndürür; burada bir döndürme bir yansıma da içerebilir. Eckart ve Young'ın teoremine göre (@thm:eckart-young) ayrışımın ilk $k$ terimi, rankı $k$ olan en yakın matrisi verir; yukarıdaki resme yalnızca 5140 sayının yetmesi bundandır. @fig:a1-chapter-graph içindeki resim, kitabın beş kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:a1-chapter-graph {fig=a1-front-chapter-graph width=0.95}
Bu kitabın on dört bölümü, kısa başlıklarla, beş kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Kesim III, IV ve V'in her biri, kendinden önceki bütün kesimleri kullanır.
:::

## Neden okumalı

S23 Vektörler ve Karmaşık Sayılar, düzlemde ve uzayda vektörler çizdi, uzunlukları ve açıları standart iç çarpımla ölçtü. S14 Doğrusal Fonksiyonlar iki bilinmeyenli iki doğrusal denklemi çözdü, S24 Önkalkülüs ise veriye göz kararıyla bir doğru uydurdu. Bu kitap bu becerilerden başlar ve onları istenen sayıda bilinmeyene taşır. 3 denklemli bir sistem de 3000 denklemli bir sistem de aynı adımlarla çözülür ve aynı birkaç fikir, bir çözümün ne zaman var olduğunu ve kaç çözüm bulunduğunu söyler. Sonra kitap sistemlerden dönüşümlere geçer. Bir matris, doğruları doğrulara gönderen bir dönüşümdür. Dönüşümle ilgili sorular matrisle ilgili sorulardır: hangi vektörleri sıfıra gönderdiği, hangi vektörlere ulaştığı, alanları nasıl değiştirdiği ve hangi yönleri döndürmediği.

Doğrusal cebir, matematiğin dışındaki birçok alanda kullanılır. Bir arama motoru web sayfalarını bir özvektörle sıralar. Bir grafik programı bir modeli matrislerin bir çarpımıyla hareket ettirir. Bir istatistikçi en küçük karelerle bir doğru uydurur, bir mühendis bir direnç ağının denklemlerini yok etmeyle çözer. Bir resim, bir ses kaydı ya da bir veri tablosu bir matristir ve tekil değer ayrışımı onun ana parçalarını bulur. Matematiğin sonraki kitapları, çok değişkenli analizden gruplara, çizgelere ve diferansiyel denklemlere kadar, doğrusal cebiri sürekli kullanır. Bu kitap teoriyi tam ispatlarıyla verir, böylece her yöntemin neden işe yaradığını bilirsiniz; yöntemleri de program olarak verir, böylece onları büyük problemlerde kullanabilirsiniz.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- bir doğrusal sistemi satır indirgemeyle, elle ya da bir programla çözmek ve indirgenmiş basamak biçiminden sistemin çözümünün olmadığını, bir tane olduğunu ya da sonsuz çoklukta olduğunu söylemek;
- matrislerle dönüşüm olarak hesap yapmak; bileşke olarak çarpımı, tersi, LU ayrışımını ve taban değiştirmeyi kullanmak;
- bir kümenin alt uzay olduğunu ispatlamak, bir matrisin dört temel alt uzayının birer tabanını ve boyutlarını bulmak ve rank-sıfırlık teoremini kullanmak;
- bir determinantı yok etmeyle ve kofaktörlerle hesaplamak, onu işaretli bir hacim olarak ve bir dönüşümün hacimleri çarptığı sayı olarak okumak;
- özdeğerleri ve özvektörleri bulmak, bir matrisin köşegenleştirilebilir olup olmadığına karar vermek ve cevabı matris kuvvetleri, indirgeme bağıntıları, Markov zincirleri ve diferansiyel denklem sistemleri için kullanmak;
- bir alt uzaya izdüşüm almak, bir tabanı Gram-Schmidt yöntemiyle ve Householder yansımalarıyla ortonormal yapmak ve bir en küçük kareler problemini normal denklemlerle ve QR ayrışımıyla çözmek;
- gerçek simetrik matrisler için spektral teoremi ifade etmek ve kullanmak, bir matrisin pozitif tanımlı olup olmadığını test etmek;
- tekil değer ayrışımını sözde tersle, koşul sayısıyla ve daha düşük ranklı en iyi yaklaşımla birlikte hesaplamak ve okumak;
- bir veri tablosunun temel bileşenlerini bulmak ve her birinin tablonun yayılımının ne kadarını açıkladığını söylemek;
- kitaptaki bir teoremin Lean'deki ifadesini okumak ve metnin söylediğini söylediğini kontrol etmek.

## Bu kitap kimler için

Kitap, okul matematiğini bitirmiş, üniversitenin birinci yılındaki öğrenciler içindir. Fen, mühendislik, ekonomi ve bilgisayar öğrencileri için ve işlerinde doğrusal cebir kullanan ve programlarının ne hesapladığını bilmek isteyen programcılar için de yazılmıştır. Bir fen ya da mühendislik öğrencisi her bölümü izleyebilir, ilk okumada uzun ispatları atlayabilir ve Go programlarını ve (Hesaplama) ile işaretli alıştırmaları kullanabilir. Sonraki birçok kitap bu kitaptan başlar. A2 İleri Doğrusal Cebir onun tamamını gerektirir. N2 Çok Değişkenli Analiz ondan ve N1 Analiz'den; A3 Gruplar ve F4 Biçimsel Matematik ise ondan ve F1 İspatlar'dan başlar. D2 Kombinatorik ve D3 Çizge Teorisi ondan ve D1 Ayrık Matematik'ten başlar. Bu altı kitabın hepsi yazılmıştır.

S24 Önkalkülüs ve onun aracılığıyla ondan önceki okul kitapları gerekir. Bu kitap onların bazılarını ötekilerden daha çok kullanır. S23'ten düzlemin ve uzayın vektörlerini toplamları, uzunlukları, açıları ve standart iç çarpımlarıyla, karmaşık sayıları da modülleriyle kullanır. S14 ve S15'ten birinci ve ikinci dereceden denklemleri, S16 ve S19'dan Pisagor teoremini, kosinüs teoremini ve sinüs ile kosinüsün değerlerini kullanır. S17'den fonksiyonları, bileşkelerini ve terslerini, S20'den $\sum$ ile yazılan toplamları ve tümevarımı kullanır. Bölüm 14, S22'nin ortalamasını ve standart sapmasını kullanır. Önce @sec:a1-are-you-ready kısmındaki testi çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

Kitap ilk bölümden başlayarak tam ispatlar yazar. Yol arkadaşı, kümelerin ve fonksiyonların dilini ve ispatın yaygın biçimlerini öğreten F1 İspatlar'dır. F1'i önce okuyabilir ya da bu kitabın bir bölümü gerektirdiğinde F1'in bölümlerini bu kitabın yanında okuyabilirsiniz. Tablo, bu kitabın F1'i nerede kullandığını gösterir.

| F1 İspatlar | Bu kitabın kullandığı | Bu kitabın bölümleri |
| --- | --- | --- |
| Bölüm 4 | kümeler ve $\{\, x \mid \dots \,\}$ gösterimi | 1 ve 4 |
| Bölüm 5 | fonksiyonlar, bileşkeleri ve tersleri, birebir ve örten dönüşümler | 1, 3, 4 ve 6 |
| Kısım 2.5 | bir nesnenin tek olduğunun ispatları | 4 |
| Kısım 3.4 | çelişkiyle ispat | 5 |
| Bölüm 7 | tümevarımla ispat | 3, 5, 7, 8, 10 ve 12 |

Kısım 9.4 ve 9.5 dışında kitap analiz bilgisi gerektirmez. Bu iki kısım $e^{at}$, $\cos t$ ve $\sin t$'nin türevlerini, çarpım kuralını ve bir aralıkta türevi sıfır olan bir fonksiyonun sabit olduğu olgusunu kullanır. Bölüm 6'daki ve Kısım 10.1-10.3, 10.5 ve 11.5'teki bazı örnekler ve alıştırmalar polinomların, $\sin$ ve $\cos$ fonksiyonlarının türevlerini ve integrallerini alır. N1 Analiz bu olguları öğretir ve kısımlar bunlardan hangilerini kullandığını söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım, çoğunlukla iki ya da üç boyutta, elle hesaplayabileceğiniz somut bir örnekle başlar. Sonra tanımları, tam ispatlarıyla teoremleri ve çözümlü örnekleri verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Her yöntem numaralı adımlar olarak, çoğu ayrıca Go dilinde bir program olarak yazılmıştır. Programlar, kitabın kaynağındaki `examples/A1` klasöründe, `github.com/tamnd/math3-handbook/examples` modülündedir. Paketler, bölümlerin onları ilk kullandığı sırayla `mat`, `rref`, `lu`, `codes`, `graphics`, `det`, `eigen`, `markov`, `graph`, `ode`, `qr`, `lsq`, `chol`, `jacobi`, `svd` ve `pca`'dır. Her paketin, programları elle bulabileceğiniz cevaplara karşı kontrol eden testleri vardır. Programlar yalnızca Go'nun standart kütüphanesini ve aynı modülün başka paketlerini kullanır, bu yüzden onları çalıştırmak için başka bir şeye ihtiyacınız yoktur.
6. “Lean'de” adlı kutular. Kitabın teoremlerinin çoğu, serinin Lean kütüphanesinde, bir ispatın her adımını kontrol eden bir bilgisayar programı olan Lean ile de ispatlanmıştır. Kutu, teoremin Lean'deki adını ve Lean'in okuduğu biçimiyle ifadesini verir. Bu kutuları atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak bunları okumayı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte ve yazılımda nereye vardıkları ve başka kitaplar.
9. Bölümün sembollerinin bir tablosuyla birlikte bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve birçoğunun ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. (Hesaplama) ile işaretli alıştırmalar, bölümün bir programını çalıştırmanızı, değiştirmenizi ve gördüğünüzü açıklamanızı ister. (Lean) ile işaretli alıştırmalar, Lean'de bir ispatı tamamlamanızı ister. Serinin Lean kütüphanesi bunları ispatı boş bırakılmış olarak ifade eder ve çözümlerini de içerir. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.
11. “Konuşalım”: bir arkadaşla ya da bir grupla tartışılacak sorular, bölümü okumamış birine açıklanacak bir fikir ve başkalarına gösterilecek küçük bir proje.

## Nasıl okunmalı

Genel ifadeyi okumadan önce hesap yapın. Kitabın fikirlerinin çoğu düzlemde görülebilir: kesişen iki doğru, iki ok ve toplamlarının paralelkenarı, birim çember ve bir matrisin ondan yaptığı elips. Resmi çizin, kısmın örneğini kalemle yapın ve teoremi ancak ondan sonra okuyun. Boyutu 2 ya da 3 olan bir matris, boyutu 1000 olan bir matrisin yaptıklarının çoğunu gösterir ve onu elle kontrol edebilirsiniz.

Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın. Bu kitaptaki birçok ispat, önceki hangi teoremi kullanacağınızı gördüğünüzde kısadır. Birkaçı uzundur; indirgenmiş basamak biçiminin tek olduğunun ispatı ve spektral teoremin ispatı bunlardandır. İlk okumada böyle bir teoremin ne söylediğini not edip onu kullanabilir, ispatına sonra dönebilirsiniz.

Sonra kısmın Go programını kitabın örneği ve kendi örneğiniz üzerinde çalıştırın. Bir bilgisayar, elle bir gününüzü alacak bir işi bir saniyede yapar, ama sabit sayıda basamakla çalışır. Kısım 2.7, 11.6 ve 13.4, bir hesabın ne kadar kaybedebileceğini ve bunun nedenini gösterir. Bir program ile elle yaptığınız hesap uyuşmazsa nedenini bulun: bu neden, çoğu zaman o gün öğrendiğiniz en yararlı şeydir.

Doğrusal cebiri başkalarıyla çalışmak iyidir. Bir ispatı bir arkadaşınıza açıklayın, anlamadığınız adımı bulursunuz. Bir alıştırmaya verdiğiniz cevapları karşılaştırın, aynı alt uzayın iki farklı tabanının ikisinin de doğru olduğunu görürsünüz. Her bölümün sonundaki “Konuşalım” soruları bunun için yazılmıştır.

## Gösterim

Vektörler kalın harfle, $\mathbf{v}$, sayılar düz harfle, $c$, yazılır. $\mathbb{R}^n$'nin bir vektörü, $n$ gerçek sayıdan oluşan bir sütundur. Metinde yer kazanmak için çoğu zaman $(1, 2, 3)$ gibi bir satır olarak yazılır. Bir matris büyük harftir ve $a_{ij}$ onun $i$. satırındaki ve $j$. sütunundaki elemanıdır. Bölüm 10'dan itibaren $\langle \mathbf{u}, \mathbf{v} \rangle$ bir iç çarpımdır; bu, standart iç çarpım ya da başka bir iç çarpım olabilir. Bazı semboller kitaptan kitaba değişir ve bu kitap şunları kullanır. $C(A)$, $N(A)$, $C(A^{\mathsf T})$ ve $N(A^{\mathsf T})$, $A$'nın sütun uzayı, sıfır uzayı, satır uzayı ve sol sıfır uzayıdır. Karakteristik polinom, başkatsayısı 1 olan $p_A(\lambda) = \det(\lambda I - A)$ polinomudur. $\lVert A \rVert$ bir matrisin spektral normu, yani en büyük tekil değeridir. Her bölümün özeti sembollerini, her birinin başladığı kısımla birlikte listeler.

“Kısım 5.6” gibi bir gönderme bu kitabın bir kısmını, “S23, Kısım 3.3” ise S23'ün bir kısmını gösterir. Sözde kod, metin gibi, bir matrisin satırlarını ve sütunlarını 1'den sayar. Go programları, Go'nun yaptığı gibi, onları 0'dan sayar; Lean kütüphanesi de bir vektörün elemanlarını 0'dan sayar. A2 İleri Doğrusal Cebir, sonraki kitapların çoğu gibi, vektörleri düz harfle yazar ve bunu başında söyler.

## Beş kesim

Kesim I, Bölüm 1 ile 3 arası, kitabın nesnelerini verir: vektörler, doğrusal sistemler ve matrisler. Kesim II, Bölüm 4 ile 6 arası, hesapların arkasındaki yapıyı verir: vektör uzayları, tabanlar ve boyut, doğrusal dönüşümler. Kesim III, Bölüm 7 ile 9 arası, determinantı ve özdeğerleri verir ve bunları Markov zincirlerinde, çizgelerde ve diferansiyel denklemlerde kullanır. Kesim IV, Bölüm 10 ve 11, izdüşümler ve en küçük karelerle birlikte uzunlukları ve açıları ekler. Kesim V, Bölüm 12 ile 14 arası, simetrik matrisler için spektral teoremi, dönüm noktası olan tekil değer ayrışımını ve verinin temel bileşenlerini verir.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür. Burada adı geçen bütün kitaplar yazılmıştır.

- Her okur için çekirdek: Bölüm 1 ile 8 arası ve 10.
- Bir dönemlik ders: Bölüm 1 ile 8 arası, 10 ve 11.
- A2 İleri Doğrusal Cebir'e ve onun üzerinden öteki cebir kitaplarına giden yol: on dört bölümün hepsi. A3 Gruplar da bu kitaptan başlar ve Bölüm 2 ile 4 arasını, 6, 7 ve 10'u gerektirir.
- N2 Çok Değişkenli Analiz'e giden yol: Bölüm 1 ile 8 arası ve 10 ile 12 arası, sonra bir matrisin normu için Kısım 13.1 ile 13.4 arası.
- D2 Kombinatorik ve D3 Çizge Teorisi'ne giden yol: Bölüm 1 ile 5 arası, 7, 8, 10 ve 12, ayrıca bir çizgenin Laplace matrisi üzerine Kısım 9.3.
- F4 Biçimsel Matematik'e giden yol: Bölüm 1 ile 6 arası. F4'ün Bölüm 9'u vektör uzaylarını ve tabanları Mathlib'den alır ve Bölüm 6'nın doğrusal dönüşümlerini, rank-sıfırlık teoremine kadar, Lean'de kurar.
- Veri ve hesaplama için yol: Bölüm 1-5, 7, 8 ve 10-14. Bu yol, sonra okuyabileceğiniz Bölüm 6 ve 9'u dışarıda bırakır. A2 ve N2 üzerinden C1 Sayısal Analiz, C3 Sayısal Doğrusal Cebir ve P2 İstatistik kitaplarına götürür.
