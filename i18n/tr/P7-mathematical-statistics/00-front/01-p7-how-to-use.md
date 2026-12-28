---
title: Bu kitap nasıl kullanılır
source: content/P7-mathematical-statistics/00-front/01-p7-how-to-use.md
source_hash: "d89697e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir terazinin, kimsenin bilmediği küçük bir $\theta$ hatası var. Teraziyi boş bırakıp 100 kez okuyorsunuz. Okumalar bağımsızdır ve her biri, ortalaması $\theta$ ve varyansı 1 olan normal dağılımdandır. $\theta$'nın doğal kestirimi $n = 100$ okumanın ortalamasıdır ve bunun hata kareler ortalaması her $\theta$ için $\frac1n$'dir. Joseph Hodges bu kestirimi biraz değiştirdi. Ortalamanın büyüklüğü, burada $0.316$ olan $n^{-1/4}$'ten küçükse $\theta$'nın 0 olduğunu söyler. Değilse ortalamayı olduğu gibi bırakır.

Bu, bedelsiz bir kazanç gibi görünür. Terazi doğruysa yeni kestirim bunu neredeyse her zaman söyler ve hata kareler ortalaması $\frac1n$'nin yalnızca $\%2$'sidir. $\theta$ başka bir sabit sayı ve $n$ büyükse kural ortalamayı neredeyse hiç değiştirmez, dolayısıyla hiçbir şey kaybedilmez. Limitte yeni kestirim hiçbir yerde ortalamadan daha kötü değildir ve bir noktada çok daha iyidir. Ama $\theta$, $0.3$ olsun. O zaman 100 okuma için hata kareler ortalaması, ortalamanınkinin $5.6$ katıdır. 10 000 okuma için en kötü çarpan 69, bir milyon okuma için 858'dir. $n$ büyüdükçe kötü yer 0'a doğru gider, bu yüzden sabit tek bir $\theta$'daki limit onu hiçbir zaman görmez.

Ortalamanın yeniden en iyi olması için bir teorem ne söylemelidir? Bir noktanın yakınındaki, uzaklıkları $\frac{1}{\sqrt n}$ mertebesinde olan bütün parametrelere birlikte bakmalıdır. İki teorem bunu yapar ve kitabın dönüm noktası bunlardır. Hájek ve Le Cam'ın evrişim teoremi, parametre böyle küçük bir adım attığında limit dağılımı değişmeyen kestiriciler üzerinedir. Bunların her birinin limit dağılımı, bağımsız bir hata eklenmiş en iyi normal dağılımdır. Yerel asimptotik minimaks teoremi bütün kestiriciler üzerinedir. Limitte hiçbirinin bir noktanın yakınındaki en kötü riski, en iyi normal dağılımınkinden küçük değildir. İki teorem de sonlu sayıda parametresi ve tersinir bir bilgi matrisi olan her pürüzsüz model için geçerlidir. Bölüm 5'in koşulları altında, tutarlı bir en çok olabilirlik kestiricisinin limit dağılımı en iyisidir. Teoremin her sınırlı ve sürekli kaybı için ikinci sınıra da ulaşır.

Matematiksel istatistik, verinin ne kadar şey söyleyebildiğini ve hangi yöntemin bunun hepsini aldığını sorar. Yöntemler P2'dedir. Bu kitap bunların hangilerinin, hangi anlamda en iyi olduğunu ve hiçbir yöntemin ne yapamayacağını sorar. @fig:p7-chapter-graph yolu gösterir.

