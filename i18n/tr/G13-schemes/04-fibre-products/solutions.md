---
title: "Çözümler"
source: content/G13-schemes/04-fibre-products/solutions.md
source_hash: "91d0970b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fpr-opening
1. $5$ modülünde kareler $0, 1, 4$'tür ve çözümler $(\pm 1, 0)$ ve $(0, \pm 1)$'dir. Aynı dört ikili $3$ modülündeki çözümlerdir. Çin kalan teoremi (@thm:rcrt-crt) gereğince $15$ modülünde bir çözüm, $3$ modülünde bir çözüm ile $5$ modülünde bir çözümün ikilisidir. Demek ki $4 \cdot 4 = 16$ tane vardır.
2. Burada $x$ tek sayı, $y$ çift sayıdır. O zaman $8$ modülünde $x^2 = 1$'dir, dolayısıyla $y^2 = 0$ ve $y \in \{0, 4\}$'tür. Bunlar $4 \cdot 2 = 8$ çözümdür.
3. $4$ modülünde $17 \equiv 1$ ve $19 \equiv 3$'tür. Demek ki $16$ ve $20$ çözüm vardır.
4. Bir $\operatorname{Spec}\mathbb{Z} \to C$ morfizması, $x^2 + y^2 = 1$ olan bir tam sayı ikilisidir. Dört tane vardır: $(\pm 1, 0)$ ve $(0, \pm 1)$. $\mathbb{Q}$ üzerinde sonsuz sayıda vardır, çünkü @eq:fpr-circle-lines her $t \in \mathbb{Q}$ için farklı bir çözüm verir.
:::

::: answer chk:fpr-base
1. Bunlar $A[t] \to A[t]$ $A$-cebir homomorfizmalarıdır ve her biri $t$'nin $F \in A[t]$ görüntüsüyle verilir. Demek ki her $F$ polinomu için bir tane vardır.
2. Her $c \in \mathbb{C}$ için, $t \mapsto c$ ile, bir tane vardır. Görüntü, $\mathbb{R}[t] \to \mathbb{C}$'nin çekirdeğidir. Gerçek bir $c$ için $(t - c)$'dir. Gerçek olmayan $c$ için $(t - c)(t - \bar c)$ polinomunun idealidir, dolayısıyla $c$ ve $\bar c$ aynı noktayı verir.
3. Bir $T \to X \times_X Y$ morfizması, $a : T \to X$, $b : T \to Y$ ve $a = g \circ b$ olan bir $(a, b)$ ikilisidir. Demek ki $b$ herhangi bir morfizmadır ve $a$'yı belirler. Bu yüzden $Y$ evrensel özelliği taşır.
4. Evet. Grafiğin ikinci izdüşüm $q$ ile bileşkesi $u$'dur.
:::

::: answer chk:fpr-existence
1. Afin durumda @thm:aff-adjunction, afin olmak zorunda olmayan bir $T$ şeması için kullanılır. Adım 1'de $T$'nin $T_i$ açık alt şemaları, $T$ afin olsa bile, afin olmak zorunda değildir. Demek ki $P_i$'nin evrensel özelliği bütün şemalar için gerekir.
2. Boştur. Çarpımın bir $z$ noktasının $S_1 \cap S_2 = \varnothing$'de bir görüntüsü olurdu.
3. $mn$ afin açık küme kullanır.
4. Çarpım, $\operatorname{Spec} k[x, t, t^{-1}]$'de kesişen $\operatorname{Spec} k[x, t]$ ve $\operatorname{Spec} k[x, t^{-1}]$ ile örtülür. Global bir fonksiyon $k[x, t] \cap k[x, t^{-1}] = k[x]$'in bir elemanıdır.
:::

::: answer chk:fpr-points
1. $\alpha = \sqrt[3]{2}$ ve $K = \mathbb{Q}(\alpha)$ olsun. Halka $K[x]/(x^3 - 2)$'dir ve $x^3 - 2 = (x - \alpha)(x^2 + \alpha x + \alpha^2)$'dir. İkinci çarpanın $K \subseteq \mathbb{R}$'de kökü yoktur, çünkü kökleri gerçek değildir. Demek ki iki nokta vardır. Kalan sınıfı cisimlerinin $\mathbb{Q}$ üzerindeki dereceleri $3$ ve $6$'dır.
2. $xy = 1$'in jenerik noktası $(\eta, \eta)$ üzerindedir. Demek ki noktalar, düzlemin jenerik noktası ve düşey ya da yatay doğru olmayan bütün indirgenemez eğrilerin jenerik noktalarıdır.
3. Halka $k[x]/(x^2(x - 1)) = k[x]/(x^2) \times k$'dir. Her $k$ cismi için $x = 0$ çift katlı noktası ve $x = 1$ basit noktası vardır.
4. Her iki kalan sınıfı cismi de $\mathbb{C}$'dir ve $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} = \mathbb{C} \times \mathbb{C}$'dir. Demek ki iki nokta, $(x^2 + 1, y - x)$ ve $(x^2 + 1, y + x)$, vardır.
:::

::: answer chk:fpr-base-change
1. Halkalar $\mathbb{F}_5[x]/(x^2)$, $(\mathbb{Z}/25)[x]/(x^2 - 5)$ ve $\mathbb{Q}(\sqrt{5})$'tir. Yalnızca üçüncüsü indirgenmiştir. İkinci halkada $x^4 = 25 = 0$ ve $x \ne 0$'dır.
2. Eşittirler. İkisi de bir $T$ $S'$-şeması için $S$ üzerindeki $T \to X$ morfizmalarını temsil eder ve böyle her morfizmanın görüntüsü $X_U$'dadır.
3. Bir örnek, $\mathbb{Z}_{(5)}$ üzerindeki $\mathbb{A}^2$'de $x^2 - 5xy = 25$ şemasıdır. $\mathbb{Q}$ üzerinde $u = x$ ve $v = x - 5y$ koyun. O zaman denklem $uv = 25$, jenerik lif de $\operatorname{Spec}\mathbb{Q}[u, u^{-1}]$'dir. $5$ modülünde denklem $x^2 = 0$'dır, dolayısıyla özel lif indirgenmiş değildir.
:::

