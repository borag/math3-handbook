---
title: Bu kitap nasıl kullanılır
source: content/G1-topology/00-front/01-g1-how-to-use.md
source_hash: "2dec5440"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3'te metrik uzayları incelediniz. Uzaklık açık yuvarları verdi, açık yuvarlar açık kümeleri verdi, açık kümeler de yakınsamayı, sürekliliği, kompaktlığı ve bağlantılılığı verdi. N3'teki ispatların birçoğu açık kümeler hakkında yalnızca üç olgu kullanır. Boş küme ve bütün uzay açıktır, açık kümelerin birleşimi açıktır ve iki açık kümenin kesişimi açıktır. Bu kitap bu üç olguyu aksiyom olarak alır. Bunları sağlayan bir alt kümeler ailesiyle birlikte bir küme, bir topolojik uzaydır. Kitap, N3'ün teoremlerinden hangilerinin bir topolojik uzayda doğru kaldığını, hangilerinin daha fazlasını gerektirdiğini sorar. Cevap, bir uzay üzerindeki koşullardan oluşan, en zayıfından metriklenebilirliğe uzanan bir merdiven verir. Kitap, Bölüm 9'daki dönüm noktasında biter: Tychonoff teoremi, yani kompakt uzayların her çarpımı kompakttır. İspat ultrafiltreleri kullanır ve teorem, F3'teki seçim aksiyomuna denktir. @fig:g1-chapter-graph içindeki resim, kitabın dört kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:g1-chapter-graph {fig=g1-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, dört kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Her kesim, kendinden önceki bütün kesimleri kullanır.
:::

## Neden okumalı

Topoloji, sürekliliğin dilidir. Analiz onu, tek bir uzaklığın doğru yakınsamayı veremediği fonksiyon uzayları için kullanır. Geometri onu, düzlemin parçaları yapıştırılarak elde edilen yüzeyler ve manifoldlar için kullanır. Cebir onu çember ve matris grupları gibi gruplar için, mantık da ultrafiltre uzayları için kullanır. Her durumda işi aynı kısa fikir listesi görür: açık kümeler, sürekli dönüşümler, çarpımlar ve bölüm uzayları, kompaktlık ve bağlantılılık. Mathlib gibi bir biçimsel matematik kütüphanesi, bütün limitlerini bu fikirlerle, başlıca araç olarak filtrelerle ifade eder; her bölümün Lean alıştırması bunun nasıl yapıldığını gösterir.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- bir topolojiyi açık kümelerle, kapalı kümelerle, bir kapanış operatörüyle, komşuluklarla, bir tabanla ya da bir alt tabanla tanımlamak ve bunlar arasında geçiş yapmak;
- alt uzaylar, çarpımlar, bölüm uzayları ve parçalardan yapıştırılmış uzaylar kurmak ve dönüşümlerin sürekli olduğunu evrensel özelliklerle ispatlamak;
- bir uzayın bağlantılı, yol bağlantılı, kompakt ya da yerel kompakt olduğunu ispatlamak ve bu özellikleri uzayları birbirinden ayırmak için kullanmak;
- bir uzayı sayılabilirlik ve ayırma aksiyomlarının merdiveninde yerine koymak ve sağlanmayan her basamak için bir karşı örnek vermek;
- Urysohn lemmasını ve Tietze genişleme teoremini ispatlamak ve birimin ayrışımlarını kullanmak;
- dizilerin yetmediği yerde ağlar ve filtrelerle çalışmak ve kompaktlığı ultrafiltrelerle karakterize etmek;
- Tychonoff teoremini ultrafiltrelerle ispatlamak ve seçim aksiyomu açısından bedelini söylemek;
- Urysohn metriklenebilirlik teoremini ispatlamak, Nagata-Smirnov teoremini ve Stone teoremini ifade etmek;
- hangi uzayların tam metriklenebilir ya da Polonya uzayı olduğunu söylemek ve Baire teoremini yerel kompakt uzaylarda kullanmak;
- bir sürekli dönüşümler uzayına doğru topolojiyi vermek, üstel yasayı ve genel Ascoli teoremini kullanmak.

## Bu kitap kimler için

