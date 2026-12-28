---
title: "Bu kitap nasıl kullanılır"
source: content/A10-homological-algebra/00-front/01-a10-how-to-use.md
source_hash: "c56b7966"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki elemanlı grup tam sayılar üzerinde $x \mapsto -x$ ile etki etsin ve şu tam diziye bakın:

$$0 \to \mathbb{Z} \xrightarrow{\;2\;} \mathbb{Z} \to \mathbb{Z}/2 \to 0.$$

Etki her terime geçer. Şimdi yalnızca hareket etmeyen elemanları tutun. $\mathbb{Z}$'de bu 0 elemanıdır, $\mathbb{Z}/2$'de ise iki eleman da kalır. Demek ki sabit elemanların dizisi $0 \to 0 \to 0 \to \mathbb{Z}/2 \to 0$'dır ve tam değildir. 1'in sınıfı sabittir ve sabit bir tam sayıdan gelmez. Bir eleman kaybolmuştur.

Homolojik cebir böyle bir elemanın gittiği yeri bulur. Bu örnekte yer, bu etkiyle $\mathbb{Z}$'den yapılan, iki elemanlı bir $H^1$ grubudur. Ondan sonra $H^2, H^3, H^4, \dots$ grupları gelir; bunlar 2 periyoduyla $0, \mathbb{Z}/2, 0, \dots$'dır. $\mathbb{Z}/2$ teriminin de böyle grupları vardır. Bunlar birlikte diziyi onarır: dizi, her terimde tam olan uzun bir dizi olur.

Böyle gruplar aynı türden başka gruplardan kurulur. $S_3$ simetrik grubu $\mathbb{Z}$ üzerinde hiçbir şey hareket etmeyecek biçimde etki etsin. Onun $H^0, H^1, H^2, \dots$ grupları şunlardır:

$$\mathbb{Z},\ 0,\ \mathbb{Z}/2,\ 0,\ \mathbb{Z}/6,\ 0,\ \mathbb{Z}/2,\ 0,\ \mathbb{Z}/6,\ \dots$$

Bunların periyodu $H^1$'den itibaren 4'tür. Bölüm 10 bu listeyi, daha küçük olan $C_3$ ve $S_3/C_3$ gruplarından bir spektral diziyle bulur. @fig:a10-chapter-graph, kitabın on üç bölümünü dört kesim içinde ve bunların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:a10-chapter-graph {fig=a10-front-chapter-graph width=0.95}
Bu kitabın on üç bölümü, kısa başlıklarıyla, dört kesimin çerçeveleri içinde. Boyalı olan Bölüm 1-6 ve 8-10, ana teorem olan Grothendieck spektral dizisinin ispatını ve kullanımlarını içerir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, oklardan oluşan bir yolla kendisine ulaşılan bölümleri de kullanabilir. Bir bölüm çoğu zaman, kullandığı bir bölümün yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Başka oklardan oluşan bir yolun zaten verdiği bir ok çizilmemiştir.
:::

## Neden okumalı

A6'da bir tensör çarpımının birebirliği, Hom'un ise örtenliği kaybedebildiğini gördünüz. Her seferinde içeri bir tam dizi girdi ve dışarı boşluğu olan bir dizi çıktı. Bu kitap boşlukları ölçer. Fikir hep aynıdır. Bir nesnenin yerine bir çözülümünü, yani iyi nesnelerin bir kompleksini koyun. Funktörü komplekse uygulayın. Sonra kohomolojiyi alın. Cevap çözülüme bağlı değildir ve bu, kitabın ihtiyaç duyduğu ilk teoremdir.

O zaman aynı birkaç satır birçok teori verir. $\operatorname{Hom}$ funktörü, modüllerin genişlemelerini sayan $\operatorname{Ext}$ gruplarını verir. Tensör çarpımı, bir modülün düz olmaktan ne kadar uzak olduğunu ölçen $\operatorname{Tor}$'u verir. Bir grubun sabit elemanları, grupların genişlemelerini sayan ve bir cisim üzerindeki bölmeli cebirleri betimleyen grup kohomolojisini verir. Bir demetin kesitleri, yerel çözümlerin global bir çözümden ne kadar uzak olduğunu ölçen demet kohomolojisini verir.