::: answer chk:fpr-immersions
1. Bunlar $a, b \ge 1$ ile $\operatorname{Spec}\mathbb{Z}/2^a3^b$'dir.
2. $D(x)$'in açık daldırmasıdır. Kapalı daldırma değildir, çünkü görüntüsü kapalı değildir. $k[x] \to k[x, x^{-1}]$ homomorfizması da örten değildir.
3. Görüntü $X$'te açık ve kapalıdır. Tersine, her açık ve kapalı alt küme böyle bir $i$ verir. $X = \operatorname{Spec} A$ için bunlar $A$'nın idempotentlerine aittir.
4. Halka $k[x, y]/(y - x^3, y) = k[x]/(x^3)$'tür. Bu tek bir noktadır ve halkanın $k$ üzerindeki boyutu $3$'tür. $y = 0$ doğrusu bir büküm noktasında bir teğettir.
:::

::: answer chk:fpr-reduced
1. $72 = 2^3 \cdot 3^2$'dir. $\mathbb{Z}/72$'nin nilradikali $(6)$'dır, dolayısıyla $X_{\mathrm{red}} = \operatorname{Spec}\mathbb{Z}/6$'dır. Kapalı alt şemalar, $72$'nin $12$ tane $d$ böleni için $\operatorname{Spec}\mathbb{Z}/d$'dir. $d = 1$ için bu boş şemadır.
2. $A \to A_f$'nin görüntüsünün $\operatorname{Spec}$'idir. $A$ bir tamlık bölgesi ve $f \ne 0$ ise bu dönüşüm birebirdir ve görüntü $\operatorname{Spec} A$'dır. $f$ nilpotent ise $A_f = 0$'dır ve görüntü boştur.
3. Her zaman değil. $(X_{\mathrm{red}})_K$, $X_K$'nin bütün noktaları içeren bir kapalı alt şemasıdır, dolayısıyla $(X_K)_{\mathrm{red}}$'i içerir. Ancak ve ancak $(X_{\mathrm{red}})_K$ indirgenmiş ise eşittirler. $k = \mathbb{F}_p(t)$ ve $K = k(t^{1/p})$ ile $X = \operatorname{Spec} K$ için bu yanlıştır.
:::

::: answer chk:fpr-geometric
1. $c \ne 0$ için polinom $\overline{\mathbb{Q}}$ üzerinde, iki farklı çarpanla, $(x - \sqrt{c}\,y)(x + \sqrt{c}\,y)$'dir. Demek ki $X_{\overline{\mathbb{Q}}}$ indirgenmiştir ve iki farklı doğrunun birleşimidir. $c = 0$ için $x^2 = 0$'dır; bu, indirgenemezdir ve indirgenmiş değildir. Demek ki yalnızca $c = 0$ için geometrik olarak indirgenemezdir ve ancak ve ancak $c \ne 0$ ise geometrik olarak indirgenmiştir.
2. $x^3 - 2$'nin her karmaşık kökü için bir tane olmak üzere üç tane vardır. Şemanın yalnız bir noktası vardır.
3. Evet. $K$'nin bir $L$ genişleme cismi, $k$'nin bir genişleme cismidir ve $(X_K)_L = X_L$'dir.
4. @lem:vdim-separating lemmasında, $F$, $k(t_1, \dots, t_r)$ üzerinde ayrılabilir olacak biçimde $t_1, \dots, t_r$'yi bulmak için kullanılır. $k = \mathbb{F}_p(t)$ üzerindeki $F = \mathbb{F}_p(t^{1/p})$ için $r = 0$'dır ve $F$, $k$ üzerinde ayrılabilir değildir.
:::

::: answer chk:fpr-computing
1. $3$ modülünde $g = (x^2 + 1)^2$'dir. $d = 1$ için $\gcd(g, x^3 - x) = 1$ buluruz. $d = 2$ için $x^2 + 1$ polinomu $x^9 - x$'i böler, dolayısıyla $h = x^2 + 1$'dir. $e = 1$ için: $g = x^2 + 1$ ve $h' = x^2 + 1$'dir, dolayısıyla $n_{2, 1} = 0$'dır. $e = 2$ için: $g = 1$ ve $h' = 1$'dir, dolayısıyla $n_{2, 2} = 1$'dir. Lif, kalan sınıfı cismi $\mathbb{F}_9$ ve katlılığı $2$ olan tek bir noktadır.
2. $2$ modülünde polinom $-1$'dir ve lif boştur. $3$ modülünde $2x - 1 = 2(x - 2)$'dir ve lif, kalan sınıfı cismi $\mathbb{F}_3$ olan tek bir noktadır. Halka $\mathbb{Z}[1/2]$'dir.
3. Noktaların kalan sınıfı cisimleri $\mathbb{F}_5$ ve $\mathbb{F}_{25}$'tir. $\mathbb{F}_{125}$ cismi $\mathbb{F}_{25}$'i içermez. Demek ki değerleri $\mathbb{F}_{125}$'te olan yalnız bir nokta vardır. Değerleri $\mathbb{F}_{25}$'te olan $1 + 2 = 3$ nokta vardır, çünkü $\mathbb{F}_{25}$'in iki otomorfizması vardır.
4. $N(1000) = N(8)N(125) = 16 \cdot 25 \cdot 4 = 1600$.
:::

