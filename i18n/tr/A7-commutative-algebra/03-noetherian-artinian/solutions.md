---
title: "Çözümler"
source: content/A7-commutative-algebra/03-noetherian-artinian/solutions.md
source_hash: "ba9ca548"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nart-opening
1. $(360) \subsetneq (180) \subsetneq (90) \subsetneq (45) \subsetneq (15) \subsetneq (5) \subsetneq (1)$. Her kesin adım, üreteci $1$'den büyük bir tam sayıya böler, dolayısıyla $360 = 2^3 \cdot 3^2 \cdot 5$'in altı asal çarpanından en az birini kaldırır.
2. $\mathbb{Q}$, iki ideali $0$ ve $\mathbb{Q}$ olan bir cisimdir, dolayısıyla Artin halkasıdır. $\mathbb{Z}_{(p)}$ ise $(p) \supsetneq (p^2) \supsetneq \cdots$ zinciri nedeniyle Artin halkası değildir.
3. $x_1, \dots, x_n$ yerine $0$ koymak $(x_1, \dots, x_n)$'yi sıfırlar ve $x_{n + 1}$'i sabit bırakır, dolayısıyla $x_{n + 1} \notin (x_1, \dots, x_n)$ olur. Ayrıca $x_1^n \notin (x_1^{n + 1})$ olur, çünkü $(x_1^{n + 1})$'in sıfırdan farklı her elemanının derecesi en az $n + 1$'dir.
:::

::: answer chk:nart-noetherian
1. Bu halka, $x \mapsto \sqrt{2}$, $y \mapsto \tfrac13$ altında $\mathbb{Z}[x, y]$'nin görüntüsüdür, dolayısıyla sonlu üreteçli bir $\mathbb{Z}$-cebiridir ve @prop:nart-stability önermesinin 3. maddesi gereğince Noether halkasıdır.
2. $72 = 2^3 \cdot 3^2$ ve $\operatorname{rad}(72) = (6)$ olur. O zaman ancak ve ancak $2^3 \mid 6^N$ ve $3^2 \mid 6^N$ ise $(6)^N \subseteq (72)$ olur, dolayısıyla en küçük $N$, $3$'tür.
3. $(x_1^2, x_2^2, \dots)$ idealini $k$ üzerinde, bir $x_i^2$'nin böldüğü tek terimliler gerer. $x_1 x_2 \cdots x_n$ tek terimlisi bunlardan biri değildir.
:::

::: answer chk:nart-cohen
1. $x \in P$ ise $xa \in P$ olur, çünkü $P$ bir idealdir.
2. $f_1, \dots, f_m$'nin $J_1$'i ürettiğini varsayalım ve $N$, bunlardaki değişkenlerin indislerinin bir üst sınırı olsun. $x_1, \dots, x_N$'yi $0$'a gönderen ve öteki değişkenleri sabit bırakan dönüşüm, sabit terimi olmayan her $f_j$'yi sıfırlar. $x_{2N}$'yi sabit bırakır, dolayısıyla $x_{2N} \notin (f_1, \dots, f_m)$ olur.
3. $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$ olduğundan $(2, x)$ ideali asaldır. Bir $f$ üreteci $2$'yi ve $x$'i bölerdi, dolayısıyla $f = \pm 1$ olurdu; oysa $(2, x)$ has idealdir.
:::

::: answer chk:nart-artinian
1. Maksimal idealler $(2)$, $(3)$, $(5)$'tir ve nilradikal bunların kesişimi $(30)$'dur. O zaman ancak ve ancak $360 \mid 30^N$ ise $(30)^N = 0$ olur, dolayısıyla en küçük $N$, $3$'tür.
2. $\mathbb{Z}$'nin $(0)$ ideali asaldır ve maksimal değildir.
3. $\mathbb{F}_2$ üzerinde $x^4 - 1 = (x + 1)^4$ olur, dolayısıyla spektrum bir tek $(x + 1)$ noktasından oluşur.
:::

