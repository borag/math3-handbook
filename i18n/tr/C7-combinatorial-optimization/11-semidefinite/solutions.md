---
title: Çözümler
source: content/C7-combinatorial-optimization/11-semidefinite/solutions.md
source_hash: "2f7bd0dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sdpr-opening
1. Aralarındaki açılar 120 derece olan oklar alın. Değer $3 \cdot \frac12 (1 + \frac12) = \frac94$'tür. Rastgele bir doğru ortalama olarak $3 \cdot \frac23 = 2$ çift ayırır ve en büyük kesimin 2 ayrıtı vardır.
2. Sırayla iki karşıt ok, $e, -e, e, -e, e, -e$. Her terim 1'dir ve değer 6'dır. Hiçbir okun üzerinden geçmeyen her doğru altı çiftin hepsini ayırır.
3. Bir odadaki yan yana üç kişi, birlikte kalan iki çifttir. Demek ki 5 çiftin en çok 3'ü ayrılır.
:::

::: answer chk:sdpr-vectors
1. 1 elemanı $v_1 = v_2$ der. Demek ki $x_{23} = v_2 \cdot v_3 = v_1 \cdot v_3 = 0$'dır ve bu, olanaklı tek sayıdır. $v_3$, $v_1$'e ortogonalken bu gerçekleşir.
2. Değeri 5 olan $v_1 = -v_2$'yi ve toplamı 5 olan $y = (\frac52, \frac52)$'yi alın. $\operatorname{Diag}(y) - \frac14 L$ matrisinin bütün elemanları $\frac54$'tür, dolayısıyla matris pozitif yarı tanımlıdır.
3. Evet. Bütün $i \neq j$ için $2 - 2 v_i \cdot v_j \ge t$ kısıtlarıyla bir $t$ sayısını maksimize edin. $t$ sayısı burada en az 0'dır, dolayısıyla bir $v_0$ vektörü daha alıp $t = v_0 \cdot v_0$ yazabiliriz ve bütün koşullar iç çarpımlara göre doğrusaldır.
4. $v_1 = v_2$ der. 1 ve 2 köşeleri aynı tarafta olmak zorundadır.
:::

::: answer chk:sdpr-rounding
1. İki sayı da $\frac12$'dir.
2. Bir tarafın vektörü $e$, öbürününki $-e$'dir. $g \cdot e$ sayısı 1 olasılıkla 0 değildir ve o zaman düzlem iki tarafı ayırır. Bütün ayrıtlar kesilir.
3. Bütün köşeler aynı taraftadır ve kesim boştur. Bu çözümün değeri $Z = 0$'dır, dolayısıyla teorem 0 vaat eder. Çözüm olurludur, ama genel olarak optimal değildir.
4. $\theta = 90^\circ$ ve $\theta = 180^\circ$ için. Tabloya ve @fig:sdpr-constant içindeki resme göre 90 dereceden önce düzlemin, 90 ile 180 derece arasında programın sayısı daha büyüktür.
:::

::: answer chk:sdpr-bound
1. Döngü iki parçalıdır, dolayısıyla değer 4'tür. En büyük özdeğer $2 - 2\cos\pi = 4$'tür ve $y = (1, 1, 1, 1)$ dualin bir optimal çözümüdür.
2. @eq:sdpr-sandwich gereğince en az $87.856$ ayrıtı vardır ve bu sayı bir tam sayıdır. Demek ki 88 ile 100 arasında ayrıtı vardır.
3. Bütün permütasyonlar ağırlıkları korur, dolayısıyla değer $\frac{4 \cdot 4}{4} = 4$'tür. Her tarafta iki köşe, 4 ayrıtlı bir kesim verir.
4. Ayrıtları koruyan hiçbir permütasyon merkezi bir yaprağa götürmez. Demek ki $P$'nin köşegen elemanlarının eşit olması gerekmez. 4'ün özvektörünün elemanı merkezde 3, yapraklarda $-1$'dir, dolayısıyla köşegen elemanları $\frac{9}{12}$ ve $\frac{1}{12}$'dir.
:::

::: answer chk:sdpr-solve
1. Hayır. Matris olurlu değildir; ayrıca olurlu bir matrisin değeri de, matris optimal değilse bir üst sınır değildir. Bir üst sınır, onarımından sonra dualden gelir.
2. $n = 3$ için $\frac{2 \cdot 3}{2} = 3$'tür, dolayısıyla 2 boyut. $n = 10$ için $\frac{4 \cdot 5}{2} = 10$'dur, dolayısıyla 4 boyut.
3. Yürüyüşte. $X$ optimalse değer iki yönde de büyüyemez, dolayısıyla $t$'nin çarpanı 0'dır. Yalnızca olurlu bir $X$ için değer, sona giden yolda düşebilir.
:::

::: answer chk:sdpr-quadratic
1. Form işaretler için $(x_1 + \dots + x_n)^2$, vektörler için $\lVert v_1 + \dots + v_n \rVert^2$'dir. İkisi de en çok $n^2$'dir ve hepsi eşitse eşitlik geçerlidir. O zaman yuvarlama her seferinde eşit işaretler ve $n^2$ değerini verir.
2. Terimler $0.25$ ve $\frac{1}{384} = 0.00260\ldots$'dır, toplamları $0.25260\ldots$'dır. Sonraki terimler $0.0001$'den azını ekler.
:::

::: answer chk:sdpr-two-sat
1. Literallerin vektörleri $-v_1$ ve $-v_2$'dir, dolayısıyla tümce $\frac14 (3 - v_0 \cdot v_1 - v_0 \cdot v_2 - v_1 \cdot v_2)$ sayar. $x$ ve $y$ ikisi de doğru: $\frac14 (3 - 3) = 0$. Biri doğru, biri yanlış: $\frac14 (3 - 1 + 1 + 1) = 1$. İkisi de yanlış: $\frac14 (3 + 1 + 1 - 1) = 1$.
2. İki tümcenin tam olarak biri doğrudur, dolayısıyla optimum 1'dir. Programın değeri bütün vektörler için $\frac12 (1 + v_0 \cdot v_1) + \frac12 (1 - v_0 \cdot v_1) = 1$'dir. Yuvarlamadan sonra tam olarak bir tümce doğrudur.
3. $0.878 \, m$'den çok tümce. Hilesiz bir para $\frac34 m$ verir.
:::

