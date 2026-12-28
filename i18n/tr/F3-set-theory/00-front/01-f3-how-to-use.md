---
title: Bu kitap nasıl kullanılır
source: content/F3-set-theory/00-front/01-f3-how-to-use.md
source_hash: "a76f350a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de kümeleri matematiğin dili olarak kullandınız: bir fonksiyon sıralı ikililerden oluşan bir kümedir, bir bağıntı bir çarpımın alt kümesidir ve gerçek sayılar bir küme oluşturur. F1 kümeleri güvenerek kabul etti ve ilk sıkıntı belirtileriyle Russell paradoksunda ve hiçbir kümenin kuvvet kümesi kadar büyük olmadığını söyleyen Cantor teoreminde karşılaştı. Bu kitap kümelerin kendisini inceleme konusu yapar. Kısa bir aksiyom listesinden, yani seçim aksiyomlu Zermelo-Fraenkel küme teorisinin (ZFC) aksiyomlarından başlar ve F1'deki bütün sayıları bu aksiyomların içinde kurar. Sonra sonsuzu iki tür sayıyla ölçer. Ordinaller, her doğal sayının ötesine geçen bir sürecin adımlarını sayar. Kardinaller ise bir kümenin büyüklüğünü ölçer. Kitap, sonsuz kardinallerin aritmetiğinde sona erer: her sonsuz $\kappa$ kardinali için $\kappa \cdot \kappa = \kappa$ ve süreklilik $2^{\aleph_0}$ sayısının $\aleph_\omega$ olmadığını gösteren König teoremi. @fig:f3-chapter-graph içindeki resim, kitabın dört kesimini ve bunların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:f3-chapter-graph {fig=f3-front-chapter-graph width=0.95}
Bu kitabın on bir bölümü, kısa başlıklarıyla, dört kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden ötekine giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Her kesim kendinden önceki bütün kesimleri kullanır.
:::

## Neden okumalı

Küme teorisi, matematiğin geri kalanının üzerinde durduğu zemindir. Maksimal ideal alan bir analizci seçim aksiyomunu kullanır. Sonsuz boyutlu bir vektör uzayının tabanını alan bir cebirci de, sonsuz sayıda kompakt uzayın çarpımını alan bir topolojici de öyle. Her durumda ispat, seçim aksiyomunun Zorn lemması denen biçimini kullanır ve bu lemmayı Bölüm 7 ispatlar. Bir ispat doğal sayıların ötesinde “ve böyle devam eder” diye ilerlediğinde, Bölüm 4'teki sonlu ötesi özyinelemeyi kullanır. Mathlib gibi bir biçimsel matematik kütüphanesi ordinalleri ve kardinalleri bu kitaptaki gibi tanımlar ve her bölümün son kısmı bu tanımları gösterir. Zorlama, model teorisi ve matematiğin temelleri üzerine sonraki kitaplar buradan başlar.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- ZFC aksiyomlarını söylemek, her birinin neden orada olduğunu anlatmak; ikilileri, fonksiyonları ve $\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$, $\mathbb{R}$ sayı sistemlerini küme olarak kurmak;
- her iyi sıralı kümenin tek bir ordinalle izomorf olduğunu ispatlamak, ardıl ordinalleri limit ordinallerden ayırmak;
- önermeleri sonlu ötesi tümevarımla ispatlamak, fonksiyonları sonlu ötesi özyinelemeyle tanımlamak;
- ordinalleri toplamak, çarpmak ve kuvvetlerini almak, $\varepsilon_0$'ın altındaki bir ordinali Cantor normal biçiminde yazmak ve Goodstein teoremini ispatlamak;
- kardinalleri başlangıç ordinalleri olarak tanımlamak ve her sonsuz $\kappa$ kardinali için $\kappa \cdot \kappa = \kappa$ olduğunu ispatlamak;
- seçim aksiyomunun, iyi sıralama teoreminin ve Zorn lemmasının denk olduğunu ispatlamak ve Zorn lemmasını cebirde ve analizde kullanmak;
- kofinaliteleri hesaplamak, düzenli kardinalleri tekil kardinallerden ayırmak, König teoremini ispatlamak ve $2^{\aleph_0} \ne \aleph_\omega$ sonucunu çıkarmak;
- bir küme üzerindeki filtrelerle ve ultrafiltrelerle, kapalı sınırsız kümelerle ve durağan kümelerle çalışmak ve Fodor lemmasını ispatlamak;
- $V_\alpha$ kümülatif hiyerarşisini ve bir kümenin rankını tarif etmek, yansıma ilkesini ispatlamak;
- bu kitabın ifadelerini Lean'de, Mathlib'in `Set`, `Ordinal`, `Cardinal` ve `ZFSet` tipleriyle okumak ve yazmak.

