---
title: Bu kitap nasıl kullanılır
source: content/P5-information-theory/00-front/01-p5-how-to-use.md
source_hash: "33204f84"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir hat, bitleri birbiri ardınca taşıyor ve her biti 0.1 olasılıkla öteki bite çeviriyor. 10 000 bitlik bir sayfa göndermek ve bütün sayfanın en az 0.99 olasılıkla ulaşmasını istiyorsunuz. İlk akla gelen, tekrarlamaktır. Her biti üç kez gönderin ve alıcı çoğunluğu alsın. O zaman bir bit 0.028 olasılıkla yanlıştır ve sayfanın yaklaşık 280 biti hâlâ yanlış olur. Her bitin 23 kopyasıyla sayfa yeterince güvendedir, 21 kopyayla değildir. Bedeli, hattın 230 000 kez kullanılmasıdır.

Daha küçük bir hata, her bit için hep daha çok kullanıma mal olur ve bunun sonu yokmuş gibi görünüyor. 1948'de Claude Shannon bunun yanlış olduğunu ispatladı. Hattın bir sayısı, yani kapasitesi vardır ve bu, her kullanım için 0.531 bittir. Kapasitenin altındaki her hız için, sayfa yeterince uzunsa, hatası istediğiniz kadar küçük olan kodlar vardır. Kapasitenin üstündeki hiçbir hız için hata küçük olamaz. 10 000 bitlik sayfa için 19 500 kullanımlı bir kod vardır. Bunun alıcısı bütün sayfayı en az 0.99 olasılıkla doğru elde eder.

Bu, kanal kodlama teoremidir ve kitabın dönüm noktası odur. İspat yeni bir şey yapar. Bir kod kurmaz. Rastgele bir kod alır ve onun ortalamada iyi olduğunu gösterir, demek ki en az bir kod iyidir. Aynı makale ikinci bir soruyu da cevaplar. Okurun her harfi geri elde etmesi gerekiyorsa bir metin ne kadar kısalabilir? 0.1 olasılıkla 1 gösteren bir paranın 1000 atışından oluşan bir kelime, ortalama 1000 değil, yaklaşık 469 bit gerektirir.

İki cevabın da arkasında tek bir nicelik vardır: bir rastgele değişkenin entropisi. Entropi, değişkenin değerini bulmak için ortalama olarak, cevabı evet ya da hayır olan yaklaşık kaç soruya ihtiyaç duyduğunuzu söyler. Bir gözlemden önceki ve sonraki entropinin farkı, gözlemin ne kadar şey söylediğini gösterir. Kitap bu ifadeleri ispatlar, sonra normal dağılımlı gürültüye, biraz kayba izin verilen resimlere ve aynı hattaki birkaç göndericiye geçer. @fig:p5-chapter-graph yolu gösterir.