Kitap, N3 Gerçek Analiz ve F3 Kümeler Teorisi kitaplarını bitirmiş, üniversitenin ikinci yılındaki öğrenciler içindir. Kendi başına öğrenen ve analizde karşılaştığı uzayların genel çerçevesini isteyen yetişkinler için de yazılmıştır. G5 Cebirsel Topoloji, G4 Manifoldlar, N6 Ölçü ve F6 Kategori Teorisi ondan başlar.

N3'ten en çok Bölüm 2-6 gerekir: metrik uzaylarda açık ve kapalı kümeler, tamlık, kompaktlık, süreklilik ve bağlantılılık. Bu kitabın Bölüm 11'i, N3'ün tamlık ve Baire teoremi üzerine olan Bölüm 3 ve 9'unu kullanır. Bölüm 12, N3'ün düzgün yakınsaklık ve Arzelà-Ascoli teoremi üzerine olan Bölüm 7 ve 10'unu kullanır. F3'ten ordinaller ve ilk sayılamaz ordinal $\omega_1$ (Bölüm 3 ve 6) ile $\mathbb{R}$'nin ve kuvvet kümesinin kardinalleri (Bölüm 6) gerekir. Zorn lemmasıyla birlikte seçim aksiyomu da gerekir (Bölüm 7). Bölüm 8 ve 9 ayrıca F3'ün Bölüm 9'undaki, bir küme üzerindeki filtreleri ve ultrafiltreleri kullanır. Birçok okur N2 Çok Değişkenli Analiz ve F2 Mantık kitaplarını da okumuştur. Bu kitap onlara dayanmaz, ama Bağlantı kısımları onlarla nerede buluştuğunu söyler. Önce @sec:g1-are-you-ready kısmındaki testi çözün. Yaklaşık 50 dakika sürer. Her cevap, o beceriyi öğreten N3 ya da F3 kısmının adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bölümün çözdüğü bir problem ve bir resim.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın, N3'ün ve F3'ün bölümleri.
4. Kısımlar. Her kısım, elle kontrol edebileceğiniz küçük bir örnekle başlar: üç nokta üzerinde bir topoloji, düzlemin bir alt kümesi, kenarları yapıştırılmış bir kare. Sonra tanımları, tam ispatlarıyla teoremleri ve başka örnekleri verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir.
5. Algoritmalar. Bazı kısımlar, Go dilinde bir programla birlikte bir algoritma verir. Programlar, kitabın kaynağındaki `examples/G1` klasöründedir ve onları kontrol eden testlerle birliktedir. Programlar sonlu bir küme üzerindeki bütün topolojileri listeler, bir kümenin kapanış ve tümleyen altındaki yörüngesini bulur, sonlu uzayları ayırma aksiyomlarına göre sınıflandırır ve bir ızgara üzerinde bir Urysohn fonksiyonu hesaplar.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.
10. Lean'de bir alıştırma. Bölümün bir sonucunu Mathlib'de ifade etmenizi ve ispatlamanızı ister; çözümü, Lean 4 ve Mathlib ile kontrol edilmiş kısa bir ispattır. Bu alıştırmaları, kitabın geri kalanı için hiçbir şey kaybetmeden atlayabilirsiniz.

## Nasıl okunmalı

Bu kitabın asıl içeriği ispatlardır. Çoğu kısadır ve çoğu, tanımlardan tek bir fikirle çıkar. Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Her tanımı küçük uzaylarda test edin. İki ya da üç nokta üzerinde bir topoloji, olağan topolojisiyle gerçek doğru, $\mathbb{N}$ üzerindeki sonlu tümleyenler topolojisi ve $[0, \omega_1)$ ordinal uzayı, kitabın fikirlerinin çoğunu gösterir. Resim çizin: bir uzayı düzlemin bir bölgesi olarak, bir açık kümeyi kenarı kesik çizgili bir bölge olarak, bir bölüm uzayını kenarları yapıştırılmış bir şekil olarak. Sonra her resmi tanıma göre kontrol edin, çünkü bir resim bir durumu gizleyebilir.

Bir karşı örnek listesi tutun. Topolojinin büyük bir kısmı, hangi koşulların hangilerini gerektirdiğini bilmektir ve sağlanmayan her gerektirmenin bunu gösteren bir uzayı vardır. Bölüm 6 bu uzayları tek bir tabloda toplar.

