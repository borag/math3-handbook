---
title: Bu kitap nasıl kullanılır
source: content/N24-integral-equations/00-front/01-n24-how-to-use.md
source_hash: "66471afd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonsuz çoklukta denklemi olan, her $j = 0, 1, 2, \ldots$ için bir denklemli üç sistem şöyledir. $y_j$ sayıları verilmiştir ve karelerinin toplamı sonlu olan $x_0, x_1, x_2, \ldots$ sayılarını arıyoruz. $y_j$'lerin karelerinin toplamı da sonludur.

$$
x_{j+1} - 2 x_j = y_j, \qquad 2 x_{j+1} - x_j = y_j, \qquad 2 x_{j-1} - x_j = y_j \ \text{ burada } x_{-1} = 0 .
$$

Sistemler birbirine benzer, ama üç farklı biçimde davranır. Birinci sistemin her sağ taraf için tam olarak bir çözümü vardır. İkincinin de her sağ taraf için bir çözümü vardır, ama bu hiçbir zaman tek değildir, çünkü ona $1, \frac12, \frac14, \ldots$'in herhangi bir katını ekleyebilirsiniz. Üçüncünün en çok bir çözümü vardır ve $y_0 + \frac{y_1}{2} + \frac{y_2}{4} + \cdots = 0$ değilse hiç çözümü yoktur. Demek ki serbest sabitlerin sayısı eksi koşulların sayısı birinci sistem için $0$, ikinci için $1$, üçüncü için $-1$'dir.

Bu üç sayıyı hiçbir şey çözmeden görmenin bir yolu vardır. $z$ birim çemberi bir kez dolansın ve $z^{-1} - 2$, $2 z^{-1} - 1$ ve $2z - 1$ eğrilerini çizin. Birinci eğri 0 noktasının çevresini dolanmaz. İkincisi onu negatif yönde bir kez, üçüncüsü pozitif yönde bir kez dolanır. Sistemin sayısı, tur sayısının eksi işaretlisidir.

Bu, Gohberg-Krein teoreminin bir durumudur ve bu teorem kitabın kilometre taşıdır. Teorem, analitik bir sorunun, kaç çözüm olduğu sorusunun, bir resimden okuyabileceğiniz bir cevabı olduğunu söyler. Yukarıdaki sistemler, yarı doğru üzerindeki bir integral denkleminin ayrık biçimidir. Bir integral denkleminde bilinmeyen fonksiyon, $u(x) - \int k(x, y) u(y) \, dy = g(x)$'teki gibi, bir integral işaretinin altındadır. Kitap, sayımı bir kare matristeki gibi her zaman 0 olan denklemlerle başlar. Sonra $k$ çekirdeğinin bir tekilliği olduğunda ya da aralığın bir ucu olmadığında ne olduğunu sorar. @fig:n24-chapter-graph yolu gösterir.

