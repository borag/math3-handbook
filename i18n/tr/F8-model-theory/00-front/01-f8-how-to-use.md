---
title: "Bu kitap nasıl kullanılır"
source: content/F8-model-theory/00-front/01-f8-how-to-use.md
source_hash: "7c80744a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}$ üzerinde sıfırdan farklı bir vektör uzayının aksiyomlarını yazın. İzomorf olanları bir sayarsak bu türden kaç sayılabilir uzay vardır? Bir uzayı boyutu belirler ve boyut 1, 2, 3 ve böyle devam eden bir sayı ya da sayılabilir sonsuz olabilir. Demek ki sonsuz sayıda uzay vardır. Şimdi $\mathbb{R}$ kadar elemanı olan uzayları sorun. Böyle bir uzayın bir tabanının da $\mathbb{R}$ kadar elemanı vardır, dolayısıyla böyle tam olarak bir uzay vardır.

Aynı iki soruyu uç noktasız yoğun doğrusal sıralamalar için sorun. Cevaplar yer değiştirir. Cantor, $(\mathbb{Q}, <)$'nun tek sayılabilir böyle sıralama olduğunu ispatladı. $\mathbb{R}$ kadar elemanı olan sıralamalar arasında ise izomorf olmayan sonsuz sayıda sıralama vardır. Hiçbir yapısı olmayan bir küme için iki cevap da 1'dir. Bu örneklerde cevap bütün sayılamaz büyüklükler için aynıdır: böyle her büyüklükte bir model ya da her birinde çok sayıda model. 1954'te Łoś bunun her zaman böyle olup olmadığını sordu. Bir aksiyomlar listesinin, bir sayılamaz büyüklükte bir modeli, bir sonrakinde iki modeli olabilir mi?

Morley 1965'te, dil sayılabilirse ve aksiyomlar her cümleyi karara bağlıyorsa bunun olamayacağını ispatladı. Soruda hiçbir şey bir boyutun adını anmaz. Yine de ispat, sayılamaz bir büyüklükte bir modeli olan her teorinin bir boyut gizlediğini gösterir. Modellerinin her birinde bir doğru gibi davranan bir küme vardır. Doğrunun noktaları bağımsız olabilir ve bir taban bir vektör uzayını nasıl belirliyorsa doğrunun bir tabanı da modeli öyle belirler. Bu teorem kitabın kilometre taşıdır. @fig:f8-chapter-graph on üç bölümü ve ona giden yolu gösterir.

::: figure fig:f8-chapter-graph {fig=f8-front-chapter-graph width=0.95}
Bu kitabın on üç bölümü, kısa başlıklarıyla, beş kesim için çizilen çerçevelerin içinde. Boyalı Bölüm 11 kilometre taşını içerir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine oklardan oluşan bir yolun geldiği bölümleri de kullanabilir. Yalnızca oklardan oluşan başka hiçbir yolun vermediği oklar çizilmiştir. Bir bölüm sık sık önceki bir bölümün yalnızca birkaç kısmına ihtiyaç duyar ve aşağıdaki okuma yolları bunu hesaba katar.
:::

## Neden okumalı

Bir mantık dersi bir formüle bakar ve onun doğru olup olmadığını ya da bir ispatının olup olmadığını sorar. Bu kitap bir teorinin bütün modellerine aynı anda bakar. Bunların hangi elemanları olabileceğini, bir formülün onlardan hangi kümeleri kesebileceğini ve kaç model olduğunu sorar. Bu sorular mantığa aittir, ama cevapları sık sık cebirin, geometrinin ve kombinatoriğin teoremleridir.

