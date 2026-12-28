---
title: "Bu kitap nasıl kullanılır"
source: content/A9-lie-algebras/00-front/01-a9-how-to-use.md
source_hash: "86bc0006"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şu üç matrisi alın: $e = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$, $h = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ ve $f = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$. Komütatörleri $[h, e] = 2e$, $[h, f] = -2f$ ve $[e, f] = h$'dir. Bu üç kural, matrislerin gerdiği $\mathfrak{sl}_2$ cebirinin sonlu boyutlu her modülünü belirler. Her $m + 1$ boyutunda yalnız bir indirgenemez modül vardır ve $h$'nin bu modül üzerindeki özdeğerleri $m, m - 2, \dots, -m$'dir. $\mathfrak{sl}_3$'te $h$'nin rolünü köşegen matrisler üstlenir. Köşegen matrislerin, köşegenin dışındaki altı matris birimi üzerindeki özdeğerleri düzgün bir altıgenin altı köşesidir; bu, $A_2$ kök sistemidir. Bu kitap, $\mathbb{C}$ üzerindeki her yarı basit Lie cebirinin böyle bir resimden geldiğini ve bu resimlerin az sayıda olduğunu gösterir. @fig:a9-chapter-graph içindeki resim, kitabın on iki bölümünü ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:a9-chapter-graph {fig=a9-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, beş kesim hâlinde ve kısa başlıklarla. Her kutu kendi kesiminin adını verir ve aynı kesimin kutuları aynı renktedir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, oklardan oluşan bir yolla kendisine ulaşılan her bölümü de kullanır.
:::

## Neden okumalı

Lie cebiri, çift doğrusal ve alterne olan ve Jacobi özdeşliğine uyan bir çarpımı, yani parantezi olan bir vektör uzayıdır. $[x, y] = xy - yx$ komütatörü altında kapalı olan her matris uzayı bir Lie cebiridir; vektörel çarpımla birlikte $\mathbb{R}^3$ de öyledir. Bir matris grubunun birim elemandaki teğet uzayı bir Lie cebiridir.

Kitabın birinci yarısı yapı teorisidir. $\mathbb{C}$ üzerindeki yarı basit bir cebirin dejenere olmayan bir Killing formu ve geri kalanı üzerinde birbiriyle değişmeli köşegen matrislerle etki eden bir Cartan alt cebiri vardır. Bu etkinin özdeğerleri köklerdir. Kökler bir kök sistemi oluşturur ve bir kök sisteminin kısa bir kodu, yani Dynkin diyagramı vardır. Diyagramların $A_n$, $B_n$, $C_n$ ve $D_n$ olmak üzere dört sonsuz ailesi ve $E_6$, $E_7$, $E_8$, $F_4$ ve $G_2$ olmak üzere beş istisnai üyesi vardır. Böylece $\mathbb{C}$ üzerindeki yarı basit Lie cebirleri bir sayfaya sığan bir liste oluşturur.

İkinci yarı modüllerin teorisidir. Weyl teoremi gereğince, $\mathbb{C}$ üzerindeki yarı basit bir cebirin sonlu boyutlu her modülü indirgenemez modüllerin direkt toplamıdır. Her indirgenemez modülün bir en yüksek ağırlığı vardır. Weyl karakter formülü modülün ağırlık uzaylarının her birinin boyutunu, Weyl boyut formülü ise modülün boyutunu pozitif kökler üzerinden bir çarpım olarak verir.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- küçük bir Lie cebirinin parantez tablosunu yazmak, Jacobi özdeşliğini kontrol etmek ve cebirin ideallerini, merkezini ve türetilmiş cebirini bulmak;
- $\mathfrak{sl}_2$'nin her indirgenemez modülünü kurmak, tensör çarpımlarını Clebsch-Gordan formülüyle parçalarına ayırmak ve Casimir elemanını her modül üzerinde hesaplamak;
- bir Killing formunu hesaplamak, Cartan ölçütlerini ispatlamak ve bir cebirin yarı basit olup olmadığına Killing formuyla karar vermek;
- $\mathbb{C}$ üzerindeki yarı basit bir Lie cebirinin sonlu boyutlu her modülünün yarı basit olduğunu söyleyen Weyl teoremini ispatlamak;
- $\mathfrak{sl}_n$, $\mathfrak{so}_n$ ve $\mathfrak{sp}_{2n}$'nin bir Cartan alt cebirini ve kök uzayı ayrışımını bulmak ve her kök uzayının boyutunun 1 olduğunu ispatlamak;
- bir kök sisteminin bir tabanını, en yüksek kökünü ve Weyl grubunu bulmak ve Weyl grubunun Weyl odaları üzerinde serbest ve geçişli etki ettiğini ispatlamak;
- bağlantılı Dynkin diyagramlarının sınıflandırılmasını ispatlamak, her kök sistemini kurmak ve her basit Lie cebirinin boyutunu okumak;
- Verma modüllerini ve onların indirgenemez bölüm modüllerini kurmak ve $L(\lambda)$'nın ancak ve ancak $\lambda$ baskın tam ağırlık ise sonlu boyutlu olduğunu ispatlamak;
- ağırlık katlılıklarını Freudenthal formülüyle hesaplamak, Weyl karakter formülünü ispatlamak ve boyutları Weyl boyut formülüyle hesaplamak.

