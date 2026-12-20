---
title: "Güller"
source: content/S24-precalculus/07-polar-curves/04-plr-roses.md
source_hash: "758021a0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$r = \cos 2\theta$ denklemi dört yaprak çizer, $r = \cos 3\theta$ ise yalnızca üç yaprak çizer. Bu kısımda yaprak sayısını simetri ve negatif yarıçaplar yardımıyla açıklıyoruz ve bir yaprağın alanını onu ince daire dilimlerine keserek buluyoruz.

## Simetri testleri

Bir kutupsal eğri için hazırlanan tablo, bir simetriyi önceden bilirsek yarı uzunlukta olur.

::: proposition prop:plr-symmetry (Simetri testleri)
$C$, $r = f(\theta)$ eğrisi olsun ve $f$ bütün gerçek $\theta$ değerleri için tanımlı olsun.

1. Bütün $\theta$ için $f(-\theta) = f(\theta)$ ise $C$, $x$ eksenine göre simetriktir.
2. Bütün $\theta$ için $f(\pi - \theta) = f(\theta)$ ise $C$, $y$ eksenine göre simetriktir.
3. Bütün $\theta$ için $f(\theta + \pi) = f(\theta)$ ise $C$, kutba göre simetriktir: $O$ etrafında yarım dönüş eğriyi kendi üzerine taşır.
:::

::: proof
$(r, \theta)$ adlı nokta $(r\cos\theta, r\sin\theta)$ noktasıdır. Bu noktanın $x$ eksenine göre yansıması şudur:
$$ (r\cos\theta, -r\sin\theta) = \big(r\cos(-\theta), r\sin(-\theta)\big), $$
yani $(r, -\theta)$ adlı nokta. $f(-\theta) = f(\theta)$ ise $\big(f(\theta), \theta\big)$ adlı noktanın yansıması $\big(f(-\theta), -\theta\big)$ adını taşır, yani $C$ üzerindedir. Aynı biçimde, $y$ eksenine göre yansıma $(-r\cos\theta, r\sin\theta)$ noktasıdır ve $(r, \pi - \theta)$ adını taşır. Yarım dönüş ise $(-r\cos\theta, -r\sin\theta)$ noktasını verir ve bu nokta $(r, \theta + \pi)$ adını taşır.
:::

Kardiyoid ilk testi, $r = 2\sin\theta$ çemberi ikinci testi geçer.

::: pitfall pit:plr-tests (Başarısız bir test hiçbir şey ispatlamaz)
Testler yeterli koşuldur, gerekli koşul değildir, çünkü bir noktanın başka adları da vardır. $r = \sin 2\theta$ için ilk test başarısız olur: $f(-\theta) = -f(\theta)$. Ama eğri yine de $x$ eksenine göre simetriktir. $(r, \theta)$ adlı noktanın yansıması $(-r, \pi - \theta)$ adını da taşır ve $f(\pi - \theta) = \sin(2\pi - 2\theta) = -\sin 2\theta = -f(\theta)$ olur. Böylece $\big(f(\theta), \theta\big)$ noktasının yansıması $\big(f(\pi - \theta), \pi - \theta\big)$ adını taşır ve bu nokta eğri üzerindedir.
:::

## Gül eğrileri

::: definition def:plr-rose (Gül eğrisi)
$k \ge 2$ bir doğal sayı olsun. $r = \cos k\theta$ kutupsal eğrisine **gül eğrisi** denir. Buna $k$ parametreli bir gül de denir.
:::

$r = \sin k\theta$ gülü, aynı eğrinin döndürülmüş hâlidir: $\sin k\theta = \cos\left(k\theta - \frac{\pi}{2}\right) = \cos k\left(\theta - \frac{\pi}{2k}\right)$ olduğundan @prop:plr-turn gereğince bu gül, $r = \cos k\theta$ gülünün $\frac{\pi}{2k}$ kadar döndürülmüş hâlidir. $r = a\cos k\theta$ ise aynı gülün $|a|$ çarpanıyla büyütülmüş hâlidir.

@fig:plr-roses dört gülü gösteriyor. $\cos k\theta$ ifadesinin birbirine komşu iki sıfırı arasında nokta kutuptan ayrılır, 1 uzaklığına kadar gider ve geri döner. Çizdiği yay bir yapraktır. $\cos k\theta$ ifadesinin sıfırları $\frac{\pi}{2k} + \frac{j\pi}{k}$ açılarıdır ve aralarında $\frac{\pi}{k}$ vardır. Bu yüzden bir tam dönüş $0 \le \theta < 2\pi$, $2k$ aralığa bölünür ve her aralık bir yaprak çizer. Ama resimler $2k$ yaprağı yalnızca çift $k$ için gösteriyor.

