---
title: "Bu kitap nasıl kullanılır"
source: content/A7-commutative-algebra/00-front/01-a7-how-to-use.md
source_hash: "fb9a32b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

5 asalı, $\mathbb{Z}[i]$ Gauss tam sayılarında bir $(2 + i)(2 - i)$ çarpımıdır, 3 ise orada asal kalır ve $2 = -i(1 + i)^2$, bir tersinir eleman farkıyla bir karedir. $\mathbb{Z}$'nin asalları neden üç biçimde davranır? Bu kitap böyle soruları, bir halkayı bir uzay olarak ele alarak yanıtlar. $\mathbb{Z}[i]$'nin noktaları onun asal idealleridir ve bunların her biri $\mathbb{Z}$'nin bir asalının üstünde bulunur. 5'in üstünde iki nokta, 3'ün üstünde bir nokta, 2'nin üstünde ise iki kez sayılan bir nokta vardır. $\mathbb{R}$ üzerinde, $y^2 = x$ parabolünden $x$-eksenine giden dönüşüm de aynı üç biçimde davranır. $x = 1$'in üstünde iki noktası, $x = 0$'ın üstünde iki kez sayılan bir noktası vardır. $x = -1$'in üstünde ise kalan sınıfı cismi $\mathbb{C}$ olan bir noktası vardır. @fig:a7-chapter-graph kitabın on üç bölümünü ve bunların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:a7-chapter-graph {fig=a7-front-chapter-graph width=0.95}
Bu kitabın altı kesimdeki on üç bölümü, kısa başlıklarıyla. Her kutu kendi kesiminin adını verir ve her kesimin kutuları aynı renktedir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, oklardan oluşan bir yolla kendisine varılan her bölümü de kullanır. Kesikli ok, Bölüm 11'in Bölüm 10'dan yalnızca Kısım 10.1-10.3'ü kullandığını söyler.
:::

## Neden okumalı

Değişmeli bir halka bir noktalar uzayıdır; bu uzay onun spektrumudur. Noktalar asal ideallerdir, kapalı kümeler ise bir ideali içeren asalların kümeleridir. $\mathbb{Z}$'nin spektrumunda her asal sayı için bir nokta ve $(0)$ ideali için bir nokta daha vardır. Cebirsel kapalı bir cisim üzerindeki $k[x, y]$ polinom halkasının spektrumunda düzlemin her noktası için bir nokta, her indirgenemez eğri için bir nokta ve $(0)$ noktası vardır. Bu kitabın teoremlerinin çoğu, bu uzayın boyutu ve şekli hakkında önermelerdir. Yüksekliği 1 olan bir asal ideal, bir yüzey üzerinde bir eğridir. Halkaların sonlu bir genişlemesi, uzaylar arasında lifleri sonlu olan bir dönüşümdür. Bir asaldaki yerel halka uzaya bir noktanın yakınında bakar, tamlaması ise ona büyüteçle bakar. Düzenli yerel bir halka, uzayın pürüzsüz olduğu bir noktadır.

