---
title: Bu kitap nasıl kullanılır
source: content/D2-combinatorics/00-front/01-d2-how-to-use.md
source_hash: "468fb03d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(0, 0)$ noktasından $(4, 4)$ noktasına doğuya ve kuzeye adımlarla, köşegenin üstüne çıkmadan yürümenin 14 yolu vardır. İki renkten dört boncuklu 6 kolye vardır; bir çevirmeyle birbirinden elde edilen iki kolye aynı sayılır. 200'ün bölüntülerinin sayısı $3\,972\,999\,029\,388$'dir ve kısa bir program bu sayıyı Euler'in bir teoreminden saniyenin küçük bir kesrinde bulur. D1 Ayrık Matematik size saymayı öğretti. Bu kitap, yapısı olan nesne ailelerini sayan yöntemleri öğretir: eşlemeler ve involüsyonlar, determinantlar, bir dil olarak üreteç fonksiyonlar, kısmi sıralamalar ve simetri. Son bölümü bir kuvvet serisinin tersini alır, bununla ağaçları sayar ve Cayley formülünü ikinci kez ispatlar. @fig:d2-chapter-graph içindeki resim, on iki bölümü ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:d2-chapter-graph {fig=d2-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, kesimlerine göre renklendirilmiş olarak. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi doğrudan kullandığını söyler. Üst satırlarda eşleme yöntemlerinin ve cebirin bölümleri, alt satırda üreteç fonksiyonların ve asimptotiğin bölümleri vardır. Bölüm 10 iki satırı da kullanır.
:::

## Neden okumalı

Yeni bir nesne ailesi hakkında öğrendiğiniz ilk olgu çoğu zaman bir sayıdır ve bir sayımın iyi bir ispatı çoğu zaman nesneleri de açıklar. Aynı birkaç yöntem kafes yollarını, bir altıgenin döşemelerini, permütasyonları inversiyonlarına göre, sayıların bölüntülerini, bir örüntüden kaçınan kelimeleri, ağaçları ve çizgeleri ve simetri farkıyla boyamaları sayar. Algoritmaların analizi, istatistiksel fizik, kodlar teorisi ve temsil teorisi bu yöntemleri her gün kullanır. Kitap sizi D5 Kodlama Teorisi, D6 Cebirsel Kombinatorik ve D13 Kısmi Sıralı Kümeler, Kafesler ve Matroidler kitaplarına da hazırlar.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- bir özdeşliği bir eşlemeyle ya da işaret değiştiren bir involüsyonla ispatlamak, bir içerme ve dışlama sayımını ya da bir determinantı sabit noktaların sayımı olarak okumak;
- kesişmeyen yol ailelerini Lindström-Gessel-Viennot lemmasıyla bir determinant ile saymak; örnekler düzlem bölüntüleri ve eşkenar dörtgen döşemeleridir;
- permütasyonlar üzerinde inversiyonların, inişlerin ve majör indeksin dağılımını hesaplamak ve inversiyonlarla majör indeksin dağılımlarının aynı olduğunu söyleyen MacMahon teoremini ispatlamak;
- q-analoglarla hesap yapmak, sonlu bir cisim üzerindeki bir vektör uzayının alt uzaylarını saymak ve bir Gauss binom katsayısını bir kutudaki bölüntülerin sayısı olarak okumak;
- Euler'in beşgen sayı teoremini Franklin involüsyonuyla ve Jacobi üçlü çarpımıyla ispatlamak ve bunları bölüntülerin sayısını hızlı hesaplamak için kullanmak;
- bir sayma problemini bir transfer matrisiyle ya da bir sonlu otomatla çözmek ve büyüme hızını en büyük özdeğerden okumak;
- bir nesne sınıfını sembolik yöntemle, etiketsiz ve etiketli nesneler için, üreteç fonksiyonu için bir denkleme çevirmek ve üstel formülü kullanmak;
- bir kısmi sıralamanın Möbius fonksiyonunu hesaplamak ve kümeler, bölenler, alt uzaylar ve küme bölüntüleri üzerinde Möbius ters çevirmesini kullanmak;
- nesneleri simetri farkıyla Burnside lemması ve Pólya teoremiyle saymak;
- bir üreteç fonksiyonun katsayılarını kutuplarından, eyer noktası sınırıyla ve tekillik analizinin ilk kurallarıyla tahmin etmek;
- bir kuvvet serisinin tersini Lagrange ters çevirme formülüyle bulmak ve bununla düzlem ağaçlarını, etiketli ağaçları ve ormanları ve dereceleri verilmiş ağaçları saymak.

