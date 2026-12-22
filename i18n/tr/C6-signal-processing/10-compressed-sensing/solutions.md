---
title: "Çözümler"
source: content/C6-signal-processing/10-compressed-sensing/solutions.md
source_hash: "b4197446"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cpsr-opening
1. Boyut $256 - 64 = 192$'dir.
2. Desteği $\{65, \dots, 256\}$ içinde olan bütün vektörlerin verileri $0$'dır.
3. $w = A^* (AA^*)^{-1} y$ formülü, bir $v$ için $w = A^* v$ olduğunu gösterir. $Ah = 0$ ise $\langle w, h \rangle = \langle v, Ah \rangle = 0$'dır.
:::

::: answer chk:cpsr-null-space
1. $(a \ \ b) \ne 0$ matrisi için sıfır uzayı $(b, -a)$'yı içerir. Onun iki elemanından biri 1-normunun en az yarısını taşır. $0$ matrisi için sıfır uzayı $e_1$'i içerir.
2. $h \ne 0$ ile $Ah = 0$ olduğunu ve $h$'nin sıfırdan farklı en çok $2k$ elemanı olduğunu varsayın. En büyük $k$ eleman 1-normunun en az yarısını taşır ve bu, özellikle çelişir. Demek ki herhangi $2k$ sütun bağımsızdır.
3. En büyük $k$ elemanın toplamı $k$, 1-normunun yarısı ise $\frac52$'dir. Demek ki özellik $k = 1$ ve $k = 2$ için geçerlidir.
:::

::: answer chk:cpsr-isometry
1. Normların kareleri $1$, $1$ ve $\frac14$'tür, dolayısıyla $\delta_1 = \frac34$'tür.
2. $c^2$ ile çarpılırlar. Sıfır uzayı aynı kalır, sıfır uzayı özelliği de öyle.
3. Fark $2k$-seyrektir, dolayısıyla $\lVert x - z \rVert \le \frac{0.01}{\sqrt{0.9}} = 0.0105$'tir.
:::

::: answer chk:cpsr-exact
1. İki yerde. $k$ indislik başka hiçbir kümenin 1-normu daha büyük değildir ve $S_1$'deki elemanlar en çok $S_0$'daki elemanların ortalaması kadardır.
2. Burada $k = 1$'dir. Taban takibi, sıfırdan farklı tek bir elemanı olan her vektörü geri kazanır.
3. Sınır $\lVert h_{S_0} \rVert_1 \le \lVert h \rVert_1$'dir. Bu, her vektör için doğrudur.
:::

::: answer chk:cpsr-stable
1. Adım 2, $z$'nin 1-normunun en küçük olduğunu kullanır. Adım 3 yalnızca $z$'nin kısıtı sağladığını kullanır. Adım 1 ve 4, önceki adımların sonuçları verildiğinde, her $z$ için geçerlidir.
2. İkinci terim on katına çıkar. $\varepsilon$ fazla küçükse $x$ kısıtı bozabilir ve teorem hiçbir şey söylemez.
3. $\sigma_{25}(x)_1 = 75$'tir, dolayısıyla terim $4.1877 \cdot \frac{75}{5} = 62.8$'dir. Bu, $\lVert x \rVert = 10$'dan büyüktür, dolayısıyla sınır burada yararlı hiçbir şey söylemez.
:::

::: answer chk:cpsr-random
1. $A$'nın elemanları bağımsızdır, beklenen değerleri $0$ ve varyansları $\frac1m$'dir. Demek ki $Ax$'in her elemanının beklenen değeri $0$, varyansı $\frac1m \lVert x \rVert^2$'dir ve bunlardan $m$ tane vardır.
2. $24 \cdot 9 \cdot \log 10^4 = 1989.4$ kadar büyür.
3. Veriler $x_1, \dots, x_m$'dir. Desteği $\{m + 1, \dots, N\}$ içinde olan bütün vektörler $0$ verisini verir ve yitirilir.
:::