## Alıştırmalar

::: solution exr:fpr-quadratic-fibres
$2$ üzerinde polinom $x^2 + 1 = (x + 1)^2$, $3$ üzerinde ise $x^2$'dir. İki lif de katlılığı $2$ ve kalan sınıfı cismi $\mathbb{F}_p$ olan tek bir noktadır. $5$ üzerinde $3$ elemanı bir kare değildir, dolayısıyla lif, kalan sınıfı cismi $\mathbb{F}_{25}$ olan tek bir noktadır. $11$ üzerinde $5^2 = 25 = 3$'tür ve lif $x = \pm 5$ noktalarının ikisidir. $13$ üzerinde $4^2 = 16 = 3$'tür ve lif $x = \pm 4$ noktalarının ikisidir. $5$, $11$ ve $13$ üzerindeki noktalar basittir ve $11$ ve $13$ üzerindekilerin kalan sınıfı cismi $\mathbb{F}_p$'dir.
:::

::: solution exr:fpr-characteristics
$\operatorname{Spec}\mathbb{Q}$'nun $\operatorname{Spec}\mathbb{Z}$'deki görüntüsü jenerik nokta, $\operatorname{Spec}\mathbb{F}_p$'nin görüntüsü ise $(p)$'dir. Çarpımın bir noktasının görüntüsü her ikisi de olurdu. $\mathbb{Q} \otimes_{\mathbb{Z}} \mathbb{F}_p$'de $a \otimes b = (a/p) \otimes pb = 0$'dır. Demek ki halka $0$'dır ve spektrumu boştur.
:::

::: solution exr:fpr-basic-intersection
Çarpım, $A_f \otimes_A A_g$'nin spektrumudur. Evrensel özellikler gereğince bu halkadan $B$'ye giden bir homomorfizma, $f$ ve $g$'yi tersinir elemanlara gönderen bir $A \to B$ homomorfizmasıdır. Bu, $fg$'yi tersinir bir elemana göndermekle aynıdır. Demek ki $A_f \otimes_A A_g = A_{fg}$'dir ve çarpım, @ex:fpr-open-intersection örneğindeki gibi, $D(fg) = D(f) \cap D(g)$'dir.
:::

::: solution exr:fpr-gaussian-field
$\mathbb{C} \otimes_{\mathbb{Q}} \mathbb{Q}[x]/(x^2 + 1) = \mathbb{C}[x]/((x - i)(x + i)) = \mathbb{C} \times \mathbb{C}$'dir. İki nokta vardır ve ikisinin de kalan sınıfı cismi $\mathbb{C}$'dir.
:::

::: solution exr:fpr-sum-ideals
1. @lem:fpr-affine gereğince çarpım, $A/I \otimes_A A/J$'nin spektrumudur. Bu halkadan $B$'ye giden bir homomorfizma, $I$ üzerinde ve $J$ üzerinde, yani $I + J$ üzerinde $0$ olan bir $A \to B$ homomorfizmasıdır. Demek ki halka $A/(I + J)$'dir.
2. $Z \sqcup Z'$ şeması $A/I \times A/J$'nin spektrumudur ve $A \to A/I \times A/J$'nin çekirdeği $I \cap J$'dir. @prop:fpr-image gereğince görüntü $\operatorname{Spec} A/(I \cap J)$'dir.
3. $L_1$ ve $L_2$'nin birleşiminin ideali $(x) \cap (y) = (xy)$'dir. $D$ ile kesişiminin halkası $k[x, y]/(xy, x - y) = k[x]/(x^2)$'dir. $D \cap L_1$ ve $D \cap L_2$ kesişimlerinin ikisinin de ideali $(x, y)$'dir. Demek ki birleşimleri, halkası $k$ olan orijindir. İki alt şemanın noktası aynıdır, ama kendileri farklıdır: $(I_1 \cap I_2) + J$, $(I_1 + J) \cap (I_2 + J)$'den küçüktür.
:::

::: solution exr:fpr-graph
Değerleri bir $T$ şemasında olan noktaları ve @eq:fpr-functor eşlemesini kullanıyoruz.

1. Taban değişiminin $T$ değerli bir noktası, $(u \circ x, y) = (y', y')$ olan $(x, y) \in (X \times_S Y)(T)$ ve $y' \in Y(T)$'nin bir ikilisidir. Demek ki $y = y' = u \circ x$'tir ve nokta, keyfî olan $x \in X(T)$ ile belirlenir. Demek ki taban değişimi $X$'tir. $X \times_S Y$'ye izdüşümü $x \mapsto (x, u \circ x)$, yani grafiktir.
2. $E$'nin $T$ değerli bir noktası, $(u \circ h, v \circ h) = (y, y)$ olan $h \in X(T)$ ve $y \in Y(T)$'nin bir ikilisidir. Demek ki $T \to E$ morfizmaları, $u \circ h = v \circ h$ olan $h$'lerdir.
3. $S = \operatorname{Spec} R$ ve $Y = \operatorname{Spec} B$ olsun. Köşegen, örten olan $B \otimes_R B \to B$, $b \otimes b' \mapsto bb'$ homomorfizmasına aittir. Demek ki $\Delta_Y$ bir kapalı daldırmadır, $E \to X$ taban değişimi de öyledir (@prop:fpr-immersions). $k$ üzerinde iki orijinli $Y$ doğrusu için $X = \mathbb{A}^1_k$ alın ve $u$ ve $v$ iki içerme olsun. Bir $x \ne 0$ noktasının, üzerinde $u = v$ olan $D(t)$ açık komşuluğu vardır. $x = 0$'da görüntüler farklıdır. Demek ki $E$, kapalı olmayan $\mathbb{A}^1_k \setminus \{0\}$ açık alt şemasıdır.
:::

