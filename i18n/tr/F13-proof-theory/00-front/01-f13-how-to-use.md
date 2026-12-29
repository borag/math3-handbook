---
title: "Bu kitap nasıl kullanılır"
source: content/F13-proof-theory/00-front/01-f13-how-to-use.md
source_hash: "a9efb2d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

4 sayısını $2^2$ olarak yazın. Her 2'yi 3'e çevirin ve 1 çıkarın. Sonuç $3^3 - 1 = 26$'dır. 3 tabanında bu, $2 \cdot 3^2 + 2 \cdot 3 + 2$'dir. Şimdi her 3'ü 4'e çevirin ve 1 çıkarın; bu, 41 verir. Sonraki sayılar 60, 83, 109, 139, 173 ve 211'dir ve dizi sonsuza kadar büyüyecek gibi görünür. Büyümez. Taban $3 \cdot 2^{402653211} - 1$ olduğunda 0 ile biter; bu tabanın 121 210 695 basamağı vardır. Aynı oyun, başlangıçtaki her sayı için biter. Bu, Goodstein teoremidir ve F3 onu ispatlar.

F3'teki ispat sonsuz ordinaller kullanır, ama teorem yalnızca doğal sayılardan söz eder. Doğal sayıların olağan aksiyomlarından, yani Peano aritmetiğinin aksiyomlarından bir ispat var mıdır? Kirby ve Paris 1982'de böyle bir ispat olmadığını gösterdi. Bu teorem tuhaftır. Peano aritmetiğinde sonsuz sayıda ispat vardır ve kimse hepsine bakamaz. Hiçbirinin Goodstein teoremiyle bitmediği nasıl bilinebilir?

Yol, bir ispatı ölçülebilen bir nesne olarak ele almaktır. Biçimsel bir ispat bir ağaçtır. İçinde dolambaçlar, yani genel bir ifadeyi yalnızca tek bir durumunu kullanmak için ispatladığı yerler bulunabilir. Gentzen 1930'larda dolambaçların nasıl çıkarılacağını buldu. Ağaç çok büyür, aritmetikte sonsuz olur, ama yüksekliği sabit bir sınırın, $\varepsilon_0$ ordinalinin altında bir ordinaldir. Dolambaçsız bir ağaç hiçbir şeyi gizlemez. Peano aritmetiği bir fonksiyonun programının her zaman durduğunu ispatlıyorsa, o fonksiyonun ne kadar hızlı büyüyebileceği böyle bir ağaçtan okunabilir. Goodstein dizileri, bütün bu fonksiyonların izin verdiğinden daha uzun sürer. @fig:f13-chapter-graph, kitabın on iki bölümünü dört kesim içinde ve birbirlerine nasıl bağlı olduklarını gösterir.

