---
title: "Çözümler"
source: content/A7-commutative-algebra/04-primary-decomposition/solutions.md
source_hash: "481a2689"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pdec-opening
1. $x^2 y^5 = x \cdot x y^5 \in (x)$ ve $x^2 y^5 \in (x^2) \subseteq (x^2, y)$ olur. $(x^2, xy)$ içinde $y^5 \cdot x^2$'dir.
2. $y = -3x$ koyun. $(x^2, y + 3x)$'in her elemanı $x^2$'nin bir katı hâline gelir, $x$ ise $x$ olarak kalır.
3. Hayır. $xy$ tek terimlisi $(x^2, xy)$ içindedir, ama ne $x^2$ ne de $y^2$ onu böler, dolayısıyla $xy \notin (x^2, y^2)$ olur.
:::

::: answer chk:pdec-primary
1. Evet. Radikali $(x, y)$ maksimaldir, dolayısıyla @prop:pdec-maximal-radical uygulanır.
2. $((x^2, y) : x)$, $x$'i ve $y$'yi içerir, $x \notin (x^2, y)$ olduğundan $1$'i içermez. $(x, y)$ maksimal olduğundan ideal bölümü $(x, y)$'dir. Sonra, $y + 1 \notin (x, y)$, dolayısıyla @lem:pdec-colon-primary lemmasının 3. maddesi gereğince $((x^2, y) : y + 1) = (x^2, y)$ olur.
3. Hayır. $(4, 2x)$ ideali, $4 \mid f(0)$ olan ve öteki bütün katsayıları çift sayı olan $f$'lerden oluşur. Demek ki $2 \cdot x \in (4, 2x)$ ve $2 \notin (4, 2x)$ olur, hiçbir $x^n$ ise onun içinde değildir.
:::

::: answer chk:pdec-first-uniqueness
1. Hayır. $(6)$ ideali primer değildir, çünkü $2 \cdot 3 \in (6)$ olur, oysa $2 \notin (6)$'dır ve $3$'ün hiçbir kuvveti $(6)$ içinde değildir. Bir primer ayrışım $(12) = (4) \cap (3)$'tür.
2. @eq:pdec-monomial-colon gereğince $((x^3, y) : x^2) = (x, y)$ olur. Maksimaldir, dolayısıyla kendi radikalidir.
3. $(x^2, y)$ de $(x^2, y + x)$ de $x^2$'yi, $xy = x(y + x) - x^2$'yi ve $y^2 = (y + x)(y - x) + x^2$'yi, dolayısıyla $(x, y)^2$'yi içerir. $(x, y)^2$ modülünde bunlar, $x$ ile $y$'nin düzleminde $y$'nin ve $y + x$'in gerdiği doğrulardır ve kesişimleri $0$'dır. Demek ki kesişimleri $(x, y)^2$'dir ve minimal biçim $(x) \cap (x, y)^2$'dir.
:::

::: answer chk:pdec-associated
1. $4$'ün sınıfının sıfırlayanı $(2)$ olduğundan ve $(8)$, $(2)$-primer olduğundan $\operatorname{Ass} \mathbb{Z}/8 = \{(2)\}$ olur. $\mathbb{Z} \oplus \mathbb{Z}/6$ için, @prop:pdec-ass-exact önermesinin 1. maddesini $0 \to \mathbb{Z} \to \mathbb{Z} \oplus \mathbb{Z}/6 \to \mathbb{Z}/6 \to 0$ dizisine uygulamak kümeyi $\{(0), (2), (3)\}$ ile sınırlar. $(1, 0)$, $(0, 3)$ ve $(0, 2)$ elemanlarının sıfırlayanları bunlardır, dolayısıyla $\operatorname{Ass} = \{(0), (2), (3)\}$ olur.
2. $1$, $x$ ve $b \ge 1$ için $y^b$ sınıfları $k[x, y]/(x^2, xy)$'nin bir tabanını oluşturur. $g(0) = 0$ olmak üzere $f = c + c' x + g(y)$ olsun. O zaman $xf \equiv cx$ ve $yf \equiv cy + y g(y)$, dolayısıyla $(x, y) f \subseteq I$ olması $c = 0$ ve $g = 0$ olmasını zorunlu kılar. Sınıflar, $c' \neq 0$ olan $c' x$'lerdir.
3. Hayır. @thm:pdec-zero-divisors ve @ex:pdec-ass-xy gereğince sıfır bölenler $(x) \cup (x, y) = (x, y)$'nin elemanlarının sınıflarıdır ve $1 + x \notin (x, y)$ olur.
:::

