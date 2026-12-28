---
title: Bu kitap nasıl kullanılır
source: content/C9-cryptography/00-front/01-c9-how-to-use.md
source_hash: "c830ceed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alice ile Bob herkesin önünde 2039 asalı ve 4 sayısı üzerinde anlaşır. Alice 123 sırrını seçer ve $4^{123} \equiv 572$ gönderir. Bob 456 sırrını seçer ve $4^{456} \equiv 1777$ gönderir. Alice 1777'nin 123'üncü kuvvetini, Bob 572'nin 456'ncı kuvvetini alır ve ikisi de 348 bulur. Eve 2039, 4, 572 ve 1777'yi duyar. 348'i bulabilir mi? Bu büyüklükteki sayılarla kısa bir program onu hemen bulur. 2048 bitlik bir asalla ise kimse bir yol bilmiyor ve kimse yol olmadığını ispatlamadı. Öyleyse değişimin güvenli olduğunu söylemek ne demektir? T1 ve T4 böyle bir değişimin nasıl hesaplandığını öğretti. Bu kitap, kendisi de hesap yapan bir saldırgan hakkında neyin ispatlanabileceğini sorar. Her yöntem için üç şey verir: saldırganın ne yapabileceğinin bir tanımı, bir varsayım ve yöntemi kıran herkesin varsayımı da kırdığının bir ispatı. @fig:c9-chapter-graph, kitabın on bir bölümünü ve birbirlerine nasıl bağlı olduklarını gösterir.

::: figure fig:c9-chapter-graph {fig=c9-front-chapter-graph width=0.95}
Bu kitabın on bir bölümü, dört kesimde ve kısa başlıklarıyla. Her kesimin kutuları aynı renktedir. Bir bölümden ötekine giden düz bir ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, düz oklardan oluşan bir yolun ona ulaştığı her bölümü de kullanır. Kesikli bir ok, yalnızca bir kısmın kullandığını ya da yalnızca bir kısmın kullanıldığını söyler ve o kısmın numarası okun yanındadır. Kısım 8.7 ve 9.8 ile Kısım 8.6'daki EdDSA paragrafı Bölüm 7'yi kullanır. Bölüm 10, Kısım 4.3 ve 5.1'i kullanır.
:::

## Neden okumalı

Her web sayfası, her ödeme ve telefondaki her mesaj birkaç kriptografi yöntemine dayanır. Tarihin büyük bölümünde bir şifreye, biri onu kırana kadar güvenildi. Modern konu başka bir yolla çalışır. Önce güvenliği, bir meydan okuyan ile bir saldırgan arasındaki bir oyun olarak tanımlar. Sonra oyunu kazanan bir saldırganın, büyük sayıları çarpanlarına ayırmak gibi zor bir problemi çözen bir programa dönüştürülebileceğini ispatlar. İspat, problemin zor olduğunu göstermez. Şemanın en az problem kadar güçlü olduğunu gösterir; böylece insanlar birçok şema yerine temiz bir problemi inceleyebilir.