Kitabın dönüm noktası Grothendieck spektral dizisidir. Bir $G \circ F$ bileşkesinin türetilmiş funktörlerini $F$'ninkilerden ve $G$'ninkilerden hesaplar:

$$E_2^{p,q} = (R^pG)(R^qF)(A) \Rightarrow R^{p+q}(GF)(A).$$

Normal bir alt grubu olan bir grup için, grubun kohomolojisini alt gruptan ve bölüm grubundan kurar. Sürekli bir dönüşüm için Leray spektral dizisidir. Kitabın son kesimi, komplekslerin kohomolojisi yerine kendileriyle çalışır. Orada bileşkeler hakkındaki teorem kısa tek bir formül olur.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir kompleksin, bir koninin ve bir toplam kompleksin kohomolojisini doğru işaretlerle hesaplamak;
- bir modülün ya da bir demetin çözülümünü kurmak ve türetilmiş funktörleri, üzerlerinde türetilmiş funktörlerin 0 olduğu nesnelerle yapılan herhangi bir çözülümle hesaplamak;
- $\mathbb{Z}$ üzerinde, polinom halkaları üzerinde ve grup halkaları üzerinde $\operatorname{Ext}$ ve $\operatorname{Tor}$'u hesaplamak ve $\operatorname{Ext}^1$'i genişlemeler olarak okumak;
- Hilbert'in syzygy teoremini ispatlamak ve bir polinom halkasının global boyutunu bulmak;
- bir grubun değişmeli çekirdekli genişlemelerini sınıflandırmak ve küçük grupların kohomolojisini hesaplamak;
- genişlemeler ve deformasyonlar için Lie cebiri kohomolojisini ve Hochschild kohomolojisini kullanmak;
- bir filtrasyondan ya da bir çift kompleksten bir spektral dizi kurmak ve onun düşük derecelerini okumak;
- Grothendieck spektral dizisini ispatlamak ve onu normal bir alt grup için ve sürekli bir dönüşüm için kullanmak;
- bir üçgenlenmiş kategoride, özellikle sekizyüzlü aksiyomuyla çalışmak;
- bir türetilmiş kategori tanımlamak, morfizmalarını hesaplamak ve orada türetilmiş funktörlerin bileşkesini almak.

## Bu kitap kimler için

Kitap, A6 Modüller'i ve F6 Kategori Teorisi'ni bitirmiş lisansüstü öğrencileri ve üniversitenin son yılındaki öğrenciler içindir. Kendi başına, arkadaşlarıyla ya da bir çalışma grubunda öğrenen yetişkinler için de yazılmıştır. Daha sonraki birçok kitap ondan başlar; A16 Cohen-Macaulay Halkaları, A19 Sadak Temsilleri, G10 Homotopi Teorisi, G14 Şemaların Kohomolojisi ve T6 Sınıf Cisimleri Teorisi bunlardandır.

Cebirsel topolojiye, Galois teorisine, cebirsel geometriye ya da Lie cebirlerine ihtiyacınız yoktur. Önceki kitapların şu parçalarına ihtiyacınız vardır.

