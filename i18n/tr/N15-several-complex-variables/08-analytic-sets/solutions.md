---
title: "Çözümler"
source: content/N15-several-complex-variables/08-analytic-sets/solutions.md
source_hash: "e42b05f7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:aset-opening
1. $m = 1$ dışında bütün $m \ge 0$'lar. Üssü çift sayı olan bir kuvvet $t^{2i} = z^i$'dir; $t^3$'ten başlayarak üssü tek sayı olan bir kuvvet $t^{2i + 3} = z^iw$'dir. $m = 1$ için bkz. @eq:aset-cusp-pullback. $t^7$ için $g = z^2w$ alın.
2. Evet. $\sin t - t = -\frac{t^3}{6} + \frac{t^5}{120} - \cdots$ serisinde, $t^3$'ten başlayarak, yalnızca üssü tek sayı olan kuvvetler vardır. Demek ki $g = w \sum_{j \ge 1} \frac{(-1)^j}{(2j + 1)!} \, z^{j - 1}$ bir çözümdür.
:::

::: answer chk:aset-definition
1. $a_1 \ne 0$ ile $a = (a_1, a_2)$ olsun. $a$'nın çevresindeki küçük bir yuvar $A$'nın en çok bir noktasını içerir. Orada $A$, $1 = 0$ ile ya da $z - \frac1m = w = 0$ ile verilir. $A \cup \{0\}$ kümesi analitik değildir. $f$, onun $0$ yakınındaki denklemlerinden biri olsun. O zaman $f(z, 0)$'ın sıfırları arasında $\frac1m$'ler vardır, dolayısıyla $0$ yakınındaki bütün $z$'ler için $0$'dır. Demek ki ortak sıfırlar $z$-ekseninin bir parçasını içerir, ama $A \cup \{0\}$ içermez.
2. Bileşenler $w = 0$ ve $z^2 = w^3$'tür. İkincisi sivri noktalı bir eğridir ve @ex:aset-germs içindeki gibi indirgenemezdir. Düzenli olan $w = 0$'dır.
:::

::: answer chk:aset-hypersurface
1. Çarpanlar $z$ ve $w$'dir, dolayısıyla ideal $(zw)$'dir. Haçın $0$ dışındaki bütün noktaları düzenlidir.
2. $F' = \begin{pmatrix} 1 & 0 \\ w & z \end{pmatrix}$'dir ve determinantı $z$'dir. $z = 0$ için rank 1'dir. Adım 1 gereğince $0$ ya da $2$ olurdu. Çelişki yoktur, çünkü $F$ birebir değildir: bütün $w$'ler için $F(0, w) = 0$'dır.
:::

::: answer chk:aset-parametrization
1. $W = x^2 - y^2z$'dir, dolayısıyla $k = 2$ ve $\delta = 4y^2z$'dir. $yz = 0$ ise $(y, z)$ üzerinde yalnızca bir nokta vardır.
2. $z \ne 0$ için $z^3$'ün iki $w$ kökü, yani iki yaprak vardır. $w \ne 0$ için $w^2$'nin üç $z$ kökü, yani üç yaprak vardır.
:::

::: answer chk:aset-nullstellensatz
1. $\mathcal{V}(I)$, $z = 0$ doğrusudur ve $\sqrt{I} = (z)$'dir. Böyle bir $N$ yoktur: $I$'nın her elemanı $z$'nin bir katıdır, $w^N$ ise değildir.
2. $N = 1$. @thm:aset-hypersurface gereğince sıfırların ideali $(p)$'dir, dolayısıyla $f$, $p$'nin bir katıdır.
:::

::: answer chk:aset-dimension
1. $A \cap B$, 1 boyutlu $z = w = 0$ doğrusudur. $A$ ve $B$'nin ikisinin de $0$'daki boyutu 2'dir ve $2 + 2 - 3 = 1$'dir. Demek ki alt sınıra ulaşılır.
2. Bir eğri olanaksızdır: @cor:aset-cut sonucunun 2. maddesi gereğince her ortak sıfırdaki boyut en az $4 - 2 = 2$'dir. Üç fonksiyonla bir düzlem olanaklıdır, örneğin $z_1$, $z_2$ ve $z_1 + z_2$ ile. Sonuç yalnızca bir alt sınırdır.
:::

::: answer chk:aset-global
1. $z^3 - zw^2 = z(z - w)(z + w)$. $\mathbb{C}^2$'de üç doğru vardır: $z = 0$, $z = w$ ve $z = -w$. $z \ne 0$ için birincisi boştur. Öteki ikisi, $0$ olmadan, bağlantılı altmanifoldlardır ve kesişmezler, dolayısıyla iki bileşen vardır.
2. $K$ kompakt ve sonsuzdur, dolayısıyla @prop:aset-compact onu dışlar. Doğrudan: $K$'nin bir $a \in K$ noktasının yakınındaki bir $f$ denkleminin $a$'ya yakınsayan sıfırları vardır, dolayısıyla $a$ yakınında $f = 0$'dır. O zaman $K$ bir disk içerirdi.
:::

