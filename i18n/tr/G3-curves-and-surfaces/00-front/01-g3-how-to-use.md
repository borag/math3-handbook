---
title: Bu kitap nasıl kullanılır
source: content/G3-curves-and-surfaces/00-front/01-g3-how-to-use.md
source_hash: "44424e53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dünya'nın hiçbir düz haritası bütün uzaklıkları korumaz. Mercator'un haritası açıları korur ve Grönland'ı Afrika'nın boyutuna çıkarır, Arşimet'in haritası ise alanları korur ve kutuplara yakın şekilleri ezer. Gauss 1827'de her haritanın bir bakımdan başarısız olması gerektiğini ispatladı. Bir yüzeyde yaşayan bir yaratık her noktada bir sayı ölçebilir: Gauss eğriliği. Uzaklıkları koruyan bir harita bu sayıyı da korur, oysa kürede ve düzlemde bu sayının değerleri farklıdır. N2 Çok Değişkenli Analiz size eğrileri ve yüzeyleri, aralıklardan ve dikdörtgenlerden uzaya giden dönüşümler olarak ve bunların uzunluklarını ve alanlarını nasıl ölçeceğinizi öğretti. Bu kitap onların biçimini inceler: bir eğri nasıl bükülür ve burulur, bir yüzey nasıl eğrilir. Bir yüzeyin sakinlerinin yüzeyin hangi özelliklerini algılayabileceğini ve kapalı bir yüzeyin eğriliğinin delik sayısına nasıl bağlı olduğunu sorar. Kitap Gauss-Bonnet teoremiyle biter: kompakt yönlendirilmiş bir yüzey için Gauss eğriliğinin integrali, Euler karakteristiğinin $2\pi$ katıdır. @fig:g3-chapter-graph içindeki resim on iki bölümü ve bölümlerin birbirine nasıl dayandığını gösterir.

