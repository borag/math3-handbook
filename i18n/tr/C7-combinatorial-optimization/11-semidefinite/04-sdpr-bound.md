---
title: Sınır ne kadar iyi?
source: content/C7-combinatorial-optimization/11-semidefinite/04-sdpr-bound.md
source_hash: "9376e886"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sabit

Bir ayrıt için açının iki fonksiyonunu, $\frac\theta\pi$ ile $\frac12 (1 - \cos\theta)$'yı karşılaştırırız. Bazı değerler:

| derece olarak $\theta$ | 60 | 90 | 120 | 144 | 180 |
| --- | ---: | ---: | ---: | ---: | ---: |
| düzlem, $\theta / \pi$ | 0.333 | 0.5 | 0.667 | 0.8 | 1 |
| program, $\frac12 (1 - \cos\theta)$ | 0.25 | 0.5 | 0.75 | 0.905 | 1 |
| oran | 1.333 | 1 | 0.889 | 0.884 | 1 |

90 dereceye kadar düzlem, programın saydığından daha sık ayırır. Kayıp, 90 derecenin üstündeki açılardadır ve 120 ile 144 arasında bir yerde en büyüktür.

::: proposition prop:sdpr-constant (Goemans ve Williamson'ın sabiti) {lean="none: a computation with sine and cosine on one interval, not tied"}
$(0, \pi]$ üzerindeki $h(\theta) = \frac{\theta}{1 - \cos\theta}$ fonksiyonu tam olarak bir $\theta^*$ noktasında en küçüktür. Bu nokta, $1 - \cos\theta = \theta \sin\theta$ denkleminin $(0, \pi]$'deki tek çözümüdür. $133.563$ ile $133.564$ derece arasındadır ve
$$ \alpha_{\mathrm{GW}} = \frac2\pi \cdot \frac{1}{\sin\theta^*} , \qquad 0.87856 < \alpha_{\mathrm{GW}} < 0.87858 . $$
:::

::: proof
Türev, $\psi(\theta) = 1 - \cos\theta - \theta \sin\theta$ olmak üzere $h'(\theta) = \frac{\psi(\theta)}{(1 - \cos\theta)^2}$'dir. $\psi(0) = 0$ ve $\psi'(\theta) = -\theta \cos\theta$'dır. Demek ki $\psi$, $[0, \frac\pi2]$ üzerinde 0'dan negatif bir sayıya azalır. $[\frac\pi2, \pi]$ üzerinde artar ve $\psi(\pi) = 2$ ile biter. Buna göre $(0, \pi]$'de tam olarak bir $\theta^*$ sıfırı vardır. $\theta^*$'dan önce $h$ fonksiyonu azalır, $\theta^*$'dan sonra artar (@prop:derivative-sign-monotone). $\theta^*$'da $1 - \cos\theta^*$ yerine $\theta^* \sin\theta^*$ koyabiliriz ve $h(\theta^*) = \frac{1}{\sin\theta^*}$ olur.

Ondalık basamaklar için $\psi$'yi iki uçta hesaplayın: $133.563$ derecede $-0.0000132\ldots$, $133.564$ derecede $+0.0000147\ldots$'dir. Demek ki $\theta^*$ bunların arasındadır. Sinüs orada azalır ve $\frac{2}{\pi \sin\theta}$'nın iki uçtaki değerleri $0.878560\ldots$ ve $0.878574\ldots$'tür.
:::

Aralığı ikiye bölmek daha çok basamak verir: $\theta^* = 133.5634\ldots$ derece ve $\alpha_{\mathrm{GW}} = 0.878567\ldots$ Bunu `Constant` fonksiyonu yapar. @fig:sdpr-constant noktanın anlamını gösterir. Orijinden çıkıp programın eğrisine yukarıdan değen doğru, ona $\theta^*$'da değer.

::: figure fig:sdpr-constant {fig=c7-sdpr-constant width=0.86}
Düz eğri, programın bir ayrıt için saydığı $\frac12 (1 - \cos\theta)$'dır. Kesikli doğru, düzlemin ayrıtı ayırma olasılığı olan $\theta / \pi$'dir. Noktalı doğru $\theta / (\alpha_{\mathrm{GW}} \pi)$'dir. Düz eğriye 133.56 derecede değer ve hiçbir yerde bu eğrinin altında değildir.
:::

Bütün ayrıtlar üzerinden ortalama, ancak programın değerinin neredeyse hepsi açısı $\theta^*$'a yakın ayrıtlardan geliyorsa $\alpha_{\mathrm{GW}}$ kadar kötüdür. @exr:sdpr-near-bipartite, neredeyse iki parçalı olan çizgeler için daha iyi bir sonuç gösterir.

## Bir özdeğerden bir sınır

Dual program $n$ tane $y_i$ sayısı ister. En ucuz deneme hepsini eşit almaktır. O zaman $\operatorname{Diag}(y) - \frac14 L \succeq 0$, $y_i$'nin en az $\frac14 \lambda_{\max}(L)$ olduğunu söyler.

::: proposition prop:sdpr-eigenvalue-bound (En büyük özdeğerin sınırı) {lean="none: Mathlib has SimpleGraph.lapMatrix, but not the program"}
$L$, $n$ köşeli bir çizgenin ağırlıklı Laplace matrisi, $\lambda$ da onun en büyük özdeğeri olsun.

1. $\operatorname{opt} \le \operatorname{sdp}(G, w) \le \frac{n \lambda}{4}$.
2. Herhangi iki $i$ ve $j$ köşesi için köşelerin, $i$'yi $j$'ye götüren ve bütün ağırlıkları koruyan bir permütasyonu bulunduğunu varsayın. O zaman $\operatorname{sdp}(G, w) = \frac{n \lambda}{4}$'tür.
:::

::: proof
*Madde 1.* $y_i = \frac\lambda4$ sayıları @eq:sdpr-cut-dual için olurludur ve toplamları $\frac{n\lambda}{4}$'tür. @prop:sdpr-cut-duality önermesinin birinci maddesini kullanın.

*Madde 2.* $P$, $Lx = \lambda x$ olan bütün $x$'lerin uzayı üzerine izdüşüm matrisi olsun ve $k \ge 1$ bu uzayın boyutu olsun. O zaman $P \succeq 0$, $LP = \lambda P$ ve $\operatorname{tr} P = k$'dir. $Q$, bütün ağırlıkları koruyan bir permütasyonun matrisi olsun. O zaman $QL = LQ$'dur, dolayısıyla $Q$ bu uzayı kendisine gönderir ve $Q P Q^{\mathsf T} = P$ olur. Permütasyon $i$'yi $j$'ye götürüyorsa bu $p_{ii} = p_{jj}$ verir. Demek ki $P$'nin bütün köşegen elemanları eşittir ve her biri $\frac kn$'dir. $X = \frac nk P$ matrisi program için olurludur ve değeri $\frac14 \langle L, X \rangle = \frac{n}{4k} \operatorname{tr}(LP) = \frac{n}{4k} \cdot \lambda k = \frac{n\lambda}{4}$'tür. Birinci maddeyle birlikte bu, en büyük değerdir.
:::

Bu sınır yuvarlamadan önce biliniyordu [@delormepoljak1993]. Genel olarak program daha iyidir. Üç yapraklı bir yıldızın Laplace matrisinin özdeğerleri 0, 1, 1, 4'tür, dolayısıyla özdeğer sınırı $\frac{4 \cdot 4}{4} = 4$'tür. Program 3 der, çünkü hiçbir terim 1'den büyük değildir ve en büyük kesim 3'tür.

::: example ex:sdpr-petersen (Petersen çizgesi)
Petersen çizgesinin (@def:graph-petersen), derecesi 3 olan 10 köşesi ve 15 ayrıtı vardır. Komşu iki köşenin ortak komşusu yoktur, komşu olmayan farklı iki köşenin ise tam olarak bir ortak komşusu vardır. $A$ komşuluk matrisi ve bütün elemanları 1 olan $J$ matrisi için bu $A^2 = 3I + (J - I - A)$, yani $A^2 + A - 2I = J$ der. Elemanlarının toplamı 0 olan, $\mu$ özdeğerli bir özvektör alın. O zaman $\mu^2 + \mu - 2 = 0$'dır, dolayısıyla $\mu$, 1 ya da $-2$'dir. Bütün elemanları 1 olan vektörün özdeğeri 3'tür. $A$'nın izi 0'dır, dolayısıyla $-2$ ortaya çıkmak zorundadır.

Demek ki $L = 3I - A$ için en büyük özdeğer $3 + 2 = 5$'tir. Beş elemanlı bir kümenin her çifti her öbür çifte götürülebilir, dolayısıyla ikinci madde uygulanır: programın değeri $\frac{10 \cdot 5}{4} = 12.5$'tir. Bir kesimin ayrıt sayısı bir tam sayıdır, dolayısıyla hiçbir kesimin 12'den çok ayrıtı yoktur. $2^9$ bölmenin hepsi üzerinden arama, 12 ayrıtlı bir bölme bulur.
:::

## Bütün döngüler

::: proposition prop:sdpr-cycle (Döngüler için değer) {lean="none: Mathlib has SimpleGraph.cycleGraph, but not the program"}
$n \ge 3$ olsun ve $C_n$ döngüsünün bütün ağırlıkları 1 olsun. O zaman
$$ \operatorname{sdp}(C_n) = \begin{cases} n & \text{eğer } n \text{ çift sayıysa,} \\ \frac n2 \bigl( 1 + \cos \frac\pi n \bigr) & \text{eğer } n \text{ tek sayıysa.} \end{cases} $$
En büyük kesimin, çift sayı olan $n$ için $n$ ayrıtı, tek sayı olan $n$ için $n - 1$ ayrıtı vardır.
:::

::: proof
*Kesim.* Döngünün çevresindeki bir yürüyüşte taraf çift sayıda kez değişir. Demek ki tek sayı olan $n$ için en çok $n - 1$ ayrıt kesilir ve dönüşümlü işaretler buna ulaşır. Çift sayı olan $n$ için dönüşümlü işaretler $n$ ayrıtın hepsini keser.

*Çift sayı olan $n$ için sınır.* Hiçbir terim 1'den büyük değildir, dolayısıyla değer en çok $n$'dir ve en büyük kesimin değeri budur.

*Tek sayı olan $n$ için vektörler.* $\varphi = \frac{n-1}{n} \pi$ ve $v_j = (\cos j\varphi, \sin j\varphi)$ olsun. $n\varphi = (n-1)\pi$, $2\pi$'nin bir katı olduğundan $v_n$'den $v_1$'e adım da $\varphi$ kadar bir dönmedir. Demek ki her ayrıt $\frac12 (1 - \cos\varphi) = \frac12 (1 + \cos\frac\pi n)$ sayar.

*Tek sayı olan $n$ için sınır.* $k = 0, \dots, n - 1$ için $z_k$, elemanları $j = 1, \dots, n$ için $e^{2\pi i k j / n}$ olan karmaşık vektör olsun. O zaman
$$ (L z_k)_j = 2 z_k(j) - z_k(j-1) - z_k(j+1) = \Bigl( 2 - 2 \cos \frac{2\pi k}{n} \Bigr) z_k(j) . $$
Farklı iki $z_k$ vektörü, bir geometrik serinin toplamı gereğince ortogonaldir. Demek ki bu $n$ sayı $L$'nin bütün özdeğerleridir. En büyüğü, $\frac{2\pi k}{n}$'nin $\pi$'ye en yakın olduğu $k$'ye aittir. Bu $k = \frac{n-1}{2}$'dir ve $\lambda = 2 - 2\cos\varphi = 2 + 2\cos\frac\pi n$ olur. @prop:sdpr-eigenvalue-bound gereğince değer en çok $\frac{n\lambda}{4} = \frac n2 (1 + \cos\frac\pi n)$'dir.
:::

Tek sayı olan $n$ için program $n$'nin $\frac n2 (1 - \cos\frac\pi n)$ kadar altında kalır ve bu, $\frac{\pi^2}{4n}$'ye yakındır. Kesim $n$'nin 1 altında kalır. Kesimin programa oranı $n = 3$ için $0.8889$, $n = 5$ için $0.8845$ ve $n = 7$ için $0.9018$'dir. Tek sayı olan daha büyük $n$'ler için en az $\frac{n-1}{n} \ge \frac89$'dur, dolayısıyla en kötü döngü $n = 5$'tir. @fig:sdpr-cycles iki payı karşılaştırır.

::: figure fig:sdpr-cycles {fig=c7-sdpr-cycles width=0.9}
Köşe sayısı 3'ten 15'e kadar olan döngüler için, ayrıtların programın saydığı payı (daireli düz çizgi) ve bir en büyük kesimde bulunan payı (kareli kesikli çizgi). Köşe sayısı çift olan döngüler için ikisi de 1'dir. Köşe sayısı tek olan döngüler için iki payın arası açıktır ve bu açıklık döngü büyüdükçe daralır.
:::

## Sabit bu program için en iyisidir

Beş köşeli döngünün oranı $0.8845$'tir; $\alpha_{\mathrm{GW}} = 0.8786$'ya yakın, ama onun üstündedir. Oranı daha küçük olan bir çizge var mıdır? Bu soruyu Feige ve Schechtman cevapladı [@feigeschechtman2002]. Teoremlerini ispatsız ifade ediyoruz: her $\varepsilon > 0$ için $\operatorname{opt} < (\alpha_{\mathrm{GW}} + \varepsilon) \operatorname{sdp}(G)$ olan bir çizge vardır. Onların çizgelerinin, çok boyutlu bir küreye yayılmış çok sayıda köşesi vardır. Bunların herhangi ikisi, aralarındaki açı $\theta^*$'a yakın ya da ondan büyükse birleştirilir. Demek ki @eq:sdpr-sandwich içindeki sol eşitsizlik iyileştirilemez. Daha iyi bir sabitin bir ispatı, $\operatorname{sdp}(G, w)$'den daha güçlü bir sınır kullanmak zorundadır. Bu, başka algoritmalar hakkında hiçbir şey söylemez, bkz. Kısım 11.9.

::: check chk:sdpr-bound
1. $\operatorname{sdp}(C_4)$'ü ve dualin bir optimal çözümünü bulun.
2. Ağırlıkları 1 olan bir çizge için programın değeri 100'dür. En büyük kesim hakkında ne bilirsiniz?
3. $K_4$ tam çizgesinin Laplace matrisinin özdeğerleri 0, 4, 4, 4'tür. Programın değerini ve en büyük kesimi bulun.
4. @prop:sdpr-eigenvalue-bound önermesinin ikinci maddesinin ispatı, üç yapraklı yıldız için neden başarısız olur?
:::