- A6'dan: Bölüm 1-3 ve 5-8. Bunlar herhangi bir halka üzerindeki modülleri, tam dizileri, yılan lemmasını, projektif modülleri, tensör çarpımını, Hom'u, injektif ve düz modülleri ve dış kuvvetleri verir. Bölüm 13, Bölüm 6'nın son kısmı için merkezî basit cebirleri, Bölüm 14 ise Morita denkliğini verir.
- F6'dan: kategoriler, limitler, filtreli kolimitler ve eşleniklikler için Bölüm 1-6, Abel kategorileri için Bölüm 9, Kan genişlemeleri için Bölüm 11 ve bir uzay üzerindeki değişmeli grupların demetleri için Bölüm 12.
- A3'ten: Bölüm 7'deki yarı direkt çarpımlar ve genişlemeler, Bölüm 5'teki Sylow alt grupları ve Bölüm 11'deki, sunumlarıyla birlikte serbest gruplar; bunların hepsi Bölüm 6 ve 10 içindir.
- G1'den: Bölüm 4'teki demetler ve Bölüm 6'daki profinit gruplar için topolojik uzaylar, kompaktlık ve çarpım topolojisi.

Bu kitabın dayandığı kitaplar, yani doğrudan ya da başka kitaplar aracılığıyla ihtiyaç duyduğu bütün kitaplar arasında A1, A2, A4, F1, F3, N1 ve N3 ile, S22 dışındaki okul ciltleri de vardır. Önce @sec:a10-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir; bu yüzden yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün yanıtladığı, küçük bir kompleks, grup ya da cebir hakkında bir soru.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Yeni bir fikir önce, bir satıra sığan bir örnekte görülür. Sonra tanımlar, tam ispatlı teoremler ve daha fazla örnek gelir. Uzun bir ispat, numaralı adımlarla yazılmış planıyla başlar ve ispat bu planı izler. Adı “Dikkat” olan bir kutu, yapılması kolay bir hatanın adını koyar ve bu hataların birçoğu işaretlerle ilgilidir.
5. Algoritmalar. Her bölüm Go dilinde programlarla birlikte algoritmalar verir. Tam sayı matrislerinin bir kompleksinin kohomolojisi, bir minimal çözülüm, bir spektral dizinin bütün sayfaları ve bir koçevrime karşılık gelen grup bunlara örnektir. Programlar kitabın kaynağındaki `examples/A10` klasöründedir ve sayılarını kontrol eden testlerle birliktedir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de türetilmiş funktörler, grup kohomolojisi, üçgenlenmiş kategoriler ve türetilmiş kategoriler vardır. Global boyut ve Hochschild kohomolojisi yoktur; bu yüzden bu kitabın bazı teoremleri hâlâ biçimsel bir ispat bekler. Her bölümde bir Lean alıştırması vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir, F6, Bölüm 13 ise Mathlib'deki kategorileri gösterir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bunların büyük kısmı makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız ifade edilir; bunların büyük kısmında neden, ispatlarının bu kitabın kurmadığı araçları gerektirmesidir. Poincaré, Birkhoff ve Witt teoremi ile Brown'ın temsil edilebilirlik teoremi bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Bölüm 6, 7 ve 10, başlıkları “Bağlantı” ile başlayan kısımlarla biter. Bu kısımlar, bölümün, dayanılan kitapların dışındaki bir kitapla nerede buluştuğunu gösterir. Bu kitaplar A5 Galois Teorisi ve A9 Lie Cebirleri'dir. Ana metnin sonraki hiçbir kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okunur

Her diyagramı kendiniz çizin. Bu kitabın bir sayfasında çoğu zaman sözcükten çok ok vardır ve çizdiğiniz bir oku izlemek, yalnızca gördüğünüz bir oku izlemekten daha kolaydır. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

İlk hesapları küçük sayılarla elle yapın. Birkaç örnek birçok bölümde geri gelir. Her yeni tanımı ve her teoremi onların üzerinde test edin.

- $\mathbb{Z}$ ve $\mathbb{Z}/4$ halkaları üzerinde ve $C_2$ grubunun grup halkası üzerinde $\mathbb{Z}/2$ modülü.
- $k[x]$ üzerinde, $k[x, y]$ üzerinde ve $k[x]/(x^2)$ üzerinde bir modül olarak $k$ cismi.
- Her dönüşümü 2 ile çarpma olan $\dots \to \mathbb{Z}/4 \to \mathbb{Z}/4 \to \dots$ kompleksi.
- $C_n$, $S_3$, $C_2 \times C_2$, $D_4$ ve $Q_8$ grupları.
- Aralık üzerindeki ve çember üzerindeki sabit demet.