::: answer chk:pdec-embedded
1. $(x^2, xy)$ için $(x)$ asalı yalıtılmıştır, $(x, y)$ ise gömülüdür. $(xy) = (x) \cap (y)$ için, hiçbiri ötekini içermediğinden $(x)$ de $(y)$ de yalıtılmıştır.
2. Burada $y \notin (x)$ ve $y \cdot x^2 \in I$, dolayısıyla $x^2$ bileşenin içindedir. Tersine, $x \nmid s$ olmak üzere $sa \in I \subseteq (x^2)$ ise $x$ asal olduğundan $x^2 \mid a$ olur. Demek ki bileşen $(x^2)$'dir ve gerçekten $(x^3, x^2 y) = (x^2) \cap (x^3, y)$ olur.
3. $(12) = (4) \cap (3)$'ün radikalleri $(2)$ ve $(3)$'tür. Bunlar maksimal ve birbirinden farklıdır, dolayısıyla hiçbiri ötekini içermez.
:::

::: answer chk:pdec-modules
1. Bölüm modülleri $\mathbb{Z}^2/(2\mathbb{Z} \oplus \mathbb{Z}) \cong \mathbb{Z}/2$ ve $\mathbb{Z}^2/(\mathbb{Z} \oplus 3\mathbb{Z}) \cong \mathbb{Z}/3$'tür. $\mathbb{Z}/p$ içinde her sıfır bölen $(p)$'nin içindedir ve modülü sıfırlar, dolayısıyla parçalar $(2)$-primer ve $(3)$-primerdir. Hiçbiri ötekini içermez ve @cor:pdec-modules gereğince $\operatorname{Ass}(\mathbb{Z}^2/(2\mathbb{Z} \oplus 3\mathbb{Z})) = \{(2), (3)\}$ olur.
2. $\mathbb{Z}/4$'ün alt modülleri $0 \subseteq (2) \subseteq \mathbb{Z}/4$'tür; bu bir zincirdir, dolayısıyla sıfırdan farklı iki alt modülün kesişimi en az $(2)$'dir ve $0$ indirgenemezdir. $\mathbb{Z}/6$ içinde $0 = (2) \cap (3)$, dolayısıyla $0$ indirgenemez değildir.
3. $M/\mathbb{Z}(a, 1)$ içinde $(0, 1) \equiv -a (1, 0)$ olur, dolayısıyla $(1, 0)$'ın sınıfı bir üreteçtir ve mertebesi $2a$'dır. Demek ki $M/\mathbb{Z}(a, 1) \cong \mathbb{Z}/2a$ olur ve parça ancak ve ancak $2a$ bir asal kuvveti ise, yani $a$, $2$'nin bir kuvveti ise primerdir. Kesişim her $a$ için $0$'dır, çünkü $n(a, 1) = (na, \bar n)$ için yalnızca $n = 0$ olduğunda $na = 0$ olur. Hiçbir parça ötekini içermez. Demek ki yanıt, $j \ge 0$ olmak üzere $a = 2^j$'dir.
:::

::: answer chk:pdec-computing
1. $x^2 y$'yi $u = x^2$ ve $v = y$ ile ayırın. Yapraklar $(x^2 y, y^2, x^2) = (x^2, y^2)$ ve $(x^2 y, y^2, y) = (y)$'dir, dolayısıyla $(x^2 y, y^2) = (y) \cap (x^2, y^2)$ olur.
2. Radikaller $(y)$ ve $(x, y)$'dir, dolayısıyla $\operatorname{Ass} = \{(y), (x, y)\}$ olur ve $(x, y)$ gömülüdür.
3. $I = 0$ için sol taraf $(x^2)$, sağ taraf ise $(x) \cap (x) = (x)$'tir. $u \mid w$ ve $v \mid w$'nun $uv \mid w$ vermesi için ispatta $u$ ile $v$'nin ortak değişkeni olmaması gerekir.
:::

## Alıştırmalar

::: solution exr:pdec-integers
$\mathbb{Z}$ içinde $(12) = (4) \cap (3)$ olur. $(4)$ ideali $(2)$-primerdir ve $(3)$ asaldır, radikaller farklıdır ve hiçbir ideal ötekini içermez. $k[x]$ içinde $x^3 - x^2 = x^2 (x - 1)$ olur. $1 = x^2 - (x + 1)(x - 1)$ olduğundan $(x^2)$ ve $(x - 1)$ idealleri aralarında asaldır, dolayısıyla kesişimleri çarpımları olan $(x^3 - x^2)$'dir. $(x^2)$ ideali @prop:pdec-maximal-radical gereğince $(x)$-primerdir ve $(x - 1)$ asaldır. İki halkada da radikaller birbirinden farklı maksimal ideallerdir, dolayısıyla hiçbiri gömülü değildir.
:::

