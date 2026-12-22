---
title: "Çözümler"
source: content/G7-algebraic-varieties/06-plane-curves/solutions.md
source_hash: "61475648"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pcrv-opening
1. $x^3 + y^3 - 3xy$'nin en düşük dereceli kısmı $-3xy$'dir. İkinci eğri için $(1 + x)^2 + (1 + y)^2 - 2 = 2x + 2y + x^2 + y^2$ hesaplarız, dolayısıyla en düşük dereceli kısım $2x + 2y$'dir.
2. $ty = t^2x^2 + t^3x^3$, yani $y = tx^2 + t^2x^3$ elde ederiz. Küçük $t$ için $y = 0$ doğrusunu görürüz.
3. $\mathbb{C}$ üzerinde $x^2 + y^2 = (y - ix)(y + ix)$'tir. Bunlar orijinde kesişen iki doğrudur ve orijin onların biricik gerçek noktasıdır.
:::

::: answer chk:pcrv-curves
1. Form $x^2z(y - z)(y + z)$'dir. $x$ bileşeninin katlılığı $2$'dir ve $z$, $y - z$ ve $y + z$'nin katlılığı $1$'dir. Karakteristik $2$'de form $x^2z(y + z)^2$'dir. O zaman üç bileşen vardır ve $x$ ile $y + z$'nin katlılığı $2$'dir.
2. @eq:pcrv-dimension gereğince $5 \cdot 8/2 = 20$'dir.
3. $z = 0$ için $x^3 + y^3 = 0$ elde ederiz. Demek ki noktalar $\varepsilon^3 = 1$ olan $[1 : -\varepsilon : 0]$'lardır, yani üç nokta.
:::

::: answer chk:pcrv-multiplicity
1. En düşük dereceli kısım $x^3 - xy^2 = x(x - y)(x + y)$'dir. Katlılık $3$'tür ve teğet doğrular $x = 0$, $y = x$ ve $y = -x$'tir. $\operatorname{char} k \ne 2$ olduğundan bunlar farklıdır. Demek ki orijin adi bir üç katlı noktadır.
2. $L^3$'ün en düşük dereceli kısmı, $L$'nin denkleminin üçüncü kuvvetidir. Demek ki katlılık $3$'tür ve $L$, katlılığı $3$ olan biricik teğet doğrudur.
3. $p = [0 : 0 : 1]$ koyun. $F(x, y, 1)$ polinomu $0$ değildir ve derecesi en çok $d$'dir, dolayısıyla en düşük dereceli kısmının derecesi en çok $d$'dir. Ancak ve ancak $F(x, y, 1)$'in bütün terimlerinin derecesi $d$ ise $m_p(F) = d$ olur. Bu, $F$'nin yalnızca $x$ ve $y$'nin bir formu olması demektir, dolayısıyla $F$, $p$'den geçen $d$ doğrunun çarpımıdır.
:::

::: answer chk:pcrv-order
1. Teğet $y = 0$'dır ve $x$ bir yerel üreteçtir. Parabol üzerinde $y = x^2$'dir, dolayısıyla $y$'nin mertebesi $2$'dir. $y - x = x(x - 1)$ fonksiyonunun mertebesi $1$'dir ve $y^3 - x^5 = x^5(x - 1)$'in mertebesi $5$'tir.
2. $L$, üç katlı iki noktadan geçen doğru olsun. $3 + 3 > 4$ olduğundan, @prop:pcrv-lines önermesinin üçüncü maddesi gereğince $L$ bir bileşendir.
3. Burada $f = y^2 - x^3$, $\mathfrak{n}^2$'nin içindedir, dolayısıyla $\mathfrak{n}/\mathfrak{n}^2$ içindeki sınıfı $0$'dır. $R/(f)$'nin maksimal ideali hâlâ iki üreteç gerektirir ve $R/(f)$ düzenli değildir.
:::

::: answer chk:pcrv-double
1. $f = y^2 - x^2y - x^3$ için $f_y = 2y - x^2$'nin sıfırı $a = \frac{1}{2}x^2$'dir ve $g = -x^3 - \frac{1}{4}x^4$'ün mertebesi $3$'tür. Demek ki tip $A_2$'dir. $f = y^2 - 2x^3y$ için $a = x^3$ ve $g = -x^6$ elde ederiz, dolayısıyla tip $A_5$'tir.
2. @eq:pcrv-normal içinde $w$ tersinir elemanı $s^2y^2 - x^{n + 1}$'in önünde kalır. Tanımda bir tersinir eleman olmasaydı $x$'i de $w$'nin $(n + 1)$. dereceden bir köküyle değiştirmemiz gerekirdi. $\operatorname{char} k$, $n + 1$'i bölüyorsa böyle bir kök bulunmayabilir.
3. Formal denk noktaların teğet doğrularının sayısı eşittir. $xy = 0$ eğrisinin iki teğet doğrusu vardır. Karakteristik $2$'de $y^2 - x^2$'nin en düşük dereceli kısmı $(y - x)^2$'dir ve $n \ge 2$ için $y^2 - x^{n + 1}$'in en düşük dereceli kısmı $y^2$'dir. Demek ki bu eğrilerin yalnızca bir teğet doğrusu vardır. @lem:pcrv-square lemmasının ispatı bozulur, çünkü $f_y$'nin türevinin değeri $2c = 0$'dır ve Hensel lemması uygulanamaz.
:::

