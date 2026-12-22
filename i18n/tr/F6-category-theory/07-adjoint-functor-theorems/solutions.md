---
title: Çözümler
source: content/F6-category-theory/07-adjoint-functor-theorems/solutions.md
source_hash: "7216b264"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:aft-question
1. $\mathsf{Ord}^{\mathrm{op}}$ içindeki bir limit, $\mathsf{Ord}$ içindeki bir en küçük üst sınırdır, bu yüzden limit $\omega$'dır. Bacakları, $\mathsf{Ord}^{\mathrm{op}}$ içindeki $\omega \to 2$, $\omega \to 5$ ve $\omega \to \omega$ morfizmalarıdır. Bunlar $2, 5, \omega \le \omega$ olduğu için vardır. Üçüncü bacak birim morfizmadır.
2. Bir $k \to j$ morfizması ancak ve ancak $j \le k$ ise vardır. Bu yüzden $n$'den her nesneye bir morfizma vardır ve $n$ başlangıç nesnesidir. $0$'a ise her nesneden bir morfizma gelir ve $0$ son nesnedir.
3. Görüntüdeki bir $(f(a_i))$ ailesi için $\bigvee_i f(a_i) = f(\bigvee_i a_i)$ olur, çünkü $f$ en küçük üst sınırları korur. Bu yüzden en küçük üst sınır görüntünün içindedir.
:::

::: answer chk:aft-initial
1. $\{2, 3\}$ kümesi zayıf başlangıç değildir: $1$, ne $2$'nin ne de $3$'ün katıdır. $\{1\}$ kümesi zayıf başlangıçtır ve $1$ başlangıç nesnesidir.
2. Evet, çünkü $(\mathbb{Z}/6, 1)$ başlangıç nesnesidir. $\{(\mathbb{Z}/2, 1), (\mathbb{Z}/3, 1)\}$ kümesi zayıf başlangıç değildir: bir $\mathbb{Z}/2 \to \mathbb{Z}/6$ homomorfizması $1$'i mertebesi en çok $2$ olan bir elemana gönderir, yani $1$'e göndermez. Aynı biçimde hiçbir $\mathbb{Z}/3 \to \mathbb{Z}/6$ homomorfizması $1$'i $1$'e göndermez.
3. Diyagramın iki nesnesi vardır, ikisi de $P$'dir, ve okları $\mathcal{C}(P, P)$ kümesinin elemanlarıdır. $\mathcal{C}$ yerel olarak küçük olduğu için bu bir kümedir.
:::

::: answer chk:aft-general
1. İki nesne $(\mathbb{Z}, a \mapsto 1)$ ve $(\mathbb{Z}/2, a \mapsto 1)$'dir. $\mathbb{Z} \to \mathbb{Z}/2$ indirgemesi $1$'i $1$'e gönderir, bu yüzden aralarında bir morfizmadır.
2. $(0 \downarrow G) = \{0, 1\}$, $(1 \downarrow G) = \{1\}$ ve $(2 \downarrow G) = \{1\}$. Bunların en küçük elemanları $F(0) = 0$, $F(1) = 1$ ve $F(2) = 1$ verir. Gerçekten de ancak ve ancak $x \le G(y)$ ise $F(x) \le y$ olur.
3. @lem:aft-comma-complete ispatı gereğince, $(X \downarrow G)$ içindeki bir limit, alttaki nesnelerin $\mathcal{D}$ içindeki bir limitidir; $X$'ten gelen morfizma $G(A_i)$'lerin limiti üzerinden verilir.
:::

::: answer chk:aft-free-groups
1. @prop:aft-size-bound gereğince $\langle T \rangle$ sonlu ya da sayılabilir sonsuzdur. İkisi de olur: $\mathbb{Z}/2$ içinde $\langle 1 \rangle = \mathbb{Z}/2$, $\mathbb{Z}$ içinde $\langle 1 \rangle = \mathbb{Z}$.
2. Bu ikililer bir öz sınıf oluşturur: her $x$ kümesi için tek elemanlı $\{x\}$ grubu bunlardan biridir. @thm:aft-general bir küme ister, çünkü ispatı çözüm kümesiyle indislenen bir çarpım alır.
3. Bir ikili, ancak ve ancak iki değeri farklı ve ikisi de sıfırdan farklı ise $\mathbb{Z}/2 \times \mathbb{Z}/2$'yi üretir. Böyle $3 \cdot 2 = 6$ fonksiyon vardır.
:::

