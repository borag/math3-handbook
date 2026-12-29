---
title: "Çözümler"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/solutions.md
source_hash: "b540e29f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cech-opening

1. Bir $t^e$ kuvveti $m < e < 0$ için eksiktir. Demek ki $m \geq -1$ için hiçbir şey eksik değildir. Bir kuvvet $0 \leq e \leq m$ için iki kümeye de aittir, dolayısıyla $m \leq -1$ için böyle bir kuvvet yoktur. $m = -1$ için iki ifade de geçerlidir: her kuvvet kümelerin tam olarak birine aittir.
2. $y$'nin de $x$'in de negatif üssü olmayan tek terimlilerin bir kombinasyonu bir polinomdur. Demek ki ikisine de ait olan fonksiyonlar $k[x, y]$'dir ve, @prop:aff-punctured önermesindeki gibi, orijini çıkarılmış düzlem üzerindeki her fonksiyon bir polinomdur.
3. Şu eşitlik geçerlidir: $\frac{(x+y)^2}{x^2y} = \frac{1}{y} + \frac{2}{x} + \frac{y}{x^2} = \left(\frac{2}{x} + \frac{y}{x^2}\right) - \left(-\frac{1}{y}\right)$.
:::

::: answer chk:cech-complex

1. Sıralı kompleksin $4, 6, 4, 1$ terimi vardır; bunlar $p + 1$ elemanlı alt kümelerin sayılarıdır. Geniş kompleksin $4^{p+1}$ terimi vardır: $4, 16, 64, 256$.
2. $(dc)_{iii} = c_{ii} - c_{ii} + c_{ii} = c_{ii}$ olduğundan $c_{ii} = 0$'dır. O zaman $(dc)_{iji} = c_{ji} - c_{ii} + c_{ij} = c_{ji} + c_{ij}$'dir, dolayısıyla $c_{ij} = -c_{ji}$'dir.
3. Bu, $0 \to \check{H}^1(\mathfrak{U}, \mathcal{F}) \to H^1(X, \mathcal{F}) \to H^1(U_1, \mathcal{F}) \times H^1(U_2, \mathcal{F})$ dizisidir ve $\check{H}^1(\mathfrak{U}, \mathcal{F})$, $\mathcal{F}(U_1) \times \mathcal{F}(U_2) \to \mathcal{F}(U_{12})$'nin koçekirdeğidir. Bu, Mayer-Vietoris dizisinin ilk bağlantı dönüşümünün çevresindeki kısmıdır.
:::

::: answer chk:cech-affine

1. $\frac{u}{6} + \frac{v}{10} + \frac{w}{15} = \frac{1}{30}$, yani $5u + 3v + 2w = 1$ gerekir. Bir çözüm $u = 1$, $v = -2$, $w = 1$'dir: $\frac{1}{6} - \frac{1}{5} + \frac{1}{15} = \frac{1}{30}$. Bu, $\frac{1}{30}$ elemanının, kompleksin $\mathbb{Z}[\frac{1}{30}]$ üzerine örten olan son dönüşümünün görüntüsünde olduğunu gösterir.
2. Adım 1'de. Sınıf, temel açık kümelerden oluşan bir açık örtünün kümeleri üzerinde sıfır olur ve sonlu bir açık örtü gerekir, çünkü @lem:cech-standard sonlu sayıda eleman hakkındadır.
3. $n = 1$ için $f_1$ elemanı $A$'yı üretir, dolayısıyla bir tersinir elemandır. Dizi $0 \to M \to M_{f_1} \to 0$'dır ve $M \to M_{f_1}$ bir izomorfizma olduğundan tamdır.
:::

::: answer chk:cech-covers

1. Hayır. Ayrılmış bir şemada afin açık kümelerin bütün kesişimleri afindir. Demek ki üç küme, @cor:cech-bound gereğince $H^3(X, \mathcal{F}) = 0$ verirdi.
2. $-j < m < 0$ ve $j \leq 3$ gerekir: $x^2y^{-1}$, $x^3y^{-1}$ ve $x^3y^{-2}$.
3. $U_1 \cap U_2$ kesişimi, orijini çıkarılmış düzlemdir ve bunun $H^1$'i $0$ değildir. Demek ki @lem:cech-low lemmasının hipotezi $i = 2$ ve $q = 1$ için sağlanmaz. Gerçekten de $\kappa^2 : 0 \to H^2(X, \mathcal{O}_X)$ örten değildir.
:::

::: answer chk:cech-criterion

1. $\mathbb{F}_7$'de $15 = 1$ olduğundan $f = 15$ alabiliriz. O zaman $X_f = D(15) = U$'dur. Başka bir seçim $f = 15 \cdot 8 = 120$'dir ve o zaman $X_f = D(30)$, $U$'dan küçüktür.
2. Birincisi, kapalı noktaların varlığı için: boş olmayan kapalı kümelerin azalan bir zincirinin kesişimi boş değildir. İkincisi, $X$'i örten sonlu sayıda $X_{f_i}$ kümesinin seçimi için.
3. $\mathcal{I} = \mathcal{O}_X$ demeti bir ideal demetidir ve @ex:cech-doubled gereğince $H^1(X, \mathcal{O}_X)$'in tabanı $t^{-1}, t^{-2}, \dots$'dir.
:::

::: answer chk:cech-direct-image

1. $f$ morfizması afindir, dolayısıyla $R^1f_\ast\mathcal{O} = 0$'dır. $f_\ast\mathcal{O}$ demeti $k[t, t^{-1}]$ $k[t]$-modülüne aittir. Bu modül sonlu üretilmiş değildir, dolayısıyla $f_\ast\mathcal{O}$ koherent değildir.
2. $5 \leq 2g + 2$, dolayısıyla $g \geq 2$ gerekir. $g = 2$ için $h^1(C, \mathcal{O}_C) = 2$ elde ederiz.
3. İzdüşüm formülü gereğince $f_\ast f^\ast\mathcal{O}(1) \cong \mathcal{O}(1) \oplus \mathcal{O}(-g)$'dir. $g = 1$ için bu $h^0 = 2$ ve $h^1 = 0$ verir. $g = 2$ için $h^0 = 2$ ve $h^1 = 1$ verir.
:::

