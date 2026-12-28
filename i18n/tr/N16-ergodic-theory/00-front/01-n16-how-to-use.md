---
title: "Bu kitap nasıl kullanılır"
source: content/N16-ergodic-theory/00-front/01-n16-how-to-use.md
source_hash: "26cac72a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1'den 9'a kadar olan sayılardan bazılarını, hiçbir üçü eşit aralıklı olmayacak biçimde seçin. 1, 2, 4, 8 ve 9 sayıları böyle bir seçimdir ve altı sayılı bir seçim yoktur. 1'den 27'ye kadar en büyük seçimde 11 sayı vardır. Demek ki en büyük oran $5/9$'dan $11/27$'ye düşer. Bu oran 0'a mı iner? Yoksa, ne kadar uzağa giderseniz gidin, belirli bir oranı, örneğin binde bir sayıyı koruyabilir misiniz?

Erdős ve Turán bu soruyu 1936'da üç terim için ve başka her terim sayısı için sordu. Cevap, oranın 0'a indiğidir. Bunu Roth 1953'te üç terim için, Szemerédi 1975'te her terim sayısı için ispatladı. Başka bir deyişle, pozitif bir oranı koruyan bir tam sayı kümesi, her uzunlukta eşit aralıklı diziler içerir.

1977'de Furstenberg, içinde hemen hemen hiç sayı geçmeyen bir ispat buldu. Kümeyi 0 ve 1 sembollerinin bir dizisi olarak yazın ve bu diziyi tekrar tekrar bir yer kaydırın. Artık hareket eden bir noktayı izliyorsunuz. Kümenin oranı, diziler uzayındaki bir $A$ bölgesinin büyüklüğüne dönüşür ve kaydırma hiçbir bölgenin büyüklüğünü değiştirmez. Nokta $a$, $a + n$ ve $a + 2n$ anlarında $A$'daysa küme eşit aralıklı üç sayı içerir. Böylece tam sayılarla ilgili bir soru artık hareketle ilgili bir sorudur: bir bölge, eşit zaman aralıklarıyla, birçok kez kendisine geri döner mi?

Bu, ergodik teoridir. Bir ölçüyü koruyan dönüşümleri inceler ve hemen hemen her yörüngenin uzun bir süre sonra ne yaptığını sorar. Bu kitabın dönüm noktası, Furstenberg'in çoklu tekrarlama teoremidir; Szemerédi teoremi de onun sonucudur.

Aynı teori başka türden soruları da cevaplar. Bir gerçek sayı alın ve onu sürekli kesir olarak yazın. 1 basamağı ne sıklıkta gelir? $\pi$'nin 3'ten sonraki ilk 1000 basamağı arasında oranı 0.413'tür ve hemen hemen her sayı için bu oran $\log_2(4/3) = 0.4150\ldots$ değerine yakınsar. Hilesiz bir madenî para ve üç yüzlü hilesiz bir zar alın ve her birini sonsuza kadar atın. Her anda aynı kuralla çalışan, her sembole karşılık bir sembol veren ve bu rastgele dizilerden birini kayıpsız olarak ötekine çeviren bir kod var mıdır? Yoktur ve bunu tek bir sayı, entropi, ispatlar. Bu cevaplara giden yol, bu kitabın içinden geçen yoldur ve @fig:n16-chapter-graph bu yolu gösterir.

