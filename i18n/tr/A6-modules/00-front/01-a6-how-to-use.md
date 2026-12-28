---
title: Bu kitap nasıl kullanılır
source: content/A6-modules/00-front/01-a6-how-to-use.md
source_hash: "14ee2c53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Modül, skalerleri bir halkadan gelen bir vektör uzayıdır. $\mathbb{Z}$ halkasıyla bir modül değişmeli bir gruptur, $k[x]$ halkasıyla ise bir vektör uzayı ile bir doğrusal dönüşümden oluşur. A4 bu iki durumu, sonlu değişmeli grupları sınıflandırmak ve bir matrisi rasyonel biçimine ve Jordan biçimine getirmek için kullandı. Bu kitap halkayı herhangi bir halka olarak alır. Özellikle $M_n(k)$ matrisleri, $\mathbb{H}$ kuaterniyonları ya da sonlu bir grubun $k[G]$ grup cebiri gibi değişmeli olmayan halkalar da buna girer. Kitabın ana teoremi olan Artin-Wedderburn teoremi şunu söyler: bütün modülleri basit parçalara ayrılan bir halka, bölme halkaları üzerindeki matris halkalarının çarpımıdır. Örneğin $\mathbb{Q}[S_3] \cong \mathbb{Q} \times \mathbb{Q} \times M_2(\mathbb{Q})$ olur ve her sonlu $G$ grubu için $\mathbb{C}[G]$, $M_{n_i}(\mathbb{C})$ halkalarının çarpımıdır. Kitap bu yolda, cebirin geri kalanının her gün kullandığı araçları kurar: tam diziler, projektif, injektif ve düz modüller, tensör çarpımı ve Hom, bir de uzunluk. Kitap merkezî basit cebirlerle, Brauer grubuyla ve Morita denkliğiyle biter. @fig:a6-chapter-graph kitabın beş kesimini ve bunların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:a6-chapter-graph {fig=a6-front-chapter-graph width=0.95}
Bu kitabın on dört bölümü, kısa başlıklarla, beş kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Bir kesim, oklardan oluşan bir yolla kendisine varılan her kesimi de kullanır; bu yüzden Kesim V, Kesim IV üzerinden Kesim III'ü kullanır.
:::

## Neden okumalı

Modüller cebirin ortak dilidir. Bir grubun temsili, grup cebiri üzerinde bir modüldür. Bir halkanın ideali, halka üzerinde bir modüldür. Tam sayı katsayılı bir doğrusal denklem sistemi ise serbest $\mathbb{Z}$-modüller arasında bir dönüşümdür. Tam diziler ve yılan lemması, homolojik cebirin ve cebirsel topolojinin ilk adımlarıdır. Tensör çarpımı gerçek bir vektör uzayını karmaşık yapar, iki cismi çarpar ve A2'deki dış cebiri herhangi bir halka üzerinde kurar. Artin-Wedderburn teoremi sonlu grupların karakter teorisinin temelidir; kuaterniyon cebirleri ve Brauer grubu ise sayı teorisine götürür. Bu fikirlerin her biri aynı zamanda küçük bir durumda elle yapabileceğiniz bir hesaptır ve kitap bunun nasıl yapıldığını gösterir.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- $M_n(k)$, $k[G]$ ve $\mathbb{H}$ gibi değişmeli olmayan halkalar üzerinde sol modüllerle, sağ modüllerle ve çift modüllerle çalışmak, endomorfizma halkalarını hesaplamak;
- değişmeli diyagramları okumak ve kovalamak, beş lemmasını ve yılan lemmasını ispatlamak ve kullanmak;
- bir modülün serbest, projektif, injektif ya da düz olup olmadığına standart durumlarda karar vermek ve serbest çözülümler kurmak;
- Smith ve Hermite normal biçimlerini elle hesaplamak, bunları $\mathbb{Z}$ üzerindeki doğrusal sistemleri çözmek, bir çizgenin kritik grubunu bulmak ve bir matrisin kanonik biçimlerini bulmak için kullanmak;
- tensör çarpımlarını ve homomorfizma gruplarını hesaplamak, sağ tamlığı ve sol tamlığı kullanmak ve tensör-Hom eşlenikliğini ispatlamak;
- cisimlerin ve matris cebirlerinin tensör çarpımlarını hesaplamak, bir modülü yerelleştirmek ve yerel özellikleri kullanmak;
- tensör, simetrik, dış ve Clifford cebirleriyle çalışmak ve Cayley-Hamilton teoremini herhangi bir değişmeli halka üzerinde ispatlamak;
- bir modülün uzunluğunu hesaplamak ve sonlu uzunluklu modüller için Jordan-Hölder ve Krull-Schmidt teoremlerini ispatlamak;
- Schur lemmasını ispatlamak, bir modülün yarı basit olup olmadığına karar vermek ve yarı basit modülleri ve halkaları ayrıştırmak;
- Artin-Wedderburn teoremini ispatlamak ve küçük grupların grup cebirlerini ayrıştırmak;
- Jacobson radikalini hesaplamak, Nakayama lemmasını ispatlamak ve kullanmak;
- kuaterniyon cebirleriyle ve merkezî basit cebirlerle çalışmak, Skolem-Noether teoremini, çift merkezleyen teoremini, Frobenius teoremini ve Wedderburn'ün küçük teoremini ispatlamak, $\operatorname{Br}(\mathbb{R})$'yi hesaplamak;
- $R$ ile $M_n(R)$'nin aynı modüllere sahip olduğunu ispatlamak, Morita teoremini ifade etmek ve kullanmak.