## Bu kitap kimler için

Kitap, D1 Ayrık Matematik ve A1 Doğrusal Cebir kitaplarını bitirmiş, üniversitenin ikinci yılındaki öğrenciler içindir. Kendi başına öğrenen ve bilgisayar biliminin ve cebirin kullandığı kombinatoriği isteyen yetişkinler için de yazılmıştır. D11 Olimpiyat Kombinatoriği kitabını bitirmiş olimpiyat öğrencileri, oradaki birçok hilenin arkasındaki teoriyi burada bulur.

D1'in Bölüm 1-8'i ve Bölüm 11'i gerekir. Bu bölümler sayma ilkelerini, binom katsayılarını ve kafes yollarını, içerme ve dışlamayı, indirgeme bağıntılarını ve üreteç fonksiyonları öğretir. Catalan sayılarını, tam sayı ve küme bölüntülerini, Stirling sayılarını ve Cayley formülüyle ağaçları da öğretir. A1'in Bölüm 3, 4, 7 ve 8'i gerekir: matrisler ve kuvvetleri, vektör uzayları, bir permütasyonun işaretiyle determinantlar ve özdeğerler. Tümevarımla ispat ve kümeler, fonksiyonlar ve bağıntılar için F1 İspatlar gerekir. Bu kitap bu konuları yeniden öğretmez. Her bölüm, kullandığı D1 ve A1 sonuçlarını kaynağıyla hatırlatan kısa bir paragrafla başlar ve sonra devam eder.

Önce @sec:d2-are-you-ready kısmındaki testi çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten D1 ya da A1 kısmının adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün kısımları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım küçük bir durumun bir resmiyle ya da sayımıyla başlar, sonra tanımları, tam ispatlarıyla teoremleri ve başka örnekleri verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Birçok kısım, Go dilinde bir programla birlikte bir algoritma verir. Programlar, kitabın kaynağındaki `examples/D2` klasöründedir ve onları kontrol eden testlerle birliktedir. Programlar permütasyon istatistiklerini, Gauss binom katsayılarını, bölüntülerin sayısını, transfer matrislerini, kuvvet serilerini ve bileşkelerini, Möbius fonksiyonlarını, devir indekslerini ve Lagrange ters çevirmesinin verdiği katsayıları hesaplar.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı kısımlar, “Bağlantı: N1” gibi başka bir kitabın işaretini taşır. Bu Bağlantı kısımları, N1 Analiz kitabındaki analizi ya da P1 Olasılık kitabındaki olasılığı kullanır; bu kitabın onlara ihtiyacı yoktur. Seriler karmaşık ya da gerçek bir değişkenin fonksiyonları olduğunda bir sonucun nereye vardığını gösterirler. Bölüm 11'de bunlardan üç tane vardır: yakınsaklık yarıçapı, eyer noktası ve tekillikler için. Bölüm 12'de rastgele ağaçlar üzerine bir tane vardır. Bir Bağlantı kısmını atlayabilirsiniz; işareti olmayan hiçbir kısım ona dayanmaz.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Kitabın teoremlerinin birçoğu, serinin Lean kütüphanesinde Lean ile de ispatlanmıştır; Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir.

## Nasıl okunmalı

Her sayımı küçük bir durumda kontrol edin. Bir formülün ispatını okumadan önce, $n = 3$ ya da $n = 4$ için nesneleri elle listeleyin ve karşılaştırın. Listeler kısadır ve ispatın neden işe yaradığını gösterir. Kitabın resimlerinin çoğu böyle bir liste çizer.

Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Bu kitaptaki birçok ispat bir eşlemedir ve bir eşlemeyi bulmak, onu izlemekten daha kolaydır. Bir ispatı okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Bir formülü $n$'nin birçok değeri için kontrol etmekte bilgisayar yararlıdır. Kitabın Go programları, kitaptaki dizilerin çoğunun ilk terimlerini hesaplar. Küçük durumları önce elle yapın.