::: solution exr:fpr-pasting
1. $\operatorname{Spec}\kappa(s') \to S' \to S$ bileşkesi $\operatorname{Spec}\kappa(s') \to \operatorname{Spec}\kappa(s) \to S$'ye eşittir (@prop:schm-points). Yapıştırma gereğince $X$'in birinci yol boyunca taban değişimi $(X_{S'})_{s'}$, ikinci yol boyunca ise $X_s \times_{\kappa(s)} \operatorname{Spec}\kappa(s')$'dür.
2. Madde 1'i $S' = Y$'ye uygulayın. $s$, $y$'nin görüntüsü olmak üzere lif $X_s \times_{\kappa(s)} \operatorname{Spec}\kappa(y)$'dir.
3. $u \times \mathrm{id}_Y : X \times_S Y \to X' \times_S Y$ morfizması, yapıştırma gereğince, $u$'nun $X' \times_S Y \to X'$ izdüşümü boyunca taban değişimidir. Aynı yolla $\mathrm{id}_{X'} \times v$, $v$'nin bir taban değişimidir. Şimdi $u \times v = (\mathrm{id}_{X'} \times v) \circ (u \times \mathrm{id}_Y)$'dir.
:::

::: solution exr:fpr-chart-of-blowup
$\kappa = \kappa(P)$ olsun. Lif, $\kappa[x, y]/(x - a, xy - b) = \kappa[y]/(ay - b)$'nin spektrumudur.

$a \ne 0$ ise lif, $y = b/a$ ile, kalan sınıfı cismi $\kappa$ olan tek bir noktadır. $a = 0$ ve $b \ne 0$ ise halka $0$'dır ve lif boştur. $a = b = 0$ ise $P$ orijindir ve lif $\mathbb{A}^1_k$ doğrusudur.

Demek ki görüntü, $o$ orijiniyle $D(x) \cup \{o\}$'dur. Kapalı değildir, çünkü düzlemin jenerik noktasını içerir ve bütün düzlem değildir. Açık değildir: tümleyeni, orijini çıkarılmış $x = 0$ doğrusudur. Bu doğrunun jenerik noktasının kapanışı $o$'yu içerir, dolayısıyla tümleyen kapalı değildir.
:::

::: solution exr:fpr-surjective
1. $X \to S$ örten ve $s' \in S'$'nün görüntüsü $s$ olsun. $s$ üzerinde bir $x \in X$ vardır. @prop:fpr-points gereğince $X \times_S S'$'nün $(x, s')$ ikilisi üzerinde bir noktası vardır.
2. $s \in S$ olsun. $s$ üzerinde bir $s' \in S'$ ve $X_{S'}$'nün $s'$ üzerinde bir $z$ noktasını alın. $z$'nin $X$'teki görüntüsü $s$ üzerindedir.
3. Tek noktalı uzaylar arasında bir dönüşüm olan $\operatorname{Spec}\mathbb{C} \to \operatorname{Spec}\mathbb{R}$'yi alın. $\operatorname{Spec}\mathbb{C}$'ye taban değişimi $\operatorname{Spec}(\mathbb{C} \times \mathbb{C}) \to \operatorname{Spec}\mathbb{C}$'dir. Biricik lifin iki noktası vardır.
:::

::: solution exr:fpr-universally-injective
1. Bu, @exr:fpr-surjective alıştırmasının 3. maddesidir.
2. *(a)'dan (b)'ye.* $\alpha, \beta : \operatorname{Spec} K \to X$'in $f$ ile bileşkeleri aynı olsun. Bunlar $X_K = X \times_S \operatorname{Spec} K \to \operatorname{Spec} K$'nin iki kesitini verir. Morfizma birebirdir, dolayısıyla iki kesitin görüntüsü aynı $z$'dir ve $\kappa(z)$, $K \to \kappa(z) \to K$'nin birim dönüşüm olduğu bir cisimdir. Demek ki $\kappa(z) = K$'dir ve her kesit $\operatorname{Spec}\kappa(z) \to X_K$ kanonik morfizmasıdır. Bu yüzden $\alpha = \beta$'dır.

   *(b)'den (c)'ye.* $f(x) = f(x') = s$ olsun. $K$, $0$ olmayan $\kappa(x) \otimes_{\kappa(s)} \kappa(x')$'nün bir kalan sınıfı cismi olsun. $X(K)$'nin, görüntüleri $x$ ve $x'$ olan ve $S(K)$'deki görüntüleri aynı olan iki noktasını elde ederiz. Demek ki $x = x'$'dür ve $f$ birebirdir.

   $k = \kappa(s)$ olsun ve $a \in \kappa(x)$'in hiçbir $a^{q^n}$ kuvvetinin $k$'de olmadığını varsayalım. $k(a)$'nın, aynı cisme giden ve $a$'da farklı olan iki $k$-homomorfizması olduğunu iddia ediyoruz. $a$, $k$ üzerinde aşkın ise $k(T)$'ye giden $a \mapsto T$ ve $a \mapsto T + 1$'i alın. $a$ cebirsel ve minimal polinomu $m(T) = m_1(T^{q^n})$ olsun; burada $q > 1$ ise $n$ olabildiğince büyüktür, $q = 1$ ise $m_1 = m$'dir. O zaman $m_1$ indirgenemezdir ve $m_1' \ne 0$'dır, dolayısıyla ayrılabilirdir. Derecesi $1$ değildir, çünkü $a^{q^n} \notin k$'dir. Demek ki $m_1$'in $\overline{k}$'de iki farklı kökü vardır ve $m$'nin de iki farklı kökü vardır. Bu, iddiayı ispatlar. Demek ki $w = a \otimes 1 - 1 \otimes a$'nın, $k(a) \otimes_k k(a)$'dan bir cisme giden bir homomorfizma altındaki görüntüsü sıfırdan farklıdır ve $w$ nilpotent değildir. $k(a) \otimes_k k(a)$ halkası $\kappa(x) \otimes_k \kappa(x)$'in bir alt halkasıdır. Demek ki $w$ orada nilpotent değildir ve $\kappa(x) \otimes_k \kappa(x)$'in bir asalı $w$'yi içermez. Onun $K$ kalan sınıfı cismi, $X(K)$'nin, $S(K)$'deki görüntüsü aynı olan iki farklı elemanını verir.

   *(c)'den (a)'ya.* $S' \to S$ bir morfizma ve $s' \in S'$'nün görüntüsü $s$ olsun. $X$'in $s$ üzerinde bir noktası yoksa $s'$ üzerindeki lif boştur. Aksi hâlde böyle tam olarak bir $x$ noktası vardır. @prop:fpr-points gereğince $s'$ üzerindeki noktalar $B = \kappa(x) \otimes_{\kappa(s)} \kappa(s')$'nün asallarıdır. $u = \sum_i a_i \otimes b_i \in B$ olsun. $q > 1$ ise büyük $n$ için $u^{q^n} = \sum_i a_i^{q^n} \otimes b_i^{q^n} \in \kappa(s')$'dür. $q = 1$ ise $\kappa(x) = \kappa(s)$ ve $B = \kappa(s')$'dür. Demek ki $B$'nin her elemanı tersinir ya da nilpotenttir ve $B$'nin tam olarak bir asalı vardır.