::: answer chk:cpsr-lower
1. Varsayım $x_i - x_j$ farkları için kullanılır. Bunların sıfırdan farklı eleman sayısı $2k$'ye kadar çıkabilir.
2. Veriler $4, 12, 36$'dır. Demek ki $H_1 = (4)$'tür ve $H_2 = \begin{pmatrix} 4 & 12 \\ 12 & 36 \end{pmatrix}$'nin determinantı $0$'dır.
3. İki tane yeter. Birincisi $x_i$'dir, $\frac{y_1}{y_0} = t_i$ oranı da yeri verir.
:::

::: answer chk:cpsr-algorithms
1. İlk adım $y = Ax$ için $H_k(A^{\mathsf T} y) = H_k(x) = x$ verir.
2. Her adım hatayı en çok $0.2$ ile çarpar ve $0.2^9 = 5.1 \cdot 10^{-7}$'dir. Demek ki $9$ adım yeter.
3. Bu frekans olmadan $g$'ye bir sabit eklenebilir. Öteki veriler ve toplam değişim değişmez.
:::

::: answer chk:cpsr-link-c5
1. $\frac{n(n-1)}{2}$ nokta çifti ve o kadar fark vardır.
2. $5 \cdot 1995 = 9975$'tir; bu, $10^6$ elemanın yaklaşık $\%1$'idir.
3. Bir $x_n = e^{2\pi i jn/N}$ dalgası. Biri dışında bütün Fourier katsayıları $0$'dır, dolayısıyla o katsayıyı ölçene kadar onun hakkında hiçbir şey öğrenmeyiz. Bu dalga seyrek değildir.
:::

## Çözümler

::: solution exr:cpsr-line
$|x_1| + |x_2| \ge \frac12 |x_1 + 2x_2| = 1$'dir ve eşitlik yalnızca $x_1 = 0$ için geçerlidir. Demek ki çözüm $(0, 1)$'dir. Aynı yolla $(0, a)$, kendi $2a$ verisi için biricik çözümdür. $a \ne 0$ olan $(a, 0)$ vektörü geri kazanılmaz, çünkü $(0, \frac a2)$'nin verisi aynı, 1-normu daha küçüktür.
:::

::: solution exr:cpsr-delta-one
Normların kareleri $1$ ve $1.21$'dir, dolayısıyla $\delta_1 = 0.21$'dir. $d$'ye bölündükten sonra bunlar $\frac{1}{d^2}$ ve $\frac{1.21}{d^2}$ olur. $1$'e olan uzaklıkların büyüğü, $1 - \frac{1}{d^2} = \frac{1.21}{d^2} - 1$ olduğunda en küçüktür. Bu, $d^2 = 1.105$ ve $d = 1.0512$ verir. O zaman $\delta_1 = \frac{0.21}{2.21} = 0.095$'tir.
:::

::: solution exr:cpsr-supports
Sayı $\binom{256}{8} = 409\,663\,695\,276\,000$'dır. Saniyede bir milyon test $4.1 \cdot 10^8$ saniye sürer; bu, $13$ yıldır.
:::

::: solution exr:cpsr-net-count
Sınır $9^2 = 81$'dir. Eşit aralıklı $n$ nokta için çemberin en kötü noktası iki komşunun tam ortasındadır. Onlarla arasındaki açı $\frac\pi n$, uzaklığı $2 \sin \frac{\pi}{2n}$'dir. $n = 12$ için bu $0.261$, $n = 13$ için $0.241 < \frac14$'tür. Demek ki $13$ nokta yeter.
:::

::: solution exr:cpsr-coherence
$x$, $k$-seyrek olsun. $\lVert a_i \rVert = 1$ olduğundan şu geçerlidir:
$$ \big| \lVert Ax \rVert^2 - \lVert x \rVert^2 \big| = \Big| \sum_{i \ne j} \overline{x_i} x_j \langle a_i, a_j \rangle \Big| \le \mu \sum_{i \ne j} |x_i| |x_j| = \mu \Big( \Big( \sum_i |x_i| \Big)^2 - \sum_i |x_i|^2 \Big) . $$
En çok $k$ terim sıfırdan farklı olduğundan, Cauchy-Schwarz eşitsizliği gereğince $\big( \sum_i |x_i| \big)^2 \le k \lVert x \rVert^2$'dir. Demek ki sağ taraf en çok $(k - 1) \mu \lVert x \rVert^2$'dir.

