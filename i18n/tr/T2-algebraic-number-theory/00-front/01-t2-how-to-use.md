---
title: "Bu kitap nasıl kullanılır"
source: content/T2-algebraic-number-theory/00-front/01-t2-how-to-use.md
source_hash: "6eaeea20"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}[\sqrt{-5}]$ halkasında 6 sayısı iki yolla çarpanlarına ayrılır: $2 \cdot 3$ ve $(1 + \sqrt{-5})(1 - \sqrt{-5})$. Dört çarpanın hiçbiri daha fazla parçalanamaz, dolayısıyla tek türlü çarpanlama burada geçersizdir. Şimdi ilk bakışta bu halkayla hiçbir ilgisi olmayan bir toplama bakın.

$$1 + \frac13 + \frac17 + \frac19 - \frac1{11} - \frac1{13} - \frac1{17} - \frac1{19} + \frac1{21} + \dots$$

Paydalar, 10 ile aralarında asal olan sayılardır. $1/n$'nin işareti $n$'nin 20 modülündeki sınıfına bağlıdır ve 1, 3, 7 ve 9 sınıflarında artıdır. İlk sekiz terim 1.308 verir, $n < 20\,000$ olan terimler ise 1.4049 verir. Kesin değer $h\pi/\sqrt{20}$'dir ve $\pi/\sqrt{20} = 0.70248...$, dolayısıyla $h = 2$ olur.

$h$ tam sayısı $\mathbb{Q}(\sqrt{-5})$ cisminin sınıf sayısıdır. Cismin tam sayılar halkasında tek türlü çarpanlama geçerliyse 1'dir, değilse bunun ne kadar bozulduğunu ölçer. Demek ki bir kesirler toplamı, sayıların $\mathbb{Z}[\sqrt{-5}]$ içinde nasıl çarpanlarına ayrıldığını bilir. Dirichlet 1839'da kuadratik cisimler için böyle formülleri ispatladı, Dedekind ise her sayı cismi için geçerli olan formülü buldu. Bu kitap o formülün nesnelerini birbiri ardına kurar ve formülü Bölüm 10'da ispatlar. @fig:t2-chapter-graph, kitabın on bir bölümünü dört kesim içinde ve bunların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:t2-chapter-graph {fig=t2-front-chapter-graph width=0.95}
Bu kitabın on bir bölümü, kısa başlıklarıyla, dört kesimin çerçeveleri içinde. Boyalı olan Bölüm 1-7 ve 10, dönüm noktasının ispatını içerir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, oklardan oluşan bir yolla kendisine ulaşılan bölümleri de kullanabilir. Bir bölüm çoğu zaman, kullandığı bir bölümün yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Yalnızca, oklardan oluşan başka hiçbir yolun vermediği oklar çizilmiştir.
:::

## Neden okumalı

Tam sayılar hakkındaki birçok soru daha büyük bir halkada kolaylaşır. $x^2 + 5 = y^3$ denklemini tam sayılarda çözmek için sol tarafı $(x + \sqrt{-5})(x - \sqrt{-5})$ olarak yazın. $x^p + y^p = z^p$ denklemini incelemek için mertebesi $p$ olan bir $\zeta$ birim kökü kullanın ve sol tarafı $p$ doğrusal çarpana ayırın. 1847'de bu, Fermat'nın son teoreminin bir ispatı gibi görünüyordu. İspat, daha büyük halkada tek türlü çarpanlamayı kullanıyordu ve bu geçersiz olabilir.

Kummer ve Dedekind yöntemi onardı. Büyük halkanın sıfırdan farklı her ideali, tek bir biçimde asal ideallerin çarpımıdır. İdealler sınıflara ayrılır ve sınıf sayısı onların esas ideal olmaktan ne kadar uzak olduğunu söyler. Bu kitap sınıf sayısının sonlu olduğunu ispatlar ve birimlerin, yani tersi de halkada olan elemanların yapısını bulur. Her iki ispat da halkaya uzaydaki bir kafes olarak bakar ve dışbükey bir cisimde bir kafes noktası bulur.