:::

::: solution exr:fpr-dvr-ideal
1. $X$'in açık kümeleri $\varnothing$, $\{\eta\}$ ve $X$'tir. $X$'in bir açık örtüsü $X$'in kendisini içerir ve $\{\eta\}$'nın bir açık örtüsü $\{\eta\}$'yı içerir. Demek ki $\varnothing$ üzerindeki değeri $0$ olan her ön demet bir demettir. $\mathcal{I}(X) = 0 \to K$ kısıtlaması $\mathcal{O}_X$'in kısıtlamasıdır ve her $U$ için $\mathcal{I}(U)$, $\mathcal{O}_X(U)$'nun bir idealidir.
2. $x$'teki sap, $x$'in en küçük komşuluğu olan $X$ üzerindeki değerdir. Demek ki $(\mathcal{O}_X/\mathcal{I})_x = R/0 = R$ ve $(\mathcal{O}_X/\mathcal{I})_\eta = K/K = 0$'dır. Bu yüzden $Z = \{x\}$'tir ve demetin kısıtlaması tek bir nokta üzerinde $R$ halkasıdır. Bu bir şema olsaydı afin olurdu, çünkü $x$'in bir afin komşuluğu $Z$'nin tamamıdır. Demek ki $\operatorname{Spec} R$ olurdu. Ama $\operatorname{Spec} R$'nin iki noktası vardır.
3. @thm:fpr-closed-affine gereğince bir $I$ ideali için $Z = \operatorname{Spec} R/I$'dır. Çekirdeğin kesitleri $X$ üzerinde $I$, $\{\eta\}$ üzerinde ise $I_K = I \cdot K$'dir. Demek ki $\mathcal{I}(X) = I$ ve $\mathcal{I}(\{\eta\}) = I \cdot K$ olan demetlerden biridir. $I = 0$ için bu sıfır demetidir. $I = (\pi^n)$, $n \ge 0$ için $\{\eta\}$ üzerindeki değer $K$'dir.
:::

::: solution exr:fpr-separable
*Ayrılabilir, indirgenmişi verir.* @thm:sepn-primitive-element gereğince, ayrılabilir indirgenemez bir $f$ ile $K = k[x]/(f)$'dir. Demek ki $K \otimes_k \overline{k} = \overline{k}[x]/(f)$'dir ve $f$ farklı doğrusal çarpanların bir çarpımıdır. @thm:tnsm-fields gereğince halka $\overline{k}^{[K : k]}$'dir.

*İndirgenmiş, ayrılabiliri verir.* $a \in K$'nin minimal polinomu, ayrılabilir olmayan bir $f$ olsun. O zaman $f$'nin çok katlı bir $\alpha \in \overline{k}$ kökü vardır, dolayısıyla $\overline{k}[x]/(f)$'nin sıfırdan farklı $f/(x - \alpha)$ nilpotent elemanı vardır. Bu halka $k(a) \otimes_k \overline{k}$'dir. $K \otimes_k \overline{k}$'nin bir alt halkasıdır, çünkü $\overline{k}$, $k$ üzerinde düzdür. Demek ki $K \otimes_k \overline{k}$ indirgenmiş değildir.

*Noktalar.* $B = K \otimes_k \overline{k}$ halkasının $\overline{k}$ üzerindeki boyutu sonludur. Demek ki her asal maksimaldir ve kalan sınıfı cismi $\overline{k}$'nin sonlu bir genişlemesi, bu yüzden $\overline{k}$'dir. Asallar, çekirdek aracılığıyla, $B \to \overline{k}$ $\overline{k}$-homomorfizmalarına karşılık gelir. Bunlar $K \to \overline{k}$ $k$-homomorfizmalarıdır. Sayıları @def:sepn-separable-degree gereğince $[K : k]_s$'dir.