## Bu kitap kimler için

Kitap, A6 Modüller'i bitirmiş, üniversitenin dördüncü yılındaki öğrenciler içindir. A11 Cebirsel Gruplar, A19 Sadak Temsilleri, A20 Kac-Moody Cebirleri, A28 Tensör Rankı, C14 Kuantum Mekaniği, F25 Tensör Kategorileri ve G12 Lie Grupları bu kitaptan başlar.

A6'dan, A6'nın bu kitaba giden okuma yolunu oluşturan Bölüm 1, 2, 5, 8, 9 ve 10 gerekir. Bunlar modülleri, tam dizileri, tensör çarpımlarını, tensör cebirini ve simetrik cebiri, uzunluğu ve Schur lemmasıyla birlikte yarı basit modülleri verir.

A2 İleri Doğrusal Cebir'den Bölüm 4, 5, 10, 11 ve 12 gerekir. Bunlar birbiriyle değişmeli operatörleri, Jordan-Chevalley ayrışımını, çift doğrusal formları, tensör çarpımlarını ve simetrik ve dış kuvvetleri verir. Bölüm 3'teki Lie teoremi, A2, Bölüm 4'teki ortak özvektörü birbiriyle değişmeli operatörlerden çözülebilir bir operatör cebirine genişletir.

A3 Gruplar'dan, Kısım 7.6 ile birlikte Bölüm 10 ve 11 gerekir. Bunlar türetilmiş seriyi ve alt merkezî seriyi, çözülebilir ve nilpotent grupları, sunumları ve küpün simetrilerini verir. Bu kitabın Bölüm 3'ü, A3'ün iki serisini Lie cebirleri için kopyalar. Dihedral gruplar ve küpün simetrileri Bölüm 8'de $A_2$, $B_2$, $G_2$ ve $B_n$'nin Weyl grupları olarak geri gelir.

A1 Doğrusal Cebir'den vektörel çarpım, iz, bir hiperdüzleme göre yansımalar ve bir matrisin pozitif tanımlı olup olmadığını söyleyen testler gerekir. Bu kitabın dayandığı kitaplar arasında A4, F1 ve N1 ile, S22 dışındaki okul ciltleri de vardır. G4 Manifoldlar, A8 Sonlu Grupların Temsilleri ve D2 Kombinatorik bunların arasında değildir. Dört kısım onlara bağlantı verir ve bunları atlayabilirsiniz: G4 için Kısım 1.9, D2 için Kısım 2.9, A8 için Kısım 5.8 ve 12.10. Önce @sec:a9-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten A2, A3 ya da A6 kısmının adını verir; bu yüzden yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve @sec:a9-algebras kısmındaki cebirlerden biri hakkında bir açılış sorusu; örneğin $\mathfrak{sl}_2$'nin hangi matrislerinin $h$ ile değişmeli olduğu. Bölüm, bütün cebirler için bir teorem ifade etmeden önce soruyu o cebir üzerinde elle yanıtlar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım tanımlar, tam ispatlı teoremler ve çözülmüş örnekler verir. Uzun bir ispat, numaralı adımlarla yazılmış planıyla başlar ve ispat bu planı izler.
5. Programlar. Her bölümün Go dilinde bir paketi vardır; paket kitabın kaynağındaki `examples/A9` klasöründedir ve onu kontrol eden testlerle birliktedir. Her bölümde, her biri `figs/A9` klasöründeki bir programla çizilmiş 9 ila 11 resim de vardır.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende on sekiz alıştırma. Bir yıldız (★) bir kısmın doğrudan kullanımıdır, dört yıldız (★★★★) ise daha zor problemlerdir; bunların bazıları klasik makalelerden alınmıştır. Bir alıştırma bölümün programıyla hesap yapmanızı, bir başkası Lean'de bir ispat yazmanızı ister. Her alıştırmanın bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları bu kitabın alabileceğinden fazlasını ister. Bölüm 5'teki Levi ve Ado teoremleri, Bölüm 6'daki Cartan alt cebirlerinin eşlenikliği ve Bölüm 9'daki Serre teoremi bunların arasındadır. Metin bunların her birini işaretler, ispatının nerede bulunacağını söyler ve teoremi kitabın cebirleri üzerinde kontrol eder.

Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Serinin kütüphanesinde bu kitabın her bölümü için bir modül vardır. Lean kütüphanesi Mathlib'de Lie cebirleri, Engel ve Lie teoremleri, Killing formu, kök sistemleri ve Weyl grubu vardır. Tam indirgenebilirlik üzerine Weyl teoremi, PBW teoremi ve Weyl karakter formülü yoktur; bu yüzden bu sonuçların henüz Lean ispatı yoktur.

