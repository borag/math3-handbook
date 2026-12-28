---
title: "Bu kitap nasıl kullanılır"
source: content/T3-analytic-number-theory/00-front/01-t3-how-to-use.md
source_hash: "a45157dd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir milyonun altında 78 498 asal vardır. Her birini 7'ye bölün ve onları kalana göre ayırın. 7 asalının kendisi 0 kalanını verir. Öteki asallar altı sınıfa düşer ve bu sınıflardaki sayıları 13 063, 13 065, 13 105, 13 069, 13 105 ve 13 090'dır. Asal sayılarla ilgili hiçbir kural 7 sayısından söz etmez. Yine de altı sınıf, en çok 42 asallık bir farkla eşittir.

Şimdi 997'ye bölün. 996 sınıf vardır ve eşit bir pay yaklaşık 79 asaldır. 951'in sınıfı yalnızca 60, 979'un sınıfı ise 95 asal alır. Demek ki payların büyüklüğü hâlâ aynı mertebededir, ama en büyük hatalar artık payın yaklaşık dörtte biridir. Daha büyük bir bölen için tablo kötüleşir. Örneğin, sınırın küpköküne yakın her $q$ böleninin iyi davrandığının hiçbir ispatı bilinmemektedir.

Bu kitap, hemen hemen hepsinin iyi davrandığını ispatlar. $x$'in neredeyse kareköküne kadar olan bütün $q$ bölenlerini alın, her $q$ için $q$ ile aralarında asal olan sınıflardan hatası en büyük olanı alın ve bu hataları toplayın. Toplam, $x$'e kadar olan asalların sayısından çok daha küçüktür. Bu, Bombieri ve Vinogradov teoremidir, bu kitabın dönüm noktasıdır. Asallar hakkındaki, genelleştirilmiş Riemann hipotezini gerektiriyor gibi görünen birçok ispat yalnızca bu teoremi gerektirir. @fig:t3-chapter-graph, kitabın on iki bölümünü dört kesim içinde ve bunların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:t3-chapter-graph {fig=t3-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla, dört kesimin çerçeveleri içinde. Boyalı olan Bölüm 11'de dönüm noktası vardır. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, oklardan oluşan bir yolla kendisine ulaşılan bölümleri de kullanır. Dönüm noktasının ispatı Bölüm 1-10'un her birinden kısımlar kullanır, ama her birinden yalnızca bazı kısımları; aşağıdaki okuma yolları bunu hesaba katar. Yalnızca, oklardan oluşan başka hiçbir yolun vermediği oklar çizilmiştir.
:::

## Neden okumalı

Asallar çarpmayla tanımlanır, onlar hakkındaki soruların çoğu ise büyüklükle ilgilidir: $x$'e kadar kaç tane vardır, birbirlerinden ne kadar uzaktır, $q$ modülündeki sınıflar arasında nasıl paylaşılırlar? Cebir böyle soruları yanıtlamaz. Dirichlet asalları gerçek bir değişkenin bir fonksiyonuna koydu. Riemann değişkenin karmaşık olmasına izin verdi ve asalların sayısını fonksiyonun sıfırlarından ve kutuplarından okudu.

Yöntemin bir bedeli vardır. Sıfırları bulmak zordur ve bazıları için bildiğimiz yalnızca, belli bir doğruya çok yakın olmadıklarıdır. Bu kitap, bilinen az şeyden ne kadar çok sonuç çıktığını gösterir. Birçok modül üzerinden alınan bir ortalamanın, tek bir modül hakkında bilinmeyenin yerini nasıl tutabildiğini de gösterir.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir dizi, onun toplamları ve onun Dirichlet serisi arasında geçiş yapmak;
- aritmetik fonksiyonların ortalama değerlerini bulmak ve Mertens teoremlerini ispatlamak;
- zeta fonksiyonunu kritik şeritte sınırlamak ve onu bilinen bir hatayla hesaplamak;
- asal sayı teoremini önce hata terimi olmadan, sonra bir hata terimiyle ispatlamak;
- $q$ modülündeki karakterlerle, onların Gauss toplamlarıyla ve L-fonksiyonlarıyla çalışmak;
- aritmetik dizilerdeki asallar hakkındaki Dirichlet teoremini ve onun asimptotik biçimini ispatlamak;
- asalları sıfırlar üzerinden bir dalgalar toplamı olarak yazmak ve Riemann hipotezinin ne verdiğini söylemek;
- Siegel ve Walfisz teoremini kullanmak ve sabitlerini neden kimsenin hesaplayamadığını söylemek;
- üstel toplamları Weyl, van der Corput ve Vinogradov yöntemleriyle sınırlamak;
- büyük eleği ve Bombieri ve Vinogradov teoremini ispatlamak ve kullanmak;
- 2026'da Riemann hipotezi hakkında ne bilindiğini söylemek.

## Bu kitap kimler için

Kitap, T1 Temel Sayı Teorisi'ni ve N5 Karmaşık Analiz'i bitirmiş, bir lisansüstü programının ilk yılındaki öğrenciler içindir. Evde çalışan yetişkinler de onu kullanabilir, çünkü her alıştırmanın bir çözümü ya da ipucu vardır. T7 Modüler Formlar, T9 Elek Yöntemleri, T18 Riemann Zeta Fonksiyonu ve T19 Çember Yöntemi ondan başlar.

Lebesgue integraline, Fourier analizine ya da sayı cisimlerine ihtiyacınız yoktur. Kitap, Fourier analizinden bir olguya ihtiyaç duyduğu yerde onu ispatlar. Önceki kitapların şu parçalarına ihtiyacınız vardır.

- T1'den: Bölüm 1'deki denklikler ve Çin kalan teoremi, Bölüm 2'deki ilkel kökler, Bölüm 3 ve 4'teki Legendre ve Jacobi sembolleri. Her şeyden önce, aritmetik fonksiyonlar üzerine Bölüm 5 ve Chebyshev sınırları üzerine Bölüm 10 gerekir. Kısım 1.7, $n$'yi iki karenin toplamı olarak yazmanın yollarının Bölüm 6'daki sayısını da kullanır.
- N5'ten: Bölüm 3-7'deki kontur integralleri ve rezidüler, Kısım 9.5'teki Schwarz lemması. Bölüm 11'deki Jensen formülü ve Hadamard teoremi ile Bölüm 12'deki gama ve zeta fonksiyonları da gerekir.
- N3'ten: Bölüm 7'deki düzgün yakınsaklık, Bölüm 12'deki Riemann-Stieltjes integrali ve Bölüm 14'teki, trigonometrik polinomların yoğunluğu.
- N2'den: bir kutu üzerinde Fubini teoremi ve bir parametre içeren bir integralin türevi.
- N1'den: harmonik sayılar ve Euler sabiti.

Bu kitabın dayandığı kitaplar arasında A1, F1 ve okul ciltleri de vardır. Önce @sec:t3-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir; bu yüzden yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Sayılarla bir soru. Bu çoğu zaman, kesin bir sayının basit bir formülün yanında durduğu bir tablodur ve bölüm aradaki farkı açıklar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Bir kestirim önce sayılarda görülür. Sonra tanımlar, tam ispatlı teoremler ve daha fazla örnek gelir. Uzun bir ispat, sözlerle anlatılan planıyla başlar. Adı “Dikkat” olan bir kutu, yapılması kolay bir hatanın adını koyar.
5. Algoritmalar. Her bölüm Go dilinde programlarla birlikte algoritmalar verir. Bloklar hâlinde çalışan bir elek, hatası için bir sınırla birlikte zeta fonksiyonu, sıfırlardan elde edilen asallar ve her modül için en büyük hatanın hepsinin birden bulunması bunlara örnektir. Programlar kitabın kaynağındaki `examples/T3` klasöründedir ve sayılarını kontrol eden testlerle birliktedir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de $\zeta(s)$ ve $L(s, \chi)$'nin fonksiyonel denklemleri, Dirichlet teoremi ve hata terimi olmadan asal sayı teoremi vardır; sonuncusu $q$ modülündeki bir sınıf için de vardır. Sıfırsız bölge, büyük elek ve Siegel ve Walfisz teoremi yoktur; bu yüzden sonraki bölümlerin teoremlerinin çoğu hâlâ biçimsel bir ispat bekler. Her bölümde bir Lean alıştırması vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bunların birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları başka araçlar ya da kendilerine ait bir kitap gerektirir. Vinogradov ve Korobov'un sıfırsız bölgesi ve Weil'in Kloosterman toplamları için sınırı bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Yedi bölüm, başlığı “Bağlantı” ile başlayan bir kısımla biter; Bölüm 10, 11 ve 12'nin son kısmı ise planlanan bir cilde doğru ileriye bakar. Bu on kısmın her biri, bölümün, dayanılan kitapların dışındaki bir kitapla nerede buluştuğunu gösterir. Bu kitaplar T2 Cebirsel Sayı Teorisi, T9 Elek Yöntemleri, T18 Riemann Zeta Fonksiyonu, N7 Fonksiyonel Analiz, N8 Fourier Analizi ve N10 Dinamik Sistemler'dir. Bu kitabın sonraki hiçbir kısmı bu on kısımdan birini kullanmaz.

## Nasıl okunur

Bu kitabın ispatlarının çoğu “toplam $x + O(x/\log x)$'tir” gibi bir kestirimle biter. Her ispatı elinizde kalemle okuyun ve her kestirime üç soru sorun.

Birincisi, aşikâr sınırdan daha iyi midir? Mutlak değeri 1 olan $N$ sayının toplamı mutlak değerce en çok $N$'dir. Kestirim yalnızca bundan küçük olduğu aralıkta bir şey söyler. İspatı okumadan önce bu aralığı bulun.

İkincisi, sabit neye bağlıdır? Metin, sabitin bir harfe bağlı olduğu yerde $O_A(\cdot)$ ya da $O_\varepsilon(\cdot)$ yazar. İfadede bir $q$ modülü varsa sabitin $q$'ya bağlı olup olmadığını sorun. Bölüm 8'in tamamı bu soru üzerinedir.

Üçüncüsü, ispat sabit için bir sayı verir mi? Verirse sabite etkin denir. Siegel teoremindeki sabitler etkin değildir: var olduklarını biliriz, ama ispat bize hiçbir değer söylemez.

Birkaç sayı birçok bölümde geri gelir. Her yeni teoremi onların üzerinde test edin.

- Bir milyonun altındaki asallar ve onların küçük bir $q$ modülündeki sınıfları.
- Zeta fonksiyonunun ilk sıfırı, $\frac12 + 14.1347\ldots i$. Onun dalgası, asallardaki en büyük dalgadır.
- 4 modülünde, $4k + 1$'de 1 ve $4k + 3$'te $-1$ olan karakter. L-fonksiyonunun 1'deki değeri $\pi/4$'tür.
- $-163$ diskriminantı. L-fonksiyonunun 1'deki değeri alışılmadık derecede küçüktür ve 0.2029 yüksekliğinde, gerçek eksene yakın bir sıfırı vardır.

## Gösterim

T1'de olduğu gibi $\log$ doğal logaritmadır. $p$ harfi her zaman bir asaldır; $n$, $m$ ve $d$ pozitif tam sayılardır. Bir karmaşık değişken, $\sigma$ ve $t$ gerçek olmak üzere, $s = \sigma + it$'dir. $\zeta(s)$ ya da $L(s, \chi)$'nin kritik şeritteki bir sıfırı $\rho = \beta_\rho + i\gamma_\rho$'dur. İndis yazılır, çünkü indissiz $\gamma$ Euler sabitidir.

$\Lambda$, $\mu$, $\tau$, $\varphi$ ve $\omega$, T1'in fonksiyonlarıdır: von Mangoldt fonksiyonu, Möbius fonksiyonu, bölenlerin sayısı, Euler fonksiyonu ve asal bölenlerin sayısı. $\pi(x)$, $x$'e kadar olan asalların sayısıdır, $\theta(x)$ bunlar üzerinden $\log p$'nin toplamıdır, $\psi(x)$ ise $n \le x$ için $\Lambda(n)$'nin toplamıdır. $\operatorname{li}(x)$ logaritmik integrali, $1/\log t$'nin 2'den $x$'e integralidir. $a$'nın $q$ modülündeki sınıfı için $\pi(x; q, a)$ ve $\psi(x; q, a)$ yazarız.

$q$ modülündeki bir karakter $\chi$'dir, esas karakter $\chi_0$'dır ve $g(\chi)$ Gauss toplamıdır. Birçok kitap onun için $\tau(\chi)$ yazar. $e(x) = e^{2\pi i x}$ koyarız ve $\lVert x \rVert$, $x$ gerçek sayısının en yakın tam sayıya uzaklığıdır.

$f(x) = O(g(x))$, metnin adını verdiği aralıkta, bir $C$ sabitiyle $|f(x)| \le C g(x)$ olduğunu söyler. $f(x) = o(g(x))$, $f(x)/g(x)$'in 0'a yakınsadığını söyler, $f(x) \sim g(x)$ ise 1'e yakınsadığını. $c$ ve $C$ harfleri, satırdan satıra değişebilen pozitif sabitlerdir. Birçok makale $f = O(g)$ için $f \ll g$ yazar. Bu kitap o işareti kullanmaz.

“N5, Kısım 12.7” gibi bir gönderme N5'in bir kısmını gösterir.

## Dört kesim

Kesim I, yani Bölüm 1-3, tam sayılar üzerinden toplamlardan asal sayı teoremine gider. Bölüm 1 bir diziyi bir Dirichlet serisine çevirir ve ortalama değerleri karmaşık analiz olmadan bulur. Bölüm 2 zeta fonksiyonunun kritik şeritteki büyüklüğünü inceler ve onu sıfırları üzerinden bir çarpım olarak yazar. Bölüm 3 asal sayı teoremini kısa bir kontur integraliyle ispatlar. Kesim II, yani Bölüm 4 ve 5, aynısını $q$ modülündeki sınıflar için yapar. Bölüm 4'te karakterler, onların Gauss toplamları ve L-fonksiyonları vardır. Bölüm 5 Dirichlet teoremini ve sınıfların limitte eşit paylar aldığını ispatlar.

Kesim III, yani Bölüm 6-8, hatanın ne kadar büyük olduğunu sorar. Bölüm 6 sıfırsız bölgeler bulur. Bölüm 7 asalları sıfırlar üzerinden bir toplam olarak yazar ve hata terimini bölgeden elde eder. Bölüm 8 modülün $x$ ile birlikte büyümesine izin verir ve Siegel ve Walfisz teoremini ispatlar.

Kesim IV, yani Bölüm 9-12, tek bir sıfır hakkında bilinmeyenin yerine birçok toplam üzerinden bir ortalama koyar. Bölüm 9, $e(f(n))$'nin tam sayılar üzerinden ve asallar üzerinden toplamlarını sınırlar. Bölüm 10, böyle birçok toplamı aynı anda sınırlayan büyük eleği ispatlar. Bölüm 11 ikisini dönüm noktasının ispatında birleştirir. Bölüm 12 Riemann hipotezi üzerinedir: onun başka biçimleri, sıfırlar hakkında ispatlanmış olanlar ve hipotezden çıkanlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kendi kısımlarının kullandığı her kısmı içerir ve @fig:t3-chapter-graph içindeki resmin programı bunu kısım kısım kontrol eder.

- Dönüm noktası: Kısım 1.1-1.6, 2.1-2.6, 2.8, 3.1, 3.2, 4.1-4.8 ve 5.1-5.4. Sonra Kısım 6.1-6.7, 7.2-7.7, 8.2, 8.3, 8.5 ve 8.6 gelir. Son parça Kısım 9.1, 9.2, 9.6, 10.1-10.3, 10.5, 10.8 ve 11.1-11.4'tür.
- T9 Elek Yöntemleri'ne giden yol: dönüm noktasının yolu, Kısım 1.7, 1.8, 10.4, 10.6, 10.7 ve 11.5-11.8 ile birlikte.
- T7 Modüler Formlar'a giden yol: Kısım 1.1-1.6, 2.1-2.5, 4.1-4.7, 7.2, 9.1, 9.2 ve 9.8.
- T18 Riemann Zeta Fonksiyonu'na giden yol: Kısım 1.1-1.8, 2.1-2.8, 3.1-3.4, 3.6 ve 3.8. Sonra Kısım 4.1-4.8, 5.1-5.4, 6.1-6.8, 7.2-7.8, 9.1, 9.2, 9.4 ve 9.5 gelir. Son parça Kısım 10.1-10.3, 10.6 ve 12.1-12.6'dır.
- T19 Çember Yöntemi'ne giden yol: dönüm noktasının yolunun Kısım 8.6'ya kadar olan parçası ve Kısım 9.1-9.3, 9.6 ve 9.7.
- Bir dönemlik bir ders: Bölüm 1-3 ve Kısım 4.1-4.8, 5.1-5.6, 6.1-6.4 ve 7.1-7.6. Hata terimi içeren asal sayı teoremiyle biter.