::: answer chk:pcrv-hessian
1. $d = 2$ için $H = H(F)$ matrisi sabittir ve @eq:pcrv-euler-second, $[a]$ noktasında $\nabla F = a^{\mathsf{T}}H$ der. $\det H = 0$ ise $a^{\mathsf{T}}H = 0$ olan bir $a \ne 0$ vardır. O zaman $2F(a) = \nabla F \cdot a = 0$'dır ve $[a]$ tekil bir noktadır. Demek ki pürüzsüz bir konik için $h_F$, $0$'dan farklı bir sabittir. @thm:pcrv-hessian gereğince büküm noktası yoktur.
2. $F = yz^2 - x^3$ için Hesse determinantı $h_F = 24xz^2$'dir. Eğri üzerinde $x = 0$, $yz^2 = 0$ verir ve $z = 0$, $x = 0$ verir. Demek ki yalnızca $[0 : 0 : 1]$ ve $[0 : 1 : 0]$'da $h_F = 0$'dır. $z = 1$ parçasında eğri $y = x^3$'tür, dolayısıyla $[0 : 0 : 1]$ pürüzsüz bir noktadır ve bir büküm noktasıdır. $y = 1$ parçasında eğri $z^2 = x^3$'tür, dolayısıyla $[0 : 1 : 0]$ tekildir. Tek bir büküm noktası vardır ve eğri pürüzsüz değildir.
3. $F$'nin $L$ üzerindeki pürüzsüz bir noktasının teğeti @prop:pcrv-lines gereğince $L$'dir, dolayısıyla bu nokta bir büküm noktasıdır ve orada $h_F = 0$'dır. $F$'nin $L$ üzerindeki tekil noktalarında da Hesse determinantı $0$'dır. Demek ki $h_F$, $L$ doğrusu üzerinde sıfırdır ve $L$'nin denklemi $h_F$'yi böler.
:::

::: answer chk:pcrv-cubics
1. $4 \cdot (-27) + 27b^2 \ne 0$, yani $b \ne 2$ ve $b \ne -2$ gerekir.
2. Evet. Teoremin ispatındaki gibi, tekil bir nokta $c(x) = x^3 + x^2 + 1$'in katlı bir kökünden gelirdi. $c' = x(3x + 2)$'nin sıfırları $0$ ve $-\frac{2}{3}$'tür ve $c(0) = 1$, $c(-\frac{2}{3}) = \frac{31}{27}$'dir. Demek ki katlı kök yoktur ve sonsuzdaki biricik nokta pürüzsüzdür.
3. İndirgenebilir bir kübik bir doğru içerir. Katlı bir doğru içeriyorsa, öteki doğrunun onunla kesiştiği nokta üç katlıdır ya da kübik $L^3$'tür. Demek ki örneklerin katlı bileşeni yoktur. Bunlar, bir kesen doğruyla ya da bir teğet doğruyla birlikte pürüzsüz konikler ve ortak bir noktadan geçmeyen üç doğrudur. Birincisinin iki, sonuncusunun üç tekil noktası vardır, dolayısıyla bunlar projektif denk değildir.
:::

::: answer chk:pcrv-systems
1. $S_5$ uzayının boyutu $21$'dir. Üç katlı bir nokta $6$ koşul getirir. Demek ki $\dim W = 15$'tir ve doğrusal sistemin boyutu $14$'tür.
2. Evet. Her $sx^2 + ty^2$ formu $x$ ve $y$'nin iki doğrusal formunun çarpımıdır. Demek ki konik demetinin her eğrisinin $[0 : 0 : 1]$'de çift katlı bir noktası vardır.
3. Burada $A = y^2$ ve $B = -x^3$'tür. Demek ki $\varphi([s : t]) = [st^2 : t^3 : s^3]$'tür. Kontrol olarak $t^6 \cdot s^3 = (st^2)^3$'tür.
:::

## Alıştırmalar

::: solution exr:pcrv-folium
$\operatorname{char} k \ne 3$ ise en düşük dereceli kısım $-3xy$'dir. Orijin, iki teğet doğrusu $x = 0$ ve $y = 0$ olan çift katlı bir noktadır, dolayısıyla bir düğümdür. Karakteristik $3$'te denklem $x^3 + y^3 = (x + y)^3 = 0$'dır. Bu, katlılığı $3$ olan bir doğrudur. Demek ki orijin ve doğrunun öteki bütün noktaları, biricik teğet doğrusu $x + y = 0$ olan üç katlı noktalardır.
:::

::: solution exr:pcrv-singular-points
Form $F = y^2z - x^3 + x^2z$'dir. $z = 0$ için $x = 0$ elde ederiz. $[0 : 1 : 0]$'da $\partial F/\partial z = y^2 + x^2$ türevi $1$'dir, dolayısıyla bu nokta pürüzsüzdür.

