---
title: "Bu kitap nasıl kullanılır"
source: content/N15-several-complex-variables/00-front/01-n15-how-to-use.md
source_hash: "9b6d0d27"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\frac1z$ fonksiyonunun düzlemde bir kötü noktası vardır. İki karmaşık değişkenli, bir kötü noktası olan bir fonksiyon istiyorsunuz; bu nokta $\mathbb{C}^2$'nin orijini olsun. $\frac{1}{zw}$'yi deneyin. Bu fonksiyon $z = 0$ ve $w = 0$ doğruları üzerinde kötüdür. $\frac{1}{z^2 + w^2}$'yi deneyin. Bu da $w = iz$ ve $w = -iz$ doğruları üzerinde kötüdür. $\frac{1}{\lvert z \rvert^2 + \lvert w \rvert^2}$ fonksiyonunun yalnızca bir kötü noktası vardır, ama holomorf değildir. Formüllerin hiçbiri işe yaramaz ve bunun nedeni fikir eksikliği değildir. 1906'da Friedrich Hartogs böyle bir fonksiyonun bulunmadığını ispatladı. $f$, orijin dışında, $\mathbb{C}^2$'nin orijininin yakınında holomorfsa $f$ orijine genişler.

Demek ki bölge, bir fonksiyonu, yapıldığı kümeden daha büyük bir küme üzerinde tanımlı olmaya zorlayabilir. $1 < \lvert z \rvert^2 + \lvert w \rvert^2 < 4$ kabuğu üzerindeki holomorf bir fonksiyon her zaman yarıçapı 2 olan yuvarın tamamına genişler. Bu yuvar üzerindeki bir fonksiyon ise daha öteye genişlemeyebilir. Örneğin $\frac{1}{2 - z}$'nin $(2, 0)$ sınır noktasının ötesine hiçbir genişlemesi yoktur. Bu, kitabın ana sorusunu verir. $\mathbb{C}^n$'nin hangi bölgelerinin, sınırın hiçbir parçasının ötesine genişletilemeyen holomorf bir fonksiyonu vardır?

1910'da Eugenio Levi sınırda bir test buldu. Sınır pürüzsüzse içeride negatif, sınırda 0 olan bir $\rho$ fonksiyonu alın. Test, $\rho$'nun ikinci türevlerinden oluşan bir matrisin işaretini sorar. Ana sorudaki gibi bir fonksiyonu olan her bölge testten geçer. Test yeterli midir? Cevap vermek için, tek tek sınır noktaları hakkındaki olgulardan, bölgenin tamamı üzerinde holomorf bir fonksiyon kurmanız gerekir. Bu, Levi problemidir. Oka onu 1942'de iki değişken için çözdü ve genel durum yaklaşık on yıl sonra çözüldü.

Bu kitap problemi bir denklemle çözer. Önce istenen özelliği taşıyan pürüzsüz bir $v$ fonksiyonu yazın. Bu fonksiyon holomorf değildir ve $f = \bar\partial v$ formu onun hatasını ölçer. Şimdi $\bar\partial u = f$'yi küçük bir $u$ ile çözün ve $v - u$'yu alın. 1965'te Lars Hörmander bu denklem için, ağırlıklı integrallerle ifade edilen bir üst sınır ispatladı. Tek değişken için bu üst sınır, en az bir çözümün şunu sağladığını söyler:
$$ \int \lvert u \rvert^2 e^{-\varphi} \le \int \frac{\lvert f \rvert^2}{\varphi_{z \bar z}} \, e^{-\varphi} , \qquad \varphi_{z \bar z} = \frac{\partial^2 \varphi}{\partial z \, \partial \bar z} > 0 . $$
Bunu düzlemde $f = 1$ ve $\varphi = \lvert z \rvert^2$ ile test edin. $u = \bar z$ çözümü için $\int \lvert z \rvert^2 e^{-\lvert z \rvert^2} = \pi$'dir ve sağ taraf da $\int e^{-\lvert z \rvert^2} = \pi$'dir. Demek ki burada üst sınır keskindir. Ağırlığı siz seçersiniz ve iyi bir ağırlık $u$'yu, sıfır olmasını istediğiniz yerde sıfır yapar.