::: figure fig:plr-roses {fig=s24-plr-roses width=0.95}
$k = 2, 3, 4, 5$ için $r = \cos k\theta$ gülleri. Çift $k$ için $2k$ yaprak, tek $k$ için yalnızca $k$ yaprak vardır. $r < 0$ iken çizilen yaylar daha koyudur. Çift $k$ için bu yaylar diğerlerinin arasındaki boşlukları doldurur. Tek $k$ için yalnızca $0 \le \theta \le \pi$ çizilir, çünkü ikinci yarım dönüş gülü yeniden çizer.
:::

::: theorem thm:plr-petals (Yaprak sayısı)
$r = \cos k\theta$ gülünün yaprak sayısı $k$ çiftse $2k$, $k$ tekse $k$'dır. Tek $k$ için $\theta$, 0'dan $\pi$'ye giderken gülün tamamı bir kez çizilir.
:::

::: proof
$j = 0, 1, \dots, 2k - 1$ için $I_j$, $\frac{(2j - 1)\pi}{2k} < \theta < \frac{(2j + 1)\pi}{2k}$ koşulunu sağlayan $\theta$ açılarının aralığı olsun. Bu aralığın genişliği $\frac{\pi}{k}$, merkezi $\frac{j\pi}{k}$ olur. $I_j$ üzerinde $k\theta$ açısı $j\pi - \frac{\pi}{2}$ ile $j\pi + \frac{\pi}{2}$ arasındadır. Bu yüzden orada $\cos k\theta$ sıfır değildir ve $\cos j\pi = (-1)^j$ işaretini taşır. $P_j$, $\theta$ değeri $I_j$ içindeyken çizilen yaprak olsun. Bu yaprak, kutupta $\frac{\pi}{k}$ açılı bir dilimin içindedir ve 1 uzaklığındaki ucu bu dilimin ortasındadır.

$j$ çiftse $I_j$ üzerinde $r > 0$ olur. Bu yüzden $P_j$, $I_j$ doğrultularının dilimindedir ve ucu $\frac{j\pi}{k}$ doğrultusundadır. $j$ tekse $I_j$ üzerinde $r < 0$ olur. Bu yüzden $P_j$ karşı dilimdedir ve ucu $\frac{j\pi}{k} + \pi = \frac{(j + k)\pi}{k}$ doğrultusundadır.

$k$ çift olsun. O zaman $j$ tekken $j + k$ de tektir. Çift $j$'li yaprakların uçları çift $m$ için $\frac{m\pi}{k}$ doğrultularına, tek $j$'li yaprakların uçları tek $m$ için $\frac{m\pi}{k}$ doğrultularına bakar. Böylece $2k$ uç, $0 \le m < 2k$ olmak üzere $2k$ farklı $\frac{m\pi}{k}$ doğrultusuna bakar. Dilimlerinin genişliği $\frac{\pi}{k}$ olur ve merkezleri birbirinden $\frac{\pi}{k}$ uzaktadır, yani üst üste binmezler. Bu yüzden $2k$ yaprak farklıdır.

$k$ tek olsun. O zaman $\cos(k\theta + k\pi) = -\cos k\theta$ olur. Dolayısıyla $\big(r(\theta + \pi), \theta + \pi\big)$ adlı nokta $\big(-r(\theta), \theta + \pi\big)$ adını taşır ve @prop:plr-names gereğince bu, $\big(r(\theta), \theta\big)$ adlı noktadır. Böylece $\pi \le \theta < 2\pi$ için nokta, $0 \le \theta < \pi$ için çizilen eğri üzerinde yeniden dolaşır. $[0, \pi)$ üzerinde $P_0, P_1, \dots, P_{k-1}$ yapraklarıyla karşılaşırız. Aralıkların uçlarına kadar böyledir ve $[0, \pi)$ aralığının son parçası $P_0$'ı yeniden çizen $P_k$'ya aittir. $j < k$ için uçlar, çift $j$ için $m = j$, tek $j$ için $m = j + k$ olmak üzere $\frac{m\pi}{k}$ doğrultularına bakar. Bu $m$ değerleri 0 ile $2k$ arasındaki $k$ farklı çift sayıdır. Böylece $k$ uç, birbirinden $\frac{2\pi}{k}$ uzak $k$ farklı doğrultuya bakar ve $k$ farklı yaprak vardır.
:::