## Bu kitap kimin için

Kitap, A2 İleri Doğrusal Cebir'i ve A4 Halkalar'ı bitirmiş üniversite üçüncü sınıf öğrencileri içindir. Kalem ve bilgisayarla, çoğu kez bir çalışma grubuyla kendi kendine çalışan yetişkinler için de yazılmıştır. Üçüncü sınıftaki cebir kitaplarından biridir ve A5 Galois Teorisi ile A8 Sonlu Grupların Temsilleri'nin yanında yer alır. A8 bu kitaptan başlar; A7 Değişmeli Cebir, A9 Lie Cebirleri, A10 Homolojik Cebir ve A18 Değişmeli Olmayan Halkalar da öyle.

A4'ün şu bölümlerini bilmeniz gerekir: Bölüm 1, 2, 3, 4, 7, 8, 9, 10 ve 11. Bu bölümler halkaları, idealleri ve bölüm halkalarını, kesirler halkalarını, esas ideal bölgelerini, Çin kalan teoremini ve değişmeli bir halka üzerinde modülleri kapsar. Smith normal biçimini ve yapı teoremini, rasyonel biçimi ve Jordan biçimini ve zincir koşullarını da kapsar. Bu kitap bu sonuçları adlarıyla ve etiketleriyle hatırlatır, yeniden ispatlamaz. A2'nin Bölüm 2, 7, 11 ve 12'sini de bilmeniz gerekir: bölüm uzayları, Jordan biçimi, vektör uzaylarının tensör çarpımı ve dış kuvvetler. A3'ün Bölüm 4 ve 9'undan grupların sınıf denklemini ve Jordan-Hölder teoremini bilmeniz gerekir. Önce @sec:a6-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten A2, A3 ya da A4 kısmının adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım, elle hesap yapabileceğiniz bir modülle başlar: sonlu bir değişmeli grup, bir matrisli vektör uzayı ya da $2 \times 2$ matris halkası üzerinde bir modül gibi. Sonra tanımlar, tam ispatlı teoremler ve daha çok örnek gelir. Uzun bir ispat, numaralı adımlarla planıyla ve ispatın bir diyagramıyla başlar. “Tuzak” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Bazı kısımlar, Go dilinde bir programla bir algoritma verir. Programlar, kitabın kaynağındaki `examples/A6` klasöründedir ve onları denetleyen testlerle birlikte gelir. Smith ve Hermite normal biçimlerini, serbest $\mathbb{Z}$-modül komplekslerinin homolojisini, çizgelerin kritik gruplarını ve sonlu değişmeli grupların tensör çarpımlarını ve homomorfizma gruplarını hesaplarlar. Ayrıca Clifford cebirlerindeki çarpımları, grup cebirlerinin ayrışımını, Jacobson radikallerini ve kuaterniyon cebirlerini hesaplarlar. Her biri, küçük bir durumda elle kontrol edebileceğiniz sayılar yazdırır.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden ve kitaplardan alınmıştır. Her alıştırmanın çözümü ya da ipucu kendi bölümünün sonundadır.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Kitabın teoremlerinin birçoğu aynı zamanda, bir ispatın her adımını denetleyen bir bilgisayar programı olan Lean'de, serinin Lean kütüphanesinde ispatlanmıştır ve her bölümde Lean'de bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir. Lean kütüphanesi Mathlib'de modül teorisinin büyük bir kısmı bulunur: tam diziler, projektif ve injektif modüller, tensör çarpımları, yarı basit modüller, Artin-Wedderburn teoremi, Jacobson radikali ve Morita denkliği. Krull-Schmidt teoremi, Skolem-Noether teoremi, çift merkezleyen teoremi ve Frobenius teoremi orada yoktur; bu yüzden bunlarla ilgili teoremlerin henüz Lean ispatı yoktur.