*Örnek.* $u = t^{1/p} \in \overline{k}$ ile halka $\overline{k}[x]/(x^p - t) = \overline{k}[x]/((x - u)^p)$'dir. Katlılığı $p$ olan tek bir noktası vardır.
:::

::: solution exr:fpr-rational-connected
*Adım 1. İzdüşüm açıktır.* $K$, $k$'nin bir genişleme cismi olsun. Soru $X$ üzerinde yereldir, dolayısıyla $X = \operatorname{Spec} A$ olsun. Her $u \in A \otimes_k K$ için $D(u)$'nun görüntüsünün açık olduğunu gösteriyoruz. $u$ elemanı, $k$'nin sonlu üreteçli bir $K_0$ genişleme cismi için $A \otimes_k K_0$'dadır. $X_K$'deki $D(u)$ kümesi, $X_{K_0}$'daki $D(u)$'nun ters görüntüsüdür ve $X_K \to X_{K_0}$, @prop:fpr-points gereğince örtendir. Demek ki ikisinin $X$'teki görüntüsü aynıdır ve $K = K_0$ olduğunu varsayabiliriz. O zaman $K$, bir $E = k(t_1, \dots, t_r)$ üzerinde sonludur ve $X_K \to X$, $X_K \to X_E \to X$ bileşkesidir. İki dönüşümün de açık olması yeter.

*$E$ cismi.* $u \in A \otimes_k E$ olsun. $k[t_1, \dots, t_r]$'den gelen tersinir bir elemanla çarptıktan sonra $u \in A[t_1, \dots, t_r]$'dir. $D(u)$'nun $\mathfrak{p} \in X$ üzerindeki noktaları, $\kappa(\mathfrak{p}) \otimes_k E$'nin, $u$'nun $\bar u$ görüntüsünü içermeyen asallarıdır. Bu halka, $\kappa(\mathfrak{p})[t_1, \dots, t_r]$'nin bir kesirler halkası olan bir tamlık bölgesidir. Demek ki böyle bir asal, ancak ve ancak $\bar u \ne 0$ ise, yani $u$'nun bir katsayısı $\mathfrak{p}$'de değilse vardır. Demek ki $D(u)$'nun görüntüsü, $u$'nun $c$ katsayıları için $D(c)$ kümelerinin birleşimidir.

*Sonlu genişleme.* $B = A \otimes_k E$ ve $u \in B \otimes_E K$ olsun. Bu halka, rankı $n = [K : E]$ olan bir serbest $B$-modülüdür. $c_i \in B$ ile $T^n + c_1T^{n - 1} + \dots + c_n$, $u$ ile çarpmanın karakteristik polinomu olsun. $\mathfrak{q}$, $B$'nin bir asalı olsun. O zaman $D(u)$'nun $\mathfrak{q}$ üzerinde, ancak ve ancak $\kappa(\mathfrak{q}) \otimes_E K$'deki $\bar u$ görüntüsü nilpotent ise noktası yoktur. Bu, ancak ve ancak bütün $c_i$'ler $\kappa(\mathfrak{q})$'da $0$ ise geçerlidir. Bir yönde, bir cisim üzerindeki nilpotent bir matrisin karakteristik polinomu $T^n$'dir. Öteki yönde Cayley ve Hamilton teoremini kullanın. Demek ki $D(u)$'nun görüntüsü $\bigcup_i D(c_i)$'dir.

*Adım 2. Cebirsel bir $K$ için izdüşüm kapalıdır.* Yine $X = \operatorname{Spec} A$ olsun. $A \otimes_k K$ halkası $A$ üzerinde tamdır, çünkü $1 \otimes b$, $b \in K$ elemanlarıyla üretilir. Onun, $A$'daki ters görüntüsü $I$ olan bir $J$ ideali için $(A \otimes_k K)/J$ halkası $A/I$ üzerinde tamdır. @thm:intx-lying-over gereğince $V(J)$'nin görüntüsü $V(I)$'dır.

*Adım 3. $X_{\overline{k}}$ şeması bağlantılıdır.* Boş değildir. Ayrık, boş olmayan açık kümelerle $X_{\overline{k}} = U \cup V$ olsun. İkisi de aynı zamanda kapalıdır. Demek ki $X$'teki görüntüleri açık, kapalı ve boş olmayandır. $X$ bağlantılı olduğundan iki görüntü de $X$'tir. Demek ki $U$'nun da $V$'nin de $x_0$ üzerinde bir noktası vardır. Ama @prop:fpr-points gereğince $x_0$ üzerindeki noktalar $\operatorname{Spec}(k \otimes_k \overline{k})$'ninkilerdir, yani yalnızca bir noktadır. Bu bir çelişkidir.

*Adım 4. Bütün öteki cisimler.* $K$, $k$'nin bir genişleme cismi olsun. @prop:fpr-geometric-test ispatındaki gibi $\overline{k}$'yi ve $K$'yi içeren bir $L$ cismi vardır ve $X_L \to X_K$ örtendir. Bağlantılı bir uzayın görüntüsü bağlantılıdır. Demek ki $X_L = (X_{\overline{k}})_L$'nin bağlantılı olması yeter. $Y = X_{\overline{k}}$ olsun ve ayrık açık kümelerle $Y_L = U \cup V$ olsun. $Y_L$'nin $y \in Y$ üzerindeki noktaları $\operatorname{Spec}(\kappa(y) \otimes_{\overline{k}} L)$'ninkilerdir. @lem:fpr-domain gereğince bu halka bir tamlık bölgesidir, dolayısıyla bu noktaların kümesi indirgenemezdir. Bu yüzden $U$'nun ya da $V$'nin içindedir. Demek ki $U$ ve $V$'nin $Y$'deki görüntüleri ayrıktır. Her cisim üzerinde geçerli olan Adım 1 gereğince açıktırlar ve $Y$'yi örterler. $Y$ bağlantılı olduğundan görüntülerden biri boştur. Demek ki $U$ ya da $V$ boştur. Bu adım $x_0$'ı kullanmadı. $X_{\overline{k}}$'si bağlantılı olan bir $X$ şemasının geometrik olarak bağlantılı olduğunu gösterir.
:::