::: solution exr:pdec-ass-z12
$a$'nın sınıfının sıfırlayanı $(12 / \gcd(12, a))$'dır. Bu, $a = 0$ için $\mathbb{Z}$, sonra $a = 1, 5, 7, 11$ için $(12)$, sonra $a = 2, 10$ için $(6)$, sonra $a = 3, 9$ için $(4)$, sonra $a = 4, 8$ için $(3)$ ve $a = 6$ için $(2)$ verir. Asallar $(2)$ ve $(3)$'tür. Genel olarak $a$'nın sınıfının sıfırlayanı $(n / \gcd(n, a))$'dır. Bu, ancak ve ancak $n/\gcd(n, a) = p$ ise bir $(p)$ asalıdır; bu $p \mid n$ olmasını zorunlu kılar ve $p \mid n$ için $n/p$'nin sınıfı işe yarar.
:::

::: solution exr:pdec-not-power
$(x^2, y)$'nin radikali $x$'i ve $y$'yi içerir ve $(x^2, y) \subseteq (x, y)$ olur, dolayısıyla radikal, $(x, y)$ maksimal idealidir. Demek ki $(x^2, y)$, @prop:pdec-maximal-radical gereğince primerdir. $\mathfrak{p}$ asal olmak üzere $(x^2, y) = \mathfrak{p}^n$ ise $\mathfrak{p} = \operatorname{rad}(\mathfrak{p}^n) = (x, y)$ olur. $n = 1$ için bu, $x \notin (x^2, y)$ olduğundan geçersizdir. $n \ge 2$ için, her teriminin derecesi en az $2$ olan $(x, y)^2$ içinde $y$ bulunmadığından, yani $y \notin (x, y)^2$ olduğundan geçersizdir.
:::

::: solution exr:pdec-maximal-radical
1. $B$'nin tam olarak bir asalı, $\mathfrak{n}$ olsun. Bu, @cor:prsp-radical-primes gereğince nilradikaldir ve biricik maksimal idealdir. $\mathfrak{n}$'nin dışındaki bir eleman hiçbir maksimal idealin içinde değildir, dolayısıyla tersinirdir.
2. $A/\mathfrak{q}$'nun asalları, $\mathfrak{p} \supseteq \mathfrak{q}$ olmak üzere $\mathfrak{p}/\mathfrak{q}$'lardır ve böyle her $\mathfrak{p}$, $\operatorname{rad}(\mathfrak{q}) = \mathfrak{m}$'yi içerir, dolayısıyla $\mathfrak{m}$'ye eşittir. 1. madde gereğince $A/\mathfrak{q}$'nun, tersinir olmayan bir sıfır böleni nilpotenttir. $\mathbb{Z}[x]$ içinde $\mathbb{Z}[x]/(p, x) \cong \mathbb{F}_p$, dolayısıyla $(p, x)$ maksimaldir. $(p^n, x)$'i içerir ve üreteçlerinin $(p^n, x)$ içinde kuvvetleri vardır, dolayısıyla radikaldir.
3. $a \notin (x^2)$ olmak üzere $ab \in (x^2)$ olsun. $x \nmid b$ ise, $k[x, y]$ faktöriyel halkasında $x$ asal olduğundan $x^2 \mid a$ olur. Demek ki $x \mid b$ ve $b^2 \in (x^2)$ olur. $(x)$ radikali asaldır ve kesin olarak $(x, y)$'nin içindedir.
:::

::: solution exr:pdec-power-not-primary
1. $z^2 = xy$ bağıntısı her tek terimliyi bir $x^a y^b$'ye ya da $x^a y^b z$'ye indirger, dolayısıyla bu sınıflar $A$'yı gerer. Sıfırdan farklı bir $(xy - z^2) G$ katının $z$'ye göre derecesi en az $2$'dir, dolayısıyla $z$'ye göre derecesi en çok $1$ olan sıfırdan farklı hiçbir bileşim $(xy - z^2)$ içinde değildir. Bağıntı homojendir, dolayısıyla $A$ dereceye göre derecelidir ve derecesi $1$ olan kısmın tabanı $x, y, z$'dir. $\mathfrak{p}^2 = (x^2, xz, z^2)$ ideali $2$. derecede üretilir, dolayısıyla derecesi en az $2$ olan kısımların içindedir ve $x \notin \mathfrak{p}^2$ olur.
2. $A/\mathfrak{p} = k[x, y, z]/(x, z, xy - z^2) = k[x, y, z]/(x, z) \cong k[y]$ ve $A/(x) = k[x, y, z]/(x, z^2) \cong k[y, z]/(z^2)$ olur.
3. İspattaki gibi, $f \neq 0$ olan bir $f + zg$ elemanı sıfır bölen değildir. Demek ki her sıfır bölen $(z)$'nin içindedir ve $z^2 = 0$ olduğundan nilpotenttir. Demek ki $(x)$ primerdir ve radikali, $(z)$'nin ters görüntüsü olan $(x, z) = \mathfrak{p}$'dir.
:::

