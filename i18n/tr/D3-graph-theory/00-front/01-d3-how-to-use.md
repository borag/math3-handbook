---
title: Bu kitap nasıl kullanılır
source: content/D3-graph-theory/00-front/01-d3-how-to-use.md
source_hash: "c2fca97a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Petersen çizgesinin 10 köşesi ve 15 ayrıtı vardır ve her köşenin üç komşusu vardır. Bütün köşelerinden geçen bir döngüsü yoktur, ayrıtları için dört renk gerekir ve düzlemde kesişmeden çizilemez. Bu üç olgunun her birinin kısa bir ispatı vardır ve her biri bu kitaptaki bir teoremin ilk durumudur. D1 Ayrık Matematik size çizgeleri, ağaçları, eşlemeleri, boyamaları ve düzlem çizgelerini öğretti. Konunun ana teoremlerinden bazılarını ispatsız verdi. Bu kitap onları ispatlar, sonra bağlantılılığa, listelerden boyamalara, ekstremal çizgelere, yönlü çizgelere ve çizgelerin özdeğerlerine geçer. Kitap, Kuratowski teoremiyle biter: bir çizge ancak ve ancak $K_5$ ya da $K_{3,3}$ çizgesinin hiçbir altbölüntüsünü içermiyorsa düzlemseldir. @fig:d3-chapter-graph içindeki resim, on iki bölümü ve bölümlerin birbirine nasıl dayandığını gösteriyor.

