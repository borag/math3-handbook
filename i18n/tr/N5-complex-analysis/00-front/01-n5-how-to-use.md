---
title: Bu kitap nasıl kullanılır
source: content/N5-complex-analysis/00-front/01-n5-how-to-use.md
source_hash: "581dd8cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$1/(1 + x^2)$ gerçek fonksiyonu bütün gerçek sayı doğrusu üzerinde pürüzsüzdür, ama 0 etrafındaki Taylor serisi yalnızca $|x| < 1$ için yakınsar. Gerçek sayı doğrusu üzerinde hiçbir şey bunu açıklamaz. Karmaşık düzlemde nedeni açıktır: fonksiyonun $i$ ve $-i$ noktalarında kutupları vardır ve bu noktalar 0'a 1 uzaklıktadır. Bu kitap, türevi olan karmaşık değişkenli fonksiyonları inceler. Bu tek koşul, gerçek fonksiyonlarda verdiğinden çok daha fazlasını verir. Karmaşık anlamda bir kez türevlenebilen bir fonksiyonun her mertebeden türevi vardır ve fonksiyon kendi Taylor serisinin toplamıdır. Bir çemberin içindeki değerleri, çember üzerindeki değerlerinden bulunur. Kapalı eğriler boyunca integraller, yalıtılmış noktalardaki birkaç sayıdan hesaplanabilir. Bu integraller, N1 Analiz'in ulaşamadığı gerçek integralleri ve serilerin toplamlarını verir. @fig:n5-chapter-graph içindeki resim kitabın dört kesimini ve bu kesimlerin birbirine nasıl bağlı olduğunu gösteriyor.

::: figure fig:n5-chapter-graph {fig=n5-front-chapter-graph width=0.85}
Bu kitabın dört kesimdeki on üç bölümü. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. İki okluk bir zincirden çıkan ok çizilmemiştir. Bu yüzden her kesim, kendinden önceki bütün kesimleri de kullanır.
:::

## Neden okumalı

Karmaşık analiz, matematiğin geri kalanı ve fizik için bir araçtır. Rezidü teoremi $\int_0^\infty \frac{\sin x}{x} \, dx$ gibi integralleri ve $\sum_{n \ge 1} 1/n^2$ gibi toplamları hesaplar. Argüman ilkesi bir fonksiyonun bir eğrinin içindeki sıfırlarını sayar ve mühendisler bunu bir sistemin kararlı olup olmadığına karar vermek için kullanır. Harmonik fonksiyonlar holomorf fonksiyonların gerçek kısımlarıdır, bu yüzden düzlemdeki durağan sıcaklıklar ve potansiyeller karmaşık fonksiyonlardan gelir. Konform dönüşümler bu problemleri bir bölgeden başka bir bölgeye taşır. Sayı teorisindeki gama fonksiyonu ve zeta fonksiyonu karmaşık düzlemde yaşar, üçüncü dereceden eğrileri parametrelendiren eliptik fonksiyonlar da öyle.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- karmaşık sayılar, kuvvet serileri, üstel fonksiyon, logaritma ve karmaşık kuvvetlerle hesap yapmak ve bir bölge üzerinde logaritmanın bir dalını seçmek;
- eğriler boyunca integral almak, Cauchy teoremini ve Cauchy integral formülünü sonuçlarıyla birlikte ispatlamak: Liouville teoremi, özdeşlik teoremi ve maksimum modül ilkesi;
- bir fonksiyonu Laurent serisine açmak, yalıtılmış tekil noktalarını sınıflandırmak ve rezidüleri hesaplamak;
- rezidü teoremiyle gerçek integralleri ve serilerin toplamlarını hesaplamak, argüman ilkesi ve Rouché teoremiyle sıfırları saymak;
- Poisson integraliyle diskte Dirichlet problemini çözmek ve onu konform dönüşümlerle başka bölgelere taşımak;
- Möbius dönüşümleri ve Schwarz lemmasıyla çalışmak ve kitabın dönüm noktası olan Riemann dönüşüm teoremini ispatlamak;
- verilen sıfırlara sahip tam fonksiyonlar ve verilen kutuplara sahip meromorf fonksiyonlar kurmak ve fonksiyonları yollar boyunca devam ettirmek;
- gama fonksiyonu, zeta fonksiyonu ve Weierstrass eliptik fonksiyonu hakkındaki başlıca olguları ispatlamak.

## Bu kitap kimler için

Kitap, N3 Gerçek Analiz'i ve N2 Çok Değişkenli Analiz'i bitirmiş, üniversitenin ikinci yılındaki öğrenciler içindir. Kendi başına öğrenen ve matematiğin geri kalanının kullandığı karmaşık analizi isteyen yetişkinler için de yazılmıştır. N8 Fourier Analizi, G6 Riemann Yüzeyleri, T3 Analitik Sayı Teorisi ve T4 Eliptik Eğriler bu kitaptan başlar.