## Gösterim

Kitap D1'in gösterimini kullanır. Bir formal kuvvet serisinin değişkeni $x$'tir ve $[x^n] F(x)$, $F(x)$ içinde $x^n$'nin katsayısıdır. Bir sıradan üreteç fonksiyon $A(x) = \sum a_n x^n$, bir üstel üreteç fonksiyon da $\hat{A}(x) = \sum a_n x^n / n!$ biçimindedir. Sembolik yöntemde bir nesne sınıfı el yazısı bir harfle, üreteç fonksiyonu da aynı harfin italiğiyle gösterilir: $\mathcal{A}$ ve $A(x)$ gibi. $z$ harfi karmaşık bir değişkendir ve yalnızca Bölüm 11'de ve Bağlantı kısımlarında görünür. $q$ harfi, Bölüm 4 ve 5'teki q-analogların değişkenidir; $u$ da iki değişkenli bir üreteç fonksiyonda ikinci bir parametreyi işaretler.

Bir permütasyon, tek satır gösteriminde bir $w = w_1 w_2 \cdots w_n$ kelimesidir; yani $w_i$, $i$'nin görüntüsüdür. Bölüm 8 ve 10, D1, Bölüm 8'deki devir gösterimini de kullanır. Bölüm 4, $[n]_q = 1 + q + \dots + q^{n-1}$ ifadesini, q-faktöriyeli ve Gauss binom katsayısını tanımlar. Bir kısmi sıralamanın Möbius fonksiyonu $\mu(s, t)$'dir ve Bölüm 9, sayı teorisinin $\mu(n)$ Möbius fonksiyonunun bölenlerin sıralamasında $\mu(1, n)$ olduğunu gösterir. “D1, Kısım 7.4” gibi bir gönderme, D1'in bir kısmını gösterir.

## Beş kesim

Kesim I, Bölüm 1 ve 2, eşleme yöntemlerini verir: eşlemeler, işaret değiştiren involüsyonlar ve involüsyon ilkesi ve kesişmeyen yolların bir determinantla sayılması. Kesim II, Bölüm 3-5, permütasyonlar ve kelimeler üzerindeki istatistikleri, bunların q-analoglarını ve Euler'in, Jacobi'nin ve Rogers ile Ramanujan'ın bölüntü özdeşliklerini inceler. Kesim III, Bölüm 6-8, üreteç fonksiyonları bir yöntem olarak kullanır: rasyonel fonksiyonlar ve transfer matrisleri, sonra etiketsiz ve etiketli nesneler için sembolik yöntem. Kesim IV, Bölüm 9 ve 10, sıra ve simetriyi ekler: Möbius fonksiyonlarıyla kısmi sıralamalar ve Burnside lemması ile Pólya teoremiyle simetri farkıyla sayma. Kesim V, Bölüm 11 ve 12, katsayıları tahmin eder ve kuvvet serilerinin tersini alır; ağaçların sayılmasıyla biter.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür. Kısım 10.6, Bölüm 10'un Kesim III'ü kullanan tek parçasıdır; bu yüzden Kesim III'ü içermeyen bir yol Kısım 10.5'te durur.

- Bir dönemlik çekirdek yol: Bölüm 1, 3, 6, 7, 8 ve 12, ayrıca Kısım 4.1-4.3, 5.1-5.3 ve 9.1-9.4.
- Üreteç fonksiyon yolu: Bölüm 1, 6, 7, 8, 11 ve 12.
- D6 Cebirsel Kombinatorik'e giden cebir yolu: Bölüm 1-5 ve 9, ayrıca Kısım 10.1-10.5.
- Algoritmaların analizine giden bilgisayar bilimi yolu: Bölüm 1, 3, 6, 7, 8, 11 ve 12, Go programlarıyla birlikte.
- D13 Kısmi Sıralı Kümeler, Kafesler ve Matroidler'e giden sıra yolu: Bölüm 1, Kısım 3.1 ve 3.2, Kısım 4.1-4.4, Bölüm 9 ve Kısım 10.1-10.5.
- D11 Olimpiyat Kombinatoriği'nden sonra olimpiyat yolu: Bölüm 1, 3, 4 ve 5, ayrıca Kısım 10.1-10.5.