::: answer chk:cech-flat-base-change

1. $\mathbb{Q}$, $\mathbb{Z}$ üzerinde düz olduğundan $H^i(X_{\mathbb{Q}}, \mathcal{F}_{\mathbb{Q}}) = \mathbb{Q} \otimes H^i(X, \mathcal{F})$'dir. $\alpha$ sınıfı $1 \otimes \alpha = \frac{1}{6} \otimes 6\alpha = 0$'a gider.
2. Birinci dönüşüm düzdür, ama $\mathbb{Z}/2 \otimes \mathbb{Q} = 0$ olduğundan sadık düz değildir. İkincisi sadık düzdür. Düzdür ve $N[\frac{1}{2}] = 0$ ve $N[\frac{1}{3}] = 0$ ise her $x \in N$'yi bir $2^m$ ve bir $3^m$ sıfırlar, dolayısıyla $x = 0$'dır.
3. Sol yan $H^1(X, \mathcal{O}_X)/x$'tir. $x^{-a}y^{-b} = x \cdot x^{-a-1}y^{-b}$ olduğundan bu $0$'dır. $X_0$ afin olduğundan sağ yan da $0$'dır. Demek ki dönüşüm $i = 1$ için bir izomorfizmadır.
:::

::: answer chk:cech-products

1. $\mathcal{L}$ demetinin yerel olarak bir $e$ üreteci vardır ve $\tau(ae \otimes be) = be \otimes ae = ae \otimes be$'dir. Demek ki $\tau$, $\mathcal{L}^{\otimes 2}$'nin birim dönüşümüdür. $p = q = 1$ ile $\alpha \cup \alpha = -\alpha \cup \alpha$, dolayısıyla $2(\alpha \cup \alpha) = 0$ elde ederiz ve $2$ tersinirdir.
2. $\mathcal{O}(2, -4)$ için sayılar $0, 3 \cdot 3 = 9, 0$'dır. $\mathcal{O}(-3, -3)$ için $0, 0, 2 \cdot 2 = 4$'tür. $\mathcal{O}(-1, 7)$ için hepsi $0$'dır.
3. Künneth formülünü iki kez kullanırız. Çarpanların yalnızca $1$, $1$ ve $0$ derecelerinde kohomolojisi vardır ve bunların boyutları $1$, $1$ ve $2$'dir. Demek ki yalnızca $H^2$, $0$'dan farklıdır ve boyutu $2$'dir.
:::

## Alıştırmalar

::: solution exr:cech-one-set
Sıralı kompleksin bir artan dizisi vardır, dolayısıyla $0$ derecesinde $\mathcal{G}(X)$'tir ve sıfırdan farklı olabilen grup yalnızca $\check{H}^0 = \mathcal{G}(X)$'tir.

Geniş kompleksin her derecede bir $(1, \dots, 1)$ dizisi vardır, dolayısıyla bütün terimleri $\mathcal{G}(X)$'tir. $p$ derecesinden $p + 1$ derecesine diferansiyel, $\sum_{k=0}^{p+1} (-1)^k$ ile çarpmadır. Bu, çift $p$ için $0$, tek $p$ için $1$'dir. Demek ki kompleks şudur:
$$ \mathcal{G}(X) \xrightarrow{0} \mathcal{G}(X) \xrightarrow{1} \mathcal{G}(X) \xrightarrow{0} \mathcal{G}(X) \xrightarrow{1} \cdots , $$
ve @prop:cech-alternating önermesinin söylediği gibi yine yalnızca $H^0 = \mathcal{G}(X)$ kalır.
:::

::: solution exr:cech-degree-zero

1. Derecesi $0$ olan bir koçevrim, $i < j$ için $U_i \cap U_j$ üzerinde $c_j - c_i = 0$ olan bir $(c_i)$ ailesidir. Demet koşulu gereğince böyle aileler, tam olarak bir $s \in \Gamma(X, \mathcal{F})$ için $c_i = s|_{U_i}$ olan ailelerdir.
2. Açık örtünün iki kümesi kesişmez. Diferansiyel $\mathbb{Z}^2 \to \mathcal{G}(\varnothing)$, $(c_1, c_2) \mapsto c_2 - c_1$'dir. $\mathcal{G}(\varnothing) = 0$ için, $\mathcal{G}(X) = \mathbb{Z}$ olduğu hâlde $\check{H}^0 = \mathbb{Z}^2$ elde ederiz. $\mathcal{G}(\varnothing) = \mathbb{Z}$ için $\check{H}^0 = \mathbb{Z}$, yani $(c, c)$ ikilileri, ve $\check{H}^1 = 0$ elde ederiz. İki ön demete de eşlik eden demet için $\Gamma = \mathbb{Z}^2$'dir.
:::

::: solution exr:cech-minus-four
$a, b \geq 1$ ve $a + b = 4$ olan eksik $x^{-a}y^{-b}$ tek terimlileri $e_1 = x^{-1}y^{-3}$, $e_2 = x^{-2}y^{-2}$ ve $e_3 = x^{-3}y^{-1}$'dir. Şu eşitlik geçerlidir:
$$ \frac{(x+y)^2}{x^3y^3} = \frac{1}{xy^3} + \frac{2}{x^2y^2} + \frac{1}{x^3y} = e_1 + 2e_2 + e_3 . $$
$\mathcal{O}(-3)$ için taban $f_1 = x^{-1}y^{-2}$, $f_2 = x^{-2}y^{-1}$'dir. Eksik olmayan bir tek terimli veren çarpım $0$'dır. Demek ki $xe_1 = 0$, $ye_1 = f_1$, $xe_2 = f_1$, $ye_2 = f_2$, $xe_3 = f_2$ ve $ye_3 = 0$'dır. $x + y$'nin matrisi şudur:
$$ \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix} , $$
rankı $2$'dir ve çekirdeğin tabanı $e_1 - e_2 + e_3$'tür.
:::