N3'ün tamamına ihtiyacınız var: metrik uzaylar, kompakt ve bağlantılı kümeler, düzgün yakınsaklık ve Arzelà-Ascoli teoremi. N2'den Jacobi matrisini (Bölüm 4), Laplace operatörünü ve harmonik fonksiyonları (Bölüm 6), eğrisel integralleri ve dolanım sayısını (Bölüm 12) ve Green teoremini (Bölüm 13) bilmeniz gerekir. N1'den serileri ve kuvvet serilerini (Bölüm 4 ve 15), has olmayan integralleri ve gama fonksiyonunu (Bölüm 12) ve temel fonksiyonları (Bölüm 16) bilmeniz gerekir. Karmaşık sayıları önceden bilmeniz gerekmez: Bölüm 1 onları gerçek sayı çiftlerinden kurar. Önce @sec:n5-are-you-ready içindeki testi çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten N1, N2 ya da N3 kısmını adıyla verir, böylece yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra yapabilecekleriniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım tanımlar, tam ispatlı teoremler ve örnekler verir. “Tuzak” adlı bir kutu, yapılması kolay bir hatayı adlandırır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir.
5. Algoritmalar. Bazı kısımlar, Go dilinde bir programla birlikte bir algoritma verir. Programlar, kitabın kaynağındaki `examples/N5` klasöründedir; yanlarında onları kontrol eden testler vardır.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımı ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, bazıları araştırma makalelerinden ve klasik kitaplardan gelir. Bazı alıştırmalar bir programla hesap yapmayı, bazıları da Lean'de ispat yazmayı ister. Her alıştırmanın bölümünün sonunda bir çözümü ya da bir ipucu vardır.

## Nasıl okunur

İspatlar bu kitabın asıl içeriğidir. Her ispatı kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Resim çizin. Bir karmaşık fonksiyon bir düzlemin bir bölgesini başka bir düzlemin bir bölgesine dönüştürür, bu yüzden grafiğini çizemezsiniz. Bunun yerine bir doğru ızgarasının görüntüsünü ya da gerçek kısmın ya da sanal kısmın sabit olduğu eğrileri çizin. Çoğu bölüm böyle bir resimle açılır. Türevin sıfır olmadığı bir noktanın yakınındaki küçük bir kare, döndürülmüş ve ölçeklenmiş küçük bir kareye gider. Bu resmi aklınızda tutun: karmaşık türevin anlamı budur.

Adımlar alışkanlık olana kadar rezidüleri ve integralleri elle hesaplayın. Sonra cevapları kitabın Go programlarıyla kontrol edin. Bu programlar kontur integrallerini yamuk kuralıyla hesaplar ve bir eğri boyunca sıfırları sayar.

## Gösterim

Bir karmaşık sayı $x$ ve $y$ gerçek olmak üzere $z = x + iy$ biçimindedir ve $\bar z = x - iy$ onun eşleniğidir. Modülü $|z|$, argümanlarının kümesi $\arg z$ ile gösterilir; $(-\pi, \pi]$ aralığındaki $\operatorname{Arg} z$ ise esas argümandır. Merkezi $a$ ve yarıçapı $r$ olan açık disk $D(a, r)$ ile gösterilir ve $\mathbb{D} = D(0, 1)$ birim disktir. Genişletilmiş düzlem $\hat{\mathbb{C}} = \mathbb{C} \cup \{\infty\}$ ile gösterilir. Bir $\gamma$ eğrisi için $f$'nin $\gamma$ boyunca integrali $\int_\gamma f(z) \, dz$ ile gösterilir; $n(\gamma, a)$ ise $\gamma$ eğrisinin $a$ noktasına göre indisidir. $f$'nin $a$ noktasındaki rezidüsü $\operatorname{Res}(f, a)$ ile gösterilir. Bir $U$ açık kümesi için $H(U)$ kümesi, $U$ üzerindeki holomorf fonksiyonları içerir. $\Lambda$ kafesinin Weierstrass eliptik fonksiyonu $\wp$ ile gösterilir. “N3, Teorem 10.3” gibi bir gönderme, N3'teki numaralı bir ifadeyi gösterir.

## Dört kesim

Kesim I, Bölüm 1-4, temeli verir. Karmaşık sayıları kurar, karmaşık türevi tanımlar ve kuvvet serilerinin holomorf olduğunu gösterir. Sonra eğriler boyunca integral alır ve Cauchy teoremini ve Cauchy integral formülünü ispatlar. Sonraki her bölüm Kesim I'i kullanır. Kesim II, Bölüm 5-7, yalıtılmış tekil noktaları inceler. Fonksiyonları Laurent serilerine açar, rezidü teoremini ispatlar ve onu gerçek integralleri hesaplamak, serileri toplamak ve sıfırları saymak için kullanır. Kesim III, Bölüm 8-10, holomorf dönüşümlerin geometrisini inceler. Diskte Dirichlet problemini çözer, Möbius dönüşümlerini ve başka konform dönüşümleri inceler ve normal ailelerle Riemann dönüşüm teoremini ispatlar. Kesim IV, Bölüm 11-13, bütün düzlem üzerindeki fonksiyonları inceler: sonsuz çarpım olarak tam fonksiyonlar, analitik devam, gama ve zeta fonksiyonları ve eliptik fonksiyonlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Bölüm 1-6 çekirdektir ve her yol onlarla başlar. Aşağıdaki yollar, ardından okuyacağınız kitap için bölümler ekler.

- Riemann dönüşüm teoremine: çekirdek, sonra Bölüm 7, 9 ve 10. Kısım 9.9 ayrıca Bölüm 8'i kullanır ve onu atlayabilirsiniz.
- Fizik ve mühendislik için: çekirdek, sonra Bölüm 8 ve 9.
- T3 Analitik Sayı Teorisi ve T4 Eliptik Eğriler'e: çekirdek, sonra Bölüm 11, 12 ve 13. Bölüm 12 ayrıca Kısım 8.6'yı, Bölüm 13 ise Kısım 9.1 ve 9.2'yi kullanır.
- G6 Riemann Yüzeyleri'ne: çekirdek, sonra Bölüm 7-13.
- Bir dönemlik ders: Bölüm 1-7, 9 ve 10.