::: figure fig:n24-chapter-graph {fig=n24-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla, beş kesim için çizilen çerçevelerin içinde. Oklar kısa kalsın diye Kesim V, Kesim IV'ün solunda durur. Boyalı Bölüm 8, 10 ve 11 kilometre taşına götürür. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine oklardan oluşan bir yolla ulaşılan bölümleri de kullanabilir. Yalnızca, oklardan oluşan başka hiçbir yolun vermediği oklar çizilmiştir. Çoğu zaman önceki bölümün yalnızca birkaç kısmı gerekir. Örneğin kilometre taşı için Bölüm 8'in bir, Bölüm 10'un üç kısmı gerekir.
:::

## Neden okumalı

Bir bölgedeki bir diferansiyel denklem, bölgenin her noktasında bir fonksiyon ister. Bir integral denklemi olarak yazıldığında çoğu zaman yalnızca sınır üzerinde bir yoğunluk ister. Bölüm 5'te bir elipsin içindeki harmonik bir fonksiyon, kenarındaki 64 sayıdan, içerideki bir noktada $2 \cdot 10^{-11}$ hatayla bulunur. Mühendislerin kanatlar, antenler ve çatlaklar üzerine problemleri integral denklemleriyle çözmesinin nedeni budur.

Öteki neden teorinin kendisidir. Fredholm'ün 1903 tarihli makalesi, bir integral denkleminin sonlu boyutlu bir doğrusal sistem gibi davrandığını gösterdi ve fonksiyonel analiz onunla başladı. Böyle davranmayan denklemler indeksi verdi; bu, hem analizin hem de topolojinin hesapladığı bir sayının erken bir örneğidir.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- başlangıç ya da sınır değerleri olan bir diferansiyel denklemi bir integral denklemine dönüştürmek ve onun birinci türden mi, ikinci türden mi olduğunu söylemek;
- bir Volterra denkleminin rezolvent çekirdeğini yazmak ve çözümünün sınırlı kalıp kalmadığına bir Laplace dönüşümünden karar vermek;
- bir Fredholm determinantını hesaplamak ve özdeğerleri onun sıfırlarından okumak;
- bir çekirdeğin tekil değerlerinin ne kadar hızlı azaldığını ve bunun birinci tür bir denklem için ne anlama geldiğini söylemek;
- Abel denklemini ters çevirmek ve bir fonksiyonu doğrular üzerindeki integrallerinden bulmak;
- pürüzsüz bir bölgede Dirichlet ve Neumann problemlerini, bölgenin sınırı üzerindeki bir yoğunlukla çözmek;
- bir Cauchy integralinin sınır değerlerini bulmak ve bir tekil integral denklemini kapalı biçimde çözmek;
- skaler bir Riemann-Hilbert problemini çözmek ve çözümlerini tek bir dolanım sayısından saymak;
- bir sembolü çarpanlarına ayırmak ve yarı doğru üzerinde bir denklemi çözmek;
- Szegő'nün Toeplitz determinantları üzerine iki limit teoremini ve Gohberg-Krein teoremini ispatlamak;
- bir sınır integral denklemi için bir çözücü yazmak ve yaptığı işin nokta sayısıyla nasıl büyüdüğünü söylemek.

## Bu kitap kimin için

Kitap, yüksek lisansın ilk ya da ikinci yılında olan ve N7 Fonksiyonel Analiz ile N8 Fourier Analizi kitaplarını bitirmiş öğrenciler içindir. Kendi kendine öğrenen yetişkinler için de yazılmıştır. Bir sınır elemanları programı kullanan mühendisler, onun neden çalıştığını görmek için aşağıdaki “Laplace denklemi için bir çözücü” yolunu izleyebilir. Daha sonraki iki cilt bu kitabın üzerine kurulur; biri karmaşık bölgede diferansiyel denklemler, öteki ters problemler üzerinedir.

İntegral denklemleri hakkında hiçbir şey bilmeniz gerekmez. Önceki kitapların şu parçalarına ihtiyacınız vardır.

- N7'den: Hilbert uzayları ve sınırlı operatörler üzerine Bölüm 2 ve 3, düzgün sınırlar ve sınırlı tersler üzerine Bölüm 5 ve spektrum üzerine Bölüm 8. Kısım 9.2-9.8 kompakt operatörler ve indeks üzerinedir. Kısım 10.2-10.7 spektral teorem ve tekil değerler, Kısım 11.2-11.4 Banach cebirleri üzerinedir.
- N8'den: Fourier serileri üzerine Kısım 1.3-1.7, 2.4-2.6, 3.2 ve 3.3 ile Fourier dönüşümü üzerine Kısım 5.2, 5.3 ve 5.6. Ayrıca Plancherel teoremi ve Hilbert dönüşümü üzerine Kısım 6.3 ve 6.6.
- N5'ten: dolanım sayıları üzerine Kısım 3.6 ve 3.7, Cauchy formülü üzerine Bölüm 4 ve rezidüler ile argüman ilkesi üzerine Bölüm 5-7. Kısım 8.2-8.4 harmonik fonksiyonlar üzerinedir. Tam fonksiyonlar üzerine Kısım 11.5-11.7, Bölüm 2 ve 10'da; gama ve beta fonksiyonları üzerine Kısım 12.5, Bölüm 1 ve 4'te gerekir.
- N2'den: eğrilik üzerine Kısım 3.4, ters ve kapalı fonksiyonlar üzerine Kısım 8.3 ve 8.5, açı ve dolanım sayısı üzerine Kısım 12.6 ve Green teoremi üzerine Bölüm 13.
- N3'ten: ilk integral denkleminin çözüldüğü, büzülmeler üzerine Bölüm 8. Ayrıca Arzelà-Ascoli teoremi üzerine Bölüm 10 ve polinomlarla yaklaşım üzerine Bölüm 14. Lebesgue integrali, N7'nin kullandığı biçimde, hemen her sayfada kullanılır.
- A2'den: bir matrisin üçgensel biçimi üzerine Kısım 9.1.
- N1'den: hatanın açılımıyla birlikte yamuk kuralı ve Simpson kuralı üzerine Kısım 13.5 ve 13.6. Bunlar yalnızca Bölüm 12 için gerekir.

Önce @sec:n24-are-you-ready testini çözün. Yaklaşık 75 dakika sürer. Her cevap o beceriyi öğreten kısmın adını verir, böylece yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Sayılarla birlikte bir şekil ve bir denklem ya da bir matris. Bölüm sayıları açıklar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bu kitabın ve önceki kitapların, bölümde kullanılan bölümleri.
4. Kısımlar. Bunlarda tanımlar, tam ispatlarıyla teoremler ve sayılarla çözülmüş örnekler vardır. Uzun bir ispat, sözle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir. Son kısmın başlığında “Bağlantı” sözcüğü vardır.
5. Algoritmalar. Her bölümde Go dilinde programlar vardır. Dirichlet problemi için bir çözücü, Fredholm determinantları için bir program ve bir hızlı çokkutup yöntemi bunlara örnektir. Programlar kitabın kaynağındaki `examples/N24` klasöründedir ve metindeki sayıları kontrol eden testleri vardır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de kompakt operatörler, Fredholm alternatifi ve indeksleriyle birlikte Fredholm operatörleri vardır. Onda hiçbir tabaka potansiyeli, bir eğri üzerinde hiçbir tekil integral operatörü ve hiçbir Toeplitz operatörü bulamadık. Demek ki bu kitabın teoremlerinin çoğu hâlâ Mathlib'de bir ispat bekliyor. Her bölümde bir Lean alıştırması vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular.
8. Notlar: fikirlerin tarihi, daha sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Tek yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmı birlikte gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bunların bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bunların çoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları bu kitapta olmayan araçlar gerektirir. Bunlardan ikisi, izler üzerine Lidskii teoremi ve sıfırları ve sıçramaları olan semboller üzerine Deift, Its ve Krasovsky teoremidir. Metin bunların her birini “yalnızca ifade” sözcükleriyle belirtir ve kaynağını verir. Tam ispatı verilen hiçbir sonuç böyle bir teoreme dayanmaz.

Metin bir sorunun açık olduğunu söylediğinde bir tarih verir. Bağlantı kısmı, bölümün başka bir ciltle nerede buluştuğunu gösterir ve sonraki hiçbir kısım onu kullanmaz.

## Nasıl okumalı

Kalemle çalışın ve bir formüle, ondan çıkan bir sayı görmeden inanmayın. Her denklemde üç soru sorun.

1. Çekirdeğin tekilliği nerededir ve ne kadar güçlüdür? Boyuttan zayıfsa operatör kompakttır ve Bölüm 2 uygulanır. Bir doğru üzerinde $\frac{1}{x - y}$ gibiyse operatör kompakt değildir ve Bölüm 6-8 uygulanır.
2. Çözüm hangi uzaydadır? Kısım 7.1'deki ince kanat denkleminin sonsuz çoklukta çözümü vardır ve bunların yalnızca biri arka kenarda sonludur.
3. Denklem birinci türden mi, ikinci türden mi? Birinci türde bilinmeyen fonksiyon yalnızca integralin altındadır. O zaman verideki küçük hatalar çözümde büyük hatalara dönüşebilir.

Bazı nesneler birçok bölümde yeniden karşınıza çıkar. Her yeni teoremi onların üzerinde deneyin.

- $[0, 1]$ üzerinde $\min(x, y)$ çekirdeği. Bu çekirdek bir diferansiyel operatörün tersidir, dolayısıyla özdeğerleri bilinir.
- Abel'in $\frac{1}{\sqrt{t - s}}$ çekirdeği. Bir kaydırakta, düzlemde radyal bir fonksiyonda ve belleği olan bir denklemde ortaya çıkar.
- Yarı eksenleri 2 ve 1 olan bir elips. Onun üzerindeki bütün potansiyeller hesaplanabilir ve Bölüm 5 ile 12'nin programları onu kullanır.
- Birim çember; orada tekil $S$ operatörü yalnızca Fourier katsayılarının yarısının işaretini değiştirir.
- Yarı doğru üzerinde $\lambda e^{-|x - y|}$ çekirdeği; onun için Bölüm 9'un her adımı elle yapılabilir.
- $\frac52 - z - \frac1z$ sembolü ve onun üç köşegenli matrisleri.

## Gösterim

Metin “gerçek” demiyorsa skaler cisim $\mathbb{C}$'dir. İkinci türden bir denklem, bilinmeyen $u$ fonksiyonu, verilen $g$ fonksiyonu ve $(Ku)(x) = \int k(x, y) u(y) \, dy$ operatörü ile $u - \lambda K u = g$'dir. Birinci türden bir denklem $K u = f$'dir. Bir karakteristik değer, $u = \lambda K u$'nun bir $u \ne 0$ çözümü olan bir $\lambda$ sayısıdır. Demek ki bir özdeğerin çarpma işlemine göre tersidir ve özdeğerler için $\mu$ harfi kullanılır.

Bazı sözcüklerin ve işaretlerin anlamı sabittir.

- Bölüm 5-8'deki bir kapalı $\Gamma$ eğrisi, $C^2$ sınıfından, türevi hiçbir zaman 0 olmayan bir parametrizasyonu olan bir Jordan eğrisidir. Bir kısım daha fazlasına ihtiyaç duyduğunda bunu söyler ve Kısım 5.9 köşelerin ne zaman bulunduğunu söyler.
- $\Gamma$ üzerindeki bir $\varphi$ fonksiyonu, $0 < \alpha < 1$ ile $|\varphi(t) - \varphi(\tau)| \le c\,|t - \tau|^\alpha$ ise, $\alpha$ mertebesinden Hölder süreklidir. $\alpha = 1$ için sözcük Lipschitz'dir.
- “Yalnızca ifade” diye belirtilen bir teoremin bir kaynağı vardır, ispatı yoktur.
- $\log$ fonksiyonu, N2 ve N5'in $\ln$ ile de gösterdiği doğal logaritmadır.

Bu konuda işaretler fikirlerden daha çok hataya yol açar. Kitabın kuralları şunlardır.

- Kapalı bir eğrinin bölgesi solundadır ve $n$ normali bölgeden dışarı bakar.
- $\Phi^+$, bir $\Phi$ fonksiyonunun eğrinin sol tarafından, yani içeriden, limitidir; $\Phi^-$ ise sağdan limitidir.
- Bölüm 5'te $\Phi$ harfi $\frac{1}{2\pi} \log \frac{1}{|x|}$ fonksiyonudur, Bölüm 6-8'de ise $\Gamma$ dışında holomorf olan bir fonksiyondur.
- $S_0$ tek tabaka potansiyelinin operatörüdür; indissiz $S$, çekirdeği $\frac{1}{\pi i (\tau - t)}$ olan tekil operatördür.
- Bir $A$ operatörünün indeksi $\dim \ker A - \dim \operatorname{coker} A$'dır. $\kappa$ harfi bir dolanım sayısıdır; Bölüm 5'te ise $\kappa(t)$ bir eğriliktir.
- N8'in Fourier dönüşümünde $e^{-2\pi i x \xi}$ vardır. Bölüm 9, bu konudaki kitaplar gibi $e^{i \omega x}$ kullanır ve @rem:whop-transform birinden ötekine nasıl geçileceğini söyler.

“Hankel operatörü” ve “Hankel matrisi” sözcükleri her zaman tam olarak yazılır, çünkü Hankel'in adı bir dönüşüme ve bir fonksiyona da aittir. “N7, Kısım 9.5” gibi bir gönderme N7'nin bir kısmını gösterir.

## Beş kesim

Kesim I, Bölüm 1-3, çekirdeğinin integrali alınabilen denklemler üzerinedir. Bölüm 1'de integral 0'dan $t$'ye gider, dolayısıyla şimdi yalnızca geçmişe bağlıdır ve her zaman tam olarak bir çözüm vardır. Bölüm 2 Fredholm'ün kendi yolunu izler ve sıfırları karakteristik değerler olan bir tam fonksiyon bulur. Bölüm 3 tekil değerlerin ne kadar hızlı azaldığını ve birinci tür bir denklemin hatalara neden bu kadar duyarlı olduğunu sorar.

Kesim II'de, Bölüm 4 ve 5'te, iki eski problem vardır. Abel 1823'te bir kaydırağın biçimini iniş süresinden sordu ve onun yöntemi bir fonksiyonu doğrular üzerindeki integrallerinden de bulur. Bölüm 5, Dirichlet ve Neumann problemlerini sınır üzerindeki yoğunluklarla çözer.

Kesim III'te, Bölüm 6-8'de, $\frac{1}{\tau - t}$ gibi bir tekilliği olan çekirdekler vardır. Bölüm 6 bir Cauchy integralinin, eğrisindeki limitlerini bulur. Bölüm 7, tekil $S$ operatörlü denklemleri çözer ve orada çözümlerin sayısı ile koşulların sayısı farklı olabilir. Bölüm 8 farkı bir dolanım sayısından hesaplar.

Kesim IV'te, Bölüm 9-11'de, yarı doğru üzerindeki evrişimler ve onların matrisleri vardır. Bölüm 9 onları bir çarpanlara ayırmayla çözer. Bölüm 10 Toeplitz matrisleri ve onların determinantları üzerinedir ve Szegő'nün iki limit teoremini de içerir. Bölüm 11, Gohberg-Krein teoremini ispatlar ve önceki sayımları onun durumları olarak yeniden bulur.

Kesim V, Bölüm 12'dir. Teoriden programlar yapar ve hatalarının ne kadar hızlı azaldığını ispatlar. Bölümün hızlı çokkutup yöntemi, $N$ yükün potansiyellerini bütün yerlerinde, $N^2$ gibi değil, $N$ gibi büyüyen bir sürede toplar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının tanımlarının ve ispatlarının kullandığı her kısmı içerir ve @fig:n24-chapter-graph için yazılan program bunu kısım kısım kontrol eder. Bazı kısımlar, karşılaştırmak için yolun dışındaki bir sonucun adını da anar. Her bölümün ilk kısmı onun açılış sorusudur ve kısadır, bu yüzden onu da okuyun.

- Kilometre taşı: Kısım 8.2, 10.2-10.4 ve 11.2-11.4.
- Belleği olan denklemler: Kısım 1.2-1.9.
- Çekirdeklerin determinantları: Kısım 2.2, 2.4-2.9 ve 12.2-12.4.
- Birinci tür denklemler ve ters problemler: Kısım 1.2-1.4, 1.6, 3.2-3.8 ve 4.2-4.9.
- Laplace denklemi için bir çözücü: Kısım 2.2-2.4, 5.2-5.9, 6.2-6.6, 7.2, 7.5, 7.6 ve 12.2-12.9.
- Düzlemde sıçrama problemleri: Kısım 2.3, 6.2-6.8, 7.2-7.5, 7.7 ve 8.2-8.9. Bu, planlanan Karmaşık Bölgede Diferansiyel ve Fark Denklemleri cildine giden yoldur.
- Yarı doğru üzerindeki denklemler: Kısım 1.2, 1.3, 1.7, 1.8, 8.2 ve 9.2-9.8.
- Toeplitz determinantları: Kısım 2.2, 2.4, 2.5, 2.8, 2.9 ve 10.2-10.9.
- İndeks: Kısım 1.2, 1.3, 1.7, 1.8, 2.2, 2.4, 2.5, 2.8, 2.9, 6.2-6.6, 8.2-8.4 ve 8.8. Sonra Kısım 9.2, 10.2-10.4 ve 11.2-11.9'u okuyun.
- Bir dönemlik bir ders: Kısım 1.2-1.4, 2.2-2.5, 3.2-3.5, 3.7, 5.2-5.6 ve 6.2-6.6. Sonra Kısım 7.2-7.4, 8.2-8.5, 10.2-10.5, 11.2-11.5 ve 11.7'yi okuyun. Ders Kısım 12.2, 12.3 ve 12.5 ile biter.
