---
title: Bu kitap nasıl kullanılır
source: content/D12-algorithms/00-front/01-d12-how-to-use.md
source_hash: "4e069dd2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birleştirmeli sıralama bir milyon sayıyı 19 milyondan az karşılaştırmayla sıraya koyar. Yalnızca sayıları karşılaştıran hiçbir yöntem bunu en kötü durumda 18.4 milyondan az karşılaştırmayla yapamaz. Bir program büyük bir metni bir kez okur ve bir dizin kurar. Bundan sonra, bir kelimenin geçtiği her yeri, kelimenin uzunluğuyla artan ve metnin uzunluğunun yalnızca logaritmasıyla artan bir sürede bulur. Bir program, bir boru ağının taşıyabileceği en büyük petrol akışını bulur ve aynı program daha büyük bir akışın var olmadığını ispatlar. Bir haritayı üç renkle boyamak gibi başka problemler için kimse hızlı bir yöntem bilmiyor. Bu kitabın son bölümü nedenini gösterir: bu problemlerden biri için hızlı bir yöntem, hepsi için hızlı bir yöntem verir. Bu kitap, bir algoritmanın nasıl tasarlanacağını, doğru olduğunun nasıl ispatlanacağını ve maliyeti için bir sınırın nasıl ispatlanacağını öğretir. Dönüm noktası, Boole formüllerinin sağlanabilirliğinin NP-tam olduğunu söyleyen Cook-Levin teoremidir. @fig:d12-chapter-graph içindeki resim kitabın beş kesimini ve bunların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:d12-chapter-graph {fig=d12-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla beş kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birincinin bir bölümünü kullandığını söyler. Kesim II'yi Kesim III, Kesim III'ü de Kesim IV ve V kullanır.
:::

## Neden okumalı

D1 Ayrık Matematik, algoritmalara ilk bir bakışla biter: ikili arama, birleştirmeli sıralama, ana teorem, Dijkstra algoritması ve karşılaştırmayla sıralama için alt sınır. Bu kitap oradan devam eder. Her algoritma, doğru cevabı verdiğinin ispatıyla ve maliyetinin ispatıyla birlikte gelir. Maliyetler dört türdür: en kötü durumdaki maliyet, rastgele girdiler üzerindeki ortalama maliyet, rastgele seçimler yapan bir algoritmanın beklenen maliyeti ve bir işlem dizisinin amortize maliyeti. Kitap ikinci ve üçüncü tür için P1'in olasılığını, dördüncü tür için Bölüm 1'in potansiyel yöntemini kullanır. Kitabın yöntemleri, büyük veriyle çalışan her programcının araçlarıdır. Kitabın sonundaki NP-tamlık teorisi, hızlı ve kesin bir yöntem arayışını ne zaman bırakacağınızı söyler.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir algoritmanın maliyet modelini belirtmek, bir değişmez ve bir varyantla doğruluğunu ispatlamak ve maliyetini en kötü durumda, ortalamada, beklenen değerde ve amortize olarak sınırlamak;
- yığınlarla, hızlı sıralamayla, sayarak sıralamayla, taban sıralamasıyla ve ortancaların ortancasıyla sıralamak ve seçmek, ayrıca en kötü durumda ve ortalamada $\log_2 n!$ karşılaştırmanın gerekli olduğunu ispatlamak;
- böl ve yönet indirgeme bağıntılarını Akra-Bazzi teoremiyle çözmek, tam sayıları Karatsuba yöntemiyle çarpmak ve polinomları hızlı Fourier dönüşümüyle çarpmak;
- bir sözlük ya da bir öncelik kuyruğu seçip analiz etmek: ikili yığınlar, dengeli arama ağaçları ve özet tabloları;
- ranka göre birleştirme ve yol sıkıştırma kullanan birleştir-bul yapısı için $O(m\,\alpha(n))$ sınırını ispatlamak;
- yönlü bir çizgenin güçlü bileşenlerini ve topolojik sırasını bulmak, ayrıca negatif ağırlıklarla en kısa yolları tek kaynaktan ve bütün çiftler arasında bulmak;
- açgözlü algoritmalar tasarlamak, onların optimal olduğunu bir değiştirme argümanıyla ispatlamak ve bir açgözlü algoritmanın ne zaman işe yaradığını söylemek;
- dinamik programlar tasarlamak, indirgeme bağıntılarını ispatlamak ve optimal çözümleri tablolardan bulmak;
- bir en büyük akışı ve bir en küçük kesimi hesaplamak, en büyük akış en küçük kesim teoremini ispatlamak ve eşleme ile yol problemlerini akışlarla çözmek;
- bir örüntünün bir metinde geçtiği bütün yerleri doğrusal sürede bulmak, ayrıca bir sonek dizisi kurmak ve kullanmak;
- P'yi, NP'yi ve polinom zamanlı indirgemeleri tanımlamak, Cook-Levin teoremini ispatlamak ve bir problemin NP-tam olduğunu 3-SAT'tan bir indirgemeyle ispatlamak;
- kitabın ana sonuçlarının Lean ifadelerini Mathlib'de okumak.

