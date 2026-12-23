---
title: "Çözümler"
source: content/G13-schemes/07-proj/solutions.md
source_hash: "3166b081"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:prj-opening
1. $(6 : 4 : 3)$ ve $(2 : -3)$.
2. İndirgemeler, ancak ve ancak $\mathbb{F}_p$'de $15 \cdot 1 = 0$ ise eşittir, yani $p = 3$ ve $p = 5$ için.
3. Birincisi $x_1 \ne 0$ üzerinde bir fonksiyondur. İkincinin dereceleri farklıdır ve boş olmayan hiçbir açık küme üzerinde fonksiyon değildir. Üçüncüsü $x_0x_1 \ne 0$ üzerinde bir fonksiyondur.
4. $4(1 + 1 + 2 + 2 + 4) = 40$.
:::

::: answer chk:prj-proj
1. $S_{(x)} = k[y/x^2]$ ve $S_{(y)} = k[x^2/y]$'dir. İkincisi $k[x/y]$ değildir, çünkü $x/y$'nin derecesi $-1$'dir.
2. $S_x$'te $xy = 0$'dır, dolayısıyla $y = 0$'dır. Bu yüzden $S_{(x)} = \mathbb{Z}$ ve aynı biçimde $S_{(y)} = \mathbb{Z}$'dir. Kesişim $D_+(xy) = \emptyset$'tir. Demek ki şema, $\operatorname{Spec}\mathbb{Z}$'nin iki ayrık kopyasıdır.
3. $a^d/f^n$ kesrinin derecesi her $a \in S_n$ için $0$'dır. $d = 0$ için $1/f^n$'dir ve $a$ hakkında hiçbir şey söylemez. Ayrıca $d \ge 1$ ile her $\mathfrak{p} \in D_+(f)$, $f \in S_+$ olduğundan, $\operatorname{Proj}$'un bir noktasıdır.
4. İkisi de $\operatorname{Spec} A$'dır. $\operatorname{Proj} S_\bullet = D_+(x)$'tir ve halkası $S_{(x)} = A$'dır. $T_\bullet$'nin $T_+$ ideali $(x^2, x^3)$'tür ve $D_+(x^2) = D_+(x^3)$'tür. Demek ki $\operatorname{Proj} T_\bullet = D_+(x^2)$'dir ve halkası $A$'dır. $T_\bullet \to S_\bullet$ kapsaması izomorfizmayı verir.
:::

::: answer chk:prj-examples
1. İdeal doygundur. $z^Na \in (x^2, xy)$ ise $a \in (x^2, xy)$'dir, çünkü $z$ üreteçlerde geçmez. Demek ki burada bu ideal ve $(x)$, $\mathbb{P}^2$'nin farklı alt şemalarını tanımlar. $(0 : 0 : 1)$ noktasında birincisinin nilpotent bir fonksiyonu vardır. @ex:prj-two-ideals örneğinde $z$ değişkeni yoktur ve fark orijinde, $\operatorname{Proj}$'un dışındadır.
2. Bir $N$ için $S_+^N \subseteq I$ olan $I$ idealleri: boş alt şema $S_\bullet$ idealiyle tanımlanır ve $I^{\mathrm{sat}} = S_\bullet$, $1 \in I^{\mathrm{sat}}$ demektir.
3. $(\ell_1\ell_2)$ ideali. Doygundur, çünkü $x^Na$ ve $y^Na$'nın ikisi de $\ell_1\ell_2$ ile yalnızca $a$ bölünüyorsa bölünebilir. Her $D_+(\ell)$ parçası üzerinde iki noktanın ya da bunlardan birinin idealini verir.
4. $\mathbb{P}^n_A$'dır. Ortaya çıkan dereceler $d$'nin katlarıdır ve $S_\bullet^{(d)}$, bütün değişkenleri $1$ derecesinde olan polinom halkasıdır. @prop:prj-veronese önermesini kullanın.
:::

::: answer chk:prj-functorial
1. $U = \mathbb{P}^1_k$ ile $(s : t) \mapsto (s^2 : st : t^2)$'dir, çünkü $(s, t)$ dışında hiçbir homojen asal $s^2$ ve $t^2$'yi içermez. Görüntü $V_+(x_0x_2 - x_1^2)$'dir, çünkü çekirdek bu formla üretilir.
2. $2$ üzerinde form $(x + y)^2$, $5$ üzerinde ise $x^2$'dir. İki lif de, halkası $\mathbb{F}_p[u]/(u^2)$ olan, nilpotent fonksiyonlu tek bir noktadır. $3$ üzerinde form, indirgenemez olan $x^2 + y^2$'dir ve lif, kalan sınıfı cismi $\mathbb{F}_9$ olan tek bir noktadır. $11$ üzerinde $5 = 4^2$'dir ve lif $(4 : 1)$ ve $(-4 : 1)$ noktalarının ikisidir.
3. $S_0 = \mathbb{Z}$'dir. $2$ üzerinde dereceli halka $\mathbb{F}_2[x, y]$, lif ise $\mathbb{P}^1_{\mathbb{F}_2}$'dir. Öteki bütün asallar üzerinde ve $(0)$ üzerinde $2$ sayısı tersinirdir, dolayısıyla $x = y = 0$'dır ve lif boştur.
4. $(0 : 0 : 1)$'den geçen her doğru üzerinde izdüşüm sabittir ve farklı doğruların değerleri farklıdır. Bir $\mathbb{P}^1_k$ doğrusu üzerinde bir genişlemenin merkezdeki değeri doğrunun geri kalanındakiyle aynıdır, çünkü $\mathbb{P}^1_k$ ayrılmıştır. Demek ki merkezin iki farklı değere ihtiyacı olurdu.
:::

