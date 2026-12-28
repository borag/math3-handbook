---
title: Bu kitap nasıl kullanılır
source: content/C7-combinatorial-optimization/00-front/01-c7-how-to-use.md
source_hash: "4fcc5649"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sekiz kasabayı on iki yol birleştiriyor ve bütün yolların toplam uzunluğu 57 km. Bir sürücü bir kasabadan başlamak, öbürlerinin her birini bir kez ziyaret etmek ve eve dönmek istiyor. En kısa tur hangisidir? $5040/2 = 2520$ tur vardır, dolayısıyla sabırlı bir kişi hepsini deneyebilir. En iyisinin uzunluğu 38 km'dir. 30 kasaba için turların sayısı 31 basamaklıdır ve hiçbir bilgisayar hepsini deneyemez.

Aynı harita üzerindeki dört başka soru da buna benzer görünür. A ile G kasabaları arasındaki en kısa gidiş 15 km'dir. Bütün kasabaları bağlayan en ucuz yol ağı 31 km'dir. Kasabaları dört çifte ayırmanın en ucuz biçimi 18 km'ye mal olur. Kasabaları iki gruba ayırırsak da 57 km yolun en çok 48 km'si gruplar arasında olabilir. Her sorunun sonlu sayıda adayı vardır ve her seferinde bunların sayısı patlar. Yine de ilk üç sorunun hızlı algoritmaları vardır, sonuncusunun ve turun ise bildiğimiz hiçbir hızlı algoritması yoktur.

Her birinin arkasında ikinci bir soru vardır. Bir arkadaşınızı, 2520 turun listesi olmadan, hiçbir turun 38 km'den kısa olmadığına nasıl ikna edersiniz? Her kasabanın çevresine bir çember çizin; yarıçap A ve F kasabalarının çevresinde 3, öbür altısının çevresinde 2 olsun. Yollar boyunca ölçün. O zaman hiçbir iki çember örtüşmez, çünkü iki yarıçapın toplamı hiçbir zaman iki kasabanın uzaklığından çok değildir. Her tur her çembere girer ve ondan çıkar, dolayısıyla uzunluğu en az yarıçapların toplamının iki katıdır ve bu $2 \cdot 18 = 36$'dır. Şimdi C ve F'nin çemberlerinin çevresine birlikte, genişliği 1 olan bir hendek koyun. Her tur bu hendeği en az iki kez geçer ve bu 2 km daha verir. Demek ki her tur en az 38 km'dir. Bu ispatın dokuz sayısı, tur için programın duali olan bir doğrusal programın bir çözümüdür. Bu kitaptaki algoritmaların çoğu, cevaplarıyla birlikte böyle bir ispat bulur. @fig:c7-chapter-graph kitabın on iki bölümünü beş kesim hâlinde ve birbirlerine nasıl bağlı olduklarını gösterir.

