---
title: C9'un T4 ve P1'den hatırlattıkları
source: content/C9-cryptography/00-front/03-c9-recall.md
source_hash: "32b6cd63"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitap, T4'ün, P1'in ve kapanışının kalanının tanımladıklarını yeniden tanımlamaz. Bu sayfa, bölümlerin onları ilk kullandığı sırayla, her düşünce grubu için kısa bir paragrafla hatırlattıklarını sıralar. Her paragraf önceki ciltlerin etiketlerini adlandırır, böylece tanımı ya da teoremi doğrudan açabilirsiniz. Sayfa, kitap boyunca geri gelen küçük sistemlerle biter. Kısa bir Python programı bu sayfanın her sayısını kontrol etti.

## Bölüm 1'den başlayarak kullanılanlar

**Koşullu olasılık.** P1 $\mathbb{P}(A \mid B)$'yi tanımladı (@def:conditional-probability), toplam olasılık yasasını ve Bayes kuralını ispatladı (@thm:total-probability, @thm:bayes). Birleşim sınırı, bir birleşimin olasılığının en çok olasılıkların toplamı olduğunu söyler (@thm:union-bound). Her bölüm bu kuralları kullanır ve Bölüm 1 mükemmel gizliliği onlarla yazar.

**Beklenen değer ve eşitsizlikleri.** Kesikli bir rastgele değişkenin beklenen değeri, değerlerinin, olasılıkları ağırlık olarak alınan toplamıdır (@def:expectation-discrete). Markov eşitsizliği, negatif olmayan bir değişkenin büyük olması olasılığını sınırlamak için ortalamayı kullanır (@thm:markov-inequality). Chebyshev eşitsizliği varyansı kullanır (@thm:chebyshev-inequality), Jensen eşitsizliği ise konveks bir $\varphi$ için $\varphi(\mathbb{E}[X])$ ile $\mathbb{E}[\varphi(X)]$'i karşılaştırır (@thm:jensen). Bölüm 2, yalnızca ikişer ikişer bağımsız olan değişkenler için Chebyshev eşitsizliğini gerektirir. Bölüm 8 ve 9 Jensen eşitsizliğini, bir saldırganı iki kez çalıştıran algoritmalar için kullanır.

**Kuyruk sınırları.** Değerleri uzunluğu 1 olan bir aralıkta bulunan $n$ bağımsız değişkenin ortalaması, beklenen değerinden en çok $2e^{-2n\varepsilon^2}$ olasılıkla $\varepsilon$ ya da daha fazla sapar (@thm:hoeffding). Chernoff sınırı aynı türdendir (@thm:chernoff-bound). Bölüm 1 onunla küçük bir avantajı kesinliğe yakın bir duruma getirir.

**İki dağılımın uzaklığı.** Toplam varyasyon uzaklığı, iki dağılımın aynı olaya verdiği en büyük farktır (@def:total-variation). Farkların toplamının yarısıdır (@prop:markov-tv-formula) ve bir bağlaşım onu üstten sınırlar (@lem:coupling-inequality). Bölüm 1 onu herhangi bir saldırganın en iyi avantajı olarak okur; Bölüm 2, 9 ve 10 onu yeniden kullanır.

**Doğum günü problemi.** $N$ değerden yapılan $n$ bağımsız ve düzgün dağılımlı seçimin hepsinin farklı olması olasılığı en çok $e^{-n(n-1)/(2N)}$'dir (@prop:birthday). Eşit çiftlerin beklenen sayısı $n(n-1)/(2N)$'dir, bu yüzden bir tekrarın olasılığı en çok bu kadardır. Bölüm 2, 3 ve 4 iki sınırı da kullanır.

**Çalışma süresi.** D1, bir algoritmanın çalışma süresini girdinin büyüklüğünün bir fonksiyonu olarak (@def:running-time) ve $O(g(n))$ gösterimini (@def:big-o) tanımladı. Bölüm 1 verimli saldırganı bunların üzerine kurar.

## Bölüm 2'den başlayarak kullanılanlar

**Simülasyon için üreteçler.** P1'in sözde rastgele üreteci, sonlu bir durumlar kümesi üzerinde bir dönüşümdür (@def:pseudorandom-generator). Er ya da geç yinelenir (@prop:sim-period) ve RANDU bunların kötü bir örneğidir (@alg:randu). $\mathbb{F}_2$ üzerindeki bir doğrusal geri beslemeli kaydırma yazmacının $n$ hücreyle periyodu en çok $2^n - 1$'dir (@def:ffld-lfsr, @prop:ffld-lfsr-period). Böyle üreteçler simülasyona yarar. Bölüm 2 daha güçlü bir tür tanımlar; bunun çıktısını verimli hiçbir saldırgan rastgele bitlerden ayırt edemez.