::: answer chk:prj-proper
1. $\mathbb{Z}_{(2)}$ üzerinde, değeri en küçük, yani $1$ olan $6$'ya bölün: $(2/3 : 1 : 5/3)$. $\mathbb{Z}_{(3)}$ üzerinde en küçük değer $0$'dır ve $(4 : 6 : 10)$'un kendisi bir kaldırmadır. $(2 : 3 : 5)$ vektörü ikisi üzerinde de unimodülerdir.
2. Matris, elemanları $t$ ve $1$ olan köşegen matristir, dolayısıyla $J_1 = (t)$'dir. $x \cdot t$ ve $y \cdot t$, $I$'dadır. $y$ modülünde $I$ ideali $k[t][x]$'te $(tx)$ olur, dolayısıyla $(t)$'nin dışındaki hiçbir $c \in k[t]$ için $cx^m \in I$ değildir. Demek ki kesişim $(t)$'dir ve görüntü $t = 0$ noktasıdır.
3. $S_m$'nin bir bölüm modülüdür ve $S_m$ sonlu sayıda tek terimliyle üretilir.
4. $b^2 - 4ac = 0$ olan noktalar için. $2$'den farklı karakteristikte bir ortak sıfır, formun çift katlı bir sıfırıdır ya da form $0$'dır. Karakteristik $2$'de son iki form $by$ ve $bx$'tir. $b \ne 0$ ise ortak sıfırları yoktur. $b = 0$ ise $ax^2 + cy^2$'nin bir cisim genişlemesi üzerinde bir sıfırı vardır, dolayısıyla lif boş değildir. Burada $b^2 - 4ac = b^2$'dir, dolayısıyla cevap aynıdır.
:::

::: answer chk:prj-projective
1. Projektif morfizmalar @thm:prj-projective-proper gereğince hastır ve $S \ne \emptyset$ için $\mathbb{A}^1_S \to S$ has değildir (@prop:vlc-finite-proper).
2. Üç: bir $2 \times 3$ matrisin $2 \times 2$ minörleri.
3. Evet. $Z \to X \to \mathbb{P}^n_S$ bileşkesi bir kapalı daldırmadır.
4. Hayır. $S_0 = k[x]$ üzerinde projektif olan ve $k$ üzerinde has olmayan $\operatorname{Spec} k[x] = \mathbb{A}^1_k$'dir. @cor:prj-projective-affine sonucunda $A \to S_0$ homomorfizması örten olmalıdır.
:::

::: answer chk:prj-blow-up
1. $f = x^2$ için parça $k[x, y, y^2/x^2] = k[x, y, w]/(wx^2 - y^2)$'dir. $E$'nin ideali $(x^2)$'dir ve geriye $k[x, y, w]/(x^2, y^2)$ kalır. Öteki parça, $x$ ve $y$ değiş tokuş edilerek, aynıdır. $wx^2 - y^2$'nin $2wx$, $-2y$, $x^2$ türevlerinin hepsi $x = y = 0$ doğrusu üzerinde $0$'dır. Demek ki her parça bir doğru boyunca tekildir.
2. Birincisi boştur, çünkü ideal $0$'dır ve $A[It] = A$'dır. İkincisi $X$'tir, çünkü ideal $A$'dır ve $\operatorname{Proj} A[t] = \operatorname{Spec} A$'dır.
3. $y = xt$ ile denklem $x^2(t^2 - x) = 0$, öz dönüşük ise $x = t^2$ parabolüdür. $x = sy$ ile denklem $y^2(1 - s^3y) = 0$, öz dönüşük ise $s^3y = 1$'dir. Bu parçada $E$ ile kesişmez.
4. Patlatmadan önce $x = 5$, $x = 10$ ve $x = 30$ noktadan geçer, $x = 6$ geçmez. Ondan sonra $5$ modülünde $c/5$ değerleri $1$, $2$ ve $1$'dir. Demek ki $x = 5$ ve $x = 30$, $25$ modülünde $30 \equiv 5$ olduğundan, hâlâ kesişir, $x = 10$ ise onlardan ayrılır.
:::