## Bu kitap kimler için

Kitap, F1 İspatlar'ı bitirmiş ikinci sınıf üniversite öğrencileri içindir. Ayrıca kendi başına öğrenen ve matematiğin sonsuz kümelerinin neyden yapıldığını merak eden yetişkinler içindir. F9 Zorlama ve küme teorisi üzerine sonraki kitaplar buradan başlar ve pek çok başka kitap Zorn lemması için bu kitaptaki Bölüm 7'ye atıf yapar.

F1'in tamamına ihtiyacınız var. Bu kitap onun altı bölümünü en çok kullanır: kümeler üzerine Bölüm 4, fonksiyonlar ve bağıntılar üzerine Bölüm 5 ve 6, tümevarım ve özyineleme üzerine Bölüm 7, kardinalite üzerine Bölüm 10 ve Peano sistemi üzerine Bölüm 11. Lean kısımları Bölüm 12'yi kullanır. Birçok okuyucu F2 Mantık, A2 İleri Doğrusal Cebir ve F4 Biçimsel Matematik kitaplarını da okumuştur. Bu kitap onlara ihtiyaç duymaz ama onlarla nerede buluştuğunu söyler. Önce @sec:f3-are-you-ready testini çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten F1 kısmının adını verir, böylece yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün aynı parçaları vardır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı bu kitaptaki ve F1'deki bölümler.
4. Kısımlar. Her kısım, elle ya da bir programla kontrol edebileceğiniz küçük bir örnekle başlar: ağaç olarak çizilmiş üç elemanlı bir küme, beş noktanın bir iyi sıralaması, $\omega^2$'nin altında bir ordinal. Sonra tanımları, tam ispatlı teoremleri ve daha çok örneği verir. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir.
5. Algoritmalar. Bazı kısımlar Go dilinde bir programla bir algoritma verir. Programlar kitabın kaynağındaki `examples/F3` klasöründedir ve onları kontrol eden testler vardır. Programlar kalıtsal sonlu kümeleri doğal sayılarla kodlar, iyi sıralamaları kontrol eder ve Cantor normal biçimindeki ordinallerle hesap yapar. Ayrıca Goodstein dizilerini çalıştırır, Bölüm 6'daki çiftleme fonksiyonuyla ikilileri listeler ve filtreleri ve kapalı sınırsız kümeleri küçük durumlarda test eder.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, cevapları bölümün sonunda.
7. Lean'de bir kısım, bölümün sonunda. Mathlib'in bölümün sonuçlarını nasıl ifade ettiğini gösterir ve metin her satırı açıklar. Lean'i çalıştırmadan okuyabilirsiniz ve kitabın geri kalanı için bir şey kaybetmeden atlayabilirsiniz. Her kod listesi Lean 4 ve Mathlib ile kontrol edilmiştir.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımı ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her alıştırmanın bölümün sonunda bir çözümü ya da ipucu vardır.

## Nasıl okunur

İspatlar bu kitabın asıl içeriğidir. Birçoğu sonlu ötesi tümevarımla yapılan ispatlardır ve birçoğu bir nesneyi aşama aşama, her ordinal için bir aşamayla kurar. Her ispatı elinizde kalemle okuyun. Bir ispatı okumadan önce, birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Her tanımı küçük durumlarla deneyin. $0 = \emptyset$, $1 = \{0\}$, $2 = \{0, 1\}$ sonlu kümeleri ve ilk sonsuz ordinaller $\omega$, $\omega + 1$, $\omega \cdot 2$ ve $\omega^2$ kitabın fikirlerinin çoğunu gösterir. Onları ağaç ya da nokta sıraları olarak çizin ve her yeni teoremi ispatını okumadan önce bunlar üzerinde kontrol edin. Kitabın Go programları daha büyük durumları kontrol eder.

İki soruyu ayrı tutun: aksiyomların neyi ispatladığı ve gözünüzde canlandırdığınız kümeler için neyin doğru olduğu. Süreklilik hipotezi gibi bazı önermeler ZFC aksiyomlarından karara bağlanamaz. Kitap böyle bir önermenin nerede geçtiğini söyler ve F9 Zorlama bunun karara bağlanamayacağını ispatlar.

## Gösterim

Kümeler $a$, $b$, $x$, $y$, $A$ ve $B$ ile yazılır. Bütün kümelerin $\mathbf{V}$ sınıfı ve bütün ordinallerin $\mathbf{Ord}$ sınıfı gibi sınıflar kalın harfle yazılır. $\in$ ve $=$ işaretleri küme teorisi dilinin tek sembolleridir. $\subseteq$, $\emptyset$, $\{x, y\}$, $\bigcup x$ ve $\mathcal{P}(x)$ işaretleri kısaltmalardır ve Bölüm 1 bunları tanımlar.