Aynı araçlar hem sayı teorisine hem geometriye hizmet eder. Bir sayı cisminin tam sayılar halkası da pürüzsüz bir afin eğrinin halkası da birer Dedekind bölgesidir ve idealleri asallara aynı biçimde ayrılır. İdeal sınıf grubu, böyle bir halkanın tek türlü çarpanlara ayırmadan ne kadar uzak olduğunu ölçer ve $\mathbb{Z}[\sqrt{-5}]$ için $\mathbb{Z}/2$'dir. Kitap, sorularının birçoğunu bir programın yapabileceği hesaplara dönüştüren Gröbner tabanlarıyla biter.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- $\mathbb{Z}$, $\mathbb{Z}[x]$, $k[x, y]$ ve $\mathbb{Z}/n$ halkalarının spektrumunu çizmek, kapalı noktalarını ve jenerik noktalarını bulmak, minimal asalları ve indirgenemez bileşenleri okumak;
- bir halkayı ve bir modülü bir asalda, bir elemanda ve herhangi bir çarpımsal kümede yerelleştirmek ve bir özelliğin yerel olduğunu ispatlamak;
- bir halkanın ancak ve ancak boyutu 0 olan bir Noether halkası ise Artin halkası olduğunu ispatlamak ve bir Artin halkasını yerel çarpanlara ayırmak;
- bir idealin bir minimal primer ayrışımını, ilişkili asallarını ve gömülü asallarını bulmak ve radikallerin ayrışıma bağlı olmadığını ispatlamak;
- bir elemanın tam olup olmadığına karar vermek, küçük bölgelerin tam kapanışlarını hesaplamak ve üstte bulunma, yukarı çıkma ve aşağı inmeyi kullanmak;
- Nullstellensatz'ı zayıf ve güçlü biçimleriyle ispatlamak ve $k[x_1, \dots, x_n]$ halkasının boyutunun $n$ olduğunu göstermek için Noether normalleştirmesini kullanmak;
- Krull esas ideal teoremini ve yükseklik teoremini ispatlamak ve bir idealin yüksekliğini hesaplamak;
- $I$-adik tamlamayı kurmak, Artin-Rees lemmasını ve Krull kesişim teoremini ispatlamak ve $\mathbb{Z}_p$ ile $k[[x]]$ içinde hesap yapmak;
- dereceli bir halkanın Hilbert fonksiyonunu ve yerel bir halkanın Hilbert-Samuel fonksiyonunu hesaplamak ve boyut teoremini ispatlamak;
- boyutu 1 olan yerel bir Noether bölgesinin ancak ve ancak tam kapalı ise ayrık değerleme halkası olduğunu ispatlamak, bir Dedekind bölgesinde idealleri çarpanlarına ayırmak ve $\mathbb{Z}[\sqrt{-5}]$'in sınıf grubunu hesaplamak;
- yerel bir halkanın düzenli olup olmadığına gömme boyutuyla ve Jacobi ölçütüyle karar vermek;
- düzlüğü ideallerle ve bağıntılarla test etmek ve sadık düzlüğü ve düz dönüşümler için aşağı inmeyi kullanmak;
- birkaç polinoma bölmek, Buchberger algoritmasını çalıştırmak ve üyeliği test etmek, değişkenleri yok etmek ve Hilbert fonksiyonlarını hesaplamak için Gröbner tabanlarını kullanmak.

## Bu kitap kimler için

Kitap, A5 Galois Teorisi'ni ve A6 Modüller'i bitirmiş, üniversitenin dördüncü yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de yazılmıştır. Arkadaşlarınızla ya da bir sınıfla çalışabilir, idealleri birlikte elle hesaplayıp programlarla karşılaştırabilirsiniz. G7 Cebirsel Varyeteler, T2 Cebirsel Sayı Teorisi, A16 Cohen-Macaulay Halkaları, G25 Geliş Geometrisi ve Binalar ve A13 Cebirsel K-Teorisi bu kitaptan başlar. G13 Şemalar ona G7 üzerinden ulaşır.

A4 Halkalar'dan Bölüm 1-5, 7, 8 ve 11 gerekir. Bunlar asal ve maksimal idealleri, bir tamlık bölgesinin kesirler halkalarını, çarpanlara ayırmayı ve bunun $\mathbb{Z}[\sqrt{-5}]$ içinde bozulmasını ve Gauss lemmasıyla birlikte polinom halkalarını verir. Çin kalan teoremini, modülleri, Hilbert taban teoremini, Dickson lemmasını, varyeteleri ve Lasker-Noether teoremini de verir. A4, Kısım 3.7, $R_P$ halkasının yerel olduğunu ifade edip tam ispatı bu kitaba bırakmıştı; Bölüm 2 bu ispatı verir. A4, Kısım 11.5, Nullstellensatz'ın adını anmıştı; Bölüm 6 onu ispatlar.

A5'ten onun çekirdeği, yani Bölüm 1, 2, 4 ve 6 ile birlikte Bölüm 5 ve 11 ve Kısım 12.1 ve 12.2 gerekir. Bunlar dereceleriyle birlikte sonlu ve cebirsel genişlemeleri, ayrılabilirliği, sonlu cisimleri, aşkınlık tabanlarını ve aşkınlık derecesini verir. Bu kitabın Bölüm 6'sı, bir afin bölgenin boyutunun onun aşkınlık derecesi olduğunu ispatlar. A5'in Kısım 12.1'i, karakteristiği $p$ olan bütün sonlu cisimleri bir cebirsel kapanışın içine koyar; bu kitabın Bölüm 8'i ise Kısım 12.2'nin ters limitlerini kullanır.

