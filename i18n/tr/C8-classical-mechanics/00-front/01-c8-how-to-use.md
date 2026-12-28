---
title: "Bu kitap nasıl kullanılır"
source: content/C8-classical-mechanics/00-front/01-c8-how-to-use.md
source_hash: "0a586d98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kütlesi $M$ olan bir yıldızdan 1 uzaklıkta, yıldıza giden doğruya dik açıyla, 1.2 hızıyla bir taş atın; birimler $GM = 1$ olacak biçimde seçilsin. Taş kurtulup gitmez. Enerjisi $1.2^2/2 - 1 = -0.28$'dir, dolayısıyla odaklarından birinde yıldızın bulunduğu bir elips üzerinde hareket eder. Elipsin yarı asal ekseni 1.785714, dış merkezliği 0.44'tür ve taş 14.9933 süre sonra geri döner. Neden bir elips ve yörünge neden kapanır? N4 hareket denklemlerini integralleyebilir ve sayılar birçok basamağa kadar elipsle uyuşur. Nedenini söyleyemez. Bu kitap, denklemlerin geometrisiyle cevap verir. Hareket yasaları manifoldlar üzerinde denklemlerdir, bir simetri korunan bir büyüklük verir ve yeterli sayıda korunan büyüklük hareketi bir tor üzerinde kalmaya zorlar; hareket orada düzenlidir. @fig:c8-chapter-graph, kitabın on bir bölümünü ve bölümlerin birbirine nasıl bağlı olduğunu gösteriyor.

::: figure fig:c8-chapter-graph {fig=c8-front-chapter-graph width=0.95}
Bu kitabın dört kesimdeki on bir bölümü, kısa başlıklarıyla. Her kesimin kutuları aynı renktedir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine düz çizgili oklardan oluşan bir yolla ulaşan her bölümü de kullanır. Kesikli bir okun gerisinden yalnızca adı geçen kısımların kullandıkları gerekir. Kesikli bir ok, yalnızca bazı kısımların kullanıldığını söyler. Bölüm 9, Kısım 8.1-8.3'ü; Bölüm 10 da Kısım 9.1-9.4'ü kullanır. Bölüm 9, Bölüm 1 ve 3'ü de kullanır.
:::

## Neden okunmalı

Klasik mekanik, matematiksel fiziğin en eski parçasıdır ve hâlâ yeni matematiğin bir kaynağıdır. Newton yasaları noktaların hareketini diferansiyel denklemler olarak verir. Lagrange bu denklemleri, kısıtlara uyan keyfî koordinatlarda, Hamilton ise hızların yerine momentumlarla yazdı. G4'ün dilinde Lagrange denklemleri, konumlar manifoldunun $TQ$ teğet demeti üzerinde yaşar. Hamilton denklemleri ise $T^*Q$ kotanjant demeti üzerindeki bir Hamilton vektör alanının akışıdır. Her adım yapının daha fazlasını görünür kılar. Sistemin bir simetrisi, Noether teoremi gereğince, korunan bir büyüklük verir. Poisson parantezleri sıfır olan korunan büyüklükler, bu kitabın dönüm noktası olan Liouville-Arnold teoremi gereğince, faz uzayını torlara böler. Her tor üzerinde hareket yarı periyodiktir. KAM teoreminin söylediği gibi, sistemdeki küçük bir değişiklik bazı torları yok eder, çoğunu ise korur. Böylece aynı kanonik form, bazı hareketlerin neden düzenli olduğunu, başkalarının ise neden olmadığını açıklar.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir noktalar sistemi için Newton denklemlerini yazmak, momentumun, açısal momentumun ve enerjinin korunum yasalarını ispatlamak ve Kepler problemini Runge-Lenz vektörüyle çözmek;
- kısıtlı bir sistemin konfigürasyon uzayını bir $Q$ manifoldu olarak kurmak, Lagranjiyenini $TQ$ üzerinde yazmak ve Lagrange denklemlerini d'Alembert ilkesinden türetmek;
- Euler-Lagrange denklemini türetmek, Hamilton ilkesini ve Maupertuis ilkesini kullanmak ve serbest hareketi bir metriğin en kısa yolları boyunca hareket olarak okumak;
- kararlı bir denge noktasının yakınında bir sistemin normal modlarını ve frekanslarını bulmak ve parametrik rezonansı Floquet iziyle test etmek;
- tek parametreli bir simetrinin Noether teoremi gereğince verdiği integrali bulmak ve bir Lie grubu etkisinin momentum dönüşümünü hesaplamak;
- bir katı cismin Euler denklemlerini yazmak, polhodlarını çizmek ve hangi durağan dönmelerin kararlı olduğunu ispatlamak;
- Legendre dönüşümüyle bir Lagranjiyenden bir Hamilton fonksiyonuna geçmek, Hamilton denklemlerini bir Hamilton vektör alanı olarak yazmak ve Liouville teoremi ile Poincaré geri dönüş teoremini ispatlamak;
- Poisson parantezlerini hesaplamak, bir değişken değiştirmenin kanonik olup olmadığını test etmek ve simplektik integratörlerin enerji hatasını neden sınırlı tuttuğunu açıklamak;
- Hamilton-Jacobi denklemini değişkenlere ayırmayla çözmek ve Kepler problemini ikinci kez çözmek;
- Liouville-Arnold teoremini ispatlamak ve osilatörün, sarkacın ve Kepler probleminin etki-açı değişkenlerini hesaplamak;
- ortalama alma ilkesini kullanmak, küçük bölenleri açıklamak, KAM teoremini ifade etmek ve darbeli rotorun faz portrelerini okumak.