::: answer chk:sdpr-coloring
1. Her adımda $\frac67 \pi$, yani $154.28\ldots$ derece dönün. Yedi adımdan sonra üç tam dönüş yapmış oluruz. Komşular arasındaki açı 120 dereceden büyüktür.
2. $t = \log_3 27 + 2 = 5$ düzlem ve en çok $2^5 = 32$ renk.
3. İki tarafı 1 olasılıkla ayırır. Demek ki iki renkle bir boyama bulur.
:::

::: answer chk:sdpr-computing
1. En büyük kesim en çok 34'tür. Teorem bütün birim vektörler için geçerlidir, dolayısıyla en az bir düzlem $0.878 \cdot 31.2 = 27.3\ldots$ ya da daha çok ayrıt keser ve en büyük kesimin en az 28 ayrıtı vardır. Vektörlerin optimal olup olmadığını bilmiyoruz. En iyi değer 31.2 ile 34.9 arasındadır.
2. 1 köşesi için $s_1 = v_2 + v_3 = (0, 2)$'dir, dolayısıyla $v_1$, $(0, -1)$ olur. Adımdan önceki değer $\frac12 + \frac12 + 0 = 1$, adımdan sonraki değer $1 + 1 + 0 = 2$'dir. 2 köşesi için $s_2 = (0, -1) + (0, 1) = 0$'dır ve $v_2$ olduğu gibi kalır. 3 köşesi için de $s_3 = 0$'dır. Tur, en iyi değer olan $\frac94$'ün altındaki 2 değeriyle biter.
3. $0.95 > \frac{16}{17}$'dir, dolayısıyla Håstad'ın teoremi gereğince P = NP'dir.
:::

## Alıştırmalar

::: solution exr:sdpr-two-vertices
Program şudur: $-1 \le s \le 1$ için $\frac w2 (1 - s)$'yi maksimize edin, çünkü $s = v_1 \cdot v_2$ tam olarak bu değerleri alır. $w > 0$ için en iyi $s$, $-1$'dir ve değer $w$'dir. Bu, iki köşeyi ayıran kesimdir. $w < 0$ için en iyi $s$, 1'dir ve değer 0'dır. Bu, boş kesimdir. Demek ki iki durumda da değer bir kesimin ağırlığıdır.
:::

::: solution exr:sdpr-bipartite
Hiçbir $\frac12 (1 - v_i \cdot v_j)$ terimi 1'den büyük değildir, dolayısıyla değer en çok $W$ toplam ağırlığıdır. Bir $e$ birim vektörü alın; bir tarafa $e$'yi, öbür tarafa $-e$'yi verin. Bütün terimler 1'dir, dolayısıyla değer $W$'dir.

Optimal bir çözümde her terim 1'dir, çünkü bütün ağırlıklar pozitiftir. Demek ki her ayrıt için $v_i \cdot v_j = -1$ ve $v_j = -v_i$'dir. Bir köşede $e$ vektörüyle başlayın. Çizge bağlantılıdır, dolayısıyla öbür bütün vektörler belirlenir: bu köşenin tarafında $e$, öbür tarafta $-e$'dirler. Optimal çözümler tam olarak bunlardır; her $e$ birim vektörü için bir tane vardır.
:::

::: solution exr:sdpr-right-angle
1. Olasılık $\frac{90}{180} = \frac12$'dir.
2. Üç çiftin her biri $\frac12$ olasılıkla ayrılır, dolayısıyla beklenen sayı $\frac32$'dir.
3. Bir düzlem ya hiçbir çifti ayırmaz ya da tam olarak iki çifti ayırır, çünkü üç işaretin ya hepsi eşittir ya da 2'ye 1 bölünürler. $p$, iki çiftin ayrılma olasılığı olsun. O zaman $2p = \frac32$'dir, dolayısıyla $p = \frac34$'tür. Üçü de $\frac14$ olasılıkla aynı taraftadır.
:::

::: solution exr:sdpr-three-by-three
*Birinci matris: evet.* $v_1 = (1, 0)$, $v_2 = (0, 1)$ ve $v_3 = (0.8, 0.6)$ alın. Bir boyut yetmez, çünkü $v_1 \cdot v_2 = 0$'dır.

*İkinci matris: hayır.* Vektörler varsa
$$ \lVert v_2 + v_3 - 1.8 \, v_1 \rVert^2 = 2 + 2 \cdot 0.1 - 2 \cdot 1.8 \cdot 1.8 + 1.8^2 = 2.2 - 3.24 < 0 , $$
ki bu olanaksızdır. Açılarla: $v_2$ ve $v_3$'ün ikisi de $v_1$'den 26 dereceden az uzaktır, ama aralarındaki açı 84 dereceden büyük olurdu.
:::

::: solution exr:sdpr-complete
$0 \le \lVert v_1 + \dots + v_n \rVert^2 = n + 2 \sum_{i<j} v_i \cdot v_j$'dir. Demek ki $i < j$ olan bütün $v_i \cdot v_j$'lerin toplamı en az $-\frac n2$'dir ve programın değeri şudur:
$$ \frac12 \Bigl( \frac{n(n-1)}{2} - \sum_{i<j} v_i \cdot v_j \Bigr) \le \frac12 \Bigl( \frac{n(n-1)}{2} + \frac n2 \Bigr) = \frac{n^2}{4} . $$
Vektörlerin toplamı 0 ise eşitlik geçerlidir. $n$ köşeli düzgün bir çokgenin köşeleri bunu sağlar; $n = 2$ için karşıt iki vektör sağlar.

