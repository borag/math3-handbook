---
title: Bu kitap nasıl kullanılır
source: content/T4-elliptic-curves/00-front/01-t4-how-to-use.md
source_hash: "137d95f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Diofantos, bir küpten bir sayı kadar fazla olan bir kare aramıştı. $y^2 = x^3 - 2$ eğrisini ve onun $(3, 5)$ noktasını alın, çünkü $25 = 27 - 2$. $(3, 5)$ noktasındaki teğet eğriyi $(129/100, 383/1000)$ noktasında yeniden keser ve bu noktanın yansıması olan $2(3,5) = (129/100, -383/1000)$ yeni bir rasyonel noktadır. Newton bunun ardındaki geometriyi görmüştü: bir doğru bir kübiği üç noktada keser, bu yüzden iki rasyonel nokta bir üçüncüsünü verir. Bu kitap bu kuralı bir gruba dönüştürür. Seçilmiş bir $O$ noktası olan, tekil olmayan bir kübik eğri alın. Koordinatları bir cisimde olan noktaları, birim elemanı $O$ olan bir değişmeli grup oluşturur. $\mathbb{Q}$ üzerinde bu grup sonlu üreteçlidir; bu, kitabın dönüm noktası olan Mordell teoremidir. Sonlu bir cisim üzerinde grup sonludur ve büyüklüğü cismin büyüklüğüne yakındır. $\mathbb{C}$ üzerinde grup bir simittir, yani N5'in bir kafesten kurduğu simit. @fig:t4-chapter-graph içindeki resim, kitabın beş kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:t4-chapter-graph {fig=t4-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, beş kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Bir kesim, kendisine okların oluşturduğu bir yolla ulaşan her kesimi de kullanır; bu yüzden her üst kesim kendisinden önceki bütün kesimleri kullanır.
:::

## Neden okumalı

Eliptik eğriler üç yolun kesiştiği yerde durur. Birincisi en eskisidir: denklemlerin rasyonel çözümleri. Kongrüent sayı problemi, hangi tam sayıların kenarları rasyonel olan dik üçgenlerin alanı olduğunu sorar ve bu, $y^2 = x^3 - n^2x$ eğrisinin rasyonel noktaları hakkında bir sorudur. İkinci yol kriptografidir. Sonlu bir cisim üzerindeki bir eğrinin nokta grubunda bir ayrık logaritma problemi vardır ve iyi seçilmiş bir eğride bilinen en iyi saldırılar üstel zaman alır. Bu yüzden telefonunuzun ve tarayıcınızın gizli anahtar değişimlerinin çoğu eliptik eğriler üzerindeki noktalarla hesap yapar. Aynı gruplar Lenstra'nın çarpanlara ayırma yöntemini de verir. Üçüncü yol Fermat'nın son teoremidir. Frey, $a^p + b^p = c^p$ denkleminin bir çözümüne bir eğri bağladı ve Ribet bu eğrinin modüler olamayacağını ispatladı. Wiles, Taylor ile birlikte, bu eğrinin modüler olması gerektiğini ispatladı; dolayısıyla böyle bir çözüm var olamaz. Kitap bu teoremle ve Milenyum Problemlerinden biri olan Birch ve Swinnerton-Dyer sanısıyla biter.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$ ve $\mathbb{F}_p$ üzerinde bir kübiğin noktalarını kiriş-teğet kuralıyla toplamak ve kuralın bir grup verdiğini ispatlamak;
- rasyonel noktası olan bir kübiği Weierstrass biçimine getirmek, diskriminantını ve j-değişmezini hesaplamak;
- tam sayı katsayılı bir eğrinin sonlu mertebeli bütün rasyonel noktalarını Nagell-Lutz teoremiyle ve asallar modülünde indirgemeyle bulmak;
- mertebesi 2 olan bir rasyonel noktası bulunan eğriler için Mordell teoremini yükseklikler ve iniş yoluyla ispatlamak;
- küçük $n$ için $y^2 = x^3 - n^2x$ eğrisinin rankını 2-iniş ile hesaplamak ve yöntemin nerede başarısız olabileceğini söylemek;
- bir eğrinin $\mathbb{F}_p$ üzerindeki noktalarını saymak, Hasse sınırını ispatlamak ve bu sınırı bir noktanın mertebesini bulmak için kullanmak;
- eliptik eğri Diffie-Hellman yöntemini ve Lenstra'nın çarpanlara ayırma yöntemini çalıştırmak ve bir eğrinin ayrık logaritmasına karşı bilinen en iyi saldırıların neden üstel zaman aldığını açıklamak;
- $\mathbb{C}$ içindeki bir kafes ile bir $y^2 = 4x^3 - g_2x - g_3$ eğrisi arasında geçiş yapmak ve eğrinin sonlu mertebeli noktalarını kafesten okumak;
- küçük dereceli izojenileri Vélu formülleriyle, Weil eşleşmesini de küçük örneklerde hesaplamak;
- $\mathbb{Q}$ üzerinde karmaşık çarpımı olan eğrilerin j-değişmezlerini, sınıf sayısı bir olan her mertebe için birer tane olmak üzere sıralamak;
- $n < 1000$ olan bir sayının kongrüent sayı olup olmadığına Tunnell ölçütüyle karar vermek ve ölçütün neye dayandığını söylemek;
- Birch ve Swinnerton-Dyer sanısını ve modülerlik teoremini ifade etmek, ikisini de kondüktörü 37 olan eğri üzerinde kontrol etmek ve Fermat'nın son teoreminin ispatının ana hatlarını izlemek.