::: answer chk:aset-chow
1. $z'$'deki koordinatların koni üzerinde ortak sıfırı yoktur. Koni üzerinde $z_0 = z_2 = 0$, $s = t = 0$ verir, dolayısıyla $z' = (z_0, z_2)$ olanaklıdır. $(z_0, z_1)$ ikilisi $s = 0$ için, $(z_1, z_2)$ ise $t = 0$ için sıfırdır. $\ell = z_1$ ile $z_1^3 = s^3t^6 = z_0z_2^2$'dir. Demek ki $H = t^3 - z_0z_2^2$'dir ve $V$, $z_1^3 = z_0z_2^2$ kümesidir.
2. Küme kapalı değildir. $z \to \infty$ için $[1 : z : \frac1z] = [\frac1z : 1 : \frac{1}{z^2}]$ noktaları $[0 : 1 : 0]$'a, $z \to 0$ için $[0 : 0 : 1]$'e gider. Bu iki nokta eksiktir.
:::

::: answer chk:aset-remmert
1. Evet. @thm:aset-remmert-stein içinde $p = 0$ alın: $\dim B = 0$'dır ve bütün $x \in A$ için $\dim_x A = 1 > 0$'dır.
2. $A = \{\frac1m : m = 1, 2, \dots\}$, $\mathbb{C} \setminus \{0\}$'da analitiktir, ama $\bar A = A \cup \{0\}$, $\mathbb{C}$'de analitik değildir. Burada $B = \{0\}$ ve $A$'nın boyutu aynıdır, $0$'dır, dolayısıyla $0 \le p$ ve $0 > p$ olan bir $p$ yoktur.
:::

## Alıştırmalar

::: solution exr:aset-regular-points
$f$, iki tarafın farkı olsun. $f = 0$ ve $f' \ne 0$ olan bir nokta düzenlidir (@prop:hsev-equations). $S$, $f = 0$, $f' = 0$ kümesi olsun. $f$'nin $a \in S$'deki filizinin katlı çarpanı yoksa @thm:aset-hypersurface gereğince $a$ tekildir. $p(a) = 0$ olmak üzere $p^2$, $a$ yakınında $f$'yi bölüyorsa $f'$, $\{p = 0\}$ üzerinde sıfırdır ve $S$'nin $a$'daki boyutu $n - 1$'dir. Beş örnekte $S$ daha küçüktür. Demek ki $S$ tekil noktaların kümesidir.

1. $f' = (2z, 2w)$ yalnızca $0$'da $0$'dır ve $0 \notin A$'dır. Tekil nokta yoktur.
2. $f' = (2zw - w^2, z^2 - 2zw)$. Üç doğrunun her birinde bu yalnızca $0$'da $0$'dır. Demek ki tekil nokta $0$'dır.
3. $f' = (2z, -5w^4)$. Tekil nokta $0$'dır.
4. $f' = (yz, xz, xy)$, koordinatlardan ikisi $0$ ise $0$'dır. Tekil noktalar üç eksenin noktalarıdır ve $1 < 2$'dir.
5. $f' = (y, x, -3z^2)$. Tekil nokta $0$'dır.
:::

::: solution exr:aset-dimension-point
$A$, 3 boyutlu $H = \{z = 0\}$ ile 2 boyutlu $L = \{w = v = 0\}$'ın birleşimidir. İkisi de doğrusal uzaydır, dolayısıyla indirgenemezdir ve hiçbiri ötekini içermez. $x \in H$ için, $L$'deki noktalar için de, boyut 3'tür. $L$'nin $z \ne 0$ olan noktaları için 2'dir. İki küme $z = w = v = 0$ olan $u$-ekseninde buluşur. Orada filizin iki bileşeni vardır, dolayısıyla tekildir. Öteki bütün noktalar düzenlidir. $\mathbb{C}^4$'te iki denklem en az 2 boyut bırakır ve $L$'nin $z \ne 0$ olan noktalarında bu alt sınıra ulaşılır.
:::

::: solution exr:aset-three-lines
$z^2w - w^3 = w(z - w)(z + w)$. Demek ki $A$, $w = 0$, $w = z$ ve $w = -z$ doğrularının birleşimidir. Düzenli noktalar $0$'dan farklı olanlardır. Üç bağlantılı parça oluştururlar: $0$'sız doğrular. @thm:aset-global-components gereğince bunların kapanışları bileşenlerdir, dolayısıyla $A$'nın üç bileşeni vardır. $0$'daki filizin bileşenleri aynı üç doğrudur. $(1, 1)$'deki filiz $w = z$ doğrusudur ve indirgenemezdir. $\mathbb{C}^2 \setminus \{0\}$'da bileşenler $0$'sız üç doğrudur.
:::

