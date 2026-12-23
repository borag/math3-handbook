---
title: "Çözümler"
source: content/G13-schemes/02-spectrum-of-a-ring/solutions.md
source_hash: "4a87b1d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:aff-opening
1. $100 = 2^2 \cdot 5^2$'dir, dolayısıyla sıfırlar, ikisinin de mertebesi $2$ olan $2$ ve $5$'tir. $3$'teki değer $1$, $7$'deki değer $2$'dir.
2. $45/14 = 3^2 \cdot 5/(2 \cdot 7)$'dir. $3$'te $2$ mertebeli, $5$'te $1$ mertebeli bir sıfır vardır. Kutuplar, mertebesi $1$ olan $2$ ve $7$'dir. $11$'de $45 = 1$ ve $14 = 3$'tür, dolayısıyla değer $1/3 = 4$'tür.
3. Farkları $30$ ile bölünür. Bütün asallardaki değerleri aynıysa farkları her asalla bölünür, dolayısıyla $0$'dır ve sayılar eşittir.
:::

::: answer chk:aff-points
1. $x^4 - 4 = (x^2 - 2)(x^2 + 2)$'dir ve iki çarpan da $\mathbb{Q}$ üzerinde indirgenemezdir. Noktalar, kalan sınıfı cismi $\mathbb{Q}(\sqrt{2})$ olan $(x^2 - 2)$ ve $\mathbb{Q}(\sqrt{-2})$ olan $(x^2 + 2)$'dir.
2. $(2)$'de sıfırdır, ama değerin $1$ olduğu $(3)$'te değildir. Değerleri $0$ ve $1$ olan elemanlar $4$ ve $10$'dur. Farkları nilpotent $6$ elemanıdır.
3. Değer $x^2 + 1 \in k(x)$'tir. Hiçbir zaman $0$ değildir.
4. $2$ üzerinde polinom $x - 1$'dir, dolayısıyla nokta $(2, x - 1)$'dir. $3$ üzerinde $-1$'dir, dolayısıyla nokta yoktur. $5$ üzerinde $3 \cdot 2 = 1$'dir, dolayısıyla nokta $(5, x - 2)$'dir.
:::

::: answer chk:aff-structure-sheaf
1. Asal çarpanları tam olarak $2$ ve $3$ olan $n$ sayıları için, yani $i, j \ge 1$ olmak üzere $n = \pm 2^i3^j$ için. $144 = 8 \cdot 18$ olduğundan $5/18 = 40/144 = 40/12^2$'dir.
2. $2$, $3$ modülünde tersinir ve $4$ modülünde nilpotent olduğundan $\mathcal{O}_X(D(2)) = (\mathbb{Z}/12)_2 = \mathbb{Z}/3$'tür. Aynı yolla $\mathcal{O}_X(D(3)) = \mathbb{Z}/4$'tür. @thm:rcrt-crt gereğince $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$'tür. Bu, ortak kısmı boş olan $D(2)$ ve $D(3)$ örtüsü için demet koşuludur.
3. Ortak değer $b$ ise $a_1 = 4b$ ve $a_2 = 9b$'dir. $1 = 9 - 2 \cdot 4$'ten $b = a_2 - 2a_1$ elde ederiz.
4. @eq:aff-relation bağıntısı geçersizdir, çünkü $1$, $N \ge 1$ için $2^N$'nin bir katı değildir. Yapıştırma önermesi geçersizdir: $1/2 \in \mathbb{Z}[1/2]$, biricik ortak kısımda kendisiyle uyuşur ve bir tam sayı değildir. $\mathbb{Z} \to \mathbb{Z}[1/2]$ dönüşümü yine birebirdir, ama yalnızca $\mathbb{Z}$ bir tamlık bölgesi olduğu için.
:::

::: answer chk:aff-duality
1. Bunlar $\mathbb{Z}[i] \to \mathbb{F}_5$ homomorfizmalarıdır. $i$'nin görüntüsü $x^2 + 1$'in bir köküdür, dolayısıyla $2$ ya da $3$'tür ve iki morfizma vardır. $\mathbb{F}_3$'te kök yoktur, dolayısıyla $\operatorname{Spec}\mathbb{F}_3$'ten morfizma yoktur.
2. Bir $\mathbb{Z}[t, t^{-1}] \to \Gamma(X, \mathcal{O}_X)$ homomorfizması, $t$'nin, herhangi bir tersinir eleman olabilen görüntüsüyle verilir. Demek ki morfizmalar $X$ üzerindeki tersinir fonksiyonlardır.
3. Görüntü $(0)$ jenerik noktasıdır. Açık değildir, çünkü $\operatorname{Spec}\mathbb{Z}$'nin boş olmayan bir açık kümesi yalnızca sonlu sayıda noktayı dışarıda bırakır. Kapalı değildir, çünkü kapanışı bütün uzaydır.
4. Hayır. Bir $\mathbb{Q} \to \mathbb{F}_2$ homomorfizmasında tersinir $2$ elemanının görüntüsü tersinirdir, ama $\mathbb{F}_2$'de $2 = 0$'dır. $\operatorname{Spec} 0 = \varnothing$'den tam olarak bir tane vardır.
:::

