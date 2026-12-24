---
title: Sayı
source: content/G9-differential-topology/04-oriented-intersection/03-oint-number.md
source_hash: "28b0d09c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi noktaları işaretleriyle sayıyoruz. İspatlar Bölüm 3'ü izler ve uç noktaların sayısının çift olmasının yerini @eq:oint-sum-zero alır.

## Tanım

::: definition def:oint-intersection-number (Yönlü kesişim sayısı) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$X$ kompakt, yönlendirilmiş bir manifold ve $N$ bir manifold olsun; her ikisinin de sınırı olmasın. $Z \subseteq N$, sınırı olmayan, $N$'nin kapalı bir alt kümesi olan ve normal demeti yönlendirilmiş bir altmanifold olsun ve $\dim X + \dim Z = \dim N$ olsun. $f \colon X \to N$ sürekli olsun. $f$'ye homotop ve $Z$'ye transversal olan pürüzsüz bir $g$ dönüşümü seçin. $f$ ile $Z$'nin **yönlü kesişim sayısı** (oriented intersection number) şudur:
$$ I(f, Z) = \sum_{x \in g^{-1}(Z)} \operatorname{sign}(x) \in \mathbb{Z} , $$ {#eq:oint-number}
burada $\operatorname{sign}(x)$, $x$ noktasının ters görüntü yönlendirmesidir. $\dim S + \dim Z = \dim N$ koşulunu sağlayan kompakt, yönlendirilmiş bir $S \subseteq N$ altmanifoldu ve onun $i$ kapsama dönüşümü için $S \cdot Z = I(i, Z)$ yazarız.
:::

Böyle bir $g$ vardır ve $g^{-1}(Z)$ sonlu bir kümedir; nedenleri @def:mint-intersection-number tanımından sonra verilenlerdir. Bu küme boşsa toplam $0$'dır. Mod $2$ işaretler kaybolur, dolayısıyla $I(f, Z) \equiv I_2(f, Z)$ olur. $X$'in yönlendirmesini değiştirmek sayının işaretini değiştirir; normal demetin yönlendirmesini değiştirmek de öyle.

*Neyin yönlendirilmiş olması gerekir?* Tanım, $X$'in ve $Z$'nin normal demetinin yönlendirilmesini gerektirir, $N$'nin bir yönlendirmesini gerektirmez. Çoğu durumda $N$ ve $Z$ yönlendirilmiştir. O zaman normal demet @def:oint-preimage-orientation ile verilen yönlendirmeyi taşır ve işaret, @eq:oint-sign ile verilen işarettir.

::: theorem thm:oint-homotopy (Sayı bir homotopi değişmezidir) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$X$, $N$ ve $Z$, @def:oint-intersection-number içindeki gibi olsun.

1. $g_0, g_1 \colon X \to N$ pürüzsüz, homotop ve $Z$'ye transversal ise $g_0$ ve $g_1$ için @eq:oint-number toplamları eşittir.
2. Dolayısıyla $I(f, Z)$ iyi tanımlıdır ve homotop sürekli dönüşümlerin sayıları aynıdır.
:::

::: proof
@thm:mint-homotopy teoreminin ispatı, $H \pitchfork Z$ olan ve $\{0\} \times X$ üzerinde $g_0$'a, $\{1\} \times X$ üzerinde $g_1$'e eşit olan pürüzsüz bir $H \colon [0, 1] \times X \to N$ dönüşümü verir. $W = H^{-1}(Z)$ kümesi $1$ boyutlu kompakt bir manifolddur ve @def:oint-preimage-orientation gereğince yönlendirilmiştir. Yönlendirilmiş sınır olarak $\partial([0, 1] \times X) = \{1\} \times X - \{0\} \times X$ olur. Dolayısıyla @lem:oint-boundary-sign ve @eq:oint-sum-zero gereğince şu elde edilir:
$$ 0 = \sum_{x \in (\partial H)^{-1}(Z)} \operatorname{sign}(x) = \sum_{x \in g_1^{-1}(Z)} \operatorname{sign}(x) - \sum_{x \in g_0^{-1}(Z)} \operatorname{sign}(x) . $$
Madde 2, Bölüm 3'teki gibi çıkar: tanımın $f$ için izin verdiği iki dönüşüm homotoptur.
:::

@fig:oint-cancel, $W$ eğrisini gösteriyor. Bir yandan öbür yana giden bir yay, aynı işaretli iki noktayı birleştirir. Kendi yanına dönen bir yay, zıt işaretli iki noktayı birleştirir. Dolayısıyla noktalar yalnızca $+1$, $-1$ çiftleri hâlinde sadeleşebilir.

::: figure fig:oint-cancel {fig=g9-oint-cancel width=0.85}
$[0, 1] \times X$ içindeki $W = H^{-1}(Z)$ eğrisi; burada $X$ bir çember yayıdır ve $Z$'nin koboyutu $1$'dir. Eğri öyle yönlendirilmiştir ki $+1$ noktasında yukarıyı, $-1$ noktasında aşağıyı gösteren normal vektör ile $W$'nin yönü pozitif bir taban oluşturur. Alttaki yayın $+1$ ve $-1$ noktaları sadeleşir.
:::

::: theorem thm:oint-boundary (Genişleyen dönüşümler) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$V$, sınırı $X = \partial V$ olan kompakt, yönlendirilmiş bir manifold olsun ve $X$ sınır yönlendirmesini taşısın. $N$ ve $Z$, @def:oint-intersection-number içindeki gibi olsun. $f \colon X \to N$ sürekli bir $F \colon V \to N$ dönüşümüne genişliyorsa $I(f, Z) = 0$ olur.
:::

::: proof
@thm:mint-boundary teoreminin ispatındaki gibi, $F$ pürüzsüz bir $H \colon V \to N$ dönüşümüne homotoptur; burada $H \pitchfork Z$ ve $\partial H \pitchfork Z$ olur ve $\partial H$, $f$'ye homotoptur. $H^{-1}(Z)$ kümesi $1$ boyutlu, kompakt, yönlendirilmiş bir manifolddur. @lem:oint-boundary-sign ve @eq:oint-sum-zero gereğince $(\partial H)^{-1}(Z)$ kümesinin noktalarının işaretlerinin toplamı $0$'dır.
:::

::: example ex:oint-torus (Simit üzerinde düz eğriler)
$f$, $T^2 = \mathbb{R}^2/\mathbb{Z}^2$ üzerinde $(a, b)$ sınıfından bir ilmek olsun; $Z_{(c, d)}$ de @ex:mint-torus içindeki gibi, $\mathbf{0}$ ve $(c, d)$'den geçen doğrunun bu yönle alınan görüntüsü olsun. $ad - bc \neq 0$ için düz ilmeğin $Z_{(c, d)}$ ile $|ad - bc|$ kesişme noktası vardır. Bunların her birinde işaret, $\det \begin{pmatrix} a & c \\ b & d \end{pmatrix}$ determinantının işaretidir. $ad - bc = 0$ ise ilmeğin bir ötelenmişi $Z_{(c, d)}$ ile kesişmez. Dolayısıyla şu geçerlidir:
$$ I(f, Z_{(c, d)}) = ad - bc . $$ {#eq:oint-torus}
@fig:oint-opening (b) içindeki bükülmüş paralelin sınıfı $(1, 0)$, meridyenin sınıfı $(0, 1)$'dir. Sayı, saydığımız gibi $1$'dir.
:::

## İki dönüşüm ve çarpanların yer değiştirmesi

Karşılaşan iki nesnenin yerini sık sık değiştirmek isteriz. Kural, alt uzaylar için tek satırdır: $B \oplus A = (-1)^{ab} A \oplus B$. Dönüşümlerin homotopi sınıfları için, Bölüm 3'teki gibi köşegene geçeriz. $\Delta \subset N \times N$ köşegeni, $z \mapsto (z, z)$ aracılığıyla $N$'nin yönlendirmesini taşır.

::: proposition prop:oint-symmetry (İki dönüşüm ve yer değiştirme) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$X$ ve $Y$ kompakt, $N$ bir manifold olsun; hepsi yönlendirilmiş olsun ve hiçbirinin sınırı olmasın, $\dim X = p$, $\dim Y = q$ ve $p + q = \dim N = n$ olsun. Sürekli $f \colon X \to N$ ve $g \colon Y \to N$ dönüşümleri için şöyle tanımlayalım:
$$ I(f, g) = (-1)^{q} \, I(f \times g, \Delta) . $$ {#eq:oint-two-maps}

1. Sayı yalnızca $f$ ve $g$'nin homotopi sınıflarına bağlıdır. $f$ ve $g$ pürüzsüz ve $f \times g \pitchfork \Delta$ ise bu sayı, $f(x) = g(y) = z$ olan $(x, y)$ ikilileri üzerinden, $df_x(T_xX) \oplus dg_y(T_yY)$ toplamının $T_zN$ içindeki işaretlerinin toplamıdır.
2. $I(g, f) = (-1)^{pq} I(f, g)$.
3. $g$, kompakt, yönlendirilmiş bir $Z$ altmanifoldunun kapsama dönüşümü ise $I(f, g) = I(f, Z)$ olur. Dolayısıyla $p$ ve $q$ boyutlu kompakt, yönlendirilmiş altmanifoldlar için $Z \cdot S = (-1)^{pq} S \cdot Z$ olur.
4. $S$, $p$ boyutu tek sayı olan, kompakt, yönlendirilmiş bir altmanifold ve $n = 2p$ ise $S \cdot S = 0$ olur.
:::

::: proof
1. İlk iddia @thm:oint-homotopy teoremidir. $A$ ve $B$, $df_x$ ve $dg_y$'nin pozitif tabanlardaki matrisleri olsun. @eq:oint-sign gereğince $(x, y)$'nin $I(f \times g, \Delta)$ içindeki işareti, sütunları $(A, \mathbf{0})$, $(\mathbf{0}, B)$ ve $(I, I)$ olan matrisin determinantının işaretidir. Alttaki $n$ satırı üsttekilerden çıkarın:
$$ \det \begin{pmatrix} A & 0 & I \\ 0 & B & I \end{pmatrix} = \det \begin{pmatrix} A & -B & 0 \\ 0 & B & I \end{pmatrix} = \det \begin{pmatrix} A & -B \end{pmatrix} = (-1)^q \det \begin{pmatrix} A & B \end{pmatrix} . $$ {#eq:oint-diagonal-det}
Tanımdaki $(-1)^q$ çarpanı bu işareti götürür.

2. $N \times N$ üzerinde $\tau(u, v) = (v, u)$ ve $X \times Y$ üzerinde $\sigma(x, y) = (y, x)$ olsun. O zaman $\tau \circ (f \times g) = (g \times f) \circ \sigma$ olur. $\tau$ dönüşümü $\Delta$ üzerinde özdeşliktir ve $N \times N$'nin yönlendirmesini $(-1)^{n^2} = (-1)^n$ ile çarpar. Dolayısıyla $\Delta$'nın normal demetinin yönlendirmesini $(-1)^n$ ile çarpar ve $I(\tau \circ (f \times g), \Delta) = (-1)^n I(f \times g, \Delta)$ olur. $\sigma$ dönüşümü yönlendirmeleri $(-1)^{pq}$ ile çarpar, dolayısıyla $I((g \times f) \circ \sigma, \Delta) = (-1)^{pq} I(g \times f, \Delta)$ olur. Bunlar birlikte şunu verir:
$$ I(g, f) = (-1)^p I(g \times f, \Delta) = (-1)^{p + pq + n} I(f \times g, \Delta) = (-1)^{p + q + n + pq} I(f, g) , $$
ve $p + q + n = 2n$ çifttir.

3. $f$'yi $Z$'ye transversal yapın. @prop:mint-symmetry önermesinin ispatı gereğince $f \times g$, $\Delta$'ya transversaldir ve $(x, z)$ noktaları $f^{-1}(Z)$'nin noktalarına karşılık gelir. Madde 1 ve @eq:oint-sign gereğince işaretler de aynıdır. İkinci iddia, iki kapsama dönüşümü için madde 2'dir.

4. Madde 2 gereğince $S \cdot S = I(i, i)$ sayısı $(-1)^{p^2} S \cdot S = - S \cdot S$ sayısına eşittir.
:::

$S \cdot S$ sayısı, $S$'nin öz kesişimidir. Onu hesaplamak için $S$'nin bir kopyasını, öbür kopyaya transversal olana kadar hareket ettirin. Madde 4 bütün varsayımlarına ihtiyaç duyar. Yönlendirilmiş bir yüzeydeki kapalı bir eğri için $C \cdot C = 0$ olur. Bir Möbius şeridinin özünün sayısı @prop:mint-one-sided gereğince mod $2$ olarak $1$'dir ve orada tam sayı tanımlı değildir. $4$ boyutta bir yüzeyin öz kesişimi herhangi bir tam sayı olabilir.

::: example ex:oint-projective-plane (Karmaşık projektif düzlemde doğrular ve konikler)
Karmaşık vektör uzaylarının doğal bir yönlendirmesi vardır: $\mathbb{C}$ üzerinde bir $v_1, \dots, v_m$ tabanı için $v_1, iv_1, \dots, v_m, iv_m$ tabanı pozitiftir. Karmaşık bir $A$ taban değişiminin gerçek determinantı $|\det A|^2 > 0$'dır, dolayısıyla bu, tabana bağlı değildir. $A \oplus B$ karmaşık alt uzayların bir toplamı ise yönlendirmeler uyuşur. Dolayısıyla *tümleyen boyutlu transversal karmaşık altmanifoldlar her noktada $+1$ işaretiyle kesişir*.

$\mathbb{C}P^2$ içinde, $[x, y, z]$ koordinatlarında, $L$ doğrusu $y = 0$ ve $L'$ doğrusu $x = 0$ olsun. Bunlar yalnızca $[0, 0, 1]$ noktasında kesişir ve orada transversaldir. $\mathrm{GL}(3, \mathbb{C})$ grubu yol bağlantılıdır, dolayısıyla $L$'nin kapsama dönüşümü, görüntüsü $L'$ olan bir dönüşüme homotoptur. Buradan $L \cdot L = L \cdot L' = 1$ olur. $C$, $xz = y^2$ koniği olsun. Bu, pürüzsüz bir eğridir: $z \neq 0$ yakınında $z = 1$ için $x = y^2$ grafiği, $x \neq 0$ yakınında $z = y^2$ grafiğidir. $L$ ile $[1, 0, 0]$ ve $[0, 0, 1]$ noktalarında kesişir. Bu noktalardaki teğetler $z = 0$ ve $x = 0$ doğrularıdır ve bunlar $L$ değildir. Dolayısıyla $C \cdot L = 2$ olur.
:::

## Kesişim sayısı olarak derece

$X$ kompakt, yönlendirilmiş ve sınırı olmayan bir manifold olsun; $N$ bağlantılı ve yönlendirilmiş olsun ve $\dim X = \dim N = n$ olsun. $+1$ işaretli $y \in N$ için $I(f, \{y\})$ sayısı vardır. $f$ pürüzsüzse ve $y$ onun regüler değeriyse bu sayı, $f(x) = y$ olan $x$ noktaları üzerinden $\det df_x$ işaretlerinin toplamıdır. @prop:oint-symmetry önermesinin 3. maddesi gereğince bu sayı, tek bir noktadan $y$'ye giden $c_y$ dönüşümü için $I(f, c_y)$'dir. $N$ içinde $y$'den $y'$ noktasına giden bir yol, $c_y$'den $c_{y'}$ dönüşümüne bir homotopidir, dolayısıyla sayı $y$'ye bağlı değildir. Bu sayıya [[degree-of-smooth-map|derece]] deriz ve onu $\deg f$ ile gösteririz. Sıradaki lemma, bunun G4'ten ve G5'ten bildiğimiz derece olduğunu söyler.

::: lemma lem:oint-degree-homology (Derecenin üç tanımı) {lean="none: Mathlib has no degree of maps between manifolds"}
$M$ ve $N$, $n \geq 1$ boyutlu, sınırı olmayan, kompakt, bağlantılı, yönlendirilmiş manifoldlar olsun ve $f \colon M \to N$ sürekli olsun.

1. $f$ pürüzsüzse $\deg f$, @def:drc-degree ile tanımlanan derecedir, dolayısıyla $N$ üzerindeki bütün $\omega$ $n$-formları için $\int_M f^* \omega = \deg f \int_N \omega$ olur.
2. $H_n(N)$ içinde, yönlendirmelerin temel sınıfları için $f_*[M] = \deg f \cdot [N]$ olur.
:::

::: proof
1. @thm:pou-sard gereğince bir $y$ regüler değeri vardır. @prop:drc-degree-count gereğince G4'teki derece, $\det df_x$ işaretlerinin $f^{-1}(y)$ üzerinden toplamıdır ve bu, $I(f, \{y\})$'dir.

2. Her iki taraf da yalnızca $f$'nin homotopi sınıfına bağlıdır, bu yüzden $f$ pürüzsüz olsun, $y$ onun bir regüler değeri olsun ve $f^{-1}(y) = \{x_1, \dots, x_r\}$ olsun. $x_i$'lerin çevresinde, $f$'nin açık kümeler üzerine difeomorf olarak götürdüğü ayrık $B_i$ açık yuvarları seçin. Küreler için @lem:cell-local-sum lemmasının ispatındaki gibi, $H_n(M, M \setminus f^{-1}(y))$ grubu $H_n(M \mid x_i)$ gruplarının direkt toplamıdır ve $[M]$, pozitif haritaların verdiği $\mu_{x_i}$ yerel yönlendirmelerinin toplamına gider. Haritalarda $f$, $x_i$ yakınında $df_{x_i}$ doğrusal dönüşümüne $f(t\mathbf{x})/t$ ile homotoptur ve yol boyunca başka sıfır yoktur. Bir $A$ doğrusal izomorfizması $H_n(\mathbb{R}^n \mid \mathbf{0})$ üzerinde $\det A$'nın işaretiyle etki eder: $GL_n(\mathbb{R})$ grubunun iki yol bileşeni vardır ve bir yansıma $-1$ ile etki eder (@thm:cell-degree-properties). Dolayısıyla $f_*$, $\mu_{x_i}$'yi $\operatorname{sign}(\det df_{x_i}) \, \mu_y$'ye gönderir. Buradan $f_*[M]$, $H_n(N \mid y) \cong \mathbb{Z}$ içinde $\deg f \cdot \mu_y$'ye gider ve $[N]$, $\mu_y$'ye gider. @thm:pdual-fundamental-class gereğince $H_n(N)$ grubu $[N]$ tarafından üretilir, dolayısıyla iddia çıkar.
:::

Dolayısıyla $\deg(g \circ f) = \deg g \cdot \deg f$ olur ve özdeşliğin derecesi $1$'dir. $N$ bağlantılı ama yönlendirilemez ise yine de bir noktada $T_yN$'yi yönlendirip sayabiliriz. O zaman sayı $0$'dır. $y$'den $y$'ye giden ve yönlendirmeyi tersine çeviren bir ilmek alın. @lem:oint-move-points lemmasının ispatındaki $\phi_t$ difeomorfizmaları, $y$'yi ve $T_yN$'nin yönlendirmesini bu ilmek boyunca taşıyabilir. $f$ ve $\phi_1 \circ f$ dönüşümleri homotoptur, dolayısıyla $y$'deki sayımları aynıdır. Ama $\phi_1 \circ f$'nin işaretleri $f$'ninkilerin zıddıdır, dolayısıyla sayım aynı zamanda kendisinin ters işaretlisidir. $S^2 \to \mathbb{R}P^2$ izdüşümü için bir noktanın iki ters görüntüsü antipodaldır ve işaretleri zıttır, çünkü $S^2$'nin antipodal dönüşümünün derecesi $-1$'dir.

## Bir yönün derecesi

Bölümün geri kalanı için, $\mathbb{R}^{n+1}$'e giden bir dönüşümün yönünün derecesine ihtiyacımız var. $n = 0$ durumuna izin verilir. $S^0 = \{1, -1\}$ küresi bağlantılı değildir. İşaretli noktalardan oluşan sonlu bir kümeden $S^0$'a giden bir dönüşümün derecesini, $1$'e giden noktaların işaretlerinin toplamı olarak tanımlarız.

::: lemma lem:oint-direction (Sınır üzerindeki derece) {lean="none: Mathlib has no degree of maps between manifolds"}
$W$, $n + 1 \geq 1$ boyutlu, sınırı olan, kompakt, yönlendirilmiş bir manifold olsun. $F \colon W \to \mathbb{R}^{n+1}$ sürekli olsun, $\partial W$ üzerinde sıfırı olmasın ve sonlu sayıda $p_1, \dots, p_r$ sıfırı olsun. $B_1, \dots, B_r$, haritalarda ayrık kapalı yuvarlar olsun; $p_i$, $B_i$'nin içinde ve $B_i$, $W \setminus \partial W$'nin içinde olsun. $u = F/|F|$ olsun.

1. $\deg \bigl( u|_{\partial W} \bigr) = \sum_i \deg \bigl( u|_{\partial B_i} \bigr)$, burada $\partial W$ ve $\partial B_i$ sınır olarak yönlendirilmiştir.
2. $F$, $p_i$ yakınında pürüzsüz ve $dF_{p_i}$ tersinir ise $\deg(u|_{\partial B_i})$, $T_{p_i}W$'nin pozitif bir tabanında $\det dF_{p_i}$'nin işaretidir.
:::

::: proof
1. Yuvarların içlerini $W$'den çıkarın. Geriye kalan $W'$ kompakt, yönlendirilmiş bir manifolddur ve yönlendirilmiş sınırı $\partial W - \partial B_1 - \dots - \partial B_r$'dir. $u$ dönüşümü $W'$ üzerinde tanımlıdır. $S^n$ içindeki $Z = \{y\}$ için @thm:oint-boundary gereğince, $u|_{\partial W'}$ ile $y$'nin sayısı $0$'dır. $n = 0$ için $y = 1$ alın.

2. $B_i$ manifoldu için madde 1 gereğince, pozitif bir haritada $p_i = \mathbf{0}$ çevresinde küçük, yuvarlak bir yuvar alabiliriz. $A = dF_{\mathbf{0}}$ olsun ve $c > 0$, $|A\mathbf{v}|$'nin $|\mathbf{v}| = 1$ için minimumu olsun. Küçük $\mathbf{x} \neq \mathbf{0}$ için $|F(\mathbf{x}) - A\mathbf{x}| < c|\mathbf{x}|$ olur, dolayısıyla $(1 - t) F(\mathbf{x}) + tA\mathbf{x}$, $t \in [0, 1]$ için $\mathbf{0}$ değildir. Dolayısıyla $u$, küçük bir küre üzerinde $A\mathbf{x}/|A\mathbf{x}|$'e homotoptur. Determinantı pozitif olan matrislerin grubu yol bağlantılıdır. Dolayısıyla $A$'nın yerine, $\det A > 0$ ise $I$'yı, $\det A < 0$ ise elemanları $-1, 1, \dots, 1$ olan $R$ köşegen matrisini koyabiliriz. $S^n$'nin özdeşliğinin derecesi $1$, $R$'nin derecesi $-1$'dir: $\mathbf{e}_{n+1}$ noktasının, $n = 0$ için ise $1$ noktasının üzerinde bir nokta vardır ve işareti $-1$'dir.
:::

::: check chk:oint-number
1. Bir $f \colon S^2 \to S^2$ dönüşümünün, üç ters görüntüsü olan bir regüler değeri vardır. Hangi dereceler mümkündür?
2. $4$ boyutlu, yönlendirilmiş bir manifoldda yönlendirilmiş $S$ ve $T$ yüzeyleri transversaldir. $S \cdot T$ ile $T \cdot S$ arasındaki ilişki nedir? Peki yönlendirilmiş bir yüzeydeki iki eğri için?
3. $W$ iki delikli bir disk olsun ve $u \colon \partial W \to S^1$ dönüşümünün dış çember üzerindeki derecesi $2$ olsun. İki iç çember de saat yönünün tersine döner ve dereceleri $5$ ve $d$'dir. Hangi $d$ için $u$, $W$'ye genişleyebilir?
:::
