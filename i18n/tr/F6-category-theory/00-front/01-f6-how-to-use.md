---
title: Bu kitap nasıl kullanılır
source: content/F6-category-theory/00-front/01-f6-how-to-use.md
source_hash: "b5a5d338"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A3, serbest bir grubun üreteçlerinden bir $G$ grubuna giden bir fonksiyonun $G$'ye giden tek bir homomorfizmaya genişlediğini ispatladı. A4, $R$'den $S$'ye bir halka homomorfizmasının ve $S$'nin bir elemanının seçiminin $R[x]$'ten $S$'ye tek bir halka homomorfizması verdiğini ispatladı. G1, $X$'e ve $Y$'ye giden iki sürekli dönüşümün $X \times Y$ çarpımına giden tek bir sürekli dönüşüm verdiğini ispatladı. Bunların her biri kendi kitabında ayrı ayrı ispatlandı. Hepsi aynı önermedir ve bu kitap onu bir kez ispatlar. Kategori teorisi, “aynı önerme” sözünün kesin bir anlam taşıdığı dildir. Bir kategorinin nesneleri ve nesneleri arasında okları vardır. Gruplar ve homomorfizmalar bir kategori oluşturur, halkalar ve halka homomorfizmaları ikincisini, uzaylar ve sürekli dönüşümler üçüncüsünü, kısmi sıralı bir kümenin elemanları ve sıralama bağıntısı da dördüncüsünü. Oklar hakkında her kategoride geçerli olan bir önerme bu dördünde de geçerlidir. @fig:f6-chapter-graph içindeki resim kitabın beş kesimini ve kesimlerin birbirine nasıl dayandığını gösteriyor.

::: figure fig:f6-chapter-graph {fig=f6-front-chapter-graph width=0.95}
Bu kitabın on üç bölümü, kısa başlıklarla, beş kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Kesim III, IV ve V'in her biri Kesim II'yi kullanır ve birbirlerini kullanmazlar, bu yüzden Kesim II'den sonra onları istediğiniz sırayla okuyabilirsiniz.
:::

## Neden okumalı

Aynı inşalar cebirde, topolojide ve mantıkta yeniden karşımıza çıkar: çarpımlar, bölüm yapıları, serbest nesneler, dualler, çekirdekler, parçaların yapıştırılması. Kategori teorisi bunların her birine, onu tek kılan özellik aracılığıyla bir kez ad verir ve onunla ilgili olguları bir kez ispatlar. Bir küme üzerindeki serbest grup, bir grubun değişmelileştirmesi, bir küme üzerindeki serbest modül ve bir uzayın Stone-Čech kompaktlaştırması hep birer sol eşleniktir. Bu yüzden hepsi kolimitleri korur ve tek bir teorem dört ispatın yerini tutar. Yoneda lemması, bir nesneye giden dönüşümleri bildiğinizde o nesneyi bildiğinizi söyler ve bir evrensel özelliğin bir nesneyi tek bir izomorfizma farkıyla belirlemesinin nedeni odur. Kategori teorisi bu kitaptan sonra gelen kitapların da dilidir. Homolojik cebir (A10), şemalar (G13), topos teorisi (F10) ve monoidal kategoriler (F14) bu dille yazılmıştır, araştırma matematiğinin büyük bir kısmı da öyle. Lean kütüphanesi Mathlib'in grupların, halkaların, modüllerin ve uzayların kategorilerini içeren geniş bir kategori teorisi kütüphanesi var ve Bölüm 13 onu okur.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- cebirde, topolojide ve sıralamada bir kategoriyi, bir funktörü ve bir doğal dönüşümü tanımak ve aksiyomları sonlu bir örnekte kontrol etmek;
- Set, Grp, Ring, Top içinde ve bir kısmi sıralı kümede hangi morfizmaların monomorfizma, epimorfizma ve izomorfizma olduğuna karar vermek ve işi yarıya indirmek için dualiteyi kullanmak;
- bir funktörün tam ve sadık olduğunu ve nesneler üzerinde izomorfizma farkıyla örten olduğunu ispatlayarak onun bir denklik olduğunu ispatlamak ve bir iskelet hesaplamak;
- Yoneda lemmasını ifade edip ispatlamak ve onu, evrensel bir özelliği olan bir nesnenin tek bir izomorfizma farkıyla tek olduğunu ispatlamak için kullanmak;
- Set, Grp, Top içinde ve bir kısmi sıralı kümede limitleri ve kolimitleri hesaplamak, her limiti çarpımlardan ve eşitleyicilerden kurmak ve G1'in çarpımlarını, alt uzaylarını, bölüm uzaylarını ve yapıştırmalarını limit ve kolimit olarak okumak;
- bir funktörün eşleniklerini bulmak, sağ eşleniklerin limitleri koruduğunu ispatlamak ve serbest grubu, değişmelileştirmeyi, Stone-Čech kompaktlaştırmasını ve üstel yasayı eşleniklik olarak okumak;
- Freyd'in genel eşlenik funktör teoremini ispatlamak ve onunla serbest grupları ve Stone-Čech kompaktlaştırmasını bir inşa yapmadan elde etmek;
- liste, kuvvet kümesi ve ultrafiltre monadlarının cebirlerini hesaplamak ve bir funktörün monadik olup olmadığına Beck teoremiyle karar vermek;
- bir Abel kategorisinde diyagram takibi yapmak: beş lemmasını ve yılan lemmasını ispatlamak ve funktörlerin soldan ve sağdan tamlığını test etmek;
- Set üzerindeki, vektör uzayları üzerindeki ve bir kategorinin endofunktörleri üzerindeki monoidal yapıları vermek ve bir kategorinin Kartezyen kapalı olup olmadığına karar vermek;
- bir Kan genişlemesini noktasal formülle hesaplamak ve bir ön demeti temsil edilebilir ön demetlerin bir kolimiti olarak yazmak;
- demet koşulunu kontrol etmek, sapları hesaplamak, bir ön demeti demetleştirmek ve demetlerle étalé uzayları arasında geçiş yapmak;
- kategori teorisinin temel tanımlarını Mathlib'de okumak ve yazmak.