Hörmander teoremi, Levi probleminin çözümüyle birlikte, kitabın kilometre taşıdır. @fig:n15-chapter-graph ona giden yolu ve sonrasını gösterir.

::: figure fig:n15-chapter-graph {fig=n15-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla, dört kesim için çizilen çerçevelerin içinde. Boyalı Bölüm 1-6 kilometre taşına götürür. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine oklardan oluşan bir yolla ulaşılan bölümleri de kullanabilir. Yalnızca, oklardan oluşan başka hiçbir yolun vermediği oklar çizilmiştir. Çoğu zaman önceki bölümün yalnızca birkaç kısmı gerekir. Örneğin Bölüm 12, Bölüm 6-9'a yalnızca Kısım 12.7 ve 12.8 için ihtiyaç duyar.
:::

## Neden okumalı

Karmaşık bir manifold, her noktasının yakınında $\mathbb{C}^n$'nin bir parçası gibi görünür. Demek ki bu kitabın fonksiyonları karmaşık geometrinin yerel fonksiyonlarıdır. Kesim III'teki demetler ilk olarak bu fonksiyonlar için incelendi ve cebirsel geometri bu dili devraldı.

Yöntem başka sorular için de yararlıdır. Aynı kestirim, bir genişletme teoreminde en iyi sabiti verir ve bu sabit, düzlem bölgeleri üzerine 1972 tarihli bir sanıyı ispatlar. Yöntem, tekil bir ağırlığın en kötü noktalarının holomorf fonksiyonların ortak sıfırları olduğunu da gösterir. Bir alıştırma, genişletme teoreminden log-içbükey fonksiyonların integralleri üzerine bir olgu çıkarır.

Diferansiyel denklemler teorisi için bir uyarı da vardır. $\mathbb{C}^2$'deki küre, pürüzsüz katsayılı, birinci mertebeden doğrusal bir denklem taşır. Bazı pürüzsüz sağ taraflar için, verilen bir noktanın yakınında bu denklemin çözümü yoktur. Bölüm 11 bunu, bir noktası çıkarılmış küre için, bu noktayı sonsuza taşıyan koordinatlarda ispatlar.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- bir polidisk üzerindeki holomorf bir fonksiyonu bir simit üzerinde bir integral olarak yazmak ve kuvvet serisini bu integralden okumak;
- bir fonksiyonu kompakt bir deliğin üzerine genişletmek ve neden yalıtılmış tekil noktası olmadığını söylemek;
- yuvarın ve iki diskin çarpımının, holomorf bir değişken değiştirmesi farkıyla aynı bölge olmadığını ispatlamak;
- bir bölgenin, sınırında duran bir fonksiyonu olup olmadığına örtülerle, logaritmik bir resimle ya da ikinci türevlerle karar vermek;
- $\bar\partial u = f$'yi bir ağırlıkla çözmek ve ağırlığı amaca göre seçmek;
- bu teoremden Levi problemini bir sayfada çözmek;
- bir fonksiyonun bir sıfırın yakınındaki Weierstrass polinomunu hesaplamak ve onu çarpanlarına ayırmak;
- birkaç fonksiyonun bir noktanın yakınındaki sıfırlarını bir polidiskin dallanmış bir örtüsü olarak betimlemek ve Chow teoremini ispatlamak;
- her noktanın yakınında sonlu sayıda bağıntının, holomorf fonksiyonlar arasındaki bütün bağıntıları ürettiğini ispatlamak;
- bir Stein manifoldu üzerinde genişletmek, bölmek ve yapıştırmak için Cartan'ın A ve B teoremlerini kullanmak;
- bir Bergman çekirdeğini hesaplamak ve sınırda nasıl büyüdüğünü söylemek;
- bir fonksiyonu bir hiperdüzlemden en iyi sabitle genişletmek ve Suita sanısını ve Siu teoremini bundan çıkarmak.

## Bu kitap kimin için

Kitap, yüksek lisans öğrencileri ve kendi kendine öğrenen yetişkinler içindir. Tek değişkenli karmaşık analizi, Hilbert uzaylarını ve diferansiyel formları biliyorsunuz. İki karmaşık değişkenli, yeni bir biçimde davranan bir fonksiyonu ise henüz görmediniz.

Önceki kitapların şu parçalarına ihtiyacınız vardır.

- N5 Karmaşık Analiz'den: $\frac{\partial}{\partial z}$ ve $\frac{\partial}{\partial \bar z}$ türevleri üzerine Kısım 1.6, Green formülü üzerine Kısım 3.5 ve Cauchy formülü ve sonuçları üzerine Bölüm 4. Ayrıca Laurent serileri ve tekil noktalar üzerine Kısım 5.1 ve 5.3, argüman ilkesi üzerine Bölüm 7. Daha sonraki bölümlerden harmonik fonksiyonlar üzerine Kısım 8.1-8.6, Schwarz lemması üzerine 9.5 ve Montel teoremi üzerine 10.2 gerekir. Tek tek bazı ispatlar ya da örnekler, Riemann dönüşüm teoremi üzerine Kısım 10.4'ü, sonsuz çarpımlar üzerine 11.1'i, yollar boyunca devam ettirme üzerine 12.2'yi ve beta integrali üzerine 12.5'i kullanır.
- N7 Fonksiyonel Analiz'den: izdüşümler, Riesz teoremi ve ortonormal tabanlar üzerine Kısım 2.3-2.5, dışbükey kümelerin ayrılması üzerine 4.6. Ayrıca kapalı operatörler üzerine Kısım 5.5, zayıf limitler üzerine 7.2, 7.3 ve 7.5, Fréchet uzayları ve distribüsyonlar üzerine 12.3-12.7.
- G4 Manifoldlar'dan: türetimler üzerine Kısım 2.3, altmanifoldlar üzerine 3.4, kesme fonksiyonları, birimin ayrışımları ve Sard teoremi üzerine 4.1-4.4. Ayrıca diferansiyel formlar ve Stokes teoremi üzerine Kısım 8.4, 8.6 ve 9.5, homotopi formülü üzerine 10.2. $\mathbb{R}^n$ üzerindeki formlar için N2, Kısım 16.3-16.5'e bakın.
- A7 Değişmeli Cebir'den: boyut üzerine Kısım 1.7 ve 7.4, yerel halkalar üzerine 2.8 ve 8.7, minimal asal idealler üzerine 4.3, tam genişlemeler üzerine 5.2-5.4. Ayrıca boyut teoremi üzerine Kısım 9.6, düzenli yerel halkalar üzerine 11.2, 11.3 ve 11.6.
- A10 Homolojik Cebir'den: beşli lemma üzerine Kısım 1.3, filtreli kolimitler üzerine 2.7, Tor ve Koszul kompleksi üzerine 5.2 ve 5.6. Ayrıca türetilmiş limitler ve demetlerin kohomolojisi üzerine Kısım 4.4-4.8, açık örtüler üzerine 10.7. Demetlerin ve sapların tanımları F6, Kısım 12.3-12.7'dedir.

A7 ve A10 yalnızca Bölüm 7-10 ile Kısım 12.7 ve 12.8 için gerekir. İstediğiniz kilometre taşı, Bergman çekirdekleri ya da Bölüm 12'nin genişletme teoremiyse onlar olmadan başlayabilirsiniz.

Bu kitabın dayandığı kitaplar arasında N2, N3 ve N6 ile A7, A10 ve G4'ün altındaki bazı cebir ve topoloji kitapları da vardır. İntegraller Lebesgue integralleridir; limitler ve integral alma sırası üzerine teoremler N6'dadır. Önce @sec:n15-are-you-ready testini çözün. Yaklaşık 75 dakika sürer. Her cevap o beceriyi öğreten kısmın adını verir, böylece yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve bölümün cevapladığı bir soru; mümkün olan yerde iki değişken için.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bu kitabın ve önceki kitapların, bölümde kullanılan bölümleri.
4. Kısımlar. Bunlarda tanımlar, tam ispatlarıyla teoremler ve sayılarla çözülmüş örnekler vardır. Yeni bir olay önce $n = 2$ için, $(z, w)$ koordinatlarında, sık sık $(\lvert z \rvert, \lvert w \rvert)$ düzleminde bir resimle gelir. Uzun bir ispat, sözle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Programlar. Örneklerin sayılarını, örneğin bir Weierstrass polinomunun katsayılarını ya da bir çekirdeğin değerlerini hesaplarlar. Go dilinde yazılmışlardır, kitabın kaynağındaki `examples/N15` klasöründedirler ve metindeki sayıları kontrol eden testleri vardır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de tek değişkenli Cauchy formülü, bir simit üzerinde integraller, kapalı operatörlerin eşlenikleri ve formal kuvvet serileri için hazırlık teoremi vardır. Onda hiçbir sözde dışbükey bölge, hiçbir Hartogs teoremi ve hiçbir Bergman çekirdeği bulamadık. Demek ki bu kitabın teoremlerinin çoğu hâlâ Mathlib'de bir ispat bekliyor. Her bölümde bir Lean alıştırması vardır. “Lean'de” adlı bir kutu, bir ifadeyi Lean'in okuduğu biçimde verir ve onu atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular.
8. Notlar: fikirlerin tarihi, daha sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Tek yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmı birlikte gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bunların bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bunların birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Kitap bazı teoremleri ispatsız ifade eder, çünkü ispatları bu kitapta olmayan araçlar gerektirir. Dört kısım, Bölüm 6, 8, 9 ve 10'un sonunda, çoğunlukla böyle teoremler üzerinedir. Bunlardan ikisi, Grauert'in has dönüşümler üzerine teoremi ve Remmert'in analitik kümelerin görüntüleri üzerine teoremidir. Metin bunların her birini “yalnızca ifade” sözcükleriyle belirtir ve kaynağını verir. Tam ispatı verilen hiçbir sonuç böyle bir teoreme dayanmaz.

Metin bir sorunun açık olduğunu söylediğinde bir tarih verir. Hiçbir hakemin okumadığı bir ön baskı, tarihiyle anılır ve kitabın hiçbir ispatı onu kullanmaz.

## Nasıl okumalı

$n$ değişkenli ve $(p, q)$ tipinde formlu bir formül basit bir olguyu gizleyebilir. Üç soru sorun.

1. İfade $n = 1$ için ne söyler ve $n = 2$ için yeni olan nedir? Tek değişken için $\bar\partial u = f$ denkleminin her pürüzsüz $f$ için bir çözümü vardır. İki değişken için $f$'nin iki parçası vardır ve bunlar birbirine uymak zorundadır.
2. Hangi bölge hakkındadır? Her teoremi, cevabın evet olduğu bir bölgede ve hayır olduğu bir bölgede test edin.
3. Ağırlık nedir ve nerede büyüktür? $\lvert u \rvert^2 e^{-\varphi}$'nin integrali sonludur, dolayısıyla $\varphi$'nin $-\infty$'a gittiği yerde $u$ küçük olmak zorundadır. Kitabın neredeyse her kuruluşu bir $\varphi$ seçimidir.

Bazı bölgeler birçok bölümde yeniden karşınıza çıkar. Onları aklınızda tutun.

- $\lvert z \rvert^2 + \lvert w \rvert^2 < 1$ birim yuvarı; sınırı her yerde eğridir.
- $\lvert z \rvert < 1$, $\lvert w \rvert < 1$ bidiski. Sınırı diskler içerir ve hiçbir holomorf değişken değiştirmesi onu yuvar üzerine götürmez.
- Hartogs şekli, yani bidiskin $\lvert z \rvert < \frac12$ ya da $\lvert w \rvert > \frac12$ olan parçası. Onun üzerindeki her holomorf fonksiyon bidiske genişler.
- $\lvert z \rvert < \lvert w \rvert < 1$ Hartogs üçgeni. En az bir fonksiyon onun sınırında durur, ama kapanışının yakınında holomorf olan her fonksiyon bidiske genişler.
- İki yuvar arasındaki bir kabuk ve orijini çıkarılmış $\mathbb{C}^2$ uzayı. Bunların delikleri kendiliğinden kapanır.
- $\lvert z \rvert^2 + \lvert w \rvert^4 < 1$ elipsoidi; sınırı Levi testinden geçer, ama bazı noktalarda bir yönde düzdür.
- Bir tüp, yani gerçek kısmı $\mathbb{R}^n$'nin verilen bir bölgesinde olan bütün $z \in \mathbb{C}^n$'lerin kümesi.

## Gösterim

Karmaşık değişkenlerin sayısı $n$'dir. Bir nokta $z = (z_1, \ldots, z_n)$'dir ve $z'$, $(z_1, \ldots, z_{n-1})$ noktasıdır. $n = 2$ için koordinatlar $z$ ve $w$'dir. $\lvert z \rvert$ normu Öklid normudur ve $\langle z, w \rangle = \sum z_j \bar w_j$'dir. $\Omega$ harfi $\mathbb{C}^n$'nin, $D$ harfi $\mathbb{C}$'nin bir açık kümesini gösterir. Bir bölge, bağlantılı olan ve boş olmayan bir açık kümedir.

Birim disk $\Delta$, birim polidisk $\Delta^n$, birim yuvar $B_n$'dir. $P(a, r)$ polidiskinin merkezi $a$, yarıçapları $r = (r_1, \ldots, r_n)$'dir. Onun $\mathbb{T}(a, r)$ simidi, her $j$ için $\lvert z_j - a_j \rvert = r_j$ olan bütün $z$'lerin kümesidir. Bu simidin gerçek boyutu $n$'dir, polidiskin sınırının boyutu ise $2n - 1$'dir.

$z_j$'ye ve $\bar z_j$'ye göre türevler için $\partial_j$ ve $\bar\partial_j$ yazıyoruz. Gerçek bir $\varphi$ fonksiyonu için $\varphi_{j \bar k}$ sayısı $\partial_j \bar\partial_k \varphi$'dir. Bir ağırlık, gerçek bir $\varphi$ ya da $\psi$ fonksiyonudur ve yoğunluk her zaman $e^{-\varphi}$'dir. Başka kitaplar $e^{-2\varphi}$ yazar ve o zaman bazı sabitler 2 çarpanıyla değişir. Bir sınırın $\rho$ tanımlayıcı fonksiyonu içeride negatiftir.

$\Omega$ üzerindeki holomorf fonksiyonların halkası $\mathcal{O}(\Omega)$'dır. Orijindeki filizlerin halkası $\mathcal{O}_n$, bir $X$ uzayı üzerindeki demet $\mathcal{O}_X$'tir. $\Omega$'nın Bergman çekirdeği, her zaman değişkenleriyle birlikte, $K_\Omega(z, w)$'dir. Ardında hiçbir şey olmayan $K$ harfi kompakt bir kümedir. $\log$ doğal logaritmadır ve “pürüzsüz”, bütün türevlerin var olduğu anlamına gelir. “N5, Kısım 4.3” gibi bir gönderme N5'in bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1-3, genişletme üzerinedir. Bölüm 1, Cauchy formülünü $n$ değişkene taşır ve neyin aynı kaldığını gösterir. Son kısmı, yuvarın ve bidiskin farklı olduğunu ispatlar. Bölüm 2'de delikler kendiliğinden kapanır ve bunun nedeni kompakt destekli bir denklemdir. Bölüm 3, sınırda duran bir fonksiyonu olan bölgeleri, kompakt kümelerin örtüleriyle betimler.

Kesim II, Bölüm 4-6, $\bar\partial$-denklemi üzerinedir. Bölüm 4, örtülerin yerine, dışbükeyliğe benzer bir özelliği olan gerçek fonksiyonlar koyar ve sınırda Levi testini bulur. Bölüm 5, bütün bu bölgeler için Hörmander'in üst sınırını ispatlar. Bölüm 6 bu üst sınırı kullanır. Levi problemini çözer, kompakt kümeler üzerinde fonksiyonlara yaklaşır ve verilen kutupları ya da verilen sıfırları olan fonksiyonlar kurar.

Kesim III, Bölüm 7-10, önce bir noktaya, sonra uzayın tamamına bakar. Bölüm 7, bir sıfırın yakınında bir fonksiyonun yerine tek değişkenli bir polinom koyar. Bölüm 8 bunu, birkaç fonksiyonun ortak sıfırlarını betimlemek için kullanır. Bölüm 9, Oka'nın bağıntılar üzerine teoremini ispatlar. Bölüm 10'da bu yerel olgular ve $\bar\partial$-denklemi, Stein manifoldları üzerinde Cartan'ın A ve B teoremlerini verir.

Kesim IV, Bölüm 11 ve 12, integrallere geri döner. Bölüm 11'de, $\lvert f \rvert^2$'sinin integrali sonlu olan bütün holomorf $f$ fonksiyonlarının uzayının bir çekirdeği vardır ve çekirdek sınırı bilir. Bölüm, yalnızca sınır üzerinde tanımlı olan fonksiyonları da inceler. Bölüm 12 bir fonksiyonu bir hiperdüzlemden en iyi sabitle genişletir. Yalnızca bu teoremden düzlem bölgeleri, tekil ağırlıklar ve bir parametreye bağlı olan çekirdekler üzerine olgular çıkarır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının tanımlarının ve ispatlarının kullandığı her kısmı içerir ve @fig:n15-chapter-graph için yazılan program bunu kısım kısım kontrol eder. Bazı kısımlar, karşılaştırmak için yolun dışındaki bir sonucun adını da anar. Hiçbir ispatın ona ihtiyacı yoktur. Her bölümün ilk kısmı onun açılış sorusudur ve kısadır, bu yüzden onu da okuyun.

- Kilometre taşı: Kısım 1.2-1.7, 2.4, 2.8, 3.2-3.5, 4.2 ve 4.4-4.7. Sonra Kısım 5.2, 5.4-5.7, 5.9, 6.2 ve 6.3'ü okuyun.
- Kestirimsiz genişletme: Kısım 1.2-1.8, 2.2-2.7, 2.9, 4.2 ve 4.3.
- Levi problemi ve Cousin problemleri: Kısım 1.2-1.7, 2.2, 2.4, 2.8, 2.9, 3.2-3.6, 3.8, 4.2 ve 4.4-4.8. Sonra Kısım 5.2, 5.4-5.7, 5.9 ve 6.2-6.7'yi okuyun.
- Analitik kümeler ve Chow teoremi: Kısım 1.2-1.6, 2.2, 2.7, 7.2-7.8 ve 8.2-8.8.
- A ve B teoremleri: Kısım 1.2-1.7, 2.2-2.4, 2.7, 2.8 ve 3.2-3.5. Kısım 4.2, 4.4-4.6, 5.2 ve 5.4-5.9 ile sürdürün. Sonra Kısım 7.2-7.8, 8.2, 8.4-8.6, 9.2-9.6 ve 10.2-10.8'i okuyun.
- Bergman çekirdekleri: Kısım 1.2-1.7, 2.2-2.4, 2.8, 3.2-3.5, 4.2 ve 4.4-4.7. Sonra Kısım 5.2, 5.4-5.7, 5.9 ve 11.2-11.5'i okuyun.
- Sınır üzerindeki fonksiyonlar: Kısım 1.2-1.7, 2.4, 2.5, 3.2-3.5, 4.2, 4.4, 4.5, 4.7 ve 11.6-11.9.
- Genişletme teoremi, Suita sanısı ve değişen çekirdekler: Kısım 1.2-1.7, 2.2-2.4, 2.8 ve 3.2-3.5. Kısım 4.2 ve 4.4-4.7 ile sürdürün. Sonra Kısım 5.2, 5.4-5.7, 5.9, 11.2, 11.3, 12.2-12.6 ve 12.9'u okuyun.
- Siu teoremi ve çarpan idealleriyle birlikte tekil ağırlıklar: Kısım 1.2-1.7, 2.2, 2.4, 2.8, 2.9 ve 3.2-3.5. Kısım 4.2 ve 4.4-4.6 ile sürdürün. Sonra Kısım 5.2, 5.4-5.7, 5.9, 6.6, 7.2-7.6, 8.2 ve 9.2-9.4'ü okuyun. Son parça Kısım 11.2, 12.2-12.5, 12.7 ve 12.8'dir.
- Bir dönemlik bir ders: Kısım 1.2-1.8, 2.2-2.6, 2.8, 2.9, 3.2-3.6, 3.8 ve 4.2-4.7. Sonra Kısım 5.2, 5.4-5.7, 5.9, 6.2, 6.3, 6.5, 6.6, 7.2-7.5 ve 11.2-11.4'ü okuyun.