::: solution exr:pdec-staircase
1. Bir tek terimli, her birinin bir üreteci onu böldüğünde, dolayısıyla bu üreteçlerin en küçük ortak katı onu böldüğünde $(x^2, y) \cap (x, y^3)$ içindedir. Çiftlerin en küçük ortak katları $x^2$, $x^2 y^3$, $xy$ ve $y^3$'ü verir, dolayısıyla kesişim $(x^2, xy, y^3) = I$'dır. Sonra, $J$, $A/J$'nin idealleri bir zincir oluşturacak biçimde bir ideal olsun. $J = J_1 \cap J_2$ ise $J_1 / J$ ve $J_2 / J$ karşılaştırılabilirdir, dolayısıyla $J$, $J_1$ ile $J_2$'nin küçük olanıdır. Şimdi $A/(x^2, y) \cong k[x]/(x^2)$ ve $A/(x, y^3) \cong k[y]/(y^3)$ olur ve bunların idealleri @exr:nart-chain gereğince zincir oluşturur.
2. $K = (x + y^2, y^3)$ koyun. O zaman $x \mapsto -y^2$ ile $A/K \cong k[y]/(y^3)$ olur, dolayısıyla $K$ 1. madde gereğince indirgenemezdir. $K$ modülünde $x^2 \equiv y^4 \equiv 0$ ve $xy \equiv -y^3 \equiv 0$ olur, dolayısıyla $J = (x^2, y)$ ile $I \subseteq J \cap K$ olur. Eşitlik için $k$ üzerindeki boyutları karşılaştırın. $J + K = (x, y)$ olmak üzere $0 \to A/(J \cap K) \to A/J \oplus A/K \to A/(J + K) \to 0$ tam dizisi $\dim_k A/(J \cap K) = 2 + 3 - 1 = 4$ verir. $A/I$'nın tabanı ise $1, x, y, y^2$'dir. Demek ki $I = J \cap K$ olur.
3. $I$ ideali $(x, y)$-primerdir, dolayısıyla minimal primer ayrışımının yalnız bir parçası, $I$'nın kendisi vardır ve bu ayrışım biriciktir. İndirgenemez ayrışımlar biricik değildir: $x \in (x, y^3)$ olur, oysa $A/K$ içinde $x \mapsto -y^2 \neq 0$ olduğundan $x \notin K$ olur. Aynı kalan, her indirgenemez parçanın $(x, y)$ radikalidir. Hiçbiri fazlalık olmadığında parçaların sayısı da aynıdır, burada ikidir. Noether bunu genel olarak ispatladı, biz burada ispatlamıyoruz.
:::

::: solution exr:pdec-ass-axes
$k[x, y]$ içinde, $x$ ve $y$ faktöriyel bir halkanın farklı asalları olduğundan $(xy) = (x) \cap (y)$ olur. Bu bir minimal primer ayrışımdır, dolayısıyla @prop:pdec-ass-decomposition gereğince $\operatorname{Ass} = \{(x), (y)\}$ olur. $y$'nin sınıfının sıfırlayanı $((xy) : y) = (x)$'tir, $x$'in sınıfınınki ise $(y)$'dir. @thm:pdec-zero-divisors gereğince $k[x, y]/(xy)$'nin sıfır bölenleri, $0$ da aralarında olmak üzere, $x \mid f$ ya da $y \mid f$ olan $f$'lerin sınıflarıdır. $(x^2, xy)$ için @eq:pdec-opening, @ex:pdec-colon-xy gereğince $y$'nin ve $x$'in sınıfları tanık olmak üzere $\operatorname{Ass} = \{(x), (x, y)\}$ verir. Sıfır bölenler $(x) \cup (x, y) = (x, y)$ içindeki sınıflardır, yani $f(0, 0) = 0$ olan $f$'lerdir.
:::