Kitap gizli anahtarlarla başlar. Kısa bir rastgele anahtarın nasıl uzun bir anahtar akışına, bir şifreye ve bir metni kimin yazdığının ispatına dönüştüğünü gösterir. Sonra hiç karşılaşmamış iki kişi, RSA ile, bir asal modülündeki kuvvetlerle ve eliptik eğrilerle bir anahtar üzerinde anlaşır. Ardından dijital imzalar ve sıfır bilgi ispatları gelir. Büyük bir kuantum bilgisayar Kesim II'nin yöntemlerini kırardı ve Kesim IV buna kafeslerle cevap verir. Kitabın dönüm noktası, Regev'in hatalarla öğrenmeden kurulan şifreleme şemasıdır. Güvenliği, kafes problemlerinin en kötü durumuna dayanır. Son bölüm 2024'ün üç standardını anlatır. Bunların ikisi kafeslere dayanır, üçüncüsü ise yalnızca bir özet fonksiyonu kullanır.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- bir güvenlik oyunu tanımlamak, tek kullanımlık anahtarın mükemmel gizli olduğunu ve anahtarının daha kısa olamayacağını ispatlamak ve kaybıyla birlikte indirgemeyle bir ispat yazmak;
- tek yönlü fonksiyonun ne olduğunu söylemek, Goldreich ve Levin teoremini ispatlamak ve verimli hiçbir saldırganın rastgele olanlardan ayırt edemediği üreteçler, fonksiyonlar ve permütasyonlar kurmak;
- sayaç kipinin seçilmiş açık metinler altında güvenli olduğunu ispatlamak, AES'in her adımını açıklamak ve dolgu hatalarına cevap veren bir şemayı kırmak;
- fonksiyonlardan ve polinomlardan mesaj doğrulama kodları kurmak, Merkle ve Damgård teoremini ispatlamak ve şifrelemeyi doğrulamayla birleştirmek;
- yalın RSA'nın başarısız olduğu yolları sıralamak, Wiener teoremini ispatlamak ve dolgulu ya da özetli bir biçimin rastgele kâhin modelinde güvenli olduğunu ispatlamak;
- üç Diffie-Hellman problemini karşılaştırmak, ElGamal'ın karar problemi altında güvenli olduğunu ispatlamak ve genel algoritmalar için alt sınırı ispatlamak;
- güvenli bir eliptik eğri seçmek, anormal bir eğriyi ve gömme derecesi küçük olan bir eğriyi kırmak ve bir eşleşmeden, anahtarları adlar olan bir şifreleme kurmak;
- dijital imzayı tanımlamak, Lamport, tam tanım kümeli özet ve Schnorr imzalarının güvenliğini ispatlamak ve bir web bağlantısını başlatan değişimi açıklamak;
- bir sıfır bilgi ispatını simülatörüyle birlikte yazmak, bir çizgenin 3 renkle boyanmasının böyle bir ispatı olduğunu ispatlamak ve bir konuşmayı bir imzaya ya da kısa bir ispata dönüştürmek;
- bir kafesin en kısa vektörünü Minkowski teoremiyle sınırlamak ve LLL algoritmasını çalıştırmak;
- Regev'in şemasının güvenliğini hatalarla öğrenmeden ispatlamak ve zorluğunun kafes problemlerinin en kötü durumundan nasıl çıktığını açıklamak;
- sayı teorik dönüşümle çarpmak ve 2024'ün üç kuantum sonrası standardını, arkalarındaki ispatlarla birlikte anlatmak.

## Bu kitap kimler için

Kitap, üniversitenin dördüncü yılında olan ve T4 Eliptik Eğriler ile P1 Olasılık kitaplarını bitirmiş öğrenciler içindir. Algoritmalar ya da karmaşıklık okumuş olmanız gerekmez: Bölüm 1, verimli bir saldırganın ne olduğunu tanımlar. Kitap, programcılar ve kendi başına öğrenen yetişkinler için de uygundur. Arkadaşlarınızla ya da bir sınıfla çalışabilir, birbirinizin oyuncak şifrelerine saldırabilir ve sayıları karşılaştırabilirsiniz.

T4'ten Bölüm 1-4 ve 6-9 ile sınıf sayısı için Kısım 10.3 gerekir. Bu bölümler grup yasasını, indirgemenin çekirdeğini, Hasse sınırını ve sonlu bir cisim üzerindeki grubun yapısını içerir. Ayrıca süpertekil eğrileri, bir eğri üzerindeki ayrık logaritmayı, ECDSA'yı, izojenileri ve Weil eşleşmesini de içerir. Bölüm 7 ve 8 bunların çoğunu, Kısım 10.3 ise ECDSA'yı kullanır. Bölüm 1-6 eğri kullanmaz, ama Bölüm 4 ve 6, T4'ün Kısım 7.3'ündeki, ispatları her sonlu devirli grupta geçerli olan iki sonucu kullanır.

P1'den Bölüm 1-6, 10, 12 ve 13 gerekir. Bunlar koşullu olasılığı, bağımsızlığı, beklenen değeri, yaygın dağılımları ve üstel kuyruk sınırlarını içerir. Ayrıca toplam varyasyon uzaklığını ve simülasyon yöntemlerini de içerir.

T1'den Bölüm 1 ve 2, Kısım 3.1, 3.2, 3.4, 3.5, 4.6 ve 7.4 ve Bölüm 11 gerekir. Bunlar $n$ modülünde aritmetiği, mertebeleri ve ilkel kökleri ve Euler ölçütünü içerir. Ayrıca bir asal modülünde ve $n$ modülünde karekökleri, Jacobi sembolünü, yakınsayanlar için Legendre ölçütünü ve asallar ile çarpanlar için testleri ve yöntemleri de içerir.

