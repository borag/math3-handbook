---
title: "Bu kitap nasıl kullanılır"
source: content/N11-elliptic-equations/00-front/01-n11-how-to-use.md
source_hash: "2a2c2e55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç metal levhanın kenarları, hiçbir şey değişmeyene kadar ısıtılıyor. İçeride sıcaklık nasıl değişir?

Birinci levha, her birinin kalınlığı $1/2$ olan iki katmanlı bir duvardır. İkinci katmanın ısı iletkenliği birincininkinin dört katıdır. Sol yüzün sıcaklığı 1, sağ yüzün sıcaklığı 0'dır. Katmanların sınırındaki sıcaklık 0.2'dir. Sıcaklığın eğimi birinci katmanda $-1.6$, ikincide $-0.4$'tür. Demek ki sıcaklığın katmanların sınırında türevi yoktur ve iki türevi olan hiçbir fonksiyon problemi çözmez.

İkinci levha, yarıçapı 1 olan bir disktir ve kenarının $\theta$ açısındaki sıcaklığı $\cos\theta$'dır. Metal her yerde ve bütün yönlerde aynıysa merkeze $r$ uzaklığındaki sıcaklık $r\cos\theta$'dır. Şimdi metalin yarıçaplar boyunca ısı iletkenliği, merkezin çevresindeki çemberler boyunca olanın dört katı olsun. O zaman sıcaklık $\sqrt{r}\,\cos\theta$'dır. Süreklidir, ama eksen boyunca eğimi $1/(2\sqrt{r})$'dir; bu, $r = 1/100$'de 5'tir ve merkezin yakınında sınırlı değildir.

Üçüncü levha, farklı metallerden bir milyon küçük parçadan, kimsenin yazmadığı bir sırayla yapılmıştır. Yalnızca iletkenliğin her noktada 1 ile 4 arasında olduğunu biliyoruz. Sıcaklık levhanın içinde sıçrayabilir mi? Kısa bir uzaklık boyunca değişimi için, böyle her levhada geçerli olan bir sınır var mıdır?

Cevap, bu kitabın dönüm noktası olan De Giorgi, Nash ve Moser teoremidir. Sıcaklık levhanın içinde her zaman süreklidir. Kenardan uzakta, kısa bir $d$ uzaklığı boyunca değişimi en çok $d^{\gamma}$'nın bir sabit katıdır. $\gamma > 0$ üssü yalnızca boyuta ve 1 ile 4 sayılarına bağlıdır. İkinci levha, $\gamma$'nın burada $1/2$'den büyük olamayacağını gösterir. @fig:n11-chapter-graph içindeki resim, kitabın beş kesimdeki on iki bölümünü ve bölümlerin birbirine nasıl bağlı olduğunu gösteriyor.