## Bu kitap kimler için

Kitap, A4 Halkalar'ı ve G1 Topoloji'yi bitirmiş üniversite üçüncü sınıf öğrencileri içindir. Kendi başına öğrenen ve üçüncü yıldan sonraki kitapların yazıldığı dili isteyen yetişkinler için de yazılmıştır. Serinin kategori teorisi kitabı budur. A10 Homolojik Cebir, G13 Şemalar, F10 Topos Teorisi, F14 Monoidal Kategoriler ve F15 Modern Matematik Tarihi bu kitaptan başlar.

Kitap sıfırdan başlamaz. Örneklerinin çoğu zaten bildiğiniz teoremlerdir; kitap onları etiketleriyle hatırlatır ve yeniden ispatlamaz. Şunlara ihtiyacınız var.

- A3 Gruplar'dan: homomorfizmalar, bölüm grupları ve değişmelileştirme üzerine Bölüm 3, grup etkileri üzerine Bölüm 4, serbest Abel grupları üzerine Bölüm 8 ve serbest gruplar üzerine Bölüm 11.
- A4 Halkalar'dan: idealler ve bölüm halkaları üzerine Bölüm 1 ve 2, kesirler cisimleri üzerine Bölüm 3, polinom halkaları üzerine Bölüm 5 ve modüller, serbest modüller ve parçalanan tam diziler üzerine Bölüm 8.
- A2 İleri Doğrusal Cebir'den: bölüm uzayları ve tam diziler üzerine Bölüm 2, dual uzay, dual dönüşüm ve ikinci dual üzerine Bölüm 3 ve tensör çarpımı üzerine Bölüm 11.
- G1 Topoloji'den: uzaylar, sürekli dönüşümler, alt uzaylar, çarpımlar ve bölüm uzayları üzerine Bölüm 1-3 ve kompakt uzaylar üzerine Bölüm 5. Ultrafiltreler, Tychonoff teoremi ve Stone-Čech kompaktlaştırması üzerine Bölüm 8 ve 9 ile üstel yasa üzerine Bölüm 12 de gerekir.
- F3 Kümeler Teorisi'nden: sınıflar ve bütün kümelerin bir kümesinin olmadığı olgusu üzerine Bölüm 1 ile kardinaller, Zorn lemması, ultrafiltreler ve Lean'de evrenler üzerine Bölüm 6, 7, 9 ve 11.