::: solution exr:aset-conjugate
Hayır. $f = \sum f_{jk}z^jw^k$, $0$ yakınında küme üzerinde sıfır olsun. $z = re^{i\theta}$ için şunu elde ederiz:
$$ 0 = f(z, \bar z) = \sum_m r^m \sum_{j + k = m} f_{jk} e^{i(j - k)\theta} \text{, şu değerler için: küçük } r \text{ ve bütün } \theta . $$
Demek ki her $m$ için içteki toplam bütün $\theta$'lar için $0$'dır. $j + k = m$ olan terimler için $j - k = 2j - m$ sayıları farklıdır, dolayısıyla bütün $f_{jk}$'ler $0$'dır. $0$ yakınında küme üzerinde yalnızca $f = 0$ sıfırdır. Küme analitik olsaydı $0$'ın bir komşuluğunu içerirdi, ama içermez.
:::

::: solution exr:aset-axis-ideal
@eq:aset-regular-ideal gereğince $\mathcal{I}(Z_0) = (w, v)$'dir. $w = (w + zv) - z \cdot v$ olduğundan birinci ideal ona eşittir. İkincisinin sıfır kümesi $w = 0$, $zv = 0$'dır. Bu, $z$-ekseni ile $v$-ekseninin birleşimidir, dolayısıyla $Z_0$ değildir. Üçüncüsünün sıfır kümesi $Z_0$'dır, ama $w$'yi içermez. Radikali $(w, v)$'dir.
:::

::: solution exr:aset-intersection
1. Bir noktanın yakınında $A_1$, $f_i$'lerle ve $A_2$, $g_j$'lerle verilsin. $f_ig_j$ çarpımları $A_1 \cup A_2$'yi verir ve tümevarım bütün sonlu birleşimleri verir. $\mathbb{C}$'deki $\{\frac1m : m \ge 1\} \cup \{0\}$ kümesi kapalıdır ve noktaların bir birleşimidir. Analitik değildir, çünkü sıfırları bunlar olan bir fonksiyon $0$ yakınında $0$'dır.

2. $a \in \Omega$ olsun. Sonlu bir $F \subseteq J$ kümesi için $A_F = \bigcap_{j \in F} A_j$ olsun. Bu analitiktir. $\mathcal{O}_{n, a}$ halkası bir Noether halkasıdır, dolayısıyla $\mathcal{I}((A_F)_a)$ ideallerinin ailesinin maksimal bir elemanı vardır. Bu, $F$'ye ait olsun ve $B = A_F$ koyun. Her $j \in J$ için $B \cap A_j$'nin $a$'daki filizinin ideali $B_a$'nınkiyle aynıdır, dolayısıyla $B_a \subseteq (A_j)_a$'dır.

   $a \notin B$ ise bütün $A_j$'lerin kesişimi $a$ yakınında boştur. $a \in B$ olsun ve $B^1, \dots, B^s$, @thm:aset-parametrization teoremindeki gibi $a$ çevresinde $P_i$ polidiskleriyle, $B_a$'nın bileşenleri olsun. $V \subseteq \bigcap_i P_i$, $a$'nın, içinde $B$'nin $B^i$'lerin birleşimi olduğu bir komşuluğu olsun. Bütün $j \in J$ için $B \cap V \subseteq A_j$ olduğunu gösteririz. $a$'nın bir $U$ komşuluğunda $B^i$ kümesi $A_j$'dedir. Yoğunluk gereğince $U$, bağlantılı $B^i_\delta$ altmanifoldunun açık bir parçasını içerir. @lem:aset-identity gereğince $B^i_\delta \subseteq A_j$'dir. $A_j$ kümesi kapalıdır, dolayısıyla $B^i \cap P_i \subseteq A_j$'dir. O hâlde $\bigcap_j A_j \cap V = B \cap V$'dir. $V$ komşuluğu $j$'ye bağlı değildir.
:::

::: solution exr:aset-nonseparation
$M = \Omega$ ile @lem:aset-identity gereğince $A$ kümesi yuvar içermez. Demek ki $\Omega \setminus A$ yoğundur. Ayrık, açık ve boş olmayan kümelerle $\Omega \setminus A = U_1 \cup U_2$ olduğunu varsayalım. Bunların $\Omega$'daki kapanışları $\Omega$'yı örter ve $\Omega$ bağlantılıdır. Demek ki iki kapanışta da olan bir $a$ noktası vardır. $Q$, $a$ çevresinde, içinde $A$'nın denklemlerle verildiği bir polidisk olsun ve $g \ne 0$ bunlardan biri olsun. @cor:hart-connected gereğince $Q \setminus \{g = 0\}$ kümesi bağlantılıdır. $U_1 \cup U_2$'dedir, dolayısıyla bunlardan birinde, diyelim ki $U_1$'dedir. $Q$'da yoğundur, dolayısıyla boş olmayan açık $U_2 \cap Q$ kümesiyle kesişir. Bu bir çelişkidir.

$\det = 0$ olan matrisler $\mathbb{C}^{m^2}$ bölgesinde bir analitik küme oluşturur ve bu küme bölgenin tamamı değildir. Demek ki $GL_m(\mathbb{C})$ bağlantılıdır.
:::