İşte üç örnek. Toplama ve çarpma hakkında bir cümle alın. $\mathbb{C}$ içinde doğruysa, sonlu sayıda $p$ asalı dışında bütün $p$ asalları için, karakteristiği $p$ olan her cebirsel kapalı cisimde doğrudur. Bölüm 5 bunu ispatlar ve $\mathbb{C}^n$'nin dönüşümleri üzerine bir teoremi ispatlamak için sonlu cisimleri kullanır. Gerçek katsayılı, çok değişkenli ve hiçbir yerde negatif olmayan bir polinom, polinom oranlarının karelerinin bir toplamıdır. Bu, Hilbert'in on yedinci problemiydi ve Bölüm 6'da modellerle yapılan kısa bir akıl yürütme onu çözer. Üçüncü örnek sonlu çizgeler hakkındadır. Köşeleri 1'den 50'ye kadar olan çizgelerin en az %99.8'inde herhangi iki köşenin ortak bir komşusu vardır. Bölüm 9, çizgeler hakkındaki birinci mertebeden her cümlenin büyük sonlu çizgelerin ya hemen hemen hepsinde doğru olduğunu ya da hemen hemen hiçbirinde doğru olmadığını ve hangisi olduğuna bir sonsuz çizgenin karar verdiğini ispatlar.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- kompaktlığı, sonlu parçalardan sonsuz bir nesneye geçmek ve istediğiniz bir elemanı olan bir model bulmak için kullanmak;
- bir teori için niceleyici elemeyi bir testle ispatlamak ve hangi kümelerin tanımlanabilir olduğunu ondan okumak;
- bir ifadeyi $\mathbb{C}$ ile büyük karakteristikli cisimler arasında ve $\mathbb{R}$ ile bütün gerçek kapalı cisimler arasında taşımak;
- gerçek sayılar hakkında ya da toplamayla birlikte tam sayılar hakkında bir cümlenin doğru olup olmadığına bir algoritmayla karar vermek;
- bir modelin sahip olabileceği elemanları tipleriyle betimlemek, tipleri büyük bir modelde gerçeklemek ve küçük bir modelde atlamak;
- standart örneklerde bir teorinin sayılabilir modellerini saymak ve sayının neden hiçbir zaman iki olmadığını açıklamak;
- sonsuz bir yapıyı sonlu parçalarından kurmak;
- tanımlanabilir bir kümenin Morley rankını hesaplamak ve her formülünün rankı olan sonsuz bir cismin cebirsel kapalı olduğunu ispatlamak;
- Morley teoremini bütün adımlarıyla ispatlamak;
- kararlı bir formülü tanımak ve bir model üzerinde bağımsızlığın ne demek olduğunu açıklamak;
- o-minimal bir yapıda tanımlanabilir bir kümeyi hücrelere ayırmak, boyutunu ve Euler karakteristiğini bulmak.

## Bu kitap kimin için

Kitap, lisansüstü programın ilk yılında olan ve F2 Mantık, F3 Kümeler Teorisi ve A5 Galois Teorisi ciltlerini bitirmiş öğrenciler içindir. Evde çalışan yetişkinler de onu kullanabilir, çünkü her alıştırmanın bir çözümü ya da bir ipucu vardır. Sonraki iki cilt bu kitaptan başlar: F18 O-Minimallik ve Diofant Geometrisi ve F19 Kararlılık ve Neokararlılık.

Önceki kitapların şu parçalarına ihtiyacınız vardır.

- F2'den: Bölüm 5'teki diller, yapılar ve doğruluk, Bölüm 8'deki kompaktlık, ultraçarpımlar ve elemanter alt yapılar. F2'nin 9 numaralı bölümünde tam teoriler, Vaught testi ve ilk niceleyici eleme vardır. Bu kitabın 7 ve 9 numaralı bölümleri F2'nin 2.3-2.5 numaralı kısımlarındaki Boole cebirlerini de kullanır. Bölüm 8, F2'nin 7 numaralı bölümündeki, tanıklardan bir model kurma yöntemini, Bölüm 10 da F2'nin 4.6 numaralı kısmındaki König lemmasını kullanır. Bu kitabın 4.6 numaralı kısmı F2'nin 10.6 numaralı kısmındaki Presburger aritmetiğini, 8.9 numaralı kısmı da F2'nin 10 ve 11 numaralı bölümlerindeki Peano aritmetiğini ve eksiklik teoremlerini gerektirir.
- F3'ten: Bölüm 6'daki kardinallerin toplamları, çarpımları ve kuvvetleri, Kısım 7.3'teki Zorn lemması. Kofinaliteler Kısım 8.1-8.3'te, ultrafiltreler Kısım 9.1-9.3'te, ordinaller üzerinde özyineleme Kısım 4.3'tedir.
- A5'ten: Bölüm 1'deki genişlemeler ve dereceler, Kısım 2.7'deki simetrik polinomlar, Bölüm 5'teki sonlu cisimler, Bölüm 11'deki cebirsel kapanışlar ve aşkınlık derecesi. Bölüm 6 ve 10, A5'in 4 ve 6 numaralı bölümlerindeki Galois teorisini de kullanır, Kısım 10.9 ise A5'in 8.4 numaralı kısmını kullanır.
- Bu üçünün gerektirdiği kitaplardan: N1'den sıralı cisimler, limitler ve ara değer teoremi, A2'den vektör uzaylarının tabanları, A4'ten polinom halkaları ve idealler. A3'ten Sylow teoremlerine ve sonlu üreteçli değişmeli gruplara ihtiyacınız vardır.