$S = \{i, j\}$ için $A_S^* A_S$ matrisinin köşegen elemanları $1$, öteki elemanları $\langle a_i, a_j \rangle$ ve onun eşleniğidir. Özdeğerleri $1 \pm |\langle a_i, a_j \rangle|$'dir. Bütün çiftler üzerinden $1$'e en büyük uzaklık $\mu$'dür, dolayısıyla $\delta_2 = \mu$'dür.
:::

::: solution exr:cpsr-disjoint
$u = 0$ ya da $v = 0$ için iki taraf da $0$'dır. $u$ ya da $v$'yi bir sayıyla çarptığımızda iki taraf aynı biçimde ölçeklenir, dolayısıyla $\lVert u \rVert = \lVert v \rVert = 1$ olsun. $u + v$ ve $u - v$ vektörlerinin destekleri, en çok $t$ elemanı olan ortak bir kümededir. $\mathbb{K} = \mathbb{R}$ için @eq:cpsr-isometry şunu verir:
$$ 4 \langle Au, Av \rangle = \lVert A(u+v) \rVert^2 - \lVert A(u-v) \rVert^2 \le (1 + \delta_t) \lVert u + v \rVert^2 - (1 - \delta_t) \lVert u - v \rVert^2 . $$
Sağ taraf $4 \langle u, v \rangle + \delta_t (\lVert u + v \rVert^2 + \lVert u - v \rVert^2) = 4 \langle u, v \rangle + 4 \delta_t$'dir. $4 \langle u, v \rangle - 4\delta_t$ alt sınırı aynı yolla çıkar.

$\mathbb{K} = \mathbb{C}$ için aynı hesap çarpımların gerçek kısımları için geçerlidir. $|c| = 1$ olan ve $c \big( \langle Au, Av \rangle - \langle u, v \rangle \big)$'yi gerçek ve en az $0$ yapan bir $c \in \mathbb{C}$ seçin. $c$'yi iki vektörden birinin içine alabiliriz; bu, vektörün ne normunu ne de desteğini değiştirir. O zaman sayı kendi gerçek kısmına eşittir, dolayısıyla en çok $\delta_t$'dir.

Destekler ayrıksa $\langle u, v \rangle = 0$'dır.
:::

::: solution exr:cpsr-net
$q_1, \dots, q_n$, birim kürenin, aralarındaki uzaklıklar en az $\rho$ olan noktaları olsun. Çevrelerindeki $\frac\rho2$ yarıçaplı açık yuvarlar ayrıktır ve $0$'ın çevresindeki $1 + \frac\rho2$ yarıçaplı yuvarın içindedir. $\mathbb{R}^s$'de hacimler yarıçapın $s$ kuvvetiyle büyür, dolayısıyla $n \big( \frac\rho2 \big)^s \le \big( 1 + \frac\rho2 \big)^s$'dir. Buradan $n \le \big( 1 + \frac2\rho \big)^s$ çıkar.

Demek ki olanaklı $n$ sayıları sınırlıdır ve $Q$'yu $n$ olabildiğince büyük olacak biçimde alabiliriz. Kürenin bir noktasının $Q$'nun bütün noktalarına uzaklığı en az $\rho$ olsaydı onu $Q$'ya ekleyebilirdik. Bu, $n$'nin seçimiyle çelişir ve onu yalnızca burada kullanırız.
:::

::: solution exr:cpsr-injective
$x$ ve $z$, $Ax = Az$ olan $k$-seyrek vektörler olsun. O zaman $x - z$, $2k$-seyrektir ve $(1 - \delta_{2k}) \lVert x - z \rVert^2 \le \lVert A(x - z) \rVert^2 = 0$'dır. Demek ki $x = z$'dir.

Bazı $2k$ sütunun bağımlı olduğunu varsayın. O zaman $Ah = 0$ olan ve sıfırdan farklı en çok $2k$ elemanı olan bir $h \ne 0$ vardır. $x$ bu elemanların en çok $k$ tanesini, $-z$ ötekileri almak üzere $h = x - z$ yazarız. Demek ki $x \ne z$, $k$-seyrektir ve verileri aynıdır. Tersine, $x \ne z$, $Ax = Az$ olan $k$-seyrek vektörlerse $x - z$ bazı $2k$ sütunun bağımlı olduğunu gösterir. $\mathbb{K}^m$'deki bağımsız vektörlerin sayısı en çok $m$'dir, dolayısıyla $2k \le m$'dir.
:::