::: answer chk:nart-akizuki
1. Sırasıyla $(2), (2), (2), (3), (3), (5)$ idealleriyle $\mathbb{Z}/360 \supseteq (2) \supseteq (4) \supseteq (8) \supseteq (24) \supseteq (72) \supseteq 0$. Çarpanlar $\mathbb{Z}/2$, $\mathbb{Z}/2$, $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/3$, $\mathbb{Z}/5$'tir.
2. Evet: $\mathbb{Z}_{(p)}/(p^n) \cong \mathbb{Z}/p^n$ olur ve uzunluğu $n$'dir.
3. Halka Noether halkası değildir, dolayısıyla @prop:nart-radical-power uygulanamaz ve gerçekten nilradikali nilpotent değildir.
:::

::: answer chk:nart-structure
1. $\mathbb{Z}/72 \cong \mathbb{Z}/8 \times \mathbb{Z}/9$ olur. İdempotentler $0$, $1$, $9$ ($8$ modülünde $1$ ve $9$ modülünde $0$'dır) ve $64$'tür ($8$ modülünde $0$ ve $9$ modülünde $1$'dir).
2. $\mathbb{R}$ üzerinde $x^2 + 1$ indirgenemezdir, dolayısıyla $\mathbb{R}[x]/(x^2 + 1)^2$ yereldir. $\mathbb{C}$ üzerinde halka $\mathbb{C}[x]/(x - i)^2 \times \mathbb{C}[x]/(x + i)^2$'dir ve bu yerel değildir.
3. Burada $m = (x^4 - 1)/(x - 1) = x^3 + x^2 + x + 1$ ve $m(1) = 4$'tür; $\mathbb{F}_5$ içinde $4^{-1} = 4$ olur. Demek ki $e = 4x^3 + 4x^2 + 4x + 4$ olur.
:::

::: answer chk:nart-local
1. $\mathfrak{m}/\mathfrak{m}^2$'nin tabanı $x, y$'dir, $\mathfrak{m}^2/\mathfrak{m}^3$'ün tabanı $xy$'dir ve $\mathfrak{m}^3 = 0$ olur. Demek ki $\ell(A) = 1 + 2 + 1 = 4$ olur.
2. Altı: $A$ ve $\mathfrak{m}$'nin $0$, $(x)$, $(y)$, $(x + y)$, $\mathfrak{m}$ alt uzayları (@exr:nart-square-zero).
3. @eq:nart-finite-algebra içinde bu ideale ait terim en az $3$'tür, dolayısıyla biricik terimdir ve uzunluğu $1$'dir. O zaman $\mathfrak{m} = 0$ olur ve halka $\mathbb{Q}(\sqrt[3]{2})$ cismidir.
:::

## Alıştırmalar

::: solution exr:nart-zn-length
Sonlu bir halka Artin halkasıdır (A4, @prop:noeth-artinian-examples). $p_j$ asalları gerektiği kadar tekrarlanmak üzere $n = p_1 p_2 \cdots p_s$ yazın. $\mathbb{Z}/n \supseteq (p_1) \supseteq (p_1 p_2) \supseteq \dots \supseteq (p_1 \cdots p_s) = 0$ zincirinde $j$. çarpanın $p_j$ elemanı vardır. Mertebesi asal olan bir modül basittir, dolayısıyla bu bir bileşim serisidir ve $\ell(\mathbb{Z}/n) = s$ olur. $360 = 2^3 \cdot 3^2 \cdot 5$ için uzunluk $6$'dır.
:::

::: solution exr:nart-cubic
$x^3 - x = x(x - 1)(x + 1)$ olur ve Çin kalan teoremi $f \mapsto (f(0), f(1), f(-1))$ dönüşümünü verir. Çarpanların idempotentleri $e_0 = 1 - x^2$, $e_1 = \tfrac12 x(x + 1)$ ve $e_{-1} = \tfrac12 x(x - 1)$'dir. Her biri kendi kökünde $1$, öteki iki kökte $0$ değerini alır ve $e_0 + e_1 + e_{-1} = 1$ olur.
:::

::: solution exr:nart-chain
$k[x]/(x^n)$'nin idealleri, $k[x]$'in $x^n$'yi içeren $(g)$ idealleriyle eşleşir, dolayısıyla $g \mid x^n$ olur ve $0 \le i \le n$ olmak üzere $g = x^i$ alabiliriz. Bunlar $0 = (x^n) \subseteq \dots \subseteq (x) \subseteq (1)$ zincirini oluşturur. Her $(x^i)/(x^{i + 1})$ çarpanı $k$'nin bir kopyasıdır ve $k$ basittir, dolayısıyla uzunluk $n$'dir.
:::

::: solution exr:nart-radical-power
$\operatorname{rad}(I)$ ideali sonlu üreteçlidir; üreteçleri $a_1, \dots, a_m$ olsun. Uygun $n_i$'ler için $a_i^{n_i} \in I$ olur. O zaman $\operatorname{rad}(I)^N$'yi, $j_1 + \dots + j_m = N$ olan $a_1^{j_1} \cdots a_m^{j_m}$ çarpımları üretir. $N = n_1 + \dots + n_m - m + 1$ için bir $j_i \ge n_i$ olur, dolayısıyla her çarpım $I$ içindedir. $I = 0$ için $\operatorname{rad}(0) = \operatorname{nil}(A)$, dolayısıyla $\operatorname{nil}(A)^N = 0$ olur.
:::

::: solution exr:nart-primes-maximal
$B = A/\mathfrak{p}$ ve $B$ içinde $x \neq 0$ olsun. $(x) \supseteq (x^2) \supseteq \cdots$ zinciri durur, dolayısıyla bir $n$ için $(x^n) = (x^{n + 1})$ ve bir $y$ için $x^n = x^{n + 1} y$ olur. O zaman $x^n (1 - xy) = 0$ olur. $B$ bir tamlık bölgesi ve $x^n \neq 0$ olduğundan $xy = 1$ olur. Demek ki $B$ bir cisimdir ve $\mathfrak{p}$ maksimaldir.
:::

::: solution exr:nart-finite-algebra
@eq:nart-structure dönüşümü $k$-doğrusaldır, dolayısıyla $\dim_k A = \sum_i \dim_k A_{\mathfrak{m}_i}$ olur. $(B, \mathfrak{n})$ yerel halkalardan biri ve $K = B/\mathfrak{n}$ onun kalan sınıfı cismi olsun; Bölüm 2 gereğince bu, $A/\mathfrak{m}_i$'dir. Basit bir $S$ $B$-modülü, herhangi bir $s \neq 0$ için $Bs$'dir, dolayısıyla $S \cong B/\operatorname{Ann}(s)$ olur ve $\operatorname{Ann}(s)$ bir maksimal idealdir, yani $\mathfrak{n}$'dir. Demek ki $S \cong K$ olur. $B$'nin bir bileşim serisinin, her birinin $k$ üzerindeki boyutu $[K : k]$ olan $\ell(B)$ çarpanı vardır ve boyutlar seri boyunca toplanır. Demek ki $\dim_k B = \ell(B) [K : k]$ olur. Toplamın her terimi en az $1$'dir, dolayısıyla $r \le \dim_k A$ olur.
:::

::: solution exr:nart-idempotents
@thm:nart-structure gereğince $A$, $r$ yerel halkanın bir çarpımıdır. @sec:nart-structure kısmının gösterdiği gibi bir yerel halkanın yalnızca $0$ ve $1$ idempotentleri vardır. Çarpımın bir elemanı ancak ve ancak her bileşeni idempotent ise idempotenttir, dolayısıyla bunlardan $2^r$ tane vardır. $\mathbb{Z}/n$ için maksimal idealler, farklı $p \mid n$ asalları için $(p)$'lerdir, dolayısıyla $r$ bu asalların sayısıdır. Bu asalların bir $S$ kümesi, $p \in S$ olan $\mathbb{Z}/p^e$ çarpanlarında $1$, ötekilerde $0$ olan idempotenti verir. Her idempotent tam olarak bir $S$'den gelir.
:::

::: solution exr:nart-embedded
$A$, $k[x, y]$'nin bir bölüm halkasıdır, dolayısıyla Noether halkasıdır. $k[x, y]$'nin $x^2$'yi içeren bir asalı $x$'i içerir, dolayısıyla $A$'nın asalları $k[x, y]/(x) \cong k[y]$'nin asallarıyla eşleşir ve $\dim A = \dim k[y] = 1$ olur. $(y) \supseteq (y^2) \supseteq \cdots$ zinciri kesindir: $y^n \notin (x^2, xy, y^{n + 1})$ olur, çünkü bu üç tek terimliden hiçbiri $y^n$'yi bölmez. Zaten @thm:nart-akizuki gereğince $A$ Artin halkası değildir.
:::

::: solution exr:nart-square-zero
$A$'nın her elemanı, $c \in k$ ve $u \in \mathfrak{m}$ olmak üzere $c + u$'dur ve $\mathfrak{m}^2 = 0$ olur. $A$'dan farklı bir ideal tersinir eleman içermez, dolayısıyla $\mathfrak{m}$'nin içindedir ve bir $k$-alt uzaydır. Tersine, $V \subseteq \mathfrak{m}$ bir alt uzay ve $v \in V$ ise $(c + u)v = cv \in V$ olur. $k = \mathbb{F}_2$ için $\mathfrak{m}$ uzayının beş alt uzayı vardır: $0$, $(x)$, $(y)$, $(x + y)$ ve $\mathfrak{m}$'nin kendisi. $A$'nın kendisiyle birlikte bu altı ideal verir. Bir bileşim serisi, uzunluğu $3$ olan $0 \subseteq (x) \subseteq \mathfrak{m} \subseteq A$'dır.
:::

::: solution exr:nart-product-primes
$P(I)$ şunu söylesin: $I = A$'dır ya da $I$, $I$'yı içeren asalların bir çarpımını içerir. O zaman $P(A)$ geçerlidir. $I \neq A$ olsun ve $P$'nin $I$'dan büyük her ideal için geçerli olduğunu varsayalım. $I$ asal ise çarpım olarak $I$'nın kendisini alın. Aksi hâlde $ab \in I$ olan $a, b \notin I$ vardır. $I + (a) = A$ olsaydı $u \in I$ olmak üzere $1 = u + ra$ ve $b = ub + rab \in I$ olurdu; bu yanlıştır. Demek ki $I + (a)$ has idealdir, $I + (b)$ de öyledir. İkisi de $I$'dan büyüktür, dolayısıyla her biri, kendisini içeren asalların bir çarpımını içerir. Bu iki çarpımın çarpımı $(I + (a))(I + (b)) \subseteq I$ içindedir ve içindeki her asal $I$'yı içerir. @prop:nart-noetherian-induction gereğince $P$ her ideal için geçerlidir.

$\mathfrak{q}$, $I$ üzerinde minimal bir asal ve $\mathfrak{p}_1 \cdots \mathfrak{p}_n \subseteq I \subseteq \mathfrak{q}$ ise bir $i$ için $\mathfrak{p}_i \subseteq \mathfrak{q}$ olur. $I \subseteq \mathfrak{p}_i$ olduğundan minimallik $\mathfrak{q} = \mathfrak{p}_i$ verir. Demek ki $I$ üzerindeki minimal asallar $\mathfrak{p}_1, \dots, \mathfrak{p}_n$ arasındadır.
:::

::: solution exr:nart-cohen
$A$ Noether halkası ise her ideal sonlu üreteçlidir (A4, @thm:noeth-equivalent). Bir zincirin birleşimi için metindeki ispata bakın. @eq:nart-cohen için, $p_i \in P$ ve $a (P : a) \subseteq P$ olduğundan sağ taraf $P$'nin içindedir. Tersine, $x \in P \subseteq P + (a)$, yani $x = \sum r_i p_i + sa$ olsun. O zaman $sa = x - \sum r_i p_i \in P$, dolayısıyla $s \in (P : a)$ olur ve $x$ sağ tarafın içindedir.

$P + (a)$'nın her üreteci, $p \in P$ olmak üzere $p + ra$ biçimindedir, dolayısıyla ortaya çıkan $p$ elemanları $a$ ile birlikte $P + (a)$'yı üretir. Bu, $p_1, \dots, p_n$'yi verir. $(P : a)$ ideali $b \notin P$ elemanını içerir, dolayısıyla $P$'den büyüktür ve $c_1, \dots, c_m$ üreteçleri vardır. O zaman $P = (p_1, \dots, p_n, a c_1, \dots, a c_m)$ sonlu üreteçlidir.
:::

::: solution exr:nart-structure-unique
$(B_j, \mathfrak{n}_j)$ yerel halkalar olmak üzere $B = B_1 \times \dots \times B_s$ olsun. @prop:nart-stability önermesinin 4. maddesindeki gibi $B$'nin her ideali bir $I_1 \times \dots \times I_s$ çarpımıdır. Bu ideal ancak ve ancak bir $I_j$ çarpanı asal ve ötekiler halkaların tamamı ise asaldır, çünkü $B/(I_1 \times \dots \times I_s) \cong \prod_j B_j/I_j$ bir tamlık bölgesi olmalıdır. Demek ki maksimal idealler, $j$. yerinde $\mathfrak{n}_j$ bulunan $M_j$'lerdir ve $s = r$ olur. $e_j$, $j$. yerinde $1$ olan idempotent olsun. $M_j$'nin dışındadır, dolayısıyla $B_{M_j}$ içinde tersinir hâle gelir. $e_j(1 - e_j) = 0$ olduğundan $1 - e_j$ elemanı $0$ olur ve $B_{M_j} \cong (B/(1 - e_j))_{M_j} \cong (B_j)_{\mathfrak{n}_j} = B_j$ elde edilir. Son adım, $B_j$'nin $\mathfrak{n}_j$ dışındaki her elemanı tersinir olduğu için geçerlidir.
:::

::: solution exr:nart-powers
$A/\mathfrak{m}^n$'nin asalları, $A$'nın $\mathfrak{m}^n$'yi, dolayısıyla $\mathfrak{m}$'yi içeren asallarından gelir. Demek ki $\mathfrak{m}/\mathfrak{m}^n$ biricik asaldır ve maksimaldir. Halka @prop:nart-stability gereğince Noether halkasıdır, dolayısıyla @thm:nart-akizuki gereğince bir yerel Artin halkasıdır. @prop:nart-local-length gereğince, $k = A/\mathfrak{m}$ olmak üzere, uzunluğu $\sum_{i < n} \dim_k \mathfrak{m}^i/\mathfrak{m}^{i + 1}$'dir. Polinom halkası için, derecesi $i$ olan tek terimliler $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$'in bir tabanıdır ve bunlardan $\binom{i + d - 1}{d - 1}$ tane vardır. $\binom{j}{d - 1} + \binom{j}{d} = \binom{j + 1}{d}$ kuralı ve $n$ üzerinde tümevarım gereğince $i < n$ üzerinden toplam $\binom{n + d - 1}{d}$'dir.
:::

::: solution exr:nart-finite-residue
@thm:nart-structure gereğince $A$, $(B, \mathfrak{n})$ yerel Artin halkalarının sonlu bir çarpımıdır ve her biri sonlu uzunlukludur. @exr:nart-finite-algebra alıştırmasındaki gibi $B$'nin bir bileşim serisinin her çarpanı $B/\mathfrak{n}$'ye izomorftur; bu, $A$'nın bir kalan sınıfı cismidir, dolayısıyla sonludur. Çarpanları sonlu olan sonlu bir filtrasyonu bulunan bir modül sonludur, dolayısıyla $|B| = |B/\mathfrak{n}|^{\ell(B)}$ olur. O zaman $A$ sonludur.
:::

::: solution exr:nart-akizuki
1. $K$ içindeki $a \neq 0$ için $(a)$ ideali sıfırdan farklıdır ve $K$'nin içindedir, dolayısıyla $(a) = K$ olur. $x \mapsto xa$ olan $A \to K$ dönüşümü örtendir ve çekirdeği $\operatorname{Ann}(a)$'dır, dolayısıyla $K \cong A/\operatorname{Ann}(a)$ olur. $A/\operatorname{Ann}(a)$'nın idealleri $K$'nin alt modülleriyle, yani $0$ ve $K$ ile eşleşir. Demek ki $\operatorname{Ann}(a)$ bir maksimal idealdir.
2. $J \supseteq J^2 \supseteq \cdots$ zinciri durur, dolayısıyla $I = J^N$, $I^2 = I$ eşitliğini sağlar. $I \neq 0$ olduğunu varsayalım. $IK \neq 0$ olan $K$ ideallerinin kümesi $A$'yı içerir, dolayısıyla bir $K$ minimal elemanı vardır. $Ia \neq 0$ olan bir $a \in K$ seçin. O zaman $(a) \subseteq K$ ve $I(a) \neq 0$, dolayısıyla $K = (a)$ olur. Sonra, $I(Ia) = I^2 a = Ia \neq 0$ ve $Ia \subseteq (a)$ olur, dolayısıyla minimallik gereğince $Ia = (a)$ olur. Böylece bir $y \in I \subseteq J$ için $a = ya$ olur. $1 - y$ tersinir olduğundan (A6, @thm:jrad-characterizations) $a = 0$ olur; bu, $Ia \neq 0$ ile çelişir. Demek ki $J^N = 0$ olur ve @thm:nart-akizuki ispatının birinci yarısı aynen işler.
3. $1$'i iki kez kullanır: $a \in (a)$ için $a = 1 \cdot a$ gerekir ve $1 - y$ tersinir olmalıdır. $1$ olmadan $a$'nın ürettiği ideal $\mathbb{Z}a + Aa$'dır ve argüman çöker.
:::

::: solution exr:nart-hopkins
1. $L_1$ birinci sütun, yani yalnızca $(1, 1)$ elemanı olan matrisler, $L_2$ ise yalnızca $(1, 2)$ elemanı olan matrisler olsun. Üst üçgen bir matrisle soldan çarpma $L_1$'i, $L_2$'yi ve $L_1 + L_2$'yi korur. Demek ki $0 \subseteq L_1 \subseteq L_1 + L_2 \subseteq T$, çarpanlarının $k$ üzerindeki boyutu $1$ olan, dolayısıyla çarpanları basit olan bir sol ideal zinciridir. Uzunluk $3$'tür.
2. Kesin üst üçgen matrislerin $N$ kümesi, $N^2 = 0$ olan iki yanlı bir idealdir, dolayısıyla Jacobson radikalinin içindedir. $T/N \cong k \times k$ bölüm halkasının radikali sıfırdır, dolayısıyla $N$ radikaldir.
3. $R \supseteq J \supseteq \dots \supseteq J^n = 0$ zincirinin $J^i/J^{i + 1}$ çarpanları, yarı basit $R/J$ halkası üzerinde modüllerdir, dolayısıyla basit modüllerin toplamlarıdır. $R$'nin alt modüllerinin bölüm modülleri olarak Artin modülleridir, dolayısıyla her biri sonlu bir toplamdır. Uzunluk, @lem:nart-chain-length lemmasındaki gibi zincir boyunca toplanır.
:::

::: solution exr:nart-compute
`SplitZn(360)`, $225$, $280$, $216$ idempotentleriyle $8$, $9$, $5$ çarpanlarını döndürür ve `Idempotents(360)`, @ex:nart-z360 örneğindeki sekiz toplamı döndürür. $\mathbb{Q}[x]/(x^4 - 1)$ için köklerdeki değerleri hesaplayın: $e_1$, $x = 1$'de $1$, $-1$'de ve $\pm i$'de $0$'dır. Aynı şekilde $e_{-1}$ yalnızca $-1$'de $1$'dir ve $e_i$ yalnızca $\pm i$'de $1$'dir. $e_1 + e_{-1} = \tfrac12 (x^2 + 1)$ olduğundan üçünün toplamı $1$'dir. Ayrıca $e_1 + e_i = 1 - e_{-1}$ ve $e_{-1} + e_i = 1 - e_1$ olur. $0$ ile birlikte bunlar sekiz idempotenttir.

$5$ modülünde $\tfrac14 = 4$ ve $\tfrac12 = 3$ olur. Demek ki $e_1 \equiv 4x^3 + 4x^2 + 4x + 4$ olur; bu, $x + 4 = x - 1$ çarpanı için elde edilen çıktıdır ve $e_{-1} \equiv x^3 + 4x^2 + x + 4$ olur. $\mathbb{F}_5$ üzerinde $x^2 + 1 = (x - 2)(x - 3)$ olur, dolayısıyla $e_i \equiv 2x^2 + 3$, $x - 2$ ve $x - 3$ çarpanlarının iki idempotentine, $3x^3 + x^2 + 2x + 4$ ve $2x^3 + x^2 + 3x + 4$'e ayrılır. $2$ modülünde kesirlerin anlamı yoktur. Program, idempotenti $1$ olan bir tek $(x + 1)^4$ çarpanını bulur ve halka yereldir.
:::

::: solution exr:nart-lean
```lean
import Mathlib

example (R : Type*) [CommRing R] :
    IsArtinianRing R ↔ IsNoetherianRing R ∧ Ring.KrullDimLE 0 R := by
  exact isArtinianRing_iff_isNoetherianRing_krullDimLE_zero
```

Burada `Ring.KrullDimLE 0 R`, `R`'nin her asalının maksimal olduğunu, yani @thm:nart-akizuki teoreminin ikinci koşulunu söyler.
:::