::: figure fig:g3-chapter-graph {fig=g3-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla ve kesimlere göre renklendirilmiş olarak. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi doğrudan kullandığını söyler. Orta sıra bir yüzeyin formlarını Bölüm 3'ten Bölüm 6'ya kadar kurar, alt sıra ise Theorema Egregium'dan global Gauss-Bonnet teoremine ve sabit eğrilikli yüzeylere uzanır.
:::

## Neden okumalı

Eğrilik, biçimin dilidir. Mühendisler hızları belirlemek için bir yolun ve bir ray hattının eğriliğini, gerilmesini hesaplamak için bir kirişin eğriliğini kullanır. Grafik programları, oyunların ve filmlerin yüzeylerini üçgenlerden oluşan bir ağın eğriliğiyle yumuşatır ve sıkıştırır. Jeodezik bir geminin ya da bir uçağın rotasıdır. Bir Foucault sarkacının bir günde dönmesi ise bir eğriliğin integralidir. Sabun filmleri minimal yüzeylerdir ve hücrelerin ve birçok çatının biçimi bunlardan gelir. Matematikte bu kitap, bu kitaptaki yüzeylerin her boyutlu manifoldlara dönüştüğü G8 Riemann Geometrisi'ne giden ilk adımdır. Aynı zamanda, yer çekiminin uzayın ve zamanın eğriliği olduğu genel görelilik teorisine de ilk adımdır.

N2, eğrilerin temel teoremini bir açıklamada ifade etti ve dört tepe noktası teoremini zor bir alıştırmaya bıraktı. Bu kitap ikisini de metinde ispatlar. Ayrıca izoperimetrik eşitsizliği (Bölüm 2), Theorema Egregium'u (Bölüm 7) ve uzayda sabit negatif eğrilikli hiçbir tam yüzeyin bulunmadığını söyleyen Hilbert teoremini (Bölüm 12) ispatlar.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir eğrinin eğriliğini ve burulmasını herhangi bir parametrede hesaplamak ve bir eğriyi eğriliğinden ve burulmasından yeniden kurmak;
- kapalı bir düzlem eğrisinin dönme indeksini hesaplamak ve dönen teğetler teoremini, izoperimetrik eşitsizliği ve dört tepe noktası teoremini ispatlamak;
- bir seviye kümesinin ya da bir grafiğin regüler bir yüzey olduğunu ispatlamak, teğet düzlemlerini bulmak ve yönlendirilebilir olup olmadığına karar vermek;
- bir yüzeyin birinci temel formunu ve onunla uzunlukları, açıları ve alanları hesaplamak, izometrileri ve konform dönüşümleri tanımak;
- şekil operatörünü, asli eğrilikleri ve doğrultuları, Gauss eğriliğini ve ortalama eğriliği hesaplamak;
- Theorema Egregium'u ispatlamak ve Gauss eğriliğini yalnızca birinci temel formdan hesaplamak;
- jeodezik denklemlerini yazıp çözmek, Clairaut bağıntısını kullanmak ve jeodeziklerin yerel olarak en kısa eğriler olduğunu ispatlamak;
- yerel ve global Gauss-Bonnet teoremlerini ispatlamak ve onları jeodezik üçgenler, paralel taşıma ve vektör alanlarının sıfırları için kullanmak;
- minimal yüzeyleri tanımak ve onları Weierstrass-Enneper formüllerinden kurmak;
- kürelerle ilgili Liebmann teoremini ve sabit negatif eğrilikli yüzeylerle ilgili Hilbert teoremini ispatlamak.

## Bu kitap kimler için

Kitap, N2 Çok Değişkenli Analiz'i ve A2 İleri Doğrusal Cebir'i bitirmiş üniversite ikinci sınıf öğrencileri içindir. Fizikte, mühendislikte ve bilgisayar grafiklerinde kullanılan geometriyi isteyen, kendi kendine öğrenen yetişkinler için de yazılmıştır. Kitabı bir arkadaş grubuyla okuyabilirsiniz: her kısmın resimleri ve hesapları birlikte paylaşmak ve kontrol etmek için uygundur.

N2'den eğrileri anlatan Bölüm 3'e ve türevleri, Hesse matrisini, ters fonksiyon ve kapalı fonksiyon teoremlerini anlatan Bölüm 4-8'e ihtiyacınız var. N2'nin eğrisel integralleri, dolanım sayılarını ve Green teoremini anlatan Bölüm 12 ve 13'üne ve parametrize yüzeyleri anlatan Bölüm 14'üne de ihtiyacınız var. A1 Doğrusal Cebir'den iç çarpımı ve vektörel çarpımı (Bölüm 1), determinantları (Bölüm 7), ortogonal matrisleri (Bölüm 10) ve simetrik matrisler için spektral teoremi (Bölüm 12) bilmeniz gerekir. A2'den öz-eşlenik operatörleri (Kısım 8.6) ve çift doğrusal formları ve kuadratik formları (Bölüm 10) bilmeniz gerekir. Bu kitap bu konuları yeniden öğretmez. Her bölüm, kullandığı sonuçları bir kaynakla birlikte hatırlatan kısa bir paragrafla başlar ve sonra konuya geçer.

Önce @sec:g3-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten N2, A1 ya da A2 kısmının adını verir. Böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bu kitabın ve önceki kitapların, bölümün kullandığı bölümleri.
4. Kısımlar. Her kısım, bir formülden hesaplanmış bir eğri ya da yüzey resmiyle başlar, sonra tanımları, tam ispatlı teoremleri ve daha fazla örneği verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Bazı kısımlar, Go dilinde yazılmış bir programla birlikte bir algoritma verir. Programlar kitabın kaynağındaki `examples/G3` klasöründedir ve onları kontrol eden testlerle birliktedir. Bir eğrinin Frenet çatısını hesaplarlar, bir eğriyi eğriliğinden yeniden kurarlar ve kapalı bir eğrinin dönme indeksini bulurlar. Ayrıca yüzey ağları kurarlar, asli eğrilikleri ve Gauss eğriliğini hesaplarlar, jeodezik denklemlerini çözerler ve kapalı bir ağın açı eksikliklerini toplarlar.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları özgün makalelerden alınmıştır. Her alıştırmanın bölümün sonunda bir çözümü ya da ipucu vardır.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Kitabın bazı teoremleri, serinin Lean kütüphanesinde, bir ispatın her adımını kontrol eden bir bilgisayar programı olan Lean ile de ispatlanmıştır ve her bölümde Lean ile bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean'i nasıl okuyacağınızı öğretir. Lean kütüphanesi Mathlib'de henüz bir yüzeyin eğriliği yoktur, bu yüzden bu kitaptaki teoremlerin çoğunun henüz biçimsel bir ispatı yoktur.

## Nasıl okunmalı

Resmi çizin. Bir ispatı okumadan önce, önermedeki eğriyi ya da yüzeyi çizin ya da bir bilgisayara formülünden çizdirin. Sonra ispatın kullandığı vektörleri işaretleyin: teğeti, normali, asli doğrultuları. Sonra teoremin niceliğini iki örnek üzerinde, bir küre ve bir eyer üzerinde hesaplayın ve önermenin onlar için ne söylediğine bakın. Kitabın şekillerinin çoğu bu tür resimlerdir ve helis, küre, silindir, simit, eyer ve katenoit birçok kez karşınıza çıkar.

Bu kitaptaki hesapların birçoğu uzundur ve işaret hatası yapmak kolaydır. Her sonucu, bütün eğriliklerin bilindiği $r$ yarıçaplı küre üzerinde kontrol edin. Bir bilgisayar cebir programı ya da kitabın Go programları cebiri kontrol edebilir, ama ilk örnekleri elle yapın.

## Gösterim

Kitap eğriler için N2'nin gösterimini kullanır. Bir eğri $\boldsymbol{\alpha}$ ya da $\boldsymbol{\beta}$'dır, $s$ yay uzunluğudur, $\mathbf{T}$, $\mathbf{N}$ ve $\mathbf{B}$ teğet, asal normal ve binormaldir, $\kappa$ ve $\tau$ eğrilik ve burulmadır. Bölüm 2 bir düzlem eğrisinin işaretli eğriliği için $\kappa_s$ yazar. Bir yüzey $S$'dir ve bir parametrizasyon $(u, v)$ koordinatlı $\mathbf{x}\colon U \to S$'dir, kısmi türevleri $\mathbf{x}_u$ ve $\mathbf{x}_v$'dir. $p$ noktasındaki teğet düzlem $T_pS$'dir ve birim normal $N$'dir. Bağlam, bir yüzeyin normalini bir eğrinin asal normali $\mathbf{N}$'den ayırır.

Yeni semboller şunlardır. Bölüm 4 birinci temel form için $I$ yazar, katsayıları $E$, $F$ ve $G$'dir. Bölüm 5, Gauss dönüşümünün diferansiyeli için $dN_p$, katsayıları $e$, $f$ ve $g$ olan ikinci temel form için $II$, normal eğrilik için $k_n$ ve asli eğrilikler için $k_1 \ge k_2$ yazar. Bölüm 6 Gauss eğriliği için $K$, ortalama eğrilik için $H$ yazar. Bölüm 7 Christoffel sembolleri için $\Gamma^k_{ij}$ yazar. Bölüm 8, bir $w$ vektör alanının bir eğri boyunca kovaryant türevi için $Dw/dt$, jeodezik eğrilik için $\kappa_g$ ve üstel dönüşüm için $\exp_p$ yazar. Bölüm 10 Euler karakteristiği için $\chi(S)$, cins için $g$ yazar. Bağlam, cinsi ikinci formun $g$ katsayısından ayırır. “N2, Kısım 3.5” gibi bir gönderme N2'nin bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1 ve 2, eğrileri inceler. Bölüm 1, eğriliğin ve burulmanın bir uzay eğrisini bir rijit hareket farkıyla belirlediğini ispatlar. Bölüm 2 kapalı düzlem eğrilerini bir bütün olarak inceler: dönme indekslerini, izoperimetrik eşitsizliği ve dört tepe noktası teoremini. Kesim II, Bölüm 3-6, regüler yüzeyleri ve teğet düzlemlerini tanımlar ve üzerlerinde uzunlukları ve alanları birinci temel formla ölçer. Sonra nasıl büküldüklerini Gauss dönüşümüyle, ikinci temel formla ve Gauss eğriliği ile ortalama eğrilikle ölçer. Kesim III, Bölüm 7-10, bir yüzeyin sakinlerinin görebildiği geometriyi inceler: Theorema Egregium'u, jeodezikleri, paralel taşımayı ve Gauss-Bonnet teoremini. Sonuncuyu önce küçük bir bölge için, sonra bütün bir kompakt yüzey için ispatlar. Kesim IV, Bölüm 11 ve 12, iki yüzey ailesini inceler: sabun filmlerinin oluşturduğu minimal yüzeyleri ve psödoküre, hiperbolik düzlem ve Hilbert teoremiyle birlikte sabit eğrilikli yüzeyleri.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Bir dönemlik çekirdek yol: Bölüm 1 ve 3-10.
- Dönüm noktasına giden kısa yol: Bölüm 3-7, Kısım 8.1-8.3, Kısım 2.3 ve Bölüm 9 ve 10.
- G26 Dışbükey Geometri'ye ve olimpiyat geometrisine giden düzlem yolu: Bölüm 1 ve 2.
- G8 Riemann Geometrisi'ne giden yol: Bölüm 3-10 ve 12.
- Ağlara ve bilgisayar grafiklerine giden hesaplama yolu: Kısım 1.7, 2.7, 3.7, 6.7, 8.8, 10.7 ve 11.6; her biri, kendi bölümünde kendinden önceki kısımlardan sonra okunur.
