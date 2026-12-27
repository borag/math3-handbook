---
title: Bu kitap nasıl kullanılır
source: content/F9-forcing/00-front/01-f9-how-to-use.md
source_hash: "ec3c95df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir doğrunun kaç noktası vardır? Cantor'un 1874'te ispatladığı gibi, bu noktalar doğal sayılardan daha çoktur. Cantor dört yıl sonra bir sonraki adımı önerdi: gerçek sayılardan oluşan her sonsuz küme ya sayılabilirdir ya da bütün doğru kadar büyüktür. Bu, süreklilik hipotezidir, kısaca CH. Kardinallerin diliyle $2^{\aleph_0} = \aleph_1$ olduğunu söyler.

ZFC tutarsız değilse, CH'nin ZFC aksiyomlarından bir ispatı yoktur, değillemesinin de bir ispatı yoktur. Bu teoremin iki yarısı bu kitabın kilometre taşıdır. 1938'de Gödel, kümeler evreninin içinde CH'nin doğru olduğu daha küçük bir evren, $\mathbf{L}$ evrenini kurdu. 1963'te Cohen, kümeler teorisinin bir modeline yeni gerçek sayılar eklemenin bir yolunu buldu. Bunlar o kadar çoktur ki daha büyük modelde CH yanlıştır. Onun yöntemine zorlama denir. O zamandan beri bu yöntem, yüzlerce başka soru için aksiyomların bu soruları yanıtlamadığını göstermiştir.

Yöntemin ilk adımı küçük bir tabloda görülebilir. İki soru alın: “0 kümede mi?” ve “1 kümede mi?” Bir koşul, bu soruların bazılarına verilen cevapların bir listesidir. 9 koşul vardır: boş liste, tek cevaplı 4 liste ve iki cevaplı 4 liste. İki cevaplı bir liste, $\{0, 1\}$ kümesinin 4 alt kümesinden birini belirtir ve bundan yeni bir şey çıkamaz. Şimdi her doğal sayı için böyle bir soru sorun ve bir koşul bunların sonlu tanesini yanıtlasın. Kümeler teorisinin sayılabilir bir modelini alın. Cevapları adım adım öyle seçebiliriz ki tamamlanan küme, modeldeki her doğal sayı kümesinden farklı olur. Tamamlanan küme yenidir. Cohen'in teoremi aynı anda böyle $\aleph_2$ küme ekler ve hiçbir kardinalin kaybolmadığını gösterir. @fig:f9-chapter-graph, kitabın on iki bölümünü dört kesim hâlinde ve birbirlerine nasıl bağlı olduklarını gösterir.