::: answer chk:aff-nilpotents
1. Daha büyük bir ideal daha küçük bir alt şema verir. Demek ki $\operatorname{Spec}\mathbb{Z}/2 \subseteq \operatorname{Spec}\mathbb{Z}/4 \subseteq \operatorname{Spec}\mathbb{Z}/12$ ve $\operatorname{Spec}\mathbb{Z}/2 \subseteq \operatorname{Spec}\mathbb{Z}/6 \subseteq \operatorname{Spec}\mathbb{Z}/12$'dir. $(4)$ ve $(6)$'dan hiçbiri ötekini içermez.
2. $F(0, y) = 0$ ve $F_x(0, 0) = 0$ olanlar. Bunlar $(x^2, xy)$'nin elemanlarıdır.
3. Halka $k[x, y]/(x^2 + y^2 - 1, y - 1) = k[x]/(x^2)$'dir. Demek ki kesişim, yatay yönüyle birlikte $(0, 1)$ noktasıdır. Bu, her karakteristikte geçerlidir.
4. $\mathbb{Z}/6$ için evet, birinci mertebeden: ideal $(6)$'dır ve $\mathbb{Z}/12$'de $6^2 = 0$'dır. $\mathbb{Z}/4$ için hayır: $4^2 = 16 = 4$ olduğundan $(4)$ ideali nilpotent değildir. Ayrıca $\operatorname{Spec}\mathbb{Z}/4$'ün yalnızca bir noktası vardır.
:::

::: answer chk:aff-gallery
1. $\operatorname{Spec}\mathbb{Z}/30$'un noktaları $(2)$, $(3)$, $(5)$'tir ve $8$ alt kümenin hepsi açıktır. Yalnızca $0$ nilpotenttir. $k[x]/(x^2(x - 1))$ halkası $k[\varepsilon] \times k$'dir. Spektrumunun noktaları $(x)$ ve $(x - 1)$'dir ve $4$ alt kümenin hepsi açıktır. Nilpotent fonksiyonlar $x(x - 1)$'in katlarıdır. $(x - 1)$'in yakınında $0$'dırlar, dolayısıyla $(x)$'te yaşarlar.
2. $V(xy)$'nin tümleyeni $D(xy)$'dir. @prop:aff-basic-affine gereğince afindir ve halkası $k[x, y]_{xy} = k[x, x^{-1}, y, y^{-1}]$'dir.
3. Halka, $k[x]$'ten büyük olan $k[x]_x = k[x, x^{-1}]$'dir. $1/x$ fonksiyonunun kutbu çıkarılan noktadadır.
4. Evet. $1 = 3 - 2$ olduğundan hiçbir asal $2$ ve $3$'ün ikisini birden içermez. Demek ki birleşim bütün $\operatorname{Spec}\mathbb{Z}[x]$ uzayıdır.
:::

::: answer chk:aff-fibres
1. Halkalar $\mathbb{F}_p[x]/(x^2 - 2)$'dir. $2$ üzerinde $\mathbb{F}_2[x]/(x^2)$'dir, yani çift katlı bir noktadır. $3$ üzerinde $2$ sayısı bir kare değildir ve halka $\mathbb{F}_9$'dur, yani derecesi $2$ olan tek bir noktadır. $7$ üzerinde $3^2 = 2$'dir ve halka $\mathbb{F}_7 \times \mathbb{F}_7$'dir, yani iki noktadır.
2. Halka $k[x, y]/(xy - c)$'dir. $c \ne 0$ için $k[x, x^{-1}]$'dir; bu bir tamlık bölgesidir. $c = 0$ için $xy = 0$ olduğundan değildir.
3. Halkalar $\mathbb{F}_2$, $\mathbb{F}_3$, $0$ ve $0$'dır. Demek ki $5$ ve $(0)$ üzerindeki lifler boştur. $1, 1, 0, 0$ boyutlarının en az ikisi farklı olduğundan, @prop:aff-fibre-degree gereğince $\mathbb{Z}/12$ serbest değildir.
4. Bütün lifler, ancak ve ancak $\operatorname{Spec} B$ boş ise boştur ve bu $B = 0$ demektir.
:::

::: answer chk:aff-computing
1. Burada $a_1f_2 - a_2f_1 = 3 - 2 = 1$'dir ve $\mathbb{Z}/6$'da $f_1f_2 = 6 = 0$'dır. Demek ki $N = 1$'dir. Bir bağıntı $1 \cdot 2^2 + 5 \cdot 3^2 = 49 = 1$'dir. Demek ki $b = 1 \cdot 1 \cdot 2 + 5 \cdot 1 \cdot 3 = 17 = 5$'tir. Kontrol: $\mathbb{Z}/3$'te $5 \cdot 2 = 1$ ve $\mathbb{Z}/2$'de $5 \cdot 3 = 1$'dir.
2. $4$ ve $6$ sayılarının ortak çarpanı $2$'dir, dolayısıyla $D(4)$ ve $D(6)$, $(2)$ noktasını örtmez. $2/4 = 3/6$ kesirleri eşittir ve bir tam sayı değildir.
3. $2$ üzerinde: derecesi $1$ ve katlılığı $2$ olan $(2, x)$ noktası. $3$ üzerinde: derecesi $2$ ve katlılığı $1$ olan $(3, x^2 - 2)$ noktası. $7$ üzerinde: ikisinin de derecesi $1$ ve katlılığı $1$ olan $(7, x - 3)$ ve $(7, x - 4)$ noktaları.
4. Halka $\mathbb{Z}/(3^2 + 1) = \mathbb{Z}/10 \cong \mathbb{Z}/2 \times \mathbb{Z}/5$'tir. Eğriler $2$ ve $5$ üzerinde kesişir.
:::

## Alıştırmalar

::: solution exr:aff-eighty-four
1. $84 = 2^2 \cdot 3 \cdot 7$'dir. Sıfırlar, mertebesi $2$ olan $2$ ve mertebesi $1$ olan $3$ ve $7$'dir. $5$, $11$ ve $13$'teki değerler $4$, $7$ ve $6$'dır. $(0)$'daki değer $84 \in \mathbb{Q}$'dur.
2. Sayı, $a, b, c \ge 1$ olmak üzere $n = 2^a3^b7^c$'dir, dolayısıyla $42$'nin bir katıdır. $42$ ve $84$ katlarının $5$'teki değerleri $2$ ve $4$'tür. Sonraki kat, değeri $1$ olan $126 = 2 \cdot 3^2 \cdot 7$'dir. Demek ki $n = 126$'dır.
:::