::: solution exr:aset-two-generators
1. $f \in \mathfrak{p}$'nin doğrusal kısmı $\alpha z_1 + \beta z_2 + \gamma z_3$ olsun. O zaman $0 = f(t^3, t^4, t^5) = \alpha t^3 + \beta t^4 + \gamma t^5 + \cdots$'dir; burada öteki terimlerin derecesi en az 6'dır. Demek ki doğrusal kısım $0$'dır ve $\mathfrak{p}$'nin her elemanının mertebesi en az 2'dir. $\mathfrak{p} = (g_1, g_2)$ olduğunu varsayalım. $a_1g_1 + a_2g_2$'nin ikinci dereceden kısmı, $a_1(0)$ ile $g_1$'inkinin çarpımı artı $a_2(0)$ ile $g_2$'ninkinin çarpımıdır. Demek ki $\mathfrak{p}$'nin elemanlarının ikinci dereceden kısımları, boyutu en çok 2 olan bir uzay oluşturur. Ama @eq:aset-space-curve $z_2^2 - z_1z_3$, $z_2z_3$ ve $z_3^2$'yi verir ve bunlar doğrusal bağımsızdır.

2. Eğri üzerinde $h$, $t^{15} - 2t^{15} + t^{15} = 0$'dır. Tersine, $z_2^2 = z_1z_3$ ve $h(z) = 0$ olsun. $a^2 = z_1$ olan bir $a$ ve $b^2 = z_3$ olan bir $b$ seçin. O zaman $z_2 = \pm ab$'dir ve $b$'nin doğru işaretiyle $z = (a^2, ab, b^2)$'dir. Şimdi
$$ h(z) = b^6 - 2a^5b^3 + a^{10} = (b^3 - a^5)^2 . $$
Demek ki $b^3 = a^5$'tir. $a = 0$ ise $z = 0$'dır. $a \ne 0$ ise $t = b/a$ olsun. O zaman $t^3 = a^5/a^3 = z_1$, $t^4 = t \cdot a^2 = ab = z_2$ ve $t^5 = t \cdot ab = b^2 = z_3$'tür. Demek ki küme için iki fonksiyon yeter, ideal ise üç üreteç gerektirir.
:::

::: solution exr:aset-polynomial-map
1. @thm:aset-injective gereğince $d = \det F'$'nin $\mathbb{C}^2$'de sıfırı yoktur. Bu bir polinomdur. Sabit olmadığını varsayalım. İçinde $z$ geçiyorsa $m \ge 1$ ve $d_m \ne 0$ ile $d = \sum_{i \le m} d_i(w)z^i$ yazın ve $d_m(w) \ne 0$ olan bir $w$'yi sabitleyin. $d(\cdot, w)$ polinomunun derecesi $m \ge 1$'dir, dolayısıyla bir sıfırı vardır. Yalnızca $w$ geçiyorsa $d$'nin yine bir sıfırı vardır. Bu bir çelişkidir.
2. $F(z, w) = (z, we^z)$'nin tersi $(z, we^{-z})$'dir ve $\det F' = e^z$'dir.
3. $F(z, w) = (e^z, w)$'nin determinantı $e^z$'dir ve $F(z + 2\pi i, w) = F(z, w)$'dir.
:::

::: solution exr:aset-plane-curves
$1 + 1 \ge 2$ olduğundan 1. madde, 2. maddenin $n = 2$ durumudur. 2. madde için $d + e \ge n$ olmak üzere $\dim V = d$ ve $\dim W = e$ olsun. İki küme de boş değildir. $z_i \ne 0$ olan yerde $z_i$ ve $z_j/z_i$ fonksiyonları $\mathbb{C}^{n + 1}$ üzerinde koordinatlardır ve bunlarda $C(V)$, $\mathbb{C}^*$ ile $V$'nin bir parçasının çarpımıdır. Demek ki $C(V)$'nin bir $z$ noktasında ve bütün $\lambda z$ noktalarında boyutu $d + 1$'dir. @thm:aset-chow gereğince homojen polinomlar $V$'yi tanımlar. Bunlar $\mathbb{C}^{n + 1}$'de bir $\hat V = C(V) \cup \{0\}$ analitik kümesi tanımlar. $\lambda \to 0$ için $\lambda z$ noktaları $0$'a gider, dolayısıyla @cor:aset-dimension gereğince $\dim_0 \hat V \ge d + 1$'dir. Aynı biçimde $\dim_0 \hat W \ge e + 1$'dir. @cor:aset-cut gereğince
$$ \dim_0(\hat V \cap \hat W) \ge (d + 1) + (e + 1) - (n + 1) \ge 1 . $$
Demek ki $\hat V \cap \hat W$ bir $z \ne 0$ noktası içerir ve $[z] \in V \cap W$'dir. $\mathbb{C}^n$'de bu, $n \ge 2$ için, örneğin $\mathbb{C}^2$'deki $w = 0$ ve $w = 1$ doğruları için, yanlıştır.
:::

::: solution exr:aset-balls
Has bir dönüşümün lifleri burada @prop:aset-compact gereğince sonludur. Demek ki $F$ sonlu bir dönüşümdür ve @thm:aset-finite gereğince $F(B_n)$, $B_m$'de, her noktasındaki boyutu $n$ olan bir analitik kümedir. O hâlde $n \le m$'dir. $n = m$ olsun. @cor:aset-dimension sonucunun 4. maddesi gereğince $F(B_n)$, noktalarının her birinin bir komşuluğudur, dolayısıyla açıktır. Bir analitik küme kapalıdır. Yuvar bağlantılıdır, dolayısıyla $F(B_n) = B_n$'dir.