A6'dan Bölüm 1-9 ve Kısım 12.1-12.5 gerekir. Bunlar modülleri, tam dizileri, projektif, injektif ve düz modülleri, tensör çarpımını ve yerelleştirilmiş modülü, uzunluğu, yerel halkaları ve Nakayama lemmasını verir. A6'nın bu kitaba giden okuma yolunda, Clifford cebirleri üzerine olan ve bu kitabın kullanmadığı Kısım 8.6 dışında bunların hepsi vardır. Bu kitabın Bölüm 2'si A6, Kısım 8.5'teki Fitting ideallerini, Bölüm 5'i A6, Kısım 8.4'teki modüller için Cayley-Hamilton teoremini kullanır. Bölüm 9, A6, Kısım 8.3'teki Hilbert serisini, Bölüm 3 ise A6, Kısım 12.4 ve 12.5'teki nilpotent radikali ve Hopkins-Levitzki teoremini kullanır. A6, Kısım 3.4, bir Dedekind bölgesi üzerindeki $I \oplus J$ modülleri hakkındaki Steinitz teoremini ifade etmişti; Kısım 10.7 onu ispatlar.

Bu kitabın dayandığı kitaplar arasında A1, A2, A3, F1 ve N1 ile, S22 dışındaki okul ciltleri de vardır. G1 Topoloji, N3 Gerçek Analiz, T1 Temel Sayı Teorisi ve A8 Sonlu Grupların Temsilleri bunların arasında değildir. Birçok okur bunları tanır ve dört kısım bunlara bağlantıdır. Kısım 1.8, G1'in topolojik uzaylarına, Kısım 5.8 ise A8'in cebirsel tam sayılarına bağlanır. Kısım 8.9, N3'teki metrik uzay tamlamalarına, Kısım 10.8 ise T1'in $p$-adik değerlemesine bağlanır. Bu bağlantı kısımlarını atlayabilirsiniz. Önce @sec:a7-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten A4, A5 ya da A6 kısmının adını verir; bu yüzden yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve @sec:a7-rings kısmındaki halkalardan biri hakkında bir açılış sorusu; örneğin $2 \cdot 3 = 0$ olan $\mathbb{Z}/6$ içinde 2'nin nasıl tersinir yapılacağı. Bölüm, bütün halkalar için bir teorem ifade etmeden önce soruyu o halka üzerinde elle yanıtlar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım tanımlar, tam ispatlı teoremler ve çözülmüş örnekler verir. Uzun bir ispat, numaralı adımlarla yazılmış planıyla başlar ve ispat bu planı izler.
5. Programlar. Her bölümün Go dilinde bir paketi vardır; paket kitabın kaynağındaki `examples/A7` klasöründedir ve onu kontrol eden testlerle birliktedir. Her bölümde, her biri bir programla çizilmiş 9 ila 11 resim de vardır.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende on sekiz alıştırma. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden alınmıştır. Bir alıştırma bölümün programıyla hesap yapmanızı, bir başkası Lean'de bir ispat yazmanızı ister. Her alıştırmanın bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları bu kitabın alabileceğinden fazlasını ister. Bölüm 1'deki, hangi uzayların spektrum olduğu üzerine Hochster teoremi ve Bölüm 8'deki, tam yerel halkalar için Cohen yapı teoremi bunların arasındadır. Bölüm 11'deki, düzenli yerel bir halkanın bir yerelleştirmesinin düzenli olduğunu söyleyen Serre teoremi ve Bölüm 12'deki, düz bir projektif varyeteler ailesinin Hilbert polinomunu koruduğunu söyleyen teorem de öyledir. Metin bunların her birini işaretler, ispatının nerede bulunacağını söyler ve teoremi kitabın halkaları üzerinde kontrol eder.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir. Lean kütüphanesi Mathlib'de topolojisiyle birlikte asal spektrum, yerelleştirme, Noether ve Artin halkaları ve Lasker-Noether teoremi vardır. Yukarı çıkma ve aşağı inmeyle birlikte tam kapanış, Nullstellensatz, Noether normalleştirmesi ve Krull'un esas ideal ve yükseklik teoremleri de vardır. Artin-Rees lemması, Krull kesişim teoremi, adik tamlama, değerleme halkaları, sınıf grubuyla birlikte Dedekind bölgeleri, düzenli yerel halkalar, düzlük ve tek terimli sıralamaları için bölme algoritması da oradadır. Yerel bir Noether halkası için boyut teoremi, Hilbert-Samuel fonksiyonu, Jacobi ölçütü ve Buchberger algoritması yoktur; bu yüzden bu sonuçları serinin kütüphanesi kendisi ispatlar.