**Hızlı kuvvetler.** T1 $a^e \bmod n$'yi en çok $2\log_2 e$ çarpımla hesaplar (@alg:zn-power-mod, @prop:zn-power-cost). Bölüm 2, 5, 6, 8 ve 9 bunu her şemada kullanır.

**$n$ modülünde kareler.** Euler ölçütü, $a$'nın bir asal modülünde kare olup olmadığına karar verir (@thm:qres-euler-criterion). Bir $p \equiv 3 \pmod 4$ asalı modülündeki bir karenin karekökü $a^{(p+1)/4}$'tür (@prop:qres-root-3-mod-4) ve Tonelli-Shanks algoritması tek sayı olan her asal için bir karekök bulur (@thm:qres-tonelli-shanks). Tek sayı olan iki farklı asalın çarpımı modülünde, tersinir bir eleman olan bir karenin dört karekökü vardır (@prop:qres-mod-n-count). Jacobi sembolü çarpanlara ayırmadan hesaplanır (@def:rcp-jacobi, @alg:rcp-jacobi). Kareleri Bölüm 2 bir üreteçte, Bölüm 5 Rabin'in şemasında, Bölüm 6 ise bir varsayımı kırmak için kullanır.

## Bölüm 3'ten başlayarak kullanılanlar

**Sonlu cisimler.** Her $q$ asal kuvveti için $q$ elemanlı bir cisim vardır (@def:ffld-finite-field, @thm:ffld-existence). A5, elemanları bayt olan 256 elemanlı cisimde çarpma yapar (@alg:ffld-arith). Bölüm 3 bu cismi AES'te, Bölüm 4 daha büyüklerini doğrulama kodlarında kullanır.

## Bölüm 4'ten başlayarak kullanılanlar

**Polinomların kökleri.** Bir tamlık bölgesi üzerinde derecesi $d$ olan sıfırdan farklı bir polinomun orada en çok $d$ kökü vardır (@prop:idom-roots). Bölüm 4 bunu bir metni kimin yazdığının ispatına, Bölüm 9 ise kısa ispatlara dönüştürür.

**Rho yöntemi.** Pollard'ın yöntemi, bir $x_{i+1} = f(x_i)$ dizisinde yinelenen bir değeri az bellekle arar (@alg:prt-pollard-rho, @prop:prt-rho-birthday). $n$ eleman üzerinde rastgele bir yürüyüş ortalama yaklaşık $\sqrt{\pi n/2}$ adımdan sonra kendisiyle karşılaşır (@thm:eccr-rho-bound). Bölüm 4 onunla özet fonksiyonlarının çakışmalarını, Bölüm 6 ise logaritmaları bulur.

## Bölüm 5'ten başlayarak kullanılanlar

**RSA.** F1, $N = pq$ modülünde $d$'inci kuvvetin $e$'inci kuvveti geri aldığını ispatladı (@prop:pc-rsa-correct). T1 şifre çözmeyi Çin kalan teoremiyle hızlandırdı (@thm:zn-crt-map, @alg:zn-crt, @prop:prt-rsa-crt). Carmichael fonksiyonu $\lambda_C(N)$, her tersinir elemanı 1'e gönderen en küçük üstür (@def:ord-carmichael) ve $N = pq$ için $p - 1$ ile $q - 1$'in en küçük ortak katıdır (@prop:ord-carmichael-formula). F1'in ispatı yalnızca $p - 1$ modülünde ve $q - 1$ modülünde $ed \equiv 1$ olmasını gerektirir, bu yüzden $d$, $e$'nin $\lambda_C(N)$ modülündeki tersi olabilir. Bölüm 5 bir saldırganın neler yapabileceğini inceler.

**Asallar ve çarpanlar.** T1 asalları Miller-Rabin yöntemiyle test eder; bu yöntemde tek sayı olan bir bileşik sayı için tabanların en çok dörtte biri başarısız olur (@alg:prt-miller-rabin, @thm:prt-miller-rabin). Fermat'nın ve Pollard'ın yöntemleriyle çarpanlara ayırır (@prop:prt-fermat-factor, @alg:prt-pollard-p-1). Bölüm 5 testi anahtar üretmek için, yöntemleri ise hangi anahtarların kötü olduğunu söylemek için kullanır.