::: solution exr:fpr-circle-line
1. $\mathbb{P}^1_{\mathbb{Q}}$'nun parçaları, $w = t^{-1}$ ile $\operatorname{Spec}\mathbb{Q}[t]$ ve $\operatorname{Spec}\mathbb{Q}[w]$ olsun. Birinci parçanın $P = (t^2 + 1)$ noktasının kalan sınıfı cismi $\mathbb{Q}(i)$'dir. İkinci parçada $(w^2 + 1)$'dir. Demek ki $\mathbb{P}^1_{\mathbb{Q}}$'nun bir kapalı noktasıdır ve $U = \mathbb{P}^1_{\mathbb{Q}} \setminus \{P\}$'nin parçaları $D(1 + t^2)$ ve $D(1 + w^2)$'dir. Şu fonksiyon ikilileri
   $$ \Big( \frac{1 - t^2}{1 + t^2}, \frac{2t}{1 + t^2} \Big) , \qquad \Big( \frac{w^2 - 1}{w^2 + 1}, \frac{2w}{w^2 + 1} \Big) $$
   $C$'nin denklemini sağlar ve $w = t^{-1}$ için uyuşur. Demek ki bir $\psi : U \to C$ morfizması verirler.

   $C_{1 + x}$ ve $C_{1 - x}$ açık kümeleri $C$'yi örter, çünkü $(1 + x) + (1 - x) = 2$ tersinirdir. Birinci parça üzerinde $1 + x = 2/(1 + t^2)$ tersinirdir. İkinci parça üzerinde $1 + x = 2w^2/(1 + w^2)$ tam olarak $w \ne 0$ olan yerde tersinirdir. Demek ki $\psi^{-1}(C_{1 + x}) = D(1 + t^2)$'dir. $D(1 + t^2) \to C_{1 + x}$ kısıtlamasının tersi $t = y/(1 + x)$'tir. Gerçekten, $C_{1 + x}$ üzerinde $1 + t^2 = ((1 + x)^2 + y^2)/(1 + x)^2 = 2/(1 + x)$ olur ve bu tersinirdir. O zaman $1 - t^2 = 2x/(1 + x)$'tir ve iki formül $x$ ve $y$'yi geri verir. Öteki yönde $y/(1 + x) = t$'dir. $x \mapsto -x$, $t \mapsto w$ simetrisi gereğince $D(1 + w^2) \to C_{1 - x}$ kısıtlaması, tersi $w = y/(1 - x)$ olan bir izomorfizmadır. Demek ki $\psi$ bir izomorfizmadır.
2. $A$, $C$'nin halkası ve $F = \mathbb{Q}(i)$ olsun. $u = x + iy$ ve $x - iy = u^{-1}$ ile $A \otimes_{\mathbb{Q}} F = F[u, u^{-1}]$'dir. Demek ki $C_F$, doğrunun $\mathbb{A}^1_F \setminus \{0\}$ açık alt şemasıdır.

   $F[u, u^{-1}]$'in tersinir elemanları, $c \in F^\times$ ve $n \in \mathbb{Z}$ ile $cu^n$'lerdir. $F$'nin eşlenik alması $A \otimes_{\mathbb{Q}} F$ üzerinde etki eder, $A$'nın elemanlarını sabit tutar ve $u$'yu $u^{-1}$'e gönderir. Demek ki $A$'nın tersinir bir $cu^n$ elemanı $cu^n = \bar c u^{-n}$'yi sağlar ve $n = 0$, $c \in \mathbb{Q}$'dur. Bu yüzden $A^\times = \mathbb{Q}^\times$'dir. $\mathbb{A}^1_{\mathbb{Q}}$'nun, doğrunun tamamı olmayan, boş olmayan bir açık alt şeması, derecesi pozitif bir $F_1$ polinomu için $D(F_1)$'dir ve $F_1 \notin \mathbb{Q}$ onun tersinir bir elemanıdır. Demek ki $C$ ona izomorf değildir. $C$ şema olarak $\mathbb{A}^1_{\mathbb{Q}}$'ya izomorf ise $A \cong \mathbb{Q}[t]$'dir ve bu, $\mathbb{Q}$-cebirlerinin bir izomorfizmasıdır. Demek ki $F[u, u^{-1}] \cong F[t]$'dir. Bu yanlıştır, çünkü $F[t]$'nin tersinir elemanları $F^\times$'in elemanlarıdır.
:::

::: solution exr:fpr-thickenings
$\mathbb{A}^1_k$'nin bir kapalı alt şeması $k[x]$'in bir $I$ idealiyle verilir. $g$ morfizması, ancak ve ancak $I$ her $k[x]/(x^n)$'de $0$'a gidiyorsa onun üzerinden çarpanlanır. Demek ki $I \subseteq \bigcap_n (x^n) = 0$'dır ve kapalı alt şema $\mathbb{A}^1_k$'dir. $T$'nin bütün noktaları, kapalı olan $0$ noktasına gider. Demek ki $g(T)$'nin kapanışı $\{0\}$'dır.