## Nasıl okunur

Bu kitabın asıl içeriği ispatlardır. Her ispatı elinizde kalemle okuyun. Genel bir teoremin ispatını okumadan önce teoremi cebirlerden biri üzerinde elle kontrol edin. İspatı okuduktan sonra kitabı kapatın ve onu kendi sözlerinizle yeniden yazın.

Kitap üç kurala uyar.

- Kitap boyunca aynı cebirler geri gelir ve @sec:a9-algebras bunları listeler. Düzlemdeki $A_2$, $B_2$ ve $G_2$ kök sistemleri Bölüm 6'dan itibaren her bölümde geri gelir; Bölüm 9 bunlara $\mathbb{R}^8$ içindeki $E_8$'i ekler.
- Her soyut adımdan önce bir resim ya da hesaplanmış bir parantez gelir ve her teoremin ardından cebirlerden biri üzerinde kontrol yapılır.
- Metindeki her parantez tablosunu, Killing formunu, kök sistemini, Weyl grubu mertebesini ve karakteri bir Go programı kesin rasyonel aritmetikle yeniden hesaplar.

Kitabın bazı sayılarını şimdi kontrol edebilirsiniz. $\mathfrak{sl}_2$'nin $e, h, f$ tabanında Killing formu $\kappa(e, f) = 4$ ve $\kappa(h, h) = 8$ değerlerini alır. Demek ki $\kappa(x, y) = 4 \operatorname{tr}(xy)$'dir ve matrisinin determinantı $-128$'dir. $\mathfrak{sl}_3$ üzerinde Killing formu $6 \operatorname{tr}(xy)$'dir, $\mathfrak{so}_3$ üzerinde ise standart iç çarpımın $-2$ katıdır. $\mathfrak{sl}_3$'ün en yüksek ağırlığı $(2, 2)$ olan modülünün boyutu 27'dir ve ağırlığı 0 olan ağırlık uzayının boyutu 3'tür. $E_8$ kök sisteminin 240 kökü vardır ve Weyl grubunun mertebesi 696729600'dür. Bu sayıları Bölüm 4, 8, 9 ve 12 açıklar.

## Gösterim

Bütün Lie cebirleri bir $k$ cismi üzerindedir; Bölüm 4'ten itibaren, bir kısım aksini söylemedikçe, $\mathbb{C}$ üzerindedir. $L$ bir Lie cebiri, $\mathfrak{g}$ ise yarı basit bir Lie cebiridir. $[x, y]$ parantezdir ve $\operatorname{ad} x$, $y \mapsto [x, y]$ dönüşümüdür. $\mathfrak{n}_n$ ve $\mathfrak{b}_n$ sırasıyla kesin üst üçgen ve üst üçgen $n \times n$ matrislerdir. $V(m)$, $\mathfrak{sl}_2$'nin boyutu $m + 1$ olan indirgenemez modülüdür. $L^{(i)}$ türetilmiş seri, $L^i$ alt merkezî seri, $Z(L)$ merkez ve $\kappa$ Killing formudur.

$\mathfrak{h}$ bir Cartan alt cebiri, $\Phi$ köklerin kümesi ve $L_\alpha$ bir $\alpha$ kökünün kök uzayıdır. $\langle \beta, \alpha \rangle = 2(\beta, \alpha)/(\alpha, \alpha)$'dır ve $s_\alpha$, $\alpha$'ya göre yansımadır. $\alpha_1, \dots, \alpha_\ell$ basit kökler, $\Phi^+$ pozitif kökler, $W$ Weyl grubu, $\omega_1, \dots, \omega_\ell$ temel ağırlıklar ve $\rho$ Weyl vektörüdür. $U(L)$ evrensel zarf cebiri, $M(\lambda)$ Verma modülü ve $L(\lambda)$ onun indirgenemez bölüm modülüdür.