Bölüm 1'in işaretler tablosunu yanınızda bulundurun. Farklı kitaplar farklı işaretler seçer ve hiçbir seçim tek doğru seçim değildir. Bir hesap, içinde iki seçim karşılaştığında yanlış gider. Bu kitapta her nesne için tek bir seçim vardır ve tablo, başka kitaplardan ve Mathlib'den nasıl çevrileceğini söyler.

Bu kitaptaki birçok grup iki kez hesaplanır: metinde elle ve bölümün bir programıyla. Siz de aynısını yapın: cevabı tahmin edin, onu elle hesaplayın, sonra programı çalıştırın.

## Gösterim

$\mathcal{A}$ ve $\mathcal{B}$ Abel kategorileridir. $A$, $B$, $C$, $M$ ve $N$ bir Abel kategorisinin nesneleri ya da modüller ya da bunların kompleksleridir ve metin her seferinde hangisi olduğunu söyler. Bütün kompleksler kozincir kompleksleridir: $d^i\colon C^i \to C^{i+1}$ diferansiyeli dereceyi 1 artırır. $d_i\colon C_i \to C_{i-1}$ diferansiyeli dereceyi azaltan bir zincir kompleksi, $C^i = C_{-i}$ ile bu biçimde okunur. A6 ve G5 zincir kompleksleri yazar. $H^i(C)$ bir kompleksin kohomolojisi, $H_i(C)$ ise homolojisidir, dolayısıyla $H_i(C) = H^{-i}(C)$'dir.

$C[n]$, $n$ adım sola taşınmış $C$ kompleksidir, dolayısıyla $C[1]^i = C^{i+1}$'dir ve diferansiyeli $(-1)^n$ işaretini alır. $\operatorname{cone}(f)$ komplekslerin bir morfizmasının konisi, $\operatorname{Tot}(C)$ bir çift kompleksin toplam kompleksidir. $\operatorname{Hom}^\bullet(A, B)$ bütün derecelerdeki homomorfizmaların kompleksidir. $\mathsf{Ch}(\mathcal{A})$, $\mathsf{K}(\mathcal{A})$ ve $\mathsf{D}(\mathcal{A})$ sırasıyla kompleksler kategorisi, homotopi kategorisi ve türetilmiş kategoridir. Bunların üstündeki $+$, $-$ ve $b$ işaretleri sırasıyla alttan sınırlı, üstten sınırlı ve iki taraftan sınırlı kompleksler demektir.

$F$ ve $G$ toplamsal funktörlerdir. $R^iF$ ve $L_iF$, $F$'nin türetilmiş funktörleridir, $\mathbf{R}F$ ve $\mathbf{L}F$ ise türetilmiş kategoriler arasındaki funktörlerdir. $\delta$ bir bağlantı morfizmasıdır. $\operatorname{Ext}^i_R(M, N)$ ve $\operatorname{Tor}_i^R(M, N)$, $R$ halkası üzerinde Hom'un ve tensör çarpımının türetilmiş funktörleridir. Bölüm 6 ve 10'da $G$ aynı zamanda bir gruptur. O zaman $A^G$ ve $A_G$ bir $A$ $G$-modülünün değişmezleri ve kodeğişmezleri, $H^n(G, A)$ ve $H_n(G, A)$ ise $G$'nin $A$ değerli kohomolojisi ve homolojisidir.