## Bu kitap kimler için

Kitap, T1 Temel Sayılar Teorisi, A5 Galois Teorisi ve N5 Karmaşık Analiz kitaplarını bitirmiş, üniversitenin üçüncü yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de yazılmıştır. Üçüncü yılın sayılar teorisi kitabıdır. T10 Değişmeli Çeşitler, T12 Galois Temsilleri, T16 Eliptik Eğrilerin Aritmetiği ve C9 Kriptografi ondan başlar.

T1'in Bölüm 1 ile 4 arası ve Bölüm 6 ile 9 arası gerekir: denklikler, ilkel kökler, karesel kalanlar ve karşılıklılık, ve en önemlisi Bölüm 9'daki Diofant denklemleri. O bölüm bir çemberin rasyonel noktalarını bir noktasından geçen doğrularla buldu ve $x^4 + y^4 = z^2$ denkleminin pozitif tam sayılarda çözümü olmadığını iniş yoluyla ispatladı. İki fikir de bu kitabın ilk dört bölümünde geri gelir. Bölüm 3 ayrıca T1, Kısım 10.2'deki $p$-adik değerlemeyi, Bölüm 7 ise T1, Bölüm 11'deki çarpanlara ayırma yöntemlerini kullanır.

A5'in çekirdeği, yani Bölüm 1, 2, 4 ve 6, ayrıca Bölüm 5, 7, 10 ve 12 gerekir. Bunlar cisim genişlemelerini ve derecelerini, parçalanma cisimlerini, Galois teorisinin temel teoremini, sonlu cisimleri ve onların Frobenius otomorfizmasını, bir polinomun diskriminantını ve ters limitleri kapsar. Bu kitabın Bölüm 4'ü ayrıca A5, Bölüm 8'deki Kummer genişlemelerini kullanır. Bölüm 1 ayrıca A5, Bölüm 11'deki cebirsel kapanışı ve Lüroth teoremini kullanır. A3'ten sonlu üreteçli değişmeli grupların yapı teoremi (A3, Bölüm 8) gerekir.

N5'in çekirdeği, yani Bölüm 1 ile 6 arası, ayrıca Bölüm 11 ile 13 arası gerekir. N5'in Bölüm 12 ve 13'ünün kullandığı N5, Kısım 8.6 ile Kısım 9.1 ve 9.2 de gerekir. N5'in Bölüm 13'ü periyot kafesini, Weierstrass $\wp$ fonksiyonunu ve onun diferansiyel denklemini, $\mathbb{C}$ üzerindeki eliptik eğriyi ve bir kafesin j-değişmezini kurdu. Bu kitabın Bölüm 8'i oradan başlar. Bölüm 6 ve 12, N5, Bölüm 12'deki Riemann zeta fonksiyonunu ve onun Euler çarpımını kullanır.

Bu kitabın dolaylı olarak dayandığı kitaplar arasında A1 ile A4 arası, F1, N1 ile N3 arası ve okul ciltleri de vardır. Önce @sec:t4-are-you-ready kısmındaki testi çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten T1, A3, A5 ya da N5 kısmının adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım, elle hesap yapabileceğiniz bir eğriyle başlar, sonra tanımları, tam ispatlarıyla teoremleri ve başka örnekleri verir. Uzun bir ispat, planını numaralı adımlarla vererek başlar ve ispat bu planı izler. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Bazı kısımlar, Go dilinde bir programla birlikte bir algoritma verir. Programlar, kitabın kaynağındaki `examples/T4` klasöründedir ve onları kontrol eden testlerle birliktedir.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden ve kitaplardan alınmıştır. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları lisansüstü kitapların araçlarını gerektirir. $\mathbb{Q}$ üzerindeki eğrilerin burulması hakkındaki Mazur teoremi, modülerlik teoremi ve Tunnell teoremi bunlar arasındadır. Metin her birini işaretler, ispatının nerede bulunacağını söyler ve teoremi örnekler üzerinde kontrol eder.