## Bu kitap kimler için

Kitap, P1 Olasılık'ı ve dolayısıyla D1 Ayrık Matematik'i, N1 Analiz'i ve F1 İspatlar'ı bitirmiş, üniversitenin ikinci yılındaki öğrenciler içindir. Kullandığı algoritmaların ardındaki ispatları isteyen programcılar için de yazılmıştır. D14 Hesaplama Karmaşıklığı, D15 Rastgele Algoritmalar ve C7 Kombinatoryal Optimizasyon bu kitaptan başlar.

P1'e ve onun yoluyla D1, N1 ve F1'e ihtiyacınız var. Bu kitap onların bazı bölümlerini en çok kullanır. D1'den, asimptotikler ve algoritmalar üzerine Bölüm 16'yı, çizgeler, ağaçlar, eşlemeler ve boyamalar üzerine Bölüm 9-13'ü, ayrık olasılık üzerine Bölüm 15'i kullanır. P1'den, beklenen değer ve geometrik dağılım üzerine Bölüm 4 ve 5'i kullanır. N1'den toplamları ve integralleri, F1'den Bölüm 7'deki tümevarımla ispatları kullanır. Okuldan, Bölüm 3 için karmaşık düzlemdeki birim kökleri (S23, Bölüm 10) bilmeniz gerekir. Birçok okur D3 Çizge Teorisi'ni, F2 Mantık'ı ve A1 Doğrusal Cebir'i de okumuştur. Bu kitap onlara ihtiyaç duymaz ama onlarla nerede buluştuğunu söyler. Önce @sec:d12-are-you-ready içindeki testi çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten kısmı gösterir, bu yüzden yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım, elle yapabileceğiniz küçük bir algoritma çalıştırmasıyla başlar: sıralanacak sekiz sayı, altı köşeli bir çizge, beş düğümlü bir ağ. Sonra tanımlar, algoritmalar, tam ispatlı teoremler ve daha çok örnek verir. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir.
5. Algoritmalar. Her algoritma sözde kodla, çoğu da Go dilinde bir program olarak yazılmıştır. Programlar kitabın kaynağındaki `examples/D12` klasöründedir ve onları birçok rastgele girdi üzerinde daha yavaş yöntemlerle karşılaştıran testler vardır.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular ve cevapları bölümün sonunda.
7. Bölümün sonunda Lean kısmı. Mathlib'in bölümün bazı sonuçlarını nasıl ifade ettiğini gösterir ve metin her satırı açıklar. Lean'i çalıştırmadan okuyabilirsiniz, kitabın geri kalanı için bir kayıp olmadan atlayabilirsiniz. Her kod listesi Lean 4 ve Mathlib ile kontrol edilmiştir.
8. Notlar: fikirlerin tarihçesi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, bazıları araştırma makalelerinden ve klasik kitaplardandır. Bazı alıştırmalar bir programla hesaplamanızı ister. Her alıştırmanın bölümün sonunda bir çözümü ya da ipucu vardır.

## Nasıl okunur

Bir algoritmanın anlaşılması gereken üç yanı vardır: ne yaptığı, cevabın neden doğru olduğu ve maliyetinin ne kadar olduğu. Bir ispatı okumadan önce algoritmayı kısmın küçük örneği üzerinde elle çalıştırın ve her adımdan sonra nelerin doğru kaldığını yazın. Bu ifade çoğu zaman ispatın değişmezidir. Bir ispatı okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Sonra Go programını daha büyük girdilerle çalıştırın ve ölçtüğü maliyeti teoremin sınırıyla karşılaştırın. $O(n \log n)$ gibi bir sınır bir sabiti gizler ve bir ölçüm o sabiti gösterir. Aynı sınıra sahip iki algoritma uygulamada on kat farklı olabilir ve her bölümün notları programcıların hangi yöntemleri kullandığını söyler.

## Gösterim