Şimdi $z = 1$ olsun. $x$, $y$ ve $z$'ye göre türevler $2x - 3x^2$, $2y$ ve $y^2 + x^2$'dir. $\operatorname{char} k \ne 2$ ise $y = 0$'dır ve $y^2 + x^2 = 0$, $x = 0$ verir. $\operatorname{char} k = 2$ ise $x^2 = 0$'dır ve yine $y = 0$'dır. Demek ki orijin biricik tekil noktadır. En düşük dereceli kısmı $y^2 + x^2$'dir. $\operatorname{char} k \ne 2$ için bu, iki teğet doğruyla $(y - ix)(y + ix)$'tir. $\operatorname{char} k = 2$ için tek bir teğet doğruyla $(y + x)^2$'dir.
:::

::: solution exr:pcrv-quartics
@eq:pcrv-dimension gereğince boyut $4 \cdot 7/2 = 14$'tür. $L$'yi içeren kuartikler, $G$ bir kübik olmak üzere $LG$ çarpımlarıdır. Bu formların uzayı, boyutu $10$ olan $S_3$'e izomorftur. Demek ki doğrusal sistemin boyutu $9$'dur.
:::

::: solution exr:pcrv-infinity
Form $y^2z^3 - x^5$'tir. $z = 0$ için $x = 0$ elde ederiz, dolayısıyla $[0 : 1 : 0]$ sonsuzdaki biricik noktadır. $y = 1$ parçasında denklem, en düşük dereceli kısmı $z^3$ olan $z^3 - x^5 = 0$'dır. Demek ki noktanın katlılığı $3$'tür ve biricik teğet doğrusu, katlılığı $3$ olan, sonsuzdaki $z = 0$ doğrusudur.
:::

::: solution exr:pcrv-one-tangent
1. $p$'nin orijin ve $L$'nin $y = 0$ olduğu afin koordinatlar seçin. O zaman $c \ne 0$ ile $f = cy^2 + (\text{derecesi en az şu olan terimler: } 3)$'tür. $a$ ve $g$, @lem:pcrv-square lemmasındaki gibi olsun. $f(x, y) = f(x, 0) + yb(x) + y^2(\cdots)$ yazın. $yb(x)$'in bütün terimlerinin derecesi en az $3$'tür, dolayısıyla $b \in (x^2)$'dir. $f_y(x, 0) = b(x)$ ve $f_y(x, y) = b(x) + y\,(2c + \cdots)$'dır, dolayısıyla aynı biçimde $a \in (x^2)$'dir. Bu nedenle
$$ g = f(x, a) = f(x, 0) + a\,b + a^2(\cdots) \in f(x, 0) + (x^4) . $$
$g$ ve $f(x, 0)$'ın ikisi de $(x^3)$'ün içindedir. Demek ki $g$'nin mertebesi ancak ve ancak $f(x, 0)$'ın mertebesi $3$ ise $3$'tür. Birinci koşul, @thm:pcrv-double-points teoreminin ispatı gereğince $A_2$ tipi demektir: $g = 0$ için nokta bir sivri nokta değildir, değilse tipi $n + 1 = \operatorname{ord}(g)$ olan $A_n$'dir. İkinci koşul $F|_L$ için olandır.
2. $F = y^2z(z - y) - x^4$ alın. $k[y, z]$ üzerinde $x$'in bir polinomu olarak bu, $-(x^4 - y^2z(z - y))$'dir. $z$ asal elemanı sabit terimi böler, $z^2$ ise bölmez. Demek ki $F$, Eisenstein ölçütü gereğince indirgenemezdir. $z = 1$ parçasında denklem $y^2 - y^3 - x^4 = 0$'dır. Orijin, biricik teğeti $y = 0$ olan çift katlı bir noktadır ve $f(x, 0) = -x^4$'ün mertebesi $4$'tür. Demek ki bir sivri nokta değildir.
:::

::: solution exr:pcrv-product
1. $p$'yi bir afin parçanın orijinine taşıyın. $f = f_m + \cdots$ ve $g = g_n + \cdots$, en düşük dereceli kısımlarıyla denklemler olsun. O zaman $fg = f_mg_n + (\text{derecesi şundan büyük terimler: } m + n)$'dir. $k[x, y]$ bir tamlık bölgesi olduğundan $f_mg_n$ çarpımı $0$ değildir. Demek ki $m_p(FG) = m + n$'dir. $f_mg_n$'nin doğrusal çarpanları $f_m$'ninkiler ve $g_n$'ninkilerdir. Demek ki $FG$'nin teğet doğruları $F$'nin ve $G$'nin teğet doğrularıdır ve katlılıkları toplanır.
2. $G$ ve $H$ derecesi pozitif olan formlar olmak üzere $F = GH$ olsun. Bunlar $\mathbb{P}^2$ üzerinde iki formdur ve $2 \le \dim \mathbb{P}^2$'dir. Demek ki ortak bir $p$ sıfırları vardır (@cor:vdim-many-equations). O zaman $m_p(F) = m_p(G) + m_p(H) \ge 2$'dir ve $F$, $p$'de tekildir.
:::