$B_n$'den $B_{n + 1}$'e giden $z \mapsto (z, 0)$ dönüşümü hastır ve örten değildir. $B_1$'den $B_1$'e giden $z \mapsto z^2$ dönüşümü hastır ve birebir değildir.
:::

::: solution exr:aset-milnor
1. $A$, $\partial_jf$'lerin $0$ yakınındaki ortak sıfırlarının kümesi olsun. O zaman $0 \in A$'dır. $A^1, \dots, A^s$, @thm:aset-parametrization teoremindeki gibi $P_i$ polidiskleriyle, $A_0$'ın bileşenleri olsun. Bağlantılı $A^i_\delta$ altmanifoldu üzerinde $f$'nin türevi $0$'dır, dolayısıyla $f$ orada sabittir. Bu altmanifold $A^i \cap P_i$'de yoğundur ve $0 \in A^i$'dir, dolayısıyla $A^i \cap P_i$ üzerinde $f = f(0) = 0$'dır. Demek ki $A^i$'nin $0$ yakınındaki bütün noktaları $f$'nin ve $\partial_jf$'lerin ortak sıfırlarıdır. Varsayım gereğince $A^i = \{0\}$'dır. O hâlde $\mathcal{V}(J) = \{0\}$'dır ve @cor:aset-primes sonucunun 3. maddesi iddiayı verir.

2. $z^2 + w^3$ için $J = (z, w^2)$'dir; $\mathcal{O}_2/J$'nin tabanı $1, w$ ve boyutu 2'dir. $z^3 + w^4$ için $J = (z^2, w^3)$'tür. $i < 2$ ve $j < 3$ olan $z^iw^j$ tek terimlileri bir tabandır, dolayısıyla boyut 6'dır. Şemsiye için $J = (x, yz, y^2)$'dir. Ortak sıfırlar $z$-eksenini oluşturur, dolayısıyla @cor:aset-primes sonucunun 3. maddesi gereğince boyut sonsuzdur.
:::

::: solution exr:aset-weakly-holomorphic
1. @sec:aset-opening kısmı gereğince $F : \mathbb{C} \to A$ bir homeomorfizmadır ve $t \ne 0$ yakınında $A \setminus \{0\}$'ın holomorf bir parametrelemesidir. Demek ki $h$, $\mathbb{C}$ üzerinde sürekli ve $t \ne 0$ için holomorftur. @thm:laur-riemann-removable gereğince bir tam fonksiyondur. Tersine, bir $h$ tam fonksiyonu için $g = h \circ F^{-1}$ fonksiyonunun istenen özellikleri vardır ve $g \circ F = h$ olan tek fonksiyon odur.
2. $g$ holomorf bir fonksiyonun kısıtlamasıysa @eq:aset-cusp-pullback gereğince $h$'nin birinci dereceden terimi yoktur, dolayısıyla $h'(0) = 0$'dır. Tersine, $c_1 = 0$ ile $h = \sum c_mt^m$ olsun. $u(z) = \sum_{i \ge 0} c_{2i}z^i$ ve $v(z) = \sum_{i \ge 0} c_{2i + 3}z^i$ serileri bütün $z$'ler için yakınsar. $u(z) + wv(z)$ fonksiyonunun $(t^2, t^3)$'teki değerleri $h(t)$'dir, dolayısıyla $g$'nin bir genişlemesidir.
3. Burada $A$ üzerinde $h(t) = t$ ve $g^2 = z$'dir. Demek ki $g$, $X^2 - z$'nin bir sıfırıdır. $\mathcal{O}_1$ üzerinde tamdır, ama $\mathcal{O}_2/\mathcal{I}(A_0)$ halkasında değildir.
:::

::: solution exr:aset-sheets-program
*Madde 1.* $\mathbb{C}^2$'nin $(x, y)$ doğrusal koordinatlarını, $(u, v)$, $x = 0$, $y = 1$ noktası olacak biçimde seçin. O zaman izdüşüm $(x, y) \mapsto x$'tir. $k$, $s \mapsto f(su, sv)$'nin mertebesi olsun. $f$ filizi $y$'ye göre $k$. mertebeden düzenlidir. @thm:wprp-preparation gereğince sıfırları, $y$'ye göre $k$. dereceden bir Weierstrass polinomunun sıfırlarıdır. Bu polinomun katlı çarpanı yoktur, dolayısıyla @prop:wprp-discriminant gereğince diskriminantı özdeş olarak $0$ değildir. Diskriminantın sıfırları $x$-doğrusunda yalıtılmıştır. Demek ki küçük her $x \ne 0$ üzerinde $0$ yakınında tam olarak $k$ nokta vardır.

*Madde 2.* Program aynı dereceden terimleri toplar:

```go file=examples/N15/analytic-sets/curve.go region=sheets
// Sheets returns the number of sheets near 0 of the curve f = 0 in C^2 over a
// line, for the projection along the direction (u, v). It is the order of
// f(su, sv) at s = 0. The result is 0 if the direction lies in the curve.
func Sheets(f []Term, u, v int64) int {
    sum := map[int]*big.Int{}
    top := 0
    for _, t := range f {
        d := t.I + t.J
        top = max(top, d)
        if sum[d] == nil {
            sum[d] = new(big.Int)
        }
        x := new(big.Int).Exp(big.NewInt(u), big.NewInt(int64(t.I)), nil)
        y := new(big.Int).Exp(big.NewInt(v), big.NewInt(int64(t.J)), nil)
        x.Mul(x, y).Mul(x, big.NewInt(t.C))
        sum[d].Add(sum[d], x)
    }
    for d := 1; d <= top; d++ {
        if sum[d] != nil && sum[d].Sign() != 0 {
            return d
        }
    }
    return 0
}
```

$w^2 = z^3$ için 2, 3 ve 2 yaprak bulur. $w^2 = z^2 + z^3$ için 2, 2 ve 3 yaprak bulur. Son durumda $f(s, s) = s^2 - s^2 - s^3$'tür.

*Madde 3.* $m$, $f$'nin mertebesi ve $f_m$, onun $m$. dereceden kısmı olsun. O zaman $f(su, sv) = s^mf_m(u, v) + \cdots$'dir. Demek ki sayı, $f_m(u, v) = 0$ olan yönler dışında, $m$'dir. Sivri noktalı eğri için $f_2 = w^2$'dir ve istisna $(1, 0)$'dır. İkinci eğri için $f_2 = w^2 - z^2$'dir ve istisnalar $(1, 1)$ ve $(1, -1)$'dir. Bunlar $0$'daki teğet doğruların yönleridir.
:::

::: solution exr:aset-meromorphic
*Adım 1.* $a \in \mathbb{P}^n$ ve $a \in U_i$ olsun. Filizler halkası faktöriyeldir, dolayısıyla $a$ yakınında $p_i$ ve $q_i$'yi ortak bir çarpana bölebiliriz. $a$'daki filizlerinin tersinir elemanlardan başka ortak çarpanı olmayan $p$ ve $q$ elde ederiz. @prop:wprp-coprime gereğince bu, $a$ yakınındaki bütün $c$ noktalarında geçerlidir. $q(c) \ne 0$ ise fonksiyon $c$ yakınında holomorftur. $q(c) = 0$ olsun. Fonksiyon $c$ yakınında holomorf bir $h$'ye eşit olsaydı $p = hq$ olurdu ve $q$, $c$'de tersinir olmayan ortak bir çarpan olurdu. Demek ki $a$ yakınında $P$ kümesi $\{q = 0\}$'dır. O hâlde $P$, $\mathbb{P}^n$'de bir analitik kümedir ve boş olmayan hiçbir açık kümeyi içermez.

*Adım 2.* $P = \emptyset$ için $Q = 1$ olsun. Yoksa @thm:aset-chow, $P$ üzerinde sıfır olan homojen bir $Q \ne 0$ polinomu verir. $h$, $\mathbb{C}^{n + 1} \setminus \{0\}$ üzerinde, $P$'nin konisinin dışında, $h(z) = p_i([z])/q_i([z])$ olan fonksiyon olsun. Bir $b \ne 0$ noktasının yakınında, $a = [b]$ için Adım 1'deki $p$ ve $q$ ile, $h(z) = p([z])/q([z])$'dir. $Q$ polinomu $q([z]) = 0$ olan yerde sıfırdır. Demek ki $Q^N$, $b$ yakınında, bir $N$ için $q([z])$'nin bir katıdır: $q(a) \ne 0$ ise $N = 0$ alın, yoksa @cor:aset-primes sonucunun 2. maddesini kullanın. Demek ki $Q^Nh$, $b$ yakınında holomorftur. $|b| = 1$ küresi kompakttır, dolayısıyla ortak bir $N$ onun bütün noktaları için işe yarar. $h(\lambda z) = h(z)$ olduğundan $g = Q^Nh$ fonksiyonu $\mathbb{C}^{n + 1} \setminus \{0\}$ üzerinde holomorftur ve $m = N \deg Q$ ile $g(\lambda z) = \lambda^mg(z)$'dir.

*Son.* $n = 0$ için gösterilecek bir şey yoktur. $n \ge 1$ için $0$ noktasının boyutu $0 \le (n + 1) - 2$'dir. @thm:aset-riemann teoreminin 2. maddesi gereğince $g$, $\mathbb{C}^{n + 1}$'e genişler. @thm:aset-chow ispatının Adım 4'ündeki gibi, $g$, $m$. dereceden homojen bir polinomdur ya da $0$'dır. Demek ki fonksiyon $g/Q^N$'dir.
:::

