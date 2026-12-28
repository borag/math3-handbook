---
title: "Bu kitap nasıl kullanılır"
source: content/T5-local-fields/00-front/01-t5-how-to-use.md
source_hash: "2c535ed1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hepsi birden 0 olmayan ve $7x^2 + 31y^2 = 3z^2$ denklemini sağlayan $x$, $y$, $z$ tam sayılarını arayın. Böyle sayılar yoktur ve bunu 3 modülündeki kalanlar gösterir. Denklem 3 modülünde $x^2 + y^2 \equiv 0$ der. Bir kare 3 modülünde 0 ya da 1 olduğundan hem $x$ hem $y$ 3'e bölünür. O zaman 9 sol tarafı böler, dolayısıyla 3, $z$'yi de böler. $x$, $y$ ve $z$'yi 3'e bölüp yeniden başlayabiliriz ve bu hiç bitmez.

Şimdi tek bir sayıyı değiştirin ve $7x^2 + 31y^2 = 19z^2$ denklemine bakın. 3 modülündeki kalanlar bir çelişki vermez, başka hiçbir modül de vermez. Bu, bir çözüm olduğu anlamına gelir mi? Sayıları pozitif olan ilk çözüm $x = 13$, $y = 6$, $z = 11$'dir, çünkü $7 \cdot 169 + 31 \cdot 36 = 2299 = 19 \cdot 121$ olur. Bir arama onu bulur. Ama daha aramadan var olduğunu bilebilir miyiz?

Bu kitap bilebileceğimizi ispatlar. Katsayıları rasyonel olan, istediğiniz sayıda değişkenli herhangi bir kuadratik form alın. Gerçek sayılarda ve her $p$ asalı için $\mathbb{Q}_p$ cisminde aşikâr olmayan bir sıfırı varsa rasyonel sayılarda da vardır. Bu, Hasse ve Minkowski'nin teoremidir ve bu kitabın dönüm noktasıdır. Her form için yalnızca sonlu sayıda asal önemlidir, dolayısıyla kısa bir hesap soruyu karara bağlar. @fig:t5-chapter-graph, kitabın on iki bölümünü beş kesim içinde ve bunların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:t5-chapter-graph {fig=t5-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla, beş kesimin çerçeveleri içinde. Dönüm noktası, boyalı olan Bölüm 12'dedir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, oklardan oluşan bir yolla kendisine ulaşılan bölümleri de kullanır. Yalnızca, oklardan oluşan başka hiçbir yolun vermediği oklar çizilmiştir. $\mathbb{Q}_p$ üzerinde dönüm noktasının ispatı, aşağıdaki okuma yollarının gösterdiği gibi, Bölüm 1, 2, 3 ve 11'in yalnızca birkaç kısmını gerektirir.
:::

## Neden okumalı

$\mathbb{Q}_p$ cismi, bir $p$ asalının kuvvetlerinin bir denklem hakkında bildiklerini toplar. Tamdır, dolayısıyla analizin yöntemleri onda işler: Newton yöntemi, kuvvet serileri, kompakt kümeler. Geometrisi gerçek sayı doğrusununkinden daha basittir, çünkü bir toplam hiçbir zaman en büyük teriminden büyük değildir. Bir sayı cisminin asal idealleri tek bir asal elemana dönüşür ve tek türlü çarpanlama geri gelir.

Yerel cisim bu türden bir cisimdir: $\mathbb{Q}_p$, onun sonlu bir genişlemesi ya da sonlu bir cisim üzerinde bir kuvvet serileri cismi. Sayı teorisiyle uğraşanlar bir soruyu önce bütün yerel cisimlerde inceler, sonra cevapların birlikte ne söylediğini sorar. Kuadratik formlar için cevaplar her şeyi söyler. Derecesi 3 ve 4 olan eğriler için söylemez ve kitap bunu gösteren bir denklemle biter.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir cismin bütün mutlak değerlerini bulmak ve aynı anda birkaç yerde yaklaştırmak;
- $\mathbb{Q}_p$ üzerindeki bir polinomu Hensel lemmasıyla ve Newton çokgeniyle çarpanlarına ayırmak;
- bir yerel cismin çarpımsal grubunu, logaritmasıyla ve $m$-inci kuvvetleriyle birlikte betimlemek;
- bir genişlemenin dallanmamış mı, uysal mı, yoksa vahşi mi olduğuna karar vermek ve dallanma gruplarını bulmak;
- bir sayı cisminin diskriminantını, her seferinde tek bir asalla ilgilenerek hesaplamak;
- Witt vektörlerini toplamak ve çarpmak ve hangi halkaları betimlediklerini söylemek;
- $\mathbb{F}_q(t)$ cismi ve yerleriyle, $\mathbb{Q}$ ve asallarıyla olduğu gibi çalışmak;
- Hilbert sembolünü hesaplamak ve $\mathbb{Q}$ üzerindeki bir kuadratik formun bir rasyonel sıfırı olup olmadığına karar vermek;
- Hasse-Minkowski teoremini ispatlamak ve ilkesinin nerede durduğunu göstermek.