$\mathcal{F}$ ve $\mathcal{G}$ değişmeli grupların demetleridir; F6 bunları $F$ ve $G$ diye yazar. $H^i(X, \mathcal{F})$, $X$ uzayının bu demet değerli kohomolojisidir ve virgülle yazılır. G5'te $H^n(X; G)$ tekil kohomolojisinde noktalı virgül vardır. $\mathfrak{g}$ bir Lie cebiri ve $U(\mathfrak{g})$ onun zarf cebiridir. $HH^n(A, M)$ Hochschild kohomolojisidir. $E_r^{p,q}$, bir spektral dizinin $r$ sayfasındaki bir terimdir; $p$ yatay eksende, $q$ düşey eksendedir ve $d_r$ onun diferansiyelidir. “A6, Kısım 5.3” gibi bir gönderme A6'nın bir kısmını gösterir.

## Dört kesim

Kesim I, yani Bölüm 1-4, kompleksler ve türetilmiş funktörler üzerinedir. Bölüm 1 kompleksleri, homotopileri ve kuazi izomorfizmaları tanımlar ve işaretleri belirler. Bölüm 2, komplekslerin bir kısa tam dizisinin uzun tam dizisini bulur ve onun bir koninin dizisi olduğunu gösterir. Bölüm 3 modüllerin, demetlerin ve komplekslerin projektif ya da injektif nesnelerle çözülümlerini kurar. Bölüm 4 türetilmiş funktörleri tanımlar, onları bir evrensel özellikle karakterize eder ve aralık ve çember üzerindeki demetler için kullanır.

Kesim II, yani Bölüm 5-7, halkaların, grupların ve cebirlerin kohomolojisi üzerinedir. Bölüm 5, $\operatorname{Ext}$ ve $\operatorname{Tor}$'u inceler ve Hilbert'in syzygy teoremini ispatlar. Bölüm 6 grup kohomolojisini inceler ve onu grupların genişlemeleri, cisimler ve bölmeli cebirler için kullanır. Bölüm 7 aynısını Lie cebirleri için ve ikinci kohomoloji grubunun deformasyonları betimlediği birleşmeli cebirler için yapar.

Kesim III, yani Bölüm 8-10, spektral diziler üzerinedir. Bölüm 8 bir spektral dizinin ne olduğunu ve nasıl okunacağını açıklar. Bölüm 9 filtrelenmiş bir kompleksin ve bir çift kompleksin spektral dizilerini kurar. Bölüm 10 dönüm noktasını ispatlar ve onunla gruplar için, sürekli dönüşümler için ve açık örtüler için hesap yapar.

Kesim IV, yani Bölüm 11-13, türetilmiş kategoriler üzerinedir. Bölüm 11 bir üçgenlenmiş kategorinin aksiyomlarını verir ve morfizmaları kesirlerle tersinir yapar. Bölüm 12, bir modülün ve çözülümlerinin izomorf olduğu türetilmiş kategoriyi kurar. Bölüm 13 türetilmiş kategoriler arasındaki türetilmiş funktörleri tanımlar. Modül kategorileri denk olmayan, türetilmiş kategorileri denk olan iki cebirle biter.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kendi kısımlarının kullandığı her kısmı içerir. @fig:a10-chapter-graph içindeki resmin programı bunu kısım kısım kontrol eder.

- Dönüm noktası: Bölüm 1-4, Kısım 5.1-5.4 ve 6.1-6.7, Bölüm 8, Kısım 9.1-9.4 ve Kısım 10.1-10.6.
- Cebirsel geometriye ve G14'e giden yol: Bölüm 1-5, 8 ve 9, Kısım 10.2, 10.3 ve 10.7 ve Bölüm 11-13.
- T6 Sınıf Cisimleri Teorisi'ne giden yol: Bölüm 1-6 ve 8-10.
- A19 Sadak Temsilleri'ne giden yol: Kısım 13.3 ve 13.6 dışında, Bölüm 1-5 ve 11-13.
- A16 Cohen-Macaulay Halkaları'na giden yol: Bölüm 1-5, 8 ve 9.
- G10 Homotopi Teorisi'ne giden yol: Bölüm 1-6 ve 8-12.
- Bir dönemlik bir ders: Bölüm 1-4, Kısım 5.1-5.6 ve Kısım 6.1-6.6.