::: solution exr:pdec-symbolic-square
$y$'nin $A/\mathfrak{p} \cong k[y]$ içindeki sınıfı $0$ değildir, dolayısıyla $y \notin \mathfrak{p}$ ve $yx = z^2 \in \mathfrak{p}^2$ olur. Demek ki $x \in \mathfrak{p}^{(2)}$ olur. @exr:pdec-power-not-primary alıştırmasının 1. maddesi gereğince $x \notin \mathfrak{p}^2$ olur. @prop:pdec-power-not-primary önermesinin 3. maddesi gereğince $(x)$, $\mathfrak{p}$-primerdir ve $\mathfrak{p}^2$'yi içerir, dolayısıyla @prop:pdec-symbolic gereğince $\mathfrak{p}^{(2)} \subseteq (x)$ olur. $x \in \mathfrak{p}^{(2)}$ ile bu $\mathfrak{p}^{(2)} = (x)$ verir. Son olarak $A/(x) \cong k[y, z]/(z^2)$ içinde $z \neq 0$, dolayısıyla $z \notin \mathfrak{p}^{(2)}$ olur.
:::

::: solution exr:pdec-variables
Bir asal ancak ve ancak $\mathfrak{p}$'yi içeriyorsa $\mathfrak{p}^m$'yi içerir, dolayısıyla $\operatorname{rad}(\mathfrak{p}^m) = \mathfrak{p}$ olur. $B = k[x_{r + 1}, \dots, x_n]$ olsun. $\mathfrak{p}^m$ idealini $B$ üzerinde, $x_1, \dots, x_r$'nin derecesi en az $m$ olan tek terimlileri gerer. Demek ki $A/\mathfrak{p}^m$, $x_1, \dots, x_r$'nin derecesi $m$'den küçük olan tek terimlileri bir taban olmak üzere serbest bir $B$-modülüdür. $f_0 \in B$ ve $f_1 \in \mathfrak{p}$, dolayısıyla $f_1^m \in \mathfrak{p}^m$ olmak üzere $f = f_0 + f_1$ yazın. $f \notin \mathfrak{p}$ ve $fg \in \mathfrak{p}^m$ olsun. O zaman $f_0 \neq 0$ ve $f_0^m g \equiv (-f_1)^m g \equiv 0$ olur. $f_0^m \neq 0$ ile çarpma, $B$ tamlık bölgesi üzerindeki serbest bir modülde birebirdir, dolayısıyla $g \in \mathfrak{p}^m$ olur. Demek ki $\mathfrak{p}^m$, $\mathfrak{p}$-primerdir ve @prop:pdec-symbolic gereğince $\mathfrak{p}^{(m)} = \mathfrak{p}^m$ olur.
:::

::: solution exr:pdec-first-uniqueness
1. Ancak ve ancak her $i$ için $ax \in \mathfrak{q}_i$ ise $ax \in I$ olur. $a^n \in J$ ve $a^m \in K$ ise $a^{n + m} \in J \cap K$ olur ve öteki kapsama, $J \cap K$ hem $J$'nin hem $K$'nin içinde olduğu için geçerlidir. Tümevarım sonlu kesişimleri kapsar.
2. $\mathfrak{p} \supseteq J_1 \cap \dots \cap J_t$ olsun ve her $i$ için $a_i \in J_i \setminus \mathfrak{p}$ olduğunu varsayalım. O zaman $a_1 \cdots a_t$ her $J_i$'nin, dolayısıyla $\mathfrak{p}$'nin içindedir ve $\mathfrak{p}$ asal değildir. Teoremde bu, $\mathfrak{p} = \operatorname{rad}(I : x) = \bigcap_{i \in T} \mathfrak{p}_i$'ye uygulanır.
3. $(x) \subseteq (x, y)$, dolayısıyla $(x) \cap (x, y) = (x)$ olur. $(x)$ asal olduğundan $((x) : a)$, $a \notin (x)$ için $(x)$ ve $a \in (x)$ için $A$'dır. Demek ki radikaller $(x)$ ve $A$'dır, hiçbir zaman $(x, y)$ değildir. 1. koşul sağlanır, 2. koşul ise sağlanmaz: $(x, y)$ parçası ötekilerin $(x)$ kesişimini içerir.
:::

