---
title: Yarı tanımlı yöntem
source: content/D7-extremal-combinatorics/10-flag-algebras/05-flga-semidefinite.md
source_hash: "b75c6dab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir matriste birçok kare

Genel olarak, birkaç tipten birkaç kareyi toplamak isteriz. Pozitif yarı tanımlı bir matris, böyle bir toplamı saklamanın elverişli bir yoludur. Hatırlayın: simetrik bir gerçek $Q$ matrisi, her gerçek $x$ vektörü için $x^{\mathsf T} Q x \ge 0$ ise [[positive-semidefinite|pozitif yarı tanımlı]]dır.

$\sigma$ bir tip olsun ve $F_1, \dots, F_N$, $\mathcal{F}^\sigma_\ell$ listesi olsun. $Q$ simetrik bir $N \times N$ matris olsun. Bu matris, $\mathcal{A}^\sigma$'nın $\sum_{a,b} Q_{ab} F_a F_b$ elemanını verir. $c_i \ge 0$ ve $v_i$ vektörleri ile $Q = \sum_i c_i\, v_i v_i^{\mathsf T}$ ise bu eleman bir kareler toplamıdır: $\sum_i c_i f_i^2$. Burada $f_i$'nin katsayıları $v_i$'deki sayılardır. Her pozitif yarı tanımlı matris bu biçimde yazılabilir, örneğin özvektörleriyle.

Bir sonraki teorem, adı **yarı tanımlı yöntem** (semidefinite method) olan yöntemdir. $\mathcal{H}$, her birinin en az bir ayrıtı olan çizgelerin bir ailesi olsun. Bu aile boş ya da sonsuz olabilir. $\mathcal{G}$, $\mathcal{H}$'nin hiçbir üyesini alt çizge olarak içermeyen çizgelerin sınıfı olsun. *Hedef* $T$, $\mathcal{G}$'deki bir çizge ya da böyle çizgelerin bir doğrusal bileşimidir ve onun yoğunluğu için bir üst sınır ararız. Turán yoğunluğu için $T = K_2$ alırız.