::: figure fig:n11-chapter-graph {fig=n11-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla ve beş kesim için çizilmiş çerçeveler içinde. Boyalı Bölüm 1, 2, 3, 4 ve 9, Bölüm 5'in bir lemması dışında, dönüm noktasının ispatını içerir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine bir ok yoluyla ulaşan bölümleri de kullanır ve Bölüm 8, Bölüm 1-7'nin hepsini kullanır. Bir bölüm, kullandığı bir bölümün çoğu zaman yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Yalnızca başka hiçbir ok yolunun vermediği oklar çizilmiştir.
:::

## Neden okunmalı

Eliptik denklemler denge durumlarını betimler: bir cismin uzun bir süre sonraki sıcaklığını, yük altındaki bir levhanın biçimini, bir yükün potansiyelini, bir sabun zarını. Geometride bir yüzey üzerindeki en iyi metriği, olasılıkta ise rastgele bir yolun bir bölgeden verilen bir kapıdan çıkma olasılığını verirler.

Böyle bir denklemin katsayıları malzemeyi betimler. Gerçek malzemelerde katsayılar noktadan noktaya sıçrar; doğrusal olmayan bir denklemde ise çözümün kendisine bağlıdırlar, dolayısıyla denklem çözülmeden önce onlar hakkında hiçbir şey bilinmez. Bu kitap iki durumla da başa çıkan yöntemi öğretir. Önce fonksiyonlar uzayını, bir çözüm var olmak zorunda kalana kadar genişletirsiniz. Bu bir zayıf çözümdür ve bir Sobolev uzayındadır. Sonra zayıf çözümün, olmak zorunda olduğundan daha iyi olduğunu ispatlarsınız. Bu ikinci adıma düzenlilik teorisi denir ve kitabın en büyük parçası onun hakkındadır.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- zayıf türevlerle çalışmak ve bir Sobolev uzayının fonksiyonlarına yaklaşmak, onları genişletmek ve kısıtlamak;
- Sobolev, Morrey ile Rellich ve Kondrachov gömmelerini kullanmak ve sınır üslerinde neyin bozulduğunu söylemek;
- bir sınır değer problemini zayıf bir probleme çevirmek ve onu Lax ve Milgram teoremiyle ya da Fredholm alternatifiyle çözmek;
- veriler pürüzsüz olduğunda zayıf çözümlerin bir bölgenin içinde ve sınırına kadar pürüzsüz olduğunu ispatlamak;
- maksimum ilkesini genel operatörler için, karşılaştırma için, simetri için ve varlık için kullanmak;
- Schauder kestirimlerini ve Calderón ile Zygmund kestirimlerini türetmek ve kullanmak;
- simetrik olmayan bir operatörün esas özdeğerini bulmak;
- De Giorgi, Nash ve Moser teoremini ve Krylov ve Safonov teoremini ispatlamak;
- minimal yüzey denklemi için Dirichlet problemini çözmek ve bunun hangi bölgelerde bozulduğunu söylemek;
- tek bir denklem için olan teorinin sistemler için neden bozulduğunu ve ondan geriye ne kaldığını açıklamak.

## Bu kitap kimler için

Kitap, N9 Kısmi Diferansiyel Denklemler'i bitirmiş, lisansüstü programın birinci yılındaki öğrenciler içindir. Kendi kendine öğrenen yetişkinler için de yazılmıştır. N17 Varyasyonlar Hesabı, N19 Mikrolokal Analiz, N20 Geometrik Ölçü Teorisi, N22 Evrim Denklemleri, C10 Sayısal KDD, C18 Sürekli Ortamlar Mekaniği ve Alanlar ve G15 Karmaşık Geometri bu kitaptan başlar.

Manifoldlara, varyasyonlar hesabına ya da tekil integrallere ihtiyacınız yok. Önceki kitapların şu parçalarına ihtiyacınız var.

- N9'dan: onun bu kitaba giden yolu. Bu yol Bölüm 1, 3 ve 4, Kısım 5.1, 5.2 ve 5.5, Bölüm 7 ve Kısım 8.1-8.3'tür. Bunlar ortalama değerleri, maksimum ilkesini, Green fonksiyonlarını, Perron yöntemini, enerji uzayını ve sınırlı bir açık kümenin özdeğerlerini verir. N9, Kısım 9.7'de Bölüm 1'in kullandığı bir olgu daha vardır: bir Lipschitz fonksiyonu hemen her yerde türevlenebilirdir.
- N8'den: Kısım 6.3'teki Plancherel teoremi, Kısım 8.7'deki $\mathbb{R}^n$ üzerinde Sobolev uzayları ve Kısım 12.5'in çarpanları. N8'in N9'a giden yolu bunların hepsini içerir.
- N7'den: onun N8'e ve N8 üzerinden bu kitaba giden yolu. En çok Lax ve Milgram teoremi, zayıf yakınsama, Fredholm alternatifi, Schauder sabit nokta teoremi ve bir distribüsyonun türevi kullanılır.
- N6'dan: çekirdek (Bölüm 1-6) ve Bölüm 7, 8, 10 ve 11. Bunlar $L^p$ uzaylarını, yumuşatıcıları, $L^p$'deki kompakt kümeleri, maksimal fonksiyonu, Vitali örtme lemmasını ve kutupsal koordinatları verir. Bölüm 12'nin ayrıca N6, Kısım 13.3'teki Hausdorff ölçüsüne ihtiyacı vardır.
- N3'ten: Kısım 10.3'teki Arzelà ve Ascoli teoremi.
- N2'den: Laplace operatörü, ikinci türevlerin matrisi ve diverjans teoremi.

Bu kitabın kapanışında A1, A2, F1, F3, G1, N1, N4 ve N5 ile okul ciltleri de vardır. Önce @sec:n11-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmı belirtir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir resim ve bölümün çözdüğü bir problem. Problem çoğu zaman, akla ilk gelen kestirimin neden yanlış olduğunu gösteren bir fonksiyondur.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Bir kestirim önce, formülünü yazabileceğiniz bir fonksiyon üzerinde görülür. Sonra tanımlar, tam ispatlı teoremler ve daha fazla örnek gelir. Uzun bir ispat, sözle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılabilecek bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler arasında doğrusal sonlu elemanlar, sıçrayan katsayılar için bir çözücü, Calderón ve Zygmund'un durma küpleri ve bir sabun zarı için Newton yöntemi vardır. Programlar, kitabın kaynağındaki `examples/N11` klasöründedir ve sayılarını kesin değerlerle karşılaştıran testler içerir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de $\mathbb{R}^n$ üzerinde Sobolev eşitsizliği, Lax ve Milgram teoremi ve $H^s(\mathbb{R}^n)$ Sobolev uzayları vardır. Bir bölge üzerinde Sobolev uzayı ve eliptik denklemler üzerine teorem yoktur, dolayısıyla bu kitabın teoremlerinin çoğu hâlâ formal bir ispat beklemektedir. Her bölümde Lean ile tek bir alıştırma vardır. Lean'in nasıl okunacağını F1, Kısım 1.6'dan başlayarak öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmın birlikte kullanımını gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları başka araçlar ya da kendilerine ait bir kitap gerektirir. Sobolev eşitsizliğindeki en iyi sabit ve dışbükey denklemler üzerine Evans ve Krylov teoremi bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Bölüm 7, 8 ve 10, bölümün kapanışın dışındaki bir kitapla nerede buluştuğunu gösteren bir parçayla biter. Bu kitaplar N13 Harmonik Analiz, N12 Spektral Teori ve P4 Stokastik Süreçler'dir. Bu kitabın sonraki hiçbir kısmı bu parçaları kullanmaz.

## Nasıl okunmalı

İspatlar bu kitabın ana içeriğidir ve çoğu bir eşitsizliği ispatlar. Her ispatı elinizde bir kalemle okuyun ve her eşitsizliğe üç soru sorun.

Birincisi, ölçeklemeye uyuyor mu? $u(x)$ yerine $u(rx)$ koyun ve iki tarafın nasıl değiştiğine bakın. Bütün uzay üzerindeki bir eşitsizlik, ancak iki taraf da aynı çarpanla değişiyorsa bütün $u$'lar için geçerli olabilir. Bu test bir dakika sürer, üsleri sizin için bulur ve hataların çoğunu yakalar.

İkincisi, sabit neye bağlıdır? Metin “$C$ yalnızca $n$, $a_0$ ve $a_1$'e bağlıdır” diye yazar ve bu liste çoğu zaman teoremin bütün özüdür. Bölüm 6'nın sabiti katsayıların nasıl değiştiğine bağlıdır, Bölüm 9'un sabiti ise bağlı değildir. Bölüm 9'un doğrusal olmayan denklemler için kullanılabilmesinin, Bölüm 6'nın ise önce kullanılamamasının nedeni budur.

Üçüncüsü, $u$ hakkında ne varsayıldı? Zaten pürüzsüz olan bir fonksiyon için bir kestirime a priori kestirim denir. Bu kestirim, pürüzsüz bir çözümün var olduğunu söylemez. Metin, varlığın ondan nasıl çıktığını her zaman söyler.

Birkaç fonksiyon birçok bölümde geri gelir. Her yeni teoremi bunlar üzerinde deneyin.

- Birim yuvarda $|x|^{-a}$ kuvveti. $\mathbb{R}^3$'te enerjisi ancak ve ancak $a < 1/2$ ise sonludur.
- Birim diskte $\log\log(e/|x|)$ fonksiyonu. Enerjisi sonludur, fonksiyon ise sınırlı değildir.
- $|x| = r$, düzlemde 0'a uzaklık olmak üzere, $xy\log|x|$ fonksiyonu. Laplasyeni $4xy/r^2$'dir ve sınırlıdır, $u_{xy}$ ikinci türevi ise sınırlı değildir.
- İkinci levhanın $\sqrt{r}\,\cos\theta$ çözümü ve onun başka üslerle olan benzerleri.
- 0'sız $\mathbb{R}^n$ üzerinde $x/|x|$ alanı. Bölüm 12'de bir eliptik sistemi çözer ve 0'da sürekli değildir.

## Gösterim

$U$, $\mathbb{R}^n$'nin bir açık kümesi, $\partial U$ onun sınırı, $\nu$ dışa doğru birim normaldir. Her önerme $U$'nun sınırlı olup olmadığını söyler. $U' \Subset U$, $U'$'nün kapanışının kompakt olduğunu ve $U$'nun içinde kaldığını söyler. $B_r(x)$, yarıçapı $r$ ve merkezi $x$ olan açık yuvar, $B_r$ ise merkezi 0 olan yuvardır. $\omega_n$ birim yuvarın hacmi, $dS$ bir yüzey üzerindeki alan ölçüsüdür. $u$'nun $B_r(x)$ üzerindeki ortalaması $u_{x,r}$'dir.

$\nabla u$, $\partial_i u$ ve $\partial^\alpha u$ zayıf türevlerdir, $D^2 u$ ise ikinci türevlerin matrisidir. $W^{k,p}(U)$, $L^p(U)$'da olan ve mertebesi en çok $k$ olan zayıf türevleri $L^p(U)$'da olan fonksiyonların Sobolev uzayıdır ve $H^k(U) = W^{k,2}(U)$'dur. $W_0^{k,p}(U)$, test fonksiyonlarının onun içindeki kapanışıdır. $H_0^1(U)$, N9, Kısım 7.5'in $V(U)$ enerji uzayıdır, $H^{-1}(U)$ ise onun dual uzayıdır. $C^{k,\gamma}(\bar{U})$, $\gamma$ üssüyle Hölder sürekli olan $k$ türevi bulunan fonksiyonların uzayıdır. $p < n$ için Sobolev üssü $p^* = np/(n - p)$'dir, $p'$ ise $p$'nin eşlenik üssüdür.

İşaretler N9'dakilerdir. $\Delta$ ikinci türevlerin toplamıdır, $\Phi$ ise $-\Delta\Phi = \delta$ olan temel çözümdür. Bu kitabın operatörü iki biçimden birinde yazılır:
$$ Lu = -\operatorname{div}(A\nabla u) + b \cdot \nabla u + cu \qquad\text{ya da}\qquad Lu = -\sum_{i,j} a_{ij}\,\partial_{ij}u + b \cdot \nabla u + cu , $$
dolayısıyla $L = -\Delta$ modeldir ve özdeğerleri pozitiftir. Birinci biçime diverjans biçimi, ikincisine diverjans dışı biçim denir. Eliptiklik sabitleri, $0 < a_0 \le a_1$ olan $a_0$ ve $a_1$'dir: her noktada, bütün $\xi \in \mathbb{R}^n$ için $A\xi \cdot \xi \ge a_0|\xi|^2$ ve $|A\xi| \le a_1|\xi|$'dir. Birçok kitap bunlar için $\lambda$ ve $\Lambda$ yazar. Burada $\lambda$ bir özdeğerdir. $C$ harfi, satırdan satıra değişebilen bir sabittir.

Fourier dönüşümü, integralinde $e^{-2\pi i x \cdot \xi}$ ile, N8'dekidir. “N9, Kısım 7.5” gibi bir gönderme N9'un bir kısmını gösterir.

## Beş kesim

Bölüm 1 ve 2'den oluşan Kesim I uzayları kurar. Bölüm 1 zayıf türevleri ve bir açık küme üzerindeki Sobolev uzaylarını tanımlar ve bu uzayların fonksiyonlarına sınır değerleri verir. Bölüm 2 Sobolev, Morrey, Poincaré ve Trudinger eşitsizliklerini ve kompaktlık üzerine Rellich ve Kondrachov teoremini ispatlar. Bölüm 3 ve 4'ten oluşan Kesim II $L^2$'deki teoridir. Bölüm 3 zayıf çözümleri bulur ve onları sonlu elemanlarla hesaplar. Bölüm 4, çözümlerin verilerden iki türev fazlasına sahip olduğunu, bölgenin içinde ve pürüzsüz bir sınıra kadar, ispatlar ve bir köşenin ne yaptığını gösterir.

Bölüm 5-8'den oluşan Kesim III, katsayıları iyi olan denklemler hakkındadır. Bölüm 5'te maksimum ilkeleri ve hareketli düzlemler yöntemi vardır. Bölüm 6 Hölder uzaylarında Schauder kestirimlerini, Bölüm 7 ise $L^p$'de Calderón ve Zygmund kestirimlerini ispatlar. Bölüm 8 bunların hepsini özdeğer problemleri için, doğrusal olmayanlar için de, kullanır.

Bölüm 9 ve 10'dan oluşan Kesim IV, katsayılar üzerindeki, sınırları dışındaki bütün koşulları kaldırır. Bölüm 9 dönüm noktasını diverjans biçimindeki denklemler için ispatlar ve Hilbert'in 1900'de sorduğu bir soruyu cevaplar. Bölüm 10, aynı şeyi diverjans dışı biçim için yapan Krylov ve Safonov teoremini ispatlar. Bölüm 11 ve 12'den oluşan Kesim V, doğrusal olmayan denklemlere ve sistemlere geçer. Bölüm 11 minimal yüzey denklemini dışbükey bir bölge üzerinde Leray ve Schauder yöntemiyle çözer. Bölüm 12, De Giorgi'nin örneğiyle, dönüm noktasının sistemler için yanlış olduğunu gösterir ve bir çözümün küçük bir kümenin dışında yine de düzenli olduğunu ispatlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, ispatlarının kullandığı her kısmı içerir ve @fig:n11-chapter-graph resmini çizen program bunu kısım kısım kontrol eder.

- Dönüm noktası: Kısım 1.1-1.6, 2.1-2.6, 3.1, 3.2 ve 4.3. Sonraki kısımlardan iki önermeyi ispatlarıyla birlikte alın: Kısım 3.3'teki @prop:ewk-dual ve Kısım 5.4'teki @lem:emx-volume. Sonra Kısım 9.1-9.3'ü okuyun.
- N17 Varyasyonlar Hesabı'na giden yol: Bölüm 1-6, Kısım 7.1-7.3, 7.7 ve 7.8 ile Bölüm 9, 11 ve 12.
- N22 Evrim Denklemleri'ne giden yol: Bölüm 1-5 ile Kısım 6.1-6.7, 7.1-7.6 ve 8.1-8.4.
- C10 Sayısal KDD'ye giden yol: Bölüm 1-4 ile Kısım 5.1-5.5, 5.8 ve 5.9.
- C18 Sürekli Ortamlar Mekaniği ve Alanlar'a giden yol, G15 Karmaşık Geometri'ye giden yoldur da. Bölüm 1-6'yı ve Kısım 7.1-7.3, 7.7, 8.1-8.6 ve 9.1-9.6'yı okuyun. Sonra Bölüm 11'i ve Kısım 12.1-12.3'ü okuyun.
- Bir dönemlik ders: Bölüm 1-3 ile Kısım 4.1-4.6, 5.1-5.5, 6.1-6.7 ve 9.1-9.3. Bölüm 9'un geri kalanı proje olarak kullanılabilir.