::: figure fig:f13-chapter-graph {fig=f13-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla, dört kesim için çizilen çerçevelerin içinde. Boyalı Bölüm 4 ve 5 kilometre taşını içerir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine oklardan oluşan bir yolla ulaşılan her bölümü de kullanır. Yalnızca, oklardan oluşan başka hiçbir yolun vermediği oklar çizilmiştir. Bir bölüm çoğu zaman önceki bir bölümün yalnızca birkaç kısmına ihtiyaç duyar ve aşağıdaki okuma yolları bunu hesaba katar.
:::

## Neden okumalı

Gödel 1931'de, yeterince aritmetik içeren ve aksiyomlarının hesaplanabilir bir listesi olan tutarlı bir teorinin kendi tutarlılığını ispatlayamadığını gösterdi. Mantık kitapları çoğu zaman orada durur. Bu kitap ondan sonra ne geldiğini sorar. Peano aritmetiği tutarlı olduğunu ispatlayamıyorsa tam olarak nesi eksiktir? Gentzen'in cevabı tek bir ilkedir: $\varepsilon_0$ ordinali boyunca tümevarım. Peano aritmetiği bu tümevarımı daha küçük her ordinale kadar ispatlar, $\varepsilon_0$'ın kendisine kadar ise ispatlamaz. Sonlu araçların zayıf bir teorisi, ona yalnızca bu tümevarım eklenince, Peano aritmetiğinin tutarlı olduğunu ispatlar. Bu teorem, Peano aritmetiğinin tam olduğunu ispatladığı fonksiyonların listesiyle birlikte, kitabın kilometre taşıdır.

Aynı yöntem farklı görünen soruları da cevaplar. Bir sayının var olduğunun ispatı, o sayıyı bulan bir program içerir mi? Bir teorem ne kadar tümevarım gerektirir? Her programın polinom zamanda çalışması gerekirse aritmetikten geriye ne kalır? Analizde bir ilk dersin teoremlerinin arkasında, sayı kümeleri üzerine hangi aksiyomlar vardır? Her durumda bir teorinin ispatlarını alır, onlara basit bir biçim verir ve cevabı bu biçimden okuruz.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- Gödel'den sonra Hilbert programından geriye ne kaldığını söylemek ve sonlucu bir ispatı başka bir ispattan ayırt etmek;
- birinci mertebeden mantıkta bir türetimin kesmelerini kaldırmak ve sonucun ne kadar büyük olabileceğini söylemek;
- bir şeyin var olduğunun ispatından, Herbrand teoremiyle, tanıklar okumak;
- $\varepsilon_0$'ın altındaki ordinallerin kodlarıyla hesap yapmak ve bir ordinalden denetimli adımlarla aşağı inmek;
- Gentzen teoremini iki yönde de ispatlamak ve tutarlılık ispatının hangi tümevarımı kullandığını söylemek;
- büyümesi bilinen hesaplanabilir bir fonksiyon için, Peano aritmetiğinin onun tam olduğunu ispatlayıp ispatlayamadığına karar vermek;
- Goodstein teoreminin, hidra oyununun ve Paris-Harrington ilkesinin doğru olduğunu ve Peano aritmetiğinde ispatlarının bulunmadığını ispatlamak;
- aritmetikteki bir ispatı, gerçeklenebilirlikle ve Gödel'in Dialectica yorumuyla, bir programa dönüştürmek;
- bir ispatın ne kadar tümevarım gerektirdiğini ve bütün sınırların polinom olması gerekirse neyin değiştiğini söylemek;
- analizin bir teoremini ikinci mertebeden aritmetiğin beş sistemi arasında yerine koymak ve $\Gamma_0$ ile $\psi(\varepsilon_{\Omega + 1})$ ordinallerinin neyi ölçtüğünü açıklamak.

## Bu kitap kimin için

Kitap, yüksek lisansın ilk yılında olan ve F3 Kümeler Teorisi, F5 Hesaplanabilirlik ve F7 Tip Teorisi kitaplarını bitirmiş öğrenciler içindir. Evde kendi kendine çalışan yetişkinler de onu kullanabilir, çünkü her alıştırmanın bir çözümü ya da bir ipucu vardır. Planlanan üç cilt ondan başlar: planlanan F20 Tersine Matematik cildi, planlanan F22 İspat Madenciliği cildi ve planlanan D24 Devre ve İspat Karmaşıklığı cildi.

Önceki kitapların şu parçalarına ihtiyacınız vardır.

- F2'den: Kısım 4.6'daki König lemması, Kısım 5.8'deki prenex formüller, Bölüm 3 ve 6'daki doğal çıkarım, Bölüm 7 ve 8'deki tamlık ve kompaktlık teoremleri. Kısım 9.6'da bir yapının başka bir yapıda yorumları vardır. Peano aritmetiği Bölüm 10'da, Gödel sayıları ve iki eksiklik teoremi Bölüm 11'dedir. F5 ve F7 de F2'yi gerektirir, dolayısıyla onu büyük olasılıkla okudunuz.
- F3'ten: Bölüm 3'teki iyi sıralamalar, Bölüm 4'teki sonlu ötesi tümevarım ve özyineleme. Ayrıca, Kısım 5.6'daki $\varepsilon_0$ ordinali ve Kısım 5.7'deki Goodstein teoremiyle birlikte, ordinal aritmetiği üzerine Bölüm 5'in tamamına ihtiyacınız vardır. Bu kitabın Bölüm 12'si ayrıca F3'ün Kısım 6.2'sindeki ilk sayılamaz ordinali kullanır.
- F5'ten: Bölüm 3'teki ilkel özyinelemeli fonksiyonlar ve Kısım 4.4'teki Kleene normal biçimi. Bölüm 6 ve 8'deki durma problemine ve hesaplanabilir sayılabilir kümelere, Löb teoremiyle birlikte eksiklik üzerine Bölüm 9'a da ihtiyacınız vardır. Bu kitabın Bölüm 5'i ayrıca F5'in Kısım 1.2'sindeki yazmaç programlarını kullanır. Bölüm 8 ve 10, F5'in Bölüm 10'undaki aritmetiksel hiyerarşiyi kullanır. Bölüm 9, Kısım 14.1-14.3'teki zamanı ve NP sınıfını kullanır. Ayrıca Kısım 2.4 ve 2.5'teki çok şeritli makineleri ve iki sayı olarak bir şeridi kullanır.
- F7'den: Bölüm 2'yi hazırlayan Bölüm 4'teki, önermeler mantığı için sekuent hesabı ve kesme elemesi. Bölüm 7 ayrıca Kısım 3.1'deki inşa olarak ispatları, Kısım 3.7'deki negatif çeviriyi ve Kısım 8.1'deki T sistemini kullanır.

Zorlamaya, ölçü teorisine ya da fonksiyonel analize ihtiyacınız yoktur. Bölüm 10 gerçek sayıları ve aralıkları bir ilk dersteki gibi kullanır ve kullandıklarını yeniden tanımlar. Kitap tamlık teoreminin ya da eksiklik teoremlerinin ispatlarını yinelemez. Ne söylediklerini hatırlatır ve onları içeren kısmın adını verir. Önce @sec:f13-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap o beceriyi öğreten kısmın adını verir, böylece yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Elle deneyebileceğiniz bir soru. Bu, $2 + 2 = 4$'ün sekiz kuraldan bir ispatı, kutularla oynanan bir oyun ya da birkaç başlı bir hidra olabilir. Bölüm cevabı açıklar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bu kitabın ve önceki kitapların, bölümde kullanılan bölümleri.
4. Kısımlar. Genel bir kavram önce küçük bir türetim ya da küçük bir ordinal üzerinde görülür. Sonra tanımlar, tam ispatlarıyla teoremler ve daha çok örnek gelir. Uzun bir ispat, sözle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Bu kitabın birçok ispatı bir programdır: Bir türetim alır ve başka bir türetim verir. Her bölümde ana kuruluşları için Go dilinde programlar vardır. Programlar kitabın kaynağındaki `examples/F13` klasöründedir ve metindeki sayıları kontrol eden testleri vardır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de ordinaller üzerinde Veblen fonksiyonları, iyi ön sıralamalar ve ilkel özyinelemeli fonksiyonlar vardır. Sekuent hesabı ve aritmetikteki ispatların bir teorisi yoktur, dolayısıyla bu kitabın birçok teoremi orada hâlâ biçimsel bir ispat bekliyor. Her bölümde bir Lean alıştırması vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular.
8. Notlar: fikirlerin tarihi, daha sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Tek yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmı birlikte gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bunların bazılarında ipucu vardır. Dört yıldız (★★★★), sizi adım adım bir teoreme götüren daha uzun problemlerdir. Her alıştırmanın, bölümünün sonunda bir çözümü ya da bir ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları kendi başına bir kitap gerektirir. Kısım 6.8'deki Kruskal teoreminin sonlu biçimi, Kısım 10.8'deki beş sistemin son ikisi ve Kısım 12.5'teki üst sınır bunlara örnektir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler; bu kitabın hiçbir ispatı onları kullanmaz.

En yeni sonuçların bazıları hakem denetiminden geçmemiştir. Yalnızca bir ön baskı olarak var olan bir sonuca burada iddia denir. Metin onun tarihini ve bir bağlantısını verir ve hiçbir hakemin onu denetlemediğini söyler. Bu kitabın hiçbir teoremi böyle bir iddia değildir ve hiçbir ispat böyle bir iddia kullanmaz.

## Nasıl okumalı

Bir kalem alın ve türetimleri ağaç olarak çizin. Bir türetimi değiştiren bir lemmayı beş düğümlü bir ağaç üzerinde izlemek kolay, formül olarak izlemek zordur. `examples/F13` programları aynısını daha büyük ağaçlarla yapmanızı sağlar.

İki alışkanlık yardımcı olur.

Birincisi, bir ifadenin hangi teoride ispatlandığını sorun. “Her Goodstein dizisinin bittiği doğrudur” ile “Peano aritmetiği her Goodstein dizisinin bittiğini ispatlar” iki ayrı cümledir. Birincisi bir teoremdir, ikincisi yanlıştır. Bu kitap hiçbir zaman birini öbürünün yerine kullanmaz; notlarınız da kullanmamalıdır.

İkincisi, her türetimin yanına iki sayı yazın. Birincisi yüksekliğidir. İkincisi, dolambaçlarının ne kadar karmaşık olduğunu söyleyen kesme rankıdır. Kesme elemesinin her adımı ikinci sayıyı küçültür, birinciyi büyütür. Ne kadar büyüttüğünü biliyorsanız teoremin çoğunu biliyorsunuzdur.

Birkaç nesne birçok bölümde yeniden karşınıza çıkar. Her yeni teoremi onların üzerinde deneyin.

- Tek bir formül için tümevarım aksiyomu; türetimi, her sayı için bir dişi olan bir taraktır.
- $\varepsilon_0$ ordinali, altındaki $\omega$, $\omega^{\omega}$, $\omega^{\omega^{\omega}}$ kuleleriyle.
- Hesaplanabilir olan ve her ilkel özyinelemeli fonksiyondan daha hızlı büyüyen Ackermann fonksiyonu.
- Peano aritmetiğinde hiçbir sayının $0 = 1$'in bir ispatını kodlamadığını söyleyen $\mathrm{Con}_{\mathsf{PA}}$ cümlesi.
- 4'ten başlayan Goodstein dizisi.

## Gösterim

$A$, $B$ ve $C$ harfleri formüllerdir, $\Gamma$ ve $\Delta$ ise formüllerin sonlu kümeleridir. 0 indisli $\Gamma_0$ işareti, Bölüm 11'den başlayarak her zaman bir ordinaldir. $T$ teorisi $A$'yı ispatlıyorsa $T \vdash A$ yazarız. $\vdash^{\alpha}_{\rho} \Gamma$'da üstteki $\alpha$ sayısı bir türetimin yüksekliğini sınırlar ve içindeki her kesmenin rankı alttaki $\rho$ sayısının altındadır.

$\mathsf{PA}$ Peano aritmetiği, $\mathsf{Q}$ Robinson'ın küçük teorisi, $\mathsf{PRA}$ ilkel özyinelemeli aritmetik, $\mathsf{HA}$ ise sezgici mantıkla aritmetiktir. $\mathsf{I}\Sigma_n$'de yalnızca $\Sigma_n$ sınıfının formülleri için tümevarım vardır. $\mathrm{Con}_T$ cümlesi $T$'nin tutarlı olduğunu söyler.

Ordinaller $\alpha$, $\beta$, $\gamma$, limitler $\lambda$ ile gösterilir. $\lambda$'dan aşağı $n$'inci adım $\lambda[n]$'dir. Hızlı büyüyen fonksiyonlar $F_{\alpha}$'lardır. Bunlar $n + 1$ kez yineler; öyle ki $F_{\alpha + 1}(n)$, $F_{\alpha}$'nın $n$ üzerinde $n + 1$ kez kullanılmasının sonucudur. Bazı kitaplar ve Mathlib $n$ kez yineler ve onların sayıları farklıdır. Karşılaştırırken dikkatli olun.

Latin harfli bir indisle $\varphi_e$, F5'teki gibi, $e$ programının hesapladığı fonksiyondur. Yunan harfli bir indisle $\varphi_{\alpha}$ ise ordinaller üzerinde bir Veblen fonksiyonudur ve yalnızca Bölüm 11 ve 12'de geçer. “F3, Kısım 5.6” gibi bir gönderme F3'ün bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1 ve 2, bir ispatı bir nesneye dönüştürür. Bölüm 1'de Hilbert programı, sonlu araçlar için bir teori ve Gödel'in ikinci teoreminin onlar hakkında söyledikleri vardır. Bölüm 2, birinci mertebeden mantıkta türetimlerden kesmeleri kaldırır ve bir ispatın gizlediği tanıkları bulur.

Kesim II, Bölüm 3-6, Peano aritmetiği ve $\varepsilon_0$ üzerinedir. Bölüm 3, zayıf bir teorinin ele alabildiği ordinal kodlarını kurar. Bölüm 4'te iki yönüyle Gentzen teoremi vardır. Bölüm 5, Peano aritmetiğinin tam olduğunu ispatladığı bütün fonksiyonları bulur. Bölüm 6, sonlu şeyler hakkındaki bazı doğru ifadelerin orada ispatı olmadığını göstermek için onları kullanır.

Kesim III, Bölüm 7-9, ispatlardan programlar okur ve teorileri zayıflatır. Bölüm 7'de gerçeklenebilirlik ve Gödel'in yorumu vardır. Bölüm 8, bir ispatın ne kadar tümevarım kullandığını ölçer. Bölüm 9 polinom zamana kadar iner.

Kesim IV, Bölüm 10-12, yukarı çıkar. Bölüm 10 sayı kümelerini, onlar için beş aksiyom sistemiyle birlikte ekler. Bölüm 11, $\Gamma_0$ ordinaline gider ve sonlu ağaçlar üzerine Kruskal teoremini ispatlar. Bölüm 12, tanımladığı kümeyi kullanan bir tanıma ve Bachmann-Howard ordinaline bakar. Son adımı yalnızca ana çizgileriyle anlatılır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının ana sonuçlarının kullandığı her kısmı içerir ve @fig:f13-chapter-graph için yazılan program bunu kısım kısım kontrol eder. Bazı örnekler, açıklamalar ve yan sonuçlar yolun dışındaki bir kısmı gösterir. Bunları atlayabilirsiniz.

- Kilometre taşına giden en kısa yol: Kısım 1.1-1.5, 2.1-2.3, 3.1-3.6, 4.1-4.8 ve 5.1-5.7.
- Peano aritmetiğinin ispatlayamadığı doğru ifadeler: Kısım 1.1-1.5, 2.1-2.3, 3.1-3.6, 4.1-4.5, 4.7 ve 4.8. Sonra Kısım 5.1-5.7 ve 6.1-6.7 gelir.
- İspatlardan programlar: Kısım 1.1-1.6, 2.1-2.5, 3.1-3.6, 4.1-4.5, 4.7, 4.8 ve 5.1-5.7. Sonra Bölüm 7 ile Kısım 8.1-8.5 ve 9.1-9.7 gelir.
- Daha büyük ordinaller: Kısım 1.1-1.5 ve 2.1-2.3, Bölüm 3, Kısım 4.1-4.7, 5.1, 5.2 ve 8.1-8.5. Sonra Kısım 10.1-10.8, 11.1-11.8 ve 12.1-12.8 gelir.
- Planlanan F20 Tersine Matematik cildine giden yol: Kısım 1.1-1.5, 2.1-2.3, 3.1-3.6 ve 3.8. Onlardan sonra Kısım 4.1-4.7, 5.1, 5.2 ve 8.1-8.5'i okuyun. Sonra Bölüm 10 ve Kısım 11.1-11.8 gelir.
- Planlanan F22 İspat Madenciliği cildine giden yol: Kısım 1.1-1.6, 2.1-2.5 ve 3.1-3.6. Onlardan sonra Kısım 4.1-4.5, 4.7, 4.8 ve 5.1-5.7'yi okuyun. Sonra Bölüm 7 ve Kısım 8.1-8.5 gelir.
- Planlanan D24 Devre ve İspat Karmaşıklığı cildine giden yol: Kısım 1.1-1.5, 2.1-2.4, 2.8, 5.1, 5.2 ve 8.1-8.5. Sonra Bölüm 9 gelir.
- Bir dönemlik bir ders: kilometre taşına giden en kısa yol. Ona Kısım 2.4 ve 6.1-6.3'ü ekleyin.