Kitap, ikili logaritma için $\log_2 n$, doğal logaritma için $\ln n$ yazar. $O$, $\Omega$ ve $\Theta$ içinde taban önemli değildir ve kitap $\log n$ yazar. $n$-inci harmonik sayı $H_n = 1 + 1/2 + \dots + 1/n$ sayısıdır. Bir çizge algoritmasının girdisinde $n$ köşe ve $m$ ayrıt ya da yay vardır. Sözde kod dizileri 1'den indisler, Go programları 0'dan indisler. Bir kısım karşılaştırmaları ya da bitler üzerindeki işlemleri saydığını söylemedikçe, maliyetler Bölüm 1'deki kelime RAM'in adımlarını sayar.

Bazı sembollerin bu kitapta, serinin öteki kitaplarındaki anlamlarından farklı bir anlamı vardır. $\Phi$, Bölüm 1'de bir potansiyeldir, P1'deki normal dağılım fonksiyonu değildir. $\alpha(n)$, Bölüm 5'te Ackermann fonksiyonunun tersidir ve $\log^* n$ yinelenen logaritmadır. $\delta(u, v)$, Bölüm 6'da $u$'dan $v$'ye en kısa yolun ağırlığıdır. $\pi(q)$, Bölüm 10'da bir örüntünün önek fonksiyonudur, pi sayısı değildir. P, NP ve coNP problem sınıflarıdır ve $A \le_p B$, $A$ probleminin $B$ problemine polinom zamanda indirgendiğini söyler. “D1, Kısım 16.5” gibi bir gönderme D1'in bir kısmını gösterir.

## Beş kesim

Bölüm 1 ve 2'den oluşan Kesim I temelleri verir. Hesaplama modelini belirler, algoritmaların doğruluğunu değişmezlerle ispatlar ve maliyetlerini en kötü durumda, ortalamada, beklenen değerde ve amortize olarak ölçer. Sonra yığınlarla ve hızlı sıralamayla sıralar, sıralama için alt sınırları ispatlar, tam sayıları doğrusal sürede sıralar ve ortancayı doğrusal sürede bulur. Bölüm 3-5'ten oluşan Kesim II problemleri böler ve veriyi saklar. İndirgeme bağıntılarını Akra-Bazzi teoremiyle çözer, tam sayıları ve polinomları hızlı çarpar, öncelik kuyrukları, dengeli arama ağaçları ve özet tabloları kurar ve birleştir-bul yapısı için ters Ackermann sınırını ispatlar. Bölüm 6-8'den oluşan Kesim III çizgeleri ve iki ana tasarım yöntemini ele alır. Güçlü bileşenleri ve negatif ağırlıklarla en kısa yolları bulur, sonra değiştirme argümanları ve matroidlerle açgözlü algoritmalar ve dinamik programlar tasarlar. Bölüm 9 ve 10'dan oluşan Kesim IV, en büyük akışları en büyük akış en küçük kesim teoremiyle hesaplar ve bu teoremin eşlemelerdeki kullanımlarını verir, ayrıca Knuth-Morris-Pratt algoritması ve sonek dizileriyle dizgileri eşler. Bölüm 11 ve 12'den oluşan Kesim V, P'yi, NP'yi ve indirgemeleri tanımlar, Cook-Levin teoremini ispatlar ve sağlanabilirliğin zorluğunu klikler, boyamalar, Hamilton döngüleri ve alt küme toplamına taşır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba çıkar.

- Bir dönem için ana yol: Bölüm 1, 2 ve 6-8, öteki bölümlerin bazı kısımlarıyla birlikte. Kesim II'den Kısım 3.1-3.4, 4.1-4.4, 4.6 ve 5.1-5.3 alınır. Kesim IV ve V'den Kısım 9.1-9.6, 11.1-11.5 ve 12.1-12.4 alınır.
- Dönüm noktasına ve D14 Hesaplama Karmaşıklığı'na giden yol: Kısım 1.1-1.3, Kısım 6.1-6.4, Kısım 8.4 ve 8.6, Bölüm 11 ve 12.
- Veri yapıları yolu: Bölüm 1, Kısım 2.2 ve 2.6, Bölüm 4 ve 5, Bölüm 10.
- C7 Kombinatoryal Optimizasyon ve D15 Rastgele Algoritmalar'a giden yol: Kısım 1.6, 1.7, 2.3, 2.6, 4.6 ve 4.7, Bölüm 7 ve 9, Kısım 10.2.
- F1, Bölüm 12'den sonra Lean yolu: her bölümün son kısmı.