Bu kitabın kapanışında A1-A5, D1, F1, N1, N2, N3, N5 ve okul ciltleri de vardır. A5'ten sonlu cisimler ve siklotomik polinomlar, A4'ten bölüm halkaları, A3'ten devirli gruplar ve $\mathbb{Z}^n$'nin alt grupları gerekir. A1'den Gram-Schmidt yöntemi gerekir. D1'den çalışma süreleri ve çizgeler, A2'den ayrık Fourier dönüşümü, N5'ten teta fonksiyonu gerekir. D12 Algoritmalar, D5 Kodlama Teorisi, N8 Fourier Analizi ve T2 Cebirsel Sayı Teorisi kapanışta değildir. Birçok okur bunlarla karşılaşmıştır ve Bölüm 1, 3, 10 ve 11, onlara bağlantı kısımlarıyla biter. Bu bağlantı kısımlarını atlayabilirsiniz. Önce @sec:c9-are-you-ready içindeki testi yapın. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir. @sec:c9-recall, kitabın önceki ciltlerden hatırlattıklarını sıralar.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve bir açılış sorusu; örneğin bir yabancının, bir metni kimin yazdığını nasıl kontrol edebileceği. Bölüm bir teorem ifade etmeden önce küçük bir sistem üzerinde bir cevap hesaplar.
2. Hedefler: bölümden sonra yapabilecekleriniz.
3. Ön koşullar: bu kitabın ve önceki kitapların, bölümün kullandığı bölümleri.
4. Kısımlar. Her kısım tanımlar, ispatlarıyla teoremler ve çözülmüş örnekler verir. Uzun bir ispat, numaralı adımlarla planıyla başlar ve ispat planı izler.
5. Programlar. Her bölümün, kitabın kaynağındaki `examples/C9` klasöründe, Go dilinde bir paketi ve onu kontrol eden testleri vardır.
6. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdiven üzerinde on sekiz, Bölüm 5 ve 10'da yirmi alıştırma. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmı birlikte ister. Üç yıldız (★★★) bir fikir ister ve bazılarının bir ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bazıları araştırma makalelerinden alınmıştır. Bir alıştırma sizden bölümün programıyla hesap yapmanızı, bir alıştırma da Lean'de bir ispat yazmanızı ister. Her alıştırmanın bir çözümü ya da bir ipucu vardır.

Birkaç teorem ispatsız ifade edilir, çünkü ispatları bu kitabın alabileceğinden fazlasını gerektirir. Bölüm 5'teki, küçük kökler üzerine Coppersmith teoremi ile Bölüm 10'daki Minkowski teoremi ve Regev teoremindeki kuantum adımı bunlar arasındadır. Metin bu teoremlerin her birini işaretler ve ispatının nerede bulunacağını söyler.

Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onu okumayı öğretir. Lean kütüphanesi Mathlib'de sonlu cisimler, Legendre ve Jacobi sembolleri, yakınsayanlar, bir eliptik eğrinin grubu, kafesler ve Minkowski teoremi vardır. Onda şifre, güvenlik oyunu, imza ve hatalarla öğrenme yoktur. Bu yüzden bu kitabın Lean alıştırmaları, ispatların içindeki cebirle, saymayla ve eşitsizliklerle çalışır.

## Nasıl okumalı

Bu kitabın ana içeriği indirgemeyle ispatlardır. Her birini kalemle okuyun ve iki oyuncuyu ve aralarındaki mesajları çizin. Her ispata üç soru sorun. Saldırgan ne görür? Zor problem nerede işe girer? Yolda ne kadar kaybedilir? İspatı okuduktan sonra kitabı kapatın ve onu kendi sözlerinizle yeniden yazın.

Kitap dört kurala uyar.

- Aynı küçük sistemler kitap boyunca geri gelir ve birini kullanan bir bölüm onunla bir teoremden önce karşılaşır. Bunlar beş tanedir. İlk ikisi, modülü 1 032 247 olan bir RSA anahtarı ve 2039 modülünde 1019 mertebeli bir gruptur. Ötekiler, 1019 elemanlı cisim üzerindeki üç eliptik eğri, düzlemde bir kafes ve Regev'in şemasının küçük bir durumudur. @sec:c9-recall her birini anlatır.
- Her tanımdan önce bir saldırı ya da bir hesap gelir. Bir güvenlik tanımı önce onu sağlamayan bir şema gösterir ve bir teoremi, küçük sistemlerden biri üzerinde bir kontrol izler.
- Metnin yazdığı her sayıyı bir Go programı yeniden hesaplar, bu yüzden onu siz de yeniden hesaplayabilirsiniz.
- Her bölümde, her birini `figs/C9` klasöründeki bir programın çizdiği 8 ile 10 arasında şekil vardır. Bir nokta sayısı, bir olasılık ya da bir boyut gibi hesaplanmış bir olguyu gösteren her şeklin programı o olguyu kontrol eder.