## Bu kitap kimler için

Kitap, T2 Cebirsel Sayı Teorisi'ni ve G1 Topoloji'yi bitirmiş, lisansüstü programın birinci yılındaki öğrenciler içindir. Evde çalışan yetişkinler de onu kullanabilir, çünkü her alıştırmanın bir çözümü ya da ipucu vardır. T6 Sınıf Cisimleri Teorisi ve A21 p-adik Grupların Temsilleri ondan başlar.

Önceki kitapların şu parçalarına ihtiyacınız vardır.

- T2'den: Bölüm 11'deki $\mathbb{Q}_p$ cismi ve bir sayı cisminin yerleri; Bölüm 4'teki, bir asalın bir genişlemede nasıl çarpanlarına ayrıldığı, diferent ve Frobenius elemanıyla birlikte. Bu kitabın Bölüm 12'si, T2'nin Kısım 10.6'sındaki, aritmetik dizilerdeki asallar hakkındaki Dirichlet teoremini kullanır.
- G1'den: Bölüm 5'teki kompakt ve yerel kompakt uzaylar.
- A7'den: Bölüm 5'teki tam kapanış, Bölüm 8'deki tamlama ve Bölüm 10'daki ayrık değerleme halkaları.
- A5'ten: Bölüm 5'teki sonlu cisimler, Bölüm 6'daki Galois teorisinin temel teoremi, Bölüm 8'deki devirli genişlemeler ve Bölüm 12'deki sonsuz Galois grupları.
- A2'den: Bölüm 10'daki bilineer ve kuadratik formlar. A6'dan: Bölüm 13'teki kuaterniyon cebirleri.
- T1'den: Bölüm 3 ve 4'teki Legendre sembolü ve karesel karşılıklılık ve Bölüm 6'daki kare toplamları.

Kohomolojiye, Haar ölçüsüne ya da şemalara ihtiyacınız yoktur. Önce @sec:t5-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir; bu yüzden yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Sayılarla bir soru. Çoğu zaman bu, $\mathbb{Q}_2$'de, $\mathbb{Q}_3$'te ya da $\mathbb{Q}_5$'te, içinde bir sürpriz olan bir hesaptır ve bölüm bu sürprizi açıklar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Genel bir ifade önce sayılarla görülür. Sonra tanımlar, tam ispatlı teoremler ve daha fazla örnek gelir. Uzun bir ispat, sözlerle anlatılan planıyla başlar. Adı “Dikkat” olan bir kutu, yapılması kolay bir hatanın adını koyar.
5. Algoritmalar. Her bölüm Go dilinde programlarla birlikte algoritmalar verir. Bir çarpanlara ayırmanın yükseltilmesi, Newton çokgeni, Witt vektörlerinin toplamı ve bir kuadratik form için karar bunlara örnektir. Programlar kitabın kaynağındaki `examples/T5` klasöründedir ve sayılarını kontrol eden testlerle birliktedir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de mutlak değerlerin genişletilmesi, Krasner lemması, diferent ve Witt vektörleri halkası vardır. Eylemsizliğin üstündeki dallanma grupları, Hilbert sembolü ve Hasse-Minkowski teoremi yoktur; bu yüzden bu kitabın birçok teoremi hâlâ biçimsel bir ispat bekler. Her bölümde bir Lean alıştırması vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bunların birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları başka araçlar ya da kendilerine ait bir kitap gerektirir. Hasse-Arf teoremi ve Ax-Kochen teoremi bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler; bu kitabın hiçbir ispatı onları kullanmaz. Bölüm 2 ve 12, başlığı “Bağlantı” ile başlayan bir kısımla biter. Bu kısım, bölümün, burada ihtiyacınız olmayan bir kitapla nerede buluştuğunu gösterir: N6 Ölçü ve T4 Eliptik Eğriler. Bu kitabın sonraki hiçbir kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okunur