::: figure fig:n16-chapter-graph {fig=n16-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla ve beş kesim için çizilmiş çerçeveler içinde. Gölgeli Bölüm 1-4, 10 ve 11 dönüm noktasına götürür. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine bir ok yoluyla ulaşan bölümleri de kullanır. Bir bölüm, kullandığı bir bölümün çoğu zaman yalnızca birkaç kısmını kullanır. Örneğin Bölüm 10'un dönüm noktası için gereken kısımları Bölüm 5-9'dan hiçbir şey kullanmaz. Yalnızca başka hiçbir ok yolunun vermediği oklar çizilmiştir.
:::

## Neden okunmalı

Çoğu dönüşüm için hiçbir formül bir milyon adım sonraki noktayı vermez ve bir bilgisayar birkaç düzine adım sonra noktayı kaybeder. Ama bir yörünge boyunca alınan ortalamalar çoğu zaman basittir. Hemen hemen her başlangıç noktası için, yörüngenin bir bölgede geçirdiği zamanın oranı bir limite yakınsar. Sistem ergodikse bu limit hemen hemen her başlangıç noktası için aynıdır. Bu, Birkhoff'un noktasal ergodik teoremidir. Güçlü büyük sayılar yasası onun bir hâlidir.

Sorunun böyle değiştirilmesi, teoriyi mekanikten çok uzakta da kullanışlı kılar. Bir rastgele değişkenler dizisi, bir sayının basamakları, bir metin ve bir tam sayı kümesi, hepsi bir kaydırmanın yörüngeleridir. Böylece ortalamalar üzerine tek bir teorem, bunların her biri üzerine bir teorem verir.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir ölçüyü koruyan bir sistemi tanımak ve bir aralığın bir dönüşümünün değişmez yoğunluğunu bulmak;
- hemen hemen her yörüngenin neden geri döndüğünü açıklamak ve ortalama dönüş zamanını hesaplamak;
- ortalama ve noktasal ergodik teoremleri ispatlamak ve bunları sayılar, rastgele diziler ve matris çarpımları için kullanmak;
- dönmelerin, kaydırmaların ve simidin otomorfizmalarının ergodik, zayıf karıştırıcı ya da karıştırıcı olup olmadığına karar vermek;
- bir sürekli kesrin basamaklarının istatistiklerini bulmak;
- bir sistemin ergodik özelliklerini tek bir üniter operatörün spektrumundan okumak;
- bir sistemin entropisini hesaplamak ve iki sistemin farklı olduğunu göstermek için kullanmak;
- bir sistemi ergodik parçalara ayırmak ve bu parçalar üzerindeki ölçülerle çalışmak;
- Szemerédi teoremini dinamikle ispatlamak;
- hangi grupların ortalamalara izin verdiğini söylemek ve bu gruplar için ergodik teoremler ispatlamak.

## Bu kitap kimler için

Kitap, N7 Fonksiyonel Analiz, N10 Dinamik Sistemler ve P3 Olasılık Teorisi kitaplarını bitirmiş, lisansüstü programının birinci yılındaki öğrenciler içindir. Kendi kendine öğrenen yetişkinler için de yazılmıştır. N27 Pürüzsüz Dinamik Sistemler ve D8 Toplamsal Kombinatorik bu kitabı kullanır. Altı araştırma cildi de onu kullanır: Borel kombinatoriği üzerine F17, noktasal yakınsaklık üzerine N37, ergodik Ramsey teorisi üzerine N43, von Neumann cebirleri üzerine N45, rastgele Schrödinger operatörleri üzerine N47 ve homojen dinamik üzerine X8.

Karmaşık analize, diferansiyel geometriye ya da doğru üzerindeki Fourier dönüşümlerine ihtiyacınız yok. Önceki kitapların şu parçalarına ihtiyacınız var.

- N10'dan: onun bu kitaba giden yolu, Bölüm 1, 6, 8, 10 ve 11. En çok çemberin dönmeleri, kaydırmalar, topolojik entropi ve tek türlü ergodiklik kullanılır. Kısım 12.3'te, alanı koruyan bir dönüşüm için tekrarlama teoremi vardır.
- N7'den: Bölüm 1-5 ve 7 ile Kısım 8.2, 10.2 ve 10.5. En çok izdüşümler, Alaoglu teoremi, uç noktalar ve kompakt öz-eşlenik operatörler kullanılır.
- P3'ten: onun bu kitaba giden yolu, Bölüm 1-4 ve 9-12. En çok 0-1 yasaları, koşullu beklenen değer ve martingaller kullanılır. Prokhorov teoremi, dağılımlar arasındaki uzaklıklar ve göreli entropi üzerine olan Kısım 5.5, 5.7 ve 8.6 da gerekir. Bir örnek, Bölüm 13'ün Brown hareketini kullanır.
- N6'dan: Bölüm 1-9 ve 12 ile Kısım 10.2, 10.4 ve 11.3. Bunlar ölçüleri ve görüntülerini, integralleri, çarpım ölçülerini, $L^p$ uzaylarını, yoğunlukları ve $C(X)$ üzerine Riesz teoremini verir.
- N3'ten: Baire teoremi ile Stone ve Weierstrass teoremi.
- A2'den: Zorn lemması ile Perron ve Frobenius teoremi. G1'den: Tychonoff teoremi. A1'den: sonlu sayıda durumu olan Markov zincirleri.

Bu kitabın kapanışı, doğrudan ya da yukarıdaki kitaplar aracılığıyla ihtiyaç duyduğu bütün kitapların kümesidir. Bu kapanışta D1, F1, F3, N1, N2, N4 ve P1 ile okul ciltleri de vardır. Önce @sec:n16-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmı belirtir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir resim ve bölümün çözdüğü bir problem. Kural olarak problem, bir dönüşümle ya da bir diziyle yapılan ve bir bilgisayarın yapabileceği bir deneydir.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Kısımlarda tanımlar, tam ispatlı teoremler ve çözülmüş örnekler vardır. Metin her teorem için dönüşümün tersinir olması gerekip gerekmediğini ve sistemin ergodik olması gerekip gerekmediğini söyler. Uzun bir ispat, kelimelerle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılabilecek bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler arasında bir noktanın ikiye katlama dönüşümü altındaki kesin yörüngesi, bir metnin dönüş zamanlarından bulunan entropisi ve 1'den $N$'ye kadar olan sayıların, eşit aralıklı üç sayı içermeyen en büyük alt kümesi vardır. Programlar, kitabın kaynağındaki `examples/N16` klasöründedir ve sayılarını kontrol eden testler içerir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de ölçü koruyan dönüşümler ve ergodik dönüşümler, Poincaré tekrarlama teoremi, ortalama ergodik teorem ve Roth teoremi vardır. Orada noktasal ergodik teorem, karıştırma ve bir ölçünün entropisini bulamadık, dolayısıyla bu kitabın teoremlerinin çoğu hâlâ formal bir ispat beklemektedir. Her bölümde Lean ile tek bir alıştırma vardır. Lean'in nasıl okunacağını F1, Kısım 1.6'dan başlayarak öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmın birlikte kullanımını gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları başka araçlar ya da kendilerine ait bir kitap gerektirir. Host ve Kra'nın yakınsaklık teoremi ile ılımlı Følner dizileri için Lindenstrauss teoremi bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Bölüm 9, Sinai ve Ornstein teoremlerini, kaynağıyla birlikte ifade edilen tek bir lemmadan ispatlar. Bölüm 5, 6, 8, 9, 11 ve 12, başlığı “Bağlantı” ile başlayan bir kısımla biter. Bu kısım, bölümün başka kitaplarla nerede buluştuğunu gösterir: N10, P3, T1 Temel Sayı Teorisi, D5 Kodlama Teorisi, N43 ve A3 Gruplar. Bu kitabın hiçbir sonraki kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okunmalı

İspatlar bu kitabın ana içeriğidir. Her ispatı elinizde bir kalemle okuyun ve her teoreme üç soru sorun.

Birincisi, “hemen hemen her” neyi dışarıda bırakır? Bu kelimeler ölçüsü 0 olan bir istisnalar kümesine izin verir ve bu küme başka bakımlardan çoğu zaman büyüktür. İkiye katlama dönüşümünün periyodik noktalarının kümesi yoğundur ve hemen hemen her yörünge boyunca alınan ortalamalar bu noktalar hakkında hiçbir şey söylemez. Bu türden her teorem için bir istisna bulun.

İkincisi, teorem ergodik bir sistem gerektirir mi? Bir uzayın, dönüşümün birbirinden ayrı tuttuğu iki parçası varsa ortalamaların iki limiti vardır. Her ifadeyi böyle bir sistemde test edin. Bu, bir sabitin yerine nerede bir koşullu beklenen değer konması gerektiğini hemen gösterir.

Üçüncüsü, bir bilgisayar ne gösterir? Kayan noktalı bir yörünge, dönüşümün bir yörüngesi değildir ve bir milyon adım bir limit değildir. Bu kitabın programları yapabildikleri yerde kesin tam sayılar kullanır ve metin her tablo için tablonun neyi gösteremeyeceğini söyler.

Dört sistem hemen hemen her bölümde geri gelir. Her yeni özelliği bunların üzerinde test edin.

- $\alpha$ irrasyonel olmak üzere çemberin $x \mapsto x + \alpha$ dönmesi. Ergodiktir, her uzaklığı korur ve hiçbir zaman karıştırmaz.
- $[0, 1)$ üzerinde $x \mapsto 2x \bmod 1$ ikiye katlama dönüşümü; bu, ikili basamaklar üzerindeki kaydırmadır. Tersinir değildir.
- Bernoulli kaydırması; bu, hareket eden tek bir nokta olarak görülen, bağımsız rastgele sembollerden oluşan bir dizidir.
- $\mathbb{T}^2$ simidi üzerinde, satırları $(2, 1)$ ve $(1, 1)$ olan matrisin verdiği kedi dönüşümü. Tersinirdir ve karıştırır.

## Gösterim

Bir sistem $(X, \mathcal{B}, \mu, T)$'dir: bir küme, bir σ-cebir, bir olasılık ölçüsü ve $X$'ten $X$'e giden, her $A \in \mathcal{B}$ için $\mu(T^{-1}A) = \mu(A)$ olan ölçülebilir bir $T$ dönüşümü. $T^{-n}A$ kümesi, $T^n x \in A$ olan $x$ noktalarından oluşur ve $T$'nin tersi olmasa da anlamlıdır. N10'da bir dönüşüm $f$, bir fonksiyon $\varphi$'dir. Burada bir dönüşüm $T$'dir; $f$ ve $g$ ise $X$ üzerindeki fonksiyonlardır. $\mu$'nün bir dönüşüm altındaki görüntüsü $T_*\mu$'dür.

$\mathbb{T}$ çemberi $\mathbb{R}/\mathbb{Z}$'dir, dolayısıyla dalgaları, $n$ tam sayı olmak üzere $e^{2\pi inx}$'tir. Çember, $[0, 1)$ ve $\mathbb{T}^d$ simidi üzerindeki Lebesgue ölçüsü $m$'dir. Kaydırma $\sigma$'dır ve $\Sigma_k$, $k$ sembolün dizilerinin uzayıdır.

Bir fonksiyonun bir yörünge boyunca ortalamaları şunlardır:
$$ A_N f(x) = \frac{1}{N}\sum_{n = 0}^{N - 1} f(T^n x) , $$
$U_T f$ ise $f \circ T$ fonksiyonudur. Değişmez kümelerin σ-cebiri $\mathcal{I}$'dır. $f$'nin bir $\mathcal{A}$ σ-cebiri verildiğindeki koşullu beklenen değeri $E(f \mid \mathcal{A})$'dır; P3 bunu $\mathbb{E}[f \mid \mathcal{A}]$ olarak yazar.

Bir sistemin entropisi $h_\mu(T)$'dir ve $h(T)$, N10'un topolojik entropisidir. Bütün logaritmalar doğaldır ve “bit” kelimesi bir logaritmanın tabanının 2 olduğunu söyler. Bir $E$ tam sayı kümesinin üst yoğunluğu $\bar{d}(E)$'dir. “N7, Kısım 7.5” gibi bir gönderme N7'nin bir kısmını gösterir.

## Beş kesim

Bölüm 1-3'ten oluşan Kesim I'de sistemler ve ortalamalar vardır. Bölüm 1 sistemleri tanımlar, örnekleri kurar ve ergodik bir sistemin ne olduğunu söyler. Bölüm 2 hemen hemen her noktanın geri döndüğünü ispatlar ve bunun ne kadar sürdüğünü bulur. Ayrıca boyamalar üzerine, Bölüm 11'in ihtiyaç duyduğu van der Waerden teoremini ispatlar. Bölüm 3 ortalama ve noktasal ergodik teoremleri ispatlar.

Bölüm 4-6'dan oluşan Kesim II örneklerde daha derine iner. Bölüm 4 sistemleri karıştırma biçimlerine göre sıralar. Bölüm 5 sürekli bir dönüşüm alıp onun bütün değişmez ölçülerini bir arada inceler ve Weyl'in polinomlar üzerine teoremini ispatlar. Bölüm 6, buraya kadarki her şeyi sürekli kesirlerin basamaklarına uygular.

Bölüm 7-9'dan oluşan Kesim III, iki sistemin ne zaman aynı olduğunu sorar. Bölüm 7 bir sisteme üniter bir operatör bağlar ve onun spektrumunu okur. Bölüm 8 entropiyi tanımlar ve hesaplar. Bölüm 9 Ornstein teoremini ispatlar: sonlu sayıda sembolü olan iki Bernoulli kaydırması ancak ve ancak entropileri aynıysa aynı sistemdir.

Bölüm 10 ve 11'den oluşan Kesim IV bir sistemi parçalarına ayırır. Bölüm 10 onu ergodik parçalara ayırır ve bir çarpanın lifleri üzerindeki ölçüleri kurar. Bölüm 11, bütün sisteme ulaşana kadar çarpandan çarpana tırmanır ve böylece dönüm noktasını ispatlar.

Bölüm 12'den oluşan Kesim V, $\mathbb{Z}$ zamanının yerine bir grup koyar. Ortalamaların anlamlı olduğu grupları bulur ve bunlar için ergodik teoremler ispatlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarındaki tanımların ve ispatların kullandığı her kısmı içerir ve @fig:n16-chapter-graph resmini çizen program bunu kısım kısım kontrol eder. Bazı uyarılar ve örnekler yolun dışındaki bir sonucu da anar. Bunları atlayabilirsiniz.

- Dönüm noktası: Kısım 1.1-1.4, 1.6-1.8, 2.6, 3.1, 3.2, 3.4, 3.5, 3.7 ve 4.1-4.6. Sonra Kısım 10.1-10.4, 10.6, 10.8, 11.1-11.3 ve 11.5-11.8'i okuyun.
- Sayılar: Kısım 1.1-1.8, 2.2, 2.5, 3.1-3.6, 4.1-4.5 ve 5.1-5.6 ile Bölüm 6.
- Entropi: Kısım 1.1-1.8, 2.2, 2.3, 3.1, 3.2, 3.4-3.7 ve 4.1-4.6. Sonra Kısım 5.2, 6.1-6.4 ve 7.2 ile Bölüm 8 ve 9'u okuyun.
- N27 Pürüzsüz Dinamik Sistemler'e giden yol: Bölüm 1-6 ve 8 ile Kısım 10.1-10.5.
- N43 Ergodik Ramsey Teorisi'ne giden yol: dönüm noktası, Kısım 5.1-5.6 ve 7.1-7.7, Bölüm 11'in geri kalanı ve Bölüm 12.
- N37'ye giden yol: Bölüm 1 ve 3 ile Kısım 2.2, 2.5, 4.1-4.5, 5.1-5.6 ve 7.1-7.5. Sonra Kısım 12.1-12.3, 12.6 ve 12.7'yi okuyun.
- N45'e giden yol: Bölüm 1, 3, 4, 7, 10 ve 12 ile Kısım 2.2, 2.5, 5.1-5.7, 8.1-8.4 ve 9.1-9.5.
- N47'ye giden yol: Bölüm 1 ve 3 ile Kısım 2.2, 2.5, 4.1-4.5, 5.1-5.4 ve 7.1-7.5.
- Bir dönemlik ders: Bölüm 1 ile Kısım 2.1-2.5, 3.1-3.7, 4.1-4.5, 5.1-5.6 ve 8.1-8.5. Bölüm 6 proje olarak kullanılabilir.