Kitabın bazı sayılarını şimdi kontrol edebilirsiniz. $N = 1019 \cdot 1013 = 1\,032\,247$ ve $e = 3$ olan RSA anahtarı 2024'ü $2024^3 \bmod N = 461\,920$'ye gönderir. 69 235 ve 95 303 rakam dizgilerinin SHA-256 değerleri aynı 32 bitle başlar. 1019 elemanlı cisim üzerindeki $y^2 = x^3 + 5x + 33$ eğrisinin tam olarak 1019 noktası vardır ve Bölüm 7 bunun neden bir felaket olduğunu gösterir. $(23, 14)$ ve $(37, 23)$'ün bütün tam sayı katsayılı birleşimlerinin kafesi $(1, 3)$ vektörünü içerir ve sıfırdan farklı daha kısa bir vektörü yoktur.

Küçük sistemler öğrenmek içindir. Bu kitaptaki bir program bir fikri gösterir. Çalışma süresini gizlemez, anahtarları çok kısadır ve kimse onda hata aramamıştır. Gerçek verileri onunla ya da bir kitaptan yazdığınız herhangi bir şifreyle korumayın. Go'nun `crypto` paketi gibi, uzmanların bakımını yaptığı bir kütüphane kullanın. Birkaç bölüm, kendi işini yapan paketin adını verir. Yalnızca kendinize ait olan ya da sahibinin sizden bunu istediği sistemlere saldırın.

## Gösterim