Bir tarafında $k$ köşe olan bir kesimin $k(n - k)$ ayrıtı vardır. En büyüğünün çift sayı olan $n$ için $\frac{n^2}{4}$, tek sayı olan $n$ için $\frac{n^2 - 1}{4}$ ayrıtı vardır. Demek ki program çift sayı olan $n$ için kesindir, tek sayı olan $n$ için oran $1 - \frac{1}{n^2}$'dir.
:::

::: solution exr:sdpr-directed
*Madde 1.* $i$ köşesi $v_i = v_0$ ise $U$'dadır, $v_i = -v_0$ ise dışarıdadır. $i$'den $j$'ye giden yay, $i$ $U$'daysa ve $j$ değilse sayılır. İşaretler için bu şudur:
$$ \frac{1 + v_0 \cdot v_i}{2} \cdot \frac{1 - v_0 \cdot v_j}{2} = \frac{1 + v_0 \cdot v_i - v_0 \cdot v_j - v_i \cdot v_j}{4} . $$
Sağ yanın $w$ katının toplamını bütün birim vektörler üzerinden maksimize edin.

*Madde 2.* $1, 2, 3$ döngüsü için $v_0$'lı terimler birbirini götürür. Değer $\frac14 (3 - v_1 \cdot v_2 - v_2 \cdot v_3 - v_3 \cdot v_1)$'dir ve @ex:sdpr-triangle gereğince en çok $\frac14 (3 + \frac32) = \frac98$'dir; 120 derecelik açıları olan üç vektör buna ulaşır. Optimum 1'dir: bir ya da iki köşeli bir kümeden çıkan bir yay vardır.

*Madde 3.* $v_0 = (1, 0, 0)$ ve $v_i = (\frac12, \frac{\sqrt3}{2}, 0)$ alın. $v_j = (-\frac12, a, b)$ için $-\frac14 + \frac{\sqrt3}{2} a = -\frac12$ gerekir, dolayısıyla $a = -\frac{1}{2\sqrt3}$ ve $b^2 = 1 - \frac14 - \frac1{12} = \frac23$'tür. Program $\frac14 (1 + \frac12 + \frac12 + \frac12) = \frac58$ sayar.

$v_0, v_i, v_j$'nin üç çiftinden düzlem ya hiçbirini ya da ikisini ayırır. Açılar 60, 120 ve 120 derecedir, dolayısıyla çiftler $\frac13, \frac23, \frac23$ olasılıklarıyla ayrılır. Ayrılan iki çift $v_0, v_j$ ile $v_i, v_j$ ise yay sayılır. Bunun olasılığı $\frac12 (\frac23 + \frac23 - \frac13) = \frac12$'dir. Oran $\frac12 : \frac58 = 0.8 < \alpha_{\mathrm{GW}}$'dir. Demek ki $\alpha_{\mathrm{GW}}$ sabiti terim terim elde edilemez. @thm:sdpr-max-2sat teoreminin ispatı burada negatif bir sabit yüzünden başarısız olur: terim, $\frac12$ çarpanlı $\frac12 (1 \pm u \cdot v)$ sayılarının ve $-\frac12$ sabitinin toplamıdır:
$$ \frac{1 + v_0 \cdot v_i - v_0 \cdot v_j - v_i \cdot v_j}{4} = \frac12 \cdot \frac{1 + v_0 \cdot v_i}{2} + \frac12 \cdot \frac{1 - v_0 \cdot v_j}{2} + \frac12 \cdot \frac{1 - v_i \cdot v_j}{2} - \frac12 . $$
:::

::: solution exr:sdpr-triangles
*Madde 1.* $a, b, c$ işaretleri için $ab + bc + ac = \frac12 \bigl( (a + b + c)^2 - 3 \bigr) \ge \frac12 (1 - 3) = -1$'dir, çünkü üç işaretin toplamı tek sayıdır. Bu, birinci eşitsizliktir. İkincisi, $x_k$'nin yerinde $-x_k$ olan birinci eşitsizliktir. Demek ki her kesim hâlâ olurludur.

*Madde 2.* Birinci eşitsizliği 1, 2, 3 köşeleri ve 3, 4, 5 köşeleri için, ikincisini $i = 1$, $j = 5$, $k = 3$ ile kullanın:
$$ x_{12} + x_{23} + x_{13} \ge -1 , \qquad x_{34} + x_{45} + x_{35} \ge -1 , \qquad x_{15} - x_{35} - x_{13} \ge -1 . $$
Toplamda $x_{13}$ ve $x_{35}$ birbirini götürür ve $x_{12} + x_{23} + x_{34} + x_{45} + x_{15} \ge -3$ kalır. Demek ki değer en çok $\frac12 (5 + 3) = 4$'tür ve en büyük kesimin değeri budur.

*Madde 3.* Hayır. 1 ve 3 vektörleri arasındaki açı $360 - 288 = 72$ derecedir, dolayısıyla $x_{12} + x_{23} + x_{13} = 2 \cos 144^\circ + \cos 72^\circ = -1.309\ldots < -1$'dir.
:::

::: solution exr:sdpr-half
*Madde 1.* Bütün açılar $\frac\pi2$'dir, dolayısıyla her ayrıt $\frac12$ olasılıkla ayrılır ve beklenen ağırlık $\frac12 W$'dir. En az bir düzlem, en az ortalama kadarını verir.

*Madde 2.* Köşegeninde birler, dışında $-\frac{1}{n-1}$ olan matris, $J$ bütün elemanları 1 olan matris olmak üzere $\frac{n}{n-1} I - \frac{1}{n-1} J$'dir. Bir $z$ vektörü için kuadratik formu, Cauchy-Schwarz eşitsizliği gereğince $\frac{1}{n-1} \bigl( n \sum_i z_i^2 - (\sum_i z_i)^2 \bigr) \ge 0$'dır. Demek ki vektörleri @prop:sdpr-gram verir. Her ayrıt şu olasılıkla ayrılır:
$$ \frac1\pi \arccos \Bigl( -\frac{1}{n-1} \Bigr) = \frac12 + \frac1\pi \arcsin \frac{1}{n-1} \ge \frac12 + \frac{1}{\pi(n-1)} , $$
çünkü $0 \le t \le 1$ için $\arcsin t \ge t$'dir. Ağırlıklarla çarpın ve toplayın.
:::