::: answer chk:prj-chow
1. $\mathbb{P}^1_k$'nin açık bir parçası olarak kuazi projektiftir. Has olmayan $\mathbb{A}^1_k$'dir, dolayısıyla projektif değildir.
2. $U = X$. $U \to X$ morfizması hastır, çünkü $k$ üzerinde $U$ has ve $X$ ayrılmıştır. Demek ki $U$ kapalıdır, açıktır ve boş değildir.
3. $U = X$ ile, $X' = X$ ve $\pi = \mathrm{id}$.
4. İkincisi. O zaman $p_2$'de $L_1$ de $M_2$'ye ve $L_2$ ailesinin bir doğrusuna ayrılır, dolayısıyla $\deg L_1 = \deg M_2 + \deg L_2$'dir. Çelişki yoktur. Bu şemanın projektif olduğu bol doğru demetleriyle (Bölüm 9) gösterilebilir.
:::

::: answer chk:prj-computing
1. $d = 5$, $z = (0, -6, 20)$ verir. En büyük ortak bölen $2$'dir ve sıfırdan farklı ilk bileşen negatiftir, dolayısıyla $g = -2$'dir. Sonuç $(0 : 3 : -10)$'dur.
2. $x^2 \in I$ olduğundan $(I : x^\infty) = k[x, y]$'dir. $yx \in I$ ve $I \subseteq (x)$ olduğundan $(I : y^\infty) = (x)$'tir. Kesişim $(x)$'tir.
3. $\{1\}$ tabanını verir. $x^3$ ve $y^5$'i içeren her homojen asal $S_+$'yı içerir, dolayısıyla alt şema boştur.
4. Hiçbiri için. $I$ ve $S_+I$ ideallerinin doygunlaştırması her $I$ için aynıdır, çünkü $S_+^Na \subseteq I$ olması $S_+^{N + 1}a \subseteq S_+I$ olmasını gerektirir.
:::

## Alıştırmalar

::: solution exr:prj-clear
$12$ ile çarpar ve en büyük ortak böleni $1$ olan $(9 : 10 : 12)$'yi elde ederiz. Bir koordinat $2$, $3$ ve $5$ modülünde $0$ olur. İndirgemeler $2$ modülünde $(1 : 0 : 0)$, $3$ modülünde $(0 : 1 : 0)$ ve $5$ modülünde $(4 : 0 : 2) = (2 : 0 : 1)$'dir.
:::

::: solution exr:prj-point
$S_+ = (x)$ ideali $x$ ile üretilir, dolayısıyla $\operatorname{Proj} S_\bullet = D_+(x)$'tir. $k[x]$ için $k[x, x^{-1}]$'deki derecesi $0$ olan elemanlar sabitlerdir. Demek ki $\operatorname{Proj} k[x] = \operatorname{Spec} k$'dir, yani tek bir noktadır. $k[x]/(x^2)$'de $x$ elemanı nilpotenttir, dolayısıyla $D_+(x) = \emptyset$ ve $\operatorname{Proj} k[x]/(x^2) = \emptyset$'tir.
:::

::: solution exr:prj-conic-pieces
$D_+(x)$ üzerinde $a = y/x$ olsun. O zaman $z/x = a^2$'dir ve halka $A[a]$'dır. $D_+(z)$ üzerinde $b = y/z$ olsun. $x/z = b^2$ ile, halka $A[b]$'dir. $D_+(y)$ üzerinde $(x/y)(z/y) = 1$'dir, dolayısıyla $c = x/y$ ile halka $A[c, c^{-1}]$'dir.

$x$ ve $z$'yi içeren bir homojen asal $y^2$'yi içerir, dolayısıyla $D_+(x)$ ve $D_+(z)$, $C$'yi örter. $c = 1/a = b$'dir. Demek ki $D_+(y)$, birinci doğrunun $a \ne 0$, ikincinin ise $b \ne 0$ parçasıdır ve $b = 1/a$ ile yapıştırılır. Bu, $\mathbb{P}^1_A$'dır.
:::

::: solution exr:prj-irrelevant
Burada $S_+ = (x, y)$'dir ve $\operatorname{Proj}$'un noktaları $S_+$'yı içermeyen homojen asallardır. $(x, y)$'yi içeren bir $\mathfrak{p}$ homojen asalı ona eşittir, çünkü $(x, y)$ bir maksimal idealdir. Homojen ve asaldır, çünkü bölüm halkası $k$'dir.

$A[x, y]$ için $S_+$'yı içeren bir $\mathfrak{p}$ homojen ideali, $\mathfrak{a} = \mathfrak{p} \cap A$ idealiyle $\mathfrak{a} \oplus S_+$'dır. Bölüm halkası $A/\mathfrak{a}$'dır. Demek ki dışarıda bırakılan idealler, $\mathfrak{a}$, $A$'nın bir asalı olmak üzere, $\mathfrak{a} \oplus S_+$'lardır. Bunlar $\mathbb{A}^2_A$'da $V(S_+) \cong \operatorname{Spec} A$ kapalı kümesini, yani $\operatorname{Spec} A$'nın her noktası üzerindeki orijini oluşturur.
:::