Bu kitapta Lean kodu içeren kutu yoktur. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Bu kitabın birçok tanımı serinin kütüphanesinde Lean ile yazılmıştır ve her bölümde Lean ile yapılan bir alıştırma vardır. F1, Bölüm 12 Lean okumayı öğretir. Lean kütüphanesi Mathlib'de Weierstrass denklemleri, bunların değişmezleri ve nokta grubu vardır. Mathlib'de Hasse sınırı, Nagell-Lutz teoremi ve $\mathbb{Q}$ üzerinde Mordell teoremi yoktur; bu yüzden bunların henüz Lean ispatı yoktur.

## Nasıl okunmalı

Bu kitabın asıl içeriği ispatlardır. Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Dört eğri her bölümde geri gelir.

- $y^2 = x^3 - 2$ üzerinde $(3, 5)$ noktasının mertebesi sonsuzdur ve $2(3, 5) = (129/100, -383/1000)$ olur.
- $y^2 = x^3 + 1$ üzerinde rasyonel noktalar $O$, $(-1, 0)$, $(0, \pm 1)$ ve $(2, \pm 3)$ noktalarıdır. Bunlar mertebesi 6 olan devirli bir grup oluşturur.
- $y^2 = x^3 - x$ üzerinde rasyonel noktalar $O$, $(0, 0)$ ve $(\pm 1, 0)$ noktalarıdır. Başka nokta olmaması, 1'in kongrüent sayı olmadığını söyler.
- Kondüktörü 37 olan $y^2 + y = x^3 - x$ eğrisinde $(0, 0)$ noktası bütün rasyonel noktaları üretir. $P = (0, 0)$ için $P$'nin $2P$ ile $6P$ arasındaki katları $(1, 0)$, $(-1, -1)$, $(2, -3)$, $(1/4, -5/8)$ ve $(6, 14)$ noktalarıdır.

Genel bir teoremi okumadan önce onu bu eğrilerden biri üzerinde kontrol edin.

Her grup işlemini çizin. $\mathbb{R}$ üzerinde eğriyi, iki noktadan geçen doğruyu ve doğrunun eğri üzerindeki üçüncü noktasını çizin. $\mathbb{F}_p$ üzerinde noktaları $p$ çarpı $p$ bir ızgarada noktalar olarak, iki noktadan geçen doğruyu da $p$ modülünde sarılmış olarak çizin. $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisinin 9 noktası vardır ve grubu mertebesi 9 olan devirli bir gruptur. Bu eğri, tamamı çizilebilecek kadar küçüktür.

Küçük bir durumu elle yaptıktan sonra bölümün programını çalıştırın. Bilgisayar yüksekliklerde, büyük cisimler üzerindeki nokta sayımlarında ve çarpanlara ayırmada yardımcı olur. Örneğin Lenstra yöntemi, $y^2 = x^3 + 5x - 5$ eğrisi ve $(1, 1)$ noktasıyla $455\,839 = 599 \cdot 761$ sayısının 599 çarpanını bulur.

## Gösterim

$K$ bir cisimdir ve $\overline{K}$, A5'teki gibi, $K$'nin bir cebirsel kapanışıdır. $\mathbb{P}^2(K)$, $K$ üzerindeki projektif düzlemdir ve $[x : y : z]$, A1'deki gibi, bu düzlemin homojen koordinatlarla yazılmış bir noktasıdır. $O = [0 : 1 : 0]$, Weierstrass biçimindeki bir eğrinin sonsuzdaki noktasıdır. $E$ bir eliptik eğridir ve $E(K)$, koordinatları $K$'de olan noktalarının $O$ ile birlikte oluşturduğu gruptur. $P + Q$ bu grupta iki noktanın toplamıdır ve $P * Q$, $P$ ile $Q$'dan geçen doğrunun üçüncü noktasıdır. $nP$, $P$'nin $n$ kopyasının toplamıdır.