::: solution exr:sdpr-corners
*Madde 1.* Köşegen dışındaki üç eleman 1 ya da $-1$'dir. Böyle bir matris $0 < t < 1$ ve $Y, Z \in K$ ile $(1 - t) Y + t Z$ ise her 1 elemanı, en çok 1 olan iki sayının bir ortalamasıdır, dolayısıyla ikisi de 1'dir. $-1$ için de aynısı geçerlidir. Demek ki $Y = Z$'dir.

*Madde 2.* $X$'in, düzlemde $v_1, v_2, v_3$ birim vektörleri olsun. Bunların hiçbir ikisi paralel değildir, çünkü hiçbir eleman 1 ya da $-1$ değildir. Düzlemdeki üç vektör, $c \neq 0$ olan bir $c_1 v_1 + c_2 v_2 + c_3 v_3 = 0$ denklemini sağlar. $c_i$'lerden biri 0 ise öbür iki vektör paraleldir. Demek ki bütün $c_i$'ler 0'dan farklıdır ve $c^{\mathsf T} X c = 0$'dır.

$0 < t < 1$ ile $X = (1 - t) Y + t Z$ olsun. $c^{\mathsf T} Y c$ ve $c^{\mathsf T} Z c$'nin ikisi de en az 0'dır ve ağırlıklı ortalamaları 0'dır, dolayısıyla ikisi de 0'dır. $Y$'nin $u_i$ vektörleri için bu $c_1 u_1 + c_2 u_2 + c_3 u_3 = 0$ der. Buna göre $c_3^2 = \lVert c_1 u_1 + c_2 u_2 \rVert^2 = c_1^2 + c_2^2 + 2 c_1 c_2 \, y_{12}$'dir ve bu denklem $y_{12}$'yi belirler. Aynısı $y_{13}$ ve $y_{23}$ için de geçerlidir. Demek ki $Y$'yi $c$ belirler ve $Y = Z = X$'tir.

*Madde 3.* $X$'in rankı 3 ise $X$ pozitif tanımlıdır. $x_{12}$'nin iki yöndeki küçük değişiklikleri $K$'de kalır, dolayısıyla $X$ köşe değildir. Rank 2 ise ve bir eleman $\pm 1$ ise, örneğin $x_{12} = \sigma$ ise, $v_2 = \sigma v_1$ ve $x_{23} = \sigma x_{13}$'tür. $-1 \le s \le 1$ için $x_{12} = \sigma$, $x_{13} = s$, $x_{23} = \sigma s$ olan matrisler $K$'de bir doğru parçasıdır. Rank 2 olduğundan $\lvert x_{13} \rvert < 1$'dir ve $X$ doğru parçasının içindedir. Rank 1 ise bütün vektörler $e$ ya da $-e$'dir ve $X$, birinci maddedeki dört matristen biridir.
:::

::: solution exr:sdpr-near-bipartite
*Madde 1.* $\beta = \frac12 (\pi - \theta) \in [0, \frac\pi2]$ koyun. O zaman $q = \frac12 (1 + \cos\theta) = \cos^2 \frac\theta2 = \sin^2 \beta$'dır. Ayrıt $1 - \frac\theta\pi = \frac{2\beta}{\pi}$ olasılıkla birlikte kalır. Sinüs $[0, \frac\pi2]$ üzerinde içbükeydir ve uçlarda 0 ve 1'dir, dolayısıyla $\frac{2\beta}{\pi} \le \sin\beta = \sqrt q$'dur.

*Madde 2.* Optimal vektörler için $q_{ij}$, $ij$ ayrıtındaki kayıp olsun. $\frac{w_{ij}}{W}$ ağırlıklarıyla ortalama kayıp $\sum_{ij} \frac{w_{ij}}{W} q_{ij} = x$'tir. Birinci madde gereğince, birlikte kalan ayrıtların beklenen ağırlığı en çok şudur:
$$ \sum_{ij} w_{ij} \sqrt{q_{ij}} = W \sum_{ij} \frac{w_{ij}}{W} \sqrt{q_{ij}} \le W \sqrt x , $$
çünkü karekök içbükeydir (@prop:jensen-finite). Demek ki kesimin beklenen ağırlığı en az $(1 - \sqrt x) W$'dir.

*Madde 3.* Tek sayı olan $n$ için program, $C_n$'nin ayrıtlarının $x = \frac12 (1 - \cos\frac\pi n) = \sin^2 \frac{\pi}{2n}$ kadarını, en büyük kesim ise $\frac1n$'ini kaybeder. Büyük $n$ için $\sqrt x \approx \frac{\pi}{2n}$'dir, dolayısıyla kesim yaklaşık $\frac2\pi \sqrt x$ kaybeder. Demek ki karekök gereklidir ve yalnızca önündeki çarpan daha iyi olabilir.
:::

::: solution exr:sdpr-dimension
*Madde 1.* $\mathbb{R}^1$'in birim vektörleri 1 ve $-1$'dir. Komşuların çarpımı en çok $-\frac12$'dir, dolayısıyla farklı işaretler alırlar. Bu, iki renkle bir boyamadır. Tersine, 1 ve $-1$ iki rengi bir vektör boyamasıdır.

*Madde 2.* Bir boyama varsa 120 derecelik açıları olan üç vektör kullanın. Şimdi düzlemde bir vektör boyaması verilmiş olsun. Çemberi, her biri ilk noktasını içeren ve son noktasını içermeyen 120 derecelik üç yaya bölün. Aynı yaydaki iki nokta arasındaki açı 120 dereceden küçüktür, dolayısıyla bunlar komşu değildir. Üç renk bu yaylardır.