::: figure fig:p5-chapter-graph {fig=p5-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, dört kesimin çerçeveleri içinde. Boyalı Bölüm 1, 2, 4, 7, 8 ve 9 dönüm noktasına götürür. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birincisini kullandığını söyler. Bir bölüm, bir ok yoluyla kendisine ulaşılan bölümleri de kullanabilir. Yalnızca, başka hiçbir ok yolunun vermediği oklar çizilmiştir. Sık sık önceki bölümün yalnızca birkaç kısmı gerekir. Örneğin dönüm noktası için Bölüm 4'ün üç kısmı gerekir.
:::

## Neden okumalı

Telefonlar, diskler ve ekrandaki resimler kodlarla yapılır ve bir kod tasarlayan her mühendis onu bu kitaptaki bir sınırla karşılaştırır. Kod sınıra yakınsa çok daha iyisini aramak için bir neden yoktur. Uzaksa vardır. Bu türden bir teorem yılların emeğinden tasarruf ettirir, çünkü kimsenin ne yapamayacağını söyler.

Fikirler, herhangi bir hattın çok uzağında da yararlıdır. Bir istatistikçi bunlarla, hiçbir yöntemin bir sayıyı az veriden iyi kestiremeyeceğini ispatlar. Bir kombinatorikçi, bir çizgenin bağımsız kümelerini rastgele bir tanesinin entropisiyle sayar. 2023'te Gowers, Green, Manners ve Tao, küme toplamları üzerine bir sanıyı ispatladı ve ana araç bir toplamın entropisiydi.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir dağılımın entropisini hesaplamak, onu zincir kuralıyla parçalara ayırmak ve bir bitin neyi ölçtüğünü söylemek;
- veri işlemenin bilgi yaratamayacağını ispatlamak ve bunu bir hatanın alt sınırı için kullanmak;
- bağımsız kümeleri, eşlemeleri ve bir çizgenin kopyalarını Shearer eşitsizliğiyle saymak;
- bir kaynağın hangi kelimelerinin tipik olduğunu, bunların kaç tane olduğunu ve bu sayının ne kadar hızlı oturduğunu söylemek;
- bir Huffman kodu ve 32 bitlik tam sayılarla çalışan bir aritmetik kodlayıcı yazmak ve çıktının ne kadar uzun olduğunu ispatlamak;
- dağılımı bilinmeyen bir kaynağı sıkıştırmak ve Lempel-Ziv algoritmasının entropi oranına ulaştığını ispatlamak;
- bir kanalın kapasitesini, simetrisi varsa elle, yoksa Blahut-Arimoto algoritmasıyla hesaplamak;
- kanal kodlama teoremini ve karşıtını her ayrık belleksiz kanal için ispatlamak;
- silinti kanalı için bir kutupsal kod kurmak ve onun kapasiteye ulaştığını ispatlamak;
- $\frac12 \log(1 + P/N)$ formülünü türetmek ve bir güç bütçesini paralel kanallar arasında paylaştırmak;
- verilen bir hataya izin varsa bir resmin kaç bit gerektirdiğini söylemek;
- iki gönderici için ve güçlü bir alıcı ile zayıf bir alıcısı olan bir gönderici için kapasite bölgesini çizmek.

## Bu kitap kimler için

Kitap, P1 Olasılık ve N3 Gerçek Analiz'i bitirmiş, yüksek lisansın birinci yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de yazılmıştır. Sonraki iki cilt onu doğrudan kullanır; biri toplamsal kombinatorik, öteki modern kodlama teorisi üzerinedir.

Ölçü teorisine, sonlu bir toplamın ötesinde cebire ya da kodlar hakkında herhangi bir bilgiye ihtiyacınız yok. Bir kaynağın harfleri sonlu bir kümedir, bu yüzden bir olasılık neredeyse her zaman sonlu bir toplamdır. Önceki kitapların şu parçalarına ihtiyacınız var.

- P1'den: olasılık, rastgele değişkenler ve beklenen değer üzerine, Kısım 4.6 ve 4.7'nin eşitsizlikleriyle birlikte, Bölüm 1-4. Ayrıca ortak dağılımlar üzerine Kısım 7.1-7.4, koşullu dağılımlar üzerine Kısım 8.1 ve 8.3 ve büyük sayılar yasaları üzerine Bölüm 10.
- Yine P1'den: binom dağılımı üzerine Kısım 5.1 ve merkezî limit teoremi üzerine Kısım 11.5 ve 11.7. Markov zincirleri için Kısım 12.1-12.3 ve 12.6-12.8 gerekir. Normal dağılım üzerine Kısım 6.3 ancak Bölüm 10'dan başlayarak gerekir.
- N3'ten: kompakt kümeler üzerine Kısım 4.2 ve 4.5 ve bunların üzerindeki sürekli fonksiyonlar üzerine Kısım 5.4 ve 5.5.
- N1'den: standart limitler üzerine Kısım 2.6, seriler üzerine Bölüm 4, Taylor teoremi üzerine Bölüm 9 ve has olmayan integraller üzerine Kısım 12.4. Ayrıca türevin işareti, L'Hôpital kuralı ve dışbükey fonksiyonlar üzerine Kısım 8.4, 8.6 ve 8.7.
- D1'den: multinom katsayıları üzerine Kısım 2.4. Bölüm 3 için ayrıca çizgeler üzerine Bölüm 9 ve eşlemeler ile bağımsız kümeler üzerine Kısım 12.1 ve 13.1 gerekir.

Bu kitabın ön koşullarının ön koşulları arasında F1 ve okul ciltleri de vardır. Önce @sec:p5-are-you-ready içindeki testi çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmı belirtir, dolayısıyla yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve bölümün cevapladığı, sayılarla verilmiş bir örnek üzerinde bir soru.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Bunlarda tanımlar, tam ispatlı teoremler ve sayılarla çözülmüş örnekler vardır. Uzun bir ispat, kelimelerle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Her bölümde Go dilinde programlar vardır. Örnekler, bir aritmetik kodlayıcı, Lempel-Ziv algoritması, Blahut-Arimoto algoritması ve kutupsal kodlar için bir çözücüdür. Programlar kitabın kaynağındaki `examples/P5` klasöründedir ve metindeki sayıları kontrol eden testleri vardır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de ikili entropi fonksiyonu, iki ölçünün ıraksaması ve Kraft ile McMillan'ın eşitsizliği vardır. Onda bir rastgele değişkenin entropisini, karşılıklı bilgiyi, kanalı ve kapasiteyi bulamadık. Demek ki bu kitabın teoremlerinin çoğu Mathlib'de hâlâ bir ispat bekliyor. Her bölümde Lean'de bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular ve cevapları bölümün sonunda.
8. Notlar: fikirlerin tarihçesi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, birçoğu özgün makalelerdendir. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları bu kitapta bulunmayan araçlar gerektirir. Bunlardan ikisi, Shannon, McMillan ve Breiman'ın bütün ergodik kaynaklar için teoremi ve entropi gücü eşitsizliğidir. Metin bunların her birini “yalnızca ifade” ya da “ifade etmek” sözüyle işaretler ve kaynağını belirtir. Tam ispatlı hiçbir sonuç böyle bir teoreme dayanmaz. Birkaç sonuç ise dayanır, örneğin Bölüm 10'daki bir frekans bandının oranı. Bunların her biri ifade edilen teoremi ilk sözlerinde belirtir.

Metin bir sorunun açık olduğunu söylediğinde bir tarih verir. 2026'da birkaç ön baskı, bu kitabın açık dediği soruların ispatlandığını iddia etti. Hiçbir hakemin okumadığı bir ön baskı tarihiyle birlikte anılır ve kitabın hiçbir ispatı onu kullanmaz.

Üç kısım, bir bölümün başka bir ciltle nerede buluştuğunu gösterir. Başlıkları öteki cildi belirtir ve bunlar Bölüm 3 ve 6'nın sonlarındadır. Sonraki hiçbir kısım onları kullanmaz.

## Nasıl okunur

Logaritmalı bir formül bir oyunun kuralı gibi görünebilir. Onu böyle okumayın. Üç soru sorun.

1. Küçük bir örnek için sayı nedir? Üç harfli bir dağılım ya da altı hücreli bir tablo alın ve sayıyı hesaplayın. Sonra formülü yeniden okuyun.
2. İspat üç olgudan hangisini kullanır? Kitabın neredeyse her eşitsizliği $\ln t \le t - 1$'den, zincir kuralından ya da $t \log t$'nin dışbükeyliğinden gelir.
3. İfade her kod hakkında mı, iyi bir kod hakkında mı, yoksa rastgele kodlar üzerinden ortalama hakkında mı? Bir karşıt her kod hakkındadır. Bir kodlama teoremi iyi bir kodun var olduğunu söyler ve ispatı ortalamaya bakar.

Bazı nesneler birçok bölümde yeniden karşınıza çıkar. Her yeni tanımı onlar üzerinde deneyin.

- 0.1 olasılıkla 1 gösteren para. Entropisi her atış için 0.469 bittir.
- İkili simetrik kanal, ilk sayfadaki hat. Her biti 0.1 olasılıkla ters çevirir ve kapasitesi 0.531'dir.
- Silinti kanalı. Hiçbir zaman yalan söylemez, ama bir harfi sabit bir olasılıkla kaybeder ve alıcı hangisi olduğunu görür. Soruların çoğu onun için daha kolaydır.
- Bölüm 1'deki, iki satırlı ve üç sütunlu, iki değişkenin tablosu. Bölüm 1 ve 2'nin bütün nicelikleri ondan okunabilir.
- Tipik küme, bütün kelimelerin, olasılığın neredeyse hepsini taşıyan küçük bir parçası. Kitabın kodlama teoremlerinin çoğu, tipik kelimelerin bir sayımıdır.

## Gösterim

Bütün logaritmalar 2 tabanındadır ve birim bittir. Doğal logaritma $\ln$'dir. $0 \log 0 = 0$ kabul edilir, çünkü $t$, 0'a inerken $t \log t$, 0'a yakınsar.

Rastgele değişkenler $X$, $Y$, $Z$ ve $U$'dur. Metin başka bir şey söylemedikçe değerlerini, alfabe denen sonlu kümelerde alırlar. Yoğunluklar Bölüm 10 ve 11'de ve Kısım 12.5 ve 12.9'da geçer. $X$'in entropisi $H(X)$'tir ve $p$ bir sayıysa $h(p)$, olasılığı $p$ olan bir paranın entropisidir. Bölüm 10 ve 11'de $h$ harfi, $h(X)$'teki gibi, yoğunluğu olan bir değişkenin önünde de durur. İkisi karışmaz, çünkü argüman hangisinin kastedildiğini gösterir. $X$ ve $Y$'nin karşılıklı bilgisi $I(X; Y)$, iki dağılımın ıraksaması $D(p \,\Vert\, q)$'dur.

Bir kanal bir $W$ matrisidir ve $W(y \mid x)$, $x$ girdisi için $y$ çıktısının olasılığıdır. Kapasite $C$, bir oran $R$'dir; bir kodun $n$ uzunluğunda $M$ kelimesi vardır ve $m$ bir mesajdır. Bir $x_1 x_2 \cdots x_n$ kelimesi $x^n$ ile yazılır. Bir sayının kuvveti yalnızca, bir kelimenin kastedilemeyeceği yerde yazılır.

Dört sözün burada basit bir anlamı vardır ve bu anlam bütün ispatlar için yeterlidir. Bir rastgele değişken, her sonuca sonlu bir kümenin bir harfini veren bir kuraldır. Bir süreç, $k$ harflik bir pencerenin dağılımı her yerde aynıysa durağandır. Verilen bir kelimenin başladığı yerlerin oranı, 1 olasılıkla, bu kelimenin olasılığına yakınsıyorsa ergodiktir. Bir yoğunluk, P1'deki gibi, parçalı sürekli bir fonksiyondur. “P1, Kısım 4.7” gibi bir gönderme P1'in bir kısmını gösterir.

## Dört kesim

Bölüm 1-3'ten oluşan Kesim I entropi üzerinedir. Bölüm 1 onu bir soru oyunuyla tanımlar ve başka hiçbir formülün aynı basit özelliklere sahip olmadığını ispatlar. Bölüm 2 iki dağılımı ve iki değişkeni karşılaştırır. Ana teoremi, verilerin hiçbir biçimde işlenmesinin bilgi yaratamayacağını söyler. Bölüm 3 birçok değişkene birlikte bakar ve bir çizgenin üçgenlerini, bağımsız kümelerini ve eşlemelerini sayar.

Bölüm 4-6'dan oluşan Kesim II, harfler üreten kaynaklar üzerinedir. Bölüm 4'te büyük sayılar yasası, uzun bir kelimenin olasılığının neredeyse her zaman $2^{-nH}$'ye yakın olduğunu gösterir. Bölüm 5 bunu, Huffman'ın ağacından aritmetik kodlamaya kadar, kodlara dönüştürür. Bölüm 6'da kaynağın dağılımı bilinmez ve kod onu metinden öğrenir.

Bölüm 7-9'dan oluşan Kesim III, hata yapan kanallar üzerinedir. Bölüm 7 kapasiteyi tanımlar ve hesaplar. Bölüm 8 hiçbir kodun daha hızlı olamayacağını ispatlar. Bölüm 9, kapasitenin altındaki her hızda iyi kodların var olduğunu ispatlar ve silinti kanalı için bunların bir ailesini kurar. O zaman sonlu alfabeli kanallar için teori tamamlanmış olur.

Bölüm 10-12'den oluşan Kesim IV, sonlu dünyadan ve tek hattan ayrılır. Bölüm 10'da sinyal, gücü sınırlı gerçek bir sayıdır ve gürültü normaldir. Bölüm 11'de alıcı neredeyse doğru bir kopyayı kabul eder, bu yüzden daha az bit yeterlidir. Bölüm 12'de iki gönderici bir kanalı paylaşır ya da bir gönderici iki alıcıya konuşur. Son bölüm açık sorularda biter.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının tanımlarının ve ispatlarının kullandığı bütün kısımları içerir ve @fig:p5-chapter-graph resminin programı bunu kısım kısım kontrol eder. Bazı kısımlar yolun dışından bir sonucu da ifade eder ya da karşılaştırmak için birini anar. Orada ifade yeterlidir. Her bölümün ilk kısmı onun açılış sorusudur ve kısadır, bu yüzden onu da okuyun.

- Dönüm noktası: Kısım 1.2-1.5, 1.7, 2.2-2.5, 4.2, 4.3 ve 4.6. Sonra Kısım 7.2-7.4, 7.7, 8.2-8.4, 9.2, 9.3 ve 9.8'i okuyun.
- Sıkıştırma: Kısım 1.2-1.5, 2.2, 4.2, 4.6-4.8, 5.2-5.8, 6.2, 6.3, 6.5 ve 6.6.
- Entropiyle sayma: Kısım 1.2-1.5 ve 3.2-3.8.
- İstatistik: Kısım 1.2-1.5, 2.2-2.5, 2.7-2.9, 7.2-7.4, 7.8, 8.2 ve 8.7.
- Gauss kanalı: Kısım 1.2-1.5, 2.2-2.4, 7.2-7.4, 8.3, 8.6, 9.4 ve 10.2-10.7.
- Hatalarla saklama: Kısım 1.2-1.5, 1.7, 2.2-2.5, 4.2, 4.3, 7.2-7.4 ve 7.7. Sonra Kısım 8.2-8.4, 9.2, 9.3, 10.2, 10.3, 10.8, 11.2, 11.4-11.6 ve 11.9'u okuyun.
- Ağlar: Kısım 1.2-1.5, 2.2-2.5, 4.2, 4.3, 7.2-7.5, 8.2, 8.3, 8.6, 9.2 ve 9.4. Sonra Kısım 10.2-10.6 ve 12.2-12.9'u okuyun.
- Modern kodlama teorisine giden yol: Kısım 1.2-1.5, 1.7, 2.2-2.5, 4.2, 4.3, 7.2-7.5 ve 7.7. Sonra Kısım 8.2-8.4, 8.6, 9.2-9.7 ve 10.2-10.6'yı okuyun.
- Toplamsal kombinatoriğe giden yol: Kısım 1.2-1.5, 2.2, 2.3, 2.5, 3.2, 3.4, 3.8 ve 3.9.
- Bir dönemlik bir ders: Kısım 1.2-1.5, 1.7, 2.2-2.5, 2.7, 3.4, 4.2, 4.3, 4.6 ve 4.7. Sonra Kısım 5.2-5.7, 6.2, 6.3, 7.2-7.7, 8.2-8.4, 9.2, 9.3, 9.8 ve 10.2-10.4'ü okuyun.