Hesaplayın. Bütün yerel cisimler hakkındaki bir ifade $\mathbb{Q}_2$ hakkında bir şey söyler ve onu orada kalemle test edebilirsiniz. Her teoreme üç soru sorun.

Birincisi, teorem, $p$ tek sayıyken $\mathbb{Q}_p$ için ne söyler, $p = 2$ için ne söyler? 2 asalı çoğu zaman zor durumdur ve bu kitabın örnekleri önce oraya gider.

İkincisi, teorem $\mathbb{F}_q((t))$ için de geçerli midir? Bu cismin karakteristiği $p$'dir ve toplarken hiç elde ortaya çıkmaz. Birçok ispat $\mathbb{Q}_p$ için olanla aynıdır. Aynı olmadıkları yerde metin hangi adımın bozulduğunu söyler ve Bölüm 10 orada ne olduğunu gösterir.

Üçüncüsü, duyarlık nedir? Bir bilgisayar sonlu sayıda basamak saklar. İyi bir teorem, girdinin kaç basamağının cevabı belirlediğini söyler. Hensel lemması ve Krasner lemması bu türdendir.

Birkaç cisim birçok bölümde geri gelir. Her yeni teoremi onların üzerinde test edin.

- $\mathbb{Q}_2$'nin yedi kuadratik genişlemesi. Bunlardan yalnız biri dallanmamıştır, öteki altısı vahşidir.
- Mertebesi $p$, $p^2$, $p^3$ ve böyle devam eden bir $\zeta$ birim kökü için $\mathbb{Q}_p(\zeta)$ cisimleri.
- $x^3 - 2$ ve $x^3 - 3$'ün $\mathbb{Q}_3$ üzerindeki parçalanma cisimleri. Galois grupları değişmeli değildir.
- $\mathbb{F}_2((t))$ cismi ve onun sonsuz sayıdaki kuadratik genişlemesi.

## Gösterim

$K$ taban cisimdir. Bölüm 1-3'te onun bir $|x|$ mutlak değeri vardır. Bölüm 4'ten itibaren, bir kısım başka bir şey söylemedikçe, $K$ ayrık bir değerlemeyle tamdır ve $L$, $K$'nin bir genişlemesidir. $K$'nin, değerleri $\mathbb{Z}$ ve $\infty$ olan değerlemesi için $v_K$ yazarız. Tam sayılar halkası $\mathcal{O}_K$, onun maksimal ideali ise $\mathfrak{m}_K$'dir. T2, bir sayı cisminin tam sayıları için $\mathcal{O}_K$ yazar. Her iki halkaya da ihtiyacı olan bir bölüm hangisini kastettiğini söyler.

$K$'nin bir yerel üreteci $\pi$, $L$'nin bir yerel üreteci $\Pi$'dir. Kalan sınıfı cisimleri $k$ ve $\ell$'dir ve $k$ sonlu olduğunda $q$, $k$'nin eleman sayısıdır. Dallanma indeksi $e$, kalan sınıfı derecesi $f$'dir. $\mathcal{O}_K$'nin birimleri $U_K$'dir ve $U_K^{(n)}$, $\pi^n$ modülünde 1 olan birimlerin grubudur.

“Yerel cisim”, ayrık bir değerlemesi ve sonlu bir kalan sınıfı cismi olan bir tam cisim demektir. Birçok kitap $\mathbb{R}$ ve $\mathbb{C}$'yi de yerel cisimler arasında sayar. Bu kitap onlara Arşimetçi yerel cisimler der ve bir ifade onlar için de geçerli olduğunda adlarını verir.

Grubu $G$ olan bir Galois genişlemesi için dallanma grupları alt numaralamada $G_i$, üst numaralamada $G^v$'dir. Numaralama, Serre'in *Local Fields* kitabındakidir: $G_0$ eylemsizlik grubudur. T2'de olduğu gibi, diferent $\mathfrak{D}_{L/K}$, diskriminant $\mathfrak{d}_{L/K}$'dir.