Güvenlik parametresi $\lambda$'dır ve verimli bir algoritma, $\lambda$ cinsinden polinom zamanda çalışır. T1, Carmichael fonksiyonu için $\lambda_C(n)$ yazar ve Bölüm 5 $C$ harfini korur, bu yüzden ikisi karışmaz. Bir saldırgan $\mathcal{A}$, bir meydan okuyan $\mathcal{C}$, bir indirgeme $\mathcal{B}$'dir. $\mathcal{A}$'nın avantajı $\mathrm{Adv}$ ile yazılır. $\mathcal{A}$'nın bir $b$ bitini tahmin ettiği bir oyunda bu, $|\Pr[b' = b] - 1/2|$'dir. Sonlu bir $S$ kümesinden düzgün dağılımlı bir seçim için $x \leftarrow S$, $D$ dağılımıyla bir seçim için $x \leftarrow D$ yazarız. $\Pr$, bir oyunun bütün rastgele seçimleri üzerinden olasılıktır; P1 onu $\mathbb{P}$ ile yazar. İki dağılımın toplam varyasyon uzaklığı $\Delta(X, Y)$'dir; P1 onu $d_{TV}$ ile yazar. $\oplus$ işareti kelimelerin bit bit toplamıdır, yani xor'dur, ve $\|$ kelimeleri birleştirir.

Bir şifreleme şeması bir $(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$ üçlüsüdür. Anahtarlar için bir mekanizma $(\mathrm{Gen}, \mathrm{Encaps}, \mathrm{Decaps})$, bir doğrulama kodu $(\mathrm{Gen}, \mathrm{Mac}, \mathrm{Vrfy})$, bir imza şeması ise $(\mathrm{Gen}, \mathrm{Sign}, \mathrm{Vrfy})$'dir. Gizli anahtar $sk$, açık anahtar $pk$'dir. $H$ bir özet fonksiyonu ya da rastgele bir kâhindir.

Bölüm 5'te $N = pq$ bir RSA modülüdür. Bölüm 6, 8 ve 9'da $\mathbb{G}$, üreteci $g$ olan, asal $q$ mertebeli bir gruptur ve çarpım olarak yazılır. Bir eğrinin noktalarının grupları, T4'teki gibi, toplam olarak yazılır. Bölüm 10 ve 11'de $q$ modüldür ve vektörler satırdır. $n$ harfi Bölüm 10'da boyut, Bölüm 11'de $X^n + 1$'in derecesidir. Bir taban matrisinin satırları taban vektörleridir. Genişliği $s$ olan ayrık bir Gauss dağılımının ağırlıkları $e^{-\pi \|x\|^2/s^2}$'dir. Burada $\|x\|$, $x$ vektörünün uzunluğudur; iki kelime arasındaki $\|$ ise onları birleştirir. $s \ge 2$ için $\mathbb{Z}$ üzerindeki standart sapma $s/\sqrt{2\pi}$'ye yakındır. $\log_2$ logaritması tabanıyla yazılır ve tabansız $\log$ doğal logaritmadır. “T4, Teorem 6.9” gibi bir gönderme T4'ün bir sonucunu gösterir.

## Dört kesim

Kesim I, yani Bölüm 1-4, gizli anahtarlar üzerinedir. Bölüm 1 güvenliği oyunlarla tanımlar, Shannon'ın tek kullanımlık anahtar üzerine teoremini ispatlar ve indirgemeyle ispatları tanıtır. Bölüm 2 tek yönlü fonksiyonlardan başlar ve Luby ve Rackoff teoremine kadar, sözde rastgele üreteçler, fonksiyonlar ve permütasyonlar kurar. Bölüm 3 bir anahtarla birçok mesaj şifreler, AES'i ve kiplerini açıklar ve gerçek protokollere yapılan ilk saldırıları gösterir. Bölüm 4 doğrulama kodlarını, özet fonksiyonlarını, Merkle ağaçlarını ve rastgele kâhin modelini işler ve şifrelemeyi doğrulamayla birleştirir.

Kesim II, yani Bölüm 5-7, açık anahtarlar üzerinedir. Bölüm 5 açık anahtarlı şifrelemeyi tanımlar, yalın RSA'nın nasıl başarısız olduğunu gösterir ve dolgulu ve özetli biçimlerin güvenliğini ispatlar. Bölüm 6 Diffie-Hellman problemlerini, ElGamal'ın ve Cramer ile Shoup'un şifrelemesini ve genel algoritmalar için alt sınırı işler. Bölüm 7 eliptik eğriler seçer, zayıf olanlara saldırır ve bir adı bir açık anahtar yapmak için eşleşmeleri kullanır.

Kesim III, yani Bölüm 8 ve 9, imzalar ve ispatlar üzerinedir. Bölüm 8 tek yönlü fonksiyonlardan, RSA'dan ve ayrık logaritmalardan imzalar kurar ve sertifikaları açıklar. Bölüm 9 sıfır bilgi ispatlarını bir simülatörle tanımlar, bir çizgenin 3 renkle boyanmasının böyle bir ispatı olduğunu ispatlar ve konuşmaları, konuşmasız kısa ispatlara dönüştürür.

Kesim IV, yani Bölüm 10 ve 11, kafesler üzerinedir. Bölüm 10 bir kafesin en kısa vektörünü Minkowski teoremiyle sınırlar, tabanları LLL algoritmasıyla indirger ve dönüm noktasına, güvenliğiyle birlikte Regev'in şemasına ulaşır. Bölüm 11 bir halkanın yapısını ekler ve ML-KEM, ML-DSA ve SLH-DSA standartlarını anlatır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. @fig:c9-chapter-graph için kullanılan program, her yolun kullandığı her bölümü ve kısmı içerdiğini kontrol eder.

- Her okur için çekirdek: Bölüm 1-4.
- Açık anahtar yolu: çekirdek, sonra Bölüm 5 ve 6.
- Eğrilere giden yol: açık anahtar yolu, sonra Bölüm 7.
- İmzalara ve ispatlara giden yol: açık anahtar yolu, sonra Kısım 8.1-8.6 ve 8.8 ve Kısım 9.1-9.7. Kısım 8.6'daki EdDSA paragrafını atlayın. O paragraf ve Kısım 8.7, Bölüm 7'yi, Kısım 9.8 ise Bölüm 6 ve 7'yi kullanır.
- Dönüm noktasına giden yol: Bölüm 1, Kısım 4.3 ve 5.1 ve Bölüm 10.
- Kuantum sonrası standartlara giden yol: açık anahtar yolu, sonra EdDSA paragrafı olmadan Kısım 8.1-8.6 ve 8.8, sonra Bölüm 10 ve 11.
- Bir yarıyıllık bir ders: Bölüm 1-6 ile, Kısım 8.6'daki EdDSA paragrafı olmadan, Kısım 8.1-8.6 ve 8.8.