::: solution exr:pdec-zero-divisors
1. $M \neq 0$ olsun. $x \neq 0$ olan $\operatorname{Ann}(x)$'lerin kümesi boş değildir ve $A$ Noether halkası olduğundan maksimal elemanları vardır. Bunlar @prop:pdec-ass-nonempty gereğince asaldır, dolayısıyla $\operatorname{Ass} M \neq \emptyset$ olur. $x \neq 0$ olmak üzere $ax = 0$ ise $a \in \operatorname{Ann}(x)$ olur ve $\operatorname{Ann}(x)$, ilişkili bir asal olan maksimal bir $\operatorname{Ann}(x')$'nün içindedir. Öteki kapsama, $\operatorname{Ann}(x)$'in her elemanı $x$'i sıfırladığı için geçerlidir.
2. $(x_1^2, x_2^2, \dots)$ idealini, bir üssü en az $2$ olan tek terimliler gerer. Demek ki karesiz tek terimliler $A$'nın bir tabanını oluşturur. Her $x_i$ nilpotenttir, dolayısıyla her asal $\mathfrak{m}$'yi içerir ve $A/\mathfrak{m} \cong k$ olduğundan $\mathfrak{m}$ maksimaldir. Şimdi $f \neq 0$'da yalnızca $x_1, \dots, x_{N - 1}$ geçsin. Karesiz tek terimlilerini $x_N$ ile çarpmak birbirinden farklı karesiz tek terimliler verir, dolayısıyla $x_N f \neq 0$ ve $\operatorname{Ann}(f) \neq \mathfrak{m}$ olur. Ayrıca $\operatorname{Ann}(0) = A$ olur.
3. Biricik asal $\mathfrak{m}$'dir ve hiçbir elemanın sıfırlayanı değildir, dolayısıyla $A \neq 0$ olduğu hâlde $\operatorname{Ass}_A A = \emptyset$ olur. $x_1 \neq 0$ da $x_1 \cdot x_1 = 0$ olduğundan bir sıfır bölendir, ama hiçbir ilişkili asalın içinde değildir. Halka Noether halkası değildir, dolayısıyla 1. madde uygulanamaz.
:::

::: solution exr:pdec-second-uniqueness
1. Asalların $t$ sayısı üzerinde tümevarım kullanıyoruz; $t = 1$ geçerlidir. $t \ge 2$ olmak üzere $J \subseteq \mathfrak{p}_1 \cup \dots \cup \mathfrak{p}_t$ olsun ve $J$'nin hiçbir $\mathfrak{p}_i$'nin içinde olmadığını varsayalım. Tümevarımla $J$, bunlardan $t - 1$ tanesinin hiçbir birleşiminin içinde değildir. Demek ki her $i$ için, $j \neq i$ olan her $\mathfrak{p}_j$'nin dışında bir $a_i \in J$ vardır ve o zaman $a_i \in \mathfrak{p}_i$ olur. $a = \sum_i \prod_{l \neq i} a_l \in J$ koyun. Her $j$ için, $i \neq j$ olan terimler $a_j$'yi içerir, dolayısıyla $\mathfrak{p}_j$'nin içindedir. $i = j$ olan terim, $\mathfrak{p}_j$ asal olduğundan içinde değildir. Demek ki $a$ hiçbir $\mathfrak{p}_j$'nin içinde değildir; bu bir çelişkidir.
2. $1$ elemanı hiçbir asalın içinde değildir ve $s, t \notin \mathfrak{p}_i$ ise $st \notin \mathfrak{p}_i$ olur. Demek ki $S$ çarpımsaldır. Sonra, $\mathfrak{p}_j \cap S = \emptyset$, $\mathfrak{p}_j \subseteq \bigcup_{\mathfrak{p}_i \in \Sigma} \mathfrak{p}_i$ demektir. 1. madde gereğince bu, ancak ve ancak bir $\mathfrak{p}_i \in \Sigma$ için $\mathfrak{p}_j \subseteq \mathfrak{p}_i$ ise, yani $\mathfrak{p}_j \in \Sigma$ ise geçerlidir.
3. $\mathfrak{p}_j \notin \Sigma$ için $s_j \in \mathfrak{p}_j \cap S$'yi ve $s_j^{n_j} \in \mathfrak{q}_j$ olan $n_j$'yi seçin. $a \in \bigcap_{\mathfrak{p}_i \in \Sigma} \mathfrak{q}_i$ ve $s = \prod_{\mathfrak{p}_j \notin \Sigma} s_j^{n_j} \in S$ olsun. O zaman $sa$ her $\mathfrak{q}_j$'nin, dolayısıyla $I$'nın içindedir. Tersine, $s \in S$ olmak üzere $sa \in I$ ve $\mathfrak{p}_i \in \Sigma$ olsun. O zaman $sa \in \mathfrak{q}_i$ olur ve $s$'nin hiçbir kuvveti $\mathfrak{q}_i$ içinde değildir, dolayısıyla $a \in \mathfrak{q}_i$ olur. Yalıtılmış bir $\mathfrak{p}_i$ için $\{\mathfrak{p}_i\}$ kümesi yalıtılmıştır ve bu @thm:pdec-second-uniqueness teoremidir. $(x^2, xy)$ için yalıtılmış kümeler $\emptyset$, $\{(x)\}$ ve $\{(x), (x, y)\}$'dir, kesişimleri ise $A$, $(x)$ ve $I$'dır.
:::