::: solution exr:prj-intersection
1. Bir $\mathfrak{p}$ asalı için, ancak ve ancak $f \notin \mathfrak{p}$ ve $g \notin \mathfrak{p}$ ise $fg \notin \mathfrak{p}$'dir.
2. $\mathfrak{p}$, $f$ ve $g$'yi içeriyorsa $f + g$'yi içerir. Bu, tümleyenler için iddiadır. $k[x, y]$'de $f = x$ ve $g = y$ ile birleşim $\mathbb{P}^1_k$'nin tamamıdır, $D_+(x + y)$ ise $(1 : -1)$ noktasını dışarıda bırakır.
:::

::: solution exr:prj-empty
$S_+$'nın bütün elemanları nilpotent ise her asal $S_+$'yı içerir ve $\operatorname{Proj} S_\bullet$ boştur. Tersine boş olsun ve $g \in S_+$ homojen olsun. O zaman $V_+(0) = \emptyset \subseteq V_+(g)$'dir ve $I = 0$ ile @lem:prj-radical $g^N = 0$ verir. $S_+$'nın genel bir elemanı, $S_+$'nın homojen elemanlarının sonlu bir toplamıdır. Bunlar nilpotenttir, toplam da öyle.

Örnek için, bütün $x_i$'lerin derecesi $1$ olmak üzere, $S_\bullet = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ alın. Her $x_i$ nilpotenttir, dolayısıyla $S_+$'nın her elemanı da öyledir. Ama bütün $N$'ler için $x_1x_2 \cdots x_N \ne 0$'dır, dolayısıyla $S_+^N \ne 0$'dır.
:::

::: solution exr:prj-p112
$u, v, w$'nin dereceleri $1, 1, 2$ olsun. $D_+(u) = \operatorname{Spec} k[v/u, w/u^2]$ ve $D_+(v)$ parçaları düzlemdir. Bir düzlemin her kapalı noktasında $\mathfrak{m}/\mathfrak{m}^2$'nin boyutu $2$'dir. Bu parçaların dışındaki biricik nokta $q = (0 : 0 : 1)$'dir.

Bu nokta $D_+(w)$'dedir ve $D_+(w)$'nin halkası, $a = u^2/w$, $b = uv/w$ ve $c = v^2/w$ ile $B = k[a, b, c]/(ac - b^2)$'dir (@prop:prj-weighted önermesinin ispatı). $q$'da $a = b = c = 0$'dır, dolayısıyla $\mathfrak{m}_q = (a, b, c)$'dir. $ac - b^2$ bağıntısının derecesi $0$ ve $1$ olan terimleri yoktur, dolayısıyla $\mathfrak{m}_q/\mathfrak{m}_q^2$'nin tabanı $a, b, c$ ve boyutu $3$'tür. Karakteristik kullanılmadı.
:::

::: solution exr:prj-saturate
$I = xy \cdot (x, y) = S_+ \cdot (xy)$'dir. Demek ki $(xy) \subseteq I^{\mathrm{sat}}$'tır. $x^Na$ ve $y^Na$, $I \subseteq (xy)$'de ise $y$, $x^Na$'yı ve $x$, $y^Na$'yı böler. Bu yüzden $x$ ve $y$, $a$'yı böler ve $a \in (xy)$'dir. Demek ki $I^{\mathrm{sat}} = (xy)$'dir. Bir çarpan farkıyla $I$'da eksik olan biricik form, derecesi $2$ olan $xy$'dir ve idealler bütün $m \ge 3$ derecelerinde uyuşur. Alt şema, $(0 : 1)$ ve $(1 : 0)$ indirgenmiş noktalarının ikisidir.
:::

::: solution exr:prj-product
$X \to \mathbb{P}^m_S$ ve $Y \to \mathbb{P}^n_S$ kapalı daldırmalar olsun. Şu bileşke
$$ X \times_S Y \to \mathbb{P}^m_S \times_S Y \to \mathbb{P}^m_S \times_S \mathbb{P}^n_S \xrightarrow{\ \sigma\ } \mathbb{P}^N_S $$
kapalı daldırmaların iki taban değişiminden ve @prop:prj-segre önermesinin Segre gömmesinden oluşur. Demek ki bir kapalı daldırmadır.

Örnekte denklem $x_0x_1 = 0$'dır. Çarpım üzerinde onu $y_0^2$, $y_0y_1$ ve $y_1^2$ ile çarparız. Bu, $z_{00}z_{11} = z_{01}z_{10}$ ile birlikte $z_{00}z_{10} = 0$, $z_{00}z_{11} = 0$ ve $z_{01}z_{11} = 0$ verir. Doğru denklemler bunlardır: $x_i \ne 0$, $y_j \ne 0$ parçası üzerinde üçünden biri $x_0x_1y_j^2$'dir ve $x_0x_1/x_i^2 = 0$'ı verir. Görüntü, ayrık olan $z_{00} = z_{01} = 0$ ve $z_{10} = z_{11} = 0$ doğrularının birleşimidir.
:::