## Bu kitap kimler için

Kitap, N4 Adi Diferansiyel Denklemler ve G4 Manifoldlar kitaplarını bitirmiş, üniversitenin dördüncü yılındaki öğrenciler içindir. Fizik okumuş olmanız gerekmez. Bölüm 1, bir N4 sistemi olarak yazılmış Newton denklemlerinden başlar. Kitap, kendi başına öğrenen yetişkinler için de yazılmıştır. Arkadaşlarınızla ya da bir sınıfla çalışabilir, programları birlikte çalıştırıp sayıları karşılaştırabilirsiniz. C14 Kuantum Mekaniği ve C18 Sürekli Ortamlar Mekaniği ve Alanlar bu kitaptan başlar; G16 Simplektik Geometri okurları da çoğu zaman önce bu kitabı okur.

N4'ten Bölüm 1-5 ve 9-12 gerekir. Bunlarda bir otonom sistemin akışı, yörüngeleri ve ilk integralleri, başlangıç değerine pürüzsüz bağımlılık ve Liouville formülü vardır. Düzlemdeki doğrusal sistemler, Floquet teorisi ve Hill denklemi de bunlardadır. Sonraki bölümlerde bir denge noktasında doğrusallaştırma, Lyapunov kararlılığı, $\mathbb{R}^{2m}$'deki Hamilton sistemleri, düzlemdeki korunumlu sistemler, periyodik yörüngeler ve Poincaré dönüşümü vardır.

G4'ten Bölüm 1-3, 5 ve 7-12 gerekir. Bunlarda, $SO(3)$ örneğiyle birlikte manifoldlar ve regüler seviye kümeleri ile teğet demet ve kotanjant demet vardır. Vektör alanları, akışlar ve Lie parantezi, Riemann metrikleri ve Lie türevi de bunlardadır. Son olarak Cartan formülüyle birlikte diferansiyel formlar, bir kotanjant demetin kanonik simplektik formu, Stokes teoremi, de Rham kohomolojisi, Frobenius teoremi ve Lie grupları gelir.