::: answer chk:aft-stone-cech
1. $L$, $0$ noktası $0'$ ve $0''$ diye ikiye katlanmış $[0, 1]$ olsun. $0$'ın her kopyasının komşulukları $[0, 1]$'deki gibi oluşturulsun. $L$ kompakttır ama $0'$ ve $0''$ ayrılamaz. $f, g \colon [0, 1] \to L$, $f(0) = 0'$ ve $g(0) = 0''$ olmak üzere birim dönüşüm olsun. Eşitleyicileri $(0, 1]$'dir. Bu küme ne kapalı ne de kompakttır.
2. $D = \mathbb{N}$ ile sınır $|\beta \mathbb{N}| \le 2^{2^{\aleph_0}}$ olur. Sınıra ulaşılır ama bunun ispatı daha fazla iş ister.
3. Sierpiński uzayından bir Hausdorff uzayına giden her sürekli $f$ dönüşümü sabittir. $f(0)$'ı içeren her açık kümenin ters görüntüsü $0$'ı içeren bir açık kümedir ve böyle tek küme bütün uzaydır. Bu yüzden $f(0)$'ı içeren her açık küme $f(1)$'i de içerir ve bir Hausdorff uzayı $T_1$ olduğu için $f(1) = f(0)$ olur. Böylece $\beta X$ bir noktadır.
:::

::: answer chk:aft-special
1. $\mathbb{Z}/6$'nın alt grupları $0$, $\langle 3 \rangle$, $\langle 2 \rangle$ ve $\mathbb{Z}/6$'dır, yani $4$ alt nesne vardır.
2. Hayır. Her $\mathbb{Z}/2 \to \mathbb{Z}$ homomorfizması sıfırdır, çünkü $\mathbb{Z}$'de mertebesi $2$ olan eleman yoktur. Bu yüzden birim homomorfizmayı sıfır homomorfizmadan ayıran bir $h \colon \mathbb{Z}/2 \to \mathbb{Z}$ yoktur.
3. $\mathcal{A}$ iyi kuvvetli olduğu için $I$ indis kümesi bir kümedir. Diyagramın nesneleri $A_i$ ve $P$, okları $m_i$'dir, yani küçük bir kategori ile indislenir.
:::

::: answer chk:aft-representable
1. $\mathbb{Z}/2$ grubu, evrensel eleman $1$ ile: bir $\mathbb{Z}/2 \to G$ homomorfizması, $a^2 = 1$ olan bir $a$ elemanıdır.
2. Evet. Bir $\{0, 1\} \to X$ fonksiyonu bir nokta ikilisidir, bu yüzden $X \times X \cong \mathsf{Set}(\{0, 1\}, X)$ olur ve bu $X$'te doğaldır. $\{0, 1\}$ kümesi onu temsil eder ve funktör @thm:lim-hom-preserves gereğince limitleri korur.
3. Çarpımları korumaz. $\mathbb{Z}/2 \times \mathbb{Z}/2$ içinde $(1, 0)$ elemanının mertebesi $2$'dir ama bu, mertebesi $2$ olan iki elemandan oluşan bir ikili değildir.
:::

## Alıştırmalar

::: solution exr:aft-grp-weakly-initial
$f \colon \{a\} \to H$ olsun ve $f(a) = h$ olsun. $\langle h \rangle$ alt grubu devirlidir, bu yüzden $\mathbb{Z}/n$'den ya da $\mathbb{Z}$'den $\langle h \rangle$'ye $\varphi(1) = h$ olan bir $\varphi$ izomorfizması vardır. O zaman $f$, önce $a \mapsto 1$, ardından $\varphi$ ve $H$'ye içerme homomorfizması olarak çarpanlarına ayrılır. İkililer sayılabilir bir küme oluşturur, bu yüzden bir çözüm kümesidir. $(\mathbb{Z}, 1)$ ikilisi başlangıç nesnesidir: her $(H, h)$ için $k \mapsto h^k$ homomorfizması, $1 \mapsto h$ olan tek homomorfizmadır.
:::

::: solution exr:aft-subobjects-count
$\mathbb{Z}/12$'nin alt nesneleri alt gruplarıdır. Devirli bir grubun mertebesinin her böleni için tek bir alt grubu vardır, bu yüzden $6$ alt nesne vardır: mertebeleri $1, 2, 3, 4, 6, 12$ olan alt gruplar.