::: solution exr:cpsr-prony-hand
Sistem $3c_0 + 5c_1 = -9$ ve $5c_0 + 9c_1 = -17$'dir; çözümü $c_0 = 2$, $c_1 = -3$'tür. $z^2 - 3z + 2$ polinomunun sıfırları $1$ ve $2$'dir. $w_1 + w_2 = 3$ ve $w_1 + 2w_2 = 5$'ten $w_1 = 1$ ve $w_2 = 2$ elde ederiz. Demek ki $y_j = 1 + 2 \cdot 2^j$'dir ve sonraki sayı $y_4 = 33$'tür. İndirgeme bağıntısı aynısını verir: $y_4 = 3 \cdot 17 - 2 \cdot 9 = 33$.
:::

::: solution exr:cpsr-large-constant
@ex:cpsr-tetrahedron örneğinin $4$'e bölünmüş matrisini alın. Sıfır uzayını $(1, 1, 1, 1)$ gerer, dolayısıyla $1$ mertebeli sıfır uzayı özelliği vardır. İki sütun için özdeğerler $\frac{1}{16} \cdot \frac23 = \frac{1}{24}$ ve $\frac{1}{16} \cdot \frac43 = \frac{1}{12}$'dir. Demek ki $\delta_2 = \frac{23}{24}$'tür.

Teorem, küçük bir sabitin geri kazanma için yeterli olduğunu söyler. Gerekli olduğunu söylemez. Sıfır uzayı özelliği $A$'nın ölçeğine bağlı değildir, $\delta_2$ ise bağlıdır.
:::

::: solution exr:cpsr-quotient
$\{z : Az = w\}$ kümesi kapalıdır ve boş değildir; yalnızca bir yuvarın içindeki parçasına bakmamız yeter. Demek ki minimum vardır. Minimum, yalnızca $z = 0$'a izin varsa, yani $w = 0$ ise $0$'dır.

$c \ne 0$ için, görüntüsü $cw$ olan vektörler, $Az = w$ olan $cz$ vektörleridir, dolayısıyla $\lVert cw \rVert_A = |c| \lVert w \rVert_A$'dır. $z$ ve $z'$, $w$ ve $w'$ için 1-normu en küçük olan vektörler olsun. O zaman $A(z + z') = w + w'$'dür, dolayısıyla $\lVert w + w' \rVert_A \le \lVert z + z' \rVert_1 \le \lVert w \rVert_A + \lVert w' \rVert_A$ olur.
:::

::: solution exr:cpsr-concentration
1. $\lambda < \frac12$ için $u = \sqrt{1 - 2\lambda} \, g$ koyarız:
$$ \mathbb{E} e^{\lambda g^2} = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{-(1 - 2\lambda) g^2/2} \, dg = (1 - 2\lambda)^{-1/2} . $$

2. $g_i$'ler bağımsız standart normal olmak üzere $\lVert Ax \rVert^2 = \frac1m \sum_{i=1}^m g_i^2$'dir. $0 < \lambda < \frac12$ ile @thm:chernoff-bound gereğince şu geçerlidir:
$$ \mathbb{P}( \lVert Ax \rVert^2 \ge 1 + t ) \le \big( e^{-\lambda (1 + t)} (1 - 2\lambda)^{-1/2} \big)^m . $$
$\lambda = \frac{t}{2(1+t)}$ için $1 - 2\lambda = \frac{1}{1+t}$'dir ve sağ taraf $\exp\big( -\frac m2 (t - \log(1 + t)) \big)$'dir. $0 < t < 1$ için $\log(1 + t) \le t - \frac{t^2}{2} + \frac{t^3}{3}$ olduğundan bu en çok $\exp\big( -m \big( \frac{t^2}{4} - \frac{t^3}{6} \big) \big)$'dir.

