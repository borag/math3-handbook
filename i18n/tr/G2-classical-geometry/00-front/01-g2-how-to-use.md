---
title: Bu kitap nasıl kullanılır
source: content/G2-classical-geometry/00-front/01-g2-how-to-use.md
source_hash: "c7e9a92e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kâğıda çizilmiş bir üçgeni alın ve boyutunu ve biçimini koruyarak sayfanın başka bir yerine taşıyın. Bunu kâğıdı en çok üç kez katlayarak yapabilirsiniz; her katlama bir doğruya göre yansımadır. Bir topun üzerine çizilmiş bir üçgeni alın ve aynı biçimde taşıyın: yine büyük çemberlere göre üç yansıma yeter. Bir üçgenin açılarının toplamının $\pi$'den küçük olduğu hiperbolik düzlemde de aynı önerme geçerlidir. Felix Klein 1872'de, bir geometrinin bir hareketler grubuyla birlikte bir küme olduğunu ve geometrinin teoremlerinin hareketlerin koruduğu özellikler olduğunu önerdi. Bu kitap onun planını izler. Öklid düzlemini ve uzayını izometri gruplarıyla, afin ve projektif geometriyi daha büyük gruplarıyla, küreyi ve hiperbolik düzlemi de $3 \times 3$ matrislerin gruplarıyla inceler. Kitap, Öklid düzleminin, kürenin ve hiperbolik düzlemin her izometrisinin en çok üç yansımanın çarpımı olduğunu söyleyen teoremle biter; teorem üçü için bir kez ispatlanır. @fig:g2-chapter-graph içindeki resim, on iki bölümü ve bölümlerin birbirine nasıl dayandığını gösterir.