$2$ noktalı aşikâr topolojili $X$ uzayı için bir alt nesne, alt uzay topolojisini içeren bir topolojiyle verilmiş bir $A$ alt kümesidir. Alt uzay topolojisi aşikârdır. Boş kümenin $1$ topolojisi, $2$ tek elemanlı kümenin her birinin $1$ topolojisi, $X$'in kendisinin ise $4$ topolojisi vardır: aşikâr, ayrık ve iki Sierpiński topolojisi. Böylece $7$ alt nesne vardır.
:::

::: solution exr:aft-interval-coseparator
$h(z) = (1 + \operatorname{Re} z)/2$ olsun. O zaman $h(1) = 1$ ve $h(i) = 1/2$ olur. İkinci kısım için $f, g \colon \{\ast\} \to [0, 1]$ değerleri $0$ ve $1$ olan dönüşümler olsun. $[0, 1]$ bağlantılı olduğu için her sürekli $h \colon [0, 1] \to \{0, 1\}$ sabittir. Bu yüzden $h \circ f = h \circ g$ olur ve $\{0, 1\}$ koayırıcı değildir.
:::

::: solution exr:aft-complete-lattice
$G$ fonksiyonu en büyük alt sınırları korur: ancak ve ancak $0 \in A$ ve $0 \in B$ ise $G(A \cap B) = 1$ olur; boş ailenin en büyük alt sınırı olan $\{0, 1\}$ ise $P$'nin en büyük elemanı $1$'e gider. Sol eşleniği $F(0) = \varnothing$ ve $F(1) = \{0\}$ ile verilir. Bunlar virgül kategorilerindeki en küçük kümelerdir: ancak ve ancak $1 \le G(A)$ ise $\{0\} \subseteq A$ olur.

$G'$ fonksiyonu onları korumaz: $G'(\{0\} \cap \{1\}) = G'(\varnothing) = 0$ ama $G'(\{0\}) = G'(\{1\}) = 1$ olur. @alg:aft-poset algoritmasında $x = 1$ için virgül kategorisi boş olmayan alt kümelerin kümesidir. Onun en büyük alt sınırı $\varnothing$'dir ve $1 \not\le G'(\varnothing)$ olduğu için algoritma adım 4'te durur.
:::

::: solution exr:aft-initial-limit
$1_{\mathcal{C}}$ üzerinde bir $(L, p)$ konisinin her $X$ için bir $p_X \colon L \to X$ bacağı vardır ve her $f \colon Y \to X$ için $f \circ p_Y = p_X$ olur.

$I$ bir başlangıç nesnesi olsun ve $p_X$, tek $I \to X$ morfizması olsun. Koni koşulu teklikten gelir. $(T, t)$ bir koni olsun. $p_X \colon I \to X$ için koni koşulu $p_X \circ t_I = t_X$ verir, bu yüzden $t_I$ bir koni morfizmasıdır. $u \colon T \to I$ başka bir koni morfizması ise $p_I = 1_I$ olduğundan $u = p_I \circ u = t_I$ olur. Böylece $(I, p)$ bir limittir.

Tersine, $(L, p)$ bir limit olsun. $f = p_X \colon L \to X$ için koni koşulu her $X$ için $p_X \circ p_L = p_X$ verir. Bu yüzden $p_L$ ve $1_L$, $(L, p)$'den kendisine iki koni morfizmasıdır ve $p_L = 1_L$ olur. Şimdi $f \colon L \to X$ herhangi bir morfizma olsun. Koni koşulu $f = f \circ p_L = p_X$ verir. Yani $p_X$ tek $L \to X$ morfizmasıdır ve $L$ bir başlangıç nesnesidir.
:::

::: solution exr:aft-free-ring
$\kappa = \max(|T|, \aleph_0)$ olsun. $T$'nin ürettiği alt halkanın her elemanı, $t_i \in T$ olmak üzere $\pm t_1 \cdots t_n$ biçimindeki terimlerin sonlu bir toplamıdır. @prop:aft-size-bound içindeki gibi, @thm:crd-hessenberg ve @thm:crd-union-bound gereğince en çok $\kappa$ böyle terim ve bunların en çok $\kappa$ sonlu toplamı vardır.