Topolojiye, olasılığa ya da cebirsel geometriye ihtiyacınız yoktur. Kitap tamlık teoremini, kompaktlığı ya da Łoś teoremini yeniden ispatlamaz. Bunların ne söylediğini hatırlatır ve F2'nin bunları ispatlayan kısmının adını verir. Önce @sec:f8-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir. Böylece yanlış bir cevap, başlamadan önce ne okumanız gerektiğini size söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Küçük ve somut bir soru: iki sıralama, bir çizge, bir polinom ya da bir tablo. Soru, onu cevaplayan teorem elde olduğunda geri gelir.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bu kitabın ve önceki kitapların, bölümde kullanılan bölümleri.
4. Kısımlar. Her yeni kavram hemen aynı birkaç örnekte gösterilir. Sonra tam ispatlarıyla teoremler ve başka örnekler gelir. Uzun bir ispat, sözle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Bölüm 4, 5, 6, 8, 9 ve 13'te Go dilinde programlar vardır. Bunlar cümlelere karar verir, kümelerin izdüşümünü alır, tipleri sayar, çizgeler kurar ve hücreleri sayar. Kitabın kaynağındaki `examples/F8` klasöründedirler ve sayılarını denetleyen testleri vardır.
6. Lean. Lean, bir ispatın her adımını denetleyen bir bilgisayar programıdır. Kütüphanesi Mathlib'de birinci mertebeden diller, ultraçarpımlar, kompaktlık ve Vaught testi vardır. 2026'nın sonunda onda Morley rankı ve bir çatallanma teorisi yoktu. Birçok bölümün notları, Mathlib'in o bölüme karşılık gelen parçalarının adını verir. Her bölümde en çok bir Lean alıştırması vardır ve onu atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular.
8. Notlar: fikirlerin tarihi, daha sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Tek yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmı birlikte gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bunların bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bunların çoğu sizi bir ispat boyunca yönlendirir. Her alıştırmanın, bölümünün sonunda bir çözümü ya da bir ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları başlı başına bir kitap gerektirir. Kısım 11.9'daki, sayılamaz diller için Shelah teoremi ve Kısım 13.8'deki, üstel fonksiyon üzerine Wilkie teoremi bunlara örnektir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Bu kitabın hiçbir ispatı bunları kullanmaz.

Bu konunun bazı eski soruları üzerinde, kitap yazılırken yeni çalışmalar yapıldı. Yalnızca bir ön baskı olarak var olan bir sonuca burada iddia denir. Metin, onun tarihini ve bir bağlantısını verir ve hiçbir hakemin onu denetlemediğini söyler. Bu kitabın hiçbir teoremi böyle bir iddia değildir ve hiçbir ispat böyle bir iddiayı kullanmaz.

## Nasıl okumalı

Elinize bir kalem alın ve her yeni kavramı, onun ilk teoremini okumadan önce aşağıdaki örneklerde deneyin.

Üç alışkanlık yardımcı olur.

Birincisi, hangi formüllere izin verildiğini sorun. Gördüğünüz bir küme her zaman bir formülün tanımlayabildiği bir küme değildir. $(\mathbb{R}, <)$ içinde hiçbir formül tam sayıların kümesini tanımlamaz. $\mathbb{C}$ cisminde hiçbir formül $\mathbb{R}$'yi tanımlamaz, $\mathbb{R}$ cisminde ise sıralama “fark bir karedir” ile tanımlanabilir.