::: solution exr:pdec-monomial
1. @prop:pdec-monomial ispatında her değişkenin $uv$'deki üssü, $u$'daki ya da $v$'deki üssüdür, dolayısıyla $u \mid w$ ve $v \mid w$, $uv \mid w$ verir. $I = 0$ ve $u = v = x$ için sol taraf $(x^2)$, $(x) \cap (x) = (x)$'ten farklıdır.
2. $xy$'yi $u = x$, $v = y$ ile $(x, yz)$'ye ve $(y, xz)$'ye ayırın. Sonra $yz$'yi ve $xz$'yi ayırın: $(x, yz) = (x, y) \cap (x, z)$ ve $(y, xz) = (x, y) \cap (y, z)$. Kontrol etmek için, $(x, y) \cap (x, z)$'yi $x, xz, xy, yz$ en küçük ortak katları üretir, dolayısıyla bu $(x, yz)$'dir. Sonra $(x, yz) \cap (y, z)$'yi $xy$, $xz$, $yz$ ve $yz$ üretir; bu, @eq:pdec-three-lines eşitliğini verir.
3. Üç asal birbirinden farklıdır. Ayrıca $z \notin (x, y)$ olduğundan $(x, z) \cap (y, z) = (xy, z)$, $(x, y)$'nin içinde değildir ve simetri gereğince aynısı öteki iki parça için geçerlidir. Demek ki ayrışım minimaldir. Her asalda, öteki asalların her birinin içerdiği bir değişken eksiktir, dolayısıyla hiçbir asal bir başkasını içermez ve üçü de yalıtılmıştır.
:::

