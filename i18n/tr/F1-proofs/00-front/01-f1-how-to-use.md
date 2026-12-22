---
title: Bu kitap nasıl kullanılır
source: content/F1-proofs/00-front/01-f1-how-to-use.md
source_hash: "6a846534"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir masanın üzerinde dört kart duruyor ve E, K, 4 ve 7'yi gösteriyor. Her kartın bir yüzünde bir harf, öbür yüzünde bir doğal sayı var. “Bir kartın bir yüzünde ünlü harf varsa, öbür yüzünde çift sayı vardır” kuralını test etmek için hangi kartları çevirmelisiniz? 1968'de psikolog Peter Wason, çok az kişinin 7 kartını çevirdiğini buldu; oysa 7 kartı, çevirmeniz gereken iki karttan biridir. $n^2 + n + 41$ sayısı 0'dan 39'a kadar her $n$ için asaldır, $n = 40$ için ise $1681 = 41 \cdot 41$'dir. Demek ki kırk kontrol, bütün $n$'ler hakkındaki bir iddiayı ispatlamaz. 100'e kadar 25, 10 000'e kadar 1229 asal sayı vardır. Öklid, yaklaşık 2300 yıl önce, birkaç satırlık bir ispatla listenin hiç bitmediğini ispatladı. Bob, 3233 ve 17 sayılarını yayımlar. Alice, 65 olan mesajını $65^{17} \bmod 3233 = 2790$ sayısına çevirir ve açıkça gönderir. $3233 = 61 \cdot 53$ olduğunu bilen Bob, 2790'ı yeniden 65'e çevirebilir ve büyük sayılarda bunu yalnızca o yapabilir. Her doğal sayı için bir odası olan bir otel doludur, yine de yeni bir misafir alır. Rasyonel sayılar tek bir listeye konabilir, ama hiçbir liste bütün gerçek sayıları içermez. Bu kitap bu olguların her birini açıklar. Matematiğin dilini, yani önermeleri, niceleyicileri, kümeleri, fonksiyonları ve bağıntıları, ayrıca ispatın yaygın biçimlerini öğretir. Sonra bunları tam sayılar, asal sayılar ve sonsuz kümeler üzerinde kullanır. Dönüm noktası, kümelerin büyüklüğü üzerine iki teoremdir. Cantor teoremi (@thm:cantor-power-set), bir $A$ kümesinden $P(A)$ kuvvet kümesine giden hiçbir fonksiyonun örten olmadığını söyler; dolayısıyla en büyük sonsuzluk yoktur. Schröder-Bernstein teoremi (@thm:schroeder-bernstein), iki kümenin her birinden ötekine birebir bir fonksiyon varsa bu iki kümenin aynı büyüklükte olduğunu söyler. Bölüm 10 iki teoremi de sözcüklerle ispatlar, Kısım 10.9 ise onları, ispatları kontrol eden bir program olan Lean'de okur. Bölüm 12'de kendi kısa Lean ispatlarınızı yazarsınız. @fig:f1-chapter-graph içindeki resim, kitabın dört kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:f1-chapter-graph {fig=f1-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, dört kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Kesim IV kendinden önceki bütün kesimleri kullanır, bu yüzden Kesim II ve III'ün üstünde bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler.
:::

## Neden okumalı

Okulda, Pisagor teoremi ve $\sqrt2$'nin irrasyonel olduğu gibi bazı olguların ispatlarıyla karşılaştınız. Kuralların çoğu size verildi ve siz onları hesaplarda kullandınız. Matematiğin sonraki kitaplarında ise her sayfa bir teorem ifade eder ve onu ispatlar. Bu kitap ikisi arasındaki basamaktır. Size bir ispatı okumayı, her adımı kontrol etmeyi ve başka birinin kontrol edebileceği bir ispat yazmayı öğretir.

Kitabın ilk kesimi, bir ispatın sözcüklerini kesinleştirir. “İse”, “ve”, “veya”, “değil”, “her” ve “vardır” sözcüklerinin her biri tek bir sabit anlam alır ve siz bir önermeyi değillemeyi ve karşıt tersini bulmayı öğrenirsiniz. Sonra ispatın yaygın biçimleri gelir: doğrudan ispat, karşıt tersle ispat, çelişkiyle ispat, durumlara ayırarak ispat ve bir iddianın yanlış olduğunu gösteren karşı örnek. İkinci kesim, sonraki her kitabın kullandığı nesneleri verir: kümeler, fonksiyonlar, bağıntılar, denklik sınıfları ve sıralamalar. Üçüncü kesim, tam sayılar hakkında okuldan beri kullandığınız olguları ispatlar. 1'den büyük her tam sayının asal çarpanlara tek bir ayrılışı vardır, Öklid algoritması en büyük ortak böleni bulur ve denklikler RSA şifresinin çalışmasını sağlar. Son kesim, sonsuz kümelerin büyüklüklerini karşılaştırır ve tam sayıları ve rasyonel sayıları doğal sayılardan kurar. Sonra ispatların kendisine döner: nasıl okunacakları, nasıl yazılacakları ve Lean'de nasıl kontrol edilecekleri.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- bir önermenin doğruluk tablosunu yazmak, iki önermenin denk olup olmadığına karar vermek ve bir çıkarımın geçerli olup olmadığını test etmek;
- iç içe niceleyicili bir önermeyi değillemek ve niceleyicilerin sırasının neden önemli olduğunu açıklamak;
- doğrudan ispatı, karşıt tersle, çelişkiyle ya da durumlara ayırarak ispatı seçmek ve tam olarak yazmak;
- iki kümenin eşit olduğunu ispatlamak ve birleşimlerle, kesişimlerle, tümleyenlerle, kuvvet kümeleriyle ve çarpımlarla çalışmak;
- bir fonksiyonun birebir, örten ya da birebir örten olduğunu ispatlamak ve tersini, görüntüleri ve ters görüntüleri bulmak;
- bir bağıntının bir denklik bağıntısı ya da bir kısmi sıralama olduğunu ispatlamak ve denklik sınıflarıyla ve bölüm kümeleriyle çalışmak;
- bir önermeyi tümevarımla, güçlü tümevarımla ya da iyi sıralama ilkesiyle ispatlamak ve bir diziyi özyinelemeyle tanımlamak;
- Öklid algoritmasını ve onun genişletilmiş biçimini çalıştırmak, doğrusal denklikleri çözmek ve Çin kalan teoremini ve Fermat ile Euler teoremlerini kullanmak;
- bir kümenin sayılabilir ya da sayılamaz olduğunu ispatlamak ve Cantor teoremini ve Schröder-Bernstein teoremini ispatlamak;
- tam sayıları ve rasyonel sayıları ikililerin bölüm kümeleri olarak kurmak ve rasyonel sayıların neden boşlukları olduğunu söylemek;
- bir ispattaki yaygın hataları bulmak ve kâğıt üzerindeki kısa bir ispatı bir Lean ispatına dönüştürmek.

## Bu kitap kimler için

Kitap, okul matematiğini bitirmiş, üniversitenin birinci yılındaki öğrenciler ve okulun sonundaki güçlü öğrenciler içindir. Matematik kullanan ve kitaplardaki ve makalelerdeki ispatları okumak isteyen programcılar, mühendisler ve bilim insanları için de yazılmıştır. Sonraki kitaplardan yedisi bu kitaptan başlar. F2 Mantık, F3 Kümeler Teorisi, T1 Temel Sayı Teorisi, N1 Analiz ve D1 Ayrık Matematik yalnızca bu kitabı gerektirir. F4 Biçimsel Matematik ve A3 Gruplar bu kitabı ve A1 Doğrusal Cebir'i gerektirir. Bu yedi kitabın hepsi yazılmıştır. Birçok öğrenci A1 Doğrusal Cebir'i bu kitapla aynı yıl okur. A1 ilk bölümünden başlayarak tam ispatlar yazar ve bu kitabın Bölüm 4, 5 ve 7'sini, tek türlü varlık üzerine Kısım 2.5'i ve çelişkiyle ispat üzerine Kısım 3.4'ü kullanır.

S24 Önkalkülüs ve onun aracılığıyla ondan önceki okul kitapları gerekir. Bu kitap onların bazılarını ötekilerden daha çok kullanır. S3, S4 ve S10'dan kalanlı bölmeyi, asal sayıları ve asal çarpanlara ayırmayı, en büyük ortak böleni ve kesirlerin kurallarını kullanır. S11 ve S15'ten cebirin kurallarını, harflerle yazılan çift ve tek sayıları ve birinci ve ikinci dereceden denklemleri kullanır. S12'den Pisagor teoremini ve karekökleri kullanır. S17'den fonksiyonları, grafiklerini, bileşkelerini ve terslerini, aralıkları ve mutlak değerleri kullanır. S20'den $\sum$ ile yazılan toplamları, S6 ve S20'den devirli ondalık gösterimleri kullanır. Önce @sec:f1-are-you-ready kısmındaki testi çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

Kitap analiz ve doğrusal cebir bilgisi gerektirmez. Birkaç örnek, gerçek sayıları ve sayı doğrusunun aralıklarını okulda kullanıldığı gibi kullanır. N1 Analiz, Kısım 11.5'in rasyonel sayılarda bulduğu boşluklardan başlar ve onları dolduran en küçük üst sınırları ekler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem; Bölüm 1'in dört kartı ve Bölüm 10'un oteli gibi.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve okul kitaplarının bölümleri.
4. Kısımlar. Her kısım, elle kontrol edebileceğiniz küçük sayılı bir örnekle başlar. Sonra tanımları, tam ispatlarıyla teoremleri ve çözümlü örnekleri verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Bir formülün doğruluk tablosu, Öklid algoritması, kare alıp çarpma ve Cantor eşlemesi gibi dokuz yöntem, numaralı adımlar olarak yazılmıştır. Bölüm 1'de ve Bölüm 7-11'de, bu yöntemlerin çoğu ve birkaç yöntem daha için Go dilinde programlar da vardır. Programlar, kitabın kaynağındaki `examples/F1` klasöründe, `github.com/tamnd/math3-handbook/examples` modülündedir. Paketler, bölümlerin onları ilk kullandığı sırayla `truthtable`, `recursion`, `euclid`, `base`, `sieve`, `modpow`, `crt`, `rsa`, `pairing`, `calkinwilf` ve `decimals`'dır. Her paketin, programları elle bulabileceğiniz cevaplara karşı kontrol eden testleri vardır. Programlar yalnızca Go'nun standart kütüphanesini kullanır, bu yüzden onları çalıştırmak için başka bir şeye ihtiyacınız yoktur.
6. Bölüm 1 ile 11 arasında, “Lean'de” adlı kutular. Kutu, bir teoremin Lean'deki adını ve Lean'in okuduğu biçimiyle ifadesini verir. Kısım 1.6, 2.6, 3.7, 5.7, 7.7, 10.9 ve 11.7 size bu ifadeleri ve kısa ispatları okumayı öğretir. Bölüm 12 parçaları bir araya getirir, böylece siz de bu tür ispatlar yazabilirsiniz.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte ve yazılımda nereye vardıkları ve başka kitaplar.
9. Bölümün sembollerinin bir tablosuyla birlikte bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve birçoğunun ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik kitaplardan alınmıştır. (Hesaplama) ile işaretli alıştırmalar, bölümün bir programını çalıştırmanızı, değiştirmenizi ve gördüğünüzü açıklamanızı ister. (Lean) ile işaretli alıştırmalar, ispatın yerinde `sorry` sözcüğü bulunan bir Lean ifadesi verir ve ispatı tamamlamanızı ister. Kitapta 212 alıştırma vardır ve her birinin, kendi bölümünün sonunda bir çözümü ya da ipucu bulunur.
11. “Konuşalım”: bir arkadaşla ya da bir grupla tartışılacak sorular, bölümü okumamış birine açıklanacak bir fikir ve başkalarına gösterilecek küçük bir proje.

## Nasıl okunmalı

Okumaya devam etmeden önce problemi deneyin. Bölüm 1'in dört kartı ve Bölüm 10'un oteli denenmek için oradadır ve kendi tahmininiz olduğunda bölüm daha anlamlı olur. Tahmini yazın ve bölüm cevabı verdiğinde kontrol edin.

Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce üstünü kapatın ve birkaç dakika fikri kendiniz bulmaya çalışın. Önermenin ne söylediğini, hangi ispat biçiminin ona uyduğunu ve neleri varsayabileceğinizi sorun. İspatı okurken her adımı kontrol edin ve küçük sayılı bir örnek üzerinde test edin. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın. Kısım 12.1 bu yöntemi kesinleştirir, ama onu ilk sayfadan başlayarak kullanabilirsiniz. İspatı yeniden yazamıyorsanız anlamadığınız adımı bulmuşsunuz demektir. Bu kitaptaki ispatların çoğu, fikri gördüğünüzde kısadır. Birkaçı daha uzundur; Kısım 9.3'teki aritmetiğin temel teoreminin ispatı ve Kısım 10.7'deki Schröder-Bernstein teoreminin ispatı bunlardandır. İlk okumada böyle bir ispatın planını izleyin ve ayrıntılarına sonra dönün.

Kendi ispatlarınızı tam cümlelerle yazın. Bir ispat, bir okur için yazılmış bir metindir; bir sembol listesi henüz bir ispat değildir. Neyi varsaydığınızı söyleyin, neyi göstermek istediğinizi söyleyin ve her adımın gerekçesini verin. Sonra ispatınızı bir yabancının okuyacağı gibi okuyun. Kısım 12.3 beş yaygın hatayı listeler: önermenin yerine karşıtı, eksik bir durum, yanlış sıradaki niceleyiciler, sıfıra bölme ve döngüsel akıl yürütme. Bölüm 3'ten başlayarak bunları kendi ispatlarınızda aramayı öğrenin.

Bölüm 1 ve 7-11'in Go programlarını önce kitabın örnekleri, sonra kendi örnekleriniz üzerinde çalıştırın. Bir program bir iddiayı bir milyon durumda test edebilir ve Kısım 3.6 bunun neden hâlâ bir ispat olmadığını gösterir. Ama bir karşı örnek varsa program onu hızlı bulur ve size bir ispatı üzerinde test edebileceğiniz sayılar verir.

Lean'i ikinci bir okur olarak kullanın. Lean bir ispatı ancak her adımı doğruysa kabul eder ve her noktada hangi hedefin kaldığını gösterir. Hiçbir şey kurmanız gerekmez: Kısım 1.6, live.lean-lang.org adresindeki web düzenleyicisini kullanır. Lean bir adımı reddederse nedenini bulun; bu neden çoğu zaman kâğıt üzerindeki ispatta da bir boşluk gösterir. Lean, bir önermenin sizin demek istediğinizi söylediğini kontrol etmez; bu yüzden Kısım 12.6 size önermeyi özenle okumayı öğretir.

İspatları başkalarıyla çalışmak iyidir. Bir ispatı bir arkadaşınıza açıklayın, atladığınız adımı bulursunuz. Bir arkadaşınızdan ispatınızı okumasını isteyin, nerede açık olmadığını bulursunuz. Her bölümün sonundaki “Konuşalım” soruları bunun için yazılmıştır.

## Gösterim

Kitap, Lean'in yaptığı gibi, 0 dâhil olmak üzere $0, 1, 2, \dots$ doğal sayıları için $\mathbb{N}$ yazar. $\mathbb{Z}$, $\mathbb{Q}$ ve $\mathbb{R}$ tam sayılar, rasyonel sayılar ve gerçek sayılardır; $\mathbb{Z}^*$ ise 0 çıkarılmış $\mathbb{Z}$'dir. $\Rightarrow$ ve $\Leftrightarrow$ okları “ise” ve “ancak ve ancak” anlamına gelir. F2 Mantık, formüllerinde “ise” için $\to$ yazar ve bunu belirtir.

Bazı sembollerin iki kullanımı vardır. $\equiv$ işareti Bölüm 1'de mantıksal denklik, Bölüm 6'dan itibaren $n$ modülünde denklik anlamına gelir. $\preceq$ işareti Bölüm 6'da bir kısmi sıralamadır, Bölüm 10'da ise kümeler için “en çok onun kadar büyük” demektir. $f^{-1}(T)$, bir $T$ kümesinin ters görüntüsüdür ve her fonksiyon için vardır. $f^{-1}$ ise tek başına ters fonksiyondur ve yalnızca birebir örten bir fonksiyon için vardır.

$g \circ f$ bileşkesi önce $f$'yi, sonra $g$'yi uygular. $P(A)$, $A$'nın kuvvet kümesi, $A^c$, $A$'nın tümleyenidir; $A \subsetneq B$ ise $A$'nın $B$'nin bir alt kümesi olduğunu ve ona eşit olmadığını söyler. Her bölümün özeti sembollerini, her birinin başladığı kısımla birlikte listeler.

“Kısım 9.3” gibi bir gönderme bu kitabın bir kısmını, “S10, Kısım 8.4” ise S10'un bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1 ile 3 arası, mantık ve ispattır: önermeler ve bağlaçlar, niceleyiciler ve ispat biçimleri. Kesim II, Bölüm 4 ile 6 arası, denklik bağıntıları, bölüm kümeleri ve sıralamalarla birlikte kümeleri, fonksiyonları ve bağıntıları verir. Kesim III, Bölüm 7 ile 9 arası, sayılar üzerinedir: tümevarım ve özyineleme, bölme ve en büyük ortak bölenle birlikte tam sayılar ve denklikler ve RSA ile birlikte asal sayılar. Kesim IV, Bölüm 10 ile 12 arası, dönüm noktasıyla birlikte kardinaliteyi verir, tam sayıları ve rasyonel sayıları doğal sayılardan kurar ve Lean ile birlikte ispat okumayla ve yazmayla biter.

Kesim IV kendinden önceki bütün kesimleri kullanır. Bölüm 10, Bölüm 5'in fonksiyonlarını ve Bölüm 7'nin tümevarımını, Kısım 10.4 ise Kısım 9.2 ve 9.3'ün asal sayılarını kullanır. Bölüm 11, Bölüm 6'nın bölüm kümelerini, Bölüm 7'nin tümevarımını, Bölüm 8'in en büyük ortak bölenini ve Kısım 10.2'nin güvercin yuvası ilkesini kullanır. Bölüm 12, Bölüm 1 ile 3 arasını ve 7'yi kullanır; örnekleri Bölüm 4, 5, 8 ve 11'den gelir.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür. Burada adı geçen bütün kitaplar yazılmıştır.

- Her okur için çekirdek: Bölüm 1 ile 7 arası ve 10. Kısım 10.4, bir ispatta Kısım 9.2 ve 9.3'ün asal sayılarını kullanır; bunları ispatsız kabul edebilirsiniz.
- Bir dönemlik ders: Bölüm 1 ile 10 arası; zaman kalırsa ispat okuma ve yazma üzerine Bölüm 12 de.
- N1 Analiz'e giden yol: Bölüm 1 ile 8 arası, 10 ve 11. N1'in Bölüm 1'i, Kısım 6.7'nin en küçük üst sınırlarını, Bölüm 10'un sayılabilir kümelerini ve Kısım 11.5'in rasyonel sayılardaki boşluklarını kullanır.
- D1 Ayrık Matematik'e giden yol: Bölüm 1 ile 10 arası. D1, Bölüm 5'in fonksiyonlarıyla, Bölüm 7'nin tümevarımı ve binom teoremiyle ve Kısım 10.2'nin güvercin yuvası ilkesiyle sayar. Bölüm 9'un asal sayılarını ve Euler fonksiyonunu içerme ve dışlama için kullanır.
- T1 Temel Sayı Teorisi ve A3 Gruplar'a giden yol: Bölüm 1 ile 9 arası, T1 için güvercin yuvası ilkesi üzerine Kısım 10.1 ve 10.2 ile birlikte. A3 bu kitabın tamamını ister ve en çok Bölüm 5 ile 9 arasını kullanır. A1 Doğrusal Cebir'i de gerektirir.
- F2 Mantık ve F3 Kümeler Teorisi'ne giden yol: on iki bölümün hepsi. F2 en çok Bölüm 1, 2, 7, 10 ve 11'i kullanır. F3 en çok Bölüm 4 ile 7 arasını, 10 ve 11'i kullanır; Lean kısımları ise Bölüm 12'yi kullanır.
- F4 Biçimsel Matematik'e giden yol: on iki bölümün hepsi, en çok da Bölüm 12. F4, A1 Doğrusal Cebir'i de gerektirir.