::: figure fig:f9-chapter-graph {fig=f9-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla, dört kesim için çizilen çerçevelerin içinde. Boyalı Bölüm 6 kilometre taşını içerir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Aynısı, oklardan oluşan bir yolun kendisine ulaştığı bölümler için de geçerlidir: bu yolların başladığı bölümleri kullanır. Yalnızca oklardan oluşan başka hiçbir yolun vermediği oklar çizilmiştir. Bir bölüm çoğu zaman önceki bir bölümün yalnızca birkaç kısmına ihtiyaç duyar ve aşağıdaki okuma yolları bunu hesaba katar.
:::

## Neden okumalı

Bir ispat, bir önermenin aksiyomlardan çıktığını gösterir. Bir önermenin çıkmadığını göstermek için bir modele ihtiyacımız vardır: aksiyomların sağlandığı ve önermenin sağlanmadığı bir yapıya. Grup aksiyomları için bu kolaydır, çünkü küçük bir tablo değişmeli olmayan bir grup olabilir. Kümeler teorisinin aksiyomları için ise zordur, çünkü bir model bütün matematiğin bir görüntüsünü içermek zorundadır. Bu kitap size böyle modeller kurmanın iki yolunu verir. Biri içeriye, formüllerin adlandırabildiği kümelere gider. Öbürü dışarıya, modelin sahip olmadığı bir kümeye gider.

Sonuçlar kümeler teorisinin çok ötesine uzanır. Suslin, sıralamanın özelliklerinden oluşan kısa bir listenin gerçek doğruyu belirleyip belirlemediğini sordu. Whitehead problemi, değişmeli grupların belli bir sınıfında yalnızca serbest grupların bulunup bulunmadığını sorar. Bir analizci, sıfır ölçülü $\aleph_1$ kümenin birleşiminin sıfır ölçülü olup olmadığını sorabilir. Bu soruların hiçbirinin ZFC'de bir cevabı yoktur ve bu kitabın aksiyomları ile modelleri bunun nedenini gösterir. Yöntem size ne zaman durabileceğinizi de söyler: bir önerme bir modelde sağlanıyor ve başka bir modelde sağlanmıyorsa, ZFC'den bir ispat yoktur ve arayış yeni bir aksiyom gerektirir.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- bir kavramın bir modelde ve bütün evrende aynı anlama gelip gelmediğine karar vermek ve bunu ispatlamak;
- $\mathbf{L}$'yi kurmak ve onun içinde seçim aksiyomunu ve genelleştirilmiş süreklilik hipotezini türetmek;
- verilen bir amaç için bir zorlama kısmi sıralı kümesi seçmek, adlarla ve zorlama bağıntısıyla hesap yapmak;
- CH'nin ZFC'den bağımsız olduğunu ispatlamak ve bir genişlemede $2^{\aleph_0}$'ın değerini bulmak;
- bir kısmi sıralı kümenin kardinalleri koruduğunu göstermek ya da bir kardinali nasıl çökerttiğini görmek;
- düzenli kardinallere Easton teoreminin izin verdiği kuvvetleri vermek;
- Martin aksiyomunu hiç zorlama kullanmadan uygulamak ve tutarlı olduğunu ispatlamak;
- ölçülebilir bir kardinalden evrenin bir ultrakuvvetini kurmak ve $\mathbf{V}$'nin $\mathbf{L}$ olmadığını ispatlamak;
- gerçek sayılar üzerine hangi önermeleri zorlamanın değiştiremeyeceğini söylemek ve açık oyunların belirlenmiş olduğunu, ölçülebilir bir kardinal varsa analitik oyunların da belirlenmiş olduğunu ispatlamak;
- bu teoremlerden hangilerini bir makinenin denetlediğini ve bunu hangi biçimde yaptığını söylemek.

## Bu kitap kimin için

Kitap, lisansüstü programın ilk yılında olan ve F2 Mantık ile F3 Kümeler Teorisi ciltlerini bitirmiş öğrenciler içindir. Evde çalışan yetişkinler de onu kullanabilir, çünkü her alıştırmanın bir çözümü ya da bir ipucu vardır. F16 Büyük Kardinaller ve İç Modeller, F17 Betimsel Kümeler Teorisi ve Borel Kombinatoriği ve G43 Küme Teorik Topoloji bu kitaptan başlar.

Önceki kitapların şu parçalarına ihtiyacınız vardır.

- F3'ten: Bölüm 3 ve 4'teki ordinaller ve özyineleme, Kısım 4.6'daki Mostowski çöküşü ile birlikte. Ayrıca Bölüm 6'daki kardinallere, Bölüm 7'deki seçim aksiyomuna ve Bölüm 8'deki kofinalite ile König teoremine ihtiyacınız vardır. Club kümeleri ve Fodor lemması Bölüm 9'da, $V_\alpha$ aşamaları ve yansıma ilkesi Bölüm 10'dadır. Bu kitabın 12 numaralı bölümü, F3'ün 11 numaralı bölümündeki Lean kümelerini kullanır.
- F2'den: Kısım 2.3-2.6'daki Boole cebirleri ve Bölüm 7'deki tamlık teoremi. Ayrıca Kısım 8.3-8.5'teki ultraçarpımlara, elemanter alt yapılara ve aşağı doğru Löwenheim-Skolem teoremine, Bölüm 11'deki eksiklik teoremlerine ihtiyacınız vardır.
- N3'ten: Bölüm 9'daki Baire kategori teoremi ve Kısım 13.1'deki sıfır ölçülü kümeler.
- G1'den: Kısım 11.3'teki Polonya uzayları.

Model teorisine, topos teorisine ya da ölçü teorisine ihtiyacınız yoktur. Kitap, bunlardan kullandıklarını ispatlar. Önce @sec:f9-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir. Böylece yanlış bir cevap, başlamadan önce ne okumanız gerektiğini size söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Sayılarla bir soru. Çoğu zaman elle kontrol edebileceğiniz küçük bir durumdur: örneğin $V_4$ aşamasının 16 kümesi, 9 koşullu bir kısmi sıralı küme ya da 5 hamlelik bir oyun. Bölüm, cevabı açıklar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bu kitabın ve önceki kitapların, bölümde kullanılan bölümleri.
4. Kısımlar. Genel bir kavram önce sonlu bir durumda görülür. Sonra tanımlar, tam ispatlarıyla teoremler ve başka örnekler gelir. Uzun bir ispat, sözle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla birlikte algoritmalar verir. Küçük kümeler üzerinde sınanan aksiyomlar, $\mathbf{L}$'nin ilk aşamaları, sonlu bir kısmi sıralı kümenin antizincirleri ve sonlu bir oyunun kazananı bunlara örnektir. Programlar, kitabın kaynağındaki `examples/F9` klasöründedir ve sayılarını denetleyen testleri vardır.
6. Lean. Lean, bir ispatın her adımını denetleyen bir bilgisayar programıdır. Kütüphanesi Mathlib'de ordinaller, kardinaller, club kümeleri, kümeler teorisinin aksiyomlarının bir modeli ve jenerik filtreler üzerine Rasiowa-Sikorski lemması vardır. İnşa edilebilir evren, zorlama ve ölçülebilir kardinaller yoktur, bu yüzden bu kitabın birçok teoremi orada hâlâ biçimsel bir ispat beklemektedir. Her bölümde Lean ile bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir. Bu kitabın 12 numaralı bölümü de başka sistemlerde nelerin denetlendiğini anlatır.
7. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular.
8. Notlar: fikirlerin tarihi, daha sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Tek yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmı birlikte gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bunların bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da bir ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları daha büyük kardinaller ya da başlı başına bir kitap gerektirir. Martin ve Steel'in projektif oyunlar üzerine teoremi ve Shelah'ın $2^{\aleph_\omega}$ için verdiği sınır bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Bu kitabın hiçbir ispatı bunları kullanmaz.

Kümeler teorisi hızlı ilerler ve bazı sonuçlar bu kitaptan daha yenidir. Yalnızca bir ön baskı ya da bir depo olarak var olan bir sonuca burada iddia denir. Metin, onun tarihini ve bir bağlantısını verir ve hiçbir hakemin onu denetlemediğini söyler. Bu kitabın hiçbir teoremi böyle bir iddia değildir ve hiçbir ispat böyle bir iddiayı kullanmaz.

## Nasıl okumalı

Her zaman nerede olduğunuzu sorun. “$x$ kümesi sayılabilirdir” gibi bir cümle bir yerde doğru, başka bir yerde yanlış olabilir. Bu kitapta üç yer vardır. Birincisi $\mathbf{V}$, yani bütün kümelerin evrenidir. İkincisi bir $M$ modelidir, çoğu zaman da sayılabilir bir modeldir. Üçüncüsü, $M$'nin kümelerini ve yeni kümeleri içeren $M[G]$ genişlemesidir. Metin her adımda bunların hangisinde çalıştığını söyler. Kendi notlarınızda da aynısını yapın ve bir model üzerine her iddianın yanına $M$ ya da $M[G]$ yazın.

İki alışkanlık daha yardımcı olur.

Birincisi, sıralamanın yönünü aklınızda tutun. Bu kitapta daha güçlü bir koşul daha küçük olandır. Yani $p \le q$, $p$'nin $q$'nun yanıtladığı bütün soruları, belki de daha fazlasını yanıtladığını söyler. Bazı kitaplar öbür yönü kullanır.

İkincisi, bir varsayımın neye mal olduğunu sorun. “$M$, ZFC'nin sayılabilir geçişken bir modeli olsun” bir konuşma biçimidir. Kısım 1.7 bunun neyin yerine geçtiğini söyler ve Kısım 5.8 onu yalnızca ZFC'nin tutarlılığını gerektiren bir ispata dönüştürür. Ölçülebilir bir kardinal ise farklı bir şeydir: ZFC böyle bir kardinalin var olduğunu ispatlamaz ve böyle bir kardinal kullanan her teorem bunu belirtir.

Birkaç nesne birçok bölümde yeniden karşınıza çıkar. Her yeni teoremi onların üzerinde deneyin.

- 16 kümesiyle $V_4$ aşaması ve $V_{\omega + \omega}$ aşaması.
- $\kappa$'dan az sayıda kümeden kurulan bütün kümelerin kümesi $H(\kappa)$.
- $\omega$'dan $\{0, 1\}$'e giden ve yeni bir gerçek sayı ekleyen sonlu kısmi fonksiyonlar, ve bunların $\omega_2 \times \omega$ kümesini $\omega$'nın yerine koyan akrabaları.
- $\omega_1$'den $\{0, 1\}$'e giden ve CH'yi doğru yapan sayılabilir kısmi fonksiyonlar.
- $\omega_1$'in club kümelerinin filtresi ve ölçülebilir bir kardinal üzerinde normal bir ultrafiltre.

## Gösterim

$\mathbf{V}$, $\mathbf{L}$ ve $\mathbf{Ord}$ sırasıyla bütün kümelerin, inşa edilebilir kümelerin ve ordinallerin sınıflarıdır. $V_\alpha$ ve $L_\alpha$ iki hiyerarşinin aşamalarıdır. $\varphi^M$, bütün niceleyicileri $M$'ye kısıtlanmış $\varphi$ formülüdür. $H(\kappa)$, geçişken kapanışının $\kappa$'dan az elemanı olan kümelerin kümesidir. Sonsuz kardinaller $\kappa$, $\lambda$, $\mu$ ve $\theta$ ile gösterilir ve $\mathfrak{c}$, $2^{\aleph_0}$'dır. Bu harfler F3'teki harflerdir.

$\mathbb{P}$ ve $\mathbb{Q}$ zorlama kısmi sıralı kümeleridir; koşulları $p$, $q$ ve $r$, en büyük koşulları $1$'dir. $p \perp q$ işareti, $p$ ile $q$'nun bağdaşmayan koşullar olduğunu söyler. $\operatorname{Fn}(I, J)$, $I$'dan $J$'ye giden sonlu kısmi fonksiyonların kümesidir ve $\operatorname{Fn}(I, J, \kappa)$, $\kappa$'dan az elemanı olanların kümesidir. $G$ ve $H$ harfleri jenerik filtrelerdir. $\tau$ ve $\sigma$ adlardır, $\tau_G$ ise $\tau$'nun değeridir ve $\check{x}$, $x$'in kanonik adıdır. $M[G]$ jenerik genişlemedir ve $p \Vdash \varphi$, $p$'nin $\varphi$'yi zorladığını söyler. $\lVert \varphi \rVert$, $\varphi$'nin Boole değeridir.

$\operatorname{Ult}(\mathbf{V}, U)$, evrenin bir $U$ ultrafiltresine göre ultrakuvvetidir ve $j$, kritik noktası $\operatorname{crit}(j)$ olan bir elemanter gömmedir. $\mathcal{N}$ ve $\mathcal{C}$, $\omega^\omega$ ve $2^\omega$ uzaylarıdır. Bölüm 11'de $G(A)$, kazanç kümesi $A$ olan oyundur.

Bir gerçek sayı, $\omega^\omega$'nın, $2^\omega$'nın ya da $\mathcal{P}(\omega)$'nın bir elemanıdır ve metin hangisi olduğunu söyler. Bir teoremin teorisi ZFC değilse, teorem bu teorinin adını verir. “F3, Kısım 8.2” gibi bir gönderme, F3'ün bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1-3, evrenin içine bakar. Bölüm 1, hangi cümlelerin bir modelde anlamlarını koruduğunu sorar. Bölüm 2, $\mathbf{L}$'yi formüllerin adlandırabildiği kümelerden kurar. Bölüm 3, seçim aksiyomunun ve genelleştirilmiş süreklilik hipotezinin $\mathbf{L}$'de sağlandığını ispatlar ve orada bir Suslin doğrusu bulur.

Kesim II, Bölüm 4-6, daha büyük modeller kurar. Bölüm 4'te kısmi sıralı kümeler, yoğun kümeler ve jenerik filtreler vardır. Bölüm 5 adları tanımlar ve zorlama teoremini ispatlar: genişlemede doğru olan her şey bir koşul tarafından zorlanır. Bölüm 6, Cohen'in teoremini ispatlar ve aksiyomların seçim aksiyomu olmayan bir modelini verir.

Kesim III, Bölüm 7-9, genişlemeyi denetim altına alır. Bölüm 7, hangi kardinallerin ayakta kaldığını bulur. Bölüm 8, düzenli $\kappa$ kardinalleri için $2^\kappa$'nın ne olabileceğini söyleyen Easton teoremini ispatlar. Bölüm 9, zorlamayı $\omega_2$ kez yineler ve Martin aksiyomunun bir modelini elde eder.

Kesim IV, Bölüm 10-12, ZFC'nin ötesinde ve altında ne olduğuna bakar. Bölüm 10'da ölçülebilir kardinaller ve böyle bir kardinal varsa $\mathbf{V} = \mathbf{L}$ eşitliğinin sağlanmadığını söyleyen Scott teoremi vardır. Bölüm 11, tanımlayabildiğimiz gerçek sayı kümelerini ve sonsuz uzunluktaki oyunları inceler. Bölüm 12, bilgisayarların CH'nin bağımsızlığını nasıl denetlediğini anlatır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının kullandığı her kısmı içerir ve @fig:f9-chapter-graph için yazılan program bunu kısım kısım denetler.

- Kilometre taşına giden en kısa yol: Kısım 1.1-1.5, 1.7, 2.1-2.6 ve 3.1-3.5. Sonra Kısım 4.1-4.4, 4.6, 4.7, 5.1-5.6, 5.8 ve 6.1-6.4 gelir.
- $\mathbf{L}$ olmadan zorlama: Kısım 1.1-1.5, 1.7, 4.1-4.4, 4.6, 4.7 ve 5.1-5.8. Sonra Kısım 6.1-6.3 ve 6.6 gelir. Kısım 6.4'ün $\mathbf{L}$'yi gerektirmeyen ilk teoremini de okuyun.
- F16 Büyük Kardinaller ve İç Modeller cildine giden yol: Bölüm 1-3 ve Kısım 4.1-4.4, 4.6, 4.7 ve 5.1-5.8. Sonra Kısım 6.1-6.4, 6.6 ve 10.1-10.8 gelir.
- F17 Betimsel Kümeler Teorisi ve Borel Kombinatoriği cildine giden yol: Kısım 1.1-1.5, 1.7, 1.8, 2.1-2.6 ve 3.1-3.7. Sonra Kısım 4.1-4.4, 4.6, 4.7, 5.1-5.8, 6.1-6.6, 7.1-7.6 ve 7.8 gelir. En son Kısım 9.1-9.8 ve 10.1-10.3 ile Bölüm 11 gelir.
- G43 Küme Teorik Topoloji cildine giden yol: F17'ye giden yol, Bölüm 10 ve 11 olmadan ve Kısım 9.9 ile birlikte.
- Makineler: kilometre taşına giden en kısa yol ve Bölüm 12.
- Bir yarıyıllık ders: Kısım 1.1-1.7, 2.1-2.6 ve 3.1-3.5. Sonra Kısım 4.1-4.8, 5.1-5.8 ve 6.1-6.8 gelir. Ders, kilometre taşı ve seçim aksiyomu olmayan bir modelle biter.