::: solution exr:prj-segre-product
$f \in S_1$ ve $g \in T_1$ olsun. $S_{(f)}$'nin her elemanı, $a \in S_n$ ile $a/f^n$'dir. Demek ki $S_{(f)}$, her dönüşümün $f$ ile çarpma olduğu $S_0 \to S_1 \to S_2 \to \cdots$'nin direkt limitidir. Aynı biçimde $T_{(g)}$, $g$ ile çarpmayla $T_n$'lerin direkt limiti, $R_{(f \otimes g)}$ ise $f \otimes g$ ile çarpmayla $S_n \otimes_A T_n$'lerin direkt limitidir. Tensör çarpımı direkt limitlerle değişmelidir ve $(m, n)$ ikilileri üzerinden bir limit için $(n, n)$ ikilileri yeter. Bu yüzden
$$ S_{(f)} \otimes_A T_{(g)} \cong R_{(f \otimes g)} , \qquad \frac{a}{f^n} \otimes \frac{b}{g^n} \mapsto \frac{a \otimes b}{(f \otimes g)^n} . $$
Bu, halkaların bir izomorfizmasıdır ve kesirlerin dönüşümlerine uyar.

$R_\bullet$ halkası $A$ üzerinde, $f \in S_1$ ve $g \in T_1$ olan $f \otimes g$ çarpımlarıyla üretilir, çünkü $S_n$ ve $T_n$, derecesi $1$ olan $n$ elemanın çarpımlarıyla üretilir. Demek ki $D_+(f \otimes g)$ kümeleri $\operatorname{Proj} R_\bullet$'yi örter. $D_+(f) \times D_+(g)$ çarpımları lif çarpımını örter. İzomorfizmalar yapışır: ikinci bir $f', g'$ ikilisi üzerinde kesişimler, bir yanda $f'/f \otimes 1$ ve $1 \otimes g'/g$'yi, öteki yanda ise bunların $(f' \otimes g')/(f \otimes g)$ çarpımını tersinir yaparak verilir. İki elemanın çarpımı, ancak ve ancak ikisi de tersinir ise tersinirdir.
:::

::: solution exr:prj-graph
$X \to \mathbb{P}^n_k$ bir kapalı daldırma olsun. $Y$ şeması $k$ üzerinde ayrılmıştır, dolayısıyla $\Gamma_u : X \to X \times_k Y$ grafiği bir kapalı daldırmadır (@prop:vlc-graph). $X \times_k Y \to \mathbb{P}^n_k \times_k Y = \mathbb{P}^n_Y$ taban değişimi de bir kapalı daldırmadır. Demek ki $X \to \mathbb{P}^n_Y$ bileşkesi bir kapalı daldırmadır ve $Y$'ye izdüşümle birlikte $u$'yu verir. Yalnızca $Y$'nin $k$ üzerinde ayrılmış olduğunu kullandık. Aynı ispat, $k$'nin yerinde her $S$ taban şeması üzerinde işler.
:::

::: solution exr:prj-p23
$S_\bullet = A[x, y]$, dereceleri $2$ ve $3$ ile, olsun ve $d = 6$ alın. Bir $x^ay^b$ tek terimlisinin derecesi, ancak ve ancak $6 \mid 2a + 3b$ ise $6$ ile bölünür. O zaman $3 \mid a$ ve $2 \mid b$'dir ve karşıtı da doğrudur. Demek ki $S_\bullet^{(6)} = A[x^3, y^2]$, derecesi $1$ olan iki değişkenli bir polinom halkasıdır. @prop:prj-veronese gereğince $\mathbb{P}_A(2, 3) \cong \operatorname{Proj} A[x^3, y^2] = \mathbb{P}^1_A$'yı elde ederiz.
:::

::: solution exr:prj-finite
$b_1, \dots, b_r$, $B$'yi bir $A$-cebiri olarak üretsin. Örten $A[t_1, \dots, t_r] \to B$ homomorfizması bir $\operatorname{Spec} B \to \mathbb{A}^r_A = D_+(x_0) \subset \mathbb{P}^r_A$ kapalı daldırması verir. Demek ki $\operatorname{Spec} B$, $A$ üzerinde kuazi projektiftir. $B$ sonlu olduğundan hastır (@prop:vlc-finite-proper). @prop:prj-quasi-proper gereğince projektiftir.

*Denklemlerle.* $I$, $A[x_0, \dots, x_r]$'nin, $F(1, b_1, \dots, b_r) = 0$ olan $F$ formlarının ürettiği ideali olsun. O zaman $I_{(0)}$, $A[t_1, \dots, t_r] \to B$'nin çekirdeğidir, çünkü $t_j = x_j/x_0$'ların her polinomu, bir $F$ formuyla $F/x_0^m$'dir. Demek ki $Z = \operatorname{Proj} A[x_0, \dots, x_r]/I$'nın $D_+(x_0)$ parçası $\operatorname{Spec} B$'dir. Her $b_j$, bir $b_j^m + c_1b_j^{m - 1} + \dots + c_m = 0$ denklemiyle, $A$ üzerinde tamdır. Bu yüzden
$$ x_j^m + c_1x_0x_j^{m - 1} + \dots + c_mx_0^m \in I . $$
$I$'yı ve $x_0$'ı içeren bir homojen asal her $j$ için $x_j^m$'yi içerir, dolayısıyla $S_+$'yı içerir. Böylece $Z$'nin $x_0 = 0$ olan noktası yoktur ve $Z = \operatorname{Spec} B$'dir.
:::