::: solution exr:cech-punctured-module
$a \geq 2$ için $x \cdot x^{-a}y^{-b} = x^{-(a-1)}y^{-b}$'dir ve $y^{-b}$, $D(y)$ üzerinde bir fonksiyon olduğundan $x \cdot x^{-1}y^{-b} = 0$'dır. Aynısı $y$ için geçerlidir.

$N$'nin bir elemanı, bir $m$ için $a, b \leq m$ olan $x^{-a}y^{-b}$ taban elemanlarının sonlu bir kombinasyonudur. $x$ ve $y$'ye göre derecesi $2m$ olan her tek terimlinin üslerinden biri $\geq m$'dir, dolayısıyla bu tek terimli elemanı sıfırlar. Buradan onu $(x, y)^{2m}$'nin sıfırladığı çıkar. $N$'nin sonlu sayıda üreteci olsaydı bir $(x, y)^{2m}$ kuvveti $N$'nin tamamını sıfırlardı. Ama $x^{2m}$, $x^{-2m-1}y^{-1}$'i sıfırlamaz.

$xn = 0$ olan $n = \sum c_{ab}x^{-a}y^{-b}$ alın. $a \geq 2$ olan $x \cdot x^{-a}y^{-b}$ elemanları farklı taban elemanlarıdır, dolayısıyla $a \geq 2$ için $c_{ab} = 0$'dır. Aynı biçimde $yn = 0$, $b \geq 2$ için $c_{ab} = 0$ verir. Demek ki $n = c_{11}\frac{1}{xy}$'dir.
:::

::: solution exr:cech-two-sets
Beş şemanın hepsi ayrılmıştır. Demek ki @cor:cech-bound gereğince iki afin açık kümeden oluşan bir açık örtü, $i \geq 2$ ve kuazi koherent demetler için $H^i = 0$ verir.

$\mathbb{P}^1$'in iki standart kümesi vardır, $\mathbb{A}^2 \setminus \{0\} = D(x) \cup D(y)$'dir ve @ex:cech-plane-curve gereğince kübik eğri, $z \neq 0$ ve $y \neq 0$ olan parçalarının birleşimidir. Bu üçü için cevap evettir.

$\mathbb{A}^3 \setminus \{0\}$ için cevap hayırdır, çünkü @ex:cech-three-pieces gereğince $H^2(\mathcal{O}) \neq 0$'dır. $\mathbb{P}^1 \times \mathbb{P}^1$ için de hayırdır, çünkü @ex:cech-quadric gereğince $h^2(\mathcal{O}(-2, -2)) = 1$'dir.
:::

::: solution exr:cech-three-sets
Birinci açık örtüye $\mathfrak{V}$ deyin ve $\mathfrak{U} = (V_1, V_2)$ olsun. O zaman $\mathfrak{U}$, $\lambda(1) = 1$ ve $\lambda(2) = 2$ ile $\mathfrak{V}$'nin bir inceltmesidir. $\lambda^\ast$ dönüşümü $3$ indisli bileşenleri atar ve @prop:cech-map gereğince $\kappa_{\mathfrak{U}}\lambda^\ast = \kappa_{\mathfrak{V}}$'dir. İki açık örtü de afindir ve $\mathbb{P}^1_k$ ayrılmıştır, dolayısıyla @thm:cech-compare gereğince iki $\kappa$ dönüşümü de izomorfizmadır. Buradan $\lambda^\ast$'ın $\check{H}^p$ üzerinde bir izomorfizma olduğu çıkar. @prop:cech-refinement bunu vermez: $V_3$ ne $V_1$'in ne de $V_2$'nin içindedir, dolayısıyla $\mathfrak{V}$, $\mathfrak{U}$'nun bir inceltmesi değildir.

Paydaları $y(x + y)$ ve $x(x + y)$ olan iki kesrin toplamı $c_{12}$'dir:
$$ \frac{1}{xy} = \frac{x + y}{xy(x + y)} = \frac{1}{y(x + y)} + \frac{1}{x(x + y)} . $$
$c_{12} = \frac{1}{xy}$, $c_{13} = \frac{1}{x(x + y)}$ ve $c_{23} = -\frac{1}{y(x + y)}$ alın. Her $c_{ij}$, $V_i \cap V_j$ üzerinde bir kesittir ve özdeşlik gereğince $c_{23} - c_{13} + c_{12} = 0$'dır.
:::

::: solution exr:cech-own-cover
@exr:cech-one-set gereğince $\check{H}^1(\mathfrak{V}, \mathcal{O}_X) = 0$'dır. Ama $H^1(X, \mathcal{O}_X)$'in tabanı, $a, b \geq 1$ olan $x^{-a}y^{-b}$'lerdir. Kesişimler üzerindeki hipotez, açık örtünün biricik kümesi için bile sağlanmaz: $X$ afin değildir.

$\mathfrak{W}$ için $X \cap D(x) = D(x)$'tir ve sıralı kompleks $\mathcal{O}(X) \times \mathcal{O}(D(x)) \to \mathcal{O}(D(x))$, $(c_1, c_2) \mapsto c_2 - c_1$'dir. Bu dönüşüm örtendir, dolayısıyla $\check{H}^1(\mathfrak{W}, \mathcal{O}_X) = 0$'dır. $\mathfrak{V}$ ve $\mathfrak{W}$'nin her biri ötekinin bir inceltmesi olduğundan bunu @prop:cech-refinement önermesinden de görürüz.
:::

::: solution exr:cech-punctured-space
$U_i = D(x_i)$ kümelerinden oluşan açık örtüyü alın. Bütün kesişimler afindir, dolayısıyla @thm:cech-compare geçerlidir. @ex:cech-three-pieces örneğindeki gibi kompleks, her $(a_1, \dots, a_n) \in \mathbb{Z}^n$ için bir tane olmak üzere, küçük komplekslerin direkt toplamıdır. $N$, üssün negatif olduğu yerlerin kümesi olsun. Küçük komplekste, $N \subseteq T$ olan boş olmayan her $T = \{i_0, \dots, i_p\}$ kümesi için $k$'nin bir kopyası vardır.