::: theorem thm:flga-certificate (Sertifikalar)
$m \ge 1$, $T$ hedefindeki her çizgenin köşe sayısından büyük ya da ona eşit olsun. $j = 1, \dots, s$ için $\sigma_j$, büyüklüğü $k_j$ olan bir tip olsun, $\ell_j > k_j$ ve $2 \ell_j - k_j \le m$ olsun ve $Q_j$, $\mathcal{F}^{\sigma_j}_{\ell_j}$'deki her bayrak için bir satırı ve bir sütunu olan gerçek bir pozitif yarı tanımlı matris olsun. $L \in \mathcal{F}^\emptyset_m$ için şunu tanımlayalım:
$$ v(L) = p(T; L) + \sum_{j=1}^{s} c_j(L) , \qquad c_j(L) = \sum_{F, F'} (Q_j)_{F F'} \, p([\![ F \cdot F' ]\!]_{\sigma_j}; L) , $$ {#eq:flga-value}
burada çarpımlar büyüklüğü $m$ olan bayraklarla yazılır. $B$, $v(L)$ sayılarının en büyüğü olsun. O zaman $n \ge m$ köşeli her $G \in \mathcal{G}$ şunu sağlar:
$$ p(T; G) \le B + \sum_{j=1}^{s} \frac{(\ell_j - k_j)^2}{n - k_j} \sum_{F, F'} \lvert (Q_j)_{F F'} \rvert . $$ {#eq:flga-certificate-bound}
Özel olarak, $\mathcal{G}$'deki çizgelerin her $\varphi$ limiti için $\varphi(T) \le B$ olur. $T = K_2$ için $\mathcal{H}$'nin Turán yoğunluğu en çok $B$'dir.
:::

::: proof
Plan: zincir kuralı, $p(T; G)$ ile karelerin ortalamalarının toplamını $v(L)$ sayılarının bir ortalaması olarak yazar, bu yüzden toplam en çok $B$'dir. Karelerin ortalamaları 0'dan çok küçük değildir.

$G \in \mathcal{G}$ çizgesinin $n \ge m$ köşesi olsun ve $c_j(G) = \sum_{F, F'} (Q_j)_{FF'}\, p([\![ F \cdot F' ]\!]; G)$ olsun. $L \in \mathcal{F}^\emptyset_m$ çizgelerinin $G$'deki yoğunluklarının toplamı 1'dir. Zincir kuralı gereğince
$$ p(T; G) + \sum_j c_j(G) = \sum_{L} v(L)\, p(L; G) \le B . $$

Şimdi $j$'yi sabit tutalım ve bu indisi yazmayalım. $k < \ell$ olduğundan $n \ge m \ge 2\ell - k > k$ olur. $\Theta$, $[k]$'den $V(G)$'ye rastgele bir birebir fonksiyon olsun ve $x$, $F \in \mathcal{F}^\sigma_\ell$ için @eq:flga-random-roots ile verilen $X_F$ sayılarının vektörü olsun. $(G, \Theta)$ bir $\sigma$-bayrağı ise $Y = \sum_{F,F'} Q_{FF'}\, p(F, F'; (G, \Theta))$ olsun, değilse $Y = 0$ olsun. @thm:flga-cauchy-schwarz ispatındaki gibi $\mathbb{E}\, Y = c(G)$ olur ve @lem:flga-product gereğince
$$ Y \ge x^{\mathsf T} Q x - \frac{(\ell - k)^2}{n - k} \sum_{F,F'} \lvert Q_{FF'} \rvert . $$
Sağdaki ilk terim en az 0'dır. Demek ki $c(G)$ en az hata teriminin ters işaretlisi kadardır ve $p(T; G)$ için sınır buradan çıkar. $n \to \infty$ iken hata 0'a yakınsar.
:::

$v(L)$ sayıları $G$'ye bağlı değildir ve bu sayılardan sonlu tane vardır. Demek ki tipler ve matrisler birlikte $B$ sınırı için bir *sertifika*dır. Onu kontrol etmek için nasıl bulunduğunu bilmek gerekmez. @fig:flga-certificate, Mantel teoremi için bütün verileri gösteriyor.

::: figure fig:flga-certificate {fig=d7-flga-certificate width=1}
Mantel teoreminin sertifikası. $Q$ matrisinin $e$ için bir satırı ve $\bar e$ için bir satırı vardır. Bu matris pozitif yarı tanımlıdır, çünkü $\frac12 (e - \bar e)^2$ karesine aittir. Üç köşeli, üçgen içermeyen her $L$ çizgesi $v(L)$ değerini alır: ayrıt yoğunluğu artı karenin payı. Değerler $\frac12$, $\frac16$, $\frac12$'dir ve en büyüğü sınırdır.
:::

::: example ex:flga-mantel-matrix (Üç değer)
Üçgen içermeyen çizgeler için $m = 3$, büyüklüğü 1 olan tipi, $\ell = 2$ ve $e, \bar e$ bayrakları için $Q = \frac12 \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}$ matrisini alın. @eq:flga-one-square gereğince $c(L)$ payı $\frac12$, $-\frac16$ ve $-\frac16$ değerlerini sırasıyla $D_0$, $D_1$ ve $D_2$ için alır. Ayrıt yoğunlukları $0$, $\frac13$ ve $\frac23$'dir. Demek ki $v = \frac12, \frac16, \frac12$ ve $B = \frac12$ olur. $Q$'nun elemanlarının mutlak değerlerinin toplamı 2'dir, bu yüzden @eq:flga-certificate-bound eşitsizliği $p(K_2; G) \le \frac12 + \frac{2}{n-1}$ sınırını $n \ge 3$ köşeli, üçgen içermeyen her çizge için verir. @thm:tur-mantel gereğince $p(K_2; G)$'nin gerçek maksimumu, çift $n$ için $\frac12 + \frac{1}{2(n-1)}$'dir.
:::

## Arama {#sec:flga-search link=C4}

İyi matrisleri nasıl buluruz? $c_j(L)$ sayıları matrislerin elemanlarına göre doğrusaldır. Bu yüzden şu koşullar altında en küçük $B$ sayısını ararız: listedeki her $L$ için $p(T; L) + \sum_j c_j(L) \le B$ olur ve her $Q_j$ pozitif yarı tanımlıdır. Fonksiyon ve ilk koşullar doğrusaldır. Böyle bir problem bir [[semidefinite-program|yarı tanımlı program]]dır ve matrisler çok büyük olmadığında iyi bilgisayar programları onu kayan noktalı sayılarla çözer.

Bir sonraki kısmın beşgenleri için $m = 5$ yeterlidir. Daha büyük $m$ için listeler hızla büyür: 5 köşeli 34, 6 köşeli 156 ve 7 köşeli 1044 çizge vardır. Daha büyük bir $m$ en iyi sınırı hiçbir zaman kötüleştirmez, çünkü zincir kuralı gereğince her yeni değer eski değerlerin bir ortalamasıdır.

## Kayan noktalı sayılardan ispata

Aramanın sonucu yuvarlanmış sayıların bir listesidir ve hiçbir şey ispatlamaz. Bir programın pozitif yarı tanımlı dediği bir matrisin $-10^{-9}$ gibi bir özdeğeri olabilir ve o zaman @thm:flga-certificate ispatı geçersiz olur. Kesin olarak kontrol edebileceğimiz matrislere ihtiyacımız vardır, örneğin elemanları rasyonel olan matrislere. Biraz daha zayıf bir sınır yeterliyse bu her zaman mümkündür.

::: proposition prop:flga-rational (Rasyonel matrisler)
Gerçek matrisli bir sertifikanın $B$ sınırını verdiğini varsayalım ve $\varepsilon > 0$ olsun. O zaman aynı $m$ ve aynı tipler için, elemanları rasyonel olan ve bir $B' \le B + \varepsilon$ sınırı veren pozitif yarı tanımlı matrisler vardır.
:::

::: proof
$\delta > 0$ olsun. Her $j$ için $N_j$, $Q_j$'nin satır sayısı olsun. Simetrik bir rasyonel $R_j$ matrisini, $R_j - (Q_j + \delta I)$ matrisinin her elemanının mutlak değeri en çok $\delta / N_j$ olacak şekilde seçin. Gerçek bir $x$ vektörü için şu geçerlidir:
$$ x^{\mathsf T} R_j x \ge x^{\mathsf T} Q_j x + \delta \lvert x \rvert^2 - \frac{\delta}{N_j} \Bigl( \sum_a \lvert x_a \rvert \Bigr)^2 \ge 0 , $$
çünkü @thm:cauchy-schwarz gereğince $(\sum_a \lvert x_a \rvert)^2 \le N_j \lvert x \rvert^2$ olur. Demek ki $R_j$ pozitif yarı tanımlıdır. $R_j$'nin her elemanı $Q_j$'nin karşılık gelen elemanından en çok $2\delta$ kadar farklıdır ve $p([\![ F \cdot F' ]\!]; L)$ yoğunlukları $[0, 1]$ aralığındadır. Bu yüzden her $v(L)$ değeri en çok $2 \delta \sum_j N_j^2$ kadar büyür ve bu, küçük $\delta$ için en çok $\varepsilon$'dur.
:::

Kesin bir sonuç için, $\varepsilon$ olmadan, kesin $B$ sınırına ihtiyacımız vardır. Bir sonraki önerme bunun neden daha zor olduğunu ve neyin yardımcı olduğunu gösterir.

::: proposition prop:flga-sharp (Keskin bir sertifikanın yapması gereken)
Bir sertifika $B$ sınırını versin ve $\varphi$, $\mathcal{G}$'deki çizgelerin $\varphi(T) = B$ olan bir limiti olsun. O zaman $\varphi(L) = 0$ eşitliği, $v(L) < B$ olan her $L \in \mathcal{F}^\emptyset_m$ için geçerlidir. Matrisler $c_i > 0$ olmak üzere $\sum_i c_i f_i^2$ kareler toplamları olarak yazılırsa, her $i$ için $\varphi([\![ f_i^2 ]\!]) = 0$ olur.
:::

::: proof
Doğrusallık gereğince $\varphi(T) + \sum_i c_i\, \varphi([\![ f_i^2 ]\!]) = \sum_L v(L)\, \varphi(L)$ olur. Burada ilk toplam bütün tiplerin bütün kareleri üzerindendir. Sol tarafta ilk terim $B$'dir ve diğerleri @thm:flga-cauchy-schwarz gereğince en az 0'dır. Sağ taraf $v(L) \le B$ sayılarının bir ortalamasıdır, bu yüzden en çok $B$'dir. Demek ki her iki taraf $B$'dir, soldaki diğer bütün terimler 0'dır ve yalnızca $v(L) = B$ olan çizgelerin yoğunluğu pozitiftir.
:::

Demek ki en iyi inşa denklemler verir. $\varphi$, @ex:flga-blowup-limit örneğindeki gibi, bir $H$ çizgesinin şişirilmelerinin limiti olsun. Kökler için parçaları, kökler $\sigma$'yı üretecek şekilde seçin. Bu seçimin limitte pozitif bir olasılığı vardır, bu yüzden $\varphi([\![ f_i^2 ]\!]) = 0$ eşitliği, $f_i$'nin değerinin bu kökler için 0 olduğunu söyler. Bu, $f_i$'nin katsayıları için bir doğrusal denklemdir.

Bu, kesin bir sertifika için bir plan verir.

1. Yarı tanımlı programı kayan noktalı sayılarla çözün ve sınırı en iyi inşa ile karşılaştırın. Kesin $B$'yi tahmin edin.
2. Kareler için zorunlu denklemleri ve inşada yoğunluğu pozitif olan her $L$ çizgesi için $v(L) = B$ denklemini yazın.
3. Bütün bu denklemlerin, sayısal çözüme yakın bir rasyonel çözümünü seçin ve onu kesin aritmetikle kontrol edin.

::: example ex:flga-mantel-forced (Yeniden Mantel)
$K_{t,t}$'nin limitinde $\rho = \frac12$'dir. Her kök için $e$ bayrağının değeri $\frac12$'dir, $\bar e$'nin değeri de öyledir. Keskin bir sertifikadaki bir $f = a e + b \bar e$ bileşiminin değeri $\frac12 (a + b) = 0$ olmalıdır. Demek ki $f$, $e - \bar e$'nin bir katıdır ve matris, $c \ge 0$ olmak üzere $c \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}$ matrisidir. $D_0$ ve $D_2$ çizgelerinin limitte pozitif yoğunlukları vardır. Bu yüzden $v(D_0) = c$ ve $v(D_2) = \frac23 - \frac c3$ değerlerinin her ikisi de $B = \frac12$ olmalıdır. Bu, $c = \frac12$ verir. Sertifikanın tamamı zorunludur.
:::

::: pitfall pit:flga-real-rational (İki farklı iddia)
@thm:flga-certificate gerçek matrisler için doğrudur. Elemanların rasyonel olması teoremin ifadesinin bir parçası değildir, kontrolün bir parçasıdır. Bir sınırın “bayrak cebirleriyle bulunduğunu” okuduğunuzda, kesin matrislerin var olup olmadığını ve onları kimin kontrol ettiğini sorun.
:::

::: check chk:flga-semidefinite
1. @thm:flga-certificate ispatının hangi parçası $Q_j$'nin pozitif yarı tanımlı olmasını kullanır?
2. @ex:flga-mantel-forced örneğinde $c > \frac12$ olsun. Matris hangi sınırı verir?
3. Bir sertifika $B = \frac12$ veriyor ve bir $L$ için $v(L) = \frac13$ oluyor. $\varphi(T) = \frac12$ olan bir limitte $L$ hakkında ne biliyorsunuz?
:::