## Nasıl okunur

Bu kitabın asıl içeriği ispatlardır. Her ispatı elinizde kalemle okuyun. Bütün halkalar hakkındaki bir teoremin ispatını okumadan önce, kitap boyunca geri gelen halkalardan birinde ideali elle hesaplayın ve teoremi onun üzerinde kontrol edin. İspatı okuduktan sonra kitabı kapatın ve onu kendi sözlerinizle yeniden yazın.

Kitap dört kurala uyar.

- Kitap boyunca aynı halkalar geri gelir ve @sec:a7-rings bunları listeler. Her bölüm bir teoremle karşılaşmadan önce bu halkalarla karşılaşır.
- Her soyut adımdan önce bir resim ya da hesaplanmış bir ideal gelir. Her tanım önce bu halkalardan biri üzerinde görülür ve her teoremin ardından bunlardan biri üzerinde kontrol yapılır.
- Metnin verdiği her ideali, her ayrışımı ve her Hilbert fonksiyonunu bir Go programı, kesin rasyonel ya da modüler aritmetikle yeniden hesaplar; böylece siz de onları yeniden hesaplayabilirsiniz.
- Her bölümde, her biri `figs/A7` klasöründeki bir programla çizilmiş 9 ila 11 resim vardır. Resimler, Mumford'un çizdiği biçimiyle spektrumları, eğrilerin ve yüzeylerin gerçek noktalarını, ideal kafeslerini, tek terimli ideallerin merdivenlerini ve değerlemelerin değer gruplarını gösterir.

Kitabın bazı sayılarını şimdi kontrol edebilirsiniz. Sözlük sıralaması ve $x > y > z$ ile $(y - x^2, z - x^3)$ idealinin indirgenmiş Gröbner tabanı $x^2 - y$, $xy - z$, $xz - y^2$ ve $y^3 - z^2$'dir. Bunun $x$ içermeyen biricik elemanı, sivri noktalı eğrinin denklemi olan $y^3 - z^2$'dir. $xz = y^2$ konisinin Hilbert fonksiyonu $2n + 1$, burulmuş kübiğinki ise $3n + 1$'dir. Düğümlü eğri için de sivri noktalı eğri için de $A/\mathfrak{m}^n$'nin uzunluğu $2n - 1$'dir; bu yüzden katlılık 2, boyut 1'dir. $k[x, y]/(x^2, xy)$ halkasının Hilbert fonksiyonu $1, 2, 1, 1, 1, \dots$ olur. Bölüm 9 ve 13 bu sayıları açıklar.

Bir bölümün programını, küçük bir durumu elle yaptıktan sonra çalıştırın. Sonra kendi idealinizi programın idealiyle karşılaştırın. Farklılarsa önce aynı tek terimli sıralamasını kullandığınızı kontrol edin.

## Gösterim

Bütün halkalar değişmelidir ve 1 elemanları vardır; $A$, $B$ ve $R$ birer halkadır. $k$ bir cisimdir, $K$ ise bir tamlık bölgesinin kesirler cismidir. $\mathfrak{p}$ ve $\mathfrak{q}$ asal ideallerdir, $\mathfrak{m}$ bir maksimal idealdir, $I$ ve $J$ ise ideallerdir. $\operatorname{Spec} A$ asal spektrumdur. $V(I)$, $I$'yı içeren asalların kapalı kümesidir; $D(f)$ ise $f$'yi içermeyen asalların açık kümesidir. $I(Y)$, bir $Y$ asallar kümesinin idealidir. $\operatorname{rad}(I)$, $I$'nın radikalidir ve $\operatorname{nil}(A)$ nilradikaldir.