1. *$N = \{1, \dots, n\}$.* Yalnızca $T = N$ geçer. Kohomoloji $n - 1$ derecesinde $k$'dir.
2. *$N$ kümenin tamamı değildir.* $j \notin N$ seçin. Alterne kozincirler ve $p \geq 1$ için $(hc)_{i_0 \dots i_{p-1}} = c_{j i_0 \dots i_{p-1}}$ kullanırız. Bu anlamlıdır, çünkü $N \subseteq T \cup \{j\}$, ancak ve ancak $N \subseteq T$ ise geçerlidir. @eq:cech-homotopy hesabı $p \geq 1$ derecelerinde $hd + dh = 1$ verir. Demek ki yalnızca $0$ derecesinde kohomoloji olabilir. Orada bir koçevrim, $N = \varnothing$ için eşit $c_i$ sabitlerinin bir ailesidir. $N \neq \varnothing$ için $c_j = 0$'dır ve $0 = (dc)_{ji} = c_i - c_j$, $c = 0$ verir.

Demek ki $H^0$'ın tabanı negatif üssü olmayan tek terimliler, $H^{n-1}$'in tabanı bütün üsleri negatif olan tek terimlilerdir ve öteki bütün gruplar $0$'dır.

$n$ tane $D(x_i)$ kümesi $X$'i örter. $X$ şeması ayrılmıştır. $r < n$ afin açık küme onu örtseydi @cor:cech-bound gereğince $H^{n-1}(X, \mathcal{O}_X) = 0$ olurdu. Demek ki en küçük sayı $n$'dir.
:::

::: solution exr:cech-complements

1. $X = \mathbb{P}^2_k \setminus V_+(F)$ ve derecesi $d$ olan $m$ tek terimlileri üzerinden, $a_m \in k$ ile $F = \sum a_m m$ olsun. $X$ üzerindeki $m/F$ fonksiyonları $\sum a_m \cdot (m/F) = 1$'i sağlar, dolayısıyla $\Gamma(X, \mathcal{O}_X)$ idealini üretirler. $m/F$'nin tersinir olduğu küme $X \cap D_+(m)$'dir. $d \geq 1$ olduğundan değişkenlerden biri, diyelim $x$, $m$'yi böler. Demek ki bu küme, $D_+(x)$ afin kümesinin, $mF/x^{2d}$ fonksiyonunun tersinir olduğu parçasıdır ve afindir. @thm:schm-affine-criterion gereğince $X$ afindir.
2. $X$, noktanın tümleyeni olsun. $D_+(y)$ ve $D_+(z)$ afin kümeleri $X$'i örter ve $X$ ayrılmıştır. Demek ki $H^1(X, \mathcal{O}_X)$, Čech kompleksinin koçekirdeğidir. $D_+(yz)$ üzerindeki fonksiyonlar, derecesi $0$ olan ve $x$'in üssü negatif olmayan tek terimlilerin kombinasyonlarıdır. $D_+(y)$ üzerinde $z$'nin üssü de, $D_+(z)$ üzerinde $y$'nin üssü de negatif değildir. $\frac{x^2}{yz}$'de iki üs de negatiftir. Demek ki sınıfı $0$ değildir ve $X$, @thm:cech-affine gereğince afin değildir.
:::

::: solution exr:cech-closed

1. $i : Z \to X$ içerme ve $\mathcal{G}$, $Z$ üzerinde kuazi koherent olsun. O zaman $i_\ast\mathcal{G}$ kuazi koherenttir (@thm:qcoh-direct-image). @eq:shfc-closed ve @thm:cech-affine gereğince $H^1(Z, \mathcal{G}) \cong H^1(X, i_\ast\mathcal{G}) = 0$'dır. $Z$ uzayı bir kuazi kompakt uzayda kapalıdır, dolayısıyla kuazi kompakttır. @thm:cech-serre-criterion gereğince $Z$ afindir.
2. $h \in \Gamma(V_j, \mathcal{O}_X)$ olmak üzere $D(h) \subseteq V_j$ kümeleri $X$'in bir tabanıdır. $f^{-1}(D(h))$ kümesi, $f^{-1}(V_j)$ afin şemasının bir temel açık kümesidir, dolayısıyla afindir. Buradan, @cor:cech-affine-morphism sonucundaki akıl yürütmeyle, $i > 0$ ve $Z$ üzerinde kuazi koherent $\mathcal{G}$ için $R^if_\ast\mathcal{G} = 0$ çıkar. Demek ki @cor:shfc-leray gereğince $H^1(Z, \mathcal{G}) \cong H^1(X, f_\ast\mathcal{G})$'dir. Sonlu sayıda $V_j$, $X$'i örter. Demek ki $Z$ kuazi kompakttır, $f$ kuazi kompakt ve kuazi ayrılmıştır, $f_\ast\mathcal{G}$ kuazi koherenttir ve $H^1(X, f_\ast\mathcal{G}) = 0$'dır. Ölçüt gereğince $Z$ afindir.
:::

::: solution exr:cech-quadric-cup
@thm:cech-kunneth gereğince $H^1(Q, \mathcal{O}(-2, 0)) = H^1(\mathcal{O}(-2)) \otimes H^0(\mathcal{O})$'nun üreteci $\alpha = \mathrm{pr}_1^\ast a$'dır; burada $a$, $\frac{1}{x_0x_1}$'in sınıfıdır. Aynı biçimde $b$, $\frac{1}{y_0y_1}$'in sınıfı olmak üzere $\beta = \mathrm{pr}_2^\ast b$, $H^1(Q, \mathcal{O}(0, -2))$'yi üretir. $n = 2$ için Künneth formülünün bir terimi vardır: $H^1(\mathcal{O}(-2)) \otimes H^1(\mathcal{O}(-2))$; $a \otimes b$ ise $\alpha \cup \beta$'ya gider. Demek ki çarpım $0$ değildir ve $H^2(Q, \mathcal{O}(-2, -2))$'nin boyutu $1$'dir.