Bir Weierstrass denklemi $y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6$ biçimindedir; $a_5$ yoktur. $b_2, b_4, b_6, b_8, c_4, c_6$, Bölüm 2'nin $a_i$'lerden kurduğu niceliklerdir. $\Delta$ denklemin diskriminantıdır ve $j = c_4^3/\Delta$ onun j-değişmezidir. $y^2 = f(x)$ için $\Delta = 16\,\Delta(f)$ olur; burada $\Delta(f)$, A5'teki diskriminanttır. $\psi_n$ ve $\varphi_n$, Bölüm 3'ün bölme polinomlarıdır. $E[n]$, $nP = O$ olan $P$ noktalarının grubudur ve $E(\mathbb{Q})_{\mathrm{tors}}$, sonlu mertebeli noktaların alt grubudur. $r$, $E(\mathbb{Q})$ grubunun rankıdır. $H$ bir rasyonel sayının ya da bir noktanın yüksekliğidir, $h = \log H$ ve $\hat h$ kanonik yüksekliktir.

Sonlu bir cisim üzerinde $a_p = p + 1 - \#E(\mathbb{F}_p)$ Frobenius'un izidir ve $\varphi$, $(x, y) \mapsto (x^p, y^p)$ Frobenius endomorfizmasıdır. Başka yerlerde $\varphi$ herhangi bir izojenidir, $\deg \varphi$ onun derecesidir ve $\hat\varphi$ onun dualidir. $\operatorname{End}(E)$, $E$'nin endomorfizma halkasıdır. $e_n$, $E[n]$ üzerindeki Weil eşleşmesidir ve $T_\ell(E)$, bir $\ell$ asalındaki Tate modülüdür. $h(D)$, bir $D$ diskriminantının sınıf sayısıdır. $N$, $\mathbb{Q}$ üzerindeki bir eğrinin kondüktörüdür ve $L(E, s)$ onun L-fonksiyonudur. Kiril harfi Ш, Tate-Shafarevich grubunu adlandırır.

Bu kitapta $h$ bir yüksekliktir, sayısal bir yöntemin adımı değildir; Bölüm 10'daki $h(D)$ ise bir $D$ diskriminantının sınıf sayısıdır. $\varphi$ eğriler arasında bir dönüşümdür, Euler fonksiyonu değildir; $N$ de bir kondüktördür, bir sıfır uzayı ya da bir norm değildir. “T1, Kısım 9.3” gibi bir gönderme, T1'in bir kısmını gösterir.

## Beş kesim

Kesim I, Bölüm 1 ve 2, eğrileri ve onların grubunu verir. Projektif düzlemi, doğruların kübiklerle kesişmesini, tekil ve tekil olmayan kübikleri içerir. Sonra kiriş-teğet kuralı, bu kuralın bir grup verdiğinin ispatı ve Weierstrass denklemleri gelir. Kesim II, Bölüm 3 ile 5 arası, rasyonel noktalar hakkındadır: sonlu mertebeli noktalar ve Nagell-Lutz teoremi, yükseklikler ve Mordell teoremi, 2-iniş ile ranklar. Kesim III, Bölüm 6 ve 7, sonlu cisimler üzerinde nokta sayar, ispatını Kısım 9.4'ün tamamladığı Hasse sınırını verir ve grupları kriptografi ve çarpanlara ayırma için kullanır. Kesim IV, Bölüm 8 ile 10 arası, $\mathbb{C}$ üzerine geçer: karmaşık bir tor olarak eğri, izojeniler ve endomorfizmalar ve karmaşık çarpıma ilk bakış. Kesim V, Bölüm 11 ve 12, iki ünlü problemi ele alır. Bunlar, Tunnell teoremiyle birlikte kongrüent sayılar ve modülerlik ile Fermat'nın son teoremiyle birlikte Birch ve Swinnerton-Dyer sanısıdır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Her okur için çekirdek: Bölüm 1 ile 4 arası.
- Rasyonel noktalara giden yol: çekirdek, sonra Bölüm 5, 6, 8, 11 ve 12.
- Kriptografiye ve hesaplamaya giden yol (C9): Bölüm 1 ile 4 arası ve 6 ile 9 arası.
- Karmaşık çarpıma ve modüler formlara giden yol (T12 ve T16): çekirdek, sonra Bölüm 5, 6, 8, 9, 10 ve 12.
- Bir dönemlik ders: Bölüm 1 ile 7 arası, proje olarak da Bölüm 11. Kısım 9.4, Hasse sınırının ispatını tamamlar.