::: solution exr:aset-rank
1. $B$'nin rankı ancak ve ancak $r + 1$ satırlı bütün minörler $0$ ise en çok $r$'dir. Demek ki $M_r$ analitiktir. $B$'nin rankı $r$ olsun. Satırların ve sütunların sırasını, ilk $r$ satır ve sütunun $a$ bloğu $B$'de tersinir olacak biçimde değiştiririz. $B$ yakınında da tersinirdir. Orada
$$ \begin{pmatrix} 1 & 0 \\ -ca^{-1} & 1 \end{pmatrix} \begin{pmatrix} a & b \\ c & d \end{pmatrix} = \begin{pmatrix} a & b \\ 0 & d - ca^{-1}b \end{pmatrix} , $$
dolayısıyla rank ancak ve ancak $d = ca^{-1}b$ ise $r$'dir. O hâlde $M_r$, $B$ yakınında $(a, b, c)$'nin holomorf bir fonksiyonunun grafiğidir. Boyutu $pq - (p - r)(q - r) = r(p + q - r)$'dir. $E_r$, köşegeninin başında $r$ tane $1$ elemanı olan, öteki elemanları $0$ olan matris olsun. Rankı $r$ olan matrisler, $g \in GL_p(\mathbb{C})$ ve $h \in GL_q(\mathbb{C})$ ile, $gE_rh$'lerdir. @exr:aset-nonseparation gereğince bunlar bağlantılı bir kümenin sürekli bir görüntüsüdür.

2. $s < r$ ile $B = gE_sh$ olsun. Küçük $\varepsilon \ne 0$ için $g(E_s + \varepsilon(E_r - E_s))h$ matrisinin rankı $r$'dir. Demek ki $M_r \setminus M_{r - 1}$, $M_r$'de yoğundur. $M_r$ içinde açıktır, dolayısıyla $\operatorname{Reg} M_r$'nin bir alt kümesidir. Bağlantılıdır ve $\operatorname{Reg} M_r$'de yoğundur, dolayısıyla $\operatorname{Reg} M_r$ bağlantılıdır. @thm:aset-global-components gereğince $M_r$ indirgenemezdir ve boyutu 1. maddedeki boyuttur.

3. 1\. madde gereğince $M_{r - 1}$'in dışındaki noktalar düzenlidir. $B \in M_{r - 1}$ olsun ve $M_r$'nin $B$ yakınında, @prop:hsev-equations içindeki $g_1 = \dots = g_m = 0$ denklemleriyle, bir altmanifold olduğunu varsayalım. $E$'nin rankı 1 olsun. Bütün $\lambda$'lar için $B + \lambda E$'nin rankı en çok $r$'dir, dolayısıyla küçük $\lambda$ için $g_i(B + \lambda E) = 0$ ve $g_i'(B)E = 0$'dır. Rankı 1 olan matrisler $\mathbb{C}^{pq}$'yu gerer, dolayısıyla $g_i'(B) = 0$'dır. Ama bu türevler doğrusal bağımsızdır, dolayısıyla hiç denklem yoktur ve $M_r$, $B$'nin bir komşuluğudur. Bu yanlıştır, çünkü $M_r$'nin boyutu $pq - (p - r)(q - r) < pq$'dur.
:::

::: solution exr:aset-growth
1. $\mathbb{C}^d$'deki kompakt bir kümenin $A$'daki ters görüntüsü, $A$, $\mathbb{C}^n$'de kapalı olduğundan kapalıdır ve sınırlıdır. Demek ki izdüşüm hastır ve @prop:aset-compact gereğince lifleri sonludur. @thm:aset-finite gereğince görüntüsü $\mathbb{C}^d$'de $d$ boyutlu bir analitik kümedir. Bir yuvar içerir, dolayısıyla @lem:aset-identity gereğince $\mathbb{C}^d$'dir.

2. $A \to \mathbb{C}^d \times \mathbb{C}$, $z \mapsto (z', \ell(z''))$ dönüşümü de hastır. $A_\ell$ görüntüsü, saf boyutu $d$ olan bir analitik kümedir. $z \in A$ için $|\ell(z'')| \le |\ell| \, C(1 + |z'|)^N$'dir, dolayısıyla $A_\ell \to \mathbb{C}^d$ izdüşümü hastır. Şimdi @lem:aset-monic, sıfır kümesi $A_\ell$ olan $H_\ell = t^k + a_1t^{k - 1} + \dots + a_k$ polinomunu verir.

3. İşaret farkıyla $a_j(z')$, $k$ sıfırın $j$. dereceden temel simetrik fonksiyonudur. Demek ki
$$ |a_j(z')| \le \binom{k}{j} \, |\ell|^j \, C^j (1 + |z'|)^{jN} . $$
$p_m$, $a_j$'nin $0$'daki Taylor serisinin $m$. dereceden kısmı olsun. Her $r > 0$ için
$$ p_m(z') = \frac{1}{2\pi r^m} \int_0^{2\pi} a_j(re^{i\theta}z') \, e^{-im\theta} \, d\theta . $$
$m > jN$ için sağ taraf $r \to \infty$ iken $0$'a gider. Demek ki $p_m = 0$'dır ve $a_j$ bir polinomdur.

4. $q \notin A$ olsun ve $(q', x_1), \dots, (q', x_s)$, $A$'nın $q'$ üzerindeki noktaları olsun. O zaman bütün $i$'ler için $q'' \ne x_i$'dir. Bütün $i$'ler için $\ell(q'' - x_i) \ne 0$ olan bir $\ell$ seçin. O zaman $\ell(q'')$, $H_\ell(q', \cdot)$'nin bir sıfırı değildir. Demek ki $A$, $H_\ell(z', \ell(z''))$ polinomlarının ortak sıfırlarının kümesidir. @thm:noeth-hilbert-basis gereğince bunlardan sonlu sayıdası yeter.