İkilileri $(0,0) < (0,1) < (1,0) < (1,1)$ ile sıralarız. $(i_0, j_0) < (i_1, j_1) < (i_2, j_2)$ üçlüsü üzerinde çarpımın değeri, $a_{ii} = 0$ ve $b_{jj} = 0$ olmak üzere, $a_{i_0i_1}b_{j_1j_2}$'dir.

| üçlü | $a_{i_0i_1}$ | $b_{j_1j_2}$ | çarpım |
| --- | --- | --- | --- |
| $(0,0), (0,1), (1,0)$ | $a_{00} = 0$ | $b_{10}$ | $0$ |
| $(0,0), (0,1), (1,1)$ | $a_{00} = 0$ | $b_{11} = 0$ | $0$ |
| $(0,0), (1,0), (1,1)$ | $a_{01}$ | $b_{01}$ | $\frac{1}{x_0x_1y_0y_1}$ |
| $(0,1), (1,0), (1,1)$ | $a_{01}$ | $b_{01}$ | $\frac{1}{x_0x_1y_0y_1}$ |

Son olarak @prop:cech-cup gereğince $\alpha \cup \alpha = \mathrm{pr}_1^\ast(a \cup a)$'dır ve $a \cup a$, $H^2(\mathbb{P}^1_k, \mathcal{O}(-4)) = 0$'dadır. Demek ki $\alpha \cup \alpha = 0$'dır.
:::

::: solution exr:cech-projection-fails
$\kappa(0)$ demeti orijinin dışında $0$'dır. Demek ki $j^\ast\kappa(0) = 0$'dır ve sağ yan her $i$ için $0$'dır.

$i = 0$ için sol yan $j_\ast\mathcal{O} \otimes \kappa(0) = \mathcal{O} \otimes \kappa(0) = \kappa(0) \neq 0$'dır. Demek ki $\pi^0$ birebir değildir.

$i = 1$ için $N$, $R^1j_\ast\mathcal{O}$'nun modülü olsun. Sol yan $N/(x, y)N$'ye aittir. Her taban elemanı $x^{-a}y^{-b} = x \cdot x^{-a-1}y^{-b}$'dir, dolayısıyla $N = xN$'dir ve sol yan $0$'dır. $\pi^1 : 0 \to 0$ dönüşümü bir izomorfizmadır. Orijini çıkarılmış düzlemi iki afin küme örttüğünden $i \geq 2$ için de iki yan $0$'dır.
:::