::: solution exr:aff-real-points
1. $\mathbb{R}$ üzerinde $f = (x - 1)(x + 1)(x^2 + 1)$'dir. Sıfırlar, kalan sınıfı cismi $\mathbb{R}$ olan $(x - 1)$ ve $(x + 1)$ ile $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ olan $(x^2 + 1)$'dir. $\mathbb{C}$ üzerinde dört sıfır vardır: $a = 1, -1, i, -i$ olan, hepsinin kalan sınıfı cismi $\mathbb{C}$ olan $(x - a)$ noktaları.
2. Bu noktada $x^2 = -x - 1$'dir, dolayısıyla $x^3 = -x^2 - x = 1$'dir. $x$'in değeri $1$ olmadığı hâlde değer $1$'dir. $x$'in sınıfı, $1$'in $\mathbb{C}$'deki bir küpköküdür.
3. Farklı, monik ve indirgenemez $g_i$'lerle $f = c \prod_i g_i^{m_i}$ yazın. $\operatorname{ord}_x(f) \ne 0$ olan kapalı noktalar, $\operatorname{ord} = m_i$ ve $[\kappa : \mathbb{R}] = \deg g_i$ olan $(g_i)$'lerdir. Toplam $\sum_i m_i\deg g_i = \deg f$'dir.
:::

::: solution exr:aff-z12-open-sets
$(2)$ noktası $f$ tek sayı olduğunda, $(3)$ noktası ise $3$, $f$'yi bölmediğinde $D(f)$'dedir.

| $U$ | $f$ elemanları | $U$ üzerindeki fonksiyonlar |
| --- | --- | --- |
| $\varnothing$ | $0, 6$ | $0$ |
| $\{ (3) \}$ | $2, 4, 8, 10$ | $\mathbb{Z}/3$ |
| $\{ (2) \}$ | $3, 9$ | $\mathbb{Z}/4$ |
| bütün uzay | $1, 5, 7, 11$ | $\mathbb{Z}/12$ |

Burada $(\mathbb{Z}/12)_4 = \mathbb{Z}/3$ ve $(\mathbb{Z}/12)_9 = \mathbb{Z}/4$'tür. İdempotentler, @prop:prsp-idempotents önermesinin söylediği gibi, her açık küme için bir tane olmak üzere $0, 4, 9, 1$'dir, çünkü her açık küme aynı zamanda kapalıdır.
:::

::: solution exr:aff-value-fraction
1. $(x - 2)$'deki değer $5/2$'dir. $(x^2 - 2)$'de, $\mathbb{Q}[x]/(x^2 - 2)$'de $x^2 = 2$ ve $1/x = x/2$'dir, dolayısıyla değer $3x/2$'dir ya da $x$'in sınıfı için $\sqrt{2}$ yazarsak $\frac{3}{2}\sqrt{2}$'dir.
2. Değer, $x^2 + 1 \in \mathfrak{p}$ olduğunda, dolayısıyla yalnızca kalan sınıfı cismi $\mathbb{Q}(i)$ olan $(x^2 + 1)$ noktasında $0$'dır. Değer, $s - 2 = (x - 1)^2/x$'in değeri $0$ olduğunda, dolayısıyla yalnızca $(x - 1)$'de $2$'dir. Jenerik noktada değer $s$'nin kendisidir; bu ne $0$ ne de $2$'dir.
:::

::: solution exr:aff-empty-basic
1. @thm:prsp-nilradical gereğince bir eleman, ancak ve ancak bütün noktalardaki değeri $0$ ise nilpotenttir. $f$ için bu, $D(f)$'nin boş olduğunu söyler. Şimdi $fs$'ye bakın. $D(f)$'nin dışındaki noktalarda değeri $f$'den dolayı $0$'dır. Bir $x \in D(f)$ noktasında $f(x) \ne 0$'dır, dolayısıyla $(fs)(x) = 0$ olması, ancak ve ancak $s(x) = 0$ ise doğrudur. Demek ki $fs$, ancak ve ancak $s$'nin $D(f)$ üzerindeki değeri $0$ ise nilpotenttir.
2. Fonksiyon $s/1 \in A_f$'dir ve bir $s/1$ kesri, ancak ve ancak $f$'nin bir kuvveti $s$'yi sıfırlıyorsa $0$'dır.
3. $(x^2, xy^3)$ idealinin dışındaki $x^iy^j$ tek terimlileri bir taban oluşturur. Demek ki $y^2x \ne 0$ ve $y^3x = 0$'dır ve en küçük $n$, $3$'tür. Bu yüzden $x$, $D(y)$ üzerinde $0$'dır. Uzay, koordinatı $y$ olan $V(x)$ doğrusudur. $D(y)$'nin dışındaki biricik nokta olan orijinde $x$'in filizi $0$ değildir: bir $s \notin (x, y)$ elemanının bir $c \ne 0$ sabit terimi vardır ve $sx = cx + \dots \ne 0$'dır. Demek ki $x$ tam olarak $D(y)$ üzerinde $0$'dır.
:::