*Grafikler.* $g$ bir polinomsa grafik, $w - g(z)$'nin sıfır kümesidir. Tersine, grafik polinomların sıfır kümesi olsun ve $p \ne 0$ bunlardan biri olsun. O zaman $p(z, g(z)) = 0$'dır. $b_m \ne 0$ ile $p = \sum_{i \le m} b_i(z)w^i$ yazarız. Burada $m \ge 1$'dir, çünkü bütün $z$'ler için $b_0(z) = 0$ olması dışlanmıştır. Bir polinomun bir sıfırının mutlak değeri en çok, $1$ artı şu toplamdır: öteki katsayıların mutlak değerlerinin her biri baş katsayının mutlak değerine bölünür ve sonuçlar toplanır. Demek ki büyük $|z|$ için $|g(z)| \le 1 + \sum_{i < m} |b_i(z)/b_m(z)|$'dir ve bu en çok $C|z|^N$'dir. 3. adımdaki akıl yürütme gereğince $g$ bir polinomdur.

$N = 1$ durumu [@demailly2012, Bölüm II, Alıştırma 11.7] içindedir.
:::

::: solution exr:aset-lean
$K \ne \emptyset$ olduğunu varsayın ve bir $j$ koordinatı alın. Sürekli $|z_j|$ fonksiyonunun kompakt $K$ kümesi üzerinde, bir $x$ noktasında, bir maksimumu vardır. $S = \{y \in K : y_j = x_j\}$ olsun. Bu küme $K$ içinde kapalıdır ve $x$'i içerir. $K$ içinde açıktır da: her $y \in S$'de $|z_j|$ fonksiyonunun değeri aynı en büyük değerdir, dolayısıyla varsayım, $z_j$'nin $y$ yakınında sabit olduğunu söyler. $K$ bağlantılı olduğundan $S = K$'dir. Demek ki her koordinat $K$ üzerinde sabittir ve $K$ bir noktadır.

```lean
import Mathlib.Topology.Connected.Clopen
import Mathlib.Topology.Order.Compact
import Mathlib.Analysis.Complex.Basic

open Topology in
theorem subsingleton_of_max {n : ℕ} {K : Set (Fin n → ℂ)}
    (hK : IsCompact K) (hc : IsPreconnected K)
    (h : ∀ j, ∀ x ∈ K, (∀ y ∈ K, ‖y j‖ ≤ ‖x j‖) →
      ∀ᶠ y in 𝓝[K] x, y j = x j) :
    K.Subsingleton := by
  rcases K.eq_empty_or_nonempty with rfl | hne
  · exact Set.subsingleton_empty
  have key : ∀ j, ∃ c, ∀ y ∈ K, y j = c := by
    intro j
    obtain ⟨x, hx, hmax⟩ := hK.exists_isMaxOn hne
      (f := fun y : Fin n → ℂ => ‖y j‖) (by fun_prop)
    have : PreconnectedSpace K := isPreconnected_iff_preconnectedSpace.mp hc
    let S : Set K := {y | y.1 j = x j}
    have hclosed : IsClosed S := isClosed_eq
      ((continuous_apply j).comp continuous_subtype_val) continuous_const
    have hopen : IsOpen S := by
      rw [isOpen_iff_mem_nhds]
      intro y (hy : y.1 j = x j)
      have hev := h j y.1 y.2 (fun z hz => by rw [hy]; exact hmax hz)
      rw [nhdsWithin_eq_map_subtype_coe y.2] at hev
      filter_upwards [hev] with z hz
      exact hz.trans hy
    have hS : S = Set.univ :=
      IsClopen.eq_univ ⟨hclosed, hopen⟩ ⟨⟨x, hx⟩, rfl⟩
    refine ⟨x j, fun y hy => ?_⟩
    have hyS : (⟨y, hy⟩ : K) ∈ S := hS ▸ Set.mem_univ _
    exact hyS
  intro a ha b hb
  funext j
  obtain ⟨c, hj⟩ := key j
  rw [hj a ha, hj b hb]
```

İspat Mathlib ile derlenir. Teorem, @prop:aset-compact ispatında @lem:aset-identity kullanan adımların yerini alabilir. Orada $K$, kompakt kümenin indirgenemez bir $A_l$ bileşenidir. Kompakt bir küme içinde kapalıdır, dolayısıyla kompakttır. Bağlantılıdır, çünkü bağlantılı $M_l$ kümesinin kapanışıdır. Maksimumlar üzerine varsayım @prop:aset-maximum önermesidir.
:::