*Madde 3.* Üçgen iki parçalı değildir ve üç renkle bir boyaması vardır, dolayısıyla boyut 2'dir. Petersen çizgesi beş köşeli bir döngü içerir, dolayısıyla iki parçalı değildir. Köşeleri $\{1, \dots, 5\}$'in çiftleridir ve ayrık çiftler komşudur. 1'i içeren çiftleri kırmızıya, 2'yi içeren ve 1'i içermeyen çiftleri maviye, $34, 35, 45$ çiftlerini yeşile boyayın. Aynı renkteki iki çiftin ortak bir elemanı vardır. Demek ki boyut yine 2'dir. Grötzsch çizgesinin üç renkle hiçbir boyaması yoktur, dolayısıyla 2 boyut yetmez ve @ex:sdpr-groetzsch 3 boyut kullanır. Boyut 3'tür.
:::

::: solution exr:sdpr-exactly-two
*Madde 1.* Farklı değişkenlerin iki literalini içeren bir tümce dört durumdan birinde yanlıştır, dolayısıyla $\frac34$ olasılıkla doğrudur. Beklenen ağırlık $\frac34 W$'dir. Para kullanmadan, değişkenlere birbiri ardına karar verin ve her seferinde, karar verilmemiş değişkenler rastgele kalırken doğru tümcelerin beklenen ağırlığının daha büyük olduğu değeri seçin. Beklenen ağırlık hiçbir zaman düşmez, bkz. @prop:lpro-derandomize. Sonunda, doğru tümcelerin ağırlığıdır.

*Madde 2.* Eşit ağırlıklı dört tümce alın: “$x$ ya da $y$”, “$x$ ya da $\neg y$”, “$\neg x$ ya da $y$”, “$\neg x$ ya da $\neg y$”. Doğruluk değerlerinin her seçimi bunların tam olarak birini yanlış yapar.
:::

::: solution exr:sdpr-derandomize
*Madde 1.* $h$'nin farklı $x_1, \dots, x_4$'teki dört değeri, $p$ asal sayısı modunda $a, b, c, d$'yi belirler, çünkü satırları $(1, x_i, x_i^2, x_i^3)$ olan matrisin determinantı $\prod_{i < j} (x_j - x_i) \not\equiv 0$'dır. $p \ge k \ge 18$ olduğundan dört farklı $x$ vardır. Demek ki $(a, b, c, d)$'nin $p^4$ seçimi, olanaklı $p^4$ değere birebir karşılık gelir. Buna göre dört değer bağımsızdır ve her biri $\{0, \dots, p-1\}$ üzerinde düzgün dağılımlıdır. O zaman $h - \frac{p-1}{2}$, $p = 2m + 1$ olmak üzere $\{-m, \dots, m\}$ üzerinde düzgün dağılımlıdır. Ortalaması 0, ikinci momenti $\frac{p^2 - 1}{12}$ ve dördüncü momenti $\frac{(p^2 - 1)(3p^2 - 7)}{240}$'tır. Demek ki $\mathbb{E}[\sigma^2] = 1$'dir ve
$$ \mathbb{E}[\sigma^4] = \frac{144}{(p^2-1)^2} \cdot \frac{(p^2 - 1)(3p^2 - 7)}{240} = \frac35 \cdot \frac{3p^2 - 7}{p^2 - 1} < \frac95 < 3 . $$

*Madde 2.* $s_1, \dots, s_k$, $S$'nin satırları olsun ve $v, w$, $v_i$ vektörlerinden ikisi olsun. O zaman iki yeni vektörün iç çarpımı, $Y_a = (s_a \cdot v)(s_a \cdot w)$ olmak üzere $\frac1k \sum_a Y_a$'dır. $\mathbb{E}[Y_a] = \sum_x v(x) w(x) = v \cdot w$'dir. $a \neq b$ için $Y_a Y_b$ çarpımı, $a$ satırının iki elemanını ve $b$ satırının iki elemanını içeren terimlerin bir toplamıdır. En çok dört farklı eleman ortaya çıkar, dolayısıyla bunlar bağımsızdır ve $\mathbb{E}[Y_a Y_b] = \mathbb{E}[Y_a] \mathbb{E}[Y_b]$'dir.

Bir satır için kareyi açın. $s_a$'nın dört elemanının bir çarpımının ortalaması, elemanlar ikişer ikişer eşit değilse 0'dır. Bu şunu verir:
$$ \mathbb{E}[Y_a^2] = \sum_x v(x)^2 w(x)^2 \, \mathbb{E}[\sigma^4] + \sum_{x \neq y} \bigl( v(x)^2 w(y)^2 + 2 v(x) w(x) v(y) w(y) \bigr) \le 1 + 2 (v \cdot w)^2 , $$
çünkü $\mathbb{E}[\sigma^4] \le 3$'tür ve $v, w$'nin uzunluğu 1'dir. Demek ki $Y_a$'nın varyansı en çok $1 + (v \cdot w)^2 \le 2$'dir. $\mathbb{E}[Y_a Y_b] = \mathbb{E}[Y_a] \mathbb{E}[Y_b]$ olan $k$ sayının ortalamasının varyansı, varyansların toplamının $k^2$'ye bölümüdür, dolayısıyla en çok $\frac2k$'dir.