İkincisi, bir elemanın nerede yaşadığını sorun. “Her tam sayıdan büyük” gibi bir betimlemenin bir modelde hiç çözümü olmayabilir, daha büyük bir modelde ise bir çözümü olabilir. Bir elemanı kullanmadan önce onun hangi modelde olduğunu söyleyin.

Üçüncüsü, teori ve dil üzerindeki varsayımları okuyun. Bazı teoremler sayılabilir bir dil, bazıları tam bir teori, bazıları da sonsuz modeller gerektirir. Her ifade bunlardan hangilerini kullandığını söyler ve alıştırmalar bunlar olmadan neyin ters gittiğini gösterir.

Birkaç yapı birçok bölümde yeniden karşınıza çıkar. Her yeni teoremi onların üzerinde deneyin.

- Hiçbir yapısı olmayan sonsuz bir küme; burada bir formül yalnızca hangi elemanların eşit olduğunu görür.
- Bir cisim üzerinde sonsuz bir vektör uzayı; burada boyut, doğrusal cebirin boyutudur.
- Rasyonel sayıların sıralaması; burada her tip bir kesimdir.
- Cebirsel kapalı bir cisim; burada formüller polinom denklemlerinden söz eder.
- Bölüm 6'dan başlayarak, sıralamasıyla birlikte gerçek sayılar cismi.
- Bölüm 8'den başlayarak, her sonlu çizgeyi içeren rastgele çizge.

## Gösterim

$\mathcal{L}$ bir dildir ve $|\mathcal{L}|$ onun formüllerinin sayısıdır; bu sayı en az $\aleph_0$'dır. Yapılar $\mathfrak{M}$ ve $\mathfrak{N}$, evrenleri $M$ ve $N$'dir. F2 bunlar için $\mathfrak{A}$ ve $A$ harflerini kullanır. Bu kitapta $A$ ve $B$ parametre kümeleridir; $a$, $b$, $c$ ise elemanlar ya da elemanların sonlu sıralılarıdır. $T$ bir teoridir, yani bir cümleler kümesidir.

$\mathfrak{M} \equiv \mathfrak{N}$ iki yapıda aynı cümlelerin doğru olduğunu, $\mathfrak{M} \preccurlyeq \mathfrak{N}$ ise $\mathfrak{M}$'nin $\mathfrak{N}$'nin elemanter bir alt yapısı olduğunu söyler. $\varphi$'nin $\mathfrak{M}$ içinde tanımladığı küme $\varphi(\mathfrak{M})$'dir. “Tanımlanabilir”, parametrelerle tanımlanabilir demektir. Parametrelerin bir $A$ kümesinden gelmesi gerekiyorsa metin “$A$ üzerinde” der.

$\operatorname{tp}(a/A)$, $a$'nın $A$ üzerindeki tipidir, yani parametreleri $A$'dan olan ve $a$ için doğru olan bütün formüllerin kümesidir. $S_n(A)$, $A$ üzerinde $n$ değişkenli bütün tam tiplerin kümesidir. $\operatorname{acl}(A)$, $A$'nın bir yapıdaki cebirsel kapanışı, $\operatorname{dcl}(A)$ ise tanımlanabilir kapanışıdır. $\operatorname{MR}$ Morley rankıdır.

Kısa adları olan teoriler şunlardır: uç noktasız yoğun doğrusal sıralamalar için $\operatorname{DLO}$, cebirsel kapalı cisimler için $\operatorname{ACF}$, karakteristiği $p$ olanlar için $\operatorname{ACF}_p$ ve gerçek kapalı cisimler için $\operatorname{RCF}$. “Sayılabilir”, sonlu ya da büyüklüğü $\aleph_0$ olan demektir. “F2, Kısım 8.3” gibi bir gönderme, F2'nin bir kısmını gösterir.

## Beş kesim