3. Aynı sınırı $-g_i^2$ değişkenlerine uygularız. $\lambda > 0$ için şu geçerlidir:
$$ \mathbb{P}( \lVert Ax \rVert^2 \le 1 - t ) \le \big( e^{\lambda (1 - t)} (1 + 2\lambda)^{-1/2} \big)^m . $$
$\lambda = \frac{t}{2(1 - t)}$ için $1 + 2\lambda = \frac{1}{1 - t}$'dir ve sağ taraf $\exp\big( \frac m2 (t + \log(1 - t)) \big)$'dir. $\log(1 - t) \le -t - \frac{t^2}{2}$ olduğundan bu en çok $e^{-m t^2/4}$'tür.

İki sınırın toplamı en çok @eq:cpsr-concentration bağıntısının sağ tarafıdır.
:::

::: solution exr:cpsr-prony
$s_1, \dots, s_r$, $x_i \ne 0$ olan $t_i$ sayıları ve $w_1, \dots, w_r$ de $x_i$ değerleri olsun. $V_n$, elemanları $0 \le i < n$ için $s_l^{\,i}$ olan $n \times r$ matris olsun ve $D$'nin köşegeni $w_1, \dots, w_r$ olsun. $V_n D V_n^{\mathsf T}$'nin $(i, j)$ yerindeki elemanı $\sum_l w_l s_l^{\,i+j} = y_{i+j}$'dir, dolayısıyla $H_n = V_n D V_n^{\mathsf T}$'dir.

1. $V_r$ matrisi, birbirinden farklı sayıların kare bir Vandermonde matrisidir, dolayısıyla tersinirdir (@prop:itp-vandermonde-det). Buradan $H_r$'nin üç tersinir matrisin çarpımı olduğu çıkar. $n > r$ için $H_n$'nin rankı en çok $r < n$'dir.

2. $H_r$ tersinir olduğundan sistemin yalnız bir çözümü vardır. @eq:cpsr-recurrence gereğince $\prod_l (z - s_l)$'nin katsayıları onu çözer. Demek ki $p$ bu polinomdur ve sıfırları $s_1, \dots, s_r$'dir.

$2k$ sayı, $H_n$'nin tersinir olduğu en büyük $n \le k$ olarak $r$'yi belirler. Böyle bir $n$ yoksa $x = 0$'dır. $p$'nin sıfırları olarak $s_1, \dots, s_r$'yi, dolayısıyla desteği belirlerler. İlk $r$ sayı $V_r w = (y_0, \dots, y_{r-1})$ sistemini oluşturur ve bu sistemin yalnız bir çözümü vardır.
:::

::: solution exr:cpsr-signs
1. Kuvvetleri açarız. Bir $\varepsilon_1^{a_1} \cdots \varepsilon_N^{a_N}$ çarpımının beklenen değeri, bir $a_j$ tek sayıysa $0$, değilse $1$'dir. Bağımsız $g_j$ normal değişkenleri için de, bir $a_j$ tek sayıysa beklenen değer $0$'dır. Değilse beklenen değer, mertebesi çift sayı olan momentlerin bir çarpımıdır ve $\mathbb{E} g_j^{2a} \ge (\mathbb{E} g_j^2)^a = 1$ olduğundan bunların her biri en az $1$'dir. Çarpımlar iki kuvvette de aynı $\frac{(2q)!}{a_1! \cdots a_N!} x_1^{a_1} \cdots x_N^{a_N}$ çarpanlarıyla görünür ve bütün $a_j$'ler çift sayı olduğunda bunlar en az $0$'dır. Demek ki $\mathbb{E} Z^{2q} \le \mathbb{E} g^{2q}$'dur.

   $\frac{\lambda^q}{q!}$ ile çarpar ve $q$ üzerinden toplarız. $0 \le \lambda < \frac12$ için bu, $\mathbb{E} e^{\lambda Z^2} \le (1 - 2\lambda)^{-1/2}$ verir. Şimdi $\lVert Ax \rVert^2$, $Z^2$'nin $m$ bağımsız kopyasının ortalamasıdır ve @exr:cpsr-concentration alıştırmasının 2. maddesi $\exp\big( -m \big( \frac{t^2}{4} - \frac{t^3}{6} \big) \big)$ üst kuyruğunu verir. $t \le \frac12$ için $\frac{t^3}{6} \le \frac{t^2}{12}$'dir, dolayısıyla üs en çok $-\frac{m t^2}{6}$'dır.