Bu kitabın kapanışında A1, A2, F1, F3, G1, N1, N2, N3 ve okul ciltleri de vardır. N2'den Lagrange çarpanları, korunumlu alanlar, ikinci türev testi, kütle merkezi ve eylemsizlik momenti gerekir. A1'den vektörel çarpım, spektral teorem ve Rayleigh bölümü gerekir. A2'den alterne bir formun simplektik tabanları gerekir. N10 Dinamik Sistemler, G3 Eğriler ve Yüzeyler ve C1 Sayısal Analiz kapanışta değildir. Birçok okur bunlarla karşılaşmıştır ve Bölüm 3, 7, 8 ve 11, bunlara bağlantı kuran birer kısımla biter. Bu bağlantı kısımlarını atlayabilirsiniz. Önce @sec:c8-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten N4, G4, N2, A1 ya da A2 kısmının adını verir. @sec:c8-recall, kitabın önceki ciltlerden hatırlattıklarını listeler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Örnek sistemlerden biri hakkında bir resim ve bir açılış sorusu; örneğin orta ekseni etrafında döndürülerek atılan bir kitabın neden takla attığı. Bölüm, bir teorem ifade etmeden önce o sistem üzerinde bir cevap hesaplar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım tanımlar, tam ispatlı teoremler ve çözümlü örnekler verir. Uzun bir ispat, numaralı adımlarla verilen planıyla başlar ve ispat bu planı izler.
5. Programlar. Her bölümün, kitabın kaynağındaki `examples/C8` klasöründe, Go dilinde, kendisini kontrol eden testleri olan bir paketi vardır. Her bölümde ayrıca, her birini bir programın çizdiği 9 ya da 10 resim vardır.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdiven üzerinde on sekiz alıştırma; Bölüm 10'da yirmi. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmın birlikte kullanımını gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden alınmıştır. Bir alıştırma bölümün programıyla hesap yapmanızı, bir alıştırma da Lean ile bir ispat yazmanızı ister. Her alıştırmanın bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız ifade edilir, çünkü ispatları bu kitabın içerebileceğinden fazlasını gerektirir. Bölüm 8'deki Darboux teoremi ve Bölüm 11'deki KAM teoremi bunların arasındadır. Bölüm 8, Darboux teoreminin doğrusal ve düzlemsel durumlarını ispatlar. Metin bu teoremlerin her birini işaretler, ispatının nerede bulunacağını söyler ve teoremi bir örnek sistem üzerinde kontrol eder.

Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean kütüphanesi Mathlib'de simplektik matris grubu, diferansiyel denklemlerin akışları, manifoldlar üzerinde integral eğrileri ve Lie parantezleri, Lie grupları ve bir ölçüyü koruyan dönüşümler için Poincaré geri dönüşü vardır. Lagrange ya da Hamilton mekaniği, simplektik bir manifold üzerindeki fonksiyonların Poisson parantezi, Noether teoremi ve Liouville-Arnold teoremi yoktur. Bu yüzden bu kitabın Lean alıştırmaları matrislerle, türevlerle ve integrallerle çalışır.

## Nasıl okunmalı

İspatlar bu kitabın ana içeriğidir. Her ispatı elinizde bir kalemle okuyun. Bir teoremin ispatını okumadan önce, teoremin örnek sistemlerden biri üzerinde ne söylediğini elle ya da bölümün programıyla hesaplayın. İspatı okuduktan sonra kitabı kapatın ve onu kendi sözlerinizle yeniden yazın.

Kitap dört kurala uyar.

- Kitap boyunca aynı sistemler izlenir ve her bölüm onlarla bir teoremle karşılaşmadan önce karşılaşır. Bunlar $H = p^2/2 - \cos q$ sarkacı, harmonik osilatör, yukarıdaki Kepler yörüngesi, çift sarkaç, serbest katı cisim ve küresel sarkaçtır. @sec:c8-recall bunların her birini betimler. Bölüm 4 bir kütle zincirini ve karbondioksitin doğrusal bir modelini, Bölüm 11 ise darbeli rotoru ekler.
- Her soyut adımdan önce hesaplanmış bir hareket ya da bir resim gelir. Her tanım önce örnek sistemlerden biri üzerinde görülür ve her teoremin ardından bunlardan biri üzerinde bir kontrol gelir.
- Metnin yazdığı her sayıyı bir Go programı yeniden hesaplar, dolayısıyla siz de yeniden hesaplayabilirsiniz.
- Her bölümde, her birini `figs/C8` klasöründeki bir programın çizdiği 9 ya da 10 resim vardır. Her resim programı, resmin gösterdiği bir olguyu kontrol eder; örneğin korunan bir büyüklüğü, bir periyodu, bir alanı ya da bir frekansı.