::: figure fig:c7-chapter-graph {fig=c7-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, beş kesimin çerçeveleri içinde. Boyalı Bölüm 12'de dönüm noktası vardır. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birincisini kullandığını söyler. Aynısı, oklardan oluşan bir yolun ona ulaştığı bölümler için de geçerlidir. Yalnızca, başka hiçbir ok yolunun vermediği oklar çizilmiştir. Bir bölüm sık sık önceki bir bölümün yalnızca birkaç kısmına ihtiyaç duyar ve aşağıdaki okuma yolları bunu hesaba katar.
:::

## Neden okumalı

Bir şirket her paketi göndermek, her vardiyayı planlamak ve her kabloyu döşemek zorundadır; bunların her biri, okunamayacak kadar uzun olan sonlu bir listeden bir seçimdir. Bu kitap böyle seçimleri bir yöntemle ele alır. Adayları, koordinatları 0 ve 1 olan noktalar olarak yazın. Dışbükey zarflarını alın ve onu doğrusal eşitsizliklerle betimleyin. O zaman bir doğrusal program en iyi adayı bulur ve dual program onun en iyisi olduğunu ispatlar.

Bazı problemler için eşitsizlikler az ve basittir ve yöntem hızlı bir algoritma verir. Bir çizgenin eşlemeleri için üstel sayıda eşitsizlik vardır ve Edmonds 1965'te bunun önemli olmadığını gösterdi. Bir haritanın turları için bütün eşitsizlikleri kimse bilmiyor. O zaman bile bunların bir parçası işe yarar, çünkü doğrusal program bir sınır verir ve iyi bir algoritma bu sınırla karşılaştırılabilir. Kitabın dönüm noktasına giden yol budur. Christofides ve Serdyukov algoritması, üçgen eşitsizliğine uyan her uzaklık tablosu için, uzunluğu en kısa turun en çok 3/2 katı olan bir tur bulur.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- kombinatoryal bir problemi bir politop üzerinde doğrusal bir program olarak yazmak ve köşelerinin koordinatlarının tam sayı olduğunu ispatlamak ya da öyle olmayan bir köşe göstermek;
- “en büyük, en küçüğe eşittir” biçimindeki bir teoremi bir doğrusal programın dualinden okumak;
- en küçük maliyetli akışları, bir ağın bütün en küçük kesimlerini ve ispatıyla birlikte bir en ucuz mükemmel eşlemeyi bulmak;
- her sokaktan yürümek zorunda olan bir postacının turunu planlamak ve bütün kasabalardan geçen turun neden çok daha zor olduğunu açıklamak;
- iki matroidde bağımsız olan bir küme bulmak ve alt modüler bir fonksiyonu minimize etmek;
- bir doğrusal programın ya da bir yarı tanımlı programın çözümünü yuvarlamak ve ne kadar kaybettiğinizi ispatlamak;
- yeterince ödenene kadar fiyatları yükselten bir yaklaşıklık algoritması kurmak;
- tur için 3/2 oranını ispatlamak ve 3/2'nin altında tam olarak ne bilindiğini söylemek;
- bir tur için bir alt sınır hesaplamak ve verilen bir turun en kısa olduğunu onunla ispatlamak.

## Bu kitap kimler için

Kitap, C4 Optimizasyon, D3 Çizge Teorisi ve D12 Algoritmalar'ı bitirmiş, yüksek lisansın birinci yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler de onu kullanabilir, çünkü her alıştırmanın bir çözümü ya da ipucu vardır. C32 Yarı Tanımlı Programlama ve Kareler Toplamları, C33 Tam Sayılı Programlama ve C34 Mekanizma Tasarımı bu kitaptan yola çıkar.

Önceki kitapların şu parçalarına ihtiyacınız var.

- C4'ten: çokyüzlüler ve Farkas lemması üzerine Bölüm 1, doğrusal programlar ve simpleks yöntemi üzerine Kısım 5.1-5.5 ve bunların dualitesi üzerine Kısım 5.6. Bölüm 7 ve 12, Bölüm 4'teki Lagrange dualitesini ve Kısım 12.5'teki dal ve sınır yöntemini de kullanır. Bölüm 11 ayrıca Kısım 9.7'deki yarı tanımlı programları gerektirir.
- D3 ve D1'den: ağaçlar, Euler patikaları ve D1'de olan, Hall'un ve Kőnig'in eşleme teoremleri. Kruskal ve Dijkstra algoritmaları D1, Kısım 11.4 ve 16.6'dadır. Menger teoremi D3, Bölüm 1'dedir. Tutte ve Berge formülü ile Edmonds'ın çiçekleri D3, Bölüm 2'dedir.
- D12'den: en kısa yollar ve kapsayan ağaçlar üzerine Bölüm 6 ve 7, matroidler üzerine Kısım 7.5, dinamik programlar üzerine Bölüm 8, akışlar ve kesimler üzerine Bölüm 9 ve NP-tam problemler üzerine Bölüm 11.
- A1'den: determinantlar ve pozitif yarı tanımlı matrisler üzerine Bölüm 12.
- P1'den: beklenen değerler üzerine Kısım 4.1-4.4. Bölüm 11, Kısım 6.3'teki normal dağılımı da kullanır.

Ölçü teorisine, fonksiyonel analize ya da D12'nin ötesinde karmaşıklık teorisine ihtiyacınız yok. Kitap simpleks yöntemini, maliyetsiz çiçek algoritmasını ve en büyük akışlar için algoritmaları yinelemez. Bunların ne yaptığını hatırlatır ve bulundukları kısmı belirtir. Önce @sec:c7-are-you-ready içindeki testi çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmı belirtir, dolayısıyla yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Sayıları olan bir soru. Bu, sık sık sekiz kasabanın haritası üzerinde ya da çizebileceğiniz, beş ya da altı köşeli bir çizge üzerinde bir sorudur. Bölüm cevabı açıklar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Genel bir kavram önce küçük bir çizge üzerinde görülür. Sonra tanımlar, tam ispatlarıyla teoremler ve başka örnekler gelir. Uzun bir ispat, sözcüklerle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Her algoritma, durduğunun bir ispatı, cevabının doğru ya da en iyiye yakın olduğunun bir ispatı ve süresi için bir sınırla birlikte gelir. Her bölümde ana algoritmalar için Go dilinde programlar vardır. Programlar kitabın kaynağındaki `examples/C7` klasöründedir ve sayılarını kontrol eden testleri vardır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de matroidler, eşlemeler, unimodüler matrisler ve Birkhoff teoremi vardır. Akışlar, bir alt modüler fonksiyonlar teorisi ve yaklaşıklık algoritmaları yoktur, dolayısıyla bu kitabın birçok teoremi orada hâlâ biçimsel bir ispat bekliyor. Her bölümde Lean'de bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular ve cevapları bölümün sonunda.
8. Notlar: fikirlerin tarihçesi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, birçoğu özgün makalelerdendir. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları kendi başına bir kitap gerektirir. Bölüm 10-12'nin zorluk sonuçları ve Kısım 6.8'in alt sınırları buna örnektir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Bu kitabın birkaç ispatı böyle bir teoremi, çoğunlukla süre üzerindeki bir sınır için, kullanır ve metin bunu her seferinde söyler. Kısım 2.8'deki ayırma teoremi ve Kısım 11.5'teki yarı tanımlı programlar için yöntemler buna örnektir.

Bu konu hızlı ilerliyor ve bazı sonuçlar bu kitaptan daha genç. Yalnızca ön baskı olarak var olan bir sonuca burada iddia denir. Metin onun tarihini ve bir bağlantı verir ve hiçbir hakemin onu incelemediğini söyler. Bu kitabın hiçbir teoremi böyle bir iddia değildir ve hiçbir ispat böyle bir iddia kullanmaz.

## Nasıl okunur

Bir kalem alın ve çizgeyi çizin. Bu kitaptaki hemen hemen her ispat, en çok sekiz köşeli bir çizge üzerinde görülebilir ve `examples/C7` programları sayıları değiştirmenize izin verir.

İki alışkanlık yardımcı olur.

Birincisi, sertifikayı sorun. Bir algoritma 38'in en iyisi olduğunu söylüyorsa bunu hangi kısa tablonun ispatladığını sorun. Bir en kısa yol için tablo, her kasaba için bir sayıdır. Bir akış için bir kesimdir. Bir eşleme için çemberlerden ve hendeklerden oluşan bir sistemdir. Tabloyu elle kontrol edebiliyorsanız programa güvenmek zorunda değilsiniz.

İkincisi, bir teoremin hangi sayılardan söz ettiğini sorun. Aynı eşitsizliklerin kesirlerle bir en iyi çözümü ve tam sayılarla bir en iyi çözümü vardır. İkisi uyuşuyorsa problem kolaydır ve bunun nedenini bilmeye değer. Uyuşmuyorlarsa oranları, yuvarlayan bir algoritmanın ne kadar kaybetmek zorunda olduğunu söyler.

Birkaç nesne birçok bölümde yeniden karşınıza çıkar. Her yeni teoremi onlar üzerinde deneyin.

- On iki yolunun uzunluklarıyla, A'dan H'ye sekiz kasabanın haritası.
- En iyi kesirli eşlemesinin, değeri 1/2 olan üç ayrıtı bulunan üçgen.
- İki parçalı olmaktan uzak olan ve vektörlerle iyi bir çözümü olan beş köşeli döngü.
- Üç yolla birleştirilmiş, üzerinde tur için sınırın fazla küçük olduğu iki üçgen.
- 16 kapsayan ağacı ve 3 mükemmel eşlemesiyle dört köşeli tam çizge.

## Gösterim

$G = (V, E)$, $n$ köşeli ve $m$ ayrıtlı bir çizgedir; $D = (V, A)$, yaylarının kümesi $A$ olan yönlü bir çizgedir. Bir $U$ köşe kümesi için $\delta(U)$, tam olarak bir ucu $U$'da olan ayrıtların kümesi, $E[U]$ ise iki ucu da $U$'da olan ayrıtların kümesidir. $U$'dan çıkan yaylar $\delta^+(U)$, $U$'ya girenler $\delta^-(U)$'dur. Her ayrıt için bir koordinatı olan bir $x$ vektörü için $x(F)$, $F$'deki $e$ ayrıtları üzerinden $x_e$'lerin toplamıdır. $\chi^F$ vektörünün koordinatı $F$ üzerinde 1, başka yerlerde 0'dır.

Maliyetler $c$, kapasiteler $u$, ağırlıklar $w$'dir. D12 kapasiteler için $c$ yazar, bu yüzden iki kitabı karşılaştırırken dikkat edin. Primal çözüm $x$, dual çözüm $y$'dir; ikinci bir harf gerekirse $z$'dir. Bir $P$ çokyüzlüsü için $P_I$, onun koordinatları tam sayı olan noktalarının dışbükey zarfıdır.

$\nu(G)$ bir eşlemenin en büyük ayrıt sayısı, $\beta(G)$ bir köşe örtüsünün en küçük köşe sayısı ve $\alpha(G)$ bağımsız köşelerin en büyük sayısıdır. Bir matroid, rank fonksiyonu $r$ olan $M = (E, \mathcal{I})$'dir ve $M^*$ onun dualidir. Alt modüler bir $f$ fonksiyonu için $B(f)$ taban politopu, $\hat{f}$ ise Lovász genişlemesidir. $X \succeq 0$, simetrik $X$ matrisinin pozitif yarı tanımlı olduğunu söyler; $\langle C, X \rangle$ ise elemanların çarpımlarının toplamıdır.

Bir yaklaşıklık algoritmasının oranı, bir minimum problemi için en az 1, bir maksimum problemi için en çok 1'dir. “D12, Kısım 9.3” gibi bir gönderme D12'nin bir kısmını gösterir.

## Beş kesim

Bölüm 1 ve 2'den oluşan Kesim I'de sorular ve ortak araç vardır. Bölüm 1 iyi bir algoritmanın ne olduğunu, bir sertifikanın ne olduğunu ve bir problem NP-zor ise ne yaptığımızı söyler. Bölüm 2 bir problemi bir politopla betimler ve teoremleri dual programdan okur.

Bölüm 3 ve 4'ten oluşan Kesim II klasik algoritmalara yeniden bakar. Bölüm 3, en kısa yolların ve kapsayan ağaçların arkasındaki doğrusal programları bulur. Bölüm 4 akışlara maliyetler ekler ve bir ağın bütün en küçük kesimlerini bir ağaca koyar.

Bölüm 5 ve 6'dan oluşan Kesim III eşlemeler üzerinedir. Bölüm 5'te bir en ucuz mükemmel eşleme için Edmonds algoritması ve postacı problemi vardır. Bölüm 6, bu algoritmanın eşitsizliklerinin eşleme politopunu betimlediğini ispatlar.

Bölüm 7-9'dan oluşan Kesim IV, bir doğrusal programın köşelerinin koordinatlarının ne zaman tam sayı olduğunu sorar. Bölüm 7'de unimodüler matrisler ve bunun gerçekleşmediği durum için ilk kesen düzlemleri vardır. Bölüm 8 bir matroid üzerinde ve iki matroidin kesişimi üzerinde optimize eder. Bölüm 9, kümeler için dışbükey fonksiyonların rolünü oynayan alt modüler fonksiyonları ele alır.

Bölüm 10-12'den oluşan Kesim V, en iyisine yakın bir cevabı kabul eder. Bölüm 10 doğrusal programları yuvarlar ve fiyatları yükseltir. Bölüm 11 vektörleri rastgele bir düzlemle yuvarlar ve kesimi ortalama olarak en büyük kesimin $\%87$'sinden çoktur. Bölüm 12'de gezgin satıcı problemi ve dönüm noktası vardır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının kullandığı bütün kısımları içerir ve @fig:c7-chapter-graph resminin programı bunu kısım kısım kontrol eder.

- Dönüm noktasına en kısa yol: Kısım 1.1-1.4, 1.6, 1.7, 2.1-2.4, 2.6 ve 2.8. Sonra Kısım 3.5, 4.1, 4.2, 4.7, 4.8, 5.1-5.6 ve 5.8 gelir. Son olarak Kısım 6.1-6.3, 6.6 ve 12.1-12.5 gelir.
- Yaklaşıklık: Kısım 1.1-1.4, 1.6, 1.7, 2.1-2.3, 3.1-3.3 ve 5.1-5.6. Sonra Bölüm 10 ve 11 ile Kısım 12.1-12.3 gelir.
- Eşlemeler: Kısım 1.1-1.4, 1.6 ve 1.7, Bölüm 2 ve Kısım 3.5, 4.1, 4.2 ve 4.7. Sonra Bölüm 5 ve 6 gelir.
- Matroidler ve alt modüler fonksiyonlar: Kısım 1.1-1.4, 1.6, 2.1-2.4 ve 2.6-2.8. Sonra Kısım 3.5, 4.1, 4.2, 4.7, 7.1, 7.3 ve 7.5 ile Bölüm 8 ve 9 gelir.
- C32 Yarı Tanımlı Programlama ve Kareler Toplamları'na giden yol: Kısım 1.1-1.4 ve 1.6 ile Bölüm 2. Sonra Kısım 3.5, 5.1-5.6, 6.1-6.3, 6.8, 10.1 ve 10.4 ile Bölüm 11 gelir.
- C33 Tam Sayılı Programlama'ya giden yol: Kısım 1.1-1.4, 1.6 ve 1.7 ile Bölüm 2. Sonra Kısım 3.5, 4.1, 4.2, 4.7, 4.8, 5.1-5.6, 5.8, 5.9, 6.1-6.4, 6.6 ve 6.7 gelir. Son olarak Bölüm 7 ile Kısım 12.1-12.6 ve 12.9 gelir.
- C34 Mekanizma Tasarımı'na giden yol: Kısım 1.1-1.4, 1.6, 2.1-2.4 ve 2.6-2.8. Sonra Kısım 3.1, 3.2, 3.5, 4.1, 4.2, 4.4, 4.5, 4.7, 5.1 ve 5.2 gelir. Son olarak Kısım 7.1, 7.3, 7.5, 8.1, 8.2, 8.4-8.6 ve 8.8 ile Bölüm 9 gelir.
- Bir dönemlik bir ders: dönüm noktasına en kısa yol. Kısım 2.5, 2.7, 7.1-7.3, 7.5, 10.1, 10.2 ve 11.1-11.3'ü ekleyin.
