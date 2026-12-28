---
title: Bu kitap nasıl kullanılır
source: content/F14-monoidal-categories/00-front/01-f14-how-to-use.md
source_hash: "0e883290"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi 8 olan iki grup kolayca karıştırılır. Biri, bir karenin simetrilerinin $D_4$ grubudur. Öbürü, $\pm 1$, $\pm i$, $\pm j$, $\pm k$ kuaterniyonlarının $Q_8$ grubudur. Karmaşık sayılar üzerinde her birinin boyutu 1 olan dört temsili ve boyutu 2 olan bir indirgenemez $V$ temsili vardır. İki karakter tablosu eşittir. Her iki durumda da $V \otimes V$ dört doğrunun toplamıdır. Demek ki elinde yalnızca tablo olan biri grupları birbirinden ayırt edemez.

Şimdi bir şeye daha bakın. $V \otimes V$ içindeki dört doğrudan biri, hiçbir grup elemanının oynatmadığı vektörlerden oluşur. $V \otimes V$'nin iki çarpanını takas edin. Doğru kendisine gider ve vektörlerinin her biri bir işaretle çarpılır. $D_4$ için işaret $+1$, $Q_8$ için $-1$'dir. Takas, temsiller arasında bir $V \otimes V \to V \otimes V$ dönüşümüdür. Tablo onu kaydetmez, temsillerin kategorisi ise kaydeder.

Bu yolla bir grubun ne kadarını bulabilirsiniz? Cevap: hepsini. Sonlu bir $G$ grubunun sonlu boyutlu temsillerini, aralarındaki dönüşümleri ve tensör çarpımlarını alın. Etkiyi unutup uzayı tutan funktörü de alın. O zaman $G$, bu funktörün, tensör çarpımını koruyan bütün doğal otomorfizmalarının grubudur. Bu, her cisim üzerinde geçerlidir. $\mathrm{SL}_2$ gibi polinom denklemleriyle verilen gruplar için de geçerlidir. Bu teoremlere Tannaka geri kurması denir ve sonuncusu Deligne ile Milne'in (1982) verdiği biçimdedir. Kitabın dönüm noktası onlardır.

Tensör çarpımı olan bir kategori, bir monoidal kategoridir. Vektör uzaylarının böyle bir çarpımı vardır; kümelerin, dereceli uzayların, ip örgülerinin, bir kategoriden kendisine giden funktörlerin ve bir grubun temsillerinin de vardır. Çarpım yalnızca bir izomorfizma farkıyla birleşmelidir ve ilk bölümler buna rağmen nasıl hesap yapılacağını gösterir. En iyi araç bir resimdir: bir dönüşüm bir kutudur, bir nesne bir iptir ve bir tensör çarpımı iki resmi yan yana koyar. Bu kitap böyle bir resmin bir ispat olduğunu ispatlar. @fig:f14-chapter-graph yolu gösterir.