::: figure fig:d3-chapter-graph {fig=d3-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, kesimlere göre renklendirilmiş. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi doğrudan kullandığını söyler. Orta sıra bağlantılılık, eşleme ve boyama bölümlerini içerir ve bunlar Bölüm 12'deki Kuratowski teoremine götürür. Üst sıra, Hamilton döngülerinden ve yönlü çizgelerden bir çizgenin matrislerine gider.
:::

## Neden okumalı

Çizgeler yol, bilgisayar, molekül, insan ve görev ağlarını modeller. Bir ağ hakkındaki soru çoğu zaman bir çizge hakkında sorudur. Ağ dağılmadan önce kaç bağlantı bozulabilir? Düğümleri nasıl eşleriz, çakışan görevleri nasıl planlarız, ağı kesişme olmadan nasıl çizeriz? Bu kitabın teoremleri bu tür soruları kesin olarak yanıtlar ve ispatlarının birçoğu aynı zamanda algoritmadır. Kitap sizi D4 Olasılıksal Yöntem, D7 Ekstremal Kombinatorik, D10 Yapısal Çizge Teorisi ve D12 Algoritmalar kitaplarına hazırlar. Ayrıca D13 Kısmi Sıralamalar, Kafesler ve Matroidler, D22 Spektral Çizge Teorisi ve Genişleticiler ve C7 Kombinatoryal Optimizasyon kitaplarına da hazırlar.

D1 beş teoremi ispatsız verir ve bu kitap hepsini ispatlar. Bunlar mükemmel eşlemeler için Tutte teoremi (Bölüm 2), Brooks teoremi (Bölüm 5), Vizing teoremi (Bölüm 6), matris-ağaç teoremi (Bölüm 10) ve Kuratowski teoremidir (Bölüm 12).

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir çizgenin bloklarını ve kesim köşelerini bulmak, 2-bağlantılı bir çizgenin kulak ayrışımını kurmak ve Menger teoremini köşe ve ayrıt biçimlerinde ispatlamak;
- Tutte teoremini ve Tutte-Berge formülünü ispatlamak, bir çizgenin Gallai-Edmonds ayrışımını bulmak ve Edmonds'ın çiçek algoritmasını elle çalıştırmak;
- 1-faktörler ve 2-faktörler için Petersen teoremlerini ispatlamak ve bir çizgenin $f$-faktörü olup olmadığını Tutte indirgemesiyle test etmek;
- bir çizgenin Hamilton döngüsü olduğunu Ore, Bondy ve Chvátal, Chvátal ve Erdős koşullarıyla ispatlamak ve olmadığını dayanıklılıkla ya da Grinberg formülüyle ispatlamak;
- Brooks teoremini ispatlamak, üçgensiz ve kromatik sayısı büyük çizgeler kurmak ve kritik çizgelerin yapısını kullanmak;
- ayrıt boyamaları üzerine Kőnig ve Vizing teoremlerini ispatlamak ve bir çizgenin ayrıtlarını Misra-Gries algoritmasıyla $\Delta + 1$ renkle boyamak;
- her düzlemsel çizgenin beş renkli herhangi listelerden boyanabildiğini ve iki parçalı bir çizgenin ayrıtlarının $\Delta$ renkli herhangi listelerden boyanabildiğini ispatlamak;
- Mantel ve Turán teoremlerini dört yolla ispatlamak ve 4-döngüsü olmayan bir çizgenin ayrıt sayısını sınırlamak;
- yönlü çizgelerle, güçlü bileşenlerle ve turnuvalarla çalışmak ve Rédei, Camion, Landau ile Gallai ve Roy teoremlerini ispatlamak;
- kapsayan ağaçları bir determinantla saymak, mükemmel eşleme olup olmadığını rastgele bir determinantla test etmek ve kromatik sayıyı ve bağımsızlık sayısını özdeğerlerle sınırlamak;
- güçlü düzenli bir çizgenin özdeğerlerini parametrelerinden hesaplamak ve Hoffman-Singleton teoremini ve dostluk teoremini ispatlamak;
- Kuratowski teoremini ispatlamak, bir çizgenin düzlemselliğini test etmek, 3-bağlantılı bir düzlemsel çizgeyi dışbükey yüzlerle çizmek ve başka yüzeylerdeki çizgeler için Heawood sınırını ispatlamak.

## Bu kitap kimler için

Kitap, D1 Ayrık Matematik ve A1 Doğrusal Cebir kitaplarını bitirmiş, üniversitenin ikinci yılındaki öğrenciler içindir. Ayrıca bilgisayar bilimlerinin, yöneylem araştırmasının ve kombinatoriğin kullandığı çizge teorisini kendi başına öğrenmek isteyen yetişkinler içindir. D11 Olimpiyat Kombinatoriği kitabını bitirmiş olimpiyat öğrencileri, oradaki çizge problemlerinin arkasındaki teoriyi burada bulur.

D1'in Bölüm 9-13'ü gerekir. Bu bölümler çizgeleri ve dereceleri, yürüyüşleri ve bağlantılılığı, Euler ve Hamilton döngülerini, ağaçları, eşlemeleri, boyamaları ve düzlem çizgelerini öğretir. Beklenen değer ve olasılıksal yöntem için D1'in Kısım 15.4 ve Kısım 15.7'si gerekir; Bölüm 5 ve Bölüm 10 bunları birer kez kullanır. A1'in Bölüm 3, 7, 8 ve 12'si ile Kısım 9.3'ü gerekir: matrisler ve yürüyüşler, determinantlar, özdeğerler, simetrik matrisler için spektral teorem ve bir çizgenin Laplace matrisi. Bölüm 10 ve 11 bunları kullanır; kitabın geri kalanına yalnızca Kısım 3.8 gerekir. Tümevarımla ve çelişkiyle ispat ve denklikler için F1 İspatlar kitabı gerekir. Bu kitap bu konuları yeniden öğretmez. Her bölüm, D1 ve A1'den kullandığı sonuçları bir göndermeyle birlikte hatırlatan kısa bir paragrafla başlar ve sonra devam eder.

Önce @sec:d3-are-you-ready kısmındaki testi çözün. Yaklaşık 45 dakika sürer. Her cevap, o becerinin öğretildiği D1 ya da A1 kısmını belirtir; yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım küçük bir çizgenin resmiyle başlar, sonra tanımları, tam ispatlı teoremleri ve daha fazla örneği verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Birçok kısım, Go dilinde bir programla birlikte bir algoritma verir. Programlar kitabın kaynağındaki `examples/D3` klasöründedir ve onları kontrol eden testlerle birliktedir. Programlar blokları, ayrık yolları, en büyük eşlemeleri, faktörleri, Hamilton döngülerini, köşe ve ayrıt boyamalarını, güçlü bileşenleri, kapsayan ağaç sayısını, özdeğerleri ve düzlem çizimlerini bulur. `examples/D1/graphs` içindeki çizge tipini kullanırlar.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her alıştırmanın bölümün sonunda bir çözümü ya da ipucu vardır.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Kitabın teoremlerinin birçoğu, serinin Lean kütüphanesinde Lean ile de ispatlanmıştır; Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir. Bu kitabın Bölüm 12'si, ispatı böyle bir programla denetlenmiş dört renk teoremiyle biter.

## Nasıl okunur

Çizgeyi çizin. Bir ispatı okumadan önce teoremin, köşe sayısı 5 ile 10 arasında olan küçük bir örneğini çizin ve önermeyi onun üzerinde test edin. Sonra teoremin bir varsayımını sağlamayan bir çizge çizin ve önermenin nerede bozulduğunu görün. Kitabın resimlerinin çoğu böyle örneklerdir; Petersen çizgesi, $K_5$, $K_{3,3}$ ve küp birçok kez karşınıza çıkar.

Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Bu kitaptaki birçok ispat uç bir nesneyi (en uzun bir yol, en büyük bir eşleme, en çok ayrıtlı bir çizge) alır ve bu nesnenin istenen özellikte olduğunu gösterir. Bir ispatı okuduktan sonra kitabı kapatın ve onu kendi sözlerinizle yeniden yazın.

Bir sanıyı bütün küçük çizgelerde test etmek için bilgisayar yararlıdır. Kitabın Go programları, içindeki teoremlerin çoğu için bunu yapar. Önce küçük durumları elle yapın.

## Gösterim

Kitap D1'in gösterimini kullanır. Bir $G$ çizgesinin köşe kümesi $V(G)$, ayrıt kümesi $E(G)$ ile gösterilir; $n$ köşesi ve $m$ ayrıtı vardır. Uç köşeleri $u$ ve $v$ olan ayrıt $uv$ ile gösterilir. Bir $v$ köşesinin derecesi $\deg(v)$ ile gösterilir; $\delta(G)$ ve $\Delta(G)$ en küçük ve en büyük derecedir. $\omega(G)$, $\alpha(G)$, $\chi(G)$ ve $\chi'(G)$ sayıları sırasıyla klik sayısı, bağımsızlık sayısı, kromatik sayı ve kromatik indekstir; $\nu(G)$ en büyük bir eşlemenin büyüklüğüdür. Bir $S$ köşe kümesi için $G - S$ bu köşeler silinince kalan çizge, $G[S]$ ise onların ürettiği alt çizgedir. Bir $H$ çizgesinin tek bileşenlerinin, yani köşe sayısı tek sayı olan bileşenlerinin sayısı $\operatorname{odd}(H)$ ile gösterilir.

Yeni semboller şunlardır. Bölüm 1, bağlantılılık ve ayrıt bağlantılılığı için $\kappa(G)$ ve $\kappa'(G)$, bir daraltma için $G/e$, yönlü çizgenin bir köşesinin çıkış ve giriş dereceleri için $\deg^+(v)$ ve $\deg^-(v)$ yazar. Bölüm 4 dayanıklılık için $t(G)$ yazar. Bölüm 5 kromatik polinom için $P(G, k)$ yazar; Bölüm 7 seçim sayısı ve liste kromatik indeksi için $\operatorname{ch}(G)$ ve $\operatorname{ch}'(G)$ yazar. Bölüm 8 ekstremal sayı için $\operatorname{ex}(n, H)$, $t_r(n)$ ayrıtlı Turán çizgesi için $T_r(n)$ yazar. Bölüm 10 A1'in matrislerini kullanır: komşuluk matrisi için $A$, derecelerin köşegen matrisi için $D$, Laplace matrisi için $L = D - A$ ve bir yönlendirmenin geliş matrisi için $B$. $A$'nın özdeğerleri için $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n$, $L$'nin özdeğerleri için $0 = \mu_1 \le \mu_2 \le \dots \le \mu_n$, kapsayan ağaç sayısı için $\tau(G)$ yazar. Bölüm 11 güçlü düzenli bir çizgenin parametreleri için $(n, k, a, c)$ yazar. “D1, Kısım 12.2” gibi bir gönderme D1'in bir kısmını gösterir.

## Beş kesim

Kesim I, Bölüm 1 ile 3 arası, bağlantılılığı ve eşlemeleri inceler: blokları ve kulak ayrışımlarını, Menger teoremini, Gallai-Edmonds ayrışımıyla birlikte Tutte teoremini ve çiçek algoritmasını, bir çizgenin faktörlerini. Kesim II, Bölüm 4 ile 7 arası, döngüleri ve boyamaları inceler: Hamilton döngülerini, köşe ve ayrıt boyamalarını ve listelerden boyamaları. Kesim III, Bölüm 8 ve 9, verilen bir alt çizgeyi içermeyen en büyük çizgeleri ve turnuvalarla birlikte yönlü çizgeleri inceler. Kesim IV, Bölüm 10 ve 11, bir çizge hakkındaki olguları matrislerinden ve bu matrislerin özdeğerlerinden okur ve güçlü düzenli çizgeleri inceler. Kesim V, Bölüm 12, Kuratowski teoremini ispatlar, düzlemselliği test eder, başka yüzeylerdeki çizgeleri inceler ve dört renk teoremiyle ve onun biçimsel ispatıyla biter.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Bir dönemlik çekirdek yol: Bölüm 1, 2, 4, 5, 6 ve 12, Kısım 8.1 ve 8.2 ve Kısım 10.1 ve 10.2 ile birlikte.
- D10 Yapısal Çizge Teorisi'ne giden yapısal yol: Bölüm 1 ile 5 arası ve Bölüm 12.
- Boyama yolu: Kısım 1.1 ile 1.4 arası, sonra Bölüm 5, 6, 7 ve 12.
- D4 Olasılıksal Yöntem ve D7 Ekstremal Kombinatorik'e giden ekstremal yol: Kısım 1.7, sonra Bölüm 5, 8 ve 10.
- D22 Spektral Çizge Teorisi ve Genişleticiler ile D6 Cebirsel Kombinatorik'e giden cebirsel yol: Kısım 1.1, Kısım 2.1 ile 2.3 arası ve Kısım 9.1 ve 9.2, sonra Bölüm 10 ve 11.
- D12 Algoritmalar ve C7 Kombinatoryal Optimizasyon'a giden algoritmalar yolu: Bölüm 1, 2, 6 ve 9, Kısım 4.6, 10.2, 10.4 ve 12.5 ve Go programlarıyla birlikte.
- D11 Olimpiyat Kombinatoriği'nden sonra olimpiyat yolu: Kısım 1.1 ile 1.3 arası ve Kısım 3.1 ile 3.3 arası, sonra Bölüm 4, 8 ve 9.