*Madde 3.* İki köşe için $A = \lVert u_i \rVert^2 - 1$ ve $B = \lVert u_j \rVert^2 - 1$ olsun. İkisi de sıfır vektörü değilse $u_i \cdot u_j = \lVert u_i \rVert \lVert u_j \rVert \, \hat u_i \cdot \hat u_j$'dir ve bu, bunlardan biri 0 ise de doğrudur. Demek ki
$$ \lvert \hat u_i \cdot \hat u_j - u_i \cdot u_j \rvert \le \bigl\lvert 1 - \lVert u_i \rVert \lVert u_j \rVert \bigr\rvert \le \lvert A \rvert + \lvert B \rvert . $$
Son adım geçerlidir, çünkü $\lVert u_i \rVert \lVert u_j \rVert$, $1 + A$ ve $1 + B$ karelerinin küçüğü ile büyüğü arasındadır. İkinci madde ve $\mathbb{E}[\lvert Y \rvert] \le \sqrt{\mathbb{E}[Y^2]}$ gereğince $\lvert A \rvert$, $\lvert B \rvert$ ve $\lvert u_i \cdot u_j - v_i \cdot v_j \rvert$ sayılarının her birinin ortalaması en çok $\sqrt{2/k}$'dir. Demek ki $\hat u_i \cdot \hat u_j$, $v_i \cdot v_j$'den ortalama olarak en çok $3 \sqrt{2/k}$ kadar farklıdır ve programın $\hat u_i$ vektörlerindeki beklenen değeri en az şudur:
$$ \operatorname{sdp}(G, w) - \frac W2 \cdot 3 \sqrt{2/k} \ge \Bigl( 1 - 3 \sqrt{2/k} \Bigr) \operatorname{sdp}(G, w) \ge (1 - \delta) \operatorname{sdp}(G, w) . $$
Burada $W \le 2 \operatorname{opt} \le 2 \operatorname{sdp}(G, w)$ ve $k \ge 18 / \delta^2$ eşitsizliklerini kullandık. $a, b, c, d$'nin en az bir seçimi, ortalama kadar ya da ondan daha iyidir.

*Madde 4.* $\mathbb{R}^k$'de herhangi $n$ vektör $\hat u_1, \dots, \hat u_n$ alın ve $g \cdot \hat u_i$ sayılarının hiçbirinin 0 olmadığı bütün $g$'lerin $(\operatorname{sign}(g \cdot \hat u_i))_{i \le n}$ işaret örüntülerini sayın. $f(n, k)$, vektörlerin bütün seçimleri üzerinden en büyük sayı olsun. $k = 1$ ve $n = 1$ için en çok 2'dir. $n, k \ge 2$ olsun. $n$ vektörün her örüntüsü ilk $n - 1$ vektörün bir örüntüsünü verir. Böyle bir örüntü iki örüntüden geliyorsa, ilk $n - 1$ vektörde işaretleri aynı, $\hat u_n$'de işaretleri farklı olan $g$ ve $g'$ vardır. $g$'den $g'$'ye giden doğru parçası üzerinde $z \cdot \hat u_n = 0$ olan bir $z$ noktası vardır ve onun ilk $n - 1$ vektördeki işaretleri hâlâ aynıdır. Demek ki örüntü, bu vektörlerin $k - 1$ boyutlu $\{ z : z \cdot \hat u_n = 0 \}$ uzayına izdüşümlerinden de gelir. Böyle en çok $f(n - 1, k - 1)$ örüntü vardır. Tümevarımla
$$ f(n, k) \le f(n - 1, k) + f(n - 1, k - 1) \le 2 (n-1)^{k-1} + 2 (n-1)^{k-2} = 2 n (n-1)^{k-2} \le 2 n^{k-1} . $$

Örüntüleri bulmak için vektörleri birbiri ardına alın ve ilk $j$ vektörün bütün örüntülerinin listesini tutun. Listedeki her $\varepsilon$ örüntüsü ve sonraki vektörün her işareti için, $i \le j + 1$ olan $\varepsilon_i \, \hat u_i \cdot g \ge 1$ eşitsizliklerinin bir $g \in \mathbb{R}^k$ çözümü olup olmadığını test edin. Bir çözümleri varsa @thm:pldy-faces teoreminin üçüncü ve dördüncü maddelerini kullanabiliriz. Bunlar, eşitsizliklerin en çok $k$ tanesinden oluşan ve şu özelliği taşıyan bir küme verir: bunları denklem yaparsak denklemlerin bütün çözümleri öbür eşitsizlikleri sağlar. Bu yüzden en çok $k$ eşitsizlikten oluşan bütün kümeleri deneriz, doğrusal denklemleri çözeriz ve bir çözümü test ederiz. Sabit $k$ için bunlar, en çok $4 n^{k-1}$ adayın her biri için polinom sayıda küçük sistemdir.

*Madde 5.* $\delta$ sabit olduğundan $k$ sabittir. $r \le n$ alabiliriz. $kr$ ile $2kr$ arasında, ispatsız kullandığımız Bertrand postulatı gereğince bir asal sayı vardır. Demek ki $p \le 2kn$'dir. $a, b, c, d$'nin $p^4$ seçiminin hepsini deneyin ve değeri en büyük olan $\hat u_i \in \mathbb{R}^k$ vektörlerini saklayın; bu değer en az $(1 - \delta) \operatorname{sdp}(G, w)$'dir. @thm:sdpr-goemans-williamson gereğince bu vektörler için rastgele bir düzlemin beklenen ağırlığı en az $\alpha_{\mathrm{GW}} (1 - \delta) \operatorname{sdp}(G, w)$'dir. Düzlem 1 olasılıkla hiçbir $\hat u_i$'yi içermez, dolayısıyla kesimi dördüncü maddenin bölmeleri arasındadır. Listedeki en iyi bölmenin ağırlığı en az bu kadardır.
:::

::: solution exr:sdpr-clusters
*Madde 1.* Grupları numaralayın ve $k$ numaralı gruptaki fotoğraflara $e_k$ birim vektörünü verin. O zaman $v_i \cdot v_j$ aynı grupta 1, aksi hâlde 0'dır, dolayısıyla vektörler olurludur ve program kazancı sayar.

*Madde 2.* İki düzlem bağımsızdır, dolayısıyla olasılık, $s = \frac\theta\pi$ olmak üzere $(1 - s)^2$'dir. $v_i \cdot v_j \ge 0$ koşulu $0 \le s \le \frac12$ der.