Kitabın bazı sayılarını şimdi kontrol edebilirsiniz. Yukarıdaki Kepler yörüngesinin yıldıza en küçük uzaklığı 1, en büyük uzaklığı 2.571429'dur. Genliği $\pi/2$ olan sarkacın periyodu 7.416299'dur; doğrusal osilatörünki ise $2\pi = 6.283185$'tir. Kütleleri ve uzunlukları eşit olan ve $g/l = 1$ koşulunu sağlayan çift sarkacın normal frekansları 0.765367 ve 1.847759'dur; bunlar $\nu^2 = 2 \mp \sqrt{2}$ denkleminin kökleridir. Ayırıcı eğrisi üzerindeki sarkacın etkisi $8/\pi = 2.546479$'dur.

Bir bölümün programını, küçük bir durumu elle çözdükten sonra çalıştırın. Sonra sayılarınızı programınkilerle karşılaştırın. Sabit olması gereken bir enerji kayıyorsa ya adım fazla büyüktür ya da denklemler yanlıştır.

## Gösterim

$Q$, $n$ boyutlu konfigürasyon manifoldudur ve yerel koordinatları $q = (q^1, \dots, q^n)$'dir. $TQ$, $v = q'$ hızlarıyla onun teğet demeti; $T^*Q$ ise $p = (p_1, \dots, p_n)$ momentumlarıyla kotanjant demetidir. $L(q, v, t)$ bir Lagranjiyen, $H(q, p, t)$ bir Hamilton fonksiyonudur. $E$ enerji, $T$ kinetik enerji ve $U$ potansiyel enerjidir; N4 potansiyel enerjiyi $V$ ile yazar. $M$ açısal momentum vektörü, $A$ Runge-Lenz vektörü ve $m$ bir kütledir. Legendre dönüşümü $FL \colon TQ \to T^*Q$'dur.

Totolojik form $\lambda = \sum p_i \, dq^i$, simplektik form da G4, Kısım 8.8'deki gibi $\omega = -d\lambda = \sum dq^i \wedge dp_i$'dir. $X_H$ Hamilton vektör alanını $i_{X_H} \omega = dH$ belirler. Bu, $q' = \partial H/\partial p$ ve $p' = -\partial H/\partial q$ verir; işaret N4'ünkidir. $J$ matrisinin blokları, A2'deki $J_m$ gibi, birinci satırda $0, I$ ve ikinci satırda $-I, 0$'dır. Poisson parantezi şudur:
$$\{f, g\} = \sum_{i=1}^n \left( \frac{\partial f}{\partial q^i} \frac{\partial g}{\partial p_i} - \frac{\partial f}{\partial p_i} \frac{\partial g}{\partial q^i} \right).$$
Demek ki bir hareket boyunca $df/dt = \{f, H\}$, alanlar için de $[X_f, X_g] = -X_{\{f, g\}}$ olur.

Bir alanın akışı N4'teki gibi $\varphi_t$'dir; G4 $\theta_t$ yazar. $R(t)$ bir dönme, $\mathbb{I}$ asal momentleri $I_1$, $I_2$, $I_3$ olan eylemsizlik tensörü, $\Omega$ cisimdeki açısal hızdır. Bölüm 10 ve 11'de $I = (I_1, \dots, I_n)$ etki değişkenleri, $\varphi$ açı değişkenleri ve $\nu(I)$ frekans vektörüdür. Yalın $\omega$ simgesi her zaman simplektik formu gösterir, bu yüzden frekanslar $\nu$ ile yazılır. $S$ bir üreteç fonksiyon ya da Hamilton-Jacobi fonksiyonudur. “G4, Teorem 8.8” gibi bir gönderme G4'ün bir sonucunu gösterir.

## Dört kesim