::: figure fig:p7-chapter-graph {fig=p7-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, dört kesimin çerçeveleri içinde. Boyalı Bölüm 10 ve 12 dönüm noktasına götürür. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birincisini kullandığını söyler. Bir bölüm, bir ok yoluyla kendisine ulaşılan bölümleri de kullanabilir. Yalnızca, başka hiçbir ok yolunun vermediği oklar çizilmiştir. Sık sık önceki bölümün yalnızca birkaç kısmı gerekir. Örneğin dönüm noktasına giden en kısa yolda 18 kısım vardır ve bunların yalnızca biri Bölüm 3'te, biri Bölüm 4'tedir.
:::

## Neden okumalı

İstatistiğin bir yöntemini, onun neden işe yaradığını hiç görmeyen birçok kişi kullanır. Bu kitabın bir teoremi, yöntemin ne zaman işe yaradığını ve neye mal olduğunu söyler. Bu teoremlerin bazıları şaşırtıcıdır. Birbiriyle ilgisiz üç ortalamayı küçük bir toplam hatayla kestirmek için üç örneklem ortalamasını kullanmamalısınız. Bir test, bir taraftaki alternatiflerin her biri için en iyisi olabilir, ama iki taraf için birden en iyi olan bir test yoktur. Bağımsız veriler üzerinde 10 000 hipotezi test ettiğinizi varsayın. Bir keşif listesini, yanlış olanların ortalama payı en çok $\%5$ olacak biçimde seçebilirsiniz. Bunun için kaç hipotezin doğru olduğunu bilmeniz gerekmez.

Bir alt sınır emekten de tasarruf ettirir. Bir kez türevlenebilen bir eğrinin hiçbir kestiriminin hatasının $n^{-1/3}$'ten daha küçük bir mertebede olmadığını biliyorsanız öyle bir kestirim aramayı bırakırsınız. O zaman eğri hakkında başka hangi bilginin işe yarayacağını sorarsınız.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- verinin bir özetinin hiçbir şey kaybettirmediğini ispatlamak ve böyle en kısa özeti bulmak;
- karar kurallarını riskleriyle karşılaştırmak ve bir kuralın minimaks ya da kabul edilebilir olduğunu ispatlamak;
- örneklem ortalamasının üç boyutta kabul edilebilir olmadığını ispatlamak;
- en iyi yansız kestiriciyi bulmak ve bilinmeyen ikinci bir parametrenin ne kadar bilgiye mal olduğunu hesaplamak;
- başka bilinmeyen parametreleri de olan bir üstel ailede en iyi yansız testi kurmak;
- bir denklemle tanımlanan bir kestiricinin, model yanlış olduğunda da, tutarlı ve asimptotik normal olduğunu ispatlamak;
- limit dağılımlarını delta yöntemiyle, izdüşümlerle ve olabilirlik oranıyla türetmek ve bootstrap'ın ne zaman işe yaradığını söylemek;
- bir fonksiyon sınıfı üzerinde düzgün olarak geçerli bir merkezî limit teoremi ispatlamak ve Kolmogorov-Smirnov istatistiğinin dağılımını ondan türetmek;
- bir eğri kestiriminin hızını ispatlamak ve hiçbir yöntemin hızının daha iyi olmadığını ispatlamak;
- birçok test arasında yanlış keşiflerin payını denetlemek;
- bir limit dağılımını bir parametreden yakınındaki bir parametreye taşımak ve bir sonsal dağılımın normal bir dağılıma yakın olduğunu ispatlamak;
- evrişim teoremini ve yerel asimptotik minimaks teoremini ispatlamak ve en çok olabilirlik kestiricisinin hangi anlamda en iyi olduğunu söylemek.

## Bu kitap kimler için

Kitap, P2 İstatistik, P3 Olasılık Teorisi ve P8 Yüksek Boyutlu Olasılık'ı bitirmiş, yüksek lisansın birinci yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de yazılmıştır. Sonraki dört cilt onu doğrudan kullanır. Bunlar, çok parametreli modeller üzerine P15, nedenler ve sonuçlar üzerine P16, fonksiyonlar için önseller üzerine P17 ve hiçbir model varsaymayan yöntemler üzerine P18'dir.

Stokastik süreçlere, bilgi teorisine ya da dışbükey kümeler üzerine tek bir teoremin ötesinde fonksiyonel analize ihtiyacınız yok. Önceki kitapların şu parçalarına ihtiyacınız var.

- P2'den: örnekleme dağılımları, kestiriciler, olabilirlik ve testler üzerine Bölüm 2, 3, 4 ve 6. Ayrıca ortanca, ampirik dağılım fonksiyonu ve çekirdek kestirimleri üzerine Kısım 1.2, 1.5 ve 1.6 ve aynı anda birkaç aralık üzerine Kısım 5.8. Sonra Bayes üzerine Kısım 7.1-7.5 ve 7.9 ve normal veri gerektirmeyen testler üzerine Kısım 8.3, 8.4, 8.7 ve 8.8. Sonra bootstrap ve jackknife üzerine Kısım 9.5 ve 9.7, şapka değerleri üzerine Kısım 10.6 ve kareler ortalamaları üzerine Kısım 11.3. Son olarak normal doğrusal model üzerine Kısım 12.1, 12.3 ve 12.5-12.9.
- P3'ten: zayıf yakınsaklık üzerine Bölüm 5 ve koşullu beklenen değerler ile koşullu dağılımlar üzerine Kısım 9.2-9.7. En çok bu ikisi kullanılır. Ayrıca rastgele değişkenlerin varlığı üzerine Kısım 1.6 ve 3.2, ortalamaların limitleri üzerine Kısım 2.4 ve 2.5 ve olasılığın değiştirilmesi üzerine Kısım 2.7. Sonra güçlü yasa üzerine Kısım 4.5, karakteristik fonksiyonlar üzerine Kısım 6.2, 6.5, 6.6 ve 6.8 ve merkezî limit teoremleri üzerine Kısım 7.3 ve 7.5. Son olarak eğme ve göreli entropi üzerine Kısım 8.4 ve 8.6, isteğe bağlı durdurma üzerine Kısım 10.5 ve normal dağılımın kuyruğu için Kısım 13.3.
- P8'den: göreli entropi üzerine Kısım 5.4. Ayrıca örtme sayıları, simetrileştirme, VC sınıfları ve zincirleme üzerine Kısım 6.2, 9.2-9.7, 10.2, 10.3 ve 10.5. Kısım 5.4 dışında bunları yalnızca Bölüm 7 kullanır.
- P1'den: olayların birleşimleri üzerine Kısım 1.4, Borel ve Cantelli lemması üzerine Kısım 2.5, kovaryans üzerine Kısım 7.5 ve Hoeffding eşitsizliği üzerine Kısım 10.3.
- N6'dan: limitler ve ölçülerin çarpımları üzerine Bölüm 6 ve 7, $L_p$ uzayları üzerine Kısım 8.2, 8.4, 8.5 ve 8.7 ve yoğunluklar üzerine Kısım 9.5. Kısım 3.8 ve 10.6 bir ya da iki kez kullanılır.
- N2'den: kompakt kümeler üzerine Kısım 2.3, Taylor formülü üzerine Kısım 6.4 ve ters ve kapalı fonksiyonlar üzerine Kısım 8.3 ve 8.5.
- A1'den: izdüşümler üzerine Kısım 10.4, simetrik ve pozitif tanımlı matrisler üzerine Kısım 12.2 ve 12.4 ve kovaryans matrisleri üzerine Kısım 14.2.
- N1, N3, N7 ve D1'den: N1'in ara değerler ve kuvvet serileri üzerine 6.1 ve 15.3 numaralı kısımları ve N3'ün Banach sabit nokta teoremi üzerine 8.1 numaralı kısmı. Ayrıca N7'nin dışbükey kümeler üzerine 4.6 numaralı kısmı ve D1'in binom katsayılarının toplamları ve yollar üzerine 3.2 ve 3.5 numaralı kısımları. Her biri bir ya da iki kez kullanılır.

Bu kitabın ön koşullarının ön koşulları arasında A2, F1, F3 ve G1 ile okul ciltleri de vardır. Önce @sec:p7-are-you-ready içindeki testi çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmı belirtir, dolayısıyla yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve bölümün cevapladığı, veriler üzerine ya da bir para, bir tablo veya küçük bir programla yapabileceğiniz bir deney üzerine bir soru.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Bunlarda tanımlar, tam ispatlı teoremler ve sayılarla çözülmüş örnekler vardır. Uzun bir ispat, kelimelerle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarıyla birlikte algoritmalar verir. Örnekler, iki satırlı bir tablo için kesin test, Benjamini-Hochberg yöntemi ve Hodges'ın kestiriminin kesin riskidir. Programlar kitabın kaynağındaki `examples/P7` klasöründedir ve sayılarını kontrol eden testleri vardır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de koşullu dağılımlar, sonsal dağılım, Bayes riski ve minimaks risk, merkezî limit teoremi ve göreli entropi vardır. Onda yeterli istatistikleri, testleri, Fisher bilgisini ve bitişikliği bulamadık. Demek ki bu kitabın teoremlerinin çoğu Mathlib'de hâlâ bir ispat bekliyor. Her bölümde Lean'de bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular ve cevapları bölümün sonunda.
8. Notlar: fikirlerin tarihçesi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, birçoğu özgün makalelerdendir. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları uzundur ve bu kitabın hiçbir ispatı onlara ihtiyaç duymaz. Bunlardan ikisi, simetrili testler üzerine Hunt ve Stein teoremi ve eğri kestirimleri için Pinsker sabitidir. Metin her seferinde teoremin yalnızca ifade edildiğini söyler ve bir kaynak belirtir.

Bu kitapta bir limit teoremi koşullarını her seferinde belirtir. Üç koşul takımı yeniden karşınıza çıkar ve bunların adları vardır. Bunlar Kısım 3.4'ün bilgi koşulları, Kısım 5.4'ün klasik koşulları ve Kısım 10.5'in karesel ortalamada türev koşuludur. Dönüm noktasının iki teoremi yalnızca sonuncusunu gerektirir. Metin bir sorunun açık olduğunu söylediğinde bir tarih verir.

Bölüm 1, 2 ve 7'nin son kısmı, bölümün başka bir ciltle nerede buluştuğunu gösterir. Bu kitabın sonraki hiçbir kısmı böyle bir kısmı kullanmaz.

## Nasıl okunur

İstatistikteki hataların çoğu, neyin rastgele olduğunu söylemeyen bir cümleden gelir. Her ifade için üç soru sorun.

1. Rastgele olan nedir ve sabit tutulan nedir? Bir güven aralığında uçlar rastgele, parametre sabittir. Bir sonsal dağılımda parametre rastgele, veri sabittir.
2. İfade her parametre için mi, yoksa birçok parametre üzerinde düzgün olarak mı geçerlidir? Hodges'ın kestirimi her sabit $\theta$ için iyi, düzgün anlamda kötüdür.
3. Hangi indis sonsuza gider ve limit, elinizdeki $n$ için ne kadar iyidir? Bu kitabın limit dağılımı şekilleri, sonlu bir örneklem için kesin dağılımı limitin yanında gösterir.

Bazı nesneler birçok bölümde yeniden karşınıza çıkar. Her yeni tanımı onlar üzerinde deneyin.

- $n$ kez atılan, tura olasılığı bilinmeyen bir para.
- Ortalaması bilinmeyen bir normal dağılımdan bir örneklem. Kesim IV'te her pürüzsüz model limitte buna benzer.
- $(0, \theta)$ üzerindeki düzgün dağılımdan bir örneklem. Yoğunluğunun, $\theta$ ile yer değiştiren bir sıçraması vardır, bu yüzden bilinen $\frac{1}{\sqrt n}$ hızı ve birçok teorem geçerli olmaz.
- Bir üstel aile. Orada neredeyse her şey hesaplanabilir.
- Kısım 1.1'in on sayımı. Bir toplamın neyi koruduğunu ve neyi unuttuğunu gösterirler.

## Gösterim

Veri $X$'tir, büyüklüğü $n$ olan bir örneklem için ise $X_1, \ldots, X_n$'dir. Bir model, $\theta$ bir $\Theta$ kümesinde olmak üzere bir $P_\theta$ dağılımları ailesidir ve $\Theta$, $\mathbb{R}^k$'nin içindeyse boyutu $k$'dir. $P_\theta$'nın yoğunluğu $p_\theta$'dır ve $P_\theta$ altında bir ortalama $E_\theta$'dır. Büyüklüğü $n$ olan bir örneklemin dağılımı $P_\theta^n$'dir. $\hat\theta$'daki gibi bir şapka bir kestiriciyi gösterir. Bütün logaritmalar doğaldır. Bir vektör bir sütundur.

$s_\theta$ skoru, $\ln p_\theta$'nın $\theta$'ya göre gradyanıdır ve $I(\theta)$ ya da $I_\theta$, tek bir gözlemin Fisher bilgisidir. $I$ harfi kullanıldığından, $k$ satırlı birim matris $\mathbf{1}_k$'dir. $\phi$ harfi bir testi, yani değerleri $[0, 1]$'de olan bir fonksiyonu gösterir. Standart normal dağılımın yoğunluğu $\varphi_0$, dağılım fonksiyonu $\Phi$'dir. Kayıp $L(\theta, a)$, risk $R(\theta, \delta)$ ve $\pi$ önseli için Bayes riski $r(\pi, \delta)$'dır.

Bir $f$ fonksiyonunun örneklem üzerindeki ortalaması $P_n f$'dir ve $G_n f = \sqrt{n}\,(P_n f - P f)$'dir. $\Rightarrow$ oku, P3'teki gibi, dağılımda yakınsaklıktır. $o_P(1)$ sembolü olasılıkta 0'a giden bir terimi, $O_P(1)$ ise olasılıkta sınırlı bir terimi gösterir. $d_{TV}$ toplam varyasyon uzaklığı, bir olayın olasılıkları arasındaki en büyük farktır, dolayısıyla en çok 1'dir.

Bölüm 10-12'de $h$ harfi, $\theta = \theta_0 + \frac{h}{\sqrt n}$ ile yerel parametredir. Bölüm 8'de bir çekirdeğin bant genişliğidir. Bölüm 9'da $m$ harfi testleri sayar ve Kısım 5.2'de bir $m_\theta$ fonksiyonu bir kestirici tanımlar. “P3, Kısım 9.6” gibi bir gönderme P3'ün bir kısmını gösterir.

## Dört kesim

Bölüm 1-4'ten oluşan Kesim I kesin teoridir. Teoremleri her örneklem büyüklüğü için geçerlidir. Bölüm 1, verinin hangi özetinin, verinin parametre hakkında söylediği her şeyi koruduğunu sorar. Bölüm 2 bir kestirimi bedeli olan bir karara dönüştürür ve üç boyutta, örneklem ortalamasından daha kısa bir vektörün daha iyi olduğunu ispatlar. Bölüm 3 en iyi yansız kestiricileri bulur ve her kestiricinin hatası için alt sınırlar ispatlar. Bölüm 4 aynısını testler için yapar ve son teoremleri, iki dağılımın ne kadar iyi ayırt edilebileceğini ölçer.

Bölüm 5-7'den oluşan Kesim II büyük örneklemler üzerinedir. Bölüm 5, bir denklemle ya da bir maksimumla tanımlanan bir kestiriciyi inceler. Bölüm 6 limit dağılımlarını pürüzsüz fonksiyonlardan geçirir ve Wilks teoremini birkaç parametre için ispatlar. Bölüm 7 merkezî limit teoremini bütün bir fonksiyon sınıfı için birden ispatlar.

Bölüm 8 ve 9'dan oluşan Kesim III hızlar ve çok sayıda test üzerinedir. Bölüm 8 bir sayı yerine bir eğriyi kestirir ve hiçbir yöntemin hızının daha iyi olmadığını ispatlar. Bölüm 9 binlerce hipotezi birlikte test eder ve keşif listesindeki hataların payını denetler.

Bölüm 10-12'den oluşan Kesim IV, bir modele genişliği $\frac{1}{\sqrt n}$ olan bir mercekten bakar. Bölüm 10'da her pürüzsüz model, ortalaması bilinmeyen normal bir modele dönüşür. Bölüm 11'de sonsal dağılım normale dönüşür ve gerçek değerin yakınında pozitif, sürekli bir yoğunluğu olan her önsel için limit aynıdır. Bölüm 12 dönüm noktasının iki teoremini ispatlar ve Hodges'ın kestiriminin hikâyesini bitirir.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının tanımlarının ve ispatlarının kullandığı bütün kısımları içerir ve @fig:p7-chapter-graph resminin programı bunu kısım kısım kontrol eder. Bazı kısımlar yolun dışından bir sonucu da ifade eder ya da karşılaştırmak için birini anar. Orada ifade yeterlidir.

- Dönüm noktası: Kısım 1.2, 1.3, 1.5, 2.2, 2.3, 3.4, 4.9, 10.2-10.6 ve 12.1-12.6.
- Kesin testler: Kısım 1.2-1.8, 4.2-4.6 ve 4.8.
- Kesin kestirimler: Kısım 1.2-1.6, 2.2-2.4, 2.6 ve 3.2-3.9.
- Büyük örneklemler: Kısım 1.2, 1.3, 1.5, 2.2, 3.4, 5.2-5.11, 6.2, 6.3 ve 6.6-6.11.
- Ampirik süreçler: Kısım 5.2, 5.3 ve 7.2-7.9.
- Eğriler için hızlar: Kısım 1.2, 1.3, 2.2-2.4, 4.9 ve 8.2-8.10.
- Çok sayıda test: Kısım 4.2 ve 9.2-9.10.
- Sonsal dağılımlar: Kısım 1.2, 1.3, 1.5, 2.2, 2.3, 3.4, 4.9, 5.2-5.4 ve 10.2-10.6. Sonra Kısım 11.2-11.5, 11.7 ve 11.8'i okuyun.
- P15 Yüksek Boyutlu İstatistik'e giden yol: Kısım 1.2, 1.3, 1.5, 2.2-2.4, 2.6, 3.4 ve 4.9. Sonra Kısım 5.2-5.7, 5.10, 7.2-7.4, 7.7, 7.8 ve 8.2-8.10'u okuyun.
- P16 Nedensel Çıkarım'a giden yol: Kısım 1.2, 1.3, 1.5, 2.2, 2.3, 3.4, 3.5, 4.9, 5.2-5.6 ve 6.2. Sonra Kısım 10.2-10.6, 11.2-11.5, 12.1-12.7 ve 12.10'u okuyun.
- P17 Bayesçi Parametrik Olmayan Yöntemler'e giden yol: Kısım 1.2, 1.3, 1.5, 2.2-2.4, 3.4, 4.9 ve 5.2-5.5. Sonra Kısım 8.2-8.8, 10.2-10.6 ve 11.2-11.8'i okuyun.
- P18 Dağılımdan Bağımsız Çıkarım'a giden yol: Kısım 1.2-1.6, 1.8, 4.2-4.5, 4.8 ve 9.2-9.6.
- Bir dönemlik bir ders: Kısım 1.2-1.6, 2.2-2.4, 2.6, 3.2, 3.4 ve 3.5. Sonra Kısım 4.2-4.4, 4.9 ve 5.2-5.5'i okuyun. Son parça Kısım 6.2, 6.3, 6.6, 10.2-10.6 ve 12.1-12.6'dır.