::: solution exr:pcrv-invariant
$M = (x, y)$ olmak üzere $f = f_m + f_{m + 1} + \cdots$ ve $X', Y' \in M^2$ ile $X = X_1 + X'$, $Y = Y_1 + Y'$ yazın. Derecesi $j$ olan bir tek terimli için
$$ X^iY^{j - i} - X_1^iY_1^{j - i} \in M^{j + 1} , $$
geçerlidir, çünkü açılımın her terimi $M$'den $j$ çarpan içerir ve bunlardan en az biri $M^2$ içindeki $X'$ ya da $Y'$'dür. Demek ki $f_j(X, Y)$, $M^{j + 1}$'in bir elemanı farkıyla $f_j(X_1, Y_1)$'dir. $j > m$ için $f_j(X, Y)$'nin tamamı $M^{m + 1}$'in içindedir. Bunlar birlikte $f(X, Y) - f_m(X_1, Y_1) \in M^{m + 1}$ verir.

$f_m(X_1, Y_1)$ formunun derecesi $m$'dir ya da form $0$'dır. $X_1$ ve $Y_1$ doğrusal bağımsız olduğundan, $f_m$'den tersinir bir doğrusal yerine koymayla elde edilir. Ters yerine koyma $f_m \ne 0$'ı geri verir, dolayısıyla $f_m(X_1, Y_1) \ne 0$'dır. Bu nedenle $f(X, Y)$'nin en düşük dereceli kısmıdır ve mertebe $m$'dir.
:::

::: solution exr:pcrv-hyperflex
Form $F = yz^3 - x^4$'tür. $0$'dan farklı ikinci türevler $F_{xx} = -12x^2$, $F_{yz} = 3z^2$ ve $F_{zz} = 6yz$'dir. Demek ki
$$ h_F = \det \begin{pmatrix} -12x^2 & 0 & 0 \\ 0 & 0 & 3z^2 \\ 0 & 3z^2 & 6yz \end{pmatrix} = 108\,x^2z^4 . $$
$z = 0$ için $F$'nin biricik noktası $[0 : 1 : 0]$'dır. Orada denklem $z^3 = x^4$'tür, dolayısıyla nokta tekildir. $z \ne 0$ için koşul $x = 0$'dır. Demek ki orijin biricik büküm noktasıdır. Orada $x$ bir yerel üreteçtir. Hesse determinantının mertebesi $2$'dir ve eğri üzerinde $y = x^4$ olduğundan $y = 0$ teğet doğrusunun mertebesi $4$'tür.
:::

::: solution exr:pcrv-node-parameter
Burada $F = z(y^2 - x^2) - x^3$'tür, dolayısıyla @eq:pcrv-monoid içinde $A = y^2 - x^2$ ve $B = -x^3$'tür. Bu, şunu verir:
$$ \varphi([s : t]) = [\,s(t^2 - s^2) : t(t^2 - s^2) : s^3\,] . $$
$t = \pm s$ ise görüntü $[0 : 0 : 1]$ düğümüdür ve başka hiçbir $[s : t]$ düğümü vermez. Şimdi $[a : b : c]$ eğrinin başka bir noktası olsun. O zaman $(a, b) \ne (0, 0)$'dır ve $b^2 = a^2$, $a^3 = 0$ ve $a = b = 0$ verirdi. Demek ki $A(a, b) \ne 0$'dır. Nokta, düğümden $(a, b)$ yönünde geçen doğrunun üzerindedir ve bu doğru, düğümün dışında, eğrinin yalnızca bir noktasını içerir. Demek ki nokta $\varphi([a : b])$'dir ve ona yalnızca $[a : b]$'den gidilir. Bu nedenle $\varphi$ örtendir ve yalnızca düğüme iki kez gidilir.

Dönüşüm ve onun $[a : b : c] \mapsto [a : b]$ tersi $\mathbb{F}_q$ üzerinde verilmiştir. Demek ki düğümün dışındaki, $\mathbb{F}_q$ üzerindeki noktalar, $\mathbb{P}^1(\mathbb{F}_q)$'nun $q + 1$ noktasından $[1 : 1]$ ve $[1 : -1]$ çıkarıldığında kalanlara karşılık gelir. Düğümle birlikte $q - 1 + 1 = q$ nokta elde ederiz.
:::

::: solution exr:pcrv-parabola
1. $m = 5$ ya da $6$ ile $f = (y - x^2)^2 - x^m$ olsun. O zaman $f_y = 2(y - x^2)$'dir, dolayısıyla $a = x^2$ ve $g = -x^m$'dir. Tip $A_{m - 1}$'dir, yani sırasıyla $A_4$ ve $A_5$'tir.
2. $f = (y - x^2)^2 - xy^3$ alın. Derecesi $4$'tür ve orijindeki en düşük dereceli kısmı $y^2$'dir. $y = a \in (x)$ ile $f_y = 2(y - x^2) - 3xy^2 = 0$ denklemi önce $a \in (x^2)$'yi, sonra $a - x^2 = \frac{3}{2}xa^2 \in (x^5)$'i verir. Demek ki
$$ g = (a - x^2)^2 - xa^3 = -x^7 + (\text{derecesi en az şu olan terimler: } 8) . $$
Mertebe $7$'dir ve tip $A_6$'dır. Orijinde hiçbir katlı çarpan sıfır olmaz, çünkü aksi hâlde $g$, $0$ olurdu.
:::