## Nasıl okunur

İspatlar bu kitabın ana içeriğidir. Her ispatı kalemle okuyun. Bir ispatı okumadan önce, birkaç dakika boyunca fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Her bölümde dört tür modül geri gelir. İlk ikisi, değişmeli gruplar olan $\mathbb{Z}$-modüller ve matrisli vektör uzayları olan $k[x]$-modüllerdir. Öteki ikisi, $M_2(k)$ matris halkası üzerindeki modüller ve devirli bir grubun $k[C_n]$ grup cebiri üzerindeki modüllerdir. Genel bir teoremi okumadan önce onu bunlardan biri üzerinde kontrol edin. Diyagramlı bir ispatı okumadan önce diyagramı kopyalayın ve bir elemanı onun içinde izleyin. Kitabın diyagramlarının çoğu kareler ve dönüşüm sıralarıdır; parmağınızla izlediğiniz bir eleman ispatın neden işlediğini gösterir.

Bilgisayar, $3 \times 3$'ten büyük matrisler için ve boyutu 6'dan büyük grup cebirleri için yararlıdır; kitabın Go programları bunları yapar. Küçük durumları önce elle yapın. $3 \times 3$ bir tam sayı matrisinin Smith normal biçimi ve $\mathbb{Q}[C_6]$'nın ayrışımı kalemle birkaç dakika sürer ve programın öğrettiğinden daha çok şey öğretir.

## Gösterim

Halkalar $R$ ve $S$ ile yazılır. Bir $1$ elemanları vardır ve her zaman değişmeli değildirler. Cisim $k$ ya da $K$, bölme halkası $D$ ile gösterilir. Başka türlü söylenmedikçe modül bir sol modüldür. ${}_R M$ bir sol $R$-modüldür, $M_R$ bir sağ $R$-modüldür ve ${}_R M_S$ bir $(R, S)$-çift modüldür. $R^{\mathrm{op}}$, $R$'nin karşıt halkasıdır. $\operatorname{Hom}_R(M, N)$, $M$'den $N$'ye $R$-modül homomorfizmalarının grubudur ve $\operatorname{End}_R(M)$, $M$'nin endomorfizma halkasıdır. $M \otimes_R N$, bir sağ $M$ modülü ile bir sol $N$ modülünün tensör çarpımıdır. $S^{-1}M$, bir modülün $S$ çarpımsal kümesinde yerelleştirilmesidir ve $M_{\mathfrak{p}}$ onun $\mathfrak{p}$ asalında yerelleştirilmesidir. $\ell(M)$, $M$'nin uzunluğudur, $\operatorname{soc}(M)$ onun kaidesidir ve $J(R)$, $R$'nin Jacobson radikalidir. A2'de $J$ harfi bir Jordan matrisiydi; bu kitapta $J(R)$ her zaman radikaldir.