$S^{-1}A$ bir $S$ çarpımsal kümesinde yerelleştirme, $A_\mathfrak{p}$, $\mathfrak{p}$'de yerelleştirme, $A_f$ ise $f$'nin kuvvetlerinde yerelleştirmedir. $k(\mathfrak{p}) = A_\mathfrak{p}/\mathfrak{p}A_\mathfrak{p}$, $\mathfrak{p}$'nin kalan sınıfı cismidir. Bir $M$ modülü için $\operatorname{Supp} M$ onun desteği, $\operatorname{Ann} M$ sıfırlayanı ve $\operatorname{Ass} M$ ilişkili asallarının kümesidir. $\dim A$ Krull boyutudur, $\operatorname{ht} \mathfrak{p}$ ise $\mathfrak{p}$'nin yüksekliğidir. $(A, \mathfrak{m}, k)$, maksimal ideali $\mathfrak{m}$ ve kalan sınıfı cismi $k$ olan bir yerel halkadır.

$\hat{A}$, $I$-adik tamlamadır ve $\operatorname{gr}_I(A)$ ilişkili dereceli halkadır. $H_M(n)$, dereceli bir modülün Hilbert fonksiyonudur. $\mathfrak{m}$-primer bir $\mathfrak{q}$ idealinin Hilbert-Samuel fonksiyonu $n \mapsto \operatorname{length}(A/\mathfrak{q}^n)$'dir. $d(A)$, Hilbert-Samuel polinomunun derecesidir ve $\delta(A)$, bir tanım idealinin üreteçlerinin en az sayısıdır. $v$ bir değerlemedir ve $\operatorname{Cl}(A)$ ideal sınıf grubudur. $\operatorname{edim} A = \dim_k \mathfrak{m}/\mathfrak{m}^2$ gömme boyutudur. Bölüm 13'te $<$ bir tek terimli sıralamasıdır, $\operatorname{LT}(f)$, $f$'nin baş terimi, $\operatorname{LM}(f)$ ise baş tek terimlisidir, $\operatorname{in}(I)$ baş terim idealidir ve $S(f, g)$ S-polinomudur.

$V$ harfi bir vektör uzayının değil, asallardan oluşan bir kümenin, Bölüm 6'da ise noktalardan oluşan bir kümenin adıdır. $v$ harfi bir vektör değil, bir değerlemedir. “A4, Teorem 11.4” gibi bir gönderme, A4'ün bir sonucunu gösterir.

## Altı kesim

Kesim I, yani Bölüm 1 ve 2, spektrum ve yerelleştirmedir. Bölüm 1, Zariski topolojisiyle birlikte spektrumu, nilradikali ve radikali, indirgenemez bileşenleri ve jenerik noktaları ve Krull boyutunu kurar. $\mathbb{Z}[x]$'in boyutunun 2 olduğunu gösterir. Bölüm 2, sıfır bölenleri olan bir halkada kesirleri, bir yerelleştirmenin ideallerini ve modüllerini, yerel özellikleri, bir modülün desteğini ve bir halka homomorfizmasının liflerini kurar.

Kesim II, yani Bölüm 3 ve 4, sonluluk koşulları üzerinedir. Bölüm 3, Cohen teoremini ve bir halkanın ancak ve ancak boyutu 0 olan bir Noether halkası ise Artin halkası olduğunu ispatlar. Bir Artin halkasını yerel halkaların çarpımına ayırır. Bölüm 4, bir minimal primer ayrışımın radikallerinin ayrışıma bağlı olmadığını ispatlar, bir modülün ilişkili asallarını kurar ve $(x^2, xy) = (x) \cap (x^2, y)$ ayrışımını hesaplar.

Kesim III, yani Bölüm 5 ve 6, tam olma ve Nullstellensatz'dır. Bölüm 5, tam genişlemeleri ve tam kapanışları kurar ve üstte bulunma, yukarı çıkma ve aşağı inmeyi ispatlar. $\mathbb{Z} \subset \mathbb{Z}[i]$'nin 2, 3 ve 5 üzerindeki liflerini üstte bulunmanın bir modeli olarak okur. Bölüm 6, Zariski lemmasını, zayıf ve güçlü Nullstellensatz'ı ve Noether normalleştirmesini ispatlar. Bir afin bölgenin boyutunun onun aşkınlık derecesi olduğunu gösterir.

