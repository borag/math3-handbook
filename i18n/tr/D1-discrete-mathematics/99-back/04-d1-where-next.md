---
title: Sonraki adım
source: content/D1-discrete-mathematics/99-back/04-d1-where-next.md
source_hash: "0946d96c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık dizilimleri, seçimleri ve bölüntüleri sayabilir, bir sayımı bir indirgeme bağıntısına ya da bir üreteç fonksiyona dönüştürüp çözebilirsiniz. Çizgeler, ağaçlar, eşlemeler ve boyamalar hakkındaki ilk teoremleri ve Ramsey teorisinin ilk teoremlerini ispatlayabilirsiniz. Sonlu uzaylarda olasılıkları ve beklenen değerleri hesaplayabilir, bir algoritmanın maliyetini O gösterimiyle ölçebilirsiniz. Bu beceriler birkaç yol açar. Aşağıdaki kitaplardan D2, D3, D11, P1 ve D12 yazılmıştır, D4'ün büyük bölümü yazılmıştır, son başlıktaki kitaplar ise henüz yazılmamıştır. Bu sayfa onların neleri ele alacağını söyler.

## D2 Kombinatorik

Bölüm 1 ile 8 arası; birebir eşlemelerle, içerme ve dışlamayla ve üreteç fonksiyonlarla, her seferinde tek bir problem sayarak ilerledi. D2 bu yöntemleri genelleştirir. Sembolik yöntem, bir nesne sınıfının betimini üreteç fonksiyonu için bir denkleme dönüştürür; üstel formül aynı şeyi etiketli nesneler için yapar. Bir kısmi sıralı küme üzerindeki Möbius ters çevirmesi, Bölüm 5'in içerme ve dışlamasını bir durum olarak içerir. Burnside lemması ve Pólya teoremi simetri farkıyla sayar; Lagrange ters çevirmesi ağaçları yeniden sayar ve @sec:cayley-formula kısmındaki Cayley formülünün ikinci bir ispatını verir. D2'nin Bölüm 11'i, bir üreteç fonksiyonun katsayılarını kutuplarından ve eyer noktalarından tahmin eder ve böylece bu kitabın Bölüm 16'sındaki asimptotiği sürdürür. D2, determinantlar ve transfer matrisi yöntemi için bu kitabın yanında A1 Doğrusal Cebir'i de gerektirir.

## D3 Çizge Teorisi

Bölüm 9 ile 13 arası, beş teoremi tam ispat vermeden ifade etti. D3 hepsini ispatlar. Mükemmel eşlemeler üzerine Tutte teoremi D3'ün Bölüm 2'sinde, Brooks teoremi Bölüm 5'inde, Vizing teoremi Bölüm 6'sındadır. Matris-ağaç teoremi Bölüm 10'da, Kuratowski teoremi Bölüm 12'dedir. D3 bu yolda ayrık yollar üzerine Menger teoremini, tam alt çizge içermeyen çizgeler üzerine Turán teoremini ve Thomassen'in, her düzlemsel çizgenin büyüklüğü 5 olan listelerden boyanabileceğini söyleyen teoremini ispatlar. Bir çizgenin yapısını matrislerinin özdeğerlerinden de okur. D3, bu kitabın yanında A1'i de gerektirir.

## D11 Olimpiyat Kombinatoriği

Bölüm 4'ün güvercin yuvası ilkesi, Bölüm 1'in iki yoldan sayması ve Bölüm 9'un çizgeleri, olimpiyat yarışmalarının da araçlarıdır. D11 sizi bunları, hangi araca gerek duyduğunu söylemeyen problemlerde kullanmaya alıştırır. Değişmezleri ve monovaryantları, ekstremal ilkeyi, boyama ve döşeme argümanlarını, kombinatoryal geometriyi ve oyunları ekler. D11 yalnızca bu kitabı gerektirir ve Bölüm 1 ile 15 arasını ve Bölüm 16'nın bir kısmını kullanır.

## P1 Olasılık

Bölüm 15, her olasılığın bir toplam olduğu sonlu uzaylarda çalıştı. P1 aynı aksiyomlardan başlar; sayılabilir ve sürekli uzaylara, klasik dağılımlara, büyük sayılar yasalarına ve merkezî limit teoremine geçer. Markov zincirleri bölümü, bu kitabın Bölüm 10'undaki yürüyüşleri ve Bölüm 6'sındaki indirgeme bağıntılarını kullanır; olasılık üreten fonksiyonlar ise Bölüm 7'nin, katsayıları olasılık olan üreteç fonksiyonlarıdır. P1, seriler ve integraller için bu kitabın yanında N1 Analiz'i de gerektirir.