**Yakınsayanlar.** Bir $p/q$ kesri $x$'e $1/(2q^2)$'den daha yakınsa $x$'in bir yakınsayanıdır. T1 bunu irrasyonel $x$ için ispatladı (@thm:cfr-legendre-criterion). Bölüm 5, Wiener saldırısı için rasyonel $x$ durumunu gerektirir ve onu orada ispatlar.

## Bölüm 6'dan başlayarak kullanılanlar

**Mertebeler ve logaritmalar.** Her $p$ asalının bir ilkel kökü vardır (@thm:ord-primitive-p). Mertebesi $n$ olan bir $g$ elemanının kuvvetleri yalnızca üssün $n$ modülündeki değerine bağlıdır (@prop:ord-divides). Üs, ayrık logaritmadır (@def:ord-index). Bebek adım-dev adım yöntemi onu yaklaşık $2\sqrt{n}$ çarpımla bulur (@alg:ord-bsgs), Pohlig-Hellman yöntemi ise onu $n$'nin asal çarpanlarına indirger (@prop:eccr-pohlig-hellman). Bölüm 6 bu yöntemlerden hangilerinin iyileştirilebileceğini sorar.

**Devirli gruplar.** Sonlu bir grupta bir alt grubun mertebesi grubun mertebesini böler (@thm:cos-lagrange). $n$ mertebeli devirli bir grubun, $n$'nin her böleni için tek bir alt grubu vardır (@thm:cos-cyclic-subgroups). Demek ki asal mertebeli bir grupta birim eleman dışında her eleman bir üreteçtir ve Bölüm 6, 8 ve 9 böyle grupları kullanır.

## Bölüm 7'den başlayarak kullanılanlar

**Bir eğrinin grubu.** T4 bir eliptik eğrinin noktalarının grubunu (@def:glaw-group, @thm:glaw-group-law) formülleriyle (@prop:glaw-formulas) tanımladı. $\mathbb{F}_q$ üzerinde nokta sayısının $q + 1$'e uzaklığı en çok $2\sqrt{q}$'dur (@thm:ecff-hasse) ve grup en çok iki devirli grubun çarpımıdır (@thm:ecff-structure). $p$ Frobenius izini böldüğünde eğri süpertekildir (@def:ecff-supersingular). Bölüm 7 eğrilerini bu olgularla seçer.

**Eğriler üzerinde logaritmalar ve imzalar.** T4 bir eğri üzerindeki ayrık logaritma problemini (@def:eccr-dlp), değişimi (@def:eccr-ecdh), merdiveni (@alg:eccr-ladder) ve ECDSA imzalarını (@def:eccr-ecdsa, @prop:eccr-ecdsa-correct) tanımladı. İki farklı mesaj için kullanılan bir nonce anahtarı ele verir (@prop:eccr-nonce-reuse). Bölüm 7 ve 8 bunlardan başlar; Bölüm 10'a ise her nonce'un bilinen birkaç biti yeter.

**İndirgemenin çekirdeği.** Katsayıları tam sayı olan bir eğri alın. Koordinatlarının paydalarında $p$ asalı bulunan rasyonel noktaları $O$ ile birlikte bir grup oluşturur ve $t = x/y$ bu grup üzerinde toplamsal olmaya yakındır (@lem:tors-denominators, @thm:tors-filtration). Bölüm 7 anormal eğrileri kırmak için bunun $p$-sel biçimini kullanır.

**İzojeniler ve Weil eşleşmesi.** Bir izojeni, eğrilerin, grupları koruyan bir dönüşümüdür (@def:isog-isogeny). Vélu formülleri, çekirdeği herhangi bir sonlu grup olan bir izojeni verir (@thm:isog-velu) ve her izojeninin bir duali vardır (@thm:isog-dual). Karakteristik $n$'yi bölmediğinde Weil eşleşmesi, mertebesi $n$'yi bölen iki noktayı 1'in $n$'inci dereceden bir köküne gönderir ve çift doğrusaldır (@def:isog-weil-pairing, @thm:isog-weil-properties). Miller algoritması onu hesaplar (@alg:isog-miller). Bölüm 7 eşleşmeyle önce saldırır, sonra onunla şemalar kurar.

## Bölüm 9'dan başlayarak kullanılanlar

**Çizgeler.** D1 çizgelerin izomorfizmalarını (@def:graph-isomorphism), boyamaları (@def:coloring) ve Petersen çizgesini (@def:graph-petersen) tanımladı. Bölüm 9'un ilk sıfır bilgi ispatları bunlar hakkındadır.

## Bölüm 10'dan başlayarak kullanılanlar