::: solution exr:aff-product
1. $R = A \times B$, $e = (1, 0)$ ve $e' = (0, 1)$ olsun. O zaman $e + e' = 1$ ve $ee' = 0$'dır, dolayısıyla $\operatorname{Spec} R$, $D(e)$ ve $D(e')$ açık kümelerinin ayrık birleşimidir. $R \to A$ homomorfizmasında $e$'nin görüntüsü $1$'dir, dolayısıyla bu bir $R_e \to A$ verir. Örtendir. $(a, b)/e^n$, $0$'a giderse $a = 0$ ve $e(a, b) = 0$'dır, dolayısıyla kesir $0$'dır. Bu yüzden $R_e \cong A$'dır ve @prop:aff-basic-affine gereğince $D(e)$, $\operatorname{Spec} A$'ya izomorftur. Aynı yolla $D(e') \cong \operatorname{Spec} B$'dir. Sonlu çarpımlar için tümevarım kullanın. Boş çarpım, spektrumu boş olan sıfır halkasıdır.
2. $I$ sonsuz olmak üzere $R = \prod_{i \in I} A_i$ olsun ve $e_i$, $i$'deki bileşeni $1$, öteki bileşenleri $0$ olan eleman olsun. Birinci maddedeki gibi $D(e_i)$, $\operatorname{Spec} A_i$'dir. Sonlu sayıda bileşeni sıfırdan farklı olan elemanlar bir ideal oluşturur ve $1$ onda olmadığından bu $R$ değildir. Demek ki bir $\mathfrak{m}$ maksimal idealinin içindedir. Bütün $e_i$'ler $\mathfrak{m}$'dedir, dolayısıyla $\mathfrak{m}$ noktası $D(e_i)$ kümelerinin hiçbirinde değildir.
:::

::: solution exr:aff-injective
1. $f^\flat$ birebir ise global fonksiyonlar üzerindeki $\varphi$ dönüşümü de öyledir. Tersine, $\varphi$ birebir ve $a \in A$ olsun. $f^\flat$'ın $D(a)$ üzerindeki dönüşümü $A_a \to B_{\varphi(a)}$'dır. $c/a^n$, $0$'a giderse bir $m$ için $\varphi(a)^m\varphi(c) = 0$'dır. Demek ki $\varphi(a^mc) = 0$ ve $a^mc = 0$, dolayısıyla $c/a^n = 0$'dır. $s$, herhangi bir $U$ açık kümesi üzerinde, $f^\flat(s) = 0$ olan bir kesit olsun. O zaman $s$, her $D(a) \subseteq U$ üzerinde $0$'dır, dolayısıyla $s = 0$'dır.
2. $D(a)$'nın görüntüyle kesişmediğini varsayalım. O zaman $f^{-1}(D(a)) = D(\varphi(a))$ boştur ve $\varphi(a)$ nilpotenttir. $\varphi$ birebir olduğundan $a$ nilpotenttir ve $D(a)$ boştur. Demek ki görüntü yoğundur. Karşıtı yanlıştır. $k[\varepsilon] \to k$ bölüm dönüşümü bir homeomorfizma verir ve birebir değildir. ($A$ indirgenmiş ise karşıtı doğrudur: $a \in \ker\varphi$ için $D(a)$ kümesi görüntüyle kesişmez, dolayısıyla boştur ve $a = 0$'dır.)
:::

::: solution exr:aff-contact
1. $y = x^2$ ile halka $k[x]/(x^3 - x^2) = k[x]/(x^2(x - 1)) \cong k[x]/(x^2) \times k$'dir. Orijin $x = 0$ noktasıdır ve yerel halkası $k[x]/(x^2)$'dir. İdealleri $0 \subset (x) \subset (1)$'dir, dolayısıyla uzunluğu $2$'dir. Öteki nokta, yerel halkası $k$ olan $(1, 1)$'dir.
2. $y = F(x)$ ile halka $k[x]/(F - G)$'dir. $H(0) \ne 0$ ve $m \ge 1$ olmak üzere $F - G = x^mH$ yazın. O zaman $H$, $k[x]_{(x)}$'te tersinir olduğundan $x = 0$'daki yerel halka $k[x]_{(x)}/(x^mH) = k[x]/(x^m)$'dir. Uzunluğu, $F - G$'nin $0$'daki sıfırının mertebesi olan $m$'dir.
:::

::: solution exr:aff-reducible-curve
$4x - 2 = 2(2x - 1)$'dir. $1 = x \cdot 2 - (2x - 1)$ olduğundan $\mathbb{Z}[x]$'in $(2)$ ve $(2x - 1)$ ideallerinin toplamı $(1)$'dir. Demek ki kesişimleri çarpımlarıdır ve @thm:rcrt-crt gereğince
$$ B \cong \mathbb{Z}[x]/(2) \times \mathbb{Z}[x]/(2x - 1) \cong \mathbb{F}_2[x] \times \mathbb{Z}[1/2] . $$
@exr:aff-product gereğince spektrum iki parçanın ayrık birleşimidir. Birincisi $2$ üzerindeki bütün liftir: $(2)$ noktası ve $\bar g \in \mathbb{F}_2[x]$ indirgenemez olan $(2, g)$ noktaları. İkincisi $V(2x - 1)$ eğrisidir: $(2x - 1)$ noktası ve bütün $p > 2$ asalları için $(p, 2x - 1)$ noktaları. $e = 2x$ idempotenti $\mathbb{F}_2[x]$'te $0$, $\mathbb{Z}[1/2]$'de $1$'dir. Kontrol: $B$'de $e^2 - e = 2x(2x - 1) = x(4x - 2) = 0$'dır.
:::

::: solution exr:aff-infinite-cover
1. $1 = \sum_i c_if_i$ bağıntısının sonlu sayıda terimi vardır, dolayısıyla $j \in J$ olan $f_j$'ler birim ideali üretecek biçimde sonlu bir $J \subseteq I$ vardır. $m \in M$ bütün $M_{f_i}$'lerde $0$'a gidiyorsa, $J$ için teorem gereğince $m = 0$'dır. Şimdi $(m_i)_{i \in I}$ bütün $M_{f_if_{i'}}$'lerde $0$'a gitsin. $J$ için teorem, bütün $j \in J$ için $M_{f_j}$'de $m/1 = m_j$ olan bir $m \in M$ verir. $i \in I$ olsun. $n = m/1 - m_i$'nin $M_{f_i}$'de $0$ olduğunu göstermemiz gerekir. $j \in J$ için $n$'nin $M_{f_if_j}$'deki görüntüsü, $m_j$ ve $m_i$'nin görüntülerinin farkıdır ve bu $0$'dır. Demek ki $n$, bütün $j \in J$ için $(M_{f_i})_{f_j}$'de $0$'a gider. $M_{f_i}$ modülü ve $J$ ailesi için birebirlik gereğince $n = 0$ elde ederiz.
2. $M = k[x]/(x)$ için $M_x = 0$'dır, dolayısıyla $M \to M_x$ birebir değildir. $M = k[x]$ için ikinci dönüşüm $M_x \to M_{x^2}$, iki eşit dönüşümün farkıdır, dolayısıyla $0$'dır ve çekirdeği $k[x, x^{-1}]$'dir. Birinci dönüşümün görüntüsü $k[x]$'tir. Demek ki dizi ortada tam değildir.
:::

::: solution exr:aff-punctured-ring
1. $U$ üzerindeki bir fonksiyon, $A[x, y]_{xy}$'deki görüntüleri aynı olan $g \in A[x, y]_x$ ve $h \in A[x, y]_y$ ikilisidir. $A[x, y]_{xy}$ halkası, tabanı $i, j \in \mathbb{Z}$ olmak üzere $x^iy^j$ olan bir serbest $A$-modülüdür. $x$ ve $y$ elemanları $A[x, y]$'de sıfır bölen değildir, dolayısıyla $A[x, y]_x$ ve $A[x, y]_y$ halkaları alt halkalardır. Birincisi $j \ge 0$ olan tek terimlilerle, ikincisi $i \ge 0$ olanlarla gerilir. İkisinin de içinde olan bir elemanın, tabandaki koordinatları biricik olduğundan, yalnızca $i, j \ge 0$ olan tek terimlileri vardır. Demek ki $g = h \in A[x, y]$'dir. $A[x, y] \to A[x, y]_{xy}$ birebir olduğundan kısıtlama birebirdir.
2. Yalnızca $A = 0$ için. $U$ afin ise $U \to X$ içermesi, afin şemaların, global fonksiyonlar üzerinde bir izomorfizma olan bir morfizmasıdır. Demek ki bir izomorfizmadır (@cor:aff-duality) ve $V(x, y) = X \setminus U$ boştur. Ama $V(x, y)$, $A[x, y]/(x, y) = A$'nın spektrumuna homeomorftur. Demek ki $A = 0$'dır. $A = 0$ için $U$ kümesi boştur ve afindir.
:::

::: solution exr:aff-quasi-compact
1. $U$ kümesi temel açık kümelerin bir birleşimidir. $U$ kuazi kompakt ise bunların sonlu tanesi yeter. Tersine, her $D(f)$ kuazi kompakttır (@exr:prsp-basic-open) ve kuazi kompakt kümelerin sonlu bir birleşimi kuazi kompakttır. $D(f_1) \cup \dots \cup D(f_n)$'nin tümleyeni $V(f_1, \dots, f_n)$'dir ve bu, son denkliği verir.
2. $e_n$, yalnızca $n$ yerindeki bileşeni $1$ olan dizi olsun. $I$ ideali bütün $e_n$'lerle üretilir, dolayısıyla $U = \bigcup_n D(e_n)$'dir. @exr:aff-product alıştırmasındaki gibi $D(e_n) = \operatorname{Spec}\mathbb{F}_2$ tek bir noktadır ve $n \ne m$ için $D(e_n) \cap D(e_m) = D(0) = \varnothing$'dir. Demek ki $U$, her noktası açık olan sonsuz bir kümedir. Noktalarıyla örtüsünün sonlu bir alt örtüsü yoktur.
3. Demet koşulu gereğince $U$ üzerindeki bir fonksiyon, ayrık $D(e_n)$ kümeleri üzerindeki fonksiyonların bir ailesidir, yani $a_n \in A_{e_n} = \mathbb{F}_2$ elemanlarının bir ailesidir. Demek ki $\Gamma(U, \mathcal{O}) = \prod_n \mathbb{F}_2 = A$'dır ve $a \in A$'nın $D(e_n)$'ye kısıtlaması $a_n$'dir.
:::

::: solution exr:aff-ultrafilters
1. $A$'nın her elemanı yalnız bir $P$ için $1_P$'dir. $P \triangle Q$, $P$ ve $Q$'nun yalnız birinde olan elemanların kümesi olmak üzere, $1_P1_Q = 1_{P \cap Q}$ ve $1_P + 1_Q = 1_{P \triangle Q}$'dur.

   $\mathfrak{p}$ bir asal ve $F = \{ P : 1_P \notin \mathfrak{p} \}$ olsun. $P, Q \in F$ ise $1_P1_Q \notin \mathfrak{p}$'dir, dolayısıyla $P \cap Q \in F$'dir. $P \in F$ ve $P \subseteq Q$ ise $1_P = 1_P1_Q \notin \mathfrak{p}$'dir, dolayısıyla $1_Q \notin \mathfrak{p}$ ve $Q \in F$'dir. $P' = \mathbb{N} \setminus P$ için $1_P1_{P'} = 0 \in \mathfrak{p}$ ve $1_P + 1_{P'} = 1 \notin \mathfrak{p}$'dir. Demek ki iki elemandan yalnız biri $\mathfrak{p}$'dedir. Bu yüzden $F$ bir ultrafiltredir.

   Tersine, $F$ bir ultrafiltre ve $\mathfrak{p} = \{ 1_P : P \notin F \}$ olsun. $\mathbb{N}$ ve $\varnothing$'den biri $F$'dedir, dolayısıyla ikinci özellik gereğince $\mathbb{N} \in F$ ve $\varnothing \notin F$'dir. Demek ki $0 \in \mathfrak{p}$ ve $1 \notin \mathfrak{p}$'dir. $P, Q \notin F$ ise tümleyenleri $F$'dedir, dolayısıyla $P \cup Q$'nun tümleyeni $F$'dedir ve $P \cup Q \notin F$'dir. O zaman daha küçük olan $P \triangle Q$ kümesi $F$'de değildir. $P \notin F$ ise bütün $Q$'lar için $P \cap Q \notin F$'dir. Demek ki $\mathfrak{p}$ bir idealdir. $P, Q \in F$ ise $P \cap Q \in F$'dir, dolayısıyla $\mathfrak{p}$ asaldır. İki kuruluş birbirinin tersidir.
2. $D(1_P)$'deki ultrafiltreler $P$'yi içerenlerdir. $n \in \mathbb{N}$ için $n$'deki $A \to \mathbb{F}_2$ değer dönüşümünün çekirdeği asaldır ve $n$'yi içeren bütün kümelerin ultrafiltresine aittir. $\{ n \} \in F$ olan bir $F$ ultrafiltresi budur: $n \notin P$ olan $P$ için $P$'nin tümleyeni $\{ n \}$'yi içerir, dolayısıyla $F$'dedir. $P$ sonlu olmak üzere $1_P$ fonksiyonları, $1$'i içermeyen bir ideal oluşturur. Bunu içeren bir maksimal ideal, hiçbir sonlu kümeyi içermeyen bir ultrafiltre verir ve bu, hiçbir $n$'ye ait değildir.
:::

::: solution exr:aff-unit-counit
1. $u_X$ birimi, $\Gamma(X, \mathcal{O}_X)$'in birim dönüşümüne aittir. @eq:aff-point-map gereğince $x$'i, $s(x) = 0$ olan bütün $s$ global fonksiyonlarının asal idealine gönderir. Kobirim, karşıt kategoride $\Gamma(\operatorname{Spec} A, \mathcal{O})$'dan $A$'ya bir morfizmadır, yani bir $A \to \Gamma(\operatorname{Spec} A, \mathcal{O})$ homomorfizmasıdır. $\operatorname{Spec} A$'nın birim dönüşümüne aittir, dolayısıyla @thm:aff-structure-sheaf içindeki özdeşleştirmedir ve bir izomorfizmadır.

   Birinci özdeşlik için, kobirimin $u_X^\flat$ ile bileşkesi olan $\Gamma(X) \to \Gamma(\operatorname{Spec}\Gamma(X)) \to \Gamma(X)$, $u_X$'in tanımı gereğince birim dönüşümdür. İkincisi için, $u_{\operatorname{Spec} A} : \operatorname{Spec} A \to \operatorname{Spec}\Gamma(\operatorname{Spec} A)$'nın, $A \to \Gamma(\operatorname{Spec} A)$ kobiriminin spektrum morfizmasıyla bileşkesi bir $\operatorname{Spec} A \to \operatorname{Spec} A$ morfizmasıdır. Global fonksiyonlar üzerinde $A$'nın birim dönüşümüdür. @cor:aff-duality gereğince birim dönüşümdür.
2. Burada $\Gamma(X, \mathcal{O}_X)$, bütün $\mathbb{N} \to \mathbb{F}_2$ fonksiyonlarının $A$ halkasıdır ve $u_X$, $n$'yi $n$'deki değer dönüşümünün çekirdeğine gönderir. @exr:aff-ultrafilters gereğince bu, $\{ n \}$'nin ultrafiltrede olduğu biricik noktadır, dolayısıyla $D(1_{\{ n \}})$ açık kümesidir. Bu yüzden $u_X$, $X$'in her alt kümesini bir açık kümeye gönderir ve açık bir dönüşümdür. Birebirdir ve örten değildir. @exr:aff-quasi-compact alıştırmasının $U$ açık kümesinin üzerine bir izomorfizmadır.
:::

::: solution exr:aff-hausdorff
1. Bir Hausdorff uzayında her nokta kapalıdır ve $\operatorname{Spec} A$'nın kapalı noktaları maksimal ideallerdir. Demek ki her asal maksimaldir. Tersine, her asal maksimal olsun. $\mathfrak{n}$ nilradikali bütün asalların içindedir, dolayısıyla $\operatorname{Spec} A/\mathfrak{n} \to \operatorname{Spec} A$ bir homeomorfizmadır (@prop:prsp-functorial) ve $A$'nın indirgenmiş olduğunu varsayabiliriz. $\mathfrak{p} \ne \mathfrak{q}$ asallar olsun. $\mathfrak{p}$ maksimal olduğundan $\mathfrak{q}$'nun içinde değildir ve $f \notin \mathfrak{q}$ olan bir $f \in \mathfrak{p}$ vardır. @exr:prsp-reduced-dim-zero gereğince $D(f)$ açık kümesi aynı zamanda kapalıdır. Demek ki $D(f)$ ve tümleyeni, $\mathfrak{q}$ ve $\mathfrak{p}$'yi içeren ayrık açık kümelerdir.
2. $\mathfrak{p}$ bir asal olsun. $A_{\mathfrak{p}}$'nin asalları $A$'nın $\mathfrak{p}$'nin içindeki asallarıdır, dolayısıyla $\mathfrak{p}A_{\mathfrak{p}}$ biricik asaldır. @thm:prsp-nilradical gereğince bütün elemanları nilpotenttir. Ama indirgenmiş bir halkanın bir yerelleştirmesi indirgenmiştir: $(a/s)^n = 0$ ise bir $t \notin \mathfrak{p}$ için $ta^n = 0$'dır, dolayısıyla $(ta)^n = 0$, $ta = 0$ ve $a/s = 0$'dır. Demek ki $\mathfrak{p}A_{\mathfrak{p}} = 0$'dır ve $A_{\mathfrak{p}}$ bir cisimdir.

   $A$ halkası cisimlerin bir çarpımı olmak zorunda değildir. $\mathbb{F}_2$'deki, bir yerden sonra sabit olan dizilerin $A$ halkasını alın. İndirgenmiştir. Her eleman $a^2 = a$'yı sağlar, dolayısıyla her $A/\mathfrak{p}$ bölüm halkası, bütün $a$'lar için $a(a - 1) = 0$ olan bir tamlık bölgesidir. Bu $\mathbb{F}_2$'dir ve bütün asallar maksimaldir. $A$ cisimlerin bir çarpımı olsaydı bu çarpım sonsuz olurdu, çünkü cisimlerin sonlu bir çarpımının sonlu sayıda, $A$'nın ise sonsuz sayıda idempotenti vardır. Cisimlerin sonsuz bir çarpımı sayılamazdır, ama $A$ sayılabilirdir.
:::

::: solution exr:aff-finite-space
Nokta sayısı üzerinde tümevarımla, $\operatorname{Spec} A \cong X$ olan bir $A$ $\mathbb{Q}$-cebirinin var olduğunu gösteririz. $X = \varnothing$ için $A = 0$ alın.

*$w$ noktası.* $X$ boş olmasın. $x, y \in X$ için $y$, $x$'in kapanışında ise $x \le y$ yazın. $X$ bir $T_0$ uzayı olduğundan bu bir kısmi sıralamadır. $w$ bir minimal eleman olsun. Başka hiçbir noktanın kapanışında $w$ yoktur. Demek ki $X' = X \setminus \{ w \}$, noktalarının kapanışlarının birleşimidir; bunlar sonlu sayıda kapalı kümedir. Bu yüzden $X'$ kapalı ve $\{ w \}$ açıktır. Tümevarım gereğince bir $C$ $\mathbb{Q}$-cebiri ve bir $X' \cong \operatorname{Spec} C$ homeomorfizması vardır. $F$, $w$'nin kapanışından $w$ noktası çıkarılarak elde edilen küme olsun. Bu, $X'$'nün kapalı bir alt kümesidir, dolayısıyla $C$'nin $J = \bigcap_{\mathfrak{p} \in F}\mathfrak{p}$ ideali için $F = V(J)$'dir. $\mathfrak{p}_1, \dots, \mathfrak{p}_r$, $F$'nin minimal elemanları olsun. O zaman $J = \mathfrak{p}_1 \cap \dots \cap \mathfrak{p}_r$'dir ve $C/J$, $\kappa(\mathfrak{p}_i)$ cisimlerinin çarpımının bir alt halkasıdır.

*Sonlu sayıda maksimal ideali olan bir tamlık bölgesi.* Her $\kappa(\mathfrak{p}_i)$'nin bir kopyasını içeren bir $E$ cismi vardır. Bunun için $\kappa(\mathfrak{p}_i)$'lerin $\mathbb{Q}$ üzerindeki, $0$ olmayan tensör çarpımını alın ve bir maksimal ideale göre bölüm halkasına geçin. Demek ki çekirdeği $J$ olan bir $\delta : C \to E^r$ homomorfizması vardır. $a_1, \dots, a_r \in \mathbb{Q}$ farklı sayılar olsun ve $B \subseteq E(t)$, $g, h \in E[t]$, $h \ne 0$ ve bütün $i$'ler için $h(a_i) \ne 0$ olan bütün $g/h$ kesirlerinin halkası olsun. $\operatorname{ev} : B \to E^r$, $b \mapsto (b(a_1), \dots, b(a_r))$ değer dönüşümü, interpolasyon gereğince örtendir. $I$ onun çekirdeği olsun. $B$ halkası, $E[t]$ esas ideal bölgesinin bir yerelleştirmesidir. Demek ki asalları $(0)$ ve $(t - a_i)$'lerdir. $r = 0$ için bu, $B = E(t)$ ve $I = B$ demektir.

*Halka.* Şu olsun:
$$ A = \{ (c, b) \in C \times B : \delta(c) = \operatorname{ev}(b) \} . $$
Bu bir $\mathbb{Q}$-cebiridir. $\operatorname{ev}$ örten olduğundan $A \to C$ izdüşümü örtendir ve çekirdeği $I_1 = 0 \times I$'dır. $A \to B$ izdüşümünün çekirdeği $J_1 = J \times 0$, görüntüsü ise $I$'yı içeren bir tamlık bölgesi olan $D = \{ b \in B : \operatorname{ev}(b) \in \delta(C) \}$'dir. $I_1J_1 = 0$ olduğundan $A$'nın her asalı $I_1$'i ya da $J_1$'i içerir. Demek ki $\operatorname{Spec} A$ iki kapalı alt kümenin birleşimidir:
$$ \operatorname{Spec} A = V(I_1) \cup V(J_1) , \qquad V(I_1) \cong \operatorname{Spec} C \cong X' , \qquad V(J_1) \cong \operatorname{Spec} D . $$

*$D$'nin asalları.* $I$'yı içeren asallar, $D/I \cong \delta(C) \cong C/J$'nin asallarıdır. $F$ kümesini oluştururlar. $\mathfrak{q}$, $D$'nin $I$'yı içermeyen bir asalı ve $f \in I \setminus \mathfrak{q}$ olsun. O zaman $b/f^n = bf/f^{n + 1}$ ve $bf \in I \subseteq D$ olduğundan $D_f = B_f$'dir. $f \ne 0$ bütün $(t - a_i)$ ideallerinde olduğundan $B_f$'nin biricik asalı $(0)$'dır. Demek ki $\mathfrak{q} = (0)$'dır. Tersine, $I \ne 0$ olduğundan $(0)$, $I$'yı içermez: $r \ge 1$ için $t - a_i$'lerin çarpımı $I$'dadır ve $r = 0$ için $I = B \ne 0$'dır. Demek ki $\operatorname{Spec} D = F \cup \{ (0) \}$'dır ve $(0)$'ın kapanışı $\operatorname{Spec} D$'nin tamamıdır.

*Uzay.* $V(I_1) \cap V(J_1) = V(I_1 + J_1)$ kesişimi $A/(I_1 + J_1) \cong C/J$ halkasına aittir. Demek ki $\operatorname{Spec} C$'de ve $\operatorname{Spec} D$'de $F$ kümesidir. $w$'yi $\operatorname{Spec} D$'nin $(0)$ noktasına, $X'$'yü $V(I_1)$'e gönderin. Bu bir $X \to \operatorname{Spec} A$ birebir eşlemesidir. $\operatorname{Spec} A$'nın bir alt kümesi, ancak ve ancak $V(I_1)$ ve $V(J_1)$ ile kesişimleri kapalı ise kapalıdır. $X$'in bir alt kümesi, ancak ve ancak $X'$ ile ve $w$'nin $F \cup \{ w \}$ kapanışıyla kesişimleri kapalı ise kapalıdır. $X'$ ve $V(I_1)$ üzerinde kapalı kümeler, $C$'nin seçimi gereğince birbirine karşılık gelir. $F \cup \{ w \}$ üzerinde kapalı kümeler, kümenin tamamı ve $F$'nin kapalı alt kümeleridir ve aynısı $\operatorname{Spec} D$ için de doğrudur. Demek ki birebir eşleme bir homeomorfizmadır.
:::

::: solution exr:aff-five-fractions
Çağrılar `TestGlueFiveIntegers`, `TestGlueFivePolynomials` ve `TestGlueFivePoints` testlerindedir.

1. Sonuç, $N = 0$ ile $b = 17$'dir. Elle kontrol edebileceğiniz bir bağıntı $1155 - 770 - 2 \cdot 462 + 330 + 210 = 1$'dir. $19\,635 - 13\,090 - 2 \cdot 7854 + 5610 + 3570 = 17$ verir. Hiçbir kesir dışarıda bırakılamaz. Paydalar $p = 2, 3, 5, 7, 11$ için $2310/p$'dir ve bunların dördünün ortak bir asal çarpanı vardır. Demek ki kümelerin dördü $\operatorname{Spec}\mathbb{Z}$'yi örtmez ve program bunu bildirir.
2. İki sonuç da $g = 5x^3 + x^2 + 3$'tür ve $N = 0$'dır. Doğru üzerinde $gf_i/f_i$ kesirlerinin hepsi $g$'ye eşittir. $0, \dots, 4$ olmak üzere beş noktası olan kapalı alt şema üzerinde $D(f_i)$ açık kümesi yalnız $x = i$ noktasıdır ve $v_if_i/f_i$ kesri orada $v_i$ sabitidir. $v_i$ sayıları $g(0) = 3$, $g(1) = 9 = 2$, $g(2) = 47 = 5$, $g(3) = 147 = 0$ ve $g(4) = 339 = 3$ değerleridir. Derecesi en çok $4$ olan yalnız bir polinomun bu beş değeri vardır. Demek ki yapıştırma interpolasyondur ve $c_i = 1/f_i(i)$ sabitleriyle $\sum_i c_if_iv_i$ toplamı Lagrange'ın formülüdür.
3. Sonuç, $N = 0$ ile $b = 22\,313$'tür. $D(f_i)$ kümesi, $q_i$'yi bölen asalın noktasıdır ve halkası $\mathbb{Z}/q_i$'dir. Demek ki $b$; $b \equiv 1 \pmod 8$, $b \equiv 2 \pmod 9$, $b \equiv 3 \pmod 5$, $b \equiv 4 \pmod 7$ ve $b \equiv 5 \pmod{11}$'i çözer ve $0$'dan $27\,719$'a uzanan sayılar arasında biricik çözümdür.
:::

::: solution exr:aff-lean
Bir $x$ noktası, $fg \notin \mathfrak{p}_x$ olduğunda $D(fg)$'dedir. $f \in \mathfrak{p}_x$ ya da $g \in \mathfrak{p}_x$ ise, $\mathfrak{p}_x$ bir ideal olduğundan $fg \in \mathfrak{p}_x$'tir. $fg \in \mathfrak{p}_x$ ise, asal olduğundan $f \in \mathfrak{p}_x$ ya da $g \in \mathfrak{p}_x$'tir.

```lean
import Mathlib.RingTheory.Spectrum.Prime.Topology

open PrimeSpectrum in
example (R : Type*) [CommRing R] (f g : R) :
    basicOpen (f * g) = basicOpen f ⊓ basicOpen g := by
  ext x
  constructor
  · intro h
    exact ⟨fun hf => h (x.asIdeal.mul_mem_right g hf),
      fun hg => h (x.asIdeal.mul_mem_left f hg)⟩
  · rintro ⟨hf, hg⟩ h
    exact (x.isPrime.mem_or_mem h).elim hf hg
```
:::