::: solution exr:pdec-monomial-witness
1. @alg:pdec-monomial, @lem:pdec-monomial-pieces gereğince $\mathfrak{p}_i$ radikallerini değişkenlerin ürettiği, tek terimli ideallerle minimal bir $I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$ ayrışımı verir. @prop:pdec-ass-decomposition ispatında $\bigcap_{j \neq i} \mathfrak{q}_j$, $\mathfrak{q}_i$'nin içinde olmayan tek terimli bir idealdir. Demek ki o ispatta $x_i$ denen elemanı, bu idealin $\mathfrak{q}_i$ dışındaki bir $w$ tek terimlisi olarak alabiliriz. $N$, orada $n$ denen üs olsun. O zaman $\mathfrak{p}_i^{N - 1} w$, $I$'nın içinde olmayan tek terimli bir idealdir, dolayısıyla ispattaki $y$ elemanını bir tek terimli olarak alabiliriz. İspat $(I : y) = \mathfrak{p}_i$ verir ve her ilişkili asal bir $\mathfrak{p}_i$'dir.
2. @eq:pdec-monomial-colon gereğince $(I : m)$ yalnızca her $g$ üretecinin $\max(g_i - m_i, 0)$ üslerine bağlıdır. $g_i \le L_i$ olduğundan, $m_i \ge L_i$ yerine $L_i$ koyduğumuzda bunlar değişmez. Demek ki $(I : m) = (I : m')$ olur ve $m'$, $L$'yi böler.
3. 1\. ve 2. maddeler gereğince her ilişkili asal, $m \mid L$ olan bir $(I : m)$'dir. Tersine asal olan bir $(I : m)$, $m$'nin sınıfının sıfırlayanıdır, dolayısıyla ilişkilidir. $L$'yi bölen tek terimliler sonlu sayıdadır.
:::

::: solution exr:pdec-lasker
1. $k$ ve $\mathbb{Z}$ Noether halkaları olduğundan, Hilbert taban teoremi gereğince $k[x_1, \dots, x_n]$ ve $\mathbb{Z}[x_1, \dots, x_n]$ Noether halkalarıdır. Demek ki A4, @thm:noeth-lasker-noether uygulanır ve @prop:pdec-minimal-exists ayrışımı minimal yapar.
2. Daha eski koşulun geçerli olduğunu varsayalım ve $a \notin \mathfrak{q}$ olmak üzere $ab \in \mathfrak{q}$ olsun. $J = (a)$ ve $K = (b)$ alın. O zaman $b \in \operatorname{rad}(\mathfrak{q})$ olur. Tersine, $JK \subseteq \mathfrak{q}$ ve $a \in J \setminus \mathfrak{q}$ olsun. $b \in K$ için $ab \in \mathfrak{q}$, dolayısıyla bir $b^n \in \mathfrak{q}$ ve $K \subseteq \operatorname{rad}(\mathfrak{q})$ olur.
3. $f = 2g$ olsun. O zaman $f \in (4, x)$ ancak ve ancak $4 \mid f(0)$ ise, yani $2 \mid g(0)$ ise, yani $g \in (2, x)$ ise geçerlidir. Demek ki $(2) \cap (4, x) = 2 (2, x) = (4, 2x)$ olur. $\mathbb{Z}[x]/(2) \cong \mathbb{F}_2[x]$ olduğundan $(2)$ ideali asaldır. @exr:pdec-maximal-radical alıştırmasının 2. maddesi gereğince $(4, x)$, $(2, x)$-primerdir. $2 \notin (4, x)$ ve $x \notin (2)$ olduğundan hiçbir parça ötekini içermez. $(2, x)$ asalı $(2)$'yi içerir, dolayısıyla gömülüdür.
:::

::: solution exr:pdec-macaulay
1. @eq:pdec-opening içindeki $(x) \subsetneq (x, y)$ radikalleri $(x, y)$'yi gömülü kılar.
2. $k[x_1, \dots, x_n]$ halkası faktöriyeldir, dolayısıyla her $f_i$ bir asal üretir. $a \notin (f_i^{e_i})$ olmak üzere $ab \in (f_i^{e_i})$ olsun. $f_i \nmid b$ ise $f_i^{e_i} \mid a$ olur; bu yanlıştır. Demek ki $f_i \mid b$, $b^{e_i} \in (f_i^{e_i})$ olur ve $(f_i^{e_i})$, $(f_i)$-primerdir. Tek türlü çarpanlama gereğince bir polinom ancak ve ancak $f$ onu bölüyorsa her $(f_i^{e_i})$'nin içindedir. $j \neq i$ olan $f_j^{e_j}$'lerin çarpımı öteki parçaların içindedir ama $(f_i^{e_i})$'nin içinde değildir, dolayısıyla ayrışım minimaldir. $(f_i) \subseteq (f_j)$ ise $f_j \mid f_i$, dolayısıyla $i = j$ olur ve hiçbir asal gömülü değildir.
3. $g = xh \in (y, z)$ olsun. $y = z = 0$ koymak $x h(x, 0, 0) = 0$, dolayısıyla $h \in (y, z)$ verir. Demek ki $(x) \cap (y, z) = x (y, z) = (xy, xz)$ olur. $(x)$ ve $(y, z)$ asalları karşılaştırılamaz, dolayısıyla hiçbiri gömülü değildir. Ama $A/(x) \cong k[y, z]$'nin boyutu $0 \subsetneq (y) \subsetneq (y, z)$ zinciri gereğince en az $2$'dir. $A/(y, z) \cong k[x]$'in boyutu ise, sıfırdan farklı asalları maksimal olduğundan $1$'dir. Demek ki bileşenlerin, yani $x = 0$ düzleminin ve $x$-ekseninin boyutları farklıdır.
:::

::: solution exr:pdec-compute
Minimal üreteçler $x^3, x^2 y, x y^2 z, z^2$'dir. $x^2 y$'yi $(x^2, xy^2 z, z^2)$'ye ve $(x^3, y, z^2)$ yaprağına ayırın. Birincideki $x y^2 z$'yi $(x, z^2)$ yaprağına ve $(x^2, y^2 z, z^2)$'ye ayırın. $y^2 z$'yi $(x^2, y^2, z^2)$ ve $(x^2, z)$ yapraklarına ayırın. Hiçbir yaprak bir başkasını içermez. Değişkenleri $x, z$ olan yaprakların kesişimi $(x, z^2) \cap (x^2, z) = (x^2, xz, z^2) = (x, z)^2$'dir. Değişkenleri $x, y, z$ olanların kesişimi $(x^3, y, z^2) \cap (x^2, y^2, z^2) = (x^3, x^2 y, y^2, z^2)$'dir. Demek ki $I = (x, z)^2 \cap (x^3, x^2 y, y^2, z^2)$ ve $(x, y, z) \supseteq (x, z)$ gömülü olmak üzere $\operatorname{Ass}(A/I) = \{(x, z), (x, y, z)\}$ olur. $m = x^2 z \notin I$ için @eq:pdec-monomial-colon $(I : m) = (x, y, y^2, z) = (x, y, z)$ verir.
:::

::: solution exr:pdec-lean
Kütüphane önermeyi `Ideal.isPrime_radical` olarak ispatlar.

```lean
import Mathlib

example (R : Type*) [CommRing R] {I : Ideal R} (hI : I.IsPrimary) :
    I.radical.IsPrime := by
  exact Ideal.isPrime_radical hI
```
:::