::: solution exr:pcrv-several
$r$ üzerinde tümevarım kullanırız. $r = 1$ için iddia, @prop:pcrv-conditions önermesinin ikinci maddesidir. $r \ge 2$ olsun ve $W' \subseteq S_d$, $p_2, \dots, p_r$'deki koşullara ait uzay olsun. Tümevarım gereğince koboyutu $\sum_{i \ge 2} \frac{1}{2}m_i(m_i + 1)$'dir. $W$'nin $W'$ içindeki koboyutunun $\frac{1}{2}m_1(m_1 + 1)$ olduğunu gösteririz.

$p_1$'in orijin olduğu bir afin parça seçin ve $M = (x, y) \subset k[x, y]$ olsun. O zaman $W$ şu doğrusal dönüşümün çekirdeğidir:
$$ \rho : W' \to k[x, y]/M^{m_1} , \qquad F \mapsto F(x, y, 1) \bmod M^{m_1} . $$
Hedefin boyutu $\frac{1}{2}m_1(m_1 + 1)$'dir. Demek ki $\rho$'nun örten olması yeter. $j \ge 2$ için $L_j$, $p_j$'den geçen ve $p_1$'i içermeyen bir doğru olsun. $G = \prod_{j \ge 2} L_j^{m_j}$ koyun; bu, derecesi $s = m_2 + \cdots + m_r$ olan ve $G(p_1) \ne 0$ sağlayan bir formdur. Derecesi $d - s$ olan her $H$ formu için $GH$ çarpımı $W'$'nün içindedir. Varsayım gereğince $d - s \ge m_1 - 1$'dir. Demek ki $H(x, y, 1)$ polinomları, derecesi en çok $d - s$ olan bütün polinomlardır ve $M^{m_1}$ modülündeki bütün sınıfları verirler. $G(x, y, 1)$'in sınıfı $k[x, y]/M^{m_1}$'de bir tersinir elemandır, çünkü sabit terimi $0$ değildir. Demek ki $GH$ çarpımlarının sınıfları da bütün sınıflardır ve $\rho$ örtendir.

Sınır için $m_1 = m_2 = 2$ olan iki nokta alın. Sınır $d \ge 3$'tür ve $d = 2$ için koboyut, @pit:pcrv-dependent gereğince, $6$ değil $5$'tir.
:::

::: solution exr:pcrv-hesse
$F = x^3 + y^3 + z^3 + 3\lambda xyz$ olsun. $3 \ne 0$ olduğundan bir nokta ancak ve ancak şunlar geçerliyse tekildir:
$$ x^2 = -\lambda yz , \qquad y^2 = -\lambda zx , \qquad z^2 = -\lambda xy . $$
Bir koordinat, diyelim $x$, $0$ ise $y^2 = z^2 = 0$'dır ve bu mümkün değildir. Demek ki $xyz \ne 0$'dır. Üç denklemin çarpımı $(xyz)^2 = -\lambda^3(xyz)^2$'dir, dolayısıyla $\lambda^3 = -1$'dir.

Tersine, $\lambda^3 = -1$ olsun. O zaman $[1 : 1 : \lambda^2]$ tekil bir noktadır: $-\lambda \cdot \lambda^2 = 1$ ve $\lambda^4 = -\lambda$'dır. Bu, iddiayı ispatlar.