Kökler basit köklerin tabanında, ağırlıklar temel ağırlıkların tabanında yazılır; örneğin $2\omega_1 + 2\omega_2$ için $(2, 2)$ yazılır. Cartan matrisleri ve basit köklerin numaralanması Bourbaki'yi izler: $(i, j)$ elemanı $\langle \alpha_i, \alpha_j \rangle$'dir. $h$ harfi $\mathfrak{sl}_2$'nin elemanının, $\mathfrak{h}$ ise bir Cartan alt cebirinin adıdır. “A2, Teorem 5.4” gibi bir gönderme, A2'nin bir sonucunu gösterir.

## Beş kesim

Kesim I, Bölüm 1 ve 2, Lie cebirleri ve $\mathfrak{sl}_2$'dir. Bölüm 1 parantezi, klasik cebirleri, idealleri, türetmeleri ve modülleri kurar ve $\mathfrak{sl}_2$'nin basit olduğunu ispatlar. Bölüm 2, $\mathfrak{sl}_2$'nin her indirgenemez modülünü bir tek terimliler merdiveninden kurar.

Kesim II, Bölüm 3-5, çözülebilir ve yarı basit cebirler hakkındadır. Bölüm 3, Engel ve Lie teoremlerini ispatlar. Bölüm 4, Killing formunu kurar ve Cartan ölçütlerini ispatlar. Bölüm 5, soyut Jordan ayrışımını ve Casimir elemanını kurar ve Weyl teoremini ispatlar.

Kesim III, Bölüm 6-8, köklerin teorisidir. Bölüm 6, kök uzayı ayrışımını ve her kök için $\mathfrak{sl}_2$'nin bir kopyasını bulur. Bölüm 7, bir kök sisteminin aksiyomlarını ifade eder ve rankı 2 olan dört kök sistemini çizer. Bölüm 8, Weyl grubunu ve onun odalar üzerindeki etkisini kurar.

Kesim IV, Bölüm 9, sınıflandırmadır ve kitabın dönüm noktasıdır. Bağlantılı Dynkin diyagramlarının dokuz tip olduğunu ispatlar: $A_n$, $B_n$, $C_n$, $D_n$, $E_6$, $E_7$, $E_8$, $F_4$ ve $G_2$. Sonra kök sistemlerinden basit Lie cebirlerine geri döner.

Kesim V, Bölüm 10-12, modüller hakkındadır. Bölüm 10, evrensel zarf cebirini kurar ve Poincaré-Birkhoff-Witt teoremini ispatlar. Bölüm 11, Verma modüllerini kurar ve sonlu boyutlu indirgenemez modülleri baskın ağırlıklarla eşler. Bölüm 12, Freudenthal formülünü ve Weyl'in karakter ve boyut formüllerini ispatlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür. @fig:a9-chapter-graph resminin programı, her yolun, kendi bölümlerinin kullandığı her bölümü içerdiğini kontrol eder.

- Her okur için çekirdek: Bölüm 1-6.
- Dönüm noktasına ve A11 Cebirsel Gruplar ile A19 Sadak Temsilleri'ne giden yol: çekirdek, sonra Bölüm 7, 8 ve 9. Kısım 9.7, üreteçleri ve bağıntıları olan bir Lie cebirinin ne olduğunu ifade eder; Kısım 10.6 bunun ardındaki serbest Lie cebirini kurar.
- G12 Lie Grupları'na giden yol: çekirdek, sonra Bölüm 7-12. G12, kompakt grupları sınıflandırmak için Bölüm 9'daki bütün tiplerin listesini kullanır.
- A20 Kac-Moody Cebirleri, F25 Tensör Kategorileri, A28 Tensör Rankı ve C14 Kuantum Mekaniği'ne giden yol: sırayla Bölüm 1-12.
- Önce $\mathfrak{sl}_2$'nin teorisini isteyen bir okurun yolu: Bölüm 1 ve 2, sonra $\mathfrak{sl}_2$'nin evrensel zarf cebiri hakkındaki Kısım 10.1-10.5.
- Bir dönemlik bir ders: Bölüm 1-7.