Kesim IV, yani Bölüm 7-9, boyut teorisidir. Bölüm 7, Krull esas ideal teoremini ve yükseklik teoremini ispatlar ve burulmuş kübiğin idealinin, yüksekliği 2 olduğu hâlde, üç üretece ihtiyaç duyduğunu gösterir. Bölüm 8, $I$-adik tamlamayı kurar, Artin-Rees lemmasını ve Krull kesişim teoremini ispatlar ve kökleri Hensel yöntemiyle kaldırır. Bölüm 9, Hilbert fonksiyonlarını ve Hilbert-Samuel fonksiyonlarını kurar. Kitabın dönüm noktası olan boyut teoremini ispatlar. Yerel bir Noether halkası için boyut, Hilbert-Samuel polinomunun derecesi ve bir tanım idealinin üreteçlerinin en az sayısı eşittir.

Kesim V, yani Bölüm 10 ve 11, boyut bir ve düzenlilik üzerinedir. Bölüm 10, değerleme halkalarını, ayrık değerleme halkalarını ve Dedekind bölgelerini kurar. İdealleri asallara ayırır, $\mathbb{Z}[\sqrt{-5}]$'in sınıf grubunu hesaplar ve bir Dedekind bölgesi üzerindeki modüller hakkındaki Steinitz teoremini ispatlar. Bölüm 11, düzenli yerel halkaları kurar, bunların tamlık bölgesi olduğunu ispatlar ve bir varyetenin hangi noktalarının pürüzsüz olduğuna Jacobi ölçütüyle karar verir.

Kesim VI, yani Bölüm 12 ve 13, düzlük ve hesaplamadır. Bölüm 12, düzlüğü ideallerle ve bağıntılarla test eder, sadık düz dönüşümleri kurar ve düz dönüşümler için aşağı inmeyi ispatlar. Bir tamlamanın düz olduğunu gösterir. Bölüm 13, tek terimli sıralamalarını, çok değişkenli bölme algoritmasını, Gröbner tabanlarını ve Buchberger algoritmasını kurar. Bunları üyeliği test etmek, değişkenleri yok etmek ve Hilbert fonksiyonlarını hesaplamak için kullanır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür. @fig:a7-chapter-graph içindeki resmin programı, her yolun, kendi bölümlerinin ana teoremlerinin kullandığı her bölümü içerdiğini kontrol eder. Birkaç örnek daha fazlasını kullanır; aşağıdaki yollar bunların adını verir.

- Her okur için çekirdek: Bölüm 1-4.
- Dönüm noktasına giden yol: çekirdek, sonra Bölüm 7, 8 ve 9. Bölüm 7'deki bazı örnekler, Kısım 6.6'daki bir afin cebirin boyutunu ve Kısım 6.4'teki güçlü Nullstellensatz'ı kullanır. Bu iki sonucu verilmiş kabul edebilirsiniz.
- G7 Cebirsel Varyeteler'e giden yol: çekirdek, sonra Bölüm 5-9, Kısım 10.1-10.3 ve Bölüm 11.
- T2 Cebirsel Sayı Teorisi'ne giden yol: çekirdek, sonra Bölüm 5 ve 10.
- G13 Şemalar'a giden yol: çekirdek, sonra Bölüm 5, 7 ve 8, Kısım 10.1-10.4 ve Bölüm 12. Bölüm 7'deki örnekler için dönüm noktasına giden yola bakın. Kısım 12.8'in sonu Hilbert polinomunu kullanır, bu yüzden ondan önce Kısım 9.2 ve 9.3'ü okuyun.
- A16 Cohen-Macaulay Halkaları'na giden yol: Bölüm 1-9, Kısım 10.1-10.3 ve Bölüm 11 ve 12. Kısım 12.2'deki bir önerme, Kısım 10.4'teki Dedekind bölgelerini kullanır; onu atlayabilirsiniz.
- Bir dönemlik bir ders: Bölüm 1-7.