Önce @sec:f6-are-you-ready içindeki testi çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten A2, A3, A4, G1 ya da F3 kısmını belirtir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım önceki kitaplardan bildiğiniz örneklerle başlar, sonra tanımları, tam ispatlarıyla teoremleri ve başka örnekleri verir. Uzun bir ispat, numaralı adımlarla verilen planıyla başlar. Diyagram takibi olan bir ispat numaralı adımlardan oluşan bir liste olarak yazılır ve her adım kullandığı oku ya da kareyi adlandırır. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Bazı kısımlar, Go dilinde bir programla birlikte bir algoritma verir. Programlar kitabın kaynağındaki `examples/F6` klasöründedir ve onları kontrol eden testlerle birliktedir. Sonlu kategoriler kurar ve aksiyomlarını kontrol eder, küçük kategoriler arasındaki funktörleri ve doğal dönüşümleri listeler, sonlu diyagramların limitlerini ve kolimitlerini hesaplarlar. Ayrıca sonlu kısmi sıralı kümeler arasındaki eşlenikleri bulur, Kan genişlemelerini noktasal formülle hesaplar ve sonlu uzaylarda demet koşulunu kontrol ederler.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden ve kitaplardan alınmıştır. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Bölüm 1-12'nin teoremlerinin birçoğu Lean kütüphanesi Mathlib'de de ispatlanmıştır. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve her bölümde Lean ile yapılan bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir; bu kitabın Bölüm 13'ü ise Mathlib'in kategorileri, funktörleri, limitleri ve eşleniklikleri nasıl yazdığını öğretir. Kitabın birkaç teoremi ifade edilir ama ispatlanmaz ve bölüm bunu her seferinde söyler. Bunlar Mac Lane'in tutarlılık teoremi, Freyd-Mitchell gömme teoremi ve Gaifman ile Hales'in serbest tam Boole cebirleri üzerine teoremidir.

## Nasıl okunmalı

İspatlar bu kitabın asıl içeriğidir. Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Kategori teorisi soyuttur ve üç kural onu somut tutmanıza yardım eder.

- Her yeni tanımın, onunla ilgili teoremleri okumadan önce üç örneğini bulun. Kitap bunları verir ve üçünden en az ikisi matematiğin farklı alanlarından gelir. Bu alanlar sonlu kümeler, gruplar ve halkalar, vektör uzayları, topolojik uzaylar ve küçük kategori olarak görülen sıralamalar ve monoidlerdir. Beş örnek ailesi her bölümde yeniden karşınıza çıkar. Bunlar Set ve onun bir parçası olan FinSet, Grp ve Ab, $\mathrm{Vect}_K$ vektör uzayları ve $R$-Mod modülleri, Top ve tek bir kısmi sıralı kümeden ya da tek bir monoidden yapılan kategorilerdir. Bir bölüm bir teorem ifade ettiğinde onu bunlardan biri üzerinde deneyin.
- Diyagramı çizin. Kitabın her tanımı ve her teoremi bir resimde değişmeli bir diyagramla birlikte gelir. Onu kopyalayın, sonra küçük bir örneğin kümeleri ve fonksiyonlarıyla doldurun ve her karenin çevresindeki iki yolun aynı fonksiyonu verdiğini kontrol edin. Kitabın resimleri, `figs/F6` klasöründe diyagramı çizen ve sonlu bir örnekte değişmeli olduğunu kontrol eden programlardır.
- Bölümün programını çalıştırın. Go programları elle kontrol edilebilecek kadar küçük kategorilerle hesap yapar; örneğin bölünebilirlikle sıralanmış, 6 nesnesi ve 18 morfizması olan 12'nin bölenleri. Önce küçük durumları elle yapın, sonra karşılaştırın.

## Gösterim