*Madde 3.* Çiftin beklenen kazancı $p_{ij} (1 - s)^2 + m_{ij} (2s - s^2)$'dir ve program $p_{ij} \cos \pi s + m_{ij} (1 - \cos \pi s)$ sayar. Demek ki $0 \le s \le \frac12$ için şunlar gerekir:
$$ (1 - s)^2 \ge \tfrac34 \cos \pi s \qquad \text{ve} \qquad 2s - s^2 \ge \tfrac34 (1 - \cos \pi s) . $$
Birincisi için $f(s) = (1 - s)^2 - \frac34 \cos \pi s$ olsun. İkinci türev $2 + \frac34 \pi^2 \cos \pi s$ pozitiftir, dolayısıyla $f$ dışbükeydir ve teğetlerinin her birinin altına inmez. $s_0 = 0.23$'te $f(s_0) = 0.0303\ldots$ ve $f'(s_0) = 0.018\ldots$'dir. Demek ki $0 \le s \le s_0$ için $f(s) \ge 0.030 - 0.019 \cdot 0.23 > 0$, daha büyük $s$ için $f(s) \ge 0.030$'dur.

İkincisi için $h(s) = 2s - s^2 - \frac34 + \frac34 \cos \pi s$ olsun. İkinci türev $-2 - \frac34 \pi^2 \cos \pi s$ negatiftir, dolayısıyla $h$ içbükeydir. $h(0) = 0$ ve $h(\frac12) = 1 - \frac14 - \frac34 = 0$ olduğundan $h$ bunların arasında en az 0'dır.

$p_{ij}$ ve $m_{ij}$ ile çarpın ve bütün çiftler üzerinden toplayın. Beklenen kazanç programın değerinin en az $\frac34$ katıdır, dolayısıyla olanaklı en iyi kazancın da en az $\frac34$ katıdır.
:::