Bölüm 1-3'ten oluşan Kesim I, Newton ve Lagrange mekaniğidir. Bölüm 1 Newton denklemlerini bir N4 sistemi olarak yazar, korunum yasalarını ispatlar ve iki cisim problemini ve Kepler problemini, Runge-Lenz vektörüyle ve Kepler denklemiyle birlikte, çözer. Bölüm 2 kısıtlı bir sistemin konumlarını bir $Q$ manifoldu yapar, Lagrange denklemlerini $TQ$ üzerinde d'Alembert ilkesinden türetir ve dönen çerçeveleri ve manyetik kuvvetleri ele alır. Bölüm 3 Euler-Lagrange denklemini birinci varyasyondan türetir, Hamilton ilkesini ispatlar ve Maupertuis ilkesinin söylediği gibi serbest hareketin uzunluğu durağan kıldığını gösterir.

Bölüm 4-6'dan oluşan Kesim II, salınımlar, simetri ve katı cisimler hakkındadır. Bölüm 4 kararlı bir denge noktasının yakınındaki normal modları bulur ve zorlanmış salınımları ve parametrik rezonansı ele alır. Bölüm 5 Noether teoremini $Q$ üzerindeki Lie grubu etkileri için ispatlar, momentum dönüşümlerini kurar ve bir sistemi bir döngüsel koordinatla indirger. Bölüm 6 bir katı cismi $SO(3)$ üzerine yerleştirir, Euler denklemlerini ispatlar, Euler-Poinsot hareketini çözer ve simetrik ağır topacı ele alır.

Bölüm 7-9'dan oluşan Kesim III, Hamilton mekaniğidir. Bölüm 7 Legendre dönüşümüyle $T^*Q$'ya geçer, Hamilton denklemlerini kanonik formla yazar ve Liouville teoremini ve Poincaré geri dönüş teoremini ispatlar. Bölüm 8 kanonik dönüşümleri ve Poisson parantezlerini inceler, Darboux teoremini ifade eder ve simplektik integratörler kurar. Bölüm 9 üreteç fonksiyonlar kurar, Hamilton-Jacobi denklemini değişkenlere ayırmayla çözer ve Kepler problemini ve iki sabit merkez problemini ele alır.

Bölüm 10 ve 11'den oluşan Kesim IV, integrallenebilir sistemler ve pertürbasyonlar hakkındadır. Bölüm 10, kitabın dönüm noktası olan Liouville-Arnold teoremini ispatlar ve osilatör, sarkaç ve Kepler problemi için etki-açı değişkenlerini kurar. Bölüm 11 ortalama almayı ve adyabatik değişmezleri ele alır, küçük bölenleri açıklar, KAM teoremini ifade eder ve darbeli rotoru inceler.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri bir grup sonraki kitaba götürür. @fig:c8-chapter-graph resminin programı, her yolun, bölümlerinin kullandığı her bölümü içerdiğini kontrol eder.

- Her okur için çekirdek: Bölüm 1-3.
- Lagrange yolu: çekirdek, sonra Bölüm 4, 5 ve 6.
- Hamilton yolu: Bölüm 1 ve 2, Kısım 3.1-3.3, Bölüm 7, Kısım 8.1-8.3 ve 9.1-9.4 ve Bölüm 10. Kısım 9.3'ten önce, Kısım 3.4'teki etki tanımını ve Kısım 3.7'deki indirgenmiş etki tanımını okuyun.
- Dönüm noktasına giden yol: Bölüm 1, 2, 3, 5, 7 ve 8, Kısım 9.1-9.4 ve Bölüm 10. Kısım 8.4, Bölüm 5'in momentum dönüşümünü kullanır.
- C14 Kuantum Mekaniği'ne giden yol: dönüm noktasına giden yolun aynısı. C14; Hamilton fonksiyonunu, Poisson parantezlerini, $SO(3)$'ün momentum dönüşümünü ve etki değişkenlerini kullanır.
- C18 Sürekli Ortamlar Mekaniği ve Alanlar'a giden yol: Bölüm 1-5 ve 7.
- G16 Simplektik Geometri'ye giden yol: dönüm noktasına giden yol, sonra Bölüm 6. Bölüm 6'nın serbest katı cismi, G16'nın bir konusu olan bir simetriyle indirgemenin ilk örneklerindendir.
- Bir dönemlik bir ders: Bölüm 1-5 ve 7, Kısım 8.1-8.3 ile birlikte.