$M_n(R)$, $R$ üzerinde $n \times n$ matrislerin halkasıdır ve $T_n(k)$, $k$ üzerinde üst üçgen matrislerin halkasıdır. $k[G]$, sonlu bir $G$ grubunun $k$ üzerindeki grup cebiridir ve $C_n$, mertebesi $n$ olan devirli gruptur. $\mathbb{H}$, Hamilton'un kuaterniyonlarının halkasıdır, $(a, b)_k$, $i^2 = a$, $j^2 = b$ ve $ij = -ji$ olan, $k$ üzerindeki kuaterniyon cebiridir ve $\operatorname{Br}(k)$, $k$'nin Brauer grubudur. $\mathbb{Z}/n$, $\mathbb{Z}_{(p)}$ ve $\mathbb{Z}(p^\infty)$ sırasıyla $n$ modülünde tam sayılar, paydaları $p$ ile aralarında asal olan rasyonel sayılar ve Prüfer grubudur. “A4, Kısım 9.3” gibi bir gönderme, A4'ün bir kısmını gösterir.

## Beş kesim

Kesim I, Bölüm 1-4, dili verir: herhangi bir halka üzerinde modüller, çift modüller ve endomorfizma halkaları, beş lemması ve yılan lemmasıyla tam diziler, serbest ve projektif modüller. Son bölümü, A4'ün yapı teoremini tam sayı katsayılı doğrusal sistemlerde, çizgelerin kritik gruplarında ve matrislerin normal biçimlerinde kullanır. Kesim II, Bölüm 5-8, konunun iki funktörünü, tensör çarpımını ve Hom'u kurar ve aralarındaki eşlenikliği ispatlar. Bu eşlenikliği injektif ve düz modüller için, yerelleştirme için ve tensör, simetrik, dış ve Clifford cebirleri için kullanır. Kesim III, Bölüm 9, modülleri uzunluklarıyla ölçer ve Jordan-Hölder ile Krull-Schmidt teoremlerini ispatlar. Kesim IV, Bölüm 10-12, yarı basit modülleri ve halkaları inceler, Artin-Wedderburn teoremini ispatlar ve yarı basit olmayan halkaları incelemek için Jacobson radikalini kullanır. Kesim V, Bölüm 13 ve 14, merkezî basit cebirleri, kuaterniyon cebirlerini ve Brauer grubunu inceler ve iki halkanın ne zaman aynı modüllere sahip olduğunu söyleyen Morita denkliğiyle biter.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Her okuyucu için çekirdek: Bölüm 1-3, 5 ve 6.
- Sonlu grupların temsillerine giden yol (A8): Bölüm 1-3, 5, 6 ve 9-13.
- Değişmeli cebire giden yol (A7): Bölüm 1-7 ve 9, bir de Kısım 8.1-8.5 ve 12.1-12.5. Bölüm 8 Fitting ideallerine kadar, Bölüm 12 ise radikal, Nakayama lemması ve Artin halkaları için gerekir. Kısım 12.4 ve 12.5, Bölüm 10 ve 11'den yarı basit halkalar üzerine dört sonucu aktarır. Bu yolda bunların ifadelerini okuyun ve onları verilmiş kabul edin.
- Homolojik cebire giden yol (A10): Bölüm 1-3 ve 5-8; kısımlarından ikisi için ayrıca Bölüm 13 ve 14.
- Lie cebirlerine ve değişmeli olmayan halkalara giden yol (A9 ve A18): Bölüm 1, 2, 5, 8, 9 ve 10.
- Hesaplama ve uygulamalar için yol: Bölüm 1-5.
- Bir dönemlik bir ders: Bölüm 1-3, 5, 6 ve 9-11.