::: solution exr:prj-principal
İdeal tek bir elemanla üretilir, dolayısıyla $\operatorname{Bl} = D_+(ft)$, $A[I/f]$'nin spektrumudur (@prop:prj-blow-up-pieces). $a \in (f)$ olan $a/f$ kesirleri $A$'nın elemanlarının görüntüleridir. Demek ki $A[I/f]$, $A \to A_f$'nin görüntüsüdür. $f$ sıfır bölen değilse bu, $A$'dır.

$A = k[x, y]/(xy)$'de $A \to A_x$'in çekirdeği, $x$'in bir kuvvetinin sıfırladığı elemanlardan oluşur. Bu, $(y)$ idealidir. Demek ki patlatma $\operatorname{Spec} k[x]$, iki doğrudan biridir. Üzerinde $x = 0$ olan öteki doğru kaybolur.
:::

::: solution exr:prj-hilbert
1. $Z$'nin iki ideali, @thm:prj-saturation teoreminin 3. maddesi gereğince, bütün büyük derecelerde uyuşur, çünkü $S_0 = k$ bir Noether halkasıdır. Demek ki bölüm halkalarının boyutları orada uyuşur ve bunlar polinomu belirler.
2. *Bir formun polinomu.* Derecesi $d$ olan bir $F \ne 0$ formu için $F$ ile çarpma birebirdir. Demek ki $n \ge d$ için $\dim (S_\bullet/(F))_n = (n + 1) - (n - d + 1) = d$'dir.

*Birebir.* $(F)$ ideali doygundur: $F$, $x^Na$ ve $y^Na$'yı bölüyorsa $a$'yı böler, çünkü $x^N$ ve $y^N$'nin ortak çarpanı yoktur. Demek ki alt şema $(F)$'yi belirler ve $(F)$, $k^\times$'te bir çarpan farkıyla $F$'yi belirler.

*Örten.* $P_Z = d$ ve $I$, $Z$'nin doygun ideali olsun. $I = 0$ için polinom $n + 1$'dir, dolayısıyla $I \ne 0$'dır. $F$, $I$'daki formların en büyük ortak böleni olsun. Bir formdur, çünkü formların çarpanları formlardır. O zaman $I'$, formlarının ortak çarpanı olmayan bir homojen ideal olmak üzere, $I = F \cdot I'$'dür. $V_+(I')$'nün boş olduğunu gösterelim. $D_+(y)$ üzerinde halka, $u = x/y$ ile $k[u]$'dur ve $I'_{(y)}$, $G \in I'$ formları için $G(u, 1)$ polinomlarıyla üretilir. Pozitif dereceli bir ortak çarpan, $G$ formlarının bir ortak çarpanını verir. Demek ki böyle bir çarpan yoktur ve ideal $k[u]$'dur. $D_+(x)$ üzerinde akıl yürütme aynıdır.

@lem:prj-radical gereğince $x$'in bir kuvveti ve $y$'nin bir kuvveti $I'$'dedir. Demek ki büyük bir $N$ için $x^NF$ ve $y^NF$, $I$'dadır ve $F \in I^{\mathrm{sat}} = I$'dır. Bu yüzden $I = (F)$'dir. Birinci adım gereğince $\deg F = d$'dir.
:::

::: solution exr:prj-chow
*Plan.* $X$'i sonlu sayıda $U_i$ afin açık kümesiyle örter ve her birinin bir projektif uzayda kapanışını alırız. $U$ kesişimi üzerinde bütün bu gömmeler bir kerede tanımlıdır. $X'$ şeması, $P$ bu kapanışların çarpımı olmak üzere, $U \to P$'nin grafiğinin kapanışıdır. Ana nokta, $X' \to P$'nin bir daldırma olmasıdır.

*Parçalar.* Buradaki bütün şemalar $S$ üzerinde sonlu tiplidir. Demek ki Noether şemalarıdır ve aralarındaki morfizmalar, @prop:fpr-image önermesinin gerektirdiği gibi, kuazi kompakttır. $X$ şemasının, $U_i$, $S$'nin bir $V_i \subseteq S$ afin açık kümesine gidecek biçimde, boş olmayan $U_1, \dots, U_r$ afin açık kümeleriyle sonlu bir örtüsü vardır. Sonlu tiplilik gereğince $U_i$, $\mathbb{P}^{n_i}_S$'de açık olan bir $\mathbb{A}^{n_i}_{V_i}$'nin kapalı alt şemasıdır. Demek ki $U_i \to \mathbb{P}^{n_i}_S$ bir daldırmadır. $P_i$ onun şema anlamında görüntüsü olsun (@prop:fpr-image). $\mathbb{A}^{n_i}_{V_i}$ açık kümesi üzerinde görüntü $U_i$'nin kendisidir, dolayısıyla $U_i$, $P_i$'nin bir açık alt şemasıdır. $P_i$ şeması indirgenmiştir ve $S$ üzerinde projektiftir.