## Gösterim

Uzaylar $X$, $Y$ ve $Z$, noktaları da $x$, $y$ ve $z$'dir. Bir topoloji $\mathcal{T}$'dir ve $(X, \mathcal{T})$ bir topolojik uzaydır; topoloji belli olduğunda metin $X$ yazar. Küme aileleri el yazısı harflerle yazılır: taban için $\mathcal{B}$, açık örtü için $\mathcal{U}$ gibi. $\overline{A}$ ya da $\operatorname{cl} A$, $A$'nın kapanışı, $\operatorname{int} A$ içi ve $\partial A$ sınırıdır. $\mathcal{N}(x)$, $x$'in komşuluklarının ailesidir; aynı zamanda Bölüm 8'deki, $x$'in komşuluk filtresidir.

$\prod_{i \in I} X_i$, $\pi_i$ izdüşümleriyle birlikte bir uzay ailesinin çarpımıdır ve $X^I$, $X$'in kopyalarının çarpımıdır. $X / {\sim}$, $X$'in bir denklik bağıntısına göre bölüm uzayıdır ve $X / A$, $A$ alt kümesini bir noktaya büzen bölüm uzayıdır. $S^n$, $\mathbb{R}^{n+1}$ içindeki birim küre, $D^n$, $\mathbb{R}^n$ içindeki kapalı birim yuvar ve $\mathbb{R}P^n$ gerçek projektif uzaydır. $C(X, Y)$, $X$'ten $Y$'ye sürekli dönüşümlerin kümesidir ve metin bu kümenin hangi topolojiye sahip olduğunu söyler. $\omega_1$, F3'teki ilk sayılamaz ordinaldir ve $\beta X$, Bölüm 9'daki Stone-Čech kompaktlaştırmasıdır.

Mathlib, bir `X` tipi üzerindeki topoloji için `TopologicalSpace X`, açık küme için `IsOpen s`, kapanış için `closure s`, komşuluk filtresi için `𝓝 x` ve sürekli dönüşüm için `Continuous f` yazar. Lean alıştırmaları her adın ne anlama geldiğini söyler. “N3, Kısım 2.3” gibi bir gönderme, N3'ün bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1-3, uzayları ve dönüşümleri verir. Bir topolojinin aksiyomlarını beş denk biçimde ifade eder, sürekli dönüşümleri ve homeomorfizmaları tanımlar. Sonra eski uzaylardan alt uzaylar, çarpımlar ve bölüm uzayları olarak yeni uzaylar kurar; örnekler simit, Möbius şeridi ve projektif düzlemdir. Kesim II, Bölüm 4-7, uzayların özelliklerini inceler: bağlantılılık, kompaktlık, sayılabilirlik aksiyomları ve ayırma aksiyomları. Normal bir uzay üzerinde sürekli fonksiyonlar kuran iki teoremle, Urysohn lemması ve Tietze genişleme teoremiyle biter. Kesim III, Bölüm 8 ve 9, dizilerin yerine ağları ve filtreleri koyar, kompaktlığı ultrafiltrelerle karakterize eder ve Tychonoff teoremini ispatlar; teoremin başlıca kullanımı Stone-Čech kompaktlaştırmasıdır. Kesim IV, Bölüm 10-12, metrik uzaylara geri döner. Hangi uzayların metriklenebilir, hangilerinin tam metriklenebilir olduğunu ve bir sürekli dönüşümler uzayının hangi topolojiye sahip olması gerektiğini sorar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Dönüm noktasına, Tychonoff teoremine giden yol: Bölüm 1-3 ve 5, sonra Bölüm 8 ve 9.
- Manifoldlara ve cebirsel topolojiye (G4 ve G5) giden yol: Bölüm 1-7, sonra Kısım 10.1, 10.2 ve 10.4 ve Kısım 12.4.
- Ölçüye ve fonksiyonel analize (N6 ve N7) giden yol: Bölüm 1-3, Bölüm 5-7, Bölüm 9 ve Bölüm 11 ile 12.
- Metrik uzayları iyi bilen bir okur için yol: Bölüm 1-3 hızlıca, sonra Bölüm 6-12.