Ordinaller $\alpha$, $\beta$, $\gamma$ ve $\delta$ ile gösterilir, limit ordinal için $\lambda$ kullanılır. En küçük sonsuz ordinal $\omega$'dır ve Bölüm 2 bunun F1'deki $\mathbb{N}$ kümesi olduğunu gösterir. Bir $\alpha$ ordinalinin ardılı $\alpha + 1 = \alpha \cup \{\alpha\}$'dır. Kardinaller $\kappa$, $\lambda$ ve $\mu$ ile gösterilir ve metin, $\lambda$'nın ne zaman bir limit ordinal değil bir kardinal olduğunu söyler. $\kappa$'nın ardıl kardinali $\kappa^+$'dır. $|A|$, $A$'nın kardinalidir ve F1'deki $A \preceq B$ ile $A \approx B$ işaretleri anlamlarını korur. Ordinal aritmetiği ve kardinal aritmetiği aynı işaretleri kullanır. Bölüm 6'dan itibaren, iki türü de içeren her formül hangi aritmetiği kullandığını söyler ve ordinal kuvvetler $\omega^\alpha$, kardinal kuvvetler $\kappa^\lambda$ ile yazılır.

$\operatorname{cf} \alpha$, $\alpha$'nın kofinalitesidir. Alefler $\aleph_\alpha$, sırayla dizilmiş sonsuz kardinallerdir ve $\omega_\alpha$, bir ordinal olarak görülen $\aleph_\alpha$'dır. Bet sayıları $\beth_\alpha$'dır ve $\mathfrak{c} = 2^{\aleph_0}$, $\mathbb{R}$'nin kardinalidir. $V_\alpha$ kümülatif hiyerarşinin bir aşamasıdır ve $\operatorname{rank}(x)$, $x$ kümesinin rankıdır. Mathlib bir tipin kardinali için `#α`, alefler, başlangıç ordinalleri, bet sayıları ve süreklilik için `ℵ_ o`, `ω_ o`, `ℶ_ o` ve `𝔠` yazar; Lean kısımları bunu söyler. “F1, Kısım 10.6” gibi bir atıf F1'in bir kısmını gösterir.

## Dört kesim

Kesim I, yani Bölüm 1 ve 2, aksiyomları verir. Naif küme teorisinin paradokslarından başlar ve ZFC aksiyomlarını, her birinin yaptığı kümelerle birlikte birer birer söyler. Sonra sıralı ikilileri, fonksiyonları ve doğal sayıları küme olarak kurar. Kesim II, yani Bölüm 3-5, ordinalleri inceler: iyi sıralamaları ve sıra tiplerini, sonlu ötesi tümevarımı ve özyinelemeyi, ayrıca Cantor normal biçimi ve Goodstein teoremiyle birlikte ordinal aritmetiğini. Kesim III, yani Bölüm 6-8, kardinalleri inceler: alefleri, $\kappa \cdot \kappa = \kappa$ eşitliğini, seçim aksiyomunu ve denk biçimlerini, kofinaliteyi ve König teoremini. Kesim IV, yani Bölüm 9-11, kardinallerin ötesine geçer. Filtreleri, kapalı sınırsız kümeleri ve durağan kümeleri, sonra bir kümenin rankıyla birlikte kümülatif hiyerarşiyi ve yansıma ilkesini, en sonunda da Lean ve Mathlib'in kümelerini inceler.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Bir dönemlik çekirdek yol: Bölüm 1-3, Kısım 4.1-4.4 ve 5.1-5.5, Bölüm 6 ve 7 ve Kısım 8.1-8.4.
- Dönüm noktasına, yani $\kappa \cdot \kappa = \kappa$ eşitliğine ve König teoremine giden yol. Kısım 1.1-1.6 ve 2.4-2.6 ve Bölüm 3. Sonra Kısım 4.1-4.4, 6.1-6.4, 7.1-7.4 ve 8.1-8.4.
- Seçim aksiyomu ve Zorn lemmasıyla analiz ve cebir yolu. Kısım 1.6, Kısım 3.1-3.4 ve 4.1-4.3, Bölüm 7 ve Kısım 9.1-9.3.
- F9 Zorlama'ya giden yol: Bölüm 1-4, Kısım 5.1-5.5, Bölüm 6-8, Kısım 9.1-9.7 ve Bölüm 10. F9'un Lean bölümü Kısım 11.5'i de kullanır.
- Lean yolu: F1, Bölüm 12'den sonra Kısım 1.8, 2.8, 3.8, 5.8, 6.8, 7.7 ve 8.7 ve Bölüm 11.