::: figure fig:f14-chapter-graph {fig=f14-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, dört kesimin çerçeveleri içinde. Boyalı Bölüm 10 ve 11 dönüm noktasını ispatlar. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birincisini kullandığını söyler. Bir bölüm, bir ok yoluyla kendisine ulaşılan bölümleri de kullanabilir. Yalnızca, başka hiçbir ok yolunun vermediği oklar çizilmiştir. Sık sık önceki bölümün yalnızca birkaç kısmı gerekir. Örneğin dönüm noktasının Bölüm 11'deki ispatı, Bölüm 8'in yalnızca bir kısmını ve Bölüm 9'un bir kısmını gerektirir.
:::

## Neden okumalı

Cebirdeki birçok ispatın biçimi aynıdır. Tensör çarpımları arasında bir dönüşümler zinciri yazar, bir parantezin yerini değiştirir, bir birimi kullanır ve hiçbir adımın bir seçime bağlı olmadığını umarsınız. Monoidal kategoriler sizi bu işten kurtarır. Mac Lane'in bir teoremi, bütün bu seçimlerin aynı dönüşümü verdiğini söyler; ip diyagramları da ispatın bir fikir taşıyan parçasını gösterir. On satır formüllü bir ispat sık sık, bir ipin çekilip düzleştirildiği bir tek resimdir.

İkinci neden, bir tanımın birçok nesneyi kapsamasıdır. Kümeler kategorisinde bir monoid bir monoiddir, Abel gruplarında bir halkadır, bir kategoriden kendisine giden funktörlerde ise bir monaddır. Bir dual nesne bir dual uzaydır ve aynı zamanda bir eşlenik funktördür. Morfizma kümelerinin yerine uzaklıklar konan bir kategori bir metrik uzaydır. Bir teoremi bir kez ispatlar ve onu bu yerlerin her birinde okursunuz.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- birleştiricilerden ve birim dönüşümlerinden oluşan bir diyagramın değişmeli olduğunu ispatlamak ve tutarlılık teoreminin hangi diyagramları kapsamadığını söylemek;
- tensör çarpımlarıyla uzun bir hesabın yerine bir resim koymak ve resmin neden bir ispat olduğunu söylemek;
- bir cebirin bir bicebir olduğunu kontrol etmek, antipodunu bulmak ve grup benzeri elemanlarını hesaplamak;
- örgülerin iki bileşkesinin her örgülü kategoride eşit olup olmadığına ip örgüleriyle karar vermek;
- bir nesnenin dualini bulmak, bir ipi düzleştirmek, izleri ve boyutları hesaplamak;
- bir metrik uzayı zenginleştirilmiş bir kategori olarak okumak ve Yoneda lemmasını orada kullanmak;
- uçlarla ve kouçlarla hesap yapmak, profunktörleri bileştirmek ve bir tensör çarpımını küçük bir kategoriden onun ön demetlerine genişletmek;
- bir cebirin bir koçarpımını modüllerinin bir tensör çarpımına ve tersine çevirmek;
- sonlu bir grubu, her cisim üzerinde, temsillerinden ve onların tensör çarpımlarından geri kurmak;
- Deligne ile Milne'in nötr Tannaka kategorileri üzerine teoremini ispatlamak;
- Deligne'in 2002 tarihli teoreminin ne dediğini, ispatının hangi adımlardan oluştuğunu ve büyüme üzerine varsayımının neden gerekli olduğunu söylemek.

## Bu kitap kimler için

Kitap, F6 Kategori Teorisi ve A8 Sonlu Grupların Temsilleri'ni bitirmiş, yüksek lisansın birinci yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de yazılmıştır. Sonraki bir cilt onu doğrudan kullanır. Bu, X7 Topolojik Alan Teorisi ve X12 Kuantum Topoloji'ye götüren F25 Tensör Kategorileri'dir.

Lie gruplarına, şemalara, düğümlere ya da fiziğe ihtiyacınız yok. Önceki kitapların şu parçalarına ihtiyacınız var.

- F6'dan: kategoriler, funktörler, denklikler, Yoneda lemması, limitler ve eşleniklikler üzerine Bölüm 1-6 ve monoidal kategorileri tanıtan Bölüm 10. Ayrıca monadlar üzerine Kısım 8.2-8.4, Abel kategorileri üzerine Kısım 9.2-9.5 ve yoğunluk, uçlar ve kouçlar üzerine Kısım 11.5 ve 11.6.
- A8'den: temsiller ve Maschke teoremi üzerine Bölüm 1 ve 2, karakterler üzerine Kısım 3.2-3.4 ve küçük grupların tabloları üzerine Kısım 4.4. Young tabloları üzerine Bölüm 9, Bölüm 12'de kullanılır. Frobenius-Schur göstergesi üzerine Kısım 10.3 ve karakteristik $p$'deki modüller üzerine Kısım 11.1 birer kez kullanılır.
- A6'dan: tensör çarpımları ve Hom üzerine Bölüm 5 ve 6, tensör, simetrik ve dış cebir üzerine Kısım 8.1-8.3 ve uzunluk üzerine Bölüm 9. Ayrıca düz modüller üzerine Kısım 7.4, yarı basit modüller üzerine Kısım 10.2 ve 10.3, yarı basit halkalar üzerine Kısım 11.4 ve 11.7 ve Morita teoremi üzerine Kısım 14.3 ve 14.4.
- A2'den: dual uzaylar üzerine Bölüm 3 ve tensör çarpımları üzerine Bölüm 11. Jordan-Chevalley ayrışımı üzerine Kısım 5.7 ve dış ve simetrik kuvvetler üzerine Kısım 12.2 ve 12.7 bir ya da iki kez kullanılır.
- A3'ten: transpozisyonlar ve işaret üzerine Kısım 6.3 ve serbest gruplar ve sunumlar üzerine Kısım 11.1-11.3.
- N3'ten: Bölüm 7'nin son kısmı için, tam metrik uzaylar üzerine Kısım 3.1, 3.2 ve 3.5.

F6, Bölüm 10 tutarlılık teoremini ifade eder ve ispatının fikrini verir. Bu kitapta ispatın tümü, birimlerle birlikte vardır. Kitap o bölümün tanımlarını birkaç satırda hatırlatır ve sonra kullanır, dolayısıyla başlamadan önce F6, Bölüm 10'u yeniden okuyun.

Bu kitabın ön koşullarının ön koşulları arasında A1, A4, F1, F3, G1 ve N1 ile okul ciltleri de vardır. Önce @sec:f14-are-you-ready içindeki testi çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmı belirtir, dolayısıyla yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve bölümün cevapladığı, aklınızda tutabileceğiniz bir örnek üzerinde bir soru.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Bunlarda tanımlar, tam ispatlı teoremler ve sayılarla çözülmüş örnekler vardır. Uzun bir ispat, kelimelerle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler, sonlu bir grup için beşgenin test edilmesi, serbest bir grup üzerinde etki eden örgü grubu ve tensör çarpımını koruyan bütün dönüşüm ailelerinin aranmasıdır. Programlar kitabın kaynağındaki `examples/F14` klasöründedir ve sayılarını kontrol eden testleri vardır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de monoidal, örgülü, rijit ve zenginleştirilmiş kategoriler, tutarlılık teoremi, Hopf cebirleri, Day evrişimi ve sonlu gruplar için Tannaka geri kurması vardır. Onda örgü grubunu, komodülleri, kategorik izi ve Tannaka kategorilerini bulamadık. Demek ki Bölüm 11 ve 12'nin teoremleri Mathlib'de hâlâ bir ispat bekliyor. Her bölümde Lean'de bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular ve cevapları bölümün sonunda.
8. Notlar: fikirlerin tarihçesi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, birçoğu özgün makalelerdendir. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları kendi başına bir kitap gerektirir. Bunlardan ikisi, Joyal ve Street'in düzlemde hareket eden resimler üzerine teoremi ve Bölüm 12'deki Deligne teoremidir. Metin bunların her birini “ifade etmek” sözüyle işaretler ve kaynağını belirtir. Tam ispatlı hiçbir sonuç böyle bir teoreme dayanmaz. Birkaç sonuç ise dayanır ve bunların her biri ifade edilen teoremi ilk sözlerinde belirtir. Metin bir sorunun açık olduğunu söylediğinde bir tarih verir.

Bölüm 9 ve 10, bölümün başka bir ciltle nerede buluştuğunu gösteren bir kısımla biter. Bu kısmın başlığı ya da ilk satırları cildi belirtir. Bu kitabın sonraki hiçbir kısmı böyle bir kısmı kullanmaz.

## Nasıl okunur

Okurken çizin. Bölüm 3-6'daki her eşitlik için, kitaptaki resme bakmadan önce, resmi yukarıdan aşağıya doğru kendiniz yapın. Sonra üç soru sorun.

1. Eşitlik hangi kategoride yaşıyor ve orada tensör çarpımı nedir? Kümelerde her eleman kopyalanabilir, vektör uzaylarında kopyalanamaz. Birçok yanlış ispat bir alışkanlığı bir kategoriden başka birine taşır.
2. Bir cümle bir özellik hakkında mı, yoksa bir yapı hakkında mı? Bir funktör kendiliğinden monoidal değildir. İki dönüşüm ailesi seçtiğinizde monoidal olur ve aynı funktör için birkaç seçim olabilir.
3. Hangi yan? Bir dual solda ya da sağda durabilir, bir ip örgüsünde ipler üstten ya da alttan çaprazlanabilir. Aşağıdaki anlaşmalar buna bütün kitap için bir kez karar verir.

Bazı nesneler birçok bölümde yeniden karşınıza çıkar. Her yeni tanımı onlar üzerinde deneyin.

- Bir grupla derecelendirilmiş uzaylar. Bölüm 1'de yok edilemeyen birleştiricileri, Bölüm 5'te örgüleri ve Bölüm 11'in en basit gruplarını verirler.
- Sonlu bir grubun grup cebiri ve onun duali, yani grup üzerindeki fonksiyonlar. İlk iki Hopf cebiri bunlardır.
- Sweedler'in dört boyutlu cebiri. Ne çarpımı ne de koçarpımı değişmeli olan en küçük Hopf cebiridir.
- Kümeler arasındaki bağıntılar; burada her küme kendisinin dualidir.
- Paritesi tek olan doğru. Boyutu $-1$'dir ve süper vektör uzaylarının Deligne teoreminde ortaya çıkmasının nedeni odur.
- İlk sayfadaki $D_4$ ve $Q_8$ grupları.

## Gösterim

Kategoriler, F6'daki gibi, $\mathcal{C}$, $\mathcal{D}$ ve $\mathcal{V}$'dir. Tensör çarpımı $\otimes$, birim nesne $I$'dır. Birleştirici $\alpha \colon (A \otimes B) \otimes C \to A \otimes (B \otimes C)$, birim dönüşümleri $\lambda \colon I \otimes A \to A$ ve $\rho \colon A \otimes I \to A$'dır. Örgü $\sigma_{A,B} \colon A \otimes B \to B \otimes A$'dır. Bir cisim $K$'dir. “Monoidal funktör”, $F(A) \otimes F(B) \to F(A \otimes B)$ dönüşümlerinin izomorfizma olduğu anlamına gelir. Yalnızca dönüşümlerse funktör gevşektir.

Bir $g \circ f$ bileşkesi önce $f$, sonra $g$ demektir. Bir resimde $f$ kutusu $g$ kutusunun üstünde durur, dolayısıyla yukarıdan aşağıya doğru okursunuz. Tensör çarpımı soldan sağa gider. $\sigma_{A,B}$ resminde $A$'nın ipi sol üstten sağ alta gider ve $B$'nin ipinin üstünden geçer.

$X$'in sol duali, $X^* \otimes X \to I$ değerlendirmesi ve $I \to X \otimes X^*$ kodeğerlendirmesiyle birlikte $X^*$'dır. Bu, Etingof, Gelaki, Nikshych ve Ostrik'in kitabının anlaşmasıdır. Başka kitaplar yanları değiştirir ve Mathlib aynı nesneye sağ dual der. Komodüller sağ komodüllerdir. Bu seçimlerle bir grubun soldan bir temsili sağdan bir komodüldür ve metin, önemli olduğu yerde bunu söyler.

$S$ harfi bir Hopf cebirinin antipodudur, $S_n$ ise simetrik gruptur. $n$ ip üzerindeki örgü grubu $B_n$'dir. Uç ve kouç, F6'daki gibi, $\int_c$ ve $\int^c$'dir. “F6, Kısım 10.4” gibi bir gönderme F6'nın bir kısmını gösterir.

## Dört kesim

Bölüm 1-3'ten oluşan Kesim I hesabın kuralları üzerinedir. Bölüm 1'de örnekler, birim ve hiçbir gösterim değişikliğinin yok edemediği birleştiriciler vardır. Bölüm 2, Mac Lane'in tutarlılık teoremini ispatlar: birleştiricilerden ve birim dönüşümlerinden oluşan her formel diyagram değişmelidir. İspat, gruplar için Cayley teoreminde olduğu gibi, kategoriyi kendi üzerinde etki ettirir. Bölüm 3 ip diyagramlarının doğru olduğunu ispatlar. Bağımsız kutuların bir hareketiyle birbirinden ayrılan iki resmin değeri her monoidal kategoride aynıdır ve başka hiçbir eşitlik bunların hepsinde geçerli değildir.

Bölüm 4-6'dan oluşan Kesim II bir monoidal kategorinin içine yapı ekler. Bölüm 4'te modülleriyle birlikte monoidler, komonoidler ve ikisini birleştiren Hopf cebirleri vardır. Bölüm 5 iki çarpanın takası üzerinedir. Kahramanı örgü grubudur ve ana teoremi, örgüler arasındaki her eşitliğe ip örgülerinin karar verdiğini söyler. Bölüm 6 dualler üzerinedir. Bütün nesnelerin dualleri varsa monoidal funktörler arasındaki her monoidal doğal dönüşümün bir izomorfizma olduğunu ispatlar ve izleri ve boyutları tanımlar.

Bölüm 7 ve 8'den oluşan Kesim III iki araç üzerinedir. Bölüm 7'de bir kategorinin morfizmaları başka bir kategorinin bir nesnesini oluşturur ve örneklerden biri bir metrik uzaydır. Bölüm 8'de uçların ve kouçların hesabı vardır. Funktörlerin bir tensör çarpımını ve Day evrişimini verir. İki bölüm de Bölüm 1'in yalnızca küçük bir parçasını gerektirir, dolayısıyla onları erken okuyabilirsiniz.

Bölüm 9-12'den oluşan Kesim IV Tannaka geri kurması üzerinedir. Bölüm 9 temsillerin tensör çarpımını bir koçarpımdan okur. Bölüm 10 sonlu bir grubu geri kurar, Bölüm 11 aynısını bir cisim üzerindeki afin grup şemaları için yapar. Bölüm 12, vektör uzaylarına giden bir funktör verilmezse geriye ne kaldığını sorar. Deligne teoremini açıklar ve onda, bir nesnenin boyutunun $\frac12$ olduğu kategoriler vardır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının tanımlarının ve ispatlarının kullandığı bütün kısımları içerir ve @fig:f14-chapter-graph resminin programı bunu kısım kısım kontrol eder. Bazı kısımlar yolun dışından bir sonucu da ifade eder ya da karşılaştırmak için birini anar. Orada ifade yeterlidir.

- Dönüm noktası: Kısım 1.2, 1.3, 1.5, 1.6, 2.2-2.5, 3.2-3.4, 4.2-4.5 ve 4.8. Sonra Kısım 6.2-6.4, 8.2, 9.3 ve 11.2-11.5'i okuyun.
- Sonlu gruplar: Kısım 1.2, 1.3, 1.5, 1.6, 2.2-2.5, 3.2-3.4, 4.2-4.5 ve 4.8. Sonra Kısım 6.2-6.4, 9.2 ve 10.2-10.6'yı okuyun.
- Resimler: Kısım 1.2-1.7, 2.2-2.5, 3.2-3.8, 5.2-5.5 ve 6.2-6.7.
- Hopf cebirleri: Kısım 1.2, 1.3, 1.5, 1.6, 2.2-2.5 ve 3.2-3.4. Sonra Bölüm 4'ü ve Kısım 6.2, 9.2, 9.3 ve 9.6'yı okuyun.
- Zenginleştirme ve kouçlar, ilk okuyabileceğiniz bir yol: Kısım 1.2 ve 1.5 ile Bölüm 7 ve 8.
- F25 Tensör Kategorileri'ne giden yol: Bölüm 1-6 ile Kısım 8.2-8.6, 9.2-9.7, 11.4, 12.2 ve 12.7.
- Bir dönemlik bir ders: Kısım 1.2-1.7, 2.2-2.5, 3.2-3.4, 4.2-4.5 ve 4.8. Sonra Kısım 5.2-5.6, 6.2-6.6, 9.2, 9.3 ve 10.2-10.6'yı okuyun.