Kitabın dönüm noktası analitik sınıf sayısı formülüdür. Bir $K$ sayı cisminin bir $\zeta_K(s)$ zeta fonksiyonu vardır; bu, cismin tam sayılar halkasının idealleri üzerinden bir toplamdır. $s = 1$'de bir kutbu vardır ve oradaki rezidü şudur:

$$\frac{2^{r_1} (2\pi)^{r_2} h R}{w \sqrt{\lvert d \rvert}}.$$

Burada $h$ sınıf sayısıdır, $R$ birimlerin büyüklüğünü ölçer, $w$, $K$'deki birim kökleri sayar, $d$ ise diskriminanttır. $r_1$ sayısı $K$'yi gerçek sayıların içine koymanın yollarını sayar, $r_2$ ise onu karmaşık sayıların içine koymanın öteki yollarının çiftlerini sayar.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- cebirsel bir sayının tam sayı olup olmadığına karar vermek ve derecesi küçük bir cismin bir tam tabanını ve diskriminantını bulmak;
- bir idealin normunu hesaplamak ve $x^2 + 5 = y^3$ gibi denklemleri çözmek için idealleri kullanmak;
- bir asal sayının bir sayı cisminde nasıl çarpanlarına ayrıldığını, $p$ modülündeki bir polinomdan ya da bir Frobenius elemanından bulmak;
- ideallerin küçük elemanlarını bulmak için kafesleri ve Minkowski teoremini kullanmak;
- diskriminantı küçük bir cismin sınıf grubunu, ispatıyla birlikte hesaplamak;
- birimler grubunun rankını, küçük durumlarda temel birimleri ve regülatörü bulmak;
- kuadratik formlar ile kuadratik cisimlerin idealleri arasında geçiş yapmak ve hangi asalların $x^2 + 5y^2$ olduğuna bir denklikle karar vermek;
- her düzenli asal için Fermat'nın son teoreminin birinci durumunu ispatlamak;
- sınıf sayısı formülünü ispatlamak ve onu bir sınıf sayısını hesaplamak için kullanmak;
- $p$-adik sayılarla hesap yapmak, Hensel lemmasını kullanmak ve $\mathbb{Q}$ üzerindeki bir denklemi bütün tamlamalarda test etmek.

## Bu kitap kimler için

Kitap, T1 Temel Sayı Teorisi'ni, A7 Değişmeli Cebir'i ve N5 Karmaşık Analiz'i bitirmiş, üniversitenin dördüncü yılındaki öğrenciler içindir. Kendi başına, arkadaşlarıyla ya da bir çalışma grubunda öğrenen yetişkinler için de yazılmıştır. Daha sonraki iki kitap ondan başlar: T5 Yerel Cisimler ve T8 Diofant Yaklaşımı.

Ölçü teorisine, metrik uzayların ötesinde topolojiye, eliptik eğrilere ya da sonlu grupların karakterleri teorisine ihtiyacınız yoktur. Önceki kitapların şu parçalarına ihtiyacınız vardır.