$U = U_1 \cap \dots \cap U_r$ olsun. $X$ indirgenemez olduğundan açıktır ve boş değildir. $P = P_1 \times_S \dots \times_S P_r$ olsun. @exr:prj-product gereğince $S$ üzerinde projektiftir. $U \to X$ kapsaması ve $U \to U_i \to P_i$ kapsamaları bir $h : U \to X \times_S P$ morfizması verir. $X'$, $\pi : X' \to X$ ve $q : X' \to P$ izdüşümleriyle, onun şema anlamında görüntüsü olsun. $U$ bir tamlık şeması olduğundan $X'$ indirgenmiştir ve $U$'nun görüntüsünün kapanışı olarak indirgenemezdir. Demek ki $X'$ bir tamlık şemasıdır.

*$\pi$ morfizması.* $X \times_S P \to X$ izdüşümü, $P \to S$'nin bir taban değişimi olarak projektiftir ve $X'$, $X \times_S P$'de kapalıdır. Demek ki $\pi$ projektiftir. $U$ üzerinde $X'$ şeması, $U \to U \times_S P$'nin şema anlamında görüntüsüdür. Bu, $U \to P$ morfizmasının grafiğidir ve $P$, $S$ üzerinde ayrılmış olduğundan bir kapalı daldırmadır (@prop:vlc-graph). Demek ki $\pi^{-1}(U) \cong U$'dur. $\pi$ has olduğundan görüntüsü kapalıdır ve yoğun $U$ kümesini içerir. Demek ki $\pi$ örtendir.