$\mathsf{CRing}$ kategorisi tamdır: çarpımlar her koordinatta alınır ve $f, g \colon R \to R'$ homomorfizmalarının eşitleyicisi $\{ r : f(r) = g(r) \}$ alt halkasıdır. Unutkan funktör bu çarpımları ve eşitleyicileri, dolayısıyla bütün limitleri korur. Bir $S \to R$ fonksiyonu, görüntüsünün ürettiği alt halkadan geçer ve büyüklüğü $\max(|S|, \aleph_0)$ olan bir kümenin alt kümeleri üzerindeki halkalar bir çözüm kümesi verir. Böylece unutkan funktörün bir sol eşleniği vardır. @thm:adj-unique gereğince bu sol eşlenik $S$'yi, aynı evrensel özelliğe sahip olan $\mathbb{Z}[S]$ polinom halkasına gönderir.
:::

::: solution exr:aft-monoid-complete
$\ast$ nesnesinin bir $I$ kümesiyle indislenen kopyalarının çarpımı, $i \in I$ için $p_i$ izdüşümleri olan ve $m \mapsto (p_i \circ m)_i$ fonksiyonu bir $M \to M^I$ birebir örten fonksiyonu olacak biçimde bir $M$ morfizma kümesidir. $|M| \ge 2$ olan sonlu $M$ ve $|I| = 2$ için bu $|M| = |M|^2$ verirdi, bu olmaz. Sonsuz $M$ ve $|I| = |M|$ için $|M| = |M|^{|M|} \ge 2^{|M|}$ verirdi ve bu @thm:cantor-power-set ile çelişir. Her iki durumda da $M$ tam değildir. @thm:aft-freyd-preorder de bunu öngörür, çünkü $M$ küçüktür ve bir ön sıralama değildir.
:::

::: solution exr:aft-ab-solution-set
$\Sigma$ içindeki bir ikili, $(\mathbb{Z}, a \mapsto 1)$'in, $\mathbb{Z}$'nin elemanları birebir örten bir fonksiyonla $\mathbb{N}$'ye taşınmış bir kopyası $(H_0, f_0)$'dır. $p(a)$'nın $(H_0, f_0)$ indisindeki bileşeninin mertebesi sonsuzdur. Bu yüzden $p(a)$'nın mertebesi sonsuzdur ve $n \mapsto n \, p(a)$, bir $\mathbb{Z} \to \langle p(a) \rangle$ izomorfizmasıdır. Bu, @thm:adj-unique ile uyumludur, çünkü $(\mathbb{Z}, 1)$, bir eleman üzerindeki serbest Abel grubudur.
:::

::: solution exr:aft-chaus-epi
$f$ örten olmasın ve $y \in L \setminus f(K)$ olsun. $f(K)$ kümesi kompakttır, bu yüzden kapalıdır (@thm:tcpt-compact-closed). $L$ normal olduğu için Urysohn lemması, $f(K)$ üzerinde $h = 0$ ve $h(y) = 1$ olan bir $h \colon L \to [0, 1]$ verir. $k$, sabit $0$ dönüşümü olsun. O zaman $h \circ f = k \circ f$ olur ama $h \ne k$ olur. Bu bir çelişkidir.
:::

::: solution exr:aft-commuting-pairs
$ab = ba$ bağıntısı, bir çarpımda ya da bir alt grupta, ancak ve ancak her çarpanda ya da bütün grupta sağlanıyorsa sağlanır. Bu yüzden $H$ çarpımları ve eşitleyicileri, dolayısıyla bütün limitleri korur. Bir $(a, b)$ ikilisi, sayılabilir $\langle a, b \rangle$ alt grubunda yer alır, bu yüzden $\mathbb{N}$'nin alt kümeleri üzerindeki gruplarda birbiriyle değişen ikililer, @thm:aft-representable içindeki kümeyi verir. Böylece $H$ temsil edilebilirdir. Temsil eden grup $\mathbb{Z}^2$'dir ve evrensel eleman $(e_1, e_2)$'dir: birbiriyle değişen $a$ ve $b$ için $(m, n) \mapsto a^m b^n$ homomorfizması, $e_1 \mapsto a$ ve $e_2 \mapsto b$ olan tek homomorfizmadır.
:::