2. $\mathbb{E} Z^2 = 1$ ve $\mathbb{E} Z^4 \le \mathbb{E} g^4 = 3$'tür. Demek ki $\lambda \ge 0$ için şu geçerlidir:
$$ \mathbb{E} e^{-\lambda Z^2} \le 1 - \lambda + \tfrac32 \lambda^2 \le e^{-\lambda + 3\lambda^2/2} . $$
   $-Z^2$ için @thm:chernoff-bound gereğince $\lVert Ax \rVert^2 \le 1 - t$ olma olasılığı en çok $\exp\big( m (\lambda (1 - t) - \lambda + \frac32 \lambda^2) \big)$'dir. $\lambda = \frac t3$ için üs $m \big( -\frac{t^2}{3} + \frac{t^2}{6} \big) = -\frac{m t^2}{6}$'dır.
:::

::: solution exr:cpsr-stable-exact
$x$, $k$-seyrek olsun ve $z$, $y = Ax$ için taban takibinin bir çözümü olsun. $z$, $\varepsilon = 0$ ile @eq:cpsr-noisy problemini çözer ve $\sigma_k(x)_1 = 0$'dır. Demek ki @eq:cpsr-stable gereğince $\lVert z - x \rVert \le 0$'dır. @thm:cpsr-null-space gereğince matrisin $k$ mertebeli sıfır uzayı özelliği vardır.

Şimdi $A$'nın bu özelliği olsun. Sıfır uzayı $\{0\}$ ise $z = x$'tir. Değilse, $h$'yi ölçeklediğimizde oran değişmez ve sıfır uzayının birim vektörleri üzerinde süreklidir. Demek ki en büyük bir değeri vardır ve $\gamma < 1$'dir. $S$, $x$'in en büyük $k$ elemanını içersin ve $h = z - x$ olsun. @thm:cpsr-stable-recovery teoreminin ispatının 2. adımı burada geçerlidir ve şunu verir:
$$ \lVert h_{S^c} \rVert_1 \le \lVert h_S \rVert_1 + 2 \sigma_k(x)_1 \le \gamma \lVert h_{S^c} \rVert_1 + 2 \sigma_k(x)_1 . $$
Demek ki $\lVert h_{S^c} \rVert_1 \le \frac{2}{1 - \gamma} \sigma_k(x)_1$'dir ve $\lVert h \rVert_1 \le (1 + \gamma) \lVert h_{S^c} \rVert_1$ iddianın kendisidir.
:::

::: solution exr:cpsr-double
$x$, $2k$-seyrek olsun. Onu, parçaların destekleri ayrık ve en çok $\frac k2$ elemanlı olmak üzere, $x = x_1 + x_2 + x_3 + x_4$ biçiminde keseriz. Bütün $i, j$ için $x_i$ ve $x_j$'nin desteklerinin birlikte en çok $k$ elemanı vardır. @lem:cpsr-disjoint gereğince şu geçerlidir:
$$ \big| \lVert Ax \rVert^2 - \lVert x \rVert^2 \big| \le \sum_{i,j=1}^{4} |\langle Ax_i, Ax_j \rangle - \langle x_i, x_j \rangle| \le \delta_k \Big( \sum_{i=1}^{4} \lVert x_i \rVert \Big)^2 \le 4 \delta_k \sum_{i=1}^{4} \lVert x_i \rVert^2 . $$
Son toplam $\lVert x \rVert^2$'dir.
:::

::: solution exr:cpsr-fourier
1. $A^* A$'nın $(n, p)$ yerindeki elemanı $\frac1m \sum_{l=1}^{m} e^{2\pi i j_l (n - p)/N}$'dir. Her terimin beklenen değeri $\frac1N \sum_{j=0}^{N-1} e^{2\pi i j(n-p)/N}$'dir; bu, $n = p$ için $1$, değilse $0$'dır. $n = p$ için bütün terimler $1$'dir, dolayısıyla her sütunun normunun karesi $1$'dir.