*$q$ morfizması.* $P_i^\circ \subseteq P$, $U_i$'nin $\mathrm{pr}_i : P \to P_i$ izdüşümü altındaki ters görüntüsü olsun. Açıktır. $X'_i = \pi^{-1}(U_i)$ olsun. $X'_i$ üzerinde $P_i$'ye iki morfizma vardır: $\mathrm{pr}_i \circ q$ ve $\pi$'nin ardından $U_i \subseteq P_i$. Bunlar yoğun $U$ açık kümesi üzerinde uyuşur, $X'_i$ şeması indirgenmiştir ve $P_i$, $S$ üzerinde ayrılmıştır. Demek ki eşittirler (@prop:vlc-agree) ve $q(X'_i) \subseteq P_i^\circ$'dir. $X'_i$'ler $X'$'yü örter, dolayısıyla $W_i = q^{-1}(P_i^\circ) \supseteq X'_i$ kümeleri de $X'$'yü örter.

$g_i : P_i^\circ \to U_i \to X$, izdüşümün ardından kapsama olsun. $W_i$ üzerinde $X$'e giden $g_i \circ q$ ve $\pi$ morfizmaları $U$ üzerinde uyuşur. $X$, $S$ üzerinde ayrılmış olduğundan eşittirler. Demek ki $X \times_S P_i^\circ$'nin $W_i$ kapalı alt şeması, üzerinde $X$'e izdüşümün $g_i$ ile uyuştuğu alt şemanın içindedir. Bu, çarpanları değiş tokuş edilmiş olarak $g_i$'nin grafiğidir. $X \times_S P_i^\circ$'de kapalıdır ve $P_i^\circ$'ye izdüşüm onu izomorf olarak götürür. Bu yüzden $W_i \to P_i^\circ$ bir kapalı daldırmadır.

Demek ki $q$, $P$'nin $P_1^\circ \cup \dots \cup P_r^\circ$ açık kümesine bir kapalı daldırmadır ve bir daldırmadır. Bir $P \to \mathbb{P}^N_S$ kapalı daldırmasıyla $S$ üzerinde bir $X' \to \mathbb{P}^N_S$ daldırması elde ederiz (açık daldırma ve $P \to \mathbb{P}^N_S$ kapalı daldırması için @prop:fpr-immersions, madde 3). $X'$ bir Noether şeması olduğundan kuazi kompakttır. Demek ki $X'$, $S$ üzerinde kuazi projektiftir.

*Has durum.* $X$, $S$ üzerinde has ise $X'$ de öyledir, çünkü $\pi$ hastır. @prop:prj-quasi-proper gereğince $S$ üzerinde projektiftir.
:::

::: solution exr:prj-compute
$\ell_0, \ell_1, \ell_2$ üç doğrusal form olsun. $y_0, y_1, y_2$'de $d$ dereceli bir $G$ formunun geri çekmesi $G(\ell_0, \ell_1, \ell_2)$'nin $(s^3 : s^2t : st^2 : t^3)$'teki değeridir. Bu, ancak ve ancak $G(\ell_0, \ell_1, \ell_2) \in I$ ise $s$ ve $t$'de bir polinom olarak $0$'dır. Gerçekten, $I$ modülünde her tek terimli $x_0^ax_3^b$, $x_0^ax_1x_3^b$ ve $x_0^ax_2x_3^b$'den biridir ve bunların $s^it^j$ görüntüleri farklıdır. $I$'daki $d$ dereceli formlar, üç üretecin $d - 2$ dereceli tek terimlilerle çarpımlarıyla gerilir. Demek ki $d$ dereceli $G$'ler, $\mathbb{F}_p$ üzerinde bir doğrusal dönüşümün çekirdeğidir. Program tek bir matrisle çalışır. Satırları, her birini sıfırların izlediği çarpımlar ve sonra $y_i$'lerdeki $d$ dereceli $m$ tek terimlileri için $m(\ell)$ formlarıdır; bunların her birini $m$'yi hatırlayan bir birim vektör izler. Basamak biçiminde, birinci parçası $0$ olan satırlar çekirdeği verir.

```go file=examples/G13/proj/image.go region=image
// Image returns a basis of the forms G of degree d over F_p such that G(ls[0], ..., ls[r]) is in the ideal of the forms
// fs. The fs and the linear forms ls have n variables.
func Image(p, n int, fs, ls []Form, d int) []Form {
    basis, names := Monomials(n, d), Monomials(len(ls), d)
    // A row is the vector of a form of degree d in the x_i, followed by a vector in the monomials G.
    row := func(f Form) []int {
        v := make([]int, len(basis)+len(names))
        for i, m := range basis {
            v[i] = f[m]
        }
        return v
    }
    var rows [][]int
    for _, f := range fs {
        if d < degree(f) {
            continue
        }
        for _, m := range Monomials(n, d-degree(f)) {
            rows = append(rows, row(product(p, f, Form{m: 1})))
        }
    }
    for j, m := range names {
        g := Form{string(make([]byte, n)): 1}
        for i, e := range []byte(m) {
            for range e {
                g = product(p, g, ls[i])
            }
        }
        v := row(g)
        v[len(basis)+j] = 1
        rows = append(rows, v)
    }
    var out []Form
    for _, v := range echelon(p, rows) {
        if slices.ContainsFunc(v[:len(basis)], func(c int) bool { return c != 0 }) {
            continue
        }
        g := Form{}
        for j, c := range v[len(basis):] {
            if c != 0 {
                g[names[j]] = c
            }
        }
        out = append(out, g)
    }
    return out
}
```

Sonuç $p = 7$, $p = 11$ ve $p = 101$ için aynıdır:

| merkez | $1$, $2$, $3$ dereceli formlar | görüntünün denklemi | $\mathbb{P}^2(\mathbb{F}_p)$'deki sıfırlar | $C(\mathbb{F}_p)$'den gelen noktalar |
|---|---|---|---|---|
| $(1 : 0 : 0 : 0)$ | $0$, $1$, $3$ | $y_0y_2 = y_1^2$ | $p + 1$ | $p$ |
| $(0 : 1 : 0 : 0)$ | $0$, $0$, $1$ | $y_0y_2^2 = y_1^3$ | $p + 1$ | $p + 1$ |
| $(1 : 0 : 0 : 1)$ | $0$, $0$, $1$ | $y_0y_1y_2 = y_0^3 - y_1^3$ | $p$ | $p$ |

Elle: $C$'nin noktaları $(s^3 : s^2t : st^2 : t^3)$'tür. Birinci merkez $C$ üzerindedir ve geri kalanın görüntüsü, $t \ne 0$ ile $(s^2 : st : t^2)$'dir. Kapanış bir koniktir ve fazladan tek bir noktası vardır: $(1 : 0 : 0)$. İkinci merkez $(1 : 0 : 0 : 0)$'daki teğet doğrusunun üzerindedir. $(s^3 : st^2 : t^3)$ görüntüsünün $(1 : 0 : 0)$'da bir sivri noktası vardır ve dönüşüm birebirdir. Üçüncü merkez $(1 : 0 : 0 : 0)$ ve $(0 : 0 : 0 : 1)$'den geçen doğrunun üzerindedir. Bu iki noktanın görüntüsü aynı $(0 : 0 : 1)$ noktası, bir düğümdür, dolayısıyla $p + 1$ değil, $p$ nokta vardır.
:::

::: solution exr:prj-lean
Haslık bileşke altında korunur ve Mathlib bunu morfizmaların `IsProper` sınıfı hakkında bir olgu olarak bilir. İkinci ifade, `Proj`'un, derecesi $0$ olan parçanın spektrumu üzerinde has olduğunu kullanır. Mathlib'de bu, sonlu tipli dereceli cebirler için bir örnektir (instance).

```lean
import Mathlib.AlgebraicGeometry.ProjectiveSpectrum.Proper

open AlgebraicGeometry CategoryTheory

theorem isProper_of_closed_comp {X P S : Scheme} (i : X ⟶ P) (π : P ⟶ S)
    [IsClosedImmersion i] [IsProper π] : IsProper (i ≫ π) :=
  MorphismProperty.comp_mem _ i π inferInstance inferInstance

theorem isProper_closed_in_proj {σ A : Type*} [CommRing A] [SetLike σ A]
    [AddSubgroupClass σ A] (𝒜 : ℕ → σ) [GradedRing 𝒜] [Algebra.FiniteType (𝒜 0) A]
    {X : Scheme} (i : X ⟶ Proj 𝒜) [IsClosedImmersion i] :
    IsProper (i ≫ Proj.toSpecZero 𝒜) :=
  isProper_of_closed_comp i (Proj.toSpecZero 𝒜)
```
:::