::: example ex:plr-rose3 (Üç yapraklı gülün çizilişi)
$r = \cos 3\theta$ için
$$ \begin{array}{c|ccccccc} \theta & 0 & \frac{\pi}{6} & \frac{\pi}{3} & \frac{\pi}{2} & \frac{2\pi}{3} & \frac{5\pi}{6} & \pi \\ \hline r & 1 & 0 & -1 & 0 & 1 & 0 & -1 \end{array} $$
tablosu sırayı gösterir. $\frac{\pi}{6}$'ye kadar nokta, 0 doğrultusundaki yaprağın üst yarısını çizer. $\frac{\pi}{2}$'ye kadar, $r \le 0$ olduğundan, $\frac{\pi}{3} + \pi = \frac{4\pi}{3}$ doğrultusundaki yaprağı çizer. $\frac{5\pi}{6}$'ye kadar $\frac{2\pi}{3}$ doğrultusundaki yaprağı çizer ve $r < 0$ olan son parça, 0 doğrultusundaki yaprağın alt yarısını çizer.
:::

## Bir yaprağın alanı

Yarıçapı $r$ ve açısı $\Delta\theta$ olan bir daire diliminin alanı, @prop:rad-arc-sector gereğince $\frac{1}{2}r^2\Delta\theta$'dır. $0 \le \theta < 2\pi$ açılarını $\theta_i = \frac{2\pi i}{N}$ açılarında $\Delta\theta = \frac{2\pi}{N}$ olan $N$ eşit adıma bölün. Her adım boyunca $r = f(\theta)$ eğrisini, @fig:plr-sectors içindeki gibi yarıçapı $|f(\theta_i)|$ olan ince bir daire dilimiyle değiştirin. Bunların alanlarının toplamı
$$ S_N = \sum_{i = 0}^{N - 1} \frac{1}{2}f(\theta_i)^2\,\Delta\theta, $$
$N$ büyüdükçe eğrinin taradığı alana yaklaşır. N1 bunu kesinleştirir ve limiti $\int \frac{1}{2}r^2\,d\theta$ integrali olarak yazar. Gül için toplamlar $N$ ile hiç değişmez.

::: figure fig:plr-sectors {fig=s24-plr-sectors width=0.45}
$-\frac{\pi}{4} \le \theta \le \frac{\pi}{4}$ için $r = \cos 2\theta$ eğrisinin yaprağı, açısı $\frac{\pi}{24}$ olan 12 ince daire dilimiyle kaplanmış. Her dilimin alanı $\frac{1}{2}r^2\Delta\theta$'dır. Burada $r$, eğrinin dilimin ilk kenarındaki yarıçapıdır.
:::

::: proposition prop:plr-rose-area (Bir gülün dilim toplamları)
$k \ge 1$ ve $N > 2k$ doğal sayılar olsun. $f(\theta) = \cos k\theta$ için dilim toplamı $S_N = \frac{\pi}{2}$ olur.
:::

::: proof
İki kat açı formülüyle $\cos^2 k\theta_i = \frac{1}{2}(1 + \cos 2k\theta_i)$ olur. Bu yüzden
$$ S_N = \frac{1}{2} \cdot \frac{2\pi}{N} \sum_{i = 0}^{N - 1} \frac{1 + \cos 2k\theta_i}{2} = \frac{\pi}{2N}\left(N + \sum_{i = 0}^{N - 1} \cos\left(i \cdot \frac{4\pi k}{N}\right)\right). $$
Son toplam, @thm:moivre-cos-sum teoremindeki toplamdır, burada açı $\varphi = \frac{4\pi k}{N}$ olur. $0 < 2k < N$ olduğundan $\frac{\varphi}{2\pi} = \frac{2k}{N}$ sayısı bir doğal sayı değildir, bu yüzden teorem uygulanır ve onun $\sin\frac{N\varphi}{2} = \sin 2\pi k$ çarpanı 0'dır. Böylece toplam 0'dır ve $S_N = \frac{\pi}{2N} \cdot N = \frac{\pi}{2}$ olur.
:::

Bütün dilim toplamları $\frac{\pi}{2}$'ye eşit olduğundan limitleri de ona eşittir. Çift $k$ için bir tam dönüş $2k$ yaprağın her birini bir kez çizer, yani yaprakların toplam alanı $\frac{\pi}{2}$'dir: gülün içinde bulunduğu 1 yarıçaplı dairenin yarısı kadardır. Tek $k$ için bir tam dönüş $k$ yaprağın her birini iki kez çizer, yani toplam alan $\frac{\pi}{4}$ olur. Her iki durumda da tek bir yaprağın alanı $\frac{\pi}{4k}$ olur.

::: check chk:plr-roses
1. $r = \cos 6\theta$, $r = \sin 7\theta$ ve $r = 3\cos 2\theta$ eğrilerinin kaç yaprağı vardır?
2. $r = 1 + \sin\theta$ eğrisi, @prop:plr-symmetry önermesindeki üç testten hangisini geçer?
3. $r = \cos 3\theta$ eğrisinin bir yaprağının ve $r = 2\cos 2\theta$ eğrisinin bir yaprağının alanını bulun.
4. $r = \cos 3\theta$ eğrisi hangi açı kadar döndürülürse $r = \sin 3\theta$ eğrisi elde edilir?
:::