2. $n \ne p$ için $\langle a_n, a_p \rangle$ çarpımı, birim çember üzerindeki $m$ bağımsız sayının ortalamasıdır ve beklenen değeri $0$'dır. Gerçek kısımlar $[-1, 1]$ içindedir. Demek ki Hoeffding eşitsizliği, gerçek kısmın büyüklüğünün en az $s$ olması olasılığını $2 e^{-m s^2/2}$ ile, sanal kısmınkini de aynı yolla sınırlar. $|\langle a_n, a_p \rangle| \ge \tau$ ise iki kısımdan birinin büyüklüğü en az $\frac{\tau}{\sqrt2}$'dir. Bunun olasılığı en çok $4 e^{-m \tau^2/4}$'tür.

   Çiftlerin sayısı $\frac{N^2}{2}$'den azdır. Birleşim sınırı gereğince $\mu < \tau$ en çok $2 N^2 e^{-m\tau^2/4}$ olasılıkla bozulur. $\tau = \frac\delta k$ ve $m \ge 4 k^2 \delta^{-2} \log \frac{2N^2}{\eta}$ için bu en çok $\eta$'dır. $\mu < \frac\delta k$ ise @prop:cpsr-coherence gereğince $\delta_k \le (k - 1) \mu < \delta$'dır.

3. İyi bir rapor üç noktayı açıklar. Birincisi, $\delta_k$, $m$ bağımsız rastgele matrisin bir toplamının, $k$ sütunlu en kötü kümeyle ölçülen büyüklüğüdür. İkincisi, yazarlar bu toplamı, ek rastgele işaretleri olan bir toplamla karşılaştırır ve onu yalnızca bir değil, birçok büyüklükte ağla sınırlar. Üçüncüsü, bu ağların büyüklükleri, Fourier matrisinin bütün elemanlarının büyüklüğünün aynı olduğunu kullanır.
:::

::: solution exr:cpsr-polytopes
1. @exr:cpsr-quotient alıştırmasının gösterimiyle $AC$, $A$'nın görüntüsü üzerindeki $\lVert \cdot \rVert_A$ normunun birim yuvarıdır. Onun bir $w$ noktası, ancak ve ancak $\lVert w \rVert_A = 1$ ise bir sınır noktasıdır. $\lVert x \rVert_1 = 1$ olan $w = Ax$ için bu, $Az = Ax$'in hiçbir çözümünün 1-normunun $x$'inkinden küçük olmadığını söyler.

2. $C$'nin $k$ köşeli bir yüzü, $|S| = k$ ve $\sigma_i$ işaretleriyle, $\sigma_i e_i$, $i \in S$ köşeleriyle verilir. Demek ki, bir destek ile bir işaret deseninden oluşan her çift için bir tane olmak üzere, $2^k \binom Nk$ tane vardır.

   $F$ böyle bir yüz ve $x$, $F$'nin daha küçük hiçbir yüzün üzerinde olmayan bir noktası olsun. Önce $x$'in geri kazanıldığını varsayın. 1\. maddeye göre $Ax$, $AC$'nin bir sınır noktasıdır. $G$, $AC$'nin onu içeren en küçük yüzü olsun. $C$'nin, görüntüsü $G$'de olan noktaları $C$'nin bir $F'$ yüzünü oluşturur ve $F \subseteq F'$'dür. $F' \ne F$ ise $Ax$ aynı zamanda, $F'$'nün, $F'$'nün daha küçük hiçbir yüzünün üzerinde olmayan bir noktasının da görüntüsüdür ve bu nokta $x$ değildir. 1-normu $1$'dir, dolayısıyla $x$ biricik çözüm değildir. Buradan $F' = F$ ve $AF = G$ çıkar.

   Tersine, $AF$, $AC$'nin bir yüzü olsun ve $F$, $C$'nin, görüntüsü $AF$'de olan bütün noktalarını içersin. O zaman $Ax$ için taban takibinin her $z$ çözümü $F$'dedir, dolayısıyla desteği $S$ içindedir. $AC$'nin bir has yüzü, $0$'dan geçmeyen bir hiperdüzlemin üzerindedir. Demek ki varsayım gereğince $k \le m$'dir, $A_S$'nin sütunları bağımsızdır ve $z = x$'tir.

   $AC$'nin $k$ köşeli her $G$ has yüzü bu yolla ortaya çıkar. $C$'nin, görüntüsü $G$'de olan noktaları bir yüz oluşturur ve varsayım gereğince onun köşelerinin görüntüleri bağımsızdır. Demek ki onun da $k$ köşesi vardır. Buradan, geri kazanılan çiftlerin $AC$'nin $k$ köşeli has yüzlerine karşılık geldiği çıkar ve oran, bu yüzlerin sayısının $2^k \binom Nk$'ye bölümüdür.