::: solution exr:aft-weakly-terminal
Bir $W$ kümesi $\mathcal{C}$ içinde zayıf son ise $\mathcal{C}^{\mathrm{op}}$ içinde zayıf başlangıçtır ve $\mathcal{C}^{\mathrm{op}}$ tam ise $\mathcal{C}$ kotamdır. Bu yüzden $\mathcal{C}^{\mathrm{op}}$ için @thm:aft-initial dual önermeyi verir. @thm:aft-general teoreminin duali şöyledir: $\mathcal{C}$ kotam ve $F \colon \mathcal{C} \to \mathcal{D}$ bir funktör olsun. O zaman $F$'nin bir sağ eşleniği, ancak ve ancak $F$ kolimitleri koruyorsa ve $\mathcal{D}$'nin her $Y$ nesnesi için, her $g \colon F(X) \to Y$ morfizmasının bir $i$ ve bir $h$ için $g = g_i \circ F(h)$ biçiminde çarpanlarına ayrıldığı bir $g_i \colon F(A_i) \to Y$ morfizmaları kümesi varsa vardır.

$U \colon \mathsf{Top} \to \mathsf{Set}$ için $\mathsf{Top}$ kotamdır ve @thm:lim-top gereğince $U$ kolimitleri korur. $g \colon U(X) \to S$ olsun. $g(X)$ kümesine $g$'nin varış topolojisini verin. O zaman $g$, sürekli bir $X \to g(X)$ dönüşümünün ardından $g(X) \to S$ içerme fonksiyonunun uygulanmasıdır. Böylece $S$'nin alt kümeleri üzerindeki uzaylar, içermeleriyle birlikte dual çözüm kümesini oluşturur. Sağ eşlenik $S$'yi aşikâr topolojili $S$'ye gönderir, çünkü aşikâr bir uzaya giden her fonksiyon süreklidir.
:::

::: solution exr:aft-small-cocomplete
$\mathcal{C}$ küçük ve kotam ise $\mathcal{C}^{\mathrm{op}}$ küçük ve tamdır, dolayısıyla @thm:aft-freyd-preorder gereğince bir ön sıralamadır. O zaman $\mathcal{C}$ bir ön sıralamadır.

Tam ya da kotam olan küçük bir kategori bir ön sıralamadır. Bir ön sıralamada limitler en büyük alt sınırlar, kolimitler en küçük üst sınırlardır. Her alt kümenin bir en büyük alt sınırı varsa, $S$'nin üst sınırlarının en büyük alt sınırı $S$'nin en küçük üst sınırıdır ve tersi de doğrudur. Bu yüzden tam ve kotam aynıdır. İzomorf nesneleri özdeşleştirirseniz denk bir kısmi sıralı küme elde edersiniz. Bu, @prop:lim-complete-lattice gereğince tam bir kafestir.
:::

::: solution exr:aft-haus-reflective
Hausdorff uzaylarının bir çarpımı Hausdorff'tur (@prop:aft-compact-complete ispatındaki gibi) ve bir Hausdorff uzayının alt uzayı Hausdorff'tur. Bu yüzden Hausdorff uzaylarının $\mathsf{Top}$'taki çarpımları ve eşitleyicileri $\mathsf{Haus}$ içinde yer alır. @thm:lim-products-equalizers gereğince $\mathsf{Haus}$ tamdır ve içerme funktörü limitleri korur. Bir Hausdorff uzayına giden $f \colon X \to Y$ dönüşümü, alt uzay topolojili $f(X)$'ten geçer. Bu, en çok $|X|$ noktalı bir Hausdorff uzayıdır. Böylece $X$'in alt kümeleri üzerindeki Hausdorff uzayları bir çözüm kümesi verir ve @thm:aft-general uygulanır.

Orijinleri $0'$ ve $0''$ olan iki orijinli $L$ doğrusu için $q \colon L \to \mathbb{R}$ bu ikisini özdeşleştirsin. $f \colon L \to Y$ olsun ve $Y$ Hausdorff olsun. $1/n$ dizisi hem $0'$'e hem $0''$'e yakınsar, bu yüzden $f(1/n)$ hem $f(0')$'ye hem $f(0'')$'ye yakınsar. Bir Hausdorff uzayında limitler tektir, dolayısıyla $f(0') = f(0'')$ olur ve $f = \bar f \circ q$ eşitliğini sağlayan tek bir $\bar f$ fonksiyonu vardır. $q$ bir bölüm dönüşümüdür, bu yüzden $\bar f$ süreklidir. Böylece $L$'nin yansıması $\mathbb{R}$'dir.
:::