$T$ şeması sonsuz sayıda ayrık, boş olmayan açık kümenin birleşimidir, dolayısıyla $g$ kuazi kompakt değildir. Çekirdekler daha küçük kümeler üzerinde uyuşmaz. $U = \mathbb{A}^1_k$ için $I_U = 0$'dır. $U_x = D(x)$ için ters görüntü boştur ve $I_{U_x} = k[x, x^{-1}]$'dir. Geçersiz olan adım “bir $m$ için $f'^ma' = 0$'dır” adımıdır: $f = x$ ve $a = 1$ için $x$'in hiçbir kuvveti $T$ üzerinde $0$ değildir.
:::

::: solution exr:fpr-field-dimension
*Tümüyle aşkın cisimler.* $M$ ve $N$, $K$ ve $L$'nin $k$ üzerindeki, $m$ ve $n$ elemanlı aşkınlık tabanları olsun. $K' = k(M)$ ve $L' = k(N)$ olsun. O zaman $K \otimes_k L$, $K'$ ve $L'$ üzerinde cebirsel olan elemanlarla üretilir, dolayısıyla $K' \otimes_k L'$ üzerinde tamdır. $K' \otimes_k L' \to K \otimes_k L$ homomorfizması birebirdir, çünkü $k$ cismi üzerinde $K'$'den $K$'ye ve $L'$'den $L$'ye geçebiliriz. @cor:intx-dimension gereğince iki halkanın boyutu aynıdır. Demek ki $K = k(M)$ ve $L = k(N)$ olsun. O zaman $K \otimes_k L$, $k[M, N]$ polinom halkasının, paydaları $g h$, $0 \ne g \in k[M]$, $0 \ne h \in k[N]$ olan kesirler halkasıdır.

*Üst sınır.* Halka, $L[M]$'nin bir kesirler halkasıdır. $m$ sonlu ise $\dim L[M] = m$'dir (@thm:kpit-polynomial) ve bir kesirler halkasının boyutu en çok budur. Demek ki $\dim(K \otimes_k L) \le m$'dir. Aynı yolla en çok $n$'dir.

*Alt sınır.* $r$, $r \le m$ ve $r \le n$ olan sonlu bir sayı olsun. Farklı $s_1, \dots, s_r \in M$ ve $t_1, \dots, t_r \in N$ alın. $0 \le i \le r$ için $\mathfrak{p}_i = (s_1 - t_1, \dots, s_i - t_i) \subseteq k[M, N]$ olsun. $\mathfrak{p}_i$ ile bölüm halkası, değişkenleri $M$ ve $N \setminus \{t_1, \dots, t_i\}$ olan polinom halkasıdır. Demek ki $\mathfrak{p}_i$ asaldır. $M$'nin elemanları farklı değişkenlere gider, $N$'nin elemanları da öyledir. Bu yüzden $k[M]$ ve $k[N]$, bir tamlık bölgesi olan bölüm halkasına birebir gider ve $\mathfrak{p}_i$ sıfırdan farklı elemanların hiçbir $gh$ çarpımını içermez. Demek ki $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r$, $K \otimes_k L$'de bir asallar zinciri verir. Kapsamalar kesindir, çünkü $s_{i + 1} - t_{i + 1} \notin \mathfrak{p}_i$'dir. Demek ki boyut en az $r$'dir.

İki sınır $\min(m, n)$'yi verir. $K = k(x)$ ve $L = k(y)$ için boyut $1$'dir. $(0) \subset (x - y)$ zinciri, ikisi de $(\eta, \eta)$ üzerinde olan, düzlemin ve köşegenin jenerik noktalarından oluşur. Düzlemin boyutu $2$'dir, ama kapalı noktaları bu ikilinin üzerinde değildir.
:::

::: solution exr:fpr-frequencies
Böyle $167$ asal vardır. `TestFrequencies` testi üç noktalı $25$ asal, derecesi $1$ olan tek bir noktası ve derecesi $2$ olan tek bir noktası olan $87$ asal ve derecesi $3$ olan tek bir noktası olan $55$ asal bulur. Sıklıklar yaklaşık $0.150$, $0.521$ ve $0.329$'dur. $S_3$'te $1$ birim eleman, $3$ transpozisyon ve uzunluğu $3$ olan $2$ döngü vardır. Oranlar $1/6$, $1/2$ ve $1/3$'tür. Chebotarev'in bir teoremi sıklıkların bu oranlara yakınsadığını söyler. Üç noktalı ilk asallar $59$, $101$, $167$ ve $173$'tür.
:::

::: solution exr:fpr-lean
`Spec` funktörü halkaların ileri itmesini şemaların bir geri çekmesine dönüştürür.

```lean
import Mathlib.AlgebraicGeometry.Pullbacks

open CategoryTheory AlgebraicGeometry TensorProduct

universe u

example (R A B : Type u) [CommRing R] [CommRing A] [CommRing B]
    [Algebra R A] [Algebra R B] :
    IsPullback
      (Spec.map (CommRingCat.ofHom
        (Algebra.TensorProduct.includeLeftRingHom : A →+* A ⊗[R] B)))
      (Spec.map (CommRingCat.ofHom
        (Algebra.TensorProduct.includeRight : B →ₐ[R] A ⊗[R] B).toRingHom))
      (Spec.map (CommRingCat.ofHom (algebraMap R A)))
      (Spec.map (CommRingCat.ofHom (algebraMap R B))) :=
  isPullback_SpecMap_of_isPushout _ _ _ _ (CommRingCat.isPushout_tensorProduct R A B)
```
:::