- A7'den: onun bu kitaba giden yolu, yani Bölüm 1-5 ve 10. Bunlar asal spektrumu, yerelleştirmeyi, Noether halkalarını, tam genişlemeleri ve Dedekind bölgelerini verir. Bu kitabın Bölüm 1 ve 2'si yalnızca A7'nin Bölüm 5'ini kullanır. A7'nin Bölüm 10'u Bölüm 3'ten itibaren gerekir.
- A5'ten: derece, norm ve iz için Bölüm 1, ayrılabilir genişlemeler ve ilkel eleman teoremi için Bölüm 4. Parçalanma cisimleri için Bölüm 2, sonlu cisimler, Galois grupları ve siklotomik cisimler için Bölüm 5-7 de gerekir. Kısım 8.4 Hilbert 90 teoremini verir. Kısım 10.1, 10.4 ve 10.5 diskriminantı, bir asal modülünde indirgemeyi ve Chebotarev teoreminin ifadesini verir.
- A4'ten: Bölüm 1-9. Bunlar idealleri ve bölüm halkalarını, kuadratik halkaları, tek türlü çarpanlamayı, indirgenemez polinomları ve uyumlu tabanlarla birlikte Smith normal biçimini verir.
- T1'den: onun bu kitaba giden yolu, yani Bölüm 1-4 ve 6-9. Bunlar denklikleri, karesel karşılıklılığı, kare toplamlarını, sürekli kesirleri, Pell denklemini ve ilk Diofant denklemlerini verir.
- N5'ten: Riemann zeta fonksiyonu için Kısım 12.6, ondan önce de kuvvet serileri, holomorf fonksiyonlar ve rezidüler.
- A3'ten: Bölüm 10 için, Bölüm 8'deki sonlu değişmeli grupların yapısı.
- A6'dan: Kısım 3.6 için, Steinitz teoreminin ifadesinin bulunduğu Kısım 3.4.
- N2 ve N3'ten: Bölüm 5 ve 10 için integral olarak hacimler, Bölüm 11 için ise bir metrik uzayın tamlaması.

Bu kitabın dayandığı kitaplar arasında A1, A2, F1 ve N1 ile, S22 dışındaki okul ciltleri de vardır. Önce @sec:t2-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir; bu yüzden yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün yanıtladığı, sayılar hakkında bir soru.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Yeni bir fikir önce, elle kontrol edebileceğiniz sayılarla, küçük bir cisimde görülür. Sonra tanımlar, tam ispatlı teoremler ve daha fazla örnek gelir. Uzun bir ispat, numaralı adımlarla yazılmış planıyla başlar ve ispat bu planı izler. Adı “Dikkat” olan bir kutu, yapılması kolay bir hatanın adını koyar.
5. Algoritmalar. Her bölüm Go dilinde programlarla birlikte algoritmalar verir. Bir tam tabanın aranması, bir asal sayının çarpanlarına ayrılması, bir cismin sınıf grubu ve bir $p$-adik kökün basamakları bunlara örnektir. Programlar kitabın kaynağındaki `examples/T2` klasöründedir ve sayılarını kontrol eden testlerle birliktedir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de tam sayılar halkası, sınıf grubunun sonluluğu, Dirichlet birim teoremi ve sınıf sayısı formülü vardır. Düzenli asallar ve cins teorisi yoktur; bu yüzden bu kitabın bazı teoremleri hâlâ biçimsel bir ispat bekler. Her bölümde bir Lean alıştırması vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bunların büyük kısmı makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız ifade edilir; bunların büyük kısmında neden, ispatlarının daha sonraki kitapların araçlarını gerektirmesidir. Chebotarev yoğunluk teoremi ve $\zeta_K(s)$'nin fonksiyonel denklemi bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Altı bölüm, başlığı “Bağlantı” ile başlayan bir kısımla biter. Bu kısım, bölümün, dayanılan kitapların dışındaki bir kitapla nerede buluştuğunu gösterir. Bu kitaplar G1 Topoloji, G6 Riemann Yüzeyleri, T4 Eliptik Eğriler ve C9 Kriptografi'dir. Bu kitabın sonraki hiçbir kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okunur

Bu kitabın asıl içeriği ispatlardır. Her ispatı elinizde kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

İspatladığınız kadar da hesaplayın. Genel teoremler örnek tablolarından bulundu ve küçük bir cisim fikirlerin büyük kısmını gösterir. Karşılaştığınız her yeni cisimde 2, 3, 5, 7 ve 11 asallarının nasıl çarpanlarına ayrıldığını bulun. Birkaç cisim birçok bölümde geri gelir. Her yeni tanımı ve her teoremi onların üzerinde test edin.