::: solution exr:sdpr-clebsch
*Madde 1.* $x$ ve $x'$ kelimeleri yalnızca $k$ numaralı yerde farklıysa $z_a(x') = (-1)^{a_k} z_a(x)$'tir. Bütün yerlerde farklılarsa $\lvert a \rvert$, $a$'daki birlerin sayısı olmak üzere $z_a(x') = (-1)^{\lvert a \rvert} z_a(x)$'tir. Demek ki $z_a$, $L$'nin şu özdeğerli bir özvektörüdür:
$$ 5 - \sum_{k=1}^{4} (-1)^{a_k} - (-1)^{\lvert a \rvert} = 1 + 2 \lvert a \rvert - (-1)^{\lvert a \rvert} . $$
$\lvert a \rvert = 0, 1, 2, 3, 4$ için bu $0, 4, 4, 8, 8$'dir. Farklı iki $z_a$ vektörü ortogonaldir: $a$ ile $b$, $k$ numaralı yerde farklıysa, yalnızca $k$ numaralı yerde farklı olan çiftler hâlinde alınan $x$ kelimeleri, birbirini götüren $\pm 1$ terimleri verir. Demek ki 16 özvektörlü bir tabanımız vardır ve özdeğerler bir kez 0, on kez 4 ve beş kez 8'dir.

*Madde 2.* İki $x$ ve $y$ kelimesi için, her kelimeye 2 modunda $x + y$'yi ekleyen permütasyon ayrıtları korur ve $x$'i $y$'ye götürür. @prop:sdpr-eigenvalue-bound gereğince değer $\frac{16 \cdot 8}{4} = 32$'dir. Çizgenin $\frac{16 \cdot 5}{2} = 40$ ayrıtı vardır. Birlerinin sayısı çift sayı olan kelimeleri bir tarafa koyun. O zaman bir biti değiştiren 32 ayrıtın hepsi kesilir. Demek ki en büyük kesimin 32 ayrıtı vardır ve program kesindir.

*Madde 3.* Bütün açılar $\arccos(-\frac35) = 126.86\ldots$ derecedir, dolayısıyla düzlem her ayrıtı $0.7048\ldots$ olasılıkla ayırır. Beklenen kesim $40 \cdot 0.7048\ldots = 28.19\ldots$'dur ve bu, 32'nin $\%88.1$'idir. En büyük kesim, tek boyutta vektörleri olan başka bir optimal çözümdür ve rastgele düzlem onu korur. Demek ki yuvarlama, çözücünün bulduğu optimal çözüme bağlıdır.
:::

::: solution exr:sdpr-two-over-pi
*Madde 1.* $A$, $\frac{1}{N^2} > 0$ çarpanlı bir iç çarpım tablosudur, dolayısıyla $A \succeq 0$'dır. $\sum_i v_i v_i^{\mathsf T}$'nin $(k, l)$ elemanı $\sum_i v_i(k) v_i(l)$'dir. $k = l$ için her terim $\frac1d$'dir ve toplam $\frac Nd$'dir. $k \neq l$ için terimlerin yarısı $\frac1d$, yarısı $-\frac1d$'dir, dolayısıyla toplam 0'dır.

*Madde 2.* Şu eşitlikler geçerlidir:
$$ \sum_{k,l} M_{kl}^2 = \frac{1}{N^2} \sum_{k,l} \sum_{i,j} u_i(k) v_i(l) u_j(k) v_j(l) = \frac{1}{N^2} \sum_{i,j} (u_i \cdot u_j)(v_i \cdot v_j) = \sum_{i,j} a_{ij} \, u_i \cdot u_j . $$
Bu sayıya $F$ deyin. Ayrıca $F = \sum_{k,l} M_{kl} \cdot \frac1N \sum_i u_i(k) v_i(l) = \frac1N \sum_i u_i \cdot M v_i$'dir. $u_i$'ler birim vektör olduğundan Cauchy-Schwarz eşitsizliğini iki kez kullanmak şunu verir:
$$ F \le \frac1N \sum_i \lVert M v_i \rVert \le \sqrt{ \frac1N \sum_i \lVert M v_i \rVert^2 } = \sqrt{ \operatorname{tr} \Bigl( M \cdot \frac1N \sum_i v_i v_i^{\mathsf T} \cdot M^{\mathsf T} \Bigr) } = \sqrt{ \frac Fd } . $$
Demek ki $F^2 \le \frac Fd$ ve $F \le \frac1d$'dir. $u_i = v_i$ için $M = \frac1d I$ ve $F = d \cdot \frac{1}{d^2} = \frac1d$ elde ederiz. Demek ki bu vektörler optimaldir.

*Madde 3.* Sabit $i$ ve rastgele $j$ için elemanların işaretlerinin $d$ çarpımı bağımsız ve hilesiz $\eta_1, \dots, \eta_d$ işaretleridir ve $T = \frac1d \sum_k \eta_k$'dır. $(\sum_k \eta_k)^2$'nin ortalaması $d$'dir. Dördüncü kuvvette yalnızca eşit çiftlerden oluşan çarpımların ortalaması 0'dan farklıdır: $d$ tane $\eta_k^4$ terimi ve $3 d(d-1)$ tane $\eta_k^2 \eta_l^2$ terimi. Demek ki ortalama $3d^2 - 2d$'dir. Buna göre $\mathbb{E}[T^2] = \frac1d$ ve $\mathbb{E}[T^4] = \frac{3d^2 - 2d}{d^4} \le \frac{3}{d^2}$'dir.

*Madde 4.* @eq:sdpr-series gereğince $c_k > 0$ olmak üzere $t \arcsin t = t^2 + \sum_{k \ge 1} c_k t^{2k+2}$'dir. $\lvert t \rvert \le 1$ ve $k \ge 1$ için $t^{2k+2} \le t^4$'tür. $t = 1$'de seri $\sum_{k \ge 1} c_k = \frac\pi2 - 1$ der.

*Madde 5.* @eq:sdpr-arcsine gereğince beklenen değer $\frac2\pi \sum_{i,j} a_{ij} \arcsin(v_i \cdot v_j)$'dir. Bu, $T \arcsin T$'nin bütün $i, j$ ikilileri üzerinden ortalamasının $\frac2\pi$ katıdır ve üçüncü ve dördüncü maddeler gereğince
$$ \frac2\pi \, \mathbb{E}[T \arcsin T] \le \frac2\pi \Bigl( \frac1d + \Bigl( \frac\pi2 - 1 \Bigr) \frac{3}{d^2} \Bigr) < \frac2\pi \Bigl( 1 + \frac2d \Bigr) \frac1d , $$
çünkü $3 (\frac\pi2 - 1) = 1.712\ldots$'dir. Programın değeri ikinci madde gereğince $\frac1d$'dir. Demek ki her $\varepsilon > 0$ için, yuvarlamanın ortalama olarak programın değerinin $\frac2\pi + \varepsilon$ katından azını elde ettiği bir $A \succeq 0$ matrisi ve optimal vektörler vardır. @thm:sdpr-nesterov içinde daha büyük hiçbir sabit duramaz.

*Madde 6.* $x_i = \sqrt d \, v_i(1)$, yani birinci elemanın işareti olsun. O zaman $\sum_{i,j} a_{ij} x_i x_j = \lVert \frac1N \sum_i x_i v_i \rVert^2$'dir. Birinci madde gereğince içindeki toplam, $\frac Nd I$'nin birinci sütununun $\sqrt d$ katıdır. Demek ki değer $\bigl( \frac{\sqrt d}{d} \bigr)^2 = \frac1d$'dir. Program bu matris için kesindir ve çarpanı yalnızca bu vektörlerin yuvarlanması kaybeder.
:::

::: solution exr:sdpr-cubic
Programı $\frac{r(r+1)}{2} > n$ olan en küçük $r$ boyutuyla çözdük ve sertifika için $q = 10000$ aldık. Tablo, her büyüklükte on çizge için, kesimin sınıra oranını gösterir.

| $n$ | bir düzlem, ortalama | 100'ün en iyisi, en düşük | 100'ün en iyisi, ortalama | 100'ün en iyisi, en yüksek |
| --- | ---: | ---: | ---: | ---: |
| 10 | 0.924 | 0.947 | 0.964 | 0.996 |
| 20 | 0.921 | 0.937 | 0.960 | 0.973 |
| 50 | 0.922 | 0.955 | 0.968 | 0.977 |

Tek bir düzlem ortalama olarak yaklaşık $\%92$ elde eder ve bu, $\alpha_{\mathrm{GW}} = 0.8785\ldots$'in üstündedir. Ayrıtların açıları dağılmıştır ve yalnızca 133.56 dereceye yakın ayrıtlar sabitin söylediği kadar kaybeder. 100 düzlemin en iyisi yaklaşık $\%96$ elde eder. $\%100$'e kadar eksik kalan parça kesimin de sınırın da kusuru olabilir. Sizin sayılarınız rastgele çizgelerinize bağlıdır, ama en iyi kesim hiçbir zaman sınırın üstünde olamaz. Bu tabloyu `examples/C7/maxcut` içindeki `TestCubic` fonksiyonu yapar.
:::

::: solution exr:sdpr-lean-gram
$z$'deki kuadratik form, $\sum_i z_i v_i$'nin uzunluğunun karesidir.

```lean
import Mathlib

open Matrix

theorem table_posSemidef {n d : ℕ} (v : Fin n → EuclideanSpace ℝ (Fin d)) :
    (Matrix.of fun i j => inner ℝ (v i) (v j)).PosSemidef := by
  refine .of_dotProduct_mulVec_nonneg ?_ fun z => ?_
  · ext i j
    simp [real_inner_comm]
  · have h : star z ⬝ᵥ ((Matrix.of fun i j => inner ℝ (v i) (v j)) *ᵥ z)
        = inner ℝ (∑ i, z i • v i) (∑ j, z j • v j) := by
      simp only [dotProduct, mulVec, star_trivial, of_apply, sum_inner, inner_sum,
        real_inner_smul_left, real_inner_smul_right, Finset.mul_sum]
      refine Finset.sum_congr rfl fun i _ => Finset.sum_congr rfl fun j _ => ?_
      rw [real_inner_comm]
      ring
    rw [h]
    exact real_inner_self_nonneg

example {n d : ℕ} (v : Fin n → EuclideanSpace ℝ (Fin d)) :
    (Matrix.gram ℝ v).PosSemidef := Matrix.posSemidef_gram ℝ v
```

Mathlib'de iç çarpım tablosu `Matrix.gram`, ifade ise `Matrix.posSemidef_gram`'dır.
:::