::: solution exr:cech-curves
$f^\ast\mathcal{O}(m)$'nin kesişim üzerindeki kesitleri, $x^m$ ile $e \in \mathbb{Z}$ olan $t^e$ ve $wt^e$'lerin kombinasyonlarının çarpımıdır. Birinci parça üzerinde iki tür için de $e \geq 0$'dır. İkinci parça üzerinde, @ex:cech-double-cover örneğindeki gibi, $t^e$ için $e \leq m$ ve $wt^e$ için $e \leq m - g - 1$'dir. Matrisin, bir parçadaki her tek terimli için bir satırı vardır ve bu satırda, o tek terimlinin sütununda bir $1$ bulunur. ($c_1 - c_0$'ın işareti rankı değiştirmez.) Rankı $r$ ise $h^0$, satır sayısı eksi $r$; $h^1$ ise sütun sayısı eksi $r$'dir.

Sonlu sayıda tek terimli yeter. $|e| > |m| + g + 1$ için tek terimli, iki parçanın tam olarak birinde geçer. Demek ki bir satır ve bir sütun ekler, rankı da bir artırır; $h^0$ ve $h^1$'i değiştirmez.

```go file=examples/G14/cech/cech.go region=double
bound := max(m, -m) + g + 2 // the monomials t^e and w t^e with |e| <= bound
size := 2 * (2*bound + 1)
unit := func(e, w int) []int {
    row := make([]int, size)
    row[2*(e+bound)+w] = 1
    return row
}
var rows [][]int
for e := 0; e <= bound; e++ { // functions on the first piece
    rows = append(rows, unit(e, 0), unit(e, 1))
}
for n := 0; m-n >= -bound; n++ { // t^m u^n on the second piece
    rows = append(rows, unit(m-n, 0))
}
for n := 0; m-g-1-n >= -bound; n++ { // t^m v u^n on the second piece
    rows = append(rows, unit(m-g-1-n, 1))
}
count := len(rows)
rank := Rank(p, rows)
return count - rank, size - rank
```

$q$ polinomu matriste geçmez. Ancak $w$'li iki fonksiyonu çarptığımızda devreye girer, çünkü $w^2 = q$'dur. Demek ki sayılar yalnızca $g$ ve $m$'ye bağlıdır. $m = 0$ için bütün $h^0$'lar $1$'dir ve şu tablo geçerlidir:

| $n$ | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- |
| $g = h^1$ | 1 | 1 | 2 | 2 | 3 | 3 |

$n = 5$, dolayısıyla $g = 2$ için program şunu verir:

| $m$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $h^0$ | 0 | 0 | 0 | 1 | 2 | 3 | 5 | 7 | 9 |
| $h^1$ | 7 | 5 | 3 | 2 | 1 | 0 | 0 | 0 | 0 |

Bu, $f_\ast f^\ast\mathcal{O}(m) \cong \mathcal{O}(m) \oplus \mathcal{O}(m - 3)$ ile uyumludur. Bütün sütunlarda $h^0 - h^1 = 2m - 1$'dir.
:::

::: solution exr:cech-chevalley
*Madde 1.* $Y$'nin bir $Z$ kapalı alt şeması için $X \times_Y Z \to Z$ morfizması sonlu ve örtendir ve $X \times_Y Z$, $X$'in bir kapalı alt şemasıdır, dolayısıyla afindir. $Y$ afin değilse, afin olmayan bir kapalı alt şemanın dayandığı kapalı kümeler arasında, $Y$ Noether olduğundan, minimal bir küme vardır. $Y$ yerine bu alt şemayı koyarız. O zaman dayandığı küme daha küçük olan her kapalı alt şema afindir. @cor:cech-reduced gereğince $Y$ yerine $Y_{\mathrm{red}}$ koyabiliriz.

$Y$ indirgenmiş olsun ve birden çok indirgenemez bileşeni olsun. $Y_1$ bunlardan biri, $Y_2$ ötekilerin birleşimi, $\mathcal{I}_1$ ve $\mathcal{I}_2$ ise indirgenmiş ideal demetleri olsun. $Y$ indirgenmiş olduğundan $\mathcal{I}_1\mathcal{I}_2 \subseteq \mathcal{I}_1 \cap \mathcal{I}_2 = 0$'dır. $\mathcal{F}$, $Y$ üzerinde kuazi koherent olsun.
$$ 0 \to \mathcal{I}_1\mathcal{F} \to \mathcal{F} \to \mathcal{F}/\mathcal{I}_1\mathcal{F} \to 0 $$
dizisinde $\mathcal{I}_2$ ideali birinci demeti, $\mathcal{I}_1$ ise son demeti sıfırlar. Demek ki bunlar, afin olan $Y_2$ ve $Y_1$ üzerindeki kuazi koherent demetlerin direkt görüntüleridir. @eq:shfc-closed ve @thm:cech-affine gereğince ikisinde de $H^1 = 0$'dır. Demek ki $H^1(Y, \mathcal{F}) = 0$'dır ve $Y$, @thm:cech-serre-criterion gereğince afindir.

*Madde 2.* Şimdi $Y$, jenerik noktası $\eta$ olan bir tamlık şemasıdır. $\eta$'nın üzerinde bir $x \in X$ vardır. $X' \subseteq X$, indirgenmiş yapıyla $x$'in kapanışı olsun. Bu, afin bir tamlık şemasıdır ve $X' \to Y$ sonludur. Görüntüsü kapalıdır ve $\eta$'yı içerir, dolayısıyla $Y$'dir. $X$ yerine $X'$ koyarız; demek ki bir $B$ tamlık bölgesiyle $X = \operatorname{Spec} B$'dir. $\eta$ üzerindeki lif, bir tamlık bölgesi olan sonlu bir $K(Y)$-cebirinin spektrumudur, dolayısıyla bu cebir $K(X)$ cismidir ve $K(X)$, $K(Y)$ üzerinde sonludur. $B$'nin $K(X)$ içinde $K(Y)$ üzerinde gerdiği uzay, $K(Y)$ ile $K(X)$ arasında bir halkadır, dolayısıyla bir cisimdir. $B$'yi içerir, dolayısıyla $K(X)$'tir. Buradan, $K(X)$'in $K(Y)$ üzerindeki bir tabanını oluşturan $b_1, \dots, b_r \in B$ elemanlarının bulunduğu ve $r \geq 1$ olduğu çıkar. Şunu koyun:
$$ u : \mathcal{O}_Y^r \to f_\ast\mathcal{O}_X , \qquad (a_1, \dots, a_r) \mapsto \sum a_ib_i . $$
Bu, $\eta$'da bir izomorfizmadır. $b_i$'ler $K(Y)$ üzerinde lineer bağımsız olduğundan birebirdir.

*Madde 3.* $\mathcal{A} = f_\ast\mathcal{O}_X$ koyun; $f$ sonlu olduğundan bu bir koherent demettir. $\mathcal{H} = \mathcal{H}om(\mathcal{A}, \mathcal{F})$ demeti koherenttir. $(a\varphi)(b) = \varphi(ab)$ ile $\mathcal{A}$ üzerinde bir modüldür. $f$ afin olduğundan, $X$ üzerindeki bir $\mathcal{G}$ kuazi koherent demeti için $\mathcal{H} = f_\ast\mathcal{G}$'dir. @cor:cech-affine-morphism gereğince $i > 0$ için $H^i(Y, \mathcal{H}) \cong H^i(X, \mathcal{G}) = 0$'dır.

$u$ ile bileşke bir $u^\ast : \mathcal{H} \to \mathcal{H}om(\mathcal{O}_Y^r, \mathcal{F}) = \mathcal{F}^r$ morfizmasıdır. $\mathcal{K}$ çekirdeği, $\mathcal{M}$ görüntüsü ve $\mathcal{Q}$ koçekirdeği olsun. $\mathcal{K}$ ve $\mathcal{Q}$ demetleri koherenttir ve $\eta$'daki sapları $0$'dır. Demek ki her birini, kapalı alt şeması $\eta$'yı içermeyen bir ideal demeti sıfırlar. Bu alt şema 1. madde gereğince afindir ve önceki gibi $i > 0$ için $H^i(Y, \mathcal{K}) = H^i(Y, \mathcal{Q}) = 0$'dır.
$$ 0 \to \mathcal{K} \to \mathcal{H} \to \mathcal{M} \to 0 , \qquad 0 \to \mathcal{M} \to \mathcal{F}^r \to \mathcal{Q} \to 0 $$
dizileri önce $H^1(Y, \mathcal{H})$ ile $H^2(Y, \mathcal{K})$ arasında duran $H^1(Y, \mathcal{M})$ için $H^1(Y, \mathcal{M}) = 0$ verir. Sonra $H^1(Y, \mathcal{M})$ ile $H^1(Y, \mathcal{Q})$ arasında duran grup için $H^1(Y, \mathcal{F}^r) = 0$ verir. Demek ki her koherent demet için, özel olarak her koherent ideal demeti için, $H^1(Y, \mathcal{F})^r = 0$ ve $H^1(Y, \mathcal{F}) = 0$'dır. @thm:cech-serre-criterion gereğince $Y$ afindir.
:::

::: solution exr:cech-codimension-two
$K$, $A$'nın kesirler cismi olsun. $\mathcal{O}_U$'nun kısıtlama dönüşümleri birebirdir ve $A \subseteq \Gamma(U, \mathcal{O}_U) \subseteq K$'dir. Yüksekliği $1$ olan her $\mathfrak{p}$ asal ideali $U$'nun bir noktasıdır, dolayısıyla $\Gamma(U, \mathcal{O}_U) \subseteq A_{\mathfrak{p}}$'dir. @eq:lbd-intersection gereğince bu halkaların kesişimi $A$'dır. Demek ki $\Gamma(U, \mathcal{O}_U) = A$'dır.

$U$ afin olsaydı $U \to \operatorname{Spec} A$ içermesi, bir izomorfizma olan $A \to \Gamma(U, \mathcal{O}_U)$ halka homomorfizmasına ait olurdu. Buradan $U = \operatorname{Spec} A$ çıkardı ve $Z$ boş olurdu.

Örnek için $x \mapsto s^2$, $y \mapsto t^2$ ve $z \mapsto st$ gönderin. $A$'nın $x^iy^j$, $x^iy^jz$ tabanı, farklı $s^{2i}t^{2j}$, $s^{2i+1}t^{2j+1}$ tek terimlilerine gider. Demek ki $A$, $k[s, t]$'de yalnızca $a + b$ derecesi çift sayı olan $s^at^b$ tek terimlilerini içeren polinomların halkasıdır. Bu halka normaldir. Gerçekten de $h \in \operatorname{Frac} A$, $A$ üzerinde tam olsun. O zaman $k[s, t]$ normal olduğundan $h \in k[s, t]$'dir. $h_0$ derecesi çift sayı, $h_1$ derecesi tek sayı olan terimlerin toplamı olmak üzere $h = h_0 + h_1$ ve $b, c \in A$, $b \neq 0$ ile $bh = c$ yazın. $bh$'nin derecesi tek sayı olan kısmı $bh_1 = 0$'dır, dolayısıyla $h = h_0 \in A$'dır. $k[s, t]$ halkası $A$ üzerinde tamdır, dolayısıyla $\dim A = 2$'dir ve orijin, yüksekliği $2$ olan bir maksimal idealdir.

$z^2 = xy$ olduğundan $D(x)$ ve $D(y)$ kümeleri $U$'yu örter. $D(xy)$ üzerindeki fonksiyonlar, $a + b$ çift sayı olan $s^at^b$'lerin kombinasyonlarıdır. $D(x)$ üzerinde $b \geq 0$, $D(y)$ üzerinde $a \geq 0$'dır. Demek ki $\frac{1}{z} = s^{-1}t^{-1}$, $D(x)$ ve $D(y)$ üzerindeki fonksiyonların bir farkı değildir ve $H^1(U, \mathcal{O}_U)$'daki sınıfı $0$ değildir.
:::

::: solution exr:cech-affine-factor

1. $p$ morfizması $\operatorname{Spec} B \to \operatorname{Spec} k$'nin bir taban değişimidir, dolayısıyla afindir ve @cor:cech-affine-morphism sonucunu kullanabiliriz. $\mathcal{F} = \mathcal{G} \boxtimes \widetilde{N}$ için @eq:cech-box gereğince $p_\ast\mathcal{F} = \mathcal{G} \otimes_k N$'dir. $N$'nin $k$ üzerindeki bir tabanı bunu $\mathcal{G}$'nin kopyalarının direkt toplamı yapar. Demek ki @prop:cech-localize önermesinin 2. maddesi gereğince $H^i(X \times_k \operatorname{Spec} B, \mathcal{G} \boxtimes \widetilde{N}) \cong H^i(X, \mathcal{G}) \otimes_k N$'dir. Bu, bir afin çarpan için Künneth formülüdür.
2. $x^2 - sy^2$ fonksiyonu $\mathcal{O}(2) \boxtimes \mathcal{O}$'nun bir kesitidir ve çarpım bir tamlık şemasıdır. Demek ki
$$ 0 \to \mathcal{O}(-2) \boxtimes \mathcal{O} \xrightarrow{\ x^2 - sy^2\ } \mathcal{O} \to \mathcal{O}_D \to 0 $$
dizisi tamdır. 1. madde gereğince birinci demetin $H^1$'i $k[s] \cdot \frac{1}{xy}$, $H^0$'ı $0$'dır ve ikinci demetin $H^1$'i $0$'dır. $0 \to k[s] \to \Gamma(D, \mathcal{O}_D) \xrightarrow{\delta} k[s] \cdot \frac{1}{xy} \to 0$ elde ederiz. Demek ki $\Gamma(D, \mathcal{O}_D)$, $k[s]$ üzerinde rankı $2$ olan bir serbest modüldür.

Doğrudan: $y = 0$ için denklem $x = 0$ verir ve bu $\mathbb{P}^1$ üzerinde olanaksızdır. Demek ki $D$, $y \neq 0$ içindedir ve $u = x/y$ ile $\operatorname{Spec} k[s, u]/(u^2 - s) = \operatorname{Spec} k[u]$'dur. $k[s] = k[u^2]$ üzerindeki tabanı $1, u$'dur. $u$ fonksiyonu $y \neq 0$ üzerinde $\frac{x}{y}$'ye, $x \neq 0$ üzerinde $\frac{sy}{x}$'e kaldırılır. Fark $\frac{x}{y} - \frac{sy}{x} = \frac{x^2 - sy^2}{xy}$'dir. Demek ki $\delta(u) = \pm\frac{1}{xy}$'dir, yani üreteçtir.
:::

::: solution exr:cech-two-planes
Örnek bilinen bir örnektir. Buradaki adımlar ve ispat bize aittir.

1. $U_1 \cap U_2 = U$ ve $U_1 \cup U_2 = \mathbb{A}^4_k \setminus (P_1 \cap P_2) = \mathbb{A}^4_k \setminus \{0\}$'dır. $D(x)$ ve $D(y)$ kümeleri $U_1$'i, $D(z)$ ve $D(w)$ kümeleri $U_2$'yi örter. Demek ki @cor:cech-bound gereğince $i \geq 2$ için $H^i(U_1, \mathcal{O}) = H^i(U_2, \mathcal{O}) = 0$'dır.
2. Mayer-Vietoris dizisinin
$$ H^2(U_1, \mathcal{O}) \oplus H^2(U_2, \mathcal{O}) \to H^2(U, \mathcal{O}) \to H^3(\mathbb{A}^4_k \setminus \{0\}, \mathcal{O}) \to H^3(U_1, \mathcal{O}) \oplus H^3(U_2, \mathcal{O}) $$
kısmında iki uç da $0$'dır. $n = 4$ ile @exr:cech-punctured-space gereğince üçüncü grup $0$ değildir. Tabanı, paydalardaki bütün üsleri en az $1$ olan $x^{-a}y^{-b}z^{-c}w^{-d}$'lerdir.

3. $P_1 \cup P_2 = V(f, g)$ olsaydı $U = D(f) \cup D(g)$ ve $D(f) \cap D(g) = D(fg)$ olurdu. Demek ki @cor:cech-bound gereğince $H^2(U, \mathcal{O}) = 0$ olurdu ve bu 2. maddeyle çelişir. Üç fonksiyon $xz$, $yw$ ve $xw + yz$'dir. Bunlar iki düzlem üzerinde de $0$'dır. Tersine bir noktada üçü de $0$ olsun. $x = 0$ ise $yz = yw = 0$'dır, dolayısıyla $y = 0$ ya da $z = w = 0$'dır. $x \neq 0$ ise $z = 0$'dır ve $xw = 0$, $w = 0$ verir.

Demek ki $P_1 \cup P_2$, yalnızca sıfırların kümesini istesek bile üç denklem gerektiren, koboyutu $2$ olan bir kapalı kümedir.
:::

::: solution exr:cech-lean
```lean
import Mathlib.RingTheory.Localization.Away.Basic
import Mathlib.RingTheory.Coprime.Lemmas
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Ring

variable {A F G FG : Type*} [CommRing A] [CommRing F] [CommRing G] [CommRing FG]
  [Algebra A F] [Algebra A G] [Algebra A FG] [Algebra F FG] [Algebra G FG]
  [IsScalarTower A F FG] [IsScalarTower A G FG]
  (f g : A) [IsLocalization.Away f F] [IsLocalization.Away g G]

include f g in
/-- The first map of the standard complex is injective. -/
theorem standard_injective (h : IsCoprime f g) (a : A)
    (hf : algebraMap A F a = 0) (hg : algebraMap A G a = 0) : a = 0 := by
  obtain ⟨n, hn⟩ := IsLocalization.Away.exists_of_eq (S := F) f
    (hf.trans (map_zero _).symm)
  obtain ⟨m, hm⟩ := IsLocalization.Away.exists_of_eq (S := G) g
    (hg.trans (map_zero _).symm)
  obtain ⟨u, v, huv⟩ := h.pow (m := n) (n := m)
  linear_combination (-a) * huv + u * hn + v * hm

/-- Two fractions that agree on the overlap come from one element of `A`. -/
theorem standard_exact [IsLocalization.Away (f * g) FG] (h : IsCoprime f g)
    (x : F) (y : G) (hxy : algebraMap F FG x = algebraMap G FG y) :
    ∃ a : A, algebraMap A F a = x ∧ algebraMap A G a = y := by
  obtain ⟨n, a, ha⟩ := IsLocalization.Away.surj f x
  obtain ⟨m, b, hb⟩ := IsLocalization.Away.surj g y
  -- the numerators agree after multiplication by a power of `f * g`
  have key : algebraMap A FG (a * g ^ m) = algebraMap A FG (b * f ^ n) := by
    have h1 := congrArg (algebraMap F FG) ha
    have h2 := congrArg (algebraMap G FG) hb
    simp only [map_mul, map_pow, ← IsScalarTower.algebraMap_apply] at h1 h2 ⊢
    rw [← h1, ← h2, hxy]
    ring
  obtain ⟨N, hN⟩ := IsLocalization.Away.exists_of_eq (f * g) key
  obtain ⟨u, v, huv⟩ := h.pow (m := n + N) (n := m + N)
  refine ⟨u * (a * f ^ N) + v * (b * g ^ N), ?_, ?_⟩
  · have hu : IsUnit (algebraMap A F f ^ (n + N)) :=
      (IsLocalization.Away.algebraMap_isUnit f).pow _
    refine hu.mul_right_cancel ?_
    have e : (u * (a * f ^ N) + v * (b * g ^ N)) * f ^ (n + N) = a * f ^ N := by
      linear_combination (a * f ^ N) * huv - v * hN
    rw [← map_pow, ← map_mul, e, map_mul, ← ha, map_pow, map_pow]
    ring
  · have hu : IsUnit (algebraMap A G g ^ (m + N)) :=
      (IsLocalization.Away.algebraMap_isUnit g).pow _
    refine hu.mul_right_cancel ?_
    have e : (u * (a * f ^ N) + v * (b * g ^ N)) * g ^ (m + N) = b * g ^ N := by
      linear_combination (b * g ^ N) * huv + u * hN
    rw [← map_pow, ← map_mul, e, map_mul, ← hb, map_pow, map_pow]
    ring
```

Kâğıt üzerinde: $a, b \in A$ ile $F$'de $xf^n = a$ ve $G$'de $yg^m = b$ yazın. $FG$'de $ag^m$ ve $bf^n$ elemanları eşittir, dolayısıyla bir $N$ için $A$'da $(fg)^N(ag^m - bf^n) = 0$'dır. $a' = af^N$ ve $b' = bg^N$ koyun. O zaman $a'g^{m+N} = b'f^{n+N}$'dir. $f^{n+N}$ ve $g^{m+N}$ kuvvetleri de $A$'yı üretir, dolayısıyla $u, v$ elemanları için $uf^{n+N} + vg^{m+N} = 1$'dir. $c = ua' + vb'$ alın. O zaman $cf^{n+N} = a'(uf^{n+N} + vg^{m+N}) = a'$'dür, dolayısıyla $F$'de $c = x$'tir ve aynı biçimde $G$'de $c = y$'dir. Birinci teorem, $af^n = 0$ ve $ag^m = 0$ ile aynı düşüncedir. Programda `IsLocalization.Away.surj` payları verir, `IsLocalization.Away.exists_of_eq` $N$ üssünü verir ve `linear_combination` iki özdeşliği kontrol eder.
:::