## D12 Algoritmalar

Bölüm 16 sıralamanın ve Dijkstra algoritmasının maliyetini ölçtü ve ana teoremi basit biçimiyle ispatladı. D12 bunu asıl konu yapar. Böl ve yönet, açgözlü algoritmalar ve dinamik programlama genel yöntemlerini, hızlı algoritmaların arkasındaki veri yapılarını ve @sec:minimum-spanning-trees kısmının Kruskal algoritması için kullandığı birleştir-bul yapısını ele alır. Ağlardaki akışları, @sec:konig-theorem kısmındaki Kőnig teoremini özel durum olarak içeren bir teorem verir; son bölümleri ise hangi problemlerin hızlı bir algoritması olmadığını sorar. D12, rastgele seçimler yapan algoritmaların analizi için P1'den başlar, dolayısıyla ona P1 üzerinden ulaşırsınız.

## D4 Olasılıksal Yöntem

@sec:erdos-lower-bound kısmı, Ramsey sayıları için bir alt sınırı rastgele bir boyamayla ispatladı, @sec:probabilistic-method kısmı da bu yöntemin ilk adımlarını attı. D4 bunu birinci ve ikinci moment yöntemleriyle, değişikliklerle, rastgele çizgelerle ve Lovász yerel lemmasıyla bir araç hâline getirir. Sonraki bölümleri bağımlı rastgele seçimi, açığa çıkarma martingallerini, korelasyon eşitsizliklerini, Janson eşitsizliğini ve diskrepansı ele alır. Önce D3'ü ve P3 Olasılık Teorisi'ni gerektirir. On iki bölümünün onu yazılmıştır. Öteki ikisi derandomizasyonu ve eşikleri ele alacaktır.

## Daha sonra

D7 Ekstremal Kombinatorik D4'ten başlayacak ve Turán teoreminin D3'te yaptığı gibi, bir örüntünün mutlaka ortaya çıkmasından önce bir yapının kaç ayrıtı ya da kümesi olabileceğini soracak. D17 Ramsey Teorisi D7'yi izleyecek ve Bölüm 14'ü sürdürecek; oradaki @sec:schur kısmının Schur teoremi, sayılar için Ramsey türünden ilk teoremdi. D19 Tasarımlar ve Ayrışımlar, D7'yi ve D5'i gerektirecek.

D5 Kodlama Teorisi, D2'yi ve A5 Galois Teorisi'ni gerektirecek. Sonlu cisimler üzerinde Hamming, Reed-Solomon ve Reed-Muller kodlarını kuracak ve büyüklüklerine ilişkin sınırları sayarak ispatlayacak. D6 Cebirsel Kombinatorik, D2'yi ve A8 Sonlu Grupların Temsilleri'ni gerektirecek. Simetrik fonksiyonları ve RSK eşlemesini kuracak; bu eşlemede Bölüm 8'in bölüntüleri simetrik grupların temsillerini indisler.

D13 Kısmi Sıralı Kümeler, Kafesler ve Matroidler, D2'yi ve D3'ü gerektirecek. Bir çizgenin ormanları matroidin ilk örneğidir ve @sec:minimum-spanning-trees kısmındaki açgözlü algoritma, bir çizge üzerinde hangi nedenle işe yarıyorsa bir matroid üzerinde de aynı nedenle işe yarar. C7 Kombinatoryal Optimizasyon, C4 Optimizasyon'u, D3'ü ve D12'yi gerektirecek. Bölüm 12'deki Kőnig ve Hall teoremlerini, doğrusal programların dualitesinin durumları olarak ele alacak. D14 Hesaplama Karmaşıklığı, F5 Hesaplanabilirlik'i, D4'ü ve D12'yi gerektirecek ve dönüm noktası PCP teoremi olacak. D15 Rastgele Algoritmalar, D4'ü, D12'yi ve P4 Stokastik Süreçler'i gerektirecek ve rastgele seçimleri algoritma tasarımının bir yöntemi hâline getirecek. Bu öteki ön koşullardan A5, A8, C4 ve F5 yazılmıştır, P4 ise henüz yazılmamıştır.