Eğri demetinin eğrileri, bütün $\lambda \in k$ için $F$ eğrileri ve üç tekil noktası olan $xyz$ eğrisidir. $\lambda^3 = -1$ için $z' = -\lambda z$ koyun. O zaman $z'^3 = z^3$ ve $F = x^3 + y^3 + z'^3 - 3xyz'$'dür. $\omega^3 = 1$'in bir $\omega \neq 1$ köküyle bu şudur:
$$ (x + y + z')(x + \omega y + \omega^2z')(x + \omega^2y + \omega z') . $$
Demek ki eğri demetinin dört tekil eğrisi vardır ve bunların her biri, ortak bir noktadan geçmeyen üç doğrudan oluşur. Son ifade için, üç çarpanın katsayılarının matrisinin, determinantı $0$'dan farklı bir Vandermonde matrisi olduğuna dikkat edin.
:::

::: solution exr:pcrv-hermitian
Birinci türevler $(p + 1)x^p = x^p$, $y^p$ ve $z^p$'dir. Bunların $\mathbb{P}^2$'de ortak sıfırı yoktur, dolayısıyla $F$ pürüzsüzdür. $x^p$, $y^p$, $z^p$'nin türevlerinin hepsi $0$'dır. Demek ki $H(F) = 0$ ve $h_F = 0$'dır.

$[a]$, $F$'nin bir noktası ve $[v]$ onun teğet doğrusunun başka bir noktası olsun. Demek ki $\sum a_i^pv_i = 0$'dır. $(a_i + tv_i)^p = a_i^p + t^pv_i^p$ olduğundan şunu elde ederiz:
$$ F(a + tv) = \sum_i (a_i^p + t^pv_i^p)(a_i + tv_i) = F(a) + t\sum_i a_i^pv_i + t^p\sum_i v_i^pa_i + t^{p + 1}F(v) . $$
İlk iki terim $0$'dır. Demek ki teğet doğrunun $[a]$'daki mertebesi en az $p \ge 3$'tür ya da teğet doğru eğrinin içindedir. Bu nedenle $[a]$ bir büküm noktasıdır. $d - 1 = p$, $k$'de $0$ olduğundan @thm:pcrv-hessian teoreminin ispatı burada uygulanamaz. $p = 2$ için bir nokta yalnızca $\sum v_i^2a_i = 0$ ise ya da doğru eğrinin içindeyse bir büküm noktasıdır.
:::

::: solution exr:pcrv-fourfold
$f_\lambda$ ve $f_\mu$ üzerindeki orijinler formal denk olsun, yani $\varphi(f_\lambda) = uf_\mu$ olsun. @prop:pcrv-invariant önermesinin kuvvet serileri için de geçerli olan üçüncü maddesi gereğince, sol tarafın en düşük dereceli kısmı, doğrusal bağımsız $X_1, Y_1$ doğrusal formlarıyla $f_\lambda(X_1, Y_1)$'dir. Sağ tarafın en düşük dereceli kısmı $u(0)f_\mu$'dür. Demek ki tersinir bir doğrusal dönüşüm, dört $f_\mu = 0$ doğrusunu dört $f_\lambda = 0$ doğrusuna taşır.

Orijinden geçen bir doğru $\mathbb{P}^1$'in bir noktasıdır. $x/y$ koordinatıyla $f_\lambda$'nın dört doğrusu $0, \infty, 1, \lambda$'dır. Demek ki $\mathbb{P}^1$'in, $\{0, \infty, 1, \mu\}$'yü $\{0, \infty, 1, \lambda\}$'ya taşıyan bir $T$ koordinat değişikliği vardır. $0, \infty, 1, \mu$'nün görüntüleri için $24$ olası sıra vardır. $0, \infty, 1$'in görüntüleri $T$'yi belirler (@prop:pvar-frames) ve o zaman $\mu$ dördüncü noktanın ters görüntüsüdür. Demek ki en çok $24$ tane $\mu$ değeri vardır. $k$ sonsuz olduğundan sonsuz sayıda sınıf vardır.

Adi üç katlı noktalar için üç teğet doğru $\mathbb{P}^1$'in üç noktasıdır. @prop:pvar-frames gereğince farklı noktaların bütün üçlüleri denktir. Demek ki en düşük dereceli kısım onları ayırt edebilecek hiçbir sayı vermez.
:::

::: solution exr:pcrv-bitangents
İfadeyi $F = x^4 + y^4 + z^4$ için eksiksiz ispatlarız. Karakteristik $0$'daki bütün pürüzsüz kuartikler için $28$ sayısı Plücker'indir [@plucker1839] ve onu burada ispatlamayız.

$4 \ne 0$ olduğundan $F$ pürüzsüzdür. Bir doğru $ux + vy + wz = 0$ ile verilir. Önce, $e \ne 0$ ile $x^4 + ey^4$'ün bir formun karesi olmadığına dikkat edin, çünkü dört farklı doğrusal çarpanı vardır.

*$uvw = 0$ olan doğrular.* Simetri gereğince $w = 0$ olsun. Ayrıca $u = 0$ ya da $v = 0$ ise doğru $y = 0$ ya da $x = 0$'dır ve $F$'nin kısıtlaması $x^4 + z^4$ ya da $y^4 + z^4$'tür; bu bir kare değildir. Değilse doğru, $a \ne 0$ ile $y = ax$'tir ve $F|_L = (1 + a^4)x^4 + z^4$'tür. Bu, ancak ve ancak $a^4 = -1$ ise bir karedir. O zaman $F|_L = z^4$'tür, dolayısıyla doğrunun $z = 0$ olan tek bir noktadaki değme mertebesi $4$'tür. $4$ doğru elde ederiz, $u = 0$ ve $v = 0$ durumlarıyla birlikte $12$ doğru.

*$uvw \ne 0$ olan doğrular.* Doğru, $ab \ne 0$ ile $z = ax + by$'dir ve
$$ F|_L = (1 + a^4)x^4 + 4a^3b\,x^3y + 6a^2b^2\,x^2y^2 + 4ab^3\,xy^3 + (1 + b^4)y^4 . $$
Bu, $(\alpha x^2 + \beta xy + \gamma y^2)^2$ olsun. Katsayıları karşılaştırarak şunları elde ederiz:
$$ \alpha^2 = 1 + a^4 , \quad \alpha\beta = 2a^3b , \quad \beta^2 + 2\alpha\gamma = 6a^2b^2 , \quad \beta\gamma = 2ab^3 , \quad \gamma^2 = 1 + b^4 . $$
Demek ki $\alpha, \beta, \gamma$'nın hiçbiri $0$ değildir ve $\alpha/\gamma = a^2/b^2$'dir. $\delta \ne 0$ ile $\alpha = \delta a^2$ ve $\gamma = \delta b^2$ yazın. O zaman $\beta = 2ab/\delta$'dır ve üçüncü denklem $4/\delta^2 + 2\delta^2 = 6$ olur, yani
$$ (\delta^2 - 1)(\delta^2 - 2) = 0 . $$
$\delta^2 = 1$ ise $\alpha^2 = a^4$'tür ve bu, $\alpha^2 = 1 + a^4$ ile çelişir. Demek ki $\delta^2 = 2$'dir ve $2a^4 = 1 + a^4$, $a^4 = 1$ verir. Aynı biçimde $b^4 = 1$'dir. Tersine, $a^4 = b^4 = 1$ ve $\delta^2 = 2$ için beş denklemin hepsi geçerlidir. Bunlar $16$ doğrudur.

Bunlar için $\beta = 2ab/\delta = \delta ab$'dir ve kuadratik form $\delta(a^2x^2 + abxy + b^2y^2)$'dir. Diskriminantı $\delta^2(a^2b^2 - 4a^2b^2) = -6a^2b^2$'dir. $\operatorname{char} k \ne 2, 3$ olduğundan bu $0$ değildir. Demek ki bu doğruların iki değme noktası vardır.

Toplam $12 + 16 = 28$ çift teğet vardır ve bunların $12$'sinin yalnızca bir değme noktası vardır.
:::

::: solution exr:pcrv-harnack
Aşağıdaki ispat, alıştırmadaki, topolojiden gelen iki olgu dışında eksiksizdir. Sınır Harnack'ındır [@harnack1876].

*Adım 1: mertebeler için bir sınır.* $\mathbb{C}$ üzerinde $F$ pürüzsüz eğri ve $G$, $F$'nin bölmediği, derecesi $e$ olan bir form olsun. @exr:pcrv-product gereğince $F$ indirgenemezdir. Demek ki $F$ ve $G$'nin yalnızca sonlu sayıda ortak noktası vardır ve bir koordinat değişikliğinden sonra bunların hiçbirinde $z = 0$ değildir. $f$ ve $g$ homojenlikten çıkarılmış hâlleri ve $B = \mathbb{C}[x, y]/(f, g)$ olsun. $n < 0$ için $S_n = 0$ olsun. $n \ge d + e$ için
$$ S_{n - d} \oplus S_{n - e} \to S_n , \qquad (P, Q) \mapsto PF + QG $$
dönüşümünün çekirdeği, $F$ ve $G$'nin ortak çarpanı olmadığından, $R \in S_{n - d - e}$ olan $(RG, -RF)$ çiftlerinden oluşur. Demek ki koçekirdeğinin boyutu $\dim S_n - \dim S_{n - d} - \dim S_{n - e} + \dim S_{n - d - e} = de$'dir. Derecesi en çok $n$ olan polinomlar, $S_n$'deki formların homojenlikten çıkarılmış hâlleridir. Demek ki bunların $B$ içindeki görüntüsünün boyutu en çok $de$'dir. Bu, bütün büyük $n$'ler için geçerlidir, dolayısıyla $\dim B \le de$'dir.

$B$ halkasının boyutu sonludur, dolayısıyla $p$ ortak sıfırlarındaki yerelleştirmelerinin çarpımıdır. @prop:pcrv-local-ring gereğince $p$'deki yerelleştirme $\mathcal{O}_{C, p}/(g)$'dir. $\mathcal{O}_{C, p}$, kalan sınıfı cismi $\mathbb{C}$ olan bir ayrık değerleme halkası olduğundan bunun boyutu $\operatorname{ord}_p(G)$'dir. Demek ki
$$ \sum_p \operatorname{ord}_p(G) = \dim B \le de . $$

*Adım 2: parite.* $O$, gerçek eğrinin bir bileşeni olsun. $O$, $S^2$ üzerindeki kapalı bir $\widetilde{O}$ eğrisine yükseliyorsa $O$'ya bir oval deriz. $G$, $F$'nin bölmediği gerçek bir form olsun. $O$ bir ovalse, $\operatorname{ord}_p(G)$'nin $p \in O$ noktaları üzerinden toplamının çift sayı olduğunu iddia ediyoruz.

Bir $p \in O$ noktasının yakınında, $p$'den geçen ve teğet olmayan gerçek bir $\ell$ doğrusu seçin. Kapalı fonksiyon teoremi gereğince gerçek eğrinin $p$ yakınında, bir afin parçada, $\gamma(0) = p$ ve $\gamma'(0) \ne 0$ olan gerçek analitik bir $\gamma(t)$ parametrizasyonu vardır. $f(\gamma(t)) = 0$ olduğundan $f$'nin $p$'deki doğrusal kısmı $\gamma'(0)$'da sıfırdır. Demek ki $\gamma'(0)$ teğet doğrunun yönüdür ve $\ell(\gamma(t))$'nin $t = 0$'da basit bir sıfırı vardır. $\ell$ fonksiyonu bir yerel üreteçtir, dolayısıyla $r = \operatorname{ord}_p(G)$ ve $u(p) \ne 0$ ile $g = u\ell^r$'dir. Bu nedenle $g(\gamma(t))$'nin $t = 0$'da mertebesi tam $r$ olan bir sıfırı vardır. Demek ki $G$, $\widetilde{O}$ üzerinde $p$'de ancak ve ancak $r$ tek sayıysa işaret değiştirir. Kapalı bir eğri üzerinde, sonlu sayıda sıfırı olan sürekli bir fonksiyonun işaret değişimlerinin sayısı bir çift sayıdır. Yükseltme, $\widetilde{O}$'yu $O$'ya birebir ve örten olarak gönderir. Demek ki mertebesi tek sayı olan $p \in O$ noktalarının sayısı bir çift sayıdır ve iddia çıkar.

*Adım 3: sınır.* $c = \frac{1}{2}(d - 1)(d - 2)$ olsun ve en az $c + 2$ bileşen bulunduğunu varsayın. Farklı bileşenler kesişmez. Demek ki ikinci olgu gereğince bunlardan en çok biri oval değildir. $O_1, \dots, O_{c + 1}$ ovallerini ve bir $O'$ bileşenini daha seçin. Her $O_i$ üzerinde bir nokta ve $O'$ üzerinde $d - 3$ nokta seçin. Bu noktaların sayısı şudur:
$$ c + 1 + d - 3 = \tfrac{1}{2}d(d - 1) - 1 = \dim S_{d - 2} - 1 . $$
Her gerçek nokta, katsayıları gerçek olan bir doğrusal koşul verir. Demek ki bunların hepsinde sıfır olan, derecesi $d - 2$ olan gerçek bir $G \ne 0$ formu vardır. $d - 2 < d$ olduğundan $F$ formu $G$'yi bölmez. Her $O_i$ ovali üzerinde mertebelerin toplamı çift sayıdır ve $0$ değildir, dolayısıyla en az $2$'dir. $O'$ üzerindeki noktalarla birlikte şunu elde ederiz:
$$ \sum_p \operatorname{ord}_p(G) \ge 2(c + 1) + (d - 3) = d(d - 2) + 1 . $$
Bu, $e = d - 2$ ile adım 1'deki $de$ sınırıyla çelişir. Demek ki en çok $c + 1$ bileşen vardır.
:::

::: solution exr:pcrv-compute
$\mathbb{F}_7$'de $2 \neq 0$ olduğundan, $y^2 = f(x)$'in tekil bir noktası, $r$, $f$'nin katlı bir kökü olmak üzere bir $(r, 0)$ noktasıdır. $r$'yi $0$'a taşıyın. O zaman @lem:pcrv-square lemmasında $a = 0$ ve $g = -f$'dir. Demek ki tip $A_{m - 1}$'dir; burada $m \ge 2$ kökün katlılığıdır. Program aynı tipleri bulur ve çiftlerin sayıları şöyledir.

| Tip | $A_1$ | $A_2$ | $A_3$ | $A_4$ | $A_5$ |
| --- | --- | --- | --- | --- | --- |
| Çiftlerin sayısı | $14406$ | $2058$ | $294$ | $42$ | $7$ |

Formül için, derecesi $6 - m$ olan ve $h(r) \ne 0$ sağlayan monik bir $h$ ile $f = (x - r)^mh$ yazın. $r$ için $7$ seçenek vardır. $m < 6$ için $7^{6 - m}$ tane monik $h$ polinomunun $h(r)$ değerleri eşit dağılmıştır, çünkü sabit terim serbesttir. Demek ki bunların $6 \cdot 7^{5 - m}$ tanesinde $h(r) \ne 0$'dır. Bu, $A_{m - 1}$ tipi için $7 \cdot 6 \cdot 7^{5 - m} = 6 \cdot 7^{6 - m}$ çift verir. $m = 6$ için $h = 1$ ve $7$ çift vardır.
:::

::: solution exr:pcrv-lean
Bir tamlık bölgesi üzerinde derecesi $2$ ya da $3$ olan monik bir polinom ancak ve ancak kökü yoksa indirgenemezdir. Bir $g \in k[x]$ kökü $g^2 = x^3$ sağlardı ve o zaman $2\deg g = 3$ olurdu.

```lean
import Mathlib.Algebra.Polynomial.SpecificDegree

open Polynomial

example {k : Type*} [Field k] :
    Irreducible (X ^ 2 - C (X ^ 3) : k[X][X]) := by
  have hm : (X ^ 2 - C (X ^ 3) : k[X][X]).Monic :=
    monic_X_pow_sub_C _ two_ne_zero
  have hd : (X ^ 2 - C (X ^ 3) : k[X][X]).natDegree = 2 :=
    natDegree_X_pow_sub_C _
  rw [hm.irreducible_iff_roots_eq_zero_of_degree_le_three hd.ge (by omega)]
  refine Multiset.eq_zero_of_forall_notMem fun g hg => ?_
  have h : g ^ 2 = X ^ 3 := by
    simpa [IsRoot, sub_eq_zero] using isRoot_of_mem_roots hg
  have h2 := congrArg natDegree h
  rw [natDegree_pow, natDegree_X_pow] at h2
  omega
```
:::