Kesim I, Bölüm 1-3, araçları içerir. Bölüm 1 farklı büyüklükteki yapıları karşılaştırır ve kilometre taşını ifade eder. Bölüm 2 kompaktlıkla modeller bulur ve hangi teorilerin basit biçimli aksiyomları olduğunu inceler. Bölüm 3 modelleri ultraçarpım olarak kurar; bunlardan biri, sonsuz büyüklükte bir sonlu cisim gibi davranan bir cisimdir.

Kesim II, Bölüm 4-6, formüllerin neyi tanımlayabileceğini bulur. Bölüm 4'te niceleyici eleme testi ve toplamayla birlikte tam sayılar için bir algoritma vardır. Bölüm 5 cebirsel kapalı cisimleri ele alır, Bölüm 6 aynısını gerçek sayılar için yapar ve Tarski teoremini ispatlar.

Kesim III, Bölüm 7-9, tipler ve sayılabilir modeller hakkındadır. Bölüm 7 olası elemanları tiplerle betimler ve bunların birçoğunu gerçekleyen modeller kurar. Bölüm 8 tipleri atlar ve sayılabilir modelleri sayar. Bölüm 9 sonlu parçalardan yapılar kurar ve sonlu çizgeler için sıfır-bir yasasını ispatlar.

Kesim IV, Bölüm 10 ve 11, kilometre taşına giden yoldur. Bölüm 10 tanımlanabilir kümeleri bir rankla ölçer ve bir doğru gibi davranan kümeleri bulur. Bölüm 11 Morley teoremini ispatlar.

Kesim V, Bölüm 12 ve 13, formüllerin iyi davrandığı iki dünyaya girer. Bölüm 12 sonsuz bir kümeyi sıralayan formülleri yasaklar ve bir bağımsızlık kavramı bulur. Bölüm 13 bir sıralamaya izin verir, ama doğrunun tanımlanabilir her alt kümesinin noktaların ve aralıkların sonlu bir birleşimi olmasını ister. Planlanan F18 ve F19 ciltleri buradan devam eder.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının ana sonuçlarının kullandığı her kısmı içerir ve @fig:f8-chapter-graph için yazılan program bunu kısım kısım denetler. Bazı örnekler, açıklamalar ve yan sonuçlar yolun dışındaki bir kısmı gösterir. Bunları atlayabilirsiniz.

- Kilometre taşına giden en kısa yol: Kısım 1.1-1.8, 2.1, 2.2, 2.8, 2.9, 4.1-4.3 ve 4.5. Sonra Kısım 5.1-5.3, 5.5, 7.1-7.3, 7.5, 7.6, 8.1-8.4, 10.1-10.6 ve 11.1-11.8 gelir.
- Cisimler ve cebir: Kısım 1.1-1.4, 1.6-1.9, 3.1-3.3, 3.5, 3.7 ve 4.1-4.3. Sonra Bölüm 5 ve 6 gelir.
- Çizgeler ve kombinatorik: Kısım 1.1-1.7, 2.1, 2.2, 2.8, 2.9, 3.1-3.3, 3.5 ve 3.7. Sonra Kısım 4.1-4.3, 4.5, 5.1-5.3, 7.1-7.6, 7.9 ve 8.1-8.6 gelir. En son Bölüm 9 ile Kısım 12.1-12.3 ve 12.9 gelir.
- F18 O-Minimallik ve Diofant Geometrisi cildine giden yol: Kısım 1.1-1.4, 1.6-1.9, 4.1-4.3 ve 4.5. Sonra Kısım 5.1-5.4, 6.1-6.7 ve 6.9 ile Bölüm 13 gelir.
- F19 Kararlılık ve Neokararlılık cildine giden yol: Bölüm 1 ve Kısım 2.1, 2.2, 2.8, 2.9, 4.1-4.3 ve 4.5. Sonra Kısım 5.1-5.3, 5.5, 7.1-7.7, 7.9, 8.1-8.8 ve 9.1-9.6 gelir. En son Kısım 10.1-10.7 ve 11.1-11.8 ile Bölüm 12 gelir.
- Bir yarıyıllık ders: kilometre taşına giden en kısa yol. Kısım 3.1-3.3, 3.5, 3.7, 4.6, 5.4, 5.6, 5.8 ve 5.9'u ekleyin.