$\langle a_1, \ldots, a_n \rangle$, $a_1x_1^2 + \cdots + a_nx_n^2$ kuadratik formudur. Hilbert sembolü $(a, b)$'dir ve $(a, b)_v$, $\mathbb{Q}$'nun $v$ yerindeki semboldür; burada $v$ bir asaldır ya da $\infty$'dur. Hasse değişmezi, $(a_i, a_j)$ sembollerinin $i < j$ üzerinden çarpımıdır. Bazı kitaplar $i \le j$ alır ve başka bir işaret bulabilir; bu yüzden karşılaştırmadan önce hangi kuralın kullanıldığını kontrol edin.

“T2, Kısım 11.4” gibi bir gönderme T2'nin bir kısmını gösterir.

## Beş kesim

Kesim I, yani Bölüm 1-4, tek bir tam cismi inceler. Bölüm 1, bir cismin mutlak değerlerini bulur ve denk olmayan mutlak değerlerin bağımsız olduğunu ispatlar. Bölüm 2, bir cismi tamlar ve hangi cisimlerin yerel cisim olduğunu söyler. Bölüm 3, çözümleri ve çarpanlara ayırmaları kalan sınıfı cisminden yükseltir. Bölüm 4, birimleri betimler ve bütün yerel cisimleri listeler.

Kesim II, yani Bölüm 5 ve 6, sonlu genişlemelere geçer. Bölüm 5, mutlak değeri genişletir ve bir polinomun köklerinin büyüklüklerini Newton çokgeninden okur. Bölüm 6, bir genişlemeyi dallanmamış bir kısma, uysal bir kısma ve vahşi bir kısma ayırır.

Kesim III, yani Bölüm 7 ve 8, vahşi kısmı ölçer. Bölüm 7'de dallanma grupları ve Herbrand teoremi vardır. Bölüm 8, diferenti ve böylece bir sayı cisminin diskriminantını bunlardan bulur.

Kesim IV, yani Bölüm 9 ve 10, 0 ve $p$ karakteristiklerini karşılaştırır. Bölüm 9, Witt'in eldeler için formülleriyle, karakteristiği $p$ olan bir cisimden karakteristiği 0 olan bir halka kurar. Bölüm 10, $\mathbb{F}_q(t)$'nin aritmetiğini yapar.

Kesim V, yani Bölüm 11 ve 12, kuadratik formlar üzerinedir. Bölüm 11, onları bir yerel cisim üzerinde Hilbert sembolüyle sınıflandırır. Bölüm 12, dönüm noktasının ispatında bütün yerleri birleştirir. Sonra hangi sayıların üç karenin toplamı olduğunu gösterir ve ilkenin yanlış olduğu, derecesi 4 olan bir denklem verir.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kendi kısımlarının kullandığı her kısmı içerir ve @fig:t5-chapter-graph içindeki resmin programı bunu kısım kısım kontrol eder.

- Dönüm noktasına giden en kısa yol: Kısım 1.1-1.5, 2.1-2.4, 2.6, 3.4, 11.1-11.7 ve 12.1-12.6. Bu yol Bölüm 11'i, Kısım 7.8'in yerine Kısım 11.5'in doğrudan ispatıyla, yalnızca $\mathbb{Q}_p$ için okur.
- T6 Sınıf Cisimleri Teorisi'ne giden yol: Bölüm 1-8 ve Kısım 9.1-9.4, 9.8, 10.1-10.3 ve 11.1-11.8.
- T14 p-adik Hodge Teorisi'ne giden yol: Bölüm 1-9 ve Kısım 10.7 ve 10.8. T14, T6 ve T12'yi de gerektirir.
- A21 p-adik Grupların Temsilleri'ne giden yol: Bölüm 1-6.
- Fonksiyon cisimleri: Bölüm 1-8 ve Bölüm 10.
- İki yarıdan oluşan, bir dönemlik bir ders. Birinci yarı Kısım 1.1-1.8, 2.1-2.8, 3.1-3.6, 4.1-4.8 ve 5.1-5.7'dir. Sonra Kısım 6.1-6.5, 11.1-11.7 ve 12.1-12.4 gelir. Bu ders de Bölüm 11'i yalnızca $\mathbb{Q}_p$ için okur ve dönüm noktasıyla biter.