- $\mathbb{Q}(\sqrt{-5})$: bu kitabın ilk satırlarındaki cisim; sınıf sayısı 2'dir.
- $\mathbb{Q}(\sqrt{-23})$: sınıf sayısı 3'tür; ve $\mathbb{Q}(\sqrt{-26})$: sınıf grubu neden $1^2 + 26 = 3^3$ olduğunu açıklar.
- $\mathbb{Q}(\sqrt{10})$: sonsuz sayıda birimi olan ve sınıf sayısı 2 olan bir gerçek kuadratik cisim.
- $\mathbb{Q}(\sqrt[3]{2})$ ve $\mathbb{Q}(\sqrt[3]{7})$: iki kübik cisim. Birincinin sınıf sayısı 1, ikincininki 3'tür.
- $x^3 - x^2 - 2x - 8$'in bir kökünün cismi. Dedekind onu, bir tam sayılar halkasının $\mathbb{Z}[a]$ biçiminde olmasının gerekmediğini göstermek için kullandı.
- $\mathbb{Q}(\zeta_p)$: $p$ bir asal olmak üzere, mertebesi $p$ olan birim köklerin cismi.

Bu kitaptaki birçok sayı iki kez hesaplanır: metinde elle ve bölümün bir programıyla. Siz de aynısını yapın: bir cevabın büyüklüğünü tahmin edin, onu elle hesaplayın, sonra programı çalıştırın.

## Gösterim

$K$ bir sayı cismi, yani $\mathbb{Q}$'nun derecesi $n$ olan sonlu bir genişlemesidir. Cisimler iç içe olduğunda $F \subseteq K \subseteq L$'dir. $\mathcal{O}_K$, $K$'nin tam sayılar halkasıdır. Bir gömme, $K$'nin $\mathbb{C}$'nin içine bir homomorfizmasıdır ve $\sigma$ ya da $\tau$ ile yazılır. Bölüm 4'te aynı harfler bir Galois grubunun elemanlarıdır, Bölüm 10'da ise $\sigma$, $s$'nin gerçek kısmıdır. $r_1$ gerçek gömme ve $r_2$ karmaşık gömme çifti vardır, dolayısıyla $n = r_1 + 2r_2$ olur.

$\operatorname{N}_{L/K}$ norm, $\operatorname{Tr}_{L/K}$ ise izdir; alttaki cisim $\mathbb{Q}$ olduğunda indisleri yazılmaz. $\operatorname{disc}$ bir tabanın ya da bir polinomun diskriminantıdır, $d_K$ ise $K$ cisminin, işaretiyle birlikte, diskriminantıdır. Bölüm 8'de $d$ bir temel diskriminanttır ve $\chi_d$ onun karakteridir.

$\mathfrak{a}$ ve $\mathfrak{b}$ idealler ya da kesirli ideallerdir, $\operatorname{N}\mathfrak{a}$ ise bir idealin normudur, pozitif bir tam sayıdır. Yanında başka bir sözcük olmayan “asal” sözcüğü $\mathbb{Z}$'nin bir asal sayısı demektir. $\mathcal{O}_K$'nin sıfırdan farklı bir $\mathfrak{p}$ asal idealine $K$'nin bir asalı denir; $\mathfrak{P}$ ise $L$'nin onun üstündeki bir asalıdır. $e$, $f$ ve $g$ sırasıyla dallanma indeksi, kalan sınıfı derecesi ve $p$'nin üstündeki asalların sayısıdır. $f$ harfi aynı zamanda bir polinom ya da bir kuadratik formdur ve o zaman, $f(x)$'te olduğu gibi, değişkenleri yazılır.