::: figure fig:g2-chapter-graph {fig=g2-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, kesimlere göre renklendirilmiş. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi doğrudan kullandığını söyler. Üst sıra düzlemin aksiyomlarından hiperboloit modeline gider. Orta sırada desen grupları ve afin bölümler yer alır; alt sıra projektif geometriden Erlangen programına gider.
:::

## Neden okumalı

Geometri, matematiğin ilk kitaplarındaki biçimiyle hâlâ öğretilen en eski dalıdır. Öklid'in Elemanlar'ı iki bin yıl boyunca bir ispatın örneği oldu. On dokuzuncu yüzyılda bu örnek yıkıldı: geometriciler paralellik aksiyomunun geçerli olmadığı düzlemler, sonsuzdaki noktaları olan düzlemler ve sonlu sayıda noktası olan düzlemler buldular. Bu kitap bu yıkımdan neyin çıktığını anlatır. Araçlar A2 ve A3'ün araçlarıdır: matrisler, kuadratik formlar ve gruplar.

Bu araçların matematik dışında da kullanımları vardır. Bir kristalin 230 simetri grubundan biri vardır ve Bölüm 4'teki 17 grup bunların düzlemdeki biçimidir. Bir kamera, bir sayfanın düzlemini bir fotoğrafın düzlemine projektif bir dönüşümle götürür; Bölüm 9 perspektifi kaldıran dönüşümü hesaplar. Dünya üzerinde yön bulma küresel trigonometriyi kullanır (Bölüm 7). Özel görelilik, Bölüm 10'daki hiperbolik düzlemin hareketler grubu olan Lorentz grubunu kullanır. Matematikte bu kitap G25 Geliş Geometrisi ve Binalar'a, hiperbolik düzlemin eğriliği sabit $-1$ olan bir yüzey olarak geri döndüğü G3 Eğriler ve Yüzeyler'e ve G8 Riemann Geometrisi'ne götürür.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- Öklid'in postulatlarını ve Hilbert'in aksiyomlarını okumak, nötr geometrinin teoremlerini bunlardan ispatlamak ve geliş aksiyomlarının sonlu modellerini kurmak;
- düzlemin ve uzayın izometrilerini sınıflandırmak ve onları yansımaların çarpımı olarak yazmak;
- uzayın sonlu dönme gruplarını ve beş Platon cisminin simetri gruplarını bulmak;
- bir desende yedi friz grubunu ve on yedi duvar kâğıdı grubunu tanımak;
- afin uzayda barisentrik koordinatlarla çalışmak ve Ceva, Menelaus, Carathéodory, Radon ve Helly teoremlerini ispatlamak;
- konikleri ve kuadrikleri, bir formun imzasıyla, izometri farkıyla ve afin dönüşüm farkıyla sınıflandırmak;
- küresel üçgenleri çözmek ve bir küresel üçgenin alanını açılarından bulmak;
- herhangi bir cisim üzerindeki projektif düzlemde Desargues ve Pappus teoremleriyle ve sonlu düzlemlerle çalışmak;
- projektif dönüşümleri, temel teoremi ve çapraz oranı kullanmak ve Pascal teoremini ispatlamak;
- hiperbolik düzlemin hiperboloit modelinde hesap yapmak ve hiperbolik üçgenleri çözmek;
- araç olarak evirtimi kullanarak hiperboloit, Poincaré diski, yarı düzlem ve Klein modeli arasında geçiş yapmak;
- Klein'ın Erlangen programını ifade etmek ve Öklid düzlemi, küre ve hiperbolik düzlem için üç yansıma teoremini ispatlamak.

## Bu kitap kimler için

Kitap, A2 İleri Doğrusal Cebir ile A3 Gruplar kitaplarını bitirmiş, üniversitenin ikinci sınıfındaki öğrenciler içindir. Kendi başına öğrenen ve okuldaki geometriyi doğrusal cebirin ve grup teorisinin araçlarıyla yeniden görmek isteyen yetişkinler için de yazılmıştır. Kitabı bir grup arkadaşla birlikte okuyabilirsiniz: her kısmın şekilleri elle çizilebilir, sonuçlar da bir cetvelle, bir pergelle ya da kısa bir programla kontrol edilebilir.

A1 Doğrusal Cebir'den vektörler, iç çarpım ve vektörel çarpım (Bölüm 1) ile homojen koordinatlar (Kısım 6.7) gerekir. Determinantlar (Bölüm 7), özdeğerler (Bölüm 8), ortogonal matrisler (Bölüm 10) ve esas eksenlerle spektral teorem (Bölüm 12) de gerekir. A2'den cisimler (Bölüm 1) ile çift doğrusal ve kuadratik formlar ve bunların imzası (Bölüm 10) gerekir. A3'ten gruplar ve dihedral gruplar (Bölüm 1), alt gruplar ve yan kümeler (Bölüm 2) ile homomorfizmalar ve bölüm grupları (Bölüm 3) gerekir. Yörüngeleri ve sabitleyenleriyle grup etkileri (Bölüm 4), alterne gruplar (Bölüm 6) ve yarı direkt çarpımlar (Bölüm 7) de gerekir. Okuldaki geometri de gerekir: S12, S16 ve S19'un öğrettiği biçimiyle eş ve benzer üçgenler, bir üçgenin açılarının toplamı ve kosinüs teoremi. Bu kitap bu konuları yeniden öğretmez. Her bölüm, kullandığı sonuçları kaynağıyla hatırlatan kısa bir paragrafla başlar ve sonra devam eder.

Önce @sec:g2-are-you-ready kısmındaki testi çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten A1, A2, A3 ya da okul kitabı kısmının adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım bir şekille başlar, sonra tanımları, tam ispatlarıyla teoremleri ve başka örnekleri verir. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı gösterir.
5. Algoritmalar. Her bölümün son kısmı, Go dilinde programlarıyla algoritmalar verir. Programlar, kitabın kaynağındaki `examples/G2` klasöründe, onları kontrol eden testlerle birlikte durur. Bu programlar sonlu bir düzlemin aksiyomlarını kontrol eder, bir izometriyi yansımaların çarpımı olarak yazar, yirmiyüzlünün dönmelerini listeler ve bir duvar kâğıdı deseninin grubunu belirler. Diğerleri beş noktadan geçen koniği bulur, küresel ve hiperbolik üçgenleri çözer, sonlu projektif düzlemlerde hesap yapar, bir fotoğraftan perspektifi kaldırır ve hiperbolik düzlemin döşemelerini çizer.
6. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Kitabın bazı sonuçları, serinin Lean kütüphanesinde, bir ispatın her adımını kontrol eden bir bilgisayar programı olan Lean ile de ispatlanmıştır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir. Lean kütüphanesi Mathlib'de evirtim, yansımalar, afin uzaylar, projektif uzaylar ve üst yarı düzlem vardır. Çapraz oran, duvar kâğıdı grupları ve hiperboloit modeli henüz yoktur; bu yüzden bu kitabın bazı teoremlerinin henüz biçimsel bir ispatı yoktur.

## Nasıl okunur

Şekli çizin. Bir ispatı okumadan önce, önermedeki düzeni bir cetvel ve bir pergelle çizin ya da bir bilgisayara koordinatlardan çizdirin. Sonra üzerine koordinatlar koyun ve önermeyi sayılarla bir örnekte kontrol edin. Bu kitaptaki ispatların çoğu iki yolla yapılabilir: doğrular ve çemberlerle sentetik bir akıl yürütmeyle ve matrislerle bir hesapla. Metin birini verdiğinde ötekini deneyin.

Bölüm 7 ile 12 arasında aynı nesnenin birçok modeli vardır. Hiperbolik düzlem bir hiperboloidin bir kanadı, bir disk ve bir yarı düzlemdir; onun bir doğrusu da bir düzlemle alınan bir kesit, bir çember yayı ya da bir kiriştir. Köşeleri verilen üç noktada olan üçgen gibi tek bir örnek seçin ve onu her modelde izleyin.

## Gösterim

Bir nokta $P$, $Q$ ya da $R$, bir doğru $\ell$, $m$ ya da $n$, uzayda bir düzlem de $\Pi$ ile gösterilir. İki noktanın uzaklığı $|PQ|$, $Q$ noktasındaki açı $\angle PQR$ ile gösterilir. $\mathrm{E}^2$ ve $\mathrm{E}^3$ Öklid düzlemi ve uzayıdır, $S^2$, $\mathbb{R}^3$ içindeki birim küredir, $\mathbf{H}^2$ de hiperbolik düzlemdir. Disk $\mathbb{D}$, üst yarı düzlem $U$ ile gösterilir. Bir $F$ cismi üzerindeki projektif düzlem $\mathbf{P}^2(F)$ ile, onun homojen koordinatlardaki bir noktası da A1, Kısım 6.7'deki gibi $[x : y : z]$ ile gösterilir.

Gruplar A1 ve A3'teki gruplardır: $\mathrm{GL}_n$, $\mathrm{SL}_n$ ve $\mathrm{O}(n)$. Yeni gruplar şunlardır: $\mathrm{SO}(n)$, $\mathrm{E}^n$'nin izometrilerinin grubu $\mathrm{E}(n)$, afin grup $\mathrm{AGL}_n(F)$, projektif grup $\mathrm{PGL}_{n+1}(F)$ ve $\mathrm{O}^+(2,1)$ alt grubuyla Lorentz grubu $\mathrm{O}(2,1)$. $\operatorname{Isom}(X)$, bir $X$ geometrisinin izometrilerinin grubudur. Bir $\ell$ doğrusuna göre yansıma $\sigma_\ell$, $P$ etrafında $\theta$ açısı kadar dönme $\rho_{P,\theta}$, $\mathbf{v}$ ile öteleme de $\tau_{\mathbf{v}}$ ile gösterilir. Dört noktanın çapraz oranı $(A, B; C, D)$ (Bölüm 9), merkezi $O$ ve yarıçapı $r$ olan çembere göre evirtim de $\iota_{O,r}$ (Bölüm 11) ile gösterilir. Bölüm 10 ile 12 arasında $\langle \mathbf{x}, \mathbf{y} \rangle$, standart iç çarpım değil, $x_1 y_1 + x_2 y_2 - x_3 y_3$ Lorentz formudur. “A3, Kısım 4.3” gibi bir gönderme A3'ün bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1 ile 4 arası, Öklid düzlemini ve uzayını inceler. Bölüm 1 düzlemi Hilbert'in aksiyomlarından kurar ve paralellik aksiyomunun neyi eklediğini sorar. Bölüm 2 düzlemin izometrilerini sınıflandırır ve düzlem için üç yansıma teoremini ispatlar. Bölüm 3 aynısını uzay için yapar ve Platon cisimleriyle birlikte sonlu dönme gruplarını bulur. Bölüm 4 bir şerit üzerindeki ve bir duvar üzerindeki desenlerin gruplarını bulur. Kesim II, Bölüm 5 ve 6, uzaklığı unutur, doğruları ve oranları tutar: afin geometri ve bir kuadratik formun konikleri ve kuadrikleri. Kesim III, Bölüm 7 ile 9 arası, küreyi ve herhangi iki doğrunun kesiştiği projektif düzlemi inceler. Kesim IV, Bölüm 10 ile 12 arası, hiperbolik düzlemi $(2, 1)$ imzalı bir formdan kurar ve onu evirtimle diskte ve yarı düzlemde çizer. Son bölümü, kitaptaki bütün geometrileri Klein'ın programına yerleştirir.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Bir dönemlik temel yol: Bölüm 1, 2, 5, Bölüm 7 ile 10 arası ve Bölüm 12.
- Dönüm noktasına giden kısa yol: Bölüm 2, 7 ve 10, Kısım 12.1, 12.3 ve 12.5 ile birlikte.
- Kristalografiye ve G25'e giden simetri yolu: Bölüm 2 ile 4 arası.
- G7 Cebirsel Varyeteler'e ve G25'e giden projektif yol: Bölüm 5, 6, 8 ve 9.
- N5 Karmaşık Analiz'e, G3'e ve G8'e giden hiperbolik yol: Bölüm 7 ve Bölüm 10 ile 12 arası.
- Hesaplama yolu: her bölümün son kısmı, bölümünde kendinden önceki kısımlardan sonra okunur.