3. İyi bir rapor, $C$'nin rastgele bir izdüşümünün yüzlerinin nasıl sayıldığını açıklar. Yitirilen yüzlerin beklenen sayısı, açıların çarpımlarının bir toplamıdır. Sabit oranlardaki $k$, $m$ ve $N$ için her terim $N$'ye göre üstel olarak büyür ya da düşer. Sınır çizgisi, en büyük üssün $0$ olduğu eğridir.
:::

::: solution exr:cpsr-sharp
1. $\lVert h \rVert = 1$ olduğundan $P$, $h$'ye ortogonal olan vektörler üzerine izdüşümdür. Demek ki $A$'nın sıfır uzayını $h$ gerer, $h' = (2, 1, 1)$ de gerer. $e_1 - \frac12 h' = (0, -\frac12, -\frac12)$ vektörünün verileri ve 1-normu $e_1$'inkilerle aynıdır.

2. $P^2 = P$'den, $h_S$, $h$'nin $S$'deki elemanlarını içermek üzere, $P_S^{\mathsf T} P_S = I - h_S h_S^{\mathsf T}$ elde ederiz. Özdeğerler $1$ ve $1 - \lVert h_S \rVert^2$'dir. $S$ birinci indisi içeriyorsa $\lVert h_S \rVert^2 = \frac56$, değilse $\frac13$'tür. Demek ki en küçük özdeğer $\frac16$, en büyüğü $1$'dir. $A = cP$ için bunlar $\frac{c^2}{6}$ ve $c^2$'dir. $1$'e olan uzaklıkların büyüğü $c^2 - 1 = 1 - \frac{c^2}{6}$ için en küçüktür, dolayısıyla $c^2 = \frac{12}{7}$ ve $\delta_2 = \frac57 = 0.714$'tür.

3. İyi bir rapor, aynı kuruluşun daha yüksek bir boyutta bir $h$ vektörüyle işlediğini açıklar. Bu vektörün $k$ büyük eşit elemanı ve birçok küçük eşit elemanı vardır ve iki parçanın 1-normu aynıdır. İki büyüklüğün oranı, $\delta_{2k}$ sabiti $\frac{1}{\sqrt2}$'ye istenildiği kadar yaklaşacak biçimde seçilir.
:::

::: solution exr:cpsr-compute
`examples/C6/sensing/sensing_test.go` içindeki `TestHalf` testi deneyi çalıştırır. Tablo, en az $100$ vektörün geri geldiği, çift sayı olan en küçük $m$'de ve ondan önceki çift sayıda, $200$ vektörden geri gelenlerin sayısını verir.

| $k$ | $m$ | bulunan | $m - 2$ | bulunan | $k \log \frac{eN}{k}$ |
| --- | --- | --- | --- | --- | --- |
| $4$ | $22$ | $101$ | $20$ | $76$ | $20.6$ |
| $8$ | $38$ | $124$ | $36$ | $92$ | $35.7$ |
| $16$ | $60$ | $106$ | $58$ | $72$ | $60.4$ |

Formülün deneyden farkı üç durumda da en çok $3$'tür. $k$ iki katına çıktığında $m$, $2$'den küçük bir çarpanla büyür, çünkü logaritma düşer.
:::

::: solution exr:cpsr-lean
Mathlib bir Vandermonde matrisinin determinantının ne zaman $0$ olmadığını bilir.

```lean
import Mathlib

example (t : Fin 4 → ℝ) (ht : Function.Injective t) :
    (Matrix.of fun i j : Fin 4 => t i ^ (j : ℕ)).det ≠ 0 :=
  Matrix.det_vandermonde_ne_zero_iff.mpr ht
```

Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.

Demek ki $(1, t_i, t_i^2, t_i^3)$ sütunlarından herhangi $4$'ü bağımsızdır. @exr:cpsr-injective gereğince farklı $2$-seyrek vektörlerin verileri farklıdır ve @prop:cpsr-prony gereğince Prony yöntemi onları bu $4$ sayıdan bulur.
:::