Kategoriler $\mathcal{C}$, $\mathcal{D}$ ve $\mathcal{E}$, nesneler $X$, $Y$ ve $Z$, funktörler $F$, $G$ ve $H$ ile yazılır. $\operatorname{Hom}(X, Y)$, ya da kategori önemliyse $\mathcal{C}(X, Y)$, $X$'ten $Y$'ye giden morfizmaların kümesidir. $f \colon X \to Y$ ile $g \colon Y \to Z$ morfizmalarının bileşkesi $g \circ f$'dir. Lean aynı bileşkeyi okların sırasıyla $f \gg g$ diye yazar ve Bölüm 13 bu biçimi kullanır. $1_X$, $X$'in birim morfizmasıdır. $\mathcal{C}^{\mathrm{op}}$ karşıt kategoridir; $[\mathcal{C}, \mathcal{D}]$ ise $\mathcal{C}$'den $\mathcal{D}$'ye giden funktörlerin, morfizmaları doğal dönüşümler olan kategorisidir. Bir doğal dönüşüm $\alpha \colon F \Rightarrow G$ diye yazılır, bileşenleri $\alpha_X$'tir.

$F \dashv G$, $F$'nin $G$'nin sol eşleniği olduğunu söyler; $\eta$ ve $\varepsilon$ eşlenikliğin birimi ve kobirimidir. $\lim$ ve $\operatorname{colim}$ bir diyagramın limiti ve kolimitidir. $X \times Y$ bir çarpım, $X \sqcup Y$ bir koçarpım, $X \oplus Y$ ise toplamsal bir kategoride bir biçarpımdır. $\operatorname{Lan}_K F$ ve $\operatorname{Ran}_K F$, $F$'nin $K$ boyunca sol ve sağ Kan genişlemesidir. $\int F$, bir $F$ ön demetinin elemanlar kategorisidir. Bir uzay üzerindeki bir $F$ ön demeti için $F_x$, onun bir $x$ noktasındaki sapıdır; bir $f$ sürekli dönüşümü için $f_*$ ve $f^{-1}$ demetlerin düz ve ters görüntüsüdür. Kategorilerin adları dik harflerle yazılır: Set, FinSet, Grp, Ab, Ring, CRing, $\mathrm{Vect}_K$, $R$-Mod, Top, Haus ve Pos. “A3, Teorem 11.2” gibi bir gönderme A3'ün bir önermesini gösterir.

## Beş kesim

Kesim I, Bölüm 1-4, dili verir. Gruplardan, halkalardan, uzaylardan ve sıralamalardan yapılan kategorilerle, monomorfizmalarla, epimorfizmalarla ve dualiteyle başlar. Sonra funktörlere, doğal dönüşümlere, kategorilerin denkliklerine ve Yoneda lemmasına geçer. Kesim II, Bölüm 5-7, teorinin çekirdeğidir: limitler ve kolimitler, eşleniklikler ve sağ eşleniklerin limitleri koruduğunu söyleyen teorem. Kitabın ana teoremi olan, Bölüm 7'deki Freyd'in genel eşlenik funktör teoremiyle biter. Kesim III, Bölüm 8-10, bir kategori üzerinde üç tür yapı verir. Bunlar Beck teoremiyle birlikte monadlar ve cebirleri; beş lemması ve yılan lemmasıyla birlikte toplamsal ve Abel kategorileri; monoidal ve Kartezyen kapalı kategorilerdir. Kesim IV, Bölüm 11 ve 12, Kan genişlemelerini ve yoğunluk teoremini, bir topolojik uzay üzerindeki ön demetleri ve demetleri verir. Kesim V, Bölüm 13, kitabın tanımlarını Mathlib'de okur.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür. @fig:f6-chapter-graph içindeki resim her kesimin hangi kesimleri kullandığını gösteriyor. Aşağıdaki her yol, sonraki bölümlerinin kullandığı, önceki kesimlerin bölümlerini içerir.

- Çekirdek, her okur için: Bölüm 1, 2, 4, 5 ve 6.
- Homolojik cebire (A10) giden yol: çekirdek, sonra Bölüm 3, 9, 11 ve 12.
- Şemalara (G13) giden yol: çekirdek, sonra Bölüm 10 ve 12.
- Topos teorisine ve mantığa (F10) giden yol: çekirdek, sonra Bölüm 7, 8, 10 ve 12.
- Monoidal kategorilere (F14) giden yol: çekirdek, sonra Bölüm 8, 10 ve 11.
- Biçimsel matematiğe (F7 ve F24) giden yol: Bölüm 1, 2, 4, 5, 6 ve 13.
- Bir dönemlik ders: Bölüm 1-7 ve Bölüm 9.