::: solution exr:aft-ab-coseparator
$a$'nın mertebesi $n$ ise $a$'yı $1/n$'ye gönderin. Mertebesi sonsuz ise $a$'yı $1/2$'ye gönderin. Bu, $\varphi(a) \ne 0$ olan bir $\varphi \colon \langle a \rangle \to \mathbb{Q}/\mathbb{Z}$ verir. $B \supseteq \langle a \rangle$ alt grubu ve $\varphi$'nin bir $\psi$ genişlemesinden oluşan $(B, \psi)$ ikililerini genişlemeye göre sıralayın. Bir zincirin birleşimi üst sınırdır, bu yüzden Zorn lemması maksimal bir $(B, \psi)$ ikilisi verir.

$x \in A \setminus B$ olsun. $k \ge 1$ için hiçbir $k x$ katı $B$'de değilse $\psi$'yi $\psi(b + kx) = \psi(b)$ ile genişletin. Aksi hâlde $n x \in B$ olan en küçük $n \ge 1$ sayısını alın, $n c = \psi(n x)$ olan bir $c$ seçin ve $\psi(b + kx) = \psi(b) + k c$ tanımlayın. $b + kx = b' + k'x$ ise $(k - k') x \in B$ olur, yani $n$, $k - k'$'yi böler. O zaman $\psi(b' - b) = \psi((k - k') x) = ((k - k')/n) \, n c = (k - k') c$ olur ve genişleme iyi tanımlıdır. İki durum da maksimallikle çelişir, bu yüzden $B = A$ olur.

Şimdi $f \ne g \colon X \to A$ olsun ve $a = f(y) - g(y) \ne 0$ olsun. $\varphi$'nin $\psi$ genişlemesi için $\psi(f(y)) - \psi(g(y)) = \psi(a) \ne 0$ olur. Böylece $\mathbb{Q}/\mathbb{Z}$ bir koayırıcıdır. $\mathsf{Ab}$ kategorisi tamdır, alt nesneleri alt grupları olduğu için iyi kuvvetlidir ve unutkan funktörü limitleri korur. Bu yüzden @thm:aft-special bir sol eşlenik verir.
:::

::: solution exr:aft-cocomplete
$\mathcal{A}^J$'nin limitleri $J$'nin her nesnesinde hesaplanır, çünkü bir funktör diyagramı üzerindeki koni, her $j$'de bir tane olmak üzere bir koni ailesidir. Bu yüzden $\mathcal{A}^J$ tamdır. Her $j$ için $\Delta(L)(j) = L$ olduğundan $\Delta$ bir limiti bir limit ailesine gönderir, yani limitleri korur. @thm:aft-special gereğince $\Delta$'nın bir sol eşleniği $\operatorname{colim}$ vardır. $\mathcal{A}(\operatorname{colim} D, X) \cong \mathcal{A}^J(D, \Delta X)$ birebir örten fonksiyonu, $\operatorname{colim} D$'nin $D$'nin bir kolimiti olduğunu söyler. Bu yüzden $\mathcal{A}$ kotamdır.

Koayırıcısı $[0, 1]$ olan $\mathsf{CHaus}$ için bütün kolimitler vardır. Noktaların bir $I$ kümesiyle indislenen koçarpımı, $\mathsf{CHaus}(K, Y) \cong Y^I$ olan bir $K$ nesnesidir. $I \to Y$ fonksiyonları ayrık $I$ uzayından giden sürekli dönüşümlerdir, bu yüzden $K = \beta I$ olur. Sonsuz $I$ için bu, $\mathsf{Top}$'taki $I$ koçarpımı değildir, çünkü o kompakt değildir.
:::

::: solution exr:aft-regular-open
$C_n = \{x : x_n = 1\}$ olsun. Bir temel açık küme sonlu sayıda koordinatı sabitler, bu yüzden $C_n$ kümelerinin ve tümleyenlerinin sonlu bir kesişimidir. Bunların her biri hem açık hem kapalıdır, dolayısıyla regülerdir. $\operatorname{RO}(C)$ içinde iki regüler açık kümenin en büyük alt sınırı kesişimleridir ve hem açık hem kapalı bir kümenin tümleyeni küme tümleyenidir. Bu yüzden her temel açık küme, $C_n$'lerin ürettiği tam alt cebirin içindedir. Bir regüler açık $V$ kümesi, içindeki temel açık kümelerin birleşimidir, yani onların en küçük üst sınırıdır. Bu, bu birleşimin kapanışının içidir. Böylece $C_n$'ler üretir.

Sayılabilir sayıda temel açık küme vardır ve her regüler açık küme, içindeki temel açık kümelerle belirlenir. Bu yüzden $|\operatorname{RO}(C)| \le 2^{\aleph_0}$ olur. Diğer sınır için $D_n$, $x_0 = \dots = x_{n-1} = 0$ ve $x_n = 1$ olan $x$'lerin temel açık kümesi olsun. Bu kümeler hem açık hem kapalıdır ve ikişer ikişer ayrıktır. $A \subseteq \mathbb{N}$ için $V_A$, $n \in A$ olan $D_n$'lerin en küçük üst sınırı olsun. $D_m$ hem açık hem kapalı ve diğer $D_n$'lerden ayrık olduğu için $V_A \cap D_m$, $m \in A$ ise $D_m$, değilse boştur. Böylece $A \mapsto V_A$ birebirdir ve $|\operatorname{RO}(C)| = 2^{\aleph_0}$ olur.

$\mathbb{N}$ üzerinde serbest bir tam Boole cebiri, @sec:aft-question kısmındaki gibi $\operatorname{RO}(C)$ üzerine örten bir homomorfizması olurdu, bu yüzden en az $2^{\aleph_0}$ elemanı olurdu. Bu bir çelişki değildir. @thm:aft-gaifman-hales her büyüklükte, sayılabilir bir küme tarafından üretilen tam Boole cebirleri verir ve serbest bir cebirin hepsi üzerine örten homomorfizmaları olurdu.
:::

::: solution exr:aft-compute
1. $Q$ için bölenler $1, 2, 3, 4, 6, 12$, $P$ için $1, 2, 3, 6$'dır. Fonksiyon $G = (1, 2, 3, 2, 6, 6)$'dır. Bölünebilirlikle en büyük alt sınır en büyük ortak bölendir ve $\gcd(\gcd(a, b), 6) = \gcd(\gcd(a, 6), \gcd(b, 6))$ olur. Boş ailenin en büyük alt sınırı olan $12$, $P$'nin en büyük elemanı $6$'ya gider. Bu yüzden `PreservesMeets` doğru döndürür. Programlar bir kısmi sıralı kümenin elemanlarını bu listedeki $0, 1, \dots$ indisleriyle saklar, yani $G$'yi $(0, 1, 2, 1, 3, 3)$ olarak tutar.
2. $x \mid 6$ için $x$, ancak ve ancak $y$'yi bölüyorsa $\gcd(y, 6)$'yı böler. Bu yüzden $x$'in virgül kategorisi $Q$ içindeki $x$'in katlarının kümesidir ve onun en büyük alt sınırı $x$'tir. Böylece $F(x) = x$ olur, yani $P$'nin $Q$ içine içerme fonksiyonudur. Programların indislerinde hem `LeftAdjoint` hem `galois.LeftAdjoint` $(0, 1, 2, 4)$ döndürür.
3. İlk liste $S_4$'ün $17$ devirli alt grubunu içerir: aşikâr grup, mertebesi $2$ olan $9$, mertebesi $3$ olan $4$ ve mertebesi $4$ olan $3$ alt grup. İkinci liste, her biri iki elemanla üretildiği için $S_4$'ün $30$ alt grubunun hepsini içerir. $576$ fonksiyondan $216$'sı $S_4$'ü üretir.
:::

::: solution exr:aft-lean
İlk önerme genel eşlenik funktör teoremidir. İkincisi onun karşıtıdır ve birimi tek elemanlı bir çözüm kümesi olarak alır:

```lean
import Mathlib.CategoryTheory.Adjunction.AdjointFunctorTheorems
open CategoryTheory Limits

universe v u u'

example {C : Type u} [Category.{v} C] {D : Type u'} [Category.{v} D]
    [HasLimits D] (G : D ⥤ C) [PreservesLimits G]
    (hG : SolutionSetCondition.{v} G) : G.IsRightAdjoint :=
  isRightAdjoint_of_preservesLimits_of_solutionSetCondition G hG

example {C : Type u} [Category.{v} C] {D : Type u'} [Category.{v} D]
    (G : D ⥤ C) [G.IsRightAdjoint] : SolutionSetCondition.{v} G :=
  solutionSetCondition_of_isRightAdjoint G
```

Teorem ayrıca `LocallySmall.{v} D` ister. Lean bunu `locallySmall_self` örneği olarak bulur, çünkü `D`'nin morfizmaları `Type v` içindedir.
:::