**$\mathbb{Z}^n$'nin alt grupları.** Tam sayılardan oluşan bir kare matrisin satırları, ancak ve ancak determinantı $\pm 1$ ise $\mathbb{Z}^n$'nin bir tabanını oluşturur (@prop:fab-unimodular). $\det A \ne 0$ ise satırların gerdiği alt grubun indeksi $|\det A|$'dır (@prop:fab-index-det).

**Dik vektörler ve hacim.** Gram-Schmidt yöntemi bir tabanı, her seferinde bir vektör olmak üzere, dik yapar (@alg:gram-schmidt, @thm:gram-schmidt). Bir determinantın mutlak değeri, satırların gerdiği paralelyüzün hacmidir (@thm:det-volume). Bölüm 10 LLL algoritmasını ikisinin üzerine kurar.

**Normal dağılım ve teta fonksiyonu.** P1 normal dağılımı inceledi (@def:normal-law). N5, $\sum_n e^{-\pi n^2 t}$ teta fonksiyonunu tanımladı ve N8'in ispatladığı fonksiyonel denklemini ifade etti (@def:gz-theta, @prop:gz-theta). Bölüm 10 bir kafesin üzerine normal bir dağılım koyar ve denklem, bunun $\mathbb{Z}$ üzerinde ne kadar düzgün olduğunu söyler.

## Bölüm 11'den başlayarak kullanılanlar

**Bölüm halkaları ve siklotomik polinomlar.** A4 bir halkanın bir ideale bölümünü kurdu (@def:rquo-quotient-ring) ve bir cisme indirgenemez bir polinomun bir kökünü ekledi (@thm:rquo-adjoin-root). 2'nin bir kuvveti olan $n$ için $X^n + 1$, $\Phi_{2n}$ siklotomik polinomudur (@def:cycl-cyclotomic-polynomial). $\mathbb{Q}$ üzerinde indirgenemezdir (@thm:cycl-irreducible) ve A5 onun, $2n$ indeksini bölmeyen bir asal modülündeki çarpanlarını buldu (@thm:cycl-mod-q). Bölüm 11 $\mathbb{Z}_q[X]/(X^n + 1)$ halkasında çalışır.

**Ayrık Fourier dönüşümü.** A2 dönüşümü $\mathbb{C}$ üzerinde tanımladı (@def:cip-dft, @prop:cip-dft-unitary). Bölüm 11 onun sonlu bir cisim üzerindeki ikizini kullanır.

**Reddetme örneklemesi.** Bir örnekleyici bir dağılımdan çeker ve her çekilişi, tutulanların dağılımı başka bir dağılım olacak biçimde, tutar ya da reddeder (@def:rejection-sampler, @thm:rejection-correct). Bölüm 11'in imzaları, anahtarı gösterecek cevapları reddeder.

## Kitap boyunca geri gelen sistemler

Beş küçük sistem kitap boyunca geri gelir.

- $N = 1019 \cdot 1013 = 1\,032\,247$ ve $e = 3$ olan **RSA anahtarı**. Burada $\lambda_C(N) = 515\,108$ ve gizli üs $d = 171\,703$'tür. 2024 metni $2024^3 \bmod N = 461\,920$ olur. Bölüm 5 ve 8 modülü kullanır.
- $P = 2039 = 2 \cdot 1019 + 1$ modülünde, üreteci $g = 4$ olan **1019 mertebeli grup**. 123 ve 456 sırlarının açık değerleri 572 ve 1777, ortak değeri 348'dir. Bölüm 6, 8 ve 9 onu kullanır.
- **$\mathbb{F}_{1019}$ üzerinde üç eğri.** $y^2 = x^3 - 3x + 41$ eğrisinin nokta sayısı bir asal sayı olan 1021'dir. $y^2 = x^3 + x$ eğrisinin 1020 noktası vardır ve süpertekildir. $y^2 = x^3 + 5x + 33$ eğrisinin 1019 noktası vardır ve anormaldir. Bölüm 7, 8 ve 10 bunları kullanır.
- İyi tabanı $(4, 1), (1, 3)$ ve kötü tabanı $(23, 14), (37, 23)$ olan **kafes**. Determinantı 11'dir ve sıfırdan farklı en kısa vektörü, uzunluğu $\sqrt{10} = 3.162278$ olan $(1, 3)$'tür. Bölüm 10 onu kullanır.
- Boyutu $n = 4$, modülü $q = 521$ olan ve $m = 80$ denklemi bulunan, hataları $\{-1, 0, 1\}$ içinde olan, **Regev'in şemasının küçük bir durumu**. 80 hatanın toplamı en çok 80'dir ve toplam $q/4 = 130.25$'in altında olduğunda şifre doğru çözülür. Bölüm 10 onu kullanır.