$\operatorname{Cl}(K)$ ideal sınıf grubudur ve $h_K$ onun mertebesidir. $\mu_K$, $K$'deki birim köklerin grubudur ve $w_K$ onun mertebesidir. T1, $\mu$'yü Möbius fonksiyonu için kullanır. $\varepsilon$ bir birimdir ve $R_K$ regülatördür; cisim belli olduğunda $K$ indisi yazılmaz. $\Lambda$, $\mathbb{R}^n$ içinde bir kafestir ve $\operatorname{covol}(\Lambda)$ onun hücresinin hacmidir. C9 bunlar için $L$ ve $\det(L)$ yazar. $M_K$ Minkowski sınırıdır. $\zeta_n$ mertebesi $n$ olan bir birim köktür, $\zeta(s)$ Riemann zeta fonksiyonudur ve $\zeta_K(s)$, $K$'nin Dedekind zeta fonksiyonudur. $\lvert x \rvert_p$, $p$-adik mutlak değerdir, $\mathbb{Q}_p$, $p$-adik sayılar cismidir ve $\mathbb{Z}_p$, $p$-adik tam sayılar halkasıdır. “A7, Kısım 5.3” gibi bir gönderme A7'nin bir kısmını gösterir.

## Dört kesim

Kesim I, yani Bölüm 1 ve 2, sayı cisimlerinin tam sayıları üzerinedir. Bölüm 1, $\mathcal{O}_K$ halkasını tanımlar, $K$'yi karmaşık sayıların içine koyar ve $\mathcal{O}_K$'nin $\mathbb{Z}$ üzerinde bir tabanı olduğunu ispatlar. Bölüm 2, böyle bir tabanı bulmak ve hiçbir tam sayının eksik olmadığını ispatlamak için normu, izi ve diskriminantı kullanır.

Kesim II, yani Bölüm 3 ve 4, idealler ve asallar üzerinedir. Bölüm 3, idealleri asallara ayırır, bir idealin normunu tanımlar ve ideal sınıflarını iki denklemde kullanır. Bölüm 4, bir asal sayının daha büyük bir halkada nasıl çarpanlarına ayrıldığını sorar. Cevabı $p$ modülündeki bir polinomdan bulur, hangi asalların dallandığını gösterir ve karesel karşılıklılığı Frobenius elemanlarıyla ispatlar.

Kesim III, yani Bölüm 5-7, kafesler, sınıflar ve birimler üzerinedir. Bölüm 5, dışbükey cisimlerdeki kafes noktaları hakkındaki Minkowski teoremini ispatlar ve her idealde küçük bir eleman bulur. Bölüm 6 bunu, sınıf grubunun sonlu olduğunu ispatlamak ve sınıf gruplarını hesaplamak için kullanır. Bölüm 7, birimler hakkındaki Dirichlet teoremini ispatlar ve temel birimleri bulur.

Kesim IV, yani Bölüm 8-11, dört yöne gider. Bölüm 8, kuadratik cisimleri Gauss'un ikili kuadratik formlarıyla inceler. Bölüm 9, birim köklerin cisimlerini inceler ve düzenli asallar için Fermat'nın son teoreminin birinci durumunu ispatlar. Bölüm 10, idealleri sayar ve dönüm noktasını, sonra da aritmetik dizilerdeki asallar hakkındaki Dirichlet teoremini ispatlar. Bölüm 11, $p$-adik sayıları kurar ve bir sayı cisminin bütün yerlerini bulur.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kendi kısımlarının kullandığı her kısmı içerir; bunun dışında kalan yalnızca, bir yolun adını verdiği iki kısımdır. @fig:t2-chapter-graph içindeki resmin programı bunu kısım kısım kontrol eder.

- Dönüm noktası: Bölüm 1-7, sonra Kısım 10.1-10.5.
- Düzenli asallar için Fermat'nın son teoremi: Bölüm 1-4, sonra Kısım 9.1-9.7.
- Kuadratik cisimler: Bölüm 1-4, sonra Bölüm 8; ikinci bir bakış olarak Kısım 10.1 ve 10.7 ile birlikte. Kısım 10.7, Kısım 10.5'in sınıf sayısı formülünü ve Kısım 10.6'nın L-fonksiyonlarını verilmiş kabul eder.
- T5 Yerel Cisimler'e giden yol: Bölüm 1-8 ve 11.
- T8 Diofant Yaklaşımı'na giden yol: Bölüm 1-8 ve Kısım 11.1-11.7.
- Bir dönemlik bir ders: Bölüm 1-3, Kısım 4.1-4.5 ve Bölüm 5-7.
